# Synthesis theory

### Subtractive synthesis

The premise: start with a waveform richer in harmonics than you want, then *remove* what you don't want. A sawtooth contains every harmonic of its fundamental, falling at 1/n. A low-pass filter takes the top off. Move the cutoff over time with an envelope and you have the shape of almost every classic synthesiser sound.

The three questions any subtractive patch answers are:

1. **What is the raw tone?** — oscillator waveform, mix, detune, sub
2. **What is removed, and when?** — filter type, cutoff, resonance, filter envelope
3. **What is the shape in time?** — amplitude envelope, and anything modulating the first two

### Why waveforms alias, and what is done about it

A mathematically ideal sawtooth has infinite harmonics. Sampled at 48 kHz, every harmonic above 24 kHz **folds back** into the audible range at a frequency that is not a harmonic of anything — inharmonic, metallic, and worse the higher you play. This is aliasing, and a naive `phase * 2 - 1` sawtooth is full of it.

Quesynth uses **PolyBLEP** (polynomial band-limited step). The insight: a sawtooth is a straight ramp everywhere except at the instant it jumps, and *all* the aliasing comes from that jump. So you only correct near the discontinuity — a two-sample polynomial patch that approximates the difference between an ideal band-limited step and the naive one.

The result, measured across the keyboard: **0.0% inharmonic energy** from MIDI 36 to 108. The formula is in [The mathematics](Mathematics).

### Why a filter resonates

A resonant filter is a damped oscillator being pushed by the input. Damping is `k = 1/Q`. As `k` falls toward zero the filter rings longer at its cutoff frequency, until at the limit it would oscillate on its own. That ringing peak is *added* energy: raising resonance makes a patch louder as well as sharper, which is why resonance and level cannot be adjusted independently by ear.

Quesynth uses a **topology-preserving transform state-variable filter** (TPT SVF), which gives all four responses from one set of coefficients and one pair of integrator states. That is why it is not a ladder: a ladder would need a second implementation to reach band pass and notch at all.

24 dB per octave is **two 12 dB sections in series**, not a single fourth-order design. The two are not interchangeable, and the difference costs in two places: each section takes the square root of the requested damping, because a cascade multiplies resonances; and the 24 dB path needs its own damping curve, because a pair of two-pole resonances is not the shape of one four-pole resonance under any sharing of the damping.

### Modulation

Three things generate control signals: the two LFOs (free-running or locked to tempo) and the modulation envelope (a third envelope with no fixed job). Each is routed to a destination. Modulation *sums* rather than overrides — two sources aimed at the cutoff both move it.

---

← [Getting started](Getting-Started) · [The panel](The-Panel) →
