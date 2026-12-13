# Requirements traceability

Each requirement is satisfied by an element of the architecture (`satisfy` link in `HydrogenAircraftSatisfaction`) and, where it is quantified, verified by an `assert constraint` in `HydrogenAircraftVerification`. Margins are hand-calculated from the model's inputs.

| ID | Requirement | Satisfied by | Verification check | Actual | Required | Margin |
|---|---|---|---|---|---|---|
| HA-001 | Seat capacity at least the mission passenger count | `prototype.airframe` | `seatCapacityCheck` | 72 | 70 | +2.9 % |
| HA-002 | Hydrogen on board supports the design range after climb, descent and reserve | `prototype` | `rangeCheck` | 1,714 km | 1,500 km | +14.3 % |
| HA-003 | Fuel-cell rated power covers peak demand with margin | `prototype.fuelCell` | `fuelCellPowerCheck` | 3.80 MW | 3.66 MW | +3.9 % |
| HA-004 | Usable hydrogen covers the full mission including reserve | `prototype.hydrogenStorage.tank` | `hydrogenCapacityCheck` | 680 kg | 615.7 kg | +10.4 % |
| HA-005 | Cooling capacity covers waste heat at rated power | `prototype.thermalManagement` | `heatRejectionCheck` | 4.0 MW | 3.8 MW | +5.3 % |
| HA-006 | Emergency battery supplies essential loads for the required endurance | `prototype.electricalPower.emergencyBattery` | `emergencyEnergyCheck` | 108 MJ | 90 MJ | +20 % |
| HA-007 | Delivery system supplies the fuel-cell flow at rated power | `prototype.hydrogenStorage.delivery` | `deliveryFlowCheck` | 0.070 kg/s | 0.0633 kg/s | +10.5 % |
| SAF-001 | Containment of liquid hydrogen in normal operation | `prototype.hydrogenStorage.tank` | not yet verified (needs structural and hazard analysis) | – | – | – |
| SAF-002 | Leak alarm at or below 25 % LFL and within 2 s | `prototype.hydrogenStorage.leakDetectors` | `leakThresholdCheck`, `leakDetectionTimeCheck` | 10 % LFL, 1.5 s | at most 25 % LFL, 2 s | within limits |
| SAF-003 | Isolation valves close within 5 s of a confirmed leak | `prototype.hydrogenStorage.delivery.isolationValves` | `valveClosureCheck` | 2 s | at most 5 s | within limit |
| SAF-004 | Fuel-cell failure or loss of main power leads to battery supply of essential loads | `prototype.aircraftControl` | behavioural: `emergencyPowerOperation` state | – | – | – |
| SAF-005 | Emergency landing from every emergency state, then safe shutdown that purges and secures hydrogen | `prototype.aircraftControl` | behavioural: `emergencyLanding` and `safeShutdown` states | – | – | – |

## How the checks are built

- Quantified requirements declare an `actual` and a `required` attribute and a `require constraint`.
- The requirement usage binds `actual` to an architecture attribute and `required` to a derived value in `DesignBasis`.
- The verification cell evaluates each requirement usage with `AtLeast` or `AtMost`, so the check holds no value of its own.

## Open items

- SAF-001, SAF-004 and SAF-005 have no numeric check. They are covered by the architecture and the state machines and need analysis or simulation to verify.
- The thresholds in SAF-002 and SAF-003 are proposed targets.
