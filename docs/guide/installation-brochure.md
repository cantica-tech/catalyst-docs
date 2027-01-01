---
title: Installation brochure
classification: Public
---

## What catalyst gives you

catalyst gives your coding agent one traceable structure: rules grouped in domains, work that traces to those rules,
and a signed journal of every change, with who made it, why, and the content before and after. It all lives in a
**criterion** outside your project, in `~/.catalyst/projects/<name>/criterion`. Your repository gains one file,
`catalyst.toml`. A check at the end of each agent turn stops the turn while the session has broken a rule.

Two laws shape the whole install:

- **L3, assent before push:** nothing leaves your machine, and no commit lands in your project, without your explicit
  yes.
- **L8, installed only when asked:** catalyst installs, syncs and shares only when you ask. Reading catalyst never
  installs it.

!!! note "Current releases (2026-12-27)"
    kernel and CLI **0.141.0** · software-engineering module **5.2.0** · knowledge-base module **0.11.0** ·
    catalyst UI (VS Code extension) **0.97.0**

## What you need

| Prerequisite | Why | Check |
|---|---|---|
| **Python 3.13** or later | runs `catalyst.pyz` and builds its runtime | `python3 --version` |
| **git**, with `user.name` set | the criterion is a git repository | `git config user.name` |
| **gh**, logged in | optional: GitHub-hosted criteria, `catalyst criterion push`, pull requests | `gh auth status` |
| **An agent** | Claude Code, GitHub Copilot or OpenAI Codex (below) | `claude --version`, `copilot --version`, `codex --version` |
| **A verified identity** | every signed write, `catalyst init` included | `catalyst identity whoami` |

