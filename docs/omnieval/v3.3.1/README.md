# TianBao OmniEval V3.3.1 — Sanitized Public Regression Archive

- Date: 2026-12-11 (Asia/Shanghai)
- Source: V3.3 regression run, commit `f18b4ec`
- Status: **SANITIZED PUBLIC RELEASE**
- Models: Base, historical QLoRA V4 adapter, Step2516 full checkpoint.
- No training, no checkpoint modification, no model promotion.
- The old V3.3 package remains quarantined and is not part of this release.

This package preserves the valid V3.3 aggregate results, per-sample scores,
performance data, reports, charts, and original analysis code. It **excludes**
all full manifests, test questions, reference answers, private persona prompts,
and raw model responses.

## Headline

| Test | N | Base | QLoRA V4 | Step2516 |
|---|---:|---:|---:|---:|
| GSM8K final-number | 100 | 0.89 | 0.87 | **0.65** |
| IFEval strict paired | 89 | 0.820 | 0.854 | **0.685** |
| C-Eval letter | 100 | 0.72 | 0.72 | **0.76** |
| CMMLU letter | 100 | 0.78 | 0.77 | 0.72 |
| ChartQA | — | — | — | NOT_TESTED |
| AISHELL | — | — | — | NOT_TESTED |
| Persona identity (12 unique) | 12 | 2/12 | 2/12 | **4/12** |
| No-camera state refusal | 1 | 0/1 | 0/1 | **1/1** |

**Step2516 is not a deployment candidate.** GSM8K −24 pp and IFEval −13.5 pp are
selective but severe. C-Eval +4 pp and CMMLU −6 pp show mixed knowledge effects.
Persona/state improved on a small set but does not offset the reasoning loss.

The old 24-row persona counts map to 12 unique questions: 4/24 = 2/12,
8/24 = 4/12. The old 2-row state count maps to one unique question.

## Included

| Path | Content |
|---|---|
| `data/MODEL_COMPARISON_SUMMARY.json` | Aggregate per-dataset scores, Wilson intervals, anomaly counts |
| `data/PAIRED_MODEL_RESULTS.csv` | 1,572 per-sample score rows (no prompts/answers) |
| `data/BASE_PERFORMANCE_REFERENCE.csv` | Base latency/throughput reference |
| `data/STEP_PERFORMANCE_SUMMARY.csv` | Step2516 representative latency; actual completion lengths |
| `data/GPU_TELEMETRY.csv` | GPU telemetry time series |
| `data/MODEL_IDENTITY.json` | Model roles and `/workspace` path placeholders |
| `data/V33_RUN_CONFIG_PUBLIC.json` | Fixed protocol and counts; no manifest filenames |
| `reports/*.md` | Four sanitized analytical reports |
| `charts/*.png`, `charts/*.svg` | Six core V3.3 charts |
| `code/*.py` | Analysis, chart, request, and performance scripts |
| `LICENSE`, `NOTICE` | Repository license and third-party notice |

## Excluded

- `V33_CORE_MANIFEST.jsonl` (324 rows): full GSM8K/IFEval/FollowBench questions,
  messages, reference answers.
- `V33_GENERAL_MANIFEST.jsonl` (200 rows): full C-Eval/CMMLU questions/answers.
- `V33_HOLDOUT_MANIFEST.jsonl` (24 rows): private persona prompts and expected
  answers.
- All raw model outputs and per-item completion text.
- The old `TianBao-OmniEval-v3.3-Regression-20261211.zip`.
- The full local V3.4 archive and any model weights/checkpoints.

## Reproduction boundary

The public scripts document the evaluation method, but they are **not runnable
as a standalone benchmark** because the manifests and raw outputs are excluded.
A reproducer must supply their own licensed copies of GSM8K, IFEval, FollowBench,
C-Eval, CMMLU, and the private persona set, then reconstruct manifests with the
same sample IDs and protocol.

Fixed protocol: BF16, context 4096, TP1, PP1, `enforce_eager=true`,
prefix caching off, temperature 0, top_p 1, seed 42, `enable_thinking=false`.
Step2516 used GPU0:18025; Base + QLoRA adapter used GPU1:18026. The two models ran
on different GPUs; latency is not a same-GPU training-effect claim.

## Performance caveat

`STEP_PERFORMANCE_SUMMARY.csv` records actual completion lengths often in the
15–37 token range. V3.3 performance did not set `ignore_eos`, so these cells are
not a fixed-output-length benchmark and must not be converted into an inference
speedup.

## Data and security

- No API keys, tokens, passwords, private keys, or credential files.
- No `.git` directory, model weights, checkpoints, or raw outputs.
- Full manifests are excluded from this package and from the clean release
  directory. The old V3.3 branch history still contains them; see
  `SANITIZATION_REPORT.md` and the repository security audit.

## License

Original code and documentation: `LicenseRef-NC-Research-1.0`. Third-party
datasets and libraries remain under their own terms. No third-party question or
answer text is redistributed here.
