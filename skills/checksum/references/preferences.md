# Preferences

Optional files: `~/.checksum/preferences.md` (user) and
`.checksum/preferences.md` (project). Use flat dotted YAML frontmatter keys, or
short keys under `## <phase>`: `testing: lean` under `## execute` sets
`execute.testing`. Other headed prose remains binding. This is an instruction
contract, not an executable loader. Task metadata is not configuration.

## Resolve once, consume everywhere

1. Initialize `effective` from the table below, recording each value's source.
2. Apply user headings → user frontmatter → project headings → project frontmatter
   → direct user instructions. Preserve nonconflicting prose.
3. Normalize aliases first: headed `artifacts dir` and legacy
   `general.artifacts dir` → `general.artifacts-dir`; headed `worktrees dir` and
   `general.worktrees dir` → `general.worktrees-dir`; `finish.artifacts: clear` → `clean`.
4. Ask on unknown frontmatter keys, duplicate keys at equal precedence, invalid
   values, or conflicting binding rules. Paths/instructions/model assignments
   must be nonempty; limits must be positive integers. Never silently default.
5. Resolve custom paths from the repository root and built-in templates from the
   skills library root. Store concrete template paths.
6. Pass only relevant resolved keys, sources, and binding prose to each phase or
   delegate. Consumers must not restore defaults. Resolve again only on a new
   invocation/resume or explicit configuration change. Direct phase invocations
   without resolved settings use this same procedure.

`<artifacts dir>` means `effective["general.artifacts-dir"]`. Preferences never
authorize implementation, delivery, deletion, artifact commits, or weaker defect
evidence. Those gates remain mandatory. The one narrowing is `plan.approval: auto`:
it lets a plan that passes self-review become Approved without a separate stop,
under the explicitly approved design. The design gate still authorizes implementation.

## Recognized settings

| Canonical key | Values | Default |
|---|---|---|
| `general.artifacts-dir` | dedicated directory path | `docs/checksum` |
| `general.worktrees-dir` | path | `.checksum/worktrees` |
| `general.activation` | `manual` / `suggest` | `suggest` |
| `debug.containment` | `allow-with-approval` / `require-cause` | `allow-with-approval` |
| `debug.uncertain-fix` | `allow-with-approval` / `require-cause` | `allow-with-approval` |
| `debug.hypothesis-limit` | positive integer | `3` |
| `design.template` | path | `checksum-design/references/design-template.md` |
| `plan.template` | path | `checksum-plan/references/plan-template.md` |
| `plan.approval` | `auto` / `required` | `auto` |
| `execute.testing` | `spec-anchored` / `strict-tdd` / `lean` | `spec-anchored` |
| `execute.goals` | `offer` / `auto` / `never` | `offer` |
| `execute.delegation` | `auto` / `inline` / `subagent-per-task` | `auto` |
| `execute.reviewer` | `auto` / `cross-model` / `subagent` / `self` | `auto` |
| `execute.reviewer-model` | `codex=<name>, claude=<name>` | strongest available CLI tier |
| `execute.review-depth` | `standard` / `deep` | `standard` |
| `execute.fix-attempt-limit` | positive integer | `3` |
| `finish.commit` | instruction / `never` | ask |
| `finish.push` | instruction / `never` | ask |
| `finish.pr` | instruction / `never` | ask |
| `finish.cleanup` | `on-publish` / `on-merge` / `manual` | `on-publish` |
| `finish.worktrees` | `clean` / `keep` | `clean` |
| `finish.artifacts` | `clean` / `keep` | `clean` |

Consumers define behavior; the [README](../../../README.md#preference-reference)
provides explanations and examples. Do not load it solely to resolve settings.
Offer to record workflow corrections as preferences; never edit preferences
without permission.

### Artifact path safety

Apply before artifact creation or exclusion, and recheck immediately before deletion:

- Canonicalize repository, root, and target paths. Inspect existing contents.
  The root must be dedicated to artifacts, not `.`, an ancestor, or ordinary
  source/documentation such as `src`.
- Reject traversal escapes and symlinked roots/change directories. External
  locations require explicit authorization for the exact path; configuration alone
  is not permission.
- The change directory must be strictly inside the root. Establish ownership from
  matching design/plan/diagnosis or recorded state, not its name alone.
  Unexpected contents or uncertain ownership require a user decision.
- Record original canonical paths for deferred cleanup. Preference changes never
  retarget that record. Never delete the root, repository, ancestors, or unrelated
  content; ask if the original owned target cannot be established.

### Cleanup timing

Read finish's [cleanup policy](../../checksum-finish/SKILL.md#cleanup-policy-both-scopes)
when publishing or cleaning, not during unrelated phases. Timing controls when;
resource-level `keep` still prevents deletion.
