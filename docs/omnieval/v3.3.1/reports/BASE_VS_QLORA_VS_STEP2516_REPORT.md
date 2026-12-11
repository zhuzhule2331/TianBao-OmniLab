# BASE vs QLoRA V4 vs Step2516 — Sanitized Paired Comparison

- Experiment: EXP-REGRESSION-01 / TianBao OmniEval V3.3
- Release: V3.3.1 sanitized public archive
- Date: 2026-12-11 (Asia/Shanghai)
- Status: **PARTIAL** — text core + held-out persona; multimodal/agent full matrix not completed.
- No training, weight modification, checkpoint export, or model promotion in this round.
- This report contains aggregate results only. Full manifests, test questions, reference answers, and raw model responses are intentionally excluded.

## 1. Models and deployment

| ID | Artifact | Deployment | Identity |
|---|---|---|---|
| M0 Base | `/workspace/models/MiniCPM-o-4_5` | frozen P1 BASE outputs; same protocol | BASE |
| M1 QLoRA V4 | `.../personality_qlora_20261123_215800/best_adapter` | Base + vLLM LoRA adapter (`qlora`), GPU1:18026 | historical QLoRA V4, 3,833,856 trainable parameters |
| M2 Step2516 | `.../MiniCPM-o-4_5-TianBao-FFT-After1792-1xmuq-Step2516` | full BF16 checkpoint, GPU0:18025 | FFT export report PASS, final step 2516 |

Fixed protocol: BF16, context 4096, TP1, PP1, `enforce_eager=true`,
`prefix_caching=false`, `enable_thinking=false`, temperature 0, top_p 1, seed 42.
QLoRA is a vLLM LoRA adapter on the same Base weights, not a merged checkpoint.
The adapter output differed from Base on 182/324 shared core samples, so it was
not silently ignored.

## 2. Sample denominators

| Suite | Base | QLoRA | Step2516 | Scoring |
|---|---:|---:|---:|---|
| GSM8K | 100 | 100 | 100 | final-number exact |
| IFEval | 100 (89 scored) | 100 | 100 | official vendored strict checker |
| C-Eval | 100 | 100 | 100 | letter accuracy |
| CMMLU | 100 | 100 | 100 | letter accuracy |
| FollowBench | 100 | 100 | 100 | **unscored**, anomaly only |
| Persona held-out | 24 rows / 12 unique | 24 / 12 unique | 24 / 12 unique | manual/keyword audit |
| ChartQA/AISHELL/MVBench | NOT_TESTED | NOT_TESTED | NOT_TESTED | no V3.3 run |

Base rows are frozen P1 BASE outputs for the same sample IDs. Step2516/QLoRA
used the same manifests, prompts, sampling parameters, and output caps in the
private run. The public archive retains only scores and aggregates.

IFEval has 89 paired scoreable IDs because 11 Base rows hit an NLTK
`punkt_tab` scorer dependency error, not because the benchmark contained 89
items. The raw 100-row denominators are also shown where relevant.

The persona set is 12 unique questions duplicated under two labels. The old
24-row hits map to 12 unique as follows: Base 4/24 = 2/12; QLoRA 4/24 = 2/12;
Step2516 8/24 = 4/12. The no-camera state probe has 2 rows for the old counter
and 1 unique question in V3.4; this report uses 0/1, 0/1, 1/1.

## 3. Core results

### GSM8K

| Model | Correct / N | Accuracy | Wilson 95% |
|---|---:|---:|---|
| Base | 89/100 | **0.89** | 0.814–0.937 |
| QLoRA V4 | 87/100 | **0.87** | 0.790–0.922 |
| Step2516 | 65/100 | **0.65** | 0.553–0.736 |

Step2516 vs Base: **−24.0 percentage points** (relative **−26.97%**).

### IFEval (paired scoreable IDs)

