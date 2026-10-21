---
name: checksum-design
description: Write or revise a checksum design. Use when the checksum router selects the design phase - the design is absent, incomplete, or stale. Turns an idea into an approved design with observable success criteria.
---

# Checksum: Design

Consume relevant effective values, sources, and binding general/design prose under
the [shared preference contract](../checksum/references/preferences.md#resolve-once-consume-everywhere),
including direct invocation.
`<artifacts dir>` means `effective["general.artifacts-dir"]`.
Require a slug and completed router entry gates. Otherwise run the router first.

## Understand before proposing

- Explore relevant code, patterns, recent commits, and prior `<artifacts dir>/`
  work in this area.
- Bugs require the [diagnosis contract](../checksum-debug/references/diagnosis.md)
  unless causal evidence already confirms the cause. Require observed/expected
  behavior, reproduction or exact blocker, causal evidence, and regression condition.
  Carry these plus confidence and fix boundary into the design without repeating
  investigation. If neither diagnosis nor confirmed evidence exists, return to the
  router for debug. Do not diagnose here.
- Ask consequential questions **one at a time**, immediately. Consequential means
  changing scope, behavior, risk, implementation choices, verification, or external
  effects. Prefer real multiple-choice options. Record answers and sources, then
  revise affected sections. Never defer these questions to a list, plan, or
  implementer. Use judgment only for non-consequential details.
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

- **Observable success criteria:** exact command, behavior, or artifact proving each
  criterion. These feed plan acceptance checks and finish's verification matrix.
- **Edge cases/failure behavior:** enumerate malformed input, empty states,
  concurrency, partial failures, and other applicable cases.
- **Explicit out-of-scope boundaries.**

## Self-review, then the gate

Re-read and correct placeholders, TBDs, vagueness, contradictions, and assumptions
inconsistent with the repository. Ask about ambiguous requirements and record answers.
Propose decomposition if scope exceeds one plan.

Unanswered consequential questions keep status Draft/Blocked and prohibit planning,
even with approval. Record bounded non-material assumptions as decisions with
evidence and impact-if-false, not disguised questions.

Set `**Status:** Draft`, show its path, request review, and **stop and wait**.
Explicit yes: set `**Status:** Approved` and return to the router.
Requested changes: revise and ask again. No planning/implementation before approval
and question completeness.
