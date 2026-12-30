---
this_file: AGENTS.md
---

# fontlab-remopy: agent guide

Launch, script execution and authenticated MCP remote control of FontLab, plus a
standard-library Glyphs script (`glyphs/fontlab_remote.py`).

## Owner priority: functional progress first (2026-11-15)

Future agents must make large, swift advances in working functionality. Prioritize visible user problems and useful, coherent feature increments. This instruction sets the work order and supersedes older requirements to complete exhaustive testing or build test infrastructure before ordinary implementation.

Keep packages coherent and compatible. Check shared APIs, imports and lazy aliases, data formats, dependency direction, object ownership and lifetime, installers, launchers and examples. Update affected providers and consumers together; preserve existing supported behavior and avoid dependency cycles.

During implementation, use the smallest meaningful smoke checks and focused regression tests for the changed behavior and affected package boundaries. Detailed testing, exhaustive coverage, broad performance studies and full acceptance matrices can follow in a later testing pass. Do not let test harnesses, sandbox/supervisor design, repeated unchanged suites, evidence machinery or review paperwork become the main project. Build such infrastructure only when a concrete functional defect or necessary safety constraint requires it.

Record deferred checks and known limits plainly. Do not call untested native, installed or published behavior verified. Keep existing mandatory delivery hooks, preservation rules, licence/privacy obligations, repository exclusions and explicit native/publication holds intact. When one action is held, continue other authorized functional work instead of expanding unrelated infrastructure.

Choose the next substantial useful feature or shared fix and carry its affected providers and consumers together. Timebox supporting investigation; once focused checks establish a usable increment, continue functionality work. Queue detailed testing for a later pass with its concrete remaining checks instead of letting test infrastructure displace product delivery.

## Layout

`src/fontlab_remopy/` holds the clients, actions, CLI, discovery and setup;
platform providers are in `platforms/`, MCP SDK differences in `mcp/compat.py`.
`examples/` and `glyphs/` hold consumers, `tests/` and `tests_docs/` the checks.
App owns `examples/native_ui.py`.

## Commands

- `uv sync --extra test`, then `./test.sh` (locked SDK). Also run
  `uv run --extra test --with "mcp==1.30.0" python -m pytest -q` and the same with
  `mcp==1.26.0`. Run all three before claiming SDK compatibility. Build: `uv build`.
- Host-side environments use arm64 Python 3.11
  (`cpython-3.11-macos-aarch64-none`; check with `lipo -archs`). An x86_64 3.11
  needs `cryptography<47` and cannot be loaded by arm64 FontLab.
