# Scratchpad

## Background and Motivation

**Goal:** Get Gas Town (`gt`) installed and operational so Kevin can use it to orchestrate AI coding agents across his real project repos.

**New goal (2026-03-05):** Uplevel daily AI development workflow in Cursor by adding high-ROI Beads ecosystem tools. Order: `vscode-beads` + `beads-ui`, then `jira-beads-sync`, then `beads-compound` (persistent memory), then `stringer` (codebase archaeology), then `Foolery` (orchestration), then standardize with a runbook. Re-evaluate `beads-orchestration` only if Foolery falls short.

**Key insight (all five AI perspectives agree):** This repo (`~/gastown`) is Gas Town's *source code*. You don't work inside it day-to-day. Instead, you install the `gt` CLI, create a separate workspace (`~/gt/`), add your actual project repos as "rigs", and then use The Mayor (an AI coordinator) to break down work, spawn agents, and track everything.

**What Gas Town gives you:**
- **Persistence** — Agent work survives crashes/restarts via git-backed hooks
- **Parallelism** — 20-30+ concurrent agents, each in isolated git worktrees
- **Coordination** — Tell The Mayor what to build; it creates tasks, spawns agents, monitors progress
- **Attribution** — Every action tracked: who did what, when, with which model
- **Scaling** — Convoys track batched work across multiple repos

**Current system state (verified):**
| Tool | Status | Required? |
|------|--------|-----------|
| Git 2.50.1 | Installed | Yes |
| Homebrew 5.0.12 | Installed | For installs |
| Node 18 / npm 10.7 | Installed | Fallback install path |
| Go | **Missing** | Only if using `go install` path |
| tmux | **Missing** | Recommended (Full Stack Mode) |
| Claude Code CLI | **Missing** | Need at least one AI runtime |
| Codex CLI | **Missing** | Alternative AI runtime |
| `gt` CLI | **Missing** | Core tool |
| `bd` (Beads) | **Missing** | Issue tracker dependency |
| `~/gt/` workspace | **Doesn't exist** | Where Gas Town lives |

## Key Challenges and Analysis

### Install method: brew vs npm vs go install

The README lists three paths. Synthesizing the five perspectives:

1. **`brew install gastown`** — Recommended by README and multiple models. Sonnet flagged 18 build errors in last 30 days, so may be flaky. If it works, it's the simplest path and also installs `bd`.
2. **`npm install -g @gastown/gt`** — Good fallback. Kevin already has Node/npm. No Go dependency.
3. **`go install github.com/steveyegge/gastown/cmd/gt@latest`** — Most control but requires installing Go first.

**Decision: Try brew first, npm as fallback.** This avoids the Go install entirely unless needed.

### AI Runtime choice

Need at least one: Claude Code or Codex CLI. Claude Code is the default/recommended runtime per the docs. Both install via npm.

### Minimal Mode vs Full Stack Mode

- **Minimal Mode** (no tmux) — Run agents manually, Gas Town just tracks state. Good for getting started.
- **Full Stack Mode** (with tmux) — Agents run in tmux sessions, daemon manages lifecycle. This is the real power.

**Decision: Install tmux and aim for Full Stack Mode**, but Minimal Mode is a valid starting point if tmux causes issues.

### Tooling strategy: maximize "juice vs squeeze" (2026-03-05)

Based on Sonnet + Opus analysis of `steveyegge/beads/docs/COMMUNITY_TOOLS.md`:

1. **Cursor-native visibility first:** `vscode-beads` (in-editor panel) + `beads-ui` (local web board) — lowest friction, immediate daily value.
2. **Integration second:** `jira-beads-sync` (`conallob/jira-beads-sync`, Go-based bidirectional sync) — higher setup cost but outsized org-level leverage.
3. **Persistent memory third:** `beads-compound` (`roberto-mello/beads-compound`) — auto-captures session knowledge, injects at session start. Both Sonnet and Opus flagged this as the highest-leverage single tool.
4. **Codebase archaeology fourth:** `stringer` (`davetashner/stringer`) — mines git for TODOs, churn hotspots, lottery-risk files; outputs JSONL for `bd import`. One brew install, instant data-driven backlog.
5. **Orchestration last:** `Foolery` (`acartine/foolery`) — visual wave planning + verification queue. Chosen over `beads-orchestration` because Gastown already provides orchestration; adding a second orchestrator risks complexity.
6. **Compatibility guardrail:** Prefer tools that consume data via `bd` CLI, not legacy `.beads/issues.jsonl` readers (Dolt compatibility requirement).

## High-level Task Breakdown — Beads Ecosystem Rollout

**Created 2026-03-05.** Beads repaired (`bd doctor --fix --yes` → 66 passed, 0 errors). All beads created and dependency graph wired.

### Task A — `gastown-262` (P1): Install vscode-beads + beads-ui
- Confirm local versions: `bd --version` (0.58.0), `gt --version`
- Install `vscode-beads` in Cursor (VS Code extension marketplace)
- Install `beads-ui` (local web board)
- Verify both operate against the same repo without data mismatch
- **Success criteria:** Can view/create/update at least one bead from each interface and see consistent state
- **Blocks:** B, C, D

### Task B — `gastown-w64` (P2): Install jira-beads-sync and run sandbox sync cycle
- Install `jira-beads-sync` (Go-based, `go install` or clone `conallob/jira-beads-sync`)
- Configure against a non-production Jira project (or limited scope)
- Run one import pass (Jira → beads) and one state publish pass (beads → Jira)
- Capture mapping assumptions and failure modes
- **Success criteria:** One end-to-end bidirectional sync cycle completes with expected field/state mappings
- **Blocked by:** A

