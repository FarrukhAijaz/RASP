# RASP agents — installation and operating guide

Read the [root README](../README.md), [architecture boundary](../Script.md), [workflow skill](../.github/skills/rasp-workflow/SKILL.md), [contracts](stage_contracts.json) and [pilot examples](../examples/README.md). This is a reusable **source framework with a bounded DTC pilot**, not arbitrary natural-language model synthesis. Definitions are discovery inputs, not a VS Code extension or centralized deployment. No first-party license was found: rights and licensing review is required before publication, particularly for company-specific pilot requirements/tests.

## Acquire the branch and prerequisites

Use an owner-approved URL, not a guessed remote:

```bash
git clone --branch rasp-agents <approved-repository-url> rasp-agents
cd rasp-agents
git status --short
```

Use a trusted Linux/GNU workstation. Required host tools: Bash, Git, Node.js **18+**, jq, flock, timeout, tar, gzip, find, sha256sum and GNU utilities. Git LFS is needed only if your separately supplied inputs use LFS; the included small workbook is real materialized bytes. Code generation checks require gcc (strict C99) and clang-tidy (`clang-analyzer-*`, `bugprone-*`, `cert-*`); SIL requires a MATLAB-supported compiler. No npm install is needed for the dependency-free Node suites/dashboard. Obtain approved host packages via your organization's process, not stage execution.

Install licensed **MATLAB R2024b** and products used by the chosen stages: Simulink, Stateflow, Requirements Toolbox, Simulink Test, Simulink Check, Simulink Coverage, AUTOSAR Blockset, Simulink Coder, Embedded Coder, Simulink Report Generator and MATLAB Report Generator. Stage 0 checks installed products, not complete license checkout, compiler readiness or exact release certification. Polyspace is not mandatory; absence is recorded as a warning, not a MISRA certification claim. The batch runtime defaults to `/usr/local/MATLAB/R2024b/bin/matlab`; a trusted operator may set `RASP_MATLAB_BIN` but doing so does not certify another release.

A real Git HEAD, `RASP.prj`, project metadata, config, all runtime/helpers and reviewed inputs must be present. Before Stage 4 provision the separately approved template as explained in [examples](../examples/README.md). Do not manufacture missing predecessors or silently replace inputs to pass gates. Start full runs at Stage 0; partial runs require complete validated predecessor evidence.

## Generic MATLAB MCP installation (no SATK)

Acquire the organization's reviewed/pinned binary of the official [MATLAB MCP Server](https://github.com/matlab/matlab-mcp-server), record its version/checksum and use the matching platform. A prebuilt binary avoids Go; source-building is optional. Review its license/security and telemetry policy. Configure it as **matlab** so agent tool allowlists resolve `evaluate_matlab_code`, `detect_matlab_toolboxes`, `check_matlab_code` and other generic tools. SATK's `model_edit`, `model_test`, `satk_initialize`, `sage` and `mbd` are not core dependencies or fallback tools.

Check the actual pinned binary's `--help` before using flags. Development inspected the legacy-named v0.9.1 binary advertising `--matlab-session-mode=new|existing`, `--matlab-root`, `--initial-working-folder`, `--log-folder` and `--disable-telemetry`. Templates below must be verified against your binary, not assumed compatible with every upstream version. Server minimum release support is not RASP release certification.

### Dedicated server configuration and VS Code harness schemas

Create a **short private owned socket/log directory**, outside shared locations, e.g. an approved short absolute home path, with mode 0700. Do not put the server's socket directory under a long publication/session path; Unix socket path length can prevent startup. Preserve logs as durable evidence after owned-process completion. Choose a unique new session ID for each approved run. Do not reuse another user's directory or use a shared MATLAB process.

**Current Copilot harness**: workspace-root `.mcp.json` or personal `~/.copilot/mcp-config.json` (or configured `COPILOT_HOME`) uses top-level `mcpServers`. Use **Chat: Open Customizations → MCP Servers** or **MCP: Add Server**, with the intended harness selected; merge into existing configuration without replacing other servers. Keep all absolute paths/session IDs local:

