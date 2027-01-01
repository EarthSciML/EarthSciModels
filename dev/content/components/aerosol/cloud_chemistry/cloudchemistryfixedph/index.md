---
title: "CloudChemistryFixedpH"
slug: "cloudchemistryfixedph"
domains: ["aerosol"]
component_types: ["model"]
subdomains: ["cloud_chemistry"]
domain: "aerosol"
subdomain: "cloud_chemistry"
component_type: "model"
esm_version: "1.0.0"
esm_path: "components/aerosol/cloud_chemistry/cloud_chemistry_fixed_ph.esm"
reference: "Seinfeld, J. H., and Pandis, S. N. (2006). Atmospheric Chemistry and Physics: From Air Pollution to Climate Change, 2nd Edition, John Wiley & Sons, Chapter 7."
description: "Simplified cloud chemistry system with pH as an externally prescribed input parameter — Seinfeld & Pandis (2006), Ch. 7. Instead of computing pH from the electroneutrality condition (as in the full CloudChemistry model), this variant takes pH_input as an input and derives H_plus = C_ref × 10^(-pH_input). This is useful for sensitivity studies that vary pH, for cases where unmeasured ions affect pH, or for quick calculations that bypass the full equilibrium solve. The model composes seven aqueous-equilibrium subsystems (WaterEquilibrium, CO2Equilibria, SO2Equilibria, NH3Equilibria, HNO3Equilibria, H2O2Equilibria, O3Equilibria) and the SulfateFormation oxidation kinetics module (O3, H2O2, and Fe/Mn-synergism pathways). All equilibria use van't Hoff temperature dependence from Table 7.4. Migrated from Aerosol.jl@c8c640bb src/cloud_chemistry.jl:269."
tags: ["aerosol", "cloud_chemistry", "model", "aqueous_phase", "seinfeld_pandis_ch7", "pH_input", "fixed_pH", "sulfate_formation", "composed"]
---

## Description

Simplified cloud chemistry system with pH as an externally prescribed input parameter — Seinfeld & Pandis (2006), Ch. 7. Instead of computing pH from the electroneutrality condition (as in the full CloudChemistry model), this variant takes pH\_input as an input and derives H\_plus = C\_ref × 10^(-pH\_input). This is useful for sensitivity studies that vary pH, for cases where unmeasured ions affect pH, or for quick calculations that bypass the full equilibrium solve. The model composes seven aqueous-equilibrium subsystems (WaterEquilibrium, CO2Equilibria, SO2Equilibria, NH3Equilibria, HNO3Equilibria, H2O2Equilibria, O3Equilibria) and the SulfateFormation oxidation kinetics module (O3, H2O2, and Fe/Mn-synergism pathways). All equilibria use van't Hoff temperature dependence from Table 7.4. Migrated from Aerosol.jl@c8c640bb src/cloud\_chemistry.jl:269.

## Reference

Seinfeld, J. H., and Pandis, S. N. (2006). Atmospheric Chemistry and Physics: From Air Pollution to Climate Change, 2nd Edition, John Wiley & Sons, Chapter 7.

_source_ref: Aerosol.jl@c8c640bb636b22f2425460e9ed5cba50793bfee1:src/cloud_chemistry.jl:269

Upstream `CloudChemistryFixedpH` (default instance name `:CloudChemFixedpH`) is the simplified variant of CloudChemistry where pH is prescribed rather than solved from electroneutrality. It instantiates eight subsystems: water_eq (WaterEquilibrium), co2_eq (CO2Equilibria), so2_eq (SO2Equilibria), nh3_eq (NH3Equilibria), hno3_eq (HNO3Equilibria), h2o2_eq (H2O2Equilibria), o3_eq (O3Equilibria), and sulfate (SulfateFormation). The SulfateFormation subsystem itself contains five sub-subsystems (o3_ox, h2o2_ox, fe_ox, mn_ox, femn_ox). This ESM uses the ESS spec §4.7 subsystem-composed model pattern, nesting SulfateFormation's subsystems under the `sulfate` subsystem block.

Re-typing: upstream @variables with no governing parent equation (T, pH_input, p_CO2, p_SO2, p_NH3, p_HNO3, p_H2O2, p_O3, Fe_III, Mn_II) and @parameters (L, xi_SO2) migrate as top-level `parameter`s. The one top-level equation H_plus ~ C_ref * 10^(-pH_input) makes H_plus a `state`. In each subsystem, coupled inputs (T, H_plus, p_*) are re-typed from `parameter` to `state` because the parent coupling equations govern their values.

CO2/NH3/HNO3 equilibria are included as subsystems (co2_eq, nh3_eq, hno3_eq) and driven by T, H_plus, and their respective partial pressures, but none of their outputs is aliased to a top-level variable in CloudChemistryFixedpH — the upstream source code only connects those subsystems' T and H_plus inputs and their respective partial pressures, without aliasing outputs. Their variables are accessible via dotted-path references (e.g., `CloudChemistryFixedpH.co2_eq.HCO3_minus`).

The R_total sum uses femn_ox.R_FeMn (Eq. 7.102 which already includes Fe-only and Mn-only terms plus the synergistic term) and excludes the standalone fe_ox.R_Fe and mn_ox.R_Mn to avoid double-counting — matching the upstream comment in sulfate_formation.jl.

H2O2Equilibria and HNO3Equilibria have no standalone `.esm` files on main; their variables and equations are authored directly from the upstream Aerosol.jl @component source (aqueous_equilibria.jl).

Tolerance rationale (rel=1e-6): purely algebraic (no ODE integration), closed-form expressions including van't Hoff exp/log factors and polynomial rate laws. rel=1e-6 covers float64 roundoff with headroom, matching the SulfateFormation precedent._

## Parameters

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `R_gas` | `J/mol/K` | `8.31446` | Gas constant used in rate-conversion equations. Upstream CloudChemistryFixedpH @constants R\_gas = 8.31446 J/mol/K. |
| `C_ref` | `mol/m^3` | `1000.0` | Reference concentration (1 M = 1000 mol/m³). Used to derive H\_plus from pH\_input: H\_plus = C\_ref × 10^(-pH\_input). Upstream @constants. |
| `L` | `g/m^3` | `0.5` | Cloud liquid water content (g m⁻³). Default 0.5 g/m³, a representative stratocumulus value. Passes to the SulfateFormation subsystem for rate-conversion equations (Eqs. 7.75-7.78). Upstream @parameters (no upstream default). |
| `xi_SO2` | `1` | `1e-09` | Gas-phase SO2 mixing ratio (dimensionless mole fraction). Default 1.0e-9 (1 ppb). Used in the SulfateFormation %/hr rate conversion (Eq. 7.76) and SO2 lifetime (Eq. 7.78). Upstream @parameters. |
| `T` | `K` | `298.15` | Cloud/air temperature. Drives van't Hoff corrections in all eight subsystems. Default 298.15 K (25°C). Upstream @variables with no defining parent equation. |
| `pH_input` | `1` | `4.5` | Input pH value (dimensionless). The distinguishing feature of this model variant: pH is prescribed rather than calculated from electroneutrality. H\_plus = C\_ref × 10^(-pH\_input). Default 4.5, a typical moderately-acidic cloud droplet. Upstream @variables. |
| `p_CO2` | `Pa` | `38.5` | Partial pressure of CO2. Default 38.5 Pa ≈ 380 ppm in 1 atm. Drives CO2 dissolution in the co2\_eq subsystem. Upstream @variables. |
| `p_SO2` | `Pa` | `0.000101325` | Partial pressure of SO2. Default 1.01325e-4 Pa = 1 ppb in 1 atm. Drives SO2/S(IV) equilibria in the so2\_eq subsystem. Upstream @variables. |
| `p_NH3` | `Pa` | `0.000101325` | Partial pressure of NH3. Default 1.01325e-4 Pa = 1 ppb. Drives NH3 dissolution and NH4+ formation in the nh3\_eq subsystem. Upstream @variables. |
| `p_HNO3` | `Pa` | `0.000101325` | Partial pressure of HNO3. Default 1.01325e-4 Pa = 1 ppb. Drives HNO3 dissolution in the hno3\_eq subsystem. Upstream @variables. |
| `p_H2O2` | `Pa` | `0.000101325` | Partial pressure of H2O2. Default 1.01325e-4 Pa = 1 ppb. Drives H2O2 dissolution (very soluble) in the h2o2\_eq subsystem. Upstream @variables. |
| `p_O3` | `Pa` | `0.005066` | Partial pressure of O3. Default 5.066e-3 Pa ≈ 50 ppb. Drives O3 dissolution in the o3\_eq subsystem. Upstream @variables. |
| `Fe_III` | `mol/m^3` | `0.001` | Fe(III) concentration in the cloud droplet. Default 1.0e-3 mol/m³ (1 µM), representative of Fe-containing cloud water. Catalyst for S(IV) oxidation via the Fe/Mn synergism pathway. Upstream @variables. |
| `Mn_II` | `mol/m^3` | `0.001` | Mn(II) concentration in the cloud droplet. Default 1.0e-3 mol/m³ (1 µM), representative of Mn-containing cloud water. Catalyst for S(IV) oxidation via the Fe/Mn synergism pathway. Upstream @variables. |

## Observed

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `H_plus` | `mol/m^3` |  | Hydrogen ion concentration, derived from the input pH: H\_plus = C\_ref × 10^(-pH\_input). At pH 4.5: H\_plus = 0.0316 mol/m³. Couples all equilibrium subsystems. Upstream @variables. |
| `OH_minus` | `mol/m^3` |  | Hydroxide concentration, aliased from water\_eq.OH\_minus = K\_w(T) / H\_plus. Upstream @variables. |
| `SO2_aq` | `mol/m^3` |  | Aqueous SO2 (\[SO2·H2O\]) concentration, aliased from so2\_eq.SO2\_aq = H\_SO2(T) × p\_SO2. Coupled to the SulfateFormation subsystem. Upstream @variables. |
| `HSO3_minus` | `mol/m^3` |  | Bisulfite \[HSO3⁻\] concentration, aliased from so2\_eq.HSO3\_minus. Dominates the S(IV) system at typical cloud pH (3–5). Coupled to SulfateFormation. Upstream @variables. |
| `SO3_2minus` | `mol/m^3` |  | Sulfite \[SO3²⁻\] concentration, aliased from so2\_eq.SO3\_2minus. Very important for the O3 oxidation pathway due to the large k2 rate constant. Coupled to SulfateFormation. Upstream @variables. |
| `H2O2_aq` | `mol/m^3` |  | Aqueous H2O2 concentration, aliased from h2o2\_eq.H2O2\_aq = H\_H2O2(T) × p\_H2O2. H2O2 is highly soluble and this is typically large. Coupled to SulfateFormation. Upstream @variables. |
| `O3_aq` | `mol/m^3` |  | Aqueous O3 concentration, aliased from o3\_eq.O3\_aq = H\_O3(T) × p\_O3. O3 is sparingly soluble. Coupled to SulfateFormation. Upstream @variables. |
| `S_IV_total` | `mol/m^3` |  | Total S(IV) concentration (SO2\_aq + HSO3\_minus + SO3\_2minus), aliased from so2\_eq.S\_IV\_total. Used in Fe- and Mn-catalyzed oxidation pathways. Upstream @variables. |
| `R_total` | `mol/m^3/s` |  | Total S(IV) oxidation rate, aliased from sulfate.R\_total = o3\_ox.R\_O3 + h2o2\_ox.R\_H2O2 + femn\_ox.R\_FeMn. The sum uses the Fe/Mn-synergism rate (femn\_ox) which subsumes individual Fe and Mn contributions, avoiding double-counting. Upstream @variables. |
| `R_O3` | `mol/m^3/s` |  | S(IV) oxidation rate by O3, aliased from sulfate.o3\_ox.R\_O3. Eq. 7.79: R\_O3 = (k0·\[SO2·H2O\] + k1·\[HSO3⁻\] + k2·\[SO3²⁻\])·\[O3(aq)\]. Increases strongly with pH due to the large k2 for SO3²⁻. Upstream @variables. |
| `R_H2O2` | `mol/m^3/s` |  | S(IV) oxidation rate by H2O2, aliased from sulfate.h2o2\_ox.R\_H2O2. Eq. 7.84: R\_H2O2 = k·\[H⁺\]·\[H2O2\]·\[HSO3⁻\]/(1+K·\[H⁺\]). Relatively pH-independent, often the dominant pathway. Upstream @variables. |
| `R_FeMn` | `mol/m^3/s` |  | S(IV) oxidation rate via Fe/Mn synergism, aliased from sulfate.femn\_ox.R\_FeMn. Eq. 7.102: includes Fe-only, Mn-only, and synergistic (k\_FeMn=1e10 M⁻²s⁻¹) terms. Upstream @variables. |

## Observed expressions

$$
H_{plus} = C_{ref} \cdot 10^{\left(-1\right) \cdot pH_{input}}
$$
_Hydrogen ion concentration, derived from the input pH: H\_plus = C\_ref × 10^(-pH\_input). At pH 4.5: H\_plus = 0.0316 mol/m³. Couples all equilibrium subsystems. Upstream @variables._

$$
OH_{minus} = CloudChemistryFixedpH.water_{eq.OH\,minus}
$$
_Hydroxide concentration, aliased from water\_eq.OH\_minus = K\_w(T) / H\_plus. Upstream @variables._

