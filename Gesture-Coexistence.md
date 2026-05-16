# Gesture Coexistence

A single physical button (one of the 128 numbered physical inputs) can
drive multiple logical button slots simultaneously, but only for a
restricted set of type combinations. The configurator enforces this
through a per-physical Function-dropdown filter; the firmware enforces
the runtime semantics through the per-physical gesture state machine
(issue [#21](https://github.com/anpeaco/FreeJoyX/issues/21)).

## Which combinations are allowed

| Combination | Allowed? |
|---|---|
| Single slot of any type | ✅ always |
| `NORMAL` + `TAP` | ✅ |
| `NORMAL` + `DOUBLE_TAP` | ✅ |
| `TAP` + `DOUBLE_TAP` | ✅ |
| `NORMAL` + `TAP` + `DOUBLE_TAP` | ✅ |
| Any of the above + `TOGGLE`, `RADIO`, `SEQUENTIAL`, `POV`, `ENCODER`, `LOGIC` | ❌ — configurator blocks the dropdown |
| Two slots of the same gesture type on one physical | ❌ |

In short: the **gesture set** is `{ NORMAL, TAP, DOUBLE_TAP }`. Any
mix within that set is fine. Mixing gesture types with stateful types
(TOGGLE, RADIO, SEQUENTIAL) or input types (POV, ENCODER, LOGIC) is
not supported.

## How the firmware decides which slot fires

When at least one TAP or DOUBLE_TAP slot exists on a physical, the
firmware runs a per-physical gesture state machine. The state machine
classifies each press cycle into exactly one of:

1. **Tap** — pressed and released within `tap_cutoff_ms`, no second
   press in the next `double_tap_window_ms`.
   → TAP slot fires its pulse. NORMAL stays low.

2. **Double tap** — pressed and released within `tap_cutoff_ms`,
   then pressed again within `double_tap_window_ms`.
   → DOUBLE_TAP slot mirrors the second press until release.
   NORMAL and TAP stay low.

3. **Long hold** — pressed and held past `tap_cutoff_ms` without
   release.
   → NORMAL slot fires for the duration of the hold (minus the
   `tap_cutoff_ms` "deciding" window at the start). TAP and DT stay low.

Outcomes are **mutually exclusive** — exactly one of TAP / DT / NORMAL
fires per press cycle, never two. This is the rule that gives
predictable behavior when a user maps three different actions to the
same physical button.

## Timing windows visualized

```
  press                                           release
    |<--- tap_cutoff_ms --->|<-- double_tap_window_ms -->|
    |                       |                            |
    ARMED                   WAIT_DT (if has_dt)          |
                             |                            |
                             +-- rising edge here?        |
                             |       |                    |
                             |       YES -> DT_HELD       |
                             |                            |
                             |       NO  -> TAP fires     |
                             |              (at window    |
                             |               expiry)      |
                             |                            |
    (released after cutoff?) NORMAL_HELD                  |
```

## What happens to NORMAL on a tap

`NORMAL`'s output is held back during the `tap_cutoff_ms +
double_tap_window_ms` decision window. If TAP fires, NORMAL stays low
for that press cycle — even though the button was physically pressed
and released. This is the "gesture wins" rule.

If only a NORMAL slot exists on the physical (no TAP, no DT), the
gesture state machine doesn't run on that physical at all and NORMAL
behaves as a plain passthrough.

## What about the per-slot timers?

For gesture-managed slots, the firmware ignores `delay_timer` entirely
and uses `press_timer` as a **minimum-hold floor** on the logical
output (see [Timer Model](Timer-Model) and issue
[#22](https://github.com/anpeaco/FreeJoyX/issues/22)).

For standalone NORMAL slots, both timers behave as in classic FreeJoy.

## Configuring this

1. Configure the physical pin (BUTTON_GND / BUTTON_VCC / matrix
   row+column / shift register input) as you normally would.
2. In the **Button Config** tab, pick three rows that bind to the same
   physical number.
3. Set their Function to NORMAL, TAP, and DOUBLE_TAP respectively.
4. Tune the global gesture timers in the **Shifts & Timers** tab:
   - `tap_cutoff_ms` — how long a press can be before it stops counting
     as a tap (default 500 ms).
   - `double_tap_window_ms` — how long after the first release the
     second tap must arrive (default 300 ms).

## Common pitfalls

- **NORMAL never fires.** The button is being held too short. NORMAL
  only fires after `tap_cutoff_ms` with the button still down. Lower
  `tap_cutoff_ms` if the hold is feeling too sluggish.
- **DT fires when I only wanted TAP.** The host saw two presses
  within `double_tap_window_ms`. Either shorten the window or remove
  the DT slot from that physical.
- **TAP fires twice on a quick press-press.** With a TAP slot but no
  DT slot, each release-within-cutoff fires its own TAP pulse — they
  may merge into one if `press_timer` (see
  [Timer Model](Timer-Model)) is long enough to span both.