```json
{
  "mcpServers": {
    "matlab": {
      "type": "stdio",
      "command": "/absolute/path/to/matlab-mcp-server",
      "args": [
        "--matlab-session-mode=new",
        "--matlab-root=/absolute/path/to/MATLAB/R2024b",
        "--initial-working-folder=/absolute/path/to/rasp-agents",
        "--log-folder=/short/private/owned/log-directory",
        "--disable-telemetry=true"
      ],
      "env": {
        "RASP_MCP_SESSION": "dedicated",
        "RASP_MCP_SESSION_ID": "RASP_SESSION_001",
        "GIT_PAGER": "cat",
        "PAGER": "cat"
      },
      "tools": ["*"]
    }
  }
}
```

**Editor-managed Local compatibility**: `.vscode/mcp.json` instead uses top-level `servers`. This alternative is not the Copilot native schema. Verify the installed harness's forwarding/tool support; do not duplicate both schemas and assume both are enforced:

```json
{
  "servers": {
    "matlab": {
      "type": "stdio",
      "command": "/absolute/path/to/matlab-mcp-server",
      "args": [
        "--matlab-session-mode=new",
        "--matlab-root=/absolute/path/to/MATLAB/R2024b",
        "--initial-working-folder=/absolute/path/to/rasp-agents",
        "--log-folder=/short/private/owned/log-directory",
        "--disable-telemetry=true"
      ],
      "env": {
        "RASP_MCP_SESSION": "dedicated",
        "RASP_MCP_SESSION_ID": "RASP_SESSION_001",
        "GIT_PAGER": "cat",
        "PAGER": "cat"
      }
    }
  }
}
```

`--matlab-root` is the installation root, **without /bin**. Set `GIT_PAGER=cat` and `PAGER=cat` in the **server launch environment**, not only the supervisor shell. An already-running process does not receive edited configuration; start a genuinely new dedicated process. Never call MATLAB `setenv` to relabel a shared process as dedicated. Existing/auto attachment is not accepted for core stage admission. Review actual [VS Code MCP schemas](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) for the chosen client.

Review trust/tool approvals and verify connectivity with generic low-impact toolbox detection and `disp(version); disp(matlabroot); disp(pwd);` in the intended owned session. Connection/picker visibility is not exclusivity, license readiness or stage success. Admission rejects open projects, models/libraries and dictionaries; the lease binds one run/session. Current core runners can close all models/dictionaries or clear Test Manager state, so a shared interactive session is unacceptable. Never clear another user's state to gain admission.

## Discover agents and select a model

Open the root containing `Script.md`, `agents/` and `.github/agents/`. Use **Chat: Open Customizations → Agents** to confirm all eleven definitions and the [workflow skill](../.github/skills/rasp-workflow/SKILL.md) are loaded from this checkout, not another profile/plugin. Select **rasp-supervisor** for a full run or cross-stage review; specialists may service only their contract ownership:

| Agent | Stages |
|---|---|
| rasp-requirements | 0–3 |
| rasp-model-generation | 4 |
| rasp-traceability | 5 |
| rasp-autosar | 6 |
| rasp-model-advisor | 7 |
| rasp-test | 8–9 |
| rasp-mil | 10 |
| rasp-code-generation | 11 |
| rasp-sil | 12 |
| rasp-reporting | 13 |

Select the intended model in the chat model control using an organization-permitted provider/account. Model inheritance, reasoning settings, tool names and delegation controls vary by harness: inspect actual activity, not a model label alone. Local frontmatter `agents` restrictions are not universally enforced by Copilot; prompts/tool allowlists are not an OS sandbox. Hosted inference may transmit context under company policy; offline/local inference is not certified. Discovery is not a live specialist invocation, and the deterministic supervisor never calls an LLM on its own.

## Plan, approve and sequentially dispatch

Review component/specification, authored inputs/template, run ID, selected range, timing/interface assumptions and requested backend with the user before execution. New work gets a fresh run ID (letters/digits/underscore/hyphen, max 80 chars). Retries default to zero; at most one explicitly approved infrastructure retry. Requirements/functional logic, timing, numerical algorithms, AUTOSAR interfaces, safety/calibrations and MIL/SIL mismatch corrections require human approval using [correction records](schemas/correction.schema.json); no automatic functional correction is approved.

Plan only (does not run MATLAB; may create the run-root directory):

