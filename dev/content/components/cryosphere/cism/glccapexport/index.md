---
title: "GlcCapExport"
slug: "glccapexport"
domains: ["cryosphere"]
component_types: ["model"]
subdomains: ["cism"]
domain: "cryosphere"
subdomain: "cism"
component_type: "model"
esm_version: "2.0.0"
esm_path: "components/cryosphere/cism/cism_cap.esm"
reference: "https://github.com/ESCOMP/CESM"
description: "Stage-2 implementation of the CISM GLC cap coupling boundary (stage 2 of the EqESM project; CISM = cismwrap_3_00_002 / cism_main_3.00.002 as built in CESM cesm3.0-alphabranch, reference run T1850Gg/f09_g17_gris20, CISM_LANE.md row 15): the mediator-to-CISM import transformations and the CISM-to-mediator export laws around glad_gcm. (a) GlcCapImport - the cap import_fields processing (drivers/cpl/nuopc/glc_import_export.F90:326-333): tsfc = tsfc_raw - tkfrz (the Sl_tsrf temperature, K, converted to degC by subtracting SHR_CONST_TKFRZ = 273.15 K, glc_constants.F90:22-23, shr_const_mod.F90:37) with the -250 degC sentinel clamp to 0 (the 'Jer hack' of F90:328-333: land points where CLM sees ocean send a raw 0 K, which the conversion would drop to -273.15 degC), and the qsmb pass-through (state_getimport, F90:679-714, applies no conversion; qsmb stays kg/m2/s). The halo conversion (vector_to_spatial / parallel_convert_nonhaloed_to_haloed) is a grid operation, deferred to the stage-3 assembly. The model-side continuation - the mbal averaging of qsmb/tsfc over the coupling interval and the qsmb -> acab SMB conversion (glad_main.F90:800-824, glad_timestep.F90:200, glide_set_acab; acab = qsmb * tstep_mbal * 3600/1000 * rhow/rhoi m/yr ice, pinned by the stage-1 smb_chain validator check) - belongs to the surface-forcing/transport lane, not the cap. (b) GlcCapExport - the export fields of glad_set_output_fields (glad_main.F90:971-1027) / set_output_states (glad_output_states.F90:48-105): the surface elevation topo = usrf gated by the active grid (usrf > 0, F90:110-133), the ice-covered flag ice_covered = (thck > min_thck = 0, F90:137-158, glad_constants.F90:63) AND (usrf > 0), and the three coupling-interval-averaged fluxes of glad_output_fluxes (F90:77-161): rofi = mean over the interval of rhoi*(calving_thck + removal_thck)/dt (F90:104-105), rofl = mean of rhoi*bmlt + rhoi*lateral_melt_thck/dt (F90:128-129), hflx = mean of -ucondflx (F90:138-139; ucondflx positive down, glissade_therm.F90:669; the sign flip makes hflx positive up per the F90:135-136 comment, which contradicts the 'positive down' labels of glad_main.F90:625 and the CMEPS field dictionary esmFldsExchange_cesm_mod.F90:816 - see bugs.md; unpinned by the dump because hflx = 0 everywhere in this window). The averages are written as storage ODEs D(S)/dt = f with the export S/T_coupling - the continuous limit of the Fortran's per-dynamics-step accumulation (reset at the interval start, glad_timestep.F90:149; one accumulation per glissade_tstep, F90:290; average = sum/av_count_output, F90:151-159). With piecewise-constant integrands over the n_icetstep = 2 dynamics steps of dt = 0.5 yr, the Fortran average sum_k f_k/count equals (1/T_coupling)*integral_0^T_coupling f dt with T_coupling = count*dt = 8760 h = 3.1536e7 s (tstep_mbal at GLC_NCPL = 1), so the ODE form is that integral exactly. The literal `integral` op is NOT used because the CLI cannot lower it (probed: unlowered_operator, esm-spec section 4.2 / 9.6.8 - a file using it validates but cannot simulate); the differential form is the same continuous limit the rest of stage 2 uses for storage (mosart_channel D(wr)/dt). The integrands (calving_thck, removal_thck, bmlt, lateral_melt_thck, ucondflx) are per-dynamics-step CISM state that cism_cap.csv does not carry, so they enter as parameters (the dump carries only the final interval averages, all zero in this window: a 2-year cold-base run with no calving, no basal melt and ucondflx = 0); the averages' zero rows are dump-pinned and the averaging law itself is pinned synthetically with constant integrands from the source formula. ice_sheet_grid_mask (= the same active-grid gate) is not dumped and is not modeled. Time convention: model time in seconds, matching the dump's thour column x 3600 (cap_step 1 at 0 h, cap_step 2 at 8760 h)."
tags: ["cryosphere", "cism", "model", "ice-sheet", "coupler", "cmeps", "unit-conversion", "cesm"]
---

