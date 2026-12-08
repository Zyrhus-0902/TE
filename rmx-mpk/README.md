# RMX for the MPK mini 3 (rekordbox + DDJ-FLX4)

Turns an Akai MPK mini 3 into an RMX-style remix effects controller beside a DDJ-FLX4 in rekordbox.

| File | What it is |
|---|---|
| `index.html` | Illustrated setup and performance guide, plus a sample-pack generator. Open it in Chrome or Edge, set your BPM, press **Render & save sample pack**. |
| `MPK-mini-3-RMX.midi.csv` | rekordbox MIDI mapping for the MPK plugged straight into rekordbox (no Hub). Import it in rekordbox ▸ MIDI ▸ MPK mini 3 ▸ IMPORT. |
| `hub.html` | **RMX Hub**: a synth with presets, chords, scale lock and an arpeggiator on the keys, plus 32 drop pads for your own samples. It reads the MPK and forwards the RMX controls to rekordbox through a loopMIDI port named `RMX Hub`. Open it in Chrome or Edge before rekordbox. |
| `RMX-Hub.midi.csv` | The same mapping, for the `RMX Hub` loopMIDI port. Use it when you run the Hub. |

## Layout (MPK factory Program 1)

- **Pads, Bank A** (ch 10, notes 36–43) → sampler slots 1–8: Noise Riser 4/8/16 bar, Pitch Riser 8, Snare Build 8, Reverse Swell, Noise Crash, Downlifter.
- **Pads, Bank B** (notes 44–51) → slots 9–16: Kick, Clap, Snare, Closed Hat, Open Hat, Noise Stutter (loop), White Noise (loop), Sub Drop.
- **Knobs** (CC 70–77): K1/K2 Color FX CH1/CH2 (set to NOISE), K3 Beat FX depth, K4 sampler volume, K5/K6 low EQ deck 1/2, K7/K8 high EQ deck 1/2.
- **Keys** (ch 1, notes 48–72): white keys of octave 1 pick the Beat FX (ECHO, SPIRAL, REVERB, ROLL, FILTER, TRANS, FLANGER); C# = FX on/off, D#/F# = beat length, G# = Color FX NOISE, A# = Color FX FILTER; 60–63 = 4-beat loop / reloop-exit for deck 1 and 2; B (note 71) = Shift (Shift + C# = Release FX); top C (72) switches the keys between rekordbox FX and the Hub synth.

The sampler pads and K4 are assigned with MIDI LEARN (step 6 in the guide). AlphaTheta doesn't publish names for those functions, so they aren't in the CSV.

## Caveats

- The CSV's function names come from AlphaTheta's own controller mapping files, but this mapping hasn't been tested on real hardware. Any row that doesn't respond can be re-assigned with LEARN.
- MIDI mapping on the free plan needs the FLX4 connected (it unlocks performance mode).
- All samples are synthesized in the browser, so they're original and yours to use.

## RMX Hub notes

- Windows lets only one app open the MPK, so the Hub owns it and forwards everything rekordbox needs. Start the Hub first, then rekordbox.
- For Hub sound through the FLX4, set rekordbox ▸ Preferences ▸ Audio to **DDJ-FLX4 WASAPI** and pick the FLX4 in the Hub's *Sound out* menu.
- Presets and drop pads are kept in the browser. Use *Export* to back presets up.
