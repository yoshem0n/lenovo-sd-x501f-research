# Verification status

Evidence categories: **Observed** = direct runtime diagnostic; **Reported test** = prior development test recorded in the handover; **Pending** = not qualified. **Offline test** = image/build validation without device execution. One snapshot is not a production certification. The following R19 results are historical, and do not automatically carry over to a newer kernel or root filesystem.

| Area | Result | Evidence category |
|---|---|---|
| Debian 13 ARM64 / R19 / systemd | Running | Observed |
| OverlayFS and zram | Mounted / configured | Observed |
| Display DSI-1 native mode | Connected, enabled | Observed |
| LCD output and touch | Functional | Reported test |
| Adreno hardware rendering | Pass, pixel readback | Reported test |
| Wi-Fi | Interface up; earlier connection and SSH | Observed / reported test |
| Bluetooth | DT/service present; earlier scan | Observed / reported test; pairing pending |
| BMA253 / VCNL4200 | IIO enumeration | Observed |
| Camera | Sensor and CAMSS bound | Observed |
| Camera start/stop / RAW10 | Initial test; five-frame capture reported | Reported test |
| Venus encoder and decoder | Registered | Observed |
| RTSP low-quality playback | Played | Reported test |
| ALSA card and PCM | Registered | Observed |
| Speaker and microphone | Basic playback and recording | Reported test |
| s2idle | Exposed; earlier limited resume tests reported | Observed / reported test |
| Deep suspend | Not exposed | Observed |
| Hardware video codec functional tests | Earlier limited 24-frame H.264 test | Reported test; full encode/decode qualification pending |
| Full audio qualification | Pending | Pending |
| RTC | Relative alarm wake reported; absolute clock issue | Reported test; accuracy pending |
| Full power measurements | Pending | Pending |
| Reproducible build and recovery | Pending | Pending |

## 13 December candidate

| Area | Result | Evidence category |
|---|---|---|
| Ext4 root image reconstruction | Completed; read-only consistency check passed | Offline test |
| Required root-image files | Present in image inspection | Offline test |
| Startup recovery | Success reported by maintainer | Reported test |
| Running kernel, slot and boot-image readback | Not independently confirmed | Pending |
| Root mount, SSH, LCD and peripheral regressions | Not independently confirmed | Pending |

Evidence basis: sanitized findings from 8 December runtime inventory and 10 December deep hardware and follow-up device-tree diagnostics, plus recorded earlier functional tests (including the 7 December handover) and the 13 December recovery handover. Raw logs are withheld for privacy. The exact original boot-image and kernel-source revisions have not been independently audited. See linked subsystem pages for limits.
