![CORN|AIR concept render](images/hero.png)

# CORN|AIR

A slim wireless split keyboard with 42 low-profile, hot-swap keys and an 8 mm 3D-printed case.

**Status (December 2026): the design is finished and ready for the first sample order. No samples have been ordered or built yet.** All pictures on this page are renders of the design files. The keycaps are illustrative.

## Overview

| | |
|---|---|
| **Layout** | 42 keys; the outer column snaps off for a 36-key version |
| **Switches** | Kailh Choc V1 low-profile, hot-swap |
| **Wireless** | Bluetooth Low Energy, one nRF52840 module in each half |
| **Firmware** | [ZMK](https://zmk.dev); board definition written, hardware test pending |
| **Power** | Rechargeable LiPo cell in each half, charged over USB-C |
| **Main board** | 4 layers, 1.6 mm, ENIG, both halves in one panel |
| **Case** | 3D-printed, about 139 × 98 × 8 mm per half |

## Progress

- [x] Schematic and PCB layout (KiCad), design rule check without errors
- [x] USB-C module, switch plate and 3D-printed case designed
- [x] Production files for PCB and PCBA prepared for JLCPCB
- [ ] Order the first samples
- [ ] Assemble and test: power-on, charging, Bluetooth, case fit
- [ ] Fix what the tests show
- [ ] Survey keyboard users, then prepare a group buy

## Main board

All parts sit on one side, so the board needs assembly on one side only. The picture shows the left half; the radio module (U1) and the hot-swap sockets are not drawn.

![Left half of the main board, assembly side](images/board_left_half.png)

## Case

![Inside of the case](images/case_inside.png)
![Engraved underside of the case](images/case_underside.png)

## USB-C module

The USB-C connector has its own small board, screwed to the case. Plugging in a cable loads the case instead of the main board, and a worn connector can be replaced on its own. The connector body is not drawn.

<img src="images/usb_c_module.png" alt="USB-C module, left version" width="450">

## Build log

I will document the first build here and on Instagram: ordering, unboxing, assembly and test results, including anything that needs fixing.

- Instagram: [@5h100ky](https://www.instagram.com/5h100ky)

## Credits and license

- The key layout and board outline are based on [Corne v4.1](https://github.com/foostan/crkbd/tree/v4.1) by foostan ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), modified for this project. CORN|AIR is not an official Corne product and is not endorsed by its author.
- AI tools assisted with the schematic drawing, routing and design checks.
- Copyright (c) 2026 5h100ky. All rights reserved for the original CORN|AIR work, including renders, name and logo. Design files are not published in this repository.