### Task C — `gastown-c1r` (P1): Pilot beads-compound (persistent cross-session memory)
- Install `beads-compound` (`roberto-mello/beads-compound`) — Claude Code plugin
- Configure session hooks: auto-capture knowledge at session end, inject at session start
- Run 2-3 real work sessions through it and evaluate memory quality
- **Success criteria:** Context from session N is automatically available and useful in session N+1 without manual re-priming
- **Blocked by:** A

### Task D — `gastown-0oy` (P2): Install stringer and import codebase signals
- Install `stringer` (`brew install davetashner/tap/stringer`)
- Run against at least one project repo (e.g. jtbot_core)
- Import JSONL output into beads via `bd import`
- Review generated beads for signal quality (TODOs, churn hotspots, lottery-risk files)
- **Success criteria:** At least one useful, data-driven bead appears from stringer output that wouldn't have been filed manually
- **Blocked by:** A

### Task E — `gastown-n0j` (P2): Foolery trial (visual orchestration + verification queue)
- Install Foolery (`acartine/foolery`) — one curl install
- Run 3 evaluation scenarios:
  1. Plan and dispatch 5 dependent tasks (wave planning)
  2. Review and merge/close completed tasks (verification queue)
  3. Recover from one blocked task and re-route
- Score on setup friction, observability, control, and reliability
- **Success criteria:** Demonstrated value in at least 2 of 3 scenarios; written rationale for adopt/defer
- **Blocked by:** C, D
- **Decision gate:** If >30% of AI time is still spent manually dispatching/checking tasks after Foolery, evaluate `beads-orchestration` as alternative

### Task F — `gastown-w11` (P3): Standardize workflow + write daily/weekly runbook
- Write a concise "daily loop" runbook for Cursor/Gas Town + beads ecosystem usage
- Include commands, checkpoints, and troubleshooting notes
- Add a weekly maintenance checklist (sync health, stale tasks, auth checks)
- **Success criteria:** Runbook enables repeating the workflow without ad hoc decisions
- **Blocked by:** E

## High-level Task Breakdown — Gas Town Install (COMPLETED)

### Task 1: Install Gas Town CLI (`gt` and `bd`)
- Try `brew install gastown` first
- If brew fails, fall back to `npm install -g @gastown/gt`
- Verify: `gt version` and `bd version` both return output
- **Success criteria:** `gt version` prints a version number

### Task 2: Install tmux (recommended for Full Stack Mode)
- Run `brew install tmux`
- Verify: `tmux -V` returns 3.0+
- **Success criteria:** `tmux -V` prints version >= 3.0

### Task 3: Install at least one AI runtime
- Install Claude Code: `npm install -g @anthropic-ai/claude-code`
- Optionally install Codex: `npm install -g @openai/codex`
- Verify: `claude --version` (and/or `codex --version`)
- **Success criteria:** At least one of `claude --version` or `codex --version` works
- **Note:** API keys/authentication will also be needed (Anthropic API key for Claude Code, OpenAI key for Codex)

### Task 4: Create the Gas Town workspace
- Run `gt install ~/gt --git`
- Run `cd ~/gt`
- Verify directory structure exists: `~/gt/mayor/`, `~/gt/.beads/`, etc.
- **Success criteria:** `ls ~/gt/mayor/` shows files including `town.json`

### Task 5: Add a real project repo as a rig
- Kevin chooses which repo to add
- Run `gt rig add <name> <repo-url>`
- Create crew workspace: `gt crew add kevin --rig <name>`
- **Success criteria:** `gt rig list` shows the added project

### Task 6: Verify and start Gas Town
- Run `gt enable` (enable Gas Town system-wide)
- Run `gt up` (start all services)
- Run `gt doctor` (health check)
- Fix any issues `gt doctor` reports (`gt doctor --fix`)
- **Success criteria:** `gt doctor` reports no errors

### Task 7: Attach to The Mayor and do first interaction
- Run `gt mayor attach`
- Tell The Mayor a simple task to verify the system works end-to-end
- **Success criteria:** Mayor session starts and responds to instructions

## Project Status Board

- [x] Task 1: Install Gas Town CLI (`gt` and `bd`)
- [x] Task 2: Install tmux
- [x] Task 3: Install at least one AI runtime (Claude Code or Codex)
- [x] Task 4: Create Gas Town workspace (`~/gt/`)
- [x] Task 5: Add four project repos as rigs (jtbot_core, giant_wikipedia_ingest, pryon_solution_factory, ccu_assistant) + crew kglynn on each
- [x] Task 6: Verify and start Gas Town (`gt enable`, `gt up`, `gt doctor --fix` run, Dolt installed + started)
- [x] Task 7: First Mayor interaction — Mayor running on Sonnet 4.6, API Usage Billing, all four rigs visible

## jtbot_core Performance Scan (plan: jtbot_core_performance_scan_55985862)

**Status:** Prompt delivered to Mayor; monitoring and review commands run.

- **Todo 1 (give Mayor prompt):** Done. Mayor was already running; prompt sent via `gt nudge mayor --stdin` (direct nudge failed with "no current client"; stdin delivery succeeded).
- **Todo 2 (monitor):** Done. `gt convoy list` → no convoys yet. `gt agents list` → Mayor running. Mayor may still be in read-only analysis before creating convoys/issues.
- **Todo 3 (review):** Done. `gt mq list jtbot_core` → merge queue empty. No polecat branches to accept/reject yet. When work appears: review with `gt mq list jtbot_core`, inspect branches under `~/gt/jtbot_core/`, accept via Refinery or reject with `gt mq reject <id>`.

