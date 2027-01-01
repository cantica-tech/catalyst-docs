---
title: "Standing up catalyst for Claude Code"
classification: Public
---

This guide takes a machine from nothing to a Claude Code session working inside a project that catalyst governs. It
covers every file catalyst writes, how to check each step, how the hooks behave, how to run catalyst commands
headless, and how to remove it all again.

It is written against kernel **0.144.1** (with module `software-engineering` 5.3.0). Claude Code is the one agent the
owner tests end to end: everything below was read from `cantica-tech/catalyst` (`scripts/catalyst/agents.py`,
`scripts/catalyst/mcp.py`, `scripts/catalyst/check.py`, `framework/kernel/CLI.md`, `CLAUDE.md`). On 0.144.1, the wiring
and its uninstall were re-run in an empty home folder on macOS, with a stand-in for the `claude` command, and the hook
tests of §9 in a governed project. The steps that install the CLI and a project were last run on 0.140.0.

The other agents have their own guides: [GitHub Copilot CLI](../Copilot/copilot-install-guide.md),
[VS Code (Copilot Chat)](../vscode/vscode-install-guide.md) and [Mistral Vibe](../Mistral/mistral-install-guide.md).

## Contents

1. [What you get](#1-what-you-get)
2. [The shape of the setup](#2-the-shape-of-the-setup)
3. [Prerequisites](#3-prerequisites)
4. [Step 1 — Start the identity provider](#4-step-1--start-the-identity-provider)
5. [Step 2 — Install the catalyst CLI and its launcher](#5-step-2--install-the-catalyst-cli-and-its-launcher)
6. [Step 3 — Install Claude Code](#6-step-3--install-claude-code)
7. [Step 4 — Wire catalyst into Claude Code](#7-step-4--wire-catalyst-into-claude-code)
8. [Step 5 — Put a project under catalyst, or open one](#8-step-5--put-a-project-under-catalyst-or-open-one)
9. [Step 6 — Verify the whole chain](#9-step-6--verify-the-whole-chain)
10. [Working day to day](#10-working-day-to-day)
11. [How the hooks behave](#11-how-the-hooks-behave)
12. [Running commands headless: `catalyst task` and `catalyst agent run`](#12-running-commands-headless)
13. [Permissions](#13-permissions)
14. [Several agents, several machines](#14-several-agents-several-machines)
15. [Uninstall](#15-uninstall)
16. [Troubleshooting](#16-troubleshooting)

## 1. What you get

| Capability | How Claude Code gets it | What it does for you |
|---|---|---|
| The project's commands as slash commands | The `catalyst mcp` server's **prompts** | `/catalyst:check-rules`, `/catalyst:create`, … — one per command of the deployment's `CODE-OF-CONDUCT.md` §4, module commands included, read at runtime |
| The CLI as a tool | The server's **`catalyst` tool** (`args`, optional `cwd`) | Claude runs any `catalyst` verb through the launcher, in the project's own pinned version |
| A command's procedure on demand | The server's **`command` tool** (`name`, `arguments`, `cwd`) | The same text as the prompt, for when Claude needs it mid-task |
| The laws in every session | The server's **instructions** | The ten laws plus the active module's law(s) are in the session from its first turn, with the globs of each module guide (0.129.0) |
| A session baseline | **SessionStart hook**: `catalyst hook start --quiet` | Records what `catalyst check` already fails on, so the session is blocked only on what it breaks (ADR-002) |
| Another session's work does not block yours | **PostToolUse hook**: `catalyst hook edit` (since 0.138.0; after shell commands too, since 0.144.0) | Records the files this session writes; the Stop hook leaves another session's new unjournaled files to it |
| No turn ends with a broken deployment | **Stop hook**: `catalyst hook stop` | Runs `catalyst check` at the end of each turn; exits `2` with the failures, which keeps Claude working |
| Headless runs with cost and token accounting | `catalyst agent run` (Claude Code adapter) | Dispatches one command to `claude -p … --output-format stream-json` and reports turns, tokens, cost |
| Parallel analysis passes, persistent notes | Claude Code's own sub-agents and memory | Used by `BOOTSTRAP.md` §1 and `ANALYSIS-PLAYBOOK.md` |

Nothing of this is written into a project. A governed project holds `catalyst.toml` and nothing else of catalyst
(law L5).

## 2. The shape of the setup

```mermaid
flowchart LR
  subgraph User["Your user account (once per machine)"]
    CJ["~/.claude.json<br/>MCP server catalyst"]
    CS["~/.claude/settings.json<br/>hooks Stop + SessionStart + PostToolUse<br/>+ PostToolUseFailure"]
    L["~/.catalyst/bin/catalyst<br/>(the launcher)"]
  end
  subgraph Home["~/.catalyst/projects/name/criterion"]
    Crit["rules, artifacts, journal<br/>.venv (pinned CLI)"]
  end
  subgraph Proj["The project repository"]
    T["catalyst.toml"]
  end
  KC["Identity provider<br/>(Keycloak via catalyst-users)"]
  CC["Claude Code session"] -- "stdio" --> CJ
  CJ -- "launcher mcp" --> L
  CS -- "hook start / edit / stop" --> L
  L -- "finds catalyst.toml, runs the criterion's .venv" --> Crit
  T -- "names" --> Crit
  L -- "verifies who signs" --> KC
```

Three things must be true for a session to work: the launcher exists, the agent is wired to it, and the project's
criterion is on this machine with a verified identity available to sign.

## 3. Prerequisites

| Tool | Version | Why | Check |
|---|---|---|---|
| git | recent | criteria are git repositories; the journal pins blobs in git | `git --version` |
| Python | ≥ 3.13 | the catalyst CLI (`catalyst.pyz`) | `python3 --version` |
| uv | recent (recommended) | builds relocatable runtimes; falls back to `venv` without it | `uv --version` |
| Docker or Podman, with compose | recent | the local Keycloak, if you use the development identity provider | `docker compose version` |
| go-task (`task`) | 3.x (optional) | only for `catalyst task` | `task --version` |
| gh | logged in (optional) | private criterion repositories and pull requests | `gh auth status` |
| Claude Code | current | the agent | `claude --version` |

You also need a project: a git repository, ideally with at least one commit (the install records `HEAD` as
`journal_since`, the point after which changes made outside catalyst are checked).

## 4. Step 1 — Start the identity provider

Every signed write — `catalyst init` included — needs a **verified identity**: a person logged in with
`catalyst identity login`, or this machine's system account. There is no offline signing. Start the provider before
anything else.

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
```

A criterion only you will use can skip the provider altogether: `catalyst init --mode jōshi` (0.126.0) makes your local
account its one person ([20 §2](../20-deploy-kernel.md)).

A first-time machine also needs the realm's first administrator, `catalyst-users setup`, a login and the role
provisioning: follow [00 §3, step 2](../00-overview-and-runbook.md) and
[50 — Identity, users and MCP](../50-identity-users-mcp.md). Do that bootstrap once, not every session.

Check it:

```sh
uv run catalyst-users whoami            # names you, once logged in
uv run catalyst-users whoami --system   # names the machine's system account
```

Use one host spelling everywhere (`localhost`); tokens are issued for the host you logged in to.

If your deployment uses a hosted provider, start nothing locally and just confirm its issuer URL answers.

## 5. Step 2 — Install the catalyst CLI and its launcher

catalyst has no package install. A `catalyst.pyz` builds a runtime and installs the **launcher**
`$CATALYST_HOME/bin/catalyst` (default `~/.catalyst/bin/catalyst`). Every agent wiring points at that launcher.

Get a `catalyst.pyz`, either:

- **released:** `cantica-tech/cantica-tech:catalyst/kernel/v<version>/catalyst.pyz` (see
  [20 §3.A](../20-deploy-kernel.md)); or
- **from source:** clone `cantica-tech/catalyst` and run `task build:cli`, which writes `dist/catalyst.pyz`.

Then build the runtime and the launcher, and put the launcher on `PATH`:

```sh
python3 <path>/catalyst.pyz runtime install
echo 'export PATH="$HOME/.catalyst/bin:$PATH"' >> ~/.zshrc   # or ~/.bashrc
exec $SHELL -l
```

Check it:

```sh
which catalyst            # ~/.catalyst/bin/catalyst
catalyst --version        # e.g. 0.144.1+g5e0b511605cb
catalyst runtime status   # runtimes, launcher_installed True
```

The launcher runs, inside a project, that project's criterion `.venv` (so each project runs its own pinned
version); outside a project, and always for `catalyst mcp`, the newest installed runtime.

## 6. Step 3 — Install Claude Code

Install Claude Code with Anthropic's installer (or your organisation's method) and sign in once:

```sh
curl -fsSL https://claude.ai/install.sh | bash   # installs `claude` into ~/.local/bin
claude                                            # first run: sign in, then /exit
claude --version
```

`claude` must be on `PATH` for the next step: `catalyst agent install claude-code` calls `claude mcp add` itself.

## 7. Step 4 — Wire catalyst into Claude Code

Once per machine, at user level:

```sh
catalyst agent install claude-code
catalyst agent status
```

Expected output (observed on 0.144.1):

```text
<HOME>/.claude/settings.json: set hooks.Stop, hooks.SessionStart, hooks.PostToolUse, hooks.PostToolUseFailure
claude mcp: catalyst added (user scope, ~/.claude.json)
```

and, from `agent status`, a `claude-code  installed` row with `hooks.Stop`, `hooks.SessionStart`,
`hooks.PostToolUse`, `hooks.PostToolUseFailure` and `mcp (user scope)` all present.

### 7.1 What it writes, exactly

**`~/.claude.json`** — through `claude mcp add --scope user catalyst -- <launcher> mcp`. Equivalent entry:

```json
{
  "mcpServers": {
    "catalyst": { "type": "stdio", "command": "/Users/you/.catalyst/bin/catalyst", "args": ["mcp"] }
  }
}
```

**`~/.claude/settings.json`** — the hooks, added beside any you already have:

```json
{
  "hooks": {
    "Stop": [
      { "hooks": [{ "type": "command", "command": "/Users/you/.catalyst/bin/catalyst hook stop" }] }
    ],
    "SessionStart": [
      { "hooks": [{ "type": "command", "command": "/Users/you/.catalyst/bin/catalyst hook start --quiet" }] }
    ],
    "PostToolUse": [
      { "matcher": "Edit|Write|MultiEdit|NotebookEdit",
        "hooks": [{ "type": "command", "command": "/Users/you/.catalyst/bin/catalyst hook edit" }] },
      { "matcher": "Bash|PowerShell",
        "hooks": [{ "type": "command", "command": "/Users/you/.catalyst/bin/catalyst hook edit", "async": true }] }
    ],
    "PostToolUseFailure": [
      { "matcher": "Bash|PowerShell",
        "hooks": [{ "type": "command", "command": "/Users/you/.catalyst/bin/catalyst hook edit", "async": true }] }
    ]
  }
}
```

Rules the installer follows:

- Only catalyst's entries change. They are recognised by the launcher's path, so re-running `install` replaces them
  and `uninstall` removes only them.
- Each JSON file that already held something of yours is backed up **once**, before catalyst first changes it, as
  `<file>.before-catalyst`. A file catalyst created is not backed up, and `uninstall` removes it (since 0.129.0).
- A file that is not plain JSON (comments, trailing commas) is never rewritten: the command fails and prints the
  snippet for you to merge by hand.
- If `claude` is not on `PATH`, the hooks are still written and the command prints the line to run yourself:
  `claude mcp add --scope user catalyst -- <launcher> mcp`.
- Nothing is written into any project, ever. Never add catalyst hooks to a project's `.claude/settings.json`.

### 7.2 The plugin alternative

`agents/claude-code/plugin` (shipped in the kernel release under `agents/`) is the same wiring as a Claude Code
plugin: the MCP server and the same hooks, running `${CATALYST_HOME:-$HOME/.catalyst}/bin/catalyst`. Use it **instead
of** `catalyst agent install claude-code`, not as well — both together register each hook twice. If you switch to
the plugin, run `catalyst agent uninstall claude-code` first.

The plugin follows `CATALYST_HOME` at run time, which `agent install` does not (it writes the launcher's absolute
path). Prefer the plugin when `CATALYST_HOME` differs between shells or machines.

## 8. Step 5 — Put a project under catalyst, or open one

### 8.1 A project new to catalyst

Installing is always an explicit request (law L8). In Claude Code, the simplest path is to ask for it in the project:
*"Install catalyst in this project, module software-engineering."* Claude then follows `BOOTSTRAP.md` from the
catalyst repository: it runs `catalyst init`, works the judgment steps of `INSTANTIATION-CHECKLIST.md` against a
deployment ledger, and commits nothing without your yes.

The mechanical step, if you run it yourself from the project root:

```sh
catalyst init \
  --name <project-name> \
  --module software-engineering --module-dir <unzipped module or catalyst-software-engineering checkout> \
  --identity-issuer http://localhost:8080/realms/catalyst \
  --git-username <git-username> \
  --rule-doc business-rules:br \
  --agent claude-code
```

- Since 0.132.0 this prints a **proposal** (the project, the module, the installer, the repository providers and the
  three pull-request gates) and exits `3`. Read it; re-run the same line with `--yes` once you agree. Claude does the
  same: it shows you the proposal and adds `--yes` only after your yes.
- For a criterion only you will use, with no catalyst-users, replace `--identity-issuer …` with `--mode jōshi`
  (0.126.0): your local account becomes its one person ([20 §2](../20-deploy-kernel.md)).
- `--kernel` can be left out: the launcher's runtime carries its kernel. SE 5.3.0 needs kernel 0.144.0 or later.
- `--agent claude-code` is what `catalyst task` uses to choose `claude -p` and the `/catalyst:` prompt prefix.
- `--module-dir` can be left out when the module is checked out next to the project or to catalyst as
  `catalyst-<module-id>`.
- From a catalyst checkout, `task catalyst -- --project <target root> init …` runs the same from source.
- The criterion is created at `~/.catalyst/projects/<name>/criterion`; `catalyst.toml` is the only file added to the
  project, and it is not committed for you.

All flags and what `init` writes, step by step: [20 §7](../20-deploy-kernel.md). The judgment steps after it
(people and roles, landing policy, first domains and rules): [20 §8](../20-deploy-kernel.md).

### 8.2 A project that already uses catalyst (fresh clone, second machine)

```sh
cd <project>
catalyst open --agent claude-code
```

`open` clones the criterion from the repository `catalyst.toml` names (when it is missing), fills its runtime,
installs the launcher if needed, records **for you, on this machine** that you work with Claude Code (in
`~/.catalyst/projects/<name>/agent`, never in `catalyst.toml`), and prints a to-do list. Exit `0` means ready.

## 9. Step 6 — Verify the whole chain

Run these from the project root, in a terminal:

```sh
catalyst where                 # project and criterion paths
catalyst identity whoami       # who would sign: you, or the system account
catalyst check                 # 0 error(s)
catalyst open                  # "ready"
claude mcp list                # catalyst ... connected ("Not checked" until you have run claude here and trusted the folder)
catalyst agent status          # claude-code installed
```

Then test each hook without an agent, using a throw-away session id (the baseline it records lives in the
criterion's git directory and is pruned after a week):

```sh
echo "{\"cwd\":\"$PWD\",\"session_id\":\"manual-test\"}" | catalyst hook start --quiet; echo "exit $?"
echo "{\"cwd\":\"$PWD\",\"session_id\":\"manual-test\"}" | catalyst hook stop;           echo "exit $?"
```

Both should exit `0` on a healthy deployment (observed on 0.144.1); `hook stop` exits `2` only when this "session"
introduced a failure (observed on 0.140.0, after an unjournaled change to `catalyst.toml`).

Finally, in Claude Code, opened in the project:

1. Type `/catalyst:` — the project's commands are listed (`/catalyst:check-rules`, `/catalyst:status`, …).
2. Ask *"Run catalyst where and tell me the criterion."* — Claude calls the `catalyst` tool and answers.
3. Ask *"Which catalyst laws apply here?"* — Claude answers from the server's instructions without reading files.
4. Run `/catalyst:check-rules`.

## 10. Working day to day

- **Start Claude Code from the project** (or a folder inside it). The MCP server serves the project of the client's
  roots, else `CLAUDE_PROJECT_DIR`, else its working directory, else a tool call's `cwd`.
- **Use the commands**: `/catalyst:<name>` with arguments, e.g. `/catalyst:create bug The export drops the last row`.
  The list is the deployment's `CODE-OF-CONDUCT.md` §4; `catalyst spec` prints it in a terminal. After a
  `/sync-framework` the list updates by itself, since prompts are read when listed.
- **State the tier** (chore, fix, feature) before work starts (law L2); with the software-engineering module, a fix is
  a `BUG-`, a feature a `REQ-` with `STEP-`s (SE-L1).
- **The assent gate** (law L3): a catalyst command that would publish exits `3` and prints what it would do. Claude
  shows it to you and re-runs with `--yes` only after your explicit yes. Pushes, pull requests and commits in the
  project follow the same rule.
- **Who signs**: if no one is logged in, the session start says so once and the system account signs. Log in with
  `catalyst identity login` when your own signature is required.
- **Sub-agents**: for `/catalyst:run-analysis` and audits, Claude runs the four-eyes passes as parallel sub-agents
  (`CLAUDE.md`). No setup needed.

## 11. How the hooks behave

```mermaid
sequenceDiagram
  participant CC as Claude Code
  participant HS as catalyst hook start --quiet
  participant HT as catalyst hook stop
  participant Crit as criterion (git dir)
  CC->>HS: session starts (JSON on stdin: session_id, cwd)
  HS->>Crit: record baseline = what check fails on now
  HS-->>CC: exit 0, prints nothing (or the "nobody logged in" warning)
  Note over CC: turns...
  CC->>HT: turn ends (session_id, cwd, stop_hook_active)
  HT->>HT: catalyst check
  alt no failures, or only failures already in the baseline
    HT-->>CC: exit 0
  else new failures
    HT-->>CC: exit 2, failures on stderr: Claude keeps working
  end
```

Details worth knowing:

- **Blocks on what the session broke, not on what it found** (ADR-002). Failures already in the baseline are reported
  and counted, not blocking.
- **In a project the session did not start in** there is no baseline, so older failures block there too, but since
  0.144.1 not the files another session wrote. A file Claude writes from one governed project into another is recorded
  in the project it belongs to.
- **No loop**: when Claude Code says a Stop hook already blocked this stop (`stop_hook_active`), the hook reports and
  lets the stop through.
- **Fails closed**: if the check crashes, the hook exits `2` with the reason, never `1` (which Claude Code would
  ignore).
- **After each file edit**, `catalyst hook edit` records the file for this session. It prints nothing and always exits
  `0`. With it, `hook stop` leaves a new unjournaled file that another session wrote to that session (since 0.138.0).
- **After each shell command** (since 0.144.0) the same hook records the files the command names and changes. It runs in
  the background, so no command waits for it; one that exits non-zero is Claude Code's `PostToolUseFailure`. A file no
  session is recorded for blocks only a session that was alone; otherwise the hook reports it as nobody's
  ([30 §4.5](../30-cli-catalyst.md#45-catalyst-hook-stop)).
- **Wired catalyst before 0.144.0?** Run `catalyst agent install claude-code` again to get these hooks.
- **Outside a project** the hooks exit `0` silently, so other repositories are untouched.
- **Owner's emergency switch**: `governance = "suspended"` in `catalyst.toml` makes `hook stop` report and exit `0`
  without checking. It is an owner's decision, not a workaround.
- The laws reach the session through the MCP server's instructions, so `hook start` runs with `--quiet`.

## 12. Running commands headless

### 12.1 `catalyst task`

```sh
catalyst task                                   # list the tasks (one per §4 command)
catalyst task check-rules
catalyst task create -- bug "The export drops the last row"
```

Each task runs `claude -p "/catalyst:<name> <arguments>"` from the project root. It needs go-task. Override with
`AGENT_CMD` and `CMD_PREFIX` if you must (`AGENT_CMD="claude -p --model sonnet"`). catalyst never creates or edits the
project's own `Taskfile.yml`.

### 12.2 `catalyst agent run`

```sh
catalyst agent run check-rules
catalyst agent run create bug "The export drops the last row" --json
catalyst agent runs                              # your run log, with total cost
```

The Claude Code adapter reads `claude -p … --output-format stream-json`: every event, tool call, token usage
(`input`, `output`, `cache_read`, `cache_write`), `cost_usd` and duration. catalyst passes **no flag that widens
Claude's permissions**: a tool your settings do not allow is refused, and the run is reported as not `ok`, naming
the denied tools. Exit `0` on success, `1` on failure or denial, `2` for a command §4 does not have.

An upgrade (`catalyst agent run sync-framework`) is judged by what it left behind instead (since 0.144.0): the version
asked for, the sync's journal entry and the four-eyes verification. A refused call that Claude made good another way
does not fail it; a missing sync or verification does, whatever Claude says.

The run log is yours alone: `~/.catalyst/projects/<name>/runs.jsonl`, never in the criterion or the project.

## 13. Permissions

Claude Code asks before using an MCP tool it has not been allowed. To stop being asked for catalyst's read-only
procedure tool, allow it in `~/.claude/settings.json`:

```json
{ "permissions": { "allow": ["mcp__catalyst__command"] } }
```

Think before allowing `mcp__catalyst__catalyst` (the CLI tool) the same way: it runs every verb, including the writing
ones. Publishing verbs stay behind the exit-`3` assent gate either way, but journaled writes do not. For headless
runs (`agent run`, `task`) the allow list is what decides which tools succeed.

## 14. Several agents, several machines

- **Switching agent** for a project is one command: `catalyst open --agent <id>`. It is recorded for you on this
  machine; `catalyst.toml` and your teammates are not affected.
- **Several agents on one machine** coexist: each `catalyst agent install <agent>` writes only that agent's files.
  One exception: Devin also runs the hooks in `~/.claude/settings.json`, so with `devin` and `claude-code` both wired,
  catalyst's hooks run twice in Devin (the note `agent install devin` prints).
- **A second machine**: install the launcher (§5), run `catalyst agent install claude-code`, clone the project, then
  `catalyst open --agent claude-code` (§8.2).
- **A VS Code workspace with several governed projects**: `catalyst workspace init <name>.code-workspace` adds a meta
  criterion whose rules and signers every member sees ([30 — The CLI](../30-cli-catalyst.md)).

## 15. Uninstall

```sh
catalyst agent uninstall claude-code   # removes catalyst's hooks and the user-scope MCP server, keeps everything else
catalyst agent status
```

Observed on 0.144.1:

```text
<HOME>/.claude/settings.json: removed hooks.Stop, hooks.SessionStart, hooks.PostToolUse, hooks.PostToolUseFailure
claude mcp: catalyst removed (user scope)
```

A `settings.json` that catalyst created is deleted, since nothing of yours is left in it. The `.before-catalyst` backups
stay where they are; delete them once you are satisfied. The project and its criterion
are untouched; to remove catalyst from a project see [20 §17](../20-deploy-kernel.md).

## 16. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `no launcher at …/bin/catalyst — run catalyst runtime install first` | No runtime on this machine | §5 |
| `claude is not on PATH — add the server yourself: …` | `claude` not found by the installer | Run the printed `claude mcp add …` line, or fix `PATH` and re-run `agent install` |
| `<file> cannot be rewritten (not plain JSON); add this yourself:` | Comments or trailing commas in a settings file | Merge the printed snippet by hand |
| `/catalyst:` lists nothing | Session not started in a governed project, or the server failed | `claude mcp list`; start Claude Code from the project; `catalyst where` there |
| The server shows *failed* in `claude mcp list` | Launcher missing or no runtime | `catalyst runtime status`; `catalyst runtime install` |
| Every stop is blocked by old failures | No baseline: the session started in another project, the session-start hook is missing, or there is no session id | Start Claude Code in the project itself; `catalyst agent status` (SessionStart must be present); the message names the cause |
| Stop hook reports files "no session is recorded as writing" | Another session was at work here, and a command wrote them without naming them, or an agent without the hook did | Journal them only if you wrote them |
| Stop hook blocks on a real new failure | Working as designed | Fix it, or ask Claude to run `catalyst check` and explain |
| `no verified identity: not logged in to <issuer>` | Token expired, provider down, no system account | `catalyst identity start` (§4); `catalyst identity login` |
| A command prints a plan and exits `3` | Assent gate (since 0.132.0 `catalyst init` too) | Read it; say yes only if you agree; Claude re-runs with `--yes` |
| `catalyst agent run`: tool denied | Your Claude settings do not allow it | Allow that tool in `~/.claude/settings.json` (§13), knowingly |
| Hooks run twice | Plugin and `agent install` both active | Keep one (§7.2) |
| `<dir> has no reachable criterion` | Fresh clone | `catalyst open --agent claude-code` |

For everything not specific to Claude Code, see the [deploy chapter's troubleshooting table](../20-deploy-kernel.md)
and [80 — Oddities](../80-oddities.md).
