# Design Experiment Record

Use for a meaningful design comparison. Replace placeholders and omit irrelevant fields. This template contains no experiment results. Keep detailed evidence in the project's existing locations and link it here.

## Decision and limits

- Decision ID and question: [identify the decision]
- Required outcome and hard limits: [requirement IDs, units, directions, numerical thresholds, and conditions]
- Evidence needed for this decision: [inspection / calculation / simulation / measurement / qualification]
- Scope and available authorization: [permitted design changes and, if applicable, hardware target and operating limits]
- Budget and stopping criteria: [candidate/refinement limits and available execution resources]

## Baseline and hypothesis

- Baseline ID and revision: [schematic, PCB, BOM, firmware, configuration, model, or other applicable artifacts]
- Baseline reproduction: [evidence path, protocol revision, result, and unresolved discrepancies]
- Observed limitation: [evidence and conditions; separate it from suspected causes]
- Candidate ID and declared change: [exact parts, nets, geometry, parameters, or firmware behavior]
- Mechanism and prediction: [why the change should affect a measurable result]
- Refutation or regression conditions: [what result would invalidate the explanation or candidate]

## Fixed comparison protocol

Protocol ID/revision: [identifier]. Baseline and candidate use this same revision.

| Case ID | Purpose and operating conditions | Metric, unit, method, and uncertainty | Acceptance limit or comparison rule | Evidence type |
| --- | --- | --- | --- | --- |
| [case] | [screen / confirmation; supply, load, temperature, duty, etc.] | [fixed processing and measurement or model definition] | [from requirements; mark unresolved limits] | [calculated / simulated / measured] |

- Fixed inputs and versions: [tool, solver, models, measurement setup, calibration, processing, and relevant artifacts]
- Allowed candidate-dependent inputs: [the variables intentionally changed]
- Reserved confirmation cases or repeats, if relevant: [which evidence has not guided tuning]
- Protocol amendments: [reason, new revision, and baseline/candidate reruns needed]

<a id="tracemaker-record"></a>

## TraceMaker record, when used

Omit this section when the task does not use TraceMaker. Follow the [TraceMaker workflow](../docs/tracemaker-workflow.md); placeholders are not execution evidence.

- Runtime and skill: [skill path/revision, TraceMaker and KiCad versions, host, CPU/GPU capability actually available]
- Native project inputs: [board, matching project/custom rules, schematic/library dependencies, baseline revision and hashes]
- Change boundary: [allowed footprints/nets/regions, locked/fixed geometry, board outline/stackup, and checks confirming preservation]
- Candidate generation: [exact commands and working directory; placement/routing mode; seed; work/time budget and actual stop reason; threads/runs/variants; router knowledge-base disabled or snapshot/hash; placement route-check settings recorded separately when used]
- Effective rules: [net classes, custom rules, component-rule mode and overrides, generated sidecar review, and evidence the intended rules were loaded]
- Run artifacts and status: [input/output paths and hashes, logs, inspect/rules/placement/route reports, completion/partial/failure status]

| Check or metric | Baseline | Candidate | Evidence and disposition |
| --- | --- | --- | --- |
| KiCad DRC errors, warnings, and exclusions | [counts and details] | [counts and details] | [new / resolved / retained findings, nets/locations, and waiver reasons] |
| Remaining unconnected items | [count and item identities] | [count and item identities] | [KiCad report; distinguish engine connection counts] |
| Intended geometry and protected objects | [reference geometry] | [actual changes] | [commutation/gate loops, Kelvin pickup, returns, neck-downs, vias, cooling, and mechanical interfaces as affected] |
| Declared optimization metric | [value and definition] | [same definition] | [wirelength, via count, routability, or another scoped metric; include budget] |
| Final saved artifact | [hash/revision] | [hash/revision] | [zone refill, reopen/readback, applicable DRC/parity, and remaining gaps] |

## Execution and results

Execution status: **NOT RUN**. Set from actual execution; keep separate from the critic verdict.

| Run ID | Baseline/candidate | Case and protocol revision | Execution status | Raw evidence and processing | Result and uncertainty |
| --- | --- | --- | --- | --- | --- |
| [run] | [ID] | [case / revision] | NOT RUN | [paths after execution] | Unmeasured |

Retain failed and unfavorable runs. Explain excluded invalid runs and any cross-candidate differences in resources or conditions.

## Critic decision

- Stage and evidence scope: [screen / affected-envelope validation / attribution / final review]
- Verdict: [ACCEPT / REFINE / REJECT / INCONCLUSIVE; leave unset until reviewed]
- Evidence supporting the verdict: [run IDs and exact finding]
- Hard-limit status and trade-offs: [include uncertainty and unresolved limits]
- Next informative action: [specific change, experiment, external dependency, or completion]
- Budget used and remaining: [relevant resources]

## Attribution and review

- Controlled variants: [what is isolated; common conditions and protection limits retained]
- Resulting explanation: [supported mechanism, interaction, or unresolved cause]
- Review mode: [self-review / separate reviewer; identify actual independence]

| Objection or claim gap | Targeted check or experiment | Evidence | Disposition |
| --- | --- | --- | --- |
| [specific issue] | [test that can resolve it] | [run or source] | [open / resolved / claim narrowed] |

## Integrity and final disposition

| Check | Status | Evidence or remaining gap |
| --- | --- | --- |
| I1: Result reproducibility | OPEN | [re-execution or recomputation evidence] |
| I2: Protocol/specification compliance | OPEN | [comparison against the fixed protocol] |
| I3: Source validity | OPEN | [part, revision, source location, and applicable claim] |
| I4: Claim-to-artifact alignment | OPEN | [design, firmware, model, and test revisions supporting each claim] |

- Selected candidate or retained baseline: [ID; state explicitly if none meets requirements]
- Supported outcome, conditions, and margins: [no broader than the evidence]
- Remaining work and dependencies: [what is unmeasured, unapplied, or unresolved]
- Final deliverables and reproducibility entry points: [paths and revisions]
