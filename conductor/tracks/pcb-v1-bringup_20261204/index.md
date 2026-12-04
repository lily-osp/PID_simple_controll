# Track: PCB V1 — order, assembly and bring-up

- **ID:** `pcb-v1-bringup_20261204`
- **Type:** feature
- **Status:** in_progress — Phase 1, package frozen and validated
- **Board:** `PCB/V1` — `bldc_esp32_driver`, 64 × 98 mm, 4 layers
- **Success metric:** active board holds 1440 ± 20 RPM over 10/10 cold starts,
  loaded and free-shaft, with staged bring-up evidence archived

## Scope

Order the frozen fabrication package, assemble and bring up the board through
`PCB/V1/TESTPLAN.md` stages 0–5, close the `EL`/ERR and `VR`-range gaps, and
verify loaded stability.

## Artifacts

- [Specification](./spec.md)
- [Implementation Plan](./plan.md)
- [Metadata](./metadata.json)
- Ordering checklist: [PCB/V1/ORDERING.md](../../../PCB/V1/ORDERING.md)
- `evidence/` — package hashes, order reference, test-point measurements,
  cold-start logs, photos (created during implementation)

## Registry

- Entry in [Tracks Registry](../../tracks.md)
