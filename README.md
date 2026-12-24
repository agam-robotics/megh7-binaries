# Agam MegH7 firmware binaries

Built firmware for the **Agam MegH7 v1.2** flight controller (STM32H743).

> [!WARNING]
> PX4 and ArduPilot support is merged upstream, and both builds have been tested
> on a MegH7 v1.2. Betaflight and INAV are built from branches still under
> review, not merged upstream, and have **not been tested on hardware**.

## Documentation

- PX4: [Agam MegH7 — PX4 Guide](https://docs.px4.io/main/en/flight_controller/agam_megh7)
- ArduPilot: [Agam_MegH7 hwdef README](https://github.com/ArduPilot/ardupilot/blob/master/libraries/AP_HAL_ChibiOS/hwdef/Agam_MegH7/README.md)

## Contents

| Firmware | File | Built from |
|---|---|---|
| PX4 | `px4/agam_megh7_default.px4`, `px4/agam_megh7_default_0x08020000.bin` | [agam-robotics/PX4-Autopilot@`f2a37e98b7`](https://github.com/agam-robotics/PX4-Autopilot/tree/prod-megh7-px4) |
| PX4 bootloader | `px4/agam_megh7_bootloader_0x08000000.bin` | same |
| ArduPilot | `ardupilot/arducopter.apj`, `ardupilot/arducopter_0x08020000.bin` | [agam-robotics/ardupilot@`a46a5038a8`](https://github.com/agam-robotics/ardupilot/tree/prod-megh7-ardupilot) |
| ArduPilot bootloader | `ardupilot/Agam_MegH7_bl_0x08000000.bin` | same |
| ArduPilot bootloader + app | `ardupilot/arducopter_with_bl.hex` and `..._with_bl_0x08000000.bin` | same |
| Betaflight | `betaflight/betaflight_2026.12.0-alpha_STM32H743_AGAM_MEGH7.hex` and `..._0x08000000.bin` | config [agam-robotics/config@`cd7d0ca`](https://github.com/agam-robotics/config/tree/prod-megh7-betaflight), betaflight@`68cebfb89` |
| INAV | `inav/inav_9.1.0_AGAM_MegH7.hex` and `..._0x08000000.bin` | [agam-robotics/inav@`39800f570`](https://github.com/agam-robotics/inav/tree/prod-megh7-inav) |
| INAV (**experimental**) | `inav/experimental/inav_10.0.0_AGAM_MegH7.hex` and `..._0x08000000.bin` | [agam-robotics/inav@`e9d228680`](https://github.com/agam-robotics/inav/tree/fix/dshot-dmar-dma-ram) |

> [!NOTE]
> The PX4 build drives only the first LED of a WS2812 strip on `B/LD`, as the
> status LED.

> [!CAUTION]
> The experimental INAV build is **not tested on hardware**. Bench test with
> props off. It moves the DShot burst buffer to `DMA_RAM`, so DMA no longer
> sends stale motor frames, and adds DroneCAN. The 9.1.0 build does not have
> the DShot fix.

### Raw binaries and flash addresses

Every raw `.bin` is suffixed with the address it must be flashed at. Nothing
in the name is guesswork — it is the load address the image was linked for,
and flashing at any other offset will not boot.

| Address | What lives there |
|---|---|
| `0x08000000` | start of flash — bootloaders, and the Betaflight/INAV images, which have no separate bootloader |
| `0x08020000` | 128 KB into flash — the ArduPilot and PX4 applications, each on its own above its bootloader |

`arducopter_with_bl_0x08000000.bin` is the combined image: bootloader at
`0x08000000`, `0xFF` padding, then the application at `0x08020000`. Flash it
in one shot at `0x08000000` on a blank board instead of flashing the
bootloader and application separately.

The `.bin` files were produced from the `.hex` with:

```sh
arm-none-eabi-objcopy -I ihex -O binary --gap-fill 0xFF in.hex out.bin
```

`--gap-fill 0xFF` matters: the images have a gap where the config region sits,
and 0xFF leaves it in the erased state rather than writing zeros over it.

`.apj` and `.px4` are bootloader upload containers, not raw flash images, so
they carry no address.

## Flashing

- **PX4** — flash the bootloader first with STM32CubeProgrammer or another DFU
  utility, then load the `.px4` from QGroundControl.
- **ArduPilot** — flash `Agam_MegH7_bl_0x08000000.bin` over DFU, then load the
  `.apj` from a ground station. The bootloader also listens on the `T4`/`R4`
  pads. To bring up a blank board in one step, flash
  `arducopter_with_bl_0x08000000.bin` at `0x08000000` instead.
  `arducopter_0x08020000.bin` is the application on its own, for flashing over
  an already-present bootloader.
- **Betaflight** — load the `.hex` from the Betaflight Configurator, or flash
  the `.bin` at `0x08000000` over DFU.
- **INAV** — load the `.hex` from the INAV Configurator, or flash the `.bin` at
  `0x08000000` over DFU.

PX4 and ArduPilot share board ID **1940**, so their bootloaders will only
accept firmware built for this board.

## Source branches

Each firmware is built from a `prod-megh7-*` branch:

- PX4: `agam-robotics/PX4-Autopilot` → `prod-megh7-px4`
- ArduPilot: `agam-robotics/ardupilot` → `prod-megh7-ardupilot`
- Betaflight config: `agam-robotics/config` → `prod-megh7-betaflight`
- INAV: `agam-robotics/inav` → `prod-megh7-inav`
- INAV experimental: `agam-robotics/inav` → `fix/dshot-dmar-dma-ram`
