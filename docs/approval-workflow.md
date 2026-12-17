# Proposal and Approval Workflow

## Lifecycle

1. An agent prepares a structured proposal with an identifier, requested action, reason, requester, and status.
2. A validator checks the expected fields and calculates a SHA-256 fingerprint of the proposal content.
3. The proposal is presented to a human reviewer.
4. The human records a decision that applies to the exact proposal being reviewed.
5. Any later execution must pass a separate authorization check that confirms the decision, proposal fingerprint, scope, and permissions.
6. The result is recorded in the audit trail.

**Important:** the December 16 practice validator did not implement or perform the final execution stage. It validated HAI-002 and explicitly reported that no action had been executed.

## Recorded practice cases

### HAI-001 — SSH log inspection

- Requested action: `inspect_ssh_logs`
- Recorded decision: `REQUEST_MORE_INVESTIGATION`
- Execution authorization: `false`
- Outcome: further investigation was requested; the proposal was not authorized for execution.

### HAI-002 — test-file metadata inspection

- Requested action: `inspect_test_file_metadata`
- Reason: “Demonstrate human review and authorization”
- Requested by: `ai-agent`
- Proposal status: `PENDING_HUMAN_APPROVAL`
- Recorded SHA-256 fingerprint:

```
0f9a6ce8295319626b02ca0a1c4cc5de3a51087e60081f97bb1031a3ff22507f
```

The local `review.py` utility checked the expected proposal ID, action, and pending status. It printed `PROPOSAL_VALID`, the proposal ID and action, the fingerprint, and messages stating that no action had been executed and human authorization remained required. It passed Python syntax compilation.

## Decision vocabulary

The practice records demonstrate that a proposal's status and a review decision are distinct. In particular, `PENDING_HUMAN_APPROVAL` is not approval, and `REQUEST_MORE_INVESTIGATION` is not permission to execute.

## Required safeguards for a future execution gate

Before any consequential action is enabled, the implementation should:
- require an explicit human decision;
- bind that decision to the exact proposal fingerprint;
- enforce the approved action and target scope;
- reject stale, modified, missing, or mismatched proposals;
- record the decision and execution outcome in a protected audit trail;
- default to deny when validation or authorization is missing or ambiguous.

These are requirements for further implementation, not claims that the full gate was completed in the December 16 exercise.
