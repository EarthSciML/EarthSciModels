---
title: "GEOSFP"
slug: "geosfp"
domains: ["earthsci_data"]
component_types: ["model"]
domain: "earthsci_data"
component_type: "model"
esm_version: "1.2.0"
esm_path: "components/earthsci_data/geosfp.esm"
reference: "http://geoschemdata.wustl.edu/ExtData/"
description: "GEOS-FP regridding model — the coupler half of the geosfp loader+regridding-model split (RFC pure-io-data-loaders §6/§7; bead esm-3nc.2, following the esm-3nc.1 era5/wrf pattern). Exposes NASA GMAO GEOS-FP assimilated meteorology (0.25°×0.3125° global, GEOS-Chem 72-level) on the simulation's target grid for coupling into EarthSciML systems."
tags: ["earthsci_data", "model", "meteorology", "atmospheric_dynamics", "data_loader", "geos_fp", "global", "hybrid_pressure", "geos_chem", "nasa", "regridding_model", "longlat", "pure-io-split"]
---

## Description

GEOS-FP regridding model — the coupler half of the geosfp loader+regridding-model split (RFC pure-io-data-loaders §6/§7; bead esm-3nc.2, following the esm-3nc.1 era5/wrf pattern). Exposes NASA GMAO GEOS-FP assimilated meteorology (0.25°×0.3125° global, GEOS-Chem 72-level) on the simulation's target grid for coupling into EarthSciML systems.

Structure (RFC §6): at 0.7.0 it declared the six pure-I/O GEOS-FP grid loaders as subsystems under their original names (GEOSFP\_A1/A3cld/A3dyn/A3mstC/A3mstE/I3 → ./geosfp\_\<coll\>\_loader.esm); at esm 1.0.0 those six files are merged BACK into this one as the `data_sources` entries GEOSFP\_A1 … GEOSFP\_I3, keeping the SAME registry names, so fields are still referenced as GEOSFP.\<coll\>.\<var\> and re-exposed as model observeds (GEOSFP.T, GEOSFP.U, …). Each merged file's own metadata is preserved verbatim under its registry entry's metadata.merged\_file\_metadata. Native grids are geographic (longlat/WGS84) → longlat identity reprojection (esd-47z.1). Regridding is per-variable (`regrid`): A3dyn staggered winds U/V/OMEGA → B-spline (esd-47z.3); all other fields → conservative. The hybrid sigma-pressure Ap/Bp tables (former GEOSFP\_hybrid\_coefs kind:lookup, removed in the 0.6.0 hard break) are now the top-level function\_tables geosfp\_Ap\_pa and geosfp\_Bp, consumed by P = Ap(lev)+Bp(lev)·PS.

Derived observeds on the target grid: pressure P, virtual temperature Tv and Tv\_sfc, layer-mean virtual temperature Tv\_bar, and the lat/lon coordinate metrics δxδlon, δyδlat. MeanWind coupling: GEOSFP.U/V/OMEGA → MeanWind v\_lon/v\_lat/v\_lev.

Migrated from EarthSciData.jl@830435a065f27e99f10bba91107ca1730322cc6b:src/geosfp.jl:410 (GEOSFP constructor, esm-1c6s); split into pure loaders + regridding model by esm-3nc.2.

## Reference

_This is the regridding-model half of the pure-IO loader migration (RFC pure-io-data-loaders §6/§7; esm-3nc.1 era5/wrf pattern, bead esm-3nc.2). The pre-migration geosfp.esm carried both the GEOSFP coupler model AND seven co-located data_loaders blocks (six grid loaders GEOSFP_A1/A3cld/A3dyn/A3mstC/A3mstE/I3 plus a GEOSFP_hybrid_coefs kind:lookup table). The six grid loaders became, at 0.7.0, pure-I/O files referenced as subsystems under their ORIGINAL names (GEOSFP_A1 … GEOSFP_I3 → ./geosfp_<coll>_loader.esm). At esm 1.0.0 they are six `data_sources` entries in THIS file under those same names — a data source is not a component, so it neither needs nor may be a subsystem — and every observed expression GEOSFP_<coll>.<var> keeps resolving unchanged. The GEOSFP_hybrid_coefs lookup became the top-level function_tables geosfp_Ap_pa and geosfp_Bp (kind:lookup is no longer a valid DataLoader kind in esm 0.6.0).

Reprojection (RFC §6 step 2): every loader's grid.crs.projection is 'longlat' (geographic WGS84), so the reprojection rule selected by convention is ESD reprojection/longlat.esm (esd-47z.1) — the IDENTITY transform (a no-op for an unprojected grid).

Regridding (RFC §6 step 3 / §5.2): declared per variable in the model `regrid` block. The A3dyn C-grid wind components U (x-edge), V (y-edge), OMEGA (z-edge interface) are staggered → B-spline interpolating regridder (ESD regridding/bspline_regrid.esm, esd-47z.3); every other consumed loader field (all A1/A3cld/A3mstC/A3mstE/I3 fields and A3dyn RH/DTRAIN) is cell-centered → conservative area-weighted overlap join (ESD regridding/conservative_regrid_overlap_join.esm). OMEGA's upstream zero-extrapolation (extrapolate_type=0.0) has no schema field and is documented in the A3dyn loader metadata.

MeanWind coupling: the re-exposed top-level GEOSFP.U/V/OMEGA observeds preserve the couple2 contract (GEOSFP.U/V/OMEGA → MeanWind v_lon/v_lat/v_lev).

source_ref: EarthSciData.jl@830435a065f27e99f10bba91107ca1730322cc6b:src/geosfp.jl:410

Upstream GEOSFP(domain, domaininfo; name=:GEOSFP, stream=true, spatial_interp=:linear) creates an MTK System with:
  - @parameters: lon/lat (rad) and lev (1) from pvars(domaininfo); t_ref (s)
  - For every varname in every GEOSFPFileSet collection (A1/A3cld/A3dyn/A3mstC/A3mstE/I3),
    one DataSetInterpolator and one observed equation via create_interp_equation (uses interp_unsafe)
  - Coordinate mapping: lon/lat in radians (loadmetadata converts from degrees); lev=1..72
  - Staggering: geosfp_staggering() returns:
      A3dyn/U   → (true, false, false)  # x-staggered (lon edges)
      A3dyn/V   → (false, true, false)  # y-staggered (lat edges)
      A3dyn/OMEGA → (false, false, true)  # z-staggered (lev interfaces)
      all others → (false, false, false) # cell-centered
  - Extrapolation: OMEGA uses zero extrapolation (extrapolate_type=0.0); all others use Flat() (clamp)
  - Hybrid pressure: P ~ P_unit * Ap(lev) + Bp(lev) * I3₊PS
    where Ap/Bp are DataInterpolations.LinearInterpolation tables indexed 1:73
    (lev=1 → surface ≈ PS, lev=73 → 1 Pa). Encoded as the top-level function_tables geosfp_Ap_pa (Pa) and geosfp_Bp (dimensionless); P is observed = table_lookup(geosfp_Ap_pa, lev) + table_lookup(geosfp_Bp, lev) * GEOSFP_I3.PS.
  - Virtual temperature: Tv ~ T * (1 + 0.61 * QV); Tv_sfc ~ T2M * (1 + 0.61 * QV2M)
  - Layer-mean virtual temp: Tv̄ ~ 0.5 * (Tv + Tv_sfc)
  - Coordinate metrics (lat/lon domain only): δxδlon ~ lon2m * cos(lat); δyδlat ~ lat2meters
  - discrete_events: build_interp_event fires at each file collection boundary to reload buffers
  - metadata: Dict(CoupleType => GEOSFPCoupler, SysDomainInfo => domaininfo)
  - couple2 with MeanWindCoupler: maps GEOSFP.A3dyn₊U/V/OMEGA → MeanWind v_lon/v_lat/v_lev

gt-p3ep resolution: the @register_symbolic interp_unsafe pattern for all file-variable equations is replaced by the data_loaders §8 mechanism (GEOSFP_A1.*, GEOSFP_A3*.*, GEOSFP_I3.* references). The Ap/Bp hybrid coordinate tables — formerly the GEOSFP_hybrid_coefs (kind: lookup) data loader, a kind removed in the 0.6.0 hard break — are now the top-level function_tables geosfp_Ap_pa and geosfp_Bp, resolving the fixed-table lookup gap for P.

gt-6ohw gap (DataInterpolations.derivative): δPδlev and δZδlev require the symbolic derivative of Ap(lev) and Bp(lev) with respect to lev (via DataInterpolations.derivative), which is not yet representable in the ESM expression language. These variables are omitted. When gt-6ohw is resolved:
  δPδlev (Pa): d(P)/d(lev) = d(Ap(lev))/d(lev) + d(Bp(lev))/d(lev) * PS
    For the linear interpolation with unit spacing: d(Ap)/d(lev) at integer lev n = Ap[n+1]-Ap[n]
    The upstream code uses: expand_derivatives(Differential(lev)(P_unit * Ap(lev) + Bp(lev) * PS))
  δZδlev (m): d(Z_agl)/d(lev) — requires Pmid = P_unit*Ap(lev+0.5)+Bp(lev+0.5)*PS (gt-p3ep(lookup)
    with lev+0.5 offset) and derivatives of Ap/Bp at lev+0.5 (gt-6ohw). Both gaps must be resolved.

Z_agl gap (gt-p3ep(lookup)): Z_agl = (Rd * Tv̄ / g) * log(PS / Pmid) where
  Pmid = P_unit * Ap(lev+0.5) + Bp(lev+0.5) * PS
  Evaluating Ap and Bp at the fractional level lev+0.5 is an offset-indexed lookup (gt-p3ep(lookup))
  not yet representable in the ESM expression language. Z_agl is omitted; when gt-p3ep(lookup) is
  resolved, add:
    Pmid = table_lookup(geosfp_Ap_pa, lev+0.5) + table_lookup(geosfp_Bp, lev+0.5) * GEOSFP_I3.PS
    Z_agl = (287.05 * Tv̄ / 9.80665) * log(I3₊PS / Pmid)

Upstream test values at (-155.7°, 39.1°) for domain '4x5' (EarthSciData.jl test/geosfp_test.jl):
  P at lev=[1,2,3,71,72,73]: [102340.38, 101572.77, 100805.17, 2.0, 1.5, 1.0] Pa
  OMEGA at lev=[0.5,1,1.5,2,35,70,72.5]: [0.0, -0.00385, -0.00770, -0.00652, 1.12e-5, 0.0, 0.0] Pa/s
  Z_agl at various levels: 63.38 m (lev=1.5) to 80132.64 m (lev=72.5)

Domain notes: the default domain '0.25x0.3125' is the native GEOS-FP global grid. Regional and coarser domains (e.g. '4x5', '0.25x0.3125_NA', '2x2.5') change the URL prefix GEOS_{domain}/GEOS_FP/ and the filename suffix. The transformed domain in the filename replaces dots with nothing and underscores with dots: '0.25x0.3125_NA' → '025x03125.NA'. This ESM documents the default 0.25x0.3125 global domain._

## Parameters

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `lon` | `rad` | `0.0` | Longitude of the model grid point (radians). Coupled to the simulation domain's longitude coordinate via param\_to\_var. Used for GEOSFP data spatial interpolation. |
| `lat` | `rad` | `0.0` | Latitude of the model grid point (radians). Coupled to the simulation domain's latitude coordinate via param\_to\_var. Used for GEOSFP data spatial interpolation. |
| `lev` | `1` | `1.0` | Hybrid vertical level index (dimensionless, 1-based). lev=1 is the bottom interface (P≈PS, near-surface); lev=73 is the top interface (P≈1 Pa). Layer centers are at lev=1.5, 2.5, ..., 72.5. Interpolation within the Ap/Bp tables is linear with unit spacing. |
| `t_ref` | `s` | `0.0` | Reference epoch (seconds since the Julia DateTime epoch) from which the GEOS-FP file time axis is offset. Set from DomainInfo.get\_tref(domaininfo) at construction time. |
| `t_interp_ref_I3` | `s` | `0.0` | TIME INTERPOLATION (loader records\_per\_sample=2), I3 cadence. Simulation-clock time (s) of any cadence anchor of the I3 (instantaneous 3-hourly: T, QV, PS) collection — i.e. a time at which a fresh record lands, so the interpolation weight w\_time\_I3 is exactly 0 there. Together with dt\_interp\_I3 it locates the current time within its bracketing record pair WITHOUT the runtime injecting timestamps.

