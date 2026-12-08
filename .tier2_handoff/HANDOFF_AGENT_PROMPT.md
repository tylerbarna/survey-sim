# Tier-2 & Companion Upstream PR Handoff Playbook

> **Note**: Do **NOT** open a PR from `scratch/tier2-pr-handoff`. This throwaway branch exists solely to transport the finalized literature-cited PR descriptions, companion repo patches, and submission instructions across machines while keeping all feature branches 100% clean of handoff files.

---

## Quick Agent Prompt (Copy-Paste on Another Machine)

```text
Fetch `tylerbarna/scratch/tier2-pr-handoff` in `survey-sim` (fork `tylerbarna/survey-sim`, upstream `nuclear-multimessenger-astronomy/survey-sim`) and read `.tier2_handoff/HANDOFF_AGENT_PROMPT.md` plus `.tier2_handoff/pr_messages/*.md` without checking out handoff files onto any feature branch (works regardless of whether `origin` on this machine points to the fork or upstream, or uses `--single-branch`):

  git remote get-url tylerbarna >/dev/null 2>&1 || git remote add tylerbarna https://github.com/tylerbarna/survey-sim.git
  git remote get-url upstream >/dev/null 2>&1 || git remote add upstream https://github.com/nuclear-multimessenger-astronomy/survey-sim.git
  git fetch tylerbarna \
    +refs/heads/scratch/tier2-pr-handoff:refs/remotes/tylerbarna/scratch/tier2-pr-handoff \
    +refs/heads/fix/tde-kcorrection-and-metzger-lock:refs/remotes/tylerbarna/fix/tde-kcorrection-and-metzger-lock \
    +refs/heads/fix/blastwave-argus-grb-and-stacking:refs/remotes/tylerbarna/fix/blastwave-argus-grb-and-stacking \
    +refs/heads/fix/skymap-too-and-multipop-pipeline:refs/remotes/tylerbarna/fix/skymap-too-and-multipop-pipeline
  git fetch upstream +refs/heads/main:refs/remotes/upstream/main
  git show tylerbarna/scratch/tier2-pr-handoff:.tier2_handoff/HANDOFF_AGENT_PROMPT.md

Follow the submission instructions in `HANDOFF_AGENT_PROMPT.md` for whichever Tier-2 or companion PRs I ask you to submit. Keep commits and PR messages free of AI attribution or `Co-Authored-By` trailers, assign `tylerbarna`, request review from `mcoughlin` (plus `antoine-le-calloch` on PRs 6 and 7), and run the Rust + Python test suites before opening each PR.
```

---

## 1. Merged Tier-1 PR Stack (`nuclear-multimessenger-astronomy/survey-sim`)

All four Tier-1 PRs (`#24`–`#27`) have already been validated and merged upstream into `nuclear-multimessenger-astronomy/survey-sim:main` (`3c4c2229176ad164aa73bb924f5a443bdaf0f341`, with `origin/main` fast-forwarded to match):

1. **PR #24** — `fix/parametric-onset-and-sniib-two-component` (`af2175e`, merged into `upstream/main` `3c4c222`)
   - URL: https://github.com/nuclear-multimessenger-astronomy/survey-sim/pull/24
   - Assignee: `tylerbarna` | Reviewer: `mcoughlin`
   - Stored message: `.tier2_handoff/pr_messages/tier1_pr1_parametric_onset_and_sniib.md`
2. **PR #25** — `fix/survey-footprints-and-ztf-boom` (`856314c`, merged into `upstream/main` `3c4c222`)
   - URL: https://github.com/nuclear-multimessenger-astronomy/survey-sim/pull/25
   - Assignee: `tylerbarna` | Reviewers: `mcoughlin`, `antoine-le-calloch`
   - Stored message: `.tier2_handoff/pr_messages/tier1_pr2_survey_footprints_and_ztf_boom.md`
3. **PR #26** — `fix/fiesta-redshift-salt3-and-dust` (`1424af8`, merged into `upstream/main` `3c4c222`)
   - URL: https://github.com/nuclear-multimessenger-astronomy/survey-sim/pull/26
   - Assignee: `tylerbarna` | Reviewers: `mcoughlin`, `antoine-le-calloch`
   - Stored message: `.tier2_handoff/pr_messages/tier1_pr3_fiesta_redshift_salt3_and_dust.md`
4. **PR #27** — `fix/detection-noise-pruning-unbinned-vt` (`e73caad`, merged into `upstream/main` `3c4c222`)
   - URL: https://github.com/nuclear-multimessenger-astronomy/survey-sim/pull/27
   - Assignee: `tylerbarna` | Reviewers: `mcoughlin`, `antoine-le-calloch`
   - Stored message: `.tier2_handoff/pr_messages/tier1_pr4_detection_noise_pruning_unbinned_vt.md`

---

## 2. Prepared Unsubmitted Companion Upstream Branches (Clean on Forks)

### Companion 1 — `fiestaEM` (`nuclear-multimessenger-astronomy/fiestaEM`)
- **Fork branch**: `tylerbarna/fiestaEM` → `fix/csm-wind-photosphere-and-nu-grid` (`25e538e`, branched off `upstream/main` `6ba093c` `v0.3.0`)
- **Backup patch**: `.tier2_handoff/patches/companion1_fiestaem_csm_wind_photosphere.patch`
- **PR message**: `.tier2_handoff/pr_messages/companion1_fiestaem_csm_wind_photosphere.md`
- **PR title**: `Fix CSM wind photosphere sign for eta > 1, extend high-z nu grid, and expose Arnett temperature_floor`
- **Submit command** (when instructed; run from any `survey-sim` clone):
  ```bash
  git remote get-url tylerbarna >/dev/null 2>&1 || git remote add tylerbarna https://github.com/tylerbarna/survey-sim.git
  git fetch tylerbarna +refs/heads/scratch/tier2-pr-handoff:refs/remotes/tylerbarna/scratch/tier2-pr-handoff
  git show tylerbarna/scratch/tier2-pr-handoff:.tier2_handoff/pr_messages/companion1_fiestaem_csm_wind_photosphere.md > /tmp/companion1_fiestaem_csm_wind_photosphere.md
  gh pr create \
    --repo nuclear-multimessenger-astronomy/fiestaEM \
    --base main \
    --head tylerbarna:fix/csm-wind-photosphere-and-nu-grid \
    --title "Fix CSM wind photosphere sign for eta > 1, extend high-z nu grid, and expose Arnett temperature_floor" \
    --body-file /tmp/companion1_fiestaem_csm_wind_photosphere.md \
    --assignee tylerbarna \
    --reviewer mcoughlin
  ```

### Companion 2 — `lightcurve-fitting` (`boom-astro/lightcurve-fitting`)
- **Fork branch**: `tylerbarna/lightcurve-fitting` → `fix/metzger-multishell-and-afterglow-softplus` (`2c9d76d`, branched off `upstream/main` `ce3eb00`; updates CPU `src/parametric.rs`, CUDA `cuda/models_device.h` + `cuda/models.cu`, and Metal `metal/models_device.h` + `metal/models.metal`)
- **Backup patch**: `.tier2_handoff/patches/companion2_lightcurve_fitting_metzger_afterglow.patch`
- **PR message**: `.tier2_handoff/pr_messages/companion2_lightcurve_fitting_metzger_afterglow.md`
- **PR title**: `Implement multi-shell Metzger (2017) kilonova solver with Lambertian pi*B_nu and t_b-scaled Afterglow softplus`
- **Submit command** (when instructed; run from any `survey-sim` clone):
  ```bash
  git remote get-url tylerbarna >/dev/null 2>&1 || git remote add tylerbarna https://github.com/tylerbarna/survey-sim.git
  git fetch tylerbarna +refs/heads/scratch/tier2-pr-handoff:refs/remotes/tylerbarna/scratch/tier2-pr-handoff
  git show tylerbarna/scratch/tier2-pr-handoff:.tier2_handoff/pr_messages/companion2_lightcurve_fitting_metzger_afterglow.md > /tmp/companion2_lightcurve_fitting_metzger_afterglow.md
  gh pr create \
    --repo boom-astro/lightcurve-fitting \
    --base main \
    --head tylerbarna:fix/metzger-multishell-and-afterglow-softplus \
    --title "Implement multi-shell Metzger (2017) kilonova solver with Lambertian pi*B_nu and t_b-scaled Afterglow softplus" \
    --body-file /tmp/companion2_lightcurve_fitting_metzger_afterglow.md \
    --assignee tylerbarna \
    --reviewer mcoughlin
  ```

---

## 3. Prepared Unsubmitted Tier-2 Branches (`nuclear-multimessenger-astronomy/survey-sim`)

All three Tier-2 branches are rebased onto `upstream/main` (`3c4c222`), verified with 0 test failures across all Rust unit/integration suites and Python pytest suites, and pushed cleanly to `tylerbarna/survey-sim` with zero handoff files.

> **Recommended merge order**: PR 5 (`11685aa`) and PR 6 (`7e00680`) sit independently on `upstream/main` (`3c4c222`) and merge cleanly together in either order with zero conflicts and 100% passing tests. Merge PR 5 and PR 6 first, then rebase PR 7 (`f476c92`, stacked on PR 6 `7e00680`) onto `upstream/main` using the **Post-PR 5 Rebase Note** below. (If PR 6 and PR 7 ever merge *before* PR 5, rebasing PR 5 onto `upstream/main` via `git rebase --onto upstream/main 3c4c222 fix/tde-kcorrection-and-metzger-lock` requires the exact same 3-file resolution in `src/population/mod.rs` — **which auto-merges silently without conflict markers, so manually add `TransientPopulation::rate_evolution`!** — plus `src/pipeline/mod.rs` and `python/src/py_pipeline.rs`, pushing to `tylerbarna`.)

### Tier-2 PR 5 — `fix/tde-kcorrection-and-metzger-lock`
- **Fork branch**: `tylerbarna/survey-sim` → `fix/tde-kcorrection-and-metzger-lock` (`11685aa`, rebased directly onto `upstream/main` `3c4c222`)
- **PR message**: `.tier2_handoff/pr_messages/tier2_pr5_tde_kcorrection_and_metzger.md` (already free of obsolete `#24`–`#27` stack notes)
- **PR title**: `Fix Hogg+2002 K-corrections, Karmen+2026 TDE rate physics, cosmic rate evolution, and multi-shell Metzger KN`
- **Assignee / Reviewers**: `--assignee tylerbarna --reviewer mcoughlin`
- **Post-Companion-2 note**: `src/lightcurve/parametric.rs` already embeds `metzger_kn_mags_multishell` so `survey-sim` works immediately without pointing `Cargo.toml` at a fork. Once Companion 2 merges into `boom-astro/lightcurve-fitting:main`, run `cargo update -p lightcurve-fitting` on this branch if desired to lock the upstream commit in `Cargo.lock`.
- **Submit commands** (when instructed):
  ```bash
  git remote get-url tylerbarna >/dev/null 2>&1 || git remote add tylerbarna https://github.com/tylerbarna/survey-sim.git
  git remote get-url upstream >/dev/null 2>&1 || git remote add upstream https://github.com/nuclear-multimessenger-astronomy/survey-sim.git
  git fetch upstream +refs/heads/main:refs/remotes/upstream/main
  git fetch tylerbarna \
    +refs/heads/scratch/tier2-pr-handoff:refs/remotes/tylerbarna/scratch/tier2-pr-handoff \
    +refs/heads/fix/tde-kcorrection-and-metzger-lock:refs/remotes/tylerbarna/fix/tde-kcorrection-and-metzger-lock
  git checkout -B fix/tde-kcorrection-and-metzger-lock tylerbarna/fix/tde-kcorrection-and-metzger-lock
  git show tylerbarna/scratch/tier2-pr-handoff:.tier2_handoff/pr_messages/tier2_pr5_tde_kcorrection_and_metzger.md > /tmp/tier2_pr5.md
  gh pr create \
    --repo nuclear-multimessenger-astronomy/survey-sim \
    --base main \
    --head tylerbarna:fix/tde-kcorrection-and-metzger-lock \
    --title "Fix Hogg+2002 K-corrections, Karmen+2026 TDE rate physics, cosmic rate evolution, and multi-shell Metzger KN" \
    --body-file /tmp/tier2_pr5.md \
    --assignee tylerbarna \
    --reviewer mcoughlin
  ```

### Tier-2 PR 6 — `fix/blastwave-argus-grb-and-stacking`
- **Fork branch**: `tylerbarna/survey-sim` → `fix/blastwave-argus-grb-and-stacking` (`7e00680`, rebased directly onto `upstream/main` `3c4c222`; includes `multiplier = 1` in `tests/test_detection.rs` so all 19 `cargo test --tests` integration suites pass out of the box; merges cleanly with PR 5 `11685aa` with zero conflicts)
- **PR message**: `.tier2_handoff/pr_messages/tier2_pr6_blastwave_argus_grb_and_stacking.md` (already free of obsolete `#24`–`#27` stack notes)
- **PR title**: `Align multi-band Blastwave indices, single-tile Argus FoV, OnAxisGrb rate scaling, and per-timescale stacking`
- **Assignee / Reviewers**: `--assignee tylerbarna --reviewer mcoughlin,antoine-le-calloch` (touches `py_survey.rs` `fov_radius_deg` and `py_pipeline.rs` interacting with `6c71beb` PR #22)
- **Submit commands** (when instructed):
  ```bash
  git remote get-url tylerbarna >/dev/null 2>&1 || git remote add tylerbarna https://github.com/tylerbarna/survey-sim.git
  git remote get-url upstream >/dev/null 2>&1 || git remote add upstream https://github.com/nuclear-multimessenger-astronomy/survey-sim.git
  git fetch upstream +refs/heads/main:refs/remotes/upstream/main
  git fetch tylerbarna \
    +refs/heads/scratch/tier2-pr-handoff:refs/remotes/tylerbarna/scratch/tier2-pr-handoff \
    +refs/heads/fix/blastwave-argus-grb-and-stacking:refs/remotes/tylerbarna/fix/blastwave-argus-grb-and-stacking
  git checkout -B fix/blastwave-argus-grb-and-stacking tylerbarna/fix/blastwave-argus-grb-and-stacking
  git show tylerbarna/scratch/tier2-pr-handoff:.tier2_handoff/pr_messages/tier2_pr6_blastwave_argus_grb_and_stacking.md > /tmp/tier2_pr6.md
  gh pr create \
    --repo nuclear-multimessenger-astronomy/survey-sim \
    --base main \
    --head tylerbarna:fix/blastwave-argus-grb-and-stacking \
    --title "Align multi-band Blastwave indices, single-tile Argus FoV, OnAxisGrb rate scaling, and per-timescale stacking" \
    --body-file /tmp/tier2_pr6.md \
    --assignee tylerbarna \
    --reviewer mcoughlin,antoine-le-calloch
  ```

### Tier-2 PR 7 — `fix/skymap-too-and-multipop-pipeline`
- **Fork branch**: `tylerbarna/survey-sim` → `fix/skymap-too-and-multipop-pipeline` (`f476c92`, stacked on Tier-2 PR 6 `7e00680`)
- **PR message**: `.tier2_handoff/pr_messages/tier2_pr7_skymap_too_and_multipop.md` (contains `> **Stack note**: Stacked on top of \`fix/blastwave-argus-grb-and-stacking\`.`)
- **PR title**: `Fix BAYESTAR 3D skymap CDF and skymap <VT>, ToO instrument/inclination wiring, and multi-population pipeline labels`
- **Assignee / Reviewers**: `--assignee tylerbarna --reviewer mcoughlin,antoine-le-calloch` (touches `skymap.rs` and `py_pipeline.rs` skymap `<VT>` from `6c71beb` PR #22)
- **Post-PR 5 Rebase Note**: When rebasing PR 7 onto `upstream/main` after PR 5 (`11685aa`) and PR 6 (`7e00680`) merge (`git rebase --onto upstream/main 7e00680 fix/skymap-too-and-multipop-pipeline`):
  1. In `src/population/mod.rs` (`impl PopulationGenerator for TransientPopulation`) — **auto-merges without conflict markers, so inspect and edit manually before `git rebase --continue`**: forward `fn rate_evolution(&self, z: f64) -> f64 { self.generator.rate_evolution(z) }`.
  2. In `src/pipeline/mod.rs`: git mis-anchors PR 5's hunk inside `let det_yr = if self.survey.duration_years > 0.0 { ... } else { <CONFLICT> }` of the `else if let Some(effective_vt) = unbinned_vt_opt` branch while leaving PR 7's outer `else` block calling `compute_rate` / `recover_rate` (removed from `use crate::efficiency::rates::{...}` by PR 5). Keep `0.0` in `unbinned_vt_opt`'s `else` branch, and replace the outer binned `else` block with:
     ```rust
     let unit_rate = compute_rate_with_evolution(
         &eff_vs_z,
         1.0,
         omega_full_sky,
         &self.cosmology,
         |z| pop.rate_evolution(z),
     );
     let effective_vt = unit_rate * injection_duration_years;
     let det_total = pop.volumetric_rate() * effective_vt;
     let det_yr = if self.survey.duration_years > 0.0 {
         det_total / self.survey.duration_years
     } else {
         0.0
     };
     let rec =
         Some(recover_rate_from_vt(effective_vt, det_total, pop.volumetric_rate()));
     (det_yr, det_total, rec)
     ```
  3. In `python/src/py_pipeline.rs`: `eff_vs_z` is already hoisted above `if skymap.is_some()` by PR 7, so resolve the conflicted binned `else` branch to:
     ```rust
     compute_rate_with_evolution(&eff_vs_z, 1.0, omega_full_sky, &cosmo, |z| {
         pop.rate_evolution(z)
     }) * injection_duration_years
     ```
- **Stack-note cleanup on rebase**: If opened while `fix/blastwave-argus-grb-and-stacking` is open as `#<PR6>`, optionally update the `> **Stack note**:` line in `/tmp/tier2_pr7.md` to reference `#<PR6> (\`fix/blastwave-argus-grb-and-stacking\`)`. Once `fix/blastwave-argus-grb-and-stacking` (`7e00680`) merges and `fix/skymap-too-and-multipop-pipeline` is rebased directly onto `upstream/main`, drop the `> **Stack note**:` line from `/tmp/tier2_pr7.md` before calling `gh pr create`.
- **Rebase & submit commands**:
  ```bash
  git remote get-url tylerbarna >/dev/null 2>&1 || git remote add tylerbarna https://github.com/tylerbarna/survey-sim.git
  git remote get-url upstream >/dev/null 2>&1 || git remote add upstream https://github.com/nuclear-multimessenger-astronomy/survey-sim.git
  git fetch upstream +refs/heads/main:refs/remotes/upstream/main
  git fetch tylerbarna \
    +refs/heads/scratch/tier2-pr-handoff:refs/remotes/tylerbarna/scratch/tier2-pr-handoff \
    +refs/heads/fix/blastwave-argus-grb-and-stacking:refs/remotes/tylerbarna/fix/blastwave-argus-grb-and-stacking \
    +refs/heads/fix/skymap-too-and-multipop-pipeline:refs/remotes/tylerbarna/fix/skymap-too-and-multipop-pipeline
  git checkout -B fix/skymap-too-and-multipop-pipeline tylerbarna/fix/skymap-too-and-multipop-pipeline
  git show tylerbarna/scratch/tier2-pr-handoff:.tier2_handoff/pr_messages/tier2_pr7_skymap_too_and_multipop.md > /tmp/tier2_pr7.md
  # If PR 6 (7e00680) is already merged into upstream/main, rebase onto upstream/main (see Post-PR 5 Rebase Note if PR 5 11685aa also merged), push to tylerbarna, and drop the Stack note line:
  # git rebase --onto upstream/main 7e00680 fix/skymap-too-and-multipop-pipeline
  # git push --force-with-lease tylerbarna fix/skymap-too-and-multipop-pipeline
  # python3 -c 'import pathlib, re; p = pathlib.Path("/tmp/tier2_pr7.md"); p.write_text(re.sub(r"\n> \*\*Stack note\*\*:[^\n]*\n", "", p.read_text()))'
  gh pr create \
    --repo nuclear-multimessenger-astronomy/survey-sim \
    --base main \
    --head tylerbarna:fix/skymap-too-and-multipop-pipeline \
    --title "Fix BAYESTAR 3D skymap CDF and skymap <VT>, ToO instrument/inclination wiring, and multi-population pipeline labels" \
    --body-file /tmp/tier2_pr7.md \
    --assignee tylerbarna \
    --reviewer mcoughlin,antoine-le-calloch
  ```

---

## 4. Verification Commands Before Any Rebase / Submission

```bash
cargo test --lib
cargo test --tests
maturin develop --release --manifest-path python/Cargo.toml
pytest python/tests/ -v
```
