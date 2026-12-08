## Summary

Following up on #23 (`29fd5f6`), this PR completes parametric template onset/peak handling, bolometric K-correction consistency for `ParametricModel`'s `MetzgerKN` branch, and two-component shock-cooling + $^{56}\mathrm{Ni}/^{56}\mathrm{Co}$ diffusion light curves for Type IIb supernovae (`SupernovaIIbPopulation` + `FiestaShockCoolingModel`).

## Issues & Fixes

1. **Type II supernova (`SupernovaII`) Villar onset timing (`19aec02`, `29fd5f6`)**:
   - `SupernovaII` remained on `t0 = 0` in `build_villar_params` after `SupernovaIa`, `SupernovaIbc`, and `SupernovaIax` switched to `villar_t0_for_onset(1e-2, ...)` in `19aec02`, leaving non-negligible pre-explosion logistic-tail flux at `t = t_exp` ($\sim 1.7\text{ mag}$ below peak for plateau rises $\tau_{\rm rise} \sim 7\text{ d}$).
   - Fixed by routing `TransientType::SupernovaII` through `villar_t0_for_onset(1e-2, beta, log_gamma, log_tau_rise, log_tau_fall)` so all Villar supernova families start uniformly at $1\%$ of peak flux at `t = t_exp`.

2. **TDE default rest-frame evaluation window (`44556bf`, `6ad284b`, `29fd5f6`)**:
   - `ParametricModel::default_max_phase_for_model(SviModelName::Tde)` and `PyParametricModel` defaulted to `100.0` rest-frame days, truncating power-law TDE fallback decays ($(1 + t/\tau_{\rm fall})^{-\alpha}$ with $\alpha \approx 5/3$ and $\tau_{\rm fall} \sim 20\text{–}60\text{ d}$) while still near peak or mid-decline.
   - Extended the default `Tde` rest-frame evaluation horizon to `365.0` days across Rust and Python bindings while keeping explicit `max_phase_days` overrides intact.

3. **Bolometric $(1 + z)$ flux-density bandwidth dilution in `ParametricModel::evaluate_metzger` (`29fd5f6`)**:
   - `ParametricModel::evaluate_metzger` shifted blackbody evaluation frequencies to the rest frame ($\nu_{\rm rest} = \nu_{\rm obs}(1 + z)$) via `lightcurve_fitting::metzger_kn_mags` without applying the $-2.5\log_{10}(1 + z)$ bandwidth compression factor (`k_correction_bolometric(z)`), unlike standalone `MetzgerKNModel`.
   - Added `k_correction_bolometric(instance.z)` in `ParametricModel::evaluate_metzger` so both kilonova paths agree across redshift.

4. **Sub-day `Afterglow` break timescale & multi-scale peak/onset grid resolution (`19aec02`, `29fd5f6`)**:
   - When `lightcurve_fitting::eval_model_flux(SviModelName::Afterglow, ...)` evaluates $t_{\rm eff} = \mathrm{softplus}(t - t_0)$ with a 1-day softplus scale, sub-day jet/deceleration breaks ($t_b \ll 1\text{ d}$) were smoothed out ($\mathrm{softplus}(0) = \ln 2 \approx 0.693\text{ d} \gg t_b$), and coarse uniform search grids could step over narrow peaks.
   - Added an exact $t_b$-scaled broken-power-law helper (`0.05 * t_b * softplus((t - t0) / (0.05 * t_b)) + 1e-6`) for `Afterglow` inside `ParametricModel`, plus knot-anchored multi-scale log + linear grids with multi-basin golden-section refinement in `villar_peak`, `model_peak_flux`, and `solve_t0_for_onset`.

5. **Two-component SN IIb shock-cooling + $^{56}\mathrm{Ni}/^{56}\mathrm{Co}$ diffusion light curves (`7b068da`, `2d1743f`)**:
   - `FiestaShockCoolingModel` evaluated only the Piro, Haynie & Yao (2021) envelope shock-cooling phase over `[0.01, 20.0]` days with no H/He recombination temperature floor, causing bolometric temperature to cool unphysically below $1000\text{ K}$ and optical ($g/r/i$) emission to drop below $+30\text{ mag}$ by $\sim 3.5\text{ d}$ while missing the secondary $\sim 15\text{–}25\text{ d}$ $^{56}\mathrm{Ni}$-powered peak characteristic of double-peaked SNe IIb (e.g., SN 1993J, SN 2011dh, SN 2016gkg).
   - Extended `FiestaShockCoolingModel` over `0.005–60.0 d` (240 geomspace nodes) with a `5000 K` photospheric recombination floor (`temperature_floor=5000.0`) and default `include_ni56=True` linear flux summation (`F_tot = F_sc + F_ni`, `m = -2.5 log10(10^(-0.4 m_sc) + 10^(-0.4 m_ni))`) combining `ShockCoolingModel` with modified `ArnettModel(modified=True)` (including gamma-ray escape trapping $1 - \exp[-(t_0/t)^2]$), alongside empirical SN IIb `(log10_mni, tau_m, v_phot, t_0)` population draws in `SupernovaIIbPopulation` and pure-Python fallback parity.

