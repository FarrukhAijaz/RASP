# RASP agents framework

Reusable local agent definitions, workflow skill, contracts, gated runtime and native engineering helpers for the **Requirements-to-AUTOSAR Simulink Pipeline**. Eleven definitions coordinate ten specialists across sequential Stages 0–13. The deterministic supervisor does not invoke an LLM itself.

This is the source-only **rasp-agents** distribution, not the full development repository. It supports the bounded iACC DTC Manager structured-specification pilot, not arbitrary natural-language model synthesis. Historical benchmarks, reference/frozen evidence, generated models/code/reports/logs and the bundled Simulink Agentic Toolkit are excluded.

## Acquire and install

Use the URL provided by your publication owner; no remote URL is supplied here:

```bash
git clone --branch rasp-agents <approved-repository-url> rasp-agents
cd rasp-agents
git status --short
```

Open this root in a compatible VS Code Copilot/custom-agent harness. Read the [installation and operating guide](agents/README.md), [workflow skill](.github/skills/rasp-workflow/SKILL.md), [architecture boundary](Script.md), [example inputs](examples/README.md), and [source tests](tests/README.md). This distribution requires a real Git HEAD for isolated execution; copying files into an unversioned folder is not equivalent to a clone.

Host requirements: Linux/GNU tools, Bash, Git, Node.js 18+, jq, flock, timeout, tar, gzip, find, sha256sum; gcc/clang-tidy and a MATLAB-supported compiler for code/SIL stages. No npm packages are required. Licensed MATLAB R2024b, Simulink and stage-specific products plus a separately installed generic MATLAB MCP server named **matlab** are required for engineering runs. SATK is **not** a core dependency. No workstation MCP configuration, credentials or licensed products are bundled.

## Readiness and licensing

Source-only tests are distinct from MATLAB acceptance. Live dedicated Stage 0 MCP receipt/gate success was observed in development; the full Stage 1–12 MCP chain and live VS Code specialist delegation are **not verified**. The earlier Stage 1 attempt stalled on a Git pager and failed provenance acceptance; current source has the Stage 1 `--no-pager` fix, with no claim of a successful full rerun. The approved Stage 4 model template binary is intentionally not published: see the explicit provisioning prerequisite in the [examples guide](examples/README.md).

**No explicit first-party license was found in the source repository.** No license is invented or inherited from the excluded third-party toolkit. Obtain ownership, example-input redistribution and licensing review before publication or external reuse. Local preparation is not a release, ECU deployment, safety certification or production AUTOSAR integration.
