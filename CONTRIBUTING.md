# Contributing to AETHON

# Contributing to AETHON

Start from the scientific branch required by your study and state the intended base branch in the pull request. Keep repository modernization and research dependencies visible when choosing a base.

Install Git LFS where required and use the maintained Python profiles documented in `docs/security/REPORT.md`. Historical environments remain isolated under the documented reproduction procedure. After activating the development environment, run the relevant checks:

```bash
python -m pre_commit install
python -m ruff check src scripts tests
python -m pytest -q
python scripts/repository_inventory.py verify
python scripts/verify_research_evidence.py --git-tree HEAD
```

Run experiments from the repository root with the documented environment. Historical inputs and outputs are immutable; new experiments use new run IDs and provenance. Detection metrics concern prompts; ASR concerns responses and requires eligible denominators, coverage, and objective-specific judgments. Report unavailable runs as NOT_RUN or BLOCKED. A dry run or mock does not establish real model performance.

## Before opening a change

Read the [version history](VERSION_HISTORY.md), [version-control procedure](docs/quality/VERSION_CONTROL_PROCEDURE.md), and [change control](docs/quality/CHANGE_CONTROL.md). Use focused branches and pull requests. Do not infer a historical version label from a branch name or model filename.

Before removing code, check imports, CLI use, dynamic registry entries, serialized module paths, research protocols, and external execution instructions. Record evidence and keep unresolved items intact.

## Pull request requirements

Include purpose, base and head commits, affected files and artifact classes, validation performed, known risks, and whether scientific outputs can change. Link experiment manifests and immutable data identifiers/checksums. For methodology, dataset, model, threshold, metric, or published-result changes, include a protocol-level rationale and request research-methods review.

Source changes require technical review. Research changes require research review; publication and external-sharing changes require explicit project-owner approval. Validation results must distinguish completed checks from unrun checks. Preserve historical commits and results; correct them by adding documented evidence rather than rewriting history.

Do not submit secrets, private local backups, unreviewed prompts/results, raw datasets, or serialized models unless the project owner has approved their inclusion and the relevant rights/security review is complete. Never deserialize an untrusted pickle/joblib file. Do not add a project license or apply a dataset/model license by assumption. Run `python scripts/repository_guard.py --staged` before committing when its documented environment is available.
