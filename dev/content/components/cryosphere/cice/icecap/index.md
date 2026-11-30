---
title: "IceCap"
slug: "icecap"
domains: ["cryosphere"]
component_types: ["model"]
subdomains: ["cice"]
domain: "cryosphere"
subdomain: "cice"
component_type: "model"
esm_version: "2.0.0"
esm_path: "components/cryosphere/cice/cice_coupling.esm"
reference: "Hunke, E. C., Allard, R., Bailey, D. A., Blain, P., Craig, A., Dupont, F., ... & Roberts, A. F. (2023). CICE-Consortium Icepack v1.2.4 and CICE v6.3.22: documentation and user's guide. Los Alamos National Laboratory (LA-UR-23-31851)."
description: "CICE cap-boundary component (stage 2 of the EqESM project): the med<->ice field conversions and the export aggregation of ice_import_export.F90 (cesm3_cice6_6_3_22, cicecore/drivers/nuopc/cmeps/) as algebraic equations, per the stage1/boundaries.md 1.3 boundary table. Imports (med -> ice), exactly ice_import (F90:414-700): the ocean state So_t -> sst, So_s -> sss, So_u/So_v -> uocn/vocn, So_dhdx/So_dhdy -> ss_tltx/ss_tlty (F90:477-482, 610-624); the atmosphere state Sa_z -> zlvl, Sa_tbot -> Tair, Sa_shum -> Qa, Sa_u/Sa_v -> uatm/vatm (F90:487-501, 606-608); the potential-temperature branch Sa_ptem -> potT and Sa_dens -> rhoa when both are present, else the Sa_pbot branch potT = Tair*(100000/pbot)^0.286 and rhoa = pbot/(287.058*(1+0.608*Qa)*Tair) with the Fortran's zero/1.2 fallbacks (F90:503-515, 655-681); the flux imports Fioo_q -> frzmlt, Faxa_swvdr/swndr/swvdf/swndf -> swvdr/swidr/swvdf/swidf, Faxa_lwdn -> flw, Faxa_rain -> frain, Faxa_snow -> fsnow, each multiplied by med2mod_areacor (F90:529-575; frain stays kg/m2/s - the melt-pond volume change divides the water equivalent by rhofresh inside the pond law, icepack_meltpond_lvl.F90:158-160, and the ocean rain drain adds frain*aice, icepack_therm_itd.F90:2179). Exports (ice -> med), exactly ice_export (F90:1030-1317) and the merge_fluxes aggregation of icepack_flux.F90:180-260: the ice-fraction scaling ailohi = min(aice, 1) (F90:949) and the state fields Si_ifrac, Si_t = Tffresh + sum_n(Tsfc*aicen)/ailohi (F90:950-951; the trcr(:,nt_Tsfc) aggregate of icepack_aggregate), the merge_fluxes aggregations that scale_fluxes divides by the ice area aice (ice_flux.F90:1565-1592, so the coupled fields are per unit ice area) include Si_avsdr/anidr/avsdf/anidf = [sum_n(albedo*aicen)]/aice (the coupling_prep albedo aggregation, CICE_RunMod.F90:549-582; direct = diffuse under the ccsm3 shortwave scheme, icepack_shortwave.F90:568-572), Si_vice = sum_n vicen, Si_vsno = sum_n vsnon, Si_snowh = vsno/ailohi for ailohi > 0 (F90:1121-1129); the air-ice fluxes Faii_taux/tauy = strairxT/strairyT (the T-point atmo stress of the constant boundary-layer scheme, F90:962-964), Faii_lat/sen = [sum_n(flatn/fsensn*aicen)]/aice (icepack_flux.F90:204-206), Faii_lwup = [sum_n((flwoutn-(1-emissivity)*flw)*aicen)]/aice with the outgoing-longwave fix -stefan_boltzmann*(Tf+Tffresh)^4/ailohi where flwout > -puny (F90:213-215, 1149-1164), Faii_evap = [sum_n(evapn*aicen)]/aice, Faii_swnet = [sum_n(swabs*aicen)]/aice; and the ice-ocean fluxes Fioi_swpen = [sum_n(fswthru*aicen)]/aice (F90:247), Fioi_melth = [sum_n(fhocnn*aicen)]/aice, Fioi_meltw = [sum_n(freshn*aicen)]/aice, Fioi_salt = [sum_n(fsaltn*aicen)]/aice, Fioi_taux/tauy = -strocnxT/strocnyT (F90:966-968, the sign flip of the ice-into-ocean stress convention). All Faii_*/Fioi_* exports carry mod2med_areacor (state_setexport areacor, F90:1051-1317); the Si_* state exports do not. The wave (Si_thick, Si_floediam), aerosol (Fioi_bcpho/bcphi, Fioi_flxdst), isotope (Fioi_meltw_wiso, Faii_evap_wiso, Si_qref_wiso), and per-band penetration (Fioi_swpen_vdr/vdf/idr/idf) exports are deferred and carried as zero parameters; the reference-height exports Si_u10/Si_tref/Si_qref come from the transcribed similarity scheme (atmo_boundary_layer, icepack_atmo.F90:52-389): the atmbndy = 'default' similarity solve under the D-class natmiter = 5 and atmiter_conv = 0 (the do-while of F90:269 always runs 5 updates; unrolled here) with highfreq = .true. relative wind, and the merge_fluxes aicen_init weighting (icepack_flux.F90:180-260) divided by the post-thermo ice area in scale_fluxes (ice_flux.F90:1565-1592), so Si_tref = sum_n(Trefn*aicen_init)/sum_n(aicen) and likewise for Si_qref and Si_u10. The Rothrock ice strength (icepack_mechred.F90:1660-1712, kstrength = 1) is carried here as an algebraic probe of the dynamics physics, and the dynamics pointwise laws (the EVP stress maps, the strain invariant, the viscosities/replacement pressure, and the stepu ocean-ice stress) are carried here as dump-pinned probes as well, since the dynamics skeleton tests cannot compile on the single-cell geometry; the D-class ridge settings are krdg_partic = 1, krdg_redist = 1, mu_rdg = 4. The POP-grid rotation of tauxa/tauya/tauxo/tauyo (ANGLET, F90:962-968) and the tmask ocean-mask guards collapse to the identity on the single-cell skeleton and are documented in the descriptions. The Tf ocean freezing temperature is the import-side shr_frz_freezetemp law (share/shr_frz_mod.F90.in:94-105, the Assur-1958 liquidus clamped to >= -2 C; bugs.md #6) via the shared sea_freezing_temperature template. The tests block pins the imports, the freezing-temperature law, and the export aggregation (including the scale_fluxes /aice division) against the stage-1 dumps (stage1/dumps/cice/); see the test descriptions and README.md. Reference: stage1/cesm/components/cice/src/cicecore/drivers/nuopc/cmeps/ice_import_export.F90."
tags: ["cryosphere", "cice", "model", "sea-ice", "coupler", "cmeps", "unit-conversion", "cesm"]
---

## Description

CICE cap-boundary component (stage 2 of the EqESM project): the med\<-\>ice field conversions and the export aggregation of ice\_import\_export.F90 (cesm3\_cice6\_6\_3\_22, cicecore/drivers/nuopc/cmeps/) as algebraic equations, per the stage1/boundaries.md 1.3 boundary table. Imports (med -\> ice), exactly ice\_import (F90:414-700): the ocean state So\_t -\> sst, So\_s -\> sss, So\_u/So\_v -\> uocn/vocn, So\_dhdx/So\_dhdy -\> ss\_tltx/ss\_tlty (F90:477-482, 610-624); the atmosphere state Sa\_z -\> zlvl, Sa\_tbot -\> Tair, Sa\_shum -\> Qa, Sa\_u/Sa\_v -\> uatm/vatm (F90:487-501, 606-608); the potential-temperature branch Sa\_ptem -\> potT and Sa\_dens -\> rhoa when both are present, else the Sa\_pbot branch potT = Tair\*(100000/pbot)^0.286 and rhoa = pbot/(287.058\*(1+0.608\*Qa)\*Tair) with the Fortran's zero/1.2 fallbacks (F90:503-515, 655-681); the flux imports Fioo\_q -\> frzmlt, Faxa\_swvdr/swndr/swvdf/swndf -\> swvdr/swidr/swvdf/swidf, Faxa\_lwdn -\> flw, Faxa\_rain -\> frain, Faxa\_snow -\> fsnow, each multiplied by med2mod\_areacor (F90:529-575; frain stays kg/m2/s - the melt-pond volume change divides the water equivalent by rhofresh inside the pond law, icepack\_meltpond\_lvl.F90:158-160, and the ocean rain drain adds frain\*aice, icepack\_therm\_itd.F90:2179). Exports (ice -\> med), exactly ice\_export (F90:1030-1317) and the merge\_fluxes aggregation of icepack\_flux.F90:180-260: the ice-fraction scaling ailohi = min(aice, 1) (F90:949) and the state fields Si\_ifrac, Si\_t = Tffresh + sum\_n(Tsfc\*aicen)/ailohi (F90:950-951; the trcr(:,nt\_Tsfc) aggregate of icepack\_aggregate), the merge\_fluxes aggregations that scale\_fluxes divides by the ice area aice (ice\_flux.F90:1565-1592, so the coupled fields are per unit ice area) include Si\_avsdr/anidr/avsdf/anidf = \[sum\_n(albedo\*aicen)\]/aice (the coupling\_prep albedo aggregation, CICE\_RunMod.F90:549-582; direct = diffuse under the ccsm3 shortwave scheme, icepack\_shortwave.F90:568-572), Si\_vice = sum\_n vicen, Si\_vsno = sum\_n vsnon, Si\_snowh = vsno/ailohi for ailohi \> 0 (F90:1121-1129); the air-ice fluxes Faii\_taux/tauy = strairxT/strairyT (the T-point atmo stress of the constant boundary-layer scheme, F90:962-964), Faii\_lat/sen = \[sum\_n(flatn/fsensn\*aicen)\]/aice (icepack\_flux.F90:204-206), Faii\_lwup = \[sum\_n((flwoutn-(1-emissivity)\*flw)\*aicen)\]/aice with the outgoing-longwave fix -stefan\_boltzmann\*(Tf+Tffresh)^4/ailohi where flwout \> -puny (F90:213-215, 1149-1164), Faii\_evap = \[sum\_n(evapn\*aicen)\]/aice, Faii\_swnet = \[sum\_n(swabs\*aicen)\]/aice; and the ice-ocean fluxes Fioi\_swpen = \[sum\_n(fswthru\*aicen)\]/aice (F90:247), Fioi\_melth = \[sum\_n(fhocnn\*aicen)\]/aice, Fioi\_meltw = \[sum\_n(freshn\*aicen)\]/aice, Fioi\_salt = \[sum\_n(fsaltn\*aicen)\]/aice, Fioi\_taux/tauy = -strocnxT/strocnyT (F90:966-968, the sign flip of the ice-into-ocean stress convention). All Faii\_\*/Fioi\_\* exports carry mod2med\_areacor (state\_setexport areacor, F90:1051-1317); the Si\_\* state exports do not. The wave (Si\_thick, Si\_floediam), aerosol (Fioi\_bcpho/bcphi, Fioi\_flxdst), isotope (Fioi\_meltw\_wiso, Faii\_evap\_wiso, Si\_qref\_wiso), and per-band penetration (Fioi\_swpen\_vdr/vdf/idr/idf) exports are deferred and carried as zero parameters; the reference-height exports Si\_u10/Si\_tref/Si\_qref come from the transcribed similarity scheme (atmo\_boundary\_layer, icepack\_atmo.F90:52-389): the atmbndy = 'default' similarity solve under the D-class natmiter = 5 and atmiter\_conv = 0 (the do-while of F90:269 always runs 5 updates; unrolled here) with highfreq = .true. relative wind, and the merge\_fluxes aicen\_init weighting (icepack\_flux.F90:180-260) divided by the post-thermo ice area in scale\_fluxes (ice\_flux.F90:1565-1592), so Si\_tref = sum\_n(Trefn\*aicen\_init)/sum\_n(aicen) and likewise for Si\_qref and Si\_u10. The Rothrock ice strength (icepack\_mechred.F90:1660-1712, kstrength = 1) is carried here as an algebraic probe of the dynamics physics, and the dynamics pointwise laws (the EVP stress maps, the strain invariant, the viscosities/replacement pressure, and the stepu ocean-ice stress) are carried here as dump-pinned probes as well, since the dynamics skeleton tests cannot compile on the single-cell geometry; the D-class ridge settings are krdg\_partic = 1, krdg\_redist = 1, mu\_rdg = 4. The POP-grid rotation of tauxa/tauya/tauxo/tauyo (ANGLET, F90:962-968) and the tmask ocean-mask guards collapse to the identity on the single-cell skeleton and are documented in the descriptions. The Tf ocean freezing temperature is the import-side shr\_frz\_freezetemp law (share/shr\_frz\_mod.F90.in:94-105, the Assur-1958 liquidus clamped to \>= -2 C; bugs.md #6) via the shared sea\_freezing\_temperature template. The tests block pins the imports, the freezing-temperature law, and the export aggregation (including the scale\_fluxes /aice division) against the stage-1 dumps (stage1/dumps/cice/); see the test descriptions and README.md. Reference: stage1/cesm/components/cice/src/cicecore/drivers/nuopc/cmeps/ice\_import\_export.F90.

## Reference

- Hunke, E. C., Allard, R., Bailey, D. A., Blain, P., Craig, A., Dupont, F., ... & Roberts, A. F. (2023). CICE-Consortium Icepack v1.2.4 and CICE v6.3.22: documentation and user's guide. Los Alamos National Laboratory (LA-UR-23-31851).
- CESM (Community Earth System Model), ESCOMP/CESM: CICE sea-ice source (cesm3_cice6_6_3_22) - ice_import_export.F90, icepack_flux.F90, icepack_atmo.F90, icepack_mechred.F90, ice_flux.F90 - the reference implementation these components are transcribed from.
- EarthSciModels - the authoritative .esm corpus this component lives in.

