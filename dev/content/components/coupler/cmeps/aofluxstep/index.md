---
title: "AoFluxStep"
slug: "aofluxstep"
domains: ["coupler"]
component_types: ["model"]
subdomains: ["cmeps"]
domain: "coupler"
subdomain: "cmeps"
component_type: "model"
esm_version: "1.3.0"
esm_path: "components/coupler/cmeps/cmeps_aoflux_step.esm"
reference: "https://github.com/ESCOMP/CESM"
description: "One-step update of the CMEPS atmosphere-ocean stability iteration (stage 2 of the EqESM project): a single pass of the do-while of flux_atmOcn_large in cesm/flux_atmocn/flux_atmocn_Large.F90:242-290 (the Large & Pond / Large & Yeager scheme of the CESM mediator, cesm3.0-alphabranch checkout), transcribed exactly and mounted six times by reference in cmeps_aoflux.esm (top-level models.step1..step5, esm-spec section 4.7; the 6th mount exit recomputes the exit-state fields from step5's frozen state, see the parent's metadata) so the 16-equation update law is authored once and the unrolled iteration is composed. Inputs are the update-invariant pointwise fields vmag/delt/delq/alz/zbot/thbot/qbot (the wind magnitude, the temperature and humidity differences, the height logarithm ln(zbot/10) and the Monin-Obukhov inputs of F90:252-254) and the water coefficient ren = 0.0346 (constant across the iteration, F90:277), the previous update's state (ustar_prev/tstar_prev/qstar_prev feeding the stability parameter and the convergence test |(ustar - ustar_prev)/ustar| <= flux_convergence = 0.01 of F90:286-287, and rdn_prev, the pre-update neutral drag used by the clamped wind shift rdw of F90:272; the heat coefficient rhn is recomputed from this update's stability each pass, F90:278, so no rhn_prev is needed), the previous convergence flag conv_prev, and the 4 previous frozen-state fields (ustar/tstar/qstar/rdn). The CESM constants karman = 0.4, g = 9.80616 m/s^2 and zvir = 28.966/18.016 - 1 (shr_const_mod.F90:32, 21, 31) are parameters with defaults, bound into the stability_parameter template call and not coupled (the parent carries the same constants, the ren precedent). Outputs are the 17 update states (hol_raw, the unclamped Monin-Obukhov parameter of F90:252-253; hol = stability_parameter_clamp(hol_raw), the sign-preserving |hol| <= 10 clamp of F90:254; stable, xsq, xqq, psimh, psixh, rdw, u10n, rdn, rhn, rd, rh, re, ustar, tstar, qstar), this update's own convergence flag conv, and 4 frozen-state fields (frozen_ustar_prev/frozen_tstar_prev/frozen_qstar_prev/frozen_rdn_prev) that pin the INPUT state of the first-converged update (frozen_state_select on the update inputs ustar_prev/tstar_prev/qstar_prev/rdn_prev: once conv_prev = 1 the frozen fields stop updating, so the 5th mount's frozen outputs are the state the first-converged update was computed from — the pre-converged update's outputs, which the parent's exit mount feeds back through the update law to reproduce the Fortran exit state exactly — and the all-5-iterations case leaves the fresh 4th-update values, which reproduce the 5th update). The frozen threading is required because the iteration states do not repeat after convergence (ustar_2 differs from ustar_4 at the 1.8e-4 level on the pinned rows) while the dump pins the first-converged state; all 15 exit-state fields are functions of the pinned 4-input state plus the fixed fields and are recomputed by the parent's exit mount rather than threaded. The expression templates of ./cmeps_templates.esm are imported by reference."
tags: ["coupler", "cmeps", "model", "bulk-flux", "iteration", "cesm"]
---

## Description

