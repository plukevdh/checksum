# [Change Name] Implementation Plan

> **For implementers:** Execute with the `checksum-execute` skill. Tasks live in
> `tasks/` as separate claimable files; claim before working, respect `depends`,
> and mark `done` only after observed passing checks.

**Status:** Draft
**Design:** [./design.md](./design.md)
**Goal:** [One sentence.]
**Tech:** [Languages, frameworks, key existing dependencies.]

## Global Constraints

- [The design's Constraints, copied verbatim. Every task implicitly includes these.]

## Implementation Context

[What the code does today where this change lands, for an implementer with no
conversation context: the modules and files involved and their responsibilities,
existing interfaces and types that will be consumed or changed (exact names and
signatures), relevant patterns and conventions, and entry points such as routes,
commands, or handlers. This is the detailed counterpart of the design's Current
State; the design stays behavior-level, this does not.]

## Decisions

[Implementation choices made in this phase, including answers to the design's
`Deferred to the plan` items and any implementation questions the user settled
during planning. One line each: choice, reason, alternative rejected. Behavioral or
scope answers do not go here; they revise the design.]

## Criterion Map

[Translates each design success scenario into executable proof. The design says
what the observer sees; this table says which test, command, or manual check
exercises it and what result counts. Failure-side scenarios get their own rows.]

| Scenario | Proven by task(s) | How exercised | Check |
|---|---|---|---|
| SC1 | 01-<slug> | unit / integration / manual / artifact | `exact command` → expected result |
| SC1 (failure) | 01-<slug> | … | … |

[Every design scenario has a row. Finish's verification matrix keys on this table.]

## Completion Condition

[The machine-checkable definition of done, phrased so an evaluator reading only
terminal output can judge it. Exact commands, expected outcomes, and boundary
constraints. This block is ready to paste into `/goal` on hosts that support goals.]

> Example: `npm test` exits 0 with no failures, `npm run lint` reports 0 errors,
> and no files outside `src/retry/` and `tests/retry/` were modified.

## Task Index

| Task | Outcome | Depends | Deliver |
|---|---|---|---|
| [`tasks/01-<slug>.md`](tasks/01-<slug>.md) | [one line] | — | plan |
| [`tasks/02-<slug>.md`](tasks/02-<slug>.md) | [one line] | 01-<slug> | plan |

## Full Verification

```
Run: <full suite / lint / typecheck / build commands, one per line>
Expect: <pass condition for each>
```

[The finish phase runs these fresh and traces each design SC ID, via the Criterion
Map, to evidence. Anything unlisted here will not be checked — list everything that
matters.]
