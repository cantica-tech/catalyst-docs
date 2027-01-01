---
title: "20 — Deploying the catalyst kernel and putting a project under catalyst"
classification: Public
---

This is the step-by-step procedure for an engineer on a fresh machine. It covers four jobs:

1. Install the catalyst CLI and agent wiring.
2. Put a project under catalyst.
3. Share its criterion, and adopt it on a second machine.
4. Upgrade, verify, and roll back.

Read `10-architecture-kernel.md` first for the concepts. Sources are cited as `cantica-tech/<repo>:<path>`. **Observed** means the step was run during this documentation in a throwaway sandbox: on 2026-12-27, kernel **0.140.0** and module `software-engineering` **5.2.0**, both from the distribution repository, `HOME` pointed at a sandbox, and a single-user (jōshi) criterion standing in for catalyst-users, since no Keycloak ran in the sandbox. Every observed output below comes from that run unless it is marked with an older version. The Keycloak steps of §2, the clone of §11 and every real push were not run. Changes since kernel 0.119.2, the version of the first sandbox run, come from `cantica-tech/catalyst:CHANGELOG.md` and `framework/kernel/CLI.md`.

Current releases (2027-01-01): kernel 0.144.1, `software-engineering` 5.3.0, `knowledge-base` 0.11.0, catalyst UI 0.98.4 (Catalyst Studio for VS Code and the desktop app, [70](70-catalyst-ui.md)).

Conventions:

- `$CATALYST_HOME` defaults to `$HOME/.catalyst`.
- `<catalyst>` is a checkout of `cantica-tech/catalyst`.
- `<dist>` is a checkout of `cantica-tech/cantica-tech`, the distribution repository.

Before you start, internalise two rules that apply to every step:

- **Law L3.** Nothing is pushed, shared or committed without the owner's explicit yes. Every publishing command exits `3` until it is re-run with `--yes`.
- **Law L8.** catalyst is installed, synced or shared only on explicit request.

Since 0.132.0, `catalyst init` obeys L3 too: without `--yes` it prints its proposal and exits `3` (§7).

---

## Table of contents

