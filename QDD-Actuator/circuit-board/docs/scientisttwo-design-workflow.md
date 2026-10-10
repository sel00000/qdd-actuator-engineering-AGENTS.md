# ScientistTwo-Inspired Workflow for QDD Circuit Board Design

This document adapts the workflow in the user-provided *ScientistTwo: Pioneering the Human Knowledge Frontier with Autonomous AI* by Nam et al., [arXiv:2609.19644v1](https://arxiv.org/abs/2609.19644v1). The source was read from `ScientistTwo.pdf`. The workflow figures and text on PDF pages 4-9 and the integrity-audit discussion on pages 14-15 were inspected. Adaptation date: 2026-10-03.

The paper supplies the staged research loop, experimental feedback, component attribution, review-driven refinement, and four integrity checks. Operating-envelope tests, engineering acceptance criteria, evidence states, and hardware boundaries below are project-specific adaptations. The paper's research results do not establish the effectiveness of this workflow on a physical QDD board.

## Apply the method at the right scale

Use the full loop for a significant architecture choice, coupled design change, unexplained performance limitation, or comparison of plausible alternatives. A corrected label or known pin-mapping fix usually needs a direct correction and affected checks. Keep detailed engineering criteria in the [board engineering reference](qdd-board-engineering.md), and use the [experiment record](../templates/design-experiment-record.md) only when persistent records help the decision.

| ScientistTwo element | Source location | QDD circuit-board adaptation |
| --- | --- | --- |
| Limitation extraction and seed ideas | Section 3.1, p. 6; Figure 4 | Identify a supported electrical or physical limitation and generate testable design changes |
| Baseline reproduction and subset-to-full evaluation | Section 3.2, pp. 6-7; Figure 5 | Reproduce the reference design, screen informative operating cases, then validate the affected envelope |
| Evolution from successful and failed trials | Section 3.3, pp. 7-8; Figure 6 | Retain experiment traces and use them to improve a promising option or explore a different mechanism |
| Component-level ablation | Section 3.4, p. 8; Figure 7 | Use controlled variants to determine which change caused a gain, loss, or interaction |
| Review, supplementary experiments, and meta-review | Sections 3.5-3.6, pp. 8-9 | Review the design evidence, resolve objections with targeted checks, and reassess the selected candidate |
| Reproducibility, specification, reference, and implementation audits | Integrity-audit discussion, pp. 14-15; Table 7 | Reproduce results, preserve evaluation rules, verify sources, and reconcile claims with design artifacts |

Prioritize requirement satisfaction, robustness, manufacturability, and justified trade-offs. Originality can matter for research, but a proven circuit or a parameter adjustment may be the best engineering solution. Do not import the paper's novelty ranking, review-score threshold, model choices, costs, or iteration counts as board-design requirements.

<a id="workflow"></a>

## 1. Working loop

```mermaid
flowchart TD
    A[Define decision, limits, evidence, and budget] --> B[Reproduce baseline and verify limitation]
    B --> C[Propose a testable design change]
    C --> D[Screen selected operating cases]
    D --> E{Evidence-based critique}
    E -->|Refine| C
    E -->|Reject| F[Record failure and reconsider alternatives]
    F --> C
    E -->|Inconclusive| G[Resolve missing evidence or report dependency]
    G --> D
    E -->|Accept screen| H[Validate the affected operating envelope]
    H --> I[Attribute gains with controlled variants]
    I --> J[Review claims and run targeted follow-ups]
    J --> K{Promotion criteria met?}
    K -->|Yes| L[Complete integrity checks and hand off]
    K -->|No| M[Refine within budget or retain prior result]
    M --> C
```

Every feedback path is bounded by the declared task budget and stop conditions. A retained prior result may remain noncompliant; preserving it does not imply acceptance. A missing tool or measurement ends the dependent branch with a recorded evidence gap while independent work continues.

### TraceMaker within this loop

For native KiCad layout work, use the installed `tracemaker` skill and the [TraceMaker workflow](tracemaker-workflow.md). This is a project-specific implementation tool for the existing loop; the ScientistTwo paper does not prescribe TraceMaker. Read this mapping only when inspection, placement, or routing is part of the task.

| Research/design stage | TraceMaker contribution | Evidence needed to advance |
| --- | --- | --- |
| Reproduce baseline | Inspect the board, record versions and effective rules, and preserve the native project | Baseline hashes, KiCad DRC findings, existing geometry, and the supported limitation |
| Form a hypothesis | Specify allowed footprint/copper changes and fixed critical features | An electrical or geometric mechanism and a measurable prediction |
| Screen | Generate bounded placement or routing candidates in separate project copies | Execution logs, candidate board, run settings, KiCad DRC delta, and affected geometry review |
| Validate affected envelope | Supply the candidate geometry for the required analysis or tests | Applicable current-path, return-path, switching, sensing, thermal, and fabrication checks at the required evidence level |
| Attribute gains | Compare routing-only, placement-only where meaningful, or combined variants | Matched budgets/rules and evidence that separates the effects; a changed placement must have its affected copper reconciled |
| Review and promote | Inspect the final saved candidate and reconcile its records | Scoped verdict, reproducibility, active rule coverage, and claim-to-artifact agreement |

Keep router knowledge-base state, seed, work/time budget, placement mode, component-rule mode, and effective project rules fixed or explicitly declared as candidate variables. A route-check winner is a screening result. Lower wirelength, fewer vias, or more completed connections cannot compensate for a failed gate-loop, Kelvin-sense, current-path, or other hard constraint.

Retain partial candidates and failed runs. Use `INCONCLUSIVE` for missing or invalid tool evidence; use `REJECT` when valid evidence demonstrates a required-limit failure. Record the comparison using the optional [TraceMaker fields](../templates/design-experiment-record.md#tracemaker-record).

### Frame the decision and comparison

Record the question, baseline revision, affected requirements, decision metrics, hard limits, allowed changes, evidence needed, and available resources. Define how each metric is calculated and what improvement or acceptable trade-off means before inspecting candidate results. Use existing numerical requirements; if thresholds are unresolved, label the comparison exploratory and avoid claiming formal acceptance.

Freeze the comparison protocol: operating cases, supply and load, cooling, firmware/configuration, measurement processing, simulation settings, and evaluation scripts as applicable. Candidate-specific parameters belong in the declared change. A change in measurement convention, case selection, or acceptance limits creates a revised protocol and requires baseline re-evaluation.

Use a finite candidate count, refinement allowance, and execution budget suited to the request. Honor explicit user limits. When none are specified, choose a modest scope and state it in the record without requiring another approval for ordinary authorized local work. A refinement should test a new explanation or correct an identifiable implementation problem; repeating an unchanged failing trial is not progress.

### Reproduce the baseline and verify the limitation

Establish what can be reproduced from the current schematic, layout, models, firmware, and records. Capture the tool/model versions and relevant board/BOM revision. Compare against the same baseline implementation and conditions used for candidates.

Distinguish an observed limitation from a suspected mechanism. For example, observed current error during PWM transitions does not by itself identify whether the source is common-mode recovery, filter settling, ADC timing, reference movement, or calibration. Use discriminating evidence to choose the next hypothesis.

If the baseline cannot be reproduced, resolve the discrepancy or mark the starting result provisional. New designs may use an explicit reference model or calculation as a baseline, with its assumptions visible. A missing prototype need not stop a simulation comparison; it limits the resulting claim.

### Form candidate hypotheses

Each candidate identifies the proposed change, the physical mechanism, predicted measurable effects, possible regressions, and a result that would refute the explanation. Tie it to an observed or analytically supported limitation.

Start with the smallest informative candidate set. Use failed and successful traces to refine hypotheses, and consider a materially different mechanism when repeated local changes stop being informative. Keep known workable options available; do not force novelty or a fixed number of ideas.

### Screen selected cases

Choose inexpensive cases that expose the proposed mechanism and its likely failure modes. State why they are informative. Examples include a sampling-window limit, a switching transient, a holding-current thermal case, or a regenerative bus-voltage case. Perform relevant hard-limit checks before any authorized physical run, including during screening.

Compare the baseline and candidate at the same modeling or measurement level with the same test protocol. Do not compare a candidate's nominal simulation directly with the baseline's measured worst case and call the difference a demonstrated improvement. A model-based screen remains model evidence even when a critic accepts it.

Record unsuccessful, invalid, and inconclusive runs alongside successes. Do not silently remove difficult operating points, retune only the candidate's evaluator, or reduce the claimed operating envelope to improve the reported score.

### Validate the affected envelope

Expand a promising screen to the relevant operating and tolerance envelope. "Full" means the scope required to support this change's claims, not every possible board test. Select cases from the applicable electrical, thermal, sensing, layout, and protection criteria in the engineering reference.

Include relevant combinations, not only independent nominal sweeps: for example, supply extremes, current direction and magnitude, temperature, modulation limits, duty cycle, component tolerances, cooling, and source acceptance during regeneration. Check worst-case margins as well as typical or average performance. Keep critical limits as explicit pass/fail constraints.

Reserve relevant confirmation cases or independent repeat runs when feasible. If a confirmation case guides further tuning, record that use and obtain appropriate fresh confirmation before claiming generalization. Match computation or test effort across candidates or disclose the additional cost. Evaluate uncertainty in the baseline–candidate difference, including shared or correlated contributions, against the predeclared comparison rule. State the basis and coverage of any uncertainty interval; if it does not resolve the decision, mark the claimed improvement inconclusive. This applies the uncertainty-combination principles in [NIST TN 1297 §5](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-5-combined-standard-uncertainty) to the comparison; do not substitute either individual result's uncertainty for that of the difference.

### Attribute improvements

Use controlled variants when a causal explanation matters: baseline, change A, change B, and A+B may distinguish individual effects and interaction. Keep conditions and analysis fixed. Choose variants that answer the actual question rather than performing ablations mechanically.

Physical variants must remain within the approved operating and protection envelope. Use simulation, recorded-data analysis, or approved reversible changes when removing a component would compromise protection or device limits. A suggestion to remove overcurrent protection is not an energized test plan.

If the gain comes from a different mechanism than proposed, update the explanation. A useful engineering improvement can remain useful even when its original novelty claim fails. Any further modification based on these results must be compared again before it replaces the previous best candidate.

### Review, resolve objections, and select

A reviewer should identify a specific unsupported claim, confound, failure mode, or missing condition and the evidence needed to resolve it. Convert material objections into focused calculations, inspections, simulations, or authorized measurements. Correcting prose alone cannot close a missing physical claim.

Compare feasible candidates using the project's priorities and the complete outcome vector. Hard-limit failures cannot be offset by a better aggregate score. Prefer an explicit trade-off or Pareto comparison when no candidate dominates. If a preference genuinely changes the selection and is unavailable, present the choice with evidence rather than inventing a weight.

Promote a candidate only when the required benefit or accepted trade-off is supported, applicable hard limits pass, and the claimed evidence level is met. Retain the previous validated candidate if a refinement regresses. If none qualifies, report that result and the governing limitation; a failed search is not evidence that the specification is impossible.

## 2. Critic decisions and stopping

These labels apply to a named stage and evidence scope, not to the board as an unqualified whole.

| Verdict | Meaning | Next action |
| --- | --- | --- |
| `ACCEPT` | This stage's criteria are met by the cited evidence | Advance, or complete the scoped decision if all required stages are closed |
| `REFINE` | Evidence identifies a plausible, bounded correction or informative next variant | Record the change and rerun affected comparisons within budget |
| `REJECT` | Comparable valid evidence shows the candidate fails a required limit or the selection criteria | Preserve the result and reason; consider another candidate if justified |
| `INCONCLUSIVE` | Missing access, invalid execution, weak model fidelity, insufficient coverage, or uncertainty prevents a supported decision | Resolve the gap within scope, or state the dependency and remaining work |

Keep execution status separate from the verdict. A solver crash or absent bench setup is an execution/evidence problem, not proof that the circuit concept fails. Unlike the paper's pruning convention, budget exhaustion alone does not make a physical design invalid. Record whether it was rejected by evidence or left inconclusive.

Stop when the requested decision is supported and affected checks are complete; further trials no longer resolve a material uncertainty; the chosen budget is exhausted; or a required external input prevents progress on that branch. Do not add recurring work, spending, or real-hardware execution merely to continue the loop.

## 3. Responsibilities and review independence

| Responsibility | Output |
| --- | --- |
| Decision owner | Scoped requirements, comparison protocol, budget, acceptance criteria, and final trade-off |
| Limitation analyst / proposer | Evidence-backed limitation and falsifiable candidate hypotheses |
| Implementer / experimenter | Isolated design changes, reproducible runs, raw evidence, and execution status |
| Critic / comparator | Verdict, hard-limit checks, confounds, uncertainty, and next evidence needed |
| Attribution analyst | Controlled variants and an explanation of the observed effects |
| Reviewer / auditor | Unresolved objections, integrity findings, and a traceable handoff |

These are reasoning responsibilities. One agent can perform distinct passes without claiming independent peer review. If the user authorizes separate agents, assign bounded artifacts and explicit interfaces; isolate candidate edits and have one owner integrate them. Parallel execution should not share mutable experiment inputs or obscure who changed an artifact. Additional agents do not replace independent measurements.

## 4. Four integrity checks

The four categories follow the paper's integrity-audit discussion (pp. 14-15); the tests below are adapted for hardware engineering.

| Check | Board-design implementation | Example failure |
| --- | --- | --- |
| `I1` Result reproducibility | Recompute reported metrics from preserved inputs and raw data; reproduce relevant analysis with recorded versions and compare within justified tolerances | A quoted peak or RMS value cannot be regenerated from the capture or calculation |
| `I2` Protocol and specification compliance | Compare evaluation conditions, cases, limits, and processing against the frozen protocol; document legitimate revisions and rerun the baseline | A candidate appears cooler only because current or ambient temperature was reduced |
| `I3` Reference validity | Verify manufacturer part/package/revision and the source of each material external claim; distinguish guarantees, typical data, and inference | A typical curve is represented as a guaranteed hot-condition rating |
| `I4` Claim-to-artifact alignment | Reconcile each design claim with schematic connectivity, layout, BOM, firmware/configuration, model, and test setup at the stated revision | The report claims a hardware trip path while the implementation only polls a software flag |

Mark each applicable check as supported, open, failed, or not applicable with a reason. A document review can establish traceability but cannot manufacture missing bench evidence. Claims about measurement, EMC, or formal qualification retain their original evidence requirements.

## 5. Worked planning example: current-sense filter and ADC timing

**Status: illustrative plan; no board, simulation, or measurement results are claimed.**

**Question:** Can current-sampling error around switching transitions be reduced while preserving the required sensing range, control response, and protection behavior?

**Baseline B0:** The existing sensing circuit and firmware timing at a recorded revision. Reproduce the current metric before changes. Fix the shunt, gain, source/load conditions, calibration procedure, and analysis; obtain numerical limits from the project requirements.

| Candidate | Declared change | What the comparison isolates |
| --- | --- | --- |
| `H1` | ADC trigger timing only, within valid measurement windows | Sensitivity to sampling relative to settling and switching edges |
| `H2` | Input/output filter values where allowed by the sensing device, with baseline timing | Noise-versus-settling effects of the filter change |
| `H3` | The declared filter change plus declared trigger change | Whether the two changes interact and whether the combination meets timing limits |

Screen on the same representative switching condition using identical processing and a justified current reference. Examine error at the actual ADC acquisition window and settling or delay, rather than selecting an attractive point on a waveform. A simulation-based reference yields a simulation comparison; an independent calibrated measurement is needed for measured current accuracy.

For promising candidates, expand to relevant current polarities, bus and temperature conditions, modulation extremes, tolerance cases, and duty cycles. Check whether the filter is shared with any protection path and verify the affected response. Keep the same definitions for peak error, RMS error, delay, and current range across all runs.

Include affected closed-loop stability, transient-response, and saturation-recovery criteria from the [sensing/control reference](qdd-board-engineering.md#sensing-control). Improved sampled-current noise or settling alone does not establish improved controlled-current performance.

Compare B0, H1, H2, and H3 to attribute any change. If noise improves but a required sampling or protection limit fails, reject or refine that candidate. If data are missing, use `INCONCLUSIVE`. If confirmation supports the declared criteria, accept only within the demonstrated operating and evidence scope. Until these experiments run, all result fields remain unmeasured.

## 6. Records and handoff

Reuse the project's existing records. When needed, copy the [experiment record template](../templates/design-experiment-record.md) and retain baseline/candidate IDs, changed artifacts, protocol revision, evidence paths, metrics, uncertainty, critiques, and decisions. Keep links to raw evidence and record versions or hashes where they help reproduce or audit a comparison. Preserve rejected variants and reasons without forcing a separate file for every reasoning step.

Hand off the chosen design or unresolved decision, why it was selected, conditions and margins, evidence tier, attributable changes, review disposition, integrity findings, and remaining dependencies. A workflow document or successful packaging check demonstrates delivery of guidance; effectiveness on an actual board requires applying it to the project's design and evidence.
