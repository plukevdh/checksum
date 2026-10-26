---
name: checksum-rewrite
description: Rewrite an existing checksum design or plan against the currently installed checksum rules and templates, preserving its decisions, so the old and new artifacts can be compared. Use after checksum itself changes (reload, reinstall, template edit) to see how an existing artifact would come out now. Not for creating a new design or plan; use the router for that.
---

# Checksum: Rewrite

Regenerate one existing artifact under the current rules **without re-deciding
anything**. The existing artifact and the context it links are the source of every
decision; the current skill and template are the source of every structural rule.
The output goes next to the original so the two can be diffed.

## Load the current rules from disk

Skill text already in this conversation may predate a reload. Before writing,
read fresh from the installed skills library:

- design: `checksum-design/SKILL.md` and the resolved `effective["design.template"]`
- plan: `checksum-plan/SKILL.md`, the resolved `effective["plan.template"]`, and
  `checksum-plan/references/task-template.md`

Resolve preferences under the
[shared contract](../checksum/references/preferences.md#resolve-once-consume-everywhere)
so template overrides apply; `<artifacts dir>` means
`effective["general.artifacts-dir"]`. State the library path you read from.

## Select the artifact

Take a path, or a slug under `<artifacts dir>` plus `design` or `plan`. With
neither, list candidates under `<artifacts dir>` and ask. Read the whole artifact,
its linked design (for a plan), its task files, and any documents it cites as
sources. For a plan, also read the affected code the plan names, since the plan
rules require code-level accuracy.

## Rewrite rules

- **Preserve every decision.** Goal, scope, constraints, chosen and rejected
  approaches, answered questions, assumptions, diagnosis, and recorded sources
  carry over with their meaning intact. Reword to fit the current template; do
  not change what was decided.
- **Apply the current phase skill in full**, including its level test, its
  self-review, and its rules on what the artifact may and may not contain. Content
  the current rules exclude from this artifact is **moved, not lost**: collect it
  under a `Displaced` heading in the report with where it now belongs. If that
  destination artifact exists under the same slug, offer to place it there.
- **Fill new sections from existing context only.** A section the current template
  requires that the old artifact lacks is filled from the artifact, its sources,
  and the repository. Where that is not enough for a consequential item, write
  `[needs answer: <question>]` in place and list it; do not ask one at a time and
  do not guess. Non-consequential gaps are filled with judgment and listed as
  assumptions.
- **Keep execution facts verbatim** when rewriting a plan: task frontmatter
  (`status`, `claimed-by`, `worktree`), checked steps, and `## Result` sections.
  Rewriting a plan whose status is Active or Complete requires explicit
  confirmation first.
- **Status is always Draft.** Prior approval covered the prior content. Never set
  Approved.
- **No process commentary in the artifact.** The rewrite report is chat-only.

## Write and report

Write to a sibling path, never over the original:
`design.md` → `design.rewrite.md`; `plan.md` → `plan.rewrite.md`;
`tasks/NN-<slug>.md` → `tasks.rewrite/NN-<slug>.md`. A later rewrite of the same
artifact overwrites the sibling.

Report in chat:

1. Library path and template read, with any override in effect.
2. Section map: old heading → new heading, added, removed.
3. **Displaced**: content excluded by the current rules, each with its destination.
4. **Needs answer**: every `[needs answer]` marker, in document order.
5. Assumptions made for non-consequential gaps.
6. The diff command for the pair (for example
   `git diff --no-index design.md design.rewrite.md`).

Then offer exactly these and wait: **replace** the original with the rewrite
(sibling removed), **keep both**, or **discard** the rewrite. Replacing never
changes status to Approved and never commits; the router's artifact rules apply.
