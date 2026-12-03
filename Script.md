# RASP framework architecture and delivered boundary

This document is a **framework-authored publication architecture marker**, not a copy of the full development project's aspirational specification or evidence of capabilities delivered. Runtime discovery retains the configured `Script.md` path.

The [stage contracts](agents/stage_contracts.json) map Stages 0–13 to native entrypoints, owners and fresh evidence gates. Eleven [agents](.github/agents) plus the [workflow skill](.github/skills/rasp-workflow/SKILL.md) coordinate ten specialist roles. The [supervisor](agents/runtime/supervise.sh) clones an isolated local Git snapshot, serializes stages, verifies receipts/gates/checkpoints and fails closed. MATLAB stages use either explicitly selected batch or a dedicated generic-MCP one-use dispatcher; Stage 13 packages local output in Bash.

The [examples and authored-input boundary](examples/README.md) describe the supported structured DTC pilot. Requirements ingestion is a literal-marker text parser, not generic ReqIF/Codebeamer ingestion. Stage 4 is a bounded model-spec builder, not natural-language synthesis. A separately approved template is required. AUTOSAR uses implicit `Rte_IRead_*` / `Rte_IWrite_*`; no ECU deployment, production RTE/BSW, HIL, safety certification or automatic functional correction is supplied.

Always follow the [operator guide](agents/README.md). No automatic correction rules are approved; functional, timing, numerical, interface, safety/calibration and MIL/SIL changes require recorded human approval. Source-only tests do not certify MATLAB licensing, products, live MCP chain or live specialist invocation. Historical graphical benchmarks and reference/freeze workflows are outside this distribution.
