# Installing Engineering Skills

Engineering Skills is a set of reusable [Agent Skills](https://agentskills.io). It is not an MCP server, so there is nothing to run or register in `mcpServers`.

## Moving from sdd-flow

Before installing Engineering Skills, uninstall the old plugin or remove the old script installation using the [uninstall instructions](#uninstall) with `.sdd-flow-manifest`. Check the listed paths for local edits first. The new installer uses a separate manifest and leaves old skill names in place if you skip this step. Keep your project's `.spec/` folder. Plans, execution history, and `SDD-Task:` commit trailers keep their existing format.

| Previous command | Current command |
|---|---|
| `/sdd` | `/deliver` |
| `/sdd-design` | `/design` |
| `/sdd-plan` | `/plan` |
| `/sdd-implement` | `/implement` |
| `/sdd-debug` | `/diagnose` |
| `/sdd-code-review` | `/code-review` |
| `/sdd-acceptance-review` | `/verify` |

`/mini-sdd` has been retired. To review a change without an automatic fix round, run the standalone skills individually. The names `/sharp-me`, `/writing-agents`, and `/writing-humans` are unchanged.

## Quick install

Back up any existing skills that share a name with [these skills](./README.md#standalone-skills) or `deliver`. The installer replaces matching folders.

**macOS / Linux / WSL / git-bash**

```bash
curl -fsSL https://raw.githubusercontent.com/nushey/engineering-skills/main/scripts/install.sh | bash
```

**Windows (PowerShell 5.1 or 7+)**

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/nushey/engineering-skills/main/scripts/install.ps1)))
```

The wizard asks for:

1. **Scope:** global (every project) or local (current project).
2. **Clients:** select with ↑↓ and Space, then press Enter.

Clients sharing a folder (like `.agents/skills`) are grouped and written once. `[detected]` marks installed clients; `[plugin installed]` marks clients that already have the native plugin (installing via script too is allowed).

To inspect before running, clone and run locally (skips network):

```bash
git clone https://github.com/nushey/engineering-skills
bash engineering-skills/scripts/install.sh   # or .\engineering-skills\scripts\install.ps1
```

## Native plugins

| Client | Command |
|--------|---------|
| Claude Code | `/plugin marketplace add nushey/engineering-skills`, then `/plugin install engineering-skills@engineering-skills` |
| Gemini CLI | `gemini extensions install https://github.com/nushey/engineering-skills` |
| Cursor | Customize → Rules → Add Rule → Remote Rule (GitHub), pointing at `https://github.com/nushey/engineering-skills` |
| Others | `npx skills add nushey/engineering-skills` (skills only) |

For Codex, use the Quick install wizard and select Codex.

## Without the wizard

Pass client and scope flags directly (useful in CI):

