# Outstanding research

1. Confirm the recovered device's boot-image readback, active slot, running kernel, root mount and SSH/display status. Audit exact boot-image construction, kernel source revision and board-specific patch provenance.
2. Document panel timing, initialization, touch coordinate mapping and safe power sequencing.
3. Qualify Wi-Fi/Bluetooth stability and firmware compatibility.
4. Validate sensor readings, interrupts, calibration and wake behavior.
5. Verify camera streaming, Venus decode/encode, supported formats, sustained multimedia operation and buffer handling.
6. Confirm speaker amplifier, microphone routing, DSP lifecycle and audio quality.
7. Measure controlled power consumption, idle behavior, RTC accuracy and suspend/resume reliability.
8. Produce a reproducible build and independently verified recovery procedure before any installable release.

Re-run the earlier R19 functional tests on the recovered candidate before declaring feature parity. Keep build/image validation separate from device-level validation.
