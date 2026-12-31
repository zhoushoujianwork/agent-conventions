---
name: agent-conventions
description: Best practice for one person developing with several AI agents (Claude Code, Codex, Antigravity, Gemini CLI). Git — main/dev/task-branch roles, one worktree per task, merge into dev, clean up worktrees and merged branches right away, release only on request. Agent files — AGENTS.md and .agents/skills are the real copies, Claude Code gets relative symlinks. Use when starting, finishing, merging, cleaning up or releasing work in a Git repository, when setting up agent instruction files or Skills, or when the user says clean, 收尾 or wrap up.
metadata:
  version: "0.3.3"
---

# agent-conventions

Simple rules so one person and several AI agents can share repositories without overwriting each other,
leaving debris, or keeping drifting copies of the same instructions. A repository's own `AGENTS.md`
wins where it is stricter (for example "merge into dev only through a PR").

## 1. Branches and worktrees

| Branch | Holds | Rule |
|---|---|---|
| `main` | released code | never develop here; release builds come only from a pushed, clean `main` commit |
| `dev` | integration | every change enters here first; keep the main checkout current with `origin/dev` and preserve any local-only commits and work in progress |
| `<type>/<task>` | one task | `feat/`, `fix/`, `docs/`, `chore/`; one task = one branch = one worktree |
| `vX.Y.Z` tag | a release | annotated tag on `main`; the release counts only when its assets are verified |

No `dev` branch in the repository? Use the default branch instead. Do not invent a branch scheme.
The examples use `origin/dev`. If the integration branch tracks a different remote, use its configured remote and upstream throughout.

**Local development**

Decide the merge route and delivery policy separately. For local development, integrate directly into `dev` when permitted. Use a PR when requested or required by repository policy, review gates or branch protection. Keep required CI in either route.

A project can reserve PRs and application builds for releases to `main`. In this mode, run focused checks, integrate and push `dev`, verify the remote SHA and clean up. Skip the Dev queue, packaging, installation and restart. If an existing watcher builds on push, apply the project's pause control before pushing and verify the hold. For a lasting policy change, update the project instructions and the effective service configuration together. Keep release authorization intact.

**Task lifecycle**

1. **Start:** `git fetch origin && git worktree add -b fix/<task> ../<repo>-wt-<task> origin/dev`. Never start from an unfetched local `dev`.
2. **Develop** in that task branch and worktree only, even for a one-line fix or documentation change. Reserve the primary checkout for integration on `dev`. Keep it on that branch during builds and releases. Use a separate checkout for release operations on `main`.
   - Make small commits, one thing each.
   - Verify every locally developed change on the local machine. Run relevant local checks and record the result. Compile test targets as needed. A passing remote CI run does not satisfy the local verification requirement. Use the repository's local install and acceptance procedures when the task calls for them, and report any local checks that remain blocked.
   - Stage named files; never `git add -A` / `git add .`.
3. **Merge:**
   - Fetch the integration upstream. Rebase an unshared task branch when the upstream has moved. Use interactive rebase to drop inspected accidental commits on an unshared branch. For a shared branch that needs conflict resolution, merge the upstream into the task branch and resolve conflicts there.
   - Re-run the relevant checks. When repository rules allow local integration, fast-forward local `dev` to its upstream, then merge the original task branch. Use `git merge --ff-only <task-branch>` for an unshared branch and ordinary `git merge <task-branch>` for a shared branch to preserve its history.
   - Follow required PR and branch protection rules. Prefer a merge that preserves task commits when allowed. Reserve cherry-pick and squash for cases that need those strategies. Push and verify the upstream integration revision before cleanup.
   - After a PR lands in `dev`, fetch the integration remote and update the main checkout's local `dev` in the same turn. Fast-forward when possible and verify that the fetched upstream tip is an ancestor of local `dev`. If the branch has diverged, preserve local-only commits and uncommitted work, then integrate the upstream changes under the repository's rules. Report a blocker if the checkout cannot be updated safely.
   - If the project has enabled delivery for the integration branch, follow the handoff below after verifying the upstream revision. This applies to both direct pushes and merged PRs.
   - Report "merged into dev at `<rev>`, waiting for release", never "released".
4. **Clean up in the same turn:**
   ```bash
   git worktree remove ../<repo>-wt-<task>
   git branch -d fix/<task>
   git push origin --delete fix/<task>  # If the task branch exists on the remote
   git worktree prune
   ```
   Remove a worktree only when all four hold:
   - no uncommitted or untracked files
   - no process uses it (`lsof +D`)
   - the task branch tip is an ancestor of the verified upstream integration branch
   - no stash belongs to it

   Delete the original task branch after the worktree is removed. If a required squash or cherry-pick changed the commit IDs, verify patch equivalence and inspect any remaining commits before cleanup. If `git branch -d` refuses, keep the local branch and its remote counterpart until the user authorizes deletion and a backup has been verified.

   Outside a release sweep, list other sessions' leftovers and failed checks for the user.
