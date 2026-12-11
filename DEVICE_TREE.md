# Device tree and controller topology

Selected properties from the live R19 device tree, 10 December 2026. Paths and compatibles are reported as observed; this is not a complete DTS or a source patch.

Root compatible list: `lenovo,sd-x501f`, `qcom,apq8053`, `qcom,msm8953`.

| Node (abbreviated) | Compatible / role | Status |
|---|---|---|
| `/soc@0/pinctrl@1000000` | `qcom,msm8953-pinctrl` | GPIO controller |
| `display-subsystem@1a00000/display-controller@1a01000` | `qcom,msm8953-mdp5`, `qcom,mdp5` | Bound to msm_dpu |
| `display-subsystem@1a00000/dsi@1a94000` | `qcom,msm8953-dsi-ctrl`, `qcom,mdss-dsi-ctrl` | okay |
| `display-subsystem@1a00000/dsi@1a96000` | same DSI compatible | disabled |
| `dsi@1a94000/panel@0` | `lenovo,sd-x501f-kd101n89-jd9365` | okay |
| `i2c@78b7000/touchscreen@14` | `goodix,gt9xx` | Bound |
| `mmc@7824900` | `qcom,msm8953-sdhci`, `qcom,sdhci-msm-v4` | okay |
| `mmc@7864900` | same SDHCI compatible | okay |
| `mmc@7864900/wifi@1` | `qcom,ath10k` | Bound |
| `serial@7aef000/bluetooth` | `qcom-qca9379-bt`, `qcom,qca6174-bt` | DT present |
| `camss@1b00020` | `qcom,msm8953-camss` | Bound |
| `cci@1b0c000/i2c-bus@0/camera@37` | `samsung,s5kc505a` | Bound |
| `venus@1d00000` | Qualcomm Venus controller | Bound |
| `sound-card@c051000` | `qcom,msm8953-qdsp6-sndcard` | ALSA card present |
| `/i2c-sensors/accelerometer@18` | `bosch,bma253` | Bound |
| `/i2c-sensors/light-sensor@51` | `vishay,vcnl4200` | Bound |

Except where absolute paths are shown, nodes belong to the SoC subtree or the indicated parent. See [GPIO](GPIO_PINCTRL.md) and [power](POWER_MANAGEMENT.md) for board-specific dependencies. Numeric phandles are intentionally omitted because they can change between DT builds.
