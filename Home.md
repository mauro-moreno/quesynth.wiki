# Quesynth

*keh-SINTH*

A Synth1-compatible subtractive synthesiser written in [Odin](https://odin-lang.org), validated by null-testing against the original plugin.

> **Read this first.** Synth1 is battle-tested software with two decades of use behind it. Quesynth is an experiment: a study in rebuilding an instrument from measurement rather than from documentation. If you want to *make music*, use Synth1. If you want to know how a synthesiser works from the inside, read on.

**Try it in a browser:** https://mauro-moreno.github.io/quesynth/

---

## What it is

Quesynth is a polyphonic subtractive synthesiser with:

- **2 oscillators** plus a sub oscillator, with FM, ring modulation and hard sync between them
- **A state-variable filter** — five types, at 12 or 24 dB per octave, with saturation
- **Three envelopes** — amplitude, filter, and a free modulation envelope
- **Two LFOs**, tempo-syncable, with six waveforms each
- **Unison** of 2 to 8 voices per note, with detune, pan spread and phase spread
- **An arpeggiator** with 19 rhythmic divisions
- **Effects** — delay, chorus, a parametric equaliser, and a ten-type effect unit
- **99 parameters**, each one mapped to the reference plugin's own by measurement

It loads Synth1's `.sy1` patches and `.zip` banks directly, and has its own JSON format for both.

---

## The signal path

```
                 ┌──────────┐
   note ────────▶│  osc 1   │──┐   FM / ring / sync couple the two
                 └──────────┘  │
                 ┌──────────┐  ├──▶ mix ──▶ filter ──▶ amplifier ──▶ effects ──▶ out
                 │  osc 2   │──┘             ▲            ▲
                 └──────────┘                │            │
                 ┌──────────┐                │            │
                 │   sub    │────────────────┘            │
                 └──────────┘                │            │
                                        filter env    amp env
                                             ▲            ▲
                            LFO 1 · LFO 2 · mod env ──────┘
```

Everything left of the amplifier runs **once per voice, per unison voice**. A three-note chord in 4-voice unison is twenty-four oscillators plus twelve sub oscillators, each with its own filter. Effects run once, on the summed output.

---

## The rest of the manual

- **[Getting started](Getting-Started)** — Running it in a browser and as a VST3 plugin.
- **[Synthesis theory](Synthesis-Theory)** — Subtractive synthesis, aliasing, resonance and modulation — as this instrument implements them.
- **[The panel](The-Panel)** — Every control, section by section.
- **[Banks and patches](Banks-And-Patches)** — The hundred and twenty-eight slots, the browser, the formats it reads, and where your sounds are kept.
- **[MIDI control](MIDI-Control)** — Program changes, bank select, the Sound Controllers, and assigning your own.
- **[The mathematics](Mathematics)** — The formulas the DSP actually uses, and why each is shaped the way it is.
- **[How parameters are stored](Parameter-Storage)** — Positional versus display-keyed values, and how a patch quietly becomes the wrong patch.
- **[Patch archetypes](Patch-Archetypes)** — The sixteen factory patches, and how to build each archetype yourself.
- **[Patch and bank formats](Patch-Formats)** — The .sy1 format Synth1 writes, and Quesynth's own JSON.
- **[Architecture](Architecture)** — The three layers, and how one panel serves every host.
- **[How any of this is known to be right](Verification)** — Null testing against the original, and three metrics that were wrong before they were right.
