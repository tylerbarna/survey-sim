# Tier-2 & Companion Upstream PR Handoff Playbook

> **Note**: Do **NOT** open a PR from `scratch/tier2-pr-handoff`. This throwaway branch exists solely to transport the finalized literature-cited PR descriptions, companion repo patches, and submission instructions across machines while keeping all feature branches 100% clean of handoff files.

---

## Quick Agent Prompt (Copy-Paste on Another Machine)

```text
Fetch `origin/scratch/tier2-pr-handoff` in `survey-sim` (fork `tylerbarna/survey-sim`, upstream `nuclear-multimessenger-astronomy/survey-sim`) and read `.tier2_handoff/HANDOFF_AGENT_PROMPT.md` plus `.tier2_handoff/pr_messages/*.md` without checking out handoff files onto any feature branch:

  git fetch origin \
    +refs/heads/scratch/tier2-pr-handoff:refs/remotes/origin/scratch/tier2-pr-handoff \
    +refs/heads/fix/tde-kcorrection-and-metzger-lock:refs/remotes/origin/fix/tde-kcorrection-and-metzger-lock \
    +refs/heads/fix/blastwave-argus-grb-and-stacking:refs/remotes/origin/fix/blastwave-argus-grb-and-stacking \
    +refs/heads/fix/skymap-too-and-multipop-pipeline:refs/remotes/origin/fix/skymap-too-and-multipop-pipeline
  git show origin/scratch/tier2-pr-handoff:.tier2_handoff/HANDOFF_AGENT_PROMPT.md

Follow the submission instructions in `HANDOFF_AGENT_PROMPT.md` for whichever Tier-2 or companion PRs I ask you to submit. Keep commits and PR messages free of AI attribution or `Co-Authored-By` trailers, assign `tylerbarna`, request review from `mcoughlin` (plus `antoine-le-calloch` on PRs 6 and 7), and run the Rust + Python test suites before opening each PR.
```

---

## 1. Submitted Tier-1 PR Stack (`nuclear-multimessenger-astronomy/survey-sim`)

All four Tier-1 PRs have already been validated, pushed to `tylerbarna/survey-sim`, and opened in sequence:

1. **PR #24** — `fix/parametric-onset-and-sniib-two-component` (`af2175e`, base `main` `ce0edbe`)
   - URL: https://github.com/nuclear-multimessenger-astronomy/survey-sim/pull/24
   - Assignee: `tylerbarna` | Reviewer: `mcoughlin`
   - Stored message: `.tier2_handoff/pr_messages/tier1_pr1_parametric_onset_and_sniib.md`
2. **PR #25** — `fix/survey-footprints-and-ztf-boom` (`856314c`, stacked on `#24`)
   - URL: https://github.com/nuclear-multimessenger-astronomy/survey-sim/pull/25
   - Assignee: `tylerbarna` | Reviewers: `mcoughlin`, `antoine-le-calloch`
   - Stored message: `.tier2_handoff/pr_messages/tier1_pr2_survey_footprints_and_ztf_boom.md`
3. **PR #26** — `fix/fiesta-redshift-salt3-and-dust` (`1424af8`, stacked on `#25`)
   - URL: https://github.com/nuclear-multimessenger-astronomy/survey-sim/pull/26
   - Assignee: `tylerbarna` | Reviewers: `mcoughlin`, `antoine-le-calloch`
   - Stored message: `.tier2_handoff/pr_messages/tier1_pr3_fiesta_redshift_salt3_and_dust.md`
4. **PR #27** — `fix/detection-noise-pruning-unbinned-vt` (`e73caad`, stacked on `#26`)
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
- **Submit command** (when instructed; run `git show` from the `survey-sim` clone after `git fetch origin scratch/tier2-pr-handoff`):
  ```bash
  git show origin/scratch/tier2-pr-handoff:.tier2_handoff/pr_messages/companion1_fiestaem_csm_wind_photosphere.md > /tmp/companion1_fiestaem_csm_wind_photosphere.md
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
- **Submit command** (when instructed; run `git show` from the `survey-sim` clone after `git fetch origin scratch/tier2-pr-handoff`):
  ```bash
  git show origin/scratch/tier2-pr-handoff:.tier2_handoff/pr_messages/companion2_lightcurve_fitting_metzger_afterglow.md > /tmp/companion2_lightcurve_fitting_metzger_afterglow.md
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

All three Tier-2 branches are pushed cleanly to `origin` (`tylerbarna/survey-sim`) with zero handoff files:

### Tier-2 PR 5 — `fix/tde-kcorrection-and-metzger-lock`
- **Fork branch**: `tylerbarna/survey-sim` → `fix/tde-kcorrection-and-metzger-lock` (`086ee84`, branched off Tier-1 PR #27 `e73caad`)
- **PR message**: `.tier2_handoff/pr_messages/tier2_pr5_tde_kcorrection_and_metzger.md`
- **PR title**: `Fix Hogg+2002 K-corrections, Karmen+2026 TDE rate physics, cosmic rate evolution, and multi-shell Metzger KN`
- **Assignee / Reviewers**: `--assignee tylerbarna --reviewer mcoughlin`
- **Post-Companion-2 note**: `src/lightcurve/parametric.rs` already embeds `metzger_kn_mags_multishell` so `survey-sim` works immediately without pointing `Cargo.toml` at a fork. Once Companion 2 merges into `boom-astro/lightcurve-fitting:main`, run `cargo update -p lightcurve-fitting` on this branch if desired to lock the upstream commit in `Cargo.lock`.
- **Stack-note cleanup on rebase**: Once `#24`–`#27` merge and `fix/tde-kcorrection-and-metzger-lock` is rebased directly onto `upstream/main`, drop the `> **Stack note**:` line from `/tmp/tier2_pr5.md` before calling `gh pr create`.
- **Rebase & submit commands** (once PRs #24–#27 merge, or stacked directly):
  ```bash
  git fetch upstream main
  git checkout fix/tde-kcorrection-and-metzger-lock
  git show origin/scratch/tier2-pr-handoff:.tier2_handoff/pr_messages/tier2_pr5_tde_kcorrection_and_metzger.md > /tmp/tier2_pr5.md
  # If #24-#27 are merged into upstream/main, rebase cleanly onto upstream/main, push, and drop the Stack note line:
  # git rebase --onto upstream/main e73caad fix/tde-kcorrection-and-metzger-lock
  # git push --force-with-lease origin fix/tde-kcorrection-and-metzger-lock
  # python3 -c 'import pathlib, re; p = pathlib.Path("/tmp/tier2_pr5.md"); p.write_text(re.sub(r"\n> \*\*Stack note\*\*:[^\n]*\n", "", p.read_text()))'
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
- **Fork branch**: `tylerbarna/survey-sim` → `fix/blastwave-argus-grb-and-stacking` (`7126f03`, branched off Tier-1 PR #27 `e73caad`; merges cleanly with PR 5 with zero conflicts)
- **PR message**: `.tier2_handoff/pr_messages/tier2_pr6_blastwave_argus_grb_and_stacking.md`
- **PR title**: `Align multi-band Blastwave indices, single-tile Argus FoV, OnAxisGrb rate scaling, and per-timescale stacking`
- **Assignee / Reviewers**: `--assignee tylerbarna --reviewer mcoughlin,antoine-le-calloch` (touches `py_survey.rs` `fov_radius_deg` and `py_pipeline.rs` interacting with `6c71beb` PR #22)
- **Pre-submission `tests/test_detection.rs` note**: `tests/test_detection.rs::test_rolling_window_preserves_snr_tiers_and_explosion_filter` (lines 288–308, not run by `.github/workflows/ci.yml` but executed by `cargo test --tests`) still contains `let multiplier = if stacked { 2 } else { 1 };` asserting the pre-PR 6 raw+stacked concatenation double-counting (`// Detection includes both raw observations and stacks, so each eligible point counts twice`). When rebasing `fix/blastwave-argus-grb-and-stacking` before opening PR 6, update `multiplier` to `1` in `tests/test_detection.rs` (and amend the commit) so all 19 integration test suites pass under `cargo test --tests`.
- **Stack-note cleanup on rebase**: Once `#24`–`#27` merge and `fix/blastwave-argus-grb-and-stacking` is rebased directly onto `upstream/main`, drop the `> **Stack note**:` line from `/tmp/tier2_pr6.md` before calling `gh pr create`.
- **Rebase & submit commands** (once PRs #24–#27 merge, or stacked directly):
  ```bash
  git fetch upstream main
  git checkout fix/blastwave-argus-grb-and-stacking
  git show origin/scratch/tier2-pr-handoff:.tier2_handoff/pr_messages/tier2_pr6_blastwave_argus_grb_and_stacking.md > /tmp/tier2_pr6.md
  # If #24-#27 are merged into upstream/main, rebase cleanly onto upstream/main, push, and drop the Stack note line:
  # git rebase --onto upstream/main e73caad fix/blastwave-argus-grb-and-stacking
  # git push --force-with-lease origin fix/blastwave-argus-grb-and-stacking
  # python3 -c 'import pathlib, re; p = pathlib.Path("/tmp/tier2_pr6.md"); p.write_text(re.sub(r"\n> \*\*Stack note\*\*:[^\n]*\n", "", p.read_text()))'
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
- **Fork branch**: `tylerbarna/survey-sim` → `fix/skymap-too-and-multipop-pipeline` (`51c5fda`, stacked on Tier-2 PR 6 `7126f03`)
- **PR message**: `.tier2_handoff/pr_messages/tier2_pr7_skymap_too_and_multipop.md`
- **PR title**: `Fix BAYESTAR 3D skymap CDF and skymap <VT>, ToO instrument/inclination wiring, and multi-population pipeline labels`
- **Assignee / Reviewers**: `--assignee tylerbarna --reviewer mcoughlin,antoine-le-calloch` (touches `skymap.rs` and `py_pipeline.rs` skymap `<VT>` from `6c71beb` PR #22)
- **Post-PR 5 Rebase Note**: When rebasing PR 7 onto `upstream/main` after PR 5 (`086ee84`) and PR 6 (`7126f03`) merge (`git rebase --onto upstream/main <pr6_base_sha> fix/skymap-too-and-multipop-pipeline`, using `7126f03` or the updated PR 6 tip if `tests/test_detection.rs` was amended):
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
- **Stack-note cleanup on rebase**: Once `#24`–`#27` and `fix/blastwave-argus-grb-and-stacking` merge and `fix/skymap-too-and-multipop-pipeline` is rebased directly onto `upstream/main`, drop the `> **Stack note**:` line from `/tmp/tier2_pr7.md` before calling `gh pr create` (or if opened after `#24`–`#27` merge while `fix/blastwave-argus-grb-and-stacking` is still open as `#<PR6>`, update the `> **Stack note**:` line to reference only `#<PR6>`).
- **Rebase & submit commands**:
  ```bash
  git fetch upstream main
  git checkout fix/skymap-too-and-multipop-pipeline
  git show origin/scratch/tier2-pr-handoff:.tier2_handoff/pr_messages/tier2_pr7_skymap_too_and_multipop.md > /tmp/tier2_pr7.md
  # If #24-#27 and PR 6 (7126f03) are merged into upstream/main, rebase onto upstream/main (see Post-PR 5 Rebase Note), push, and drop the Stack note line:
  # git rebase --onto upstream/main 7126f03 fix/skymap-too-and-multipop-pipeline
  # git push --force-with-lease origin fix/skymap-too-and-multipop-pipeline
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
