---
qep: 3
title: Repository Naming and Types
author: "@mmcky"
status: Accepted
type: standard
version: 5
version-hash: 12f4f87  # stamped by CI; do not edit
created: 2026-07-10
discussion: https://github.com/QuantEcon/qeps/pull/7
related: [6]
---

# QEP-3: Repository Naming and Types

|              |                                      |
| ------------ | ------------------------------------ |
| **QEP**      | 3                                    |
| **Title**    | Repository Naming and Types          |
| **Author**   | @mmcky                               |
| **Status**   | Accepted                             |
| **Type**     | standard                             |
| **Version**  | 5                                    |
| **Created**  | 2026-07-10                           |
| **Discussion** | [QuantEcon/qeps#7](https://github.com/QuantEcon/qeps/pull/7) |
| **Related**  | [QEP-6](qep-0006-project-trackers-and-working-records.md) — where a project's plan and decisions live |

## Summary

This QEP makes the QuantEcon organization's repository namespace a decided standard
and defines:

- a naming **grammar** — a dash prefix encodes a repository's *type*; a dot suffix
  encodes a *variant* of the same content;
- a **registry** of type prefixes, each with its meaning, default visibility, and
  lifecycle;
- a **naming rule for software** — a published package or a fork keeps the name its
  ecosystem knows it by, a software project that stands on its own keeps its own, and
  none of them takes a type prefix;
- a convention for **teaching events**, the organization's largest family with no
  naming convention at all; and
- a **migration and archival policy** — new repositories must comply; existing ones
  are renamed opportunistically or simply archived; a repository that has outgrown its
  type is succeeded, never renamed into it.

The [team manual](https://manual.quantecon.org)'s repository-conventions page
remains the operational how-to and will follow this QEP.

## Motivation

QuantEcon's repository namespace has drifted: of roughly 245 non-archived
repositories, only about 40% follow a documented naming convention. Placement
questions are re-litigated project by project; teaching events — the
organization's largest family, at ~55 repositories — use at least eight naming styles
(`imf_2024`, `2026-nyu-course`, `workshop.africa-july2023`); load-bearing conventions
such as the `.{lang}` suffix for translated lectures are written down nowhere; and
the open lecture-rename proposals
([meta#333](https://github.com/QuantEcon/meta/issues/333),
[meta#334](https://github.com/QuantEcon/meta/issues/334)) have no policy to cite. A
naming standard defined once for the whole organization makes placement decidable,
renames routine, and the conventions that tooling already depends on citable.

## Proposal

### 1. Naming grammar

1. Repository names are lowercase and use only characters that need no shift key:
   dashes, not underscores; no capitals. (A name that its ecosystem, its upstream
   project or its domain fixes is exempt — see *Exemptions*.)
2. **A dash prefix encodes the repository's type**: `{type}-{name}` (e.g.
   `lecture-dp`, `dashboard-translations`, `workspace-lectures`). Types are drawn from
   the [type registry](#type-registry).
3. **A dot suffix encodes a variant or companion of the same content**:
   `{repo}.{variant}`. Established suffixes:

   | Suffix | Meaning | Example |
   |---|---|---|
   | `.notebooks` | notebook companion of a lecture series | `lecture-dp.notebooks` |
   | `.myst` | the MyST edition of a work whose primary repository is in another format: its content as MyST Markdown, built into a web edition | `book-econometric-theory.myst` (for `book-econometric-theory`) |
   | `.companion` | public companion site of a book; the base names the work, which may span several volume repositories | `book-networks.companion`, `book-dp.companion` (for `book-dp1`, `book-dp2`) |
   | `.{lang}` | translated edition (lowercase IETF tag) | `lecture-python-programming.zh-cn`, `lecture-python-programming.fa` |
   | `.{ecosystem}` | edition or package built for a named ecosystem; a published package keeps the ecosystem's own suffix and casing (*Exemptions*) | `QuantEcon.py`, `QuantEcon.jl`, `quantecon-theme.mystmd`, `myst-markdown.nvim` |
   | `.results` | a benchmark's run records: each run's outputs, judgements and scores, with the release of the benchmark that produced them | `benchmark-code-review.results` |

   Suffixes stack, an edition before a companion: `{repo}.{edition}.{companion}`. The
   editions are `.myst`, `.{lang}` and `.{ecosystem}`, and the other suffixes are
   companions, so the run records of `benchmark-translate.zh-cn` are
   `benchmark-translate.zh-cn.results`.

   `.myst` marks a second format, not MyST content as such. A work whose primary
   repository is already MyST takes the bare name — a lecture series is
   `lecture-dp`, not `lecture-dp.myst` — because that repository is the work, not a
   variant of it, and the suffix then tells a reader that another source exists.

   `.myst` and `.mystmd` are different suffixes. `.myst` names a work's content
   written in MyST; `.mystmd` names software built for the `mystmd` tool, such as a
   theme (`quantecon-theme.mystmd`), under `.{ecosystem}`.

   The `.{lang}` suffix is machine-consumed: `action-translation` locates translated
   editions by this pattern, so any change to it must be coordinated with that
   tooling.

4. Dots are **reserved** for variant suffixes; a type prefix always takes a dash. The
   dotted type forms that predate this QEP (`project.{name}`,
   `audit.{yyyy}-{mm}.{topic}`, `benchmark.{topic}`) are non-compliant and are renamed
   under the *Migration and archival policy*, with any genuine variant moving to the
   dot:
   `benchmark.translate-zh-cn` → `benchmark-translate.zh-cn`.
5. **Name tokens pass the reversal test**: choose tokens so the name reads as natural
   English when expanded — singular inside compounds (`compliance-lecture-style` →
   "lecture-style compliance"), plural for whole-domain tokens
   (`dashboard-translations`). This settles singular/plural choices mechanically.

<span id="type-registry"></span>

### 2. Type registry

**Content** — the organization's published material, maintained indefinitely.

| Prefix | Meaning | Visibility | Lifecycle |
|---|---|---|---|
| `lecture-{topic}` | official lecture series (+ `.notebooks`, `.{lang}` variants) | public | living |
| `book-{name}` | textbook project (+ `.myst` web edition, `.companion` site) | private | living |
| `quantecon-book-{name}` | companion software package for a book | public | living |

**Teaching**

| Prefix | Meaning | Visibility | Lifecycle |
|---|---|---|---|
| `workshop-{yyyy}-{mm}-{name}` | workshop, summer school, or tutorial | public (typically) | frozen and archived after the event |
| `course-{yyyy}-{mm}-{name}` | semester or short course | public (typically) | frozen and archived after the course |
| `conference-{yyyy}-{mm}-{name}` | conference or meeting materials | public (typically) | frozen and archived after the event |

The date is the event's start month (`workshop-2022-07-africa`, `course-2026-01-nyu`),
the pattern `audit-*` uses: a family sorts chronologically, and an archival sweep is
a prefix match.

**Operations** — the repositories through which the organization plans and runs its
own work. Six types, each named for what the repository *does*: `project-*`
**decides**, `workspace-*` **operates**, `dashboard-*` **measures**, `reporter-*`
**narrates**, `task-*` **executes**, `compliance-*` **assesses** — never for how it
runs or what starts it (`task-backups`, not `workflow-backups` or `cron-backups`).
`action-*` joins this table as the shared automation building block; its name follows
*Exemptions*.

| Prefix | Meaning | Visibility | Lifecycle |
|---|---|---|---|
| `project-{name}` | planning and decision home for an initiative or program: its tracker and `Decision` issues ([QEP-6](qep-0006-project-trackers-and-working-records.md)), research, reports; no production code (may carry a minimal command bench — see boundary rules) | private | goal-scoped — lives and dies with its goal (initiatives end; programs run long) |
| `workspace-{collection}` | cross-repo operating bench for a repo family: manifest + runner, humans executing across the set; never vendors content | private | fleet-scoped — persists as long as the family, and outlives every project that passes through it |
| `dashboard-{domain}` | machine-updated dashboard of facts about a domain: collector + versioned data + static site | either | domain-scoped — outlives any project |
| `reporter-{name}` | read-only automation that observes org or web state and writes reports, digests or dashboard-adjacent narrative; needs read scopes (plus issue/PR comment) only | either | ongoing |
| `task-{name}` | automation with write access to org resources, executing recurring org chores (backups, archival sweeps); the machinery that does a chore, not a task tracker — work tracking stays in tracker issues | either | ongoing |
| `compliance-{domain}` | standing record of a domain's conformance with a named standard: rubric + runbook, findings and scores re-measured in place per pass; versioned history seeded from each absorbed audit | public (typically) | standard-scoped — durable while the standard is enforced |
| `action-{name}` | reusable GitHub Action consumed by other repos via `uses:` | public | ongoing |

Boundary rules:

- **`dashboard-*` holds the numbers; `project-*` holds the narrative.** A dashboard may
  incubate as hand-maintained tables inside a project repo; once a machine collects
  the numbers on a cadence, it graduates to a `dashboard-*` repo named for the *domain
  it measures*, not the project that created it.
- **A `project-*` repo is organized around a goal; a `workspace-*` repo around a
  fleet.** A project may carry a minimal command bench (manifest + runner) for the
  repos it is changing; the bench graduates to a `workspace-*` once it is shared
  across initiatives or serves routine fleet operations.
- **The automation types split on the read/write boundary, not the trigger.**
  `reporter-*` observes and narrates with read scopes; `task-*` acts with write
  access to org resources. This makes the automation estate triage-able for security
  review directly from the repository list.
- **`dashboard-*` reports what machines observe; `compliance-*` records what a rubric
  adjudicates.** Litmus test: a script with no human judgment could produce the
  number → `dashboard-`; publication requires reviewing findings, or the repo recommends
  anything → `compliance-`. Adjudicated numbers never appear on a `dashboard-*` site. Facts a
  person declares, such as the list of what is measured, may sit beside the numbers as
  configuration changed only by review, but are never shown as measured.
- **A `dashboard-*` repo is a dashboard; what serves dashboards is not.** Shared
  tooling — a theme, a starter, a build step — takes the type of what it is
  (`template-dashboard`, an action in `actions`), never the `dashboard-` prefix, which
  would read as a dashboard *of* that tool. The directory of every dashboard is the
  reserved singleton `dashboards`.
- **The audit is the event; the compliance repo is the ledger.** A one-off
  examination publishes as `audit-{yyyy}-{mm}-{topic}` and freezes. When examinations
  acquire a cadence, an owner and a runbook, the standing record is a `compliance-*`
  repo; absorbed audit repos are archived (content stays public and citable), never
  renamed.

**Supporting**

| Prefix | Meaning | Visibility | Lifecycle |
|---|---|---|---|
| `test-{name}` | test double or CI target for tooling, pilot-scoped or standing (`test-cli` is a standing target for `cli`) | either | pilot-scoped doubles are archived when the pilot ends; a standing target lives as long as the tooling it tests |
| `template-{name}` | template repository | public | living |
| `tool-{name}` | internal, unpublished tooling — scripts and benches that are not installable and not meant to be; a tool published to an ecosystem takes its package name instead, and one that stands on its own keeps its own (*Exemptions*) | either | living |
| `contractor-{name}` | payment artifacts for an individual RA/contractor | private | per engagement |
| `audit-{yyyy}-{mm}-{topic}` | dated point-in-time audit | public (typically) | frozen once published; archived once absorbed into a `compliance-*` ledger (see boundary rules) |
| `benchmark-{topic}` | benchmark dataset / evaluation harness (+ `.results` run records, temporary hosts) | either | living |

A new benchmark keeps its runs in its `.results` companion, not in the base, and an
existing one moves them there when it is next maintained (*Migration and archival
policy*). The base holds what a run needs (its cases, any answer keys, the judge and the
harness), released in versions; the companion holds what runs produce, which grows with
every model tried. Running an evaluation then never downloads the pool of past results,
and the benchmark's history records changes to the benchmark, not runs.

A suffix the *Naming grammar* does not establish marks a benchmark's temporary host,
such as one that replays its cases as pull requests for a reviewer that runs only inside
a repository (`benchmark-code-review.replay-01`). A host holds only what one batch of
runs needs, with as few cases as keeps one case's later history from reaching another,
and is archived once the batch is judged.

A `benchmark-*` repository is public unless it holds answer keys that must stay out of
public training data, or cases from private repositories. Each of its companions is
judged the same way, on what it holds: a `.results` companion that quotes no answer key
and nothing from a private repository may be public while its base is private.

### 3. Exemptions — names that are load-bearing elsewhere

- **Published software packages take their ecosystem name, unprefixed** — the
  repository name equals the name the package is registered under (PyPI, npm, Julia
  General, …): `QuantEcon.py`, `GameTheory.jl`, `sphinx-tojupyter`. This is a forward
  rule for new packages, not merely grandfathering: install commands, badges and
  citations depend on the repo and registry names agreeing. (`action-*` is the same
  principle for the Actions marketplace.)
- **A software project that stands on its own keeps its own name, with no type prefix**,
  even when no registry publishes it. It stands on its own when people install it or open
  it by name: a package or a plugin installed from its repository, or an application or a
  hosted tool with no domain to name it. Scripts run from a checkout do not. That name is
  what its users and its documentation use, and a prefix would say only that it is
  software. A project that a registered type describes still takes that type, because the
  type says what it is for. The name does not start with a registered prefix, because a
  reader would take the repository for that type. It otherwise follows the *Naming
  grammar*, or the form its ecosystem uses (`Name.jl`), so that registering it later
  renames nothing.
- **Forks** keep the upstream name (`mystmd`, `gametracer`).
- **Deployed web properties** are named by their domain
  (`atlas.quantecon.org`; the dots here are the domain's, not variant suffixes).

### 4. Reserved names

Singletons with an org-wide role, outside the prefix system: `meta`, `qeps`,
`dashboards`, `manual`, `actions`, `lectures`, `skills`, `cli`, `website`,
`grant-admin`, `grant-fundraising`, `admin`, `vault`, `governance`, `projects`,
`.github`. New singletons should be rare and need a stronger reason than a new prefix
would.

### 5. Migration and archival policy

- **New repositories must follow this QEP** from the date it is accepted. The
  new-repository checklist in the team manual references the registry above.
- **No bulk renames.** Existing repositories are renamed opportunistically — when a
  repo is actively maintained and a rename is proposed in its own issue tracker.
  Redirects make renames cheap, but CI, submodules and hard-coded paths still need
  checking, so renames ride on active maintenance rather than a campaign.
- **Renames fix names; they never transmute types.** A repository that has outgrown
  its type is *succeeded* by a new repository of the right type and archived, never
  renamed into the new type. A prefix this QEP renames is a rename, not a change of
  type: its repositories take the new prefix under the policy above and keep the old
  one until then (`status-*` is the former `dashboard-*`).
- **Rename and succession proposals are adjudicated against the published record**: a
  repo *planning* a series is not yet a repo *having* one.
- **Concluded events are archived, not renamed.** Archiving makes them read-only
  while content stays public and citable; an annual sweep archives the previous
  cycle's concluded events. Legacy names are grandfathered at archival.
- **Unmaintained legacy repositories** keep their names until archived.

## Alternatives considered

- **One `event-` prefix instead of `workshop-`/`course-`/`conference-`.** Rejected:
  the three-way split matches how the team already speaks and names, and the reader
  of a repo list gets more signal at no extra grammar cost.
- **A `workflow-*` type, and registering `reports-*`.** Rejected: `workflow-` names
  the mechanism rather than the role — every repository has `.github/workflows/`, so
  "contains workflows" distinguishes nothing — and `reports-*` would legitimize a
  single-member family. Both incumbents rename into the `reporter-*`/`task-*` pair.
  Candidate names colliding with the org's
  mathematical and economic vocabulary (`operator-`, `agent-`) or naming a cadence,
  mechanism or trigger (`routine-`, `bot-`, `cron-`, `job-`) were rejected; full
  record in the
  [discussion](https://github.com/QuantEcon/qeps/pull/7#issuecomment-4980556272).
- **Folding fleet benches into `project-*` (no `workspace-*` type).** Rejected:
  `workspace-lectures` — the manifest, runner and clone root for the lecture family —
  serves several concurrent initiatives at once and outlives each of them, which is
  precisely the fleet condition; and the *Migration and archival policy* forbids renaming a live repo into a
  different type.
- **Renaming the `workspace-*` prefix**, since it names the *place* while the other
  operational types name what the repository does. Rejected: the asymmetry is
  deliberate — the automated types are named for what they do because machines have
  no location, while a fleet bench is the one operational repo humans work *in*. No
  candidate (`maintenance-`, `ops-`, `fleet-`, `bench-`, …) said better what the repo
  *is*. One cost is accepted knowingly: `workspace-` and `workshop-` differ by two
  characters, so the pair needs care in the manual's worked examples.
- **An `evaluator-*` type for model evaluations.** Rejected: `benchmark-*` already
  names a dataset with its evaluation harness, and a second prefix would split one
  kind of repository by what it evaluates.
- **A benchmark's temporary hosts under `test-*`.** Rejected: a host that replays a
  benchmark's cases is close to a `test-*` test double, but a suffix on the benchmark's
  own name groups the hosts with their benchmark and states their lifecycle.
- **Keeping a benchmark's runs in its base repository.** Rejected: the base is what
  every run downloads, and its runs soon outweigh it (one benchmark's first round of
  runs, on 21 of its cases, produced 577 MB of output, against 16 MB for all 79
  cases), so every run would carry the pool of past results, and a versioned
  benchmark's history would fill with run records.
- **Folding conformance records into `dashboard-*`, or de-dating `audit-*` into a living
  series.** Rejected: `dashboard-*`'s promise is *re-run the collector, get the same
  number*, and rubric-adjudicated scores behind that prefix would launder opinion as
  fact; an audit is an event even when it recurs. The living thing is the ledger:
  `compliance-*`.
  ([discussion](https://github.com/QuantEcon/qeps/pull/7#issuecomment-5421261197))
- **Keeping `status-*` as the prefix of the measuring type.** Rejected: the type is read
  through a directory of dashboards, where *dashboard* is the word a reader meets, and it
  now covers views that *status* misdescribes, such as analytics and build telemetry.
  The rename keeps the type's promise unchanged.
- **Naming the directory of dashboards by its domain, under *Exemptions*.** Rejected:
  the directory is an organization-wide singleton whose role outlives any one address, so
  it takes a reserved name rather than its host's.

