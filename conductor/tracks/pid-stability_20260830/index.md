# Track: PID Runtime Stability — intermittent start, slow warmup, overspeed

- **ID:** `pid-stability_20260830`
- **Type:** bug
- **Status:** Completed (2026-12-04)
- **Platforms:** ATtiny85 v1/v2/v3, ESP32-C3 control / control_ble
- **Success metric:** 100% start reliability (10/10 cold starts @1440 RPM)

## Resolution

Closed as **resolved by redesign of the speed measurement**, not by PID tuning.
See [Resolution](./resolution.md) for root causes, evidence and what was not
verified.

- Hall sequence corrected (Ha/Hb transposed at the driver)
- `PULSES_PER_REV` 4 → 12
- Pulse counting replaced with inter-pulse interval timing (spread 89 → 7.7 RPM)
- Gains re-derived to 0.040 / 0.080 / 0.001 in `8bebf64`

## Artifacts

- [Specification](./spec.md)
- [Implementation Plan](./plan.md) — historical; targets variants removed 2026-10-31
- [Metadata](./metadata.json)
- [Resolution](./resolution.md)

## Evidence

- `8bebf64` commit message and `esp32-c3/BUILDS.md` performance table
- No archived cold-start traces; the 10/10 matrix moved to
  [`pcb-v1-bringup_20261204`](../pcb-v1-bringup_20261204/index.md)

## Registry

- Entry in [Tracks Registry](../../tracks.md) — marked `[x]`
