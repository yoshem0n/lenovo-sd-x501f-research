# Boot environment

The early research investigated lk2nd-based Linux boot. The current development environment does not use lk2nd, according to the maintainer's confirmation. It retains the existing Lenovo bootloader and uses the M10 R88 boot environment, R19 kernel, M10 device tree and initramfs.

Conceptual sequence (not a verified binary layout):

```
Lenovo bootloader
  -> M10 BOOT R88
  -> Linux kernel R19 / M10 device tree / initramfs
  -> Debian 13 ARM64 root filesystem
  -> systemd
```

The operating system and running kernel were verified on hardware. The exact R88 image header, load addresses, partition selection and initramfs implementation have not been independently re-examined for this documentation snapshot. No claim is made about internal bootloader implementation or extlinux usage in the current environment.

## Startup observation

A 10 December 2026 diagnostic recorded `systemd-analyze time`: kernel 34.950 s, userspace 21.887 s, total 56.837 s; graphical.target was reached 21.625 s into userspace. This excludes earlier bootloader time. It is one observation, not a performance guarantee.

No flashing instructions or boot images are provided. See [storage](STORAGE.md) for the observed root filesystem layout.
