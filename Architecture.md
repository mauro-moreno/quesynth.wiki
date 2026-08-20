# Architecture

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

← [Patch and bank formats](Patch-Formats) · [How any of this is known to be right](Verification) →
