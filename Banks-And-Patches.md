# Banks and patches

A bank is a hundred and twenty-eight slots. Always, however few of them hold a sound.

That number is not decoration. MIDI's Program Change message carries 0–127, so a fixed row of slots is what makes a patch addressable by *number* rather than only by name — "program 47" means the same thing to a set list, to a sequencer and to you. It is also what gives a new sound somewhere to go: a bank only as long as the sounds already in it has no empty slots, and so no way to grow.

An empty slot is still a slot. It loads as **Init** rather than being skipped, because skipping would make the empty ones invisible to the ‹ › arrows and leave no way to arrive at one in order to save into it.

---

## The strip

Along the foot of the panel:

| | |
|---|---|
| **‹ ›** | previous and next slot, wrapping at both ends |
| **the name** | which patch is loaded, and out of which bank — click it to open the browser |
| **WRITE** | put the sound you have into a slot |
| **CONFIG** | what the controllers do, and the manual |
| **VOL** | master volume, which is not a patch parameter |

---

## The browser

Click the patch name. Banks down the left, slots down the right in numbered columns filling downward — 000–063 in the first column, 064–127 in the second — so a run of numbers stays vertically adjacent and "somewhere in the forties" is findable by eye.

Click a slot to load it, double-click to load it and close. **Search** filters the bank list by name; with a hundred and seventy-five banks open that is the difference between a list and a haystack.

Three buttons above the bank list:

- **New** — an empty bank, 128 slots with nothing in them, to write into.
- **Add** — a bank from a file: a `.json` bank, a `.zip` of patches, or one `.sy1`.
- **Folder** — a directory of `.sy1` files, which is how the reference keeps its own banks.

And along the foot:

- **EXPORT** — write the open bank to a file you choose. In a plugin that means your Downloads folder.
- **KEEP** — make the open bank the one this instrument comes back to. Plugins only; see [where things are kept](#where-things-are-kept).
- **DONE** — close.

---

## Writing a sound into a slot

**WRITE** opens the browser in a different mode, and the difference is the whole reason there are two.

In the browser, clicking a slot **loads** it. In write mode, clicking a slot **chooses a destination and loads nothing**. That has to be so: the sound being written is the one currently in the engine, so a browser that loaded on click would overwrite it the moment you went looking for somewhere to put it — you would arrive at the slot having already lost what you came to save. It is why hardware has a Write button rather than a Save item in a menu.

The name offered is the **sound's**, not the slot's. The other way round is a trap: aim at a slot holding "Strings", write an organ into it without reading the field, and the bank now has an organ called Strings.

The destination is marked in amber, distinct from the slot you are playing. In write mode those are not the same thing and confusing them is how a patch gets overwritten.

---

## What it reads

Four shapes, because a Synth1 bank exists as all of them:

| | |
|---|---|
| `.json` | a `quesynth.bank` or `quesynth.patch` document — this project's own format |
| `.zip` | an archive of `.sy1` files: one bank |
| a folder | a directory of `.sy1` files: one bank, ordered by file name |
| `.zip` of `.zip`s | the published collection — a hundred and seventy-five banks in one file |
| `.sy1` | one patch. It arrives as the sound you are playing, not as a bank |

File names are compared **numerically**, so `10 Gamma` sorts after `2 Beta` rather than between `1` and `2`. Sorting them as plain text is what puts a bank's hundredth patch third, and the numbering in those names is the point of them.

An archive of archives is **listed, not read**. Opening all of them would be eleven megabytes of inflating and some twenty thousand patches built in order to show a hundred and seventy-five names, and only one is ever wanted at a time — so each row keeps the bytes of its own archive and opens it when it is picked. Listing the collection takes about 3 ms; opening one of its banks about 80 ms.

---

## Where things are kept

Three builds, three answers, and the difference is not arbitrary: it follows who owns the persisting.

### In a browser

Local storage, and only two things:

- **the current sound** — always. It is what you were in the middle of, and losing it to a page reload is the one thing that actually costs work.
- **the factory bank** — because it is the bank that ships with the page, and so the one anybody experimenting writes into.

Banks you opened from a file are not kept. They are already on disk, under their own names.

### In a plugin

The **current sound** is saved by the host, into the project, through the mechanism each format provides for it — `getState`/`setState` in VST3 and CLAP. That is what a DAW expects, and a panel that also wrote its own copy would be a second version of the same state, restored in an order neither side controls.

The **bank** is a file, because nothing in either plugin format saves one. A bank is not part of a song; it is part of the instrument, the way it is on hardware.

```
%LOCALAPPDATA%\Quesynth\user-bank.json
```

One file, shared by both formats. That is a decision: a sound written into slot 40 from a VST3 should be in slot 40 in the CLAP, because that is what a slot number is supposed to mean. The cost is that two instances saving at the same moment is last-writer-wins, which is worth stating and is not worth a lock — writing a patch is something a person does, one at a time.

### What gets written, and when

The panel tells the plugin about the bank **whenever it changes** — loaded, switched, written into — because a plugin selecting programs out of a bank the panel is not showing means one program number is two different sounds.

Writing to the file is a separate question with a different answer:

- Writing a patch into **your own bank** saves it.
- Opening somebody else's bank does **not**. Browsing a `.zip` should not overwrite what you had.
- **KEEP** is how you say "this one is mine now" — the sentence that was missing, and the obvious thing to want after picking one bank out of a hundred and seventy-five.

If the file is missing or unreadable, the bank compiled into the plugin is used and the file is left alone — refusing to start an instrument over a convenience file would be worse than forgetting.

---

← [The panel](The-Panel) · [MIDI control](MIDI-Control) →
