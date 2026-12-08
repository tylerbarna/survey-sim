## Summary

This PR upgrades the `MetzgerKN` parametric kilonova solver across CPU (`metzger_kn_mags`, `metzger_kn_eval_batch`), CUDA (`cuda/models_device.h`, `cuda/models.cu`), and Metal (`metal/models_device.h`, `metal/models.metal`) from a 1-zone slab starting at $E_{\rm th}(0) = \tfrac{1}{2} M_{\rm ej} v_{\rm ej}^2$ with missing hemispherical Lambertian $\pi$ flux normalization to a homologous velocity-stratified multi-shell Metzger (2017) solver ($E_{\rm th}(0) = 0$, receding $\tau = 1$ photosphere, and $\pi B_\nu$ surface flux conserving $\int 4\pi d_L^2 F_\nu\,d\nu = L_{\rm bol}$), and introduces an overflow-safe, break-time-scaled `Afterglow` onset softplus (`0.05 * t_b`) with exact analytical gradients across CPU, CUDA, and Metal.

## Issues & Fixes

1. **Velocity-stratified multi-shell Metzger (2017) kilonova solver & Lambertian $\pi B_\nu$ surface flux (`ce3eb00`)**:
   - `metzger_kn_mags` and `metzger_kn_eval_batch` (along with the CUDA/Metal `MetzgerKN` kernels) previously integrated a single homogeneous zone initialized with kinetic energy $E_0 = \tfrac{1}{2} M_{\rm ej} v_{\rm ej}^2$ as internal *thermal* energy at $t_0 = 0.01\text{ d}$ (producing an unphysical initial adiabatic flash dominating over radioactive r-process heating), evaluated `0.5 - atan((t_sec - 1.3) / 0.11) / pi` (suffering catastrophic cancellation as $\arctan(u)/\pi \to 0.5$ at $t \gg 1.3\text{ s}$, especially in IEEE-754 float32 on Metal), and omitted the hemispherical Lambertian $\pi$ factor in $F_\nu = \frac{R_{\rm ph}^2}{d_L^2} \pi B_\nu(T_{\rm eff})$ ($\int_0^\infty \pi B_\nu(T)\,d\nu = \sigma_{\rm SB} T^4$, under-predicting $F_\nu$ by $\pi$, i.e. $+1.244\text{ mag}$ too faint at fixed $L_{\rm bol}$).
   - Replaced the single-zone ODE across CPU (`src/parametric.rs`, 300 homologous shells in `metzger_kn_mags` and 60 in `metzger_kn_eval_batch`), CUDA (`cuda/models_device.h` & `cuda/models.cu`, 60 homologous shells in float64), and Metal (`metal/models_device.h` & `metal/models.metal`, 60 homologous shells with pre-scaled `M_sun / c^2` and `1e-14` heating normalization to keep all intermediates within IEEE-754 float32) with a power-law velocity-stratified ejecta profile $M(>v) = M_{\rm ej}(v/v_{\rm ej})^{-\beta}$ ($\beta = 3$), initial thermal energy $E_k(0) = 0$, cancellation-free $\arctan(1/u)$ Korobkin et al. (2012) r-process heating with Barnes et al. (2016) layer thermalization efficiency, shell-dependent diffusion + light-crossing escape $t_{{\rm diff},k} + R_k/c$, receding $\tau(>v) = 1$ continuum photosphere tracking (falling back smoothly to innermost shell $R_0 = v_0 t$ once optically thin), and exact Lambertian $F_\nu = (R_{\rm ph}/d_L)^2 \pi B_\nu(T_{\rm eff})$ AB magnitudes.

