# Generation Degeneration Report (Sanitized)

- Experiment: V3.3 / EXP-REGRESSION-01
- Scope: 300 core text prompts per model (100 GSM8K, 100 IFEval, 100 FollowBench).
- Release: V3.3.1 sanitized public archive.
- This report contains aggregate anomaly rates only. It does not reproduce model
  outputs, reference answers, or benchmark questions.

## 1. Anomaly screen

| Suite | Base | QLoRA V4 | Step2516 |
|---|---:|---:|---:|
| IFEval any-anomaly | 19% | 21% | **27%** |
| IFEval truncation | — | — | 17/100 |
| IFEval repetition | — | — | 19/100 |
| GSM8K any-anomaly | 1% | 3% | **0%** |
| FollowBench any-anomaly | 17% | 18% | 16% |

The IFEval categories overlap; Step2516 has 27 unique anomaly rows, not 36.
The public archive does not include the flagged completions.

## 2. What the screen shows

- **No infinite-loop epidemic on GSM8K.** Step2516 has no empty, repetition, or
  template-leak flags in the 100-row GSM8K screen. Its 35 errors are generally
  short, coherent, and wrong.
- **IFEval is different.** Step2516 has more truncation and repetition, and a
  lower strict score. Instruction following is damaged beyond math.
- **FollowBench is unscored.** The anomaly rate is not a quality score; no frozen
  official scorer was available.
- **A repetition-only guard would miss the math regression.** The failure mode
  is semantic wrong reasoning, not repeated text.

## 3. Interpretation

Generation pathology and answer correctness are separate axes:

- GSM8K: low generation anomaly, low accuracy.
- IFEval: elevated generation anomaly and lower strict accuracy.
- Persona: small-sample state/persona change, no automatic correctness score.

The Step2516 problem is therefore a combination of **coherent-but-wrong
reasoning** and **instruction/truncation degeneration**, not one uniform
"model is looping" failure.

## 4. Limits

- 100 prompts per suite, not 300–1000; this is a partial target.
- Anomaly flags are heuristic; they do not replace human review.
- No raw completions or reference answers are included in the sanitized archive.
- FollowBench quality is NOT_TESTED.
