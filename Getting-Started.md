# Getting started

### In a browser

Open https://mauro-moreno.github.io/quesynth/ and touch the panel. Audio cannot start until you do — every browser requires a gesture before it will make sound, so the engine boots on your first tap, click or keypress.

Play with the on-screen keyboard (**KEYS**), your computer keyboard, or a MIDI controller (**MIDI**).

### As a VST3 plugin

Download the release, copy the whole `Quesynth.vst3` **folder** into `C:\Program Files\Common Files\VST3`, and rescan in your DAW.

The folder is the plugin. The interface lives inside it at `Contents\Resources\ui`, so copying only the `.vst3` file out gives you an instrument that plays but shows the host's generic controls instead of its own panel. The editor needs Microsoft Edge WebView2, which is already present on current Windows; without it the plugin still loads and plays and only the panel is missing.

---

← [Home](Home) · [Synthesis theory](Synthesis-Theory) →
