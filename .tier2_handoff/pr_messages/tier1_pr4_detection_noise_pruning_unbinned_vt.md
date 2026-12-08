## Summary

> **Stack note**: Stacked on top of #24, #25, and #26 (`fix/fiesta-redshift-salt3-and-dust`). Please merge in sequence (#24 → #25 → #26 → this PR).

This PR introduces seeded linear sky-flux Gaussian noise prior to $5\sigma/3\sigma$ detection thresholding and weighted least-squares rise/fade rate fitting, makes the pre-evaluation detectability gate (`is_potentially_detectable_with_model`) model-aware with zero false negatives across `Fiesta*`, `MetzgerKN`, `Blastwave`, and stacked runs, replaces the 20-bin coarse `EfficiencyGrid` rate integral with an exact unbinned Horvitz–Thompson Monte Carlo $\langle VT \rangle$ estimator, fixes `rate_summaries` float truncation in `save_result(..., truncate=True)`, unifies pure-Rust and Python pipeline post-detection cuts, and exposes `SupernovaIbcPopulation` and `AfterglowPopulation` to Python.

## Issues & Fixes

1. **Seeded linear sky-flux Gaussian noise before SNR thresholding & WLS rate fitting (`088879a`, `f038206`, `6c71beb`)**:
   - `evaluate_detection` previously compared noiseless model magnitudes against $5\sigma$ limiting depths ($m_{\rm true} < m_{5\sigma}$), omitting Eddington/Malmquist threshold scatter near $5\sigma$ and fitting boom-style WLS rise/fade slopes to noiseless curves, while `py_pipeline.rs` subsequently generated post-hoc magnitude-space Gaussian perturbations using a seed independent of `SimulationPipeline.seed`.
   - Added `evaluate_detection_seeded_with_photometry` (with optional `DetectionCriteria(noiseless=True)` toggle for analytic comparisons), drawing per-visit linear sky-flux noise $f_{\rm obs} = f_{\rm true} + \mathcal{N}(0, \sigma_f^2)$ in $\mu\mathrm{Jy}$ with $\sigma_f = f_{5\sigma}/5$ (evaluated at position-dependent `survey.depth_at(oi, &inst.coord)`) *before* $5\sigma/3\sigma$ SNR thresholding and WLS rise/fade fitting, seeded deterministically from `(pipeline.seed, pop_idx, instance_idx)` via SplitMix64.
   - Unified Phase 3 detection and Phase 4 `DetectedSource` photometry onto the single per-visit sky-flux realization, adding `ra`, `dec`, `mw_extinction_av`, `host_extinction_av`, and `model_mags` getters (plus JSON serialization roundtrip) while preserving the existing 4-tuple `photometry()` API.

2. **Disabling rise or fade rate requirements cleanly when threshold $\le 0.0$ (`088879a`)**:
   - In `evaluate_detection_slice`, `best_rise >= criteria.min_rise_rate` evaluated `0.0 >= 0.0` as `true` on empty rising segments unless `best_rise > 0.0` was required, while setting `min_rise_rate = 0.0` or `min_fade_rate = 0.0` could still fail when no rising or fading segment existed (e.g., pure post-peak faders).
   - Explicitly gated the rise check on `criteria.min_rise_rate > 0.0` and the fade check on `criteria.min_fade_rate > 0.0`.

3. **Model-aware zero-false-negative `is_potentially_detectable_with_model` gate (`b301044`)**:
   - `is_potentially_detectable` checked `obs_indices.len() < min_detections` (counting the 30-day pre-explosion upper-limit lookback window toward `min_detections`), trusted `instance.peak_abs_mag < -5.0` even for `Fiesta*`, `MetzgerKNModel`, and `BlastwaveModel` (which ignore `instance.peak_abs_mag`, pruning faint-placeholder instances prematurely), omitted redshift $K$-correction headroom for hot thermal / surrogate SEDs, and used a fixed `0.5 mag` margin without accounting for $5\sigma$ upward sky-noise fluctuations or multi-visit stacking depth boosts.
   - Added `LightcurveModel::peak_abs_mag_bound(&self, instance)` (with conservative class ceilings down to `-38.0` for early relativistic GRB optical flashes and a Rayleigh–Jeans $-7.5\log_{10}(1 + z)$ thermal $K$-correction ceiling) and updated `is_potentially_detectable_with_model` to count post-explosion visits `n_post` (`obs.mjd >= instance.t_exp`), query `survey.depth_at`, allow up to $+5\sigma_f$ upward sky-flux scatter when `noiseless == false`, and include a dynamic $1.25\log_{10}(n_{\rm post})$ stacking margin whenever `stack_windows_s` is active.

