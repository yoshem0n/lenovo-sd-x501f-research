# Audio and DSP

The live device tree declares `qcom,msm8953-qdsp6-sndcard` at `sound-card@c051000` and `qcom,pm8916-wcd-analog-codec` in the PMIC audio codec node.

| Layer | Observed configuration |
|---|---|
| ALSA card | Card 0, M10-MIC-TRIAL (development card name) |
| Machine driver | snd_soc_apq8016_sbc / qcom-apq8016-sbc |
| Codec modules | snd_soc_msm8916_digital, snd_soc_msm8916_analog |
| DSP-related modules | q6routing, q6afe_dai, q6voice_dai, q6asm_dai |
| PCM 0:0 | MultiMedia1, playback |
| PCM 0:1 | MultiMedia2, capture |
| PCM 0:2 | MultiMedia3, playback |
| Device 0:3 | compressed audio interface |

PCM enumeration and mixer presence establish driver registration, not acoustic performance. The exact physical speaker amplifier, microphone wiring, mixer initialization, gain calibration, audio routing, capture fidelity and DSP shutdown behavior remain to be confirmed for this Linux baseline. Do not assume audio routing from other boards.

## Limited functional tests

The 7 December handover records maintainer-confirmed speaker playback and microphone recording followed by playback on 6 December. It identifies the development routing as QUAT MI2S for the speaker, TERT/DMIC for microphone paths and GPIO 44 for amplifier control. These are recorded configuration and test observations, not a complete schematic or validated mixer profile. Long-duration operation, gain calibration, acoustic quality, DSP release and behavior on the newer boot candidate remain unverified.
