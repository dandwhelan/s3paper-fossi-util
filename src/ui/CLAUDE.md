# UI notes (`src/ui`)

## Bluetooth Status Strip (Campervan only)

The dashboard shows the last values received, so a dropped link would otherwise
look identical to a live one. Whenever `bleStatusVisible()` is true (campervan
mode and `getConnState() != LINK_UP`), each theme draws an inverted strip via
`drawBleStatusStrip()`:

- **classic_grid / sector / live_graph** — top 30px of the battery bar area
  (`drawBatteryBar()` shrinks the bar; the error banner drops its detail line)
- **compact_status** — top of screen between the clock and MENU (below the error
  banner if one is showing)
- **horizontal_bars** — lower part of row 4, clear of the toggles and date

Text is `bleStatusHeadline()` + `bleStatusDetail()`, e.g. *FOSSIBOT DISCONNECTED
— retrying: next try in 45s (3 failed), last seen 12m ago*. Tapping the strip
calls `requestReconnectNow()` (or opens Settings when the radio is off); the
handler runs from `handleHomeTouch()` before theme dispatch, because the strip
can overlap output toggles that are inert while offline.

Redraws are deliberately rationed: a state change refreshes immediately, while
countdown/attempt/"last seen" changes go through `bleStatusSignature()` on the
existing 60s pass. Elapsed time is bucketed (per minute under 10 min, then 5
min, then hourly) so a long outage stops costing refreshes.

`main.cpp` pushes `updatePowerBankData()` on **every** loop pass, connected or
not — gating it on `isConnected()` was what left the UI believing it was still
linked.

## Power On/Off Button (Campervan only)

Every campervan theme draws one via `drawPowerButton()`. Its meaning flips on
the link state, because the two directions are not symmetrical:

- **Linked → "POWER OFF"** (filled). Confirms first, then writes Modbus
  register 64. Cutting power in a van takes the fridge with it.
- **Offline → "POWER ON"** (outlined). Asks the SwitchBot Bot to press the
  physical button — a powered-off station has no BLE radio listening, so there
  is no register that can do this. See
  [BLE protocol](../../docs/ble-protocol.md#switchbot-bot-power-on-path).

The button records its own bounds (`_pwrBtnX/Y/W/H`, reset each
`drawHomeScreen()`) instead of the handler recomputing per-theme geometry,
because each theme puts it somewhere different:

| Theme | Placement |
|---|---|
| classic_grid | Bottom-right of the clock/date panel |
| compact_status | Right end of the band above the toggle strip |
| horizontal_bars | Row 4, its own column between the clock and the output buttons |
| sector | Reserved row under the DC sector, full column width (the sectors give up height for it; the connection dot was dropped so the button lines up) |
| live_graph | Right end of the toggle strip; the connection dot moves to the left end |

`handlePowerButtonTouch()` runs from `handleHomeTouch()` **before** the
Bluetooth strip, since in horizontal_bars the strip's band overlaps it and
"power on" is exactly what is wanted while the link is down. The press itself is
queued and executed from `SwitchBotBLE::update()` in the main loop, never in the
touch handler — a connect can block for seconds. `main.cpp` calls
`forceRefresh()` when the press result changes, so the label updates even in
themes that skip clock-tick redraws.

## Output On/Off Buttons (Campervan only)

`drawOutputToggle()` renders USB / DC / AC as labelled buttons carrying their
own ON/OFF state (filled = on), used by **sector** and **horizontal_bars**. Each
button records its bounds, and `handleOutputToggleTouch()` — called from
`handleHomeTouch()` after the power button and Bluetooth strip — hit-tests
them, so the drawn geometry and the hit zones cannot drift apart. In sector the
whole panel stays tappable as well (`handleHomeSectorTouch()`); the older
themes keep their own strip handlers.

## Live Graph refreshes

The panel refreshes whatever area was written since the last flush, so a
full-screen redraw drives every pixel — that is the flashing, not the waveform
(the theme already flushes in `epd_fastest`). When only the minute has moved,
`liveGraphClockTick()` repaints the clock alone and calls
`M5.Display.display(x, y, w, h)` on just that rectangle; the plot is redrawn in
full only when the sampled data actually changes.
