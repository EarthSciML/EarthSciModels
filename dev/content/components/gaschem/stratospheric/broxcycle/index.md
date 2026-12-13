---
title: "BrOxCycle"
slug: "broxcycle"
domains: ["gaschem"]
component_types: ["model"]
subdomains: ["stratospheric"]
domain: "gaschem"
subdomain: "stratospheric"
component_type: "model"
esm_version: "1.0.0"
esm_path: "components/gaschem/stratospheric/brox_cycle.esm"
reference: "Seinfeld, J. H., & Pandis, S. N. (2006). Atmospheric Chemistry and Physics: From Air Pollution to Climate Change, 2nd ed. Wiley. Chapter 5, §5.5.2 (Stratospheric Bromine Chemistry — Page 166); reservoir-species note Page 169; rate-coefficient Tables B.1 and B.2."
description: "Stratospheric bromine catalytic ozone-destruction cycle (BrOx). Three ODEs (Br, BrO, HOBr) and two algebraic family identities (BrOx = Br + BrO; Bry = Br + BrO + HOBr). Reactions: Br + O3 → BrO + O2 (Arrhenius); BrO + O → Br + O2; BrO + ClO → Br + Cl + O2 (constant rate); BrO + HO2 → HOBr + O2; HOBr + hν → OH + Br (photolysis). Unlike chlorine, bromine has no stable HBr reservoir because Br + CH4 is endothermic (Seinfeld & Pandis Page 169). Bromine is approximately 50× more effective than chlorine in destroying ozone on an atom-for-atom basis. Migrated from GasChem.jl@8c12c048 src/StratosphericChemistry.jl:390 (`BrOxCycle` @component). Rate coefficients converted CGS → SI: cm³/molec/s × 1e-6 → m³/s."
tags: ["gaschem", "stratospheric", "model", "ozone-destruction", "bromine", "halogen-chemistry", "catalytic-cycle", "seinfeld-pandis"]
---

## Description

Stratospheric bromine catalytic ozone-destruction cycle (BrOx). Three ODEs (Br, BrO, HOBr) and two algebraic family identities (BrOx = Br + BrO; Bry = Br + BrO + HOBr). Reactions: Br + O3 → BrO + O2 (Arrhenius); BrO + O → Br + O2; BrO + ClO → Br + Cl + O2 (constant rate); BrO + HO2 → HOBr + O2; HOBr + hν → OH + Br (photolysis). Unlike chlorine, bromine has no stable HBr reservoir because Br + CH4 is endothermic (Seinfeld & Pandis Page 169). Bromine is approximately 50× more effective than chlorine in destroying ozone on an atom-for-atom basis. Migrated from GasChem.jl@8c12c048 src/StratosphericChemistry.jl:390 (`BrOxCycle` @component). Rate coefficients converted CGS → SI: cm³/molec/s × 1e-6 → m³/s.

## Reference

_source_ref: GasChem.jl@8c12c048482b515fb8eb2110bf8ab4b4f4e71309:src/StratosphericChemistry.jl:390
Upstream `BrOxCycle` is an MTK `@component` with 5 equations: 3 differential ODEs for Br, BrO, HOBr and 2 algebraic family identities for BrOx and Bry.

The three ODE balances encode (Seinfeld & Pandis §5.5.2, Page 166):
  d[Br]/dt   = -k_Br_O3[Br][O3] + k_BrO_O[BrO][O] + k_BrO_ClO[BrO][ClO] + j_HOBr[HOBr]
  d[BrO]/dt  = +k_Br_O3[Br][O3] - k_BrO_O[BrO][O] - k_BrO_ClO[BrO][ClO] - k_BrO_HO2[BrO][HO2]
  d[HOBr]/dt = +k_BrO_HO2[BrO][HO2] - j_HOBr[HOBr]

The family identities:
  BrOx ≡ Br + BrO
  Bry  ≡ Br + BrO + HOBr   (total inorganic bromine — conserved)

Rate coefficients (all are temperature-only or constant; CGS → SI by × 1e-6):
  k_Br_O3   = 1.7e-17 × exp(-800/T)  m³/s   (Arrhenius)
  k_BrO_O   = 5.0e-17                m³/s   (constant)
  k_BrO_ClO = 2.0e-18                m³/s   (constant)
  k_BrO_HO2 = 4.0e-17                m³/s   (constant)

Observability classification: the 3 ODE states (Br, BrO, HOBr) are integrated; the 2 algebraic states (BrOx, Bry) are observed identities the runner can recover from the integrated state.

Conservation: Bry is exactly conserved by construction — the production and loss terms cancel pairwise. Bry conservation is a hard physical invariant of the cycle and is one of the test cases.

