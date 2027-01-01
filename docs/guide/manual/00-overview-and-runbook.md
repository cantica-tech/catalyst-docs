---
title: "00 — The catalyst fleet: overview, deployment runbook and index"
classification: Public
---

This manual is the technical companion of the guide. The guide explains what catalyst is; this manual is for the
engineer who installs, operates and releases every part of it from nothing. It describes the fleet as it stands on
2027-01-01: kernel **0.144.1**, software-engineering module **5.3.0**, knowledge-base module **0.11.0**, catalyst-users
**0.12.0**, catalyst-mcp **0.7.0**, catalyst-kb-engine **0.20.0**, catalyst-kb-container **0.16.3**, Catalyst Studio
(catalyst-ui: VS Code extension and desktop app) **0.98.4**, catalyst-user-management **0.1.0** (new).

What changed since the 2026-12-10 edition, in one place (kernel 0.134.0 to 0.144.1,
`cantica-tech/catalyst:CHANGELOG.md`):

- **Merges are decided part by part** (0.139.0 to 0.142.0): the **merge table** says, for every part of an entity,
  which role writes it and which decides it (the kernel has its own rows, a module may add its own, as SE does);
  `catalyst merge table` shows it, `catalyst merge report` compares it with past merges. Since 0.141.0 a push merges two
  people's changes to different parts of one entity, asks about a part both changed, and `catalyst criterion combined`
  finds work that is fine alone and wrong together. Since 0.142.0 an admin of the criterion turns the table on with
  `catalyst merge on` (`merge off` undoes it): a change to a part another role decides then becomes a **proposal**
  (`criterion push --propose`), which that role or an admin decides. A disputed part is still a case for a person
  ([30 §9.16](30-cli-catalyst.md)).
- **Ask a project questions** (0.143.0): `catalyst query <source>` finds the artifacts, rules or gates that meet
  conditions, and `catalyst gate --list` lists every gate and where it comes from. `catalyst list --filter` refuses a
  field that does not exist instead of finding nothing, and finds the items kept as table rows.
