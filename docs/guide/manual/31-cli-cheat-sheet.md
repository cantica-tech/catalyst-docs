---
title: "31 — The catalyst CLI cheat sheet: every command, by need, by domain and by role (kernel 0.133.0)"
classification: Public
---

Every command of the `catalyst` command line, four ways:

1. **[I need to …](#part-1-i-need-to)** — what you want to do, and the command that does it.
2. **[Commands by domain](#part-2-commands-by-domain)** — every command, subcommand and option, grouped by
   what it works on, with what each one does in detail.
3. **[Which commands earn their place](#part-3-which-commands-earn-their-place)** — each command marked as
   one to keep, plumbing, redundant, misnamed, or to retire, with the reason and what replaces it.
4. **[Who can run what](#part-4-who-can-run-what)** — which role may run each command, the single-user
   jōshi (or duke, or duchess) included.

**Version.** Kernel `0.133.0` (released 2026-12-09), software-engineering module 4.2.0. The command tree was
read from the CLI's own parser (`scripts/catalyst/__main__.py`, `build_parser()`) on 2026-12-10: 64 top-level
commands, 126 leaf commands. Since 0.128.0 the releases added `guide` (0.129.0), `module audit` and the
roles each owner declares (0.130.0), `gate --up-to-date` (0.131.0), `setup` and `init`'s proposal, providers and
gates (0.132.0), and the `subsections_have` guard and guards that apply from a date (0.133.0)
(`cantica-tech/catalyst:CHANGELOG.md`). catalyst's own `scripts/check_cheat_sheet.py` (run by its test suite when
this repository is checked out beside it) fails when the CLI has a command this page does not name. The
descriptions come from `framework/kernel/CLI.md`. For every detail (JSON payloads, exit codes per case, file
formats), [chapter 30](30-cli-catalyst.md) and `CLI.md` are the reference; this page is the map.

## Marks

| Mark | Meaning |
|---|---|
| ✅ | Keep: it does one clear thing nobody else does. |
| ⚙️ | Plumbing: called by hooks, agents, CI or another command. A person rarely types it, and it is fine as it is. |
| 🔀 | Redundant: another command does the same, or a superset. Merge it into that one. |
| 🔧 | Keep the function, change the shape: a confusing name, a name clash, or a single-verb group. |
| 🗑 | Retire: legacy, a stub that only refuses, a one-time migration bridge, or nothing calls it. |
| 🧪 | A test-only option visible in the public CLI. |

Part 3 gives the reason behind every mark other than ✅.

## Before you start

**How to run it.** In a deployed project, `catalyst <args>` is the launcher `~/.catalyst/bin/catalyst`, which
runs the project's own pinned version (its criterion's `.venv`). In catalyst's own checkout:
`task catalyst -- <args>` or `PYTHONPATH=scripts python3 -m catalyst <args>`. `catalyst --version` prints the
version, `+g<sha>` for a build from git.

**Where it works.** Every command works on the deployment found at or above the current directory: the
nearest `catalyst.toml`, whose criterion lives in `~/.catalyst/projects/<name>/criterion`.

**Global options** (before the subcommand):

| Option | What it does |
|---|---|
| `--project <dir>` | Start the search for `catalyst.toml` in `<dir>` instead of the current directory. |
| `--working-copy <dir>` | Work on a bare criterion checkout (a directory with `version.txt` and `rules/`) with no project around it, as the criterion's CI does. Only `check`, `validate`, `index`, `journal verify`, `criterion integrity` and `criterion combined` accept it. |
| `--version` | Print the CLI's version. |

**Options most writing verbs share** (`new`, `rename`, `edit`, `status set`, `link`, `unlink`, `restore`,
`approve`, `propose`, `reconcile`, and many admin verbs):

| Option | What it does |
|---|---|
| `--as <username>` | Sign as this identity. It may only name the identity catalyst-users verifies right now (you, logged in); it never signs for someone else. |
| `--intent <text>` | Why the change is made. Repeatable; written into the journal. Fewer than three words draws a warning. |
| `--tier <tier>` | The change's ceremony tier, one the active module declares (software-engineering: `chore`, `fix`, `feature`; knowledge-base: `chore`, `kb`, `build`). Defaults to the tier the artifact's type opens. |
| `--command </name>` | The slash command this change runs for, journaled, and the grant checked. |
| `--preview` | Do the change on a scratch copy and report what it would do; keep nothing. The same as `catalyst try <verb …>`. |
| `--forewarned` | Try it first, then make it anyway; the journal entry records the `check` findings it adds. |
| `--json` | Machine-readable output on stdout (a JSON Schema in `spec/` describes each payload). |

**Exit codes.** `0` success · `1` failure (a check failed, a refusal, git failed) · `2` usage error (and
`hook stop` when it blocks) · `3` needs your assent: the command printed what it would publish; re-run with
`--yes` once you agree · `4` no deployment found.

**Signing.** Writing verbs sign as the person logged in with `catalyst identity login`, else as the
machine's system account (`catalyst-users setup`), and say so on stderr. With neither, nothing is signed;
read-only verbs still work.

---

## Part 1: I need to

### Work alone (single-user: jōshi, duke or duchess)

Since kernel 0.126.0 (fw-IDENTITY-000016).

| I need to … | Run |
|---|---|
| install a criterion for just me, with no catalyst-users | `catalyst init --name <name> --module <id> --mode duke` (or `duchess`, `jōshi`) |
| make an existing criterion single-user (I am an admin there) | `catalyst identity single --mode duchess` |
| change my title (same rights) | `catalyst identity single --mode jōshi` |
| work on my new laptop | `catalyst identity rebind` |
| hand the criterion to a team (catalyst-users) | `catalyst identity login --issuer <url>`, then `catalyst identity multi --issuer <url>` |
| go back to the provider it had before | `catalyst identity multi` |

### Get started on a project

| I need to … | Run |
|---|---|
| choose this machine's repository provider (hosted, a local Forgejo, plain git) | `catalyst setup --repository hosted\|local\|git --yes` |
| install catalyst into a project (only when asked: law L8) | `catalyst init --name <name> --module <module-id> --git-username <u> --rule-doc <file>:<prefix> --agent <agent>`: it proposes and exits `3`; re-run with `--yes` once agreed |
| install with a self-hosted product repository | `catalyst init … --provider forgejo --provider-api http://host/api/v1 --yes` |
| install with a pull-request gate off | `catalyst init … --gate-criterion-prs off` (or `--gate-merge-moves`, `--gate-merge-checks`) `--yes` |
| see which modules `init` can find | `catalyst init --name <name>` (without `--module`, it lists them) |
| install the kernel only, a module later | `catalyst init --name <name> --no-module …`, then `catalyst module install <source>` |
| get a project ready on this machine after `git clone` | `catalyst open` |
| fetch the shared copy first, then get ready | `catalyst open --fetch` |
| record which agent I use for this project | `catalyst open --agent claude-code` |
| know where the project's criterion is | `catalyst where` |
| build the runtime and the launcher once per machine | `catalyst runtime install` |
| get the faster runtime when upgrading from 0.144.0 or older, once per machine and before any sync | `python3 <0.144.1's catalyst.pyz> runtime install` |
| see which runtimes are installed | `catalyst runtime status` |
| free disk space from unused runtimes | `catalyst runtime prune` (lists), then `catalyst runtime prune --yes` |
| wire catalyst into my agent (MCP server and hooks), once per machine | `catalyst agent install claude-code` (or `copilot`, `vscode`, `cursor`, `codex`, `gemini`, `vibe`, `qwen`, `junie`, `grok`, `devin`, `kimi`, `kiro`, `antigravity`, `amp`, `cline`, `augment`, `zed`) |
| see which agents have catalyst, and which run headless | `catalyst agent status` |
| run a catalyst command from Copilot CLI's slash menu (since 0.141.0) | `/catalyst check-rules`, once `catalyst agent install copilot` has been run again |
| unwire an agent | `catalyst agent uninstall <agent>` |
| install the git commit-msg hook | `catalyst hook install` (preview), then `catalyst hook install --yes` |
| stop another agent session's unjournaled work from blocking mine (Claude Code since 0.138.0, Copilot since 0.144.0) | `catalyst agent install claude-code` or `copilot` again: it wires `catalyst hook edit`, since 0.144.0 for shell commands too |
| create a VS Code workspace's shared criterion | `catalyst workspace init <name>.code-workspace` |
| see which folders of a workspace are members | `catalyst workspace status <name>.code-workspace` |
| bring a workspace criterion's kernel version up to the installed catalyst (since 0.137.6) | `catalyst workspace upgrade <name>.code-workspace` |
| fetch a member criterion's workspace criterion (CI) | `catalyst workspace fetch --criterion <dir>` |

### Sign in

| I need to … | Run |
|---|---|
| point the deployment at catalyst-users | `catalyst identity configure --provider keycloak --issuer https://<host>/realms/<realm>` |
| log in (browser and code) | `catalyst identity login` |
| log in with username and password | `catalyst identity login --password --username <u> --password-command "<cmd printing it>"` |
| log in before a project exists (before `init`) | `catalyst identity login --issuer <url>` |
| start catalyst-users on this machine, and log the start (since 0.127.0) | `catalyst identity start --dir <catalyst-users checkout>` (later: `catalyst identity start`) |
| stop catalyst-users on this machine, and log the stop (since 0.135.0) | `catalyst identity stop` (or `--dir <catalyst-users checkout>`) |
| see the latest command that started or stopped catalyst-users | `catalyst identity start --last` |
| see or change how this machine rotates catalyst's command logs and journal shards (since 0.136.0) | `catalyst settings show`, `catalyst settings set rotation.logs.period weekly`, `catalyst settings reset rotation.logs.period` |
| find what catalyst ran, and how it ended (since 0.136.0) | `~/.catalyst/projects/<part>/logs/commands.log` (`catalyst-core`, `catalyst-ui`, `catalyst-<module>`): one JSON line per run; `~/.catalyst/logs/<part>/` before 0.137.0 |
| know whether I am logged in, and whether the provider confirms it | `catalyst identity status` |
| see my userid, groups, roles and grants | `catalyst identity whoami` |
| log out | `catalyst identity logout` |
| print the roles to provision in catalyst-users | `catalyst role document` |

### Know where the project stands

| I need to … | Run |
|---|---|
| run every check (structure, chain, journal, indexes, unrecorded commits) | `catalyst check` |
| fail on warnings too | `catalyst check --strict` |
| check only the traceability chain | `catalyst validate` |
| see what waits for a person (approvals, cases, unrecorded work, overdue items, merge proposals) | `catalyst inbox` |
| see the open work, missing links and rules nobody works on | `catalyst backlog` |
| get usage numbers (actors, tiers, traced commits) | `catalyst report` (optionally `--since 2026-11-01`) |
| produce an audit pack (each rule's chain, the record's integrity) | `catalyst audit --html audit.html` |
| make a README badge | `catalyst badge --metric check --out badge.svg` (or `--metric chain`) |
| see which commits changed product files without a journal entry | `catalyst unrecorded` |
| see what the deployment is behind on (layout, unjournaled files, templates, `.criterion/` paths, migration steps) | `catalyst migrate --kernel <kernel>` |

### Find and read things

| I need to … | Run |
|---|---|
| list artifacts of a type | `catalyst list REQ` (prefix, name or folder) |
| list them filtered | `catalyst list REQ --filter Status=open --filter "Title=*login*"` |
| list rules, signers, roles or templates | `catalyst list rule` · `catalyst list user` · `catalyst list role` · `catalyst list template --type REQ` |
| list everything | `catalyst list all` |
| find artifacts by conditions (since 0.143.0) | `catalyst query BUG --where "Status not in Fixed, Closed" --where "Opened at least 2026-12-01"` |
| find them by what they cite | `catalyst query BUG --where "Targets.domain is AUTH" --select id,title,Status` |
| count them by a field | `catalyst query REQ --count-by Status` |
| read one artifact or rule, its links both ways and its history | `catalyst view REQ-000030` (a short ID works when unambiguous) |
| read several at once | `catalyst view REQ-000030 STEP-000041 br-AUTH-000003` |
| see what went wrong in a file before changing it | `catalyst brief <file>` (`--all`; `--type BUG --order Severity` until a module declares its types) |
| see what an entity rests on and what rests on it | `catalyst impact REQ-000030` (`--up`, `--down`, `--depth 2`) |
| get the whole chain as data (rules, domains, artifacts, types) | `catalyst graph --json` |
| understand a law, an invariant, a meta-rule or an ID | `catalyst why L3` · `catalyst why INV-17` · `catalyst why rr-META-012` · `catalyst why REQ-000030` |
| read just what one slash command needs | `catalyst spec check-rules` (`catalyst spec` lists them) |
| read the rules every command shares | `catalyst spec --general` |
| see the deployed entity definitions | `catalyst definition list` |
| see the modules' writing guides (since 0.129.0) | `catalyst guide list` · read one with `catalyst guide show instruction-files` |
| get the guide for a file I am about to write | `catalyst guide for .github/copilot-instructions.md` (prints nothing for a file no guide covers, such as code) |
| see the installed modules | `catalyst module list` |

### Create and change artifacts

| I need to … | Run |
|---|---|
| create an artifact | `catalyst new REQ --title "Users can reset their password" --field Feature=FEAT-000004 --intent "…"` |
| create one a module reserves to its own command | `catalyst new BUG --title "…" --command /create-bug --field Targets=br-AUTH-000003` |
| see what creating it would do first | add `--preview` |
| change its title (the ID stays; heading, Name, Filename and file follow) | `catalyst rename REQ-000030 --title "…"` |
| change a plain field or a section | `catalyst edit REQ-000030 --field Assignee=alice --section "Description=…"` |
| replace a section from a file | `catalyst edit REQ-000030 --section-file "Description=desc.md"` |
| move it to another status | `catalyst status set REQ-000030 in-progress` |
| move it through the states in between | `catalyst status set REQ-000030 done --through` |
| force a status outside the workflow, or past a failing guard (journaled) | `catalyst status set REQ-000030 done --force` |
| cite IDs in a reference field (keeps the back-reference) | `catalyst link STEP-000041 Tests TEST-000012` |
| stop citing them | `catalyst unlink STEP-000041 Tests TEST-000012` |
| put an entity back as it was | `catalyst restore REQ-000030 --to 2026-11-20T10:00:00Z` (or `--to '#3'`, after its 3rd change) |
| fix back-references that disagree with their sources | `catalyst repair derived` |
| regenerate the entity indexes | `catalyst index regen` |
| check whether the indexes are stale | `catalyst index regen --check --diff` |
| get the next ID for a type made by hand | `catalyst id next RECON` (`--peek` to look without reserving) |
| get the next rule ID | `catalyst id next-rule br AUTH` |

### Record work in the journal

| I need to … | Run |
|---|---|
| journal a file I changed by hand (a rule document, say) | `catalyst journal append --command /create --action update --artifact br-AUTH-000003 --intent "…" --file rules/business-rules.md --target br-AUTH-000003 --tier fix` |
| adopt a commit made outside catalyst | `catalyst journal adopt HEAD --intent "…" --tier chore` |
| adopt a range of commits | `catalyst journal adopt abc123..def456 --intent "…"` |
| read the journal, filtered | `catalyst journal show --since 2026-11-01 --actor alice --rule br-AUTH-000003` |
| read one entity's full history with content diffs | `catalyst journal show --artifact REQ-000030 --content` |
| verify the journal's hash chains | `catalyst journal verify` (`--legacy` lists the old entries' warnings) |
| rebuild the whole tree as it stood at a time, into a side directory | `catalyst journal restore 2026-11-20T10:00:00Z /tmp/then` |
| remove a secret journaled by mistake (rotate it first) | `catalyst journal redact <blob-sha> --intent "leaked token"` |
| make sure `git gc` never drops journaled content | `catalyst journal pin` (`--share` also merges and pushes the pins) |

### Review, approve and decide

| I need to … | Run |
|---|---|
| propose a change someone else decides | `catalyst propose REQ-000030 --from new-version.md --intent "…"` |
| try a change without keeping it | `catalyst try status set REQ-000030 done` (`--keep` keeps the scratch copy) |
| try accepting a proposal | `catalyst try --proposal RECON-000007 --as <me>` |
| accept, edit, reject, revise or close a case | `catalyst reconcile RECON-000007 accept` · `accept-with-edits --from f.md` · `reject` · `propose --text "…"` · `close` |
| approve an entity's current version under a gate | `catalyst approve br-AUTH-000003 --gate auth-review` |
| see which gates cover it and what is missing | `catalyst approvals br-AUTH-000003` |
| set how changes land (pull requests, review, merge) | `catalyst landing init --policy standard` |
| see the landing policy in force | `catalyst landing show` |
| see which role decides each part of an entity | `catalyst merge table REQ` |
| let the roles decide their parts, in this criterion | `catalyst merge on` |
| stop that | `catalyst merge off` |
| see what that would have decided where two people's work met | `catalyst merge report --since 2027-01-01` |

### Share the criterion with others

| I need to … | Run |
|---|---|
| see how the criterion is shared and what the driver can do | `catalyst share info` |
| compare my criterion with the shared copy | `catalyst share status --fetch` |
| bring in others' changes | `catalyst share pull` |
| publish my changes (a pull request on git) | `catalyst share push -m "…"` (preview), then `… --yes` |
| publish a local-only criterion for the first time | `catalyst share create git@host:org/x-criterion.git --protect --yes` |
| share through a catalyst server instead | `catalyst share create https://catalyst.example.org --driver serve --as <me> --yes` |
| bring a shared criterion to this machine | `catalyst share join` (or `catalyst open`) |
| keep my token for a catalyst server | `catalyst share login https://catalyst.example.org` |
| check that a merge lost no ID, index row or journal line | `catalyst criterion integrity` |
| see what pull requests merged one after the other made wrong together | `catalyst criterion combined` |
| protect the criterion's shared branch (GitHub) | `catalyst criterion protect --yes` |

### Change the source by hand, and settle what catalyst finds

Since kernel 0.126.0 (fw-STRUCTURE-000035, 000036). Edit, add and delete files by hand and commit as you like: the
commit hook writes catalyst's signals into the message (`Catalyst-Note: -1` always, `Catalyst-Warning: 0`,
`Catalyst-Break: 1`), even into a message typed in your editor. No ID or `chore:` needed.

