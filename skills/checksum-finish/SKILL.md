---
name: checksum-finish
description: Finalize tasks/plans, publish checksum PRs, or resume cleanup. Requires completeness, fresh verification, approval, and durable records.
---

# Checksum: Finish

- **Task finalize:** one completed stacked `deliver: commit | pr` unit.
- **Plan finalize:** the integrated change after every task is `done`.

Consume relevant resolved `effective` values, sources, and prose under the
[shared preferences contract](../checksum/references/preferences.md#resolve-once-consume-everywhere).
Resolve there if absent. `<artifacts dir>` means the resolved location.
Apply [artifact path safety](../checksum/references/preferences.md#artifact-path-safety)
before classifying, excluding, staging, or deleting artifacts.
Light: approved chat plan and existing resources only.

For defects, containment, unconfirmed-cause corrections, or reproduction exceptions,
**read [risk records](references/risk-records.md)** and apply throughout these gates.

## Publication includes finalize

Publication enters finish, including closeout in the same run.
Default `on-publish` cleanup **does not wait for merge**.

Stacked tasks retain shared design/plan/task files until plan completion.
After final task delivery, return to execute for missing change-wide adversarial
review and fixes, then plan finalize **in the same run**.

Later feedback normally uses an ordinary checkout of the retained branch and
shipped record. Isolation is optional. Changes require verification/review/approval.
New scope follows router gates.

## Cleanup policy (both scopes)

Cleanup requires exact-scope approval, successful delivery, and a durable condensed
record. Any delivery/record failure blocks cleanup.

`effective["finish.cleanup"]` selects **when** cleanup is due:

| Value | Trigger |
|---|---|
| `on-publish` (default) | Entire approved sequence and durable record succeeded. A commit is insufficient if push/PR remains planned. Clean during publication, not after merge. |
| `on-merge` | Task PR confirmed merged. Plan: every ledger PR confirmed merged. Commit-only delivery needs an explicit manual cleanup request. |
| `manual` | Explicit request for identified paths. This also releases an `on-merge` deferral. |

Never infer merge from a closed PR, missing branch, or inaccessible service.
There is no background watcher.

When due, apply the independent resource settings:

- `effective["finish.artifacts"] = keep`: retain. With `clean`, delete only this
  completed plan's directory after its scan passed and condensed plan record shipped.
  Never delete the root or another change. Task scope retains shared artifacts.
  Revalidate artifact path safety immediately before deletion. Changed preferences
  never retarget deferred records. Unexpected contents/uncertain ownership block deletion.
- `effective["finish.worktrees"] = keep`: retain worktrees. With `clean`, remove
  only eligible Git-fallback worktrees checksum created; locate them via task
  `worktree` metadata and confirm ownership. Preserve needed or retained artifacts
  outside the target first. Keep branches and PRs. Run `git worktree remove` from
  outside a Git-managed target, never a directory delete. Never force-remove
  dirty/untracked worktrees. Never remove user-owned or harness-managed isolation.
  Report blocking files/required host action and ask.

A generic request never overrides `keep`: ask explicitly. Timing never overrides safety.

Report cleaned/retained paths, reasons, blockers, and next actions. Record deferred
mode, original canonical root/change and worktree paths, hashes/PR URLs, and next
trigger in Result/closeout (light: tracker/handoff). `Complete` may have cleanup
pending. Never report deferred/blocked cleanup as completed.

**Cleanup-only:** use recorded delivery and current resolved preferences. Confirm
delivery, record, and trigger. Obtain approval for exact retained paths and recheck
safety. No rebuild, republish, new slug, or manufactured commit.

## Step 0: Completeness scan — loud by design

Lead task/plan finalize with everything **not done**, prominently.
Cleanup-only uses the policy above.

```
⛔ INCOMPLETE — cannot finalize <task | plan>
- tasks/03-parser.md: steps unchecked → execute: resume 03-parser
- plan.md: change-wide review missing → execute: review before handoff
```

Name artifact, gap, and exact resume action. Any gap stops finalize: route back
or ask. Never bury incompleteness or call it "mostly done".

- **Task:** all steps checked, acceptance checks observed passing, Result filled,
  dependencies done, and resolved task review present.
- **Plan:** every task `done`; inspect its checked steps, passing acceptance
  evidence, and populated Result. Every design scenario evidenced, change-wide
  review resolved, every delivery-flagged task shipped with hash/PR URL in Result.
  List pending/claimed/blocked tasks. Explicitly changed `deliver: plan` joins plan
  delivery. Isolated undelivered tasks block finalize.
- **Both:** risk-record evidence, fields, acceptance, and follow-ups complete/current.

## Task finalize

1. Task-scope Step 0.
2. Run fresh acceptance checks and affected neighboring tests under
   [verification rules](references/verification.md). Failures return to execute.
3. Apply Gates 2–4 at task scope: task review, local approval, delivery preferences.
   `deliver: commit | pr` is a boundary, **not authorization**.
4. Put the condensed task record in the commit body or PR description: outcome,
   interfaces, failure behavior, checks/results, review summary, and applicable
   risk records. For `pr`, push the stacked branch and open against the previous
   task branch (base branch first).
5. Record hashes/PR URLs in Result. Apply task cleanup policy, then return to execute.

No approval: offer pause/revision. Change to `deliver: plan` only explicitly, with
changes already in the integration tree. Otherwise preserve worktree/pending
delivery, report path/branch/status, and pause. Record choice in Result.
Scope/dependency/behavior changes return plan to Draft for approval.

## Plan finalize

### Gate 1: Fresh verification of the integrated result

Run every **Full Verification** command after the final code change on the integrated
tree: stack tip/integration branch, never mid-stack. Read complete output/exit status
under [verification rules](references/verification.md).
Matrix: every design scenario → implementation → fresh command/result, commands
taken from the plan's Criterion Map. Under a `Delivery Shape`, this plan's matrix
covers its repository's rows; a cross-repository scenario is listed as
"proven at <integration point>" with this repository's contract evidence, not
claimed. The last repository's finalize runs the cross-repository scenarios
against the integrated whole.
Apply risk-record verification. Required failures keep the plan Active: report and
return to execute, not user review.

## Gate 2: Review completeness

Adversarial reviews belong to [execute](../checksum-execute/references/adversarial-review.md).
Confirm task review in Result or change-wide review in plan `## Review`: reviewer
rung/model, every blocker/should-fix resolved or rejected with evidence for Gate 3.
Only reviewed fixes may change code afterward. Missing/incomplete/stale records
return to execute. Never substitute finish review or task reviews for change-wide review.

## Gate 3: The user's local review — hard stop

Present this scoped package. **Wait for explicit local-review approval**:

- Outcome/rationale, evidence matrix, findings with resolutions/evidence-backed
  rejections, and risk records/acceptance for confirmation.
- `git status`, `git diff --stat`, and untracked files. Note excluded artifacts
  separately. Offer a file walkthrough.
- Ledger: shipped hashes/PR URLs versus proposed delivery, including PR record
  updates or an empty final-record commit.
- Effective cleanup values/sources, exact clean/retain paths, reasons, and triggers.
  Include cleanup scope in approval.

**No commit, push, PR, merge, or cleanup before the go.** Silence, task delivery
flags, and preferences do not authorize actions.

## Gate 4 (post-approval): Deliver and distill

**Both scopes** consume `effective["finish.commit"]`, `effective["finish.push"]`,
and `effective["finish.pr"]`. `ask` needs a decision. `never` needs explicit override.
Honor instruction conditions. Flags/generic approval cannot override restrictions:
ask for override or changed boundary. Direct Git instructions take precedence,
never removing review gates.

**Distill before delivery/deletion.** The condensed plan record contains goal,
chosen approach/rationale, notable rejected alternatives, task outline with delivery
hashes/URLs, integrated verification, change-wide review, and applicable risk records.
Ship in the PR description (repository conventions/template) or commit-only body.
Task scope uses its record above.

If already published with a PR, update its description, not another commit/PR.
If all task commits shipped without a PR, offer an **empty record-only commit**
carrying the final plan record. Name it at Gate 3 for explicit approval under
`finish.commit`. Earlier approvals are insufficient. **Never amend/rewrite task
history.** If declined, retain artifacts and report no durable plan record shipped.
Cleanup-only never needs this commit after the record shipped.

- Review staged content. Stage explicit paths, not `git add -A`. Exclude unrelated
  changes and artifacts (artifacts require explicit request). Follow repository
  commit conventions or conventional commits as fallback.
- Commit before push. A failed commit forbids push. Never force-push.
- Confirm the PR/commit contains its condensed record. Report URLs/hashes.
  Any delivery/record failure retains work/artifacts: report the exact retry step.
- Discard work only on an explicit typed request after confirming exact deletions.

## Gate 5: Close out and apply configured cleanup

After verification and successful approved delivery, continue **in the same run**.
Set plan `**Status:** Complete` (light: close tracker). Apply plan cleanup policy.
Report deliveries, evidence, cleanup values, paths, triggers, and blockers.
"Keep as-is" without a durable record retains artifacts. Explain why.
Delivery failure preserves verified evidence: report both states honestly.
