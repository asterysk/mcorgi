# Changelog

Version numbers are `major.minor.patch`. While Mcorgi is on 0.x, a new feature raises the middle number and a fix raises the last one.

## 0.4.0 (23 December 2026)

**New**
- **Traffic:** a live picture of the data moving between memory and each part of the chip, with totals in and out.
- **Corgi moods:** loafing, alert, zoomies or panting, in the menu bar, the panel and the hover card. Switch it off in Settings.
- One plain sentence at the top says how your Mac is doing.

## 0.3.1 (23 December 2026)

**Fixed**
- Light Neural Engine work was too faint to notice. The tiles and the menu bar graph now compare it with the most seen since Mcorgi opened.

## 0.3.0 (23 December 2026)

**New**
- Memory traffic: how much data is moving in and out of memory right now.
- See when the video, camera, screen and SSD parts of the chip are moving data.
- Chip & Firmware also shows the memory type and maker, GPU driver version, and whether other makers' kernel add-ons are allowed.

**Fixed**
- Neural Engine and memory power were always 0 W on an M1 with macOS 26. They now come from the chip's power manager.
- GPU speed was missing on the M1.

(0.2.1 was a test build and was never released.)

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
