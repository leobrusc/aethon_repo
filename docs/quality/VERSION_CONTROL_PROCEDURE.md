# Version control procedure

## Purpose and authority

Use Git as the authoritative record of source changes. Keep historical commits immutable. A maintainer may create a release tag only after the project owner and designated research approver confirm the version label, boundary commit, reproducibility evidence, and sharing permissions. This procedure does not itself approve V1, V2, or V3.

## Branches

- Use `feature/<short-name>` for product or research implementation.
- Use `fix/<short-name>` for corrective work.
- Use `docs/<short-name>` for documentation-only changes.
- Use `research/<study-or-protocol>` for study work.
- Use `governance/<control-or-audit>` for governance documentation.
- Branch from the intended target branch and state that base in the PR.
- Do not rewrite shared or historical branch commits. Do not force-push shared branches.

## Commits

Use an imperative, scoped subject: `type(scope): summary`, for example `docs(versions): record unresolved V3 provenance`. Recommended types: `feat`, `fix`, `docs`, `test`, `build`, `refactor`, `research`, `security`, and `chore`. Keep commits reviewable and do not bundle unrelated scientific changes.

## Pull requests and review

Every PR should state purpose, changed paths, base/head SHAs, risk, validation performed, and whether scientific outputs can change. Require a technical review for source/build changes; require a research-methods reviewer for data, training, threshold, or evaluation changes; require project-owner/IP review for release, dataset, model, and external-sharing decisions. A PR that affects published claims must link to experiment evidence and disclose limitations. Draft status is appropriate while evidence or approval is pending.

## Version numbering and tags

Use semantic version numbers for future approved software releases only after the project adopts a compatibility policy. Historical V1/V2/V3 labels are provisional until researchers approve the mapping. A tag must be annotated, immutable by policy, point to the approved full commit SHA, and include a release note and manifest. Never create a historical tag to make an uncertain reconstruction appear authoritative.

## Historical preservation

Use `versions/v1`, `versions/v2`, and `versions/v3` for evidence summaries and manifests, not copies of historical source. Record candidate SHAs, author and committer dates, source paths as they existed at that commit, and unresolved discrepancies. Preserve source through Git history. Keep raw datasets and serialized models out of release bundles unless explicitly cleared.

## Change and release approval

Change approvals for code, model, data, protocol, thresholds, and results follow [CHANGE_CONTROL.md](CHANGE_CONTROL.md). Before release, validate manifest references, hashes, links, dependencies, tests, licensing, security, and publication claims. Release approval must be recorded in a PR/release record. No process in this document implies ISO certification.
