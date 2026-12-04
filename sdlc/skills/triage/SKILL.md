---
name: triage
description: Triage deferred discovered work from finished story and batch runs — dedupe, check it's still real, find existing tickets, then file, comment or drop per your choice. Callable as /sdlc:triage.
---

# /sdlc:triage

Triage the discovered work that story-run and batch-run deferred, across any number of finished runs.

> **Path Resolution**: Resolve all referenced plugin paths (`commands/...`, `skills/...`, `docs/...`) relative to the plugin directory (two levels above this `SKILL.md`).
> **Tool Translation**: Use `run_command` for git checks, `view_file` for inspecting local artifacts, and `call_mcp_tool` for tracker operations.

Read `commands/triage.md` (in the plugin directory) in full and follow its steps.
Pass through `$ARGUMENTS` (such as `[<KEY>...] [--batch <BATCH-ID>...] [--all] [--plain] [<focus>]`).
