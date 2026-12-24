---
this_file: PLAN.md
---

# Remaining work

## Launch, setup and consumers

Prioritize working launch, catalogue and script execution in App and Aidus. Check their current callers against the shipped Remopy API on MCP 2.x, 1.30.0 and 1.26.0. Preserve host compatibility, lazy imports and serialized calls. A timeout leaves a mutation's outcome unknown. Never replay the mutation.

For Issue 274, check the process, build, open documents and host lock before a macOS cold-start run with MCP disabled. Record setup completion, a catalogue response and a nonce returned by an installed `.flpy`. Build 9.1.9813 crashed in the bridge ([fontlab/fl#8657](https://github.com/fontlab/fl/issues/8657)); the crash was not seen in several hundred runs on 9.2.9835, but the cold start is still unrun.

Run App's native UI example in FontLab. Check the panel, dialog, Preview drawing, TypeRig composition, removal and preservation of the open font. Keep the example in App. [App example](https://github.com/fontlabcom/fontlab-fontlabapp/blob/main/examples/native_ui.py)

## Installer and Windows

Locate the outstanding independent integration-review and ordinary hook records for the shipped Issue 271 installer and Issue 256 CrossOver/Wine providers. Review any uncovered changes against the shipped source. For the installer, verify callers that the earlier graph check could not resolve.

Qualify the common installer on macOS and Windows with the intended provider, Script and Extension cohort. Check owner recovery and the held Aidus/Fly adoption separately. On Windows, verify standalone Python/uv bootstrap, wheel installation, embedded imports, Unicode-path setup and delayed MCP catalogue readiness. Exercise CrossOver and Wine separately and require a script receipt from each.

## Site and recovery

For Issue 233, verify the locked Fly wheel and its licence record, verify the remote stylesheets against the asset records and resolve the live manifest decision with the owner. Get an independent browser review of the [published site](https://code.fontlab.com/fontlab-remopy/) in light mode and check a code-only push.

Resolve the original archive's 149-file raw-mode discrepancy against the retained external recovery record. Preserve the frozen `MIGRATION.json` hashes and third-party terms. Inventory remaining branches and files and keep unique work before removing anything obsolete.

## Future compatibility

Retire `fontlab_remopy.mcp_bridge` at the next major release after 2.x (owner Q6=A). Audit saved-config guidance and consumers, update the import-removal test, migration notes and README, and regenerate the python-docs pages.

Keep Issue 123 paused. Issue 210 describes the future plugin split, Issue 211 tracks its follow-up checks and Issue 214 is the preparation catalogue. Use focused regressions across changed package boundaries, preserve the 80% changed-module coverage gate and obtain independent review before delivery.
