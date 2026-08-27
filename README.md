# Agam MegH7 firmware binaries

Built firmware for the **Agam MegH7 v1.2** flight controller (STM32H743).

> [!WARNING]
> These builds have **not been tested on hardware**. They are produced from
> branches that are still under review and have not been merged upstream.

## Contents

| Firmware | File | Built from |
|---|---|---|
| PX4 | `px4/agam-robotics_megh7_default.px4` | [agam-robotics/PX4-Autopilot@`08c33cae57`](https://github.com/agam-robotics/PX4-Autopilot/tree/prod-megh7-px4) |
| PX4 bootloader | `px4/agam-robotics_megh7_bootloader.bin` | same |
| ArduPilot | `ardupilot/arducopter.apj`, `ardupilot/arducopter.bin` | [agam-robotics/ardupilot@`e0d7fe6c0d`](https://github.com/agam-robotics/ardupilot/tree/prod-megh7-ardupilot) |
| ArduPilot bootloader | `ardupilot/Agam_MegH7_bl.bin` | same |
| Betaflight | `betaflight/betaflight_2026.12.0-alpha_STM32H743_AGAM_MEGH7.hex` | config [agam-robotics/config@`8ebf02c`](https://github.com/agam-robotics/config/tree/prod-megh7-betaflight), betaflight@`68cebfb89` |

## Flashing

- **PX4** — flash the bootloader first with STM32CubeProgrammer or another DFU
  utility, then load the `.px4` from QGroundControl.
- **ArduPilot** — flash `Agam_MegH7_bl.bin` over DFU, then load the `.apj`
  from a ground station. The bootloader also listens on the `T4`/`R4` pads.
- **Betaflight** — load the `.hex` from the Betaflight Configurator.

PX4 and ArduPilot share board ID **1940**, so their bootloaders will only
accept firmware built for this board.

## Source branches

Each firmware is built from a `prod-megh7-*` branch:

- PX4: `agam-robotics/PX4-Autopilot` → `prod-megh7-px4`
- ArduPilot: `agam-robotics/ardupilot` → `prod-megh7-ardupilot`
- Betaflight config: `agam-robotics/config` → `prod-megh7-betaflight`
