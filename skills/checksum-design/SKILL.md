---
name: checksum-design
description: Write or revise a checksum design. Use when the checksum router selects the design phase - the design is absent, incomplete, or stale. Turns an idea into a user-approved record of what will be built, why, and how done is observed.
---

# Checksum: Design

The design is written **for the user**: it records what will be built, why, the
boundaries, and the observable behaviors that define done. Approving it means
"build that thing." It must stay true if the implementer makes different
engineering choices. Files, line numbers, internal names and signatures, and
exact commands belong to the plan, whose reader is the implementer.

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
- Decompose independent subsystems first: one design per independently shippable piece.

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

- **Observable success criteria with stable IDs** (`SC1`, `SC2`, …): the outcome an
  observer sees, in the user's terms. Downstream phases cite the ID; the design
  never names the test or command.
- **Edge cases/failure behavior:** enumerate malformed input, empty states,
  concurrency, partial failures, and other applicable cases.
- **Acceptance scenarios:** per SC ID, given/when/then in product terms, including
  failure-side scenarios. These are the targets the plan's checks must hit.
- **Explicit out-of-scope boundaries.**
- **Deferred to the plan:** choices the design leaves open, with constraints.

Exploration fills your context with paths, identifiers, and code structure. None of
it goes in the design, not as sections and not as an appendix. To keep it, start a
`plan.md` with `**Status:** Draft` and fill its `Implementation Context` now; the
plan phase reverifies it against the code when it drafts tasks. A plan drafted this
way is never Approved before the design is.

## Self-review, then the gate

Re-read and correct placeholders, TBDs, vagueness, contradictions, and assumptions
inconsistent with the repository. Ask about ambiguous requirements and record answers.
Propose decomposition if scope exceeds one plan.

Apply the level test to every sentence: if it would have to change because the
implementer chose a different file layout, module split, internal name, or idiom
while delivering the same observable behavior, delete it. File paths, line numbers,
internal signatures, test names, and `Run:` commands fail the test; public
contracts, exact constraint values, and observable behavior pass it.

Unanswered consequential questions keep status Draft/Blocked and prohibit planning,
even with approval. Record bounded non-material assumptions as decisions with
evidence and impact-if-false, not disguised questions.

Set `**Status:** Draft`, show its path, request review, and **stop and wait**.
Explicit yes: set `**Status:** Approved` and return to the router.
Requested changes: revise and ask again. No planning/implementation before approval
and question completeness.
