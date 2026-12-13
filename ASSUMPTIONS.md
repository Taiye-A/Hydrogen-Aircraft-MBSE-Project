# Assumptions register

Every input to the model lives in the package `HydrogenAircraftDesignBasis`. This register lists each one with its unit, its type and the reason for the value.

**Types:** **M** mission requirement · **A** engineering assumption · **D** design choice (verified against a derived requirement) · **P** physical property · **T** proposed safety target (to be confirmed by hazard analysis).

All values are SI. The unit is the suffix of the attribute name.

## Mission

| Attribute | Value | Unit | Type | Rationale |
|---|---|---|---|---|
| `requiredPassengers` | 70 | passengers | M | Project mission |
| `designRange_km` | 1,500 | km | M | Project mission |
| `cruiseSpeed_mps` | 125 | m/s (450 km/h) | A | Below typical turboprop cruise speed, which keeps cruise time and hydrogen use conservative |
| `climbDuration_s` | 900 | s | A | 15 minutes |
| `descentDuration_s` | 900 | s | A | 15 minutes |
| `reserveDuration_s` | 2,700 | s | A | 45 minutes at cruise power; a deliberately conservative reserve |

## Cabin

| Attribute | Value | Unit | Type | Rationale |
|---|---|---|---|---|
| `seatRows` | 18 | rows | D | Gives 72 seats |
| `seatsAbreast` | 4 | seats | D | 2 + 2 layout |

## Propulsion

| Attribute | Value | Unit | Type | Rationale |
|---|---|---|---|---|
| `climbShaftPower_W` | 3,000,000 | W | A | Set by analogy with ~70-seat turboprops; to be replaced by an aerodynamic model |
| `cruiseShaftPower_W` | 2,000,000 | W | A | Same basis |
| `descentShaftPower_W` | 800,000 | W | A | Same basis |
| `driveEfficiency` | 0.93 | – | A | Motor and inverter in series |
| `auxiliaryLoad_W` | 100,000 | W | A | Cryogenic pump, avionics and cabin systems |

## Fuel cell

| Attribute | Value | Unit | Type | Rationale |
|---|---|---|---|---|
| `lowerHeatingValue_Jpkg` | 120,000,000 | J/kg | P | Lower heating value of hydrogen |
| `systemEfficiency` | 0.50 | – | A | Net system efficiency on a lower-heating-value basis, including balance of plant |
| `requiredPowerMargin` | 1.10 | – | A | Margin on peak electrical demand |
| `ratedPower_W` | 3,800,000 | W | D | Verified against 1.10 × peak demand |

## Hydrogen storage and delivery

| Attribute | Value | Unit | Type | Rationale |
|---|---|---|---|---|
| `usableHydrogenMass_kg` | 680 | kg | D | About 10 % above the required mission hydrogen |
| `unusableFraction` | 0.05 | – | A | Residual that cannot be drawn from the tank |
| `liquidDensity_kgpm3` | 70.8 | kg/m³ | P | Liquid hydrogen near its normal boiling point |
| `operatingPressure_Pa` | 200,000 | Pa | A | Typical low-pressure cryogenic tank |
| `designPressure_Pa` | 400,000 | Pa | A | Twice the operating pressure |
| `operatingTemperature_K` | 23 | K | A | Approximate saturation temperature at the operating pressure; confirm with property data |
| `deliveryMaxFlow_kgps` | 0.07 | kg/s | D | About 10 % above the flow at rated power |

## Thermal management

| Attribute | Value | Unit | Type | Rationale |
|---|---|---|---|---|
| `coolingCapacity_W` | 4,000,000 | W | D | Verified against the heat load at rated power; assumes the waste heat leaves through the coolant loop |

## Emergency power

| Attribute | Value | Unit | Type | Rationale |
|---|---|---|---|---|
| `essentialLoad_W` | 50,000 | W | A | Flight controls, avionics and emergency systems |
| `requiredEndurance_s` | 1,800 | s | A | 30 minutes, enough for an emergency descent and landing |
| `batteryUsableEnergy_J` | 108,000,000 | J | D | 30 kWh |

## Safety

| Attribute | Value | Unit | Type | Rationale |
|---|---|---|---|---|
| `leakAlarmThreshold_pctLFL` | 10 | % LFL | D | Design alarm point |
| `leakDetectionTime_s` | 1.5 | s | D | Design detection time |
| `valveClosureTime_s` | 2 | s | D | Design valve closure time |
| `maxAlarmThreshold_pctLFL` | 25 | % LFL | T | Requirement limit, in `HydrogenLeakDetectionRequirement` |
| `maxDetectionTime_s` | 2 | s | T | Requirement limit |
| `maxClosureTime_s` | 5 | s | T | Requirement limit, in `HydrogenIsolationRequirement` |