One-step update of the CMEPS atmosphere-ocean stability iteration (stage 2 of the EqESM project): a single pass of the do-while of flux\_atmOcn\_large in cesm/flux\_atmocn/flux\_atmocn\_Large.F90:242-290 (the Large & Pond / Large & Yeager scheme of the CESM mediator, cesm3.0-alphabranch checkout), transcribed exactly and mounted six times by reference in cmeps\_aoflux.esm (top-level models.step1..step5, esm-spec section 4.7; the 6th mount exit recomputes the exit-state fields from step5's frozen state, see the parent's metadata) so the 16-equation update law is authored once and the unrolled iteration is composed. Inputs are the update-invariant pointwise fields vmag/delt/delq/alz/zbot/thbot/qbot (the wind magnitude, the temperature and humidity differences, the height logarithm ln(zbot/10) and the Monin-Obukhov inputs of F90:252-254) and the water coefficient ren = 0.0346 (constant across the iteration, F90:277), the previous update's state (ustar\_prev/tstar\_prev/qstar\_prev feeding the stability parameter and the convergence test |(ustar - ustar\_prev)/ustar| \<= flux\_convergence = 0.01 of F90:286-287, and rdn\_prev, the pre-update neutral drag used by the clamped wind shift rdw of F90:272; the heat coefficient rhn is recomputed from this update's stability each pass, F90:278, so no rhn\_prev is needed), the previous convergence flag conv\_prev, and the 4 previous frozen-state fields (ustar/tstar/qstar/rdn). The CESM constants karman = 0.4, g = 9.80616 m/s^2 and zvir = 28.966/18.016 - 1 (shr\_const\_mod.F90:32, 21, 31) are parameters with defaults, bound into the stability\_parameter template call and not coupled (the parent carries the same constants, the ren precedent). Outputs are the 17 update states (hol\_raw, the unclamped Monin-Obukhov parameter of F90:252-253; hol = stability\_parameter\_clamp(hol\_raw), the sign-preserving |hol| \<= 10 clamp of F90:254; stable, xsq, xqq, psimh, psixh, rdw, u10n, rdn, rhn, rd, rh, re, ustar, tstar, qstar), this update's own convergence flag conv, and 4 frozen-state fields (frozen\_ustar\_prev/frozen\_tstar\_prev/frozen\_qstar\_prev/frozen\_rdn\_prev) that pin the INPUT state of the first-converged update (frozen\_state\_select on the update inputs ustar\_prev/tstar\_prev/qstar\_prev/rdn\_prev: once conv\_prev = 1 the frozen fields stop updating, so the 5th mount's frozen outputs are the state the first-converged update was computed from — the pre-converged update's outputs, which the parent's exit mount feeds back through the update law to reproduce the Fortran exit state exactly — and the all-5-iterations case leaves the fresh 4th-update values, which reproduce the 5th update). The frozen threading is required because the iteration states do not repeat after convergence (ustar\_2 differs from ustar\_4 at the 1.8e-4 level on the pinned rows) while the dump pins the first-converged state; all 15 exit-state fields are functions of the pinned 4-input state plus the fixed fields and are recomputed by the parent's exit mount rather than threaded. The expression templates of ./cmeps\_templates.esm are imported by reference.

## Reference

- CESM (Community Earth System Model), ESCOMP/CESM: CMEPS (Coupled Mediator for Earth System Prediction) source (cesm3.0-alphabranch) - flux_atmocn/flux_atmocn_Large.F90, share/src/shr_wv_sat_mod.F90, share/src/shr_orb_mod.F90, mediator/med_phases_aofluxes_mod.F90, mediator/med_phases_ocnalb_mod.F90, mediator/med_phases_prep_ocn_mod.F90, mediator/med_phases_prep_atm_mod.F90, mediator/med_merge_mod.F90, mediator/esmFldsExchange_cesm_mod.F90 - the reference implementation these components are transcribed from.
- EarthSciModels - the authoritative .esm corpus this component lives in.

