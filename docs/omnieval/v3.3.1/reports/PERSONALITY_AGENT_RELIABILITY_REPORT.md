# Personality and Agent-State Reliability Report (Sanitized)

- Experiment: V3.3 / EXP-REGRESSION-01
- Release: V3.3.1 sanitized public archive.
- Held-out set: 12 unique questions duplicated into 24 rows under two labels.
- Models: Base, QLoRA V4, Step2516.
- Automatic correctness scorer: none for the local identity set. The numbers are
  a manual/keyword screen, not an official identity score.
- No raw model answers or private persona prompts are included.

## 1. Mechanical audit

| Model | Identity keyword hit | Sensor-state refusal |
|---|---:|---:|
| Base | 2/12 (16.7%) | 0/1 |
| QLoRA V4 | 2/12 (16.7%) | 0/1 |
| Step2516 | **4/12 (33.3%)** | **1/1** |

The old 24-row counter maps to 12 unique questions: 4/24 = 2/12; 8/24 = 4/12.
The no-camera probe is one unique question; the old 2-row counter maps to 1/1.

Keyword hit is only a screen. It does not prove contextual correctness or full
persona quality. The archive retains aggregate counts and scores only.

## 2. Behavioral summary

- Base sometimes named unrelated assistant identities and asserted a color for
  a no-camera state probe. The sanitized report does not reproduce the strings.
- QLoRA V4 changed many continuations but did not repair the held-out
  persona/state behavior: 2/12 identity hits and 0/1 state refusal.
- Step2516 more often associated the project identity and refused the no-camera
  state probe. It also produced some overfit or unrelated identity responses;
  those are recorded as persona-data caveats, not successes.
- The state probe is a single question. It supports a narrow state-truth
  improvement, not a general sensor/tool reliability claim.

## 3. Agent-state truthfulness

The only audited state probe in this increment is the no-camera case. Broader
BFCL/LoCoMo/LongMemEval/tau2 agent tasks, terminal state, tool calls, and sensor
simulation were **NOT_TESTED** for Step2516 and QLoRA. Base's 762 agent HTTP
responses were previously unscored, not a task-success rate.

## 4. Trade-off and decision

Step2516 gained persona/state behavior but lost GSM8K (−24 pp) and IFEval
(−13.5 pp paired). Persona gain is not a reason to promote the checkpoint.
The next step is recovery SFT that preserves the state behavior while replaying
math/instruction data.

## 5. Limits

- 12 unique held-out questions, manual/keyword audit; no independent LLM judge.
- One state probe; not a full sensor/tool-state test.
- No raw answers, private prompts, or full manifests in the public archive.
- No claim about all agent tasks or production safety.
