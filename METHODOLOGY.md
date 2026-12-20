# Engineering Methodology — Pill Counting Machine & FEFO Platform

This document describes the computer-vision, edge-hardware, and pharmacy-inventory methodologies behind **PillCountingmachine**.

---

## 1. Controlled-Scene Edge Vision Before Heavy AI
Instead of relying on cloud-only inference or unconstrained tabletop scenes, the Raspberry Pi edge runtime enforces physical and optical determinism first:
1. **Single-Lane Flow Chute:** Fixed LED illumination, matte non-reflective background, and physical lane separation prevent overlapping pill occlusion and glare.
2. **ROI & Virtual Line Crossing:** Each detected pill is tracked across frames inside a calibrated Region of Interest (ROI) and counted **exactly once** when its centroid crosses the virtual counting line.
3. **Offline-First Operation:** Camera capture, inference, local logging, and debug frame preservation operate locally on Raspberry Pi even if internet drops.

## 2. Local Multi-Model Ensemble (`machine-learning/`)
The deployable runtime (`live_runtime_bridge.py` + `model_registry.py`) bundles three local weights (`local-train12`, `local-train10`, `local-train7`) cataloged in `model_catalog.json` and benchmarked via `benchmark_models.py`, avoiding cloud round-trip latency during high-speed counting jobs.

## 3. Counting Tolerance & Recount Verification
Human-machine counting workflows guard against mechanical jams or double-counts:
- Every counting job specifies a target quantity and configured tolerance window.
- When a machine reports completion, the NestJS API evaluates `|actual - expected| <= tolerance`. Jobs outside tolerance automatically flag for **Recount** rather than silently committing inaccurate stock.

## 4. FEFO (First-Expired, First-Out) Inventory Discipline
Pharmacy dispensing cannot treat all units of a medication interchangeably:
- Stock balances track exact **Lots** with expiration dates and quarantine flags.
- Dispensing queues sort strictly by **soonest non-expired, unquarantined expiry date (FEFO)**, preventing near-expiry wastage and expired-lot dispensing.
- Every stock mutation (`receive`, `transfer`, `adjust`, `reserve`, `release`, `dispense`) writes an immutable inventory movement entry and an append-only **Audit Log** record with actor type (`HUMAN` / `MACHINE`), action, resource, and IP metadata.

## 5. Real-Time SSE Machine Fleet Telemetry
Machines register via API keys and stream heartbeats + counting events to `apps/api`, which pushes updates over **Server-Sent Events (SSE)** to operators in `apps/web` without polling storms.
