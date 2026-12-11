# Training Regression Report — Step2516 vs Base (Sanitized)

- Experiment: V3.3 / EXP-REGRESSION-01
- Release: V3.3.1 sanitized public archive
- Comparison: MiniCPM-o 4.5 BASE vs full-parameter SFT Step2516
- Scope: 100 GSM8K, 89 paired IFEval, 100 C-Eval, 100 CMMLU, 12 unique persona questions.
- No training, no checkpoint modification, no model promotion.

## 1. Headline

| Test | N | Base | Step2516 | Change |
|---|---:|---:|---:|---:|
| GSM8K final-number | 100 | 0.89 | 0.65 | **−24.0 pp** |
| IFEval strict paired | 89 | 0.820 | 0.685 | **−13.5 pp** |
| C-Eval letter | 100 | 0.72 | 0.76 | **+4.0 pp** |
| CMMLU letter | 100 | 0.78 | 0.72 | **−6.0 pp** |
| Persona identity keyword | 12 unique | 2/12 | 4/12 | **+2/12 (+16.7 pp)** |
| No-camera state refusal | 1 | 0/1 | 1/1 | **+1/1** |

Wilson 95% for Step2516 GSM8K: 0.553–0.736; Base: 0.814–0.937. The intervals
do not overlap, so the GSM8K drop is not explained by sampling noise alone.

## 2. Failure classification

- GSM8K Step2516 errors are mostly **wrong intermediate arithmetic or wrong
  problem decomposition**, not final-number extraction. A stricter answer
  extractor cannot repair them.
- IFEval has **17 truncation** and **19 repetition** flags, overlapping into
  **27 unique anomaly rows**, versus 19% any-anomaly for Base. The instruction
  failure is broader than math.
- GSM8K has **0** empty/repetition/template flags in the Step2516 100-row screen.
  The 35 wrong answers are generally coherent and wrong; this is not an
  infinite-loop epidemic.
- Persona/state behavior improved on the small held-out set, but the sample is
  too small for a general persona claim.

## 3. Interpretation

The pattern is **selective catastrophic forgetting**, not uniform collapse:

- C-Eval rises 4 pp; CMMLU falls 6 pp.
- GSM8K and IFEval fall sharply.
- Persona/state improves on a small set.
- ChartQA and AISHELL were not part of V3.3; V3.4 later showed ChartQA retained
  and AISHELL degraded.

A plausible cause is a training-data mixture that over-weighted persona/style
data and lacked math/instruction replay. This is a hypothesis; no data ablation
was performed. The public archive contains aggregate evidence, not private
training rows.

## 4. Required gates for the next checkpoint

Any recovery checkpoint should be evaluated before promotion:

1. GSM8K ≥ Base − 2 pp.
2. IFEval ≥ Base − 3 pp on the same paired IDs.
3. C-Eval and CMMLU not below Base − 2 pp.
4. ChartQA not below Base − 3 pp.
5. AISHELL CER not above Base + 0.05.
6. Persona/state not below the V3.3 Step2516 result.
7. No increase in truncation/repetition anomalies.

Frozen GSM8K/IFEval test rows must not be used as replay data. Keep Base and
Step2516 as reference checkpoints; add a hard rollback gate.

## 5. Limits

- 100-row text screening, not a full benchmark.
- IFEval 89 paired rows; Base 11 rows failed due NLTK `punkt_tab`.
- FollowBench has no frozen scorer and is not a quality result.
- Performance is not a same-GPU fixed-token comparison.
- No causal data ablation.