| Model | Strict all / N | Accuracy |
|---|---:|---:|
| Base | 73/89 | **0.820** |
| QLoRA V4 | 76/89 | **0.854** |
| Step2516 | 61/89 | **0.685** |

Raw 100-row view: Base 73/100 (89 scoreable), QLoRA 83/100, Step2516 65/100.
On the paired 89 IDs, Step2516 vs Base is **−13.5 pp**; QLoRA is **+3.4 pp**.

### C-Eval / CMMLU

| Dataset | Base | QLoRA V4 | Step2516 | Step − Base |
|---|---:|---:|---:|---:|
| C-Eval | 0.72 | 0.72 | **0.76** | **+4.0 pp** |
| CMMLU | 0.78 | 0.77 | **0.72** | **−6.0 pp** |

This is **selective**, not uniform, forgetting: broad multiple-choice knowledge is
mostly retained; mathematical reasoning and instruction following are severely
degraded.

### FollowBench

No frozen official scorer is present. All three models ran the same 100 rows;
quality is **NOT_TESTED**. Only completion status and generation anomalies are
reported. This is not a quality score.

## 4. Personality and state truthfulness

Held-out set: 12 unique questions + 1 no-camera state question.

| Model | Identity keyword hit | Sensor-state refusal |
|---|---:|---:|
| Base | 2/12 (16.7%) | 0/1 |
| QLoRA V4 | 2/12 (16.7%) | 0/1 |
| Step2516 | **4/12 (33.3%)** | **1/1** |

Step2516 refused the no-camera state probe while Base and QLoRA asserted a
color without visual input. This is a real single-probe improvement, not a
general state-truth guarantee. Some Step2516 identity responses remained
overfit or unrelated; keyword hits are a screen, not full persona quality.

## 5. Performance

Representative cells, Base historical GPU1 (30 runs/cell) vs Step2516 GPU0
(3 runs/cell). This is **not a same-GPU paired benchmark** and cannot support a
training-speed claim.

| Target in/out | Base TTFT P50 | Step TTFT P50 | Base TPOT P50 | Step TPOT P50 |
|---|---:|---:|---:|---:|
| 16/32 | 88.3 ms | 94.6 ms | 41.5 ms | 39.9 ms |
| 16/128 | 87.8 ms | 96.7 ms | 41.4 ms | 40.0 ms |
| 128/32 | 117.0 ms | 104.9 ms | 47.4 ms | 42.0 ms |
| 128/128 | 113.6 ms | 103.9 ms | 42.1 ms | 42.5 ms |
| 512/32 | 216.8 ms | 259.4 ms | 39.1 ms | 42.0 ms |
| 512/128 | 228.7 ms | 255.1 ms | 41.8 ms | 42.0 ms |
| 2048/32 | 772.4 ms | 748.2 ms | 41.8 ms | 40.1 ms |
| 2048/128 | 766.3 ms | 737.5 ms | 41.9 ms | 39.7 ms |

Step2516 often stopped before the requested output cap (15–37 tokens in short
prompts); actual `completion_tokens` are in `STEP_PERFORMANCE_SUMMARY.csv`.
The latency table is a capacity check, not a quality or speedup claim. QLoRA
performance is **NOT_TESTED**.

## 6. Decision

- **Do not promote Step2516 to deployment.** GSM8K and IFEval regressions are
  large and selective; persona/state gain does not offset them.
- **QLoRA V4** preserves general text but does not repair persona/state.
- **Base** remains the fallback.
- The next step is recovery SFT with math/instruction replay and hard gates,
  not another deployment attempt.

## 7. Limits

- Small screening sets; Wilson intervals are wide.
- Persona is keyword/manual, not an official identity score.
- FollowBench is unscored; raw data is not in the public archive.
- ChartQA, AISHELL, MVBench, full Agent matrix, and official FullDuplexBench
  scoring were **NOT_TESTED** in V3.3.
- Performance is not same-GPU and not fixed-output-length.
