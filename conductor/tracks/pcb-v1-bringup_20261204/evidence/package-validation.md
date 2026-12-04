# Package validation — 2026-12-04

Re-checked before ordering. Tool: `kicad-cli` 9.0.2 (KiCad 9.0.2).

## Board

```
kicad-cli pcb drc --severity-all --format json PCB/V1/bldc_esp32_driver.kicad_pcb
Found 0 violations
Found 0 unconnected items
```

The committed `PCB/V1/bldc_esp32_driver-drc.rpt` (2026-11-21 16:13) agrees.

## Assembly files

| Check | Result |
|---|---|
| BOM rows | 26 parts + header |
| BOM references after range expansion | 63, all unique |
| CPL rows | 63 placements + header |
| CPL refs missing from BOM | none |
| BOM refs missing from CPL | none |
| Duplicate refs | none |
| Blank LCSC lines | 2: `U1` (JY01), `Q2-Q4` (JY2605M) |
| DNP refs absent from BOM and CPL | `U6`, `J3`, `J5`, `J6` |

CPL column order is `Designator, Mid X, Mid Y, Layer, Rotation`, which is the
JLCPCB format.

## Gerber archive

`bldc_esp32_driver_gerbers.zip` contains 13 entries: 4 copper layers, 2 mask,
2 silkscreen, 2 paste, Edge.Cuts, drill and job file. Archive mtime
(2026-11-21 15:11) is later than the board file (2026-11-21 14:55).

## Package hashes

See [package.sha256](./package.sha256). Any regeneration through
`PCB/V1/tools/fab_package.sh` invalidates this file and requires a re-check.

## Not covered here

- Order placement and JLCPCB option selection (Phase 1, after the order).
- Physical inspection and bring-up (Phases 2–5).
