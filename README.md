# agent-conventions

_Formerly `branch-flow`; old GitHub URLs redirect here._

One small Agent Skill, **`agent-conventions`**, with the best practice for **one person developing with
several AI coding agents** (Claude Code, Codex, Antigravity, Gemini CLI …) in the same repositories.
The rules are in [`skills/agent-conventions/SKILL.md`](skills/agent-conventions/SKILL.md).

**Git**
- `main` holds releases and `dev` integrates.
- Every task gets its own branch **and worktree** from `origin/dev`, including small fixes. Keep the primary checkout on `dev` for integration.
- Local development can reserve PRs and application builds for releases to `main`. Run focused checks and push directly to `dev` where permitted. Required reviews and CI still apply.
- Projects can opt into a local delivery queue. After verifying the remote merge, notify the project’s service and report delivery status separately. The service can build from a read-only snapshot of the verified commit. A push to `main` alone never authorizes a release.
- Finished work is merged into `dev` and reported as "merged, waiting for release", never "released".
- The task's worktree and branch are **removed in the same turn**, after four safety checks.
- Releases happen only when a person names a version: `dev` → `main` → annotated tag → verified assets.
- Before release, review all project worktrees and PRs, integrate ready changes, and clean up merged tasks across sessions. One unfinished worktree may remain. Preserve and report any additional blockers before publishing.

**Agent files**
- `AGENTS.md` and `.agents/skills/` are the real files; Codex, Antigravity and Gemini CLI read them directly.
- Claude Code gets relative symlinks: `CLAUDE.md -> AGENTS.md` and `.claude/skills -> ../.agents/skills`.
- Each tool's own settings stay real files and are never linked.

**Clean-up:** say **clean**, **收尾** or **wrap up** in a repository and the agent runs both checks and reports
what is left over and what is out of place. A repository's own `AGENTS.md` overrides these rules where it is stricter.

## Install

macOS / Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/zhoushoujianwork/agent-conventions/main/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/zhoushoujianwork/agent-conventions/main/install.ps1 | iex
```

The real copy goes to `~/.agents/skills/agent-conventions`. Tools that need their own folder get a link (copies on Windows):

| Tool | Reads Skills from |
|---|---|
| Codex | `~/.agents/skills` (directly) |
| Gemini CLI | `~/.agents/skills` (directly) |
| Antigravity | `~/.gemini/config/skills` (link), legacy `~/.gemini/antigravity/skills` (link) |
| Claude Code | `~/.claude/skills` (link) |

Options for `install.sh`:
- `--ref v0.3.3` pins a release instead of `main`.
- `--only claude,agy` limits which tools get links.
- `--copy` installs copies instead of links.
- `--dry-run` shows what would happen.
- `--uninstall` removes everything it installed.

The installer never touches a folder it did not create. Upgrading from v0.1/v0.2 removes the old
`branch-flow` and `agents-layout` installs, and the extra `~/.codex/skills` / `~/.gemini/skills` links.

## The two checks

```bash
~/.agents/skills/agent-conventions/scripts/wt-status.sh -C path/to/repo [--fetch]
~/.agents/skills/agent-conventions/scripts/agents-layout.sh -C path/to/repo [--apply]
```

**`wt-status.sh`** labels every worktree and task branch:

| Label | Meaning |
|---|---|
| `REMOVABLE` | Clean, contained in `origin/dev`, no stash, not in use. |
| `KEEP` | Fails a check; the reason is shown. |
| `LONG-LIVED` | `main` or `dev`. |

It prints the exact commands for the removable items and deletes nothing itself.

**`agents-layout.sh`** labels every instruction file and Skill folder:

| Label | Meaning | `--apply` |
|---|---|---|
| `OK` | Already correct. | — |
| `MISSING` | A link is missing. | creates the link |
| `DUPLICATE` | An identical copy instead of a link. | replaces it with a link |
| `ADOPT` | `CLAUDE.md` or `.claude/skills` is the only copy. | moves it to `AGENTS.md` / `.agents/skills` and links back |
| `CONFLICT` | Content differs, or the wrong thing is linked. | never touched; needs a person |
| `BROKEN` | The link points nowhere. | never touched; needs a person |

Where each tool looks was checked against the official docs in 2026-11; see the table in
[`SKILL.md`](skills/agent-conventions/SKILL.md).

## Development

This repository follows its own rules: work on a task branch from `dev`, merge into `dev`, release from `main` with a tag.

```bash
bash tests/run.sh
```

MIT licensed.

---

**中文简介**：一个给“个人 + 多个 AI Agent”工程开发用的最佳实践 Skill，叫 `agent-conventions`。
- **Git**：`main` 放发布，`dev` 做集成；每个任务用独立分支和 worktree，合入 `dev` 后同一轮回收；只有人指定版本时才发布。发版前盘点全项目 worktree 和 PR，合并符合条件的改动，清理已合入的任务分支和工作树。可保留一个有未提交改动的工作树，其他阻塞先保留并说明，解决后再发布。
- **本地开发**：项目可以只在向 `main` 发版时提 PR 和构建应用。日常检查通过后直接合入并推送 `dev`，核对远端后清理。分支保护、必需评审和 CI 仍须遵守。
- **本机交付**：主工作区固定在 `dev` 做集成，小修复也用独立分支和工作树。项目显式启用 Dev 交付后，核对远端合并提交，再通知本机队列。交付服务从固定提交的只读快照构建，合并结果和安装状态分别报告。正式版仍须明确授权具体版本。
- **Agent 文件**：`AGENTS.md` 和 `.agents/skills` 是唯一真实副本，Claude Code 用相对软链接入。
- **收尾**：在仓库里说“clean”“收尾”或“wrap up”时，同时运行两项检查。
