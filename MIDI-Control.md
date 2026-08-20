# MIDI control

There is a standard for most of this, and where there is one it is followed rather than invented.

Everything below works in the browser, in the VST3 and in the CLAP — but by three different routes, because the two plugin formats do not deliver these messages the way a browser does, or the same way as each other. That is described at the end.

---

## Fixed by the specification

These are not assignable. They are what the specification says these messages mean, and a controller that sends them expects them to work.

| | |
|---|---|
| **Program Change** | selects a patch, 0–127 — one per slot |
| **CC 0** and **CC 32** | Bank Select, coarse and fine |
| **CC 1** | modulation wheel |
| **CC 7** | master volume |
| **Pitch bend** | pitch, over the bend range set in the Master section |

Program Change is the reason a bank holds a hundred and twenty-eight slots, and the reason an empty slot is still a slot: program 47 has to select *something*, and the same something every time. See [Banks and patches](Banks-And-Patches).

Bank Select is particular about order, and the order is the specification's: the pair of controllers sets a **pending** bank and does nothing else. The Program Change that follows is what acts on it, and the bank is `MSB × 128 + LSB`. A bank select on its own changes nothing.

> The plugins hold one bank, so a Bank Select for any other is remembered and then ignored. Silently playing the wrong sound is worse than playing none.

---

## The Sound Controllers

The MIDI 1.0 controller assignments name a handful of controllers for exactly the things a synthesiser has. These are the numbers a hardware controller's knobs send when it is set to "filter" and "envelope", so honouring them means a keyboard works on being plugged in rather than after being taught:

| | | |
|---|---|---|
| **CC 71** | Timbre / Harmonic Content | filter resonance |
| **CC 72** | Release Time | amplifier release |
| **CC 73** | Attack Time | amplifier attack |
| **CC 74** | Brightness | filter cutoff |
| **CC 75** | Decay Time | amplifier decay |
| **CC 93** | Effects 3 Depth | chorus level |
| **CC 10** | Pan | pan |

Those are the defaults. Every one of them can be changed, and any other controller can be assigned.

---

## Configure

**CONFIG** in the strip. The fixed assignments above are shown and not offered for editing; the rest is yours.

- **Learn** — press it on a row, then move a controller. That controller takes the row.
- **Remove** — unbind one.
- **Add an assignment** — the first controller that is neither taken nor spoken for.
- **Standard** — back to the specification's own assignments.

A binding here drives the parameter the way turning its knob does, and it is deliberately **not** the engine's own controller assignment. Parameters 86 to 89 route two controllers of the patch's choosing, and those are patch data — saved and loaded with the sound. A controller is part of the desk, not part of the patch: it should not change when the patch does.

In the browser the assignments are remembered in local storage.

---

## How each build receives them

Worth knowing, because the differences are not small and they explain what works where.

### The browser

Web MIDI, straight into the panel. Every message arrives as it was sent.

Audio cannot start until you touch the page — every browser requires a gesture first — and on iOS specifically the gesture has to be one WebKit counts: `touchend`, `click` or `keydown`. A `touchstart`, and the `pointerdown` derived from it, does not grant it.

### CLAP

Raw MIDI, read directly. A controller goes to the engine, where the patch's own two assignments route it; nothing is swallowed on the way, because which controllers matter is the patch's decision.

### VST3

VST3 has **no event for a controller message at all**, and none for a Program Change either.

For controllers, a host asks `IMidiMapping` — once — which parameter each controller moves, and from then on a controller arrives as an ordinary parameter change: automatable, drawn on a lane, saved with the project. A plugin that does not implement it never hears a controller.

For programs, a host converts the message into a change to a parameter carrying `kIsProgramChange`. And that flag is not enough on its own: what a host looks for first is a **unit owning a program list**, through `IUnitInfo`. With no list there is nothing to change to, so the message is never routed — and nothing anywhere says why. Both Ableton and Bitwig ignored program changes entirely until the list existed.

---

← [Banks and patches](Banks-And-Patches) · [The mathematics](Mathematics) →