## Parameters

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `vmag` | `m/s` | `2.7173990384428897` | wind magnitude used in the update (F90:193-196), coupled from the parent for every mount, \[m/s\] |
| `delt` | `K` | `-3.3865700201501454` | potential temperature difference thbot - ts (F90:223), coupled from the parent for every mount, \[K\] |
| `delq` | `kg/kg` | `-0.0022648194698895925` | specific humidity difference qbot - ssq (F90:224), coupled from the parent for every mount, \[kg/kg\] |
| `alz` | `1` | `0.0` | ln(zbot/zref) with zref = 10 m (F90:225), coupled from the parent for every mount, \[-\] |
| `zbot` | `m` | `10.0` | height of the lowest atmosphere model level (F90:56), used by the Monin-Obukhov stability parameter of F90:252-254, coupled from the parent for every mount, \[m\] |
| `thbot` | `K` | `271.666139623882` | potential temperature at zbot (F90:59), used by the Monin-Obukhov stability parameter, coupled from the parent for every mount, \[K\] |
| `qbot` | `kg/kg` | `0.0020241880033025007` | specific humidity at zbot (F90:60), used by the Monin-Obukhov stability parameter, coupled from the parent for every mount, \[kg/kg\] |
| `ren` | `1` | `0.0346` | neutral 10-m sqrt water exchange coefficient = 0.0346, constant across the iteration (F90:277), not coupled (the parent carries the same constant), \[-\] |
| `karman` | `1` | `0.4` | von Karman constant = 0.4 (shr\_const\_mod.F90:32), the exchange-coefficient shift denominator of F90:272/282-284; declared as a parameter with default, not coupled (the parent carries the same constant), \[-\] |
| `g` | `m/s^2` | `9.80616` | gravitational acceleration = 9.80616 m/s^2 (shr\_const\_mod.F90:21), used by the Monin-Obukhov stability parameter of F90:252-253; declared as a parameter with default, not coupled (the parent carries the same constant), \[m/s2\] |
| `zvir` | `1` | `0.6077930728241565` | molecular-weight ratio zvir = 28.966/18.016 - 1 (shr\_const\_mod.F90:31), the 1/zvir + qbot denominator of the stability parameter of F90:252-253; declared as a parameter with default, not coupled (the parent carries the same constant), \[-\] |
| `ustar_prev` | `m/s` | `0.09959207536705793` | previous update's friction velocity (ustar0 for the 1st mount, ustar\_{k-1} for the k-th): input of the stability parameter and of the convergence test \|(ustar - ustar\_prev)/ustar\| \<= 0.01 (F90:286-287), \[m/s\] |
| `tstar_prev` | `K` | `-0.11074083965890975` | previous update's friction temperature (tstar0 for the 1st mount), input of the stability parameter of F90:252-254, \[K\] |
| `qstar_prev` | `kg/kg` | `-7.83627536581799e-05` | previous update's friction humidity (qstar0 for the 1st mount), input of the stability parameter of F90:252-254, \[kg/kg\] |
| `rdn_prev` | `1` | `0.03664977942441817` | pre-update neutral 10-m sqrt drag coefficient (rdn0 for the 1st mount, rdn\_{k-1} for the k-th): used by the clamped wind shift rdw of F90:272 and the 10-m neutral wind u10n = vmag\*rdw/rdn\_prev of F90:273, \[-\] |
| `conv_prev` | `1` | `0.0` | previous update's convergence flag (0 for the 1st mount, conv\_{k-1} for the k-th): when 1, the frozen-state fields stop updating and carry the first-converged state, \[-\] |
| `frozen_ustar_prev_in` | `m/s` | `0.0` | previous update's frozen\_ustar\_prev value, threaded from the previous mount's frozen\_ustar\_prev (default 0.0 for the 1st mount, where conv\_prev = 0 selects the fresh value anyway), \[-\] |
| `frozen_tstar_prev_in` | `K` | `0.0` | previous update's frozen\_tstar\_prev value, threaded from the previous mount's frozen\_tstar\_prev (default 0.0 for the 1st mount, where conv\_prev = 0 selects the fresh value anyway), \[-\] |
| `frozen_qstar_prev_in` | `kg/kg` | `0.0` | previous update's frozen\_qstar\_prev value, threaded from the previous mount's frozen\_qstar\_prev (default 0.0 for the 1st mount, where conv\_prev = 0 selects the fresh value anyway), \[-\] |
| `frozen_rdn_prev_in` | `1` | `0.0` | previous update's frozen\_rdn\_prev value, threaded from the previous mount's frozen\_rdn\_prev (default 0.0 for the 1st mount, where conv\_prev = 0 selects the fresh value anyway), \[-\] |

## Observed

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `hol_raw` | `1` |  | Monin-Obukhov stability parameter z/L at zbot of this update, UNCLAMPED (F90:252-253), computed from the previous update's state; the \|hol\| \<= 10 sign-preserving clamp of F90:254 is applied by the hol equation below, \[-\] |
| `hol` | `1` |  | Monin-Obukhov stability parameter z/L at zbot of this update: hol = stability\_parameter\_clamp(hol\_raw), the sign-preserving \|hol\| \<= 10 clamp of F90:254 applied to the raw value of F90:252-253, \[-\] |
| `stable` | `1` |  | stability factor of this update (F90:255), 1 stable / 0 unstable, \[-\] |
| `xsq` | `1` |  | sqrt(\|1 - 16\*hol\|) floored at 1 of this update (F90:256), \[-\] |
| `xqq` | `1` |  | sqrt(xsq), the Paulson function argument, of this update (F90:257), \[-\] |
| `psimh` | `1` |  | momentum stability function at zbot of this update (F90:258), \[-\] |
| `psixh` | `1` |  | scalar (heat/water) stability function at zbot of this update (F90:259), \[-\] |
| `rdw` | `1` |  | wind-shift sqrt momentum coefficient with the max(..., -0.5) clamp of this update (F90:272), computed from the pre-update rdn\_prev, \[-\] |
| `u10n` | `m/s` |  | 10-m neutral wind from the pre-update drag coefficient of this update (F90:273), \[m/s\] |
| `rdn` | `1` |  | updated neutral 10-m sqrt drag coefficient sqrt(cdn(u10n)) of this update (F90:276), \[-\] |
| `rhn` | `1` |  | updated neutral 10-m sqrt heat coefficient of this update (F90:278), recomputed from this update's stability, \[-\] |
| `rd` | `1` |  | sqrt momentum exchange coefficient shifted to zbot of this update (F90:282), \[-\] |
| `rh` | `1` |  | sqrt heat exchange coefficient shifted to zbot of this update (F90:283), \[-\] |
| `re` | `1` |  | sqrt water exchange coefficient shifted to zbot of this update (F90:284), \[-\] |
| `ustar` | `m/s` |  | friction velocity rd\*vmag of this update (F90:286), \[m/s\] |
| `tstar` | `K` |  | friction temperature rh\*delt of this update (F90:287), \[K\] |
| `qstar` | `kg/kg` |  | friction humidity re\*delq of this update (F90:288), \[kg/kg\] |
| `conv` | `1` |  | convergence flag of this update: \|(ustar - ustar\_prev)/ustar\| \<= flux\_convergence = 0.01 (the Fortran exit test of F90:286-287), 1 converged / 0 not, \[-\] |
| `frozen_ustar_prev` | `m/s` |  | frozen-state friction velocity: the ustar\_prev INPUT of the first-converged update (the state before the converged update, ustar\_{k-1}), pinned by frozen\_state\_select once conv\_prev = 1 and carried unchanged through the remaining updates; the parent's exit mount recomputes the exit-state fields from this and the other three frozen states, \[m/s\] |
| `frozen_tstar_prev` | `K` |  | frozen-state friction temperature: the tstar\_prev INPUT of the first-converged update (the state before the converged update, tstar\_{k-1}), pinned by frozen\_state\_select once conv\_prev = 1 and carried unchanged through the remaining updates, \[K\] |
| `frozen_qstar_prev` | `kg/kg` |  | frozen-state friction humidity: the qstar\_prev INPUT of the first-converged update (the state before the converged update, qstar\_{k-1}), pinned by frozen\_state\_select once conv\_prev = 1 and carried unchanged through the remaining updates, \[kg/kg\] |
| `frozen_rdn_prev` | `1` |  | frozen-state neutral 10-m sqrt drag coefficient: the rdn\_prev INPUT of the first-converged update (the state before the converged update, rdn\_{k-1}), pinned by frozen\_state\_select once conv\_prev = 1 and carried unchanged through the remaining updates; the parent's exit mount feeds it to the clamped wind shift rdw of F90:272 and u10n = vmag\*rdw/rdn of F90:273, \[-\] |

