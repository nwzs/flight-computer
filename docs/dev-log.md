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

<img width="530" height="343" alt="CubeProgrammer DFU connection" src="https://github.com/user-attachments/assets/d1bde946-359e-4641-8ef1-0bc26c671cd1" />

**Problems / decisions:**
- Windows already listed "STM32 Bootloader" under USB devices; CubeProgrammer just needed a port refresh before Connect.
- "Could not read NVM size" warning is expected over DFU. The default 512 KB is correct for the F411CE.
- Silicone wire instead of PVC or solid-core: flexible under launch vibration, and the insulation doesn't melt near the iron.
- Buzzer rated 3–20 V so it works from 3.3 V or straight from the battery through the 2N3904.

**Numbers:** Device ID 0x431 (STM32F411xC/E, a genuine F411). USB Full Speed, DFU protocol 1.1. Option bytes + 1 KB of flash read in 55 ms. Sayal $77.29 incl. HST; Tier 1 total ~$365.

**Next:** solder headers at the DME (Nov 30), then blink PC13 in STM32CubeIDE.

## 2026-11-30: First soldering session, headers on everything
**Did:**
- First time soldering. Booked a DME soldering station (SLC 308) with a staff member on hand, and practised on a 5×7 cm protoboard with scrap pigtail wire first
- Soldered headers onto the BMP388 (8 pins), LSM6DSO32 (bottom row of 9), W25Q128 (7) and the Black Pill (2×20 pointing down, plus the 4-pin SWD header pointing up)
- Continuity-tested every neighbouring pin pair with a multimeter: no bridges

<img width="400" alt="Black Pill, W25Q128, BMP388 and LSM6DSO32 with headers soldered, next to the practice protoboard" src="photos/2026-11-30-soldered-boards.jpg" />

*Black Pill and the three sensor/flash breakouts with headers on, next to the practice protoboard and leftover header pieces.*

**Problems / decisions:**
- Solder stopped melting after the first joint. The iron was at 340 °C, so it was technique: the tip needed cleaning and re-tinning, I was touching the joint with the point instead of the chisel's flat face, and I was lifting the iron before feeding solder. Keeping the iron on the joint while feeding solder in fixed it.
- The wire stripper kept chewing up the wires because I was using the solid-core notches. The stranded side's 26 AWG hole works.
- Broke a header strip into the wrong lengths. Pieces side by side work fine (8 + 1, 5 + 2), since each pin has its own joint; I used the protoboard as a jig to keep them straight.
- SWD header points up, not down. Pointing down, its 4 pins would land in one breadboard strip and short together; pointing up, the ST-Link can connect while the board sits in a breadboard.
- Skipped the LSM6DSO32's top row (aux sensor interface plus duplicate CS/DO/GND) and left the Micro-Lipo charger without a header, since it's a bench charger and doesn't fly.
- LiPo splice pushed to a January DME session. It isn't needed until the flight board, since everything runs on USB power for now.

**Numbers:** 68 header joints (44 on the Black Pill, 24 on the breakouts). Iron at 340 °C, leaded solder.

**Next:** power check and DFU reconnect, blink PC13 in STM32CubeIDE, pick up the rocket kit (Dec 5–15).

## 2026-12-26: Toolchain set up, first firmware running
**Did:**
- Checked the soldered Black Pill: power LED on, and it reconnects over USB DFU (device ID 0x431)
- Set up the firmware toolchain: VS Code with ST's STM32CubeIDE extension, plus STM32CubeMX 6.19.0, building with CMake and GCC
- Created the firmware project in CubeMX (PC13 as the LED output, Serial Wire debug on) and committed it to `firmware/`
- Wrote the first program, a double-flash blink on PC13, and loaded it onto the board. It works. I used two flashes and a pause so it can't be mistaken for a stock blink demo.
- Picked up the rocket kit and motors a couple of days earlier
- Wired up the ST-Link V2 for debugging. My PC detects it, but it can't connect to the chip yet.

<img width="530" alt="Soldered Black Pill powered over USB-C with the red power LED and blue PC13 LED lit" src="photos/2026-12-26-black-pill-power-check.jpg" />

*Power check after soldering, before loading my own code.*

**Problems / decisions:**
- STM32CubeIDE 2.x no longer includes CubeMX, so the pin setup needs a separate install either way. Went with ST's VS Code extension instead of the standalone CubeIDE.
- The STM32 extension didn't load at first because VS Code had the window in Restricted Mode. Trusting the folder and reloading fixed it.
- CubeMX first generated a CubeIDE project instead of a CMake one, so there was no `CMakeLists.txt`. Cleared the generated files, set the toolchain to CMake and generated again; the pin settings are kept in `firmware.ioc`.
- The extension's Configure button did nothing until I set VS Code's "Use CMake Presets" setting to always.
- The first build failed with `LED_Pin` undeclared. That name comes from the pin's user label in CubeMX, which I hadn't set on PC13.
- My own drivers will go in `app/drivers/`, not `drivers/`. Windows treats `drivers` and ST's generated `Drivers` as the same folder.
- The ST-Link fails with "No STM32 target found". Its 5V pin reads 4.99 V where expected, the four SWD joints and three wires all pass continuity, and SCK and DIO aren't shorted. Slowing it to 5 kHz, connecting in BOOT0 mode and trying the other pin row didn't help. The likeliest cause is the ST-Link itself, a cheap clone, so I'm flashing over USB DFU for now.

**Numbers:** Blink uses 5,956 B of flash (1.14% of 512 KB) and 1,584 B of RAM (1.21% of 128 KB). Runs on the internal 16 MHz oscillator for now. The board's external crystal is 25 MHz (marked SJK 25000), which USB will need later.

**Next:** plan the Tier 1 pinout, wire the sensors on the breadboard, then read each one's ID over SPI. Update or replace the ST-Link later.


## 2027-01-01: Board talks to the PC over USB
**Did:**
- Switched the clock from the internal oscillator to the board's 25 MHz crystal: 96 MHz core, 48 MHz for USB
- Added USB serial (CDC) in CubeMX and printed a line with the time since startup to VS Code's Serial Monitor

<img width="1403" height="857" alt="Screenshot 2027-01-01 185503" src="https://github.com/user-attachments/assets/4e1ec92a-a7e8-4d8d-ba78-1fcd308095aa" />

*Clock setup in CubeMX: the 25 MHz crystal feeds the PLL, giving 96 MHz for the core and 48 MHz for USB.*

<img width="894" height="416" alt="Screenshot 2027-01-01 191047" src="https://github.com/user-attachments/assets/08d9d719-3239-4110-be9f-8b685192fcc3" />

*The board printing its time since startup to VS Code's Serial Monitor.*

**Problems / decisions:**
- USB can't run from the internal oscillator on this chip, so CubeMX flagged the clock setup until I switched the PLL to the crystal.

**Numbers:** 30,936 B of flash (5.90%) and 9,440 B of RAM (7.20%), mostly the USB library. Lines arrive every 1,205 ms. The delays add up to 1,200 ms, and each of the five adds about 1 ms.

**Next:** wire up the BMP388 on the breadboard and read its chip ID (0x50).