5. **Release** only when the user names a version:
   1. Before cutting the release, run both checks in §3 for the **entire project**. Inventory all task worktrees (including older sessions), local and remote task branches and project PRs targeting integration. Match each PR to its branch and current head. Check merged, closed and open PRs, including PRs without a local checkout.
   2. Review outstanding diffs against the fetched integration tip. Verify squash or cherry-pick equivalents by content. For finished, in-scope changes, run local checks and integrate through the existing PR or create a project PR when required. Respect approvals, CI and branch protection. Never reopen rejected work or merge drafts, unrelated changes or unresolved conflicts just to empty the list.
   3. Fetch again and sync the main checkout. Remove every verified, inactive, integrated task worktree and its merged branches under step 4, even from earlier sessions. Verify the remote head has no additional commits before deleting it. Preserve active work and stashes. **One task worktree with uncommitted changes may remain** outside the release. Never discard, stash or commit unfinished work to meet the limit.
   4. Re-run the inventory before building. If more than one dirty task worktree remains, an intended change is blocked, or other task worktrees cannot be safely cleared, preserve them and resolve the exceptions with the user before publishing. Report any retained paths, PRs and reasons.
   5. Promote verified integration to `main` through the project's release PR or other required review process and verify the remote commit. Build from its clean revision using the project’s release process, including the local handoff below if enabled. Tag and publish only within the authorized scope. Verify the assets and report the final worktree and PR status.

**Working beside other agents**
- One writer per set of files at a time; preserve other sessions' active worktrees. The release sweep covers inactive leftovers.
- Before merging into `dev`, check whether it moved since your base.
- No `git reset --hard`, no force push, no rewriting shared history unless the user asks for exactly that.
- Shared builds and installs must use the verified, pushed integration or release commit. Use a clean checkout or a temporary read-only snapshot pinned to that commit. Keep build outputs separate. Never package a task worktree or cherry-pick just your changes for shared delivery.
- Fetch the configured upstream before building and again before installation. For Dev, deliver the latest integration tip including changes from other tasks. If the tip advances, discard the stale build and let the designated builder handle the new tip. For a release, stop on a commit or version mismatch.

**Optional local delivery**

- Check the enabled channel and the effective local configuration. A release service or a PR requirement alone does not enable Dev delivery. Other repositories retain their existing procedures. Honor a user request to pause delivery or keep work local.
- After successful checks and remote verification, use the project's notification command from the primary checkout or verify its automatic trigger. Confirm queue acceptance or a documented skip. The local service owns packaging and installation. Do not run a competing build, restart the app from a task agent or retry a superseded request.
- For an enabled desktop project, follow `deskloop` and the project rules for scheduling, signing, installation, rollback and verification. An ordinary `main` push never authorizes a release. Only request release delivery for an explicitly authorized version at the verified `main` commit. Local installation and external publishing have separate scopes.
- Keep Git cleanup independent of queued work. Report the verified merge SHA and delivery status separately. If the user requested delivery, verify the installed revision and running app before reporting success. Report handoff failures without undoing a verified merge.

## 2. Agent files: one real copy, links for the rest

| Tool | Project instructions | Project Skills |
|---|---|---|
| Codex | `AGENTS.md` | `.agents/skills/` |
| Antigravity | `AGENTS.md` | `.agents/skills/` |
| Gemini CLI | `GEMINI.md` | `.agents/skills/` |
| Claude Code | `CLAUDE.md` (`AGENTS.md` only when no `CLAUDE.md` exists up the tree) | `.claude/skills/` only |

(Checked against the official docs, 2026-11.)

- Real copies: `AGENTS.md` (root and any subfolder) and `.agents/skills/<name>/SKILL.md`.
- Links, relative and committed: `CLAUDE.md -> AGENTS.md` beside every `AGENTS.md`, and `.claude/skills -> ../.agents/skills`. Add `GEMINI.md -> AGENTS.md` only if Gemini CLI is still used.
- Edit only the real copies. Notes for one tool go in a section of `AGENTS.md`, not in a separate file.
- Link the `skills` subfolder, never a whole tool folder. Each tool's own settings (`.claude/settings.json`, `.codex/config.toml` …) stay real files.
- A real `CLAUDE.md` or `.claude/skills` that differs from the real copy is a conflict for a person to merge; never overwrite it.
- Windows: Git needs `core.symlinks=true`. Fix that setting instead of replacing links with copies.

## 3. "clean" / "收尾" / "wrap up"

Run both read-only checks from this Skill's `scripts/` folder (installed at `~/.agents/skills/agent-conventions/`) and report them together:

```bash
scripts/wt-status.sh -C <repo> --fetch      # worktrees and branches: REMOVABLE / KEEP / LONG-LIVED
scripts/agents-layout.sh -C <repo>          # agent files: OK / MISSING / DUPLICATE / ADOPT / CONFLICT / BROKEN
```

For an integration remote other than `origin`, fetch it separately and run `wt-status.sh` with `--base <upstream>` in place of `--fetch`.

Then act only on what is safe:
- During a release follow §1 step 5. Otherwise remove the `REMOVABLE` items that are yours, using the commands the report prints.
- Fix `MISSING`, `DUPLICATE` and `ADOPT` items with `agents-layout.sh --apply`, on a task branch.
- List everything else (`KEEP`, `CONFLICT`, `BROKEN`, other sessions' items) for the user.

**Done means:**
- the change is merged into `dev` and its revision is noted, with the remote push verified when authorized
- my worktree and task branch are gone
- the main checkout is on `dev` and includes the verified `origin/dev` tip, with pre-existing local work preserved
- locally developed changes have local verification results or a specific blocker
- leftovers are listed for the user