## Parameters

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `Sa_z` | `m` | `10.0` | atmosphere reference height of the lowest model level (CMEPS Sa\_z, m), \[m\] |
| `Sa_tbot` | `K` | `271.0` | air temperature at the lowest model level (CMEPS Sa\_tbot), \[K\] |
| `Sa_shum` | `kg/kg` | `0.002` | air specific humidity at the lowest model level (CMEPS Sa\_shum), \[kg/kg\] |
| `Sa_ptem` | `K` | `271.0` | air potential temperature (CMEPS Sa\_ptem), \[K\] |
| `Sa_dens` | `kg/m^3` | `1.2` | air density (CMEPS Sa\_dens), \[kg/m3\] |
| `Sa_pbot` | `Pa` | `100000.0` | air pressure at the lowest model level (CMEPS Sa\_pbot), \[Pa\] |
| `Sa_u` | `m/s` | `0.0` | x wind velocity at zlvl (CMEPS Sa\_u), \[m/s\] |
| `Sa_v` | `m/s` | `0.0` | y wind velocity at zlvl (CMEPS Sa\_v), \[m/s\] |
| `So_t` | `degC` | `-1.8` | sea surface temperature (CMEPS So\_t, degC), \[C\] |
| `So_s` | `ppt` | `34.0` | sea surface salinity (CMEPS So\_s), \[ppt\] |
| `So_u` | `m/s` | `0.0` | ocean surface current, x (CMEPS So\_u), \[m/s\] |
| `So_v` | `m/s` | `0.0` | ocean surface current, y (CMEPS So\_v), \[m/s\] |
| `So_dhdx` | `1` | `0.0` | x sea-surface slope (CMEPS So\_dhdx), \[-\] |
| `So_dhdy` | `1` | `0.0` | y sea-surface slope (CMEPS So\_dhdy), \[-\] |
| `Fioo_q` | `W/m^2` | `0.0` | ocean-to-ice heat flux (CMEPS Fioo\_q, the SOM freezing-melting flux), \[W/m2\] |
| `Faxa_swvdr` | `W/m^2` | `0.0` | downward shortwave, visible, direct (CMEPS Faxa\_swvdr), \[W/m2\] |
| `Faxa_swndr` | `W/m^2` | `0.0` | downward shortwave, near-IR, direct (CMEPS Faxa\_swndr), \[W/m2\] |
| `Faxa_swvdf` | `W/m^2` | `0.0` | downward shortwave, visible, diffuse (CMEPS Faxa\_swvdf), \[W/m2\] |
| `Faxa_swndf` | `W/m^2` | `0.0` | downward shortwave, near-IR, diffuse (CMEPS Faxa\_swndf), \[W/m2\] |
| `Faxa_lwdn` | `W/m^2` | `200.0` | downward longwave radiation (CMEPS Faxa\_lwdn), \[W/m2\] |
| `Faxa_rain` | `kg/m^2/s` | `0.0` | rainfall rate (CMEPS Faxa\_rain, kg/m2/s = mm/s of water), \[kg/m2/s\] |
| `Faxa_snow` | `kg/m^2/s` | `0.0` | snowfall rate (CMEPS Faxa\_snow, kg/m2/s = mm/s of water), \[kg/m2/s\] |
| `Sa_ptem_dens_present` | `1` | `1.0` | 1 when the mediator sends Sa\_ptem and Sa\_dens (the primary potT/rhoa branch of ice\_import\_export.F90:503-515); 0/1 stands in for the Fortran state field check, \[-\] |
| `Sa_pbot_present` | `1` | `0.0` | 1 when the mediator sends Sa\_pbot instead (the potT/rhoa fallback branch, F90:515-527, 658-681); 0/1 stands in for the state field check, \[-\] |
| `med2mod_areacor` | `1` | `1.0` | mediator-to-model area correction factor applied to the imported flux fields (state\_getimport areacor, ice\_import\_export.F90:529-575), \~1 on the ice mesh, \[-\] |
| `mod2med_areacor` | `1` | `1.0` | model-to-mediator area correction factor applied to the exported flux fields (state\_setexport areacor, F90:1051-1317), \~1 on the ice mesh, \[-\] |
| `Tsfc` | `degC` | `0.0` | per-category ice/snow surface temperature (wired from the thermodynamics component; the aggregate trcr(:,nt\_Tsfc) of icepack\_aggregate weights it by aicen), \[C\] |
| `aicen` | `1` | `0.0` | per-category ice area fraction (wired from the transport component), \[-\] |
| `vicen` | `m` | `0.0` | per-category ice volume per unit grid-cell area (wired from the transport component), \[m\] |
| `aicen_init` | `1` | `0.0` | per-category ice area fraction at the start of the timestep (the Fortran aicen\_init of ice\_step\_mod.F90:395-450, saved before the thermodynamics; the merge\_fluxes call of icepack\_therm\_vertical.F90:3169 passes aicen\_init to weight the per-category reference-height fluxes, icepack\_flux.F90:180-260), \[-\] |
| `aice0` | `1` | `0.0` | open-water area fraction (ice\_state%aice0; the aice0 input of the ridge distribution Gsum(0), icepack\_mechred.F90:851-855), \[-\] |
| `vsnon` | `m` | `0.0` | per-category snow volume per unit grid-cell area (wired from the transport component), \[m\] |
| `alvdrn` | `1` | `0.0` | per-category visible-direct albedo (wired from the thermodynamics component), \[-\] |
| `alidrn` | `1` | `0.0` | per-category near-IR-direct albedo, \[-\] |
| `alvdfn` | `1` | `0.0` | per-category visible-diffuse albedo, \[-\] |
| `alidfn` | `1` | `0.0` | per-category near-IR-diffuse albedo, \[-\] |
| `fsensn` | `W/m^2` | `0.0` | per-category sensible heat flux (wired from the thermodynamics component), \[W/m2\] |
| `flatn` | `W/m^2` | `0.0` | per-category latent heat flux, \[W/m2\] |
| `swabs` | `W/m^2` | `0.0` | per-category total shortwave absorbed at the surface, \[W/m2\] |
| `flwoutn` | `W/m^2` | `0.0` | per-category outgoing longwave flux, \[W/m2\] |
| `Tsfcn` | `degC` | `0.0` | per-category ice/snow surface temperature at the start of the timestep (the Fortran Tsfc of the atmosphere call, icepack\_atmo.F90:234; the same trcr(:,nt\_Tsfc) field as Tsfc but read before the thermodynamics update, wired from the thermodynamics component), \[C\] |
| `evapn` | `kg/m^2/s` | `0.0` | per-category sublimation/condensation water flux, \[kg/m2/s\] |
| `fhocnn` | `W/m^2` | `0.0` | per-category net heat flux to the ocean, \[W/m2\] |
| `freshn` | `kg/m^2/s` | `0.0` | per-category fresh-water flux to the ocean, \[kg/m2/s\] |
| `fsaltn` | `kg/m^2/s` | `0.0` | per-category salt flux to the ocean, \[kg/m2/s\] |
| `strairxT` | `N/m^2` | `0.0` | T-point x air-ice stress (wired from the assembly Control model, the atmo\_boundary\_const stress of icepack\_atmo.F90:460-464 aggregated by aicen in merge\_fluxes, icepack\_flux.F90:187-189, and divided by aice in scale\_fluxes, ice\_flux.F90:1568), \[N/m2\] |
| `uvelT` | `m/s` | `0.0` | x ice velocity at T points (the uvelT\_icep reconstruction of ice\_step\_mod.F90:114-128, the uarea-weighted average of the U-point uvel used by the atmosphere calculation, icepack\_atmo.F90:206; wired from the dynamics component), \[m/s\] |
| `vvelT` | `m/s` | `0.0` | y ice velocity at T points (the vvelT\_icep reconstruction of ice\_step\_mod.F90:114-128, icepack\_atmo.F90:207), \[m/s\] |
| `strairyT` | `N/m^2` | `0.0` | T-point y air-ice stress (merge\_fluxes, icepack\_flux.F90:187-189; scale\_fluxes, ice\_flux.F90:1569), \[N/m2\] |
| `strocnxT` | `N/m^2` | `0.0` | x ice-ocean stress at T points for the export sign flip (wired from the dynamics component's full ocean stress taux, dyn\_finish, ice\_dyn\_shared.F90:1345-1348; see Fioi\_taux), \[N/m2\] |
| `strocnyT` | `N/m^2` | `0.0` | y ice-ocean stress at T points (wired from the dynamics component's tauy), \[N/m2\] |
| `Si_imask` | `1` | `0.0` | ocean mask sent to the mediator: Si\_imask = ocn\_gridcell\_frac on the meshnc grid, else nint(hm) (F90:1047-1070); a grid field, deferred on the single-cell skeleton, \[-\] |
| `Si_thick` | `m` | `0.0` | floe thickness to the wave component (F90:1136-1141, floethick = vice/aice for aice \> puny): the flds\_wave coupling is deferred, \[m\] |
| `Si_floediam` | `m` | `0.0` | floe diameter to the wave component (F90:1143-1161): the flds\_wave coupling is deferred, \[m\] |
| `Fioi_swpen_vdr` | `W/m^2` | `0.0` | per-band shortwave through the ice, visible direct (F90:1193-1198): the per-band fswthru\_\* fields are not carried by the stage-2 thermodynamics skeleton, deferred, \[W/m2\] |
| `Fioi_swpen_vdf` | `W/m^2` | `0.0` | per-band shortwave through the ice, visible diffuse (F90:1199-1204), deferred, \[W/m2\] |
| `Fioi_swpen_idr` | `W/m^2` | `0.0` | per-band shortwave through the ice, near-IR direct (F90:1205-1210), deferred, \[W/m2\] |
| `Fioi_swpen_idf` | `W/m^2` | `0.0` | per-band shortwave through the ice, near-IR diffuse (F90:1211-1216), deferred, \[W/m2\] |
| `Fioi_bcpho` | `kg/m^2/s` | `0.0` | hydrophobic black-carbon flux to the ocean (F90:1272-1277): aerosol coupling (Faxa\_bcph/Faxa\_dstwet/Faxa\_dstdry imports, F90:684-731) is deferred, \[kg/m2/s\] |
| `Fioi_bcphi` | `kg/m^2/s` | `0.0` | hydrophilic black-carbon flux to the ocean (F90:1278-1283), deferred, \[kg/m2/s\] |
| `Fioi_flxdst` | `kg/m^2/s` | `0.0` | dust flux to the ocean (F90:1284-1289), deferred, \[kg/m2/s\] |
| `Fioi_meltw_wiso` | `kg/m^2/s` | `0.0` | water-isotope melt-water flux (F90:1294-1304): isotope tracers are off, deferred, \[kg/m2/s\] |
| `Faii_evap_wiso` | `kg/m^2/s` | `0.0` | water-isotope evaporative flux (F90:1306-1316), deferred, \[kg/m2/s\] |
| `Si_qref_wiso` | `kg/kg` | `0.0` | water-isotope reference humidity (F90:1317-1321), deferred, \[kg/kg\] |
| `fswthrun` | `W/m^2` | `0.0` | per-category shortwave transmitted through the ice into the ocean (the Fortran fswthrun, wired from the thermodynamics component), \[W/m2\] |
| `evp_divu` | `m^2/s` | `0.0` | area-weighted strain-rate divergence at the U corner (dump column divu of cice\_evp\_stress.csv; strain\_rates, ice\_dyn\_shared.F90:2094-2105 - the B-grid corner strain rates enter the stress law as strain rate x area), \[m2/s\] |
| `evp_tension` | `m^2/s` | `0.0` | tension strain rate at the U corner (dump column tension; strain\_rates, F90:2108-2119, x area), \[m2/s\] |
| `evp_shear` | `m^2/s` | `0.0` | shearing strain rate at the U corner (dump column shear; strain\_rates, F90:2122-2133, x area), \[m2/s\] |
| `evp_strength` | `N/m` | `0.0` | ice strength P feeding the viscosities (dump column strength of cice\_evp\_stress.csv; the Rothrock strength of icepack\_ice\_strength, icepack\_mechred.F90:1660-1712, pinned separately above), \[N/m\] |
| `evp_DminTarea` | `m^2/s` | `0.0` | minimum strain-rate denominator of the cell DminTarea = deltaminEVP\*tarea (the DminArea input of visc\_replpress, ice\_dyn\_shared.F90:2467-2468; deltaminEVP at ice\_init.F90:454; dump column DminTarea), \[m2/s\] |
| `evp_oldp` | `N/m` | `0.0` | EVP sum stress stressp = sigma11 + sigma22 at the start of the subcycle (stressp\_1 of stress, ice\_dyn\_evp.F90:1584-1591; dump column oldp), \[N/m\] |
| `evp_oldm` | `N/m` | `0.0` | EVP difference stress stressm = sigma11 - sigma22 at the start of the subcycle (stressm\_1, F90:1593-1600; dump column oldm), \[N/m\] |
| `evp_old12` | `N/m` | `0.0` | EVP shear stress stress12 = sigma12 at the start of the subcycle (stress12\_1, F90:1602-1609; dump column old12), \[N/m\] |
| `evp_arlx1i` | `1` | `0.011574074074074073` | inverse elastic parameter arlx1i = 1/arlx = 1/(2\*elasticDamp\*ndte) (set\_evp\_parameters, ice\_dyn\_shared.F90:476; dump column arlx1i), \[-\] |
| `evp_revp` | `1` | `0.0` | revised-EVP flag revp = 0 for classic EVP (set\_evp\_parameters, F90:473; dump column revp), \[-\] |
| `evp_denom1` | `1` | `0.988558352402746` | classic-EVP denominator denom1 = 1/(1+arlx1i) (set\_evp\_parameters, F90:478; dump column denom1), \[-\] |
| `ocn_aiX` | `1` | `0.0` | ice concentration at the U point (the aiX argument of stepu, ice\_dyn\_shared.F90:931; dump column aiX of cice\_evp\_momentum.csv), \[-\] |
| `ocn_uold` | `m/s` | `0.0` | x ice velocity at the start of the subcycle, the uold of stepu (F90:929-930; dump column uold), \[m/s\] |
| `ocn_vold` | `m/s` | `0.0` | y ice velocity at the start of the subcycle (dump column vold), \[m/s\] |
| `ocn_uocn` | `m/s` | `0.0` | x ocean surface current at the U point (stepu input uocn, F90:931; dump column uocn), \[m/s\] |
| `ocn_vocn` | `m/s` | `0.0` | y ocean surface current at the U point (dump column vocn), \[m/s\] |
| `ocn_Cw` | `1` | `0.00536` | ocean-ice neutral drag coefficient Cdn\_ocn (dragio = 0.00536, icepack\_parameters.F90:266; dump column Cw), \[-\] |
| `ocn_TbU` | `N/m^2` | `0.0` | seabed stress factor (stepu, ice\_dyn\_shared.F90:937; zero in every traced row - no landfast grounding in the traced region), \[N/m2\] |
| `ocn_cosw` | `1` | `1.0` | cosine of the ocean-current rotation angle of the water stress (dyn\_prep2, F90:817-818; the D-class run has cosw = 1), \[-\] |
| `ocn_sinw` | `1` | `0.0` | sine of the ocean-current rotation angle (dyn\_prep2, F90:818; sinw = 0 in the D-class run), \[-\] |
| `ocn_hemis` | `1` | `1.0` | hemisphere factor sign(1,fm) of the water-stress rotation (F90:817-818); not a dump column - bound from the dumped fm of each row (unobservable in this run since sinw = 0), \[-\] |
| `ocn_u0` | `m/s` | `5e-05` | velocity floor of the seabed stress denominator (namelist u0 = 5e-5 m/s; dump column u0), \[m/s\] |

## Observed

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `zlvl` | `m` |  | atmosphere level height above the surface (import Sa\_z, ice\_import\_export.F90:487-489, 590-591), \[m\] |
| `Tair` | `K` |  | air temperature at the lowest model level (import Sa\_tbot, F90:500-501), \[K\] |
| `Qa` | `kg/kg` |  | air specific humidity at the lowest model level (import Sa\_shum, F90:505-506), \[kg/kg\] |
| `sst` | `degC` |  | sea surface temperature (import So\_t, F90:477-478, 580-581; degC internally, Tffresh added where Kelvin is needed), \[C\] |
| `sss` | `ppt` |  | sea surface salinity (import So\_s, F90:480-481, 583-584), \[ppt\] |
| `uocn` | `m/s` |  | ocean surface current, x (import So\_u, F90:605-606), \[m/s\] |
| `vocn` | `m/s` |  | ocean surface current, y (import So\_v), \[m/s\] |
| `uatm` | `m/s` |  | x wind velocity at zlvl (import Sa\_u, F90:607-608; on the T grid, rotated to the model grid by ANGLET in prepare\_forcing, ice\_forcing.F90:1800-1807 - the identity on the single-cell skeleton), \[m/s\] |
| `vatm` | `m/s` |  | y wind velocity at zlvl (import Sa\_v), \[m/s\] |
| `ss_tltx` | `1` |  | x sea-surface slope for the coupled tilt stress (import So\_dhdx, F90:608-609), \[-\] |
| `ss_tlty` | `1` |  | y sea-surface slope (import So\_dhdy), \[-\] |
| `frzmlt` | `W/m^2` |  | ocean-to-ice heat flux available for bottom melt (import Fioo\_q, the SOM 'freezing-melting' flux, F90:529-532, times med2mod\_areacor), \[W/m2\] |
| `swvdr` | `W/m^2` |  | downward shortwave, visible, direct (import Faxa\_swvdr, F90:534-537, times med2mod\_areacor), \[W/m2\] |
| `swidr` | `W/m^2` |  | downward shortwave, near-IR, direct (import Faxa\_swndr, F90:538-541), \[W/m2\] |
| `swvdf` | `W/m^2` |  | downward shortwave, visible, diffuse (import Faxa\_swvdf, F90:542-545), \[W/m2\] |
| `swidf` | `W/m^2` |  | downward shortwave, near-IR, diffuse (import Faxa\_swndf, F90:546-549), \[W/m2\] |
| `flw` | `W/m^2` |  | downward longwave radiation (import Faxa\_lwdn, F90:550-553, times med2mod\_areacor), \[W/m2\] |
| `frain` | `kg/m^2/s` |  | rainfall rate (import Faxa\_rain, ice\_import\_export.F90:556-557, times med2mod\_areacor; kg/m2/s is what the physics consumes - the melt-pond volume change divides the water equivalent by rhofresh inside the pond law, icepack\_meltpond\_lvl.F90:158-160, and the ocean rain drain adds frain\*aice directly, icepack\_therm\_itd.F90:2179), \[kg/m2/s\] |
| `fsnow` | `kg/m^2/s` |  | snowfall rate (import Faxa\_snow, F90:558-561, times med2mod\_areacor; kg/m2/s is what the thermodynamics consumes; the new-snow thickness is fsnow\*dt/rhos, icepack\_therm\_vertical.F90:1640-1650), \[kg/m2/s\] |
| `potT` | `K` |  | air potential temperature: the Sa\_ptem import when Sa\_ptem and Sa\_dens are present (F90:503-508, 655-656); else the Sa\_pbot branch potT = Tair\*(100000/pbot)^0.286 when the pressure is positive, else 0 (F90:660-668), \[K\] |
| `rhoa` | `kg/m^3` |  | air density: the Sa\_dens import when present (F90:503-508, 657); else the Sa\_pbot branch rhoa = pbot/(287.058\*(1+0.608\*Qa)\*Tair) when Tair /= 0, else 1.2 (F90:669-679), \[kg/m3\] |
| `Tf` | `degC` |  | ocean freezing temperature under tfrz\_option = 'mushy' (icepack\_sea\_freezing\_temperature, icepack\_therm\_shared.F90:404-406; the Assur-1958 liquidus of icepack\_mushy\_physics.F90:227-261), used by the Faii\_lwup fix, \[C\] |
| `aice` | `1` |  | aggregate ice concentration aice = sum\_n aicen (icepack\_aggregate; the coupling ice fraction of ice\_state%aice), \[-\] |
| `vice` | `m` |  | aggregate ice volume per unit grid-cell area vice = sum\_n vicen, \[m\] |
| `vsno` | `m` |  | aggregate snow volume per unit grid-cell area vsno = sum\_n vsnon, \[m\] |
| `ailohi` | `1` |  | ice area for the coupler scaling: ailohi = min(aice, 1) (ice\_import\_export.F90:949), \[-\] |
| `Tsrf` | `K` |  | ice surface temperature in Kelvin, the trcr(:,nt\_Tsfc) aggregate: Tsrf = Tffresh + sum\_n(Tsfc\*aicen)/ailohi (F90:950-951; icepack\_aggregate), \[K\] |
| `alvdr` | `1` |  | aggregate visible-direct albedo Si\_avsdr = \[sum\_n(alvdrn\*aicen)\]/aice, the coupling\_prep aggregation (CICE\_RunMod.F90:549-582) divided by aice in scale\_fluxes (ice\_flux.F90:1587; direct = diffuse under the ccsm3 scheme, icepack\_shortwave.F90:568-572), \[-\] |
| `alidr` | `1` |  | aggregate near-IR-direct albedo Si\_anidr = \[sum\_n(alidrn\*aicen)\]/aice (CICE\_RunMod.F90:549-582; ice\_flux.F90:1588), \[-\] |
| `alvdf` | `1` |  | aggregate visible-diffuse albedo Si\_avsdf = \[sum\_n(alvdfn\*aicen)\]/aice (CICE\_RunMod.F90:549-582; ice\_flux.F90:1589), \[-\] |
| `alidf` | `1` |  | aggregate near-IR-diffuse albedo Si\_anidf = \[sum\_n(alidfn\*aicen)\]/aice (CICE\_RunMod.F90:549-582; ice\_flux.F90:1590), \[-\] |
| `fsens` | `W/m^2` |  | aggregate sensible heat flux Faii\_sen = \[sum\_n(fsensn\*aicen)\]/aice (merge\_fluxes, icepack\_flux.F90:204; divided by aice in scale\_fluxes, ice\_flux.F90:1570), \[W/m2\] |
| `flat` | `W/m^2` |  | aggregate latent heat flux Faii\_lat = \[sum\_n(flatn\*aicen)\]/aice (icepack\_flux.F90:206; ice\_flux.F90:1571), \[W/m2\] |
| `fswabs` | `W/m^2` |  | aggregate shortwave absorbed in ice and ocean Faii\_swnet = \[sum\_n(swabs\*aicen)\]/aice (icepack\_flux.F90:210; ice\_flux.F90:1572), \[W/m2\] |
| `flwout` | `W/m^2` |  | aggregate outgoing longwave: flwout = \[sum\_n((flwoutn-(1-emissivity)\*flw)\*aicen)\]/aice (icepack\_flux.F90:213-215; emissivity = 0.95 from the D-class ice\_in forcing\_nml, so 1-emissivity = 0.05; ice\_flux.F90:1573), \[W/m2\] |
| `evap` | `kg/m^2/s` |  | aggregate evaporative water flux Faii\_evap = \[sum\_n(evapn\*aicen)\]/aice (icepack\_flux.F90:219; ice\_flux.F90:1574), \[kg/m2/s\] |
| `fhocn` | `W/m^2` |  | aggregate net heat flux to the ocean Fioi\_melth = \[sum\_n(fhocnn\*aicen)\]/aice (icepack\_flux.F90:253; ice\_flux.F90:1581), \[W/m2\] |
| `fresh` | `kg/m^2/s` |  | aggregate fresh-water flux to the ocean Fioi\_meltw = \[sum\_n(freshn\*aicen)\]/aice (icepack\_flux.F90:255; ice\_flux.F90:1579), \[kg/m2/s\] |
| `fsalt` | `kg/m^2/s` |  | aggregate salt flux to the ocean Fioi\_salt = \[sum\_n(fsaltn\*aicen)\]/aice (icepack\_flux.F90:257; ice\_flux.F90:1580), \[kg/m2/s\] |
| `Si_ifrac` | `1` |  | ice fraction sent to the mediator: Si\_ifrac = ailohi (ice\_import\_export.F90:1044-1045), \[-\] |
| `Si_t` | `K` |  | surface temperature of the ice-covered portion in Kelvin: Si\_t = Tsrf (F90:1073-1074; the state\_setexport ifrac=ailohi scaling divides by the ice fraction on the mediator side), \[K\] |
| `Si_avsdr` | `1` |  | visible-direct albedo state export Si\_avsdr = alvdr (F90:1077-1078), \[-\] |
| `Si_anidr` | `1` |  | near-IR-direct albedo state export Si\_anidr = alidr (F90:1081-1082), \[-\] |
| `Si_avsdf` | `1` |  | visible-diffuse albedo state export Si\_avsdf = alvdf (F90:1085-1086), \[-\] |
| `Si_anidf` | `1` |  | near-IR-diffuse albedo state export Si\_anidf = alidf (F90:1089-1090), \[-\] |
| `Si_vsno` | `m` |  | snow volume state export Si\_vsno = vsno (F90:1105-1106), \[m\] |
| `Si_vice` | `m` |  | ice volume state export Si\_vice = vice (F90:1109-1110), \[m\] |
| `Si_snowh` | `m` |  | snow depth over the ice-covered area: Si\_snowh = vsno/ailohi for ailohi \> 0, else 0 (F90:1121-1129), \[m\] |
| `Faii_taux` | `N/m^2` |  | zonal air-ice stress export: Faii\_taux = (strairxT/aice)\*mod2med\_areacor (the scale\_fluxes division, ice\_flux.F90:1568, and the export F90:1052-1057; the Fortran rotates the T-point stress to lat-lon with ANGLET, F90:962-964 - the identity on the single-cell skeleton), \[N/m2\] |
| `Faii_tauy` | `N/m^2` |  | meridional air-ice stress export: Faii\_tauy = (strairyT/aice)\*mod2med\_areacor (ice\_flux.F90:1569; F90:1058-1063), \[N/m2\] |
| `Faii_lat` | `W/m^2` |  | latent heat flux export Faii\_lat = flat\*mod2med\_areacor (F90:1064-1069), \[W/m2\] |
| `Faii_sen` | `W/m^2` |  | sensible heat flux export Faii\_sen = fsens\*mod2med\_areacor (F90:1070-1075), \[W/m2\] |
| `Faii_lwup` | `W/m^2` |  | outgoing longwave export Faii\_lwup = flwout\*mod2med\_areacor with the fix: where flwout \> -puny the Fortran substitutes -stefan\_boltzmann\*(Tf+Tffresh)^4/ailohi (F90:1149-1164, the aice\_init = 0 case; tmask guard dropped on the single-cell skeleton), \[W/m2\] |
| `Faii_evap` | `kg/m^2/s` |  | evaporative water flux export Faii\_evap = evap\*mod2med\_areacor (F90:1166-1171), \[kg/m2/s\] |
| `Faii_swnet` | `W/m^2` |  | shortwave absorbed in ice and ocean export Faii\_swnet = fswabs\*mod2med\_areacor (F90:1172-1177), \[W/m2\] |
| `Fioi_swpen` | `W/m^2` |  | shortwave through the ice to the ocean export Fioi\_swpen = fswthru\*mod2med\_areacor (F90:1180-1185), \[W/m2\] |
| `Fioi_melth` | `W/m^2` |  | heat flux to the ocean export Fioi\_melth = fhocn\*mod2med\_areacor (F90:1222-1227), \[W/m2\] |
| `Fioi_meltw` | `kg/m^2/s` |  | fresh-water flux to the ocean export Fioi\_meltw = fresh\*mod2med\_areacor (F90:1228-1233), \[kg/m2/s\] |
| `Fioi_salt` | `kg/m^2/s` |  | salt flux to the ocean export Fioi\_salt = fsalt\*mod2med\_areacor (F90:1234-1239), \[kg/m2/s\] |
| `Fioi_taux` | `N/m^2` |  | zonal ice-ocean stress export: Fioi\_taux = -strocnxT\*mod2med\_areacor (F90:1240-1245; the Fortran's tauxo = -strocnxT\_iavg, the T-point average of the U-point stress strocnxU/aiU of step\_dyn\_horiz, ice\_step\_mod.F90:1051-1072, rotated with ANGLET - the single-cell skeleton collapses the X2Y mapping and consumes the dynamics component's full ocean stress taux of dyn\_finish, ice\_dyn\_shared.F90:1345-1348), \[N/m2\] |
| `Fioi_tauy` | `N/m^2` |  | meridional ice-ocean stress export: Fioi\_tauy = -strocnyT\*mod2med\_areacor (F90:1246-1251), \[N/m2\] |
| `Si_u10` | `m/s` |  | 10-m atmosphere reference wind speed export (F90:1093-1094): the similarity-scheme Uref (atmo\_boundary\_layer, icepack\_atmo.F90:374-378, the highfreq relative wind) aggregated by aicen\_init in merge\_fluxes (icepack\_flux.F90:180-260) and divided by the post-thermo aice in scale\_fluxes (ice\_flux.F90:1565-1592), \[m/s\] |
| `Si_tref` | `K` |  | 2-m reference temperature export (F90:1097-1098): the similarity-scheme Tref (icepack\_atmo.F90:366-369) aggregated by aicen\_init and divided by the post-thermo aice, \[K\] |
| `Si_qref` | `kg/kg` |  | 2-m reference specific humidity export (F90:1101-1102): the similarity-scheme Qref (icepack\_atmo.F90:370-372) aggregated by aicen\_init and divided by the post-thermo aice, \[kg/kg\] |
| `ustar_0` | `m/s` |  | per-category turbulent scale velocity at the neutral first guess ustar = rdn\*vmag (icepack\_atmo.F90:258), \[m/s\] |
| `tstar_0` | `K` |  | per-category turbulent scale temperature at the neutral first guess ustar = rdn\*vmag (icepack\_atmo.F90:259), \[m/s\] |
| `qstar_0` | `kg/kg` |  | per-category turbulent scale humidity at the neutral first guess ustar = rdn\*vmag (icepack\_atmo.F90:260), \[m/s\] |
| `ustar_1` | `m/s` |  | per-category turbulent scale velocity at iteration 1 (F90:294), \[m/s\] |
| `tstar_1` | `K` |  | per-category turbulent scale temperature at iteration 1 (F90:295), \[K\] |
| `qstar_1` | `kg/kg` |  | per-category turbulent scale humidity at iteration 1 (F90:296), \[kg/kg\] |
| `hol_1` | `1` |  | per-category stability parameter at iteration 1 (compute\_stability\_parameter, icepack\_atmo.F90:985-989), \[-\] |
| `stable_1` | `1` |  | per-category unit stability step at iteration 1 (F90:1015), \[-\] |
| `psimh_1` | `1` |  | per-category momentum stability function at iteration 1 (F90:1030), \[-\] |
| `psixh_1` | `1` |  | per-category scalar stability function at iteration 1, \[-\] |
| `rd_1` | `1` |  | per-category momentum transfer coefficient at iteration 1 (F90:289), \[-\] |
| `rh_1` | `1` |  | per-category heat transfer coefficient at iteration 1 (F90:290), \[-\] |
| `re_1` | `1` |  | per-category humidity transfer coefficient at iteration 1 (F90:291), \[-\] |
| `ustar_2` | `m/s` |  | per-category turbulent scale velocity at iteration 2 (F90:294), \[m/s\] |
| `tstar_2` | `K` |  | per-category turbulent scale temperature at iteration 2 (F90:295), \[K\] |
| `qstar_2` | `kg/kg` |  | per-category turbulent scale humidity at iteration 2 (F90:296), \[kg/kg\] |
| `hol_2` | `1` |  | per-category stability parameter at iteration 2 (compute\_stability\_parameter, icepack\_atmo.F90:985-989), \[-\] |
| `stable_2` | `1` |  | per-category unit stability step at iteration 2 (F90:1015), \[-\] |
| `psimh_2` | `1` |  | per-category momentum stability function at iteration 2 (F90:1030), \[-\] |
| `psixh_2` | `1` |  | per-category scalar stability function at iteration 2, \[-\] |
| `rd_2` | `1` |  | per-category momentum transfer coefficient at iteration 2 (F90:289), \[-\] |
| `rh_2` | `1` |  | per-category heat transfer coefficient at iteration 2 (F90:290), \[-\] |
| `re_2` | `1` |  | per-category humidity transfer coefficient at iteration 2 (F90:291), \[-\] |
| `ustar_3` | `m/s` |  | per-category turbulent scale velocity at iteration 3 (F90:294), \[m/s\] |
| `tstar_3` | `K` |  | per-category turbulent scale temperature at iteration 3 (F90:295), \[K\] |
| `qstar_3` | `kg/kg` |  | per-category turbulent scale humidity at iteration 3 (F90:296), \[kg/kg\] |
| `hol_3` | `1` |  | per-category stability parameter at iteration 3 (compute\_stability\_parameter, icepack\_atmo.F90:985-989), \[-\] |
| `stable_3` | `1` |  | per-category unit stability step at iteration 3 (F90:1015), \[-\] |
| `psimh_3` | `1` |  | per-category momentum stability function at iteration 3 (F90:1030), \[-\] |
| `psixh_3` | `1` |  | per-category scalar stability function at iteration 3, \[-\] |
| `rd_3` | `1` |  | per-category momentum transfer coefficient at iteration 3 (F90:289), \[-\] |
| `rh_3` | `1` |  | per-category heat transfer coefficient at iteration 3 (F90:290), \[-\] |
| `re_3` | `1` |  | per-category humidity transfer coefficient at iteration 3 (F90:291), \[-\] |
| `ustar_4` | `m/s` |  | per-category turbulent scale velocity at iteration 4 (F90:294), \[m/s\] |
| `tstar_4` | `K` |  | per-category turbulent scale temperature at iteration 4 (F90:295), \[K\] |
| `qstar_4` | `kg/kg` |  | per-category turbulent scale humidity at iteration 4 (F90:296), \[kg/kg\] |
| `hol_4` | `1` |  | per-category stability parameter at iteration 4 (compute\_stability\_parameter, icepack\_atmo.F90:985-989), \[-\] |
| `stable_4` | `1` |  | per-category unit stability step at iteration 4 (F90:1015), \[-\] |
| `psimh_4` | `1` |  | per-category momentum stability function at iteration 4 (F90:1030), \[-\] |
| `psixh_4` | `1` |  | per-category scalar stability function at iteration 4, \[-\] |
| `rd_4` | `1` |  | per-category momentum transfer coefficient at iteration 4 (F90:289), \[-\] |
| `rh_4` | `1` |  | per-category heat transfer coefficient at iteration 4 (F90:290), \[-\] |
| `re_4` | `1` |  | per-category humidity transfer coefficient at iteration 4 (F90:291), \[-\] |
| `ustar_5` | `m/s` |  | per-category turbulent scale velocity at iteration 5 (F90:294), \[m/s\] |
| `tstar_5` | `K` |  | per-category turbulent scale temperature at iteration 5 (F90:295), \[K\] |
| `qstar_5` | `kg/kg` |  | per-category turbulent scale humidity at iteration 5 (F90:296), \[kg/kg\] |
| `hol_5` | `1` |  | per-category stability parameter at iteration 5 (compute\_stability\_parameter, icepack\_atmo.F90:985-989), \[-\] |
| `stable_5` | `1` |  | per-category unit stability step at iteration 5 (F90:1015), \[-\] |
| `psimh_5` | `1` |  | per-category momentum stability function at iteration 5 (F90:1030), \[-\] |
| `psixh_5` | `1` |  | per-category scalar stability function at iteration 5, \[-\] |
| `rd_5` | `1` |  | per-category momentum transfer coefficient at iteration 5 (F90:289), \[-\] |
| `rh_5` | `1` |  | per-category heat transfer coefficient at iteration 5 (F90:290), \[-\] |
| `re_5` | `1` |  | per-category humidity transfer coefficient at iteration 5 (F90:291), \[-\] |
| `vmag_rel` | `m/s` |  | magnitude of the wind relative to the ice (atmo\_boundary\_layer, icepack\_atmo.F90:206-207), \[m/s\] |
| `vmag` | `m/s` |  | high-frequency wind-ice speed difference vmag = max(0.5, vmag\_rel) (icepack\_atmo.F90:176-180, 205-210), \[m/s\] |
| `rdn` | `1` |  | neutral drag coefficient rdn = vonkar/log(zref/iceruf) (icepack\_atmo.F90:215), \[-\] |
| `al2` | `1` |  | log(zref/zTrf) height factor of the 2-m reference diagnostics (icepack\_atmo.F90:168; zTrf = 2 m, F90:164), \[-\] |
| `alzm` | `1` |  | log(zlvl/zref) height factor at the lowest model level (icepack\_atmo.F90:241), \[-\] |
| `alzs` | `1` |  | log(zlvl/zref) height factor at the surface (alzs = alzm in the absence of the zlvs input, icepack\_atmo.F90:242-246), \[-\] |
| `thva` | `K` |  | virtual potential temperature thva = potT\*(1 + zvir\*Qa) (icepack\_atmo.F90:239), \[K\] |
| `cpvir` | `1` |  | cp\_wv/cp\_air - 1 = 0.801 (icepack\_atmo.F90:174; icepack\_parameters.F90:281-282), \[-\] |
| `TsfK` | `K` |  | per-category surface temperature in Kelvin TsfK = Tsfcn + Tffresh (icepack\_atmo.F90:234), \[K\] |
| `delt` | `K` |  | per-category potential-temperature difference delt = potT - TsfK (icepack\_atmo.F90:235), \[K\] |
| `qsat` | `kg/m^3` |  | per-category saturation humidity over ice qsat = qqqice\*exp(-TTTice/TsfK) (icepack\_atmo.F90:201-202, 236), \[kg/m3\] |
| `ssq` | `kg/kg` |  | per-category saturation surface humidity ssq = qsat/rhoa (icepack\_atmo.F90:237), \[kg/kg\] |
| `delq` | `kg/kg` |  | per-category specific-humidity difference delq = Qa - ssq (icepack\_atmo.F90:240), \[kg/kg\] |
| `cp` | `J/kg/K` |  | per-category specific heat of air at constant pressure cp = cp\_air\*(1 + cpvir\*ssq) (icepack\_atmo.F90:247), \[J/kg/K\] |
| `hols` | `1` |  | per-category stability parameter at the 2-m reference height hols = hol\*zTrf/zlvl (icepack\_atmo.F90:364), \[-\] |
| `psix2` | `1` |  | per-category 2-m scalar stability function correction (icepack\_atmo.F90:365), \[-\] |
| `Trefn` | `K` |  | per-category 2-m reference temperature (icepack\_atmo.F90:366-369), masked to 0 for negligible categories (the Fortran merge over aicen \> puny of the merge\_fluxes call, icepack\_flux.F90:190-202), \[K\] |
| `Qrefn` | `kg/kg` |  | per-category 2-m reference specific humidity (icepack\_atmo.F90:370-372), masked to 0 for negligible categories, \[kg/kg\] |
| `Urefn` | `m/s` |  | per-category 10-m reference wind speed (icepack\_atmo.F90:374-378), masked to 0 for negligible categories, \[m/s\] |
| `Tref_merged` | `K` |  | aicen\_init-weighted sum of the per-category reference temperatures sum\_n(Trefn\*aicen\_init) (merge\_fluxes, icepack\_flux.F90:180-202), \[K\] |
| `Qref_merged` | `kg/kg` |  | aicen\_init-weighted sum of the per-category reference humidities sum\_n(Qrefn\*aicen\_init), \[kg/kg\] |
| `Uref_merged` | `m/s` |  | aicen\_init-weighted sum of the per-category reference wind speeds sum\_n(Urefn\*aicen\_init), \[m/s\] |
| `gsum0` | `1` |  | open-water term of the ridge cumulative distribution Gsum(0) = aice0 for aice0 \> puny else 0 (ridge\_itd, icepack\_mechred.F90:851-855), \[-\] |
| `gsum` | `1` |  | unnormalized cumulative thickness distribution Gsum(n) (ridge\_itd, icepack\_mechred.F90:858-880), \[-\] |
| `gsum_total` | `1` |  | total participating area Gsum(ncat) (F90:884), \[-\] |
| `work` | `1` |  | normalization work = 1/Gsum(ncat) for Gsum(ncat) \> 0, else 0 (F90:884-885), \[-\] |
| `gsum_norm` | `1` |  | normalized cumulative distribution Gsum(n)\*work (F90:886-888), \[-\] |
| `gsum0_norm` | `1` |  | normalized open-water term Gsum(0)\*work (F90:886-888), \[-\] |
| `apartic0` | `1` |  | participation function of open water apartic(0) (ridge\_itd, icepack\_mechred.F90:929-933), \[-\] |
| `apartic` | `1` |  | per-category participation function apartic(n) = \[exp(-Gsum(n-1)/astar) - exp(-Gsum(n)/astar)\]/(1 - exp(-astari)) (F90:929-933), \[-\] |
| `hi_rdg` | `m` |  | per-category thickness of the ridging ice hi = max(vicen/aicen, puny) for aicen \> puny else 0 (F90:1006-1007), \[m\] |
| `hrmin` | `m` |  | per-category minimum ridge thickness hrmin = min(2\*hi, hi + maxraft) (F90:1008), \[m\] |
| `hrexp` | `m` |  | per-category ridge e-folding thickness hrexp = mu\_rdg\*sqrt(hi) (F90:1009), \[m\] |
| `krdg` | `1` |  | per-category mean ridge thickness over the thickness of ridging ice krdg = (hrmin + hrexp)/hi, else the krdg = 1 default (F90:863, 1010), \[-\] |
| `aksum` | `1` |  | net ice area removed over the total area participating aksum = apartic(0) + sum\_n(apartic(n)\*(1 - 1/krdg(n))) (F90:1031-1036), \[-\] |
| `strength` | `N/m` |  | Rothrock ice strength strength = Cf\*Cp\*sum\_n(dh2rdg(n)\*apartic(n))/aksum (icepack\_ice\_strength, icepack\_mechred.F90:1660-1712; Cf = 17, F90:261, Cp = 0.5 gravit (rhow-rhoi) rhoi/rhow, F90:2814), \[N/m\] |
| `fswthru` | `W/m^2` |  | aggregate shortwave transmitted through the ice Fioi\_swpen = \[sum\_n(fswthrun\*aicen)\]/aice (icepack\_flux.F90:247; ice\_flux.F90:1582), \[W/m2\] |
| `evp_Delta` | `m^2/s` |  | strain-rate invariant of the elliptical yield curve at the U corner, Delta = sqrt(divu^2 + e\_factor\*(tension^2 + shear^2)) (strain\_rates, ice\_dyn\_shared.F90:2156-2159; dump column Delta), \[m2/s\] |
| `evp_tmpcalc` | `kg/m^2/s` |  | shared scale of the viscosities and replacement pressure: capping\*strength/max(Delta, DminArea) + (1-capping)\*strength/(Delta + DminArea) (visc\_replpress, ice\_dyn\_shared.F90:2467-2468; not a dump column - the internal tmpcalc of visc\_replpress). The corner strain rates are area-weighted (m2/s), so the corner scale carries kg/(m2/s): the Fortran's nominal kg/s unit divides by the corner area (the area factors cancel in the stress update, where zetax2\*divu closes as N/m), \[kg/m2/s\] |
| `evp_zetax2` | `kg/m^2/s` |  | twice the bulk viscosity zetax2 = (1+Ktens)\*tmpcalc (visc\_replpress, F90:2469; dump column zetax2). Area-weighted corner value (kg/m2/s - the Fortran's nominal kg/s divides by the corner area, see evp\_tmpcalc), \[kg/m2/s\] |
| `evp_etax2` | `kg/m^2/s` |  | twice the shear viscosity etax2 = epp2i\*zetax2 (visc\_replpress, F90:2471; dump column etax2). Area-weighted corner value (kg/m2/s), \[kg/m2/s\] |
| `evp_rep_prs` | `N/m` |  | replacement pressure rep\_prs = (1-Ktens)\*tmpcalc\*Delta (visc\_replpress, F90:2470; dump column rep\_prs), \[N/m\] |
| `evp_newp` | `N/m` |  | EVP sum stress after the subcycle update stressp\_new = (stressp\*(1-arlx1i\*revp) + arlx1i\*(zetax2\*divu - rep\_prs))\*denom1 (stress, ice\_dyn\_evp.F90:1584-1591; dump column newp), \[N/m\] |
| `evp_newm` | `N/m` |  | EVP difference stress after the subcycle update (stress, F90:1593-1600; dump column newm), \[N/m\] |
| `evp_new12` | `N/m` |  | EVP shear stress after the subcycle update (stress, F90:1602-1609; dump column new12), \[N/m\] |
| `ocn_vrel` | `kg/m^2/s` |  | relative ocean-ice current times the drag, vrel = aiX\*rhow\*Cw\*\|u\_ocn - u\| (stepu, ice\_dyn\_shared.F90:931-932; dump column vrel), \[kg/m2/s\] |
| `ocn_taux` | `N/m^2` |  | x partial ocean-ice stress of the momentum solve taux = vrel\*waterx (stepu, F90:933-934; the code comments 'NOTE this is not the entire ocn stress term' - the dyn\_finish full form F90:1345-1348 adds the -vrel\*uvel term; dump column taux), \[N/m2\] |
| `ocn_tauy` | `N/m^2` |  | y partial ocean-ice stress tauy = vrel\*watery (stepu, F90:935; dump column tauy), \[N/m2\] |
| `ocn_Cb` | `kg/m^2/s` |  | linear seabed (basal) stress coefficient Cb = TbU/(\|u\| + u0) (stepu, F90:937; dump column Cb), \[kg/m2/s\] |

## Observed expressions

$$
zlvl = Sa_{z}
$$
_atmosphere level height above the surface (import Sa\_z, ice\_import\_export.F90:487-489, 590-591), \[m\]_

$$
Tair = Sa_{tbot}
$$
_air temperature at the lowest model level (import Sa\_tbot, F90:500-501), \[K\]_

$$
Qa = Sa_{shum}
$$
_air specific humidity at the lowest model level (import Sa\_shum, F90:505-506), \[kg/kg\]_

$$
sst = So_{t}
$$
_sea surface temperature (import So\_t, F90:477-478, 580-581; degC internally, Tffresh added where Kelvin is needed), \[C\]_

$$
sss = So_{s}
$$
_sea surface salinity (import So\_s, F90:480-481, 583-584), \[ppt\]_

$$
uocn = So_{u}
$$
_ocean surface current, x (import So\_u, F90:605-606), \[m/s\]_

$$
vocn = So_{v}
$$
_ocean surface current, y (import So\_v), \[m/s\]_

$$
uatm = Sa_{u}
$$
_x wind velocity at zlvl (import Sa\_u, F90:607-608; on the T grid, rotated to the model grid by ANGLET in prepare\_forcing, ice\_forcing.F90:1800-1807 - the identity on the single-cell skeleton), \[m/s\]_

$$
vatm = Sa_{v}
$$
_y wind velocity at zlvl (import Sa\_v), \[m/s\]_

$$
ss_{tltx} = So_{dhdx}
$$
_x sea-surface slope for the coupled tilt stress (import So\_dhdx, F90:608-609), \[-\]_

$$
ss_{tlty} = So_{dhdy}
$$
_y sea-surface slope (import So\_dhdy), \[-\]_

$$
frzmlt = Fioo_{q} \cdot med2mod_{areacor}
$$
_ocean-to-ice heat flux available for bottom melt (import Fioo\_q, the SOM 'freezing-melting' flux, F90:529-532, times med2mod\_areacor), \[W/m2\]_

$$
swvdr = Faxa_{swvdr} \cdot med2mod_{areacor}
$$
_downward shortwave, visible, direct (import Faxa\_swvdr, F90:534-537, times med2mod\_areacor), \[W/m2\]_

$$
swidr = Faxa_{swndr} \cdot med2mod_{areacor}
$$
_downward shortwave, near-IR, direct (import Faxa\_swndr, F90:538-541), \[W/m2\]_

$$
swvdf = Faxa_{swvdf} \cdot med2mod_{areacor}
$$
_downward shortwave, visible, diffuse (import Faxa\_swvdf, F90:542-545), \[W/m2\]_

$$
swidf = Faxa_{swndf} \cdot med2mod_{areacor}
$$
_downward shortwave, near-IR, diffuse (import Faxa\_swndf, F90:546-549), \[W/m2\]_

$$
flw = Faxa_{lwdn} \cdot med2mod_{areacor}
$$
_downward longwave radiation (import Faxa\_lwdn, F90:550-553, times med2mod\_areacor), \[W/m2\]_

$$
frain = Faxa_{rain} \cdot med2mod_{areacor}
$$
_rainfall rate (import Faxa\_rain, ice\_import\_export.F90:556-557, times med2mod\_areacor; kg/m2/s is what the physics consumes - the melt-pond volume change divides the water equivalent by rhofresh inside the pond law, icepack\_meltpond\_lvl.F90:158-160, and the ocean rain drain adds frain\*aice directly, icepack\_therm\_itd.F90:2179), \[kg/m2/s\]_

$$
fsnow = Faxa_{snow} \cdot med2mod_{areacor}
$$
_snowfall rate (import Faxa\_snow, F90:558-561, times med2mod\_areacor; kg/m2/s is what the thermodynamics consumes; the new-snow thickness is fsnow\*dt/rhos, icepack\_therm\_vertical.F90:1640-1650), \[kg/m2/s\]_

$$
potT = \mathrm{ifelse}\left(Sa_{ptem\,dens\,present} = 1.0, Sa_{ptem}, \mathrm{ifelse}\left(Sa_{pbot\,present} = 1.0, \mathrm{ifelse}\left(\mathrm{>}\left(Sa_{pbot}, 0.0\right), Tair \cdot \frac{\mathrm{const}\left(\right)}{Sa_{pbot}}^{0.286}, 0.0\right), 0.0\right)\right)
$$
_air potential temperature: the Sa\_ptem import when Sa\_ptem and Sa\_dens are present (F90:503-508, 655-656); else the Sa\_pbot branch potT = Tair\*(100000/pbot)^0.286 when the pressure is positive, else 0 (F90:660-668), \[K\]_

$$
rhoa = \mathrm{ifelse}\left(Sa_{ptem\,dens\,present} = 1.0, Sa_{dens}, \mathrm{ifelse}\left(Sa_{pbot\,present} = 1.0, \mathrm{ifelse}\left(\mathrm{!=}\left(Tair, 0.0\right), \frac{Sa_{pbot}}{\mathrm{const}\left(\right) \cdot \left(1.0 + 0.608 \cdot Qa\right) \cdot Tair}, \mathrm{const}\left(\right)\right), \mathrm{const}\left(\right)\right)\right)
$$
_air density: the Sa\_dens import when present (F90:503-508, 657); else the Sa\_pbot branch rhoa = pbot/(287.058\*(1+0.608\*Qa)\*Tair) when Tair /= 0, else 1.2 (F90:669-679), \[kg/m3\]_

$$
Tf = \mathrm{sea_freezing_temperature}\left(sss=sss\right)
$$
_ocean freezing temperature under tfrz\_option = 'mushy' (icepack\_sea\_freezing\_temperature, icepack\_therm\_shared.F90:404-406; the Assur-1958 liquidus of icepack\_mushy\_physics.F90:227-261), used by the Faii\_lwup fix, \[C\]_

$$
aice = \mathrm{faq}\left(aicen\right)
$$
_aggregate ice concentration aice = sum\_n aicen (icepack\_aggregate; the coupling ice fraction of ice\_state%aice), \[-\]_

$$
vice = \mathrm{faq}\left(vicen\right)
$$
_aggregate ice volume per unit grid-cell area vice = sum\_n vicen, \[m\]_

$$
vsno = \mathrm{faq}\left(vsnon\right)
$$
_aggregate snow volume per unit grid-cell area vsno = sum\_n vsnon, \[m\]_

$$
ailohi = \mathrm{min}\left(aice, 1.0\right)
$$
_ice area for the coupler scaling: ailohi = min(aice, 1) (ice\_import\_export.F90:949), \[-\]_

$$
Tsrf = \mathrm{const}\left(\right) + \frac{\mathrm{faq}\left(Tsfc, aicen\right)}{ailohi}
$$
_ice surface temperature in Kelvin, the trcr(:,nt\_Tsfc) aggregate: Tsrf = Tffresh + sum\_n(Tsfc\*aicen)/ailohi (F90:950-951; icepack\_aggregate), \[K\]_

$$
alvdr = \frac{\mathrm{faq}\left(alvdrn, aicen\right)}{aice}
$$
_aggregate visible-direct albedo Si\_avsdr = \[sum\_n(alvdrn\*aicen)\]/aice, the coupling\_prep aggregation (CICE\_RunMod.F90:549-582) divided by aice in scale\_fluxes (ice\_flux.F90:1587; direct = diffuse under the ccsm3 scheme, icepack\_shortwave.F90:568-572), \[-\]_

$$
alidr = \frac{\mathrm{faq}\left(alidrn, aicen\right)}{aice}
$$
_aggregate near-IR-direct albedo Si\_anidr = \[sum\_n(alidrn\*aicen)\]/aice (CICE\_RunMod.F90:549-582; ice\_flux.F90:1588), \[-\]_

$$
alvdf = \frac{\mathrm{faq}\left(alvdfn, aicen\right)}{aice}
$$
_aggregate visible-diffuse albedo Si\_avsdf = \[sum\_n(alvdfn\*aicen)\]/aice (CICE\_RunMod.F90:549-582; ice\_flux.F90:1589), \[-\]_

$$
alidf = \frac{\mathrm{faq}\left(alidfn, aicen\right)}{aice}
$$
_aggregate near-IR-diffuse albedo Si\_anidf = \[sum\_n(alidfn\*aicen)\]/aice (CICE\_RunMod.F90:549-582; ice\_flux.F90:1590), \[-\]_

$$
fsens = \frac{\mathrm{faq}\left(fsensn, aicen\right)}{aice}
$$
_aggregate sensible heat flux Faii\_sen = \[sum\_n(fsensn\*aicen)\]/aice (merge\_fluxes, icepack\_flux.F90:204; divided by aice in scale\_fluxes, ice\_flux.F90:1570), \[W/m2\]_

$$
flat = \frac{\mathrm{faq}\left(flatn, aicen\right)}{aice}
$$
_aggregate latent heat flux Faii\_lat = \[sum\_n(flatn\*aicen)\]/aice (icepack\_flux.F90:206; ice\_flux.F90:1571), \[W/m2\]_

$$
fswabs = \frac{\mathrm{faq}\left(swabs, aicen\right)}{aice}
$$
_aggregate shortwave absorbed in ice and ocean Faii\_swnet = \[sum\_n(swabs\*aicen)\]/aice (icepack\_flux.F90:210; ice\_flux.F90:1572), \[W/m2\]_

$$
flwout = \frac{\mathrm{faq}\left(flwoutn, flw, aicen\right)}{aice}
$$
_aggregate outgoing longwave: flwout = \[sum\_n((flwoutn-(1-emissivity)\*flw)\*aicen)\]/aice (icepack\_flux.F90:213-215; emissivity = 0.95 from the D-class ice\_in forcing\_nml, so 1-emissivity = 0.05; ice\_flux.F90:1573), \[W/m2\]_

$$
evap = \frac{\mathrm{faq}\left(evapn, aicen\right)}{aice}
$$
_aggregate evaporative water flux Faii\_evap = \[sum\_n(evapn\*aicen)\]/aice (icepack\_flux.F90:219; ice\_flux.F90:1574), \[kg/m2/s\]_

$$
fhocn = \frac{\mathrm{faq}\left(fhocnn, aicen\right)}{aice}
$$
_aggregate net heat flux to the ocean Fioi\_melth = \[sum\_n(fhocnn\*aicen)\]/aice (icepack\_flux.F90:253; ice\_flux.F90:1581), \[W/m2\]_

$$
fresh = \frac{\mathrm{faq}\left(freshn, aicen\right)}{aice}
$$
_aggregate fresh-water flux to the ocean Fioi\_meltw = \[sum\_n(freshn\*aicen)\]/aice (icepack\_flux.F90:255; ice\_flux.F90:1579), \[kg/m2/s\]_

$$
fsalt = \frac{\mathrm{faq}\left(fsaltn, aicen\right)}{aice}
$$
_aggregate salt flux to the ocean Fioi\_salt = \[sum\_n(fsaltn\*aicen)\]/aice (icepack\_flux.F90:257; ice\_flux.F90:1580), \[kg/m2/s\]_

$$
Si_{ifrac} = ailohi
$$
_ice fraction sent to the mediator: Si\_ifrac = ailohi (ice\_import\_export.F90:1044-1045), \[-\]_

$$
Si_{t} = Tsrf
$$
_surface temperature of the ice-covered portion in Kelvin: Si\_t = Tsrf (F90:1073-1074; the state\_setexport ifrac=ailohi scaling divides by the ice fraction on the mediator side), \[K\]_

$$
Si_{avsdr} = alvdr
$$
_visible-direct albedo state export Si\_avsdr = alvdr (F90:1077-1078), \[-\]_

$$
Si_{anidr} = alidr
$$
_near-IR-direct albedo state export Si\_anidr = alidr (F90:1081-1082), \[-\]_

$$
Si_{avsdf} = alvdf
$$
_visible-diffuse albedo state export Si\_avsdf = alvdf (F90:1085-1086), \[-\]_

$$
Si_{anidf} = alidf
$$
_near-IR-diffuse albedo state export Si\_anidf = alidf (F90:1089-1090), \[-\]_

$$
Si_{vsno} = vsno
$$
_snow volume state export Si\_vsno = vsno (F90:1105-1106), \[m\]_

$$
Si_{vice} = vice
$$
_ice volume state export Si\_vice = vice (F90:1109-1110), \[m\]_

$$
Si_{snowh} = \mathrm{ifelse}\left(\mathrm{>}\left(ailohi, 0.0\right), \frac{vsno}{ailohi}, 0.0\right)
$$
_snow depth over the ice-covered area: Si\_snowh = vsno/ailohi for ailohi \> 0, else 0 (F90:1121-1129), \[m\]_

$$
Faii_{taux} = \frac{strairxT}{aice} \cdot mod2med_{areacor}
$$
_zonal air-ice stress export: Faii\_taux = (strairxT/aice)\*mod2med\_areacor (the scale\_fluxes division, ice\_flux.F90:1568, and the export F90:1052-1057; the Fortran rotates the T-point stress to lat-lon with ANGLET, F90:962-964 - the identity on the single-cell skeleton), \[N/m2\]_

$$
Faii_{tauy} = \frac{strairyT}{aice} \cdot mod2med_{areacor}
$$
_meridional air-ice stress export: Faii\_tauy = (strairyT/aice)\*mod2med\_areacor (ice\_flux.F90:1569; F90:1058-1063), \[N/m2\]_

$$
Faii_{lat} = flat \cdot mod2med_{areacor}
$$
_latent heat flux export Faii\_lat = flat\*mod2med\_areacor (F90:1064-1069), \[W/m2\]_

$$
Faii_{sen} = fsens \cdot mod2med_{areacor}
$$
_sensible heat flux export Faii\_sen = fsens\*mod2med\_areacor (F90:1070-1075), \[W/m2\]_

$$
Faii_{lwup} = \mathrm{ifelse}\left(\mathrm{>}\left(flwout, \mathrm{const}\left(\right)\right), \frac{-\mathrm{const}\left(\right) \cdot \left(Tf + \mathrm{const}\left(\right)\right)^{4}}{ailohi}, flwout\right) \cdot mod2med_{areacor}
$$
_outgoing longwave export Faii\_lwup = flwout\*mod2med\_areacor with the fix: where flwout \> -puny the Fortran substitutes -stefan\_boltzmann\*(Tf+Tffresh)^4/ailohi (F90:1149-1164, the aice\_init = 0 case; tmask guard dropped on the single-cell skeleton), \[W/m2\]_

$$
Faii_{evap} = evap \cdot mod2med_{areacor}
$$
_evaporative water flux export Faii\_evap = evap\*mod2med\_areacor (F90:1166-1171), \[kg/m2/s\]_

$$
Faii_{swnet} = fswabs \cdot mod2med_{areacor}
$$
_shortwave absorbed in ice and ocean export Faii\_swnet = fswabs\*mod2med\_areacor (F90:1172-1177), \[W/m2\]_

$$
Fioi_{swpen} = fswthru \cdot mod2med_{areacor}
$$
_shortwave through the ice to the ocean export Fioi\_swpen = fswthru\*mod2med\_areacor (F90:1180-1185), \[W/m2\]_

$$
Fioi_{melth} = fhocn \cdot mod2med_{areacor}
$$
_heat flux to the ocean export Fioi\_melth = fhocn\*mod2med\_areacor (F90:1222-1227), \[W/m2\]_

$$
Fioi_{meltw} = fresh \cdot mod2med_{areacor}
$$
_fresh-water flux to the ocean export Fioi\_meltw = fresh\*mod2med\_areacor (F90:1228-1233), \[kg/m2/s\]_

$$
Fioi_{salt} = fsalt \cdot mod2med_{areacor}
$$
_salt flux to the ocean export Fioi\_salt = fsalt\*mod2med\_areacor (F90:1234-1239), \[kg/m2/s\]_

$$
Fioi_{taux} = -strocnxT \cdot mod2med_{areacor}
$$
_zonal ice-ocean stress export: Fioi\_taux = -strocnxT\*mod2med\_areacor (F90:1240-1245; the Fortran's tauxo = -strocnxT\_iavg, the T-point average of the U-point stress strocnxU/aiU of step\_dyn\_horiz, ice\_step\_mod.F90:1051-1072, rotated with ANGLET - the single-cell skeleton collapses the X2Y mapping and consumes the dynamics component's full ocean stress taux of dyn\_finish, ice\_dyn\_shared.F90:1345-1348), \[N/m2\]_

$$
Fioi_{tauy} = -strocnyT \cdot mod2med_{areacor}
$$
_meridional ice-ocean stress export: Fioi\_tauy = -strocnyT\*mod2med\_areacor (F90:1246-1251), \[N/m2\]_

$$
Si_{u10} = \frac{Uref_{merged}}{\mathrm{faq}\left(aicen\right)}
$$
_10-m atmosphere reference wind speed export (F90:1093-1094): the similarity-scheme Uref (atmo\_boundary\_layer, icepack\_atmo.F90:374-378, the highfreq relative wind) aggregated by aicen\_init in merge\_fluxes (icepack\_flux.F90:180-260) and divided by the post-thermo aice in scale\_fluxes (ice\_flux.F90:1565-1592), \[m/s\]_

$$
Si_{tref} = \frac{Tref_{merged}}{\mathrm{faq}\left(aicen\right)}
$$
_2-m reference temperature export (F90:1097-1098): the similarity-scheme Tref (icepack\_atmo.F90:366-369) aggregated by aicen\_init and divided by the post-thermo aice, \[K\]_

$$
Si_{qref} = \frac{Qref_{merged}}{\mathrm{faq}\left(aicen\right)}
$$
_2-m reference specific humidity export (F90:1101-1102): the similarity-scheme Qref (icepack\_atmo.F90:370-372) aggregated by aicen\_init and divided by the post-thermo aice, \[kg/kg\]_

$$
ustar_{0} = rdn \cdot vmag
$$
_per-category turbulent scale velocity at the neutral first guess ustar = rdn\*vmag (icepack\_atmo.F90:258), \[m/s\]_

$$
tstar_{0} = rdn \cdot delt
$$
_per-category turbulent scale temperature at the neutral first guess ustar = rdn\*vmag (icepack\_atmo.F90:259), \[m/s\]_

$$
qstar_{0} = rdn \cdot delq
$$
_per-category turbulent scale humidity at the neutral first guess ustar = rdn\*vmag (icepack\_atmo.F90:260), \[m/s\]_

$$
ustar_{1} = rd_{1} \cdot vmag
$$
_per-category turbulent scale velocity at iteration 1 (F90:294), \[m/s\]_

$$
tstar_{1} = rh_{1} \cdot delt
$$
_per-category turbulent scale temperature at iteration 1 (F90:295), \[K\]_

$$
qstar_{1} = re_{1} \cdot delq
$$
_per-category turbulent scale humidity at iteration 1 (F90:296), \[kg/kg\]_

$$
hol_{1} = \mathrm{atmo_stability_parameter}\left(zlvl=zlvl, thva=thva, ustar=ustar_{0}, tstar=tstar_{0}, qstar=qstar_{0}, Qa=Qa\right)
$$
_per-category stability parameter at iteration 1 (compute\_stability\_parameter, icepack\_atmo.F90:985-989), \[-\]_

$$
stable_{1} = \mathrm{atmo_stable}\left(hol=hol_{1}\right)
$$
_per-category unit stability step at iteration 1 (F90:1015), \[-\]_

$$
psimh_{1} = \mathrm{atmo_psi_momentum}\left(hol=hol_{1}, stable=stable_{1}\right)
$$
_per-category momentum stability function at iteration 1 (F90:1030), \[-\]_

$$
psixh_{1} = \mathrm{atmo_psi_scalar}\left(hol=hol_{1}, stable=stable_{1}\right)
$$
_per-category scalar stability function at iteration 1, \[-\]_

$$
rd_{1} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzm, psi=psimh_{1}\right)
$$
_per-category momentum transfer coefficient at iteration 1 (F90:289), \[-\]_

$$
rh_{1} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzs, psi=psixh_{1}\right)
$$
_per-category heat transfer coefficient at iteration 1 (F90:290), \[-\]_

$$
re_{1} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzs, psi=psixh_{1}\right)
$$
_per-category humidity transfer coefficient at iteration 1 (F90:291), \[-\]_

