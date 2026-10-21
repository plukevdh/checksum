# Diagnosis Contract

Record enough evidence for another agent to design/implement without reinvestigation.

```markdown
## Diagnosis

**Observed:** [exact behavior]
**Expected:** [exact behavior]
**Reproduction:** `<command or numbered steps>`
**Reproducibility:** [always / N of M runs / conditions / blocked and why]
**Environment:** [only facts that can affect the result]

### Evidence

- [Observation, command, or trace and what it establishes]
- [Working-vs-failing comparison]

### Hypotheses tested

1. [Hypothesis] — [experiment] — [confirmed / disproved / inconclusive]

**Investigation budget:** [N used / effective["debug.hypothesis-limit"], approved
extensions and directions]

### Root cause

**Confidence:** confirmed | probable | unknown

[The causal path supported by evidence. Separate facts from inference.]

### Residual risk (only when proceeding at probable or unknown confidence)

**Residual risk:** [what the inferred cause or correction may miss]
**Rollback:** [exact reversal]
**Falsifying / monitoring signal:** [observation and threshold]
**Owner:** [person or durable team identity]
**Follow-up:** [external issue/ticket or committed project tracker anchor containing
current evidence, confidence, next investigation signal, residual risk, owner, completion condition]
**Approved by:** [explicit user approval reference]

### Fix boundary

[Smallest behavior/component to change, and what must remain unchanged]

**Regression condition:** [symptom-derived check: fails broken, passes fixed, or approved proxy below]
**Observed-red evidence:** [execute records before fixing: exact command/failure,
or approved reproduction exception reference]

### Reproduction exception (only when reproduction is blocked)

**Blocker:** [why the original symptom cannot be run]
**Proxy check:** [strongest executable substitute and what it proves]
**Residual risk:** [what the proxy cannot establish]
**Accepted by:** [explicit user approval reference]

### Containment (only when approved)

**Temporary action:** [action]
**Risk:** [what it can worsen or hide]
**Rollback:** [exact reversal]
**Monitoring:** [signal and threshold]
**Remove when:** [condition or deadline]
**Owner:** [person or durable team identity]
**Follow-up:** [external issue/ticket or committed project tracker anchor containing
current evidence, confidence, next investigation signal, containment risk, owner, removal condition]
**Approved by:** [explicit user approval reference]
```

Record facts and boundaries, not design or implementation steps. The router selects
the fix's ceremony.
