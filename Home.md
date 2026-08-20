# Quesynth

A Synth1-compatible subtractive synthesiser written in [Odin](https://odin-lang.org), validated by null-testing against the original plugin.

> **Read this first.** Synth1 is battle-tested software with two decades of use behind it. Quesynth is an experiment: a study in rebuilding an instrument from measurement rather than from documentation. If you want to *make music*, use Synth1. If you want to know how a synthesiser works from the inside, read on.

**Try it in a browser:** https://mauro-moreno.github.io/quesynth/

---

## Contents

- [What it is](#what-it-is)
- [Getting started](#getting-started)
- [The signal path](#the-signal-path)
- [Synthesis theory, as this instrument implements it](#synthesis-theory-as-this-instrument-implements-it)
- [The panel, section by section](#the-panel-section-by-section)
- [The mathematics](#the-mathematics)
- [How parameters are stored](#how-parameters-are-stored)
- [Patch archetypes](#patch-archetypes)
- [Patch and bank formats](#patch-and-bank-formats)
- [Architecture](#architecture)
- [How any of this is known to be right](#how-any-of-this-is-known-to-be-right)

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

## Getting started

### In a browser

Open https://mauro-moreno.github.io/quesynth/ and touch the panel. Audio cannot start until you do — every browser requires a gesture before it will make sound, so the engine boots on your first tap, click or keypress.

Play with the on-screen keyboard (**KEYS**), your computer keyboard, or a MIDI controller (**MIDI**).

### As a VST3 plugin

Download the release, copy the whole `Quesynth.vst3` **folder** into `C:\Program Files\Common Files\VST3`, and rescan in your DAW.

The folder is the plugin. The interface lives inside it at `Contents\Resources\ui`, so copying only the `.vst3` file out gives you an instrument that plays but shows the host's generic controls instead of its own panel. The editor needs Microsoft Edge WebView2, which is already present on current Windows; without it the plugin still loads and plays and only the panel is missing.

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

## Synthesis theory, as this instrument implements it

### Subtractive synthesis

The premise: start with a waveform richer in harmonics than you want, then *remove* what you don't want. A sawtooth contains every harmonic of its fundamental, falling at 1/n. A low-pass filter takes the top off. Move the cutoff over time with an envelope and you have the shape of almost every classic synthesiser sound.

The three questions any subtractive patch answers are:

1. **What is the raw tone?** — oscillator waveform, mix, detune, sub
2. **What is removed, and when?** — filter type, cutoff, resonance, filter envelope
3. **What is the shape in time?** — amplitude envelope, and anything modulating the first two

### Why waveforms alias, and what is done about it

A mathematically ideal sawtooth has infinite harmonics. Sampled at 48 kHz, every harmonic above 24 kHz **folds back** into the audible range at a frequency that is not a harmonic of anything — inharmonic, metallic, and worse the higher you play. This is aliasing, and a naive `phase * 2 - 1` sawtooth is full of it.

Quesynth uses **PolyBLEP** (polynomial band-limited step). The insight: a sawtooth is a straight ramp everywhere except at the instant it jumps, and *all* the aliasing comes from that jump. So you only correct near the discontinuity — a two-sample polynomial patch that approximates the difference between an ideal band-limited step and the naive one.

The result, measured across the keyboard: **0.0% inharmonic energy** from MIDI 36 to 108. The formula is in [The mathematics](#the-mathematics).

### Why a filter resonates

A resonant filter is a damped oscillator being pushed by the input. Damping is `k = 1/Q`. As `k` falls toward zero the filter rings longer at its cutoff frequency, until at the limit it would oscillate on its own. That ringing peak is *added* energy: raising resonance makes a patch louder as well as sharper, which is why resonance and level cannot be adjusted independently by ear.

Quesynth uses a **topology-preserving transform state-variable filter** (TPT SVF), which gives all four responses from one set of coefficients and one pair of integrator states. That is why it is not a ladder: a ladder would need a second implementation to reach band pass and notch at all.

24 dB per octave is **two 12 dB sections in series**, not a single fourth-order design. The two are not interchangeable, and the difference costs in two places: each section takes the square root of the requested damping, because a cascade multiplies resonances; and the 24 dB path needs its own damping curve, because a pair of two-pole resonances is not the shape of one four-pole resonance under any sharing of the damping.

### Modulation

Three things generate control signals: the two LFOs (free-running or locked to tempo) and the modulation envelope (a third envelope with no fixed job). Each is routed to a destination. Modulation *sums* rather than overrides — two sources aimed at the cutoff both move it.

---

## The panel, section by section

### Oscillators

**Oscillator 1** — sine, sawtooth, pulse, triangle.
**Oscillator 2** — sawtooth, pulse, triangle, **noise**. No sine; oscillator 1 has no noise. The two sets differ by one entry at each end.

> ⚠️ The two oscillators number their waveforms differently. Oscillator 1's four states are displayed `0`–`3`; oscillator 2's are displayed `1`–`4`. See [How parameters are stored](#how-parameters-are-stored) — this is not cosmetic, and it is the single easiest way to build a patch that plays noise when you asked for a sawtooth.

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

## The mathematics

### Pitch

```
hz(note) = 440 · 2^((note − 69) / 12)
```

Cents convert as `semitones = cents / 100`, so a detune of `c` cents multiplies frequency by `2^(c/1200)`.

### PolyBLEP

The phase increment per sample is `dt = f / fs`, clamped so `f ≤ 0.49·fs`. That cap keeps the correction width under 1/2, which is the condition for the two branches below not to overlap; past it the residual is a discontinuity the correction cannot express, and it folds back as broadband noise.

For phase `t` on 0..1:

```
              ⎧  2x − x² − 1        where x = t/dt,        if t < dt
polyblep(t) = ⎨  x² + 2x + 1        where x = (t−1)/dt,    if t > 1 − dt
              ⎩  0                                          otherwise
```

A sawtooth is then `2t − 1 + polyblep(t)`. A pulse of width `w` is the difference of two sawtooths, each carrying its own correction, so both edges stay band-limited.

### The filter

Coefficients, recomputed only when cutoff or resonance moves:

```
g  = tan(π · fc / fs)
k  = 1 / Q                      (damping)
a1 = 1 / (1 + g·(g + k))
a2 = g · a1
```

`g` is the *pre-warped* cutoff — the tangent maps the analogue frequency onto the digital one so the corner lands where it was asked for, rather than being squashed toward Nyquist as a naive bilinear transform would leave it.

The section is unconditionally stable for any `k > 0`; that is the point of the topology. The floor of `k = 0.001` is not a stability limit but a precision one: at the bottom of the cutoff range `g = tan(π·10/48000) ≈ 6.5×10⁻⁴`, so `k = 0.001` contributes about 6.5×10⁻⁷ to a denominator near 1 — roughly five times `f32`'s epsilon. Below that the damping is whatever the rounding leaves, which is a coin toss rather than a filter setting, so it is refused rather than silently altered.

For 24 dB, each of the two cascaded sections takes `√k`, because resonances multiply through a cascade.

### Envelopes

Attack is linear: `step = 1 / (seconds · fs)` per sample.

Decay and release are one-pole exponential approaches:

```
coef = e^(−span / (seconds · fs))        span = ln(1000) = 6.9078
```

`ln(1000)` means the segment falls 60 dB in its tabled time. The envelope is declared finished below `10⁻⁴` (−80 dB) — without a floor an exponential release never terminates and a voice never frees, which would silently turn polyphony into a leak.

> A measured caveat: the reference's *release* ratio came back at 8.92 across settings, close to this exponential, while its *decay* came back at 5.5 — so the decay's true shape is not quite this curve. The two constants are kept separate for that reason even though they currently hold the same value.

### Velocity

```
attenuation_dB = 29.77 · sensitivity · (1 − velocity)
gain           = 10^(−attenuation_dB / 20)
```

The 29.77 dB depth is measured. An earlier guess reached 42 dB at full sensitivity, which was wrong in both directions.

### Unison

Detune spans 50 cents across the knob: `cents = 50 · position`. The stack is summed, so it is scaled by

```
1 / √n
```

for `n` voices — without which a unison of eight would be eight times louder than a single voice.

### Mixing

```
osc mix:   out = osc1·(1 − m) + osc2·m
sub:       out = out·(1 − 0.5·g) + sub·g
FM:        phase₁ += increment₁ + osc2 · index · 0.5
```

The sub law comes from the original's own version history: *"When the amount of the suboscillator is raised, the entire volume is automatically adjusted not to grow."*

### Arpeggiator divisions

The original names its nineteen steps in a notation that turns out to be plain arithmetic: `(N)` is a 1/N note and therefore `4/N` beats, `(a)+(b)` is the sum, and `(N)/3` is that value divided by three.

That last one is worth stating because it is **not** the usual triplet convention — a musician writing "quarter triplet" means two thirds of a quarter, while this means one third of it. `(1)/3` measured 1.332 beats; 4/3 is 1.3333, and two thirds of a whole note would have been 2.667.

| # | Step | Beats |
|---:|---|---:|
| 1 | `(1)` | 4 |
| 2 | `(2)+(4)+(8)` | 3.5 |
| 3 | `(2)+(4)` | 3 |
| 4 | `(2)` | 2 |
| 5 | `(4)+(8)+(16)` | 1.75 |
| 6 | `(4)+(8)` | 1.5 |
| 7 | `(1)/3` | 4/3 |
| 8 | `(4)` | 1 |
| 9 | `(8)+(16)+(32)` | 0.875 |
| 10 | `(8)+(16)` | 0.75 |
| 11 | `(2)/3` | 2/3 |
| 12 | `(8)` | 0.5 |
| 13 | `(16)+(32)` | 0.375 |
| 14 | `(4)/3` | 1/3 |
| 15 | `(16)` | 0.25 |
| 16 | `(8)/3` | 1/6 |
| 17 | `(32)` | 0.125 |
| 18 | `(16)/3` | 1/12 |
| 19 | `(32)/3` | 1/24 |

---

## How parameters are stored

Quesynth has 99 parameters. Each is an integer, but **what that integer means is not uniform**, and this is the most common source of patches that are subtly not the patch you meant.

### Positional versus display-keyed

- **Positional** — the stored integer is an index into the parameter's list of states. Value 0 is the first state.
- **Display-keyed** — the stored integer *is the number shown on the display*. If a control shows `1`–`4`, there is no state `0`.

Which one applies was **measured per parameter**, not inferred. Oscillator 1's waveform is display-keyed showing `0`–`3`; oscillator 2's is display-keyed showing `1`–`4`. Written 0-based like its neighbour, every oscillator 2 waveform in an early version of the factory bank named the wrong shape, and the ones set to `0` fell off the bottom of the table entirely.

### What happens off the end

Two behaviours, again measured per parameter:

- **`Clamp_To_Top`** — saturate at the top state, at both ends. This is why an out-of-range oscillator 2 waveform becomes *noise*: it clamps to state 4.
- **`Continue_Grid`** — keep walking the uniform grid, which runs past 1.0. Amplitude sustain works this way, and its own default of 107 is already past the table's top of 100 — so a sustain above "full" is a legitimate setting, not a mistake.

Nothing errors in either case. A bank generates, the patches render, and the sound is quietly not the one asked for. If you are generating patches programmatically, validate against the parameter's real state list.

### Non-linear display tables

Display tables are not uniform. Oscillator 2's pitch table repeats entries, so `64 + 12` is **+11 semitones**, not +12 — +12 is at 77. Always look up the value that produces the display you want; never compute it.

---

## Patch archetypes

The factory bank is sixteen patches, each built to demonstrate one part of the instrument. They are deliberately plain — this is a reference set, not a sound library.

Every patch is levelled to within about a decibel of **−22 dBFS**, measured over its loudest 300 ms, with headroom for a six-note chord. Whole-render RMS is not used, because a pluck that decays in 200 ms and a pad that holds for three seconds can sit equally loud under the hand and still read twenty decibels apart.

| Patch | Demonstrates |
|---|---|
| **Strings** | unison, chorus, a slow filter envelope |
| **Pad** | a tempo-synced LFO on the cutoff, long everything |
| **Solo Lead** | monophonic play with portamento, and the delay in ping-pong |
| **Bass** | the sub oscillator and a fast filter envelope, dry |
| **Pluck** | a short decay with heavy key tracking, and velocity |
| **Bells** | FM, with the modulation envelope driving the FM amount |
| **Organ** | the sub oscillator as a drawbar, full sustain, no envelope |
| **Brass** | a filter envelope with an attack on it, and the equaliser |
| **Arp** | the arpeggiator: up and down, two octaves, sixteenths |
| **Sweep** | noise on oscillator 2 under a band pass, LFO on the cutoff |
| **Sync Lead** | oscillator sync, swept by the modulation envelope |
| **Ring Bell** | ring modulation, and the pulse width under the mod envelope |
| **Wobble** | a square LFO locked to the beat, which is the whole patch |
| **Noise Perc** | a high pass on noise with no sustain at all |
| **Phaser Pad** | the effect unit, on one of its four phasers |
| **Ladder Lead** | the ladder filter driven into its saturation |

### The archetypes, and how to build them

**Pad / Strings — sustained, wide.** Slow attack, high sustain, long release. Width comes from *detuning against yourself*: unison voices spread a few cents apart, or two oscillators slightly out of tune. Beating between near-identical pitches is what the ear hears as "lush".

The trap: width stages multiply. Four unison voices of two detuned saws, opened wide by a filter envelope and run through both chorus and delay, is twenty-four saws at full brightness — and that is heard as *noise*, not as an ensemble. Pick one or two smearing stages, not five.

**Bass — short, dark, mono-ish.** A fast filter envelope with a low sustain gives the initial thump; the sub oscillator supplies weight the fundamental alone cannot. Keep it dry: reverb and delay on a bass patch blur the attack that makes it read as a bass at all.

**Pluck — decay only.** No sustain. The whole patch is attack and decay on both the amplitude and the filter. Heavy keyboard tracking makes high notes shorter and brighter, which is what plucked strings actually do.

**Lead — cutting, monophonic.** Portamento between notes, one strong oscillator, resonance high enough to give a formant peak. Delay for space, but keep the dry signal dominant or it stops sounding like one instrument.

**Bell / metallic — inharmonic.** This is the one archetype subtractive synthesis cannot reach by filtering, because filtering only removes harmonics that are already harmonic. Two routes:

- **FM** — a modulator at a non-integer ratio produces sidebands at `carrier ± n·modulator`, which are inharmonic unless the ratio is a whole number. Put the modulation envelope on the FM amount and the brightness decays like a struck object.
- **Ring modulation** — sum and difference frequencies, always inharmonic unless the two are related.

Bells also want a fast attack and a long, smooth decay with no sustain.

**Organ — steady state.** No envelope worth the name: instant attack, full sustain, short release. Character comes entirely from the mix of octaves, which is what a drawbar is. Everything must be *exactly* in tune — an organ is the least forgiving archetype for a stray detune, because with no envelope movement there is nothing to hide beating behind.

**Percussion — noise plus a filter.** Noise on oscillator 2, no sustain, a very short amplitude decay. The filter chooses the character: high pass for hats, band pass for snares, low pass for toms. Pitch is almost irrelevant.

**Sweep / texture — the modulation is the patch.** A band pass on noise with an LFO on the cutoff. Worth knowing before you build one: a band pass costs about **25 dB** against the same patch through a low pass, because noise spread across the spectrum loses most of its energy to a narrow window. That is what a band pass is *for*, but it means the level has to be made back somewhere — after the filter, not before it.

**Distorted / driven — gain staging matters.** The single most useful thing to understand here: **the amplifier is downstream of the filter.** If a patch distorts because its filter envelope is driving a resonant filter across its whole range, turning down the amplifier makes it quieter and *exactly as distorted*. Fix distortion where it is made.

---

## Patch and bank formats

### `.sy1` — the reference format

Quesynth reads Synth1's own patch files directly, including the pre-1.07 upgrade path: files written at version 105 have parameters 21, 37, 52, 54 and 55 remapped, and the envelope curve for 16, 18, 26 and 28 converted, exactly as the original does when it opens an old patch.

`.zip` banks of `.sy1` files load too.

### `quesynth.patch` / `quesynth.bank` — JSON

Name-keyed rather than index-keyed, so a patch file is readable and diffable:

```json
{
  "format": "quesynth.patch",
  "version": 1,
  "name": "Strings",
  "parameters": {
    "osc1 shape": 1,
    "osc2 shape": 1,
    "filter type": 1,
    "*filter freq": 58
  }
}
```

Rules: values are the **stored integers**, not display values. A patch is **complete, not sparse** — every parameter is written. An unknown parameter name is an error rather than something to skip; a missing one takes its default.

A bank is the same with a `patches` array.

---

## Architecture

Three layers, strictly ordered:

```
layer 2   hosts      VST3 · CLAP · WebAssembly · standalone      + ui/ (the panel)
layer 1   engine     voices, parameters, patch binding
layer 0   core       oscillators, filters, envelopes, LFOs, effects
```

- **Layer 0** (`src/dsp`) is pure DSP. No allocation, no I/O, no knowledge of parameters or patches.
- **Layer 1** (`src/engine`) owns voices and the mapping from the 99 stored integers onto DSP settings.
- **Layer 2** (`hosts/*`) is everything that talks to the outside world. Only this layer may touch the filesystem.

`ui/` is shared by every host and names none of them. The same HTML panel is the VST3 editor (in a WebView2 window), the browser instrument, and the standalone interface. A host provides a bridge; the panel does not know which one it is talking to.

---

## How any of this is known to be right

Quesynth is developed against the original plugin as an oracle. `tools/s1probe` hosts the real VST and drives it — rendering the same patch through both engines and comparing spectrum, envelope, level and null depth.

The habit that matters, learned the hard way and more than once:

> **A test that builds its input with the same code that reads it cannot fail.**

Two bugs got through exactly that way. An event struct laid out wrongly made the plugin silent, and the test host missed it because it *wrote* events through the same wrong struct. Later, a check on generated patches skipped display-keyed parameters — which is precisely the class of parameter that then went wrong.

The same applies to measurement. Three metrics used to tune the factory bank were wrong before they were right:

- Autocorrelation "tonality" penalised **low fundamentals**, because too few periods fit its window — making a sub oscillator two octaves down score worse than the same sub one octave up at every waveform.
- Levelling on whole-render RMS penalised anything **percussive**, because most of a pluck's window is silence.
- A harmonic window measured in **hertz** penalised **detuned** oscillators, because a fixed width is wide in cents at the fundamental and narrow at the tenth harmonic.

Each of those produced a clean, plausible, entirely wrong table. When a measurement and your ears disagree, suspect the measurement.
