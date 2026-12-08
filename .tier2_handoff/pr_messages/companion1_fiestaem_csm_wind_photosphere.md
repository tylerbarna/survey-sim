## Summary

This PR fixes the $\eta > 1$ wind-like and optically thin $\eta < 1$ shell circumstellar medium (CSM) optical-depth photosphere radius evaluation in `CSMInteractionModel`, extends the analytical model rest-frame spectral frequency grid (`AnalyticalModel._on_filters_changed`) to cover high-redshift ($z \le 5$) optical/UV K-corrections without zero-flux boundary clipping, and exposes an autodiff-safe configurable `temperature_floor` parameter on `ArnettModel` (defaulting to `None`, with `<= 0.0` also disabled for full backwards compatibility).

## Issues & Fixes

1. **`CSMInteractionModel` $\eta > 1$ wind-like sign and optically thin $\eta < 1$ shell recession (`6ba093c`)**:
   - In `src/fiesta/models/analytical_models/supernova_models.py`, the optical-depth photosphere condition $\tau(R_{\rm ph}) = \int_{R_{\rm ph}}^{R_{\rm csm}} \kappa \rho_0 (r / r_0)^{-\eta}\ dr = 2/3$ requires $R_{\rm ph}^{1 - \eta} = R_{\rm csm}^{1 - \eta} + \dfrac{2(\eta - 1)}{3 \kappa \rho_0 r_0^\eta}$ for $\eta > 1$ and $R_{\rm ph}^{1 - \eta} = \max\left(R_{\rm csm}^{1 - \eta} - \dfrac{2(1 - \eta)}{3 \kappa \rho_0 r_0^\eta},\ r_0^{1 - \eta}\right)$ for $\eta < 1$.
   - Previously, `compute_log10_lbol_rphot` assumed `term_a = -2(1 - eta) / (3 * kappa * qq)` (`qq = rho * r0**eta`) is negative for all $\eta$ and unconditionally evaluated `log10_rph_inner = log10_b + jnp.log10(1.0 - ratio)` with `ratio = jnp.minimum(10**(log10_abs_a - log10_b), 0.999)`: for $\eta > 1$ (where $1 - \eta < 0$, including steady-state stellar winds $\eta = 2$), subtracting $|{\rm term\_a}|$ instead of adding it placed $R_{\rm ph} > R_{\rm csm}$ outside the outer boundary of the CSM shell, while for optically thin $\eta < 1$ (`log10_abs_a >= log10_b`), clamping `ratio` at `0.999` pinned $R_{\rm ph}^{1 - \eta} = 10^{-3} R_{\rm csm}^{1 - \eta}$ instead of receding to $r_0$.
   - Evaluated both $\eta > 1$ (`log10_rph_add`) and $\eta < 1$ (`log10_rph_sub`, with an explicit `thin_shell` fallback to `log10_r0 + 1e-5` when `log10_abs_a >= log10_b`) in overflow-safe $\log_{10}$ space and clipped `log10_r_ph` to `[log10_r0 + 1e-5, log10_radius_csm]` with float32-safe `jax.grad` guards (including the $\eta = 1$ singularity nudge), matching Chatzopoulos, Wheeler & Vinkó (2012, Eq. 8) and `redback`'s `csm_interaction`.

2. **High-redshift rest-frame frequency grid coverage in `AnalyticalModel._on_filters_changed` (`6ba093c`)**:
   - `_on_filters_changed` (`src/fiesta/models/analytical_models/base.py`) previously built `self._nus` up to `nu_max * 1.05` (`100` log-spaced nodes), so observer-frame optical/UV bands evaluated at $z > 0.05$ ($\nu_{\rm rest} = (1 + z)\nu_{\rm obs}$) fell above the upper redshifted grid boundary during blackbody SED integration.
   - Extended the upper frequency bound to `nu_max * 6.0` with `200` log-spaced nodes, covering $z \le 5.0$ across all loaded filters without boundary clipping.

3. **Optional autodiff-safe `ArnettModel(..., temperature_floor=...)` recombination floor (`6ba093c`)**:
   - Added an optional `temperature_floor: float | None = None` keyword argument to `ArnettModel` and guarded `AnalyticalModel.predict` on `self.temperature_floor is not None and self.temperature_floor > 0.0`, supporting H/He recombination-floor modified-Arnett calculations (e.g. $5{,}000\text{ K}$ for Type IIb $^{56}\mathrm{Ni}/^{56}\mathrm{Co}$ diffusion) while keeping default `ArnettModel()` and `temperature_floor=0.0` forward outputs and `jax.grad` derivatives finite and identical.

## Literature & Reference Codebases

- Chatzopoulos, E., Wheeler, J. C. & Vinkó, J. (2012), *ApJ*, 746, 121 (`arXiv:1111.1237`), Eq. (8) & Appendix B — generalized shell ($\eta = 0$) and steady-wind ($\eta = 2$) CSM-interaction photospheric radius and bolometric diffusion luminosity.
- Chevalier, R. A. (1982), *ApJ*, 258, 790; Chevalier, R. A. & Fransson, C. (1994), *ApJ*, 420, 268 — self-similar ejecta–CSM forward/reverse shock dynamics.
- Sarin, N. et al. (2024), *MNRAS*, 531, 1203 ([`nikhil-sarin/redback`](https://github.com/nikhil-sarin/redback), `redback.transient_models.supernova_models.csm_interaction`) — reference open-source CSM photosphere implementation.
- Arnett, W. D. (1982), *ApJ*, 253, 785; Nagy, A. P. & Vinkó, J. (2016), *A&A*, 589, A53 (`LC2`) — radioactive $^{56}\mathrm{Ni}/^{56}\mathrm{Co}$ diffusion with photospheric recombination temperature floor.

## Testing

- All 67 non-skipped analytical model unit tests (`67 passed, 6 skipped`) in `pytest tests/test_analytical_models.py -v` pass, verifying $r_0 \le R_{\rm ph} \le R_{\rm csm}$ for $\eta = 2$ steady winds, optically thin $\eta = 0$ extended-shell recession to $r_0$, $\eta = 1$ singularity safety, high-redshift ($z = 2.5$) frequency grid coverage, and finite forward + `jax.grad` behavior across `ArnettModel(temperature_floor=None)`, `ArnettModel(temperature_floor=0.0)`, and `ArnettModel(temperature_floor=5000.0)`.
