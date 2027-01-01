# CLAUDE.md - AI Assistant Guide for e-Rex

## Project Overview

**e-Rex** is an embedded C++ application for the **M5Paper S3** (ESP32-S3 e-ink device) that operates in two distinct modes:

- **Campervan Mode** — Companion dashboard for the **Fossibot F3600 Pro** portable power station via **Bluetooth Low Energy (BLE)**. No WiFi.
- **Home Mode** — Solar energy dashboard for the **GivEnergy** home inverter/battery system via **WiFi + MQTT** (GivTCP3). No Fossibot, no BLE.

Both modes share a suite of productivity tools: EPUB reader, games, clock/timer/pomodoro, calculator, and notes.

## Dual-Mode Architecture

### Mode Selection

Set via `"mode"` in `/config/settings.json` on the SD card. Changeable from Settings screen (requires restart).

| | Campervan Mode | Home Mode |
|---|---|---|
| **Config value** | `"campervan"` (default) | `"home"` |
| **Connectivity** | BLE only (NimBLE) | WiFi + MQTT only |
| **Target device** | Fossibot F3600 Pro power bank | GivEnergy inverter via GivTCP3 |
| **Data direction** | Bidirectional (read + write) | Read-only (MQTT subscribe) |
| **Deep sleep** | Yes, after inactivity | Disabled (mains-powered) |
| **Home screen themes** | 5 themes (classic_grid, compact_status, horizontal_bars, sector, live_graph) | 3 themes (energy_flow, battery_focus, todays_story) |
| **Fossibot settings** | Available (Quick Actions, Power Limits, Timers) | Not available |
| **NTP time sync** | No (RTC only) | Yes, on WiFi connect |

### Campervan Mode Details

Communicates with the Fossibot via **modified Modbus RTU over BLE** (device address `0x11`). Runs a FreeRTOS task on Core 0 for BLE to avoid blocking the UI on Core 1.

**What it monitors:** Battery SOC%, voltage, input/output power, USB port power (6 ports), AC voltage/frequency, error codes, protection flags.

**What it controls:** USB/DC/AC output toggles, charge speed (1-5), charge/discharge limits, standby timers, silent charging, LED light mode, buzzer, schedule charge, power off.

**Critical:** CRC bytes are **high-byte first** (opposite to standard Modbus). See `docs/ble-protocol.md` and `src/ble/fossibot_protocol.h`.

**Write safety:** the station does not validate writes and an out-of-range value
can brick it permanently — writing `0` to register 68 (whole-machine idle
shutdown) is a confirmed field brick. Every write passes through
`Fossibot::isWriteAllowed()` and `sendCommand()` drops anything that fails it,
so register 68 offers only 5/10/30/60/480 minutes and no "never".

**Unit traps:** register 59 is the USB standby timer in **minutes**, register 62
is the screen timeout in **seconds**. Output toggle states are read from status
registers 24/25/26, not from the register 41 bitmask (whose bit layout varies by
model); register 41's bits 9/10/11 remain only as a fallback.

**Link feedback:** `FossibotBLE::getConnState()` returns a `BleConnState` (`LINK_UP`, `LINKING`, `RETRY_WAIT`, `RETRY_PAUSED`, `RETRY_STOPPED`, `RADIO_OFF`, `NO_MAC`) plus retry count, countdown to the next attempt (`getMsUntilRetry()`) and time since the link was last up (`getMsSinceLastSeen()`). The home screen renders this as an inverted status strip whenever the link is down (see `src/ui/CLAUDE.md`). Enum names deliberately avoid `DISABLED`/`CONNECTED` — the Arduino core defines those as macros.

**Reconnect policy:** 30s base interval, doubling to a 5 min cap, abandoned after 55 min (deep sleep takes over at 60 min). A full client cleanup runs every 10 failures. `requestReconnectNow()` resets the backoff and arms an attempt on the next `update()` — never connect from a touch handler, the attempt blocks for up to 3s.

### Home Mode Details

Connects to WiFi and subscribes to GivTCP3 MQTT topics for real-time GivEnergy data. Data arrives via three topic groups:

- `GivEnergy/<SN>/Power/Power/#` — PV power (string 1/2/total), battery power, grid power, load power
- `GivEnergy/<SN>/Power/Flows/#` — Solar/battery/grid flow routing (solar-to-house, battery-to-grid, etc.)
- `GivEnergy/<SN>/Energy/Today/#` — Daily kWh totals (PV, import, export, load, battery charge/discharge)

**Home screen:** three themes, set by `display.home_theme`. The default, `energy_flow`, is a central hub with 4 branches (Solar top, Battery left, Grid right, House bottom) connected by dashed flow lines with thickness proportional to power magnitude.

**Data struct:** `GivEnergy::SolarData` in `src/mqtt/givenergy_data.h`
**MQTT client:** `src/mqtt/mqtt_client.cpp/h`

## Build System

- **Framework**: PlatformIO with Arduino framework
- **Target**: ESP32-S3 (`m5stack-stamps3` board)
- **Config**: `platformio.ini`

```bash
pio run                  # Build (development env, serial logging on)
pio run -t upload        # Flash to device via USB
pio device monitor       # Serial monitor (115200 baud)
pio run -t clean         # Clean build artifacts

pio run -e m5paper_s3_release -t upload   # Production: no serial, no USB CDC
```

Two envs share `[common]` flags: `m5paper_s3` (default, `SERIAL_DEBUG` +
`ARDUINO_USB_CDC_ON_BOOT=1`) and `m5paper_s3_release` for battery use. Most
`Serial.print` calls are *not* wrapped in `#ifdef SERIAL_DEBUG`, so the release
env silences them by never opening the port (`cfg.serial_baudrate = 0` in
`main.cpp`) plus `ARDUINO_USB_CDC_ON_BOOT=0` — dropping the flag alone would
not. No serial log means no exception decoder: flash the debug env to chase a
crash.

