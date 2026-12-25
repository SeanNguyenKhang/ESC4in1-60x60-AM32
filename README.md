# ESC 4-in-1, 60x60 mm, AM32

A 4-in-1 brushless ESC for quadcopters, designed in KiCad 10. Four independent motor controllers share one 6-layer board, each with its own STM32F051 running [AM32](https://github.com/am32-firmware/AM32) firmware.

The board was designed for a 450 mm survey quadcopter (3S battery, 2212 1000KV motors) built as a graduation project.

> **Status: V0.0 prototype.** The layout is finished, but the board has not been manufactured or tested on hardware yet. Values marked *design target* come from calculation, not measurement.

| Top | Bottom |
|---|---|
| ![Top side](images/top_3d.png) | ![Bottom side](images/bot_3d.png) |

## Specifications

| Item | Value |
|---|---|
| Battery | 3S LiPo (12.6 V fully charged) |
| Motor current | 13 A max per motor (*design target*) |
| Input signal | DShot, one line per motor |
| Telemetry | One shared serial line (TLM) |
| Board size | 60 x 60 mm main body, 60 x 68 mm including tabs |
| Mounting | 4 x M3, 50 x 50 mm spacing |
| Layers | 6 |
| Current sensing | One 2 mΩ low-side shunt per motor, 100 mV/A |
| Voltage sensing | 100k / 10k divider per ESC (11:1) |
| On-board supplies | 5 V buck, 3.3 V LDO |
| Input protection | SMBJ15A TVS diode across the battery pads |

## Main components

| Function | Part | Quantity |
|---|---|---|
| Microcontroller | STM32F051C8Tx, LQFP-48 | 4 |
| Gate driver | FD6288Q, QFN-24 | 4 |
| Power MOSFET | CSD18540Q5B | 24 |
| Current sense amplifier | INA180A2 | 4 |
| Shunt resistor | 2 mΩ, 2512 | 4 |
| 5 V buck converter | TPS5430DDA | 1 |
| 3.3 V regulator | AMS1117-3.3 | 1 |
| Input TVS | SMBJ15A, SMB | 1 |

## Board layout

| Layer | Use |
|---|---|
| F.Cu | MOSFETs, gate drivers, bulk capacitors, +BATT copper |
| In1.Cu | Solid GND plane |
| In2.Cu | Signals (mostly horizontal) and GND fill |
| In3.Cu | Signals (mostly vertical) and GND fill |
| In4.Cu | +BATT plane |
| B.Cu | Microcontrollers, MOSFETs, shunts, GND fill |

Design rules used:

- Minimum track width 0.3 mm
- Clearance 0.2 mm, reduced to 0.15 mm at the gate driver pads
- Signal and GND vias 0.6 / 0.3 mm, +BATT vias 0.8 / 0.4 mm
- Copper: 2 oz outer layers, 1 oz inner layers

Check these values and the stackup with your PCB manufacturer before ordering.

### ESC mapping

Positions are as seen from the top side, with the battery pads at the bottom.

| ESC | Motor pads | MCU | Position |
|---|---|---|---|
| ESC_1 | M1 | U4 | Top left |
| ESC_2 | M2 | U5 | Bottom right |
| ESC_3 | M3 | U7 | Bottom left |
| ESC_4 | M4 | U10 | Top right |

If the numbering does not match your flight controller, remap the motor outputs in its software. Phases U and W are swapped at the ESC_4 driver to keep the layout symmetrical, so check the direction of motor 4 and reverse it in AM32 if needed.

## Connections

### J1: flight controller connector (JST-SH 1.0 mm, 8 pins)

| Pin | Signal | Description |
|---|---|---|
| 1 | BAT | Battery voltage |
| 2 | TLM | Serial telemetry |
| 3 | GND | Ground |
| 4 | NC | Not connected |
| 5 | M1 | DShot, motor 1 |
| 6 | M2 | DShot, motor 2 |
| 7 | M3 | DShot, motor 3 |
| 8 | M4 | DShot, motor 4 |

**BAT carries full battery voltage.** Compare this pinout with your flight controller before plugging in a cable.

J2 is a row of solder pads carrying the same signals, without the NC pin. Use either J1 or J2, not both.

### SWD test points

| ESC | SWDIO | SWCLK |
|---|---|---|
| ESC_1 | TP1 | TP2 |
| ESC_2 | TP3 | TP4 |
| ESC_3 | TP5 | TP6 |
| ESC_4 | TP7 | TP8 |

TP9 (3V3) and TP10 (GND) are shared by all four microcontrollers.

## Firmware

Each microcontroller is flashed separately with an ST-Link:

1. Connect SWDIO, SWCLK, 3V3 and GND to the test points of the ESC you want to flash.
2. Flash the AM32 bootloader for the STM32F051, then the AM32 firmware.
3. Repeat for the other three ESCs.

Use an AM32 target whose pin assignment matches the schematic. The signal input is on PB4.

DShot300 is recommended. Each signal line has a 1 kΩ series resistor, which leaves less timing margin for bidirectional DShot at higher speeds.

## First power-up

1. Check for shorts between +BATT and GND, and between 3V3 and GND.
2. Power the board from a current-limited supply set to about 0.1 to 0.2 A, with no motors connected.
3. Check the 5 V and 3.3 V rails. LED D27 shows that 3.3 V is present.
4. Flash the firmware.
5. Connect one motor **without a propeller** and test at low throttle.
6. Raise the current limit gradually while watching the MOSFET temperature.

## Opening the project

1. Install KiCad 10 or later.
2. Open `ESC_ver0.0.kicad_pro`.
3. In the PCB editor, press **B** to refill the copper zones, then run DRC.

Custom footprints are stored as `.kicad_mod` files in the project folder.

## Safety

This board switches high current from a LiPo battery. Remove the propellers during bench testing, never reverse the battery polarity, and do not leave a powered board unattended. This is an unverified prototype, so use it at your own risk.

## Credits

- [AM32](https://github.com/am32-firmware/AM32): ESC firmware
- OpenESC-30x30 by incutec: reference for the power stage and copper layout

## Author

[SeanNguyenKhang](https://github.com/SeanNguyenKhang)
