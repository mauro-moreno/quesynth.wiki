# The mathematics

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

← [MIDI control](MIDI-Control) · [How parameters are stored](Parameter-Storage) →
