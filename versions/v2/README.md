# AETHON V2 candidate — unresolved

**Classification: UNRESOLVED as a framework version.** A September 2026 revision report calls the selected character-SVM detector “V2,” but that wording identifies a detector variant in the report. It does not establish an AETHON framework V2 release.

## Documented detector variant

The revision experiment selected character TF-IDF (`char_wb`, 3–5 grams, 5,000 features) plus calibrated LinearSVC. Selection used 5-fold training-only out-of-fold predictions and maximized F1 subject to FPR ≤ 0.10. The selected threshold was 0.48. The 546-row training set was `prompt_injections_train` (343 benign, 203 adversarial), with random state 42 in the estimator. The 2026 report distinguishes training-only OOF metrics from external evaluation and reports a substantial external FPR increase.

Evidence includes selection commit `a5d77f1b201af9cf7bd18f85ceda78b6ef08945f`, result/metadata commit `06852b7c120b27b11c26d302e45b5a14dba8d3af` / `548a062ca336c9b4e6466b66c3e47b5349d293dd`, and `docs/overleaf_experiment_report/main.tex`. The report explicitly presents the model as a variant, not a replacement for the LR baseline.

## Version boundaries and reproduction

No framework-level V2 start/end boundary, release tag, or paper mapping was identified. The detector study has its own commit sequence and artifacts; do not promote it to framework V2 without researcher confirmation. Its reported external evaluation pool is described in the report, while model-selection OOF metrics are a separate quantity.

Exact reproduction remains limited by the lack of a framework version mapping and fully pinned historical environment. Serialized models must remain untrusted and must not be deserialized during this documentation process.

## Open evidence

Researchers must confirm whether “V2” in the revision paper denotes only the CharSVM detector variant or a framework release, and provide any authoritative release boundary or paper supplement that establishes the mapping.

See [version history](../../VERSION_HISTORY.md), [quality assessment](../../docs/quality/ISO_9001_QUALITY_REPORT.md), and [historical commit export](../evidence/commit-history.tsv).
