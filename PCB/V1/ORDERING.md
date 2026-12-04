# Ordering — PCB V1

Everything needed to place the order, buy the parts JLCPCB cannot supply, and
have the bench ready when the boards arrive. The fabrication spec itself is
[`fab/ORDER.md`](fab/ORDER.md); this page is the operational checklist around it.

## 1. What is being ordered

`bldc_esp32_driver` V1 — 64.1 × 98.1 mm, 4 layers, top-side assembly.

| Option | Value | Notes |
|---|---|---|
| Layers | 4 | F.Cu / In1.Cu / In2.Cu / B.Cu |
| Thickness | 1.6 mm | |
| Copper | 1 oz outer / 1 oz inner | Matches the current-capability numbers in the README |
| Surface finish | HASL lead-free | ENIG optional; see open decisions |
| Soldermask / silk | green / white | Any colour works; silk carries TP numbers |
| Min track / clearance | 0.2 mm / 0.2 mm | Already enforced by DRC |
| Min drill | 0.3 mm | 110 × 0.3 mm vias |
| Board size in quote | 64.1 × 98.1 mm | 5 mm corner radius |
| Assembly side | Top only | All 63 CPL placements are `Top` |
| Quantity | 5 (JLCPCB minimum) or more | 5 is enough for bring-up + one spare |

## 2. Frozen package

Order exactly these files; do not regenerate in between.

| File | SHA256 |
|---|---|
| `fab/bldc_esp32_driver_gerbers.zip` | `ac883516a5f78498d5e5b6474fe6741468fedf2f4155765f32dcc256399e85af` |
| `fab/bom_jlcpcb.csv` | `05b6628d91ca96be1aa7aa914935142ec2ec54894f4cedd228951720fb6f15f8` |
| `fab/cpl_jlcpcb.csv` | `6d9e4d1bfdffa05a7df842f0ef99d582059699bf71d224cab6934adddc9c8e57` |
| `bldc_esp32_driver.kicad_pcb` | `9d0ec38efee934b10f8121f156ee765d34ecce14c8b87321a8c283dd1a8e2d11` |

Validated 2026-12-04 with KiCad 9.0.2: DRC 0 violations / 0 unconnected,
26 BOM parts expanding to 63 references, 63 CPL placements, sets identical,
DNP refs absent. Full record:
[`conductor/tracks/pcb-v1-bringup_20261204/evidence/`](../../conductor/tracks/pcb-v1-bringup_20261204/evidence/package-validation.md).

## 3. Who supplies what

### 3.1 JLCPCB assembles — 51 LCSC SMD placements

24 BOM lines have LCSC numbers. All are SMD except the through-hole block in
3.3. Confirm stock warnings in the uploader; substitutes need a footprint and
rating match, not just a similar value.

| Ref | Value | LCSC | Qty |
|---|---|---|---|
| C6, C16–C18 | 100 nF | C49678 | 4 |
| C11, C19, C20 | 100 nF / 50 V | C49678 | 3 |
| C12 | 10 µF / 25 V | C15850 | 1 |
| C13–C15 | 1 µF / 50 V | C28323 | 3 |
| C21 | 10 nF | C1710 | 1 |
| D1–D3 | 1N4148 | C2099 | 3 |
| LED1, LED2 | PWR / ERR | C84256 | 2 |
| R1 | 5 mΩ 3 W 2512 | C2903482 | 1 |
| R4 | 2.2 k | C17520 | 1 |
| R5 | 3.3 k | C204416 | 1 |
| R7–R13 | 100 R | C17408 | 7 |
| R14–R19 | 15 R | C20142755 | 6 |
| R20, R32 | 560 R | C5576051 | 2 |
| R21–R23, R25–R27, R33, R35 | 10 k | C17414 | 8 |
| R29–R31, R34, R36 | 1 k | C2073872 | 5 |
| U3 | FD6288T | **C97683** | 1 |
| U4 | LM324 | C127953 | 1 |
| U5 | 74HC14 | C130461 | 1 |

`U3` must stay **FD6288T (C97683)** — the board was reworked around it, the BOM
footprint is TSSOP-20, and the JY213L it replaced is not a drop-in.

### 3.2 Consigned or hand-soldered — 4 SMD placements

| Ref | Part | Package | Qty | Source |
|---|---|---|---|---|
| U1 | JY01 (8559) | SOP-16, 1.27 mm | 1 | Juyi |
| Q2–Q4 | JY2605M | DFN 5×6 dual N-MOS | 3 | Juyi |

These two lines are blank in the BOM because LCSC does not carry them. The BOM
comment names `JY01(8559)`; Juyi also lists `JY01(6281)` — confirm which variant
matches `docs/controller_specification/JY01-V3.5-datasheet.pdf` before buying.

