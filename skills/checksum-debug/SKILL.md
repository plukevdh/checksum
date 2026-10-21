---
name: checksum-debug
description: Diagnose bugs, failing tests or builds, performance regressions, integration failures, and unexpected behavior before proposing a permanent fix. Use on a reported defect, when primary checksum execution hits an unexplained failure, or for investigation-only work. Produces evidence and a fix boundary, then returns to the normal light/full flow. Do not use when dispatched as a narrow implementation subagent; stop and report raw failure evidence to the primary instead.
---

# Checksum: Debug

Debug is entry/recovery, not a lifecycle phase. Produce evidence, causal confidence,
and a fix boundary, possibly without code changes. No design or plan is required
for diagnosis.

Consume relevant effective values, sources, and binding general/debug prose under
the [shared preference contract](../checksum/references/preferences.md#resolve-once-consume-everywhere),
including direct invocation.
`<artifacts dir>` means `effective["general.artifacts-dir"]`. Other gates still apply.

Narrow implementation subagent: stop and report raw failure evidence to the primary.
The primary owns debug configuration, hypothesis accounting, diagnosis, and routing.

## Preserve the failure

Before production edits:

1. Record observed/expected behavior, exact command or steps, complete errors and
   warnings, relevant environment facts, and determinism.
2. Reproduce. Measure intermittent frequency/conditions, not just one passing run.
   If blocked, record the exact blocker and next-best evidence, not speculation.
3. Check recent changes and the repository's closest working example.

## Find the failing boundary

- Trace the symptom backward to the first bad state.
- Inspect inputs/outputs at component boundaries to locate the failing layer.
- Use minimal, visibly temporary instrumentation. Remove it before handoff unless
  the user approves durable observability through the normal checksum flow.
- List material differences between working/failing paths before choosing a cause.

## Test one hypothesis at a time

State **cause**, **supporting evidence**, and **disproving result**. Run the smallest
one-variable experiment. Record results before the next hypothesis.

Never stack speculative fixes. Record the baseline diff before diagnostic production
edits. Keep edits local/uncommitted and revert immediately after recording results.
Retain only as explicitly approved containment or approved permanent fixes through
the normal flow. Debug authorizes neither. At handoff, inspect the full diff and
disclose remaining diagnostics. Experiments confirm only what they test.

Count disproved/inconclusive hypotheses per failure against the positive integer
`effective["debug.hypothesis-limit"]`. At the limit without a confirmed path, stop,
show evidence, and ask: new direction, revisit architecture/assumptions, or pause?
Repetition signals escalation, not architectural proof. Explicit continuation grants
a fresh budget. Record the extension and direction in the diagnosis.

## Produce the diagnosis

Load [references/diagnosis.md](references/diagnosis.md). Label confidence:

| Confidence | Evidence |
|---|---|
| **confirmed** | Causal experiment or trace identified the source |
| **probable** | Converging evidence without direct causal confirmation |
| **unknown** | Failure bounded, source unidentified |

Define the smallest permanent fix boundary and symptom-derived regression condition.
Execute must observe it fail before fixing, unless the user explicitly accepts the
testing policy's narrow blocked-reproduction exception.

| Work | Diagnosis location |
|---|---|
| Full-weight active | Affected task's `## Diagnosis` |
| Light fix | Complete `## Diagnosis` and exact regression condition in approved chat plan, mirrored to host tracker when available, restated at execute handoff |
| Diagnosis only | Chat |

Do not rely on unstructured chat or memory. Retain a standalone file only on request:
`<artifacts dir>/YYYY-MM-DD-<slug>/diagnosis.md`. Reuse it for later full-weight work.
Never stage/commit it without explicit request. Apply normal artifact cleanup if work
resumes. For diagnosis-only work, report persistence until user-requested clearing.

## Containment before cause

Branch on `effective["debug.containment"]`:

- `allow-with-approval`: propose only when delay has real cost. Label it temporary.
  Define risk, rollback, monitoring, owner, removal condition/deadline, and a
  [durable follow-up](../checksum/references/lifecycle.md#durable-operational-follow-up)
  outside this plan's completion set. Obtain approval, then return to the router.
  Application requires at least light design/plan, an executable restoration check,
  execute adversarial review, human local-review gate, and finish delivery record.
  Keep diagnosis and containment open.
- `require-cause`: no deployed containment before a confirmed causal path.
  Confirmation still requires approval and normal build/review.

Separately, for permanent corrections at probable/unknown confidence,
`effective["debug.uncertain-fix"]` either blocks (`require-cause`) or lets the router
request explicit approval with the complete residual-risk record
(`allow-with-approval`). Neither policy authorizes production work/delivery here.
Both permit local, reverted diagnostic edits.

## Handoff

- Diagnosis only or external/environmental cause: report evidence, confidence, and
  next observable signal, then stop.
- Permanent fix or approved containment: return diagnosis to the router with
  relevant effective values/sources and binding prose. For uncertain fixes, include
  `effective["debug.uncertain-fix"]` and the residual-risk record for the gate above.
  Router recommends weight, user confirms/overrides. Diagnosis implies no heavier ceremony.
- Unexpected execute failure: update the task and return to the same router
  confidence gate. Resume only after passing that gate and only if the approved
  plan describes the correction. Otherwise revise plan/design or investigate.
