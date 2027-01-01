---
title: "WRFSolarGeometry"
slug: "wrfsolargeometry"
domains: ["atmospheric_radiation"]
component_types: ["model"]
subdomains: ["wrf_solar"]
domain: "atmospheric_radiation"
subdomain: "wrf_solar"
component_type: "model"
esm_version: "1.2.0"
esm_path: "components/atmospheric_radiation/wrf_solar/wrf_solar_geometry.esm"
reference: "wrf-model/WRF v4.8.0 phys/module_radiation_driver.F:3469-3511 (radconst), :3514-3541 (calc_coszen, equation of time added by J. A. Ruiz-Arias 2013-08-10), :1186-1208 (the call at xtime + radt*0.5); share/module_model_constants.F:74 (DPD)."
description: "WRF's solar geometry for the radiation schemes: the declination and eccentricity-corrected solar constant of SUBROUTINE radconst and the cosine of the solar zenith angle of SUBROUTINE calc_coszen (with the equation-of-time correction), phys/module_radiation_driver.F (WRF 4.8), as called by radiation_driver at xtime + radt/2. Algebraic in the model time: the only time dependence is through the parameters xtime and julian, which a consumer advances with the clock and MUST keep in step, julian = julian0 + xtime/1440 wrapped at 1 January (WRF resets both from its clock each step; julian drives the declination, eccentricity and equation of time, xtime + gmt the time of day). It supplies DudhiaSW's csza (WRF coszen) and solcon in place of prescribed values. The EarthSciModels standard-library lib/solar.esm is NOT reused: it evaluates the Spencer declination series and a NOAA fractional-year angle, whereas radconst uses a single-sine declination with a 23.5 degree obliquity and day 80 as the equinox, and calc_coszen phases its equation of time on julian - 0.5; at the reference column's start (1999-10-22 19 UTC, 37.6 N 96.7 W) the two declinations differ by 0.022 rad and the cosines by 0.017, so WRF-derived tests could not be added to lib/solar.esm either. Not transcribed: the solar-eclipse obscuration (sw_eclipse, off by default) and the slope-radiation hour-angle use (slope_rad)."
tags: ["atmospheric_radiation", "wrf_solar", "model", "wrf", "radiation", "solar-geometry", "zenith-angle", "declination"]
---

## Description

WRF's solar geometry for the radiation schemes: the declination and eccentricity-corrected solar constant of SUBROUTINE radconst and the cosine of the solar zenith angle of SUBROUTINE calc\_coszen (with the equation-of-time correction), phys/module\_radiation\_driver.F (WRF 4.8), as called by radiation\_driver at xtime + radt/2. Algebraic in the model time: the only time dependence is through the parameters xtime and julian, which a consumer advances with the clock and MUST keep in step, julian = julian0 + xtime/1440 wrapped at 1 January (WRF resets both from its clock each step; julian drives the declination, eccentricity and equation of time, xtime + gmt the time of day). It supplies DudhiaSW's csza (WRF coszen) and solcon in place of prescribed values. The EarthSciModels standard-library lib/solar.esm is NOT reused: it evaluates the Spencer declination series and a NOAA fractional-year angle, whereas radconst uses a single-sine declination with a 23.5 degree obliquity and day 80 as the equinox, and calc\_coszen phases its equation of time on julian - 0.5; at the reference column's start (1999-10-22 19 UTC, 37.6 N 96.7 W) the two declinations differ by 0.022 rad and the cosines by 0.017, so WRF-derived tests could not be added to lib/solar.esm either. Not transcribed: the solar-eclipse obscuration (sw\_eclipse, off by default) and the slope-radiation hour-angle use (slope\_rad).

## Reference

- wrf-model/WRF v4.8.0 phys/module_radiation_driver.F:3469-3511 (radconst), :3514-3541 (calc_coszen, equation of time added by J. A. Ruiz-Arias 2013-08-10), :1186-1208 (the call at xtime + radt*0.5); share/module_model_constants.F:74 (DPD).
- Paltridge, G. W. and Platt, C. M. R. (1976). Radiative Processes in Meteorology and Climatology. Elsevier.
- Spencer, J. W. (1971). Fourier series representation of the position of the sun. Search 2(5), 172.

## Parameters

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `xtime` | `min` | `0.0` | Model time since the start of the run, minutes (WRF grid%xtime, domain\_clock\_get minutesSinceSimulationStart). Sets only the time of day (with gmt and radt/2); it does NOT advance julian, which is a separate parameter: a coupler advancing xtime must also set julian to the matching day of year (see julian). |
| `radt` | `min` | `0.0` | Radiation call interval (namelist radt); the shortwave cosine is evaluated at the middle of the interval, xtime + radt/2. 0 in the em\_scm\_xy reference column (radiation every step). |
| `gmt` | `h` | `0.0` | UTC hour of the run start (WRF grid%gmt). |
| `julian` | `day` | `0.0` | Day of year at the current time (not at xtime + radt/2), 0.0 at 00 UTC on 1 January (WRF grid%julian). WRF does not integrate it: domain\_clockadvance (frame/module\_domain.F:2420-2421) resets both grid%xtime and grid%julian from the model clock every step, julian = REAL(dayOfYear\_r8) - 1 (currentDayOfYearReal). This model reads it as an independent parameter and does not derive it from xtime, so a coupler MUST keep the two in step: julian = julian0 + xtime/1440, where julian0 is the start-time value (gmt/24 + start day of year - 1), wrapped to 0 at 00 UTC on 1 January as WRF's calendar does (365- or 366-day year). It is not derived here because julian0 + xtime/1440 does not wrap at the year boundary as WRF's clock does. calc\_coszen takes the time of day from xtime and gmt, and julian only for the declination, eccentricity and equation of time, so an out-of-step julian shifts those three quantities but not the hour angle's clock time. |
| `xlat` | `deg` | `0.0` | Latitude, degrees north (WRF xlat). |
| `xlong` | `deg` | `0.0` | Longitude, degrees east (WRF xlong). |