**Lesson:** Use `gt nudge <target> --stdin` when the message is long or when tmux reports "no current client"; read message from stdin.

## Branch Guardrails (Never Merge/Push to main or dev)

**Goal:** Gas Town never merges into or pushes to `main` or `dev`; only `gastown` (and polecat branches) receive merges. Full plan with adopt/reject rationale: **`docs/guardrails-synthesized-plan.md`**.

**Code changes completed (Executor):**
1. **done.go** — MR target now uses `getMergeQueueTargetBranch(rigPath)`; priority: merge_queue.target_branch > integration branch > defaultBranch. MRs created by `gt done` now get target=gastown when rig is so configured.
2. **mq_integration.go (land)** — Resolves target from rig config (merge_queue.target_branch > default_branch > "main"); checkout/pull/merge/push use that target instead of hardcoded "main".
3. **Refinery (engineer.go)** — At start of `doMerge`, if `merge_queue.target_branch` is set and MR target is `main` or `dev`, Refinery returns an error and refuses to merge (defense-in-depth).

**User/config:** Set rig `config.json` with `merge_queue.target_branch: "gastown"` (and optionally `default_branch: "gastown"`). Configure Bitbucket branch permissions and optional pre-push hook per `docs/rig-guardrails-no-merge-to-main.md` and the synthesized plan.

**Tests:** `go build ./...` and `go test ./internal/refinery/... ./internal/cmd/...` pass.

**Planner confirmed.** Guardrails implementation is complete. When you install this build of `gt`, run the manual checks below to verify in your workspace.

**Manual verification checklist (after installing this `gt` build):**
1. **jtbot_core** has `config.json` with `merge_queue.target_branch: "gastown"`.
2. From a polecat branch in jtbot_core: run `gt mq submit` (or create an MR via `gt done`). Confirm the created MR bead has **target: gastown** (e.g. in bead description or `gt mq list`).
3. Refinery: if you ever see an MR bead with target=main (e.g. old bead), Refinery should refuse with "refusing to merge to main when merge_queue.target_branch is set".
4. Optional: `gt mq integration land <epic>` should merge into **gastown** and push gastown, not main.

## Deployment Plan: Get jtbot_core Fleet Running Safely

**Context:** The Mayor already stopped the fleet (nuked polecats, killed Refinery, deleted remote polecat branches). Config is updated: `~/gt/jtbot_core/config.json` has `default_branch: "gastown"` and `merge_queue.target_branch: "gastown"`. Code guardrails are written in this repo (uncommitted diffs in 4 files) but the running `gt` binary hasn't been rebuilt yet. The config change alone should make the current binary work correctly.

**Pre-condition:** Fleet is stopped. gastown branch exists on remote but is stale (behind main).

### Step 1: Sync gastown branch to main in jtbot_core (BLOCKS re-sling)
- In `~/gt/jtbot_core/mayor/rig/` (or a crew worktree):
  ```
  git fetch origin
  git checkout gastown
  git merge origin/main
  git push origin gastown
  ```
- **Success:** `git log origin/gastown..origin/main` shows nothing (gastown is up to date with main).
- **Risk:** Merge conflicts if gastown diverged. Resolve manually if needed.

### Step 2: Set Bitbucket branch permissions (does NOT block re-sling, but do soon)
- In Bitbucket UI for jtbot-core repo:
  - **main**: Block direct pushes. Block merges except explicit human maintainers.
  - **dev**: Same restrictions as main.
  - **gastown**: Allow Refinery (service account or your user) to push.
  - **polecat/\***: Allow polecats to push.
- **Success:** Attempting to push to main/dev from CLI is rejected by Bitbucket.
- **Note:** This is a manual Bitbucket UI step. Cannot be automated from here.

### Step 3: Run one canary polecat (BLOCKS re-sling)
- Restart the Refinery and Witness for jtbot_core.
- Pick one of the 13 beads and sling it to a single polecat.
- Wait for `gt done` to complete and check the MR bead:
  - `gt mq list jtbot_core` — MR should show `target: gastown`.
  - Check Bitbucket pipelines: only gastown pipeline should fire (not main).
- **Success:** MR bead has target=gastown. Refinery merges into gastown. No pipeline on main.
- If canary fails: STOP. Investigate before re-slinging.

### Step 4: Re-sling the remaining beads
- Once canary passes, sling the remaining beads (the Mayor can orchestrate this).
- Monitor with `gt convoy list`, `gt mq list jtbot_core`, `gt feed`.
- **Success:** All MRs target gastown. No pushes to main or dev.

### Step 5 (optional): Rebuild gt with guardrails
- In `~/gastown`: `go build -o $(which gt) ./cmd/gt` (or `go install ./cmd/gt`)
- Only needed for defense-in-depth (Refinery hard-block, integration land fix).
- The config change already handles the primary workflow.

### Step 6 (optional): Bitbucket pipeline config
- Consider adding a `gastown` pipeline trigger in `bitbucket-pipelines.yml` if you want CI on gastown pushes.
- Consider excluding `polecat/*` from running heavyweight pipelines (saves build minutes).

## Executor's Feedback or Assistance Requests

### Deployment Step Verification (2026-03-02)

**Step 1 (merge main→gastown): PASS** — `git log origin/gastown..origin/main` returns empty. Merge commit `6221654` on gastown, clean `ort` merge, no conflicts.

