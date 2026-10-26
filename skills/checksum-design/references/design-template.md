# [Change Name] Design

**Date:** YYYY-MM-DD
**Status:** Draft
**Slug:** `<slug>`

[Optional: one line linking prior documents this design builds on.]

## Goal

[The user-visible or system result, in one or two sentences.]

## Success Scenarios

[What "it works" looks like, as scenarios a reader can picture. Each has a stable
ID. Write the situation, what happens, and what the observer then sees, in the
user's terms. Include failure-side scenarios. No test names, commands, routes, or
file paths: the plan decides how each scenario is exercised and cites the ID.]

- **SC1 — [Short name].** Given [situation], when [action or event], then [what the
  observer sees].
- **SC2 — [Short name, failure side].** Given [bad input / outage / partial
  failure], when […], then [what the observer sees].

## Scope

**In:**
- [Required behavior]

**Out:**
- [Explicit exclusion, with a word on why]

## Current State

[What the system does today in this area, described by behavior and component.]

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

## Architecture

[The shape of the solution: which systems or components take part, what each is
responsible for, and how information moves between them. Name components by
role or by system, not by file, class, or function. A diagram where it beats
prose.]

### What changes

[Per system or component: what it does after this change that it does not do
today, stated as responsibility and behavior.]

### Key flows

[The main sequences, each as a short narrative of what happens in order. Keep
them at the level of "A asks B for X; B records Y and tells C".]

## External Contracts

[What other systems or users see and the user is approving: interfaces between
systems, messages, persisted shapes other systems read, public request/response
fields, configuration a user sets, compatibility promises. Exact names, because
the name is the contract.]

## Edge Cases and Failure Behavior

[Malformed input, empty states, concurrency, partial failure, resource limits —
what the observer sees in each. Whatever is missing here will be missing from
the code. Promote the important ones to failure-side success scenarios.]

## Resolved Questions & Assumptions

[Record consequential questions only after the user answers them. An Approved
design has no unanswered questions; an unanswered consequential question keeps
the design Draft/Blocked and prevents planning.]

- **Question:** [What needed deciding?] **Answer:** [Decision.] **Source:**
  [User and date.]
- **Assumption:** [Bounded non-material assumption.] **Evidence:**
  [Why it is safe to decide.] **Impact if false:** [What changes or blocks.]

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

## Deferred to the plan

[Choices this design deliberately leaves open, each with any constraint on it.]

- [Deferred choice] — [constraint, or "none"]
