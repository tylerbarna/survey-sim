## Summary

> **Stack note**: Stacked on top of `fix/blastwave-argus-grb-and-stacking`.

This PR replaces the unweighted folded-Gaussian Monte Carlo distance loop in `Skymap::coverage_3d` and `Skymap::coverage_3d_variable` with the exact closed-form BAYESTAR $r^2\,\mathcal{N}(r;\mu,\sigma)$ conditional distance integral (including negative `DISTMU` pixels), suppresses spurious $4\pi$ isotropic volumetric $\langle VT \rangle$ integration when a gravitational-wave `skymap` localization overrides sky coordinates and distances, wires instrument FoVs (`strategy.instrument()`), Galactic extinction, equatorial-symmetry-folded `inclination_EM` ($\in [0, \pi/2]$), and explosion-time context into `run_too_simulation`, fixes `SurveyStore::query_with_radius` to use wide-angle cone queries (`query_cone`), and adds optional unique `population_labels`, per-population `efficiency_grids` (including `save_result`/`load_result` JSON roundtrip), and `pre_survey_padding_days` boundary-bias correction to `SimulationPipeline`.

## Issues & Fixes

1. **Exact closed-form BAYESTAR $r^2\,\mathcal{N}(r;\mu,\sigma)$ 3D skymap CDF & skymap $\langle VT \rangle$ suppression (`8c33381`, `6c71beb`)**:
   - `Skymap::coverage_3d` and `Skymap::coverage_3d_variable` previously drew Monte Carlo distances from `Normal::new(mu, sigma).sample(rng).abs()` (omitting the $r^2$ Euclidean volume Jacobian of the BAYESTAR conditional distance ansatz $p(r \mid n_i) \propto r^2 \exp[-(r - \mu_i)^2/(2\sigma_i^2)]$, which biased $P(r < d_{\max} \mid \text{pixel } i)$ high by $\sim 2\text{--}3.5\times$ for broad posteriors such as $\mu = 100\text{ Mpc}, \sigma = 60\text{ Mpc}$) and skipped valid pixels with $\mu_i \le 0$.
   - Added `bayestar_conditional_cdf(d_max, mu, sigma)` evaluating the exact analytical integral $I(d_{\max};\mu,\sigma)/I(\infty;\mu,\sigma)$ via double-precision Cody (1969) `erfc` (with a positive-integrand Simpson fallback for extreme $\mu < -5\sigma$ to prevent tail cancellation), and wired it into `coverage_3d` and `coverage_3d_variable`.
   - When `skymap` localization (`6c71beb`) is active on `SimulationPipeline`, suppressed the $4\pi$ full-sky comoving $\langle VT \rangle$ fallback (`effective_vt_gpc3_yr = 0.0`, `detections_total = 0.0`, `detections_per_year = 0.0`) so `overall_efficiency` cleanly reports the 3D skymap-weighted counterpart detection probability without fabricating an all-sky volumetric rate forecast.

2. **`run_too_simulation` instrument FoV, Galactic dust, folded `inclination_EM`, and `t_exp` wiring (`76923fa`)**:
   - `run_too_simulation` previously constructed `SurveyStore::new(observations, 64)` without `.with_instrument(strategy.instrument())` (falling back to a $1.75^\circ$ cone radius even for wide-field strategies such as ULTRASAT's $204\text{ deg}^2$, $r = 8.06^\circ$ FoV or ZTF's 64-quadrant footprint), left `instance.mw_extinction_av` at the pre-override random sky draw, only inserted raw `"inclination"` $\in [0, \pi]$ without folding `"inclination_EM"` into $[0, \pi/2]$ for axisymmetric `Bu2026` surrogates, and called `evaluate_detection` without `Some(instance.t_exp)` (preventing `early_detection_fast_days` from triggering).
   - Attached `.with_instrument(strategy.instrument())`, updated `tile_localization` grid pitch from `0.9 * sqrt(A)` to inscribed-circle-safe `0.75 * sqrt(A)` ($< \sqrt{2/\pi}\sqrt{A} \approx 0.798\sqrt{A}$, eliminating the 4-corner diagonal blind hole at the trigger center on even $2\times 2$ mosaics), recomputed `mw_extinction_av(event.ra, event.dec)`, populated both `"inclination"` and folded `"inclination_EM"` via $\iota_{\rm EM} = \min(\iota \bmod \pi, \pi - (\iota \bmod \pi))$, used `model.max_phase_days_for_instance(&instance)`, called `evaluate_detection_seeded_with_photometry(..., Some(instance.t_exp), ...)` + `apply_post_detection_cuts`, and enabled `PyBlastwaveModel` / `PyParametricModel` in Python `run_too_simulation`.

