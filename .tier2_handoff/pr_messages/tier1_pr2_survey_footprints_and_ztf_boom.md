## Summary

> **Stack note**: Stacked on top of #24 (`fix/parametric-onset-and-sniib-two-component`). Please merge in sequence (#24 → this PR → next in stack).

This PR enforces exact focal-plane containment after coarse HEALPix cone queries, replaces pixel-mean ZTF alert centroids and scalar exposure depths with official ZTF field centers and per-quadrant (`rcid = 0..63`) `diffmaglim` lookups in `ZtfBoomLoader`, adds ZTF partnership/MSIP `program_ids` filtering and deterministic observation ordering, hardens the ZTF boom binary cache key against collisions, and adds an optional `exclude_too` filter for Rubin OpSim v3/v4/v5 databases.

## Issues & Fixes

1. **Exact focal-plane containment in `SurveyStore::query` (`088879a`, `6c71beb`)**:
   - `SpatialIndex::query_cone` uses `cdshealpix::nested::cone_coverage_approx`, which returns all HEALPix cells overlapping or bordering the query cone (covering $\sim 2\text{–}3\times$ the true field solid angle at `nside = 64`), and `SurveyStore::query` previously returned all exposures in those cells without a geometric focal-plane check; additionally, for `depth < 3` (`nside <= 4`), `query_cone` scanned all pixels without pruning.
   - Added `FocalPlaneFootprint::{Circular, Ztf64Quadrants}` filtering inside `SurveyStore::query`:
     - Circular FoVs (Rubin LSSTCam $9.6\text{ deg}^2$, $r \approx 1.75^\circ$; Argus; ULTRASAT; UVEX; Roman; `SurveyStore.from_arrays(..., fov_radius_deg=...)` from `6c71beb`) enforce `coord.separation(&obs.coord) <= fov_radius_deg`.
     - ZTF exposures (`ZtfLoader`, `ZtfBoomLoader`) enforce tangent-plane gnomonic containment across the $4 \times 4$ CCD mosaic / 64 readout quadrants (`rcid = 0..63`, $1.712^\circ \times 1.716^\circ$ per CCD [$0.856^\circ \times 0.858^\circ$ per quadrant] on a $1.860^\circ \times 1.916^\circ$ pitch, yielding $\simeq 46.85\text{ deg}^2$ active silicon inside the $55.1\text{ deg}^2$ outer envelope while rejecting inter-CCD gaps).
   - Added precomputed exact $S^2$ pixel bounding spheres (`CoarsePixelBound`) in `SpatialIndex` for `depth < 3` so coarse-`nside` synthetic surveys prune non-overlapping pixels with zero false negatives.

2. **ZTF official field centers, `0^\circ/360^\circ` RA wraparound, and per-quadrant `diffmaglim` (`088879a`, `760bb94`, `9b97188`)**:
   - `ZtfBoomLoader` previously estimated exposure centers via arithmetic mean `(sum_ra / n, sum_dec / n)` of alert coordinates (biasing sparsely populated fields and wrapping across $\mathrm{RA} = 0^\circ/360^\circ$ to $\sim 180^\circ$) and assigned the median `diffmaglim` across active quadrants uniformly across the entire focal plane, including unsubtracted or missing quadrants.
   - Embedded the official ZTF field grid (`ZTF_Fields.txt`, already bundled in `760bb94`) for exact `(field, ra, dec)` lookup, with circular vector-mean RA fallback ($\mathrm{atan2}(\sum \sin\alpha, \sum \cos\alpha)$) for uncatalogued field IDs.
   - Stored compact `[f32; 64]` per-quadrant `diffmaglim` tables (`0.0` sentinel for missing/unsubtracted `rcid`s) sidecar-indexed by `obs_id` and added `SurveyStore::depth_at(obs_idx, &coord)` so ZTF queries return the exact populated readout-quadrant depth and `0.0` on inter-CCD gaps or missing quadrants.

