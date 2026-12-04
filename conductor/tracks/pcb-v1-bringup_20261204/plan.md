# Plan — PCB V1 Order, Assembly and Bring-up

## Phase 1 — Frozen package and order

> Checklist: [`PCB/V1/ORDERING.md`](../../../PCB/V1/ORDERING.md) — options, parts
> split, Juyi purchase and upload sequence.

- [ ] Task: Re-validate the fabrication data before uploading
  - [x] `kicad-cli pcb drc --severity-all` on `PCB/V1/bldc_esp32_driver.kicad_pcb`: 0 violations, 0 unconnected
  - [x] BOM/CPL parity: 26 BOM lines → 63 refs, 63 CPL rows, no ref in one file only
  - [x] DNP refs (U6, J3, J5, J6) absent from BOM and CPL
  - [x] Gerber archive: 11 gerbers (4 copper) + drill + job file, mtime after the board
- [ ] Task: Freeze and record the package
  - [x] SHA256 of gerber zip, BOM, CPL, board file in `evidence/package.sha256`
  - [ ] JLCPCB options copied from `fab/ORDER.md` and checked against the upload form
- [ ] Task: Procure the non-LCSC parts
  - [ ] Order U1 (JY01) and Q2–Q4 (JY2605M) from Juyi; record part variant and quantity
  - [ ] Confirm U3 is FD6288T (C97683) on the order, not JY213L
- [ ] Task: Place the order
  - [ ] Upload gerbers/BOM/CPL, select 4-layer / 1 oz+1 oz / HASL-LF
  - [ ] Record order number, date, price and expected delivery in `evidence/order.md`
- [ ] Task: Phase Verification & Checkpoint (Refer to workflow.md)
  - [ ] Package hash matches the committed files; order matches ORDER.md

## Phase 2 — Incoming inspection and assembly

- [ ] Task: Stage 0 — unpowered inspection (TESTPLAN)
  - [ ] Visual: bridges, tombstoned parts, connector orientation, U1/Q2–Q4 orientation
  - [ ] Continuity: V_IN–PNEG, +12V, +5V, +3.3V, GND; no short across rails
  - [ ] Fit U6 (SuperMini), solder J3/J5/J6 pads and through-hole parts (C1–C5, U7, U8, RV1)
- [ ] Task: Re-check after hand assembly
  - [ ] No new bridges; DNP pads clean; test points accessible
  - [ ] Record photos in `evidence/`
- [ ] Task: Phase Verification & Checkpoint (Refer to workflow.md)
  - [ ] Stage 0 checklist fully passed, no open defects

## Phase 3 — Powered bring-up

- [ ] Task: Stage 1 — power only, no motor, current-limited
  - [ ] Measure +12V, +5V, +3.3V, V_IN, PNEG at the test points
  - [ ] Confirm no overheating and current draw at idle
- [ ] Task: Stage 2 — ESP32 and control path
  - [ ] Flash `embedded/`; verify boot, PWM_OUT at idle, RPM_IN idle level
  - [ ] Verify pot on GPIO3 changes the gain scale
- [ ] Task: Stage 3 — Hall sensors, motor disconnected
  - [ ] Turn the shaft by hand; check HALL_OUT_A/B/C and RPM_IN pulses
  - [ ] Confirm the driver's XOR tacho reaches the ESP32 through the divider
- [ ] Task: Stage 4 — first spin, current-limited
  - [ ] Arming, soft-start, 1440 RPM; verify stall failsafe and recovery
  - [ ] Record test-point evidence per TESTPLAN failure table
- [ ] Task: Phase Verification & Checkpoint (Refer to workflow.md)
  - [ ] Stages 1–4 pass; any failure diagnosed against the TESTPLAN table

## Phase 4 — Firmware integration

- [ ] Task: `EL` and ERR LED
  - [ ] Confirm JY01 enable polarity from the datasheet and bench measurement
  - [ ] Drive GPIO4/GPIO5 in both builds, or write the deferral reason into `BUILDS.md`
- [ ] Task: VR range decision
  - [ ] Measure maximum duty with a 3.3 V `VR` drive
  - [ ] Add level shifting (bodge or V2) or document the 66 % ceiling
- [ ] Task: Build matrix
  - [ ] `control/` and `embedded/` compile; flash/RAM within the documented budget
  - [ ] Update pin/gain comments if behaviour changed
- [ ] Task: Phase Verification & Checkpoint (Refer to workflow.md)
  - [ ] Firmware builds green; EL/ERR and VR decisions recorded

## Phase 5 — Loaded verification and evidence

- [ ] Task: Loaded stability run
  - [ ] Baseline run at free shaft, then under load; record mean, sd, range, duty
  - [ ] Adjust gains only with before/after traces
- [ ] Task: Cold-start matrix
  - [ ] 10 controlled power cycles at 1440 ± 20 RPM, no manual intervention
  - [ ] Archive logs/serial output in `evidence/`
- [ ] Task: Documentation
  - [ ] `PCB/V1/README.md`, `TESTPLAN.md`, `esp32-c3/BUILDS.md` reflect final state
  - [ ] Update `docs/` where the bench rig description no longer applies
- [ ] Task: Phase Verification & Checkpoint (Refer to workflow.md)
  - [ ] AC1–AC7 evidenced; ready for track review

## Notes

- TDD does not map to hardware bring-up; the equivalent is the staged TESTPLAN
  gate before each power-up and archived measurements as the regression record.
- Any board rework found in Phase 3 is recorded as a bodge in `PCB/V1/README.md`
  and, if it belongs in copper, queued for `PCB/V2`.
