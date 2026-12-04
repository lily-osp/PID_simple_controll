# Resolution — PID Runtime Stability

Closed 2026-12-04. The symptom class (intermittent no-start, slow warmup,
overspeed) came from the Hall and speed-measurement path, not from the PID
gains. The gains were re-derived only after the measurement was correct.

Evidence: commit `8bebf64` (2026-10-19), `esp32-c3/control/config_common.h`,
`esp32-c3/control/config.h`, `esp32-c3/BUILDS.md`.

## Root causes

1. **Hall line order.** The motor did not match the JYQD reference sequence.
   Swapping Ha/Hb at the driver took pulse throughput from 91 to 2,374 per
   capture window, peak speed from 566 to 1,855 RPM, and jitter from 29.6 %
   to 10.8 %.
2. **`PULSES_PER_REV` was 4, should be 12.** The driver XORs three 120°
   Halls, so one mechanical turn produces `3 × pole_pairs` cycles. The 42BLF
   is 8-pole (4 pole pairs) = 12. The old value inflated every reading.
3. **Speed measurement was the tuning floor.** Pulse counting over a 40 ms
   window holds ~11.5 pulses at 1440 RPM, so one pulse of quantisation is
   ~125 RPM; no gain set could beat it (best sd ~78 RPM). Replaced with
   smoothed inter-pulse interval timing, `RPM = 60e6 / (period_us × PPR)`.
   Spread fell from 89 to 7.7 RPM.
4. **Gains re-derived last:** 0.040 / 0.080 / 0.001.

The datasheet violation found in the same pass — powering the ESP32-C3 from
the JYQD control-port 5V — is documented, not a code change.

## Verified

- 60 s soak and cold boot: mean 1439.9 RPM, duty 130–136/255, zero stalls
  (`8bebf64`).
- Production build, 24 V, free shaft: mean 1440.2 RPM, sd 7.7 RPM, range
  1407–1457 RPM, 0 stalls over 40 s (`esp32-c3/BUILDS.md`).

## Not verified — carried forward

- **No formal 10/10 cold-start matrix was archived.** The success metric in
  `spec.md` is therefore not proven by a script; the numbers above are a
  single soak plus a cold boot.
- Free-shaft only. Loaded tuning is untested.
- The ATtiny85 v1–v3 and Arduino Uno variants in `spec.md` were removed on
  2026-10-31 (`396ade7`); this track's remaining scope is ESP32-C3 only. The
  `plan.md` is kept as a historical record.
- Cold-start matrix, loaded verification and the new PCB are tracked in
  `pcb-v1-bringup_20261204`.
