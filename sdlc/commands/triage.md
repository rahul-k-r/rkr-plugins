---
description: "Triage deferred discovered work from finished story and batch runs — on your schedule, across any number of runs: dedupe, check it's still real, find existing tickets, and file, comment or drop per your choice."
argument-hint: "[<KEY>...] [--batch <BATCH-ID>...] [--all] [--plain] [<focus>]"
---

# /sdlc:triage

story-run and batch-run no longer stop to ask about discovered work (latent bugs, missing coverage, follow-ups a run noticed but didn't own). Each story marks its undecided items `resolution: "deferred"` in its own `docs/stories/<KEY>/story-state.json` at hand-off. This command is where they get decided — in the same chat right after a batch, or days later after several batches, in any chat.

## Usage

```
/sdlc:triage                                  # every deferred item in the repo
/sdlc:triage --batch batch-20261204-1530-id-401
/sdlc:triage ID-398 ID-401
/sdlc:triage --all                            # also the backlog runs left undecided before deferral existed
/sdlc:triage only frontend items              # free-text focus, combinable with the above
```

- **Scope** (combinable; default = every story in the repo): `<KEY>...` limits to those stories; `--batch <ID>...` to members of those batches (`docs/stories/_batch/<ID>/batch-state.json` `keys`, or a story's own `batch.id`).
- **Which items:** those with `resolution: "deferred"`. `--all` adds items with `resolution: null` from stories in a terminal phase — runs from before deferral existed.
- **Whose items:** never a story some run still owns, because its orchestrator writes the same state file: skip a story in a non-terminal phase, one at `PR_OPENED` with `bypass: true` (its tail is still running), and any member of a batch whose `batch-state.json` phase isn't `DONE`. Terminal = `CLOSED`, `MERGED`, `PUBLISHED`, `READY_FOR_PR`, or `PR_OPENED` without bypass. **Exception:** a `PAUSED` story named explicitly by key is included — naming it is the developer saying the run is abandoned or can wait; its undecided (`null`) items are included too.
- **Focus:** any free text left after the flags narrows the set by meaning (an area, a severity, a theme). Say in the first prompt what it matched and how many it excluded.
- `--plain` — narrate per `internal/plain-language/STANDARD.md`.

## Steps

0. **Preflight.** Resolve the tracker and write-mode per `internal/tracker-adapter/SKILL.md` (tracker reads and writes go through it). Read the repo's `CLAUDE.md` for ticket rules — which project new tickets go in, how acceptance criteria must be written and reviewed, link conventions — and follow them for every ticket drafted below. A story whose own `write_mode` was `incognito` keeps it: its items can only become local backlog entries in its `provenance.md`, never tracker writes.

1. **Recover interrupted writes first.** Any in-scope item at `resolution: "creating"` or `"commenting"` was mid-write when a previous triage stopped. Search the tracker for its ref (below); found → record the real resolution, not found → set it back to `deferred`. Never re-create blind.

2. **Collect** — delegate to a `haiku` subagent so this session stays small: read every in-scope `story-state.json` and return one compact JSON list, one entry per item: `{ref: "<KEY>#<index in discovered_work>", story, write_mode, description, evidence, source, recommendation}`. Nothing else from the state files enters this session.

3. **Dedupe, then build the worklist.** Merge items that describe the same problem — often several stories in a batch notice the same gap — into one entry carrying every `ref`; this is judgment, done here, before any per-item cost is spent. Order entries (focus matches first, then by source story). Persist the worklist to `docs/stories/_triage/<UTC yyyymmdd-HHMM>.json` (entries, their refs, and which page is next) so a later session continues instead of redoing steps 2–3; a rerun with the same scope reuses the newest worklist whose refs are still undecided.

4. **One page at a time, about 10 entries.** For the page only, in parallel `haiku` subagents:
   - **Still real?** Check the entry's `evidence` against the current base branch: is the cited code still there and as described? Return `CURRENT`, `FIXED` or `GONE` — `FIXED`/`GONE` only with the commit SHA (or file:line) that shows it; without one the status is `UNCLEAR`.
   - **Existing home?** Search the tracker for a ticket that already covers it — symptom, file or package, key terms, and the source stories' linked tickets. Skip for incognito stories and `tracker: none`.

5. **Present the page.** Each entry: one-line summary, source stories, evidence, the still-real status (with its SHA), the existing ticket found, and a recommendation with its reason:
   - **New ticket** — nothing covers it: a draft summary and acceptance criteria, written to the repo's ticket rules (review the AC before showing them, as the repo's `CLAUDE.md` requires).
   - **Comment on `<KEY>`** — an existing ticket is its home; the comment text.
   - **Drop** — `FIXED`/`GONE` (cite the SHA), out of date, or not worth tracking; say which.
   Answers can be per item or by named groups ("1–4 as recommended, drop 7, 9 as a new ticket under ID-350"). **A ticket is created or a comment posted only for an item the developer chose by number or by an instruction that names it** — "accept all on this page" counts for exactly the items on that page. Silence or "continue" decides nothing.

6. **Apply each decision**, one entry at a time:
   - Tracker write: first set `resolution: "creating"` (or `"commenting"`) on every source item and persist; then create the ticket, linked to its source stories, or post the comment — with a final line `sdlc-ref: <ref>, <ref>…` so step 1 can find it; then set the real resolution.
   - Drop: set `"dropped: <reason>"` directly. Incognito story: append the entry to its `provenance.md`, then set the resolution.
   - Resolutions: `"created:<KEY>"`, `"commented:<KEY>"`, `"dropped: <reason>"`, or `"merged-into:<ref>"` on each duplicate of a deduped entry, each with `triaged_at`. Change nothing else in those state files — the story's `handoff.md` re-renders and stops listing the item.
   Update the worklist's next page, then present it (step 4) until the developer stops or the list ends.

7. **Report**: counts created / commented / dropped / left undecided, the new ticket keys, and the command to continue (decided items never reappear).

## Rules

- Never transitions tickets, edits code, or touches a story some run still owns.
- The cost lives in subagents, per page: haiku for collection, staleness checks and searches; this session only dedupes, drafts and records decisions. A 400-item backlog costs one collection pass plus whatever pages the developer actually reviews.
- A deferred item judged a real defect in shipped code becomes a ticket, not a reopened story.
- `docs/stories/_triage/` is untracked working state, like the rest of `docs/stories/`.
