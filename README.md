# Human-Authorized Intelligence (HAI)

**AI-assisted analysis. Human decision authority. Controlled, explicitly authorized execution.**

HAI is a project for building workflows in which AI systems can investigate, analyze evidence, and prepare proposed actions without taking control away from the human reviewer.

The governing rule is simple:

> A proposal is not permission. Validation is not approval. Approval must be explicit, scoped, and recorded before any consequential action.

## Project principles

- **Human authority:** the human reviewer retains the decision.
- **No implied consent:** a generated or validated proposal is never treated as approval.
- **Least privilege:** any future execution must be limited to the exact action and resources authorized.
- **Traceability:** proposals, decisions, and audit events should be reviewable.
- **Integrity:** fingerprints can identify the exact proposal content that was reviewed.
- **Honest status:** pending, rejected, incomplete, and unexecuted work must be labeled accurately.

## Current practice work

The December 16, 2026 Linux sandbox exercise established two proposal examples:

| Proposal | Requested action | Recorded state | Execution |
|---|---|---|---|
| HAI-001 | `inspect_ssh_logs` | `REQUEST_MORE_INVESTIGATION` decision recorded | Not authorized |
| HAI-002 | `inspect_test_file_metadata` | `PENDING_HUMAN_APPROVAL` | Not executed |

HAI-002's proposal fingerprint recorded during validation:

```
SHA-256: 0f9a6ce8295319626b02ca0a1c4cc5de3a51087e60081f97bb1031a3ff22507f
```

The HAI-002 review utility validated the proposal's expected ID, action, and pending status, displayed its SHA-256 fingerprint, and explicitly reported that no action had been executed and human authorization was still required. The script also passed Python syntax compilation.

The HAI-001 decision requested further investigation and explicitly kept execution unauthorized.

## Audit and review components

The local practice workspace included:

- `review.py` — validates the HAI-002 proposal and reports its fingerprint; it does not execute the requested action.
- `verify_audit.py` — checks the integrity of the audit log's hash chain.
- `audit.jsonl` — JSON Lines audit records.
- `HAI-001.json`, `HAI-002.json` — proposal records.
- `HAI-001-decision.json` — recorded HAI-001 decision.
- Analyst Markdown notes and a LIIFES report-coordination demonstration.

These were created in the user's local Linux sandbox. This repository currently publishes the documented design and observed status; it does **not** claim that those local runtime files or scripts have been copied into this repository.

## LIIFES demonstration

The local exercise also explored a report-coordination workflow using an Ollama-backed local model, a demo input file, and a generated Markdown report. The demonstration involved bottleneck, cascade-impact, reality-delta, and report-coordination concepts.

This is a practice/demo workflow, not evidence of autonomous authority or production readiness. The generated report was described as illustrative and incomplete. LIIFES remains a separate concept; this repository documents only its use as a bounded HAI demonstration.

## Safety boundary

HAI must not silently execute proposals, expand permissions, or convert an analysis result into an action. A human decision must be explicit and tied to the proposal under review. A content hash helps identify what was reviewed; a hash by itself is not authorization.

## Status and next work

**Documented:** project principles, HAI-001/002 decision states, HAI-002 validation result, local audit/review components, and the bounded LIIFES demo.

**Not established by this publication:** deployment-grade enforcement, a complete end-to-end execution gate, production security assurance, or execution of either proposal.

Next development work should verify the complete approval path, ensure decisions are bound to the exact proposal fingerprint, test audit-chain verification against tampering, and keep all consequential execution disabled unless a valid human authorization is present.

## Repository structure

- `README.md` — project overview and current status
- `docs/architecture-and-boundaries.md` — system model and safety boundaries
- `docs/approval-workflow.md` — proposal, review, decision, and audit lifecycle
- `docs/december-16-practice-log.md` — recorded practice outcomes and limitations

---

This repository is intentionally separate from Better Hacker and the Leonard portfolio. A presentation link may be added to the portfolio later without merging project code.
