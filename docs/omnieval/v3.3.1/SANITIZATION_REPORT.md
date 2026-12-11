# V3.3.1 Sanitization Report

- Date: 2026-12-11
- Source commit: `f18b4ec` (V3.4 README/audit branch)
- Source public package: `TianBao-OmniEval-v3.3-Regression-20261211.zip`
  (SHA256 `a2f6f4c1696de7572ff0b7ba070bda0901fbdad41dd1bc6981109e19df682865`)
- New package: `TianBao-OmniEval-v3.3.1-Sanitized-20261211`
- Status: **SANITIZED PUBLIC RELEASE**
- Old V3.3 package: **quarantined; not replaced, not deleted**

## 1. Why this release exists

The V3.3 public ZIP and the V3.3 Git branch contained three full manifest files
with benchmark questions, reference answers, and private persona prompts. The
V3.4 security audit marked the branch merge as `RELEASE_BLOCKED`. V3.3.1
preserves the valid aggregate results and analysis while removing the payload.

## 2. Removed from the public package

| Removed item | Rows/bytes | Reason |
|---|---:|---|
| `V33_CORE_MANIFEST.jsonl` | 324 rows / 592,017 B | Full questions, messages, reference answers |
| `V33_GENERAL_MANIFEST.jsonl` | 200 rows / 256,314 B | Full C-Eval/CMMLU questions and answers |
| `V33_HOLDOUT_MANIFEST.jsonl` | 24 rows / 21,720 B | Private persona prompts and expected answers |
| `FAILURE_CASES.jsonl` | full archive only | Item-level failure text |
| `*/raw_outputs.jsonl` | full archive only | Raw model responses |
| Old V3.3 ZIP | 1,706,070 B | Replaced by this sanitized package |
| Full local V3.4 archive | local only | Raw outputs and full manifests |
| Model weights/checkpoints | not in repo | Large and not redistributable |

The removed manifests are not linked, copied, or embedded in this package.

## 3. Preserved

| Preserved item | Count |
|---|---:|
| `MODEL_COMPARISON_SUMMARY.json` | Aggregate scores, CIs, anomaly counts |
| `PAIRED_MODEL_RESULTS.csv` | 1,572 per-sample score rows, no prompt/answer text |
| `BASE_PERFORMANCE_REFERENCE.csv` | 8 Base performance cells |
| `STEP_PERFORMANCE_SUMMARY.csv` | 8 Step2516 representative cells |
| `GPU_TELEMETRY.csv` | GPU time series |
| `MODEL_IDENTITY.json` | Model roles and `/workspace` path placeholders |
| Sanitized reports | 4 |
| Charts | 6 PNG + 6 SVG |
| Code | 4 analysis/request/performance scripts |
| Config | 1 public run config with manifest keys removed |
| License/notice | 2 |

All aggregate numbers, per-sample scores, charts, and performance data are
unchanged from V3.3. The four reports were rewritten to remove item-level model
outputs and reference answers while preserving the tables, Wilson intervals,
failure classification, and decision.

## 4. Sanitization actions

1. **Manifests:** excluded all three `V33_*_MANIFEST.jsonl` files.
2. **Reports:** rewrote `BASE_VS_QLORA_VS_STEP2516_REPORT.md`,
   `TRAINING_REGRESSION_REPORT.md`, `GENERATION_DEGENERATION_REPORT.md`, and
   `PERSONALITY_AGENT_RELIABILITY_REPORT.md` to remove quoted model outputs,
   specific reference answers, and item-level examples.
3. **Code:** replaced one exact phrase detector in `charts_v33.py` with a generic
   lexical condition; the charts were not regenerated and aggregate values are
   unchanged.
4. **Config:** created `V33_RUN_CONFIG_PUBLIC.json` without manifest filenames;
   added explicit public-release flags.
5. **Naming:** new package version `v3.3.1`; the old V3.3 filename is not reused
   or overwritten.

## 5. Recursive scan

The clean release directory and this ZIP were scanned for:

- `V33_CORE_MANIFEST`, `V33_GENERAL_MANIFEST`, `V33_HOLDOUT_MANIFEST`;
- `messages`, `expected_answer`, `prompt_text`, `raw_outputs`;
- private persona prompts, reference answers, raw completion text;
- API keys, HF tokens, GitHub tokens, passwords, private keys, `.env`;
- personal email/phone patterns;
- `.git` directories, model weights, checkpoints.

Results are recorded in the final release audit and `SHA256SUMS`. The retained
`PAIRED_MODEL_RESULTS.csv` contains sample IDs and scores only; it does not
contain questions, answers, or completions.

## 6. Reproduction boundary

The public package cannot reproduce the raw-output audit by itself because the
manifests and completions are intentionally excluded. A reproducer must supply
their own licensed copies of the benchmarks and the private persona set, then
reconstruct manifests under the same protocol. The code is retained for
methodology, not as a standalone benchmark.

## 7. Release decision

- **V3.3.1 is safe to distribute as a standalone sanitized artifact.**
- **The old V3.3 ZIP remains quarantined.**
- **The V3.3/V3.4 branch history still contains the old manifests**; merging it
  into `main` remains `RELEASE_BLOCKED`.
- No Git history was rewritten, no remote branch deleted, and no repository
  visibility changed.

## 8. Limits

- Third-party dataset licenses were not re-verified; no full questions/answers
  are redistributed.
- Per-sample scores are retained; raw completions are not.
- The persona set is 12 unique questions, not 24 independent samples.
- IFEval Base has 89 paired scoreable rows due the NLTK `punkt_tab` error.
- Performance is not a same-GPU fixed-output-length benchmark.
