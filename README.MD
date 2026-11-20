<h1 align="center">PICnUSB Hardware</h1>

<p align="center">A USB-C development board for the Microchip PIC16F1454, PIC16F1455, PIC16LF1454 and PIC16LF1455.</p>

<p align="center">
  <a href="LICENCE"><img alt="CERN-OHL-S v2" src="https://img.shields.io/badge/License-CERN--OHL--S%20v2-blue.svg" /></a>
  <a href="https://www.oshwa.org/definition/"><img alt="Open Source Hardware" src="https://img.shields.io/badge/Open%20Source-Hardware-0099B0.svg" /></a>
  <img alt="KiCad 10" src="https://img.shields.io/badge/KiCad-10-314CB6.svg" />
</p>

<p align="center">
  <img src="docs/images/picnusb-board-render.png" alt="KiCad 3D render of the front of the PICnUSB board" width="49%" />
  <img src="docs/images/picnusb-board-render-back.png" alt="KiCad 3D render of the back of the PICnUSB board" width="49%" />
</p>

## What it does

PICnUSB brings the microcontroller's native USB interface to a USB-C connector and provides onboard peripherals for experimenting with the microcontroller.

## Hardware at a glance

| Item | Details |
| --- | --- |
| Supported controllers | Microchip PIC16F1454, PIC16F1455, PIC16LF1454 and PIC16LF1455 |
| Board socket | 14-pin DIP |
| USB connector | HRO TYPE-C-31-M-12 |
| Onboard peripherals | WS2812B RGB LED, push button, phototransistor and NTC thermistor |

## Repository contents

- [Electronics](electronics/) holds the KiCad design and project libraries. See the [schematic PDF](electronics/exports/schematic.pdf).
- [JLCPCB production files](electronics/jlcpcb/production_files/) include the [Gerber ZIP](electronics/jlcpcb/production_files/GERBER-pic-n-usb.zip), [bill of materials (BOM)](electronics/jlcpcb/production_files/BOM-pic-n-usb.csv), and [component placement list (CPL)](electronics/jlcpcb/production_files/CPL-pic-n-usb.csv). The [Gerber directory](electronics/jlcpcb/gerber/) contains the individual Gerber files, drill files, and drill maps.
- [Documentation images](docs/images/) contains the front and back KiCad board renders.

## Author

Maxim Pavlov (MaxEELabs)

## Licence

Original PICnUSB hardware design sources are licensed under the [CERN Open Hardware Licence Version 2 - Strongly Reciprocal](LICENCE) (CERN-OHL-S v2).

See the [source notice](NOTICE), [third-party notices](THIRD-PARTY-NOTICES.md), [file-level licence metadata](LICENSES/dep5) and [change history](CHANGES.txt).
