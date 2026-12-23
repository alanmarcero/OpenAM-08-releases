# OpenAM-08

Clean-room bi-timbral polysynth plugin modeled on the Roland JP-08 (Boutique Jupiter-8) mounted on a rack faceplate with a backlit dot-matrix LCD. It comes pre-loaded with Alan Marcero's JP-08 bank (64 patches, 8 patch presets, and 16 sequencer patterns), requires no proprietary firmware or ROM files, and loads and writes native JP-08 `.PRM` backup files.

Unofficial project: not made, endorsed, or supported by Roland Corporation. Knob curves, envelope times, cutoff range, and VCA curve use decoded JP-08 tables from [enorrmann/roland-plugout-reveng](https://github.com/enorrmann/roland-plugout-reveng) (MIT).

![OpenAM-08 front panel](docs/screenshots/preview.png)

[Download the latest release](https://github.com/alanmarcero/OpenAM-08-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins at alanmarcero.com/plugins](https://alanmarcero.com/plugins)

## Beta status

All plugins in this collection are in beta. The Windows build is the main release target for now; macOS and Linux builds may lag behind. Behavior and layout can change between releases as the engine improves.

## Features

- Dual-VCO JP-08 voice engine with CROSS MOD, hard SYNC, VCO modulator, HPF, self-oscillating 4-pole VCF (-24 or -12 dB), VCA with 4-step LFO modulation, two ADSRs with ENV-1 polarity, and 6-waveform LFO with DELAY TIME.
- Two independent parts (UPPER and LOWER) playable in WHOLE, DUAL, or SPLIT mode with 4 to 24 voices, POLY1/POLY2/SOLO/UNISON assign modes, and a dedicated UNISON section (2 to 24 voices, 0 to 50 cents detune, MONO/POLY unison, 0 to 100% stereo spread, and selectable Classic or Analog Unison Models in Extended Settings).
- Onboard arpeggiator, 16-step / 16-pattern sequencer (host sync or internal tempo), JUNO-106 chorus (I, II, I+II), CE-1 chorus, and JP-08 delay.
- 61-key onscreen keyboard (C2-C7) with `BENDER / MOD` spring-return PITCH wheel and latching MOD wheel synced with the upper C1/C2 touch ribbons and incoming MIDI.
- Pre-loaded with Alan Marcero's 64-patch JP-08 factory bank, 8 patch presets, and 16 sequencer patterns, plus native `.PRM` and JP-08 backup `.zip` import/export, JP-08 default MIDI CCs, and right-click Lock Param and CC mapping.

## Screenshots

Illuminated panel with DUAL mode, HOLD, arpeggio, JUNO-106 chorus, and touched VCF CUTOFF on the dot-matrix LCD:

![OpenAM-08 illuminated front panel](docs/screenshots/lit.png)

## Formats and installation

Install automatically with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest), or download an archive from [Releases](https://github.com/alanmarcero/OpenAM-08-releases/releases/latest) and copy the plugin bundle to your system folder:

| Platform | Formats | Standard plugin location |
|---|---|---|
| Windows | VST3, Standalone | `C:\Program Files\Common Files\VST3\` |
| macOS | VST3, AU, Standalone | `~/Library/Audio/Plug-Ins/VST3/` and `~/Library/Audio/Plug-Ins/Components/` |
| Linux | VST3, LV2, Standalone | `~/.vst3/` and `~/.lv2/` |

User `.PRM` patches save to and load from `Documents/OpenAM-08/Patches`. Source code is available at [alanmarcero/OpenAM-08](https://github.com/alanmarcero/OpenAM-08).

## License and notice

Released under the Mozilla Public License 2.0 (MPL-2.0), continuing from FAKE5. Bundled UI fonts (`Archivo` and `Michroma`) use the SIL Open Font License 1.1. Roland, JP-08, Jupiter-8, JUNO-106, and CE-1 are trademarks of Roland Corporation and are used only for factual reference.