GEOS-FP's collections are NOT co-phased, which is why this model carries THREE independent (ref, dt) pairs rather than era5\_single.esm's single one: the native records sit at 00:00, 03:00, ... UTC The default assumes the run clock has t=0 at 00:00 UTC of the file's day; a runner whose t=0 is elsewhere must offset it. |
| `dt_interp_I3` | `s` | `10800.0` | TIME INTERPOLATION: the I3 cadence step (s) between the two bracketing records — I3 is 3-hourly, so 10800. Must equal the EarthSciIO LoaderTemporal.frequency the provider brackets on, so this model's weight phase agrees with which two records the provider actually loaded. |
| `t_interp_ref_A3` | `s` | `5400.0` | TIME INTERPOLATION (loader records\_per\_sample=2), A3 cadence. Simulation-clock time (s) of any cadence anchor of the A3dyn/A3cld/A3mstC/A3mstE (3-hourly time-AVERAGED: U, V, OMEGA, RH, DTRAIN, ...) collection — i.e. a time at which a fresh record lands, so the interpolation weight w\_time\_A3 is exactly 0 there. Together with dt\_interp\_A3 it locates the current time within its bracketing record pair WITHOUT the runtime injecting timestamps.

GEOS-FP's collections are NOT co-phased, which is why this model carries THREE independent (ref, dt) pairs rather than era5\_single.esm's single one: the native records sit at 01:30, 04:30, ... UTC — the mid-points of the 3 h averaging windows The default assumes the run clock has t=0 at 00:00 UTC of the file's day; a runner whose t=0 is elsewhere must offset it. |
| `dt_interp_A3` | `s` | `10800.0` | TIME INTERPOLATION: the A3 cadence step (s) between the two bracketing records — A3dyn/A3cld/A3mstC/A3mstE is 3-hourly, so 10800. Must equal the EarthSciIO LoaderTemporal.frequency the provider brackets on, so this model's weight phase agrees with which two records the provider actually loaded. |
| `t_interp_ref_A1` | `s` | `1800.0` | TIME INTERPOLATION (loader records\_per\_sample=2), A1 cadence. Simulation-clock time (s) of any cadence anchor of the A1 (hourly time-AVERAGED: PBLH, T2M, U10M, SWGDN, ...) collection — i.e. a time at which a fresh record lands, so the interpolation weight w\_time\_A1 is exactly 0 there. Together with dt\_interp\_A1 it locates the current time within its bracketing record pair WITHOUT the runtime injecting timestamps.

