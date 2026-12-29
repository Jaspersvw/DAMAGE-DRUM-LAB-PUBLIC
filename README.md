# DAMAGE DRUM LAB

**An independent Android sound-design studio and groove generator for the LXR-02.**

DAMAGE DRUM LAB is a project by Jasper (@Jaspersvw), developed in collaboration with ChatGPT. It combines hands-on synthesizer editing with an exploratory workflow for finding new drum sounds and techno grooves.

## Download

**Current public version: v0.1.81-alpha — 29 December 2026**

- [Download the Android APK](https://github.com/Jaspersvw/DAMAGE-DRUM-LAB-PUBLIC/raw/refs/heads/main/DAMAGE-DRUM-LAB-v0.1.81-alpha.apk)
- [Download the complete corresponding source](https://github.com/Jaspersvw/DAMAGE-DRUM-LAB-PUBLIC/raw/refs/heads/main/DAMAGE-DRUM-LAB-v0.1.81-source.tar.gz)
- [SHA-256 checksums](SHA256SUMS.txt)

Android 6.0 or later. This is a signed alpha APK for sideloading, not a Play Store release. Android may ask permission to install apps from the chosen download source. Back up your saved sounds and grooves before updating or uninstalling other alpha builds.

## What it does

- **Sound Hunter:** audition generated drum sounds, like or pass alternatives, and refine the search around your preferences.
- **Groove Hunter:** explore techno rhythms and complete sound kits.
- **Sound design:** edit oscillator, FM, transient, filter, pitch and amp envelopes, LFO and modulation.
- **Modulation envelope:** assign up to two destinations with bipolar depth, delay, attack, decay and slope. The editor includes an interactive curve and parameter tiles.
- **Junk / scrap metal:** experimental procedural material-inspired sounds such as hollow barrels, bent steel and pipes.
- **Offline audio:** listen and experiment directly on your phone, without requiring the hardware or a cloud account.
- **MIDI:** connect to a compatible LXR-02 via Android MIDI, USB or Bluetooth MIDI/WIDI. Standard MIDI editing works without the optional custom firmware; hardware modulation-envelope read/apply requires the separate compatible DAMAGE firmware.

Sound and groove ratings can be exported deliberately; they are stored locally by default. No user feedback or private development history is included in this release.

## Status

This is experimental alpha software, not an official Erica Synths product. Automated Android, MIDI protocol and DSP regression tests passed for this build. Device-specific latency, actual hardware operation and performance can vary. Back up hardware kits, lower monitoring volume and stop the hardware pattern before reading or applying the optional extension.

The internal audio engine is a dry firmware-based DSP approximation; its modulation overlay is not bit-identical to native hardware. The app does not claim endorsement by Erica Synths.

## Source and building

The matching source archive contains the application source, the patched upstream emulator/firmware source used in the offline engine, build scripts, tests and notices. It is the exact corresponding-source archive produced for this APK. The application version is 0.1.81-alpha (version code 82).

To inspect and build the Android app locally with the distributed generated assets, download both files into one directory and run:

```sh
sha256sum -c SHA256SUMS.txt
APK="$(realpath DAMAGE-DRUM-LAB-v0.1.81-alpha.apk)"
tar -xzf DAMAGE-DRUM-LAB-v0.1.81-source.tar.gz
cd drumlab
unzip -o "$APK" 'assets/dsp/*' -d app/src/main
unzip -o "$APK" 'com/damagenano/percussion/*' -d app/src/main/resources
gradle :app:assembleDebug
```

Requirements: JDK 17, Gradle 8.9, Android SDK 35. The local APK uses your debug signing key; it cannot replace the maintainer-signed APK without uninstalling. The archive's workflow records the original pinned build and regression procedures, including maintainer-specific signing and release steps that are not required for a local build. The generated engine and rhythm catalog can also be studied alongside their corresponding source and build scripts.

## License and credits

Original DAMAGE DRUM LAB application code is released under **GPL-3.0-only**, for the parts for which the project holds the rights. Third-party components retain their applicable licenses and notices, including the upstream firmware's GPLv3 section 7 terms and CC BY 4.0 attribution for the adapted Google Magenta Groove MIDI Dataset.

See [LICENSE](LICENSE), [third-party notices](THIRD-PARTY-NOTICES.md), [upstream firmware notice](UPSTREAM-NOTICE.md), and the notices inside the source archive.

Thanks to Erica Synths, the upstream emulator contributors, and the open-source music-software community. Hardware and product names identify compatibility and do not imply affiliation.

## Feedback

Have a suggestion, found a bug, or created a great sound? Open an [issue](https://github.com/Jaspersvw/DAMAGE-DRUM-LAB-PUBLIC/issues). Please include the app version and Android version; for MIDI issues, include firmware version and connection type. Do not share private kit dumps or personal data unintentionally.

Enjoy exploring.