$$
ustar_{2} = rd_{2} \cdot vmag
$$
_per-category turbulent scale velocity at iteration 2 (F90:294), \[m/s\]_

$$
tstar_{2} = rh_{2} \cdot delt
$$
_per-category turbulent scale temperature at iteration 2 (F90:295), \[K\]_

$$
qstar_{2} = re_{2} \cdot delq
$$
_per-category turbulent scale humidity at iteration 2 (F90:296), \[kg/kg\]_

$$
hol_{2} = \mathrm{atmo_stability_parameter}\left(zlvl=zlvl, thva=thva, ustar=ustar_{1}, tstar=tstar_{1}, qstar=qstar_{1}, Qa=Qa\right)
$$
_per-category stability parameter at iteration 2 (compute\_stability\_parameter, icepack\_atmo.F90:985-989), \[-\]_

$$
stable_{2} = \mathrm{atmo_stable}\left(hol=hol_{2}\right)
$$
_per-category unit stability step at iteration 2 (F90:1015), \[-\]_

$$
psimh_{2} = \mathrm{atmo_psi_momentum}\left(hol=hol_{2}, stable=stable_{2}\right)
$$
_per-category momentum stability function at iteration 2 (F90:1030), \[-\]_

$$
psixh_{2} = \mathrm{atmo_psi_scalar}\left(hol=hol_{2}, stable=stable_{2}\right)
$$
_per-category scalar stability function at iteration 2, \[-\]_

$$
rd_{2} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzm, psi=psimh_{2}\right)
$$
_per-category momentum transfer coefficient at iteration 2 (F90:289), \[-\]_

$$
rh_{2} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzs, psi=psixh_{2}\right)
$$
_per-category heat transfer coefficient at iteration 2 (F90:290), \[-\]_

$$
re_{2} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzs, psi=psixh_{2}\right)
$$
_per-category humidity transfer coefficient at iteration 2 (F90:291), \[-\]_

$$
ustar_{3} = rd_{3} \cdot vmag
$$
_per-category turbulent scale velocity at iteration 3 (F90:294), \[m/s\]_

$$
tstar_{3} = rh_{3} \cdot delt
$$
_per-category turbulent scale temperature at iteration 3 (F90:295), \[K\]_

$$
qstar_{3} = re_{3} \cdot delq
$$
_per-category turbulent scale humidity at iteration 3 (F90:296), \[kg/kg\]_

$$
hol_{3} = \mathrm{atmo_stability_parameter}\left(zlvl=zlvl, thva=thva, ustar=ustar_{2}, tstar=tstar_{2}, qstar=qstar_{2}, Qa=Qa\right)
$$
_per-category stability parameter at iteration 3 (compute\_stability\_parameter, icepack\_atmo.F90:985-989), \[-\]_

$$
stable_{3} = \mathrm{atmo_stable}\left(hol=hol_{3}\right)
$$
_per-category unit stability step at iteration 3 (F90:1015), \[-\]_

$$
psimh_{3} = \mathrm{atmo_psi_momentum}\left(hol=hol_{3}, stable=stable_{3}\right)
$$
_per-category momentum stability function at iteration 3 (F90:1030), \[-\]_

$$
psixh_{3} = \mathrm{atmo_psi_scalar}\left(hol=hol_{3}, stable=stable_{3}\right)
$$
_per-category scalar stability function at iteration 3, \[-\]_

$$
rd_{3} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzm, psi=psimh_{3}\right)
$$
_per-category momentum transfer coefficient at iteration 3 (F90:289), \[-\]_

$$
rh_{3} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzs, psi=psixh_{3}\right)
$$
_per-category heat transfer coefficient at iteration 3 (F90:290), \[-\]_

$$
re_{3} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzs, psi=psixh_{3}\right)
$$
_per-category humidity transfer coefficient at iteration 3 (F90:291), \[-\]_

$$
ustar_{4} = rd_{4} \cdot vmag
$$
_per-category turbulent scale velocity at iteration 4 (F90:294), \[m/s\]_

$$
tstar_{4} = rh_{4} \cdot delt
$$
_per-category turbulent scale temperature at iteration 4 (F90:295), \[K\]_

$$
qstar_{4} = re_{4} \cdot delq
$$
_per-category turbulent scale humidity at iteration 4 (F90:296), \[kg/kg\]_

$$
hol_{4} = \mathrm{atmo_stability_parameter}\left(zlvl=zlvl, thva=thva, ustar=ustar_{3}, tstar=tstar_{3}, qstar=qstar_{3}, Qa=Qa\right)
$$
_per-category stability parameter at iteration 4 (compute\_stability\_parameter, icepack\_atmo.F90:985-989), \[-\]_

$$
stable_{4} = \mathrm{atmo_stable}\left(hol=hol_{4}\right)
$$
_per-category unit stability step at iteration 4 (F90:1015), \[-\]_

$$
psimh_{4} = \mathrm{atmo_psi_momentum}\left(hol=hol_{4}, stable=stable_{4}\right)
$$
_per-category momentum stability function at iteration 4 (F90:1030), \[-\]_

$$
psixh_{4} = \mathrm{atmo_psi_scalar}\left(hol=hol_{4}, stable=stable_{4}\right)
$$
_per-category scalar stability function at iteration 4, \[-\]_

$$
rd_{4} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzm, psi=psimh_{4}\right)
$$
_per-category momentum transfer coefficient at iteration 4 (F90:289), \[-\]_

$$
rh_{4} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzs, psi=psixh_{4}\right)
$$
_per-category heat transfer coefficient at iteration 4 (F90:290), \[-\]_

$$
re_{4} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzs, psi=psixh_{4}\right)
$$
_per-category humidity transfer coefficient at iteration 4 (F90:291), \[-\]_

$$
ustar_{5} = rd_{5} \cdot vmag
$$
_per-category turbulent scale velocity at iteration 5 (F90:294), \[m/s\]_

$$
tstar_{5} = rh_{5} \cdot delt
$$
_per-category turbulent scale temperature at iteration 5 (F90:295), \[K\]_

$$
qstar_{5} = re_{5} \cdot delq
$$
_per-category turbulent scale humidity at iteration 5 (F90:296), \[kg/kg\]_

$$
hol_{5} = \mathrm{atmo_stability_parameter}\left(zlvl=zlvl, thva=thva, ustar=ustar_{4}, tstar=tstar_{4}, qstar=qstar_{4}, Qa=Qa\right)
$$
_per-category stability parameter at iteration 5 (compute\_stability\_parameter, icepack\_atmo.F90:985-989), \[-\]_

$$
stable_{5} = \mathrm{atmo_stable}\left(hol=hol_{5}\right)
$$
_per-category unit stability step at iteration 5 (F90:1015), \[-\]_

$$
psimh_{5} = \mathrm{atmo_psi_momentum}\left(hol=hol_{5}, stable=stable_{5}\right)
$$
_per-category momentum stability function at iteration 5 (F90:1030), \[-\]_

$$
psixh_{5} = \mathrm{atmo_psi_scalar}\left(hol=hol_{5}, stable=stable_{5}\right)
$$
_per-category scalar stability function at iteration 5, \[-\]_

$$
rd_{5} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzm, psi=psimh_{5}\right)
$$
_per-category momentum transfer coefficient at iteration 5 (F90:289), \[-\]_

$$
rh_{5} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzs, psi=psixh_{5}\right)
$$
_per-category heat transfer coefficient at iteration 5 (F90:290), \[-\]_

$$
re_{5} = \mathrm{atmo_exchange_coefficient}\left(rdn=rdn, alz=alzs, psi=psixh_{5}\right)
$$
_per-category humidity transfer coefficient at iteration 5 (F90:291), \[-\]_

$$
vmag_{rel} = \mathrm{atmo_relative_wind}\left(uatm=uatm, vatm=vatm, uvel=uvelT, vvel=vvelT\right)
$$
_magnitude of the wind relative to the ice (atmo\_boundary\_layer, icepack\_atmo.F90:206-207), \[m/s\]_

$$
vmag = \mathrm{atmo_highfreq_vmag}\left(vmag_{rel}=vmag_{rel}\right)
$$
_high-frequency wind-ice speed difference vmag = max(0.5, vmag\_rel) (icepack\_atmo.F90:176-180, 205-210), \[m/s\]_

$$
rdn = \mathrm{atmo_neutral_drag}\left(\right)
$$
_neutral drag coefficient rdn = vonkar/log(zref/iceruf) (icepack\_atmo.F90:215), \[-\]_

$$
al2 = \ln\left(\frac{10.0}{2.0}\right)
$$
_log(zref/zTrf) height factor of the 2-m reference diagnostics (icepack\_atmo.F90:168; zTrf = 2 m, F90:164), \[-\]_

$$
alzm = \ln\left(\frac{zlvl}{\mathrm{const}\left(\right)}\right)
$$
_log(zlvl/zref) height factor at the lowest model level (icepack\_atmo.F90:241), \[-\]_

$$
alzs = alzm
$$
_log(zlvl/zref) height factor at the surface (alzs = alzm in the absence of the zlvs input, icepack\_atmo.F90:242-246), \[-\]_

$$
thva = potT \cdot \left(1.0 + 0.6077930728241565 \cdot Qa\right)
$$
_virtual potential temperature thva = potT\*(1 + zvir\*Qa) (icepack\_atmo.F90:239), \[K\]_

$$
cpvir = \frac{1810.0}{1004.64} - 1.0
$$
_cp\_wv/cp\_air - 1 = 0.801 (icepack\_atmo.F90:174; icepack\_parameters.F90:281-282), \[-\]_

$$
TsfK = Tsfcn + \mathrm{const}\left(\right)
$$
_per-category surface temperature in Kelvin TsfK = Tsfcn + Tffresh (icepack\_atmo.F90:234), \[K\]_

$$
delt = potT - TsfK
$$
_per-category potential-temperature difference delt = potT - TsfK (icepack\_atmo.F90:235), \[K\]_

$$
qsat = \mathrm{const}\left(\right) \cdot e^{-\frac{\mathrm{const}\left(\right)}{TsfK}}
$$
_per-category saturation humidity over ice qsat = qqqice\*exp(-TTTice/TsfK) (icepack\_atmo.F90:201-202, 236), \[kg/m3\]_

$$
ssq = \frac{qsat}{rhoa}
$$
_per-category saturation surface humidity ssq = qsat/rhoa (icepack\_atmo.F90:237), \[kg/kg\]_

$$
delq = Qa - ssq
$$
_per-category specific-humidity difference delq = Qa - ssq (icepack\_atmo.F90:240), \[kg/kg\]_