2. **Overflow-safe `softplus` and $t_b$-scaled `Afterglow` onset across CPU, CUDA, and Metal (`ce3eb00`)**:
   - `Afterglow` previously evaluated `dt = ln(1 + exp(t - t0)) + 1e-6` with a fixed 1-day softplus transition width and unguarded `exp(x)`: for sub-day break times ($t_b \ll 1\text{ d}$), `dt(t = t0) = ln(2) ≈ 0.693 d >> t_b` completely masked the pre-break rise/plateau and peak near $t_0$, while large phase offsets overflowed `exp`.
   - Added overflow-safe `softplus_raw(x)` / `sigmoid` (`|x| > 35` on float64 CPU/CUDA; `|x| > 20` and `[-80, 80]` power-law exponent clamps on float32 Metal) across `Tde`, `Arnett`, `Magnetar`, `ShockCooling`, and `Afterglow`, and scaled the `Afterglow` onset width to $w = 0.05\,t_b$ (`dt = w * softplus_raw((t - t0) / w) + 1e-6`), updating the analytical partial derivatives $\partial F / \partial t_0$ and $\partial F / \partial (\ln t_b)$ via the chain rule across `src/parametric.rs`, `cuda/models_device.h`, and `metal/models_device.h`.

## Literature & Reference Codebases

- **Velocity-stratified kilonova light curves & radiative transfer**:
   - Metzger, B. D. (2017), *Living Rev. Relativ.*, 20, 3 (`arXiv:1610.09381`), Section 4.1, and Pang, P. T. H. et al. (2023), *Nat. Commun.*, 14, 8352 ([`nuclear-multimessenger-astronomy/nmma`](https://github.com/nuclear-multimessenger-astronomy/nmma), `nmma.em.model.SimpleKilonovaLightCurveModel` / `eff_metzger_lc`) — homologous multi-shell velocity distribution, $E_{\rm th}(0) = 0$ ODE integration, and $\tau = 1$ photosphere tracking.
   - Korobkin, O., Rosswog, S., Arcones, A. & Winteler, C. (2012), *MNRAS*, 426, 1940, Eq. (4) — nuclear r-process heating rate parameterization.
   - Barnes, J., Kasen, D., Wu, M.-R. & Martínez-Pinedo, G. (2016), *ApJ*, 829, 110, Eq. (34) — time-dependent r-process decay thermalization efficiency.
   - Rybicki, G. B. & Lightman, A. A. (1979), *Radiative Processes in Astrophysics*, Sections 1.3 & 1.5 (Eq. 1.13) — hemispherical Lambertian blackbody emergent flux $F_\nu = \pi B_\nu(T)$.
- **Smoothly broken power-law GRB afterglow parameterization**:
   - Beuermann, K. et al. (1999), *A&A*, 352, L26; Granot, J. & Sari, R. (2002), *ApJ*, 568, 820.

## Testing

- All 109 non-ignored Rust unit and integration tests (`cargo test`) pass, including:
   - Analytical vs. central finite-difference gradient verification ($\le 10^{-7} + 10^{-6}|f'|$) across all parametric models including sub-day (`t_b = 0.002 d`) and multi-day (`t_b = 4.0 d`) `Afterglow`, sub-day rising-to-fading break recovery (`t_b = 0.005 d`), and extreme phases ($t = \pm 2{,}000\text{ d}$, finite with zero overflow).
   - Multi-shell `MetzgerKN` Stefan–Boltzmann flux conservation ($\int 4\pi d_L^2 F_\nu\,d\nu = L_{\rm bol}$ within `0.5%`), AT2017gfo-like ($M_{\rm ej} = 0.02\,M_\odot$, $v_0 = 0.15c$, $\kappa_r = 1.0\text{ cm}^2\text{ g}^{-1}$ at $d_L = 40\text{ Mpc}$) $r$-band peak brightness (`15.5–19.5 mag`), and monotonic inward photosphere velocity recession $v_{\rm ph}(t) = R_{\rm ph}(t)/t$.
   - Direct CUDA (float64) vs. Metal (float32) device-header parity verification across all parametric models (`max_rel_err = 1.39e-4` on `Afterglow`, `max |CUDA - Metal| = 7.53e-6` on multi-shell `MetzgerKN`) and analytical gradients.