### 3.3 Through-hole — 8 placements

`C1`, `C2` (470 µF/63 V), `C3–C5` (220 µF/50 V), `RV1` (10 k trim pot),
`U7` (7805), `U8` (7812).

They are in the BOM and CPL, but JLCPCB's economical PCBA is SMD-only. Either
pay for their through-hole option or buy the parts and solder them yourself.
The electrolytic cans are the tallest parts on the board, so check the enclosure
clearance before final assembly.

### 3.4 Deliberately unpopulated — buy separately

| Ref | Part | Qty | Note |
|---|---|---|---|
| U6 | ESP32-C3 SuperMini | 1 (+2 spares) | Third-party module; USB-C version |
| J3 | 1×05 2.54 mm | — | Not wanted; wires solder to the pads |
| J5 | MX126 2-pin | — | Not wanted; power wires solder directly |
| J6 | MX126 3-pin | — | Not wanted; motor wires solder directly |

## 4. Juyi purchase

- **U1 JY01**, SOP-16: 1 pc, plus 1 spare (≈ CNY 5.4 each).
- **Q2–Q4 JY2605M**, DFN 5×6: 3 pcs, plus 2 spares (≈ CNY 2.5 each).
- Channels: `juyitech.com`, Taobao shop `301588897`, or Alibaba. Ask for the
  variant that matches the V3.5 datasheet and confirm the DFN marking.
- Datasheets are already in `docs/controller_specification/`.
- Fallback if Juyi is unavailable: a fully LCSC-sourced power stage needs six
  singles (TM80N06NF `C7422888`, or NCE6050KA `C96013`) and a **new layout**.
  That is `PCB/V2`, not this order.

## 5. JLCPCB upload sequence

1. Upload `bldc_esp32_driver_gerbers.zip`. Check the quote detects
   **4 layers**, **64.1 × 98.1 mm**, and the 0.3 mm drill count.
2. Set the options from section 1; leave impedance control off.
3. Upload `bom_jlcpcb.csv` and `cpl_jlcpcb.csv`. Expect **63 placements**.
4. Mark `U1`, `Q2`, `Q3`, `Q4` as **do not place** (or consigned, if you choose
   that route). Everything else with an LCSC number should be placed.
5. Decide the THT option for section 3.3 and select top-side assembly only.
6. Review stock warnings. Do not accept a substitute for U3 without checking
   pinout and footprint.
7. Save the quote, then the order number/date/price/ETA into
   `conductor/tracks/pcb-v1-bringup_20261204/evidence/order.md`.

## 6. Assembly route

Recommended: let JLCPCB place the 51 SMD parts, then hand-fit the rest.

1. Inspect the assembled boards (Stage 0 in [`TESTPLAN.md`](TESTPLAN.md)).
2. Solder U1 (SOP-16, drag-solder with flux) and Q2–Q4 (DFN with thermal pad:
   paste + hot air, not an iron alone).
3. Solder the 8 through-hole parts, then the Super Mini (U6) last so it does not
   block access.
4. Re-run the Stage 0 checks before applying power.

Consignment is possible for U1/Q2–Q4 but adds a shipping step to JLCPCB and
their incoming inspection; with four parts, hand-soldering is simpler.

## 7. Bench kit before the boards arrive

- Current-limited bench supply, 0–30 V / ≥5 A
- DMM; oscilloscope optional but useful for PWM/Hall at Stage 2–3
- Hot air station, fine iron (0.5 mm), flux, tweezers, IPA, magnification
- USB-C **data** cable for the Super Mini
- 24 V motor supply, 42BLF motor, validated Hall harness (Ha/Hb transposed —
  do not re-solder), a load for Stage 5
- [`TESTPLAN.md`](TESTPLAN.md) printed or open, with the test-point map

## 8. Cost and lead-time record

Fill after ordering:

| Item | Amount | Date | Reference |
|---|---|---|---|
| JLCPCB fabrication + SMD assembly | | | |
| THT option or separate THT parts | | | |
| Juyi U1 + Q2–Q4 (+spares) | | | |
| Super Mini + consumables | | | |
| Shipping / duties | | | |
| **Total** | | | |

## 9. Open decisions

| Decision | Options | Default |
|---|---|---|
| Board quantity | 5 / 10 | 5 |
| Surface finish | HASL-LF / ENIG | HASL-LF; ENIG only if the DFN thermal pads prove hard to wet |
| THT parts | JLCPCB THT service / self-solder | Self-solder; keeps the order SMD-only |
| U1/Q2–Q4 | Hand-solder / consigned | Hand-solder |
| U1 variant | JY01(8559) / JY01(6281) | Confirm with Juyi against the V3.5 datasheet |
