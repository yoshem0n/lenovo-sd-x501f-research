# Wireless

## Wi-Fi

| Property | Observation |
|---|---|
| Chip identification in driver log | QCA9379 hw1.0 SDIO |
| SDIO vendor/device | 0x0271 / 0x0801 |
| Linux driver | ath10k_sdio |
| Device tree controller | `mmc@7864900/wifi@1` |
| Compatible | `qcom,ath10k` |
| Runtime interface | wlan0, operstate up |
| Power nodes | `wlan-3v3-regulator`, `wlan-sdio-pwrseq` |
| Power control | TLMM GPIO 77; SDIO reset GPIO 75 |
| Network management in diagnostic | wpa_supplicant and systemd-networkd services |

## Bluetooth

DT node `serial@7aef000/bluetooth` declares `qcom-qca9379-bt` and `qcom,qca6174-bt`. UART HCI and enable GPIO 76 are part of the observed configuration. Bluetooth service presence is not proof of successful pairing or audio streaming.

Firmware and calibration provenance, RF behavior, throughput, reconnection, coexistence and suspend/resume behavior require separate verification. No network identifiers, firmware blobs or private network settings are included.

## Earlier functional observations

The 7 December handover reports successful Wi-Fi connection, SSH access and a resume test, with timeout warnings (`-110`) still observed. Bluetooth UART initialization, controller power-on and scanning were also reported. A Bluetooth HCI timeout after resume was followed by controller reset and reinitialization in one trial. Peer communication, pairing, reconnection and sustained operation remain unqualified. These tests apply to the earlier R19 environment, not the newer boot candidate.
