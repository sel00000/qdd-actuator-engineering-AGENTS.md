# Actuator Design Experiment Record

Use for a meaningful QDD actuator comparison. Replace placeholders, omit irrelevant fields, and link detailed evidence in the project's existing locations. This template contains no experimental results.

## Decision and scope

- Decision ID and question: [the actuator decision]
- Requirements and hard limits: [IDs, numerical limits, units, conditions, and unresolved inputs]
- Evidence needed: [inspection / calculation / simulation / bench measurement / qualification]
- Authorized scope: [design changes; hardware target, fixture, and operating limits if physical execution is already authorized]
- Resources and stop conditions: [candidate/refinement scope, execution resources, and material completion conditions]

## Baseline, limitation, and hypothesis

- Baseline ID/revision: [CAD/drawings, motor/winding, transmission, bearing/preload, BOM, thermal interfaces, sensors, drive/firmware, calibration, and models as relevant]
- Baseline reproduction: [protocol, evidence, result, and discrepancies]
- Supported limitation: [observation and conditions, separate from suspected cause]
- Candidate ID and change: [explicit variables and necessary supporting changes]
- Mechanism and predicted effect: [testable explanation and measurable outcomes]
- Refutation and regression conditions: [what would contradict the explanation or violate a requirement]
- Compatibility and confounds: [packaging, structural/electrical interfaces, and effects that are not isolated]

## Fixed comparison protocol

Protocol ID/revision: [identifier used by baseline and candidates].

- Output task and load: [simultaneous torque-speed trajectory, acceleration, holding, repetition, contact/impact where relevant]
- System boundaries and conventions: [reference shaft, ratio direction, current definition, mass inclusions, inertia and loss accounting]
- Supply and thermal conditions: [voltage/current limits, ambient/initial temperature, mounting, cooling, and orientation]
- Mechanical and electrical state: [fits, preload, lubrication, and open/shorted/drive-connected/actively controlled state where relevant]
- Control and calibration policy: [fixed settings or declared tuning procedure and budget; synchronization and processing]
- Tools, models, and instrumentation: [versions, fidelity, boundary conditions, calibration, uncertainty, and limitations]
- Allowed candidate-dependent inputs: [design variables and supporting changes]
- Confirmation evidence: [reserved cases or repeats and whether they have guided tuning]
- Protocol amendments: [reason, revision, and affected baseline/candidate reruns]

| Case ID and purpose | Conditions | Metric, unit, definition, and uncertainty | Limit or comparison rule | Evidence level |
| --- | --- | --- | --- | --- |
| [screen / confirmation] | [load, speed, direction, temperature, electrical state, etc.] | [fixed method and processing] | [requirement or exploratory rule] | [calculated / simulated / measured] |

## Execution and results

Execution status: **NOT RUN**. Set from actual execution and keep it separate from the design verdict.

| Run ID | Baseline/candidate and revision | Case/protocol revision | Execution status | Raw evidence and processing | Result and uncertainty |
| --- | --- | --- | --- | --- | --- |
| [run] | [ID/revision] | [case/revision] | NOT RUN | [paths after execution] | Unmeasured |

Preserve failed and unfavorable runs. Explain invalid-run exclusions and differences in tuning effort, fidelity, or resources. Do not substitute current-estimated torque for an independent output-torque measurement without labeling it.

## Critic decision and attribution

- Stage and evidence scope: [screen / affected envelope / attribution / final review]
- Verdict: [ACCEPT / REFINE / REJECT / INCONCLUSIVE; leave unset until reviewed]
- Evidence and limit margins: [run IDs, findings, uncertainty, and unresolved hard limits]
- Trade-offs: [performance, mass, losses, inertia, backdrive resistance, manufacturing, and cost as relevant]
- Controlled variants and retained conditions: [what is isolated and which changes remain confounded]
- Supported explanation: [mechanism, interaction, or remaining uncertainty]
- Next action and remaining resources: [specific refinement, check, dependency, or completion]

## Review and integrity

Review mode: [self-review / separate reviewer; state actual independence].

| Claim gap or objection | Targeted check | Evidence | Disposition |
| --- | --- | --- | --- |
| [specific issue] | [inspection, calculation, simulation, or authorized measurement] | [run/source/artifact] | [open / resolved / claim narrowed] |

| Integrity check | Status | Evidence or remaining gap |
| --- | --- | --- |
| I1: Result reproducibility | OPEN | [recomputation or rerun evidence] |
| I2: Protocol/specification compliance | OPEN | [conditions, boundaries, and limits checked] |
| I3: Reference validity | OPEN | [exact component/material/source and applicable conditions] |
| I4: Claim-to-artifact alignment | OPEN | [CAD/BOM/assembly/model/firmware/test revisions] |

## Final disposition

- Selected candidate or retained baseline: [ID; state if none meets requirements]
- Supported outcome and scope: [conditions, evidence level, margins, and attributable change]
- Applied changes: [actual native design, firmware, or hardware changes; distinguish proposed changes]
- Remaining work: [unmeasured claims, open reviews, access dependencies, and responsible party if known]
- Deliverables and reproduction entry points: [paths, revisions, and required inputs]
