<h1 align="center">Engineering Skills</h1>

<p align="center">
  <strong>Practical software engineering skills for coding agents.</strong>
</p>

<p align="center">
  <a href="https://agentskills.io">agentskills.io</a>-compliant skills pack · no server to run
</p>

---

Use any standalone skill on its own, or run `/deliver` to coordinate a larger change from idea to reviewed implementation. The skills follow project instructions such as `AGENTS.md` or `CLAUDE.md` and learn conventions from existing code and tests. Changes stay local.

## Standalone skills

| Command | What it does |
|---------|--------------|
| `/sharp-me <idea>` | Questions and refines an idea until it is well defined. Saves `brief.md`. |
| `/design <request>` | Defines architecture, module boundaries, infrastructure and standards before planning. Saves `design.md`. |
| `/plan <request>` | Adapts the plan to the change and explains how to verify each outcome. Saves `plan.md` without touching code. |
| `/diagnose <issue>` | Finds and proves the root cause of a failure. Saves `diagnosis.md`. |
| `/implement <plan>` | Implements a plan, in full or in part, and logs progress in `history.md`. Commits only when a calling skill asks it to. |
| `/code-review <request>` | Reviews code quality, tests, conventions, bugs, security and data integrity. Saves `code-review.md`. |
| `/verify <request>` | Checks requirements and established business rules, and flags business decisions made without agreement. Saves `acceptance-review.md`. |
| `/writing-agents <request or text>` | Writes or improves instructions for agents without changing their behavior. |
| `/writing-humans <request or text>` | Writes or improves text for people without changing its meaning. |

You can combine skills as needed. For example, use `/diagnose` to investigate a bug, `/plan` to plan the fix, and `/implement` to execute the plan. For new architecture, use `/design` before `/plan`. These skills share files under `.spec/<name>/`. Standalone reviews leave code untouched. They use a fresh reviewer when the session contains implementation work or conclusions, and disclose any lack of isolation. The writing skills can also activate automatically during writing tasks.

## Install

If you already use sdd-flow, [remove the old installation first](./INSTALL.md#moving-from-sdd-flow). Back up any unrelated skills with matching names, such as `plan` or `verify`. The installer replaces those folders.

**macOS / Linux / WSL / git-bash**

```bash
curl -fsSL https://raw.githubusercontent.com/nushey/engineering-skills/main/scripts/install.sh | bash
```

**Windows (PowerShell)**

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/nushey/engineering-skills/main/scripts/install.ps1)))
```

The installer asks whether to install for the current project or for your user, and which clients to set up: Claude Code, Gemini CLI, Codex, Opencode, Kilo Code, Cursor, Windsurf/Devin, Antigravity, GitHub Copilot, or any other Agent Skills client.

For Codex, use the installer above and select Codex.

You can also use the native plugins for these clients:

- **Claude Code:** `/plugin marketplace add nushey/engineering-skills`, then `/plugin install engineering-skills@engineering-skills`
- **Gemini CLI:** `gemini extensions install https://github.com/nushey/engineering-skills`

[INSTALL.md](./INSTALL.md) covers flags, install paths, troubleshooting, and uninstalling.

## How `/deliver` works

Start this workflow explicitly with `/deliver <feature>` or ask the agent to run the `deliver` skill by name. It requires a Git repository with at least one commit. Both reviews need a client that supports isolated subagents. No registered subagent roles are required, so a `universal` install also works.

1. **Setup**: creates the `feature/<slug>` branch and saves the base commit in `.spec/<slug>/history.md`.
2. **Refine**: if the idea has no clear outcome or scope, and there is no `brief.md` or `diagnosis.md` yet, `sharp-me` refines it into `brief.md`.
3. **Plan**: `deliver` requests a structured plan with numbered tasks, affected files, dependencies, and a verification check for each acceptance criterion. You approve the plan before implementation. On resume, `deliver` reuses the recorded approval if the plan is unchanged.
4. **Implement**: `implement` groups tasks and chooses whether to work directly or delegate. Independent groups can run in parallel. Tasks that change the same files or depend on each other run in order. Each task gets a commit with an `SDD-Task:` trailer so an interrupted run can resume.
5. **Review**: two isolated reviewers inspect the same commit range. `verify` checks the commits since the base commit against the approved plan and any available original request, ticket and acceptance criteria. `code-review` checks technical quality.
6. **Fix**: you decide whether to keep or align each flagged business decision. Unmet criteria, Critical or High findings other than kept decisions, and decisions you choose to align trigger up to three rounds of fixes and reviews. Follow-up reviews verify prior findings and fix commits rather than re-auditing untouched code from scratch. Unverified criteria appear in the report without triggering a round.
7. **Close**: commits `.spec/<slug>/` unless git ignores it, and reports the results.

Where supported, `deliver` selects the model and effort for each group and review based on the work and its risks. Your instructions take precedence.

## Upgrading from 0.10.x

Version 0.11.0 replaced the old `/sdd` pipeline (`intake.md`, `scope.md`, `design.md`, `tasks/`, `tasks.index.md`) and its role subagents with a single plan and execution history. A spec started in the old format can't be resumed with the new version. Finish it with sdd-flow 0.10.x, for example by installing the last 0.10 release:

```bash
git clone --branch v0.10.6 https://github.com/nushey/engineering-skills
bash engineering-skills/scripts/install.sh
```

The new installer removes the role subagents that earlier versions installed (`sdd-init`, `sdd-tech-lead`, `sdd-developer`, `sdd-verifier`, and `mini-sdd-developer`), but only from folders whose `.sdd-flow-manifest` lists them.

## License

MIT