## Literature & Reference Codebases

- **SN IIb two-component shock-cooling + $^{56}\mathrm{Ni}$ diffusion & recombination floor**:
   - Piro, A. L., Haynie, A., & Yao, Y. (2021), *ApJ*, 909, 209 (`arXiv:2007.08543`) — extended-envelope shock-cooling luminosity and photospheric radius evolution.
   - Arnett, W. D. (1982), *ApJ*, 253, 785 — analytic $^{56}\mathrm{Ni} \to {}^{56}\mathrm{Co} \to {}^{56}\mathrm{Fe}$ homologous diffusion model (note Khatami, D. K. & Kasen, D. 2019, *ApJ*, 878, 56 regarding peak-time relation calibration; empirical `(log10_mni, tau_m)` draws follow Arnett-fitted stripped-envelope samples self-consistently).
   - Jeffery, D. J. (1999), `arXiv:astro-ph/9907015`; Valenti, S. et al. (2008), *MNRAS*, 383, 1485 — $\gamma$-ray optical-depth trapping factor $1 - \exp[-(t_0/t)^2]$.
   - Lyman, J. D. et al. (2016), *MNRAS*, 457, 328; Taddia, F. et al. (2018), *A&A*, 609, A136 — stripped-envelope SN IIb $^{56}\mathrm{Ni}$ mass ($M_{\rm Ni} \sim 0.07\text{–}0.11\,M_\odot$), diffusion timescale ($\tau_m \sim 10\text{–}14\text{ d}$), photospheric velocity, and H/He recombination floor ($T_{\rm floor} \simeq 5000\text{ K}$).
   - Nagy, A. P. & Vinkó, J. (2016), *A&A*, 589, A53 (`LC2`); Sarin, N. et al. (2024), *MNRAS*, 531, 1203 (`redback`, `shock_cooling_and_arnett` in [`nikhil-sarin/redback`](https://github.com/nikhil-sarin/redback)).
- **Parametric Villar, TDE, afterglow, and cosmological K-corrections**:
   - Villar, V. A. et al. (2019), *ApJ*, 884, 83 — piecewise supernova light-curve parameterization.
   - Rees, M. J. (1988), *Nature*, 333, 523; Phinney, E. S. (1989), *IAU Symp.* 136, 543; van Velzen, S. et al. (2021), *ApJ*, 908, 4 — $t^{-5/3}$ TDE fallback timescale over multi-month baselines.
   - Beuermann, K. et al. (1999), *A&A*, 352, L26; Granot, J. & Sari, R. (2002), *ApJ*, 568, 820 — smooth broken power-law GRB afterglow profiles.
   - Hogg, D. W., Baldry, I. K., Blanton, M. R., & Eisenstein, D. J. (2002), `arXiv:astro-ph/0210394` — $(1 + z)$ spectral flux-density bandwidth factor.
   - Companion libraries: [`nuclear-multimessenger-astronomy/fiestaEM`](https://github.com/nuclear-multimessenger-astronomy/fiestaEM) (`ShockCoolingModel`, `ArnettModel`) and [`boom-astro/lightcurve-fitting`](https://github.com/boom-astro/lightcurve-fitting).

## Testing

- `cargo test --lib` and `cargo test --test test_population_regression` (including updated SN II Villar onset assertions, `ParametricModel` vs `MetzgerKNModel` $z > 0$ parity, TDE 365-day phase coverage, and sub-day $t_b = 0.01\text{ d}$ afterglow peak normalization).
- `pytest python/tests/test_fiesta_shock_cooling.py` verifying elimination of the $\sim 3.5\text{ d}$ optical cliff, double-peaked shock-cooling + $^{56}\mathrm{Ni}$ re-brightening at $15\text{–}25\text{ d}$, pre-explosion and post-horizon `99.0` sentinels, `include_ni56=False` toggle, and `predict` vs `batch_predict` parity.
