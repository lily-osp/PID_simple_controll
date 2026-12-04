# Spec — PCB V1 Order, Assembly and Bring-up

## Overview

`PCB/V1` (`bldc_esp32_driver`) is designed and its fabrication package is
generated: 64 × 98 mm 4-layer, DRC 0 violations / 0 unconnected, 63 assembly
placements. What has **not** happened is the physical loop: order, assembly,
staged bring-up, firmware integration and verification on the real board.

This track closes that loop. It ends with evidence that the integrated board —
not the stock JYQD + Super Mini bench rig — holds 1440 RPM, and with the
remaining firmware/hardware gaps either integrated or explicitly deferred.

Known open gaps carried in from the design review:

- `EL` (GPIO4) and the ERR LED (GPIO5) are wired but unused by firmware; JY01
  enable polarity at power-up is unconfirmed.
- 3.3 V into the driver's 0–5 V / 20 kΩ `VR` input reaches only 66 % of range.
- Gains were derived free-shaft; loaded behaviour is unmeasured.
- The 10/10 cold-start matrix from `pid-stability_20260830` was never archived.

## Functional Requirements

- **FR1 — Frozen order package.** Order exactly the committed package:
  `fab/bldc_esp32_driver_gerbers.zip`, `bom_jlcpcb.csv`, `cpl_jlcpcb.csv`,
  with the spec in `fab/ORDER.md` (4 layers, 1 oz outer / 1 oz inner, HASL
  lead-free, 1.6 mm). Record SHA256 of the package and the order reference.
- **FR2 — Procurement split.** JLCPCB assembles the LCSC-sourced SMD parts.
  U1 (JY01) and Q2–Q4 (JY2605M) come from Shanghai Juyi and are hand-soldered
  or consigned. U6 (ESP32-C3 SuperMini) and the J3/J5/J6 connectors are DNP
  and fitted by hand.
- **FR3 — Stage 0 inspection.** Unpowered checks from `PCB/V1/TESTPLAN.md`:
  visual, rail continuity, no bridges, connector orientation, test-point map.
- **FR4 — Powered bring-up.** Stages 1–5 of `TESTPLAN.md` with a
  current-limited supply: rails, control path, Hall conditioning, first spin,
  load. Record measured test-point voltages.
- **FR5 — Firmware integration.** Use `EL` (GPIO4) and the ERR LED (GPIO5), or
  document why not. Confirm JY01 `EL` polarity so the motor is disabled at
  boot. Keep `POT_SENSITIVITY_PIN` = GPIO3. Both `control/` and `embedded/`
  must still compile and stay within flash/RAM budget.
- **FR6 — VR range decision.** Either add level shifting so the full 0–5 V
  `VR` range is reachable, or document the 66 % ceiling with measured maximum
  duty. A hardware change here is bodge-wire or `PCB/V2`, not a silent edit.
- **FR7 — Loaded verification.** Repeat the stability run under load and
  record the cold-start matrix: 10/10 cold starts at 1440 ± 20 RPM with no
  manual intervention.

## Non-Functional Requirements

- **NFR1 — Validated Hall permutation.** Do not re-solder Ha/Hb on the
  production motor/driver pair; the permutation is part of the validated setup.
- **NFR2 — Supply safety.** The driver's control-port 5 V stays disconnected
  from the ESP32-C3. Never connect USB and the driver 5 V at the same time.
- **NFR3 — Evidence before tuning.** No gain change without before/after
  traces; free-shaft baseline is 0.040 / 0.080 / 0.001.
- **NFR4 — Build matrix.** `arduino-cli`/`pio` compile passes for both builds;
  no new warnings introduced.

## Acceptance Criteria

- **AC1 —** Order placed against the frozen package; hashes and order reference
  recorded in `evidence/`.
- **AC2 —** Stages 0–4 pass; test-point measurements archived.
- **AC3 —** First spin and stall failsafe observed; no component damage.
- **AC4 —** 10/10 cold starts within 1440 ± 20 RPM on the V1 board, evidence in
  `evidence/`.
- **AC5 —** `EL`/ERR behaviour either implemented and demonstrated, or
  deferred with a written reason.
- **AC6 —** `VR` ceiling measured and the decision recorded.
- **AC7 —** Both firmware builds compile; `esp32-c3/BUILDS.md`,
  `PCB/V1/README.md` and `TESTPLAN.md` reflect the final state.

## Out of Scope

- `PCB/V2` layout, FOC/sinusoidal control, BLE, enclosure mechanical design.
- Replacing the JY01/JY2605M power stage with LCSC-only silicon.
- Changing the 42BLF motor or the validated Hall wiring.
