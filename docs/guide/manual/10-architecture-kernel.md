---
title: "10 — catalyst kernel: architecture"
classification: Public
---

Hand-off reference for the catalyst kernel (GitHub `cantica-tech/catalyst`, kernel **0.144.1**, on-disk format **1.0-rc**), its CLI, its on-disk formats, and how it is built, released and distributed. Its companion, `20-deploy-kernel.md`, gives the install and operate procedure.

Sources are cited as `cantica-tech/<repo>:<path>`. Where this document says "observed", the fact comes from a throwaway install made for this documentation (release kernel 0.119.2 + `software-engineering` 3.4.1, taken from the distribution repository, with a sandboxed `HOME`). The 2026-11-01 refresh added what kernels 0.120.0 and 0.121.0 changed. The 2026-12-10 refresh adds what kernels 0.122.0 to 0.133.0 changed, read from `cantica-tech/catalyst:CHANGELOG.md`, `framework/kernel/` (`CLI.md`, `FORMAT.md`, `INVARIANTS.md`, `MODULE-SPECIFICATION.md`) and `scripts/catalyst/`, plus the CLI's `--help` run from source at 0.133.0 with a throwaway `HOME`; no install was re-observed. The 2026-12-30 refresh adds what kernels 0.134.0 to 0.142.0 changed, from the same sources, and the 2026-12-31 one what 0.143.0 changed. Paths in catalyst's home are written as `$HOME/.catalyst/...` (or `$CATALYST_HOME/...`).

---

## Table of contents

