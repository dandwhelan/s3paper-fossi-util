---
name: power-tuning
description: Battery drain ranking and e-ink refresh-mode costs for e-Rex. Use when changing sleep, CPU scaling, polling, BLE intervals or display refresh.
---

# Power tuning

## Where the battery actually goes

No power measurements have been taken on this hardware — the figures below are
order-of-magnitude estimates from the ESP32-S3 and e-ink datasheets, useful for
ranking optimisations, not for predicting runtime. Measure before trusting.

**Constraint that shapes everything:** the Fossibot link must stay up, and deep
sleep powers down the BLE controller. Deep sleep is therefore a shutdown
strategy (inactivity timeout, 60-min disconnect), not an idle strategy.

Ranked, biggest first, for a campervan device sitting on the dashboard:

1. **Being awake at all.** The main loop never light-sleeps: it spins on
   `delay(10)` and polls the GT911 over I2C every 15ms (30ms in eco mode). At
   80 MHz that is a continuous ~25-35 mA; at 240 MHz ~40-55 mA. Idle current
   dominates everything else because it is paid 100% of the time — and the
   usual fix is unavailable: the Arduino core here is built with
   `# CONFIG_PM_ENABLE is not set` and `# CONFIG_BT_CTRL_MODEM_SLEEP is not
   set`, so there is no tickless idle and the BT controller does not idle its
   radio between connection events. See `docs/roadmap.md` → Battery life.
2. **BLE.** As *central* we transmit an anchor packet every connection interval
   whether or not there is data, so the interval is the lever (now 200-400ms;
   it was 30-60ms, carrying data requested only every 45s). Failed *connection
   attempts* cost much more than the connection itself: `connectToDevice()`
   boosts the CPU to 240 MHz and holds the radio for up to a 3s timeout. Ten
   retries a minute would cost more than the link ever did — hence the
   exponential backoff and the 55 min give-up.
3. **WiFi (Home mode only).** ~80-120 mA average while associated. Irrelevant on
   battery, which is why Home mode assumes mains and disables deep sleep.
4. **E-ink refreshes.** Only significant if they are frequent — see below.
5. **SD card.** Tens of mA in bursts during note saves, history flushes and
   EPUB reads; negligible at rest.

## E-ink refresh cost (`epd_mode_t`)

Energy per refresh ≈ panel drive current × drive time, and the drive time is
what the mode changes. Rough relative cost per full-screen update:

| Mode | Waveform | Approx. drive time | Relative energy |
|---|---|---|---|
| `epd_quality` | 16-level greyscale, full clear | ~1-2 s | ~5-10x |
| `epd_text` (default) | greyscale, shorter waveform | ~0.6-1 s | ~3-5x |
| `epd_fast` | reduced levels | ~0.3-0.5 s | ~2x |
| `epd_fastest` | 1-bit, no greys | ~0.1-0.3 s | 1x (baseline) |

So fast refresh is worth roughly **3-10x less energy per update** than a quality
refresh — but a refresh is a sub-second event on a device that redraws at most
once a minute. Cutting refresh *frequency* (the change-threshold gating in
`shouldUpdateDashboard()` and `bleStatusSignature()`) saves far more than
changing the mode does, and the panel draws nothing between updates. Pick modes
for legibility, not battery: `epd_fastest` loses the greys (Live Graph accepts
this deliberately; the other themes rely on them).

Two caveats that matter more than the mode choice:

- E-ink refreshes contend with BLE for DMA on this board — see the EPD/BLE
  pitfall in the root CLAUDE.md. Refresh frequency is a stability question as well as a power one.
- Anything that keeps the CPU at 240 MHz (rendering, BLE attempts, EPUB
  parsing) costs more than the panel does while it runs.
