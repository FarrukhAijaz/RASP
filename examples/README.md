# Included pilot examples and required authored inputs

These are **examples**, not generic component definitions or certified company requirements. They stay at the existing canonical paths so native helpers need no packaging-only behavior change:

| File | Purpose |
|---|---|
| [requirements text](../requirements/requirements.txt) | Small DTC source example; parser expects the literal block marker `Created on H84X System Engineering` and preceding title. |
| [requirements baseline](../requirements/requirements_baseline.json) | Existing pilot comparison input, byte-preserved with its original timestamp/hash; not a new execution receipt or newly verified baseline. Stage 3 supports absent baseline, but change-driven imported runs need an explicitly validated comparison baseline. |
| [model specification](../model/spec/model_spec.json) | Authored five-uint8-input/one-boolean-output pilot, two uint8 calibrations, debounce/VALID–INVALID behavior. |
| [AUTOSAR specification](../autosar/mappings/autosar_spec.json) | Pilot Classic R22-11 mapping, Init/Step runnables and implicit Sender-Receiver access. |
| [filled workbook](../tests/test_cases.xlsx) | Small authored Scenario_1 workbook, retained as real bytes (not an LFS pointer); 27 continuous-timeline cases. |
| [pipeline configuration](../pipeline/pipeline_config.json) | Reviewed pilot release, paths, template version and gate policy. |
| [checks](../checks) | Catalog, empty approval policies, host SIL profile and existing tolerances. Do not weaken them for acceptance. |

The Stage 4 validator supports only `any_equal`, `all_not_equal`, `consecutive_counter`, `valid_invalid_chart`; scalar boolean, uint8/16/32, int8/16/32, single/double types do not imply arbitrary end-to-end interface support. All active requirement IDs must be mapped. Physical input ranges, 10 ms ECU task rate and debounce-cycle interpretation remain assumptions. The component-description `debounce_cycle_time` note is not separate timing logic.

## Required approved template (not bundled)

Stage 4 **requires** `model/template/rasp_model_template_v0_1_0.slx`. Generated/project model binaries are excluded by this publication boundary. Its complete authored source is [build_template.m](../pipeline/stage4_model_creation/build_template.m), with the pilot config. Under a **separate explicit development approval**, the owner must provision and review the template in an owned development copy using that builder, preserve its hash/version, and include the approved input in the reviewed run snapshot. Do not run the builder through a specialist's core MCP dispatcher request: it is not an allowlisted stage. Without that input Stage 4 is BLOCKED. The canonical template path is intentionally not ignored, so the supervisor can include the reviewed locally provisioned file in its working-tree overlay; verify its copied hash before dispatch. This source-only package does not pretend a fresh clone can pass the whole engineering chain without provisioning.

Stages 1–3 regenerate normalized requirements, manifest, component descriptions and Requirements Toolbox artifacts; Stages 4–12 generate models/dictionaries/harnesses, test datasets, Test Manager files, code and results. Those outputs are not prerequisites to retain from an old run. Imported partial runs instead require complete validated predecessor evidence from an approved run. `RASP.prj` and its small `resources/project` metadata are preserved because Stage 0 opens a real MATLAB Project; [Script.md](../Script.md) is a framework-authored architecture boundary, not the full development narrative.

For another component, obtain human-reviewed requirements, a supported model spec/builder, AUTOSAR mappings, tests, policies and timing/interface/calibration decisions. Merely replacing text or renaming the workbook cannot adapt the algorithm. Redistribution of these existing pilot inputs requires ownership review.
