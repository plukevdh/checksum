---
name: checksum-design
description: Write or revise a checksum design. Use when the checksum router selects the design phase - the design is absent, incomplete, or stale. Researches the codebase and the author's inputs into a semi-technical working design the author approves and the plan is written from.
---

# Checksum: Design

The design is the **author's working paper**. Its reader is the person running
checksum, and it has two jobs: give them researched, verified ground to shape the
documents they write for others (an RFC, a one-pager, a proposal), and give the
plan phase the architecture, contracts, scenarios, and decisions it is written
from. It is semi-technical: behavior, components by role, contracts between
systems, edge cases, approaches with reasons. Approving it means "build that
thing."

It must stay true if the implementer makes different engineering choices. Files,
line numbers, internal names and signatures, schedules, tooling steps, and exact
commands belong to the plan, whose reader is the implementer.

The design is not the reader-facing document and does not try to be. It never
describes its own role or relationship to other documents; it states findings
and decisions.

Consume relevant effective values, sources, and binding general/design prose under
the [shared preference contract](../checksum/references/preferences.md#resolve-once-consume-everywhere),
including direct invocation.
`<artifacts dir>` means `effective["general.artifacts-dir"]`.
Require a slug and completed router entry gates. Otherwise run the router first.

## Understand before proposing

- Explore relevant code, patterns, recent commits, and prior `<artifacts dir>/`
  work in this area. The design must be driven by what the affected code actually
  does and allows; only the findings' expression changes level. Behavior, existing
  commitments, and constraints you learn go in the design; the paths, structures,
  and interfaces you learned them from go in the plan.
- Human-written documents for this change (an RFC, a one-pager, discovery notes,
  an issue) are **inputs**, listed in the header. Read them first. The design
  carries their decisions forward, verifies their claims against the code, and
  records under `Current State` what they got wrong or did not know, marked as
  corrections, so the author can fix the source document. Never copy their prose
  wholesale, and never treat `design.md` as their implementation annex: it is a
  complete design on its own.
- Bugs require the [diagnosis contract](../checksum-debug/references/diagnosis.md)
  unless causal evidence already confirms the cause. Require observed/expected
  behavior, reproduction or exact blocker, causal evidence, and regression condition.
  Carry these plus confidence and fix boundary into the design without repeating
  investigation. If neither diagnosis nor confirmed evidence exists, return to the
  router for debug. Do not diagnose here.
- Ask consequential questions **one at a time**, immediately. Consequential means
  changing scope, observable behavior, risk, what counts as done, or external
  effects; an implementation or testing choice is consequential only when it
  changes one of those. Prefer real multiple-choice options. Record answers and sources, then
  revise affected sections. Never defer these questions to a list, plan, or
  implementer. Use judgment only for non-consequential details. Pure
  implementation choices are the plan's to make; note them under
  `Deferred to the plan` instead of asking.
- Decompose independent features first: one design per feature. A feature that
  spans several repositories keeps **one design**, written in the repository that
  owns the entry point; it is the single place the orchestration lives. Each
  touched repository then gets its own plan, housed in that repository.

## Propose approaches

Present 2–3 distinct approaches and trade-offs, recommendation first with reasons.
Remove unrequested features. Prefer standard library/installed dependencies over new
ones. Present complexity-sized sections, checking with the user after each.

## Write the design

Write `<artifacts dir>/YYYY-MM-DD-<slug>/design.md`. Read the resolved
`effective["design.template"]` first. The contract resolves the
[built-in default](references/design-template.md) from the skills-library root and
user paths from the repository root. If an override is unreadable, stop and ask for
a corrected path or explicit permission to use the built-in. Never silently fall back.
All templates must retain:

- **The metadata header** (`Date`, `Status`, `Slug`, `Inputs`): the router and
  lifecycle key on `**Status:**` there.
- **Success scenarios with stable IDs** (`SC1`, `SC2`, …): given/when/then in the
  user's terms, including failure-side scenarios. A reader should picture each
  one. Downstream phases cite the ID; the design never names the test, command,
  or route that proves it.
- **Architecture:** components by role, what changes in each, and the key flows.
- **External contracts:** only what other systems or users see. Exact names are
  right here because the name is the contract.
- **Edge cases/failure behavior:** enumerate malformed input, empty states,
  concurrency, partial failures, and other applicable cases.
- **Explicit out-of-scope boundaries**, with a word on why.
- **Approaches considered**, including the chosen approach's reason and cost and
  each rejected alternative's decisive reason.
- **Deferred to the plan:** choices the design leaves open, with constraints.

Keep it tight. Each section says what it must and stops. Prefer one concrete
example over a paragraph of description. When an optional section (`Diagnosis`,
`Delivery Shape`) has nothing to say, omit the heading rather than write "none".

Exploration fills your context with paths, identifiers, and code structure. None of
it goes in the design, not as sections and not as an appendix. To keep it, start a
`plan.md` with `**Status:** Draft` and fill its `Implementation Context` now; the
plan phase reverifies it against the code when it drafts tasks. A plan drafted this
way is never Approved before the design is.

## Self-review, then the gate

Re-read and correct placeholders, TBDs, vagueness, contradictions, and assumptions
inconsistent with the repository. Ask about ambiguous requirements and record answers.
Propose decomposition into separate designs if the scope holds more than one
feature; use `Delivery Shape` when one feature needs more than one plan.

Apply the level test to every sentence: if it would have to change because the
implementer chose a different file layout, module split, internal name, or idiom
while delivering the same observable behavior, delete it. File paths, line numbers,
internal table and column lists, internal signatures, cron schedules, tooling
steps, test names, and `Run:` commands fail the test; contracts between systems,
exact constraint values, and observable behavior pass it.

Then remove process commentary: any sentence about what this document is, which
phase reads it, what belongs elsewhere, or how the workflow proceeds. The template
placeholders describe sections to you; none of their wording survives into the
finished design.

For a change spanning several repositories, fill `Delivery Shape`: per repository
what it owns, provides, consumes, and follows; the delivery order; and which
scenarios are observable only after more than one repository ships. The plan phase
in each repository reads its row and nothing else about the others.

Unanswered consequential questions keep status Draft/Blocked and prohibit planning,
even with approval. Record bounded non-material assumptions as decisions with
evidence and impact-if-false, not disguised questions.

Set `**Status:** Draft`, show its path, request review, and **stop and wait**.
Explicit yes: set `**Status:** Approved` and return to the router.
Requested changes: revise and ask again. No planning/implementation before approval
and question completeness.
