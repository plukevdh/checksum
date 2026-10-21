# Testing Policy

Apply `effective["execute.testing"]` under the
[shared preference contract](../../checksum/references/preferences.md#resolve-once-consume-everywhere),
not an independently chosen mode/default.

## Why spec-anchored is the default

The plan derives checks from design before implementation. Execute materializes
them as executable specifications. Design and per-task refactor checkpoints supply
structural guidance. This rationale does not override the configured mode.

## Modes

Apply the selected branch plus all universal rules. If `lean` conflicts with kept
code, stop and resolve with the user before editing. Never silently change modes.

### `spec-anchored`

1. Materialize acceptance checks as automated tests **before or alongside**
   implementation. Derive expectations from plan/design, never execution.
2. Implement the full task against the design, not necessarily test-by-test.
3. Run task and affected neighboring tests. Fix code, not tests, until output is clean.

### `strict-tdd`

No production edits without an observed failing test. Each cycle covers one behavior:
observe red, write minimal code to green, refactor while green.
If the test errors, fix setup. If it passes immediately, rewrite it because it tests
existing behavior.

### `lean`

Spikes/throwaway prototypes only: implement, then run plan checks. Label output
throwaway. Promotion to kept code re-enters at design.

## Universal rules (every mode)

- **Permanent bug fixes require observed-red in every kept-code mode.** Derive a
  regression test/executable reproduction from the diagnosis and observe pre-fix
  failure before fixing. Preferences cannot disable this. Record exact command and
  failing result in task Result (light: host tracker or explicit execution evidence).
  If reproduction is genuinely blocked, record exact blocker and best evidence.
  Define the strongest executable proxy and its residual risk. Obtain explicit
  exception acceptance **before implementation**. Carry exception/risk into finish.
  Never claim the proxy reproduced the original bug.
- **Containment requires a symptom-derived suppression check:** observe failure
  before containment and passing afterward. Link it to the open diagnosis.
  Temporary restoration does not satisfy the permanent fix's observed-red rule.
- **No tautology:** never execute code under test to derive expected values.
- **Assert real behavior, not mocks.** Mock only unavailable direct dependencies
  (network, clock, external services). Never assert on mocks as the outcome.
- **Never weaken tests for green:** no deleted assertions, loosened matchers, or
  special-cased inputs. Fix code or escalate a plan defect.
- **Proportionality:** config, docs, generated files, and harness metadata use the
  narrowest direct validator (schema/build/render), not invented unit tests.
  Record the reason in task Result.
- **Clean output:** warnings or stray errors mean not green.