## Description

Stage-2 implementation of the CISM GLC cap coupling boundary (stage 2 of the EqESM project; CISM = cismwrap\_3\_00\_002 / cism\_main\_3.00.002 as built in CESM cesm3.0-alphabranch, reference run T1850Gg/f09\_g17\_gris20, CISM\_LANE.md row 15): the mediator-to-CISM import transformations and the CISM-to-mediator export laws around glad\_gcm. (a) GlcCapImport - the cap import\_fields processing (drivers/cpl/nuopc/glc\_import\_export.F90:326-333): tsfc = tsfc\_raw - tkfrz (the Sl\_tsrf temperature, K, converted to degC by subtracting SHR\_CONST\_TKFRZ = 273.15 K, glc\_constants.F90:22-23, shr\_const\_mod.F90:37) with the -250 degC sentinel clamp to 0 (the 'Jer hack' of F90:328-333: land points where CLM sees ocean send a raw 0 K, which the conversion would drop to -273.15 degC), and the qsmb pass-through (state\_getimport, F90:679-714, applies no conversion; qsmb stays kg/m2/s). The halo conversion (vector\_to\_spatial / parallel\_convert\_nonhaloed\_to\_haloed) is a grid operation, deferred to the stage-3 assembly. The model-side continuation - the mbal averaging of qsmb/tsfc over the coupling interval and the qsmb -\> acab SMB conversion (glad\_main.F90:800-824, glad\_timestep.F90:200, glide\_set\_acab; acab = qsmb \* tstep\_mbal \* 3600/1000 \* rhow/rhoi m/yr ice, pinned by the stage-1 smb\_chain validator check) - belongs to the surface-forcing/transport lane, not the cap. (b) GlcCapExport - the export fields of glad\_set\_output\_fields (glad\_main.F90:971-1027) / set\_output\_states (glad\_output\_states.F90:48-105): the surface elevation topo = usrf gated by the active grid (usrf \> 0, F90:110-133), the ice-covered flag ice\_covered = (thck \> min\_thck = 0, F90:137-158, glad\_constants.F90:63) AND (usrf \> 0), and the three coupling-interval-averaged fluxes of glad\_output\_fluxes (F90:77-161): rofi = mean over the interval of rhoi\*(calving\_thck + removal\_thck)/dt (F90:104-105), rofl = mean of rhoi\*bmlt + rhoi\*lateral\_melt\_thck/dt (F90:128-129), hflx = mean of -ucondflx (F90:138-139; ucondflx positive down, glissade\_therm.F90:669; the sign flip makes hflx positive up per the F90:135-136 comment, which contradicts the 'positive down' labels of glad\_main.F90:625 and the CMEPS field dictionary esmFldsExchange\_cesm\_mod.F90:816 - see bugs.md; unpinned by the dump because hflx = 0 everywhere in this window). The averages are written as storage ODEs D(S)/dt = f with the export S/T\_coupling - the continuous limit of the Fortran's per-dynamics-step accumulation (reset at the interval start, glad\_timestep.F90:149; one accumulation per glissade\_tstep, F90:290; average = sum/av\_count\_output, F90:151-159). With piecewise-constant integrands over the n\_icetstep = 2 dynamics steps of dt = 0.5 yr, the Fortran average sum\_k f\_k/count equals (1/T\_coupling)\*integral\_0^T\_coupling f dt with T\_coupling = count\*dt = 8760 h = 3.1536e7 s (tstep\_mbal at GLC\_NCPL = 1), so the ODE form is that integral exactly. The literal `integral` op is NOT used because the CLI cannot lower it (probed: unlowered\_operator, esm-spec section 4.2 / 9.6.8 - a file using it validates but cannot simulate); the differential form is the same continuous limit the rest of stage 2 uses for storage (mosart\_channel D(wr)/dt). The integrands (calving\_thck, removal\_thck, bmlt, lateral\_melt\_thck, ucondflx) are per-dynamics-step CISM state that cism\_cap.csv does not carry, so they enter as parameters (the dump carries only the final interval averages, all zero in this window: a 2-year cold-base run with no calving, no basal melt and ucondflx = 0); the averages' zero rows are dump-pinned and the averaging law itself is pinned synthetically with constant integrands from the source formula. ice\_sheet\_grid\_mask (= the same active-grid gate) is not dumped and is not modeled. Time convention: model time in seconds, matching the dump's thour column x 3600 (cap\_step 1 at 0 h, cap\_step 2 at 8760 h).

## Reference

