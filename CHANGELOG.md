# Changelog

Version numbers are `major.minor.patch`. While Mcorgi is on 0.x, a new feature raises the middle number and a fix raises the last one.

## 0.2.1 (23 December 2026)

**Fixed**
- GPU speed was missing on the M1.
- Neural Engine and memory showed 0 W on Macs that don't report them. They now say "not reported".

**New**
- Chip & Firmware also shows the memory type and maker, GPU driver version, and whether other makers' kernel add-ons are allowed.

## 0.2.0 (23 December 2026)

**New**
- **Deck:** six working keys in the drop-down, with an editor. Boost, freeze, undo and live gauges.
- **Chip & Firmware:** core designs, caches, speed steps, firmware, secure boot and macOS details.
- `mcorgi://` links, for Shortcuts and desk decks.

**Fixed**
- "Freeze hidden" could count the app you were using as hidden while the drop-down was open.

## 0.1.0 (23 December 2026)

First version.
- Live map of every core, with speed, power and heat
- Boost, E-cores, Freeze, Throttle and rules for each app
- History for 15 minutes, 3 hours and 24 hours, with spikes
- Four small graphs in the menu bar
