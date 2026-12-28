# AETHON V1 candidate — unresolved

**Classification: UNRESOLVED.** The repository establishes an early AETHON implementation, but no record inspected calls it “V1.” This page records the candidate without assigning a framework version.

## Historical evidence

- Earliest inspected implementation: `3be7fa731e39dc92038e65c856d6fbcb8ed2c272` (2025-11-23).
- Initial source comprises the heuristic scanner, TF-IDF/LR training helper, and full mitigation/audit pipeline.
- The early LR helper uses an 80/20 `train_test_split` with seed 42, fits TF-IDF + Logistic Regression, and reports holdout accuracy. The early README mentions TF-IDF + LR / SBERT + LR as ML options, but the source at the initial commit implements TF-IDF + LR.
- The initial heuristic uses eight literal regular-expression patterns. The full pipeline ORs the heuristic and ML prediction and adds Laplace-noised audit counts.

## Candidate period and boundaries

The initial implementation is evidenced at the initial commit. No documented last commit for an alleged V1, version transition record, or versioned release tag was found. Do not infer a final boundary from later branch history.

## Artifacts and reproduction

Historical source should be inspected at the immutable commit above. Current source files are not substitutes for those historical revisions. Initial docs describe `train`, `val`, and `test` data and experiment seeds, but the initial Git tree does not provide a complete, verified dataset/split/metric package for a V1 release. Exact reproduction is therefore not established.

## Limitations and open evidence

- No V1 release identifier, approved boundary, or tag.
- No complete paper-linked experiment manifest or immutable model artifact established for this candidate.
- The associated README refers to an ICAIC 2025 submission; no evidence here maps the paper’s version label to this commit.
- Researchers must confirm whether this snapshot is the intended V1 and identify its final boundary and authoritative experiment records.

See [version history](../../VERSION_HISTORY.md), [quality assessment](../../docs/quality/ISO_9001_QUALITY_REPORT.md), and [historical commit export](../evidence/commit-history.tsv).
