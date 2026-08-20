# Getting started

### In a browser

Open https://mauro-moreno.github.io/quesynth/ and touch the panel. Audio cannot start until you do — every browser requires a gesture before it will make sound, so the engine boots on your first tap, click or keypress.

Play with the on-screen keyboard (**KEYS**), your computer keyboard, or a MIDI controller (**MIDI**).

### As a plugin

Two formats, both 64-bit Windows, both with the same panel and the same sounds.

#### VST3

Download the release, copy the whole `Quesynth.vst3` **folder** into `C:\Program Files\Common Files\VST3`, and rescan in your DAW.

The folder is the plugin. The interface lives inside it at `Contents\Resources\ui`, so copying only the `.vst3` file out gives you an instrument that plays but shows the host's generic controls instead of its own panel.

#### CLAP

Copy **all three** of

```
Quesynth.clap
Quesynth-ui\
WebView2Loader.dll
```

into your CLAP directory, normally `C:\Program Files\Common Files\CLAP`.

All three, not just the `.clap`. Unlike a VST3 there is no bundle to put them in: the plugin looks for its interface in the folder beside it, and copying the `.clap` alone gives you an instrument that plays and shows the host's generic controls.

#### Either way

The editor needs the Microsoft Edge WebView2 runtime, which is already present on current Windows. Without it the plugin still loads and plays; only the panel is missing.

Your patches and your bank are kept for you — see [where things are kept](Banks-And-Patches#where-things-are-kept).

---

← [Home](Home) · [Synthesis theory](Synthesis-Theory) →
