---
name: story-pr
description: Commit, push the story branch, and open the story PR against the resolved base branch. Callable as /sdlc:story-pr.
---

# /sdlc:story-pr

Commit, push the story branch, and open the story PR as a draft against the resolved base branch; marking it ready (`gh pr ready`) is what triggers CI.

> **Path Resolution**: Resolve all referenced plugin paths (`commands/...`, `skills/...`) relative to the plugin directory (two levels above this `SKILL.md`).
> **Tool Translation**: Use `run_command` for git push, `gh pr create --draft` and `gh pr ready`.

Read `commands/story-pr.md` (in the plugin directory) in full and follow its steps.
Pass through `$ARGUMENTS` (`[STORY-KEY] [--review] [--fix] [--plain]`).

