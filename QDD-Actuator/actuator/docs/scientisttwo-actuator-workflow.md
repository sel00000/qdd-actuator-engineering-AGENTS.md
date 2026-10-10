# ScientistTwo-Inspired Workflow for QDD Actuator Design

This document adapts the user-provided *ScientistTwo: Pioneering the Human Knowledge Frontier with Autonomous AI* by Nam et al., [arXiv:2609.19644v1](https://arxiv.org/abs/2609.19644v1). Source: `ScientistTwo.pdf`, Sections 3.1-3.6 on PDF pages 6-9 and the integrity-audit discussion on pages 14-15. Adaptation date: 2026-10-03.

The paper supplies the baseline-first experimental loop, refinement from successful and failed trials, component attribution, review-driven experiments, and four integrity checks. The actuator operating cases, engineering acceptance rules, evidence levels, and execution boundaries below are adaptations. The paper's AI research results do not validate an actuator or establish that this adapted workflow improves hardware.

## Scope and source mapping

Use this workflow for a significant actuator architecture choice, motor/transmission comparison, coupled mechanical or thermal change, or unexplained performance limitation. For a known local correction, make the correction and check its consequences. Detailed engineering criteria remain in the [QDD engineering reference](qdd-engineering.md); records may use the [actuator experiment template](../templates/actuator-design-experiment-record.md).

| Source method | Source location | Actuator-design application |
| --- | --- | --- |
| Extract limitations and generate seed ideas | Section 3.1, p. 6; Figure 4 | Identify a supported joint-output limitation and propose changes with a physical explanation |
| Reproduce a baseline and evaluate subset before full set | Section 3.2, pp. 6-7; Figure 5 | Reproduce the reference calculation, model, or test; screen discriminating cases, then evaluate the affected envelope |
| Evolve ideas using success and failure traces | Section 3.3, pp. 7-8; Figure 6 | Refine a promising motor, transmission, thermal, sensing, or control choice; explore another mechanism when local changes stop being informative |
| Attribute gains through ablation and re-evaluation | Section 3.4, p. 8; Figure 7 | Compare controlled design variants, including interactions, and verify each refinement before replacing the prior result |
| Review, rebuttal experiments, and meta-review | Sections 3.5-3.6, pp. 8-9 | Turn objections into targeted engineering checks and reassess the final design decision |
| Audit reproducibility, specification, references, and implementation | Integrity audit, pp. 14-15; Table 7 | Recompute results, inspect comparison conditions, verify sources, and reconcile claims with CAD, BOM, models, firmware, and test evidence |

Engineering feasibility and the project's priorities govern selection. Do not import novelty scores, conference acceptance thresholds, agent counts, model choices, or fixed iteration counts from the paper. A conventional design may be the appropriate result. One agent can perform the reasoning responsibilities below; a document describing multiple roles does not start multiple agents.

<a id="workflow"></a>

## 1. Define the decision and comparison

State the decision, the affected requirements, the existing design or reference model, the proposed changes, the evidence needed, and a finite execution budget. Use approved numerical limits when available. If limits are unresolved, perform an explicitly exploratory comparison and report which missing inputs could change the choice.

Keep output-shaft performance, motor-shaft performance, and electrical input quantities distinct. Use the same complete-module mass boundary when comparing torque density. Define continuous operation, repeated peaks, and holding intervals using actual duration and cooling conditions; do not combine incompatible maxima.

Freeze the comparison protocol before inspecting candidate results:

- The joint torque-speed time history, stationary holding, acceleration, external load, and relevant impact or contact cases.
- Supply limits, ambient and initial temperature, cooling and mounting boundary conditions, orientation, and relevant environment.
- Shaft, current, power-flow, and inertia conventions; the included components in mass and energy accounting.
- Passive or active electrical state for backdrive measurements; controller, calibration, and tuning policy for active measurements.
- Metric definitions, processing, acceptance limits, uncertainty, model fidelity, measurement setup, and confirmation cases.
- Baseline and candidate revisions, permitted changes, available resources, and stopping criteria.

Freeze external conditions and evaluation rules, not the design variables under study. A candidate thermal interface, motor, or gear ratio must enter the model with its actual consequences. Declare changed internal parameters and required supporting changes. If controller retuning is part of a candidate, record the tuning policy and comparable effort; distinguish its effect from the mechanical change. A legitimate protocol amendment gets a new revision and requires affected baseline and candidate comparisons to be rerun.

## 2. Reproduce the baseline and verify the limitation

Identify the baseline CAD and drawings, motor and winding option, transmission, bearing arrangement and preload, BOM, thermal interfaces, sensors, drive/firmware, calibration, model, and test setup as relevant. Use existing records rather than inventing a new documentation system.

Reproduce the metric at the evidence level available. An early concept can use an explicit reference calculation or model; call it provisional if it has not been checked against measurements. A missing prototype limits a physical claim but does not prevent a useful model comparison.

Separate an observation from its suspected cause. High output breakaway torque may require distinguishing transmission friction, bearing preload, seals, cogging, and the electrical connection state. A hot housing alone does not establish winding temperature. Poor torque tracking may involve compliance, delays, calibration, saturation, or the controller. Identify what evidence could distinguish the relevant explanations before selecting a change.

If a reported baseline result cannot be reproduced, resolve the discrepancy or retain it as an evidence gap. Do not silently change the load, cooling, mass boundary, filtering, or limits to reproduce a desired number.

## 3. Propose testable candidates

Each candidate needs a declared change, a physical mechanism, a predicted measurable effect, possible regressions, and a result that would refute the explanation. Link it to the supported limitation and the affected requirement.

Choose a small, informative candidate set suited to the decision. Compare motor and ratio as a coupled choice when either changes materially. Consider other mechanisms when repeated refinements no longer explain the results. Retain successful, failed, and inconclusive traces, including why a candidate was not pursued.

Examples of candidate questions include whether a motor/ratio combination reduces losses over a fixed duty cycle, whether a thermal interface improves winding-temperature margin, whether an allowed preload change reduces passive resistance while retaining stiffness, or whether a sensing/control change improves tracking under the same load. These are questions to test, not presumed benefits.

## 4. Screen informative operating cases

Select inexpensive cases that expose the proposed mechanism and likely failure modes. Screening may use calculations, design inspection, reduced models, simulation, existing data, or authorized tests. Compare the baseline and candidate using the same definitions and comparable evidence; a nominal simulation is not directly comparable to a worst-case physical measurement.

| Decision or limitation | Informative screening | Affected-envelope confirmation |
| --- | --- | --- |
| Motor and ratio | Simultaneous torque-speed feasibility, current/voltage limits, initial loss estimate, mass and rotor-inertia reflection | Required trajectory, supply extremes, repeated peaks/holding, temperature, drive compatibility, transmission loads, and passive/active output behavior |
| Thermal path or continuous duty | Heat-path assumptions, interface feasibility, loss sensitivity, relevant transient response | Actual mounting/cooling boundary, initial temperature, repeated operation, sensor lag, and winding/magnet/electronics limits |
| Transmission, bearings, housing, or preload | Load path, fit/clearance, friction, stiffness, strength, and assembly constraints | Load directions, hot/cold tolerances, lubrication state, fatigue/impact cases where claimed, and manufacturing variation |
| Backdrivability or sensing/control | Defined electrical state, torque-angle or resistance behavior, synchronization, delay, and resonance assumptions | Direction/speed/load range, temperature, saturation, contact conditions, torque error, and measured response criteria |

Use the [engineering reference](qdd-engineering.md) to choose the relevant checks. Do not run every row for every change. An accepted screen permits further evaluation at a named evidence level; it does not establish a continuous torque rating, service life, or physical safety claim.

Before an authorized physical test, establish the fixture, load restraint, operating envelope, termination criteria, and instrumentation needed for that specific run. Apply existing authorization; neither the paper nor this workflow authorizes energizing hardware, motion, destructive tests, or expenditure.

## 5. Validate the affected operating envelope

Expand promising candidates to the conditions required to support the claim. Include relevant combinations of load, speed, direction, supply, temperature, duty, tolerances, cooling, and electrical state. Check minimum margins and failure cases as well as average performance. Do not remove unfavorable cases or silently narrow the required envelope.

Use physically consistent model boundaries. Account for rotor and transmission inertia at the correct shaft, losses in the appropriate power-flow direction, and the actual mechanical support and thermal contacts. Record model limitations and parameter uncertainty. Numerical convergence alone does not establish physical fidelity.

Reserve confirmation cases or independent repeats where useful. If a confirmation case guides tuning, record that use and obtain appropriate fresh confirmation for a broader claim. Disclose differences in model detail, tuning effort, or test resources between candidates. Evaluate uncertainty in the baseline–candidate difference, including shared or correlated contributions, against the predeclared comparison rule. State the basis and coverage of any uncertainty interval; if it does not resolve the decision, mark the claimed gain inconclusive. This applies the uncertainty-combination principles in [NIST TN 1297 §5](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-5-combined-standard-uncertainty) to the design comparison; do not assume the uncertainty of a difference equals that of either individual result.

Keep evidence claims specific: a tolerance calculation is not an assembled-fit measurement; current-derived torque is not independent output torque; a successful short test is not fatigue-life validation; control update rate is not measured bandwidth. Use the claim-specific conditions in the [validation reference](qdd-engineering.md#validation).

## 6. Attribute changes and refine the explanation

When the causal explanation matters, compare baseline, change A, change B, and A+B, or another controlled set that answers the actual question. Hold external conditions and processing fixed. Check whether a reported benefit comes from the proposed mechanism, a supporting change, active compensation, or a changed measurement boundary.

Actuator changes may be physically coupled. If changing a gear ratio requires different geometry or changing a motor requires a new support or thermal interface, record the complete change bundle. Do not claim that one variable's effect has been isolated when those changes remain confounded. Use compatible variants, suitable models, or narrower claims to resolve the issue.

Physical ablations must retain the authorized structural and protection envelope. Do not remove required bearings, load restraints, brakes, fasteners, or protection to imitate software component removal. Use analysis or an approved fixture/variant when needed.

Refinement informed by attribution is a new candidate. Re-evaluate affected comparisons before it replaces the prior supported design. Keep a useful observed improvement even if its original explanation fails, but correct the explanation and its evidence limits.

## 7. Review, resolve objections, and select

A review finding identifies the unsupported claim, confound, missed condition, or failure mode and the evidence that could resolve it. Examples include inconsistent mass boundaries, unverified winding temperature, unrealistic mounting stiffness, or a passive backdrive claim measured with active compensation. Convert material findings into focused inspections, calculations, simulations, or authorized measurements.

Prioritize candidates that satisfy the required limits. Compare feasible designs using explicit trade-offs in performance, mass, losses, inertia, backdrive resistance, robustness, manufacturing, and cost. A favorable aggregate score cannot cancel a hard-limit failure. Use the project's priorities or present a Pareto trade-off; do not invent weights to produce a unique winner.

Promote a candidate only when the required benefit or accepted trade-off is supported under comparable conditions, affected hard limits pass, the requested evidence level is met, and material review findings are resolved or explicitly bound the claim. If refinement regresses, retain the previous supported result. If none meets the requirements, report the limitation; preserving the baseline does not make it compliant or prove the specification impossible.

## 8. Verdicts, resources, and stopping

Apply verdicts to a named stage and evidence scope, not to the actuator as an unqualified whole.

| Verdict | Meaning | Next step |
| --- | --- | --- |
| `ACCEPT` | The named stage's criteria are supported by the cited evidence | Advance or close the scoped decision when its required work is complete |
| `REFINE` | Evidence suggests a specific, bounded correction or discriminating next variant | Record the change and rerun affected comparisons within the available budget |
| `REJECT` | Valid comparable evidence demonstrates failure of a required limit or selection criterion | Preserve the evidence and reason; consider another candidate when justified |
| `INCONCLUSIVE` | Missing inputs, invalid execution, inadequate fidelity/coverage, or uncertainty prevent a supported decision | Resolve the gap within scope or identify the dependency and remaining work |

Keep execution status separate. A solver crash, absent fixture, or unavailable measurement does not itself demonstrate that a physical design fails. Unlike the paper's pruning convention, exhausted search resources alone are not grounds for a physics-based rejection.

Honor explicit user limits. Otherwise choose a modest candidate/refinement scope and record it without requesting another approval for ordinary authorized local work. Stop when the requested decision and affected checks are complete, additional trials no longer resolve a material uncertainty, resources are exhausted, or an external dependency blocks that branch. Continue independent work where useful; do not create recurring jobs, purchases, or physical experiments merely to keep the loop running.

## 9. Responsibilities and integrity checks

| Responsibility | Required output |
| --- | --- |
| Decision owner | Requirements, boundaries, protocol, budget, and final trade-off |
| Limitation analyst / proposer | Supported limitation, competing mechanisms, and falsifiable candidates |
| Implementer / experimenter | Isolated design revisions, reproducible runs, raw evidence, and execution status |
| Critic / comparator | Stage verdict, limit margins, confounds, uncertainty, and next evidence needed |
| Attribution analyst | Controlled comparisons and the supported causal explanation |
| Reviewer / auditor | Findings, targeted follow-up evidence, integrity status, and bounded conclusions |

One agent may perform distinct passes, labeled as self-review. Use separate agents only when authorized, with bounded artifacts, isolated changes, explicit interfaces, and one integration owner. Extra agents do not create independent physical evidence or substitute for an engineering sign-off required by the project.

| Check | Actuator implementation | Example failure |
| --- | --- | --- |
| `I1` Result reproducibility | Recompute reported metrics from recorded inputs/raw data and processing; reproduce relevant runs within justified tolerances | Reported cycle loss or tracking error cannot be regenerated |
| `I2` Protocol and specification compliance | Check load, electrical state, mass boundary, cooling, limits, and processing against the frozen protocol | A candidate appears lighter only because its drive or housing was excluded |
| `I3` Reference validity | Verify the exact motor/winding, bearing/material, source revision, and conditions for material external claims | A catalog peak rating or another actuator's measured result is claimed as this module's continuous capability |
| `I4` Claim-to-artifact alignment | Match each claim to the applicable CAD, drawing, BOM, fit/preload, model, firmware/calibration, assembly, and test revision | The model uses a thermal interface or bearing arrangement absent from the assembly |

Record each applicable check as supported, open, failed, or not applicable with a reason. These checks establish evidence integrity at the stated scope; they cannot manufacture missing measurements or certification.

## 10. Planning example: motor and transmission choice

**Status: illustrative plan only. No actuator, simulation, or measurement results are claimed.**

**Question:** Can a different motor/ratio combination improve the required duty-cycle performance while retaining the output torque-speed envelope, mass, passive resistance, reflected inertia, and structural limits?

**Baseline B0:** Motor option M0 and ratio N0 at a recorded design/model revision. Reproduce the required joint trajectory and losses using a consistent current convention and thermal model. Use actual motor/gear data and project limits; M0/M1/N0/N1 below are placeholders.

| Candidate | Declared design variables | Attribution question |
| --- | --- | --- |
| H1 | M0 with N1, including required transmission changes | What changes when the ratio and its supporting transmission design change? |
| H2 | M1 with N0, including required motor integration changes | What changes with the motor option and its supporting integration? |
| H3 | M1 with N1 and the declared supporting changes | Does the combination introduce a beneficial or adverse interaction? |

First check that each combination is physically and electrically compatible. Record required gear geometry, mounting, support, drive, mass, and thermal changes. If a combination cannot be implemented, record the constraint; do not fabricate a result or describe this as a perfectly isolated one-variable experiment.

Screen simultaneous output torque-speed feasibility, current/voltage constraints, loss estimates, inertia reflection, and packaging. Increasing ratio can change both torque demand and motor speed; recompute all affected terms. Expand promising combinations to the required trajectory, holding/repetition, supply/cooling extremes, tolerances, output resistance, and control/load conditions.

Compare B0, H1, H2, and H3 only under the frozen protocol. If a predicted thermal benefit comes with an unacceptable inertia, voltage, mass, or structural limit, refine or reject that candidate. If the claimed backdrive behavior lacks a suitable model or measurement, mark that claim inconclusive. A simulation acceptance remains a simulation result until the required physical evidence exists.

## 11. Records and handoff

Use existing project records or the [actuator experiment record](../templates/actuator-design-experiment-record.md). Retain the decision and requirement IDs, baseline/candidate revisions, declared changes, protocol, sources, run status, metrics and uncertainty, rejected variants, critiques, attribution, and audit findings. Link raw data and reproducibility entry points; preserve hashes or versions where useful.

Deliver the selected design or unresolved choice, governing constraints and margins, supported operating conditions, evidence level, review disposition, changed artifacts, and remaining dependencies. If native CAD, firmware, or hardware was not changed, state what remains unapplied. Delivering this guidance does not mean the research loop has run on a real actuator.