Tolerance rationale (model-level rel=1.0e-6): the upstream Bry conservation test at GasChem.jl test/StratosphericChemistry_test.jl:312 asserts rtol=1e-6 over t=0..1 s. Tightening below that would over-promise relative to the upstream contract; loosening above would weaken the conservation gate. Per-assertion overrides use abs floors for low-magnitude Br values (post-depletion Br falls to ~1e9 m⁻³, where Tsit5 ↔ Rosenbrock23 step-adaptation noise on a stiff state crosses the relative-tolerance threshold)._

## Variables

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `Br` | `m^-3` | `100000000000.0` | Br atom number density (1e5 molec/cm³ × 1e6) |
| `BrO` | `m^-3` | `1000000000000.0` | BrO number density (1e6 molec/cm³ × 1e6) |
| `HOBr` | `m^-3` | `1000000000000.0` | HOBr number density (1e6 molec/cm³ × 1e6) |

## Parameters

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `T` | `K` | `227.0` | Temperature (default: \~227 K stratospheric mid-latitude) |
| `j_HOBr` | `s^-1` | `0.001` | HOBr photolysis rate |
| `O` | `m^-3` | `10000000000000.0` | Atomic oxygen number density (1e7 molec/cm³ × 1e6) |
| `O3` | `m^-3` | `3e+18` | Ozone number density (3e12 molec/cm³ × 1e6) |
| `ClO` | `m^-3` | `10000000000000.0` | ClO number density (1e7 molec/cm³ × 1e6) |
| `HO2` | `m^-3` | `10000000000000.0` | HO2 number density (1e7 molec/cm³ × 1e6) |
| `k_Br_O3_A` | `m^3/s` | `1.7e-17` | Pre-factor for Br + O3 → BrO + O2 (1.7e-11 cm³/molec/s × 1e-6; Table B.1) |
| `C_Br_O3` | `K` | `-800.0` | Activation temperature for Br + O3 (k = A·exp(C/T)) |
| `k_BrO_O_c` | `m^3/s` | `5e-17` | BrO + O → Br + O2 rate (5e-11 cm³/molec/s × 1e-6) |
| `k_BrO_ClO_c` | `m^3/s` | `2e-18` | BrO + ClO → Br + Cl + O2 rate (2e-12 cm³/molec/s × 1e-6) |
| `k_BrO_HO2_c` | `m^3/s` | `4e-17` | BrO + HO2 → HOBr + O2 rate (4e-11 cm³/molec/s × 1e-6) |

## Observed

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `BrOx` | `m^-3` |  | BrOx family ≡ Br + BrO |
| `Bry` | `m^-3` |  | Bry family ≡ Br + BrO + HOBr (total inorganic bromine — conserved) |

## Observed expressions

$$
BrOx = BrO + Br
$$
_BrOx family ≡ Br + BrO_

$$
Bry = BrO + Br + HOBr
$$
_Bry family ≡ Br + BrO + HOBr (total inorganic bromine — conserved)_

## Equations

$$
\mathrm{D}\left(Br\right) = BrO \cdot ClO \cdot k_{BrO\,ClO\,c} + BrO \cdot O \cdot k_{BrO\,O\,c} + \left(-1\right) \cdot k_{Br\,O3\,A} \cdot Br \cdot O3 \cdot e^{\frac{C_{Br\,O3}}{T}} + j_{HOBr} \cdot HOBr
$$

$$
\mathrm{D}\left(BrO\right) = \left(-1\right) \cdot BrO \cdot ClO \cdot k_{BrO\,ClO\,c} + \left(-1\right) \cdot BrO \cdot HO2 \cdot k_{BrO\,HO2\,c} + \left(-1\right) \cdot BrO \cdot O \cdot k_{BrO\,O\,c} + k_{Br\,O3\,A} \cdot Br \cdot O3 \cdot e^{\frac{C_{Br\,O3}}{T}}
$$

$$
\mathrm{D}\left(HOBr\right) = BrO \cdot HO2 \cdot k_{BrO\,HO2\,c} + \left(-1\right) \cdot j_{HOBr} \cdot HOBr
$$

## Analyses

### default_brox_trajectory

Default 1-hour BrOx-cycle trajectory at canonical stratospheric mid-latitude conditions (T=227 K, O3=3e18 m⁻³, HO2=ClO=O=1e13 m⁻³, j\_HOBr=1e-3 s⁻¹). Reproduces the canonical run shape of the upstream `BrOx Cycle Integration` test (GasChem.jl test/StratosphericChemistry\_test.jl:204-222): Br depletes by \~2 orders of magnitude in \~10 s as it converts to BrO; BrO grows monotonically to \~1.5e12 m⁻³ by 1 h; HOBr decays slowly via photolysis from 1e12 to 6e11 m⁻³.

**Time span:** 0.0 → 3600.0

![BrO concentration vs time — the dominant BrOx-family member at steady state.](/plots/gaschem/stratospheric/broxcycle/default_brox_trajectory-brox_species_vs_time.png)

