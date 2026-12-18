# Agentic Finance Operations

**Invoice review, reconciliation, exceptions and approvals in one desktop workspace.**

| | |
|---|---|
| Area | Finance & audit |
| Stage | Advanced MVP, local Windows release 1.2.0 |
| Built with | PostgreSQL, packaged Windows desktop application |
| Source code | Private |

## The problem

Accounts-payable teams move between email, spreadsheets and accounting systems to review invoices and chase exceptions.

## What it does

- Invoice review and matching queues
- Bank and ledger reconciliation with exception handling
- Approval steps that keep a record of who approved what

## Evidence

- Release 1.2.0: main window visible in 2.7 seconds from launch (down from about 7 seconds in the previous build)
- Interface stays responsive during navigation (median event-loop pause 12 to 13 ms)
- More than 1,500 automated tests passing after the move to Linux (December 2026)

## Not yet done

Not authorised for live financial operations.

---

All results come from internal testing on synthetic data. They are not independent validation and not a client deployment. Demo recordings and test reports can be shown to employers on request.

[Back to all projects](../README.md)
