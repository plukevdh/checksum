---
name: checksum
description: Start or resume checksum for features, bug diagnosis and fixes, refactors, or unexpected failures. Routes unexplained failures through evidence-driven debugging, then the user-chosen light or full design → plan → execute → finish flow. Do not use for read-only questions, trivial edits, or when dispatched as a subagent with a narrow task.
---

# Checksum: Workflow Router

Route **design → plan → execute → finish**; use **debug** for unknown causes.
User instructions beat preferences, which beat defaults. Require design approval
before implementation, fresh evidence before completion, and local-review approval
before delivery or cleanup. These gates apply at every weight.

## Step 1: Load preferences

Read the [preferences contract](references/preferences.md#resolve-once-consume-everywhere)
and resolve optional user/project files once. Never create a missing preferences
file. Pass relevant `effective` values, sources, and binding prose to each phase.

For implicit activation, `effective["general.activation"] = manual` means neither
offer nor start; `suggest` means offer once and respect the answer. Explicit
invocations run either way. `<artifacts dir>` is `effective["general.artifacts-dir"]`.

Cleanup-only requests enter finish's
[cleanup policy](../checksum-finish/SKILL.md#cleanup-policy-both-scopes) with the
delivery ledger and retained paths, even for a Complete plan. Resolve current
preferences and obtain scope approval; do not restart implementation. Changed code
uses the normal flow.

A request to rewrite, regenerate, or re-template an existing design or plan under
the current checksum rules goes to `checksum-rewrite`, not to the design or plan
phase. It changes form, never decisions, and returns a Draft for comparison.

## Step 2: Diagnose before classifying a fix

For defects, failed checks, regressions, or unexpected behavior:

- Cause unexplained and not yet investigated → `checksum-debug`.
- Confirmed cause → carry causal evidence, reproduction or exact blocker, and
  regression condition forward. Do not run debug merely to format them.
- Probable/unknown after investigation → show evidence/confidence and ask:
  investigate further, proceed provisionally, or stop.
  `effective["debug.uncertain-fix"] = require-cause` forbids proceeding.
  Provisional fixes require accepted residual risk, rollback, falsifying/monitoring
  signal, owner, and durable follow-up outside this plan's completion set.

Use debug's [confidence definitions](../checksum-debug/references/diagnosis.md)
when assessing evidence. Never promote inference to confirmation or automatically
repeat debug. Debug neither selects weight nor implements production fixes or
containment; those require the build/review gates.

## Step 3: Classify the weight

State the classification; the user can override it:

| Weight | Use and required approval |
|---|---|
| Spike | Feasibility answer, not kept code. Propose question/probe, get approval, investigate, recommend. Label built code throwaway; no artifacts. |
| Light | Bounded change to an existing flow. Present design (goal, approach, observable criteria; diagnosis and regression for defects) and chat plan (files, interfaces, tasks, acceptance checks). Stop for approval, then execute/finish normally without artifact files. |
| Full | New capabilities/components/interfaces, persistence, security, concurrency, or external effects. All phases with written artifacts and normal approval gates. |

Use plan's shaping rules for chat plans too. When uncertain, recommend a weight
with its tradeoff and ask. Growing complexity requires a pause and user decision;
never silently change weight in either direction.

## Step 4: Select the phase (full weight)

**Existing PR feedback precedes missing-artifact selection.** Read the durable PR
record and classify the revision, not the completed change. Bounded feedback may
use an approved light chat plan; new/full scope follows normal gates. Do not
recreate cleared artifacts or silently downgrade scope. Prefer an ordinary PR
branch checkout; isolation is optional for safety/concurrency.

Full artifacts use `<artifacts dir>/YYYY-MM-DD-<slug>/`: `design.md`, `plan.md`,
and `tasks/NN-<task-slug>.md`. An explicitly retained `diagnosis.md` uses the same
layout at any weight. Use the named slug or match existing work. Select first:

| Condition | Phase |
|---|---|
| Design absent, incomplete, stale, or question-incomplete | design (a Draft plan may exist; it stays Draft) |
| Design question-complete and Approved; current plan absent or Draft | plan |
| Approved/Active plan has unfinished tasks or failing checks | execute |
| All tasks done and verified; plan Active | finish |

Complete plans stay closed; new scope gets a new slug. For artifacts, task
coordination, or resumption, read [lifecycle](references/lifecycle.md).
Never stage/commit artifacts unless explicitly requested in this session.

## Step 5: Hand off

Invoke `checksum-<phase>` and follow it. Read only references needed by the current
phase/condition; do not preload the library or README.

After debug, apply Step 2 unless diagnosis-only or paused/stopped. From active
execute, keep the approved weight only if the correction remains in-plan with no
new containment. Changed fix boundaries return to plan; changed behavior/scope
returns to design, both for approval. This applies to chat plans too.

After a full phase, select again at Step 4; light work follows its approved chat
state. Continue through finish unless the user requested design-only or plan-only.

## Gates and interrupts

- Ask on ambiguity, growing scope, destructive actions, or external effects.
- Unanswered design questions block planning regardless of status.
- Stale artifacts return to their owning phase; do not patch around them.
- Unknown failures return to debug, not speculative implementation.
