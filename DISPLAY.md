# Display, touch and GPU

Early Linux research encountered a black screen. The current environment has demonstrated LCD output and touch input. The individual changes that resolved the early issue have not been fully isolated for publication.

## Display

| Property | Observed value |
|---|---|
| Panel compatible | `lenovo,sd-x501f-kd101n89-jd9365` |
| Panel/controller identifiers | KD101N89 / JD9365, from DT compatible |
| Native mode | 800 × 1280 |
| Landscape logical resolution | 1280 × 800 (reported) |
| Active DSI controller | `dsi@1a94000` |
| DRM connector | DSI-1, connected and enabled |
| Display driver | msm_dpu |
| Framebuffer | msmdrmfb, 32 bpp, stride 3200 bytes |
| Backlight | Qualcomm WLED; max_brightness 4095 |
| Touch | Goodix-TS, `goodix,gt9xx`, I2C 1-0014 |

See [GPIO](GPIO_PINCTRL.md) for reset/enable/interrupts and [power](POWER_MANAGEMENT.md) for supply dependencies.

## Hardware rendering

A 9 December hardware rendering test was recorded in the development handover: EGL 1.5, GL_VENDOR `freedreno`, GL_RENDERER `FD506`, OpenGL ES 3.1 Mesa 26.3.0; red pixel readback RGBA 255,0,0,255 and result `ADRENO_HARDWARE_DRAW_PASS`. This is a reported functional result, not a newly executed test. DRM nodes `/dev/dri/card0` and `/dev/dri/renderD128` were also observed.

GPU devfreq uses `simple_ondemand`. Supported frequencies at the diagnostic snapshot: 19.2, 133.3, 216, 320, 400, 510, 560 and 650 MHz. Maximum 650 MHz. See [power](POWER_MANAGEMENT.md).

Rotation has been exercised in development. Touch latency, rotation reliability, refresh timing, panel initialization command sequence, complete backlight/panel power-off and sustained GPU performance remain to be validated. Vulkan is not claimed.

## Earlier R19 functional tests

The 7 December handover records display blanking and restoration, brightness restoration, and panel regulator usage changes during display power control. These are functional observations, not electrical measurements. Goodix input registration was reported at 2.642 s and 3.215 s in two trials, compared with earlier initialization around 18 s; these are driver-registration times, not total boot times. Touch operation after resume was reported in three tests. Configuration-file warnings and long-term touch/rotation reliability remain open.

The 13 December boot candidate has not been qualified against these display, input or GPU results.
