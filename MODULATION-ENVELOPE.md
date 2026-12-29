# Drum Lab 0.1.78-alpha – local envelope experiment

This is an isolated branch from Drum Lab 0.1.77, not a desktop firmware release or a Baby Techno APK update.

The verified firmware 1.8 WASM binary is retained. The local host evaluates the
Desktop Lab 1.9.5 envelope law (64-frame blocks, delay, attack, decay, rational
slope, two signed modulation destinations), and writes bounded stock parameter
values to the WASM parser. The host restores original values after each render;
a disabled/empty envelope uses the original render loop. This is **not**
the hardware firmware's native additive mixer implementation: amount-to-native
units, interactions with velocity/LFO, and block timing around the trigger may
differ. It is local-only; the existing MIDI protocol and firmware are not changed.

The local editor is available from the edit page and Sound settings. The nine
additional MORE models are initially selected explicitly, with tonal filter,
metal FM, distortion and snare noise/mix branches inspired by the 60/60 positive
standalone research ratings. They are LXR interpretations, not a port of the
standalone modal/material DSP; their subjective quality still needs listening
validation. Original models are retained, and stock MIDI maps do not include
the app-only keys. New sounds and groove snapshots can store the local extension;
old snapshots remain readable. External LXR cannot reproduce the extension yet.

Host tests use a retained verified APK's actual WASM. JS tests check the shape
bounds, off PCM identity, route effectiveness and stock value restoration; Java
tests check model generation, locks and the local fields' exclusion from MIDI
sync. CI additionally compiles Android, runs prior tests, verifies the old WASM
source package and checks new recipe playback before producing a signed APK.

## 0.1.79 – integrated local generation

Local Generate, Mutate, Hunter and Groove sound search use the common envelope
policy in AuxRecipes. Stock MIDI recipes are unchanged. ALL in local Generate
and Hunter covers both ordinary families and all supported MORE models on the
selected voice; the old experimental model IDs remain compatible, but their UI
labels no longer imply a separate envelope engine. Active envelopes are optional,
seeded, role-specific and bounded; local-only fields are omitted from MIDI.
Hunter now scores modulation timing, route and signed amount in parameter-space
similarity; paired destination/amount locks are respected. Audition still uses
actual rendered PCM for acoustic candidate ranking. Groove uses its existing
role and masking gates, and preserves whole-voice locks and saved patches.
The nine material/tonal variations remain LXR interpretations. No Baby Techno
APK or native firmware is modified by this release.

## 0.1.80

The local modulation engine and its existing generated envelopes remain unchanged.
The Edit module overview adds a MOD ENV tile and a dedicated editor. MIDI mode
reads and edits the actual envelope using the separately verified DAMAGE 1.9.6
DIN/WIDI protocol; local preview settings and hardware drafts are deliberately
separate. Ducking remains available through the extension sync menu. Applying
an LXR draft is explicit and does not save to SD. Local settings are not silently
transmitted when generating or auditioning stock MIDI recipes.

Hunter ALL visits all compatible model families. The new JUNK group keeps the
scrap material models together. Local trash feedback is persistent and
exportable; it down-ranks similar unusable patches without treating ordinary
Pass ratings as quality failures.
