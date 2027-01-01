# UI Architecture Guide

How the UI is structured: screens, navigation, touch handling and refresh logic.
Nearly all of it lives in the `UIManager` class (`src/ui/ui_manager.cpp/h`),
with the note file scanning and loading in `src/ui/ui_notes_browse.cpp`.

Exact coordinates are deliberately left out, because they change with the
layouts. Read the relevant `draw…()` function instead. For the details of the
Bluetooth status strip, power button, output buttons and Live Graph refresh, see
[`src/ui/CLAUDE.md`](../src/ui/CLAUDE.md).

## Overview

```mermaid
graph TB
    BLE["FossibotBLE (campervan)"] -->|updatePowerBankData| UI[UIManager]
    MQTT["GivEnergyMQTT (home)"] -->|updateSolarData| UI
    GT[GT911 touch] -->|polled by main.cpp| T["handleTouch / setTouchState"]
    T --> UI
    RTC[BM8563 RTC] -->|time and date| UI
    UI -->|M5.Display| EPD[E-ink panel]
```

Only one data source is active, depending on the device mode. `main.cpp` pushes
Fossibot data on **every** loop pass, connected or not, so the UI can show a
dropped link instead of stale values.

## Screens

`ScreenID` in `ui_manager.h` is the source of truth.

| Screen | Opened from |
|---|---|
| `HOME` | Startup, and the home icon on most screens |
| `SETTINGS` | Menu icon on `HOME`, or an edge swipe |
| `READER`, `GAMES_MENU`, `CLOCK` | Menu row 1 |
| `CALCULATOR`, `NOTES`, `HISTORY` | Menu row 2 (`HISTORY` also from the Classic Grid theme) |
| `SETTINGS_DEVICE` | Menu row 3 |
| `SETTINGS_FOSSIBOT`, `SETTINGS_FOSSIBOT_PORTS` | Menu row 4 (campervan only) |
| `SETTINGS_FOSSIBOT_TIMERS`, `SETTINGS_FOSSIBOT_INFO` | `SETTINGS_FOSSIBOT` |
| `GAME_2048`, `GAME_SUDOKU`, `GAME_MINESWEEPER` | `GAMES_MENU` |
| `NOTES_BROWSE` | `NOTES` |
| `SD_DIAG` | `SETTINGS_DEVICE` |
| `WEATHER` | Nothing: declared but not implemented |

`SETTINGS` is the main menu, not a settings form. Date, time, sleep timeout and
the radio toggle are on `SETTINGS_DEVICE`.

### Menu layout

| | Column 1 | Column 2 | Column 3 |
|---|---|---|---|
| Row 1 | READ | GAMES | CLOCK |
| Row 2 | CALC | NOTES | HISTORY |
| Row 3 | DEVICE | Mode toggle | Theme (cycles) |
| Row 4 (campervan only) | FOSSIBOT | USB PORTS | |

The mode toggle saves to the SD card and needs a restart to take effect. The
theme tile cycles through the themes for the current mode.

### Navigation

`navigateTo()` does more than switch screens. It also:

- forces an immediate refresh and closes the power-off confirmation
- picks the e-ink mode: `epd_quality` for notes, reader and games, `epd_text`
  for everything else
- pauses BLE auto-reconnect on entry to the reader, notes and games, and resumes
  it on exit
- loads the current RTC time into the edit fields when opening `SETTINGS`

`goBack()` returns to the previous screen only; there is no history stack.

## Home screen

`drawHomeScreen()` picks a layout from the device mode and configured theme.

| Mode | Setting | Themes |
|---|---|---|
| Campervan | `display.theme` | `classic_grid` (default), `compact_status`, `horizontal_bars`, `sector`, `live_graph` |
| Home | `display.home_theme` | `energy_flow` (default), `battery_focus`, `todays_story` |

The menu icon is drawn top-right in every theme.

## Touch handling

