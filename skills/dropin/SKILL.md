---
name: dropin
description: >-
  Use when driving DevCentr's resident engine, hot-swapping plugins or binaries,
  or reading and writing session tasks.sdl files via `dropin`.
---

# dropin CLI

Drive `dropin` via its one-shot `--json` CLI commands instead of registering `dropin mcp` (deprecated for local shell harnesses).

## Commands

```powershell
# Inspect or update DevCentr session tasks.sdl atomically
dropin --session devcentr tasks path --json
dropin --session devcentr tasks read --json
dropin --session devcentr tasks write tasks.sdl --json

# Check engine status or call an opcode
dropin --session devcentr call ping --json
dropin --session devcentr call status --json

# Hot-swap a plugin DLL or hand off the engine binary
dropin --session devcentr plugin reload C:\path\to\plugin.dll --json
dropin --session devcentr handoff C:\path\to\new-dropin.exe --json
```
