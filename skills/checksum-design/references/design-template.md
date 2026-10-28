# [Change Name]

**Date:** YYYY-MM-DD
**Status:** Draft
**Slug:** `<slug>`

[Optional: one line linking prior documents this design builds on.]

## Summary

[One paragraph: what is being built and what it does for whom.]

## Motivation

[The problem, who has it, and what happens today because of it. What success
looks like in the user's terms. For a defect: observed vs. expected behavior,
reproduction or its exact blocker, causal evidence, confidence, fix boundary, and
regression condition, including any `### Residual risk`, `### Reproduction
exception`, and `### Containment` from the diagnosis contract.]

**Non-goals:**
- [What this deliberately does not do, with a word on why.]

## Guide-level explanation

[Explain the change as if it already shipped, to someone who will use it, operate
it, or build on it. What they can now do, what they see, what they no longer have
to do. Introduce any new named concept here, by example. No mechanisms, no
component names. A reader who stops at the end of this section knows what is being
built.]

### Success Scenarios

[The concrete examples that define done. Each has a stable ID and reads as a
scenario: the situation, what happens, what the observer then sees. Include
failure-side scenarios. No test names, commands, routes, or file paths.]

- **SC1 — [Short name].** Given [situation], when [action or event], then [what the
  observer sees].
- **SC2 — [Short name, failure side].** Given [bad input / outage / partial
  failure], when […], then [what the observer sees].

## Reference-level explanation

[The technical design, in enough detail that its interaction with existing
behavior is clear and the plan can be written from it. Return to the scenarios
above and show how the design makes them happen.]

### Architecture

[Which systems or components take part, what each is responsible for after this
change, and how information moves between them. Name components by role or by
system, not by file, class, or function. A diagram where it beats prose. The main
flows as short narratives: "A asks B for X; B records Y and tells C".]

### External Contracts

[What other systems or users see: interfaces between systems, messages,
persisted shapes other systems read, public request/response fields,
configuration a user sets, compatibility promises. Exact names, because the name
is the contract.]

### Edge Cases and Failure Behavior

[Malformed input, empty states, concurrency, partial failure, resource limits —
what the observer sees in each. Whatever is missing here will be missing from
the code.]

### Constraints

- [Compatibility, dependency, platform, performance, security, and delivery
  limits — exact values.]

## Drawbacks

[Why we might not do this, or what it costs: complexity added, load, operational
burden, migration, lock-in. Short and honest.]

## Rationale and alternatives

### Chosen: [Approach]

[Why this is the smallest correct approach, and what prior art or precedent in
the codebase informed it.]

### Rejected: [Alternative]

[The decisive reason. Keep it short but keep it.]

[The impact of not doing this at all, in one or two lines.]

## Questions and assumptions

[An Approved design has no open consequential question; one left open keeps the
design Draft and blocks planning.]

### Resolved

- **Question:** [What needed deciding?] **Answer:** [Decision.] **Source:**
  [User and date.]

### Assumptions

- **Assumption:** [Bounded non-material assumption.] **Evidence:**
  [Why it is safe to decide.] **Impact if false:** [What changes or blocks.]

### Deferred to the plan

- [Choice this design deliberately leaves open] — [constraint, or "none"]

## Delivery Shape

[For a feature that touches more than one repository: the orchestration, held
here once. Per repository, what it owns in this feature and which external
contracts it provides or consumes. Then the order of delivery and why, what can
proceed in parallel against the contracts alone, and which success scenarios can
only be observed once more than one repository has shipped. Omit for a single
repository.]

| Repository | Owns | Provides | Consumes | After |
|---|---|---|---|---|
| [repo] | [responsibility] | [contract] | [contract] | [repo or —] |

- **Order:** [sequence and reason]
- **Cross-repository scenarios:** [SC IDs observable only after … have shipped]

## Future possibilities

[Natural extensions this design leaves room for, one line each. Noting them here
is not a commitment and not a reason to widen scope now. Omit if none.]
