---
title: "WoodyFuelMoisture"
slug: "woodyfuelmoisture"
domains: ["wildland_fire"]
component_types: ["model"]
subdomains: ["nfdrs"]
domain: "wildland_fire"
subdomain: "nfdrs"
component_type: "model"
esm_version: "1.0.0"
esm_path: "components/wildland_fire/nfdrs/woody_moisture.esm"
reference: "https://github.com/EarthSciML/WildlandFire.jl"
description: "Woody fuel (1000-hour) moisture content per NFDRS (Cohen & Deeming 1985), pages 8-9."
tags: ["wildland_fire", "nfdrs", "model", "fuel_moisture"]
---

## Description

Woody fuel (1000-hour) moisture content per NFDRS (Cohen & Deeming 1985), pages 8-9.

## Reference

_source_ref: WildlandFire.jl@yDWaO src/nfdrs.jl:562
Woody fuel (1000-hour) moisture content per NFDRS (Cohen & Deeming 1985), pages 8-9._
- **URL**: https://github.com/EarthSciML/WildlandFire.jl

## Parameters

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `CLIMAT` |  | `2` | NFDRS climate class 1-4 (dimensionless) |
| `is_frozen` |  | `0` | Flag: 1 if frozen/dormant, 0 otherwise (dimensionless) |
| `is_greenup` |  | `0` | Flag: 1 if in greenup, 0 otherwise (dimensionless) |
| `GRNDAY` |  | `0` | Days since greenup started (dimensionless) |
| `MC1000` |  |  | 1000-hour fuel moisture content (dimensionless) |

## Observed

| Name | Units | Default | Description |
| --- | --- | --- | --- |
| `MCWOOD` |  |  | Woody fuel moisture content (dimensionless) |

## Observed expressions

$$
MCWOOD = \mathrm{ifelse}\left(\mathrm{<}\left(0.5, is_{frozen}\right), \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 1.5\right), 0.5, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 2.5\right), 0.6, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 3.5\right), 0.7, 0.8\right)\right)\right), \mathrm{ifelse}\left(\mathrm{<}\left(0.5, is_{greenup}\right), \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 1.5\right), 0.5, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 2.5\right), 0.6, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 3.5\right), 0.7, 0.8\right)\right)\right) + \mathrm{min}\left(1, \frac{GRNDAY}{7 \cdot CLIMAT}\right) \cdot \left(\left(-1\right) \cdot \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 1.5\right), 0.5, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 2.5\right), 0.6, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 3.5\right), 0.7, 0.8\right)\right)\right) + \mathrm{max}\left(\mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 1.5\right), 0.5, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 2.5\right), 0.6, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 3.5\right), 0.7, 0.8\right)\right)\right), \frac{\mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 1.5\right), 12.5, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 2.5\right), -5, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 3.5\right), -22.5, -45\right)\right)\right) + 100 \cdot \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 1.5\right), 7.5, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 2.5\right), 8.2, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 3.5\right), 8.9, 9.8\right)\right)\right) \cdot MC1000}{100}\right)\right), \mathrm{max}\left(\mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 1.5\right), 0.5, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 2.5\right), 0.6, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 3.5\right), 0.7, 0.8\right)\right)\right), \mathrm{min}\left(2, \frac{\mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 1.5\right), 12.5, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 2.5\right), -5, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 3.5\right), -22.5, -45\right)\right)\right) + 100 \cdot \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 1.5\right), 7.5, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 2.5\right), 8.2, \mathrm{ifelse}\left(\mathrm{<}\left(CLIMAT, 3.5\right), 8.9, 9.8\right)\right)\right) \cdot MC1000}{100}\right)\right)\right)\right)
$$
_Woody fuel moisture content (dimensionless)_

## Analyses

### frozen_stage_climate_class_2

Frozen stage for climate class 2 (PREGRN = 60%). When frozen, MCWOOD equals PREGRN (0.6).

**Time span:** 0 → 1

### green_stage_climate_class_2

Green stage for climate class 2 at MC1000 = 20%. MCWOOD = (-5 + 8.2\*20)/100 = 1.59 (159%).

**Time span:** 0 → 1

### greenup_stage

Greenup stage with GRNDAY = 14, climate class 2. Shows transition behavior.

**Time span:** 0 → 1

## Raw .esm

