# Hotel Enterprise

**Rooms, guest records and reservations for hotels.**

| | |
|---|---|
| Area | Business operations |
| Stage | Early functional MVP |
| Built with | Python service layer, TypeScript web frontend, desktop client; Windows and Ubuntu Linux |
| Source code | Private |

## The problem

Small hotels need a reservation system that keeps availability correct, even after a crash or restart.

## What it does

- Room search and availability
- Guest records and reservations
- Bookings survive an application restart

## Evidence

- 404 service-layer tests passed, 0 failed, on Windows and again on Linux
- 68 frontend tests passed on Linux

## Not yet done

The desktop launcher does not run on Linux yet. Two native client tests still fail.

---

All results come from internal testing on synthetic data. They are not independent validation and not a client deployment. Demo recordings and test reports can be shown to employers on request.

[Back to all projects](../README.md)
