# How any of this is known to be right

Quesynth is developed against the original plugin as an oracle. `tools/s1probe` hosts the real VST and drives it — rendering the same patch through both engines and comparing spectrum, envelope, level and null depth.

The habit that matters, learned the hard way and more than once:

> **A test that builds its input with the same code that reads it cannot fail.**

Two bugs got through exactly that way. An event struct laid out wrongly made the plugin silent, and the test host missed it because it *wrote* events through the same wrong struct. Later, a check on generated patches skipped display-keyed parameters — which is precisely the class of parameter that then went wrong.

The same applies to measurement. Three metrics used to tune the factory bank were wrong before they were right:

- Autocorrelation "tonality" penalised **low fundamentals**, because too few periods fit its window — making a sub oscillator two octaves down score worse than the same sub one octave up at every waveform.
- Levelling on whole-render RMS penalised anything **percussive**, because most of a pluck's window is silence.
- A harmonic window measured in **hertz** penalised **detuned** oscillators, because a fixed width is wide in cents at the fundamental and narrow at the tenth harmonic.

Each of those produced a clean, plausible, entirely wrong table. When a measurement and your ears disagree, suspect the measurement.

---

← [Architecture](Architecture) · [Home](Home) →