```mermaid
sequenceDiagram
    participant Main as main.cpp
    participant GT as GT911
    participant UI as UIManager
    participant H as Screen handler

    loop Every 15ms (30ms in eco mode)
        Main->>GT: readTouchManual()
        GT-->>Main: Landscape coordinates
        Main->>UI: setTouchState(x, y, pressed)
        Main->>UI: handleTouch(x, y, PRESS or RELEASE)
    end
    UI->>H: On a tap, call the current screen's handler
```

- **Coordinates:** the GT911 reports portrait, so `main.cpp` converts with
  `screen_x = raw_y` and `screen_y = 540 - raw_x`.
- **Taps:** most screens act on `RELEASE`, when the finger moved less than 20px
  and was down for under 800ms.
- **Swipes on `HOME`:** left from the right edge, or up from the bottom edge,
  opens the menu.
- **Exceptions:** `CLOCK` handles every event itself. The three games also get
  each `RELEASE` directly, so 2048 can detect swipes.
- **Drawing:** `NOTES` reads the continuous state from `setTouchState()`. The
  `DRAG` event exists in the enum, but `main.cpp` never sends it.
- **Alarms:** while an alarm or timer is ringing, any release only silences it.

### Order of checks on the home screen

`handleHomeTouch()` stops at the first match:

1. Power-off confirmation, which blocks everything else while open
2. Menu icon
3. In home mode, stop here: nothing else is interactive
4. Power on/off button
5. Bluetooth status strip
6. Output buttons (USB, DC, AC)
7. The theme's own handler

The order matters because some of these areas overlap. Shared buttons record
their bounds when drawn, so hit testing always matches what is on screen.

Never start a BLE connection from a touch handler, because it can block for
seconds. Queue the work and let the main loop run it.

## Refresh management

Set `_needsRefresh` to request a redraw. `UIManager::update()` then draws the
current screen and flushes it once with `M5.Display.display()`. Redraws are
limited by `_refreshRateSeconds` (default 1). To skip that limit after a user
action, call `forceRefresh()`, which also sets `_lastRefresh` to 0.

| Trigger | When it redraws |
|---|---|
| Fossibot data | Output state, error state or link state changed, or battery/power moved past the `eink` thresholds |
| Clock minute | Only on themes that show a clock, checked with the thresholds above |
| BLE link state | Immediately on `HOME` |
| Home screen timer | Checked every 60 seconds, skipped if nothing visible changed |
| Solar data | At most every 30 seconds |
| USB ports screen | On every data update |
| Fossibot timers screen | Every 15 seconds while a scheduled charge is counting down |
| Clock screen | Every second while a timer or pomodoro runs |

The main loop skips `UIManager::update()` while BLE is connecting, because panel
refreshes and BLE compete for DMA.

## Time

The clock comes from the BM8563 RTC through the direct driver in
`src/hardware/rtc.h`; M5Unified's RTC driver is not used. `main.cpp` sets the
system time from it at startup and saves a fallback copy to the SD card every 60
minutes, in case the RTC loses its time. See
[Known Issues](known-issues.md#1-rtc-accessibility-solved) for the background.

## Shared drawing helpers

| Helper | Purpose |
|---|---|
| `drawButton()` | Standard button, with a `selected` style |
| `drawProgressBar()` | Bar from 0.0 to 1.0 |
| `drawToggle()` | Label with a filled or empty indicator box |
| `drawOutputToggle()` | USB/DC/AC button that records its own bounds |
| `drawHomeButton()`, `drawMenuButton()` | Top-right icon |

## Adding a screen

1. Add an entry to `ScreenID`.
2. Write its draw and touch functions.
3. Add a `case` to the switch in `UIManager::update()`, ending in `break`.
4. Route its taps in `UIManager::handleTouch()`.
5. Add a way to reach it, usually a tile in `drawSettingsScreen()` with a
   matching hit test in `handleSettingsTouch()`.

## See Also

- [Hardware Guide](hardware-guide.md) - Touch controller details
- [BLE Protocol](ble-protocol.md) - Data source for the campervan dashboard
- [Known Issues](known-issues.md) - Hardware quirks and workarounds
