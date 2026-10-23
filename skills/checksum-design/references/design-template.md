# [Change Name] Design

**Date:** YYYY-MM-DD
**Status:** Draft
**Slug:** `<slug>`

> Written for the person who wants this change. It records what will be built, why,
> and how anyone will know it is done. It stays true if the implementer makes
> different engineering choices. Files, internal names, current code structure, and
> commands live in the plan and its task files, not here.

## Goal

[The user-visible or system result, in one or two sentences.]

## Success Criteria

[Each criterion is an outcome the user or system can observe, stated in the user's
terms, with a stable ID. No commands, tests, or file paths: the plan decides how
each is proven and cites the ID.]

- **SC1** — [Who or what observes it] sees [behavior] when [situation].
- **SC2** — …

## Scope

**In:**
- [Required behavior]

**Out:**
- [Explicit exclusion, with a word on why]

## Current State

[What the system does today in this area, described by behavior and component. No
file paths or line numbers; those belong in the plan.]

## Diagnosis (defects only)

[Observed vs. expected behavior, reproduction or its exact blocker, causal
evidence, confidence, fix boundary, and regression condition. When applicable,
include the checksum-debug contract's complete `### Residual risk`,
`### Reproduction exception`, and `### Containment` sections. Omit for
non-defects.]

## Constraints

- [Compatibility, dependency, platform, performance, and delivery limits — exact values.]

## Approaches Considered

### Chosen: [Approach]

[Why this is the smallest correct approach.]

### Rejected: [Alternative]

[The decisive reason. Keep it short but keep it — future you will ask.]

## Design

[Components by responsibility, how they interact, and how data moves between them.
Name things by role, not by file or class. Diagrams welcome where they beat prose.]

### Commitments

[Contracts visible from outside this change that the user is approving and that
would be costly to reverse: public interfaces, persisted formats, configuration
keys, compatibility promises. Use exact names only where the name itself is the
contract (a CLI flag, a public endpoint, a config key). Internal signatures and
types are decided in the plan.]

### Edge cases and failure behavior

[Malformed input, empty states, concurrency, partial failure, resource limits — what
the observer sees in each. Whatever is missing here will be missing from the code.]

## Acceptance Scenarios

[What "it works" looks like, per SC ID, in product terms: the situation, what the
observer does or what occurs, and what they then see. Include the failure-side
scenarios from the edge cases. This is the target the plan's checks must hit; how it
is exercised (which tests, which commands, which setup) is the plan's decision.]

- **SC1** — Given [situation], when [action or event], then [observed result].
- **SC1 (failure)** — Given [bad input / partial failure], then [observed result].

## Resolved Questions & Assumptions

[Record consequential questions only after the user answers them. An Approved
design has no unanswered questions; an unanswered consequential question keeps
the design Draft/Blocked and prevents planning.]

- **Question:** [What needed deciding?] **Answer:** [Decision.] **Source:**
  [User and date.]
- **Assumption:** [Bounded non-material assumption.] **Evidence:**
  [Why it is safe to decide.] **Impact if false:** [What changes or blocks.]

## Deferred to the plan

[Choices this design deliberately leaves to the planner, each with any constraint
on it. A few lines, not an appendix: exploration findings (files, structure,
existing interfaces) are re-derived and recorded in the plan's Implementation
Context and task files. The user is not asked to approve this section.]

- [Deferred choice] — [constraint, or "none"]