$$
SO2_{aq} = CloudChemistryFixedpH.so2_{eq.SO2\,aq}
$$
_Aqueous SO2 (\[SO2·H2O\]) concentration, aliased from so2\_eq.SO2\_aq = H\_SO2(T) × p\_SO2. Coupled to the SulfateFormation subsystem. Upstream @variables._

$$
HSO3_{minus} = CloudChemistryFixedpH.so2_{eq.HSO3\,minus}
$$
_Bisulfite \[HSO3⁻\] concentration, aliased from so2\_eq.HSO3\_minus. Dominates the S(IV) system at typical cloud pH (3–5). Coupled to SulfateFormation. Upstream @variables._

$$
SO3_{2minus} = CloudChemistryFixedpH.so2_{eq.SO3\,2minus}
$$
_Sulfite \[SO3²⁻\] concentration, aliased from so2\_eq.SO3\_2minus. Very important for the O3 oxidation pathway due to the large k2 rate constant. Coupled to SulfateFormation. Upstream @variables._

$$
H2O2_{aq} = CloudChemistryFixedpH.h2o2_{eq.H2O2\,aq}
$$
_Aqueous H2O2 concentration, aliased from h2o2\_eq.H2O2\_aq = H\_H2O2(T) × p\_H2O2. H2O2 is highly soluble and this is typically large. Coupled to SulfateFormation. Upstream @variables._

$$
O3_{aq} = CloudChemistryFixedpH.o3_{eq.O3\,aq}
$$
_Aqueous O3 concentration, aliased from o3\_eq.O3\_aq = H\_O3(T) × p\_O3. O3 is sparingly soluble. Coupled to SulfateFormation. Upstream @variables._

$$
S_{IV\,total} = CloudChemistryFixedpH.so2_{eq.S\,IV\,total}
$$
_Total S(IV) concentration (SO2\_aq + HSO3\_minus + SO3\_2minus), aliased from so2\_eq.S\_IV\_total. Used in Fe- and Mn-catalyzed oxidation pathways. Upstream @variables._

$$
R_{total} = CloudChemistryFixedpH.sulfate.R_{total}
$$
_Total S(IV) oxidation rate, aliased from sulfate.R\_total = o3\_ox.R\_O3 + h2o2\_ox.R\_H2O2 + femn\_ox.R\_FeMn. The sum uses the Fe/Mn-synergism rate (femn\_ox) which subsumes individual Fe and Mn contributions, avoiding double-counting. Upstream @variables._

$$
R_{O3} = CloudChemistryFixedpH.sulfate.o3_{ox.R\,O3}
$$
_S(IV) oxidation rate by O3, aliased from sulfate.o3\_ox.R\_O3. Eq. 7.79: R\_O3 = (k0·\[SO2·H2O\] + k1·\[HSO3⁻\] + k2·\[SO3²⁻\])·\[O3(aq)\]. Increases strongly with pH due to the large k2 for SO3²⁻. Upstream @variables._

$$
R_{H2O2} = CloudChemistryFixedpH.sulfate.h2o2_{ox.R\,H2O2}
$$
_S(IV) oxidation rate by H2O2, aliased from sulfate.h2o2\_ox.R\_H2O2. Eq. 7.84: R\_H2O2 = k·\[H⁺\]·\[H2O2\]·\[HSO3⁻\]/(1+K·\[H⁺\]). Relatively pH-independent, often the dominant pathway. Upstream @variables._

$$
R_{FeMn} = CloudChemistryFixedpH.sulfate.femn_{ox.R\,FeMn}
$$
_S(IV) oxidation rate via Fe/Mn synergism, aliased from sulfate.femn\_ox.R\_FeMn. Eq. 7.102: includes Fe-only, Mn-only, and synergistic (k\_FeMn=1e10 M⁻²s⁻¹) terms. Upstream @variables._

## Equations

$$
CloudChemistryFixedpH.water_{eq.T} = T
$$

$$
CloudChemistryFixedpH.water_{eq.H\,plus} = H_{plus}
$$

$$
CloudChemistryFixedpH.co2_{eq.T} = T
$$

$$
CloudChemistryFixedpH.co2_{eq.H\,plus} = H_{plus}
$$

$$
CloudChemistryFixedpH.co2_{eq.p\,CO2} = p_{CO2}
$$

$$
CloudChemistryFixedpH.so2_{eq.T} = T
$$

$$
CloudChemistryFixedpH.so2_{eq.H\,plus} = H_{plus}
$$

$$
CloudChemistryFixedpH.so2_{eq.p\,SO2} = p_{SO2}
$$

$$
CloudChemistryFixedpH.nh3_{eq.T} = T
$$

$$
CloudChemistryFixedpH.nh3_{eq.H\,plus} = H_{plus}
$$

$$
CloudChemistryFixedpH.nh3_{eq.p\,NH3} = p_{NH3}
$$

$$
CloudChemistryFixedpH.hno3_{eq.T} = T
$$

$$
CloudChemistryFixedpH.hno3_{eq.H\,plus} = H_{plus}
$$

$$
CloudChemistryFixedpH.hno3_{eq.p\,HNO3} = p_{HNO3}
$$

$$
CloudChemistryFixedpH.h2o2_{eq.T} = T
$$

$$
CloudChemistryFixedpH.h2o2_{eq.H\,plus} = H_{plus}
$$

$$
CloudChemistryFixedpH.h2o2_{eq.p\,H2O2} = p_{H2O2}
$$

$$
CloudChemistryFixedpH.o3_{eq.T} = T
$$

$$
CloudChemistryFixedpH.o3_{eq.p\,O3} = p_{O3}
$$

$$
CloudChemistryFixedpH.sulfate.T = T
$$

$$
CloudChemistryFixedpH.sulfate.H_{plus} = H_{plus}
$$

$$
CloudChemistryFixedpH.sulfate.SO2_{aq} = SO2_{aq}
$$

$$
CloudChemistryFixedpH.sulfate.HSO3_{minus} = HSO3_{minus}
$$

$$
CloudChemistryFixedpH.sulfate.SO3_{2minus} = SO3_{2minus}
$$

$$
CloudChemistryFixedpH.sulfate.S_{IV\,total} = S_{IV\,total}
$$

$$
CloudChemistryFixedpH.sulfate.O3_{aq} = O3_{aq}
$$

$$
CloudChemistryFixedpH.sulfate.H2O2_{aq} = H2O2_{aq}
$$

$$
CloudChemistryFixedpH.sulfate.Fe_{III} = Fe_{III}
$$

$$
CloudChemistryFixedpH.sulfate.Mn_{II} = Mn_{II}
$$

$$
CloudChemistryFixedpH.sulfate.L = L
$$

$$
CloudChemistryFixedpH.sulfate.xi_{SO2} = xi_{SO2}
$$

## Raw .esm

<details><summary>Raw .esm JSON (this component)</summary>

