---
title: "Standing up catalyst for GitHub Copilot CLI"
classification: Public
---

This guide takes a machine from nothing to a **GitHub Copilot CLI** session (`copilot`, in a terminal) working inside a
project that catalyst governs. It covers every file catalyst writes, how to check each step, how the hooks behave,
headless runs with `catalyst agent run`, and removal.

For Copilot **Chat inside VS Code**, read [the VS Code guide](../vscode/vscode-install-guide.md); the two share the hooks this guide
installs. Other agents: [Claude Code](../Claude/claude-install-guide.md), [Mistral Vibe](../Mistral/mistral-install-guide.md).

It is written against kernel **0.144.1**, from `cantica-tech/catalyst` (`scripts/catalyst/agents.py`,
`scripts/catalyst/run.py`, `scripts/catalyst/mcp.py`, `scripts/catalyst/check.py`, `framework/kernel/CLI.md`,
`COPILOT.md`). On 0.144.1, `catalyst agent install copilot` was re-run in an empty home folder on macOS, and the hook
tests of §9 in a governed project, without a live Copilot CLI.

!!! warning "Support level"
    Only Claude Code is tested end to end by the owner. The Copilot wiring is shipped and covered by catalyst's unit
    tests, but not exercised against a live Copilot CLI by the owner. Run the verification in §9 on your machine
    and report rough edges.

## Contents

