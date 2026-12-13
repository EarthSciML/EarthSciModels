---
title: "MosaicAstemRateAssembly"
slug: "mosaicastemrateassembly"
domains: ["aerosol"]
component_types: ["model"]
subdomains: ["mosaic"]
domain: "aerosol"
subdomain: "mosaic"
component_type: "model"
esm_version: "1.2.0"
esm_path: "components/aerosol/mosaic/astem_rate_assembly.esm"
description: "MOSAIC's gas-particle condensation rates assembled over a size distribution in every grid cell (WRF v4.8.0 chem/module_mosaic_therm.F, SUBROUTINE ASTEM: ASTEM_non_volatiles and ASTEM_semi_volatiles' dispatch on jaerosolstate, summed into the tendencies of the five condensing gases and of the matching aerosol ions in every bin). It is the right-hand side ASTEM integrates; ASTEM's integration (the analytical exponential of the non-volatile stage, the semi-implicit liquid update, the explicit solid update, the adaptive sub-step, the 1% equilibrium skips, the step cap) is solver and is not written here (CLAUDE.md: numerical solvers belong to EarthSciIntegrator)."
tags: ["aerosol", "mosaic", "model"]
---

## Description

MOSAIC's gas-particle condensation rates assembled over a size distribution in every grid cell (WRF v4.8.0 chem/module\_mosaic\_therm.F, SUBROUTINE ASTEM: ASTEM\_non\_volatiles and ASTEM\_semi\_volatiles' dispatch on jaerosolstate, summed into the tendencies of the five condensing gases and of the matching aerosol ions in every bin). It is the right-hand side ASTEM integrates; ASTEM's integration (the analytical exponential of the non-volatile stage, the semi-implicit liquid update, the explicit solid update, the adaptive sub-step, the 1% equilibrium skips, the step cap) is solver and is not written here (CLAUDE.md: numerical solvers belong to EarthSciIntegrator).

WHAT IS MOUNTED AROUND IT. This component holds the dispatch and the sums; the per-bin physics is mounted beside it by the coupling document and lifted pointwise (esm-spec 10.5): gas\_particle\_mass\_transfer.esm over lev x bin x gas gives kg and gas kg (this component lays its inputs on those axes: t\_bg ... gas\_bg), astem\_liquid\_surface\_equilibrium.esm, astem\_solid\_surface\_equilibrium.esm and astem\_mixed\_surface\_equilibrium.esm over lev x bin give each bin's HNO3, HCl and NH3 rates for a liquid, a solid and a mixed particle (the solid one read at mixed = route\_mix, so that a mixed bin's solid salts hold the pure solids' products) (this component slices their inputs: kg\_hno3 ..., kel\_hno3 ..., so4\_l ..., nh4no3\_s ..., gam\_hno3 ..., act\_nh4no3 ...), and mosaic\_gas\_equilibrium\_constants.esm over lev gives the cell's constants. Users: couplings/mosaic\_astem\_rates.esm (phase state and activities given) and couplings/mosaic\_column.esm (computed).

