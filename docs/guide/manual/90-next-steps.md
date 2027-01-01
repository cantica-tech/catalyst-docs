---
title: "90 — Next steps: the fleet's forward plan"
classification: Public
---

This chapter is the consolidated forward plan for the catalyst fleet, as of **2026-10-31** (kernel 0.119.2), refreshed on **2026-11-01** (kernel 0.121.0, SE 3.6.0, catalyst UI 0.73.0, catalyst-users 0.11.0) , on **2026-12-10** (kernel 0.133.0, SE 4.2.0, KBM 0.9.0, catalyst UI 0.86.0, catalyst-users 0.12.0, catalyst-mcp 0.5.0, catalyst-kb-engine 0.16.3) and on **2026-12-30** (kernel 0.142.0, SE 5.2.1, KBM 0.11.0, catalyst UI 0.98.1, catalyst-mcp 0.7.0, catalyst-kb-engine 0.20.0): what was finished since is struck through (~~like this~~) with the release that did it, and what is left is added. The 2026-12-10 refresh re-checked each open item against the CHANGELOGs, the kernel roadmap and the code; the 2026-12-30 one covers what the releases since touched: versions, pins, merging by role, search, the distribution repository. The kernel's new features of 0.122.0–0.143.0 are in chapter [30](30-cli-catalyst.md). It draws only on public sources:

- the open items in each repository's roadmap (`docs/roadmap.md`);
- the decision records (`docs/decisions.md`) and design notes (`docs/design/`) that are decided but not fully built;
- the "What's left" sections of the published results notes (`cantica-tech/catalyst:docs/results/`);
- what each repository's code, workflows, READMEs and CHANGELOGs show as stale or missing.

The plan is grouped first by **component** and then by **horizon**:

- **Now** — hygiene that needs no design work.
- **Next** — before the 1.0 work starts.
- **1.0** — the R7 release gate.
- **Later** — after 1.0, or parked.

The four horizons, with what dominates each:

```mermaid
timeline
    title Horizons of the forward plan
    Now : Hygiene and drift fixes
        : Merge chore-only branches
    Next : R6 engine items owed to a UI
         : Designs 30 to 33 finished
         : Studio editor
    1.0 : Multi-user trial and newcomer test
        : Format 1.0 declared
        : Signed releases, agent adapters
    Later : Parked ideas and post-1.0 UI work
```

Each item gives its status, its horizon and a source. Sources use the same citation forms as [chapter 80](80-oddities.md). The last section is a prioritised sequence.

## Contents