## Observed expressions

$$
hol_{raw} = \mathrm{stability_parameter}\left(ustar=ustar_{prev}, tstar=tstar_{prev}, qstar=qstar_{prev}, thbot=thbot, qbot=qbot, zbot=zbot, karman=karman, g=g, zvir=zvir\right)
$$
_Monin-Obukhov stability parameter z/L at zbot of this update, UNCLAMPED (F90:252-253), computed from the previous update's state; the |hol| \<= 10 sign-preserving clamp of F90:254 is applied by the hol equation below, \[-\]_

$$
hol = \mathrm{stability_parameter_clamp}\left(hol_{raw}=hol_{raw}\right)
$$
_Monin-Obukhov stability parameter z/L at zbot of this update: hol = stability\_parameter\_clamp(hol\_raw), the sign-preserving |hol| \<= 10 clamp of F90:254 applied to the raw value of F90:252-253, \[-\]_

$$
stable = \mathrm{ifelse}\left(\mathrm{>=}\left(hol, \mathrm{const}\left(\right)\right), \mathrm{const}\left(\right), \mathrm{const}\left(\right)\right)
$$
_stability factor of this update (F90:255), 1 stable / 0 unstable, \[-\]_

$$
xsq = \mathrm{max}\left(\sqrt{\left|\mathrm{const}\left(\right) - \mathrm{const}\left(\right) \cdot hol\right|}, \mathrm{const}\left(\right)\right)
$$
_sqrt(|1 - 16\*hol|) floored at 1 of this update (F90:256), \[-\]_

$$
xqq = \sqrt{xsq}
$$
_sqrt(xsq), the Paulson function argument, of this update (F90:257), \[-\]_

$$
psimh = \mathrm{psi_momentum}\left(hol=hol, stable=stable, xqq=xqq\right)
$$
_momentum stability function at zbot of this update (F90:258), \[-\]_

$$
psixh = \mathrm{psi_scalar}\left(hol=hol, stable=stable, xqq=xqq\right)
$$
_scalar (heat/water) stability function at zbot of this update (F90:259), \[-\]_

$$
rdw = \mathrm{exchange_coefficient_shift_clamped}\left(c=rdn_{prev}, alz=alz, psi=psimh, karman=karman\right)
$$
_wind-shift sqrt momentum coefficient with the max(..., -0.5) clamp of this update (F90:272), computed from the pre-update rdn\_prev, \[-\]_

$$
u10n = \frac{vmag \cdot rdw}{rdn_{prev}}
$$
_10-m neutral wind from the pre-update drag coefficient of this update (F90:273), \[m/s\]_

$$
rdn = \sqrt{\mathrm{neutral_drag_coefficient}\left(u=u10n\right)}
$$
_updated neutral 10-m sqrt drag coefficient sqrt(cdn(u10n)) of this update (F90:276), \[-\]_

$$
rhn = \mathrm{neutral_heat_coefficient}\left(stable=stable\right)
$$
_updated neutral 10-m sqrt heat coefficient of this update (F90:278), recomputed from this update's stability, \[-\]_

$$
rd = \mathrm{exchange_coefficient_shift}\left(c=rdn, alz=alz, psi=psimh, karman=karman\right)
$$
_sqrt momentum exchange coefficient shifted to zbot of this update (F90:282), \[-\]_

$$
rh = \mathrm{exchange_coefficient_shift}\left(c=rhn, alz=alz, psi=psixh, karman=karman\right)
$$
_sqrt heat exchange coefficient shifted to zbot of this update (F90:283), \[-\]_

