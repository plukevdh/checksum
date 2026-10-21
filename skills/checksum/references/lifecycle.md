# Lifecycle and Phase Selection

## Artifact layout

Full-weight work uses one directory:

```
<artifacts dir>/YYYY-MM-DD-<slug>/
  diagnosis.md           optional, only when the user asks to retain one
  design.md              Status: Draft | Approved
  plan.md                Status: Draft | Approved | Active | Complete
  tasks/NN-<task-slug>.md  one file per task, tracked via frontmatter
```

`<artifacts dir>` is `effective["general.artifacts-dir"]`, resolved by the
[preferences contract](preferences.md#resolve-once-consume-everywhere).

Light work uses the approved chat design/plan, plus a host task tracker when available.
An explicitly requested diagnosis uses this layout at any weight and seeds later
full work. Before editing light work, restate its task, acceptance checks, and
diagnosis/operational-risk block; finish carries that explicit handoff forward.

Slugs are short kebab-case. The date is when design started; it never changes.
Tasks use independent files for claiming, dependencies, and granular delivery:

```yaml
---
status: pending          # pending | claimed | done | blocked
claimed-by:              # link/id of the claiming session, set on claim (see below)
depends: []              # task ids (filename stems) that must be done first
deliver: plan            # plan | commit | pr
---
```

Use a navigable session link for `claimed-by`; otherwise the most durable available
identifier. Append the child label for delegated tasks.

| Host | Value |
|---|---|
| Delta | `delta://thread/$DELTA_CURRENT_THREAD_ID` (env var; renders as a thread link) |
| Claude Code / Codex | a session deep link if the harness offers one; else the session id; else `<host> <date>` |
| Dispatched subagent | the primary session's reference plus ` agent=<child label>` |

| Task status | Meaning | Who sets it |
|---|---|---|
| pending | Not yet picked up | plan phase |
| claimed | An agent is working it; `claimed-by` says who | the claiming agent, before its first edit |
| done | Acceptance checks observed passing | the verifying agent only |
| blocked | Cannot proceed; reason recorded in the file | whoever hit the wall |

Claim only `pending` tasks whose dependencies are `done`. Set `claimed` and
`claimed-by` before editing; mark `done` only after observed passing checks.
Record a reason for `blocked`. Reclaim a stale session's task only after verifying
partial work. Filename order is a suggestion; `depends` gates execution.

`deliver: plan` joins plan delivery; `commit`/`pr` requests task-scoped finalize.
Flags neither authorize delivery nor override preferences. Finish requires local
review approval. On refusal, preserve pending delivery, or record an explicit
change to `plan` only if changes already live in the integration tree. Isolated
changes must first move there; otherwise preserve/report path, branch, and status,
then pause.

## Durable operational follow-up

Containment and unconfirmed-cause corrections require a resolvable follow-up
outside this plan's completion set: external ticket/issue or stable heading in a
committed tracking file, never checksum artifacts. Creation follows normal
external-effect/code-review gates. The entry itself must carry current evidence,
confidence, next investigation signal, risk, owner, and removal/completion condition.

## Artifacts stay out of changesets

Validate [artifact paths](preferences.md#artifact-path-safety) before creation or
exclusion. Never stage/commit artifacts without an explicit request in this session.
Offer `.gitignore` exclusion once when creating the first artifact; if declined,
stage by explicit pathspec, never a sweeping `git add -A`. Note artifacts but
exclude them from the review diff. "Commit the plan too" applies only to that
changeset, not future work.

## Status semantics

| Status | Meaning | Who sets it |
|---|---|---|
| Draft | Written, not yet approved by the user | design/plan phase |
| Approved | User said yes to this exact content (including task delivery flags) | design/plan phase, only after an explicit yes |
| Active | Execution has started against this plan | execute phase, before the first edit |
| Complete | All tasks done and verified fresh at plan finalize | finish phase, only after verification passes |

Complete closes execution, not pending local cleanup. Finish ships the condensed
record, then applies its [cleanup policy](../../checksum-finish/SKILL.md#cleanup-policy-both-scopes);
do not independently infer timing from plan status. Stacked task publication never
deletes unfinished shared plans. Never mark Approved for the user; conditional
approval requires the change and a new approval.

## Staleness

Compare goal, constraints, and approach with the request and current repository.
Stale design returns to design; stale plan under a current design returns to plan.
Record what changed and why. Revised approved artifacts become Draft and need
approval again.

## Resuming

Resolve current preferences. Cleanup-only work uses the recorded ledger/paths and
finish's policy, including scope approval and fresh safety checks, not new
design/execute work. Existing PR feedback uses the durable record and ordinary
branch checkout by default; cleared plans are not required.

For implementation, read the matching unfinished design/plan/tasks and reverify
the most recently `done` task before routing. Checkboxes are claims, not evidence.

## Interrupted or abandoned work

Leave abandoned artifacts in their honest state. Outside approved closeout or
deferred cleanup, never delete artifact directories without being asked.