WHICH PHYSICS A BIN GETS is ASTEM\_semi\_volatiles' dispatch on jaerosolstate (state: 0 no aerosol, 1 all solid, 2 all liquid, 3 mixed): all solid -\> the solid surface; all liquid, or mixed without solid NH4NO3 or NH4Cl -\> the liquid surface (ASTEM\_flux\_wet; its CaCO3 case puts the acids into the solid, still the bin's total); mixed WITH solid NH4NO3 or NH4Cl -\> ASTEM\_flux\_mix (route\_mix; astem\_mixed\_surface\_equilibrium.esm: solid and liquid surfaces side by side; the chem\_opt = 170 column never reaches it, hand bins do). H2SO4 and MSA condense on every bin that holds aerosol, at gas kg (the dt -\> 0 limit of ASTEM\_non\_volatiles' exponential, shared over bins as kg/sum kg).

THE TENDENCIES. Each gas condenses into its own ion: H2SO4 -\> SO4, HNO3 -\> NO3, HCl -\> Cl, NH3 -\> NH4, MSA -\> MSA, one nmol for one nmol in MOSAIC's units (nmol per m3 of air), into the bin's TOTAL phase (aer(:,jtotal)); how the condensed amount divides between solid and liquid is the phase equilibrium's business (aerosol\_phase\_state.esm, mesa\_salt\_equilibrium.esm). daer\[lev, bin, gas\] is the rate into each bin of the ion gas g condenses into, dgas\[lev, gas\] = -sum over bins of it. CONSERVATION: gas plus particles is conserved species by species, balance = dgas + sum\_bins daer = 0, which is ASTEM's own invariant total\_species(iv) = gas(iv) + sum\_bins aer(iv, jtotal) in rate form.

NOT IN THE RATES. (a) The NH3 co-uptake of ASTEM\_non\_volatiles (each bin free of Na and Ca salts takes up min(2 delta\_SO4 + delta\_MSA, delta\_NH3\_max) of NH3 alongside the acid): it is an operator-split neutralisation of the finite non-volatile step whose dt -\> 0 limit, min(2 r\_SO4 + r\_MSA, kg\_NH3 g\_NH3), would ADD to the semi-volatile NH3 flux kg\_NH3 (g\_NH3 - surface) and so exceed the diffusion limit kg\_NH3 g\_NH3 that bounds NH3 transfer; the semi-volatile flux already neutralises the acid in the continuous system. (b) The 1e-14 gas threshold below which ASTEM\_non\_volatiles skips its step. (c) The N2O5 heterogeneous uptake in the same routine, off in this configuration (n2o5\_hetchem = 0). (d) The tiny absorptions and equilibrate\_acids of ASTEM\_flux\_wet and the instantaneous solid equilibrations of ASTEM\_flux\_dry (state edits, see the component descriptions): a consumer applies the rates to the state after them. (e) ASTEM\_flux\_wet's equilibrium test, which skips a liquid bin when EVERY gas's relative driving force is \<= 0.01 -- a signed test, so a bin from which every gas would evaporate is skipped too (FORTRAN\_BUGS.md B31): the rates here evaporate it.

AXES. lev (NLEV grid cells) and bin (NBIN size sections) lead every per-bin quantity; the cell's temperature, pressure, relative humidity and gases carry lev; gas is MOSAIC's ngas\_ioa (H2SO4, HNO3, HCl, NH3, MSA), ion the nine inorganic aerosol species (SO4, NO3, Cl, NH4, MSA, CO3, Na, Ca, OIN), el the NEL electrolytes in MOSAIC's order, salt the first NSALT. NLEV and NBIN default to 1 and are bound at the mount.

TESTS. None here: the assertions sit on the coupling documents that mount it with the per-bin physics (couplings/mosaic\_astem\_rates.esm, couplings/mosaic\_column.esm), since its rates are only defined once the surface equilibria are coupled in. Moved here from couplings/mosaic\_astem\_rates.esm on 2026-11-12, with the five per-ion rates and gas tendencies put on the gas axis.

## Parameters

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `t_k` | `K` | `290.0` | Cell temperature t\_k. |
| `p_atm` | `atm` | `0.9` | Cell pressure p\_atm. |
| `gas` | `nmol/m^3` | `0.0` | The five condensing gases gas(1:ngas\_ioa) on the gas axis: H2SO4, HNO3, HCl, NH3, MSA. |
| `relhum` | `1` | `0.5` | The cell's relative humidity as a fraction, relhumclm: the value update\_thermodynamic\_constants evaluates the cell's constants at (N118). Nothing in this assembly reads it; it is the cell input a coupling hands to mosaic\_gas\_equilibrium\_constants.esm for Kp\_nh4no3\_0 / Kp\_nh4cl\_0, beside t\_k. |
| `state` | `1` | `0.0` | jaerosolstate: 0 no aerosol, 1 all solid, 2 all liquid, 3 mixed. |
| `num` | `1/cm^3` | `0.0` | Number concentration num\_a. |
| `dp_wet` | `cm` | `1e-05` | Wet diameter dp\_wet\_a. |
| `kel` | `1` | `1.0` | Kelvin factors kel(iv, ibin). |
| `aer_s` | `nmol/m^3` | `0.0` | Solid-phase ions aer(ion, jsolid, ibin). |
| `aer_l` | `nmol/m^3` | `0.0` | Liquid-phase ions aer(ion, jliquid, ibin). |
| `elec_s` | `nmol/m^3` | `0.0` | Solid electrolytes electrolyte(:, jsolid, ibin). |
| `mc_h` | `mol/kg` | `0.0` | H+ molality mc(jc\_h) from compute\_activities. |
| `mc_nh4` | `mol/kg` | `0.0` | NH4+ molality mc(jc\_nh4). |
| `ma_no3` | `mol/kg` | `0.0` | NO3- molality ma(ja\_no3). |
| `ma_cl` | `mol/kg` | `0.0` | Cl- molality ma(ja\_cl). |
| `gam` | `1` | `1.0` | Electrolyte activity coefficients gam(:, ibin). |
| `gam_ratio` | `1` | `1.0` | gam\_ratio(ibin), the NH4+/H+ activity-coefficient ratio of the NH3 surface equilibrium. |
| `activity` | `1` | `0.0` | Electrolyte activities activity(:, ibin). |
| `kg` | `1/s` | `0.0` | Coupling target: the mass-transfer coefficient of every gas to every bin (gas\_particle\_mass\_transfer.esm, lifted over lev x bin x gas). |
| `cond_nv` | `nmol/(m^3*s)` | `0.0` | Coupling target: gas kg, the non-volatile rate (gas\_particle\_mass\_transfer.esm). |
| `cond_l_hno3` | `nmol/(m^3*s)` | `0.0` | Coupling target: the liquid surface's HNO3 rate (astem\_liquid\_surface\_equilibrium.esm, lifted over lev x bin). |
| `cond_l_hcl` | `nmol/(m^3*s)` | `0.0` | Coupling target: the liquid surface's HCL rate (astem\_liquid\_surface\_equilibrium.esm, lifted over lev x bin). |
| `cond_l_nh3` | `nmol/(m^3*s)` | `0.0` | Coupling target: the liquid surface's NH3 rate (astem\_liquid\_surface\_equilibrium.esm, lifted over lev x bin). |
| `cond_s_hno3` | `nmol/(m^3*s)` | `0.0` | Coupling target: the solid surface's HNO3 rate (astem\_solid\_surface\_equilibrium.esm, lifted over lev x bin). |
| `cond_s_hcl` | `nmol/(m^3*s)` | `0.0` | Coupling target: the solid surface's HCL rate (astem\_solid\_surface\_equilibrium.esm, lifted over lev x bin). |
| `cond_s_nh3` | `nmol/(m^3*s)` | `0.0` | Coupling target: the solid surface's NH3 rate (astem\_solid\_surface\_equilibrium.esm, lifted over lev x bin). |
| `cond_m_hno3` | `nmol/(m^3*s)` | `0.0` | Coupling target: the mixed surface's HNO3 rate (astem\_mixed\_surface\_equilibrium.esm, lifted over lev x bin), solid plus liquid. |
| `cond_m_hcl` | `nmol/(m^3*s)` | `0.0` | Coupling target: the mixed surface's HCL rate (astem\_mixed\_surface\_equilibrium.esm, lifted over lev x bin), solid plus liquid. |
| `cond_m_nh3` | `nmol/(m^3*s)` | `0.0` | Coupling target: the mixed surface's NH3 rate (astem\_mixed\_surface\_equilibrium.esm, lifted over lev x bin), solid plus liquid. |

## Observed

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `mw` | `g/mol` |  | Their molecular weights (aerosolmtc's table). |
| `vm` | `cm^3/mol` |  | Their Fuller molar volumes. |
| `accom` | `1` |  | Accommodation coefficient, the same for every gas. |
| `t_bg` | `K` |  | t\_k on lev x bin x gas, the axes Mtc is lifted over. |
| `p_bg` | `atm` |  | p\_atm on lev x bin x gas. |
| `dp_bg` | `cm` |  | dp\_wet on lev x bin x gas. |
| `num_bg` | `1/cm^3` |  | num on lev x bin x gas. |
| `mw_bg` | `g/mol` |  | mw on lev x bin x gas. |
| `vm_bg` | `cm^3/mol` |  | vm on lev x bin x gas. |
| `gas_bg` | `nmol/m^3` |  | The cell's gases on lev x bin x gas. |
| `gas_hno3` | `nmol/m^3` |  | Gas-phase HNO3 of the cell. |
| `gas_hcl` | `nmol/m^3` |  | Gas-phase HCL of the cell. |
| `gas_nh3` | `nmol/m^3` |  | Gas-phase NH3 of the cell. |
| `kg_hno3` | `1/s` |  | kg of HNO3. |
| `kg_hcl` | `1/s` |  | kg of HCL. |
| `kg_nh3` | `1/s` |  | kg of NH3. |
| `kel_hno3` | `1` |  | Kelvin factor of HNO3. |
| `kel_hcl` | `1` |  | Kelvin factor of HCL. |
| `kel_nh3` | `1` |  | Kelvin factor of NH3. |
| `so4_l` | `nmol/m^3` |  | Liquid SO4. |
| `msa_l` | `nmol/m^3` |  | Liquid MSA. |
| `nh4_l` | `nmol/m^3` |  | Liquid NH4. |
| `na_l` | `nmol/m^3` |  | Liquid Na. |
| `ca_l` | `nmol/m^3` |  | Liquid Ca. |
| `so4_s` | `nmol/m^3` |  | Solid SO4. |
| `msa_s` | `nmol/m^3` |  | Solid MSA. |
| `nh4_s` | `nmol/m^3` |  | Solid NH4. |
| `na_s` | `nmol/m^3` |  | Solid Na. |
| `ca_s` | `nmol/m^3` |  | Solid Ca. |
| `cl_s` | `nmol/m^3` |  | Solid Cl. |
| `nh4no3_s` | `nmol/m^3` |  | Solid NH4NO3. |
| `nh4cl_s` | `nmol/m^3` |  | Solid NH4Cl. |
| `nacl_s` | `nmol/m^3` |  | Solid NaCl. |
| `cacl2_s` | `nmol/m^3` |  | Solid CaCl2. |
| `caco3_s` | `nmol/m^3` |  | Solid CaCO3. |
| `salt_s` | `nmol/m^3` |  | Total solid soluble salt, the sum of the first NSALT solid electrolytes. |
| `gam_hno3` | `1` |  | Activity coefficient of HNO3 in solution. |
| `gam_hcl` | `1` |  | Activity coefficient of HCl in solution. |
| `act_nh4no3` | `1` |  | Activity of NH4NO3 in solution. |
| `act_nh4cl` | `1` |  | Activity of NH4Cl in solution. |
| `has_aer` | `1` |  | 1 where the bin holds aerosol (state \> 0). |
| `route_mix` | `1` |  | 1 for a mixed bin holding solid NH4NO3 or NH4Cl: ASTEM\_flux\_mix, the mixed surface. |
| `route_solid` | `1` |  | 1 for an all-solid bin: the solid surface. |
| `route_liquid` | `1` |  | 1 for an all-liquid bin, or a mixed bin without solid NH4NO3 or NH4Cl: the liquid surface. |
| `cond_s` | `nmol/(m^3*s)` |  | The solid surface's semi-volatile rates on the gas axis (zero for H2SO4 and MSA, which the surface equilibria do not treat). |
| `cond_l` | `nmol/(m^3*s)` |  | The liquid surface's semi-volatile rates on the gas axis (zero for H2SO4 and MSA). |
| `cond_m` | `nmol/(m^3*s)` |  | The mixed surface's semi-volatile rates on the gas axis (zero for H2SO4 and MSA). |
| `daer` | `nmol/(m^3*s)` |  | Rate into each bin of the ion each gas condenses into (H2SO4 -\> SO4, HNO3 -\> NO3, HCl -\> Cl, NH3 -\> NH4, MSA -\> MSA, one nmol for one nmol), into the bin's total phase: gas kg for the non-volatile H2SO4 and MSA in every bin holding aerosol; for HNO3, HCl and NH3 the solid surface's rate in an all-solid bin, the liquid surface's in an all-liquid bin or a mixed bin without solid NH4NO3/NH4Cl, the mixed surface's in a mixed bin with them (route\_mix: ASTEM\_flux\_mix), and zero in a bin without aerosol. |
| `dgas` | `nmol/(m^3*s)` |  | Tendency of each condensing gas: minus the sum over bins of daer. |
| `balance` | `nmol/(m^3*s)` |  | dgas + the sum over bins of daer, species by species: zero (ASTEM's invariant gas + sum\_bins aer(jtotal) in rate form). |

## Observed expressions

$$
mw = \mathrm{makearray}\left(\right)
$$
_Their molecular weights (aerosolmtc's table)._

$$
vm = \mathrm{makearray}\left(\right)
$$
_Their Fuller molar volumes._

$$
accom = par.accom
$$
_Accommodation coefficient, the same for every gas._

$$
t_{bg} = \mathrm{faq}\left(\right)
$$
_t\_k on lev x bin x gas, the axes Mtc is lifted over._

$$
p_{bg} = \mathrm{faq}\left(\right)
$$
_p\_atm on lev x bin x gas._

$$
dp_{bg} = \mathrm{faq}\left(\right)
$$
_dp\_wet on lev x bin x gas._

$$
num_{bg} = \mathrm{faq}\left(\right)
$$
_num on lev x bin x gas._

$$
mw_{bg} = \mathrm{faq}\left(\right)
$$
_mw on lev x bin x gas._

$$
vm_{bg} = \mathrm{faq}\left(\right)
$$
_vm on lev x bin x gas._

$$
gas_{bg} = \mathrm{faq}\left(\right)
$$
_The cell's gases on lev x bin x gas._

$$
gas_{hno3} = \mathrm{faq}\left(\right)
$$
_Gas-phase HNO3 of the cell._

$$
gas_{hcl} = \mathrm{faq}\left(\right)
$$
_Gas-phase HCL of the cell._

$$
gas_{nh3} = \mathrm{faq}\left(\right)
$$
_Gas-phase NH3 of the cell._

$$
kg_{hno3} = \mathrm{faq}\left(\right)
$$
_kg of HNO3._

$$
kg_{hcl} = \mathrm{faq}\left(\right)
$$
_kg of HCL._

$$
kg_{nh3} = \mathrm{faq}\left(\right)
$$
_kg of NH3._

$$
kel_{hno3} = \mathrm{faq}\left(\right)
$$
_Kelvin factor of HNO3._

$$
kel_{hcl} = \mathrm{faq}\left(\right)
$$
_Kelvin factor of HCL._

$$
kel_{nh3} = \mathrm{faq}\left(\right)
$$
_Kelvin factor of NH3._

$$
so4_{l} = \mathrm{faq}\left(\right)
$$
_Liquid SO4._

$$
msa_{l} = \mathrm{faq}\left(\right)
$$
_Liquid MSA._

$$
nh4_{l} = \mathrm{faq}\left(\right)
$$
_Liquid NH4._

$$
na_{l} = \mathrm{faq}\left(\right)
$$
_Liquid Na._

$$
ca_{l} = \mathrm{faq}\left(\right)
$$
_Liquid Ca._

$$
so4_{s} = \mathrm{faq}\left(\right)
$$
_Solid SO4._

$$
msa_{s} = \mathrm{faq}\left(\right)
$$
_Solid MSA._

$$
nh4_{s} = \mathrm{faq}\left(\right)
$$
_Solid NH4._

$$
na_{s} = \mathrm{faq}\left(\right)
$$
_Solid Na._

$$
ca_{s} = \mathrm{faq}\left(\right)
$$
_Solid Ca._

$$
cl_{s} = \mathrm{faq}\left(\right)
$$
_Solid Cl._

$$
nh4no3_{s} = \mathrm{faq}\left(\right)
$$
_Solid NH4NO3._

$$
nh4cl_{s} = \mathrm{faq}\left(\right)
$$
_Solid NH4Cl._

$$
nacl_{s} = \mathrm{faq}\left(\right)
$$
_Solid NaCl._

$$
cacl2_{s} = \mathrm{faq}\left(\right)
$$
_Solid CaCl2._

$$
caco3_{s} = \mathrm{faq}\left(\right)
$$
_Solid CaCO3._

$$
salt_{s} = \mathrm{faq}\left(\right)
$$
_Total solid soluble salt, the sum of the first NSALT solid electrolytes._

$$
gam_{hno3} = \mathrm{faq}\left(\right)
$$
_Activity coefficient of HNO3 in solution._

$$
gam_{hcl} = \mathrm{faq}\left(\right)
$$
_Activity coefficient of HCl in solution._

$$
act_{nh4no3} = \mathrm{faq}\left(\right)
$$
_Activity of NH4NO3 in solution._

$$
act_{nh4cl} = \mathrm{faq}\left(\right)
$$
_Activity of NH4Cl in solution._

$$
has_{aer} = \mathrm{ifelse}\left(\mathrm{>}\left(state, 0.0\right), 1.0, 0.0\right)
$$
_1 where the bin holds aerosol (state \> 0)._

$$
route_{mix} = \mathrm{ifelse}\left(\mathrm{and}\left(state = 3.0, \mathrm{>}\left(nh4no3_{s} + nh4cl_{s}, 0.0\right)\right), 1.0, 0.0\right)
$$
_1 for a mixed bin holding solid NH4NO3 or NH4Cl: ASTEM\_flux\_mix, the mixed surface._

$$
route_{solid} = \mathrm{ifelse}\left(state = 1.0, 1.0, 0.0\right)
$$
_1 for an all-solid bin: the solid surface._

$$
route_{liquid} = \mathrm{ifelse}\left(\mathrm{or}\left(state = 2.0, \mathrm{and}\left(state = 3.0, route_{mix} = 0.0\right)\right), 1.0, 0.0\right)
$$
_1 for an all-liquid bin, or a mixed bin without solid NH4NO3 or NH4Cl: the liquid surface._

$$
cond_{s} = \mathrm{faq}\left(\right)
$$
_The solid surface's semi-volatile rates on the gas axis (zero for H2SO4 and MSA, which the surface equilibria do not treat)._

$$
cond_{l} = \mathrm{faq}\left(\right)
$$
_The liquid surface's semi-volatile rates on the gas axis (zero for H2SO4 and MSA)._

$$
cond_{m} = \mathrm{faq}\left(\right)
$$
_The mixed surface's semi-volatile rates on the gas axis (zero for H2SO4 and MSA)._

$$
daer = \mathrm{faq}\left(\right)
$$
_Rate into each bin of the ion each gas condenses into (H2SO4 -\> SO4, HNO3 -\> NO3, HCl -\> Cl, NH3 -\> NH4, MSA -\> MSA, one nmol for one nmol), into the bin's total phase: gas kg for the non-volatile H2SO4 and MSA in every bin holding aerosol; for HNO3, HCl and NH3 the solid surface's rate in an all-solid bin, the liquid surface's in an all-liquid bin or a mixed bin without solid NH4NO3/NH4Cl, the mixed surface's in a mixed bin with them (route\_mix: ASTEM\_flux\_mix), and zero in a bin without aerosol._

$$
dgas = \mathrm{faq}\left(\right)
$$
_Tendency of each condensing gas: minus the sum over bins of daer._

$$
balance = \mathrm{faq}\left(\right)
$$
_dgas + the sum over bins of daer, species by species: zero (ASTEM's invariant gas + sum\_bins aer(jtotal) in rate form)._

## Raw .esm

<details><summary>Raw .esm JSON (this component)</summary>

```json
{
  "subsystems": {
    "par": {
      "ref": "./mosaic_mass_transfer_parameters.esm"
    }
  },
  "variables": {
    "t_k": {
      "type": "parameter",
      "units": "K",
      "shape": [
        "lev"
      ],
      "default": 290.0,
      "description": "Cell temperature t_k."
    },
    "p_atm": {
      "type": "parameter",
      "units": "atm",
      "shape": [
        "lev"
      ],
      "default": 0.9,
      "description": "Cell pressure p_atm."
    },
    "gas": {
      "type": "parameter",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "gas"
      ],
      "default": 0.0,
      "description": "The five condensing gases gas(1:ngas_ioa) on the gas axis: H2SO4, HNO3, HCl, NH3, MSA."
    },
    "relhum": {
      "type": "parameter",
      "units": "1",
      "shape": [
        "lev"
      ],
      "default": 0.5,
      "description": "The cell's relative humidity as a fraction, relhumclm: the value update_thermodynamic_constants evaluates the cell's constants at (N118). Nothing in this assembly reads it; it is the cell input a coupling hands to mosaic_gas_equilibrium_constants.esm for Kp_nh4no3_0 / Kp_nh4cl_0, beside t_k."
    },
    "state": {
      "type": "parameter",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "jaerosolstate: 0 no aerosol, 1 all solid, 2 all liquid, 3 mixed."
    },
    "num": {
      "type": "parameter",
      "units": "1/cm^3",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "Number concentration num_a."
    },
    "dp_wet": {
      "type": "parameter",
      "units": "cm",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 1e-05,
      "description": "Wet diameter dp_wet_a."
    },
    "kel": {
      "type": "parameter",
      "units": "1",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "default": 1.0,
      "description": "Kelvin factors kel(iv, ibin)."
    },
    "aer_s": {
      "type": "parameter",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin",
        "ion"
      ],
      "default": 0.0,
      "description": "Solid-phase ions aer(ion, jsolid, ibin)."
    },
    "aer_l": {
      "type": "parameter",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin",
        "ion"
      ],
      "default": 0.0,
      "description": "Liquid-phase ions aer(ion, jliquid, ibin)."
    },
    "elec_s": {
      "type": "parameter",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin",
        "el"
      ],
      "default": 0.0,
      "description": "Solid electrolytes electrolyte(:, jsolid, ibin)."
    },
    "mc_h": {
      "type": "parameter",
      "units": "mol/kg",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "H+ molality mc(jc_h) from compute_activities."
    },
    "mc_nh4": {
      "type": "parameter",
      "units": "mol/kg",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "NH4+ molality mc(jc_nh4)."
    },
    "ma_no3": {
      "type": "parameter",
      "units": "mol/kg",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "NO3- molality ma(ja_no3)."
    },
    "ma_cl": {
      "type": "parameter",
      "units": "mol/kg",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "Cl- molality ma(ja_cl)."
    },
    "gam": {
      "type": "parameter",
      "units": "1",
      "shape": [
        "lev",
        "bin",
        "el"
      ],
      "default": 1.0,
      "description": "Electrolyte activity coefficients gam(:, ibin)."
    },
    "gam_ratio": {
      "type": "parameter",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 1.0,
      "description": "gam_ratio(ibin), the NH4+/H+ activity-coefficient ratio of the NH3 surface equilibrium."
    },
    "activity": {
      "type": "parameter",
      "units": "1",
      "shape": [
        "lev",
        "bin",
        "el"
      ],
      "default": 0.0,
      "description": "Electrolyte activities activity(:, ibin)."
    },
    "kg": {
      "type": "parameter",
      "units": "1/s",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "default": 0.0,
      "description": "Coupling target: the mass-transfer coefficient of every gas to every bin (gas_particle_mass_transfer.esm, lifted over lev x bin x gas)."
    },
    "cond_nv": {
      "type": "parameter",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "default": 0.0,
      "description": "Coupling target: gas kg, the non-volatile rate (gas_particle_mass_transfer.esm)."
    },
    "cond_l_hno3": {
      "type": "parameter",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "Coupling target: the liquid surface's HNO3 rate (astem_liquid_surface_equilibrium.esm, lifted over lev x bin)."
    },
    "cond_l_hcl": {
      "type": "parameter",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "Coupling target: the liquid surface's HCL rate (astem_liquid_surface_equilibrium.esm, lifted over lev x bin)."
    },
    "cond_l_nh3": {
      "type": "parameter",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "Coupling target: the liquid surface's NH3 rate (astem_liquid_surface_equilibrium.esm, lifted over lev x bin)."
    },
    "cond_s_hno3": {
      "type": "parameter",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "Coupling target: the solid surface's HNO3 rate (astem_solid_surface_equilibrium.esm, lifted over lev x bin)."
    },
    "cond_s_hcl": {
      "type": "parameter",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "Coupling target: the solid surface's HCL rate (astem_solid_surface_equilibrium.esm, lifted over lev x bin)."
    },
    "cond_s_nh3": {
      "type": "parameter",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "Coupling target: the solid surface's NH3 rate (astem_solid_surface_equilibrium.esm, lifted over lev x bin)."
    },
    "cond_m_hno3": {
      "type": "parameter",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "Coupling target: the mixed surface's HNO3 rate (astem_mixed_surface_equilibrium.esm, lifted over lev x bin), solid plus liquid."
    },
    "cond_m_hcl": {
      "type": "parameter",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "Coupling target: the mixed surface's HCL rate (astem_mixed_surface_equilibrium.esm, lifted over lev x bin), solid plus liquid."
    },
    "cond_m_nh3": {
      "type": "parameter",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin"
      ],
      "default": 0.0,
      "description": "Coupling target: the mixed surface's NH3 rate (astem_mixed_surface_equilibrium.esm, lifted over lev x bin), solid plus liquid."
    },
    "mw": {
      "type": "unknown",
      "units": "g/mol",
      "shape": [
        "gas"
      ],
      "description": "Their molecular weights (aerosolmtc's table)."
    },
    "vm": {
      "type": "unknown",
      "units": "cm^3/mol",
      "shape": [
        "gas"
      ],
      "description": "Their Fuller molar volumes."
    },
    "accom": {
      "type": "unknown",
      "units": "1",
      "description": "Accommodation coefficient, the same for every gas."
    },
    "t_bg": {
      "type": "unknown",
      "units": "K",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "description": "t_k on lev x bin x gas, the axes Mtc is lifted over."
    },
    "p_bg": {
      "type": "unknown",
      "units": "atm",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "description": "p_atm on lev x bin x gas."
    },
    "dp_bg": {
      "type": "unknown",
      "units": "cm",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "description": "dp_wet on lev x bin x gas."
    },
    "num_bg": {
      "type": "unknown",
      "units": "1/cm^3",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "description": "num on lev x bin x gas."
    },
    "mw_bg": {
      "type": "unknown",
      "units": "g/mol",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "description": "mw on lev x bin x gas."
    },
    "vm_bg": {
      "type": "unknown",
      "units": "cm^3/mol",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "description": "vm on lev x bin x gas."
    },
    "gas_bg": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "description": "The cell's gases on lev x bin x gas."
    },
    "gas_hno3": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev"
      ],
      "description": "Gas-phase HNO3 of the cell."
    },
    "gas_hcl": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev"
      ],
      "description": "Gas-phase HCL of the cell."
    },
    "gas_nh3": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev"
      ],
      "description": "Gas-phase NH3 of the cell."
    },
    "kg_hno3": {
      "type": "unknown",
      "units": "1/s",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "kg of HNO3."
    },
    "kg_hcl": {
      "type": "unknown",
      "units": "1/s",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "kg of HCL."
    },
    "kg_nh3": {
      "type": "unknown",
      "units": "1/s",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "kg of NH3."
    },
    "kel_hno3": {
      "type": "unknown",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Kelvin factor of HNO3."
    },
    "kel_hcl": {
      "type": "unknown",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Kelvin factor of HCL."
    },
    "kel_nh3": {
      "type": "unknown",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Kelvin factor of NH3."
    },
    "so4_l": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Liquid SO4."
    },
    "msa_l": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Liquid MSA."
    },
    "nh4_l": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Liquid NH4."
    },
    "na_l": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Liquid Na."
    },
    "ca_l": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Liquid Ca."
    },
    "so4_s": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Solid SO4."
    },
    "msa_s": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Solid MSA."
    },
    "nh4_s": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Solid NH4."
    },
    "na_s": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Solid Na."
    },
    "ca_s": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Solid Ca."
    },
    "cl_s": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Solid Cl."
    },
    "nh4no3_s": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Solid NH4NO3."
    },
    "nh4cl_s": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Solid NH4Cl."
    },
    "nacl_s": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Solid NaCl."
    },
    "cacl2_s": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Solid CaCl2."
    },
    "caco3_s": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Solid CaCO3."
    },
    "salt_s": {
      "type": "unknown",
      "units": "nmol/m^3",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Total solid soluble salt, the sum of the first NSALT solid electrolytes."
    },
    "gam_hno3": {
      "type": "unknown",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Activity coefficient of HNO3 in solution."
    },
    "gam_hcl": {
      "type": "unknown",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Activity coefficient of HCl in solution."
    },
    "act_nh4no3": {
      "type": "unknown",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Activity of NH4NO3 in solution."
    },
    "act_nh4cl": {
      "type": "unknown",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "Activity of NH4Cl in solution."
    },
    "has_aer": {
      "type": "unknown",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "1 where the bin holds aerosol (state > 0)."
    },
    "route_mix": {
      "type": "unknown",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "1 for a mixed bin holding solid NH4NO3 or NH4Cl: ASTEM_flux_mix, the mixed surface."
    },
    "route_solid": {
      "type": "unknown",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "1 for an all-solid bin: the solid surface."
    },
    "route_liquid": {
      "type": "unknown",
      "units": "1",
      "shape": [
        "lev",
        "bin"
      ],
      "description": "1 for an all-liquid bin, or a mixed bin without solid NH4NO3 or NH4Cl: the liquid surface."
    },
    "cond_s": {
      "type": "unknown",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "description": "The solid surface's semi-volatile rates on the gas axis (zero for H2SO4 and MSA, which the surface equilibria do not treat)."
    },
    "cond_l": {
      "type": "unknown",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "description": "The liquid surface's semi-volatile rates on the gas axis (zero for H2SO4 and MSA)."
    },
    "cond_m": {
      "type": "unknown",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "description": "The mixed surface's semi-volatile rates on the gas axis (zero for H2SO4 and MSA)."
    },
    "daer": {
      "type": "unknown",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "bin",
        "gas"
      ],
      "description": "Rate into each bin of the ion each gas condenses into (H2SO4 -> SO4, HNO3 -> NO3, HCl -> Cl, NH3 -> NH4, MSA -> MSA, one nmol for one nmol), into the bin's total phase: gas kg for the non-volatile H2SO4 and MSA in every bin holding aerosol; for HNO3, HCl and NH3 the solid surface's rate in an all-solid bin, the liquid surface's in an all-liquid bin or a mixed bin without solid NH4NO3/NH4Cl, the mixed surface's in a mixed bin with them (route_mix: ASTEM_flux_mix), and zero in a bin without aerosol."
    },
    "dgas": {
      "type": "unknown",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "gas"
      ],
      "description": "Tendency of each condensing gas: minus the sum over bins of daer."
    },
    "balance": {
      "type": "unknown",
      "units": "nmol/(m^3*s)",
      "shape": [
        "lev",
        "gas"
      ],
      "description": "dgas + the sum over bins of daer, species by species: zero (ASTEM's invariant gas + sum_bins aer(jtotal) in rate form)."
    }
  },
  "equations": [
    {
      "lhs": "mw",
      "rhs": {
        "op": "makearray",
        "args": [],
        "regions": [
          [
            [
              1,
              1
            ]
          ],
          [
            [
              2,
              2
            ]
          ],
          [
            [
              3,
              3
            ]
          ],
          [
            [
              4,
              4
            ]
          ],
          [
            [
              5,
              5
            ]
          ]
        ],
        "values": [
          "par.mw_h2so4",
          "par.mw_hno3",
          "par.mw_hcl",
          "par.mw_nh3",
          "par.mw_msa"
        ]
      }
    },
    {
      "lhs": "vm",
      "rhs": {
        "op": "makearray",
        "args": [],
        "regions": [
          [
            [
              1,
              1
            ]
          ],
          [
            [
              2,
              2
            ]
          ],
          [
            [
              3,
              3
            ]
          ],
          [
            [
              4,
              4
            ]
          ],
          [
            [
              5,
              5
            ]
          ]
        ],
        "values": [
          "par.vm_h2so4",
          "par.vm_hno3",
          "par.vm_hcl",
          "par.vm_nh3",
          "par.vm_msa"
        ]
      }
    },
    {
      "lhs": "accom",
      "rhs": "par.accom"
    },
    {
      "lhs": "t_bg",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          },
          "g": {
            "from": "gas"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "t_k",
            "k"
          ]
        }
      }
    },
    {
      "lhs": "p_bg",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          },
          "g": {
            "from": "gas"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "p_atm",
            "k"
          ]
        }
      }
    },
    {
      "lhs": "dp_bg",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          },
          "g": {
            "from": "gas"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "dp_wet",
            "k",
            "b"
          ]
        }
      }
    },
    {
      "lhs": "num_bg",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          },
          "g": {
            "from": "gas"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "num",
            "k",
            "b"
          ]
        }
      }
    },
    {
      "lhs": "mw_bg",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          },
          "g": {
            "from": "gas"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "mw",
            "g"
          ]
        }
      }
    },
    {
      "lhs": "vm_bg",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          },
          "g": {
            "from": "gas"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "vm",
            "g"
          ]
        }
      }
    },
    {
      "lhs": "gas_bg",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          },
          "g": {
            "from": "gas"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "gas",
            "k",
            "g"
          ]
        }
      }
    },
    {
      "lhs": "gas_hno3",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "gas",
            "k",
            2
          ]
        }
      }
    },
    {
      "lhs": "gas_hcl",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "gas",
            "k",
            3
          ]
        }
      }
    },
    {
      "lhs": "gas_nh3",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "gas",
            "k",
            4
          ]
        }
      }
    },
    {
      "lhs": "kg_hno3",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "kg",
            "k",
            "b",
            2
          ]
        }
      }
    },
    {
      "lhs": "kg_hcl",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "kg",
            "k",
            "b",
            3
          ]
        }
      }
    },
    {
      "lhs": "kg_nh3",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "kg",
            "k",
            "b",
            4
          ]
        }
      }
    },
    {
      "lhs": "kel_hno3",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "kel",
            "k",
            "b",
            2
          ]
        }
      }
    },
    {
      "lhs": "kel_hcl",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "kel",
            "k",
            "b",
            3
          ]
        }
      }
    },
    {
      "lhs": "kel_nh3",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "kel",
            "k",
            "b",
            4
          ]
        }
      }
    },
    {
      "lhs": "so4_l",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aer_l",
            "k",
            "b",
            1
          ]
        }
      }
    },
    {
      "lhs": "msa_l",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aer_l",
            "k",
            "b",
            5
          ]
        }
      }
    },
    {
      "lhs": "nh4_l",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aer_l",
            "k",
            "b",
            4
          ]
        }
      }
    },
    {
      "lhs": "na_l",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aer_l",
            "k",
            "b",
            7
          ]
        }
      }
    },
    {
      "lhs": "ca_l",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aer_l",
            "k",
            "b",
            8
          ]
        }
      }
    },
    {
      "lhs": "so4_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aer_s",
            "k",
            "b",
            1
          ]
        }
      }
    },
    {
      "lhs": "msa_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aer_s",
            "k",
            "b",
            5
          ]
        }
      }
    },
    {
      "lhs": "nh4_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aer_s",
            "k",
            "b",
            4
          ]
        }
      }
    },
    {
      "lhs": "na_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aer_s",
            "k",
            "b",
            7
          ]
        }
      }
    },
    {
      "lhs": "ca_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aer_s",
            "k",
            "b",
            8
          ]
        }
      }
    },
    {
      "lhs": "cl_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "aer_s",
            "k",
            "b",
            3
          ]
        }
      }
    },
    {
      "lhs": "nh4no3_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "elec_s",
            "k",
            "b",
            5
          ]
        }
      }
    },
    {
      "lhs": "nh4cl_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "elec_s",
            "k",
            "b",
            6
          ]
        }
      }
    },
    {
      "lhs": "nacl_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "elec_s",
            "k",
            "b",
            12
          ]
        }
      }
    },
    {
      "lhs": "cacl2_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "elec_s",
            "k",
            "b",
            14
          ]
        }
      }
    },
    {
      "lhs": "caco3_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "elec_s",
            "k",
            "b",
            22
          ]
        }
      }
    },
    {
      "lhs": "salt_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          },
          "s": {
            "from": "salt"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "elec_s",
            "k",
            "b",
            "s"
          ]
        },
        "reduce": "+"
      }
    },
    {
      "lhs": "gam_hno3",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "gam",
            "k",
            "b",
            18
          ]
        }
      }
    },
    {
      "lhs": "gam_hcl",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "gam",
            "k",
            "b",
            19
          ]
        }
      }
    },
    {
      "lhs": "act_nh4no3",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "activity",
            "k",
            "b",
            5
          ]
        }
      }
    },
    {
      "lhs": "act_nh4cl",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            "activity",
            "k",
            "b",
            6
          ]
        }
      }
    },
    {
      "lhs": "has_aer",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">",
            "args": [
              "state",
              0.0
            ]
          },
          1.0,
          0.0
        ]
      }
    },
    {
      "lhs": "route_mix",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": "and",
            "args": [
              {
                "op": "==",
                "args": [
                  "state",
                  3.0
                ]
              },
              {
                "op": ">",
                "args": [
                  {
                    "op": "+",
                    "args": [
                      "nh4no3_s",
                      "nh4cl_s"
                    ]
                  },
                  0.0
                ]
              }
            ]
          },
          1.0,
          0.0
        ]
      }
    },
    {
      "lhs": "route_solid",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": "==",
            "args": [
              "state",
              1.0
            ]
          },
          1.0,
          0.0
        ]
      }
    },
    {
      "lhs": "route_liquid",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": "or",
            "args": [
              {
                "op": "==",
                "args": [
                  "state",
                  2.0
                ]
              },
              {
                "op": "and",
                "args": [
                  {
                    "op": "==",
                    "args": [
                      "state",
                      3.0
                    ]
                  },
                  {
                    "op": "==",
                    "args": [
                      "route_mix",
                      0.0
                    ]
                  }
                ]
              }
            ]
          },
          1.0,
          0.0
        ]
      }
    },
    {
      "lhs": "cond_s",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          },
          "g": {
            "from": "gas"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            {
              "op": "makearray",
              "args": [],
              "regions": [
                [
                  [
                    1,
                    1
                  ]
                ],
                [
                  [
                    2,
                    2
                  ]
                ],
                [
                  [
                    3,
                    3
                  ]
                ],
                [
                  [
                    4,
                    4
                  ]
                ],
                [
                  [
                    5,
                    5
                  ]
                ]
              ],
              "values": [
                0.0,
                {
                  "op": "index",
                  "args": [
                    "cond_s_hno3",
                    "k",
                    "b"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "cond_s_hcl",
                    "k",
                    "b"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "cond_s_nh3",
                    "k",
                    "b"
                  ]
                },
                0.0
              ]
            },
            "g"
          ]
        }
      }
    },
    {
      "lhs": "cond_l",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          },
          "g": {
            "from": "gas"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            {
              "op": "makearray",
              "args": [],
              "regions": [
                [
                  [
                    1,
                    1
                  ]
                ],
                [
                  [
                    2,
                    2
                  ]
                ],
                [
                  [
                    3,
                    3
                  ]
                ],
                [
                  [
                    4,
                    4
                  ]
                ],
                [
                  [
                    5,
                    5
                  ]
                ]
              ],
              "values": [
                0.0,
                {
                  "op": "index",
                  "args": [
                    "cond_l_hno3",
                    "k",
                    "b"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "cond_l_hcl",
                    "k",
                    "b"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "cond_l_nh3",
                    "k",
                    "b"
                  ]
                },
                0.0
              ]
            },
            "g"
          ]
        }
      }
    },
    {
      "lhs": "cond_m",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          },
          "g": {
            "from": "gas"
          }
        },
        "expr": {
          "op": "index",
          "args": [
            {
              "op": "makearray",
              "args": [],
              "regions": [
                [
                  [
                    1,
                    1
                  ]
                ],
                [
                  [
                    2,
                    2
                  ]
                ],
                [
                  [
                    3,
                    3
                  ]
                ],
                [
                  [
                    4,
                    4
                  ]
                ],
                [
                  [
                    5,
                    5
                  ]
                ]
              ],
              "values": [
                0.0,
                {
                  "op": "index",
                  "args": [
                    "cond_m_hno3",
                    "k",
                    "b"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "cond_m_hcl",
                    "k",
                    "b"
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "cond_m_nh3",
                    "k",
                    "b"
                  ]
                },
                0.0
              ]
            },
            "g"
          ]
        }
      }
    },
    {
      "lhs": "daer",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "b",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "b": {
            "from": "bin"
          },
          "g": {
            "from": "gas"
          }
        },
        "expr": {
          "op": "ifelse",
          "args": [
            {
              "op": "or",
              "args": [
                {
                  "op": "==",
                  "args": [
                    "g",
                    1
                  ]
                },
                {
                  "op": "==",
                  "args": [
                    "g",
                    5
                  ]
                }
              ]
            },
            {
              "op": "ifelse",
              "args": [
                {
                  "op": "==",
                  "args": [
                    {
                      "op": "index",
                      "args": [
                        "has_aer",
                        "k",
                        "b"
                      ]
                    },
                    1.0
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "cond_nv",
                    "k",
                    "b",
                    "g"
                  ]
                },
                0.0
              ]
            },
            {
              "op": "ifelse",
              "args": [
                {
                  "op": "==",
                  "args": [
                    {
                      "op": "index",
                      "args": [
                        "route_solid",
                        "k",
                        "b"
                      ]
                    },
                    1.0
                  ]
                },
                {
                  "op": "index",
                  "args": [
                    "cond_s",
                    "k",
                    "b",
                    "g"
                  ]
                },
                {
                  "op": "ifelse",
                  "args": [
                    {
                      "op": "==",
                      "args": [
                        {
                          "op": "index",
                          "args": [
                            "route_liquid",
                            "k",
                            "b"
                          ]
                        },
                        1.0
                      ]
                    },
                    {
                      "op": "index",
                      "args": [
                        "cond_l",
                        "k",
                        "b",
                        "g"
                      ]
                    },
                    {
                      "op": "ifelse",
                      "args": [
                        {
                          "op": "==",
                          "args": [
                            {
                              "op": "index",
                              "args": [
                                "route_mix",
                                "k",
                                "b"
                              ]
                            },
                            1.0
                          ]
                        },
                        {
                          "op": "index",
                          "args": [
                            "cond_m",
                            "k",
                            "b",
                            "g"
                          ]
                        },
                        0.0
                      ]
                    }
                  ]
                }
              ]
            }
          ]
        }
      }
    },
    {
      "lhs": "dgas",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "g": {
            "from": "gas"
          },
          "b": {
            "from": "bin"
          }
        },
        "expr": {
          "op": "neg",
          "args": [
            {
              "op": "index",
              "args": [
                "daer",
                "k",
                "b",
                "g"
              ]
            }
          ]
        },
        "reduce": "+"
      }
    },
    {
      "lhs": "balance",
      "rhs": {
        "op": "faq",
        "output_idx": [
          "k",
          "g"
        ],
        "args": [],
        "ranges": {
          "k": {
            "from": "lev"
          },
          "g": {
            "from": "gas"
          }
        },
        "expr": {
          "op": "+",
          "args": [
            {
              "op": "index",
              "args": [
                "dgas",
                "k",
                "g"
              ]
            },
            {
              "op": "faq",
              "output_idx": [],
              "args": [],
              "ranges": {
                "b": {
                  "from": "bin"
                }
              },
              "expr": {
                "op": "index",
                "args": [
                  "daer",
                  "k",
                  "b",
                  "g"
                ]
              },
              "reduce": "+"
            }
          ]
        }
      }
    }
  ]
}
```

</details>