3. **ZTF `program_ids` filtering, deterministic `BTreeMap` ordering, and cache-key collision fix (`088879a`, `9b97188`)**:
   - Alert HDF5 files mix public MSIP (`programid = 1`), ZTF partnership (`2`), and Caltech (`3`) exposures; added `ZtfBoomLoader::with_program_ids` and `program_ids: Option<Vec<i8>>` on `SurveyStore.from_ztf_boom` / `SurveyStore.from_ztf_hdf5` / `load_ztf_survey`.
   - Replaced `HashMap` grouping in `ZtfBoomLoader` with `BTreeMap<(i64, u8), FieldExposureAcc>` so `obs_id` ordering is deterministic across processes.
   - Upgraded `ZtfBoomLoader::cache_path` (`ZTFB0002` magic header) from `(files.len(), total_name_len)` to a 128-bit FNV-1a digest over canonicalized file paths, byte sizes, modification timestamps, and sorted `program_ids`.

4. **Rubin OpSim Target-of-Opportunity exclusion (`088879a`)**:
   - Added `RubinLoader::with_exclude_too(bool)` and `exclude_too: bool = False` on `SurveyStore.from_rubin` (`PRAGMA table_info`-safe across OpSim v3/v4 `note` and v5 `scheduler_note`, `observation_reason`, and `target_name` columns) so baseline Wide-Fast-Deep rate forecasts can exclude pre-scheduled ToO visits without double-counting GW follow-up.

## Literature & Reference Codebases

- **ZTF camera geometry, 64-quadrant focal plane, field grid, and alert/program structure**:
   - Bellm, E. C. et al. (2019), *PASP*, 131, 018002 (`arXiv:1802.10218`, Table 1 & Fig. 3) — 16 e2v CCD231-C6 detectors ($6144 \times 6160$ px at $1.012''/\mathrm{px}$), 64 readout channels (`rcid = 0..63`), $\simeq 47\text{ deg}^2$ active silicon fill factor (`86.7%`) within the $7.32^\circ \times 7.50^\circ$ outer field envelope.
   - Masci, F. J. et al. (2019), *PASP*, 131, 018003 (`arXiv:1805.03952`) — ZTF Science Data System per-quadrant difference-imaging `diffmaglim` ($5\sigma$ limiting magnitude) and `programid` alert schema (`1 = MSIP`, `2 = Partnership`, `3 = Caltech`).
   - Andreoni, I. et al. (2020), *ApJ*, 904, 155; Andreoni, I. et al. (2021), *ApJ*, 918, 63 (ZTFReST) — ZTF public + partnership kilonova rate and sky-coverage methodology.
- **Rubin LSSTCam field of view & OpSim v3/v4/v5 survey simulations**:
   - Ivezić, Ž. et al. (2019), *ApJ*, 873, 111 (`arXiv:0805.2366`) — Rubin LSSTCam $9.6\text{ deg}^2$ ($3.5^\circ$ diameter) effective circular field of view.
   - Bianco, F. B. et al. (2022), *ApJS*, 258, 1 (`rubin_sim` / OpSim `baseline_v3.x`/`v4.x`/`v5.x` `note` and `scheduler_note` schemas).
- **Reference transient survey simulators**:
   - Feindt, U. et al. (2019), *JCAP*, 10, 005 ([`ZTF-Team/simsurvey`](https://github.com/ZTF-Team/simsurvey)) and Rigault, M. et al. ([`MickaelRigault/skysurvey`](https://github.com/MickaelRigault/skysurvey)) — exact CCD/quadrant focal-plane projection and per-quadrant limiting-depth evaluation.

## Testing

- `cargo test --lib` (unit tests covering `ztf_rcid_at` 64-quadrant mapping and inter-chip gap rejection, Monte Carlo solid-angle integration verifying Rubin $9.6\text{ deg}^2$ and ZTF $\simeq 46.85\text{ deg}^2$ active silicon, `0.0` `depth_at` on inter-CCD gaps and missing `rcid`s, circular RA mean across $359.9^\circ/0.1^\circ$, `program_ids` filtering, `ZTFB0002` cache-hash uniqueness and roundtrip, and OpSim v4 `note` + v5 `scheduler_note` `exclude_too` SQLite schemas).
- `cargo test --test test_rate_recovery` and `pytest python/tests/test_survey_footprints.py python/tests/test_serialization.py`.
