# Camera, Venus and network video

## Internal camera

Samsung S5KC505A is described by `samsung,s5kc505a` at CCI bus 0, address 0x37, under `cci@1b0c000`. The Linux I2C binding was `3-0037`, driver `s5kc505a`. CAMSS at `camss@1b00020` binds to qcom-camss. V4L2 media controller `/dev/media0` and the following capture nodes were observed:

| Node in diagnostic | VFE name |
|---|---|
| video0 | msm_vfe0_video0 |
| video1 | msm_vfe0_video1 |
| video2 | msm_vfe0_video2 |
| video3 | msm_vfe1_video0 |
| video4 | msm_vfe1_video1 |
| video5 | msm_vfe1_video2 |

CSIPHY and VFE RDI subdevices are registered. Camera startup/shutdown was reported in prior development testing; image quality, supported sensor modes, capture pipeline and sustained recording have not been independently validated for this snapshot.

## Venus video codec

`qcom-venus-encoder` and `qcom-venus-decoder` are registered via V4L2. Kernel modules include venus_core, venus_enc, venus_dec, v4l2_mem2mem and videobuf2_v4l2. The device numbers changed between diagnostics:

| Date | video6 | video7 |
|---|---|---|
| 8 Dec 2026 | encoder | decoder |
| 10 Dec 2026 | decoder | encoder |

Identify devices by their reported name/capabilities, not by a fixed node number. Registration does not establish functional H.264/H.265 encoding or decoding. The 10 December snapshot showed suspended runtime status for both Venus devices and the camera sensor; this is not proof of the entire power lifecycle.

## RTSP

Low-quality network video playback was reported in prior on-device testing. High-quality playback, codec selection, actual hardware decoding, sustained stability, recording and zero-copy paths are unverified. The earlier diagnostic also recorded missing FFmpeg, GStreamer command-line utilities and v4l2-ctl; the presence of a decoder node does not imply these userspace tools are installed.

## Earlier limited capture and codec tests

The 7 December handover records a five-frame RAW10 camera capture and PNG generation, as well as an earlier 24-frame H.264 test in RAM using the Venus path. These are limited reported development tests; the H.264 test direction and exact pipeline have not been independently audited for this documentation update. Neither result establishes full camera image quality, reliable encode/decode for all formats or sustained multimedia performance. No new candidate regression results are claimed.
