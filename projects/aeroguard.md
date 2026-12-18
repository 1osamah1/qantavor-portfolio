# AeroGuard Airport Ground Operations

**Simulates airport ground operations, from a service request to crew work and supervisor sign-off.**

| | |
|---|---|
| Area | Simulation & safety |
| Stage | Advanced MVP, internal pre-production |
| Built with | Web interface and native map client |
| Source code | Private |

## The problem

Aircraft turnarounds involve many teams, and a missed step delays the flight.

## What it does

- Controller approval of ground service requests
- Crew dispatch and progress on an airport map
- Supervisor review before a turnaround is marked complete

## Evidence

- 828 of 834 automated tests passed; the 6 others passed when re-run in a full clone
- Scenario replays identical in two fresh databases
- Packaged release self-test: 26 of 26 checks

## Not yet done

Simulated airport only. No operational or certification evidence.

---

All results come from internal testing on synthetic data. They are not independent validation and not a client deployment. Demo recordings and test reports can be shown to employers on request.

[Back to all projects](../README.md)
