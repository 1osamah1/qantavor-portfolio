# HR

**Employee records, compensation and attendance, with two-person approval and full history.**

| | |
|---|---|
| Area | Business operations |
| Stage | Advanced prototype |
| Built with | Python backend, PostgreSQL 18, Qt desktop client; runs on Windows and Ubuntu Linux |
| Source code | Private |

## The problem

Attendance corrections are often changed silently, which leaves no trail for payroll or audits.

## What it does

- Employee and compensation records
- Attendance corrections go to a second reviewer before they apply
- Every earlier version of a record is kept

## Evidence

- 1,046 backend tests passed, 0 failed, on Ubuntu Linux (December 2026)
- 967 backend and 315 desktop interface tests passed on Windows (November 2026)

## Not yet done

Connection to live attendance devices is not verified.

---

All results come from internal testing on synthetic data. They are not independent validation and not a client deployment. Demo recordings and test reports can be shown to employers on request.

[Back to all projects](../README.md)
