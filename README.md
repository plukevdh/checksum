# checksum

A minimal, evidence-driven development workflow for coding agents:

**design → plan → execute → finish**, with **debug when the cause is unknown**

One shared skills library for Claude Code, Codex, and Pi, with zero runtime
dependencies — the entire framework is markdown. Built to start small and grow
with your preferences.

## Philosophy

- **Design is where quality is won.** Behavior, boundaries, public commitments, and
  edge cases get decided before code exists. Evidence shows this beats letting
  architecture emerge from incremental implementation — or from incremental tests.
- **The design is the author's working paper; the plan is the engineering record.**
  Reader-facing documents (an RFC, a one-pager) are written by humans and fed in
  as inputs. The design researches them against the code and records what was
  verified, corrected, decided, and rejected: behavior, components by role,
  contracts between systems, success scenarios, edge cases. It gives the author
  ground to shape the public document and gives the plan what it is written from.
  The plan is written for the agents that build, execute, and verify: files,
  interfaces, implementation decisions, and the exact checks that prove each
  design scenario. Code-level detail never appears in the design, so approving it
  means approving the outcome, not an implementation guess.
- **Tests as spec, not ritual.** Acceptance checks are written into the plan from
  the design's scenarios, before implementation, and become real tests during
  execution.
  Strict in-loop red-green TDD is available as a preference, not imposed — research
  on agents doing TDD shows the ritual costs 3-8x tokens without reliable quality
  gains. Observed-red stays mandatory where it's cheap and meaningful: bug-fix
  regressions.
- **Evidence over claims.** No phase completes on "should work". Fresh command
  output, complete and read, or the claim isn't made.
- **Diagnose before fixing.** Debug is an entry and recovery mode, not another
  mandatory phase: reproduce, locate the failing boundary, test one falsifiable
  hypothesis at a time, then hand a causal diagnosis and regression condition to
  the appropriately light or full fix flow.
- **The artifact scales, the ceremony doesn't.** Every change gets design thinking,
  a plan with acceptance checks, your approval, and verified evidence — but only
  full-weight changes get artifact files. Light work (most bug fixes) runs the
  whole ceremony in chat. And whatever the weight: your yes before implementation,
  and your local review before any commit/push/PR, never scale away.
- **Artifacts are working papers.** Design and plan docs are never committed unless
  you explicitly ask — they stay out of every changeset. When the change ships, the
  plan is distilled into the PR description (or commit body) as the permanent
  record of the decisions. Working papers are cleared according to your cleanup
  timing and retention preferences, with safeguards for unfinished work.
- **Capability-adaptive.** Execution dispatches a fresh subagent per task when the
  current harness exposes a native dispatch tool, with the primary agent verifying
  every result. Without one it runs inline and uses `/goal`, where available, for
  long autonomous runs.

## Install

### From a local clone

```bash
git clone https://github.com/plukevdh/checksum && cd checksum
scripts/install-local.sh          # targets every host present; or --claude / --codex / --pi
```

For Claude Code this registers the repo as a local marketplace and installs the
plugin (`claude plugin marketplace add . && claude plugin install checksum@checksum`).
For Codex it symlinks `skills/*` into `~/.codex/skills/`, so edits to the clone are
live immediately (use `--copy` for a frozen copy). For Pi it symlinks `skills/*`
into `$PI_CODING_AGENT_DIR/skills/` (default `~/.pi/agent/skills/`). `--uninstall`
reverses any selected host install. To use goals during execution, enable them once:
`codex features enable goals`. The Pi local installer does not manage
package-manager installs; use `pi remove` for those.

> **Enterprise-managed Claude Code:** managed policies can restrict marketplace
> sources to an allowlist. When the policy allows a `pathPattern` ending in
> `claude-plugins-dev`, the script registers the clone through a symlink at
> `~/.local/share/checksum/claude-plugins-dev` (override with
> `CHECKSUM_CLAUDE_DEV_LINK`) and the install stays live. If no usable pattern is
> allowlisted, publish to an allowlisted GitHub org; the script says which case it hit.

### Claude Code, from GitHub

```
/plugin marketplace add plukevdh/checksum
/plugin install checksum@checksum
```

### Pi, via its package manager

Pi can install this repository as a package directly from Git; it discovers the
existing `skills/` directory, so no Pi extension or duplicated skill files are
needed:

```bash
pi install git:github.com/plukevdh/checksum
```

