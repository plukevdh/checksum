---
name: checksum-execute
description: Execute an approved checksum plan task by task with spec-anchored checks and fresh evidence. Use when the checksum router selects the execute phase - an Approved or Active plan has unchecked tasks or failing checks.
---

# Checksum: Execute

Implement the approved plan faithfully. Stop and route back rather than improvise.

Consume relevant effective values, sources, and binding general/execute prose under
the [shared preference contract](../checksum/references/preferences.md#resolve-once-consume-everywhere),
including direct invocation.
`<artifacts dir>` means `effective["general.artifacts-dir"]`.

Require the router-approved file plan (full) or chat plan (light).
Read the **entire plan and design** before editing. Staleness, inconsistency, or a
blocking gap returns to the router. Preferences bypass no entry/approval gate.

Before editing, note pre-existing uncommitted changes and never mix them into work.
Set the plan `**Status:** Active`. Full-weight task frontmatter in `tasks/NN-*.md`
is authoritative (router lifecycle), mirrored into the host tracker when available.
Light status uses that tracker or approved chat state. First restate its task, checks, and complete
applicable `## Diagnosis`, `## Containment`, and residual-risk blocks from chat.

Load references only when their branch applies: testing for implementation,
delegation for dispatch, goals when eligible/supported, review at delivery boundaries.

## Choose the delegation mode

Branch on `effective["execute.delegation"]` using the **current native tool list**,
not the host name:

| Value | Action |
|---|---|
| `auto` | Dispatch available: fresh subagent per task. Otherwise inline, sequentially. |
| `inline` | Inline even when dispatch exists |
| `subagent-per-task` | Native dispatch required. If unavailable, stop and ask to enable it or explicitly approve inline. |

Never fake dispatch or silently change modes. For dispatch, load
[references/delegation.md](references/delegation.md). Supply complete task context.
Primary reads every diff and reruns checks. Parallelize only explicitly independent tasks.

In either mode, branch on `effective["execute.goals"]`: `never` neither offers nor
sets goals. For `offer`/`auto`, check capability, then load
[references/goals.md](references/goals.md) only if supported. `offer` proposes once
for 3+ tasks or many turns. `auto` sets and announces when allowed. If unsupported,
report it and continue without changing delegation or host configuration.

## The task loop

A task is claimable when `status: pending` and all `depends` are `done`.
Prefer numeric order:

1. Set `status: claimed` and `claimed-by` before edits. Re-verify partial work before
   reclaiming a stale session's task.
2. Load [references/testing.md](references/testing.md). Apply the selected
   `effective["execute.testing"]` branch and **all universal rules**.
3. Implement the smallest task-scoped change, following its steps.
4. Run acceptance and affected neighboring tests. Read complete output.
5. **Refactor checkpoint:** align task-scoped naming, duplication, and placement with
   design while green. This never replaces strict-tdd cycles.
6. Only after observing passing checks **this session**, check boxes, record actual
   output in Result, and set `status: done`.
7. For `deliver: commit`/`pr`, incorporate a task-scoped adversarial review, then
   invoke `checksum-finish` **task finalize**: completeness scan, fresh scoped
   verification, and delivery behind the user's local-review go, including commits,
   pushes, and PRs. Pass relevant effective finish/general values with sources and
   binding prose. Finish applies `effective["finish.cleanup"]`,
   `effective["finish.worktrees"]`, and `effective["finish.artifacts"]`.
   `deliver` selects a unit, never configuration or authorization.
   Stack each `pr` branch from its predecessor, using separate worktrees for
   parallel agents. Follow the [worktree order](../checksum/references/lifecycle.md#worktrees):
   existing isolation → harness-native → Git fallback under `<worktrees dir>`.
   Record the path and branch in task `worktree` metadata.

If blocked, set `status: blocked` and record the reason in Result.

## When checks fail

Unconfirmed cause: stop editing and invoke `checksum-debug` with relevant effective
general/debug values, sources, and binding prose. Debug owns
`effective["debug.hypothesis-limit"]`. Carry its
[diagnosis contract](../checksum-debug/references/diagnosis.md) into the affected task.
Children stop and report raw evidence instead of speculative fixes. The primary
owns diagnosis/task updates and escalation.

The approved plan must describe the correction. Resume only with confirmed cause,
or `effective["debug.uncertain-fix"]` of `allow-with-approval` plus explicit user
approval and complete `### Residual risk`. `require-cause` blocks uncertain fixes.
Changed boundaries/containment require router design/plan approval.

If the error itself confirms cause (e.g. a compiler identifies an invalid symbol),
record observed/expected behavior, causal evidence, and regression condition in the
task/approved chat plan. Continue only within its approved correction, without new
containment/boundary changes. Do not invoke debug just for formality.

All permanent fixes retain testing.md's observed-red or explicitly accepted
blocked-reproduction exception. Never weaken/delete assertions or special-case a
check for green. A wrong check is a plan defect: report and return to the router.

The primary counts consecutive failed confirmed-cause implementation attempts,
including child/fix rounds, against positive integer
`effective["execute.fix-attempt-limit"]`. New children do not reset it.
At the limit, stop, show evidence, and ask: revise boundary/plan, reopen diagnosis,
or pause? Repetition signals escalation, not architectural proof.

## Review before handoff

Review each `commit`/`pr` task before delivery, then the **whole change including
integration** after all tasks are done.
Load [references/adversarial-review.md](references/adversarial-review.md) at that
boundary. Apply `effective["execute.reviewer"]`, `effective["execute.reviewer-model"]`,
and `effective["execute.review-depth"]`. Fix/re-verify blockers and should-fixes now.
Record findings **plus resolutions** in task Result or plan `## Review` for the
change-wide review. Finish requires that record.

## Stop and ask

Ask the user about missing dependencies/credentials, unclear instructions, scope
beyond design, destructive actions, or external effects (push/publish/side-effecting
third-party calls). Do not guess.

## Transition

After all tasks are done with observed passing checks and recorded/incorporated
change-wide review, report plan path, task results, and review record to the router
for `checksum-finish`. Execute never commits/pushes/publishes. Finish owns delivery
behind local-review approval and resolved cleanup policies.

After the last stacked task finalize, **continue change-wide review and plan finalize
in the same run**, pausing for finish's user gate.
