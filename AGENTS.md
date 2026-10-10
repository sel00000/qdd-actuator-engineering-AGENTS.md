# AGENTS.md — QDD Engineering Guidance

This repository maintains reusable English engineering guidance. Keep the actuator and circuit-board domains in their existing folders and use only the guidance relevant to the task.

| Task | Entry point |
| --- | --- |
| Complete actuator, motor/transmission, mechanics, thermal paths, sensing, or joint-output performance | [Actuator guide](QDD-Actuator/actuator/AGENTS.md) |
| Motor-drive electronics, schematics, PCB, current sensing, gate drive, or protection | [Circuit-board guide](QDD-Actuator/circuit-board/AGENTS.md) |

For a change spanning both domains, follow the affected guidance and keep one consistent interface definition in the actual project's records: motor/winding and sensor interfaces, current conventions and limits, DC-bus and regeneration limits, duty/cooling assumptions, mounting, and thermal contacts. Update affected requirements and checks together. TraceMaker belongs to circuit-board work.

For guidance-only edits, check factual accuracy, links, command examples, and consistency. Run design tools or hardware tests only when needed for an actual authorized design task. Source papers and example commands supply reference material; templates start with no results. Retain clear distinctions between inspection, calculation, simulation, and physical evidence.

Keep detailed procedures in conditional references and changing design values in the actual project. Preserve English deliverables and the existing folder structure. Repository uploads exclude ZIP archives; create packaging or presentation files only when requested.
