# Using Goals Features

Use the plan's **Completion Condition** when a supported host can continue toward
a goal without per-turn prompts.

| Host | Feature | Notes |
|---|---|---|
| Claude Code | `/goal <condition>` | A small evaluator model checks the condition after each turn, judging **only from the transcript**. Cleared on success, judged-impossible, or user-facing error. |
| Codex | `/goal <condition>` (`features.goals = true` in `config.toml`, or `codex features enable goals`) | Supports `/goal pause`, `resume`, `clear`. Suited to multi-hour autonomous runs. |
| Pi | No native goals feature is assumed | Keep the selected delegation mode; surface checkpoint evidence without inventing `/goal` support. |

## When to engage

Check actual supported capability and a way to set goals. If absent, report it and
continue in the selected delegation mode without offering/invoking a goal.
Never enable features or change host configuration for the user.

Branch on `effective["execute.goals"]` in **either delegation mode**:

| Value | Action after plan approval, at execution start |
|---|---|
| `offer` | For 3+ tasks or many turns, present goal text once. User sets or declines. |
| `auto` | Set when allowed, then announce. No long-plan threshold. |
| `never` | Neither offer nor set |

## Phrasing a goal that evaluators can judge

The evaluator sees only conversation, not files or runnable tools. Specify:

1. Measurable end state: results, exit codes, counts, file budgets.
2. Exact proof commands from the plan's Full Verification list.
3. Scope/non-regression constraints.
4. Optional time/turn bound.

Fill from the plan:

```
/goal Every task in <plan path> is checked with its acceptance checks observed
passing; <full verification commands> all exit 0 and their output is shown;
no files outside <scope> modified. Stop after <N> turns if not met.
```

At checkpoints, run verification with output in the transcript.
Note current task, verified results, and remaining work.

## Hard limits

- No commit, push, publish, or external effects in goals. Finish's user gate owns them.
- Stop-and-ask still applies, including destructive actions and scope growth.
  Pause the goal if needed.