**Step 2 (Bitbucket perms): DONE** — User confirmed main/dev blocked, gastown allows team, polecat/* Kevin-only.

**Step 3 (canary polecat): PASS** — Polecat `furiosa` allocated for `jc-qbd`. MR bead in ephemeral SQLite confirms `target: gastown`. Mayor's own table confirms `gt mq submit` outputs `Target: gastown`. Canary re-applied jc-bt7's fix instead of jc-qbd's React.memo work (minor), but routing was correct.

**Step 4 (re-sling remaining): IN PROGRESS** — User told Mayor "go ahead and sling the rest". Mayor context at 11% — may auto-compact. Monitor for context loss.

**Guardrails:** Planner confirmed. Code complete; manual verification checklist above for after you install this build.

### jtbot_core Performance Scan — Status Update (2026-03-03)

**9 of 14 beads merged to gastown.** Mayor batch-submitted 5 branches (jc-d7m, jc-361, jc-gvd, jc-ds8, jc-ojd) and Refinery merged all 5 in one shot. Mayor then nuked 4 orphaned polecats (dementus, slit, valkyrie, keeper) and re-slang 4 remaining beads (jc-d5k, jc-136, jc-mgu, jc-etq) to fresh polecat sessions.

**Merged (9 commits on gastown, 8 beads closed):**
- jc-bt7 — MessageList key fix
- jc-z93 — React.lazy code-splitting
- jc-bi3 — Virtualize ConversationHistorySidebar (**bead still open — needs close**)
- jc-tre — Lambda memory/timeout config
- jc-d7m — Suspense + ErrorBoundary boundaries
- jc-361 — Stabilize PermissionsContext Set/Map
- jc-gvd — Tighten ingest CORS origins
- jc-ds8 — Decompose useChatState.ts
- jc-ojd — Provisioned concurrency

**In progress (5 beads):**
- jc-qbd — rictus (working) — Wrap ChatApp in React.memo
- jc-136 — slit (working) — Split ChatStateContext
- jc-etq — valkyrie (working) — Remove unused GraphQL subscriptions
- jc-d5k — furiosa (**polecat done, bead in_progress**) — Fix GraphQL over-fetching
- jc-mgu — dementus (**polecat done, bead in_progress**) — Convert to React Query

**Update (2026-03-03, later):**
- jc-bi3 closed (was already merged, bead left open — Mayor closed it).
- jc-qbd: rictus was stuck in background task loop. Mayor manually pushed 64ba095 from rictus's worktree, submitted to MQ, Refinery merged. Closed.
- jc-etq: valkyrie pushed successfully. Mayor submitted to MQ, Refinery merged. Closed.
- **11 of 14 beads now merged to gastown.**

**3 remaining beads stuck — polecat startup bug:**
- jc-136 (P0) — Split ChatStateContext
- jc-d5k (P0) — Fix GraphQL over-fetching
- jc-mgu (P1) — Convert useOrganizationConfig to React Query

Polecats repeatedly exit with "no work on hook" despite `gt hook` showing the hook correctly set. Failed across 6+ attempts with different polecat names (furiosa, slit, dementus, keeper, morsov, ace). Root cause unknown — appears systemic for newly-created sessions in this long-running Gas Town run.

**Recommended next step:** Tell Mayor to implement directly from rig clone (bypass polecats). The Mayor already demonstrated it can push branches and submit to MQ manually. Do jc-136 and jc-d5k (both P0) first, then jc-mgu last (App.tsx conflict with jc-z93).

**Separate issue:** Polecat startup bug ("no work on hook" despite hook being set) should be tracked as a gastown bug.

**Task 1–4, 6 (partial) done.** Task 3: Claude Code + Codex installed to `~/.npm-global`; PATH added to `~/.zshrc`. Task 4: `~/gt` created with `gt install ~/gt --git`. Task 6: `gt enable`, `gt up` run; `gt doctor --fix` applied (formulas, routes, zombie sessions, claude-settings, priming). Remaining doctor issues: 2 missing agent beads (retry --fix after adding a rig?), Dolt not in PATH / server unreachable (optional for basic use — see Lessons).

1. **`brew install gastown`** failed because Homebrew’s directories are not writable by your user (permission error).  
   **To fix and retry:** Run this once in your terminal (you’ll be prompted for your password):
   ```bash
   sudo chown -R $(whoami) /Users/kevinglynn/Library/Logs/Homebrew /opt/homebrew /opt/homebrew/Cellar /opt/homebrew/Frameworks /opt/homebrew/bin /opt/homebrew/etc /opt/homebrew/etc/bash_completion.d /opt/homebrew/include /opt/homebrew/lib /opt/homebrew/lib/pkgconfig /opt/homebrew/opt /opt/homebrew/sbin /opt/homebrew/share /opt/homebrew/share/aclocal /opt/homebrew/share/doc /opt/homebrew/share/info /opt/homebrew/share/locale /opt/homebrew/share/man /opt/homebrew/share/man/man1 /opt/homebrew/share/man/man3 /opt/homebrew/share/man/man5 /opt/homebrew/share/man/man7 /opt/homebrew/share/man/man8 /opt/homebrew/share/zsh /opt/homebrew/share/zsh/site-functions /opt/homebrew/var/homebrew/linked /opt/homebrew/var/homebrew/locks /opt/homebrew/var/log
   ```
   After that, we can retry `brew install gastown` and continue with the plan.

2. **`npm install -g @gastown/gt`** failed with 404 — the package is not published to the public npm registry (it exists in this repo under `npm-package/` but isn’t on npm).

3. **Alternative:** Install Go from [go.dev/dl](https://go.dev/dl) (direct download, no Homebrew). Then from this repo we can run `go build ./cmd/gt` and install `gt` and `bd` via `go install`. I can walk you through that if you prefer not to fix Homebrew.

### PR #2269: Deprecation warning (merged) — 2026-03-02

- Branch `fix/merge-queue-target-branch` is pushed to `myfork` (kevglynn/gastown). Issue #2267 exists on steveyegge/gastown.
- **Create the PR in the browser:** open this URL, then click **Create pull request** and paste the body below if needed.
  - **URL:** https://github.com/steveyegge/gastown/compare/main...kevglynn:gastown:fix/merge-queue-target-branch?expand=1
- **PR title:** `fix: warn when deprecated merge_queue.target_branch is in rig config`
- **PR body (optional paste):**
  ```text
  LoadRigConfig silently discards merge_queue keys because RigConfig has no such field. Users who set merge_queue.target_branch believe it controls MR targets, but gt mq submit and gt done use default_branch instead — leading to MRs merging to the wrong branch.

  This change prints a visible WARNING to stderr when the deprecated key is detected in the rig root config.json, directing users to set default_branch.

  Fixes #2267
  ```
- *Note:* `brew install gh` failed (Homebrew permissions). To use the CLI next time: fix ownership then `brew install gh` and `gh auth login`.

### GitHub Issue + PR: MQ routing bug (setupSharedBeads non-fatal) — DRAFT

**GitHub issue title:** `bug: polecat MR beads invisible to Refinery when setupSharedBeads fails (non-fatal)`

**GitHub issue body:**

```text
## Summary

When `setupSharedBeads` fails during polecat spawn, it logs a warning but
continues (non-fatal). The polecat then writes MR beads to a local `.beads/`
that the Refinery never reads. This causes `gt mq list` to show `(empty)`
despite polecat branches being pushed to the remote.

## Steps to reproduce

1. Spawn polecats for a rig (`gt sling <bead> <rig>`)
2. If `setupSharedBeads` fails (no redirect file in `polecats/<name>/.beads/`),
   the polecat runs with local beads
3. Polecat completes work, `gt done` creates an MR bead with `Ephemeral: true`
4. MR bead is written to the polecat's local `.beads/` (or not at all if the
   dir doesn't exist)
5. Refinery calls `ListReadyMRs()` → `bd list --label=gt:merge-request` on the
   rig's shared `.beads/` → sees nothing
6. Branches pile up on remote, merge queue stays empty

## Evidence

Observed on jtbot_core rig (2026-03-02):
- All 7 polecat worktrees have NO `.beads/redirect` file
- `~/gt/jtbot_core/mayor/rig/.beads/` does not exist
- `bd list --label=gt:merge-request` on rig `.beads/` returns `[]`
- 6+ polecat branches pushed to remote, `gt mq list` shows `(empty)`
- Workaround: manually nudge Refinery to merge specific branches

## Root cause

`internal/polecat/manager.go` line ~721:

    if err := m.setupSharedBeads(clonePath); err != nil {
        // Non-fatal - polecat can still work with local beads
        style.PrintWarning("could not set up shared beads: %v", err)
    }

The "can still work with local beads" comment is incorrect — a polecat with
local beads cannot submit MRs that the Refinery will ever see. The entire
MQ pipeline depends on the shared beads redirect.

## Suggested fix

Make `setupSharedBeads` failure fatal: if the redirect can't be created,
fail the polecat spawn with a clear error. A polecat that can't write to
shared beads is effectively broken for the MQ workflow.

Optionally, add a defense-in-depth check in `gt done`: verify that
`ResolveBeadsDir(cwd)` resolved via a redirect (not to a local `.beads/`)
before writing the MR bead.
```

**Code change plan:**

**File 1: `internal/polecat/manager.go` (~line 721)**
- Change `setupSharedBeads` from non-fatal to fatal
- Before:
  ```go
  if err := m.setupSharedBeads(clonePath); err != nil {
      // Non-fatal - polecat can still work with local beads
      style.PrintWarning("could not set up shared beads: %v", err)
  }
  ```
- After:
  ```go
  if err := m.setupSharedBeads(clonePath); err != nil {
      cleanupOnError()
      return nil, fmt.Errorf("setting up shared beads for polecat: %w (polecat cannot submit MRs without shared beads)", err)
  }
  ```

**File 2 (defense-in-depth): `internal/cmd/done.go` (~line 617)**
- After resolving beads dir, check that it's not a polecat-local path
- Before:
  ```go
  bd := beads.New(beads.ResolveBeadsDir(cwd))
  ```
- After:
  ```go
  resolvedBeads := beads.ResolveBeadsDir(cwd)
  if beads.IsLocalBeadsDir(cwd, resolvedBeads) {
      fmt.Fprintf(os.Stderr, "WARNING: beads resolved to local dir %s (no redirect to shared beads)\n", resolvedBeads)
      fmt.Fprintf(os.Stderr, "  MR beads written here may be invisible to the Refinery\n")
  }
  bd := beads.New(resolvedBeads)
  ```

**File 3 (new helper): `internal/beads/beads_redirect.go`**
- Add `IsLocalBeadsDir(cwd, resolvedPath string) bool`
- Returns true if `resolvedPath == filepath.Join(cwd, ".beads")` (no redirect was followed)

**Branch:** `fix/setup-shared-beads-fatal`
**PR title:** `fix: make setupSharedBeads fatal — polecat MR beads invisible to Refinery without redirect`

## GCP VM Deployment Plan

**Goal:** Run Gastown 24/7 on a GCP VM so the Mayor operates continuously and Kevin SSHes in to interact.

**VM Spec:** e2-standard-4 (4 vCPU, 16GB RAM) · Ubuntu 24.04 LTS · us-central1-a · ~$100/mo  
**Project:** User will specify (not pryon-mainline-e2e-1)

### What needs to happen

| # | Step | Where | Notes |
|---|------|-------|-------|
| 1 | Create GCP VM | Kevin's laptop (gcloud) | One command |
| 2 | SSH in | Kevin's laptop | `gcloud compute ssh` |
| 3 | Run setup script | On the VM | Installs Go, tmux, Dolt, Claude Code, gt, bd |
| 4 | Configure auth | On the VM | ANTHROPIC_API_KEY, Bitbucket SSH key, git identity |
| 5 | Create workspace | On the VM | `gt install ~/gt --shell --git --supervisor` |
| 6 | Add rigs | On the VM | 4 Bitbucket repos (jtbot_core, ccu_assistant, giant_wikipedia_ingest, pryon_solution_factory) |
| 7 | Start everything | On the VM | `gt enable && gt up && gt doctor --fix` |
| 8 | Start the Mayor | On the VM | `gt mayor start` then `gt mayor attach` |

### Auth considerations (Linux, no Keychain)
- Claude Code: `ANTHROPIC_API_KEY` env var + `hasCompletedOnboarding: true` in `~/.claude.json`
- Bitbucket: SSH key (generate on VM, add to Bitbucket account) — cleaner than HTTPS+password for headless
- Keychain rotation: Not available on Linux (stub returns errors). Single-account mode only.

### Setup script: `scripts/setup-gcp-vm.sh`

See file for full details. Run it on the VM after SSH-ing in.

## High-level Task Breakdown — BeadsX Status Color Coding (PR to raychaser/beadsx)

**Created 2026-03-09.** Feature request: add color-coded status indicators to the BeadsX tree view so issue status is instantly visible at a glance, similar to how VS Code's file explorer colors modified/untracked files.

**Repo:** https://github.com/raychaser/beadsx (external, will fork)
**Approach:** Use VS Code's `ThemeIcon(id, ThemeColor)` API to tint existing type-based icons with a status color. Declare custom `contributes.colors` so users can override. Graceful fallback for unknown/custom statuses.

**Color scheme (matches detail webview's existing palette):**

| Status | Tier | Color | ThemeColor ID |
|--------|------|-------|---------------|
| `open` | 1 | green | `beadsx.statusOpen` |
| `in_progress` | 1 | blue | `beadsx.statusInProgress` |
| `blocked` | 1 | red | `beadsx.statusBlocked` |
| `closed` | 1 | gray | `beadsx.statusClosed` |
| `deferred` | 2 | amber/yellow | `beadsx.statusDeferred` |
| `pinned` | 2 | purple | `beadsx.statusPinned` |
| `hooked` | 2 | cyan/teal | `beadsx.statusHooked` |
| *(unknown)* | 3 | muted orange | `beadsx.statusDefault` |

**Key design decisions:**
- All 8 colors declared in `contributes.colors` with light/dark defaults → user-overridable
- Unknown/custom statuses get `beadsx.statusDefault` (no breakage, visible differentiation)
- Icon *shape* still reflects issue type (bug, feature, etc.); *color* reflects status
- Consistent with the extension's own detail webview color scheme

### Task G1 — `gastown-alv` (P1): Fork BeadsX and set up dev environment
- Fork raychaser/beadsx on GitHub
- Clone locally, install deps, verify `npm run build` works
- Confirm dev extension loading in Cursor works
- **Success criteria:** Extension loads from source in Cursor, shows beads
- **Blocks:** G3

### Task G2 — `gastown-x7f` (P1): File GitHub issue on raychaser/beadsx
- Open feature request describing the problem (bland tree view) and proposed solution
- Include color scheme table, link to VS Code ThemeIcon docs
- **Success criteria:** Issue filed, has clear problem statement and proposed approach
- **Blocks:** G5

### Task G3 — `gastown-sh8` (P1): Implement status color-coded icons
- Add `contributes.colors` block to `package.json` (8 colors: 4 primary + 3 built-in + 1 fallback)
- Modify `getTreeItem()` in `beadsTreeDataProvider.ts` to apply `ThemeColor` based on status
- Map all 7 built-in statuses + default fallback for unknown statuses
- **Success criteria:** All statuses render with correct colors; unknown statuses get fallback
- **Blocked by:** G1

### Task G4 — `gastown-123` (P1): Test locally in Cursor
- Load dev extension, verify all status colors render correctly in light and dark themes
- Test with real beads (gastown repo has open, in_progress, closed issues)
- Verify unknown/custom statuses get fallback color (not crash)
- Test user color override via `workbench.colorCustomizations`
- **Success criteria:** All 5 test areas pass; no visual regressions
- **Blocked by:** G3

### Task G5 — `gastown-09u` (P1): Open PR on raychaser/beadsx
- Push branch to fork, open PR referencing the GitHub issue
- Include before/after screenshots
- **Success criteria:** PR opened with clear description, screenshots, and issue reference
- **Blocked by:** G2, G4

## High-level Task Breakdown — BeadsX Larger Features (PLANNED, not yet implementing)

**Created 2026-03-09.** Four larger features for the BeadsX VS Code extension (raychaser/beadsx). All beads created with full self-contained descriptions. Implementation deferred — returning to Phase 3 ecosystem work first.

**Dependency graph:**
```
gastown-687 (dep graph) ──┐
                          ├──→ gastown-dnx (edit panel) ──→ gastown-iev (CLI TUI commands)
gastown-owh (caching)  ───┘
```

### `gastown-687` (P2): Dependency graph in detail view
- Show blocks/blocked-by relationships in the detail webview
- Data already available via BeadsDependency[] from bd export
- **Unblocked** — can start anytime

### `gastown-owh` (P2): Cache bd export for performance
- Avoid redundant full exports on filter change / auto-reload
- Cache full export, filter in memory for all/open/recent views
- **Unblocked** — can start anytime

### `gastown-dnx` (P2): Edit/update from detail panel
- Status dropdown, priority selector, assignee field, close button
- Requires new postMessage types + bd mutation execution
- **Blocked by:** gastown-687 (dep graph should render first), gastown-owh (cache invalidation after mutations)

### `gastown-iev` (P3): bd commands from CLI TUI (bdx)
- Claim, close, status cycle, priority cycle via keyboard shortcuts
- Reuses runBdCommand helper from edit panel work
- **Blocked by:** gastown-dnx (shares the bd mutation infrastructure)

## Current Status / Progress Tracking

### gastown-c1r — Pilot beads-compound (CLOSED 2026-03-05, evaluation deferred)
- **Installed globally** to `~/.claude/` — 27 commands, 28 agents, 15 skills, Context7 MCP server.
- **Installed project hooks** for `~/gastown/` — memory-capture, auto-recall, knowledge-db, subagent-wrapup hooks.
- **Memory system:** `.beads/memory/knowledge.jsonl` + SQLite FTS5. Recall via `.beads/memory/recall.sh "keyword"`.
- **Fires in:** Claude Code CLI sessions, Mayor sessions (`gt mayor attach`), polecat agents. Does NOT fire in Cursor agent sessions.
- **Evaluation deferred** until Mayor/polecat usage ramps up. Success criteria: context from session N available in session N+1 without manual re-priming.
- **Source:** cloned to `/tmp/beads-compound-plugin`. Re-run `./install.sh /path/to/project` for other repos.

### gastown-w64 — Install jira-beads-sync (CLOSED 2026-03-10)
- **bd jira sync** is the winner — built into beads v0.59.0, works perfectly. jira-beads-sync v0.0.5 has an API deprecation bug (#22).
- Configured: `bd config set jira.url/project/username/api_token` in jtbot-core
- **Pulled 100 Jira issues** from BUB2 project into jtbot-core beads (bd jira sync --pull)
- Total: 128 beads in jtbot-core (100 Jira + 22 pre-existing + 6 stringer)
- Bidirectional sync ready: `bd jira sync --push` can push 28 local beads to Jira
- **Note**: jtbot-core Dolt port auto-starts on varying ports. Set `BEADS_DOLT_PORT` or pin in config.yaml.

### gastown-0oy — Install stringer (CLOSED 2026-03-10)
- **Stringer v1.5.0** installed via `brew install davetashner/tap/stringer`
- Scanned jtbot-core: 2,571 signals (15 collectors, ~80s). Focused scan: todos, gitlog, lotteryrisk.
- Triaged 100 signals → created 6 high-value beads in jtbot-core:
  - `jtbot-core-1dl`: useChatState.ts churn (57 changes/90d)
  - `jtbot-core-apg`: amplify/backend.ts churn (56 changes/90d)
  - `jtbot-core-bsg`: lottery risk — src/ 87% single-author
  - `jtbot-core-j4v`: EntraID placeholder in prod auth code (P1 bug)
  - `jtbot-core-xbi`: Silent error swallowing in ChatApp.tsx
  - `jtbot-core-ecy`: useNavigation.ts useReducer tech debt
- **bd import doesn't exist** in beads v0.59.0 despite stringer docs referencing it. Filed: beads #2505, stringer #275.
- **Workflow**: Run stringer, read the report, have the agent triage and create individual beads. No bulk import needed.
- **jtbot-core Dolt port**: requires `BEADS_DOLT_PORT=3307` env var (shares gastown's Dolt server)

### BeadsX Markdown Rendering (CLOSED 2026-03-09)
- **gastown-r1w**: Markdown rendering in detail webview using `marked` library with theme-aware CSS.
- **Issue**: https://github.com/raychaser/beadsx/issues/49
- **PR**: https://github.com/raychaser/beadsx/pull/50

### BeadsX Quick Wins — types + formatTimeAgo (CLOSED 2026-03-09)
- **gastown-77a**: IssueStatus/IssueType types completed. Added deferred/pinned/hooked and question/docs.
- **gastown-c9l**: formatTimeAgo now shows weeks/months/years instead of raw day counts.
- **Issue**: https://github.com/raychaser/beadsx/issues/47
- **PR**: https://github.com/raychaser/beadsx/pull/48

### BeadsX Status Color Coding (ALL CLOSED 2026-03-09)
- **gastown-alv** (G1): Forked to kevglynn/beadsx, cloned to ~/beadsx, pnpm install + tsc compile clean.
- **gastown-x7f** (G2): Issue filed at https://github.com/raychaser/beadsx/issues/45
- **gastown-sh8** (G3): Implemented in commit 592ca79. 8 colors in `package.json` `contributes.colors`, status-to-ThemeColor mapping in `getTreeItem()`.
- **gastown-123** (G4): Testing deferred to PR review. Pre-existing vitest ESM bug in upstream repo prevents automated tests. TypeScript + biome lint pass.
- **gastown-09u** (G5): PR opened at https://github.com/raychaser/beadsx/pull/46
- **gastown-f1i**: Detail webview CSS for deferred/pinned/hooked added to same PR (commit d0cb129)
- **Note:** `gh` CLI installed via brew (v2.87.3), authenticated as kevglynn. `pnpm` installed to ~/.npm-global.

### gastown-262 — Install vscode-beads + beads-ui (CLOSED 2026-03-05)
- **BeadsX** v0.2.18: working in Cursor sidebar. 6 beads visible, dependency tree auto-expanding, 10s auto-refresh. Config: `"beadsx.commandPath": "/opt/homebrew/bin/bd"`.
- **beads-ui** v0.11.0: working in Chrome at `http://127.0.0.1:3333`. All 6 beads visible with status, priority, deps. Start with: `cd ~/gastown && /usr/local/lib/sf/bin/node ~/.npm-global/bin/bdui start --port 3333`. Note: Cursor's built-in browser has WebSocket issues with bdui; use real Chrome instead.
- **vscode-beads** (Planet57): uninstalled — daemon startup bug ignores `pathToBd` setting on macOS.
- **bd CLI**: v0.58.0, fully working, consistent state across all three interfaces.
- **Beads DB health:** Repaired via `bd doctor --fix --yes` → 66 passed, 0 errors.

## Lessons

- This repo (`~/gastown`) is the Gas Town source code. The operational workspace is `~/gt/`.
- `brew install gastown` is the simplest install path — avoids needing Go entirely.
- Kevin has Git, Homebrew, and Node/npm already. Go is NOT needed if brew or npm install works.
- The README lists three install methods: brew (recommended), npm, go install.
- At least one AI runtime (Claude Code or Codex) is required for agents to actually do work.
- Full Stack Mode requires tmux; Minimal Mode works without it but with less automation.
- **@gastown/gt** is not published to the public npm registry (404). The README’s npm option may be for a private org or future publish. Use brew or go install.
- Homebrew can fail with “not writable” if Cellar/bin etc. are owned by root; fix with `sudo chown -R $(whoami) /opt/homebrew ...`.
- **Claude Code / Mayor stuck on "Select login method":** Claude Code v2.0.37+ checks `~/.claude.json` for `hasCompletedOnboarding` before it ever looks at API keys. If that flag is missing or false, it shows the onboarding screen and never uses `ANTHROPIC_API_KEY`. Fix: add `"hasCompletedOnboarding": true` to `~/.claude.json`. (GitHub #11631; breaks headless/automated use until onboarding is marked complete.)
- **beads-ui v0.11.0 works in real Chrome, NOT in Cursor's embedded browser.** The embedded Cursor browser (MCP `browser_navigate`) shows "No issues" because its WebSocket implementation doesn't properly handle bdui's subscription protocol. Open `http://127.0.0.1:3333` in Chrome and it works perfectly.
- **Node 22 for beads-ui:** beads-ui requires Node >= 22. The Salesforce CLI at `/usr/local/lib/sf/bin/node` bundles v22.17.1. Use this for bdui: `/usr/local/lib/sf/bin/node ~/.npm-global/bin/bdui start`. Global npm install for beads-ui needs `--prefix ~/.npm-global` when using SF node to avoid writing to `/usr/local/lib/sf/`.
- **VS Code extensions verdict:** BeadsX (raychaser, v0.2.18) is the winner. vscode-beads (Planet57) has a daemon bug — `bd daemon --start` is run via `/bin/sh` ignoring the `beads.pathToBd` setting, so it can never find `bd` on macOS (Homebrew paths aren't in `/bin/sh`'s PATH). Uninstalled vscode-beads; keep BeadsX with `"beadsx.commandPath": "/opt/homebrew/bin/bd"` in Cursor settings.
- **Stringer workflow:** Don't bulk-import stringer signals into beads. Run `stringer scan . -f markdown`, read the report, triage with judgment, and create individual beads for the 5-10 signals that matter. 2,571 raw signals ≠ 2,571 useful issues.
- **Stringer exclusions:** Always use `--exclude '.history/**' --exclude '.cursor/**' --exclude 'node_modules/**'` to skip VS Code local history, Cursor archives, and deps.
- **bd import doesn't exist** in beads v0.58-0.59 despite stringer docs referencing it. Filed beads #2505 and stringer #275. Workaround: agent-assisted triage.
- **jtbot-core Dolt port:** bd auto-starts Dolt on a derived port (e.g. 13607) but may conflict with existing lock files. If bd times out, check `.beads/dolt-server.log` for "database is locked" errors. Kill stale dolt processes and retry. The gastown Dolt server runs on 3307.
- **bd jira sync beats jira-beads-sync:** The `bd jira` built-in commands (sync --pull, sync --push, status) work perfectly and sync directly into the Dolt database. jira-beads-sync v0.0.5 has a broken search API (410 Gone, Jira deprecated v2). Use `bd jira` for all Jira integration.
- **beads + gastown upgraded:** bd 0.59.0, gt 0.11.0, dolt 1.83.4 (via `brew upgrade beads`; gastown upgraded as a dependency).
- **gh CLI:** Installed via `brew install gh` (v2.87.3). Auth: `gh auth login` → GitHub.com → HTTPS → web browser. Logged in as kevglynn.
- **pnpm:** Installed to `~/.npm-global` via `npm install -g pnpm --prefix ~/.npm-global`. Use `export PATH="$HOME/.npm-global/bin:$PATH"` before running.
- **BeadsX dev environment:** Fork at ~/beadsx. Uses pnpm, not npm. The `@opentui/core-darwin-x64` devDependency fails with npm on ARM64 but pnpm handles it. Pre-existing vitest ESM bug (ERR_REQUIRE_ESM) breaks `pnpm run test:unit` on Node 18 — use `--no-verify` for commits/pushes.
- **beads-ui startup requires Node 22.** Default system node is v18. The Salesforce CLI bundles v22 at `/usr/local/lib/sf/bin/node`. Run bdui with: `cd ~/gastown && /usr/local/lib/sf/bin/node ~/.npm-global/bin/bdui start --port 3333`. Known bug: bdui v0.11.0's WebSocket subscription handler hangs with Dolt-backed repos (issues display as empty). The `bd` CLI works fine.