3. **`SurveyStore::query_with_radius` wide-cone lookup (`088879a`)**:
   - Replaced the single-pixel + 8-neighbor `self.spatial_index.query(coord.ra, coord.dec)` call ($\sim 1.8^\circ$ span at `nside = 64`) in `SurveyStore::query_with_radius` with `self.spatial_index.query_cone(coord.ra, coord.dec, radius_deg)` followed by exact `coord.separation(&obs.coord) <= radius_deg`.

4. **Multi-population unique `population_labels`, per-population `efficiency_grids`, and `pre_survey_padding_days` (`76923fa`, `088879a`)**:
   - Added `PopulationGenerator::population_label()`, implemented `PopulationGenerator` on `TransientPopulation`, added `add_labeled_population` / `population_labels` (plus `(label, population)` 2-tuple support in Python `SimulationPipeline`), and stored per-population `efficiency_grids` keyed by resolved label (with full `save_result`/`load_result` serialization support in `python/survey_sim/serialization.py`) so multiple populations sharing a `TransientType` (e.g. BNS and NSBH kilonovae) use distinct models, `RateSummary` entries, and `EfficiencyGrid`s without overwriting one another.
   - Added `pre_survey_padding_days` (default `0.0`), extending explosion-time draws to `[survey.mjd_min - pad, survey.mjd_max]` and scaling the Horvitz–Thompson $\langle VT \rangle$ injection duration to $T_{\rm inj} = (\mathrm{mjd\_max} - (\mathrm{mjd\_min} - \mathrm{pad})) / 365.25$ so transients exploding prior to survey start and detected during the survey are captured without boundary undercounting.

## Literature & Reference Codebases

- **3D gravitational-wave skymap distance posteriors**:
   - Singer, L. P. et al. (2016), *ApJS*, 226, 10 (`arXiv:1603.07333`, *Going the Distance*), Eqs. (2) & (5), and Singer, L. P. ([`lpsinger/ligo.skymap`](https://github.com/lpsinger/ligo.skymap), `ligo.skymap.distance.conditional_cdf` / `moments_to_parameters`) — volume-weighted Gaussian distance ansatz $p(r \mid n_i) = N_i r^2 \mathcal{N}(r; \mu_i, \sigma_i)$ and analytical moment/CDF integrals.
   - Cody, W. J. (1969), *Math. Comp.*, 23, 631 — rational Chebyshev approximations for `erf` / `erfc`.
- **Target-of-Opportunity follow-up strategies & observing scenarios**:
   - Andreoni, I., Margutti, R. et al. (2024), `arXiv:2411.04793` — Rubin Observatory LSST ToO kilonova follow-up strategies (`RubinGoldToo`, `RubinSilverToo`).
   - Shvartzvald, Y. et al. (2024), *ApJ*, 964, 74 (`arXiv:2304.14482`) — ULTRASAT $204\text{ deg}^2$ wide-field UV ToO capabilities.
   - Kiendrebeogo, R. W. et al. (2023), *ApJ*, 958, 158 (`arXiv:2306.09234`) — LVK O4/O5 observing scenarios (`inclination` convention in $[0, \pi]$).

## Testing

- All 118 non-ignored Rust library unit tests (`118 passed, 3 ignored`) and all 19 integration suites (`cargo test --lib && cargo test --tests`), including `test_bayestar_conditional_cdf_matches_r2_gaussian_quadrature` (`< 10^{-8}` agreement across positive and negative `DISTMU` down to $\mu = -7\sigma$) and `test_query_with_radius_wide_cone` ($8^\circ$ radius at `nside = 64`).
- All 32 Python pytest tests (`pytest python/tests/ -v`), including `test_skymap_too_multipop.py` verifying BAYESTAR $r^2$-weighted `coverage_3d` across $\mu > 0$ and $\mu < 0$, `effective_vt_gpc3_yr == 0.0` suppression under `skymap=` localization, ULTRASAT $204\text{ deg}^2$ ToO recovery with folded `inclination_EM` and `early_detection_fast_days`, distinct BNS vs. NSBH kilonova models/efficiency grids via labeled populations (plus `save_result`/`load_result` `efficiency_grids` roundtrip), and analytical `28 / 19` $\langle VT \rangle$ boundary recovery under `pre_survey_padding_days`.
