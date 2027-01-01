---
title: "Standing up catalyst for VS Code (Copilot Chat agent mode)"
classification: Public
---

This guide takes a machine from nothing to **GitHub Copilot Chat in VS Code**, in agent mode, working inside a
project that catalyst governs. It covers the MCP server registration, how to get the end-of-turn check and the session
baseline into VS Code (they come from the Copilot hooks), multi-root workspaces, verification, and removal.

The terminal agent has its own guide, [GitHub Copilot CLI](../Copilot/copilot-install-guide.md), and so do
[Claude Code](../Claude/claude-install-guide.md) and [Mistral Vibe](../Mistral/mistral-install-guide.md). Catalyst Studio, catalyst's own VS Code
extension (views, editor, Users panel), is a separate piece: see [70 — Catalyst Studio](../70-catalyst-ui.md). It works
beside Copilot Chat; with Copilot as its agent, its agent calls open in Copilot Chat (since 0.96.0). Its current
release, 0.98.4, is on the VS Code Marketplace as
`CanticaTech.catalyst-host-vscode` (`code --install-extension CanticaTech.catalyst-host-vscode`), and as a `.vsix` in
`cantica-tech/cantica-tech:catalyst/vsix/v0.98.4/catalyst-host-vscode-v0.98.4.vsix`.

Written against kernel **0.144.1**, from `cantica-tech/catalyst` (`scripts/catalyst/agents.py`,
`scripts/catalyst/mcp.py`, `scripts/catalyst/check.py`, `framework/kernel/CLI.md`, `COPILOT.md`).
`catalyst agent install vscode` and `copilot` were re-run on 0.144.1 in an empty home folder on macOS, without a live
VS Code.

!!! warning "Support level"
    Only Claude Code is tested end to end by the owner. The VS Code wiring is shipped and unit-tested, but not
    exercised against a live VS Code by the owner. Run the verification in §9 and report rough edges.

## Contents

