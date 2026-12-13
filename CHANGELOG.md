# Research milestones

## November 2026

Early hardware and Linux boot research, investigation of the black-screen problem and initial board adaptation.

## December 2026

- Debian 13 ARM64 running with the R19 development kernel and M10 boot baseline.
- LCD output and touch input demonstrated in development.
- 5 December: R19 direct-boot and Debian startup reported; original Lenovo bootloader retained.
- 6–7 December: limited speaker, microphone, camera, Wi-Fi, display, touch and suspend/resume tests recorded in development handovers.
- 8 December: runtime inventory recorded OverlayFS, V4L2 camera nodes and Venus codec registration.
- 9 December: Adreno FD506 hardware rendering test reported successful with EGL 1.5 / OpenGL ES 3.1.
- 10 December: hardware diagnostics captured live device tree, driver bindings, GPIO properties, frequency policies, ALSA and IIO information.
- 12 December: documentation consolidated into a hardware-focused research snapshot.
- 13 December: newer ext4 root image reconstructed and checked offline; boot recovery reported after a revised direct-boot setup. Exact running image and hardware regression status remain pending.

These are research milestones, not release or deployment guarantees.
