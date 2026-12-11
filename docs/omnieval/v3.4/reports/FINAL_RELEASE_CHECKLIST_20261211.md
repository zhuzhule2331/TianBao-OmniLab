# Final Main Release Checklist — 2026-12-11

- Clean main base: `ba291e2` (`origin/main`)
- Latest experiment commit: `f18b4ec`
- Release target: **GitHub default branch `main`**, not the experiment branch
- Status: **READY_FOR_USER_RELEASE** after the user reviews the clean tree.
- The old V3.3/V3.4 branch history remains `RELEASE_BLOCKED` for direct merge.
- No Git write was executed by the assistant.

## 1. Safe public artifacts

| Artifact | Status | Note |
|---|---|---|
| V3.1 baseline ZIP | SAFE | Metadata/aggregates; no Q/A fields |
| V3.2 duplex ZIP | SAFE | Synthetic cases; metrics only |
| V3.2.1 reliability ZIP | SAFE | Synthetic cases; metrics only |
| **V3.3.1 sanitized ZIP** | **SAFE replacement** | 33 files; 435,188 B; `dec42ea2…e2be` |
| V3.4 multimodal ZIP | SAFE standalone | 31 files; no manifests/raw |
| V3.4 reports, charts, code | SAFE | No private corpus or secrets |
| READMEs, V3.3.1 reports, charts | SAFE | 131 Markdown links checked, 0 broken |

## 2. Quarantine / must not publish

| Artifact | Reason |
|---|---|
| Old `TianBao-OmniEval-v3.3-Regression-20261211.zip` | Contains full `V33_*_MANIFEST.jsonl` |
| `docs/omnieval/v3.3/data/V33_CORE_MANIFEST.jsonl` | Full third-party questions/answers |
| `docs/omnieval/v3.3/data/V33_GENERAL_MANIFEST.jsonl` | Full third-party questions |
| `docs/omnieval/v3.3/data/V33_HOLDOUT_MANIFEST.jsonl` | Private persona prompts/answers |
| V3.4 full local archive | Raw outputs, full manifests, media paths |
| Direct merge of V3.3/V3.4 history into `main` | Inherits the old exposure |

## 3. Verified checks

| Check | Result |
|---|---|
| Clean tree files | 327; exact bytes/hashes in the clean-release audit |
| Clean tree `.git` present | No |
| Old V3.3 directory present | No |
| Old V3.3 ZIP present | No |
| Nested ZIPs recursively checked | 5 |
| Full V3.3 manifests / raw outputs in nested ZIPs | 0 |
| Secret patterns in clean tree | 0 |
| Email/phone patterns in clean tree | 0 |
| Server-home absolute paths | 0 |
| Markdown links in clean tree | 131, 0 broken |
| README charts per language | 28 |
| V3.4 SVG XML parse | 15/15 |
| V3.4 SVG trailing spaces | 0 |
| Root CPU unittest | 9/9 |
| `claims` / `budget` / `manifest` / `events` | exit 0 |
| V3.3.1 ZIP integrity | OK |
| V3.3.1 ZIP SHA256 | `dec42ea2f9415d5e262a77c6cfc7258b791fbb6900e0b95711f54cc5d97ae2be` |
| Clean release ZIP checksums | 5/5 OK |
| V3.4 full/slim archive | unchanged; `ee053d36…59e4` / `c67d7920…2deb` |

## 4. Clean-tree contents

The clean tree is a complete, Git-applicable project snapshot based on the
current public files:

- root `README.md`, `README.zh-CN.md`, `LICENSE`, `NOTICE`;
- `benchmarks/`, `src/`, `tests/`, `examples/`, `native/`, `docs/`, `historical/`,
  `experiments/`, `skills/`;
- sanitized `docs/omnieval/v3.3.1/` with aggregate data, reports, charts, code;
- V3.1, V3.2, V3.2.1, V3.3.1, V3.4 public ZIPs;
- no V3.3 full manifests, no old V3.3 ZIP, no `.git`, no weights/checkpoints.

## 5. User release commands (recommended: PR into `main`)

Use a **fresh clone** so the old experiment worktree and old untracked files do
not enter the release.

```bash
# 1. Fresh clone of the clean main history
cd /workspace
git clone https://github.com/zhuzhule2331/TianBao-HeteroTrain.git tianbao-release
cd tianbao-release
git switch main
git pull --ff-only origin main

# 2. Create a release branch from clean main
git switch -c release/omnieval-v3.4-sanitized

# 3. Copy the audited clean tree over the fresh clone
#    Replace /path/to/clean with the audited clean directory.
rsync -a --exclude='.git/' /path/to/clean/TianBao-Public-Release-Clean-20261211/ ./

# 4. Inspect before staging
git status --short
find . -name 'V33_*MANIFEST.jsonl' -o -name 'TianBao-OmniEval-v3.3-Regression-20261211.zip' | head

# 5. Stage the complete public tree and verify
git add -A
git diff --cached --check
git diff --cached --stat

# 6. Commit and push the release branch
git commit -m "docs(eval): publish sanitized OmniEval V3.3.1 and final V3.4 results"
git push -u origin release/omnieval-v3.4-sanitized

# 7. Open a PR to main in GitHub, review the file list, then merge.
#    Do not merge the old docs/omnieval-v3.3-regression or
#    docs/omnieval-v3.4-multimodal branches.
```

After the PR merges, `main` is the default branch and its `README.md` /
`README.zh-CN.md` are the GitHub homepage. No default-branch change is needed.

### Direct push alternative

Only if branch protection allows it and the user accepts the risk:

```bash
git push origin HEAD:main
```

A PR is preferred because it gives a final diff review.

## 6. Old branch cleanup plan

Do this **after** the sanitized `main` release is live and verified.

| Ref | Action | Reason |
|---|---|---|
| `docs/omnieval-v3.3-regression` | Delete remote branch or make private | Tip contains the three full manifests |
| `docs/omnieval-v3.4-multimodal` | Delete remote branch or make private | Descendant of V3.3; inherits manifests |
| `docs/omnieval-v3.2.1-duplex` | Keep or archive | No V3.3 manifests; synthetic duplex results |
| `eval/omnieval-v3.1-20261208` | Keep or archive | V3.1 metadata/aggregates |
| `main` | **Keep** | Clean base for the sanitized release |

Example destructive cleanup, **user-only**:

```bash
git push origin --delete docs/omnieval-v3.3-regression
git push origin --delete docs/omnieval-v3.4-multimodal
```

Deleting a branch removes the ref, not every cached object. Existing forks,
clones, PR refs, GitHub caches, and search indexes may retain the old content.
If the data must be revoked, use GitHub Support's sensitive-data removal process
and contact fork owners; do not assume `git push --delete` erases copies.

## 7. Decisions for the user

1. Approve the sanitized V3.3.1 package and clean-tree diff.
2. Publish through a PR into `main`; do not merge the old docs branches.
3. Delete or privatize the two exposed remote branches after the release.
4. Decide on the personal Git author metadata in `ba291e2`; no history rewrite
   by the assistant.
5. Complete third-party license review before redistributing any full dataset.

## 8. Unresolved

- Real playback, official FullDuplexBench, full Agent execution, Step2516 native
  duplex, OCRBench/TextVQA/MVBench, M1 single-GPU acceptance.
- Step2516 recovery SFT and checkpoint gates.
- Third-party license review and old branch/fork cleanup.
