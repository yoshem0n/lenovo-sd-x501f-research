# Hardware inventory

The following inventory combines runtime diagnostics from 8 and 10 December 2026 with development records. Device tree identifiers are software descriptions; they are not substitutes for physical board inspection.

| Component | Identification |
|---|---|
| Model | Lenovo Smart Display M10, SD-X501F |
| SoC | Qualcomm APQ8053 (MSM8953 family), SoC ID 304, revision 1.1 |
| DT model board designation | 0x01010520 (from DT model string) |
| CPU | 8 Cortex-A53 cores, AArch64 |
| CPU frequency policy | 652.8–1804.8 MHz |
| RAM | 2 GB class; 1,981,628 KiB MemTotal in diagnostic |
| Storage | 4 GB class eMMC (development inventory); root backing filesystem 3.2 GiB |
| GPU | Adreno 506 / FD506 |
| LCD | 10.1-inch class, 800 × 1280 native mode |
| Panel DT identifier | KD101N89 / JD9365 |
| Touch | Goodix GT9xx; GT9111 reported in development inventory |
| Wireless | QCA9379 hw1.0 SDIO; Qualcomm UART Bluetooth |
| Camera | S5KC505A, Qualcomm CAMSS |
| Video codec | Qualcomm Venus |
| Accelerometer | Bosch BMA253 |
| Light/proximity | Vishay VCNL4200 |
| Audio | Qualcomm QDSP6 / MSM8916 codec stack |

See [device tree](DEVICE_TREE.md), [GPIO](GPIO_PINCTRL.md), [display](DISPLAY.md), [wireless](WIRELESS.md), [audio](AUDIO.md), [sensors](SENSORS.md) and [multimedia](MULTIMEDIA.md) for details. Device binding does not imply complete feature support.
