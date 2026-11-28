# Debian Porting Research

## Objective

Run Debian ARM64 on the SD-X501F while eventually restoring the device's hardware functionality.

## Components

- Linux ARM64 kernel
- SD-X501F device-tree support
- Ubuntu-derived Linux boot filesystem
- extlinux configuration
- Diagnostic initramfs
- USB ACM console
- Debian root filesystem
- switch_root and systemd

## Research observations

Earlier diagnostic records were reported to show Debian startup progress on hardware. The display remained black, and a stable interactive Debian session was not established.

Virtual switch_root and systemd checks do not prove physical-device functionality.

An R1 kernel build was reported completed and checked offline on 2026-11-27. Successful operation of that revision on the physical device remains unverified.

## Outstanding validation

- Reliable login and console
- Display and touchscreen
- Wireless networking
- Audio and microphones
- Power management
- Long-term stability
- Fully reproducible build and installation