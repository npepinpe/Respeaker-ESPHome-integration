# Sounds

The sounds in this directory come from the
[Home Assistant Voice Preview Edition Sounds](https://github.com/esphome/home-assistant-voice-pe/tree/dev/sounds)
© 2024 by [Clayton Charles Tapp](https://www.cctaudio.com/). The sounds are
licensed under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

Changes: the files are encoded again to Ogg Opus, 48 kbps, mono, 48 kHz, so
that the firmware is smaller. The sound content is not changed.

| File | Source file |
| --- | --- |
| `center_button_double_press.opus` | `center_button_double_press.flac` |
| `center_button_long_press.opus` | `center_button_long_press.flac` |
| `center_button_press.opus` | `center_button_press.flac` |
| `center_button_triple_press.opus` | `center_button_triple_press.flac` |
| `error_cloud_expired.opus` | `error_cloud_expired.mp3` |
| `factory_reset_cancelled.opus` | `factory_reset_cancelled.mp3` |
| `factory_reset_confirmed.opus` | `factory_reset_confirmed.mp3` |
| `factory_reset_initiated.opus` | `factory_reset_initiated.mp3` |
| `mute_switch_off.opus` | `mute_switch_off.flac` |
| `mute_switch_on.opus` | `mute_switch_on.flac` |
| `timer_finished.opus` | `timer_finished.flac` |
| `wake_word_triggered.opus` | `wake_word_triggered.flac` |

To make a file again, use this command:

```bash
ffmpeg -i <source file> -map_metadata -1 -map 0:a -ac 1 -ar 48000 -c:a libopus -b:a 48k -fflags +bitexact -flags:a +bitexact <name>.opus
```

## Sounds made for this repository

`error_tone.opus` is not a Voice PE sound. It is two sine tones, 392 Hz for
0.16 s and then 262 Hz for 0.28 s, with a short fade at the end of each tone.
It contains no third-party material, and the license of this repository applies
to it. The Voice PE sounds are all chimes or spoken lines, so none of them fits
a pipeline error.

To make the file again, use these commands:

```bash
ffmpeg -f lavfi -i "sine=frequency=392:duration=0.16" -f lavfi -i "sine=frequency=262:duration=0.28" \
  -filter_complex "[0]afade=t=out:st=0.12:d=0.04[a];[1]afade=t=out:st=0.18:d=0.10[b];[a][b]concat=n=2:v=0:a=1,volume=6,aresample=48000,aformat=sample_fmts=s16:channel_layouts=mono" \
  -c:a flac error_tone.flac
ffmpeg -i error_tone.flac -map_metadata -1 -map 0:a -ac 1 -ar 48000 -c:a libopus -b:a 48k -application audio \
  -fflags +bitexact -flags:a +bitexact error_tone.opus
```
