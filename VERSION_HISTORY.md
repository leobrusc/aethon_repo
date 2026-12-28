# AETHON historical version reconstruction

## Classification rule

Git commits establish what code existed and when; they do not by themselves establish a named software version. The labels below remain unresolved until a project researcher approves an evidence-backed mapping. No historical tags are created by this documentation.

## Candidate chronology

| Version / candidate | First commit | Last relevant evidence | Date range (author dates; committer dates checked) | Architecture | Evidence | Confidence / status |
|---|---|---|---|---|---|---|
| V1 candidate: initial framework | `3be7fa731e39dc92038e65c856d6fbcb8ed2c272` | No documented V1 endpoint. Initial implementation only. | 2025-11-23; author and committer dates equal for cited initial commit | Regex heuristic; TF-IDF + LR helper; full mitigation with OR decision and noisy audit | Initial source and README; commit history | LOW / UNRESOLVED |
| V2 candidate: CharSVM detector variant | `15c940791db5a41b9b45d065679fc5d7bcd917f7` | `548a062ca336c9b4e6466b66c3e47b5349d293dd` for selection metadata; wider revision branch continues through 2026-09-24 | 2026-09-09–2026-09-24 for cited study branch; cited dates match for relevant commits | char_wb 3–5 TF-IDF + calibrated LinearSVC, threshold 0.48; explicitly called V2 detector variant in revision report | Selection records, model metadata, result files, `docs/overleaf_experiment_report/main.tex` | HIGH for detector variant naming; LOW for framework version / UNRESOLVED |
| V3 candidate: LR B3 revision | `abe9e757bbb7112a68e25bbef872e88d7ddbe96a` | `55407e7e998bb58a4cc3f8426e63dcd6ee77e761` is the revision report’s cited validated head; later branch history continues | 2026-09-09–2026-09-10 for this paper-linked report segment; author and committer dates match for cited commits | word unigram TF-IDF + LR, threshold 0.5; heuristic OR LR; B4 adds DP telemetry | Metadata, detection manifest/results, revision report | MEDIUM as revision baseline; UNRESOLVED as V3 |

These rows are candidates, not approved version assignments. “Last relevant evidence” means the last cited report boundary, not proof that implementation ended there. At baseline there were 126 reachable commits and two merge commits. The complete commit export is [versions/evidence/commit-history.tsv](versions/evidence/commit-history.tsv); the [merge list](versions/evidence/merge-commits.tsv) preserves parent order and both author/committer dates. The inventory of local, remote, and tag refs is [versions/evidence/ref-inventory.tsv](versions/evidence/ref-inventory.tsv). The repository history includes the merge of the revision branch into `research/jorge-2026-experimental-upgrade` and the later merge of the scientific artifact guard into `main`. `git rev-list --left-right --count origin/main...<branch>` reported 49 commits only on `origin/main` and 0 only on `origin/revision/bracis-reviewer-experiments`; for `origin/research/jorge-2026-experimental-upgrade`, it reported 29 only on `origin/main` and 0 only on the research branch. Both candidate branches are ancestors of `origin/main` at the audit baseline. These are ancestry counts, not version boundaries.

## Evidence-based distinctions

- Initial source (2025) uses an 80/20 train/test split with seed 42 in its LR helper. It does not establish a versioned, paper-matched release.
- Revision LR source trains on all 546 `prompt_injections_train` examples; threshold 0.5 is recorded, with no threshold-selection procedure in that training script. Detection results use separate fixed evaluation datasets.
- CharSVM model selection uses 5-fold training-only OOF predictions and an FPR-constrained threshold objective. Its OOF metrics are distinct from external results. The report labels this a V2 model variant, not a replacement framework release.
- The revision report describes LR B3 as the principal lightweight reference, but calls the work a revision. No source inspected equates that baseline to framework V3.
- For cited candidate commits, author and committer dates match. The full export retains both dates for every reachable commit. No release-boundary date was inferred from that match.

## Unresolved questions for researchers

1. Which paper/manuscript revision defines the framework labels V1, V2, and V3?
2. What immutable commit or snapshot is the authoritative V3 implementation, and what are its first/last boundary commits?
3. Does “V2” in the revision report refer only to the CharSVM detector variant?
4. Which exact dataset revisions, split definitions, threshold policy, Python/dependency environment, and metrics support each published table?
5. Which model artifacts and experiment outputs are authoritative and cleared for internal or external access?

Until answered, the per-version manifests remain `UNRESOLVED`; no tags should be created.