GEOS-FP's collections are NOT co-phased, which is why this model carries THREE independent (ref, dt) pairs rather than era5\_single.esm's single one: the native records sit at 00:30, 01:30, ... UTC — the mid-points of the 1 h averaging windows The default assumes the run clock has t=0 at 00:00 UTC of the file's day; a runner whose t=0 is elsewhere must offset it. |
| `dt_interp_A1` | `s` | `3600.0` | TIME INTERPOLATION: the A1 cadence step (s) between the two bracketing records — A1 is hourly, so 3600. Must equal the EarthSciIO LoaderTemporal.frequency the provider brackets on, so this model's weight phase agrees with which two records the provider actually loaded. |
| `T` | `K` | `250.0` | Air temperature (K). 3-hourly instantaneous 3D field on the GEOS-FP hybrid pressure levels. Sourced from GEOSFP\_I3.T. Used in virtual temperature calculation Tv = T \* (1 + 0.61\*QV). Default 250.0: column-typical air temperature; GEOS-FP 4x5 CONUS mean over all 72 levels is 246 K (286 K at the surface, \~210 K near the tropopause). |
| `QV` | `kg/kg` | `0.005` | Specific humidity of water vapor (kg/kg). 3-hourly instantaneous 3D field. Sourced from GEOSFP\_I3.QV. Used in virtual temperature calculation. Default 0.005: lower-tropospheric specific humidity; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30: 0.0074 at the surface level, 0.0044 at level 10, 0.0015 at level 20 (the column falls to \~1e-6 aloft). |
| `PS` | `hPa` | `1000.0` | Surface pressure (hPa). 3-hourly instantaneous 2D field (no lev dimension). Declared in hPa because that is what the GEOS-FP I3 files store (their PS units attribute is hPa; the CONUS mean is \~961) and the loader returns raw file values. Used in hybrid pressure calculation P = Ap\[lev\] + Bp\[lev\]\*pa\_per\_hpa\*PS, which converts it to Pa. Sourced from GEOSFP\_I3.PS. Default 1000.0: near sea-level surface pressure (standard atmosphere 1013.25 hPa; CONUS GEOS-FP 4x5 mean on 2016-04-30 is 961 hPa because of terrain). |
| `pa_per_hpa` | `Pa/hPa` | `100.0` | Unit conversion from the hPa of the GEOS-FP surface pressure PS to the Pa of the hybrid coefficient Ap and of P (1 hPa = 100 Pa). |
| `T2M` | `K` | `288.0` | Air temperature at 2m above the displacement height (K). 1-hourly time-averaged 2D surface field. Used in near-surface virtual temperature Tv\_sfc = T2M \* (1 + 0.61\*QV2M). Sourced from GEOSFP\_A1.T2M. Default 288.0: global-mean near-surface temperature; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 286 K. |
| `QV2M` | `kg/kg` | `0.008` | Specific humidity at 2m (kg/kg). 1-hourly time-averaged 2D surface field. Used in near-surface virtual temperature Tv\_sfc. Sourced from GEOSFP\_A1.QV2M. Default 0.008: near-surface specific humidity; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 0.0079. |
| `U10M` | `m/s` | `3.0` | Eastward wind at 10m above the displacement height (m/s). 1-hourly time-averaged 2D surface field. Sourced from GEOSFP\_A1.U10M. Default 3.0: typical 10-m wind component magnitude; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean \|U10M\| 2.5 m/s (sign arbitrary: the mean is near zero). |
| `V10M` | `m/s` | `3.0` | Northward wind at 10m above the displacement height (m/s). 1-hourly time-averaged 2D surface field. Sourced from GEOSFP\_A1.V10M. Default 3.0: typical 10-m wind component magnitude; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean \|V10M\| 2.6 m/s (sign arbitrary: the mean is near zero). |
| `PBLH` | `m` | `1000.0` | Planetary boundary layer height (m). 1-hourly time-averaged 2D field. Sourced from GEOSFP\_A1.PBLH. Default 1000.0: typical continental boundary-layer height (daytime 1-2 km, night a few hundred m); GEOS-FP 4x5 CONUS mean is 680 m. |
| `PRECTOT` | `kg/m^2/s` | `3e-05` | Total precipitation rate (kg m⁻² s⁻¹). 1-hourly time-averaged 2D field (large-scale plus convective). Sourced from GEOSFP\_A1.PRECTOT. Default 3e-05: about 2.6 mm/day, the order of the US annual-mean precipitation (1 mm/day = 1.16e-5 kg/m^2/s); GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 4.1e-5. |
| `PRECANV` | `kg/m^2/s` | `1e-06` | Anvil precipitation rate (kg m⁻² s⁻¹). 1-hourly time-averaged 2D field. Sourced from GEOSFP\_A1.PRECANV. Default 1e-06: anvil precipitation is a small part of the total; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 1.3e-6. |
| `SLP` | `hPa` | `1013.0` | Sea-level pressure (hPa). 1-hourly time-averaged 2D field. Sourced from GEOSFP\_A1.SLP. Default 1013.0: standard sea-level pressure 1013.25 hPa; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 1020 hPa. Declared in hPa, as the GEOS-Chem-processed GEOS-FP files store pressures and as PS is declared; the loader returns raw file values. |
| `TS` | `K` | `288.0` | Surface skin temperature (K). 1-hourly time-averaged 2D field. Sourced from GEOSFP\_A1.TS. Default 288.0: global-mean surface skin temperature; GEOS-FP 4x5 CONUS mean is 286 K. |
| `CLDTOT` | `1` | `0.6` | Total cloud fraction (dimensionless, 0–1). 1-hourly time-averaged 2D field. Sourced from GEOSFP\_A1.CLDTOT. Default 0.6: global-mean total cloud cover is about 0.6-0.7; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 0.57. |
| `SWGDN` | `W/m^2` | `250.0` | Incident shortwave flux at the ground (W m⁻²). 1-hourly time-averaged 2D field. Sourced from GEOSFP\_A1.SWGDN. Default 250.0: typical surface downward shortwave flux (daily mean \~200, noon \~800 W/m^2); GEOS-FP 4x5 CONUS hourly mean is 262 W/m^2. |
| `TROPP_H` | `hPa` | `200.0` | Tropopause pressure using the thermal definition (hPa). 1-hourly time-averaged 2D field. Sourced from GEOSFP\_A1.TROPP\_H. Default 200.0: mid-latitude thermal tropopause near 200 hPa (about 100 hPa in the tropics, 300 hPa at the poles); the 4x5 file's thermal tropopause TROPPT has CONUS mean 189 hPa. Declared in hPa, as the GEOS-Chem-processed GEOS-FP files store pressures and as PS is declared; the loader returns raw file values. |
| `FRSEAICE` | `1` | `0.05` | Sea ice area fraction (dimensionless, 0–1). 1-hourly time-averaged 2D field. Sourced from GEOSFP\_A1.FRSEAICE. Default 0.05: a nonzero scale for a field that is zero away from polar oceans: about 7% of the world ocean is ice-covered on average; the 4x5 CONUS box is ice-free except the Great Lakes (mean 0.001, 0.008 where nonzero). |
| `GWETTOP` | `1` | `0.7` | Topsoil moisture (volumetric, dimensionless). 1-hourly time-averaged 2D field. Sourced from GEOSFP\_A1.GWETTOP. Default 0.7: moderately moist topsoil (0 = dry, 1 = saturated); GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 0.77. |
| `LAI` | `1` | `1.0` | Leaf area index (m² leaf per m² ground, dimensionless). 1-hourly time-averaged 2D field. Sourced from GEOSFP\_A1.LAI. Default 1.0: spring vegetated-land leaf area index (crops/grass \~1-3 in summer, forest \~4-6); GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 0.94, 1.1 where nonzero. |
| `USTAR` | `m/s` | `0.3` | Surface friction velocity (m/s). 1-hourly time-averaged 2D field. Sourced from GEOSFP\_A1.USTAR. Default 0.3: typical surface friction velocity; GEOS-FP 4x5 CONUS mean is 0.34 m/s. |
| `Z0M` | `m` | `0.5` | Surface roughness length for momentum (m). 1-hourly time-averaged 2D field. Sourced from GEOSFP\_A1.Z0M. Default 0.5: typical land momentum roughness length (crops/grass \~0.1 m, forest \~1 m); GEOS-FP 4x5 CONUS median is 0.43 m. |
| `U` | `m/s` | `10.0` | Eastward wind component (m/s). 3-hourly time-averaged 3D field. Cell-center staggered in y and z; x-edge-staggered (lon-edge aligned, de-staggered by runtime). Sourced from GEOSFP\_A3dyn.U. Coupled to MeanWind.v\_lon via GEOSFPCoupler/couple2. Clamp extrapolation. Default 10.0: typical mid-latitude westerly wind speed; GEOS-FP 4x5 CONUS mean \|U\| over all levels is 9.2 m/s. |
| `V` | `m/s` | `5.0` | Northward wind component (m/s). 3-hourly time-averaged 3D field. y-edge-staggered (lat-edge aligned, de-staggered by runtime). Sourced from GEOSFP\_A3dyn.V. Coupled to MeanWind.v\_lat via GEOSFPCoupler/couple2. Clamp extrapolation. Default 5.0: typical meridional wind magnitude; GEOS-FP 4x5 CONUS mean \|V\| over all levels is 5.5 m/s (sign is arbitrary: the mean is near zero). |
| `OMEGA` | `Pa/s` | `0.05` | Vertical pressure velocity (Pa/s). 3-hourly time-averaged 3D field. z-edge-staggered (lev-interface aligned, de-staggered by runtime). Sourced from GEOSFP\_A3dyn.OMEGA. Coupled to MeanWind.v\_lev via GEOSFPCoupler/couple2. Zero extrapolation (extrapolate\_type=0.0) to prevent spurious vertical mass transport. Default 0.05: typical large-scale pressure vertical velocity magnitude (w \~ 0.5 cm/s; omega = -rho\*g\*w); GEOS-FP 4x5 CONUS mean \|OMEGA\| is 0.046 Pa/s (positive, i.e. weak subsidence). |
| `RH` | `1` | `0.5` | Relative humidity with respect to liquid water (dimensionless, 0–1). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3dyn.RH. Clamp extrapolation. Default 0.5: typical lower-tropospheric relative humidity as a fraction; GEOS-FP 4x5 CONUS mean is 0.72 at the surface level and 0.42 at level 20. |
| `DTRAIN` | `kg/m^2/s` | `0.0002` | Detrainment of cloud mass (kg m⁻² s⁻¹). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3dyn.DTRAIN. Clamp extrapolation. Default 0.0002: typical detrainment where convection is active; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 4e-4, level 10-20 means 2-3e-4 (zero outside convection). |
| `CLOUD` | `1` | `0.05` | 3D cloud fraction (dimensionless, 0–1). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3cld.CLOUD. Clamp extrapolation. Default 0.05: typical layer cloud fraction (column total cloud cover is \~0.6, spread over many levels); GEOS-FP 4x5 CONUS mean over the lowest 20 levels is \~0.04. |
| `QI` | `kg/kg` | `2e-06` | Mass fraction of cloud ice water (kg/kg). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3cld.QI. Clamp extrapolation. Default 2e-06: cloud ice where present; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 2.2e-6 (upper-tropospheric levels near 7e-6). |
| `QL` | `kg/kg` | `1e-05` | Mass fraction of cloud liquid water (kg/kg). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3cld.QL. Clamp extrapolation. Default 1e-05: cloud liquid where present; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 7.8e-6, level 10 mean 1.3e-5. |
| `OPTDEPTH` | `1` | `1.0` | Grid-mean cloud optical depth at visible wavelengths (dimensionless). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3cld.OPTDEPTH. Clamp extrapolation. Default 1.0: layer cloud optical depth where cloudy; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 1.6. |
| `TAUCLI` | `1` | `0.2` | Optical thickness of convective ice cloud (dimensionless). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3cld.TAUCLI. Clamp extrapolation. Default 0.2: layer ice-cloud optical depth where present; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 0.25. |
| `TAUCLW` | `1` | `1.0` | Optical thickness of convective liquid cloud (dimensionless). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3cld.TAUCLW. Clamp extrapolation. Default 1.0: layer liquid-cloud optical depth where present; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 1.5. |
| `CMFMC` | `kg/m^2/s` | `0.001` | Upward moist convective mass flux (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. The GEOS-Chem-processed files label its units 'kg m-2 s-2'; that is a typo for kg m⁻² s⁻¹, which is how GEOS-Chem uses it (convection\_mod, CMFMC\*SDT is a mass per area). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3mstE.CMFMC. Clamp extrapolation. Default 0.001: convective updraft mass flux at mid-troposphere where convection is active; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 1.7e-3, level 10 mean 1.8e-3. |
| `DQRCU` | `kg/kg/s` | `5e-10` | Convective rain production (kg kg⁻¹ s⁻¹). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3mstC.DQRCU. Clamp extrapolation. Default 5e-10: convective rain production where active; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 8.6e-10. |
| `DQRLSAN` | `kg/kg/s` | `5e-09` | Large-scale rain and snow production (kg kg⁻¹ s⁻¹). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3mstC.DQRLSAN. Clamp extrapolation. Default 5e-09: large-scale rain and snow production where active; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 5.6e-9. |
| `REEVAPCN` | `kg/kg/s` | `3e-10` | Evaporation of precipitating convective condensate (kg kg⁻¹ s⁻¹). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3mstC.REEVAPCN. Clamp extrapolation. Default 3e-10: convective re-evaporation where active; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 4.3e-10. |
| `REEVAPLS` | `kg/kg/s` | `3e-09` | Evaporation of precipitating large-scale and anvil condensate (kg kg⁻¹ s⁻¹). The GEOS-Chem-processed files label its units 'kg kg-1' without the per-second; GEOS-Chem uses it as a rate (wetscav\_mod MAKE\_QQ). 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3mstC.REEVAPLS. Clamp extrapolation. Default 3e-09: large-scale re-evaporation where active; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 2.6e-9. |
| `PFICU` | `kg/m^2/s` | `1e-06` | Downward flux of ice precipitation from convection (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3mstE.PFICU. Clamp extrapolation. Default 1e-06: convective ice precipitation flux where present; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 1.0e-6. |
| `PFILSAN` | `kg/m^2/s` | `1e-05` | Downward flux of ice precipitation from large-scale and anvil clouds (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3mstE.PFILSAN. Clamp extrapolation. Default 1e-05: large-scale ice precipitation flux where present; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 1.6e-5. |
| `PFLCU` | `kg/m^2/s` | `1e-05` | Downward flux of liquid precipitation from convection (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3mstE.PFLCU. Clamp extrapolation. Default 1e-05: \~0.9 mm/day of convective rain, the order of mean continental-US convective precipitation (1 mm/day = 1.16e-5 kg/m^2/s); GEOS-FP 4x5 CONUS surface-level mean is 2.3e-6 kg/m^2/s on 2016-04-30. |
| `PFLLSAN` | `kg/m^2/s` | `1e-05` | Downward flux of liquid precipitation from large-scale and anvil clouds (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. 3-hourly time-averaged 3D field. Sourced from GEOSFP\_A3mstE.PFLLSAN. Clamp extrapolation. Default 1e-05: \~0.9 mm/day of large-scale rain, the order of mean continental-US large-scale precipitation (1 mm/day = 1.16e-5 kg/m^2/s); GEOS-FP 4x5 CONUS surface-level mean is 3.6e-5 kg/m^2/s on 2016-04-30. |
| `EFLUX` | `W/m^2` | `70.0` | Latent heat flux from turbulence (W/m^2), positive upward. Time-averaged over 1-hour interval. The moisture counterpart to HFLUX: a boundary-layer scheme needs BOTH to form the VIRTUAL heat flux w'theta\_v' = w'theta'\*(1+0.61\*QV2M) + 0.61\*T2M\*w'q', which is what sets buoyancy and hence the Monin-Obukhov length and the convective velocity scale. HFLUX alone drops the moisture term and systematically under-predicts instability over moist surfaces. Default 70.0: upward latent heat flux over land (global mean \~80 W/m^2); GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 72. |
| `HFLUX` | `W/m^2` | `40.0` | Sensible heat flux from turbulence (W/m^2), positive upward. Time-averaged over 1-hour interval. Needed together with TS and USTAR to form the Monin-Obukhov length L = -rho\_air\*Cp\*Ts\*u\_star^3/(vK\*g\*HFLUX), the stability input to Wesley (1989) dry deposition — see AtmosphericDeposition.jl ext/EarthSciDataExt.jl couple2(DryDepositionGasCoupler, GEOSFPCoupler). Default 40.0: typical upward surface sensible heat flux over land; GEOS-FP 4x5 CONUS mean is 42 W/m^2. |

## Observed

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `w_time_I3` | `1` |  | TIME INTERPOLATION weight in \[0,1) for the I3 cadence: the fractional position of the current simulation time t within its bracketing pair of I3 records, w = frac((t - t\_interp\_ref\_I3)/dt\_interp\_I3). Because it reads the simulation clock `t` it is CONTINUOUS (per-step): w ramps 0-\>1 across each cadence interval and resets to 0 at the next record, so a consumer blending the two bracketing fields as (1 - w)\*F0 + w\*F1 varies smoothly between records instead of stepping.

Mirrors era5\_single.esm's w\_time; see t\_interp\_ref\_I3 for why GEOS-FP needs three of these and ERA5 only one. |
| `w_time_A3` | `1` |  | TIME INTERPOLATION weight in \[0,1) for the A3 cadence: the fractional position of the current simulation time t within its bracketing pair of A3dyn/A3cld/A3mstC/A3mstE records, w = frac((t - t\_interp\_ref\_A3)/dt\_interp\_A3). Because it reads the simulation clock `t` it is CONTINUOUS (per-step): w ramps 0-\>1 across each cadence interval and resets to 0 at the next record, so a consumer blending the two bracketing fields as (1 - w)\*F0 + w\*F1 varies smoothly between records instead of stepping.

Mirrors era5\_single.esm's w\_time; see t\_interp\_ref\_A3 for why GEOS-FP needs three of these and ERA5 only one. |
| `w_time_A1` | `1` |  | TIME INTERPOLATION weight in \[0,1) for the A1 cadence: the fractional position of the current simulation time t within its bracketing pair of A1 records, w = frac((t - t\_interp\_ref\_A1)/dt\_interp\_A1). Because it reads the simulation clock `t` it is CONTINUOUS (per-step): w ramps 0-\>1 across each cadence interval and resets to 0 at the next record, so a consumer blending the two bracketing fields as (1 - w)\*F0 + w\*F1 varies smoothly between records instead of stepping.

Mirrors era5\_single.esm's w\_time; see t\_interp\_ref\_A1 for why GEOS-FP needs three of these and ERA5 only one. |
| `P` | `Pa` |  | Atmospheric pressure at hybrid level lev (Pa): P = Ap(lev) + Bp(lev)\*pa\_per\_hpa\*PS. Ap \[Pa\] and Bp \[dimensionless\] are the GEOS-FP 72-level (73-edge) hybrid sigma-pressure coefficients, evaluated at the 1-based level index lev by piecewise-linear interpolation (the `linear` template of esm:std/interp.esm, the pure-AST form of interp.linear, over the integer level axis 1..73; lev=1 -\> surface \~ PS, lev=73 -\> \~1 Pa). PS is the surface pressure from the GEOSFP\_I3 loader subsystem, in hPa as the files store it; pa\_per\_hpa converts it to Pa. Uses interp.linear with inline const coefficient arrays (the tree-walk-native form, as fastjx.esm does) rather than a table\_lookup over top-level function\_tables, because the runtime evaluator does not lower/evaluate table\_lookup. |
| `Tv` | `K` |  | Virtual temperature at pressure level (K). Tv = T × (1 + 0.61 × QV), where T is air temperature and QV is specific humidity. Used in geopotential height calculation Z\_agl (which is omitted due to gt-p3ep(lookup); see reference.notes). |
| `Tv_sfc` | `K` |  | Near-surface virtual temperature at 2m (K). Tv\_sfc = T2M × (1 + 0.61 × QV2M). Used in layer-mean virtual temperature Tv̄. |
| `Tv_bar` | `K` |  | Layer-mean virtual temperature (K). Tv̄ = 0.5 × (Tv + Tv\_sfc). Used in Z\_agl hypsometric height calculation (omitted; see reference.notes). |
| `δxδlon` | `m/rad` |  | Coordinate metric: x-distance per unit longitude (m rad⁻¹). δxδlon = lon2m × cos(lat) where lon2m = 40075×10³/(2π) ≈ 6378134.3 m rad⁻¹. Emitted only in lat/lon coordinate domains. |
| `δyδlat` | `m/rad` |  | Coordinate metric: y-distance per unit latitude (m rad⁻¹). δyδlat = lat2meters = 111.32×10³×(180/π) ≈ 6378166.0 m rad⁻¹. Constant. Emitted only in lat/lon coordinate domains. |

## Observed expressions

$$
w_{time\,I3} = \frac{t - t_{interp\,ref\,I3}}{dt_{interp\,I3}} - \mathrm{floor}\left(\frac{t - t_{interp\,ref\,I3}}{dt_{interp\,I3}}\right)
$$
_TIME INTERPOLATION weight in \[0,1) for the I3 cadence: the fractional position of the current simulation time t within its bracketing pair of I3 records, w = frac((t - t\_interp\_ref\_I3)/dt\_interp\_I3). Because it reads the simulation clock `t` it is CONTINUOUS (per-step): w ramps 0-\>1 across each cadence interval and resets to 0 at the next record, so a consumer blending the two bracketing fields as (1 - w)\*F0 + w\*F1 varies smoothly between records instead of stepping.

Mirrors era5\_single.esm's w\_time; see t\_interp\_ref\_I3 for why GEOS-FP needs three of these and ERA5 only one._

$$
w_{time\,A3} = \frac{t - t_{interp\,ref\,A3}}{dt_{interp\,A3}} - \mathrm{floor}\left(\frac{t - t_{interp\,ref\,A3}}{dt_{interp\,A3}}\right)
$$
_TIME INTERPOLATION weight in \[0,1) for the A3 cadence: the fractional position of the current simulation time t within its bracketing pair of A3dyn/A3cld/A3mstC/A3mstE records, w = frac((t - t\_interp\_ref\_A3)/dt\_interp\_A3). Because it reads the simulation clock `t` it is CONTINUOUS (per-step): w ramps 0-\>1 across each cadence interval and resets to 0 at the next record, so a consumer blending the two bracketing fields as (1 - w)\*F0 + w\*F1 varies smoothly between records instead of stepping.

Mirrors era5\_single.esm's w\_time; see t\_interp\_ref\_A3 for why GEOS-FP needs three of these and ERA5 only one._

$$
w_{time\,A1} = \frac{t - t_{interp\,ref\,A1}}{dt_{interp\,A1}} - \mathrm{floor}\left(\frac{t - t_{interp\,ref\,A1}}{dt_{interp\,A1}}\right)
$$
_TIME INTERPOLATION weight in \[0,1) for the A1 cadence: the fractional position of the current simulation time t within its bracketing pair of A1 records, w = frac((t - t\_interp\_ref\_A1)/dt\_interp\_A1). Because it reads the simulation clock `t` it is CONTINUOUS (per-step): w ramps 0-\>1 across each cadence interval and resets to 0 at the next record, so a consumer blending the two bracketing fields as (1 - w)\*F0 + w\*F1 varies smoothly between records instead of stepping.

Mirrors era5\_single.esm's w\_time; see t\_interp\_ref\_A1 for why GEOS-FP needs three of these and ERA5 only one._

$$
P = \mathrm{linear}\left(table=\mathrm{const}\left(\right), axis=\mathrm{const}\left(\right), x=lev, n=73\right) + \mathrm{linear}\left(table=\mathrm{const}\left(\right), axis=\mathrm{const}\left(\right), x=lev, n=73\right) \cdot pa_{per\,hpa} \cdot PS
$$
_Atmospheric pressure at hybrid level lev (Pa): P = Ap(lev) + Bp(lev)\*pa\_per\_hpa\*PS. Ap \[Pa\] and Bp \[dimensionless\] are the GEOS-FP 72-level (73-edge) hybrid sigma-pressure coefficients, evaluated at the 1-based level index lev by piecewise-linear interpolation (the `linear` template of esm:std/interp.esm, the pure-AST form of interp.linear, over the integer level axis 1..73; lev=1 -\> surface \~ PS, lev=73 -\> \~1 Pa). PS is the surface pressure from the GEOSFP\_I3 loader subsystem, in hPa as the files store it; pa\_per\_hpa converts it to Pa. Uses interp.linear with inline const coefficient arrays (the tree-walk-native form, as fastjx.esm does) rather than a table\_lookup over top-level function\_tables, because the runtime evaluator does not lower/evaluate table\_lookup._

$$
Tv = T \cdot \left(1.0 + 0.61 \cdot QV\right)
$$
_Virtual temperature at pressure level (K). Tv = T × (1 + 0.61 × QV), where T is air temperature and QV is specific humidity. Used in geopotential height calculation Z\_agl (which is omitted due to gt-p3ep(lookup); see reference.notes)._

$$
Tv_{sfc} = T2M \cdot \left(1.0 + 0.61 \cdot QV2M\right)
$$
_Near-surface virtual temperature at 2m (K). Tv\_sfc = T2M × (1 + 0.61 × QV2M). Used in layer-mean virtual temperature Tv̄._

$$
Tv_{bar} = 0.5 \cdot \left(Tv + Tv_{sfc}\right)
$$
_Layer-mean virtual temperature (K). Tv̄ = 0.5 × (Tv + Tv\_sfc). Used in Z\_agl hypsometric height calculation (omitted; see reference.notes)._

$$
δxδlon = \mathrm{const}\left(\right) \cdot \cos\left(lat\right)
$$
_Coordinate metric: x-distance per unit longitude (m rad⁻¹). δxδlon = lon2m × cos(lat) where lon2m = 40075×10³/(2π) ≈ 6378134.3 m rad⁻¹. Emitted only in lat/lon coordinate domains._

$$
δyδlat = \mathrm{const}\left(\right)
$$
_Coordinate metric: y-distance per unit latitude (m rad⁻¹). δyδlat = lat2meters = 111.32×10³×(180/π) ≈ 6378166.0 m rad⁻¹. Constant. Emitted only in lat/lon coordinate domains._

## Raw .esm

<details><summary>Raw .esm JSON (this component)</summary>

```json
{
  "expression_template_imports": [
    {
      "ref": "esm:std/interp.esm",
      "only": [
        "linear"
      ]
    }
  ],
  "reference": {
    "notes": "This is the regridding-model half of the pure-IO loader migration (RFC pure-io-data-loaders §6/§7; esm-3nc.1 era5/wrf pattern, bead esm-3nc.2). The pre-migration geosfp.esm carried both the GEOSFP coupler model AND seven co-located data_loaders blocks (six grid loaders GEOSFP_A1/A3cld/A3dyn/A3mstC/A3mstE/I3 plus a GEOSFP_hybrid_coefs kind:lookup table). The six grid loaders became, at 0.7.0, pure-I/O files referenced as subsystems under their ORIGINAL names (GEOSFP_A1 … GEOSFP_I3 → ./geosfp_<coll>_loader.esm). At esm 1.0.0 they are six `data_sources` entries in THIS file under those same names — a data source is not a component, so it neither needs nor may be a subsystem — and every observed expression GEOSFP_<coll>.<var> keeps resolving unchanged. The GEOSFP_hybrid_coefs lookup became the top-level function_tables geosfp_Ap_pa and geosfp_Bp (kind:lookup is no longer a valid DataLoader kind in esm 0.6.0).\n\nReprojection (RFC §6 step 2): every loader's grid.crs.projection is 'longlat' (geographic WGS84), so the reprojection rule selected by convention is ESD reprojection/longlat.esm (esd-47z.1) — the IDENTITY transform (a no-op for an unprojected grid).\n\nRegridding (RFC §6 step 3 / §5.2): declared per variable in the model `regrid` block. The A3dyn C-grid wind components U (x-edge), V (y-edge), OMEGA (z-edge interface) are staggered → B-spline interpolating regridder (ESD regridding/bspline_regrid.esm, esd-47z.3); every other consumed loader field (all A1/A3cld/A3mstC/A3mstE/I3 fields and A3dyn RH/DTRAIN) is cell-centered → conservative area-weighted overlap join (ESD regridding/conservative_regrid_overlap_join.esm). OMEGA's upstream zero-extrapolation (extrapolate_type=0.0) has no schema field and is documented in the A3dyn loader metadata.\n\nMeanWind coupling: the re-exposed top-level GEOSFP.U/V/OMEGA observeds preserve the couple2 contract (GEOSFP.U/V/OMEGA → MeanWind v_lon/v_lat/v_lev).\n\nsource_ref: EarthSciData.jl@830435a065f27e99f10bba91107ca1730322cc6b:src/geosfp.jl:410\n\nUpstream GEOSFP(domain, domaininfo; name=:GEOSFP, stream=true, spatial_interp=:linear) creates an MTK System with:\n  - @parameters: lon/lat (rad) and lev (1) from pvars(domaininfo); t_ref (s)\n  - For every varname in every GEOSFPFileSet collection (A1/A3cld/A3dyn/A3mstC/A3mstE/I3),\n    one DataSetInterpolator and one observed equation via create_interp_equation (uses interp_unsafe)\n  - Coordinate mapping: lon/lat in radians (loadmetadata converts from degrees); lev=1..72\n  - Staggering: geosfp_staggering() returns:\n      A3dyn/U   → (true, false, false)  # x-staggered (lon edges)\n      A3dyn/V   → (false, true, false)  # y-staggered (lat edges)\n      A3dyn/OMEGA → (false, false, true)  # z-staggered (lev interfaces)\n      all others → (false, false, false) # cell-centered\n  - Extrapolation: OMEGA uses zero extrapolation (extrapolate_type=0.0); all others use Flat() (clamp)\n  - Hybrid pressure: P ~ P_unit * Ap(lev) + Bp(lev) * I3₊PS\n    where Ap/Bp are DataInterpolations.LinearInterpolation tables indexed 1:73\n    (lev=1 → surface ≈ PS, lev=73 → 1 Pa). Encoded as the top-level function_tables geosfp_Ap_pa (Pa) and geosfp_Bp (dimensionless); P is observed = table_lookup(geosfp_Ap_pa, lev) + table_lookup(geosfp_Bp, lev) * GEOSFP_I3.PS.\n  - Virtual temperature: Tv ~ T * (1 + 0.61 * QV); Tv_sfc ~ T2M * (1 + 0.61 * QV2M)\n  - Layer-mean virtual temp: Tv̄ ~ 0.5 * (Tv + Tv_sfc)\n  - Coordinate metrics (lat/lon domain only): δxδlon ~ lon2m * cos(lat); δyδlat ~ lat2meters\n  - discrete_events: build_interp_event fires at each file collection boundary to reload buffers\n  - metadata: Dict(CoupleType => GEOSFPCoupler, SysDomainInfo => domaininfo)\n  - couple2 with MeanWindCoupler: maps GEOSFP.A3dyn₊U/V/OMEGA → MeanWind v_lon/v_lat/v_lev\n\ngt-p3ep resolution: the @register_symbolic interp_unsafe pattern for all file-variable equations is replaced by the data_loaders §8 mechanism (GEOSFP_A1.*, GEOSFP_A3*.*, GEOSFP_I3.* references). The Ap/Bp hybrid coordinate tables — formerly the GEOSFP_hybrid_coefs (kind: lookup) data loader, a kind removed in the 0.6.0 hard break — are now the top-level function_tables geosfp_Ap_pa and geosfp_Bp, resolving the fixed-table lookup gap for P.\n\ngt-6ohw gap (DataInterpolations.derivative): δPδlev and δZδlev require the symbolic derivative of Ap(lev) and Bp(lev) with respect to lev (via DataInterpolations.derivative), which is not yet representable in the ESM expression language. These variables are omitted. When gt-6ohw is resolved:\n  δPδlev (Pa): d(P)/d(lev) = d(Ap(lev))/d(lev) + d(Bp(lev))/d(lev) * PS\n    For the linear interpolation with unit spacing: d(Ap)/d(lev) at integer lev n = Ap[n+1]-Ap[n]\n    The upstream code uses: expand_derivatives(Differential(lev)(P_unit * Ap(lev) + Bp(lev) * PS))\n  δZδlev (m): d(Z_agl)/d(lev) — requires Pmid = P_unit*Ap(lev+0.5)+Bp(lev+0.5)*PS (gt-p3ep(lookup)\n    with lev+0.5 offset) and derivatives of Ap/Bp at lev+0.5 (gt-6ohw). Both gaps must be resolved.\n\nZ_agl gap (gt-p3ep(lookup)): Z_agl = (Rd * Tv̄ / g) * log(PS / Pmid) where\n  Pmid = P_unit * Ap(lev+0.5) + Bp(lev+0.5) * PS\n  Evaluating Ap and Bp at the fractional level lev+0.5 is an offset-indexed lookup (gt-p3ep(lookup))\n  not yet representable in the ESM expression language. Z_agl is omitted; when gt-p3ep(lookup) is\n  resolved, add:\n    Pmid = table_lookup(geosfp_Ap_pa, lev+0.5) + table_lookup(geosfp_Bp, lev+0.5) * GEOSFP_I3.PS\n    Z_agl = (287.05 * Tv̄ / 9.80665) * log(I3₊PS / Pmid)\n\nUpstream test values at (-155.7°, 39.1°) for domain '4x5' (EarthSciData.jl test/geosfp_test.jl):\n  P at lev=[1,2,3,71,72,73]: [102340.38, 101572.77, 100805.17, 2.0, 1.5, 1.0] Pa\n  OMEGA at lev=[0.5,1,1.5,2,35,70,72.5]: [0.0, -0.00385, -0.00770, -0.00652, 1.12e-5, 0.0, 0.0] Pa/s\n  Z_agl at various levels: 63.38 m (lev=1.5) to 80132.64 m (lev=72.5)\n\nDomain notes: the default domain '0.25x0.3125' is the native GEOS-FP global grid. Regional and coarser domains (e.g. '4x5', '0.25x0.3125_NA', '2x2.5') change the URL prefix GEOS_{domain}/GEOS_FP/ and the filename suffix. The transformed domain in the filename replaces dots with nothing and underscores with dots: '0.25x0.3125_NA' → '025x03125.NA'. This ESM documents the default 0.25x0.3125 global domain."
  },
  "tolerance": {
    "rel": 1e-06
  },
  "variables": {
    "lon": {
      "type": "parameter",
      "units": "rad",
      "default": 0.0,
      "description": "Longitude of the model grid point (radians). Coupled to the simulation domain's longitude coordinate via param_to_var. Used for GEOSFP data spatial interpolation."
    },
    "lat": {
      "type": "parameter",
      "units": "rad",
      "default": 0.0,
      "description": "Latitude of the model grid point (radians). Coupled to the simulation domain's latitude coordinate via param_to_var. Used for GEOSFP data spatial interpolation."
    },
    "lev": {
      "type": "parameter",
      "units": "1",
      "default": 1.0,
      "description": "Hybrid vertical level index (dimensionless, 1-based). lev=1 is the bottom interface (P≈PS, near-surface); lev=73 is the top interface (P≈1 Pa). Layer centers are at lev=1.5, 2.5, ..., 72.5. Interpolation within the Ap/Bp tables is linear with unit spacing."
    },
    "t_ref": {
      "type": "parameter",
      "units": "s",
      "default": 0.0,
      "description": "Reference epoch (seconds since the Julia DateTime epoch) from which the GEOS-FP file time axis is offset. Set from DomainInfo.get_tref(domaininfo) at construction time."
    },
    "t_interp_ref_I3": {
      "type": "parameter",
      "units": "s",
      "default": 0.0,
      "description": "TIME INTERPOLATION (loader records_per_sample=2), I3 cadence. Simulation-clock time (s) of any cadence anchor of the I3 (instantaneous 3-hourly: T, QV, PS) collection — i.e. a time at which a fresh record lands, so the interpolation weight w_time_I3 is exactly 0 there. Together with dt_interp_I3 it locates the current time within its bracketing record pair WITHOUT the runtime injecting timestamps.\n\nGEOS-FP's collections are NOT co-phased, which is why this model carries THREE independent (ref, dt) pairs rather than era5_single.esm's single one: the native records sit at 00:00, 03:00, ... UTC The default assumes the run clock has t=0 at 00:00 UTC of the file's day; a runner whose t=0 is elsewhere must offset it."
    },
    "dt_interp_I3": {
      "type": "parameter",
      "units": "s",
      "default": 10800.0,
      "description": "TIME INTERPOLATION: the I3 cadence step (s) between the two bracketing records — I3 is 3-hourly, so 10800. Must equal the EarthSciIO LoaderTemporal.frequency the provider brackets on, so this model's weight phase agrees with which two records the provider actually loaded."
    },
    "w_time_I3": {
      "type": "unknown",
      "units": "1",
      "description": "TIME INTERPOLATION weight in [0,1) for the I3 cadence: the fractional position of the current simulation time t within its bracketing pair of I3 records, w = frac((t - t_interp_ref_I3)/dt_interp_I3). Because it reads the simulation clock `t` it is CONTINUOUS (per-step): w ramps 0->1 across each cadence interval and resets to 0 at the next record, so a consumer blending the two bracketing fields as (1 - w)*F0 + w*F1 varies smoothly between records instead of stepping.\n\nMirrors era5_single.esm's w_time; see t_interp_ref_I3 for why GEOS-FP needs three of these and ERA5 only one."
    },
    "t_interp_ref_A3": {
      "type": "parameter",
      "units": "s",
      "default": 5400.0,
      "description": "TIME INTERPOLATION (loader records_per_sample=2), A3 cadence. Simulation-clock time (s) of any cadence anchor of the A3dyn/A3cld/A3mstC/A3mstE (3-hourly time-AVERAGED: U, V, OMEGA, RH, DTRAIN, ...) collection — i.e. a time at which a fresh record lands, so the interpolation weight w_time_A3 is exactly 0 there. Together with dt_interp_A3 it locates the current time within its bracketing record pair WITHOUT the runtime injecting timestamps.\n\nGEOS-FP's collections are NOT co-phased, which is why this model carries THREE independent (ref, dt) pairs rather than era5_single.esm's single one: the native records sit at 01:30, 04:30, ... UTC — the mid-points of the 3 h averaging windows The default assumes the run clock has t=0 at 00:00 UTC of the file's day; a runner whose t=0 is elsewhere must offset it."
    },
    "dt_interp_A3": {
      "type": "parameter",
      "units": "s",
      "default": 10800.0,
      "description": "TIME INTERPOLATION: the A3 cadence step (s) between the two bracketing records — A3dyn/A3cld/A3mstC/A3mstE is 3-hourly, so 10800. Must equal the EarthSciIO LoaderTemporal.frequency the provider brackets on, so this model's weight phase agrees with which two records the provider actually loaded."
    },
    "w_time_A3": {
      "type": "unknown",
      "units": "1",
      "description": "TIME INTERPOLATION weight in [0,1) for the A3 cadence: the fractional position of the current simulation time t within its bracketing pair of A3dyn/A3cld/A3mstC/A3mstE records, w = frac((t - t_interp_ref_A3)/dt_interp_A3). Because it reads the simulation clock `t` it is CONTINUOUS (per-step): w ramps 0->1 across each cadence interval and resets to 0 at the next record, so a consumer blending the two bracketing fields as (1 - w)*F0 + w*F1 varies smoothly between records instead of stepping.\n\nMirrors era5_single.esm's w_time; see t_interp_ref_A3 for why GEOS-FP needs three of these and ERA5 only one."
    },
    "t_interp_ref_A1": {
      "type": "parameter",
      "units": "s",
      "default": 1800.0,
      "description": "TIME INTERPOLATION (loader records_per_sample=2), A1 cadence. Simulation-clock time (s) of any cadence anchor of the A1 (hourly time-AVERAGED: PBLH, T2M, U10M, SWGDN, ...) collection — i.e. a time at which a fresh record lands, so the interpolation weight w_time_A1 is exactly 0 there. Together with dt_interp_A1 it locates the current time within its bracketing record pair WITHOUT the runtime injecting timestamps.\n\nGEOS-FP's collections are NOT co-phased, which is why this model carries THREE independent (ref, dt) pairs rather than era5_single.esm's single one: the native records sit at 00:30, 01:30, ... UTC — the mid-points of the 1 h averaging windows The default assumes the run clock has t=0 at 00:00 UTC of the file's day; a runner whose t=0 is elsewhere must offset it."
    },
    "dt_interp_A1": {
      "type": "parameter",
      "units": "s",
      "default": 3600.0,
      "description": "TIME INTERPOLATION: the A1 cadence step (s) between the two bracketing records — A1 is hourly, so 3600. Must equal the EarthSciIO LoaderTemporal.frequency the provider brackets on, so this model's weight phase agrees with which two records the provider actually loaded."
    },
    "w_time_A1": {
      "type": "unknown",
      "units": "1",
      "description": "TIME INTERPOLATION weight in [0,1) for the A1 cadence: the fractional position of the current simulation time t within its bracketing pair of A1 records, w = frac((t - t_interp_ref_A1)/dt_interp_A1). Because it reads the simulation clock `t` it is CONTINUOUS (per-step): w ramps 0->1 across each cadence interval and resets to 0 at the next record, so a consumer blending the two bracketing fields as (1 - w)*F0 + w*F1 varies smoothly between records instead of stepping.\n\nMirrors era5_single.esm's w_time; see t_interp_ref_A1 for why GEOS-FP needs three of these and ERA5 only one."
    },
    "T": {
      "type": "parameter",
      "units": "K",
      "default": 250.0,
      "description": "Air temperature (K). 3-hourly instantaneous 3D field on the GEOS-FP hybrid pressure levels. Sourced from GEOSFP_I3.T. Used in virtual temperature calculation Tv = T * (1 + 0.61*QV). Default 250.0: column-typical air temperature; GEOS-FP 4x5 CONUS mean over all 72 levels is 246 K (286 K at the surface, ~210 K near the tropopause).",
      "update": {
        "kind": "data",
        "source": "GEOSFP_I3",
        "from": {
          "file_variable": "T",
          "description": "Air temperature (K). 3-hourly instantaneous 3D field at hybrid pressure levels. Clamp extrapolation."
        }
      }
    },
    "QV": {
      "type": "parameter",
      "units": "kg/kg",
      "default": 0.005,
      "description": "Specific humidity of water vapor (kg/kg). 3-hourly instantaneous 3D field. Sourced from GEOSFP_I3.QV. Used in virtual temperature calculation. Default 0.005: lower-tropospheric specific humidity; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30: 0.0074 at the surface level, 0.0044 at level 10, 0.0015 at level 20 (the column falls to ~1e-6 aloft).",
      "update": {
        "kind": "data",
        "source": "GEOSFP_I3",
        "from": {
          "file_variable": "QV",
          "description": "Specific humidity of water vapor (kg/kg). 3-hourly instantaneous 3D field. Clamp extrapolation."
        }
      }
    },
    "PS": {
      "type": "parameter",
      "units": "hPa",
      "default": 1000.0,
      "description": "Surface pressure (hPa). 3-hourly instantaneous 2D field (no lev dimension). Declared in hPa because that is what the GEOS-FP I3 files store (their PS units attribute is hPa; the CONUS mean is ~961) and the loader returns raw file values. Used in hybrid pressure calculation P = Ap[lev] + Bp[lev]*pa_per_hpa*PS, which converts it to Pa. Sourced from GEOSFP_I3.PS. Default 1000.0: near sea-level surface pressure (standard atmosphere 1013.25 hPa; CONUS GEOS-FP 4x5 mean on 2016-04-30 is 961 hPa because of terrain).",
      "update": {
        "kind": "data",
        "source": "GEOSFP_I3",
        "from": {
          "file_variable": "PS",
          "description": "Surface pressure (hPa, as stored in the file). 3-hourly instantaneous 2D field (lat×lon only, no lev dimension). Used for hybrid pressure calculation P = Ap[lev] + Bp[lev]*pa_per_hpa*PS. Clamp extrapolation."
        }
      }
    },
    "pa_per_hpa": {
      "type": "parameter",
      "units": "Pa/hPa",
      "default": 100.0,
      "description": "Unit conversion from the hPa of the GEOS-FP surface pressure PS to the Pa of the hybrid coefficient Ap and of P (1 hPa = 100 Pa)."
    },
    "T2M": {
      "type": "parameter",
      "units": "K",
      "default": 288.0,
      "description": "Air temperature at 2m above the displacement height (K). 1-hourly time-averaged 2D surface field. Used in near-surface virtual temperature Tv_sfc = T2M * (1 + 0.61*QV2M). Sourced from GEOSFP_A1.T2M. Default 288.0: global-mean near-surface temperature; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 286 K.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "T2M",
          "description": "Air temperature at 2m above displacement height. Time-averaged over 1-hour interval centered at record time."
        }
      }
    },
    "QV2M": {
      "type": "parameter",
      "units": "kg/kg",
      "default": 0.008,
      "description": "Specific humidity at 2m (kg/kg). 1-hourly time-averaged 2D surface field. Used in near-surface virtual temperature Tv_sfc. Sourced from GEOSFP_A1.QV2M. Default 0.008: near-surface specific humidity; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 0.0079.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "QV2M",
          "description": "Specific humidity at 2m above displacement height. Time-averaged over 1-hour interval."
        }
      }
    },
    "U10M": {
      "type": "parameter",
      "units": "m/s",
      "default": 3.0,
      "description": "Eastward wind at 10m above the displacement height (m/s). 1-hourly time-averaged 2D surface field. Sourced from GEOSFP_A1.U10M. Default 3.0: typical 10-m wind component magnitude; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean |U10M| 2.5 m/s (sign arbitrary: the mean is near zero).",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "U10M",
          "description": "Eastward (zonal) wind at 10m above displacement height. Time-averaged over 1-hour interval."
        }
      }
    },
    "V10M": {
      "type": "parameter",
      "units": "m/s",
      "default": 3.0,
      "description": "Northward wind at 10m above the displacement height (m/s). 1-hourly time-averaged 2D surface field. Sourced from GEOSFP_A1.V10M. Default 3.0: typical 10-m wind component magnitude; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean |V10M| 2.6 m/s (sign arbitrary: the mean is near zero).",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "V10M",
          "description": "Northward (meridional) wind at 10m above displacement height. Time-averaged over 1-hour interval."
        }
      }
    },
    "PBLH": {
      "type": "parameter",
      "units": "m",
      "default": 1000.0,
      "description": "Planetary boundary layer height (m). 1-hourly time-averaged 2D field. Sourced from GEOSFP_A1.PBLH. Default 1000.0: typical continental boundary-layer height (daytime 1-2 km, night a few hundred m); GEOS-FP 4x5 CONUS mean is 680 m.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "PBLH",
          "description": "Planetary boundary layer height (m). Time-averaged over 1-hour interval."
        }
      }
    },
    "PRECTOT": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 3e-05,
      "description": "Total precipitation rate (kg m⁻² s⁻¹). 1-hourly time-averaged 2D field (large-scale plus convective). Sourced from GEOSFP_A1.PRECTOT. Default 3e-05: about 2.6 mm/day, the order of the US annual-mean precipitation (1 mm/day = 1.16e-5 kg/m^2/s); GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 4.1e-5.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "PRECTOT",
          "description": "Total precipitation rate (large-scale + convective). Time-averaged over 1-hour interval."
        }
      }
    },
    "PRECANV": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 1e-06,
      "description": "Anvil precipitation rate (kg m⁻² s⁻¹). 1-hourly time-averaged 2D field. Sourced from GEOSFP_A1.PRECANV. Default 1e-06: anvil precipitation is a small part of the total; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 1.3e-6.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "PRECANV",
          "description": "Anvil precipitation rate. Time-averaged over 1-hour interval."
        }
      }
    },
    "SLP": {
      "type": "parameter",
      "units": "hPa",
      "default": 1013.0,
      "description": "Sea-level pressure (hPa). 1-hourly time-averaged 2D field. Sourced from GEOSFP_A1.SLP. Default 1013.0: standard sea-level pressure 1013.25 hPa; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 1020 hPa. Declared in hPa, as the GEOS-Chem-processed GEOS-FP files store pressures and as PS is declared; the loader returns raw file values.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "SLP",
          "description": "Sea-level pressure. Time-averaged over 1-hour interval."
        }
      }
    },
    "TS": {
      "type": "parameter",
      "units": "K",
      "default": 288.0,
      "description": "Surface skin temperature (K). 1-hourly time-averaged 2D field. Sourced from GEOSFP_A1.TS. Default 288.0: global-mean surface skin temperature; GEOS-FP 4x5 CONUS mean is 286 K.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "TS",
          "description": "Surface skin temperature. Time-averaged over 1-hour interval."
        }
      }
    },
    "CLDTOT": {
      "type": "parameter",
      "units": "1",
      "default": 0.6,
      "description": "Total cloud fraction (dimensionless, 0–1). 1-hourly time-averaged 2D field. Sourced from GEOSFP_A1.CLDTOT. Default 0.6: global-mean total cloud cover is about 0.6-0.7; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 0.57.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "CLDTOT",
          "description": "Total cloud fraction (0–1). Time-averaged over 1-hour interval."
        }
      }
    },
    "SWGDN": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 250.0,
      "description": "Incident shortwave flux at the ground (W m⁻²). 1-hourly time-averaged 2D field. Sourced from GEOSFP_A1.SWGDN. Default 250.0: typical surface downward shortwave flux (daily mean ~200, noon ~800 W/m^2); GEOS-FP 4x5 CONUS hourly mean is 262 W/m^2.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "SWGDN",
          "description": "Incident shortwave flux at ground (W m⁻²). Time-averaged over 1-hour interval."
        }
      }
    },
    "TROPP_H": {
      "type": "parameter",
      "units": "hPa",
      "default": 200.0,
      "description": "Tropopause pressure using the thermal definition (hPa). 1-hourly time-averaged 2D field. Sourced from GEOSFP_A1.TROPP_H. Default 200.0: mid-latitude thermal tropopause near 200 hPa (about 100 hPa in the tropics, 300 hPa at the poles); the 4x5 file's thermal tropopause TROPPT has CONUS mean 189 hPa. Declared in hPa, as the GEOS-Chem-processed GEOS-FP files store pressures and as PS is declared; the loader returns raw file values.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "TROPP_H",
          "description": "Tropopause pressure using the thermal definition (hPa, as stored in the file). Time-averaged over 1-hour interval."
        }
      }
    },
    "FRSEAICE": {
      "type": "parameter",
      "units": "1",
      "default": 0.05,
      "description": "Sea ice area fraction (dimensionless, 0–1). 1-hourly time-averaged 2D field. Sourced from GEOSFP_A1.FRSEAICE. Default 0.05: a nonzero scale for a field that is zero away from polar oceans: about 7% of the world ocean is ice-covered on average; the 4x5 CONUS box is ice-free except the Great Lakes (mean 0.001, 0.008 where nonzero).",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "FRSEAICE",
          "description": "Sea ice area fraction (0–1). Time-averaged over 1-hour interval."
        }
      }
    },
    "GWETTOP": {
      "type": "parameter",
      "units": "1",
      "default": 0.7,
      "description": "Topsoil moisture (volumetric, dimensionless). 1-hourly time-averaged 2D field. Sourced from GEOSFP_A1.GWETTOP. Default 0.7: moderately moist topsoil (0 = dry, 1 = saturated); GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 0.77.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "GWETTOP",
          "description": "Topsoil wetness (dimensionless). Time-averaged over 1-hour interval."
        }
      }
    },
    "LAI": {
      "type": "parameter",
      "units": "1",
      "default": 1.0,
      "description": "Leaf area index (m² leaf per m² ground, dimensionless). 1-hourly time-averaged 2D field. Sourced from GEOSFP_A1.LAI. Default 1.0: spring vegetated-land leaf area index (crops/grass ~1-3 in summer, forest ~4-6); GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 0.94, 1.1 where nonzero.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "LAI",
          "description": "Leaf area index (m² m⁻²). Time-averaged over 1-hour interval."
        }
      }
    },
    "USTAR": {
      "type": "parameter",
      "units": "m/s",
      "default": 0.3,
      "description": "Surface friction velocity (m/s). 1-hourly time-averaged 2D field. Sourced from GEOSFP_A1.USTAR. Default 0.3: typical surface friction velocity; GEOS-FP 4x5 CONUS mean is 0.34 m/s.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "USTAR",
          "description": "Surface friction velocity (m/s). Time-averaged over 1-hour interval."
        }
      }
    },
    "Z0M": {
      "type": "parameter",
      "units": "m",
      "default": 0.5,
      "description": "Surface roughness length for momentum (m). 1-hourly time-averaged 2D field. Sourced from GEOSFP_A1.Z0M. Default 0.5: typical land momentum roughness length (crops/grass ~0.1 m, forest ~1 m); GEOS-FP 4x5 CONUS median is 0.43 m.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "Z0M",
          "description": "Surface roughness length for momentum (m). Time-averaged over 1-hour interval."
        }
      }
    },
    "U": {
      "type": "parameter",
      "units": "m/s",
      "default": 10.0,
      "description": "Eastward wind component (m/s). 3-hourly time-averaged 3D field. Cell-center staggered in y and z; x-edge-staggered (lon-edge aligned, de-staggered by runtime). Sourced from GEOSFP_A3dyn.U. Coupled to MeanWind.v_lon via GEOSFPCoupler/couple2. Clamp extrapolation. Default 10.0: typical mid-latitude westerly wind speed; GEOS-FP 4x5 CONUS mean |U| over all levels is 9.2 m/s.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3dyn",
        "from": {
          "file_variable": "U",
          "description": "Eastward wind component (m/s). x-edge-staggered (defined at lon-face centres, i.e. lon edges; de-staggered by runtime). Time-averaged over 3-hour interval. Clamp extrapolation."
        }
      }
    },
    "V": {
      "type": "parameter",
      "units": "m/s",
      "default": 5.0,
      "description": "Northward wind component (m/s). 3-hourly time-averaged 3D field. y-edge-staggered (lat-edge aligned, de-staggered by runtime). Sourced from GEOSFP_A3dyn.V. Coupled to MeanWind.v_lat via GEOSFPCoupler/couple2. Clamp extrapolation. Default 5.0: typical meridional wind magnitude; GEOS-FP 4x5 CONUS mean |V| over all levels is 5.5 m/s (sign is arbitrary: the mean is near zero).",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3dyn",
        "from": {
          "file_variable": "V",
          "description": "Northward wind component (m/s). y-edge-staggered (defined at lat-face centres; de-staggered by runtime). Time-averaged over 3-hour interval. Clamp extrapolation."
        }
      }
    },
    "OMEGA": {
      "type": "parameter",
      "units": "Pa/s",
      "default": 0.05,
      "description": "Vertical pressure velocity (Pa/s). 3-hourly time-averaged 3D field. z-edge-staggered (lev-interface aligned, de-staggered by runtime). Sourced from GEOSFP_A3dyn.OMEGA. Coupled to MeanWind.v_lev via GEOSFPCoupler/couple2. Zero extrapolation (extrapolate_type=0.0) to prevent spurious vertical mass transport. Default 0.05: typical large-scale pressure vertical velocity magnitude (w ~ 0.5 cm/s; omega = -rho*g*w); GEOS-FP 4x5 CONUS mean |OMEGA| is 0.046 Pa/s (positive, i.e. weak subsidence).",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3dyn",
        "from": {
          "file_variable": "OMEGA",
          "description": "Vertical pressure velocity (Pa/s). z-edge-staggered (defined at lev-interface; de-staggered by runtime). Time-averaged over 3-hour interval. Zero-extrapolation (prevents spurious mass transport through surface/top boundary)."
        }
      }
    },
    "RH": {
      "type": "parameter",
      "units": "1",
      "default": 0.5,
      "description": "Relative humidity with respect to liquid water (dimensionless, 0–1). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3dyn.RH. Clamp extrapolation. Default 0.5: typical lower-tropospheric relative humidity as a fraction; GEOS-FP 4x5 CONUS mean is 0.72 at the surface level and 0.42 at level 20.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3dyn",
        "from": {
          "file_variable": "RH",
          "description": "Relative humidity with respect to liquid water (dimensionless, 0–1). Time-averaged over 3-hour interval. Clamp extrapolation."
        }
      }
    },
    "DTRAIN": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 0.0002,
      "description": "Detrainment of cloud mass (kg m⁻² s⁻¹). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3dyn.DTRAIN. Clamp extrapolation. Default 0.0002: typical detrainment where convection is active; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 4e-4, level 10-20 means 2-3e-4 (zero outside convection).",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3dyn",
        "from": {
          "file_variable": "DTRAIN",
          "description": "Cloud detrainment from convective updrafts (kg m⁻² s⁻¹). Time-averaged over 3-hour interval. Clamp extrapolation."
        }
      }
    },
    "CLOUD": {
      "type": "parameter",
      "units": "1",
      "default": 0.05,
      "description": "3D cloud fraction (dimensionless, 0–1). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3cld.CLOUD. Clamp extrapolation. Default 0.05: typical layer cloud fraction (column total cloud cover is ~0.6, spread over many levels); GEOS-FP 4x5 CONUS mean over the lowest 20 levels is ~0.04.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3cld",
        "from": {
          "file_variable": "CLOUD",
          "description": "3D cloud fraction (0–1). Time-averaged over 3-hour interval."
        }
      }
    },
    "QI": {
      "type": "parameter",
      "units": "kg/kg",
      "default": 2e-06,
      "description": "Mass fraction of cloud ice water (kg/kg). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3cld.QI. Clamp extrapolation. Default 2e-06: cloud ice where present; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 2.2e-6 (upper-tropospheric levels near 7e-6).",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3cld",
        "from": {
          "file_variable": "QI",
          "description": "Mass fraction of cloud ice water (kg/kg). Time-averaged over 3-hour interval."
        }
      }
    },
    "QL": {
      "type": "parameter",
      "units": "kg/kg",
      "default": 1e-05,
      "description": "Mass fraction of cloud liquid water (kg/kg). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3cld.QL. Clamp extrapolation. Default 1e-05: cloud liquid where present; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 7.8e-6, level 10 mean 1.3e-5.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3cld",
        "from": {
          "file_variable": "QL",
          "description": "Mass fraction of cloud liquid water (kg/kg). Time-averaged over 3-hour interval."
        }
      }
    },
    "OPTDEPTH": {
      "type": "parameter",
      "units": "1",
      "default": 1.0,
      "description": "Grid-mean cloud optical depth at visible wavelengths (dimensionless). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3cld.OPTDEPTH. Clamp extrapolation. Default 1.0: layer cloud optical depth where cloudy; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 1.6.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3cld",
        "from": {
          "file_variable": "OPTDEPTH",
          "description": "Grid-mean cloud optical depth at visible wavelengths. Time-averaged over 3-hour interval."
        }
      }
    },
    "TAUCLI": {
      "type": "parameter",
      "units": "1",
      "default": 0.2,
      "description": "Optical thickness of convective ice cloud (dimensionless). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3cld.TAUCLI. Clamp extrapolation. Default 0.2: layer ice-cloud optical depth where present; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 0.25.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3cld",
        "from": {
          "file_variable": "TAUCLI",
          "description": "Optical thickness of convective ice cloud. Time-averaged over 3-hour interval."
        }
      }
    },
    "TAUCLW": {
      "type": "parameter",
      "units": "1",
      "default": 1.0,
      "description": "Optical thickness of convective liquid cloud (dimensionless). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3cld.TAUCLW. Clamp extrapolation. Default 1.0: layer liquid-cloud optical depth where present; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 1.5.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3cld",
        "from": {
          "file_variable": "TAUCLW",
          "description": "Optical thickness of convective liquid cloud. Time-averaged over 3-hour interval."
        }
      }
    },
    "CMFMC": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 0.001,
      "description": "Upward moist convective mass flux (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. The GEOS-Chem-processed files label its units 'kg m-2 s-2'; that is a typo for kg m⁻² s⁻¹, which is how GEOS-Chem uses it (convection_mod, CMFMC*SDT is a mass per area). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3mstE.CMFMC. Clamp extrapolation. Default 0.001: convective updraft mass flux at mid-troposphere where convection is active; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 1.7e-3, level 10 mean 1.8e-3.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3mstE",
        "from": {
          "file_variable": "CMFMC",
          "description": "Upward moist convective mass flux (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. The GEOS-Chem-processed files label its units 'kg m-2 s-2'; that is a typo for kg m⁻² s⁻¹, which is how GEOS-Chem uses it (convection_mod, CMFMC*SDT is a mass per area). Time-averaged over 3-hour interval."
        }
      }
    },
    "DQRCU": {
      "type": "parameter",
      "units": "kg/kg/s",
      "default": 5e-10,
      "description": "Convective rain production (kg kg⁻¹ s⁻¹). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3mstC.DQRCU. Clamp extrapolation. Default 5e-10: convective rain production where active; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 8.6e-10.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3mstC",
        "from": {
          "file_variable": "DQRCU",
          "description": "Convective rain production (kg kg⁻¹ s⁻¹). Time-averaged over 3-hour interval."
        }
      }
    },
    "DQRLSAN": {
      "type": "parameter",
      "units": "kg/kg/s",
      "default": 5e-09,
      "description": "Large-scale rain and snow production (kg kg⁻¹ s⁻¹). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3mstC.DQRLSAN. Clamp extrapolation. Default 5e-09: large-scale rain and snow production where active; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 5.6e-9.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3mstC",
        "from": {
          "file_variable": "DQRLSAN",
          "description": "Large-scale rain and snow production (kg kg⁻¹ s⁻¹). Time-averaged over 3-hour interval."
        }
      }
    },
    "REEVAPCN": {
      "type": "parameter",
      "units": "kg/kg/s",
      "default": 3e-10,
      "description": "Evaporation of precipitating convective condensate (kg kg⁻¹ s⁻¹). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3mstC.REEVAPCN. Clamp extrapolation. Default 3e-10: convective re-evaporation where active; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 4.3e-10.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3mstC",
        "from": {
          "file_variable": "REEVAPCN",
          "description": "Evaporation of precipitating convective condensate (kg kg⁻¹ s⁻¹). Time-averaged over 3-hour interval."
        }
      }
    },
    "REEVAPLS": {
      "type": "parameter",
      "units": "kg/kg/s",
      "default": 3e-09,
      "description": "Evaporation of precipitating large-scale and anvil condensate (kg kg⁻¹ s⁻¹). The GEOS-Chem-processed files label its units 'kg kg-1' without the per-second; GEOS-Chem uses it as a rate (wetscav_mod MAKE_QQ). 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3mstC.REEVAPLS. Clamp extrapolation. Default 3e-09: large-scale re-evaporation where active; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 2.6e-9.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3mstC",
        "from": {
          "file_variable": "REEVAPLS",
          "description": "Evaporation of precipitating large-scale and anvil condensate (kg kg⁻¹ s⁻¹). The GEOS-Chem-processed files label its units 'kg kg-1' without the per-second; GEOS-Chem uses it as a rate (wetscav_mod MAKE_QQ). Time-averaged over 3-hour interval."
        }
      }
    },
    "PFICU": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 1e-06,
      "description": "Downward flux of ice precipitation from convection (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3mstE.PFICU. Clamp extrapolation. Default 1e-06: convective ice precipitation flux where present; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 1.0e-6.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3mstE",
        "from": {
          "file_variable": "PFICU",
          "description": "Downward flux of ice precipitation from convection (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. Time-averaged over 3-hour interval."
        }
      }
    },
    "PFILSAN": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 1e-05,
      "description": "Downward flux of ice precipitation from large-scale and anvil clouds (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3mstE.PFILSAN. Clamp extrapolation. Default 1e-05: large-scale ice precipitation flux where present; GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean where nonzero 1.6e-5.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3mstE",
        "from": {
          "file_variable": "PFILSAN",
          "description": "Downward flux of ice precipitation from large-scale and anvil clouds (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. Time-averaged over 3-hour interval."
        }
      }
    },
    "PFLCU": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 1e-05,
      "description": "Downward flux of liquid precipitation from convection (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3mstE.PFLCU. Clamp extrapolation. Default 1e-05: ~0.9 mm/day of convective rain, the order of mean continental-US convective precipitation (1 mm/day = 1.16e-5 kg/m^2/s); GEOS-FP 4x5 CONUS surface-level mean is 2.3e-6 kg/m^2/s on 2016-04-30.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3mstE",
        "from": {
          "file_variable": "PFLCU",
          "description": "Downward flux of liquid precipitation from convection (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. Time-averaged over 3-hour interval."
        }
      }
    },
    "PFLLSAN": {
      "type": "parameter",
      "units": "kg/m^2/s",
      "default": 1e-05,
      "description": "Downward flux of liquid precipitation from large-scale and anvil clouds (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. 3-hourly time-averaged 3D field. Sourced from GEOSFP_A3mstE.PFLLSAN. Clamp extrapolation. Default 1e-05: ~0.9 mm/day of large-scale rain, the order of mean continental-US large-scale precipitation (1 mm/day = 1.16e-5 kg/m^2/s); GEOS-FP 4x5 CONUS surface-level mean is 3.6e-5 kg/m^2/s on 2016-04-30.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A3mstE",
        "from": {
          "file_variable": "PFLLSAN",
          "description": "Downward flux of liquid precipitation from large-scale and anvil clouds (kg m⁻² s⁻¹). Defined on the 73 level edges (edge 1 = surface, edge 73 = model top; edge k is the bottom of layer k), not on layer centres. Time-averaged over 3-hour interval."
        }
      }
    },
    "P": {
      "type": "unknown",
      "units": "Pa",
      "description": "Atmospheric pressure at hybrid level lev (Pa): P = Ap(lev) + Bp(lev)*pa_per_hpa*PS. Ap [Pa] and Bp [dimensionless] are the GEOS-FP 72-level (73-edge) hybrid sigma-pressure coefficients, evaluated at the 1-based level index lev by piecewise-linear interpolation (the `linear` template of esm:std/interp.esm, the pure-AST form of interp.linear, over the integer level axis 1..73; lev=1 -> surface ~ PS, lev=73 -> ~1 Pa). PS is the surface pressure from the GEOSFP_I3 loader subsystem, in hPa as the files store it; pa_per_hpa converts it to Pa. Uses interp.linear with inline const coefficient arrays (the tree-walk-native form, as fastjx.esm does) rather than a table_lookup over top-level function_tables, because the runtime evaluator does not lower/evaluate table_lookup."
    },
    "Tv": {
      "type": "unknown",
      "units": "K",
      "description": "Virtual temperature at pressure level (K). Tv = T × (1 + 0.61 × QV), where T is air temperature and QV is specific humidity. Used in geopotential height calculation Z_agl (which is omitted due to gt-p3ep(lookup); see reference.notes)."
    },
    "Tv_sfc": {
      "type": "unknown",
      "units": "K",
      "description": "Near-surface virtual temperature at 2m (K). Tv_sfc = T2M × (1 + 0.61 × QV2M). Used in layer-mean virtual temperature Tv̄."
    },
    "Tv_bar": {
      "type": "unknown",
      "units": "K",
      "description": "Layer-mean virtual temperature (K). Tv̄ = 0.5 × (Tv + Tv_sfc). Used in Z_agl hypsometric height calculation (omitted; see reference.notes)."
    },
    "δxδlon": {
      "type": "unknown",
      "units": "m/rad",
      "description": "Coordinate metric: x-distance per unit longitude (m rad⁻¹). δxδlon = lon2m × cos(lat) where lon2m = 40075×10³/(2π) ≈ 6378134.3 m rad⁻¹. Emitted only in lat/lon coordinate domains."
    },
    "δyδlat": {
      "type": "unknown",
      "units": "m/rad",
      "description": "Coordinate metric: y-distance per unit latitude (m rad⁻¹). δyδlat = lat2meters = 111.32×10³×(180/π) ≈ 6378166.0 m rad⁻¹. Constant. Emitted only in lat/lon coordinate domains."
    },
    "EFLUX": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 70.0,
      "description": "Latent heat flux from turbulence (W/m^2), positive upward. Time-averaged over 1-hour interval. The moisture counterpart to HFLUX: a boundary-layer scheme needs BOTH to form the VIRTUAL heat flux w'theta_v' = w'theta'*(1+0.61*QV2M) + 0.61*T2M*w'q', which is what sets buoyancy and hence the Monin-Obukhov length and the convective velocity scale. HFLUX alone drops the moisture term and systematically under-predicts instability over moist surfaces. Default 70.0: upward latent heat flux over land (global mean ~80 W/m^2); GEOS-FP 4x5 CONUS (lon -125..-65, lat 26..50) on 2016-04-30 mean 72.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "EFLUX",
          "description": "Latent heat flux from turbulence (W/m^2), positive upward. Time-averaged over 1-hour interval. The moisture counterpart to HFLUX: a boundary-layer scheme needs BOTH to form the VIRTUAL heat flux w'theta_v' = w'theta'*(1+0.61*QV2M) + 0.61*T2M*w'q', which is what sets buoyancy and hence the Monin-Obukhov length and the convective velocity scale. HFLUX alone drops the moisture term and systematically under-predicts instability over moist surfaces."
        }
      }
    },
    "HFLUX": {
      "type": "parameter",
      "units": "W/m^2",
      "default": 40.0,
      "description": "Sensible heat flux from turbulence (W/m^2), positive upward. Time-averaged over 1-hour interval. Needed together with TS and USTAR to form the Monin-Obukhov length L = -rho_air*Cp*Ts*u_star^3/(vK*g*HFLUX), the stability input to Wesley (1989) dry deposition — see AtmosphericDeposition.jl ext/EarthSciDataExt.jl couple2(DryDepositionGasCoupler, GEOSFPCoupler). Default 40.0: typical upward surface sensible heat flux over land; GEOS-FP 4x5 CONUS mean is 42 W/m^2.",
      "update": {
        "kind": "data",
        "source": "GEOSFP_A1",
        "from": {
          "file_variable": "HFLUX",
          "description": "Sensible heat flux from turbulence (W/m^2), positive upward. Time-averaged over 1-hour interval. Needed together with TS and USTAR to form the Monin-Obukhov length L = -rho_air*Cp*Ts*u_star^3/(vK*g*HFLUX), the stability input to Wesley (1989) dry deposition — see AtmosphericDeposition.jl ext/EarthSciDataExt.jl couple2(DryDepositionGasCoupler, GEOSFPCoupler)."
        }
      }
    }
  },
  "equations": [
    {
      "lhs": "w_time_I3",
      "rhs": {
        "op": "-",
        "args": [
          {
            "op": "/",
            "args": [
              {
                "op": "-",
                "args": [
                  "t",
                  "t_interp_ref_I3"
                ]
              },
              "dt_interp_I3"
            ]
          },
          {
            "op": "floor",
            "args": [
              {
                "op": "/",
                "args": [
                  {
                    "op": "-",
                    "args": [
                      "t",
                      "t_interp_ref_I3"
                    ]
                  },
                  "dt_interp_I3"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "w_time_A3",
      "rhs": {
        "op": "-",
        "args": [
          {
            "op": "/",
            "args": [
              {
                "op": "-",
                "args": [
                  "t",
                  "t_interp_ref_A3"
                ]
              },
              "dt_interp_A3"
            ]
          },
          {
            "op": "floor",
            "args": [
              {
                "op": "/",
                "args": [
                  {
                    "op": "-",
                    "args": [
                      "t",
                      "t_interp_ref_A3"
                    ]
                  },
                  "dt_interp_A3"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "w_time_A1",
      "rhs": {
        "op": "-",
        "args": [
          {
            "op": "/",
            "args": [
              {
                "op": "-",
                "args": [
                  "t",
                  "t_interp_ref_A1"
                ]
              },
              "dt_interp_A1"
            ]
          },
          {
            "op": "floor",
            "args": [
              {
                "op": "/",
                "args": [
                  {
                    "op": "-",
                    "args": [
                      "t",
                      "t_interp_ref_A1"
                    ]
                  },
                  "dt_interp_A1"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "P",
      "rhs": {
        "op": "+",
        "args": [
          {
            "op": "apply_expression_template",
            "args": [],
            "name": "linear",
            "bindings": {
              "table": {
                "op": "const",
                "args": [],
                "value": [
                  0.0,
                  4.804826,
                  659.3752,
                  1313.48,
                  1961.311,
                  2609.201,
                  3257.081,
                  3898.201,
                  4533.901,
                  5169.611,
                  5805.321,
                  6436.264,
                  7062.198,
                  7883.422,
                  8909.992,
                  9936.521,
                  10918.17,
                  11895.86,
                  12869.59,
                  14291.0,
                  15626.0,
                  16960.9,
                  18161.9,
                  19309.7,
                  20325.9,
                  21215.0,
                  21877.6,
                  22389.8,
                  22436.3,
                  21686.5,
                  20119.2,
                  17693.0,
                  15039.3,
                  12783.7,
                  10866.3,
                  9236.572,
                  7851.231,
                  6660.341,
                  5638.791,
                  4764.391,
                  4017.541,
                  3381.001,
                  2836.781,
                  2373.041,
                  1979.16,
                  1645.71,
                  1364.34,
                  1127.69,
                  929.2942,
                  761.9842,
                  621.6801,
                  504.6801,
                  407.6571,
                  327.6431,
                  262.0211,
                  208.497,
                  165.079,
                  130.051,
                  101.944,
                  79.51341,
                  61.67791,
                  47.58061,
                  36.50411,
                  27.85261,
                  21.1349,
                  15.9495,
                  11.9703,
                  8.934502,
                  6.600001,
                  4.758501,
                  3.27,
                  2.0,
                  1.0
                ]
              },
              "axis": {
                "op": "const",
                "args": [],
                "value": [
                  1,
                  2,
                  3,
                  4,
                  5,
                  6,
                  7,
                  8,
                  9,
                  10,
                  11,
                  12,
                  13,
                  14,
                  15,
                  16,
                  17,
                  18,
                  19,
                  20,
                  21,
                  22,
                  23,
                  24,
                  25,
                  26,
                  27,
                  28,
                  29,
                  30,
                  31,
                  32,
                  33,
                  34,
                  35,
                  36,
                  37,
                  38,
                  39,
                  40,
                  41,
                  42,
                  43,
                  44,
                  45,
                  46,
                  47,
                  48,
                  49,
                  50,
                  51,
                  52,
                  53,
                  54,
                  55,
                  56,
                  57,
                  58,
                  59,
                  60,
                  61,
                  62,
                  63,
                  64,
                  65,
                  66,
                  67,
                  68,
                  69,
                  70,
                  71,
                  72,
                  73
                ]
              },
              "x": "lev",
              "n": 73
            }
          },
          {
            "op": "*",
            "args": [
              {
                "op": "apply_expression_template",
                "args": [],
                "name": "linear",
                "bindings": {
                  "table": {
                    "op": "const",
                    "args": [],
                    "value": [
                      1.0,
                      0.984952,
                      0.963406,
                      0.941865,
                      0.920387,
                      0.898908,
                      0.877429,
                      0.856018,
                      0.8346609,
                      0.8133039,
                      0.7919469,
                      0.7706375,
                      0.7493782,
                      0.721166,
                      0.6858999,
                      0.6506349,
                      0.6158184,
                      0.5810415,
                      0.5463042,
                      0.4945902,
                      0.4437402,
                      0.3928911,
                      0.3433811,
                      0.2944031,
                      0.2467411,
                      0.2003501,
                      0.1562241,
                      0.1136021,
                      0.06372006,
                      0.02801004,
                      0.006960025,
                      8.175413e-09,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0
                    ]
                  },
                  "axis": {
                    "op": "const",
                    "args": [],
                    "value": [
                      1,
                      2,
                      3,
                      4,
                      5,
                      6,
                      7,
                      8,
                      9,
                      10,
                      11,
                      12,
                      13,
                      14,
                      15,
                      16,
                      17,
                      18,
                      19,
                      20,
                      21,
                      22,
                      23,
                      24,
                      25,
                      26,
                      27,
                      28,
                      29,
                      30,
                      31,
                      32,
                      33,
                      34,
                      35,
                      36,
                      37,
                      38,
                      39,
                      40,
                      41,
                      42,
                      43,
                      44,
                      45,
                      46,
                      47,
                      48,
                      49,
                      50,
                      51,
                      52,
                      53,
                      54,
                      55,
                      56,
                      57,
                      58,
                      59,
                      60,
                      61,
                      62,
                      63,
                      64,
                      65,
                      66,
                      67,
                      68,
                      69,
                      70,
                      71,
                      72,
                      73
                    ]
                  },
                  "x": "lev",
                  "n": 73
                }
              },
              "pa_per_hpa",
              "PS"
            ]
          }
        ]
      }
    },
    {
      "lhs": "Tv",
      "rhs": {
        "op": "*",
        "args": [
          "T",
          {
            "op": "+",
            "args": [
              1.0,
              {
                "op": "*",
                "args": [
                  0.61,
                  "QV"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "Tv_sfc",
      "rhs": {
        "op": "*",
        "args": [
          "T2M",
          {
            "op": "+",
            "args": [
              1.0,
              {
                "op": "*",
                "args": [
                  0.61,
                  "QV2M"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "Tv_bar",
      "rhs": {
        "op": "*",
        "args": [
          0.5,
          {
            "op": "+",
            "args": [
              "Tv",
              "Tv_sfc"
            ]
          }
        ]
      }
    },
    {
      "lhs": "δxδlon",
      "rhs": {
        "op": "*",
        "args": [
          {
            "op": "const",
            "args": [],
            "value": 6378134.3,
            "units": "m/rad"
          },
          {
            "op": "cos",
            "args": [
              "lat"
            ]
          }
        ]
      }
    },
    {
      "lhs": "δyδlat",
      "rhs": {
        "op": "const",
        "args": [],
        "value": 6378166.0,
        "units": "m/rad"
      }
    }
  ],
  "tests": []
}
```

</details>