$$
cp = \mathrm{const}\left(\right) \cdot \left(1.0 + cpvir \cdot ssq\right)
$$
_per-category specific heat of air at constant pressure cp = cp\_air\*(1 + cpvir\*ssq) (icepack\_atmo.F90:247), \[J/kg/K\]_

$$
hols = hol_{5} \cdot \frac{\mathrm{const}\left(\right)}{zlvl}
$$
_per-category stability parameter at the 2-m reference height hols = hol\*zTrf/zlvl (icepack\_atmo.F90:364), \[-\]_

$$
psix2 = \mathrm{atmo_psix2}\left(hols=hols, stable=stable_{5}\right)
$$
_per-category 2-m scalar stability function correction (icepack\_atmo.F90:365), \[-\]_

$$
Trefn = \mathrm{ifelse}\left(\mathrm{>}\left(aicen_{init}, 1 \times 10^{-11}\right), \mathrm{atmo_reference_temperature}\left(potT=potT, delt=delt, rh=rh_{5}, alzs=alzs, al2=al2, psixh=psixh_{5}, psix2=psix2\right), 0.0\right)
$$
_per-category 2-m reference temperature (icepack\_atmo.F90:366-369), masked to 0 for negligible categories (the Fortran merge over aicen \> puny of the merge\_fluxes call, icepack\_flux.F90:190-202), \[K\]_

$$
Qrefn = \mathrm{ifelse}\left(\mathrm{>}\left(aicen_{init}, 1 \times 10^{-11}\right), \mathrm{atmo_reference_humidity}\left(Qa=Qa, delq=delq, re=re_{5}, alzs=alzs, al2=al2, psixh=psixh_{5}, psix2=psix2\right), 0.0\right)
$$
_per-category 2-m reference specific humidity (icepack\_atmo.F90:370-372), masked to 0 for negligible categories, \[kg/kg\]_

$$
Urefn = \mathrm{ifelse}\left(\mathrm{>}\left(aicen_{init}, 1 \times 10^{-11}\right), \mathrm{atmo_reference_wind}\left(vmag_{rel}=vmag_{rel}, rd=rd_{5}, rdn=rdn\right), 0.0\right)
$$
_per-category 10-m reference wind speed (icepack\_atmo.F90:374-378), masked to 0 for negligible categories, \[m/s\]_

$$
Tref_{merged} = \mathrm{faq}\left(Trefn, aicen_{init}\right)
$$
_aicen\_init-weighted sum of the per-category reference temperatures sum\_n(Trefn\*aicen\_init) (merge\_fluxes, icepack\_flux.F90:180-202), \[K\]_

$$
Qref_{merged} = \mathrm{faq}\left(Qrefn, aicen_{init}\right)
$$
_aicen\_init-weighted sum of the per-category reference humidities sum\_n(Qrefn\*aicen\_init), \[kg/kg\]_

$$
Uref_{merged} = \mathrm{faq}\left(Urefn, aicen_{init}\right)
$$
_aicen\_init-weighted sum of the per-category reference wind speeds sum\_n(Urefn\*aicen\_init), \[m/s\]_

$$
gsum0 = \mathrm{ifelse}\left(\mathrm{>}\left(aice0, 1 \times 10^{-11}\right), aice0, 0.0\right)
$$
_open-water term of the ridge cumulative distribution Gsum(0) = aice0 for aice0 \> puny else 0 (ridge\_itd, icepack\_mechred.F90:851-855), \[-\]_

$$
gsum = \mathrm{ridge_cumulative_area}\left(aice0=aice0, aicen=aicen\right)
$$
_unnormalized cumulative thickness distribution Gsum(n) (ridge\_itd, icepack\_mechred.F90:858-880), \[-\]_

$$
gsum_{total} = \mathrm{ifelse}\left(\mathrm{>}\left(aice0, 1 \times 10^{-11}\right), aice0, 0.0\right) + \mathrm{faq}\left(aicen\right)
$$
_total participating area Gsum(ncat) (F90:884), \[-\]_

$$
work = \mathrm{ifelse}\left(\mathrm{>}\left(gsum_{total}, 0.0\right), \frac{1.0}{gsum_{total}}, 0.0\right)
$$
_normalization work = 1/Gsum(ncat) for Gsum(ncat) \> 0, else 0 (F90:884-885), \[-\]_

$$
gsum_{norm} = gsum \cdot work
$$
_normalized cumulative distribution Gsum(n)\*work (F90:886-888), \[-\]_

$$
gsum0_{norm} = gsum0 \cdot work
$$
_normalized open-water term Gsum(0)\*work (F90:886-888), \[-\]_

$$
apartic0 = \mathrm{ridge_participation_exponential}\left(Gprev=0.0, G=gsum0_{norm}\right)
$$
_participation function of open water apartic(0) (ridge\_itd, icepack\_mechred.F90:929-933), \[-\]_

$$
apartic = \mathrm{ridge_participation_exponential}\left(Gprev=gsum_{norm} - \mathrm{ifelse}\left(\mathrm{>}\left(aicen, 1 \times 10^{-11}\right), aicen, 0.0\right) \cdot work, G=gsum_{norm}\right)
$$
_per-category participation function apartic(n) = \[exp(-Gsum(n-1)/astar) - exp(-Gsum(n)/astar)\]/(1 - exp(-astari)) (F90:929-933), \[-\]_

$$
hi_{rdg} = \mathrm{ifelse}\left(\mathrm{>}\left(aicen, 1 \times 10^{-11}\right), \mathrm{max}\left(\frac{vicen}{aicen}, \mathrm{const}\left(\right)\right), 0.0\right)
$$
_per-category thickness of the ridging ice hi = max(vicen/aicen, puny) for aicen \> puny else 0 (F90:1006-1007), \[m\]_

$$
hrmin = \mathrm{ifelse}\left(\mathrm{>}\left(aicen, 1 \times 10^{-11}\right), \mathrm{min}\left(2.0 \cdot hi_{rdg}, hi_{rdg} + \mathrm{const}\left(\right)\right), 0.0\right)
$$
_per-category minimum ridge thickness hrmin = min(2\*hi, hi + maxraft) (F90:1008), \[m\]_

$$
hrexp = \mathrm{ifelse}\left(\mathrm{>}\left(aicen, 1 \times 10^{-11}\right), \mathrm{const}\left(\right) \cdot \sqrt{hi_{rdg}}, 0.0\right)
$$
_per-category ridge e-folding thickness hrexp = mu\_rdg\*sqrt(hi) (F90:1009), \[m\]_

$$
krdg = \mathrm{ifelse}\left(\mathrm{>}\left(aicen, 1 \times 10^{-11}\right), \frac{hrmin + hrexp}{hi_{rdg}}, 1.0\right)
$$
_per-category mean ridge thickness over the thickness of ridging ice krdg = (hrmin + hrexp)/hi, else the krdg = 1 default (F90:863, 1010), \[-\]_

$$
aksum = apartic0 + \mathrm{faq}\left(apartic, krdg\right)
$$
_net ice area removed over the total area participating aksum = apartic(0) + sum\_n(apartic(n)\*(1 - 1/krdg(n))) (F90:1031-1036), \[-\]_

$$
strength = \frac{17.0 \cdot \frac{\mathrm{const}\left(\right)}{2.0} \cdot \left(\mathrm{const}\left(\right) - \mathrm{const}\left(\right)\right) \cdot \frac{\mathrm{const}\left(\right)}{\mathrm{const}\left(\right)} \cdot \mathrm{faq}\left(aicen, vicen, apartic, hrmin, hrexp, krdg\right)}{aksum}
$$
_Rothrock ice strength strength = Cf\*Cp\*sum\_n(dh2rdg(n)\*apartic(n))/aksum (icepack\_ice\_strength, icepack\_mechred.F90:1660-1712; Cf = 17, F90:261, Cp = 0.5 gravit (rhow-rhoi) rhoi/rhow, F90:2814), \[N/m\]_

$$
fswthru = \frac{\mathrm{faq}\left(fswthrun, aicen\right)}{aice}
$$
_aggregate shortwave transmitted through the ice Fioi\_swpen = \[sum\_n(fswthrun\*aicen)\]/aice (icepack\_flux.F90:247; ice\_flux.F90:1582), \[W/m2\]_

$$
evp_{Delta} = \mathrm{strain_invariant_delta}\left(divu=evp_{divu}, tension=evp_{tension}, shear=evp_{shear}, e_{factor}=0.25\right)
$$
_strain-rate invariant of the elliptical yield curve at the U corner, Delta = sqrt(divu^2 + e\_factor\*(tension^2 + shear^2)) (strain\_rates, ice\_dyn\_shared.F90:2156-2159; dump column Delta), \[m2/s\]_

$$
evp_{tmpcalc} = \mathrm{viscosity_scale}\left(capping=1.0, strength=evp_{strength}, Delta=evp_{Delta}, DminArea=evp_{DminTarea}\right)
$$
_shared scale of the viscosities and replacement pressure: capping\*strength/max(Delta, DminArea) + (1-capping)\*strength/(Delta + DminArea) (visc\_replpress, ice\_dyn\_shared.F90:2467-2468; not a dump column - the internal tmpcalc of visc\_replpress). The corner strain rates are area-weighted (m2/s), so the corner scale carries kg/(m2/s): the Fortran's nominal kg/s unit divides by the corner area (the area factors cancel in the stress update, where zetax2\*divu closes as N/m), \[kg/m2/s\]_