## Observed

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `sun_longitude` | `deg` |  | Ecliptic longitude of the sun from the vernal equinox (radconst SXLONG before the degree-to-radian conversion), with radconst's two branches on either side of day 80. |
| `declin` | `rad` |  | Solar declination, asin(sin(obliquity) sin(sun longitude)) (radconst DECLIN). |
| `orbit_angle` | `rad` |  | Orbital day angle of the eccentricity factor, DJUL = JULIAN 360/365 in radians (radconst RJUL). |
| `eccentricity_factor` | `1` |  | Earth-sun distance factor (radconst ECCFAC), a two-harmonic Fourier series in the orbit angle. |
| `solcon` | `W/m^2` |  | Top-of-atmosphere solar constant corrected for orbital eccentricity (radconst SOLCON). |
| `day_angle` | `rad` |  | Day angle of the equation of time, da = 2 pi (julian - 0.5)/365 (calc\_coszen). |
| `equation_of_time` | `min` |  | Equation of time, apparent minus mean solar time (calc\_coszen eot). |
| `elapsed_minutes` | `min` |  | Time at which the cosine is evaluated, xtime + radt/2 (the radiation\_driver call of calc\_coszen). |
| `minutes_of_day` | `min` |  | Elapsed minutes modulo one day with Fortran MOD semantics, MOD(xtime + radt/2, 1440.) = e - 1440 trunc(e/1440): the quotient is truncated toward zero, written sign(e) floor(\|e\|/1440) since the AST has no truncating mod. For a negative elapsed time the result is negative (e = -30 gives -30, as WRF does, not the floored 1410), so local\_solar\_time and hour\_angle match WRF's tloctm and hrang for any sign of xtime. |
| `local_solar_time` | `h` |  | Apparent local solar time, gmt + (minutes of day + equation of time)/60 + longitude/15 (calc\_coszen tloctm). |
| `hour_angle` | `rad` |  | Solar hour angle, 15 degrees per hour from local solar noon (calc\_coszen hrang). |
| `lat_rad` | `rad` |  | Latitude in radians (calc\_coszen xxlat). |
| `coszen` | `1` |  | Cosine of the solar zenith angle, sin(lat) sin(declin) + cos(lat) cos(declin) cos(hour angle), clamped to \[-1, 1\] (calc\_coszen coszen); negative with the sun below the horizon. This is the csza that DudhiaSW takes as a parameter. |

## Observed expressions

$$
sun_{longitude} = \mathrm{ifelse}\left(\mathrm{>=}\left(julian, par.equinox_{day}\right), par.dpd \cdot \left(julian - par.equinox_{day}\right), par.dpd \cdot \left(julian + par.equinox_{complement}\right)\right)
$$
_Ecliptic longitude of the sun from the vernal equinox (radconst SXLONG before the degree-to-radian conversion), with radconst's two branches on either side of day 80._

$$
declin = \mathrm{asin}\left(\sin\left(par.obliquity \cdot wrf.degrad\right) \cdot \sin\left(sun_{longitude} \cdot wrf.degrad\right)\right)
$$
_Solar declination, asin(sin(obliquity) sin(sun longitude)) (radconst DECLIN)._

$$
orbit_{angle} = par.dpd \cdot julian \cdot wrf.degrad
$$
_Orbital day angle of the eccentricity factor, DJUL = JULIAN 360/365 in radians (radconst RJUL)._

$$
eccentricity_{factor} = par.ecc_{a0} + par.ecc_{a1} \cdot \cos\left(orbit_{angle}\right) + par.ecc_{b1} \cdot \sin\left(orbit_{angle}\right) + par.ecc_{a2} \cdot \cos\left(2 \cdot orbit_{angle}\right) + par.ecc_{b2} \cdot \sin\left(2 \cdot orbit_{angle}\right)
$$
_Earth-sun distance factor (radconst ECCFAC), a two-harmonic Fourier series in the orbit angle._

$$
solcon = par.solar_{constant} \cdot eccentricity_{factor}
$$
_Top-of-atmosphere solar constant corrected for orbital eccentricity (radconst SOLCON)._

$$
day_{angle} = \frac{par.two_{pi} \cdot \left(julian - par.eot_{day\,shift}\right)}{par.days_{per\,year}}
$$
_Day angle of the equation of time, da = 2 pi (julian - 0.5)/365 (calc\_coszen)._

