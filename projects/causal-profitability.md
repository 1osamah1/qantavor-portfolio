# Causal Profitability

**Estimates how business policies, such as payment terms, change working capital.**

| | |
|---|---|
| Area | Finance & audit |
| Stage | Advanced MVP, entering pre-production |
| Built with | Python, causal inference and optimisation libraries, desktop client |
| Source code | Private |

## The problem

Companies change payment terms and credit policies on instinct, without a reliable estimate of what each change does to cash.

## What it does

- Validates input data before any estimate is made
- Estimates the causal effect of a policy, with confidence intervals and warnings where the data is thin
- A constrained optimiser suggests a mix of actions, with an audit history and reports

## Evidence

- 3,920 automated tests passed, 0 failed, 98% line coverage (November 2026)
- On a synthetic company of 300 customers and 2,995 invoices, it estimated that Net-30 terms bring payment in about 23 days sooner than Net-60

## Not yet done

No realised savings have been measured on a real company.

---

All results come from internal testing on synthetic data. They are not independent validation and not a client deployment. Demo recordings and test reports can be shown to employers on request.

[Back to all projects](../README.md)
