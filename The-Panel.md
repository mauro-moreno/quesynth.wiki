# The panel

### The strip

Along the foot: the arrows step through the bank, the name opens the patch browser, **WRITE** puts the sound you have into a slot, **CONFIG** is the controllers and the manual, and **VOL** is the master volume — which is deliberately not a patch parameter, since nothing in the `.sy1` format carries one.

[Banks and patches](Banks-And-Patches) covers the browser, the formats it reads and where everything is kept. [MIDI control](MIDI-Control) covers what a controller does and how to change it.

### Oscillators

**Oscillator 1** — sine, sawtooth, pulse, triangle.
**Oscillator 2** — sawtooth, pulse, triangle, **noise**. No sine; oscillator 1 has no noise. The two sets differ by one entry at each end.

> ⚠️ The two oscillators number their waveforms differently. Oscillator 1's four states are displayed `0`–`3`; oscillator 2's are displayed `1`–`4`. See [How parameters are stored](Parameter-Storage) — this is not cosmetic, and it is the single easiest way to build a patch that plays noise when you asked for a sawtooth.

**Pitch** (±60 semitones) and **fine tune** (±60 cents) offset oscillator 2 against oscillator 1. Note that fine tune's *default* is +15 cents, not zero — that is the reference plugin's init sound, and it means a patch that never touches fine tune has a permanently sharp second oscillator. Deliberate for width; wrong for an organ.

**Key tracking** off makes oscillator 2 play a fixed pitch regardless of the note.

**Mix** crossfades the two: `out = osc1·(1−m) + osc2·m`.

**Sub oscillator** — one or two octaves below oscillator 1, with its own waveform. Raising it does not raise the total level; the mix is scaled to compensate.

**Cross modulation:**

- **FM** — oscillator 2 modulates oscillator 1. This is *frequency* modulation, not phase modulation: the displacement accumulates into the running phase, so the phase carries the integral of the modulator.
- **Ring** — the two outputs are multiplied. Produces sum and difference frequencies, which are generally inharmonic; this is where bell and metallic tones come from.
- **Sync** — oscillator 1 is the master. Every time it completes a cycle it resets oscillator 2's phase. Sweeping oscillator 2's pitch under sync gives the classic tearing sync lead.

FM and ring are mutually exclusive; ring takes precedence.

### Filter

Five types: **LP12, LP24, HP12, BP12** and **LPDL**, the diode ladder added in v1.13 beta 2. Cutoff, resonance, saturation, keyboard tracking, envelope amount, and its own ADSR.

Two notes on what those actually are, both settled by measurement rather than by documentation:

- **State 3 is a band pass, not the 24 dB high pass the English manual describes.** The two manuals disagree — the Japanese one for the same version calls it a 12 dB band pass. Driving noise through it settles it: its pass band is bounded at *both* ends and tracks the knob (339–761 Hz at one setting, 1356–3417 Hz at another), falling about 6 dB per octave on each side. A high pass does not fall above its corner.
- **LPDL is currently approximated by the 24 dB low pass**, which is what the changelog calls it close to, pending a real ladder model. Its measured slope is 12–14 dB per octave with a corner well below the other types' for the same setting, so it is honestly neither of the slopes this filter has.

A **notch** response exists in the DSP layer and is reachable through the engine, but no Synth1 filter state selects it — the reference has no notch, and inventing a mapping to reach it would corrupt every patch that uses a real state.

**Keyboard tracking** moves the cutoff with the note. At full tracking a patch sounds equally bright everywhere; at zero, high notes get progressively duller because the same cutoff removes proportionally more of them. Most acoustic instruments sit somewhere in between, which is why partial tracking sounds natural.

**Saturation** is a soft nonlinearity around the filter, with an output trim that keeps the perceived level roughly constant as it rises.

### Amplifier

ADSR, gain, velocity sensitivity, pan.

Attack is **linear**; decay and release are **exponential approaches**. That split is deliberate — a linear attack reaches exactly 1.0 in finite time, so "attack finished" is a state the generator can enter, while an exponential decay gives the familiar shape without needing to be told where it is going.

### Modulation envelope

A third envelope, with attack and decay only, routed to one of: **oscillator 2 pitch** (up to 24 semitones), **FM amount**, or **pulse width**. This is what makes a pitch-swept sync lead or an FM bell whose brightness decays.

### LFO 1 and LFO 2

Six waveforms: sawtooth, triangle, sine, square, sample & hold, smoothed random. Each has a destination, depth, speed, optional tempo sync and key sync.

LFO waveforms are **not** band-limited, unlike the audio oscillators. That is intentional: an LFO wants its exact corners, and PolyBLEP overshoot on a square LFO would be an audible pitch or cutoff blip rather than an anti-alias measure.

### Arpeggiator

Four patterns: **up, down, up-down, random**. Four octave-range settings. Gate length. Nineteen rhythmic divisions from a whole note down to 1/24 of a beat.

Up-down has `notes × 2 − 2` steps — the top and bottom notes are not repeated when the direction turns. The octave range stacks whole copies of the chord rather than interleaving.

The arpeggiator is the one section that needs musical time. It reads the host's tempo; a host that never sets one gets 120 BPM.

### Effects

- **Delay** — three types including ping-pong, twenty time divisions, feedback, tone, spread, dry/wet
- **Chorus** — three types, delay time, depth, rate, feedback, level
- **Equaliser** — a parametric band: tone, frequency, level (±25 dB), Q
- **Effect unit** — one slot, ten types: three distortions (`a.d.1`, `a.d.2`, `d.d.`), a decimator, a ring modulator, a compressor, and four phasers

The effect unit is the least documented part of the original: the English readme does not mention it, the Japanese manual names only the first six, the four phasers arrived in v1.07 and the table was never updated — and no patch in the original factory bank switches it on. Everything Quesynth does here comes from direct probing rather than from any bank.

---

← [Synthesis theory](Synthesis-Theory) · [Banks and patches](Banks-And-Patches) →