In Pi, invoke the router explicitly with `/skill:checksum <what you want to build>`
(or let Pi load it when relevant). Use `/skill:checksum-debug` for direct diagnosis.
Manage the package with `pi list`, `pi update git:github.com/plukevdh/checksum`, and
`pi remove git:github.com/plukevdh/checksum`. Package-manager installs and the local
installer are separate; uninstall them using their corresponding mechanism.

Pi project-local package settings/resources are trust-gated. Review the source and
grant project trust when prompted. A personal package install avoids project-local
trust configuration. Skills are instructions, not executable Pi extensions.

Pi does not include a native `/goal` or built-in cross-model CLI dispatch for
optional workflow features. Checksum runs tasks inline,
uses evidence-based self-review when no clean-context subagent is available, and
does not attempt to invoke an unsupported `/goal`. If your Pi setup exposes a
subagent/dispatch tool, Checksum adapts to the capability actually present.

Verify installation in Pi with `/skill:checksum` (or `/skill:checksum-debug`) and
confirm Pi loads the seven skills. Use `/reload` after manual skill changes.

### Codex, step by step

Codex discovers skills from `$CODEX_HOME/skills/` (default `~/.codex/skills/`) and
hot-reloads changes; there is no non-interactive plugin install. Either run the
script above with `--codex`, or do it manually:

```bash
git clone https://github.com/plukevdh/checksum ~/src/checksum
mkdir -p ~/.codex/skills
for s in ~/src/checksum/skills/*/; do
  ln -sfn "${s%/}" ~/.codex/skills/"$(basename "$s")"
done
```

(Symlinks keep the install live as the clone updates; `cp -R` instead for a frozen
copy.) Then enable the features checksum takes advantage of:

```bash
codex features enable goals          # /goal - autonomous runs against the plan's completion condition
codex features enable multi_agent    # optional: spawn_agent - flips execution to subagent-per-task
```

Verify inside Codex with `/skills` (all seven `checksum*` skills should list) and
start with `$checksum <what you want to build>`. Cross-model review additionally
wants the `claude` CLI installed and authenticated so Codex can dispatch reviews to
it; without it, review falls back to a clean-context subagent.

## Use

Invoke the router and describe the change:

- Claude Code: `/checksum:checksum <what you want to build>`  (or just describe the
  task — the skills activate when relevant)
- Codex: `$checksum <what you want to build>`
- Pi: `/skill:checksum <what you want to build>`

The router sends unexplained failures to debug before entering the build loop,
classifies the resulting change (spike / light / full), routes through the phases,
and stops at every gate. Debug produces a diagnosis contract — reproduction,
evidence, causal confidence, fix boundary, and regression condition — rather than
implementation.

| Phase | Output (full weight) | Gate |
|---|---|---|
| design | `docs/checksum/YYYY-MM-DD-<slug>/design.md` — working design: goal, success scenarios, verified current state, approaches, architecture, external contracts, edge cases | you approve the design |
| plan | `.../plan.md` — implementation context, decisions, criterion map, tasks with exact acceptance checks | you approve the plan |
| execute | implementation task by task, evidence per task, adversarial review per delivery unit | agent stops on blockers |
| finish | loud completeness scan + fresh verification + condensed record + cleanup | **you review locally before any commit/push/PR/worktree cleanup** |

Finish runs at two scopes: **task finalize** ships a delivery-flagged task (stacked
commit/PR, then cleanup when eligible) and **plan finalize** verifies the
integrated whole, ships the condensed plan record, and handles eligible cleanup.
For isolated tasks, reuse existing isolation, then prefer harness-native worktrees
(Delta, Claude Code, Codex app). Only without native support, use `git worktree add`
under `general.worktrees-dir` (default `.checksum/worktrees/`). Never nest isolation
or remove harness-owned checkouts.
Anything incomplete is reported loudly — every gap with its exact resume action —
and finalize refuses to proceed past it.

**By default, publishing a PR includes cleanup, not a later post-merge chore.**
With `finish.cleanup: on-publish`, after your local-review approval, finish
publishes the PR with its durable condensed record and immediately cleans eligible
local state in the same run; it does not wait for merge. Commit-only delivery
cleans eligible state immediately after the durable commit. In stacked flows,
each delivered task's worktree can be cleaned, but shared plan files stay until
the whole plan is complete; plan finalize follows the last task's delivery.

