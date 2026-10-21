# Subagent-Per-Task Execution

Used when a native dispatch tool is in your tool list and
`effective["execute.delegation"]` is `auto` or `subagent-per-task`.
Unavailable explicit selection: ask to enable dispatch or approve inline.
Never invent tools or silently change modes.

## Per-host dispatch mechanics

Trust actual tools over host assumptions. For Pi extensions/other hosts, use the
tool's documented invocation with the prompt below.

- **Claude Code (Task tool):** dispatch each task as a Task with the prompt below.
- **Codex (`spawn_agent`, requires `features.multi_agent = true`):**
  - Spawn with `fork_turns: "none"` for fresh context, not the default transcript copy.
  - For fix rounds, use `followup_task` with the existing child.
  - Never short-poll `wait_agent`. Do local verification while busy, long bounded
    waits when idle.
  - Set `model` and `reasoning_effort` explicitly on every spawn.

## Dispatch prompt

The primary owns all frontmatter writes. Before dispatch, set `status: claimed`
and `claimed-by` to the primary's durable reference plus ` agent=<child label>`
(e.g. `delta://thread/$DELTA_CURRENT_THREAD_ID` on Delta, router lifecycle format).
Supply complete context to the child:

```
Implement only this approved task. Do not commit, push, edit task/plan files, or
touch files outside its file list.

## Resolved preferences and binding prose
<relevant effective values and sources, including general.artifacts-dir,
execute.testing, execute.delegation, execute.fix-attempt-limit>
<binding general/execute and other applicable phase prose, verbatim>
Consume supplied values. Do not reload preferences or restore defaults.
Report conflicts to the primary. Stop at unconfirmed failures and return raw
evidence. The primary owns debug, attempt accounting, and resumption.

## Global constraints
<plan.md's Global Constraints section, verbatim>

## Testing policy
<the rules for effective["execute.testing"] from testing.md, verbatim, including
all universal rules and any approved reproduction exception>

## Your task
<the task file body, verbatim: files, interfaces, failure behavior, acceptance
checks, steps>

## Report format
Report changed files, each acceptance command with complete actual output,
and deviations with reasons.
```

## Primary-agent verification (non-negotiable)

After each child report:

1. Read the actual diff, not just its report.
2. Rerun acceptance checks yourself. Read complete output.
3. Check files/interfaces against the task/plan. Reject scope creep, placeholders,
   and weakened tests.
4. Only then update checkboxes, Result, and `status: done`.

## Failure handling

- Review problems: dispatch one focused fix child with findings.
- The primary counts consecutive failed confirmed-cause attempts, including fix
  rounds, against `effective["execute.fix-attempt-limit"]` across children.
  At the limit, stop/ask as execute requires. Fresh children never reset budget.
  Inline takeover under explicit `subagent-per-task` requires a mode override.
- Unconfirmed failure: child stops with raw evidence. Primary invokes debug,
  updates diagnosis/task, and applies execute's confidence and plan-validity gates
  before redispatch.
- Plan defect: stop dispatch and return to the router.

## Parallelism

Dispatch concurrently only explicitly independent, claimable tasks (`pending`,
all dependencies done) with non-overlapping file lists. Claim before dispatch.
Verify each result separately before marking it done.
