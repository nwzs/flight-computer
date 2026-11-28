# Dev log

## 2026-10-28: Phase 0 kickoff

- Created this repo with the planned layout.
- Picked the rocket: **Estes Orbitron (EST7002)**. BT-60 airframe (42 mm), 24 mm mount, clear payload section, plastic fins (fast build), 122 g. Recommended motors C11-3 to D12-7. Sold in the GTA (Big Boys With Cool Toys, Mississauga).
- Built a first OpenRocket model from published specs plus estimated geometry, then simulated C11/D12 at 45/75/100 g payloads, calm and 4.5 m/s wind (see `sim/README.md`).
  - Chose the **D12-5**. Tier 1 apogee ~159 m, peak ~11.7 g, landing ~5.2 m/s.
  - The ±32 g IMU and the 3 g launch-detect threshold both check out.
- Wrote `docs/requirements.md`.

## 2026-10-29: Tier 1 parts ordered

**Did:**
- Ordered Orbitron kit, 2× D12-5 two-packs, wadding and cement (in-store pickup)
- Ordered electronics from DigiKey (LSM6DSO32, BMP388, W25Q128 flash, LiPo charger), Universal-Solder (2× Black Pill, ST-Link) and Amazon (LiPo, JST-PH pigtails)

**Problems / decisions:**
- BMP390 breakout out of stock at Adafruit, DigiKey and Mouser → using BMP388 for Tier 1. Same Bosch register map; driver will accept both chip IDs. Tier 2 still uses BMP390.
- Adafruit LiPo unavailable in Canada → generic protected 500 mAh 602040 cell. Its plug is 1.25 mm, so I'll splice on a JST-PH 2.0 pigtail.

**Numbers:** ~$288 CAD spent so far (budget estimate was ~$287 with tax).

**Next:** DME online module and Creatron run by Nov 8; pick up the kit and measure the payload bay.

## 2026-11-21: Tier 1 parts arrived
**Did:**
- Received DigiKey order: LSM6DSO32, BMP388, W25Q128 flash, Micro-Lipo USB-C charger, JST-PH header
- Received Amazon order: 602040 500 mAh protected LiPo, JST-PH 2.0 pigtails
- Received Universal-Solder order: 2× WeAct Black Pill (STM32F411CEU6), ST-Link V2


**Problems / decisions:**
- Universal-Solder package sat unnoticed for a while. Lobby construction moved the mailboxes.
- Amazon order arrived twice. Keeping the spare LiPo; spare pigtails become power wire and the arming plug.
- Creatron has closed, so small parts come from Sayal instead.
- ELE404 lab kit covers the breadboard, jumpers, resistors, LEDs and 2N3904.
- Tier 1 arming: a shorted JST-PH plug in series with the battery. Plug in = armed.
- About 2 weeks behind. Tier 1 flight-ready target stays ~Feb 7; board order moves to ~Mar 14.

**Numbers:** $288 CAD spent on Tier 1 so far.
**Next:** data cable + small parts, book DME soldering, first connection to the Black Pill.

## 2026-11-22: First DFU attempt; kit backordered
**Did:** Installed STM32CubeProgrammer v2.24 and powered a Black Pill over USB-C (power LED on).
**Problems / decisions:**
- DFU never showed up. The only USB-C cable I had was a headphone charging cable, which is charge-only (no data lines).
- Rocket kit and motors are backordered at the hobby shop, expected Dec 5–15. Kit measuring and the measured OpenRocket model move into the winter break; no milestones change.

**Next:** buy a USB-A to C data cable.

## 2026-11-28: Sayal parts run + first connection to the Black Pill
**Did:**
- Bought the remaining Tier 1 parts at Sayal Mississauga: USB-A to C data cable, FR4 double-sided protoboard, practice board, active buzzer (ATFC-2024, 3–20 V), heat shrink, 26 AWG silicone wire, UNI-T UT131C multimeter
- Connected to the STM32F411's built-in USB DFU bootloader with STM32CubeProgrammer
- Booked a DME soldering station for Nov 30

![CubeProgrammer DFU connection]([photos/2026-11-28-dfu-connect.png](https://claude.ai/api/03ef5ef8-1375-4dda-8ab1-0a01fbbe4c9d/files/375255a9-6c16-4e63-8475-d9e50d291653/preview))

**Problems / decisions:**
- Windows already listed "STM32 Bootloader" under USB devices; CubeProgrammer just needed a port refresh before Connect.
- "Could not read NVM size" warning is expected over DFU. The default 512 KB is correct for the F411CE.
- Silicone wire instead of PVC or solid-core: flexible under launch vibration, and the insulation doesn't melt near the iron.
- Buzzer rated 3–20 V so it works from 3.3 V or straight from the battery through the 2N3904.

**Numbers:** Device ID 0x431 (STM32F411xC/E, a genuine F411). USB Full Speed, DFU protocol 1.1. Option bytes + 1 KB of flash read in 55 ms. Sayal $77.29 incl. HST; Tier 1 total ~$365.
**Next:** solder headers at the DME (Nov 30), then blink PC13 in STM32CubeIDE.