Choose `finish.cleanup: on-merge` to retain local state until the relevant PR's
merge is confirmed on a later checksum invocation. There is no background watcher.
Commit-only delivery has no merge event, so `on-merge` requires an explicit manual
cleanup request in that case. With `finish.cleanup: manual`, cleanup always
requires an explicit request.

Timing is independent of resource policy: `finish.worktrees` and
`finish.artifacts` each select `clean` (default) or `keep`, and `keep` still wins
when cleanup becomes due or is explicitly requested. Cleanup only targets the
completed change's artifacts and checksum-created worktrees. Unfinished stacked
plans retain their shared docs; dirty worktrees are never force-removed, and
retained artifacts must be preserved outside a worktree before it is removed.
Branches and PRs stay available. Failed delivery never triggers cleanup.
Verification and your local-review gate remain mandatory at every timing.

Later PR feedback normally uses an ordinary checkout of the PR branch and the
durable PR/commit record, without requiring the old plan files or another isolated
worktree. Revisions still go through verification, review, and delivery approval.

On a bug or unexpected failure, invoke `$checksum-debug` in Codex,
`/checksum:checksum-debug` in Claude Code, or `/skill:checksum-debug` in Pi directly;
you can also let the checksum router select it. Diagnosis returns to the same
user-chosen light/full flow; it does not force a written plan.

Light-weight tasks run the same phases and gates with design and plan presented in
chat instead of files. Artifact files are never committed unless you ask.

Resume any time with "resume checksum" — phase selection is driven by the artifacts
and their status lines, or the durable delivery/cleanup record after publication.

After checksum itself changes (a reload, reinstall, or template edit), rewrite an
existing design or plan under the new rules to see the difference: invoke
`checksum-rewrite` (`/checksum:checksum-rewrite`, `$checksum-rewrite`, or
`/skill:checksum-rewrite`) with the artifact. It reads the installed skill and
template fresh from disk, carries every recorded decision over unchanged,
overwrites the artifact in place as Draft, and reports what moved and what the new
template asks that the old artifact never answered. It never re-decides and never
approves.

## Make it yours

Preferences are plain markdown instructions, not an executable configuration
system: there is no loader or runtime automation. The agent resolves the effective
keys and their sources once per invocation. Each phase consumes those values
without restoring separate defaults. Any prose directive under a phase heading is
binding.

- `~/.checksum/preferences.md` — everywhere
- `.checksum/preferences.md` — this repo

Project preferences beat conflicting global preferences; nonconflicting directives
from both files still apply. Within one file, YAML frontmatter beats a headed
section for the same key. A direct user instruction wins over preferences.

Use the canonical keys below in preferences YAML frontmatter. Matching phase
sections also accept short forms (for example, `testing: lean` under `## execute`
means `execute.testing: lean`). The legacy headed `artifacts dir` under
`## general` maps to `general.artifacts-dir`; `worktrees dir` maps to
`general.worktrees-dir`. Legacy `finish.artifacts: clear` is
accepted as a compatibility alias and normalized to `clean` by the central
contract; new examples use only `clean`.

```markdown
---
execute.testing: spec-anchored
execute.goals: offer
finish.cleanup: on-publish
finish.worktrees: clean
finish.artifacts: clean
---

## design
- Always propose at least one approach with no new dependencies.

## finish
- commit: one conventional commit per plan
- push: only when already on a feature branch
```

### Preference reference

These are user preferences, not design, plan, or task metadata. The authoritative
defaults and resolution contract live in
[`skills/checksum/references/preferences.md`](skills/checksum/references/preferences.md).