4. **Exact unbinned Horvitz–Thompson Monte Carlo $\langle VT \rangle$ estimator (`088879a`)**:
   - Both Rust and Python pipelines computed $\langle VT \rangle$ by histogramming events into 20 uniform $z$ bins up to `1.1 * actual_z_max` and integrating midpoints, introducing bin-boundary discretization bias near $z_{\max}$ and noisy empty-bin fluctuations at small $N$.
   - Added `PopulationGenerator::z_max(&self)` and `unbinned_vt_weight(&self, z, cosmo)` across all volumetric populations and switched isotropic comoving runs to the exact unbinned Horvitz–Thompson Monte Carlo estimator:
     $$\langle VT \rangle = \frac{T}{N_{\rm sim}} \sum_{i \in \mathrm{det}} \frac{V_{\rm tot}(z_{\max})}{1 + z_i}$$
     (with $V_{\rm tot} = \int_0^{z_{\max}} \frac{dV_c}{dz}\,dz$, or the evolved $(1 + z)^\gamma \frac{dV_c}{dz}$ sampling normalization for `TdePopulation::from_luminosity_function_evolved`), eliminating redshift-binning bias while retaining the binned `EfficiencyGrid` fallback for skymap-localized (`6c71beb`) or empirical catalog-sampled runs.

5. **`serialization.py` `_truncate_payload` `rate_summaries` precision & pipeline parity (`ccad552`, `088879a`)**:
   - Fixed a missing `continue` after `if k == "rate_summaries": truncated_dict[k] = v` in `_truncate_payload` (`ccad552`), which previously fell through to generic 5-decimal rounding (`round(val, 5)`) and rounded small `effective_vt_gpc3_yr` values ($\lesssim 5\times 10^{-6}\text{ Gpc}^3\text{ yr}$) to `0.0`.
   - Unified `min_galactic_lat` and seeded logistic `spectroscopic_completeness_k` (`apply_post_detection_cuts`) across pure-Rust `SimulationPipeline` and `py_pipeline.rs`, and exposed `SupernovaIbcPopulation`, `AfterglowPopulation`, and kilonova `host_av_*` arguments in `survey_sim`.

## Literature & Reference Codebases

- **Linear sky-flux Gaussian noise & threshold scatter**:
   - Feindt, U. et al. (2019), *JCAP*, 10, 005 ([`ZTF-Team/simsurvey`](https://github.com/ZTF-Team/simsurvey)) and Rigault, M. et al. ([`MickaelRigault/skysurvey`](https://github.com/MickaelRigault/skysurvey)) — linear flux-space sky background noise realization $\sigma_f = f_{5\sigma}/5$ prior to SNR thresholding.
   - Eddington, A. S. (1913), *MNRAS*, 73, 359; Malmquist, K. G. (1922), *Medd. Lunds Astron. Obs.* Ser. I, 100 — flux-threshold selection scatter near survey limiting depth.
- **Unbinned Monte Carlo spacetime volume-time ($\langle VT \rangle$) estimation**:
   - Horvitz, D. G. & Thompson, D. J. (1952), *J. Am. Stat. Assoc.*, 47, 663 — inverse-probability / importance-weighted unbiased population totals.
   - Tiwari, V. (2018), *Class. Quantum Grav.*, 35, 145009 (`arXiv:1712.00482`) — unbinned Monte Carlo injection $\langle VT \rangle$ sensitivity estimation for transient surveys.
- **Spectroscopic completeness**:
   - Perley, D. A. et al. (2020), *ApJ*, 904, 35 (`arXiv:2009.01242`) — ZTF Bright Transient Survey logistic spectroscopic completeness parameterization.

## Testing

- All 116 Rust library unit tests and all 19 Rust integration test targets (`cargo test --lib && cargo test --tests`), including `test_rate_recovery`, `test_population_regression`, and `test_kilonova_imposters`.
- All 25 Python pytest tests (`pytest python/tests/ -v`), including `test_detection_noise_pruning_vt.py` verifying $5\sigma$ sky-flux threshold scatter (`noiseless=False` vs. `noiseless=True`), `DetectedSource` metadata & `model_mags` JSON roundtrip, preservation of `3.14e-7` `effective_vt_gpc3_yr` under `save_result(..., truncate=True)`, `min_rise_rate=0.0` pure-fader acceptance, zero-false-negative detectability pruning on callback models, `< 0.6%` agreement of unbinned $\langle VT \rangle$ with exact flat-$\Lambda\mathrm{CDM}$ numerical integration, and `SupernovaIbcPopulation` / `AfterglowPopulation` execution.
