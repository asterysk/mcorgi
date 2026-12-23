<p align="center"><img src="assets/hero.png" alt="Mcorgi: herd your cores. A corgi whose ears are core meters." width="100%"></p>

<p align="center">
  <a href="https://github.com/asterysk/mcorgi/releases/latest"><img src="https://img.shields.io/github/v/release/asterysk/mcorgi?style=flat-square&color=FF9A2E&label=download" alt="Download the latest version"></a>
  <img src="https://img.shields.io/badge/macOS-13%2B-3DDC6B?style=flat-square" alt="macOS 13 or later">
  <img src="https://img.shields.io/badge/chip-M--series-D63CF0?style=flat-square" alt="M-series chip">
  <img src="https://img.shields.io/badge/status-early-14CFE0?style=flat-square" alt="Early version">
</p>

**Mcorgi is a small menu bar app for M-series Macs.** It shows what every core is doing, which apps are keeping them busy, and lets you make room for the app you care about.

> [!NOTE]
> **Apple notarising is coming soon.** Until then macOS asks you to approve Mcorgi the first time you open it. [Here is how](#install).

## Why "Mcorgi"?

<p align="center"><img src="assets/name.png" alt="M plus core plus corgi equals Mcorgi" width="100%"></p>

Corgis are herding dogs. Small, quick, and very good at moving animals much bigger than themselves.

Mcorgi does that with your apps. Your Mac has fast cores and thrifty cores, and everything wants the fast ones. Mcorgi rounds up the rest of the herd and walks it over to the thrifty cores, so the app you're using has space to run.

Look closely at the icon: the **ears are core meters**, orange for performance and green for efficiency. The **four tags on the collar** are the four kinds of core.

## See your cores

<table>
<tr>
<td width="50%" valign="top"><img src="assets/map.png" alt="Live map of performance, efficiency, GPU and Neural Engine cores"></td>
<td width="50%" valign="top">

**Every tile is one core.** Brighter means busier.

- Load on each performance and efficiency core
- GPU and Neural Engine activity
- Speed in MHz and power in watts
- How much data is moving through memory
- How hot the chip is

The GPU and Neural Engine only report one total, so their tiles fill from the left.

</td>
</tr>
</table>

## In your menu bar

<p align="center"><img src="assets/menubar.png" alt="Menu bar icon styles: 4 graphs, 4 bars, every core" width="100%"></p>

The corgi's face changes with your Mac, so one glance tells you how it's doing. You can switch it off.

<p align="center"><img src="assets/moods.png" alt="Four corgi moods: loafing, alert, zoomies, panting" width="100%"></p>

Hover for a quick look. Click for everything. Right-click for shortcuts.

## Boost

<table>
<tr>
<td width="50%" valign="top">

**One tap, and your app gets the fast cores.** Your other open apps move to the efficiency cores until you stop it.

| | |
|---|---|
| 🐇 **Boost** | Everyone else makes room |
| 🐢 **E-cores** | Keep one app on the thrifty cores |
| ❄️ **Freeze** | Stop an app until you switch to it |
| 🐌 **Throttle** | Let an app run a quarter of the time |

Apps using sound are left alone during a Boost, so calls and music don't stutter (needs macOS 14).

</td>
<td width="50%" valign="top"><img src="assets/boost.png" alt="Boost grid: apps down the side, controls across the top"></td>
</tr>
</table>

You can also set rules, such as "always on E-cores", "E-cores on battery" or "freeze when hidden".

## The Deck

<table>
<tr>
<td width="50%" valign="top"><img src="assets/deck.png" alt="Six working keys in the drop-down"></td>
<td width="50%" valign="top"><img src="assets/deckedit.png" alt="Editing a key: choose an action and an app"></td>
</tr>
<tr>
<td valign="top"><b>Six keys that do things.</b> Boost the front app, freeze the hogs, undo everything, or show a live gauge.</td>
<td valign="top"><b>Make it yours.</b> Pick an action and an app for each key. Drag keys to swap them.</td>
</tr>
</table>

<p align="center"><img src="assets/deck-concept.png" alt="Concept: the same six keys on a real desk deck" width="100%"></p>

**This picture is a concept.** Mcorgi can't drive a real deck by itself yet. Any deck or tool that can open a link can already press the same buttons:

```
mcorgi://boost                          boost the app in front (again to stop)
mcorgi://boost?app=com.apple.dt.Xcode   boost one app
mcorgi://stop                           stop the boost
mcorgi://undo                           put everything back
mcorgi://key?n=1                        press deck key 1 to 6
```

## Traffic

<table>
<tr>
<td width="50%" valign="top"><img src="assets/traffic.png" alt="Data moving between memory and each part of the chip"></td>
<td width="50%" valign="top">

**Watch data move through the chip.** Memory sits in the middle, and a line gets thicker as more data moves along it.

- Every part of the chip, in and out
- SSD saving and loading
- How much data never had to leave the chip

Needs a chip that reports its memory traffic. The M1 does.

</td>
</tr>
</table>

## History and chip facts

<table>
<tr>
<td width="50%" valign="top"><img src="assets/clusters.png" alt="Speeds, load history and spikes"></td>
<td width="50%" valign="top"><img src="assets/info.png" alt="Chip design, caches, firmware and macOS details"></td>
</tr>
<tr>
<td valign="top"><b>What just happened?</b> Load over 15 minutes, 3 hours or 24 hours, and which apps caused each spike.</td>
<td valign="top"><b>What's inside?</b> Core designs, caches, speed steps, firmware and secure boot, plus a check for macOS and firmware updates. It never shows serial numbers.</td>
</tr>
</table>

<sub>Screenshots are from the real app, showing sample data.</sub>

## Install

1. **[Download the latest version](https://github.com/asterysk/mcorgi/releases/latest)** (the Mcorgi zip under "Assets") and unzip it. Older versions are on the [releases page](https://github.com/asterysk/mcorgi/releases).
2. Drag **Mcorgi** into **Applications** and open it. macOS says it can't check the app. Press **Done**.
3. Open **System Settings > Privacy & Security**, scroll down and press **Open Anyway**.

You only do this once per version. When notarising is in place, steps 2 and 3 become a double-click.

**Needs** an M-series Mac and macOS 13 or later. Intel Macs aren't supported.

## Good to know

- **Nothing sticks.** Quit Mcorgi and every app is woken and moved back. If it ever crashes, it tidies up the next time it opens.
- **Your data stays on your Mac.** Mcorgi sends nothing anywhere. If you press "Check now", macOS itself asks Apple about updates.
- **The helper is optional.** It's only for Low Power Mode and for moving macOS's own services, and asks for your password once.
- **macOS picks the exact core.** No app can pin work to one core on these Macs, or force it onto the fast ones. Boost clears the way instead.
- **Early days.** It has mostly run on an M1. If a reading shows "–" on your Mac, please [open an issue](https://github.com/asterysk/mcorgi/issues) with your chip name.

## What's next

- [ ] Apple notarising
- [ ] Driving a real six-key deck
- [ ] Scenes: one key, several changes

Versions are listed in the [changelog](CHANGELOG.md). This repo holds the downloads and this page; the source code is not published here.

<p align="center"><img src="assets/icon.svg" width="96" alt=""><br><sub>Also answers to "M corgi", "mcoregi" and "good dog".<br>Mac, macOS and Apple silicon are trademarks of Apple Inc. Mcorgi is not made or endorsed by Apple.</sub></p>
