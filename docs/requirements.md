# Requirements (v1 passive logger)

Phase 0, 2026-10-28; basis updated 2026-11-30. Flight numbers come from my practice model in `sim/practice/` (OpenRocket 24.12, published kit specs and estimated geometry, 75 g payload), so re-check them against the measured model once the rocket is built.

## Mission

- Log barometric altitude and 6-axis IMU data from power-on to landing. Dump the logs over USB after recovery.
- Compare against OpenRocket (and optionally a commercial altimeter).
- Passive only: no pyro, no radio, no GPS in v1. The motor's ejection charge handles recovery.

## Vehicle

| Item | Value |
|---|---|
| Rocket | Estes Orbitron, EST7002 (BT-60 airframe, 42 mm OD, 24 mm mount, 18 in chute, 122 g kit) |
| Primary motor | Estes D12-5 (C11 not used with payload) |
| Launch | Club launch, 3/16 in rod (use the longest available) |

## Derived requirements

| ID | Requirement | Basis |
|---|---|---|
| R1 | Payload (board + battery + sled) ≤ 75 g for Tier 1, ≤ 45 g target for Tier 2, 100 g hard ceiling | Practice sim at 75 g: 12.9 m/s off a 36 in rod, already under the usual 15 m/s guideline, and more mass lowers it further. Estes D12-5 max lift weight 283 g; practice model is 256 g with motor |
| R2 | Fits the payload bay: ≤ 30 mm wide, ≤ 90 mm long (confirm against the measured bay) | BT-60 ID ≈ 40.5 mm. A 30 mm board leaves ~13 mm of height each side of centre |
| R3 | Accelerometer range ≥ ±16 g. ±32 g chosen | Practice sim peak 109 m/s² (~11 g) at 75 g; a lighter Tier 2 payload will be a bit higher. Plus ejection/landing shocks |
| R4 | Altitude resolution ≤ 0.5 m over 0–300 m AGL | BMP388 ±8 Pa ≈ ±0.5 m. Practice sim apogee 150 m, so the pressure drop is ~2 kPa |
| R5 | Launch detect: \|a\| > 3 g for ≥ 100 ms, confirmed by baro rise | Practice sim CSV: vertical accel > 19.6 m/s² (sensor > 3 g) from ~0.10 to 1.58 s |
| R6 | Full-rate logging for ≥ 60 s after launch, plus a 2 s pre-launch buffer | Practice sim flight time 34.2 s. At 500 Hz × 32 B that is ~1 MB of 16 MB |
| R7 | Battery runtime ≥ 2× the expected pad wait (target ≥ 2 h powered and logging at the pad rate) | Club pad waits can be long |
| R8 | Baro shielded from ejection gas and light; static vent holes in the payload section | Clear payload tube, so sunlight hits the BMP388/BMP390 |
| R9 | IMU axes labelled. One axis aligned with the rocket's long axis | Data analysis |
| R10 | Board failure must not endanger the rocket | Passive design; recovery is motor ejection |

## Open items (measure once the kit arrives)

- [ ] Payload bay inside diameter and usable length (and whether the clear section is BT-60 or larger)
- [ ] Built mass and CG with payload + motor → build `sim/orbitron.ork` from measured parts, re-check stability ≥ 1.5 cal in wind
- [ ] How the payload section attaches and comes off (bulkhead needed? shock-cord path?)
- [ ] Vent hole size and count for the payload section
