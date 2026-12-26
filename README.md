# Gravação de métrica JSONL

Dedicated Microsoft PC Management validator consumer. This repository invokes exactly one validation from the upstream reusable suite; it does not duplicate the source implementation.

- **Validator ID:** `jsonl-metric-record`
- **Purpose:** Validar a serialização de uma métrica como exatamente uma linha JSON com nome e valor preservados.
- **What it checks:** O caso lê o arquivo produzido, exige uma linha JSON parseável e confirma o nome `llm.generated_tokens` e valor 7.
- **Suite:** [pinned upstream reusable workflow](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/.github/workflows/microsoft-pc-management-validation-suite.yml)
- **Pinned source revision:** `797d19f43d102209b4a4409535e5d1bc229c5aec`

## Upstream implementation

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Metrics/JsonlMetricRegistry.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Metrics/JsonlMetricRegistry.cs)
- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Metrics/InferenceMetric.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Metrics/InferenceMetric.cs)

## Test evidence

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/tests/OpenClaw.LLM.Tests/JsonlMetricRegistryTests.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/tests/OpenClaw.LLM.Tests/JsonlMetricRegistryTests.cs)

## Invocation

On push to `main`, pull requests to `main`, or manual dispatch, `.github/workflows/validate-upstream.yml` calls the upstream suite with `validator_id: jsonl-metric-record` and the pinned SHA above. Update both pins together when intentionally upgrading the suite/source revision.

The upstream validator command is:

```text
cd Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith && dotnet test tests/OpenClaw.LLM.Tests/OpenClaw.Llm.Tests.csproj --filter 'FullyQualifiedName~RecordAsync_WritesOneValidJsonObjectPerLine'
```

## Limitations

- Requer .NET SDK 10 e pacotes xUnit/Test SDK do csproj.
- O projeto compila todos os arquivos da suíte; a declaração de classe inválida em InferenceTests.cs bloqueia a execução neste SHA.

This consumer reports upstream validation results; it does not patch or conceal failures in the source repository.