1. [What you get](#1-what-you-get)
2. [The shape of the setup](#2-the-shape-of-the-setup)
3. [Prerequisites](#3-prerequisites)
4. [Step 1 — Start the identity provider](#4-step-1--start-the-identity-provider)
5. [Step 2 — Install the catalyst CLI and its launcher](#5-step-2--install-the-catalyst-cli-and-its-launcher)
6. [Step 3 — Prepare VS Code and Copilot Chat](#6-step-3--prepare-vs-code-and-copilot-chat)
7. [Step 4 — Wire catalyst into VS Code](#7-step-4--wire-catalyst-into-vs-code)
8. [Step 5 — Put a project under catalyst, or open one](#8-step-5--put-a-project-under-catalyst-or-open-one)
9. [Step 6 — Verify the whole chain](#9-step-6--verify-the-whole-chain)
10. [Working day to day](#10-working-day-to-day)
11. [Multi-root workspaces](#11-multi-root-workspaces)
12. [The hooks in VS Code](#12-the-hooks-in-vs-code)
13. [Headless runs](#13-headless-runs)
14. [Permissions and trust](#14-permissions-and-trust)
15. [Uninstall](#15-uninstall)
16. [Troubleshooting](#16-troubleshooting)

## 1. What you get

| Capability | How VS Code gets it | Notes |
|---|---|---|
| The project's commands as chat prompts | The `catalyst mcp` server's **prompts** | In the chat box: `/mcp.catalyst.<command>` (VS Code may show it as `/catalyst.<command>`) |
| The CLI as a tool | The server's **`catalyst` tool** | Agent mode only; enable it in the tools picker |
| A command's procedure on demand | The server's **`command` tool** | Same text as the prompt |
| The laws | The server's **instructions**, and the session-start hook's context when installed | See §12: the server's instructions are computed before VS Code sends its folders, so the hook is the dependable route |
| Session baseline and end-of-turn check | The **Copilot hooks** (`catalyst agent install copilot`) | `catalyst agent install vscode` installs no hooks of its own; VS Code's agent reads `~/.copilot/hooks` |
| Headless runs | — | There is no VS Code command-line agent; use Copilot CLI for `catalyst agent run` / `catalyst task` (§13) |

Nothing is written into a project — not `.vscode/mcp.json`, not `.github/copilot-instructions.md`. The project holds
`catalyst.toml` and nothing else of catalyst (law L5).

## 2. The shape of the setup

```mermaid
flowchart LR
  subgraph User["Your user account (once per machine)"]
    VM["VS Code user mcp.json<br/>servers.catalyst (stdio)"]
    H["~/.copilot/hooks/catalyst.json<br/>(from agent install copilot)"]
    L["~/.catalyst/bin/catalyst"]
  end
  subgraph Home["~/.catalyst/projects/name/criterion"]
    Crit["rules, artifacts, journal, .venv"]
  end
  subgraph WS["VS Code window"]
    F["workspace folder(s)<br/>one holds catalyst.toml"]
    Chat["Copilot Chat, agent mode"]
  end
  KC["Identity provider"]
  Chat -- "stdio" --> VM
  VM -- "launcher mcp" --> L
  Chat -. "sessionStart / agentStop" .-> H
  H --> L
  L --> Crit
  F -- "roots/list" --> VM
  L -- "verifies who signs" --> KC
```

Three processes are involved, and installing one does not start the others: the **catalyst CLI and criterion**, the
**MCP server** VS Code starts on demand, and the **identity provider**.

## 3. Prerequisites

| Tool | Version | Why | Check |
|---|---|---|---|
| VS Code (stable) | recent, with MCP support in agent mode | the editor | `code --version` |
| GitHub Copilot and Copilot Chat extensions | current | the agent | Extensions view |
| A GitHub account with a Copilot plan | — | Copilot | — |
| git, Python ≥ 3.13, uv | — | the catalyst CLI | `python3 --version` |
| Docker or Podman, with compose | — | the local Keycloak, for the development provider | `docker compose version` |
| Copilot CLI (optional) | — | headless runs (§13) | `copilot --version` |

`catalyst agent install vscode` writes into **VS Code stable's** user profile (`Code/User`). VS Code Insiders, VSCodium
and other forks keep their profile elsewhere: add the entry of §7.1 to their `mcp.json` by hand.

## 4. Step 1 — Start the identity provider

Every signed write needs a verified identity: a person logged in with `catalyst identity login`, or the machine's
system account. Registering the MCP server does not start the provider.

For the local development provider, you need a checkout of `cantica-tech/catalyst-users`. Once the launcher of Step 2
exists, one command starts it and waits until it answers:

```sh
catalyst identity start --dir <catalyst-users checkout>   # later starts reuse the last checkout
```

It runs `docker compose up -d` there and waits up to 90 seconds for the realm (`--wait` changes that). Since 0.144.0 it
also opens Docker Desktop when Docker is not running. Run it whenever the provider is stopped, such as after a restart
of the machine; `catalyst identity stop` stops it.

Before the launcher exists, or to do it by hand, from the root of the checkout:

```sh
uv sync --all-extras           # once per checkout
docker compose up -d           # Keycloak on 127.0.0.1:8080, realm "catalyst", data in .keycloack/
until curl -sf http://localhost:8080/realms/catalyst/.well-known/openid-configuration >/dev/null; do sleep 2; done
docker compose ps
uv run catalyst-users whoami --system
```

`whoami --system` names the machine's system account; it answers only after the first-time setup below. A criterion
only you will use can skip the provider altogether: `catalyst init --mode jōshi` (0.126.0) makes your local account its
one person ([20 §2](../20-deploy-kernel.md)).

This development service binds to loopback only; never expose it or reuse its development credentials elsewhere. The
first-time bootstrap (realm administrator, `catalyst-users setup`, role provisioning) is in
[00 §3, step 2](../00-overview-and-runbook.md), [50](../50-identity-users-mcp.md) and catalyst-users' own
[setup runbook](https://github.com/cantica-tech/catalyst-users/blob/development/docs/start-and-setup.md); it is done
once per machine, not at each session. With a hosted provider, start nothing locally and confirm the issuer answers.
Use one host spelling (`localhost`) everywhere: Keycloak issues its tokens for that host.

## 5. Step 2 — Install the catalyst CLI and its launcher

Get a `catalyst.pyz` (released: `cantica-tech/cantica-tech:catalyst/kernel/v<version>/`; from source:
`task build:cli` in `cantica-tech/catalyst`), then:

```sh
python3 <path>/catalyst.pyz runtime install
echo 'export PATH="$HOME/.catalyst/bin:$PATH"' >> ~/.zshrc   # or ~/.bashrc
exec $SHELL -l
which catalyst && catalyst --version && catalyst runtime status
```

VS Code starts the server with the launcher's absolute path, so `PATH` matters only for your terminals. Details:
[20 §5](../20-deploy-kernel.md).

## 6. Step 3 — Prepare VS Code and Copilot Chat

1. Install the **GitHub Copilot** and **GitHub Copilot Chat** extensions and sign in to GitHub.
2. Open the Chat view and switch the mode selector to **Agent**. MCP tools are used only in agent mode.
3. Make sure MCP is enabled (setting `chat.mcp.enabled`, on by default in current versions; an organisation policy can
   turn it off).
4. Optionally put `code` on `PATH` (Command Palette → *Shell Command: Install 'code' command in PATH*).

## 7. Step 4 — Wire catalyst into VS Code

Once per machine, at user level:

```sh
catalyst agent install vscode    # the MCP server in VS Code's user mcp.json
catalyst agent install copilot   # the hooks (and Copilot CLI's server and skill) — recommended, see §12
catalyst agent status
```

Expected output of the first (observed on 0.144.1, macOS):

```text
/Users/you/Library/Application Support/Code/User/mcp.json: set servers.catalyst
```

`catalyst agent install vscode` wires the MCP server only (`scripts/catalyst/agents.py` lists `vscode` among the
MCP-only agents); the end-of-turn check and the session baseline come from the Copilot hooks (§12).

### 7.1 What it writes, exactly

The user profile's `mcp.json`:

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/Code/User/mcp.json` |
| Linux | `$XDG_CONFIG_HOME/Code/User/mcp.json` (default `~/.config/Code/User/mcp.json`) |
| Windows | `%APPDATA%\Code\User\mcp.json` |

```json
{
  "servers": {
    "catalyst": {
      "type": "stdio",
      "command": "/Users/you/.catalyst/bin/catalyst",
      "args": ["mcp"]
    }
  }
}
```

`agent install copilot` adds `~/.copilot/mcp-config.json` and `~/.copilot/hooks/catalyst.json`; their contents are in
the [Copilot CLI guide, §7.1](../Copilot/copilot-install-guide.md#71-what-it-writes-exactly). It also writes
`~/.copilot/skills/catalyst/SKILL.md`, which gives Copilot CLI its `/catalyst <command>`; whether VS Code's agent reads
it was not checked. Run it again on a machine wired before 0.144.0, to get the `postToolUse` hook of §12.

Rules the installer follows:

- Only catalyst's entry changes, recognised by the launcher's path. Your other servers stay.
- The file, if it already held something of yours, is backed up once as `mcp.json.before-catalyst`.
- **VS Code's `mcp.json` is often JSONC** (comments, trailing commas). catalyst never rewrites such a file: the
  command fails and prints the snippet above for you to paste into `servers` (Command Palette → *MCP: Open User
  Configuration*).
- Nothing goes into the workspace's `.vscode/mcp.json`.

Reload the window (*Developer: Reload Window*) after installing.

## 8. Step 5 — Put a project under catalyst, or open one

### 8.1 A project new to catalyst

Install only on an explicit request (law L8). In agent mode, ask: *"Install catalyst in this project, module
software-engineering, following BOOTSTRAP.md from the catalyst repository."* Copilot follows its entry
(`COPILOT.md`): sequential analysis passes, the deployment ledger in the criterion, nothing committed without your yes.

The mechanical step, in the integrated terminal at the project root:

```sh
catalyst init \
  --name <project-name> \
  --module software-engineering --module-dir <module checkout or unzipped release> \
  --identity-issuer http://localhost:8080/realms/catalyst \
  --git-username <git-username> \
  --rule-doc business-rules:br \
  --agent vscode
```

Since 0.132.0 this prints a proposal (providers and pull-request gates) and exits `3`; re-run it with `--yes` once you
agree. For a one-person criterion without catalyst-users, use `--mode jōshi` instead of `--identity-issuer`
([20 §2](../20-deploy-kernel.md)). If the project already has a `catalyst.toml`, do not run `init` again. All flags: [20 §7](../20-deploy-kernel.md);
the judgment steps after it: [20 §8](../20-deploy-kernel.md).

`init` also builds the project's runtime. If it was run with `--no-runtime`, run `catalyst runtime install` in the
project afterwards; where no launcher exists yet, use the copy of the CLI the criterion carries:

```sh
python3 <criterion>/bin/catalyst.pyz --project <project root> runtime install
```

`--agent vscode` only records the agent. If you also want headless runs, record `copilot` instead (§13).

### 8.2 A project that already uses catalyst

```sh
cd <project>
catalyst open --agent vscode     # or --agent copilot, for headless runs through Copilot CLI
```

### 8.3 Sign in

```sh
catalyst identity status
catalyst identity whoami
catalyst identity login          # if you are not logged in: device flow in the browser
```

Confirm `whoami` names the expected user before asking Copilot for a signed change. With no one logged in the
system account signs; it must be reported as such, never as your signature.

## 9. Step 6 — Verify the whole chain

In the integrated terminal, at the project root:

```sh
catalyst where
catalyst check
catalyst open
catalyst agent status          # vscode installed (and copilot, if you installed the hooks)
```

In VS Code:

1. Command Palette → **MCP: List Servers** → `catalyst` is **Running** (start it from there if needed; VS Code asks
   you to trust it the first time). *Show Output* shows its log.
2. Chat view, **Agent** mode → tools picker (the wrench icon) → the `catalyst` server's tools `catalyst` and `command`
   are listed and ticked.
3. Type `/` in the chat box → the project's commands appear as `mcp.catalyst.check-rules`, `mcp.catalyst.status`, …
4. Ask *"Use the catalyst tool to run `where` and tell me the criterion."* → Copilot asks to run the tool, then answers
   with this project's criterion.
5. Run `/mcp.catalyst.check-rules`.

To check the hooks without VS Code, see the [Copilot CLI guide, §9](../Copilot/copilot-install-guide.md#9-step-6-verify-the-whole-chain);
in VS Code, ending a turn after a deliberate, reverted change shows whether `agentStop` runs (the chat continues with
the failures as feedback).

## 10. Working day to day

- **Open the folder (or workspace) that holds the project's `catalyst.toml`.** Not a nested documentation folder
  only.
- **Commands**: pick a catalyst prompt from `/`. The list is the deployment's `CODE-OF-CONDUCT.md` §4, module commands
  included, read when listed, so it follows every `/sync-framework`.
- **Start with a harmless read** (`where`) in each new chat, then the command you need, and ask Copilot to run
  `catalyst check` before it reports completion if the hooks are not installed.
- **State the tier** (chore, fix, feature) before work starts (law L2).
- **The assent gate** (law L3): a command that would publish exits `3` and prints its plan; Copilot shows it and
  re-runs with `--yes` only after your yes.
- **Do not use `catalyst task` to drive this chat.** `catalyst task` starts a separate, headless agent process; in VS
  Code, use the prompts and tools.
- **Standing instruction.** Put this in your **user-level** Copilot instructions (VS Code settings → Copilot
  instructions, or a user prompt file) — not in the project's `.github/copilot-instructions.md`, which would add a
  catalyst file to the project:

  > Before identity-dependent catalyst work, run `catalyst identity status` and `catalyst identity whoami`. If the
  > provider is the local development one and does not answer, start it with `catalyst identity start` and check again.
  > If a person must sign, ask them to run `catalyst identity login`. If the provider or the catalyst MCP server is
  > unavailable, report the blocker instead of claiming success. Say whether a change was signed by the person or by
  > the system account. Pass the project directory as `cwd` to catalyst's tools in a multi-root workspace.

## 11. Multi-root workspaces

The server serves the project it finds, in this order:

1. a tool call's `cwd`, when Copilot passes one;
2. VS Code's workspace folders (MCP *roots*), in their order — **the first folder at or under a `catalyst.toml`
   wins**;
3. `CLAUDE_PROJECT_DIR`, then the server's working directory.

So in a workspace with several governed projects (for example `catalyst-fleet.code-workspace`), the prompts and the
tools serve the **first** governed folder unless Copilot passes `cwd`. Either open the project's folder on its own,
put the project you work on first in the `.code-workspace` file, or ask Copilot to pass `cwd` (the standing
instruction above does).

A meta criterion over the whole workspace — rules, domains and signers every member sees — is made with
`catalyst workspace init <name>.code-workspace`; `catalyst workspace status <name>.code-workspace` lists the members.
See [30 — The CLI](../30-cli-catalyst.md).

## 12. The hooks in VS Code

`catalyst agent install vscode` registers no hooks: VS Code's agent runs **Copilot's** hooks from `~/.copilot/hooks`,
which `catalyst agent install copilot` writes. With them:

- **sessionStart** → `catalyst hook start --format json`: records the session's baseline and injects the project's
  state and the laws as `additionalContext`. This matters in VS Code: the MCP server builds its instructions when it
  starts, before VS Code sends its folders, so the laws reach the instructions only when the server's working
  directory is itself in the project.
- **postToolUse** (since 0.144.0) → `catalyst hook edit`: records the files Copilot CLI's tools write. Not checked in VS
  Code: if its agent sends other tool names or arguments, its files stay in no record.
- **agentStop** → `catalyst hook stop --format json`: on failures the session introduced, prints
  `{"decision":"block","reason":…}` and Copilot keeps working; older failures are reported, not blocking (ADR-002).
  In a project the session did not start in, such as another folder of a multi-root workspace, there is no baseline:
  older failures block there too, but since 0.144.1 not the files another session wrote.

Agent hooks are recent in VS Code and may sit behind a preview setting or an organisation policy in your version. If
they do not run, catalyst still works: ask Copilot to run `catalyst check` at the end of every artifact-changing
command, which is the kernel's rule for agents without hooks.

## 13. Headless runs

There is no VS Code command-line agent: `catalyst agent run --agent vscode` exits `1` (no adapter), and
`catalyst task` with `vscode` recorded would try to run a `vscode` binary. For scripted runs, install Copilot CLI and
record it:

```sh
catalyst open --agent copilot
catalyst agent run check-rules
catalyst task create -- bug "The export drops the last row"
```

The interactive work stays in VS Code; the choice recorded by `open` only affects `task` and `agent run`.

## 14. Permissions and trust

- VS Code asks you to **trust the `catalyst` server** the first time it starts. It is your own launcher.
- Each tool call asks for confirmation until you allow it (for the session, the workspace, or always). `command` only
  returns text; allowing it is safe. `catalyst` runs every CLI verb, including signed writes; publishing verbs stay
  behind the exit-`3` assent gate.
- Never paste passwords or tokens into the chat; use `catalyst identity login`.

## 15. Uninstall

```sh
catalyst agent uninstall vscode      # removes servers.catalyst from the user mcp.json
catalyst agent uninstall copilot     # removes the hooks (and Copilot CLI's server and skill)
catalyst agent status
```

Reload the window afterwards. Backups (`*.before-catalyst`) stay. Projects and criteria are untouched.

## 16. Troubleshooting

| Symptom | Check / fix |
|---|---|
| `agent install vscode`: `mcp.json cannot be rewritten (not plain JSON)` | Your `mcp.json` has comments: paste the printed snippet under `servers` via *MCP: Open User Configuration* |
| `catalyst` missing from *MCP: List Servers* | `catalyst agent status`; reload the window; Insiders or a fork → add §7.1 by hand to its profile |
| Server shows *Error* | *Show Output* on it; `catalyst runtime status`; if no launcher, §5 |
| No `catalyst` tools in the chat | Switch to **Agent** mode; tick them in the tools picker; `chat.mcp.enabled` |
| No `/mcp.catalyst.*` prompts | The server found no project: open the folder holding `catalyst.toml`; check `catalyst where` there |
| Copilot works on the wrong project | Multi-root: §11 |
| Turns end with a broken deployment | Hooks not installed or not running: §12; `catalyst agent install copilot` |
| Every stop blocked by old failures | No baseline: the session started in another project, no session id, or no `sessionStart` hook; the reason says which. Start the chat in the project's own window |
| `no verified identity` | Provider down or still starting: `catalyst identity start` (§4). Login expired: `catalyst identity login` |
| Identity provider unreachable | `catalyst identity start`, then `catalyst identity start --last` for its log entry. Still down: in the catalyst-users checkout, `docker compose ps`, `docker compose logs keycloak`, the discovery URL of §4 |
| A command is refused for lack of grants | `catalyst identity whoami`; ask a catalyst administrator, never bypass |
| A command exits `3` | Assent gate (`catalyst init` too, since 0.132.0): read the plan; `--yes` only after your yes |
