---
title: "Dynamics"
slug: "dynamics"
domains: ["cryosphere"]
component_types: ["model"]
subdomains: ["cice"]
domain: "cryosphere"
subdomain: "cice"
component_type: "model"
esm_version: "2.0.0"
esm_path: "components/cryosphere/cice/cice_dynamics.esm"
reference: "Hunke, E. C., Allard, R., Bailey, D. A., Blain, P., Craig, A., Dupont, F., ... & Roberts, A. F. (2023). CICE-Consortium Icepack v1.2.4 and CICE v6.3.22: documentation and user's guide. Los Alamos National Laboratory (LA-UR-23-31851)."
description: "CICE sea-ice dynamics (stage 2 of the EqESM project): the B-grid momentum balance and the classic-EVP stress evolution of the default kdyn = 1 (EVP) configuration of cesm3_cice6_6_3_22, lowered onto the traced 3x5 subdomain (N_I = 3 T cells along x, N_J = 5 along y) of the stage-1 dump with the EarthSciDiscretizations CICE B-grid rules (grids/cice_bgrid): strain_rates_divu/tension/shear lower D(uvel,x)+D(vvel,y), D(uvel,x)-D(vvel,y), D(uvel,y)+D(vvel,x) to the four-corner (NE/NW/SW/SE) staggered strain-rate combinations of strain_rates (ice_dyn_shared.F90:2094-2175), and stress_divergence_strintx/strinty lower D(sigma11,x)+D(sigma12,y) and D(sigma12,x)+D(sigma22,y) to the B-grid stress integrals strintx/strinty = uarear*(str1 - str2 + str3 - str4) of stepu (ice_dyn_evp.F90:1698-1765, 958-961). The Fortran integrates the momentum equation in stepu (ice_dyn_shared.F90:923-964) inside the ndte = 120 subcycles of evp (ice_dyn_evp.F90:259-1447), solving implicitly with the intermediates vrel = aiX*rhow*Cw*|u_ocn - u| (F90:931-932), taux/tauy = vrel*waterx/y with the cosw/sinw rotation of the ocean velocity (F90:817-818; the default cosw = 1, sinw = 0; the full coupled form is carried here as in dyn_finish, F90:1345-1348), Cb = TbU/(|u| + u0) (F90:937), cca = (brlx + revp)*Umassdti + vrel*cosw + Cb, ccb = fm + sign(1,fm)*vrel*sinw, ab2 = cca^2 + ccb^2, cc1/cc2 (F90:949-956) and the update uvel = (cca*cc1 + ccb*cc2)/ab2, vvel = (cca*cc2 - ccb*cc1)/ab2 (F90:958-959); the model writes the continuous limit m*du/dt = tau_a + tau_tilt + tau_o + div(sigma) - Cb*u + m*f*khat x u instead (the implicit-solve algebra cca/ccb/ab2/cc1/cc2 is solver machinery, documented here rather than transcribed). The stress evolution: the classic-EVP under-relaxed maps stressp_new = (stressp*(1-arlx1i*revp) + arlx1i*(zetax2*divu - rep_prs))*denom1 etc. (stress, ice_dyn_evp.F90:1584-1609) with arlx = 2*elasticDamp*ndte, arlx1i = 1/arlx, brlx = ndte, denom1 = 1/(1+arlx1i) for revised_evp = .false. (set_evp_parameters, ice_dyn_shared.F90:451-484), which relax toward the plastic targets zetax2*divu - rep_prs, etax2*tension, 0.5*etax2*shear with the subcycle time step dt/ndte, i.e. the continuous relaxation d(sigma)/dt = (sigma_target - sigma)/Td with Td = 2*elasticDamp*dt (elasticDamp = 0.36 default); here the four-corner staggered stresses stressp_1..4 of the Fortran are carried per corner on the corner axis, and the stressp/stressm/stress12 unknowns ARE the four-corner fields of the dump (newp/newm/new12 ksub1), so no corner collapse is needed. The strain rates of strain_rates are area-weighted (the Fortran comment 'NOTE these are actually strain rates * area (m^2/s)', F90:2119-2120), so divu/tension/shear/Delta carry units m^2/s and the viscosities zetax2 = (1+Ktens)*tmpcalc, etax2 = epp2i*zetax2 with tmpcalc = capping*strength/max(Delta, DminArea) + (1-capping)*strength/(Delta + DminArea) (visc_replpress, ice_dyn_shared.F90:2467-2471, DminArea = DminTarea = deltaminEVP*dxT*dyT) carry kg/(m^2 s); rep_prs = (1-Ktens)*tmpcalc*Delta (F90:2470) is N/m. The ice strength P is the run's kstrength = 1 Rothrock (1975) potential-energy form (icepack_ice_strength, icepack_mechred.F90:1660-1712, with the D-class krdg_partic = krdg_redist = 1 and mu_rdg = 4): the open-water fraction aice0 = 1 - aice, the cumulative distribution Gsum and its normalization (ridge_itd, F90:848-889), the exponential participation functions apartic(0..ncat) (F90:919-934), the exponential redistribution hrmin/hrexp/krdg (F90:1004-1010), aksum (F90:1031-1036) and strength = Cf*Cp*sum_n(apartic*dh2rdg)/aksum (F90:1697-1710), evaluated per T cell from the transported aicen/vicen and pinned against cice_ice_strength.csv at all 15 traced cells (rel 1e-12); the ridge redistribution itself (ridge_shift of area/volume/enthalpy between categories) remains outside this model. The ocean-ice stress magnitude uses the dump's aiX = 1 - exp(-Cb_ocn*(1-aice)) (the cap's aice_init-based concentration, ice_dyn_shared.F90:928-930; aiX is a dump parameter here, NOT derived from aicen -- the 4-cell U-point average misses up to 2.6e-3 of the cap value, see README.md). The coupled momentum + stress ODEs are integrated over one EVP subcycle (dte = 30 s) in the test cice_dynamics_evp_subcycle_integrated, with strairx/strairy recovered from the momentum dump's forcex/forcey, and the interior stresses asserted against the dumped subcycle update with per-assertion tolerances of 0.6x the dumped increment (scheme-difference tolerances: the model's continuous momentum ODE is not the Fortran's semi-implicit pseudo-time stepu, so the velocities are not asserted; the cap test cice_coupling.esm pins the stepu partials vrel*waterx/y). Import contract: the model declares the N_I/N_J/NCAT metaparameters and i/j/corner/ncat index sets locally (the esm CLI 0.4.0/0.6.0 rejects faq-range metaparameter references when a template library is imported with bindings -- RangeSpec round-trip parse bug of the esm CLI), and imports the five B-grid lowering rules by reference from the EarthSciDiscretizations library (${ESD_ROOT} must be set to that repo's checkout when running the tests). The free-name contract of grid.esm: the model supplies dxT, dyT, cxp, cyp, cxm, cym, dxhy, dyhx, HTE, HTN, uarear as its own [i,j] parameters (the pin test overrides them from the dump; the metric derivations and their F90:413-437, 682-703 citations live in grids/cice_bgrid/grid.esm)."
tags: ["cryosphere", "cice", "model", "sea-ice", "dynamics", "evp", "b-grid", "cesm"]
---

## Description

