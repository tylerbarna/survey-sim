## Summary

> **Stack note**: Branched off Tier-1 PR #27 (`fix/detection-noise-pruning-unbinned-vt`). Once `boom-astro/lightcurve-fitting` merges `fix/metzger-multishell-and-afterglow-softplus`, run `cargo update -p lightcurve-fitting` so `Cargo.lock` picks up the upstream multi-shell `MetzgerKN` solver directly.

This PR corrects the cosmological $(1 + z)$ bandwidth-compression sign, $1/\lambda$ AB photon-counting filter weight, and cross-band $K_{Q R}(z)$ generalization in `src/lightcurve/kcorrection.rs`, updates the semi-analytical TDE volumetric rate forecast engine (`src/efficiency/tde.rs`, `python/scripts/run_tde_rates_forecast.py`) to reproduce Karmen et al. (2026) Table 1 from first principles, wires redshift-dependent cosmic rate evolution $R(z)/R(0)$ into `PopulationGenerator::unbinned_vt_weight`, `CsmInteractionPopulation`, `efficiency::rates`, and `efficiency::imposters`, embeds the velocity-stratified multi-shell Metzger (2017) kilonova solver with Lambertian $\pi B_\nu$ surface flux in `src/lightcurve/parametric.rs`, and refreshes `SURVEY_PRESETS` / `KilonovaImposterAnalysis.for_survey` reference $\langle VT \rangle$ constants.

## Issues & Fixes

1. **Hogg et al. (2002) AB $K$-correction $(1 + z)$ sign, $1/\lambda$ photon weight, and cross-band $K_{Q R}(z)$ (`eff66f8`)**:
   - `k_correction_sed` previously divided the redshifted rest-frame flux integral by $(1 + z)$ instead of multiplying by $(1 + z)$, giving $K(z) = +2.5(\alpha + 1)\log_{10}(1 + z)$ for $F_\nu \propto \nu^\alpha$ instead of the exact $K(z) = -2.5(\alpha + 1)\log_{10}(1 + z)$ (Hogg et al. 2002, Eq. 13), and weighted the wavelength quadrature by uniform $d\lambda$ rather than photon-counting AB $T(\lambda)\,d\lambda/\lambda$.
   - Corrected the $(1 + z)$ factor and $T(\lambda)/\lambda$ AB photon weight in `k_correction_sed`, and added `k_correction_cross_band`, `blackbody_k_correction_cross_band`, and `blackbody_k_correction_cross_instrument` for exact cross-filter $K_{Q R}(z)$ when translating a rest-frame $g$-band luminosity function into observer-frame optical/NIR passbands.

2. **Karmen et al. (2026) semi-analytical TDE rate forecast physics (`eff66f8`, `687b724`)**:
   - `dust_obscuration_factor` previously returned the *obscured* fraction $f_{\rm obsc}(z)$ (which is $0.70$ at $z = 0$ and rises toward $1.0$ at high $z$) instead of the *unobscured* optical visibility ratio $(1 - f_{\rm obsc}(z)) / (1 - f_{\rm obsc}(0))$.
   - Replaced single-temperature $T_{\rm bb} = 25{,}000\text{ K}$, single-filter evaluation with 9-node Gauss-weighted quadrature over the empirical Yao et al. (2023) $\log_{10}(T_{\rm bb}/\mathrm{K}) \sim \mathcal{N}(4.35, 0.15^2)$ distribution over $[4.10, 4.65]$, cross-band $K_{g R}(z)$ across all survey filters (`compute_tde_rate_multiband`), Hammerstein et al. (2023) / van Velzen et al. (2021) Gaussian-rise/exponential-decay single-epoch visibility $\langle\tau\rangle$, `TdeLuminosityFunction::yao2023_full()` ($\log_{10} L_g \in [41.3, 44.7]$), tabulated Illustris + Shankar et al. (2009) BHMF evolution (`BhmfModel::{IllustrisTabulated, ShankarTabulated}`), ROTAC (2025) Roman HLTDS Wide (`F062, F087, F106, F129`) and Deep (`F106, F129, F158, F184`) presets, and Karmen et al. (2026, Section 3) $1.0\text{ mag}$ peak-above-single-visit completeness thresholds (`m_limit = depth - 1.0`).

3. **Cosmic rate evolution $R(z)/R(0)$ across unbinned & binned $\langle VT \rangle$ estimators and refreshed preset $\langle VT \rangle$ constants (`088879a`, `51beee2`)**:
   - Added `PopulationGenerator::rate_evolution(&self, z)` and weighted `PopulationGenerator::unbinned_vt_weight` by `self.rate_evolution(z)` ($w_i = V(z_{\max})\,[R(z_i)/R(0)] / (1 + z_i)$), implementing Madau & Dickinson (2014) cosmic star-formation evolution (`use_rate_evolution = true` default, configurable via `with_rate_evolution(bool)` / `use_rate_evolution`) on `CsmInteractionPopulation` alongside `TdePopulation`, `madau_dickinson_sfr_evolution(z)` and `compute_rate_with_evolution` in `src/efficiency/rates.rs`, and `ImposterPopulation::from_efficiency_with_evolution` for core-collapse/massive-star imposters in `src/efficiency/imposters.rs`.
   - Refreshed `SURVEY_PRESETS` (`python/survey_sim/survey_config.py`) and `KilonovaImposterAnalysis.for_survey` (`python/src/py_rates.rs`) with post-footprint, Galactic-extinction, unbinned-$\langle VT \rangle$, and two-component SN IIb calibrated values (`ztf`: `0.0068 Gpc^3 yr`; `lsst`/`rubin`: `0.312 Gpc^3 yr`).

