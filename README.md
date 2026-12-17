# PhaseDrive ESC

An evaluation board for three-phase BLDC motor control algorithms based on the STM32F405. It is meant as a platform for developing and testing sensorless motor control firmware (6-step / BEMF and beyond).

| Assembled board (rev 0.1) | Layout: top copper, bottom copper, silkscreen |
|---|---|
| ![Assembled PhaseDrive ESC, rev 0.1](docs/images/photo-top.jpg) | ![PhaseDrive ESC layout in KiCad: top and bottom copper with silkscreen](docs/images/layout-top.jpg) |

## Features

| | |
|---|---|
| **Input** | Designed for 4S LiPo (14.8 V nominal, 16.8 V max) |
| **Power stage** | 3 half-bridges, 6× Vishay SiR182DP (60 V N-MOSFET, PowerPAK SO-8) |
| **Gate drivers** | 3× Infineon 2EDL8034 half-bridge drivers, 10 V gate drive |
| **Current sensing** | 1 mΩ low-side shunt + TI INA180A3 (gain 100) on every phase |
| **Voltage sensing** | All three phase voltages (for BEMF) plus bus voltage, via dividers to the ADC |
| **MCU** | STM32F405RGT6 (Cortex-M4F, 168 MHz), 16 MHz crystal |
| **Power supplies** | 2× TI TPS62932 bucks: 10 V for the gate drivers, 3.3 V for the logic |
| **Interfaces** | SPI on a JST GH 5-pin connector, SWD on a Tag-Connect TC2030 footprint |
| **Power connectors** | Faston tabs (TE 2376591-2) for battery and motor phases |
| **Indicators** | LEDs for the 10 V rail, the 3.3 V rail, and one MCU status LED |
| **PCB** | 75 × 75 mm, 4 layers (two internal GND planes), 1 oz copper, 1.6 mm. M3 mounting holes |

## Tests

The board has been tested with experimental firmware that implements sensorless 6-step motor control: open-loop startup, then closed-loop commutation from BEMF zero-crossings.

- **Tested:** unloaded EMAX ECO II 1700 KV motor at 15 V, stable from ~2000 to ~15400 rpm (25 % throttle).
- **Not tested:** throttle control via SPI, motor under load.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/capture-closed-loop-dark.svg">
  <img alt="Debug capture, closed loop at 10 % throttle: phase voltages, low-side currents and back-EMF over 2.7 ms" src="docs/images/capture-closed-loop-light.svg">
</picture>

Closed loop at 10 % throttle (~46000 eRPM ≈ 6600 rpm). Phase voltages, low-side currents and back-EMF with detected zero-crossings. Data captured from the MCU's RAM via SWD.

## Hardware design files

The schematic is available as a PDF in [`docs/schematic.pdf`](docs/schematic.pdf). The KiCad project is [`hardware/STM32_ESC_EVAL_BOARD.kicad_pro`](hardware/STM32_ESC_EVAL_BOARD.kicad_pro) and needs **KiCad 10 or newer**.

Third-party 3D models (STEP) are **not** included, because their licenses don't allow redistributing them. Without them, those parts don't show up in the 3D viewer. To add them, download the models from the manufacturer or SnapMagic / Ultra Librarian and save them in `hardware/3d_models/` with these file names:

| Part | Expected file |
|---|---|
| Vishay SiR182DP-T1-RE3 | `SIR182DP-T1-RE3.stp` |
| Infineon 2EDL8034F5BXUMA1 | `2EDL8034F5BXUMA1.stp` |
| TI TPS62932DRLR (SOT-583) | `DRL0008A.stp` |
| Nichicon RHS1V101MCN1GS | `cap100u8p3x8p3x9.stp` |
| Murata DEM8045Z-180M=P3 | `DEM8045Z-180M=P3.STEP` |
| Würth 7447773047 | `WE-PD_7345P.stp` |
| Vishay WSK12161L000FEA | `WSK12161L000FEA.step` |
| TE 2376591-2 (Faston) | `faston_connector_2376591-2.stp` |
| JST SM05B-GHS-TB | `SM05B-GHS-TB_LF__SN_.step` |

## Manufacturing

The fabrication and assembly files are in [`manufacturing/rev0.1`](manufacturing/rev0.1): Gerbers, drill file, BOM and placement file. Rev 0.1 was ordered with these options:

| | |
|---|---|
| **Stack-up** | 4 layers, 1.6 mm, 1 oz copper on all layers |
| **Material** | FR-4, Tg 150 |
| **Min. track / spacing** | 6 / 6 mil |
| **Min. hole** | 0.3 mm (vias), tented |
| **Surface finish** | ENIG |
| **Solder mask / silkscreen** | Matte black / white |
| **Assembly** | Top side only, with stencil. The Faston tabs J103–J107 were not assembled; I soldered them on by hand. |

## Known issues

- **Missing hardware overcurrent protection.** The current-sense outputs only go to the ADC, so overcurrent protection depends on the firmware.
- **Missing gate-source pulldowns on the MOSFETs.** Gates are floating until the 10 V rail is up.
- **Limited current sensing.** Current sensing is clipped at about 33 A (1 mΩ × gain 100 gives 0.1 V / A). It's also unidirectional, which is good enough for 6-step but not for FOC.
- **Analog filtering too aggressive.**
Low-pass filters at about 4.8 kHz on the current outputs and 5.8 kHz on the phase-voltage dividers are too slow for cycle-by-cycle overcurrent protection and for FOC current sampling.

## License

The hardware design in this repository is licensed under the **CERN Open Hardware Licence Version 2 - Permissive** ([CERN-OHL-P-2.0](LICENSE)).

Footprints and symbols for some third-party parts were obtained from SnapMagic, Ultra Librarian and part manufacturers. They are included only as part of this design and remain the property of their respective owners.
