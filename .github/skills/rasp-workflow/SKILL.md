---
name: rasp-workflow
description: Install, configure, select and operate RASP's local VS Code agents using generic MATLAB MCP and RASP-owned gated stage helpers, without requiring the Simulink Agentic Toolkit.
---
# RASP-owned local workflow

## Ownership and dependency boundary

RASP supplies the stage contracts, agents, native engineering helpers, isolation and evidence checks. Generic MATLAB MCP supplies transport to a licensed MATLAB session. MATLAB, Simulink and stage-specific products remain prerequisites. The Simulink Agentic Toolkit (SATK) is not required for the core stage runners; its `model_edit`, `model_test`, `satk_initialize`, `sage` and `mbd` entrypoints must not become hidden core dependencies.

Read `agents/README.md` before configuring or executing anything. Treat `Script.md` as the target architecture, not evidence that all capabilities are delivered. Consult the supported component/specification boundary and the installation instructions. Do not imply that replacing a toolkit dependency creates arbitrary natural-language model synthesis.

## Preflight

1. Confirm the actual repository root. Open the directory containing `Script.md`, `agents/` and `.github/agents/`; do not assume a duplicated `RASP/RASP` path.
2. Check that all eleven agent definitions and this skill are present. Distinguish files in the local working directory from files available in a clean clone or released package.
3. Configure the generic MCP server with the name `matlab` so agent tool allowlists can resolve its tools. Use the operational guide's actual server configuration and verify connectivity. A loaded agent description is not proof that its MATLAB tools are available.
4. Verify MATLAB release, products and the selected stage range with low-impact generic MCP checks. Admit a dedicated/exclusive RASP MATLAB session before any core-stage dispatch: current runners can close all models/dictionaries or clear Test Manager state. A shared interactive session is not acceptable for these stages, even when its connector works. Use the operational guide's explicit new-session configuration; do not attach to an unrelated existing session or assume tool connectivity proves exclusivity. Do not install products, reset paths, clear breakpoints or close unrelated models during preflight.
5. Use only the documented RASP MATLAB-MCP dispatch entrypoints. The stage invocation is `rasp_execute_stage(requestFile)`, where `requestFile` is the supervisor-produced one-use request for the owning specialist, not a user-constructed script or arbitrary expression. Follow the guide's exact backend/session admission and request inspection procedure. If dedicated-session admission, the dispatcher or required tools are unavailable, report BLOCKED. Do not silently switch to terminal MATLAB or substitute SATK. A separately documented batch backend requires the user's explicit choice.

## Dedicated MCP dispatch procedure

Read the canonical guide's pinned generic-server installation and harness-specific JSON examples before launch. Configure a **new dedicated** MATLAB process with the server environment `RASP_MCP_SESSION=dedicated` and a unique `RASP_MCP_SESSION_ID`. Do not use MATLAB `setenv` to turn a shared process into an admitted session. Admission rejects open projects, models/libraries and dictionaries, and the process lease binds to one run/session.

1. Start the bounded shell supervisor in a managed background execution, choosing the MCP backend explicitly:

   ```bash
   RASP_MATLAB_BACKEND=mcp RASP_MCP_SESSION_ID=RASP_SESSION_001 \
     bash agents/runtime/supervise.sh run RUN_ID 0 12
   ```

   Replace the example IDs and range with validated values for the approved run. The supervisor's session ID must match the dedicated server's launch environment. Run storage defaults to the sibling `RASP_agent_runs`; an explicit `RASP_AGENT_RUNS_DIR` must remain outside the source checkout. Keep the supervisor running while requests are serviced.

2. Read the actual run's `active-mcp.json` and `status.json`. Discover the request with `jq -r .requestFile '<run_dir>/active-mcp.json'`. Inspect that immutable request and obtain its isolated workspace; do not manufacture or edit requests. Only its owning specialist may service it.
3. Through generic `matlab/evaluate_matlab_code`, add the request's isolated runtime directory and invoke the allowlisted dispatcher:

   ```matlab
   addpath('<isolated-workspace>/agents/runtime');
   rasp_execute_stage('<canonical-absolute-request-file>');
   ```

   Use inspected canonical paths, not interpolated untrusted user text. The dispatcher validates the sealed contract, sources, request and one-use claim, executes the approved stage script in function scope, then restores working folder/path/environment/file-generation settings and persists a bound receipt. Do not use `run(stage)` or internal transport `claim`/`complete` commands.