$$
equation_{of\,time} = par.eot_{scale} \cdot \left(par.eot_{c0} + par.eot_{a1} \cdot \cos\left(day_{angle}\right) + par.eot_{b1} \cdot \sin\left(day_{angle}\right) + par.eot_{a2} \cdot \cos\left(2 \cdot day_{angle}\right) + par.eot_{b2} \cdot \sin\left(2 \cdot day_{angle}\right)\right)
$$
_Equation of time, apparent minus mean solar time (calc\_coszen eot)._

$$
elapsed_{minutes} = xtime + \frac{radt}{2}
$$
_Time at which the cosine is evaluated, xtime + radt/2 (the radiation\_driver call of calc\_coszen)._

$$
minutes_{of\,day} = elapsed_{minutes} - par.minutes_{per\,day} \cdot \mathrm{sign}\left(elapsed_{minutes}\right) \cdot \mathrm{floor}\left(\frac{\left|elapsed_{minutes}\right|}{par.minutes_{per\,day}}\right)
$$
_Elapsed minutes modulo one day with Fortran MOD semantics, MOD(xtime + radt/2, 1440.) = e - 1440 trunc(e/1440): the quotient is truncated toward zero, written sign(e) floor(|e|/1440) since the AST has no truncating mod. For a negative elapsed time the result is negative (e = -30 gives -30, as WRF does, not the floored 1410), so local\_solar\_time and hour\_angle match WRF's tloctm and hrang for any sign of xtime._

$$
local_{solar\,time} = gmt + \frac{minutes_{of\,day} + equation_{of\,time}}{par.minutes_{per\,hour}} + \frac{xlong}{par.degrees_{per\,hour}}
$$
_Apparent local solar time, gmt + (minutes of day + equation of time)/60 + longitude/15 (calc\_coszen tloctm)._

$$
hour_{angle} = par.degrees_{per\,hour} \cdot \left(local_{solar\,time} - par.solar_{noon}\right) \cdot wrf.degrad
$$
_Solar hour angle, 15 degrees per hour from local solar noon (calc\_coszen hrang)._

$$
lat_{rad} = xlat \cdot wrf.degrad
$$
_Latitude in radians (calc\_coszen xxlat)._

$$
coszen = \mathrm{min}\left(\mathrm{max}\left(\sin\left(lat_{rad}\right) \cdot \sin\left(declin\right) + \cos\left(lat_{rad}\right) \cdot \cos\left(declin\right) \cdot \cos\left(hour_{angle}\right), -1\right), 1\right)
$$
_Cosine of the solar zenith angle, sin(lat) sin(declin) + cos(lat) cos(declin) cos(hour angle), clamped to \[-1, 1\] (calc\_coszen coszen); negative with the sun below the horizon. This is the csza that DudhiaSW takes as a parameter._

## Raw .esm

<details><summary>Raw .esm JSON (this component)</summary>

