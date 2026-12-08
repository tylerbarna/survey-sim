## Summary

> **Stack note**: Stacked on top of #24 and #25 (`fix/survey-footprints-and-ztf-boom`). Please merge in sequence (#24 → #25 → this PR → next in stack).

This PR aligns observer-frame vs. rest-frame time contracts across all `fiestaEM` model adapters, fixes the Tripp (1998) stretch sign and high-$z$ grid/UV floor handling in `FiestaSALT3Model`, fixes the `resolve_band_map` filter-override precedence and missing-band fill in `FiestaKNModel`, corrects the default inner CSM radius in `FiestaCsmModel`, and replaces the hardcoded isotropic `A_V = 0.02` dust placeholder with sky-dependent Planck/SFD Milky Way $E(B - V)(\alpha, \delta)$ extinction plus rest-frame $\lambda_{\rm obs}/(1 + z)$ host-galaxy CCM89 extinction across both Rust and Python callback models.

## Issues & Fixes

1. **Single $(1 + z)$ cosmological time dilation on `fiestaEM` `FluxModel` surrogates (`44556bf`, `6ad284b`, `6bb970e`)**:
   - In `fiestaEM`, `FluxModel.predict` / `vpredict` (`Bu2026_MLP`, `blastwave_gaussian_CVAE`) internally calls `apply_redshift`, shifting spectral frequencies for exact 2D SED K-corrections *and* returning observer-frame dilated times `times_obs = self.times * (1 + z)` (whereas `AnalyticalModel` subclasses return source-frame `t_days`). Dividing `(t_obs - t_exp)` by `(1 + z)` before interpolating against `times_obs` compressed kilonova and afterglow evolution by $(1 + z)^2$.
   - Kept `redshift = z` in `FiestaKNModel` (`batch_evaluate_arrays`, `batch_predict`, `predict`) and `FiestaAfterglowModel` (preserving exact 2D spectral K-corrections) while interpolating directly in observer-frame elapsed days `obs_elapsed_days = t_obs - t_exp`.