There are **no automated tests or linters**. Verification is done by building (`pio run`) and testing on hardware.

## Hardware Constraints

- **Display**: 960x540 e-ink (landscape), slow refresh — rate-limited via `_needsRefresh` flag
- **Color palette**: E-ink safe — BLACK, DARK_GRAY, GRAY, LIGHT_GRAY, WHITE (plus RED for errors)
- **I2C bus sharing**: RTC (BM8563 @ 0x51) and touch (GT911 @ 0x5D) share `Wire` on SDA=41, SCL=42. Custom RTC driver in `src/hardware/rtc.h` (M5Unified's is bypassed)
- **Touch coordinates**: GT911 reports portrait (540x960); transformed via `screen_x = raw_y; screen_y = 540 - raw_x`
- **Memory**: Large buffers (framebuffer, EPUB data) must use PSRAM (`ps_malloc` / `heap_caps_malloc`)
- **Flash**: 16MB with `huge_app.csv` partition scheme — watch binary size

## Task Model

- **Core 1 (main loop)**: UI updates, touch polling (every 15ms, 30ms in eco mode)
- **Core 0 (BLE task)**: FreeRTOS task for BLE communication (Campervan only)
- **Separate tasks**: EPUB parsing runs in its own task to prevent watchdog timeouts

## Power Management

- **CPU scaling**: 240 MHz on touch → 80 MHz after 5s idle (eco mode)
- **Campervan**: Deep sleep after configurable inactivity. Blocked while timer/pomodoro running. Wake: touch (GPIO 48)
- **Home**: Deep sleep disabled (device is mains-powered, always-on monitoring)
- **Battery cutoff**: Both modes sleep at 3.3V to protect Li-Po

## On-demand guidance

- Home-screen UI details (status strip, power/output buttons, Live Graph refresh): `src/ui/CLAUDE.md`
- Battery drain ranking and e-ink refresh cost: `power-tuning` skill

## Screens (Campervan Only)

| Screen | Description |
|--------|-------------|
| SETTINGS_FOSSIBOT | Quick Actions, Power Limits |
| SETTINGS_FOSSIBOT_TIMERS | Standby timers, Schedule Charge |
| SETTINGS_FOSSIBOT_INFO | Fan level, mains in/out, expansion packs, sub-MCU firmware, AC charge current limit |
| SETTINGS_FOSSIBOT_PORTS | Live per-port USB wattage (regs 30, 31, 34-37) |

SETTINGS_FOSSIBOT and SETTINGS_FOSSIBOT_PORTS are reached from row 4 of the
MENU grid, which only draws in campervan mode; the Timers and Info screens open
from SETTINGS_FOSSIBOT. Row 4 exists because the old FOSSIBOT tile was replaced by the
mode toggle, which left the Fossibot screens with no entry point at all.

## Configuration

`/config/settings.json` on the SD card. Defaults: `data/config/settings.json`; parsing: `src/utils/config.cpp`. `switchbot_password` is only needed if one is set in the SwitchBot app.

## Code Conventions

- **Language**: C++17 (Arduino framework dialect)
- **Naming**: camelCase for functions/variables, PascalCase for classes/enums, UPPER_SNAKE for constants/macros
- **Member variables**: prefixed with underscore (`_currentScreen`, `_needsRefresh`)
- **Includes**: project headers use quotes (`"ble/ble_client.h"`), library headers use angle brackets (`<M5Unified.h>`)
- **Conditional logging**: wrap serial output in `#ifdef SERIAL_DEBUG`
- **No exceptions**: embedded target; use return codes and null checks
- **Large files**: `ui_manager.cpp` contains most UI logic (~10,000 lines); sub-screens broken out only when very large

## Common Pitfalls

1. **CRC byte order** (Campervan): Fossibot expects high-byte first CRC — getting this wrong causes silent command failures
2. **I2C conflicts**: Never reinitialize Wire without `Wire.end()` first; RTC and touch share the bus
3. **E-ink ghosting**: Always do `fillScreen(WHITE) + display()` before major redraws
4. **PSRAM allocation**: Large allocations (>10KB) should go to PSRAM, not heap RAM
5. **Watchdog**: Long-running operations (EPUB parsing, BLE scans) must yield or run in separate FreeRTOS tasks
6. **Register 42** (Campervan): Mixes MOSFET status with fault bits. Use bitmask `(reg42 & 0x6000)` for fault detection
7. **EPD/BLE contention** (Campervan): Skip UI updates during active BLE operations to avoid display corruption
8. **MQTT update rate** (Home): Solar data updates throttled to 30-second minimum to prevent e-ink flicker
9. **Mode requires restart**: Changing mode in settings only takes effect after device restart
10. **Arduino macro collisions**: The ESP32 core `#define`s common all-caps words (`DISABLED`, `INPUT`, `LOW`…). Enum values like `BleConnState::RADIO_OFF` are named around them — a plain `DISABLED` will not compile
11. **Stale UI state** (Campervan): The UI caches the last `PowerBankData` it was handed. Anything that stops feeding it (an `isConnected()` gate, a paused task) leaves the dashboard silently showing old numbers as if they were live

## SD Card Structure (runtime)

```
/books/              # .epub files
/config/settings.json  # Device configuration
/games/              # Game save files (auto-created)
/history/            # Power log CSVs (auto-created)
                     #   YYYY-MM-DD.csv     daily samples
                     #   weekly_summary.csv regenerated by History > EXPORT
/notes/              # Handwritten note images (auto-created)
/reader/bookmarks/   # EPUB bookmarks (auto-created)
/boot.png            # Optional custom boot splash (960x540 grayscale)
```
