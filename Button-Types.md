# Button Types

Every entry in the configurator's **Function** dropdown selects how a
logical button slot interprets its source physical input. This page
documents what each type does. For how multiple types can share one
physical input, see [Gesture Coexistence](Gesture-Coexistence). For
how the timer columns interact, see [Timer Model](Timer-Model).

## NORMAL

Plain passthrough. Logical button high while physical is high.

```
Physical: ___|----------|___
Logical:  ___|----------|___
```

When sharing a physical with a TAP or DT slot, NORMAL switches to
gesture-managed mode and only fires on a long hold — see
[Gesture Coexistence](Gesture-Coexistence).

## TAP

Fires a pulse on a **short press** (press + release inside
`tap_cutoff_ms`). The default pulse width is 20 ms (or whatever
`press_timer` is set to on the slot if higher).

```
Physical: ___|--|________________     short tap, released in cutoff
Logical:  _________|----|________     pulse fires after release
                   ^
                   fires here (or after dt_window if a DT sister exists)
```

Holding past `tap_cutoff_ms` aborts without firing — the press is
classified as a hold, not a tap, and the gesture state machine routes
it to NORMAL (if present) or discards it.

## DOUBLE_TAP

Fires while the **second tap is held**. Pattern: press 1, release 1,
press 2 — the second press must arrive within `double_tap_window_ms`
of the first release. Logical button stays high until the second press
is released (plus the `press_timer` floor).

```
Physical: ___|--|___|------|___
Logical:  ___________|------|___
                     ^      ^
                     second-press rising edge captures
                     released here
```

If the second press never arrives, the gesture decides between TAP
(if a TAP sister exists on the physical) or no fire.

## TOGGLE

Latches state on each press. First press → on. Second press → off.

```
Physical: ___|--|___|--|___|--|
Logical:  ____|------|___|------
```

## TOGGLE_SWITCH / TOGGLE_SWITCH_ON / TOGGLE_SWITCH_OFF

Models hardware toggle switches (ON-ON, ON-OFF, OFF-ON).
TOGGLE_SWITCH mirrors physical; the ON / OFF variants fire only on the
respective transition.

## POV (Hat) buttons

POV1_UP through POV4_CENTER. Each POV (1-4) covers 8 directions plus a
synthetic CENTER position. The configurator groups them automatically.

## RADIO_BUTTON1..4

Mutually exclusive group. Pressing one in the group turns the others
off. Useful for mapping a 4-position rotary selector.

## SEQUENTIAL_TOGGLE / SEQUENTIAL_BUTTON

Step through a sequence of slots on each press. Use for ordered
selector switches.

## Encoder

Marks a pin as one line of a **software (slow) encoder**. Tag both of an
encoder's lines `Encoder`, then pair them (which is Pin A, which is Pin
B, the 1×/2×/4× resolution, queue mode) on the **Encoders** tab — the
pairing is explicit and stored by identity, replacing upstream FreeJoy's
positional `Encoder A` / `Encoder B` zip. **Hardware-quadrature (fast)
encoders** are separate: they sit on fixed timer pins (PA8/PA9, PB6/PB7
on F103), are enabled from the Encoders tab, and drive an **axis** rather
than buttons. See **[Encoders](Encoders)** for the full model.

## LOGIC

Computes the slot's state from a boolean expression over other
physical buttons. See `F103_LOGIC_PLAN.md` for the operator set
(AND, OR, NOT, NOR, NAND, XOR, A AND NOT B).

## See also

- [Gesture Coexistence](Gesture-Coexistence) — which types can share
  a physical
- [Timer Model](Timer-Model) — what `delay_timer` and `press_timer`
  do per type
