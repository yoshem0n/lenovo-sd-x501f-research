# Lenovo Smart Display SD-X501F — Linux Research

Technical research on running Debian GNU/Linux on the Lenovo Smart Display M10 (SD-X501F), including the board-specific boot environment, Linux device tree, display, graphics, peripherals and power management.

## Related development

Ongoing Debian port development is moving to a separate M10-specific fork of [ThinkSmart View Debian](https://github.com/m0s4ik/thinksmart-view-debian): [lenovo-sd-x501f-debian](https://github.com/yoshem0n/lenovo-sd-x501f-debian).

This repository remains focused on M10 hardware research, boot architecture and device validation. The new integration is still under development.

## Research snapshot

Updated 13 December 2026. Debian 13 ARM64 has been booted on the device. The R19 hardware baseline includes LCD output, touch input, Adreno hardware rendering and limited audio, camera, video and suspend/resume tests. A subsequent boot recovery was reported on 13 December; the exact running image and full peripheral regression results remain to be confirmed. The baseline observations below do not establish support in the newer candidate.

| Area | Status |
|---|---|
| Debian 13 / systemd | Running on hardware |
| M10 boot environment | Original Lenovo bootloader; direct `boot_b` boot recorded for R19 |
| Linux kernel | `7.3.6-m10kore3-zram-lite-r19` |
| LCD and touch | Functional tests reported |
| Adreno 506 | Hardware rendering test passed |
| Wi-Fi | Connection and SSH reported; stability pending |
| Camera and Venus | RAW10 capture and limited H.264 test reported |
| Audio | Basic playback and recording reported |
| Suspend | Limited s2idle/resume tests reported; deep suspend unavailable in baseline |
| New boot candidate | Recovery reported 13 December; verification pending |

## Documentation

| Document | Contents |
|---|---|
| [BOOTLOADER](BOOTLOADER.md) | Direct boot architecture and recovery observations |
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
