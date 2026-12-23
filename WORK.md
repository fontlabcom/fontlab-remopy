---
this_file: WORK.md
---

## 2026-12-23 — Release 2.0.15 preparation

The CLI waits for FontLab's catalogue and reports underlying errors. Script
execution checks the file first. The operation gets its full client timeout
after the startup wait. Release notes and user guides reflect that behavior.

The branch includes offline regressions in `tests/test_readiness.py` for delayed
startup, missing files and timeout reporting. The prior record at `229fad8`
reports 257 passes each on MCP 2.3.0, 1.30.0 and 1.26.0, with one existing
deprecation warning per run. This pass checked CLI help on Python 3.11,
example syntax and local documentation links. Runtime suites were not rerun.

The site lock and checked-in Fly licence record now agree on 0.4.0.
Commit `d7deaa6` rebuilt the earlier site. The updated pages still need a strict
build, generated-output comparison and browser review. Live FontLab, Windows
and installer checks remain in [TODO.md](TODO.md).

Release 2.0.15 uses GitHub Trusted Publishing for PyPI through
`.github/workflows/release.yml`. The workflow run, GitHub release assets and
PyPI distributions still need verification.