- Docs: separate Python 3.13 environment, uv 0.13.7 and the hash-locked
  `src_docs/requirements.txt`; `sh src_docs/build.sh`, then
  `python -m unittest discover -s tests_docs -v`. Never edit `docs/` by hand.
  Do not change runtime dependencies, startup or recovery pins for a site build.
  [Site](https://code.fontlab.com/fontlab-remopy/).

## Rules

- No AI libraries or agent prompts here; those belong to Aidus. Dependencies stay
  `mcp>=1.26,<3` and `anyio>=4.12,<5`.
- Run on both MCP SDK lines; version differences live only in `mcp/compat.py`.
  CLI `tools`/`call` output uses the MCP wire format (camelCase) on both.
- `glyphs/fontlab_remote.py` stays standard-library only and runs on Glyphs'
  Python (README claims 3.8+; tested on 3.9 and 3.13). Every read there has a
  deadline.
- A timeout leaves the result of a change unknown. Never retry automatically, and
  never replay an operation after a decoding failure. Calls are serialized; after a
  timeout or cancellation the context refuses new calls until it is reopened.
- Never clear native Output. `Remopy.output()` reads the MCP log and
  `Fontlabapp.output()` the native panel.
- Source and documentation are Apache-2.0; keep NOTICE and third-party terms.
  `MIGRATION.json` records historical recovery digests: keep its hashes unchanged,
  and do not recreate or relicense that archive.
- Do not move or re-create `v0.2.*` tags. When App or Aidus callers migrate, do not
  remove supported-host or SDK compatibility that they use.

## FontLab traps

- `run_python` stops after 5 seconds; limits are 32768 bytes of code and 65536
  bytes of output. A client timeout does not stop the host: a runaway loop pins
  FontLab's main thread. Anything that can reach user or corpus code needs its own
  in-FontLab deadline; clients leave with `os._exit` when the host is busy.
- Code started on the event loop (`QTimer.singleShot`, deferred exec) outlives the
  call. Use this for long work and write the result to a file. Do not open modal
  dialogs from remote scripts.
- Build 9.1.9813 crashed in the MCP bridge
  ([fl#8657](https://github.com/fontlab/fl/issues/8657)). The crash was not seen in
  several hundred runs on 9.2.9835.
- Never call `PyThreadState_SetAsyncExc(thread_id, NULL)`: it sets the eval-breaker
  for good and hangs the next traced call.
- Never `close_font` while FontLab shows that package's "Save Changes?" dialog.
  Close copies you own with `close_font(font_id=..., save=False)` in `finally`.
- After a crash a Crash Report dialog keeps MCP down until it is dismissed; after a
  kill with open documents FontLab blocks on "Restore Autosaved Fonts". Neither is
  visible to System Events on a locked screen. Remove only agent-owned autosave
  files.
- Changing even owned in-memory packages in a user's running FontLab has crashed
  it through queued notifications (for example on Preferences Apply). Prefer a
  document-free session for mutation tests; where you work in the open font (see
  below), save first. Offline tests and SDK fixture servers are not native proof.
- `@fl.python` bodies and App's `examples/native_ui.py`: PythonQt instances reject
  new attributes; `bytes(QByteArray)` raises (use `.data()`); disconnect every
  signal before `deleteLater()`; never `disconnect` a receiver that holds both a
  native-slot and a bound-method handler (segfault).

## Safety and scope

Read the workspace `AGENTS.md` and `DECISIONS.md` (above this repository) first;
this file adds the repository's own guidance.

- FontRig and TypeRig-Icons are excluded: never read, search, run Git in or
  write to them. TypeRig may be read as a reference; never write to it, and never
  copy its code here without its licence.
- Preserve owner checkouts, branches, indexes, tags, licences, sealed reports,
  archives, recovery data and private data. Never edit, `reset`, `clean`, `stash`,
  pull, rebase or switch an owner's or another agent's checkout. Read Git there
  with `GIT_OPTIONAL_LOCKS=0` and `--no-optional-locks`.
- Do not run a formatter over the repository: some files (such as `install.vfpy`
  and generated data) are pinned by their hash.
- Do not add credentials, private configuration or machine
  paths to the repository.
- Commit, push and tag only when the owner's task asks for it. Never force-push,
  rewrite history or use `--no-verify`.
- The canonical checkout is linked into the owner's FontLab, so a merge there is
  live at the next FontLab start. Work in an isolated clone or worktree. Into the
  FontLab user folder install only released, gated packages, and record the
  previous distribution first so that it can be restored.
- Paused by the owner: Issue 123. Do not restart it. Reconcile the Issue 207
  candidate with later source before promoting it.
- Report FontLab, FontGate, pyfontgate and Proteus defects only as detailed
  issues in [fontlab/fl](https://github.com/fontlab/fl/issues), with suggested code
  changes in the issue. Do not open pull requests there. Never edit the local C++
  source snapshot.

## Live font testing in FontLab (owner instruction, 2026-11-10)

Test, verify and edit in the font that is open in FontLab 9. Don't hold back
because the owner might be working on it. Just work in it. If no font is open,
open a VFJ from `~/Desktop` first (File > Open, or `fontlab.flPackage(path)`
and `flWorkspace.instance().addPackage`). Those VFJs are for agents. Add glyphs,
kerning pairs, elements, contours, masters or anything else the test needs,
and save the files when that helps. This replaces older rules that required an
empty FontLab session or forbade editing open fonts. The serialized
native lock still applies: one native run at a time. Don't quit or restart
FontLab, and don't close fonts from Python, because that has crashed the host.

Never change FontLab preferences, Output folders or global update queues, and do
not clear the Output panel.

## Delivery

Read [PLAN.md](PLAN.md), [TODO.md](TODO.md) and [WORK.md](WORK.md) before work.
Make the smallest complete change for one named task. Find all callers, tests,
fixtures, exports and documentation first. Use graph impact analysis before you
edit a symbol and graph change analysis before you commit; confirm stale or
unknown results against the source. Keep the unchanged 80% coverage gate for each
complete changed production module, and get an independent review before a
milestone commit.

After each round of important changes, integrate it into `main`: fetch
`origin/main`, build on top of it in an isolated branch or worktree, keep both our
work and teammates' work, never discard upstream commits, stage only the reviewed
change, run the checks on the merged result, push, and verify
the remote head and the CI run. A local tracking ref is not proof of delivery.

The workspace `pre-push` hook runs `bash .metaswarm/quality.sh coverage REPO_DIR NAME`
(it sits in the folder that holds the repositories). It refuses uncommitted
changes, looks for new lint errors and runs the tests against the neighbouring
repositories. Keep this and every installed hook active.

Release with `./release.py`: `uvx gitnextver` commits and tags, `./build.py` builds the
tag, then the branch and the tag are pushed together. Every pushed `vX.Y.Z` tag starts
`release.yml`, which makes the GitHub release and publishes to PyPI by trusted publishing.
No PyPI token is needed. `./publish.py` does the same and waits for PyPI; it also repeats a
failed release. The tag is made before the push, so run the gate by hand first. Release
FontLab App before a package that needs a newer App.

Then move verified items from TODO to [CHANGELOG.md](CHANGELOG.md), update PLAN and
continue with the next TODO item until the list is clear; owner pauses stay in force.

Record verified work in [CHANGELOG.md](CHANGELOG.md). [TODO.md](TODO.md) is a
flat list of open checks; [PLAN.md](PLAN.md) holds the larger remaining work.
Keep unrun native and artifact checks open. Before you remove a branch or file,
prove it is integrated, keep unique work recoverable and check for attached
worktrees. `install.vfpy` is shared: keep it byte-identical in every installer
repository.

For delegated work use one writer per worktree and a separate read-only reviewer
(`superpowers:subagent-driven-development`); `codex-delegate` suits bounded tasks.
Delegates never commit, push or tag.

## Isolated successors

Overrides generic bootstrap/MCP.

For graph work in an isolated successor, use the qualified installed CLI or backend with both `GITNEXUS_HOME` and `GITNEXUS_STORAGE_PATH` set to separate task-owned locations before the first invocation, including index discovery and analysis. A private storage path alone can still register the successor in global control files. During ordinary analysis, do not fall back to global MCP defaults, global `list-repos` or global setup/bootstrap, and do not make unreviewed global registry edits. Retain exact command/selected environment and before/after owned metadata; record expected task-owned `.git/info/exclude` additions and preserve unrelated state. If discovery or indexing escapes the owned scope, preserve evidence and obtain independent bounded control-file review before integration. Any necessary recovery must be separately reviewed, use fresh guarded current bytes and reviewed writer coordination, and change only the proven task-owned entry while preserving all other current records and bytes; never restore an old whole global registry.