| I need to … | Run |
|---|---|
| commit a change made by hand | `git commit` (the hook writes the commit-note) |
| commit anyway past a break I could settle (I hold the rule grant) | add a `Catalyst-Ack: <why>` line to the message |
| onboard the source's new commits (Criterion Admin, Admin, or the jōshi) | `catalyst monitor --branch main` |
| onboard them and have my agent review each one | `catalyst monitor --branch main --review` |
| onboard from the branch as last fetched | `catalyst monitor --branch main --no-fetch` |
| see what an agent reviews a commit with (its diff, the rules its files serve) | `catalyst review <commit>` |
| record a break or warning found after the commit (the monitor's review) | `catalyst signal add <commit> --kind break --subject <rule> --text "…"` |
| see the warnings and breaks nobody settled | `catalyst signal list` (`--all` also the settled ones) |
| settle them: the code was fixed | `catalyst signal settle <commit> --how code --by <commit> --intent "…"` |
| settle them: a rule was amended or created (rule grant) | `/rule amend <rule>` or `/rule create …`, then `catalyst signal settle <commit> --how rule --by <rule>` |
| dismiss them: not a real break (rule grant) | `catalyst signal settle <commit> --how dismiss --intent "…"` |

### Gate the product's commits and pull requests

| I need to … | Run |
|---|---|
| fail commits that cite no artifact or rule ID and carry no commit-note | `catalyst trace main..HEAD` |
| the same where CI has no criterion | `catalyst trace "$range" --pattern-only` |
| fail a pull request that breaks the block rules | `catalyst gate "$BASE_SHA..$HEAD_SHA"` |
| see every gate of the project: approval gates, pull-request gates and the landing policy | `catalyst gate --list` (since 0.143.0) |
| see the pull-request gate rules in force and where they come from | `catalyst gate --rules` |
| see the status moves merges propose | `catalyst gate --proposals` (`--from-provider` adds squash and rebase merges) |
| decline a move a merge proposes (artifact owner only) | `catalyst gate --decline <merge> <artifact> --intent "…"` |
| clear an acknowledged break so the gate passes (rule grant) | `catalyst signal settle <commit> --how dismiss --intent "…"` (or `--how rule --by <rule>`) |
| make the gate a required check on the product's main branch | `catalyst gate --protect` (preview), then `--yes` |
| ... and also require pull requests' branches to be up to date with it | `catalyst gate --protect --up-to-date` (preview), then `--yes` |
| fail a release on any unrecorded commit | `catalyst unrecorded --strict` |

### Check for secrets, vulnerabilities and what must not be published

With the security module installed ([40 §12](40-modules.md#12-module-security-sec); 0.1.1) and its program trusted on
this machine. Everything here is also a slash command, except the gate, `released` and the listings.

| I need to … | Run |
|---|---|
| let this machine run the module's program, once per version | `catalyst module trust security`, then with `--yes` |
| install the tools the project chose | `catalyst security setup` (shows every download), then with `--yes` |
| see which tool does which check, and whether each works here | `catalyst security tools` |
| check the whole project, its git history included | `catalyst security scan` (`--refresh` when a public list is missing or too old) |
| check only what I changed since the last commit | `catalyst security scan --changed` |
| keep the findings as records, and close those that are gone | `catalyst security scan --record` |
| check a package, a site or a document before publishing it | `catalyst security publish-check <path> --audience public\|customers\|internal` |
| check a container image before pushing it | `catalyst security publish-check docker:<name>` (`--contents <folder>` also writes its SBOM) |
| keep checking an image once it is released | `catalyst security publish-check docker:<name> --target <SCAN-id> --release <version>` |
| check a pull request before opening it, or in CI | `catalyst security gate origin/main..HEAD` |
| run the daily check, released images included | `catalyst security watch` (`--record` to keep it) |
| stop checking a version that is no longer supported | `catalyst security released --end <version> --reason "…"`, then with `--yes` |
| see which AI models the project names, and whether each may be used here | `catalyst security models` |
| see the red and black lists | `catalyst security lists` |
| see what is still to fix, most severe first | `catalyst security findings` |
| accept a risk until a date, at most 90 days away when critical or high, a year otherwise | `catalyst security triage <FIND-id> --accept --until <YYYY-MM-DD> --reason "…"`, then with `--yes` |
| say that a finding is not a real problem | `catalyst security triage <FIND-id> --false-positive --reason "…"`, then with `--yes` |

### Upgrade catalyst and modules

| I need to … | Run |
|---|---|
| see what a kernel upgrade would change | `catalyst sync plan --kernel <checkout>/framework/kernel` (or a `kernel-vX.Y.Z.zip`, or a version `X.Y.Z` fetched from the distribution) |
| apply it (the mechanical half of `/sync-framework`) | `catalyst sync apply --kernel <…>` |
| upgrade the kernel and a module together | `catalyst sync apply --kernel <…> --module <dir, zip, git-url@ref or id@X.Y.Z>` |
| see a module's newer releases | `catalyst module available software-engineering` |
| upgrade one module | `catalyst module upgrade software-engineering --plan`, then without `--plan` |
| check that the module trees are untouched | `catalyst module verify` |
| let this machine run the program behind a module's command group (since 0.143.0) | `catalyst module trust <id>`, then with `--yes` |
| audit a module checkout's role ownership (its own roles only; since 0.130.0) | `catalyst module audit ../catalyst-<id>` |
| take the mechanical migration steps (layout, templates, `.criterion/` paths) | `catalyst migrate --apply --kernel <…>` (`--template all` adds the module's new templates) |
| convert a flat `catalyst.toml`, which no other command reads since 0.141.0 | `catalyst migrate --apply` (journaled, not committed; in 0.140.0, add `--sections`) |
| record, once, the files an install by 0.139.0 or older did not journal, so that `check` reports a hand edit to them | `catalyst migrate --apply` (its `journal` step; files changed or added by hand are listed for a person) |
| refuse a module's new template for good | `catalyst migrate --decline <prefix>` |
| keep a line naming `.criterion` as written (a quoted example) | `catalyst migrate --keep <file>:<line>` (the file relative to the criterion; without `:<line>`, every such line of it) |
| list the judgment steps since a version | `catalyst migrate --since 0.120.0` |
| move one entity type's definition to another version | `catalyst definition migrate <type> <version>` |
| move a deployed guide to another template version | `catalyst guide migrate <name> <version>` |
| keep a file safe from the next sync | `catalyst freeze <item>` · undo with `catalyst unfreeze <item>` |

### Run commands through an agent

| I need to … | Run |
|---|---|
| run a slash command through my agent, non-interactively, with its cost | `catalyst agent run check-rules` |
| see the runs I made and what they cost | `catalyst agent runs --limit 20` |
| run a criterion task (Taskfile) from the project root | `catalyst task check-rules -- <args>` (`catalyst task` lists them) |
| serve catalyst to an agent over MCP | `catalyst mcp` (the agent starts it; you never do) |

### Analyse existing code

| I need to … | Run |
|---|---|
| open an analysis | `catalyst analysis start src/ --mode incremental --passes 2 --name auth` |
| record a blind pass's findings | `catalyst analysis record ANALYSIS-000003 --pass A a.json` |
| compare the two passes | `catalyst analysis diff ANALYSIS-000003` |
| store the reconciled list | `catalyst analysis reconcile ANALYSIS-000003 reconciled.json` |
| record the user's decision on a finding | `catalyst analysis decide ANALYSIS-000003 F1 accept --artifact br-AUTH-000009` |
| close it | `catalyst analysis close ANALYSIS-000003` |
| stop it | `catalyst analysis abandon ANALYSIS-000003 --reason "…"` |
| see where it stands | `catalyst analysis status ANALYSIS-000003` · `catalyst analysis list` |

### Run a catalyst server

| I need to … | Run |
|---|---|
| serve criteria to several people | `catalyst serve --criterion <project> --identity-issuer <url>` |
| serve this project's criterion read-only, for a local UI | `catalyst serve --local` (`--static <dir>` also serves a page) |
| issue, list or revoke a user's token | `catalyst serve token issue <userid>` · `serve token list` · `serve token revoke <n>` |
| create, escrow or recover the membership ledger's key | `catalyst serve key init` · `serve key escrow --holder a --holder b --threshold 2 --out shares/` · `serve key recover --share f1 --share f2` |
| open and check the membership ledger | `catalyst serve members open --yes` · `serve members check` · `serve members fingerprint` |
| connect the server to the repository it lands in | `catalyst serve landing connect <repo-url> --forge github --token-command "<cmd>" --yes` |
| follow the server's landings | `catalyst serve landing list` · `serve landing tick` · `serve landing retry <n>` |
| manage a served criterion's members | `catalyst members list` · `members add <user> --reason "…"` · `members remove <user> --reason "…"` |

### Move or rename a project

| I need to … | Run |
|---|---|
| move a legacy deployment (`.criterion`, `*.catalyst` pointer) into `~/.catalyst` | `catalyst move --to-home` (or `catalyst migrate --apply`) |
| rename a project | `catalyst move --name <new-name>` |

---

## Part 2: Commands by domain

Domains, in the order a project meets them:

1. [Setup and the machine](#1-setup-and-the-machine): `init`, `open`, `where`, `runtime`, `move`, `workspace`
2. [Agents](#2-agents): `agent`, `mcp`, `task`, `hook`
3. [Identity and people](#3-identity-and-people): `identity`, `user`, `role`, `userid`
4. [Checks, reports and CI gates](#4-checks-reports-and-ci-gates): `check`, `validate`, `unrecorded`, `trace`,
   `gate`, `report`, `audit`, `badge`
5. [Reading](#5-reading): `list`, `query`, `view`, `backlog`, `graph`, `impact`, `brief`, `inbox`, `why`, `spec`
6. [Writing entities](#6-writing-entities): `new`, `rename`, `edit`, `status`, `link`, `unlink`, `restore`,
   `repair`, `index`, `id`
7. [The journal](#7-the-journal): `journal`
8. [Review, approvals and decisions](#8-review-approvals-and-decisions): `try`, `propose`, `reconcile`,
   `approve`, `approvals`, `landing`, `merge`
9. [Upgrades and the framework](#9-upgrades-and-the-framework): `sync`, `migrate`, `module`, `definition`,
   `recompose`, `freeze`, `unfreeze`
10. [Sharing](#10-sharing): `share`, `criterion`
11. [The server](#11-the-server): `serve`, `members`
12. [Analysis](#12-analysis): `analysis`
13. [Commands a module adds](#13-commands-a-module-adds): `security` (the security module)

### 1. Setup and the machine

#### `catalyst init` ✅

Installs catalyst into the project at the current directory. Only ever on an explicit request (law L8). It
creates the criterion in `~/.catalyst/projects/<name>/criterion` (its own git repository, with its runtime),
writes `catalyst.toml` into the project and nothing else, seeds the module, composes the governing documents,
and journals the install. Since 0.132.0 it proposes first: without `--yes` it prints the project, the module,
the installer, the repository providers and the three pull-request gates (each with where it came from) and
exits `3`.

| Option | What it does |
|---|---|
| `--name <name>` | The project's name: `[project]` `name` in `catalyst.toml`, and the criterion's folder. |
| `--module <id>` | The process module to install (e.g. `software-engineering`, `knowledge-base`). Without it, `init` lists the modules it finds. |
| `--no-module` | Install the kernel only (`catalyst module install` adds a module later). Give exactly one of `--module`/`--no-module`. |
| `--module-dir <dir>` | Where the module is, when it is not checked out beside the project or catalyst as `catalyst-<id>`. |
| `--kernel <dir>` | The `framework/kernel` to install from (default: this checkout's, else the one this CLI carries). |
| `--user <name>` | The installer's name as catalyst-users knows them (default: `git config user.name`). |
| `--git-username <u>` | The installer's username (default: `--user`). |
| `--rule-doc <file>:<prefix>` | A rule document and its ID prefix, e.g. `business-rules:br`. Repeatable. |
| `--test-locations <path>` | Where the project's tests live (Rules-of-Rules §2). |
| `--agent <id>` | The agent in use, recorded in `catalyst.toml` (wiring the agent is `catalyst agent install`). |
| `--identity-issuer <url>` | The catalyst-users issuer people sign through. Log in first: `catalyst identity login --issuer <url>`. |
| `--identity-client <id>` | Its public client with the device grant (default `catalyst-cli`). |
| `--catalyst-client <id>` | The client whose roles are catalyst grants (default `catalyst`). |
| `--no-runtime` | Don't fill the criterion's `.venv` now (`catalyst runtime install` later). |
| `--mode duke\|duchess\|jōshi` | A single-user criterion (since 0.126.0): this machine's local account is its one person, the jōshi, with every right; no catalyst-users. Refused with `--identity-issuer`. |
| `--at <dir>` 🗑 | Legacy layout: a criterion in an agent-owned location behind a `.criterion` symlink. |
| `--userid <id>` 🧪 | Fix the first userid (reproducible examples and tests). |
| `--provider github\|gitlab\|forgejo\|git` | The product repository's provider, recorded as `product_provider` (since 0.132.0). Default: `origin`'s public host, else the profile's `catalyst setup` choice, else plain git. |
| `--provider-api <url>` | A self-hosted product provider's REST root (`product_provider_api`). |
| `--criterion-provider github\|gitlab\|forgejo\|git` | The criterion repository's provider (`criterion_provider`); default: the product's. |
| `--criterion-provider-api <url>` | A self-hosted criterion provider's REST root. |
| `--gate-criterion-prs on\|off` | Gate (i): the criterion's changes land through pull requests. `off` writes `IAM/landing.json` with `pull_requests: false`. Default `on`. |
| `--gate-merge-moves on\|off` | Gate (ii): a merged product pull request proposes status moves. `off` lists the module's `propose` rules in `IAM/gates.json` `pull_requests.off`. Default `on`. |
| `--gate-merge-checks on\|off` | Gate (iii): `catalyst gate` checks product pull requests. `off` lists the module's `block` rules there. Default `on`. |
| `--yes` | Apply the proposal (without it: printed, exit `3`). |

#### `catalyst setup` ✅

Readies this machine (since 0.132.0: its repository provider). It records the default each `catalyst init`
proposes in `~/.catalyst/profile.toml`. It checks first and does only what is missing: something to do is
printed and exits `3` until `--yes`; nothing to do prints `✓ repository …` and exits `0`.

| Option | What it does |
|---|---|
| `--repository hosted` | The provider is read from each remote's URL. |
| `--repository local` | Forgejo 17.0.2 in Docker on this machine (`catalyst-forgejo`, `http://localhost:3000`, data in `~/.catalyst/services/forgejo/data`): created when missing, started when stopped, left running otherwise. |
| `--repository git` | Plain git: a bare repository on disk or over SSH. |
| `--yes` | Apply what is missing. |

#### `catalyst open` ✅

The one step after `git clone`. It writes only in `~/.catalyst`, never in the project:

- it clones a criterion this machine doesn't have yet, from the repository `catalyst.toml` names, with its
  journal pins;
- it fills or updates the criterion's `.venv`, and installs the launcher if it is missing.

It then reports:

- the criterion;
- the kernel `catalyst.toml` pins against the criterion's;
- the runtime and the agent;
- ahead/behind against the shared copy;
- a to-do list of exact commands.

Exit `0` when nothing is left to do, `1` otherwise.

| Option | What it does |
|---|---|
| `--fetch` | Fetch the shared copy (and the product's pins) first. |
| `--agent <id>` | Record the agent this user works with for this project (what `catalyst task` and `agent run` dispatch to). |
| `--json` | The report as JSON. |

#### `catalyst where` ✅

Names the project file and the criterion it resolves to (`~/.catalyst/projects/<name>/criterion`, a workspace,
or a legacy `.criterion`). Exit `4` with no project file, `1` when the criterion is missing. `--json`.

#### `catalyst runtime` ✅

| Subcommand | What it does |
|---|---|
| `runtime install` | Builds this version's runtime once per machine in `~/.catalyst/runtimes/<version>/` (uv when available, else `venv`), installs the launcher `~/.catalyst/bin/catalyst`, and copies the runtime into the criterion's `.venv`. Since 0.144.1 the runtime holds catalyst's code compiled once, so commands start faster (BUG-000119). |
| `runtime status [--json]` | The runtimes, the launcher, and the runtime version of the current criterion. |
| `runtime prune [--yes] [--json]` | Removes the runtimes no criterion uses (keeps the running one and the newest). Without `--yes`, lists them and their size. |

#### `catalyst move` 🔧

| Option | What it does |
|---|---|
| `--to-home` 🗑 | Moves a legacy deployment (a `.criterion` symlink, directory or git submodule; a `<name>.catalyst` pointer) into `~/.catalyst/projects/<name>/criterion`. The pointer becomes `catalyst.toml`, product changes are staged, never committed, and the move is journaled. `catalyst migrate --apply` does the same. |
| `--name <new>` | Renames a home-store project: its criterion folder and `project_name`. |
| `--no-runtime` | Don't fill the `.venv` after moving. |
| `--as <username>` | The signer of the journal entry. |

#### `catalyst workspace` ✅

A VS Code `<name>.code-workspace` gets a meta criterion whose rules, domains and signers its member projects
see, read-only.

| Subcommand | What it does |
|---|---|
| `workspace init <file>` | Creates `~/.catalyst/workspaces/<name>/criterion` (rules, domains, the catalyst-users pointer, signers, journal; no module) and writes `workspace = "<name>"` into each folder with a `catalyst.toml`. Options: `--user`, `--git-username`, `--identity-issuer`, `--identity-client`, `--catalyst-client`, `--kernel`. |
| `workspace status <file> [--json]` | The workspace's criterion and which folders are members. |
| `workspace upgrade <file> [--as <you>]` | Records the installed catalyst's release in the workspace criterion's `version.txt`, journaled and signed by the verified identity, not committed (publish with `criterion push`); `sync` refuses a workspace criterion. Does nothing when it is current; refuses one that records a newer kernel. `check` warns (`version:`) while it lags (since 0.137.6). |
| `workspace fetch [--criterion <dir>]` | Clones the workspace criterion a member criterion's `workspace.json` names into `~/.catalyst/workspaces/<name>/criterion`, with the read token in `$CATALYST_WORKSPACE_TOKEN`. Never fails: what it cannot fetch, `check` reports `unverified`. The criterion CI runs it before `check`. |

### 2. Agents

#### `catalyst agent` ✅

| Subcommand | What it does |
|---|---|
| `agent install <agent>` | Wires catalyst at **user level**, never in a project. The agents: `claude-code` (MCP server, plus the Stop, SessionStart and PostToolUse hooks), `copilot` (`~/.copilot/mcp-config.json`, `~/.copilot/hooks/catalyst.json` and, since 0.141.0, the `/catalyst <command>` skill in `~/.copilot/skills/catalyst/`), `vscode` (the profile's `mcp.json`; hooks come from Copilot's), `cursor`, `codex`, `gemini`, `vibe` (Mistral Vibe's TOML `config.toml` and `hooks.toml`), `qwen`, `junie`, `grok`, `devin`, `kimi` (MCP server and both hooks); `kiro`, `antigravity`, `amp`, `cline`, `augment`, `zed` (MCP server only: their hooks cannot block or are not documented). A file that holds something of yours is backed up once as `<file>.before-catalyst`; one catalyst created never is (since 0.129.0). |
| `agent uninstall <agent>` | Removes only catalyst's entries, the objects they leave empty, and a file catalyst created (with the directories it leaves empty) once nothing of yours is left in it (since 0.129.0). |
| `agent status [--json]` | Which agents have catalyst, entry by entry, and which `agent run` can drive here (`runnable`). |
| `agent run <command> [<args>…] [--agent <id>] [--json]` | Dispatches one slash command of `CODE-OF-CONDUCT.md` §4 to the project's agent, non-interactively, under the user's own permissions. One exception, since 0.141.0: `sync-framework` with Copilot may use catalyst's MCP server and read and edit the criterion's files, for that run only. The output is normalized to events (`start`, `session`, `text`, `tool`, `tool_result`, `end`), with tokens, cost, duration and denied tools. Exit `0` when the agent reports success. |
| `agent runs [--limit <n>] [--json]` | This user's logged runs for the project (`~/.catalyst/projects/<name>/runs.jsonl`), with the cost of each and the total. |

#### `catalyst mcp` ⚙️

A stdio MCP server, started by the agent (`agent install` registers it). It serves:

- **prompts**, one per slash command (`/catalyst:check-rules` in Claude Code), each returning the command's
  `spec`;
- **tools**: `catalyst`, which runs the CLI in the project, and `command`, which returns a command's
  procedure, for clients without prompts;
- **instructions**: the laws.

No options.

#### `catalyst task` 🔀

Runs one of the criterion's `Taskfile.common.yml` tasks with [Task](https://taskfile.dev) from the project's
root; there is one task per slash command, and each dispatches `"<agent command> /<name> <args>"`. With no
name, lists them. Usage: `catalyst task <name> -- <args>`. Exit: Task's own.

#### `catalyst hook` ⚙️

Called by agents and git, not by people.

| Subcommand | What it does |
|---|---|
| `hook start [--format text\|json\|cursor\|vibe] [--quiet]` | Session start: prints where the project stands and the laws. With the agent's session id, records what `check` already fails on (the session's baseline). Always exits `0`. `--quiet` records the baseline only. |
| `hook stop [--strict] [--format exit2\|json\|gemini\|cursor]` | End of turn: the same pass as `check`. It blocks the stop on failures the session introduced, not on those already there (ADR-002). `--format` picks each agent's blocking protocol. Since 0.138.0 it leaves to another session a new unjournaled file that session's edit hook recorded writing and this one's did not (BUG-000098). Since 0.144.0 files written by shell commands count too, and a file in no record blocks only a session that was alone; otherwise it is reported as nobody's (BUG-000116). Since 0.144.1 this also holds in a project the session did not start in, where it has no baseline (BUG-000118). |
| `hook edit` | After an agent's edit tool writes a file (Claude Code's `PostToolUse` for `Edit`, `Write`, `MultiEdit`, `NotebookEdit`): records it for the session's `hook stop`. Since 0.144.0 also after a shell command, for the files it names and changes, and for Copilot (`postToolUse`). Prints nothing, always exits `0` (since 0.138.0). |
| `hook commit-msg <message-file> [--route]` | Git `commit-msg`: since 0.126.0 it writes catalyst's signals into the message (a commit-note for any source change, its warnings and breaks) and needs no ID; a break stops only a holder of the rule grant, unless the message has `Catalyst-Ack:`. Before 0.126.0: the message must cite an artifact or rule ID that resolves, or start with `chore:`. It warns (or refuses, under strict journal) about staged files the journal does not record. `--route` hands each staged file to the deployment that owns it. |
| `hook install [--yes]` | Writes that hook into `.git/hooks/commit-msg`. Without `--yes`, prints it and exits `3`. It refuses to overwrite a hook catalyst didn't write. |

### 3. Identity and people

#### `catalyst identity` ✅

People, roles and groups live in catalyst-users; the criterion only points at them (`IAM/identity.json`).

| Subcommand | What it does |
|---|---|
| `identity configure` | Writes `IAM/identity.json`, signed and journaled. Options: `--provider keycloak\|static`, `--issuer <url>`, `--client` (default `catalyst-cli`), `--catalyst-client` (default `catalyst`), `--as`, `--intent`, `--link <retired-user>` 🗑. |
| `identity login` | The device flow: open the link, confirm the code. `--password` logs in with username and password instead (`--username`, `--password-command <cmd>`; never the password as an argument). `--issuer`/`--client` work outside any deployment. `--json`. |
| `identity logout` | Revokes the session and deletes the tokens. `--issuer`, `--client`. |
| `identity status` | The provider; whether tokens are stored and their session state (`active`, `refreshable`, `expired`, `none`); and whether the provider confirms the login (`yes`, `no`, `unreachable`, `not_checked`). `--issuer`, `--client`, `--json`. |
| `identity start` (since 0.127.0) | Starts catalyst-users: `docker compose up -d` in its checkout (`--dir`, else the last logged start's). When Docker is not running, it first opens Docker Desktop and waits up to 90 s for it (since 0.144.0). Then it waits for its realm (`--wait <s>`, default 90, `0` not at all; `--issuer`, else the deployment's, else `localhost:8080`'s `catalyst`). Every start, one made by hand too (logged as observed, its command null), goes to `$CATALYST_HOME/services/catalyst-users/logs/runs.log`, one JSON line each, the last the latest; `--last` prints the latest run, a start or a stop, and starts nothing. Needs no deployment (fw-IDENTITY-000018). |
| `identity stop` (since 0.135.0) | Stops catalyst-users: `docker compose stop` in its checkout (`--dir`, else the last logged run's), keeping its containers for the next `identity start`. The stop is logged in the same runs log (`how: catalyst identity stop`). Needs no deployment (fw-IDENTITY-000018). |
| `identity whoami` | Who catalyst-users says you are, verified now: userid, groups, roles, grants. `--issuer`, `--client`, `--json`, `--as` 🧪 (the static test backend). |
| `identity single [--mode duke\|duchess\|jōshi]` | Makes the criterion single-user: the admin running it becomes the jōshi, keeps their userid, and is tied to this OS account and machine; earlier signers stay as history. On a single-user criterion it changes only the title. |
| `identity multi [--issuer <url>]` | Moves a single-user criterion to catalyst-users (or back to the provider it had before): the jōshi, logged in there, keeps their userid. |
| `identity rebind [--new-account]` | Ties the jōshi to the account and machine running catalyst now; journaled with both. |
| `identity link <user>` 🗑 | Keep a retired user's userid as yours, once: the bridge of migration 0.106.0. `--as` 🧪. |

This machine's settings live in `$CATALYST_HOME/settings.toml` (since 0.136.0, fw-STRUCTURE-000040).

| Subcommand | What it does |
|---|---|
| `settings show` | Each setting, its value and its default: `rotation.logs.period`, `rotation.logs.max_mib`, `rotation.logs.keep`, `rotation.journal.period`, `rotation.journal.max_mib`. `--json`. Needs no deployment. |
| `settings set <key> <value>` | Stores one setting: a period (`daily`, `weekly`, `monthly`, `none`) or a whole number ≥ 0 (`max_mib` 0: no size limit; `keep` 0: keep all). Exit 2 for an unknown key or value. The VS Code extension and the Electron app write through it. `--json`. |
| `settings reset <key>` | Removes one setting, so it reads as its default (daily, 10 MiB, keep 30). `--json`. |

#### `catalyst user` 🗑

`catalyst user add|remove|modify|assign-role …` always refuses (exit `1`) and says to use
`catalyst-users users …`. It takes anything: the refusal is the same.

#### `catalyst role` 🔧

- `catalyst role document` (read-only, needs no grant): prints the roles document to give
  `catalyst-users roles provision`. That is the kernel's overarching roles, then each installed module's own
  roles, each tagged with its `owner`. Since 0.130.0 a module declares its roles and never extends the kernel's: an
  entry naming a kernel role, another module's role or no role of its own is reported and left out.
- `catalyst role add|modify …` always refuses and points to catalyst-users.

#### `catalyst userid` 🗑

`catalyst userid gen`: prints a fresh random 8-character userid (INV-26). An identity's first signature draws
its own; nothing calls this.

### 4. Checks, reports and CI gates

#### `catalyst check` ✅

Every check in one pass:

- the on-disk format version and the structure;
- the traceability chain (`validate`);
- the journal (`journal verify`);
- commits outside catalyst (`unrecorded`);
- index freshness (`index regen --check`);
- the merge integrity of the criterion's HEAD;
- gates, the landing policy, gate rules and workflows;
- guards: an artifact already in a guarded state that fails one of its type's guards is a warning. Since
  0.133.0 a guard ending in `since <YYYY-MM-DD>` is skipped for an artifact that entered its state before that
  date (or at no journaled time), and every malformed guard is an error (before, only a malformed `holds`);
- roles held outside their owner in the roles template: a warning (since 0.130.0).

Exits `0` outside any project.

| Option | What it does |
|---|---|
| `--strict` | Warnings fail too. |
| `--json` | `ok`, `errors`, `warnings`, and `findings` with each one's level, text and the entity it is about. |

#### `catalyst validate` 🔀

The traceability chain alone, against the entity type definitions.

- **Errors:** `duplicate-id`, `dangling-ref`, `required-field`, `closed-incomplete`, `derived`, `ungrounded`,
  `signer`, `id-shape`, `rule-unindexed`, `rule-strength`, `rule-file-heading`, `index-orphan`.
- **Warnings:** `enum-value`, `unknown-user`, `guard`, `ref-type`, `cardinality`, `retired-target`,
  `index-drift`.

Options: `--strict`, `--json`.

#### `catalyst unrecorded [<range>]` ✅

Lists the product commits after the `journal_since` baseline that changed a file to content the journal does
not record and that nobody adopted. Each line gives the sha, author, subject and files. It is a warning
during the `1.0-rc` beta, an error from format `1.0` or under `strict_journal`. A commit carrying the commit
hook's commit-note waits for the source's monitor: its line names `catalyst monitor`, not `journal adopt`, and
it is only ever a warning (since 0.132.2).

| Option | What it does |
|---|---|
| `<range>` | Any `git log` range, narrowing the baseline. |
| `--strict` | Exit `1` on any unrecorded commit, whatever the format, one waiting for the monitor too (a release gate). |
| `--json` | A list of `{commit, author, subject, files, waits_for_monitor}`. |

#### `catalyst trace [<range>]` 🔀

Every commit in the range (default `HEAD~1..HEAD`) must cite an artifact or rule ID that resolves, start with
`chore:`, or carry catalyst's commit-note (since 0.126.0). Merges are skipped, and so are commits touching no governed file. It also prints the range's
unrecorded changes. `--pattern-only` accepts any well-formed ID without resolving it (CI with no criterion).

#### `catalyst monitor --branch <b>` ✅

Onboards the source's new commits on branch `<b>` (since 0.126.0, fw-STRUCTURE-000035): each commit after the
baseline that the journal does not record is adopted, signed by whoever runs it (the commit's author kept apart),
and a `signal` entry records what it carries — its trailers and the monitor's own findings. A commit whose changes
were journaled before it was made is not onboarded: the monitor records its warnings and breaks in a `signal` entry
of their own, once, so the inboxes and `catalyst signal list` show them (after 0.138.2, fw-STRUCTURE-000036). Only a
Criterion Admin of the criterion or an Admin runs it; in a single-user criterion, its jōshi.

| Option | What it does |
|---|---|
| `--branch <b>` | Required. The source's branch: `origin`'s, fetched first, when the source has it; else the local branch. |
| `--no-fetch` | Read the branch as last fetched. |
| `--review` | Then run `agent run review-changes <commit>` for each commit onboarded, not those whose signals it only recorded (an agent must be configured). |
| `--as`, `--json` | The signer; the commits onboarded, and those whose signals it recorded (`entries` 0), as JSON (`spec/monitor.schema.json`). |

#### `catalyst review <commit>` ✅

Read-only. What an agent reviews a source commit with: its governed changes and diff (the first 60,000 characters),
the signals it carries, and the rules its files serve — found through their journal history (a rule, an
artifact's targets, a domain's rules) — with their text; with none known, the domains to read. `--json`
(`spec/review.schema.json`). The kernel's `/review-changes` command is the agent's procedure.

#### `catalyst signal` ✅

| Subcommand | What it does |
|---|---|
| `signal list [--all] [--json]` | The commit-warnings and commit-breaks recorded and not settled (`--all`: also the settled ones). |
| `signal add <commit> --kind warning\|break [--subject <rule>] --text <t>` | Records one found after the commit (the agent review), journaled. For whoever monitors the source. |
| `signal settle <commit> --how code\|rule\|dismiss [--by <commit\|rule>] --intent <why>` | Settles a commit's warnings and breaks, journaled. `rule` and `dismiss` need the rule grant (`cmd:rule`), and only they clear a break for `catalyst gate`. `<commit>` is a revision (`HEAD`, a branch) or a SHA prefix. A commit the monitor never onboarded has its message's breaks recorded first (since 0.132.1). |

#### `catalyst gate [<range>]` ✅

Pull requests as gates (fw-STRUCTURE-000031). Fails a range that breaks a **block** rule. The rules come from
each installed module's `pull_requests:` in `module.yaml`, overlaid by the project's `IAM/gates.json`:

- `cites`: every commit cites an ID or is a tier that needs none (what `trace` checks);
- `cited-state`: no cited artifact was in a forbidden state when the commit was made.

The project's CI runs it as the `catalyst-gate` check. A commit's `Catalyst-Ack:` line doesn't clear a break: the
gate shows it and fails until a holder of the rule grant settles the break (`signal settle --how rule|dismiss`).
Then the break prints as `SETTLED` and passes (since 0.132.1).

| Option | What it does |
|---|---|
| `<range>` | The commits to check (default `HEAD~1..HEAD`); for a pull request `"$BASE_SHA..$HEAD_SHA"`. |
| `--list` | List every gate in force, each with its source: the approval gates, the pull-request rules and the landing policy (since 0.143.0). Takes no range and no other mode. |
| `--rules` | List the pull-request rules in force and where each comes from (`module:<id>` or `project`). |
| `--proposals` | List the status moves that merges on the main branch propose (**propose** rules), for each artifact's owner to confirm with `status set`. |
| `--decline <merge> <artifact>` | The owner declines a proposed move, journaled; that merge never proposes it again. Needs `--intent`; `--as` signs. |
| `--from-provider` | With `--proposals`/`--decline`: also read the pull requests the provider lists as merged (squash and rebase merges leave no merge commit). |
| `--protect` | Make `catalyst-gate` a required check on the product's main branch through its provider (GitHub, GitLab, Forgejo). Without `--yes`, prints the request and exits `3`. |
| `--up-to-date` | With `--protect`: also require a pull request's branch to hold the protected branch's tip (GitHub's strict mode). Off by default, so a development branch that never takes main's merges back still merges. |
| `--branch <b>` | The product branch for `--proposals`, `--decline` and `--protect` (default: the main one). |
| `--yes` | With `--protect`: you agreed. |
| `--json` | `{passed, checked, rules, breaches, problems}`, or what `--list`, `--rules` or `--proposals` lists. |

#### `catalyst report` ✅

Usage numbers, the measurement side of a trial:

- journal entries, active days, and entries per actor, tier and command;
- how many of the last 200 product commits trace;
- artifacts per type and status, and reconciliation cases;
- unrecorded and adopted commits;
- `validate`'s counts.

`--since <date>`, `--json`. Always exits `0`.

#### `catalyst audit` ✅

The audit pack:

- what the deployment runs;
- the record's integrity (`journal verify`, `check`, gated rules lacking approvals);
- who signed how much;
- each rule with everything that rests on it, transitively.

`--json`, or `--html <file>` for a self-contained page printable to PDF.

#### `catalyst badge` ✅

A README SVG badge. `--metric check` (the default: passing, warnings, or the number of errors) or
`--metric chain` (the share of live rules that work rests on). `--out <file>` (default stdout).

### 5. Reading

All read-only. Every one takes `--json`. IDs can be given short (`REQ-000030`) when unambiguous.

#### `catalyst list <type>` ✅

Artifacts of an entity type (its prefix, name or folder), or `rule`, `user` (the signers ledger), `role` (the
roles template, for display), `template`, or `all`.

| Option | What it does |
|---|---|
| `--filter KEY=VALUE` | Keep items whose field matches, with `*` and `?` wildcards; a table row's cells are its fields. A field the type does not have is refused, naming those it has. Repeatable. |
| `--type <family>` | With `template`: one template family. |

#### `catalyst query <source>` ✅

The items of one source that meet every condition (since 0.143.0). The source is an entity type (its prefix, name
or folder), `rule`, or `gates` (what `gate --list` lists). A misspelt field, value or ID is refused, naming what is
allowed.

| Option | What it does |
|---|---|
| `--where "<condition>"` | `<Field> is`, `is not`, `in`, `not in`, `at least`, `at most` a value, or `is set`, `is empty`: a gate's `when`. `<Reference field>.<field>` reads what the item cites, one link away. Repeatable: all must hold. |
| `--select <fields>` | The fields to print, comma-separated (default: ID, status and title; a gate's kind and source). |
| `--count-by <field>` | How many items have each value, instead of the items. Not with `--select` or `--limit`. |
| `--limit <n>` | Only the first ones; how many there are is still said. |

#### `catalyst view <id>…` ✅

One artifact or rule: its fields, the IDs it links to, what links to it, and its journal entries. A rule also
gives its title, status, domain and text. Several IDs are read in one process (one JSON array with `--json`).
An unknown ID fails the whole call.

#### `catalyst backlog` ✅

Open items per type and status, open items missing a required link, rules no open item targets, and
`coverage` (active rules cited by any artifact).

#### `catalyst graph` ✅

The whole chain in one answer: `rules`, `domains`, `artifacts` (with their `links` and `mentions`) and
`types` (each type's fields, states and grounding). What UIs read.

#### `catalyst impact <id>` ✅

What an artifact, rule or domain rests on (`upstream`) and what rests on it (`downstream`), transitively, each
with its depth and the field that links it. Prose mentions are listed apart and never followed.

| Option | What it does |
|---|---|
| `--up` | Only what it rests on. |
| `--down` | Only what rests on it. |
| `--depth <n>` | Stop after `n` links. |

#### `catalyst brief <file>` ✅

What went wrong in a file before, for whoever is about to change it: up to three past failures, the most serious
then the most recent first, found through the journal and the commits that changed the file. A file with none prints
nothing.

| Option | What it does |
|---|---|
| `--all` | Every one, not only the first three. |
| `--type <TYPE>` | The type that records a failure, when no installed module declares one (`in_brief`). |
| `--order <field>` | With `--type`: its enum field to rank by, the first value the most serious. |

#### `catalyst inbox` ✅

What waits for a person, each item with its evidence and the commands that settle it. The kinds:

- `unrecorded-commit` and `unrecorded-change`;
- `reconciliation` and `proposal`;
- `analysis` (in its deciding phase) and `approval`;
- `overdue` and `merge-proposal`.

Always exits `0`.

#### `catalyst why <item>` ✅

Explains a law (`L3`, `SE-L1`), an invariant (`INV-17`, `INV-SE-2`), a meta-rule (`rr-META-012`), an old
alias, or any artifact or rule ID (as `view`). Exit `1` when nothing matches.

#### `catalyst spec [<command> [<part>]]` ⚙️

Prints only what one slash command needs from the deployed `CODE-OF-CONDUCT.md` §4. That is what the MCP
prompts return.

| Option | What it does |
|---|---|
| `<command>` | With or without its `/`; none lists every command. |
| `<part>` | One part of a command that has parts, e.g. `create bug`. |
| `--general` | The §4 rules that apply to every command. |
| `--budget <words>` | Check every command's spec against a word budget; exit `1` if one is over. |
| `--json` | The commands (usage, summary, aliases, parts), or one command's spec. |

### 6. Writing entities

Each signs, keeps back-references, regenerates indexes and journals one entry. Each takes `--as`,
`--intent`, `--command`, `--tier`, `--json`, `--preview` and `--forewarned` (see
[Before you start](#before-you-start)). A refusal changes nothing (exit `1`).

#### `catalyst new <type>` ✅

Creates an artifact from its type's latest template: the next ID, fields filled (ID, name, file name,
initial status, dates, signer, and the fields you give). The sections stay for you or the agent to write. A
type a module reserves to its own command (`created_by:`, e.g. `BUG`, `REQ`, `KB`) needs
`--command /create-bug` and so on.

| Option | What it does |
|---|---|
| `--title <t>` | The title; the file name is made from it. |
| `--field NAME=VALUE` | A field; references as comma-separated IDs, checked to exist. Repeatable. |

#### `catalyst rename <id>` ✅

A new title (`--title`): heading, Name, Filename and the file follow; the ID stays.

#### `catalyst edit <id>` ✅

Changes plain fields and sections. It never changes the ID, Name, Filename, Signed-off-by, Status, a derived
field or a reference (that is `link`). An admin's edit is made. A non-admin may edit only their own
entities: directly when nothing links to them, otherwise as a proposal.

| Option | What it does |
|---|---|
| `--field NAME=VALUE` | A plain field. Repeatable. |
| `--section HEADING=TEXT` | A section's new text. Repeatable. |
| `--section-file HEADING=FILE` | A section's new text from a file. |

#### `catalyst status set <id> <status>` 🔧 (the group has one verb)

Sets `Status`, checked against the type's statuses, its transitions, its guards, the approval gates and any
governing `WORKFLOW-`. A `RECON-` case is refused: only `reconcile` changes one. The refusal names each failing
guard: `children_closed`, `nonempty`, `section_written`, `holds`, and since 0.133.0 `subsections_have: <section> /
<label>`, which names each `###` subsection of `## <section>` with no `- **<label>**:` item holding a link or a
code span (the software-engineering module 4.2.0 guards a requirement's Tests this way). Since 0.144.0 also
`children_status: <field> / <status>[, <status>]`: every artifact the field cites has one of these statuses.

| Option | What it does |
|---|---|
| `--through` | Reach a later status through the states in between, each one checked; one journal entry. |
| `--force` | Write a status outside the type's statuses, or pass a failing guard (journaled). It never passes an approval gate or a governing workflow. |

#### `catalyst link <id> <field> <ids>…` ✅

Cites IDs in a reference field (e.g. `Targets`) and, when the field declares a back-reference, cites this
artifact back.

#### `catalyst unlink <id> <field> <ids>…` ✅

Stops citing them and drops the back-references. A required field keeps at least one ID.

#### `catalyst restore <id>` ✅

Writes one entity back as it stood, as a new journaled change. `--to <timestamp>` (the version after the
last entry at or before it) or `--to '#N'` (after its Nth change). Refused for a rule that shares its
document, a redacted version, or a file already as it was.

#### `catalyst repair derived` 🔧 (the group has one verb)

Rewrites every derived field (another type's back-reference) that disagrees with its sources, in one journal
entry. Idempotent. `--as`, `--tier`, `--json`.

#### `catalyst index regen` 🔧 (the group has one verb)

Rewrites every `<folder>/<folder>.md` index from the artifact files. An index is never edited by hand.

| Option | What it does |
|---|---|
| `--check` | Change nothing; exit `1` if an index is stale. |
| `--diff` | With `--check`: show what would change. |

#### `catalyst id` ⚙️

| Subcommand | What it does |
|---|---|
| `id next <PREFIX>` | Reserves the next `<PREFIX>-NNNNNN-<userid>` (never reused). `--count <n>` reserves several, `--peek` looks without reserving, plus `--as` and `--json`. `catalyst new` does this itself; use it only for items made by hand. |
| `id next-rule <doc-prefix> <DOMAIN>` | Reserves the next rule ID `<doc-prefix>-<DOMAIN>-NNNNNN-<userid>`; the domain must be registered (`META` always is). `--peek`, `--as`, `--json`. The only way to get a rule ID: rules have no `new`. |

### 7. The journal

#### `catalyst journal` ✅

| Subcommand | What it does |
|---|---|
| `journal append` | Appends one entry with real hashes and time, for a file changed by hand. Write the files first. Needs `--command`, `--action` (`create`, `update`, `close`, `retire`, `status-change`, `sync`, `redact`), `--artifact`, at least one `--intent` and one `--file`. Optional: `--target` (repeatable), `--tier`, `--as`, `--allow-unchanged` (journal a file unchanged since its last entry), `--json`. |
| `journal adopt <revs>` | Records commits made outside catalyst (origin `manual`), oldest first, one entry each. `--intent` is required; also `--target`, `--artifact` (default `commit <sha>`), `--tier`, `--as`, `--json`. Rejecting a change instead means reverting it. |
| `journal verify` | Checks the hash chains, the blobs, the pins and unjournaled edits. `--strict` (warnings fail), `--legacy` (list the pre-CLI entries' warnings), `--json`. |
| `journal show` | Entries in time order, filtered: `--since`, `--artifact`, `--actor`, `--rule`. `--content` (with `--artifact`) gives that entity's full history, each change with its content before and after. `--json`. |
| `journal restore <timestamp> [<out>]` 🔧 | Materializes every journaled file as of a time into a side directory, empty or absent. It never touches the live tree. |
| `journal redact <blob>…` | An auditable tombstone for content journaled by mistake (a secret): the blobs leave the pins, nothing is rewritten. `--intent` is required; also `--as`, `--tier`, `--json`. Rotate the secret first, and remember that git history still holds the blob. |
| `journal pin` ⚙️ | Pins every referenced blob under `refs/catalyst/journal` so `git gc` keeps it. `--share` also merges and pushes the remote's pins. |

### 8. Review, approvals and decisions

#### `catalyst try <verb …>` 🔀

Makes one change (`status`, `new`, `edit`, `link`, `rename`, `restore`, `approve`, `reconcile`, `propose`) on
a scratch clone of the criterion. It reports the files it writes, the `check` findings it adds and clears,
the impact, and what would wait for approval. Nothing is kept.

| Option | What it does |
|---|---|
| `--keep` | Keep the scratch copy to look inside. |
| `--proposal <case>` | Try accepting this proposal. `--as` names you, accepting it. |
| `--json` | The try report. |

#### `catalyst propose <id>` ✅

Opens a `RECON-` case (`Trigger: proposal`) offering new content for an entity, or for a rule's whole
document. The entity's file stays untouched until someone accepts. Needs a `propose` or `full`
reconciliation level, and since 0.139.0 no grant.

| Option | What it does |
|---|---|
| `--from <file>` | The proposed content; `-` reads stdin. |
| `--title <t>` | The case's title (default `Proposed change to <ID>`). |
| plus | `--as`, `--intent`, `--tier`, `--json`, `--preview`, `--forewarned`. |

#### `catalyst reconcile <case> <verb>` ✅

Decides a reconciliation case, gated by the signer's reconciliation level (`full`, `propose`, `none`). Where the merge
table is on, whoever decides every part a proposal changes decides it instead, whatever their level.

| Verb | What it does |
|---|---|
| `accept` | Applies the proposal (refused if a part it changes moved since, or for its own author: law L4). |
| `accept-with-edits --from <file>` | Applies the acceptor's version instead. |
| `reject` | Writes nothing; the case closes rejected. |
| `propose --text <t>` / `--from <file>` | Revises the proposal (a new Revisions row, or content against the entity as it is now). |
| `close` | Closes the case; its author may withdraw an open proposal. |

Also takes `--as`, `--intent`, `--preview`, `--forewarned`.

#### `catalyst approve <id>` ✅

Approves an entity's current version (the blob of its file now) under a gate of `IAM/gates.json`
(`--gate <id>`). Refused for the version's author, a signer without the gate's role, or a second approval by
the same person. Also takes `--as`, `--intent`, `--tier`, `--json`, `--preview`, `--forewarned`. A changed
text voids earlier approvals.

#### `catalyst approvals <id>` ✅

Each gate covering the entity, the approvals that count for its current version, and how many are missing.
`--json`.

#### `catalyst landing` 🔧

How an accepted change reaches the criterion's repository (`IAM/landing.json`): ordered rules saying what one
pull request carries, who reviews it, and how it merges.

| Subcommand | What it does |
|---|---|
| `landing init` | Writes a kernel policy (`--policy standard\|open\|reviewed\|host`), journaled as the Admin's assent. `--force` replaces an existing file; also `--as`, `--intent`, `--json`. |
| `landing show [--json]` | The policy in force and where it comes from. |

#### `catalyst merge` 🔧

How the work of several roles on one entity is to merge. A module declares its lines in `module.yaml` `merge`; a
criterion replaces one in `IAM/merge.json`. Off, it decides nothing. Once an admin turns it on (since 0.142.0), who
decides a part changes it, who writes it proposes, and anyone else's change waits. It settles no merge.

| Subcommand | What it does |
|---|---|
| `merge table [<TYPE>] [--json]` | Read-only: which role decides and writes each part, where each line is from, and which roles cannot edit by themselves. Without a type: every type that has lines. |
| `merge on [--yes] [--as] [--intent] [--json]` | An admin agrees to the table as it is now, journaled. Without `--yes` it shows the lines that would decide and exits `3`. A line that changes later waits for a new `merge on`. |
| `merge off [--yes] [--as] [--intent] [--json]` | An admin turns the table off. The lines stay declared. |
| `merge report [--since <date>] [--json]` | Read-only: what the merge table would have decided for each file two sides changed at once, part by part, where a person decided otherwise, and who was asked. |

### 9. Upgrades and the framework

#### `catalyst sync` ✅

The mechanical half of `/sync-framework`. Both subcommands take the same options.

| Subcommand | What it does |
|---|---|
| `sync plan` | Lists what would change and the migrations to run, in order. It writes nothing. The list covers the CLI, the invariants, the kernel documents, the module tree, the governing documents (via recompose), agent files older versions wrote into the project, new type definitions and the versions. |
| `sync apply` | Does it and journals one `/sync-framework` entry. A recompose conflict stops it before anything is written, and locally edited files are reported, never overwritten. |

| Option | What it does |
|---|---|
| `--kernel <dir\|zip>` | The target kernel: a checkout's `framework/kernel`, or `kernel-vX.Y.Z.zip`. |
| `--module <dir\|zip\|git-url[@ref]>` | The target module (only the one it names moves). |
| `--base-kernel <dir>` | The kernel the deployment was composed from (default: found beside the zip, or from the git tag). |
| `--cli <pyz>` | The `catalyst.pyz` to vendor (default: the release's, or built). |
| `--commands-dir <dir>` | Where an older catalyst wrote command files, to retire them (default `.claude/commands`). |
| plus | `--as`, `--intent`, `--json`. |

#### `catalyst migrate` 🔧

What the deployment is behind on. Without `--apply` it writes nothing and lists:

- `layout`: a legacy layout to move;
- `template`: templates the kernel or module ships that the deployment doesn't hold;
- `reference` (since 0.128.0): living documents that still name a path under `.criterion/`, to rewrite to
  `$HOME/.catalyst/projects/<name>/criterion/`; history, rule documents and deployed definitions are never rewritten;
- `judgment`: the steps the migrations leave to a person. One whose outcome catalyst can read (a definition's
  version, `IAM/landing.json`, a document naming the criterion's old place) drops once it is done; the others are
  marked `not checkable` and stay listed until the next sync (`checkable` in `--json`; after 0.138.2).

| Option | What it does |
|---|---|
| `--kernel <dir\|zip>` | The kernel to compare with. Without it: a catalyst checkout's, else the one the running `catalyst.pyz` carries (after 0.138.2; before, templates and migrations weren't compared). |
| `--apply` | Take the layout move, the kernel's templates and the `.criterion/` path rewrites, journaled as one entry. |
| `--template <prefix\|name\|all>` | With `--apply`: also add this module type's new template. Repeatable. |
| `--decline <prefix\|name\|all>` | Record that you don't want that module template; it is no longer offered until the module ships a different one. |
| `--since <version>` | List the judgment steps of every migration after this kernel. |
| `--no-runtime` | When moving: don't fill the `.venv`. |
| plus | `--as`, `--intent`, `--json`. |

#### `catalyst module` ✅

| Subcommand | What it does |
|---|---|
| `module list [--json]` | Each installed module: id, version, source, commit, hash. No network. |
| `module install <source>` | Installs a module (directory, release zip, or `git-url@ref`) as the first one or beside others, only on request. It refuses on a kernel range mismatch, a clash with the kernel or another module (id, type prefix, folder, namespace, command, tier), or a merge conflict. `--kernel`, `--as`, `--intent`, `--json`. |
| `module available <id> [--json]` | The release tags at the module's recorded repository, newest first, marked `installed` or `newer` (network). |
| `module upgrade <id> [<source>]` | Moves one module to another release through `sync plan\|apply`. `--plan` writes nothing; also `--kernel`, `--base-kernel`, `--cli`, `--commands-dir`, `--as`, `--intent`, `--json`. |
| `module verify [<id>] [--json]` | Recomputes each module tree's hash and exits `1` on a difference or a missing folder. |
| `module trust <id> [--yes]` | Since 0.143.0. Shows the program a module's command group (`catalyst <group> …`) runs, with its SHA-256, and exits `3`; `--yes` lets this machine run that exact file. A changed program is asked about again. |
| `module audit <path> [--kernel <dir>] [--warnings] [--json]` | Since 0.130.0. A module checkout's role-ownership audit: errors (exit `1`) for a `roles` entry with no name, a kernel role id, a command not its own, or a kernel or other module's role named in its files; warnings for a one-word role name. Reads only; needs no deployment. |

#### `catalyst definition` 🔧

| Subcommand | What it does |
|---|---|
| `definition list [--json]` | Each deployed entity definition: slug, version, description. |
| `definition migrate <entity> <version>` | Overwrites `definitions/<type>.md` with that version from the kernel's or module's `definitions/<type>/`. It refuses a version that doesn't exist (INV-23). `--kernel` (default: a catalyst checkout's, else the one the running `catalyst.pyz` carries, after 0.138.2), `--as`, `--intent`, `--json`. |

#### `catalyst guide` ✅

Since 0.129.0 (fw-STRUCTURE-000039). A module's guide says how to write one kind of file. It's rendered once into
the criterion's `guides/<name>.md` from the module's versioned template and served only for the files its globs
match.

| Subcommand | What it does |
|---|---|
| `guide list [--json]` | Each guide: its module, deployed and latest version, globs, and the module's command that writes such a file. |
| `guide show <name> [--json]` | The deployed guide, as rendered. |
| `guide for <path> [--json]` | The guides for writing `<path>`, to follow while writing it. It prints nothing (exit `0`) for a file no guide matches. |
| `guide migrate <name> <version>` | Re-renders the deployed guide from that template version, journaled. A sync never overwrites it. `--as`, `--intent`, `--json`. |

#### `catalyst recompose` ⚙️

Three-way merge of new kernel and module templates into the deployed `CODE-OF-CONDUCT.md`,
`Rules-of-Rules.md`, `ACCESS-CONTROL.md` and `Taskfile.common.yml`, keeping local edits; conflicts are left
marked. `sync` runs it.

| Option | What it does |
|---|---|
| `--base-kernel <dir>` / `--base-module <dir>` | What the deployment was composed from (the old versions). `--base-module` is required only when the deployment has a module (since 0.144.0; before, a deployment with no module was refused). |
| `--kernel <dir>` / `--module-dir <dir>` | The new ones (the module defaults to the deployed one). |
| `--check` | Change nothing; exit `1` if a document would change. |
| `--force` | Also merge documents listed in `.frozen`. |

#### `catalyst freeze <item>` / `catalyst unfreeze <item>` ✅

Adds an artifact ID, entity type, template name or path to `.frozen` (or removes it), so `/sync-framework`
leaves it alone. `--as`, `--intent`, `--json`.

### 10. Sharing

#### `catalyst share` ✅

The criterion's sharing, whatever the driver. `catalyst.toml` may say `share = "git"` or
`share = "serve"` with a `share_url`. Without it, a git remote means `git`, otherwise `local`.

| Subcommand | What it does |
|---|---|
| `share info [--json]` | The driver, where the shared copy is, the shared branch, and what the driver can do. |
| `share status [--fetch] [--json]` | Unpublished local changes, and how far ahead or behind the shared copy this criterion is. |
| `share pull` | Brings in what the shared copy has. On git it refuses while local work is unpublished. On serve it merges what both sides changed part by part; a part both changed is asked about, nothing written (exit `3`): `--take-shared <code>` or `--dispute <code>`. |
| `share push -m <msg>` | Publishes: on git, a topic branch and a pull request (or straight to the shared branch when `IAM/landing.json` says `pull_requests: false`); on serve, the changed files. Without `--yes`, previews and exits `3`. A part both sides changed is asked about (exit `3` again): `--take-shared <code>` keeps the shared version, `--dispute <code>` opens a `RECON-` case holding both. Where the merge table is on, what others decide is asked about too: `--propose` makes it proposals for them and publishes the rest. Also `--no-pr`, `--as`, `--json`. |
| `share create <url>` | Publishes a local-only criterion for the first time. `--driver git\|serve`, `--branch` (default `criterion`), `--protect` (require pull requests and the check, on GitHub), `--as`, `--yes`. `catalyst.toml` records it, staged, not committed. |
| `share join [<url>]` | Brings a shared criterion to this machine (`catalyst open` does it too). |
| `share login <url> [--token <t>]` | Keeps this user's token for a catalyst serve server (read from stdin without `--token`). |

#### `catalyst criterion` 🗑 (except `integrity` and `protect`)

The git driver's verbs, from before `share` existed. They also hold the legacy `.criterion` submodule model,
which `CLI.md` keeps "for one minor".

| Subcommand | What it does | Use instead |
|---|---|---|
| `criterion status [--fetch]` | Mode (`home`, `submodule`, `local`), remote, branches, uncommitted count, ahead/behind. Always exits `0`. | `share status` |
| `criterion create [<url>] [--branch] [--yes]` | Versions the working copy and pushes it; legacy: makes it a `.criterion` submodule. | `share create` |
| `criterion join [--url]` | Clones the criterion into the home store (legacy: inits the submodule). | `share join`, `open` |
| `criterion push -m <msg> [--as] [--no-pr] [--url] [--take-shared <code>] [--dispute <code>] [--propose] [--yes]` | Commit, topic branch, rebase (merged part by part), regenerate the indexes, check, integrity, push, pull request. | `share push` |
| `criterion sync [--url] [--yes]` | Fast-forwards to the shared branch; refuses with local work. | `share pull` |
| `criterion combined [--since <rev>] [--open] [--as] [--json]` | Finds what two pull requests, open at the same time and merged one after the other, made wrong together. `--open` opens a `RECON-` case for each. `share pull` tells you the same, and whoever landed second opens the case with their next push. | keep |
| `criterion integrity [--head <rev>] [--parent <rev>…]` ⚙️ | Fails if a merge lost any journal line, ID or index row. The criterion's CI runs it, and so does `check` on a merge HEAD. | keep (see Part 3) |
| `criterion protect [--yes]` | GitHub branch protection for the shared branch: pull requests and the `catalyst` check required, no force-push, no deletion. Exit `3` without `--yes`. | keep (see Part 3) |

### 11. The server

#### `catalyst serve` ✅

A server several people share criteria through (SQLite, JSON over HTTP under `/v1`, TLS left to a reverse
proxy), or a read-only local server for a UI.

| Option | What it does |
|---|---|
| `--db <file>` | The database (default `~/.catalyst/serve/serve.db`). |
| `--host <addr>` / `--port <n>` | Where it listens (default `127.0.0.1:8765`). |
| `--criterion <project>` | The criterion this database serves, recorded once. Its catalyst-users admins hold every grant there. |
| `--identity-issuer <url>` | Also accept that provider's access tokens, by introspection (secret in `CATALYST_IDENTITY_API_SECRET`). |
| `--identity-api-client <id>` | The confidential client used for introspection (default `catalyst-api`). |
| `--allow-origin <origin>` | Let pages of that origin read (CORS for GET only). Repeatable. |
| `--local` | Serve this project's criterion read-only on 127.0.0.1, with a token made for the run. It prints `{url, token, pid}`. |
| `--static <dir>` | With `--local`: also serve a page from that directory; the start line gives its URL with the token. |

| Subcommand | What it does |
|---|---|
| `serve token issue <userid>` · `list` · `revoke <n>` | The tokens users sign with (printed once; the server keeps a hash). |
| `serve key init [--key-command <cmd>]` | The membership ledger's master key, in the host's keychain or from a KMS command. |
| `serve key escrow --holder <a>… --threshold <k> --out <dir>` | The break-glass copy: one share file per holder, any `k` of them recover the key. |
| `serve key recover --share <f>… [--reason]` | Recovers the key from a quorum and replaces it (the old shares become void). |
| `serve members open [--yes] [--reason]` | The Admin opens the membership ledger, adopting the provider's current members. The server then fails closed. |
| `serve members check [--json]` | Verifies the chain, the signatures and the fingerprints, and compares the provider against the ledger. |
| `serve members fingerprint` | Writes the ledger's head into the criterion now (done daily anyway). |
| `serve landing connect <repo> [--forge github\|gitlab\|forgejo\|git] [--api <url>] [--token-command <cmd>] [--name <cred>] [--branch] [--yes]` | Where the server lands accepted batches, and the command that prints its token (never stored). |
| `serve landing tick [--json]` | One landing round (also run every minute): group the held batches, push topic branches and pull requests, and follow them. |
| `serve landing list [--json]` | Each landing, its state, batches and pull request; the batches still held. |
| `serve landing retry <n>` | Hold a conflicted, failed or closed landing's batches again. |

#### `catalyst members` 🔧

A served criterion's members, through its server: `members list`, `members add <user>`,
`members remove <user>`, `members adopt <user>` (someone already at the provider). Each takes `--reason`;
`--json`. For the Admin and the criterion's admins only. It refuses for a criterion not shared through
`serve`.

### 12. Analysis

#### `catalyst analysis` ✅

The four-eyes analysis of existing code (`ANALYSIS-PLAYBOOK.md`, `/run-analysis`). An `ANALYSIS-` record moves
phase by phase, and each subcommand refuses to skip one. Every writing subcommand takes `--as` and `--json`.

| Subcommand | What it does |
|---|---|
| `analysis start [<path>…]` | Opens the record (Status `Extracting`) and writes the inventory: every tracked file with its hash, and HEAD. `--mode bootstrap` (refused when rules exist) or `incremental` (the default: lists what is already recorded). `--passes 1\|2` (default `2`, or `analysis_passes`), `--name`. |
| `analysis record <id> --pass A\|B <file> [--replace]` | Validates and stores one blind pass's findings. |
| `analysis diff <id>` | Pairs the passes' findings: `agreed`, `conflicting`, `a_only`, `b_only`. Status `Reconciling`. |
| `analysis reconcile <id> <file>` | Stores the reconciler's list. Every finding must be accounted for or dropped with a reason. Status `Deciding`. |
| `analysis decide <id> <finding> accept\|reject [--artifact <id>] [--reason]` | The user's decision. `accept` names the domain, rule or artifact the finding became, which must exist. |
| `analysis close <id>` | Closes the record once everything is decided and the accepted artifacts exist. |
| `analysis abandon <id> --reason <t>` | Stops it. |
| `analysis status <id> [--json]` | The phase, the passes, the diff counts, the decisions, and what blocks it. |
| `analysis list [--json]` | Every analysis, newest first. |

### 13. Commands a module adds

A module may add one command group of its own (since 0.143.0). `catalyst <group> …` runs the program the module
ships, once this machine trusts that exact file (`catalyst module trust <id>`). These commands exist only where the
module is installed, so they are not in the CLI's own parser and not in this page's counts.

#### `catalyst security` ✅

The security module's group ([40 §12](40-modules.md#12-module-security-sec); 0.1.1). It has existing tools check what the project produces, and contains no scanner itself.

| Subcommand | What it does |
|---|---|
| `security setup [--yes]` | Shows every download the project's settings need, and exits `3`; `--yes` installs the tools and the public lists on this machine. |
| `security tools` | The tools of each check, and whether each works here. |
| `security lists` | The project's red and black lists. |
| `security models` | The AI models the project's files name, who allows each, and whether it may be used here. |
| `security scan [<path>] [--changed]` | Checks the project and its git history, one path, or only the files changed since the last commit. `--record` keeps the findings as `FIND-` records and closes those a complete scan no longer reports; `--target <SCAN-id>` names the scan target when there are several. |
| `security publish-check <path>` | Checks the exact files about to be published: a package, a site, a document, an image's file, or `docker:<name>`. `--audience public\|customers\|internal` says who receives it, `--to <host>` where it goes, `--target <SCAN-id>` keeps decisions from one version to the next, `--contents <folder>` writes an image's SBOM, `--record` keeps the findings, `--release <version>` keeps what an image holds, for `watch`. |
| `security gate [<base>..<head>]` | Checks a pull request: the files of its last commit and every commit it adds. An older problem is listed and stops nothing, except a secret nobody has decided on. Records nothing. On GitHub: [40 §12.6](40-modules.md#126-the-gate-on-github-step-by-step). |
| `security watch` | The daily check, with today's lists: the project, its history and the released images. Says what is new, what now has a fix, what is overdue, or decided until a date that is near. `--record` and `--target` as for `scan`. |
| `security released` | The released images `watch` checks. `--end <version> --reason "…"` stops checking one: it exits `3`, then `--yes`. |
| `security findings [--all]` | The recorded findings, most severe first; `--all` adds those fixed or found false. |
| `security triage <FIND-id> …` | Records a person's decision on one or more findings with the same cause: `--accept --until <YYYY-MM-DD>` or `--false-positive`, with `--reason "…"`. A risk is accepted for at most 90 days when critical or high, a year otherwise, and may be accepted again. It shows the decision and exits `3`; `--yes` records it. |

- **Exit codes:** `0` complete, nothing blocks · `1` something was not checked · `2` findings block · `3` it is asking
  you. They differ from the CLI's own: here `1` is an incomplete check, never a clean one.
- **`--refresh`** (`scan`, `publish-check`, `gate`) first downloads the public vulnerability lists that are missing or
  too old. `watch` always does. Nothing about the project is sent.
- **`--details`** shows the findings in a build log too, where only counts are printed otherwise. **`--json`** is taken
  by every subcommand but `setup` and `triage`; a check's always holds its findings.
- **`--as`** is taken by those that write: `scan`, `publish-check`, `watch`, `released` and `triage`.

---

## Part 3: Which commands earn their place

The CLI has 64 top-level commands and 126 leaf commands (0.133.0). Most do one clear thing. The ones below
don't: they are legacy, redundant, misnamed, or stubs. The evidence is in `framework/kernel/CLI.md` and the
code at kernel 0.126.0; re-checked against 0.133.0's parser, every command named here still exists. Retiring any of them means a kernel requirement and a migration (IDs and commands are
retired in place, law L7). This list is a proposal, not a decision.

### 🗑 Retire

| Command | Why | Replace with |
|---|---|---|
| `criterion create`, `join`, `push`, `sync`, `status` | `share` is the driver-neutral surface over exactly these (`share push` is `criterion push` on git, and so on). Their second job, the `.criterion` submodule model, is "legacy, for one minor" in `CLI.md`, written when ADR-010 moved criteria to the home store, many kernels ago. Two names for one action double the docs and the grants (`share` and `criterion` both check `cmd:share`). | `share status`, `share create`, `share join` or `open`, `share push`, `share pull` |
| `userid gen` | Nothing calls it: no kernel document, script or agent mentions it beyond `CLI.md` and the 0.38.0 migration. A userid is drawn at an identity's first signature, and people come from catalyst-users. | nothing (internal function) |
| `identity link`, `identity configure --link` | A one-time bridge from migration 0.106.0 (users moved to catalyst-users), nineteen minor versions ago. | nothing, once no deployment older than 0.106.0 remains |
| `user …` | A stub: every form refuses and prints where to go. It exists only so an old habit gets a message. | the refusal text in the `/user` slash command, or an "unknown command; see catalyst-users" hint |
| `role add`, `role modify` | The same stub as `user`. Only `role document` does anything. | keep `role document` alone (see 🔧) |
| `move --to-home`, `init --at` | The legacy layouts. `migrate --apply` already moves a legacy layout, so `move --to-home` is a second spelling, and `init --at` still creates the layout everything else migrates away from. | `migrate --apply`; drop `--at` |

### 🔀 Redundant: merge

| Command | Overlaps with | Proposal |
|---|---|---|
| `validate` | `check` runs `validate` and more, and `report` reuses its counts. Two entry points for "is the chain sound" confuse first-time users, who don't know which to run. | Keep `check`, and expose `check --only chain` (or keep `validate` as a hidden alias). |
| `trace` | `gate`'s `cites` rule is `trace`'s rule, and `gate` is what CI should run (`--protect` registers it). | Fold into `gate` (`gate --pattern-only` for CI without a criterion). Keep `trace` as an alias for a release, then retire it. |
| `try` and `--preview` | `<verb> --preview` *is* `try <verb>`: two spellings of the same report. | Keep `--preview` on each verb, and move `try --proposal` to `reconcile <case> accept --preview`. Then retire `try`, or keep it as the one spelling and drop `--preview`, but not both. |
| `task` | `agent run` dispatches the same slash command to the same agent, natively. It also normalizes events, logs cost and reports denied tools, and it needs neither Task nor a composed `Taskfile.common.yml`. | Retire `task` and the Taskfile composition once `agent run` covers every agent people use; until then, mark `task` deprecated. |
| `share join` (vs `open`) | `open` clones a missing criterion as `share join` does, and also fills the runtime. | Keep `share join <url>` only for a `catalyst.toml` that names no repository, or fold that into `open --url`. |

### 🔧 Keep, but change the shape

| Command | Problem | Proposal |
|---|---|---|
| `landing` vs `serve landing` | One word, two things. `landing` is the *policy* (`IAM/landing.json`); `serve landing` is the server's *landings in flight*. | Rename the policy verb `landing policy init\|show`, or `share policy`. |
| `members` vs `serve members` | `members` changes who belongs (through the server); `serve members` operates the ledger on the host. They read as the same thing. | Rename the host side `serve ledger open\|check\|fingerprint`. |
| `restore` vs `journal restore` | One puts a single entity back (a new journaled change). The other rebuilds the whole tree into a side directory and changes nothing. Same verb, opposite effects. | Rename `journal restore` to `journal snapshot` (or `journal export`). |
| `migrate` vs `definition migrate` | `migrate` catches the deployment up; `definition migrate` overwrites one type's definition. | Rename to `definition upgrade <type> <version>`. |
| Three "protects": `criterion protect`, `share create --protect`, `gate --protect` | The first two protect the criterion's shared branch, the third the product's main branch. | Use `share protect` (from `criterion protect`) and `gate --protect`, and keep `share create --protect` as the shortcut. |
| Two logins: `identity login` and `share login` | `share login` keeps a server token. Once a server runs with `--identity-issuer` and an open membership ledger, it accepts only provider tokens. | Mark `share login` and `serve token` as the "server without an identity provider" path. Retire them when every server uses catalyst-users. |
| `criterion integrity` | Needed (CI and `check` run it), but stranded in a group the rest of which should go. | Move to `share integrity` or `check --merge`, keeping `criterion integrity` as an alias for CI workflows already deployed. |
| `move --name` | Renaming a project is the only job `move` keeps after `--to-home` goes. | Use `catalyst rename-project <new>`, or keep `move --name` alone. |
| `role document` | The only working verb of `role`. | Keep it as `role document`, with `role` showing it in its help. |
| Single-verb groups: `status set`, `index regen`, `repair derived` | An extra word with no sibling. That is harmless and leaves room for siblings, but it is typed often (`status set` most of all). | Accept `catalyst status <id> <status>` as a shorthand for `status set`. |
| Test-only options: `identity whoami --as`, `identity link --as`, `init --userid` | They drive the static test backend and reproducible examples, and show in `--help`. | Hide them from help (`argparse.SUPPRESS`), or move them behind an environment variable. |

### ⚙️ Plumbing: fine as it is, rarely typed by people

`hook start`, `hook stop`, `hook edit`, `hook commit-msg`, `mcp`, `spec`, `recompose`, `id next`, `journal pin` and
`criterion integrity`. These exist so hooks, agents, CI and `sync` have a stable mechanical entry point.
They could be listed under a "plumbing" heading in `--help`, so that the top-level list a person reads shows
about 40 commands instead of 64.

### What stays as it is

Everything else is marked ✅ above: one clear job, nobody else doing it. That covers:

- setup: `init`, `setup`, `open`, `where`, `runtime`, `workspace`, `agent`;
- identity: `identity` (minus `link`);
- checks and reports: `check`, `unrecorded`, `gate`, `monitor`, `review`, `signal`, `report`, `audit`, `badge`;
- reading: `list`, `query`, `view`, `backlog`, `graph`, `impact`, `brief`, `inbox`, `why`;
- writing: `new`, `rename`, `edit`, `link`, `unlink`, `restore`, and the journal's `append`, `adopt`,
  `verify`, `show` and `redact`;
- review: `propose`, `reconcile`, `approve`, `approvals`;
- upgrades: `sync`, `module`, `guide`, `freeze`, `unfreeze`;
- sharing and serving: `share`, `serve`;
- `analysis`.

Done in full, this review takes the CLI from 62 top-level commands to about 53, and leaves one spelling
for each action.

---

## Part 4: Who can run what

### How a right is decided

- **Grants, not role names.** Each person's rights are the grants catalyst-users puts in their token:
  `cmd:<command>` for one slash command of `CODE-OF-CONDUCT.md` §4, `cmd:*` for all of them, and
  `reconcile:full` or `reconcile:propose` for reconciliation cases. A role is only a bundle of grants. The
  bundles below are the kernel's overarching roles (`framework/kernel/templates/roles.template.json`) and
  each module's own roles, as `catalyst role document` prints them for `catalyst-users roles provision`. A
  deployment can grant more, or less, in its own provider.
- **Each writing verb checks one command's grant** (the table below). A verb whose command is not one of
  the deployment's §4 commands is not checked at all: any verified signer may run it.
- **Read-only commands need no grant and no login.**
- `role_check = "warn"` in `catalyst.toml` turns every refusal into a warning.
- **Admin** (`catalyst-admin`, everywhere) and **Criterion Admin** (`criterion-admin`, only in the criteria
  they administer) hold `cmd:*` and `reconcile:full`.

### The roles and what they are granted

Since kernel 0.130.0 (REQ-000134, fw-IDENTITY-000020) each role belongs to its owner. The kernel's overarching
roles grant only the kernel's commands, in every criterion whatever its modules; a module's roles grant only that
module's own commands. A person holds a kernel role for the kernel's verbs, and a module role for that module's
commands. Up to 0.129.0 the kernel's template also held Product Owner, Scrum Master, Tech Lead, Developer, QA and
Stakeholder with the kernel's grants; they are the software-engineering module's now.

**The kernel's roles** (`framework/kernel/templates/roles.template.json`):

| Role | Grants (`cmd:`) | Reconciliation |
|---|---|---|
| Contributor | `create`, `status`, `adopt`, `journal`, `run-analysis` | `propose` |
| Rule Steward | `rule`, `freeze`, `migrate-definition`, `run-analysis`, `reconcile`, `create`, `status`, `adopt`, `journal` | `full` |
| Release Manager | `sync-framework`, `share`, `reconcile`, `status`, `journal` | `full` |
| Observer | none (reads the criterion) | none |
| Admin, Criterion Admin | `*` | `full` |
| **jōshi, duke, duchess** (single-user only) | `*` | `full` |

**The modules' roles** (each module's `module.yaml` `roles`; `catalyst role document` prints them with their
`owner`):

| Role | Module | Grants (`cmd:`) | Reconciliation |
|---|---|---|---|
| Product Owner | software-engineering 5.2.0 | `create-req`, `create-requirement`, `create-fr`, `create-feature`, `roadmap`, `show-backlog` | `propose` |
| Scrum Master / Delivery Lead | software-engineering 5.2.0 | `roadmap`, `show-backlog` | `propose` |
| Tech Lead / Architect | software-engineering 5.2.0 | `create-adr`, `create-req`, `create-requirement`, `create-fr`, `create-step`, `write-instructions` | `full` |
| Developer | software-engineering 5.2.0 | `create-bug`, `create-req`, `create-requirement`, `create-fr`, `create-step`, `create-test`, `write-instructions` | `propose` |
| QA / Tester | software-engineering 5.2.0 | `create-bug`, `create-fr`, `create-test` | `propose` |
| Stakeholder | software-engineering 5.2.0 | none | `propose` since 5.2.0, once the roles are provisioned again; none before |
| Knowledge Curator | knowledge-base 0.9.0 | `kb-setup`, `kb-import`, `kb-classify`, `kb-build`, `kb-refresh`, `kb-audit` | `propose` |
| Security Officer | security 0.1.0 | `security-setup`, `security-scan`, `security-publish-check`, `security-models`, `security-watch`, `security-triage` | `propose` |

**jōshi, duke and duchess are one role.** A single-user criterion (fw-IDENTITY-000016, kernel
released in kernel 0.126.0) has exactly one person. The owner picks the title (`duke`,
`duchess` or `jōshi`); each is a proxy for the role `jōshi`, with the same rights:

- every grant, the `full` reconciliation level, and every role a gate or workflow asks for;
- their own approval counts and satisfies any gate, and they may accept their own proposal (law L4's
  single-user exception, each entry marked `single_user_assent`);
- they sign only on the OS account and machine the criterion is bound to;
- no other role exists in that criterion while it stays single-user, and nobody else signs.

### Command by command

Columns: the kernel's roles, **Con** Contributor · **RS** Rule Steward · **RM** Release Manager · **Obs**
Observer · **Adm** Admin and Criterion Admin · **J** jōshi, duke or duchess. ✓ may run it; — refused. A module
role adds only its own commands (the module column below says which).

#### Anyone, no grant, no login

These only read or only touch the user's own machine:

- `list`, `query`, `view`, `backlog`, `graph`, `impact`, `brief`, `inbox`, `why`, `spec`;
- `check`, `validate`, `report`, `audit`, `badge`, `unrecorded`, `trace`, `approvals`, `landing show`;
- `journal show`, `journal verify`, `journal restore` (the side-directory snapshot), `index regen`;
- `gate` (without `--decline` or `--protect`), `analysis status`, `analysis list`;
- `module list`, `module available`, `module verify`, `module audit`, `module trust` (this machine's own record), `definition list`, `guide list`, `guide show`, `guide for`;
- `where`, `open`, `runtime`, `agent`, `mcp`, `task`, `hook`;
- `identity login`, `identity logout`, `identity status`, `identity whoami`, `identity start` (since 0.127.0) and
  `identity stop` (since 0.135.0), no deployment needed;
- `settings show`, `settings set`, `settings reset` (since 0.136.0): this machine's own settings, no deployment needed;
- `role document`, `share info`, `share status`, `share pull`, `share join`, `share login`;
- `review`, `signal list` (since 0.126.0);
- `criterion status`, `criterion sync`, `criterion join`, `criterion integrity`, and `criterion protect` (the
  provider decides who may protect the branch);
- with the security module: `security setup`, `tools`, `lists`, `models`, `gate`, `findings`, and `scan`, `watch`,
  `publish-check` and `released` as long as they record nothing.

#### Writing verbs

| Command | Grant checked | Con | RS | RM | Obs | Adm | J | Module roles |
|---|---|---|---|---|---|---|---|---|
| `new <type>` (kernel and most module types) | `create` or `create-<type>` | ✓ | ✓ | — | — | ✓ | ✓ | — |
| `new BUG\|REQ\|TEST\|FEAT\|STEP\|ADR` | the module's command (`create-bug`, …) or `create` | ✓ | ✓ | — | — | ✓ | ✓ | PO, TL, Dev, QA, each for its own `create-*` |
| `new KB\|KBUILD` | `kb-setup` / `kb-build` only (`created_by_exclusive`) | — | — | — | — | ✓ | ✓ | Knowledge Curator |
| `rename`, `link`, `unlink`, `repair derived`, `id next`, `id next-rule` | `create` | ✓ | ✓ | — | — | ✓ | ✓ | — |
| `edit` | `create`; a non-admin edits only their own entities, and a linked one becomes a proposal⁸ | ✓ | ✓ | — | — | ✓ | ✓ | — |
| `status set` | `status`, plus the gates and any governing workflow's role | ✓ | ✓ | ✓ | — | ✓ | ✓ | — |
| `approve` | `status`, plus the gate's role; never the version's author | ✓¹ | ✓¹ | ✓¹ | — | ✓¹ | ✓ | — |
| `restore` | `journal-restore` (an alias of `journal`) | ✓ | ✓ | ✓ | — | ✓ | ✓ | — |
| `journal append` | the grant of its `--command` | ² | ² | ² | — | ✓ | ✓ | ² |
| `journal adopt`, `journal redact` | `journal` | ✓ | ✓ | ✓ | — | ✓ | ✓ | — |
| `propose` | none since 0.139.0; level `propose` or `full` | ✓³ | ✓ | ✓ | — | ✓ | ✓ | ✓³ |
| `reconcile <case> accept\|accept-with-edits\|reject`, and `close` of any other case | `reconcile`, and level `full`; never accepted by the proposal's author⁸ | — | ✓ | ✓ | — | ✓ | ✓ | — |
| `reconcile <case> propose`, and `close` of your own open proposal | none since 0.139.0; level `propose` or `full` | ✓³ | ✓ | ✓ | — | ✓ | ✓ | ✓³ |
| `freeze`, `unfreeze` | `freeze` | — | ✓ | — | — | ✓ | ✓ | — |
| `definition migrate` | `migrate-definition` | — | ✓ | — | — | ✓ | ✓ | — |
| `guide migrate` | `migrate-definition` | — | ✓ | — | — | ✓ | ✓ | — |
| `analysis start\|record\|diff\|reconcile\|decide\|close\|abandon` | `run-analysis` | ✓ | ✓ | — | — | ✓ | ✓ | — |
| `sync plan\|apply`, `module install\|upgrade`, `migrate --apply`, `workspace upgrade` | `sync-framework` | — | — | ✓ | — | ✓ | ✓ | — |
| `share push\|create`, `criterion push\|create` | `share` | — | — | ✓ | — | ✓ | ✓⁴ | — |
| `landing init` | `share`, and an admin | — | — | — | — | ✓ | ✓ | — |
| `merge on`, `merge off` | an admin | — | — | — | — | ✓ | ✓ | — |
| `gate --decline` | no grant (not a §4 command); only the artifact's owner (Assignee, else signer) | owner | owner | owner | owner | owner | ✓ | owner |
| `gate --protect` | no grant; the provider decides who may protect the branch | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `identity configure` | no grant (not a §4 command): any verified signer⁵ | ✓ | ✓ | ✓ | ✓ | ✓ | — | ✓ |
| `identity single` | `cmd:*`: an admin becomes the jōshi | — | — | — | — | ✓ | ✓⁶ | — |
| `identity multi`, `identity rebind` | the jōshi only | — | — | — | — | — | ✓ | — |
| `monitor --branch <b>` (since 0.126.0) | Criterion Admin of the criterion, Admin; the jōshi | — | — | — | — | ✓ | ✓ | — |
| `signal add` (since 0.126.0) | whoever monitors the source | — | — | — | — | ✓ | ✓ | — |
| `signal settle --how code` (since 0.126.0) | `journal` | ✓ | ✓ | ✓ | — | ✓ | ✓ | — |
| `signal settle --how rule\|dismiss` (since 0.126.0) | `journal` and `rule` | — | ✓ | — | — | ✓ | ✓ | — |
| `git commit` past a commit-break (the hook) | stops a holder of `rule` until `Catalyst-Ack:`; lets anyone else through with the break recorded | ✓ | ✓⁷ | ✓ | ✓ | ✓⁷ | ✓⁷ | ✓ |
| `user …`, `role add\|modify` | refuse for everyone: people and roles are catalyst-users' | — | — | — | — | — | — | — |
| `members list\|add\|remove\|adopt` | an admin of the served criterion | — | — | — | — | ✓ | — | — |
| `init`, `init --mode duke\|duchess\|jōshi` | none: whoever installs signs first | anyone | | | | | | |
| `serve`, `serve token\|key\|landing\|members` | none in catalyst: whoever operates the server's host | host | | | | | | |
| `security scan\|watch\|publish-check --record` (security 0.1.0) | `security-scan` | — | — | — | — | ✓ | ✓ | Security Officer |
| `security publish-check --release`, `security released --end` (security 0.1.0) | `security-publish-check` | — | — | — | — | ✓ | ✓ | Security Officer |
| `security triage --yes` (security 0.1.0) | `security-triage` | — | — | — | — | ✓ | ✓ | Security Officer |

1. Only someone holding the role the gate names, never the author of the version approved. The jōshi
   approves alone, their own work included.
2. Whoever holds the grant of the command the entry is for (`--command /status` needs `status`, …).
3. Whoever's role carries the reconciliation level `propose` or `full`. Up to 0.138.2 these verbs also took
   `cmd:reconcile`, so the Contributor and most module roles were refused (BUG-000101).
4. Through git only: a single-user criterion refuses `share create --driver serve` and `members`.
5. Refused in a single-user criterion, where `identity multi` replaces it.
6. On a single-user criterion it only changes the title (duke, duchess, jōshi).
7. A holder of the rule grant is stopped by a break until they settle it or acknowledge it (`Catalyst-Ack:`).
8. Where an admin turned the merge table on (since 0.142.0), on the parts its lines cover: `edit`, `link`, `unlink` and
   `rename` need no grant from a role that decides or writes the part, on anyone's entity. A proposal is decided by
   whoever decides every part it changes, or by an admin; a `full` level alone no longer does.

#### Slash commands with no CLI verb of their own

These module commands are run by the agent from their procedure (`catalyst spec <name>`). They write
through the verbs above, so those verbs' grants apply too.

| Command | Grant | Who holds it |
|---|---|---|
| `/roadmap`, `/show-backlog` (software-engineering) | `roadmap`, `show-backlog` | PO, SM (module roles), Adm, J |
| `/check-rules`, `/help`, `/list` | none (read-only) | anyone |
| `/rule create\|amend\|retire` (kernel, since 0.126.0) | `rule` | RS (by default since 0.130.0), Adm, J |
| `/review-changes <commit>` (kernel, since 0.126.0) | `review-changes` | Adm, J (run by the source's monitor) |
| `/kb-setup`, `/kb-import`, `/kb-classify`, `/kb-build`, `/kb-refresh`, `/kb-audit` (knowledge-base 0.9.0) | their own | Knowledge Curator, Adm, J |
| `/security-setup`, `/security-scan`, `/security-publish-check`, `/security-models`, `/security-watch`, `/security-triage` (security 0.1.0; each runs `catalyst security …`) | their own, once something is recorded | Security Officer, Adm, J |

### What the mapping shows

The code and the roles template disagree in a few places. Each is worth its own bug or requirement:

- **Fixed in 0.139.0 (BUG-000101): the reconciliation level `propose` was unreachable for most roles.**
  `catalyst propose` also checked `cmd:reconcile`, which only the Rule Steward, the Release Manager and the
  admins hold. It checks the level alone now; deciding a case still takes `cmd:reconcile`.
- **`identity configure` and `gate --decline` check no grant.** Neither is a §4 command, so any verified
  signer may repoint the criterion's identity provider. `gate --decline` is still limited to the
  artifact's owner by its own check; `identity configure` has no such limit and should require an admin.
- **`journal adopt` checks `journal`, not `adopt`.** Since 0.130.0 the two grants no longer have the same
  holders: the Release Manager holds `journal` but not `adopt`, so it may adopt commits though the template
  does not grant it `/adopt`. The `adopt` grant is never read by the CLI.
- **`restore` is open to the Release Manager.** It checks `journal-restore`, an alias of `/journal`, so the
  Release Manager may rewrite an entity to an older version, though it may not `create` or `edit` one. (Up to
  0.129.0 the same held for the Scrum Master.)
