---
this_file: src_docs/md/installation.md
---

# Installation

Install Remopy in Python 3.11 or newer to control FontLab 9.1 or later from the command line or Python. On Apple silicon, FontLab uses arm64 Python 3.11. An x86_64 interpreter cannot be loaded into that host. External clients and the website build use separate environments.

From a checkout of the [public repository](https://github.com/fontlabcom/fontlab-remopy), install into an external Python environment:

```sh
uv venv --python 3.11
uv pip install --python .venv/bin/python .
```

The runtime dependencies are `mcp>=1.26,<3` and `anyio>=4.12,<5`. Native
application launch and file submission support macOS and Windows. On Windows
the default application is `%ProgramFiles%\Fontlab\FontLab 9\FontLab 9.exe`.
Python callers may pass the full executable path as `app`. See
[command-line setup and bridge discovery](api-and-glyphs-cli.md).

For Glyphs 3/4, use the separate [standard-library script](api-and-glyphs-cli.md#remote-control-fontlab-from-glyphs): its Python needs no Remopy installation. Python 3.8+ is the stated minimum; retained runs used Python 3.9 and 3.13. Configure Glyphs' Python framework before using its Scripts menu.

Inside FontLab, `enable_mcp()` updates only `mcp.enabled` and notifies the host. The external `setup_mcp()` also enables Hide warning dialogs. The in-app helper does not save all preferences or clear logs. Owner-managed installation, native preference changes and running a script require their own acceptance. This documentation build performs none of them.