- **A module can add a command group** (0.143.0): `catalyst <group> …` runs a program the module ships, once somebody
  on this machine has trusted that exact file (`catalyst module trust`, [40 §2](40-modules.md)). The first to do so is
  the **security module** (0.1.1, released on 2026-12-31): `catalyst security …` has existing tools check the project,
  its pull requests and what it publishes ([40 §12](40-modules.md#12-module-security-sec)). On GitHub it checks each
  change, and everything every day, in every governed repository
  ([40 §12.6](40-modules.md#126-the-gate-on-github-step-by-step)).
- **Safer syncs** (0.144.0): a project with no module gets its governing documents updated too, an upgrade run by an
  agent is judged by what it left behind, and the four-eyes verification is waived when only the CLI and the version
  change ([20](20-deploy-kernel.md)). `catalyst identity start` opens Docker Desktop when it is not running.
- **Faster commands** (0.144.1, BUG-000119): a runtime keeps catalyst's code compiled, where every command compiled it
  again, so one that only reads takes about a third of the processor time; recording an edit makes 7 git calls instead
  of 13. To get this when upgrading from 0.144.0 or older, install the new version's runtime first
  ([20 §13](20-deploy-kernel.md)).
- **The stop hook in another project** (0.144.1, BUG-000118): a session that stops in a project it did not start in is
  no longer told to fix files another session wrote there.
- **`catalyst.toml` is written in sections** (`[project]`, `[catalyst]`, `[criterion]`…, 0.139.0 and 0.140.0). **Breaking
  in 0.141.0**: the flat layout is no longer read, and `catalyst migrate --apply` converts it.
- **Python 3.13 is the minimum** (0.140.0); `init` journals every file it installs (0.140.0).
- **`catalyst brief <file>`** (0.138.0) shows what went wrong in a file before, for whoever is about to change it.
  `catalyst hook edit` records which session wrote each file, so the Stop hook blocks a session on its own files only
  (run `catalyst agent install claude-code` again to wire it). Since 0.144.0 it also records what a session's shell
  commands write, and works for Copilot: run `catalyst agent install claude-code` or `copilot` again.
- **Logs and rotation** (0.136.0, 0.137.0): every `catalyst` run is logged under
  `$HOME/.catalyst/projects/<part>/logs/`; logs and journal shards rotate, daily by default, and `catalyst settings`
  changes that.
- **Syncing from the distribution** (0.135.2): `catalyst sync plan|apply --kernel X.Y.Z` and `--module <id>@X.Y.Z` fetch
  the releases themselves. `catalyst identity stop` and `catalyst agent status` (0.135.0, 0.135.1).
- SE 5.3.0 (2027-01-01) counts a `Disabled` test as closed, once it says why it is disabled.
- SE 5.0.0 to 5.2.1 nest a test under the functional requirement it verifies and bring SE's merge table; KBM 0.10.0
  and 0.11.0 add a knowledge base's search weights and title vectors, which catalyst-kb-engine 0.17.0 to 0.20.0 build and
  search. catalyst-mcp 0.7.0 and the engine need Python 3.13 and refuse a flat `catalyst.toml`.

What the 2026-12-10 edition had brought (kernel 0.123.0 to 0.133.0):

- **Hand-made source changes** (0.126.0): the commit hook writes catalyst's signals into each source commit's message
  as trailers (`Catalyst-Note`, `-Warning`, `-Break`) and needs no ID or `chore:` any more; `catalyst monitor
  --branch <b>` onboards those commits into the journal; `catalyst signal` settles what they carry; a rule grant
  (`/rule`) decides rules.
- **Single-user mode** (0.126.0): `init --mode` makes a criterion whose one person, the jōshi, is verified by the
  operating system, with no catalyst-users.
- **Repository providers and pull-request gates** (0.126.0 to 0.132.0): GitHub, GitLab and Forgejo behind one
  interface, `catalyst gate`, and `catalyst setup` (a local Forgejo in Docker on request). Since 0.132.0 `catalyst
  init` **proposes before it installs**: without `--yes` it prints the providers and the three gates and exits `3`.
- **Roles belong to their owner** (0.130.0): the kernel keeps six overarching roles, each module declares its own;
  `catalyst role document` prints what to provision.
- **Module guides** (0.129.0), **`catalyst identity start`** (0.127.0), `.criterion/` paths rewritten to the
  criterion's place by `catalyst migrate` (0.128.0), **seventeen more agents** wired by `catalyst agent install`
  (0.128.0), and workflow guards gaining `subsections_have` and a ` since <YYYY-MM-DD>` suffix (0.133.0).
- SE 3.7.0 to 4.2.0 follow these (one creating command per type, default pull-request gates, the
  `instruction-files` guide, its own six roles, tests per functional requirement); KBM 0.7.0 to 0.9.0 makes creating a
  knowledge base or a build the Knowledge Curator's. catalyst-users 0.12.0 adds `roles provision --exact` and
  `--criterion`; catalyst-mcp 0.5.0 passes `init --yes` and so needs kernel 0.132.0 or later.

Each chapter says where. A chapter states the date it describes.

Every chapter cites its sources as `cantica-tech/<repository>:<path>`, so a statement can be checked against the code.
Where a chapter says "not verified", the behaviour was read from the code but not run.

## Contents

1. [The fleet at a glance](#1-the-fleet-at-a-glance)
2. [How the parts depend on each other](#2-how-the-parts-depend-on-each-other)
3. [The deployment runbook, from a bare machine](#3-the-deployment-runbook-from-a-bare-machine)
4. [Releasing: the order of a fleet release](#4-releasing-the-order-of-a-fleet-release)
5. [How-to index](#5-how-to-index)
6. [The chapters](#6-the-chapters)

## 1. The fleet at a glance

| Repository | What it is | Language | Branches and tags | Governed by catalyst |
|---|---|---|---|---|
| `cantica-tech/catalyst` | The kernel: the `catalyst` CLI (`dist/catalyst.pyz`), the framework texts (`framework/kernel/`), the agent entries and plugin (`agents/`), the MCP server (`catalyst mcp`) | Python ≥ 3.13 | `development` → `main` → `release`; tags `X.Y.Z` (older ones `vX.Y.Z`) | yes, module SE |
| `cantica-tech/catalyst-software-engineering` | Process module **SE**: requirements, functional requirements, steps, bugs, features, tests, decisions, roadmap; its six roles and the `instruction-files` guide | Markdown + YAML (+ UI `.tsx`) | `development` → `main`; tags on `main` | yes, module SE |
| `cantica-tech/catalyst-knowledge-base` | Process module **KBM**: knowledge bases, sources, builds, classification; the Knowledge Curator role | Markdown + YAML | `development` → `main`; tags on `main` | yes, module SE |
| `cantica-tech/catalyst-security` | Process module **SEC**: has existing tools check code, secrets, dependencies, workflows, AI models and what is published; scan targets, findings, the Security Officer role | Python, Markdown + YAML | `development` → `main`; tags on `main` | yes, SE + SEC |
| `cantica-tech/catalyst-users` | CLI facade to an identity provider (Keycloak built in), the system account, roles and groups; the local Keycloak (`compose.yaml`); a server deploy kit (`deploy bundle`, 0.12.0) | Python | `development` → `main` → `release`; tags | yes, SE + KBM |
| `cantica-tech/catalyst-mcp` | MCP server over the catalyst CLI and catalyst-users; deny-by-default, one group per criterion | Python | `development` → `main`; tags | yes, SE |
| `cantica-tech/catalyst-kb-engine` | The knowledge-base build engine (Pydantic AI): reads sources, builds folders and vector builds (`kbm-build/1`), search, MCP search, site generation | Python | `development` → `main`; tags | yes, SE |
| `cantica-tech/catalyst-kb-container` | A bundle to build a knowledge base and vector database from several git repositories on Linux, embeddings and search through GitHub Copilot (no Ollama), on the host or in a container; it carries catalyst-kb-engine 0.16.3 offline, and catalyst kernel 0.122.0 with KBM 0.7.0 | Python, shell | `development` → `main`; no tags | yes, SE |
| `cantica-tech/catalyst-user-management` | Not published: the investigation into replacing Keycloak ([50 §13](50-identity-users-mcp.md)). No part of the fleet uses it yet | Python, Caddy | `development` → `main` → `release`; tags | yes, SE |
| `cantica-tech/catalyst-docs` | catalyst's documentation as a knowledge base: the guide, this manual, the public site on GitHub Pages and its vector database | Markdown, MkDocs | `development` → `main` | yes, KBM |
| `cantica-tech/catalyst-ui` | **Catalyst Studio**: VS Code extension, desktop app (Electron), the Studio SPA, the core runtime | TypeScript, Node ≥ 24 | `development` → `main` → `release`; tags `X.Y.Z` | yes, SE |
| `cantica-tech/standards` | Shared code standards and the shared lint workflow (pinned ruff, eslint) | — | tags | — |
| `cantica-tech/cantica-tech` | The distribution repository: released kernel zips and `catalyst.pyz` (`catalyst/kernel/v<ver>/`, up to v0.144.1), module zips (`catalyst/modules/`, the only place a module release lives since kernel 0.121.0; SE up to v5.3.0, KBM up to v0.11.0, SEC up to v0.1.1), VS Code `.vsix` (`catalyst/vsix/`, up to v0.98.4) | — | `main` | — |

Each governed project's **criterion** — its rules, artifacts and journal — lives outside the project, at
`$HOME/.catalyst/projects/<name>/criterion`, and is shared through its own private git repository, on the branch
`criterion`. The only file catalyst adds to a project is `catalyst.toml`, which names the criterion and never holds a
path.

The split between a project, its criterion in catalyst's home and the criterion's private repository looks like this:

```mermaid
flowchart LR
  subgraph Project["Project repository"]
    Toml["catalyst.toml<br/>(names the criterion, no path)"]
    Product["product files"]
  end
  subgraph Home["$HOME/.catalyst"]
    Crit["projects/name/criterion<br/>rules, artifacts, journal"]
  end
  Remote["private criterion repository<br/>branch criterion"]
  Toml -- "names" --> Crit
  Crit -- "shared through" --> Remote
```

## 2. How the parts depend on each other

The fleet's components and the way they call each other:

```mermaid
flowchart TB
  KC["Keycloak (realm catalyst)<br/>docker compose in catalyst-users"]

  subgraph Identity["Identity"]
    Users["catalyst-users CLI<br/>people, roles, groups, system account"]
  end

  subgraph Kernel["catalyst kernel"]
    CLI["catalyst.pyz<br/>identity core vendored from catalyst-users 0.12.0"]
  end

  MCPS["catalyst-mcp<br/>tools, gate by role and group"]

  subgraph Modules["Modules composed into each criterion"]
    SE["SE module 5.3.0"]
    KBM["KBM module 0.11.0"]
  end

  subgraph KBStack["Knowledge-base stack"]
    Engine["catalyst-kb-engine"]
    Container["catalyst-kb-container<br/>Copilot embeddings, Linux"]
    Ollama["Ollama<br/>nomic-embed-text"]
    Docs["catalyst-docs<br/>GitHub Pages"]
  end

  subgraph Clients["Clients"]
    Studio["Catalyst Studio<br/>VS Code, desktop"]
    Claude["Claude Code<br/>MCP server, Stop and SessionStart hooks"]
    Others["17 other agents<br/>catalyst agent install"]
  end

  KC -- "OIDC: every signature is a verified identity" --> Users
  KC -- "OIDC" --> CLI
  KC -- "OIDC" --> MCPS
  MCPS -- "CLI" --> CLI
  CLI --> SE
  CLI --> KBM
  KBM -- "KB-, KSOURCE-, KBUILD-" --> Engine
  Engine --> Ollama
  Engine -- "site, vectors" --> Docs
  CLI --> Studio
  CLI --> Claude
  CLI --> Others
  Container -- "bundles, offline" --> Engine
  Users -- "Users panel" --> Studio
```

Hard dependencies, in the order they bite:

1. **Every write needs a verified identity.** `catalyst init` and every command that journals refuse to run without
   either a logged-in person or the machine's system account, both verified against the identity provider. So
   Keycloak (or another provider) comes before any deployment. If it is down, writes fail; there is no offline
   signing. The one exception, since kernel 0.126.0, is a single-user criterion (`init --mode`), whose jōshi is
   verified by the operating system and needs no provider. See [50 §4](50-identity-users-mcp.md) and
   [10 §12](10-architecture-kernel.md).
2. **A module is required at install** (or `--no-module`, adding one later). SE 5.3.0 needs kernel ≥ 0.144.0, KBM
   0.11.0 needs ≥ 0.130.0 (`kernel_version` in each `module.yaml`); catalyst-mcp 0.7.0 needs kernel ≥ 0.132.0.
3. **The Studio needs a kernel** ≥ 0.54.0 (≥ 0.64.0 for the Studio views), the criterion readied with `catalyst open`,
   and catalyst-users ≥ 0.9.0 for the Users panel and the password login. Since 0.98.0 it no longer reads a flat
   `catalyst.toml`.
4. **catalyst-kb-engine needs** the catalyst CLI for anything it records, KBM in the knowledge base's criterion, and
   Ollama with `nomic-embed-text` for vector builds.
5. **The desktop app's release build** downloads `catalyst.pyz` from `cantica-tech/cantica-tech:catalyst/kernel/v<ver>/`,
   so that kernel must be published first.

The same five dependencies, with the minimum versions, as a graph (an arrow reads "is needed by"):

```mermaid
flowchart LR
  IdP["Identity provider<br/>(Keycloak)"] -- "1. every write<br/>(not single-user)" --> Writes["init and every journaling command"]
  K144["kernel ≥ 0.144.0"] -- "2." --> SEm["SE module 5.3.0"]
  K130["kernel ≥ 0.130.0"] -- "2." --> KBMm["KBM module 0.11.0"]
  K132["kernel ≥ 0.132.0"] -- "2." --> MCPm["catalyst-mcp 0.7.0"]
  K64["kernel ≥ 0.54.0<br/>(≥ 0.64.0 for the views)"] -- "3." --> Studio["Catalyst Studio"]
  Open["catalyst open"] -- "3." --> Studio
  U09["catalyst-users ≥ 0.9.0"] -- "3. Users panel, password login" --> Studio
  CLIdep["catalyst CLI"] -- "4." --> Engine["catalyst-kb-engine"]
  KBMm -- "4." --> Engine
  Oll["Ollama + nomic-embed-text"] -- "4. vector builds" --> Engine
  Pub["kernel published in cantica-tech/cantica-tech"] -- "5." --> Desktop["desktop app release build"]
```

## 3. The deployment runbook, from a bare machine

Each step says what it achieves. The detailed procedure, with what each command writes, how to verify it and how
it fails, is in the chapter named on the step.

The steps depend on each other as follows; an arrow means "must be done before":

```mermaid
flowchart TD
  S1["1. Tools"]
  S2["2. Identity provider"]
  S3["3. Kernel"]
  S4["4. Wire the agent"]
  S5["5. Modules"]
  S6["6. Put a project under catalyst"]
  S7["7. Share the criterion"]
  S8["8. Second module or second machine"]
  S9["9. Catalyst Studio"]
  S10["10. catalyst-mcp"]
  S11["11. Knowledge-base stack"]
  S12["12. Verify the whole"]
  S1 --> S2
  S1 --> S3
  S3 --> S4
  S1 --> S5
  S2 --> S6
  S3 --> S6
  S5 --> S6
  S6 --> S7
  S7 --> S8
  S6 --> S9
  S2 --> S9
  S2 --> S10
  S6 --> S10
  S6 --> S11
  S4 --> S12
  S8 --> S12
  S9 --> S12
  S10 --> S12
  S11 --> S12
```

### Step 1 — Tools (all chapters)

| Tool | Version | Why |
|---|---|---|
| git | any recent | criteria are git repositories; the journal pins blobs in git |
| Python | ≥ 3.13 (everything runs on 3.13; 3.15 is optional) | the kernel, catalyst-users, catalyst-mcp, catalyst-kb-engine |
| uv | recent | per-criterion runtimes (`<criterion>/.venv`), the Python projects |
| go-task (`task`) | 3.x | the repositories' `Taskfile.yml` |
| gh | logged in, `cantica-tech` access | private criterion repositories, pull requests, branch protection (since kernel 0.126.0 a GitLab criterion or product uses a token or `glab`, a Forgejo one a token, `FORGEJO_TOKEN` or `GITEA_TOKEN`) |
| Docker or Podman | with compose | the local Keycloak; the local Forgejo of `catalyst setup --repository local` (optional) |
| Node.js | ≥ 24 (`.nvmrc`, `engines`, CI) | catalyst-ui |
| VS Code | ≥ 1.85, `code` on PATH | the extension |
| Ollama | with `nomic-embed-text` | vector builds and search |
| Claude Code | `claude` on PATH | the reference agent catalyst wires itself into (or one of the seventeen others `catalyst agent install` knows) |
| An SSH key | registered on GitHub | cloning and pushing criteria |

Achieves: every later command can run. Verify with `git --version`, `python3 --version`, `uv --version`,
`task --version`, `gh auth status`, `docker compose version`, `node --version`, `ollama list`.

### Step 2 — The identity provider ([50 §7](50-identity-users-mcp.md))

1. Clone `cantica-tech/catalyst-users`; `docker compose up -d` starts Keycloak 26.4.0 on `127.0.0.1:8080` and imports
   the realm `catalyst` (clients, roles, groups) from `keycloak/`. Its data lands in `.keycloack/data` (sic). Since
   kernel 0.127.0, `catalyst identity start [--dir <checkout>]` runs the same, waits for the realm and logs each start
   in `$HOME/.catalyst/services/catalyst-users/logs/runs.log`; `catalyst identity stop` stops it (0.135.0).
2. Create the realm's first administrator (`keycloak/set_admin.py` on macOS, `kcadm.sh` elsewhere). Since
   catalyst-users 0.11.0 `set_admin.py` keeps the other members of `/catalyst-admins`; `--sole-admin` removes them.
3. `catalyst-users setup --criterion <project>` writes `$HOME/.catalyst/users/IAM/settings.json`, which defines the
   machine's **system account** — the identity unattended work signs as. Since 0.11.0, `setup` exits `1` when the
   provider is unreachable (the settings are still written, unchecked); run `setup --force` once it is up.
4. `catalyst-users login`, then `catalyst-users roles provision keycloak/catalyst-roles.json --login-client catalyst-cli
   --login-client catalyst-admin-cli` creates the roles that grant catalyst commands. Once a criterion exists, its
   roles come from `catalyst role document > roles.json` (kernel 0.130.0: the kernel's six roles, then each module's
   own), provisioned with `catalyst-users roles provision roles.json`; catalyst-users 0.12.0 adds `--exact` (owned
   roles taken back to exactly the document's grants) and `--criterion <name>` (the criterion's role groups).

A single person on one machine can skip this step: `catalyst init --mode jōshi` (or `duke`, `duchess`) makes a
single-user criterion, verified by the operating system, with no catalyst-users (kernel 0.126.0,
[30 §6.6](30-cli-catalyst.md)).

The four sub-steps, between the operator, catalyst-users and Keycloak:

```mermaid
sequenceDiagram
  actor Op as Operator
  participant Docker as docker compose
  participant KC as Keycloak 26.4.0
  participant CU as catalyst-users
  Op->>Docker: docker compose up -d
  Docker->>KC: start on 127.0.0.1:8080, import realm catalyst from keycloak/
  Op->>KC: create the realm's first administrator (set_admin.py or kcadm.sh)
  Op->>CU: setup --criterion project
  CU->>CU: write $HOME/.catalyst/users/IAM/settings.json (system account)
  Op->>CU: login
  CU->>KC: device flow
  Op->>CU: roles provision keycloak/catalyst-roles.json
  CU->>KC: create the roles that grant catalyst commands
  Op->>CU: whoami
  CU-->>Op: names you
```

Achieves: catalyst can verify who signs. Verify: `curl -s http://localhost:8080/realms/catalyst/.well-known/openid-configuration`
answers; `catalyst-users whoami` names you. The dev realm keeps a login 12 hours idle and 7 days at most
(`keycloak/realm-catalyst.json`); since kernel 0.120.0 that one login also serves `catalyst` when both name the same
provider, and `localhost`, `127.0.0.1` and `::1` name one provider.

### Step 3 — The kernel ([20 §3–§5](20-deploy-kernel.md))

Either take a release from `cantica-tech/cantica-tech` (`catalyst/kernel/v0.144.1/`: `kernel-v0.144.1.zip` and
`catalyst.pyz`), or clone `cantica-tech/catalyst` at the tag and `task build:cli` to make `dist/catalyst.pyz`.
The first `init` (or `catalyst runtime install`) creates the launcher `$HOME/.catalyst/bin/catalyst`, which runs each
project's own criterion runtime; put `$HOME/.catalyst/bin` on PATH. Since 0.120.0 every `catalyst.pyz` carries its
`framework/kernel`, so `init` also runs from the installed launcher with no checkout and no `--kernel`, and
`catalyst runtime prune` removes the runtimes no criterion uses.

The two ways to obtain the kernel converge on the same launcher:

```mermaid
flowchart LR
  Rel["release from cantica-tech/cantica-tech<br/>catalyst/kernel/v0.144.1/"] --> Pyz["catalyst.pyz"]
  Src["clone cantica-tech/catalyst at the tag"] -- "task build:cli" --> Dist["dist/catalyst.pyz"]
  Pyz --> First["first init or catalyst runtime install"]
  Dist --> First
  First --> Launcher["launcher $HOME/.catalyst/bin/catalyst"]
  Launcher -- "runs" --> Venv["each project's criterion runtime"]
```

Achieves: one `catalyst` command that always runs the kernel version each project is deployed at.

### Step 4 — Wire the agent, once per machine ([30 §4](30-cli-catalyst.md))

`catalyst agent install claude-code` registers, at user level, the `catalyst mcp` server (the §4 commands as prompts
`/catalyst:<name>`, and the `catalyst` and `command` tools), the Stop hook (`catalyst hook stop`) and the silent
session-start hook (`catalyst hook start --quiet`). Nothing goes into any project. Verify: `claude mcp list` shows
`catalyst`. The same command wires seventeen other agents (`copilot`, `vscode`, `cursor`, `codex`, `gemini`, and since
kernel 0.128.0 `vibe`, `qwen`, `junie`, `grok`, `devin`, `kimi` with hooks, `kiro`, `antigravity`, `amp`, `cline`,
`augment`, `zed` with the MCP server only); `catalyst agent uninstall <agent>` leaves the machine as it was (0.129.0).

What the one command registers, all at user level:

```mermaid
flowchart LR
  Cmd["catalyst agent install claude-code"] --> MCP["catalyst mcp server<br/>prompts /catalyst:name, tools catalyst and command"]
  Cmd --> Stop["Stop hook<br/>catalyst hook stop"]
  Cmd --> Start["SessionStart hook<br/>catalyst hook start --quiet"]
  Cmd -. "nothing" .-> Proj["any project"]
```

### Step 5 — Modules ([40 §5](40-modules.md))

Get SE (5.3.0, kernel ≥ 0.144.0) and, if wanted, KBM (0.11.0, kernel ≥ 0.130.0): a sibling checkout named
`catalyst-<id>` at its tag, a release zip from `cantica-tech/cantica-tech:catalyst/modules/`, or a git URL with `@tag`.
Each module brings its own roles (provision them as in step 2); SE also brings its merge table and the
`instruction-files` guide.

### Step 6 — Put a project under catalyst ([20 §7–§9](20-deploy-kernel.md), [30 §3](30-cli-catalyst.md))

From the project's root, logged in (`catalyst identity login`, or `catalyst identity login --password` without a
browser) or with the system account available (`--kernel` may be left out since 0.120.0: the launcher's bundled kernel
is used):

```sh
catalyst init --kernel <kernel zip or framework/kernel> --name <name> --module software-engineering \
  --git-username <u> --rule-doc <file>:<prefix> --agent claude-code
```

Since kernel 0.132.0 `init` first prints its **proposal** — the project, the module, the installer, the repository
providers of the product and of the criterion, and the three pull-request gates (criterion changes through pull
requests, moves proposed by merged pull requests, merge checks), each with where its value came from — and exits `3`.
Show it to the owner and re-run with `--yes` once they agree. `--provider`/`--criterion-provider` (`github`, `gitlab`,
`forgejo`, `git`, with `--provider-api`/`--criterion-provider-api` for a self-hosted server) and
`--gate-criterion-prs|--gate-merge-moves|--gate-merge-checks off` change the proposal; the default provider is
`origin`'s public host, else the machine's choice from `catalyst setup --repository hosted|local|git`, else plain
git. A script or CI that runs `init` adds `--yes`.

Achieves: the criterion at `$HOME/.catalyst/projects/<name>/criterion` with the composed documents
(`CODE-OF-CONDUCT.md`, `rules/Rules-of-Rules.md`, `ACCESS-CONTROL.md`, `Taskfile.common.yml`), the modules' guides
(`guides/`), the deployment ledger, the journal, its `.venv`, and `catalyst.toml` in the project (with the providers
it settled on). Then the judgment steps of `BOOTSTRAP.md` §2: domains and
rules, roles, the README, first artifacts, `catalyst check`. Commit `catalyst.toml` only on the owner's yes.

The install runs between the operator, the CLI and the identity provider; the project gains one file:

```mermaid
sequenceDiagram
  actor Op as Operator
  participant CLI as catalyst init
  participant IdP as Identity provider
  participant Crit as criterion in $HOME/.catalyst
  participant Proj as project root
  Op->>CLI: init --kernel --name --module --rule-doc --agent
  CLI-->>Op: the proposal (providers, gates), exit 3
  Op->>CLI: the same command with --yes, on the owner's agreement
  CLI->>IdP: verify the logged-in person or the system account
  IdP-->>CLI: verified identity
  CLI->>Crit: composed documents, ledger, journal, .venv
  CLI->>Proj: catalyst.toml (uncommitted)
  CLI-->>Op: next steps
  Op->>Op: judgment steps of BOOTSTRAP.md §2, catalyst check
  Op->>Proj: commit catalyst.toml on the owner's yes
```

### Step 7 — Share the criterion ([20 §10](20-deploy-kernel.md))

Create an empty **private** repository (by convention `<project>-criterion`), then
`catalyst share create <url> --protect`: it prints its plan and exits **3** (asking); re-run with `--yes` once the owner
agrees. Since 0.120.0 the entries it writes are signed by the verified identity, and `criterion protect` and
`hook install` ask the same way. It pushes the branch `criterion`, protects it where the plan allows, and stages
the URL and the branch (`url` and `branch` of `[criterion]`) in `catalyst.toml` — commit that too. Once several people
in different roles work on the criterion, an admin can turn its merge table on with `catalyst merge on`
([30 §9.16](30-cli-catalyst.md)).

On the product side, since kernel 0.126.0: `catalyst hook install --yes` installs the commit hook that writes
catalyst's signals into each source commit; a CI job running `catalyst gate "$BASE_SHA..$HEAD_SHA"` plus `catalyst gate
--protect --yes` make the `catalyst-gate` check required on the main branch (an up-to-date branch is required only
with `--up-to-date`, since 0.131.0); and a Criterion Admin, an Admin or the jōshi runs `catalyst monitor --branch <b>`
to onboard hand-made commits ([30 §5.9–§5.10](30-cli-catalyst.md)).

The exit-3 assent gate decides whether anything leaves the machine:

```mermaid
flowchart TD
  A["catalyst share create url --protect"] --> B["prints the plan, exits 3"]
  B --> C{"Does the owner agree?"}
  C -- "no" --> D["stop: nothing pushed"]
  C -- "yes" --> E["re-run with --yes"]
  E --> F["push branch criterion, protect it"]
  F --> G["stage the criterion URL and branch in catalyst.toml"]
  G --> H["commit catalyst.toml on the owner's yes"]
```

### Step 8 — A second module, or a second machine ([40 §5](40-modules.md), [20 §11](20-deploy-kernel.md))

- A second module: `catalyst module install <src> --kernel <deployed kernel>`, then `module verify`, `catalyst check`.
- A second machine: clone the project, `catalyst open` (clones the criterion into the home, fetches journal pins, fills
  the runtime), `catalyst identity login`.

Joining from a second machine:

```mermaid
sequenceDiagram
  actor Dev as Engineer on machine 2
  participant Prod as product repository
  participant CLI as catalyst open
  participant Rem as criterion repository
  participant IdP as Identity provider
  Dev->>Prod: git clone
  Dev->>CLI: catalyst open
  CLI->>Rem: clone the criterion into $HOME/.catalyst/projects/name/criterion
  CLI->>Prod: fetch the journal pins
  CLI->>CLI: fill the criterion runtime
  CLI-->>Dev: ready, or a to-do list
  Dev->>IdP: catalyst identity login
```

### Step 9 — Catalyst Studio ([70 §6](70-catalyst-ui.md))

Install the `.vsix` from `cantica-tech/cantica-tech:catalyst/vsix/` or the Marketplace, or build it:
`npm ci`, `npm run typecheck`, `npm run build -w catalyst-studio`, `task build:vscode-extension`,
`task install:vscode-extension`. Set `catalyst.iam.command` to the catalyst-users command for the Users panel. Every
release (0.98.4 today) is in the distribution repository. The Marketplace is published only when the owner asks
(`task publish:vscode-extension:release`), signing in with Microsoft Entra ID since Azure DevOps retired the
Marketplace's personal access tokens on 2026-12-01; it serves 0.98.4 (published and checked on 2027-01-01).

The three ways to get the extension:

```mermaid
flowchart LR
  Dist["cantica-tech/cantica-tech<br/>catalyst/vsix/"] --> Ext["VS Code extension installed"]
  Mkt["Marketplace"] --> Ext
  Build["npm ci, npm run typecheck,<br/>npm run build -w catalyst-studio,<br/>task build:vscode-extension"] -- "task install:vscode-extension" --> Ext
  Ext -- "catalyst.iam.command" --> Panel["Users panel via catalyst-users"]
```

### Step 10 — catalyst-mcp ([50 §8](50-identity-users-mcp.md))

`uv sync` in `cantica-tech/catalyst-mcp`, `catalyst-users login`, then register it in the MCP client
(`claude mcp add-json -s user …` with `CATALYST_MCP_CATALYST_ROOT`). Writes are allowed only over stdio and only to
callers whose roles and criterion groups grant them. Since 0.5.0 its `create_criterion` runs `catalyst init
--yes`, so it needs kernel 0.132.0 or later; 0.7.0 needs Python 3.13 and refuses a flat `catalyst.toml`.

catalyst-mcp's decision on each call:

```mermaid
flowchart TD
  Call["tool call"] --> T{"transport"}
  T -- "HTTP" --> RO["read only"]
  T -- "stdio" --> W{"write?"}
  W -- "no" --> Run["run"]
  W -- "yes" --> G{"caller's roles and criterion groups grant it?"}
  G -- "yes" --> Run
  G -- "no" --> Ref["refused (deny by default)"]
```

### Step 11 — The knowledge-base stack ([60 §7](60-knowledge-base-stack.md))

`ollama pull nomic-embed-text`; install the engine from its tag
(`uv tool install "catalyst-kb-engine[vectors,openai,search,mcp,serve] @ git+https://github.com/cantica-tech/catalyst-kb-engine@0.20.0"`
— it is not on PyPI); onboard a knowledge base with KBM's `/kb-setup`; `read-sources`, `build-folders`,
`build-vectors`, `search`. For catalyst-docs: Pages deploys from GitHub Actions on each push to `main` and daily; then
`catalyst-kb-engine record-site https://cantica-tech.github.io/catalyst-docs/` records what it serves (its Pages
workflow pins the engine at 0.20.0 since 2026-12-30). On Linux with GitHub Copilot and no Ollama,
`cantica-tech/catalyst-kb-container` bundles the engine 0.16.3 offline instead.

The knowledge-base pipeline, from onboarding to the published site:

```mermaid
flowchart LR
  Pull["ollama pull nomic-embed-text"] --> Inst["uv tool install catalyst-kb-engine@0.20.0"]
  Inst --> Setup["KBM /kb-setup"]
  Setup --> Read["read-sources"]
  Read --> Folders["build-folders"]
  Folders --> Vectors["build-vectors"]
  Vectors --> Search["search"]
  subgraph DocsSite["catalyst-docs"]
    Push["push to main, or daily"] --> Pages["GitHub Actions deploys Pages"]
    Pages --> Record["record-site records what it serves"]
  end
```

### Step 12 — Verify the whole

In every project: `catalyst where`, `catalyst open`, `catalyst check`, `catalyst journal verify`,
`catalyst unrecorded`, `catalyst module verify`, and where gates are on, `catalyst gate --rules` and `catalyst signal
list`. Outside a project the commands that need a deployment exit **4**
since 0.121.0 (`check` and the hooks still exit `0`); `2` is a usage error only. In the Studio: the Instances view lists each project. For the
knowledge base: `catalyst-kb-engine search --build <dir> "<question>"` answers with cited passages.

## 4. Releasing: the order of a fleet release

The kernel and Catalyst Studio use three branches; work lands on `development`, each version is integrated into
`main` by a pull request, then into `release`, where the tag is made:

```mermaid
gitGraph
  commit id: "main"
  branch release
  commit id: "previous release merge" tag: "previous X.Y.Z"
  checkout main
  branch development
  commit id: "work 1"
  commit id: "work 2"
  commit id: "bump version.txt"
  checkout main
  merge development id: "PR development to main"
  checkout release
  merge main id: "PR main to release" tag: "X.Y.Z"
  checkout development
  commit id: "next work"
```

The modules have no `release` branch: they tag on `main`, integrated from `development` (KBM too, since
2026-11-01):

```mermaid
gitGraph
  commit id: "base"
  branch development
  checkout development
  commit id: "module work"
  checkout main
  merge development id: "PR development to main" tag: "module X.Y.Z"
```

1. **Kernel**: PR `development` → `main`, then `main` → `release`; tag `X.Y.Z` on `release`; publish from a worktree at
   the tag (the publish script refuses any other checkout) to `cantica-tech/cantica-tech:catalyst/kernel/v<ver>/`.
   Before pushing: ruff check and format `--check`, repo-wide, `--no-cache`, at CI's pinned version; the kernel purity
   scan (`scripts/check_kernel_purity.py`), which also reads `CHANGELOG.md` — name no module and no product there.
   `task release` first runs `task check:journaled` (`gen_docs.py --check`, `catalyst unrecorded --strict`) and
   refuses a release with an unjournaled commit (kernel 0.122.0); CI's `journal` and `catalyst-gate` jobs need the
   `CRITERION_DEPLOY_KEY` secret. A new or changed CLI command is named in catalyst-docs' cheat sheet
   ([31](31-cli-cheat-sheet.md)) in the same change (`scripts/check_cheat_sheet.py`).
2. **Modules**: tag on `main`; the kernel's `scripts/package_release.py --publish-dir <cantica-tech checkout> --push`
   (`--module <id>`, `--no-kernel` for a module alone) packages a module only from a checkout at its version's tag
   (else `--unreleased`) and writes only into the distribution repository: no zip is committed to a module
   repository since kernel 0.121.0 (SE 3.5.0 and KBM removed theirs). A release manifest's `entry` names the module's
   UI bundle only when the release ships one.
3. **Deployments**: in each governed project, `catalyst sync plan`, `catalyst sync apply --kernel <new zip or X.Y.Z>`,
   `catalyst migrate`, then `catalyst check`, `journal verify`; share through a PR on the criterion. On a shared
   criterion the kernel goes in before a module that needs it.
4. **Catalyst Studio**: pair it with a released kernel (set `packages/catalyst-host-electron/catalyst-version.txt`,
   sync `packages/catalyst-core/spec` with `npm run spec:sync -w catalyst-core -- <catalyst checkout> <tag>`, raise
   `VERIFIED_KERNEL_VERSION` in `packages/catalyst-core/src/kernel-version.ts`; tests fail while they disagree), a
   **clean** build (remove `dist/` and `*.tsbuildinfo` — local checks can pass on stale build info), PRs to `main` and `release`, a GitHub release tagged
   `X.Y.Z` (the Desktop workflow attaches the installers), `task release:vsix:publish PUBLISH_DIR=<cantica-tech
   checkout>`; the Marketplace only when the owner asks. `task release:checklist` prints these steps in order.
5. **catalyst-docs**: bump the engine pin in `.github/workflows/pages.yml` when the engine changes; `record-site` after
   each deployment.

The release order as a flow, with the checks that gate each stage:

```mermaid
flowchart TD
  subgraph K["1. Kernel"]
    KChecks["ruff check and format --check, repo-wide, --no-cache<br/>check_kernel_purity.py (reads CHANGELOG.md)<br/>check:journaled (unrecorded --strict)"]
    KPR["PR development to main, then main to release"]
    KTag["tag X.Y.Z on release"]
    KPub["publish from a worktree at the tag<br/>to cantica-tech/cantica-tech:catalyst/kernel/vVER/"]
    KChecks --> KPR --> KTag --> KPub
  end
  subgraph M["2. Modules"]
    MTag["tag on main, check out the tag"]
    MPkg["package_release.py --publish-dir --push<br/>from the tag, to the distribution repository only"]
    MTag --> MPkg
  end
  subgraph D["3. Deployments"]
    DSync["sync plan, sync apply --kernel new zip or X.Y.Z, migrate"]
    DCheck["check, journal verify"]
    DPR["PR on the criterion<br/>kernel before a module that needs it"]
    DSync --> DCheck --> DPR
  end
  subgraph S["4. Catalyst Studio"]
    SSpec["pair the kernel: catalyst-version.txt,<br/>spec:sync, VERIFIED_KERNEL_VERSION"]
    SClean["clean build: remove dist/ and *.tsbuildinfo"]
    SPR["PRs to main and release"]
    SRel["GitHub release X.Y.Z<br/>Desktop workflow attaches installers"]
    SVsix["task release:vsix:publish<br/>(task release:checklist lists the steps)"]
    SSpec --> SClean --> SPR --> SRel --> SVsix
  end
  subgraph C["5. catalyst-docs"]
    CPin["bump the engine pin in pages.yml if the engine changed"]
    CRec["record-site after each deployment"]
    CPin --> CRec
  end
  K --> M --> D --> S --> C
  KPub -. "desktop build downloads catalyst.pyz" .-> SRel
```

## 5. How-to index

| I want to… | Where |
|---|---|
| Put an existing project under catalyst | [20 §7](20-deploy-kernel.md) |
| Join a criterion on another machine | [20 §11](20-deploy-kernel.md) |
| Upgrade a deployment to a new kernel or module | [20](20-deploy-kernel.md), [40 §6](40-modules.md) |
| Adopt changes made outside catalyst | [30 §7](30-cli-catalyst.md) (`journal adopt`) |
| Understand why a command exited 2, 3 or 4 | [30 §2.3](30-cli-catalyst.md) |
| Remove runtimes no criterion uses | [30 §3.4](30-cli-catalyst.md) (`runtime prune`) |
| Log in without a browser | [50 §4.4](50-identity-users-mcp.md) (`identity login --password`) |
| Start catalyst-users from catalyst | [30 §6.4](30-cli-catalyst.md) (`identity start`) |
| Run catalyst alone, with no identity provider | [30 §6.6](30-cli-catalyst.md) (single-user, `init --mode`) |
| Choose the repository provider and the pull-request gates | [30 §3.1](30-cli-catalyst.md), [30 §3.8](30-cli-catalyst.md) (`init --provider`, `--gate-*`, `catalyst setup`) |
| Gate the product's pull requests | [30 §5.9](30-cli-catalyst.md) (`catalyst gate`, `--protect`) |
| Onboard commits made by hand, settle their warnings and breaks | [30 §5.10](30-cli-catalyst.md) (`monitor`, `signal`) |
| Have each change checked for secrets, vulnerabilities and refused AI models on GitHub | [40 §12.6](40-modules.md#126-the-gate-on-github-step-by-step) (`catalyst security gate`) |
| Decide on a security finding | [40 §12.5](40-modules.md#125-commands) (`catalyst security triage`) |
| Provision the roles of the kernel and the modules | [50](50-identity-users-mcp.md) (`catalyst role document`, `roles provision`) |
| See which role writes and decides each part, and turn that on | [30 §9.16](30-cli-catalyst.md) (`merge table`, `merge on`) |
| Propose a change to a part another role decides | [30 §10.4](30-cli-catalyst.md) (`criterion push --propose`, `share push --propose`) |
| Convert a flat `catalyst.toml` | [30 §3.6](30-cli-catalyst.md) (`migrate --apply`) |
| Look up a command by need or by role | [31](31-cli-cheat-sheet.md) |
| Run a feature end to end (FEAT → REQ → FR → STEP → TEST → close) | [40 §3.12](40-modules.md#312-worked-example-a-feature-feat--req--fr--step--test--close) |
| Add a person, grant a role on a criterion | [50 §10](50-identity-users-mcp.md) |
| Recover when Keycloak is down | [50 §11](50-identity-users-mcp.md) |
| Back up and restore Keycloak | [50 §9](50-identity-users-mcp.md) |
| Build a knowledge base from GitHub repositories | [60 §8](60-knowledge-base-stack.md) |
| Query a vector build | [60 §8](60-knowledge-base-stack.md) |
| Build and install the VS Code extension | [70 §6](70-catalyst-ui.md) |
| Release the Studio | [70 §7](70-catalyst-ui.md) |
| Know what will surprise me | [80](80-oddities.md) |

## 6. The chapters

| Chapter | Contents |
|---|---|
| [10 — Kernel architecture](10-architecture-kernel.md) | Concepts, laws and their enforcement, package map, on-disk layouts, identity and single-user mode, journal and commit signals, ledgers, sharing and pull-request gates, runtimes, agents, composition, migrations, release pipeline |
| [20 — Deploying the kernel](20-deploy-kernel.md) | Every step from a bare machine to a shared, verified deployment; second machine; upgrades; rollback |
| [30 — The `catalyst` CLI](30-cli-catalyst.md) | Every command, subcommand and option; exit codes; files touched; the §4 slash commands; the repository's own tooling |
| [31 — The CLI cheat sheet](31-cli-cheat-sheet.md) | Every command by need, by domain and by role |
| [40 — Modules](40-modules.md) | The module contract; SE and KBM in full; install, upgrade, release |
| [50 — Identity and catalyst-mcp](50-identity-users-mcp.md) | catalyst-users, Keycloak, signing, catalyst-mcp |
| [60 — The knowledge-base stack](60-knowledge-base-stack.md) | catalyst-kb-engine, catalyst-docs |
| [65 — Generating KB vectors](65-kb-vector-generation.md) | Every library, tool and service a vector build uses |
| [70 — Catalyst Studio](70-catalyst-ui.md) | catalyst-ui's packages, tasks, build, release |
| [80 — Oddities](80-oddities.md) | Every sharp edge, by component |
| [90 — Next steps](90-next-steps.md) | The forward plan, by component |
