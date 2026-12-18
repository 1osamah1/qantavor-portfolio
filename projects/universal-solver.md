# Universal Solver

**Checks mathematical optimisation problems, runs solver software and verifies the answers.**

| | |
|---|---|
| Area | Research & analytics |
| Stage | Working engine, general-purpose kit still in progress |
| Built with | Rust engine with solver adapters |
| Source code | Private |

## The problem

Optimisation models in planning and engineering fail quietly when the problem is set up wrongly.

## What it does

- Validates a problem before solving it
- Adapters for several solver engines
- Verifies results after solving

## Evidence

- 175 tests across seven configurations reported
- Scope review: 13 capability groups verified, 13 partial, 17 still to build

## Not yet done

No benchmark against other solvers yet.

---

All results come from internal testing on synthetic data. They are not independent validation and not a client deployment. Demo recordings and test reports can be shown to employers on request.

[Back to all projects](../README.md)
