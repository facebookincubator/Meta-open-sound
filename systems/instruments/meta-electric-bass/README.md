# Meta Electric Bass — Audio Design Specification

## Overview

A 4-string Fender Jazz Bass in standard tuning (E1–A1–D2–G2), recorded through
a REDDI DI and a mic'ed Ampeg V4 amp, with the two signals mixed into a single
blend. Deep, warm low end, a punchy attack, a round, full midrange and long
sustain.

Every note is sampled chromatically up each string from its open note through
the 12th fret, in three playing styles: **Pick** (bright and punchy), **Finger**
(warm and round) and **Vintage** (mellow and old-school, played with the bass's
tone control turned down). Most pitches are available on two or three strings,
each with the weight and attack of that position on the neck. Suited to bass
lines, playable instruments, and generative or interactive music that needs a
real bass rather than a synthesized one.

156 samples, 43.4 minutes of source audio, chromatic across E1–G3 (MIDI 28–55).

## String Overview

| String | Open Note | MIDI | Sampled Range | Notes | Samples |
|--------|-----------|------|---------------|-------|---------|
| E | E1 | 28 | E1–E2 (MIDI 28–40) | 13 | 39 |
| A | A1 | 33 | A1–A2 (MIDI 33–45) | 13 | 39 |
| D | D2 | 38 | D2–D3 (MIDI 38–50) | 13 | 39 |
| G | G2 | 43 | G2–G3 (MIDI 43–55) | 13 | 39 |

Every string is complete across frets 0–12; there are no gaps.

## Playing Styles

