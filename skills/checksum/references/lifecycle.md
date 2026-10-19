# Lifecycle and Phase Selection

## Artifact layout

Each full-weight change gets one directory:

```
docs/checksum/YYYY-MM-DD-<slug>/
  diagnosis.md           optional, only when the user asks to retain one
  design.md              Status: Draft | Approved
  plan.md                Status: Draft | Approved | Active | Complete
                         (overview: goal, global constraints, completion
                          condition, task index)
  tasks/NN-<task-slug>.md  one file per task, tracked via frontmatter
```

Tasks are separate files so agents can claim them independently, dependencies can
gate order, and delivery can happen per task (stacked commits/PRs). Task
frontmatter:

```yaml
---
status: pending          # pending | claimed | done | blocked
claimed-by:              # link/id of the claiming session, set on claim (see below)
depends: []              # task ids (filename stems) that must be done first
deliver: plan            # plan | commit | pr
worktree:                # path + branch, when the task runs in its own worktree
---
```

`claimed-by` is an audit trail, not just a lock: use a **navigable deep link within
the client harness** wherever the host supports one, so moving between the task and
the conversation that did the work stays a click, not a search. Fall back to the
most durable session identifier the host exposes.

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

**Claiming protocol:** a task is claimable when its status is `pending` and every
task in `depends` is `done`. Set `status: claimed` + `claimed-by` before the first
edit, `done` only after observed passing checks, `blocked` with a written reason
instead of thrashing. A `claimed` task whose claimant is gone (stale session) may be
reclaimed — re-verify any partial work first. The numeric filename prefix suggests
default order; `depends` is the hard gate.

**Delivery flag:** `plan` (default) delivers everything together at finish;
`commit` requests a task-scoped commit once the task is done and verified; `pr`
requests a stacked branch/PR. The flag defines the intended delivery boundary, not
permission to deliver: every task finalize presents the scoped local-review package
and waits for explicit user approval before committing, pushing, opening a PR, or
cleaning its worktree. On a no-go, leave delivery pending or let the user explicitly
change `deliver` to `plan` when the changes already live in the integration tree;
record that choice in Result as an audit trail. Uncommitted work on an isolated
branch/worktree cannot roll into plan delivery: preserve and report it, leave
delivery pending, and pause.

## Worktrees

When a task needs its own checkout (parallel agents, stacked `pr` branches),
follow the harness's worktree structure instead of inventing one. In order:

1. **Already isolated → use it.** The harness or user already isolated this work
   when any of these hold:
   - the checkout is a linked worktree: `git rev-parse --git-dir` differs from
     `--git-common-dir`, and `git rev-parse --show-superproject-working-tree`
     prints nothing (so it is not a submodule);
   - the host reports a managed checkout: Delta sets `DELTA_CURRENT_THREAD_ID`,
     and its checkouts are separate clones under `.delta/worktrees/`, so the git
     test above does not detect them;
   - the checkout path is under a harness worktree directory
     (`.delta/worktrees/`, `.claude/worktrees/`, a Codex app worktree).

   Work the current task there; never nest another worktree inside it. Tasks
   running in parallel still need their own checkouts, via rung 2.
2. **Harness-native isolation → prefer it.** If the host can give a child its own
   checkout, use that and let the host own placement, branching, sync, and
   cleanup: Delta's isolated subagents/subthreads (merged back with the host's
   merge tool), Claude Code's `EnterWorktree` or worktree-isolated subagents,
   Codex app worktrees. A raw `git worktree add` beside a native mechanism makes
   checkouts the host cannot see, replicate, or clean up.
3. **No native mechanism → `git worktree add`** at
   `<worktrees dir>/<change-slug>--<task-slug>/` on the task's branch. The default
   `worktrees dir` is `.checksum/worktrees`, mirroring the harness convention of
   `<repo>/.<tool>/worktrees/<name>/` (Delta's `.delta/worktrees/`, Claude Code's
   `.claude/worktrees/`) next to checksum's own `.checksum/preferences.md`. Never
   create worktrees inside another tool's directory (`.delta/`, `.claude/`, ...):
   that tool manages its contents. Before the first add, run
   `git check-ignore -q <worktrees dir>`; if it is not ignored, append the path to
   `.git/info/exclude` (local, never committed) rather than editing `.gitignore`.