```json
{
  "reference": {
    "citation": "Seinfeld, J. H., and Pandis, S. N. (2006). Atmospheric Chemistry and Physics: From Air Pollution to Climate Change, 2nd Edition, John Wiley & Sons, Chapter 7.",
    "notes": "source_ref: Aerosol.jl@c8c640bb636b22f2425460e9ed5cba50793bfee1:src/cloud_chemistry.jl:269\n\nUpstream `CloudChemistryFixedpH` (default instance name `:CloudChemFixedpH`) is the simplified variant of CloudChemistry where pH is prescribed rather than solved from electroneutrality. It instantiates eight subsystems: water_eq (WaterEquilibrium), co2_eq (CO2Equilibria), so2_eq (SO2Equilibria), nh3_eq (NH3Equilibria), hno3_eq (HNO3Equilibria), h2o2_eq (H2O2Equilibria), o3_eq (O3Equilibria), and sulfate (SulfateFormation). The SulfateFormation subsystem itself contains five sub-subsystems (o3_ox, h2o2_ox, fe_ox, mn_ox, femn_ox). This ESM uses the ESS spec §4.7 subsystem-composed model pattern, nesting SulfateFormation's subsystems under the `sulfate` subsystem block.\n\nRe-typing: upstream @variables with no governing parent equation (T, pH_input, p_CO2, p_SO2, p_NH3, p_HNO3, p_H2O2, p_O3, Fe_III, Mn_II) and @parameters (L, xi_SO2) migrate as top-level `parameter`s. The one top-level equation H_plus ~ C_ref * 10^(-pH_input) makes H_plus a `state`. In each subsystem, coupled inputs (T, H_plus, p_*) are re-typed from `parameter` to `state` because the parent coupling equations govern their values.\n\nCO2/NH3/HNO3 equilibria are included as subsystems (co2_eq, nh3_eq, hno3_eq) and driven by T, H_plus, and their respective partial pressures, but none of their outputs is aliased to a top-level variable in CloudChemistryFixedpH — the upstream source code only connects those subsystems' T and H_plus inputs and their respective partial pressures, without aliasing outputs. Their variables are accessible via dotted-path references (e.g., `CloudChemistryFixedpH.co2_eq.HCO3_minus`).\n\nThe R_total sum uses femn_ox.R_FeMn (Eq. 7.102 which already includes Fe-only and Mn-only terms plus the synergistic term) and excludes the standalone fe_ox.R_Fe and mn_ox.R_Mn to avoid double-counting — matching the upstream comment in sulfate_formation.jl.\n\nH2O2Equilibria and HNO3Equilibria have no standalone `.esm` files on main; their variables and equations are authored directly from the upstream Aerosol.jl @component source (aqueous_equilibria.jl).\n\nTolerance rationale (rel=1e-6): purely algebraic (no ODE integration), closed-form expressions including van't Hoff exp/log factors and polynomial rate laws. rel=1e-6 covers float64 roundoff with headroom, matching the SulfateFormation precedent."
  },
  "tolerance": {
    "rel": 1e-06
  },
  "variables": {
    "R_gas": {
      "type": "parameter",
      "units": "J/mol/K",
      "default": 8.31446,
      "description": "Gas constant used in rate-conversion equations. Upstream CloudChemistryFixedpH @constants R_gas = 8.31446 J/mol/K."
    },
    "C_ref": {
      "type": "parameter",
      "units": "mol/m^3",
      "default": 1000.0,
      "description": "Reference concentration (1 M = 1000 mol/m³). Used to derive H_plus from pH_input: H_plus = C_ref × 10^(-pH_input). Upstream @constants."
    },
    "L": {
      "type": "parameter",
      "units": "g/m^3",
      "default": 0.5,
      "description": "Cloud liquid water content (g m⁻³). Default 0.5 g/m³, a representative stratocumulus value. Passes to the SulfateFormation subsystem for rate-conversion equations (Eqs. 7.75-7.78). Upstream @parameters (no upstream default)."
    },
    "xi_SO2": {
      "type": "parameter",
      "units": "1",
      "default": 1e-09,
      "description": "Gas-phase SO2 mixing ratio (dimensionless mole fraction). Default 1.0e-9 (1 ppb). Used in the SulfateFormation %/hr rate conversion (Eq. 7.76) and SO2 lifetime (Eq. 7.78). Upstream @parameters."
    },
    "T": {
      "type": "parameter",
      "units": "K",
      "default": 298.15,
      "description": "Cloud/air temperature. Drives van't Hoff corrections in all eight subsystems. Default 298.15 K (25°C). Upstream @variables with no defining parent equation."
    },
    "pH_input": {
      "type": "parameter",
      "units": "1",
      "default": 4.5,
      "description": "Input pH value (dimensionless). The distinguishing feature of this model variant: pH is prescribed rather than calculated from electroneutrality. H_plus = C_ref × 10^(-pH_input). Default 4.5, a typical moderately-acidic cloud droplet. Upstream @variables."
    },
    "p_CO2": {
      "type": "parameter",
      "units": "Pa",
      "default": 38.5,
      "description": "Partial pressure of CO2. Default 38.5 Pa ≈ 380 ppm in 1 atm. Drives CO2 dissolution in the co2_eq subsystem. Upstream @variables."
    },
    "p_SO2": {
      "type": "parameter",
      "units": "Pa",
      "default": 0.000101325,
      "description": "Partial pressure of SO2. Default 1.01325e-4 Pa = 1 ppb in 1 atm. Drives SO2/S(IV) equilibria in the so2_eq subsystem. Upstream @variables."
    },
    "p_NH3": {
      "type": "parameter",
      "units": "Pa",
      "default": 0.000101325,
      "description": "Partial pressure of NH3. Default 1.01325e-4 Pa = 1 ppb. Drives NH3 dissolution and NH4+ formation in the nh3_eq subsystem. Upstream @variables."
    },
    "p_HNO3": {
      "type": "parameter",
      "units": "Pa",
      "default": 0.000101325,
      "description": "Partial pressure of HNO3. Default 1.01325e-4 Pa = 1 ppb. Drives HNO3 dissolution in the hno3_eq subsystem. Upstream @variables."
    },
    "p_H2O2": {
      "type": "parameter",
      "units": "Pa",
      "default": 0.000101325,
      "description": "Partial pressure of H2O2. Default 1.01325e-4 Pa = 1 ppb. Drives H2O2 dissolution (very soluble) in the h2o2_eq subsystem. Upstream @variables."
    },
    "p_O3": {
      "type": "parameter",
      "units": "Pa",
      "default": 0.005066,
      "description": "Partial pressure of O3. Default 5.066e-3 Pa ≈ 50 ppb. Drives O3 dissolution in the o3_eq subsystem. Upstream @variables."
    },
    "Fe_III": {
      "type": "parameter",
      "units": "mol/m^3",
      "default": 0.001,
      "description": "Fe(III) concentration in the cloud droplet. Default 1.0e-3 mol/m³ (1 µM), representative of Fe-containing cloud water. Catalyst for S(IV) oxidation via the Fe/Mn synergism pathway. Upstream @variables."
    },
    "Mn_II": {
      "type": "parameter",
      "units": "mol/m^3",
      "default": 0.001,
      "description": "Mn(II) concentration in the cloud droplet. Default 1.0e-3 mol/m³ (1 µM), representative of Mn-containing cloud water. Catalyst for S(IV) oxidation via the Fe/Mn synergism pathway. Upstream @variables."
    },
    "H_plus": {
      "type": "unknown",
      "units": "mol/m^3",
      "description": "Hydrogen ion concentration, derived from the input pH: H_plus = C_ref × 10^(-pH_input). At pH 4.5: H_plus = 0.0316 mol/m³. Couples all equilibrium subsystems. Upstream @variables."
    },
    "OH_minus": {
      "type": "unknown",
      "units": "mol/m^3",
      "description": "Hydroxide concentration, aliased from water_eq.OH_minus = K_w(T) / H_plus. Upstream @variables."
    },
    "SO2_aq": {
      "type": "unknown",
      "units": "mol/m^3",
      "description": "Aqueous SO2 ([SO2·H2O]) concentration, aliased from so2_eq.SO2_aq = H_SO2(T) × p_SO2. Coupled to the SulfateFormation subsystem. Upstream @variables."
    },
    "HSO3_minus": {
      "type": "unknown",
      "units": "mol/m^3",
      "description": "Bisulfite [HSO3⁻] concentration, aliased from so2_eq.HSO3_minus. Dominates the S(IV) system at typical cloud pH (3–5). Coupled to SulfateFormation. Upstream @variables."
    },
    "SO3_2minus": {
      "type": "unknown",
      "units": "mol/m^3",
      "description": "Sulfite [SO3²⁻] concentration, aliased from so2_eq.SO3_2minus. Very important for the O3 oxidation pathway due to the large k2 rate constant. Coupled to SulfateFormation. Upstream @variables."
    },
    "H2O2_aq": {
      "type": "unknown",
      "units": "mol/m^3",
      "description": "Aqueous H2O2 concentration, aliased from h2o2_eq.H2O2_aq = H_H2O2(T) × p_H2O2. H2O2 is highly soluble and this is typically large. Coupled to SulfateFormation. Upstream @variables."
    },
    "O3_aq": {
      "type": "unknown",
      "units": "mol/m^3",
      "description": "Aqueous O3 concentration, aliased from o3_eq.O3_aq = H_O3(T) × p_O3. O3 is sparingly soluble. Coupled to SulfateFormation. Upstream @variables."
    },
    "S_IV_total": {
      "type": "unknown",
      "units": "mol/m^3",
      "description": "Total S(IV) concentration (SO2_aq + HSO3_minus + SO3_2minus), aliased from so2_eq.S_IV_total. Used in Fe- and Mn-catalyzed oxidation pathways. Upstream @variables."
    },
    "R_total": {
      "type": "unknown",
      "units": "mol/m^3/s",
      "description": "Total S(IV) oxidation rate, aliased from sulfate.R_total = o3_ox.R_O3 + h2o2_ox.R_H2O2 + femn_ox.R_FeMn. The sum uses the Fe/Mn-synergism rate (femn_ox) which subsumes individual Fe and Mn contributions, avoiding double-counting. Upstream @variables."
    },
    "R_O3": {
      "type": "unknown",
      "units": "mol/m^3/s",
      "description": "S(IV) oxidation rate by O3, aliased from sulfate.o3_ox.R_O3. Eq. 7.79: R_O3 = (k0·[SO2·H2O] + k1·[HSO3⁻] + k2·[SO3²⁻])·[O3(aq)]. Increases strongly with pH due to the large k2 for SO3²⁻. Upstream @variables."
    },
    "R_H2O2": {
      "type": "unknown",
      "units": "mol/m^3/s",
      "description": "S(IV) oxidation rate by H2O2, aliased from sulfate.h2o2_ox.R_H2O2. Eq. 7.84: R_H2O2 = k·[H⁺]·[H2O2]·[HSO3⁻]/(1+K·[H⁺]). Relatively pH-independent, often the dominant pathway. Upstream @variables."
    },
    "R_FeMn": {
      "type": "unknown",
      "units": "mol/m^3/s",
      "description": "S(IV) oxidation rate via Fe/Mn synergism, aliased from sulfate.femn_ox.R_FeMn. Eq. 7.102: includes Fe-only, Mn-only, and synergistic (k_FeMn=1e10 M⁻²s⁻¹) terms. Upstream @variables."
    }
  },
  "subsystems": {
    "water_eq": {
      "variables": {
        "T": {
          "type": "unknown",
          "units": "K",
          "default": 298.15,
          "description": "Temperature"
        },
        "H_plus": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 0.1,
          "description": "Hydrogen ion concentration (1e-4 mol/m³ = pH 7 in pure water at 298 K)"
        },
        "R_gas": {
          "type": "parameter",
          "units": "J/mol/K",
          "default": 8.314,
          "description": "Gas constant"
        },
        "T_ref": {
          "type": "parameter",
          "units": "K",
          "default": 298.0,
          "description": "Reference temperature"
        },
        "K_w_298": {
          "type": "parameter",
          "units": "mol^2/m^6",
          "default": 1e-08,
          "description": "K_w at 298 K (1.0e-14 M² converted to mol²/m⁶)"
        },
        "dH_Kw": {
          "type": "parameter",
          "units": "J/mol",
          "default": 55856.4,
          "description": "Enthalpy for K_w (13.35 kcal/mol converted to J/mol; Seinfeld & Pandis Table 7.4)"
        },
        "C_ref": {
          "type": "parameter",
          "units": "mol/m^3",
          "default": 1000.0,
          "description": "Reference concentration (1 mol/L = 1000 mol/m³) used to convert [H+] from SI to molarity for pH"
        },
        "K_w": {
          "type": "unknown",
          "units": "mol^2/m^6",
          "description": "Water dissociation constant at temperature T"
        },
        "OH_minus": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Hydroxide ion concentration"
        },
        "pH": {
          "type": "unknown",
          "units": "1",
          "description": "pH value (dimensionless)"
        }
      },
      "equations": [
        {
          "lhs": "K_w",
          "rhs": {
            "op": "*",
            "args": [
              "K_w_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "/",
                    "args": [
                      {
                        "op": "*",
                        "args": [
                          -1,
                          {
                            "op": "+",
                            "args": [
                              {
                                "op": "/",
                                "args": [
                                  1,
                                  "T"
                                ]
                              },
                              {
                                "op": "/",
                                "args": [
                                  -1,
                                  "T_ref"
                                ]
                              }
                            ]
                          },
                          "dH_Kw"
                        ]
                      },
                      "R_gas"
                    ]
                  }
                ]
              }
            ]
          }
        },
        {
          "lhs": "OH_minus",
          "rhs": {
            "op": "/",
            "args": [
              "K_w",
              "H_plus"
            ]
          }
        },
        {
          "lhs": "pH",
          "rhs": {
            "op": "*",
            "args": [
              -1,
              {
                "op": "log10",
                "args": [
                  {
                    "op": "/",
                    "args": [
                      "H_plus",
                      "C_ref"
                    ]
                  }
                ]
              }
            ]
          }
        }
      ]
    },
    "co2_eq": {
      "variables": {
        "T": {
          "type": "unknown",
          "units": "K",
          "default": 298.15,
          "description": "Temperature"
        },
        "H_plus": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 0.1,
          "description": "Hydrogen ion concentration (1e-4 mol/m^3 = pH 7 in pure water at 298 K)"
        },
        "p_CO2": {
          "type": "unknown",
          "units": "Pa",
          "default": 38.5,
          "description": "Partial pressure of CO2 (≈ 400 ppm at 1 atm = 40.5 Pa; rounded to 40 Pa)"
        },
        "R_gas": {
          "type": "parameter",
          "units": "J/mol/K",
          "default": 8.314,
          "description": "Gas constant"
        },
        "T_ref": {
          "type": "parameter",
          "units": "K",
          "default": 298.0,
          "description": "Reference temperature"
        },
        "H_CO2_298": {
          "type": "parameter",
          "units": "mol/m^3/Pa",
          "default": 0.0003355539106834444,
          "description": "Henry's law constant for CO2 at 298 K (3.4e-2 M/atm × 1000 mol·m⁻³/M ÷ 101325 Pa/atm)"
        },
        "dH_H_CO2": {
          "type": "parameter",
          "units": "J/mol",
          "default": -20292.4,
          "description": "Heat of dissolution for CO2 (-4.85 kcal/mol converted to J/mol; Seinfeld & Pandis Table 7.4)"
        },
        "K_c1_298": {
          "type": "parameter",
          "units": "mol/m^3",
          "default": 0.00043,
          "description": "First dissociation constant K_c1 at 298 K (4.3e-7 M × 1000 mol·m⁻³/M)"
        },
        "K_c2_298": {
          "type": "parameter",
          "units": "mol/m^3",
          "default": 4.7e-08,
          "description": "Second dissociation constant K_c2 at 298 K (4.7e-11 M × 1000 mol·m⁻³/M)"
        },
        "dH_Kc1": {
          "type": "parameter",
          "units": "J/mol",
          "default": 7657.12,
          "description": "Enthalpy for K_c1 (1.83 kcal/mol; upstream literal preserved verbatim per source_ref)"
        },
        "dH_Kc2": {
          "type": "parameter",
          "units": "J/mol",
          "default": 14853.2,
          "description": "Enthalpy for K_c2 (3.55 kcal/mol converted to J/mol)"
        },
        "H_CO2": {
          "type": "unknown",
          "units": "mol/m^3/Pa",
          "description": "Henry's law constant for CO2 at temperature T"
        },
        "K_c1": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "First dissociation constant K_c1 at temperature T"
        },
        "K_c2": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Second dissociation constant K_c2 at temperature T"
        },
        "CO2_aq": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Aqueous CO2 concentration [CO2·H2O]"
        },
        "HCO3_minus": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Bicarbonate concentration [HCO3-]"
        },
        "CO3_2minus": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Carbonate concentration [CO3^2-]"
        },
        "C_total": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Total dissolved inorganic carbon (CO2_aq + HCO3- + CO3^2-)"
        },
        "H_CO2_eff": {
          "type": "unknown",
          "units": "mol/m^3/Pa",
          "description": "Effective Henry's law constant for CO2 (S&P Eq 7.24)"
        }
      },
      "equations": [
        {
          "lhs": "H_CO2",
          "rhs": {
            "op": "*",
            "args": [
              "H_CO2_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      {
                        "op": "/",
                        "args": [
                          "dH_H_CO2",
                          "R_gas"
                        ]
                      },
                      {
                        "op": "+",
                        "args": [
                          {
                            "op": "/",
                            "args": [
                              1,
                              "T_ref"
                            ]
                          },
                          {
                            "op": "/",
                            "args": [
                              -1,
                              "T"
                            ]
                          }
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
          "lhs": "K_c1",
          "rhs": {
            "op": "*",
            "args": [
              "K_c1_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      -1,
                      {
                        "op": "/",
                        "args": [
                          "dH_Kc1",
                          "R_gas"
                        ]
                      },
                      {
                        "op": "+",
                        "args": [
                          {
                            "op": "/",
                            "args": [
                              1,
                              "T"
                            ]
                          },
                          {
                            "op": "/",
                            "args": [
                              -1,
                              "T_ref"
                            ]
                          }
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
          "lhs": "K_c2",
          "rhs": {
            "op": "*",
            "args": [
              "K_c2_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      -1,
                      {
                        "op": "/",
                        "args": [
                          "dH_Kc2",
                          "R_gas"
                        ]
                      },
                      {
                        "op": "+",
                        "args": [
                          {
                            "op": "/",
                            "args": [
                              1,
                              "T"
                            ]
                          },
                          {
                            "op": "/",
                            "args": [
                              -1,
                              "T_ref"
                            ]
                          }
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
          "lhs": "CO2_aq",
          "rhs": {
            "op": "*",
            "args": [
              "H_CO2",
              "p_CO2"
            ]
          }
        },
        {
          "lhs": "HCO3_minus",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "*",
                "args": [
                  "K_c1",
                  "CO2_aq"
                ]
              },
              "H_plus"
            ]
          }
        },
        {
          "lhs": "CO3_2minus",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "*",
                "args": [
                  "K_c2",
                  "HCO3_minus"
                ]
              },
              "H_plus"
            ]
          }
        },
        {
          "lhs": "C_total",
          "rhs": {
            "op": "+",
            "args": [
              "CO2_aq",
              "HCO3_minus",
              "CO3_2minus"
            ]
          }
        },
        {
          "lhs": "H_CO2_eff",
          "rhs": {
            "op": "*",
            "args": [
              "H_CO2",
              {
                "op": "+",
                "args": [
                  1,
                  {
                    "op": "/",
                    "args": [
                      "K_c1",
                      "H_plus"
                    ]
                  },
                  {
                    "op": "/",
                    "args": [
                      {
                        "op": "*",
                        "args": [
                          "K_c1",
                          "K_c2"
                        ]
                      },
                      {
                        "op": "^",
                        "args": [
                          "H_plus",
                          2
                        ]
                      }
                    ]
                  }
                ]
              }
            ]
          }
        }
      ]
    },
    "so2_eq": {
      "variables": {
        "T": {
          "type": "unknown",
          "units": "K",
          "default": 298.15,
          "description": "Temperature"
        },
        "H_plus": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 0.1,
          "description": "Hydrogen ion concentration (1e-4 mol/m³ = pH 7 in pure water at 298 K)"
        },
        "p_SO2": {
          "type": "unknown",
          "units": "Pa",
          "default": 0.000101325,
          "description": "Partial pressure of SO2"
        },
        "R_gas": {
          "type": "parameter",
          "units": "J/mol/K",
          "default": 8.314,
          "description": "Gas constant"
        },
        "T_ref": {
          "type": "parameter",
          "units": "K",
          "default": 298.0,
          "description": "Reference temperature"
        },
        "H_SO2_298": {
          "type": "parameter",
          "units": "mol/m^3/Pa",
          "default": 0.012139156180606956,
          "description": "Henry's law constant for SO2 at 298 K (1.23 M/atm converted to mol/m³/Pa: 1.23 / 101325.0 * 1000.0)"
        },
        "dH_H_SO2": {
          "type": "parameter",
          "units": "J/mol",
          "default": -26150.0,
          "description": "Heat of dissolution for SO2 (-6.25 kcal/mol converted to J/mol; Seinfeld & Pandis Table 7.4)"
        },
        "K_s1_298": {
          "type": "parameter",
          "units": "mol/m^3",
          "default": 13.0,
          "description": "First dissociation constant at 298 K (1.3e-2 M converted to mol/m³)"
        },
        "K_s2_298": {
          "type": "parameter",
          "units": "mol/m^3",
          "default": 6.6e-05,
          "description": "Second dissociation constant at 298 K (6.6e-8 M converted to mol/m³)"
        },
        "dH_Ks1": {
          "type": "parameter",
          "units": "J/mol",
          "default": -17405.44,
          "description": "Enthalpy for K_s1 (-4.16 kcal/mol converted to J/mol; Seinfeld & Pandis Table 7.4)"
        },
        "dH_Ks2": {
          "type": "parameter",
          "units": "J/mol",
          "default": -9330.32,
          "description": "Enthalpy for K_s2 (-2.23 kcal/mol converted to J/mol; Seinfeld & Pandis Table 7.4)"
        },
        "H_SO2": {
          "type": "unknown",
          "units": "mol/m^3/Pa",
          "description": "Henry's law constant for SO2 at temperature T"
        },
        "K_s1": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "First dissociation constant at temperature T"
        },
        "K_s2": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Second dissociation constant at temperature T"
        },
        "SO2_aq": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Aqueous SO2 concentration [SO2.H2O]"
        },
        "HSO3_minus": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Bisulfite ion concentration [HSO3-]"
        },
        "SO3_2minus": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Sulfite ion concentration [SO3^2-]"
        },
        "S_IV_total": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Total S(IV) concentration: [SO2.H2O] + [HSO3-] + [SO3^2-]"
        },
        "H_SO2_eff": {
          "type": "unknown",
          "units": "mol/m^3/Pa",
          "description": "Effective Henry's law constant for SO2 (accounts for dissociation)"
        },
        "alpha_0": {
          "type": "unknown",
          "units": "1",
          "description": "Mole fraction of SO2.H2O in S(IV) (dimensionless)"
        },
        "alpha_1": {
          "type": "unknown",
          "units": "1",
          "description": "Mole fraction of HSO3- in S(IV) (dimensionless)"
        },
        "alpha_2": {
          "type": "unknown",
          "units": "1",
          "description": "Mole fraction of SO3^2- in S(IV) (dimensionless)"
        }
      },
      "equations": [
        {
          "lhs": "H_SO2",
          "rhs": {
            "op": "*",
            "args": [
              "H_SO2_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      {
                        "op": "/",
                        "args": [
                          "dH_H_SO2",
                          "R_gas"
                        ]
                      },
                      {
                        "op": "+",
                        "args": [
                          {
                            "op": "/",
                            "args": [
                              1,
                              "T_ref"
                            ]
                          },
                          {
                            "op": "/",
                            "args": [
                              -1,
                              "T"
                            ]
                          }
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
          "lhs": "K_s1",
          "rhs": {
            "op": "*",
            "args": [
              "K_s1_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      -1,
                      {
                        "op": "/",
                        "args": [
                          "dH_Ks1",
                          "R_gas"
                        ]
                      },
                      {
                        "op": "+",
                        "args": [
                          {
                            "op": "/",
                            "args": [
                              1,
                              "T"
                            ]
                          },
                          {
                            "op": "/",
                            "args": [
                              -1,
                              "T_ref"
                            ]
                          }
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
          "lhs": "K_s2",
          "rhs": {
            "op": "*",
            "args": [
              "K_s2_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      -1,
                      {
                        "op": "/",
                        "args": [
                          "dH_Ks2",
                          "R_gas"
                        ]
                      },
                      {
                        "op": "+",
                        "args": [
                          {
                            "op": "/",
                            "args": [
                              1,
                              "T"
                            ]
                          },
                          {
                            "op": "/",
                            "args": [
                              -1,
                              "T_ref"
                            ]
                          }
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
          "lhs": "SO2_aq",
          "rhs": {
            "op": "*",
            "args": [
              "H_SO2",
              "p_SO2"
            ]
          }
        },
        {
          "lhs": "HSO3_minus",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "*",
                "args": [
                  "K_s1",
                  "SO2_aq"
                ]
              },
              "H_plus"
            ]
          }
        },
        {
          "lhs": "SO3_2minus",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "*",
                "args": [
                  "K_s2",
                  "HSO3_minus"
                ]
              },
              "H_plus"
            ]
          }
        },
        {
          "lhs": "S_IV_total",
          "rhs": {
            "op": "+",
            "args": [
              "SO2_aq",
              "HSO3_minus",
              "SO3_2minus"
            ]
          }
        },
        {
          "lhs": "H_SO2_eff",
          "rhs": {
            "op": "*",
            "args": [
              "H_SO2",
              {
                "op": "+",
                "args": [
                  1,
                  {
                    "op": "/",
                    "args": [
                      "K_s1",
                      "H_plus"
                    ]
                  },
                  {
                    "op": "/",
                    "args": [
                      {
                        "op": "*",
                        "args": [
                          "K_s1",
                          "K_s2"
                        ]
                      },
                      {
                        "op": "^",
                        "args": [
                          "H_plus",
                          2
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
          "lhs": "alpha_0",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "^",
                "args": [
                  "H_plus",
                  2
                ]
              },
              {
                "op": "+",
                "args": [
                  {
                    "op": "^",
                    "args": [
                      "H_plus",
                      2
                    ]
                  },
                  {
                    "op": "*",
                    "args": [
                      "K_s1",
                      "H_plus"
                    ]
                  },
                  {
                    "op": "*",
                    "args": [
                      "K_s1",
                      "K_s2"
                    ]
                  }
                ]
              }
            ]
          }
        },
        {
          "lhs": "alpha_1",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "*",
                "args": [
                  "K_s1",
                  "H_plus"
                ]
              },
              {
                "op": "+",
                "args": [
                  {
                    "op": "^",
                    "args": [
                      "H_plus",
                      2
                    ]
                  },
                  {
                    "op": "*",
                    "args": [
                      "K_s1",
                      "H_plus"
                    ]
                  },
                  {
                    "op": "*",
                    "args": [
                      "K_s1",
                      "K_s2"
                    ]
                  }
                ]
              }
            ]
          }
        },
        {
          "lhs": "alpha_2",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "*",
                "args": [
                  "K_s1",
                  "K_s2"
                ]
              },
              {
                "op": "+",
                "args": [
                  {
                    "op": "^",
                    "args": [
                      "H_plus",
                      2
                    ]
                  },
                  {
                    "op": "*",
                    "args": [
                      "K_s1",
                      "H_plus"
                    ]
                  },
                  {
                    "op": "*",
                    "args": [
                      "K_s1",
                      "K_s2"
                    ]
                  }
                ]
              }
            ]
          }
        }
      ]
    },
    "nh3_eq": {
      "variables": {
        "T": {
          "type": "unknown",
          "units": "K",
          "default": 298.15,
          "description": "Temperature"
        },
        "H_plus": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 0.1,
          "description": "Hydrogen ion concentration (1e-4 mol/m³ = pH 7 in pure water at 298 K)"
        },
        "p_NH3": {
          "type": "unknown",
          "units": "Pa",
          "default": 0.000101325,
          "description": "Partial pressure of NH3"
        },
        "R_gas": {
          "type": "parameter",
          "units": "J/mol/K",
          "default": 8.314,
          "description": "Gas constant"
        },
        "T_ref": {
          "type": "parameter",
          "units": "K",
          "default": 298.0,
          "description": "Reference temperature"
        },
        "H_NH3_298": {
          "type": "parameter",
          "units": "mol/m^3/Pa",
          "default": 0.611892425363928,
          "description": "Henry's law constant for NH3 at 298 K (62.0 M/atm converted to mol/m³/Pa: 62.0 / 101325.0 * 1000.0)"
        },
        "dH_H_NH3": {
          "type": "parameter",
          "units": "J/mol",
          "default": -34183.28,
          "description": "Heat of dissolution for NH3 (-8.17 kcal/mol converted to J/mol; Seinfeld & Pandis Table 7.4)"
        },
        "K_a1_298": {
          "type": "parameter",
          "units": "mol/m^3",
          "default": 0.017,
          "description": "NH3.H2O dissociation constant at 298 K (1.7e-5 M converted to mol/m³)"
        },
        "dH_Ka1": {
          "type": "parameter",
          "units": "J/mol",
          "default": 36191.6,
          "description": "Enthalpy for K_a1 (8.65 kcal/mol converted to J/mol; Seinfeld & Pandis Table 7.4)"
        },
        "K_w_298": {
          "type": "parameter",
          "units": "mol^2/m^6",
          "default": 1e-08,
          "description": "K_w at 298 K (1.0e-14 M² converted to mol²/m⁶)"
        },
        "dH_Kw": {
          "type": "parameter",
          "units": "J/mol",
          "default": 55856.4,
          "description": "Enthalpy for K_w (13.35 kcal/mol converted to J/mol; Seinfeld & Pandis Table 7.4)"
        },
        "H_NH3": {
          "type": "unknown",
          "units": "mol/m^3/Pa",
          "description": "Henry's law constant for NH3 at temperature T"
        },
        "K_a1": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "NH3.H2O dissociation constant at temperature T"
        },
        "K_w": {
          "type": "unknown",
          "units": "mol^2/m^6",
          "description": "Water dissociation constant at temperature T"
        },
        "OH_minus": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Hydroxide ion concentration"
        },
        "NH3_aq": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Aqueous NH3 concentration [NH3.H2O]"
        },
        "NH4_plus": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Ammonium ion concentration"
        },
        "NH3_total": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Total dissolved ammonia [NH3.H2O] + [NH4+]"
        },
        "H_NH3_eff": {
          "type": "unknown",
          "units": "mol/m^3/Pa",
          "description": "Effective Henry's law constant for NH3 (accounts for dissociation)"
        }
      },
      "equations": [
        {
          "lhs": "H_NH3",
          "rhs": {
            "op": "*",
            "args": [
              "H_NH3_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      {
                        "op": "/",
                        "args": [
                          "dH_H_NH3",
                          "R_gas"
                        ]
                      },
                      {
                        "op": "+",
                        "args": [
                          {
                            "op": "/",
                            "args": [
                              1,
                              "T_ref"
                            ]
                          },
                          {
                            "op": "/",
                            "args": [
                              -1,
                              "T"
                            ]
                          }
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
          "lhs": "K_a1",
          "rhs": {
            "op": "*",
            "args": [
              "K_a1_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      -1,
                      {
                        "op": "/",
                        "args": [
                          "dH_Ka1",
                          "R_gas"
                        ]
                      },
                      {
                        "op": "+",
                        "args": [
                          {
                            "op": "/",
                            "args": [
                              1,
                              "T"
                            ]
                          },
                          {
                            "op": "/",
                            "args": [
                              -1,
                              "T_ref"
                            ]
                          }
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
          "lhs": "K_w",
          "rhs": {
            "op": "*",
            "args": [
              "K_w_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      -1,
                      {
                        "op": "/",
                        "args": [
                          "dH_Kw",
                          "R_gas"
                        ]
                      },
                      {
                        "op": "+",
                        "args": [
                          {
                            "op": "/",
                            "args": [
                              1,
                              "T"
                            ]
                          },
                          {
                            "op": "/",
                            "args": [
                              -1,
                              "T_ref"
                            ]
                          }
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
          "lhs": "OH_minus",
          "rhs": {
            "op": "/",
            "args": [
              "K_w",
              "H_plus"
            ]
          }
        },
        {
          "lhs": "NH3_aq",
          "rhs": {
            "op": "*",
            "args": [
              "H_NH3",
              "p_NH3"
            ]
          }
        },
        {
          "lhs": "NH4_plus",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "*",
                "args": [
                  "K_a1",
                  "NH3_aq"
                ]
              },
              "OH_minus"
            ]
          }
        },
        {
          "lhs": "NH3_total",
          "rhs": {
            "op": "+",
            "args": [
              "NH3_aq",
              "NH4_plus"
            ]
          }
        },
        {
          "lhs": "H_NH3_eff",
          "rhs": {
            "op": "*",
            "args": [
              "H_NH3",
              {
                "op": "+",
                "args": [
                  1,
                  {
                    "op": "/",
                    "args": [
                      {
                        "op": "*",
                        "args": [
                          "K_a1",
                          "H_plus"
                        ]
                      },
                      "K_w"
                    ]
                  }
                ]
              }
            ]
          }
        }
      ]
    },
    "hno3_eq": {
      "variables": {
        "T": {
          "type": "unknown",
          "units": "K",
          "default": 298.15,
          "description": "Temperature (driven by coupling from parent T)."
        },
        "H_plus": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 0.1,
          "description": "Hydrogen ion concentration (driven by parent H_plus coupling)."
        },
        "p_HNO3": {
          "type": "unknown",
          "units": "Pa",
          "default": 0.000101325,
          "description": "Partial pressure of HNO3 (driven by parent p_HNO3 coupling)."
        },
        "R_gas": {
          "type": "parameter",
          "units": "J/mol/K",
          "default": 8.314,
          "description": "Gas constant."
        },
        "T_ref": {
          "type": "parameter",
          "units": "K",
          "default": 298.0,
          "description": "Reference temperature."
        },
        "H_HNO3_298": {
          "type": "parameter",
          "units": "mol/m^3/Pa",
          "default": 2072.5389,
          "description": "Henry's law constant for HNO3 at 298 K (2.1e5 M/atm × 1000/101325, SI). Upstream @constants."
        },
        "dH_H_HNO3": {
          "type": "parameter",
          "units": "J/mol",
          "default": 0.0,
          "description": "Heat of dissolution for HNO3 (negligible temperature dependence). Upstream @constants."
        },
        "K_n1_298": {
          "type": "parameter",
          "units": "mol/m^3",
          "default": 15400.0,
          "description": "HNO3 dissociation constant at 298 K (15.4 M × 1000). Strong acid — essentially complete dissociation. Upstream @constants."
        },
        "H_HNO3": {
          "type": "unknown",
          "units": "mol/m^3/Pa",
          "description": "Henry's law constant for HNO3 (≈ H_HNO3_298, dH ≈ 0)."
        },
        "K_n1": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "HNO3 dissociation constant (= K_n1_298 = 15400 mol/m³; strong acid, effectively constant)."
        },
        "HNO3_aq": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Undissociated HNO3 concentration [HNO3(aq)]. Very small due to near-complete dissociation."
        },
        "NO3_minus": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Nitrate concentration [NO3-]."
        },
        "HNO3_total": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Total dissolved nitric acid."
        },
        "H_HNO3_eff": {
          "type": "unknown",
          "units": "mol/m^3/Pa",
          "description": "Effective Henry's law constant for HNO3."
        }
      },
      "equations": [
        {
          "lhs": "H_HNO3",
          "rhs": {
            "op": "*",
            "args": [
              "H_HNO3_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      {
                        "op": "/",
                        "args": [
                          "dH_H_HNO3",
                          "R_gas"
                        ]
                      },
                      {
                        "op": "+",
                        "args": [
                          {
                            "op": "/",
                            "args": [
                              1,
                              "T_ref"
                            ]
                          },
                          {
                            "op": "/",
                            "args": [
                              -1,
                              "T"
                            ]
                          }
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
          "lhs": "K_n1",
          "rhs": "K_n1_298"
        },
        {
          "lhs": "HNO3_aq",
          "rhs": {
            "op": "*",
            "args": [
              "H_HNO3",
              "p_HNO3"
            ]
          }
        },
        {
          "lhs": "NO3_minus",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "*",
                "args": [
                  "K_n1",
                  "HNO3_aq"
                ]
              },
              "H_plus"
            ]
          }
        },
        {
          "lhs": "HNO3_total",
          "rhs": {
            "op": "+",
            "args": [
              "HNO3_aq",
              "NO3_minus"
            ]
          }
        },
        {
          "lhs": "H_HNO3_eff",
          "rhs": {
            "op": "*",
            "args": [
              "H_HNO3",
              {
                "op": "+",
                "args": [
                  1,
                  {
                    "op": "/",
                    "args": [
                      "K_n1",
                      "H_plus"
                    ]
                  }
                ]
              }
            ]
          }
        }
      ]
    },
    "h2o2_eq": {
      "variables": {
        "T": {
          "type": "unknown",
          "units": "K",
          "default": 298.15,
          "description": "Temperature (driven by coupling from parent T)."
        },
        "H_plus": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 0.1,
          "description": "Hydrogen ion concentration (driven by parent H_plus coupling)."
        },
        "p_H2O2": {
          "type": "unknown",
          "units": "Pa",
          "default": 0.000101325,
          "description": "Partial pressure of H2O2 (driven by parent p_H2O2 coupling)."
        },
        "R_gas": {
          "type": "parameter",
          "units": "J/mol/K",
          "default": 8.314,
          "description": "Gas constant (S&P Ch.7, upstream @constants)."
        },
        "T_ref": {
          "type": "parameter",
          "units": "K",
          "default": 298.0,
          "description": "Reference temperature for van't Hoff equation."
        },
        "H_H2O2_298": {
          "type": "parameter",
          "units": "mol/m^3/Pa",
          "default": 986.923267,
          "description": "Henry's law constant for H2O2 at 298 K (1.0e5 M/atm × 1000/101325, SI). Upstream @constants."
        },
        "dH_H_H2O2": {
          "type": "parameter",
          "units": "J/mol",
          "default": -60668.0,
          "description": "Heat of dissolution for H2O2 (-14.5 kcal/mol × 4184 J/kcal). Upstream @constants."
        },
        "K_h1_298": {
          "type": "parameter",
          "units": "mol/m^3",
          "default": 2.2e-09,
          "description": "H2O2 dissociation constant at 298 K (2.2e-12 M × 1000). Very weak acid. Upstream @constants."
        },
        "H_H2O2": {
          "type": "unknown",
          "units": "mol/m^3/Pa",
          "description": "Henry's law constant for H2O2 at temperature T."
        },
        "K_h1": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "H2O2 dissociation constant (effectively constant = K_h1_298)."
        },
        "H2O2_aq": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Aqueous H2O2 concentration [H2O2(aq)]."
        },
        "HO2_minus": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Hydroperoxide anion concentration [HO2-]. Very small due to weak dissociation."
        },
        "H2O2_total": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Total dissolved hydrogen peroxide."
        },
        "H_H2O2_eff": {
          "type": "unknown",
          "units": "mol/m^3/Pa",
          "description": "Effective Henry's law constant for H2O2."
        }
      },
      "equations": [
        {
          "lhs": "H_H2O2",
          "rhs": {
            "op": "*",
            "args": [
              "H_H2O2_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      {
                        "op": "/",
                        "args": [
                          "dH_H_H2O2",
                          "R_gas"
                        ]
                      },
                      {
                        "op": "+",
                        "args": [
                          {
                            "op": "/",
                            "args": [
                              1,
                              "T_ref"
                            ]
                          },
                          {
                            "op": "/",
                            "args": [
                              -1,
                              "T"
                            ]
                          }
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
          "lhs": "K_h1",
          "rhs": "K_h1_298"
        },
        {
          "lhs": "H2O2_aq",
          "rhs": {
            "op": "*",
            "args": [
              "H_H2O2",
              "p_H2O2"
            ]
          }
        },
        {
          "lhs": "HO2_minus",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "*",
                "args": [
                  "K_h1",
                  "H2O2_aq"
                ]
              },
              "H_plus"
            ]
          }
        },
        {
          "lhs": "H2O2_total",
          "rhs": {
            "op": "+",
            "args": [
              "H2O2_aq",
              "HO2_minus"
            ]
          }
        },
        {
          "lhs": "H_H2O2_eff",
          "rhs": {
            "op": "*",
            "args": [
              "H_H2O2",
              {
                "op": "+",
                "args": [
                  1,
                  {
                    "op": "/",
                    "args": [
                      "K_h1",
                      "H_plus"
                    ]
                  }
                ]
              }
            ]
          }
        }
      ]
    },
    "o3_eq": {
      "variables": {
        "T": {
          "type": "unknown",
          "units": "K",
          "default": 298.15,
          "description": "Temperature"
        },
        "p_O3": {
          "type": "unknown",
          "units": "Pa",
          "default": 0.005066,
          "description": "Partial pressure of O3 (default ≈ 40 ppb at 1 atm)"
        },
        "R_gas": {
          "type": "parameter",
          "units": "J/mol/K",
          "default": 8.314,
          "description": "Gas constant"
        },
        "T_ref": {
          "type": "parameter",
          "units": "K",
          "default": 298.0,
          "description": "Reference temperature"
        },
        "H_O3_298": {
          "type": "parameter",
          "units": "mol/m^3/Pa",
          "default": 0.0001085615593387614,
          "description": "Henry's law constant for O3 at 298 K (1.1e-2 M/atm converted to mol/(m³·Pa))"
        },
        "dH_H_O3": {
          "type": "parameter",
          "units": "J/mol",
          "default": -21087.36,
          "description": "Heat of dissolution for O3 (−5.04 kcal/mol; S&P Table 7.3)"
        },
        "H_O3": {
          "type": "unknown",
          "units": "mol/m^3/Pa",
          "description": "Temperature-dependent Henry's law constant for O3"
        },
        "O3_aq": {
          "type": "unknown",
          "units": "mol/m^3",
          "description": "Aqueous O3 concentration (Henry's law: O3_aq = H_O3 × p_O3)"
        }
      },
      "equations": [
        {
          "lhs": "H_O3",
          "rhs": {
            "op": "*",
            "args": [
              "H_O3_298",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "/",
                    "args": [
                      {
                        "op": "*",
                        "args": [
                          "dH_H_O3",
                          {
                            "op": "+",
                            "args": [
                              {
                                "op": "/",
                                "args": [
                                  1,
                                  "T_ref"
                                ]
                              },
                              {
                                "op": "/",
                                "args": [
                                  -1,
                                  "T"
                                ]
                              }
                            ]
                          }
                        ]
                      },
                      "R_gas"
                    ]
                  }
                ]
              }
            ]
          }
        },
        {
          "lhs": "O3_aq",
          "rhs": {
            "op": "*",
            "args": [
              "H_O3",
              "p_O3"
            ]
          }
        }
      ]
    },
    "sulfate": {
      "variables": {
        "R_gas": {
          "type": "parameter",
          "units": "J/mol/K",
          "default": 8.31446,
          "description": "Universal gas constant — used in the Section 7.4 rate-conversion equations (Eqs. 7.75-7.78). Upstream MTK `@constants` value 8.31446 J/mol/K."
        },
        "p_total": {
          "type": "parameter",
          "units": "Pa",
          "default": 101325.0,
          "description": "Total (standard atmospheric) pressure used in the rate-conversion equations. Upstream MTK `@constants` value 101325.0 Pa = 1 atm."
        },
        "rho_w_inv": {
          "type": "parameter",
          "units": "m^3/g",
          "default": 1e-06,
          "description": "Inverse density of liquid water — converts liquid water content L (g/m^3) to the dimensionless liquid water volume ratio w_L. Upstream MTK `@constants` value 1.0e-6 m^3/g (= 1/(1e6 g/m^3))."
        },
        "s_per_hr": {
          "type": "parameter",
          "units": "s",
          "default": 3600.0,
          "description": "Seconds-per-hour conversion factor for expressing the oxidation rate per hour (Eqs. 7.75-7.76). Upstream MTK `@constants` value 3600.0 s."
        },
        "ppb_factor": {
          "type": "parameter",
          "units": "1",
          "default": 1000000000.0,
          "description": "Parts-per-billion scaling factor for the ppb/hr rate conversion (Eq. 7.75). Dimensionless. Upstream MTK `@constants` value 1.0e9."
        },
        "pct_factor": {
          "type": "parameter",
          "units": "1",
          "default": 100.0,
          "description": "Percent scaling factor for the %/hr rate conversion (Eq. 7.76). Dimensionless. Upstream MTK `@constants` value 100.0."
        },
        "L": {
          "type": "unknown",
          "units": "g/m^3",
          "default": 0.5,
          "description": "Cloud/fog liquid water content — mass of liquid water per unit volume of air. Default 0.5 g/m^3, a representative cloud value (clouds span ~0.1-1 g/m^3). Sets the liquid water volume ratio w_L = rho_w_inv*L. Upstream `@parameters` (no upstream default; authored here)."
        },
        "xi_SO2": {
          "type": "unknown",
          "units": "1",
          "default": 1e-09,
          "description": "Gas-phase SO2 mixing ratio (dimensionless mole fraction). Default 1.0e-9 (1 ppb). Appears in the %/hr conversion (Eq. 7.76) and the SO2 lifetime (Eq. 7.78). Upstream `@parameters` (no upstream default; authored here)."
        },
        "T": {
          "type": "unknown",
          "units": "K",
          "default": 298.15,
          "description": "Air/cloud temperature — feeds the Section 7.4 rate-conversion equations (Eqs. 7.75-7.78). Default 298.15 K. A pure model input (an upstream `@variable` with no defining equation); migrated as a parameter."
        },
        "H_plus": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 0.1,
          "description": "Hydrogen-ion concentration [H+] of the cloud droplet, setting its pH. Default 0.1 mol/m^3 (1e-4 M, pH 4). Coupled into the h2o2_ox and fe_ox subsystems. A pure model input; migrated as a parameter."
        },
        "SO2_aq": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 1e-05,
          "description": "Aqueous un-ionized sulfur-dioxide concentration [SO2.H2O]. Default 1.0e-5 mol/m^3. Coupled into the o3_ox subsystem. A pure model input; migrated as a parameter."
        },
        "HSO3_minus": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 0.001,
          "description": "Bisulfite-ion concentration [HSO3-] — the dominant dissolved-S(IV) species at cloud pH. Default 1.0e-3 mol/m^3. Coupled into BOTH the o3_ox and h2o2_ox subsystems. A pure model input; migrated as a parameter."
        },
        "SO3_2minus": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 1e-06,
          "description": "Sulfite-ion concentration [SO3^2-] — a trace species, most reactive toward ozone. Default 1.0e-6 mol/m^3. Coupled into the o3_ox subsystem. A pure model input; migrated as a parameter."
        },
        "S_IV_total": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 0.001,
          "description": "Total dissolved S(IV) concentration ([SO2.H2O] + [HSO3-] + [SO3^2-]) — the substrate for the metal-catalyzed pathways. Default 1.0e-3 mol/m^3. Coupled into the fe_ox, mn_ox and femn_ox subsystems. A pure model input; migrated as a parameter."
        },
        "O3_aq": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 1e-06,
          "description": "Dissolved (aqueous-phase) ozone concentration [O3(aq)] — the oxidant of the O3 pathway. Default 1.0e-6 mol/m^3. Coupled into the o3_ox subsystem. A pure model input; migrated as a parameter."
        },
        "H2O2_aq": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 0.0001,
          "description": "Aqueous-phase hydrogen-peroxide concentration [H2O2(aq)] — the oxidant of the H2O2 pathway. Default 1.0e-4 mol/m^3. Coupled into the h2o2_ox subsystem. A pure model input; migrated as a parameter."
        },
        "Fe_III": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 0.001,
          "description": "Dissolved Fe(III) concentration — the catalyst of the Fe pathway. Default 1.0e-3 mol/m^3. Coupled into the fe_ox and femn_ox subsystems. A pure model input; migrated as a parameter."
        },
        "Mn_II": {
          "type": "unknown",
          "units": "mol/m^3",
          "default": 0.001,
          "description": "Dissolved Mn(II) concentration — the catalyst of the Mn pathway. Default 1.0e-3 mol/m^3. Coupled into the mn_ox and femn_ox subsystems. A pure model input; migrated as a parameter."
        },
        "R_total": {
          "type": "unknown",
          "units": "mol/m^3/s",
          "description": "Total aqueous S(IV)->S(VI) oxidation rate — the sum of the O3, H2O2 and Fe/Mn-synergism pathway rates: R_total = o3_ox.R_O3 + h2o2_ox.R_H2O2 + femn_ox.R_FeMn. The Fe/Mn synergism subsystem (femn_ox) already carries the Fe-only and Mn-only terms, so the standalone fe_ox.R_Fe and mn_ox.R_Mn rates are deliberately EXCLUDED from the sum to avoid double-counting (upstream comment at sulfate_formation.jl)."
        },
        "S_VI_production": {
          "type": "unknown",
          "units": "mol/m^3/s",
          "description": "Sulfate (S(VI)) production rate — equal to the total S(IV) oxidation rate R_total (every S(IV) oxidized becomes S(VI))."
        },
        "w_L": {
          "type": "unknown",
          "units": "1",
          "description": "Liquid water volume ratio (dimensionless) — volume of cloud liquid water per unit volume of air, w_L = rho_w_inv*L."
        },
        "R_ppb_hr": {
          "type": "unknown",
          "units": "1",
          "description": "Total oxidation rate expressed as an SO2 mixing-ratio loss rate in ppb per hour (Eq. 7.75): R_ppb_hr = 1e9 * 3600 * w_L * R_gas * T * R_total / p_total."
        },
        "R_percent_hr": {
          "type": "unknown",
          "units": "1",
          "description": "Total oxidation rate expressed as the percentage of the SO2 burden converted per hour (Eq. 7.76): R_percent_hr = 100 * 3600 * R_total * w_L * R_gas * T / (p_total * xi_SO2)."
        },
        "tau_SO2": {
          "type": "unknown",
          "units": "s",
          "description": "SO2 lifetime against aqueous-phase oxidation (Eq. 7.78) — the e-folding time for gas-phase SO2 removal by in-cloud S(IV) oxidation: tau_SO2 = xi_SO2 * p_total / (w_L * R_gas * T * R_total)."
        }
      },
      "subsystems": {
        "o3_ox": {
          "variables": {
            "k0": {
              "type": "parameter",
              "units": "m^3/mol/s",
              "default": 24.0,
              "description": "Rate constant for the SO2.H2O + O3 oxidation channel (Eq. 7.79). Upstream MTK `@constants` value 2.4e4/1000.0 = 24.0 — the literature rate constant 2.4e4 M^-1 s^-1 (module constant K0_O3) converted to SI (1 M^-1 = 1e-3 m^3/mol). Mirrors o3.esm."
            },
            "k1": {
              "type": "parameter",
              "units": "m^3/mol/s",
              "default": 370.0,
              "description": "Rate constant for the HSO3- + O3 oxidation channel (Eq. 7.79). Upstream MTK `@constants` value 3.7e5/1000.0 = 370.0 — the literature rate constant 3.7e5 M^-1 s^-1 (K1_O3) converted to SI. Mirrors o3.esm."
            },
            "k2": {
              "type": "parameter",
              "units": "m^3/mol/s",
              "default": 1500000.0,
              "description": "Rate constant for the SO3^2- + O3 oxidation channel (Eq. 7.79). Upstream MTK `@constants` value 1.5e9/1000.0 = 1500000.0 — the literature rate constant 1.5e9 M^-1 s^-1 (K2_O3) converted to SI; by far the largest of the three, so the O3 channel accelerates sharply as rising droplet pH shifts S(IV) speciation toward sulfite. Mirrors o3.esm."
            },
            "SO2_aq": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 1e-05,
              "description": "Aqueous un-ionized sulfur-dioxide concentration [SO2.H2O] in the cloud droplet. In the composed model this subsystem input is driven by the coupling equation SulfateFormation.o3_ox.SO2_aq ~ SO2_aq; re-typed parameter -> state (a parameter cannot be an equation LHS). Default 1.0e-5 mol/m^3 seeds the algebraic solve."
            },
            "HSO3_minus": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 0.001,
              "description": "Bisulfite-ion concentration [HSO3-] in the cloud droplet — the dominant dissolved-S(IV) species at cloud pH ~4-5. Driven by SulfateFormation.o3_ox.HSO3_minus ~ HSO3_minus; re-typed parameter -> state. Default 1.0e-3 mol/m^3."
            },
            "SO3_2minus": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 1e-06,
              "description": "Sulfite-ion concentration [SO3^2-] in the cloud droplet — a trace species at cloud pH but the most reactive toward ozone. Driven by SulfateFormation.o3_ox.SO3_2minus ~ SO3_2minus; re-typed parameter -> state. Default 1.0e-6 mol/m^3."
            },
            "O3_aq": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 1e-06,
              "description": "Dissolved (aqueous-phase) ozone concentration [O3(aq)] — the oxidant. Driven by SulfateFormation.o3_ox.O3_aq ~ O3_aq; re-typed parameter -> state. Default 1.0e-6 mol/m^3."
            },
            "R_O3": {
              "type": "unknown",
              "units": "mol/m^3/s",
              "description": "S(IV)->S(VI) oxidation rate by the O3 pathway (Eqs. 7.79-7.80): R_O3 = (k0*[SO2.H2O] + k1*[HSO3-] + k2*[SO3^2-])*[O3(aq)]. One of the principal in-cloud sulfate-formation routes, dominant at elevated droplet pH."
            }
          },
          "equations": [
            {
              "_comment": "Eqs. 7.79-7.80 — total aqueous S(IV)+O3 oxidation rate summed over the three dissolved-S(IV) species. Inlined from o3.esm (SulfateFormationO3).",
              "lhs": "R_O3",
              "rhs": {
                "op": "*",
                "args": [
                  {
                    "op": "+",
                    "args": [
                      {
                        "op": "*",
                        "args": [
                          "k0",
                          "SO2_aq"
                        ]
                      },
                      {
                        "op": "*",
                        "args": [
                          "k1",
                          "HSO3_minus"
                        ]
                      },
                      {
                        "op": "*",
                        "args": [
                          "k2",
                          "SO3_2minus"
                        ]
                      }
                    ]
                  },
                  "O3_aq"
                ]
              }
            }
          ]
        },
        "h2o2_ox": {
          "variables": {
            "k": {
              "type": "parameter",
              "units": "m^6/mol^2/s",
              "default": 75.0,
              "description": "Rate constant for the S(IV)+H2O2 oxidation pathway (Eq. 7.84). Upstream MTK `@constants` value 7.5e7/1.0e6 = 75.0 — the literature rate constant 7.5e7 M^-2 s^-1 converted to SI (1 M^-2 = 1e-6 (mol/m^3)^-2). Mirrors h2o2.esm."
            },
            "K_eq": {
              "type": "parameter",
              "units": "m^3/mol",
              "default": 0.013,
              "description": "Equilibrium constant in the Eq. 7.84 rate-law denominator — the term 1 + K_eq*[H+] saturates the acid-catalysed rate at high acidity. Upstream MTK `@constants` value 13.0/1000.0 = 0.013 — the literature constant 13 M^-1 converted to SI. Mirrors h2o2.esm."
            },
            "H_plus": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 0.1,
              "description": "Hydrogen-ion concentration [H+] of the cloud droplet. Driven by SulfateFormation.h2o2_ox.H_plus ~ H_plus; re-typed parameter -> state. Default 0.1 mol/m^3 (1e-4 M, pH 4)."
            },
            "H2O2_aq": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 0.0001,
              "description": "Aqueous-phase hydrogen-peroxide concentration [H2O2(aq)] in the cloud droplet. Driven by SulfateFormation.h2o2_ox.H2O2_aq ~ H2O2_aq; re-typed parameter -> state. Default 1.0e-4 mol/m^3."
            },
            "HSO3_minus": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 0.001,
              "description": "Bisulfite-ion concentration [HSO3-] — the limiting reactant for this pathway. Driven by SulfateFormation.h2o2_ox.HSO3_minus ~ HSO3_minus; re-typed parameter -> state. Default 1.0e-3 mol/m^3. Shares the top-level HSO3_minus input with the o3_ox subsystem."
            },
            "R_H2O2": {
              "type": "unknown",
              "units": "mol/m^3/s",
              "description": "S(IV)->S(VI) oxidation rate by the H2O2 pathway (Eq. 7.84): R_H2O2 = k*[H+]*[H2O2]*[HSO3-]/(1+K_eq*[H+]). The dominant aqueous sulfate-formation pathway at low pH, where the competing O3 pathway is slow."
            }
          },
          "equations": [
            {
              "_comment": "Eq. 7.84 — aqueous S(IV)+H2O2 oxidation rate. Inlined from h2o2.esm (SulfateFormationH2O2).",
              "lhs": "R_H2O2",
              "rhs": {
                "op": "/",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      "k",
                      "H_plus",
                      "H2O2_aq",
                      "HSO3_minus"
                    ]
                  },
                  {
                    "op": "+",
                    "args": [
                      1,
                      {
                        "op": "*",
                        "args": [
                          "K_eq",
                          "H_plus"
                        ]
                      }
                    ]
                  }
                ]
              }
            }
          ]
        },
        "fe_ox": {
          "variables": {
            "k_low_pH": {
              "type": "parameter",
              "units": "s^-1",
              "default": 6.0,
              "description": "Rate constant for the Fe(III)-catalyzed S(IV) oxidation in the low-pH regime (pH 0-3.6), Eq. 7.92. Upstream MTK `@constants` value 6.0 s^-1. Mirrors fe.esm."
            },
            "H_plus": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 0.1,
              "description": "Hydrogen-ion concentration [H+] of the cloud droplet. Driven by SulfateFormation.fe_ox.H_plus ~ H_plus; re-typed parameter -> state. Default 0.1 mol/m^3."
            },
            "Fe_III": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 0.001,
              "description": "Dissolved Fe(III) concentration — the catalyst of this oxidation pathway. Driven by SulfateFormation.fe_ox.Fe_III ~ Fe_III; re-typed parameter -> state. Default 1.0e-3 mol/m^3."
            },
            "S_IV_total": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 0.001,
              "description": "Total dissolved S(IV) concentration — the substrate oxidized to S(VI). Driven by SulfateFormation.fe_ox.S_IV_total ~ S_IV_total; re-typed parameter -> state. Default 1.0e-3 mol/m^3."
            },
            "R_Fe": {
              "type": "unknown",
              "units": "mol/m^3/s",
              "description": "S(IV)->S(VI) oxidation rate by Fe(III)-catalyzed dissolved O2 (Eq. 7.92, low-pH regime): R_Fe = k_low_pH*[Fe(III)]*[S(IV)]/[H+]. NOTE: this standalone Fe-only rate is NOT summed into the model's R_total — the femn_ox subsystem already carries an Fe-only term, and using femn_ox avoids double-counting. fe_ox is retained for diagnostic comparison. Migrated equations-form (type: state + equation), not the observed-form used by the standalone fe.esm, because a composed model carries its relations as equations."
            }
          },
          "equations": [
            {
              "_comment": "Eq. 7.92 — Fe(III)-catalyzed S(IV) oxidation rate (low-pH regime). Inlined from fe.esm (SulfateFormationFe), with the output re-expressed in equations-form.",
              "lhs": "R_Fe",
              "rhs": {
                "op": "/",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      "k_low_pH",
                      "Fe_III",
                      "S_IV_total"
                    ]
                  },
                  "H_plus"
                ]
              }
            }
          ]
        },
        "mn_ox": {
          "variables": {
            "k0": {
              "type": "parameter",
              "units": "m^3/mol/s",
              "default": 1.0,
              "description": "Rate constant for the low-S(IV)-regime Mn(II)-catalyzed S(IV) oxidation (Eq. 7.101). Upstream MTK `@constants` value 1000.0/1000.0 = 1.0 — the literature value 1000 M^-1 s^-1 converted to SI. Mirrors mn.esm."
            },
            "Mn_II": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 0.001,
              "description": "Dissolved Mn(II) concentration — the transition-metal catalyst. Driven by SulfateFormation.mn_ox.Mn_II ~ Mn_II; re-typed parameter -> state. Default 1.0e-3 mol/m^3."
            },
            "S_IV_total": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 0.001,
              "description": "Total dissolved S(IV) concentration. Driven by SulfateFormation.mn_ox.S_IV_total ~ S_IV_total; re-typed parameter -> state. Default 1.0e-3 mol/m^3."
            },
            "R_Mn": {
              "type": "unknown",
              "units": "mol/m^3/s",
              "description": "S(IV)->S(VI) oxidation rate by the Mn(II)-catalyzed O2 pathway (Eq. 7.101): R_Mn = k0*[Mn(II)]*[S(IV)]. NOTE: this standalone Mn-only rate is NOT summed into R_total — femn_ox already carries an Mn-only term. mn_ox is retained for diagnostic comparison. Migrated equations-form (type: state + equation), not the observed-form used by the standalone mn.esm."
            }
          },
          "equations": [
            {
              "_comment": "Eq. 7.101 — Mn(II)-catalyzed S(IV) oxidation rate (low-S(IV) regime). Inlined from mn.esm (SulfateFormationMn), with the output re-expressed in equations-form.",
              "lhs": "R_Mn",
              "rhs": {
                "op": "*",
                "args": [
                  "k0",
                  "Mn_II",
                  "S_IV_total"
                ]
              }
            }
          ]
        },
        "femn_ox": {
          "variables": {
            "k_Mn": {
              "type": "parameter",
              "units": "m^3/mol/s",
              "default": 0.75,
              "description": "Rate constant for the Mn-only term of the Fe/Mn synergism rate law (Eq. 7.102). Upstream MTK `@constants` value 750.0/1000.0 = 0.75 — the literature value 750 M^-1 s^-1 converted to SI."
            },
            "k_Fe": {
              "type": "parameter",
              "units": "m^3/mol/s",
              "default": 2.6,
              "description": "Rate constant for the Fe-only term of the Fe/Mn synergism rate law (Eq. 7.102). Upstream MTK `@constants` value 2600.0/1000.0 = 2.6 — the literature value 2600 M^-1 s^-1 converted to SI."
            },
            "k_FeMn": {
              "type": "parameter",
              "units": "m^6/mol^2/s",
              "default": 10000.0,
              "description": "Rate constant for the synergistic Fe.Mn term of the Fe/Mn synergism rate law (Eq. 7.102). Upstream MTK `@constants` value 1.0e10/1.0e6 = 10000.0 — the literature value 1.0e10 M^-2 s^-1 converted to SI (1 M^-2 = 1e-6 (mol/m^3)^-2). The large coefficient represents the greatly enhanced oxidation when both Fe(III) and Mn(II) are present."
            },
            "Mn_II": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 0.001,
              "description": "Dissolved Mn(II) concentration. Driven by SulfateFormation.femn_ox.Mn_II ~ Mn_II; re-typed parameter -> state. Default 1.0e-3 mol/m^3."
            },
            "Fe_III": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 0.001,
              "description": "Dissolved Fe(III) concentration. Driven by SulfateFormation.femn_ox.Fe_III ~ Fe_III; re-typed parameter -> state. Default 1.0e-3 mol/m^3."
            },
            "S_IV_total": {
              "type": "unknown",
              "units": "mol/m^3",
              "default": 0.001,
              "description": "Total dissolved S(IV) concentration. Driven by SulfateFormation.femn_ox.S_IV_total ~ S_IV_total; re-typed parameter -> state. Default 1.0e-3 mol/m^3."
            },
            "R_Mn_term": {
              "type": "unknown",
              "units": "mol/m^3/s",
              "description": "Mn-only contribution to the Fe/Mn synergism rate (Eq. 7.102): k_Mn*[Mn(II)]*[S(IV)]."
            },
            "R_Fe_term": {
              "type": "unknown",
              "units": "mol/m^3/s",
              "description": "Fe-only contribution to the Fe/Mn synergism rate (Eq. 7.102): k_Fe*[Fe(III)]*[S(IV)]."
            },
            "R_synergy_term": {
              "type": "unknown",
              "units": "mol/m^3/s",
              "description": "Synergistic contribution to the Fe/Mn rate (Eq. 7.102): k_FeMn*[Mn(II)]*[Fe(III)]*[S(IV)]. The greatly enhanced channel that operates only when both transition metals are present; typically the largest of the three terms."
            },
            "R_FeMn": {
              "type": "unknown",
              "units": "mol/m^3/s",
              "description": "Total S(IV)->S(VI) oxidation rate with Fe/Mn synergism (Eq. 7.102): the sum of the Mn-only, Fe-only and synergistic terms. This is the Fe/Mn term used in the model's R_total (replacing the standalone fe_ox/mn_ox rates to avoid double-counting)."
            }
          },
          "equations": [
            {
              "_comment": "Eq. 7.102 — Mn-only term of the Fe/Mn synergism rate law.",
              "lhs": "R_Mn_term",
              "rhs": {
                "op": "*",
                "args": [
                  "k_Mn",
                  "Mn_II",
                  "S_IV_total"
                ]
              }
            },
            {
              "_comment": "Eq. 7.102 — Fe-only term of the Fe/Mn synergism rate law.",
              "lhs": "R_Fe_term",
              "rhs": {
                "op": "*",
                "args": [
                  "k_Fe",
                  "Fe_III",
                  "S_IV_total"
                ]
              }
            },
            {
              "_comment": "Eq. 7.102 — synergistic Fe.Mn term of the Fe/Mn synergism rate law.",
              "lhs": "R_synergy_term",
              "rhs": {
                "op": "*",
                "args": [
                  "k_FeMn",
                  "Mn_II",
                  "Fe_III",
                  "S_IV_total"
                ]
              }
            },
            {
              "_comment": "Eq. 7.102 — total Fe/Mn-synergism oxidation rate (sum of the three terms).",
              "lhs": "R_FeMn",
              "rhs": {
                "op": "+",
                "args": [
                  "R_Mn_term",
                  "R_Fe_term",
                  "R_synergy_term"
                ]
              }
            }
          ]
        }
      },
      "equations": [
        {
          "_comment": "Coupling equation — feed the top-level input SO2_aq into the o3_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.o3_ox.SO2_aq",
          "rhs": "SO2_aq"
        },
        {
          "_comment": "Coupling equation — feed the top-level input HSO3_minus into the o3_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.o3_ox.HSO3_minus",
          "rhs": "HSO3_minus"
        },
        {
          "_comment": "Coupling equation — feed the top-level input SO3_2minus into the o3_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.o3_ox.SO3_2minus",
          "rhs": "SO3_2minus"
        },
        {
          "_comment": "Coupling equation — feed the top-level input O3_aq into the o3_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.o3_ox.O3_aq",
          "rhs": "O3_aq"
        },
        {
          "_comment": "Coupling equation — feed the top-level input H_plus into the h2o2_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.h2o2_ox.H_plus",
          "rhs": "H_plus"
        },
        {
          "_comment": "Coupling equation — feed the top-level input H2O2_aq into the h2o2_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.h2o2_ox.H2O2_aq",
          "rhs": "H2O2_aq"
        },
        {
          "_comment": "Coupling equation — feed the top-level input HSO3_minus into the h2o2_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.h2o2_ox.HSO3_minus",
          "rhs": "HSO3_minus"
        },
        {
          "_comment": "Coupling equation — feed the top-level input H_plus into the fe_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.fe_ox.H_plus",
          "rhs": "H_plus"
        },
        {
          "_comment": "Coupling equation — feed the top-level input Fe_III into the fe_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.fe_ox.Fe_III",
          "rhs": "Fe_III"
        },
        {
          "_comment": "Coupling equation — feed the top-level input S_IV_total into the fe_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.fe_ox.S_IV_total",
          "rhs": "S_IV_total"
        },
        {
          "_comment": "Coupling equation — feed the top-level input Mn_II into the mn_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.mn_ox.Mn_II",
          "rhs": "Mn_II"
        },
        {
          "_comment": "Coupling equation — feed the top-level input S_IV_total into the mn_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.mn_ox.S_IV_total",
          "rhs": "S_IV_total"
        },
        {
          "_comment": "Coupling equation — feed the top-level input Mn_II into the femn_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.femn_ox.Mn_II",
          "rhs": "Mn_II"
        },
        {
          "_comment": "Coupling equation — feed the top-level input Fe_III into the femn_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.femn_ox.Fe_III",
          "rhs": "Fe_III"
        },
        {
          "_comment": "Coupling equation — feed the top-level input S_IV_total into the femn_ox subsystem.",
          "lhs": "CloudChemistryFixedpH.sulfate.femn_ox.S_IV_total",
          "rhs": "S_IV_total"
        },
        {
          "_comment": "Total S(IV) oxidation rate — sum of the O3, H2O2 and Fe/Mn-synergism pathway rates. The fe_ox and mn_ox standalone rates are excluded: femn_ox already includes Fe-only and Mn-only terms, so using it avoids double-counting (upstream comment).",
          "lhs": "R_total",
          "rhs": {
            "op": "+",
            "args": [
              "CloudChemistryFixedpH.sulfate.o3_ox.R_O3",
              "CloudChemistryFixedpH.sulfate.h2o2_ox.R_H2O2",
              "CloudChemistryFixedpH.sulfate.femn_ox.R_FeMn"
            ]
          }
        },
        {
          "_comment": "Sulfate production equals the S(IV) oxidation rate.",
          "lhs": "S_VI_production",
          "rhs": "R_total"
        },
        {
          "_comment": "Liquid water volume ratio (dimensionless): w_L = rho_w_inv * L.",
          "lhs": "w_L",
          "rhs": {
            "op": "*",
            "args": [
              "rho_w_inv",
              "L"
            ]
          }
        },
        {
          "_comment": "Eq. 7.75 — rate conversion to ppb/hr: R_ppb_hr = ppb_factor * s_per_hr * w_L * R_gas * T * R_total / p_total.",
          "lhs": "R_ppb_hr",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "*",
                "args": [
                  "ppb_factor",
                  "s_per_hr",
                  "w_L",
                  "R_gas",
                  "T",
                  "R_total"
                ]
              },
              "p_total"
            ]
          }
        },
        {
          "_comment": "Eq. 7.76 — rate conversion to %/hr: R_percent_hr = pct_factor * s_per_hr * R_total * w_L * R_gas * T / (p_total * xi_SO2).",
          "lhs": "R_percent_hr",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "*",
                "args": [
                  "pct_factor",
                  "s_per_hr",
                  "R_total",
                  "w_L",
                  "R_gas",
                  "T"
                ]
              },
              {
                "op": "*",
                "args": [
                  "p_total",
                  "xi_SO2"
                ]
              }
            ]
          }
        },
        {
          "_comment": "Eq. 7.78 — SO2 lifetime: tau_SO2 = xi_SO2 * p_total / (w_L * R_gas * T * R_total).",
          "lhs": "tau_SO2",
          "rhs": {
            "op": "/",
            "args": [
              {
                "op": "*",
                "args": [
                  "xi_SO2",
                  "p_total"
                ]
              },
              {
                "op": "*",
                "args": [
                  "w_L",
                  "R_gas",
                  "T",
                  "R_total"
                ]
              }
            ]
          }
        }
      ]
    }
  },
  "equations": [
    {
      "lhs": "H_plus",
      "rhs": {
        "op": "*",
        "args": [
          "C_ref",
          {
            "op": "^",
            "args": [
              10,
              {
                "op": "*",
                "args": [
                  -1,
                  "pH_input"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "CloudChemistryFixedpH.water_eq.T",
      "rhs": "T"
    },
    {
      "lhs": "CloudChemistryFixedpH.water_eq.H_plus",
      "rhs": "H_plus"
    },
    {
      "lhs": "CloudChemistryFixedpH.co2_eq.T",
      "rhs": "T"
    },
    {
      "lhs": "CloudChemistryFixedpH.co2_eq.H_plus",
      "rhs": "H_plus"
    },
    {
      "lhs": "CloudChemistryFixedpH.co2_eq.p_CO2",
      "rhs": "p_CO2"
    },
    {
      "lhs": "CloudChemistryFixedpH.so2_eq.T",
      "rhs": "T"
    },
    {
      "lhs": "CloudChemistryFixedpH.so2_eq.H_plus",
      "rhs": "H_plus"
    },
    {
      "lhs": "CloudChemistryFixedpH.so2_eq.p_SO2",
      "rhs": "p_SO2"
    },
    {
      "lhs": "CloudChemistryFixedpH.nh3_eq.T",
      "rhs": "T"
    },
    {
      "lhs": "CloudChemistryFixedpH.nh3_eq.H_plus",
      "rhs": "H_plus"
    },
    {
      "lhs": "CloudChemistryFixedpH.nh3_eq.p_NH3",
      "rhs": "p_NH3"
    },
    {
      "lhs": "CloudChemistryFixedpH.hno3_eq.T",
      "rhs": "T"
    },
    {
      "lhs": "CloudChemistryFixedpH.hno3_eq.H_plus",
      "rhs": "H_plus"
    },
    {
      "lhs": "CloudChemistryFixedpH.hno3_eq.p_HNO3",
      "rhs": "p_HNO3"
    },
    {
      "lhs": "CloudChemistryFixedpH.h2o2_eq.T",
      "rhs": "T"
    },
    {
      "lhs": "CloudChemistryFixedpH.h2o2_eq.H_plus",
      "rhs": "H_plus"
    },
    {
      "lhs": "CloudChemistryFixedpH.h2o2_eq.p_H2O2",
      "rhs": "p_H2O2"
    },
    {
      "lhs": "CloudChemistryFixedpH.o3_eq.T",
      "rhs": "T"
    },
    {
      "lhs": "CloudChemistryFixedpH.o3_eq.p_O3",
      "rhs": "p_O3"
    },
    {
      "lhs": "CloudChemistryFixedpH.sulfate.T",
      "rhs": "T"
    },
    {
      "lhs": "CloudChemistryFixedpH.sulfate.H_plus",
      "rhs": "H_plus"
    },
    {
      "lhs": "CloudChemistryFixedpH.sulfate.SO2_aq",
      "rhs": "SO2_aq"
    },
    {
      "lhs": "CloudChemistryFixedpH.sulfate.HSO3_minus",
      "rhs": "HSO3_minus"
    },
    {
      "lhs": "CloudChemistryFixedpH.sulfate.SO3_2minus",
      "rhs": "SO3_2minus"
    },
    {
      "lhs": "CloudChemistryFixedpH.sulfate.S_IV_total",
      "rhs": "S_IV_total"
    },
    {
      "lhs": "CloudChemistryFixedpH.sulfate.O3_aq",
      "rhs": "O3_aq"
    },
    {
      "lhs": "CloudChemistryFixedpH.sulfate.H2O2_aq",
      "rhs": "H2O2_aq"
    },
    {
      "lhs": "CloudChemistryFixedpH.sulfate.Fe_III",
      "rhs": "Fe_III"
    },
    {
      "lhs": "CloudChemistryFixedpH.sulfate.Mn_II",
      "rhs": "Mn_II"
    },
    {
      "lhs": "CloudChemistryFixedpH.sulfate.L",
      "rhs": "L"
    },
    {
      "lhs": "CloudChemistryFixedpH.sulfate.xi_SO2",
      "rhs": "xi_SO2"
    },
    {
      "lhs": "OH_minus",
      "rhs": "CloudChemistryFixedpH.water_eq.OH_minus"
    },
    {
      "lhs": "SO2_aq",
      "rhs": "CloudChemistryFixedpH.so2_eq.SO2_aq"
    },
    {
      "lhs": "HSO3_minus",
      "rhs": "CloudChemistryFixedpH.so2_eq.HSO3_minus"
    },
    {
      "lhs": "SO3_2minus",
      "rhs": "CloudChemistryFixedpH.so2_eq.SO3_2minus"
    },
    {
      "lhs": "S_IV_total",
      "rhs": "CloudChemistryFixedpH.so2_eq.S_IV_total"
    },
    {
      "lhs": "H2O2_aq",
      "rhs": "CloudChemistryFixedpH.h2o2_eq.H2O2_aq"
    },
    {
      "lhs": "O3_aq",
      "rhs": "CloudChemistryFixedpH.o3_eq.O3_aq"
    },
    {
      "lhs": "R_total",
      "rhs": "CloudChemistryFixedpH.sulfate.R_total"
    },
    {
      "lhs": "R_O3",
      "rhs": "CloudChemistryFixedpH.sulfate.o3_ox.R_O3"
    },
    {
      "lhs": "R_H2O2",
      "rhs": "CloudChemistryFixedpH.sulfate.h2o2_ox.R_H2O2"
    },
    {
      "lhs": "R_FeMn",
      "rhs": "CloudChemistryFixedpH.sulfate.femn_ox.R_FeMn"
    }
  ],
  "tests": [
    {
      "id": "ph_to_hplus_conversion",
      "description": "Verifies the core equation H_plus = C_ref * 10^(-pH_input) at two pH values. pH 4.0 → H_plus = 0.1 mol/m³ (acidic, typical polluted cloud); pH 7.0 → H_plus = 1e-4 mol/m³ (neutral). The 1000× C_ref factor converts from molarity to mol/m³.",
      "parameter_overrides": {
        "pH_input": 4.0,
        "T": 298.0
      },
      "time_span": {
        "start": 0.0,
        "end": 1.0
      },
      "assertions": [
        {
          "variable": "CloudChemistryFixedpH.H_plus",
          "time": 0.0,
          "expected": 0.1
        }
      ]
    },
    {
      "id": "ph_neutral_hplus",
      "description": "pH 7.0 (neutral water): H_plus = 1000 * 10^-7 = 1e-4 mol/m³.",
      "parameter_overrides": {
        "pH_input": 7.0,
        "T": 298.0
      },
      "time_span": {
        "start": 0.0,
        "end": 1.0
      },
      "assertions": [
        {
          "variable": "CloudChemistryFixedpH.H_plus",
          "time": 0.0,
          "expected": 0.0001
        }
      ]
    },
    {
      "id": "water_equilibrium_acidic_298K",
      "description": "WaterEquilibrium at T = T_ref = 298.0 K (van't Hoff factor = 1): K_w = K_w_298 = 1e-8 mol²/m⁶. At pH 4 (H_plus = 0.1 mol/m³): OH_minus = K_w / H_plus = 1e-8 / 0.1 = 1e-7 mol/m³. Also checks the subsystem K_w variable via the dotted path.",
      "parameter_overrides": {
        "pH_input": 4.0,
        "T": 298.0
      },
      "time_span": {
        "start": 0.0,
        "end": 1.0
      },
      "assertions": [
        {
          "variable": "CloudChemistryFixedpH.H_plus",
          "time": 0.0,
          "expected": 0.1
        },
        {
          "variable": "CloudChemistryFixedpH.water_eq.K_w",
          "time": 0.0,
          "expected": 1e-08
        },
        {
          "variable": "CloudChemistryFixedpH.OH_minus",
          "time": 0.0,
          "expected": 1e-07
        }
      ]
    },
    {
      "id": "so2_equilibrium_pH4_298K",
      "description": "SO2Equilibria at T = 298.0 K (van't Hoff factors = 1) and pH 4 (H_plus = 0.1 mol/m³). At 1 ppb SO2 (p_SO2 = 1.01325e-4 Pa): SO2_aq = H_SO2_298 * p_SO2 = 1.23e-6 mol/m³, HSO3_minus = K_s1 * SO2_aq / H_plus = 1.599e-4 mol/m³ (bisulfite dominates at pH 4), SO3_2minus = K_s2 * HSO3_minus / H_plus = 1.055e-7 mol/m³ (trace), S_IV_total ≈ 1.612e-4 mol/m³. Confirms SO2 equilibrium wiring from so2_eq to top-level variables.",
      "parameter_overrides": {
        "pH_input": 4.0,
        "T": 298.0
      },
      "time_span": {
        "start": 0.0,
        "end": 1.0
      },
      "assertions": [
        {
          "variable": "CloudChemistryFixedpH.SO2_aq",
          "time": 0.0,
          "expected": 1.23e-06,
          "tolerance": {
            "rel": 0.0001
          }
        },
        {
          "variable": "CloudChemistryFixedpH.HSO3_minus",
          "time": 0.0,
          "expected": 0.0001599,
          "tolerance": {
            "rel": 0.0001
          }
        },
        {
          "variable": "CloudChemistryFixedpH.SO3_2minus",
          "time": 0.0,
          "expected": 1.05534e-07,
          "tolerance": {
            "rel": 0.0001
          }
        },
        {
          "variable": "CloudChemistryFixedpH.S_IV_total",
          "time": 0.0,
          "expected": 0.000161236,
          "tolerance": {
            "rel": 0.0001
          }
        }
      ]
    },
    {
      "id": "h2o2_o3_dissolution_298K",
      "description": "H2O2 and O3 dissolution at T = 298.0 K. At 1 ppb H2O2 (p_H2O2 = 1.01325e-4 Pa): H2O2_aq = H_H2O2_298 * p_H2O2 ≈ 0.1 mol/m³ (H2O2 is highly soluble). At 50 ppb O3 (p_O3 = 5.066e-3 Pa): O3_aq = H_O3_298 * p_O3 ≈ 5.5e-7 mol/m³ (O3 is sparingly soluble). Both verified through top-level aliases.",
      "parameter_overrides": {
        "pH_input": 4.0,
        "T": 298.0
      },
      "time_span": {
        "start": 0.0,
        "end": 1.0
      },
      "assertions": [
        {
          "variable": "CloudChemistryFixedpH.H2O2_aq",
          "time": 0.0,
          "expected": 0.1,
          "tolerance": {
            "rel": 0.001
          }
        },
        {
          "variable": "CloudChemistryFixedpH.O3_aq",
          "time": 0.0,
          "expected": 5.5e-07,
          "tolerance": {
            "rel": 0.001
          }
        }
      ]
    },
    {
      "id": "oxidation_rates_pH4_298K",
      "description": "Sulfate formation rates at T=298 K, pH 4, 1 ppb SO2, 1 ppb H2O2, 50 ppb O3, Fe_III=Mn_II=1e-3 mol/m³. R_O3 = (k0*SO2_aq + k1*HSO3_minus + k2*SO3_2minus)*O3_aq ≈ 1.196e-7 mol/m³/s (O3 pathway, moderate); R_H2O2 = k*H_plus*H2O2_aq*HSO3_minus/(1+K_eq*H_plus) ≈ 1.198e-4 mol/m³/s (H2O2 pathway dominates); R_FeMn ≈ 2.152e-6 mol/m³/s (Fe/Mn synergism). R_total = R_O3 + R_H2O2 + R_FeMn ≈ 1.220e-4 mol/m³/s.",
      "parameter_overrides": {
        "pH_input": 4.0,
        "T": 298.0
      },
      "time_span": {
        "start": 0.0,
        "end": 1.0
      },
      "assertions": [
        {
          "variable": "CloudChemistryFixedpH.R_O3",
          "time": 0.0,
          "expected": 1.196e-07,
          "tolerance": {
            "rel": 0.001
          }
        },
        {
          "variable": "CloudChemistryFixedpH.R_H2O2",
          "time": 0.0,
          "expected": 0.0001198,
          "tolerance": {
            "rel": 0.001
          }
        },
        {
          "variable": "CloudChemistryFixedpH.R_FeMn",
          "time": 0.0,
          "expected": 2.152e-06,
          "tolerance": {
            "rel": 0.001
          }
        },
        {
          "variable": "CloudChemistryFixedpH.R_total",
          "time": 0.0,
          "expected": 0.000122,
          "tolerance": {
            "rel": 0.001
          }
        }
      ]
    },
    {
      "id": "h2o2_pathway_isolation",
      "description": "Isolate H2O2 pathway by zeroing Fe_III and Mn_II: R_FeMn vanishes. With O3_aq also effectively zero at p_O3=0, R_total = R_H2O2 only. Confirms that the FeMn synergism route is properly excluded when metals are absent.",
      "parameter_overrides": {
        "pH_input": 4.0,
        "T": 298.0,
        "Fe_III": 0.0,
        "Mn_II": 0.0,
        "p_O3": 0.0
      },
      "time_span": {
        "start": 0.0,
        "end": 1.0
      },
      "assertions": [
        {
          "variable": "CloudChemistryFixedpH.R_FeMn",
          "time": 0.0,
          "expected": 0.0,
          "tolerance": {
            "abs": 1e-15
          }
        },
        {
          "variable": "CloudChemistryFixedpH.R_O3",
          "time": 0.0,
          "expected": 0.0,
          "tolerance": {
            "abs": 1e-15
          }
        },
        {
          "variable": "CloudChemistryFixedpH.R_H2O2",
          "time": 0.0,
          "expected": 0.0001198,
          "tolerance": {
            "rel": 0.001
          }
        },
        {
          "variable": "CloudChemistryFixedpH.R_total",
          "time": 0.0,
          "expected": 0.0001198,
          "tolerance": {
            "rel": 0.001
          }
        }
      ]
    }
  ]
}
```

</details>
