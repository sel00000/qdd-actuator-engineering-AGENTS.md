# QDD Actuator Engineering Reference

Read only the sections relevant to the task. This is a reference, not a checklist to execute for every change. Numerical examples do not replace approved project specifications. Actual requirements, component datasheets, and test records take precedence.

For significant design comparisons, use the [ScientistTwo-inspired actuator workflow](scientisttwo-actuator-workflow.md#workflow) to control the baseline, hypotheses, experiments, critique, and selection. This reference defines the engineering questions to check. A design review or comparison record does not establish that an actuator has been built or tested.

<a id="requirements"></a>

## 1. Requirements and design space

Use this section when defining requirements or selecting major components. If requirements already exist, update only what the current change needs.

| Input | Conditions needed for design decisions |
| --- | --- |
| Application and loads | Joint location, range of motion, link inertia, external forces, gravity, friction, and whether impacts or landings occur |
| Torque and speed | Output-shaft time histories or simultaneously required operating points; acceleration and stationary holding intervals |
| Peak and continuous operation | Peak duration, repetition period, recovery time, initial temperature, and required operating duration |
| Power supply | DC bus voltage range and sag, supply and drive current limits, and ability to accept regenerative power |
| Packaging and mass | Outer diameter, length, through-bore and routing space, mounting interfaces, and components included in module mass |
| Thermal conditions | Ambient temperature, cooling method, heat path through the actual mounting structure, and winding, magnet, and electronics temperature limits |
| Interaction and control | Allowable backdrive torque, backlash, deflection, torque error, required response, and behavior on power loss |
| Life and manufacturing | Load cycles, impact conditions, environment, machining and assembly capabilities, maintenance, quantity, and cost |

Do not require every field to be filled before proceeding. Assume low-impact values explicitly, and use range comparisons or sensitivity analysis to narrow inputs that could change the decision. Distinguish targets, hard limits, and preferences.

Select the motor and gear ratio together. Under the same requirements, compare feasible candidates by mass, thermal behavior, inertia, backdrive resistance, and manufacturing cost. Record the limiting constraint for rejected candidates. If the choice between commercial components and a custom design is open, assess the required performance margin and fabrication effort. Do not prescribe a candidate count or ratio ceiling solely by convention. [MIT's actuator design research](https://biomimetics.mit.edu/research/1a9ba04b-d200-4743-b8fc-bf231f3231f0/) also examines motor and ratio selection together; its optimum should not be transferred directly to another joint.

## 2. Shaft conventions, basic calculations, and validity

These relations support an initial assessment of a fixed-ratio, single-degree-of-freedom rotary transmission. Choose positive directions for the motor and output shafts such that `ω_m = N·ω_out`, with `N > 0`. Use N·m for torque, rad/s for speed, and kg·m² for inertia by default. State the conversion when using rpm.

| Relation | Interpretation and limitations |
| --- | --- |
| `ω_m = N·ω_out` | Kinematic relation for a fixed ratio. Variable transmissions and linkages need their own configuration-dependent relation and operating range. |
| `τ_out ≈ η_f·N·τ_m,shaft` | Quasi-steady motoring approximation, with power flowing from motor to output. `τ_m,shaft` is the motor-shaft torque entering the transmission. Do not apply it unchanged to stiction, transients, or backdriving. |
| `τ_em ≈ K_t·i_ref` | Electromagnetic torque estimate where the torque constant and current conventions match and the electromagnetic model is valid. Acceleration and motor losses affect the actual shaft torque. |
| `J_rotor→out = N²·J_m` | Motor rotor inertia reflected to the output shaft only. Reflect gear, coupling, and output-component inertias separately, without double-counting robot load inertia. |
| `P_out(t) = τ_out(t)·ω_out(t)` | Output-shaft mechanical power using torque and speed at the same instant. Do not report the product of maxima occurring at different times as peak power. |
| `τ_rms = sqrt[(1/T_cycle)·∫τ(t)²dt]` | Torque RMS over the cycle, including stationary and recovery intervals. It does not establish a continuous rating or winding temperature without assumptions such as dominant copper losses and constant model parameters. |

Distinguish `τ_em`, torque transmitted through the motor shaft, and output torque delivered to the external load. In dynamic calculations, define the shaft to which each component's inertia and losses are referred, and avoid counting the same inertia or loss twice.

Assess the torque gain from increasing the ratio together with the increases in motor speed and reflected rotor inertia. A low ratio alone does not demonstrate low friction or good backdrivability. A larger motor also has consequences for mass, rotor inertia, and thermal paths.

For torque estimates based on current, review sensor location, calibration, temperature, flux and saturation, friction, and acceleration terms. When `i_d`, saliency, or field weakening matters in a PMSM, establish where the simple `K_t·i_q` approximation remains valid. When converting `K_v` to `K_t`, check phase versus line-to-line voltage, waveform, commutation, and current conventions as well as rpm versus rad/s. See [maxon's motor data explanation](https://support.maxongroup.com/hc/en-us/articles/360013761160-Motor-data-and-simulation) and its [current and torque-constant definitions for sinusoidal commutation](https://support.maxongroup.com/hc/en-us/articles/360006288554-Strength-of-BLDC-EC-motor-with-sinusoidal-commutation) for examples of convention differences; confirm the definitions in the documentation for the actual motor.

<a id="electrothermal"></a>

## 3. Electrical, thermal, and operating limits

Use this section for motor, drive, or supply selection, duty-cycle changes, or cooling modifications.

- **Simultaneously feasible operating points:** Check that the required torque–speed trajectory stays within current, back-EMF and available-voltage, thermal, and mechanical limits. Maximum no-load speed and maximum standstill torque describe different conditions. Do not substitute DC bus voltage directly for phase voltage.
- **Current definitions:** Distinguish DC bus current, motor line current, actual winding current, RMS, peak, and dq quantities. Align the definitions of drive commands and readouts with manufacturer ratings. Do not assume motor current equals battery current.
- **Loss model:** Calculate copper loss over the actual windings as `P_cu(t) = Σ R_k(T)·i_k(t)²`. For balanced sinusoidal operation, `P_cu = 3·R_phase·I_phase,rms²` can be used with winding RMS current definitions. Do not insert line-to-line resistance or delta-connected line current without conversion. Include iron, inverter, bearing, and gear losses as needed for the required accuracy, without counting losses already included in an efficiency model.
- **Continuous and peak operation:** State mounting, ambient-temperature, and cooling conditions with ratings. Repeated peaks require initial temperature, heating, and recovery intervals. Output torque RMS alone does not resolve every thermal transient.
- **Thermal paths:** Review the winding → stator → housing → mounting structure and ambient heat paths, including thermal contact resistance. The single-node model `C_th·dT/dt = P_loss − (T−T_amb)/R_th` is an initial approximation. Conclusions that depend on different winding and housing temperature responses require a multi-node model or test evidence.
- **Regeneration and protection:** Assess regenerative current and DC bus voltage rise during deceleration or externally driven motion. Check the acceptance capability of the supply and battery management system, together with braking and energy-dissipation paths. Current limits must respect transmission, shaft, and drive limits as well as motor limits.

When evaluating thermal protection, check the thermal time constants and operating history as well as rated current. [maxon's I²t winding-protection documentation](https://support.maxongroup.com/hc/en-us/articles/4412763373970-maxon-controllers-I2t-Limitation-Motor-winding-protection) explains the role of these inputs. Do not generalize one controller's implementation or recommended multiplier into protection settings for another motor.

<a id="mechanical"></a>

## 4. Transmission, structure, and manufacturing

Use this section when designing relevant mechanical components or changing dimensions, materials, tolerances, or preload.

| Change or decision | Coupled effects to consider |
| --- | --- |
| Gear geometry, material, or heat treatment | Tooth-root bending, contact fatigue, load sharing, lubrication, efficiency, noise, and practical manufacturability |
| Shafts, carriers, or housing | Torsion, bending, deflection, stress concentrations, fastening and load paths, impact, and fatigue |
| Bearings, arrangement, or preload | Radial, axial, and moment loads; life and static damage; friction, stiffness, and thermal expansion |
| Fits, tolerances, or assembly | Concentricity, runout, tolerance stack-up, interference at operating temperature, disassembly, and replacement |
| Motor or sensor mounting | Air-gap variation, rotor support, magnet and encoder alignment, wiring interference, and strain relief |
| Module integration | Structural mass, actual cooling contact surfaces, seal friction, cable and connector space, and mounting stiffness |

Do not size bearings or housings from output torque alone. Identify how external radial forces, axial forces, and moments travel through the assembly. Establish whether the motor bearings also carry the robot joint's external loads.

Treat backlash, elastic twist, and frictional hysteresis as separate effects. The estimate `θ_twist = τ/k_θ` applies within a linear range; do not assume it captures changes in transmission contact or preload. Do not replace forward and reverse losses with the same efficiency constant without justification.

Base safety factors on load-estimation uncertainty, material and manufacturing variability, cycle count, and failure consequences. When applying a standard to a strength calculation, record its exact edition and relevant clauses. If FEA is needed, check that materials, constraints, contacts, loads, and convergence adequately support the conclusion. Do not require a full-system analysis for every local change.

<a id="validation"></a>

## 5. Backdrivability, sensing, control, and validation

This section addresses output characteristics determined jointly by mechanical, electrical, and control design. Do not report control-loop update rate or communication speed as closed-loop bandwidth. Do not substitute motor encoder resolution for output-shaft absolute accuracy.

| Claim to verify | Required conditions and evidence |
| --- | --- |
| Output torque accuracy | Calibrated output-shaft torque sensing or a defined reaction-force measurement, reference torque, friction, temperature, direction, synchronization, and uncertainty |
| Backdrivability | Breakaway torque and resistance during motion measured at the output shaft; speed, direction, temperature, preload, and lubrication state |
| Resistance under different electrical states | Distinguish open windings, shorted windings, drive connection state, and active zero-torque control; do not report active compensation as a passive property |
| Continuous rating and repeated peaks | Actual operating trajectory; initial, ambient, winding or estimated winding, and housing temperatures; cooling conditions, test duration, and termination criteria |
| Efficiency and regeneration | Power at defined input and output boundaries, time synchronization, steady and transient intervals, power-flow direction, and test operating points |
| Torque or impedance control response | Load inertia, contact stiffness, excitation amplitude, bias and operating speed, sensor location, delays, filtering, saturation, and bandwidth criterion |
| Backlash, stiffness, and hysteresis | Output torque–angle relationship, forward and reverse directions, preload, temperature, and measurement location |
| Life and impact durability | Representative load spectrum, cycle count, number of prototypes, and failure or degradation criteria |

Do not calculate breakaway torque from efficiency at zero speed. Resistance during slow backdriving and dynamic impact response are also different metrics. For tests without a torque sensor, state which quantities are observable and which depend on a model.

When changing sensing or controls, examine the affected aspects of electrical versus mechanical angle, pole-pair count, direction and zero offsets, sampling and communication delays, current saturation, anti-windup, mechanical resonances, and contact conditions. Choose the sensor configuration needed for the target control performance; do not require dual encoders or torque sensors without a reason.

Define the claim and acceptance criterion before running a test. Do not repeat an unrelated full test suite, and mark physical measurements as not performed when only simulation was conducted. [Yu et al.'s QDD hip-exoskeleton study](https://arxiv.org/abs/2004.00467) is a reference example that evaluates torque, backdrivability, bandwidth, and tracking error separately. Do not adopt its numbers as the current design's acceptance criteria or validation results.

<a id="traceability"></a>

## 6. Traceability of calculations, data, and design decisions

Apply this section when creating design deliverables or changing a significant decision.

- Associate calculation inputs with their value, unit, reference shaft, evidence status, source, and applicable conditions. Use the established parameter-management approach instead of duplicating constants across files.
- Separate calculations from presentation and unit conversions in code. Use names that identify physical quantities and reference frames, such as `gear_ratio_motor_to_output`, `rotor_inertia_kg_m2`, and `phase_current_rms_a`. Clarify function responsibilities and parameter organization first. Use comments to preserve model assumptions, validity limits, and reasons for a choice.
- Verify against independently checkable physical relationships and known cases: power conservation in an ideal lossless transmission, inertia-reflection direction, simultaneous torque–speed feasibility, and residuals between measurements and models. Avoid tests that copy the implementation's equation to generate the expected result.
- Preserve raw data and record processing steps and versions, including filtering, calibration, interpolation, unit conversion, and torque estimation. Do not treat filenames or plot titles as evidence of a measurement method. Before counting multiple logs as independent tests, check their origin and duplication.
- Associate manufacturer specifications with part number, winding option, document revision, and conditions. Associate paper claims with the version and relevant table, figure, or section. Record when prices, stock, and lead times for actual purchasing candidates were checked.

Scale the design conclusion to the importance of the decision. The following is sufficient for a major selection result; a separate report or a prescribed set of files is not mandatory.

For iterative research, connect each material claim to its requirement, baseline/candidate revision, comparison protocol, and raw or derived evidence. Use the [actuator experiment record](../templates/actuator-design-experiment-record.md) when existing records do not already capture these links. Keep inspection, calculation, simulation, bench measurement, and qualification separate throughout the comparison.

| Item | What to record |
| --- | --- |
| Conclusion | Recommended candidate or change, and why |
| Rationale | Key requirements, candidates compared, governing constraints, and the definition and value of margins against limits |
| Validity | Operating, cooling, supply, and load conditions; assumptions and sources |
| Verification status | What was calculated, simulated, or physically measured, and where to find reproducibility materials |
| Remaining uncertainty | Conditions that would change the choice, required information or tests, and the responsible party or access dependency |

The equations and review considerations in this document synthesize general engineering relationships and design guidance. Linked research and manufacturer documents provide background for the associated statements. They are not direct evidence of this project's performance, component selection, or physical validation. Web sources checked on: 2026-09-12.