```bash
curl -fsSL https://raw.githubusercontent.com/nushey/engineering-skills/main/scripts/install.sh \
  | bash -s -- --client cursor,codex --global
```

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/nushey/engineering-skills/main/scripts/install.ps1))) -Client cursor,codex -Global
```

| Flag (bash) | PowerShell | Meaning |
|-------------|------------|---------|
| `--client`, `-c` | `-Client` | Comma-separated client names, or `all`. |
| `--global`, `-g` | `-Global` | Install for your user (every project). |
| `--local`, `-l` | `-Local` | Install in the current directory. |
| `--target`, `-t` | `-Target` | Install in another directory (ignored with `--global`). |

`--global` and `--local` can't be combined. With only `--client`, the installer prompts for scope (or defaults to local without a terminal).

Client names: `claude`, `gemini`, `codex`, `opencode`, `kilo`, `cursor`, `windsurf` (alias `devin`), `antigravity`, `copilot`, `universal`.

## Where files go

| Client | Skills (local / global) |
|--------|-------------------------|
| `claude` | `.claude/skills/` / `~/.claude/skills/` ([Claude Code](https://code.claude.com/docs/en/skills)) |
| `gemini` | `.agents/skills/` / `~/.gemini/skills/` ([Gemini CLI](https://geminicli.com/docs/cli/skills/)) |
| `codex` | `.agents/skills/` / `~/.agents/skills/` ([Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)) |
| `opencode` | `.agents/skills/` / `~/.config/opencode/skills/` ([OpenCode](https://opencode.ai/docs/skills/)) |
| `kilo` | `.agents/skills/` / `~/.kilo/skills/` ([Kilo](https://kilo.ai/docs/customize/skills)) |
| `cursor` | `.agents/skills/` / `~/.cursor/skills/` ([Cursor](https://cursor.com/docs/skills)) |
| `windsurf` | `.devin/skills/` / `~/.config/devin/skills/` on macOS/Linux or `%APPDATA%\devin\skills\` on Windows ([Devin](https://docs.devin.ai/cli/extensibility/skills/overview.md#where-skills-live)) |
| `antigravity` | `.agents/skills/` / `~/.gemini/config/skills/` and `~/.gemini/antigravity-cli/skills/` ([Antigravity](https://antigravity.google/docs/skills/)) |
| `copilot` | `.github/skills/` / `~/.copilot/skills/` ([GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)) |
| `universal` | `.agents/skills/` / `~/.agents/skills/` |

Notes:

- `~` is your user home. A global Codex install in Windows PowerShell writes to `$HOME\.agents\skills\` (typically `%USERPROFILE%\.agents\skills\`).
- `$CLAUDE_CONFIG_DIR` overrides the Claude Code global destination. `$XDG_CONFIG_HOME` overrides `~/.config` for OpenCode and for Devin on macOS/Linux. The installer uses `$CODEX_HOME` to check for a Codex plugin and clean up retired agents.
- Local Windsurf/Devin installs also write `.devin/rules/engineering-skills.md` and `.windsurfrules`. Turn on **Subagents (Preview)** in settings for isolated subagents.
- `universal` covers any other Agent Skills client (Cline, Roo Code, Goose, Amp, Zed, etc.).

## Before using `/deliver`

- `AGENTS.md` is optional. The workflow follows existing project instructions and never creates or modifies that file.
- Work in a git repository with at least one commit. No remote or GitHub CLI is needed.
- Use a client that supports isolated reviewers. The workflow can also delegate independent implementation work in parallel. No registered subagent roles are needed.

## Updating

Run the same install command again. It replaces what it installed before and keeps files whose content hasn't changed. It also removes the role subagents that 0.10.x and earlier installed, but only the ones listed in their folder's `.sdd-flow-manifest`.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `--client is required in non-interactive mode` | Pass `--client <name>`, or run in a terminal for the wizard. |
| Skills don't show up | Restart the client so it rescans skill folders. |
| `/deliver` can't resume a spec that has `scope.md` and `tasks/` | Specs in that format aren't migrated. Finish them with 0.10.x, as described in [Upgrading from 0.10.x](./README.md#upgrading-from-010x). |
| `replacing these paths, which differ from engineering-skills and were not installed by it` | A same-named file already existed; back it up if needed. |
| `the cache at ... was cloned from ..., not ...` | Cache points to another `--source`; delete it or set `ENGINEERING_SKILLS_CACHE`. |
| `git fetch/checkout/clone failed; nothing was installed` | Fix network or local cache changes and retry. |
| Installed in the wrong project | Pass `--target <dir>` (bash) or `-Target <dir>` (PowerShell). |
| Want to push or open a PR | Publish separately. `/deliver` ends with local commits. |

## Uninstall

Each target folder contains a `.engineering-skills-manifest` listing what was installed. Delete those paths and the manifest while keeping the folder intact (it may hold other skills).

Example for a local `.agents/skills/` install:

```bash
cd .agents/skills
xargs rm -rf < .engineering-skills-manifest && rm .engineering-skills-manifest
```

Repeat for every folder in [Where files go](#where-files-go) with a manifest (local Windsurf/Devin also writes manifests in `.devin/rules/` and the project root). On Windows, use `Remove-Item` on the listed paths.
