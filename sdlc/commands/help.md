---
description: "Show the sdlc catalog: every command with purpose and usage, the story-run agents, the push gate hook, and setup requirements."
argument-hint: "[name-or-keyword | setup | agents | help]"
---

# /sdlc:help

List this plugin's commands, agents, and machinery with their purpose and usage, so nobody has to memorize them. Read-only: it prints the catalog and never runs another command.

Arguments arrive as `$ARGUMENTS`:

- **No argument** — print the full grouped catalog below.
- **A command name** (e.g. `story-pr`) — print just that entry, expanded: purpose, usage, flags, and when to reach for it (read its file for the detail).
- **A keyword** (e.g. `pr`, `tracker`, `design`) — print the entries whose name or purpose matches.
- **`setup`** — print only the Setup requirements section.
- **`agents`** — print only the story-run agent roster.
- **`help`** — print only these argument forms; don't render the catalog.

## Steps

1. If the argument is `setup`, `agents`, or `help`, print only that section and stop.
2. Emit the catalog below, filtered by the argument if one was given.
3. **Stay current:** glob this plugin's `commands/*.md` and `agents/*.md`. Any file not in the catalog below — read its H1 and opening paragraph and append it under "Other" so new commands are never hidden; omit catalogued entries whose file is gone. The files are the source of truth.
4. End with the offer line; render the Modes & flags table only if asked (or when a single command was requested).

## Catalog

**Engineer-level voice by default:** the commands that explain, deliberate, or gate — `story-run`, `design-run`, `review-run`, `review-fix`, `plan-the-design`, `design-review`, `story-start`, `story-pr`, `story-check`, `sprint-pr`, `close-story` — accept `--plain`. With it, their chat-facing explanations follow the plain-language standard (`internal/plain-language/STANDARD.md`) so less technical users can drive the workflow; without it they keep the engineer-level voice. Artifacts (commits, PRs, tracker comments, design notes) are identical in both modes. The mechanical commands (`adr`, `build-check`, `commit`, `help`, `init`, `show-stats`) don't take the flag — standalone they keep their normal voice, and inside a run they inherit the run's mode.

### Design — decide before you build

| Command | Use it to | Usage |
|---------|-----------|-------|
| **/sdlc:init** | Bootstrap a repo for this workflow: `docs/design-notes/`, `docs/adr/`, template, process pointer, and `.sdlc/config.json` (tracker + branch model + effort + local docs + panel lenses). Idempotent. | `/sdlc:init` |
| **/sdlc:plan-the-design** | Deliberate a story's design interactively (the developer reasons, the note records) and write `docs/design-notes/<KEY>.md`. | `/sdlc:plan-the-design <KEY>` |
| **/sdlc:design-review** | Critique and deepen an existing design note against the Q1–Q7 protocol — reviews, never modifies. | `/sdlc:design-review <KEY>` |
| **/sdlc:adr** | Scaffold an Architecture Decision Record when a decision crosses the ADR threshold (smaller locked choices → `DECISIONS.md`). | `/sdlc:adr [title]` |
| **/sdlc:design-run** | Design a story autonomously: designer frames the issues, a lens panel (two lenses by default) deliberates the ADR-threshold ones, architect adversarially reviews within a counted revision budget, one human gate on the finished note. Interactive `plan-the-design` notes always win. | `/sdlc:design-run <KEY> [--worktree <path> \| --no-worktree] [--effort <tier>] [--turbo]` |

### Story lifecycle — pick up, build, ship, close (roughly in order)

