---
this_file: TODO.md
---

- [ ] Test App and Aidus launch, tool discovery and commands on MCP 2.x, 1.30.0 and 1.26.0.
- [ ] Check the host and lock, then start FontLab cold on macOS with MCP off. Verify setup, tool discovery and a unique reply from an installed script. See [fontlab/fl#8657](https://github.com/fontlab/fl/issues/8657).
- [ ] Run App’s native UI example. Check the panel, dialog, Preview drawing, TypeRig widget, cleanup and open font.
- [ ] Find independent integration reviews and normal hook records for the shared installer and CrossOver/Wine providers. Review uncovered changes and installer callers missed by graph analysis.
- [ ] Test installation and recovery on macOS and Windows. Check Aidus and Fly when approved.
- [ ] On Windows, test Python and uv setup, wheel installation, embedded imports, Unicode paths and delayed MCP startup.
- [ ] Verify launch and script execution in CrossOver and Wine with a receipt from each. Never repeat an uncertain submission.
- [ ] Verify the Fly wheel and remote stylesheet and licence records. Resolve the live manifest decision with the owner.
- [ ] Run the strict site build and docs tests. Compare generated files byte for byte and get an independent browser review.
- [ ] Verify the docs workflow for changed pages and code-only changes. Check light mode on the [published site](https://code.fontlab.com/fontlab-remopy/).
- [ ] Verify the 2.0.15 release workflow run, GitHub release assets and PyPI distributions.
- [ ] Check the failed 149-file raw-mode archive comparison against the external recovery record.
- [ ] After verified integration, inventory obsolete branches and files. Preserve unique work before removing anything.
- [ ] For 3.0, audit callers, remove `fontlab_remopy.mcp_bridge`, test the missing import and update migration notes and python-docs.