- [1. Where the fleet stands](#1-where-the-fleet-stands)
- [2. Kernel — cantica-tech/catalyst](#2-kernel--cantica-techcatalyst)
  - [2.1 Release 1.0 (R7)](#21-release-10-r7)
  - [2.2 Engine items owed to a UI (R6)](#22-engine-items-owed-to-a-ui-r6)
  - [2.3 Designs decided but not fully built](#23-designs-decided-but-not-fully-built)
  - [2.4 Kernel features requested by other repositories](#24-kernel-features-requested-by-other-repositories)
  - [2.5 Documentation hygiene](#25-documentation-hygiene)
  - [2.6 The next kernel round](#26-the-next-kernel-round-left-by-the-2026-10-31-and-2026-11-01-rounds)
  - [2.7 Several people, several roles](#27-several-people-several-roles-adr-000053)
- [3. SE module](#3-se-module--cantica-techcatalyst-software-engineering)
- [4. KBM](#4-kbm--cantica-techcatalyst-knowledge-base)
- [5. catalyst-ui](#5-catalyst-ui--cantica-techcatalyst-ui)
- [6. catalyst-users](#6-catalyst-users--cantica-techcatalyst-users)
- [7. catalyst-mcp](#7-catalyst-mcp--cantica-techcatalyst-mcp)
- [8. catalyst-kb-engine](#8-catalyst-kb-engine--cantica-techcatalyst-kb-engine)
  - [8.1 Embedding without Ollama](#81-embedding-without-ollama)
- [9. catalyst-docs](#9-catalyst-docs--cantica-techcatalyst-docs)
- [10. Distribution repo and release infrastructure](#10-distribution-repo-and-release-infrastructure)
- [11. Open points in the public decision records](#11-open-points-in-the-public-decision-records)
- [12. Parked or post-1.0](#12-parked-or-post-10)
- [13. Recommended sequence](#13-recommended-sequence)

---

## 1. Where the fleet stands

**Roadmap.** The kernel roadmap (`cantica-tech/catalyst:docs/roadmap.md`) runs from R0 to R7:

- **R0 to R5 are done.**
- **R6** (the engine's side of a UI) is done but one row: `--json` on the write verbs that still lack it.
- **R7** (prove and release 1.0) is the remaining phase.

Where the kernel roadmap stands:

```mermaid
flowchart LR
    R0["R0"] --> R1["R1"] --> R2["R2"] --> R3["R3"] --> R4["R4"] --> R5["R5"] --> R6["R6, one row open"] --> R7["R7, prove and release 1.0"]
    classDef done fill:#d4edda,stroke:#2e7d32,color:#1b5e20
    classDef part fill:#fff3cd,stroke:#b8860b,color:#5d4300
    classDef todo fill:#f8d7da,stroke:#b71c1c,color:#7f0000
    class R0,R1,R2,R3,R4,R5 done
    class R6 part
    class R7 todo
```

The real work left is therefore:

- **(a)** the human beta trial and the 1.0 declaration;
- **(b)** `--json` on the write verbs that lack it;
- **(c)** the visibility and editing designs that were decided on 2026-10-25 but are only partly built;
- **(d)** release infrastructure: signing and feeds;
- **(e)** a fair amount of documentation and CI hygiene;
- **(f)** the rest of merging by role (§2.7), which waits for a criterion with two people in different roles.

---

## 2. Kernel — cantica-tech/catalyst

### 2.1 Release 1.0 (R7)

| Item | Status | Gated on | Horizon | Source |
|---|---|---|---|---|
| **Multi-user trial**: at least 2 real humans, at least 4 weeks, zero lost work | Open. The kit is ready (beta/TRIAL.md, FEEDBACK.md, `catalyst report`). The owner is the first tester (D3). | A second human | 1.0 | docs/roadmap.md R7; docs/decisions.md D3 |
| **Declare file format 1.0** | Open. FORMAT.md is `1.0-rc`, and catalyst's own `catalyst.toml` declares `format = "1.0-rc"`. | Declared only if the trial needed no format change | 1.0 | docs/roadmap.md R7; FORMAT.md |
| **A newcomer's first traced change** (QUICKSTART steps 2–6) | Open | An outside human; a filled FEEDBACK.md | 1.0 | beta/QUICKSTART.md |
| **Unrecorded-change detection flips from warning to error** | Built since 0.42.0. It flips when a deployment declares format 1.0. | Format 1.0 | 1.0 | docs/roadmap.md R7 |
| **Legacy pointer and in-project criterion refused at format 1.0** | Built (0.94.0). | Format 1.0 | 1.0 | docs/roadmap.md R7 |
| ~~**First-class agents** (B2): `catalyst agent run` adapters for **Copilot** and **Gemini CLI**~~ | Done in 0.125.0 (REQ-000120): `agent run` reads both CLIs' JSON event streams; `agent install` wires all three (and, since 0.128.0, more agents) | — | — | CHANGELOG 0.125.0; docs/roadmap.md R7 |
| **Signed releases from an org-owned feed**, and module signatures (R4.9 N4) | Open | Choosing the feed; key custody | 1.0 | docs/roadmap.md R7, R4.9 |
| **Second module as a pilot**: KBM is the CI fixture. A real pilot is the R7 goal. | In progress | — | 1.0 | docs/roadmap.md R7 |
| ~~Refresh the beta material for the post-R3 verbs (`share`, the home criterion)~~ | Done in 0.120.0 (`beta/TRIAL.md` on the current verbs) | — | — | CHANGELOG 0.120.0 |

The 1.0 gate: what must happen, and in which order.

```mermaid
flowchart TD
    beta["beta/ refreshed for share and the home criterion (0.120.0)"] --> trial["Multi-user trial: 2 or more humans, 4 weeks, zero lost work"]
    beta --> newb["Newcomer: first traced change"]
    trial --> q{"Did the trial need a format change?"}
    q -->|"no"| fmt["Declare format 1.0"]
    q -->|"yes"| fix["Ship the change with its migration, trial again"] --> trial
    fmt --> flip1["Unrecorded changes become errors"]
    fmt --> flip2["Legacy pointers and in-project criteria refused"]
    newb --> tag
    flip1 --> tag["Tag 1.0"]
    flip2 --> tag
    adapt["Copilot and Gemini CLI agent run adapters, done in 0.125.0"] --> tag
    feed["Signed releases from an org-owned feed"] --> tag
    pilot["Second module as a real pilot"] --> tag
```

### 2.2 Engine items owed to a UI (R6)

The kernel roadmap's R6 table (`docs/roadmap.md` §R6, re-checked 2026-12-10) marks all but one row done; the 2026-11-01
edition of this chapter listed as open several rows that were already done. They also unblock the Studio editor
(§5.2).

| Item | Why it matters | Horizon |
|---|---|---|
| ~~`check --json` names each finding's entity~~ | Done in 0.78.0 (REQ-000050) | — |
| ~~Coverage counts in `backlog` or `graph`~~ | Done in 0.78.0 (REQ-000050): `backlog`'s `coverage` | — |
| ~~A run log kept by `agent run`~~ | Done in 0.78.0 (REQ-000050): `agent runs` | — |
| ~~`analysis` and `module` verbs with `--json`~~ | `module` verbs since 0.58.0–0.60.0; the analysis verbs that write, 0.125.0 (REQ-000121) | — |
| ~~A dry run of `module upgrade`~~ | `module upgrade --plan --json` (0.58.0–0.60.0, R4.9) | — |
| `--json` on every write verb that lacks it | W1: "the verbs exist; each needs `--json` output where it lacks one". At 0.143.0 these still have none in their `--help`: `reconcile`, `criterion push`, `signal add`, `init`, `index regen`, `recompose`, `hook install`, `agent install` | Next |
| ~~*Stale row:* "a proposal path; rule typing field"~~ | Re-derived in 0.120.0. | — |

How the open R6 items and the decided designs feed the Studio editor (§5.2):

```mermaid
flowchart LR
    subgraph r6["R6 engine items"]
        cj["check --json names the entity, done 0.78.0"]
        wj["--json on the write verbs that lack it"]
        mu["module upgrade --plan, done"]
    end
    subgraph des["Decided designs"]
        d31["31 later phases: workflowed edits, tags"]
        d30["30 user groups, filtered reads"]
        d32["32 phase 5: groups on the server"]
        d33["33 phases 3 and 4: landing"]
    end
    d30 --> d32
    cj --> ed["Studio editor, UI design 26"]
    wj --> ed
    d31 --> ed
    d30 --> ed
    mu --> up["Safe upgrades from the UI"]
    d33 --> land["A real landing run"]
```

### 2.3 Designs decided but not fully built

| Design | What is left | Status | Horizon | Source |
|---|---|---|---|---|
| **30 Visibility** (decided 2026-10-25) | Classification, clearance, elevations, **user groups** (§4.4), and filtered server reads. Membership (design 32) is its first piece. | Partly built | Next | docs/design/30-visibility.md; docs/results/2026-10-25-project-membership.md |
| **32 Project membership** | Phase 5: user groups kept on the server, waiting on user groups. Retire `serve token issue` (`cst_` tokens are already refused under membership). A **first real run**: membership starts when a criterion is served by `catalyst serve` with a ledger opened; a git-shared criterion has admins only. | Phases 1–4 built | Next | docs/design/32-project-membership.md; docs/results/2026-10-25-project-membership.md |
| **31 Who changes what** | Later phases: a linked entity's edits and retirements go through its workflow (tag, type, criterion), plus **tags and tag workflows**. The `tags:` field was decided in B4 but never built. | Partly built | Next | docs/design/31-who-changes-what.md; docs/results/2026-10-25-who-creates-which-type.md |
| **33 Landing** | **Phase 3:** approving a landing in the inbox, the Stop hook ending an agent's session, ~~a conflict becoming a reconciliation case~~ (0.139.0). **Phase 4:** review on the host's PR, and a GitHub App installation token minted by catalyst. **A real run**: landing has only run on test repositories. | Phases 1–2 built | Next | docs/design/33-landing.md; docs/results/2026-10-26-landing-phase-2.md |
| **19 Server** (decision A2: a multi-user server within about 6 months of 2026-10-07) | S1+S2 released (0.53.0, `catalyst serve`). Postgres is optional; the multi-user production story depends on 30/32/33. | Partly built | 1.0 or later | docs/design/19-server-design.md |
| **Table rows as full entities** | Read a row's `Linked` column as links; `edit` and `history` for rows. | Open | Next | docs/results/2026-10-26-view-table-rows.md |
| **R4.4 generated reference** | Phases after 0.101.0, including the ratchet on schema-less commands. | Mostly done | Later | docs/plans/r4-4-generated-reference.md |
| **15 Agent adapters** | Thin user-level adapters for Copilot, Cursor, Codex and Gemini (MCP config plus hooks where supported). Claude Code is done; `agent run` reads Copilot CLI's and Gemini CLI's streams since 0.125.0, and `agent install` wires twelve more agents since 0.128.0. What is left of the design was not re-checked on 2026-12-10. | Partly | 1.0 | docs/design/15-agent-adapters-mcp.md; CHANGELOG 0.125.0, 0.128.0 |
| **35 Providers, pull-request gates, criteria by part** (2026-11-22) | Repository providers and pull requests as gates built in 0.126.0 and 0.132.0 (REQ-000125: chosen at install, `catalyst setup`); how much of "criteria by part" is built was not checked | Partly built | Next | docs/design/35-providers-gates-parts.md; CHANGELOG 0.126.0, 0.132.0 |

### 2.4 Kernel features requested by other repositories

| Feature | Requested by | Status | Horizon | Source |
|---|---|---|---|---|
| ~~`catalyst init` from an **installed runtime**, so no checkout is needed~~ | catalyst-mcp | Done in 0.120.0 (REQ-000106: every `catalyst.pyz` carries its kernel). catalyst-mcp still asks for `CATALYST_MCP_CATALYST_ROOT`; dropping it is catalyst-mcp's to do | — | CHANGELOG 0.120.0 |
| **Signing for a verified HTTP caller**, which lifts catalyst-mcp's read-only-over-HTTP rule | catalyst-mcp | Open | Later | cantica-tech/catalyst-mcp:docs/design.md |
| ~~A batch `view`~~ (several IDs in one process) | kb-engine | Done in 0.120.0 (REQ-000105); the engine's reader is to use it (at 0.20.0 it still runs one `view` per entity) | Next (engine) | CHANGELOG 0.120.0 |
| A one-line brand footer in the CLI, product-agnostic | catalyst-ui | Open | Later | cantica-tech/catalyst-ui:docs/design/25-brand-spike.md §5 item 9 |

Who asks the kernel for what:

```mermaid
flowchart LR
    mcp["catalyst-mcp"] -->|"signing for a verified HTTP caller"| k["Kernel"]
    eng["catalyst-kb-engine"] -->|"identity status agreeing with whoami, done 0.122.0"| k
    ui["catalyst-ui"] -->|"CLI footer"| k
    ui -->|"R6 json items"| k
```

### 2.5 Documentation hygiene

All five were done in kernel 0.120.0:

1. ~~**Re-sync `.standards/`** to v0.1.2.~~ Done.
2. ~~Mark the `docs/adr/` statuses as superseded; retire `PARKING.md`.~~ Statuses follow the criterion's decisions; `PARKING.md` marked historical.
3. ~~Delete the stale R6 row (§2.2).~~ Re-derived.
4. ~~Refresh `docs/feature-register.md`.~~ Re-derived.
5. ~~Bump the KBM fixture in `tests.yml`.~~ At 0.6.1 then, 0.11.0 since 2026-12-30.

### 2.6 The next kernel round (left by the 2026-10-31 and 2026-11-01 rounds)

| Item | Status | Horizon | Source |
|---|---|---|---|
| ~~One create command per entity type~~ | Done in 0.122.0 (REQ-000113: a module's `created_by`), 0.124.0 (`created_by_exclusive`) | — | CHANGELOG 0.122.0, 0.124.0 |
| ~~`identity status` agreeing with `whoami`~~ | Done in 0.122.0 (BUG-000059: `session`) and 0.123.0 (`verified`, asked of the provider) | — | CHANGELOG 0.122.0, 0.123.0; [80 §1.3.9](80-oddities.md) |
| ~~The release steps journal `SYNCHRONIZE.md`~~ | Done in 0.122.0 (BUG-000060) and 0.123.0 (`task release` writes the generated sections) | — | CHANGELOG 0.122.0, 0.123.0 |
| ~~Retire the `fw-PLUGINS` rules~~ | Done in 0.122.0 (retired in place) | — | CHANGELOG 0.122.0 |
| ~~The flaky journal-shards concurrency test on Windows~~ | Done in 0.122.0 (BUG-000061: stamped under the journal lock) | — | CHANGELOG 0.122.0; [80 §1.2.1](80-oddities.md) |
| ~~Bump the KBM fixture in `tests.yml`~~ | Done 2026-12-30 (0.6.1 to 0.11.0) | — | .github/workflows/tests.yml |
| Optional template upgrades that `migrate` offers in each deployment | Offered, not taken | Later | same |
| Verify live: the password and shared logins against a real Keycloak; `claude -p "/catalyst:<cmd>"` resolving the MCP prompt; `${CATALYST_HOME}` in the Claude Code plugin's arguments | Not verified | Now | the fix round of 2026-10-31 |

### 2.7 Several people, several roles (ADR-000053)

Concurrent work by people in different roles is to merge the same way whoever does it. What is built, and what is left:

| Item | Status | Horizon | Source |
|---|---|---|---|
| ~~Concurrent work merges without accidents~~ | Done in 0.139.0 (REQ-000144) | — | CHANGELOG 0.139.0 |
| ~~The merge table: which role decides each part; a report of what it would have decided~~ | Done in 0.139.0 (REQ-000145); SE declares its lines since 5.2.0 | — | CHANGELOG 0.139.0 |
| ~~Merging part by part; work that is wrong only together opens a case~~ | Done in 0.141.0 (REQ-000146) | — | CHANGELOG 0.141.0 |
| ~~The table decides who changes a part, once an admin turns it on; proposals go to the role that decides~~ | Done in 0.142.0 (REQ-000149) | — | CHANGELOG 0.142.0 |
| A role settles a disputed part by itself, with no case | Not approved: it would amend law L4. To be looked at once a criterion has two people in different roles | Later | [30 §9.16](30-cli-catalyst.md) |
| Turn the table on in a real criterion | Open: each criterion's admin decides (`catalyst merge on`) | Next | same |
| Show an agent a file's past failures before it edits it, without being asked | Owner decision: `catalyst brief` (0.138.0) is kept, the automatic part is undecided | Later | CHANGELOG 0.138.0 |

---

## 3. SE module — cantica-tech/catalyst-software-engineering

| Item | Status | Horizon | Source |
|---|---|---|---|
| ~~Retire or rewrite `ROADMAP.md` as historical~~ | Done 2026-10-31 | — | ROADMAP.md |
| ~~Delete or gitignore the in-repo release copies under `catalyst/module(s)/`~~ | Done in 3.5.0 (34 zips removed; kernel 0.121.0 writes none) | — | commit `85beef4` |
| ~~Drop the dead `Taskfile.module.yml`; name `REQ.Feature`'s back-reference `Requirement(s)`~~ | Done in 3.5.0 | — | commits `5865ab2`, `cc6872a` |
| ~~A roadmap row Done when every linked feature and requirement is closed~~ | Done in 3.6.0 | — | commit `e43c912` |
| ~~Re-sync `.standards/`~~ | Done 2026-12-26 (v0.1.3) | — | .standards/VERSION |
| ~~Functional requirements as entities, each with its tests~~ | Done in 5.0.0 (`FR-`) | — | module.yaml |
| ~~A criterion of its own~~ | Done 2026-12-13 | — | commit `70ebcae` |
| Merge-table lines for more types than `REQ` | Idea | Later | module.yaml `merge` |
| Add tests or a scratch-deployment job to its own CI (today: lint and, since 4.0.0, the roles audit) | Idea | Later | .github/workflows |
| Roadmap rows with dates and an assignee (B9), already in 3.4.0; the Studio's Gantt view consumes them | Done in module | — | cantica-tech/catalyst:docs/decisions.md B9 |

## 4. KBM — cantica-tech/catalyst-knowledge-base

| Item | Status | Horizon | Source |
|---|---|---|---|
| ~~Mark `docs/engine-and-onboarding.md` §6 as resolved~~ | Done 2026-10-31 (the design records what was decided) | — | that file |
| ~~Add CI and `.standards/`~~ | Done 2026-10-31 (Standards, Install) | — | .github/workflows |
| ~~A development branch~~ | Done 2026-11-01: `development` is the default, `main` takes it by PR | — | branches |
| ~~Remove the committed release zips~~ | Done 2026-11-01 (the old `cantica-knowledge-base` 0.1.0 too; `catalyst/` ignored) | — | commits `4013032`, `b16c780` |
| Be a real pilot (R7) | In progress | 1.0 | cantica-tech/catalyst:docs/roadmap.md R7 |
| ~~Declare the module's own role~~ | Done in 0.9.0 (Knowledge Curator, under kernel 0.130.0's role ownership; the install workflow runs `catalyst module audit`) | — | commit `f4078be` |
| ~~Search weights; title vectors in the build format~~ | Done in 0.10.0 and 0.11.0 | — | migrations/0.130.0/search-weights.md |
| ~~Say the kernel floor (0.130.0 since 0.9.0) in the README~~ | Done 2026-12-30 | — | README.md; module.yaml |

## 5. catalyst-ui — cantica-tech/catalyst-ui

### 5.1 Now

| Item | Status | Source |
|---|---|---|
| ~~Fix the stale README and desktop.md~~ | Done 2026-10-31 | README.md; docs/desktop.md |
| ~~Align Node: `.nvmrc` says 20, CI runs 24~~ | Done in 0.70.0 (Node 24 everywhere) | .nvmrc |
| ~~Release the desktop kernel bump with `task release:vsix:publish` as part of it~~ | Done: 0.70.0 (kernel 0.120.0), 0.71.0 (kernel 0.121.0), 0.72.0, 0.73.0, each `.vsix` in the distribution repository the same day; `task release:checklist` lists the steps | Taskfile.yml |
| ~~Re-sync `.standards/` to v0.1.3 and call that lint workflow~~ | Done 2026-12-30 | .standards/VERSION; .github/workflows/standards.yml |
| ~~The VS Code Marketplace stopped at 0.66.0~~ | Done: the listing carries 0.98.4 (2027-01-01), published by signing in with an Entra app (PATs retired 2026-12-01); a publish stays the owner's call | Taskfile.yml |
| ~~Release the paired kernels 0.122.0–0.133.0 with the `.vsix` in the distribution repository~~ | Done: 0.74.0–0.86.0, each `.vsix` in the distribution repository | cantica-tech/cantica-tech:catalyst/vsix/ |
| ~~A single-user project hidden without a login; `catalyst.toml` in sections; the agent picked in the settings~~ | Done in 0.93.0–0.98.0 | catalyst-modules.md |
| ~~Say the logs' folder as kernel 0.137.0 has it in the rotation settings' text~~ | Done 2026-12-30, in the next release | packages/catalyst-host-vscode/package.json |
| ~~Refresh the extension's Marketplace README and design 27's status line~~ | Done 2026-12-30; the Marketplace shows the README from the next release on | packages/catalyst-host-vscode/README.md; docs/design/27-tree-context-menus.md |
| Keep or rename the command `catalyst.configureCriterion`, titled "Set Criterion Repo…" since 0.72.0 | Owner decision | packages/catalyst-host-vscode/package.json |

### 5.2 Next

| Item | Status | Gated on | Source |
|---|---|---|---|
| **Design 26, the Studio editor**: a form made from each type's definition, **New…**, **Retire**, **Request change** (a proposal routed by workflow, with a banner on the entity); batch editing for admins only. The host allow-list gains `new`, `propose`, field edits and `try`. | Decided 2026-10-25; the Studio's form editor not built (only the forewarning panel shipped, 0.65.x). In VS Code, the tree's context menus (0.82.0–0.83.0, design 27) create, edit, rename, link and move entities through the allow-list's `new`, `edit`, `rename`, `link`/`unlink` and `status-set`; `propose` is still not in it | Kernel design 31's later phases, design 30's open points, and the R6 `--json` items (§2.2) | docs/design/26-studio-editing.md |
| **Signed desktop app** | Packaging done, signing not set up | An Apple Developer ID `.p12` plus notarization and an App Store Connect key; Azure Artifact Signing with identity validation and a federated credential on environment `release` | docs/desktop.md |
| **Desktop auto-update**: Azure Blob vs GitHub Releases | Undecided | A choice of feed | docs/desktop.md |
| `.deb` maintainer address | Open | — | docs/desktop.md |
| IAM onboarding UI: an onboarding editor, setup/provision runners, a masked password field, step-by-step outcomes | Open | — | cantica-tech/catalyst-users:docs/onboarding.md |
| Trace view: rows' `Linked` as links, row edit and history | Waits on kernel §2.3 | Kernel | cantica-tech/catalyst:docs/results/2026-10-26-view-table-rows.md |
| **The brand chain** of design 25: spike → **legal clearance** by counsel (classes 9 and 42, USPTO, EUIPO) → name decision → mark and icons, store and web presence; asset licence audit, colour and type tokens, voice, a name sweep and the CLI footer beside the legal track; the brand guide last; renaming "criterion" to "the Record" a decision on its own (recommended *not now*) | Open | Counsel not chosen yet | docs/design/25-brand-spike.md §5 |

The brand chain of the last row, as design 25 orders it:

```mermaid
flowchart LR
    spike["Spike, read"] --> legal["Legal clearance by counsel"]
    legal --> name["Name decision"]
    name --> mark["Mark and app icon"]
    name --> store["Store and web presence"]
    audit["Asset licence audit"] --> guide
    tokens["Colour and type tokens"] --> guide
    voice["Voice and tagline"] --> guide
    sweep["Name consistency sweep"] --> guide
    footer["CLI footer, kernel"] --> guide
    mark --> guide["Brand guide and asset pack, last"]
    store --> guide
    record["Internal vocabulary: criterion as the Record, a decision on its own"]
```

### 5.3 1.0 and later

| Item | Status | Source |
|---|---|---|
| R6 exit criteria to *prove*: a newcomer finds why an artifact exists in < 3 min; Problems panel = `catalyst check`; the same bundle at localhost, in VS Code and on desktop | Not measured | docs/roadmap.md |
| Performance and token budgets (first session 15k tokens; 500 nodes at 16 ms; P95 < 200 ms) | Targets, never measured | docs/design/24-studio-gaps-roadmap.md |
| Placing P2 at R6.E vs R7 | "A proposal for the owner" | docs/roadmap.md |
| R6.E after 1.0 unless a pilot asks; R6.29 sandboxed module UI disabled, not dropped | Parked | docs/decisions.md C6 |
| Trace time view (needs dates in `impact`) | Later | docs/roadmap.md |
| Drag-to-reschedule (cut "for now"; rows have dates since module 3.4.0) | Later | docs/roadmap.md |
| Out of scope since 2026-10-25: mentions/@-replies, email digests, a real-time multi-user feed, blame on code lines | Dropped | docs/roadmap.md |

## 6. catalyst-users — cantica-tech/catalyst-users

| Item | Status | Horizon | Source |
|---|---|---|---|
| ~~Adopt the standards workflow, `.standards/` checks and pyright in CI~~ | Done in 0.11.0 (ruff pinned at 0.16.10) | — | .github/workflows/standards.yml |
| ~~The password command on Windows~~ | Done in 0.11.1 (BUG-000051: split by the platform's rules) | — | CHANGELOG 0.11.1 |
| ~~Role provisioning by owner; a criterion's role groups; a server deploy bundle~~ | Done in 0.12.0 (REQ-000017: `roles provision --exact`, `--criterion`, `deploy bundle`) | — | CHANGELOG 0.12.0 |
| Stage two: integrate the stdlib core into catalyst's single-file CLI | Done: vendored via `scripts/vendor_identity.py`, at 0.12.0 since kernel 0.131.0, with one login shared by both | — | README.md; cantica-tech/catalyst:CHANGELOG 0.120.0 |
| Onboarding open points: where the onboarding JSON lives (proposed: nowhere persistent); provider forms beyond Keycloak's schema | Open | Next | docs/onboarding.md |
| Branch protection for private criteria: on a paid plan or when a second writer joins | Waiting on the organisation's plan | Later | cantica-tech/catalyst:docs/results/2026-10-23-catalyst-users.md |
| Identity design §11: cryptographic record signatures (gitsign/Sigstore or SSH, key custody); a `local` provider for offline use; re-check UserHarbor at 1.0 and the fastapi-users successor; a Casbin proof of concept | Open questions | Later | docs/development/python-identity-libraries.md |
| ~~Refresh that doc's §10/§11 headings to the 2026-10-23 decisions~~ | Done in 0.11.0 | — | same |

## 7. catalyst-mcp — cantica-tech/catalyst-mcp

| Item | Status | Horizon | Source |
|---|---|---|---|
| ~~Merge development to main~~ | Done 2026-10-31 (0.4.1) | — | git |
| ~~Fix the stale lines in docs/design.md (steps 2 and 5)~~ | Done in 0.4.1 | — | docs/design.md |
| ~~Move to catalyst-users 0.11.0~~ | Done in 0.4.2; 0.12.0 is out, not needed by any tool | — | CHANGELOG 0.4.2; pyproject.toml |
| ~~`create_criterion` under kernel 0.132.0's proposing `init`~~ | Done in 0.5.0 (`init --yes`; needs catalyst ≥ 0.132.0) | — | CHANGELOG 0.5.0 |
| ~~Read `catalyst.toml` in sections~~ | Done in 0.6.0; the flat file is refused since 0.7.0 | — | CHANGELOG 0.6.0, 0.7.0 |
| Remove the need for a catalyst checkout | The kernel side is done (0.120.0: `init` from the launcher); `CATALYST_MCP_CATALYST_ROOT` is still required at 0.7.0 | Next | README.md |
| Lift read-only over HTTP | Waits on kernel signing for HTTP callers | Later | docs/design.md |
| Knowledge-base server ("to be detailed"): signed change entries carrying iss/sub, one server per realm with spaces and group-based access, a service reading served journals (`GET journal?since=`), optional JWS detached signatures | Design only | Later | docs/design.md |
| Criterion schema beyond v1 (`naming.max_length`, `branches`) | Later | Later | docs/design.md |

## 8. catalyst-kb-engine — cantica-tech/catalyst-kb-engine

| Item | Status | Horizon | Source |
|---|---|---|---|
| Merge development to main | Done 2026-10-31 (PR #16, release 0.16.1) | — | git |
| ~~Search on a larger realm~~ (recall had fallen to 0.788@10) | Done: 1,000 candidates and search weights (0.17.0), title vectors (0.18.0): 0.904, MRR 0.663 ([60 §3.7](60-knowledge-base-stack.md#37-search-internals)) | — | CHANGELOG |
| **The 5 remaining search misses**: better rule titles in the words people ask with, or a synonym glossary; a larger expansion model is untried | Open; content work, not engine work | Next | cantica-tech/catalyst:docs/results/2026-10-30-search-query-expansion.md |
| Live check of `serve` with the API client's secret: a realm token is answered and a foreign token refused | Open | Now | cantica-tech/catalyst:docs/results/2026-10-26-catalyst-docs-phase-6.md |
| Speed up full reads (about 2.5 min) | The kernel's batch `view` exists (0.120.0); the engine is to use it (not yet at 0.20.0) | Next | docs/catalyst-docs-progress.md |
| ~~Move to catalyst-users 0.11.0~~ | Done in 0.16.2 (0.11.0), then 0.16.3 (0.11.1) | — | pyproject.toml |
| The integration test needs `--identity-issuer` | Open | Next | the fix round of 2026-11-01 |
| Align ruff with the standard | Done 2026-10-31: `ruff==0.16.10` pinned and run by CI (0.16.1) | — | pyproject.toml |
| `serve` takes `localhost` and `127.0.0.1` as one loopback host | Done 2026-10-31 (0.16.1) | — | README |

### 8.1 Embedding without Ollama

Today every vector build embeds through Ollama (`ollama:nomic-embed-text`), reached over Ollama's OpenAI-compatible
HTTP API at `OLLAMA_BASE_URL` (default `http://localhost:11434/v1`). The engine needs no Ollama: it takes any Pydantic
AI embedding model, `--local-model` for what may embed private content, `--hosted-model` within the knowledge base's
"Hosted embedding up to" (catalyst's is "Local only").

| Alternative | How | Where it runs | Trade-off |
|---|---|---|---|
| **sentence-transformers** | `--local-model sentence-transformers:nomic-ai/nomic-embed-text-v1.5` (or a small model such as `all-MiniLM-L6-v2`) | In the engine's own process (PyTorch); no daemon, no HTTP | Simplest for CI and containers; no engine extra installs it yet, and PyTorch is a large dependency |
| **A local OpenAI-compatible server**: Hugging Face Text Embeddings Inference, vLLM, llama.cpp `llama-server --embeddings`, LM Studio, LocalAI | `OPENAI_BASE_URL=http://localhost:<port>/v1` and `--local-model openai:<model>` | A local server, as Ollama is | The same path as today; TEI or vLLM on a GPU is the fastest for large builds. The engine trusts `--local-model` and does not check that the URL is local |
| **OpenAI / Azure OpenAI** | `--hosted-model openai:text-embedding-3-small` (or `-3-large`), `OPENAI_API_KEY` | Hosted | Allowed only within `--hosted-up-to`; with `Public`, a public build could embed hosted while private builds stay local |
| **Cohere, Voyage AI, Google, AWS Bedrock** | Pydantic AI's `cohere:`, `voyageai:`, `google…:`, `bedrock:` embedding models | Hosted | Their client libraries are not among the engine's extras yet |

What a switch costs:

- **A full re-embed**: `--previous` reuses a vector only when the input and the model are the same. Even the same
  nomic model differs between Ollama (a quantised build) and sentence-transformers (full precision).
- **Search follows the build**: `search`, `mcp` and `serve` embed the question with the model the build's
  `manifest.json` names, so that model must be available wherever people search.
- **The public vector tarball**: its README names the query model, so consumers would change too; the Pages workflow
  would drop its Ollama install (sentence-transformers downloads its weights instead).

| Item | Status | Horizon | Source |
|---|---|---|---|
| A `[local]` extra (sentence-transformers) and a test, so a build needs no Ollama daemon | Proposed | Next | this section; cantica-tech/catalyst-kb-engine:src/catalyst_kb_engine/build/vectors.py |
| A check that a `--local-model` served over HTTP really is on a loopback or private address | Proposed | Next | same |
| Extras for the hosted providers (Cohere, Voyage AI, Google, Bedrock), if a knowledge base allows hosted embedding | Idea | Later | Pydantic AI's embedding models |
| Choose: keep Ollama, move to sentence-transformers (no daemon), or a GPU server (TEI/vLLM) for speed; then one full re-embed of each build | Owner decision | Next | — |

## 9. catalyst-docs — cantica-tech/catalyst-docs

| Item | Status | Horizon | Source |
|---|---|---|---|
| ~~Merge development to main (README chore)~~ | Done 2026-10-31 (#8–#10) | — | git |
| **Automate `record-site`**, e.g. a scheduled local job after the daily Pages run | Open | Next | cantica-tech/catalyst:docs/results/2026-10-30-catalyst-docs-public-build-recorded.md |
| ~~Bump `pages.yml` to engine 0.16.0; SHA-pin the actions~~ | Done 2026-10-31: engine 0.16.1 (site checked identical), every action by SHA, uv and MkDocs pinned | — | .github/workflows/pages.yml |
| ~~Lint CI~~ | Done 2026-10-31: the standards workflow (Markdown, YAML, workflows) | — | .github/workflows/standards.yml |
| ~~Re-verify guide pages 06–07~~ | Done 2026-10-31 | — | docs/guide/ |
| ~~Refresh this manual for kernels 0.120.0–0.121.0, SE 3.6.0, catalyst UI 0.73.0~~ | Done 2026-11-01 | — | docs/guide/manual/ |
| ~~Refresh this manual for kernel 0.133.0, SE 4.2.0, KBM 0.9.0, catalyst UI 0.86.0~~ | Done 2026-12-10 | — | docs/guide/manual/ |
| ~~Refresh this manual for kernel 0.142.0, SE 5.2.1, KBM 0.11.0, catalyst UI 0.98.1~~ | Done 2026-12-30 | — | docs/guide/manual/ |
| ~~Refresh this manual for kernel 0.144.0 and catalyst UI 0.98.4~~ | Done 2027-01-01 (this edition) | — | docs/guide/manual/ |
| **Merge `development` into `main` often**: the site is built from `main`, which stood at 2026-12-03 while the manual moved on | #15 merged 2026-12-30; a habit to keep | Ongoing | .github/workflows/pages.yml |
| ~~Re-sync `.standards/` to v0.1.3~~ | Done 2026-12-30 | — | .standards/VERSION |
| ~~Move `pages.yml` to engine 0.20.0, so the public vector build gains title vectors~~ | Done 2026-12-30 | — | .github/workflows/pages.yml |
| Reference fixtures: a source's import should name what it draws on, or repos opt fixtures out (the UI did, via `.catalystignore`) | Partly done | Later | cantica-tech/catalyst:docs/results/2026-10-26-catalyst-docs-phase-6.md |

## 10. Distribution repo and release infrastructure

| Item | Status | Horizon | Source |
|---|---|---|---|
| ~~Make `task release:vsix:publish` part of every UI release~~ | Done: step 5 of `task release:checklist` (catalyst UI 0.71.0) | — | cantica-tech/catalyst-ui:Taskfile.yml |
| ~~Module releases leave the module repositories~~ | Done in kernel 0.121.0: the distribution repository is their only home | — | cantica-tech/catalyst:CHANGELOG 0.121.0 |
| Refresh `catalyst/example/` (tempconv) to the `catalyst.toml`-only model and current `init` flags | Stale | Later | cantica-tech/cantica-tech:catalyst/example |
| Repo growth: GitHub counts 4.6 GB on 2026-12-29 (a clone was about 106 MB on 2026-11-01). The cause was `correlate/`: seven releases of about 775 MB each; catalyst's own are about 200 MB. ~~Keep `correlate`'s installers as release assets only~~ (done 2026-12-30). Rewrite the history or not ([80 §9.1](80-oddities.md)) | Owner decision | Later | repo |
| Run the security gate in the kernel's repository too ([40 §12.6](40-modules.md#126-the-gate-on-github-step-by-step)) | Waits for kernel 0.144.0 | Now | cantica-tech/catalyst-security:README.md |
| Let the security gate stop a change: `REPORT_ONLY` to `"false"`, and its job required on the branch | Owner decision, once the false alarms are known | Next | cantica-tech/catalyst-ui:.github/workflows/security.yml |
| Signed releases and an org-owned feed (shared with kernel R7) | Open | 1.0 | cantica-tech/catalyst:docs/roadmap.md R7 |
| Whether catalyst-users, catalyst-mcp and catalyst-kb-engine are distributed here | Open question | Later | repo |

---

## 11. Open points in the public decision records

The kernel's `docs/decisions.md` has no open question: every row is decided. The open points recorded in a public decision file or roadmap are:

| Point | Where it is recorded | Blocks |
|---|---|---|
| A legal trademark search (USPTO, EUIPO) for "Catalyst Studio" before any filing | cantica-tech/catalyst-ui:docs/decisions.md C3; docs/design/25-brand-spike.md | The brand chain (§5.2) |
| Placing P2 at R6.E or R7, recorded as "a proposal for the owner" | cantica-tech/catalyst-ui:docs/roadmap.md | The UI's 1.0 plan |
| Desktop auto-update feed: Azure Blob or GitHub Releases | cantica-tech/catalyst-ui:docs/desktop.md | Desktop updates |

## 12. Parked or post-1.0

- **Risk-management module.** Kept but out of scope (decision B1).
- **Plugin system.** Removed; catalyst-git is an optional extension (ADR-022).
- **The `tags:` field.** Decided in B4, never built, and folded into design 31's tags and tag workflows.
- **ADR parking-lot topics.** These come from `docs/adr/PARKING.md`; that file is stale, so treat them as ideas only:
  - a deployment registry and federation;
  - cross-deployment rule imports;
  - metrics and alerting;
  - a compliance log format;
  - a GraphQL API;
  - mobile and offline use;
  - LLM-assisted rule writing.
- **UI: sandboxed module UI (R6.29), R6.E, and a real-time multi-user feed.**
- **kb-engine:** an LLM query expansion bigger than 3B.

---

## 13. Recommended sequence

The order puts what unblocks the most first and hygiene early: hygiene is cheap and makes every document trustworthy for whoever takes over. The 1.0 gate goes last, because it needs humans.

The phases and what each waits on:

```mermaid
flowchart TD
    A1["A1 Merge chore-only branches (done)"] --> A2["A2 Fix drift (done, except the UI .standards)"]
    A2 --> B3["B3 UI releases with the vsix published (done, 0.70 to 0.73)"]
    A2 --> A0["A0 Next kernel round (done, 0.122.0 and 0.123.0)"]
    A2 --> U0["U0 catalyst-users 0.11.x in catalyst-mcp and kb-engine (done)"]
    A2 --> C4["C4 --json on the write verbs that lack it"]
    C4 --> C5["C5 agent run log, coverage counts (done, 0.78.0)"]
    C4 --> C7["C7 Table rows as entities"]
    C7 --> D8["D8 Designs 31, 30, 32 phase 5"]
    D8 --> D9["D9 Design 33 phases 3 and 4, a real landing"]
    C4 --> D10["D10 Studio editor"]
    D8 --> D10
    D9 --> D10
    A2 --> E11["E11 Refresh beta, trial, newcomer test"]
    E11 --> E14["E14 Declare format 1.0, tag 1.0"]
    E12["E12 Copilot and Gemini adapters (done, 0.125.0)"] --> E14
    E13["E13 Release feed and signing"] --> E14
```

**Phase A — hygiene.** No design work. Done on 2026-10-31 and 2026-11-01, except where said.

1. ~~Merge the chore-only development branches into main (catalyst-mcp, kb-engine, catalyst-docs).~~ Done.
2. ~~Fix the drift~~ — done: `.standards` v0.1.2 in catalyst, Node 24, ruff pins, `docs/adr` statuses, PARKING.md, the R6 row, the UI README and desktop.md, the catalyst-mcp design steps, KBM's §6. v0.1.3 everywhere since 2026-12-30.
3. ~~**The next kernel round** (§2.6): `identity status` agreeing with `whoami`, `SYNCHRONIZE.md` journaled by the release steps, the `fw-PLUGINS` rules retired, the flaky test, one create command per type.~~ Done in 0.122.0–0.124.0; the KBM fixture at 0.11.0 since 2026-12-30.
4. ~~**catalyst-users 0.11.0** in catalyst-mcp and catalyst-kb-engine; the Windows password command in catalyst-users.~~ Done: catalyst-mcp 0.4.2, catalyst-kb-engine 0.16.2/0.16.3, catalyst-users 0.11.1.
5. ~~Left from hygiene (2026-12-29): `.standards`, KBM's README, the KBM fixture, design 27's status line, the extension's README, the `pages.yml` engine pin.~~ Done 2026-12-30. Left: the size of the distribution repository (§10).

**Phase B — the next UI release.**

- ~~Release the next UI version with `release:vsix:publish` as part of the release.~~ Done for every release, 0.70.0–0.98.4; `task release:checklist` keeps it so.

**Phase C — engine items owed to the UI.** One kernel release each.

- **4.** ~~`check --json` with the entity~~ (0.78.0), then `--json` on the write verbs that lack it (~~`analysis`~~ 0.125.0, ~~`module`~~ and ~~a `module upgrade` dry run~~ since 0.58.0–0.60.0).
- ~~**5.** A run log kept by `agent run`; coverage counts.~~ Done in 0.78.0 (REQ-000050).
- ~~**6.** `init` from an installed runtime, which unblocks catalyst-mcp.~~ Done in 0.120.0.
- **7.** Table rows: links from `Linked`, then `edit` and `history` on rows.

**Phase D — finish the decided designs.**

- **8.** Design 31's later phases: workflowed edits and retirements, tags and tag workflows. Then design 30's user groups and filtered reads, and design 32 phase 5.
- **9.** Design 33 phases 3–4 and **one real landing run** on a served criterion.
- **10.** The Studio editor (UI design 26) on top of 4, 8 and 9.

**Phase E — 1.0 readiness.** In parallel; gated on people and keys.

- **11.** ~~Refresh `beta/` for the post-R3 verbs~~ (done in 0.120.0). Start the **multi-user trial**: the owner plus at least one human, 4 weeks. Measure the newcomer's first traced change with an outside newcomer.
- ~~**12.** Copilot and Gemini CLI `agent run` adapters (B2).~~ Done in 0.125.0 (REQ-000120).
- **13.** The release feed plus signing: kernel and modules (R7, R4.9 N4), desktop signing and auto-update.
- **14.** After a clean trial: **declare format 1.0**. That flips the manual-change detection and legacy pointers to errors. Then tag 1.0.

**Ongoing.** These run alongside every phase:

- search-quality content work (the 5 remaining misses);
- automate `record-site`; ~~bump `pages.yml` to engine 0.16.0~~ (0.20.0, done);
- ~~CI for KBM and catalyst-docs~~ (done);
- the brand chain, once counsel is chosen;
- ~~the SE repo cleanup~~ (done in 3.5.0);
- ~~the Marketplace, if the owner decides to publish (it stopped at 0.66.0)~~ (0.98.4 published, 2027-01-01).
