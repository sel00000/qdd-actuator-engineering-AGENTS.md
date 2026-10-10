# TraceMaker Workflow for QDD Circuit Boards

Use TraceMaker as a tool for inspecting native KiCad boards and generating placement/routing candidates within the [ScientistTwo-inspired design loop](scientisttwo-design-workflow.md#workflow). Engineering requirements determine whether a candidate is useful. This integration applies to the `circuit-board` domain.

## Tool selection and discovery

<a id="tool-selection"></a>

| Task | Use |
| --- | --- |
| Inspect a `.kicad_pcb`, connectivity, or detected layout rules | `tracemaker inspect` and, when relevant, `tracemaker rules` |
| Fill unrouted connections in a reviewed placement | `tracemaker route` on a preserved input, with a separate output |
| Explore a placement limitation or an authorized placement change | `tracemaker-place`; choose a mode that matches the declared change |
| Verify candidate design-rule results | KiCad DRC with the actual project rules, plus geometry and affected engineering checks |
| Schematic design, part selection, calculations, firmware-only changes, prose, or mechanical actuator work | Use the appropriate existing tools; invoke TraceMaker only if a native PCB question arises |

Discover the installed skill named `tracemaker` in the current skill catalog and read its `SKILL.md` when selecting the tool. On the original Windows workstation the verified fallback is `C:\Users\PC\.codex\skills\tracemaker\SKILL.md`; in its Ubuntu WSL environment it is `/mnt/c/Users/PC/.codex/skills/tracemaker/SKILL.md`. These are workstation locations, not repository-relative dependencies. Another host must discover its own installation.

The skill supplies tool operation; this document supplies QDD decision criteria and its place in the research workflow. Prefer installed `--help` and observed behavior over stale command examples. If the skill or engine cannot be found, report which dependency is missing and continue independent design/review work; do not invent a command, claim an unperformed run, or install a replacement merely to complete a document edit. A cloud agent needs an accessible engine and native project files.

## Local execution profile

Verified on 2026-10-10: TraceMaker **0.8.0**, CPU build in Ubuntu WSL, and KiCad CLI **10.0.5**. Verification covered version/help commands, the installed skill, and relevant local source documentation. No QDD board was routed or physically tested during this documentation update. These are observed versions, not permanent version requirements.

| Environment | Entry points |
| --- | --- |
| Windows PowerShell on the original PC | `C:\Users\PC\Tools\TraceMaker\bin\tracemaker.cmd`, `tracemaker-place.cmd`, `tracemaker-view.cmd`, and `tracemaker-kicad.cmd` in the same directory |
| Ubuntu WSL | `~/.local/bin/tracemaker`, `~/.local/bin/tracemaker-place`, `~/.local/bin/tracemaker-view`, and `kicad-cli` |
| Installed source on that WSL host | `/home/pc/.local/opt/tracemaker-0.8.0` |

Windows launchers translate Windows paths and preserve the working directory. The installed build has no CUDA acceleration. Record the versions and capabilities actually used when executing elsewhere. Loading the skill does not itself launch TraceMaker or establish a working connection to another host.

## Prepare the comparison

1. Identify the native project, baseline revision, design question, and allowed changes. Save any intended editor changes before a file-based run so the input matches the design being compared. Record hashes or revisions and preserve the baseline.
2. Preserve the board with its matching `.kicad_pro`, `.kicad_dru` when present, schematic hierarchy, and referenced libraries/resources needed by the checks. Prefer separate baseline/candidate directories using the same project basename. If renaming an output, arrange matching project/rule filenames explicitly. A copied PCB alone may not carry the intended project rules. KiCad documents the need to preserve these files together in its [custom-rule guidance](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html).
3. Inspect connectivity, stackup, net classes, widths/clearances, via restrictions, zones, keepouts, and fixed geometry. Establish a KiCad DRC baseline using the intended rules and a consistent zone-refill policy. Record existing errors, warnings, exclusions, and unconnected items with identities/locations.
4. Specify the QDD geometry that must remain fixed and which objects may change. Use supported locks and constraints, then verify the output preserved them. If the required boundary cannot be represented or verified, use an appropriately constrained native KiCad edit for that portion.
5. Set a finite candidate/refinement budget, metrics, hard limits, and evidence level. Use the [experiment record](../templates/design-experiment-record.md#tracemaker-record) for significant comparisons; reuse existing project records for small fixes.

### QDD constraints before automation

Use the actual device guidance and [board layout reference](qdd-board-engineering.md#layout-thermal) to translate design intent into constraints and checks.

| Feature | Constraint and review intent |
| --- | --- |
| DC-link capacitor and half-bridge power loop | Retain or deliberately redesign the commutation path, capacitor-to-device geometry, copper transitions, and return path |
| Gate driver, gate resistors, and source returns | Preserve the intended gate loop, driver bypassing, bootstrap path, and Kelvin/source reference |
| Shunt and sense amplifier | Preserve the actual Kelvin pickup points and paired sensitive routing; review switching-node coupling, references, and filter placement |
| Bus, phases, shunt, connectors, and vias | Check the full conduction path, narrow sections, pad transitions, copper thickness, current distribution, and heating assumptions |
| Controller, encoder, communications, and protection | Preserve required return continuity, isolation/spacing where applicable, interface geometry, and fast fault paths |
| Mounting, outline, thermal contact, and connectors | Fix the packaging interfaces and required thermal path; inspect any movement, rotation, or side change |

Manually established critical geometry can be fixed while other placement/routing is explored. A low wirelength score is not a gate-loop inductance calculation; a completed sense net does not prove Kelvin topology or current-measurement accuracy.

## Generate bounded candidates

- For an established placement, start with routing only when that answers the question. The inspected `route` command operates on the board's unrouted connections; its help exposes no per-net selection flag. Do not promise signal-only routing without a verified constraint strategy. Review the whole resulting change.
- Use `tracemaker-place --mode refine` for an established placement, or an explicit `full` run when replacement of movable placement is the declared task. Prepare each candidate in its own directory with matching project/rule filenames. `--scratch` is appropriate only when movable input positions intentionally carry no placement intent. Record the mode, fixed objects, seed, run/thread counts, effort/time budget, and fallback/unplaced-part findings.
- In the inspected 0.8.0 source, `auto` creates temporary candidate basenames without arranging their matching project/rule files, omits some outer options such as `--runs` and `--time` from child commands, and deletes the child boards/reports. Use explicit `refine`/`full` runs for controlled comparisons. Use `auto` only after verifying the installed version preserves the intended effective rules, options, and candidate evidence.
- `--route-check` is a placement screen with its own router settings. In the inspected source it reads the input and output projects separately, uses seed 1 and a 600-second safety cutoff, and defaults to 8 route threads independently of placement `--threads`. Record this internal configuration separately; the example sets `--route-threads 6`. This check bypasses the mutable knowledge base and does not establish that router-generated component keepouts were applied. It does not establish KiCad DRC acceptance or QDD electrical performance. Reconcile existing copper affected by footprint movement before accepting a board.
- Choose `--work` for comparable routing work budgets, and set or record `--time` as well: in this version a wall-clock cutoff still applies with `--work` (120 seconds by default). Distinguish reaching that cutoff from completing the work budget; record machine-dependent effects, seed, and portfolio/variant settings. Disable mutable router learning with `--no-kb` for isolated route comparisons, or snapshot the knowledge base and disclose its use. The placer does not accept `--no-kb`. A budget option alone is not proof that a run reproduces.
- Read `tracemaker rules` output when using component-aware rules. Inspect detected roles, applied/advisory/not-applied status, and overrides. Set the chosen `--component-rules` mode explicitly for comparisons; the inspected placer and router have different defaults. Inferred rules require checking against the actual parts and topology.
- Keep generated `.tracemaker.kicad_dru` sidecars as evidence. They do not by themselves prove KiCad loaded those rules. Review any needed additions and merge them into the candidate's active project rules without replacing existing rules; check syntax and representative constraint coverage. If this changes comparison requirements, revise the protocol and rerun the baseline accordingly.
- Use `--reroute` only when replacing all unlocked tracks/vias is part of the declared change. Do not enable connector movement, side flips, microvias, or blind/buried vias merely to improve a score; they must fit the allowed change and fabrication/assembly constraints.
- Write each candidate to a separate output and retain its logs, settings, reports, and input/output hashes. A timed-out, partial, or failed run remains a recorded result. Refine only when the next run tests a specific explanation or correction within the budget.

### Command examples for the original Windows PC

These are templates for a future board task, not commands executed against a QDD board. The baseline project, candidate project context, and report directory must already be prepared as above. Replace paths and budgets with the actual decision. The examples keep `board` as the project basename in separate directories and require fresh output/report paths so a failed run cannot silently reuse an older result. Run and inspect each stage before advancing.

```powershell
$tm = 'C:\Users\PC\Tools\TraceMaker\bin\tracemaker.cmd'
$tmPlace = 'C:\Users\PC\Tools\TraceMaker\bin\tracemaker-place.cmd'
$tmKiCad = 'C:\Users\PC\Tools\TraceMaker\bin\tracemaker-kicad.cmd'

foreach ($outputPath in @(
    'C:\design\candidate\board.kicad_pcb',
    'C:\design\reports\baseline-inspect.json',
    'C:\design\reports\baseline-rules.json',
    'C:\design\reports\baseline-drc.json',
    'C:\design\reports\candidate-route.json',
    'C:\design\reports\candidate-drc.json'
)) {
    if (Test-Path -LiteralPath $outputPath) { throw "Choose a fresh run path: $outputPath" }
}

& $tm version
if ($LASTEXITCODE -ne 0) { throw 'TraceMaker is unavailable.' }
& $tm route --help
if ($LASTEXITCODE -ne 0) { throw 'Cannot inspect the routing interface.' }
& $tm inspect 'C:\design\baseline\board.kicad_pcb' --json 'C:\design\reports\baseline-inspect.json'
if ($LASTEXITCODE -ne 0) { throw 'Baseline inspection failed.' }
& $tm rules 'C:\design\baseline\board.kicad_pcb' --mode report --json 'C:\design\reports\baseline-rules.json'
if ($LASTEXITCODE -ne 0) { throw 'Rule inspection failed.' }
& $tmKiCad pcb drc --format json --severity-all --exit-code-violations --refill-zones -o 'C:\design\reports\baseline-drc.json' 'C:\design\baseline\board.kicad_pcb'
if ($LASTEXITCODE -notin @(0, 5)) { throw 'Baseline DRC execution failed.' }
Get-Content -Raw -ErrorAction Stop -LiteralPath 'C:\design\reports\baseline-drc.json' | ConvertFrom-Json -ErrorAction Stop
# Review the effective rules and baseline findings before continuing.

& $tm route 'C:\design\baseline\board.kicad_pcb' -o 'C:\design\candidate\board.kicad_pcb' --work 2000000 --time 120 --seed 1 --threads 6 --no-kb --component-rules off --json 'C:\design\reports\candidate-route.json'
if ($LASTEXITCODE -ne 0) { throw 'Routing did not complete successfully; retain and inspect any partial artifacts.' }
if (-not (Test-Path -LiteralPath 'C:\design\candidate\board.kicad_pcb' -PathType Leaf)) { throw 'Candidate board is missing.' }
Get-Content -Raw -ErrorAction Stop -LiteralPath 'C:\design\reports\candidate-route.json' | ConvertFrom-Json -ErrorAction Stop
& $tmKiCad pcb drc --format json --severity-all --exit-code-violations --refill-zones --save-board -o 'C:\design\reports\candidate-drc.json' 'C:\design\candidate\board.kicad_pcb'
if ($LASTEXITCODE -notin @(0, 5)) { throw 'Candidate DRC execution failed.' }
Get-Content -Raw -ErrorAction Stop -LiteralPath 'C:\design\reports\candidate-drc.json' | ConvertFrom-Json -ErrorAction Stop
```

Capture each command's exit status and stdout/stderr. With `--exit-code-violations`, KiCad uses exit code 5 for reported violations and 0 for none; other nonzero codes indicate an execution problem, as described in its [CLI documentation](https://docs.kicad.org/10.0/en/cli/cli.html). Neither accepting code 5 for report inspection nor parsing JSON means the design passed. A missing/invalid report is an execution gap. The final example saves refilled zones **only in the candidate**. If native review or saving subsequently changes it, rerun the affected checks on that final saved artifact. Add `--schematic-parity` when the matching schematic project is available and the parity check is applicable; otherwise state that connectivity parity remains unchecked.

For a placement hypothesis, prepare a separate matching project directory and inspect its affected copper before routing:

```powershell
foreach ($outputPath in @('C:\design\placed\board.kicad_pcb', 'C:\design\reports\placed.json')) {
    if (Test-Path -LiteralPath $outputPath) { throw "Choose a fresh run path: $outputPath" }
}
& $tmPlace 'C:\design\baseline\board.kicad_pcb' -o 'C:\design\placed\board.kicad_pcb' --mode refine --seed 1 --threads 6 --runs 6 --component-rules soft --route-check 3000000 --route-threads 6 --json 'C:\design\reports\placed.json'
if ($LASTEXITCODE -ne 0) { throw 'Placement requires investigation; retain any partial board and report.' }
if (-not (Test-Path -LiteralPath 'C:\design\placed\board.kicad_pcb' -PathType Leaf)) { throw 'Placement output is missing.' }
Get-Content -Raw -ErrorAction Stop -LiteralPath 'C:\design\reports\placed.json' | ConvertFrom-Json -ErrorAction Stop
```

Here `soft` is an explicit example setting, subject to review of the detected rules. Placement and routing budgets are examples, not universal QDD settings. A live viewer is optional for inspection; if used, follow the installed skill, keep its process alive while viewing, and stop that process when finished. Viewer screenshots supplement native checks.

<a id="candidate-verification"></a>

## Verify and select the saved candidate

Read the final native board in KiCad or an equivalent native inspection path. Confirm intended changes, preserved nets/pads/footprints, fixed-object geometry, layers, rules, and zone connectivity. Run KiCad DRC with the same effective constraints as the baseline. Keep TraceMaker's own DRC and connection statistics as supplemental reports with their own definitions.

Compare findings by type, severity, net/object, and location, not just total counts: fewer old violations can hide a new critical one. State errors, warnings, exclusions/waivers, and remaining unconnected items separately. Identify any suppressed rule categories or unsupported checks. Check relevant widths and other hard limits are actually enforced; net-class routing preferences alone do not establish DRC limits. Use active custom constraints where required by the design and inspect their resolution, as described in [KiCad's DRC and constraint documentation](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html).

Review the affected QDD geometry and engineering claims after zone refill. TraceMaker reports and KiCad DRC support native-layout/tool evidence; switching stress, sensing accuracy, thermal capability, EMC, and fault response need their corresponding analysis or measurements. Route completion is not manufacturing release.

Apply the existing stage-scoped `ACCEPT`, `REFINE`, `REJECT`, or `INCONCLUSIVE` verdict. A useful partial route may support another refinement, but cannot be called a complete board. Promote a candidate only when its declared benefit/trade-off and applicable hard limits are supported at the required evidence level. Preserve the prior validated design and unresolved findings until that decision is supported.

For handoff, provide the selected native project, precise changed scope, tool/run configuration, final hashes, DRC delta and unconnected items, QDD review findings, and remaining evidence gaps. Manufacturing outputs and physical execution follow the existing task scope and authorization.

## Sources and maintenance

This is an engineering adaptation, not an additional ScientistTwo method or an installation package. Tool behavior was checked against the installed `tracemaker` skill, `version`/`--help` output, and local source references `docs/08-kicad-integration.md`, `docs/04-placement.md`, and relevant passages in `docs/15-component-rules.md` on 2026-10-10. The same-day review of `src/place/place_main.cpp`, `src/io/kicad/project_reader.cpp`, and `src/route/router.hpp`/`router.cpp` identified the auto-mode, rule-loading, and internal-budget caveats above; these are source findings, not a board-run validation. Some source documentation describes planned behavior or older defaults; the installed command interface and observed artifacts govern actual use. KiCad rule-file and verification guidance is linked at the points where it is used.

Recheck the local profile when the tool changes, and update only the affected guidance. Keep run-specific paths, metrics, failures, and decisions in project records rather than expanding the always-loaded `AGENTS.md`.