1. [What catalyst is, in one page](#1-what-catalyst-is-in-one-page)
2. [Glossary of the core concepts](#2-glossary-of-the-core-concepts)
3. [The ten laws and the invariants: how each is enforced](#3-the-ten-laws-and-the-invariants-how-each-is-enforced)
4. [Repositories of the kernel side of the fleet](#4-repositories-of-the-kernel-side-of-the-fleet)
5. [The source repository layout (`cantica-tech/catalyst`)](#5-the-source-repository-layout-cantica-techcatalyst)
6. [The Python package: module map](#6-the-python-package-module-map)
7. [On-disk layout: project, catalyst home, criterion](#7-on-disk-layout-project-catalyst-home-criterion)
8. [`catalyst.toml`, the project file](#8-catalysttoml-the-project-file)
9. [Kernel, modules and composition](#9-kernel-modules-and-composition)
10. [Rules, rule documents, prefixes, domains](#10-rules-rule-documents-prefixes-domains)
11. [Artifacts, entity types (ETDs) and IDs](#11-artifacts-entity-types-etds-and-ids)
12. [Identity and signing (catalyst-users, Keycloak)](#12-identity-and-signing-catalyst-users-keycloak)
13. [The journal: shards, entries, pins, verify, adopt, redact](#13-the-journal-shards-entries-pins-verify-adopt-redact)
14. [The signers ledger and the deployment ledger](#14-the-signers-ledger-and-the-deployment-ledger)
15. [Sharing: drivers, the criterion repository, branch, CI gate, `repoed`](#15-sharing-drivers-the-criterion-repository-branch-ci-gate-repoed)
16. [Runtimes, the launcher and the per-criterion `.venv`](#16-runtimes-the-launcher-and-the-per-criterion-venv)
17. [Agents: hooks (start/stop, ADR-002), the MCP server, adapters](#17-agents-hooks-startstop-adr-002-the-mcp-server-adapters)
18. [Composed documents: CODE-OF-CONDUCT.md, Rules-of-Rules.md, Taskfile.common.yml](#18-composed-documents)
19. [Projects vs workspaces](#19-projects-vs-workspaces)
20. [Format versions, migrations, sync](#20-format-versions-migrations-sync)
21. [Data flows (diagrams)](#21-data-flows-diagrams)
22. [Build, release and distribution pipeline](#22-build-release-and-distribution-pipeline)
23. [CI workflows](#23-ci-workflows)
24. [Known inconsistencies in the sources](#24-known-inconsistencies-in-the-sources)

---

## 1. What catalyst is, in one page

catalyst is a **persistent, verifiable project memory** for codebases developed with AI coding agents (`cantica-tech/catalyst:README.md`). For each governed project it keeps:

- **documented rules**, grouped in **domains**;
- **artifacts** (the units of work: requirements, bugs, steps…, as defined by a *process module*) that trace down to rules;
- an **append-only journal** that records every change: who made it, why, which rules it serves, and the git blob hash of each file before and after.

The record lives in a **criterion**. A criterion is a git repository kept in catalyst's home (`$HOME/.catalyst/projects/<name>/criterion`), never inside the project. The only thing the project carries is `catalyst.toml`, which names the criterion and pins versions.

A stdlib-only Python CLI (`catalyst`, shipped as a single-file zipapp `catalyst.pyz`) does every mechanical step: allocating IDs, signing, writing the journal, regenerating indexes, checking the chain, sharing, and syncing versions. The agent keeps the judgment: which rule, what intent, whether two rules conflict. Claude Code is the reference agent; `catalyst agent install` wires seventeen others as well (§17).

The **kernel** is process-agnostic. A **process module** (a separate repository, e.g. `cantica-tech/catalyst-software-engineering`) supplies the entity types, commands, guides and its own roles. People and their rights live in **catalyst-users** (`cantica-tech/catalyst-users`), a facade to an identity provider (Keycloak built in). The criterion stores no user registry; the one exception, since 0.126.0, is a **single-user** criterion, whose one person (the jōshi) is bound to a local account and machine with no catalyst-users at all (§12).

How the kernel, a process module, catalyst-users and the agent share the work:

```mermaid
flowchart LR
  Agent["AI coding agent<br/>keeps the judgment"] -- "runs" --> CLI["catalyst CLI<br/>catalyst.pyz, every mechanical step"]
  Proj["project<br/>catalyst.toml"] -- "names" --> Crit["criterion<br/>$HOME/.catalyst/projects/name/criterion"]
  CLI -- "writes rules, artifacts, journal" --> Crit
  Mod["process module<br/>entity types and commands"] -- "seeded into" --> Crit
  CLI -- "verifies who signs" --> Users["catalyst-users<br/>identity provider facade"]
  Users --> KC["Keycloak (built in)"]
```

The core chain (`cantica-tech/catalyst:README.md`):

```mermaid
flowchart TB
  Art["Dev artifacts<br/>PREFIX-NNNNNN-userid<br/>a module's types, rule-linked work"]
  Rule["Rules<br/>prefix-DOMAIN-NNNNNN-userid<br/>documented behaviour, in rule documents"]
  Dom["Domains<br/>prefix-DOMAIN-summary.md<br/>group rules"]
  Meta["Rules of rules<br/>rr-META-NNNNNN-userid<br/>meta-rules governing all of the above"]
  Art -- "Targets / grounding" --> Rule
  Rule --> Dom
  Meta -.-> Art
  Meta -.-> Rule
  Meta -.-> Dom
```

At commit granularity, every product commit cites an artifact or rule ID that resolves in the deployment, or its subject starts with `chore:` (INV-5), or, since 0.126.0, it carries the commit hook's commit-note (`Catalyst-Note:`), which traces a hand-made commit until the source's monitor onboards it (§17, law L2).

---

## 2. Glossary of the core concepts

| Term | Meaning | Where specified |
|---|---|---|
| **project** | A product repository (or subfolder) governed by catalyst: the directory holding `catalyst.toml` (the *project root*). | `framework/kernel/FORMAT.md` §1 |
| **criterion** (or working copy) | The project's governance record: its own git repository at `$CATALYST_HOME/projects/<project_name>/criterion`. In the journal and in documents, `.criterion/<path>` names a criterion file; this is a namespace, not a directory in the project. | `FORMAT.md` §2, INV-6 |
| **catalyst home** | `$CATALYST_HOME`, default `$HOME/.catalyst`. Holds criteria, runtimes, the launcher, identity tokens, the machine id and catalyst-users' settings. | `scripts/project_file.py` `home()` |
| **kernel** | `framework/kernel/` plus the CLI. Versioned by the root `version.txt` (0.144.1). It never names a module (INV-30). | INV-3, INV-30 |
| **process module** | A repository `catalyst-<id>` that ships entity types (ETDs), templates, definitions, meta-rules, commands, invariants and migrations. It is seeded into `criterion/modules/<id>/`. | `framework/kernel/MODULE-SPECIFICATION.md` |
| **ETD** | Entity Type Definition: a YAML file declaring a type's prefix, folder, fields, grounding and workflow. | `MODULE-SPECIFICATION.md` §4 |
| **rule document / prefix** | A Markdown file under `rules/` holding rules; each has a short lowercase ID prefix (e.g. `br`, `env`, `fw`). | `FORMAT.md` §5 |
| **domain** | A group of rules (`rules/domains/<prefix>-<DOMAIN>-<summary>.md`), registered in `rules/domains/domains.md`. It must exist before its rules. | `FORMAT.md` §5.4 |
| **userid** | 8 characters `[A-Za-z0-9]` with at least one uppercase letter, drawn at an identity's first signature. It ends every ID that identity creates. | INV-26 |
| **journal** | Append-only JSONL, sharded `development/journal/<actor>@<machine>/<period>.jsonl` (a day by default since 0.136.0, a month before; closed shards are zipped, `<shard>.jsonl.zip`). | INV-17, `FORMAT.md` §7 |
| **signers ledger** | `IAM/signers.jsonl`, one line per identity that ever signed (issuer+subject → userid). | `FORMAT.md` §6 |
| **deployment ledger** | `.ledger/<task>.todo.md`, the agent's install/analysis checklist (anti-drift). It is not part of the format. | `BOOTSTRAP.md` §3 |
| **repoed** | `catalyst.toml` flag, `true` once the criterion is published to a criterion repository. | INV-18 |
| **shared branch** | The criterion repository's integration branch, `criterion_branch`, default `criterion`. | `CLI.md` `catalyst criterion` |
| **tier** | The ceremony level of a change: `chore` (no artifact, `chore:` commit prefix), `fix`, `feature`. A module may redefine them. | rr-META-006, `scripts/catalyst/tiers.py` |
| **RECON-** | Kernel entity: a reconciliation case for a conflict or proposal, decided by a human. | INV-21 |
| **WORKFLOW-** | Kernel entity: a process definition. It can govern a type's state moves. | INV-24 |
| **ANALYSIS-** | Kernel entity: a four-eyes analysis run of existing code. | `ANALYSIS-PLAYBOOK.md` |
| **landing policy** | `IAM/landing.json`: how accepted changes reach the criterion repository (grouping, review, merge); since 0.132.0 also whether they land through pull requests (`pull_requests`). | design 33, migration 0.116.0 |
| **single-user criterion / jōshi** | A criterion with no catalyst-users: its one person (the jōshi; mode `duke`, `duchess` or `jōshi`), verified by the operating system and bound to a local account and machine, holds every right; their own approvals count, marked `single_user_assent`. `init --mode`, <code>identity single&#124;multi&#124;rebind</code>. | fw-IDENTITY-000016, `FORMAT.md` §6 |
| **commit signals** | Git trailers the commit hook writes into a source commit's message: `Catalyst-Note: -1` (always), `Catalyst-Warning: 0`, `Catalyst-Break: 1`, and a person's `Catalyst-Ack:`. The source's **monitor** (`catalyst monitor`) onboards such commits into the journal. | fw-STRUCTURE-000035, 000036 |
| **repository provider / gates** | Where the product's and the criterion's repositories are hosted (`github`, `gitlab`, `forgejo`, `git`), and the pull-request gates `catalyst gate` runs over them. | design 35, fw-STRUCTURE-000030, 000031 |
| **guide** | A module's instructions for writing one kind of file, rendered once into `guides/<name>.md` and served only for the paths it matches (`catalyst guide for <path>`). | `MODULE-SPECIFICATION.md` §6.7 |
| **workspace** | A VS Code `*.code-workspace` whose member projects share a meta criterion in `$CATALYST_HOME/workspaces/<name>/criterion`. | `CLI.md` `catalyst workspace` |
| **legacy deployment** | A pre-0.48 shape: `<name>.catalyst` JSON pointer plus a `.criterion` symlink, directory or submodule in the project. It is read for one minor and moved with `catalyst move --to-home`. | INV-6 |

---

## 3. The ten laws and the invariants: how each is enforced

`framework/kernel/INVARIANTS.md` opens with ten **laws**, which an agent judges for itself. A marker `<!-- catalyst: end of the session brief -->` follows them. After the marker come the numbered **invariants**, each mapped to its law and to its enforcer. A session loads only the laws; `catalyst why <L1…L10|INV-n|rr-META-n|ID>` explains the rest. A module may add up to three laws (e.g. `SE-L1`, in its `INVARIANTS.module.md`).

| Law | Summary | Main enforcer |
|---|---|---|
| L1 | Record every change as it happens; hand-made source work is onboarded by the source's monitor, other outside work adopted or reverted | journal, `journal verify`, `unrecorded`, `monitor`, Stop hook |
| L2 | Ground every change (artifact → rule → domain; a commit cites an ID, is a `chore:`, or carries catalyst's commit-note) | `validate`, `trace`, `hook commit-msg`, `gate` |
| L3 | Assent before push | every publishing command exits **3** without `--yes` (and `init`'s proposal, since 0.132.0) |
| L4 | Humans decide, agents do the work (RECON- cases, verified signer; a single-user criterion's jōshi alone approves their own work, marked) | `catalyst reconcile` role gate, signer verification |
| L5 | The criterion lives outside the project | `where`, `open`, `check` |
| L6 | Never hand-edit generated or frozen files | `check` (index drift, derived fields), `sync` never overwrites definitions |
| L7 | IDs are permanent, signed with the creator's userid; signers ledger never rewritten | `id next`, `check`, `criterion integrity` |
| L8 | Install, sync, share only when asked | explicit verbs only (`init`, `sync apply`, `share`) |
| L9 | Kernel knows no module; modules know no other module or agent | `scripts/check_kernel_purity.py` in CI, `module install` collision checks |
| L10 | Report honestly; say "catalyst"; name repositories, never local paths | — (judgment) |

Invariant → enforcer table (from `INVARIANTS.md`):

| Invariant | Law | Enforced by |
|---|---|---|
| INV-1 repo-scoped references | L10 | — |
| INV-2 install only when asked | L8 | `catalyst init` is an explicit verb |
| INV-3 name it "catalyst" | L10 | — |
| INV-4 assent before push | L3 | exit 3 without `--yes` |
| INV-5 chain | L2 | `validate`, `trace`, `hook commit-msg` |
| INV-6 criterion outside the project | L5 | `where`, `open`, `check` |
| INV-7 descriptive naming (`<id>-<summary>.md`) | L6 | `check` (structure) |
| INV-8 no orphan rules (every rule in `rules/rules.md`) | L2 | `check` |
| INV-9, 14, 15, 27, 28 | — | owned by the active module |
| INV-10–13, 22 | — | retired with the plugin system (ADR-022) |
| INV-16 people from catalyst-users; grants enforced | L7, L4 | `check`, every writing verb |
| INV-17 journal | L1 | journal, `journal verify`, `unrecorded`, Stop hook |
| INV-18 shared deployments | L3, L4 | `share`, criterion CI gate, `criterion integrity` |
| INV-19 project lifecycle (retired, 0.52.0) | L3, L5 | `open`, `move`, `share join` |
| INV-20 uniform artifact-type layout | L6 | `check` |
| INV-21 reconciliation | L4 | `catalyst reconcile` (levels full/propose/none) |
| INV-23 frozen definitions | L6 | `sync` never overwrites; `definition migrate` |
| INV-24 workflow entity | — | `check` |
| INV-25 act without asking (routine local writes) | — | — |
| INV-26 signed IDs | L7 | `id next`, `check` |
| INV-29 atomic, real-time updates | L1 | journal, Stop hook |
| INV-30 module-agnostic kernel; modules compose | L9 | `check_kernel_purity.py`, `module install`, CI installs the second module alone and beside another |

Enforcement happens in four places:

1. **The CLI's verbs** refuse (exit 1) or ask (exit 3).
2. **`catalyst check`** reports structure, chain, journal, unrecorded changes, index freshness and (on a merge HEAD) integrity.
3. **The agent hooks** run `hook start` and `hook stop`; the latter blocks the end of a turn on new failures.
4. **git-level gates**: the product's `commit-msg` hook (which, since 0.126.0, writes catalyst's signals into the message and stops only a break, §17), `catalyst trace` and `catalyst gate` in the product CI (the `catalyst-gate` check that `gate --protect` makes required), and the criterion repository's `catalyst` workflow behind branch protection.

The four places, by when they act on a change:

```mermaid
flowchart LR
  Laws["laws and invariants"] --> V["1. CLI verbs<br/>refuse with exit 1 or ask with exit 3"]
  Laws --> C["2. catalyst check<br/>structure, chain, journal, unrecorded,<br/>index freshness, integrity"]
  Laws --> H["3. agent hooks<br/>hook start records, hook stop blocks new failures"]
  Laws --> G["4. git-level gates<br/>commit-msg hook and its signals, catalyst trace and gate in product CI,<br/>criterion catalyst workflow"]
```

---

## 4. Repositories of the kernel side of the fleet

| Repository | Visibility (observed) | Role |
|---|---|---|
| `cantica-tech/catalyst` | public | Kernel sources, CLI sources, docs, ADRs, release scripts. Branches `development` → `main` → `release`; tags `X.Y.Z` (older tags `vX.Y.Z`). |
| `cantica-tech/cantica-tech` | public | **Distribution repository**: released kernel zips, module zips, VS Code `.vsix`, an example project. Branch `main` only. |
| `cantica-tech/catalyst-software-engineering` | public | Process module `software-engineering` (5.3.0 on 2027-01-01, `kernel_version >=0.144.0`). Tags on `main` (no `release` branch); no release zip in the repository since 3.5.0. |
| `cantica-tech/catalyst-knowledge-base` | public | Process module `knowledge-base` (KBM, 0.11.0, `kernel_version >=0.130.0`). It is also a CI fixture of the kernel (tag `0.11.0` in `tests.yml` since 2026-12-30). |
| `cantica-tech/catalyst-users` | public | Identity facade (Keycloak). Its stdlib core is **vendored** into the kernel under `scripts/catalyst/identity/` (release 0.12.0 since kernel 0.131.0, see `VERSION`). |
| `<project>-criterion` (convention) | **private** | Each project's own criterion repository (shared branch `criterion`). |
| `cantica-tech/standards` | public | Shared lint/format/typecheck workflow (`lint.yml@v0.1.3`) used by the kernel's CI. |
| `cantica-tech/catalyst-docs` | public | The user-facing guide (published at `cantica-tech.github.io/catalyst-docs`). |

Module catalog: `cantica-tech/catalyst:framework/modules/catalog.md` lists `software-engineering` and `knowledge-base` (SSH URLs, default branch `main`). It is read by the purity check, the release packager and CI.

How the kernel-side repositories feed each other:

```mermaid
flowchart LR
  Cat["cantica-tech/catalyst<br/>kernel and CLI sources"]
  Dist["cantica-tech/cantica-tech<br/>distribution"]
  SE["cantica-tech/catalyst-software-engineering"]
  KB["cantica-tech/catalyst-knowledge-base"]
  CU["cantica-tech/catalyst-users"]
  Std["cantica-tech/standards"]
  Crit["the project's private criterion repository"]
  Cat -- "catalog.md lists" --> SE
  Cat -- "catalog.md lists" --> KB
  CU -- "core vendored into scripts/catalyst/identity/" --> Cat
  Std -- "lint.yml@v0.1.3" --> Cat
  KB -- "CI fixture, tag 0.11.0" --> Cat
  Cat -- "task release:publish" --> Dist
  SE -- "packaged" --> Dist
  KB -- "packaged" --> Dist
  Cat -- "governed by" --> Crit
```

---

## 5. The source repository layout (`cantica-tech/catalyst`)

```text
catalyst/
  BOOTSTRAP.md            single install entry point (laws, capabilities, install, anti-drift, assent)
  CLAUDE.md AGENTS.md COPILOT.md GEMINI.md QWEN.md SYSTEM.md
                          thin per-agent entries pointing at BOOTSTRAP.md;
                          AGENTS.md (AGENT.md before 0.128.0) lists them all,
                          the rest under agents/; they serve this repository,
                          a deployment writes none of them
  README.md CONTRIBUTING.md CHANGELOG.md SECURITY.md LICENSE (Apache-2.0)
  version.txt             kernel version (0.144.1)
  catalyst.toml           catalyst's own deployment (it governs itself, "dogfooding")
  Taskfile.yml            repo tasks: test, check:* (check:journaled since 0.122.0), build:cli,
                          catalyst, release, release:publish
  pyproject.toml          name "catalyst", requires-python >=3.13, stdlib only, zipapp not installed
  requirements-dev.txt    pytest etc.
  ruff.toml pyrightconfig.json
  framework/
    README.md
    kernel/               THE KERNEL (shipped in kernel-vX.Y.Z.zip)
      INVARIANTS.md       laws + invariants
      CLI.md              CLI reference (partly generated by scripts/gen_docs.py)
      FORMAT.md           on-disk format 1.0-rc
      ARTIFACT-LAYOUT.md  criterion tree
      MODULE-SPECIFICATION.md  kernel/module contract (v2.0.0)
      INSTANTIATION-GUIDE.md / INSTANTIATION-CHECKLIST.md   install judgment steps
      SYNCHRONIZE.md      /sync-framework procedure + migration list
      ACCESS-CONTROL.md   default roles/grants text (copied verbatim)
      ANALYSIS-PLAYBOOK.md  four-eyes analysis procedure (copied verbatim)
      GLOSSARY.md README.md
      rules-of-development.template.md  -> composed CODE-OF-CONDUCT.md
      rules-of-rules.template.md        -> composed rules/Rules-of-Rules.md
      definitions/<type>/DEFINITION-*-vN.md   versioned prose definitions
      entities/{analysis,reconciliation,workflow}.yaml   kernel ETDs
      migrations/<version>/*.md + migrations.md          one-time migration notes
      schemas/*.schema.json   ETD, module manifest, gates, landing schemas
      templates/          Taskfile.common.template.yml, ledger, rule, domain, workflow, reconciliation,
                          analysis, users/roles/groups display templates (roles: the kernel's
                          overarching roles only, since 0.130.0), landing policies
    modules/
      catalog.md          production modules
      sample-process/     in-repo sample module (tests)
  scripts/
    catalyst/             THE CLI PACKAGE (see §6)
    project_file.py module_loader.py   imported by the CLI (shipped in the zipapp)
    package_release.py    build_cli(), package_kernel(), package_modules(), publish_releases() (modules: only to the distribution repo)
    check_deployment.py check_command_parity.py check_kernel_purity.py
    check_frozen_surface.py check_token_budgets.py measure_tokens.py
    check_cheat_sheet.py  every CLI command named in catalyst-docs' cheat sheet (manual chapter 31)
    ci_range.py           the commit range the CI's journal and trace steps check
    retry_stalled.py      decides whether a stalled macOS test job is rerun once
    gen_docs.py           regenerates the generated blocks of CLI.md / FORMAT.md / MODULE-SPECIFICATION.md
                          (journaled since 0.122.0)
    vendor_identity.py    re-vendors catalyst-users' core into scripts/catalyst/identity/
    capture_golden_corpus.py
  agents/claude-code/plugin/.claude-plugin/plugin.json   the same wiring as `agent install claude-code`, as a plugin
  agents/<agent>.md       one entry per other agent (codex, cursor, vibe, junie, grok, devin, kimi, kiro,
                          antigravity, amp, cline, augment, zed, goose, opencode, aider), since 0.128.0
  spec/*.schema.json      JSON Schemas of every `--json` output
  tests/                  pytest suite
  beta/                   QUICKSTART.md, TRIAL.md, FEEDBACK.md
  docs/                   roadmap.md, decisions.md, adr/ (ADR-001..022), design/ (01a..35), results/, plans/
  .github/workflows/      deployment-rules.yml, tests.yml, tests-optional.yml, standards.yml, security.yml, retry-stalled.yml
  dist/                   (git-ignored) dist/catalyst.pyz from `task build:cli`
  catalyst/               (git-ignored) release output: catalyst/kernel/v<ver>/{kernel-v<ver>.zip,catalyst.pyz,manifest.json}
```

---

## 6. The Python package: module map

Location: `cantica-tech/catalyst:scripts/catalyst/` (~31.8k lines with `identity/` and `providers/`, **standard library only**). In the zipapp it sits beside `project_file.py` and `module_loader.py`, a generated `kernel_entities_embedded.py` (the kernel ETDs as data), and `catalyst/_build.py` (`VERSION`, `BUILD`).

Entry point: `__main__.py` (argparse, ~5.6k lines). Every subcommand finds the deployment by walking up to the nearest `catalyst.toml` (or `--project`), or opens a bare criterion with `--working-copy`. It prints JSON with `--json`, matching `spec/*.schema.json`.

Exit codes: `0` ok · `1` failure · `2` usage error (and a blocking `hook stop`) · `3` needs the user's assent (`--yes`; since 0.132.0 also `init`, which prints its proposal first) · `4` no deployment (since 0.121.0; it was `2` before, rule `fw-STRUCTURE-000025`).

The main modules grouped by role, with the calls a writing verb makes (§21.2):

```mermaid
flowchart TB
  Main["__main__.py<br/>parser, dispatch, footer"]
  subgraph Locate["Locate and read"]
    Dep["deployment.py"]
    Scope["scope.py"]
    Corpus["corpus.py"]
  end
  subgraph Write["Writing verbs"]
    Edit["edit.py"]
    Ids["ids.py"]
    Idx["indexes.py"]
    Der["derived.py"]
    Jr["journal.py"]
    Lock["lock.py"]
  end
  subgraph Sign["Signing and rights"]
    Prov["provider.py"]
    Ident["identity/<br/>vendored catalyst-users core"]
    Perm["permissions.py"]
    Joshi["joshi.py<br/>single-user"]
  end
  subgraph Verify["Checking"]
    Check["check.py"]
    Val["validate.py"]
    Unrec["unrecorded.py"]
    Trace["trace.py"]
    Sig["signals.py<br/>commit signals, monitor"]
    PRG["pr_gates.py<br/>catalyst gate"]
    Provs["providers/<br/>github, gitlab, forgejo, git"]
  end
  subgraph Share["Sharing"]
    Store["store.py"]
    Critp["criterion.py"]
    Serve["serve.py"]
    Open["open.py"]
  end
  subgraph Versions["Versions and composition"]
    Sync["sync.py"]
    Comp["compose.py"]
    Mods["modules.py"]
    Run["runtime.py"]
    Migr["migrate.py"]
  end
  subgraph AgentSide["Agents"]
    Agents["agents.py"]
    Mcp["mcp.py"]
    Spec["spec.py"]
    LawsP["laws.py"]
  end
  Main --> Locate
  Main --> Edit
  Main --> Check
  Main --> Share
  Main --> Versions
  Main --> AgentSide
  Edit --> Prov
  Edit --> Perm
  Edit --> Ids
  Edit --> Der
  Edit --> Idx
  Edit --> Jr
  Ids --> Lock
  Jr --> Lock
  Prov --> Ident
  Prov --> Joshi
  Main --> Sig
  Main --> PRG
  PRG --> Provs
  Check --> Val
  Check --> Unrec
  Check --> Jr
  Store --> Critp
  Store --> Serve
  Sync --> Comp
  Sync --> Mods
  Sync --> Run
  Open --> Run
```

| Module | Responsibility |
|---|---|
| `__main__.py` | Parser, dispatch, the status footer on stderr (`CATALYST_FOOTER=0` disables it). |
| `init.py` | `catalyst init`: an all-or-nothing install with rollback (see deploy doc). |
| `compose.py` | Composes `CODE-OF-CONDUCT.md`, `Rules-of-Rules.md`, `ACCESS-CONTROL.md`, `Taskfile.common.yml` from kernel templates plus module contributions; `recompose` does a three-way merge (`git merge-file`). |
| `deployment.py` | Locates a deployment and loads its entity types (kernel plus modules). |
| `scope.py` | What a deployment governs: its tree minus nested deployments and `.catalystignore` opt-outs. |
| `corpus.py` | Parses the criterion into data: rules, domains, artifacts, index rows. |
| `validate.py` | Chain validation (errors: `duplicate-id`, `dangling-ref`, `ungrounded`, `signer`, `id-shape`, `rule-unindexed`…; warnings: `enum-value`, `index-drift`…). |
| `check.py` | `catalyst check` (format, structure, chain, journal, unrecorded, index freshness, integrity) and `hook stop`. |
| `journal.py` | Journal append/verify/restore/pin/redact; shards; causal ordering; lock. |
| `unrecorded.py` | Detects product commits whose changes the journal does not reach (content-hash based). |
| `trace.py` | Commit-message tracing (INV-5): `trace`, `hook commit-msg`. |
| `ids.py` | ID allocation (`<PREFIX>-NNNNNN-<userid>`, rule IDs) and userid generation. |
| `lock.py` | Cross-process locks (O_CREAT\|O_EXCL files in the criterion's git dir). |
| `edit.py` | Writing verbs: `new`, `status set`, `link`/`unlink`, `rename`, `edit`, `restore`. Each one signs, indexes and journals. |
| `indexes.py` | Regenerates every `<folder>/<folder>.md` index from the files. |
| `derived.py` | Back-reference (derived) fields; `repair derived`. |
| `guards.py`, `conditions.py`, `workflows.py` | State-entry guards (`section_written`, `nonempty`, `children_closed`, `holds`, since 0.133.0 `subsections_have: <section> / <label>`, and since 0.144.0 `children_status: <field> / <status>[, <status>]`; any of them may end with ` since <YYYY-MM-DD>`), the condition language, governing `WORKFLOW-` transitions and due dates. |
| `gates.py` | Opt-in approval gates (`IAM/gates.json`), `approve`, `approvals`. |
| `pr_gates.py`, `pr_merges.py`, `providers/` | Pull requests as gates (since 0.126.0): `catalyst gate` (block rules over a commit range, `--protect`, `--proposals`, `--decline`), the moves a merged pull request proposes, and the repository providers (`github`, `gitlab`, `forgejo`, plain `git`) behind one interface. |
| `signals.py` | Commit signals (`Catalyst-Note/Warning/Break` trailers, `Catalyst-Ack`), `catalyst monitor`, `review`, <code>signal list&#124;add&#124;settle</code> (since 0.126.0). |
| `joshi.py` | Single-user criteria: the jōshi's pointer, binding and <code>identity single&#124;multi&#124;rebind</code> (since 0.126.0). |
| `roles.py`, `module_audit.py` | Who owns each role (kernel or module, since 0.130.0), `catalyst role document`, `catalyst module audit`. |
| `guides.py` | Module guides: render, <code>guide list&#124;show&#124;for&#124;migrate</code>, the globs named at session start (since 0.129.0). |
| `setup.py`, `profile.py`, `local_server.py` | `catalyst setup` (since 0.132.0): the machine's default repository provider in `$CATALYST_HOME/profile.toml`; `local` starts Forgejo in Docker. |
| `services.py` | `catalyst identity start` (since 0.127.0) and `identity stop` (since 0.135.0): starts and stops catalyst-users, and logs each. |
| `bundle.py` | The `framework/kernel` that every `catalyst.pyz` carries (since 0.120.0). |
| `proposals.py` | `propose`: a RECON- case with `Trigger: proposal`; accepted part by part since 0.141.0. |
| `parts.py`, `part_merge.py`, `shared_merge.py` | A criterion file as named parts, three versions of it merged part by part, and the question asked about a part both sides changed (0.139.0, 0.141.0). |
| `merge_table.py`, `merge_record.py`, `merge_report.py`, `by_hand.py` | Which role decides and writes each part, what the journal records of concurrent work, <code>merge table&#124;report</code> (0.139.0), <code>merge on&#124;off</code> and what was changed by hand, checked when it is published (0.142.0). §15 has the rules. |
| `query.py`, `gate_list.py`, `command_groups.py` | `catalyst query`, `catalyst gate --list`, and the command groups modules add, with `module trust` (0.143.0). |
| `combination.py`, `combined.py` | Work that is fine alone and wrong together: looked for at each push and after each merge (`criterion combined`, 0.141.0). |
| `brief.py` | `catalyst brief <file>`: what went wrong in a file before (0.138.0). |
| `command_log.py`, `rotation.py`, `settings.py` | Every run of the CLI logged per part, logs and journal shards rotated by time or size, and <code>settings show&#124;set&#124;reset</code> for the periods (0.136.0, 0.137.0). |
| `distribution.py` | Kernel and module releases fetched from the distribution repository for `sync --kernel X.Y.Z` and `--module <id>@X.Y.Z` (0.135.2). |
| `trial.py` | `catalyst try`: a change on a scratch clone, findings added and cleared, nothing kept. |
| `tiers.py` | Ceremony tiers (module `tiers:` or the defaults chore/fix/feature). |
| `permissions.py` | Who may run which command (grants). |
| `provider.py` | **Signing**: reads `IAM/identity.json`, verifies the logged-in identity through catalyst-users (or the machine's system account), keeps the signers ledger and the per-machine snapshot. |
| `identity/` | **Vendored catalyst-users core** (release in `identity/VERSION`): `oidc.py` (discovery, device flow RFC 8628, refresh, revoke, introspection), `session.py`, `credentials.py` (owner-only token files), `keychain.py` (macOS `security` / libsecret), `config.py` (settings precedence), `admin.py` (Keycloak admin REST with the caller's token), `providers/keycloak.py`, `providers/static.py` (tests only). Never edit it here: change catalyst-users, then run `scripts/vendor_identity.py`. |
| `admin.py` | `user`/`role` (these now **refuse**: people live in catalyst-users; only `role document` answers, printing the roles to provision), `freeze`/`unfreeze`, `definition migrate`. |
| `membership.py` | Membership ledger of a served criterion (`catalyst serve`). |
| `landing.py` | Landing policies (`IAM/landing.json`; <code>landing init&#124;show</code>). |
| `store.py` | Store abstraction: drivers `home` (working form) and `local` / `git` / `serve` (sharing). |
| `criterion.py` | Git sharing: <code>criterion create&#124;join&#124;status&#124;push&#124;sync&#124;integrity&#124;protect</code>, `.gitattributes`, the criterion CI workflow. |
| `serve.py`, `serve_landing.py` | `catalyst serve`: HTTP server (SQLite) through which several people share criteria; landing accepted batches into the git repository. |
| `open.py` | `catalyst open`: join a missing criterion, fill its runtime, install the launcher, report a to-do. |
| `runtime.py` | Runtimes per version in `$CATALYST_HOME/runtimes/<ver>/`, the launcher, the criterion `.venv`. |
| `move.py` | `move --to-home` (legacy → home store), `move --name` (rename a project). |
| `migrate.py` | `catalyst migrate`: layout, template, `reference` (since 0.128.0), `sections` (since 0.140.0) and judgment steps a deployment is behind on. |
| `sync.py` | <code>sync plan&#124;apply</code>: re-vendor the CLI, refresh the module, recompose, retire old agent files, journal one `/sync-framework` entry. |
| `modules.py` | Module release trees, `modules/modules.json`, <code>module install&#124;upgrade&#124;list&#124;verify&#124;available&#124;audit</code>. |
| `versions.py` | Version-range checks (`>=0.133.0`). |
| `agents.py` | <code>agent install&#124;uninstall&#124;status</code> for eighteen agents: claude-code, copilot, vscode, cursor, codex, gemini, and since 0.128.0 vibe, qwen, junie, grok, devin, kimi, kiro, antigravity, amp, cline, augment, zed (§17). |
| `mcp.py` | `catalyst mcp`: stdio MCP server (prompts = §4 commands, tools `catalyst` and `command`, instructions = laws plus each guide's globs). |
| `run.py` | `agent run`: dispatches a command to the project's agent non-interactively (`claude -p`; since 0.125.0 also Gemini CLI's and Copilot CLI's JSON event streams), streaming events and cost; `agent runs` lists the logged runs (`$CATALYST_HOME/projects/<name>/runs.jsonl`). |
| `spec.py` | `catalyst spec <command>`: only the part of CODE-OF-CONDUCT §4 a command needs. |
| `laws.py` | Session brief and `catalyst why`. |
| `views.py`, `history.py`, `impact.py`, `inbox.py` | Read-only views: `list`, `view`, `backlog`, `graph`, `journal show`, history, `impact`, `inbox`. |
| `analysis.py` | Four-eyes analysis lifecycle (<code>analysis start&#124;record&#124;diff&#124;reconcile&#124;decide&#124;close</code>). |
| `report.py`, `audit.py`, `badge.py` | Usage report, audit pack, README badge SVG. |
| `workspace.py` | VS Code workspace meta criterion. |
| `generate.py` | Item templates and definitions generated from a v3 `module.yaml`. |
| `proc.py` | UTF-8-safe subprocess on every OS. |

---

## 7. On-disk layout: project, catalyst home, criterion

### 7.1 Project (product repository)

```text
<project root>/
  catalyst.toml            the ONLY tracked catalyst file (INV-6, L5)
  .catalystignore          optional, any directory: opt files/dirs out of governance
  .git/
    hooks/commit-msg       optional, `catalyst hook install` (never tracked)
    refs/catalyst/journal  pin ref: keeps product blobs the journal names (local until `journal pin --share`)
  ...product files...
```

catalyst creates no Taskfile, no `.claude/` file, no `.gitignore` entry and no agent file in the project. Observed: after `init`, `git status` shows only `?? catalyst.toml`, and `git for-each-ref` shows the new `refs/catalyst/journal`. A directory with its own `catalyst.toml` is a nested, separate deployment.

How the project, catalyst's home and the criterion point at each other:

```mermaid
flowchart LR
  subgraph P["project root"]
    Toml["catalyst.toml"]
    PRef["refs/catalyst/journal<br/>product pins"]
  end
  subgraph H["$CATALYST_HOME"]
    Launcher["bin/catalyst<br/>launcher"]
    Machine["machine"]
    Rt["runtimes/version"]
    Idn["identity/<br/>tokens, snapshots"]
    subgraph C["projects/name/criterion"]
      Venv[".venv"]
      Pyz["bin/catalyst.pyz"]
      Jr["development/journal/actor@machine/"]
      Iam["IAM/identity.json<br/>IAM/signers.jsonl"]
      CRef["refs/catalyst/journal<br/>criterion pins"]
    end
  end
  Launcher -- "walks up to" --> Toml
  Toml -- "project_name names" --> C
  Launcher -- "execs" --> Venv
  Rt -- "copied into" --> Venv
  Machine -- "shard suffix" --> Jr
  Jr -- "product blobs" --> PRef
  Jr -- "criterion blobs" --> CRef
  Iam -- "verified through" --> Idn
```

### 7.2 Catalyst home

```text
$HOME/.catalyst/                       ($CATALYST_HOME overrides)
  bin/catalyst, bin/catalyst.cmd       launcher (stdlib Python script; .cmd for Windows)
  machine                              random machine id (journal shard suffix), never the hostname
  runtimes/<version>[+g<sha>[.dirty]]/ one venv per CLI build: site-packages/catalyst.pyz + catalyst.pth +
                                       catalyst-app/ (its code, compiled; 0.144.1)
  projects/<name>/
    criterion/                         the criterion (git repo)
    agent                              this user's agent for the project (`open --agent`)
    runs.jsonl                         this user's `agent run` log (`agent runs`)
  workspaces/<name>/criterion/         a VS Code workspace's meta criterion
  profile.toml                         the machine's defaults for `init` (`catalyst setup`, since 0.132.0)
  settings.toml                        rotation of logs and journal shards (`catalyst settings`, since 0.136.0)
  projects/<part>/logs/commands.log    every run of the CLI for that part, one JSON line each (since 0.137.0;
                                       logs/<part>/ in 0.136.0), its zipped archives beside it
  cache/distribution/                  releases fetched for `sync --kernel X.Y.Z` (since 0.135.2)
  services/catalyst-users/logs/runs.log  every start and stop of catalyst-users, one JSON line each (since 0.127.0)
  identity/<sha16>.json                OIDC tokens per (issuer, client), owner-only (0700 dir)
  identity/<sha16>.snapshot.json       read-only snapshot of the verified identity + content hash
  users/                               catalyst-users home (CATALYST_USERS_HOME overrides):
    IAM/settings.json                  provider settings, system-account username, password *command*
    credentials.json                   catalyst-users' own tokens
  credentials                          tokens for `catalyst serve` servers (`share login`)
  serve/serve.db                       `catalyst serve` default database
```

### 7.3 Criterion (observed after `init`, module software-engineering 3.4.1)

```text
$HOME/.catalyst/projects/<name>/criterion/
  .git/                         own history; branch `main` after init (shared: `criterion`)
    catalyst/                   local state, never committed or pushed:
      last-check.json           last `check` result (feeds the footer line)
      sessions/<session>.json   hook-start baselines (ADR-002), pruned after a week
      sessions/<session>.edits  the files its edit tools wrote (0.138.0); .shell: its shell commands' (0.144.0)
      ids.json                  per-prefix / per-domain high-water marks
      integrity                 cached integrity results per merge HEAD
    refs/catalyst/journal       pins of criterion blobs; refs/catalyst/remote-journal once shared
  .gitignore                    "/.venv"
  .venv/                        runtime copy (git-ignored); `catalyst-version` marker
  version.txt                   kernel version (must equal catalyst.toml `[catalyst]` kernel)
  catalyst.toml? NO             (lives in the project only)
  CODE-OF-CONDUCT.md            composed: rules of development + command catalogue (§4)
  ACCESS-CONTROL.md             verbatim from kernel
  ANALYSIS-PLAYBOOK.md          verbatim from kernel
  INVARIANTS.md                 kernel laws+invariants (session brief source)
  INVARIANTS.module.md          first module's laws+invariants
  DEPLOYMENT.md                 informational deployment note
  README.md                     landing page stub (extend it, INSTANTIATION-GUIDE §1.7)
  Taskfile.common.yml           composed: one task per §4 command
  composition.json              composition parameters (module, meta-rule userid, rule_docs, test_locations, rules_dir)
  bin/catalyst.pyz              vendored CLI (shared: + catalyst.pyz.sha256)
  definitions/<type>.md + README.md   frozen definitions (INV-23)
  guides/<name>.md              modules' writing guides, rendered once, frozen after (since 0.129.0; SE: instruction-files)
  modules/modules.json          installed modules: id, version, source, commit, sha256, installed[, history]
  modules/<module-id>/          the module release tree as shipped
  modules/declined.json         (optional) declined optional templates
  IAM/
    identity.json               pointer to catalyst-users ({"provider","issuer"[,"client","catalyst_client"]}; one shape since 0.120.0),
                                or a single-user criterion's jōshi ({"provider":"jōshi","mode","signer","binding","since"[,"previous"]})
    signers.jsonl               signers ledger
    landing.json                (optional) landing policy; `init --gate-criterion-prs off` writes `pull_requests: false`
    gates.json                  (optional) approval gates; `pull_requests.off` lists module gate rules turned off at init
    users/ roles/ groups/       README + templates/ (display-only JSON templates)
  rules/
    README.md rules.md Rules-of-Rules.md
    <doc>.md ...                rule documents (one per --rule-doc)
    templates/ (TEMPLATE-RULE-vN.md, templates-rule.md, README.md)
    domains/ (README.md, domains.md, templates/, <prefix>-<DOMAIN>-<summary>.md)
  reconciliations/ workflows/ analyses/      kernel entity folders (README, index, templates/)
  <module folders>              SE module: requirements/ steps/ tests/ features/ decisions/
                                development/{bugs,house-keeping,roadmaps}/, development/BACKLOG.md
  development/journal/<actor>@<machine>/<period>.jsonl   journal shards (closed ones: .jsonl.zip)
  .ledger/                      (optional) deployment ledgers
  # once shared:
  .gitattributes                union-merge block for journal shards, signers ledger and indexes
  .github/workflows/catalyst.yml  criterion CI gate
  .frozen                       (optional) items sync leaves alone
```

Every entity folder has this shape (INV-20):

```text
<folder>/README.md
<folder>/<folder>.md                         generated index
<folder>/templates/README.md
<folder>/templates/templates-<type>.md       catalog: | Version | File | Timestamp | Notes |
<folder>/templates/TEMPLATE-<TYPE>-v1.md     never edited once a newer version exists
<folder>/<ID>-<summary>.md ...               instances, any depth
```

---

## 8. `catalyst.toml`, the project file

It has one section per subject and never holds a path (`FORMAT.md` §1). Since 0.140.0, `init` writes:

```toml
# catalyst project file: names this project's criterion ($HOME/.catalyst/projects/<name>/criterion). Never a path.
format = "1.0-rc"

[project]
name = "shop"
created_by = "<owner>"
created = "2026-12-26"
updated = "2026-12-26"

[catalyst]
kernel = "0.140.0"
module = "software-engineering"
agent = "claude-code"

[journal]
since = "<product HEAD sha at install>"
```

Before 0.140.0 the file was flat: the same values as `key = value` lines (`project_name = "shop"`), with no section. Since 0.141.0 that layout is no longer read, not even one key of it left at the top of the file: every command stops, exit `4` (`check`: `1`), and names `catalyst migrate --apply`, which converts the file. Only `migrate` and `sync` read it, to convert it, and the launcher and `catalyst mcp`, which hand a project to its own catalyst: a project not synced yet works as before. The table names each key by its field; `FORMAT.md` §1 gives its place in the file.

A shared deployment's file adds `[criterion]` `url` (the project's private criterion repository) and `branch = "criterion"`. Since 0.132.0 `init` also records the repository providers it settled on (`product_provider`, `criterion_provider` and their `_api` roots), unless the provider is left to be read from `origin`'s URL; this was read from `init.py` and `FORMAT.md` §1, not observed.

| Key | Meaning / check |
|---|---|
| `project_name` | Criterion directory name. |
| `format` | `1.0-rc`. `check`: warning if absent, error if unsupported. |
| `kernel_version` | Must equal the criterion's `version.txt` ("version drift"). |
| `module` | First installed module (all of them are in `modules/modules.json`). |
| `agent` | Project default agent. A per-user override is kept in `$CATALYST_HOME/projects/<name>/agent`. |
| `workspace` | Optional VS Code workspace membership. |
| `role_check` | `enforce` (default) or `warn`. |
| `embed_origins` | Origins that may read via `catalyst serve --local`. |
| `analysis_passes` | `2` (default) or `1`. |
| `governance` | `suspended` → `hook stop` never blocks. |
| `share`, `share_url` | Sharing driver `git` / `serve` / `local`, and the server URL. |
| `product_provider`, `product_provider_api` | The product repository's provider (`github`, `gitlab`, `forgejo`, `git`) and a self-hosted one's REST root (since 0.132.0). Absent: read from `origin`'s URL, else plain git. |
| `criterion_provider`, `criterion_provider_api` | The same for the criterion repository; absent: read from `catalyst_repo_url`. |
| `catalyst_repo_url`, `criterion_branch` | Shared-criterion record. `repoed` and `catalyst_repo` are no longer written since 0.139.0. |
| `created_by`, `created`, `updated` | Informational. |
| `journal_since` | Baseline commit for unrecorded-change detection (`""` = whole history). |
| `strict_journal` | `true` makes unrecorded changes errors before format 1.0. |

Legacy keys are read, never written: `name`, `framework_version`, `agent-source`, `identity`, `identity_issuer`, `identity_client` (the last three were moved to `IAM/identity.json` by migration 0.106.0).

---

## 9. Kernel, modules and composition

- A module repository holds `module.yaml` (manifest: id, version, `kernel_version` range, entity types/ETDs, tiers, aliases, namespace, `required_paths`…; in manifest format 3 the types are declared inline under `entities`, as SE 4.x does, else in `schemas/*.yaml`), `templates/`, `definitions/`, `rules-of-rules.module.md`, `code-of-conduct.module.md`, `INVARIANTS.module.md`, `migrations/`, and optionally `guides/` (since kernel 0.129.0), `skills/` and `ui/`. Since kernel 0.130.0 the manifest's `roles` declares the module's **own** roles (`id`, `name`, `actions`, `reconciliation`), granting only its own commands; it never names or extends a kernel role (the kernel keeps Contributor, Rule Steward, Release Manager, Observer, Admin and Criterion Admin), and `catalyst role document` prints the kernel's roles then each module's, each with its `owner`. A type may also name its one creating command (`created_by`, since 0.122.0; `created_by_exclusive`, since 0.124.0). `Taskfile.module.yml` has not been read since kernel 0.70.0 (`MODULE-SPECIFICATION.md` §2, §6.5); SE removed its copy in 3.5.0, and the manifest's `contributions.taskfile` is deprecated and ignored.
- **Release tree.** A module release zip is the shipped files plus a `manifest.json`; it lives only in the distribution repository (`cantica-tech/cantica-tech:catalyst/modules/<id>/v<ver>/`) since kernel 0.121.0, and its manifest's `entry` names a UI bundle only when the release ships one. `init` and `sync` seed the same tree into `criterion/modules/<id>/` and record its sha256 (LF-normalised) in `modules/modules.json`. `catalyst module verify` and `check` recompute the hash.
- **Kernel range.** `init` refuses a module whose `kernel_version` excludes the kernel (`versions.py`). SE 5.3.0 declares `>=0.144.0` (the first kernel with its `children_status` guard), KBM 0.11.0 `>=0.130.0`.
- **Several modules.** `catalyst module install <dir|zip|git-url[@ref]>` adds one beside the first. It refuses collisions on: ID, prefix, folder, definition, namespace, meta-rule ID, command, conflicting tier, a different grounding type, a role id already held (since 0.130.0), or a guide name already installed (since 0.129.0). `catalyst module audit <module checkout>` runs a module's role-ownership audit. Modules are loaded in `modules.json` order. The second module's invariants stay in its own folder.
- **Kernel purity (INV-30).** `scripts/check_kernel_purity.py` derives a denylist from the catalogued modules and fails if the kernel, `scripts/` or root docs (CHANGELOG included) name a module, prefix, folder or command, or (since 0.130.0) a module's role outside the frozen migrations.

The collision check a second module goes through:

```mermaid
flowchart TD
  I["catalyst module install dir, zip or git-url@ref"] --> C{"collides with an installed module on ID, prefix, folder,<br/>definition, namespace, meta-rule ID, command,<br/>conflicting tier, grounding type, role id or guide name?"}
  C -- "yes" --> X["refused"]
  C -- "no" --> OK["seeded beside the first module<br/>recorded in modules.json, loaded in that order"]
```

Composition (`compose.py`, `MODULE-SPECIFICATION.md` §6):

| Deployed document | Built from |
|---|---|
| `CODE-OF-CONDUCT.md` | `rules-of-development.template.md`, with the module's `code-of-conduct.module.md` §3/§4 bodies inserted at the end of the kernel's §3/§4 under `### From module <id>` |
| `rules/Rules-of-Rules.md` | `rules-of-rules.template.md` + `rules-of-rules.module.md` appended; meta-rule IDs signed with the installer's userid |
| `ACCESS-CONTROL.md` | verbatim |
| `Taskfile.common.yml` | `templates/Taskfile.common.template.yml` + one task per §4 command |
| `definitions/<type>.md` | latest `DEFINITION-*-vN.md` of each kernel and module type, frozen at deploy |
| `guides/<name>.md` | the module's `guides/<name>/TEMPLATE-GUIDE-<NAME>-v<N>.md` with `{{agent}}`, `{{project}}`, `{{guide}}`, `{{version}}` filled; rendered when missing by `init`, `module install`, `sync apply`, then frozen (`guide migrate` moves it) |

Placeholders `{{RULES_DIR}}`, `{{RULE_DOCS_LIST}}` and `{{TEST_LOCATIONS}}` are resolved, and the parameters are saved in `composition.json` so that `recompose` can rebuild the same base.

Where each composed document comes from:

```mermaid
flowchart LR
  subgraph KT["kernel"]
    RoD["rules-of-development.template.md"]
    RoR["rules-of-rules.template.md"]
    AC["ACCESS-CONTROL.md"]
    TT["templates/Taskfile.common.template.yml"]
    DefK["kernel DEFINITION-*-vN.md"]
  end
  subgraph MC["module"]
    CoCm["code-of-conduct.module.md<br/>§3 and §4 bodies"]
    RoRm["rules-of-rules.module.md"]
    DefM["module DEFINITION-*-vN.md"]
  end
  RoD --> OCoC["CODE-OF-CONDUCT.md"]
  CoCm -- "inserted under From module id" --> OCoC
  RoR --> ORoR["rules/Rules-of-Rules.md<br/>meta-rule IDs signed"]
  RoRm -- "appended" --> ORoR
  AC -- "verbatim" --> OAC["ACCESS-CONTROL.md"]
  TT --> OTask["Taskfile.common.yml"]
  OCoC -- "one task per §4 command" --> OTask
  DefK -- "latest, frozen at deploy" --> ODef["definitions/type.md"]
  DefM -- "latest, frozen at deploy" --> ODef
  Params["composition.json"] -. "recompose rebuilds the same base" .-> OCoC
```

---

## 10. Rules, rule documents, prefixes, domains

- **Rule documents** live under `rules/`: one per natural seam of the project (`--rule-doc <file>:<prefix>`, e.g. `business-rules:br`, `dev-environment-rules:env`). The default is `<name>-rules.md` with prefix `br`. Each is seeded with `## Contents` and `## Linked Artifacts — Quick Index`.
- **A rule** is either a heading `### \`<prefix>-<DOMAIN>-NNNNNN-<userid>\` <title>` in a rule document, or its own `<ID>-<slug>.md` file listed by a document (decision B7). It may carry `**Strength**` `must|should|may` (default `must`; `rule-strength` error otherwise). Every rule must appear in `rules/rules.md` (INV-8; `rule-unindexed` error). `rules/rules.md` is hand-maintained and **not** union-merged, so concurrent edits to it conflict on purpose.
- **Rule IDs** are allocated by `catalyst id next-rule <doc-prefix> <DOMAIN>`. NNNNNN is 6-digit, unique per DOMAIN. The suffix is the signer's userid. The domain must already be registered in `rules/domains/domains.md` (observed: `catalyst: domain 'AUTH' is not registered in rules/domains/domains.md`, exit 1).
- **Domains** are `rules/domains/<prefix>-<DOMAIN>-<summary>.md` (sub-domain `<prefix>-<PARENT>.<SUB>-<summary>.md`), carry no numeric ID, and are created before their rules (rr-META-007).
- **Meta-rules** are `rr-META-NNN` (kernel, signed at install, e.g. `rr-META-000012-<userid>`) and `rr-<NS>-NNN` (module namespace, e.g. `rr-SE-000002-<userid>`).
- **Retirement**: rules are retired in place (marked, dated, reasoned), never deleted, and remain valid targets.
- **The rule grant** (since 0.126.0, fw-IDENTITY-000017): the kernel's `/rule create|amend|retire` command needs `cmd:rule`, the Rule Steward's by default since 0.130.0. The same grant lets a person stop on, acknowledge or settle a commit break (§17).

The order a new rule is made in:

```mermaid
flowchart TD
  A["create rules/domains/prefix-DOMAIN-summary.md"] --> B["register it in rules/domains/domains.md"]
  B --> C["catalyst id next-rule doc-prefix DOMAIN"]
  C --> D["write the rule heading in its rule document"]
  D --> E["list the ID in rules/rules.md (INV-8)"]
  C -. "domain not registered: exit 1" .-> A
```

---

## 11. Artifacts, entity types (ETDs) and IDs

- Kernel types (`framework/kernel/entities/`):

  | Prefix | Folder | States (closed) |
  |---|---|---|
  | `ANALYSIS` | `analyses/` | Extracting, Reconciling, Deciding, **Closed**, **Abandoned** |
  | `RECON` | `reconciliations/` | Open, Under Review, **Resolved-Accepted**, **Resolved-Accepted-with-Edits**, **Resolved-Rejected**, **Closed** |
  | `WORKFLOW` | `workflows/` | Draft, Active, **Deprecated** |

The `ANALYSIS-` lifecycle as `scripts/catalyst/analysis.py` moves it (`catalyst analysis <verb>`):

```mermaid
stateDiagram-v2
  [*] --> Extracting: analysis start
  Extracting --> Reconciling: analysis diff
  Reconciling --> Reconciling: analysis diff
  Reconciling --> Deciding: analysis reconcile
  Deciding --> Closed: analysis close
  Extracting --> Abandoned: analysis abandon
  Reconciling --> Abandoned: analysis abandon
  Deciding --> Abandoned: analysis abandon
  Closed --> [*]
  Abandoned --> [*]
```

A `RECON-` case moves through `catalyst reconcile <case> <verb>` (`scripts/catalyst/edit.py`); a closed case is final:

```mermaid
stateDiagram-v2
  state "Under Review" as UnderReview
  state "Resolved-Accepted" as Accepted
  state "Resolved-Accepted-with-Edits" as AcceptedEdits
  state "Resolved-Rejected" as Rejected
  [*] --> Open
  Open --> UnderReview: propose
  UnderReview --> UnderReview: propose
  Open --> Accepted: accept
  UnderReview --> Accepted: accept
  Open --> AcceptedEdits: accept-with-edits
  UnderReview --> AcceptedEdits: accept-with-edits
  Open --> Rejected: reject
  UnderReview --> Rejected: reject
  Accepted --> Closed: close
  AcceptedEdits --> Closed: close
  Rejected --> Closed: close
  Open --> Closed: close, the author withdraws a proposal
  UnderReview --> Closed: close, the author withdraws a proposal
  Closed --> [*]
```

Who may use which reconcile verb depends on the signer's `reconcile:` grant (INV-21):

```mermaid
flowchart TD
  V["catalyst reconcile case verb"] --> W{"the author closing their own open proposal?"}
  W -- "yes" --> OK["allowed"]
  W -- "no" --> L{"signer's reconcile level"}
  L -- "full" --> OK
  L -- "propose" --> P{"verb is propose?"}
  P -- "yes" --> OK
  P -- "no" --> X["refused: needs full"]
  L -- "none" --> X2["refused: no reconciliation rights"]
```

- Module types: the SE module seeds 8 folders (observed): `requirements/`, `steps/`, `tests/`, `features/`, `decisions/`, `development/bugs/`, `development/house-keeping/`, `development/roadmaps/`. Its prefixes include `REQ`, `STEP`, `TEST`, `FEAT`, `ADR`, `BUG`, `HK`, `RM`. Its tiers: a feature is a REQ with STEPs, a fix is a BUG against the rule it restores, and a chore has no artifact (law SE-L1).
- **ETD fields**: `id_prefix`, `name`, `plural_name`, `folder`, `location`, `naming` (`per-file` or `free-form` table rows), `grounding` (`required` / `inherited` / `none`), `grounding_field`, `fields[]` (`kind`, `required`, `allowed_values`, `target_type`, `backref`, `required_when_closed`), and `workflow` (`initial`, `states`, `closed_states`, `transitions`, `guards`). Schema: `framework/kernel/schemas/entity-type-definition.schema.json`.
- **Guards** (`MODULE-SPECIFICATION.md` §3.3, §4): per state, the conditions entering it requires: `children_closed: <field>`, `nonempty: <field>`, `section_written: <heading>`, `holds: <condition>`, and, since 0.133.0, `subsections_have: <section> / <label>` (every `###` subsection of `## <section>` carries a `- **<label>**:` item holding a link or a code span; a section with no subsection passes), and, since 0.144.0, `children_status: <field> / <status>[, <status>]` (every artifact the field cites has one of these statuses, where `children_closed` takes any closed one). Since 0.133.0 any guard may end with ` since <YYYY-MM-DD>`: `status set` applies it as before, while `catalyst check` skips it for an artifact whose journal shows it entered the state before that date, or never records it entering it, so a guard a module adds later does not flag work closed before it existed. `status set` refuses while a guard fails (`--force` overrides, journaled); `check` warns about an artifact already in a guarded state that fails one, and since 0.133.0 reports every malformed guard (unknown condition, a `since` that is not a date, a `subsections_have` without ` / `) as an error. SE 4.2.0 uses both on a requirement's `Completed` (`- **Tests**:` per functional requirement, since 2026-12-10).
- **Entity file**: `<PREFIX>-NNNNNN-<summary>.md`, with its fields in a `| **Field** | value |` table, an H1 title, and a `Signed-off-by` field naming a known signer.
- **IDs** (`ids.py`, INV-26, rr-META-020):
  - entity `<PREFIX>-NNNNNN-<userid>`: NNNNNN is global within the type, never reused, and one above the highest ever seen in files, index rows and table rows;
  - rule `<doc-prefix>-<DOMAIN>-NNNNNN-<userid>`;
  - the short form `<PREFIX>-NNNNNN` is accepted in commit messages.

  `catalyst id next <PREFIX>` prints the next ID (e.g. `REQ-000001-<userid>`). High-water marks are cached in `.git/catalyst/ids.json` under the allocation lock.
- **Indexes** `<folder>/<folder>.md` are generated (`catalyst index regen`, `--check`) and must never be hand-edited (L6). Shared criteria union-merge them, then regenerate.
- **Derived fields** (backrefs) are written by `new`/`link`, checked by `check` (`derived` error) and repaired by `catalyst repair derived`.

---

## 12. Identity and signing (catalyst-users, Keycloak)

Design 28/29, `scripts/catalyst/provider.py`, INV-16, `FORMAT.md` §6.

**The model.** A criterion holds **no user or role registry**. `IAM/identity.json` points at a catalyst-users provider:

```json
{"provider": "keycloak", "issuer": "http://localhost:8080/realms/catalyst"}
```

Optional keys are `client`, the public device-grant client (default `catalyst-cli`), and `catalyst_client`, the client whose roles carry the grants (default `catalyst`). Since kernel 0.120.0 the pointer has **one shape**, the `issuer` (BUG-000057): a pointer that still names its provider by `url` + `realm` (as `init` once copied it from catalyst-users' settings) is read as its issuer, `check` warns about it, and `catalyst migrate --apply` rewrites it (migration 0.120.0). Providers are compared by their **canonical issuer** (`canonical_issuer`: a loopback host — `localhost`, `127.0.0.1`, `::1` — is `localhost`, no trailing `/`). `static` is a test-only provider: it is refused unless `CATALYST_ALLOW_STATIC_IDENTITY=1`, and `check` warns about it.

**Who signs** (`provider.verify`):

1. The person logged in with `catalyst identity login [--issuer <url>]`. This is an OIDC device flow: the CLI shows a URL and code, and the user approves in a browser; since 0.120.0, `identity login --password` is a password login through the provider's password client (REQ-000107), the password taken from `--password-command`, else one line of standard input, else asked without echo, never an argument. Tokens are kept per provider (its canonical issuer and client), owner-only: when this machine's catalyst-users is set up for the same provider and login client, in **catalyst-users' own credentials file**, so one login serves both tools and a logout from either ends both (REQ-000108); otherwise in `$CATALYST_HOME/identity/<key>.json`. A token file kept under the pre-0.120.0 `url` shape is no longer read: log in once more. Each signature refreshes the token and reads userinfo.
2. Otherwise, the machine's **system account**. catalyst-users `setup` records an admin `username` and a `password_command` (e.g. a keychain read) in `$CATALYST_HOME/users/IAM/settings.json`. When those settings name the **same provider** — compared by canonical issuer since 0.120.0, so another spelling of the same host matches (BUG-000058, catalyst-users' `system_pointer`) — catalyst signs as that account with a password grant, reached at the pointer's spelling, and says so on stderr (`catalyst: no one is logged in: signing as the system account <user>`). `catalyst hook start` says once per session when no one is logged in and who would sign, the system account or nobody (REQ-000109). Since 0.122.0 (BUG-000059), when a person's session has lapsed, the verb and `hook start` name whose session lapsed and that the system account signs instead.
3. Otherwise there is **no verified identity**: nothing is signed, and the writing verb fails and points to `catalyst identity login`. Read verbs still work. git config is never used to guess identity. `--as <name>` can only name the verified identity itself. `journal adopt` keeps the git author only as `commit_author`.

The device flow of `catalyst identity login` (RFC 8628):

```mermaid
sequenceDiagram
  actor P as Person
  participant CLI as catalyst identity login
  participant KC as Keycloak issuer
  participant B as Browser
  P->>CLI: catalyst identity login --issuer url
  CLI->>KC: device authorization, client catalyst-cli
  KC-->>CLI: user code and verification URL
  CLI-->>P: shows the URL and the code
  P->>B: opens the URL
  B->>KC: approves the code
  CLI->>KC: polls for the token
  KC-->>CLI: tokens
  CLI->>CLI: stores the tokens per provider, owner-only<br/>(catalyst-users' credentials file when shared)
```

The three cases above as a decision, followed by the grant check every writing verb makes:

```mermaid
flowchart TD
  W["a writing verb"] --> L{"a person logged in<br/>with catalyst identity login?"}
  L -- "yes" --> V["refresh the token, read userinfo"]
  V --> G
  L -- "no" --> SA{"catalyst-users settings name a system account<br/>for the same issuer?"}
  SA -- "yes" --> SS["password grant: signs as the system account,<br/>says so on stderr"]
  SS --> G
  SA -- "no" --> R["no verified identity: nothing signed,<br/>the verb fails and points to catalyst identity login"]
  G{"grants allow the command?<br/>cmd:command or cmd:*"} -- "yes" --> OK["sign, write, journal"]
  G -- "no" --> RF["refused, or a warning with role_check = warn"]
```

**Single-user criteria** (since 0.126.0, fw-IDENTITY-000016, ADR-000050). `catalyst init --mode duke|duchess|jōshi` (or `identity single` on an existing criterion, run by an admin of it) makes a criterion that needs no catalyst-users: `IAM/identity.json` names the provider `jōshi`, the one person's ledger identity (`signer`, issuer `urn:catalyst:jōshi`), a `binding` to the OS account (its uid where the system has one) and a hash of the machine id, `since`, and the `previous` multi-user pointer. The jōshi is verified by the operating system, holds every grant, and their own approvals and acceptances count, marked `single_user_assent` (law L4). `identity rebind` ties the jōshi to another account or machine (journaled, both named); `identity multi` moves the criterion to catalyst-users, the jōshi keeping their userid (a ledger line may carry `succeeds`). `check` refuses any journal entry or ledger line by someone else after `since` (`FORMAT.md` §6). Read from the sources, not observed.

**Grants** come from the provider's token: `cmd:<command>`, `cmd:*`, and `reconcile:full|propose` (none → `none`). A role's name grants nothing. A person whom catalyst-users lists as administering the criterion (`administers` contains `project_name`) gets the Criterion Admin grants and `reconcile:full` in that criterion only. A writing verb refuses a signer whose grants do not allow its command; `role_check = "warn"` turns the refusal into a warning. Since 0.120.0 (BUG-000050) every writing verb checks the grant **of the command its change is for**: its own §4 command when the deployment composes one, else the command it serves (`create`; `status` for `approve`; `share` for `landing init`; `reconcile` for `propose` and `reconcile`). Before, `id next|next-rule`, `approve`, `propose`, `reconcile`, `repair derived` and `landing init` checked none, and `rename`, `edit`, `link`, `unlink` were checked as `create`. `share create` and `criterion create|join` sign as the verified identity (BUG-000049). Since 0.122.0 a type whose module declares `created_by: /<command>` is created only through that command (`catalyst new <PREFIX> --command /<command>`), whose grant also allows the creation; with `created_by_exclusive: true` (0.124.0) that command's grant (or `cmd:*`) is the only one that does.

**Roles** (since 0.130.0, fw-IDENTITY-000020): each role belongs to its owner. The kernel's roles template holds only the overarching roles (Contributor, Rule Steward, Release Manager, Observer, Admin, Criterion Admin), granting only kernel commands; each module declares its own. `catalyst role document` prints the document to give `catalyst-users roles provision`, and `check` warns when a role in a criterion's roles template is held outside its owner.

**Signers ledger.** An identity's first signature appends `{"userid","iss","sub","username","name","first_signed"}` to `IAM/signers.jsonl`. This is journaled, append-only and union-merged. The person is (`iss`, `sub`), with `iss` compared as a canonical issuer since 0.120.0: one person signing in at `localhost` and at `127.0.0.1` keeps one line and one userid (no line is rewritten). The `username` becomes the journal `actor`.

**Snapshot.** The verified identity (username, name, groups, roles, grants) is written to `$CATALYST_HOME/identity/<key>.snapshot.json` with a content hash. If the snapshot has been edited, it is discarded and the person re-authenticated. Role changes in the provider are seen at the next signature.

An identity's first signature in a criterion, then every later one:

```mermaid
sequenceDiagram
  participant Verb as writing verb
  participant Prov as provider.py
  participant CU as catalyst-users core
  participant IdP as identity provider
  participant Crit as criterion
  Verb->>Prov: who signs?
  Prov->>CU: verify the token
  CU->>IdP: refresh, userinfo
  IdP-->>CU: username, name, groups, roles, grants
  Prov->>Prov: write identity/key.snapshot.json with a content hash
  alt first signature of this identity
    Prov->>Crit: append to IAM/signers.jsonl (userid drawn, iss, sub)
  end
  Prov-->>Verb: signer, its userid, its grants
```

**Provisioning (catalyst-users side, for orientation).**

- `catalyst-users setup` creates the realm `catalyst`, the admin, the criterion group `criteria/<name>/admins`, and the settings.
- `catalyst-users roles provision keycloak/catalyst-roles.json` gives roles their `cmd:` grants; since catalyst-users 0.12.0, given the output of `catalyst role document`, `--exact` takes each owned role back to exactly the document's grants and `--criterion <name>` creates the criterion's role groups.
- `catalyst-users criteria add <name> --admin <user>`.

Keycloak 26.4.0 runs via `docker compose up -d` in `cantica-tech/catalyst-users` on `127.0.0.1:8080`. Since kernel 0.127.0 `catalyst identity start [--dir <checkout>] [--issuer <url>] [--wait <s>] [--last]` runs that `docker compose up -d`, waits for the realm, and logs every start in `$CATALYST_HOME/services/catalyst-users/logs/runs.log`; it needs no deployment.

**Kernel CLI verbs:** `identity configure|login [--password]|logout|whoami|status|single|multi|rebind|start|link`. `identity status` reports `session` (`active`, `refreshable`, `expired`, `none`; 0.122.0) and, when the provider is reachable, whether it confirms the login (`verified`; 0.123.0). `user …` and `role …` refuse, pointing to catalyst-users (their options and `spec/user|role.schema.json` are gone since 0.120.0); `role document` is the one answer (0.123.0).

---

## 13. The journal: shards, entries, pins, verify, adopt, redact

- **Shards**: `development/journal/<actor>@<machine>/<period>.jsonl`; the period is a day by default since 0.136.0 (a month before) or what this machine's `rotation.journal.period` says. A closed shard becomes `<shard>.jsonl.zip`, never deleted and still read, once the deployment and its shared branch are both on 0.136.0 or later; an older kernel cannot read one. `<actor>` is the lowercased signer username with any run of characters outside `[a-z0-9._-]` replaced by `-`. `<machine>` is the content of `$CATALYST_HOME/machine`. Two people, or one person on two machines, never write the same file, so a shared criterion merges without conflicts. Pre-0.50 deployments also have `development/journal.jsonl`, which is read and never written.
- **Order**: causal. Each shard keeps its own order; the next entry is the earliest one whose files all start from their state so far; timestamps only break ties. Entries are referred to as `<source>:<line>`.
- **Lock**: `journal append` and `adopt` hold the criterion's journal lock (a file in `.git/`) from reading the last states until the write.
- **Entry** (observed install entry, abridged):

  ```json
  {"timestamp":"2026-10-31T09:55:06Z","actor":"<user>","command":"catalyst init","action":"create",
   "artifact":"deployment of shop","targets":[],
   "intent":["Install catalyst (kernel 0.119.2, module software-engineering 3.4.1) into shop, on the user's explicit request (INV-2)."],
   "files":[{"path":"catalyst.toml","before":null,"after":"4217ec9a…"},
            {"path":".criterion/CODE-OF-CONDUCT.md","before":"126f028b…","after":"126f028b…"}, …],
   "writer":"catalyst/0.119.2","via":"agent"}
  ```

  Required fields: timestamp, actor, command, action (`create|update|close|retire|status-change|sync`, plus `redact`, and since 0.126.0 `signal` and `settle` for commit signals, `scripts/catalyst/journal.py` `ACTIONS`), artifact, targets, intent (≥1), files. Since 0.122.0 the timestamp is stamped when the entry is written, under the journal lock (BUG-000061). Optional: `writer`, `tier`, `via` (`agent|person|server`, from 0.116.0), `origin: "manual"` + `commit` (adopted), `files[].superseded`, and `redacted` (redaction tombstone). Since 0.139.0 (REQ-000144, REQ-000145):
  - `role_ids`: the ids of the installed roles the signer held, as the identity provider said. A shared journal keeps them for good;
  - `authors`, on a merge's entry: everyone whose text is in a merged version. None of them can approve it;
  - `versions`, on a merge's entry: the three versions (`base`, `shared`, `incoming`) of each file both sides changed;
  - `stopped`, with the action `conflict`: the files on which a push, pull or landing stopped, written once per set of versions;
  - `contested`, on a merge's entry (since 0.141.0): each part that was asked about, with `shared` or the case that disputes it.
- **Paths** are relative to the project root. `.criterion/<p>` is hashed into the criterion repository; anything else is hashed into the product repository (`git hash-object -w`).
- **Pins**: every referenced blob is kept reachable under `refs/catalyst/journal` in the repository it was hashed into, so `git gc` never prunes it. The product repository therefore gains objects and one ref (no commit, no branch). `journal pin --share` merges and pushes the pin ref. `share push` shares the criterion pins itself.
- **verify** (`catalyst journal verify`, part of `check`): checks required fields, timestamp order, the hash chain (`before` = previous `after`), blob presence, pinning, and unjournaled edits. Problems are errors for CLI-written entries and warnings for legacy entries (`--legacy` lists them).
- **Unrecorded changes**: a non-merge product commit after `journal_since` that changes a file to a blob its journal chain does not reach. Detection uses content, never clocks. It is a warning under 1.0-rc and an error at 1.0 or with `strict_journal`. It is resolved by `catalyst journal adopt <rev|A..B> --intent …` (entry with `command: "/adopt"`, `origin: manual`) or by reverting. It is reported by `unrecorded`, `check`, `trace` and the commit-msg hook. Since 0.126.0 a hand commit carrying the commit hook's commit-note is onboarded by the source's monitor instead (`catalyst monitor --branch <b>`, a Criterion Admin's, an Admin's or the jōshi's): it adopts each commit and journals a `signal` entry with its trailers. Since 0.132.2 `check`, `trace` and `unrecorded` report such a commit as waiting for the monitor (always a warning; `unrecorded --strict` still fails on it), and `unrecorded --json` gains `waits_for_monitor`. `unrecorded --strict` fails on any unrecorded commit whatever the format (0.122.0).
- **restore**: `catalyst journal restore <ISO timestamp> <empty dir>` materialises every journaled file as of that time into a side directory. It never touches the live tree.
- **redact** (decision A5): `catalyst journal redact <blob>… --intent` writes a tombstone entry and takes the blobs out of the pins (rewriting the pin ref without history). The history still holds them until the owner runs `git filter-repo`. Rotate secrets first.

How an unrecorded change is found and resolved:

```mermaid
flowchart TD
  C["non-merge product commit after journal_since"] --> Q{"does the journal chain reach every blob<br/>the commit changes a file to?"}
  Q -- "yes" --> OK["recorded"]
  Q -- "no" --> N{"message carries the hook's<br/>Catalyst-Note?"}
  N -- "yes" --> Mon["waits for the source's monitor<br/>catalyst monitor --branch b: adopt + signal entry"]
  N -- "no" --> U["unrecorded change<br/>warning under 1.0-rc, error at 1.0 or with strict_journal"]
  U --> A["catalyst journal adopt rev --intent<br/>command /adopt, origin manual"]
  U --> Rv["revert"]
```

Where a journaled file's blobs go, and how the pins leave the machine:

```mermaid
flowchart LR
  E["journal entry<br/>files: before and after"] --> P{"path starts with .criterion/?"}
  P -- "yes" --> CR["hashed into the criterion repository"]
  P -- "no" --> PR["hashed into the product repository<br/>git hash-object -w"]
  CR --> CPin["kept under refs/catalyst/journal"]
  PR --> PPin["kept under refs/catalyst/journal"]
  CPin -- "share push" --> CRem["criterion remote"]
  PPin -- "journal pin --share" --> PRem["product remote"]
```

---

## 14. The signers ledger and the deployment ledger

- **Signers ledger** (`IAM/signers.jsonl`): see §12. It is structure-checked: each line is JSON with `userid`, `iss`, `sub` and `username`, a userid names a single identity, and no line the journal recorded may change. Deployments migrated from kernel 0.105 keep `IAM/users/users.retired.json` and `roles.retired.json` for history. `catalyst identity link <user>` lets a person claim their pre-0.106 userid once.
- **Deployment ledger** (`.ledger/<task>.todo.md`, from `framework/kernel/templates/ledger.template.md`): an agent-side checklist for long tasks (install, sync, analysis). Items are `[ ] pending`, `[x]` or `[!] blocked: <reason>`. The agent re-grounds every 5 items and after context compaction (`BOOTSTRAP.md` §3). If a project `.criterion/` holds **only** `.ledger/`, `catalyst init` moves it into the criterion; anything else in `.criterion` makes `init` refuse.

---

## 15. Sharing: drivers, the criterion repository, branch, CI gate, `repoed`

**Drivers** (`store.py`, `catalyst share …`):

| Driver | When | Behaviour |
|---|---|---|
| `local` | default, not shared | `pull`/`push` explain how to share |
| `git` | criterion has a remote or `catalyst_repo_url` is set | criterion repository + pull requests (below) |
| `serve` | `share = "serve"` + `share_url` | a `catalyst serve` HTTP server (SQLite, `127.0.0.1:8765`, TLS left to a reverse proxy) applies pushes all-or-nothing and lands accepted batches into git per the landing policy |

**git model** (INV-18, `criterion.py`):

- `catalyst share create <url> [--branch criterion] [--protect] --yes` publishes the local criterion. It sets `origin`, writes `.gitattributes` (union merge for the journal, signers ledger and generated indexes), `.github/workflows/catalyst.yml` and `bin/catalyst.pyz.sha256`, pushes the shared branch, and records the repository's `url` and `branch` in `[criterion]` of `catalyst.toml` (before 0.140.0 `catalyst_repo_url` and `criterion_branch`; `repoed = true` too before 0.139.0). That change is **staged in the product, not committed**, and journaled. The remote repository must already exist (create it on GitHub first). Without `--yes` the command prints the plan and exits 3 (observed: `publish this criterion to <url> (shared branch criterion)`, exit 3).
- `catalyst share push -m <msg> [--yes]` (alias `criterion push`):
  1. commit on a topic branch `<git_username>/<UTC timestamp>`;
  2. fetch the other contributors' pins;
  3. rebase onto the shared branch, merging what both sides changed part by part (below);
  4. regenerate indexes and journal the merge result;
  5. run `check` and `integrity`;
  6. push with a lease;
  7. share the pins;
  8. open a PR with `gh`.

  **Merge by part** (since 0.141.0, ADR-000053, `part_merge.py`, `shared_merge.py`): an entity or a rule document both sides changed is merged part by part. A part is the title, a field, a section or a rule. The result is the same whichever side landed first, on both drivers and for a server's landings:
  - a part one side changed lands;
  - a part both changed to different values is **contested**. The shared version stands, and the person whose version has not landed is asked: nothing is published, exit `3`. They keep the shared one (`--take-shared <code>`) or dispute it (`--dispute <code>`), which opens a `RECON-` case holding both. An agent never answers for them (L4). A server's landing has nobody to ask, so it opens the case itself;
  - what the parts do not cover (`IAM/`, templates, a file one side removed) still stops the push, for a human to resolve.

  **Fine alone, wrong together** (since 0.141.0, `combination.py`, `combined.py`): after a merge, catalyst looks for a problem that neither side had alone, such as a rule retired while someone else files a bug citing it. Both changes land, and a `RECON-` case names them. An error is not landed: the check that follows refuses it. Two pull requests merged one after the other are looked at once they landed: `share pull` tells of a clash, and the next push of whoever landed second opens the case. A squashed or rebased pull request leaves no merge to look at.

  Since 0.139.0 (REQ-000144), what catalyst generates never counts as one: indexes, fields derived from other entities' references and the signers ledger merge by what each side added and removed, here and on the `serve` driver. The exception is a derived field of an entity whose `Status` the other side changed: a person settles it.
- `share pull` / `criterion sync` fast-forward to the shared branch. They refuse while unpublished local work exists.
- `share join` / `catalyst open` clones the criterion named in `catalyst.toml` into the home store on a new machine.
- `criterion protect --yes` sets GitHub branch protection on the shared branch: PRs required, the `catalyst` check required (strict), no force-push, no deletion.
- **Criterion CI gate** (`.github/workflows/catalyst.yml`):
  - it runs on `pull_request_target` and push to `criterion`;
  - it checks out the **base** branch as `gate/` and verifies `gate/bin/catalyst.pyz` against `bin/catalyst.pyz.sha256`;
  - it checks out the PR merge result as `change/` (data only) and fetches `refs/catalyst/journal`;
  - it runs `gate/bin/catalyst.pyz --working-copy . check` and `criterion integrity`;
  - after a merge (since 0.141.0) it runs `criterion combined`, which warns of what two pull requests made wrong together and never fails the run.

The steps of `share push`, with its three ways out:

```mermaid
flowchart TD
  A["catalyst share push -m msg"] --> Y{"--yes?"}
  Y -- "no" --> P["print the plan, exit 3"]
  Y -- "yes" --> S1["commit on topic branch git_username/UTC timestamp"]
  S1 --> S2["fetch the other contributors' pins"]
  S2 --> S3["rebase onto the shared branch"]
  S3 -- "a part both changed" --> Q["exit 3, nothing pushed:<br/>--take-shared or --dispute"]
  Q -- "answered" --> S3
  S3 -- "a file with no parts" --> Ab["abort, nothing pushed:<br/>a human resolves it"]
  S3 --> S4["regenerate indexes, journal the merge result"]
  S4 --> S5["check and integrity"]
  S5 --> S6["push with a lease"]
  S6 --> S7["share the pins"]
  S7 --> S8["open a PR with gh"]
```

  A PR therefore cannot change its own gate. It needs Python 3.13 on the runner and nothing else.

- **The merge table** (since 0.139.0, ADR-000053, `merge_table.py`): which role decides each part of an entity (its title, a field, a section) and which may write it. Three sources, the later replacing a line of the earlier:
  1. the kernel: the Rule Steward decides rules and domains, an admin `IAM/` and every part no line covers, a type's workflow its `Status`;
  2. the module's `merge` in `module.yaml`, for its own types and by its own roles (law L9);
  3. the criterion's `IAM/merge.json`, which may name any installed role, but cannot change who decides `IAM/`.

  `check` and `module audit` report a malformed line, or one naming an unknown type, field or role. **The table settles no merge**: `catalyst merge report` replays the journal and says what it would have decided. Since 0.141.0 it also says who was asked about a part, and which case holds both versions.

  **It decides who changes a part once an admin turns it on** (since 0.142.0, `catalyst merge on`, REQ-000149; off by default):
  - The lines agreed to are kept in `IAM/merge.json` (`in_force`). A line that changes later decides nothing until an admin agrees again.
  - Who decides a part changes it, and who writes it proposes, both without the `create` grant. Anyone else's change to it waits as a proposal, or is refused.
  - A proposal is decided by whoever decides every part it changes, or by an admin (`proposals.py`). A `full` level alone no longer decides such a part.
  - What was changed by hand is checked when it is published (`by_hand.py`); a server checks again. Through git alone the check is advice.

- **Product CI** may clone the criterion into a temporary `CATALYST_HOME` and run `catalyst.pyz trace <range>` (`CLI.md`). A private criterion needs a deploy key or token.
- **Landing policy** (`IAM/landing.json`, kernel `standard` when absent; `catalyst landing init --policy standard|open|reviewed|host`) decides grouping, review and merge for changes landing through a server.
- **Repository providers and pull-request gates** (since 0.126.0, design 35, fw-STRUCTURE-000030, 000031). GitHub, GitLab and Forgejo are reached through one interface (`scripts/catalyst/providers/`), plain git without one. Since 0.132.0 `catalyst init` proposes the product's and the criterion's providers (`--provider`, `--criterion-provider`, `--*-api` for a self-hosted server; default `origin`'s public host, else the machine profile's choice from `catalyst setup`, else plain git) and three gates, each `on` unless turned off:
  1. `--gate-criterion-prs`: the criterion's changes land through pull requests (off writes `pull_requests: false` into `IAM/landing.json`, a criterion that lands without them);
  2. `--gate-merge-moves`: a merged product pull request proposes the moves the module's `propose` rules give (e.g. SE: STEP `done`, BUG `Fixed`); the artifact's owner confirms, or declines with `catalyst gate --decline`;
  3. `--gate-merge-checks`: `catalyst gate <range>` fails a range whose commits break the module's block rules (e.g. SE: every commit cites an artifact, none already finished).

  Gates 2 and 3 turned off list the module's default rule ids in `IAM/gates.json` `pull_requests.off`. `catalyst gate --protect --yes` makes the gate a required check (`catalyst-gate`) on the product's main branch through its provider; since 0.131.0 it no longer requires an up-to-date branch unless `--up-to-date`. A break acknowledged in a commit (`Catalyst-Ack:`) still fails the gate until a holder of the rule grant settles it (`catalyst signal settle <commit> --how rule|dismiss`, 0.132.1). `catalyst setup --repository hosted|local|git [--yes]` records the machine's default in `$CATALYST_HOME/profile.toml`; `local` starts Forgejo 17.0.2 in Docker (`catalyst-forgejo`, port 3000). Read from `CHANGELOG.md`, `CLI.md` and `--help`, not observed.

The criterion CI gate:

```mermaid
flowchart TD
  Ev["pull_request_target, or push to criterion"] --> Gate["check out the base branch as gate/"]
  Gate --> V{"gate/bin/catalyst.pyz matches<br/>bin/catalyst.pyz.sha256?"}
  V -- "no" --> F["gate fails"]
  V -- "yes" --> Ch["check out the PR merge result as change/, data only<br/>fetch refs/catalyst/journal"]
  Ch --> Run["gate/bin/catalyst.pyz --working-copy . check<br/>criterion integrity"]
  Run --> St["status catalyst<br/>required by criterion protect"]
```

---

## 16. Runtimes, the launcher and the per-criterion `.venv`

(`runtime.py`, ADR-010 §6, decision "uv venv per criterion".)

- **Runtime**: `$CATALYST_HOME/runtimes/<version>/`, one per CLI build. It is created with `uv venv --relocatable --python 3.13` when `uv` is on PATH, else `python -m venv`. Since 0.144.1 (BUG-000119) its `site-packages/` holds `catalyst.pyz`, the same code unpacked and compiled once in `catalyst-app/`, and `catalyst.pth`, which names that folder, so `python -m catalyst` runs the compiled code. Up to 0.144.0 `catalyst.pth` named the zipapp, and every command compiled all of catalyst again, because Python keeps nothing it compiles from a zip. Nothing is pip-installed or activated.
- **Criterion `.venv`**: a copy of the matching runtime inside the criterion (git-ignored), with a `catalyst-version` marker. Several criteria pinned to different versions run side by side.
- **Launcher** `$CATALYST_HOME/bin/catalyst` (stdlib script, any Python 3):
  - it walks up from `$PWD` to a `catalyst.toml` (or legacy `*.catalyst`) and execs `<criterion>/.venv/bin/python -m catalyst …`;
  - for a legacy deployment it execs `.criterion/bin/catalyst.pyz`;
  - outside any project, and **always for `mcp`**, it runs the newest installed runtime (highest X.Y.Z, then most recent build);
  - if none exists, it fails with `no runtime installed (catalyst runtime install)`.
- **Who fills them**:
  - `init` (unless `--no-runtime`);
  - `catalyst runtime install`;
  - `catalyst open` (refills when the marker differs from the vendored CLI's version; observed on 0.119.2: init wrote `0.119.2`, and `open` then refilled it as `0.119.2+gd5e2a1bea451`, creating a second runtime dir — since 0.120.0 `init` labels the runtime as `open` does, BUG-000055);
  - `sync apply` (brings `.venv` to the newly vendored CLI).
- **Who empties them** (since 0.120.0, REQ-000104): `catalyst runtime prune` lists the runtimes no criterion in the home uses, and the space they take; with `--yes` it removes them and any half-built runtime. It keeps the versions the home's criteria carry in their `.venv`, the running catalyst's and the newest.
- Since 0.120.0 every `catalyst.pyz` carries its `framework/kernel`, so `init` runs from the launcher with no checkout and no `--kernel` (REQ-000106), and vendors the `catalyst.pyz` it runs from.
- Observed: uv picked a system Python 3.14 in the sandbox.

The launcher's choice, as a decision:

```mermaid
flowchart TD
  L["$CATALYST_HOME/bin/catalyst args"] --> M{"command is mcp?"}
  M -- "yes" --> N["newest installed runtime<br/>highest X.Y.Z, then most recent build"]
  M -- "no" --> W{"walking up from PWD finds"}
  W -- "catalyst.toml" --> V["exec criterion/.venv/bin/python -m catalyst"]
  W -- "legacy *.catalyst" --> Lg["exec .criterion/bin/catalyst.pyz"]
  W -- "nothing" --> N
  N --> Any{"a runtime installed?"}
  Any -- "no" --> F["fail: no runtime installed"]
  Any -- "yes" --> Ex["run it"]
```

---

## 17. Agents: hooks (start/stop, ADR-002), the MCP server, adapters

**Principle**: agents are wired once per machine **at user level**, never in the project (migration 0.49.0). `catalyst agent install|uninstall|status <agent>` handles this:

| Agent | What `install` writes |
|---|---|
| `claude-code` | `claude mcp add --scope user catalyst -- $CATALYST_HOME/bin/catalyst mcp` (into `~/.claude.json`); `~/.claude/settings.json` `hooks.Stop` = `catalyst hook stop`, `hooks.SessionStart` = `catalyst hook start --quiet`, `hooks.PostToolUse` = `catalyst hook edit` (0.138.0; after shell commands too, with `hooks.PostToolUseFailure`, 0.144.0) |
| `copilot` | `~/.copilot/mcp-config.json`, `~/.copilot/hooks/catalyst.json` (`sessionStart`, `agentStop` and, since 0.144.0, `postToolUse`; also read by VS Code's agent) |
| `vscode` | user-profile `mcp.json` |
| `cursor` | `~/.cursor/mcp.json`, `hooks.json` |
| `codex` | `[mcp_servers.catalyst]` in `~/.codex/config.toml`; `$CODEX_HOME/hooks.json` (else `~/.codex`) with the Stop hook and, since 0.120.0, the session-start hook `catalyst hook start --quiet` (BUG-000048) |
| `gemini` | `~/.gemini/settings.json` (MCP + `AfterAgent` hook) |
| `qwen`, `junie`, `devin` | MCP server plus `SessionStart` (`hook start --format json`) and `Stop` (`hook stop`) hooks in Claude Code's shape: `~/.qwen/settings.json`; `~/.junie/mcp/mcp.json` + `~/.junie/config.json`; `~/.config/devin/mcp_config.json` + `config.json` (since 0.128.0) |
| `vibe`, `grok`, `kimi` | Mistral Vibe: `config.toml` and `hooks.toml` in `$VIBE_HOME` (else `~/.vibe`; `hook start --format vibe`); Grok Build: `[mcp_servers]` in `~/.grok/config.toml`, hooks in `~/.grok/hooks/catalyst.json`; Kimi Code: `~/.kimi-code/mcp.json`, hooks in `~/.kimi-code/config.toml` (since 0.128.0) |
| `kiro`, `antigravity`, `amp`, `cline`, `augment`, `zed` | the MCP server only (their hooks cannot block a turn, or are not documented): `~/.kiro/settings/mcp.json`, `~/.gemini/config/mcp_config.json`, `~/.config/amp/settings.json`, Cline's `cline_mcp_settings.json`, `~/.augment/settings.json`, `~/.config/zed/settings.json` `context_servers` (since 0.128.0) |

Only catalyst's entries change (they are recognised by the launcher path, in JSON and TOML files alike). A file that holds something of the user's is backed up once as `<file>.before-catalyst`; one catalyst created never is, and `uninstall` removes it and the directories it leaves empty, so install then uninstall leaves a machine as it was (since 0.129.0, BUG-000068). A non-JSON file is left alone and the snippet is printed. If `claude` is not on PATH, the MCP command to run by hand is printed. Observed: `install` then `status` shows `claude-code installed hooks.Stop yes, hooks.SessionStart yes, mcp (user scope) yes`, and `uninstall` cleared both.

`agents/claude-code/plugin` is the same wiring as a Claude Code plugin (`plugin.json` with `mcpServers.catalyst` and the three hooks); since 0.120.0 it runs the launcher in `$CATALYST_HOME/bin` (default `~/.catalyst/bin`). The `${CATALYST_HOME}` expansion in the plugin's arguments was not verified live.

**`catalyst hook start`** (session start):

- It prints the `catalyst open` report (no network, no change) and the laws: kernel and module brief up to the marker, and (since 0.129.0) each installed guide's globs.
- `--format text|json|cursor|vibe` adapts the output (plain text for Claude Code; `additionalContext` JSON for Codex, Copilot, Gemini and the Claude-shaped agents; Cursor's; Mistral Vibe's `hook_specific_output.additional_context`).
- When the hook input carries `session_id` (also `sessionId` or `conversation_id`), it records the current `check` failures as the session **baseline** in `<criterion>/.git/catalyst/sessions/<id>.json`. Observed: `s1.json`.
- `--quiet` records only. It is used for Claude Code, whose laws come via the MCP server's instructions.
- It always exits 0.

**`catalyst hook stop`** (end of turn):

- It runs the same pass as `check`.
- **ADR-002**: a failure present in the session's baseline is reported but does not block; only new failures block (exit 2). With no session id, every failure blocks; with no baseline (a session that started in another project) older failures block too, but since 0.144.1 not another session's files.
- A new unjournaled file is charged to the session recorded as writing it (0.138.0, 0.144.0): see [30 §4.5](30-cli-catalyst.md#45-catalyst-hook-stop).
- If the hook has already blocked this stop, it reports without blocking again, so a session cannot loop.
- It fails closed: an internal error gives exit 2. Outside a deployment it exits 0. With `governance = "suspended"` it exits 0.
- `--format exit2|json|gemini|cursor` adapts the output to each agent.

`catalyst hook stop` as a decision (ADR-002):

```mermaid
flowchart TD
  S["catalyst hook stop"] --> D{"inside a deployment?"}
  D -- "no" --> Z["exit 0"]
  D -- "yes" --> Gov{"governance = suspended?"}
  Gov -- "yes" --> Z
  Gov -- "no" --> B{"already blocked this stop?"}
  B -- "yes" --> Rep["report without blocking again"]
  B -- "no" --> C["run the check pass"]
  C -- "internal error" --> X1["exit 2, fails closed"]
  C --> N{"a failure not in the session baseline?<br/>no baseline: every failure counts"}
  N -- "yes" --> W{"every one about a file another session wrote,<br/>or of no recorded writer beside another session?"}
  W -- "no" --> X2["exit 2: block"]
  W -- "yes" --> Z3["exit 0, those files reported"]
  N -- "no" --> Z2["exit 0, baseline failures reported"]
```

**`catalyst mcp`**: stdio JSON-RPC MCP server, observed against the sandbox project:

- `initialize` returns `serverInfo {name: catalyst, version: 0.119.2+g…}` and `instructions` (the laws, ~3.8 KB).
- `tools/list` returns `catalyst` (runs the CLI through the launcher in the project root, args + optional cwd) and `command` (returns a command's procedure).
- `prompts/list` returns the §4 commands: `adopt, check-rules, create, freeze, help, journal, list, migrate-definition, reconcile, roadmap, role, run-analysis, share, show-backlog, status, sync-framework, user`. In Claude Code these appear as `/catalyst:<name>`. That list was observed on 0.119.2 with SE 3.4.1; since 0.126.0 the kernel's §4 adds `rule` and `review-changes`, and later SE releases add their own commands (e.g. `write-instructions`, SE 3.10.0). Not re-observed.
- Since 0.129.0 the `instructions` also name each installed guide's globs.

The project is resolved from, in order: the client roots, `CLAUDE_PROJECT_DIR`, the cwd, then the tool's `cwd`.

An MCP exchange with the `catalyst mcp` server:

```mermaid
sequenceDiagram
  participant Client as Claude Code
  participant L as launcher
  participant M as catalyst mcp
  participant P as project runtime
  Client->>L: start catalyst mcp over stdio
  L->>M: newest installed runtime
  Client->>M: initialize
  M-->>Client: serverInfo and instructions, the laws
  Client->>M: prompts/list
  M-->>Client: the §4 commands, shown as /catalyst:name
  Client->>M: tools/call catalyst with args and cwd
  M->>M: resolve the project from client roots, CLAUDE_PROJECT_DIR, cwd, then the tool's cwd
  M->>P: run the CLI through the launcher in the project root
  P-->>M: output
  M-->>Client: result
```

**Git hook** (agent-independent): `catalyst hook install` writes `.git/hooks/commit-msg` (a Python script calling `catalyst hook commit-msg --route`), and routes staged files to their owning deployment. Bypass with `git commit --no-verify`. Before 0.126.0 it required each commit to cite a resolving ID or be `chore:`. Since 0.126.0 (fw-STRUCTURE-000035, 000036, ADR-000051) it reviews the staged source change and writes catalyst's **signals** into the message as git trailers, replacing only its own:

```text
Catalyst-Note: -1 onboards 3 file(s): +src/new.py, ~src/app.py, -src/old.py
Catalyst-Warning: 0 [ITEM-000999] is cited, but resolves to nothing in this deployment
Catalyst-Break: 1 [no-finished-item] cites ITEM-000012-Ab3xR9pQ, which was Done
```

A note is always written for a change to the source, and traces the commit (`trace` and the gate accept it), so a commit needs no ID and no `chore:` any more. A break stops the commit only for a signer holding the rule grant, who changes the code, amends or creates a rule (`/rule`), or acknowledges it with a `Catalyst-Ack: <why>` line; anyone else commits with the break in the message. The source's monitor (`catalyst monitor --branch <b> [--review]`) then onboards the commits into the journal, `--review` having the agent judge each one against the rules its files serve (`/review-changes`, `catalyst review`, `signal add`); `catalyst signal list|settle` shows and settles what was found, and the inbox shows `commit-warning`, `commit-break` and `criterion-behind`. (Example from `CLI.md`; not observed.)

**Dispatch**: `catalyst task <name> -- <args>` runs a `Taskfile.common.yml` task with go-task from the project root. The task calls `{{.AGENT_CMD}} "{{.CMD_PREFIX}}<name> {{.CLI_ARGS}}"`, where `AGENT_CMD` is derived from `agent` (`claude-code` → `claude -p`) or the `AGENT_CMD` env var, and `CMD_PREFIX` (since 0.120.0, BUG-000047) names the command the way the agent serves it: `/catalyst:` (the `catalyst mcp` server's prompt) for Claude Code, `/` for other agents; set it to override. The new `Taskfile.common.yml` arrives with the next `/sync-framework`. `catalyst agent run <command>` dispatches non-interactively and streams events with token cost (Claude Code; since 0.125.0 also Gemini CLI and Copilot CLI, whose runs report no dollar cost); since 0.121.0 an unknown command exits `2` before the agent's CLI is looked for, and a missing adapter or CLI exits `1`.

---

## 18. Composed documents

| File | Content | Generated by / changed by |
|---|---|---|
| `CODE-OF-CONDUCT.md` | §1 no development without a targeted rule; §2 users, roles, signing; §3 standard document types; **§4 the command catalogue** (kernel + `### From module <id>`, the canonical list of slash commands); §5–9 domain field, IDs, closing, retired rules, journaling | `init`, `recompose`/`sync apply` (three-way merge keeping local edits) |
| `rules/Rules-of-Rules.md` | Kernel meta-rules `rr-META-001…023` (signed) + module meta-rules | same |
| `Taskfile.common.yml` | One task per §4 command plus `catalyst`; `scripts/check_command_parity.py` checks parity with §4 | same |
| `ACCESS-CONTROL.md` | Who may write what, default grants | verbatim copy |
| `INVARIANTS.md`, `INVARIANTS.module.md` | Laws + invariants | copied at init/sync |
| `<folder>/<folder>.md` | Indexes | `index regen` (automatically by verbs) |
| `development/BACKLOG.md` (SE) | Module summary | module command `/show-backlog` |

`catalyst spec <command>` prints only the slice of §4 that a command needs (budgeted).

---

## 19. Projects vs workspaces

- **Project**: a `catalyst.toml` → `$CATALYST_HOME/projects/<name>/criterion` with one or more process modules.
- **Workspace**: `catalyst workspace init <name>.code-workspace` creates `$CATALYST_HOME/workspaces/<name>/criterion`. That meta criterion holds shared rules, domains, the catalyst-users pointer and the signers ledger, its own journal and git repository, and **no process module**. It writes `workspace = "<name>"` into each member's `catalyst.toml` (not committed). Members see the workspace's rules, domains and signers read-only, may target workspace rules, and inherit its identity pointer when they have none. A member's own entries win on a clash.

A workspace's meta criterion beside its members' own criteria:

```mermaid
flowchart TB
  WS["name.code-workspace"] -- "catalyst workspace init" --> Meta["$CATALYST_HOME/workspaces/name/criterion<br/>shared rules, domains, identity pointer, signers ledger<br/>no process module"]
  P1["member project A<br/>catalyst.toml: workspace = name"] -- "reads rules, domains, signers, read-only" --> Meta
  P2["member project B<br/>catalyst.toml: workspace = name"] -- "reads rules, domains, signers, read-only" --> Meta
  P1 --> C1["its own criterion<br/>its own entries win on a clash"]
  P2 --> C2["its own criterion"]
```

---

## 20. Format versions, migrations, sync

- **Format**: `1.0-rc` (`FORMAT.md`). It becomes `1.0` after the multi-user trial. From 1.0 on, unrecorded changes and untraced commits are errors. Breaking changes then mean a major format version with a migration. The CLI's `SUPPORTED_FORMATS` decides what it reads.
- **Kernel versioning**: a change that alters what is deployed needs a `version.txt` bump, a migration under `framework/kernel/migrations/<version>/`, a row in `migrations/migrations.md`, an entry in `SYNCHRONIZE.md`, and a `CHANGELOG.md` entry (`CONTRIBUTING.md`).
- **Migrations**: 51 directories from 0.11.0 to 0.141.0 (0.131.0 to 0.139.0, 0.142.0 to 0.144.1 ship none). Recent landmarks:

  | Version | Change |
  |---|---|
  | 0.48.0 | home store, `catalyst.toml` |
  | 0.49.0 | agents at user level |
  | 0.50.0 | journal shards, `share`, exit 3 |
  | 0.52.0 | ten laws |
  | 0.106.0 | users outside catalyst / `IAM/identity.json` |
  | 0.109.0 | Criterion Admin |
  | 0.116.0 | `via` + landing policy |
  | 0.120.0 | one identity-pointer shape (`issuer`) |
  | 0.121.0 | no deployment exits `4` |
  | 0.126.0 | hand-made changes onboarded (commit signals, `monitor`, the rule grant); single-user mode; providers and pull-request gates; laws L1, L2, L4 reworded |
  | 0.127.0 | `identity start`; `monitor` requires `--branch` |
  | 0.128.0 | documents name the criterion's place, not `.criterion/` (`migrate`'s `reference` step) |
  | 0.129.0 | module guides |
  | 0.130.0 | each role belongs to its owner (roles template's next version) |
  | 0.140.0 | `catalyst.toml` can be written in sections (`migrate --apply --sections`) |
  | 0.141.0 | the flat `catalyst.toml` is no longer read (`migrate --apply` converts it) |

  A module has its own `migrations/`; kernel and module steps run merged in version order (kernel first on a tie).
- **`catalyst sync plan|apply --kernel <dir|zip|X.Y.Z> [--module <dir|zip|git-url@ref|id@X.Y.Z>]`** (the mechanical half of `/sync-framework`):
  - re-vendors `bin/catalyst.pyz`;
  - copies the invariants and verbatim docs;
  - refreshes the module tree;
  - recomposes the governing docs (three-way merge against the base kernel, found as `…/v<deployed>/kernel-v<deployed>.zip` next to the target zip, or a git tag, or `--base-kernel`);
  - creates definitions of new types only, and renders a module guide the criterion lacks (since 0.129.0);
  - retires agent files older kernels wrote into the project (`.claude/commands/`, hooks in `.claude/settings.json`), leaving locally edited ones;
  - updates the versions (the project's pointer written and journaled only when it changes, since 0.129.0, BUG-000069);
  - journals one `/sync-framework` entry;
  - refills `.venv`.

  `.frozen` items are skipped. Refusals:
  - a module needing a kernel newer than the one the shared criterion's CI gate runs (sync the kernel first, merge, pull, then the module);
  - a recompose conflict.
- **`catalyst migrate [--apply] [--kernel …]`** lists the `layout` (legacy → home), `template` (new template versions), `reference` (since 0.128.0: `.criterion/` paths in the criterion's living documents, rewritten to `$HOME/.catalyst/projects/<name>/criterion/` in every run, history left as written) and `judgment` steps (never taken automatically). `--apply` takes layout, reference and kernel templates (and module templates given with `--template`). `--decline` records declined optional templates.

An upgrade through `sync`, with its two refusals:

```mermaid
flowchart TD
  Plan["catalyst sync plan --kernel --module"] --> R1{"module needs a kernel newer than<br/>the shared criterion's CI gate runs?"}
  R1 -- "yes" --> K["sync the kernel first, merge, pull, then the module"]
  R1 -- "no" --> Ap["catalyst sync apply"]
  Ap --> RC{"recompose conflict?"}
  RC -- "yes" --> Stop["stop: resolve it, or freeze the item"]
  RC -- "no" --> Steps["re-vendor the pyz, copy invariants and verbatim docs,<br/>refresh the module tree, recompose with a three-way merge,<br/>definitions of new types only, retire old agent files,<br/>update versions, journal one /sync-framework entry, refill .venv"]
  Steps --> Mig["catalyst migrate: layout, template and judgment steps"]
```

---

## 21. Data flows (diagrams)

### 21.1 Install (`catalyst init`)

```mermaid
flowchart TD
  A["catalyst.pyz init --kernel K --name N --module M --module-dir D"] --> B{"checks: name, no catalyst.toml, no .criterion except ledger-only,<br/>kernel valid, module kernel range, criterion dir empty"}
  B -- "fail" --> X["exit 1 or 2, nothing written"]
  B --> Pr{"--yes given? (since 0.132.0)"}
  Pr -- "no" --> P3["print the proposal: project, module, installer,<br/>providers and gates with their origin; exit 3"]
  Pr -- "yes" --> C["identity: --mode (single-user jōshi), else --identity-issuer,<br/>else catalyst-users settings;<br/>verify the logged-in person or the system account"]
  C -- "no verified identity" --> X
  C --> D["draw userid; compose CODE-OF-CONDUCT, Rules-of-Rules,<br/>ACCESS-CONTROL, Taskfile.common, composition.json"]
  D --> E["kernel entity folders; definitions frozen;<br/>seed module tree and modules.json; module folders"]
  E --> F["IAM/identity.json; IAM/signers.jsonl line; rule documents;<br/>version.txt, DEPLOYMENT.md, README, INVARIANTS, bin/catalyst.pyz"]
  F --> G["catalyst.toml in the project, journal_since = HEAD,<br/>providers; landing.json and gates.json for gates turned off; guides rendered"]
  G --> H["runtime: runtimes/ver, criterion .venv, launcher"]
  H --> I["git init criterion, first commit; first journal entry; pins in both repos"]
  I --> J["print steps; nothing committed in the project"]
  X -.-> R["on any exception: rollback of every created path, .gitignore restored"]
```

### 21.2 A writing verb (e.g. `catalyst new REQ …`)

```mermaid
flowchart TD
  A["agent or person: catalyst new TYPE --title --field --intent --tier"] --> S["provider.signer(): IAM/identity.json, catalyst-users facade,<br/>verify the token (refresh, userinfo)"]
  S -- "no login" --> SA{"system account for the same issuer?"}
  SA -- "no" --> X["REFUSE: no signature"]
  SA -- "yes" --> P
  S -- "verified" --> P{"grants cmd:create, the type's created_by command,<br/>or cmd:* in this criterion?"}
  P -- "no" --> X2["REFUSE, or warn"]
  P -- "yes" --> F{"first signature?"}
  F -- "yes" --> L["append IAM/signers.jsonl, userid drawn"]
  F -- "no" --> I
  L --> I["ids.next(TYPE) under lock: TYPE-NNNNNN-userid"]
  I --> W["write the file from the latest TEMPLATE-TYPE-vN.md; Signed-off-by"]
  W --> B["backrefs (derived fields); guards, gates, workflow checks for status moves"]
  B --> R["index regen folder/folder.md"]
  R --> J["journal append: shard of actor@machine, before and after blob hashes,<br/>pin under refs/catalyst/journal"]
```

### 21.3 Sharing round-trip (git driver)

```mermaid
sequenceDiagram
  participant Dev as Dev machine, criterion in $HOME/.catalyst
  participant GH as Criterion repo on GitHub, branch criterion
  participant CI as catalyst.yml on pull_request_target
  Dev->>Dev: share push -m msg without --yes: prints the plan, exit 3
  Dev->>Dev: share push -m msg --yes: topic branch, rebase, index regen, check, integrity
  Dev->>GH: push topic branch (lease) + refs/catalyst/journal pins
  Dev->>GH: gh pr create (base criterion)
  GH->>CI: run base's verified catalyst.pyz on merge result: check + integrity
  CI-->>GH: status "catalyst" (required by protect)
  GH->>GH: human merges PR
  Dev->>Dev: share pull (fast-forward)
  Note over Dev: second machine: git clone product, then catalyst open clones the criterion and fills .venv
```

### 21.4 Session lifecycle under Claude Code

```mermaid
sequenceDiagram
  participant CC as Claude Code
  participant Hk as catalyst hook
  participant M as catalyst mcp
  participant V as project .venv catalyst
  participant G as git
  CC->>Hk: SessionStart: hook start --quiet
  Hk->>Hk: baseline in .git/catalyst/sessions/id.json
  CC->>M: connect, newest runtime
  M-->>CC: instructions = laws, prompts = §4, tools catalyst and command
  CC->>M: tool catalyst with args
  M->>V: run catalyst args at the project-pinned version
  CC->>Hk: Stop: hook stop
  Hk-->>CC: check: new failures vs baseline exit 2 (block), else 0
  G->>Hk: git commit runs .git/hooks/commit-msg, catalyst hook commit-msg
  Hk-->>G: signals written as trailers (note, warning, break),<br/>a break stops only a rule-grant holder
```

---

## 22. Build, release and distribution pipeline

### 22.1 Building the CLI

`task build:cli` (equivalently `PYTHONPATH=scripts python3 -c 'from pathlib import Path; import package_release as p; print(p.build_cli(Path("."), Path("dist/catalyst.pyz")))'`) builds `dist/catalyst.pyz`. It stages `scripts/catalyst/` and the helper modules, embeds the kernel ETDs, and writes `_build.py` with `VERSION` and `BUILD = g<12-char HEAD sha>[.dirty]`. `.dirty` is added when `scripts/`, `framework/kernel/entities` or `version.txt` differ from HEAD. The build writes a deterministic zip (no timestamps) behind a `#!/usr/bin/env python3` shebang, using its own `__main__` that propagates the exit code (so hooks can block). `catalyst --version` prints `catalyst 0.119.2+gd5e2a1bea451` (observed on the 0.119.2 install). Since 0.120.0 the zipapp also carries `framework/kernel` (`bundle.py`), so `init` needs no `--kernel`.

### 22.2 Branches and tagging (3-branch model)

- `development`: where work lands; PRs target it. CI runs on PRs and on pushes to `development`.
- `main`: integrated from `development` by a merge-commit PR for each version.
- `release`: integrated from `main` by a merge-commit PR. This is what has been tagged and packaged.
- **Tag**: `X.Y.Z` (title `vX.Y.Z`) created with `gh release create <ver> --target release`. Module repositories have no `release` branch and tag on `main`.

The three branches over one release cycle:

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

The release order:

1. bump `version.txt` and turn the `CHANGELOG.md` heading `## <ver> — unreleased` into a date;
2. push `development`;
3. PR `development`→`main`, wait for checks, merge;
4. PR `main`→`release`, wait, merge;
5. tag;
6. publish to the distribution repository.

The same order as a flow:

```mermaid
flowchart LR
  B["bump version.txt,<br/>date the CHANGELOG heading"] --> C["push development"]
  C --> D["PR development to main,<br/>checks, merge"]
  D --> E["PR main to release,<br/>checks, merge"]
  E --> F["tag X.Y.Z on release"]
  F --> G["publish to the<br/>distribution repository"]
```

Before pushing a kernel release, run `python3 scripts/check_kernel_purity.py`, because it scans `CHANGELOG.md`, and run ruff check/format repo-wide. Since 0.122.0/0.123.0 `task release` first runs `task check:journaled` (`gen_docs.py --check` and `catalyst unrecorded --strict`: it refuses a release with an unjournaled commit), then rewrites the generated sections with `gen_docs.py` (journaled) and checks them again before packaging. `scripts/check_cheat_sheet.py` checks that every CLI command is named in catalyst-docs' cheat sheet (manual chapter 31).

### 22.3 Packaging and publishing

```mermaid
flowchart LR
  T["tag X.Y.Z on release"] --> W["git worktree at the tag"]
  W --> P["task release:publish PUBLISH_DIR=checkout of cantica-tech/cantica-tech"]
  P --> M["package_modules: each catalogued module checked out as ../catalyst-id<br/>at its version's tag: zip + manifest.json staged in this checkout's<br/>ignored catalyst/modules/id/vVER/, never in the module repository"]
  P --> K["package_kernel: framework/kernel + agents/ + bin/catalyst.pyz + LICENSE + manifest.json<br/>into catalyst/kernel/vVER/: kernel-vVER.zip, catalyst.pyz, manifest.json"]
  K --> D["publish_releases: copy into PUBLISH_DIR/catalyst/kernel/vVER/<br/>and catalyst/modules/id/vVER/, refresh READMEs"]
  M --> D
  D --> G["git commit Deploy release: kernel vVER, ...<br/>git push origin main (cantica-tech/cantica-tech only)"]
```

- `scripts/package_release.py --publish-dir DIR` **refuses** (exit 2) unless the checkout is exactly at the tag `<ver>` or `v<ver>`; since 0.121.0 it refuses a module checkout that is not at its version's tag the same way. `--unreleased` overrides this. `--module <id>` packages and publishes only the modules named; `--no-kernel` leaves the kernel out.
- `task release` packages and runs the checks without publishing. `task release:publish PUBLISH_DIR=<dir> -- [--module <id>] [--no-kernel]` adds `--push`, which commits and pushes **the distribution repository alone**: since 0.121.0 (REQ-000112) nothing is written into a module repository (before, each module's zip was committed to its own `main`). A release manifest's `entry` names the module's built UI bundle (`module.yaml`'s `entry`, else `ui/index.js`) only when the release ships it.
- Distribution layout (`cantica-tech/cantica-tech`):
  - `catalyst/kernel/v<ver>/{kernel-v<ver>.zip, catalyst.pyz, manifest.json}` (v0.34.0 … v0.144.1 present on 2027-01-01);
  - `catalyst/modules/software-engineering/v<ver>/software-engineering-v<ver>.zip` (+manifest; latest v5.3.0);
  - `catalyst/modules/knowledge-base/v<ver>/…` (latest v0.11.0);
  - `catalyst/vsix/` (VS Code extension, published from catalyst-ui);
  - `catalyst/example/` (a small governed project).

  Commit subjects are `Deploy release: …`.
- **Kernel zip contents** (observed): every file of `framework/kernel/` (no dotfiles), `agents/…`, `bin/catalyst.pyz`, `LICENSE`, `manifest.json` (`{"id":"catalyst-kernel","name":"Catalyst Kernel","version":…}`). Unzipped, it is a valid `--kernel` directory: `init` reads the version from `manifest.json`.

---

## 23. CI workflows

`cantica-tech/catalyst:.github/workflows/`; the first four are triggered on `pull_request` and on push to `development`, with `contents: read` permissions:

| Workflow | Jobs |
|---|---|
| `deployment-rules.yml` | Python 3.13. Clones every catalogued module. For each one, installs a **scratch deployment** (`python3 -m catalyst init …` into a scratch `CATALYST_HOME`, one per module, with `CATALYST_ALLOW_STATIC_IDENTITY=1`; the legacy `--at` is gone since 0.120.0), then runs `check_deployment.py --require`, `check_command_parity.py --require` and `catalyst check`. Then runs `check_kernel_purity.py` (modules dir from `CATALYST_MODULES_DIR`) and `catalyst trace --pattern-only <range>` (every commit cites an ID or is `chore:`). Job `journal` (since 0.123.0): clones the private criterion with the read-only deploy key `CRITERION_DEPLOY_KEY` and runs `catalyst unrecorded --strict` and a full `catalyst trace` over the pushed or pull-request range (`scripts/ci_range.py`); it fails a pull request into `main` or `release`, warns elsewhere, and without the secret prints a notice and checks nothing. Job `catalyst-gate` (since 0.131.0, pull requests only): clones the criterion the same way and runs `catalyst gate --rules` and `catalyst gate "$BASE_SHA..$HEAD_SHA"`; without the secret it fails rather than skipping. |
| `tests.yml` | pytest on ubuntu/macos/windows × Python 3.13 (3.15 in `tests-optional.yml`, on pushes to `development` only, never blocking and never retried), with `cantica-tech/catalyst-knowledge-base@0.11.0` checked out as the second-module fixture (`CATALYST_KB_MODULE`, `CATALYST_REQUIRE_FIXTURES=1`). Time limits: 50 minutes on Windows, 20 on macOS (12 before 2026-12-29), 5 on Linux. |
| `standards.yml` | `cantica-tech/standards/.github/workflows/lint.yml@v0.1.3` (ruff lint/format, typecheck). |
| `security.yml` | Since 2027-01-01, also every day once it is on `main`: clones the criterion, installs the tools it names, then `catalyst security gate <base>..<head>`, or `catalyst security watch` every day. The gate only warns while `REPORT_ONLY` is `"true"`; the log shows counts only ([40 §12.6](40-modules.md#126-the-gate-on-github-step-by-step)). |
| `retry-stalled.yml` | On a completed `Tests` run that did not succeed: reruns its failed jobs once when `scripts/retry_stalled.py` finds a macOS job that stalled (never got a runner); never checks out the run's code. |

The four main workflows and what each runs:

```mermaid
flowchart LR
  Ev["pull_request, or push to development"] --> DR["deployment-rules.yml"]
  Ev --> T["tests.yml"]
  Ev --> St["standards.yml"]
  Ev --> Se["security.yml"]
  DR --> DR1["a scratch deployment per catalogued module"]
  DR1 --> DR2["check_deployment.py, check_command_parity.py, catalyst check"]
  DR --> DR3["check_kernel_purity.py"]
  DR --> DR4["catalyst trace --pattern-only range"]
  DR --> DR5["journal job: unrecorded --strict, full trace<br/>criterion cloned with CRITERION_DEPLOY_KEY"]
  DR --> DR6["catalyst-gate job, pull requests:<br/>catalyst gate base..head"]
  T --> T1["pytest on ubuntu, macos, windows<br/>Python 3.13<br/>KBM 0.11.0 as the second-module fixture"]
  St --> S1["standards lint.yml@v0.1.3<br/>ruff lint and format, typecheck"]
  Se --> Se1["catalyst security gate base..head<br/>every day: catalyst security watch"]
```

`task check:all` runs the same checks locally (deployment, command parity, kernel purity, pytest). The standards tasks come from a sibling `../standards` checkout (`STANDARDS_DIR`, optional include).

---

## 24. Known inconsistencies in the sources

(Observed while writing on 0.119.2. Do not "fix" them in a deployment; report them upstream.) Struck entries were fixed in kernel 0.120.0.

- ~~`framework/kernel/CLI.md` `catalyst init` still says "`--name` names the project; the pointer is `<name>.catalyst`".~~ Fixed (BUG-000054): `CLI.md` and the help describe the home layout; the legacy pointer is mentioned only as read for old deployments.
- ~~`framework/kernel/ARTIFACT-LAYOUT.md` shows `modules/<id>/schemas/commands/skills`.~~ Fixed: it shows a deployed module's tree.
- ~~The init journal entry lists the criterion's own files with `before == after` (not `null`).~~ Fixed (BUG-000056): every installed file is recorded as new.
- ~~After `init`, the criterion's first git commit does **not** contain `development/journal/`.~~ Fixed (BUG-000056): `init` journals the install before its first commit.
- ~~The CI scratch deployments still use the legacy `--at` flag.~~ Fixed (BUG-000052): they install into a scratch catalyst home.
- ~~The release steps did not journal `SYNCHRONIZE.md` in 0.120.0 and 0.121.0 (seen 2026-11-01).~~ Fixed (BUG-000060, 0.122.0 and 0.123.0): `gen_docs.py` journals what it rewrites, and `task release` runs `check:journaled` first.
- Open (seen 2026-12-10, still so at 0.142.0, read only): `framework/kernel/CLI.md`'s `catalyst hook commit-msg` section still describes the pre-0.126.0 rule (exit `1` without an ID or `chore:`), while its "Hand-made source changes" section and `CHANGELOG.md` 0.126.0 say the hook writes signals and needs neither. The CLI's own help still reads "the message must trace to the chain". The behaviour was not run.
- Open (seen 2026-12-10, still so at 0.142.0, read only): `CLI.md`'s exit-code table lists the commands that exit `3` without `init`, which has exited `3` without `--yes` since 0.132.0, or `setup` (its `--help` says "without it: printed, exit 3").
