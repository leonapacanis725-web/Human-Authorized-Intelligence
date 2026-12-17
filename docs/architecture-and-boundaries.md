# HAI Architecture and Safety Boundaries

## Purpose

Human-Authorized Intelligence (HAI) separates AI-assisted analysis from human decision authority and controlled execution.

The system is organized around four conceptual stages:

1. **Prepare:** an AI agent creates a structured proposal describing a requested action and its reason.
2. **Validate:** a review utility checks proposal structure and expected fields, and calculates a content fingerprint.
3. **Decide:** a human reviews the exact proposal and records a decision.
4. **Execute:** only a separately enforced authorization gate may permit a narrowly scoped action.

A successful validation means only that the proposal passed the checks implemented by the validator. It does not mean the action is safe, approved, or executed.

## Trust boundaries

- AI-generated proposals are untrusted requests, not instructions to execute.
- The approval area is a protected boundary. During the December 16 practice session, `/var/sandbox/hai-approvals` was observed as owned by `root:root` with mode `700`.
- The reviewer must make an explicit decision.
- Execution must be separately gated and constrained to the approved action and target.
- Audit records should make the sequence of proposal, review, decision, and any later execution inspectable.

## Integrity and auditability

The practice workspace included SHA-256 fingerprinting for proposal content and a `verify_audit.py` utility intended to validate a chained audit log. A fingerprint can reveal whether the reviewed proposal content changed. It cannot prove who approved it, establish that an approval was valid, or authorize execution.

The audit-chain verifier is an integrity check, not a substitute for protected storage, access control, authenticated human identity, or independent review.

## Non-goals and prohibitions

HAI must not:
- infer approval from a valid proposal or a successful test;
- execute a proposal merely because an AI agent generated it;
- broaden an approved action beyond its stated scope;
- treat a hash as an authorization token;
- describe a demo as production-ready without evidence.

## Current implementation boundary

The December 16 local Linux workspace contained proposal, review, audit, analyst-note, and report-generation files. This repository currently documents the observed work; the local scripts and data have not been represented as source files in this repository. Further publication should copy and review the actual files before claiming they are part of the repository.
