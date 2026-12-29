# Third-party notices and publication review

## Firmware-based DSP

The offline audio engine is derived from the LXR desktop firmware and a WASM emulator fork:

- Erica Synths, [lxr-desktop-app](https://github.com/erica-synths/lxr-desktop-app), pinned official firmware revision `a6350a25436d5a443e2f059d0c6a81e6fd77fdce`.
- [bg1eym/lxr-desktop-app](https://github.com/bg1eym/lxr-desktop-app), pinned emulator revision `6044ffb25165122834b694a561229fb677fa99a6`.

The upstream LICENSE and NOTICE.md are copied into APK DSP assets during CI. Preserve those notices, the upstream third-party terms and the GPLv3 section 7 terms in the actual corresponding-source archive. The archive is produced from the patched source tree used for the build. Do not redistribute an APK without making its matching corresponding source available.

The root LICENSE is the unmodified GPLv3 text from the pinned emulator. The maintainer releases original DAMAGE application code under GPL-3.0-only, for code for which the project holds the rights. No rights are asserted over third-party sources.

## Rhythm catalog

DAMAGE NANO original electronic arrangements (Jaspersvw/DAMAGE-NANO) and adapted rhythms from the Google Magenta Groove MIDI Dataset, CC BY 4.0. Performances have been quantized, mapped to percussion lanes, deduplicated and converted to TSV. See `app/src/main/resources/com/damagenano/percussion/RHYTHM_NOTICE.txt`, [dataset](https://magenta.tensorflow.org/datasets/groove) and [license](https://creativecommons.org/licenses/by/4.0/). The catalog builder must preserve the attribution information when distributing generated assets.

## Sound recipes

HRTL and UNTZ recipe families were derived from grouped parameter statistics rather than distributing original kits. The original LXR, HRTL and UNTZ names identify their respective reference hardware/preset collections. The distributed generators use grouped statistical parameter summaries; original kit files, recordings, artwork and private user feedback are not included. The new material recipes are procedural parameter ranges, not original recordings.

## Release scope

This public snapshot includes the matching application APK and corresponding source; private development history and signing material are not published. Hardware operation and physical device performance are not guaranteed by automated tests.