2. **`resolve_band_map` explicit argument precedence & missing-band `99.0` sentinel fill (`51beee2`, `6bb970e`)**:
   - Since `51beee2` changed `survey` default from `None` to `"ztf"`, checking `if survey is not None:` ahead of `band_map` and `filters` in `resolve_band_map` caused explicit `filters=[...]` or `band_map={...}` arguments to be ignored unless `survey=None` was also passed; in addition, `FiestaKNModel.batch_evaluate_arrays` omitted unmapped survey bands instead of filling `99.0`.
   - Updated `resolve_band_map` so explicit `band_map` and `filters` take precedence over the default `survey="ztf"` preset (and short filter subsets like `filters=["g", "r"]` inherit the requested survey's prefix), and populated `99.0` arrays for any requested band outside `band_map`.

3. **`FiestaSALT3Model` Tripp stretch sign, $(1 + z)$ observer time grid, filter normalization, and UV floor masking (`76923fa`, `569d480`, `44556bf`, `51beee2`)**:
   - All three evaluation paths in `FiestaSALT3Model` applied `+ self.alpha * x1` instead of `- self.alpha * x1` (`alpha = +0.14`), inverting the Phillips (1993) / Tripp (1998) broader-brighter relation so broad slow-declining SNe Ia ($x_1 > 0$) were made fainter rather than brighter.
   - `SALT3Model(filters, times, redshift=z_key)` expects observer-frame `times` (`phase_rest = times / (1 + z)`); passing unscaled `[-20, 50]` days clipped early rising phases (`-20 < phase_rest < -20 / (1 + z)`) to `99.0` for $z > 0.18$.
   - Below the SALT3 rest-frame UV template boundary ($2000\,\text{\AA}$, e.g. observer $u$/$g$ at $z \gtrsim 0.4$), zero-flux bandpasses are clamped to $10^{-30}\times\mathrm{ZP} \approx +75\text{ mag}$, which could corrupt linear flux averages or interpolations if unmasked.
   - Fixed the Tripp relation to `mu - self.alpha * x1 + self.beta * c`, scaled the evaluation grid by `(1 + z_key)`, normalized `lsst_`/`rubin_`/`ztf_` filter prefixes cleanly, masked `>= 70.0` mag template floor outputs to `99.0`, and marked `FiestaSALT3Model.apply_host_extinction = False` because SALT3 color `beta * c` already incorporates host reddening.

4. **`FiestaCsmModel` fallback inner CSM radius `log10_r0` (`ea8d2ba`, `23d9324`)**:
   - `FiestaCsmModel` defaulted missing `log10_r0` to `14.5` (log10 cm), whereas `fiestaEM`'s `CSMInteractionModel` takes `log10_r0` in $\log_{10}(\mathrm{AU})$ and adds `_LOG10_AU_CGS`, turning `14.5` into $10^{14.5}\text{ AU} \approx 10^{27.7}\text{ cm}$. Updated the fallback to `1.0` ($10\text{ AU} \approx 1.5\times 10^{14}\text{ cm}$, matching `CsmInteractionPopulation`).

5. **Sky-dependent Planck/SFD Galactic dust & rest-frame CCM89 host extinction (`088879a`, `760bb94`, `6c71beb`)**:
   - Replaced the hardcoded isotropic `mw_extinction_av = 0.02` placeholder across all 17 population generators and `Skymap::place_instances` (`6c71beb`) with a bundled ICRS nested `NSIDE = 64` Planck HFI R1.20 SFD-calibrated $E(B - V)(\alpha, \delta)$ map scaled by Schlafly & Finkbeiner (2011) Table 6 ($A_V = 2.742\,E(B - V)_{\rm SFD}$).
   - Added Cardelli, Clayton & Mathis (1989) $R_V = 3.1$ `ccm89_a_over_av(lambda_aa)` and `host_extinction_in_band(a_v_host, band, z)` evaluated at rest-frame wavelength $\lambda_{\rm rest} = \lambda_{\rm obs}/(1 + z)$, configurable sGRB/BNS host-dust draws on all 4 kilonova generators (`with_host_extinction`), and unified MW + rest-frame host extinction application inside `PythonCallbackModel`.

## Literature & Reference Codebases

- **Galactic & host-galaxy dust extinction**:
   - Planck Collaboration XI (2014), *A&A*, 571, A11 (`arXiv:1312.1300`); Schlegel, D. J., Finkbeiner, D. P., & Davis, M. (1998), *ApJ*, 500, 525 (SFD98).
   - Schlafly, E. F. & Finkbeiner, D. P. (2011), *ApJ*, 737, 103 (Table 6 recalibration $A_V / E(B - V)_{\rm SFD} = 2.742$ for $R_V = 3.1$).
   - Cardelli, J. A., Clayton, G. C., & Mathis, J. S. (1989), *ApJ*, 345, 245 (CCM89 Eqs. 1–4 UV/optical/NIR extinction law).
   - Fong, W. et al. (2015), *ApJ*, 815, 102; Fong, W. et al. (2022), *ApJ*, 940, 56 — short-GRB / BNS host-galaxy $A_V$ distributions.
- **SALT3 Type Ia standardization & `sncosmo`**:
   - Phillips, M. M. (1993), *ApJ*, 413, L105; Tripp, R. (1998), *A&A*, 331, 815 ($m_B^* = M_B + \mu - \alpha x_1 + \beta c$ with $\alpha > 0$).
   - Guy, J. et al. (2007), *A&A*, 466, 11 (SALT2); Kenworthy, W. D. et al. (2021), *ApJ*, 923, 265 (`arXiv:2104.07795`, SALT3).
   - Barbary, K. et al., [`sncosmo/sncosmo`](https://github.com/sncosmo/sncosmo) (`SALT3Source` observer-frame phase and UV bandpass conventions).
- **Kilonova/afterglow surrogates, K-corrections, & CSM interaction**:
   - Hogg, D. W. et al. (2002), `arXiv:astro-ph/0210394` — 2D spectral flux-density redshifting and time dilation.
   - Bulla, M. (2023), *MNRAS*, 520, 2558 (`POSSIS`); Pang, P. T. H. et al. (2023), *Nat. Commun.*, 14, 8352 (`nmma`, [`nuclear-multimessenger-astronomy/nmma`](https://github.com/nuclear-multimessenger-astronomy/nmma)); [`nuclear-multimessenger-astronomy/fiestaEM`](https://github.com/nuclear-multimessenger-astronomy/fiestaEM) (`FluxModel.apply_redshift`, `SALT3Model`, `CSMInteractionModel`).
   - Chatzopoulos, E., Wheeler, J. C., & Vinkó, J. (2012), *ApJ*, 746, 121 — homologous CSM shell inner radius $R_0$ parameterization.

## Testing

- `cargo test --lib`, `cargo test --test test_population_regression`, and `cargo test --test test_rate_recovery`.
- `pytest python/tests/test_fiesta_redshift_salt3_dust.py python/tests/test_survey_config.py` verifying single $(1 + z)$ time dilation on `FiestaKNModel` and `FiestaAfterglowModel`, Tripp `-alpha * x1` brighter-$x_1 > 0$ scaling, unclipped $z = 0.45$ early-rise SALT3 light curves and `+75 mag -> 99.0` UV masking, `resolve_band_map` explicit precedence, `FiestaCsmModel` `10 AU` default `log10_r0`, Galactic plane vs. NGP Planck $A_V$ ratio ($> 20\times$), and rest-frame $z > 0$ CCM89 host extinction on Python callback models (with MW-only behavior on `FiestaSALT3Model`).