0. [Overview and dependency order](#0-overview-and-dependency-order)
1. [Prerequisites](#1-prerequisites)
2. [Identity: catalyst-users and Keycloak (needed before any multi-user install)](#2-identity-catalyst-users-and-keycloak)
3. [Obtain the kernel and a module](#3-obtain-the-kernel-and-a-module)
4. [Build `dist/catalyst.pyz` (from source)](#4-build-distcatalystpyz-from-source)
5. [Put `catalyst` on PATH (runtime and launcher)](#5-put-catalyst-on-path)
6. [Wire the agent: `catalyst agent install`](#6-wire-the-agent)
7. [`catalyst init`: every flag, what it creates](#7-catalyst-init)
8. [The judgment steps after init (BOOTSTRAP.md §2)](#8-the-judgment-steps-after-init)
9. [Commit `catalyst.toml`, install the commit hook](#9-commit-catalysttoml-install-the-commit-hook)
10. [Create the criterion remote repository and share it](#10-create-the-criterion-remote-and-share-it)
11. [A second machine: clone, `catalyst open`, `where`](#11-a-second-machine)
12. [Day-to-day sharing: push, pull, conflicts](#12-day-to-day-sharing)
13. [Upgrading: sync-framework, migrations, module upgrade](#13-upgrading)
14. [Verification checklist](#14-verification-checklist)
15. [Product CI](#15-product-ci)
16. [Legacy deployments](#16-legacy-deployments)
17. [Uninstall and rollback](#17-uninstall-and-rollback)
18. [Troubleshooting table](#18-troubleshooting-table)
19. [Environment variables](#19-environment-variables)

---

## 0. Overview and dependency order

| # | Step | Depends on (other fleet components) |
|---|---|---|
| 1 | Install tooling (git, Python ≥ 3.13, uv, go-task, gh, Docker, SSH key) | GitHub account in the `cantica-tech` org (private criterion repositories) |
| 2 | Identity: run Keycloak and set up catalyst-users (skipped by a single-user criterion, `init --mode jōshi`) | `cantica-tech/catalyst-users` (Keycloak 26.4.0 via its `compose.yaml`, realm `catalyst`) |
| 3 | Obtain the kernel (`kernel-vX.Y.Z.zip`) and the module zip | `cantica-tech/cantica-tech` (distribution), or `cantica-tech/catalyst` and `cantica-tech/catalyst-<module>` checkouts |
| 4 | Build `catalyst.pyz` (source path only) | `cantica-tech/catalyst` |
| 5 | Runtime and launcher | uv (optional but recommended) |
| 6 | `catalyst agent install claude-code` (or another agent's id) | Claude Code CLI (`claude`) on PATH |
| 7 | `catalyst identity login` (or the system account, or `--mode jōshi`), then `catalyst init`: proposal, then `--yes` | step 2 (a **verified identity is mandatory**), steps 3 and 5 |
| 8 | Judgment steps: rule docs, domains, roles, landing policy | catalyst-users (`roles provision`, `criteria add`) |
| 9 | Commit `catalyst.toml`; optional `hook install` | — |
| 10 | Create the criterion repository, then `share create --protect` | GitHub (`gh` authenticated with admin on the repo), SSH access |
| 11 | Second machine: `git clone`, `catalyst open`, `identity login` | SSH read access to the private criterion repository, the same identity provider |
| 13 | Upgrades with `sync plan/apply` | New release zips in `cantica-tech/cantica-tech`, and the previous version's zip as merge base |

The same order as a dependency graph; an arrow means "must be done before", dotted arrows come from other fleet components:

```mermaid
flowchart TD
  S1["1. Tooling"]
  S2["2. Identity: Keycloak and catalyst-users"]
  S3["3. Kernel and module"]
  S4["4. Build catalyst.pyz (source path)"]
  S5["5. Runtime and launcher"]
  S6["6. catalyst agent install claude-code"]
  S7["7. identity login, catalyst init"]
  S8["8. Judgment steps"]
  S9["9. Commit catalyst.toml, hook install"]
  S10["10. Criterion repository, share create --protect"]
  S11["11. Second machine"]
  S13["13. Upgrades"]
  CU["cantica-tech/catalyst-users"]
  Dist["cantica-tech/cantica-tech"]
  CC["Claude Code CLI"]
  GH["GitHub, gh with admin"]
  S1 --> S2
  S1 --> S3
  S3 --> S4
  S3 --> S5
  S4 --> S5
  S5 --> S6
  S2 --> S7
  S3 --> S7
  S5 --> S7
  S7 --> S8
  S8 --> S9
  S9 --> S10
  S10 --> S11
  S7 --> S13
  CU -.-> S2
  CU -.-> S8
  Dist -.-> S3
  Dist -.-> S13
  CC -.-> S6
  GH -.-> S10
```

---

## 1. Prerequisites

| Tool | Version | Why | Verify |
|---|---|---|---|
| OS | macOS or Linux are tested by the owner; Windows is a 1.0 target and the CLI runs in Windows CI (`tests.yml`) | — | — |
| `python3` | **≥ 3.13** (everything runs on 3.13; 3.15 is optional) | The CLI is a stdlib zipapp. `pyproject.toml` says `requires-python >=3.13`. | `python3 --version` |
| `git` | any recent | The criterion is a git repository; the journal hashes blobs with `git hash-object -w` | `git --version`; also `git config --global user.name` / `user.email` must be set |
| `uv` | observed 0.11.26 | Runtimes are built with `uv venv --relocatable --python 3.13`; without uv, `python -m venv` is used | `uv --version` |
| `go-task` (`task`) | 3.x (observed 3.54.0) | `catalyst task <name>` runs the criterion's `Taskfile.common.yml`; the catalyst repo's own `Taskfile.yml` | `task --version` |
| `gh` | authenticated | `share push` opens pull requests; `share create --protect` / `criterion protect` sets branch protection | `gh auth status` |
| SSH key | registered on GitHub | criterion repositories are reached over `git@github.com:…`; a private criterion needs read (and for contributors, write) access | `ssh -T git@github.com` |
| Docker | — | runs the local Keycloak used by catalyst-users; also the local Forgejo of `catalyst setup --repository local` (0.132.0) | `docker info` |
| Claude Code (`claude`) | — | the only agent tested end to end; seventeen others are wired but untested (§6) | `claude --version` |

You also need **GitHub access to the `cantica-tech` organisation**. The kernel, modules and distribution repositories are public. Criterion repositories (by convention `<project>-criterion`) are **private**.

---

## 2. Identity: catalyst-users and Keycloak

Since kernel 0.106.0, **nothing is installed or signed without a verified identity**. `catalyst init` resolves the pointer from `--identity-issuer` or, failing that, from this machine's catalyst-users settings. With neither, it refuses (re-observed on 0.140.0, below).

Since 0.126.0 there is a second way: a **single-user criterion** (`catalyst init --mode jōshi`, or its proxies `duke` and `duchess`). This machine's local account is its one person, the jōshi, holding every right, verified by the operating system and bound to this account and machine, with no catalyst-users at all. `catalyst identity multi` moves it to catalyst-users later; `catalyst identity single` goes the other way (`framework/kernel/CLI.md`, "Single-user criteria: the jōshi"). The 0.140.0 sandbox run used this mode. A team criterion needs catalyst-users: the rest of this section.

How `init` finds the identity provider and who installs:

```mermaid
flowchart TD
  I["catalyst init"] --> F{"--identity-issuer given?"}
  F -- "yes" --> P["pointer from the flag"]
  F -- "no" --> S{"catalyst-users settings on this machine?"}
  S -- "yes" --> P2["pointer from the settings' provider"]
  S -- "no" --> X["refused, exit 1:<br/>pass --identity-issuer and log in first"]
  P --> V{"installer verified?<br/>logged in, or the system account"}
  P2 --> V
  V -- "no" --> X2["refused"]
  V -- "yes" --> OK["install proceeds"]
```

```text
$ catalyst init --name shop2 --module software-engineering --module-dir se --yes
catalyst: people are catalyst-users' (design 29): pass --identity-issuer <url> and log in first (`catalyst identity login --issuer <url>`)
exit=1
$ catalyst init --name shop2 --module software-engineering --module-dir se --identity-issuer http://localhost:8080/realms/catalyst --yes
catalyst: no verified identity: not logged in to http://localhost:8080/realms/catalyst (`catalyst identity login`)
exit=1
```

### 2.1 Run Keycloak and set up catalyst-users

This follows `cantica-tech/catalyst-users:README.md` and `cantica-tech/catalyst:beta/QUICKSTART.md`.

```sh
git clone git@github.com:cantica-tech/catalyst-users.git
cd catalyst-users
uv sync --all-extras                      # Python 3.13+, CLI + dev tools
docker compose up -d                      # Keycloak 26.4.0 on 127.0.0.1:8080, realm "catalyst" imported from keycloak/realm-catalyst.json
uv run catalyst-users setup               # interactive: provider, settings, admin username, a password *command*
```

Since catalyst-users 0.11.0, `setup` exits `1` when the provider is unreachable: it still writes the settings, unchecked,
and says to run `setup --force` once the provider is up. The dev realm keeps a login 12 hours idle and 7 days at most.

Since kernel 0.127.0, `catalyst identity start [--dir <catalyst-users checkout>]` does the `docker compose up -d` for
you, waits for the realm (90 s by default), and logs each start in
`$CATALYST_HOME/services/catalyst-users/logs/runs.log`. Without `--dir` it uses the checkout of the last logged start;
it needs no deployment.

What `setup` achieves:

- It creates or uses the realm `catalyst` and makes you its admin (group `catalyst-admins`).
- With `--criterion <name>` it creates the criterion group `criteria/<name>/admins` and appoints you.
- It writes `$CATALYST_HOME/users/IAM/settings.json`. That file holds the provider type and connection, the admin `username` and a `password_command`, which is the command that prints the password, e.g. a keychain read. It never holds the password itself. This admin becomes the machine's **system account**: when no one is logged in, catalyst signs as it, provided the issuer matches.

Setting up the provider, from the clone to the provisioned roles:

```mermaid
sequenceDiagram
  actor Op as Operator
  participant Docker as docker compose
  participant KC as Keycloak 26.4.0
  participant CU as catalyst-users
  Op->>CU: git clone, uv sync --all-extras
  Op->>Docker: docker compose up -d
  Docker->>KC: 127.0.0.1:8080, realm catalyst imported from keycloak/realm-catalyst.json
  Op->>CU: setup, interactive or with flags
  CU->>KC: create or use the realm, make you its admin (catalyst-admins)
  CU->>KC: with --criterion, group criteria/name/admins
  CU->>CU: write users/IAM/settings.json: provider, username, password_command
  Op->>CU: login
  CU->>KC: device flow
  Op->>CU: roles provision keycloak/catalyst-roles.json
  CU->>KC: roles get their cmd: grants
  Op->>CU: whoami --system
  CU-->>Op: issuer, grants cmd:* reconcile:full, administers project
```

The non-interactive form from the quickstart (substitute your own values; never write a real password into a doc):

```sh
catalyst-users setup --type keycloak \
  --provider '{"url": "http://127.0.0.1:8080", "realm": "catalyst", "definition": "<catalyst-users>/keycloak/realm-catalyst.json"}' \
  --username <you> --password-command "<command that prints your password>" \
  --server-admin admin --server-admin-password-command "<command printing the Keycloak bootstrap admin password>" \
  --email <you@example.com> --first-name <First> --last-name <Last> --criterion <project-name>
```

Give catalyst's roles their grants. This runs with your own login through the device flow:

```sh
uv run catalyst-users login
uv run catalyst-users roles provision keycloak/catalyst-roles.json --login-client catalyst-cli --login-client catalyst-admin-cli
uv run catalyst-users whoami --system      # expect: issuer http://127.0.0.1:8080/realms/catalyst, grants cmd:* reconcile:full, administers <project>
```

Once a criterion exists, provision from its own roles document instead. Since kernel 0.130.0 each role belongs to its
owner: the kernel's overarching roles (Contributor, Rule Steward, Release Manager, Observer, Admin, Criterion Admin),
then each installed module's own roles from its `module.yaml`. `catalyst role document` prints them all:

```sh
catalyst role document > roles.json
uv run catalyst-users roles provision roles.json   # adds, never deletes
```

For each additional project:

```sh
uv run catalyst-users criteria add <project-name> --admin <you>
```

**Verify:**

- `curl -sf http://127.0.0.1:8080/realms/catalyst/.well-known/openid-configuration` returns JSON.
- `whoami --system` lists the grants.

**Common failures:**

| Symptom | Fix |
|---|---|
| Keycloak not up yet | Wait until `curl` succeeds. |
| `NoSettingsError` | Run `setup`. |
| `--system` fails | The `password_command` must print the password as its first line. |
| `setup` exits `1` | The provider is down (0.11.0): start Keycloak, then `setup --force`. |
| Port 8080 already taken | Free the port, or point `--provider url` and later `--identity-issuer` at the port you chose. |

Keycloak keeps its data in `.keycloack/` on the host; delete it to start from the realm file again.

> **Note.** A deployment whose `IAM/identity.json` points at `http://localhost:8080/realms/catalyst` needs a Keycloak reachable at that issuer **on the signing machine**. If Keycloak is down, every writing verb fails. Read verbs keep working.

### 2.2 Log in for catalyst

```sh
python3 <path to catalyst.pyz> identity login --issuer http://localhost:8080/realms/catalyst   # before PATH is set up
# or, once the launcher exists:
catalyst identity login --issuer http://localhost:8080/realms/catalyst
catalyst identity whoami --issuer http://localhost:8080/realms/catalyst
```

This is the OIDC device flow against the public client `catalyst-cli`: open the link and confirm the code. Without a browser, since 0.120.0: `catalyst identity login --password --username <u> [--password-command "<command>"]` (the password from the command, else one line of standard input, else asked without echo; never an argument). Tokens are stored owner-only, never in a project or criterion: in catalyst-users' credentials file when this machine's catalyst-users is set up for the same provider and login client (one login for both tools; a logout from either ends both), else in `$CATALYST_HOME/identity/<hash>.json`. If you skip the login, the system account from 2.1 signs, provided it names the same provider (compared by canonical issuer since 0.120.0: `localhost`, `127.0.0.1` and `::1` are one host). `catalyst hook start` says at a session's start when no one is logged in.

The login, step by step:

```mermaid
sequenceDiagram
  actor P as You
  participant CLI as catalyst identity login
  participant KC as Keycloak issuer
  participant B as Browser
  P->>CLI: identity login --issuer url
  CLI->>KC: device authorization, client catalyst-cli
  KC-->>CLI: user code, verification URL
  CLI-->>P: shows the link and the code
  P->>B: opens the link
  B->>KC: confirms the code
  CLI->>KC: polls
  KC-->>CLI: tokens
  CLI->>CLI: store CATALYST_HOME/identity/hash.json, owner-only
```

---

## 3. Obtain the kernel and a module

You have two options.

### 3.A From the distribution repository (released artifacts, recommended for operators)

```sh
git clone git@github.com:cantica-tech/cantica-tech.git            # public; branch main
ls cantica-tech/catalyst/kernel/            # v0.34.0 … v0.144.1
ls cantica-tech/catalyst/modules/software-engineering/   # … v5.3.0 (the only place module releases live)
ls cantica-tech/catalyst/modules/knowledge-base/         # … v0.11.0
mkdir -p ~/catalyst-dl/kernel ~/catalyst-dl/se
(cd ~/catalyst-dl/kernel && unzip -q <dist>/catalyst/kernel/v0.144.1/kernel-v0.144.1.zip)
(cd ~/catalyst-dl/se     && unzip -q <dist>/catalyst/modules/software-engineering/v5.3.0/software-engineering-v5.3.0.zip)
python3 ~/catalyst-dl/kernel/bin/catalyst.pyz --version     # observed: catalyst 0.144.1+g5e0b511605cb
```

Contents:

- Unzipped kernel (observed, 0.140.0): `ACCESS-CONTROL.md ANALYSIS-PLAYBOOK.md ARTIFACT-LAYOUT.md CLI.md FORMAT.md GLOSSARY.md INSTANTIATION-CHECKLIST.md INSTANTIATION-GUIDE.md INVARIANTS.md LICENSE MODULE-SPECIFICATION.md README.md SYNCHRONIZE.md agents/ bin/catalyst.pyz definitions/ entities/ manifest.json migrations/ rules-of-development.template.md rules-of-rules.template.md schemas/ templates/`. This directory is what you pass as `--kernel`. `agents/` holds the Claude Code plugin and, since 0.128.0, one entry file per other agent (`codex.md`, `vibe.md`, …).
- Unzipped module (observed, SE 5.2.0): `CHANGELOG.md INVARIANTS.module.md LICENSE README.md ROADMAP.md code-of-conduct.module.md definitions/ guides/ manifest.json migrations/ module.yaml pyrightconfig.json ruff.toml rules-of-rules.module.md templates/ ui/ version.txt`. This directory is what you pass as `--module-dir`. `guides/` (kernel 0.129.0) holds the module's guides for writing one kind of file; the 3.4.1 zip still had a `Taskfile.module.yml`, 5.2.0 has none.
- Each kernel version directory also holds a loose `catalyst.pyz` and `manifest.json`.
- Keep the **previous** version's zip available in the same `…/v<ver>/kernel-v<ver>.zip` layout. `sync` uses it as the three-way merge base (§13).

Compatibility (`module.yaml` `kernel_version`): SE 5.3.0 requires kernel `>=0.144.0`, `knowledge-base` 0.11.0 requires `>=0.130.0`. `init` refuses a pair that is out of range.

The two ways to get a kernel and a module, and the flags they feed:

```mermaid
flowchart LR
  subgraph A["3.A Distribution repository"]
    Clone["git clone cantica-tech/cantica-tech"] --> Kz["unzip kernel-vVER.zip"]
    Clone --> Mz["unzip software-engineering-vVER.zip"]
  end
  subgraph B["3.B Source"]
    Cat["clone cantica-tech/catalyst"] --> Fk["framework/kernel"]
    Mod["clone catalyst-software-engineering<br/>next to catalyst, as catalyst-id"]
  end
  Kz --> K["--kernel"]
  Fk --> K
  Mz --> M["--module-dir"]
  Mod -- "found without --module-dir" --> M
```

### 3.B From source (developers of catalyst)

```sh
git clone -b development git@github.com:cantica-tech/catalyst.git          # or main/release for released states
git clone -b main git@github.com:cantica-tech/catalyst-software-engineering.git   # next to catalyst, named catalyst-<id>
# optional second module:
git clone -b main git@github.com:cantica-tech/catalyst-knowledge-base.git
cd catalyst && pip install -r requirements-dev.txt   # only for running tests
```

A module checked out next to the project, or next to catalyst, as `catalyst-<id>` is found without `--module-dir`. To match a kernel release, check the module out at the release tag that names that kernel; see the tag notes.

---

## 4. Build `dist/catalyst.pyz` (from source)

```sh
cd <catalyst>
task build:cli
# without Task:
PYTHONPATH=scripts python3 -c 'from pathlib import Path; import package_release as p; print(p.build_cli(Path("."), Path("dist/catalyst.pyz")))'
python3 dist/catalyst.pyz --version     # catalyst <version.txt>+g<12-char HEAD>[.dirty]
```

- **What it achieves:** produces the single-file CLI with the kernel ETDs embedded and build identity stamped. `.dirty` means `scripts/`, `framework/kernel/entities` or `version.txt` differ from HEAD.
- **Files created:** `dist/catalyst.pyz` (git-ignored).
- **Run from source without building:** `task catalyst -- <args>`, or `PYTHONPATH=scripts python3 -m catalyst <args>`. `--kernel` then defaults to the checkout's `framework/kernel`.
- **Common failure (before 0.120.0):** with a vendored pyz, omitting `--kernel` gave `catalyst: pass --kernel <framework/kernel of a catalyst checkout or release>` (exit 2). Since 0.120.0 every `catalyst.pyz` carries its `framework/kernel` (REQ-000106): with no `--kernel`, `init` and `module install|upgrade` use the checkout's kernel, else the bundled one, so `init` also runs from the installed launcher.

What `task build:cli` puts into the zipapp:

```mermaid
flowchart LR
  Src["scripts/catalyst/ and helper modules"] --> Stage["staged"]
  Ent["framework/kernel/entities"] -- "embedded as data" --> Stage
  Ver["version.txt and HEAD sha"] -- "_build.py: VERSION, BUILD" --> Stage
  Stage --> Zip["deterministic zip behind a python3 shebang"]
  Zip --> Out["dist/catalyst.pyz<br/>catalyst X.Y.Z+gSHA, .dirty if changed"]
```

---

## 5. Put `catalyst` on PATH

There is no package install. `catalyst init` (or `catalyst runtime install`) builds:

- `$CATALYST_HOME/runtimes/<version>/`: a venv whose `site-packages/` holds `catalyst.pyz`, `catalyst.pth` and, since 0.144.1, `catalyst-app/`, the same code unpacked and compiled once;
- the launcher `$CATALYST_HOME/bin/catalyst` (plus `catalyst.cmd`).

Add the launcher's directory to PATH once, for example in `~/.zshrc` or `~/.bashrc`:

```sh
export PATH="$HOME/.catalyst/bin:$PATH"
```

To build a runtime before any project exists:

```sh
python3 <catalyst.pyz> runtime install
catalyst runtime status
```

Observed `runtime status` (0.140.0, inside the project): `version 0.140.0+g125fdede55df`, `home`, `runtimes ['0.140.0+g125fdede55df']`, `launcher`, `launcher_installed True`, `criterion`, `criterion_runtime 0.140.0+g125fdede55df`. `catalyst runtime prune` (0.120.0) removes runtimes no project uses; observed: `keep 0.140.0+g125fdede55df (used by projects/shop; running; newest)` / `nothing to prune: every runtime is in use`.

How the launcher picks what to run:

- Inside a project, it runs that criterion's `.venv`. Each project therefore runs its own pinned version.
- Outside a project, and always for `catalyst mcp`, it runs the newest installed runtime.

Who builds what, and what the launcher runs:

```mermaid
flowchart LR
  Init["catalyst init"] --> Rt["$CATALYST_HOME/runtimes/version"]
  RI["catalyst runtime install"] --> Rt
  Init --> L["launcher $CATALYST_HOME/bin/catalyst"]
  RI --> L
  Rt -- "copied" --> V["criterion .venv"]
  L -- "inside a project" --> V
  L -- "outside a project, and for mcp" --> New["newest installed runtime"]
```

**Verify:** `which catalyst` → `$HOME/.catalyst/bin/catalyst`; `catalyst --version`.

**Failures:**

| Message | Fix |
|---|---|
| `catalyst: no project here and no runtime installed` | Run `python3 <pyz> runtime install`. |
| `<dir> has no reachable criterion (expected …)` | The project's criterion is not on this machine: run `catalyst open` (§11). |

---

## 6. Wire the agent

Run this once per machine, **at user level**. Nothing is written into any project.

```sh
catalyst agent install claude-code
catalyst agent status
```

Observed output (0.140.0; `hooks.PostToolUse` is new since 0.138.0, and 0.144.0 adds `hooks.PostToolUseFailure` to both lines):

```text
<HOME>/.claude/settings.json: set hooks.Stop, hooks.SessionStart, hooks.PostToolUse
claude mcp: catalyst added (user scope, ~/.claude.json)
claude-code  installed  runs  hooks.Stop yes, hooks.SessionStart yes, hooks.PostToolUse yes, mcp (user scope) yes
```

`agent status` prints one row per agent catalyst can wire (eighteen in 0.140.0), `installed` or `-`, then `runs` for an agent `catalyst agent run` can hand work to (`claude-code`, `copilot`).

What it writes:

- **`~/.claude.json`**: user-scope MCP server `catalyst` → `$HOME/.catalyst/bin/catalyst mcp` (stdio), via `claude mcp add --scope user`.
- **`~/.claude/settings.json`**:
  - `hooks.Stop` → `<launcher> hook stop`, the end-of-turn check, which blocks on failures the session introduced (ADR-002);
  - `hooks.SessionStart` → `<launcher> hook start --quiet`, which records the session's baseline of existing failures;
  - `hooks.PostToolUse` (after `Edit`, `Write`, `MultiEdit`, `NotebookEdit`) → `<launcher> hook edit`, which records the files this session writes, so `hook stop` leaves another session's to it (since 0.138.0);
  - `hooks.PostToolUse` and `hooks.PostToolUseFailure` (after `Bash`, `PowerShell`) → the same, in the background, for the files a shell command names and changes (since 0.144.0).
- **Backups:** each JSON file that already held something of yours is backed up once as `<file>.before-catalyst`;
  a file catalyst created is not, and `uninstall` removes it, with the directories it leaves empty (since 0.129.0,
  BUG-000068). Observed: on a sandbox with no `~/.claude/settings.json` before, `uninstall` left none.

What `catalyst agent install claude-code` touches, all at user level:

```mermaid
flowchart LR
  Cmd["catalyst agent install claude-code"] -- "claude mcp add --scope user" --> J["~/.claude.json<br/>MCP server catalyst: launcher mcp, stdio"]
  Cmd --> S["~/.claude/settings.json<br/>hooks.Stop: hook stop<br/>hooks.SessionStart: hook start --quiet<br/>hooks.PostToolUse, hooks.PostToolUseFailure: hook edit"]
  J -. "backup once" .-> BJ["~/.claude.json.before-catalyst"]
  S -. "backup once" .-> BS["settings.json.before-catalyst"]
  Cmd -. "nothing" .-> P["any project"]
```

Alternative: install the plugin at `agents/claude-code/plugin` (shipped inside the kernel zip under `agents/`). It is the same wiring.

Other agents (untested by the owner; `cantica-tech/catalyst:AGENTS.md` lists each one's entry file):

- MCP server, session-start hook and blocking end-of-turn check: `copilot`, `cursor`, `codex`, `gemini` (stop hook only), `vibe`, `qwen`, `junie`, `grok`, `devin`, `kimi`;
- MCP server only (their hooks cannot block a turn, or are not documented): `vscode`, `kiro`, `antigravity`, `amp`, `cline`, `augment`, `zed`. With these, run `catalyst hook start` at a session's start and `catalyst check` before reporting work done.

Observed on 0.140.0 (sandbox):

```text
$ catalyst agent install copilot
<HOME>/.copilot/mcp-config.json: set mcpServers.catalyst
<HOME>/.copilot/hooks/catalyst.json: set (catalyst's own file)
note: VS Code's agent reads ~/.copilot/hooks too; register its MCP server with `catalyst agent install vscode`.
$ catalyst agent install vscode
<HOME>/Library/Application Support/Code/User/mcp.json: set servers.catalyst
$ catalyst agent install codex
<HOME>/.codex/hooks.json: set hooks.Stop, hooks.SessionStart
<HOME>/.codex/config.toml: [mcp_servers.catalyst] set
note: Codex shows no MCP prompts: ask for a command by name, the agent uses the `command` tool.
$ catalyst agent install vibe
<HOME>/.vibe/config.toml: set [[mcp_servers]]
<HOME>/.vibe/hooks.toml: set [[hooks]]
note: Vibe shows MCP tools, not prompts: ask for a command by name, Vibe calls `catalyst_command`.
```

Per-agent guides: [Claude Code](Claude/claude-install-guide.md), [GitHub Copilot CLI](Copilot/copilot-install-guide.md), [VS Code (Copilot Chat)](vscode/vscode-install-guide.md), [Mistral Vibe](Mistral/mistral-install-guide.md). The files each agent's install writes are also listed in `10-architecture` §17.

**Verify in Claude Code:**

- `claude mcp list` shows `catalyst`.
- In a governed project, the `/catalyst:<command>` prompts appear (`/catalyst:check-rules`, …).

**Failures:**

| Symptom | Fix |
|---|---|
| `claude` is not on PATH | The command prints `claude mcp add --scope user catalyst -- <launcher> mcp`: run it yourself. |
| A settings file is not plain JSON | It is left untouched and the snippet is printed: merge it by hand. |

---

## 7. `catalyst init`

Run it from the **project root**: a git repository, ideally with at least one commit. `journal_since` becomes HEAD, or `""` with no commit, which makes the whole history subject to the unrecorded-change check. Run it only when the owner asked for the install (L8).

### 7.1 Command

```sh
cd <project>
python3 <kernel>/bin/catalyst.pyz init \
  --kernel <kernel dir (unzipped release) or <catalyst>/framework/kernel> \
  --name <project-name> \
  --module software-engineering --module-dir <unzipped module or catalyst-software-engineering checkout> \
  --identity-issuer http://localhost:8080/realms/catalyst \
  --user "<Full Name>" --git-username <git-username> \
  --rule-doc business-rules:br --rule-doc dev-environment-rules:env \
  --test-locations "tests/" \
  --agent claude-code
# prints the proposal and exits 3; show it to the user, then, on their yes, re-run the same line with --yes
```

For a one-person criterion without catalyst-users, replace `--identity-issuer …` with `--mode jōshi` (§2).

The form in `cantica-tech/catalyst:CLAUDE.md` is:

```sh
python3 <catalyst>/dist/catalyst.pyz init --kernel <catalyst>/framework/kernel --name <name> --module <module-id> --git-username <u> --rule-doc <file>:<prefix> --agent claude-code
```

then the same with `--yes` once the user agrees. From a catalyst checkout the equivalent is `task catalyst -- --project <target root> init …`. Once the launcher is installed, `catalyst init …` with no `--kernel` uses the kernel bundled in the launcher's runtime (0.120.0).

Observed proposal (0.140.0, a repository with no `origin`):

```text
catalyst: installing catalyst needs the user's assent (INV-4): show them the above, then re-run with --yes
catalyst init — proposed (re-run with --yes to apply):
  name                shop
  module              software-engineering
  user                <Full Name>
  product provider    from the remote's URL  (not recorded: read from origin's URL once it has one)
  criterion provider  from the remote's URL  (as the product's)
  gate (i)   the criterion's changes land through pull requests: on  (default)
  gate (ii)  a merged product pull request proposes status moves: on  (default)
  gate (iii) `catalyst gate` checks product pull requests: on  (default)
exit=3
```

The install as a sequence between the operator, the CLI, the provider and the two places it writes:

```mermaid
sequenceDiagram
  actor Op as Operator
  participant CLI as catalyst.pyz init
  participant IdP as identity provider
  participant Home as CATALYST_HOME
  participant Proj as project root
  Op->>CLI: init --kernel --name --module --identity-issuer --rule-doc --agent
  CLI-->>Op: proposal: providers and gates, exit 3
  Op->>CLI: the same, with --yes, on the user's yes
  CLI->>CLI: checks: name, no catalyst.toml, criterion dir empty, module kernel range
  CLI->>IdP: verify the logged-in person or the system account
  IdP-->>CLI: verified identity
  CLI->>Home: compose documents, entity folders, definitions, module tree
  CLI->>Home: IAM/identity.json, signers ledger, journal, bin/catalyst.pyz
  CLI->>Proj: catalyst.toml, untracked
  CLI->>Home: runtime, criterion .venv, launcher
  CLI->>Home: git init the criterion, first commit, journal the install
  CLI->>Proj: pin blobs under refs/catalyst/journal
  CLI-->>Op: next steps, nothing committed in the project
```

### 7.2 Every flag

| Flag | Meaning | Default and notes |
|---|---|---|
| `--name` | Project name; the criterion directory is `$CATALYST_HOME/projects/<name>/criterion` | Required. Letters, digits, `.`, `_`, `-`. Refused if already used on this machine. Source of the name: `dev-instructions.yaml` `name:` if present (delete it after install), else ask the user, defaulting to the repository name. |
| `--module <id>` | Active (first) module | **No default.** Without it, init lists `catalyst-<id>` checkouts it finds and exits 2. Observed: `catalyst: pass --module <id> (and --module-dir if it is elsewhere), or --no-module …`. |
| `--module-dir <dir>` | Module directory (checkout or unzipped release) | Needed unless a `catalyst-<id>` sibling of the project or of catalyst exists. |
| `--no-module` | Kernel types only; add a module later with `catalyst module install` | — |
| `--kernel <dir>` | `framework/kernel` of a checkout, or an unzipped kernel release | Defaults to the running checkout, else (since 0.120.0) the kernel bundled in the `catalyst.pyz`; required with a pyz only before 0.120.0. The version comes from `manifest.json` (release) or `../../version.txt` (checkout). |
| `--identity-issuer <url>` | Writes `IAM/identity.json` `{"provider":"keycloak","issuer":<url>}` | Without it, the provider of this machine's catalyst-users settings is used. Without either, refused. The installer must be verified: logged in, or the system account. |
| `--mode duke\|duchess\|jōshi` | Single-user criterion (0.126.0): this machine's local account is the one person, with every right; no catalyst-users | `IAM/identity.json` then records the jōshi and its binding to this account and machine. Refused when the machine's id cannot be read (§18). |
| `--provider github\|gitlab\|forgejo\|git`, `--provider-api <url>` | The product repository's provider (0.132.0), recorded as `product_provider` (and `product_provider_api` for a self-hosted server's REST root) | `origin`'s public host, else the profile's `catalyst setup` choice, else plain git when `origin` is elsewhere, else nothing recorded |
| `--criterion-provider …`, `--criterion-provider-api <url>` | The criterion repository's provider, recorded as `criterion_provider(_api)` | The product's |
| `--gate-criterion-prs on\|off` | Gate (i): the criterion's changes land through pull requests | `on`. `off` writes `IAM/landing.json` with `pull_requests: false`. |
| `--gate-merge-moves on\|off`, `--gate-merge-checks on\|off` | Gate (ii): a merged product pull request proposes status moves; gate (iii): `catalyst gate` checks product pull requests | `on`. `off` lists the module's default rule ids in `IAM/gates.json` `pull_requests.off`. |
| `--yes` | Apply the proposal | Without it: the proposal is printed, exit `3` (an interactive terminal asks instead). Since 0.132.0; a script that ran `init` adds `--yes`. |
| `--userid <id>` | The first userid, fixed | For reproducible examples and tests; default: drawn |
| `--identity-client <id>` | Device-grant client | `catalyst-cli` |
| `--catalyst-client <id>` | Client whose roles carry grants | `catalyst` |
| `--user <name>` | Installer's display name (`DEPLOYMENT.md`, `created_by`, the criterion's git config) | `git config user.name` of the project |
| `--git-username <u>` | Installer username for git/topic branches | `--user` |
| `--rule-doc <file>:<prefix>` | Repeatable. Seeds `rules/<file>.md` with the ID prefix | One document, `<name>-rules.md`, prefix `br`. Choose one per natural seam. On the greenfield path, add `dev-environment-rules:env`. |
| `--test-locations <text>` | Fills `{{TEST_LOCATIONS}}` in `Rules-of-Rules.md` §2 | Placeholder text `*(to be named: …)*` |
| `--agent <id>` | Recorded as `agent` in `catalyst.toml` | `unknown`. Writes no agent file. |
| `--no-runtime` | Skip building the runtime and `.venv` | Do it later with `catalyst runtime install` |
| `--at <dir>` | **Legacy, deprecated**: builds the criterion behind a `.criterion` symlink plus a `<name>.catalyst` pointer | Do not use for new deployments (the kernel's CI stopped using it in 0.120.0) |
| `--user`/`--project` (global) | `--project <dir>` before `init` installs into another directory | — |

### 7.3 What it creates (observed, in order)

Observed output of `init … --yes` (0.140.0, single-user mode; paths shortened):

```text
catalyst: created refs/catalyst/journal in <project> (pins the blobs the journal records so `git gc` keeps them; local only unless `journal pin --share`)
catalyst: created refs/catalyst/journal in <HOME>/.catalyst/projects/shop/criterion (…)
- composed CODE-OF-CONDUCT.md, rules/Rules-of-Rules.md, ACCESS-CONTROL.md, Taskfile.common.yml
- created the kernel's entity folders, each with index, templates catalog and README
- froze the latest definition of every kernel type (INV-23)
- seeded module software-engineering 5.2.0 (recorded in modules/modules.json): 9 entity folder(s), definitions, invariants
- pointed the deployment at catalyst-users (jōshi); <user> (userid <userid>) signs first, in the signers ledger
- wrote the journal, version.txt, DEPLOYMENT.md, README.md, ANALYSIS-PLAYBOOK.md, INVARIANTS.md; vendored bin/catalyst.pyz
- wrote catalyst.toml (the only file catalyst adds to the project); the criterion is <HOME>/.catalyst/projects/shop/criterion
- wrote no agent files into the project: `catalyst agent install <agent>` wires an agent once per machine, at user level
- filled the criterion's runtime <criterion>/.venv (catalyst 0.140.0+g125fdede55df, git-ignored)
- installed the catalyst command <HOME>/.catalyst/bin/catalyst (put <HOME>/.catalyst/bin on PATH)
- initialised the working copy's git history and journaled the install
- note: wrote the journaled product files' blobs into the product repository's .git, kept by the ref refs/catalyst/journal (no commit, no branch, nothing pushed)
Next: `catalyst agent install <agent>` once per machine, then the first rules (catalyst id next-rule) and `catalyst check`. Nothing was committed in the project repository.
```

It took about 2.3 s on 0.133.0, and 30 s on 0.139.0 on a machine busy with other work. With catalyst-users, the fifth line names the provider and its issuer instead, e.g. `(keycloak, http://localhost:8080/realms/catalyst)` (`scripts/catalyst/init.py`); the 0.119.2 run, with the test-only static provider, printed `(static)`.

**In the project:**

| Item | Purpose |
|---|---|
| `catalyst.toml` (untracked) | In sections since 0.140.0 (observed): `format = "1.0-rc"`; `[project]` `name`, `created`, `created_by`, `updated`; `[catalyst]` `kernel`, `module`, `agent`; `[journal]` `since = <HEAD>` (`FORMAT.md` §1). Up to 0.139.0, the same values as flat keys (`project_name`, `kernel_version`, …). Plus the repositories' providers and their API roots when a provider is named or read from `origin` (0.132.0) |
| `.git/refs/catalyst/journal` + blobs | Pins the product blobs the journal names, so `git gc` keeps them |

No `.gitignore`, Taskfile or `.claude/` change.

Everything `init` creates, by place:

```mermaid
flowchart LR
  Init["catalyst init"]
  subgraph P["project"]
    Toml["catalyst.toml (untracked)"]
    PRef[".git/refs/catalyst/journal + blobs"]
  end
  subgraph H["catalyst home"]
    Bin["bin/catalyst, bin/catalyst.cmd"]
    Mach["machine"]
    Rt["runtimes/0.140.0+gSHA/"]
    subgraph C["projects/name/criterion"]
      Docs["composed docs, composition.json"]
      Folders["kernel and module folders"]
      Defs["definitions, frozen"]
      ModR["modules/, modules.json, guides/"]
      Iam["IAM/identity.json, IAM/signers.jsonl"]
      Root["version.txt, DEPLOYMENT.md, README.md,<br/>INVARIANTS*, bin/catalyst.pyz"]
      Venv[".gitignore, .venv/"]
      Jr["development/journal/user@machine/"]
    end
  end
  Init --> P
  Init --> H
```

**In catalyst home:**

| Item | Purpose |
|---|---|
| `bin/catalyst`, `bin/catalyst.cmd` | Launcher |
| `machine` | Random machine id used in journal shard names |
| `runtimes/<version>/` | Runtime venv (observed `runtimes/0.140.0+g125fdede55df/`) |
| `projects/<name>/agent` | This user's agent for the project, written by `catalyst open --agent <id>` |
| `projects/<name>/criterion/` | The criterion (full tree in `10-architecture` §7.3) |

**In the criterion:**

| Item | Purpose |
|---|---|
| Composed docs | `CODE-OF-CONDUCT.md`, `rules/Rules-of-Rules.md`, `ACCESS-CONTROL.md`, `Taskfile.common.yml`, `composition.json` |
| Kernel folders | `rules/` (+ `domains/`, `templates/`, one file per `--rule-doc`, `rules.md`), `reconciliations/`, `workflows/`, `analyses/`, `IAM/{users,roles,groups}/` display templates |
| Module folders (SE) | `requirements/ functional-requirements/ steps/ tests/ features/ decisions/ development/{bugs,house-keeping,roadmaps}/ development/BACKLOG.md` |
| Definitions | `definitions/*.md`, frozen (23 files for kernel 0.140.0 + SE 5.2.0, observed) |
| Module record | `modules/software-engineering/` (release tree), `modules/modules.json` (`source` is the directory or zip name, e.g. `"se"`, or the repository URL for a git source) |
| Guides | `guides/<name>.md`, rendered from each module's guides (0.129.0), frozen after that; SE 5.2.0 brings `instruction-files` (`catalyst guide list`) |
| Identity | `IAM/identity.json`, `IAM/signers.jsonl` (first line: installer's userid, iss, sub, username, name, first_signed). A single-user criterion's `identity.json` records the jōshi and its binding (local account, machine id). |
| Root files | `version.txt`, `DEPLOYMENT.md`, `README.md`, `INVARIANTS.md`, `INVARIANTS.module.md`, `ANALYSIS-PLAYBOOK.md`, `bin/catalyst.pyz` |
| Runtime | `.gitignore` (`/.venv`), `.venv/` |
| Journal | `development/journal/<user>@<machine>/<YYYY-MM-DD>.jsonl` with the install entry. Since 0.140.0 it names every file `init` writes into the criterion, the install ledger aside (BUG-000107), so `check` reports a hand edit to any of them. Observed: a line added to `definitions/README.md` gives `journal unjournaled: … .criterion/definitions/README.md changed since its last journal entry`, exit `1`. |
| git | Repository on branch `main` with one commit, `catalyst init: <name> (kernel X, module id ver)` |

On 0.119.2, `development/journal/` was left **uncommitted** in the criterion (observed `?? development/journal/`). Fixed in 0.120.0 (BUG-000056): on 0.140.0, `git -C <criterion> status` was clean after init, the one commit `catalyst init: shop (kernel 0.140.0, module software-engineering 5.2.0)` holding the journal.

**Atomicity:** any failure rolls back every path init created (an existing empty directory is emptied, not deleted), restores `.gitignore`, and puts a moved `.ledger/` back. So init can simply be re-run.

Without `--yes`, nothing is written either: the proposal is printed and `init` exits `3`.

**Refusals (exit 1, nothing written):**

- `catalyst.toml` or a legacy pointer already exists;
- `.criterion` exists, unless it holds only `.ledger/`;
- the criterion directory is not empty;
- a `.catalystignore` opts the directory out;
- a bad `--name`;
- the module's kernel range excludes the kernel;
- no verified identity (or, with `--mode`, no machine id to bind to).

The all-or-nothing behaviour:

```mermaid
flowchart TD
  I["catalyst init"] --> R{"a refusal?<br/>existing catalyst.toml or pointer, .criterion beyond .ledger/,<br/>criterion dir not empty, .catalystignore, bad --name,<br/>module kernel range, no verified identity"}
  R -- "yes" --> X["exit 1, nothing written"]
  R -- "no" --> W["write everything"]
  W --> E{"any failure?"}
  E -- "yes" --> RB["roll back every created path,<br/>restore .gitignore, put .ledger/ back"]
  RB --> Again["fix the cause and re-run"]
  E -- "no" --> Done["installed"]
```

### 7.4 Verify the install

Observed in the sandbox (0.140.0, SE 5.2.0):

```text
$ catalyst where
project    <project> (catalyst.toml, name shop)
criterion  <HOME>/.catalyst/projects/shop/criterion (home)
$ catalyst check
catalyst check passed (module software-engineering): 0 error(s), 0 warning(s)
$ catalyst journal verify
catalyst journal verify passed: 0 error(s), 0 warning(s)
$ catalyst open
catalyst: shop — criterion … (home)
  kernel 0.140.0 (catalyst.toml pins 0.140.0), runtime 0.140.0+g125fdede55df, agent claude-code
  shared: local (not shared)
  ready
$ catalyst module list
software-engineering 5.2.0  catalyst-software-engineering
    sha256 9b9d395f…
$ catalyst unrecorded
0 commit(s) with changes not in the journal (checked as warnings)
$ catalyst identity whoami      # single-user: mode jōshi, roles jōshi, grants cmd:*, reconcile:full, administers shop, bound_to <account> on machine <id>
$ catalyst guide list
instruction-files  software-engineering  v1  **/*.instructions.md, **/copilot-instructions.md, **/AGENTS.md, **/CLAUDE.md, **/GEMINI.md, **/QWEN.md  /write-instructions
$ catalyst spec          # the §4 commands: /adopt /check-rules /create /freeze /help /journal /list /migrate-definition /reconcile /review-changes /roadmap /role /rule /run-analysis /share /show-backlog /status /sync-framework /user /write-instructions
$ catalyst task          # lists the Taskfile.common.yml tasks (needs go-task)
```

Against 0.119.2, the §4 list gained `/review-changes` and `/rule` (kernel 0.126.0) and `/write-instructions` (SE's guide command), and `check` no longer shows the static provider's warning, since no static provider was used.

---

## 8. The judgment steps after init

These steps implement `cantica-tech/catalyst:BOOTSTRAP.md` §2 and `framework/kernel/INSTANTIATION-GUIDE.md`. Work them from a deployment ledger: copy `framework/kernel/templates/ledger.template.md` to `<criterion>/.ledger/install.todo.md` and add the items of `INSTANTIATION-CHECKLIST.md`. Each item is `[ ]`, `[x]` or `[!] blocked: <reason>`. Re-read the laws every 5 items.

1. **Preconditions.** Confirm the user asked for the install. Resolve the agent's capabilities: sub-agents, memory, slash commands. Choose the path: **greenfield**, **retrofit**, or skeleton only.
2. **Read the module's invariants**: `<criterion>/INVARIANTS.module.md`.
3. **Fill the module's placeholders.** Any document the module requires that still holds `{{PLACEHOLDER}}` is filled by the command the module names.
4. **People, roles and landing**, in catalyst-users:
   - `catalyst role document > roles.json`, then `catalyst-users roles provision roles.json` (since 0.130.0 the kernel's roles are Contributor, Rule Steward, Release Manager, Observer, Admin and Criterion Admin; each module declares its own);
   - `catalyst-users criteria add <name> --admin <user>`;
   - add contributors to the criterion's group, each with a kernel role;
   - then the landing policy: `catalyst landing init --policy standard` (recommended; the other choices are `open`, `reviewed` and `host`). It is signed and journaled and counts as the Admin's assent.
   - Verify with `catalyst landing show`. Observed before any `landing init` (0.140.0): `standard: from the kernel's standard policy (no IAM/landing.json)`, then its five rules.
   - A single-user criterion skips catalyst-users: the jōshi holds every right.
5. **Landing page.** Extend the criterion's `README.md` stub with the project's rule and workflow structure.
6. **First content.** For each domain, first create `rules/domains/<prefix>-<DOMAIN>-<summary>.md` and register it in `rules/domains/domains.md`. Then:

   ```sh
   RULE=$(catalyst id next-rule br AUTH)        # refused until AUTH is registered
   # write the rule heading in rules/business-rules.md and list the ID in rules/rules.md, then:
   catalyst journal append --command "catalyst journal append" --action create --artifact "$RULE" --target "$RULE" \
     --intent "<goal of the change>" --file "<criterion>/rules/business-rules.md" --file "<criterion>/rules/rules.md" \
     --file "<criterion>/rules/domains/domains.md" --file "<criterion>/rules/domains/<domain file>"
   ```

   Create module artifacts with `catalyst new <TYPE> --title … --field Targets=<rule> --tier fix|feature --intent …` (or `/create <type>` in the agent). `catalyst status set`, `link` and `edit` work the same way: each signs, indexes and journals.
   - **Greenfield:** one domain per decision area (runtime, dependencies, style, testing, CI, dev env, repository layout), each rule implemented as real config in the same pass.
   - **Retrofit:** gather rules per area as you touch it, or bootstrap with `/run-analysis --bootstrap` (four-eyes: two blind passes, then a human decides). Ask the user on conflicts.
7. **Finish.**
   - `catalyst check`: no errors, and report the warnings.
   - Delete `dev-instructions.yaml` if it exists.
   - Write a memory note (project, `catalyst where`, date).
   - Present the deployed tree.
   - **Commit or push nothing without the user's yes** (`BOOTSTRAP.md` §4).

The judgment steps as a flow, from the ledger to the user's yes:

```mermaid
flowchart TD
  L["deployment ledger .ledger/install.todo.md"] --> P1["1. Preconditions: the user asked, agent capabilities, path"]
  P1 --> Path{"path"}
  Path -- "greenfield" --> P2
  Path -- "retrofit" --> P2
  Path -- "skeleton only" --> P2
  P2["2. Read INVARIANTS.module.md"] --> P3["3. Fill the module's placeholders"]
  P3 --> P4["4. catalyst-users roles and criteria,<br/>contributors, landing policy"]
  P4 --> P5["5. Extend the criterion README"]
  P5 --> P6["6. First content: domains, then rules, then artifacts"]
  P6 -- "greenfield" --> G["one domain per decision area,<br/>each rule implemented as real config"]
  P6 -- "retrofit" --> R["rules per area as touched,<br/>or /run-analysis --bootstrap"]
  G --> P7
  R --> P7
  P7["7. Finish: catalyst check, memory note, present the tree"] --> Y{"user's yes?"}
  Y -- "yes" --> C["commit or push"]
  Y -- "no" --> N["nothing leaves the machine"]
```

---

## 9. Commit `catalyst.toml`, install the commit hook

These steps run only on the owner's yes.

```sh
catalyst hook install           # since 0.120.0: prints the hook it would write and exits 3; re-run with --yes on the owner's yes
catalyst hook install --yes     # writes .git/hooks/commit-msg (never tracked); an existing commit-msg hook is left for you to merge
git add catalyst.toml
git commit -m "chore: install catalyst"
catalyst trace HEAD^!           # this commit traces: an ID, a chore:, or the hook's commit-note
```

- **What the hook does (since 0.126.0):** it reviews the staged source change and writes catalyst's signals into the message as git trailers: `Catalyst-Note: -1` always (the files it onboards), `Catalyst-Warning: 0` for something to look at, `Catalyst-Break: 1` when a rule does not hold. A commit needs **no ID and no `chore:` any more**: the note traces it. A break stops the commit only for a signer holding the rule grant (`cmd:rule`, the Rule Steward's by default, or `cmd:*`), who changes the code, amends a rule (`/rule`) or acknowledges it with a `Catalyst-Ack: <why>` line; anyone else commits with the break in the message. The source's monitor (`catalyst monitor --branch <b>`) later onboards such commits (§12). To bypass the hook once, use `git commit --no-verify`, and only with the owner's say-so.
- **Observed (0.140.0):** without `--yes`, `would write <project>/.git/hooks/commit-msg: the commit-msg hook (catalyst's signals written into each source commit's message: …), run through <HOME>/.catalyst/bin/catalyst; nothing else changes`, exit `3`; with it, `installed <project>/.git/hooks/commit-msg`. A commit with the plain message `install catalyst` went through and received `Catalyst-Note: -1 onboards 1 file(s): +catalyst.toml`; `catalyst trace HEAD^!` then printed `catalyst trace passed: 1 commit(s) checked, 0 without a trace, 0 with unrecorded changes`. `catalyst trace HEAD` checks the whole history: it failed on the repository's own earlier `initial commit`, which cites nothing, so name a range in a project that had commits before catalyst. Since 0.120.0 (BUG-000052) the hook's fallback CLI is the launcher for a criterion in catalyst's home.

The commit-msg hook's decision (0.126.0 and later):

```mermaid
flowchart TD
  C["git commit"] --> H[".git/hooks/commit-msg<br/>catalyst hook commit-msg --route"]
  H --> S{"source files staged?"}
  S -- "no" --> OK0["nothing written, commit goes through"]
  S -- "yes" --> T["trailers written: Catalyst-Note,<br/>Catalyst-Warning, Catalyst-Break"]
  T --> B{"a break, and the signer holds the rule grant?"}
  B -- "no" --> OK["commit goes through, signals in the message"]
  B -- "yes" --> Q{"Catalyst-Ack: line?"}
  Q -- "yes" --> OK
  Q -- "no" --> X["commit stopped: change the code, or /rule"]
  C -. "git commit --no-verify, only with the owner's say-so" .-> Skip["hook skipped"]
```

---

## 10. Create the criterion remote and share it

### 10.1 Create the repository on GitHub

Create an **empty private** repository, for example `cantica-tech/<project>-criterion`. catalyst does not create it.

```sh
gh repo create cantica-tech/<project>-criterion --private
```

### 10.2 First publication

```sh
catalyst share create git@github.com:cantica-tech/<project>-criterion.git --protect
# prints the plan and exits 3 (assent gate). Observed (0.140.0):
#   catalyst: publishing needs the user's assent (INV-4): show them the above, then re-run with --yes
#   publish this criterion to git@github.com:example-org/shop-criterion.git (shared branch criterion); catalyst.toml records it and is staged in the project, not committed
catalyst share create git@github.com:cantica-tech/<project>-criterion.git --protect --yes
```

What it does:

- sets `origin` on the criterion and uses the shared branch `criterion` (`--branch` overrides it);
- writes and commits `.gitattributes` (union merge for journal shards, `IAM/signers.jsonl` and generated indexes), `.github/workflows/catalyst.yml` (the PR gate) and `bin/catalyst.pyz.sha256`;
- pushes the branch and the pins;
- with `--protect`, applies GitHub branch protection: PRs required, `catalyst` check required (strict), no force-push or deletion. This needs `gh` with admin rights (`catalyst criterion protect` alone asks first since 0.120.0: exit `3` without `--yes`);
- signs its journal entries as the verified identity, after checking its `share` grant (since 0.120.0, BUG-000049; before, the git driver signed as the users file's first person, else the fixed actor `catalyst`);
- writes the criterion's URL and branch into the project's `catalyst.toml` (`[criterion]` `url` and `branch`). This is **staged, not committed**; commit it with the owner's yes (`git commit -m "chore: share the criterion"`).

The first publication, with the assent gate:

```mermaid
sequenceDiagram
  actor Owner
  participant Agent
  participant CLI as catalyst share create
  participant GH as GitHub
  Agent->>GH: gh repo create org/project-criterion --private
  Agent->>CLI: share create url --protect
  CLI-->>Agent: the plan, exit 3
  Agent->>Owner: shows the plan
  Owner-->>Agent: yes
  Agent->>CLI: share create url --protect --yes
  CLI->>CLI: origin, .gitattributes, catalyst.yml, pyz sha256, commit
  CLI->>GH: push branch criterion and the pins
  CLI->>GH: branch protection: PRs, catalyst check, no force-push
  CLI->>CLI: stage the criterion's URL and branch in catalyst.toml
  Agent->>Owner: commit catalyst.toml?
  Owner-->>Agent: yes
  Agent->>Agent: git commit -m "chore: share the criterion"
```

**Verify:**

- `catalyst share info` shows driver `git` and the URL;
- `catalyst share status --fetch` reports 0 ahead/behind;
- on GitHub, the `catalyst` workflow exists on branch `criterion`.

The 10.2 commands were run only as a dry run in the sandbox (exit 3, on 0.119.2 and again on 0.140.0); no real push was made.

For the **product** repository, `catalyst gate --protect` (0.126.0) makes the `catalyst-gate` status check required on GitHub, GitLab or Forgejo; since 0.131.0 it no longer requires an up-to-date branch unless `--up-to-date` is given. See `framework/kernel/CLI.md`.

**Failures:**

| Symptom | Cause and fix |
|---|---|
| Push denied | SSH key or permissions. |
| Remote already has a branch not contained in local history | Refused: fetch and merge first. |
| `--protect` fails | The remote is not on GitHub, or you are not an admin: set the protection by hand. |
| Private repository in CI | Needs a deploy key or token (§15). |

### 10.3 Alternative: share through a server

```sh
catalyst share create <server-url> --driver serve --as <you> --yes
```

This writes `share = "serve"` and `share_url`. Each user then runs `catalyst share login <url>` with a token issued by `catalyst serve token`. The server is `catalyst serve [--db] [--host] [--port]`, on `127.0.0.1:8765`, with TLS handled by a reverse proxy. This path is not covered further here.

---

## 11. A second machine

Prerequisites: §1 tools, the SSH key with access to the **private** criterion repository, and the identity provider (§2) reachable at the **same issuer URL** as the pointer.

```sh
git clone git@github.com:cantica-tech/<product>.git && cd <product>
python3 <any catalyst.pyz ≥ the pinned kernel, or the launcher if already installed> open
#   clones catalyst_repo_url (branch criterion_branch) into $HOME/.catalyst/projects/<project_name>/criterion,
#   fetches the product's journal pins, fills <criterion>/.venv from the criterion's own bin/catalyst.pyz,
#   installs the launcher if missing, and prints a to-do list (exit 0 = ready, 1 = something left, 4 = not a project; 2 before 0.121.0)
export PATH="$HOME/.catalyst/bin:$PATH"
catalyst open --agent claude-code        # records this user's agent in $HOME/.catalyst/projects/<name>/agent (never in catalyst.toml); any agent id
catalyst where
catalyst identity login                  # issuer from IAM/identity.json; or rely on the system account (setup on this machine)
catalyst identity whoami
catalyst agent install claude-code       # if not done on this machine
catalyst hook install --yes              # optional, per clone (asks without --yes)
catalyst check
```

Equivalent explicit commands: `catalyst share join [<url>]` (or `catalyst criterion join`).

The second machine's sequence:

```mermaid
sequenceDiagram
  actor Dev as Engineer on machine 2
  participant Prod as product repository
  participant CLI as catalyst open
  participant Rem as criterion repository
  participant IdP as identity provider, same issuer
  Dev->>Prod: git clone
  Dev->>CLI: python3 catalyst.pyz open
  CLI->>Rem: clone catalyst_repo_url, branch criterion_branch
  CLI->>Prod: fetch the journal pins
  CLI->>CLI: fill criterion .venv from its bin/catalyst.pyz, install the launcher
  CLI-->>Dev: to-do list, exit 0 ready, 1 left, 4 not a project
  Dev->>CLI: catalyst open --agent claude-code
  Dev->>IdP: catalyst identity login
  Dev->>CLI: catalyst check
```

- **Refusals:**
  - a same-named criterion with a different remote;
  - `share pull` / `join` while local work is unpublished.
- **Verify:** `catalyst open` ends with `ready`; `catalyst where` shows `(home)`; `catalyst check` passes.
- **Observed (0.140.0)**, on the first machine: `catalyst open --agent claude-code` added `done: agent claude-code recorded for this user (<HOME>/.catalyst/projects/shop/agent)` before `ready`.
- **Not verified here:** the clone path. No real remote was used, per the read-only constraint.

---

## 12. Day-to-day sharing

```sh
catalyst share status --fetch                 # unpublished changes, ahead/behind
catalyst share push -m "<message>"            # preview, exit 3
catalyst share push -m "<message>" --yes      # topic branch <git_username>/<UTC ts>, rebase, index regen, check, integrity, push, pins, gh PR
# reviewer merges the PR on GitHub (the catalyst check must be green)
catalyst share pull                           # fast-forward; refuses with unpublished work
```

Two people changed the same entity or rule document (since 0.141.0):

- Changes to different parts (a field, a section, a rule) land together, and nobody is asked.
- When both changed one part, the push shows both versions, publishes nothing and exits `3`. You answer for each, with the code it prints:

  ```sh
  catalyst share push -m "<message>" --yes --take-shared <code>   # keep the shared version of that part
  catalyst share push -m "<message>" --yes --dispute <code>       # open a RECON- case holding both
  ```

  The shared version stands until the case is decided. The rest of your work is published either way. An answer counts only for the two versions shown: if either changes, you are asked again.
- An agent shows you the question and never answers it (L4).
- `share pull` through a server asks the same questions. A server's landing has nobody to ask, so it opens the case.
- Sometimes two changes are fine alone and wrong together: one person retires a rule while another files a bug citing it. Both land, and a `RECON-` case names them.
- Two pull requests merged one after the other are checked together once they landed. `share pull` tells you of a clash, and the next push of whoever landed second opens the case. `catalyst criterion combined` lists such clashes, and `--open` opens the cases.

What still stops a push (a file under `IAM/`, a template, a file one side removed):

- The push aborts with nothing pushed. Resolve it by hand, or withdraw your side. To withdraw, keep a copy of your version, then in the criterion run `git rebase origin/criterion`. At each stop, take the shared version (`git checkout --ours -- <file>`, then `git add -- <file>`) and run `git rebase --continue`. Then journal the file with `--allow-unchanged`, propose your copy with `catalyst propose <ID> --from <copy>`, and push again. `CLI.md` gives the commands in full (`criterion push`). Taking the shared file in a new commit is not enough: the push replays your earlier commit first, and it conflicts again.
- An agent never resolves such a stop (L4).
- Since 0.139.0 the stop is journaled, once per set of versions, and committed on your topic branch. Whoever settles a conflict by taking another person's version counts as its author beside them: at an approval gate, a third person must approve it.
- Through a server (0.139.0): a landing that shares a file with an open one stays `held` until that one is merged or closed. Since 0.141.0 a document both sides changed lands by part, and a part both changed opens a `RECON-` case. For that the server must be able to sign its own entries (`serve members open`); otherwise the landing stops.
- GitHub's merge button ignores `merge=union`, so a PR that has fallen behind may show conflicts there. Run `share push` again; it rebases, and the union merge applies.

A round of sharing between two contributors:

```mermaid
sequenceDiagram
  actor A as Contributor A
  participant GH as criterion repository
  participant CI as catalyst check on the PR
  actor Rev as Reviewer
  actor B as Contributor B
  A->>A: share status --fetch
  A->>A: share push -m msg: preview, exit 3
  A->>GH: share push -m msg --yes: topic branch, pins, PR
  GH->>CI: run the gate
  CI-->>GH: catalyst check green
  Rev->>GH: merge the PR
  B->>GH: share pull, fast-forward
```

What to do when a push meets someone else's change:

```mermaid
flowchart TD
  P["share push --yes"] --> K{"one part changed<br/>on both sides?"}
  K -- "yes" --> Q{"exit 3: you answer"}
  Q -- "--take-shared" --> C
  Q -- "--dispute" --> D["a RECON- case holds both"]
  D --> C
  K -- "no" --> C{"a file with no parts<br/>in conflict?"}
  C -- "no" --> OK["pushed, PR opened"]
  C -- "yes" --> Ab["aborted, nothing pushed"]
  Ab --> H{"the human's choice"}
  H -- "resolve" --> Res["resolve by hand"]
  H -- "withdraw" --> W["rebase by hand on origin/criterion,<br/>taking the shared version; journal it"]
  W --> Rc["catalyst propose: a RECON- case<br/>with your version"]
  Res --> P
  Rc --> P
  OK --> B{"PR behind and GitHub shows conflicts?"}
  B -- "yes" --> P
```

Commits made in the **product** outside catalyst:

1. `catalyst unrecorded` (or `inbox`) lists them.
2. A commit carrying the hook's commit-note (§9) waits for the source's monitor: `catalyst monitor --branch <b> [--review]` onboards it with its signals (a Criterion Admin's, an Admin's or the jōshi's; `--branch` is required since 0.127.0). Since 0.132.2, `check`, `trace` and `unrecorded` name `catalyst monitor` for such a commit, not `journal adopt`.
3. A commit without a commit-note: record it with `catalyst journal adopt <rev|A..B> --intent "<why>"`, or revert it.
4. A break the monitor recorded is settled by a holder of the rule grant: `catalyst signal settle <commit> --how rule|dismiss` (0.132.1).
5. To share the product's pins, run `catalyst journal pin --share`; it pushes only the `refs/catalyst/journal` ref.

Product commits made outside catalyst:

```mermaid
flowchart LR
  C["product commit outside catalyst"] --> L["catalyst unrecorded, or inbox, lists it"]
  L --> N{"commit-note in the message?"}
  N -- "yes" --> M["catalyst monitor --branch b"]
  N -- "no" --> A["catalyst journal adopt rev --intent why"]
  N -- "no" --> R["revert it"]
  M --> P["catalyst journal pin --share<br/>pushes refs/catalyst/journal only"]
  A --> P
```

---

## 13. Upgrading

### 13.1 Get the new release

`git -C <dist> pull`, and keep both the old and new `kernel-v<ver>.zip` files in their `catalyst/kernel/v<ver>/` directories.

### 13.2 Plan, then apply (the mechanical half of `/sync-framework`)

```sh
catalyst sync plan  --kernel <dist>/catalyst/kernel/v<new>/kernel-v<new>.zip \
                    --module <dist>/catalyst/modules/software-engineering/v<new>/software-engineering-v<new>.zip
catalyst sync apply --kernel … --module …
catalyst migrate --kernel <same zip>          # judgment steps + template versions to add
catalyst migrate --apply --kernel <same zip>  # takes layout + kernel template steps (module templates only with --template)
catalyst check
```

- **Base kernel.** The base is found next to the target zip as `…/v<deployed>/kernel-v<deployed>.zip`, or from the checkout's git tag of the deployed version. Otherwise pass `--base-kernel`.
- **From 0.144.0 or older, install the new runtime first**, once per machine (BUG-000119):

  ```sh
  python3 <dist>/catalyst/kernel/v0.144.1/catalyst.pyz runtime install
  ```

  The catalyst that runs an upgrade builds the runtime, and one from 0.144.0 or older builds it without the compiled
  code: the upgrade works, but commands stay slow. Once that runtime is installed, every upgrade on the machine copies
  it. To check: `<criterion>/.venv/lib/python3*/site-packages/catalyst-app` exists.
- **`apply` does:**
  - re-vendors `bin/catalyst.pyz`;
  - copies `INVARIANTS*`, `ANALYSIS-PLAYBOOK.md` and `definitions/README.md`;
  - refreshes `modules/<id>/` and `modules.json` (with `history`);
  - recomposes the governing documents, keeping local edits;
  - creates definitions for new types only (existing ones are frozen, INV-23);
  - renders a module guide the criterion does not have yet into `guides/` (0.129.0);
  - retires catalyst's old project files (`.claude/commands/*` that were never edited, and hooks in `.claude/settings.json`);
  - bumps `version.txt` and `kernel_version`;
  - journals one `/sync-framework` entry;
  - refills `.venv`.
- **Observed (0.140.0):** with an identical version, `Plan: kernel 0.140.0 -> 0.140.0; module 5.2.0 -> 5.2.0 / nothing to change`, and `migrate` prints `nothing to migrate: … up to date with kernel 0.140.0`.
- **Observed upgrade, 0.139.0 to 0.140.0** (kernel only, single-user mode):

  ```text
  $ catalyst sync apply --kernel <dist>/catalyst/kernel/v0.140.0/kernel-v0.140.0.zip
  Synced: kernel 0.139.0 -> 0.140.0
      update  cli        .criterion/bin/catalyst.pyz  (catalyst 0.140.0)
      update  version    .criterion/version.txt + pointer  (0.139.0 -> 0.140.0)
  Migrations — their judgment steps are the agent's, in this order:
    kernel 0.140.0/catalyst-toml-in-sections.md (0.139.0 -> 0.140.0)
  Next: the migrations' judgment steps above, a DEPLOYMENT.md history line (journaled), then `catalyst check`.
  $ catalyst migrate --kernel <same zip>
    auto  journal   record 165 file(s) of the criterion the journal does not name, as committed
    you   sections  write catalyst.toml in sections, once every catalyst (0.139.0 or later) and tool that opens this project reads them (optional: `catalyst migrate --apply --sections`)
  Next: `catalyst migrate --apply` takes the auto steps, journaled; the others are yours.
  $ catalyst migrate --apply --kernel <same zip>
    you   sections  …
    done  recorded the first state of 165 file(s) the journal did not name
  Left to a person: 1 step(s) above.
  ```

  Run `migrate --apply` once on every criterion installed before 0.140.0: until then, `check` misses a hand edit to
  the files that install did not journal. `catalyst.toml` stayed flat; `migrate --apply --sections` then wrote it in
  sections, not committed, and `check` passed. Since 0.141.0 the `sections` step is `auto`: a plain `migrate --apply`
  takes it, and no other command works until it has.
- **Judgment and finishing steps (SYNCHRONIZE.md):**
  - one user confirmation before starting;
  - each migration's judgment steps (`catalyst migrate` lists them; for example 0.130.0 "upgrade the modules, provision the roles again (`catalyst role document`), give each person a kernel role", 0.126.0 "hand-made changes and single-user mode", 0.116.0 "choose the landing policy", 0.106.0 "point at catalyst-users, provision roles");
  - since 0.128.0, every `migrate` run also lists a `reference` step that rewrites `.criterion/` paths in the criterion's living documents to `$HOME/.catalyst/projects/<name>/criterion/`, taken by `--apply`;
  - update `DEPLOYMENT.md`;
  - a four-eyes verification against `INSTANTIATION-GUIDE.md` (two independent sub-agents). Since 0.144.0 it is
    waived for a sync that changes only the CLI and the version and has no migration; `sync plan` and `sync apply`
    say whether it is needed, and `sync apply` prints the command that records the approval.
- **Shared criterion order:** sync, `share push --yes`, merge the PR. Teammates then `share pull`, and `catalyst open` refills their `.venv`.
- **Refusals:**
  - A module needing a kernel newer than the one the shared criterion's CI gate runs: sync the **kernel alone**, publish and merge, pull, then sync the module. This applies to SE 5.2.0, which needs kernel `>=0.139.0`.
  - A recompose conflict stops the sync before anything is written: resolve it, or `catalyst freeze` the item (`.frozen`).
- **Module only:** `catalyst module upgrade <id> [<source>@<tag>] [--plan]`; `catalyst module available <id>` lists tags (needs the network).
- **Add a second module:** `catalyst module install <dir|zip|git-url@ref> --kernel <deployed kernel>` (`--kernel` defaults to the kernel the CLI carries). Observed on 0.140.0: `knowledge-base` 0.11.0 from its zip beside SE 5.2.0, then `catalyst check` passed for both.
- **One definition:** `catalyst definition migrate <type> <version>`.

Upgrading a shared criterion, kernel before module when the CI gate needs it:

```mermaid
flowchart TD
  G["git pull the distribution repository,<br/>keep old and new kernel zips"] --> P["catalyst sync plan --kernel --module"]
  P --> Q{"module needs a kernel newer<br/>than the criterion's CI gate runs?"}
  Q -- "yes" --> K["sync the kernel alone"]
  K --> KP["share push --yes, merge the PR, share pull"]
  KP --> M["sync the module"]
  Q -- "no" --> A["catalyst sync apply --kernel --module"]
  M --> Mig
  A --> RC{"recompose conflict?"}
  RC -- "yes" --> F["stopped before writing: resolve, or catalyst freeze the item"]
  RC -- "no" --> Mig["catalyst migrate, then migrate --apply"]
  Mig --> J["judgment steps of SYNCHRONIZE.md:<br/>confirmation, migration steps, DEPLOYMENT.md, four-eyes check"]
  J --> Ch["catalyst check"]
  Ch --> Sh["share push --yes, merge the PR"]
  Sh --> T["teammates: share pull, catalyst open refills .venv"]
```

---

## 14. Verification checklist

| Check | Command | Expected |
|---|---|---|
| Locator | `catalyst where` | project, and `criterion … (home)` |
| Readiness | `catalyst open` | `ready`, exit 0 |
| Everything | `catalyst check` (`--strict` turns warnings into errors) | `0 error(s)`. Warnings are listed; the static provider warning appears only in tests. |
| Journal | `catalyst journal verify` | `0 error(s)` |
| Manual changes | `catalyst unrecorded` | `0 commit(s)` |
| Commits traced | `catalyst trace <base>..HEAD` | pass |
| Indexes | `catalyst index regen --check` | no drift |
| Module integrity | `catalyst module verify` | exit 0 |
| Runtime | `catalyst runtime status` | `criterion_runtime` = vendored CLI version |
| Identity | `catalyst identity status` / `whoami` | logged in, `verified yes` (0.123.0), grants listed; or `single-user (jōshi)` and its binding |
| Agent | `catalyst agent status` | `claude-code installed …` (one row per agent, `-` when not wired) |
| Sharing | `catalyst share status --fetch` | 0 unpublished, 0 behind |
| Hooks | <code>echo '{"session_id":"x","cwd":"'$PWD'"}' \&#124; catalyst hook start --quiet; … \&#124; catalyst hook stop</code> | exit 0 (re-observed on 0.140.0), with a baseline `sessions/x.json` in the criterion's `.git/catalyst/`. After a change to `catalyst.toml` that is not journaled, `hook stop` exits 2 and names it. |
| Bare criterion (CI) | `python3 bin/catalyst.pyz --working-copy . check` in the criterion | pass |
| Explain | `catalyst why L5`, `catalyst why INV-17` | text |

---

## 15. Product CI

Optional. It adds trace checking to the product repository.

```yaml
- env:
    CATALYST_HOME: ${{ runner.temp }}/catalyst
  run: |
    read -r name url branch < <(python3 -c 'import tomllib
    d = tomllib.load(open("catalyst.toml", "rb"))
    c = d["criterion"]
    print(d["project"]["name"], c["url"], c.get("branch") or "criterion")')
    git clone -q -b "$branch" "$url" "$CATALYST_HOME/projects/$name/criterion"
    python3 "$CATALYST_HOME/projects/$name/criterion/bin/catalyst.pyz" trace "$range"
```

This comes from `framework/kernel/CLI.md`. A private criterion needs a read-only deploy key or token for the clone. The criterion repository's own PR gate is written by `share create` (§10).

The same key lets the security module check each change and, every day, everything:
[40 §12.6](40-modules.md#126-the-gate-on-github-step-by-step) gives the steps, from the key to the workflow.

---

## 16. Legacy deployments

Legacy shapes are a `<name>.catalyst` JSON pointer, or a `.criterion` symlink, directory or submodule:

- `catalyst migrate` lists the `layout` step;
- `catalyst move --to-home` moves the criterion to `$CATALYST_HOME/projects/<name>/criterion`, converts the pointer to `catalyst.toml`, drops `/.criterion` from `.gitignore`, turns a submodule into a standalone repository, and fills the runtime. Product changes are staged, not committed.

Moving a legacy deployment into catalyst's home:

```mermaid
flowchart LR
  L["legacy: name.catalyst pointer,<br/>.criterion symlink, directory or submodule"] --> M["catalyst migrate lists the layout step"]
  M --> Mv["catalyst move --to-home"]
  Mv --> C["criterion in $CATALYST_HOME/projects/name/criterion"]
  Mv --> T["pointer converted to catalyst.toml,<br/>/.criterion dropped from .gitignore"]
  Mv --> R["runtime filled"]
  T --> S["product changes staged, not committed"]
```

To rename a project, run `catalyst move --name <new>`. For a new agent on the same machine, run `catalyst open --agent <id>`.

---

## 17. Uninstall and rollback

The kernel has **no `catalyst uninstall` verb for a project**. Law L7 says IDs and records are retired, never deleted. The steps below are the manual reverse of what init and the wiring create. Run them only on the owner's explicit decision.

| What | How to undo | Notes |
|---|---|---|
| Failed `init` | Nothing to do: init rolls back on failure; fix the cause and re-run | — |
| Agent wiring | `catalyst agent uninstall claude-code` (removes `hooks.Stop`, `hooks.SessionStart`, `hooks.PostToolUse`, and the user-scope MCP server) | Observed (0.140.0): `<HOME>/.claude/settings.json: removed hooks.Stop, hooks.SessionStart, hooks.PostToolUse` / `claude mcp: catalyst removed (user scope)` (0.119.2 printed `cleared …`). `<file>.before-catalyst` backups remain; a file catalyst created is removed (0.129.0). Other agents: `catalyst agent uninstall <agent>`. |
| Commit hook | `rm .git/hooks/commit-msg` (check it is catalyst's: the header line) | — |
| Product pins | `git update-ref -d refs/catalyst/journal` (and `git push origin :refs/catalyst/journal` if shared) | After this, `journal restore` loses blobs `git gc` prunes |
| Project file | `git rm catalyst.toml` and commit | After this the project is ungoverned: `check` and hooks exit 0 outside a deployment |
| Local criterion | `rm -rf $HOME/.catalyst/projects/<name>` | Push first if it is shared, or the unpublished work is lost. The remote criterion repository is a separate artifact; archive it on GitHub rather than deleting it. |
| Runtimes and launcher | `rm -rf $HOME/.catalyst/runtimes/<ver>` (old builds accumulate); `rm -rf $HOME/.catalyst/bin` | The launcher is shared by every project on the machine |
| Identity | `catalyst identity logout` (revokes the session and deletes the tokens) | — |
| catalyst-users / Keycloak | `docker compose down` in catalyst-users; delete `.keycloack/` to wipe | This affects every deployment that signs through it |
| A bad change in the criterion | Not a git revert of the journal. Make a new journaled change: `catalyst restore <id> --to <timestamp>`, or `catalyst journal restore <ts> <empty dir>` to inspect the old state. To withdraw an unmerged PR, close it and reset the topic branch. | The journal is append-only |
| A kernel upgrade | Before merge, close the PR and `git -C <criterion> reset --hard origin/criterion` (local, not yet shared). After merge, sync to the older kernel release with `sync apply --kernel <old zip>` | Untested; migrations are not written to be reversible |
| A secret journaled | `catalyst journal redact <blob> --intent "<why>"`, then rotate the secret | History rewriting (`git filter-repo`) is the owner's call |

What sits where, and the command that undoes it:

```mermaid
flowchart TB
  subgraph Machine["user level, per machine"]
    Ag["agent wiring"] --> AgU["catalyst agent uninstall claude-code"]
    Rt["runtimes and launcher"] --> RtU["rm -rf runtimes/ver, bin/"]
    Id["identity tokens"] --> IdU["catalyst identity logout"]
    KC["catalyst-users, Keycloak"] --> KCU["docker compose down"]
  end
  subgraph Project["project"]
    Hk["commit hook"] --> HkU["rm .git/hooks/commit-msg"]
    Pins["product pins"] --> PinsU["git update-ref -d refs/catalyst/journal"]
    Toml["catalyst.toml"] --> TomlU["git rm catalyst.toml, commit"]
  end
  subgraph Crit["criterion"]
    Lc["local criterion"] --> LcU["push first, then rm -rf projects/name"]
    Bad["a bad change"] --> BadU["a new journaled change: catalyst restore"]
    Sec["a journaled secret"] --> SecU["catalyst journal redact, rotate the secret"]
  end
```

---

## 18. Troubleshooting table

| Symptom (message) | Cause | Fix |
|---|---|---|
| `catalyst: pass --kernel <framework/kernel …>` (exit 2) | Running a pre-0.120.0 pyz without `--kernel` | Add `--kernel <unzipped release>`, or use a kernel ≥ 0.120.0 (it bundles its kernel) |
| Exit `4` | No deployment (since 0.121.0): no `catalyst.toml` at or above the directory or `--project`, or `--working-copy` naming none | Run from the project, or pass `--project`; a script that tested `2` for this tests `4` |
| Exit `2` | A usage error only (since 0.121.0), or a blocking `hook stop` | Read the message; `--working-copy` given to a command that finds the project itself is refused this way |
| `catalyst init — proposed (re-run with --yes to apply)` (exit `3`) | Since 0.132.0 `init` proposes first | Show the proposal to the user; re-run with `--yes` on their yes |
| `catalyst: pass --module <id> … Found: none` (exit 2) | No module given or found | `--module <id> --module-dir <dir>` |
| `this machine's id cannot be read: a single-user criterion is tied to a machine it can name` | `--mode jōshi` and the machine id is unreadable: on macOS `ioreg` (in `/usr/sbin`) not on `PATH`; on Linux no `/etc/machine-id` | Observed on 0.140.0 with a trimmed `PATH`: put `/usr/sbin` back on `PATH` |
| `catalyst setup: no repository provider chosen yet` (exit `3`) | `catalyst setup` (0.132.0) with no `--repository` and none in the profile | `catalyst setup --repository hosted\|local\|git`, then `--yes` |
| `people are catalyst-users' (design 29): pass --identity-issuer …` | No catalyst-users settings and no issuer | §2, then `--identity-issuer` and `identity login` |
| `no verified identity: not logged in to <issuer>` | Token missing or expired, and no system account | `catalyst identity login` (a token kept under the pre-0.120.0 `url` pointer shape is no longer read: log in once more) |
| `check` warns that `IAM/identity.json` names its provider by `url` and `realm` | A pre-0.120.0 pointer | `catalyst migrate --apply` (migration 0.120.0) rewrites it as the issuer |
| `no one is logged in, and the system account cannot sign in` | Keycloak down, or `password_command` failing | Start Keycloak; test `catalyst-users whoami --system` |
| `--as X: you are logged in as Y` | `--as` names someone else | Sign only as yourself |
| `a criterion named '<n>' already exists` | Name used on this machine | Choose another `--name`, or `catalyst open` an existing one |
| `<works with kernel …, not …>` | Module/kernel version mismatch | Use a matching release pair |
| `domain 'X' is not registered in rules/domains/domains.md` | `id next-rule` before the domain exists | Create and register the domain file first |
| `WARNING version drift` / `kernel_version` ≠ `version.txt` | Half-applied sync, or a teammate synced | `catalyst open` / `share pull`; re-run `sync apply` |
| `format … not supported` (error) | CLI older than the deployment's format | Update the vendored CLI (sync) or use the newer launcher runtime |
| `no runtime installed` | Launcher with no runtime | `python3 <pyz> runtime install` |
| `<dir> has no reachable criterion` | Fresh clone | `catalyst open` |
| Stop hook keeps blocking | New failures this session | Fix them, or `catalyst check` to see them. `governance = "suspended"` is the owner's emergency switch. |
| Exit `3` | Assent gate | Show the output to the user; re-run with `--yes` only after their yes |
| `refs/catalyst/journal` appears in the product repo | Normal: pins | Keep it; share with `journal pin --share` |
| `share push`: `nothing to push` with uncommitted changes | A bug fixed in 0.119.2 | Upgrade |
| The criterion's `development/journal/` is untracked after init | First commit made before the install entry (fixed in 0.120.0, BUG-000056) | Commit it, or `share create` will; upgrade |
| Old runtimes fill `$CATALYST_HOME/runtimes/` | One runtime per CLI build | `catalyst runtime prune`, then `--yes` (0.120.0) |

Triage for a writing verb that fails on identity:

```mermaid
flowchart TD
  F["a writing verb fails"] --> Q1{"message names catalyst-users<br/>or --identity-issuer?"}
  Q1 -- "yes" --> A1["§2: set up catalyst-users,<br/>then --identity-issuer and identity login"]
  Q1 -- "no" --> Q2{"no verified identity:<br/>not logged in?"}
  Q2 -- "yes" --> A2["catalyst identity login"]
  Q2 -- "no" --> Q3{"system account cannot sign in?"}
  Q3 -- "yes" --> Q4{"Keycloak answers?"}
  Q4 -- "no" --> A4["start Keycloak"]
  Q4 -- "yes" --> A5["test catalyst-users whoami --system:<br/>password_command must print the password first"]
  Q3 -- "no" --> Q5{"--as names someone else?"}
  Q5 -- "yes" --> A6["sign only as yourself"]
```

---

## 19. Environment variables

| Variable | Effect |
|---|---|
| `CATALYST_HOME` | Catalyst's home (default `$HOME/.catalyst`): criteria, runtimes, launcher, identity, users. Use it for sandboxes and CI. |
| `CATALYST_USERS_HOME` | catalyst-users' home (default `$CATALYST_HOME/users`) |
| `CATALYST_USERS_POINTER` | Pointer document selecting the catalyst-users provider |
| `CATALYST_USERS_*` | Keycloak settings overrides |
| `CATALYST_ALLOW_STATIC_IDENTITY=1` | Allows the test-only static provider. **Tests and CI only; never in production.** |
| `CATALYST_FOOTER=0` | Disables the stderr status line |
| `AGENT_CMD` | Overrides the agent command used by `catalyst task` (default from the recorded agent: `<agent id> -p`, `claude -p` for `claude-code`) |
| `CMD_PREFIX` | Overrides what precedes a command's name in `catalyst task`'s prompt (`/catalyst:` for `claude-code`, else `/`) |
| `CLAUDE_PROJECT_DIR` | Project the MCP server serves when the client sends no roots |
| `CODEX_HOME`, `VIBE_HOME` | Where `catalyst agent install codex` / `vibe` write (default `~/.codex`, `~/.vibe`) |
| `CATALYST_MODULES_DIR` | (catalyst repo) where `check_kernel_purity.py` finds module checkouts |
| `STANDARDS_DIR` | (catalyst repo) location of the `cantica-tech/standards` checkout for `task lint` |
| `PUBLISH_DIR` | (catalyst repo) distribution repository checkout for `task release:publish` |
