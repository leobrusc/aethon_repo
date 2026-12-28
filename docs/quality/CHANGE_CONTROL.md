# Change control for scientific and software artifacts

## Controlled change record

For each material change, record the request/reason, owner, affected paths and artifact IDs, prior and proposed state, risk, review/approval, validation evidence, and resulting commit SHA. Keep the record in the PR and link durable experiment evidence. Never overwrite historical results; produce a new, identified run and explain supersession.

## Change classes and approval

| Item | Required record | Review / approval |
|---|---|---|
| Source code | Diff, rationale, tests, compatibility and security impact | Maintainer/technical reviewer; research reviewer if behavior or claims can change |
| Model architecture | Exact feature pipeline, estimator, parameters, calibration, serialization format | Technical reviewer and research-methods approver |
| Dataset version or labels | Source/version, license, checksum, transformations, label provenance, split and overlap checks | Data steward or project owner plus research-methods approver |
| Training parameters | Full config, seed, environment, training IDs/checksum, run output | Research-methods approver; technical review for implementation |
| Evaluation methodology | Protocol, cohorts, metrics, aggregation, exclusions, threshold policy, deviations | Research-methods approver before confirmatory use |
| Thresholds | Selection data, objective/constraints, folds, frozen value, external evaluation separation | Research-methods approver; no test-set tuning without explicit protocol amendment |
| Model artifacts | Source commit, training manifest, artifact hash, storage/access classification, format risk | Technical/security reviewer and project owner for access/release |
| Published results | Reproducible run ID, exact code/data/config, statistical method, tables, limitations | Research approver and publication owner |

## Scientific result changes

Any change that could alter predictions, labels, cohort membership, metrics, uncertainty, or paper wording requires a new run or a documented deterministic derivation, complete provenance, and review. Retain prior output and identify whether a new result corrects, supersedes, or supplements it. Do not use evaluation data to choose configurations unless the protocol explicitly defines that use.

## Data and artifact restrictions

Do not commit credentials, private local backups, or unreviewed outputs. Do not redistribute data or serialized models without source-specific rights and project-owner approval. Treat pickle/joblib as executable-risk formats; do not deserialize untrusted artifacts. Hash opaque artifacts without loading when provenance checks are needed.

## Emergency corrections

For an urgent integrity or security correction, preserve the original evidence, record the reason and scope, and perform retrospective review as soon as practical. Do not rewrite historical commits or tags. Document affected releases/runs and corrective action.
