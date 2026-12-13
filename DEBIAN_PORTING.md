# Debian porting

| Component | Observed baseline |
|---|---|
| Distribution | Debian GNU/Linux 13 (trixie), 13.8 at diagnostic time |
| Architecture | AArch64 |
| Kernel | `7.3.6-m10kore3-zram-lite-r19` |
| Kernel build flags | SMP, PREEMPT |
| Init | systemd |
| Package management | APT / dpkg |
| Root filesystem | OverlayFS over eMMC |
| Swap | zram, approximately 967 MiB |
| Graphics | DRM/KMS, Mesa Freedreno |
| Audio | ALSA |
| Video | V4L2 and media controller |

Board-specific work covers display initialization, touch, device tree integration, clock and regulator dependencies, peripheral binding and power management. The full kernel patch series, exact source revision and reproducible build configuration have not been audited for publication. A running version string does not establish an upstream kernel release or mainline support.

The port remains a research environment. A repeatable installation/recovery procedure and end-to-end image build remain validation goals.

## 13 December development candidate

A subsequent Linux 7.3.6-based build and an ext4 root filesystem candidate have been prepared. The root image was reconstructed from the saved build layout; its offline filesystem consistency and required-file checks passed. The image includes Debian systemd, a matching candidate kernel-module directory and early root/overlay support files.

A startup recovery was reported after boot and root-image changes. The exact running kernel, root-mount configuration, effective swap policy, module ABI and peripheral behavior must still be checked on the recovered unit. The table above remains the observed R19 baseline, not a description of the new runtime. The name of an image or partition is not evidence of the running operating system.