```bash
bash agents/runtime/supervise.sh plan RUN_ID 0 13
```

After explicit execution approval, choose MCP and the exact dedicated server ID. Keep the bounded supervisor running in a managed background execution while owning specialists service requests sequentially:

```bash
RASP_MATLAB_BACKEND=mcp RASP_MCP_SESSION_ID=RASP_SESSION_001 \
  bash agents/runtime/supervise.sh run RUN_ID 0 12
```

Run storage defaults to sibling `RASP_agent_runs`; an explicit `RASP_AGENT_RUNS_DIR` must remain outside the source checkout. No competing supervisors or specialists may execute/mutate the same run. For each stage:

1. Read its actual `status.json` and `active-mcp.json` in the run directory; obtain `requestFile` using `jq -r .requestFile '<run_dir>/active-mcp.json'`.
2. Inspect that immutable supervisor-produced request and canonical isolated workspace. Only its declared specialist owner may service it; do not manufacture/edit requests, receipts, claims or gates.
3. Through generic **matlab/evaluate_matlab_code**, invoke exactly:

   ```matlab
   addpath('<isolated-workspace>/agents/runtime');
   rasp_execute_stage('<canonical-absolute-request-file>');
   ```

   Use inspected paths, never interpolate untrusted user text. The dispatcher validates sealed contracts/sources/request, admits dedicated ownership, claims once, executes the owned stage in function scope, restores folder/path/environment/file-generation settings and writes a bound receipt. Never call `run(stage)`, raw helpers or internal transport claim/complete commands as a bypass.
4. Wait for the **supervisor to verify both receipt and fresh gate** before delegating the next stage. MATLAB return, receipt alone, owner label or shell success is insufficient. Record real specialist/tool participation separately.

For a full approved range `0 13`, Stage 13 is Bash packaging after accepted predecessors, not a MATLAB request. The [optional dashboard](../orchestration/README.md) remains batch-default and does not provide the MCP specialist request-service loop. Batch execution requires the user's explicit backend choice, never a silent fallback when MCP is blocked.

## Uncertainty, recovery and acceptance

On timeout/disconnect, preserve the uncertain run/workspace: MATLAB may still be running. Never rollback, retry, resume, switch backend or dispatch replacements while execution may be active. `node agents/runtime/mcp-transport.mjs cancel '<run_dir>'` revokes the request but **does not stop MATLAB**. `node agents/runtime/mcp-transport.mjs recover '<run_dir>'` only verifies a completed bound receipt; otherwise remain BLOCKED. `bash agents/runtime/supervise.sh resume RUN_ID` retains sealed backend/session and cannot restore/reissue before receipt verification. Do not force recovery or invent quiescence after killing a process with no receipt.

Missing/stale gates, changed sources, unsupported specs, mandatory failures and interface mismatches fail closed. Preserve expected results/tolerances; no weakening checks to pass. Parameter readback, fresh persisted results and exact hashes establish acceptance. Report actual range, status, logs, workspace, checkpoints, imported predecessors, warnings and blockers. Outputs stay isolated; source promotion, commits, publishing and ECU integration are separate human-owned actions.

## Validation and limitations

Use [source-only tests](../tests/README.md) first. They exercise fixtures/contracts, not licensed MATLAB engineering or live agent dispatch. A dedicated live **Stage 0** development run verified its receipt and fresh gate. The **full Stage 1–12 MCP chain and live VS Code multiagent invocation remain unverified**. The older Stage 1 attempt stalled on an interactive Git pager and failed source-revision provenance acceptance. Current Stage 1 uses `git --no-pager`, and server launch must set both pager variables; this is a source fix, not evidence of a complete successful rerun. No MATLAB was run for this source publication validation.

The approved template binary is intentionally absent; without separately reviewed provisioning Stage 4 blocks. Historical benchmark/reference/freeze workflows, generated outputs, project model binaries, bundled SATK and machine-local MCP config are not distributed. Optional development history/evidence belongs in the separate development publication. AUTOSAR pilot mapping uses `Rte_IRead_*` / `Rte_IWrite_*`, exact InitEvent and Step TimingEvent (0.01 s); host code/SIL does not provide production RTE/BSW, OS scheduling, flashing, HIL, safety certification or ECU deployment.