4. Wait for the supervisor to verify both the receipt and fresh gate. A MATLAB return, receipt alone, stage-owner label or shell exit is not acceptance. Service the next stage only after that verified outcome. Stage 13 is shell packaging; the dashboard still defaults to batch and does not supply the MCP request-service workflow.
5. If completion becomes uncertain, preserve the workspace. `node agents/runtime/mcp-transport.mjs cancel '<run_dir>'` revokes the request but **does not stop MATLAB**. `node agents/runtime/mcp-transport.mjs recover '<run_dir>'` only verifies a completed bound receipt; failure means remain blocked. `bash agents/runtime/supervise.sh resume RUN_ID` retains the sealed backend/session and will not restore/reissue before receipt verification. Do not write receipts, change backend via environment overrides, assert quiescence without evidence or force recovery after a killed process with no receipt.

These commands describe the implemented transport. A live dedicated Stage 0 run has verified its receipt and fresh gate, but the full Stage 1–12 MCP chain and live VS Code specialist delegation remain unverified. Check the guide's current validation evidence before claiming wider readiness.

## Plan and execute

- Ask for missing component/specification, run ID, stage range or functional/interface decisions. Validate inputs through the RASP request contract rather than constructing arbitrary MATLAB or shell code from user text.
- Show a plan before execution. Use only owned stage entrypoints through the documented gated runtime. Restrict each specialist to its stage ownership in `agents/stage_contracts.json`.
- Start a new isolated run for new work. Resume only a verified unchanged checkpoint. Imported predecessors must be labeled imported, never described as rerun.
- Execute dependent engineering stages sequentially. For a requested multiagent workflow, delegate one pending stage request/review to its declared owner, pass the exact request/evidence paths, and wait for the supervisor's verified outcome before advancing. Do not start competing supervisors or let specialists mutate or execute the same run concurrently. Record actual specialist/tool participation separately; contract owner labels alone are not evidence of delegation. Agent prompts and MCP tool lists are policy controls, not an OS sandbox; frontmatter `agents` restrictions are Local-harness-specific, not universally enforced.
- Do not mutate models directly through generic MCP to bypass an unsupported stage contract. Extend RASP-owned helpers/specifications only under an approved development task with focused tests.
- Preserve release, timing, data types, calibrations, requirements, test expectations and mandatory gate behavior. Parameter readback and persisted results, not tool-call success, establish acceptance.

## Results and corrections

- Return actual persisted stage status, selected range, logs, workspace, checkpoints, warnings and remaining blockers. A successful tool response or process exit alone is insufficient.
- Fail closed on missing/stale gates, changed sources, unsupported specifications, failed mandatory tests and model/interface mismatches. Never weaken tolerances or alter expected values to obtain a pass.
- An MCP timeout or disconnected client does not prove MATLAB stopped. Preserve the uncertain/blocked run and its workspace. Never rollback, retry, resume, advance or dispatch a replacement while execution may still be active; use only the runtime's documented quiescence/recovery procedure.
- No automatic functional correction rules are approved. Requirements, logic, timing, numerical behavior, AUTOSAR interfaces, safety/calibrations and MIL/SIL differences need human approval and the correction record in `agents/schemas/correction.schema.json`.
- Keep original sources and unrelated MATLAB state intact. Close only owned loaded models and remove only paths added by this operation.
- A deterministic full run does not prove all live LLM specialists were invoked. Record agent invocation evidence separately from stage execution. Local installation is not ECU deployment, cloud hosting, certification or a release/publication decision.

## Framework distribution boundary

This source distribution excludes historical benchmark/reference/freeze workflows and generated model artifacts. Only the documented DTC pilot component kinds are supported. The small authored example inputs remain at canonical paths; review them and provision the approved template with its supplied builder under a separate development approval before Stage 4. Missing template means BLOCKED, not permission to call helpers outside the stage contract. Stage 0 MCP success does not verify the full Stage 1–12 chain; the earlier Stage 1 attempt failed provenance acceptance after a pager stall. The current Stage 1 source explicitly disables its Git pager. See agents/README.md.