| Canonical key | Allowed values | Default | Meaning |
|---|---|---|---|
| `general.artifacts-dir` | dedicated artifact-directory path | `docs/checksum` | Base directory for checksum working artifacts. Root, ownership, and deletion targets must pass the contract's path safety checks. |
| `general.worktrees-dir` | path | `.checksum/worktrees` | Fallback Git-worktree directory when native isolation is unavailable. External paths are allowed with explicit location authorization. |
| `general.activation` | `manual` / `suggest` | `suggest` | Run only on explicit invocation, or offer checksum once when a design-bearing change starts. |
| `debug.containment` | `allow-with-approval` / `require-cause` | `allow-with-approval` | Permit temporary containment with explicit approval and safeguards, or require a confirmed cause first. |
| `debug.uncertain-fix` | `allow-with-approval` / `require-cause` | `allow-with-approval` | Permit a permanent fix at probable/unknown causal confidence with explicit approval and safeguards, or require a confirmed cause. |
| `debug.hypothesis-limit` | positive integer | `3` | Disproved or inconclusive hypotheses on one failure before stopping to ask for direction. |
| `design.template` | path | built-in design template | Replace the design template. |
| `plan.template` | path | built-in plan overview template | Replace the plan overview template. |
| `execute.testing` | `spec-anchored` / `strict-tdd` / `lean` | `spec-anchored` | Select the testing policy; fresh verification remains required. |
| `execute.goals` | `offer` / `auto` / `never` | `offer` | Offer, set, or avoid a `/goal` completion condition on hosts that support goals. |
| `execute.delegation` | `auto` / `inline` / `subagent-per-task` | `auto` | Use native dispatch capability when available, or explicitly select inline or per-task subagent execution. |
| `execute.reviewer` | `auto` / `cross-model` / `subagent` / `self` | `auto` | Select adversarial review; `auto` prefers cross-model, then a clean-context subagent, then structured self-review. |
| `execute.reviewer-model` | string: `codex=<name>, claude=<name>` | strongest available CLI tier | Pin the review model for each configured CLI; review uses the highest reasoning effort available. |
| `execute.review-depth` | `standard` / `deep` | `standard` | `deep` also traces design edge cases to tests and inspects test honesty line by line. |
| `execute.fix-attempt-limit` | positive integer | `3` | Consecutive failed implementation attempts despite a confirmed cause before stopping to reassess. |
| `finish.commit` | instruction / `never` | ask | Commit delivery instructions; the local-review gate still applies. |
| `finish.push` | instruction / `never` | ask | Push delivery instructions; the local-review gate still applies. |
| `finish.pr` | instruction / `never` | ask | PR delivery instructions; the local-review gate still applies. |
| `finish.cleanup` | `on-publish` / `on-merge` / `manual` | `on-publish` | When eligible cleanup occurs: immediately after successful PR publication with a durable record (or durable commit for commit-only delivery); after PR merge confirmation on a later invocation; or on explicit request. Commit-only `on-merge` needs explicit manual cleanup. |
| `finish.worktrees` | `clean` / `keep` | `clean` | Remove eligible checksum-created worktrees at the selected cleanup time, or retain them. Never force-remove dirty worktrees or delete branches. |
| `finish.artifacts` | `clean` / `keep` | `clean` | Remove only the completed change's artifact directory at the selected cleanup time, or retain it. Unfinished stacked plans keep shared docs. |

### Task metadata, not preferences

Task YAML frontmatter tracks execution and delivery state. These fields are not
global configuration and do not belong in the preferences files:

| Task field | Allowed values | Default | Meaning |
|---|---|---|---|
| `status` | `pending` / `claimed` / `done` / `blocked` | `pending` | Current task execution state. |
| `claimed-by` | session/link | empty until claim | Identifies the session that claims the task. |
| `depends` | task ID list | `[]` | Tasks that must complete first. |
| `deliver` | `plan` / `commit` / `pr` | `plan` | Deliver with the whole plan, or finalize this task as its own commit or PR. |
| `worktree` | path + branch | empty unless isolated | Locates the task's checkout for resume and eligible cleanup; does not authorize removing harness-owned isolation. |

Likewise, `name` and `description` in `SKILL.md` are skill packaging metadata,
not user configuration.

When you correct the workflow mid-session, the agent offers to record the
correction as a preference — that's the intended way this framework grows.

## Layout

```
skills/
  checksum/            router: weight classification, phase selection, preferences
  checksum-debug/      diagnostic entry/recovery mode + diagnosis contract
  checksum-design/     design phase + template
  checksum-plan/       plan phase + template
  checksum-execute/    execute phase + testing policy, goals, delegation refs
  checksum-finish/     finish phase + verification, adversarial review refs
  checksum-rewrite/    regenerate an existing design/plan under current rules for comparison
.claude-plugin/        Claude Code manifest + marketplace
.codex-plugin/         Codex manifest
.agents/plugins/       Codex repo marketplace
                       Pi uses skills/ directly as a native package
```

## Provenance

What was taken from (and deliberately changed against) obra/superpowers,
leoxlin/smolpowers, testdouble/han, and the current research on agents and TDD:
[docs/influences.md](docs/influences.md).

## License

MIT
