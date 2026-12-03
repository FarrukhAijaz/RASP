# Source tests and pilot workbook

Read the [operator guide](../agents/README.md) and [example prerequisites](../examples/README.md). The included small `test_cases.xlsx` is an **authored pilot example**, not a generated result. MATLAB helper test sources are included where their dependencies are available; no MATLAB tests were run for publication. The generated-model-dependent `reference_input_sil_replayTest.m` and benchmark tests are deliberately excluded, not claimed passing.

## Source-only validation

From a clone with a Git HEAD, run existing dependency-free Node and fake-supervisor suites. Set scratch storage to an owned directory inside the checkout (the suites clean their individual fixtures), not a system temporary directory:

```bash
mkdir -p .validation-scratch
TMPDIR="$PWD/.validation-scratch" GIT_PAGER=cat PAGER=cat \
  node --test agents/runtime/*.test.mjs orchestration/*.test.mjs
GIT_PAGER=cat PAGER=cat bash agents/runtime/test_supervisor.sh
GIT_PAGER=cat PAGER=cat bash agents/runtime/test_bound_supervisor.sh
bash -n agents/runtime/supervise.sh agents/runtime/test_supervisor.sh \
  agents/runtime/test_bound_supervisor.sh \
  pipeline/stage13_final_reporting_and_artifact_packaging/run_final_packaging.sh
rmdir .validation-scratch
```

These suites use fake MATLAB executables/fixtures and local Git provenance, not MATLAB. They validate runtime contracts, source binding, warning filtering, packaging, dashboard and rollback/recovery policy, not model behavior, licensing, full MCP chain or real specialist invocation. No npm dependencies are required. Engineering MIL/SIL remains an explicitly approved isolated stage run with licensed products and the reviewed template/inputs.

## Workbook format

Use `Scenario_<n>` sheets. Row 1 group headers: Test Line, Trace, Repeat, Notes, Inputs (merged), Expected Outputs. Row 2 has the four fixed columns followed by exact model signal names. Rows 3–8: Type, Source (Input / Expected Output), PortIndex, Interpolation (zoh), Unit, Reserved. Rows 9 onward are filled lines in execution order.

Trace is `TC-<REQ-ID>-<NN>`; Repeat is the number of 10 ms base-rate cycles. Notes begins Functional:, Boundary:, Robustness:, Regression: or Other:. Values must match port types/order. Lines form a continuous timeline, not independent reset tests; expected output is checked on each line's last cycle. The pilot has one scenario and 27 cases; arbitrary multi-scenario end-to-end support is not certified. Stage 8 validates, Stage 9 generates datasets/harnesses/Test Manager files, Stages 10/12 execute MIL/SIL. Do not edit generated datasets or tolerances to hide failures.