$$
evp_{zetax2} = \mathrm{bulk_viscosity}\left(Ktens=0.0, tmpcalc=evp_{tmpcalc}\right)
$$
_twice the bulk viscosity zetax2 = (1+Ktens)\*tmpcalc (visc\_replpress, F90:2469; dump column zetax2). Area-weighted corner value (kg/m2/s - the Fortran's nominal kg/s divides by the corner area, see evp\_tmpcalc), \[kg/m2/s\]_

$$
evp_{etax2} = \mathrm{shear_viscosity}\left(epp2i=0.25, zetax2=evp_{zetax2}\right)
$$
_twice the shear viscosity etax2 = epp2i\*zetax2 (visc\_replpress, F90:2471; dump column etax2). Area-weighted corner value (kg/m2/s), \[kg/m2/s\]_

$$
evp_{rep\,prs} = \mathrm{replacement_pressure}\left(Ktens=0.0, tmpcalc=evp_{tmpcalc}, Delta=evp_{Delta}\right)
$$
_replacement pressure rep\_prs = (1-Ktens)\*tmpcalc\*Delta (visc\_replpress, F90:2470; dump column rep\_prs), \[N/m\]_

$$
evp_{newp} = \mathrm{evp_stressp_update}\left(stressp=evp_{oldp}, arlx1i=evp_{arlx1i}, revp=evp_{revp}, zetax2=evp_{zetax2}, divu=evp_{divu}, rep_{prs}=evp_{rep\,prs}, denom1=evp_{denom1}\right)
$$
_EVP sum stress after the subcycle update stressp\_new = (stressp\*(1-arlx1i\*revp) + arlx1i\*(zetax2\*divu - rep\_prs))\*denom1 (stress, ice\_dyn\_evp.F90:1584-1591; dump column newp), \[N/m\]_

$$
evp_{newm} = \mathrm{evp_stressm_update}\left(stressm=evp_{oldm}, arlx1i=evp_{arlx1i}, revp=evp_{revp}, etax2=evp_{etax2}, tension=evp_{tension}, denom1=evp_{denom1}\right)
$$
_EVP difference stress after the subcycle update (stress, F90:1593-1600; dump column newm), \[N/m\]_

$$
evp_{new12} = \mathrm{evp_stress12_update}\left(stress12=evp_{old12}, arlx1i=evp_{arlx1i}, revp=evp_{revp}, etax2=evp_{etax2}, shear=evp_{shear}, denom1=evp_{denom1}\right)
$$
_EVP shear stress after the subcycle update (stress, F90:1602-1609; dump column new12), \[N/m\]_

$$
ocn_{vrel} = \mathrm{ocean_ice_stress_magnitude}\left(aiX=ocn_{aiX}, rhow=\mathrm{const}\left(\right), Cw=ocn_{Cw}, uocn=ocn_{uocn}, vocn=ocn_{vocn}, uvel=ocn_{uold}, vvel=ocn_{vold}\right)
$$
_relative ocean-ice current times the drag, vrel = aiX\*rhow\*Cw\*|u\_ocn - u| (stepu, ice\_dyn\_shared.F90:931-932; dump column vrel), \[kg/m2/s\]_

$$
ocn_{taux} = ocn_{vrel} \cdot \left(ocn_{uocn} \cdot ocn_{cosw} - ocn_{vocn} \cdot ocn_{sinw} \cdot ocn_{hemis}\right)
$$
_x partial ocean-ice stress of the momentum solve taux = vrel\*waterx (stepu, F90:933-934; the code comments 'NOTE this is not the entire ocn stress term' - the dyn\_finish full form F90:1345-1348 adds the -vrel\*uvel term; dump column taux), \[N/m2\]_

$$
ocn_{tauy} = ocn_{vrel} \cdot \left(ocn_{vocn} \cdot ocn_{cosw} + ocn_{uocn} \cdot ocn_{sinw} \cdot ocn_{hemis}\right)
$$
_y partial ocean-ice stress tauy = vrel\*watery (stepu, F90:935; dump column tauy), \[N/m2\]_

$$
ocn_{Cb} = \mathrm{seabed_stress_coefficient}\left(TbU=ocn_{TbU}, uvel=ocn_{uold}, vvel=ocn_{vold}, u0=ocn_{u0}\right)
$$
_linear seabed (basal) stress coefficient Cb = TbU/(|u| + u0) (stepu, F90:937; dump column Cb), \[kg/m2/s\]_

## Raw .esm

<details><summary>Raw .esm JSON (this component)</summary>

```json
{
  "expression_template_imports": [
    {
      "ref": "./cice_templates.esm"
    }
  ],
  "variables": {
    "zlvl": {
      "type": "unknown",
      "units": "m",
      "description": "atmosphere level height above the surface (import Sa_z, ice_import_export.F90:487-489, 590-591), [m]"
    },
    "Tair": {
      "type": "unknown",
      "units": "K",
      "description": "air temperature at the lowest model level (import Sa_tbot, F90:500-501), [K]"
    },
    "Qa": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "air specific humidity at the lowest model level (import Sa_shum, F90:505-506), [kg/kg]"
    },
    "sst": {
      "type": "unknown",
      "units": "degC",
      "description": "sea surface temperature (import So_t, F90:477-478, 580-581; degC internally, Tffresh added where Kelvin is needed), [C]"
    },
    "sss": {
      "type": "unknown",
      "units": "ppt",
      "description": "sea surface salinity (import So_s, F90:480-481, 583-584), [ppt]"
    },
    "uocn": {
      "type": "unknown",
      "units": "m/s",
      "description": "ocean surface current, x (import So_u, F90:605-606), [m/s]"
    },
    "vocn": {
      "type": "unknown",
      "units": "m/s",
      "description": "ocean surface current, y (import So_v), [m/s]"
    },
    "uatm": {
      "type": "unknown",
      "units": "m/s",
      "description": "x wind velocity at zlvl (import Sa_u, F90:607-608; on the T grid, rotated to the model grid by ANGLET in prepare_forcing, ice_forcing.F90:1800-1807 - the identity on the single-cell skeleton), [m/s]"
    },
    "vatm": {
      "type": "unknown",
      "units": "m/s",
      "description": "y wind velocity at zlvl (import Sa_v), [m/s]"
    },
    "ss_tltx": {
      "type": "unknown",
      "units": "1",
      "description": "x sea-surface slope for the coupled tilt stress (import So_dhdx, F90:608-609), [-]"
    },
    "ss_tlty": {
      "type": "unknown",
      "units": "1",
      "description": "y sea-surface slope (import So_dhdy), [-]"
    },
    "frzmlt": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "ocean-to-ice heat flux available for bottom melt (import Fioo_q, the SOM 'freezing-melting' flux, F90:529-532, times med2mod_areacor), [W/m2]"
    },
    "swvdr": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "downward shortwave, visible, direct (import Faxa_swvdr, F90:534-537, times med2mod_areacor), [W/m2]"
    },
    "swidr": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "downward shortwave, near-IR, direct (import Faxa_swndr, F90:538-541), [W/m2]"
    },
    "swvdf": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "downward shortwave, visible, diffuse (import Faxa_swvdf, F90:542-545), [W/m2]"
    },
    "swidf": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "downward shortwave, near-IR, diffuse (import Faxa_swndf, F90:546-549), [W/m2]"
    },
    "flw": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "downward longwave radiation (import Faxa_lwdn, F90:550-553, times med2mod_areacor), [W/m2]"
    },
    "frain": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "rainfall rate (import Faxa_rain, ice_import_export.F90:556-557, times med2mod_areacor; kg/m2/s is what the physics consumes - the melt-pond volume change divides the water equivalent by rhofresh inside the pond law, icepack_meltpond_lvl.F90:158-160, and the ocean rain drain adds frain*aice directly, icepack_therm_itd.F90:2179), [kg/m2/s]"
    },
    "fsnow": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "snowfall rate (import Faxa_snow, F90:558-561, times med2mod_areacor; kg/m2/s is what the thermodynamics consumes; the new-snow thickness is fsnow*dt/rhos, icepack_therm_vertical.F90:1640-1650), [kg/m2/s]"
    },
    "potT": {
      "type": "unknown",
      "units": "K",
      "description": "air potential temperature: the Sa_ptem import when Sa_ptem and Sa_dens are present (F90:503-508, 655-656); else the Sa_pbot branch potT = Tair*(100000/pbot)^0.286 when the pressure is positive, else 0 (F90:660-668), [K]"
    },
    "rhoa": {
      "type": "unknown",
      "units": "kg/m^3",
      "description": "air density: the Sa_dens import when present (F90:503-508, 657); else the Sa_pbot branch rhoa = pbot/(287.058*(1+0.608*Qa)*Tair) when Tair /= 0, else 1.2 (F90:669-679), [kg/m3]"
    },
    "Tf": {
      "type": "unknown",
      "units": "degC",
      "description": "ocean freezing temperature under tfrz_option = 'mushy' (icepack_sea_freezing_temperature, icepack_therm_shared.F90:404-406; the Assur-1958 liquidus of icepack_mushy_physics.F90:227-261), used by the Faii_lwup fix, [C]"
    },
    "aice": {
      "type": "unknown",
      "units": "1",
      "description": "aggregate ice concentration aice = sum_n aicen (icepack_aggregate; the coupling ice fraction of ice_state%aice), [-]"
    },
    "vice": {
      "type": "unknown",
      "units": "m",
      "description": "aggregate ice volume per unit grid-cell area vice = sum_n vicen, [m]"
    },
    "vsno": {
      "type": "unknown",
      "units": "m",
      "description": "aggregate snow volume per unit grid-cell area vsno = sum_n vsnon, [m]"
    },
    "ailohi": {
      "type": "unknown",
      "units": "1",
      "description": "ice area for the coupler scaling: ailohi = min(aice, 1) (ice_import_export.F90:949), [-]"
    },
    "Tsrf": {
      "type": "unknown",
      "units": "K",
      "description": "ice surface temperature in Kelvin, the trcr(:,nt_Tsfc) aggregate: Tsrf = Tffresh + sum_n(Tsfc*aicen)/ailohi (F90:950-951; icepack_aggregate), [K]"
    },
    "alvdr": {
      "type": "unknown",
      "units": "1",
      "description": "aggregate visible-direct albedo Si_avsdr = [sum_n(alvdrn*aicen)]/aice, the coupling_prep aggregation (CICE_RunMod.F90:549-582) divided by aice in scale_fluxes (ice_flux.F90:1587; direct = diffuse under the ccsm3 scheme, icepack_shortwave.F90:568-572), [-]"
    },
    "alidr": {
      "type": "unknown",
      "units": "1",
      "description": "aggregate near-IR-direct albedo Si_anidr = [sum_n(alidrn*aicen)]/aice (CICE_RunMod.F90:549-582; ice_flux.F90:1588), [-]"
    },
    "alvdf": {
      "type": "unknown",
      "units": "1",
      "description": "aggregate visible-diffuse albedo Si_avsdf = [sum_n(alvdfn*aicen)]/aice (CICE_RunMod.F90:549-582; ice_flux.F90:1589), [-]"
    },
    "alidf": {
      "type": "unknown",
      "units": "1",
      "description": "aggregate near-IR-diffuse albedo Si_anidf = [sum_n(alidfn*aicen)]/aice (CICE_RunMod.F90:549-582; ice_flux.F90:1590), [-]"
    },
    "fsens": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "aggregate sensible heat flux Faii_sen = [sum_n(fsensn*aicen)]/aice (merge_fluxes, icepack_flux.F90:204; divided by aice in scale_fluxes, ice_flux.F90:1570), [W/m2]"
    },
    "flat": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "aggregate latent heat flux Faii_lat = [sum_n(flatn*aicen)]/aice (icepack_flux.F90:206; ice_flux.F90:1571), [W/m2]"
    },
    "fswabs": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "aggregate shortwave absorbed in ice and ocean Faii_swnet = [sum_n(swabs*aicen)]/aice (icepack_flux.F90:210; ice_flux.F90:1572), [W/m2]"
    },
    "flwout": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "aggregate outgoing longwave: flwout = [sum_n((flwoutn-(1-emissivity)*flw)*aicen)]/aice (icepack_flux.F90:213-215; emissivity = 0.95 from the D-class ice_in forcing_nml, so 1-emissivity = 0.05; ice_flux.F90:1573), [W/m2]"
    },
    "evap": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "aggregate evaporative water flux Faii_evap = [sum_n(evapn*aicen)]/aice (icepack_flux.F90:219; ice_flux.F90:1574), [kg/m2/s]"
    },
    "fhocn": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "aggregate net heat flux to the ocean Fioi_melth = [sum_n(fhocnn*aicen)]/aice (icepack_flux.F90:253; ice_flux.F90:1581), [W/m2]"
    },
    "fresh": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "aggregate fresh-water flux to the ocean Fioi_meltw = [sum_n(freshn*aicen)]/aice (icepack_flux.F90:255; ice_flux.F90:1579), [kg/m2/s]"
    },
    "fsalt": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "aggregate salt flux to the ocean Fioi_salt = [sum_n(fsaltn*aicen)]/aice (icepack_flux.F90:257; ice_flux.F90:1580), [kg/m2/s]"
    },
    "Si_ifrac": {
      "type": "unknown",
      "units": "1",
      "description": "ice fraction sent to the mediator: Si_ifrac = ailohi (ice_import_export.F90:1044-1045), [-]"
    },
    "Si_t": {
      "type": "unknown",
      "units": "K",
      "description": "surface temperature of the ice-covered portion in Kelvin: Si_t = Tsrf (F90:1073-1074; the state_setexport ifrac=ailohi scaling divides by the ice fraction on the mediator side), [K]"
    },
    "Si_avsdr": {
      "type": "unknown",
      "units": "1",
      "description": "visible-direct albedo state export Si_avsdr = alvdr (F90:1077-1078), [-]"
    },
    "Si_anidr": {
      "type": "unknown",
      "units": "1",
      "description": "near-IR-direct albedo state export Si_anidr = alidr (F90:1081-1082), [-]"
    },
    "Si_avsdf": {
      "type": "unknown",
      "units": "1",
      "description": "visible-diffuse albedo state export Si_avsdf = alvdf (F90:1085-1086), [-]"
    },
    "Si_anidf": {
      "type": "unknown",
      "units": "1",
      "description": "near-IR-diffuse albedo state export Si_anidf = alidf (F90:1089-1090), [-]"
    },
    "Si_vsno": {
      "type": "unknown",
      "units": "m",
      "description": "snow volume state export Si_vsno = vsno (F90:1105-1106), [m]"
    },
    "Si_vice": {
      "type": "unknown",
      "units": "m",
      "description": "ice volume state export Si_vice = vice (F90:1109-1110), [m]"
    },
    "Si_snowh": {
      "type": "unknown",
      "units": "m",
      "description": "snow depth over the ice-covered area: Si_snowh = vsno/ailohi for ailohi > 0, else 0 (F90:1121-1129), [m]"
    },
    "Faii_taux": {
      "type": "unknown",
      "units": "N/m^2",
      "description": "zonal air-ice stress export: Faii_taux = (strairxT/aice)*mod2med_areacor (the scale_fluxes division, ice_flux.F90:1568, and the export F90:1052-1057; the Fortran rotates the T-point stress to lat-lon with ANGLET, F90:962-964 - the identity on the single-cell skeleton), [N/m2]"
    },
    "Faii_tauy": {
      "type": "unknown",
      "units": "N/m^2",
      "description": "meridional air-ice stress export: Faii_tauy = (strairyT/aice)*mod2med_areacor (ice_flux.F90:1569; F90:1058-1063), [N/m2]"
    },
    "Faii_lat": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "latent heat flux export Faii_lat = flat*mod2med_areacor (F90:1064-1069), [W/m2]"
    },
    "Faii_sen": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "sensible heat flux export Faii_sen = fsens*mod2med_areacor (F90:1070-1075), [W/m2]"
    },
    "Faii_lwup": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "outgoing longwave export Faii_lwup = flwout*mod2med_areacor with the fix: where flwout > -puny the Fortran substitutes -stefan_boltzmann*(Tf+Tffresh)^4/ailohi (F90:1149-1164, the aice_init = 0 case; tmask guard dropped on the single-cell skeleton), [W/m2]"
    },
    "Faii_evap": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "evaporative water flux export Faii_evap = evap*mod2med_areacor (F90:1166-1171), [kg/m2/s]"
    },
    "Faii_swnet": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "shortwave absorbed in ice and ocean export Faii_swnet = fswabs*mod2med_areacor (F90:1172-1177), [W/m2]"
    },
    "Fioi_swpen": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "shortwave through the ice to the ocean export Fioi_swpen = fswthru*mod2med_areacor (F90:1180-1185), [W/m2]"
    },
    "Fioi_melth": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "heat flux to the ocean export Fioi_melth = fhocn*mod2med_areacor (F90:1222-1227), [W/m2]"
    },
    "Fioi_meltw": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "fresh-water flux to the ocean export Fioi_meltw = fresh*mod2med_areacor (F90:1228-1233), [kg/m2/s]"
    },
    "Fioi_salt": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "salt flux to the ocean export Fioi_salt = fsalt*mod2med_areacor (F90:1234-1239), [kg/m2/s]"
    },
    "Fioi_taux": {
      "type": "unknown",
      "units": "N/m^2",
      "description": "zonal ice-ocean stress export: Fioi_taux = -strocnxT*mod2med_areacor (F90:1240-1245; the Fortran's tauxo = -strocnxT_iavg, the T-point average of the U-point stress strocnxU/aiU of step_dyn_horiz, ice_step_mod.F90:1051-1072, rotated with ANGLET - the single-cell skeleton collapses the X2Y mapping and consumes the dynamics component's full ocean stress taux of dyn_finish, ice_dyn_shared.F90:1345-1348), [N/m2]"
    },
    "Fioi_tauy": {
      "type": "unknown",
      "units": "N/m^2",
      "description": "meridional ice-ocean stress export: Fioi_tauy = -strocnyT*mod2med_areacor (F90:1246-1251), [N/m2]"
    },
    "Sa_z": {
      "type": "parameter",
      "units": "m",
      "default": 10.0,
      "description": "atmosphere reference height of the lowest model level (CMEPS Sa_z, m), [m]"
    },
    "Sa_tbot": {
      "type": "parameter",
      "units": "K",
      "default": 271.0,
      "description": "air temperature at the lowest model level (CMEPS Sa_tbot), [K]"
    },
    "Sa_shum": {
      "type": "parameter",
      "units": "kg/kg",
      "default": 0.002,
      "description": "air specific humidity at the lowest model level (CMEPS Sa_shum), [kg/kg]"
    },
    "Sa_ptem": {
      "type": "parameter",
      "units": "K",
      "default": 271.0,
      "description": "air potential temperature (CMEPS Sa_ptem), [K]"
    },
    "Sa_dens": {
      "type": "parameter",
      "units": "kg/m^3",
      "default": 1.2,
      "description": "air density (CMEPS Sa_dens), [kg/m3]"
    },
    "Sa_pbot": {
      "type": "parameter",
      "units": "Pa",
      "default": 100000.0,
      "description": "air pressure at the lowest model level (CMEPS Sa_pbot), [Pa]"
    },
    "Sa_u": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.0,
      "description": "x wind velocity at zlvl (CMEPS Sa_u), [m/s]"
    },
    "Sa_v": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.0,
      "description": "y wind velocity at zlvl (CMEPS Sa_v), [m/s]"
    },
    "So_t": {
      "type": "parameter",
      "units": "degC",
      "default": -1.8,
      "description": "sea surface temperature (CMEPS So_t, degC), [C]"
    },
    "So_s": {
      "type": "parameter",
      "units": "ppt",
      "default": 34.0,
      "description": "sea surface salinity (CMEPS So_s), [ppt]"
    },
    "So_u": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.0,
      "description": "ocean surface current, x (CMEPS So_u), [m/s]"
    },
    "So_v": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.0,
      "description": "ocean surface current, y (CMEPS So_v), [m/s]"
    },
    "So_dhdx": {
      "type": "parameter",
      "units": "1",
      "default": 0.0,
      "description": "x sea-surface slope (CMEPS So_dhdx), [-]"
    },
    "So_dhdy": {
      "type": "parameter",
      "units": "1",
      "default": 0.0,
      "description": "y sea-surface slope (CMEPS So_dhdy), [-]"
    },
    "Fioo_q": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 0.0,
      "description": "ocean-to-ice heat flux (CMEPS Fioo_q, the SOM freezing-melting flux), [W/m2]"
    },
    "Faxa_swvdr": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 0.0,
      "description": "downward shortwave, visible, direct (CMEPS Faxa_swvdr), [W/m2]"
    },
    "Faxa_swndr": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 0.0,
      "description": "downward shortwave, near-IR, direct (CMEPS Faxa_swndr), [W/m2]"
    },
    "Faxa_swvdf": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 0.0,
      "description": "downward shortwave, visible, diffuse (CMEPS Faxa_swvdf), [W/m2]"
    },
    "Faxa_swndf": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 0.0,
      "description": "downward shortwave, near-IR, diffuse (CMEPS Faxa_swndf), [W/m2]"
    },
    "Faxa_lwdn": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 200.0,
      "description": "downward longwave radiation (CMEPS Faxa_lwdn), [W/m2]"
    },
    "Faxa_rain": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 0.0,
      "description": "rainfall rate (CMEPS Faxa_rain, kg/m2/s = mm/s of water), [kg/m2/s]"
    },
    "Faxa_snow": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 0.0,
      "description": "snowfall rate (CMEPS Faxa_snow, kg/m2/s = mm/s of water), [kg/m2/s]"
    },
    "Sa_ptem_dens_present": {
      "type": "parameter",
      "units": "1",
      "default": 1.0,
      "description": "1 when the mediator sends Sa_ptem and Sa_dens (the primary potT/rhoa branch of ice_import_export.F90:503-515); 0/1 stands in for the Fortran state field check, [-]"
    },
    "Sa_pbot_present": {
      "type": "parameter",
      "units": "1",
      "default": 0.0,
      "description": "1 when the mediator sends Sa_pbot instead (the potT/rhoa fallback branch, F90:515-527, 658-681); 0/1 stands in for the state field check, [-]"
    },
    "med2mod_areacor": {
      "type": "parameter",
      "units": "1",
      "default": 1.0,
      "description": "mediator-to-model area correction factor applied to the imported flux fields (state_getimport areacor, ice_import_export.F90:529-575), ~1 on the ice mesh, [-]"
    },
    "mod2med_areacor": {
      "type": "parameter",
      "units": "1",
      "default": 1.0,
      "description": "model-to-mediator area correction factor applied to the exported flux fields (state_setexport areacor, F90:1051-1317), ~1 on the ice mesh, [-]"
    },
    "Tsfc": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "degC",
      "default": 0.0,
      "description": "per-category ice/snow surface temperature (wired from the thermodynamics component; the aggregate trcr(:,nt_Tsfc) of icepack_aggregate weights it by aicen), [C]"
    },
    "aicen": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "1",
      "default": 0.0,
      "description": "per-category ice area fraction (wired from the transport component), [-]"
    },
    "vicen": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "m",
      "default": 0.0,
      "description": "per-category ice volume per unit grid-cell area (wired from the transport component), [m]"
    },
    "aicen_init": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "1",
      "default": 0.0,
      "description": "per-category ice area fraction at the start of the timestep (the Fortran aicen_init of ice_step_mod.F90:395-450, saved before the thermodynamics; the merge_fluxes call of icepack_therm_vertical.F90:3169 passes aicen_init to weight the per-category reference-height fluxes, icepack_flux.F90:180-260), [-]"
    },
    "aice0": {
      "type": "parameter",
      "units": "1",
      "default": 0.0,
      "description": "open-water area fraction (ice_state%aice0; the aice0 input of the ridge distribution Gsum(0), icepack_mechred.F90:851-855), [-]"
    },
    "vsnon": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "m",
      "default": 0.0,
      "description": "per-category snow volume per unit grid-cell area (wired from the transport component), [m]"
    },
    "alvdrn": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "1",
      "default": 0.0,
      "description": "per-category visible-direct albedo (wired from the thermodynamics component), [-]"
    },
    "alidrn": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "1",
      "default": 0.0,
      "description": "per-category near-IR-direct albedo, [-]"
    },
    "alvdfn": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "1",
      "default": 0.0,
      "description": "per-category visible-diffuse albedo, [-]"
    },
    "alidfn": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "1",
      "default": 0.0,
      "description": "per-category near-IR-diffuse albedo, [-]"
    },
    "fsensn": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "W/m^2",
      "default": 0.0,
      "description": "per-category sensible heat flux (wired from the thermodynamics component), [W/m2]"
    },
    "flatn": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "W/m^2",
      "default": 0.0,
      "description": "per-category latent heat flux, [W/m2]"
    },
    "swabs": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "W/m^2",
      "default": 0.0,
      "description": "per-category total shortwave absorbed at the surface, [W/m2]"
    },
    "flwoutn": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "W/m^2",
      "default": 0.0,
      "description": "per-category outgoing longwave flux, [W/m2]"
    },
    "Tsfcn": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "degC",
      "default": 0.0,
      "description": "per-category ice/snow surface temperature at the start of the timestep (the Fortran Tsfc of the atmosphere call, icepack_atmo.F90:234; the same trcr(:,nt_Tsfc) field as Tsfc but read before the thermodynamics update, wired from the thermodynamics component), [C]"
    },
    "evapn": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "kg/m^2/s",
      "default": 0.0,
      "description": "per-category sublimation/condensation water flux, [kg/m2/s]"
    },
    "fhocnn": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "W/m^2",
      "default": 0.0,
      "description": "per-category net heat flux to the ocean, [W/m2]"
    },
    "freshn": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "kg/m^2/s",
      "default": 0.0,
      "description": "per-category fresh-water flux to the ocean, [kg/m2/s]"
    },
    "fsaltn": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "kg/m^2/s",
      "default": 0.0,
      "description": "per-category salt flux to the ocean, [kg/m2/s]"
    },
    "strairxT": {
      "type": "parameter",
      "units": "N/m^2",
      "default": 0.0,
      "description": "T-point x air-ice stress (wired from the assembly Control model, the atmo_boundary_const stress of icepack_atmo.F90:460-464 aggregated by aicen in merge_fluxes, icepack_flux.F90:187-189, and divided by aice in scale_fluxes, ice_flux.F90:1568), [N/m2]"
    },
    "uvelT": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.0,
      "description": "x ice velocity at T points (the uvelT_icep reconstruction of ice_step_mod.F90:114-128, the uarea-weighted average of the U-point uvel used by the atmosphere calculation, icepack_atmo.F90:206; wired from the dynamics component), [m/s]"
    },
    "vvelT": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.0,
      "description": "y ice velocity at T points (the vvelT_icep reconstruction of ice_step_mod.F90:114-128, icepack_atmo.F90:207), [m/s]"
    },
    "strairyT": {
      "type": "parameter",
      "units": "N/m^2",
      "default": 0.0,
      "description": "T-point y air-ice stress (merge_fluxes, icepack_flux.F90:187-189; scale_fluxes, ice_flux.F90:1569), [N/m2]"
    },
    "strocnxT": {
      "type": "parameter",
      "units": "N/m^2",
      "default": 0.0,
      "description": "x ice-ocean stress at T points for the export sign flip (wired from the dynamics component's full ocean stress taux, dyn_finish, ice_dyn_shared.F90:1345-1348; see Fioi_taux), [N/m2]"
    },
    "strocnyT": {
      "type": "parameter",
      "units": "N/m^2",
      "default": 0.0,
      "description": "y ice-ocean stress at T points (wired from the dynamics component's tauy), [N/m2]"
    },
    "Si_imask": {
      "type": "parameter",
      "units": "1",
      "default": 0.0,
      "description": "ocean mask sent to the mediator: Si_imask = ocn_gridcell_frac on the meshnc grid, else nint(hm) (F90:1047-1070); a grid field, deferred on the single-cell skeleton, [-]"
    },
    "Si_u10": {
      "type": "unknown",
      "units": "m/s",
      "description": "10-m atmosphere reference wind speed export (F90:1093-1094): the similarity-scheme Uref (atmo_boundary_layer, icepack_atmo.F90:374-378, the highfreq relative wind) aggregated by aicen_init in merge_fluxes (icepack_flux.F90:180-260) and divided by the post-thermo aice in scale_fluxes (ice_flux.F90:1565-1592), [m/s]"
    },
    "Si_tref": {
      "type": "unknown",
      "units": "K",
      "description": "2-m reference temperature export (F90:1097-1098): the similarity-scheme Tref (icepack_atmo.F90:366-369) aggregated by aicen_init and divided by the post-thermo aice, [K]"
    },
    "Si_qref": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "2-m reference specific humidity export (F90:1101-1102): the similarity-scheme Qref (icepack_atmo.F90:370-372) aggregated by aicen_init and divided by the post-thermo aice, [kg/kg]"
    },
    "Si_thick": {
      "type": "parameter",
      "units": "m",
      "default": 0.0,
      "description": "floe thickness to the wave component (F90:1136-1141, floethick = vice/aice for aice > puny): the flds_wave coupling is deferred, [m]"
    },
    "Si_floediam": {
      "type": "parameter",
      "units": "m",
      "default": 0.0,
      "description": "floe diameter to the wave component (F90:1143-1161): the flds_wave coupling is deferred, [m]"
    },
    "Fioi_swpen_vdr": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 0.0,
      "description": "per-band shortwave through the ice, visible direct (F90:1193-1198): the per-band fswthru_* fields are not carried by the stage-2 thermodynamics skeleton, deferred, [W/m2]"
    },
    "Fioi_swpen_vdf": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 0.0,
      "description": "per-band shortwave through the ice, visible diffuse (F90:1199-1204), deferred, [W/m2]"
    },
    "Fioi_swpen_idr": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 0.0,
      "description": "per-band shortwave through the ice, near-IR direct (F90:1205-1210), deferred, [W/m2]"
    },
    "Fioi_swpen_idf": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 0.0,
      "description": "per-band shortwave through the ice, near-IR diffuse (F90:1211-1216), deferred, [W/m2]"
    },
    "Fioi_bcpho": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 0.0,
      "description": "hydrophobic black-carbon flux to the ocean (F90:1272-1277): aerosol coupling (Faxa_bcph/Faxa_dstwet/Faxa_dstdry imports, F90:684-731) is deferred, [kg/m2/s]"
    },
    "Fioi_bcphi": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 0.0,
      "description": "hydrophilic black-carbon flux to the ocean (F90:1278-1283), deferred, [kg/m2/s]"
    },
    "Fioi_flxdst": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 0.0,
      "description": "dust flux to the ocean (F90:1284-1289), deferred, [kg/m2/s]"
    },
    "Fioi_meltw_wiso": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 0.0,
      "description": "water-isotope melt-water flux (F90:1294-1304): isotope tracers are off, deferred, [kg/m2/s]"
    },
    "Faii_evap_wiso": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 0.0,
      "description": "water-isotope evaporative flux (F90:1306-1316), deferred, [kg/m2/s]"
    },
    "Si_qref_wiso": {
      "type": "parameter",
      "units": "kg/kg",
      "default": 0.0,
      "description": "water-isotope reference humidity (F90:1317-1321), deferred, [kg/kg]"
    },
    "ustar_0": {
      "type": "unknown",
      "units": "m/s",
      "description": "per-category turbulent scale velocity at the neutral first guess ustar = rdn*vmag (icepack_atmo.F90:258), [m/s]",
      "shape": [
        "ncat"
      ]
    },
    "tstar_0": {
      "type": "unknown",
      "units": "K",
      "description": "per-category turbulent scale temperature at the neutral first guess ustar = rdn*vmag (icepack_atmo.F90:259), [m/s]",
      "shape": [
        "ncat"
      ]
    },
    "qstar_0": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "per-category turbulent scale humidity at the neutral first guess ustar = rdn*vmag (icepack_atmo.F90:260), [m/s]",
      "shape": [
        "ncat"
      ]
    },
    "ustar_1": {
      "type": "unknown",
      "units": "m/s",
      "description": "per-category turbulent scale velocity at iteration 1 (F90:294), [m/s]",
      "shape": [
        "ncat"
      ]
    },
    "tstar_1": {
      "type": "unknown",
      "units": "K",
      "description": "per-category turbulent scale temperature at iteration 1 (F90:295), [K]",
      "shape": [
        "ncat"
      ]
    },
    "qstar_1": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "per-category turbulent scale humidity at iteration 1 (F90:296), [kg/kg]",
      "shape": [
        "ncat"
      ]
    },
    "hol_1": {
      "type": "unknown",
      "units": "1",
      "description": "per-category stability parameter at iteration 1 (compute_stability_parameter, icepack_atmo.F90:985-989), [-]",
      "shape": [
        "ncat"
      ]
    },
    "stable_1": {
      "type": "unknown",
      "units": "1",
      "description": "per-category unit stability step at iteration 1 (F90:1015), [-]",
      "shape": [
        "ncat"
      ]
    },
    "psimh_1": {
      "type": "unknown",
      "units": "1",
      "description": "per-category momentum stability function at iteration 1 (F90:1030), [-]",
      "shape": [
        "ncat"
      ]
    },
    "psixh_1": {
      "type": "unknown",
      "units": "1",
      "description": "per-category scalar stability function at iteration 1, [-]",
      "shape": [
        "ncat"
      ]
    },
    "rd_1": {
      "type": "unknown",
      "units": "1",
      "description": "per-category momentum transfer coefficient at iteration 1 (F90:289), [-]",
      "shape": [
        "ncat"
      ]
    },
    "rh_1": {
      "type": "unknown",
      "units": "1",
      "description": "per-category heat transfer coefficient at iteration 1 (F90:290), [-]",
      "shape": [
        "ncat"
      ]
    },
    "re_1": {
      "type": "unknown",
      "units": "1",
      "description": "per-category humidity transfer coefficient at iteration 1 (F90:291), [-]",
      "shape": [
        "ncat"
      ]
    },
    "ustar_2": {
      "type": "unknown",
      "units": "m/s",
      "description": "per-category turbulent scale velocity at iteration 2 (F90:294), [m/s]",
      "shape": [
        "ncat"
      ]
    },
    "tstar_2": {
      "type": "unknown",
      "units": "K",
      "description": "per-category turbulent scale temperature at iteration 2 (F90:295), [K]",
      "shape": [
        "ncat"
      ]
    },
    "qstar_2": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "per-category turbulent scale humidity at iteration 2 (F90:296), [kg/kg]",
      "shape": [
        "ncat"
      ]
    },
    "hol_2": {
      "type": "unknown",
      "units": "1",
      "description": "per-category stability parameter at iteration 2 (compute_stability_parameter, icepack_atmo.F90:985-989), [-]",
      "shape": [
        "ncat"
      ]
    },
    "stable_2": {
      "type": "unknown",
      "units": "1",
      "description": "per-category unit stability step at iteration 2 (F90:1015), [-]",
      "shape": [
        "ncat"
      ]
    },
    "psimh_2": {
      "type": "unknown",
      "units": "1",
      "description": "per-category momentum stability function at iteration 2 (F90:1030), [-]",
      "shape": [
        "ncat"
      ]
    },
    "psixh_2": {
      "type": "unknown",
      "units": "1",
      "description": "per-category scalar stability function at iteration 2, [-]",
      "shape": [
        "ncat"
      ]
    },
    "rd_2": {
      "type": "unknown",
      "units": "1",
      "description": "per-category momentum transfer coefficient at iteration 2 (F90:289), [-]",
      "shape": [
        "ncat"
      ]
    },
    "rh_2": {
      "type": "unknown",
      "units": "1",
      "description": "per-category heat transfer coefficient at iteration 2 (F90:290), [-]",
      "shape": [
        "ncat"
      ]
    },
    "re_2": {
      "type": "unknown",
      "units": "1",
      "description": "per-category humidity transfer coefficient at iteration 2 (F90:291), [-]",
      "shape": [
        "ncat"
      ]
    },
    "ustar_3": {
      "type": "unknown",
      "units": "m/s",
      "description": "per-category turbulent scale velocity at iteration 3 (F90:294), [m/s]",
      "shape": [
        "ncat"
      ]
    },
    "tstar_3": {
      "type": "unknown",
      "units": "K",
      "description": "per-category turbulent scale temperature at iteration 3 (F90:295), [K]",
      "shape": [
        "ncat"
      ]
    },
    "qstar_3": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "per-category turbulent scale humidity at iteration 3 (F90:296), [kg/kg]",
      "shape": [
        "ncat"
      ]
    },
    "hol_3": {
      "type": "unknown",
      "units": "1",
      "description": "per-category stability parameter at iteration 3 (compute_stability_parameter, icepack_atmo.F90:985-989), [-]",
      "shape": [
        "ncat"
      ]
    },
    "stable_3": {
      "type": "unknown",
      "units": "1",
      "description": "per-category unit stability step at iteration 3 (F90:1015), [-]",
      "shape": [
        "ncat"
      ]
    },
    "psimh_3": {
      "type": "unknown",
      "units": "1",
      "description": "per-category momentum stability function at iteration 3 (F90:1030), [-]",
      "shape": [
        "ncat"
      ]
    },
    "psixh_3": {
      "type": "unknown",
      "units": "1",
      "description": "per-category scalar stability function at iteration 3, [-]",
      "shape": [
        "ncat"
      ]
    },
    "rd_3": {
      "type": "unknown",
      "units": "1",
      "description": "per-category momentum transfer coefficient at iteration 3 (F90:289), [-]",
      "shape": [
        "ncat"
      ]
    },
    "rh_3": {
      "type": "unknown",
      "units": "1",
      "description": "per-category heat transfer coefficient at iteration 3 (F90:290), [-]",
      "shape": [
        "ncat"
      ]
    },
    "re_3": {
      "type": "unknown",
      "units": "1",
      "description": "per-category humidity transfer coefficient at iteration 3 (F90:291), [-]",
      "shape": [
        "ncat"
      ]
    },
    "ustar_4": {
      "type": "unknown",
      "units": "m/s",
      "description": "per-category turbulent scale velocity at iteration 4 (F90:294), [m/s]",
      "shape": [
        "ncat"
      ]
    },
    "tstar_4": {
      "type": "unknown",
      "units": "K",
      "description": "per-category turbulent scale temperature at iteration 4 (F90:295), [K]",
      "shape": [
        "ncat"
      ]
    },
    "qstar_4": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "per-category turbulent scale humidity at iteration 4 (F90:296), [kg/kg]",
      "shape": [
        "ncat"
      ]
    },
    "hol_4": {
      "type": "unknown",
      "units": "1",
      "description": "per-category stability parameter at iteration 4 (compute_stability_parameter, icepack_atmo.F90:985-989), [-]",
      "shape": [
        "ncat"
      ]
    },
    "stable_4": {
      "type": "unknown",
      "units": "1",
      "description": "per-category unit stability step at iteration 4 (F90:1015), [-]",
      "shape": [
        "ncat"
      ]
    },
    "psimh_4": {
      "type": "unknown",
      "units": "1",
      "description": "per-category momentum stability function at iteration 4 (F90:1030), [-]",
      "shape": [
        "ncat"
      ]
    },
    "psixh_4": {
      "type": "unknown",
      "units": "1",
      "description": "per-category scalar stability function at iteration 4, [-]",
      "shape": [
        "ncat"
      ]
    },
    "rd_4": {
      "type": "unknown",
      "units": "1",
      "description": "per-category momentum transfer coefficient at iteration 4 (F90:289), [-]",
      "shape": [
        "ncat"
      ]
    },
    "rh_4": {
      "type": "unknown",
      "units": "1",
      "description": "per-category heat transfer coefficient at iteration 4 (F90:290), [-]",
      "shape": [
        "ncat"
      ]
    },
    "re_4": {
      "type": "unknown",
      "units": "1",
      "description": "per-category humidity transfer coefficient at iteration 4 (F90:291), [-]",
      "shape": [
        "ncat"
      ]
    },
    "ustar_5": {
      "type": "unknown",
      "units": "m/s",
      "description": "per-category turbulent scale velocity at iteration 5 (F90:294), [m/s]",
      "shape": [
        "ncat"
      ]
    },
    "tstar_5": {
      "type": "unknown",
      "units": "K",
      "description": "per-category turbulent scale temperature at iteration 5 (F90:295), [K]",
      "shape": [
        "ncat"
      ]
    },
    "qstar_5": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "per-category turbulent scale humidity at iteration 5 (F90:296), [kg/kg]",
      "shape": [
        "ncat"
      ]
    },
    "hol_5": {
      "type": "unknown",
      "units": "1",
      "description": "per-category stability parameter at iteration 5 (compute_stability_parameter, icepack_atmo.F90:985-989), [-]",
      "shape": [
        "ncat"
      ]
    },
    "stable_5": {
      "type": "unknown",
      "units": "1",
      "description": "per-category unit stability step at iteration 5 (F90:1015), [-]",
      "shape": [
        "ncat"
      ]
    },
    "psimh_5": {
      "type": "unknown",
      "units": "1",
      "description": "per-category momentum stability function at iteration 5 (F90:1030), [-]",
      "shape": [
        "ncat"
      ]
    },
    "psixh_5": {
      "type": "unknown",
      "units": "1",
      "description": "per-category scalar stability function at iteration 5, [-]",
      "shape": [
        "ncat"
      ]
    },
    "rd_5": {
      "type": "unknown",
      "units": "1",
      "description": "per-category momentum transfer coefficient at iteration 5 (F90:289), [-]",
      "shape": [
        "ncat"
      ]
    },
    "rh_5": {
      "type": "unknown",
      "units": "1",
      "description": "per-category heat transfer coefficient at iteration 5 (F90:290), [-]",
      "shape": [
        "ncat"
      ]
    },
    "re_5": {
      "type": "unknown",
      "units": "1",
      "description": "per-category humidity transfer coefficient at iteration 5 (F90:291), [-]",
      "shape": [
        "ncat"
      ]
    },
    "vmag_rel": {
      "type": "unknown",
      "units": "m/s",
      "description": "magnitude of the wind relative to the ice (atmo_boundary_layer, icepack_atmo.F90:206-207), [m/s]"
    },
    "vmag": {
      "type": "unknown",
      "units": "m/s",
      "description": "high-frequency wind-ice speed difference vmag = max(0.5, vmag_rel) (icepack_atmo.F90:176-180, 205-210), [m/s]"
    },
    "rdn": {
      "type": "unknown",
      "units": "1",
      "description": "neutral drag coefficient rdn = vonkar/log(zref/iceruf) (icepack_atmo.F90:215), [-]"
    },
    "al2": {
      "type": "unknown",
      "units": "1",
      "description": "log(zref/zTrf) height factor of the 2-m reference diagnostics (icepack_atmo.F90:168; zTrf = 2 m, F90:164), [-]"
    },
    "alzm": {
      "type": "unknown",
      "units": "1",
      "description": "log(zlvl/zref) height factor at the lowest model level (icepack_atmo.F90:241), [-]"
    },
    "alzs": {
      "type": "unknown",
      "units": "1",
      "description": "log(zlvl/zref) height factor at the surface (alzs = alzm in the absence of the zlvs input, icepack_atmo.F90:242-246), [-]"
    },
    "thva": {
      "type": "unknown",
      "units": "K",
      "description": "virtual potential temperature thva = potT*(1 + zvir*Qa) (icepack_atmo.F90:239), [K]"
    },
    "cpvir": {
      "type": "unknown",
      "units": "1",
      "description": "cp_wv/cp_air - 1 = 0.801 (icepack_atmo.F90:174; icepack_parameters.F90:281-282), [-]"
    },
    "TsfK": {
      "type": "unknown",
      "units": "K",
      "description": "per-category surface temperature in Kelvin TsfK = Tsfcn + Tffresh (icepack_atmo.F90:234), [K]",
      "shape": [
        "ncat"
      ]
    },
    "delt": {
      "type": "unknown",
      "units": "K",
      "description": "per-category potential-temperature difference delt = potT - TsfK (icepack_atmo.F90:235), [K]",
      "shape": [
        "ncat"
      ]
    },
    "qsat": {
      "type": "unknown",
      "units": "kg/m^3",
      "description": "per-category saturation humidity over ice qsat = qqqice*exp(-TTTice/TsfK) (icepack_atmo.F90:201-202, 236), [kg/m3]",
      "shape": [
        "ncat"
      ]
    },
    "ssq": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "per-category saturation surface humidity ssq = qsat/rhoa (icepack_atmo.F90:237), [kg/kg]",
      "shape": [
        "ncat"
      ]
    },
    "delq": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "per-category specific-humidity difference delq = Qa - ssq (icepack_atmo.F90:240), [kg/kg]",
      "shape": [
        "ncat"
      ]
    },
    "cp": {
      "type": "unknown",
      "units": "J/kg/K",
      "description": "per-category specific heat of air at constant pressure cp = cp_air*(1 + cpvir*ssq) (icepack_atmo.F90:247), [J/kg/K]",
      "shape": [
        "ncat"
      ]
    },
    "hols": {
      "type": "unknown",
      "units": "1",
      "description": "per-category stability parameter at the 2-m reference height hols = hol*zTrf/zlvl (icepack_atmo.F90:364), [-]",
      "shape": [
        "ncat"
      ]
    },
    "psix2": {
      "type": "unknown",
      "units": "1",
      "description": "per-category 2-m scalar stability function correction (icepack_atmo.F90:365), [-]",
      "shape": [
        "ncat"
      ]
    },
    "Trefn": {
      "type": "unknown",
      "units": "K",
      "description": "per-category 2-m reference temperature (icepack_atmo.F90:366-369), masked to 0 for negligible categories (the Fortran merge over aicen > puny of the merge_fluxes call, icepack_flux.F90:190-202), [K]",
      "shape": [
        "ncat"
      ]
    },
    "Qrefn": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "per-category 2-m reference specific humidity (icepack_atmo.F90:370-372), masked to 0 for negligible categories, [kg/kg]",
      "shape": [
        "ncat"
      ]
    },
    "Urefn": {
      "type": "unknown",
      "units": "m/s",
      "description": "per-category 10-m reference wind speed (icepack_atmo.F90:374-378), masked to 0 for negligible categories, [m/s]",
      "shape": [
        "ncat"
      ]
    },
    "Tref_merged": {
      "type": "unknown",
      "units": "K",
      "description": "aicen_init-weighted sum of the per-category reference temperatures sum_n(Trefn*aicen_init) (merge_fluxes, icepack_flux.F90:180-202), [K]"
    },
    "Qref_merged": {
      "type": "unknown",
      "units": "kg/kg",
      "description": "aicen_init-weighted sum of the per-category reference humidities sum_n(Qrefn*aicen_init), [kg/kg]"
    },
    "Uref_merged": {
      "type": "unknown",
      "units": "m/s",
      "description": "aicen_init-weighted sum of the per-category reference wind speeds sum_n(Urefn*aicen_init), [m/s]"
    },
    "gsum0": {
      "type": "unknown",
      "units": "1",
      "description": "open-water term of the ridge cumulative distribution Gsum(0) = aice0 for aice0 > puny else 0 (ridge_itd, icepack_mechred.F90:851-855), [-]"
    },
    "gsum": {
      "type": "unknown",
      "units": "1",
      "description": "unnormalized cumulative thickness distribution Gsum(n) (ridge_itd, icepack_mechred.F90:858-880), [-]",
      "shape": [
        "ncat"
      ]
    },
    "gsum_total": {
      "type": "unknown",
      "units": "1",
      "description": "total participating area Gsum(ncat) (F90:884), [-]"
    },
    "work": {
      "type": "unknown",
      "units": "1",
      "description": "normalization work = 1/Gsum(ncat) for Gsum(ncat) > 0, else 0 (F90:884-885), [-]"
    },
    "gsum_norm": {
      "type": "unknown",
      "units": "1",
      "description": "normalized cumulative distribution Gsum(n)*work (F90:886-888), [-]",
      "shape": [
        "ncat"
      ]
    },
    "gsum0_norm": {
      "type": "unknown",
      "units": "1",
      "description": "normalized open-water term Gsum(0)*work (F90:886-888), [-]"
    },
    "apartic0": {
      "type": "unknown",
      "units": "1",
      "description": "participation function of open water apartic(0) (ridge_itd, icepack_mechred.F90:929-933), [-]"
    },
    "apartic": {
      "type": "unknown",
      "units": "1",
      "description": "per-category participation function apartic(n) = [exp(-Gsum(n-1)/astar) - exp(-Gsum(n)/astar)]/(1 - exp(-astari)) (F90:929-933), [-]",
      "shape": [
        "ncat"
      ]
    },
    "hi_rdg": {
      "type": "unknown",
      "units": "m",
      "description": "per-category thickness of the ridging ice hi = max(vicen/aicen, puny) for aicen > puny else 0 (F90:1006-1007), [m]",
      "shape": [
        "ncat"
      ]
    },
    "hrmin": {
      "type": "unknown",
      "units": "m",
      "description": "per-category minimum ridge thickness hrmin = min(2*hi, hi + maxraft) (F90:1008), [m]",
      "shape": [
        "ncat"
      ]
    },
    "hrexp": {
      "type": "unknown",
      "units": "m",
      "description": "per-category ridge e-folding thickness hrexp = mu_rdg*sqrt(hi) (F90:1009), [m]",
      "shape": [
        "ncat"
      ]
    },
    "krdg": {
      "type": "unknown",
      "units": "1",
      "description": "per-category mean ridge thickness over the thickness of ridging ice krdg = (hrmin + hrexp)/hi, else the krdg = 1 default (F90:863, 1010), [-]",
      "shape": [
        "ncat"
      ]
    },
    "aksum": {
      "type": "unknown",
      "units": "1",
      "description": "net ice area removed over the total area participating aksum = apartic(0) + sum_n(apartic(n)*(1 - 1/krdg(n))) (F90:1031-1036), [-]"
    },
    "strength": {
      "type": "unknown",
      "units": "N/m",
      "description": "Rothrock ice strength strength = Cf*Cp*sum_n(dh2rdg(n)*apartic(n))/aksum (icepack_ice_strength, icepack_mechred.F90:1660-1712; Cf = 17, F90:261, Cp = 0.5 gravit (rhow-rhoi) rhoi/rhow, F90:2814), [N/m]"
    },
    "fswthru": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "aggregate shortwave transmitted through the ice Fioi_swpen = [sum_n(fswthrun*aicen)]/aice (icepack_flux.F90:247; ice_flux.F90:1582), [W/m2]"
    },
    "fswthrun": {
      "type": "parameter",
      "shape": [
        "ncat"
      ],
      "units": "W/m^2",
      "default": 0.0,
      "description": "per-category shortwave transmitted through the ice into the ocean (the Fortran fswthrun, wired from the thermodynamics component), [W/m2]"
    },
    "evp_divu": {
      "type": "parameter",
      "units": "m^2/s",
      "description": "area-weighted strain-rate divergence at the U corner (dump column divu of cice_evp_stress.csv; strain_rates, ice_dyn_shared.F90:2094-2105 - the B-grid corner strain rates enter the stress law as strain rate x area), [m2/s]",
      "default": 0.0
    },
    "evp_tension": {
      "type": "parameter",
      "units": "m^2/s",
      "description": "tension strain rate at the U corner (dump column tension; strain_rates, F90:2108-2119, x area), [m2/s]",
      "default": 0.0
    },
    "evp_shear": {
      "type": "parameter",
      "units": "m^2/s",
      "description": "shearing strain rate at the U corner (dump column shear; strain_rates, F90:2122-2133, x area), [m2/s]",
      "default": 0.0
    },
    "evp_strength": {
      "type": "parameter",
      "units": "N/m",
      "description": "ice strength P feeding the viscosities (dump column strength of cice_evp_stress.csv; the Rothrock strength of icepack_ice_strength, icepack_mechred.F90:1660-1712, pinned separately above), [N/m]",
      "default": 0.0
    },
    "evp_DminTarea": {
      "type": "parameter",
      "units": "m^2/s",
      "description": "minimum strain-rate denominator of the cell DminTarea = deltaminEVP*tarea (the DminArea input of visc_replpress, ice_dyn_shared.F90:2467-2468; deltaminEVP at ice_init.F90:454; dump column DminTarea), [m2/s]",
      "default": 0.0
    },
    "evp_oldp": {
      "type": "parameter",
      "units": "N/m",
      "description": "EVP sum stress stressp = sigma11 + sigma22 at the start of the subcycle (stressp_1 of stress, ice_dyn_evp.F90:1584-1591; dump column oldp), [N/m]",
      "default": 0.0
    },
    "evp_oldm": {
      "type": "parameter",
      "units": "N/m",
      "description": "EVP difference stress stressm = sigma11 - sigma22 at the start of the subcycle (stressm_1, F90:1593-1600; dump column oldm), [N/m]",
      "default": 0.0
    },
    "evp_old12": {
      "type": "parameter",
      "units": "N/m",
      "description": "EVP shear stress stress12 = sigma12 at the start of the subcycle (stress12_1, F90:1602-1609; dump column old12), [N/m]",
      "default": 0.0
    },
    "evp_arlx1i": {
      "type": "parameter",
      "units": "1",
      "description": "inverse elastic parameter arlx1i = 1/arlx = 1/(2*elasticDamp*ndte) (set_evp_parameters, ice_dyn_shared.F90:476; dump column arlx1i), [-]",
      "default": 0.011574074074074073
    },
    "evp_revp": {
      "type": "parameter",
      "units": "1",
      "description": "revised-EVP flag revp = 0 for classic EVP (set_evp_parameters, F90:473; dump column revp), [-]",
      "default": 0.0
    },
    "evp_denom1": {
      "type": "parameter",
      "units": "1",
      "description": "classic-EVP denominator denom1 = 1/(1+arlx1i) (set_evp_parameters, F90:478; dump column denom1), [-]",
      "default": 0.988558352402746
    },
    "ocn_aiX": {
      "type": "parameter",
      "units": "1",
      "description": "ice concentration at the U point (the aiX argument of stepu, ice_dyn_shared.F90:931; dump column aiX of cice_evp_momentum.csv), [-]",
      "default": 0.0
    },
    "ocn_uold": {
      "type": "parameter",
      "units": "m/s",
      "description": "x ice velocity at the start of the subcycle, the uold of stepu (F90:929-930; dump column uold), [m/s]",
      "default": 0.0
    },
    "ocn_vold": {
      "type": "parameter",
      "units": "m/s",
      "description": "y ice velocity at the start of the subcycle (dump column vold), [m/s]",
      "default": 0.0
    },
    "ocn_uocn": {
      "type": "parameter",
      "units": "m/s",
      "description": "x ocean surface current at the U point (stepu input uocn, F90:931; dump column uocn), [m/s]",
      "default": 0.0
    },
    "ocn_vocn": {
      "type": "parameter",
      "units": "m/s",
      "description": "y ocean surface current at the U point (dump column vocn), [m/s]",
      "default": 0.0
    },
    "ocn_Cw": {
      "type": "parameter",
      "units": "1",
      "description": "ocean-ice neutral drag coefficient Cdn_ocn (dragio = 0.00536, icepack_parameters.F90:266; dump column Cw), [-]",
      "default": 0.00536
    },
    "ocn_TbU": {
      "type": "parameter",
      "units": "N/m^2",
      "description": "seabed stress factor (stepu, ice_dyn_shared.F90:937; zero in every traced row - no landfast grounding in the traced region), [N/m2]",
      "default": 0.0
    },
    "ocn_cosw": {
      "type": "parameter",
      "units": "1",
      "description": "cosine of the ocean-current rotation angle of the water stress (dyn_prep2, F90:817-818; the D-class run has cosw = 1), [-]",
      "default": 1.0
    },
    "ocn_sinw": {
      "type": "parameter",
      "units": "1",
      "description": "sine of the ocean-current rotation angle (dyn_prep2, F90:818; sinw = 0 in the D-class run), [-]",
      "default": 0.0
    },
    "ocn_hemis": {
      "type": "parameter",
      "units": "1",
      "description": "hemisphere factor sign(1,fm) of the water-stress rotation (F90:817-818); not a dump column - bound from the dumped fm of each row (unobservable in this run since sinw = 0), [-]",
      "default": 1.0
    },
    "ocn_u0": {
      "type": "parameter",
      "units": "m/s",
      "description": "velocity floor of the seabed stress denominator (namelist u0 = 5e-5 m/s; dump column u0), [m/s]",
      "default": 5e-05
    },
    "evp_Delta": {
      "type": "unknown",
      "units": "m^2/s",
      "description": "strain-rate invariant of the elliptical yield curve at the U corner, Delta = sqrt(divu^2 + e_factor*(tension^2 + shear^2)) (strain_rates, ice_dyn_shared.F90:2156-2159; dump column Delta), [m2/s]"
    },
    "evp_tmpcalc": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "shared scale of the viscosities and replacement pressure: capping*strength/max(Delta, DminArea) + (1-capping)*strength/(Delta + DminArea) (visc_replpress, ice_dyn_shared.F90:2467-2468; not a dump column - the internal tmpcalc of visc_replpress). The corner strain rates are area-weighted (m2/s), so the corner scale carries kg/(m2/s): the Fortran's nominal kg/s unit divides by the corner area (the area factors cancel in the stress update, where zetax2*divu closes as N/m), [kg/m2/s]"
    },
    "evp_zetax2": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "twice the bulk viscosity zetax2 = (1+Ktens)*tmpcalc (visc_replpress, F90:2469; dump column zetax2). Area-weighted corner value (kg/m2/s - the Fortran's nominal kg/s divides by the corner area, see evp_tmpcalc), [kg/m2/s]"
    },
    "evp_etax2": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "twice the shear viscosity etax2 = epp2i*zetax2 (visc_replpress, F90:2471; dump column etax2). Area-weighted corner value (kg/m2/s), [kg/m2/s]"
    },
    "evp_rep_prs": {
      "type": "unknown",
      "units": "N/m",
      "description": "replacement pressure rep_prs = (1-Ktens)*tmpcalc*Delta (visc_replpress, F90:2470; dump column rep_prs), [N/m]"
    },
    "evp_newp": {
      "type": "unknown",
      "units": "N/m",
      "description": "EVP sum stress after the subcycle update stressp_new = (stressp*(1-arlx1i*revp) + arlx1i*(zetax2*divu - rep_prs))*denom1 (stress, ice_dyn_evp.F90:1584-1591; dump column newp), [N/m]"
    },
    "evp_newm": {
      "type": "unknown",
      "units": "N/m",
      "description": "EVP difference stress after the subcycle update (stress, F90:1593-1600; dump column newm), [N/m]"
    },
    "evp_new12": {
      "type": "unknown",
      "units": "N/m",
      "description": "EVP shear stress after the subcycle update (stress, F90:1602-1609; dump column new12), [N/m]"
    },
    "ocn_vrel": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "relative ocean-ice current times the drag, vrel = aiX*rhow*Cw*|u_ocn - u| (stepu, ice_dyn_shared.F90:931-932; dump column vrel), [kg/m2/s]"
    },
    "ocn_taux": {
      "type": "unknown",
      "units": "N/m^2",
      "description": "x partial ocean-ice stress of the momentum solve taux = vrel*waterx (stepu, F90:933-934; the code comments 'NOTE this is not the entire ocn stress term' - the dyn_finish full form F90:1345-1348 adds the -vrel*uvel term; dump column taux), [N/m2]"
    },
    "ocn_tauy": {
      "type": "unknown",
      "units": "N/m^2",
      "description": "y partial ocean-ice stress tauy = vrel*watery (stepu, F90:935; dump column tauy), [N/m2]"
    },
    "ocn_Cb": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "linear seabed (basal) stress coefficient Cb = TbU/(|u| + u0) (stepu, F90:937; dump column Cb), [kg/m2/s]"
    }
  },
  "equations": [
    {
      "lhs": "zlvl",
      "rhs": "Sa_z"
    },
    {
      "lhs": "Tair",
      "rhs": "Sa_tbot"
    },
    {
      "lhs": "Qa",
      "rhs": "Sa_shum"
    },
    {
      "lhs": "sst",
      "rhs": "So_t"
    },
    {
      "lhs": "sss",
      "rhs": "So_s"
    },
    {
      "lhs": "uocn",
      "rhs": "So_u"
    },
    {
      "lhs": "vocn",
      "rhs": "So_v"
    },
    {
      "lhs": "uatm",
      "rhs": "Sa_u"
    },
    {
      "lhs": "vatm",
      "rhs": "Sa_v"
    },
    {
      "lhs": "ss_tltx",
      "rhs": "So_dhdx"
    },
    {
      "lhs": "ss_tlty",
      "rhs": "So_dhdy"
    },
    {
      "lhs": "frzmlt",
      "rhs": {
        "op": "*",
        "args": [
          "Fioo_q",
          "med2mod_areacor"
        ]
      }
    },
    {
      "lhs": "swvdr",
      "rhs": {
        "op": "*",
        "args": [
          "Faxa_swvdr",
          "med2mod_areacor"
        ]
      }
    },
    {
      "lhs": "swidr",
      "rhs": {
        "op": "*",
        "args": [
          "Faxa_swndr",
          "med2mod_areacor"
        ]
      }
    },
    {
      "lhs": "swvdf",
      "rhs": {
        "op": "*",
        "args": [
          "Faxa_swvdf",
          "med2mod_areacor"
        ]
      }
    },
    {
      "lhs": "swidf",
      "rhs": {
        "op": "*",
        "args": [
          "Faxa_swndf",
          "med2mod_areacor"
        ]
      }
    },
    {
      "lhs": "flw",
      "rhs": {
        "op": "*",
        "args": [
          "Faxa_lwdn",
          "med2mod_areacor"
        ]
      }
    },
    {
      "lhs": "frain",
      "rhs": {
        "op": "*",
        "args": [
          "Faxa_rain",
          "med2mod_areacor"
        ]
      }
    },
    {
      "lhs": "fsnow",
      "rhs": {
        "op": "*",
        "args": [
          "Faxa_snow",
          "med2mod_areacor"
        ]
      }
    },
    {
      "lhs": "potT",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": "==",
            "args": [
              "Sa_ptem_dens_present",
              1.0
            ]
          },
          "Sa_ptem",
          {
            "op": "ifelse",
            "args": [
              {
                "op": "==",
                "args": [
                  "Sa_pbot_present",
                  1.0
                ]
              },
              {
                "op": "ifelse",
                "args": [
                  {
                    "op": ">",
                    "args": [
                      "Sa_pbot",
                      0.0
                    ]
                  },
                  {
                    "op": "*",
                    "args": [
                      "Tair",
                      {
                        "op": "^",
                        "args": [
                          {
                            "op": "/",
                            "args": [
                              {
                                "op": "const",
                                "args": [],
                                "value": 100000.0,
                                "units": "Pa"
                              },
                              "Sa_pbot"
                            ]
                          },
                          0.286
                        ]
                      }
                    ]
                  },
                  0.0
                ]
              },
              0.0
            ]
          }
        ]
      }
    },
    {
      "lhs": "rhoa",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": "==",
            "args": [
              "Sa_ptem_dens_present",
              1.0
            ]
          },
          "Sa_dens",
          {
            "op": "ifelse",
            "args": [
              {
                "op": "==",
                "args": [
                  "Sa_pbot_present",
                  1.0
                ]
              },
              {
                "op": "ifelse",
                "args": [
                  {
                    "op": "!=",
                    "args": [
                      "Tair",
                      0.0
                    ]
                  },
                  {
                    "op": "/",
                    "args": [
                      "Sa_pbot",
                      {
                        "op": "*",
                        "args": [
                          {
                            "op": "const",
                            "args": [],
                            "value": 287.058,
                            "units": "J/kg/K"
                          },
                          {
                            "op": "+",
                            "args": [
                              1.0,
                              {
                                "op": "*",
                                "args": [
                                  0.608,
                                  "Qa"
                                ]
                              }
                            ]
                          },
                          "Tair"
                        ]
                      }
                    ]
                  },
                  {
                    "op": "const",
                    "args": [],
                    "value": 1.2,
                    "units": "kg/m^3"
                  }
                ]
              },
              {
                "op": "const",
                "args": [],
                "value": 1.2,
                "units": "kg/m^3"
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "Tf",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "sea_freezing_temperature",
        "bindings": {
          "sss": "sss"
        }
      }
    },
    {
      "lhs": "aice",
      "rhs": {
        "op": "faq",
        "output_idx": [],
        "reduce": "+",
        "ranges": {
          "ncat": {
            "from": "ncat"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aicen",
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
        "output_idx": [],
        "reduce": "+",
        "ranges": {
          "ncat": {
            "from": "ncat"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "vicen",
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
        "output_idx": [],
        "reduce": "+",
        "ranges": {
          "ncat": {
            "from": "ncat"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "vsnon",
            "ncat"
          ]
        },
        "args": [
          "vsnon"
        ]
      }
    },
    {
      "lhs": "ailohi",
      "rhs": {
        "op": "min",
        "args": [
          "aice",
          1.0
        ]
      }
    },
    {
      "lhs": "Tsrf",
      "rhs": {
        "op": "+",
        "args": [
          {
            "op": "const",
            "args": [],
            "value": 273.15,
            "units": "K"
          },
          {
            "op": "/",
            "args": [
              {
                "op": "faq",
                "output_idx": [],
                "reduce": "+",
                "ranges": {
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
                        "Tsfc",
                        "ncat"
                      ]
                    },
                    {
                      "op": "index",
                      "args": [
                        "aicen",
                        "ncat"
                      ]
                    }
                  ]
                },
                "args": [
                  "Tsfc",
                  "aicen"
                ]
              },
              "ailohi"
            ]
          }
        ]
      }
    },
    {
      "lhs": "alvdr",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                    "alvdrn",
                    "ncat"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "alvdrn",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "alidr",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                    "alidrn",
                    "ncat"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "alidrn",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "alvdf",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                    "alvdfn",
                    "ncat"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "alvdfn",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "alidf",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                    "alidfn",
                    "ncat"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "alidfn",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "fsens",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                    "fsensn",
                    "ncat"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "fsensn",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "flat",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                    "flatn",
                    "ncat"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "flatn",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "fswabs",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                    "swabs",
                    "ncat"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "swabs",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "flwout",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
              "ncat": {
                "from": "ncat"
              }
            },
            "expr": {
              "op": "*",
              "args": [
                {
                  "op": "-",
                  "args": [
                    {
                      "op": "index",
                      "args": [
                        "flwoutn",
                        "ncat"
                      ]
                    },
                    {
                      "op": "*",
                      "args": [
                        0.05,
                        "flw"
                      ]
                    }
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "flwoutn",
              "flw",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "evap",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                    "evapn",
                    "ncat"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "evapn",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "fswthru",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                    "fswthrun",
                    "ncat"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "fswthrun",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "fhocn",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                    "fhocnn",
                    "ncat"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "fhocnn",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "fresh",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                    "freshn",
                    "ncat"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "freshn",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "fsalt",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                    "fsaltn",
                    "ncat"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "aicen",
                    "ncat"
                  ]
                }
              ]
            },
            "args": [
              "fsaltn",
              "aicen"
            ]
          },
          "aice"
        ]
      }
    },
    {
      "lhs": "Si_ifrac",
      "rhs": "ailohi"
    },
    {
      "lhs": "Si_t",
      "rhs": "Tsrf"
    },
    {
      "lhs": "Si_avsdr",
      "rhs": "alvdr"
    },
    {
      "lhs": "Si_anidr",
      "rhs": "alidr"
    },
    {
      "lhs": "Si_avsdf",
      "rhs": "alvdf"
    },
    {
      "lhs": "Si_anidf",
      "rhs": "alidf"
    },
    {
      "lhs": "Si_vsno",
      "rhs": "vsno"
    },
    {
      "lhs": "Si_vice",
      "rhs": "vice"
    },
    {
      "lhs": "Si_snowh",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">",
            "args": [
              "ailohi",
              0.0
            ]
          },
          {
            "op": "/",
            "args": [
              "vsno",
              "ailohi"
            ]
          },
          0.0
        ]
      }
    },
    {
      "lhs": "Faii_taux",
      "rhs": {
        "op": "*",
        "args": [
          {
            "op": "/",
            "args": [
              "strairxT",
              "aice"
            ]
          },
          "mod2med_areacor"
        ]
      }
    },
    {
      "lhs": "Faii_tauy",
      "rhs": {
        "op": "*",
        "args": [
          {
            "op": "/",
            "args": [
              "strairyT",
              "aice"
            ]
          },
          "mod2med_areacor"
        ]
      }
    },
    {
      "lhs": "Faii_lat",
      "rhs": {
        "op": "*",
        "args": [
          "flat",
          "mod2med_areacor"
        ]
      }
    },
    {
      "lhs": "Faii_sen",
      "rhs": {
        "op": "*",
        "args": [
          "fsens",
          "mod2med_areacor"
        ]
      }
    },
    {
      "lhs": "Faii_lwup",
      "rhs": {
        "op": "*",
        "args": [
          {
            "op": "ifelse",
            "args": [
              {
                "op": ">",
                "args": [
                  "flwout",
                  {
                    "op": "const",
                    "args": [],
                    "value": -1e-11,
                    "units": "W/m^2"
                  }
                ]
              },
              {
                "op": "/",
                "args": [
                  {
                    "op": "-",
                    "args": [
                      {
                        "op": "*",
                        "args": [
                          {
                            "op": "const",
                            "args": [],
                            "value": 5.67e-08,
                            "units": "W/m^2/K^4"
                          },
                          {
                            "op": "^",
                            "args": [
                              {
                                "op": "+",
                                "args": [
                                  "Tf",
                                  {
                                    "op": "const",
                                    "args": [],
                                    "value": 273.15,
                                    "units": "K"
                                  }
                                ]
                              },
                              4
                            ]
                          }
                        ]
                      }
                    ]
                  },
                  "ailohi"
                ]
              },
              "flwout"
            ]
          },
          "mod2med_areacor"
        ]
      }
    },
    {
      "lhs": "Faii_evap",
      "rhs": {
        "op": "*",
        "args": [
          "evap",
          "mod2med_areacor"
        ]
      }
    },
    {
      "lhs": "Faii_swnet",
      "rhs": {
        "op": "*",
        "args": [
          "fswabs",
          "mod2med_areacor"
        ]
      }
    },
    {
      "lhs": "Fioi_swpen",
      "rhs": {
        "op": "*",
        "args": [
          "fswthru",
          "mod2med_areacor"
        ]
      }
    },
    {
      "lhs": "Fioi_melth",
      "rhs": {
        "op": "*",
        "args": [
          "fhocn",
          "mod2med_areacor"
        ]
      }
    },
    {
      "lhs": "Fioi_meltw",
      "rhs": {
        "op": "*",
        "args": [
          "fresh",
          "mod2med_areacor"
        ]
      }
    },
    {
      "lhs": "Fioi_salt",
      "rhs": {
        "op": "*",
        "args": [
          "fsalt",
          "mod2med_areacor"
        ]
      }
    },
    {
      "lhs": "Fioi_taux",
      "rhs": {
        "op": "-",
        "args": [
          {
            "op": "*",
            "args": [
              "strocnxT",
              "mod2med_areacor"
            ]
          }
        ]
      }
    },
    {
      "lhs": "Fioi_tauy",
      "rhs": {
        "op": "-",
        "args": [
          {
            "op": "*",
            "args": [
              "strocnyT",
              "mod2med_areacor"
            ]
          }
        ]
      }
    },
    {
      "lhs": "vmag_rel",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_relative_wind",
        "bindings": {
          "uatm": "uatm",
          "vatm": "vatm",
          "uvel": "uvelT",
          "vvel": "vvelT"
        }
      }
    },
    {
      "lhs": "vmag",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_highfreq_vmag",
        "bindings": {
          "vmag_rel": "vmag_rel"
        }
      }
    },
    {
      "lhs": "rdn",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_neutral_drag",
        "bindings": {}
      }
    },
    {
      "lhs": "al2",
      "rhs": {
        "op": "log",
        "args": [
          {
            "op": "/",
            "args": [
              10.0,
              2.0
            ]
          }
        ]
      }
    },
    {
      "lhs": "alzm",
      "rhs": {
        "op": "log",
        "args": [
          {
            "op": "/",
            "args": [
              "zlvl",
              {
                "op": "const",
                "args": [],
                "value": 10.0,
                "units": "m"
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "alzs",
      "rhs": "alzm"
    },
    {
      "lhs": "thva",
      "rhs": {
        "op": "*",
        "args": [
          "potT",
          {
            "op": "+",
            "args": [
              1.0,
              {
                "op": "*",
                "args": [
                  0.6077930728241565,
                  "Qa"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "cpvir",
      "rhs": {
        "op": "-",
        "args": [
          {
            "op": "/",
            "args": [
              1810.0,
              1004.64
            ]
          },
          1.0
        ]
      }
    },
    {
      "lhs": "TsfK",
      "rhs": {
        "op": "+",
        "args": [
          "Tsfcn",
          {
            "op": "const",
            "args": [],
            "value": 273.15,
            "units": "K"
          }
        ]
      }
    },
    {
      "lhs": "delt",
      "rhs": {
        "op": "-",
        "args": [
          "potT",
          "TsfK"
        ]
      }
    },
    {
      "lhs": "qsat",
      "rhs": {
        "op": "*",
        "args": [
          {
            "op": "const",
            "args": [],
            "value": 11637800.0,
            "units": "kg/m^3"
          },
          {
            "op": "exp",
            "args": [
              {
                "op": "-",
                "args": [
                  {
                    "op": "/",
                    "args": [
                      {
                        "op": "const",
                        "args": [],
                        "value": 5897.8,
                        "units": "K"
                      },
                      "TsfK"
                    ]
                  }
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "ssq",
      "rhs": {
        "op": "/",
        "args": [
          "qsat",
          "rhoa"
        ]
      }
    },
    {
      "lhs": "delq",
      "rhs": {
        "op": "-",
        "args": [
          "Qa",
          "ssq"
        ]
      }
    },
    {
      "lhs": "cp",
      "rhs": {
        "op": "*",
        "args": [
          {
            "op": "const",
            "args": [],
            "value": 1004.64,
            "units": "J/kg/K"
          },
          {
            "op": "+",
            "args": [
              1.0,
              {
                "op": "*",
                "args": [
                  "cpvir",
                  "ssq"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "ustar_0",
      "rhs": {
        "op": "*",
        "args": [
          "rdn",
          "vmag"
        ]
      }
    },
    {
      "lhs": "tstar_0",
      "rhs": {
        "op": "*",
        "args": [
          "rdn",
          "delt"
        ]
      }
    },
    {
      "lhs": "qstar_0",
      "rhs": {
        "op": "*",
        "args": [
          "rdn",
          "delq"
        ]
      }
    },
    {
      "lhs": "hol_1",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_stability_parameter",
        "bindings": {
          "zlvl": "zlvl",
          "thva": "thva",
          "ustar": "ustar_0",
          "tstar": "tstar_0",
          "qstar": "qstar_0",
          "Qa": "Qa"
        }
      }
    },
    {
      "lhs": "stable_1",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_stable",
        "bindings": {
          "hol": "hol_1"
        }
      }
    },
    {
      "lhs": "psimh_1",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_psi_momentum",
        "bindings": {
          "hol": "hol_1",
          "stable": "stable_1"
        }
      }
    },
    {
      "lhs": "psixh_1",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_psi_scalar",
        "bindings": {
          "hol": "hol_1",
          "stable": "stable_1"
        }
      }
    },
    {
      "lhs": "rd_1",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzm",
          "psi": "psimh_1"
        }
      }
    },
    {
      "lhs": "rh_1",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzs",
          "psi": "psixh_1"
        }
      }
    },
    {
      "lhs": "re_1",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzs",
          "psi": "psixh_1"
        }
      }
    },
    {
      "lhs": "ustar_1",
      "rhs": {
        "op": "*",
        "args": [
          "rd_1",
          "vmag"
        ]
      }
    },
    {
      "lhs": "tstar_1",
      "rhs": {
        "op": "*",
        "args": [
          "rh_1",
          "delt"
        ]
      }
    },
    {
      "lhs": "qstar_1",
      "rhs": {
        "op": "*",
        "args": [
          "re_1",
          "delq"
        ]
      }
    },
    {
      "lhs": "hol_2",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_stability_parameter",
        "bindings": {
          "zlvl": "zlvl",
          "thva": "thva",
          "ustar": "ustar_1",
          "tstar": "tstar_1",
          "qstar": "qstar_1",
          "Qa": "Qa"
        }
      }
    },
    {
      "lhs": "stable_2",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_stable",
        "bindings": {
          "hol": "hol_2"
        }
      }
    },
    {
      "lhs": "psimh_2",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_psi_momentum",
        "bindings": {
          "hol": "hol_2",
          "stable": "stable_2"
        }
      }
    },
    {
      "lhs": "psixh_2",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_psi_scalar",
        "bindings": {
          "hol": "hol_2",
          "stable": "stable_2"
        }
      }
    },
    {
      "lhs": "rd_2",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzm",
          "psi": "psimh_2"
        }
      }
    },
    {
      "lhs": "rh_2",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzs",
          "psi": "psixh_2"
        }
      }
    },
    {
      "lhs": "re_2",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzs",
          "psi": "psixh_2"
        }
      }
    },
    {
      "lhs": "ustar_2",
      "rhs": {
        "op": "*",
        "args": [
          "rd_2",
          "vmag"
        ]
      }
    },
    {
      "lhs": "tstar_2",
      "rhs": {
        "op": "*",
        "args": [
          "rh_2",
          "delt"
        ]
      }
    },
    {
      "lhs": "qstar_2",
      "rhs": {
        "op": "*",
        "args": [
          "re_2",
          "delq"
        ]
      }
    },
    {
      "lhs": "hol_3",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_stability_parameter",
        "bindings": {
          "zlvl": "zlvl",
          "thva": "thva",
          "ustar": "ustar_2",
          "tstar": "tstar_2",
          "qstar": "qstar_2",
          "Qa": "Qa"
        }
      }
    },
    {
      "lhs": "stable_3",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_stable",
        "bindings": {
          "hol": "hol_3"
        }
      }
    },
    {
      "lhs": "psimh_3",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_psi_momentum",
        "bindings": {
          "hol": "hol_3",
          "stable": "stable_3"
        }
      }
    },
    {
      "lhs": "psixh_3",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_psi_scalar",
        "bindings": {
          "hol": "hol_3",
          "stable": "stable_3"
        }
      }
    },
    {
      "lhs": "rd_3",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzm",
          "psi": "psimh_3"
        }
      }
    },
    {
      "lhs": "rh_3",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzs",
          "psi": "psixh_3"
        }
      }
    },
    {
      "lhs": "re_3",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzs",
          "psi": "psixh_3"
        }
      }
    },
    {
      "lhs": "ustar_3",
      "rhs": {
        "op": "*",
        "args": [
          "rd_3",
          "vmag"
        ]
      }
    },
    {
      "lhs": "tstar_3",
      "rhs": {
        "op": "*",
        "args": [
          "rh_3",
          "delt"
        ]
      }
    },
    {
      "lhs": "qstar_3",
      "rhs": {
        "op": "*",
        "args": [
          "re_3",
          "delq"
        ]
      }
    },
    {
      "lhs": "hol_4",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_stability_parameter",
        "bindings": {
          "zlvl": "zlvl",
          "thva": "thva",
          "ustar": "ustar_3",
          "tstar": "tstar_3",
          "qstar": "qstar_3",
          "Qa": "Qa"
        }
      }
    },
    {
      "lhs": "stable_4",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_stable",
        "bindings": {
          "hol": "hol_4"
        }
      }
    },
    {
      "lhs": "psimh_4",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_psi_momentum",
        "bindings": {
          "hol": "hol_4",
          "stable": "stable_4"
        }
      }
    },
    {
      "lhs": "psixh_4",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_psi_scalar",
        "bindings": {
          "hol": "hol_4",
          "stable": "stable_4"
        }
      }
    },
    {
      "lhs": "rd_4",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzm",
          "psi": "psimh_4"
        }
      }
    },
    {
      "lhs": "rh_4",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzs",
          "psi": "psixh_4"
        }
      }
    },
    {
      "lhs": "re_4",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzs",
          "psi": "psixh_4"
        }
      }
    },
    {
      "lhs": "ustar_4",
      "rhs": {
        "op": "*",
        "args": [
          "rd_4",
          "vmag"
        ]
      }
    },
    {
      "lhs": "tstar_4",
      "rhs": {
        "op": "*",
        "args": [
          "rh_4",
          "delt"
        ]
      }
    },
    {
      "lhs": "qstar_4",
      "rhs": {
        "op": "*",
        "args": [
          "re_4",
          "delq"
        ]
      }
    },
    {
      "lhs": "hol_5",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_stability_parameter",
        "bindings": {
          "zlvl": "zlvl",
          "thva": "thva",
          "ustar": "ustar_4",
          "tstar": "tstar_4",
          "qstar": "qstar_4",
          "Qa": "Qa"
        }
      }
    },
    {
      "lhs": "stable_5",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_stable",
        "bindings": {
          "hol": "hol_5"
        }
      }
    },
    {
      "lhs": "psimh_5",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_psi_momentum",
        "bindings": {
          "hol": "hol_5",
          "stable": "stable_5"
        }
      }
    },
    {
      "lhs": "psixh_5",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_psi_scalar",
        "bindings": {
          "hol": "hol_5",
          "stable": "stable_5"
        }
      }
    },
    {
      "lhs": "rd_5",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzm",
          "psi": "psimh_5"
        }
      }
    },
    {
      "lhs": "rh_5",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzs",
          "psi": "psixh_5"
        }
      }
    },
    {
      "lhs": "re_5",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_exchange_coefficient",
        "bindings": {
          "rdn": "rdn",
          "alz": "alzs",
          "psi": "psixh_5"
        }
      }
    },
    {
      "lhs": "ustar_5",
      "rhs": {
        "op": "*",
        "args": [
          "rd_5",
          "vmag"
        ]
      }
    },
    {
      "lhs": "tstar_5",
      "rhs": {
        "op": "*",
        "args": [
          "rh_5",
          "delt"
        ]
      }
    },
    {
      "lhs": "qstar_5",
      "rhs": {
        "op": "*",
        "args": [
          "re_5",
          "delq"
        ]
      }
    },
    {
      "lhs": "hols",
      "rhs": {
        "op": "*",
        "args": [
          "hol_5",
          {
            "op": "/",
            "args": [
              {
                "op": "const",
                "args": [],
                "value": 2.0,
                "units": "m"
              },
              "zlvl"
            ]
          }
        ]
      }
    },
    {
      "lhs": "psix2",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "atmo_psix2",
        "bindings": {
          "hols": "hols",
          "stable": "stable_5"
        }
      }
    },
    {
      "lhs": "Trefn",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">",
            "args": [
              "aicen_init",
              1e-11
            ]
          },
          {
            "op": "apply_expression_template",
            "args": [],
            "name": "atmo_reference_temperature",
            "bindings": {
              "potT": "potT",
              "delt": "delt",
              "rh": "rh_5",
              "alzs": "alzs",
              "al2": "al2",
              "psixh": "psixh_5",
              "psix2": "psix2"
            }
          },
          0.0
        ]
      }
    },
    {
      "lhs": "Qrefn",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">",
            "args": [
              "aicen_init",
              1e-11
            ]
          },
          {
            "op": "apply_expression_template",
            "args": [],
            "name": "atmo_reference_humidity",
            "bindings": {
              "Qa": "Qa",
              "delq": "delq",
              "re": "re_5",
              "alzs": "alzs",
              "al2": "al2",
              "psixh": "psixh_5",
              "psix2": "psix2"
            }
          },
          0.0
        ]
      }
    },
    {
      "lhs": "Urefn",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">",
            "args": [
              "aicen_init",
              1e-11
            ]
          },
          {
            "op": "apply_expression_template",
            "args": [],
            "name": "atmo_reference_wind",
            "bindings": {
              "vmag_rel": "vmag_rel",
              "rd": "rd_5",
              "rdn": "rdn"
            }
          },
          0.0
        ]
      }
    },
    {
      "lhs": "Tref_merged",
      "rhs": {
        "op": "faq",
        "output_idx": [],
        "reduce": "+",
        "ranges": {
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
                "Trefn",
                "ncat"
              ]
            },
            {
              "op": "index",
              "args": [
                "aicen_init",
                "ncat"
              ]
            }
          ]
        },
        "args": [
          "Trefn",
          "aicen_init"
        ]
      }
    },
    {
      "lhs": "Qref_merged",
      "rhs": {
        "op": "faq",
        "output_idx": [],
        "reduce": "+",
        "ranges": {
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
                "Qrefn",
                "ncat"
              ]
            },
            {
              "op": "index",
              "args": [
                "aicen_init",
                "ncat"
              ]
            }
          ]
        },
        "args": [
          "Qrefn",
          "aicen_init"
        ]
      }
    },
    {
      "lhs": "Uref_merged",
      "rhs": {
        "op": "faq",
        "output_idx": [],
        "reduce": "+",
        "ranges": {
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
                "Urefn",
                "ncat"
              ]
            },
            {
              "op": "index",
              "args": [
                "aicen_init",
                "ncat"
              ]
            }
          ]
        },
        "args": [
          "Urefn",
          "aicen_init"
        ]
      }
    },
    {
      "lhs": "Si_tref",
      "rhs": {
        "op": "/",
        "args": [
          "Tref_merged",
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
              "ncat": {
                "from": "ncat"
              }
            },
            "expr": {
              "op": "index",
              "args": [
                "aicen",
                "ncat"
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
      "lhs": "Si_qref",
      "rhs": {
        "op": "/",
        "args": [
          "Qref_merged",
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
              "ncat": {
                "from": "ncat"
              }
            },
            "expr": {
              "op": "index",
              "args": [
                "aicen",
                "ncat"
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
      "lhs": "Si_u10",
      "rhs": {
        "op": "/",
        "args": [
          "Uref_merged",
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
              "ncat": {
                "from": "ncat"
              }
            },
            "expr": {
              "op": "index",
              "args": [
                "aicen",
                "ncat"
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
        "op": "apply_expression_template",
        "args": [],
        "name": "ridge_cumulative_area",
        "bindings": {
          "aice0": "aice0",
          "aicen": "aicen"
        }
      }
    },
    {
      "lhs": "gsum_total",
      "rhs": {
        "op": "+",
        "args": [
          {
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
          },
          {
            "op": "faq",
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
        "op": "*",
        "args": [
          "gsum",
          "work"
        ]
      }
    },
    {
      "lhs": "gsum0_norm",
      "rhs": {
        "op": "*",
        "args": [
          "gsum0",
          "work"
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
          "G": "gsum0_norm"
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
          "Gprev": {
            "op": "-",
            "args": [
              "gsum_norm",
              {
                "op": "*",
                "args": [
                  {
                    "op": "ifelse",
                    "args": [
                      {
                        "op": ">",
                        "args": [
                          "aicen",
                          1e-11
                        ]
                      },
                      "aicen",
                      0.0
                    ]
                  },
                  "work"
                ]
              }
            ]
          },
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
            "output_idx": [],
            "reduce": "+",
            "ranges": {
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
                "output_idx": [],
                "reduce": "+",
                "ranges": {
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
                        "ncat"
                      ]
                    },
                    "vicen": {
                      "op": "index",
                      "args": [
                        "vicen",
                        "ncat"
                      ]
                    },
                    "apartic": {
                      "op": "index",
                      "args": [
                        "apartic",
                        "ncat"
                      ]
                    },
                    "hrmin": {
                      "op": "index",
                      "args": [
                        "hrmin",
                        "ncat"
                      ]
                    },
                    "hrexp": {
                      "op": "index",
                      "args": [
                        "hrexp",
                        "ncat"
                      ]
                    },
                    "krdg": {
                      "op": "index",
                      "args": [
                        "krdg",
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
      "lhs": "evp_Delta",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "strain_invariant_delta",
        "bindings": {
          "divu": "evp_divu",
          "tension": "evp_tension",
          "shear": "evp_shear",
          "e_factor": 0.25
        }
      }
    },
    {
      "lhs": "evp_tmpcalc",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "viscosity_scale",
        "bindings": {
          "capping": 1.0,
          "strength": "evp_strength",
          "Delta": "evp_Delta",
          "DminArea": "evp_DminTarea"
        }
      }
    },
    {
      "lhs": "evp_zetax2",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "bulk_viscosity",
        "bindings": {
          "Ktens": 0.0,
          "tmpcalc": "evp_tmpcalc"
        }
      }
    },
    {
      "lhs": "evp_etax2",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "shear_viscosity",
        "bindings": {
          "epp2i": 0.25,
          "zetax2": "evp_zetax2"
        }
      }
    },
    {
      "lhs": "evp_rep_prs",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "replacement_pressure",
        "bindings": {
          "Ktens": 0.0,
          "tmpcalc": "evp_tmpcalc",
          "Delta": "evp_Delta"
        }
      }
    },
    {
      "lhs": "evp_newp",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "evp_stressp_update",
        "bindings": {
          "stressp": "evp_oldp",
          "arlx1i": "evp_arlx1i",
          "revp": "evp_revp",
          "zetax2": "evp_zetax2",
          "divu": "evp_divu",
          "rep_prs": "evp_rep_prs",
          "denom1": "evp_denom1"
        }
      }
    },
    {
      "lhs": "evp_newm",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "evp_stressm_update",
        "bindings": {
          "stressm": "evp_oldm",
          "arlx1i": "evp_arlx1i",
          "revp": "evp_revp",
          "etax2": "evp_etax2",
          "tension": "evp_tension",
          "denom1": "evp_denom1"
        }
      }
    },
    {
      "lhs": "evp_new12",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "evp_stress12_update",
        "bindings": {
          "stress12": "evp_old12",
          "arlx1i": "evp_arlx1i",
          "revp": "evp_revp",
          "etax2": "evp_etax2",
          "shear": "evp_shear",
          "denom1": "evp_denom1"
        }
      }
    },
    {
      "lhs": "ocn_vrel",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "ocean_ice_stress_magnitude",
        "bindings": {
          "aiX": "ocn_aiX",
          "rhow": {
            "op": "const",
            "args": [],
            "value": 1026.0,
            "units": "kg/m^3"
          },
          "Cw": "ocn_Cw",
          "uocn": "ocn_uocn",
          "vocn": "ocn_vocn",
          "uvel": "ocn_uold",
          "vvel": "ocn_vold"
        }
      }
    },
    {
      "lhs": "ocn_taux",
      "rhs": {
        "op": "*",
        "args": [
          "ocn_vrel",
          {
            "op": "-",
            "args": [
              {
                "op": "*",
                "args": [
                  "ocn_uocn",
                  "ocn_cosw"
                ]
              },
              {
                "op": "*",
                "args": [
                  "ocn_vocn",
                  "ocn_sinw",
                  "ocn_hemis"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "ocn_tauy",
      "rhs": {
        "op": "*",
        "args": [
          "ocn_vrel",
          {
            "op": "+",
            "args": [
              {
                "op": "*",
                "args": [
                  "ocn_vocn",
                  "ocn_cosw"
                ]
              },
              {
                "op": "*",
                "args": [
                  "ocn_uocn",
                  "ocn_sinw",
                  "ocn_hemis"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "ocn_Cb",
      "rhs": {
        "op": "apply_expression_template",
        "args": [],
        "name": "seabed_stress_coefficient",
        "bindings": {
          "TbU": "ocn_TbU",
          "uvel": "ocn_uold",
          "vvel": "ocn_vold",
          "u0": "ocn_u0"
        }
      }
    }
  ],
  "tests": [
    {
      "id": "icecap_import_frzmlt_step2_cell3_6",
      "description": "Instantaneous pin of the import frzmlt = Fioo_q*med2mod_areacor (ice_import_export.F90:529-532) against cice_run_imports.csv row (step 2, i=3, j=6): the raw CMEPS field Fioo_q = -8.85101006012662401e+03 W/m2 is derived by inverting the dump (dump frzmlt/areacor; the raw field is not dumped), med2mod_areacor = 1.00033087068483506e+00; the .esm reproduces the dumped frzmlt = -8.85393859988670010e+03 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Fioo_q": -8851.010060126624,
        "med2mod_areacor": 1.000330870684835
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "frzmlt",
          "time": 0.0,
          "expected": -8853.9385998867
        }
      ]
    },
    {
      "id": "icecap_import_frain_step2_cell3_6",
      "description": "Instantaneous pin of the import frain = Faxa_rain*med2mod_areacor (ice_import_export.F90:556-557; kg/m2/s is what the physics consumes - the melt-pond volume change divides the water equivalent by rhofresh inside the pond law, icepack_meltpond_lvl.F90:158-160) against cice_run_imports.csv row (step 2, i=3, j=6): Faxa_rain = 3.289120675185778e-06 kg/m2/s derived from the dump (frain/areacor, both dump columns of the same row; the step-1 rows are rain-free, this is a nonzero dump row); the .esm reproduces the dumped frain = 3.290208948796082e-06 kg/m2/s to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Faxa_rain": 3.289120675185778e-06,
        "med2mod_areacor": 1.000330870684835
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "frain",
          "time": 0.0,
          "expected": 3.290208948796082e-06
        }
      ]
    },
    {
      "id": "icecap_import_fsnow_step2_cell3_6",
      "description": "Instantaneous pin of the import fsnow = Faxa_snow*med2mod_areacor (F90:558-561; kg/m2/s is what the thermodynamics consumes) against cice_run_imports.csv row (step 2, i=3, j=6): Faxa_snow = 9.36273395027450709e-08 kg/m2/s derived by inversion; the .esm reproduces the dumped fsnow = 9.36583180446856262e-08 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Faxa_snow": 9.362733950274507e-08,
        "med2mod_areacor": 1.000330870684835
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "fsnow",
          "time": 0.0,
          "expected": 9.365831804468563e-08
        }
      ]
    },
    {
      "id": "icecap_import_flw_step1_cell2_4",
      "description": "Instantaneous pin of the import flw = Faxa_lwdn*med2mod_areacor (F90:550-553) against cice_run_imports.csv row (step 1, i=2, j=4): Faxa_lwdn = 2.16483751552076626e+02 W/m2 derived by inversion; the .esm reproduces the dumped flw = 2.16555216645606578e+02 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Faxa_lwdn": 216.48375155207663,
        "med2mod_areacor": 1.0003301175862742
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "flw",
          "time": 0.0,
          "expected": 216.55521664560658
        }
      ]
    },
    {
      "id": "icecap_import_swvdr_step1_cell2_4",
      "description": "Instantaneous pin of the import swvdr = Faxa_swvdr*med2mod_areacor (F90:534-537) against cice_run_imports.csv row (step 1, i=2, j=4): Faxa_swvdr = 5.99755827473638377e+01 W/m2 derived by inversion; the .esm reproduces the dumped swvdr = 5.99953817419757840e+01 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Faxa_swvdr": 59.97558274736384,
        "med2mod_areacor": 1.0003301175862742
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "swvdr",
          "time": 0.0,
          "expected": 59.995381741975784
        }
      ]
    },
    {
      "id": "icecap_import_swvdf_step1_cell2_4",
      "description": "Instantaneous pin of the import swvdf = Faxa_swvdf*med2mod_areacor (F90:542-545) against cice_run_imports.csv row (step 1, i=2, j=4): Faxa_swvdf = 5.14076423548832864e+01 derived by inversion; the .esm reproduces the dumped swvdf = 5.14246129216935302e+01 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Faxa_swvdf": 51.407642354883286,
        "med2mod_areacor": 1.0003301175862742
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "swvdf",
          "time": 0.0,
          "expected": 51.42461292169353
        }
      ]
    },
    {
      "id": "icecap_import_swidr_step1_cell2_4",
      "description": "Instantaneous pin of the import swidr = Faxa_swndr*med2mod_areacor (F90:538-541) against cice_run_imports.csv row (step 1, i=2, j=4): Faxa_swndr = 6.64015380417242511e+01 derived by inversion; the .esm reproduces the dumped swidr = 6.64234583571874850e+01 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Faxa_swndr": 66.40153804172425,
        "med2mod_areacor": 1.0003301175862742
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "swidr",
          "time": 0.0,
          "expected": 66.42345835718749
        }
      ]
    },
    {
      "id": "icecap_import_swidf_step1_cell2_4",
      "description": "Instantaneous pin of the import swidf = Faxa_swndf*med2mod_areacor (F90:546-549) against cice_run_imports.csv row (step 1, i=2, j=4): Faxa_swndf = 3.64137466680423287e+01 derived by inversion; the .esm reproduces the dumped swidf = 3.64257674861995824e+01 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Faxa_swndf": 36.41374666804233,
        "med2mod_areacor": 1.0003301175862742
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "swidf",
          "time": 0.0,
          "expected": 36.42576748619958
        }
      ]
    },
    {
      "id": "icecap_import_potT_step1_cell2_4",
      "description": "Instantaneous pin of the potT branch wiring (ice_import_export.F90:503-508, 655-656): with Sa_ptem_dens_present = 1 the import is potT = Sa_ptem. The run exercised this branch - cice_run_imports.csv row (step 1, i=2, j=4) has potT = Tair = 2.70339825218127714e+02 K exactly (the mediator's Sa_ptem; the Sa_pbot fallback would give potT = Tair*(1e5/pbot)^0.286, and inverting the dumped rhoa gives pbot = 99250.47 Pa, i.e. potT = 270.92 K, not the dumped 270.34 K), so Sa_ptem is taken from the dump and the .esm reproduces potT exactly.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Sa_ptem": 270.3398252181277,
        "Sa_ptem_dens_present": 1.0,
        "Sa_pbot_present": 0.0
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "potT",
          "time": 0.0,
          "expected": 270.3398252181277
        }
      ]
    },
    {
      "id": "icecap_import_rhoa_step1_cell2_4",
      "description": "Instantaneous pin of the rhoa branch wiring (F90:503-508, 657): with Sa_ptem_dens_present = 1 the import is rhoa = Sa_dens; Sa_dens = 1.27711084406022901e+00 kg/m3 from cice_run_imports.csv row (step 1, i=2, j=4), reproduced exactly. (The Sa_pbot fallback branch F90:658-681 is not exercised by the run and carries no dump-based pin.)",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Sa_dens": 1.277110844060229,
        "Sa_ptem_dens_present": 1.0,
        "Sa_pbot_present": 0.0
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "rhoa",
          "time": 0.0,
          "expected": 1.277110844060229
        }
      ]
    },
    {
      "id": "icecap_tf_step1_cell2_4",
      "description": "Instantaneous pin of the sea_freezing_temperature template - the coupled shr_frz_freezetemp law Tf = max(sss/(-18.48+0.01848*sss), -2.0) (share/shr_frz_mod.F90.in:94-105, imported at ice_import_export.F90:818-821; bugs.md #6) - against cice_freezing_temp.csv row (step 1, i=2, j=4): So_s = 3.42863573710123717e+01 psu (the import sss = So_s, F90:480-481) gives Tf = -1.92119308111924614e+00 C to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "So_s": 34.28635737101237
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Tf",
          "time": 0.0,
          "expected": -1.9211930811192461
        }
      ]
    },
    {
      "id": "icecap_tf_step2_cell2_4",
      "description": "Second Tf pin, cice_freezing_temp.csv row (step 2, i=2, j=4): So_s = 3.42862162854936372e+01 psu gives Tf = -1.92118489489427713e+00 C to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "So_s": 34.28621628549364
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Tf",
          "time": 0.0,
          "expected": -1.9211848948942771
        }
      ]
    },
    {
      "id": "icecap_export_ifrac_step1_cell2_4",
      "description": "Instantaneous pin of the export ice fraction Si_ifrac = ailohi = min(sum_n aicen, 1) (ice_import_export.F90:949, 1044-1045) against cice_run_exports.csv row (step 1, i=2, j=4). The aicen overrides are the per-category coupling-time state of cice_thermo_state.csv entry (step 2, i=2, j=4) - the state the export saw after the step-1 dynamics (exports(S) = thermo_state entry(S+1)); the .esm reproduces Si_ifrac = 9.94260164731936569e-01 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Si_ifrac",
          "time": 0.0,
          "expected": 0.9942601647319366
        }
      ]
    },
    {
      "id": "icecap_export_sit_step1_cell2_4",
      "description": "Instantaneous pin of the export surface temperature Si_t = Tsrf = Tffresh + sum_n(Tsfcn*aicen)/ailohi (ice_import_export.F90:950-951, the trcr(:,nt_Tsfc) aggregate of icepack_aggregate) against cice_run_exports.csv row (step 1, i=2, j=4). The Tsfcn and aicen overrides are the per-category coupling-time state of cice_thermo_state.csv entry (step 2, i=2, j=4) - the state the export saw after the step-1 thermodynamics (exports(S) = thermo_state entry(S+1)); the .esm reproduces Si_t = 265.484142700586744 K (= Tffresh + the dumped aggregate Tsfc -7.66585729941324434 C) to round-off. (These values were unreadable before the dump tracer-index fix, fork ced43eb / rerun 11864874.)",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Tsfc": [
          -2.2040766223642834,
          -7.904278174167289,
          -7.62044699838754,
          -7.598347035357697,
          -7.747853105088929
        ],
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Si_t",
          "time": 0.0,
          "expected": 265.48414270058674
        }
      ]
    },
    {
      "id": "icecap_export_vice_step1_cell2_4",
      "description": "Instantaneous pin of the export ice volume Si_vice = sum_n vicen (F90:1109-1110) against cice_run_exports.csv row (step 1, i=2, j=4), with vicen from cice_thermo_state.csv entry (step 2, i=2, j=4): the .esm reproduces Si_vice = 2.22875511635124752e+01 m to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "vicen": [
          0.003367779812266007,
          0.01554109629578779,
          0.06637380864748238,
          0.5907909709038863,
          21.611477507853053
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Si_vice",
          "time": 0.0,
          "expected": 22.287551163512475
        }
      ]
    },
    {
      "id": "icecap_export_vsno_step1_cell2_4",
      "description": "Instantaneous pin of the export snow volume Si_vsno = sum_n vsnon (F90:1105-1106) against cice_run_exports.csv row (step 1, i=2, j=4), with vsnon from cice_thermo_state.csv entry (step 2, i=2, j=4): the .esm reproduces Si_vsno = 3.62241713925458519e+00 m to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "vsnon": [
          0.0,
          0.0019751743022568325,
          0.02041996777347029,
          0.18230923273106475,
          3.4177127644477934
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Si_vsno",
          "time": 0.0,
          "expected": 3.622417139254585
        }
      ]
    },
    {
      "id": "icecap_export_snowh_step1_cell2_4",
      "description": "Instantaneous pin of the export snow depth over the ice-covered area Si_snowh = vsno/ailohi for ailohi > 0 (F90:1121-1129) against cice_run_exports.csv row (step 1, i=2, j=4), with vsnon (and the aicen that make ailohi > 0) from cice_thermo_state.csv entry (step 2, i=2, j=4): the .esm reproduces Si_snowh = 3.64332924897099586e+00 m to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "vsnon": [
          0.0,
          0.0019751743022568325,
          0.02041996777347029,
          0.18230923273106475,
          3.4177127644477934
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Si_snowh",
          "time": 0.0,
          "expected": 3.643329248970996
        }
      ]
    },
    {
      "id": "icecap_export_albedo_step1_cell2_4",
      "description": "Instantaneous pins of the per-category albedo aggregation and the scale_fluxes /aice division: Si_avsdr/anidr/avsdf/anidf = [sum_n(albedon*aicen)]/aice (the coupling_prep aggregation over categories with aicen > puny, CICE_RunMod.F90:549-582, divided by aice in scale_fluxes, ice_flux.F90:1587-1590) against cice_run_exports.csv row (step 1, i=2, j=4). The per-category albedos alvdrn/alidrn/alvdfn/alidfn are the step-1 step_radiation outputs of cice_albedo.csv (rows i=2, j=4, ncat 1-5) and aicen is the coupling-time state of cice_thermo_state.csv entry (step 2, i=2, j=4) - the same state coupling_prep aggregated (the nuopc driver runs step_radiation after the dynamics, CICE_RunMod.F90:353). All four exports reproduce the dump to round-off (all five categories carry ice, so the puny mask is not exercised).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "alvdrn": [
          0.6585071169203559,
          0.9686546575454275,
          0.9762661826988903,
          0.9762672255523408,
          0.9762793189008442
        ],
        "alidrn": [
          0.45545884429424455,
          0.6747899970058824,
          0.674518902863802,
          0.6745189025959578,
          0.6745188941039298
        ],
        "alvdfn": [
          0.49110461991265264,
          0.952730045908936,
          0.9642667208128685,
          0.9642683023480312,
          0.9642866359835062
        ],
        "alidfn": [
          0.2941773083907934,
          0.5892864776102631,
          0.5888720961265144,
          0.5888720960221321,
          0.588872084376219
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Si_avsdr",
          "time": 0.0,
          "expected": 0.9730292601871189
        },
        {
          "variable": "Si_anidr",
          "time": 0.0,
          "expected": 0.6723515749630007
        },
        {
          "variable": "Si_avsdf",
          "time": 0.0,
          "expected": 0.959444411578721
        },
        {
          "variable": "Si_anidf",
          "time": 0.0,
          "expected": 0.5859570987872884
        }
      ]
    },
    {
      "id": "icecap_export_albedo_step2_cell2_4",
      "description": "Second-step albedo pin: Si_avsdr = [sum_n(alvdrn*aicen)]/aice against cice_run_exports.csv row (step 2, i=2, j=4), with alvdrn from cice_albedo.csv (step 2, i=2, j=4, ncat 1-5) and aicen from cice_thermo_state.csv entry (step 3, i=2, j=4): the .esm reproduces Si_avsdr = 9.73469260710993156e-01 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009843362510802344,
          0.012853921561992285,
          0.029710868021562063,
          0.16806498959561839,
          0.7736841371993296
        ],
        "alvdrn": [
          0.6640025534509668,
          0.9691648034580712,
          0.9766516014425884,
          0.9766525304869642,
          0.9766643318186604
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Si_avsdr",
          "time": 0.0,
          "expected": 0.9734692607109932
        }
      ]
    },
    {
      "id": "icecap_export_lwup_step1_cell2_4",
      "description": "Instantaneous pin of the outgoing-longwave export Faii_lwup = [sum_n((flwoutn-(1-emissivity)*flw)*aicen)/aice]*mod2med_areacor (merge_fluxes, icepack_flux.F90:213-215; emissivity = 0.95 from the D-class ice_in forcing_nml, so 1-emissivity = 0.05; the /aice division of scale_fluxes, ice_flux.F90:1573; the fix branch -stefan_boltzmann*(Tf+Tffresh)^4/ailohi of F90:1149-1164 is inactive - flwout < -puny on the ice-covered cell) against cice_run_exports.csv row (step 1, i=2, j=4). The per-category flwoutn are not dumped; the uniform value flwoutn = -2.67601647078102577e+02 W/m2 = exit flwout + 0.05*flw is derived so the aicen-weighted sum reproduces the dumped cice_flux.csv exit flwout = -2.78429407910382906e+02 (flw = 2.16555216645606578e+02 from the import dump, driven by Faxa_lwdn = 2.16483751552076626e+02 and med2mod_areacor = 1.00033011758627421e+00, both from the import dump). The .esm reproduces Faii_lwup = -2.78337523798856921e+02 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "mod2med_areacor": 0.999669991355383,
        "flwoutn": [
          -267.6016470781026,
          -267.6016470781026,
          -267.6016470781026,
          -267.6016470781026,
          -267.6016470781026
        ],
        "Faxa_lwdn": 216.48375155207663,
        "med2mod_areacor": 1.0003301175862742
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Faii_lwup",
          "time": 0.0,
          "expected": -278.3375237988569
        }
      ]
    },
    {
      "id": "icecap_export_sen_step1_cell2_4",
      "description": "Instantaneous pin of the sensible-heat export Faii_sen = [sum_n(fsensn*aicen)/aice]*mod2med_areacor (icepack_flux.F90:204; ice_flux.F90:1570; export F90:1070-1075) against cice_run_exports.csv row (step 1, i=2, j=4). fsensn is not dumped per category; the uniform fsensn = 8.79392282619148524e+00 W/m2 = the dumped cice_flux.csv exit fsens reproduces Faii_sen = 8.79102075563874763e+00 = exit*mod2med_areacor to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "mod2med_areacor": 0.999669991355383,
        "fsensn": [
          8.793922826191485,
          8.793922826191485,
          8.793922826191485,
          8.793922826191485,
          8.793922826191485
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Faii_sen",
          "time": 0.0,
          "expected": 8.791020755638748
        }
      ]
    },
    {
      "id": "icecap_export_lat_step1_cell2_4",
      "description": "Instantaneous pin of the latent-heat export Faii_lat = [sum_n(flatn*aicen)/aice]*mod2med_areacor (icepack_flux.F90:206; ice_flux.F90:1571; export F90:1064-1069) against cice_run_exports.csv row (step 1, i=2, j=4), with the uniform flatn = 5.87560119145396853e-01 W/m2 = the dumped cice_flux.csv exit flat: Faii_lat = 5.87366219226846731e-01 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "mod2med_areacor": 0.999669991355383,
        "flatn": [
          0.5875601191453969,
          0.5875601191453969,
          0.5875601191453969,
          0.5875601191453969,
          0.5875601191453969
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Faii_lat",
          "time": 0.0,
          "expected": 0.5873662192268467
        }
      ]
    },
    {
      "id": "icecap_export_evap_step1_cell2_4",
      "description": "Instantaneous pin of the evaporative export Faii_evap = [sum_n(evapn*aicen)/aice]*mod2med_areacor (icepack_flux.F90:219; ice_flux.F90:1574; export F90:1166-1171) against cice_run_exports.csv row (step 1, i=2, j=4), with the uniform evapn = 2.05094714899483073e-07 kg/m2/s = the dumped cice_flux.csv exit evap: Faii_evap = 2.05027031870600984e-07 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "mod2med_areacor": 0.999669991355383,
        "evapn": [
          2.0509471489948307e-07,
          2.0509471489948307e-07,
          2.0509471489948307e-07,
          2.0509471489948307e-07,
          2.0509471489948307e-07
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Faii_evap",
          "time": 0.0,
          "expected": 2.0502703187060098e-07
        }
      ]
    },
    {
      "id": "icecap_export_swnet_step1_cell2_4",
      "description": "Instantaneous pin of the absorbed-shortwave export Faii_swnet = [sum_n(swabs*aicen)/aice]*mod2med_areacor (icepack_flux.F90:210; ice_flux.F90:1572; export F90:1172-1177) against cice_run_exports.csv row (step 1, i=2, j=4), with the uniform swabs = 5.77656940182859771e+01 W/m2 = the dumped cice_flux.csv exit fswabs: Faii_swnet = 5.77466308398976409e+01 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "mod2med_areacor": 0.999669991355383,
        "swabs": [
          57.76569401828598,
          57.76569401828598,
          57.76569401828598,
          57.76569401828598,
          57.76569401828598
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Faii_swnet",
          "time": 0.0,
          "expected": 57.74663083989764
        }
      ]
    },
    {
      "id": "icecap_export_swpen_step1_cell2_4",
      "description": "Instantaneous pin of the transmitted-shortwave export Fioi_swpen = [sum_n(fswthrun*aicen)/aice]*mod2med_areacor (icepack_flux.F90:247; ice_flux.F90:1582; export F90:1180-1185) against cice_run_exports.csv row (step 1, i=2, j=4), with the uniform fswthrun = 4.41251151557011334e-01 W/m2 = the dumped cice_flux.csv exit fswthru: Fioi_swpen = 4.41105534862550330e-01 to round-off. (A per-category pin of the fswthru merge is not possible: merge_fluxes weights fswthrun by the mid-thermo aicen, icepack_therm_vertical.F90:3169, which is not a dumped state; the per-category fswthrun of cice_albedo.csv combined with any dumped aicen misses the dumped aggregate by 0.1-18%.)",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "mod2med_areacor": 0.999669991355383,
        "fswthrun": [
          0.44125115155701133,
          0.44125115155701133,
          0.44125115155701133,
          0.44125115155701133,
          0.44125115155701133
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Fioi_swpen",
          "time": 0.0,
          "expected": 0.44110553486255033
        }
      ]
    },
    {
      "id": "icecap_export_melth_step1_cell2_4",
      "description": "Instantaneous pin of the ocean-heat export Fioi_melth = [sum_n(fhocnn*aicen)/aice]*mod2med_areacor (icepack_flux.F90:253; ice_flux.F90:1581; export F90:1222-1227) against cice_run_exports.csv row (step 1, i=2, j=4), with the uniform fhocnn = -3.83982470033328374e-02 W/m2 = the dumped cice_flux.csv exit fhocn: Fioi_melth = -3.83855752498835981e-02 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "mod2med_areacor": 0.999669991355383,
        "fhocnn": [
          -0.03839824700333284,
          -0.03839824700333284,
          -0.03839824700333284,
          -0.03839824700333284,
          -0.03839824700333284
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Fioi_melth",
          "time": 0.0,
          "expected": -0.0383855752498836
        }
      ]
    },
    {
      "id": "icecap_export_meltw_step1_cell2_4",
      "description": "Instantaneous pin of the fresh-water export Fioi_meltw = [sum_n(freshn*aicen)/aice]*mod2med_areacor (icepack_flux.F90:255; ice_flux.F90:1579; export F90:1228-1233) against cice_run_exports.csv row (step 1, i=2, j=4), with the uniform freshn = 1.38845589959958012e-05 kg/m2/s = the dumped cice_flux.csv exit fresh: Fioi_meltw = 1.38799769715004276e-05 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "mod2med_areacor": 0.999669991355383,
        "freshn": [
          1.3884558995995801e-05,
          1.3884558995995801e-05,
          1.3884558995995801e-05,
          1.3884558995995801e-05,
          1.3884558995995801e-05
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Fioi_meltw",
          "time": 0.0,
          "expected": 1.3879976971500428e-05
        }
      ]
    },
    {
      "id": "icecap_export_salt_step1_cell2_4",
      "description": "Instantaneous pin of the salt export Fioi_salt = [sum_n(fsaltn*aicen)/aice]*mod2med_areacor (icepack_flux.F90:257; ice_flux.F90:1580; export F90:1234-1239) against cice_run_exports.csv row (step 1, i=2, j=4), with the uniform fsaltn = 5.55005194427403867e-08 kg/m2/s = the dumped cice_flux.csv exit fsalt: Fioi_salt = 5.54822037915435495e-08 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "mod2med_areacor": 0.999669991355383,
        "fsaltn": [
          5.5500519442740387e-08,
          5.5500519442740387e-08,
          5.5500519442740387e-08,
          5.5500519442740387e-08,
          5.5500519442740387e-08
        ]
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Fioi_salt",
          "time": 0.0,
          "expected": 5.548220379154355e-08
        }
      ]
    },
    {
      "id": "icecap_export_taux_step1_cell2_4",
      "description": "Instantaneous pin of the zonal air-ice stress export Faii_taux = (strairxT/aice)*mod2med_areacor (the merge_fluxes aggregation, icepack_flux.F90:187-189, divided by aice in scale_fluxes, ice_flux.F90:1568, exported at F90:1052-1057) against cice_run_exports.csv row (step 1, i=2, j=4). The pre-scale T-point stress is not dumped; strairxT = -4.06624065774405089e-04 N/m2 is derived by inversion (dump Faii_taux*aice/areacor): the .esm reproduces Faii_taux = -4.08836530655117165e-04 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "mod2med_areacor": 0.999669991355383,
        "strairxT": -0.0004066240657744051
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Faii_taux",
          "time": 0.0,
          "expected": -0.00040883653065511717
        }
      ]
    },
    {
      "id": "icecap_export_tauy_step1_cell2_4",
      "description": "Instantaneous pin of the meridional air-ice stress export Faii_tauy = (strairyT/aice)*mod2med_areacor (ice_flux.F90:1569; export F90:1058-1063) against cice_run_exports.csv row (step 1, i=2, j=4), with strairyT = 2.57238567819346054e-03 N/m2 derived by inversion: the .esm reproduces Faii_tauy = 2.58638217631466938e-03 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009852850608356705,
          0.012855529713203084,
          0.02967522239569254,
          0.16810878906591015,
          0.7737677729487741
        ],
        "mod2med_areacor": 0.999669991355383,
        "strairyT": 0.0025723856781934605
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "Faii_tauy",
          "time": 0.0,
          "expected": 0.0025863821763146694
        }
      ]
    },
    {
      "id": "icecap_similarity_step1_cell3_5",
      "description": "Instantaneous pin of the similarity-scheme reference-height exports at cell (3,5) step 1 (Si_tref/Si_qref rel 1e-9, Si_u10 rel 1e-4) against cice_run_exports.csv row (step 1, i=3, j=5). The .esm runs the full 5-iteration unroll of atmo_boundary_layer (icepack_atmo.F90:52-389; natmiter = 5 and atmiter_conv = 0 make the do-while of F90:269 always run 5 updates), with highfreq = .true. relative wind (F90:176-180, 205-210), and aggregates the per-category Trefn/Qrefn/Urefn by aicen_init (merge_fluxes, icepack_flux.F90:180-260; the merge call passes aicen_init, icepack_therm_vertical.F90:3169) then divides by the post-thermo aice (scale_fluxes, ice_flux.F90:1565-1592). The uvelT/vvelT inputs are the uarea-weighted U-point reconstruction of ice_step_mod.F90:114-128. Si_u10 is pinned to rel 1e-4 because the uvelT_icep reconstruction carries a ~1e-4 m/s gap against the run (documented in README.md).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Sa_u": 0.16233199134639076,
        "Sa_v": 1.7327887040729173,
        "Sa_ptem": 271.7722275908215,
        "Sa_shum": 0.0026901922647386382,
        "Sa_dens": 1.2698312342884206,
        "Sa_z": 10.0,
        "uvelT": -0.002803880136886027,
        "vvelT": 0.0009521308125247686,
        "Tsfcn": [
          -6.784874175790558,
          -12.085742880755069,
          -12.613846333591283,
          -13.468772178695012,
          -14.690937704627775
        ],
        "aicen_init": [
          0.1951085551827879,
          0.1910280359125852,
          0.19874841183265093,
          0.08526761670201817,
          0.10443127310912911
        ],
        "aicen": [
          0.19509920997698144,
          0.19102973190363176,
          0.19874352490657504,
          0.08527745905757382,
          0.10446119777225216
        ]
      },
      "assertions": [
        {
          "variable": "Si_tref",
          "time": 0.0,
          "expected": 268.389768602136,
          "tolerance": {
            "rel": 1e-09
          }
        },
        {
          "variable": "Si_qref",
          "time": 0.0,
          "expected": 0.002306501955484177,
          "tolerance": {
            "rel": 1e-09
          }
        },
        {
          "variable": "Si_u10",
          "time": 0.0,
          "expected": 0.6263536773790229,
          "tolerance": {
            "rel": 0.0001
          }
        }
      ]
    },
    {
      "id": "icecap_similarity_step2_cell3_5",
      "description": "Instantaneous pin of the similarity-scheme reference-height exports at cell (3,5) step 2 (Si_tref/Si_qref rel 1e-9, Si_u10 rel 1e-4) against cice_run_exports.csv row (step 2, i=3, j=5). The .esm runs the full 5-iteration unroll of atmo_boundary_layer (icepack_atmo.F90:52-389; natmiter = 5 and atmiter_conv = 0 make the do-while of F90:269 always run 5 updates), with highfreq = .true. relative wind (F90:176-180, 205-210), and aggregates the per-category Trefn/Qrefn/Urefn by aicen_init (merge_fluxes, icepack_flux.F90:180-260; the merge call passes aicen_init, icepack_therm_vertical.F90:3169) then divides by the post-thermo aice (scale_fluxes, ice_flux.F90:1565-1592). The uvelT/vvelT inputs are the uarea-weighted U-point reconstruction of ice_step_mod.F90:114-128. Si_u10 is pinned to rel 1e-4 because the uvelT_icep reconstruction carries a ~1e-4 m/s gap against the run (documented in README.md).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Sa_u": 0.3588003756344395,
        "Sa_v": 1.4403804517905865,
        "Sa_ptem": 272.50986762040054,
        "Sa_shum": 0.002672284834163213,
        "Sa_dens": 1.2664351386463166,
        "Sa_z": 10.0,
        "uvelT": -0.002294032840018533,
        "vvelT": 0.0010374519272243238,
        "Tsfcn": [
          -3.3169979477736833,
          -4.7441798211437485,
          -4.423696077342284,
          -4.018506505755441,
          -3.0354007265937515
        ],
        "aicen_init": [
          0.19509920997698144,
          0.19102973190363176,
          0.19874352490657504,
          0.08527745905757382,
          0.10446119777225216
        ],
        "aicen": [
          0.1948814864561205,
          0.19107776591178488,
          0.19861808015743235,
          0.08526598898361806,
          0.10446354614446451
        ]
      },
      "assertions": [
        {
          "variable": "Si_tref",
          "time": 0.0,
          "expected": 271.4738721845051,
          "tolerance": {
            "rel": 1e-09
          }
        },
        {
          "variable": "Si_qref",
          "time": 0.0,
          "expected": 0.0027170017327940135,
          "tolerance": {
            "rel": 1e-09
          }
        },
        {
          "variable": "Si_u10",
          "time": 0.0,
          "expected": 0.5345052120434555,
          "tolerance": {
            "rel": 0.0001
          }
        }
      ]
    },
    {
      "id": "icecap_similarity_step1_cell3_6",
      "description": "Instantaneous pin of the similarity-scheme reference-height exports at cell (3,6) step 1 (Si_tref/Si_qref rel 1e-9, Si_u10 rel 1e-4) against cice_run_exports.csv row (step 1, i=3, j=6). The .esm runs the full 5-iteration unroll of atmo_boundary_layer (icepack_atmo.F90:52-389; natmiter = 5 and atmiter_conv = 0 make the do-while of F90:269 always run 5 updates), with highfreq = .true. relative wind (F90:176-180, 205-210), and aggregates the per-category Trefn/Qrefn/Urefn by aicen_init (merge_fluxes, icepack_flux.F90:180-260; the merge call passes aicen_init, icepack_therm_vertical.F90:3169) then divides by the post-thermo aice (scale_fluxes, ice_flux.F90:1565-1592). The uvelT/vvelT inputs are the uarea-weighted U-point reconstruction of ice_step_mod.F90:114-128. Si_u10 is pinned to rel 1e-4 because the uvelT_icep reconstruction carries a ~1e-4 m/s gap against the run (documented in README.md).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Sa_u": 0.5936218983660015,
        "Sa_v": 0.8042636384108163,
        "Sa_ptem": 272.68821412122486,
        "Sa_shum": 0.003041075136324154,
        "Sa_dens": 1.265176701724083,
        "Sa_z": 10.0,
        "uvelT": -0.005355237959061165,
        "vvelT": 0.005799480119396538,
        "Tsfcn": [
          -8.08718063677509,
          -11.763846376836845,
          -12.25355106328962,
          -13.040937207939145,
          -13.875145202591531
        ],
        "aicen_init": [
          0.2665650105082223,
          0.2729552906269476,
          0.16782709550233882,
          0.05190494974759436,
          0.045590900958074214
        ],
        "aicen": [
          0.2665298255694812,
          0.2729006570477799,
          0.16778864231529517,
          0.05189257221180012,
          0.04558044632846786
        ]
      },
      "assertions": [
        {
          "variable": "Si_tref",
          "time": 0.0,
          "expected": 269.239584343193,
          "tolerance": {
            "rel": 1e-09
          }
        },
        {
          "variable": "Si_qref",
          "time": 0.0,
          "expected": 0.002559542678647623,
          "tolerance": {
            "rel": 1e-09
          }
        },
        {
          "variable": "Si_u10",
          "time": 0.0,
          "expected": 0.3594421313465572,
          "tolerance": {
            "rel": 0.0001
          }
        }
      ]
    },
    {
      "id": "icecap_similarity_step1_cell4_6",
      "description": "Instantaneous pin of the similarity-scheme reference-height exports at cell (4,6) step 1 (Si_tref/Si_qref rel 1e-9, Si_u10 rel 1e-4) against cice_run_exports.csv row (step 1, i=4, j=6). The .esm runs the full 5-iteration unroll of atmo_boundary_layer (icepack_atmo.F90:52-389; natmiter = 5 and atmiter_conv = 0 make the do-while of F90:269 always run 5 updates), with highfreq = .true. relative wind (F90:176-180, 205-210), and aggregates the per-category Trefn/Qrefn/Urefn by aicen_init (merge_fluxes, icepack_flux.F90:180-260; the merge call passes aicen_init, icepack_therm_vertical.F90:3169) then divides by the post-thermo aice (scale_fluxes, ice_flux.F90:1565-1592). The uvelT/vvelT inputs are the uarea-weighted U-point reconstruction of ice_step_mod.F90:114-128. Si_u10 is pinned to rel 1e-4 because the uvelT_icep reconstruction carries a ~1e-4 m/s gap against the run (documented in README.md).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "Sa_u": 0.7380477128266603,
        "Sa_v": 0.45505320851051023,
        "Sa_ptem": 273.0265434450146,
        "Sa_shum": 0.003044734709515831,
        "Sa_dens": 1.2635093716946606,
        "Sa_z": 10.0,
        "uvelT": -0.004303182797437944,
        "vvelT": 0.010727121454501366,
        "Tsfcn": [
          -8.67286130365449,
          -12.093617264877656,
          -12.58295647748278,
          -13.369752775218103,
          -14.188849746616368
        ],
        "aicen_init": [
          0.293731361151834,
          0.2767248383597799,
          0.1542216731264217,
          0.047162892029043633,
          0.04080763501316767
        ],
        "aicen": [
          0.2936476965493385,
          0.27663678612600096,
          0.15417825363337812,
          0.04715026122523659,
          0.04079790528181482
        ]
      },
      "assertions": [
        {
          "variable": "Si_tref",
          "time": 0.0,
          "expected": 269.39930618942464,
          "tolerance": {
            "rel": 1e-09
          }
        },
        {
          "variable": "Si_qref",
          "time": 0.0,
          "expected": 0.0025495223020029797,
          "tolerance": {
            "rel": 1e-09
          }
        },
        {
          "variable": "Si_u10",
          "time": 0.0,
          "expected": 0.311577952756512,
          "tolerance": {
            "rel": 0.0001
          }
        }
      ]
    },
    {
      "id": "icecap_strength_rothrock_step1_cell2_4",
      "description": "Instantaneous pin of the Rothrock ice strength (row 1: step 1, i=2, j=4) against cice_ice_strength.csv. The .esm transcribes icepack_ice_strength (icepack_mechred.F90:1660-1712) with the D-class settings kstrength = 1, krdg_partic = 1, krdg_redist = 1, mu_rdg = 4: the cumulative distribution Gsum (F90:848-889), the exponential participation function (F90:919-934), the exponential redistribution hrmin/hrexp/krdg (F90:1004-1010), aksum (F90:1031-1036), and strength = Cf*Cp*sum(apartic*dh2rdg)/aksum (F90:1697-1710; Cf = 17, icepack_parameters.F90:261, Cp = 0.5 gravit (rhow-rhoi) rhoi/rhow, F90:2814).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.009853548870050664,
          0.012856324595003365,
          0.029676941490770437,
          0.16811440592585572,
          0.7737911360216866
        ],
        "vicen": [
          0.0033680184834617927,
          0.015542052227473355,
          0.06637765750622569,
          0.590810760871143,
          21.61213381468219
        ],
        "aice0": 0.005707643096633186
      },
      "assertions": [
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 321248.8660482337,
          "tolerance": {
            "rel": 1e-09
          }
        }
      ]
    },
    {
      "id": "icecap_strength_rothrock_step1_cell2_5",
      "description": "Instantaneous pin of the Rothrock ice strength (row 4: step 1, i=2, j=5) against cice_ice_strength.csv. The .esm transcribes icepack_ice_strength (icepack_mechred.F90:1660-1712) with the D-class settings kstrength = 1, krdg_partic = 1, krdg_redist = 1, mu_rdg = 4: the cumulative distribution Gsum (F90:848-889), the exponential participation function (F90:919-934), the exponential redistribution hrmin/hrexp/krdg (F90:1004-1010), aksum (F90:1031-1036), and strength = Cf*Cp*sum(apartic*dh2rdg)/aksum (F90:1697-1710; Cf = 17, icepack_parameters.F90:261, Cp = 0.5 gravit (rhow-rhoi) rhoi/rhow, F90:2814).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "aicen": [
          0.19517590526067544,
          0.17517092814581073,
          0.20299967624466317,
          0.09250674814792506,
          0.12164352345239411
        ],
        "vicen": [
          0.03492051855887914,
          0.1881462069722783,
          0.3803456398502473,
          0.32465543818502113,
          1.449938023658202
        ],
        "aice0": 0.2125032187485315
      },
      "assertions": [
        {
          "variable": "strength",
          "time": 0.0,
          "expected": 87.09763709741893,
          "tolerance": {
            "rel": 1e-09
          }
        }
      ]
    },
    {
      "id": "icecap_evp_stress_step1_cell2_4_corner1_ksub1",
      "description": "Instantaneous pin of the EVP stress pointwise laws against cice_evp_stress.csv row (step 1, i=2, j=4, corner 1 = NE, ksub 1): the strain invariant Delta = sqrt(divu^2 + e_factor*(tension^2 + shear^2)) (strain_rates, ice_dyn_shared.F90:2156-2159) with e_factor = e_yieldcurve^2/e_plasticpot^4 = 0.25 (set_evp_parameters, F90:465; the D-class e_yieldcurve = e_plasticpot = 2 - verified by fitting the dumped Delta column against divu/tension/shear on all 184320 rows); the capped viscosity scale tmpcalc = capping*strength/max(Delta, DminTarea) + (1-capping)*strength/(Delta + DminTarea) (visc_replpress, F90:2467-2468) with capping = 1 and Ktens = 0 (verified: zetax2 = strength/max(Delta, DminTarea) and rep_prs = strength*Delta/max(Delta, DminTarea) on every row); zetax2 = (1+Ktens)*tmpcalc, rep_prs = (1-Ktens)*tmpcalc*Delta, etax2 = epp2i*zetax2 with epp2i = 1/e_plasticpot^2 = 0.25 (F90:464, verified from the dumped etax2/zetax2 ratio); and the classic-EVP under-relaxed maps stressp_new = (stressp*(1-arlx1i*revp) + arlx1i*(zetax2*divu - rep_prs))*denom1, stressm_new = (stressm*(1-arlx1i*revp) + arlx1i*etax2*tension)*denom1, stress12_new = (stress12*(1-arlx1i*revp) + arlx1i*0.5*etax2*shear)*denom1 (stress, ice_dyn_evp.F90:1584-1609) with the dumped arlx1i, revp = 0 (classic EVP) and denom1. All inputs are bound from the dump row; the .esm reproduces the dumped Delta/zetax2/etax2/rep_prs/newp/newm/new12 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "evp_divu": 20.907803428846478,
        "evp_tension": 4.541672244273201,
        "evp_shear": 24.03321850972089,
        "evp_strength": 321248.8660482337,
        "evp_DminTarea": 0.015253078080270946,
        "evp_oldp": -162310.08205052456,
        "evp_oldm": -33651.37177629694,
        "evp_old12": 42746.51751297678,
        "evp_arlx1i": 0.011574074074074075,
        "evp_revp": 0.0,
        "evp_denom1": 0.9885583524027459
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "evp_Delta",
          "time": 0.0,
          "expected": 24.221722459331474
        },
        {
          "variable": "evp_zetax2",
          "time": 0.0,
          "expected": 13262.841508799132
        },
        {
          "variable": "evp_etax2",
          "time": 0.0,
          "expected": 3315.710377199783
        },
        {
          "variable": "evp_rep_prs",
          "time": 0.0,
          "expected": 321248.8660482337
        },
        {
          "variable": "evp_newp",
          "time": 0.0,
          "expected": -160955.87038946955
        },
        {
          "variable": "evp_newm",
          "time": 0.0,
          "expected": -33094.046357916224
        },
        {
          "variable": "evp_new12",
          "time": 0.0,
          "expected": 42713.303308081115
        }
      ]
    },
    {
      "id": "icecap_evp_stress_step1_cell2_5_corner3_ksub2",
      "description": "Instantaneous pin of the EVP stress pointwise laws against cice_evp_stress.csv row (step 1, i=2, j=5, corner 3 = SW, ksub 2): the strain invariant Delta = sqrt(divu^2 + e_factor*(tension^2 + shear^2)) (strain_rates, ice_dyn_shared.F90:2156-2159) with e_factor = e_yieldcurve^2/e_plasticpot^4 = 0.25 (set_evp_parameters, F90:465; the D-class e_yieldcurve = e_plasticpot = 2 - verified by fitting the dumped Delta column against divu/tension/shear on all 184320 rows); the capped viscosity scale tmpcalc = capping*strength/max(Delta, DminTarea) + (1-capping)*strength/(Delta + DminTarea) (visc_replpress, F90:2467-2468) with capping = 1 and Ktens = 0 (verified: zetax2 = strength/max(Delta, DminTarea) and rep_prs = strength*Delta/max(Delta, DminTarea) on every row); zetax2 = (1+Ktens)*tmpcalc, rep_prs = (1-Ktens)*tmpcalc*Delta, etax2 = epp2i*zetax2 with epp2i = 1/e_plasticpot^2 = 0.25 (F90:464, verified from the dumped etax2/zetax2 ratio); and the classic-EVP under-relaxed maps stressp_new = (stressp*(1-arlx1i*revp) + arlx1i*(zetax2*divu - rep_prs))*denom1, stressm_new = (stressm*(1-arlx1i*revp) + arlx1i*etax2*tension)*denom1, stress12_new = (stress12*(1-arlx1i*revp) + arlx1i*0.5*etax2*shear)*denom1 (stress, ice_dyn_evp.F90:1584-1609) with the dumped arlx1i, revp = 0 (classic EVP) and denom1. All inputs are bound from the dump row; the .esm reproduces the dumped Delta/zetax2/etax2/rep_prs/newp/newm/new12 to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "evp_divu": -39.858108310696224,
        "evp_tension": 64.43413635167755,
        "evp_shear": -132.6714702865395,
        "evp_strength": 87.09763709741893,
        "evp_DminTarea": 0.01593032537954344,
        "evp_oldp": -131.1390888910238,
        "evp_oldm": 11.54012615466649,
        "evp_old12": -17.652241518938407,
        "evp_arlx1i": 0.011574074074074075,
        "evp_revp": 0.0,
        "evp_denom1": 0.9885583524027459
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "evp_Delta",
          "time": 0.0,
          "expected": 83.82743009869662
        },
        {
          "variable": "evp_zetax2",
          "time": 0.0,
          "expected": 1.0390111804080362
        },
        {
          "variable": "evp_etax2",
          "time": 0.0,
          "expected": 0.25975279510200905
        },
        {
          "variable": "evp_rep_prs",
          "time": 0.0,
          "expected": 87.09763709741893
        },
        {
          "variable": "evp_newp",
          "time": 0.0,
          "expected": -131.1090153025927
        },
        {
          "variable": "evp_newm",
          "time": 0.0,
          "expected": 11.599586347603168
        },
        {
          "variable": "evp_new12",
          "time": 0.0,
          "expected": -17.64742059330537
        }
      ]
    },
    {
      "id": "icecap_evp_momentum_step1_cell2_4_ksub1",
      "description": "Instantaneous pin of the stepu ocean-ice stress laws against cice_evp_momentum.csv row (step 1, i=2, j=4, ksub 1): vrel = aiX*rhow*Cw*sqrt((uocn-uold)^2 + (vocn-vold)^2) (stepu, ice_dyn_shared.F90:931-932, with the subcycle-entry velocities uold/vold and rhow = 1026, F90:65); the partial ocean-ice stresses taux = vrel*waterx, tauy = vrel*watery (F90:933-934; 'NOTE this is not the entire ocn stress term') with the rotated ocean current waterx = uocn*cosw - vocn*sinw*sign(1,fm), watery = vocn*cosw + uocn*sinw*sign(1,fm) (dyn_prep2, F90:817-818) - the dumped taux/tauy columns carry these stepu partials, so the pin transposes that form rather than the dyn_finish full stress of F90:1345-1348 that cice_dynamics.esm eqs 26-27 carry (the difference is the -vrel*uvel term; the full form is not in the dump); and the seabed stress coefficient Cb = TbU/(sqrt(uold^2 + vold^2) + u0) (F90:937). The traced cells have TbU = 0 (no landfast grounding in the traced region), so the Cb pin checks the wiring with a zero numerator. All inputs are bound from the dump row (including the run's Cw and u0); the .esm reproduces the dumped vrel/taux/tauy/Cb to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "ocn_aiX": 0.8864531679460242,
        "ocn_uold": 0.00020811424695413395,
        "ocn_vold": 0.00031864840770188645,
        "ocn_uocn": 1.5095414346433244e-05,
        "ocn_vocn": -0.0009747150766391618,
        "ocn_Cw": 0.005359999999999999,
        "ocn_TbU": 0.0,
        "ocn_cosw": 1.0,
        "ocn_sinw": 0.0,
        "ocn_hemis": -1.0,
        "ocn_u0": 5e-05
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "ocn_vrel",
          "time": 0.0,
          "expected": 0.006374876324561105
        },
        {
          "variable": "ocn_taux",
          "time": 0.0,
          "expected": 9.623139952651734e-08
        },
        {
          "variable": "ocn_tauy",
          "time": 0.0,
          "expected": -6.213688065259756e-06
        },
        {
          "variable": "ocn_Cb",
          "time": 0.0,
          "expected": 0.0
        }
      ]
    },
    {
      "id": "icecap_evp_momentum_step1_cell2_5_ksub1",
      "description": "Instantaneous pin of the stepu ocean-ice stress laws against cice_evp_momentum.csv row (step 1, i=2, j=5, ksub 1): vrel = aiX*rhow*Cw*sqrt((uocn-uold)^2 + (vocn-vold)^2) (stepu, ice_dyn_shared.F90:931-932, with the subcycle-entry velocities uold/vold and rhow = 1026, F90:65); the partial ocean-ice stresses taux = vrel*waterx, tauy = vrel*watery (F90:933-934; 'NOTE this is not the entire ocn stress term') with the rotated ocean current waterx = uocn*cosw - vocn*sinw*sign(1,fm), watery = vocn*cosw + uocn*sinw*sign(1,fm) (dyn_prep2, F90:817-818) - the dumped taux/tauy columns carry these stepu partials, so the pin transposes that form rather than the dyn_finish full stress of F90:1345-1348 that cice_dynamics.esm eqs 26-27 carry (the difference is the -vrel*uvel term; the full form is not in the dump); and the seabed stress coefficient Cb = TbU/(sqrt(uold^2 + vold^2) + u0) (F90:937). The traced cells have TbU = 0 (no landfast grounding in the traced region), so the Cb pin checks the wiring with a zero numerator. All inputs are bound from the dump row (including the run's Cw and u0); the .esm reproduces the dumped vrel/taux/tauy/Cb to round-off.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "ocn_aiX": 0.7920360339173104,
        "ocn_uold": -0.005690578514297262,
        "ocn_vold": -0.0003624392479653095,
        "ocn_uocn": 6.500557676421566e-05,
        "ocn_vocn": -0.0015312496376901155,
        "ocn_Cw": 0.00536,
        "ocn_TbU": 0.0,
        "ocn_cosw": 1.0,
        "ocn_sinw": 0.0,
        "ocn_hemis": -1.0,
        "ocn_u0": 5e-05
      },
      "tolerance": {
        "rel": 1e-12,
        "abs": 0.0
      },
      "assertions": [
        {
          "variable": "ocn_vrel",
          "time": 0.0,
          "expected": 0.025581248187096586
        },
        {
          "variable": "ocn_taux",
          "time": 0.0,
          "expected": 1.6629237927507597e-06
        },
        {
          "variable": "ocn_tauy",
          "time": 0.0,
          "expected": -3.917127701815257e-05
        },
        {
          "variable": "ocn_Cb",
          "time": 0.0,
          "expected": 0.0
        }
      ]
    }
  ]
}
```

</details>