1. [What you get](#1-what-you-get)
2. [The shape of the setup](#2-the-shape-of-the-setup)
3. [Prerequisites](#3-prerequisites)
4. [Step 1 — Start the identity provider](#4-step-1--start-the-identity-provider)
5. [Step 2 — Install the catalyst CLI and its launcher](#5-step-2--install-the-catalyst-cli-and-its-launcher)
6. [Step 3 — Install Copilot CLI](#6-step-3--install-copilot-cli)
7. [Step 4 — Wire catalyst into Copilot CLI](#7-step-4--wire-catalyst-into-copilot-cli)
8. [Step 5 — Put a project under catalyst, or open one](#8-step-5--put-a-project-under-catalyst-or-open-one)
9. [Step 6 — Verify the whole chain](#9-step-6--verify-the-whole-chain)
10. [Working day to day](#10-working-day-to-day)
11. [How the hooks behave](#11-how-the-hooks-behave)
12. [Running commands headless](#12-running-commands-headless)
13. [Permissions](#13-permissions)
14. [Several agents, several machines](#14-several-agents-several-machines)
15. [Uninstall](#15-uninstall)
16. [Troubleshooting](#16-troubleshooting)

## 1. What you get

| Capability | How Copilot CLI gets it | Notes |
|---|---|---|
| The project's commands | **`/catalyst <command> [<arguments>]`** (since 0.141.0), a personal skill that calls the `catalyst mcp` server's **`command` tool** | Type `/catalyst check-rules`; `command` returns the project's own procedure and Copilot follows it. `/catalyst` alone lists the commands. Naming one in plain words ("run the catalyst command check-rules") works too |
| The CLI as a tool | The server's **`catalyst` tool** | Runs any verb through the launcher, in the project's pinned version |
| The laws | The server's **instructions**, and the session-start hook's context | `hook start --format json` injects the project's state and the laws as `additionalContext` |
| A session baseline | **`sessionStart` hook** | Records what `catalyst check` already fails on (ADR-002) |
| Another session's work does not block yours | **`postToolUse` hook**: `catalyst hook edit` (since 0.144.0) | Records the files this session's edit tools and shell commands write; a sub-agent's count as its parent's |
| No turn ends with a broken deployment | **`agentStop` hook**: `catalyst hook stop --format json` | Prints `{"decision":"block","reason":…}` on new failures, which keeps Copilot working |
| Headless runs | `catalyst agent run` (Copilot adapter) | `copilot -p … --output-format json`; replies, tools, denials, turns, duration; tokens when Copilot reports them; no dollar cost |

Nothing is written into a project. A governed project holds `catalyst.toml` and nothing else of catalyst (law L5).

## 2. The shape of the setup

```mermaid
flowchart LR
  subgraph User["Your user account (once per machine)"]
    M["~/.copilot/mcp-config.json<br/>mcpServers.catalyst"]
    H["~/.copilot/hooks/catalyst.json<br/>sessionStart + postToolUse + agentStop"]
    K["~/.copilot/skills/catalyst/SKILL.md<br/>/catalyst command"]
    L["~/.catalyst/bin/catalyst<br/>(the launcher)"]
  end
  subgraph Home["~/.catalyst/projects/name/criterion"]
    Crit["rules, artifacts, journal<br/>.venv (pinned CLI)"]
  end
  subgraph Proj["The project repository"]
    T["catalyst.toml"]
  end
  KC["Identity provider"]
  CP["copilot session"] -- "stdio" --> M
  M -- "launcher mcp" --> L
  CP -- "/catalyst" --> K
  K -- "command tool" --> M
  H -- "hook start / hook edit / hook stop" --> L
  L --> Crit
  T -- "names" --> Crit
  L -- "verifies who signs" --> KC
  VS["VS Code agent mode"] -. "reads the same hooks directory" .-> H
```

## 3. Prerequisites

| Tool | Version | Why | Check |
|---|---|---|---|
| git | recent | criteria are git repositories | `git --version` |
| Python | ≥ 3.13 | the catalyst CLI | `python3 --version` |
| uv | recent (recommended) | relocatable runtimes | `uv --version` |
| Node.js and npm | a version Copilot CLI supports (22 or later) | installs Copilot CLI | `node --version` |
| A GitHub account with a Copilot plan | — | Copilot CLI signs in with it | — |
| Docker or Podman, with compose | recent | the local Keycloak, if you use the development provider | `docker compose version` |
| go-task (`task`) | 3.x (optional) | only for `catalyst task` | `task --version` |

## 4. Step 1 — Start the identity provider

Every signed write — `catalyst init` included — needs a verified identity: a person logged in with
`catalyst identity login`, or this machine's system account. Registering the MCP server does **not** start the
provider; Copilot cannot sign anything while it is down.

For the local development provider, you need a checkout of `cantica-tech/catalyst-users`. Once the launcher of Step 2
exists, one command starts it and waits until it answers:

```sh
catalyst identity start --dir <catalyst-users checkout>   # later starts reuse the last checkout
```

It runs `docker compose up -d` there and waits up to 90 seconds for the realm (`--wait` changes that). Since 0.144.0 it
also opens Docker Desktop when Docker is not running. `catalyst identity stop` stops the provider.

Before the launcher exists, or to do it by hand, from the root of the checkout:

```sh
uv sync --all-extras           # once per checkout
docker compose up -d           # Keycloak on 127.0.0.1:8080, realm "catalyst"
until curl -sf http://localhost:8080/realms/catalyst/.well-known/openid-configuration >/dev/null; do sleep 2; done
docker compose ps
uv run catalyst-users whoami --system
```

`whoami --system` names the machine's system account; it answers only after the first-time setup below. A criterion
only you will use can skip the provider altogether: `catalyst init --mode jōshi` (0.126.0) makes your local account its
one person ([20 §2](../20-deploy-kernel.md)).

The first-time bootstrap (realm administrator, `catalyst-users setup`, role provisioning) is in
[00 §3, step 2](../00-overview-and-runbook.md) and [50 — Identity, users and MCP](../50-identity-users-mcp.md).
Never put passwords or tokens in prompts, instructions or project files; use the device login and the OS keychain.

## 5. Step 2 — Install the catalyst CLI and its launcher

Get a `catalyst.pyz` (released: `cantica-tech/cantica-tech:catalyst/kernel/v<version>/`; from source:
`task build:cli` in `cantica-tech/catalyst`), then:

```sh
python3 <path>/catalyst.pyz runtime install
echo 'export PATH="$HOME/.catalyst/bin:$PATH"' >> ~/.zshrc   # or ~/.bashrc
exec $SHELL -l
which catalyst && catalyst --version && catalyst runtime status
```

The wiring below points at the launcher `~/.catalyst/bin/catalyst`; `catalyst agent install` refuses to run until it
exists. Details: [20 §5](../20-deploy-kernel.md).

## 6. Step 3 — Install Copilot CLI

```sh
npm install -g @github/copilot
copilot          # first run: sign in to GitHub (/login), trust the folder when asked, then exit
copilot --version
```

`copilot` must be on `PATH` for `catalyst agent run` and `catalyst task`; the wiring itself only writes files.

## 7. Step 4 — Wire catalyst into Copilot CLI

Once per machine, at user level:

```sh
catalyst agent install copilot
catalyst agent status
```

Expected output (observed on 0.144.1):

```text
<HOME>/.copilot/mcp-config.json: set mcpServers.catalyst
<HOME>/.copilot/hooks/catalyst.json: set (catalyst's own file)
<HOME>/.copilot/skills/catalyst/SKILL.md: set (catalyst's own file)
note: In Copilot CLI, type `/catalyst <command>`, e.g. `/catalyst check-rules`. VS Code's agent reads ~/.copilot/hooks too; register its MCP server with `catalyst agent install vscode`.
```

### 7.1 What it writes, exactly

**`~/.copilot/mcp-config.json`** — one server entry, beside any you already have:

```json
{
  "mcpServers": {
    "catalyst": {
      "type": "local",
      "command": "/Users/you/.catalyst/bin/catalyst",
      "args": ["mcp"],
      "tools": ["*"]
    }
  }
}
```

**`~/.copilot/hooks/catalyst.json`** — a file of catalyst's own:

```json
{
  "version": 1,
  "hooks": {
    "sessionStart": [
      {
        "type": "command",
        "bash": "/Users/you/.catalyst/bin/catalyst hook start --format json",
        "powershell": "/Users/you/.catalyst/bin/catalyst hook start --format json",
        "timeoutSec": 30
      }
    ],
    "postToolUse": [
      {
        "type": "command",
        "matcher": "edit|create|apply_patch|bash|powershell",
        "bash": "input=$(cat); (printf '%s' \"$input\" | /Users/you/.catalyst/bin/catalyst hook edit) >/dev/null 2>&1 &",
        "powershell": "/Users/you/.catalyst/bin/catalyst hook edit",
        "timeoutSec": 30
      }
    ],
    "agentStop": [
      {
        "type": "command",
        "bash": "/Users/you/.catalyst/bin/catalyst hook stop --format json",
        "powershell": "/Users/you/.catalyst/bin/catalyst hook stop --format json",
        "timeoutSec": 120
      }
    ]
  }
}
```

**`~/.copilot/skills/catalyst/SKILL.md`** (since 0.141.0) — a personal skill, which Copilot CLI shows as the slash
command `/catalyst`. It has Copilot call the server's `command` tool with what you typed and follow the procedure that
comes back. One skill serves every project, so it lists no project's commands. Copilot does not start it on its own
(`disable-model-invocation: true`).

On a machine wired with an older kernel, run `catalyst agent install copilot` again: `catalyst agent status` names the
parts that are missing.

Rules the installer follows:

- Only catalyst's entries change, recognised by the launcher's path; `uninstall` removes only them, and deletes
  `hooks/catalyst.json` when nothing else is left in it.
- `SKILL.md` carries a line that marks it as catalyst's. A file of that name without the line is yours, and is never
  touched.
- Each JSON file that already held something of yours is backed up once as `<file>.before-catalyst`; a file catalyst
  created is not, and `uninstall` removes it (since 0.129.0).
- A file that is not plain JSON is not rewritten: the command fails and prints the snippet to merge by hand.
- Nothing is written into any project.

## 8. Step 5 — Put a project under catalyst, or open one

### 8.1 A project new to catalyst

Install only on an explicit request (law L8). Ask Copilot, in the project: *"Install catalyst in this project,
module software-engineering, following BOOTSTRAP.md from the catalyst repository."* `COPILOT.md` in the catalyst
repository is Copilot's entry (`.github/copilot-instructions.md` points Copilot to it): Copilot reads `BOOTSTRAP.md`, falls back to sequential analysis passes (it
has no parallel sub-agents of catalyst's kind), and keeps the deployment ledger in the criterion.

The mechanical step, if you run it yourself from the project root:

```sh
catalyst init \
  --name <project-name> \
  --module software-engineering --module-dir <module checkout or unzipped release> \
  --identity-issuer http://localhost:8080/realms/catalyst \
  --git-username <git-username> \
  --rule-doc business-rules:br \
  --agent copilot
```

Since 0.132.0 this prints a proposal (providers and pull-request gates) and exits `3`; re-run it with `--yes` once you
agree. For a one-person criterion without catalyst-users, use `--mode jōshi` instead of `--identity-issuer`
([20 §2](../20-deploy-kernel.md)). `--agent copilot` makes `catalyst task` dispatch to `copilot -p "/<name> …"`. All flags and what `init` writes:
[20 §7](../20-deploy-kernel.md); the judgment steps after it: [20 §8](../20-deploy-kernel.md).

### 8.2 A project that already uses catalyst

```sh
cd <project>
catalyst open --agent copilot
```

This readies the criterion and runtime on this machine and records, for you only, that you work with Copilot
(`~/.catalyst/projects/<name>/agent`). `catalyst.toml` is not changed.

## 9. Step 6 — Verify the whole chain

In a terminal, from the project root:

```sh
catalyst where
catalyst identity whoami       # you, or the system account
catalyst check                 # 0 error(s)
catalyst open                  # ready
catalyst agent status          # copilot installed
```

Test the hooks as Copilot will call them (a throw-away session id; the baseline is pruned after a week):

```sh
echo "{\"cwd\":\"$PWD\",\"sessionId\":\"manual-test\"}" | catalyst hook start --format json
echo "{\"cwd\":\"$PWD\",\"sessionId\":\"manual-test\"}" | catalyst hook stop --format json; echo "exit $?"
```

The first prints `{"hookSpecificOutput": {"hookEventName": "SessionStart", "additionalContext": "…"}}` with the
project's state and the laws. The second prints nothing and exits `0` on a healthy deployment (both observed on
0.144.1), or
`{"decision": "block", "reason": "catalyst checks failed — …"}` (still exit `0`) when the session introduced a failure.

Then in Copilot CLI, started from the project:

1. `/mcp` — the `catalyst` server is listed and connected.
2. *"Use the catalyst tool to run `where`."* — Copilot asks to use `catalyst`, then reports the criterion.
3. *"What are the catalyst laws for this project?"* — answered from the session-start context.
4. `/catalyst check-rules`, or *"run the catalyst command check-rules"* — Copilot calls the `command` tool, then follows the
   procedure it returns.

## 10. Working day to day

- **Start `copilot` in the project** (or a folder inside it). The server serves the project of the client's roots,
  else its working directory, else the `cwd` a tool call passes.
- **Commands** are the deployment's `CODE-OF-CONDUCT.md` §4 (`catalyst spec` lists them). Run one with
  `/catalyst <name> [<arguments>]` or in plain words; the procedure comes from the `command` tool, read at runtime, so it is correct after every
  `/sync-framework`.
- **State the tier** (chore, fix, feature) before work starts (law L2).
- **The assent gate** (law L3): a command that would publish exits `3` and prints its plan. Copilot shows it to you
  and re-runs with `--yes` only after your explicit yes.
- **Identity first.** Give Copilot this standing instruction (in your Copilot custom instructions, not in the
  project):

  > Before identity-dependent catalyst work, run `catalyst identity status` and `catalyst identity whoami`. If the
  > provider is the local development one and does not answer, start it with `catalyst identity start` and check again.
  > If a person must sign, ask them to run `catalyst identity login`. If the provider or the MCP server is unavailable,
  > report the blocker instead of claiming success, and always say whether a change was signed by the person or by the
  > system account.

## 11. How the hooks behave

```mermaid
sequenceDiagram
  participant CP as Copilot CLI
  participant HS as hook start --format json
  participant HT as hook stop --format json
  participant Crit as criterion (git dir)
  CP->>HS: sessionStart (JSON: sessionId, cwd)
  HS->>Crit: record baseline
  HS-->>CP: additionalContext = project state + laws
  Note over CP: turns...
  CP->>HT: agentStop (sessionId, cwd)
  HT->>HT: catalyst check
  alt nothing new failing
    HT-->>CP: exit 0, no output
  else new failures
    HT-->>CP: {"decision":"block","reason":"…"} — Copilot keeps working
  end
```

- Only failures the session **introduced** block; older ones are reported and counted (ADR-002). Without a session
  id every failure blocks. Without a baseline, as in a project the session did not start in, older failures block too,
  but since 0.144.1 not the files another session wrote. The reason says why.
- After each edit and shell command, `postToolUse` records the files written (since 0.144.0). It runs in the background,
  except in PowerShell. A new unjournaled file another session wrote is left to that session; one no session is recorded
  for blocks only a session that was alone ([30 §4.5](../30-cli-catalyst.md#45-catalyst-hook-stop)). Wired before 0.144.0?
  Run `catalyst agent install copilot` again.
- If the agent marks a stop as already blocked (`stop_hook_active`), the hook reports without blocking again, so an
  unfixable failure cannot loop. Copilot's own retry limits apply too.
- A crash inside the check is a block with the reason (fail closed).
- Outside a project the hooks print nothing and exit `0`.
- `governance = "suspended"` in `catalyst.toml` (an owner's decision) turns the stop check off.
- Time-outs: 30 s for the start, 120 s for the stop. A very large criterion may need a longer `timeoutSec`; edit
  `hooks/catalyst.json` and re-check after any `agent install`, which rewrites it.

## 12. Running commands headless

### 12.1 `catalyst agent run`

```sh
catalyst agent run check-rules
catalyst agent run create bug "The export drops the last row" --json
catalyst agent runs
```

The Copilot adapter runs `copilot -p <procedure> --output-format json` from the project root and reads its JSONL
session events: replies, tool calls, a denied permission, turns and duration. Its `end` event is built when Copilot
exits — `ok` on exit `0` with no `session.error` and nothing denied. Tokens are recorded only when Copilot writes
`assistant.usage`; otherwise the run is kept with `measured: false`. `cost_usd` is always null: Copilot bills
premium requests, not dollars.

An upgrade (`catalyst agent run sync-framework`) is the exception, in two ways:

- It is judged by what it left behind, not by a refused call: a missing sync or verification fails it, whatever Copilot
  says (since 0.144.0).
- It gets the few permissions it needs, for that run only (§13).

### 12.2 `catalyst task`

```sh
catalyst task check-rules
catalyst task create -- bug "The export drops the last row"
```

With `--agent copilot` recorded, each task runs `copilot -p "/<name> <arguments>"`. Override with
`AGENT_CMD` / `CMD_PREFIX` (for example `AGENT_CMD="copilot --model <model> -p"`).

## 13. Permissions

catalyst passes **no flag that widens Copilot's permissions**, interactive or headless, except for an upgrade. In `-p`
mode Copilot denies any tool your configuration has not allowed, and `agent run` reports the run as not `ok`, naming the
denied tools.
Allow catalyst's tools in Copilot's own configuration (or with its allow-tool options in an `AGENT_CMD` you choose),
knowingly:

- `command` (returns a procedure; reads only) is safe to allow.
- `catalyst` runs every CLI verb, including journaled writes. Publishing verbs remain behind the exit-`3` assent gate,
  but signed writes do not.

**The exception is a headless upgrade**, `catalyst agent run sync-framework`, which could otherwise run nothing. For that
run only, catalyst allows its own MCP server (`--allow-tool=catalyst`, since 0.141.0) and lets Copilot read and edit the
project's criterion, but never write to the criterion's `.git` and `.venv`. Since 0.144.0 it also hides the shell from Copilot and
its sub-agents, even where your settings allow one.

The `tools: ["*"]` in `mcp-config.json` exposes all of the server's tools to Copilot; it does not pre-approve them.

## 14. Several agents, several machines

- `catalyst open --agent <id>` switches the agent for a project, for you, on this machine.
- `catalyst agent install copilot` and `catalyst agent install vscode` are complementary: the first gives Copilot CLI
  the server, the skill and the hooks (which VS Code's agent also reads); the second registers the server in VS Code.
- A second machine: §5, `catalyst agent install copilot`, clone, `catalyst open --agent copilot`.

## 15. Uninstall

```sh
catalyst agent uninstall copilot
catalyst agent status
```

This removes `mcpServers.catalyst` from `~/.copilot/mcp-config.json` and deletes `~/.copilot/hooks/catalyst.json` and
`~/.copilot/skills/catalyst/SKILL.md`. A `mcp-config.json` that held nothing else is removed too.
Backups (`*.before-catalyst`) stay. Note that VS Code's agent loses the hooks too.

## 16. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `no launcher at …` on `agent install` | No runtime yet | §5 |
| `… cannot be rewritten (not plain JSON)` | Comments in `mcp-config.json` | Merge the printed snippet by hand |
| `/mcp` does not list `catalyst`, or it failed | Launcher missing, or the config was edited by hand | `catalyst agent status`; `catalyst runtime status`; re-run `agent install copilot` |
| Copilot answers about the wrong project | Started outside it, or roots name another folder | Start `copilot` in the project; ask it to pass `cwd` to the tool |
| `/check-rules` is treated as an unknown command | catalyst's commands are not slash commands of their own in Copilot CLI | Type `/catalyst check-rules` |
| `/catalyst` is not in the slash menu | Wired before 0.141.0, or Copilot CLI was already running | `catalyst agent install copilot` again, then restart `copilot` |
| Every stop is blocked, including old failures | No baseline: the session started in another project, no session id, or no `sessionStart` hook | Start `copilot` in the project itself; `catalyst agent status`; the block reason names the cause |
| Hooks do not run at all | Copilot version without user-level hooks, or the file was moved | Check `~/.copilot/hooks/catalyst.json` exists; update Copilot CLI |
| `agent run` exits `1`: CLI not on `PATH` | `copilot` not found | Install it (§6) or fix `PATH` |
| `agent run` not `ok`, tools denied | Your Copilot permissions | §13 |
| `agent runs` shows `measured: false` | Copilot did not report usage | Expected; the run itself is valid |
| `no verified identity` | Provider down or still starting, or login expired | `catalyst identity start` (§4); `catalyst identity login` |
| A command exits `3` | Assent gate (`catalyst init` too, since 0.132.0) | Read the plan; re-run with `--yes` only after the user's yes |