Your identity comes from an identity provider, through catalyst-users. You can log in as a person with
`catalyst identity login`, or, when no one is logged in, catalyst signs as this machine's system account. Nothing is
installed without a verified identity. For a first run, start the local provider as shown in
[Getting started §1](02-getting-started.md#1-people-who-can-sign).

## Three steps, any agent

### 1. Get the CLI

Released builds live in the public distribution repository `cantica-tech/cantica-tech`, under `catalyst/`:

| What | Path in `cantica-tech/cantica-tech` |
|---|---|
| CLI (bundles the kernel) | `catalyst/kernel/v0.141.0/catalyst.pyz` |
| Kernel archive | `catalyst/kernel/v0.141.0/kernel-v0.141.0.zip` |
| software-engineering module | `catalyst/modules/software-engineering/v5.2.0/software-engineering-v5.2.0.zip` |
| knowledge-base module | `catalyst/modules/knowledge-base/v0.11.0/knowledge-base-v0.11.0.zip` |
| VS Code extension | `catalyst/vsix/v0.97.0/catalyst-host-vscode-v0.97.0.vsix` |

```sh
base=https://github.com/cantica-tech/cantica-tech/raw/main/catalyst
curl -LO "$base/kernel/v0.141.0/catalyst.pyz"
curl -LO "$base/modules/software-engineering/v5.2.0/software-engineering-v5.2.0.zip"
unzip -d catalyst-software-engineering software-engineering-v5.2.0.zip

python3 catalyst.pyz runtime install        # the runtime, and the launcher ~/.catalyst/bin/catalyst
export PATH="$HOME/.catalyst/bin:$PATH"     # add this to your shell profile
catalyst --version                          # catalyst 0.141.0
```

!!! tip "From source instead"
    Clone `cantica-tech/catalyst` and run `task build:cli`, which writes `dist/catalyst.pyz`.

### 2. Wire your agent, once per machine

```sh
catalyst agent install <agent-id>           # claude-code, copilot, vscode or codex
```

This registers catalyst's MCP server and its hooks in your **user-level** configuration, never in a project. The hooks
are a session-start hook and an end-of-turn check. Only catalyst's own entries change. A file that already held
settings of yours is backed up once as `<file>.before-catalyst`. `catalyst agent uninstall <agent-id>` takes the
entries out again.

### 3. Put a project under catalyst

From the project's root:

```sh
catalyst init --name shop --module software-engineering \
    --module-dir ../catalyst-software-engineering \
    --git-username <you> --rule-doc business-rules:br --agent <agent-id>
```

`init` first prints its **proposal** (the name, the module, who signs, the repository providers and the three
pull-request gates) and exits `3`. Read it, then re-run the same command with `--yes` to apply it. `init` writes
`catalyst.toml` into the project and commits nothing there.

!!! note
    Repeat `--rule-doc <file>:<prefix>` for each rule document. You can leave out `--module-dir` when the module is
    checked out as `catalyst-<module-id>` next to the project or to catalyst. A project cloned on another machine is
    readied with `catalyst open --agent <agent-id>`.

## Your agent

| | Claude Code | GitHub Copilot CLI | Copilot Chat in VS Code | OpenAI Codex |
|---|---|---|---|---|
| Agent id | `claude-code` | `copilot` | `copilot` + `vscode` | `codex` |
| Status | **supported and tested** | untested | untested | untested |
| Run a command | `/catalyst:check-rules` | ask for it by name, via the `command` tool | `/mcp.catalyst.check-rules` | ask for it by name, via the `command` tool |

!!! note "Support status"
    Only Claude Code is tested end to end. The Copilot and Codex paths are checked against each agent's
    documentation only. They are wired the same way, but expect rough edges, and please report them.

### Claude Code

```sh
catalyst agent install claude-code
```

- **MCP server:** registered through `claude mcp add --scope user catalyst -- ~/.catalyst/bin/catalyst mcp`.
- **Hooks:** `SessionStart` (`catalyst hook start --quiet`), `PostToolUse` after a file edit or, since 0.144.0, a
  shell command (`catalyst hook edit`; `PostToolUseFailure` for one that fails) and `Stop` (`catalyst hook stop`), all
  in `~/.claude/settings.json`.
- **Commands:** the project's commands are MCP prompts, for example `/catalyst:check-rules`.
- **Alternative:** the `agents/claude-code/plugin` directory of `cantica-tech/catalyst` does the same wiring as a
  Claude Code plugin.

### GitHub Copilot CLI

```sh
catalyst agent install copilot
```

- **MCP server:** `~/.copilot/mcp-config.json`.
- **Hooks:** `~/.copilot/hooks/catalyst.json`, with `sessionStart` (`catalyst hook start --format json`),
  `postToolUse` (`catalyst hook edit`, since 0.144.0) and `agentStop` (`catalyst hook stop --format json`).
- **Commands:** say *"run the catalyst command check-rules"*. Copilot calls the server's `command` tool and follows the
  procedure it returns, because Copilot's own slash commands take priority over `/check-rules`.
- `catalyst open --agent copilot` makes `catalyst agent run` and `catalyst task` hand work to `copilot -p`.

### Copilot Chat in VS Code

```sh
catalyst agent install copilot              # the hooks: VS Code's agent reads ~/.copilot/hooks too
catalyst agent install vscode               # the MCP server, in your VS Code user profile's mcp.json
code --install-extension CanticaTech.catalyst-host-vscode
```

- **`mcp.json`:** `~/Library/Application Support/Code/User/` on macOS, `~/.config/Code/User/` on Linux,
  `%APPDATA%\Code\User\` on Windows. Nothing goes into the workspace's `.vscode/`.
- **Commands:** in agent mode, type `/` and pick `/mcp.catalyst.check-rules`. VS Code may show it as
  `/catalyst.check-rules`.
- **The extension:** *Catalyst Studio* 0.97.0 (`CanticaTech.catalyst-host-vscode` on the Visual Studio Marketplace)
  adds a sidebar of your projects' rules and artifacts, the Studio dashboard, health diagnostics and an agent console.
  It needs catalyst 0.54.0 or later. Any write goes through catalyst, after you confirm it. The `.vsix` is also
  published in `cantica-tech/cantica-tech` under `catalyst/vsix/v0.97.0/`.

### OpenAI Codex

```sh
catalyst agent install codex
```

- **MCP server:** `[mcp_servers.catalyst]` in `config.toml`.
- **Hooks:** `Stop` (`catalyst hook stop --format json`) and a silent `SessionStart` (`catalyst hook start --quiet`)
  in `hooks.json`.
- Both files live in `$CODEX_HOME`, which defaults to `~/.codex`.
- **Commands:** Codex shows no MCP prompts. Type `/check-rules` or ask for the command by name, and Codex calls the
  server's `command` tool.
- Keep your own approval mode. catalyst never asks for a mode that bypasses approvals.

## Check it worked

!!! tip "Five checks"
    ```sh
    catalyst --version             # catalyst 0.141.0
    catalyst agent status          # your agent shows "installed"
    catalyst identity whoami       # who signs: you, or the system account
    catalyst where                 # from the project root: catalyst.toml and its criterion
    catalyst check                 # the project's rules check; exit 0 when it passes
    ```
    Then, in your agent, run **check-rules** (`/catalyst:check-rules` in Claude Code). In Claude Code,
    `claude mcp list` should also show `catalyst` as connected, once you have run `claude` in the folder and trusted it.

If an agent runs no catalyst hooks, run `catalyst hook start` at the start of a session and `catalyst check` before
you report work as done.

## Where next

- [Getting started](02-getting-started.md): from nothing to a governed project, with a first rule and its trace.
- [Deploying the kernel](manual/20-deploy-kernel.md): the full install procedure, step by step.
- [Claude Code install guide](manual/Claude/claude-install-guide.md)
- [GitHub Copilot install guide](manual/Copilot/copilot-install-guide.md)
- [VS Code install guide](manual/vscode/vscode-install-guide.md)
- [CLI cheat sheet](manual/31-cli-cheat-sheet.md): every `catalyst` command on one page.
