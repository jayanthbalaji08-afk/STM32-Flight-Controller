# STM32H743 Flight Controller

A custom 4-layer, 50 x 50 mm flight controller designed in KiCad 9 around the **STM32H743VIT6** (Cortex-M7, LQFP-100). It carries its own IMU, barometer, microSD black box and a 5 V / 9 V BEC, so it needs no separate power board.

![Top](docs/images/top.jpg)

| Isometric | Bottom |
|---|---|
| ![Iso](docs/images/iso.jpg) | ![Bottom](docs/images/bottom.jpg) |

## Specifications

| Item | Detail |
|---|---|
| MCU | STM32H743VIT6 with an external 3225 crystal |
| IMU | InvenSense MPU-6000 (SPI) |
| Barometer | Bosch BMP280 (I2C) |
| Black box | microSD socket |
| USB | USB-C with USBLC6-2SC6 ESD protection |
| Power | Two AP63200 buck converters (5 V and 9 V BEC, 2 A) and an AP7361C-33E 3.3 V regulator; SMAJ28A TVS on the input |
| Board | 50 x 50 mm, 4 layers (F.Cu, In1, In2, B.Cu), 1.6 mm, 4 mounting holes |
| Parts | 130 footprints, 18 test points |

### Interfaces

UARTs 1, 3, 4, 6 and 8, I2C1, SWD programming header, receiver, telemetry, GPS, VTX, lidar / optical sensor, buzzer, addressable LED strip, 3 servo PWM outputs (S9-S11) and an 8-pin ESC connector.

## PCB layout

Routed tracks and filled copper zones, one image per layer (bottom layer shown mirrored, as seen from underneath).

| F.Cu (top) | In1.Cu |
|---|---|
| ![Top copper](docs/images/layout-top-copper.png) | ![Inner 1](docs/images/layout-inner1-copper.png) |

| In2.Cu | B.Cu (bottom) |
|---|---|
| ![Inner 2](docs/images/layout-inner2-copper.png) | ![Bottom copper](docs/images/layout-bottom-copper.png) |

## Repository layout

```
hardware/      KiCad 9 project: schematics (8 sheets), PCB, project file
fabrication/   Gerbers + drill files, BOM and pick-and-place positions
mechanical/    50x50 board outline DXFs (with and without mounting holes)
docs/          Schematic PDF, layer plots, renders
```

## Sheets

MICROPROCESSOR, GYRO, BMP280, CONNECTORS, ESC CONNECT, USB_C, BLACK_BOX and the BEC / 3.3 V regulator sheet (`untitled.kicad_sch`).

## Status

Design complete and routed. KiCad DRC reports 0 unconnected items; the remaining warnings are silkscreen clipping only. **Not yet assembled or flight-tested.**

## Open it

Open `hardware/STM32_FC.kicad_pro` in KiCad 9.

Designed by Jayanth Balaji M C.
