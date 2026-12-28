# Repository audit baseline

Captured before documentation edits and before adding this governance branch:

- Working checkout branch: `research/jorge-2026-experimental-upgrade`.
- HEAD: `544c363c19a08574d30e7e2c064a78ce1bdfb601`.
- Upstream: `origin/research/jorge-2026-experimental-upgrade`; reported ahead 0 / behind 0.
- Modified tracked files: `src/close_harness.py`; `tests/test_harness_closure.py`.
- Untracked files: `close_harness.validated.backup.py`; `test_harness_closure.validated.backup.py`; `validated_tpr_auroc_closure.patch`.
- Local refs, remote refs, and tag refs were enumerated. No tags were present.
- Before this branch was created, `git log --all` reached 126 commits and `git log --all --merges` found 2 merge commits.
- Current ref/commit/merge snapshots are in `ref-inventory.tsv`, `commit-history.tsv`, and `merge-commits.tsv`. The governance branch was created at `origin/main` (`9ed55709add0fc45f63847a0394315863faa0876`) in a separate worktree so the original dirty checkout remained untouched.

The inventory exports include the new governance branch ref because they are captured after its creation; the commit count remains 126 until the documentation commit is created. No prior commit or tag was altered.
