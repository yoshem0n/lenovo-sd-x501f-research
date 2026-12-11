# Lenovo Smart Display SD-X501F — Linux Research

Technical research on running Debian GNU/Linux on the Lenovo Smart Display M10 (SD-X501F), including the board-specific boot environment, Linux device tree, display, graphics, peripherals and power management.

## Research snapshot

December 2026. Debian 13 ARM64 has been booted on the device. LCD output, touch input and Adreno hardware rendering have been demonstrated. Camera and video codec drivers are present; complete multimedia and power-management qualification remains open.

| Area | Status |
|---|---|
| Debian 13 / systemd | Running on hardware |
| M10 boot environment | R88 development baseline |
| Linux kernel | `7.3.6-m10kore3-zram-lite-r19` |
| LCD and touch | Functional tests reported |
| Adreno 506 | Hardware rendering test passed |
| Wi-Fi | SDIO driver bound; interface up |
| Camera and Venus | Drivers bound; limited functional testing |
| Suspend | s2idle exposed; suspend/resume qualification pending |

## Documentation

| Document | Contents |
|---|---|
| [BOOTLOADER](BOOTLOADER.md) | Boot architecture and limits |
| [DEBIAN_PORTING](DEBIAN_PORTING.md) | OS and kernel baseline |
| [HARDWARE](HARDWARE.md) | Board inventory |
| [DEVICE_TREE](DEVICE_TREE.md) | Compatible strings and controller topology |
| [GPIO_PINCTRL](GPIO_PINCTRL.md) | GPIO and interrupt assignments |
| [DISPLAY](DISPLAY.md) | Panel, touch, graphics |
| [WIRELESS](WIRELESS.md) | Wi-Fi and Bluetooth |
| [AUDIO](AUDIO.md) | ALSA and DSP topology |
| [SENSORS](SENSORS.md) | IIO peripherals |
| [MULTIMEDIA](MULTIMEDIA.md) | CAMSS, Venus and RTSP |
| [POWER_MANAGEMENT](POWER_MANAGEMENT.md) | Regulators, frequency and suspend |
| [STORAGE](STORAGE.md) | eMMC and OverlayFS |
| [STATUS](STATUS.md) | Evidence and verification matrix |
| [CHANGELOG](CHANGELOG.md) | Research milestones |
| [ROADMAP](ROADMAP.md) | Outstanding validation |
| [CREDITS](CREDITS.md) | Technical references and provenance |

This is documentation, not an installable distribution. Device-specific identifiers, private configuration, firmware and raw diagnostic captures are not distributed here. Observations describe one development unit and are not a guarantee for every hardware revision.