![HOBr photolytic decay over 1 hour with j_HOBr = 1e-3 s⁻¹ — characteristic e-folding time ≈ 1000 s.](/plots/gaschem/stratospheric/broxcycle/default_brox_trajectory-hobr_decay_vs_time.png)

### temperature_sensitivity_sweep

Sweep stratospheric temperature from 200 K (polar lower stratosphere) to 260 K (tropical lower stratosphere) at default O3/HO2/ClO/O/j\_HOBr. The only T-dependent rate is k\_Br\_O3 = 1.7e-17·exp(-800/T) (Arrhenius). Faster Br + O3 at warmer T tips the BrO-vs-Br steady-state ratio toward BrO and accelerates the initial Br depletion. Useful for inspecting the dominant rate's temperature sensitivity without setting up a full latitudinal sweep.

**Time span:** 0.0 → 3600.0

**Swept over:** `T`

![Steady-state Br after 1 hour vs temperature — declines with warmer T as k_Br_O3 increases.](/plots/gaschem/stratospheric/broxcycle/temperature_sensitivity_sweep-br_steady_vs_T.png)

![Steady-state BrO after 1 hour vs temperature — grows with warmer T (Br converts more readily to BrO).](/plots/gaschem/stratospheric/broxcycle/temperature_sensitivity_sweep-bro_steady_vs_T.png)

### ho2_sensitivity_sweep

Sweep HO2 from clean-air levels (1e11 m⁻³, \~4 ppt) to polluted/perturbed levels (1e14 m⁻³, \~4 ppb) at default conditions. Higher HO2 drains BrO into HOBr faster (k\_BrO\_HO2·BrO·HO2 channel), partitioning more of the Bry budget into the HOBr reservoir. The plot shows the HOBr-to-BrO partitioning curve — useful for assessing how stratospheric HO2 variability influences the bromine reservoir.

**Time span:** 0.0 → 3600.0

**Swept over:** `HO2`

