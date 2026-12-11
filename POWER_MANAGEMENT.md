# Power management

## CPU and GPU

| Control | 10 December diagnostic |
|---|---|
| CPU policy | policy0, all eight cores |
| CPU governor | schedutil |
| CPU frequencies (MHz) | 652.8, 844.8, 1036.8, 1228.8, 1420.8, 1612.8, 1804.8 |
| CPU idle states | WFI and `cpu-power-colla` (reported name) |
| GPU governor | simple_ondemand |
| GPU frequencies (MHz) | 19.2, 133.3, 216, 320, 400, 510, 560, 650 |
| System sleep modes | freeze, mem, disk exposed |
| mem_sleep | [s2idle] only |
| Suspend successes in snapshot | 0 |

A listed state does not establish working suspend, hibernation or reliable resume. Deep suspend was not exposed in this environment.

## Selected regulator dependencies

Resolved from live DT supply phandles; these are logical dependencies, not measured rail voltages or a verified schematic.

| Consumer | DT supply | Provider node |
|---|---|---|
| Panel | avdd | panel-avdd-regulator |
| Panel | vsp | PMIC labibb/lab |
| Panel | vsn | PMIC labibb/ibb |
| Touch | VDDIO | RPM regulators/l6 |
| Touch | AVDD28 | RPM regulators/l10 |
| Camera | vdda | cam-avdd-regulator |
| Camera | vddd | cam-dvdd-regulator |
| Camera | vddio | RPM regulators/l6 |
| Camera | m10-vddd-parent | RPM regulators/l2 |
| BMA253 | vdd | RPM regulators/l10 |
| BMA253 | vddio | RPM regulators/l6 |

Panel AVDD and WLAN power regulators reference vph-pwr-regulator. See [GPIO](GPIO_PINCTRL.md) for enable lines. Voltage, sequencing and OPP adjustments must be verified before changes.

## Remaining work

Measure power at the input under controlled idle, display-off, network, multimedia and suspend conditions. Check runtime PM, clocks, DSP release, RTC behavior and resume. No wattage or battery-life figures are claimed. Reduce unnecessary storage writes and background processing without compromising persistent state.