Record the worktree path and branch in the task's `worktree` field so resume and
finish can find it. Checksum removes only worktrees it created in rung 3
(`git worktree remove`, never a plain delete); harness-owned checkouts are left to
the harness.

## Durable operational follow-up

Open containment or an unconfirmed-cause correction needs a follow-up outside the
current plan's completion set so the plan can ship without losing the remaining
work. Prefer a resolvable external issue/ticket URL or identifier. If the project
has no tracker, use a stable heading in a committed project tracking file such as
`KNOWN_ISSUES.md`; it is ordinary shipped project documentation, never a checksum
artifact or plan file. Creating or updating either carrier follows the normal
external-effect or code-review gates.

The follow-up entry itself, not only its link, carries enough state to resume
without the working papers: current evidence, confidence, next investigation
signal, operational risk, owner, and removal/completion condition.

The slug is short, kebab-case, and names the change (`2026-08-12-retry-budget`).
The date is the day the design started; it never changes across phases. Keeping
design and plan together means the plan can cite the design by relative link and
reviewers see the whole story in one place.

Artifact files exist only for **full-weight** changes, except an explicitly
requested standalone `diagnosis.md`, which uses the same dated-directory and slug
rule and seeds that directory if work later becomes full. Light work carries the
same ceremony in chat: the explicit approved chat-plan message takes the plan
file's place, and the host's task tracker takes the task files' place when
available. Before its first edit, execute restates the active task, acceptance
checks, and any diagnosis, containment, or residual-risk block from that message;
finish includes them in its review package. This explicit handoff is the carrier —
unstated conversation memory is not.

## Artifacts stay out of changesets

Checksum artifacts are the agent's working papers. **Never stage or commit anything
under the artifacts directory unless the user explicitly asks in this session** —
no preference enables it silently.

- When creating the first artifact in a repository, offer once to add the
  artifacts directory to `.gitignore`. If declined, keep the exclusion by staging
  discipline instead: stage by explicit pathspec and never `git add -A` from a
  directory that would sweep artifacts in.
- At finish, artifact files are not part of the change: exclude them from the diff
  presented for review (note their existence instead) and from any commit.
- "Commit the plan too" from the user is an ordinary explicit request — honor it
  for that changeset only.

## Status semantics

| Status | Meaning | Who sets it |
|---|---|---|
| Draft | Written, not yet approved by the user | design/plan phase |
| Approved | User said yes to this exact content (including task delivery flags) | design/plan phase, only after an explicit yes |
| Active | Execution has started against this plan | execute phase, before the first edit |
| Complete | All tasks done and verified fresh at plan finalize | finish phase, only after verification passes |

Complete is the end of the artifacts' life: plan finalize distills the design and
plan into the shipped record (PR description or commit body) and then clears the
artifact directory (`artifacts: clear`, the default) — decisions live on with the
code; working papers don't outlive it.

Never mark Approved on the user's behalf. "Looks good, but change X" is not
approval — make the change, then ask again.

## Staleness

An artifact is stale when its goal, constraints, or chosen approach no longer
describe the requested work — because the request changed, the repository changed
underneath it, or execution revealed the approach cannot work. Compare the artifact
against the request and the repository, not against memory.

Stale design → return to design. Stale plan under a current design → return to plan.
Record what changed and why at the top of the revised artifact so the history reads
forward. An approved artifact that gets revised drops back to Draft and needs
approval again.

## Resuming

On "resume" or "continue", find the newest artifact directory whose plan is not
Complete, re-read the design, plan, and task files, re-verify the most recently
`done` task's checks before trusting them, and route by the selection rules in the
router skill. Statuses and checkboxes are claims; fresh command output is evidence.

## Interrupted or abandoned work

If the user abandons a change, leave artifacts as they stand (Draft/Active is an
honest record). Outside plan finalize's close-out (which clears them only after the
condensed record has shipped durably), never delete artifact directories without
being asked.
