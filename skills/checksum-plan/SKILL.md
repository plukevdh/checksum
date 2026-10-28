---
name: checksum-plan
description: Write or revise a checksum implementation plan from an approved design. Use when the checksum router selects the plan phase - the design is Approved and no current plan exists.
---

# Checksum: Plan

The plan is written **for the implementer, executor, and verifier**: it holds the
code-level context, the implementation decisions, and the exact checks that prove
the design's criteria. Make tasks executable with **zero conversation context**.
Put all required context in the plan/linked design. Full weight uses files, light
uses chat. Both follow this skill's shaping/acceptance rules.

Consume relevant effective values, sources, and binding general/plan prose under
the [shared preference contract](../checksum/references/preferences.md#resolve-once-consume-everywhere),
including direct invocation.
`<artifacts dir>` means `effective["general.artifacts-dir"]`.
Require a slug and Approved design from the router. Missing/stale state returns there.

Read the complete design before drafting. Status alone does not prove question
completeness. Resolve any question/uncertain assumption affecting scope, observable
behavior, risk, how done is judged, or external effects with the user, one at a
time. Record those answers in a revised design and obtain renewed approval.
Questions that only affect implementation choices are yours to settle, consulting
the user when the choice is consequential to them; record them in the plan's
`Decisions`, never in the design and never deferred to plan steps or implementers.

## Shape the work

The design is behavior-level by rule; this phase supplies the code-level detail.
Read affected code and write `Implementation Context` first: modules, files,
existing interfaces with exact names, conventions, and entry points. If the design
phase already drafted this section, reverify it against the current code rather
than trusting it. Then settle the design's `Deferred to the plan` items in
`Decisions`. Then define:

- Files to create/modify and each file's responsibility.
- Exact interface names, signatures, and types consumed between tasks.
- Independently verifiable task boundaries. Include setup with its consumer.
  Split only where a reviewer could accept one task and reject its neighbor.
- Order that keeps the system working/testable, not integration only at the end.

Use the smallest design-satisfying solution. No unrequested abstractions, future
scaffolding, or unrelated refactors.

## Acceptance checks are the heart of each task

Write every task's checks **before implementation**, deriving them from the design's
success scenarios and edge cases. The design states scenarios in product terms;
this phase decides how each is exercised (test level, command, setup) and what
result counts. Each check cites the scenario it proves and gives an exact command
and expected result. Fill the plan's `Criterion Map` so every scenario, including
failure-side ones, has at least one proving check; a scenario with none is a gap,
not an omission. Never derive
expectations by running the implementation. Cover failures, not just the happy path. For config/docs/generated files, select the narrowest direct validator
and explain why a unit test does not apply.

For defects, copy the [diagnosis contract](../checksum-debug/references/diagnosis.md)
and exact regression condition into the task's `## Diagnosis`. Light plans include
the complete block and require execute to restate it before editing.

Carry applicable operational records into both task files and light plans:

| Situation | Required record/checks |
|---|---|
| Active containment | `## Containment`: risk, rollback, monitoring, owner, removal condition, durable follow-up. Checks prove restoration and executable rollback. |
| Probable/unknown correction | Diagnosis's complete `### Residual risk`, including durable follow-up |
| Blocked reproduction | Diagnosis's complete `### Reproduction exception` |

Follow-ups must be external issues/tickets or committed project tracker entries
**outside this plan's completion set**, with the
[lifecycle's required resume state](../checksum/references/lifecycle.md#durable-operational-follow-up).
A bare link is incomplete. Active containment must not deadlock finalize.

## Write the plan

Under `<artifacts dir>/YYYY-MM-DD-<slug>/`, write:

- `plan.md`: status, goal, global constraints, completion condition, task index.
  When the design has a `Delivery Shape`, this plan covers **one repository**: the
  one this checkout is. It takes its scope from that repository's row, treats the
  design's external contracts as fixed interfaces to the other repositories, and
  is approved on its own. Plans for the other repositories are written in those
  repositories under the
  [same slug](../checksum/references/lifecycle.md#artifact-layout). Cross-repository
  scenarios enter this plan's Criterion Map only where this repository's part can
  be proven in isolation (contract tests, recorded fixtures); the rest is proven
  at the design's named integration point.
  First read `effective["plan.template"]`. The contract resolves the
  [built-in default](references/plan-template.md) from the skills-library root and
  user paths from the repository root. Unreadable override: stop and ask for a
  corrected path or explicit built-in permission. No silent fallback or waived rules.
- `tasks/NN-<task-slug>.md`: one file per task using
  [references/task-template.md](references/task-template.md).

Use lifecycle frontmatter: `status: pending`, `depends` with only real ordering
constraints (consumed interface, shared edit), and `deliver`:

| `deliver` | Boundary, not authorization or preference override |
|---|---|
| `plan` (default) | Together at finish |
| `commit` | Task-scoped commit after task-finalize local-review approval |
| `pr` | Stacked branch/PR per task, each push requiring a per-delivery user go. Only independently reviewable tasks qualify. State this at plan approval. |

Pin contracts, not implementation bodies: names, signatures, types, responsibilities,
failure behavior, and commands/expected output. Code blocks are only for exact
contracts (assertions, schemas, config, public signatures). Describe other work by
outcome/constraint. No TBDs, "add error handling", "similar to Task 2", missing names,
or checks without commands/results.

Copy the design's `Constraints` **verbatim** as Global Constraints. Every task inherits them.
Include a **Completion Condition** that a goal evaluator can judge from terminal
output alone.

## Self-review, then the gate

Check against the design and correct:

1. Unmapped scenarios or edge cases (Criterion Map has a row for every one). List gaps.
2. Placeholders.
3. Behavior or scope decided here rather than in the design: return it to design.
4. Inconsistent interface names/signatures between tasks.
5. Commands that cannot prove expected results.
6. Dependency cycles, missing targets, fabricated serialization, or `pr` tasks that
   cannot be reviewed independently.

Set `**Status:** Draft`, show the path, request review, and **stop**.
Only an explicit yes permits `**Status:** Approved` and return to the router.
Never commit design/plan artifacts without explicit user request (router lifecycle).

## Chat plans (light weight)

For router-classified light work, use a proportionate chat task list: files and
relevant existing interfaces (the implementation context), decisions, acceptance
checks derived before implementation from the chat design's criteria or root cause,
and completion condition. One explicit yes approves it.
Execute tracks tasks in the host tracker when available. If scope grows, report
it and obtain approval before upgrading to full with artifacts.
