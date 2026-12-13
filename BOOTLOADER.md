# Boot environment

The early research investigated lk2nd-based Linux boot. The working R19 baseline retains the original Lenovo bootloader and does not require lk2nd, according to the development records. It uses a custom boot image in the existing `boot_b` partition (32 MiB), incorporating an R88-derived startup stub, the R19 Linux kernel, an M10-specific device tree and initramfs.

Conceptual sequence (not a verified binary layout):

```
Lenovo bootloader
  -> boot_b (custom 32 MiB image)
     -> R88-derived startup stub / Linux kernel / DTB / initramfs
  -> eMMC-backed OverlayFS (R19 baseline)
  -> Debian 13 ARM64
  -> systemd
```

The operating system and running kernel were verified on hardware. The R19 development record reports a successful B-slot boot and boot-success registration. The original image header, exact component placement, load addresses, authentication details and initramfs handoff have not been independently re-examined for this documentation snapshot. No claim is made about internal bootloader implementation or extlinux usage in the current environment.

## 13 December boot recovery

A newer kernel/root filesystem candidate initially encountered a black screen and unavailable SSH. A revised boot image was prepared with the earlier working M10 direct-boot structure as a reference. Separately, the ext4 root filesystem image was reconstructed from the existing build layout and passed offline filesystem and required-file checks. The maintainer subsequently reported a successful startup.

This is a reported recovery, not a fully qualified boot release. The exact boot image read back from the device, active slot, running kernel, root mount, console/display state and SSH availability after recovery have not yet been independently established. The precise change responsible for recovery has not been isolated. No new bootloader implementation or confirmed fix for every black-screen cause is claimed.

## Startup observation

A 10 December 2026 diagnostic of the R19 baseline recorded `systemd-analyze time`: kernel 34.950 s, userspace 21.887 s, total 56.837 s; graphical.target was reached 21.625 s into userspace. This excludes earlier bootloader time. It is one observation, not a performance guarantee.

No flashing instructions or boot images are provided. See [storage](STORAGE.md) for the observed root filesystem layout.
