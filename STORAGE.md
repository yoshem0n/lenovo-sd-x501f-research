# Storage and OverlayFS

The 8 December 2026 runtime diagnostic reported `/dev/mmcblk0p30` mounted at `/.m10-store` with a 3.2 GiB filesystem, 573 MiB used and 2.6 GiB available (rounded display values). The root mount was a read/write OverlayFS.

| Overlay property | Observed value |
|---|---|
| lowerdir | `/store/os` |
| upperdir | `/store/state/upper` |
| workdir | `/store/state/work` |
| Mount options | rw, relatime |

The lower layer provides the base OS; modifications and new files normally reside in the upper layer. OverlayFS is not a guarantee of reduced eMMC wear and does not by itself make changes temporary. Persistence depends on the backing store and boot policy. `/run` and `/tmp` were tmpfs in the diagnostic. Swap was `/dev/zram0`, approximately 967 MiB, unused at the snapshot.

The complete GPT and partition boot selection, eMMC manufacturer and endurance, filesystem metadata and clean recovery behavior are not established by the reviewed evidence. No partition dumps or write commands are published.
