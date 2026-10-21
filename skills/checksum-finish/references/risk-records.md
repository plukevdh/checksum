# Defect and operational-risk records

Apply this contract at **both finalize scopes**: completeness scan, fresh
verification, local-review package, and condensed shipped record.

| Condition | Required evidence and fields |
|---|---|
| Permanent defect fix | Regression test exists, with its command and observed failing pre-fix result. Fresh verification reproduces the original scenario and demonstrates correction. Only an explicitly approved reproduction exception may replace observed-red. |
| Containment | Suppression check observed failing before containment and passing afterward. Fresh verification labels this symptom suppression, never permanent correction or satisfaction of the permanent regression condition. Record risk, rollback, monitoring, removal condition, explicit owner, and durable follow-up outside this plan's completion set. |
| Unconfirmed-cause correction | Residual risk, rollback, falsifying/monitoring signal, explicit owner, and durable follow-up outside this plan's completion set. |
| Blocked reproduction | Approved `### Reproduction exception`: exact blocker, strongest proxy check, residual risk, and explicit user-acceptance reference. Run the approved proxy freshly and carry blocker/risk into the evidence matrix. Never call this observed-red. No follow-up is required solely for this exception. |

Containment and unconfirmed-cause correction require user acceptance captured in
the diagnosis/approved plan. Confirm acceptance at local review. Their shipped
record must include a resolvable follow-up: external issue/ticket URL or identifier,
or stable heading in a committed project tracking file outside checksum artifacts.

For an open diagnosis, that follow-up must contain current evidence, confidence,
next investigation signal, and the applicable operational-risk fields above.
Missing or stale fields, acceptance, or follow-ups block finalize.
Ask before creating/updating external tracker items. Alternatively, return to
plan/execute to add and review an in-repository tracking entry, then rescan.

If the user chooses "keep as-is", only an already populated external tracker can
serve as the permanent risk record. Otherwise report that no durable code record
shipped. Retain artifacts or the light tracker without closing the operational state.