- CISM (Community Ice Sheet Model) cismwrap_3_00_002 / cism_main_3.00.002, as built in CESM cesm3.0-alphabranch (checkout stage1/cesm/components/cism, reference run T1850Gg/f09_g17_gris20): libglissade/glissade_basal_traction.F90, libglissade/glissade_therm.F90, libglissade/glissade_grid_operators.F90, libglissade/glissade_velo_higher.F90, libglissade/glissade_mass_balance.F90, libglissade/glissade_calving.F90, libglissade/glissade_masks.F90, libglissade/glissade_utils.F90, libglimmer/glimmer_physcon.F90, libglimmer/glimmer_utils.F90, libglide/glide_types.F90, libglide/glide_setup.F90, libglad/glad_main.F90, libglad/glad_timestep.F90, libglad/glad_output_states.F90, libglad/glad_output_fluxes.F90, drivers/cpl/nuopc/glc_import_export.F90 - the reference implementation these components are transcribed from.
- EarthSciModels - the authoritative .esm corpus this component lives in.

## Variables

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `S_rofi` | `kg/m^2` | `0.0` | accumulated solid-ice runoff mass per area over the coupling interval: D(S\_rofi)/dt = rhoi\*(calving\_rate + removal\_rate), the continuous limit of the Fortran's per-step rofi\_sum accumulation (F90:104-105; reset at the interval start, glad\_timestep.F90:149) |
| `S_rofl` | `kg/m^2` | `0.0` | accumulated liquid runoff mass per area over the coupling interval: D(S\_rofl)/dt = rhoi\*(bmlt + lateral\_melt\_rate), the continuous limit of rofl\_sum (F90:128-129) |
| `S_hflx` | `J/m^2` | `0.0` | accumulated heat per area over the coupling interval: D(S\_hflx)/dt = -ucondflx, the continuous limit of hflx\_sum (F90:138-139) |

## Parameters

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `usrf` | `m` | `0.0` | ice surface elevation (glide\_geometry%usrf, m); not carried by cism\_cap.csv - the test inputs take the transport-exit usrf of the same cell/step from cism\_transport.csv (cross-file identity topo == usrf verified on all 64 export rows) |
| `thck` | `m` | `0.0` | ice thickness (glide\_geometry%thck, m); the ice-covered test of is\_ice\_covered is thck \> min\_thck with min\_thck = 0 (glad\_constants.F90:63, glad\_output\_states.F90:152) |
| `calving_rate` | `m/s` | `0.0` | calving thickness removal rate calving\_thck/dt (m of ice per dynamics step divided by dt; glad\_output\_fluxes.F90:104-105). Per-dynamics-step CISM state not carried by cism\_cap.csv, so an input here; zero throughout the reference window (no calving) |
| `removal_rate` | `m/s` | `0.0` | other solid-ice removal rate removal\_thck/dt (icebergs/isthmuses from glissade\_handle\_ice\_caps, forced retreat, tiny-thickness cleanup; tracked separately from calving but lost as solid ice, F90:91-96, 104-105). Not carried by the dump; zero in this window |
| `bmlt` | `m/s` | `0.0` | basal melt rate (model%basal\_melt%bmlt, m/s ice; F90:122-128). Not carried by cism\_cap.csv (the thermo dump carries the step-integrated bmlt\_ground m/yr); zero in this window (cold base) |
| `lateral_melt_rate` | `m/s` | `0.0` | lateral/submarine melt thickness rate lateral\_melt%melt\_thck/dt (m of ice per dynamics step divided by dt; F90:117-129). Not carried by the dump; zero in this window |
| `ucondflx` | `W/m^2` | `0.0` | conductive heat flux at the upper surface (model%temper%ucondflx, W/m2, positive down; glissade\_therm.F90:669); hflx = -ucondflx (the sign flip of F90:138-139, see metadata and bugs.md on the up/down label contradiction). Not carried by the dump; zero in this window |
| `rhoi` | `kg/m^3` | `917.0` | ice density (glide\_types default 917.0 kg/m3, the rhoi of glad\_output\_fluxes.F90:81) |
| `T_coupling` | `s` | `31536000.0` | coupling interval length 8760 h = 1 yr (tstep\_mbal at GLC\_NCPL = 1; = n\_icetstep \* dt = 2 \* 0.5 yr). The Fortran divides the flux sum by the step count av\_count\_output = n\_icetstep (F90:152-154); the continuous limit replaces sum\_k f\_k / count by (1/T\_coupling) \* integral\_0^T\_coupling f dt, identical for piecewise-constant f\_k over the count steps of length dt |

