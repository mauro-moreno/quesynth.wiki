# How parameters are stored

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

← [The mathematics](Mathematics) · [Patch archetypes](Patch-Archetypes) →
