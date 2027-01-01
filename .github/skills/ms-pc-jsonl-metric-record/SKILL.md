---
name: ms-pc-jsonl-metric-record
description: Use when changing or reviewing this repository’s JSONL metric-record validator consumer, its upstream workflow invocation, revision pins, or validation evidence.
---

# ms-pc-jsonl-metric-record

## Purpose and scope

This repository is a consumer for the Microsoft PC Management validation suite; it invokes one upstream validation rather than implementing the metric writer. The `jsonl-metric-record` case is documented to check that a produced metric is exactly one parseable JSON line with the name `llm.generated_tokens` and value `7`. Treat this as the documented validation contract, not as proof that a particular run succeeded.

The README identifies the reusable upstream workflow and pins it to revision `797d19f43d102209b4a4409535e5d1bc229c5aec`. Keep this repository’s role narrow: do not duplicate or patch upstream implementation in this consumer.

## Workflow

1. Read `README.md` and the relevant file under `.github/workflows/` before editing; establish whether the request concerns documentation, invocation, or the upstream revision.
2. For workflow changes, preserve the single intended `validator_id: jsonl-metric-record` invocation and its documented triggers (push and pull request to `main`, and manual dispatch), unless the request explicitly changes them.
3. If intentionally upgrading the upstream suite/source revision, update all related pins together. Review the diff to ensure workflow and documentation do not point to inconsistent revisions. Do not update pins incidentally.
4. Make the smallest change in this consumer that meets the request. Do not infer undocumented APIs or behavior from upstream filenames or test names.
5. Verify proportionately. For documentation, YAML, and other syntax/config-only changes, inspect the diff and perform available static or syntax validation (for example, YAML parsing when a parser is available). Stop at static validation for syntax-only tasks; do not imply runtime, integration, or hardware validation.
6. Run the documented upstream .NET test only when runtime verification is requested and the required environment is available. The README reports a .NET SDK 10 and test-package requirement and a compile-blocking invalid class declaration in `InferenceTests.cs` at the pinned revision. Treat that as README-reported, revision-specific context: check current CI or actual command output before presenting it as current test evidence. Do not conceal or “fix” an upstream failure in this consumer.

## Workload and evidence boundaries

For benchmark or performance-related requests, avoid expensive or hardware-affecting workloads unless the user explicitly asks for them. Prefer inspection of existing CI results and static checks when those answer the request.

In your report, identify changed files, checks actually performed and their outcomes, the relevant pinned revision, and any unavailable or failed validation. Distinguish static/syntax checks from upstream test execution; cite CI or command output when available. Never claim a test passed, runtime behavior was verified, or hardware was exercised without evidence.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
