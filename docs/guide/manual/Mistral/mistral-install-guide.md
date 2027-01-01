---
title: "Standing up catalyst for Mistral Vibe"
classification: Public
---

This guide takes a machine from nothing to a **Mistral Vibe** session (`vibe`, Mistral's terminal coding agent)
working inside a project that catalyst governs: the MCP server, a session-start hook that records the baseline and
injects the laws, an end-of-turn hook that keeps the deployment passing `catalyst check`, verification, headless runs,
and removal.

Other agents: [Claude Code](../Claude/claude-install-guide.md), [GitHub Copilot CLI](../Copilot/copilot-install-guide.md),
[VS Code (Copilot Chat)](../vscode/vscode-install-guide.md).

Written against kernel **0.144.1** (`cantica-tech/catalyst`: `scripts/catalyst/agents.py`, `agents/vibe.md`,
`framework/kernel/CLI.md`) and the Mistral Vibe documentation as of 2026-11-28 (`docs.mistral.ai/vibe/code/cli/…`:
configuration, configuration reference, MCP servers, hooks, work with the CLI). `catalyst agent install vibe`, its
uninstall were re-run on 0.144.1 in an empty home folder on macOS, and the hook tests of §9 in a governed project,
without a live Vibe. What the guide says of Vibe itself was not checked again since that date.

!!! note "Support level: `catalyst agent install vibe` (kernel 0.128.0 and later)"
    Since kernel 0.128.0, `catalyst agent install vibe` writes the MCP server table and both hooks for you (§7.1), in
    `$VIBE_HOME`, else `~/.vibe`; the session-start hook is `catalyst hook start --format vibe`, so no wrapper script
    is needed. `uninstall` removes only catalyst's tables. The tool permissions (§7.2) and the optional skill (§7.5)
    are left to you; §7.4 is the manual path for a kernel older than 0.128.0. Only Claude Code is tested end to end,
    and a full Vibe session has not been run: run §9 on your machine.

## Contents

1. [What you get](#1-what-you-get)
2. [The shape of the setup](#2-the-shape-of-the-setup)
3. [Prerequisites](#3-prerequisites)
4. [Step 1 — Start the identity provider](#4-step-1--start-the-identity-provider)
5. [Step 2 — Install the catalyst CLI and its launcher](#5-step-2--install-the-catalyst-cli-and-its-launcher)
6. [Step 3 — Install Mistral Vibe](#6-step-3--install-mistral-vibe)
7. [Step 4 — Wire catalyst into Vibe](#7-step-4--wire-catalyst-into-vibe)
8. [Step 5 — Put a project under catalyst, or open one](#8-step-5--put-a-project-under-catalyst-or-open-one)
9. [Step 6 — Verify the whole chain](#9-step-6--verify-the-whole-chain)
10. [Working day to day](#10-working-day-to-day)
11. [How the two hooks behave in Vibe](#11-how-the-two-hooks-behave-in-vibe)
12. [Running commands headless](#12-running-commands-headless)
13. [Permissions and trusted folders](#13-permissions-and-trusted-folders)
14. [Uninstall](#14-uninstall)
15. [Troubleshooting](#15-troubleshooting)
16. [What is still missing](#16-what-is-still-missing)

## 1. What you get

| Capability | How Vibe gets it | Notes |
|---|---|---|
| The CLI as a tool | The `catalyst mcp` server's `catalyst` tool, named **`catalyst_catalyst`** in Vibe | Vibe names MCP tools `{server}_{tool}` |
| The project's commands | The server's `command` tool, **`catalyst_command`** | Vibe's documentation covers MCP tools, not MCP prompts: ask for a command by name and Vibe calls `catalyst_command`, which returns the procedure |
| The laws and the project's state | A **`session_start` hook**: `catalyst hook start --format vibe` | Injected as `additional_context` with the next message |
| A session baseline | The same hook | What `catalyst check` already fails on, so only new failures block (ADR-002) |
| No turn ends with a broken deployment, with one gap when other sessions are at work (§11) | A **`post_agent` hook**: `catalyst hook stop --format gemini` | On new failures it answers `{"decision":"deny","reason":…}`; Vibe feeds the reason back as a new message and the model keeps working |
| Headless runs | `catalyst task` through `vibe -p` | `catalyst agent run` has no Vibe adapter (§12) |
| Sub-agents | Vibe's own | Vibe sub-agents inherit the parent's hooks |

Nothing is written into a project: no `.vibe/` folder, no `AGENTS.md`. The project holds `catalyst.toml` and nothing
else of catalyst (law L5).

## 2. The shape of the setup

```mermaid
flowchart LR
  subgraph User["Your user account (once per machine)"]
    C["~/.vibe/config.toml<br/>[[mcp_servers]] catalyst<br/>[tools.catalyst_*]"]
    H["~/.vibe/hooks.toml<br/>session_start + post_agent"]
    L["~/.catalyst/bin/catalyst"]
  end
  subgraph Home["~/.catalyst/projects/name/criterion"]
    Crit["rules, artifacts, journal, .venv"]
  end
  subgraph Proj["The project repository"]
    T["catalyst.toml"]
  end
  KC["Identity provider"]
  V["vibe session"] -- "stdio" --> C
  C -- "launcher mcp" --> L
  V -- "session_start, post_agent" --> H
  H -- "session_start: hook start --format vibe" --> L
  H -- "post_agent: hook stop --format gemini" --> L
  L --> Crit
  T -- "names" --> Crit
  L -- "verifies who signs" --> KC
```

## 3. Prerequisites

| Tool | Version | Why | Check |
|---|---|---|---|
| git | recent | criteria are git repositories | `git --version` |
| Python | ≥ 3.13 for catalyst; Vibe's installer brings its own | the catalyst CLI | `python3 --version` |
| uv | recent | installs Vibe; relocatable catalyst runtimes | `uv --version` |
| A Mistral API key | — | Vibe's models | — |
| Docker or Podman, with compose | recent | the local Keycloak, for the development provider | `docker compose version` |
| go-task (`task`) | 3.x (optional) | only for `catalyst task` | `task --version` |

## 4. Step 1 — Start the identity provider

Every signed write — `catalyst init` included — needs a verified identity: a person logged in with
`catalyst identity login`, or this machine's system account. The MCP server does not start the provider.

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

A criterion only you will use can skip the provider altogether: `catalyst init --mode jōshi` (0.126.0) makes your local
account its one person ([20 §2](../20-deploy-kernel.md)).

First-time bootstrap: [00 §3, step 2](../00-overview-and-runbook.md) and [50](../50-identity-users-mcp.md). With a
hosted provider, start nothing locally and confirm its issuer answers.

## 5. Step 2 — Install the catalyst CLI and its launcher

Get a `catalyst.pyz` (released: `cantica-tech/cantica-tech:catalyst/kernel/v<version>/`; from source:
`task build:cli` in `cantica-tech/catalyst`), then:

```sh
python3 <path>/catalyst.pyz runtime install
echo 'export PATH="$HOME/.catalyst/bin:$PATH"' >> ~/.zshrc   # or ~/.bashrc
exec $SHELL -l
which catalyst && catalyst --version && catalyst runtime status
```

`catalyst agent install vibe` refuses until the launcher exists, and writes its **absolute path** into Vibe's files
(Vibe's `config.toml` does not expand `$HOME`). Details: [20 §5](../20-deploy-kernel.md).

## 6. Step 3 — Install Mistral Vibe

```sh
curl -LsSf https://mistral.ai/vibe/install.sh | bash     # installs uv if needed, then `uv tool install mistral-vibe`
# or: uv tool install --python 3.14 mistral-vibe
vibe --version
vibe            # first run: the setup wizard asks for your API key (kept in the OS keyring or ~/.vibe/.env)
```

`MISTRAL_API_KEY` in the environment works too. Update later with `vibe update`. If you set `VIBE_HOME`, read
`~/.vibe/` below as `$VIBE_HOME/`: `catalyst agent install vibe` writes both `config.toml` and `hooks.toml` there.
Vibe's documentation does not say that `VIBE_HOME` moves `hooks.toml`; if Vibe does not run the hooks, check that.

## 7. Step 4 — Wire catalyst into Vibe

Once per machine, at user level (kernel 0.128.0 and later):

```sh
catalyst agent install vibe
catalyst agent status
```

Observed on 0.144.1:

```text
<HOME>/.vibe/config.toml: set [[mcp_servers]]
<HOME>/.vibe/hooks.toml: set [[hooks]]
note: Vibe shows MCP tools, not prompts: ask for a command by name, Vibe calls `catalyst_command`.
```

and, from `agent status`, `vibe  installed  config.toml [[mcp_servers]] yes, hooks.toml [[hooks]] yes`.

### 7.1 What it writes, exactly

Appended to `~/.vibe/config.toml` (observed on 0.144.1; the launcher's path is absolute):

```toml
[[mcp_servers]]
name = "catalyst"
transport = "stdio"
command = "/Users/you/.catalyst/bin/catalyst"
args = ["mcp"]
startup_timeout_sec = 30
tool_timeout_sec = 300
```

`startup_timeout_sec` (Vibe's default 10) covers a slow first start after an upgrade; `tool_timeout_sec` (default 60) a
`catalyst check` on a large criterion. The server is named `catalyst`, so its tools are `catalyst_catalyst` and
`catalyst_command`.

Appended to `~/.vibe/hooks.toml`:

```toml
[[hooks]]
name = "catalyst-session-start"
type = "session_start"
command = "/Users/you/.catalyst/bin/catalyst hook start --format vibe"
timeout = 60
description = "catalyst: record the session baseline, inject the project state and the laws"

[[hooks]]
name = "catalyst-stop"
type = "post_agent"
command = "/Users/you/.catalyst/bin/catalyst hook stop --format gemini"
timeout = 180
description = "catalyst: keep the turn going while it leaves new catalyst check failures"
```

Rules the installer follows (`scripts/catalyst/agents.py`):

- Only catalyst's tables change: they are found again by the launcher's path in their text, so your own
  `[[mcp_servers]]` and `[[hooks]]` tables are never touched. Re-running `install` replaces catalyst's.
- A file that held something of yours is backed up once as `<file>.before-catalyst`; a file catalyst created is not,
  and `uninstall` removes it once nothing of yours is left (observed: `~/.vibe` was gone after install then uninstall
  in an empty sandbox).
- Nothing is written into any project.

### 7.2 Tool permissions

The installer leaves these to you. In `~/.vibe/config.toml`:

```toml
[tools.catalyst_command]
permission = "always"   # returns a command's procedure; reads only

[tools.catalyst_catalyst]
permission = "ask"      # runs any catalyst verb, signed writes included
```

`"always"` on `catalyst_catalyst` is your decision to make: publishing verbs remain behind catalyst's exit-`3` assent
gate, but journaled writes do not. For headless runs it decides what succeeds (§12).

Check the file:

```sh
taplo check ~/.vibe/config.toml    # if Taplo is installed
```

### 7.3 Why these hooks

- `session_start` fires on `startup`, `resume`, `clear` and `fork`; each records a fresh baseline for the session id
  Vibe passes on standard input, with the `cwd` catalyst finds the project from. `--format vibe` (0.128.0) answers in
  Vibe's shape, `{"hook_specific_output": {"additional_context": …}}`, which Vibe adds to your next message. It
  cannot block a session, and catalyst's hook never tries to. Outside a project it prints nothing and exits `0`.
- `post_agent` fires when a turn ends with no pending tool calls — Vibe's equivalent of a Stop hook.
  `--format gemini` is the right shape: Vibe reads `decision: "deny"` with a `reason` and injects the reason as a new
  user message asking for another try. When nothing new fails, catalyst prints nothing and exits `0`, which Vibe treats
  as a pass-through.
- `timeout = 180`: the stop hook runs a full `catalyst check`.
- Do not set `strict` on these: it does not apply to `session_start` or `post_agent`.

### 7.4 By hand, for a kernel older than 0.128.0

An older kernel has no `vibe` agent (`catalyst agent install vibe` is an invalid choice, exit `2`) and no
`--format vibe`. Back up first:

```sh
cp ~/.vibe/config.toml ~/.vibe/config.toml.before-catalyst
[ -f ~/.vibe/hooks.toml ] && cp ~/.vibe/hooks.toml ~/.vibe/hooks.toml.before-catalyst
```

Register the server with Vibe's own command (or append §7.1's `[[mcp_servers]]` table by hand):

```sh
vibe mcp add catalyst --transport stdio --command "$HOME/.catalyst/bin/catalyst" --arg mcp
```

Such a kernel's `hook start --format json` answers in the `hookSpecificOutput.additionalContext` shape, and Vibe treats
any output it cannot read as a hook failure, so translate it with a wrapper, `~/.vibe/catalyst-session-start.sh`
(then `chmod +x` it):

```sh
#!/bin/sh
# Vibe session_start hook for catalyst (kernels before 0.128.0): records the session's baseline and
# hands catalyst's session brief (project state + laws) to Vibe as additional context.
CATALYST="${CATALYST_HOME:-$HOME/.catalyst}/bin/catalyst"
"$CATALYST" hook start --format json | python3 -c '
import json, sys
raw = sys.stdin.read().strip()
if not raw:
    sys.exit(0)  # outside a catalyst project: nothing to add
text = json.loads(raw).get("hookSpecificOutput", {}).get("additionalContext", "")
if text:
    print(json.dumps({"hook_specific_output": {"additional_context": text}}))
'
```

Then the hooks of §7.1 in `~/.vibe/hooks.toml`, with `command = "\"$HOME/.vibe/catalyst-session-start.sh\""` for
`catalyst-session-start` (hook commands run in a shell, so `$HOME` expands there, unlike in `config.toml`).

### 7.5 Optional: a user-level skill for the commands

Vibe loads skills from `~/.vibe/skills/<name>/SKILL.md`. A short one makes "run `/check-rules`" reliably become a
`catalyst_command` call, without putting anything in the project. Save as
`~/.vibe/skills/catalyst-commands/SKILL.md`:

```markdown
---
name: catalyst-commands
description: Run a catalyst command (check-rules, create, status, show-backlog, sync-framework, …) in a project that has a catalyst.toml at its root. Use when the user names a catalyst command, with or without a leading slash.
---

# catalyst-commands

1. Call the `catalyst_command` tool with `name` set to the command (without the slash), `arguments` set to the rest
   of the user's words, and `cwd` set to your working directory. With no `name`, it lists the commands.
2. Follow the procedure it returns, step by step. Run catalyst verbs with the `catalyst_catalyst` tool.
3. A verb that exits 3 is asking for the user's assent: show what it printed and re-run with `--yes` only after the
   user says yes.
4. End with `catalyst check` and report what you did and what you checked.
```

## 8. Step 5 — Put a project under catalyst, or open one

### 8.1 A project new to catalyst

Install only on an explicit request (law L8). Ask Vibe in the project: *"Install catalyst in this project, module
software-engineering, following BOOTSTRAP.md from the catalyst repository."* Vibe loads `AGENTS.md`, which sends
it to its entry, `agents/vibe.md`.

The mechanical step, if you run it yourself from the project root:

```sh
catalyst init \
  --name <project-name> \
  --module software-engineering --module-dir <module checkout or unzipped release> \
  --identity-issuer http://localhost:8080/realms/catalyst \
  --git-username <git-username> \
  --rule-doc business-rules:br \
  --agent vibe
```

Since 0.132.0 this prints a proposal (providers and pull-request gates) and exits `3`; re-run it with `--yes` once you
agree. For a one-person criterion, use `--mode jōshi` instead of `--identity-issuer`. `--agent` takes any id; `vibe` is the one to use, because `catalyst task` runs `<agent> -p` and Vibe's binary is
`vibe`. All flags: [20 §7](../20-deploy-kernel.md); the judgment steps after it: [20 §8](../20-deploy-kernel.md).

### 8.2 A project that already uses catalyst

```sh
cd <project>
catalyst open --agent vibe
```

This readies the criterion and its runtime on this machine and records, for you only, that you work with Vibe
(`~/.catalyst/projects/<name>/agent`). `catalyst.toml` is not changed.

### 8.3 Sign in

```sh
catalyst identity status
catalyst identity whoami
catalyst identity login     # if you are not logged in
```

## 9. Step 6 — Verify the whole chain

In a terminal, at the project root:

```sh
catalyst where
catalyst check
catalyst open
```

Test the two hooks exactly as Vibe will run them, with a throw-away session id (the baseline is pruned after a week):

```sh
echo "{\"cwd\":\"$PWD\",\"session_id\":\"manual-test\",\"hook_event_name\":\"session_start\"}" \
  | catalyst hook start --format vibe | python3 -m json.tool | head -20

echo "{\"cwd\":\"$PWD\",\"session_id\":\"manual-test\",\"hook_event_name\":\"post_agent\"}" \
  | catalyst hook stop --format gemini; echo "exit $?"

echo '{"cwd":"/tmp","session_id":"manual-test"}' | catalyst hook start --format vibe; echo "exit $?"
```

(With the manual wiring of §7.4, test `~/.vibe/catalyst-session-start.sh` in place of `catalyst hook start --format
vibe`.)

Expected (observed on 0.144.1, but for the failure in 2):

1. A JSON object `{"hook_specific_output": {"additional_context": "catalyst: <name> — criterion … (home) …"}}` holding
   the project's state and the laws (about 5 KB).
2. No output and `exit 0` on a healthy deployment; `{"decision": "deny", "reason": "catalyst checks failed — …"}` when
   this session introduced a failure.
3. No output and `exit 0`: outside a project nothing happens.

Then in Vibe, started from the project:

1. `/mcp` (or `/mcp status`) — `catalyst` is listed, connected, with its tools.
2. *"Which catalyst laws apply here?"* — answered from the injected context.
3. *"Use catalyst_catalyst to run `where`."* — Vibe asks (permission `ask`), then reports the criterion.
4. *"Run the catalyst command check-rules."* — Vibe calls `catalyst_command`, then follows the procedure.

## 10. Working day to day

- **Start `vibe` in the project** (or a folder inside it). The server serves the project of the client's roots, else
  its working directory, else the `cwd` a tool call passes.
- **Commands** are the deployment's `CODE-OF-CONDUCT.md` §4 (`catalyst spec` lists them). Name one in plain words, or
  with a slash if Vibe does not take it as one of its own commands. The procedure comes from `catalyst_command`, read at
  runtime, so it is right after every `/sync-framework`.
- **State the tier** (chore, fix, feature) before work starts (law L2).
- **The assent gate** (law L3): a command that would publish exits `3` and prints its plan; Vibe shows it and re-runs
  with `--yes` only after your yes.
- **Who signs**: with no one logged in, the session context says so and the system account signs. Log in when your
  own signature is required.

## 11. How the two hooks behave in Vibe

```mermaid
sequenceDiagram
  participant V as Vibe
  participant W as hook start --format vibe
  participant HT as hook stop --format gemini
  participant Crit as criterion (git dir)
  V->>W: session_start (session_id, cwd, source)
  W->>Crit: record the baseline
  W-->>V: hook_specific_output.additional_context = laws + state
  Note over V: the turn runs...
  V->>HT: post_agent (session_id, cwd, response_text)
  HT->>HT: catalyst check
  alt nothing new failing
    HT-->>V: no output, exit 0 (pass-through)
  else new failures
    HT-->>V: {"decision":"deny","reason":"…"}
    V->>V: reason becomes a new user message, the model retries (max 3 per turn)
  end
```

- **Only new failures block** (ADR-002); older ones are reported on standard error and counted.
- **In a project the session did not start in** there is no baseline, so older failures block there too, but since
  0.144.1 not the files another session wrote.
- **Vibe's own files can slip through when another session is at work.** Only Claude Code and Copilot have the hook that
  records which session wrote a file (`catalyst hook edit`), so what Vibe writes is in no record. While Vibe is alone in
  the project, a new unjournaled file blocks its turn as it should. When another session was at work there, from an hour
  before Vibe's started, the file is only reported as nobody's (since 0.144.0). If you run Vibe beside another agent, ask
  it to run `catalyst check` and journal its own files before it finishes.
- **No endless loop**: Vibe does not send catalyst's `stop_hook_active` flag, but caps `post_agent` and `post_llm`
  retries at three per turn. After the third, the turn ends with the failures still reported.
- **Fails closed**: a crash inside the check answers `deny` with the reason.
- **Sub-agents inherit the hooks**, so a sub-agent's turn is checked too.
- **Outside a project** both hooks are silent pass-throughs.
- `governance = "suspended"` in `catalyst.toml` (an owner's decision) turns the stop check off.

## 12. Running commands headless

### 12.1 `catalyst task`

With `vibe` recorded (`catalyst open --agent vibe`), each task runs `vibe -p "/<name> <arguments>"` from the project
root:

```sh
catalyst task check-rules
catalyst task create -- bug "The export drops the last row"
```

In programmatic mode Vibe denies every tool call that needs approval — catalyst passes no flag that widens
permissions — so allow the catalyst tools you need in `config.toml` (§7.2). To bound the run, set your own command:

```sh
AGENT_CMD="vibe --max-turns 30 -p" catalyst task check-rules
```

Adding `--auto-approve` (`--yolo`) there approves every tool, Vibe's own included: that is your choice, not catalyst's
default. Vibe's exit codes: `0` finished, `1` could not start, `2` model or runtime failure, `3` stopped early (a
limit, or the model declined).

### 12.2 `catalyst agent run`

Not available for Vibe in 0.144.1: the run adapters are `claude-code`, `copilot` and `gemini` only
(`scripts/catalyst/run.py`), so `catalyst agent run` with `vibe` recorded exits `1` (*no run adapter for agent 'vibe'
yet*), and no run log, token count or cost is recorded. Use `catalyst task`, or Vibe's own
`--output json|streaming` and `--output-dir` for a transcript.

## 13. Permissions and trusted folders

- Everything in this guide is **user-level** configuration, which Vibe always loads. Trusting the project folder is
  **not** needed for catalyst.
- Project-level Vibe configuration (`.vibe/config.toml`, `.vibe/hooks.toml`, `AGENTS.md` in the repository) is loaded
  only in trusted folders — and catalyst never puts any there.
- If you trust a folder whose `.vibe/hooks.toml` defines a hook named `catalyst-stop` or `catalyst-session-start`,
  that project entry replaces yours (the project file wins on a name clash).
- An administrator can disable MCP entirely (`enable_mcp = false`) or auto-approval; catalyst's tools then do not load.

## 14. Uninstall

```sh
catalyst agent uninstall vibe
catalyst agent status
```

Observed on 0.144.1:

```text
<HOME>/.vibe/config.toml: removed [[mcp_servers]]
<HOME>/.vibe/hooks.toml: removed [[hooks]]
```

This removes only catalyst's `[[mcp_servers]]` and `[[hooks]]` tables. Then remove, by hand, what you added yourself:

- the `[tools.catalyst_command]` and `[tools.catalyst_catalyst]` tables from `~/.vibe/config.toml`;
- `~/.vibe/skills/catalyst-commands/`, if you made it.

With the manual wiring of §7.4, run `vibe mcp remove catalyst`, delete the two `[[hooks]]` entries named `catalyst-*`
and `~/.vibe/catalyst-session-start.sh`, or restore the `*.before-catalyst` copies if you changed nothing else since.
Projects and criteria are untouched.

## 15. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `catalyst agent install vibe`: invalid choice (exit `2`) | A kernel older than 0.128.0 | Upgrade, or wire by hand (§7.4) |
| `no launcher at …` on `agent install vibe` | No runtime yet | §5 |
| `/mcp` shows `catalyst` failed to start | Path not absolute, launcher missing, or no runtime | Absolute path in `command`; `catalyst runtime status`; `catalyst runtime install` |
| Server times out at start | First start after an upgrade | Raise `startup_timeout_sec` |
| `catalyst_catalyst` times out on `check` | Large criterion | Raise `tool_timeout_sec` |
| Laws never appear in the session | Session-start hook not running | `catalyst agent status`; run the §9 test; check the hook `name` is unique; with `VIBE_HOME` set, check where Vibe reads `hooks.toml` (§6) |
| Hook warning about invalid output | §7.4's wrapper printed non-JSON (for example `python3` missing) | Run the §9 test; make sure `python3` is on the hook shell's `PATH`, or use `catalyst agent install vibe` |
| Every turn is retried for old failures | No baseline: the session started in another project, or the session-start hook did not run | Start `vibe` in the project itself; check the hook with the §9 test; the deny reason names the cause |
| The stop hook reports a file "no session is recorded as writing" and lets the turn end | Another session was at work here, and Vibe's files are in no record (§11) | Journal it if Vibe wrote it |
| The turn ends with failures still there | Vibe's three-retry cap reached | Ask Vibe to run `catalyst check` and fix the rest, or fix it yourself |
| Headless `catalyst task` does nothing useful | Tools denied in programmatic mode | Allow the catalyst tools (§7.2), or choose an `AGENT_CMD` |
| `catalyst agent run --agent vibe` exits `1` | No adapter | Use `catalyst task` |
| `no verified identity` | Provider down or still starting, or login expired | `catalyst identity start` (§4); `catalyst identity login` |
| A command exits `3` | Assent gate (`catalyst init` too, since 0.132.0) | Read the plan; `--yes` only after your yes |

## 16. What is still missing

Kernel 0.128.0 (REQ-000133) added `catalyst agent install vibe` (the `[[mcp_servers]]` and `[[hooks]]` tables, with
backups, catalyst-only removal and a `vibe` row in `agent status`) and `hook start --format vibe`. As of 0.144.1, two
pieces are still to come, for whoever adds them to `cantica-tech/catalyst`:

- **An edit hook**, so that what Vibe writes is recorded as its session's (`scripts/catalyst/agents.py`, §11).
- **An `agent run` adapter** (`scripts/catalyst/run.py`) reading `vibe -p … --output streaming` (one JSON object per
  message), mapping its tool calls, denials and usage to catalyst's run events.