## Observed

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `active_grid` | `1` |  | the active-grid mask of is\_in\_active\_grid (usrf \> 0, glad\_output\_states.F90:110-133, the same condition that sets ice\_sheet\_grid\_mask - not dumped, not modeled separately) |
| `topo` | `m` |  | exported surface elevation: usrf on the active grid, 0 elsewhere (glad\_output\_states.F90:91, 97-99) |
| `ice_covered` | `1` |  | exported ice-covered flag: 1 where thck \> min\_thck = 0 (F90:152, glad\_constants.F90:63) on the active grid, 0 elsewhere (F90:82-86, 97-99) |
| `rofi` | `kg/m^2/s` |  | exported solid ice runoff (kg/m2/s = mm H2O/s), the coupling-interval average of rhoi\*(calving\_rate + removal\_rate): S\_rofi/T\_coupling at the interval end (the Fortran's calculate\_average\_output\_fluxes, F90:143-161) |
| `rofl` | `kg/m^2/s` |  | exported liquid runoff (kg/m2/s = mm H2O/s), the coupling-interval average of rhoi\*(bmlt + lateral\_melt\_rate): S\_rofl/T\_coupling |
| `hflx` | `W/m^2` |  | exported heat flux (W/m2), the coupling-interval average of -ucondflx: S\_hflx/T\_coupling |

## Observed expressions

$$
active_{grid} = \mathrm{ifelse}\left(\mathrm{>}\left(usrf, \mathrm{const}\left(\right)\right), \mathrm{const}\left(\right), \mathrm{const}\left(\right)\right)
$$
_the active-grid mask of is\_in\_active\_grid (usrf \> 0, glad\_output\_states.F90:110-133, the same condition that sets ice\_sheet\_grid\_mask - not dumped, not modeled separately)_

$$
topo = \mathrm{ifelse}\left(active_{grid} = \mathrm{const}\left(\right), usrf, \mathrm{const}\left(\right)\right)
$$
_exported surface elevation: usrf on the active grid, 0 elsewhere (glad\_output\_states.F90:91, 97-99)_

$$
ice_{covered} = \mathrm{ifelse}\left(active_{grid} = \mathrm{const}\left(\right), \mathrm{ifelse}\left(\mathrm{>}\left(thck, \mathrm{const}\left(\right)\right), \mathrm{const}\left(\right), \mathrm{const}\left(\right)\right), \mathrm{const}\left(\right)\right)
$$
_exported ice-covered flag: 1 where thck \> min\_thck = 0 (F90:152, glad\_constants.F90:63) on the active grid, 0 elsewhere (F90:82-86, 97-99)_

$$
rofi = \frac{S_{rofi}}{T_{coupling}}
$$
_exported solid ice runoff (kg/m2/s = mm H2O/s), the coupling-interval average of rhoi\*(calving\_rate + removal\_rate): S\_rofi/T\_coupling at the interval end (the Fortran's calculate\_average\_output\_fluxes, F90:143-161)_

$$
rofl = \frac{S_{rofl}}{T_{coupling}}
$$
_exported liquid runoff (kg/m2/s = mm H2O/s), the coupling-interval average of rhoi\*(bmlt + lateral\_melt\_rate): S\_rofl/T\_coupling_

$$
hflx = \frac{S_{hflx}}{T_{coupling}}
$$
_exported heat flux (W/m2), the coupling-interval average of -ucondflx: S\_hflx/T\_coupling_

## Equations

$$
\mathrm{D}\left(S_{rofi}\right) = rhoi \cdot \left(calving_{rate} + removal_{rate}\right)
$$

$$
\mathrm{D}\left(S_{rofl}\right) = rhoi \cdot \left(bmlt + lateral_{melt\,rate}\right)
$$

$$
\mathrm{D}\left(S_{hflx}\right) = -ucondflx
$$

## Raw .esm

<details><summary>Raw .esm JSON (this component)</summary>

```json
{
  "variables": {
    "usrf": {
      "type": "parameter",
      "units": "m",
      "default": 0.0,
      "description": "ice surface elevation (glide_geometry%usrf, m); not carried by cism_cap.csv - the test inputs take the transport-exit usrf of the same cell/step from cism_transport.csv (cross-file identity topo == usrf verified on all 64 export rows)"
    },
    "thck": {
      "type": "parameter",
      "units": "m",
      "default": 0.0,
      "description": "ice thickness (glide_geometry%thck, m); the ice-covered test of is_ice_covered is thck > min_thck with min_thck = 0 (glad_constants.F90:63, glad_output_states.F90:152)"
    },
    "calving_rate": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.0,
      "description": "calving thickness removal rate calving_thck/dt (m of ice per dynamics step divided by dt; glad_output_fluxes.F90:104-105). Per-dynamics-step CISM state not carried by cism_cap.csv, so an input here; zero throughout the reference window (no calving)"
    },
    "removal_rate": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.0,
      "description": "other solid-ice removal rate removal_thck/dt (icebergs/isthmuses from glissade_handle_ice_caps, forced retreat, tiny-thickness cleanup; tracked separately from calving but lost as solid ice, F90:91-96, 104-105). Not carried by the dump; zero in this window"
    },
    "bmlt": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.0,
      "description": "basal melt rate (model%basal_melt%bmlt, m/s ice; F90:122-128). Not carried by cism_cap.csv (the thermo dump carries the step-integrated bmlt_ground m/yr); zero in this window (cold base)"
    },
    "lateral_melt_rate": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.0,
      "description": "lateral/submarine melt thickness rate lateral_melt%melt_thck/dt (m of ice per dynamics step divided by dt; F90:117-129). Not carried by the dump; zero in this window"
    },
    "ucondflx": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 0.0,
      "description": "conductive heat flux at the upper surface (model%temper%ucondflx, W/m2, positive down; glissade_therm.F90:669); hflx = -ucondflx (the sign flip of F90:138-139, see metadata and bugs.md on the up/down label contradiction). Not carried by the dump; zero in this window"
    },
    "rhoi": {
      "type": "parameter",
      "units": "kg/m^3",
      "default": 917.0,
      "description": "ice density (glide_types default 917.0 kg/m3, the rhoi of glad_output_fluxes.F90:81)"
    },
    "T_coupling": {
      "type": "parameter",
      "units": "s",
      "default": 31536000.0,
      "description": "coupling interval length 8760 h = 1 yr (tstep_mbal at GLC_NCPL = 1; = n_icetstep * dt = 2 * 0.5 yr). The Fortran divides the flux sum by the step count av_count_output = n_icetstep (F90:152-154); the continuous limit replaces sum_k f_k / count by (1/T_coupling) * integral_0^T_coupling f dt, identical for piecewise-constant f_k over the count steps of length dt"
    },
    "active_grid": {
      "type": "unknown",
      "units": "1",
      "description": "the active-grid mask of is_in_active_grid (usrf > 0, glad_output_states.F90:110-133, the same condition that sets ice_sheet_grid_mask - not dumped, not modeled separately)"
    },
    "topo": {
      "type": "unknown",
      "units": "m",
      "description": "exported surface elevation: usrf on the active grid, 0 elsewhere (glad_output_states.F90:91, 97-99)"
    },
    "ice_covered": {
      "type": "unknown",
      "units": "1",
      "description": "exported ice-covered flag: 1 where thck > min_thck = 0 (F90:152, glad_constants.F90:63) on the active grid, 0 elsewhere (F90:82-86, 97-99)"
    },
    "S_rofi": {
      "type": "unknown",
      "units": "kg/m^2",
      "default": 0.0,
      "description": "accumulated solid-ice runoff mass per area over the coupling interval: D(S_rofi)/dt = rhoi*(calving_rate + removal_rate), the continuous limit of the Fortran's per-step rofi_sum accumulation (F90:104-105; reset at the interval start, glad_timestep.F90:149)"
    },
    "S_rofl": {
      "type": "unknown",
      "units": "kg/m^2",
      "default": 0.0,
      "description": "accumulated liquid runoff mass per area over the coupling interval: D(S_rofl)/dt = rhoi*(bmlt + lateral_melt_rate), the continuous limit of rofl_sum (F90:128-129)"
    },
    "S_hflx": {
      "type": "unknown",
      "units": "J/m^2",
      "default": 0.0,
      "description": "accumulated heat per area over the coupling interval: D(S_hflx)/dt = -ucondflx, the continuous limit of hflx_sum (F90:138-139)"
    },
    "rofi": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "exported solid ice runoff (kg/m2/s = mm H2O/s), the coupling-interval average of rhoi*(calving_rate + removal_rate): S_rofi/T_coupling at the interval end (the Fortran's calculate_average_output_fluxes, F90:143-161)"
    },
    "rofl": {
      "type": "unknown",
      "units": "kg/m^2/s",
      "description": "exported liquid runoff (kg/m2/s = mm H2O/s), the coupling-interval average of rhoi*(bmlt + lateral_melt_rate): S_rofl/T_coupling"
    },
    "hflx": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "exported heat flux (W/m2), the coupling-interval average of -ucondflx: S_hflx/T_coupling"
    }
  },
  "equations": [
    {
      "lhs": "active_grid",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">",
            "args": [
              "usrf",
              {
                "op": "const",
                "args": [],
                "value": 0.0,
                "units": "m"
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
      "lhs": "topo",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": "==",
            "args": [
              "active_grid",
              {
                "op": "const",
                "args": [],
                "value": 1.0,
                "units": "1"
              }
            ]
          },
          "usrf",
          {
            "op": "const",
            "args": [],
            "value": 0.0,
            "units": "m"
          }
        ]
      }
    },
    {
      "lhs": "ice_covered",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": "==",
            "args": [
              "active_grid",
              {
                "op": "const",
                "args": [],
                "value": 1.0,
                "units": "1"
              }
            ]
          },
          {
            "op": "ifelse",
            "args": [
              {
                "op": ">",
                "args": [
                  "thck",
                  {
                    "op": "const",
                    "args": [],
                    "value": 0.0,
                    "units": "m"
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
      "lhs": {
        "op": "D",
        "args": [
          "S_rofi"
        ],
        "wrt": "t"
      },
      "rhs": {
        "op": "*",
        "args": [
          "rhoi",
          {
            "op": "+",
            "args": [
              "calving_rate",
              "removal_rate"
            ]
          }
        ]
      }
    },
    {
      "lhs": {
        "op": "D",
        "args": [
          "S_rofl"
        ],
        "wrt": "t"
      },
      "rhs": {
        "op": "*",
        "args": [
          "rhoi",
          {
            "op": "+",
            "args": [
              "bmlt",
              "lateral_melt_rate"
            ]
          }
        ]
      }
    },
    {
      "lhs": {
        "op": "D",
        "args": [
          "S_hflx"
        ],
        "wrt": "t"
      },
      "rhs": {
        "op": "-",
        "args": [
          "ucondflx"
        ]
      }
    },
    {
      "lhs": "rofi",
      "rhs": {
        "op": "/",
        "args": [
          "S_rofi",
          "T_coupling"
        ]
      }
    },
    {
      "lhs": "rofl",
      "rhs": {
        "op": "/",
        "args": [
          "S_rofl",
          "T_coupling"
        ]
      }
    },
    {
      "lhs": "hflx",
      "rhs": {
        "op": "/",
        "args": [
          "S_hflx",
          "T_coupling"
        ]
      }
    }
  ],
  "tests": [
    {
      "id": "export_topo_step1_cell2511",
      "description": "Dump pin, cism_cap.csv export row (cap_step 1, cell 25,11): topo = 1083.4394647029326 m, ice_covered = 1. usrf and thck are taken from cism_transport.csv exit row (cism_step 2, cell 25,11): usrf = 1083.4394647029326 m, thck = 1.4394647029325882 m (the export happens after the second dynamics step of year 1; the cross-file identity topo == usrf holds on all 64 export rows).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "usrf": 1083.4394647029326,
        "thck": 1.4394647029325882
      },
      "assertions": [
        {
          "variable": "active_grid",
          "time": 0.0,
          "expected": 1.0
        },
        {
          "variable": "topo",
          "time": 0.0,
          "expected": 1083.4394647029326,
          "tolerance": {
            "rel": 1e-12
          }
        },
        {
          "variable": "ice_covered",
          "time": 0.0,
          "expected": 1.0
        }
      ]
    },
    {
      "id": "export_topo_step1_cell2612",
      "description": "Dump pin, cism_cap.csv export row (cap_step 1, cell 26,12): topo = 1870.5192881621372 m from the transport-exit usrf (cism_step 2, cell 26,12; thck = 84.61926374807476 m).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "usrf": 1870.5192881621372,
        "thck": 84.61926374807476
      },
      "assertions": [
        {
          "variable": "topo",
          "time": 0.0,
          "expected": 1870.5192881621372,
          "tolerance": {
            "rel": 1e-12
          }
        },
        {
          "variable": "ice_covered",
          "time": 0.0,
          "expected": 1.0
        }
      ]
    },
    {
      "id": "export_topo_step2_cell2511",
      "description": "Dump pin, cism_cap.csv export row (cap_step 2, cell 25,11): topo = 1082.858046318727 m after year 2 (transport-exit usrf, cism_step 4, cell 25,11; thck = 0.8580463187270456 m - the cell is thinning and nearly ice-free but still covered: ice_covered = 1).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "usrf": 1082.858046318727,
        "thck": 0.8580463187270456
      },
      "assertions": [
        {
          "variable": "topo",
          "time": 0.0,
          "expected": 1082.858046318727,
          "tolerance": {
            "rel": 1e-12
          }
        },
        {
          "variable": "ice_covered",
          "time": 0.0,
          "expected": 1.0
        }
      ]
    },
    {
      "id": "export_topo_step2_cell1913",
      "description": "Dump pin, cism_cap.csv export row (cap_step 2, cell 19,13): topo = 1115.9427409914704 m from the transport-exit usrf (cism_step 4, cell 19,13; thck = 8.042716577407948 m).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "usrf": 1115.9427409914704,
        "thck": 8.042716577407948
      },
      "assertions": [
        {
          "variable": "topo",
          "time": 0.0,
          "expected": 1115.9427409914704,
          "tolerance": {
            "rel": 1e-12
          }
        },
        {
          "variable": "ice_covered",
          "time": 0.0,
          "expected": 1.0
        }
      ]
    },
    {
      "id": "export_ice_covered_thinnest_step1_cell2811",
      "description": "Dump pin at the thinnest traced ice (cap_step 1, cell 28,11): thck = 1.6503583323323985e-05 m - above the min_thck = 0 boundary (glad_constants.F90:63) by 1.65e-5 m, so ice_covered = 1 (the thck > 0 branch of F90:152 fires with the smallest traced thickness); topo = 921.1400311520208 m.",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "usrf": 921.1400311520208,
        "thck": 1.6503583323323985e-05
      },
      "assertions": [
        {
          "variable": "topo",
          "time": 0.0,
          "expected": 921.1400311520208,
          "tolerance": {
            "rel": 1e-12
          }
        },
        {
          "variable": "ice_covered",
          "time": 0.0,
          "expected": 1.0
        }
      ]
    },
    {
      "id": "export_ice_covered_thinnest_step2_cell2811",
      "description": "Dump pin, the same cell one year later (cap_step 2, cell 28,11): thck = 1.961625460091645e-05 m, still above zero, ice_covered = 1; topo = 921.1400342646921 m (the bed-elevation cell topo is nearly static: the surface changed by 3.1e-6 m).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "usrf": 921.1400342646921,
        "thck": 1.961625460091645e-05
      },
      "assertions": [
        {
          "variable": "topo",
          "time": 0.0,
          "expected": 921.1400342646921,
          "tolerance": {
            "rel": 1e-12
          }
        },
        {
          "variable": "ice_covered",
          "time": 0.0,
          "expected": 1.0
        }
      ]
    },
    {
      "id": "export_icefree_synthetic",
      "description": "The ice-free branch of is_ice_covered (F90:152-155), from the SOURCE FORMULA (all 64 dump export rows have ice_covered = 1; the dump window never reaches the branch): with thck = 0 (not > min_thck = 0) on the active grid, ice_covered = 0 while topo still = usrf (set_output_states computes topo for ice-free points the same way, F90:88-91).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "usrf": 1083.4394647029326,
        "thck": 0.0
      },
      "assertions": [
        {
          "variable": "topo",
          "time": 0.0,
          "expected": 1083.4394647029326,
          "tolerance": {
            "rel": 1e-12
          }
        },
        {
          "variable": "ice_covered",
          "time": 0.0,
          "expected": 0.0
        }
      ]
    },
    {
      "id": "export_inactive_grid_synthetic",
      "description": "The inactive-grid branch of set_output_states (F90:93-99), from the SOURCE FORMULA (every traced cell has usrf > 0; the dump window never reaches it): with usrf = 0 (not > 0, the is_in_active_grid test of F90:126), both topo and ice_covered are zeroed even with thick ice (thck = 10 m).",
      "time_span": {
        "start": 0.0,
        "end": 0.0
      },
      "parameter_overrides": {
        "usrf": 0.0,
        "thck": 10.0
      },
      "assertions": [
        {
          "variable": "active_grid",
          "time": 0.0,
          "expected": 0.0
        },
        {
          "variable": "topo",
          "time": 0.0,
          "expected": 0.0
        },
        {
          "variable": "ice_covered",
          "time": 0.0,
          "expected": 0.0
        }
      ]
    },
    {
      "id": "export_fluxes_zero_dump",
      "description": "Dump pin of the flux exports: all 64 export rows of cism_cap.csv (both cap steps, all 32 cells) carry hflx = rofi = rofl = 0 exactly - the 2-year cold-base window has no calving (calving_thck = 0), no removal, no basal/lateral melt (bmlt = 0) and ucondflx = 0 - so with all five integrand inputs at their zero defaults the model integrates the storages over the full coupling interval [0, T_coupling] and the interval averages S/T_coupling stay 0 at t = T_coupling (the ODE integration is exercised, not just the t = 0 defaults). The averaging LAW itself is pinned by the synthetic constant-flux tests below.",
      "time_span": {
        "start": 0.0,
        "end": 31536000.0
      },
      "assertions": [
        {
          "variable": "rofi",
          "time": 31536000.0,
          "expected": 0.0
        },
        {
          "variable": "rofl",
          "time": 31536000.0,
          "expected": 0.0
        },
        {
          "variable": "hflx",
          "time": 31536000.0,
          "expected": 0.0
        }
      ]
    },
    {
      "id": "export_flux_average_solid",
      "description": "The solid-runoff average law, from the SOURCE FORMULA (glad_output_fluxes.F90:104-105, 143-161; the dump carries only zeros): over one coupling interval [0, T_coupling] with constant calving_rate = 1.5 m/yr = 1.5/3.1536e7 m/s and removal_rate = 0.25 m/yr, D(S_rofi)/dt = rhoi*(calving_rate + removal_rate) integrates to S_rofi(T) = rhoi*1.75/3.1536e7 * T = rhoi*1.75 m (1.75 m of ice lost per year), and rofi = S_rofi/T_coupling = 917*1.75/3.1536e7 = 5.088628868594622e-05 kg/m2/s. The Fortran's per-step sum with piecewise-constant rates gives the identical value (sum_k rhoi*(m_k)/dt / count = rhoi*sum(m_k)/T). The intermediate assertion at t = T/2 pins the accumulation itself (S_rofi = rhoi*1.75/2 = 802.375 kg/m2), not just the end state.",
      "time_span": {
        "start": 0.0,
        "end": 31536000.0
      },
      "parameter_overrides": {
        "calving_rate": 4.756468797564688e-08,
        "removal_rate": 7.927447995941146e-09
      },
      "initial_conditions": {
        "S_rofi": 0.0
      },
      "assertions": [
        {
          "variable": "S_rofi",
          "time": 15768000.0,
          "expected": 802.375,
          "tolerance": {
            "rel": 1e-12
          }
        },
        {
          "variable": "rofi",
          "time": 31536000.0,
          "expected": 5.088628868594622e-05,
          "tolerance": {
            "rel": 1e-12
          }
        }
      ]
    },
    {
      "id": "export_flux_average_liquid",
      "description": "The liquid-runoff average law, from the SOURCE FORMULA (F90:128-129): over [0, T_coupling] with constant bmlt = 0.5 m/yr and lateral_melt_rate = 0.1 m/yr, rofl = 917*0.6/3.1536e7 = 1.7446727549467272e-05 kg/m2/s at t = T_coupling.",
      "time_span": {
        "start": 0.0,
        "end": 31536000.0
      },
      "parameter_overrides": {
        "bmlt": 1.5854895991882293e-08,
        "lateral_melt_rate": 3.170979198376459e-09
      },
      "initial_conditions": {
        "S_rofl": 0.0
      },
      "assertions": [
        {
          "variable": "rofl",
          "time": 31536000.0,
          "expected": 1.7446727549467272e-05,
          "tolerance": {
            "rel": 1e-12
          }
        }
      ]
    },
    {
      "id": "export_flux_average_hflx",
      "description": "The heat-flux average law, from the SOURCE FORMULA (F90:138-139): over [0, T_coupling] with constant ucondflx = 20 W/m2 (positive down), hflx = -ucondflx = -20 W/m2 (positive up per the F90:135-136 comment; see metadata and bugs.md for the label contradiction - unpinned by the dump because ucondflx = 0 everywhere in this window).",
      "time_span": {
        "start": 0.0,
        "end": 31536000.0
      },
      "parameter_overrides": {
        "ucondflx": 20.0
      },
      "initial_conditions": {
        "S_hflx": 0.0
      },
      "assertions": [
        {
          "variable": "S_hflx",
          "time": 31536000.0,
          "expected": -630720000.0,
          "tolerance": {
            "rel": 1e-12
          }
        },
        {
          "variable": "hflx",
          "time": 31536000.0,
          "expected": -20.0,
          "tolerance": {
            "rel": 1e-12
          }
        }
      ]
    },
    {
      "id": "export_flux_average_combined",
      "description": "All three averages together, from the SOURCE FORMULA: over [0, T_coupling] with calving_rate = 1.5 m/yr, removal_rate = 0.25 m/yr, bmlt = 0.5 m/yr, lateral_melt_rate = 0.1 m/yr and ucondflx = 20 W/m2, the three storages evolve independently and the exports are rofi = 5.088628868594622e-05, rofl = 1.7446727549467272e-05 kg/m2/s and hflx = -20 W/m2 at t = T_coupling - the same values as the three single-source tests, confirming the additivity of the Fortran's sums (F90:104-129).",
      "time_span": {
        "start": 0.0,
        "end": 31536000.0
      },
      "parameter_overrides": {
        "calving_rate": 4.756468797564688e-08,
        "removal_rate": 7.927447995941146e-09,
        "bmlt": 1.5854895991882293e-08,
        "lateral_melt_rate": 3.170979198376459e-09,
        "ucondflx": 20.0
      },
      "initial_conditions": {
        "S_rofi": 0.0,
        "S_rofl": 0.0,
        "S_hflx": 0.0
      },
      "assertions": [
        {
          "variable": "rofi",
          "time": 31536000.0,
          "expected": 5.088628868594622e-05,
          "tolerance": {
            "rel": 1e-12
          }
        },
        {
          "variable": "rofl",
          "time": 31536000.0,
          "expected": 1.7446727549467272e-05,
          "tolerance": {
            "rel": 1e-12
          }
        },
        {
          "variable": "hflx",
          "time": 31536000.0,
          "expected": -20.0,
          "tolerance": {
            "rel": 1e-12
          }
        }
      ]
    }
  ]
}
```

</details>
