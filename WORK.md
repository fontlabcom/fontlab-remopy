---
this_file: WORK.md
---

## 2026-11-24 — Publishing and open work

Remopy publishes the tagged wheel and sdist through `release.yml`.
PyPI's 2.0.13 wheel provenance names `fontlabcom/fontlab-remopy`, workflow
`release.yml` and environment `pypi`. All four jobs in release run
44429937102 passed. The workflow passed `actionlint`, and the three local
build and release scripts passed `bash -n`.

Both PyPI 2.0.13 downloads matched their published SHA-256 digests. The
CrossOver and Wine modules match this checkout in both distributions.
The sdist also contains the current Instamix 1.0.18 installer byte-for-byte.

At `229fad8`, all 257 runtime tests passed on each of MCP 2.3.0, 1.30.0
and 1.26.0. Each run reported the existing `mcp_bridge` deprecation warning.

The docs requirements pin fly-january 0.2.1. Its published wheel differs from
the recorded hashes for `fly.css` and `fly-tokens.css`. The licence record
still names 0.1.1. The last strict build stopped at the asset check, and 12
of 37 docs tests failed. The manifest decision and site checks remain in
[TODO.md](TODO.md).
