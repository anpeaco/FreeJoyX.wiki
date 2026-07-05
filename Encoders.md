# Encoders

FreeJoyX supports two fundamentally different kinds of rotary encoder. They
share nothing in the firmware except the name — pick the right one for how the
encoder is wired.

| | **Fast** encoder | **Slow** encoder |
|---|---|---|
| Decoded by | STM32 **hardware timer** (quadrature mode) | **Software**, polled every encoder tick |
| Wired to | Fixed timer pins (see below) | *Any* two inputs — GPIO, matrix, shift-register, GPIO-expander |
| Count | Enc 1 → TIM1 · Enc 2 → TIM4 | Up to 14 pairs |
| Drives | an **axis** value | **logical buttons** (one per direction) |
| Resolution | hardware **2× / 4×** | software **1× / 2× / 4×** |
| Configured in | *Encoders* tab (Enable + type) | *Pin Config* (tag pins `Encoder`) + *Encoders* tab (pairing) |

If you want a rotary knob to act like an **axis** (e.g. a trim wheel), use a fast
encoder. If you want each detent to fire a **button** (e.g. a HOTAS radio-step),
use a slow encoder. Most build boxes use slow encoders because they can hang off
the same shift registers as the buttons.

---

## Fast (hardware-quadrature) encoders

Two opt-in slots, counted entirely by the timer peripheral — zero CPU cost per
edge and immune to the aliasing a fast spin can cause on a polled input.

- **Enc 1** → TIM1, pins **PA8 / PA9**
- **Enc 2** → TIM4, pins **PB6 / PB7**

The pins are fixed in silicon (they are the timer's channel-1/2 inputs), so there
is nothing to route — you just tick **Enable** for the slot and wire the encoder
to those pins. Direction is flipped by swapping the two wires (or inverting the
axis it feeds).

**Output is an axis.** A fast encoder's running count becomes an analog axis
source (`Encoder 1` / `Encoder 2` in the axis dropdowns), so it moves an axis,
not a button. That means the software features below (queue mode, the button
feedback squares, the calibrator) do **not** apply to fast encoders — watch a
fast encoder move live on the **Axes** tab instead.

> **Enc 2 shares TIM4 with the TLE5011 sensor clock.** On F103 you can use one or
> the other, not both at once.

---

## Slow (software-decoded) encoders

A slow encoder is two ordinary inputs read and decoded in firmware. Because the
decode is ours, this is where all the interesting behaviour lives.

### Pairing

Tag each of the two inputs with the **`Encoder`** pin function (Pin Config /
Buttons tab), then pair them on the **Encoders** tab: each row names its own
**Pin A** and **Pin B**. **Direction is the A/B order** — the **Swap** button
exchanges the two pins to reverse a backwards-counting encoder in one click.
There is no separate "reverse" flag.

### Decode resolution — 1× / 2× / 4×

An encoder emits a 2-bit Gray code as it turns. A **detent** (the click you feel)
is one full 4-state cycle. How many button steps you get per detent is the
resolution:

```
Quadrature (one detent, CW):   00 -> 01 -> 11 -> 10 -> 00
                                ^                        ^
                                both contacts open (rest position)
```

| Mode | Steps per detent | Decoder | Use when |
|---|---|---|---|
| **1×** | 1 | Ben Buxton **full-step** state machine (rest at `00`) | Detented encoders — one click = one button press |
| **2×** | 2 | Ben Buxton **half-step** state machine | Encoders that rest between phases, or you want double the steps |
| **4×** | 4 | Every valid edge | Detentless / smooth encoders, or maximum resolution |

The 1× and 2× decoders are **finite state machines**, not simple edge counters —
they only emit a step once a full (or half) cycle settles, so they are immune to
contact bounce and never drift by a step, even at very slow rotation where a
naive decoder double-counts or misses the settle.

> **Implementation note.** FreeJoyX's tables are the *rest-at-`00`* mirror of Ben
> Buxton's published *rest-at-`11`* tables. FreeJoy normalises every button read
> to active-high (1 = pressed), so a detent — both contacts open — reads as `00`
> regardless of whether the encoder commons to GND or VCC.

### Queue mode — one clean press per detent

By default a slow encoder is *hold-style*: the button follows the step for as
long as the press timer holds it. Spin fast and the presses can smear together.

**Queue mode** (a per-encoder checkbox) instead plays out **one discrete pulse
per detent**, so a fast spin yields *N* clean presses instead of one long hold:

```
Detents:  |   |   |            (three quick CW clicks)
Pulse:    _|‾|_|‾|_|‾|_        each = ON for "Encoder press", then an OFF gap
```

- **ON time** = `encoder_press_time_ms` (default 30 ms) — wide enough for the HID
  host to sample the press reliably.
- **OFF gap** = `encoder_gap_ms` (default 20 ms) — **decoupled** from the ON time
  so a fast spin's backlog drains quickly while each press still registers a
  release. Both live in [Shifts & Timers → Timer Model](Timer-Model).
- **Reversal nets out.** If you spin one way then immediately back, the
  not-yet-played steps cancel the new opposite ones instead of both draining in
  full — the output jumps straight to the net direction.
- **Shift-aware.** A queued pulse respects the same shift-modifier / ignore-list
  gate as a normal button, so a shift-gated encoder stays silent unless its
  shift is held.

### The encoder monitor & Calibrate

The firmware exposes a per-encoder **edge monitor** (net steps, valid vs
un-decodable transitions, the last-active slot) in its params report at the full
2 kHz tick rate. The configurator's **Calibrate** dialog reads this to recommend
a resolution and queue setting from a few test clicks. See the
[configurator Encoders page](https://github.com/anpeaco/FreeJoyXConfiguratorQt/wiki/Encoders).

---

## How this differs from upstream FreeJoy

The slow-encoder path is a substantial rewrite from upstream:

| | Upstream FreeJoy | FreeJoyX |
|---|---|---|
| Pairing | **Positional zip** — you set `Encoder A` / `Encoder B` button types and they were paired by slot order. Adding buttons could silently re-pair an encoder, and button IDs shifted when categories changed. | **Explicit pairs** — each encoder names its own Pin A / Pin B (`slow_encoders[]`), stored by identity. Adding a pin never re-pairs an existing encoder. |
| Direction | Reorder the A/B slots | One-click **Swap** button |
| Decode | Fixed scheme | Selectable **1× / 2× / 4×** with drift-free Ben Buxton state machines for 1×/2× |
| Fast spin | Presses can smear | Optional **queue mode** — one clean pulse per detent, with reversal netting |
| Tuning | — | On-device **edge monitor** + a **Calibrate** dialog that recommends settings |
| Feedback | — | Live per-encoder Pin A / Pin B activity + press counts in the configurator |

The **wire format** carries this: explicit pairs arrived in generation `0x0040`
and the decoupled queue gap (`encoder_gap_ms`) in `0x0050`. See
[Wire Format and Versioning](Wire-Format-and-Versioning).

## See also

- [Button Types](Button-Types) — the `Encoder` line vs the other Function types
- [Timer Model](Timer-Model) — where `encoder_press_time_ms` / `encoder_gap_ms` live
- Configurator: [Encoders tab guide](https://github.com/anpeaco/FreeJoyXConfiguratorQt/wiki/Encoders)
