<!-- boardrepo-badge:v1 -->
[![View on BoardRepo](https://boardrepo.com/badge/github.svg?v=2)](https://boardrepo.com/b/4eaacfa3-3731-4131-8c1c-0c41dc068011?ref=github-readme)
<!-- /boardrepo-badge:v1 -->

# VCU Pilot (STM32H563) - prototype

Prototype control board for the TUCN Racing Team solar car, designed in KiCad 10.
Not built and not tested: the software team decided to keep the existing Teensy-based controller,
so this repo is kept only as an archive of the schematic and PCB design.

## Contents

- `pilot.kicad_sch` and the sub-sheets (`MCU1`, `Power_Suply`, `Cruise_Control`, `Telemetrie_Ethernet`, `Conectori_CAN`, `Stlink_debugger`)
- `pilot.kicad_pcb` - 4-layer layout, about 147 x 89 mm

## What is on the board

- STM32H563ZIT6 with 25 MHz crystal
- 12 V input, 5 V module, AMS1117-3.3 for 3.3 V
- Ethernet: LAN8720A PHY + RJ45 with magnetics
- 2x CAN (FDCAN + SN65HVD230)
- BMS UART through an ADuM1201 isolator
- Throttle and brake analog inputs, cruise button
- Nextion, GPS (UART) and I2C connectors
- On-board STM32F103 debugger (Black Magic Probe) with USB-C

## Pin map

| Function | Pins |
|---|---|
| Ethernet RMII | PA1, PA2, PA5, PA7, PB15, PC1, PC4, PC5, PC10 |
| PHY clock (MCO1) / PHY reset | PA8 / PD10 |
| CAN1 / CAN2 | PA11, PA12 / PB12, PB13 |
| BMS UART7 | PF6 RX, PF7 TX |
| GPS UART5 | PD2 RX, PC12 TX |
| Nextion UART9 | PG0 RX, PG1 TX |
| I2C1 / I2C2 | PB6, PB7 / PF1, PF0 |
| ADC (throttle, brake) | PA0, PC0 |
| Cruise button | PE2 |
| SWD | PA13, PA14, NRST |

The PHY has no crystal: MCO1 (PA8) must output the 25 MHz HSE clock before Ethernet is initialized.

## Open

KiCad 10, open `pilot.kicad_pro`.
