# Flight Computer

A model-rocket flight computer that logs barometric altitude and 6-axis IMU data from the pad to landing, built in three tiers: an off-the-shelf perfboard logger, then a custom 4-layer PCB, then telemetry.

> **Status:** Phase 1 (breadboard). All Tier 1 electronics and the rocket kit are in hand, headers are soldered, and the board prints to a PC over USB. Next: read each sensor's ID over SPI, and measure the rocket kit. First flight planned for spring 2027. Progress is logged in the [dev log](docs/dev-log.md).

## Tier status

| Tier | What it is | Status |
|---|---|---|
| 1 | WeAct Black Pill (STM32F411) + Adafruit BMP388 / LSM6DSO32 / W25Q128 breakouts on perfboard, flown in an Estes Orbitron | **In progress**: headers soldered, first firmware running |
| 2 | Custom 4-layer PCB, JLCPCB-assembled (`hardware/fc-v1`) | Not started |
| 3 | LoRa telemetry (RFM95W, DNP footprint on Tier 2), then deployment control | Not started |

## Progress

- [x] Requirements and mass/size budget ([`docs/requirements.md`](docs/requirements.md))
- [x] OpenRocket practice model and sims; motor choice (D12-5)
- [x] Tier 1 parts sourced (BMP390 out of stock everywhere → BMP388 for Tier 1)
- [x] First connection to the STM32F411 over USB DFU (device ID 0x431)
- [x] Headers soldered on the Black Pill and sensor breakouts
- [x] LED blink on PC13 (CubeMX + CMake, VS Code)
- [x] USB serial output to a PC, running from the 25 MHz crystal
- [ ] SPI drivers: BMP388, LSM6DSO32, W25Q128 (WHO_AM_I / chip ID checks)
- [ ] Logging + flight state machine, "fake flight" test replaying the OpenRocket CSV
- [ ] Measured OpenRocket model from the built kit
- [ ] Tier 1 perfboard build and first flight
- [ ] Tier 2 schematic, layout, fab, bring-up, flight

## Specs (v1, passive logger)

| | |
|---|---|
| MCU | STM32F411CEU6, 25 MHz HSE, USB-C (CDC log dump) |
| IMU | LSM6DSO32, ±32 g / ±2000 dps, 400–1000 Hz in flight |
| Barometer | BMP388 breakout on Tier 1 (~±0.5 m); BMP390 on Tier 2 (±3 Pa, ~±0.25 m); 50–100 Hz in flight |
| Storage | W25Q128JV 16 MB SPI NOR |
| Power | 1S LiPo 500 mAh; arming plug in series with the battery (Tier 1), AP2112K-3.3 LDO + external arming switch (Tier 2) |
| Vehicle | Estes Orbitron (BT-60, 24 mm mount) on Estes D12-5 |

## Predicted flight

OpenRocket 24.12 practice model (published kit specs, estimated geometry), 75 g payload, D12-5, calm, 36 in rod:

Apogee **150 m (492 ft)** at 6.1 s · max speed 50 m/s · peak accel ~11 g · 12.9 m/s off the rod · ejection at 6.65 s · landing 5.4 m/s · stability 2.57 cal on the pad.

![D12-5 practice sim](sim/practice/plots/d12-5-vertical-motion.png)

Model and data: [`sim/practice/`](sim/practice/). A measured model replaces this once the kit is built.

## Repo layout

```
hardware/   KiCad projects (tier1-perfboard wiring, fc-v1 PCB)
fab/        Gerbers, BOM, CPL, schematic PDF, iBOM per ordered revision
firmware/   STM32 C firmware
tools/      Python: USB log dump, decode, plotting
sim/        OpenRocket .ork files + exported flight profiles
data/       Raw logs + decoded CSVs, one folder per flight/test
docs/       Requirements, dev log, bring-up checklist, errata, test reports
```

## Results

_Flight data and sim-vs-measured plots go here after the first flight._
