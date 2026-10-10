# QDD Actuator Circuit Board Engineering Reference

Read the sections relevant to the current decision. This is not a mandatory sequence for every edit. It covers motor power and control electronics, whether integrated on one board or distributed across boards. The project's actual motor, architecture, component documentation, and approved operating envelope determine applicability.

For iterative candidate evaluation, use the [ScientistTwo-inspired workflow](scientisttwo-design-workflow.md#workflow). This engineering reference supplies the domain checks; the workflow supplies baseline control, staged experiments, critique, and promotion decisions. Read only the sections needed by the current hypothesis.

<a id="requirements"></a>

## 1. Requirements and architecture

Use this section when defining a board or changing its principal interfaces. Reuse established requirements and resolve only missing inputs that affect the decision.

| Input | Conditions to establish |
| --- | --- |
| Motor | Winding connection, resistance and inductance conventions and variation, pole pairs, torque/back-EMF constants, current limits, maximum electrical frequency, and position sensing |
| Actuator duty | Required torque–speed trajectory, holding intervals, peak duration, repetition, acceleration, reversal, externally driven motion, and fault loads |
| DC source | Minimum/nominal/maximum voltage, sag, source and cable impedance, disconnect behavior, and ability to absorb regenerative power |
| Electrical performance | Continuous and peak phase current, current-error budget, ripple target, control response, modulation range, and allowable latency |
| Packaging and cooling | Outline, stackup constraints, mounting, motor and housing heat, thermal interface, airflow, connectors, cable routing, and service access |
| Interfaces | Encoder or other angle source, motor phases, auxiliary rails, communication physical layer, grounding, shields, debug, and programming |
| Fault and production requirements | Defined responses to faults, test access, applicable environmental requirements, fabrication capabilities, quantities, and cost |

Translate joint torque through the transmission and motor model before deriving current demand. Keep motor electromagnetic torque, motor-shaft torque, and joint output torque distinct. A stationary joint can require sustained current; assess electrical and thermal operating points during holding as well as motion.

For a motor with `p` pole pairs and mechanical speed `n_m` in rpm, `f_e = p·n_m/60`. Use electrical frequency and required response to assess processing and sensing timing. Do not select PWM frequency or a controller from mechanical speed alone.

Check voltage feasibility across the required torque–speed trajectory at the minimum available DC-link voltage, including source sag and relevant device/interconnect drops. Use a consistent motor model for back-EMF, resistive drop, inductive dynamics, and dq coupling where applicable; compare required voltage with the usable modulation range after sampling-window and duty constraints. If field weakening is required, include its additional current, losses, motor limits, and control behavior. A phase-current rating alone does not establish the torque–speed envelope.

Choose integrated or discrete power stages, sensing topology, controller resources, and board partitioning from the requirements. Do not prescribe a particular MCU, gate driver, bus voltage, layer count, or communication protocol without a project reason. Device integration and high-side supply choices are discussed in [TI's BLDC driver selection guide, SLVAES1A](https://www.ti.com/lit/an/slvaes1a/slvaes1a.pdf); its example circuits and values are not default selections for this project.

<a id="power-stage"></a>

## 2. DC input, power stage, losses, and regeneration

Evaluate the complete current and energy path: source, cable, input protection, DC link, switching devices, shunts, copper and vias, phase connectors, and motor. Include reverse current paths and source disconnection where relevant.

| Decision | What establishes suitability |
| --- | --- |
| Switching device | Voltage stress including overshoot, actual gate voltage, hot on-resistance, switching energy, reverse recovery, package limits, and applicable safe operating area |
| DC-link capacitance | Effective capacitance at bias and temperature, ripple current, ESR/ESL, placement, lifetime, and transient energy |
| Input protection | Reverse polarity, inrush, disconnect and reverse-current behavior, voltage/current limits, and interaction with regeneration |
| Conduction path | Device, shunt, copper, via, connector, and cable losses under the same waveform and cooling conditions |
| Braking or energy return | Energy per event, repetition, supply/BMS acceptance, disconnection cases, clamp limits, and dissipation capability |

Useful first-pass relations, with explicit waveform and boundary assumptions:

| Relation | Scope and limitation |
| --- | --- |
| `P_cond,k = (1/T)·∫channel-on i_D,k(t)²·R_DS(on),k(T_j,V_GS)dt` | Integrate channel-on intervals within the full averaging period `T`. Account for diode losses separately; do not assign full phase RMS current to every device. |
| `P_sw,k ≈ f_sw,k·ΣE_event,k` | Sum the switching events occurring per actual switching cycle. Event energy depends on voltage, current, gate drive, parasitics, and temperature; avoid double-counting recovery or capacitive energy already included. |
| `P_shunt = mean[i_shunt(t)²·R_shunt(T)]` | Use the current through that shunt. A low-side or DC-link shunt waveform need not equal the full phase-current waveform. |
| `ΔE_C = 0.5·C_eff·(V_limit²−V_start²)` | Capacitor energy headroom for approximately constant effective capacitance over the interval; otherwise integrate `V·C(V)dV`. Compare with net returned energy after other sinks and include ESR/ESL transients separately. |

Do not turn an absolute maximum or a short-pulse current rating into a continuous board rating. Use hot losses, mounting conditions, and device stress together. Input current limiting can operate a protection MOSFET in its linear region; check the relevant pulse duration, temperature, and safe operating area. [Infineon's protection-switch application note](https://www.infineon.com/assets/row/public/documents/24/42/infineon-mosfet-optimos-linear-fet-application-as-protection-in-battery-powered-applications-applicationnotes-en.pdf) explains why low on-resistance alone does not establish suitability for that duty.

Regeneration must have an identified energy destination. Evaluate bus rise, allowable braking power, and repetitive thermal load. A TVS pulse rating does not establish capability for repeated braking events. Turning off gate commands can leave current paths through device diodes; describe the resulting electrical state. [TI's discussion of regeneration and supply pumping, SSZTCH8](https://www.ti.com/document-viewer/lit/html/SSZTCH8) illustrates the energy-return mechanism in a brushed-motor example; evaluate the actual inverter and modulation for this board.

<a id="gate-drive"></a>

## 3. Gate drive and switching behavior

Assess the driver, switching device, supply, and physical gate/source loop together. Check gate-voltage limits, usable drive voltage, source/sink capability, propagation mismatch, dead time, Miller coupling, negative switch-node excursions, and fault behavior where relevant.

- Estimate switching-related gate-supply demand with `P_gate ≈ Σ Q_g,k·V_drive,k·f_charge,k`, using the actual charge events and applicable gate-charge conditions. Include quiescent consumption and supply-conversion losses separately. The expression does not directly give heat dissipated in the driver IC alone.
- Select gate resistors or programmable drive strength from switching behavior, losses, overshoot, and noise. Verify actual `V_GS` at the device. A logic-level PWM waveform does not establish adequate gate enhancement or absence of false turn-on.
- Establish dead time from actual turn-off behavior and timing variation. Increasing it also changes diode conduction, loss, and low-speed voltage distortion. Do not assume one nominal value remains valid after a device or driver change.
- For bootstrap supplies, verify initial charging, maximum on-time, refresh opportunities, leakage, gate charge, and bias-dependent effective capacitance. Determine how near-100% and sustained high-side duty are supported by the selected architecture; do not assume all bootstrap or charge-pump drivers behave alike.
- Examine reset, undervoltage, partially powered states, and missing controller clocks. Confirm the physical gate state and recovery behavior, including any latch or retry policy.

Common-source inductance and gate-loop parasitics can alter the switching waveform; [Infineon's MOSFET gate-drive application note](https://www.infineon.com/assets/row/public/documents/24/42/infineon-gate-drive-for-power-mosfets-in-switchtin-applications-applicationnotes-en.pdf) provides the device-level background. Verify behavior on the actual layout when a conclusion depends on parasitics. High-side supply and duty-cycle options are also covered by [TI's driver architecture guide](https://www.ti.com/lit/an/slvaes1a/slvaes1a.pdf).

<a id="sensing-control"></a>

## 4. Current sensing, ADC timing, and rotor-angle interfaces

Choose the sensing topology from the required observable currents, dynamic range, common-mode behavior, losses, and available sampling windows. For single-shunt, two-shunt, three-shunt, inline, or isolated sensing, state what is measured directly and what is reconstructed. Identify unavailable measurement intervals and how the control implementation handles them.

For a linear shunt channel, `V_ADC ≈ V_bias + G·R_shunt·I_shunt`, with the sign defined by wiring. An ideal conversion increment is `ΔI_LSB ≈ V_ADC_span/(2^n·G·R_shunt)`. This is quantization resolution, not total current accuracy. Verify amplifier input/output limits and ADC range in both current directions.

| Review area | Relevant contributors |
| --- | --- |
| Error budget | Shunt tolerance and TCR, self-heating, amplifier offset/gain/drift, reference error, ADC gain/offset/noise, calibration, and residual temperature effects |
| Dynamic response | PWM common-mode steps, amplifier overload recovery, filter delay, settling, ADC acquisition, and channel skew |
| Sampling | PWM trigger location, blanking, switching edges, valid conduction intervals, modulation extremes, and reconstruction assumptions |
| Low-current control | Noise and offset relative to commanded current, dead-time effects, quantization, and valid calibration conditions |
| Angle and timing | Pole pairs, electrical/mechanical angle, direction and zero, sensor latency, supply integrity, signal levels, and behavior at startup or standstill |

Build a timing budget from switching transition to usable sample, computation, and duty update. Base usable sample windows on the actual PWM and sensing arrangement; the ADC's maximum sample rate alone does not establish feasibility. Ensure a current-polarity or phase-order change also updates the control convention.

When sensing filters, ADC timing, PWM/update rate, or current-controller settings change, reassess closed-loop response using the actual motor parameters and end-to-end delay. Check the project's stability and transient-response criteria across the affected range, including voltage/current saturation and recovery. State the bandwidth criterion and distinguish modeled margins from measured responses. [TI's current-loop application report, SPRACL1B §§11.7–11.8](https://www.ti.com/lit/an/spracl1b/spracl1b.pdf), illustrates the relationships between timing, modulation headroom, bandwidth, and phase margin; use the actual board's criteria and conditions.

Verify common-mode range and transient recovery for the actual sensing location. [TI's INA240 datasheet](https://www.ti.com/lit/ds/symlink/ina240.pdf) provides an example of PWM rejection, range, gain, and bandwidth specifications. It is a reference for interpreting such specifications, not a mandatory component choice. A nominal bandwidth figure or successful static calibration does not establish current accuracy during switching.

When assessing current ripple, use the motor's applicable resistance, inductance, back-EMF, bus voltage, and switching states. The interval relation `di/dt ≈ (v_applied−e−R·i)/L_eff` is an initial approximation with consistent phase or axis definitions. Account for winding connection, coupling, saturation, and modulation when they materially affect the conclusion.

<a id="layout-thermal"></a>

## 5. PCB layout, thermal paths, and EMC

Review actual connectivity and geometry. Establish stackup, copper thickness, fabrication constraints, return references, and enclosure contact before making claims about current handling or noise.

For native KiCad inspection and placement/routing candidates, use the installed `tracemaker` skill through the [TraceMaker workflow](tracemaker-workflow.md). Translate the design intent below into fixed geometry, project rules, and explicit review criteria before automation. Recheck the affected paths after placement, routing, and zone refill; geometric optimization does not establish electrical performance.

| Area | Design intent to verify |
| --- | --- |
| Commutation loop | Local DC-link bypass placement and a short, low-inductance path through the switching devices and capacitor |
| Gate loop | Short drive and source-return loop, controlled shared-source impedance, and gate components placed for their intended function |
| Sensing | Kelvin pickup at shunt terminals, paired sense routing, defined references, and separation from switching fields |
| Return paths | Continuous references for sensitive and fast signals; separation by placement and current path, with device-specific ground connections |
| Switch nodes | Copper area and adjacency chosen for both losses and capacitive noise coupling |
| Current paths | Neck-downs, pads, vias, plane sharing, connector transitions, and thermal contact under the actual waveform |

These loop and sensing considerations are illustrated in [TI's motor-driver layout guide, SLVA959B](https://www.ti.com/lit/an/slva959b/slva959b.pdf). Apply the selected device's recommendations to the actual topology. Avoid universal trace widths, automatic analog/digital plane splitting, or a fixed via count detached from the stackup and return paths.

Assess heat sharing with the motor and housing as well as board self-heating. Use the assembled thermal path, including copper, dielectric, interfaces, mounting pressure where relevant, and ambient conditions. Datasheet junction-to-ambient thermal resistance reflects its stated test environment; do not apply it unchanged to a different enclosure and PCB. Label calculated junction temperatures separately from measured case or board temperatures.

Check component spacing, mounting holes, insulation, and connector accessibility against actual working voltage, transients, environment, and applicable project standards. Record the edition and assumptions when a standard is used; do not invent a clearance from nominal bus voltage alone.

For EMC work, identify the switching source, coupling path, and affected circuit or cable. Evaluate filtering, shielding, connector return paths, and edge-rate changes against losses and signal behavior. Use measurements or suitable analysis for compliance claims; an ERC/DRC result or visually tidy routing is not such evidence.

<a id="interfaces-protection"></a>

## 6. Auxiliary power, communications, and fault behavior

Verify rail limits, sequencing, startup load, brownout, and back-power paths through signal pins. Include the encoder, current references, communication transceivers, debug connection, and gate supplies when relevant. For external cables, evaluate termination, topology, common-mode range, grounding/shield connection, and transient protection for the actual interface.

Describe fault behavior as a path from detection to physical action:

`fault → detector and threshold → worst-case response delay → gate/power action → resulting electrical state → recovery condition`

| Fault class | Questions that determine the implementation |
| --- | --- |
| Overcurrent or short circuit | What current is observable, which threshold and blanking apply, and can the complete shutdown path act before device stress exceeds its limit? |
| Bus overvoltage or regeneration | Where does energy go, what remains connected after shutdown, and what happens if the source stops accepting current? |
| Undervoltage, reset, or software failure | What sets gate states independently of normal application execution, and what happens during partial power or a stalled controller? |
| Excess temperature | What is actually sensed, how far does it lag the critical junction or winding, and what derating, shutdown, and restart behavior follows? |
| Encoder or communication failure | Which stale, invalid, or missing signals are detected, and what current or motion command remains active? |

When the required reaction time cannot depend on application software, use a hardware response path supported by a delay and stress analysis. Distinguish current limiting, gate disable, coast, phase shorting, braking, and power isolation. Define the appropriate state from electrical and mechanical requirements; disabling torque can allow a loaded joint to move.

Protective thresholds need tolerance and temperature analysis, including the detector, sensing path, blanking, and actuation delay. Coordinate them with normal current limits and the operating envelope. A configured protection register alone is not evidence that the complete protection path works. Do not claim functional-safety certification from an ordinary enable or fault pin.

<a id="verification-delivery"></a>

## 7. Verification, bring-up, manufacturing, and handoff

Choose checks that address the affected decision. The examples below are conditional, not a requirement to repeat the full board qualification for each edit.

| Change | Coupled checks |
| --- | --- |
| Shunt value, sensing gain, or filter | Range, noise/error, heating, settling, ADC timing, calibration, protection thresholds, closed-loop response, and saturation recovery |
| MOSFET or gate-driver substitution | Pin/footprint compatibility, drive voltage/charge, timing, switching stress, losses, and thermal behavior |
| PWM frequency or modulation | Switching and gate-supply loss, ripple, sampling windows, processing budget, voltage/duty limits, noise, closed-loop response, and saturation recovery |
| Stackup, copper, connector, or mounting | Current path, return path, spacing, mechanical fit, and heat flow |
| Communication or encoder interface | Levels, timing, grounding, termination, error detection, and partial-power behavior |

### Source and design-rule checks

Check symbol-to-footprint pin mapping, package variant, exposed-pad connection, connector orientation, component ratings, and assembly population against authoritative component and manufacturing information. Synchronize schematic and PCB connectivity and use project-specific ERC/DRC rules. Record the reason for a waived violation; do not hide an unresolved electrical issue by weakening the rules.

For TraceMaker candidates, preserve the matching project/rule files and compare baseline and final KiCad DRC findings by type, location, and disposition, including remaining unconnected items and exclusions. Review the saved board and critical geometry as described in [candidate verification](tracemaker-workflow.md#candidate-verification). A rule suggested by TraceMaker counts as checked only after its intended constraint is present and active in the validation project.

Use named physical quantities and clear interfaces in calculations and firmware configuration. Preserve units, current conventions, phase order, hardware revision, and calibration version. Comments and design notes should explain verified assumptions, limits, and decisions that names and structure cannot express.

### Physical evidence when testing is in scope

Define the measurement, acceptance criterion, setup, and authorized operating limits before testing. Select the next test to resolve the current uncertainty. Examples include unpowered connectivity, auxiliary-rail startup, gate behavior, sensing calibration, switching under load, regenerative response, and thermal or fault characterization. Do not execute destructive or motion-producing tests merely because they appear in this reference.

Record board and BOM revision, firmware/configuration, source, load or motor, cables, cooling, and probe setup. Measure gate-to-source and switching voltages with instruments and probing appropriate to their reference, common-mode voltage, bandwidth, and transient behavior. A bench-supply current limit does not by itself bound energy already stored in local capacitors.

Preserve raw captures, timestamps, and calibration. Distinguish current reported by the board from an independent reference measurement, and distinguish measured component temperature from an inferred junction temperature. If only analysis or simulation was performed, report physical verification as pending without withholding the completed analysis.

### Deliverables and completion

For a review, deliver actionable findings with exact component/net/location references, the condition that triggers the issue, the consequence, and the proposed correction. For an edit, identify the changed sources and affected checks. If native files could not be edited, state that explicitly.

When fabrication or assembly preparation is requested, keep schematic, PCB, libraries, exact-MPN BOM with population variants, and generated manufacturing files on the same revision. Verify applicable stackup and fabrication notes, drills and layer outputs, assembly drawings, and placement origins/orientations. Create only the outputs needed for the requested scope.

Lead the handoff with the recommendation or completed change, governing constraints and margins, supporting evidence, and remaining dependencies. Separate design-rule checks, calculations, simulations, bench results, and formal qualification. Successful exports do not establish that a board has been built or tested.

This reference combines general engineering relationships with design guidance. Linked manufacturer documents support the associated background discussion, not the current board's component selection or measured performance. Original web sources were reviewed on 2026-09-12; the added current-loop reference was checked on 2026-10-10. Confirm the applicable device revision when making a component-specific decision.
