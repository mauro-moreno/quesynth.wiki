# Patch and bank formats

### `.sy1` — the reference format

Quesynth reads Synth1's own patch files directly, including the pre-1.07 upgrade path: files written at version 105 have parameters 21, 37, 52, 54 and 55 remapped, and the envelope curve for 16, 18, 26 and 28 converted, exactly as the original does when it opens an old patch.

A bank arrives as any of four things, and all four load: a `.zip` of `.sy1` files, a folder of them, a `.zip` of those zips — the published collection is a hundred and seventy-five banks in one file — or this project's own JSON. See [Banks and patches](Banks-And-Patches#what-it-reads).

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

A bank is the same with a `patches` array — and an empty slot in it is written as `null` rather than skipped. That is what keeps the numbering: a patch in slot 41 has to still be 41 after a round trip, and a reader that dropped the gaps would shift every later patch down by one.

---

← [Patch archetypes](Patch-Archetypes) · [Architecture](Architecture) →
