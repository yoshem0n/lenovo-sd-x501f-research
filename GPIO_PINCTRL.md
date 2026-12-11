# GPIO, pinctrl and interrupts

Decoded from the active device tree. The controller is `/soc@0/pinctrl@1000000` (`qcom,msm8953-pinctrl`). Numbers are controller-relative GPIO offsets, not global Linux GPIO numbers or physical connector pins.

| Function | DT property | GPIO | Flags / IRQ type (raw cell) |
|---|---|---:|---:|
| Panel reset | reset-gpios | 61 | 1 |
| Panel enable | enable-gpios | 95 | 0 |
| Panel AVDD switch | gpio | 100 | 0 |
| Touch reset | reset-gpios | 64 | 0 |
| Touch interrupt GPIO | irq-gpios | 65 | 0 |
| Touch IRQ | interrupts-extended | 65 | 2 |
| Camera reset | reset-gpios | 40 | 1 |
| Camera AVDD switch | gpio | 119 | 0 |
| Camera DVDD switch | gpio | 118 | 0 |
| WLAN power regulator | gpio | 77 | 0 |
| WLAN SDIO reset | reset-gpios | 75 | 1 |
| Bluetooth enable | enable-gpios | 76 | 0 |
| Sensor bus SDA | sda-gpios | 6 | 6 |
| Sensor bus SCL | scl-gpios | 7 | 6 |
| Accelerometer IRQ | interrupts | 42 | 1 |
| Light/proximity IRQ | interrupts | 43 | 1 |

GPIO flags and interrupt-type cells are distinct fields. Raw values above preserve the observed DT encoding; interpretation must use the relevant binding and driver. Touch declares `wakeup-source`. Panel pinctrl states include `default` and `sleep`.

This table is a comparison reference only. It does not establish the electrical wiring, safe drive levels, timing requirements or power sequencing. Do not apply GPIO writes based solely on this table.
