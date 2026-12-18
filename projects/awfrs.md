# AWFRS Wildfire Response Simulator

**Simulates the first response to a wildfire, sensor outages and replay of a recorded mission.**

| | |
|---|---|
| Area | Simulation & safety |
| Stage | Advanced civilian research MVP |
| Built with | Simulation engine with an audit trail |
| Source code | Private |

## The problem

Wildfire response plans are hard to test, and software that loses its sensors must not carry on as if nothing happened.

## What it does

- Simulates a first response from ignition to extinguished
- Refuses to resume when sensor data is lost, then recovers once it is verified
- Replays a recorded mission and checks it matches step by step

## Evidence

- 2,952 automated tests passed, 0 failed, across four suites (November 2026)
- Replay of 6,762 simulation steps and 22 checkpoints with no divergence
- In the calm-wind scenario the simulated fire was out at 213 seconds

## Not yet done

Simulation only. No field firefighting results.

---

All results come from internal testing on synthetic data. They are not independent validation and not a client deployment. Demo recordings and test reports can be shown to employers on request.

[Back to all projects](../README.md)
