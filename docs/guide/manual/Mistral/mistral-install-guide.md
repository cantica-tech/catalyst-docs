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

Written against kernel **0.125.1** and the Mistral Vibe documentation as of 2026-11-28
(`docs.mistral.ai/vibe/code/cli/…`: configuration, configuration reference, MCP servers, hooks, work with the CLI).

!!! note "Support level: `catalyst agent install vibe` (kernel 0.128.0 and later)"
    From kernel 0.128.0, `catalyst agent install vibe` writes §7's MCP server table and both hooks for you (the
    session-start hook as `catalyst hook start --format vibe`, so the wrapper script of §7.3 is not needed), in
    `$VIBE_HOME`, else `~/.vibe`; `uninstall` removes only catalyst's tables. §7 stays as the manual path for an
    older kernel, and for the tool permissions of §7.2 and the skill of §7.5, which the installer leaves to you.
    A full Vibe session has not been run. Run §9 on your machine.

## Contents

1. [What you get](#1-what-you-get)
2. [The shape of the setup](#2-the-shape-of-the-setup)
3. [Prerequisites](#3-prerequisites)
4. [Step 1 — Start the identity provider](#4-step-1--start-the-identity-provider)
5. [Step 2 — Install the catalyst CLI and its launcher](#5-step-2--install-the-catalyst-cli-and-its-launcher)
6. [Step 3 — Install Mistral Vibe](#6-step-3--install-mistral-vibe)
7. [Step 4 — Wire catalyst into Vibe, by hand](#7-step-4--wire-catalyst-into-vibe-by-hand)
8. [Step 5 — Put a project under catalyst, or open one](#8-step-5--put-a-project-under-catalyst-or-open-one)
9. [Step 6 — Verify the whole chain](#9-step-6--verify-the-whole-chain)
10. [Working day to day](#10-working-day-to-day)
11. [How the two hooks behave in Vibe](#11-how-the-two-hooks-behave-in-vibe)
12. [Running commands headless](#12-running-commands-headless)
13. [Permissions and trusted folders](#13-permissions-and-trusted-folders)
14. [Uninstall](#14-uninstall)
15. [Troubleshooting](#15-troubleshooting)
16. [What a built-in adapter would change](#16-what-a-built-in-adapter-would-change)

## 1. What you get

| Capability | How Vibe gets it | Notes |
|---|---|---|
| The CLI as a tool | The `catalyst mcp` server's `catalyst` tool, named **`catalyst_catalyst`** in Vibe | Vibe names MCP tools `{server}_{tool}` |
| The project's commands | The server's `command` tool, **`catalyst_command`** | Vibe's documentation covers MCP tools, not MCP prompts: ask for a command by name and Vibe calls `catalyst_command`, which returns the procedure |
| The laws and the project's state | A **`session_start` hook** (a small wrapper around `catalyst hook start --format json`) | Injected as `additional_context` with the next message |
| A session baseline | The same hook | What `catalyst check` already fails on, so only new failures block (ADR-002) |
| No turn ends with a broken deployment | A **`post_agent` hook**: `catalyst hook stop --format gemini` | On new failures it answers `{"decision":"deny","reason":…}`; Vibe feeds the reason back as a new message and the model keeps working |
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
    W["~/.vibe/catalyst-session-start.sh"]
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
  V -- "session_start" --> H
  H --> W
  W -- "hook start --format json" --> L
  H -- "post_agent: hook stop --format gemini" --> L
  L --> Crit
  T -- "names" --> Crit
  L -- "verifies who signs" --> KC
```

## 3. Prerequisites

| Tool | Version | Why | Check |
|---|---|---|---|
| git | recent | criteria are git repositories | `git --version` |
| Python | ≥ 3.11 for catalyst; Vibe's installer brings its own | the catalyst CLI, the session-start wrapper | `python3 --version` |
| uv | recent | installs Vibe; relocatable catalyst runtimes | `uv --version` |
| A Mistral API key | — | Vibe's models | — |
| Docker or Podman, with compose | recent | the local Keycloak, for the development provider | `docker compose version` |
| go-task (`task`) | 3.x (optional) | only for `catalyst task` | `task --version` |

## 4. Step 1 — Start the identity provider

Every signed write — `catalyst init` included — needs a verified identity: a person logged in with
`catalyst identity login`, or this machine's system account. The MCP server does not start the provider.

For the local development provider, from a checkout of `cantica-tech/catalyst-users`:

```sh
uv sync --all-extras           # once per checkout
docker compose up -d           # Keycloak on 127.0.0.1:8080, realm "catalyst"
until curl -sf http://localhost:8080/realms/catalyst/.well-known/openid-configuration >/dev/null; do sleep 2; done
docker compose ps
uv run catalyst-users whoami --system
```

First-time bootstrap: [00 §3, step 2](../00-overview-and-runbook.md) and [50](../50-identity-users-mcp.md). With a
hosted provider, skip Compose and confirm its issuer answers.

## 5. Step 2 — Install the catalyst CLI and its launcher

Get a `catalyst.pyz` (released: `cantica-tech/cantica-tech:catalyst/kernel/v<version>/`; from source:
`task build:cli` in `cantica-tech/catalyst`), then:

```sh
python3 <path>/catalyst.pyz runtime install
echo 'export PATH="$HOME/.catalyst/bin:$PATH"' >> ~/.zshrc   # or ~/.bashrc
exec $SHELL -l
which catalyst && catalyst --version && catalyst runtime status
```

Note the launcher's **absolute path** (`echo "$HOME/.catalyst/bin/catalyst"`): Vibe's `config.toml` does not expand
`$HOME`. Details: [20 §5](../20-deploy-kernel.md).

## 6. Step 3 — Install Mistral Vibe

```sh
curl -LsSf https://mistral.ai/vibe/install.sh | bash     # installs uv if needed, then `uv tool install mistral-vibe`
# or: uv tool install --python 3.14 mistral-vibe
vibe --version
vibe            # first run: the setup wizard asks for your API key (kept in the OS keyring or ~/.vibe/.env)
```

`MISTRAL_API_KEY` in the environment works too. Update later with `vibe update`. If you set `VIBE_HOME`, read
`~/.vibe/` below as `$VIBE_HOME/` for `config.toml` and the wrapper script; Vibe's documentation does not say that
`VIBE_HOME` moves `hooks.toml`, so keep `hooks.toml` in `~/.vibe/`.

## 7. Step 4 — Wire catalyst into Vibe, by hand

From kernel 0.128.0, one command does §7.1, §7.3 and §7.4:

```sh
catalyst agent install vibe
```

The rest of this section is the same wiring by hand, for an older kernel. All three pieces are user-level. Back up
first:

```sh
cp ~/.vibe/config.toml ~/.vibe/config.toml.before-catalyst
[ -f ~/.vibe/hooks.toml ] && cp ~/.vibe/hooks.toml ~/.vibe/hooks.toml.before-catalyst
```

### 7.1 The MCP server

With Vibe's own command (preferred — it writes the same entry):

```sh
vibe mcp add catalyst --transport stdio --command "$HOME/.catalyst/bin/catalyst" --arg mcp
```

or by hand, appended to `~/.vibe/config.toml` (the path must be absolute):

```toml
[[mcp_servers]]
name = "catalyst"
transport = "stdio"
command = "/Users/you/.catalyst/bin/catalyst"
args = ["mcp"]
startup_timeout_sec = 30   # default 10; the first start after an upgrade may be slow
tool_timeout_sec = 300     # default 60; `catalyst check` on a large criterion can take longer
```

Name the server exactly `catalyst`: the tool names below (`catalyst_catalyst`, `catalyst_command`) and the wrapper's
note depend on it.

### 7.2 Tool permissions

Still in `~/.vibe/config.toml`:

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

### 7.3 The session-start wrapper

catalyst's `hook start --format json` answers in the `hookSpecificOutput.additionalContext` shape (Codex, Copilot,
Gemini). Vibe reads `hook_specific_output.additional_context`, and treats non-JSON output as a hook failure. This
wrapper translates, and adds one line telling the model how to reach catalyst's commands. Save it as
`~/.vibe/catalyst-session-start.sh`:

```sh
#!/bin/sh
# Vibe session_start hook for catalyst: records the session's baseline and hands
# catalyst's session brief (project state + laws) to Vibe as additional context.
CATALYST="${CATALYST_HOME:-$HOME/.catalyst}/bin/catalyst"
"$CATALYST" hook start --format json | python3 -c '
import json, sys
raw = sys.stdin.read().strip()
if not raw:
    sys.exit(0)  # outside a catalyst project: nothing to add
text = json.loads(raw).get("hookSpecificOutput", {}).get("additionalContext", "")
if text:
    note = ("catalyst governs this project. Run its commands through the catalyst MCP server: "
            "catalyst_command returns a command procedure, catalyst_catalyst runs the CLI.")
    print(json.dumps({"hook_specific_output": {"additional_context": note + "\n\n" + text}}))
'
```

```sh
chmod +x ~/.vibe/catalyst-session-start.sh
```

Vibe's JSON input (with `session_id` and `cwd`) reaches `catalyst hook start` on its standard input through the
pipe, so catalyst finds the project from `cwd` and records the baseline under that session id.

### 7.4 The hooks

Create or extend `~/.vibe/hooks.toml`:

```toml
[[hooks]]
name = "catalyst-session-start"
type = "session_start"
command = "\"$HOME/.vibe/catalyst-session-start.sh\""
timeout = 60
description = "catalyst: record the session baseline, inject the project state and the laws"

[[hooks]]
name = "catalyst-stop"
type = "post_agent"
command = "\"${CATALYST_HOME:-$HOME/.catalyst}/bin/catalyst\" hook stop --format gemini"
timeout = 180
description = "catalyst: keep the turn going while it leaves new catalyst check failures"
```

Why these choices:

- `session_start` fires on `startup`, `resume`, `clear` and `fork`; each records a fresh baseline for the session id
  Vibe passes. Its `additional_context` is added to your next message. It cannot block a session, and catalyst's hook
  never tries to.
- `post_agent` fires when a turn ends with no pending tool calls — Vibe's equivalent of a Stop hook.
  `--format gemini` is the right shape: Vibe reads `decision: "deny"` with a `reason` and injects the reason as a new
  user message asking for another try. When nothing new fails, catalyst prints nothing and exits `0`, which Vibe treats
  as a pass-through.
- Hook commands run in a shell, so `$HOME` and `${CATALYST_HOME:-…}` expand here (unlike in `config.toml`).
- `timeout = 180`: the stop hook runs a full `catalyst check`.
- Do not set `strict` on these: it does not apply to `session_start` or `post_agent`.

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

`--agent` takes any id; `vibe` is the one to use, because `catalyst task` runs `<agent> -p` and Vibe's binary is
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
  | ~/.vibe/catalyst-session-start.sh | python3 -m json.tool | head -20

echo "{\"cwd\":\"$PWD\",\"session_id\":\"manual-test\",\"hook_event_name\":\"post_agent\"}" \
  | catalyst hook stop --format gemini; echo "exit $?"

echo '{"cwd":"/tmp","session_id":"manual-test"}' | ~/.vibe/catalyst-session-start.sh; echo "exit $?"
```

Expected:

1. A JSON object `{"hook_specific_output": {"additional_context": "catalyst governs this project. …"}}` holding the
   project's state and the laws (about 4 KB).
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
  participant W as catalyst-session-start.sh
  participant HT as hook stop --format gemini
  participant Crit as criterion (git dir)
  V->>W: session_start (session_id, cwd, source)
  W->>Crit: hook start records the baseline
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

Not available for Vibe: there is no adapter, so `catalyst agent run --agent vibe` exits `1` (*no run adapter for agent
'vibe'*), and no run log, token count or cost is recorded. Use `catalyst task`, or Vibe's own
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
vibe mcp remove catalyst
```

Then remove, by hand:

- the `[tools.catalyst_command]` and `[tools.catalyst_catalyst]` tables from `~/.vibe/config.toml`;
- the two `[[hooks]]` entries named `catalyst-*` from `~/.vibe/hooks.toml`;
- `~/.vibe/catalyst-session-start.sh` and, if you made it, `~/.vibe/skills/catalyst-commands/`.

Or restore the `*.before-catalyst` copies if you changed nothing else since. Projects and criteria are untouched.

## 15. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `catalyst agent install vibe`: invalid choice (exit `2`) | No built-in Vibe adapter | Wire by hand (§7) |
| `/mcp` shows `catalyst` failed to start | Path not absolute, launcher missing, or no runtime | Absolute path in `command`; `catalyst runtime status`; `catalyst runtime install` |
| Server times out at start | First start after an upgrade | Raise `startup_timeout_sec` |
| `catalyst_catalyst` times out on `check` | Large criterion | Raise `tool_timeout_sec` |
| Laws never appear in the session | Session-start hook not running, or not executable | `chmod +x`; run the §9 test; check the hook `name` is unique |
| Hook warning about invalid output | The wrapper printed non-JSON (for example `python3` missing) | Run the §9 test; make sure `python3` is on the hook shell's `PATH` |
| Every turn is retried for old failures | No baseline for the session id | Check the session-start hook ran; the deny reason says *no baseline for this session* |
| The turn ends with failures still there | Vibe's three-retry cap reached | Ask Vibe to run `catalyst check` and fix the rest, or fix it yourself |
| Headless `catalyst task` does nothing useful | Tools denied in programmatic mode | Allow the catalyst tools (§7.2), or choose an `AGENT_CMD` |
| `catalyst agent run --agent vibe` exits `1` | No adapter | Use `catalyst task` |
| `no verified identity` | Provider down or login expired | §4; `catalyst identity login` |
| A command exits `3` | Assent gate | Read the plan; `--yes` only after your yes |

## 16. What a built-in adapter would change

For whoever adds Vibe to `cantica-tech/catalyst` (`scripts/catalyst/agents.py`, `run.py`, `check.py`), this is the gap
the manual wiring covers:

- **`catalyst agent install vibe`**: a `[[mcp_servers]]` table in `config.toml` (TOML, like Codex's), the two
  `[[hooks]]` entries in `hooks.toml`, backups and catalyst-only removal, plus a `vibe` row in `agent status`.
- **A `vibe` format for `hook start`**: `{"hook_specific_output": {"additional_context": …}}`, which would make the
  wrapper script unnecessary. `hook stop --format gemini` already fits `post_agent`.
- **An `agent run` adapter** reading `vibe -p … --output streaming` (one JSON object per message), mapping its tool
  calls, denials and usage to catalyst's run events.

The first two are done in kernel 0.128.0 (REQ-000133): `catalyst agent install vibe` and `hook start --format
vibe`. The `agent run` adapter is still to come.
