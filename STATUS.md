# Verification status

Evidence categories: **Observed** = direct runtime diagnostic; **Reported test** = prior development test recorded in the handover; **Pending** = not qualified. One snapshot is not a production certification.

| Area | Result | Evidence category |
|---|---|---|
| Debian 13 ARM64 / R19 / systemd | Running | Observed |
| OverlayFS and zram | Mounted / configured | Observed |
| Display DSI-1 native mode | Connected, enabled | Observed |
| LCD output and touch | Functional | Reported test |
| Adreno hardware rendering | Pass, pixel readback | Reported test |
| Wi-Fi | Interface up, driver bound | Observed |
| Bluetooth | DT/service present | Observed / pairing pending |
| BMA253 / VCNL4200 | IIO enumeration | Observed |
| Camera | Sensor and CAMSS bound | Observed |
| Camera start/stop | Initial test | Reported test |
| Venus encoder and decoder | Registered | Observed |
| RTSP low-quality playback | Played | Reported test |
| ALSA card and PCM | Registered | Observed |
| s2idle | Exposed; success count zero in snapshot | Observed |
| Deep suspend | Not exposed | Observed |
| Hardware video codec functional tests | Pending | Pending |
| Full audio qualification | Pending | Pending |
| RTC accuracy and resume | Pending | Pending |
| Full power measurements | Pending | Pending |
| Reproducible build and recovery | Pending | Pending |

Evidence basis: sanitized findings from 8 December runtime inventory and 10 December deep hardware and follow-up device-tree diagnostics, plus recorded earlier functional tests. Raw logs are withheld for privacy. The exact original boot-image and kernel-source revisions have not been independently audited. See linked subsystem pages for limits.
