---
this_file: TODO.md
---

- [ ] Test App and Aidus launch, tool discovery and commands on MCP 2.x, 1.30.0 and 1.26.0.
- [ ] Check the host and lock, then start FontLab cold on macOS with MCP off. Verify setup, tool discovery and a unique reply from an installed script. The 9.1.9813 bridge crash ([fontlab/fl#8657](https://github.com/fontlab/fl/issues/8657)) was not seen on 9.2.9835.
- [ ] Run App’s native UI example. Check the panel, dialog, Preview drawing, TypeRig widget, cleanup and open font.
- [ ] Find independent integration reviews and normal hook records for the shared installer and CrossOver/Wine providers. Review uncovered changes and installer callers missed by graph analysis.
- [ ] Test installation and recovery on macOS and Windows. Check Aidus and Fly when approved.
- [ ] On Windows, test Python and uv setup, wheel installation, embedded imports, Unicode paths and delayed MCP startup.
- [ ] Verify launch and script execution in CrossOver and Wine with a receipt from each. Never repeat an uncertain submission.
- [ ] Verify the Fly wheel and remote stylesheet and licence records. Resolve the live manifest decision with the owner.
- [ ] Get an independent browser review of the [published site](https://code.fontlab.com/fontlab-remopy/) in light mode.
- [ ] Verify the docs workflow on a code-only push.
- [ ] Check the failed 149-file raw-mode archive comparison against the external recovery record.
- [ ] After verified integration, inventory obsolete branches and files. Preserve unique work before removing anything.
- [ ] For 3.0, audit callers, remove `fontlab_remopy.mcp_bridge`, test the missing import and update migration notes and python-docs.