<details><summary>Raw .esm JSON (this component)</summary>

```json
{
  "variables": {
    "CLIMAT": {
      "default": 2,
      "type": "parameter",
      "description": "NFDRS climate class 1-4 (dimensionless)"
    },
    "MCWOOD": {
      "type": "unknown",
      "description": "Woody fuel moisture content (dimensionless)"
    },
    "is_frozen": {
      "default": 0,
      "type": "parameter",
      "description": "Flag: 1 if frozen/dormant, 0 otherwise (dimensionless)"
    },
    "is_greenup": {
      "default": 0,
      "type": "parameter",
      "description": "Flag: 1 if in greenup, 0 otherwise (dimensionless)"
    },
    "GRNDAY": {
      "default": 0,
      "type": "parameter",
      "description": "Days since greenup started (dimensionless)"
    },
    "MC1000": {
      "type": "parameter",
      "description": "1000-hour fuel moisture content (dimensionless)"
    }
  },
  "reference": {
    "url": "https://github.com/EarthSciML/WildlandFire.jl",
    "notes": "source_ref: WildlandFire.jl@yDWaO src/nfdrs.jl:562\nWoody fuel (1000-hour) moisture content per NFDRS (Cohen & Deeming 1985), pages 8-9."
  },
  "equations": [
    {
      "rhs": {
        "args": [
          {
            "args": [
              0.5,
              "is_frozen"
            ],
            "op": "<"
          },
          {
            "args": [
              {
                "args": [
                  "CLIMAT",
                  1.5
                ],
                "op": "<"
              },
              0.5,
              {
                "args": [
                  {
                    "args": [
                      "CLIMAT",
                      2.5
                    ],
                    "op": "<"
                  },
                  0.6,
                  {
                    "args": [
                      {
                        "args": [
                          "CLIMAT",
                          3.5
                        ],
                        "op": "<"
                      },
                      0.7,
                      0.8
                    ],
                    "op": "ifelse"
                  }
                ],
                "op": "ifelse"
              }
            ],
            "op": "ifelse"
          },
          {
            "args": [
              {
                "args": [
                  0.5,
                  "is_greenup"
                ],
                "op": "<"
              },
              {
                "args": [
                  {
                    "args": [
                      {
                        "args": [
                          "CLIMAT",
                          1.5
                        ],
                        "op": "<"
                      },
                      0.5,
                      {
                        "args": [
                          {
                            "args": [
                              "CLIMAT",
                              2.5
                            ],
                            "op": "<"
                          },
                          0.6,
                          {
                            "args": [
                              {
                                "args": [
                                  "CLIMAT",
                                  3.5
                                ],
                                "op": "<"
                              },
                              0.7,
                              0.8
                            ],
                            "op": "ifelse"
                          }
                        ],
                        "op": "ifelse"
                      }
                    ],
                    "op": "ifelse"
                  },
                  {
                    "args": [
                      {
                        "args": [
                          1,
                          {
                            "args": [
                              "GRNDAY",
                              {
                                "args": [
                                  7,
                                  "CLIMAT"
                                ],
                                "op": "*"
                              }
                            ],
                            "op": "/"
                          }
                        ],
                        "op": "min"
                      },
                      {
                        "args": [
                          {
                            "args": [
                              -1,
                              {
                                "args": [
                                  {
                                    "args": [
                                      "CLIMAT",
                                      1.5
                                    ],
                                    "op": "<"
                                  },
                                  0.5,
                                  {
                                    "args": [
                                      {
                                        "args": [
                                          "CLIMAT",
                                          2.5
                                        ],
                                        "op": "<"
                                      },
                                      0.6,
                                      {
                                        "args": [
                                          {
                                            "args": [
                                              "CLIMAT",
                                              3.5
                                            ],
                                            "op": "<"
                                          },
                                          0.7,
                                          0.8
                                        ],
                                        "op": "ifelse"
                                      }
                                    ],
                                    "op": "ifelse"
                                  }
                                ],
                                "op": "ifelse"
                              }
                            ],
                            "op": "*"
                          },
                          {
                            "args": [
                              {
                                "args": [
                                  {
                                    "args": [
                                      "CLIMAT",
                                      1.5
                                    ],
                                    "op": "<"
                                  },
                                  0.5,
                                  {
                                    "args": [
                                      {
                                        "args": [
                                          "CLIMAT",
                                          2.5
                                        ],
                                        "op": "<"
                                      },
                                      0.6,
                                      {
                                        "args": [
                                          {
                                            "args": [
                                              "CLIMAT",
                                              3.5
                                            ],
                                            "op": "<"
                                          },
                                          0.7,
                                          0.8
                                        ],
                                        "op": "ifelse"
                                      }
                                    ],
                                    "op": "ifelse"
                                  }
                                ],
                                "op": "ifelse"
                              },
                              {
                                "args": [
                                  {
                                    "args": [
                                      {
                                        "args": [
                                          {
                                            "args": [
                                              "CLIMAT",
                                              1.5
                                            ],
                                            "op": "<"
                                          },
                                          12.5,
                                          {
                                            "args": [
                                              {
                                                "args": [
                                                  "CLIMAT",
                                                  2.5
                                                ],
                                                "op": "<"
                                              },
                                              -5,
                                              {
                                                "args": [
                                                  {
                                                    "args": [
                                                      "CLIMAT",
                                                      3.5
                                                    ],
                                                    "op": "<"
                                                  },
                                                  -22.5,
                                                  -45
                                                ],
                                                "op": "ifelse"
                                              }
                                            ],
                                            "op": "ifelse"
                                          }
                                        ],
                                        "op": "ifelse"
                                      },
                                      {
                                        "args": [
                                          100,
                                          {
                                            "args": [
                                              {
                                                "args": [
                                                  "CLIMAT",
                                                  1.5
                                                ],
                                                "op": "<"
                                              },
                                              7.5,
                                              {
                                                "args": [
                                                  {
                                                    "args": [
                                                      "CLIMAT",
                                                      2.5
                                                    ],
                                                    "op": "<"
                                                  },
                                                  8.2,
                                                  {
                                                    "args": [
                                                      {
                                                        "args": [
                                                          "CLIMAT",
                                                          3.5
                                                        ],
                                                        "op": "<"
                                                      },
                                                      8.9,
                                                      9.8
                                                    ],
                                                    "op": "ifelse"
                                                  }
                                                ],
                                                "op": "ifelse"
                                              }
                                            ],
                                            "op": "ifelse"
                                          },
                                          "MC1000"
                                        ],
                                        "op": "*"
                                      }
                                    ],
                                    "op": "+"
                                  },
                                  100
                                ],
                                "op": "/"
                              }
                            ],
                            "op": "max"
                          }
                        ],
                        "op": "+"
                      }
                    ],
                    "op": "*"
                  }
                ],
                "op": "+"
              },
              {
                "args": [
                  {
                    "args": [
                      {
                        "args": [
                          "CLIMAT",
                          1.5
                        ],
                        "op": "<"
                      },
                      0.5,
                      {
                        "args": [
                          {
                            "args": [
                              "CLIMAT",
                              2.5
                            ],
                            "op": "<"
                          },
                          0.6,
                          {
                            "args": [
                              {
                                "args": [
                                  "CLIMAT",
                                  3.5
                                ],
                                "op": "<"
                              },
                              0.7,
                              0.8
                            ],
                            "op": "ifelse"
                          }
                        ],
                        "op": "ifelse"
                      }
                    ],
                    "op": "ifelse"
                  },
                  {
                    "args": [
                      2,
                      {
                        "args": [
                          {
                            "args": [
                              {
                                "args": [
                                  {
                                    "args": [
                                      "CLIMAT",
                                      1.5
                                    ],
                                    "op": "<"
                                  },
                                  12.5,
                                  {
                                    "args": [
                                      {
                                        "args": [
                                          "CLIMAT",
                                          2.5
                                        ],
                                        "op": "<"
                                      },
                                      -5,
                                      {
                                        "args": [
                                          {
                                            "args": [
                                              "CLIMAT",
                                              3.5
                                            ],
                                            "op": "<"
                                          },
                                          -22.5,
                                          -45
                                        ],
                                        "op": "ifelse"
                                      }
                                    ],
                                    "op": "ifelse"
                                  }
                                ],
                                "op": "ifelse"
                              },
                              {
                                "args": [
                                  100,
                                  {
                                    "args": [
                                      {
                                        "args": [
                                          "CLIMAT",
                                          1.5
                                        ],
                                        "op": "<"
                                      },
                                      7.5,
                                      {
                                        "args": [
                                          {
                                            "args": [
                                              "CLIMAT",
                                              2.5
                                            ],
                                            "op": "<"
                                          },
                                          8.2,
                                          {
                                            "args": [
                                              {
                                                "args": [
                                                  "CLIMAT",
                                                  3.5
                                                ],
                                                "op": "<"
                                              },
                                              8.9,
                                              9.8
                                            ],
                                            "op": "ifelse"
                                          }
                                        ],
                                        "op": "ifelse"
                                      }
                                    ],
                                    "op": "ifelse"
                                  },
                                  "MC1000"
                                ],
                                "op": "*"
                              }
                            ],
                            "op": "+"
                          },
                          100
                        ],
                        "op": "/"
                      }
                    ],
                    "op": "min"
                  }
                ],
                "op": "max"
              }
            ],
            "op": "ifelse"
          }
        ],
        "op": "ifelse"
      },
      "lhs": "MCWOOD"
    }
  ],
  "tests": [
    {
      "parameter_overrides": {
        "CLIMAT": 2,
        "is_greenup": 0,
        "is_frozen": 1,
        "MC1000": 0.2,
        "GRNDAY": 0
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "id": "frozen_stage_climate_class_2",
      "assertions": [
        {
          "expected": 0.6,
          "time": 1,
          "variable": "MCWOOD",
          "tolerance": {
            "rel": 0.01
          }
        }
      ],
      "description": "Frozen stage for climate class 2 (PREGRN = 60%). When frozen, MCWOOD equals PREGRN."
    },
    {
      "parameter_overrides": {
        "CLIMAT": 2,
        "is_greenup": 0,
        "is_frozen": 0,
        "MC1000": 0.2,
        "GRNDAY": 0
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "id": "green_stage_climate_class_2",
      "assertions": [
        {
          "expected": 1.59,
          "time": 1,
          "variable": "MCWOOD",
          "tolerance": {
            "rel": 0.02
          }
        }
      ],
      "description": "Green stage for climate class 2 at MC1000 = 20%. MCWOOD = (-5 + 8.2*20)/100 = 1.59."
    }
  ],
  "analyses": [
    {
      "plots": [
        {
          "id": "mcwood_frozen",
          "x": {
            "label": "time",
            "variable": "t"
          },
          "type": "line",
          "description": "MCWOOD over time (should be constant at 0.6)",
          "y": {
            "label": "MCWOOD (dimensionless)",
            "variable": "MCWOOD"
          }
        }
      ],
      "parameters": {
        "CLIMAT": 2,
        "is_greenup": 0,
        "is_frozen": 1,
        "MC1000": 0.2,
        "GRNDAY": 0
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "id": "frozen_stage_climate_class_2",
      "description": "Frozen stage for climate class 2 (PREGRN = 60%). When frozen, MCWOOD equals PREGRN (0.6)."
    },
    {
      "plots": [
        {
          "id": "mcwood_green",
          "x": {
            "label": "time",
            "variable": "t"
          },
          "type": "line",
          "description": "MCWOOD over time (should be constant at 1.59)",
          "y": {
            "label": "MCWOOD (dimensionless)",
            "variable": "MCWOOD"
          }
        }
      ],
      "parameters": {
        "CLIMAT": 2,
        "is_greenup": 0,
        "is_frozen": 0,
        "MC1000": 0.2,
        "GRNDAY": 0
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "id": "green_stage_climate_class_2",
      "description": "Green stage for climate class 2 at MC1000 = 20%. MCWOOD = (-5 + 8.2*20)/100 = 1.59 (159%)."
    },
    {
      "plots": [
        {
          "id": "mcwood_greenup",
          "x": {
            "label": "time",
            "variable": "t"
          },
          "type": "line",
          "description": "MCWOOD over time during greenup",
          "y": {
            "label": "MCWOOD (dimensionless)",
            "variable": "MCWOOD"
          }
        }
      ],
      "parameters": {
        "CLIMAT": 2,
        "is_greenup": 1,
        "is_frozen": 0,
        "MC1000": 0.15,
        "GRNDAY": 14
      },
      "time_span": {
        "start": 0,
        "end": 1
      },
      "id": "greenup_stage",
      "description": "Greenup stage with GRNDAY = 14, climate class 2. Shows transition behavior."
    }
  ]
}
```

</details>