Three styles per note, one take each. **Styles are timbres, not dynamics** — all
three were played at a similar level, so they must not be mapped to velocity.
Measured across all 52 string/note pairs (first 1.5 s of each note, levels
relative to the note's full-band RMS):

| Style | Character | Mean Peak | Attack Rise | Energy > 2.5 kHz | Mean Duration |
|-------|-----------|-----------|-------------|------------------|---------------|
| `Pick` | Bright and punchy | −7.0 dBFS | 0.25 ms | −39 dB | 17.0 s |
| `Finger` | Warm and round | −7.8 dBFS | 1.09 ms | −55 dB | 16.7 s |
| `Vintage` | Mellow and old-school; tone control turned down | −7.5 dBFS | 1.06 ms | −67 dB | 16.3 s |

- **Pick** is the brightest on every note: about 12 dB more energy above 800 Hz
  than Finger, with a transient roughly four times faster.
- **Vintage** shares Finger's attack shape but is about 12 dB darker above
  2.5 kHz on every note. The rolled-off tone control also leaves a slight bump
  in the upper mids (800 Hz–2.5 kHz), the resonant peak a passive tone circuit
  adds just below its cutoff. This gives Vintage its mellow, old-school character
  rather than a merely muffled tone, so do not imitate it by low-pass filtering
  Finger.
- The three styles sit within about 1 dB of one another in level, so switching
  style does not need gain compensation.

## Filename Pattern

```
INSBassElectric_String{String}_{Style}_{Note}_01.wav
```

| Field | Values |
|-------|--------|
| String | `StringE`, `StringA`, `StringD`, `StringG` |
| Style | `Pick`, `Finger`, `Vintage` — playing styles, not velocity layers |
| Note | Scientific pitch, sharps written `s` — `E1`, `Fs1`, `As2`, `Cs3` |
| Variation | Always `01`; one take per string/note/style |

Sharps use `s` rather than `#` so filenames stay safe in URLs and object-store
paths. There is no `Vel` field because the set has no dynamic layers.

The samples were delivered as `MetaMix_Bass_Samples_{String}_{Note}{Octave}_{Style}.wav`
(for example `MetaMix_Bass_Samples_E_F#1_Pick.wav`) and renamed at ingestion;
`MetaMix_Bass_Samples_E_F#1_Pick.wav` is now `INSBassElectric_StringE_Pick_Fs1_01.wav`.
Each `manifest.json` entry records its delivered filename in `original_name`.

## String Selection

Most pitches exist on more than one string. Higher strings played further up the
neck give a softer, more rounded tone with longer sustain; lower strings give a
firmer attack. For a realistic line, pick the string a bassist would use —
generally the lowest string that reaches the pitch in the first five frets, and
stay on one string for short runs — rather than defaulting to one string for
every pitch.

| MIDI | Note | Available On |
|------|------|--------------|
| 28 | E1 | E |
| 29 | F1 | E |
| 30 | F#1 | E |
| 31 | G1 | E |
| 32 | G#1 | E |
| 33 | A1 | E, A |
| 34 | A#1 | E, A |
| 35 | B1 | E, A |
| 36 | C2 | E, A |
| 37 | C#2 | E, A |
| 38 | D2 | E, A, D |
| 39 | D#2 | E, A, D |
| 40 | E2 | E, A, D |
| 41 | F2 | A, D |
| 42 | F#2 | A, D |
| 43 | G2 | A, D, G |
| 44 | G#2 | A, D, G |
| 45 | A2 | A, D, G |
| 46 | A#2 | D, G |
| 47 | B2 | D, G |
| 48 | C3 | D, G |
| 49 | C#3 | D, G |
| 50 | D3 | D, G |
| 51 | D#3 | G |
| 52 | E3 | G |
| 53 | F3 | G |
| 54 | F#3 | G |
| 55 | G3 | G |

## Sample Inventory

52 string/note pairs x 3 styles = 156 samples.

### E String — 13 notes, 39 samples

| Note | MIDI | Pick | Finger | Vintage |
|------|------|------|--------|---------|
| E1 | 28 | INSBassElectric_StringE_Pick_E1_01.wav | INSBassElectric_StringE_Finger_E1_01.wav | INSBassElectric_StringE_Vintage_E1_01.wav |
| F1 | 29 | INSBassElectric_StringE_Pick_F1_01.wav | INSBassElectric_StringE_Finger_F1_01.wav | INSBassElectric_StringE_Vintage_F1_01.wav |
| F#1 | 30 | INSBassElectric_StringE_Pick_Fs1_01.wav | INSBassElectric_StringE_Finger_Fs1_01.wav | INSBassElectric_StringE_Vintage_Fs1_01.wav |
| G1 | 31 | INSBassElectric_StringE_Pick_G1_01.wav | INSBassElectric_StringE_Finger_G1_01.wav | INSBassElectric_StringE_Vintage_G1_01.wav |
| G#1 | 32 | INSBassElectric_StringE_Pick_Gs1_01.wav | INSBassElectric_StringE_Finger_Gs1_01.wav | INSBassElectric_StringE_Vintage_Gs1_01.wav |
| A1 | 33 | INSBassElectric_StringE_Pick_A1_01.wav | INSBassElectric_StringE_Finger_A1_01.wav | INSBassElectric_StringE_Vintage_A1_01.wav |
| A#1 | 34 | INSBassElectric_StringE_Pick_As1_01.wav | INSBassElectric_StringE_Finger_As1_01.wav | INSBassElectric_StringE_Vintage_As1_01.wav |
| B1 | 35 | INSBassElectric_StringE_Pick_B1_01.wav | INSBassElectric_StringE_Finger_B1_01.wav | INSBassElectric_StringE_Vintage_B1_01.wav |
| C2 | 36 | INSBassElectric_StringE_Pick_C2_01.wav | INSBassElectric_StringE_Finger_C2_01.wav | INSBassElectric_StringE_Vintage_C2_01.wav |
| C#2 | 37 | INSBassElectric_StringE_Pick_Cs2_01.wav | INSBassElectric_StringE_Finger_Cs2_01.wav | INSBassElectric_StringE_Vintage_Cs2_01.wav |
| D2 | 38 | INSBassElectric_StringE_Pick_D2_01.wav | INSBassElectric_StringE_Finger_D2_01.wav | INSBassElectric_StringE_Vintage_D2_01.wav |
| D#2 | 39 | INSBassElectric_StringE_Pick_Ds2_01.wav | INSBassElectric_StringE_Finger_Ds2_01.wav | INSBassElectric_StringE_Vintage_Ds2_01.wav |
| E2 | 40 | INSBassElectric_StringE_Pick_E2_01.wav | INSBassElectric_StringE_Finger_E2_01.wav | INSBassElectric_StringE_Vintage_E2_01.wav |

### A String — 13 notes, 39 samples

| Note | MIDI | Pick | Finger | Vintage |
|------|------|------|--------|---------|
| A1 | 33 | INSBassElectric_StringA_Pick_A1_01.wav | INSBassElectric_StringA_Finger_A1_01.wav | INSBassElectric_StringA_Vintage_A1_01.wav |
| A#1 | 34 | INSBassElectric_StringA_Pick_As1_01.wav | INSBassElectric_StringA_Finger_As1_01.wav | INSBassElectric_StringA_Vintage_As1_01.wav |
| B1 | 35 | INSBassElectric_StringA_Pick_B1_01.wav | INSBassElectric_StringA_Finger_B1_01.wav | INSBassElectric_StringA_Vintage_B1_01.wav |
| C2 | 36 | INSBassElectric_StringA_Pick_C2_01.wav | INSBassElectric_StringA_Finger_C2_01.wav | INSBassElectric_StringA_Vintage_C2_01.wav |
| C#2 | 37 | INSBassElectric_StringA_Pick_Cs2_01.wav | INSBassElectric_StringA_Finger_Cs2_01.wav | INSBassElectric_StringA_Vintage_Cs2_01.wav |
| D2 | 38 | INSBassElectric_StringA_Pick_D2_01.wav | INSBassElectric_StringA_Finger_D2_01.wav | INSBassElectric_StringA_Vintage_D2_01.wav |
| D#2 | 39 | INSBassElectric_StringA_Pick_Ds2_01.wav | INSBassElectric_StringA_Finger_Ds2_01.wav | INSBassElectric_StringA_Vintage_Ds2_01.wav |
| E2 | 40 | INSBassElectric_StringA_Pick_E2_01.wav | INSBassElectric_StringA_Finger_E2_01.wav | INSBassElectric_StringA_Vintage_E2_01.wav |
| F2 | 41 | INSBassElectric_StringA_Pick_F2_01.wav | INSBassElectric_StringA_Finger_F2_01.wav | INSBassElectric_StringA_Vintage_F2_01.wav |
| F#2 | 42 | INSBassElectric_StringA_Pick_Fs2_01.wav | INSBassElectric_StringA_Finger_Fs2_01.wav | INSBassElectric_StringA_Vintage_Fs2_01.wav |
| G2 | 43 | INSBassElectric_StringA_Pick_G2_01.wav | INSBassElectric_StringA_Finger_G2_01.wav | INSBassElectric_StringA_Vintage_G2_01.wav |
| G#2 | 44 | INSBassElectric_StringA_Pick_Gs2_01.wav | INSBassElectric_StringA_Finger_Gs2_01.wav | INSBassElectric_StringA_Vintage_Gs2_01.wav |
| A2 | 45 | INSBassElectric_StringA_Pick_A2_01.wav | INSBassElectric_StringA_Finger_A2_01.wav | INSBassElectric_StringA_Vintage_A2_01.wav |

### D String — 13 notes, 39 samples

| Note | MIDI | Pick | Finger | Vintage |
|------|------|------|--------|---------|
| D2 | 38 | INSBassElectric_StringD_Pick_D2_01.wav | INSBassElectric_StringD_Finger_D2_01.wav | INSBassElectric_StringD_Vintage_D2_01.wav |
| D#2 | 39 | INSBassElectric_StringD_Pick_Ds2_01.wav | INSBassElectric_StringD_Finger_Ds2_01.wav | INSBassElectric_StringD_Vintage_Ds2_01.wav |
| E2 | 40 | INSBassElectric_StringD_Pick_E2_01.wav | INSBassElectric_StringD_Finger_E2_01.wav | INSBassElectric_StringD_Vintage_E2_01.wav |
| F2 | 41 | INSBassElectric_StringD_Pick_F2_01.wav | INSBassElectric_StringD_Finger_F2_01.wav | INSBassElectric_StringD_Vintage_F2_01.wav |
| F#2 | 42 | INSBassElectric_StringD_Pick_Fs2_01.wav | INSBassElectric_StringD_Finger_Fs2_01.wav | INSBassElectric_StringD_Vintage_Fs2_01.wav |
| G2 | 43 | INSBassElectric_StringD_Pick_G2_01.wav | INSBassElectric_StringD_Finger_G2_01.wav | INSBassElectric_StringD_Vintage_G2_01.wav |
| G#2 | 44 | INSBassElectric_StringD_Pick_Gs2_01.wav | INSBassElectric_StringD_Finger_Gs2_01.wav | INSBassElectric_StringD_Vintage_Gs2_01.wav |
| A2 | 45 | INSBassElectric_StringD_Pick_A2_01.wav | INSBassElectric_StringD_Finger_A2_01.wav | INSBassElectric_StringD_Vintage_A2_01.wav |
| A#2 | 46 | INSBassElectric_StringD_Pick_As2_01.wav | INSBassElectric_StringD_Finger_As2_01.wav | INSBassElectric_StringD_Vintage_As2_01.wav |
| B2 | 47 | INSBassElectric_StringD_Pick_B2_01.wav | INSBassElectric_StringD_Finger_B2_01.wav | INSBassElectric_StringD_Vintage_B2_01.wav |
| C3 | 48 | INSBassElectric_StringD_Pick_C3_01.wav | INSBassElectric_StringD_Finger_C3_01.wav | INSBassElectric_StringD_Vintage_C3_01.wav |
| C#3 | 49 | INSBassElectric_StringD_Pick_Cs3_01.wav | INSBassElectric_StringD_Finger_Cs3_01.wav | INSBassElectric_StringD_Vintage_Cs3_01.wav |
| D3 | 50 | INSBassElectric_StringD_Pick_D3_01.wav | INSBassElectric_StringD_Finger_D3_01.wav | INSBassElectric_StringD_Vintage_D3_01.wav |

### G String — 13 notes, 39 samples

| Note | MIDI | Pick | Finger | Vintage |
|------|------|------|--------|---------|
| G2 | 43 | INSBassElectric_StringG_Pick_G2_01.wav | INSBassElectric_StringG_Finger_G2_01.wav | INSBassElectric_StringG_Vintage_G2_01.wav |
| G#2 | 44 | INSBassElectric_StringG_Pick_Gs2_01.wav | INSBassElectric_StringG_Finger_Gs2_01.wav | INSBassElectric_StringG_Vintage_Gs2_01.wav |
| A2 | 45 | INSBassElectric_StringG_Pick_A2_01.wav | INSBassElectric_StringG_Finger_A2_01.wav | INSBassElectric_StringG_Vintage_A2_01.wav |
| A#2 | 46 | INSBassElectric_StringG_Pick_As2_01.wav | INSBassElectric_StringG_Finger_As2_01.wav | INSBassElectric_StringG_Vintage_As2_01.wav |
| B2 | 47 | INSBassElectric_StringG_Pick_B2_01.wav | INSBassElectric_StringG_Finger_B2_01.wav | INSBassElectric_StringG_Vintage_B2_01.wav |
| C3 | 48 | INSBassElectric_StringG_Pick_C3_01.wav | INSBassElectric_StringG_Finger_C3_01.wav | INSBassElectric_StringG_Vintage_C3_01.wav |
| C#3 | 49 | INSBassElectric_StringG_Pick_Cs3_01.wav | INSBassElectric_StringG_Finger_Cs3_01.wav | INSBassElectric_StringG_Vintage_Cs3_01.wav |
| D3 | 50 | INSBassElectric_StringG_Pick_D3_01.wav | INSBassElectric_StringG_Finger_D3_01.wav | INSBassElectric_StringG_Vintage_D3_01.wav |
| D#3 | 51 | INSBassElectric_StringG_Pick_Ds3_01.wav | INSBassElectric_StringG_Finger_Ds3_01.wav | INSBassElectric_StringG_Vintage_Ds3_01.wav |
| E3 | 52 | INSBassElectric_StringG_Pick_E3_01.wav | INSBassElectric_StringG_Finger_E3_01.wav | INSBassElectric_StringG_Vintage_E3_01.wav |
| F3 | 53 | INSBassElectric_StringG_Pick_F3_01.wav | INSBassElectric_StringG_Finger_F3_01.wav | INSBassElectric_StringG_Vintage_F3_01.wav |
| F#3 | 54 | INSBassElectric_StringG_Pick_Fs3_01.wav | INSBassElectric_StringG_Finger_Fs3_01.wav | INSBassElectric_StringG_Vintage_Fs3_01.wav |
| G3 | 55 | INSBassElectric_StringG_Pick_G3_01.wav | INSBassElectric_StringG_Finger_G3_01.wav | INSBassElectric_StringG_Vintage_G3_01.wav |

## Playback Guidance

### SFZ String and Style Control

`meta-electric-bass.sfz` is the reference map. It selects strings with **MIDI
CC20**: `0` = automatic (default), `1` = E, `2` = A, `3` = D, `4` = G; values
`5–127` select no string. Automatic plays each pitch on the lowest string that
reaches it at fret 4 or below (E 28–32, A 33–37, D 38–42, G 43–55). Send CC20
before the note-on it should affect; changing it does not move or stop notes
already ringing.

Style is a keyswitch below the playable range: **C1 (24) Pick**, **C#1 (25)
Finger** (the default) and **D1 (26) Vintage**. It applies to new notes only.
Velocity scales level from −12 dB at 1 to 0 dB at 127 in every style, notes
fade over 90 ms on note-off, and a new note on a string cuts the note ringing
on it. The map does not pitch-shift above G3. `probe.json` holds the same
layout for `tools/sfz_probe.py`.

### Mapping

- Map each sample to its MIDI note at its recorded pitch; the set is fully
  chromatic across E1–G3 (28–55), so no pitch-shifting is needed inside the range.
- E1 is the instrument's lowest note; do not extend below it. Above G3,
  pitch-shift the G-string samples upward, keeping shifts small (±2 semitones)
  so the string character holds.

### Style Selection

- Treat style as an explicit, per-note choice — a keyswitch, controller,
  articulation parameter or per-track setting — never as a function of velocity.
- Switch styles discretely. Never crossfade two styles: each is a separate
  performance with its own transient, and blending them produces a doubled attack.
- A style change applies to new notes only; let notes already sounding finish in
  the style they started with.

### Velocity

- There is one dynamic layer per style. Scale amplitude with velocity, for
  example −12 dB at velocity 1 rising to 0 dB at 127.
- For a softer feel at low velocities, a gentle high-shelf cut on the Pick and
  Finger styles is more convincing than gain alone. Leave Vintage unfiltered; it
  is already dark.

### Sustain and Release

- Samples run to their natural decay: 8.5–32.3 s. Mean length per string is
  E 11.8 s, A 18.3 s, D 16.7 s, G 19.9 s — the low E decays fastest.
- Use a 60–120 ms fade-out on note-off. Shorter fades click on the E and A
  strings, where a single cycle of the fundamental lasts up to 24 ms.
- No loop points: these are one-shots, not sustain loops.
- Attacks are consistent: onsets fall at a median of 5.9 ms from the file start,
  so no per-sample start offset is needed.

### Polyphony and Voice Handling

- A bass has four strings; cap sustaining voices at four for realistic behaviour.
- Re-triggering on the same string must cut the previous note with a short fade —
  one string sounds one pitch at a time. Notes on different strings may overlap,
  but bass lines are mostly monophonic, so a mono, last-note-priority mode suits
  most parts.

### Level Balance

- Higher strings are recorded quieter: mean peak runs from −6.2 dBFS on the E
  string to −8.7 dBFS on the G string (body RMS −15.4 to −17.7 dBFS). This
  matches a real bass and keeps lines even when played across strings; apply
  per-string trim only if a part sits uneven in context.
- Peaks never exceed −4.8 dBFS and nothing clips, so there is headroom for
  velocity gain and processing.

### Repeated Notes

- There is one take per string/note/style, so fast repetition of one sample can
  sound mechanical. Vary pitch by ±3 cents and level by ±1 dB per trigger, or
  alternate the same pitch between two strings where the range allows.

## Recording Notes

- **Channel layout:** files are stereo with identical left and right channels
  (dual-mono). The DI and amp were deliberately mixed into one blended signal
  before export, so they are not available as separate channels. Treat them as mono sources — sum or use one channel and pan as
  needed; there is no stereo image to preserve.
- **Tuning:** 146 of 156 samples are within ±10 cents of equal temperament. The
  other ten are within ±25 cents: six picked E-string notes (F1, F#1, G1, A1,
  A#1, B1) read 13–25 cents sharp, consistent with the pitch rise of a hard pick
  attack on a low string; the rest are E-string Finger A1 (+11), G-string Finger
  G2 (−12) and G#2 (+11), and G-string Vintage G2 (−10). Correct these only if a
  part needs tighter pitch.
- **Preparation:** `INSBassElectric_StringG_Pick_Ds3_01.wav` was trimmed by 27.6 ms
  with a 2 ms fade-in at ingestion so its attack lines up with the rest of the set.

## Usage Contexts

- Bass lines needing a deep, warm low end and a full midrange
- Pick style for parts that need to cut through a dense mix; Finger for warm,
  round lines; Vintage for mellow, old-school parts
- Playable instrument in VR/AR environments
- Interactive or generative music systems needing a credible electric bass