![HOBr at t=3600 s vs HO2 abundance — direct measure of the HOBr reservoir's HO2 sensitivity.](/plots/gaschem/stratospheric/broxcycle/ho2_sensitivity_sweep-hobr_vs_ho2.png)

## Raw .esm

<details><summary>Raw .esm JSON (this component)</summary>

```json
{
  "reference": {
    "notes": "source_ref: GasChem.jl@8c12c048482b515fb8eb2110bf8ab4b4f4e71309:src/StratosphericChemistry.jl:390\nUpstream `BrOxCycle` is an MTK `@component` with 5 equations: 3 differential ODEs for Br, BrO, HOBr and 2 algebraic family identities for BrOx and Bry.\n\nThe three ODE balances encode (Seinfeld & Pandis §5.5.2, Page 166):\n  d[Br]/dt   = -k_Br_O3[Br][O3] + k_BrO_O[BrO][O] + k_BrO_ClO[BrO][ClO] + j_HOBr[HOBr]\n  d[BrO]/dt  = +k_Br_O3[Br][O3] - k_BrO_O[BrO][O] - k_BrO_ClO[BrO][ClO] - k_BrO_HO2[BrO][HO2]\n  d[HOBr]/dt = +k_BrO_HO2[BrO][HO2] - j_HOBr[HOBr]\n\nThe family identities:\n  BrOx ≡ Br + BrO\n  Bry  ≡ Br + BrO + HOBr   (total inorganic bromine — conserved)\n\nRate coefficients (all are temperature-only or constant; CGS → SI by × 1e-6):\n  k_Br_O3   = 1.7e-17 × exp(-800/T)  m³/s   (Arrhenius)\n  k_BrO_O   = 5.0e-17                m³/s   (constant)\n  k_BrO_ClO = 2.0e-18                m³/s   (constant)\n  k_BrO_HO2 = 4.0e-17                m³/s   (constant)\n\nObservability classification: the 3 ODE states (Br, BrO, HOBr) are integrated; the 2 algebraic states (BrOx, Bry) are observed identities the runner can recover from the integrated state.\n\nConservation: Bry is exactly conserved by construction — the production and loss terms cancel pairwise. Bry conservation is a hard physical invariant of the cycle and is one of the test cases.\n\nTolerance rationale (model-level rel=1.0e-6): the upstream Bry conservation test at GasChem.jl test/StratosphericChemistry_test.jl:312 asserts rtol=1e-6 over t=0..1 s. Tightening below that would over-promise relative to the upstream contract; loosening above would weaken the conservation gate. Per-assertion overrides use abs floors for low-magnitude Br values (post-depletion Br falls to ~1e9 m⁻³, where Tsit5 ↔ Rosenbrock23 step-adaptation noise on a stiff state crosses the relative-tolerance threshold)."
  },
  "tolerance": {
    "rel": 1e-06
  },
  "variables": {
    "T": {
      "type": "parameter",
      "units": "K",
      "default": 227.0,
      "description": "Temperature (default: ~227 K stratospheric mid-latitude)"
    },
    "j_HOBr": {
      "type": "parameter",
      "units": "s^-1",
      "default": 0.001,
      "description": "HOBr photolysis rate"
    },
    "O": {
      "type": "parameter",
      "units": "m^-3",
      "default": 10000000000000.0,
      "description": "Atomic oxygen number density (1e7 molec/cm³ × 1e6)"
    },
    "O3": {
      "type": "parameter",
      "units": "m^-3",
      "default": 3e+18,
      "description": "Ozone number density (3e12 molec/cm³ × 1e6)"
    },
    "ClO": {
      "type": "parameter",
      "units": "m^-3",
      "default": 10000000000000.0,
      "description": "ClO number density (1e7 molec/cm³ × 1e6)"
    },
    "HO2": {
      "type": "parameter",
      "units": "m^-3",
      "default": 10000000000000.0,
      "description": "HO2 number density (1e7 molec/cm³ × 1e6)"
    },
    "k_Br_O3_A": {
      "type": "parameter",
      "units": "m^3/s",
      "default": 1.7e-17,
      "description": "Pre-factor for Br + O3 → BrO + O2 (1.7e-11 cm³/molec/s × 1e-6; Table B.1)"
    },
    "C_Br_O3": {
      "type": "parameter",
      "units": "K",
      "default": -800.0,
      "description": "Activation temperature for Br + O3 (k = A·exp(C/T))"
    },
    "k_BrO_O_c": {
      "type": "parameter",
      "units": "m^3/s",
      "default": 5e-17,
      "description": "BrO + O → Br + O2 rate (5e-11 cm³/molec/s × 1e-6)"
    },
    "k_BrO_ClO_c": {
      "type": "parameter",
      "units": "m^3/s",
      "default": 2e-18,
      "description": "BrO + ClO → Br + Cl + O2 rate (2e-12 cm³/molec/s × 1e-6)"
    },
    "k_BrO_HO2_c": {
      "type": "parameter",
      "units": "m^3/s",
      "default": 4e-17,
      "description": "BrO + HO2 → HOBr + O2 rate (4e-11 cm³/molec/s × 1e-6)"
    },
    "Br": {
      "type": "unknown",
      "units": "m^-3",
      "default": 100000000000.0,
      "description": "Br atom number density (1e5 molec/cm³ × 1e6)"
    },
    "BrO": {
      "type": "unknown",
      "units": "m^-3",
      "default": 1000000000000.0,
      "description": "BrO number density (1e6 molec/cm³ × 1e6)"
    },
    "HOBr": {
      "type": "unknown",
      "units": "m^-3",
      "default": 1000000000000.0,
      "description": "HOBr number density (1e6 molec/cm³ × 1e6)"
    },
    "BrOx": {
      "type": "unknown",
      "units": "m^-3",
      "description": "BrOx family ≡ Br + BrO"
    },
    "Bry": {
      "type": "unknown",
      "units": "m^-3",
      "description": "Bry family ≡ Br + BrO + HOBr (total inorganic bromine — conserved)"
    }
  },
  "equations": [
    {
      "lhs": {
        "op": "D",
        "wrt": "t",
        "args": [
          "Br"
        ]
      },
      "rhs": {
        "op": "+",
        "args": [
          {
            "op": "*",
            "args": [
              "BrO",
              "ClO",
              "k_BrO_ClO_c"
            ]
          },
          {
            "op": "*",
            "args": [
              "BrO",
              "O",
              "k_BrO_O_c"
            ]
          },
          {
            "op": "*",
            "args": [
              -1,
              "k_Br_O3_A",
              "Br",
              "O3",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "/",
                    "args": [
                      "C_Br_O3",
                      "T"
                    ]
                  }
                ]
              }
            ]
          },
          {
            "op": "*",
            "args": [
              "j_HOBr",
              "HOBr"
            ]
          }
        ]
      }
    },
    {
      "lhs": {
        "op": "D",
        "wrt": "t",
        "args": [
          "BrO"
        ]
      },
      "rhs": {
        "op": "+",
        "args": [
          {
            "op": "*",
            "args": [
              -1,
              "BrO",
              "ClO",
              "k_BrO_ClO_c"
            ]
          },
          {
            "op": "*",
            "args": [
              -1,
              "BrO",
              "HO2",
              "k_BrO_HO2_c"
            ]
          },
          {
            "op": "*",
            "args": [
              -1,
              "BrO",
              "O",
              "k_BrO_O_c"
            ]
          },
          {
            "op": "*",
            "args": [
              "k_Br_O3_A",
              "Br",
              "O3",
              {
                "op": "exp",
                "args": [
                  {
                    "op": "/",
                    "args": [
                      "C_Br_O3",
                      "T"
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
      "lhs": {
        "op": "D",
        "wrt": "t",
        "args": [
          "HOBr"
        ]
      },
      "rhs": {
        "op": "+",
        "args": [
          {
            "op": "*",
            "args": [
              "BrO",
              "HO2",
              "k_BrO_HO2_c"
            ]
          },
          {
            "op": "*",
            "args": [
              -1,
              "j_HOBr",
              "HOBr"
            ]
          }
        ]
      }
    },
    {
      "lhs": "BrOx",
      "rhs": {
        "op": "+",
        "args": [
          "BrO",
          "Br"
        ]
      }
    },
    {
      "lhs": "Bry",
      "rhs": {
        "op": "+",
        "args": [
          "BrO",
          "Br",
          "HOBr"
        ]
      }
    }
  ],
  "tests": [
    {
      "id": "defaults_initial_state",
      "description": "At t=0 with canonical stratospheric defaults (T=227 K, O3=3e18, HO2=1e13, ClO=1e13, O=1e13, j_HOBr=1e-3 s⁻¹), the three integrated states (Br, BrO, HOBr) take their declared defaults and the two algebraic identities (BrOx, Bry) evaluate consistently. Pins the documented initial condition of upstream BrOxCycle (GasChem.jl test/StratosphericChemistry_test.jl:209-211).",
      "time_span": {
        "start": 0.0,
        "end": 1.0
      },
      "assertions": [
        {
          "variable": "Br",
          "time": 0.0,
          "expected": 100000000000.0
        },
        {
          "variable": "BrO",
          "time": 0.0,
          "expected": 1000000000000.0
        },
        {
          "variable": "HOBr",
          "time": 0.0,
          "expected": 1000000000000.0
        },
        {
          "variable": "BrOx",
          "time": 0.0,
          "expected": 1100000000000.0
        },
        {
          "variable": "Bry",
          "time": 0.0,
          "expected": 2100000000000.0
        }
      ]
    },
    {
      "id": "defaults_integration_3600s",
      "description": "Integrate from canonical defaults to 1 hour. Pins reference trajectory values for Br, BrO, HOBr, BrOx, Bry at five sample times spanning the fast Br depletion (sub-second), BrO build-up (10 s), HOBr photolysis (1000 s), and 1-hour endpoint. This is the primary numerical-agreement test mirroring the upstream `BrOx Cycle Integration` test (GasChem.jl test/StratosphericChemistry_test.jl:204-222) — upstream asserts positivity + retcode; we strengthen that here by pinning the actual trajectory.\n\nRe-derived expected values (2026-09-19): the two t=1 s assertions on Br and BrO no longer carry the values they were migrated with. Br went from 23046362800.0 to 23043074166.329132 m^-3 (-1.43e-4 relative, against this assertion's rel=1e-5 override) and BrO from 1077534120000.0 to 1077537405136.6599 m^-3 (+3.05e-6 relative, against the model-level rel=1e-6). Every other assertion in this test -- HOBr at t=1 s and all of t=10, 100, 1000 and 3600 s -- still passes as recorded and is left untouched, which is itself the reason to treat these two as stale references rather than as a model defect. The new numbers are the Python runner (earthsci_ast.inline_tests.run_inline_tests) at integration tolerances rtol=1e-13 / atol=1e-18, three orders of magnitude tighter than that runner's default rtol=1e-10 / atol=1e-14 and the tightest this system integrates before scipy's LSODA refuses the request as excess accuracy. They are converged rather than integration error: tightening from the default to rtol=1e-12 / atol=1e-16 moves Br by 3.3e-11 relative and tightening again to rtol=1e-13 / atol=1e-18 moves it by a further 9.0e-13, so the value is settled some seven orders of magnitude below the rel=1e-5 it is judged at; BrO settles two orders tighter still. The Julia runner (EarthSciAST.run_inline_tests, rtol=1e-13 / atol=1e-18) agrees to 4.6e-14 relative on Br and 5e-16 on BrO, and the Rust runner (esm test --reltol 1e-14 --abstol 1e-20) to 3.7e-12 and 7.0e-14 -- about twelve significant digits across the three bindings, against a discrepancy with the superseded values of 1.4e-4. The superseded values carry nine significant digits, consistent with transcription from a printed reference run; no provenance for them is on record, as the BrOxCycle row of docs/migration-tracker.md reads in full \"**status: complete** (esm-nu8du sweep -- already migrated; `components/gaschem/stratospheric/brox_cycle.esm` committed on `main`, inline-test gate passes.)\" That row is a dated record of what was true when the model landed and is deliberately left as it stands.",
      "time_span": {
        "start": 0.0,
        "end": 3600.0
      },
      "assertions": [
        {
          "variable": "Br",
          "time": 1.0,
          "expected": 23043074166.329132,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "BrO",
          "time": 1.0,
          "expected": 1077537405136.6599
        },
        {
          "variable": "HOBr",
          "time": 1.0,
          "expected": 999419521000.0
        },
        {
          "variable": "Br",
          "time": 10.0,
          "expected": 1043768830.0,
          "tolerance": {
            "rel": 0.0001,
            "abs": 1000000.0
          }
        },
        {
          "variable": "BrO",
          "time": 10.0,
          "expected": 1104547340000.0
        },
        {
          "variable": "HOBr",
          "time": 10.0,
          "expected": 994408888000.0
        },
        {
          "variable": "Br",
          "time": 100.0,
          "expected": 1028810060.0,
          "tolerance": {
            "rel": 0.0001,
            "abs": 1000000.0
          }
        },
        {
          "variable": "BrO",
          "time": 100.0,
          "expected": 1151289500000.0
        },
        {
          "variable": "HOBr",
          "time": 100.0,
          "expected": 947681690000.0
        },
        {
          "variable": "Br",
          "time": 1000.0,
          "expected": 949170206.0,
          "tolerance": {
            "rel": 0.0001,
            "abs": 1000000.0
          }
        },
        {
          "variable": "BrO",
          "time": 1000.0,
          "expected": 1400628680000.0
        },
        {
          "variable": "HOBr",
          "time": 1000.0,
          "expected": 698422146000.0
        },
        {
          "variable": "Br",
          "time": 3600.0,
          "expected": 918467464.0,
          "tolerance": {
            "rel": 0.0001,
            "abs": 1000000.0
          }
        },
        {
          "variable": "BrO",
          "time": 3600.0,
          "expected": 1496753880000.0
        },
        {
          "variable": "HOBr",
          "time": 3600.0,
          "expected": 602327651000.0
        },
        {
          "variable": "BrOx",
          "time": 3600.0,
          "expected": 1497672350000.0
        },
        {
          "variable": "Bry",
          "time": 3600.0,
          "expected": 2100000000000.0,
          "tolerance": {
            "rel": 1e-06
          }
        }
      ]
    },
    {
      "id": "bry_conservation_short_horizon",
      "description": "Bry ≡ Br + BrO + HOBr is exactly conserved by construction (the production/loss terms in the three ODEs cancel pairwise). With initial Bry = 1e11 + 1e12 + 1e12 = 2.1e12 m⁻³, the algebraic Bry variable must stay at 2.1e12 across the full short-horizon integration. Mirrors upstream `Bry Conservation (BrOx Cycle)` test (GasChem.jl test/StratosphericChemistry_test.jl:292-315) at the same 1-second horizon and rtol=1e-6 tolerance.",
      "time_span": {
        "start": 0.0,
        "end": 1.0
      },
      "tolerance": {
        "rel": 1e-06
      },
      "assertions": [
        {
          "variable": "Bry",
          "time": 0.0,
          "expected": 2100000000000.0
        },
        {
          "variable": "Bry",
          "time": 0.1,
          "expected": 2100000000000.0
        },
        {
          "variable": "Bry",
          "time": 0.5,
          "expected": 2100000000000.0
        },
        {
          "variable": "Bry",
          "time": 1.0,
          "expected": 2100000000000.0
        }
      ]
    },
    {
      "id": "bry_conservation_long_horizon",
      "description": "Bry conservation extends across the full 1-hour integration horizon, not just the upstream's 1-second window. Pins Bry = 2.1e12 m⁻³ at times spanning the radical chemistry's fast (t≤10 s), medium (t=100..1000 s), and long (t=3600 s) scales — confirming the conservation invariant is not just an early-time artifact and is preserved under stiff Br depletion.",
      "time_span": {
        "start": 0.0,
        "end": 3600.0
      },
      "tolerance": {
        "rel": 1e-06
      },
      "assertions": [
        {
          "variable": "Bry",
          "time": 10.0,
          "expected": 2100000000000.0
        },
        {
          "variable": "Bry",
          "time": 100.0,
          "expected": 2100000000000.0
        },
        {
          "variable": "Bry",
          "time": 1000.0,
          "expected": 2100000000000.0
        },
        {
          "variable": "Bry",
          "time": 3600.0,
          "expected": 2100000000000.0
        }
      ]
    },
    {
      "id": "warm_temperature_T250",
      "description": "At T=250 K (~+23 K above stratospheric default), the Arrhenius rate k_Br_O3 = 1.7e-17·exp(-800/T) accelerates from 5.0e-19 → 7.4e-19 m³/s (~1.5×). Br depletion runs ~1.4× faster, dropping Br to 7.55e8 m⁻³ at t=10 s vs 1.04e9 at T=227 K. BrO and HOBr trajectories are nearly identical because they are governed by O, ClO, HO2, j_HOBr (all T-independent here) and the steady-state Br budget is set by the same rate balance. Probes temperature sensitivity of the rate-limited Br + O3 step.",
      "time_span": {
        "start": 0.0,
        "end": 3600.0
      },
      "parameter_overrides": {
        "T": 250.0
      },
      "assertions": [
        {
          "variable": "Br",
          "time": 10.0,
          "expected": 754762812.0,
          "tolerance": {
            "rel": 0.0001,
            "abs": 1000000.0
          }
        },
        {
          "variable": "BrO",
          "time": 10.0,
          "expected": 1104828060000.0
        },
        {
          "variable": "HOBr",
          "time": 10.0,
          "expected": 994417179000.0
        },
        {
          "variable": "Br",
          "time": 3600.0,
          "expected": 664209844.0,
          "tolerance": {
            "rel": 0.0001,
            "abs": 1000000.0
          }
        },
        {
          "variable": "BrO",
          "time": 3600.0,
          "expected": 1496935650000.0
        },
        {
          "variable": "HOBr",
          "time": 3600.0,
          "expected": 602400138000.0
        },
        {
          "variable": "Bry",
          "time": 3600.0,
          "expected": 2100000000000.0,
          "tolerance": {
            "rel": 1e-06
          }
        }
      ]
    },
    {
      "id": "no_HO2_blocks_HOBr_formation",
      "description": "With HO2 → 0, the BrO + HO2 → HOBr channel shuts off. HOBr can only photolyze (j_HOBr·HOBr loss) — its trajectory decays toward zero with no production source. BrO accumulates faster than at default HO2 (1.19e12 at t=100 s vs 1.15e12 at default) because the BrO loss channel is removed. Pins the HO2-absent kinetic regime: HOBr decay is pure exponential, dHOBr/dt = -j_HOBr·HOBr.",
      "time_span": {
        "start": 0.0,
        "end": 100.0
      },
      "parameter_overrides": {
        "HO2": 0.0
      },
      "assertions": [
        {
          "variable": "HOBr",
          "time": 1.0,
          "expected": 999000500000.0
        },
        {
          "variable": "HOBr",
          "time": 10.0,
          "expected": 990049834000.0
        },
        {
          "variable": "HOBr",
          "time": 100.0,
          "expected": 904837418000.0
        },
        {
          "variable": "BrO",
          "time": 100.0,
          "expected": 1194147360000.0
        },
        {
          "variable": "Br",
          "time": 100.0,
          "expected": 1015222510.0,
          "tolerance": {
            "rel": 0.0001,
            "abs": 1000000.0
          }
        },
        {
          "variable": "Bry",
          "time": 100.0,
          "expected": 2100000000000.0,
          "tolerance": {
            "rel": 1e-06
          }
        }
      ]
    },
    {
      "id": "no_O3_Br_accumulates",
      "description": "With O3 → 0, the only Br loss channel (Br + O3 → BrO + O2) is removed. Br is now only sourced (from BrO + O, BrO + ClO, HOBr photolysis) — no depletion — and Br accumulates over time. At t=100 s, Br has grown 2.5× from its 1e11 initial value to 2.47e11 m⁻³. Mirror-image of the default scenario where Br depletes by 100× in 10 s. Confirms the rate-balance is correctly captured by the encoded equations.",
      "time_span": {
        "start": 0.0,
        "end": 100.0
      },
      "parameter_overrides": {
        "O3": 0.0
      },
      "assertions": [
        {
          "variable": "Br",
          "time": 10.0,
          "expected": 115146192000.0
        },
        {
          "variable": "Br",
          "time": 100.0,
          "expected": 246718775000.0
        },
        {
          "variable": "BrO",
          "time": 100.0,
          "expected": 912105150000.0
        },
        {
          "variable": "HOBr",
          "time": 100.0,
          "expected": 941176076000.0
        },
        {
          "variable": "Bry",
          "time": 100.0,
          "expected": 2100000000000.0,
          "tolerance": {
            "rel": 1e-06
          }
        }
      ]
    },
    {
      "id": "high_photolysis_drives_BrO_buildup",
      "description": "With j_HOBr = 1.0 s⁻¹ (1000× the default), HOBr photolyzes near-instantly. The HOBr reservoir empties into Br + BrO, driving BrOx ≡ Br + BrO from 1.1e12 to ~2.1e12 m⁻³ (the entire Bry inventory). Pins the limit where Bry → BrOx as photolysis dominates the HOBr loss channel. BrO at steady state grows to 2.10e12 (essentially the full Bry budget less the tiny residual Br pool).",
      "time_span": {
        "start": 0.0,
        "end": 100.0
      },
      "parameter_overrides": {
        "j_HOBr": 1.0
      },
      "assertions": [
        {
          "variable": "HOBr",
          "time": 10.0,
          "expected": 884040582.0,
          "tolerance": {
            "rel": 0.0001,
            "abs": 1000000.0
          }
        },
        {
          "variable": "BrO",
          "time": 10.0,
          "expected": 2097743280000.0
        },
        {
          "variable": "BrOx",
          "time": 10.0,
          "expected": 2099115960000.0
        },
        {
          "variable": "BrO",
          "time": 100.0,
          "expected": 2097876890000.0
        },
        {
          "variable": "BrOx",
          "time": 100.0,
          "expected": 2099160850000.0
        },
        {
          "variable": "Bry",
          "time": 100.0,
          "expected": 2100000000000.0,
          "tolerance": {
            "rel": 1e-06
          }
        }
      ]
    }
  ],
  "analyses": [
    {
      "id": "default_brox_trajectory",
      "description": "Default 1-hour BrOx-cycle trajectory at canonical stratospheric mid-latitude conditions (T=227 K, O3=3e18 m⁻³, HO2=ClO=O=1e13 m⁻³, j_HOBr=1e-3 s⁻¹). Reproduces the canonical run shape of the upstream `BrOx Cycle Integration` test (GasChem.jl test/StratosphericChemistry_test.jl:204-222): Br depletes by ~2 orders of magnitude in ~10 s as it converts to BrO; BrO grows monotonically to ~1.5e12 m⁻³ by 1 h; HOBr decays slowly via photolysis from 1e12 to 6e11 m⁻³.",
      "initial_state": {},
      "time_span": {
        "start": 0.0,
        "end": 3600.0
      },
      "plots": [
        {
          "id": "brox_species_vs_time",
          "type": "line",
          "description": "BrO concentration vs time — the dominant BrOx-family member at steady state.",
          "x": {
            "variable": "t",
            "label": "time (s)"
          },
          "y": {
            "variable": "BrO",
            "label": "BrO (m⁻³)"
          }
        },
        {
          "id": "hobr_decay_vs_time",
          "type": "line",
          "description": "HOBr photolytic decay over 1 hour with j_HOBr = 1e-3 s⁻¹ — characteristic e-folding time ≈ 1000 s.",
          "x": {
            "variable": "t",
            "label": "time (s)"
          },
          "y": {
            "variable": "HOBr",
            "label": "HOBr (m⁻³)"
          }
        }
      ]
    },
    {
      "id": "temperature_sensitivity_sweep",
      "description": "Sweep stratospheric temperature from 200 K (polar lower stratosphere) to 260 K (tropical lower stratosphere) at default O3/HO2/ClO/O/j_HOBr. The only T-dependent rate is k_Br_O3 = 1.7e-17·exp(-800/T) (Arrhenius). Faster Br + O3 at warmer T tips the BrO-vs-Br steady-state ratio toward BrO and accelerates the initial Br depletion. Useful for inspecting the dominant rate's temperature sensitivity without setting up a full latitudinal sweep.",
      "initial_state": {},
      "time_span": {
        "start": 0.0,
        "end": 3600.0
      },
      "parameter_sweep": {
        "type": "cartesian",
        "dimensions": [
          {
            "parameter": "T",
            "range": {
              "start": 200.0,
              "stop": 260.0,
              "count": 13
            }
          }
        ]
      },
      "plots": [
        {
          "id": "br_steady_vs_T",
          "type": "line",
          "description": "Steady-state Br after 1 hour vs temperature — declines with warmer T as k_Br_O3 increases.",
          "x": {
            "variable": "T",
            "label": "T (K)"
          },
          "y": {
            "variable": "Br",
            "label": "Br at t=3600 s (m⁻³)"
          }
        },
        {
          "id": "bro_steady_vs_T",
          "type": "line",
          "description": "Steady-state BrO after 1 hour vs temperature — grows with warmer T (Br converts more readily to BrO).",
          "x": {
            "variable": "T",
            "label": "T (K)"
          },
          "y": {
            "variable": "BrO",
            "label": "BrO at t=3600 s (m⁻³)"
          }
        }
      ]
    },
    {
      "id": "ho2_sensitivity_sweep",
      "description": "Sweep HO2 from clean-air levels (1e11 m⁻³, ~4 ppt) to polluted/perturbed levels (1e14 m⁻³, ~4 ppb) at default conditions. Higher HO2 drains BrO into HOBr faster (k_BrO_HO2·BrO·HO2 channel), partitioning more of the Bry budget into the HOBr reservoir. The plot shows the HOBr-to-BrO partitioning curve — useful for assessing how stratospheric HO2 variability influences the bromine reservoir.",
      "initial_state": {},
      "time_span": {
        "start": 0.0,
        "end": 3600.0
      },
      "parameter_sweep": {
        "type": "cartesian",
        "dimensions": [
          {
            "parameter": "HO2",
            "range": {
              "start": 100000000000.0,
              "stop": 100000000000000.0,
              "count": 16
            }
          }
        ]
      },
      "plots": [
        {
          "id": "hobr_vs_ho2",
          "type": "line",
          "description": "HOBr at t=3600 s vs HO2 abundance — direct measure of the HOBr reservoir's HO2 sensitivity.",
          "x": {
            "variable": "HO2",
            "label": "HO2 (m⁻³)"
          },
          "y": {
            "variable": "HOBr",
            "label": "HOBr at t=3600 s (m⁻³)"
          }
        }
      ]
    }
  ]
}
```

</details>