4. **Velocity-stratified multi-shell Metzger (2017) kilonova solver (`088879a`)**:
   - Embedded the 300-shell homologous velocity-stratified Metzger (2017) kilonova solver (`metzger_kn_mags_multishell`, $v \in [v_{\rm ej}, v_{\max}]$, $E_{\rm th}(0) = 0$, cancellation-free $\arctan(1/u)$ Korobkin et al. 2012 r-process heating + Barnes et al. 2016 thermalization, receding $\tau = 1$ photosphere, and hemispherical Lambertian $\pi B_\nu$ surface flux so $\int 4\pi R_{\rm ph}^2 \pi B_\nu\,d\nu = L_{\rm bol}$) directly in `src/lightcurve/parametric.rs` matching `boom-astro/lightcurve-fitting` branch `fix/metzger-multishell-and-afterglow-softplus`.

## Literature & Reference Codebases

- **Cosmological $K$-corrections**:
   - Hogg, D. W., Baldry, I. K., Blanton, M. R. & Eisenstein, D. J. (2002), `arXiv:astro-ph/0210394`, Eqs. (12)–(14) — single-band and cross-band AB photon-counting $K_{Q R}(z)$.
   - Barbary, K. et al., [`sncosmo`](https://github.com/sncosmo/sncosmo) — AB synthetic photometry photon-counting bandpass convention.
- **TDE luminosity function, BHMF, and survey forecasts**:
   - Karmen, M. et al. (2026), *ApJ*, 1006, 20 (`arXiv:2602.04947v2`) — semi-analytical TDE volumetric rate framework, unobscured fraction evolution, and Rubin/Roman/UVEX/ULTRASAT forecasts (Table 1).
   - Yao, Y. et al. (2023), *ApJL*, 955, L6 (`arXiv:2303.06523`) — ZTF $g$-band TDE broken-power-law luminosity function and blackbody temperature distribution.
   - Shankar, F., Weinberg, D. H. & Miralda-Escudé, J. (2009), *ApJ*, 690, 20; Sijacki, D. et al. (2015), *MNRAS*, 452, 575 (Illustris BHMF).
   - Hammerstein, E. et al. (2023), *ApJ*, 942, 9 (`arXiv:2203.01461`); van Velzen, S. et al. (2021), *ApJ*, 908, 4 — ZTF TDE light-curve rise/decay timescales.
   - Roman Observations Time Allocation Committee (ROTAC, 2025) — Roman High-Latitude Time-Domain Survey Wide and Deep filter tiers.
- **Cosmic star-formation history & kilonova survey $\langle VT \rangle$**:
   - Hopkins, A. M. & Beacom, J. F. (2006), *ApJ*, 651, 142; Madau, P. & Dickinson, M. (2014), *ARA&A*, 52, 415, Eq. (15).
   - Andreoni, I. et al. (2021), *ApJ*, 918, 63 (ZTFReST) & Andreoni, I. et al. (2022), *ApJS*, 260, 18 (Rubin kilonova $\langle VT \rangle$).
- **Velocity-stratified kilonova physics**:
   - Metzger, B. D. (2017), *Living Rev. Relativ.*, 20, 3 (`arXiv:1610.09381`), Section 4.1 (`nmma` [`eff_metzger_lc`](https://github.com/nuclear-multimessenger-astronomy/nmma)); Pang, P. T. H. et al. (2023), *Nat. Commun.*, 14, 8352; Barnes, J. et al. (2016), *ApJ*, 829, 110; Korobkin, O. et al. (2012), *MNRAS*, 426, 1940.

## Testing

- All 117 Rust library unit tests and integration suites (`cargo test --lib && cargo test --test test_kilonova_imposters --test test_rate_recovery --test test_population_regression --test test_csm_interaction`), including analytic power-law $F_\nu = \nu^0$ ($K(z) = -2.5\log_{10}(1 + z)$ to $< 10^{-10}$) and $F_\nu \propto \nu^\alpha$ $K$-correction checks, cross-band $g \to z$ blackbody $K_{g z}(z)$, and Karmen et al. (2026) Table 1 benchmark tests (reproducing Rubin WFD Illustris `27,148/yr` vs. `26,873/yr` within `1.0%` and Roman Wide Illustris `69.8/yr` vs. `72.4/yr` within `3.5%`).
- All 29 Python pytest tests (`pytest python/tests/ -v`), including `test_tde_kcorrection_and_metzger.py` verifying Python `blackbody_k_correction`, `TdeRateForecast` presets/tabulated BHMFs, Madau & Dickinson (2014) cosmic SFR $\langle VT \rangle$ scaling on `CsmInteractionPopulation`, and AT2017gfo-like ($M_{\rm ej}=0.02\,M_\odot$, $v_{\rm ej}=0.15c$, $\kappa=1\text{ cm}^2\text{ g}^{-1}$ at $z \sim 0.01$) multi-shell `MetzgerKNModel` peak brightness.
