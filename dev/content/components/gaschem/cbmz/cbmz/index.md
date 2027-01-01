---
title: "CBMZ"
slug: "cbmz"
domains: ["gaschem"]
component_types: ["reaction_system"]
subdomains: ["cbmz"]
domain: "gaschem"
subdomain: "cbmz"
component_type: "reaction_system"
esm_version: "1.1.0"
esm_path: "components/gaschem/cbmz/cbmz.esm"
reference: "10.1029/1999JD900876"
description: "The CBM-Z gas-phase mechanism exactly as WRF-Chem chem_opt = 170 (CBMZ_MOSAIC_KPP: CBM-Z through KPP, paired with 8-bin MOSAIC) integrates it: 139 reactions over 66 variable species plus the two fixed species H2O and M, translated from chem/KPP/mechanisms/cbmz_mosaic/cbmz_mosaic.eqn and cbmz_mosaic.spc of WRF v4.8.0. Species are in molec/cm^3 (the KPP units; WRF converts its ppmV chem array with conv = 1e-6 dens2con_a rho), so every rate coefficient is applied by mass action exactly as KPP applies RCONST."
tags: ["gaschem", "cbmz", "reaction_system", "wrf-chem", "kpp", "reaction-system"]
---

## Description

The CBM-Z gas-phase mechanism exactly as WRF-Chem chem\_opt = 170 (CBMZ\_MOSAIC\_KPP: CBM-Z through KPP, paired with 8-bin MOSAIC) integrates it: 139 reactions over 66 variable species plus the two fixed species H2O and M, translated from chem/KPP/mechanisms/cbmz\_mosaic/cbmz\_mosaic.eqn and cbmz\_mosaic.spc of WRF v4.8.0. Species are in molec/cm^3 (the KPP units; WRF converts its ppmV chem array with conv = 1e-6 dens2con\_a rho), so every rate coefficient is applied by mass action exactly as KPP applies RCONST.

The document carries the stoichiometry only. Each reaction's rate is a scoped reference to CBMZRateConstants, the component mounted here from ./cbmz\_rate\_constants.esm, which builds all 142 RCONST entries from the hand-authored rate-law templates of cbmz\_ratelaws.esm. That component's own inline tests pin every coefficient to the dumped RCONST at rel 1e-9, so what this document adds -- and what its tests are about -- is the reaction network.

139 reactions, not 142: the .eqn's identity rows are omitted. cbmz\_mosaic.eqn {124:104}, {125:105} and {126:106} are HCl = HCl, NH3 = NH3 and H2SO4 = H2SO4 at rate 1 s^-1. Their net stoichiometry is zero, they exist only so that KPP keeps the three species in the mechanism for MOSAIC to find, and KPP's own generated Fun eliminates them -- A(124), A(125) and A(126) do not appear in cbmz\_mosaic\_Integrator.f90 at all. Writing them here would not be more faithful, it would be actively wrong: a 1 s^-1 production and an identical 1 s^-1 loss of H2SO4 (\~1e8 molec/cm^3) added to a net tendency of order 1e3 would destroy that tendency by cancellation, an error the Fortran does not make. The three coefficients are still exposed by CBMZRateConstants, so all 142 dumped RCONST entries remain assertable. A reader looking for an identity reaction and not finding one has found this paragraph instead.

Ten rate coefficients read the state, and a coupling edge closes that loop. CBM-Z writes its peroxy-peroxy chemistry pseudo-first-order: reactions {127:107}..{136:116} are unimolecular decays of CH3O2, ETHP, RO2, C2O3, ANO2, NAP, ISOPP, ISOPN, ISOPO2 and XO2 whose rate coefficient is the sum over the whole peroxy pool, so each carries a hidden dependence on the other nine concentrations. CBMZRateConstants takes those ten as parameters -- that is what makes its coefficients assertable pointwise -- and the ten variable\_map edges below drive them from this system's own species. The mechanism is not second-order in the peroxy radicals by accident of this spelling: it genuinely is, and the coupling is where that shows.

Fixed species. H2O and M are cbmz\_mosaic.spc #DEFFIX species, declared here with constant: true (esm-spec 7.4): they take part in mass action -- O(1D) + H2O, the water-enhanced HO2 self-reaction, N2O5 + H2O, and M as the third body of O(1D) + M, O(3P) + M and OH + M -- but the mechanism does not advance them. They are therefore set through parameter\_overrides, not initial\_conditions. A handful of reactions also write M or H2O as a PRODUCT ({024:004} O3P + O3 = 0.42 M, {032:012} OH + M = HO2 + H2O, {039:019} OH + HO2 = H2O + 0.21 M); those are the .eqn's atom bookkeeping and, being products of a constant species, change nothing, exactly as in KPP.

Stoichiometric coefficients are the float32 roundings of the .eqn's decimals, for the same reason the rate coefficients are (see cbmz\_rate\_constants.esm). KPP's generated cbmz\_mosaic\_Fun writes its stoichiometry as default-real literals inside a real64 computation -- Vdot(9) = 0.008\*A(68)+... -- so the mechanism evaluates 0.00800000037997961, not 0.008. Binding the decimals instead leaves a 4.8e-8 floor on every tendency; binding the roundings takes it to 5e-16. The exact decimals the chemistry intends are recoverable from cbmz\_mosaic.eqn, and each reaction's reference.notes here quotes its .eqn line verbatim, so nothing is lost. One reaction needs a second word about this. KPP folds a reaction's NET stoichiometry at code-generation time and rounds the FOLDED value, while an esm reaction system folds at run time from the two already-rounded coefficients (esm-spec 7.4: net = product - substrate). Those agree everywhere in CBM-Z but one place: {096:076} ROOH + OH = .77 RO2 + ... + .23 OH + ..., where Fun writes -0.77\*A(96) and float32(0.23) - 1 is not -float32(0.77). Only four reactions carry a species on both sides at all -- R048, R094, R095, R096 -- and the first three agree bit for bit, so R096's OH product is transcribed as 1 + float32(-0.77) and nothing else moves. It matters only because OH's budget cancels: 1.9e-8 on that one coefficient is 5.1e-8 to 9.4e-6 on dOH\_dt through an amplification of 1.4e3 to 2.0e5.

Provenance of the references. The test descriptions name files of the EqWeFiC reference project that produced the expected values -- the dumped WRF states and reference outputs under data/eqwefic/ (dumps/chem170\_wrf, dumps/chem170\_rich, replay/), the run scripts, and the replay driver kernels/cbmz\_driver that runs WRF's own KPP-generated cbmz\_mosaic code standalone in real64 on a dumped state. None of them is part of this repository; they are cited so that each expected value can be traced, and every description states in its own words what the reference computed.

The third component of this document, CBMZTendencies, is the derivative-test surface of the mechanism: 64 observeds d\<SPC\>\_dt = D(CBMZ.\<SPC\>, t), asserted at t = 0 against Vdot from KPP's own cbmz\_mosaic\_Fun. That is the quantity WRF never writes -- over its 60 s step the finite increment (var\_out - var\_in)/60 differs from Fun by a factor of 4 to 35 at the dumped daytime states -- and it pins the whole stoichiometric matrix and every rate law at once, independently of any integrator.

## Reference

_WRF v4.8.0 chem/KPP/mechanisms/cbmz_mosaic/cbmz_mosaic.eqn (142 reactions, of which the three identity rows 124-126 are omitted here as KPP itself omits them from Fun) and cbmz_mosaic.spc (66 variable + 2 fixed species). WRF species names are the KPP names unchanged apart from case (cbmz_mosaic_wrfkpp.equiv)._

## Species