CICE sea-ice dynamics (stage 2 of the EqESM project): the B-grid momentum balance and the classic-EVP stress evolution of the default kdyn = 1 (EVP) configuration of cesm3\_cice6\_6\_3\_22, lowered onto the traced 3x5 subdomain (N\_I = 3 T cells along x, N\_J = 5 along y) of the stage-1 dump with the EarthSciDiscretizations CICE B-grid rules (grids/cice\_bgrid): strain\_rates\_divu/tension/shear lower D(uvel,x)+D(vvel,y), D(uvel,x)-D(vvel,y), D(uvel,y)+D(vvel,x) to the four-corner (NE/NW/SW/SE) staggered strain-rate combinations of strain\_rates (ice\_dyn\_shared.F90:2094-2175), and stress\_divergence\_strintx/strinty lower D(sigma11,x)+D(sigma12,y) and D(sigma12,x)+D(sigma22,y) to the B-grid stress integrals strintx/strinty = uarear\*(str1 - str2 + str3 - str4) of stepu (ice\_dyn\_evp.F90:1698-1765, 958-961). The Fortran integrates the momentum equation in stepu (ice\_dyn\_shared.F90:923-964) inside the ndte = 120 subcycles of evp (ice\_dyn\_evp.F90:259-1447), solving implicitly with the intermediates vrel = aiX\*rhow\*Cw\*|u\_ocn - u| (F90:931-932), taux/tauy = vrel\*waterx/y with the cosw/sinw rotation of the ocean velocity (F90:817-818; the default cosw = 1, sinw = 0; the full coupled form is carried here as in dyn\_finish, F90:1345-1348), Cb = TbU/(|u| + u0) (F90:937), cca = (brlx + revp)\*Umassdti + vrel\*cosw + Cb, ccb = fm + sign(1,fm)\*vrel\*sinw, ab2 = cca^2 + ccb^2, cc1/cc2 (F90:949-956) and the update uvel = (cca\*cc1 + ccb\*cc2)/ab2, vvel = (cca\*cc2 - ccb\*cc1)/ab2 (F90:958-959); the model writes the continuous limit m\*du/dt = tau\_a + tau\_tilt + tau\_o + div(sigma) - Cb\*u + m\*f\*khat x u instead (the implicit-solve algebra cca/ccb/ab2/cc1/cc2 is solver machinery, documented here rather than transcribed). The stress evolution: the classic-EVP under-relaxed maps stressp\_new = (stressp\*(1-arlx1i\*revp) + arlx1i\*(zetax2\*divu - rep\_prs))\*denom1 etc. (stress, ice\_dyn\_evp.F90:1584-1609) with arlx = 2\*elasticDamp\*ndte, arlx1i = 1/arlx, brlx = ndte, denom1 = 1/(1+arlx1i) for revised\_evp = .false. (set\_evp\_parameters, ice\_dyn\_shared.F90:451-484), which relax toward the plastic targets zetax2\*divu - rep\_prs, etax2\*tension, 0.5\*etax2\*shear with the subcycle time step dt/ndte, i.e. the continuous relaxation d(sigma)/dt = (sigma\_target - sigma)/Td with Td = 2\*elasticDamp\*dt (elasticDamp = 0.36 default); here the four-corner staggered stresses stressp\_1..4 of the Fortran are carried per corner on the corner axis, and the stressp/stressm/stress12 unknowns ARE the four-corner fields of the dump (newp/newm/new12 ksub1), so no corner collapse is needed. The strain rates of strain\_rates are area-weighted (the Fortran comment 'NOTE these are actually strain rates \* area (m^2/s)', F90:2119-2120), so divu/tension/shear/Delta carry units m^2/s and the viscosities zetax2 = (1+Ktens)\*tmpcalc, etax2 = epp2i\*zetax2 with tmpcalc = capping\*strength/max(Delta, DminArea) + (1-capping)\*strength/(Delta + DminArea) (visc\_replpress, ice\_dyn\_shared.F90:2467-2471, DminArea = DminTarea = deltaminEVP\*dxT\*dyT) carry kg/(m^2 s); rep\_prs = (1-Ktens)\*tmpcalc\*Delta (F90:2470) is N/m. The ice strength P is the run's kstrength = 1 Rothrock (1975) potential-energy form (icepack\_ice\_strength, icepack\_mechred.F90:1660-1712, with the D-class krdg\_partic = krdg\_redist = 1 and mu\_rdg = 4): the open-water fraction aice0 = 1 - aice, the cumulative distribution Gsum and its normalization (ridge\_itd, F90:848-889), the exponential participation functions apartic(0..ncat) (F90:919-934), the exponential redistribution hrmin/hrexp/krdg (F90:1004-1010), aksum (F90:1031-1036) and strength = Cf\*Cp\*sum\_n(apartic\*dh2rdg)/aksum (F90:1697-1710), evaluated per T cell from the transported aicen/vicen and pinned against cice\_ice\_strength.csv at all 15 traced cells (rel 1e-12); the ridge redistribution itself (ridge\_shift of area/volume/enthalpy between categories) remains outside this model. The ocean-ice stress magnitude uses the dump's aiX = 1 - exp(-Cb\_ocn\*(1-aice)) (the cap's aice\_init-based concentration, ice\_dyn\_shared.F90:928-930; aiX is a dump parameter here, NOT derived from aicen -- the 4-cell U-point average misses up to 2.6e-3 of the cap value, see README.md). The coupled momentum + stress ODEs are integrated over one EVP subcycle (dte = 30 s) in the test cice\_dynamics\_evp\_subcycle\_integrated, with strairx/strairy recovered from the momentum dump's forcex/forcey, and the interior stresses asserted against the dumped subcycle update with per-assertion tolerances of 0.6x the dumped increment (scheme-difference tolerances: the model's continuous momentum ODE is not the Fortran's semi-implicit pseudo-time stepu, so the velocities are not asserted; the cap test cice\_coupling.esm pins the stepu partials vrel\*waterx/y). Import contract: the model declares the N\_I/N\_J/NCAT metaparameters and i/j/corner/ncat index sets locally (the esm CLI 0.4.0/0.6.0 rejects faq-range metaparameter references when a template library is imported with bindings -- RangeSpec round-trip parse bug of the esm CLI), and imports the five B-grid lowering rules by reference from the EarthSciDiscretizations library (${ESD\_ROOT} must be set to that repo's checkout when running the tests). The free-name contract of grid.esm: the model supplies dxT, dyT, cxp, cyp, cxm, cym, dxhy, dyhx, HTE, HTN, uarear as its own \[i,j\] parameters (the pin test overrides them from the dump; the metric derivations and their F90:413-437, 682-703 citations live in grids/cice\_bgrid/grid.esm).

## Reference

- Hunke, E. C., Allard, R., Bailey, D. A., Blain, P., Craig, A., Dupont, F., ... & Roberts, A. F. (2023). CICE-Consortium Icepack v1.2.4 and CICE v6.3.22: documentation and user's guide. Los Alamos National Laboratory (LA-UR-23-31851).
- CESM (Community Earth System Model), ESCOMP/CESM: CICE sea-ice source (cesm3_cice6_6_3_22) - ice_dyn_shared.F90, ice_dyn_evp.F90, icepack_mechred.F90 - the reference implementation these components are transcribed from.
- EarthSciModels - the authoritative .esm corpus this component lives in.

## Variables

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `uvel` | `m/s` | `0.0` | x-component of the ice velocity at the U points (the NE corners of the T cells; the momentum state of stepu, ice\_dyn\_evp.F90), \[m/s\] |
| `vvel` | `m/s` | `0.0` | y-component of the ice velocity at the U points, the momentum state, \[m/s\] |
| `stressp` | `N/m` | `0.0` | EVP stress sum stressp = sigma11 + sigma22 at the four cell corners (the Fortran's stressp\_1..4 of the stress dump, newp ksub1), the classic-EVP relaxation state, \[N/m\] |
| `stressm` | `N/m` | `0.0` | EVP stress difference stressm = sigma11 - sigma22 at the four corners (newm ksub1), the classic-EVP relaxation state, \[N/m\] |
| `stress12` | `N/m` | `0.0` | EVP shear stress stress12 = sigma12 at the four corners (new12 ksub1), the classic-EVP relaxation state, \[N/m\] |

## Parameters

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `aicen` | `1` | `0.0` | ice area fraction per category (the coupled ice state, wired from the transport model in the assembly), \[-\] |
| `vicen` | `m` | `0.0` | ice volume per unit grid-cell area per category (wired from the transport model), \[m\] |
| `vsnon` | `m` | `0.0` | snow volume per unit grid-cell area per category (wired from the transport model), \[m\] |
| `strairx` | `N/m^2` | `0.0` | x wind stress on ice (strairx, computed by the assembly's atmo scheme and mapped T-\>U), \[N/m2\] |
| `strairy` | `N/m^2` | `0.0` | y wind stress on ice, \[N/m2\] |
| `uocn` | `m/s` | `0.0` | ocean surface current, x direction at the U points (cap So\_u), \[m/s\] |
| `vocn` | `m/s` | `0.0` | ocean surface current, y direction at the U points (cap So\_v), \[m/s\] |
| `ss_tltx` | `1` | `0.0` | x sea-surface slope for the coupled tilt stress (cap So\_dhdx), \[-\] |
| `ss_tlty` | `1` | `0.0` | y sea-surface slope for the coupled tilt stress (cap So\_dhdy), \[-\] |
| `fcor` | `1/s` | `0.0001` | Coriolis parameter 2\*Omega\*sin(latitude) at the U points (fcor, ice\_dyn\_shared.F90:814), \[1/s\] |
| `hemis` | `1` | `1.0` | hemisphere factor sign(1,fm) of the ocean-stress rotation: +1 where the Coriolis parameter fm is positive, -1 where negative (stepu, ice\_dyn\_shared.F90:944), \[-\] |
| `TbU` | `N/m^2` | `0.0` | seabed stress factor (nonzero only over landfast-ice grounding zones; seabed\_stress\_factor\_LKD/prob, ice\_dyn\_shared.F90:1384-1681), \[N/m2\] |
| `aiX` | `1` | `0.0` | the concentration factor of the ocean-ice stress, aiX = 1 - exp(-Cb\_ocn\*(1-aice\_init)) evaluated by the cap with the ENTRY aice (the dump's aiX column; NOT derived from the model's aicen -- the 4-cell U-point average misses up to 2.6e-3 of the cap value, see README.md), \[-\] |
| `dxT` | `m` | `0.0` | width of the T cell through the middle (the free-name metric of the cice\_bgrid rules; the pin test overrides it from the stress-dump corner-1 columns), \[m\] |
| `dyT` | `m` | `0.0` | height of the T cell through the middle, \[m\] |
| `cxp` | `m` | `0.0` | strain-rate metric coefficient cxp = 1.5\*HTN(i,j) - 0.5\*HTN(i,j-1) (ice\_dyn\_shared.F90:435), \[m\] |
| `cyp` | `m` | `0.0` | strain-rate metric coefficient cyp = 1.5\*HTE(i,j) - 0.5\*HTE(i-1,j) (F90:434), \[m\] |
| `cxm` | `m` | `0.0` | strain-rate metric coefficient cxm = -(1.5\*HTN(i,j-1) - 0.5\*HTN(i,j)) (F90:437), \[m\] |
| `cym` | `m` | `0.0` | strain-rate metric coefficient cym = -(1.5\*HTE(i-1,j) - 0.5\*HTE(i,j)) (F90:436), \[m\] |
| `dxhy` | `m` | `0.0` | half the east-edge-length difference dxhy = 0.5\*(HTE(i,j) - HTE(i-1,j)) (F90:413-414), \[m\] |
| `dyhx` | `m` | `0.0` | half the north-edge-length difference dyhx = 0.5\*(HTN(i,j) - HTN(i,j-1)) (F90:415-416), \[m\] |
| `HTE` | `m` | `0.0` | east edge length of the T cell (the free-name metric of the stress-divergence rules; the pin test overrides the derived values HTE = (3\*cyp - cym)/4 from the dump metrics), \[m\] |
| `HTN` | `m` | `0.0` | north edge length of the T cell (HTN = (3\*cxp - cxm)/4), \[m\] |
| `uarear` | `1/m^2` | `0.0` | inverse U-cell area (the 1/uarea of the momentum dump; uarea = 0.25\*sum of the four surrounding tarea, ice\_grid.F90:703), \[1/m2\] |
| `Cw` | `1` | `0.00536` | ocean-ice neutral drag coefficient Cdn\_ocn (namelist dragio = 0.00536 default, icepack\_parameters.F90:266), \[-\] |
| `gravit` | `m/s^2` | `9.80616` | gravitational acceleration (gravit, icepack\_parameters.F90:56), \[m/s2\] |
| `dt` | `s` | `3600.0` | dynamics timestep (namelist dt; the EVP subcycles ndte = 120 times per step), \[s\] |
| `elasticDamp` | `1` | `0.36` | elastic damping parameter of the EVP scheme (namelist elasticDamp = 0.36), \[-\] |
| `ndte` | `1` | `120.0` | number of EVP subcycles per dynamics step (namelist ndte = 120), \[-\] |
| `e_plasticpot` | `1` | `2.0` | ratio of the major to minor axes of the elliptical plastic potential (namelist e\_plasticpot = 2; the folded constants epp2i = 1/e\_plasticpot^2 and e\_factor are carried separately), \[-\] |
| `e_yieldcurve` | `1` | `2.0` | ratio of the major to minor axes of the elliptical yield curve (namelist e\_yieldcurve = 2), \[-\] |
| `capping` | `1` | `1.0` | 1 for the capped viscosity form strength/max(Delta, DminArea), 0 for strength/(Delta + DminArea) (namelist capping = 1), \[-\] |
| `Ktens` | `1` | `0.0` | tensile strength coefficient (namelist Ktens = 0, the Lemieux et al. 2016 tensile strength is off), \[-\] |
| `cosw` | `1` | `1.0` | cosine of the ocean-current rotation angle (namelist cosw = 1, no rotation), \[-\] |
| `sinw` | `1` | `0.0` | sine of the ocean-current rotation angle (namelist sinw = 0), \[-\] |
| `u0` | `m/s` | `5e-05` | velocity floor in the seabed stress denominator (namelist u0 = 5e-5 m/s), \[m/s\] |
| `deltaminEVP` | `1/s` | `1e-11` | minimum strain rate for the EVP viscosities (deltaminEVP = 1e-11 s^-1, ice\_init.F90:454; DminTarea = deltaminEVP\*tarea), \[1/s\] |
| `arlx` | `1` | `86.4` | classic-EVP elastic parameter arlx = 2\*elasticDamp\*ndte = 86.4 (set\_evp\_parameters, ice\_dyn\_shared.F90:474-475), \[-\] |
| `arlx1i` | `1` | `0.011574074074074073` | inverse elastic parameter arlx1i = 1/arlx = 1/86.4 (set\_evp\_parameters, F90:476), \[-\] |
| `brlx` | `1` | `120.0` | classic-EVP parameter brlx = ndte = 120 (set\_evp\_parameters, F90:477), \[-\] |
| `denom1` | `1` | `0.988558352402746` | classic-EVP denominator denom1 = 1/(1+arlx1i) = 86.4/87.4 (set\_evp\_parameters, F90:478), \[-\] |
| `epp2i` | `1` | `0.25` | inverse plastic-potential eccentricity squared epp2i = 1/e\_plasticpot^2 = 0.25 (set\_evp\_parameters, F90:464), \[-\] |
| `e_factor` | `1` | `0.25` | yield-curve factor of the Delta invariant e\_factor = e\_yieldcurve^2/e\_plasticpot^4 = 0.25 (set\_evp\_parameters, F90:465), \[-\] |

## Observed

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `sigma11` | `N/m` | `0.0` | normal stress component sigma11 = (stressp + stressm)/2 at the four corners, \[N/m\] |
| `sigma22` | `N/m` | `0.0` | normal stress component sigma22 = (stressp - stressm)/2, \[N/m\] |
| `sigma12` | `N/m` | `0.0` | shear stress component sigma12 = stress12, \[N/m\] |
| `strintx` | `N/m^2` | `0.0` | x divergence of the internal stress tensor at the U points, the rewrite target strintx = D(sigma11,x) + D(sigma12,y) lowered by the stress\_divergence\_strintx rule to strintx = uarear\*(str1 - str2 + str3 - str4) of stepu (ice\_dyn\_evp.F90:1698-1765, 958-961), \[N/m2\] |
| `strinty` | `N/m^2` | `0.0` | y divergence of the internal stress tensor, the rewrite target strinty = D(sigma12,x) + D(sigma22,y) (strinty = uarear\*(str5 - str6 + str7 - str8), F90:959-961), \[N/m2\] |
| `divu` | `m^2/s` | `0.0` | strain-rate divergence divu = D(u,x) + D(v,y) at the four corners, the rewrite target of the strain\_rates\_divu rule (strain\_rates, ice\_dyn\_shared.F90:2094-2105; the Fortran corner values are area-weighted: 'NOTE these are actually strain rates \* area (m^2/s)', F90:2119-2120), \[m2/s\] |
| `tension` | `m^2/s` | `0.0` | tension strain rate tension = D(u,x) - D(v,y) at the four corners (strain\_rates, F90:2108-2119), area-weighted, \[m2/s\] |
| `shear` | `m^2/s` | `0.0` | shearing strain rate shear = D(u,y) + D(v,x) = 2\*e12 at the four corners (strain\_rates, F90:2122-2133), area-weighted, \[m2/s\] |
| `Delta` | `m^2/s` | `0.0` | strain-rate invariant of the elliptical yield curve, Delta = sqrt(divu^2 + e\_factor\*(tension^2 + shear^2)) (strain\_rates, F90:2156-2159), area-weighted, \[m2/s\] |
| `aice0` | `1` | `0.0` | open-water area fraction aice0 = 1 - aice (aggregate\_area / icepack\_aggregate, the aice0 argument of icepack\_ice\_strength and ridge\_itd, icepack\_mechred.F90:1660-1690; the stage-1 cice\_ice\_strength.csv aice0 column equals 1 - aice to 1e-17 at every traced cell), \[-\] |
| `gsum0` | `1` | `0.0` | open-water term of the ridge cumulative distribution Gsum(0) = aice0 for aice0 \> puny else 0 (ridge\_itd, icepack\_mechred.F90:851-855), \[-\] |
| `gsum` | `1` | `0.0` | cumulative ice-area part of the ridge distribution sum\_{m\<=n} aicen(m) for aicen(m) \> puny (ridge\_itd, icepack\_mechred.F90:858-880; Gsum(n) = gsum0 + gsum(n)), \[-\] |
| `gsum_total` | `1` | `0.0` | total participating area Gsum(ncat) = gsum0 + sum\_n aicen(n) (F90:884), \[-\] |
| `work` | `1` | `0.0` | normalization work = 1/Gsum(ncat) for Gsum(ncat) \> 0, else 0 (F90:884-885), \[-\] |
| `gsum_norm` | `1` | `0.0` | normalized cumulative distribution Gsum(n)\*work (F90:886-888), \[-\] |
| `gsum_prev_norm` | `1` | `0.0` | normalized cumulative distribution of the previous category Gsum(n-1)\*work = (Gsum(n) - aicen(n))\*work (F90:886-888, 929-933; Gsum(0) = gsum0), \[-\] |
| `apartic0` | `1` | `0.0` | open-water participation function apartic(0) = (1 - exp(-Gsum(0)/astar))/(1 - exp(-1/astar)) (ridge\_itd krdg\_partic = 1, icepack\_mechred.F90:919-934, astar = 0.05), \[-\] |
| `apartic` | `1` | `0.0` | per-category participation function apartic(n) = \[exp(-Gsum(n-1)/astar) - exp(-Gsum(n)/astar)\]/(1 - exp(-1/astar)) (F90:919-934), \[-\] |
| `hi_rdg` | `m` | `0.0` | per-category thickness of the ridging ice hi = max(vicen/aicen, puny) for aicen \> puny else 0 (F90:1006-1007), \[m\] |
| `hrmin` | `m` | `0.0` | per-category minimum ridge thickness hrmin = min(2\*hi, hi + maxraft), maxraft = 1 m (krdg\_redist = 1, F90:1008), \[m\] |
| `hrexp` | `m` | `0.0` | per-category ridge e-folding thickness hrexp = mu\_rdg\*sqrt(hi), mu\_rdg = 4 m^(1/2) (D-class namelist; F90:1009), \[m\] |
| `krdg` | `1` | `0.0` | mean ridge thickness over the thickness of the ridging ice krdg = (hrmin + hrexp)/hi, else the krdg = 1 default (F90:863, 1010), \[-\] |
| `aksum` | `1` | `0.0` | net ice area removed over the total area participating aksum = apartic(0) + sum\_n apartic(n)\*(1 - 1/krdg(n)) (F90:1031-1036), \[-\] |
| `strength` | `N/m` | `0.0` | ice strength P of the D-class kstrength = 1 Rothrock (1975) potential-energy formulation with the exponential participation and redistribution functions krdg\_partic = krdg\_redist = 1 (icepack\_ice\_strength, icepack\_mechred.F90:1660-1712): strength = Cf\*Cp\*sum\_n(apartic(n)\*dh2rdg(n))/aksum with dh2rdg = -hi^2 + (hrmin^2 + 2\*hrmin\*hrexp + 2\*hrexp^2)/krdg, Cf = 17 (icepack\_parameters.F90:261), Cp = (gravit/2)\*(rhow - rhoi)\*rhoi/rhow (F90:2814); the same law as the IceCap Rothrock probe of cice\_coupling.esm, here evaluated per T cell from the transported aicen/vicen, and pinned against cice\_ice\_strength.csv at all 15 traced cells. The Hibler (1979) kstrength = 0 form P = Pstar\*vice\*exp(-Cstar\*(1-aice)) stays available as the ice\_strength\_hibler template but is not the run's configuration, \[N/m\] |
| `tmpcalc` | `kg/(m^2 s)` | `0.0` | shared scale of the viscosities and replacement pressure at the four corners: capping\*strength/max(Delta, DminTarea) + (1-capping)\*strength/(Delta + DminTarea) (visc\_replpress, ice\_dyn\_shared.F90:2467-2468, applied per corner with the T-cell strength and DminTarea), \[kg/(m2 s)\] |
| `zetax2` | `kg/(m^2 s)` | `0.0` | twice the bulk viscosity zetax2 = (1+Ktens)\*tmpcalc (visc\_replpress, F90:2469), \[kg/(m2 s)\] |
| `etax2` | `kg/(m^2 s)` | `0.0` | twice the shear viscosity etax2 = epp2i\*zetax2 (visc\_replpress, F90:2471), \[kg/(m2 s)\] |
| `rep_prs` | `N/m` | `0.0` | replacement pressure rep\_prs = (1-Ktens)\*tmpcalc\*Delta (visc\_replpress, F90:2470), \[N/m\] |
| `stressp_target` | `N/m` | `0.0` | plastic target of stressp, zetax2\*divu - rep\_prs (the arlx1i-weighted term of the classic-EVP update, stress, ice\_dyn\_evp.F90:1587), \[N/m\] |
| `stressm_target` | `N/m` | `0.0` | plastic target of stressm, etax2\*tension (ice\_dyn\_evp.F90:1595), \[N/m\] |
| `stress12_target` | `N/m` | `0.0` | plastic target of stress12, 0.5\*etax2\*shear (the p5 factor of ice\_dyn\_evp.F90:1603), \[N/m\] |
| `Td` | `s` | `0.0` | classic-EVP stress relaxation time Td = 2\*elasticDamp\*dt (the continuous limit of the under-relaxed subcycle map: arlx1i = 1/(2\*elasticDamp\*ndte) per subcycle of length dt/ndte), \[s\] |
| `aice` | `1` | `0.0` | total ice concentration aice = sum\_ncat aicen (the aice argument of icepack\_ice\_strength, ice\_dyn\_evp.F90:543), \[-\] |
| `vice` | `m` | `0.0` | total ice volume per unit area vice = sum\_ncat vicen, \[m\] |
| `vsno` | `m` | `0.0` | total snow volume per unit area vsno = sum\_ncat vsnon, \[m\] |
| `m` | `kg/m^2` | `0.0` | ice mass per unit area Tmass = rhoi\*vice + rhos\*vsno (dyn\_prep1, ice\_dyn\_shared.F90:540), \[kg/m2\] |
| `vrel` | `kg/(m^2 s)` | `0.0` | relative ocean-ice current times the drag: vrel = aiX\*rhow\*Cw\*\|u\_ocn - uvel\| (stepu, ice\_dyn\_shared.F90:931-932; the aiX concentration of the cap's ocean-ice stress, a dump parameter), \[kg/(m2 s)\] |
| `taux` | `N/m^2` | `0.0` | x ocean-ice stress of the momentum balance, the full coupled form vrel\*((uocn-uvel)\*cosw - (vocn-vvel)\*sinw\*sign(1,fm)) (dyn\_finish, F90:1345-1348); stepu carries only the vrel\*waterx partial term (F90:933-934), pinned in the cap test cice\_coupling.esm, \[N/m2\] |
| `tauy` | `N/m^2` | `0.0` | y ocean-ice stress, vrel\*((vocn-vvel)\*cosw + (uocn-uvel)\*sinw\*sign(1,fm)) (dyn\_finish, F90:1347-1348), \[N/m2\] |
| `Cb` | `kg/(m^2 s)` | `0.0` | linear seabed (basal) stress coefficient Cb = TbU/(\|uvel\| + u0) (stepu, ice\_dyn\_shared.F90:937), \[kg/(m2 s)\] |
| `strtltx` | `N/m^2` | `0.0` | stress due to the sea-surface slope, strtltx = -gravit\*m\*ss\_tltx under ssh\_stress = 'coupled' (dyn\_prep2, ice\_dyn\_shared.F90:826), \[N/m2\] |
| `strtlty` | `N/m^2` | `0.0` | stress due to the sea-surface slope, strtlty = -gravit\*m\*ss\_tlty (F90:827), \[N/m2\] |
| `DminTarea` | `m^2/s` | `0.0` | minimum strain-rate area product DminTarea = deltaminEVP\*dxT\*dyT (the DminArea of visc\_replpress, ice\_dyn\_shared.F90:2467; deltaminEVP = 1e-11 s^-1, ice\_init.F90:454), \[m2/s\] |

## Observed expressions

$$
sigma11 = \frac{stressp + stressm}{2.0}
$$
_normal stress component sigma11 = (stressp + stressm)/2 at the four corners, \[N/m\]_

$$
sigma22 = \frac{stressp - stressm}{2.0}
$$
_normal stress component sigma22 = (stressp - stressm)/2, \[N/m\]_

$$
sigma12 = 1.0 \cdot stress12
$$
_shear stress component sigma12 = stress12, \[N/m\]_

$$
strintx = \mathrm{D}\left(sigma11\right) + \mathrm{D}\left(sigma12\right)
$$
_x divergence of the internal stress tensor at the U points, the rewrite target strintx = D(sigma11,x) + D(sigma12,y) lowered by the stress\_divergence\_strintx rule to strintx = uarear\*(str1 - str2 + str3 - str4) of stepu (ice\_dyn\_evp.F90:1698-1765, 958-961), \[N/m2\]_

$$
strinty = \mathrm{D}\left(sigma12\right) + \mathrm{D}\left(sigma22\right)
$$
_y divergence of the internal stress tensor, the rewrite target strinty = D(sigma12,x) + D(sigma22,y) (strinty = uarear\*(str5 - str6 + str7 - str8), F90:959-961), \[N/m2\]_

$$
divu = \mathrm{D}\left(uvel\right) + \mathrm{D}\left(vvel\right)
$$
_strain-rate divergence divu = D(u,x) + D(v,y) at the four corners, the rewrite target of the strain\_rates\_divu rule (strain\_rates, ice\_dyn\_shared.F90:2094-2105; the Fortran corner values are area-weighted: 'NOTE these are actually strain rates \* area (m^2/s)', F90:2119-2120), \[m2/s\]_

$$
tension = \mathrm{D}\left(uvel\right) - \mathrm{D}\left(vvel\right)
$$
_tension strain rate tension = D(u,x) - D(v,y) at the four corners (strain\_rates, F90:2108-2119), area-weighted, \[m2/s\]_

$$
shear = \mathrm{D}\left(uvel\right) + \mathrm{D}\left(vvel\right)
$$
_shearing strain rate shear = D(u,y) + D(v,x) = 2\*e12 at the four corners (strain\_rates, F90:2122-2133), area-weighted, \[m2/s\]_

$$
Delta = \mathrm{strain_invariant_delta}\left(divu=divu, tension=tension, shear=shear, e_{factor}=e_{factor}\right)
$$
_strain-rate invariant of the elliptical yield curve, Delta = sqrt(divu^2 + e\_factor\*(tension^2 + shear^2)) (strain\_rates, F90:2156-2159), area-weighted, \[m2/s\]_

$$
aice0 = 1.0 - aice
$$
_open-water area fraction aice0 = 1 - aice (aggregate\_area / icepack\_aggregate, the aice0 argument of icepack\_ice\_strength and ridge\_itd, icepack\_mechred.F90:1660-1690; the stage-1 cice\_ice\_strength.csv aice0 column equals 1 - aice to 1e-17 at every traced cell), \[-\]_

$$
gsum0 = \mathrm{ifelse}\left(\mathrm{>}\left(aice0, 1 \times 10^{-11}\right), aice0, 0.0\right)
$$
_open-water term of the ridge cumulative distribution Gsum(0) = aice0 for aice0 \> puny else 0 (ridge\_itd, icepack\_mechred.F90:851-855), \[-\]_

$$
gsum = \mathrm{faq}\left(aicen\right)
$$
_cumulative ice-area part of the ridge distribution sum\_{m\<=n} aicen(m) for aicen(m) \> puny (ridge\_itd, icepack\_mechred.F90:858-880; Gsum(n) = gsum0 + gsum(n)), \[-\]_

$$
gsum_{total} = gsum0 + \mathrm{faq}\left(aicen\right)
$$
_total participating area Gsum(ncat) = gsum0 + sum\_n aicen(n) (F90:884), \[-\]_

$$
work = \mathrm{ifelse}\left(\mathrm{>}\left(gsum_{total}, 0.0\right), \frac{1.0}{gsum_{total}}, 0.0\right)
$$
_normalization work = 1/Gsum(ncat) for Gsum(ncat) \> 0, else 0 (F90:884-885), \[-\]_

$$
gsum_{norm} = \mathrm{faq}\left(gsum0, gsum, work\right)
$$
_normalized cumulative distribution Gsum(n)\*work (F90:886-888), \[-\]_

$$
gsum_{prev\,norm} = \mathrm{faq}\left(gsum0, gsum, work, aicen\right)
$$
_normalized cumulative distribution of the previous category Gsum(n-1)\*work = (Gsum(n) - aicen(n))\*work (F90:886-888, 929-933; Gsum(0) = gsum0), \[-\]_

$$
apartic0 = \mathrm{ridge_participation_exponential}\left(Gprev=0.0, G=gsum0 \cdot work\right)
$$
_open-water participation function apartic(0) = (1 - exp(-Gsum(0)/astar))/(1 - exp(-1/astar)) (ridge\_itd krdg\_partic = 1, icepack\_mechred.F90:919-934, astar = 0.05), \[-\]_

$$
apartic = \mathrm{ridge_participation_exponential}\left(Gprev=gsum_{prev\,norm}, G=gsum_{norm}\right)
$$
_per-category participation function apartic(n) = \[exp(-Gsum(n-1)/astar) - exp(-Gsum(n)/astar)\]/(1 - exp(-1/astar)) (F90:919-934), \[-\]_

$$
hi_{rdg} = \mathrm{ifelse}\left(\mathrm{>}\left(aicen, 1 \times 10^{-11}\right), \mathrm{max}\left(\frac{vicen}{aicen}, \mathrm{const}\left(\right)\right), 0.0\right)
$$
_per-category thickness of the ridging ice hi = max(vicen/aicen, puny) for aicen \> puny else 0 (F90:1006-1007), \[m\]_

$$
hrmin = \mathrm{ifelse}\left(\mathrm{>}\left(aicen, 1 \times 10^{-11}\right), \mathrm{min}\left(2.0 \cdot hi_{rdg}, hi_{rdg} + \mathrm{const}\left(\right)\right), 0.0\right)
$$
_per-category minimum ridge thickness hrmin = min(2\*hi, hi + maxraft), maxraft = 1 m (krdg\_redist = 1, F90:1008), \[m\]_

$$
hrexp = \mathrm{ifelse}\left(\mathrm{>}\left(aicen, 1 \times 10^{-11}\right), \mathrm{const}\left(\right) \cdot \sqrt{hi_{rdg}}, 0.0\right)
$$
_per-category ridge e-folding thickness hrexp = mu\_rdg\*sqrt(hi), mu\_rdg = 4 m^(1/2) (D-class namelist; F90:1009), \[m\]_

$$
krdg = \mathrm{ifelse}\left(\mathrm{>}\left(aicen, 1 \times 10^{-11}\right), \frac{hrmin + hrexp}{hi_{rdg}}, 1.0\right)
$$
_mean ridge thickness over the thickness of the ridging ice krdg = (hrmin + hrexp)/hi, else the krdg = 1 default (F90:863, 1010), \[-\]_

$$
aksum = apartic0 + \mathrm{faq}\left(apartic, krdg\right)
$$
_net ice area removed over the total area participating aksum = apartic(0) + sum\_n apartic(n)\*(1 - 1/krdg(n)) (F90:1031-1036), \[-\]_

$$
strength = \frac{17.0 \cdot \frac{\mathrm{const}\left(\right)}{2.0} \cdot \left(\mathrm{const}\left(\right) - \mathrm{const}\left(\right)\right) \cdot \frac{\mathrm{const}\left(\right)}{\mathrm{const}\left(\right)} \cdot \mathrm{faq}\left(aicen, vicen, apartic, hrmin, hrexp, krdg\right)}{aksum}
$$
_ice strength P of the D-class kstrength = 1 Rothrock (1975) potential-energy formulation with the exponential participation and redistribution functions krdg\_partic = krdg\_redist = 1 (icepack\_ice\_strength, icepack\_mechred.F90:1660-1712): strength = Cf\*Cp\*sum\_n(apartic(n)\*dh2rdg(n))/aksum with dh2rdg = -hi^2 + (hrmin^2 + 2\*hrmin\*hrexp + 2\*hrexp^2)/krdg, Cf = 17 (icepack\_parameters.F90:261), Cp = (gravit/2)\*(rhow - rhoi)\*rhoi/rhow (F90:2814); the same law as the IceCap Rothrock probe of cice\_coupling.esm, here evaluated per T cell from the transported aicen/vicen, and pinned against cice\_ice\_strength.csv at all 15 traced cells. The Hibler (1979) kstrength = 0 form P = Pstar\*vice\*exp(-Cstar\*(1-aice)) stays available as the ice\_strength\_hibler template but is not the run's configuration, \[N/m\]_

$$
tmpcalc = \mathrm{viscosity_scale}\left(capping=capping, strength=strength, Delta=Delta, DminArea=DminTarea\right)
$$
_shared scale of the viscosities and replacement pressure at the four corners: capping\*strength/max(Delta, DminTarea) + (1-capping)\*strength/(Delta + DminTarea) (visc\_replpress, ice\_dyn\_shared.F90:2467-2468, applied per corner with the T-cell strength and DminTarea), \[kg/(m2 s)\]_

$$
zetax2 = \mathrm{bulk_viscosity}\left(Ktens=Ktens, tmpcalc=tmpcalc\right)
$$
_twice the bulk viscosity zetax2 = (1+Ktens)\*tmpcalc (visc\_replpress, F90:2469), \[kg/(m2 s)\]_

$$
etax2 = \mathrm{shear_viscosity}\left(epp2i=epp2i, zetax2=zetax2\right)
$$
_twice the shear viscosity etax2 = epp2i\*zetax2 (visc\_replpress, F90:2471), \[kg/(m2 s)\]_

$$
rep_{prs} = \mathrm{replacement_pressure}\left(Ktens=Ktens, tmpcalc=tmpcalc, Delta=Delta\right)
$$
_replacement pressure rep\_prs = (1-Ktens)\*tmpcalc\*Delta (visc\_replpress, F90:2470), \[N/m\]_

$$
stressp_{target} = zetax2 \cdot divu - rep_{prs}
$$
_plastic target of stressp, zetax2\*divu - rep\_prs (the arlx1i-weighted term of the classic-EVP update, stress, ice\_dyn\_evp.F90:1587), \[N/m\]_

$$
stressm_{target} = etax2 \cdot tension
$$
_plastic target of stressm, etax2\*tension (ice\_dyn\_evp.F90:1595), \[N/m\]_

$$
stress12_{target} = 0.5 \cdot etax2 \cdot shear
$$
_plastic target of stress12, 0.5\*etax2\*shear (the p5 factor of ice\_dyn\_evp.F90:1603), \[N/m\]_

$$
Td = 2.0 \cdot elasticDamp \cdot dt
$$
_classic-EVP stress relaxation time Td = 2\*elasticDamp\*dt (the continuous limit of the under-relaxed subcycle map: arlx1i = 1/(2\*elasticDamp\*ndte) per subcycle of length dt/ndte), \[s\]_

$$
aice = \mathrm{faq}\left(aicen\right)
$$
_total ice concentration aice = sum\_ncat aicen (the aice argument of icepack\_ice\_strength, ice\_dyn\_evp.F90:543), \[-\]_

$$
vice = \mathrm{faq}\left(vicen\right)
$$
_total ice volume per unit area vice = sum\_ncat vicen, \[m\]_

$$
vsno = \mathrm{faq}\left(vsnon\right)
$$
_total snow volume per unit area vsno = sum\_ncat vsnon, \[m\]_

$$
m = \mathrm{const}\left(\right) \cdot vice + \mathrm{const}\left(\right) \cdot vsno
$$
_ice mass per unit area Tmass = rhoi\*vice + rhos\*vsno (dyn\_prep1, ice\_dyn\_shared.F90:540), \[kg/m2\]_

$$
vrel = \mathrm{ocean_ice_stress_magnitude}\left(aiX=aiX, rhow=\mathrm{const}\left(\right), Cw=Cw, uocn=uocn, vocn=vocn, uvel=uvel, vvel=vvel\right)
$$
_relative ocean-ice current times the drag: vrel = aiX\*rhow\*Cw\*|u\_ocn - uvel| (stepu, ice\_dyn\_shared.F90:931-932; the aiX concentration of the cap's ocean-ice stress, a dump parameter), \[kg/(m2 s)\]_

$$
taux = vrel \cdot \left(\left(uocn - uvel\right) \cdot cosw - \left(vocn - vvel\right) \cdot sinw \cdot hemis\right)
$$
_x ocean-ice stress of the momentum balance, the full coupled form vrel\*((uocn-uvel)\*cosw - (vocn-vvel)\*sinw\*sign(1,fm)) (dyn\_finish, F90:1345-1348); stepu carries only the vrel\*waterx partial term (F90:933-934), pinned in the cap test cice\_coupling.esm, \[N/m2\]_

$$
tauy = vrel \cdot \left(\left(vocn - vvel\right) \cdot cosw + \left(uocn - uvel\right) \cdot sinw \cdot hemis\right)
$$
_y ocean-ice stress, vrel\*((vocn-vvel)\*cosw + (uocn-uvel)\*sinw\*sign(1,fm)) (dyn\_finish, F90:1347-1348), \[N/m2\]_

$$
Cb = \mathrm{seabed_stress_coefficient}\left(TbU=TbU, uvel=uvel, vvel=vvel, u0=u0\right)
$$
_linear seabed (basal) stress coefficient Cb = TbU/(|uvel| + u0) (stepu, ice\_dyn\_shared.F90:937), \[kg/(m2 s)\]_

$$
strtltx = -gravit \cdot m \cdot ss_{tltx}
$$
_stress due to the sea-surface slope, strtltx = -gravit\*m\*ss\_tltx under ssh\_stress = 'coupled' (dyn\_prep2, ice\_dyn\_shared.F90:826), \[N/m2\]_

$$
strtlty = -gravit \cdot m \cdot ss_{tlty}
$$
_stress due to the sea-surface slope, strtlty = -gravit\*m\*ss\_tlty (F90:827), \[N/m2\]_

$$
DminTarea = deltaminEVP \cdot dxT \cdot dyT
$$
_minimum strain-rate area product DminTarea = deltaminEVP\*dxT\*dyT (the DminArea of visc\_replpress, ice\_dyn\_shared.F90:2467; deltaminEVP = 1e-11 s^-1, ice\_init.F90:454), \[m2/s\]_

## Equations

$$
\mathrm{D}\left(stressp\right) = \frac{stressp_{target} - stressp}{Td}
$$

$$
\mathrm{D}\left(stressm\right) = \frac{stressm_{target} - stressm}{Td}
$$

$$
\mathrm{D}\left(stress12\right) = \frac{stress12_{target} - stress12}{Td}
$$

$$
\mathrm{D}\left(uvel\right) = \frac{strairx + strtltx + taux + strintx + -Cb \cdot uvel + fcor \cdot m \cdot vvel}{m}
$$

$$
\mathrm{D}\left(vvel\right) = \frac{strairy + strtlty + tauy + strinty + -Cb \cdot vvel + -fcor \cdot m \cdot uvel}{m}
$$

## Raw .esm

<details><summary>Raw .esm JSON (this component)</summary>

```json
{
  "expression_template_imports": [
    {
      "ref": "./cice_templates.esm"
    },
    {
      "ref": "${ESD_ROOT}/grids/cice_bgrid/rules/strain_rates_divu.esm"
    },
    {
      "ref": "${ESD_ROOT}/grids/cice_bgrid/rules/strain_rates_tension.esm"
    },
    {
      "ref": "${ESD_ROOT}/grids/cice_bgrid/rules/strain_rates_shear.esm"
    },
    {
      "ref": "${ESD_ROOT}/grids/cice_bgrid/rules/stress_divergence_strintx.esm"
    },
    {
      "ref": "${ESD_ROOT}/grids/cice_bgrid/rules/stress_divergence_strinty.esm"
    }
  ],
  "variables": {
    "uvel": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "m/s",
      "default": 0.0,
      "description": "x-component of the ice velocity at the U points (the NE corners of the T cells; the momentum state of stepu, ice_dyn_evp.F90), [m/s]"
    },
    "vvel": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "m/s",
      "default": 0.0,
      "description": "y-component of the ice velocity at the U points, the momentum state, [m/s]"
    },
    "stressp": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "N/m",
      "default": 0.0,
      "description": "EVP stress sum stressp = sigma11 + sigma22 at the four cell corners (the Fortran's stressp_1..4 of the stress dump, newp ksub1), the classic-EVP relaxation state, [N/m]"
    },
    "stressm": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "N/m",
      "default": 0.0,
      "description": "EVP stress difference stressm = sigma11 - sigma22 at the four corners (newm ksub1), the classic-EVP relaxation state, [N/m]"
    },
    "stress12": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "N/m",
      "default": 0.0,
      "description": "EVP shear stress stress12 = sigma12 at the four corners (new12 ksub1), the classic-EVP relaxation state, [N/m]"
    },
    "sigma11": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "N/m",
      "default": 0.0,
      "description": "normal stress component sigma11 = (stressp + stressm)/2 at the four corners, [N/m]"
    },
    "sigma22": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "N/m",
      "default": 0.0,
      "description": "normal stress component sigma22 = (stressp - stressm)/2, [N/m]"
    },
    "sigma12": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "N/m",
      "default": 0.0,
      "description": "shear stress component sigma12 = stress12, [N/m]"
    },
    "strintx": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "N/m^2",
      "default": 0.0,
      "description": "x divergence of the internal stress tensor at the U points, the rewrite target strintx = D(sigma11,x) + D(sigma12,y) lowered by the stress_divergence_strintx rule to strintx = uarear*(str1 - str2 + str3 - str4) of stepu (ice_dyn_evp.F90:1698-1765, 958-961), [N/m2]"
    },
    "strinty": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "N/m^2",
      "default": 0.0,
      "description": "y divergence of the internal stress tensor, the rewrite target strinty = D(sigma12,x) + D(sigma22,y) (strinty = uarear*(str5 - str6 + str7 - str8), F90:959-961), [N/m2]"
    },
    "divu": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "m^2/s",
      "default": 0.0,
      "description": "strain-rate divergence divu = D(u,x) + D(v,y) at the four corners, the rewrite target of the strain_rates_divu rule (strain_rates, ice_dyn_shared.F90:2094-2105; the Fortran corner values are area-weighted: 'NOTE these are actually strain rates * area (m^2/s)', F90:2119-2120), [m2/s]"
    },
    "tension": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "m^2/s",
      "default": 0.0,
      "description": "tension strain rate tension = D(u,x) - D(v,y) at the four corners (strain_rates, F90:2108-2119), area-weighted, [m2/s]"
    },
    "shear": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "m^2/s",
      "default": 0.0,
      "description": "shearing strain rate shear = D(u,y) + D(v,x) = 2*e12 at the four corners (strain_rates, F90:2122-2133), area-weighted, [m2/s]"
    },
    "Delta": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "m^2/s",
      "default": 0.0,
      "description": "strain-rate invariant of the elliptical yield curve, Delta = sqrt(divu^2 + e_factor*(tension^2 + shear^2)) (strain_rates, F90:2156-2159), area-weighted, [m2/s]"
    },
    "aice0": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "1",
      "default": 0.0,
      "description": "open-water area fraction aice0 = 1 - aice (aggregate_area / icepack_aggregate, the aice0 argument of icepack_ice_strength and ridge_itd, icepack_mechred.F90:1660-1690; the stage-1 cice_ice_strength.csv aice0 column equals 1 - aice to 1e-17 at every traced cell), [-]"
    },
    "gsum0": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "1",
      "default": 0.0,
      "description": "open-water term of the ridge cumulative distribution Gsum(0) = aice0 for aice0 > puny else 0 (ridge_itd, icepack_mechred.F90:851-855), [-]"
    },
    "gsum": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "ncat"
      ],
      "units": "1",
      "default": 0.0,
      "description": "cumulative ice-area part of the ridge distribution sum_{m<=n} aicen(m) for aicen(m) > puny (ridge_itd, icepack_mechred.F90:858-880; Gsum(n) = gsum0 + gsum(n)), [-]"
    },
    "gsum_total": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "1",
      "default": 0.0,
      "description": "total participating area Gsum(ncat) = gsum0 + sum_n aicen(n) (F90:884), [-]"
    },
    "work": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "1",
      "default": 0.0,
      "description": "normalization work = 1/Gsum(ncat) for Gsum(ncat) > 0, else 0 (F90:884-885), [-]"
    },
    "gsum_norm": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "ncat"
      ],
      "units": "1",
      "default": 0.0,
      "description": "normalized cumulative distribution Gsum(n)*work (F90:886-888), [-]"
    },
    "gsum_prev_norm": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "ncat"
      ],
      "units": "1",
      "default": 0.0,
      "description": "normalized cumulative distribution of the previous category Gsum(n-1)*work = (Gsum(n) - aicen(n))*work (F90:886-888, 929-933; Gsum(0) = gsum0), [-]"
    },
    "apartic0": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "1",
      "default": 0.0,
      "description": "open-water participation function apartic(0) = (1 - exp(-Gsum(0)/astar))/(1 - exp(-1/astar)) (ridge_itd krdg_partic = 1, icepack_mechred.F90:919-934, astar = 0.05), [-]"
    },
    "apartic": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "ncat"
      ],
      "units": "1",
      "default": 0.0,
      "description": "per-category participation function apartic(n) = [exp(-Gsum(n-1)/astar) - exp(-Gsum(n)/astar)]/(1 - exp(-1/astar)) (F90:919-934), [-]"
    },
    "hi_rdg": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "ncat"
      ],
      "units": "m",
      "default": 0.0,
      "description": "per-category thickness of the ridging ice hi = max(vicen/aicen, puny) for aicen > puny else 0 (F90:1006-1007), [m]"
    },
    "hrmin": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "ncat"
      ],
      "units": "m",
      "default": 0.0,
      "description": "per-category minimum ridge thickness hrmin = min(2*hi, hi + maxraft), maxraft = 1 m (krdg_redist = 1, F90:1008), [m]"
    },
    "hrexp": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "ncat"
      ],
      "units": "m",
      "default": 0.0,
      "description": "per-category ridge e-folding thickness hrexp = mu_rdg*sqrt(hi), mu_rdg = 4 m^(1/2) (D-class namelist; F90:1009), [m]"
    },
    "krdg": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "ncat"
      ],
      "units": "1",
      "default": 0.0,
      "description": "mean ridge thickness over the thickness of the ridging ice krdg = (hrmin + hrexp)/hi, else the krdg = 1 default (F90:863, 1010), [-]"
    },
    "aksum": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "1",
      "default": 0.0,
      "description": "net ice area removed over the total area participating aksum = apartic(0) + sum_n apartic(n)*(1 - 1/krdg(n)) (F90:1031-1036), [-]"
    },
    "strength": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "N/m",
      "default": 0.0,
      "description": "ice strength P of the D-class kstrength = 1 Rothrock (1975) potential-energy formulation with the exponential participation and redistribution functions krdg_partic = krdg_redist = 1 (icepack_ice_strength, icepack_mechred.F90:1660-1712): strength = Cf*Cp*sum_n(apartic(n)*dh2rdg(n))/aksum with dh2rdg = -hi^2 + (hrmin^2 + 2*hrmin*hrexp + 2*hrexp^2)/krdg, Cf = 17 (icepack_parameters.F90:261), Cp = (gravit/2)*(rhow - rhoi)*rhoi/rhow (F90:2814); the same law as the IceCap Rothrock probe of cice_coupling.esm, here evaluated per T cell from the transported aicen/vicen, and pinned against cice_ice_strength.csv at all 15 traced cells. The Hibler (1979) kstrength = 0 form P = Pstar*vice*exp(-Cstar*(1-aice)) stays available as the ice_strength_hibler template but is not the run's configuration, [N/m]"
    },
    "tmpcalc": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "kg/(m^2 s)",
      "default": 0.0,
      "description": "shared scale of the viscosities and replacement pressure at the four corners: capping*strength/max(Delta, DminTarea) + (1-capping)*strength/(Delta + DminTarea) (visc_replpress, ice_dyn_shared.F90:2467-2468, applied per corner with the T-cell strength and DminTarea), [kg/(m2 s)]"
    },
    "zetax2": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "kg/(m^2 s)",
      "default": 0.0,
      "description": "twice the bulk viscosity zetax2 = (1+Ktens)*tmpcalc (visc_replpress, F90:2469), [kg/(m2 s)]"
    },
    "etax2": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "kg/(m^2 s)",
      "default": 0.0,
      "description": "twice the shear viscosity etax2 = epp2i*zetax2 (visc_replpress, F90:2471), [kg/(m2 s)]"
    },
    "rep_prs": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "N/m",
      "default": 0.0,
      "description": "replacement pressure rep_prs = (1-Ktens)*tmpcalc*Delta (visc_replpress, F90:2470), [N/m]"
    },
    "stressp_target": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "N/m",
      "default": 0.0,
      "description": "plastic target of stressp, zetax2*divu - rep_prs (the arlx1i-weighted term of the classic-EVP update, stress, ice_dyn_evp.F90:1587), [N/m]"
    },
    "stressm_target": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "N/m",
      "default": 0.0,
      "description": "plastic target of stressm, etax2*tension (ice_dyn_evp.F90:1595), [N/m]"
    },
    "stress12_target": {
      "type": "unknown",
      "shape": [
        "i",
        "j",
        "corner"
      ],
      "units": "N/m",
      "default": 0.0,
      "description": "plastic target of stress12, 0.5*etax2*shear (the p5 factor of ice_dyn_evp.F90:1603), [N/m]"
    },
    "Td": {
      "type": "unknown",
      "units": "s",
      "default": 0.0,
      "description": "classic-EVP stress relaxation time Td = 2*elasticDamp*dt (the continuous limit of the under-relaxed subcycle map: arlx1i = 1/(2*elasticDamp*ndte) per subcycle of length dt/ndte), [s]"
    },
    "aice": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "1",
      "default": 0.0,
      "description": "total ice concentration aice = sum_ncat aicen (the aice argument of icepack_ice_strength, ice_dyn_evp.F90:543), [-]"
    },
    "vice": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "m",
      "default": 0.0,
      "description": "total ice volume per unit area vice = sum_ncat vicen, [m]"
    },
    "vsno": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "m",
      "default": 0.0,
      "description": "total snow volume per unit area vsno = sum_ncat vsnon, [m]"
    },
    "m": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "kg/m^2",
      "default": 0.0,
      "description": "ice mass per unit area Tmass = rhoi*vice + rhos*vsno (dyn_prep1, ice_dyn_shared.F90:540), [kg/m2]"
    },
    "vrel": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "kg/(m^2 s)",
      "default": 0.0,
      "description": "relative ocean-ice current times the drag: vrel = aiX*rhow*Cw*|u_ocn - uvel| (stepu, ice_dyn_shared.F90:931-932; the aiX concentration of the cap's ocean-ice stress, a dump parameter), [kg/(m2 s)]"
    },
    "taux": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "N/m^2",
      "default": 0.0,
      "description": "x ocean-ice stress of the momentum balance, the full coupled form vrel*((uocn-uvel)*cosw - (vocn-vvel)*sinw*sign(1,fm)) (dyn_finish, F90:1345-1348); stepu carries only the vrel*waterx partial term (F90:933-934), pinned in the cap test cice_coupling.esm, [N/m2]"
    },
    "tauy": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "N/m^2",
      "default": 0.0,
      "description": "y ocean-ice stress, vrel*((vocn-vvel)*cosw + (uocn-uvel)*sinw*sign(1,fm)) (dyn_finish, F90:1347-1348), [N/m2]"
    },
    "Cb": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "kg/(m^2 s)",
      "default": 0.0,
      "description": "linear seabed (basal) stress coefficient Cb = TbU/(|uvel| + u0) (stepu, ice_dyn_shared.F90:937), [kg/(m2 s)]"
    },
    "strtltx": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "N/m^2",
      "default": 0.0,
      "description": "stress due to the sea-surface slope, strtltx = -gravit*m*ss_tltx under ssh_stress = 'coupled' (dyn_prep2, ice_dyn_shared.F90:826), [N/m2]"
    },
    "strtlty": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "N/m^2",
      "default": 0.0,
      "description": "stress due to the sea-surface slope, strtlty = -gravit*m*ss_tlty (F90:827), [N/m2]"
    },
    "DminTarea": {
      "type": "unknown",
      "shape": [
        "i",
        "j"
      ],
      "units": "m^2/s",
      "default": 0.0,
      "description": "minimum strain-rate area product DminTarea = deltaminEVP*dxT*dyT (the DminArea of visc_replpress, ice_dyn_shared.F90:2467; deltaminEVP = 1e-11 s^-1, ice_init.F90:454), [m2/s]"
    },
    "aicen": {
      "type": "parameter",
      "shape": [
        "i",
        "j",
        "ncat"
      ],
      "units": "1",
      "default": 0.0,
      "description": "ice area fraction per category (the coupled ice state, wired from the transport model in the assembly), [-]"
    },
    "vicen": {
      "type": "parameter",
      "shape": [
        "i",
        "j",
        "ncat"
      ],
      "units": "m",
      "default": 0.0,
      "description": "ice volume per unit grid-cell area per category (wired from the transport model), [m]"
    },
    "vsnon": {
      "type": "parameter",
      "shape": [
        "i",
        "j",
        "ncat"
      ],
      "units": "m",
      "default": 0.0,
      "description": "snow volume per unit grid-cell area per category (wired from the transport model), [m]"
    },
    "strairx": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "N/m^2",
      "default": 0.0,
      "description": "x wind stress on ice (strairx, computed by the assembly's atmo scheme and mapped T->U), [N/m2]"
    },
    "strairy": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "N/m^2",
      "default": 0.0,
      "description": "y wind stress on ice, [N/m2]"
    },
    "uocn": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "m/s",
      "default": 0.0,
      "description": "ocean surface current, x direction at the U points (cap So_u), [m/s]"
    },
    "vocn": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "m/s",
      "default": 0.0,
      "description": "ocean surface current, y direction at the U points (cap So_v), [m/s]"
    },
    "ss_tltx": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "1",
      "default": 0.0,
      "description": "x sea-surface slope for the coupled tilt stress (cap So_dhdx), [-]"
    },
    "ss_tlty": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "1",
      "default": 0.0,
      "description": "y sea-surface slope for the coupled tilt stress (cap So_dhdy), [-]"
    },
    "fcor": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "1/s",
      "default": 0.0001,
      "description": "Coriolis parameter 2*Omega*sin(latitude) at the U points (fcor, ice_dyn_shared.F90:814), [1/s]"
    },
    "hemis": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "1",
      "default": 1.0,
      "description": "hemisphere factor sign(1,fm) of the ocean-stress rotation: +1 where the Coriolis parameter fm is positive, -1 where negative (stepu, ice_dyn_shared.F90:944), [-]"
    },
    "TbU": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "N/m^2",
      "default": 0.0,
      "description": "seabed stress factor (nonzero only over landfast-ice grounding zones; seabed_stress_factor_LKD/prob, ice_dyn_shared.F90:1384-1681), [N/m2]"
    },
    "aiX": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "1",
      "default": 0.0,
      "description": "the concentration factor of the ocean-ice stress, aiX = 1 - exp(-Cb_ocn*(1-aice_init)) evaluated by the cap with the ENTRY aice (the dump's aiX column; NOT derived from the model's aicen -- the 4-cell U-point average misses up to 2.6e-3 of the cap value, see README.md), [-]"
    },
    "dxT": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "m",
      "default": 0.0,
      "description": "width of the T cell through the middle (the free-name metric of the cice_bgrid rules; the pin test overrides it from the stress-dump corner-1 columns), [m]"
    },
    "dyT": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "m",
      "default": 0.0,
      "description": "height of the T cell through the middle, [m]"
    },
    "cxp": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "m",
      "default": 0.0,
      "description": "strain-rate metric coefficient cxp = 1.5*HTN(i,j) - 0.5*HTN(i,j-1) (ice_dyn_shared.F90:435), [m]"
    },
    "cyp": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "m",
      "default": 0.0,
      "description": "strain-rate metric coefficient cyp = 1.5*HTE(i,j) - 0.5*HTE(i-1,j) (F90:434), [m]"
    },
    "cxm": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "m",
      "default": 0.0,
      "description": "strain-rate metric coefficient cxm = -(1.5*HTN(i,j-1) - 0.5*HTN(i,j)) (F90:437), [m]"
    },
    "cym": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "m",
      "default": 0.0,
      "description": "strain-rate metric coefficient cym = -(1.5*HTE(i-1,j) - 0.5*HTE(i,j)) (F90:436), [m]"
    },
    "dxhy": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "m",
      "default": 0.0,
      "description": "half the east-edge-length difference dxhy = 0.5*(HTE(i,j) - HTE(i-1,j)) (F90:413-414), [m]"
    },
    "dyhx": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "m",
      "default": 0.0,
      "description": "half the north-edge-length difference dyhx = 0.5*(HTN(i,j) - HTN(i,j-1)) (F90:415-416), [m]"
    },
    "HTE": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "m",
      "default": 0.0,
      "description": "east edge length of the T cell (the free-name metric of the stress-divergence rules; the pin test overrides the derived values HTE = (3*cyp - cym)/4 from the dump metrics), [m]"
    },
    "HTN": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "m",
      "default": 0.0,
      "description": "north edge length of the T cell (HTN = (3*cxp - cxm)/4), [m]"
    },
    "uarear": {
      "type": "parameter",
      "shape": [
        "i",
        "j"
      ],
      "units": "1/m^2",
      "default": 0.0,
      "description": "inverse U-cell area (the 1/uarea of the momentum dump; uarea = 0.25*sum of the four surrounding tarea, ice_grid.F90:703), [1/m2]"
    },
    "Cw": {
      "type": "parameter",
      "units": "1",
      "default": 0.00536,
      "description": "ocean-ice neutral drag coefficient Cdn_ocn (namelist dragio = 0.00536 default, icepack_parameters.F90:266), [-]"
    },
    "gravit": {
      "type": "parameter",
      "units": "m/s^2",
      "default": 9.80616,
      "description": "gravitational acceleration (gravit, icepack_parameters.F90:56), [m/s2]"
    },
    "dt": {
      "type": "parameter",
      "units": "s",
      "default": 3600.0,
      "description": "dynamics timestep (namelist dt; the EVP subcycles ndte = 120 times per step), [s]"
    },
    "elasticDamp": {
      "type": "parameter",
      "units": "1",
      "default": 0.36,
      "description": "elastic damping parameter of the EVP scheme (namelist elasticDamp = 0.36), [-]"
    },
    "ndte": {
      "type": "parameter",
      "units": "1",
      "default": 120.0,
      "description": "number of EVP subcycles per dynamics step (namelist ndte = 120), [-]"
    },
    "e_plasticpot": {
      "type": "parameter",
      "units": "1",
      "default": 2.0,
      "description": "ratio of the major to minor axes of the elliptical plastic potential (namelist e_plasticpot = 2; the folded constants epp2i = 1/e_plasticpot^2 and e_factor are carried separately), [-]"
    },
    "e_yieldcurve": {
      "type": "parameter",
      "units": "1",
      "default": 2.0,
      "description": "ratio of the major to minor axes of the elliptical yield curve (namelist e_yieldcurve = 2), [-]"
    },
    "capping": {
      "type": "parameter",
      "units": "1",
      "default": 1.0,
      "description": "1 for the capped viscosity form strength/max(Delta, DminArea), 0 for strength/(Delta + DminArea) (namelist capping = 1), [-]"
    },
    "Ktens": {
      "type": "parameter",
      "units": "1",
      "default": 0.0,
      "description": "tensile strength coefficient (namelist Ktens = 0, the Lemieux et al. 2016 tensile strength is off), [-]"
    },
    "cosw": {
      "type": "parameter",
      "units": "1",
      "default": 1.0,
      "description": "cosine of the ocean-current rotation angle (namelist cosw = 1, no rotation), [-]"
    },
    "sinw": {
      "type": "parameter",
      "units": "1",
      "default": 0.0,
      "description": "sine of the ocean-current rotation angle (namelist sinw = 0), [-]"
    },
    "u0": {
      "type": "parameter",
      "units": "m/s",
      "default": 5e-05,
      "description": "velocity floor in the seabed stress denominator (namelist u0 = 5e-5 m/s), [m/s]"
    },
    "deltaminEVP": {
      "type": "parameter",
      "units": "1/s",
      "default": 1e-11,
      "description": "minimum strain rate for the EVP viscosities (deltaminEVP = 1e-11 s^-1, ice_init.F90:454; DminTarea = deltaminEVP*tarea), [1/s]"
    },
    "arlx": {
      "type": "parameter",
      "units": "1",
      "default": 86.4,
      "description": "classic-EVP elastic parameter arlx = 2*elasticDamp*ndte = 86.4 (set_evp_parameters, ice_dyn_shared.F90:474-475), [-]"
    },
    "arlx1i": {
      "type": "parameter",
      "units": "1",
      "default": 0.011574074074074073,
      "description": "inverse elastic parameter arlx1i = 1/arlx = 1/86.4 (set_evp_parameters, F90:476), [-]"
    },
    "brlx": {
      "type": "parameter",
      "units": "1",
      "default": 120.0,
      "description": "classic-EVP parameter brlx = ndte = 120 (set_evp_parameters, F90:477), [-]"
    },
    "denom1": {
      "type": "parameter",
      "units": "1",
      "default": 0.988558352402746,
      "description": "classic-EVP denominator denom1 = 1/(1+arlx1i) = 86.4/87.4 (set_evp_parameters, F90:478), [-]"
    },
    "epp2i": {
      "type": "parameter",
      "units": "1",
      "default": 0.25,
      "description": "inverse plastic-potential eccentricity squared epp2i = 1/e_plasticpot^2 = 0.25 (set_evp_parameters, F90:464), [-]"
    },
    "e_factor": {
      "type": "parameter",
      "units": "1",
      "default": 0.25,
      "description": "yield-curve factor of the Delta invariant e_factor = e_yieldcurve^2/e_plasticpot^4 = 0.25 (set_evp_parameters, F90:465), [-]"
    }
  },
  "equations": [
    {
      "lhs": "aice",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "i",
          "j"
        ],
        "reduce": "+",
        "ranges": {
          "i": {
            "from": "i"
          },
          "j": {
            "from": "j"
          },
          "ncat": {
            "from": "ncat"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aicen",
            "i",
            "j",
            "ncat"
          ]
        },
        "args": [
          "aicen"
        ]
      }
    },
    {
      "lhs": "vice",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "i",
          "j"
        ],
        "reduce": "+",
        "ranges": {
          "i": {
            "from": "i"
          },
          "j": {
            "from": "j"
          },
          "ncat": {
            "from": "ncat"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "vicen",
            "i",
            "j",
            "ncat"
          ]
        },
        "args": [
          "vicen"
        ]
      }
    },
    {
      "lhs": "vsno",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "i",
          "j"
        ],
        "reduce": "+",
        "ranges": {
          "i": {
            "from": "i"
          },
          "j": {
            "from": "j"
          },
          "ncat": {
            "from": "ncat"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "vsnon",
            "i",
            "j",
            "ncat"
          ]
        },
        "args": [
          "vsnon"
        ]
      }
    },
    {
      "lhs": "m",
      "rhs": {
        "op": "+",
        "args": [
          {
            "op": "*",
            "args": [
              {
                "op": "const",
                "args": [],
                "value": 917.0,
                "units": "kg/m^3"
              },
              "vice"
            ]
          },
          {
            "op": "*",
            "args": [
              {
                "op": "const",
                "args": [],
                "value": 330.0,
                "units": "kg/m^3"
              },
              "vsno"
            ]
          }
        ]
      }
    },
    {
      "lhs": "aice0",
      "rhs": {
        "op": "-",
        "args": [
          1.0,
          "aice"
        ]
      }
    },
    {
      "lhs": "gsum0",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">",
            "args": [
              "aice0",
              1e-11
            ]
          },
          "aice0",
          0.0
        ]
      }
    },
    {
      "lhs": "gsum",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "i",
          "j",
          "n"
        ],
        "reduce": "+",
        "ranges": {
          "i": {
            "from": "i"
          },
          "j": {
            "from": "j"
          },
          "n": {
            "from": "ncat"
          },
          "m": {
            "from": "ncat"
          }
        },
        "expr": {
          "op": "ifelse",
          "args": [
            {
              "op": "<=",
              "args": [
                "m",
                "n"
              ]
            },
            {
              "op": "ifelse",
              "args": [
                {
                  "op": ">",
                  "args": [
                    {
                      "op": "index",
                      "args": [
                        "aicen",
                        "i",
                        "j",
                        "m"
                      ]
                    },
                    1e-11
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "i",
                    "j",
                    "m"
                  ]
                },
                0.0
              ]
            },
            0.0
          ]
        },
        "args": [
          "aicen"
        ]
      }
    },
    {
      "lhs": "gsum_total",
      "rhs": {
        "op": "+",
        "args": [
          "gsum0",
          {
            "op": "faq",
            "output_idx": [
              "i",
              "j"
            ],
            "reduce": "+",
            "ranges": {
              "i": {
                "from": "i"
              },
              "j": {
                "from": "j"
              },
              "ncat": {
                "from": "ncat"
              }
            },
            "expr": {
              "op": "ifelse",
              "args": [
                {
                  "op": ">",
                  "args": [
                    {
                      "op": "index",
                      "args": [
                        "aicen",
                        "i",
                        "j",
                        "ncat"
                      ]
                    },
                    1e-11
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "i",
                    "j",
                    "ncat"
                  ]
                },
                0.0
              ]
            },
            "args": [
              "aicen"
            ]
          }
        ]
      }
    },
    {
      "lhs": "work",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">",
            "args": [
              "gsum_total",
              0.0
            ]
          },
          {
            "op": "/",
            "args": [
              1.0,
              "gsum_total"
            ]
          },
          0.0
        ]
      }
    },
    {
      "lhs": "gsum_norm",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "i",
          "j",
          "ncat"
        ],
        "ranges": {
          "i": {
            "from": "i"
          },
          "j": {
            "from": "j"
          },
          "ncat": {
            "from": "ncat"
          }
        },
        "expr": {
          "op": "*",
          "args": [
            {
              "op": "+",
              "args": [
                {
                  "op": "index",
                  "args": [
                    "gsum0",
                    "i",
                    "j"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "gsum",
                    "i",
                    "j",
                    "ncat"
                  ]
                }
              ]
            },
            {
              "op": "index",
              "args": [
                "work",
                "i",
                "j"
              ]
            }
          ]
        },
        "args": [
          "gsum0",
          "gsum",
          "work"
        ]
      }
    },
    {
      "lhs": "gsum_prev_norm",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "i",
          "j",
          "ncat"
        ],
        "ranges": {
          "i": {
            "from": "i"
          },
          "j": {
            "from": "j"
          },
          "ncat": {
            "from": "ncat"
          }
        },
        "expr": {
          "op": "*",
          "args": [
            {
              "op": "+",
              "args": [
                {
                  "op": "index",
                  "args": [
                    "gsum0",
                    "i",
                    "j"
                  ]
                },
                {
                  "op": "-",
                  "args": [
                    {
                      "op": "index",
                      "args": [
                        "gsum",
                        "i",
                        "j",
                        "ncat"
                      ]
                    },
                    {
                      "op": "ifelse",
                      "args": [
                        {
                          "op": ">",
                          "args": [
                            {
                              "op": "index",
                              "args": [
                                "aicen",
                                "i",
                                "j",
                                "ncat"
                              ]
                            },
                            1e-11
                          ]
                        },
                        {
                          "op": "index",
                          "args": [
                            "aicen",
                            "i",
                            "j",
                            "ncat"
                          ]
                        },
                        0.0
                      ]
                    }
                  ]
                }
              ]
            },
            {
              "op": "index",
              "args": [
                "work",
                "i",
                "j"
              ]
            }
          ]
        },
        "args": [
          "gsum0",
          "gsum",
          "work",
          "aicen"
        ]
      }
    },
    {
      "lhs": "apartic0",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "ridge_participation_exponential",
        "bindings": {
          "Gprev": 0.0,
          "G": {
            "op": "*",
            "args": [
              "gsum0",
              "work"
            ]
          }
        }
      }
    },
    {
      "lhs": "apartic",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "ridge_participation_exponential",
        "bindings": {
          "Gprev": "gsum_prev_norm",
          "G": "gsum_norm"
        }
      }
    },
    {
      "lhs": "hi_rdg",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">",
            "args": [
              "aicen",
              1e-11
            ]
          },
          {
            "op": "max",
            "args": [
              {
                "op": "/",
                "args": [
                  "vicen",
                  "aicen"
                ]
              },
              {
                "op": "const",
                "args": [],
                "value": 1e-11,
                "units": "m"
              }
            ]
          },
          0.0
        ]
      }
    },
    {
      "lhs": "hrmin",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">",
            "args": [
              "aicen",
              1e-11
            ]
          },
          {
            "op": "min",
            "args": [
              {
                "op": "*",
                "args": [
                  2.0,
                  "hi_rdg"
                ]
              },
              {
                "op": "+",
                "args": [
                  "hi_rdg",
                  {
                    "op": "const",
                    "args": [],
                    "value": 1.0,
                    "units": "m"
                  }
                ]
              }
            ]
          },
          0.0
        ]
      }
    },
    {
      "lhs": "hrexp",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">",
            "args": [
              "aicen",
              1e-11
            ]
          },
          {
            "op": "*",
            "args": [
              {
                "op": "const",
                "args": [],
                "value": 4.0,
                "units": "m^(1/2)"
              },
              {
                "op": "sqrt",
                "args": [
                  "hi_rdg"
                ]
              }
            ]
          },
          0.0
        ]
      }
    },
    {
      "lhs": "krdg",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">",
            "args": [
              "aicen",
              1e-11
            ]
          },
          {
            "op": "/",
            "args": [
              {
                "op": "+",
                "args": [
                  "hrmin",
                  "hrexp"
                ]
              },
              "hi_rdg"
            ]
          },
          1.0
        ]
      }
    },
    {
      "lhs": "aksum",
      "rhs": {
        "op": "+",
        "args": [
          "apartic0",
          {
            "op": "faq",
            "output_idx": [
              "i",
              "j"
            ],
            "reduce": "+",
            "ranges": {
              "i": {
                "from": "i"
              },
              "j": {
                "from": "j"
              },
              "ncat": {
                "from": "ncat"
              }
            },
            "expr": {
              "op": "*",
              "args": [
                {
                  "op": "index",
                  "args": [
                    "apartic",
                    "i",
                    "j",
                    "ncat"
                  ]
                },
                {
                  "op": "-",
                  "args": [
                    1.0,
                    {
                      "op": "/",
                      "args": [
                        1.0,
                        {
                          "op": "index",
                          "args": [
                            "krdg",
                            "i",
                            "j",
                            "ncat"
                          ]
                        }
                      ]
                    }
                  ]
                }
              ]
            },
            "args": [
              "apartic",
              "krdg"
            ]
          }
        ]
      }
    },
    {
      "lhs": "strength",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "*",
            "args": [
              17.0,
              {
                "op": "*",
                "args": [
                  {
                    "op": "/",
                    "args": [
                      {
                        "op": "const",
                        "args": [],
                        "value": 9.80616,
                        "units": "m/s^2"
                      },
                      2.0
                    ]
                  },
                  {
                    "op": "-",
                    "args": [
                      {
                        "op": "const",
                        "args": [],
                        "value": 1026.0,
                        "units": "kg/m^3"
                      },
                      {
                        "op": "const",
                        "args": [],
                        "value": 917.0,
                        "units": "kg/m^3"
                      }
                    ]
                  },
                  {
                    "op": "/",
                    "args": [
                      {
                        "op": "const",
                        "args": [],
                        "value": 917.0,
                        "units": "kg/m^3"
                      },
                      {
                        "op": "const",
                        "args": [],
                        "value": 1026.0,
                        "units": "kg/m^3"
                      }
                    ]
                  }
                ]
              },
              {
                "op": "faq",
                "output_idx": [
                  "i",
                  "j"
                ],
                "reduce": "+",
                "ranges": {
                  "i": {
                    "from": "i"
                  },
                  "j": {
                    "from": "j"
                  },
                  "ncat": {
                    "from": "ncat"
                  }
                },
                "expr": {
                  "op": "apply_expression_template",
                  "args": [],
                  "name": "ridge_strength_term",
                  "bindings": {
                    "aicen": {
                      "op": "index",
                      "args": [
                        "aicen",
                        "i",
                        "j",
                        "ncat"
                      ]
                    },
                    "vicen": {
                      "op": "index",
                      "args": [
                        "vicen",
                        "i",
                        "j",
                        "ncat"
                      ]
                    },
                    "apartic": {
                      "op": "index",
                      "args": [
                        "apartic",
                        "i",
                        "j",
                        "ncat"
                      ]
                    },
                    "hrmin": {
                      "op": "index",
                      "args": [
                        "hrmin",
                        "i",
                        "j",
                        "ncat"
                      ]
                    },
                    "hrexp": {
                      "op": "index",
                      "args": [
                        "hrexp",
                        "i",
                        "j",
                        "ncat"
                      ]
                    },
                    "krdg": {
                      "op": "index",
                      "args": [
                        "krdg",
                        "i",
                        "j",
                        "ncat"
                      ]
                    }
                  }
                },
                "args": [
                  "aicen",
                  "vicen",
                  "apartic",
                  "hrmin",
                  "hrexp",
                  "krdg"
                ]
              }
            ]
          },
          "aksum"
        ]
      }
    },
    {
      "lhs": "divu",
      "rhs": {
        "op": "+",
        "args": [
          {
            "op": "D",
            "args": [
              "uvel"
            ],
            "wrt": "x"
          },
          {
            "op": "D",
            "args": [
              "vvel"
            ],
            "wrt": "y"
          }
        ]
      }
    },
    {
      "lhs": "tension",
      "rhs": {
        "op": "-",
        "args": [
          {
            "op": "D",
            "args": [
              "uvel"
            ],
            "wrt": "x"
          },
          {
            "op": "D",
            "args": [
              "vvel"
            ],
            "wrt": "y"
          }
        ]
      }
    },
    {
      "lhs": "shear",
      "rhs": {
        "op": "+",
        "args": [
          {
            "op": "D",
            "args": [
              "uvel"
            ],
            "wrt": "y"
          },
          {
            "op": "D",
            "args": [
              "vvel"
            ],
            "wrt": "x"
          }
        ]
      }
    },
    {
      "lhs": "Delta",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "strain_invariant_delta",
        "bindings": {
          "divu": "divu",
          "tension": "tension",
          "shear": "shear",
          "e_factor": "e_factor"
        }
      }
    },
    {
      "lhs": "DminTarea",
      "rhs": {
        "op": "*",
        "args": [
          "deltaminEVP",
          {
            "op": "*",
            "args": [
              "dxT",
              "dyT"
            ]
          }
        ]
      }
    },
    {
      "lhs": "tmpcalc",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "viscosity_scale",
        "bindings": {
          "capping": "capping",
          "strength": "strength",
          "Delta": "Delta",
          "DminArea": "DminTarea"
        }
      }
    },
    {
      "lhs": "zetax2",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "bulk_viscosity",
        "bindings": {
          "Ktens": "Ktens",
          "tmpcalc": "tmpcalc"
        }
      }
    },
    {
      "lhs": "etax2",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "shear_viscosity",
        "bindings": {
          "epp2i": "epp2i",
          "zetax2": "zetax2"
        }
      }
    },
    {
      "lhs": "rep_prs",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "replacement_pressure",
        "bindings": {
          "Ktens": "Ktens",
          "tmpcalc": "tmpcalc",
          "Delta": "Delta"
        }
      }
    },
    {
      "lhs": "stressp_target",
      "rhs": {
        "op": "-",
        "args": [
          {
            "op": "*",
            "args": [
              "zetax2",
              "divu"
            ]
          },
          "rep_prs"
        ]
      }
    },
    {
      "lhs": "stressm_target",
      "rhs": {
        "op": "*",
        "args": [
          "etax2",
          "tension"
        ]
      }
    },
    {
      "lhs": "stress12_target",
      "rhs": {
        "op": "*",
        "args": [
          0.5,
          "etax2",
          "shear"
        ]
      }
    },
    {
      "lhs": "Td",
      "rhs": {
        "op": "*",
        "args": [
          2.0,
          "elasticDamp",
          "dt"
        ]
      }
    },
    {
      "lhs": {
        "op": "D",
        "args": [
          "stressp"
        ],
        "wrt": "t"
      },
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "-",
            "args": [
              "stressp_target",
              "stressp"
            ]
          },
          "Td"
        ]
      }
    },
    {
      "lhs": {
        "op": "D",
        "args": [
          "stressm"
        ],
        "wrt": "t"
      },
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "-",
            "args": [
              "stressm_target",
              "stressm"
            ]
          },
          "Td"
        ]
      }
    },
    {
      "lhs": {
        "op": "D",
        "args": [
          "stress12"
        ],
        "wrt": "t"
      },
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "-",
            "args": [
              "stress12_target",
              "stress12"
            ]
          },
          "Td"
        ]
      }
    },
    {
      "lhs": "sigma11",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "+",
            "args": [
              "stressp",
              "stressm"
            ]
          },
          2.0
        ]
      }
    },
    {
      "lhs": "sigma22",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "-",
            "args": [
              "stressp",
              "stressm"
            ]
          },
          2.0
        ]
      }
    },
    {
      "lhs": "sigma12",
      "rhs": {
        "op": "*",
        "args": [
          1.0,
          "stress12"
        ]
      }
    },
    {
      "lhs": "strintx",
      "rhs": {
        "op": "+",
        "args": [
          {
            "op": "D",
            "args": [
              "sigma11"
            ],
            "wrt": "x"
          },
          {
            "op": "D",
            "args": [
              "sigma12"
            ],
            "wrt": "y"
          }
        ]
      }
    },
    {
      "lhs": "strinty",
      "rhs": {
        "op": "+",
        "args": [
          {
            "op": "D",
            "args": [
              "sigma12"
            ],
            "wrt": "x"
          },
          {
            "op": "D",
            "args": [
              "sigma22"
            ],
            "wrt": "y"
          }
        ]
      }
    },
    {
      "lhs": "vrel",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "ocean_ice_stress_magnitude",
        "bindings": {
          "aiX": "aiX",
          "rhow": {
            "op": "const",
            "args": [],
            "value": 1026.0,
            "units": "kg/m^3"
          },
          "Cw": "Cw",
          "uocn": "uocn",
          "vocn": "vocn",
          "uvel": "uvel",
          "vvel": "vvel"
        }
      }
    },
    {
      "lhs": "taux",
      "rhs": {
        "op": "*",
        "args": [
          "vrel",
          {
            "op": "-",
            "args": [
              {
                "op": "*",
                "args": [
                  {
                    "op": "-",
                    "args": [
                      "uocn",
                      "uvel"
                    ]
                  },
                  "cosw"
                ]
              },
              {
                "op": "*",
                "args": [
                  {
                    "op": "-",
                    "args": [
                      "vocn",
                      "vvel"
                    ]
                  },
                  "sinw",
                  "hemis"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "tauy",
      "rhs": {
        "op": "*",
        "args": [
          "vrel",
          {
            "op": "+",
            "args": [
              {
                "op": "*",
                "args": [
                  {
                    "op": "-",
                    "args": [
                      "vocn",
                      "vvel"
                    ]
                  },
                  "cosw"
                ]
              },
              {
                "op": "*",
                "args": [
                  {
                    "op": "-",
                    "args": [
                      "uocn",
                      "uvel"
                    ]
                  },
                  "sinw",
                  "hemis"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "Cb",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "seabed_stress_coefficient",
        "bindings": {
          "TbU": "TbU",
          "uvel": "uvel",
          "vvel": "vvel",
          "u0": "u0"
        }
      }
    },
    {
      "lhs": "strtltx",
      "rhs": {
        "op": "-",
        "args": [
          {
            "op": "*",
            "args": [
              "gravit",
              "m",
              "ss_tltx"
            ]
          }
        ]
      }
    },
    {
      "lhs": "strtlty",
      "rhs": {
        "op": "-",
        "args": [
          {
            "op": "*",
            "args": [
              "gravit",
              "m",
              "ss_tlty"
            ]
          }
        ]
      }
    },
    {
      "lhs": {
        "op": "D",
        "args": [
          "uvel"
        ],
        "wrt": "t"
      },
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "+",
            "args": [
              "strairx",
              "strtltx",
              "taux",
              "strintx",
              {
                "op": "-",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      "Cb",
                      "uvel"
                    ]
                  }
                ]
              },
              {
                "op": "*",
                "args": [
                  "fcor",
                  "m",
                  "vvel"
                ]
              }
            ]
          },
          "m"
        ]
      }
    },
    {
      "lhs": {
        "op": "D",
        "args": [
          "vvel"
        ],
        "wrt": "t"
      },
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "+",
            "args": [
              "strairy",
              "strtlty",
              "tauy",
              "strinty",
              {
                "op": "-",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      "Cb",
                      "vvel"
                    ]
                  }
                ]
              },
              {
                "op": "-",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      "fcor",
                      "m",
                      "uvel"
                    ]
                  }
                ]
              }
            ]
          },
          "m"
        ]
      }
    }
  ],
  "tests": [
    {
      "id": "cice_dynamics_bgrid_pins",
      "description": "Instantaneous B-grid pin of the traced step-1 (first EVP subcycle, ksub 1) dynamics state at t = 0 (time_span {0,0}): the strain rates, the stress integrals, the Rothrock strength, the viscosities and the ocean-ice stress are pinned against the instrumented dump. Initial conditions: the momentum states uvel/vvel = the momentum dump's uold/vold (the U(4,4) = (0,0) convention: the dump cell (4,4) carries zero velocity, matching the transport dump's U(4,4) = (0,0) -- local cell (3,1) is zero; the stress-dump uvel column equals momentum uold at U(i,j) exactly at every overlapping point) and the EVP stress states stressp/stressm/stress12 = the stress dump's newp/newm/new12 ksub1 corner fields. Parameter overrides: the full-domain aicen/vicen/vsnon (the transport dump's t_entr state), the free-name B-grid geometry (dxT/dyT/cxp/cyp/cxm/cym/dxhy/dyhx from the stress-dump corner-1 columns, HTE/HTN = (3*cyp-cym)/4, (3*cxp-cxm)/4 from the transport pins, uarear from the momentum dump) and the momentum-dump aiX/uocn/vocn; the overrides cover all 15 cells so that m = 917*vice + 330*vsno > 0 and DminTarea = deltaminEVP*dxT*dyT > 0 everywhere (the default zeros would leave 0/0 NaNs in the momentum and viscosity chains). Pins: divu/tension/shear at local cell (2,2) = global (3,5), corners 1-4 (12 values; the strain_rates corner combinations of ice_dyn_shared.F90:2148-2175, area-weighted m^2/s), strintx/strinty at local (1,1) = the U point U(2,4) (the stepu stress integrals, ice_dyn_evp.F90:1698-1765), the kstrength = 1 Rothrock strength P at all 15 T cells against the step-1 rows of cice_ice_strength.csv (the transported aicen/vicen overrides equal that dump's aicen_n/vicen_n columns exactly at every traced cell; P(local (1,1)) = 321248.8660482337, the thin-ice cells 65.6..257.3 N/m), the viscosity chain Delta/zetax2/etax2/rep_prs and the plastic target stressp_target = zetax2*divu - rep_prs at local cell (2,2) = global (3,5), corners 1-4, against the step-1 ksub-1 rows of cice_evp_stress.csv (visc_replpress, ice_dyn_shared.F90:2444-2473 with the model's own Rothrock P; these are the quantities the stress relaxation ODEs relax toward), and vrel/taux/tauy/Cb at U(2,4) with the dump's aiX = 0.88645316794602425, uocn = 1.5095414346433244e-05, vocn = -0.00097471507663916184 (the full dyn_finish taux/tauy form, F90:1345-1348; the dump's stepu partials vrel*waterx/y are pinned in the cap test cice_coupling.esm). Tolerance rel 1e-12 throughout (the rules reproduce the Fortran algebra exactly on the traced subdomain).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "initial_conditions": {
        "uvel": [
          [
            0.00020811424695413395,
            -0.005690578514297262,
            -0.005870505098528937,
            0.0006702849277552871,
            0.005302929033362263
          ],
          [
            2.047553092319082e-05,
            -0.005748205091177034,
            -0.00414782509066058,
            0.0005739519844940742,
            0.004146340161555539
          ],
          [
            0.0,
            -0.005776285911290804,
            -0.0015929037046468809,
            0.001991530291160832,
            0.003177926331532983
          ]
        ],
        "vvel": [
          [
            0.00031864840770188645,
            -0.0003624392479653095,
            0.006942688033303996,
            0.022005524723560287,
            0.029202963828974242
          ],
          [
            0.0003537192769274256,
            0.003415777090661594,
            0.012988533687938463,
            0.025765450992500775,
            0.02914166211154127
          ],
          [
            0.0,
            0.008569815837635832,
            0.017728829864283042,
            0.027894795900887778,
            0.029315979855614994
          ]
        ],
        "stressp": [
          [
            [
              -160955.87038946955,
              -292317.5788828799,
              0.0,
              -90285.5020505565
            ],
            [
              -101.70410299197061,
              -148.6118905106343,
              -131.1390888910238,
              -100.53444785651924
            ],
            [
              -10.73334356418355,
              -10.891021927954368,
              -11.720294944539715,
              -11.50579130092905
            ],
            [
              -50.26913208757201,
              -48.833099420957375,
              -23.50812356539173,
              -21.16985383520054
            ],
            [
              -124.62922016863429,
              -118.27954802228253,
              -171.10647818442897,
              -179.7858715349747
            ]
          ],
          [
            [
              -125305.87215921056,
              -126422.12669827433,
              -72186.83608888648,
              -75939.19682099453
            ],
            [
              -13.25839407424717,
              -93.99499316359831,
              -76.58599659332943,
              -18.801873734472693
            ],
            [
              -13.634720320660476,
              -13.075287204281242,
              -25.738676945179137,
              -25.26940294402823
            ],
            [
              -15.997460940770086,
              -15.939582282599225,
              -17.738863382608756,
              -18.037988292852614
            ],
            [
              -75.81408585759571,
              -42.42562968455931,
              -36.093719786320996,
              -54.2904532170172
            ]
          ],
          [
            [
              -288136.1391926582,
              -152576.4381790694,
              -86052.50871529093,
              0.0
            ],
            [
              -7.305711381638753,
              -12.952453655102387,
              -22.232384934239665,
              -11.001130789707922
            ],
            [
              -12.46949821181897,
              -9.24811213545991,
              -26.795060794638317,
              -31.998687995487458
            ],
            [
              -7.397639991922925,
              -8.402642573206682,
              -9.60388443412908,
              -9.46130191971609
            ],
            [
              -43.45713934198944,
              -37.7952729643602,
              -15.159050402115753,
              -14.117829625380589
            ]
          ]
        ],
        "stressm": [
          [
            [
              -33094.046357916224,
              7265.227862511872,
              0.0,
              -57773.24707059274
            ],
            [
              12.997444951667616,
              18.92218220616556,
              11.54012615466649,
              4.128952222493377
            ],
            [
              -21.072574454367803,
              -21.273839097445855,
              -20.852634173601242,
              -20.48283217888664
            ],
            [
              -53.301461924805984,
              -50.823024299365784,
              -32.52134722121216,
              -32.93747947716043
            ],
            [
              -98.85378013911298,
              -99.34522098836932,
              -110.08993083683356,
              -108.55069880406187
            ]
          ],
          [
            [
              -57865.84322032195,
              -57910.07571364598,
              -46192.33418057829,
              -45254.243997551275
            ],
            [
              -14.753206568999625,
              0.8836611596193767,
              2.3264816763526994,
              -11.983931343970237
            ],
            [
              -7.591696182525615,
              -6.356570148634379,
              -22.29163082646642,
              -21.250145573996846
            ],
            [
              -17.33696787537949,
              -18.824815608717927,
              -15.695524047615297,
              -13.69174425879117
            ],
            [
              -62.09851569890292,
              -51.50179887368171,
              -16.143449336429534,
              1.190001247063646
            ]
          ],
          [
            [
              759.9215841874807,
              -35277.74762178195,
              -51280.82920352928,
              0.0
            ],
            [
              -13.246454787111775,
              -10.137497102700484,
              -12.872695687504008,
              -15.785226684184462
            ],
            [
              -4.8880641400896625,
              -6.275922727399866,
              -21.312476823516057,
              -19.083143188156832
            ],
            [
              -12.814252123946803,
              -14.974239886562566,
              -9.182204505658255,
              -6.014025898103592
            ],
            [
              -41.28719196414336,
              -35.553123185623804,
              1.2170280653214074,
              11.32560084054597
            ]
          ]
        ],
        "stress12": [
          [
            [
              42713.303308081115,
              57925.56671964871,
              0.0,
              1959.9253631742029
            ],
            [
              -19.734961772816074,
              -11.653391892609042,
              -17.652241518938407,
              -21.159203865566635
            ],
            [
              3.6245167222886163,
              3.6294726882999293,
              5.221871084951265,
              5.321377121284229
            ],
            [
              9.227991740552362,
              11.739448725983998,
              12.646292446354773,
              10.621461877674383
            ],
            [
              18.769992389141564,
              14.90552649325821,
              18.642838821792065,
              22.72569091985423
            ]
          ],
          [
            [
              -720.6469305209777,
              3631.838546712185,
              1567.0779068503605,
              -158.61883351040328
            ],
            [
              6.532293332203511,
              14.3764365142109,
              -15.964042671993306,
              -9.741359798738632
            ],
            [
              12.442043894536214,
              12.357581825874139,
              13.214527581804973,
              13.322403936949604
            ],
            [
              12.892577334438375,
              12.34850979767356,
              14.596165698782647,
              15.226545025440286
            ],
            [
              21.639997690617022,
              16.136331800149218,
              26.752827514367766,
              32.89162982308392
            ]
          ],
          [
            [
              -53811.763716025875,
              -40047.280903979154,
              -179.7719335355468,
              0.0
            ],
            [
              4.338276507475354,
              8.498589544433152,
              -11.489269868479013,
              -5.668132416580429
            ],
            [
              13.622450270700254,
              11.573097980119176,
              16.470520087919688,
              18.94036800017954
            ],
            [
              7.328101156820021,
              7.186497221336373,
              10.138303303363962,
              10.632586473981013
            ],
            [
              14.814341714433576,
              17.512995031690302,
              16.315412085949113,
              14.009053691879762
            ]
          ]
        ]
      },
      "parameter_overrides": {
        "aicen": [
          [
            [
              0.009853548870050664,
              0.012856324595003365,
              0.029676941490770437,
              0.16811440592585572,
              0.7737911360216866
            ],
            [
              0.19517590526067544,
              0.17517092814581073,
              0.20299967624466317,
              0.09250674814792506,
              0.12164352345239411
            ],
            [
              0.24010745627023652,
              0.2634716864755195,
              0.17913714386260754,
              0.06250924884224413,
              0.055099641785219235
            ],
            [
              0.24279805104338764,
              0.3006214819690576,
              0.16436715629707735,
              0.05921139667196378,
              0.051256324337174905
            ],
            [
              0.21446261957461704,
              0.3380275433857241,
              0.16112887904267895,
              0.06074578363509802,
              0.05272893334174682
            ]
          ],
          [
            [
              0.020000787893919705,
              0.018691298764765496,
              0.02123405723287625,
              0.2325823474953262,
              0.7062726776408558
            ],
            [
              0.1951085551827879,
              0.19103150780464098,
              0.19874511294878222,
              0.0852676614296998,
              0.10443105537326039
            ],
            [
              0.2665650105082223,
              0.2729606621507003,
              0.16782172397858613,
              0.05190504256475333,
              0.04559080814091524
            ],
            [
              0.2711227454925614,
              0.3055903706996223,
              0.1412717592470561,
              0.04939762562994809,
              0.040677317264858584
            ],
            [
              0.25048328256606534,
              0.3314283920301694,
              0.13476490615446873,
              0.05200182928019541,
              0.042383130922557063
            ]
          ],
          [
            [
              0.014548532518963476,
              0.014380833122369022,
              0.02220597912138724,
              0.1984707738728337,
              0.7493379585660391
            ],
            [
              0.19336284155326217,
              0.2162321165560872,
              0.2086988498366698,
              0.07229635067222134,
              0.08562040148508959
            ],
            [
              0.293731361151834,
              0.2767298787967303,
              0.15421663268947136,
              0.04716294309980759,
              0.04080758394240371
            ],
            [
              0.29902010258623624,
              0.297339158557214,
              0.11593803015640608,
              0.04344629470278152,
              0.035326077885262035
            ],
            [
              0.29693728359561494,
              0.3099293559893525,
              0.10537286140183962,
              0.044948070262977986,
              0.03608739625384745
            ]
          ]
        ],
        "vicen": [
          [
            [
              0.0033680184834617927,
              0.015542052227473355,
              0.06637765750622569,
              0.590810760871143,
              21.61213381468219
            ],
            [
              0.03492051855887914,
              0.1881462069722783,
              0.3803456398502473,
              0.32465543818502113,
              1.449938023658202
            ],
            [
              0.043483558783242754,
              0.27351867543189595,
              0.3192183512775029,
              0.21711473196953432,
              0.4267481976542756
            ],
            [
              0.04744904191254742,
              0.30927223432872736,
              0.28851115698570634,
              0.20480394767022725,
              0.3826462618653526
            ],
            [
              0.05151143940340013,
              0.3462557318196647,
              0.27725715110715127,
              0.2089216567907939,
              0.38686182855482437
            ]
          ],
          [
            [
              0.005398374149404335,
              0.02394414626491763,
              0.039941722338436514,
              0.9742070459848247,
              19.818005707722715
            ],
            [
              0.034089423501091495,
              0.20815847329100748,
              0.35599580221040084,
              0.3057541297880248,
              1.1667404164975148
            ],
            [
              0.049043930583768804,
              0.2794514836874194,
              0.2938193131598404,
              0.17852188658136484,
              0.34522466795247597
            ],
            [
              0.05587368765282823,
              0.3046830908131356,
              0.24501371039941883,
              0.16882628186138604,
              0.29618372127005743
            ],
            [
              0.06560408395072942,
              0.32609147007145284,
              0.23103593019886898,
              0.17724136576899244,
              0.30663221048100014
            ]
          ],
          [
            [
              0.003501282429120844,
              0.01786491306444554,
              0.04490947585209308,
              0.7286779809238466,
              18.89132406691435
            ],
            [
              0.03649673531868588,
              0.23309953928407742,
              0.3695943628273455,
              0.25387709158198946,
              0.8301563230719655
            ],
            [
              0.05636266355870376,
              0.27807881312680083,
              0.267696453134157,
              0.16166773031800252,
              0.3080507749868207
            ],
            [
              0.06850917717924364,
              0.28674649365747185,
              0.20070170993414216,
              0.14766212029151474,
              0.25643875495901225
            ],
            [
              0.08541943356949086,
              0.29183452966561274,
              0.18211636343675705,
              0.1525079186388313,
              0.26034930198917733
            ]
          ]
        ],
        "vsnon": [
          [
            [
              0.0,
              0.0019752994781107257,
              0.020421161467932235,
              0.18231500761877956,
              3.417817070425085
            ],
            [
              0.002558829070170628,
              0.04642591804295368,
              0.08453430208038736,
              0.053011609212643265,
              0.16052798613321836
            ],
            [
              0.005537052333306855,
              0.07730053090743055,
              0.06981963949185285,
              0.036078876638408676,
              0.05587080548511934
            ],
            [
              0.007358258103351589,
              0.09280017199343121,
              0.0685369544362089,
              0.03715553051049877,
              0.05313362931543603
            ],
            [
              0.01413057165211172,
              0.10680389967046192,
              0.0720580210125999,
              0.04204769642589584,
              0.05728570969849854
            ]
          ],
          [
            [
              0.0,
              0.0027949531841832964,
              0.007229022287709656,
              0.2822000858375975,
              3.004847428368811
            ],
            [
              0.0021453037964992293,
              0.05120365121132793,
              0.07438873060098469,
              0.04896831880001137,
              0.1384948923056299
            ],
            [
              0.006341674700852336,
              0.07948317298760875,
              0.06587530420013424,
              0.03022621513166698,
              0.045065380693348964
            ],
            [
              0.009790021264114329,
              0.09067365685552146,
              0.05976966142045742,
              0.03104546605099247,
              0.04118793098173599
            ],
            [
              0.018987800137287264,
              0.09718454331707943,
              0.060941236218567583,
              0.035454220890101966,
              0.044936863252113435
            ]
          ],
          [
            [
              0.0,
              0.0028994981145980024,
              0.013945776317644876,
              0.22736282514148398,
              3.516254903372643
            ],
            [
              0.00321822271152046,
              0.059757732239091546,
              0.08167056070309638,
              0.04051320512716417,
              0.10489156378478834
            ],
            [
              0.008168142483340798,
              0.07720906990349308,
              0.058888232679579024,
              0.027111166918299907,
              0.039413148002080206
            ],
            [
              0.013560169735333477,
              0.0804038925380842,
              0.04867200453862066,
              0.0265540148118653,
              0.034638293156888475
            ],
            [
              0.023917843356799032,
              0.07889303175975235,
              0.04792495336362836,
              0.02943973746304848,
              0.03689645590603434
            ]
          ]
        ],
        "dxT": [
          [
            25680.547570607527,
            26820.781783958108,
            27958.68417287352,
            29094.15580703113,
            30227.097967440433
          ],
          [
            25680.547570607527,
            26820.781783958108,
            27958.68417287352,
            29094.15580703113,
            30227.097967440433
          ],
          [
            25680.547570607527,
            26820.781783958108,
            27958.68417287352,
            29094.15580703113,
            30227.097967440433
          ]
        ],
        "dyT": [
          [
            59395.45501642161,
            59395.45501642161,
            59395.45501642161,
            59395.45501642161,
            59395.45501642161
          ],
          [
            59395.45501642161,
            59395.45501642161,
            59395.45501642161,
            59395.45501642161,
            59395.45501642161
          ],
          [
            59395.45501642161,
            59395.45501642161,
            59395.45501642161,
            59395.45501642161,
            59395.45501642161
          ]
        ],
        "cxp": [
          [
            26821.922937715524,
            27959.874843551268,
            29095.39589111118,
            30228.38735710868,
            31358.750738181487
          ],
          [
            26821.922937715524,
            27959.874843551268,
            29095.39589111118,
            30228.38735710868,
            31358.750738181487
          ],
          [
            26821.922937715524,
            27959.874843551268,
            29095.39589111118,
            30228.38735710868,
            31358.750738181487
          ]
        ],
        "cyp": [
          [
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605
          ],
          [
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605
          ],
          [
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605
          ]
        ],
        "cxm": [
          [
            -24539.172203499533,
            -25681.688724364943,
            -26821.972454635856,
            -27959.92425695357,
            -29095.445196699373
          ],
          [
            -24539.172203499533,
            -25681.688724364943,
            -26821.972454635856,
            -27959.92425695357,
            -29095.445196699373
          ],
          [
            -24539.172203499533,
            -25681.688724364943,
            -26821.972454635856,
            -27959.92425695357,
            -29095.445196699373
          ]
        ],
        "cym": [
          [
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605
          ],
          [
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605
          ],
          [
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605
          ]
        ],
        "dxhy": [
          [
            0.0,
            0.0,
            0.0,
            0.0,
            0.0
          ],
          [
            0.0,
            0.0,
            0.0,
            0.0,
            0.0
          ],
          [
            0.0,
            0.0,
            0.0,
            0.0,
            0.0
          ]
        ],
        "dyhx": [
          [
            570.6876835539988,
            569.546529796582,
            568.3558591188303,
            567.1157750387774,
            565.8263853705284
          ],
          [
            570.6876835539988,
            569.546529796582,
            568.3558591188303,
            567.1157750387774,
            565.8263853705284
          ],
          [
            570.6876835539988,
            569.546529796582,
            568.3558591188303,
            567.1157750387774,
            565.8263853705284
          ]
        ],
        "HTE": [
          [
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605
          ],
          [
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605
          ],
          [
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605
          ]
        ],
        "HTN": [
          [
            26251.235254161526,
            27390.328313754686,
            28527.04003199235,
            29661.271582069905,
            30792.92435281096
          ],
          [
            26251.235254161526,
            27390.328313754686,
            28527.04003199235,
            29661.271582069905,
            30792.92435281096
          ],
          [
            26251.235254161526,
            27390.328313754686,
            28527.04003199235,
            29661.271582069905,
            30792.92435281096
          ]
        ],
        "uarear": [
          [
            6.413528696759567e-10,
            6.146806591704998e-10,
            5.901875919798776e-10,
            5.676191263820463e-10,
            5.467588875253487e-10
          ],
          [
            6.413528696759567e-10,
            6.146806591704998e-10,
            5.901875919798776e-10,
            5.676191263820463e-10,
            5.467588875253487e-10
          ],
          [
            0.0,
            6.146806591704998e-10,
            5.901875919798776e-10,
            5.676191263820463e-10,
            5.467588875253487e-10
          ]
        ],
        "aiX": [
          [
            0.8864531679460242,
            0.7920360339173104,
            0.807975874813243,
            0.8161739185816995,
            0.818276455896633
          ],
          [
            0.884710569171224,
            0.792417890594855,
            0.8040639208765694,
            0.8008913591619593,
            0.8023734606810674
          ],
          [
            0.0,
            0.7952702243150249,
            0.7943881648835278,
            0.7808389888955862,
            0.7825835128040644
          ]
        ],
        "uocn": [
          [
            1.5095414346433244e-05,
            6.500557676421566e-05,
            0.00017156944421030067,
            0.00019122897277580836,
            6.226520938609078e-05
          ],
          [
            9.730446763569489e-05,
            0.00032372343466488426,
            0.000842152860071574,
            0.001070167236329188,
            0.0008075879705700866
          ],
          [
            0.0,
            0.000614589680765085,
            0.0018998226294380017,
            0.002449797058143214,
            0.0019033418296612165
          ]
        ],
        "vocn": [
          [
            -0.0009747150766391618,
            -0.0015312496376901155,
            -0.0027891522838043984,
            -0.003802366310362058,
            -0.004377991534921086
          ],
          [
            -0.001491539308335632,
            -0.002654136562111576,
            -0.005233485736035472,
            -0.007537448740724852,
            -0.00921139918755527
          ],
          [
            0.0,
            -0.0028139338480417313,
            -0.005664466987659718,
            -0.008549661175079918,
            -0.011211365439016527
          ]
        ]
      },
      "assertions": [
        {
          "variable": "divu",
          "time": 0.0,
          "expected": 82.59491565430508,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 1
          }
        },
        {
          "variable": "tension",
          "time": 0.0,
          "expected": -81.65865320975087,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 1
          }
        },
        {
          "variable": "shear",
          "time": 0.0,
          "expected": 76.23609496100342,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 1
          }
        },
        {
          "variable": "divu",
          "time": 0.0,
          "expected": -22.102912175091863,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 2
          }
        },
        {
          "variable": "tension",
          "time": 0.0,
          "expected": 14.431694601703061,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 2
          }
        },
        {
          "variable": "shear",
          "time": 0.0,
          "expected": 72.68342571379242,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 2
          }
        },
        {
          "variable": "divu",
          "time": 0.0,
          "expected": -29.04922011608882,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 3
          }
        },
        {
          "variable": "tension",
          "time": 0.0,
          "expected": 7.485386660706103,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 3
          }
        },
        {
          "variable": "shear",
          "time": 0.0,
          "expected": -156.36156261897258,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 3
          }
        },
        {
          "variable": "divu",
          "time": 0.0,
          "expected": 71.38481668806534,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 4
          }
        },
        {
          "variable": "tension",
          "time": 0.0,
          "expected": -92.86875217599064,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 4
          }
        },
        {
          "variable": "shear",
          "time": 0.0,
          "expected": -152.6607974463916,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 4
          }
        },
        {
          "variable": "strintx",
          "time": 0.0,
          "expected": 0.0003815632245477231,
          "coords": {
            "i": 1,
            "j": 1
          }
        },
        {
          "variable": "strinty",
          "time": 0.0,
          "expected": 0.03158071967053719,
          "coords": {
            "i": 1,
            "j": 1
          }
        },
        {
          "variable": "vrel",
          "time": 0.0,
          "expected": 0.006374876324561105,
          "coords": {
            "i": 1,
            "j": 1
          }
        },
        {
          "variable": "taux",
          "time": 0.0,
          "expected": -1.2304711861852544e-06,
          "coords": {
            "i": 1,
            "j": 1
          }
        },
        {
          "variable": "tauy",
          "time": 0.0,
          "expected": -8.245032255377607e-06,
          "coords": {
            "i": 1,
            "j": 1
          }
        },
        {
          "variable": "Cb",
          "time": 0.0,
          "expected": 0.0,
          "coords": {
            "i": 1,
            "j": 1
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 321248.8660482337,
          "coords": {
            "i": 1,
            "j": 1
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 256885.32968552943,
          "coords": {
            "i": 2,
            "j": 1
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 291094.40880732087,
          "coords": {
            "i": 3,
            "j": 1
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 87.09763709741893,
          "coords": {
            "i": 1,
            "j": 2
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 65.59489115585436,
          "coords": {
            "i": 2,
            "j": 2
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 74.11732076825925,
          "coords": {
            "i": 3,
            "j": 2
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 98.54976254783183,
          "coords": {
            "i": 1,
            "j": 3
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 105.88773295039194,
          "coords": {
            "i": 2,
            "j": 3
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 128.37990025333937,
          "coords": {
            "i": 3,
            "j": 3
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 155.48340742236257,
          "coords": {
            "i": 1,
            "j": 4
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 131.72210016261656,
          "coords": {
            "i": 2,
            "j": 4
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 107.31848736535402,
          "coords": {
            "i": 3,
            "j": 4
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 257.3439575302384,
          "coords": {
            "i": 1,
            "j": 5
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 199.90029648575572,
          "coords": {
            "i": 2,
            "j": 5
          }
        },
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 156.53288983595772,
          "coords": {
            "i": 3,
            "j": 5
          }
        },
        {
          "variable": "Delta",
          "time": 0.0,
          "expected": 99.70927512862151,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 1
          }
        },
        {
          "variable": "zetax2",
          "time": 0.0,
          "expected": 0.6578614784957489,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 1
          }
        },
        {
          "variable": "etax2",
          "time": 0.0,
          "expected": 0.16446536962393724,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 1
          }
        },
        {
          "variable": "rep_prs",
          "time": 0.0,
          "expected": 65.59489115585436,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 1
          }
        },
        {
          "variable": "stressp_target",
          "time": 0.0,
          "expected": -11.258877827281538,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 1
          }
        },
        {
          "variable": "Delta",
          "time": 0.0,
          "expected": 43.14310225588936,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 2
          }
        },
        {
          "variable": "zetax2",
          "time": 0.0,
          "expected": 1.5204027463486391,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 2
          }
        },
        {
          "variable": "etax2",
          "time": 0.0,
          "expected": 0.3801006865871598,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 2
          }
        },
        {
          "variable": "rep_prs",
          "time": 0.0,
          "expected": 65.59489115585436,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 2
          }
        },
        {
          "variable": "stressp_target",
          "time": 0.0,
          "expected": -99.20021952916679,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 2
          }
        },
        {
          "variable": "Delta",
          "time": 0.0,
          "expected": 83.48712181456354,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 3
          }
        },
        {
          "variable": "zetax2",
          "time": 0.0,
          "expected": 0.7856887353423165,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 3
          }
        },
        {
          "variable": "etax2",
          "time": 0.0,
          "expected": 0.19642218383557913,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 3
          }
        },
        {
          "variable": "rep_prs",
          "time": 0.0,
          "expected": 65.59489115585436,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 3
          }
        },
        {
          "variable": "stressp_target",
          "time": 0.0,
          "expected": -88.41853617154476,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 3
          }
        },
        {
          "variable": "Delta",
          "time": 0.0,
          "expected": 114.36027765580204,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 4
          }
        },
        {
          "variable": "zetax2",
          "time": 0.0,
          "expected": 0.5735810764055662,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 4
          }
        },
        {
          "variable": "etax2",
          "time": 0.0,
          "expected": 0.14339526910139155,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 4
          }
        },
        {
          "variable": "rep_prs",
          "time": 0.0,
          "expected": 65.59489115585436,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 4
          }
        },
        {
          "variable": "stressp_target",
          "time": 0.0,
          "expected": -24.649911160899812,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 4
          }
        }
      ]
    },
    {
      "id": "cice_dynamics_evp_subcycle_integrated",
      "description": "Integrated pin of the coupled momentum + classic-EVP stress ODEs over one EVP subcycle, [0, 30] s = dte = dt/ndte (3600/120): the classic-EVP stress map newp = (oldp + arlx1i*(zetax2*divu - rep_prs))*denom1 (ice_dyn_evp.F90:1584-1609) is the backward-Euler step of length dte of the relaxation ODE d(stressp)/dt = (stressp_target - stressp)/Td because arlx1i = 1/86.4 = dte/Td with Td = 2*elasticDamp*dt, so one subcycle of the Fortran is one dte of the model. Initial conditions: stressp/stressm/stress12 = the step-1 ksub-1 oldp/oldm/old12 of cice_evp_stress.csv at all 15 cells x 4 corners (the stress before the first subcycle), uvel/vvel = the velocity that subcycle used (the stress-dump uvel/vvel = the momentum dump's uold/vold). Parameter overrides: those of cice_dynamics_bgrid_pins plus the momentum forcing of the same row of cice_evp_momentum.csv -- strairx/strairy = forcex/forcey (dyn_prep2 forcex = strairxU + strtltxU, ice_dyn_shared.F90:833, with the run's identically-zero ss_tltx/ss_tlty), fcor = fm/(Umassdti*dt) (Umassdti = umass/dt, F90:812-814), hemis = sign(fm) (southern hemisphere) -- the U point local (3,1) = global U(4,4) carries no momentum row (no ice at that corner) and keeps strairx = 0, fcor = -1.4e-4. Assertions: stressp/stressm/stress12 at t = 30 s at the three interior T cells of the 3x5 domain, local (2,2..4) = global (3,5..7), corners 1-4 (36 values), against the dump's ksub-1 newp/newm/new12. The pin is NOT exact, and its tolerance is stated per assertion relative to the dumped increment: abs tolerance = 0.6*|newp - oldp| (3 significant figures), so a model that left the stresses unchanged would fail every assertion. Measured residuals are 0.001-0.46 of the increment (median ~0.08; rel 1.6e-7..1.4e-3 of the value). The difference is scheme, not physics: the Fortran evaluates the subcycle's stress target on the velocity frozen at the subcycle start and only then calls stepu, while the model integrates the stress target on the velocity evolving under the continuous momentum ODE, whose mass is the T-cell Tmass rather than the Fortran's U-cell umass (grid-stagger collapse, see README.md); the exponential-vs-backward-Euler difference itself is only arlx1i/2 = 0.6% of the increment. Not asserted, with reasons: (i) the boundary cells (i = 1, i = 3, j = 1, j = 5), where the rule's halo-copy closure replaces the Fortran's physical neighbors and the residuals reach 1-21x the increment (e.g. local (1,1) corner 1 stress12), and local (1,1) corner 3, which the Fortran leaves at exactly 0 (masked corner) while the model relaxes it toward its nonzero target; (ii) the velocities: over one subcycle the dumped uvel/vvel change by <1% and the model's continuous-limit increment does not reproduce it (at local (2,2) the uvel increment has the opposite sign, residual 1.4x the increment; vvel 0.06x), because stepu is a semi-implicit pseudo-time update with umass and an implicit vrel/Cb drag rather than the physical-time m*du/dt of the model -- a velocity pin would therefore not be informative.",
      "time_span": {
        "start": 0.0,
        "end": 30.0
      },
      "initial_conditions": {
        "uvel": [
          [
            0.00020811424695413395,
            -0.005690578514297262,
            -0.005870505098528937,
            0.0006702849277552871,
            0.005302929033362263
          ],
          [
            2.047553092319082e-05,
            -0.005748205091177034,
            -0.00414782509066058,
            0.0005739519844940742,
            0.004146340161555539
          ],
          [
            0.0,
            -0.005776285911290804,
            -0.0015929037046468809,
            0.001991530291160832,
            0.003177926331532983
          ]
        ],
        "vvel": [
          [
            0.00031864840770188645,
            -0.0003624392479653095,
            0.006942688033303996,
            0.022005524723560287,
            0.029202963828974242
          ],
          [
            0.0003537192769274256,
            0.003415777090661594,
            0.012988533687938463,
            0.025765450992500775,
            0.02914166211154127
          ],
          [
            0.0,
            0.008569815837635832,
            0.017728829864283042,
            0.027894795900887778,
            0.029315979855614994
          ]
        ],
        "stressp": [
          [
            [
              -162310.08205052456,
              -294726.71008016303,
              0.0,
              -90804.55509302334
            ],
            [
              -101.6180936825099,
              -148.5866943898727,
              -131.1812112370886,
              -100.6120018343412
            ],
            [
              -10.723478611700953,
              -10.880408185714488,
              -11.72801423518134,
              -11.516135682140025
            ],
            [
              -50.183876375761216,
              -48.772633720144064,
              -23.507905035062947,
              -21.169980833183207
            ],
            [
              -124.1702206770241,
              -117.7958692436472,
              -170.6860128371607,
              -179.4175197495845
            ]
          ],
          [
            [
              -123296.6264552745,
              -124174.21501086873,
              -72601.78368228607,
              -76503.34194996863
            ],
            [
              -13.281536623401864,
              -93.9347474880709,
              -76.44904590376674,
              -18.73418811611127
            ],
            [
              -13.633596451974816,
              -13.055322794516108,
              -25.78387034845758,
              -25.332791969038592
            ],
            [
              -15.945837616247408,
              -15.881905396128644,
              -17.733479921998065,
              -18.04380949401717
            ],
            [
              -75.80118058590287,
              -42.42483350951284,
              -35.94080078029002,
              -53.979547631216164
            ]
          ],
          [
            [
              -287715.0713581113,
              -152953.50245962708,
              -86691.78712834578,
              0.0
            ],
            [
              -7.2770910552386505,
              -12.83635139797736,
              -22.182390995445754,
              -10.994751974016603
            ],
            [
              -12.468582395498183,
              -9.249538245583164,
              -26.765558859653495,
              -31.96633402320146
            ],
            [
              -7.412316679377516,
              -8.418864746858793,
              -9.610977318134678,
              -9.46765110266838
            ],
            [
              -42.91544871014958,
              -37.64127897790788,
              -15.114696023345553,
              -14.05429491359456
            ]
          ]
        ],
        "stressm": [
          [
            [
              -33651.37177629694,
              6663.3201334593105,
              0.0,
              -57643.858880244254
            ],
            [
              12.932718123958226,
              18.889386538373753,
              11.484518479556204,
              4.067770256903094
            ],
            [
              -21.057127738694152,
              -21.259695166404878,
              -20.858532270324222,
              -20.489015438328394
            ],
            [
              -53.2389304901506,
              -50.77054999220707,
              -32.50937514374505,
              -32.92449370220919
            ],
            [
              -98.65033119552825,
              -99.14297066675572,
              -109.93326470139489,
              -108.38591372332522
            ]
          ],
          [
            [
              -57081.319870468215,
              -57233.771063823006,
              -46088.80226812444,
              -45113.41270120379
            ],
            [
              -14.768521221613804,
              0.8303991704167824,
              2.336391232852735,
              -11.968503006407548
            ],
            [
              -7.575210532363303,
              -6.351328454667918,
              -22.297117096964467,
              -21.247833296976825
            ],
            [
              -17.253969917752904,
              -18.749059143577362,
              -15.680712557834356,
              -13.67805679419468
            ],
            [
              -62.07825036843145,
              -51.46391712591472,
              -15.965156905839239,
              1.4190346410619166
            ]
          ],
          [
            [
              865.4241236172975,
              -35093.73022983518,
              -51121.24518105865,
              0.0
            ],
            [
              -13.226270015794471,
              -10.114671815882994,
              -12.881300717733046,
              -15.784966989417274
            ],
            [
              -4.878722734279727,
              -6.268185447379981,
              -21.277290866105805,
              -19.049773836263128
            ],
            [
              -12.83457170153579,
              -14.993003786874448,
              -9.179980172095574,
              -6.008183538118331
            ],
            [
              -41.071711398997095,
              -35.46636893489404,
              1.2102325967799372,
              11.274947815430126
            ]
          ]
        ],
        "stress12": [
          [
            [
              42746.51751297678,
              58070.82955062059,
              0.0,
              1721.996955157899
            ],
            [
              -19.744574966414696,
              -11.671226991708219,
              -17.654312121119194,
              -21.158816866607253
            ],
            [
              3.632111191611452,
              3.6344622776408655,
              5.224361232302353,
              5.326028325420472
            ],
            [
              9.252136648859445,
              11.758489063106792,
              12.655146410823502,
              10.63263569515984
            ],
            [
              18.819992143752664,
              14.94306065364378,
              18.711027679560306,
              22.809724523618222
            ]
          ],
          [
            [
              -823.8184387605907,
              3418.6100726881386,
              1376.8174893562018,
              -179.69055638534473
            ],
            [
              6.53533956558291,
              14.382951867284412,
              -15.971075112655486,
              -9.727423939169297
            ],
            [
              12.44446331134059,
              12.349430292140461,
              13.230431176653592,
              13.348515163716478
            ],
            [
              12.895155757458419,
              12.346766327378235,
              14.598587996525973,
              15.233388881453036
            ],
            [
              21.62320209850522,
              16.159863228182534,
              26.728765132460893,
              32.81963900792379
            ]
          ],
          [
            [
              -53599.2664607589,
              -39897.08051089854,
              -203.6500975230073,
              0.0
            ],
            [
              4.326764217498578,
              8.458421315342497,
              -11.473507384363334,
              -5.664083006476106
            ],
            [
              13.623365311138006,
              11.575502348775336,
              16.471385937015704,
              18.939353942846743
            ],
            [
              7.331646481724805,
              7.190937903754947,
              10.143674280132718,
              10.6376306485792
            ],
            [
              14.766276765059807,
              17.49205126107033,
              16.28826211226938,
              13.97140241257773
            ]
          ]
        ]
      },
      "parameter_overrides": {
        "aicen": [
          [
            [
              0.009853548870050664,
              0.012856324595003365,
              0.029676941490770437,
              0.16811440592585572,
              0.7737911360216866
            ],
            [
              0.19517590526067544,
              0.17517092814581073,
              0.20299967624466317,
              0.09250674814792506,
              0.12164352345239411
            ],
            [
              0.24010745627023652,
              0.2634716864755195,
              0.17913714386260754,
              0.06250924884224413,
              0.055099641785219235
            ],
            [
              0.24279805104338764,
              0.3006214819690576,
              0.16436715629707735,
              0.05921139667196378,
              0.051256324337174905
            ],
            [
              0.21446261957461704,
              0.3380275433857241,
              0.16112887904267895,
              0.06074578363509802,
              0.05272893334174682
            ]
          ],
          [
            [
              0.020000787893919705,
              0.018691298764765496,
              0.02123405723287625,
              0.2325823474953262,
              0.7062726776408558
            ],
            [
              0.1951085551827879,
              0.19103150780464098,
              0.19874511294878222,
              0.0852676614296998,
              0.10443105537326039
            ],
            [
              0.2665650105082223,
              0.2729606621507003,
              0.16782172397858613,
              0.05190504256475333,
              0.04559080814091524
            ],
            [
              0.2711227454925614,
              0.3055903706996223,
              0.1412717592470561,
              0.04939762562994809,
              0.040677317264858584
            ],
            [
              0.25048328256606534,
              0.3314283920301694,
              0.13476490615446873,
              0.05200182928019541,
              0.042383130922557063
            ]
          ],
          [
            [
              0.014548532518963476,
              0.014380833122369022,
              0.02220597912138724,
              0.1984707738728337,
              0.7493379585660391
            ],
            [
              0.19336284155326217,
              0.2162321165560872,
              0.2086988498366698,
              0.07229635067222134,
              0.08562040148508959
            ],
            [
              0.293731361151834,
              0.2767298787967303,
              0.15421663268947136,
              0.04716294309980759,
              0.04080758394240371
            ],
            [
              0.29902010258623624,
              0.297339158557214,
              0.11593803015640608,
              0.04344629470278152,
              0.035326077885262035
            ],
            [
              0.29693728359561494,
              0.3099293559893525,
              0.10537286140183962,
              0.044948070262977986,
              0.03608739625384745
            ]
          ]
        ],
        "vicen": [
          [
            [
              0.0033680184834617927,
              0.015542052227473355,
              0.06637765750622569,
              0.590810760871143,
              21.61213381468219
            ],
            [
              0.03492051855887914,
              0.1881462069722783,
              0.3803456398502473,
              0.32465543818502113,
              1.449938023658202
            ],
            [
              0.043483558783242754,
              0.27351867543189595,
              0.3192183512775029,
              0.21711473196953432,
              0.4267481976542756
            ],
            [
              0.04744904191254742,
              0.30927223432872736,
              0.28851115698570634,
              0.20480394767022725,
              0.3826462618653526
            ],
            [
              0.05151143940340013,
              0.3462557318196647,
              0.27725715110715127,
              0.2089216567907939,
              0.38686182855482437
            ]
          ],
          [
            [
              0.005398374149404335,
              0.02394414626491763,
              0.039941722338436514,
              0.9742070459848247,
              19.818005707722715
            ],
            [
              0.034089423501091495,
              0.20815847329100748,
              0.35599580221040084,
              0.3057541297880248,
              1.1667404164975148
            ],
            [
              0.049043930583768804,
              0.2794514836874194,
              0.2938193131598404,
              0.17852188658136484,
              0.34522466795247597
            ],
            [
              0.05587368765282823,
              0.3046830908131356,
              0.24501371039941883,
              0.16882628186138604,
              0.29618372127005743
            ],
            [
              0.06560408395072942,
              0.32609147007145284,
              0.23103593019886898,
              0.17724136576899244,
              0.30663221048100014
            ]
          ],
          [
            [
              0.003501282429120844,
              0.01786491306444554,
              0.04490947585209308,
              0.7286779809238466,
              18.89132406691435
            ],
            [
              0.03649673531868588,
              0.23309953928407742,
              0.3695943628273455,
              0.25387709158198946,
              0.8301563230719655
            ],
            [
              0.05636266355870376,
              0.27807881312680083,
              0.267696453134157,
              0.16166773031800252,
              0.3080507749868207
            ],
            [
              0.06850917717924364,
              0.28674649365747185,
              0.20070170993414216,
              0.14766212029151474,
              0.25643875495901225
            ],
            [
              0.08541943356949086,
              0.29183452966561274,
              0.18211636343675705,
              0.1525079186388313,
              0.26034930198917733
            ]
          ]
        ],
        "vsnon": [
          [
            [
              0.0,
              0.0019752994781107257,
              0.020421161467932235,
              0.18231500761877956,
              3.417817070425085
            ],
            [
              0.002558829070170628,
              0.04642591804295368,
              0.08453430208038736,
              0.053011609212643265,
              0.16052798613321836
            ],
            [
              0.005537052333306855,
              0.07730053090743055,
              0.06981963949185285,
              0.036078876638408676,
              0.05587080548511934
            ],
            [
              0.007358258103351589,
              0.09280017199343121,
              0.0685369544362089,
              0.03715553051049877,
              0.05313362931543603
            ],
            [
              0.01413057165211172,
              0.10680389967046192,
              0.0720580210125999,
              0.04204769642589584,
              0.05728570969849854
            ]
          ],
          [
            [
              0.0,
              0.0027949531841832964,
              0.007229022287709656,
              0.2822000858375975,
              3.004847428368811
            ],
            [
              0.0021453037964992293,
              0.05120365121132793,
              0.07438873060098469,
              0.04896831880001137,
              0.1384948923056299
            ],
            [
              0.006341674700852336,
              0.07948317298760875,
              0.06587530420013424,
              0.03022621513166698,
              0.045065380693348964
            ],
            [
              0.009790021264114329,
              0.09067365685552146,
              0.05976966142045742,
              0.03104546605099247,
              0.04118793098173599
            ],
            [
              0.018987800137287264,
              0.09718454331707943,
              0.060941236218567583,
              0.035454220890101966,
              0.044936863252113435
            ]
          ],
          [
            [
              0.0,
              0.0028994981145980024,
              0.013945776317644876,
              0.22736282514148398,
              3.516254903372643
            ],
            [
              0.00321822271152046,
              0.059757732239091546,
              0.08167056070309638,
              0.04051320512716417,
              0.10489156378478834
            ],
            [
              0.008168142483340798,
              0.07720906990349308,
              0.058888232679579024,
              0.027111166918299907,
              0.039413148002080206
            ],
            [
              0.013560169735333477,
              0.0804038925380842,
              0.04867200453862066,
              0.0265540148118653,
              0.034638293156888475
            ],
            [
              0.023917843356799032,
              0.07889303175975235,
              0.04792495336362836,
              0.02943973746304848,
              0.03689645590603434
            ]
          ]
        ],
        "dxT": [
          [
            25680.547570607527,
            26820.781783958108,
            27958.68417287352,
            29094.15580703113,
            30227.097967440433
          ],
          [
            25680.547570607527,
            26820.781783958108,
            27958.68417287352,
            29094.15580703113,
            30227.097967440433
          ],
          [
            25680.547570607527,
            26820.781783958108,
            27958.68417287352,
            29094.15580703113,
            30227.097967440433
          ]
        ],
        "dyT": [
          [
            59395.45501642161,
            59395.45501642161,
            59395.45501642161,
            59395.45501642161,
            59395.45501642161
          ],
          [
            59395.45501642161,
            59395.45501642161,
            59395.45501642161,
            59395.45501642161,
            59395.45501642161
          ],
          [
            59395.45501642161,
            59395.45501642161,
            59395.45501642161,
            59395.45501642161,
            59395.45501642161
          ]
        ],
        "cxp": [
          [
            26821.922937715524,
            27959.874843551268,
            29095.39589111118,
            30228.38735710868,
            31358.750738181487
          ],
          [
            26821.922937715524,
            27959.874843551268,
            29095.39589111118,
            30228.38735710868,
            31358.750738181487
          ],
          [
            26821.922937715524,
            27959.874843551268,
            29095.39589111118,
            30228.38735710868,
            31358.750738181487
          ]
        ],
        "cyp": [
          [
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605
          ],
          [
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605
          ],
          [
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605
          ]
        ],
        "cxm": [
          [
            -24539.172203499533,
            -25681.688724364943,
            -26821.972454635856,
            -27959.92425695357,
            -29095.445196699373
          ],
          [
            -24539.172203499533,
            -25681.688724364943,
            -26821.972454635856,
            -27959.92425695357,
            -29095.445196699373
          ],
          [
            -24539.172203499533,
            -25681.688724364943,
            -26821.972454635856,
            -27959.92425695357,
            -29095.445196699373
          ]
        ],
        "cym": [
          [
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605
          ],
          [
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605
          ],
          [
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605,
            -59395.455016421605
          ]
        ],
        "dxhy": [
          [
            0.0,
            0.0,
            0.0,
            0.0,
            0.0
          ],
          [
            0.0,
            0.0,
            0.0,
            0.0,
            0.0
          ],
          [
            0.0,
            0.0,
            0.0,
            0.0,
            0.0
          ]
        ],
        "dyhx": [
          [
            570.6876835539988,
            569.546529796582,
            568.3558591188303,
            567.1157750387774,
            565.8263853705284
          ],
          [
            570.6876835539988,
            569.546529796582,
            568.3558591188303,
            567.1157750387774,
            565.8263853705284
          ],
          [
            570.6876835539988,
            569.546529796582,
            568.3558591188303,
            567.1157750387774,
            565.8263853705284
          ]
        ],
        "HTE": [
          [
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605
          ],
          [
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605
          ],
          [
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605,
            59395.455016421605
          ]
        ],
        "HTN": [
          [
            26251.235254161526,
            27390.328313754686,
            28527.04003199235,
            29661.271582069905,
            30792.92435281096
          ],
          [
            26251.235254161526,
            27390.328313754686,
            28527.04003199235,
            29661.271582069905,
            30792.92435281096
          ],
          [
            26251.235254161526,
            27390.328313754686,
            28527.04003199235,
            29661.271582069905,
            30792.92435281096
          ]
        ],
        "uarear": [
          [
            6.413528696759567e-10,
            6.146806591704998e-10,
            5.901875919798776e-10,
            5.676191263820463e-10,
            5.467588875253487e-10
          ],
          [
            6.413528696759567e-10,
            6.146806591704998e-10,
            5.901875919798776e-10,
            5.676191263820463e-10,
            5.467588875253487e-10
          ],
          [
            0.0,
            6.146806591704998e-10,
            5.901875919798776e-10,
            5.676191263820463e-10,
            5.467588875253487e-10
          ]
        ],
        "aiX": [
          [
            0.8864531679460242,
            0.7920360339173104,
            0.807975874813243,
            0.8161739185816995,
            0.818276455896633
          ],
          [
            0.884710569171224,
            0.792417890594855,
            0.8040639208765694,
            0.8008913591619593,
            0.8023734606810674
          ],
          [
            0.0,
            0.7952702243150249,
            0.7943881648835278,
            0.7808389888955862,
            0.7825835128040644
          ]
        ],
        "uocn": [
          [
            1.5095414346433244e-05,
            6.500557676421566e-05,
            0.00017156944421030067,
            0.00019122897277580836,
            6.226520938609078e-05
          ],
          [
            9.730446763569489e-05,
            0.00032372343466488426,
            0.000842152860071574,
            0.001070167236329188,
            0.0008075879705700866
          ],
          [
            0.0,
            0.000614589680765085,
            0.0018998226294380017,
            0.002449797058143214,
            0.0019033418296612165
          ]
        ],
        "vocn": [
          [
            -0.0009747150766391618,
            -0.0015312496376901155,
            -0.0027891522838043984,
            -0.003802366310362058,
            -0.004377991534921086
          ],
          [
            -0.001491539308335632,
            -0.002654136562111576,
            -0.005233485736035472,
            -0.007537448740724852,
            -0.00921139918755527
          ],
          [
            0.0,
            -0.0028139338480417313,
            -0.005664466987659718,
            -0.008549661175079918,
            -0.011211365439016527
          ]
        ],
        "strairx": [
          [
            -0.00018683579389471632,
            6.704423497010226e-05,
            4.915095853737903e-05,
            -0.00013569034034786835,
            -0.0009338767170775473
          ],
          [
            -0.00021461752005343349,
            8.889183931379529e-05,
            8.51990499468615e-05,
            -4.931211811503161e-05,
            -0.0006976263810375028
          ],
          [
            0.0,
            5.6386396278797305e-05,
            8.776967624863727e-05,
            -1.428349655319178e-05,
            -0.0005648326720249651
          ]
        ],
        "strairy": [
          [
            0.0015273110946489813,
            0.0004777598233405523,
            0.0001209055994243233,
            -2.8669039439198745e-07,
            -0.00014597211421503513
          ],
          [
            0.0010751408101783188,
            0.0003005908636309238,
            6.367068929654187e-05,
            -2.8274637571842195e-05,
            -0.00018270673984798288
          ],
          [
            0.0,
            0.0001274613388872224,
            9.400701051004598e-06,
            -5.513990683208914e-05,
            -0.00021242455062743683
          ]
        ],
        "fcor": [
          [
            -0.00014259400177901073,
            -0.0001423023913591834,
            -0.00014199840903327115,
            -0.00014168208122978837,
            -0.000141353435450577
          ],
          [
            -0.00014259400177901073,
            -0.0001423023913591834,
            -0.00014199840903327115,
            -0.00014168208122978837,
            -0.000141353435450577
          ],
          [
            -0.00014,
            -0.0001423023913591834,
            -0.00014199840903327115,
            -0.00014168208122978835,
            -0.000141353435450577
          ]
        ],
        "hemis": [
          [
            -1.0,
            -1.0,
            -1.0,
            -1.0,
            -1.0
          ],
          [
            -1.0,
            -1.0,
            -1.0,
            -1.0,
            -1.0
          ],
          [
            -1.0,
            -1.0,
            -1.0,
            -1.0,
            -1.0
          ]
        ]
      },
      "assertions": [
        {
          "variable": "stressp",
          "time": 30.0,
          "expected": -13.25839407424717,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 1
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.0139
          }
        },
        {
          "variable": "stressm",
          "time": 30.0,
          "expected": -14.753206568999625,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 1
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00919
          }
        },
        {
          "variable": "stress12",
          "time": 30.0,
          "expected": 6.532293332203511,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 1
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00183
          }
        },
        {
          "variable": "stressp",
          "time": 30.0,
          "expected": -93.99499316359831,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 2
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.0361
          }
        },
        {
          "variable": "stressm",
          "time": 30.0,
          "expected": 0.8836611596193767,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 2
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.032
          }
        },
        {
          "variable": "stress12",
          "time": 30.0,
          "expected": 14.3764365142109,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 2
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00391
          }
        },
        {
          "variable": "stressp",
          "time": 30.0,
          "expected": -76.58599659332943,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 3
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.0822
          }
        },
        {
          "variable": "stressm",
          "time": 30.0,
          "expected": 2.3264816763526994,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 3
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00595
          }
        },
        {
          "variable": "stress12",
          "time": 30.0,
          "expected": -15.964042671993306,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 3
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00422
          }
        },
        {
          "variable": "stressp",
          "time": 30.0,
          "expected": -18.801873734472693,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 4
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.0406
          }
        },
        {
          "variable": "stressm",
          "time": 30.0,
          "expected": -11.983931343970237,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 4
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00926
          }
        },
        {
          "variable": "stress12",
          "time": 30.0,
          "expected": -9.741359798738632,
          "coords": {
            "i": 2,
            "j": 2,
            "corner": 4
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00836
          }
        },
        {
          "variable": "stressp",
          "time": 30.0,
          "expected": -13.634720320660476,
          "coords": {
            "i": 2,
            "j": 3,
            "corner": 1
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.000674
          }
        },
        {
          "variable": "stressm",
          "time": 30.0,
          "expected": -7.591696182525615,
          "coords": {
            "i": 2,
            "j": 3,
            "corner": 1
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00989
          }
        },
        {
          "variable": "stress12",
          "time": 30.0,
          "expected": 12.442043894536214,
          "coords": {
            "i": 2,
            "j": 3,
            "corner": 1
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00145
          }
        },
        {
          "variable": "stressp",
          "time": 30.0,
          "expected": -13.075287204281242,
          "coords": {
            "i": 2,
            "j": 3,
            "corner": 2
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.012
          }
        },
        {
          "variable": "stressm",
          "time": 30.0,
          "expected": -6.356570148634379,
          "coords": {
            "i": 2,
            "j": 3,
            "corner": 2
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00315
          }
        },
        {
          "variable": "stress12",
          "time": 30.0,
          "expected": 12.357581825874139,
          "coords": {
            "i": 2,
            "j": 3,
            "corner": 2
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00489
          }
        },
        {
          "variable": "stressp",
          "time": 30.0,
          "expected": -25.738676945179137,
          "coords": {
            "i": 2,
            "j": 3,
            "corner": 3
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.0271
          }
        },
        {
          "variable": "stressm",
          "time": 30.0,
          "expected": -22.29163082646642,
          "coords": {
            "i": 2,
            "j": 3,
            "corner": 3
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00329
          }
        },
        {
          "variable": "stress12",
          "time": 30.0,
          "expected": 13.214527581804973,
          "coords": {
            "i": 2,
            "j": 3,
            "corner": 3
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00954
          }
        },
        {
          "variable": "stressp",
          "time": 30.0,
          "expected": -25.26940294402823,
          "coords": {
            "i": 2,
            "j": 3,
            "corner": 4
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.038
          }
        },
        {
          "variable": "stressm",
          "time": 30.0,
          "expected": -21.250145573996846,
          "coords": {
            "i": 2,
            "j": 3,
            "corner": 4
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00139
          }
        },
        {
          "variable": "stress12",
          "time": 30.0,
          "expected": 13.322403936949604,
          "coords": {
            "i": 2,
            "j": 3,
            "corner": 4
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.0157
          }
        },
        {
          "variable": "stressp",
          "time": 30.0,
          "expected": -15.997460940770086,
          "coords": {
            "i": 2,
            "j": 4,
            "corner": 1
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.031
          }
        },
        {
          "variable": "stressm",
          "time": 30.0,
          "expected": -17.33696787537949,
          "coords": {
            "i": 2,
            "j": 4,
            "corner": 1
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.0498
          }
        },
        {
          "variable": "stress12",
          "time": 30.0,
          "expected": 12.892577334438375,
          "coords": {
            "i": 2,
            "j": 4,
            "corner": 1
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00155
          }
        },
        {
          "variable": "stressp",
          "time": 30.0,
          "expected": -15.939582282599225,
          "coords": {
            "i": 2,
            "j": 4,
            "corner": 2
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.0346
          }
        },
        {
          "variable": "stressm",
          "time": 30.0,
          "expected": -18.824815608717927,
          "coords": {
            "i": 2,
            "j": 4,
            "corner": 2
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.0455
          }
        },
        {
          "variable": "stress12",
          "time": 30.0,
          "expected": 12.34850979767356,
          "coords": {
            "i": 2,
            "j": 4,
            "corner": 2
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00105
          }
        },
        {
          "variable": "stressp",
          "time": 30.0,
          "expected": -17.738863382608756,
          "coords": {
            "i": 2,
            "j": 4,
            "corner": 3
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00323
          }
        },
        {
          "variable": "stressm",
          "time": 30.0,
          "expected": -15.695524047615297,
          "coords": {
            "i": 2,
            "j": 4,
            "corner": 3
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00889
          }
        },
        {
          "variable": "stress12",
          "time": 30.0,
          "expected": 14.596165698782647,
          "coords": {
            "i": 2,
            "j": 4,
            "corner": 3
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00145
          }
        },
        {
          "variable": "stressp",
          "time": 30.0,
          "expected": -18.037988292852614,
          "coords": {
            "i": 2,
            "j": 4,
            "corner": 4
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00349
          }
        },
        {
          "variable": "stressm",
          "time": 30.0,
          "expected": -13.69174425879117,
          "coords": {
            "i": 2,
            "j": 4,
            "corner": 4
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00821
          }
        },
        {
          "variable": "stress12",
          "time": 30.0,
          "expected": 15.226545025440286,
          "coords": {
            "i": 2,
            "j": 4,
            "corner": 4
          },
          "tolerance": {
            "rel": 0.0,
            "abs": 0.00411
          }
        }
      ]
    }
  ]
}
```

</details>