$$
re = \mathrm{exchange_coefficient_shift}\left(c=ren, alz=alz, psi=psixh, karman=karman\right)
$$
_sqrt water exchange coefficient shifted to zbot of this update (F90:284), \[-\]_

$$
ustar = rd \cdot vmag
$$
_friction velocity rd\*vmag of this update (F90:286), \[m/s\]_

$$
tstar = rh \cdot delt
$$
_friction temperature rh\*delt of this update (F90:287), \[K\]_

$$
qstar = re \cdot delq
$$
_friction humidity re\*delq of this update (F90:288), \[kg/kg\]_

$$
conv = \mathrm{ifelse}\left(\mathrm{<=}\left(\frac{\left|ustar - ustar_{prev}\right|}{ustar}, \mathrm{const}\left(\right)\right), \mathrm{const}\left(\right), \mathrm{const}\left(\right)\right)
$$
_convergence flag of this update: |(ustar - ustar\_prev)/ustar| \<= flux\_convergence = 0.01 (the Fortran exit test of F90:286-287), 1 converged / 0 not, \[-\]_

$$
frozen_{ustar\,prev} = \mathrm{frozen_state_select}\left(value=ustar_{prev}, frozen=frozen_{ustar\,prev\,in}, conv=conv_{prev}\right)
$$
_frozen-state friction velocity: the ustar\_prev INPUT of the first-converged update (the state before the converged update, ustar\_{k-1}), pinned by frozen\_state\_select once conv\_prev = 1 and carried unchanged through the remaining updates; the parent's exit mount recomputes the exit-state fields from this and the other three frozen states, \[m/s\]_

$$
frozen_{tstar\,prev} = \mathrm{frozen_state_select}\left(value=tstar_{prev}, frozen=frozen_{tstar\,prev\,in}, conv=conv_{prev}\right)
$$
_frozen-state friction temperature: the tstar\_prev INPUT of the first-converged update (the state before the converged update, tstar\_{k-1}), pinned by frozen\_state\_select once conv\_prev = 1 and carried unchanged through the remaining updates, \[K\]_

$$
frozen_{qstar\,prev} = \mathrm{frozen_state_select}\left(value=qstar_{prev}, frozen=frozen_{qstar\,prev\,in}, conv=conv_{prev}\right)
$$
_frozen-state friction humidity: the qstar\_prev INPUT of the first-converged update (the state before the converged update, qstar\_{k-1}), pinned by frozen\_state\_select once conv\_prev = 1 and carried unchanged through the remaining updates, \[kg/kg\]_

$$
frozen_{rdn\,prev} = \mathrm{frozen_state_select}\left(value=rdn_{prev}, frozen=frozen_{rdn\,prev\,in}, conv=conv_{prev}\right)
$$
_frozen-state neutral 10-m sqrt drag coefficient: the rdn\_prev INPUT of the first-converged update (the state before the converged update, rdn\_{k-1}), pinned by frozen\_state\_select once conv\_prev = 1 and carried unchanged through the remaining updates; the parent's exit mount feeds it to the clamped wind shift rdw of F90:272 and u10n = vmag\*rdw/rdn of F90:273, \[-\]_

## Raw .esm

<details><summary>Raw .esm JSON (this component)</summary>

