# Adversarial Review

**Assume the implementation is wrong. Find the defect.** Judge design, plan, and
full tracked/untracked diff, not conversation or implementer explanations.

Review each `deliver: commit`/`pr` task's diff before delivery, then the whole change
including integration after all tasks finish. Re-examine reviewed task diffs only
where later work touched them. Finish checks the review record, not rerunning review.

## Reviewer selection ladder

`effective["execute.reviewer"]` selects the starting rung:

| Value | Start |
|---|---|
| `auto`, `cross-model` | 1. Another model via available/authenticated CLI (`codex exec` or `claude -p`). Pi requires a separately configured CLI. |
| `subagent` | 2. Clean-context child, no conversation memory. Report that this removes context bias, not same-model bias. |
| `self` | 3. Structured self-pass after re-reading design/plan. Label it the weakest rung. |

Take the first available rung at/below selection. Never probe higher rungs.
If unavailable, report why and fall only downward. Review is mandatory.
Record every fallback and actual rung/model.

## Cross-model dispatch

1. Save full diff, including untracked files, to a temporary file. For example,
   concatenate `git diff` and `git diff --no-index /dev/null <new-file>` per new file.
2. Fill the prompt below with readable paths to design, plan, tasks, and diff.
3. Select `codex`/`claude` from `effective["execute.reviewer-model"]`
   (`codex=<name>,claude=<name>`). Explicit model wins. Use strongest CLI tier only
   when its entry is unset. Dispatch **read-only**, with the selected model/CLI's
   highest reasoning effort:
   - Claude Code → `codex exec --sandbox read-only -m <model> -c model_reasoning_effort="xhigh" "<prompt>"`
   - Codex → `claude -p --model <model> "<prompt>"`. Raise exposed thinking budget
     (e.g. `MAX_THINKING_TOKENS`). Permit only reading referenced inputs.
4. Configured model failure, CLI error, or hang: report and fall to rung 2.
   Never silently substitute a stronger model.
5. Verify blockers against code before acting. Reviewer approval never replaces
   Gate 1 evidence. Apply triage below.

## Reviewer dispatch prompt (all rungs)

```
Find wrong, missing, or dishonest work. Judge only documents and diff, not
implementer intent.

## Design
<design.md verbatim, or its path for a cross-model reviewer>

## Plan
<plan.md + task files verbatim (statuses as claimed), or their paths>

## Resolved preferences and binding prose
<relevant effective values and sources: execute.reviewer, execute.reviewer-model,
execute.review-depth, execute.testing, and any other applicable keys>
<binding general/execute and other applicable review prose, verbatim>
Consume supplied values. Do not reload preferences or restore defaults.
<actual rung/model and fallback reasons>

## Diff
<full diff including untracked files, or the diff file's path>

## Selected checklist
<paste the full standard checklist below; when effective["execute.review-depth"]
is deep, also paste the deep-mode checks>

Work the selected checklist. Report:
- BLOCKER: wrong behavior, unmet design scenario, dishonest test/evidence
- SHOULD-FIX: real problems, deferrable only with explicit user approval
- NIT: style and polish
Cite file:line per finding. For empty categories, state what you checked.
```

## Checklist (both dispatch and inline review)

`effective["execute.review-depth"]`: `standard` runs Conformance, Scope, Honesty,
and Hygiene. `deep` adds Deep mode. Supply the **actual selected checklist** in every
prompt, not just its name or this document's path.

**Conformance**
1. Locate implementation of every design success scenario (by SC ID) and confirm
   the plan's Criterion Map check actually exercises that scenario, not a proxy.
2. Locate handling of every edge case. Missing handling is a blocker.
3. Match interfaces to the plan's later tasks/callers.
4. Check global constraints across the full diff.
5. Check the design's `External Contracts` are honored exactly and nothing under
   `Scope: Out` was built. Behavior the design does not describe, even if better,
   is a blocker: it returns to design for re-approval, not to the reviewer's
   judgment.

**Scope**
6. Reject unrequested features, speculative abstractions, and unrelated refactors.
7. Exclude unrelated/pre-existing user changes.

**Honesty**
8. Tests assert real behavior, not expectations from running code under test or mock outcomes.
   No weakened/deleted assertions relative to plan checks.
9. Checked boxes correspond to existing, passing checks.

**Hygiene**
10. No placeholders, TODOs, commented-out code, or debug output.
11. No secrets, credentials, or local paths.
12. Handle errors per design, never swallow them.

**Deep mode:** map every design edge case to a named test. Read each new test line
by line: "what production bug would this fail to catch?"

## Triage

Incorporate feedback **before** the user gate:

- **Blockers/should-fixes:** fix now, returning substantive fixes to execute and
  rerunning affected verification. For disputed findings, verify against code and
  present evidence at the gate. Never silently discard them.
- **Nits:** fix trivial in-scope items, otherwise list at the gate.
- Record findings **plus resolutions**, not a to-do list, in task Result or
  `plan.md` `## Review` for change-wide review. Include requested/actual rung/model,
  fallback reasons, selected depth, findings, and resulting changes.
