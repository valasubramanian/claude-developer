# 13 — Scenarios & Practice Questions

Answer first, then expand the answer.

## Part A — Multiple choice

**1.** A team's CLAUDE.md says "Always run `eslint --fix` after editing." Claude sometimes skips it. Best fix?
A) Put it in bold caps B) Add a PostToolUse hook on Edit|Write C) Create a skill D) Create a subagent
<details><summary>Answer</summary>B — hooks are deterministic; CLAUDE.md is advisory.</details>

**2.** User settings `allow: Read(./.env)`; project settings `deny: Read(./.env)`. Result?
A) Allowed (user wins) B) Denied C) Prompt D) Error
<details><summary>Answer</summary>B — deny always beats allow (and project > user anyway).</details>

**3.** Which loads only when relevant files are touched?
A) Root CLAUDE.md B) Unscoped rule C) Path-scoped rule (`paths:`) D) Managed settings
<details><summary>Answer</summary>C.</details>

**4.** A hook script exits with code 1 on a PreToolUse. What happens?
A) Tool blocked B) Non-blocking error; tool proceeds C) Session ends D) Claude retries
<details><summary>Answer</summary>B — only exit 2 (or JSON deny) blocks.</details>

**5.** You need to explore 300 files without filling the main context. Best?
A) `/compact` repeatedly B) Skill C) Subagent (Explore) D) Rule
<details><summary>Answer</summary>C — separate context; only summary returns.</details>

**6.** Which command restores files to an earlier point?
A) `/clear` B) `/compact` C) `/rewind` D) `/resume`
<details><summary>Answer</summary>C. Caveat: Bash-made changes untracked.</details>

**7.** CI job runs `claude -p "fix lint"` and Claude can't edit. Why?
A) No TTY B) Edits need pre-authorization in headless; set `--allowedTools`/permission mode C) -p is read-only always D) Needs `--verbose`
<details><summary>Answer</summary>B.</details>

**8.** Need live per-event output for a custom UI from headless Claude.
A) `--output-format text` B) `json` C) `stream-json` D) `--verbose` alone
<details><summary>Answer</summary>C.</details>

**9.** Share a skill + hook + MCP config with 30 repos with versioning.
A) Copy `.claude/` B) Plugin via marketplace C) Managed CLAUDE.md D) Rules
<details><summary>Answer</summary>B.</details>

**10.** Skill never triggers though SKILL.md is correct. Most likely cause?
A) Missing `tools:` B) Vague `description` C) Too many scripts D) Name uppercase
<details><summary>Answer</summary>B — description is the discovery trigger.</details>

**11.** Which scope can a user NOT override?
A) User settings B) Local project C) Managed settings D) Project settings
<details><summary>Answer</summary>C.</details>

**12.** Subagent A needs to delegate part of its job to subagent B. Possible?
<details><summary>Answer</summary>No — subagents can't spawn subagents; have the main agent orchestrate.</details>

**13.** Which is personal & per-project & not committed?
A) `.claude/settings.json` B) `~/.claude/CLAUDE.md` C) `CLAUDE.local.md` D) `.claude/rules/x.md`
<details><summary>Answer</summary>C (and `settings.local.json`).</details>

**14.** Web session can't see your `~/.claude/skills`. Why?
<details><summary>Answer</summary>Cloud sandbox: only repo contents (committed `.claude/`, CLAUDE.md) are available.</details>

**15.** Difference between `/clear` and `/compact`?
<details><summary>Answer</summary>Clear discards context entirely; compact replaces history with a summary (optionally focused).</details>

## Part B — Scenario analysis (write your answer, then compare)

**S1. Release process.** Monthly, 8 steps: gather merged PRs, categorize, draft notes from a template, validate links via script, open PR. Any dev should trigger it; Claude should also recognize "prepare release notes".
→ *Skill* (`release-notes/` with template + validate script) in `.claude/skills/`; optional thin `/release-notes` command is unnecessary since skills are invokable. Share via git (single repo) or plugin (many).

**S2. Compliance.** Auditors require that no dev session ever reads `secrets/` or runs `curl`, and that formatting be enforced.
→ Managed settings `deny` (Read(secrets/**), Bash(curl:*)); formatting via PostToolUse hook (managed or project). Not CLAUDE.md.

**S3. Context bloat.** Sessions on a monorepo degrade after ~30 minutes; Claude greps whole services.
→ Delegate exploration to Explore subagents; split CLAUDE.md per module; `/clear` between tasks; `/compact` with focus; path-scoped rules.

**S4. Unattended PR reviewer.** Review every PR, post comments, never modify code.
→ GitHub Actions + headless `claude -p`, allowedTools read-only + `gh pr comment`, `--max-turns`, ephemeral runner; or a read-only `code-reviewer` subagent for local use.

**S5. Onboarding.** New hires must get conventions, commands, and tooling with zero setup.
→ Commit CLAUDE.md + `.claude/` (rules, skills, commands, settings); plugin + `enabledPlugins` for shared tooling; `/init` for new repos.

**S6. Risky refactor.** Want to try two approaches to a refactor and compare.
→ `/branch` (or two worktree sessions); `/rewind` if abandoned; commit before starting.

**S7. Debug "my config isn't applying."** Local `settings.json` has `allow` but Claude still prompts.
→ Check precedence (managed/local override), a `deny`/`ask` match first, rule syntax (`Bash(npm test:*)`), run `/permissions`, `/status`, `/doctor`; restart if hooks.

**S8. Migration job overnight.** 500 files mechanical change in container.
→ Headless with `--permission-mode bypassPermissions`/auto *inside disposable container*, `--max-turns`, git branch, `stream-json` logging; verify via tests.

**S9. Pick the mechanism (quick fire).**
| Need | Mechanism |
|---|---|
| Block `git push --force` | Hook (PreToolUse) / deny rule |
| "We use Prisma, never raw SQL" | Rule (path-scoped) |
| `/fix-issue 123` | Command |
| Parallel codebase research | Subagents |
| Jira access | MCP |
| Template-driven report with script | Skill |
| Ship all to 20 repos | Plugin |
| Notify me on Slack when Claude waits | Notification hook |

## Part C — Troubleshooting checklist
1. Instruction ignored? → Is it critical (→hook)? Too long/contradictory CLAUDE.md? Is the right file actually loaded (`/memory`)?
2. Skill/agent not firing? → description, location, name, restart.
3. Prompt storms? → allowlist in settings, acceptEdits/auto, sandbox.
4. Hook not blocking? → exit code 2 vs 1, event (Pre vs Post), matcher regex, script executable bit, JSON parse (`jq`).
5. Headless failing? → permissions pre-authorized, API key env, `--max-turns`, working dir.
6. Plugin not found? → structure at root, `plugin.json` valid, marketplace added, version bumped.
