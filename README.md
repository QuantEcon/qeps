# QuantEcon Enhancement Proposals (QEPs)

QEPs are short, durable documents that record decisions affecting **more than one
QuantEcon repository**, or that **change how the team works** — label conventions,
editorial policy, tooling standards, licensing, and similar cross-cutting choices.

They give QuantEcon one place to find *what* was decided, *when*, and *why*, with a
consistent shape and a clear decision rule. Everyday, single-repo work does **not**
need a QEP.

📖 **Rendered index:** https://quantecon.github.io/qeps

## Index

| QEP | Title | Type | Status | Version |
|-----|-------|------|--------|---------|
| [QEP-1](qeps/qep-0001-purpose-and-process.md) | QEP Purpose and Process | process | Accepted | v4 |
| [QEP-2](qeps/qep-0002-standard-github-labels.md) | Standard GitHub Label Set and Labelling Policy | standard | Accepted | v3 |
| [QEP-3](qeps/qep-0003-repository-naming-and-types.md) | Repository Naming and Types | standard | Accepted | v3 |
| [QEP-4](qeps/qep-0004-automation-registry-and-label-coordination.md) | Automation Registry and Label Coordination | standard | Withdrawn | v0 |
| [QEP-5](qeps/qep-0005-code-of-ai-use.md) | Code of AI Use | standard | Accepted | v2 |
| [QEP-6](qeps/qep-0006-project-trackers-and-working-records.md) | Project Trackers and Working Records | standard | Accepted | v0 |
| [QEP-7](qeps/qep-0007-project-management-protocols.md) | Project Management Protocols | standard | Withdrawn | v0 |

QEPs that set an ongoing rule are **maintained in place**: a substantive amendment bumps
the QEP's `version` (shown above) under the same review process, rather than superseding
the whole document — see **QEP-1**. The index table is **generated** from each QEP's
frontmatter after merge — do not hand-edit it; `version-hash` is stamped at the same time.
`Version` shows `v{N}` from `v0` up; a `–` marks a QEP the stamp has not reached yet
(see QEP-1's *Automation*).

## Proposing a QEP

1. **Float the idea.** Open a [QEP discussion issue](../../issues/new/choose) to
   socialise it and confirm it needs a QEP.
2. **Draft it.** Copy [`qeps/template.md`](qeps/template.md) to
   `qeps/qep-XXXX-short-slug.md`, fill it in with **Status: Draft**, and open a PR.
   The index row above is generated at merge — do not add one.
3. **Decide.** A Core Maintainer other than the author approves it once it has been
   announced and no objection is outstanding — nobody accepts their own QEP; the QEP is
   merged recording the outcome (Accepted / Rejected / Withdrawn).

The process itself is defined in **QEP-1**.

## Background

The QEP process was proposed and discussed in
[QuantEcon/meta#325](https://github.com/QuantEcon/meta/issues/325).
