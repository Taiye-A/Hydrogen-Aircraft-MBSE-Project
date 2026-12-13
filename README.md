# Hydrogen-Electric Regional Aircraft: a SysML v2 Concept Model

A systems model of a 70-seat, liquid-hydrogen (LH2), fuel-cell-electric regional aircraft with a 1,500 km design range, written in SysML v2 and run in a Jupyter notebook.

The point of the project is **consistency**: one chain of reasoning runs from the mission definition, through sizing calculations, into the architecture, the requirements, the verification checks and the emergency behaviour. No number is typed in two places.

![Logic chain of the model](docs/diagrams/01_logic_chain.png)

## What the model does

- **Sizes the aircraft from the mission.** Shaft power per flight phase becomes electrical demand, hydrogen flow, mission hydrogen mass, fuel-cell rating, heat load and tank volume, using three calculation definitions.
- **Describes a physical architecture** with typed, directional ports, connections and item flows: hydrogen, electrical power, coolant, leak alarms and isolation commands.
- **Writes requirements as checkable statements.** Twelve requirements (HA-001 to HA-007, SAF-001 to SAF-005); the quantified ones compare an actual value from the architecture with a required value from the design basis.
- **Verifies them** with ten `assert constraint` checks and computes the margins.
- **Models behaviour.** An operational state machine follows the mission phases; an emergency state machine captures the causal chain *leak, isolation, fuel starvation, battery power, emergency landing, safe shutdown*.

## Key results (hand-calculated from the model's inputs)

| Check | Actual | Required | Margin |
|---|---|---|---|
| Passenger seats (HA-001) | 72 | 70 | +2.9 % |
| Range (HA-002) | 1,714 km | 1,500 km | +14.3 % |
| Fuel-cell rated power (HA-003) | 3.80 MW | 3.66 MW | +3.9 % |
| Usable hydrogen (HA-004) | 680 kg | 615.7 kg | +10.4 % |
| Cooling capacity (HA-005) | 4.0 MW | 3.8 MW | +5.3 % |
| Emergency battery energy (HA-006) | 108 MJ | 90 MJ | +20 % |
| Hydrogen delivery flow (HA-007) | 0.070 kg/s | 0.0633 kg/s | +10.5 % |
| Leak alarm threshold (SAF-002) | 10 % LFL | at most 25 % LFL | within limit |
| Leak detection time (SAF-002) | 1.5 s | at most 2 s | within limit |
| Valve closure time (SAF-003) | 2 s | at most 5 s | within limit |

The tank holds about 10.1 m³ of liquid hydrogen (680 kg usable plus 5 % unusable).

![Sizing chain](docs/diagrams/05_sizing_chain.png)

## Repository contents

| Path | Content |
|---|---|
| `hydrogen_aircraft_model.ipynb` | The SysML v2 model: 12 code cells, run top to bottom |
| `docs/Hydrogen_Aircraft_Model_Report.docx` | Full written report |
| `docs/ASSUMPTIONS.md` | Every input value, its unit, its type and its rationale |
| `docs/REQUIREMENTS_TRACEABILITY.md` | Requirement, satisfying element, check and margin |
| `docs/diagrams/` | Diagrams used in this README and the report |

## Model walkthrough

| Cell | Package | Purpose |
|---|---|---|
| 1 | `HydrogenAircraftCalculations` | Calculation library: electrical demand, hydrogen flow rate, heat rejection |
| 2 | `HydrogenAircraftDesignBasis` | Mission, assumptions and design choices typed once; derived sizing values |
| 3 | `HydrogenAircraftFlows` | Items that flow between subsystems |
| 4 | `HydrogenAircraftFlowInterfaces` | Directional ports for each flow |
| 5 | `HydrogenAircraftEvents` | Operational and safety events |
| 6 | `HydrogenAircraftActions` | Operational and emergency actions |
| 7 | `HydrogenAircraftOperationalBehaviour` | State machine from power-up to shutdown |
| 8 | `HydrogenAircraftEmergencyBehaviour` | State machine for leak, power loss and landing |
| 9 | `HydrogenAircraftModel` | Physical architecture, connections and flows |
| 10 | `HydrogenAircraftRequirements` | Quantified and behavioural requirements |
| 11 | `HydrogenAircraftSatisfaction` | Which element is responsible for each requirement |
| 12 | `HydrogenAircraftVerification` | Ten constraint checks and the margins |

### Architecture

![Architecture](docs/diagrams/02_architecture.png)

### Behaviour

The emergency state machine models closing the isolation valves as the cause of fuel starvation. The single hydrogen supply is cut, so a fuel-cell failure is the expected consequence of a leak response, not an independent second fault.

![Emergency states](docs/diagrams/03_emergency_states.png)

![Operational states](docs/diagrams/04_operational_states.png)

### Traceability

![Traceability](docs/diagrams/06_traceability.png)

## Design decisions worth knowing about

- **Single source of truth.** Assumptions live in `DesignBasis`, derived values are calculated there, and requirement thresholds live in the requirement. The architecture binds to the design basis instead of repeating values.
- **Units in the names.** Everything is SI and the unit is the attribute-name suffix (`_kg`, `_W`, `_s`, `_Pa`, `_K`, `_mps`, `_kgps`), so a wrong unit is visible in review.
- **Directional ports.** Each flow has an out port and an in port, so a connection always runs from source to sink.
- **Confirmed events.** Safety events such as `HydrogenLeakConfirmedEvent` are raised only after the detection logic has confirmed the condition, so the transitions need no extra guards.
- **Quantified safety requirements.** Leak-alarm threshold, detection time and valve closure time are numeric and checked, not described as "appropriate".

## Running the model

1. Install a SysML v2 Jupyter kernel. This project was written for the Pilot Implementation kernel, for example `conda install conda-forge::jupyter-sysml-kernel` (it needs a Java runtime). Other SysML v2 kernels exist; syntax support differs between releases.
2. Start Jupyter, open `hydrogen_aircraft_model.ipynb` and select the **SysML** kernel.
3. Run all cells from the top. Each cell prints `Package <name> (<id>)` when it is accepted.

Optional: after the model loads, you can evaluate values and draw views with kernel commands, for example `%eval HydrogenAircraftDesignBasis::designBasis.achievableRange_km` or `%viz --view=Interconnection HydrogenAircraftModel::prototype`. Command names and options depend on the kernel release.

## Limitations

This is a preliminary **concept** model, not a certified design.

- Power levels are set by analogy with ~70-seat turboprops. There is no aerodynamic model and no mass or centre-of-gravity model, so range follows from energy only.
- Take-off peak power, boil-off, insulation performance and cabin loads are not modelled separately.
- Safety thresholds (10 % LFL alarm, 2 s detection, 5 s closure) are proposed targets that a hazard analysis must confirm.
- Behaviour is checked by structure and review. The state machines are not simulated.
- Units are encoded in names rather than checked by the kernel's quantity library.

## Possible next steps

- Replace assumed shaft power with a simple aerodynamic and mass model so range and power are derived.
- Add boil-off and insulation performance to the tank.
- Add redundancy options (second stack or second supply path) and compare them against the fault chain.
- Move to the ISQ and SI quantity libraries for dimension-checked values.
- Add a hazard analysis that justifies the safety thresholds.

## Author

Taiye Asonibare, MSc Aerospace Engineering (University of Salento), with research and industry experience in systems and digital engineering, including an internship at EnginSoft.

## Licence

MIT, see [LICENSE](LICENSE).
