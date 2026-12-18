# Financial Intelligence Graph (Continuous Audit)

**Links transactions and entities so a reviewer can trace every alert back to its source records.**

| | |
|---|---|
| Area | Finance & audit |
| Stage | Advanced MVP |
| Built with | Python, graph data model, web interface, role-based access |
| Source code | Private |

## The problem

Auditors and finance reviewers get alerts with no trail behind them, so they spend time rebuilding the evidence before they can decide anything.

## What it does

- Connects transactions, counterparties and documents as a graph
- Raises review signals, for example a possible duplicate invoice
- Lets a reviewer open an investigation case with the linked records attached
- Separate views for viewers, reviewers and audit managers

## Evidence

- 967 automated tests passed, 0 failed, with 91.8% line and branch coverage (November 2026)
- End-to-end product flow: 56 of 56 checks, repeated twice
- Signal lifecycle checks: 48 of 48 through the API and 22 of 22 in the browser

## Not yet done

Detection accuracy on real financial data has not been measured. A signal is a prompt for human review, not a finding.

---

All results come from internal testing on synthetic data. They are not independent validation and not a client deployment. Demo recordings and test reports can be shown to employers on request.

[Back to all projects](../README.md)