```json
{
  "subsystems": {
    "wrf": {
      "ref": "../../../lib/wrf_constants.esm"
    },
    "par": {
      "ref": "./wrf_solar_parameters.esm"
    }
  },
  "variables": {
    "xtime": {
      "type": "parameter",
      "units": "min",
      "default": 0.0,
      "description": "Model time since the start of the run, minutes (WRF grid%xtime, domain_clock_get minutesSinceSimulationStart). Sets only the time of day (with gmt and radt/2); it does NOT advance julian, which is a separate parameter: a coupler advancing xtime must also set julian to the matching day of year (see julian)."
    },
    "radt": {
      "type": "parameter",
      "units": "min",
      "default": 0.0,
      "description": "Radiation call interval (namelist radt); the shortwave cosine is evaluated at the middle of the interval, xtime + radt/2. 0 in the em_scm_xy reference column (radiation every step)."
    },
    "gmt": {
      "type": "parameter",
      "units": "h",
      "default": 0.0,
      "description": "UTC hour of the run start (WRF grid%gmt)."
    },
    "julian": {
      "type": "parameter",
      "units": "day",
      "default": 0.0,
      "description": "Day of year at the current time (not at xtime + radt/2), 0.0 at 00 UTC on 1 January (WRF grid%julian). WRF does not integrate it: domain_clockadvance (frame/module_domain.F:2420-2421) resets both grid%xtime and grid%julian from the model clock every step, julian = REAL(dayOfYear_r8) - 1 (currentDayOfYearReal). This model reads it as an independent parameter and does not derive it from xtime, so a coupler MUST keep the two in step: julian = julian0 + xtime/1440, where julian0 is the start-time value (gmt/24 + start day of year - 1), wrapped to 0 at 00 UTC on 1 January as WRF's calendar does (365- or 366-day year). It is not derived here because julian0 + xtime/1440 does not wrap at the year boundary as WRF's clock does. calc_coszen takes the time of day from xtime and gmt, and julian only for the declination, eccentricity and equation of time, so an out-of-step julian shifts those three quantities but not the hour angle's clock time."
    },
    "xlat": {
      "type": "parameter",
      "units": "deg",
      "default": 0.0,
      "description": "Latitude, degrees north (WRF xlat)."
    },
    "xlong": {
      "type": "parameter",
      "units": "deg",
      "default": 0.0,
      "description": "Longitude, degrees east (WRF xlong)."
    },
    "sun_longitude": {
      "type": "unknown",
      "units": "deg",
      "description": "Ecliptic longitude of the sun from the vernal equinox (radconst SXLONG before the degree-to-radian conversion), with radconst's two branches on either side of day 80."
    },
    "declin": {
      "type": "unknown",
      "units": "rad",
      "description": "Solar declination, asin(sin(obliquity) sin(sun longitude)) (radconst DECLIN)."
    },
    "orbit_angle": {
      "type": "unknown",
      "units": "rad",
      "description": "Orbital day angle of the eccentricity factor, DJUL = JULIAN 360/365 in radians (radconst RJUL)."
    },
    "eccentricity_factor": {
      "type": "unknown",
      "units": "1",
      "description": "Earth-sun distance factor (radconst ECCFAC), a two-harmonic Fourier series in the orbit angle."
    },
    "solcon": {
      "type": "unknown",
      "units": "W/m^2",
      "description": "Top-of-atmosphere solar constant corrected for orbital eccentricity (radconst SOLCON)."
    },
    "day_angle": {
      "type": "unknown",
      "units": "rad",
      "description": "Day angle of the equation of time, da = 2 pi (julian - 0.5)/365 (calc_coszen)."
    },
    "equation_of_time": {
      "type": "unknown",
      "units": "min",
      "description": "Equation of time, apparent minus mean solar time (calc_coszen eot)."
    },
    "elapsed_minutes": {
      "type": "unknown",
      "units": "min",
      "description": "Time at which the cosine is evaluated, xtime + radt/2 (the radiation_driver call of calc_coszen)."
    },
    "minutes_of_day": {
      "type": "unknown",
      "units": "min",
      "description": "Elapsed minutes modulo one day with Fortran MOD semantics, MOD(xtime + radt/2, 1440.) = e - 1440 trunc(e/1440): the quotient is truncated toward zero, written sign(e) floor(|e|/1440) since the AST has no truncating mod. For a negative elapsed time the result is negative (e = -30 gives -30, as WRF does, not the floored 1410), so local_solar_time and hour_angle match WRF's tloctm and hrang for any sign of xtime."
    },
    "local_solar_time": {
      "type": "unknown",
      "units": "h",
      "description": "Apparent local solar time, gmt + (minutes of day + equation of time)/60 + longitude/15 (calc_coszen tloctm)."
    },
    "hour_angle": {
      "type": "unknown",
      "units": "rad",
      "description": "Solar hour angle, 15 degrees per hour from local solar noon (calc_coszen hrang)."
    },
    "lat_rad": {
      "type": "unknown",
      "units": "rad",
      "description": "Latitude in radians (calc_coszen xxlat)."
    },
    "coszen": {
      "type": "unknown",
      "units": "1",
      "description": "Cosine of the solar zenith angle, sin(lat) sin(declin) + cos(lat) cos(declin) cos(hour angle), clamped to [-1, 1] (calc_coszen coszen); negative with the sun below the horizon. This is the csza that DudhiaSW takes as a parameter."
    }
  },
  "equations": [
    {
      "lhs": "sun_longitude",
      "rhs": {
        "op": "ifelse",
        "args": [
          {
            "op": ">=",
            "args": [
              "julian",
              "par.equinox_day"
            ]
          },
          {
            "op": "*",
            "args": [
              "par.dpd",
              {
                "op": "-",
                "args": [
                  "julian",
                  "par.equinox_day"
                ]
              }
            ]
          },
          {
            "op": "*",
            "args": [
              "par.dpd",
              {
                "op": "+",
                "args": [
                  "julian",
                  "par.equinox_complement"
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "lhs": "declin",
      "rhs": {
        "op": "asin",
        "args": [
          {
            "op": "*",
            "args": [
              {
                "op": "sin",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      "par.obliquity",
                      "wrf.degrad"
                    ]
                  }
                ]
              },
              {
                "op": "sin",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      "sun_longitude",
                      "wrf.degrad"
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
      "lhs": "orbit_angle",
      "rhs": {
        "op": "*",
        "args": [
          "par.dpd",
          "julian",
          "wrf.degrad"
        ]
      }
    },
    {
      "lhs": "eccentricity_factor",
      "rhs": {
        "op": "+",
        "args": [
          "par.ecc_a0",
          {
            "op": "*",
            "args": [
              "par.ecc_a1",
              {
                "op": "cos",
                "args": [
                  "orbit_angle"
                ]
              }
            ]
          },
          {
            "op": "*",
            "args": [
              "par.ecc_b1",
              {
                "op": "sin",
                "args": [
                  "orbit_angle"
                ]
              }
            ]
          },
          {
            "op": "*",
            "args": [
              "par.ecc_a2",
              {
                "op": "cos",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      2,
                      "orbit_angle"
                    ]
                  }
                ]
              }
            ]
          },
          {
            "op": "*",
            "args": [
              "par.ecc_b2",
              {
                "op": "sin",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      2,
                      "orbit_angle"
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
      "lhs": "solcon",
      "rhs": {
        "op": "*",
        "args": [
          "par.solar_constant",
          "eccentricity_factor"
        ]
      }
    },
    {
      "lhs": "day_angle",
      "rhs": {
        "op": "/",
        "args": [
          {
            "op": "*",
            "args": [
              "par.two_pi",
              {
                "op": "-",
                "args": [
                  "julian",
                  "par.eot_day_shift"
                ]
              }
            ]
          },
          "par.days_per_year"
        ]
      }
    },
    {
      "lhs": "equation_of_time",
      "rhs": {
        "op": "*",
        "args": [
          "par.eot_scale",
          {
            "op": "+",
            "args": [
              "par.eot_c0",
              {
                "op": "*",
                "args": [
                  "par.eot_a1",
                  {
                    "op": "cos",
                    "args": [
                      "day_angle"
                    ]
                  }
                ]
              },
              {
                "op": "*",
                "args": [
                  "par.eot_b1",
                  {
                    "op": "sin",
                    "args": [
                      "day_angle"
                    ]
                  }
                ]
              },
              {
                "op": "*",
                "args": [
                  "par.eot_a2",
                  {
                    "op": "cos",
                    "args": [
                      {
                        "op": "*",
                        "args": [
                          2,
                          "day_angle"
                        ]
                      }
                    ]
                  }
                ]
              },
              {
                "op": "*",
                "args": [
                  "par.eot_b2",
                  {
                    "op": "sin",
                    "args": [
                      {
                        "op": "*",
                        "args": [
                          2,
                          "day_angle"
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
      "lhs": "elapsed_minutes",
      "rhs": {
        "op": "+",
        "args": [
          "xtime",
          {
            "op": "/",
            "args": [
              "radt",
              2
            ]
          }
        ]
      }
    },
    {
      "lhs": "minutes_of_day",
      "rhs": {
        "op": "-",
        "args": [
          "elapsed_minutes",
          {
            "op": "*",
            "args": [
              "par.minutes_per_day",
              {
                "op": "sign",
                "args": [
                  "elapsed_minutes"
                ]
              },
              {
                "op": "floor",
                "args": [
                  {
                    "op": "/",
                    "args": [
                      {
                        "op": "abs",
                        "args": [
                          "elapsed_minutes"
                        ]
                      },
                      "par.minutes_per_day"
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
      "lhs": "local_solar_time",
      "rhs": {
        "op": "+",
        "args": [
          "gmt",
          {
            "op": "/",
            "args": [
              {
                "op": "+",
                "args": [
                  "minutes_of_day",
                  "equation_of_time"
                ]
              },
              "par.minutes_per_hour"
            ]
          },
          {
            "op": "/",
            "args": [
              "xlong",
              "par.degrees_per_hour"
            ]
          }
        ]
      }
    },
    {
      "lhs": "hour_angle",
      "rhs": {
        "op": "*",
        "args": [
          "par.degrees_per_hour",
          {
            "op": "-",
            "args": [
              "local_solar_time",
              "par.solar_noon"
            ]
          },
          "wrf.degrad"
        ]
      }
    },
    {
      "lhs": "lat_rad",
      "rhs": {
        "op": "*",
        "args": [
          "xlat",
          "wrf.degrad"
        ]
      }
    },
    {
      "lhs": "coszen",
      "rhs": {
        "op": "min",
        "args": [
          {
            "op": "max",
            "args": [
              {
                "op": "+",
                "args": [
                  {
                    "op": "*",
                    "args": [
                      {
                        "op": "sin",
                        "args": [
                          "lat_rad"
                        ]
                      },
                      {
                        "op": "sin",
                        "args": [
                          "declin"
                        ]
                      }
                    ]
                  },
                  {
                    "op": "*",
                    "args": [
                      {
                        "op": "cos",
                        "args": [
                          "lat_rad"
                        ]
                      },
                      {
                        "op": "cos",
                        "args": [
                          "declin"
                        ]
                      },
                      {
                        "op": "cos",
                        "args": [
                          "hour_angle"
                        ]
                      }
                    ]
                  }
                ]
              },
              -1
            ]
          },
          1
        ]
      }
    }
  ],
  "tests": [
    {
      "id": "solar_scm_step1",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 1), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 1 (xtime 0, 19:00 UTC, about 12:49 local solar time): midday. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": 0.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 294.7916564941406,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.2119991034269333,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1384.3160400390625,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": 0.6286112070083618,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_scm_step273",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 545), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 273 (xtime 272): the last minute before sunset, coszen +2.4e-3. Single-precision reference, rel 1e-5, with coszen bounded at abs 2e-6 because it passes through zero at this step: near sunrise and sunset the cosine moves 0.75 per radian of hour angle, and calc_coszen forms the local solar time tloctm = gmt + xt24/60 + xlon/15 (about 30 h) in REAL*4, whose 3.8e-6 h granularity is 1e-6 rad of hour angle; a float64 replay of the dumped inputs differs from the dumped coszen by up to 7.7e-7 at these crossings against 1e-8 to 1.4e-7 elsewhere.",
      "parameter_overrides": {
        "xtime": 272.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 294.9805603027344,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.21312475204467773,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1384.46435546875,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": 0.002364113926887512,
          "tolerance": {
            "abs": 2e-06
          }
        }
      ]
    },
    {
      "id": "solar_scm_step274",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 547), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 274 (xtime 273): the first minute after sunset, coszen -9.7e-4. Single-precision reference, rel 1e-5, with coszen bounded at abs 2e-6 because it passes through zero at this step: near sunrise and sunset the cosine moves 0.75 per radian of hour angle, and calc_coszen forms the local solar time tloctm = gmt + xt24/60 + xlon/15 (about 30 h) in REAL*4, whose 3.8e-6 h granularity is 1e-6 rad of hour angle; a float64 replay of the dumped inputs differs from the dumped coszen by up to 7.7e-7 at these crossings against 1e-8 to 1.4e-7 elsewhere.",
      "parameter_overrides": {
        "xtime": 273.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 294.98126220703125,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.2131289392709732,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1384.4649658203125,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": -0.0009698867797851562,
          "tolerance": {
            "abs": 2e-06
          }
        }
      ]
    },
    {
      "id": "solar_scm_step300",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 599), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 300 (xtime 299): evening twilight, sun 5 degrees below the horizon. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": 299.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 294.9992980957031,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.21323637664318085,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1384.47900390625,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": -0.08831901103258133,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_scm_step720",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 1439), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 720 (xtime 719): night, near local solar midnight. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": 719.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 295.2909851074219,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.21497021615505219,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1384.707763671875,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": -0.8873246312141418,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_scm_step1071",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 2141), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 1071 (xtime 1070): the last minute before sunrise, coszen -1.8e-5. Single-precision reference, rel 1e-5, with coszen bounded at abs 2e-6 because it passes through zero at this step: near sunrise and sunset the cosine moves 0.75 per radian of hour angle, and calc_coszen forms the local solar time tloctm = gmt + xt24/60 + xlon/15 (about 30 h) in REAL*4, whose 3.8e-6 h granularity is 1e-6 rad of hour angle; a float64 replay of the dumped inputs differs from the dumped coszen by up to 7.7e-7 at these crossings against 1e-8 to 1.4e-7 elsewhere.",
      "parameter_overrides": {
        "xtime": 1070.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 295.53472900390625,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.21641531586647034,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1384.8985595703125,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": -1.8730759620666504e-05,
          "tolerance": {
            "abs": 2e-06
          }
        }
      ]
    },
    {
      "id": "solar_scm_step1072",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 2143), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 1072 (xtime 1071): the first minute after sunrise, coszen +3.3e-3. Single-precision reference, rel 1e-5, with coszen bounded at abs 2e-6 because it passes through zero at this step: near sunrise and sunset the cosine moves 0.75 per radian of hour angle, and calc_coszen forms the local solar time tloctm = gmt + xt24/60 + xlon/15 (about 30 h) in REAL*4, whose 3.8e-6 h granularity is 1e-6 rad of hour angle; a float64 replay of the dumped inputs differs from the dumped coszen by up to 7.7e-7 at these crossings against 1e-8 to 1.4e-7 elsewhere.",
      "parameter_overrides": {
        "xtime": 1071.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 295.5354309082031,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.2164195030927658,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1384.899169921875,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": 0.0033059120178222656,
          "tolerance": {
            "abs": 2e-06
          }
        }
      ]
    },
    {
      "id": "solar_scm_step1410",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 2819), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 1410 (xtime 1409): late morning of the second day. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": 1409.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 295.7701416015625,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.21780790388584137,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1385.0826416015625,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": 0.6393358707427979,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_scm_step1501",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 3001), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 1501 (xtime 1500): the first afternoon after MOD(xtime, 1440) wraps. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": 1500.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 295.8333435058594,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.21818119287490845,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1385.1319580078125,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": 0.5555570125579834,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_scm_step2161",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 4321), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 2161 (xtime 2160): second night, after the wrap. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": 2160.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 296.2916564941406,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.22088123857975006,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1385.489990234375,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": -0.8890611529350281,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_scm_step2511",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 5021), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 2511 (xtime 2510): the last minute before the second sunrise. Single-precision reference, rel 1e-5, with coszen bounded at abs 2e-6 because it passes through zero at this step: near sunrise and sunset the cosine moves 0.75 per radian of hour angle, and calc_coszen forms the local solar time tloctm = gmt + xt24/60 + xlon/15 (about 30 h) in REAL*4, whose 3.8e-6 h granularity is 1e-6 rad of hour angle; a float64 replay of the dumped inputs differs from the dumped coszen by up to 7.7e-7 at these crossings against 1e-8 to 1.4e-7 elsewhere.",
      "parameter_overrides": {
        "xtime": 2510.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 296.53472900390625,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.22230833768844604,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1385.67919921875,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": -0.0033090412616729736,
          "tolerance": {
            "abs": 2e-06
          }
        }
      ]
    },
    {
      "id": "solar_scm_step2512",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 5023), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 2512 (xtime 2511): the first minute after the second sunrise. Single-precision reference, rel 1e-5, with coszen bounded at abs 2e-6 because it passes through zero at this step: near sunrise and sunset the cosine moves 0.75 per radian of hour angle, and calc_coszen forms the local solar time tloctm = gmt + xt24/60 + xlon/15 (about 30 h) in REAL*4, whose 3.8e-6 h granularity is 1e-6 rad of hour angle; a float64 replay of the dumped inputs differs from the dumped coszen by up to 7.7e-7 at these crossings against 1e-8 to 1.4e-7 elsewhere.",
      "parameter_overrides": {
        "xtime": 2511.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 296.5354309082031,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.22231239080429077,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1385.6796875,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": 1.1026859283447266e-05,
          "tolerance": {
            "abs": 2e-06
          }
        }
      ]
    },
    {
      "id": "solar_scm_step3481",
      "description": "Reference: WRF 4.8 em_scm_xy single-column run (the scm_ref namelist: 37.6 N 96.7 W, start 1999-10-22 19:00 UTC, dt = 60 s, radt = 0 so radiation runs every step; GNU gfortran 13.3 REAL*4 build; data/eqwefic/scm_solthm) dumped by the ctessum-claude/WRF fork, branch earthsciml-instrumented, commit 1b4b556, at the entry of SWRAD (phys/module_ra_sw.F `sw` hook, j-row 1 = call 6961), which records radiation_driver's inputs xtime, gmt, julian, xlat, xlong and the outputs of radconst (declin, solcon) and calc_coszen (coszen, evaluated at xtime + radt/2 = xtime). Regime: step 3481 (xtime 3480, 05:00 UTC on the fourth day): third night, near the end of the 59 h run. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": 3480.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 297.2083435058594,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.22624459862709045,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1386.20263671875,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": -0.8723917007446289,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_kernel_winter_branch",
      "description": "Reference: WRF v4.8.0 SUBROUTINE radconst and SUBROUTINE calc_coszen (phys/module_radiation_driver.F:3469-3541), extracted verbatim at build time into kernels/build32/solar_kernels.F90 and driven by kernels/solar_driver.F90 of the ctessum-claude/WRF fork (branch earthsciml-instrumented, commit 1b4b556), GNU gfortran 13.3 REAL*4 build (WRF's default kinds; DEGRAD = piconst/180., DPD = 360./365. as share/module_model_constants.F:72-74). Synthetic regime, outside what the em_scm_xy reference run reaches: julian 35.25 (4 Feb 06 UTC, radconst's JULIAN < 80 branch), xtime 0, radt 0, gmt 6, 37.6 N 96.7 W: pre-dawn night. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": 0.0,
        "radt": 0.0,
        "gmt": 6.0,
        "julian": 35.25,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.2813777029514313,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1410.1070556640625,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "hour_angle",
          "time": 0.0,
          "expected": -3.318338394165039,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": -0.9186990261077881,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_kernel_equinox_edge",
      "description": "Reference: WRF v4.8.0 SUBROUTINE radconst and SUBROUTINE calc_coszen (phys/module_radiation_driver.F:3469-3541), extracted verbatim at build time into kernels/build32/solar_kernels.F90 and driven by kernels/solar_driver.F90 of the ctessum-claude/WRF fork (branch earthsciml-instrumented, commit 1b4b556), GNU gfortran 13.3 REAL*4 build (WRF's default kinds; DEGRAD = piconst/180., DPD = 360./365. as share/module_model_constants.F:72-74). Synthetic regime, outside what the em_scm_xy reference run reaches: julian 79.9 (just below the day-80 branch point), xtime 30, radt 0, gmt 12, 51.5 N 0 E: declination within 1e-3 rad of zero, midday. Single-precision reference, rel 1e-5, except declin, bounded at abs 5e-7 rad: for JULIAN < 80 radconst forms the sun longitude as DPD (JULIAN + 285) = 359.90 degrees rather than the equivalent -0.099 degrees, and REAL*4 keeps only ~3e-5 degrees of that near-360 angle, so the Fortran declination differs from the exact value by 1.16e-7 rad (1.7e-4 relative) -- reproduced bit for bit by a NumPy float32 emulation, i.e. rounding, not a transcription difference.",
      "parameter_overrides": {
        "xtime": 30.0,
        "radt": 0.0,
        "gmt": 12.0,
        "julian": 79.9000015258789,
        "xlat": 51.5,
        "xlong": 0.0
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.000686519721057266,
          "tolerance": {
            "abs": 5e-07
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1380.1021728515625,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "hour_angle",
          "time": 0.0,
          "expected": 0.09715011715888977,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": 0.6190418601036072,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_kernel_southern_hemisphere",
      "description": "Reference: WRF v4.8.0 SUBROUTINE radconst and SUBROUTINE calc_coszen (phys/module_radiation_driver.F:3469-3541), extracted verbatim at build time into kernels/build32/solar_kernels.F90 and driven by kernels/solar_driver.F90 of the ctessum-claude/WRF fork (branch earthsciml-instrumented, commit 1b4b556), GNU gfortran 13.3 REAL*4 build (WRF's default kinds; DEGRAD = piconst/180., DPD = 360./365. as share/module_model_constants.F:72-74). Synthetic regime, outside what the em_scm_xy reference run reaches: julian 172.5 (21 Jun 12 UTC), xtime 120, radt 0, gmt 0, 33.9 S 151.2 E: southern-winter midday, eastern longitude. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": 120.0,
        "radt": 0.0,
        "gmt": 0.0,
        "julian": 172.5,
        "xlat": -33.900001525878906,
        "xlong": 151.1999969482422
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": 0.41005173325538635,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1325.15283203125,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "hour_angle",
          "time": 0.0,
          "expected": 0.014192068949341774,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": 0.5387789011001587,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_kernel_radt_offset",
      "description": "Reference: WRF v4.8.0 SUBROUTINE radconst and SUBROUTINE calc_coszen (phys/module_radiation_driver.F:3469-3541), extracted verbatim at build time into kernels/build32/solar_kernels.F90 and driven by kernels/solar_driver.F90 of the ctessum-claude/WRF fork (branch earthsciml-instrumented, commit 1b4b556), GNU gfortran 13.3 REAL*4 build (WRF's default kinds; DEGRAD = piconst/180., DPD = 360./365. as share/module_model_constants.F:72-74). Synthetic regime, outside what the em_scm_xy reference run reaches: julian 295.5, xtime 700, radt 30 (the cosine evaluated at xtime + radt/2 = 715), gmt 19, 37.6 N 96.7 W: night. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": 700.0,
        "radt": 30.0,
        "gmt": 19.0,
        "julian": 295.5,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.21620965003967285,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1384.871337890625,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "hour_angle",
          "time": 0.0,
          "expected": 3.3334999084472656,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": -0.890531063079834,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_kernel_multi_day_wrap",
      "description": "Reference: WRF v4.8.0 SUBROUTINE radconst and SUBROUTINE calc_coszen (phys/module_radiation_driver.F:3469-3541), extracted verbatim at build time into kernels/build32/solar_kernels.F90 and driven by kernels/solar_driver.F90 of the ctessum-claude/WRF fork (branch earthsciml-instrumented, commit 1b4b556), GNU gfortran 13.3 REAL*4 build (WRF's default kinds; DEGRAD = piconst/180., DPD = 360./365. as share/module_model_constants.F:72-74). Synthetic regime, outside what the em_scm_xy reference run reaches: julian 297.2, xtime 4000 (MOD(4005, 1440) = 1125 after the radt/2 = 5 offset), radt 10, gmt 19, 37.6 N 96.7 W: morning of the third day. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": 4000.0,
        "radt": 10.0,
        "gmt": 19.0,
        "julian": 297.20001220703125,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.22619611024856567,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1386.1962890625,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "hour_angle",
          "time": 0.0,
          "expected": 5.123307228088379,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": 0.1715807318687439,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_kernel_polar_day",
      "description": "Reference: WRF v4.8.0 SUBROUTINE radconst and SUBROUTINE calc_coszen (phys/module_radiation_driver.F:3469-3541), extracted verbatim at build time into kernels/build32/solar_kernels.F90 and driven by kernels/solar_driver.F90 of the ctessum-claude/WRF fork (branch earthsciml-instrumented, commit 1b4b556), GNU gfortran 13.3 REAL*4 build (WRF's default kinds; DEGRAD = piconst/180., DPD = 360./365. as share/module_model_constants.F:72-74). Synthetic regime, outside what the em_scm_xy reference run reaches: julian 172.25, xtime 0, radt 0, gmt 6, 89.9 N 0 E: polar day, sun above the horizon at 06 UTC. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": 0.0,
        "radt": 0.0,
        "gmt": 6.0,
        "julian": 172.25,
        "xlat": 89.9000015258789,
        "xlong": 0.0
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": 0.4100879430770874,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1325.191650390625,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "hour_angle",
          "time": 0.0,
          "expected": -1.577309250831604,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": 0.3986789286136627,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    },
    {
      "id": "solar_kernel_negative_xtime",
      "description": "Reference: WRF v4.8.0 SUBROUTINE radconst and SUBROUTINE calc_coszen (phys/module_radiation_driver.F:3469-3541), extracted verbatim at build time into kernels/build32/solar_kernels.F90 and driven by kernels/solar_driver.F90 of the ctessum-claude/WRF fork (branch earthsciml-instrumented, commit 1b4b556), GNU gfortran 13.3 REAL*4 build (WRF's default kinds; DEGRAD = piconst/180., DPD = 360./365. as share/module_model_constants.F:72-74). This regime is not in solar_driver.F90's list: it was evaluated by a one-off REAL*4 driver (gfortran 11.5) linked against that same gfortran-13.3-compiled kernels/build32/solar_kernels.o, calling radconst and calc_coszen exactly as solar_driver.F90 does (same DEGRAD, DPD and argument order); minutes_of_day's -30 is calc_coszen's MOD(xtime, 1440.) by the Fortran definition. Synthetic regime outside what WRF itself reaches: xtime -30 (a coupler evaluating 30 min before the run start), radt 0, gmt 19, julian 294.770843505859375 (REAL*4 of 294.77083), 37.6 N 96.7 W. Pins calc_coszen's Fortran MOD(xtime, 1440.) = -30 (truncated, not floored to 1410): with a floored mod the hour angle would be 2 pi larger. coszen is periodic in it and would not distinguish the two. Single-precision reference, rel 1e-5.",
      "parameter_overrides": {
        "xtime": -30.0,
        "radt": 0.0,
        "gmt": 19.0,
        "julian": 294.7708435058594,
        "xlat": 37.599998474121094,
        "xlong": -96.69999694824219
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "tolerance": {
        "rel": 1e-05
      },
      "assertions": [
        {
          "variable": "declin",
          "time": 0.0,
          "expected": -0.21187500655651093,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "solcon",
          "time": 0.0,
          "expected": 1384.2996826171875,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "minutes_of_day",
          "time": 0.0,
          "expected": -30.0,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "hour_angle",
          "time": 0.0,
          "expected": 0.08241401612758636,
          "tolerance": {
            "rel": 1e-05
          }
        },
        {
          "variable": "coszen",
          "time": 0.0,
          "expected": 0.6436343193054199,
          "tolerance": {
            "rel": 1e-05
          }
        }
      ]
    }
  ]
}
```

</details>