| Species | Units | Default | Constant | Description |
| --- | --- | --- | --- | --- |
| `H2SO4` | `molec/cm^3` | `167793844.05364805` |  | CBM-Z species H2SO4 (KPP VAR index 1); default = the surface-noon state of the reference column. |
| `HCl` | `molec/cm^3` | `6853211902.568538` | yes | HCl (KPP VAR index 2), a RESERVOIR species of this mechanism. It is a KPP VAR species, but its only appearance in cbmz\_mosaic.eqn is the identity row {124:104} HCl = HCl, which has zero net stoichiometry and which KPP eliminates from Fun along with the reaction; the generated code writes Vdot = 0 for it and this document says the same thing with constant: true. HCl is in the mechanism because MOSAIC partitions it into the aerosol, not because the gas phase does anything to it, so a coupled document that runs the aerosol owns this state -- which is also why the gas mechanism must not own it (CLAUDE.md: a component does not own state a consumer will also drive). Default = the surface-noon state of the reference column. |
| `NH3` | `molec/cm^3` | `14056082.525449336` | yes | NH3 (KPP VAR index 3), a RESERVOIR species of this mechanism. It is a KPP VAR species, but its only appearance in cbmz\_mosaic.eqn is the identity row {125:105} NH3 = NH3, which has zero net stoichiometry and which KPP eliminates from Fun along with the reaction; the generated code writes Vdot = 0 for it and this document says the same thing with constant: true. NH3 is in the mechanism because MOSAIC partitions it into the aerosol, not because the gas phase does anything to it, so a coupled document that runs the aerosol owns this state -- which is also why the gas mechanism must not own it (CLAUDE.md: a component does not own state a consumer will also drive). Default = the surface-noon state of the reference column. |
| `HCOOH` | `molec/cm^3` | `940608081.176528` |  | CBM-Z species HCOOH (KPP VAR index 4); default = the surface-noon state of the reference column. |
| `RCOOH` | `molec/cm^3` | `1871595543.3164022` |  | CBM-Z species RCOOH (KPP VAR index 5); default = the surface-noon state of the reference column. |
| `ARO1` | `molec/cm^3` | `0.019269287283393336` |  | CBM-Z species ARO1 (KPP VAR index 6); default = the surface-noon state of the reference column. |
| `ARO2` | `molec/cm^3` | `0.049231992040399915` |  | CBM-Z species ARO2 (KPP VAR index 7); default = the surface-noon state of the reference column. |
| `ALK1` | `molec/cm^3` | `41404903.617511705` |  | CBM-Z species ALK1 (KPP VAR index 8); default = the surface-noon state of the reference column. |
| `OLE1` | `molec/cm^3` | `23412777.21823148` |  | CBM-Z species OLE1 (KPP VAR index 9); default = the surface-noon state of the reference column. |
| `API1` | `molec/cm^3` | `0.020963994745431522` |  | CBM-Z species API1 (KPP VAR index 10); default = the surface-noon state of the reference column. |
| `API2` | `molec/cm^3` | `0.16323119740707312` |  | CBM-Z species API2 (KPP VAR index 11); default = the surface-noon state of the reference column. |
| `LIM1` | `molec/cm^3` | `0.11241999951580842` |  | CBM-Z species LIM1 (KPP VAR index 12); default = the surface-noon state of the reference column. |
| `LIM2` | `molec/cm^3` | `0.16322906187546485` |  | CBM-Z species LIM2 (KPP VAR index 13); default = the surface-noon state of the reference column. |
| `SO2` | `molec/cm^3` | `1776460782.9190242` |  | CBM-Z species SO2 (KPP VAR index 14); default = the surface-noon state of the reference column. |
| `O1D` | `molec/cm^3` | `0.015631994976912787` |  | CBM-Z species O1D (KPP VAR index 15); default = the surface-noon state of the reference column. |
| `ANOL` | `molec/cm^3` | `0.0023344358935166254` |  | CBM-Z species ANOL (KPP VAR index 16); default = the surface-noon state of the reference column. |
| `H2O2` | `molec/cm^3` | `34609555069.201675` |  | CBM-Z species H2O2 (KPP VAR index 17); default = the surface-noon state of the reference column. |
| `PAN` | `molec/cm^3` | `76961905.56287676` |  | CBM-Z species PAN (KPP VAR index 18); default = the surface-noon state of the reference column. |
| `TOL` | `molec/cm^3` | `0.17251449172224936` |  | CBM-Z species TOL (KPP VAR index 19); default = the surface-noon state of the reference column. |
| `N2O5` | `molec/cm^3` | `220.88139920702284` |  | CBM-Z species N2O5 (KPP VAR index 20); default = the surface-noon state of the reference column. |
| `XYL` | `molec/cm^3` | `0.06824991934412515` |  | CBM-Z species XYL (KPP VAR index 21); default = the surface-noon state of the reference column. |
| `CH4` | `molec/cm^3` | `39614358539959.875` |  | CBM-Z species CH4 (KPP VAR index 22); default = the surface-noon state of the reference column. |
| `CRO` | `molec/cm^3` | `0.002334436047996632` |  | CBM-Z species CRO (KPP VAR index 23); default = the surface-noon state of the reference column. |
| `API` | `molec/cm^3` | `0.002334436047996632` |  | CBM-Z species API (KPP VAR index 24); default = the surface-noon state of the reference column. |
| `LIM` | `molec/cm^3` | `0.002334436047996632` |  | CBM-Z species LIM (KPP VAR index 25); default = the surface-noon state of the reference column. |
| `HNO4` | `molec/cm^3` | `680922.8781017046` |  | CBM-Z species HNO4 (KPP VAR index 26); default = the surface-noon state of the reference column. |
| `TO2` | `molec/cm^3` | `0.00762607976860755` |  | CBM-Z species TO2 (KPP VAR index 27); default = the surface-noon state of the reference column. |
| `C2H6` | `molec/cm^3` | `14786722795.741589` |  | CBM-Z species C2H6 (KPP VAR index 28); default = the surface-noon state of the reference column. |
| `XPAR` | `molec/cm^3` | `325848.33383532846` |  | CBM-Z species XPAR (KPP VAR index 29); default = the surface-noon state of the reference column. |
| `ETHOOH` | `molec/cm^3` | `11751147678.880539` |  | CBM-Z species ETHOOH (KPP VAR index 30); default = the surface-noon state of the reference column. |
| `HONO` | `molec/cm^3` | `2089409.45981405` |  | CBM-Z species HONO (KPP VAR index 31); default = the surface-noon state of the reference column. |
| `CH3OOH` | `molec/cm^3` | `33300024418.017097` |  | CBM-Z species CH3OOH (KPP VAR index 32); default = the surface-noon state of the reference column. |
| `C2H4` | `molec/cm^3` | `2811012193.6878138` |  | CBM-Z species C2H4 (KPP VAR index 33); default = the surface-noon state of the reference column. |
| `CH3OH` | `molec/cm^3` | `1396016519.0598223` |  | CBM-Z species CH3OH (KPP VAR index 34); default = the surface-noon state of the reference column. |
| `CRES` | `molec/cm^3` | `0.026854379180866954` |  | CBM-Z species CRES (KPP VAR index 35); default = the surface-noon state of the reference column. |
| `O3P` | `molec/cm^3` | `3178.723362318046` |  | CBM-Z species O3P (KPP VAR index 36); default = the surface-noon state of the reference column. |
| `HNO3` | `molec/cm^3` | `1281738355.665585` |  | CBM-Z species HNO3 (KPP VAR index 37); default = the surface-noon state of the reference column. |
| `CO` | `molec/cm^3` | `1859614695183.867` |  | CBM-Z species CO (KPP VAR index 38); default = the surface-noon state of the reference column. |
| `ISOPN` | `molec/cm^3` | `0.002334436047996632` |  | CBM-Z species ISOPN (KPP VAR index 39); default = the surface-noon state of the reference column. |
| `PAR` | `molec/cm^3` | `82446455956.48032` |  | CBM-Z species PAR (KPP VAR index 40); default = the surface-noon state of the reference column. |
| `OPEN` | `molec/cm^3` | `0.03164054794570781` |  | CBM-Z species OPEN (KPP VAR index 41); default = the surface-noon state of the reference column. |
| `ISOPP` | `molec/cm^3` | `0.002334436047996632` |  | CBM-Z species ISOPP (KPP VAR index 42); default = the surface-noon state of the reference column. |
| `ISOPO2` | `molec/cm^3` | `0.002334436047996632` |  | CBM-Z species ISOPO2 (KPP VAR index 43); default = the surface-noon state of the reference column. |
| `OLET` | `molec/cm^3` | `488564804.74004686` |  | CBM-Z species OLET (KPP VAR index 44); default = the surface-noon state of the reference column. |
| `ISOP` | `molec/cm^3` | `0.0023344358935166254` |  | CBM-Z species ISOP (KPP VAR index 45); default = the surface-noon state of the reference column. |
| `HCHO` | `molec/cm^3` | `13675582656.10723` |  | CBM-Z species HCHO (KPP VAR index 46); default = the surface-noon state of the reference column. |
| `XO2` | `molec/cm^3` | `28514423.691775426` |  | CBM-Z species XO2 (KPP VAR index 47); default = the surface-noon state of the reference column. |
| `AONE` | `molec/cm^3` | `1646337413.6016686` |  | CBM-Z species AONE (KPP VAR index 48); default = the surface-noon state of the reference column. |
| `OLEI` | `molec/cm^3` | `1361143.7044709132` |  | CBM-Z species OLEI (KPP VAR index 49); default = the surface-noon state of the reference column. |
| `MGLY` | `molec/cm^3` | `22782305.734912343` |  | CBM-Z species MGLY (KPP VAR index 50); default = the surface-noon state of the reference column. |
| `ETHP` | `molec/cm^3` | `60357708.15285586` |  | CBM-Z species ETHP (KPP VAR index 51); default = the surface-noon state of the reference column. |
| `NAP` | `molec/cm^3` | `60865.86883023894` |  | CBM-Z species NAP (KPP VAR index 52); default = the surface-noon state of the reference column. |
| `ALD2` | `molec/cm^3` | `5105662743.560515` |  | CBM-Z species ALD2 (KPP VAR index 53); default = the surface-noon state of the reference column. |
| `CH3O2` | `molec/cm^3` | `532135723.9773575` |  | CBM-Z species CH3O2 (KPP VAR index 54); default = the surface-noon state of the reference column. |
| `ISOPRD` | `molec/cm^3` | `0.02044606406674669` |  | CBM-Z species ISOPRD (KPP VAR index 55); default = the surface-noon state of the reference column. |
| `ROOH` | `molec/cm^3` | `1155927542.929869` |  | CBM-Z species ROOH (KPP VAR index 56); default = the surface-noon state of the reference column. |
| `ANO2` | `molec/cm^3` | `288706.23094594415` |  | CBM-Z species ANO2 (KPP VAR index 57); default = the surface-noon state of the reference column. |
| `RO2` | `molec/cm^3` | `21524268.839473903` |  | CBM-Z species RO2 (KPP VAR index 58); default = the surface-noon state of the reference column. |
| `ONIT` | `molec/cm^3` | `35702621.324967004` |  | CBM-Z species ONIT (KPP VAR index 59); default = the surface-noon state of the reference column. |
| `NO3` | `molec/cm^3` | `71597.9041400192` |  | CBM-Z species NO3 (KPP VAR index 60); default = the surface-noon state of the reference column. |
| `NO` | `molec/cm^3` | `102327007.9526251` |  | CBM-Z species NO (KPP VAR index 61); default = the surface-noon state of the reference column. |
| `NO2` | `molec/cm^3` | `380883629.9772625` |  | CBM-Z species NO2 (KPP VAR index 62); default = the surface-noon state of the reference column. |
| `OH` | `molec/cm^3` | `3333652.469351868` |  | CBM-Z species OH (KPP VAR index 63); default = the surface-noon state of the reference column. |
| `O3` | `molec/cm^3` | `598460989073.2762` |  | CBM-Z species O3 (KPP VAR index 64); default = the surface-noon state of the reference column. |
| `HO2` | `molec/cm^3` | `385375296.0868791` |  | CBM-Z species HO2 (KPP VAR index 65); default = the surface-noon state of the reference column. |
| `C2O3` | `molec/cm^3` | `30461029.609013133` |  | CBM-Z species C2O3 (KPP VAR index 66); default = the surface-noon state of the reference column. |
| `H2O` | `molec/cm^3` | `5.741257675631493e+17` | yes | H2O, a FIXED species of cbmz\_mosaic.spc (#DEFFIX): it takes part in mass action but the mechanism does not advance it. Default = the surface-noon state of the reference column. |
| `M` | `molec/cm^3` | `2.334435809094009e+19` | yes | M, a FIXED species of cbmz\_mosaic.spc (#DEFFIX): it takes part in mass action but the mechanism does not advance it. Default = the surface-noon state of the reference column. |

## Reactions

| ID | Substrates | | Products | Rate |
| --- | --- | --- | --- | --- |
| `R001` | `NO2` | → | `NO` + `O3P` | $$CBMZRateConstants.k_{R001}$$ |
| `R002` | `NO3` | → | 0.8899999856948853 `NO2` + 0.8899999856948853 `O3P` + 0.10999999940395355 `NO` | $$CBMZRateConstants.k_{R002}$$ |
| `R003` | `HONO` | → | `OH` + `NO` | $$CBMZRateConstants.k_{R003}$$ |
| `R004` | `HNO3` | → | `OH` + `NO2` | $$CBMZRateConstants.k_{R004}$$ |
| `R005` | `HNO4` | → | `HO2` + `NO2` | $$CBMZRateConstants.k_{R005}$$ |
| `R006` | `N2O5` | → | `NO2` + `NO3` | $$CBMZRateConstants.k_{R006}$$ |
| `R007` | `O3` | → | `O3P` | $$CBMZRateConstants.k_{R007}$$ |
| `R008` | `O3` | → | `O1D` | $$CBMZRateConstants.k_{R008}$$ |
| `R009` | `H2O2` | → | 2 `OH` | $$CBMZRateConstants.k_{R009}$$ |
| `R010` | `HCHO` | → | 2 `HO2` + `CO` | $$CBMZRateConstants.k_{R010}$$ |
| `R011` | `HCHO` | → | `CO` | $$CBMZRateConstants.k_{R011}$$ |
| `R012` | `CH3OOH` | → | `HCHO` + `HO2` + `OH` | $$CBMZRateConstants.k_{R012}$$ |
| `R013` | `ETHOOH` | → | `ALD2` + `HO2` + `OH` | $$CBMZRateConstants.k_{R013}$$ |
| `R014` | `ALD2` | → | `CH3O2` + `HO2` + `CO` | $$CBMZRateConstants.k_{R014}$$ |
| `R015` | `AONE` | → | `C2O3` + `CH3O2` | $$CBMZRateConstants.k_{R015}$$ |
| `R016` | `MGLY` | → | `C2O3` + `CO` + `HO2` | $$CBMZRateConstants.k_{R016}$$ |
| `R017` | `OPEN` | → | `C2O3` + `CO` + `HO2` | $$CBMZRateConstants.k_{R017}$$ |
| `R018` | `ROOH` | → | `OH` + 0.4000000059604645 `XO2` + 0.7400000095367432 `AONE` + 0.30000001192092896 `ALD2` + 0.10000000149011612 `ETHP` + 0.8999999761581421 `HO2` + 1.9800000190734863 `XPAR` | $$CBMZRateConstants.k_{R018}$$ |
| `R019` | `ONIT` | → | `NO2` + 0.4099999964237213 `XO2` + 0.7400000095367432 `AONE` + 0.30000001192092896 `ALD2` + 0.10000000149011612 `ETHP` + 0.8999999761581421 `HO2` + 1.9800000190734863 `XPAR` | $$CBMZRateConstants.k_{R019}$$ |
| `R020` | `ISOPRD` | → | 0.9700000286102295 `C2O3` + 0.33000001311302185 `HO2` + 0.33000001311302185 `CO` + 0.699999988079071 `CH3O2` + 0.20000000298023224 `HCHO` + 0.07000000029802322 `ALD2` + 0.029999999329447746 `AONE` | $$CBMZRateConstants.k_{R020}$$ |
| `R021` | `O1D` + `M` | → | `O3P` | $$CBMZRateConstants.k_{R021}$$ |
| `R022` | `O1D` + `H2O` | → | 2 `OH` | $$CBMZRateConstants.k_{R022}$$ |
| `R023` | `O3P` + `M` | → | `O3` | $$CBMZRateConstants.k_{R023}$$ |
| `R024` | `O3P` + `O3` | → | 0.41999998688697815 `M` | $$CBMZRateConstants.k_{R024}$$ |
| `R025` | `O3P` + `NO2` | → | `NO` | $$CBMZRateConstants.k_{R025}$$ |
| `R026` | `O3P` + `NO2` | → | `NO3` | $$CBMZRateConstants.k_{R026}$$ |
| `R027` | `O3P` + `NO` | → | `NO2` | $$CBMZRateConstants.k_{R027}$$ |
| `R028` | `O3` + `NO` | → | `NO2` | $$CBMZRateConstants.k_{R028}$$ |
| `R029` | `O3` + `NO2` | → | `NO3` | $$CBMZRateConstants.k_{R029}$$ |
| `R030` | `O3` + `OH` | → | `HO2` | $$CBMZRateConstants.k_{R030}$$ |
| `R031` | `O3` + `HO2` | → | `OH` | $$CBMZRateConstants.k_{R031}$$ |
| `R032` | `OH` + `M` | → | `HO2` + `H2O` | $$CBMZRateConstants.k_{R032}$$ |
| `R033` | `OH` + `NO` | → | `HONO` | $$CBMZRateConstants.k_{R033}$$ |
| `R034` | `OH` + `NO2` | → | `HNO3` | $$CBMZRateConstants.k_{R034}$$ |
| `R035` | `OH` + `NO3` | → | `HO2` + `NO2` | $$CBMZRateConstants.k_{R035}$$ |
| `R036` | `OH` + `HONO` | → | `NO2` | $$CBMZRateConstants.k_{R036}$$ |
| `R037` | `OH` + `HNO3` | → | `NO3` | $$CBMZRateConstants.k_{R037}$$ |
| `R038` | `OH` + `HNO4` | → | `NO2` | $$CBMZRateConstants.k_{R038}$$ |
| `R039` | `OH` + `HO2` | → | `H2O` + 0.20999999344348907 `M` | $$CBMZRateConstants.k_{R039}$$ |
| `R040` | `OH` + `H2O2` | → | `HO2` | $$CBMZRateConstants.k_{R040}$$ |
| `R041` | 2 `HO2` | → | `H2O2` | $$CBMZRateConstants.k_{R041}$$ |
| `R042` | 2 `HO2` + `H2O` | → | `H2O2` | $$CBMZRateConstants.k_{R042}$$ |
| `R043` | `HO2` + `NO` | → | `OH` + `NO2` | $$CBMZRateConstants.k_{R043}$$ |
| `R044` | `HO2` + `NO2` | → | `HNO4` | $$CBMZRateConstants.k_{R044}$$ |
| `R045` | `HO2` + `NO2` | → | `HONO` | $$CBMZRateConstants.k_{R045}$$ |
| `R046` | `HNO4` | → | `HO2` + `NO2` | $$CBMZRateConstants.k_{R046}$$ |
| `R047` | `NO3` + `NO` | → | 2 `NO2` | $$CBMZRateConstants.k_{R047}$$ |
| `R048` | `NO3` + `NO2` | → | `NO` + `NO2` | $$CBMZRateConstants.k_{R048}$$ |
| `R049` | `NO3` + `NO2` | → | `N2O5` | $$CBMZRateConstants.k_{R049}$$ |
| `R050` | 2 `NO3` | → | 2 `NO2` | $$CBMZRateConstants.k_{R050}$$ |
| `R051` | `NO3` + `HO2` | → | 0.30000001192092896 `HNO3` + 0.699999988079071 `NO2` + 0.699999988079071 `OH` | $$CBMZRateConstants.k_{R051}$$ |
| `R052` | `N2O5` + `H2O` | → | 2 `HNO3` | $$CBMZRateConstants.k_{R052}$$ |
| `R053` | `N2O5` | → | `NO3` + `NO2` | $$CBMZRateConstants.k_{R053}$$ |
| `R054` | `CO` + `OH` | → | `HO2` | $$CBMZRateConstants.k_{R054}$$ |
| `R055` | `SO2` + `OH` | → | `H2SO4` + `HO2` | $$CBMZRateConstants.k_{R055}$$ |
| `R056` | `OH` + `CH4` | → | `CH3O2` | $$CBMZRateConstants.k_{R056}$$ |
| `R057` | `C2H6` + `OH` | → | `ETHP` | $$CBMZRateConstants.k_{R057}$$ |
| `R058` | `PAR` + `OH` | → | `RO2` + 0.012000000104308128 `ALK1` | $$CBMZRateConstants.k_{R058}$$ |
| `R059` | `HCHO` + `OH` | → | `HO2` + `CO` | $$CBMZRateConstants.k_{R059}$$ |
| `R060` | `HCHO` + `NO3` | → | `HNO3` + `HO2` + `CO` | $$CBMZRateConstants.k_{R060}$$ |
| `R061` | `ALD2` + `OH` | → | `C2O3` | $$CBMZRateConstants.k_{R061}$$ |
| `R062` | `ALD2` + `NO3` | → | `C2O3` + `HNO3` | $$CBMZRateConstants.k_{R062}$$ |
| `R063` | `AONE` + `OH` | → | `ANO2` | $$CBMZRateConstants.k_{R063}$$ |
| `R064` | `MGLY` + `OH` | → | `XO2` + `C2O3` | $$CBMZRateConstants.k_{R064}$$ |
| `R065` | `MGLY` + `NO3` | → | `HNO3` + `C2O3` + `CO` | $$CBMZRateConstants.k_{R065}$$ |
| `R066` | `C2H4` + `O3` | → | `HCHO` + 0.2199999988079071 `HO2` + 0.11999999731779099 `OH` + 0.23999999463558197 `CO` + 0.5199999809265137 `HCOOH` | $$CBMZRateConstants.k_{R066}$$ |
| `R067` | `C2H4` + `OH` | → | `XO2` + 1.559999942779541 `HCHO` + `HO2` + 0.2199999988079071 `ALD2` | $$CBMZRateConstants.k_{R067}$$ |
| `R068` | `OLET` + `O3` | → | 0.5699999928474426 `HCHO` + 0.4699999988079071 `ALD2` + 0.33000001311302185 `OH` + 0.25999999046325684 `HO2` + 0.07000000029802322 `CH3O2` + 0.05999999865889549 `ETHP` + 0.029999999329447746 `RO2` + 0.12999999523162842 `C2O3` + 0.03999999910593033 `MGLY` + 0.029999999329447746 `CH3OH` + 0.05999999865889549 `CH4` + 0.009999999776482582 `C2H6` + 0.3100000023841858 `CO` + 0.2199999988079071 `HCOOH` + 0.09000000357627869 `RCOOH` + 1.059999942779541 `XPAR` + 0.00800000037997961 `OLE1` | $$CBMZRateConstants.k_{R068}$$ |
| `R069` | `OLEI` + `O3` | → | 1.0299999713897705 `ALD2` + 0.07000000029802322 `AONE` + 0.6000000238418579 `OH` + 0.2199999988079071 `HO2` + 0.10000000149011612 `CH3O2` + 0.05000000074505806 `ETHP` + 0.09000000357627869 `RO2` + 0.10999999940395355 `ANO2` + 0.1899999976158142 `C2O3` + 0.07000000029802322 `MGLY` + 0.03999999910593033 `CH3OH` + 0.07999999821186066 `CH4` + 0.009999999776482582 `C2H6` + 0.30000001192092896 `CO` + 0.1599999964237213 `RCOOH` + 2.259999990463257 `XPAR` + 0.00800000037997961 `OLE1` | $$CBMZRateConstants.k_{R069}$$ |
| `R070` | `OLET` + `OH` | → | `XO2` + `HO2` + `HCHO` + `ALD2` + `XPAR` + 0.00800000037997961 `OLE1` | $$CBMZRateConstants.k_{R070}$$ |
| `R071` | `OLEI` + `OH` | → | `XO2` + `HO2` + 0.23000000417232513 `AONE` + 1.7699999809265137 `ALD2` + 2.2300000190734863 `XPAR` + 0.00800000037997961 `OLE1` | $$CBMZRateConstants.k_{R071}$$ |
| `R072` | `OLET` + `NO3` | → | `NAP` + 0.00800000037997961 `OLE1` | $$CBMZRateConstants.k_{R072}$$ |
| `R073` | `OLEI` + `NO3` | → | `NAP` + 0.00800000037997961 `OLE1` | $$CBMZRateConstants.k_{R073}$$ |
| `R074` | `TOL` + `OH` | → | 0.07999999821186066 `XO2` + 0.11999999731779099 `CRES` + 0.20000000298023224 `HO2` + 0.800000011920929 `TO2` + 0.039000000804662704 `ARO1` + 0.1080000028014183 `ARO2` | $$CBMZRateConstants.k_{R074}$$ |
| `R075` | `XYL` + `OH` | → | 0.5 `XO2` + 0.550000011920929 `HO2` + 0.05000000074505806 `CRES` + 0.800000011920929 `MGLY` + 1.100000023841858 `PAR` + 0.44999998807907104 `TO2` + 0.039000000804662704 `ARO1` + 0.1080000028014183 `ARO2` | $$CBMZRateConstants.k_{R075}$$ |
| `R076` | `TO2` + `NO` | → | 0.949999988079071 `NO2` + 0.949999988079071 `OPEN` + 0.949999988079071 `HO2` + 0.05000000074505806 `ONIT` | $$CBMZRateConstants.k_{R076}$$ |
| `R077` | `CRES` + `OH` | → | 0.4000000059604645 `CRO` + 0.6000000238418579 `XO2` + 0.6000000238418579 `HO2` + 0.30000001192092896 `OPEN` + 0.039000000804662704 `ARO1` + 0.1080000028014183 `ARO2` | $$CBMZRateConstants.k_{R077}$$ |
| `R078` | `CRES` + `NO3` | → | `CRO` + `HNO3` + 0.039000000804662704 `ARO1` + 0.1080000028014183 `ARO2` | $$CBMZRateConstants.k_{R078}$$ |
| `R079` | `CRO` + `NO2` | → | `ONIT` | $$CBMZRateConstants.k_{R079}$$ |
| `R080` | `OPEN` + `OH` | → | `XO2` + `C2O3` + 2 `CO` + 2 `HO2` + `HCHO` | $$CBMZRateConstants.k_{R080}$$ |
| `R081` | `OPEN` + `O3` | → | 0.029999999329447746 `ALD2` + 0.6200000047683716 `C2O3` + 0.699999988079071 `HCHO` + 0.6899999976158142 `CO` + 0.07999999821186066 `OH` + 0.029999999329447746 `XO2` + 0.7599999904632568 `HO2` + 0.20000000298023224 `MGLY` | $$CBMZRateConstants.k_{R081}$$ |
| `R082` | `ISOP` + `OH` | → | `ISOPP` + 0.07999999821186066 `XO2` | $$CBMZRateConstants.k_{R082}$$ |
| `R083` | `ISOP` + `O3` | → | 0.6000000238418579 `HCHO` + 0.6499999761581421 `ISOPRD` + 0.27000001072883606 `OH` + 0.07000000029802322 `CO` + 0.38999998569488525 `RCOOH` + 0.07000000029802322 `HO2` + 0.15000000596046448 `ALD2` + 0.20000000298023224 `XO2` + 0.20000000298023224 `C2O3` | $$CBMZRateConstants.k_{R083}$$ |
| `R084` | `ISOP` + `NO3` | → | `ISOPN` | $$CBMZRateConstants.k_{R084}$$ |
| `R085` | `ISOPRD` + `OH` | → | 0.5 `C2O3` + 0.5 `ISOPO2` + 0.20000000298023224 `XO2` | $$CBMZRateConstants.k_{R085}$$ |
| `R086` | `ISOPRD` + `O3` | → | 0.27000001072883606 `OH` + 0.10000000149011612 `HO2` + 0.10999999940395355 `C2O3` + 0.07000000029802322 `XO2` + 0.05000000074505806 `CH3O2` + 0.1599999964237213 `CO` + 0.15000000596046448 `HCHO` + 0.019999999552965164 `ALD2` + 0.09000000357627869 `AONE` + 0.8500000238418579 `MGLY` + 0.46000000834465027 `RCOOH` | $$CBMZRateConstants.k_{R086}$$ |
| `R087` | `ISOPRD` + `NO3` | → | 0.07000000029802322 `C2O3` + 0.07000000029802322 `HNO3` + 0.6399999856948853 `CO` + 0.2800000011920929 `HCHO` + 0.9300000071525574 `ONIT` + 0.2800000011920929 `ALD2` + 0.9300000071525574 `HO2` + 0.9300000071525574 `XO2` + 1.8600000143051147 `PAR` | $$CBMZRateConstants.k_{R087}$$ |
| `R088` | `ISOPP` + `NO` | → | 0.09000000357627869 `ONIT` + 0.9100000262260437 `NO2` + 0.9100000262260437 `HO2` + 0.6299999952316284 `HCHO` + 0.9100000262260437 `ISOPRD` + 0.18000000715255737 `PAR` | $$CBMZRateConstants.k_{R088}$$ |
| `R089` | `ISOPN` + `NO` | → | 1.2000000476837158 `NO2` + 0.800000011920929 `ONIT` + 0.800000011920929 `ALD2` + 0.800000011920929 `HO2` + 0.20000000298023224 `ISOPRD` + 1.600000023841858 `PAR` | $$CBMZRateConstants.k_{R089}$$ |
| `R090` | `ISOPO2` + `NO` | → | `NO2` + `HO2` + 0.5899999737739563 `CO` + 0.550000011920929 `ALD2` + 0.25 `HCHO` + 0.3400000035762787 `MGLY` + 0.6299999952316284 `AONE` | $$CBMZRateConstants.k_{R090}$$ |
| `R091` | `ISOPP` + `HO2` | → | `ROOH` | $$CBMZRateConstants.k_{R091}$$ |
| `R092` | `ISOPN` + `HO2` | → | `ONIT` + 2 `PAR` | $$CBMZRateConstants.k_{R092}$$ |
| `R093` | `ISOPO2` + `HO2` | → | `ROOH` | $$CBMZRateConstants.k_{R093}$$ |
| `R094` | `CH3OOH` + `OH` | → | 0.699999988079071 `CH3O2` + 0.30000001192092896 `HCHO` + 0.30000001192092896 `OH` | $$CBMZRateConstants.k_{R094}$$ |
| `R095` | `ETHOOH` + `OH` | → | 0.699999988079071 `ETHP` + 0.30000001192092896 `ALD2` + 0.30000001192092896 `OH` | $$CBMZRateConstants.k_{R095}$$ |
| `R096` | `ROOH` + `OH` | → | 0.7699999809265137 `RO2` + 0.1899999976158142 `MGLY` + 0.03999999910593033 `ALD2` + 0.23000001907348633 `OH` + 0.41999998688697815 `XPAR` | $$CBMZRateConstants.k_{R096}$$ |
| `R097` | `ONIT` + `OH` | → | `NAP` | $$CBMZRateConstants.k_{R097}$$ |
| `R098` | `C2O3` + `NO2` | → | `PAN` | $$CBMZRateConstants.k_{R098}$$ |
| `R099` | `PAN` | → | `C2O3` + `NO2` | $$CBMZRateConstants.k_{R099}$$ |
| `R100` | `CH3OH` + `OH` | → | `HCHO` + `HO2` | $$CBMZRateConstants.k_{R100}$$ |
| `R101` | `CH3O2` + `NO` | → | `HCHO` + `HO2` + `NO2` | $$CBMZRateConstants.k_{R101}$$ |
| `R102` | `ETHP` + `NO` | → | `ALD2` + `HO2` + `NO2` | $$CBMZRateConstants.k_{R102}$$ |
| `R103` | `RO2` + `NO` | → | 0.1599999964237213 `ONIT` + 0.8399999737739563 `NO2` + 0.3400000035762787 `XO2` + 0.6200000047683716 `AONE` + 0.25 `ALD2` + 0.07999999821186066 `ETHP` + 0.7599999904632568 `HO2` + 1.6799999475479126 `XPAR` | $$CBMZRateConstants.k_{R103}$$ |
| `R104` | `C2O3` + `NO` | → | `NO2` + `CH3O2` | $$CBMZRateConstants.k_{R104}$$ |
| `R105` | `ANO2` + `NO` | → | `NO2` + `C2O3` + `HCHO` | $$CBMZRateConstants.k_{R105}$$ |
| `R106` | `NAP` + `NO` | → | 1.5 `NO2` + 0.5 `HCHO` + 0.5 `ALD2` + 0.5 `ONIT` + 0.5 `HO2` + `XPAR` | $$CBMZRateConstants.k_{R106}$$ |
| `R107` | `XO2` + `NO` | → | `NO2` | $$CBMZRateConstants.k_{R107}$$ |
| `R108` | `CH3O2` + `NO3` | → | `HCHO` + `HO2` + `NO2` | $$CBMZRateConstants.k_{R108}$$ |
| `R109` | `ETHP` + `NO3` | → | `ALD2` + `HO2` + `NO2` | $$CBMZRateConstants.k_{R109}$$ |
| `R110` | `RO2` + `NO3` | → | `NO2` + 0.4000000059604645 `XO2` + 0.7400000095367432 `AONE` + 0.30000001192092896 `ALD2` + 0.10000000149011612 `ETHP` + 0.8999999761581421 `HO2` + 1.9800000190734863 `XPAR` | $$CBMZRateConstants.k_{R110}$$ |
| `R111` | `C2O3` + `NO3` | → | `NO2` + `CH3O2` | $$CBMZRateConstants.k_{R111}$$ |
| `R112` | `ANO2` + `NO3` | → | `NO2` + `C2O3` + `HCHO` | $$CBMZRateConstants.k_{R112}$$ |
| `R113` | `NAP` + `NO3` | → | 1.5 `NO2` + 0.5 `HCHO` + 0.5 `ALD2` + 0.5 `ONIT` + 0.5 `HO2` + `XPAR` | $$CBMZRateConstants.k_{R113}$$ |
| `R114` | `XO2` + `NO3` | → | `NO2` | $$CBMZRateConstants.k_{R114}$$ |
| `R115` | `CH3O2` + `HO2` | → | `CH3OOH` | $$CBMZRateConstants.k_{R115}$$ |
| `R116` | `ETHP` + `HO2` | → | `ETHOOH` | $$CBMZRateConstants.k_{R116}$$ |
| `R117` | `RO2` + `HO2` | → | `ROOH` | $$CBMZRateConstants.k_{R117}$$ |
| `R118` | `C2O3` + `HO2` | → | 0.4000000059604645 `RCOOH` + 0.4000000059604645 `O3` | $$CBMZRateConstants.k_{R118}$$ |
| `R119` | `ANO2` + `HO2` | → | `ROOH` | $$CBMZRateConstants.k_{R119}$$ |
| `R120` | `NAP` + `HO2` | → | `ONIT` | $$CBMZRateConstants.k_{R120}$$ |
| `R121` | `XO2` + `HO2` | → |  | $$CBMZRateConstants.k_{R121}$$ |
| `R122` | `ANOL` + `OH` | → | `ALD2` + `HO2` | $$CBMZRateConstants.k_{R122}$$ |
| `R123` | `PAR` + `XPAR` | → |  | $$CBMZRateConstants.k_{R123}$$ |
| `R127` | `CH3O2` | → | 0.6600000262260437 `HCHO` + 0.3199999928474426 `HO2` + 0.3400000035762787 `CH3OH` | $$CBMZRateConstants.k_{R127}$$ |
| `R128` | `ETHP` | → | 0.800000011920929 `ALD2` + 0.6000000238418579 `HO2` + 0.20000000298023224 `C2H6` | $$CBMZRateConstants.k_{R128}$$ |
| `R129` | `RO2` | → | 0.23999999463558197 `XO2` + 0.20999999344348907 `ALD2` + 0.5699999928474426 `AONE` + 0.05999999865889549 `ETHP` + 0.5400000214576721 `HO2` + 1.25 `XPAR` | $$CBMZRateConstants.k_{R129}$$ |
| `R130` | `C2O3` | → | `CH3O2` | $$CBMZRateConstants.k_{R130}$$ |
| `R131` | `ANO2` | → | 0.699999988079071 `C2O3` + 0.699999988079071 `HCHO` + 0.15000000596046448 `MGLY` + 0.15000000596046448 `AONE` | $$CBMZRateConstants.k_{R131}$$ |
| `R132` | `NAP` | → | 0.5 `NO2` + 0.5 `HCHO` + 0.5 `ALD2` + 0.5 `ONIT` + `XPAR` | $$CBMZRateConstants.k_{R132}$$ |
| `R133` | `ISOPP` | → | `ISOPRD` | $$CBMZRateConstants.k_{R133}$$ |
| `R134` | `ISOPN` | → | `ALD2` + `ONIT` + 2 `PAR` | $$CBMZRateConstants.k_{R134}$$ |
| `R135` | `ISOPO2` | → | 0.5 `ALD2` + 0.5 `AONE` | $$CBMZRateConstants.k_{R135}$$ |
| `R136` | `XO2` | → |  | $$CBMZRateConstants.k_{R136}$$ |
| `R137` | `API` + `OH` | → | 0.006399999838322401 `API1` + 0.054999999701976776 `API2` | $$CBMZRateConstants.k_{R137}$$ |
| `R138` | `API` + `NO3` | → |  | $$CBMZRateConstants.k_{R138}$$ |
| `R139` | `API` + `O3` | → | 0.02199999988079071 `API1` + 0.1899999976158142 `API2` | $$CBMZRateConstants.k_{R139}$$ |
| `R140` | `LIM` + `OH` | → | 0.03700000047683716 `LIM1` + 0.0560000017285347 `LIM2` | $$CBMZRateConstants.k_{R140}$$ |
| `R141` | `LIM` + `NO3` | → |  | $$CBMZRateConstants.k_{R141}$$ |
| `R142` | `LIM` + `O3` | → | 0.12999999523162842 `LIM1` + 0.1899999976158142 `LIM2` | $$CBMZRateConstants.k_{R142}$$ |

## Raw .esm

<details><summary>Raw .esm JSON (this component)</summary>

```json
{
  "reference": {
    "notes": "WRF v4.8.0 chem/KPP/mechanisms/cbmz_mosaic/cbmz_mosaic.eqn (142 reactions, of which the three identity rows 124-126 are omitted here as KPP itself omits them from Fun) and cbmz_mosaic.spc (66 variable + 2 fixed species). WRF species names are the KPP names unchanged apart from case (cbmz_mosaic_wrfkpp.equiv)."
  },
  "species": {
    "H2SO4": {
      "units": "molec/cm^3",
      "default": 167793844.05364805,
      "description": "CBM-Z species H2SO4 (KPP VAR index 1); default = the surface-noon state of the reference column."
    },
    "HCl": {
      "units": "molec/cm^3",
      "constant": true,
      "default": 6853211902.568538,
      "description": "HCl (KPP VAR index 2), a RESERVOIR species of this mechanism. It is a KPP VAR species, but its only appearance in cbmz_mosaic.eqn is the identity row {124:104} HCl = HCl, which has zero net stoichiometry and which KPP eliminates from Fun along with the reaction; the generated code writes Vdot = 0 for it and this document says the same thing with constant: true. HCl is in the mechanism because MOSAIC partitions it into the aerosol, not because the gas phase does anything to it, so a coupled document that runs the aerosol owns this state -- which is also why the gas mechanism must not own it (CLAUDE.md: a component does not own state a consumer will also drive). Default = the surface-noon state of the reference column."
    },
    "NH3": {
      "units": "molec/cm^3",
      "constant": true,
      "default": 14056082.525449336,
      "description": "NH3 (KPP VAR index 3), a RESERVOIR species of this mechanism. It is a KPP VAR species, but its only appearance in cbmz_mosaic.eqn is the identity row {125:105} NH3 = NH3, which has zero net stoichiometry and which KPP eliminates from Fun along with the reaction; the generated code writes Vdot = 0 for it and this document says the same thing with constant: true. NH3 is in the mechanism because MOSAIC partitions it into the aerosol, not because the gas phase does anything to it, so a coupled document that runs the aerosol owns this state -- which is also why the gas mechanism must not own it (CLAUDE.md: a component does not own state a consumer will also drive). Default = the surface-noon state of the reference column."
    },
    "HCOOH": {
      "units": "molec/cm^3",
      "default": 940608081.176528,
      "description": "CBM-Z species HCOOH (KPP VAR index 4); default = the surface-noon state of the reference column."
    },
    "RCOOH": {
      "units": "molec/cm^3",
      "default": 1871595543.3164022,
      "description": "CBM-Z species RCOOH (KPP VAR index 5); default = the surface-noon state of the reference column."
    },
    "ARO1": {
      "units": "molec/cm^3",
      "default": 0.019269287283393336,
      "description": "CBM-Z species ARO1 (KPP VAR index 6); default = the surface-noon state of the reference column."
    },
    "ARO2": {
      "units": "molec/cm^3",
      "default": 0.049231992040399915,
      "description": "CBM-Z species ARO2 (KPP VAR index 7); default = the surface-noon state of the reference column."
    },
    "ALK1": {
      "units": "molec/cm^3",
      "default": 41404903.617511705,
      "description": "CBM-Z species ALK1 (KPP VAR index 8); default = the surface-noon state of the reference column."
    },
    "OLE1": {
      "units": "molec/cm^3",
      "default": 23412777.21823148,
      "description": "CBM-Z species OLE1 (KPP VAR index 9); default = the surface-noon state of the reference column."
    },
    "API1": {
      "units": "molec/cm^3",
      "default": 0.020963994745431522,
      "description": "CBM-Z species API1 (KPP VAR index 10); default = the surface-noon state of the reference column."
    },
    "API2": {
      "units": "molec/cm^3",
      "default": 0.16323119740707312,
      "description": "CBM-Z species API2 (KPP VAR index 11); default = the surface-noon state of the reference column."
    },
    "LIM1": {
      "units": "molec/cm^3",
      "default": 0.11241999951580842,
      "description": "CBM-Z species LIM1 (KPP VAR index 12); default = the surface-noon state of the reference column."
    },
    "LIM2": {
      "units": "molec/cm^3",
      "default": 0.16322906187546485,
      "description": "CBM-Z species LIM2 (KPP VAR index 13); default = the surface-noon state of the reference column."
    },
    "SO2": {
      "units": "molec/cm^3",
      "default": 1776460782.9190242,
      "description": "CBM-Z species SO2 (KPP VAR index 14); default = the surface-noon state of the reference column."
    },
    "O1D": {
      "units": "molec/cm^3",
      "default": 0.015631994976912787,
      "description": "CBM-Z species O1D (KPP VAR index 15); default = the surface-noon state of the reference column."
    },
    "ANOL": {
      "units": "molec/cm^3",
      "default": 0.0023344358935166254,
      "description": "CBM-Z species ANOL (KPP VAR index 16); default = the surface-noon state of the reference column."
    },
    "H2O2": {
      "units": "molec/cm^3",
      "default": 34609555069.201675,
      "description": "CBM-Z species H2O2 (KPP VAR index 17); default = the surface-noon state of the reference column."
    },
    "PAN": {
      "units": "molec/cm^3",
      "default": 76961905.56287676,
      "description": "CBM-Z species PAN (KPP VAR index 18); default = the surface-noon state of the reference column."
    },
    "TOL": {
      "units": "molec/cm^3",
      "default": 0.17251449172224936,
      "description": "CBM-Z species TOL (KPP VAR index 19); default = the surface-noon state of the reference column."
    },
    "N2O5": {
      "units": "molec/cm^3",
      "default": 220.88139920702284,
      "description": "CBM-Z species N2O5 (KPP VAR index 20); default = the surface-noon state of the reference column."
    },
    "XYL": {
      "units": "molec/cm^3",
      "default": 0.06824991934412515,
      "description": "CBM-Z species XYL (KPP VAR index 21); default = the surface-noon state of the reference column."
    },
    "CH4": {
      "units": "molec/cm^3",
      "default": 39614358539959.875,
      "description": "CBM-Z species CH4 (KPP VAR index 22); default = the surface-noon state of the reference column."
    },
    "CRO": {
      "units": "molec/cm^3",
      "default": 0.002334436047996632,
      "description": "CBM-Z species CRO (KPP VAR index 23); default = the surface-noon state of the reference column."
    },
    "API": {
      "units": "molec/cm^3",
      "default": 0.002334436047996632,
      "description": "CBM-Z species API (KPP VAR index 24); default = the surface-noon state of the reference column."
    },
    "LIM": {
      "units": "molec/cm^3",
      "default": 0.002334436047996632,
      "description": "CBM-Z species LIM (KPP VAR index 25); default = the surface-noon state of the reference column."
    },
    "HNO4": {
      "units": "molec/cm^3",
      "default": 680922.8781017046,
      "description": "CBM-Z species HNO4 (KPP VAR index 26); default = the surface-noon state of the reference column."
    },
    "TO2": {
      "units": "molec/cm^3",
      "default": 0.00762607976860755,
      "description": "CBM-Z species TO2 (KPP VAR index 27); default = the surface-noon state of the reference column."
    },
    "C2H6": {
      "units": "molec/cm^3",
      "default": 14786722795.741589,
      "description": "CBM-Z species C2H6 (KPP VAR index 28); default = the surface-noon state of the reference column."
    },
    "XPAR": {
      "units": "molec/cm^3",
      "default": 325848.33383532846,
      "description": "CBM-Z species XPAR (KPP VAR index 29); default = the surface-noon state of the reference column."
    },
    "ETHOOH": {
      "units": "molec/cm^3",
      "default": 11751147678.880539,
      "description": "CBM-Z species ETHOOH (KPP VAR index 30); default = the surface-noon state of the reference column."
    },
    "HONO": {
      "units": "molec/cm^3",
      "default": 2089409.45981405,
      "description": "CBM-Z species HONO (KPP VAR index 31); default = the surface-noon state of the reference column."
    },
    "CH3OOH": {
      "units": "molec/cm^3",
      "default": 33300024418.017097,
      "description": "CBM-Z species CH3OOH (KPP VAR index 32); default = the surface-noon state of the reference column."
    },
    "C2H4": {
      "units": "molec/cm^3",
      "default": 2811012193.6878138,
      "description": "CBM-Z species C2H4 (KPP VAR index 33); default = the surface-noon state of the reference column."
    },
    "CH3OH": {
      "units": "molec/cm^3",
      "default": 1396016519.0598223,
      "description": "CBM-Z species CH3OH (KPP VAR index 34); default = the surface-noon state of the reference column."
    },
    "CRES": {
      "units": "molec/cm^3",
      "default": 0.026854379180866954,
      "description": "CBM-Z species CRES (KPP VAR index 35); default = the surface-noon state of the reference column."
    },
    "O3P": {
      "units": "molec/cm^3",
      "default": 3178.723362318046,
      "description": "CBM-Z species O3P (KPP VAR index 36); default = the surface-noon state of the reference column."
    },
    "HNO3": {
      "units": "molec/cm^3",
      "default": 1281738355.665585,
      "description": "CBM-Z species HNO3 (KPP VAR index 37); default = the surface-noon state of the reference column."
    },
    "CO": {
      "units": "molec/cm^3",
      "default": 1859614695183.867,
      "description": "CBM-Z species CO (KPP VAR index 38); default = the surface-noon state of the reference column."
    },
    "ISOPN": {
      "units": "molec/cm^3",
      "default": 0.002334436047996632,
      "description": "CBM-Z species ISOPN (KPP VAR index 39); default = the surface-noon state of the reference column."
    },
    "PAR": {
      "units": "molec/cm^3",
      "default": 82446455956.48032,
      "description": "CBM-Z species PAR (KPP VAR index 40); default = the surface-noon state of the reference column."
    },
    "OPEN": {
      "units": "molec/cm^3",
      "default": 0.03164054794570781,
      "description": "CBM-Z species OPEN (KPP VAR index 41); default = the surface-noon state of the reference column."
    },
    "ISOPP": {
      "units": "molec/cm^3",
      "default": 0.002334436047996632,
      "description": "CBM-Z species ISOPP (KPP VAR index 42); default = the surface-noon state of the reference column."
    },
    "ISOPO2": {
      "units": "molec/cm^3",
      "default": 0.002334436047996632,
      "description": "CBM-Z species ISOPO2 (KPP VAR index 43); default = the surface-noon state of the reference column."
    },
    "OLET": {
      "units": "molec/cm^3",
      "default": 488564804.74004686,
      "description": "CBM-Z species OLET (KPP VAR index 44); default = the surface-noon state of the reference column."
    },
    "ISOP": {
      "units": "molec/cm^3",
      "default": 0.0023344358935166254,
      "description": "CBM-Z species ISOP (KPP VAR index 45); default = the surface-noon state of the reference column."
    },
    "HCHO": {
      "units": "molec/cm^3",
      "default": 13675582656.10723,
      "description": "CBM-Z species HCHO (KPP VAR index 46); default = the surface-noon state of the reference column."
    },
    "XO2": {
      "units": "molec/cm^3",
      "default": 28514423.691775426,
      "description": "CBM-Z species XO2 (KPP VAR index 47); default = the surface-noon state of the reference column."
    },
    "AONE": {
      "units": "molec/cm^3",
      "default": 1646337413.6016686,
      "description": "CBM-Z species AONE (KPP VAR index 48); default = the surface-noon state of the reference column."
    },
    "OLEI": {
      "units": "molec/cm^3",
      "default": 1361143.7044709132,
      "description": "CBM-Z species OLEI (KPP VAR index 49); default = the surface-noon state of the reference column."
    },
    "MGLY": {
      "units": "molec/cm^3",
      "default": 22782305.734912343,
      "description": "CBM-Z species MGLY (KPP VAR index 50); default = the surface-noon state of the reference column."
    },
    "ETHP": {
      "units": "molec/cm^3",
      "default": 60357708.15285586,
      "description": "CBM-Z species ETHP (KPP VAR index 51); default = the surface-noon state of the reference column."
    },
    "NAP": {
      "units": "molec/cm^3",
      "default": 60865.86883023894,
      "description": "CBM-Z species NAP (KPP VAR index 52); default = the surface-noon state of the reference column."
    },
    "ALD2": {
      "units": "molec/cm^3",
      "default": 5105662743.560515,
      "description": "CBM-Z species ALD2 (KPP VAR index 53); default = the surface-noon state of the reference column."
    },
    "CH3O2": {
      "units": "molec/cm^3",
      "default": 532135723.9773575,
      "description": "CBM-Z species CH3O2 (KPP VAR index 54); default = the surface-noon state of the reference column."
    },
    "ISOPRD": {
      "units": "molec/cm^3",
      "default": 0.02044606406674669,
      "description": "CBM-Z species ISOPRD (KPP VAR index 55); default = the surface-noon state of the reference column."
    },
    "ROOH": {
      "units": "molec/cm^3",
      "default": 1155927542.929869,
      "description": "CBM-Z species ROOH (KPP VAR index 56); default = the surface-noon state of the reference column."
    },
    "ANO2": {
      "units": "molec/cm^3",
      "default": 288706.23094594415,
      "description": "CBM-Z species ANO2 (KPP VAR index 57); default = the surface-noon state of the reference column."
    },
    "RO2": {
      "units": "molec/cm^3",
      "default": 21524268.839473903,
      "description": "CBM-Z species RO2 (KPP VAR index 58); default = the surface-noon state of the reference column."
    },
    "ONIT": {
      "units": "molec/cm^3",
      "default": 35702621.324967004,
      "description": "CBM-Z species ONIT (KPP VAR index 59); default = the surface-noon state of the reference column."
    },
    "NO3": {
      "units": "molec/cm^3",
      "default": 71597.9041400192,
      "description": "CBM-Z species NO3 (KPP VAR index 60); default = the surface-noon state of the reference column."
    },
    "NO": {
      "units": "molec/cm^3",
      "default": 102327007.9526251,
      "description": "CBM-Z species NO (KPP VAR index 61); default = the surface-noon state of the reference column."
    },
    "NO2": {
      "units": "molec/cm^3",
      "default": 380883629.9772625,
      "description": "CBM-Z species NO2 (KPP VAR index 62); default = the surface-noon state of the reference column."
    },
    "OH": {
      "units": "molec/cm^3",
      "default": 3333652.469351868,
      "description": "CBM-Z species OH (KPP VAR index 63); default = the surface-noon state of the reference column."
    },
    "O3": {
      "units": "molec/cm^3",
      "default": 598460989073.2762,
      "description": "CBM-Z species O3 (KPP VAR index 64); default = the surface-noon state of the reference column."
    },
    "HO2": {
      "units": "molec/cm^3",
      "default": 385375296.0868791,
      "description": "CBM-Z species HO2 (KPP VAR index 65); default = the surface-noon state of the reference column."
    },
    "C2O3": {
      "units": "molec/cm^3",
      "default": 30461029.609013133,
      "description": "CBM-Z species C2O3 (KPP VAR index 66); default = the surface-noon state of the reference column."
    },
    "H2O": {
      "units": "molec/cm^3",
      "constant": true,
      "default": 5.741257675631493e+17,
      "description": "H2O, a FIXED species of cbmz_mosaic.spc (#DEFFIX): it takes part in mass action but the mechanism does not advance it. Default = the surface-noon state of the reference column."
    },
    "M": {
      "units": "molec/cm^3",
      "constant": true,
      "default": 2.334435809094009e+19,
      "description": "M, a FIXED species of cbmz_mosaic.spc (#DEFFIX): it takes part in mass action but the mechanism does not advance it. Default = the surface-noon state of the reference column."
    }
  },
  "parameters": {},
  "reactions": [
    {
      "id": "R001",
      "name": "J01",
      "substrates": [
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO",
          "stoichiometry": 1
        },
        {
          "species": "O3P",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R001",
      "reference": {
        "notes": "cbmz_mosaic.eqn {001:J01} NO2 + hv = NO + O3P"
      }
    },
    {
      "id": "R002",
      "name": "J02",
      "substrates": [
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 0.8899999856948853
        },
        {
          "species": "O3P",
          "stoichiometry": 0.8899999856948853
        },
        {
          "species": "NO",
          "stoichiometry": 0.10999999940395355
        }
      ],
      "rate": "CBMZRateConstants.k_R002",
      "reference": {
        "notes": "cbmz_mosaic.eqn {002:J02} NO3 + hv = .89 NO2 + .89 O3P + .11 NO"
      }
    },
    {
      "id": "R003",
      "name": "J03",
      "substrates": [
        {
          "species": "HONO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R003",
      "reference": {
        "notes": "cbmz_mosaic.eqn {003:J03} HONO + hv = OH + NO"
      }
    },
    {
      "id": "R004",
      "name": "J04",
      "substrates": [
        {
          "species": "HNO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R004",
      "reference": {
        "notes": "cbmz_mosaic.eqn {004:J04} HNO3 + hv = OH + NO2"
      }
    },
    {
      "id": "R005",
      "name": "J05",
      "substrates": [
        {
          "species": "HNO4",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R005",
      "reference": {
        "notes": "cbmz_mosaic.eqn {005:J05} HNO4 + hv = HO2 + NO2"
      }
    },
    {
      "id": "R006",
      "name": "J06",
      "substrates": [
        {
          "species": "N2O5",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R006",
      "reference": {
        "notes": "cbmz_mosaic.eqn {006:J06} N2O5 + hv = NO2 + NO3"
      }
    },
    {
      "id": "R007",
      "name": "J07",
      "substrates": [
        {
          "species": "O3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "O3P",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R007",
      "reference": {
        "notes": "cbmz_mosaic.eqn {007:J07} O3 + hv = O3P"
      }
    },
    {
      "id": "R008",
      "name": "J08",
      "substrates": [
        {
          "species": "O3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "O1D",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R008",
      "reference": {
        "notes": "cbmz_mosaic.eqn {008:J08} O3 + hv = O1D"
      }
    },
    {
      "id": "R009",
      "name": "J09",
      "substrates": [
        {
          "species": "H2O2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "OH",
          "stoichiometry": 2
        }
      ],
      "rate": "CBMZRateConstants.k_R009",
      "reference": {
        "notes": "cbmz_mosaic.eqn {009:J09} H2O2 + hv = 2 OH"
      }
    },
    {
      "id": "R010",
      "name": "J10",
      "substrates": [
        {
          "species": "HCHO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HO2",
          "stoichiometry": 2
        },
        {
          "species": "CO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R010",
      "reference": {
        "notes": "cbmz_mosaic.eqn {010:J10} HCHO + hv = 2 HO2 + CO"
      }
    },
    {
      "id": "R011",
      "name": "J11",
      "substrates": [
        {
          "species": "HCHO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "CO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R011",
      "reference": {
        "notes": "cbmz_mosaic.eqn {011:J11} HCHO + hv = CO"
      }
    },
    {
      "id": "R012",
      "name": "J12",
      "substrates": [
        {
          "species": "CH3OOH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HCHO",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R012",
      "reference": {
        "notes": "cbmz_mosaic.eqn {012:J12} CH3OOH + hv = HCHO + HO2 + OH"
      }
    },
    {
      "id": "R013",
      "name": "J13",
      "substrates": [
        {
          "species": "ETHOOH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ALD2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R013",
      "reference": {
        "notes": "cbmz_mosaic.eqn {013:J13} ETHOOH + hv = ALD2 + HO2 + OH"
      }
    },
    {
      "id": "R014",
      "name": "J14",
      "substrates": [
        {
          "species": "ALD2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "CH3O2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "CO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R014",
      "reference": {
        "notes": "cbmz_mosaic.eqn {014:J14} ALD2 + hv = CH3O2 + HO2 + CO"
      }
    },
    {
      "id": "R015",
      "name": "J15",
      "substrates": [
        {
          "species": "AONE",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "CH3O2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R015",
      "reference": {
        "notes": "cbmz_mosaic.eqn {015:J15} AONE + hv = C2O3 + CH3O2"
      }
    },
    {
      "id": "R016",
      "name": "J16",
      "substrates": [
        {
          "species": "MGLY",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "CO",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R016",
      "reference": {
        "notes": "cbmz_mosaic.eqn {016:J16} MGLY + hv = C2O3 + CO + HO2"
      }
    },
    {
      "id": "R017",
      "name": "J17",
      "substrates": [
        {
          "species": "OPEN",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "CO",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R017",
      "reference": {
        "notes": "cbmz_mosaic.eqn {017:J17} OPEN + hv = C2O3 + CO + HO2"
      }
    },
    {
      "id": "R018",
      "name": "J18",
      "substrates": [
        {
          "species": "ROOH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "XO2",
          "stoichiometry": 0.4000000059604645
        },
        {
          "species": "AONE",
          "stoichiometry": 0.7400000095367432
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.30000001192092896
        },
        {
          "species": "ETHP",
          "stoichiometry": 0.10000000149011612
        },
        {
          "species": "HO2",
          "stoichiometry": 0.8999999761581421
        },
        {
          "species": "XPAR",
          "stoichiometry": 1.9800000190734863
        }
      ],
      "rate": "CBMZRateConstants.k_R018",
      "reference": {
        "notes": "cbmz_mosaic.eqn {018:J18} ROOH + hv = OH + 0.4 XO2 + 0.74 AONE + 0.3 ALD2 + 0.1 ETHP + 0.9 HO2 + 1.98 XPAR"
      }
    },
    {
      "id": "R019",
      "name": "J19",
      "substrates": [
        {
          "species": "ONIT",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        },
        {
          "species": "XO2",
          "stoichiometry": 0.4099999964237213
        },
        {
          "species": "AONE",
          "stoichiometry": 0.7400000095367432
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.30000001192092896
        },
        {
          "species": "ETHP",
          "stoichiometry": 0.10000000149011612
        },
        {
          "species": "HO2",
          "stoichiometry": 0.8999999761581421
        },
        {
          "species": "XPAR",
          "stoichiometry": 1.9800000190734863
        }
      ],
      "rate": "CBMZRateConstants.k_R019",
      "reference": {
        "notes": "cbmz_mosaic.eqn {019:J19} ONIT + hv = NO2 + 0.41 XO2 + 0.74 AONE + 0.3 ALD2 + 0.1 ETHP + 0.9 HO2+ 1.98 XPAR"
      }
    },
    {
      "id": "R020",
      "name": "J20",
      "substrates": [
        {
          "species": "ISOPRD",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "C2O3",
          "stoichiometry": 0.9700000286102295
        },
        {
          "species": "HO2",
          "stoichiometry": 0.33000001311302185
        },
        {
          "species": "CO",
          "stoichiometry": 0.33000001311302185
        },
        {
          "species": "CH3O2",
          "stoichiometry": 0.699999988079071
        },
        {
          "species": "HCHO",
          "stoichiometry": 0.20000000298023224
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.07000000029802322
        },
        {
          "species": "AONE",
          "stoichiometry": 0.029999999329447746
        }
      ],
      "rate": "CBMZRateConstants.k_R020",
      "reference": {
        "notes": "cbmz_mosaic.eqn {020:J20} ISOPRD + hv = 0.97 C2O3 + 0.33 HO2 + 0.33 CO + 0.7 CH3O2 + 0.2 HCHO + 0.07 ALD2 + 0.03 AONE"
      }
    },
    {
      "id": "R021",
      "name": "001",
      "substrates": [
        {
          "species": "O1D",
          "stoichiometry": 1
        },
        {
          "species": "M",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "O3P",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R021",
      "reference": {
        "notes": "cbmz_mosaic.eqn {021:001} O1D+M=O3P"
      }
    },
    {
      "id": "R022",
      "name": "002",
      "substrates": [
        {
          "species": "O1D",
          "stoichiometry": 1
        },
        {
          "species": "H2O",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "OH",
          "stoichiometry": 2
        }
      ],
      "rate": "CBMZRateConstants.k_R022",
      "reference": {
        "notes": "cbmz_mosaic.eqn {022:002} O1D+H2O = 2 OH"
      }
    },
    {
      "id": "R023",
      "name": "003",
      "substrates": [
        {
          "species": "O3P",
          "stoichiometry": 1
        },
        {
          "species": "M",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "O3",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R023",
      "reference": {
        "notes": "cbmz_mosaic.eqn {023:003} O3P+M = O3"
      }
    },
    {
      "id": "R024",
      "name": "004",
      "substrates": [
        {
          "species": "O3P",
          "stoichiometry": 1
        },
        {
          "species": "O3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "M",
          "stoichiometry": 0.41999998688697815
        }
      ],
      "rate": "CBMZRateConstants.k_R024",
      "reference": {
        "notes": "cbmz_mosaic.eqn {024:004} O3P + O3 =0.42M"
      }
    },
    {
      "id": "R025",
      "name": "005",
      "substrates": [
        {
          "species": "O3P",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R025",
      "reference": {
        "notes": "cbmz_mosaic.eqn {025:005} O3P + NO2 = NO"
      }
    },
    {
      "id": "R026",
      "name": "006",
      "substrates": [
        {
          "species": "O3P",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R026",
      "reference": {
        "notes": "cbmz_mosaic.eqn {026:006} O3P + NO2 = NO3"
      }
    },
    {
      "id": "R027",
      "name": "007",
      "substrates": [
        {
          "species": "O3P",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R027",
      "reference": {
        "notes": "cbmz_mosaic.eqn {027:007} O3P + NO = NO2"
      }
    },
    {
      "id": "R028",
      "name": "008",
      "substrates": [
        {
          "species": "O3",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R028",
      "reference": {
        "notes": "cbmz_mosaic.eqn {028:008} O3 + NO = NO2"
      }
    },
    {
      "id": "R029",
      "name": "009",
      "substrates": [
        {
          "species": "O3",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R029",
      "reference": {
        "notes": "cbmz_mosaic.eqn {029:009} O3 + NO2 = NO3"
      }
    },
    {
      "id": "R030",
      "name": "010",
      "substrates": [
        {
          "species": "O3",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R030",
      "reference": {
        "notes": "cbmz_mosaic.eqn {030:010} O3 + OH = HO2"
      }
    },
    {
      "id": "R031",
      "name": "011",
      "substrates": [
        {
          "species": "O3",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R031",
      "reference": {
        "notes": "cbmz_mosaic.eqn {031:011} O3 + HO2 = OH"
      }
    },
    {
      "id": "R032",
      "name": "012",
      "substrates": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "M",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "H2O",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R032",
      "reference": {
        "notes": "cbmz_mosaic.eqn {032:012} OH+M = HO2+H2O"
      }
    },
    {
      "id": "R033",
      "name": "013",
      "substrates": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HONO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R033",
      "reference": {
        "notes": "cbmz_mosaic.eqn {033:013} OH + NO = HONO"
      }
    },
    {
      "id": "R034",
      "name": "014",
      "substrates": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HNO3",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R034",
      "reference": {
        "notes": "cbmz_mosaic.eqn {034:014} OH + NO2 = HNO3"
      }
    },
    {
      "id": "R035",
      "name": "015",
      "substrates": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R035",
      "reference": {
        "notes": "cbmz_mosaic.eqn {035:015} OH + NO3 = HO2 + NO2"
      }
    },
    {
      "id": "R036",
      "name": "016",
      "substrates": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "HONO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R036",
      "reference": {
        "notes": "cbmz_mosaic.eqn {036:016} OH + HONO = NO2"
      }
    },
    {
      "id": "R037",
      "name": "017",
      "substrates": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "HNO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R037",
      "reference": {
        "notes": "cbmz_mosaic.eqn {037:017} OH + HNO3 = NO3"
      }
    },
    {
      "id": "R038",
      "name": "018",
      "substrates": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "HNO4",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R038",
      "reference": {
        "notes": "cbmz_mosaic.eqn {038:018} OH + HNO4 = NO2"
      }
    },
    {
      "id": "R039",
      "name": "019",
      "substrates": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "H2O",
          "stoichiometry": 1
        },
        {
          "species": "M",
          "stoichiometry": 0.20999999344348907
        }
      ],
      "rate": "CBMZRateConstants.k_R039",
      "reference": {
        "notes": "cbmz_mosaic.eqn {039:019} OH + HO2 = H2O +0.21M"
      }
    },
    {
      "id": "R040",
      "name": "020",
      "substrates": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "H2O2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R040",
      "reference": {
        "notes": "cbmz_mosaic.eqn {040:020} OH + H2O2 = HO2"
      }
    },
    {
      "id": "R041",
      "name": "021",
      "substrates": [
        {
          "species": "HO2",
          "stoichiometry": 2
        }
      ],
      "products": [
        {
          "species": "H2O2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R041",
      "reference": {
        "notes": "cbmz_mosaic.eqn {041:021} HO2 + HO2 = H2O2"
      }
    },
    {
      "id": "R042",
      "name": "022",
      "substrates": [
        {
          "species": "HO2",
          "stoichiometry": 2
        },
        {
          "species": "H2O",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "H2O2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R042",
      "reference": {
        "notes": "cbmz_mosaic.eqn {042:022} HO2 + HO2 + H2O = H2O2"
      }
    },
    {
      "id": "R043",
      "name": "023",
      "substrates": [
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R043",
      "reference": {
        "notes": "cbmz_mosaic.eqn {043:023} HO2 + NO = OH + NO2"
      }
    },
    {
      "id": "R044",
      "name": "024",
      "substrates": [
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HNO4",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R044",
      "reference": {
        "notes": "cbmz_mosaic.eqn {044:024} HO2 + NO2 = HNO4"
      }
    },
    {
      "id": "R045",
      "name": "025",
      "substrates": [
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HONO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R045",
      "reference": {
        "notes": "cbmz_mosaic.eqn {045:025} HO2 + NO2 = HONO"
      }
    },
    {
      "id": "R046",
      "name": "026",
      "substrates": [
        {
          "species": "HNO4",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R046",
      "reference": {
        "notes": "cbmz_mosaic.eqn {046:026} HNO4 = HO2 + NO2"
      }
    },
    {
      "id": "R047",
      "name": "027",
      "substrates": [
        {
          "species": "NO3",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 2
        }
      ],
      "rate": "CBMZRateConstants.k_R047",
      "reference": {
        "notes": "cbmz_mosaic.eqn {047:027} NO3 + NO = NO2 + NO2"
      }
    },
    {
      "id": "R048",
      "name": "028",
      "substrates": [
        {
          "species": "NO3",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R048",
      "reference": {
        "notes": "cbmz_mosaic.eqn {048:028} NO3 + NO2 = NO + NO2"
      }
    },
    {
      "id": "R049",
      "name": "029",
      "substrates": [
        {
          "species": "NO3",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "N2O5",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R049",
      "reference": {
        "notes": "cbmz_mosaic.eqn {049:029} NO3 + NO2 = N2O5"
      }
    },
    {
      "id": "R050",
      "name": "030",
      "substrates": [
        {
          "species": "NO3",
          "stoichiometry": 2
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 2
        }
      ],
      "rate": "CBMZRateConstants.k_R050",
      "reference": {
        "notes": "cbmz_mosaic.eqn {050:030} NO3 + NO3 = 2.0 NO2"
      }
    },
    {
      "id": "R051",
      "name": "031",
      "substrates": [
        {
          "species": "NO3",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HNO3",
          "stoichiometry": 0.30000001192092896
        },
        {
          "species": "NO2",
          "stoichiometry": 0.699999988079071
        },
        {
          "species": "OH",
          "stoichiometry": 0.699999988079071
        }
      ],
      "rate": "CBMZRateConstants.k_R051",
      "reference": {
        "notes": "cbmz_mosaic.eqn {051:031} NO3 + HO2 = 0.3 HNO3 + .7 NO2 + .7 OH"
      }
    },
    {
      "id": "R052",
      "name": "032",
      "substrates": [
        {
          "species": "N2O5",
          "stoichiometry": 1
        },
        {
          "species": "H2O",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HNO3",
          "stoichiometry": 2
        }
      ],
      "rate": "CBMZRateConstants.k_R052",
      "reference": {
        "notes": "cbmz_mosaic.eqn {052:032} N2O5+H2O = 2.0 HNO3"
      }
    },
    {
      "id": "R053",
      "name": "033",
      "substrates": [
        {
          "species": "N2O5",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO3",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R053",
      "reference": {
        "notes": "cbmz_mosaic.eqn {053:033} N2O5 = NO3 + NO2"
      }
    },
    {
      "id": "R054",
      "name": "034",
      "substrates": [
        {
          "species": "CO",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R054",
      "reference": {
        "notes": "cbmz_mosaic.eqn {054:034} CO + OH = HO2"
      }
    },
    {
      "id": "R055",
      "name": "035",
      "substrates": [
        {
          "species": "SO2",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "H2SO4",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R055",
      "reference": {
        "notes": "cbmz_mosaic.eqn {055:035} SO2 + OH = H2SO4 + HO2"
      }
    },
    {
      "id": "R056",
      "name": "036",
      "substrates": [
        {
          "species": "OH",
          "stoichiometry": 1
        },
        {
          "species": "CH4",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "CH3O2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R056",
      "reference": {
        "notes": "cbmz_mosaic.eqn {056:036} OH+CH4 = CH3O2"
      }
    },
    {
      "id": "R057",
      "name": "037",
      "substrates": [
        {
          "species": "C2H6",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ETHP",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R057",
      "reference": {
        "notes": "cbmz_mosaic.eqn {057:037} C2H6 + OH = ETHP"
      }
    },
    {
      "id": "R058",
      "name": "038",
      "substrates": [
        {
          "species": "PAR",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "RO2",
          "stoichiometry": 1
        },
        {
          "species": "ALK1",
          "stoichiometry": 0.012000000104308128
        }
      ],
      "rate": "CBMZRateConstants.k_R058",
      "reference": {
        "notes": "cbmz_mosaic.eqn {058:038} PAR + OH = RO2 + .012 ALK1"
      }
    },
    {
      "id": "R059",
      "name": "039",
      "substrates": [
        {
          "species": "HCHO",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "CO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R059",
      "reference": {
        "notes": "cbmz_mosaic.eqn {059:039} HCHO + OH = HO2 + CO"
      }
    },
    {
      "id": "R060",
      "name": "040",
      "substrates": [
        {
          "species": "HCHO",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HNO3",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "CO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R060",
      "reference": {
        "notes": "cbmz_mosaic.eqn {060:040} HCHO + NO3 = HNO3 + HO2 + CO"
      }
    },
    {
      "id": "R061",
      "name": "041",
      "substrates": [
        {
          "species": "ALD2",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "C2O3",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R061",
      "reference": {
        "notes": "cbmz_mosaic.eqn {061:041} ALD2 + OH = C2O3"
      }
    },
    {
      "id": "R062",
      "name": "042",
      "substrates": [
        {
          "species": "ALD2",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "HNO3",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R062",
      "reference": {
        "notes": "cbmz_mosaic.eqn {062:042} ALD2 + NO3 = C2O3 + HNO3"
      }
    },
    {
      "id": "R063",
      "name": "043",
      "substrates": [
        {
          "species": "AONE",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ANO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R063",
      "reference": {
        "notes": "cbmz_mosaic.eqn {063:043} AONE + OH = ANO2"
      }
    },
    {
      "id": "R064",
      "name": "044",
      "substrates": [
        {
          "species": "MGLY",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "XO2",
          "stoichiometry": 1
        },
        {
          "species": "C2O3",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R064",
      "reference": {
        "notes": "cbmz_mosaic.eqn {064:044} MGLY + OH = XO2 + C2O3"
      }
    },
    {
      "id": "R065",
      "name": "045",
      "substrates": [
        {
          "species": "MGLY",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HNO3",
          "stoichiometry": 1
        },
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "CO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R065",
      "reference": {
        "notes": "cbmz_mosaic.eqn {065:045} MGLY + NO3 = HNO3 + C2O3 + CO"
      }
    },
    {
      "id": "R066",
      "name": "046",
      "substrates": [
        {
          "species": "C2H4",
          "stoichiometry": 1
        },
        {
          "species": "O3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HCHO",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 0.2199999988079071
        },
        {
          "species": "OH",
          "stoichiometry": 0.11999999731779099
        },
        {
          "species": "CO",
          "stoichiometry": 0.23999999463558197
        },
        {
          "species": "HCOOH",
          "stoichiometry": 0.5199999809265137
        }
      ],
      "rate": "CBMZRateConstants.k_R066",
      "reference": {
        "notes": "cbmz_mosaic.eqn {066:046} C2H4 + O3 = HCHO + .22 HO2 + .12 OH + .24 CO + .52 HCOOH"
      }
    },
    {
      "id": "R067",
      "name": "047",
      "substrates": [
        {
          "species": "C2H4",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "XO2",
          "stoichiometry": 1
        },
        {
          "species": "HCHO",
          "stoichiometry": 1.559999942779541
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.2199999988079071
        }
      ],
      "rate": "CBMZRateConstants.k_R067",
      "reference": {
        "notes": "cbmz_mosaic.eqn {067:047} C2H4 + OH = XO2 + 1.56 HCHO + HO2 + .22 ALD2"
      }
    },
    {
      "id": "R068",
      "name": "048",
      "substrates": [
        {
          "species": "OLET",
          "stoichiometry": 1
        },
        {
          "species": "O3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HCHO",
          "stoichiometry": 0.5699999928474426
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.4699999988079071
        },
        {
          "species": "OH",
          "stoichiometry": 0.33000001311302185
        },
        {
          "species": "HO2",
          "stoichiometry": 0.25999999046325684
        },
        {
          "species": "CH3O2",
          "stoichiometry": 0.07000000029802322
        },
        {
          "species": "ETHP",
          "stoichiometry": 0.05999999865889549
        },
        {
          "species": "RO2",
          "stoichiometry": 0.029999999329447746
        },
        {
          "species": "C2O3",
          "stoichiometry": 0.12999999523162842
        },
        {
          "species": "MGLY",
          "stoichiometry": 0.03999999910593033
        },
        {
          "species": "CH3OH",
          "stoichiometry": 0.029999999329447746
        },
        {
          "species": "CH4",
          "stoichiometry": 0.05999999865889549
        },
        {
          "species": "C2H6",
          "stoichiometry": 0.009999999776482582
        },
        {
          "species": "CO",
          "stoichiometry": 0.3100000023841858
        },
        {
          "species": "HCOOH",
          "stoichiometry": 0.2199999988079071
        },
        {
          "species": "RCOOH",
          "stoichiometry": 0.09000000357627869
        },
        {
          "species": "XPAR",
          "stoichiometry": 1.059999942779541
        },
        {
          "species": "OLE1",
          "stoichiometry": 0.00800000037997961
        }
      ],
      "rate": "CBMZRateConstants.k_R068",
      "reference": {
        "notes": "cbmz_mosaic.eqn {068:048} OLET + O3 = .57 HCHO + .47 ALD2 + .33 OH + .26 HO2 + .07 CH3O2 + .06 ETHP + .03 RO2 + .13 C2O3 + .04 MGLY + .03 CH3OH + .06CH4 + .01C2H6 + .31 CO + .22 HCOOH + .09RCOOH +1.06 XPAR + .008 OLE1"
      }
    },
    {
      "id": "R069",
      "name": "049",
      "substrates": [
        {
          "species": "OLEI",
          "stoichiometry": 1
        },
        {
          "species": "O3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ALD2",
          "stoichiometry": 1.0299999713897705
        },
        {
          "species": "AONE",
          "stoichiometry": 0.07000000029802322
        },
        {
          "species": "OH",
          "stoichiometry": 0.6000000238418579
        },
        {
          "species": "HO2",
          "stoichiometry": 0.2199999988079071
        },
        {
          "species": "CH3O2",
          "stoichiometry": 0.10000000149011612
        },
        {
          "species": "ETHP",
          "stoichiometry": 0.05000000074505806
        },
        {
          "species": "RO2",
          "stoichiometry": 0.09000000357627869
        },
        {
          "species": "ANO2",
          "stoichiometry": 0.10999999940395355
        },
        {
          "species": "C2O3",
          "stoichiometry": 0.1899999976158142
        },
        {
          "species": "MGLY",
          "stoichiometry": 0.07000000029802322
        },
        {
          "species": "CH3OH",
          "stoichiometry": 0.03999999910593033
        },
        {
          "species": "CH4",
          "stoichiometry": 0.07999999821186066
        },
        {
          "species": "C2H6",
          "stoichiometry": 0.009999999776482582
        },
        {
          "species": "CO",
          "stoichiometry": 0.30000001192092896
        },
        {
          "species": "RCOOH",
          "stoichiometry": 0.1599999964237213
        },
        {
          "species": "XPAR",
          "stoichiometry": 2.259999990463257
        },
        {
          "species": "OLE1",
          "stoichiometry": 0.00800000037997961
        }
      ],
      "rate": "CBMZRateConstants.k_R069",
      "reference": {
        "notes": "cbmz_mosaic.eqn {069:049} OLEI + O3 = 1.03 ALD2 +.07 AONE + .6 OH + .22 HO2 + .1 CH3O2 + .05 ETHP + .09 RO2 + .11 ANO2 + .19 C2O3 + .07 MGLY + .04 CH3OH + .08 CH4 + .01C2H6 + .3 CO + .16 RCOOH + 2.26 XPAR + .008 OLE1"
      }
    },
    {
      "id": "R070",
      "name": "050",
      "substrates": [
        {
          "species": "OLET",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "XO2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "HCHO",
          "stoichiometry": 1
        },
        {
          "species": "ALD2",
          "stoichiometry": 1
        },
        {
          "species": "XPAR",
          "stoichiometry": 1
        },
        {
          "species": "OLE1",
          "stoichiometry": 0.00800000037997961
        }
      ],
      "rate": "CBMZRateConstants.k_R070",
      "reference": {
        "notes": "cbmz_mosaic.eqn {070:050} OLET + OH = XO2 + HO2 + HCHO + ALD2 + XPAR + .008 OLE1"
      }
    },
    {
      "id": "R071",
      "name": "051",
      "substrates": [
        {
          "species": "OLEI",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "XO2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "AONE",
          "stoichiometry": 0.23000000417232513
        },
        {
          "species": "ALD2",
          "stoichiometry": 1.7699999809265137
        },
        {
          "species": "XPAR",
          "stoichiometry": 2.2300000190734863
        },
        {
          "species": "OLE1",
          "stoichiometry": 0.00800000037997961
        }
      ],
      "rate": "CBMZRateConstants.k_R071",
      "reference": {
        "notes": "cbmz_mosaic.eqn {071:051} OLEI + OH = XO2 + HO2 + .23 AONE + 1.77 ALD2 + 2.23 XPAR + .008 OLE1"
      }
    },
    {
      "id": "R072",
      "name": "052",
      "substrates": [
        {
          "species": "OLET",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NAP",
          "stoichiometry": 1
        },
        {
          "species": "OLE1",
          "stoichiometry": 0.00800000037997961
        }
      ],
      "rate": "CBMZRateConstants.k_R072",
      "reference": {
        "notes": "cbmz_mosaic.eqn {072:052} OLET + NO3 = NAP + .008 OLE1"
      }
    },
    {
      "id": "R073",
      "name": "053",
      "substrates": [
        {
          "species": "OLEI",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NAP",
          "stoichiometry": 1
        },
        {
          "species": "OLE1",
          "stoichiometry": 0.00800000037997961
        }
      ],
      "rate": "CBMZRateConstants.k_R073",
      "reference": {
        "notes": "cbmz_mosaic.eqn {073:053} OLEI + NO3 = NAP + .008 OLE1"
      }
    },
    {
      "id": "R074",
      "name": "054",
      "substrates": [
        {
          "species": "TOL",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "XO2",
          "stoichiometry": 0.07999999821186066
        },
        {
          "species": "CRES",
          "stoichiometry": 0.11999999731779099
        },
        {
          "species": "HO2",
          "stoichiometry": 0.20000000298023224
        },
        {
          "species": "TO2",
          "stoichiometry": 0.800000011920929
        },
        {
          "species": "ARO1",
          "stoichiometry": 0.039000000804662704
        },
        {
          "species": "ARO2",
          "stoichiometry": 0.1080000028014183
        }
      ],
      "rate": "CBMZRateConstants.k_R074",
      "reference": {
        "notes": "cbmz_mosaic.eqn {074:054} TOL + OH = .08 XO2 + .12 CRES + .2 HO2 + .8 TO2 + .039 ARO1 +.108 ARO2"
      }
    },
    {
      "id": "R075",
      "name": "055",
      "substrates": [
        {
          "species": "XYL",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "XO2",
          "stoichiometry": 0.5
        },
        {
          "species": "HO2",
          "stoichiometry": 0.550000011920929
        },
        {
          "species": "CRES",
          "stoichiometry": 0.05000000074505806
        },
        {
          "species": "MGLY",
          "stoichiometry": 0.800000011920929
        },
        {
          "species": "PAR",
          "stoichiometry": 1.100000023841858
        },
        {
          "species": "TO2",
          "stoichiometry": 0.44999998807907104
        },
        {
          "species": "ARO1",
          "stoichiometry": 0.039000000804662704
        },
        {
          "species": "ARO2",
          "stoichiometry": 0.1080000028014183
        }
      ],
      "rate": "CBMZRateConstants.k_R075",
      "reference": {
        "notes": "cbmz_mosaic.eqn {075:055} XYL + OH = .5 XO2 + .55 HO2 + .05 CRES + .8 MGLY + 1.1 PAR + .45 TO2 + .039 ARO1 +.108 ARO2"
      }
    },
    {
      "id": "R076",
      "name": "056",
      "substrates": [
        {
          "species": "TO2",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 0.949999988079071
        },
        {
          "species": "OPEN",
          "stoichiometry": 0.949999988079071
        },
        {
          "species": "HO2",
          "stoichiometry": 0.949999988079071
        },
        {
          "species": "ONIT",
          "stoichiometry": 0.05000000074505806
        }
      ],
      "rate": "CBMZRateConstants.k_R076",
      "reference": {
        "notes": "cbmz_mosaic.eqn {076:056} TO2 + NO = .95 NO2 + .95 OPEN + .95 HO2 + .05 ONIT"
      }
    },
    {
      "id": "R077",
      "name": "057",
      "substrates": [
        {
          "species": "CRES",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "CRO",
          "stoichiometry": 0.4000000059604645
        },
        {
          "species": "XO2",
          "stoichiometry": 0.6000000238418579
        },
        {
          "species": "HO2",
          "stoichiometry": 0.6000000238418579
        },
        {
          "species": "OPEN",
          "stoichiometry": 0.30000001192092896
        },
        {
          "species": "ARO1",
          "stoichiometry": 0.039000000804662704
        },
        {
          "species": "ARO2",
          "stoichiometry": 0.1080000028014183
        }
      ],
      "rate": "CBMZRateConstants.k_R077",
      "reference": {
        "notes": "cbmz_mosaic.eqn {077:057} CRES + OH = .4 CRO + .6 XO2 + .6 HO2 + .3 OPEN + .039 ARO1 +.108 ARO2"
      }
    },
    {
      "id": "R078",
      "name": "058",
      "substrates": [
        {
          "species": "CRES",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "CRO",
          "stoichiometry": 1
        },
        {
          "species": "HNO3",
          "stoichiometry": 1
        },
        {
          "species": "ARO1",
          "stoichiometry": 0.039000000804662704
        },
        {
          "species": "ARO2",
          "stoichiometry": 0.1080000028014183
        }
      ],
      "rate": "CBMZRateConstants.k_R078",
      "reference": {
        "notes": "cbmz_mosaic.eqn {078:058} CRES + NO3 = CRO + HNO3 + .039 ARO1 +.108 ARO2"
      }
    },
    {
      "id": "R079",
      "name": "059",
      "substrates": [
        {
          "species": "CRO",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ONIT",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R079",
      "reference": {
        "notes": "cbmz_mosaic.eqn {079:059} CRO + NO2 = ONIT"
      }
    },
    {
      "id": "R080",
      "name": "060",
      "substrates": [
        {
          "species": "OPEN",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "XO2",
          "stoichiometry": 1
        },
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "CO",
          "stoichiometry": 2
        },
        {
          "species": "HO2",
          "stoichiometry": 2
        },
        {
          "species": "HCHO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R080",
      "reference": {
        "notes": "cbmz_mosaic.eqn {080:060} OPEN + OH = XO2 + C2O3 + 2 CO + 2 HO2 + HCHO"
      }
    },
    {
      "id": "R081",
      "name": "061",
      "substrates": [
        {
          "species": "OPEN",
          "stoichiometry": 1
        },
        {
          "species": "O3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ALD2",
          "stoichiometry": 0.029999999329447746
        },
        {
          "species": "C2O3",
          "stoichiometry": 0.6200000047683716
        },
        {
          "species": "HCHO",
          "stoichiometry": 0.699999988079071
        },
        {
          "species": "CO",
          "stoichiometry": 0.6899999976158142
        },
        {
          "species": "OH",
          "stoichiometry": 0.07999999821186066
        },
        {
          "species": "XO2",
          "stoichiometry": 0.029999999329447746
        },
        {
          "species": "HO2",
          "stoichiometry": 0.7599999904632568
        },
        {
          "species": "MGLY",
          "stoichiometry": 0.20000000298023224
        }
      ],
      "rate": "CBMZRateConstants.k_R081",
      "reference": {
        "notes": "cbmz_mosaic.eqn {081:061} OPEN + O3 = .03 ALD2 + .62 C2O3 + .7 HCHO + .69 CO + .08 OH + .03 XO2 + .76 HO2 + .2 MGLY"
      }
    },
    {
      "id": "R082",
      "name": "062",
      "substrates": [
        {
          "species": "ISOP",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ISOPP",
          "stoichiometry": 1
        },
        {
          "species": "XO2",
          "stoichiometry": 0.07999999821186066
        }
      ],
      "rate": "CBMZRateConstants.k_R082",
      "reference": {
        "notes": "cbmz_mosaic.eqn {082:062} ISOP + OH = ISOPP + .08 XO2"
      }
    },
    {
      "id": "R083",
      "name": "063",
      "substrates": [
        {
          "species": "ISOP",
          "stoichiometry": 1
        },
        {
          "species": "O3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HCHO",
          "stoichiometry": 0.6000000238418579
        },
        {
          "species": "ISOPRD",
          "stoichiometry": 0.6499999761581421
        },
        {
          "species": "OH",
          "stoichiometry": 0.27000001072883606
        },
        {
          "species": "CO",
          "stoichiometry": 0.07000000029802322
        },
        {
          "species": "RCOOH",
          "stoichiometry": 0.38999998569488525
        },
        {
          "species": "HO2",
          "stoichiometry": 0.07000000029802322
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.15000000596046448
        },
        {
          "species": "XO2",
          "stoichiometry": 0.20000000298023224
        },
        {
          "species": "C2O3",
          "stoichiometry": 0.20000000298023224
        }
      ],
      "rate": "CBMZRateConstants.k_R083",
      "reference": {
        "notes": "cbmz_mosaic.eqn {083:063} ISOP + O3 = .6 HCHO + .65 ISOPRD + .27 OH + .07 CO + .39 RCOOH + .07 HO2 + .15 ALD2 + .2 XO2 + .2 C2O3"
      }
    },
    {
      "id": "R084",
      "name": "064",
      "substrates": [
        {
          "species": "ISOP",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ISOPN",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R084",
      "reference": {
        "notes": "cbmz_mosaic.eqn {084:064} ISOP + NO3 = ISOPN"
      }
    },
    {
      "id": "R085",
      "name": "065",
      "substrates": [
        {
          "species": "ISOPRD",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "C2O3",
          "stoichiometry": 0.5
        },
        {
          "species": "ISOPO2",
          "stoichiometry": 0.5
        },
        {
          "species": "XO2",
          "stoichiometry": 0.20000000298023224
        }
      ],
      "rate": "CBMZRateConstants.k_R085",
      "reference": {
        "notes": "cbmz_mosaic.eqn {085:065} ISOPRD + OH = .5 C2O3 + .5 ISOPO2 + .2 XO2"
      }
    },
    {
      "id": "R086",
      "name": "066",
      "substrates": [
        {
          "species": "ISOPRD",
          "stoichiometry": 1
        },
        {
          "species": "O3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "OH",
          "stoichiometry": 0.27000001072883606
        },
        {
          "species": "HO2",
          "stoichiometry": 0.10000000149011612
        },
        {
          "species": "C2O3",
          "stoichiometry": 0.10999999940395355
        },
        {
          "species": "XO2",
          "stoichiometry": 0.07000000029802322
        },
        {
          "species": "CH3O2",
          "stoichiometry": 0.05000000074505806
        },
        {
          "species": "CO",
          "stoichiometry": 0.1599999964237213
        },
        {
          "species": "HCHO",
          "stoichiometry": 0.15000000596046448
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.019999999552965164
        },
        {
          "species": "AONE",
          "stoichiometry": 0.09000000357627869
        },
        {
          "species": "MGLY",
          "stoichiometry": 0.8500000238418579
        },
        {
          "species": "RCOOH",
          "stoichiometry": 0.46000000834465027
        }
      ],
      "rate": "CBMZRateConstants.k_R086",
      "reference": {
        "notes": "cbmz_mosaic.eqn {086:066} ISOPRD + O3 = .27 OH + .1 HO2 + .11 C2O3 + .07 XO2 + .05 CH3O2 + .16 CO + .15 HCHO + .02 ALD2 + .09 AONE + .85 MGLY + .46 RCOOH"
      }
    },
    {
      "id": "R087",
      "name": "067",
      "substrates": [
        {
          "species": "ISOPRD",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "C2O3",
          "stoichiometry": 0.07000000029802322
        },
        {
          "species": "HNO3",
          "stoichiometry": 0.07000000029802322
        },
        {
          "species": "CO",
          "stoichiometry": 0.6399999856948853
        },
        {
          "species": "HCHO",
          "stoichiometry": 0.2800000011920929
        },
        {
          "species": "ONIT",
          "stoichiometry": 0.9300000071525574
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.2800000011920929
        },
        {
          "species": "HO2",
          "stoichiometry": 0.9300000071525574
        },
        {
          "species": "XO2",
          "stoichiometry": 0.9300000071525574
        },
        {
          "species": "PAR",
          "stoichiometry": 1.8600000143051147
        }
      ],
      "rate": "CBMZRateConstants.k_R087",
      "reference": {
        "notes": "cbmz_mosaic.eqn {087:067} ISOPRD + NO3 = .07 C2O3 + .07 HNO3 + .64 CO + .28 HCHO + .93 ONIT + .28 ALD2 + .93 HO2 + .93 XO2 + 1.86 PAR"
      }
    },
    {
      "id": "R088",
      "name": "068",
      "substrates": [
        {
          "species": "ISOPP",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ONIT",
          "stoichiometry": 0.09000000357627869
        },
        {
          "species": "NO2",
          "stoichiometry": 0.9100000262260437
        },
        {
          "species": "HO2",
          "stoichiometry": 0.9100000262260437
        },
        {
          "species": "HCHO",
          "stoichiometry": 0.6299999952316284
        },
        {
          "species": "ISOPRD",
          "stoichiometry": 0.9100000262260437
        },
        {
          "species": "PAR",
          "stoichiometry": 0.18000000715255737
        }
      ],
      "rate": "CBMZRateConstants.k_R088",
      "reference": {
        "notes": "cbmz_mosaic.eqn {088:068} ISOPP + NO = .09 ONIT + .91 NO2 + .91 HO2 + .63 HCHO + .91 ISOPRD + 0.18 PAR"
      }
    },
    {
      "id": "R089",
      "name": "069",
      "substrates": [
        {
          "species": "ISOPN",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1.2000000476837158
        },
        {
          "species": "ONIT",
          "stoichiometry": 0.800000011920929
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.800000011920929
        },
        {
          "species": "HO2",
          "stoichiometry": 0.800000011920929
        },
        {
          "species": "ISOPRD",
          "stoichiometry": 0.20000000298023224
        },
        {
          "species": "PAR",
          "stoichiometry": 1.600000023841858
        }
      ],
      "rate": "CBMZRateConstants.k_R089",
      "reference": {
        "notes": "cbmz_mosaic.eqn {089:069} ISOPN + NO = 1.2 NO2 + .8 ONIT + .8 ALD2 + .8 HO2 + .2 ISOPRD + 1.6 PAR"
      }
    },
    {
      "id": "R090",
      "name": "070",
      "substrates": [
        {
          "species": "ISOPO2",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "CO",
          "stoichiometry": 0.5899999737739563
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.550000011920929
        },
        {
          "species": "HCHO",
          "stoichiometry": 0.25
        },
        {
          "species": "MGLY",
          "stoichiometry": 0.3400000035762787
        },
        {
          "species": "AONE",
          "stoichiometry": 0.6299999952316284
        }
      ],
      "rate": "CBMZRateConstants.k_R090",
      "reference": {
        "notes": "cbmz_mosaic.eqn {090:070} ISOPO2 + NO = NO2 + HO2 + .59 CO + .55 ALD2 + .25 HCHO + .34 MGLY + .63 AONE"
      }
    },
    {
      "id": "R091",
      "name": "071",
      "substrates": [
        {
          "species": "ISOPP",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ROOH",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R091",
      "reference": {
        "notes": "cbmz_mosaic.eqn {091:071} ISOPP + HO2 = ROOH"
      }
    },
    {
      "id": "R092",
      "name": "072",
      "substrates": [
        {
          "species": "ISOPN",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ONIT",
          "stoichiometry": 1
        },
        {
          "species": "PAR",
          "stoichiometry": 2
        }
      ],
      "rate": "CBMZRateConstants.k_R092",
      "reference": {
        "notes": "cbmz_mosaic.eqn {092:072} ISOPN + HO2 = ONIT + 2 PAR"
      }
    },
    {
      "id": "R093",
      "name": "073",
      "substrates": [
        {
          "species": "ISOPO2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ROOH",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R093",
      "reference": {
        "notes": "cbmz_mosaic.eqn {093:073} ISOPO2 + HO2 = ROOH"
      }
    },
    {
      "id": "R094",
      "name": "074",
      "substrates": [
        {
          "species": "CH3OOH",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "CH3O2",
          "stoichiometry": 0.699999988079071
        },
        {
          "species": "HCHO",
          "stoichiometry": 0.30000001192092896
        },
        {
          "species": "OH",
          "stoichiometry": 0.30000001192092896
        }
      ],
      "rate": "CBMZRateConstants.k_R094",
      "reference": {
        "notes": "cbmz_mosaic.eqn {094:074} CH3OOH + OH = .7 CH3O2 + .3 HCHO + .3 OH"
      }
    },
    {
      "id": "R095",
      "name": "075",
      "substrates": [
        {
          "species": "ETHOOH",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ETHP",
          "stoichiometry": 0.699999988079071
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.30000001192092896
        },
        {
          "species": "OH",
          "stoichiometry": 0.30000001192092896
        }
      ],
      "rate": "CBMZRateConstants.k_R095",
      "reference": {
        "notes": "cbmz_mosaic.eqn {095:075} ETHOOH + OH = .7 ETHP + .3 ALD2 + .3 OH"
      }
    },
    {
      "id": "R096",
      "name": "076",
      "substrates": [
        {
          "species": "ROOH",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "RO2",
          "stoichiometry": 0.7699999809265137
        },
        {
          "species": "MGLY",
          "stoichiometry": 0.1899999976158142
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.03999999910593033
        },
        {
          "species": "OH",
          "stoichiometry": 0.23000001907348633
        },
        {
          "species": "XPAR",
          "stoichiometry": 0.41999998688697815
        }
      ],
      "rate": "CBMZRateConstants.k_R096",
      "reference": {
        "notes": "cbmz_mosaic.eqn {096:076} ROOH + OH = .77 RO2 + .19 MGLY + .04 ALD2 + .23 OH + .42 XPAR -- OH is on both sides, and KPP folds the net at code generation and rounds the FOLDED value: cbmz_mosaic_Fun writes -0.77*A(96). The product coefficient here is 1 + float32(-0.77), the value that makes this document's run-time fold (product - substrate, esm-spec 7.4) equal the -0.77 CBM-Z evaluates; the .eqn's own number is the .23 quoted above. The two fold orders differ by 1.9e-8 relative, which OH's strongly cancelling budget amplifies to 5.1e-8..9.4e-6 on dOH_dt (see the document description)."
      }
    },
    {
      "id": "R097",
      "name": "077",
      "substrates": [
        {
          "species": "ONIT",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NAP",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R097",
      "reference": {
        "notes": "cbmz_mosaic.eqn {097:077} ONIT + OH = NAP"
      }
    },
    {
      "id": "R098",
      "name": "078",
      "substrates": [
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "PAN",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R098",
      "reference": {
        "notes": "cbmz_mosaic.eqn {098:078} C2O3 + NO2 = PAN"
      }
    },
    {
      "id": "R099",
      "name": "079",
      "substrates": [
        {
          "species": "PAN",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R099",
      "reference": {
        "notes": "cbmz_mosaic.eqn {099:079} PAN = C2O3 + NO2"
      }
    },
    {
      "id": "R100",
      "name": "080",
      "substrates": [
        {
          "species": "CH3OH",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HCHO",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R100",
      "reference": {
        "notes": "cbmz_mosaic.eqn {100:080} CH3OH + OH = HCHO + HO2"
      }
    },
    {
      "id": "R101",
      "name": "081",
      "substrates": [
        {
          "species": "CH3O2",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HCHO",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R101",
      "reference": {
        "notes": "cbmz_mosaic.eqn {101:081} CH3O2 + NO = HCHO + HO2 + NO2"
      }
    },
    {
      "id": "R102",
      "name": "082",
      "substrates": [
        {
          "species": "ETHP",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ALD2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R102",
      "reference": {
        "notes": "cbmz_mosaic.eqn {102:082} ETHP + NO = ALD2 + HO2 + NO2"
      }
    },
    {
      "id": "R103",
      "name": "083",
      "substrates": [
        {
          "species": "RO2",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ONIT",
          "stoichiometry": 0.1599999964237213
        },
        {
          "species": "NO2",
          "stoichiometry": 0.8399999737739563
        },
        {
          "species": "XO2",
          "stoichiometry": 0.3400000035762787
        },
        {
          "species": "AONE",
          "stoichiometry": 0.6200000047683716
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.25
        },
        {
          "species": "ETHP",
          "stoichiometry": 0.07999999821186066
        },
        {
          "species": "HO2",
          "stoichiometry": 0.7599999904632568
        },
        {
          "species": "XPAR",
          "stoichiometry": 1.6799999475479126
        }
      ],
      "rate": "CBMZRateConstants.k_R103",
      "reference": {
        "notes": "cbmz_mosaic.eqn {103:083} RO2 + NO = .16 ONIT + .84 NO2 + .34 XO2 + .62 AONE + .25 ALD2 + .08 ETHP + .76 HO2 + 1.68 XPAR"
      }
    },
    {
      "id": "R104",
      "name": "084",
      "substrates": [
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        },
        {
          "species": "CH3O2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R104",
      "reference": {
        "notes": "cbmz_mosaic.eqn {104:084} C2O3 + NO = NO2 + CH3O2"
      }
    },
    {
      "id": "R105",
      "name": "085",
      "substrates": [
        {
          "species": "ANO2",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        },
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "HCHO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R105",
      "reference": {
        "notes": "cbmz_mosaic.eqn {105:085} ANO2 + NO = NO2 + C2O3 + HCHO"
      }
    },
    {
      "id": "R106",
      "name": "086",
      "substrates": [
        {
          "species": "NAP",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1.5
        },
        {
          "species": "HCHO",
          "stoichiometry": 0.5
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.5
        },
        {
          "species": "ONIT",
          "stoichiometry": 0.5
        },
        {
          "species": "HO2",
          "stoichiometry": 0.5
        },
        {
          "species": "XPAR",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R106",
      "reference": {
        "notes": "cbmz_mosaic.eqn {106:086} NAP + NO = 1.5 NO2 + .5 HCHO + .5 ALD2 + .5 ONIT + .5 HO2 + XPAR"
      }
    },
    {
      "id": "R107",
      "name": "087",
      "substrates": [
        {
          "species": "XO2",
          "stoichiometry": 1
        },
        {
          "species": "NO",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R107",
      "reference": {
        "notes": "cbmz_mosaic.eqn {107:087} XO2 + NO = NO2"
      }
    },
    {
      "id": "R108",
      "name": "088",
      "substrates": [
        {
          "species": "CH3O2",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HCHO",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R108",
      "reference": {
        "notes": "cbmz_mosaic.eqn {108:088} CH3O2 + NO3 = HCHO + HO2 + NO2"
      }
    },
    {
      "id": "R109",
      "name": "089",
      "substrates": [
        {
          "species": "ETHP",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ALD2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        },
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R109",
      "reference": {
        "notes": "cbmz_mosaic.eqn {109:089} ETHP + NO3 = ALD2 + HO2 + NO2"
      }
    },
    {
      "id": "R110",
      "name": "090",
      "substrates": [
        {
          "species": "RO2",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        },
        {
          "species": "XO2",
          "stoichiometry": 0.4000000059604645
        },
        {
          "species": "AONE",
          "stoichiometry": 0.7400000095367432
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.30000001192092896
        },
        {
          "species": "ETHP",
          "stoichiometry": 0.10000000149011612
        },
        {
          "species": "HO2",
          "stoichiometry": 0.8999999761581421
        },
        {
          "species": "XPAR",
          "stoichiometry": 1.9800000190734863
        }
      ],
      "rate": "CBMZRateConstants.k_R110",
      "reference": {
        "notes": "cbmz_mosaic.eqn {110:090} RO2 + NO3 = NO2 + .4 XO2 + .74 AONE + .3 ALD2 + .1 ETHP + .9 HO2 + 1.98 XPAR"
      }
    },
    {
      "id": "R111",
      "name": "091",
      "substrates": [
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        },
        {
          "species": "CH3O2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R111",
      "reference": {
        "notes": "cbmz_mosaic.eqn {111:091} C2O3 + NO3 = NO2 + CH3O2"
      }
    },
    {
      "id": "R112",
      "name": "092",
      "substrates": [
        {
          "species": "ANO2",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        },
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "HCHO",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R112",
      "reference": {
        "notes": "cbmz_mosaic.eqn {112:092} ANO2 + NO3 = NO2 + C2O3 + HCHO"
      }
    },
    {
      "id": "R113",
      "name": "093",
      "substrates": [
        {
          "species": "NAP",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1.5
        },
        {
          "species": "HCHO",
          "stoichiometry": 0.5
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.5
        },
        {
          "species": "ONIT",
          "stoichiometry": 0.5
        },
        {
          "species": "HO2",
          "stoichiometry": 0.5
        },
        {
          "species": "XPAR",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R113",
      "reference": {
        "notes": "cbmz_mosaic.eqn {113:093} NAP + NO3 = 1.5 NO2 + .5 HCHO + .5 ALD2 + .5 ONIT + .5 HO2 + XPAR"
      }
    },
    {
      "id": "R114",
      "name": "094",
      "substrates": [
        {
          "species": "XO2",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R114",
      "reference": {
        "notes": "cbmz_mosaic.eqn {114:094} XO2 + NO3 = NO2"
      }
    },
    {
      "id": "R115",
      "name": "095",
      "substrates": [
        {
          "species": "CH3O2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "CH3OOH",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R115",
      "reference": {
        "notes": "cbmz_mosaic.eqn {115:095} CH3O2 + HO2 = CH3OOH"
      }
    },
    {
      "id": "R116",
      "name": "096",
      "substrates": [
        {
          "species": "ETHP",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ETHOOH",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R116",
      "reference": {
        "notes": "cbmz_mosaic.eqn {116:096} ETHP + HO2 = ETHOOH"
      }
    },
    {
      "id": "R117",
      "name": "097",
      "substrates": [
        {
          "species": "RO2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ROOH",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R117",
      "reference": {
        "notes": "cbmz_mosaic.eqn {117:097} RO2 + HO2 = ROOH"
      }
    },
    {
      "id": "R118",
      "name": "098",
      "substrates": [
        {
          "species": "C2O3",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "RCOOH",
          "stoichiometry": 0.4000000059604645
        },
        {
          "species": "O3",
          "stoichiometry": 0.4000000059604645
        }
      ],
      "rate": "CBMZRateConstants.k_R118",
      "reference": {
        "notes": "cbmz_mosaic.eqn {118:098} C2O3 + HO2 = .4 RCOOH + .4 O3"
      }
    },
    {
      "id": "R119",
      "name": "099",
      "substrates": [
        {
          "species": "ANO2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ROOH",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R119",
      "reference": {
        "notes": "cbmz_mosaic.eqn {119:099} ANO2 + HO2 = ROOH"
      }
    },
    {
      "id": "R120",
      "name": "100",
      "substrates": [
        {
          "species": "NAP",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ONIT",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R120",
      "reference": {
        "notes": "cbmz_mosaic.eqn {120:100} NAP + HO2 = ONIT"
      }
    },
    {
      "id": "R121",
      "name": "101",
      "substrates": [
        {
          "species": "XO2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "products": null,
      "rate": "CBMZRateConstants.k_R121",
      "reference": {
        "notes": "cbmz_mosaic.eqn {121:101} XO2 + HO2 = PROD"
      }
    },
    {
      "id": "R122",
      "name": "102",
      "substrates": [
        {
          "species": "ANOL",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ALD2",
          "stoichiometry": 1
        },
        {
          "species": "HO2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R122",
      "reference": {
        "notes": "cbmz_mosaic.eqn {122:102} ANOL + OH = ALD2 + HO2"
      }
    },
    {
      "id": "R123",
      "name": "103",
      "substrates": [
        {
          "species": "PAR",
          "stoichiometry": 1
        },
        {
          "species": "XPAR",
          "stoichiometry": 1
        }
      ],
      "products": null,
      "rate": "CBMZRateConstants.k_R123",
      "reference": {
        "notes": "cbmz_mosaic.eqn {123:103} PAR + XPAR = PROD"
      }
    },
    {
      "id": "R127",
      "name": "107",
      "substrates": [
        {
          "species": "CH3O2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "HCHO",
          "stoichiometry": 0.6600000262260437
        },
        {
          "species": "HO2",
          "stoichiometry": 0.3199999928474426
        },
        {
          "species": "CH3OH",
          "stoichiometry": 0.3400000035762787
        }
      ],
      "rate": "CBMZRateConstants.k_R127",
      "reference": {
        "notes": "cbmz_mosaic.eqn {127:107} CH3O2 = .66 HCHO + .32 HO2 + .34 CH3OH"
      }
    },
    {
      "id": "R128",
      "name": "108",
      "substrates": [
        {
          "species": "ETHP",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ALD2",
          "stoichiometry": 0.800000011920929
        },
        {
          "species": "HO2",
          "stoichiometry": 0.6000000238418579
        },
        {
          "species": "C2H6",
          "stoichiometry": 0.20000000298023224
        }
      ],
      "rate": "CBMZRateConstants.k_R128",
      "reference": {
        "notes": "cbmz_mosaic.eqn {128:108} ETHP = .8 ALD2 + .6 HO2 + .2 C2H6"
      }
    },
    {
      "id": "R129",
      "name": "109",
      "substrates": [
        {
          "species": "RO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "XO2",
          "stoichiometry": 0.23999999463558197
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.20999999344348907
        },
        {
          "species": "AONE",
          "stoichiometry": 0.5699999928474426
        },
        {
          "species": "ETHP",
          "stoichiometry": 0.05999999865889549
        },
        {
          "species": "HO2",
          "stoichiometry": 0.5400000214576721
        },
        {
          "species": "XPAR",
          "stoichiometry": 1.25
        }
      ],
      "rate": "CBMZRateConstants.k_R129",
      "reference": {
        "notes": "cbmz_mosaic.eqn {129:109} RO2 = .24 XO2 + .21 ALD2 + .57 AONE + .06 ETHP + .54 HO2 + 1.25 XPAR"
      }
    },
    {
      "id": "R130",
      "name": "110",
      "substrates": [
        {
          "species": "C2O3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "CH3O2",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R130",
      "reference": {
        "notes": "cbmz_mosaic.eqn {130:110} C2O3 = CH3O2"
      }
    },
    {
      "id": "R131",
      "name": "111",
      "substrates": [
        {
          "species": "ANO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "C2O3",
          "stoichiometry": 0.699999988079071
        },
        {
          "species": "HCHO",
          "stoichiometry": 0.699999988079071
        },
        {
          "species": "MGLY",
          "stoichiometry": 0.15000000596046448
        },
        {
          "species": "AONE",
          "stoichiometry": 0.15000000596046448
        }
      ],
      "rate": "CBMZRateConstants.k_R131",
      "reference": {
        "notes": "cbmz_mosaic.eqn {131:111} ANO2 = .7 C2O3 + .7 HCHO + .15 MGLY + .15 AONE"
      }
    },
    {
      "id": "R132",
      "name": "112",
      "substrates": [
        {
          "species": "NAP",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "NO2",
          "stoichiometry": 0.5
        },
        {
          "species": "HCHO",
          "stoichiometry": 0.5
        },
        {
          "species": "ALD2",
          "stoichiometry": 0.5
        },
        {
          "species": "ONIT",
          "stoichiometry": 0.5
        },
        {
          "species": "XPAR",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R132",
      "reference": {
        "notes": "cbmz_mosaic.eqn {132:112} NAP = .5 NO2 + .5 HCHO + .5 ALD2 + .5 ONIT + XPAR"
      }
    },
    {
      "id": "R133",
      "name": "113",
      "substrates": [
        {
          "species": "ISOPP",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ISOPRD",
          "stoichiometry": 1
        }
      ],
      "rate": "CBMZRateConstants.k_R133",
      "reference": {
        "notes": "cbmz_mosaic.eqn {133:113} ISOPP = ISOPRD"
      }
    },
    {
      "id": "R134",
      "name": "114",
      "substrates": [
        {
          "species": "ISOPN",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ALD2",
          "stoichiometry": 1
        },
        {
          "species": "ONIT",
          "stoichiometry": 1
        },
        {
          "species": "PAR",
          "stoichiometry": 2
        }
      ],
      "rate": "CBMZRateConstants.k_R134",
      "reference": {
        "notes": "cbmz_mosaic.eqn {134:114} ISOPN = ALD2 + ONIT + 2 PAR"
      }
    },
    {
      "id": "R135",
      "name": "115",
      "substrates": [
        {
          "species": "ISOPO2",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "ALD2",
          "stoichiometry": 0.5
        },
        {
          "species": "AONE",
          "stoichiometry": 0.5
        }
      ],
      "rate": "CBMZRateConstants.k_R135",
      "reference": {
        "notes": "cbmz_mosaic.eqn {135:115} ISOPO2 = .5 ALD2 + .5 AONE"
      }
    },
    {
      "id": "R136",
      "name": "116",
      "substrates": [
        {
          "species": "XO2",
          "stoichiometry": 1
        }
      ],
      "products": null,
      "rate": "CBMZRateConstants.k_R136",
      "reference": {
        "notes": "cbmz_mosaic.eqn {136:116} XO2 = PROD"
      }
    },
    {
      "id": "R137",
      "name": "117",
      "substrates": [
        {
          "species": "API",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "API1",
          "stoichiometry": 0.006399999838322401
        },
        {
          "species": "API2",
          "stoichiometry": 0.054999999701976776
        }
      ],
      "rate": "CBMZRateConstants.k_R137",
      "reference": {
        "notes": "cbmz_mosaic.eqn {137:117} API + OH = .0064 API1 + .055 API2"
      }
    },
    {
      "id": "R138",
      "name": "118",
      "substrates": [
        {
          "species": "API",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": null,
      "rate": "CBMZRateConstants.k_R138",
      "reference": {
        "notes": "cbmz_mosaic.eqn {138:118} API + NO3 = .0 API1 + .0 API2"
      }
    },
    {
      "id": "R139",
      "name": "119",
      "substrates": [
        {
          "species": "API",
          "stoichiometry": 1
        },
        {
          "species": "O3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "API1",
          "stoichiometry": 0.02199999988079071
        },
        {
          "species": "API2",
          "stoichiometry": 0.1899999976158142
        }
      ],
      "rate": "CBMZRateConstants.k_R139",
      "reference": {
        "notes": "cbmz_mosaic.eqn {139:119} API + O3 = .022 API1 + .19 API2"
      }
    },
    {
      "id": "R140",
      "name": "120",
      "substrates": [
        {
          "species": "LIM",
          "stoichiometry": 1
        },
        {
          "species": "OH",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "LIM1",
          "stoichiometry": 0.03700000047683716
        },
        {
          "species": "LIM2",
          "stoichiometry": 0.0560000017285347
        }
      ],
      "rate": "CBMZRateConstants.k_R140",
      "reference": {
        "notes": "cbmz_mosaic.eqn {140:120} LIM + OH = .037 LIM1 + .056 LIM2"
      }
    },
    {
      "id": "R141",
      "name": "121",
      "substrates": [
        {
          "species": "LIM",
          "stoichiometry": 1
        },
        {
          "species": "NO3",
          "stoichiometry": 1
        }
      ],
      "products": null,
      "rate": "CBMZRateConstants.k_R141",
      "reference": {
        "notes": "cbmz_mosaic.eqn {141:121} LIM + NO3 = .0 LIM1 + .0 LIM2"
      }
    },
    {
      "id": "R142",
      "name": "122",
      "substrates": [
        {
          "species": "LIM",
          "stoichiometry": 1
        },
        {
          "species": "O3",
          "stoichiometry": 1
        }
      ],
      "products": [
        {
          "species": "LIM1",
          "stoichiometry": 0.12999999523162842
        },
        {
          "species": "LIM2",
          "stoichiometry": 0.1899999976158142
        }
      ],
      "rate": "CBMZRateConstants.k_R142",
      "reference": {
        "notes": "cbmz_mosaic.eqn {142:122} LIM + O3 = .13 LIM1 + .19 LIM2"
      }
    }
  ],
  "tests": [
    {
      "id": "scm_surface_noon_trajectory",
      "description": "The whole integrated state (64 species) of the reference column's surface layer at local noon (step 364 level 1, T = 309.11 K, M = 2.3344e19 molec/cm3, j(NO2) = 5.56e-3 /s), integrated 10 and 60 s from the state WRF handed KPP. 60 s is the model's own chemistry step chemdt, so this is exactly the call WRF-Chem makes, with the fastest photochemistry in the run.\n\nReference: the CONTINUOUS mechanism, not WRF's own step. Ten of CBM-Z's rate coefficients are state-dependent (the lumped peroxy-peroxy reactions {127:107}..{136:116} read the ten peroxy concentrations), and WRF calls Update_RCONST ONCE per chemistry step, so over its 60 s step those ten are FROZEN at the input state -- while this reaction system, whose coupling edges drive them from its own species, updates them continuously. The two are different trajectories of the same network. Verified rather than assumed: integrating this document's mass action with the peroxy coefficients held at their t = 0 values reproduces WRF's dumped var_out to 4.9e-9, and with them live it reproduces this document's own answer -- so the gap is the operator split, not a transcription error.\n\nSo kernels/cbmz_driver gained an ESM_NSUB loop that splits the step into nsub equal sub-steps and refreshes RCONST before each, converging the Fortran to the continuous limit that this document means; nsub = 1 reproduces the previous one-shot reference bit for bit. Convergence is clean and first order -- each factor of ten in nsub cuts the change by ten -- and the reference used here is nsub = 10000 at RTOL 1e-9, ATOL 1e-3 molec/cm3 (WRF itself runs KPP at RTOL 1e-3, ATOL 1.0, at which the trace species are not resolved at all). Richardson on the last refinement puts that reference within about 1e-7 of the limit.\n\nTolerance: rel 1e-5 with an absolute floor of 1e-3 molec/cm3, the reference integrator's own ATOL. rel 1e-5 is the solver-to-solver agreement expected between the KPP Rosenbrock and the binding's integrator; the rate coefficients underneath are already pinned to 1e-9 by the CBMZRateConstants tests. 43 of the 64 integrated species exceed 100 molec/cm3 at this state and are therefore pinned at 1e-5 RELATIVE; those are the measurements this test makes. Measured: over the 43 integrated species above 100 molec/cm3 the largest relative residual is 6.9e-08 (XPAR at t = 60 s), consistent with the reference's own remaining distance to the continuous limit; the trace species below one molecule per cm3 differ by many orders of magnitude relatively and are covered by the absolute floor. WRF's own one-shot step (nsub = 1) differs from this converged reference by 2.4e-04 at 10 s (XPAR) and 1.6e-03 at 60 s (XPAR), which is the size of the frozen-coefficient lag (WRF's peroxy coefficients held at the step's input state) at this state.\n\nTHE REMAINING 42 ASSERTIONS ARE NULL TESTS, and the absolute floor is not this document's accuracy. They are ANOL, API, API1, API2, ARO1, ARO2, CRES, CRO, ISOP, ISOPN, ISOPO2, ISOPP, ISOPRD, LIM, LIM1, LIM2, O1D, OPEN, TO2, TOL, XYL -- every one of them BELOW ONE MOLECULE PER CUBIC CENTIMETRE, because this idealized column's initial profile carries no aromatics, isoprene or terpenes and nothing in the mechanism makes them: API and LIM are decaying exponentials with no source and reach 1e-94 and 1e-193 here. Such a number is not inaccurate, it is ABSENT, and no integrator has relative accuracy on it. Asserting it at the reference integrator's own ATOL therefore measures nothing about the species -- but it is still worth asserting, because a spurious source term, a sign error or a mis-wired stoichiometry would move any of them far above 1e-3 molec/cm3 and fail. Read abs 1e-3 as the floor below which this column has no chemistry, never as the accuracy of the 43 species above it.\n\nHCl and NH3 are not asserted: they are reservoir species here (see their declarations), and the Rust runner materializes neither a state nor an observed for a constant species, so an assertion on one errors rather than reading the parameter (EarthSciAST #472, which also covers the constraint_equations route this document would otherwise have taken). What they would assert -- that the gas mechanism leaves them exactly where it found them -- is structural in this document rather than numerical.\n\nState: data/eqwefic/dumps/chem170_wrf/esm_dump_cbmz_kpp_364.json level k = 1; reference chem170_scm/replay/kptn_364_{10,60}_10000.json. The run is described in data/eqwefic/notes/chem170_scm_reference_run.md.",
      "time_span": {
        "start": 0,
        "end": 60.0
      },
      "tolerance": {
        "rel": 1e-05,
        "abs": 0.001
      },
      "initial_conditions": {
        "H2SO4": 167793844.05364805,
        "HCOOH": 940608081.176528,
        "RCOOH": 1871595543.3164022,
        "ARO1": 0.019269287283393336,
        "ARO2": 0.049231992040399915,
        "ALK1": 41404903.617511705,
        "OLE1": 23412777.21823148,
        "API1": 0.020963994745431522,
        "API2": 0.16323119740707312,
        "LIM1": 0.11241999951580842,
        "LIM2": 0.16322906187546485,
        "SO2": 1776460782.9190242,
        "O1D": 0.015631994976912787,
        "ANOL": 0.0023344358935166254,
        "H2O2": 34609555069.201675,
        "PAN": 76961905.56287676,
        "TOL": 0.17251449172224936,
        "N2O5": 220.88139920702284,
        "XYL": 0.06824991934412515,
        "CH4": 39614358539959.875,
        "CRO": 0.002334436047996632,
        "API": 0.002334436047996632,
        "LIM": 0.002334436047996632,
        "HNO4": 680922.8781017046,
        "TO2": 0.00762607976860755,
        "C2H6": 14786722795.741589,
        "XPAR": 325848.33383532846,
        "ETHOOH": 11751147678.880539,
        "HONO": 2089409.45981405,
        "CH3OOH": 33300024418.017097,
        "C2H4": 2811012193.6878138,
        "CH3OH": 1396016519.0598223,
        "CRES": 0.026854379180866954,
        "O3P": 3178.723362318046,
        "HNO3": 1281738355.665585,
        "CO": 1859614695183.867,
        "ISOPN": 0.002334436047996632,
        "PAR": 82446455956.48032,
        "OPEN": 0.03164054794570781,
        "ISOPP": 0.002334436047996632,
        "ISOPO2": 0.002334436047996632,
        "OLET": 488564804.74004686,
        "ISOP": 0.0023344358935166254,
        "HCHO": 13675582656.10723,
        "XO2": 28514423.691775426,
        "AONE": 1646337413.6016686,
        "OLEI": 1361143.7044709132,
        "MGLY": 22782305.734912343,
        "ETHP": 60357708.15285586,
        "NAP": 60865.86883023894,
        "ALD2": 5105662743.560515,
        "CH3O2": 532135723.9773575,
        "ISOPRD": 0.02044606406674669,
        "ROOH": 1155927542.929869,
        "ANO2": 288706.23094594415,
        "RO2": 21524268.839473903,
        "ONIT": 35702621.324967004,
        "NO3": 71597.9041400192,
        "NO": 102327007.9526251,
        "NO2": 380883629.9772625,
        "OH": 3333652.469351868,
        "O3": 598460989073.2762,
        "HO2": 385375296.0868791,
        "C2O3": 30461029.609013133
      },
      "parameter_overrides": {
        "H2O": 5.741257675631493e+17,
        "M": 2.334435809094009e+19,
        "CBMZRateConstants.T": 309.1141357421875,
        "CBMZRateConstants.j_o31d": 2.0706509531009942e-05,
        "CBMZRateConstants.j_o33p": 0.0003176535537932068,
        "CBMZRateConstants.j_no2": 0.00555551378056407,
        "CBMZRateConstants.j_no3o": 0.1376122534275055,
        "CBMZRateConstants.j_hno2": 0.0012127247173339128,
        "CBMZRateConstants.j_hno3": 3.8736078522561e-07,
        "CBMZRateConstants.j_hno4": 2.5663800897746114e-06,
        "CBMZRateConstants.j_h2o2": 4.608004019246437e-06,
        "CBMZRateConstants.j_ch2or": 1.7385642422595993e-05,
        "CBMZRateConstants.j_ch2om": 2.7755671908380464e-05,
        "CBMZRateConstants.j_n2o5": 0.0,
        "HCl": 6853211902.568538,
        "NH3": 14056082.525449336
      },
      "assertions": [
        {
          "variable": "H2SO4",
          "time": 10.0,
          "expected": 167843365.59473267
        },
        {
          "variable": "HCOOH",
          "time": 10.0,
          "expected": 940637251.3886819
        },
        {
          "variable": "RCOOH",
          "time": 10.0,
          "expected": 1872137020.907333
        },
        {
          "variable": "ARO1",
          "time": 10.0,
          "expected": 0.019274238081877722
        },
        {
          "variable": "ARO2",
          "time": 10.0,
          "expected": 0.04924570194396779
        },
        {
          "variable": "ALK1",
          "time": 10.0,
          "expected": 41431479.423715405
        },
        {
          "variable": "OLE1",
          "time": 10.0,
          "expected": 23416635.3686199
        },
        {
          "variable": "API1",
          "time": 10.0,
          "expected": 0.021015350563869755
        },
        {
          "variable": "API2",
          "time": 10.0,
          "expected": 0.16367472489576781
        },
        {
          "variable": "LIM1",
          "time": 10.0,
          "expected": 0.11272345925810186
        },
        {
          "variable": "LIM2",
          "time": 10.0,
          "expected": 0.1636725803211977
        },
        {
          "variable": "SO2",
          "time": 10.0,
          "expected": 1776411261.377936
        },
        {
          "variable": "O1D",
          "time": 10.0,
          "expected": 0.015550117032838512
        },
        {
          "variable": "ANOL",
          "time": 10.0,
          "expected": 0.0023341825261280536
        },
        {
          "variable": "H2O2",
          "time": 10.0,
          "expected": 34613703707.56331
        },
        {
          "variable": "PAN",
          "time": 10.0,
          "expected": 76436455.10550484
        },
        {
          "variable": "TOL",
          "time": 10.0,
          "expected": 0.17248044606602278
        },
        {
          "variable": "N2O5",
          "time": 10.0,
          "expected": 213.3176195760257
        },
        {
          "variable": "XYL",
          "time": 10.0,
          "expected": 0.06819394231531585
        },
        {
          "variable": "CH4",
          "time": 10.0,
          "expected": 39614348220360.99
        },
        {
          "variable": "CRO",
          "time": 10.0,
          "expected": 0.002227708336098089
        },
        {
          "variable": "API",
          "time": 10.0,
          "expected": 1.8785751212069104e-18
        },
        {
          "variable": "LIM",
          "time": 10.0,
          "expected": 4.5433508763479625e-35
        },
        {
          "variable": "HNO4",
          "time": 10.0,
          "expected": 634485.9611637903
        },
        {
          "variable": "TO2",
          "time": 10.0,
          "expected": 0.007615464206656948
        },
        {
          "variable": "C2H6",
          "time": 10.0,
          "expected": 14786615525.312233
        },
        {
          "variable": "XPAR",
          "time": 10.0,
          "expected": 321067.83883102733
        },
        {
          "variable": "ETHOOH",
          "time": 10.0,
          "expected": 11749618766.451275
        },
        {
          "variable": "HONO",
          "time": 10.0,
          "expected": 2087489.7541289951
        },
        {
          "variable": "CH3OOH",
          "time": 10.0,
          "expected": 33301305508.97679
        },
        {
          "variable": "C2H4",
          "time": 10.0,
          "expected": 2810213299.450068
        },
        {
          "variable": "CH3OH",
          "time": 10.0,
          "expected": 1397132501.2406461
        },
        {
          "variable": "CRES",
          "time": 10.0,
          "expected": 0.02682434264777853
        },
        {
          "variable": "O3P",
          "time": 10.0,
          "expected": 3161.6731821407006
        },
        {
          "variable": "HNO3",
          "time": 10.0,
          "expected": 1281827533.170598
        },
        {
          "variable": "CO",
          "time": 10.0,
          "expected": 1859610883299.8486
        },
        {
          "variable": "ISOPN",
          "time": 10.0,
          "expected": 0.0022024830383690305
        },
        {
          "variable": "PAR",
          "time": 10.0,
          "expected": 82441586684.10815
        },
        {
          "variable": "OPEN",
          "time": 10.0,
          "expected": 0.03162816574457536
        },
        {
          "variable": "ISOPP",
          "time": 10.0,
          "expected": 0.002209812405647277
        },
        {
          "variable": "ISOPO2",
          "time": 10.0,
          "expected": 0.002213353340503975
        },
        {
          "variable": "OLET",
          "time": 10.0,
          "expected": 488087555.8555516
        },
        {
          "variable": "ISOP",
          "time": 10.0,
          "expected": 0.002326640046161813
        },
        {
          "variable": "HCHO",
          "time": 10.0,
          "expected": 13676369007.126143
        },
        {
          "variable": "XO2",
          "time": 10.0,
          "expected": 28472055.628687218
        },
        {
          "variable": "AONE",
          "time": 10.0,
          "expected": 1647230508.3576488
        },
        {
          "variable": "OLEI",
          "time": 10.0,
          "expected": 1356123.813293058
        },
        {
          "variable": "MGLY",
          "time": 10.0,
          "expected": 22786238.189058583
        },
        {
          "variable": "ETHP",
          "time": 10.0,
          "expected": 60204052.89006372
        },
        {
          "variable": "NAP",
          "time": 10.0,
          "expected": 60857.271369674134
        },
        {
          "variable": "ALD2",
          "time": 10.0,
          "expected": 5106134209.204248
        },
        {
          "variable": "CH3O2",
          "time": 10.0,
          "expected": 531836537.34651846
        },
        {
          "variable": "ISOPRD",
          "time": 10.0,
          "expected": 0.020456184155801676
        },
        {
          "variable": "ROOH",
          "time": 10.0,
          "expected": 1156565766.185833
        },
        {
          "variable": "ANO2",
          "time": 10.0,
          "expected": 288637.29172512464
        },
        {
          "variable": "RO2",
          "time": 10.0,
          "expected": 21465927.81740856
        },
        {
          "variable": "ONIT",
          "time": 10.0,
          "expected": 35716166.314117014
        },
        {
          "variable": "NO3",
          "time": 10.0,
          "expected": 72856.31486965631
        },
        {
          "variable": "NO",
          "time": 10.0,
          "expected": 101950159.93249561
        },
        {
          "variable": "NO2",
          "time": 10.0,
          "expected": 381730327.8935538
        },
        {
          "variable": "OH",
          "time": 10.0,
          "expected": 3315008.0588833783
        },
        {
          "variable": "O3",
          "time": 10.0,
          "expected": 598443237008.3616
        },
        {
          "variable": "HO2",
          "time": 10.0,
          "expected": 385759552.22294545
        },
        {
          "variable": "C2O3",
          "time": 10.0,
          "expected": 30538957.72791252
        },
        {
          "variable": "H2SO4",
          "time": 60.0,
          "expected": 168090822.31894168
        },
        {
          "variable": "HCOOH",
          "time": 60.0,
          "expected": 940782882.5109912
        },
        {
          "variable": "RCOOH",
          "time": 60.0,
          "expected": 1874861943.483654
        },
        {
          "variable": "ARO1",
          "time": 60.0,
          "expected": 0.0192989255193846
        },
        {
          "variable": "ARO2",
          "time": 60.0,
          "expected": 0.04931406715588757
        },
        {
          "variable": "ALK1",
          "time": 60.0,
          "expected": 41564265.0810412
        },
        {
          "variable": "OLE1",
          "time": 60.0,
          "expected": 23435858.61575884
        },
        {
          "variable": "API1",
          "time": 60.0,
          "expected": 0.021015350563870168
        },
        {
          "variable": "API2",
          "time": 60.0,
          "expected": 0.16367472489577023
        },
        {
          "variable": "LIM1",
          "time": 60.0,
          "expected": 0.11272345925810238
        },
        {
          "variable": "LIM2",
          "time": 60.0,
          "expected": 0.16367258032119952
        },
        {
          "variable": "SO2",
          "time": 60.0,
          "expected": 1776163804.6537127
        },
        {
          "variable": "O1D",
          "time": 60.0,
          "expected": 0.015547834533702532
        },
        {
          "variable": "ANOL",
          "time": 60.0,
          "expected": 0.0023329167678425543
        },
        {
          "variable": "H2O2",
          "time": 60.0,
          "expected": 34634600043.78202
        },
        {
          "variable": "PAN",
          "time": 60.0,
          "expected": 73998766.49400716
        },
        {
          "variable": "TOL",
          "time": 60.0,
          "expected": 0.17231040802113445
        },
        {
          "variable": "N2O5",
          "time": 60.0,
          "expected": 216.27719061286038
        },
        {
          "variable": "XYL",
          "time": 60.0,
          "expected": 0.06791489170136039
        },
        {
          "variable": "CH4",
          "time": 60.0,
          "expected": 39614296649526.98
        },
        {
          "variable": "CRO",
          "time": 60.0,
          "expected": 0.001769256390757816
        },
        {
          "variable": "API",
          "time": 60.0,
          "expected": 6.437409994689821e-94
        },
        {
          "variable": "LIM",
          "time": 60.0,
          "expected": 1.3090667783553937e-193
        },
        {
          "variable": "HNO4",
          "time": 60.0,
          "expected": 638070.0231054643
        },
        {
          "variable": "TO2",
          "time": 60.0,
          "expected": 0.007565087607238271
        },
        {
          "variable": "C2H6",
          "time": 60.0,
          "expected": 14786078001.657125
        },
        {
          "variable": "XPAR",
          "time": 60.0,
          "expected": 317879.2466201585
        },
        {
          "variable": "ETHOOH",
          "time": 60.0,
          "expected": 11741944075.437836
        },
        {
          "variable": "HONO",
          "time": 60.0,
          "expected": 2077505.217159817
        },
        {
          "variable": "CH3OOH",
          "time": 60.0,
          "expected": 33307748717.652977
        },
        {
          "variable": "C2H4",
          "time": 60.0,
          "expected": 2806224242.3034325
        },
        {
          "variable": "CH3OH",
          "time": 60.0,
          "expected": 1402687931.7885919
        },
        {
          "variable": "CRES",
          "time": 60.0,
          "expected": 0.02667477719740068
        },
        {
          "variable": "O3P",
          "time": 60.0,
          "expected": 3161.4415380071796
        },
        {
          "variable": "HNO3",
          "time": 60.0,
          "expected": 1282275598.2351437
        },
        {
          "variable": "CO",
          "time": 60.0,
          "expected": 1859591860019.2266
        },
        {
          "variable": "ISOPN",
          "time": 60.0,
          "expected": 0.0016461426419459978
        },
        {
          "variable": "PAR",
          "time": 60.0,
          "expected": 82417359927.27357
        },
        {
          "variable": "OPEN",
          "time": 60.0,
          "expected": 0.0315635618167471
        },
        {
          "variable": "ISOPP",
          "time": 60.0,
          "expected": 0.0016839920103401
        },
        {
          "variable": "ISOPO2",
          "time": 60.0,
          "expected": 0.0017028307744551478
        },
        {
          "variable": "OLET",
          "time": 60.0,
          "expected": 485709464.8085383
        },
        {
          "variable": "ISOP",
          "time": 60.0,
          "expected": 0.0022880691000410447
        },
        {
          "variable": "HCHO",
          "time": 60.0,
          "expected": 13680079804.23619
        },
        {
          "variable": "XO2",
          "time": 60.0,
          "expected": 28261602.379877705
        },
        {
          "variable": "AONE",
          "time": 60.0,
          "expected": 1651658763.6564054
        },
        {
          "variable": "OLEI",
          "time": 60.0,
          "expected": 1331309.0820950072
        },
        {
          "variable": "MGLY",
          "time": 60.0,
          "expected": 22806062.540595457
        },
        {
          "variable": "ETHP",
          "time": 60.0,
          "expected": 59508812.13210742
        },
        {
          "variable": "NAP",
          "time": 60.0,
          "expected": 60816.15609901428
        },
        {
          "variable": "ALD2",
          "time": 60.0,
          "expected": 5108425355.288381
        },
        {
          "variable": "CH3O2",
          "time": 60.0,
          "expected": 530514106.3572062
        },
        {
          "variable": "ISOPRD",
          "time": 60.0,
          "expected": 0.02048145925551938
        },
        {
          "variable": "ROOH",
          "time": 60.0,
          "expected": 1159732555.6335824
        },
        {
          "variable": "ANO2",
          "time": 60.0,
          "expected": 288369.74805776967
        },
        {
          "variable": "RO2",
          "time": 60.0,
          "expected": 21255014.419731885
        },
        {
          "variable": "ONIT",
          "time": 60.0,
          "expected": 35782986.05003849
        },
        {
          "variable": "NO3",
          "time": 60.0,
          "expected": 73727.01025717321
        },
        {
          "variable": "NO",
          "time": 60.0,
          "expected": 101272209.48939605
        },
        {
          "variable": "NO2",
          "time": 60.0,
          "expected": 384336647.103551
        },
        {
          "variable": "OH",
          "time": 60.0,
          "expected": 3314548.5235587293
        },
        {
          "variable": "O3",
          "time": 60.0,
          "expected": 598355395471.9587
        },
        {
          "variable": "HO2",
          "time": 60.0,
          "expected": 386831957.07700574
        },
        {
          "variable": "C2O3",
          "time": 60.0,
          "expected": 30686003.55715634
        }
      ]
    },
    {
      "id": "scm_midtrop_afternoon_trajectory",
      "description": "Mid-troposphere, step 601 level 41 (T = 265.53 K, M = 1.3856e19 molec/cm3). Half the surface air density and 43 K colder, so the Troe reactions sit well off their high-pressure limits while the state is still fully photolysing.\n\nReference: the CONTINUOUS mechanism, not WRF's own step. Ten of CBM-Z's rate coefficients are state-dependent (the lumped peroxy-peroxy reactions {127:107}..{136:116} read the ten peroxy concentrations), and WRF calls Update_RCONST ONCE per chemistry step, so over its 60 s step those ten are FROZEN at the input state -- while this reaction system, whose coupling edges drive them from its own species, updates them continuously. The two are different trajectories of the same network. Verified rather than assumed: integrating this document's mass action with the peroxy coefficients held at their t = 0 values reproduces WRF's dumped var_out to 4.9e-9, and with them live it reproduces this document's own answer -- so the gap is the operator split, not a transcription error.\n\nSo kernels/cbmz_driver gained an ESM_NSUB loop that splits the step into nsub equal sub-steps and refreshes RCONST before each, converging the Fortran to the continuous limit that this document means; nsub = 1 reproduces the previous one-shot reference bit for bit. Convergence is clean and first order -- each factor of ten in nsub cuts the change by ten -- and the reference used here is nsub = 10000 at RTOL 1e-9, ATOL 1e-3 molec/cm3 (WRF itself runs KPP at RTOL 1e-3, ATOL 1.0, at which the trace species are not resolved at all). Richardson on the last refinement puts that reference within about 1e-7 of the limit.\n\nTolerance: rel 1e-5 with an absolute floor of 1e-3 molec/cm3, the reference integrator's own ATOL. rel 1e-5 is the solver-to-solver agreement expected between the KPP Rosenbrock and the binding's integrator; the rate coefficients underneath are already pinned to 1e-9 by the CBMZRateConstants tests. 43 of the 64 integrated species exceed 100 molec/cm3 at this state and are therefore pinned at 1e-5 RELATIVE; those are the measurements this test makes. Measured: over the 43 integrated species above 100 molec/cm3 the largest relative residual is 9.6e-08 (XPAR at t = 60 s), consistent with the reference's own remaining distance to the continuous limit; the trace species below one molecule per cm3 differ by many orders of magnitude relatively and are covered by the absolute floor. WRF's own one-shot step (nsub = 1) differs from this converged reference by 2.8e-04 at 10 s (XPAR) and 1.9e-03 at 60 s (XPAR), which is the size of the frozen-coefficient lag (WRF's peroxy coefficients held at the step's input state) at this state.\n\nTHE REMAINING 42 ASSERTIONS ARE NULL TESTS, and the absolute floor is not this document's accuracy. They are ANOL, API, API1, API2, ARO1, ARO2, CRES, CRO, ISOP, ISOPN, ISOPO2, ISOPP, ISOPRD, LIM, LIM1, LIM2, O1D, OPEN, TO2, TOL, XYL -- every one of them BELOW ONE MOLECULE PER CUBIC CENTIMETRE, because this idealized column's initial profile carries no aromatics, isoprene or terpenes and nothing in the mechanism makes them: API and LIM are decaying exponentials with no source and reach 1e-94 and 1e-193 here. Such a number is not inaccurate, it is ABSENT, and no integrator has relative accuracy on it. Asserting it at the reference integrator's own ATOL therefore measures nothing about the species -- but it is still worth asserting, because a spurious source term, a sign error or a mis-wired stoichiometry would move any of them far above 1e-3 molec/cm3 and fail. Read abs 1e-3 as the floor below which this column has no chemistry, never as the accuracy of the 43 species above it.\n\nHCl and NH3 are not asserted: they are reservoir species here (see their declarations), and the Rust runner materializes neither a state nor an observed for a constant species, so an assertion on one errors rather than reading the parameter (EarthSciAST #472, which also covers the constraint_equations route this document would otherwise have taken). What they would assert -- that the gas mechanism leaves them exactly where it found them -- is structural in this document rather than numerical.\n\nState: data/eqwefic/dumps/chem170_wrf/esm_dump_cbmz_kpp_601.json level k = 41; reference chem170_scm/replay/kptn_601_{10,60}_10000.json. The run is described in data/eqwefic/notes/chem170_scm_reference_run.md.",
      "time_span": {
        "start": 0,
        "end": 60.0
      },
      "tolerance": {
        "rel": 1e-05,
        "abs": 0.001
      },
      "initial_conditions": {
        "H2SO4": 11847540.94704923,
        "HCOOH": 713186777.263838,
        "RCOOH": 1710186635.1802225,
        "ARO1": 0.013215428904178804,
        "ARO2": 0.03414579126401534,
        "ALK1": 32399318.127933003,
        "OLE1": 15236480.198375171,
        "API1": 0.019667536716742557,
        "API2": 0.15927741261444098,
        "LIM1": 0.10941551139760468,
        "LIM2": 0.15927499495675485,
        "SO2": 1310889904.6743295,
        "O1D": 0.003999577834909692,
        "ANOL": 0.0013855662398690011,
        "H2O2": 19454938226.286568,
        "PAN": 378091251.32597,
        "TOL": 0.08695689744210441,
        "N2O5": 837.1965399755329,
        "XYL": 0.024643715857813255,
        "CH4": 23550064280573.51,
        "CRO": 0.0013855662398690011,
        "API": 0.0013855662398690011,
        "LIM": 0.0013855662398690011,
        "HNO4": 7814739.223561938,
        "TO2": 0.00461794293348315,
        "C2H6": 8800251302.712246,
        "XPAR": 31483.13992680837,
        "ETHOOH": 6915395093.916344,
        "HONO": 136902.97403534682,
        "CH3OOH": 16495270440.675514,
        "C2H4": 1500894074.9456296,
        "CH3OH": 507774517.5063688,
        "CRES": 0.01261549771194939,
        "O3P": 936.1915909042899,
        "HNO3": 932479151.0805724,
        "CO": 1111863035121.7878,
        "ISOPN": 0.0013855662398690011,
        "PAR": 48022380948.34894,
        "OPEN": 0.006400610090121497,
        "ISOPP": 0.0013855662398690011,
        "ISOPO2": 0.0013855662398690011,
        "OLET": 123674118.33771768,
        "ISOP": 0.0013855662398690011,
        "HCHO": 3305593800.7833447,
        "XO2": 3695907.9954618416,
        "AONE": 989051089.1044973,
        "OLEI": 222165.83306922263,
        "MGLY": 11006220.837409338,
        "ETHP": 14463157.811701568,
        "NAP": 5055.303490329639,
        "ALD2": 3510003876.4139476,
        "CH3O2": 78506177.00101075,
        "ISOPRD": 0.010581683526693638,
        "ROOH": 1426778722.8211954,
        "ANO2": 34436.002799633556,
        "RO2": 4628614.492934034,
        "ONIT": 15365691.230273679,
        "NO3": 10300.691630687637,
        "NO": 13768698.134249192,
        "NO2": 50453990.6740849,
        "OH": 323905.0927830306,
        "O3": 408235731433.6474,
        "HO2": 78616164.21380737,
        "C2O3": 6610929.463040047
      },
      "parameter_overrides": {
        "H2O": 3.797923615735808e+16,
        "M": 1.3855661803675058e+19,
        "CBMZRateConstants.T": 265.53271484375,
        "CBMZRateConstants.j_o31d": 4.190368144918466e-06,
        "CBMZRateConstants.j_o33p": 6.95342241670005e-05,
        "CBMZRateConstants.j_no2": 0.0016093809390440583,
        "CBMZRateConstants.j_no3o": 0.02909519150853157,
        "CBMZRateConstants.j_hno2": 0.00036650561378337443,
        "CBMZRateConstants.j_hno3": 1.150374586700309e-07,
        "CBMZRateConstants.j_hno4": 7.747925678813772e-07,
        "CBMZRateConstants.j_h2o2": 1.4816707789577777e-06,
        "CBMZRateConstants.j_ch2or": 5.617866918328218e-06,
        "CBMZRateConstants.j_ch2om": 9.354756002721842e-06,
        "CBMZRateConstants.j_n2o5": 0.0,
        "HCl": 1635605727.649102,
        "NH3": 1768266.667950874
      },
      "assertions": [
        {
          "variable": "H2SO4",
          "time": 10.0,
          "expected": 11851086.123988386
        },
        {
          "variable": "HCOOH",
          "time": 10.0,
          "expected": 713189217.4296607
        },
        {
          "variable": "RCOOH",
          "time": 10.0,
          "expected": 1710227300.9415865
        },
        {
          "variable": "ARO1",
          "time": 10.0,
          "expected": 0.013215654834633635
        },
        {
          "variable": "ARO2",
          "time": 10.0,
          "expected": 0.03414641691758626
        },
        {
          "variable": "ALK1",
          "time": 10.0,
          "expected": 32400830.088055525
        },
        {
          "variable": "OLE1",
          "time": 10.0,
          "expected": 15236613.8669863
        },
        {
          "variable": "API1",
          "time": 10.0,
          "expected": 0.01969801902721079
        },
        {
          "variable": "API2",
          "time": 10.0,
          "expected": 0.15954066892767677
        },
        {
          "variable": "LIM1",
          "time": 10.0,
          "expected": 0.10959563356916362
        },
        {
          "variable": "LIM2",
          "time": 10.0,
          "expected": 0.15953825047424713
        },
        {
          "variable": "SO2",
          "time": 10.0,
          "expected": 1310886359.4974227
        },
        {
          "variable": "O1D",
          "time": 10.0,
          "expected": 0.00399963190850197
        },
        {
          "variable": "ANOL",
          "time": 10.0,
          "expected": 0.0013855532740929752
        },
        {
          "variable": "H2O2",
          "time": 10.0,
          "expected": 19454790933.7881
        },
        {
          "variable": "PAN",
          "time": 10.0,
          "expected": 378120183.328614
        },
        {
          "variable": "TOL",
          "time": 10.0,
          "expected": 0.08695490860108912
        },
        {
          "variable": "N2O5",
          "time": 10.0,
          "expected": 839.2925842111325
        },
        {
          "variable": "XYL",
          "time": 10.0,
          "expected": 0.024641615500861344
        },
        {
          "variable": "CH4",
          "time": 10.0,
          "expected": 23550064046042.254
        },
        {
          "variable": "CRO",
          "time": 10.0,
          "expected": 0.0013765107702590448
        },
        {
          "variable": "API",
          "time": 10.0,
          "expected": 6.107425603734647e-17
        },
        {
          "variable": "LIM",
          "time": 10.0,
          "expected": 3.246924056721511e-25
        },
        {
          "variable": "HNO4",
          "time": 10.0,
          "expected": 7792823.805505273
        },
        {
          "variable": "TO2",
          "time": 10.0,
          "expected": 0.004615330092643166
        },
        {
          "variable": "C2H6",
          "time": 10.0,
          "expected": 8800248128.577145
        },
        {
          "variable": "XPAR",
          "time": 10.0,
          "expected": 31413.381877148964
        },
        {
          "variable": "ETHOOH",
          "time": 10.0,
          "expected": 6915261593.89006
        },
        {
          "variable": "HONO",
          "time": 10.0,
          "expected": 136702.92081299057
        },
        {
          "variable": "CH3OOH",
          "time": 10.0,
          "expected": 16495145053.043863
        },
        {
          "variable": "C2H4",
          "time": 10.0,
          "expected": 1500851329.140403
        },
        {
          "variable": "CH3OH",
          "time": 10.0,
          "expected": 507812256.57052577
        },
        {
          "variable": "CRES",
          "time": 10.0,
          "expected": 0.01261413750021739
        },
        {
          "variable": "O3P",
          "time": 10.0,
          "expected": 941.2017859205381
        },
        {
          "variable": "HNO3",
          "time": 10.0,
          "expected": 932479036.167394
        },
        {
          "variable": "CO",
          "time": 10.0,
          "expected": 1111862967948.199
        },
        {
          "variable": "ISOPN",
          "time": 10.0,
          "expected": 0.0013570323656655668
        },
        {
          "variable": "PAR",
          "time": 10.0,
          "expected": 48022104025.67582
        },
        {
          "variable": "OPEN",
          "time": 10.0,
          "expected": 0.006401916670427418
        },
        {
          "variable": "ISOPP",
          "time": 10.0,
          "expected": 0.0013575710206391177
        },
        {
          "variable": "ISOPO2",
          "time": 10.0,
          "expected": 0.0013575920638384507
        },
        {
          "variable": "OLET",
          "time": 10.0,
          "expected": 123657648.64617606
        },
        {
          "variable": "ISOP",
          "time": 10.0,
          "expected": 0.0013849871876356926
        },
        {
          "variable": "HCHO",
          "time": 10.0,
          "expected": 3305541923.495122
        },
        {
          "variable": "XO2",
          "time": 10.0,
          "expected": 3695973.7315841303
        },
        {
          "variable": "AONE",
          "time": 10.0,
          "expected": 989100412.7828687
        },
        {
          "variable": "OLEI",
          "time": 10.0,
          "expected": 221926.949022887
        },
        {
          "variable": "MGLY",
          "time": 10.0,
          "expected": 11006860.732194385
        },
        {
          "variable": "ETHP",
          "time": 10.0,
          "expected": 14453218.773240948
        },
        {
          "variable": "NAP",
          "time": 10.0,
          "expected": 5056.528046701833
        },
        {
          "variable": "ALD2",
          "time": 10.0,
          "expected": 3509999249.2585974
        },
        {
          "variable": "CH3O2",
          "time": 10.0,
          "expected": 78439788.36397405
        },
        {
          "variable": "ISOPRD",
          "time": 10.0,
          "expected": 0.010584359527273227
        },
        {
          "variable": "ROOH",
          "time": 10.0,
          "expected": 1426809797.5762248
        },
        {
          "variable": "ANO2",
          "time": 10.0,
          "expected": 34435.39435999899
        },
        {
          "variable": "RO2",
          "time": 10.0,
          "expected": 4630619.798486304
        },
        {
          "variable": "ONIT",
          "time": 10.0,
          "expected": 15366067.018442534
        },
        {
          "variable": "NO3",
          "time": 10.0,
          "expected": 10292.701882273306
        },
        {
          "variable": "NO",
          "time": 10.0,
          "expected": 13770299.769441156
        },
        {
          "variable": "NO2",
          "time": 10.0,
          "expected": 50445314.20553889
        },
        {
          "variable": "OH",
          "time": 10.0,
          "expected": 323912.25065462175
        },
        {
          "variable": "O3",
          "time": 10.0,
          "expected": 408235068239.7438
        },
        {
          "variable": "HO2",
          "time": 10.0,
          "expected": 78603999.33792043
        },
        {
          "variable": "C2O3",
          "time": 10.0,
          "expected": 6611394.543902965
        },
        {
          "variable": "H2SO4",
          "time": 60.0,
          "expected": 11868810.126896577
        },
        {
          "variable": "HCOOH",
          "time": 60.0,
          "expected": 713201416.3238208
        },
        {
          "variable": "RCOOH",
          "time": 60.0,
          "expected": 1710430586.186589
        },
        {
          "variable": "ARO1",
          "time": 60.0,
          "expected": 0.013216784129074186
        },
        {
          "variable": "ARO2",
          "time": 60.0,
          "expected": 0.03414954419451495
        },
        {
          "variable": "ALK1",
          "time": 60.0,
          "expected": 32408389.01672134
        },
        {
          "variable": "OLE1",
          "time": 60.0,
          "expected": 15237281.860296994
        },
        {
          "variable": "API1",
          "time": 60.0,
          "expected": 0.01969801902721099
        },
        {
          "variable": "API2",
          "time": 60.0,
          "expected": 0.159540668927683
        },
        {
          "variable": "LIM1",
          "time": 60.0,
          "expected": 0.10959563356916405
        },
        {
          "variable": "LIM2",
          "time": 60.0,
          "expected": 0.1595382504742501
        },
        {
          "variable": "SO2",
          "time": 60.0,
          "expected": 1310868635.4944768
        },
        {
          "variable": "O1D",
          "time": 60.0,
          "expected": 0.003999599403263382
        },
        {
          "variable": "ANOL",
          "time": 60.0,
          "expected": 0.0013854884533889545
        },
        {
          "variable": "H2O2",
          "time": 60.0,
          "expected": 19454053517.924652
        },
        {
          "variable": "PAN",
          "time": 60.0,
          "expected": 378264785.5768018
        },
        {
          "variable": "TOL",
          "time": 60.0,
          "expected": 0.08694496605321293
        },
        {
          "variable": "N2O5",
          "time": 60.0,
          "expected": 849.517733100647
        },
        {
          "variable": "XYL",
          "time": 60.0,
          "expected": 0.02463111743016649
        },
        {
          "variable": "CH4",
          "time": 60.0,
          "expected": 23550062873608.305
        },
        {
          "variable": "CRO",
          "time": 60.0,
          "expected": 0.00133220343024477
        },
        {
          "variable": "API",
          "time": 60.0,
          "expected": 1.0170104520500513e-83
        },
        {
          "variable": "LIM",
          "time": 60.0,
          "expected": 2.296867710638222e-133
        },
        {
          "variable": "HNO4",
          "time": 60.0,
          "expected": 7686121.869123593
        },
        {
          "variable": "TO2",
          "time": 60.0,
          "expected": 0.004602298824737348
        },
        {
          "variable": "C2H6",
          "time": 60.0,
          "expected": 8800232236.207624
        },
        {
          "variable": "XPAR",
          "time": 60.0,
          "expected": 31395.448414919825
        },
        {
          "variable": "ETHOOH",
          "time": 60.0,
          "expected": 6914592795.722033
        },
        {
          "variable": "HONO",
          "time": 60.0,
          "expected": 135713.8098430952
        },
        {
          "variable": "CH3OOH",
          "time": 60.0,
          "expected": 16494511412.572945
        },
        {
          "variable": "C2H4",
          "time": 60.0,
          "expected": 1500637637.616869
        },
        {
          "variable": "CH3OH",
          "time": 60.0,
          "expected": 508000441.62415326
        },
        {
          "variable": "CRES",
          "time": 60.0,
          "expected": 0.012607339860939896
        },
        {
          "variable": "O3P",
          "time": 60.0,
          "expected": 941.1919074341084
        },
        {
          "variable": "HNO3",
          "time": 60.0,
          "expected": 932478456.9266341
        },
        {
          "variable": "CO",
          "time": 60.0,
          "expected": 1111862632232.7651
        },
        {
          "variable": "ISOPN",
          "time": 60.0,
          "expected": 0.0012230020119611492
        },
        {
          "variable": "PAR",
          "time": 60.0,
          "expected": 48020720080.26805
        },
        {
          "variable": "OPEN",
          "time": 60.0,
          "expected": 0.00640840222676002
        },
        {
          "variable": "ISOPP",
          "time": 60.0,
          "expected": 0.001226068614970891
        },
        {
          "variable": "ISOPO2",
          "time": 60.0,
          "expected": 0.0012261937741174925
        },
        {
          "variable": "OLET",
          "time": 60.0,
          "expected": 123575340.0276689
        },
        {
          "variable": "ISOP",
          "time": 60.0,
          "expected": 0.0013820958221196333
        },
        {
          "variable": "HCHO",
          "time": 60.0,
          "expected": 3305280528.636628
        },
        {
          "variable": "XO2",
          "time": 60.0,
          "expected": 3696358.3836714146
        },
        {
          "variable": "AONE",
          "time": 60.0,
          "expected": 989346928.770164
        },
        {
          "variable": "OLEI",
          "time": 60.0,
          "expected": 220736.40765420618
        },
        {
          "variable": "MGLY",
          "time": 60.0,
          "expected": 11010053.162197573
        },
        {
          "variable": "ETHP",
          "time": 60.0,
          "expected": 14405167.652567199
        },
        {
          "variable": "NAP",
          "time": 60.0,
          "expected": 5062.515117480887
        },
        {
          "variable": "ALD2",
          "time": 60.0,
          "expected": 3509975782.082113
        },
        {
          "variable": "CH3O2",
          "time": 60.0,
          "expected": 78116914.73486386
        },
        {
          "variable": "ISOPRD",
          "time": 60.0,
          "expected": 0.010596505812575938
        },
        {
          "variable": "ROOH",
          "time": 60.0,
          "expected": 1426965521.3539884
        },
        {
          "variable": "ANO2",
          "time": 60.0,
          "expected": 34433.57748322448
        },
        {
          "variable": "RO2",
          "time": 60.0,
          "expected": 4640403.801912734
        },
        {
          "variable": "ONIT",
          "time": 60.0,
          "expected": 15367949.31265484
        },
        {
          "variable": "NO3",
          "time": 60.0,
          "expected": 10270.98753359582
        },
        {
          "variable": "NO",
          "time": 60.0,
          "expected": 13776507.90955166
        },
        {
          "variable": "NO2",
          "time": 60.0,
          "expected": 50400887.08766045
        },
        {
          "variable": "OH",
          "time": 60.0,
          "expected": 323856.4955995171
        },
        {
          "variable": "O3",
          "time": 60.0,
          "expected": 408231750489.86145
        },
        {
          "variable": "HO2",
          "time": 60.0,
          "expected": 78549459.67787494
        },
        {
          "variable": "C2O3",
          "time": 60.0,
          "expected": 6613934.569313381
        }
      ]
    },
    {
      "id": "scm_upper_trop_morning_trajectory",
      "description": "Upper troposphere, step 230 level 56 (T = 213.13 K, M = 5.4026e18 molec/cm3, the strongest photolysis in the run). The coldest and thinnest state of the column: the O3/O1D/OH chain runs hardest here relative to the local burden, so it is the stiffest of the four.\n\nReference: the CONTINUOUS mechanism, not WRF's own step. Ten of CBM-Z's rate coefficients are state-dependent (the lumped peroxy-peroxy reactions {127:107}..{136:116} read the ten peroxy concentrations), and WRF calls Update_RCONST ONCE per chemistry step, so over its 60 s step those ten are FROZEN at the input state -- while this reaction system, whose coupling edges drive them from its own species, updates them continuously. The two are different trajectories of the same network. Verified rather than assumed: integrating this document's mass action with the peroxy coefficients held at their t = 0 values reproduces WRF's dumped var_out to 4.9e-9, and with them live it reproduces this document's own answer -- so the gap is the operator split, not a transcription error.\n\nSo kernels/cbmz_driver gained an ESM_NSUB loop that splits the step into nsub equal sub-steps and refreshes RCONST before each, converging the Fortran to the continuous limit that this document means; nsub = 1 reproduces the previous one-shot reference bit for bit. Convergence is clean and first order -- each factor of ten in nsub cuts the change by ten -- and the reference used here is nsub = 10000 at RTOL 1e-9, ATOL 1e-3 molec/cm3 (WRF itself runs KPP at RTOL 1e-3, ATOL 1.0, at which the trace species are not resolved at all). Richardson on the last refinement puts that reference within about 1e-7 of the limit.\n\nTolerance: rel 1e-5 with an absolute floor of 1e-3 molec/cm3, the reference integrator's own ATOL. rel 1e-5 is the solver-to-solver agreement expected between the KPP Rosenbrock and the binding's integrator; the rate coefficients underneath are already pinned to 1e-9 by the CBMZRateConstants tests. 43 of the 64 integrated species exceed 100 molec/cm3 at this state and are therefore pinned at 1e-5 RELATIVE; those are the measurements this test makes. Measured: over the 42 integrated species above 100 molec/cm3 the largest relative residual is 8.5e-09 (NO3 at t = 60 s), consistent with the reference's own remaining distance to the continuous limit; the trace species below one molecule per cm3 differ by many orders of magnitude relatively and are covered by the absolute floor. WRF's own one-shot step (nsub = 1) differs from this converged reference by 7.9e-06 at 10 s (XPAR) and 7.3e-05 at 60 s (XPAR), which is the size of the frozen-coefficient lag (WRF's peroxy coefficients held at the step's input state) at this state.\n\nTHE REMAINING 42 ASSERTIONS ARE NULL TESTS, and the absolute floor is not this document's accuracy. They are ANOL, API, API1, API2, ARO1, ARO2, CRES, CRO, ISOP, ISOPN, ISOPO2, ISOPP, ISOPRD, LIM, LIM1, LIM2, O1D, OPEN, TO2, TOL, XYL -- every one of them BELOW ONE MOLECULE PER CUBIC CENTIMETRE, because this idealized column's initial profile carries no aromatics, isoprene or terpenes and nothing in the mechanism makes them: API and LIM are decaying exponentials with no source and reach 1e-94 and 1e-193 here. Such a number is not inaccurate, it is ABSENT, and no integrator has relative accuracy on it. Asserting it at the reference integrator's own ATOL therefore measures nothing about the species -- but it is still worth asserting, because a spurious source term, a sign error or a mis-wired stoichiometry would move any of them far above 1e-3 molec/cm3 and fail. Read abs 1e-3 as the floor below which this column has no chemistry, never as the accuracy of the 43 species above it.\n\nHCl and NH3 are not asserted: they are reservoir species here (see their declarations), and the Rust runner materializes neither a state nor an observed for a constant species, so an assertion on one errors rather than reading the parameter (EarthSciAST #472, which also covers the constraint_equations route this document would otherwise have taken). What they would assert -- that the gas mechanism leaves them exactly where it found them -- is structural in this document rather than numerical.\n\nState: data/eqwefic/dumps/chem170_wrf/esm_dump_cbmz_kpp_230.json level k = 56; reference chem170_scm/replay/kptn_230_{10,60}_10000.json. The run is described in data/eqwefic/notes/chem170_scm_reference_run.md.",
      "time_span": {
        "start": 0,
        "end": 60.0
      },
      "tolerance": {
        "rel": 1e-05,
        "abs": 0.001
      },
      "initial_conditions": {
        "H2SO4": 1811387.8405784573,
        "HCOOH": 270369052.50548035,
        "RCOOH": 405261325.06435287,
        "ARO1": 0.0026348647707279465,
        "ARO2": 0.006340923442538957,
        "ALK1": 3202550.74634394,
        "OLE1": 4206172.892542022,
        "API1": 0.0032609383765461776,
        "API2": 0.024037967760510984,
        "LIM1": 0.016617031532120404,
        "LIM2": 0.02403729048480456,
        "SO2": 533732585.7525701,
        "O1D": 0.046466344042827554,
        "ANOL": 0.0005402609075876606,
        "H2O2": 7331866956.266747,
        "PAN": 69086045.17539033,
        "TOL": 0.04651324538549759,
        "N2O5": 68680.79886887764,
        "XYL": 0.03406547390812569,
        "CH4": 9184494856048.287,
        "CRO": 0.00457110077350483,
        "API": 0.0005402609075876606,
        "LIM": 0.0005402609075876606,
        "HNO4": 36264448.83092496,
        "TO2": 0.0026002547808804156,
        "C2H6": 3455116626.404724,
        "XPAR": 252657.09694052048,
        "ETHOOH": 3526576885.2025046,
        "HONO": 167707.14734599978,
        "CH3OOH": 7164695524.134667,
        "C2H4": 884098134.2221612,
        "CH3OH": 14043006.68202382,
        "CRES": 0.029690140135182133,
        "O3P": 15670.554731691816,
        "HNO3": 367532757.85080326,
        "CO": 434186019086.59924,
        "ISOPN": 0.0005402609075876606,
        "PAR": 20457800552.907276,
        "OPEN": 0.003633820982665567,
        "ISOPP": 0.0005402609075876606,
        "ISOPO2": 0.0005402609075876606,
        "OLET": 222744013.99590564,
        "ISOP": 0.0005402609075876606,
        "HCHO": 1554056535.7512794,
        "XO2": 3927426.190717308,
        "AONE": 138867822.9749797,
        "OLEI": 42441090.46456618,
        "MGLY": 1230953.7098337566,
        "ETHP": 11504806.346635204,
        "NAP": 265.098892085952,
        "ALD2": 1189860731.5401313,
        "CH3O2": 36883543.35594019,
        "ISOPRD": 0.0023661921006950634,
        "ROOH": 223585603.21664065,
        "ANO2": 16702.32271785899,
        "RO2": 2675215.13737437,
        "ONIT": 1275687.2140389304,
        "NO3": 944.4484697359901,
        "NO": 66316499.443752676,
        "NO2": 11425137.757762901,
        "OH": 1767684.666015048,
        "O3": 163570739261.9892,
        "HO2": 138576257.19121563,
        "C2O3": 4626199.438994764
      },
      "parameter_overrides": {
        "H2O": 348292655349760.0,
        "M": 5.402608162995962e+18,
        "CBMZRateConstants.T": 213.1254425048828,
        "CBMZRateConstants.j_o31d": 5.1105926104355603e-05,
        "CBMZRateConstants.j_o33p": 0.000720627314876765,
        "CBMZRateConstants.j_no2": 0.01589580997824669,
        "CBMZRateConstants.j_no3o": 0.3092559576034546,
        "CBMZRateConstants.j_hno2": 0.0035564873833209276,
        "CBMZRateConstants.j_hno3": 1.3515866612578975e-06,
        "CBMZRateConstants.j_hno4": 8.961714229371864e-06,
        "CBMZRateConstants.j_h2o2": 1.5117954717425164e-05,
        "CBMZRateConstants.j_ch2or": 5.850818342878483e-05,
        "CBMZRateConstants.j_ch2om": 9.562480408931151e-05,
        "CBMZRateConstants.j_n2o5": 0.0,
        "HCl": 692073807.2491941,
        "NH3": 0.011926014060986851
      },
      "assertions": [
        {
          "variable": "H2SO4",
          "time": 10.0,
          "expected": 1818683.3103946699
        },
        {
          "variable": "HCOOH",
          "time": 10.0,
          "expected": 270369164.2444369
        },
        {
          "variable": "RCOOH",
          "time": 10.0,
          "expected": 405388829.32519
        },
        {
          "variable": "ARO1",
          "time": 10.0,
          "expected": 0.0026366973274753445
        },
        {
          "variable": "ARO2",
          "time": 10.0,
          "expected": 0.006345998215097212
        },
        {
          "variable": "ALK1",
          "time": 10.0,
          "expected": 3206066.635389878
        },
        {
          "variable": "OLE1",
          "time": 10.0,
          "expected": 4208550.019141333
        },
        {
          "variable": "API1",
          "time": 10.0,
          "expected": 0.003272823370105329
        },
        {
          "variable": "API2",
          "time": 10.0,
          "expected": 0.024140610872924816
        },
        {
          "variable": "LIM1",
          "time": 10.0,
          "expected": 0.016687257837511755
        },
        {
          "variable": "LIM2",
          "time": 10.0,
          "expected": 0.02413992909098151
        },
        {
          "variable": "SO2",
          "time": 10.0,
          "expected": 533725290.2827525
        },
        {
          "variable": "O1D",
          "time": 10.0,
          "expected": 0.046643654258962504
        },
        {
          "variable": "ANOL",
          "time": 10.0,
          "expected": 0.0005402387081465319
        },
        {
          "variable": "H2O2",
          "time": 10.0,
          "expected": 7331524625.938996
        },
        {
          "variable": "PAN",
          "time": 10.0,
          "expected": 69093609.35604012
        },
        {
          "variable": "TOL",
          "time": 10.0,
          "expected": 0.04650542135377033
        },
        {
          "variable": "N2O5",
          "time": 10.0,
          "expected": 68680.47097187236
        },
        {
          "variable": "XYL",
          "time": 10.0,
          "expected": 0.03404783192530346
        },
        {
          "variable": "CH4",
          "time": 10.0,
          "expected": 9184494756510.133
        },
        {
          "variable": "CRO",
          "time": 10.0,
          "expected": 0.004572401123883118
        },
        {
          "variable": "API",
          "time": 10.0,
          "expected": 2.030472768747844e-12
        },
        {
          "variable": "LIM",
          "time": 10.0,
          "expected": 1.1604754185789246e-12
        },
        {
          "variable": "HNO4",
          "time": 10.0,
          "expected": 36277741.26969551
        },
        {
          "variable": "TO2",
          "time": 10.0,
          "expected": 0.0026004863299241973
        },
        {
          "variable": "C2H6",
          "time": 10.0,
          "expected": 3455113374.218433
        },
        {
          "variable": "XPAR",
          "time": 10.0,
          "expected": 252504.16885611851
        },
        {
          "variable": "ETHOOH",
          "time": 10.0,
          "expected": 3525917323.899498
        },
        {
          "variable": "HONO",
          "time": 10.0,
          "expected": 167698.00239630538
        },
        {
          "variable": "CH3OOH",
          "time": 10.0,
          "expected": 7163535970.333477
        },
        {
          "variable": "C2H4",
          "time": 10.0,
          "expected": 883976363.1724406
        },
        {
          "variable": "CH3OH",
          "time": 10.0,
          "expected": 14059485.4047096
        },
        {
          "variable": "CRES",
          "time": 10.0,
          "expected": 0.02967043849909188
        },
        {
          "variable": "O3P",
          "time": 10.0,
          "expected": 15656.476516522936
        },
        {
          "variable": "HNO3",
          "time": 10.0,
          "expected": 367527340.84904927
        },
        {
          "variable": "CO",
          "time": 10.0,
          "expected": 434187525475.31866
        },
        {
          "variable": "ISOPN",
          "time": 10.0,
          "expected": 0.0004839325092864457
        },
        {
          "variable": "PAR",
          "time": 10.0,
          "expected": 20456990842.79916
        },
        {
          "variable": "OPEN",
          "time": 10.0,
          "expected": 0.0036323703263971955
        },
        {
          "variable": "ISOPP",
          "time": 10.0,
          "expected": 0.00048553261973597353
        },
        {
          "variable": "ISOPO2",
          "time": 10.0,
          "expected": 0.0004845863763890671
        },
        {
          "variable": "OLET",
          "time": 10.0,
          "expected": 222528613.97143468
        },
        {
          "variable": "ISOP",
          "time": 10.0,
          "expected": 0.0005385702068955395
        },
        {
          "variable": "HCHO",
          "time": 10.0,
          "expected": 1553224112.660564
        },
        {
          "variable": "XO2",
          "time": 10.0,
          "expected": 3924975.510609659
        },
        {
          "variable": "AONE",
          "time": 10.0,
          "expected": 138924949.0925588
        },
        {
          "variable": "OLEI",
          "time": 10.0,
          "expected": 42359349.67824195
        },
        {
          "variable": "MGLY",
          "time": 10.0,
          "expected": 1231641.0132727618
        },
        {
          "variable": "ETHP",
          "time": 10.0,
          "expected": 11505332.971973268
        },
        {
          "variable": "NAP",
          "time": 10.0,
          "expected": 265.36024775785586
        },
        {
          "variable": "ALD2",
          "time": 10.0,
          "expected": 1190420492.5449119
        },
        {
          "variable": "CH3O2",
          "time": 10.0,
          "expected": 36889251.32446116
        },
        {
          "variable": "ISOPRD",
          "time": 10.0,
          "expected": 0.0023674958411052296
        },
        {
          "variable": "ROOH",
          "time": 10.0,
          "expected": 223805667.16554093
        },
        {
          "variable": "ANO2",
          "time": 10.0,
          "expected": 16678.775553635227
        },
        {
          "variable": "RO2",
          "time": 10.0,
          "expected": 2675785.0593020236
        },
        {
          "variable": "ONIT",
          "time": 10.0,
          "expected": 1276802.3085986993
        },
        {
          "variable": "NO3",
          "time": 10.0,
          "expected": 946.0241067582643
        },
        {
          "variable": "NO",
          "time": 10.0,
          "expected": 66300645.42208722
        },
        {
          "variable": "NO2",
          "time": 10.0,
          "expected": 11424445.030754847
        },
        {
          "variable": "OH",
          "time": 10.0,
          "expected": 1768331.4021068292
        },
        {
          "variable": "O3",
          "time": 10.0,
          "expected": 163572038464.7164
        },
        {
          "variable": "HO2",
          "time": 10.0,
          "expected": 138557353.0139571
        },
        {
          "variable": "C2O3",
          "time": 10.0,
          "expected": 4629330.090678994
        },
        {
          "variable": "H2SO4",
          "time": 60.0,
          "expected": 1855161.3931821208
        },
        {
          "variable": "HCOOH",
          "time": 60.0,
          "expected": 270369721.8237532
        },
        {
          "variable": "RCOOH",
          "time": 60.0,
          "expected": 406027307.1757354
        },
        {
          "variable": "ARO1",
          "time": 60.0,
          "expected": 0.002645846212303372
        },
        {
          "variable": "ARO2",
          "time": 60.0,
          "expected": 0.006371333588601488
        },
        {
          "variable": "ALK1",
          "time": 60.0,
          "expected": 3223645.069721949
        },
        {
          "variable": "OLE1",
          "time": 60.0,
          "expected": 4220392.551896324
        },
        {
          "variable": "API1",
          "time": 60.0,
          "expected": 0.0032728233701499933
        },
        {
          "variable": "API2",
          "time": 60.0,
          "expected": 0.02414061087331046
        },
        {
          "variable": "LIM1",
          "time": 60.0,
          "expected": 0.016687257837662638
        },
        {
          "variable": "LIM2",
          "time": 60.0,
          "expected": 0.0241399290912018
        },
        {
          "variable": "SO2",
          "time": 60.0,
          "expected": 533688812.1999668
        },
        {
          "variable": "O1D",
          "time": 60.0,
          "expected": 0.046645506578755457
        },
        {
          "variable": "ANOL",
          "time": 60.0,
          "expected": 0.0005401277178397504
        },
        {
          "variable": "H2O2",
          "time": 60.0,
          "expected": 7329809806.040977
        },
        {
          "variable": "PAN",
          "time": 60.0,
          "expected": 69131494.44317773
        },
        {
          "variable": "TOL",
          "time": 60.0,
          "expected": 0.046466318543035616
        },
        {
          "variable": "N2O5",
          "time": 60.0,
          "expected": 68678.83171898297
        },
        {
          "variable": "XYL",
          "time": 60.0,
          "expected": 0.03395975358783348
        },
        {
          "variable": "CH4",
          "time": 60.0,
          "expected": 9184494258759.172
        },
        {
          "variable": "CRO",
          "time": 60.0,
          "expected": 0.004578800697196232
        },
        {
          "variable": "API",
          "time": 60.0,
          "expected": 1.51900552383127e-54
        },
        {
          "variable": "LIM",
          "time": 60.0,
          "expected": 5.2937412816248555e-56
        },
        {
          "variable": "HNO4",
          "time": 60.0,
          "expected": 36344076.52295678
        },
        {
          "variable": "TO2",
          "time": 60.0,
          "expected": 0.002601601110982275
        },
        {
          "variable": "C2H6",
          "time": 60.0,
          "expected": 3455097111.874
        },
        {
          "variable": "XPAR",
          "time": 60.0,
          "expected": 251383.1028166289
        },
        {
          "variable": "ETHOOH",
          "time": 60.0,
          "expected": 3522621610.137013
        },
        {
          "variable": "HONO",
          "time": 60.0,
          "expected": 167639.07745526527
        },
        {
          "variable": "CH3OOH",
          "time": 60.0,
          "expected": 7157742800.469715
        },
        {
          "variable": "C2H4",
          "time": 60.0,
          "expected": 883367722.2857859
        },
        {
          "variable": "CH3OH",
          "time": 60.0,
          "expected": 14141950.34319418
        },
        {
          "variable": "CRES",
          "time": 60.0,
          "expected": 0.029572129115796795
        },
        {
          "variable": "O3P",
          "time": 60.0,
          "expected": 15657.08263331705
        },
        {
          "variable": "HNO3",
          "time": 60.0,
          "expected": 367500253.47732645
        },
        {
          "variable": "CO",
          "time": 60.0,
          "expected": 434195036231.9952
        },
        {
          "variable": "ISOPN",
          "time": 60.0,
          "expected": 0.0002791189135018497
        },
        {
          "variable": "PAR",
          "time": 60.0,
          "expected": 20452949109.137634
        },
        {
          "variable": "OPEN",
          "time": 60.0,
          "expected": 0.003625152040505526
        },
        {
          "variable": "ISOPP",
          "time": 60.0,
          "expected": 0.00028647515887824846
        },
        {
          "variable": "ISOPO2",
          "time": 60.0,
          "expected": 0.00028215451976092344
        },
        {
          "variable": "OLET",
          "time": 60.0,
          "expected": 221454668.8754937
        },
        {
          "variable": "ISOP",
          "time": 60.0,
          "expected": 0.0005301952288957718
        },
        {
          "variable": "HCHO",
          "time": 60.0,
          "expected": 1549077157.1241455
        },
        {
          "variable": "XO2",
          "time": 60.0,
          "expected": 3912535.881914371
        },
        {
          "variable": "AONE",
          "time": 60.0,
          "expected": 139210445.19635126
        },
        {
          "variable": "OLEI",
          "time": 60.0,
          "expected": 41952978.25012092
        },
        {
          "variable": "MGLY",
          "time": 60.0,
          "expected": 1235105.7806547272
        },
        {
          "variable": "ETHP",
          "time": 60.0,
          "expected": 11507701.953135418
        },
        {
          "variable": "NAP",
          "time": 60.0,
          "expected": 266.6515941503608
        },
        {
          "variable": "ALD2",
          "time": 60.0,
          "expected": 1193206964.9964695
        },
        {
          "variable": "CH3O2",
          "time": 60.0,
          "expected": 36917278.81959669
        },
        {
          "variable": "ISOPRD",
          "time": 60.0,
          "expected": 0.002370334977621067
        },
        {
          "variable": "ROOH",
          "time": 60.0,
          "expected": 224905317.79469457
        },
        {
          "variable": "ANO2",
          "time": 60.0,
          "expected": 16561.587590902163
        },
        {
          "variable": "RO2",
          "time": 60.0,
          "expected": 2678489.367370679
        },
        {
          "variable": "ONIT",
          "time": 60.0,
          "expected": 1282377.1362272785
        },
        {
          "variable": "NO3",
          "time": 60.0,
          "expected": 945.9776880873075
        },
        {
          "variable": "NO",
          "time": 60.0,
          "expected": 66225485.51373011
        },
        {
          "variable": "NO2",
          "time": 60.0,
          "expected": 11416958.100255297
        },
        {
          "variable": "OH",
          "time": 60.0,
          "expected": 1768136.8922411348
        },
        {
          "variable": "O3",
          "time": 60.0,
          "expected": 163578534262.03827
        },
        {
          "variable": "HO2",
          "time": 60.0,
          "expected": 138456255.54700217
        },
        {
          "variable": "C2O3",
          "time": 60.0,
          "expected": 4644730.261500271
        }
      ]
    },
    {
      "id": "scm_surface_night_trajectory",
      "description": "Surface at midnight, step 1080 level 1 (T = 304.77 K, M = 2.3673e19 molec/cm3, every photolysis frequency exactly zero because photolysis_driver is not called at this step). The night chemistry is a different mechanism in practice -- NO3/N2O5 rather than OH -- and it is the regime in which a photolysis reaction wired to the wrong species would show up as motion where there should be none.\n\nReference: the CONTINUOUS mechanism, not WRF's own step. Ten of CBM-Z's rate coefficients are state-dependent (the lumped peroxy-peroxy reactions {127:107}..{136:116} read the ten peroxy concentrations), and WRF calls Update_RCONST ONCE per chemistry step, so over its 60 s step those ten are FROZEN at the input state -- while this reaction system, whose coupling edges drive them from its own species, updates them continuously. The two are different trajectories of the same network. Verified rather than assumed: integrating this document's mass action with the peroxy coefficients held at their t = 0 values reproduces WRF's dumped var_out to 4.9e-9, and with them live it reproduces this document's own answer -- so the gap is the operator split, not a transcription error.\n\nSo kernels/cbmz_driver gained an ESM_NSUB loop that splits the step into nsub equal sub-steps and refreshes RCONST before each, converging the Fortran to the continuous limit that this document means; nsub = 1 reproduces the previous one-shot reference bit for bit. Convergence is clean and first order -- each factor of ten in nsub cuts the change by ten -- and the reference used here is nsub = 10000 at RTOL 1e-9, ATOL 1e-3 molec/cm3 (WRF itself runs KPP at RTOL 1e-3, ATOL 1.0, at which the trace species are not resolved at all). Richardson on the last refinement puts that reference within about 1e-7 of the limit.\n\nTolerance: rel 1e-5 with an absolute floor of 1e-3 molec/cm3, the reference integrator's own ATOL. rel 1e-5 is the solver-to-solver agreement expected between the KPP Rosenbrock and the binding's integrator; the rate coefficients underneath are already pinned to 1e-9 by the CBMZRateConstants tests. 42 of the 64 integrated species exceed 100 molec/cm3 at this state and are therefore pinned at 1e-5 RELATIVE; those are the measurements this test makes. Measured: over the 42 integrated species above 100 molec/cm3 the largest relative residual is 3.4e-07 (XPAR at t = 10 s), consistent with the reference's own remaining distance to the continuous limit; the trace species below one molecule per cm3 differ by many orders of magnitude relatively and are covered by the absolute floor. WRF's own one-shot step (nsub = 1) differs from this converged reference by 7.9e-05 at 10 s (XPAR) and 5.2e-04 at 60 s (XPAR), which is the size of the frozen-coefficient lag (WRF's peroxy coefficients held at the step's input state) at this state.\n\nTHE REMAINING 44 ASSERTIONS ARE NULL TESTS, and the absolute floor is not this document's accuracy. They are ANOL, API, API1, API2, ARO1, ARO2, CRES, CRO, ISOP, ISOPN, ISOPO2, ISOPP, ISOPRD, LIM, LIM1, LIM2, O1D, O3P, OPEN, TO2, TOL, XYL -- every one of them BELOW ONE MOLECULE PER CUBIC CENTIMETRE, because this idealized column's initial profile carries no aromatics, isoprene or terpenes and nothing in the mechanism makes them: API and LIM are decaying exponentials with no source and reach 1e-94 and 1e-193 here. Such a number is not inaccurate, it is ABSENT, and no integrator has relative accuracy on it. Asserting it at the reference integrator's own ATOL therefore measures nothing about the species -- but it is still worth asserting, because a spurious source term, a sign error or a mis-wired stoichiometry would move any of them far above 1e-3 molec/cm3 and fail. Read abs 1e-3 as the floor below which this column has no chemistry, never as the accuracy of the 42 species above it.\n\nHCl and NH3 are not asserted: they are reservoir species here (see their declarations), and the Rust runner materializes neither a state nor an observed for a constant species, so an assertion on one errors rather than reading the parameter (EarthSciAST #472, which also covers the constraint_equations route this document would otherwise have taken). What they would assert -- that the gas mechanism leaves them exactly where it found them -- is structural in this document rather than numerical.\n\nState: data/eqwefic/dumps/chem170_wrf/esm_dump_cbmz_kpp_1080.json level k = 1; reference chem170_scm/replay/kptn_1080_{10,60}_10000.json. The run is described in data/eqwefic/notes/chem170_scm_reference_run.md.",
      "time_span": {
        "start": 0,
        "end": 60.0
      },
      "tolerance": {
        "rel": 1e-05,
        "abs": 0.001
      },
      "initial_conditions": {
        "H2SO4": 936988.0799003674,
        "HCOOH": 585342859.4948878,
        "RCOOH": 1757656971.4712565,
        "ARO1": 0.025202729835157964,
        "ARO2": 0.06560453268211414,
        "ALK1": 78632340.77567872,
        "OLE1": 26879965.405289248,
        "API1": 0.058518816509900214,
        "API2": 0.4873120499890077,
        "LIM1": 0.3341692526559263,
        "LIM2": 0.48730880159438505,
        "SO2": 1150714307.501945,
        "O1D": 0.0,
        "ANOL": 0.002367300948723647,
        "H2O2": 30032058791.35429,
        "PAN": 6080373.379778968,
        "TOL": 0.1304813648133024,
        "N2O5": 196418.49869104094,
        "XYL": 0.02161075983220233,
        "CH4": 39994399673368.41,
        "CRO": 0.002367300948723647,
        "API": 0.002367300948723647,
        "LIM": 0.002367300948723647,
        "HNO4": 11037.363994896636,
        "TO2": 0.0024177688698090835,
        "C2H6": 14792375630.277622,
        "XPAR": 1273.7479049599551,
        "ETHOOH": 6282662582.688564,
        "HONO": 331383.130666366,
        "CH3OOH": 30501193057.848385,
        "C2H4": 1856940543.1426015,
        "CH3OH": 2515566082.104675,
        "CRES": 0.002367300948723647,
        "O3P": 0.0,
        "HNO3": 790499706.5482893,
        "CO": 1873317203564.4214,
        "ISOPN": 0.002367300948723647,
        "PAR": 76795462459.57317,
        "OPEN": 0.014843913946484943,
        "ISOPP": 0.002367300948723647,
        "ISOPO2": 0.002367300948723647,
        "OLET": 104183499.00741659,
        "ISOP": 0.002367300948723647,
        "HCHO": 11670244356.51484,
        "XO2": 678757.3918590436,
        "AONE": 2716069762.6113443,
        "OLEI": 109.05196656246814,
        "MGLY": 28235871.374624837,
        "ETHP": 1785325.769123058,
        "NAP": 178738.73963360942,
        "ALD2": 4864737753.296712,
        "CH3O2": 37738016.07647786,
        "ISOPRD": 0.034952089494294035,
        "ROOH": 1256989427.6944225,
        "ANO2": 17318.429725484893,
        "RO2": 424510.262457848,
        "ONIT": 51130332.99581393,
        "NO3": 45822946.77761542,
        "NO": 1047.1971011966268,
        "NO2": 339613853.6423892,
        "OH": 3792.47566260538,
        "O3": 450435434307.3917,
        "HO2": 4580499.170600212,
        "C2O3": 2217212.1541062975
      },
      "parameter_overrides": {
        "H2O": 5.904958807930307e+17,
        "M": 2.36730087135521e+19,
        "CBMZRateConstants.T": 304.7676696777344,
        "CBMZRateConstants.j_o31d": 0.0,
        "CBMZRateConstants.j_o33p": 0.0,
        "CBMZRateConstants.j_no2": 0.0,
        "CBMZRateConstants.j_no3o": 0.0,
        "CBMZRateConstants.j_hno2": 0.0,
        "CBMZRateConstants.j_hno3": 0.0,
        "CBMZRateConstants.j_hno4": 0.0,
        "CBMZRateConstants.j_h2o2": 0.0,
        "CBMZRateConstants.j_ch2or": 0.0,
        "CBMZRateConstants.j_ch2om": 0.0,
        "CBMZRateConstants.j_n2o5": 0.0,
        "HCl": 3848321169.919787,
        "NH3": 24882152.505644355
      },
      "assertions": [
        {
          "variable": "H2SO4",
          "time": 10.0,
          "expected": 937025.5042061781
        },
        {
          "variable": "HCOOH",
          "time": 10.0,
          "expected": 585353369.5483611
        },
        {
          "variable": "RCOOH",
          "time": 10.0,
          "expected": 1757657940.827597
        },
        {
          "variable": "ARO1",
          "time": 10.0,
          "expected": 0.025203658116654978
        },
        {
          "variable": "ARO2",
          "time": 10.0,
          "expected": 0.06560710330781244
        },
        {
          "variable": "ALK1",
          "time": 10.0,
          "expected": 78632369.08417837
        },
        {
          "variable": "OLE1",
          "time": 10.0,
          "expected": 26880013.522966713
        },
        {
          "variable": "API1",
          "time": 10.0,
          "expected": 0.058570897127688426
        },
        {
          "variable": "API2",
          "time": 10.0,
          "expected": 0.4877618371393805
        },
        {
          "variable": "LIM1",
          "time": 10.0,
          "expected": 0.33447700174147116
        },
        {
          "variable": "LIM2",
          "time": 10.0,
          "expected": 0.4877585887308082
        },
        {
          "variable": "SO2",
          "time": 10.0,
          "expected": 1150714270.0773807
        },
        {
          "variable": "O1D",
          "time": 10.0,
          "expected": 0.0
        },
        {
          "variable": "ANOL",
          "time": 10.0,
          "expected": 0.0023673006580591247
        },
        {
          "variable": "H2O2",
          "time": 10.0,
          "expected": 30032058050.96781
        },
        {
          "variable": "PAN",
          "time": 10.0,
          "expected": 6080584.94976397
        },
        {
          "variable": "TOL",
          "time": 10.0,
          "expected": 0.13048133492280226
        },
        {
          "variable": "N2O5",
          "time": 10.0,
          "expected": 196549.81651147123
        },
        {
          "variable": "XYL",
          "time": 10.0,
          "expected": 0.02161073944610534
        },
        {
          "variable": "CH4",
          "time": 10.0,
          "expected": 39994399662743.41
        },
        {
          "variable": "CRO",
          "time": 10.0,
          "expected": 0.0022805769675800203
        },
        {
          "variable": "API",
          "time": 10.0,
          "expected": 5.675768115759724e-15
        },
        {
          "variable": "LIM",
          "time": 10.0,
          "expected": 3.22415426126053e-27
        },
        {
          "variable": "HNO4",
          "time": 10.0,
          "expected": 11043.209463106092
        },
        {
          "variable": "TO2",
          "time": 10.0,
          "expected": 0.0024178017508672276
        },
        {
          "variable": "C2H6",
          "time": 10.0,
          "expected": 14792375592.893595
        },
        {
          "variable": "XPAR",
          "time": 10.0,
          "expected": 1272.9829411970377
        },
        {
          "variable": "ETHOOH",
          "time": 10.0,
          "expected": 6282661447.1023855
        },
        {
          "variable": "HONO",
          "time": 10.0,
          "expected": 331390.84551570436
        },
        {
          "variable": "CH3OOH",
          "time": 10.0,
          "expected": 30501193650.541203
        },
        {
          "variable": "C2H4",
          "time": 10.0,
          "expected": 1856922028.6098258
        },
        {
          "variable": "CH3OH",
          "time": 10.0,
          "expected": 2515570298.9925375
        },
        {
          "variable": "CRES",
          "time": 10.0,
          "expected": 0.002343553742330168
        },
        {
          "variable": "O3P",
          "time": 10.0,
          "expected": 0.0
        },
        {
          "variable": "HNO3",
          "time": 10.0,
          "expected": 790516376.052465
        },
        {
          "variable": "CO",
          "time": 10.0,
          "expected": 1873317200616.8135
        },
        {
          "variable": "ISOPN",
          "time": 10.0,
          "expected": 0.002365242705889451
        },
        {
          "variable": "PAR",
          "time": 10.0,
          "expected": 76795450323.82628
        },
        {
          "variable": "OPEN",
          "time": 10.0,
          "expected": 0.014843198408191717
        },
        {
          "variable": "ISOPP",
          "time": 10.0,
          "expected": 0.002364498932415608
        },
        {
          "variable": "ISOPO2",
          "time": 10.0,
          "expected": 0.0023645118654269433
        },
        {
          "variable": "OLET",
          "time": 10.0,
          "expected": 104177484.54375201
        },
        {
          "variable": "ISOP",
          "time": 10.0,
          "expected": 0.0023663657100080567
        },
        {
          "variable": "HCHO",
          "time": 10.0,
          "expected": 11670288288.67708
        },
        {
          "variable": "XO2",
          "time": 10.0,
          "expected": 678546.791169514
        },
        {
          "variable": "AONE",
          "time": 10.0,
          "expected": 2716071225.1542625
        },
        {
          "variable": "OLEI",
          "time": 10.0,
          "expected": 108.80622643505757
        },
        {
          "variable": "MGLY",
          "time": 10.0,
          "expected": 28236100.45132943
        },
        {
          "variable": "ETHP",
          "time": 10.0,
          "expected": 1784214.7925152718
        },
        {
          "variable": "NAP",
          "time": 10.0,
          "expected": 178781.82296411492
        },
        {
          "variable": "ALD2",
          "time": 10.0,
          "expected": 4864735486.547601
        },
        {
          "variable": "CH3O2",
          "time": 10.0,
          "expected": 37723066.1627359
        },
        {
          "variable": "ISOPRD",
          "time": 10.0,
          "expected": 0.034952539434726
        },
        {
          "variable": "ROOH",
          "time": 10.0,
          "expected": 1256989320.6978552
        },
        {
          "variable": "ANO2",
          "time": 10.0,
          "expected": 17313.904940797434
        },
        {
          "variable": "RO2",
          "time": 10.0,
          "expected": 424604.3453036214
        },
        {
          "variable": "ONIT",
          "time": 10.0,
          "expected": 51130627.59599018
        },
        {
          "variable": "NO3",
          "time": 10.0,
          "expected": 45835212.94937796
        },
        {
          "variable": "NO",
          "time": 10.0,
          "expected": 1047.3683421989992
        },
        {
          "variable": "NO2",
          "time": 10.0,
          "expected": 339584092.3457577
        },
        {
          "variable": "OH",
          "time": 10.0,
          "expected": 3792.3726854210263
        },
        {
          "variable": "O3",
          "time": 10.0,
          "expected": 450435306914.7162
        },
        {
          "variable": "HO2",
          "time": 10.0,
          "expected": 4580295.0894145025
        },
        {
          "variable": "C2O3",
          "time": 10.0,
          "expected": 2217133.8534726445
        },
        {
          "variable": "H2SO4",
          "time": 60.0,
          "expected": 937212.6161981071
        },
        {
          "variable": "HCOOH",
          "time": 60.0,
          "expected": 585405917.3536155
        },
        {
          "variable": "RCOOH",
          "time": 60.0,
          "expected": 1757662786.6837034
        },
        {
          "variable": "ARO1",
          "time": 60.0,
          "expected": 0.025208165523109286
        },
        {
          "variable": "ARO2",
          "time": 60.0,
          "expected": 0.06561958535651902
        },
        {
          "variable": "ALK1",
          "time": 60.0,
          "expected": 78632510.6194367
        },
        {
          "variable": "OLE1",
          "time": 60.0,
          "expected": 26880254.08658014
        },
        {
          "variable": "API1",
          "time": 60.0,
          "expected": 0.058570897127689564
        },
        {
          "variable": "API2",
          "time": 60.0,
          "expected": 0.48776183713938814
        },
        {
          "variable": "LIM1",
          "time": 60.0,
          "expected": 0.3344770017414777
        },
        {
          "variable": "LIM2",
          "time": 60.0,
          "expected": 0.48775858873081196
        },
        {
          "variable": "SO2",
          "time": 60.0,
          "expected": 1150714082.965634
        },
        {
          "variable": "O1D",
          "time": 60.0,
          "expected": 0.0
        },
        {
          "variable": "ANOL",
          "time": 60.0,
          "expected": 0.0023672992048143562
        },
        {
          "variable": "H2O2",
          "time": 60.0,
          "expected": 30032054347.931957
        },
        {
          "variable": "PAN",
          "time": 60.0,
          "expected": 6081505.66079482
        },
        {
          "variable": "TOL",
          "time": 60.0,
          "expected": 0.13048118547789642
        },
        {
          "variable": "N2O5",
          "time": 60.0,
          "expected": 196785.5347599344
        },
        {
          "variable": "XYL",
          "time": 60.0,
          "expected": 0.02161063752109236
        },
        {
          "variable": "CH4",
          "time": 60.0,
          "expected": 39994399609455.43
        },
        {
          "variable": "CRO",
          "time": 60.0,
          "expected": 0.0019007088225503196
        },
        {
          "variable": "API",
          "time": 60.0,
          "expected": 4.496995251668624e-73
        },
        {
          "variable": "LIM",
          "time": 60.0,
          "expected": 1.5107721969687e-146
        },
        {
          "variable": "HNO4",
          "time": 60.0,
          "expected": 11037.409792507535
        },
        {
          "variable": "TO2",
          "time": 60.0,
          "expected": 0.002417966146985807
        },
        {
          "variable": "C2H6",
          "time": 60.0,
          "expected": 14792375405.082947
        },
        {
          "variable": "XPAR",
          "time": 60.0,
          "expected": 1272.9710741075398
        },
        {
          "variable": "ETHOOH",
          "time": 60.0,
          "expected": 6282655763.546086
        },
        {
          "variable": "HONO",
          "time": 60.0,
          "expected": 331429.40451639425
        },
        {
          "variable": "CH3OOH",
          "time": 60.0,
          "expected": 30501196556.48585
        },
        {
          "variable": "C2H4",
          "time": 60.0,
          "expected": 1856829458.9368052
        },
        {
          "variable": "CH3OH",
          "time": 60.0,
          "expected": 2515591345.628832
        },
        {
          "variable": "CRES",
          "time": 60.0,
          "expected": 0.002228253619791312
        },
        {
          "variable": "O3P",
          "time": 60.0,
          "expected": 0.0
        },
        {
          "variable": "HNO3",
          "time": 60.0,
          "expected": 790599793.0311692
        },
        {
          "variable": "CO",
          "time": 60.0,
          "expected": 1873317185887.8154
        },
        {
          "variable": "ISOPN",
          "time": 60.0,
          "expected": 0.0023549942137112093
        },
        {
          "variable": "PAR",
          "time": 60.0,
          "expected": 76795389649.83867
        },
        {
          "variable": "OPEN",
          "time": 60.0,
          "expected": 0.014839621079323927
        },
        {
          "variable": "ISOPP",
          "time": 60.0,
          "expected": 0.0023505461619106574
        },
        {
          "variable": "ISOPO2",
          "time": 60.0,
          "expected": 0.0023506235838523285
        },
        {
          "variable": "OLET",
          "time": 60.0,
          "expected": 104147415.31442346
        },
        {
          "variable": "ISOP",
          "time": 60.0,
          "expected": 0.0023616920290427754
        },
        {
          "variable": "HCHO",
          "time": 60.0,
          "expected": 11670507820.90534
        },
        {
          "variable": "XO2",
          "time": 60.0,
          "expected": 677500.3097088282
        },
        {
          "variable": "AONE",
          "time": 60.0,
          "expected": 2716078538.3585954
        },
        {
          "variable": "OLEI",
          "time": 60.0,
          "expected": 107.58531087126259
        },
        {
          "variable": "MGLY",
          "time": 60.0,
          "expected": 28237245.470483012
        },
        {
          "variable": "ETHP",
          "time": 60.0,
          "expected": 1778680.7468115434
        },
        {
          "variable": "NAP",
          "time": 60.0,
          "expected": 178996.2090715529
        },
        {
          "variable": "ALD2",
          "time": 60.0,
          "expected": 4864724113.434906
        },
        {
          "variable": "CH3O2",
          "time": 60.0,
          "expected": 37648512.53924349
        },
        {
          "variable": "ISOPRD",
          "time": 60.0,
          "expected": 0.034954754925432756
        },
        {
          "variable": "ROOH",
          "time": 60.0,
          "expected": 1256988786.4016623
        },
        {
          "variable": "ANO2",
          "time": 60.0,
          "expected": 17291.405815252554
        },
        {
          "variable": "RO2",
          "time": 60.0,
          "expected": 425073.5063443169
        },
        {
          "variable": "ONIT",
          "time": 60.0,
          "expected": 51132102.10890371
        },
        {
          "variable": "NO3",
          "time": 60.0,
          "expected": 45896835.600995295
        },
        {
          "variable": "NO",
          "time": 60.0,
          "expected": 1048.2242893653154
        },
        {
          "variable": "NO2",
          "time": 60.0,
          "expected": 339435938.05362064
        },
        {
          "variable": "OH",
          "time": 60.0,
          "expected": 3792.0592782920126
        },
        {
          "variable": "O3",
          "time": 60.0,
          "expected": 450434670065.04736
        },
        {
          "variable": "HO2",
          "time": 60.0,
          "expected": 4579307.575726905
        },
        {
          "variable": "C2O3",
          "time": 60.0,
          "expected": 2216910.4388203532
        }
      ]
    },
    {
      "id": "rich_surface_terpenes_trajectory",
      "description": "The rich column's surface layer at its FIRST chemistry call (step 1, 06 LST, T = 306.17 K, M = 2.3565e19 molec/cm3, j(NO2) = 2.1e-4 /s), integrated 0.1 s and 1 s from the state WRF handed KPP. This is the one state at which the terpenes are present: API 1.2e10 and LIM 4.7e9 molec/cm3 (against the 2.4e-3 they sit at on the idealized column), so it is the only regime that exercises reactions {137:117}..{142:122}, and the aromatic and isoprene primaries (TOL 1.2e10, XYL 7.1e9, CRES 2.4e8, ISOP 4.7e10, ANOL 2.4e10) are at their initial values too. The terpenes' SOA-precursor products start at the 2.4e-3 floor and are made within the window: API1 8.8e7 and API2 7.6e8 by 0.1 s, 2.5e8 and 2.2e9 by 1 s.\n\nWhy 0.1 s and 1 s rather than 10 s and 60 s. As WRF writes the mechanism, alpha-pinene and limonene react with ozone on a sub-second timescale: over this window API falls from 1.2e10 to 7.8e9 at 0.1 s and 2.0e8 at 1 s (an e-folding time of about 0.24 s at O3 = 7.1e11 molec/cm3, 30 ppb) and LIM from 4.7e9 to 2.0e9 and 9.9e5 (about 0.12 s). By 10 s API is at 2.4e-8, so assertions at the usual 10 s and 60 s would test only the products, not the terpene reactions themselves. Those sub-second lifetimes are a WRF bug carried here unchanged: cbmz_mosaic.eqn swaps the NO3 and O3 rate expressions of both terpenes (see k_R138, k_R139, k_R141 and k_R142 in cbmz_rate_constants.esm); with the rates on their correct rows the ozone lifetimes would be about 4 h (API) and 2 h (LIM), and this regime would not need a sub-second window.\n\nWhich column this is. The reference is the RICH chem_opt = 170 column, dumps/chem170_rich -- a SECOND reference run, not a recapture of the first. Same Weisman-Klemp sounding, same Kansas location, same 1997-06-20 12 UTC + 48 h, same namelist and the same binary as the four idealized regimes above; the only difference is ESM_RICH_IC=1, which raises seven initial mixing ratios that WRF-Chem's idealized gas profile leaves at its 1e-11 to 1e-13 ppb floor: TOL 0.50, XYL 0.30, CSL 0.01, ISO 2.00, API 0.50, LIM 0.20 and C2H5OH 1.00 ppb (chem/chemics_init.F, CBMZ_MOSAIC_KPP case, WRF fork branch earthsciml-instrumented-chem170).\n\nReference and tolerance. As for the other regimes, the reference is the CONTINUOUS mechanism: the replay driver kernels/cbmz_driver integrating WRF's KPP code with the step split into nsub equal sub-steps and RCONST (including the ten state-dependent peroxy coefficients WRF otherwise freezes for the whole step) refreshed before each. Here nsub = 10000 at RTOL 1e-9, ATOL 1e-9 molec/cm3, which puts the reference about 5e-10 (0.1 s) and 2e-7 (1 s) from the continuous limit -- the 100000 used for this column's 10 s and 60 s regimes is not needed over a 1 s window. Every species is pinned at rel 1e-5. At 0.1 s four species are below 100 molec/cm3 (ALK1 94, ONIT 8.2, ISOPO2 0.03 and O1D 9.1e-5) and at 1 s two are (ISOPO2 1.4 and O1D 8.9e-5); all of them are genuinely small rather than absent -- they are being produced from zero or, for O1D, sit at photochemical steady state -- and still asserted relatively. The absolute floor of 1e-9 molec/cm3 is comparable to the relative tolerance only for O1D (rel 1e-5 of 8.9e-5 is 8.9e-10) and far below it for every other species. Measured: the largest relative residual over the species above 100 molec/cm3 is 6.4e-08 (LIM at t = 1.0 s).\n\nState: data/eqwefic/dumps/chem170_rich/esm_dump_cbmz_kpp_1.json level k = 1; reference chem170_rich/replay/kptn_1_<dt>_10000.json for dt = 0.1 and 1 s (the kptn_<step>_<dt>_<nsub> naming of that replay directory, ESM_DT = dt, ESM_NSUB = 10000); run script data/eqwefic/chem170_rich/run.sh.",
      "time_span": {
        "start": 0,
        "end": 1.0
      },
      "tolerance": {
        "rel": 1e-05,
        "abs": 1e-09
      },
      "initial_conditions": {
        "H2SO4": 1178234084.113183,
        "HCOOH": 1178233912.6575658,
        "RCOOH": 1413880712.3346407,
        "ARO1": 0.0023564680960358074,
        "ARO2": 0.0023564680960358074,
        "ALK1": 0.0023564680960358074,
        "OLE1": 0.0023564680960358074,
        "API1": 0.0023564680960358074,
        "API2": 0.0023564680960358074,
        "LIM1": 0.0023564680960358074,
        "LIM2": 0.0023564680960358074,
        "SO2": 2356468168.226366,
        "O1D": 0.0,
        "ANOL": 23564681682.263657,
        "H2O2": 32519259898.53689,
        "PAN": 275706740.19117206,
        "TOL": 11782340841.131828,
        "N2O5": 291761.36864263384,
        "XYL": 7069404504.679097,
        "CH4": 40059958080753.9,
        "CRO": 0.0023564680960358074,
        "API": 11782340841.131828,
        "LIM": 4712935650.630263,
        "HNO4": 3795479.8402734455,
        "TO2": 0.0023564680960358074,
        "C2H6": 15081396550.977728,
        "XPAR": 0.0023564680960358074,
        "ETHOOH": 18144802289.21764,
        "HONO": 0.23564680149480602,
        "CH3OOH": 36289604578.43528,
        "C2H4": 4359465836.88979,
        "CH3OH": 0.0023564680960358074,
        "CRES": 235646799.67707488,
        "O3P": 0.0,
        "HNO3": 1649527683.4673326,
        "CO": 1885174402903.1787,
        "ISOPN": 0.0023564680960358074,
        "PAR": 94209940061.98004,
        "OPEN": 0.0023564680960358074,
        "ISOPP": 0.0023564680960358074,
        "ISOPO2": 0.0023564680960358074,
        "OLET": 2299912847.146947,
        "ISOP": 47129363364.52731,
        "HCHO": 12041551557.799116,
        "XO2": 0.0023564680960358074,
        "AONE": 299271450.16361254,
        "OLEI": 1149956423.5734735,
        "MGLY": 0.23564680149480602,
        "ETHP": 0.0023564680960358074,
        "NAP": 0.0023564680960358074,
        "ALD2": 704583913.0316142,
        "CH3O2": 0.0023564680960358074,
        "ISOPRD": 0.0023564680960358074,
        "ROOH": 0.0023564680960358074,
        "ANO2": 0.0023564680960358074,
        "RO2": 0.0023564680960358074,
        "ONIT": 0.23564680149480602,
        "NO3": 2625852.3177837045,
        "NO": 127249279.5411232,
        "NO2": 381747817.19141746,
        "OH": 1308192.6276228107,
        "O3": 706940401088.692,
        "HO2": 1084422829.1115165,
        "C2O3": 0.0023564680960358074
      },
      "parameter_overrides": {
        "H2O": 5.357267327123456e+17,
        "M": 2.35646804299371e+19,
        "CBMZRateConstants.T": 306.1650695800781,
        "CBMZRateConstants.j_o31d": 1.0315505249991475e-07,
        "CBMZRateConstants.j_o33p": 9.906222658173647e-06,
        "CBMZRateConstants.j_no2": 0.000210850645089522,
        "CBMZRateConstants.j_no3o": 0.004483486991375685,
        "CBMZRateConstants.j_hno2": 4.64483855466824e-05,
        "CBMZRateConstants.j_hno3": 4.801096853412901e-09,
        "CBMZRateConstants.j_hno4": 2.8821148134738905e-08,
        "CBMZRateConstants.j_h2o2": 1.1240952346724953e-07,
        "CBMZRateConstants.j_ch2or": 3.2001688055061095e-07,
        "CBMZRateConstants.j_ch2om": 8.588341415816103e-07,
        "CBMZRateConstants.j_n2o5": 0.0,
        "HCl": 9425872672.905464,
        "NH3": 117823410.5545135
      },
      "assertions": [
        {
          "variable": "H2SO4",
          "time": 0.1,
          "expected": 1178234289.6211834
        },
        {
          "variable": "HCOOH",
          "time": 0.1,
          "expected": 1178234686.3701334
        },
        {
          "variable": "RCOOH",
          "time": 0.1,
          "expected": 1413905734.5949943
        },
        {
          "variable": "ARO1",
          "time": 0.1,
          "expected": 1074.9687363502894
        },
        {
          "variable": "ARO2",
          "time": 0.1,
          "expected": 2976.8323473235378
        },
        {
          "variable": "ALK1",
          "time": 0.1,
          "expected": 93.72537390357942
        },
        {
          "variable": "OLE1",
          "time": 0.1,
          "expected": 296.1635126799814
        },
        {
          "variable": "API1",
          "time": 0.1,
          "expected": 87990080.23076662
        },
        {
          "variable": "API2",
          "time": 0.1,
          "expected": 759914309.7151518
        },
        {
          "variable": "LIM1",
          "time": 0.1,
          "expected": 352888533.8428385
        },
        {
          "variable": "LIM2",
          "time": 0.1,
          "expected": 515760287.3344183
        },
        {
          "variable": "SO2",
          "time": 0.1,
          "expected": 2356467962.7183843
        },
        {
          "variable": "O1D",
          "time": 0.1,
          "expected": 9.064751411529393e-05
        },
        {
          "variable": "ANOL",
          "time": 0.1,
          "expected": 23564673846.23889
        },
        {
          "variable": "H2O2",
          "time": 0.1,
          "expected": 32519880849.38837
        },
        {
          "variable": "PAN",
          "time": 0.1,
          "expected": 275671894.40489477
        },
        {
          "variable": "TOL",
          "time": 0.1,
          "expected": 11782333591.92847
        },
        {
          "variable": "N2O5",
          "time": 0.1,
          "expected": 288568.81567333586
        },
        {
          "variable": "XYL",
          "time": 0.1,
          "expected": 7069386538.315266
        },
        {
          "variable": "CH4",
          "time": 0.1,
          "expected": 40059958051992.69
        },
        {
          "variable": "CRO",
          "time": 0.1,
          "expected": 1753.890461700447
        },
        {
          "variable": "API",
          "time": 0.1,
          "expected": 7782755019.82897
        },
        {
          "variable": "LIM",
          "time": 0.1,
          "expected": 1998367431.7860818
        },
        {
          "variable": "HNO4",
          "time": 0.1,
          "expected": 3768245.4664056194
        },
        {
          "variable": "TO2",
          "time": 0.1,
          "expected": 13883.457504098045
        },
        {
          "variable": "C2H6",
          "time": 0.1,
          "expected": 15081396334.884214
        },
        {
          "variable": "XPAR",
          "time": 0.1,
          "expected": 67893.75547607994
        },
        {
          "variable": "ETHOOH",
          "time": 0.1,
          "expected": 18144788589.335087
        },
        {
          "variable": "HONO",
          "time": 0.1,
          "expected": 111.17339357893502
        },
        {
          "variable": "CH3OOH",
          "time": 0.1,
          "expected": 36289577184.802956
        },
        {
          "variable": "C2H4",
          "time": 0.1,
          "expected": 4359461521.968978
        },
        {
          "variable": "CH3OH",
          "time": 0.1,
          "expected": 857.1775501353549
        },
        {
          "variable": "CRES",
          "time": 0.1,
          "expected": 235646220.22695485
        },
        {
          "variable": "O3P",
          "time": 0.1,
          "expected": 106.17441618606316
        },
        {
          "variable": "HNO3",
          "time": 0.1,
          "expected": 1649529698.2019286
        },
        {
          "variable": "CO",
          "time": 0.1,
          "expected": 1885174381272.071
        },
        {
          "variable": "ISOPN",
          "time": 0.1,
          "expected": 8628.799964455988
        },
        {
          "variable": "PAR",
          "time": 0.1,
          "expected": 94209948687.07597
        },
        {
          "variable": "OPEN",
          "time": 0.1,
          "expected": 297.38783325961674
        },
        {
          "variable": "ISOPP",
          "time": 0.1,
          "expected": 476648.1722719417
        },
        {
          "variable": "ISOPO2",
          "time": 0.1,
          "expected": 0.030428168937463352
        },
        {
          "variable": "OLET",
          "time": 0.1,
          "expected": 2299904434.9171076
        },
        {
          "variable": "ISOP",
          "time": 0.1,
          "expected": 47128822256.92654
        },
        {
          "variable": "HCHO",
          "time": 0.1,
          "expected": 12041593470.30281
        },
        {
          "variable": "XO2",
          "time": 0.1,
          "expected": 77343.03074522263
        },
        {
          "variable": "AONE",
          "time": 0.1,
          "expected": 299274648.47987336
        },
        {
          "variable": "OLEI",
          "time": 0.1,
          "expected": 1149927815.6605008
        },
        {
          "variable": "MGLY",
          "time": 0.1,
          "expected": 15849.622763410973
        },
        {
          "variable": "ETHP",
          "time": 0.1,
          "expected": 11037.289639601204
        },
        {
          "variable": "NAP",
          "time": 0.1,
          "expected": 759.9168275818897
        },
        {
          "variable": "ALD2",
          "time": 0.1,
          "expected": 704645996.7392043
        },
        {
          "variable": "CH3O2",
          "time": 0.1,
          "expected": 51590.14605264998
        },
        {
          "variable": "ISOPRD",
          "time": 0.1,
          "expected": 36074.419217063965
        },
        {
          "variable": "ROOH",
          "time": 0.1,
          "expected": 338.58278870138736
        },
        {
          "variable": "ANO2",
          "time": 0.1,
          "expected": 2206.5946096144676
        },
        {
          "variable": "RO2",
          "time": 0.1,
          "expected": 9660.761793193042
        },
        {
          "variable": "ONIT",
          "time": 0.1,
          "expected": 8.199603402742511
        },
        {
          "variable": "NO3",
          "time": 0.1,
          "expected": 2616312.3296263837
        },
        {
          "variable": "NO",
          "time": 0.1,
          "expected": 126962711.6508308
        },
        {
          "variable": "NO2",
          "time": 0.1,
          "expected": 382100867.5880699
        },
        {
          "variable": "OH",
          "time": 0.1,
          "expected": 813240.3481207758
        },
        {
          "variable": "O3",
          "time": 0.1,
          "expected": 700225931039.5721
        },
        {
          "variable": "HO2",
          "time": 0.1,
          "expected": 1083038358.5604508
        },
        {
          "variable": "C2O3",
          "time": 0.1,
          "expected": 50928.14848772111
        },
        {
          "variable": "H2SO4",
          "time": 1.0,
          "expected": 1178235177.605191
        },
        {
          "variable": "HCOOH",
          "time": 1.0,
          "expected": 1178241545.8811374
        },
        {
          "variable": "RCOOH",
          "time": 1.0,
          "expected": 1414128709.2417855
        },
        {
          "variable": "ARO1",
          "time": 1.0,
          "expected": 5959.103513126187
        },
        {
          "variable": "ARO2",
          "time": 1.0,
          "expected": 16502.128724015758
        },
        {
          "variable": "ALK1",
          "time": 1.0,
          "expected": 498.6951369410574
        },
        {
          "variable": "OLE1",
          "time": 1.0,
          "expected": 2399.553136634269
        },
        {
          "variable": "API1",
          "time": 1.0,
          "expected": 254876176.7417488
        },
        {
          "variable": "API2",
          "time": 1.0,
          "expected": 2201203299.9375486
        },
        {
          "variable": "LIM1",
          "time": 1.0,
          "expected": 612544772.2918507
        },
        {
          "variable": "LIM2",
          "time": 1.0,
          "expected": 895257924.5726383
        },
        {
          "variable": "SO2",
          "time": 1.0,
          "expected": 2356467074.734303
        },
        {
          "variable": "O1D",
          "time": 1.0,
          "expected": 8.940646115470552e-05
        },
        {
          "variable": "ANOL",
          "time": 1.0,
          "expected": 23564639987.40698
        },
        {
          "variable": "H2O2",
          "time": 1.0,
          "expected": 32525422505.44136
        },
        {
          "variable": "PAN",
          "time": 1.0,
          "expected": 275359198.6072308
        },
        {
          "variable": "TOL",
          "time": 1.0,
          "expected": 11782302268.728424
        },
        {
          "variable": "N2O5",
          "time": 1.0,
          "expected": 261404.95526950565
        },
        {
          "variable": "XYL",
          "time": 1.0,
          "expected": 7069308907.560725
        },
        {
          "variable": "CH4",
          "time": 1.0,
          "expected": 40059957935507.72
        },
        {
          "variable": "CRO",
          "time": 1.0,
          "expected": 15428.491955980358
        },
        {
          "variable": "API",
          "time": 1.0,
          "expected": 196984776.93439525
        },
        {
          "variable": "LIM",
          "time": 1.0,
          "expected": 993521.1623953186
        },
        {
          "variable": "HNO4",
          "time": 1.0,
          "expected": 3546530.747280632
        },
        {
          "variable": "TO2",
          "time": 1.0,
          "expected": 73833.64384994743
        },
        {
          "variable": "C2H6",
          "time": 1.0,
          "expected": 15081396396.501484
        },
        {
          "variable": "XPAR",
          "time": 1.0,
          "expected": 379020.89354450285
        },
        {
          "variable": "ETHOOH",
          "time": 1.0,
          "expected": 18144728983.013565
        },
        {
          "variable": "HONO",
          "time": 1.0,
          "expected": 682.9008051963168
        },
        {
          "variable": "CH3OOH",
          "time": 1.0,
          "expected": 36289458298.2827
        },
        {
          "variable": "C2H4",
          "time": 1.0,
          "expected": 4359439768.784184
        },
        {
          "variable": "CH3OH",
          "time": 1.0,
          "expected": 8456.16427117761
        },
        {
          "variable": "CRES",
          "time": 1.0,
          "expected": 235637580.28078583
        },
        {
          "variable": "O3P",
          "time": 1.0,
          "expected": 104.74401501700831
        },
        {
          "variable": "HNO3",
          "time": 1.0,
          "expected": 1649546145.1754806
        },
        {
          "variable": "CO",
          "time": 1.0,
          "expected": 1885174342832.751
        },
        {
          "variable": "ISOPN",
          "time": 1.0,
          "expected": 84370.50008821292
        },
        {
          "variable": "PAR",
          "time": 1.0,
          "expected": 94209790293.3894
        },
        {
          "variable": "OPEN",
          "time": 1.0,
          "expected": 1619.2620178900015
        },
        {
          "variable": "ISOPP",
          "time": 1.0,
          "expected": 2518770.5833125925
        },
        {
          "variable": "ISOPO2",
          "time": 1.0,
          "expected": 1.3679748810627355
        },
        {
          "variable": "OLET",
          "time": 1.0,
          "expected": 2299859420.076001
        },
        {
          "variable": "ISOP",
          "time": 1.0,
          "expected": 47126193114.85416
        },
        {
          "variable": "HCHO",
          "time": 1.0,
          "expected": 12041929123.851114
        },
        {
          "variable": "XO2",
          "time": 1.0,
          "expected": 458858.3874621882
        },
        {
          "variable": "AONE",
          "time": 1.0,
          "expected": 299294837.92339206
        },
        {
          "variable": "OLEI",
          "time": 1.0,
          "expected": 1149709906.8111558
        },
        {
          "variable": "MGLY",
          "time": 1.0,
          "expected": 91041.65886597852
        },
        {
          "variable": "ETHP",
          "time": 1.0,
          "expected": 63499.85044399609
        },
        {
          "variable": "NAP",
          "time": 1.0,
          "expected": 7429.771410570587
        },
        {
          "variable": "ALD2",
          "time": 1.0,
          "expected": 705050441.3110359
        },
        {
          "variable": "CH3O2",
          "time": 1.0,
          "expected": 283798.41792995395
        },
        {
          "variable": "ISOPRD",
          "time": 1.0,
          "expected": 356441.0995868357
        },
        {
          "variable": "ROOH",
          "time": 1.0,
          "expected": 18984.927087457625
        },
        {
          "variable": "ANO2",
          "time": 1.0,
          "expected": 21641.990422034884
        },
        {
          "variable": "RO2",
          "time": 1.0,
          "expected": 59443.99778913328
        },
        {
          "variable": "ONIT",
          "time": 1.0,
          "expected": 721.8544739607713
        },
        {
          "variable": "NO3",
          "time": 1.0,
          "expected": 2531112.5899560614
        },
        {
          "variable": "NO",
          "time": 1.0,
          "expected": 124443291.97386491
        },
        {
          "variable": "NO2",
          "time": 1.0,
          "expected": 385194080.76505816
        },
        {
          "variable": "OH",
          "time": 1.0,
          "expected": 438490.700932481
        },
        {
          "variable": "O3",
          "time": 1.0,
          "expected": 690639154525.6201
        },
        {
          "variable": "HO2",
          "time": 1.0,
          "expected": 1070229431.8434391
        },
        {
          "variable": "C2O3",
          "time": 1.0,
          "expected": 498427.65158601204
        }
      ]
    },
    {
      "id": "rich_surface_noon_trajectory",
      "description": "The rich column's surface layer at local noon (step 364, T = 309.11 K, M = 2.3344e19 molec/cm3, j(NO2) = 5.56e-3 /s), six hours into the aromatic and isoprene chemistry. Every product and radical of those chains now carries a real burden -- ARO1 1.4e8, ARO2 3.8e8, API1 2.6e8, API2 2.2e9, LIM1 6.1e8, LIM2 8.9e8, ISOPRD 1.3e10, ISOPP 2.7e8, ISOPO2 6.9e7, ISOPN 3.1e4, TO2 4.7e8, CRO 3.2e6, OPEN 5.0e8 -- against the 2.3e-3 floor every one of them sits at on the idealized column.\n\nWhich column this is. The reference is the RICH chem_opt = 170 column, dumps/chem170_rich -- a SECOND reference run, not a recapture of the first. Same Weisman-Klemp sounding, same Kansas location, same 1997-06-20 12 UTC + 48 h, same namelist and the same binary as the four idealized regimes above; the only difference is ESM_RICH_IC=1, which raises seven initial mixing ratios that WRF-Chem's idealized gas profile leaves at its 1e-11 to 1e-13 ppb floor: TOL 0.50, XYL 0.30, CSL 0.01, ISO 2.00, API 0.50, LIM 0.20 and C2H5OH 1.00 ppb (chem/chemics_init.F, CBMZ_MOSAIC_KPP case, WRF fork branch earthsciml-instrumented-chem170). dumps/chem170_wrf is untouched and the four idealized regimes are unchanged. The two columns are NOT the same run at different times: their meteorology diverges too, because aerosol mass feeds Dudhia's scattering whatever aer_ra_feedback says (phys/module_ra_sw.F, the PRESENT(pm2_5_dry) branch, refilled every step by sum_pm_driver in chem/chem_driver.F).\n\nWhy it exists. On the idealized column the aromatic, isoprene and terpene branches of CBM-Z carry no flux at all -- twenty-one species sit below one molecule per cubic centimetre for the whole run, so a test on them asserts their absence. Here they are present and their reactions are exercised: 60 of the 64 integrated species exceed 100 molec/cm3 at this state, and the four that do not (O1D, N2O5 in daylight, and API and LIM once the first hour has consumed them) are genuinely small rather than absent.\n\nReference and tolerance. As for the idealized regimes, the reference is the CONTINUOUS mechanism: kernels/cbmz_driver sub-stepped with RCONST refreshed before each sub-step, here at RTOL 1e-9, ATOL 1e-9 and nsub = 100000. The tighter ATOL is what lets every species be pinned RELATIVELY, at rel 1e-5 with an absolute floor of 1e-9 molec/cm3 that binds on nothing -- there is no null test in this regime. The larger nsub is needed because THE FROZEN-COEFFICIENT SPLIT IS BIGGER ON THIS COLUMN: isoprene and terpene oxidation loads the lumped peroxy pool far more heavily, so WRF's one-shot 60 s step differs from the continuous limit by up to 3.0e-2 here (CH3OH at step 1) against 1.6e-3 on the idealized column -- a factor of 19. Convergence is first order as before (3.0e-2, 1.6e-4, 1.6e-5, 1.6e-6 over nsub = 1, 100, 1000, 10000, 100000), so the reference sits well inside rel 1e-5 of the limit. Measured: the largest relative residual over the species above 100 molec/cm3 is 1.6e-08 (NO3 at t = 60.0 s). The absolute floor of 1e-9 molec/cm3 binds on only API and LIM, which alpha-pinene's quarter-second and limonene's eighth-of-a-second lifetime against ozone had consumed within the first hour of this run (lifetimes that are a WRF bug carried unchanged: cbmz_mosaic.eqn swaps the terpenes' NO3 and O3 rates, see k_R138/k_R139/k_R141/k_R142 in cbmz_rate_constants.esm) -- which is precisely what the step-1 terpene regime exists to cover..\n\nState: data/eqwefic/dumps/chem170_rich/esm_dump_cbmz_kpp_364.json level k = 1; reference chem170_rich/replay/kptn_364_{10,60}_100000.json; run script data/eqwefic/chem170_rich/run.sh.",
      "time_span": {
        "start": 0,
        "end": 60.0
      },
      "tolerance": {
        "rel": 1e-05,
        "abs": 1e-09
      },
      "initial_conditions": {
        "H2SO4": 139733817.99135187,
        "HCOOH": 951027927.0500613,
        "RCOOH": 4484118207.435507,
        "ARO1": 136608387.8453574,
        "ARO2": 378300137.89077175,
        "ALK1": 13715407.988296159,
        "OLE1": 17108511.603515647,
        "API1": 256786826.1579364,
        "API2": 2217699659.5688715,
        "LIM1": 606946935.5267426,
        "LIM2": 887076551.697291,
        "SO2": 1826343953.4665484,
        "O1D": 0.015210925236693306,
        "ANOL": 20919221754.6005,
        "H2O2": 28273371149.376915,
        "PAN": 105924993.60697371,
        "TOL": 10583228410.863705,
        "N2O5": 38.85817729873145,
        "XYL": 4723816564.624308,
        "CH4": 39623304533288.69,
        "CRO": 3228854.5980307264,
        "API": 0.0023344397650064464,
        "LIM": 0.0023344397650064464,
        "HNO4": 183080.89031049405,
        "TO2": 472571602.88638705,
        "C2H6": 14938768702.579609,
        "XPAR": 542750.7969326712,
        "ETHOOH": 13113515204.305584,
        "HONO": 326767.6586339333,
        "CH3OOH": 32810441996.84365,
        "C2H4": 3695001644.871035,
        "CH3OH": 2258043614.194084,
        "CRES": 256904534.17170885,
        "O3P": 3060.546309084236,
        "HNO3": 1179840331.1989155,
        "CO": 1874537485590.7734,
        "ISOPN": 30551.44133176359,
        "PAR": 88032054992.70636,
        "OPEN": 496734654.6962726,
        "ISOPP": 265614587.48520228,
        "ISOPO2": 68743231.6504553,
        "OLET": 1262295304.405014,
        "ISOP": 7823777532.9807415,
        "HCHO": 15226920637.939892,
        "XO2": 120942818.52755655,
        "AONE": 2385409629.9450493,
        "OLEI": 14536763.213186832,
        "MGLY": 940772043.0968233,
        "ETHP": 50963811.9695222,
        "NAP": 420403.88497895753,
        "ALD2": 6847657076.951434,
        "CH3O2": 469398157.46745855,
        "ISOPRD": 12961187106.551676,
        "ROOH": 15044894111.914577,
        "ANO2": 256349.4770061826,
        "RO2": 17818244.32319223,
        "ONIT": 415809758.27959067,
        "NO3": 28657.080473191934,
        "NO": 37007981.27601202,
        "NO2": 168070058.38367787,
        "OH": 1478238.169004505,
        "O3": 579523997812.9054,
        "HO2": 235633481.63526702,
        "C2O3": 96418234.96108417
      },
      "parameter_overrides": {
        "H2O": 5.7413411697957274e+17,
        "M": 2.3344395474335433e+19,
        "CBMZRateConstants.T": 309.1135559082031,
        "CBMZRateConstants.j_o31d": 2.0807125110877678e-05,
        "CBMZRateConstants.j_o33p": 0.00031756257521919906,
        "CBMZRateConstants.j_no2": 0.005552865099161863,
        "CBMZRateConstants.j_no3o": 0.13754792511463165,
        "CBMZRateConstants.j_hno2": 0.001212133327499032,
        "CBMZRateConstants.j_hno3": 3.8843518268549815e-07,
        "CBMZRateConstants.j_hno4": 2.5732028916536365e-06,
        "CBMZRateConstants.j_h2o2": 4.612214979715645e-06,
        "CBMZRateConstants.j_ch2or": 1.740917650749907e-05,
        "CBMZRateConstants.j_ch2om": 2.7758238502428867e-05,
        "CBMZRateConstants.j_n2o5": 0.0,
        "HCl": 6852189429.966592,
        "NH3": 14321837.010685463
      },
      "assertions": [
        {
          "variable": "H2SO4",
          "time": 10.0,
          "expected": 139756436.15122265
        },
        {
          "variable": "HCOOH",
          "time": 10.0,
          "expected": 951074882.040484
        },
        {
          "variable": "RCOOH",
          "time": 10.0,
          "expected": 4485726734.142399
        },
        {
          "variable": "ARO1",
          "time": 10.0,
          "expected": 136717835.6024988
        },
        {
          "variable": "ARO2",
          "time": 10.0,
          "expected": 378603223.989083
        },
        {
          "variable": "ALK1",
          "time": 10.0,
          "expected": 13728014.370465195
        },
        {
          "variable": "OLE1",
          "time": 10.0,
          "expected": 17113570.380995687
        },
        {
          "variable": "API1",
          "time": 10.0,
          "expected": 256786826.15797824
        },
        {
          "variable": "API2",
          "time": 10.0,
          "expected": 2217699659.5688715
        },
        {
          "variable": "LIM1",
          "time": 10.0,
          "expected": 606946935.5269903
        },
        {
          "variable": "LIM2",
          "time": 10.0,
          "expected": 887076551.6976864
        },
        {
          "variable": "SO2",
          "time": 10.0,
          "expected": 1826321335.3068497
        },
        {
          "variable": "O1D",
          "time": 10.0,
          "expected": 0.015131139228308966
        },
        {
          "variable": "ANOL",
          "time": 10.0,
          "expected": 20918213062.914955
        },
        {
          "variable": "H2O2",
          "time": 10.0,
          "expected": 28274238118.18343
        },
        {
          "variable": "PAN",
          "time": 10.0,
          "expected": 105220735.55122207
        },
        {
          "variable": "TOL",
          "time": 10.0,
          "expected": 10582300490.646322
        },
        {
          "variable": "N2O5",
          "time": 10.0,
          "expected": 37.6949580950831
        },
        {
          "variable": "XYL",
          "time": 10.0,
          "expected": 4722094966.761526
        },
        {
          "variable": "CH4",
          "time": 10.0,
          "expected": 39623299953872.59
        },
        {
          "variable": "CRO",
          "time": 10.0,
          "expected": 3216593.9232504573
        },
        {
          "variable": "API",
          "time": 10.0,
          "expected": 5.646955327785876e-18
        },
        {
          "variable": "LIM",
          "time": 10.0,
          "expected": 4.593271392830253e-34
        },
        {
          "variable": "HNO4",
          "time": 10.0,
          "expected": 171426.3969403361
        },
        {
          "variable": "TO2",
          "time": 10.0,
          "expected": 472674314.95559394
        },
        {
          "variable": "C2H6",
          "time": 10.0,
          "expected": 14938762460.560865
        },
        {
          "variable": "XPAR",
          "time": 10.0,
          "expected": 531387.7654390177
        },
        {
          "variable": "ETHOOH",
          "time": 10.0,
          "expected": 13112556744.522478
        },
        {
          "variable": "HONO",
          "time": 10.0,
          "expected": 326681.76519227994
        },
        {
          "variable": "CH3OOH",
          "time": 10.0,
          "expected": 32811470402.29438
        },
        {
          "variable": "C2H4",
          "time": 10.0,
          "expected": 3694507023.478654
        },
        {
          "variable": "CH3OH",
          "time": 10.0,
          "expected": 2260151634.028576
        },
        {
          "variable": "CRES",
          "time": 10.0,
          "expected": 256945129.88041413
        },
        {
          "variable": "O3P",
          "time": 10.0,
          "expected": 3044.0391300892607
        },
        {
          "variable": "HNO3",
          "time": 10.0,
          "expected": 1179854693.5264945
        },
        {
          "variable": "CO",
          "time": 10.0,
          "expected": 1874543292742.761
        },
        {
          "variable": "ISOPN",
          "time": 10.0,
          "expected": 30702.739723236347
        },
        {
          "variable": "PAR",
          "time": 10.0,
          "expected": 88028279166.68742
        },
        {
          "variable": "OPEN",
          "time": 10.0,
          "expected": 497092320.0779833
        },
        {
          "variable": "ISOPP",
          "time": 10.0,
          "expected": 264820036.1263652
        },
        {
          "variable": "ISOPO2",
          "time": 10.0,
          "expected": 68668464.31740026
        },
        {
          "variable": "OLET",
          "time": 10.0,
          "expected": 1261698191.5924797
        },
        {
          "variable": "ISOP",
          "time": 10.0,
          "expected": 7811722937.271262
        },
        {
          "variable": "HCHO",
          "time": 10.0,
          "expected": 15227780125.241198
        },
        {
          "variable": "XO2",
          "time": 10.0,
          "expected": 120771666.58327338
        },
        {
          "variable": "AONE",
          "time": 10.0,
          "expected": 2387578265.776443
        },
        {
          "variable": "OLEI",
          "time": 10.0,
          "expected": 14501528.870758504
        },
        {
          "variable": "MGLY",
          "time": 10.0,
          "expected": 941133734.5279634
        },
        {
          "variable": "ETHP",
          "time": 10.0,
          "expected": 50867040.90912838
        },
        {
          "variable": "NAP",
          "time": 10.0,
          "expected": 420452.8632380431
        },
        {
          "variable": "ALD2",
          "time": 10.0,
          "expected": 6850502683.193042
        },
        {
          "variable": "CH3O2",
          "time": 10.0,
          "expected": 469295192.05599946
        },
        {
          "variable": "ISOPRD",
          "time": 10.0,
          "expected": 12959669163.512482
        },
        {
          "variable": "ROOH",
          "time": 10.0,
          "expected": 15052260288.468906
        },
        {
          "variable": "ANO2",
          "time": 10.0,
          "expected": 256361.10824222333
        },
        {
          "variable": "RO2",
          "time": 10.0,
          "expected": 17762082.37587313
        },
        {
          "variable": "ONIT",
          "time": 10.0,
          "expected": 415992162.79547584
        },
        {
          "variable": "NO3",
          "time": 10.0,
          "expected": 29190.697988278287
        },
        {
          "variable": "NO",
          "time": 10.0,
          "expected": 36892814.36338747
        },
        {
          "variable": "NO2",
          "time": 10.0,
          "expected": 168703725.3222099
        },
        {
          "variable": "OH",
          "time": 10.0,
          "expected": 1473443.474791166
        },
        {
          "variable": "O3",
          "time": 10.0,
          "expected": 579505485363.5513
        },
        {
          "variable": "HO2",
          "time": 10.0,
          "expected": 236038658.49970314
        },
        {
          "variable": "C2O3",
          "time": 10.0,
          "expected": 96460159.03595889
        },
        {
          "variable": "H2SO4",
          "time": 60.0,
          "expected": 139869655.9046904
        },
        {
          "variable": "HCOOH",
          "time": 60.0,
          "expected": 951309438.5894374
        },
        {
          "variable": "RCOOH",
          "time": 60.0,
          "expected": 4493786524.139792
        },
        {
          "variable": "ARO1",
          "time": 60.0,
          "expected": 137265323.44168988
        },
        {
          "variable": "ARO2",
          "time": 60.0,
          "expected": 380119344.1671444
        },
        {
          "variable": "ALK1",
          "time": 60.0,
          "expected": 13791112.426134417
        },
        {
          "variable": "OLE1",
          "time": 60.0,
          "expected": 17138844.204804506
        },
        {
          "variable": "API1",
          "time": 60.0,
          "expected": 256786826.15798187
        },
        {
          "variable": "API2",
          "time": 60.0,
          "expected": 2217699659.5692377
        },
        {
          "variable": "LIM1",
          "time": 60.0,
          "expected": 606946935.527036
        },
        {
          "variable": "LIM2",
          "time": 60.0,
          "expected": 887076551.6977243
        },
        {
          "variable": "SO2",
          "time": 60.0,
          "expected": 1826208115.5532196
        },
        {
          "variable": "O1D",
          "time": 60.0,
          "expected": 0.015128735041941292
        },
        {
          "variable": "ANOL",
          "time": 60.0,
          "expected": 20913164396.88841
        },
        {
          "variable": "H2O2",
          "time": 60.0,
          "expected": 28278693017.620335
        },
        {
          "variable": "PAN",
          "time": 60.0,
          "expected": 101957541.40837362
        },
        {
          "variable": "TOL",
          "time": 60.0,
          "expected": 10577656649.280277
        },
        {
          "variable": "N2O5",
          "time": 60.0,
          "expected": 38.72703252152778
        },
        {
          "variable": "XYL",
          "time": 60.0,
          "expected": 4713486268.811725
        },
        {
          "variable": "CH4",
          "time": 60.0,
          "expected": 39623277029699.16
        },
        {
          "variable": "CRO",
          "time": 60.0,
          "expected": 3156822.3947547907
        },
        {
          "variable": "API",
          "time": 60.0,
          "expected": 4.7528015350377355e-91
        },
        {
          "variable": "LIM",
          "time": 60.0,
          "expected": 1.4011140012096195e-187
        },
        {
          "variable": "HNO4",
          "time": 60.0,
          "expected": 174260.01850789879
        },
        {
          "variable": "TO2",
          "time": 60.0,
          "expected": 473207049.89991605
        },
        {
          "variable": "C2H6",
          "time": 60.0,
          "expected": 14938728434.103222
        },
        {
          "variable": "XPAR",
          "time": 60.0,
          "expected": 528411.9390655886
        },
        {
          "variable": "ETHOOH",
          "time": 60.0,
          "expected": 13107752841.867327
        },
        {
          "variable": "HONO",
          "time": 60.0,
          "expected": 326250.6684031972
        },
        {
          "variable": "CH3OOH",
          "time": 60.0,
          "expected": 32816692400.5113
        },
        {
          "variable": "C2H4",
          "time": 60.0,
          "expected": 3692032329.35394
        },
        {
          "variable": "CH3OH",
          "time": 60.0,
          "expected": 2270644800.4321094
        },
        {
          "variable": "CRES",
          "time": 60.0,
          "expected": 257147215.61871603
        },
        {
          "variable": "O3P",
          "time": 60.0,
          "expected": 3043.7562990905544
        },
        {
          "variable": "HNO3",
          "time": 60.0,
          "expected": 1179927659.5563092
        },
        {
          "variable": "CO",
          "time": 60.0,
          "expected": 1874572332348.8208
        },
        {
          "variable": "ISOPN",
          "time": 60.0,
          "expected": 31452.325286227522
        },
        {
          "variable": "PAR",
          "time": 60.0,
          "expected": 88009543244.2078
        },
        {
          "variable": "OPEN",
          "time": 60.0,
          "expected": 498854045.42796934
        },
        {
          "variable": "ISOPP",
          "time": 60.0,
          "expected": 261080817.7081186
        },
        {
          "variable": "ISOPO2",
          "time": 60.0,
          "expected": 68337500.52185614
        },
        {
          "variable": "OLET",
          "time": 60.0,
          "expected": 1258713931.8584206
        },
        {
          "variable": "ISOP",
          "time": 60.0,
          "expected": 7751662572.069022
        },
        {
          "variable": "HCHO",
          "time": 60.0,
          "expected": 15231931086.377855
        },
        {
          "variable": "XO2",
          "time": 60.0,
          "expected": 119970776.00633274
        },
        {
          "variable": "AONE",
          "time": 60.0,
          "expected": 2398352391.993521
        },
        {
          "variable": "OLEI",
          "time": 60.0,
          "expected": 14326560.778812192
        },
        {
          "variable": "MGLY",
          "time": 60.0,
          "expected": 942932917.0880526
        },
        {
          "variable": "ETHP",
          "time": 60.0,
          "expected": 50407410.85031539
        },
        {
          "variable": "NAP",
          "time": 60.0,
          "expected": 420722.9783916575
        },
        {
          "variable": "ALD2",
          "time": 60.0,
          "expected": 6864661155.277047
        },
        {
          "variable": "CH3O2",
          "time": 60.0,
          "expected": 468795348.7300415
        },
        {
          "variable": "ISOPRD",
          "time": 60.0,
          "expected": 12951774053.585518
        },
        {
          "variable": "ROOH",
          "time": 60.0,
          "expected": 15088915167.964508
        },
        {
          "variable": "ANO2",
          "time": 60.0,
          "expected": 256471.90700733653
        },
        {
          "variable": "RO2",
          "time": 60.0,
          "expected": 17596879.39647083
        },
        {
          "variable": "ONIT",
          "time": 60.0,
          "expected": 416900430.5103738
        },
        {
          "variable": "NO3",
          "time": 60.0,
          "expected": 29718.006582068585
        },
        {
          "variable": "NO",
          "time": 60.0,
          "expected": 36891049.76720246
        },
        {
          "variable": "NO2",
          "time": 60.0,
          "expected": 170983498.69027743
        },
        {
          "variable": "OH",
          "time": 60.0,
          "expected": 1476665.9502943289
        },
        {
          "variable": "O3",
          "time": 60.0,
          "expected": 579413407750.1687
        },
        {
          "variable": "HO2",
          "time": 60.0,
          "expected": 237608404.63287938
        },
        {
          "variable": "C2O3",
          "time": 60.0,
          "expected": 96481707.41796455
        }
      ]
    },
    {
      "id": "rich_surface_afternoon_trajectory",
      "description": "The rich column's surface layer in the late afternoon (step 601, 16 LST, T = 306.44 K). Isoprene is down to 8.9e8 from 4.7e10 while its products are near their peak and the aromatic secondary organics have doubled again (ARO1 2.7e8, ARO2 7.5e8), so the flux through the same reactions is distributed quite differently from noon.\n\nWhich column this is. The reference is the RICH chem_opt = 170 column, dumps/chem170_rich -- a SECOND reference run, not a recapture of the first. Same Weisman-Klemp sounding, same Kansas location, same 1997-06-20 12 UTC + 48 h, same namelist and the same binary as the four idealized regimes above; the only difference is ESM_RICH_IC=1, which raises seven initial mixing ratios that WRF-Chem's idealized gas profile leaves at its 1e-11 to 1e-13 ppb floor: TOL 0.50, XYL 0.30, CSL 0.01, ISO 2.00, API 0.50, LIM 0.20 and C2H5OH 1.00 ppb (chem/chemics_init.F, CBMZ_MOSAIC_KPP case, WRF fork branch earthsciml-instrumented-chem170). dumps/chem170_wrf is untouched and the four idealized regimes are unchanged. The two columns are NOT the same run at different times: their meteorology diverges too, because aerosol mass feeds Dudhia's scattering whatever aer_ra_feedback says (phys/module_ra_sw.F, the PRESENT(pm2_5_dry) branch, refilled every step by sum_pm_driver in chem/chem_driver.F).\n\nWhy it exists. On the idealized column the aromatic, isoprene and terpene branches of CBM-Z carry no flux at all -- twenty-one species sit below one molecule per cubic centimetre for the whole run, so a test on them asserts their absence. Here they are present and their reactions are exercised: 60 of the 64 integrated species exceed 100 molec/cm3 at this state, and the four that do not (O1D, N2O5 in daylight, and API and LIM once the first hour has consumed them) are genuinely small rather than absent.\n\nReference and tolerance. As for the idealized regimes, the reference is the CONTINUOUS mechanism: kernels/cbmz_driver sub-stepped with RCONST refreshed before each sub-step, here at RTOL 1e-9, ATOL 1e-9 and nsub = 100000. The tighter ATOL is what lets every species be pinned RELATIVELY, at rel 1e-5 with an absolute floor of 1e-9 molec/cm3 that binds on nothing -- there is no null test in this regime. The larger nsub is needed because THE FROZEN-COEFFICIENT SPLIT IS BIGGER ON THIS COLUMN: isoprene and terpene oxidation loads the lumped peroxy pool far more heavily, so WRF's one-shot 60 s step differs from the continuous limit by up to 3.0e-2 here (CH3OH at step 1) against 1.6e-3 on the idealized column -- a factor of 19. Convergence is first order as before (3.0e-2, 1.6e-4, 1.6e-5, 1.6e-6 over nsub = 1, 100, 1000, 10000, 100000), so the reference sits well inside rel 1e-5 of the limit. Measured: the largest relative residual over the species above 100 molec/cm3 is 1.8e-08 (XPAR at t = 10.0 s). The absolute floor of 1e-9 molec/cm3 binds on only API and LIM, consumed in the first hour as at noon..\n\nState: data/eqwefic/dumps/chem170_rich/esm_dump_cbmz_kpp_601.json level k = 1; reference chem170_rich/replay/kptn_601_{10,60}_100000.json; run script data/eqwefic/chem170_rich/run.sh.",
      "time_span": {
        "start": 0,
        "end": 60.0
      },
      "tolerance": {
        "rel": 1e-05,
        "abs": 1e-09
      },
      "initial_conditions": {
        "H2SO4": 26103281.498322044,
        "HCOOH": 750327459.7871988,
        "RCOOH": 5268818671.027761,
        "ARO1": 271819745.45893085,
        "ARO2": 752731754.3340108,
        "ALK1": 31198763.190763317,
        "OLE1": 22332187.028463755,
        "API1": 258957416.24851945,
        "API2": 2236444589.2378774,
        "LIM1": 612077568.6145576,
        "LIM2": 894574769.6265165,
        "SO2": 1449858898.027273,
        "O1D": 0.0025963149226620116,
        "ANOL": 18257984460.58647,
        "H2O2": 26432671564.122803,
        "PAN": 35810884.08752975,
        "TOL": 9371488455.038336,
        "N2O5": 36.44753735340667,
        "XYL": 2829654016.826571,
        "CH4": 39874628099083.55,
        "CRO": 1508060.95269215,
        "API": 0.0023541747011317457,
        "LIM": 0.0023541747011317457,
        "HNO4": 70893.48550085393,
        "TO2": 891710564.7845317,
        "C2H6": 15018344139.10546,
        "XPAR": 148432.32424392801,
        "ETHOOH": 9714860735.90047,
        "HONO": 88839.80328818549,
        "CH3OOH": 32334862592.51974,
        "C2H4": 3093078129.822657,
        "CH3OH": 4251720116.059124,
        "CRES": 228418666.0829618,
        "O3P": 693.530553783269,
        "HNO3": 878205303.2490066,
        "CO": 1893134706812.0947,
        "ISOPN": 10341.490358107261,
        "PAR": 82621131558.68764,
        "OPEN": 602148216.6794686,
        "ISOPP": 15891928.061159626,
        "ISOPO2": 22996384.58431711,
        "OLET": 650893098.2611861,
        "ISOP": 889021588.334339,
        "HCHO": 13447831843.247477,
        "XO2": 41441977.67371765,
        "AONE": 4963026456.876871,
        "OLEI": 575205.3553412644,
        "MGLY": 985673920.7964337,
        "ETHP": 22447588.809553143,
        "NAP": 317175.6637221918,
        "ALD2": 9189691482.240993,
        "CH3O2": 251872249.78269702,
        "ISOPRD": 7824304316.6925125,
        "ROOH": 15475724842.010252,
        "ANO2": 246956.99881611476,
        "RO2": 10692775.190653529,
        "ONIT": 586261570.4675149,
        "NO3": 39315.39442287416,
        "NO": 6598813.469786765,
        "NO2": 87702602.30237964,
        "OH": 417493.41285513126,
        "O3": 495239200165.17755,
        "HO2": 134511407.13685837,
        "C2O3": 55058167.40991793
      },
      "parameter_overrides": {
        "H2O": 5.7131156755185664e+17,
        "M": 2.3541746816404947e+19,
        "CBMZRateConstants.T": 306.4400329589844,
        "CBMZRateConstants.j_o31d": 4.1950684135372285e-06,
        "CBMZRateConstants.j_o33p": 8.92544849193655e-05,
        "CBMZRateConstants.j_no2": 0.0016410461394116282,
        "CBMZRateConstants.j_no3o": 0.03880280256271362,
        "CBMZRateConstants.j_hno2": 0.00036108357016928494,
        "CBMZRateConstants.j_hno3": 9.483603236049021e-08,
        "CBMZRateConstants.j_hno4": 6.349395107463351e-07,
        "CBMZRateConstants.j_h2o2": 1.2844245702581247e-06,
        "CBMZRateConstants.j_ch2or": 4.726083261630265e-06,
        "CBMZRateConstants.j_ch2om": 8.086236448434647e-06,
        "CBMZRateConstants.j_n2o5": 0.0,
        "HCl": 4973305837.373668,
        "NH3": 11149333.311450541
      },
      "assertions": [
        {
          "variable": "H2SO4",
          "time": 10.0,
          "expected": 26108464.473564547
        },
        {
          "variable": "HCOOH",
          "time": 10.0,
          "expected": 750353743.386368
        },
        {
          "variable": "RCOOH",
          "time": 10.0,
          "expected": 5269324552.155877
        },
        {
          "variable": "ARO1",
          "time": 10.0,
          "expected": 271842084.33976704
        },
        {
          "variable": "ARO2",
          "time": 10.0,
          "expected": 752793615.8505076
        },
        {
          "variable": "ALK1",
          "time": 10.0,
          "expected": 31202136.726655893
        },
        {
          "variable": "OLE1",
          "time": 10.0,
          "expected": 22333102.112874143
        },
        {
          "variable": "API1",
          "time": 10.0,
          "expected": 258957416.2485621
        },
        {
          "variable": "API2",
          "time": 10.0,
          "expected": 2236444589.2378774
        },
        {
          "variable": "LIM1",
          "time": 10.0,
          "expected": 612077568.6147965
        },
        {
          "variable": "LIM2",
          "time": 10.0,
          "expected": 894574769.6268975
        },
        {
          "variable": "SO2",
          "time": 10.0,
          "expected": 1449853715.0519989
        },
        {
          "variable": "O1D",
          "time": 10.0,
          "expected": 0.0025846037524265178
        },
        {
          "variable": "ANOL",
          "time": 10.0,
          "expected": 18257735098.145245
        },
        {
          "variable": "H2O2",
          "time": 10.0,
          "expected": 26433134698.887627
        },
        {
          "variable": "PAN",
          "time": 10.0,
          "expected": 35740900.00727282
        },
        {
          "variable": "TOL",
          "time": 10.0,
          "expected": 9371252026.519964
        },
        {
          "variable": "N2O5",
          "time": 10.0,
          "expected": 36.06212912867714
        },
        {
          "variable": "XYL",
          "time": 10.0,
          "expected": 2829358971.5055046
        },
        {
          "variable": "CH4",
          "time": 10.0,
          "expected": 39874626850129.914
        },
        {
          "variable": "CRO",
          "time": 10.0,
          "expected": 1507259.0292013125
        },
        {
          "variable": "API",
          "time": 10.0,
          "expected": 5.097320652900852e-16
        },
        {
          "variable": "LIM",
          "time": 10.0,
          "expected": 1.35493969634793e-29
        },
        {
          "variable": "HNO4",
          "time": 10.0,
          "expected": 69216.87017774963
        },
        {
          "variable": "TO2",
          "time": 10.0,
          "expected": 891556137.1447394
        },
        {
          "variable": "C2H6",
          "time": 10.0,
          "expected": 15018337081.844822
        },
        {
          "variable": "XPAR",
          "time": 10.0,
          "expected": 147149.61536330584
        },
        {
          "variable": "ETHOOH",
          "time": 10.0,
          "expected": 9714698011.397087
        },
        {
          "variable": "HONO",
          "time": 10.0,
          "expected": 88768.11904185357
        },
        {
          "variable": "CH3OOH",
          "time": 10.0,
          "expected": 32335333841.38305
        },
        {
          "variable": "C2H4",
          "time": 10.0,
          "expected": 3092937961.076018
        },
        {
          "variable": "CH3OH",
          "time": 10.0,
          "expected": 4252174228.8662953
        },
        {
          "variable": "CRES",
          "time": 10.0,
          "expected": 228420471.80580375
        },
        {
          "variable": "O3P",
          "time": 10.0,
          "expected": 693.2158724334582
        },
        {
          "variable": "HNO3",
          "time": 10.0,
          "expected": 878208996.6981204
        },
        {
          "variable": "CO",
          "time": 10.0,
          "expected": 1893136124760.9717
        },
        {
          "variable": "ISOPN",
          "time": 10.0,
          "expected": 10335.643797937206
        },
        {
          "variable": "PAR",
          "time": 10.0,
          "expected": 82619958898.62251
        },
        {
          "variable": "OPEN",
          "time": 10.0,
          "expected": 602247868.0602976
        },
        {
          "variable": "ISOPP",
          "time": 10.0,
          "expected": 15877786.776205378
        },
        {
          "variable": "ISOPO2",
          "time": 10.0,
          "expected": 22985785.81632857
        },
        {
          "variable": "OLET",
          "time": 10.0,
          "expected": 650779579.1361003
        },
        {
          "variable": "ISOP",
          "time": 10.0,
          "expected": 888578457.3144842
        },
        {
          "variable": "HCHO",
          "time": 10.0,
          "expected": 13447674814.234863
        },
        {
          "variable": "XO2",
          "time": 10.0,
          "expected": 41425692.51390354
        },
        {
          "variable": "AONE",
          "time": 10.0,
          "expected": 4963520651.9927025
        },
        {
          "variable": "OLEI",
          "time": 10.0,
          "expected": 574338.9365193482
        },
        {
          "variable": "MGLY",
          "time": 10.0,
          "expected": 985721439.5555406
        },
        {
          "variable": "ETHP",
          "time": 10.0,
          "expected": 22432865.431136973
        },
        {
          "variable": "NAP",
          "time": 10.0,
          "expected": 317158.84275845444
        },
        {
          "variable": "ALD2",
          "time": 10.0,
          "expected": 9189976618.629639
        },
        {
          "variable": "CH3O2",
          "time": 10.0,
          "expected": 251873765.93477938
        },
        {
          "variable": "ISOPRD",
          "time": 10.0,
          "expected": 7823110518.561592
        },
        {
          "variable": "ROOH",
          "time": 10.0,
          "expected": 15475903025.759323
        },
        {
          "variable": "ANO2",
          "time": 10.0,
          "expected": 246885.7387635198
        },
        {
          "variable": "RO2",
          "time": 10.0,
          "expected": 10675426.472471837
        },
        {
          "variable": "ONIT",
          "time": 10.0,
          "expected": 586303174.048089
        },
        {
          "variable": "NO3",
          "time": 10.0,
          "expected": 39354.28285437108
        },
        {
          "variable": "NO",
          "time": 10.0,
          "expected": 6592471.670529857
        },
        {
          "variable": "NO2",
          "time": 10.0,
          "expected": 87735363.99617437
        },
        {
          "variable": "OH",
          "time": 10.0,
          "expected": 420256.89575058647
        },
        {
          "variable": "O3",
          "time": 10.0,
          "expected": 495235018624.14166
        },
        {
          "variable": "HO2",
          "time": 10.0,
          "expected": 134733314.78394428
        },
        {
          "variable": "C2O3",
          "time": 10.0,
          "expected": 55053250.74714389
        },
        {
          "variable": "H2SO4",
          "time": 60.0,
          "expected": 26134406.190277323
        },
        {
          "variable": "HCOOH",
          "time": 60.0,
          "expected": 750485123.9595027
        },
        {
          "variable": "RCOOH",
          "time": 60.0,
          "expected": 5271860384.632421
        },
        {
          "variable": "ARO1",
          "time": 60.0,
          "expected": 271953874.63582706
        },
        {
          "variable": "ARO2",
          "time": 60.0,
          "expected": 753103188.9797118
        },
        {
          "variable": "ALK1",
          "time": 60.0,
          "expected": 31219021.340169687
        },
        {
          "variable": "OLE1",
          "time": 60.0,
          "expected": 22337678.126223713
        },
        {
          "variable": "API1",
          "time": 60.0,
          "expected": 258957416.24856478
        },
        {
          "variable": "API2",
          "time": 60.0,
          "expected": 2236444589.238233
        },
        {
          "variable": "LIM1",
          "time": 60.0,
          "expected": 612077568.6148527
        },
        {
          "variable": "LIM2",
          "time": 60.0,
          "expected": 894574769.6269523
        },
        {
          "variable": "SO2",
          "time": 60.0,
          "expected": 1449827773.3353078
        },
        {
          "variable": "O1D",
          "time": 60.0,
          "expected": 0.002584494579818699
        },
        {
          "variable": "ANOL",
          "time": 60.0,
          "expected": 18256487032.37947
        },
        {
          "variable": "H2O2",
          "time": 60.0,
          "expected": 26435492850.653637
        },
        {
          "variable": "PAN",
          "time": 60.0,
          "expected": 35405502.617559314
        },
        {
          "variable": "TOL",
          "time": 60.0,
          "expected": 9370068736.498955
        },
        {
          "variable": "N2O5",
          "time": 60.0,
          "expected": 36.0316843891872
        },
        {
          "variable": "XYL",
          "time": 60.0,
          "expected": 2827882663.413268
        },
        {
          "variable": "CH4",
          "time": 60.0,
          "expected": 39874620597267.88
        },
        {
          "variable": "CRO",
          "time": 60.0,
          "expected": 1503411.7489431729
        },
        {
          "variable": "API",
          "time": 60.0,
          "expected": 2.4347941860453627e-79
        },
        {
          "variable": "LIM",
          "time": 60.0,
          "expected": 8.6228111216042e-161
        },
        {
          "variable": "HNO4",
          "time": 60.0,
          "expected": 69566.28631529609
        },
        {
          "variable": "TO2",
          "time": 60.0,
          "expected": 890790689.2391704
        },
        {
          "variable": "C2H6",
          "time": 60.0,
          "expected": 15018301555.677004
        },
        {
          "variable": "XPAR",
          "time": 60.0,
          "expected": 146620.4786854818
        },
        {
          "variable": "ETHOOH",
          "time": 60.0,
          "expected": 9713885574.012531
        },
        {
          "variable": "HONO",
          "time": 60.0,
          "expected": 88414.49463979853
        },
        {
          "variable": "CH3OOH",
          "time": 60.0,
          "expected": 32337722840.694736
        },
        {
          "variable": "C2H4",
          "time": 60.0,
          "expected": 3092236663.9159718
        },
        {
          "variable": "CH3OH",
          "time": 60.0,
          "expected": 4254441467.412407
        },
        {
          "variable": "CRES",
          "time": 60.0,
          "expected": 228429462.3353869
        },
        {
          "variable": "O3P",
          "time": 60.0,
          "expected": 693.189738069656
        },
        {
          "variable": "HNO3",
          "time": 60.0,
          "expected": 878227511.7409501
        },
        {
          "variable": "CO",
          "time": 60.0,
          "expected": 1893143209066.8687
        },
        {
          "variable": "ISOPN",
          "time": 60.0,
          "expected": 10305.855164333245
        },
        {
          "variable": "PAR",
          "time": 60.0,
          "expected": 82614114944.7343
        },
        {
          "variable": "OPEN",
          "time": 60.0,
          "expected": 602739875.8530828
        },
        {
          "variable": "ISOPP",
          "time": 60.0,
          "expected": 15806397.106908316
        },
        {
          "variable": "ISOPO2",
          "time": 60.0,
          "expected": 22931053.311739545
        },
        {
          "variable": "OLET",
          "time": 60.0,
          "expected": 650211890.8020748
        },
        {
          "variable": "ISOP",
          "time": 60.0,
          "expected": 886364195.9604628
        },
        {
          "variable": "HCHO",
          "time": 60.0,
          "expected": 13446882577.658157
        },
        {
          "variable": "XO2",
          "time": 60.0,
          "expected": 41337360.30447181
        },
        {
          "variable": "AONE",
          "time": 60.0,
          "expected": 4965983717.294668
        },
        {
          "variable": "OLEI",
          "time": 60.0,
          "expected": 570025.6272513237
        },
        {
          "variable": "MGLY",
          "time": 60.0,
          "expected": 985959058.9975474
        },
        {
          "variable": "ETHP",
          "time": 60.0,
          "expected": 22357976.39833648
        },
        {
          "variable": "NAP",
          "time": 60.0,
          "expected": 317021.68534378
        },
        {
          "variable": "ALD2",
          "time": 60.0,
          "expected": 9191396851.636456
        },
        {
          "variable": "CH3O2",
          "time": 60.0,
          "expected": 251855838.07856765
        },
        {
          "variable": "ISOPRD",
          "time": 60.0,
          "expected": 7817136399.821974
        },
        {
          "variable": "ROOH",
          "time": 60.0,
          "expected": 15476798986.607748
        },
        {
          "variable": "ANO2",
          "time": 60.0,
          "expected": 246531.20031051966
        },
        {
          "variable": "RO2",
          "time": 60.0,
          "expected": 10603891.494975151
        },
        {
          "variable": "ONIT",
          "time": 60.0,
          "expected": 586510904.8919042
        },
        {
          "variable": "NO3",
          "time": 60.0,
          "expected": 39452.67860775883
        },
        {
          "variable": "NO",
          "time": 60.0,
          "expected": 6579986.734761629
        },
        {
          "variable": "NO2",
          "time": 60.0,
          "expected": 87857073.22697318
        },
        {
          "variable": "OH",
          "time": 60.0,
          "expected": 420758.0387319136
        },
        {
          "variable": "O3",
          "time": 60.0,
          "expected": 495214100099.0429
        },
        {
          "variable": "HO2",
          "time": 60.0,
          "expected": 135642315.195334
        },
        {
          "variable": "C2O3",
          "time": 60.0,
          "expected": 55011166.39727121
        }
      ]
    }
  ]
}
```

</details>
