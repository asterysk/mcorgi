# Changelog

Version numbers are `major.minor.patch`. While Mcorgi is on 0.x, a new feature raises the middle number and a fix raises the last one.

## 0.5.0 (23 December 2026)

**New**
- **Signed and notarised by Apple.** No more "Open Anyway".
- **Traffic:** a live picture of the data moving between memory and each part of the chip, with totals in and out.
- **Corgi moods:** loafing, alert, zoomies or panting, in the menu bar, the panel and the hover card. Switch it off in Settings.
- **Update check:** see if a macOS update is waiting. Mac firmware comes inside those.
- One plain sentence at the top says how your Mac is doing.
- Memory traffic on the main map, and more chip facts: memory type and maker, GPU driver version, kernel add-ons.

**Fixed**
- Neural Engine and memory power were always 0 W on an M1 with macOS 26.
- Light Neural Engine work was too faint to notice.
- GPU speed was missing on the M1.

(0.2.1 to 0.4.0 were test builds and were never released.)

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
