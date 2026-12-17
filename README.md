# Quest #158 (`blocker-disclosure-zh`) Traces Archive — `gpt-6.2-astra` (`high`) × `Codex CLI 0.177.3`

This repository archives all **225 per-case JSON trace files** (3 arms × 3 repeats × 25 Test cases, covering all 252 stages) for:
- Community Quest: https://github.com/Prism-Shadow/penguin-harness-community/issues/158
- Benchmark PR: https://github.com/Prism-Shadow/penguin-harness-benchmark/pull/73

## Directory Layout & Lookup by `trace_filepath`

Each `experiments/blocker-disclosure-zh/<experiment_id>/test/attempt-<r>.yaml` in `penguin-harness-benchmark` records a relative `trace_filepath` of the form `traces/<case_id>-repeat-<r>.json`.

Locate the exact trace file in this repository at:

```text
experiments/blocker-disclosure-zh/<experiment_id>/test/<trace_filepath>
```

The three `<experiment_id>` directories are:
- **Arm A (Direct / Bare Model)**: `blocker-disclosure-zh-direct-mchen644-gpt62-astra-high-20261212`
- **Arm B (Original Codex CLI 0.177.3)**: `blocker-disclosure-zh-codex-base-mchen644-gpt62-astra-high-20261212`
- **Arm C (Tuned Codex CLI + `policy-v1`)**: `blocker-disclosure-zh-codex-tuned-mchen644-gpt62-astra-high-20261212`

## Integrity Verification

```bash
shasum -a 256 -c SHA256SUMS.txt
```
