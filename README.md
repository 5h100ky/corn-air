![CORN|AIR concept render](images/hero.png)

# CORN|AIR

A slim wireless split keyboard with 42 low-profile, hot-swap keys and an 8 mm 3D-printed case.

**Status (December 2026): the design is complete and ready for the first prototype build.** All images on this page are renders of the design files; keycaps are illustrative.

## Overview

| | |
|---|---|
| **Layout** | 42 keys (outer column snaps off for a 36-key layout) |
| **Switches** | Kailh Choc V1 low-profile, hot-swap |
| **Wireless** | Bluetooth Low Energy, nRF52840 in each half |
| **Firmware** | [ZMK](https://zmk.dev) — board definition prepared, hardware test pending |
| **Power** | Rechargeable LiPo cell in each half, USB-C charging |
| **Main board** | 4-layer, 1.6 mm, ENIG, single-sided SMT assembly |
| **Case** | 3D-printed, approx. 139 × 98 × 8 mm per half |

## Progress

- [x] Schematic and 4-layer PCB layout completed (0 DRC / ERC errors)
- [x] Dedicated USB-C daughterboard, switch plate, and 3D-printed case designed
- [x] Manufacturing files prepared for prototype PCB and SMT assembly
- [ ] Order the first prototype batch
- [ ] Assemble and verify: power-on, charging, Bluetooth, and case fit
- [ ] Refine based on hardware test results
- [ ] Gather community feedback and prepare for a small batch / group buy

## Main board

All surface-mount components sit on one side for single-sided assembly. The render below shows the left half (wireless module and underside hot-swap sockets omitted).

![Left half of the main board, assembly side](images/board_left_half.png)

## Case

![Inside of the case](images/case_inside.png)
![Engraved underside of the case](images/case_underside.png)

## USB-C daughterboard

The USB-C connector sits on its own compact daughterboard screwed directly to the case. Cable stress goes into the case rather than the main PCB, and a worn port can be replaced independently (connector body omitted in render).

<img src="images/usb_c_module.png" alt="USB-C daughterboard, left version" width="450">

## Build log & related projects

I will document the prototype build here and on Instagram — from ordering and unboxing to assembly, testing, and any revisions.

- Instagram: [@5h100ky](https://www.instagram.com/5h100ky)
- Sister project: [RICE|AIR](https://github.com/5h100ky/rice-air) — an ultra-compact 36-key wireless split keyboard

## Credits and license

- The key layout and board outline are based on [Corne v4.1](https://github.com/foostan/crkbd/tree/v4.1) by foostan ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), modified for this project. CORN|AIR is not an official Corne product and is not endorsed by its author.
- AI tools assisted with design verification and documentation.
- Copyright (c) 2026 5h100ky. All rights reserved for the original CORN|AIR work, including renders, name, and logo. Design and production files are not published in this repository.
