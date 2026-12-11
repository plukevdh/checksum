---
name: checksum-plan
description: Write or revise a checksum implementation plan from an approved design. Use when the checksum router selects the plan phase - the design is Approved and no current plan exists.
---

# Checksum: Plan

Make tasks executable with **zero conversation context**. Put all required context
in the plan/linked design. Full weight uses files, light uses chat.
Both follow this skill's shaping/acceptance rules.

Consume relevant effective values, sources, and binding general/plan prose under
the [shared preference contract](../checksum/references/preferences.md#resolve-once-consume-everywhere),
including direct invocation.
`<artifacts dir>` means `effective["general.artifacts-dir"]`.
Require a slug and Approved design from the router. Missing/stale state returns there.

Read the complete design before drafting. Status alone does not prove question
completeness. Resolve any question/uncertain assumption affecting scope, behavior,
risk, implementation choices, verification, or external effects with the user, one
at a time. Record answers in a revised design and obtain renewed approval.
Never transfer these decisions to plan steps or implementers.

## Shape the work

Read affected code before defining:

- Files to create/modify and each file's responsibility.
- Exact interface names, signatures, and types consumed between tasks.
- Independently verifiable task boundaries. Include setup with its consumer.
  Split only where a reviewer could accept one task and reject its neighbor.
- Order that keeps the system working/testable, not integration only at the end.

Use the smallest design-satisfying solution. No unrequested abstractions, future
scaffolding, or unrelated refactors.

## Acceptance checks are the heart of each task

Write every task's checks **before implementation**, deriving them from design success
criteria and edge cases. Each check needs an exact command and expected result.
Never derive expectations by running the implementation. Cover failures, not just
the happy path. For config/docs/generated files, select the narrowest direct validator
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
| `pr` | Stacked branch/PR per task, each push requiring a per-delivery user go. Only independently reviewable tasks qualify. State this at plan approval or in the auto-approval summary. |

Pin contracts, not implementation bodies: names, signatures, types, responsibilities,
failure behavior, and commands/expected output. Code blocks are only for exact
contracts (assertions, schemas, config, public signatures). Describe other work by
outcome/constraint. No TBDs, "add error handling", "similar to Task 2", missing names,
or checks without commands/results.

Copy design global constraints **verbatim**. Every task inherits them.
Include a **Completion Condition** that a goal evaluator can judge from terminal
output alone.

## Self-review, then the gate

Check against the design and correct:

1. Unmapped requirements/edge cases. List gaps.
2. Placeholders.
3. Inconsistent interface names/signatures between tasks.
4. Commands that cannot prove expected results.
5. Dependency cycles, missing targets, fabricated serialization, or `pr` tasks that
   cannot be reviewed independently.

Then apply `effective["plan.approval"]`:

- `required`: set `**Status:** Draft`, show the path, request review, and
  **stop**. Only an explicit yes permits `**Status:** Approved` and return to the router.
- `auto` (default): set `**Status:** Approved`, recording
  `**Approved by:** plan.approval: auto (<preference source>)`. Show the path and a short task summary, then return to the
  router; the user can still interrupt or ask for revisions. The summary states each
  task's `deliver` value; `commit`/`pr` tasks proceed under the approved design, and
  their per-delivery gates still apply. Fall back to `required` if self-review
  leaves any gap unresolved, the plan carries active containment, residual risk, or
  a reproduction exception, or the plan departs from the approved design in any
  way. Name the reason when falling back.
Never commit design/plan artifacts without explicit user request (router lifecycle).

## Chat plans (light weight)

For router-classified light work, use a proportionate chat task list: files,
relevant interfaces, acceptance checks derived before implementation from
design/root cause, and completion condition. One explicit yes approves it.
Light work keeps this single stop at every `plan.approval` value: the chat plan
is presented together with the design, so that yes is the design gate.
Execute tracks tasks in the host tracker when available. If scope grows, report
it and obtain approval before upgrading to full with artifacts.