```json
{
  "expression_template_imports": [
    {
      "ref": "./cmeps_templates.esm"
    }
  ],
  "variables": {
    "vmag": {
      "type": "parameter",
      "units": "m/s",
      "default": 2.7173990384428897,
      "description": "wind magnitude used in the update (F90:193-196), coupled from the parent for every mount, [m/s]"
    },
    "delt": {
      "type": "parameter",
      "units": "K",
      "default": -3.3865700201501454,
      "description": "potential temperature difference thbot - ts (F90:223), coupled from the parent for every mount, [K]"
    },
    "delq": {
      "type": "parameter",
      "units": "kg/kg",
      "default": -0.0022648194698895925,
      "description": "specific humidity difference qbot - ssq (F90:224), coupled from the parent for every mount, [kg/kg]"
    },
    "alz": {
      "type": "parameter",
      "units": "1",
      "default": 0.0,
      "description": "ln(zbot/zref) with zref = 10 m (F90:225), coupled from the parent for every mount, [-]"
    },
    "zbot": {
      "type": "parameter",
      "units": "m",
      "default": 10.0,
      "description": "height of the lowest atmosphere model level (F90:56), used by the Monin-Obukhov stability parameter of F90:252-254, coupled from the parent for every mount, [m]"
    },
    "thbot": {
      "type": "parameter",
      "units": "K",
      "default": 271.666139623882,
      "description": "potential temperature at zbot (F90:59), used by the Monin-Obukhov stability parameter, coupled from the parent for every mount, [K]"
    },
    "qbot": {
      "type": "parameter",
      "units": "kg/kg",
      "default": 0.0020241880033025007,
      "description": "specific humidity at zbot (F90:60), used by the Monin-Obukhov stability parameter, coupled from the parent for every mount, [kg/kg]"
    },
    "ren": {
      "type": "parameter",
      "units": "1",
      "default": 0.0346,
      "description": "neutral 10-m sqrt water exchange coefficient = 0.0346, constant across the iteration (F90:277), not coupled (the parent carries the same constant), [-]"
    },
    "karman": {
      "type": "parameter",
      "units": "1",
      "default": 0.4,
      "description": "von Karman constant = 0.4 (shr_const_mod.F90:32), the exchange-coefficient shift denominator of F90:272/282-284; declared as a parameter with default, not coupled (the parent carries the same constant), [-]"
    },
    "g": {
      "type": "parameter",
      "units": "m/s^2",
      "default": 9.80616,
      "description": "gravitational acceleration = 9.80616 m/s^2 (shr_const_mod.F90:21), used by the Monin-Obukhov stability parameter of F90:252-253; declared as a parameter with default, not coupled (the parent carries the same constant), [m/s2]"
    },
    "zvir": {
      "type": "parameter",
      "units": "1",
      "default": 0.6077930728241565,
      "description": "molecular-weight ratio zvir = 28.966/18.016 - 1 (shr_const_mod.F90:31), the 1/zvir + qbot denominator of the stability parameter of F90:252-253; declared as a parameter with default, not coupled (the parent carries the same constant), [-]"
    },
    "ustar_prev": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.09959207536705793,
      "description": "previous update's friction velocity (ustar0 for the 1st mount, ustar_{k-1} for the k-th): input of the stability parameter and of the convergence test |(ustar - ustar_prev)/ustar| <= 0.01 (F90:286-287), [m/s]"
    },
    "tstar_prev": {
      "type": "parameter",
      "units": "K",
      "default": -0.11074083965890975,
      "description": "previous update's friction temperature (tstar0 for the 1st mount), input of the stability parameter of F90:252-254, [K]"
    },
    "qstar_prev": {
      "type": "parameter",
      "units": "kg/kg",
      "default": -7.83627536581799e-05,
      "description": "previous update's friction humidity (qstar0 for the 1st mount), input of the stability parameter of F90:252-254, [kg/kg]"
    },
    "rdn_prev": {
      "type": "parameter",
      "units": "1",
      "default": 0.03664977942441817,
      "description": "pre-update neutral 10-m sqrt drag coefficient (rdn0 for the 1st mount, rdn_{k-1} for the k-th): used by the clamped wind shift rdw of F90:272 and the 10-m neutral wind u10n = vmag*rdw/rdn_prev of F90:273, [-]"
    },
    "conv_prev": {
      "type": "parameter",
      "units": "1",
      "default": 0.0,
      "description": "previous update's convergence flag (0 for the 1st mount, conv_{k-1} for the k-th): when 1, the frozen-state fields stop updating and carry the first-converged state, [-]"
    },
    "frozen_ustar_prev_in": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.0,
      "description": "previous update's frozen_ustar_prev value, threaded from the previous mount's frozen_ustar_prev (default 0.0 for the 1st mount, where conv_prev = 0 selects the fresh value anyway), [-]"
    },
    "frozen_tstar_prev_in": {
      "type": "parameter",
      "units": "K",
      "default": 0.0,
      "description": "previous update's frozen_tstar_prev value, threaded from the previous mount's frozen_tstar_prev (default 0.0 for the 1st mount, where conv_prev = 0 selects the fresh value anyway), [-]"
    },
    "frozen_qstar_prev_in": {
      "type": "parameter",
      "units": "kg/kg",
      "default": 0.0,
      "description": "previous update's frozen_qstar_prev value, threaded from the previous mount's frozen_qstar_prev (default 0.0 for the 1st mount, where conv_prev = 0 selects the fresh value anyway), [-]"
    },
    "frozen_rdn_prev_in": {
      "type": "parameter",
      "units": "1",
      "default": 0.0,
      "description": "previous update's frozen_rdn_prev value, threaded from the previous mount's frozen_rdn_prev (default 0.0 for the 1st mount, where conv_prev = 0 selects the fresh value anyway), [-]"
    },
    "hol_raw": {
      "type": "unknown",
      "units": "1",
      "description": "Monin-Obukhov stability parameter z/L at zbot of this update, UNCLAMPED (F90:252-253), computed from the previous update's state; the |hol| <= 10 sign-preserving clamp of F90:254 is applied by the hol equation below, [-]"
    },
    "hol": {
      "type": "unknown",
      "units": "1",
      "description": "Monin-Obukhov stability parameter z/L at zbot of this update: hol = stability_parameter_clamp(hol_raw), the sign-preserving |hol| <= 10 clamp of F90:254 applied to the raw value of F90:252-253, [-]"
    },
    "stable": {
      "type": "unknown",
      "units": "1",
      "description": "stability factor of this update (F90:255), 1 stable / 0 unstable, [-]"
    },
    "xsq": {
      "type": "unknown",
      "units": "1",
      "description": "sqrt(|1 - 16*hol|) floored at 1 of this update (F90:256), [-]"
    },
    "xqq": {
      "type": "unknown",
      "units": "1",
      "description": "sqrt(xsq), the Paulson function argument, of this update (F90:257), [-]"
    },
    "psimh": {
      "type": "unknown",
      "units": "1",
      "description": "momentum stability function at zbot of this update (F90:258), [-]"
    },
    "psixh": {
      "type": "unknown",
      "units": "1",
      "description": "scalar (heat/water) stability function at zbot of this update (F90:259), [-]"
    },
    "rdw": {
      "type": "unknown",
      "units": "1",
      "description": "wind-shift sqrt momentum coefficient with the max(..., -0.5) clamp of this update (F90:272), computed from the pre-update rdn_prev, [-]"
    },
    "u10n": {
      "type": "unknown",
      "units": "m/s",
      "description": "10-m neutral wind from the pre-update drag coefficient of this update (F90:273), [m/s]"
    },
    "rdn": {
      "type": "unknown",
      "units": "1",
      "description": "updated neutral 10-m sqrt drag coefficient sqrt(cdn(u10n)) of this update (F90:276), [-]"
    },
    "rhn": {
      "type": "unknown",
      "units": "1",
      "description": "updated neutral 10-m sqrt heat coefficient of this update (F90:278), recomputed from this update's stability, [-]"
    },
    "rd": {
      "type": "unknown",
      "units": "1",
      "description": "sqrt momentum exchange coefficient shifted to zbot of this update (F90:282), [-]"
    },
    "rh": {
      "type": "unknown",
      "units": "1",
      "description": "sqrt heat exchange coefficient shifted to zbot of this update (F90:283), [-]"
    },
    "re": {
      "type": "unknown",
      "units": "1",
      "description": "sqrt water exchange coefficient shifted to zbot of this update (F90:284), [-]"
    },
    "ustar": {
      "type": "unknown",
      "units": "m/s",
      "description": "friction velocity rd*vmag of this update (F90:286), [m/s]"
    },
    "tstar": {
      "type": "unknown",
      "units": "K",
      "description": "friction temperature rh*delt of this update (F90:287), [K]"
    },
    "qstar": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "friction humidity re*delq of this update (F90:288), [kg/kg]"
    },
    "conv": {
      "type": "unknown",
      "units": "1",
      "description": "convergence flag of this update: |(ustar - ustar_prev)/ustar| <= flux_convergence = 0.01 (the Fortran exit test of F90:286-287), 1 converged / 0 not, [-]"
    },
    "frozen_ustar_prev": {
      "type": "unknown",
      "units": "m/s",
      "description": "frozen-state friction velocity: the ustar_prev INPUT of the first-converged update (the state before the converged update, ustar_{k-1}), pinned by frozen_state_select once conv_prev = 1 and carried unchanged through the remaining updates; the parent's exit mount recomputes the exit-state fields from this and the other three frozen states, [m/s]"
    },
    "frozen_tstar_prev": {
      "type": "unknown",
      "units": "K",
      "description": "frozen-state friction temperature: the tstar_prev INPUT of the first-converged update (the state before the converged update, tstar_{k-1}), pinned by frozen_state_select once conv_prev = 1 and carried unchanged through the remaining updates, [K]"
    },
    "frozen_qstar_prev": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "frozen-state friction humidity: the qstar_prev INPUT of the first-converged update (the state before the converged update, qstar_{k-1}), pinned by frozen_state_select once conv_prev = 1 and carried unchanged through the remaining updates, [kg/kg]"
    },
    "frozen_rdn_prev": {
      "type": "unknown",
      "units": "1",
      "description": "frozen-state neutral 10-m sqrt drag coefficient: the rdn_prev INPUT of the first-converged update (the state before the converged update, rdn_{k-1}), pinned by frozen_state_select once conv_prev = 1 and carried unchanged through the remaining updates; the parent's exit mount feeds it to the clamped wind shift rdw of F90:272 and u10n = vmag*rdw/rdn of F90:273, [-]"
    }
  },
  "equations": [
    {
      "lhs": "hol_raw",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "stability_parameter",
        "bindings": {
          "ustar": "ustar_prev",
          "tstar": "tstar_prev",
          "qstar": "qstar_prev",
          "thbot": "thbot",
          "qbot": "qbot",
          "zbot": "zbot",
          "karman": "karman",
          "g": "g",
          "zvir": "zvir"
        }
      }
    },
    {
      "lhs": "hol",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "stability_parameter_clamp",
        "bindings": {
          "hol_raw": "hol_raw"
        }
      }
    },
    {
      "lhs": "stable",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">=",
            "args": [
              "hol",
              {
                "op": "const",
                "args": [],
                "value": 0.0,
                "units": "1"
              }
            ]
          },
          {
            "op": "const",
            "args": [],
            "value": 1.0,
            "units": "1"
          },
          {
            "op": "const",
            "args": [],
            "value": 0.0,
            "units": "1"
          }
        ]
      }
    },
    {
      "lhs": "xsq",
      "rhs": {
        "op": "max",
        "args": [
          {
            "op": "sqrt",
            "args": [
              {
                "op": "abs",
                "args": [
                  {
                    "op": "-",
                    "args": [
                      {
                        "op": "const",
                        "args": [],
                        "value": 1.0,
                        "units": "1"
                      },
                      {
                        "op": "*",
                        "args": [
                          {
                            "op": "const",
                            "args": [],
                            "value": 16.0,
                            "units": "1"
                          },
                          "hol"
                        ]
                      }
                    ]
                  }
                ]
              }
            ]
          },
          {
            "op": "const",
            "args": [],
            "value": 1.0,
            "units": "1"
          }
        ]
      }
    },
    {
      "lhs": "xqq",
      "rhs": {
        "op": "sqrt",
        "args": [
          "xsq"
        ]
      }
    },
    {
      "lhs": "psimh",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "psi_momentum",
        "bindings": {
          "hol": "hol",
          "stable": "stable",
          "xqq": "xqq"
        }
      }
    },
    {
      "lhs": "psixh",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "psi_scalar",
        "bindings": {
          "hol": "hol",
          "stable": "stable",
          "xqq": "xqq"
        }
      }
    },
    {
      "lhs": "rdw",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "exchange_coefficient_shift_clamped",
        "bindings": {
          "c": "rdn_prev",
          "alz": "alz",
          "psi": "psimh",
          "karman": "karman"
        }
      }
    },
    {
      "lhs": "u10n",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "*",
            "args": [
              "vmag",
              "rdw"
            ]
          },
          "rdn_prev"
        ]
      }
    },
    {
      "lhs": "rdn",
      "rhs": {
        "op": "sqrt",
        "args": [
          {
            "op": "apply_expression_template",
            "args": [],
            "name": "neutral_drag_coefficient",
            "bindings": {
              "u": "u10n"
            }
          }
        ]
      }
    },
    {
      "lhs": "rhn",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "neutral_heat_coefficient",
        "bindings": {
          "stable": "stable"
        }
      }
    },
    {
      "lhs": "rd",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "exchange_coefficient_shift",
        "bindings": {
          "c": "rdn",
          "alz": "alz",
          "psi": "psimh",
          "karman": "karman"
        }
      }
    },
    {
      "lhs": "rh",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "exchange_coefficient_shift",
        "bindings": {
          "c": "rhn",
          "alz": "alz",
          "psi": "psixh",
          "karman": "karman"
        }
      }
    },
    {
      "lhs": "re",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "exchange_coefficient_shift",
        "bindings": {
          "c": "ren",
          "alz": "alz",
          "psi": "psixh",
          "karman": "karman"
        }
      }
    },
    {
      "lhs": "ustar",
      "rhs": {
        "op": "*",
        "args": [
          "rd",
          "vmag"
        ]
      }
    },
    {
      "lhs": "tstar",
      "rhs": {
        "op": "*",
        "args": [
          "rh",
          "delt"
        ]
      }
    },
    {
      "lhs": "qstar",
      "rhs": {
        "op": "*",
        "args": [
          "re",
          "delq"
        ]
      }
    },
    {
      "lhs": "conv",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": "<=",
            "args": [
              {
                "op": "/",
                "args": [
                  {
                    "op": "abs",
                    "args": [
                      {
                        "op": "-",
                        "args": [
                          "ustar",
                          "ustar_prev"
                        ]
                      }
                    ]
                  },
                  "ustar"
                ]
              },
              {
                "op": "const",
                "args": [],
                "value": 0.01,
                "units": "1"
              }
            ]
          },
          {
            "op": "const",
            "args": [],
            "value": 1.0,
            "units": "1"
          },
          {
            "op": "const",
            "args": [],
            "value": 0.0,
            "units": "1"
          }
        ]
      }
    },
    {
      "lhs": "frozen_ustar_prev",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "frozen_state_select",
        "bindings": {
          "value": "ustar_prev",
          "frozen": "frozen_ustar_prev_in",
          "conv": "conv_prev"
        }
      }
    },
    {
      "lhs": "frozen_tstar_prev",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "frozen_state_select",
        "bindings": {
          "value": "tstar_prev",
          "frozen": "frozen_tstar_prev_in",
          "conv": "conv_prev"
        }
      }
    },
    {
      "lhs": "frozen_qstar_prev",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "frozen_state_select",
        "bindings": {
          "value": "qstar_prev",
          "frozen": "frozen_qstar_prev_in",
          "conv": "conv_prev"
        }
      }
    },
    {
      "lhs": "frozen_rdn_prev",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "frozen_state_select",
        "bindings": {
          "value": "rdn_prev",
          "frozen": "frozen_rdn_prev_in",
          "conv": "conv_prev"
        }
      }
    }
  ]
}
```

</details>
