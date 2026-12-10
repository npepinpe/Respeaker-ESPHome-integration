# XVF3800 DSP firmware: source and checks

This fork embeds the XVF3800 I2S master firmware **1.0.9** (48 kHz):
`respeaker_xvf3800_i2s_master_v1.0.9_48k.bin`.

The `respeaker_xvf3800` component writes this file to the XVF3800 chip over I2C at boot.
The chip handles all microphone audio, so the file must come from a source we can check.

## Source

Seeed publishes the file in
[reSpeaker_XVF3800_USB_4MIC_ARRAY](https://github.com/respeaker/reSpeaker_XVF3800_USB_4MIC_ARRAY),
folder `xmos_firmwares/i2s`.

| File | SHA-256 | MD5 (used by the build) |
| --- | --- | --- |
| `respeaker_xvf3800_i2s_master_v1.0.9_48k.bin` | `6380851ac59b3c2efc9799264bdd0a35b15e9112e5ae5e7b6af8b2b05bb02f23` | `b62766ccf8fbbaf924d0d13beace495b` |

The file in this fork has the same SHA-256 as the file in Seeed's repository
(checked 2026-12-10).

The MD5 in `packages/xvf3800/hardware.yaml` only detects a damaged download. It comes from the
same repository as the file, so it does not prove who made the file.

## Why not 1.1.0

Upstream (`formatBCE/Respeaker-ESPHome-integration`) 2026.12.x embeds a 1.1.0 build. We removed it.

- Seeed's repository has no 1.1.0 file for the XVF3800. Its I2S changelog lists 1.0.9 as the
  current version. The repository has no releases and one branch.
- The upstream commit (#123) says "Seeed says that it fixes the LED ring glitches". It gives no
  link and no hash.
- We found no `Seeed-Studio` repository for the XVF3800. We did not check Seeed's wiki
  downloads or other channels in full.
- A "1.1.0" firmware exists for the ReSpeaker Lite, a different board. The version may come from there.

## Change the firmware

Only use a file from a Seeed source. Before you change it:

1. Download the file from Seeed and compute its SHA-256.
2. Compare the hash with the hash of the file you add.
3. Change `url`, `version` and `md5` in `packages/xvf3800/hardware.yaml` together.
4. Update the table above.