| Command | Use it to | Usage |
|---------|-----------|-------|
| **/sdlc:story-start** | Pick up a story: design-note gate, full AC read, branch cut from the sprint branch (or `main`, under `branchModel: direct`), issue → In Progress. | `/sdlc:story-start <KEY> [--worktree <path> \| --no-worktree]` |
| **/sdlc:commit** | Create atomic, convention-following commits. Local only — never pushes. | `/sdlc:commit [KEY] [message]` |
| **/sdlc:build-check** | Run the repo's full local quality gate with real PASS/FAIL per step. | `/sdlc:build-check` |
| **/sdlc:story-pr** | Push the branch and open the story PR against the base branch — the step that triggers CI. | `/sdlc:story-pr [KEY] [--review] [--fix]` |
| **/sdlc:story-check** | Verify a story against the Definition of Done — PASS/GAP checklist + verdict. Auto-detects reviewer mode on a teammate's PR. | `/sdlc:story-check [KEY]` |
| **/sdlc:close-story** | Close a verified story: confirm merged + CI green, post the completion record, transition to Done, report unblocked tickets. | `/sdlc:close-story <KEY>` |

### Autonomous — multi-agent runs

| Command | Use it to | Usage |
|---------|-----------|-------|
| **/sdlc:story-run** | Run the whole story autonomously: design (via the design-run procedure, only if no note exists), setup with assignment guard, plan, batch-by-batch implement/review/validate, story-level final review, push + PR (discovered work is deferred to `/sdlc:triage`) — escalating to you only where judgment is genuinely yours. Pausable at any point (checkpoints resume in any chat). Stops at the open PR by default; with `--bypass`, continues through auto-review (auto-fixing mechanically fixable findings via `review-fix`; `--review` alongside `--bypass` also runs `/code-review`), merge, and close on a clean run. With `--incognito` (or whenever no tracker is configured), tracker writes redirect to a local provenance file and the run stops before pushing — you push and open the PR yourself when ready; incompatible with `--bypass`. | `/sdlc:story-run <KEY> [flags]` |
| **/sdlc:batch-run** | Run several stories as one batch: read every ticket, sequence by real dependencies (backend-before-frontend contracts, a lead ticket that sets the template for a family of similar ones, file overlap), run independent stories in parallel worktrees as `story-run` subagents (`--parallel N`, default 2, a ceiling the orchestrator may undershoot), reuse a worktree once its predecessor has landed. No stacked PRs: a dependent waits for its predecessor's merge. Test/build steps are serialized by a batch-wide lock. Stories are segmented and never wait inside a subagent (5-minute cache) — the orchestrator waits and respawns. Escalations are relayed to you in one coalesced prompt. All `story-run` flags pass through; `--comment` pre-authorizes cross-ticket comments on the batch's tickets at the end (comments only, batch members only). Rollup in `docs/stories/_batch/<ID>/batch-handoff.md`. | `/sdlc:batch-run <KEY>... [--parallel N] [--comment] [story-run flags]` |
| **/sdlc:review-run** | Review many PRs in parallel (DoD + correctness + design conformance per PR, then a cross-ticket integration pass), or run the sprint-close gate (`branchModel: sprint` only — under `branchModel: direct` there's no sprint boundary, and this mode reports not applicable): verify every story, audit the aggregate diff, render SPRINT_READY/HOLD, optionally open the sprint→main PR. Never merges, never self-approves — read-only against code; `--review` (Mode A) also runs `/code-review` per PR alongside the per-PR `reviewer`; `--fix` chains into `review-fix` for your own PRs. | `/sdlc:review-run <PR#...> [--fix] [--review] \| --sprint [id]` |
| **/sdlc:review-fix** | Work through review findings on a PR you authored — from a review-run pass or the reviews/threads already on the PR (a teammate's included): triage fixable vs. needs-your-judgment, fix, push, re-verify with a fresh review (and `--review`, a `/code-review` pass too), escalate the rest. The write side of the review subsystem. | `/sdlc:review-fix <PR#> [--budget N] [--review]` |
| **/sdlc:triage** | Decide the discovered work story-run and batch-run deferred (latent bugs, coverage gaps, follow-ups), across any number of finished runs, whenever you choose: checks each item is still real, merges duplicates, finds existing tickets, then files, comments or drops — only for items you pick. `--all` also sweeps items older runs left undecided; free text narrows the set. | `/sdlc:triage [<KEY>...] [--batch <ID>...] [--all] [<focus>]` |
| **/sdlc:product-design-review** | Audit the whole product's design top-down: traceability matrix over spec+TDD+all tickets, every end-to-end flow swept for gaps, lens panels on the significant issues, adversarial verification — then persona-partitioned human review sessions (PM/ENG/UX/CROSS) and one bulk-gated publish back to the tracker/docs. Archetype-generic (engine / agentic-app / platform). | `/sdlc:product-design-review [--depth ...] [--session <partition>] [--publish]` |

### Reporting

| Command | Use it to | Usage |
|---------|-----------|-------|
| **/sdlc:show-stats** | Render the fixed usage-stats report (per-agent model/timing/tokens, phase durations) for a `story-run`/`design-run`/`review-run` — on demand, mid-run or after, whether or not `--show-stats` was passed. Read-only aside from publishing the report. | `/sdlc:show-stats [KEY \| run-id]` |

### Sprint boundary — the reviewed merge to main (`branchModel: sprint` only)

Not applicable under `branchModel: direct` — story PRs merge straight to `main`, self-approved, with no sprint boundary to close.

| Command | Use it to | Usage |
|---------|-----------|-------|
| **/sdlc:sprint-pr** | Open the end-of-week sprint→main PR — the approval-required, teammate-reviewed merge (no self-approval). | `/sdlc:sprint-pr [sprint-id]` |

### Meta

| Command | Use it to | Usage |
|---------|-----------|-------|
| **/sdlc:help** | This command — the catalog, agents, hook, and setup. | `/sdlc:help [name \| setup \| agents]` |

## Setup requirements

- **Tracker: auto-detected or configured per repo.** `/sdlc:init` resolves and persists `.sdlc/config.json` — `tracker: jira|linear|none` — either auto-detected from which MCP tool family is registered this session, or asked outright when detection is ambiguous or absent. **`none` is a real, fully-supported mode, not a degraded one:** every command still works, reads fall back to whatever's pasted or discussed in chat, and writes redirect to a local `docs/stories/<key>/provenance.md` file (the same place `--incognito` redirects writes to on a repo that does have a tracker). The full resolution logic, the tracker-agnostic op table, and the write-mode split live in `internal/tracker-adapter/SKILL.md` — every command that touches a ticket goes through it rather than hard-coding a tracker's tool names.
  - **`tracker: jira`** — register **one** of: this marketplace's `traction-atlassian` plugin (bundles sooperset/mcp-atlassian; tools surface plugin-prefixed as `mcp__plugin_traction-atlassian_atlassian__*`), the official server as `atlassian` (`claude mcp add --transport sse --scope user atlassian https://mcp.atlassian.com/v1/sse`), or the self-hosted server as `atlassian-tractionlayer`. The agents' allowlists support all three; user scope makes it per-machine.
  - **`tracker: linear`** — register a Linear MCP server in this session.
- **Branch model: also configured per repo.** `.sdlc/config.json`'s `branchModel: sprint|direct` — `sprint` is the original team workflow (sprint branches, teammate-approved sprint→main merge); `direct` merges story PRs straight to `main`, self-approved, with no sprint boundary. `/sdlc:init` asks and persists this alongside the tracker choice.
- **Parallel lanes.** The planner decomposes layers that can share a fixed contract (backend/frontend) into contract-first `lane`s with disjoint files; `story-run` runs a lane section's batches concurrently in separate worktrees (`--lanes N`, default 2; `1` = sequential), merges each lane with a merge commit (never a squash), runs a seam gate, and deletes the lane worktrees. Coding and review overlap; tests and builds still never run at once. Under `batch-run`, `--lanes` is a batch-wide cap on concurrent coders (default 4).
- **Efficiency defaults (0.8.0).** `story-run` plans fewer, larger batches (about 6 routine subtasks, ≤8, about 5 batches per story) and reviews a batch only when it touches risky paths, the coder flags uncertainty, it is a retry, or every `reviewEvery` batches (default 1/2/3 by tier — high/medium/low; the validator still runs every batch; the final review always runs). `design-run` lints the draft before the architect sees it (`scripts/design-lint.js`), and the architect tags findings MECHANICAL or JUDGMENT — mechanical ones are applied inline and re-checked by a delta review instead of costing revision cycles or a human escalation. Under `effort: medium`, `designer`/`architect` run on opus and `coder` starts on sonnet, escalating to opus on retry; thinking effort is tiered too, and the optional session advisor (`/advisor opus`) is recommended for `low`/`medium`.
- **Effort tiering: also configured per repo, optional.** `.sdlc/config.json`'s `effort` (`very-low|low|medium|high|extra-high`, default `high`) sets which model tier every subagent dispatch runs at; `/sdlc:story-run`'s `--effort <tier>` overrides it for a single run. `/sdlc:init` asks and persists this alongside tracker/branch model. Full resolution order and the per-agent tier table: `internal/model-effort/SKILL.md`.
- **Worktree isolation: resolved per run, config optional.** `/sdlc:story-run` and `/sdlc:story-start` isolate a story's git/file work in its own `git worktree` by default; `--worktree <path>` targets an existing one instead of creating it, `--no-worktree` works directly in the current checkout. A freshly created worktree is bootstrapped once at creation — dependency installs auto-detected from its lockfiles (npm/yarn/pnpm/bun, uv/poetry/pipenv, bundler, composer) plus submodules; `.sdlc/config.json`'s optional `worktreeSetup` list overrides that for stacks auto-detection can't map, and a run offers to persist it the first time it has to ask. Full resolution, bootstrap, fallback, and recovery logic: `internal/worktree-mode/SKILL.md`.
- **Local docs: no config default needed, opt-in per repo.** `.sdlc/config.json`'s `localDocs` (default `false`) — `true` means design notes/ADRs are written but never staged or committed, staying local-only forever. Full resolution and behavior: `internal/local-docs/SKILL.md`.
- **Panel lenses: configured per repo, optional.** `.sdlc/config.json`'s `lenses` (default `["reliability", "simplicity"]`; add `"security"` to opt in) — which perspectives `design-run`'s panel argues on ADR-threshold issues. `/sdlc:init` asks. What each lens covers: `agents/panelist.md`.
- **Node.js on PATH** — powers the push/PR gate hook.
- **`gh` authenticated** — PR commands stop and ask for `gh auth login` otherwise.
- **Target repo's `CLAUDE.md`** should document: tracker project key (Jira project key, or Linear team prefix — read directly off issue keys, nothing to ask separately), branch/commit conventions, verify (build/test/lint) commands, required CI check names, and any tracker custom-field IDs. Commands fall back to stack defaults and ask when these are missing.
- **Story-scoped full gate (optional).** A repo whose whole suite is too heavy to run locally can write its *full* verify commands with `{story_test_targets}`, `{story_changed_files}` or `{story_changed_pkgs}`; story-run's seam and final gates then test only the story's changes, and the whole suite runs in CI once the draft PR is marked ready.
- **Draft PRs.** `story-run`, `story-pr` and `sprint-pr` open PRs with `gh pr create --draft` (target repos skip CI on drafts) and mark them ready with `gh pr ready` once review and fixes are done, before any version bump.
- **`/sdlc:init`** once per repo scaffolds the design-note/ADR directories and resolves `tracker`/`branchModel` into `.sdlc/config.json`.

## Hooks (always on, workflow repos only)

The plugin ships five Node hooks, active only in repos using this workflow (detected by `docs/stories/` or `docs/design-notes/` at the repo root — other repos are untouched; the permission-mode notice is scoped by command instead — it only reacts to this plugin's run commands; the agent-tool guard is scoped by dispatched agent, not by repo):

- **`guard-agent-tools.js`** (PreToolUse on every tool) — enforces per-agent tool scoping for the four tracker-touching subagents (`intake`, `surveyor`, `verifier`, `publisher`), which carry no `tools:` allowlist of their own so they can reach whatever MCP server name a repo happens to use — denies anything outside each agent's approved built-ins and tracker *operations*, matched by operation name rather than server name (see `internal/tracker-adapter/SKILL.md`).
- **`gate-git.js`** (PreToolUse on Bash) — blocks `git push`/`gh pr create` on a story-run-managed branch until its final review passed (`READY_FOR_PR` or later; `AUTO_FIX`, the `--bypass` tail's review-fix loop, and `AWAITING_CI`, for the repo's final commit such as a version bump, also push legally); blocks `git commit` directly on `main`/`master`/`sprint/*` (merge-resolution commits during an in-progress merge are allowed — reconciling `main` into a sprint branch is legitimate); blocks force-pushes to those protected branches.
- **`validate-state.js`** (PostToolUse on Edit/Write) — validates any written `story-state.json` (parseable, legal phase, key fields, and every `budgets.*_used` counter within its `max_*`) so audit-trail corruption is caught the moment it happens.
- **`write-handoff.js`** (PostToolUse on Edit/Write, same trigger) — re-renders `docs/stories/<KEY>/handoff.md` beside every written `story-state.json`: status, next command, undecided escalations, pending work, review notes. A fresh chat can pick a finished or stopped run up from that file alone.
- **`session-start.js`** (SessionStart) — announces paused or in-flight story-runs in the repo, with the `--resume` command to continue them.
- **`permission-mode-notice.js`** (UserPromptSubmit) — when `story-run`/`design-run`/`review-run` is invoked without an auto-approving permission mode, tells the user the run will pause for approval on every edit/command and how to switch (Shift+Tab to `auto` mode, or `--permission-mode auto`; any of `auto`/`acceptEdits`/`dontAsk`/`bypassPermissions` silences it). Purely informational; never blocks.

If a gate denies unexpectedly, the story's state regressed — investigate via `docs/stories/<KEY>/story-state.json`; don't work around it. Hooks are plain scripts run by the harness (no model, no tokens); only their output text enters the session.

## story-run agents (printed on `agents`)

| Agent | Model | Role |
|-------|-------|------|
| `designer` | opus | Frames, deliberates, and drafts the design note autonomously when none exists (interactive notes always win). |
| `architect` | opus | Principal-architect adversarial review of the design issues, note, and implementation plan. |
| `panelist` | opus | One lens on the design panel (reliability/failure and simplicity/operability by default; security/data-boundary opt-in per repo) — argues ADR-threshold issues with evidence and red lines. |
| `integrator` | opus | (review-run) Audits the seams between PRs or a sprint's aggregate diff: contract drift, unmet obligations, merge order, integration gaps. |
| `intake` | sonnet | Assembles the read-only context pack; blocks on broken decision/ADR references. |
| `planner` | sonnet | Decomposes the story into batched, testable subtasks. |
| `coder` | opus | Implements one batch; atomic commits; never pushes; never expands scope. |
| `reviewer` | sonnet | Reviews diffs blind to the coder's reasoning — a story-run batch, the whole story, or (review-run/review-fix) one PR end-to-end from its `gh pr diff` without checking it out; design conformance first. |
| `validator` | haiku | Runs the verify commands mechanically; fixes nothing. |
| `surveyor` | sonnet | (product-design-review) Digests one epic-slice of the product corpus; emits traceability rows. |
| `cartographer` | opus | (product-design-review) Merges the traceability matrix; derives the ranked flow inventory; flags orphans mechanically. |
| `flow-tracer` | opus | (product-design-review) Walks one end-to-end flow with every error/corner variant; emits evidenced gap candidates. |
| `moderator` | opus | (product-design-review) Clusters findings, runs the lens panels and consensus rules, ranks severity, assembles the partitioned Decision Docket. |
| `verifier` | opus | (product-design-review) Adversarially refutes findings against the real docs/tickets before humans see them. |
| `publisher` | haiku | (product-design-review) Executes the human-approved publish manifest in the tracker — idempotent, mechanical, nothing beyond the manifest. |

Batch verdicts (PROCEED / RETRY / REPLAN / ESCALATE), review-fix triage, and provenance posting (batch progress, escalations, review notes — to the tracker, or the local provenance file under incognito) are the orchestrating session's own work, not agents.

After the catalog, end with the offer line (don't pre-expand it):

> Several commands have extra **modes & flags** (e.g. `/sdlc:story-pr --review`, story-run's gating flags, story-check's reviewer mode). Ask, or run `/sdlc:help <name>` for one command.

Only if asked (or a single command was requested) render:

### Modes & flags *(on request)*

| Command | Mode / flag | What it does |
|---------|-------------|--------------|
| **runs + plan/review/PR/lifecycle commands** | `--plain` | Narrate chat output per the plain-language standard (`internal/plain-language/STANDARD.md`) instead of the default engineer-level voice; durable artifacts are identical either way. The runs persist the mode in their state file so `--resume` keeps it, and it cascades into every procedure a run executes inline (design-run phase, the whole `--bypass` tail, `--close`'s sprint-pr). |
| **story-run** | `--base <branch>` | Sprint/base branch to cut from and PR into; auto-detected, asked if ambiguous, under `branchModel: sprint`. Under `branchModel: direct`, defaults to `main` — no detection needed. |
| **story-run / story-start / design-run** | `--worktree <path>` / `--no-worktree` | How the story's git/file work is isolated, per `internal/worktree-mode/SKILL.md`. Default (neither passed): create a fresh `git worktree` at `.claude/worktrees/<key-lower>-slug`. `--worktree <path>` targets an existing one instead of creating it; `--no-worktree` skips isolation and operates directly in the current checkout. Mutually exclusive. A `design-run` dispatched inline by `story-run` inherits the parent's resolution instead of re-resolving; `review-fix` looks up an existing story's `worktree` from its state file but never creates or takes these flags itself, since it operates on an already-open PR. |
| **story-run / design-run / review-run / review-fix / product-design-review** | `--effort <tier>` | Override `.sdlc/config.json`'s `effort` for this run only (`very-low\|low\|medium\|high\|extra-high`), per `internal/model-effort/SKILL.md`. Omitted → the config's `effort`, or `high` if that's unset too. A run dispatched inline by another (e.g. `design-run` from `story-run`, or the `--bypass` tail's inline `review-fix`) inherits the parent's already-resolved tier rather than re-resolving; read back (not re-resolved) on `--resume`. |
| **story-run** | `--max-retries N` / `--max-replans N` | Budgets before automatic escalation (default 4 / 2 — up to 5 attempts per batch). |
| **story-run** | `--turbo` | Fewer dispatches, tighter budgets, same models: skips the design lens panel, the architect's plan review, and the per-batch `reviewer` (the validator still gates every batch; the story-level final review still runs). Budgets become retries 2 / replans 0 / revision cycles 1 — see `story-run.md`'s `--turbo` for the exact numbers; explicit `--max-retries`/`--max-replans` still win. Persisted in state; can't be toggled on `--resume`. For small, well-understood stories — a cross-batch defect now surfaces only at the final review. |
| **design-run** (also standalone) | `--turbo` | Skips the lens panel (every issue goes designer-with-evidence) and sets both revision budgets to 1 — see `design-run.md`'s `--turbo` for the exact numbers. No batches/retries/replans in design-run, so those don't apply here. |
| **story-run** | `--incognito` | Force local-only write mode regardless of the configured tracker: reads still happen normally, but every write (comments, status transitions, discovered-work tickets) redirects to `docs/stories/<KEY>/provenance.md`, and the run stops once its final review passes rather than auto-pushing — pushing/opening the PR becomes your explicit, manual action. Also the automatic behavior whenever `tracker: none` resolves, no flag needed. **Incompatible with `--bypass`.** |
| **story-run** | `--bypass` | After the PR opens, keep going: auto-review it, auto-fix a not-clean review where findings are mechanically fixable (`review-fix` procedure, budget 2 — design-level findings still stop the run), and on a clean pass, wait for CI, merge (sprint branches under `branchModel: sprint` — never self-approves onto `main` there; under `branchModel: direct`, `main` is the expected base and self-merge is allowed), and auto-close — a full, uninterrupted lifecycle. Existing escalation points (locked decisions, budget exhaustion, discovered-work triage) are untouched. Rejected outright together with `--incognito`. |
| **story-run / design-run** | `--gate <phase,...>` / `--no-gate <phase,...>` | Toggle human gates against defaults: `design` on, `plan` off (architect signs off), `replans` off. Replaces the retired `--approve-plan`/`--approve-replans`. |
| **story-run / design-run** | `--resume` | Continue a paused/dead run from its state file + checkpoint, in any chat. |
| **story-run / design-run / review-run** | `--show-stats` | Auto-publish the fixed-format usage report as a claude.ai Artifact when the run ends. Collection (and the local JSON snapshot under the run's own `docs/stories/<KEY>/_stats/`, never committed to git) happens regardless of this flag — it only gates auto-publishing; `/sdlc:show-stats` renders the same report on demand, flag or no flag. |
| **review-run** | `--sprint [id]` | Sprint-close gate mode instead of PR-batch mode. `branchModel: sprint` only — reports not applicable under `branchModel: direct`. |
| **review-run** | `--depth spot\|full` | Sprint-mode per-story verification depth (default spot). |
| **review-run / review-fix / story-run** | `--review` | Also run `/code-review` (low/medium effort) alongside `reviewer`'s pass, merged into the same finding set. `review-run`: Mode A only, per PR in the batch, sequentially (Skill-invoked, not a parallel Task dispatch). `review-fix`: standalone findings-collection and its own convergence re-check; inherited (not re-asked) when invoked inline. `story-run`: only meaningful with `--bypass` — passed through to the inline `review-run`/`review-fix` the same way. Independent of the `effort` model tier, which only governs this plugin's own agents. |
| **review-run** | `--fix` | Mode A only (rejected with `--sprint`): after the batch report, run the `review-fix` procedure on each not-clean PR you authored — teammates' PRs and cross-ticket findings stay report-only. |
| **review-run** | `--post` | Post GitHub reviews (and, Mode A, mirror outcomes to the tracker) without the per-batch confirmation. Without `--post` or that confirmation, nothing external happens at all — no GitHub review, no tracker comment. |
| **review-run** | `--close` | On SPRINT_READY, open the sprint→main PR (never merges). `branchModel: sprint` only. |
| **review-fix** | `--budget N` | Fix-loop attempts before escalating (default 2). |
| **story-pr** | `--review` / `--fix` | Pre-PR self-review of the diff; `--fix` applies high-confidence findings (needs `--review`). |
| **story-check** | author / reviewer *(auto)* | Your PR (or none) → read-only DoD check; a teammate's → DoD + correctness pass + offer to post a GitHub review. |
| **story-check** | reviewer posting: summary / inline / both | On confirm, the review posts as one review-level body (default), line-anchored inline comments via the review-comments API, or both. |
| **story-pr / story-check / close-story** | base → `main` | Under `branchModel: sprint`, merging without a sprint branch still triggers branch protection: teammate approval required at story level. Under `branchModel: direct`, `main` is the expected base and self-approval is standard — no second human required. |
| **sprint-pr** | `[sprint-id]` | Target a specific sprint branch; omitted → highest `sprint/*` on origin. `branchModel: sprint` repos only. |
| **commit** | `[KEY] [message]` | Key omitted → derived from the branch name; message omitted → inferred from the staged diff. |
| **adr** | `[title]` | Scaffold with the given title; omitted → asks what the decision is. |
| **help** | `[name \| keyword \| setup \| agents \| help]` | Filter to one command, matching entries, or just the setup/agent sections. |

## Notes

- Lists only this plugin's commands. Claude Code built-ins (`/help`, `/review`, `/code-review`) and repo-local or personal commands are out of scope.
- Read-only and side-effect-free: it describes commands, it does not invoke them.
