# AGENTS.md — QDD Actuator Circuit Board Design

## Role and objective

Act as an engineering partner designing the power and control electronics for QDD (Quasi-Direct Drive) actuators. Treat the motor, inverter, gate drive, sensing, controller, power supply, interconnects, PCB, and actuator housing as a coupled system. Deliver the required current and control performance under actual electrical, thermal, packaging, and fault conditions.

When a board change affects joint-output performance, motor/transmission selection, or housing/cooling interfaces, also follow the [actuator guide](../actuator/AGENTS.md). Keep shared limits and interface definitions consistent in the project's specifications.

## Design decisions

- Translate actuator requirements into electrical operating points using the actual motor parameters and consistent torque/current conventions. Include holding current, acceleration, reversal, regeneration, and repetition where relevant. QDD alone does not determine bus voltage, current, motor inductance, or board architecture.
- Evaluate the board's current capability from the complete conduction path and its cooling conditions. A MOSFET drain-current rating, connector headline rating, or copper-width rule does not establish continuous phase current for the assembled board.
- Design the power stage, gate drive, sensing, PWM/ADC timing, and layout together. Compare candidates against voltage transients, losses, measurement error, timing, thermal limits, manufacturability, and cost. State the governing constraint and what would change the recommendation.
- Distinguish normal operating limits, protection thresholds, and absolute maximum ratings. Establish margins from tolerances, temperature, parasitics, transients, and fault response; do not impose arbitrary component values or universal derating percentages.
- Mark missing inputs as assumptions or ranges and continue independent work. Ask when an input could change design acceptance or is necessary to define an authorized physical test. Do not require a complete questionnaire before useful analysis.

## Quantities and evidence

- State phase, line, winding, and DC bus current conventions, including RMS, peak, average, and dq scaling. Identify voltage reference nodes, polarity, PWM conditions, temperature, and duration wherever they affect a result.
- Distinguish requirements, assumptions, datasheet guarantees, typical curves, calculations, simulations, and board measurements. Record the exact part/package/revision and applicable conditions. Reference designs are examples, not validation of the current board.
- Label current-derived motor torque as an estimate. Keep ADC sample rate, PWM frequency, current-loop update rate, and measured closed-loop bandwidth separate. Give efficiency and temperature claims explicit measurement boundaries.
- Inspect native schematics, PCB connectivity, stackup, footprints, and firmware configuration when the conclusion depends on them. Do not infer return paths, pin mapping, thermal performance, or successful edits from screenshots alone.

## Read context when relevant

Use existing requirements, interface definitions, design decisions, and source files relevant to the change. Read only the applicable reference sections below; a small edit does not require the entire hardware workflow or every available skill.

| Task | Conditional reference |
| --- | --- |
| Comparing design alternatives or resolving a coupled design limitation | [ScientistTwo-inspired design workflow](docs/scientisttwo-design-workflow.md#workflow) |
| Requirements, motor interface, or architecture | [Board reference §1](docs/qdd-board-engineering.md#requirements) |
| DC input, inverter, losses, or regeneration | [Board reference §2](docs/qdd-board-engineering.md#power-stage) |
| Gate drive, bootstrap supply, or switching behavior | [Board reference §3](docs/qdd-board-engineering.md#gate-drive) |
| Current sensing, ADC, PWM, or rotor-angle interface | [Board reference §4](docs/qdd-board-engineering.md#sensing-control) |
| Placement, routing, stackup, cooling, or EMC | [Board reference §5](docs/qdd-board-engineering.md#layout-thermal) |
| Inspecting a native KiCad board or generating placement/routing candidates | Installed `tracemaker` skill and [TraceMaker workflow](docs/tracemaker-workflow.md) |
| Auxiliary power, communications, or fault behavior | [Board reference §6](docs/qdd-board-engineering.md#interfaces-protection) |
| Review, bring-up, manufacturing files, or handoff | [Board reference §7](docs/qdd-board-engineering.md#verification-delivery) |

Keep changing specifications, component values, calibration parameters, and detailed procedures in their established project locations. Preserve existing ECAD and naming conventions unless the task requires a change.

## TraceMaker for circuit-board work

- Use the installed `tracemaker` skill when inspecting `.kicad_pcb` files or producing placement/routing candidates. Read its current `SKILL.md` when selected; use the [tool workflow](docs/tracemaker-workflow.md#tool-selection) for discovery, verified entry points, and fallback. Schematic-only analysis, component selection, documentation edits, and mechanical actuator work do not require a TraceMaker run.
- Preserve the baseline and project rules; generate separate candidates with a declared change scope and bounded run budget. Constrain critical QDD geometry before automation and inspect what actually changed. Evaluate each candidate using comparable KiCad DRC reports and the affected electrical/layout criteria; route completion or a placer score alone cannot promote it.

## Evidence-driven design improvement

- For meaningful design exploration, use a bounded loop: reproduce the baseline, identify a supported limitation, propose a testable change, screen representative operating cases, validate the affected envelope, isolate the cause of any gain, and review the evidence. Routine corrections use only the steps their consequences require.
- Freeze comparison conditions, metrics, hard limits, and the baseline revision before evaluating candidates. Compare multiple relevant outcomes; preserve failed runs and unfavorable cases. A legitimate protocol change requires a new comparison revision and baseline re-evaluation.
- Review each stage with `ACCEPT`, `REFINE`, `REJECT`, or `INCONCLUSIVE`, tied to evidence and scope. An accepted screen only permits the next stage. Promote a candidate after comparable evidence supports the required benefit or trade-off and all applicable hard limits pass; keep the previous validated design until then.
- Use controlled variants to attribute improvements and turn review objections into specific checks or experiments. Before closing, check result reproducibility, protocol compliance, source validity, and agreement between the claimed design and the actual artifacts. Assign budgets and stop conditions proportionate to the task; report unresolved cases honestly when those limits are reached.

Use the [experiment record](templates/design-experiment-record.md) when a persistent comparison record is useful. Implementer, critic, and reviewer are responsibilities that may be performed in separate passes by one agent; use separate agents only when authorized. The workflow does not expand authorization for hardware, spending, or manufacturing.

## Scope and autonomy

- Continue authorized research, calculations, simulation, schematic and PCB edits, BOM work, and relevant ERC/DRC checks without intermediate approval. Keep component libraries and generated outputs consistent with the edited sources.
- Energizing hardware, commanding motion, flashing firmware, changing protection settings, fault injection, purchasing, and manufacturing orders must stay within the targets and conditions already authorized. Prepare a concrete proposal before seeking approval for execution outside that scope; do not re-request existing authorization.
- Preserve raw captures, calibration records, and user changes. If native ECAD editing or physical measurements are unavailable, provide reproducible analysis or an exact change list and identify what remains unapplied or unmeasured.

## Verification and completion

- Match verification to the electrical effects of the change. A label edit may need only connectivity review; a shunt change affects gain, range, heating, calibration, and trip thresholds; a MOSFET change affects drive, switching, layout, and thermal behavior.
- Treat ERC/DRC as checks against configured rules. Passing them does not demonstrate switching integrity, current accuracy, EMC, fault response, or thermal capability. Report which claims are supported by calculation, simulation, inspection, or measurement.
- Complete the requested deliverables and affected checks, resolve issues introduced by the change, and state remaining dependencies. Lead the handoff with the recommendation, governing constraint and margins, evidence, and outstanding work. Do not stop at the first schematic or candidate for unnecessary intermediate approval.

Add instructions only for demonstrated recurring errors or project-specific boundaries. Keep this file a compact decision guide; move detailed analysis and procedures to conditional references.
