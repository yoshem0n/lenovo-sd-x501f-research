# Black-Screen Investigation

## Observed symptom

The SD-X501F display remained black during previous boot experiments.

A black screen does not independently establish whether the kernel or Debian userspace has stopped.

## Candidate causes

| Area | Investigation |
| --- | --- |
| MIPI-DSI | Panel initialization commands |
| Panel power | Regulators and reset sequence |
| Backlight | GPIO, PWM or regulator control |
| Device tree | Panel and power configuration |
| DRM | Driver binding and display pipeline |
| Framebuffer | Mode setting and handoff |
| Kernel | Probe errors and module dependencies |

## Evidence distinction

**Hardware observation:** Black screen during boot experiments.

**Offline evidence:** Display-related kernel build artifacts were reported.

**Hypotheses:** Incorrect panel initialization, power sequencing, backlight control or DRM integration.

**Not established:** A verified root cause or a working display fix.

Further investigation should prioritize existing logs and read-only inspection.