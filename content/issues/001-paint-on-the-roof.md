---
title: "Paint on the roof"
issue: 1
date: 2026-12-01
summary: "A tool that adds a non-planar decoration pass to a finished Bambu slice, five quick finds from an accessible slicer to an MK3S on a 32-bit board, and three tools for curved layers, OpenSCAD-to-STEP and resin checks."
draft: true
---

Support Material is a biweekly roundup of open-source 3D printing projects built by individuals who never advertised them. Every maker is credited and linked, and a project only makes the cut if no bigger outlet has covered it already.

## Deep cut: a non-planar paint layer on a finished Bambu slice

**[Impasto](https://github.com/3p1cball-code/impasto)** by [3p1cball-code](https://github.com/3p1cball-code) is a self-hosted browser app. It takes a print you've already sliced in Bambu Studio and adds one more pass on top of it. That last pass is non-planar: the nozzle follows the real surface of the part and lays down a raised line, pattern, word or picture in up to four AMS colours. It had zero stars when we found it.

**The origin story.** The README is blunt about why it exists. The maker tried full non-planar slicers (PancakeSlicer and Orca-based forks) and found that the print quality didn't match Bambu Studio. So Impasto goes the other way: slice normally, leave the original G-code untouched, and insert a single decorative non-planar block just before the end G-code. The example part is a compostable PHA eyewear front from the Berlin maker [augenrahmen](https://augenrahmen.de), with a wave pattern running across the curve of the frame. The name is the painter's term for paint laid on thickly enough that the brushstroke stands up from the canvas.

**What it does.**

- It reads the finished `.gcode` or `.gcode.3mf` and builds a height map of the topmost toolpaths on a 0.1 mm grid. You click surfaces in or out.
- You draw on that surface with outlines, topographic height lines, slope lines, patterns (waves, zigzags, spirals, honeycomb-to-pebble "cells"), freehand strokes, text, SVG, or photos split into AMS colours with k-means.
- Where elements overlap, each line is placed on whatever is actually below it at print time: `z = max(surface + offset, line below + bead)`.
- It exports a merged `.gcode.3mf`, or sends it to a Bambu printer in LAN mode over FTPS/MQTT. The send uses AMS trays only and refuses to start if a filament can't be mapped.

**Why it's clever.** There are a lot of small, thoughtful decisions. Strokes are split at crests so the nozzle climbs the surface instead of dragging material downhill, with a tunable trade-off between "always uphill" and "less travel". The travel order is a small optimisation problem: groups of up to nine sections are solved exactly, and larger ones get 2-opt and Or-opt with a fixed seed, so the same design always produces the same G-code. Speed is capped by the filament's volumetric limit at the real gap under the nozzle. The most daring trick is an experimental touch-off for the A1 and A1 mini. It uses the toolhead's own nozzle-contact sensing (`G380 S3`) to tap the real part and re-zero Z cell by cell, so a slightly warped print still gets a decoration that sits on it properly. The README lists its limits honestly, including that the touch-off relies on undocumented firmware behaviour and that the collision check is "a warning, not a guarantee".

**At a glance**

| Item | Detail |
| --- | --- |
| Base machine | Tested on a Bambu Lab A1 mini (LAN mode, AMS). Other printers can use the exported G-code if they understand it |
| Difficulty | Intermediate: self-hosted Python app, LAN-mode printer, careful first prints |
| Status | Active; v0.7.2 pushed Nov 19, 2026, with 140 tests |
| Cost | Free; no new hardware |
| Files | Source and docs at [github.com/3p1cball-code/impasto](https://github.com/3p1cball-code/impasto). No hosted version; you run it yourself |
| License | AGPL-3.0-or-later. Toolhead profiles come from PancakeSlicer (AGPL-3.0) |

**Editor's note.** Non-planar moves bring the nozzle and hotend much closer to finished parts than normal printing does. The maker labels touch-off as experimental and off by default, and says to "test it with a hand on the printer". We'd add: watch the whole first pass of any new design.

## Quick finds

Five small builds from individual makers. We couldn't find any of them covered by the major 3D printing outlets.

- **[AccessSlice](https://github.com/Accessible3D-Edis/AccessSlice)** by Edis Adilovic ([Accessible3D-Edis](https://github.com/Accessible3D-Edis)). A slicer front end for blind and low-vision makers, "made by one person". It doesn't replace your slicer. It replaces the screens: every setting in the 3MF becomes a labelled field, results are spoken, and a layer-by-layer preview is described in words. It's tested end to end on the X1 Carbon, H2C, Core One and K2 Plus with NVDA. v1.1.3 and v1.2.0 shipped on Nov 27. Windows only. GPL-3.0.
- **[Ender 3 Hotend Digital Twin](https://github.com/batu63562/ender3-hotend-twin)** by [Baturay Tatlıatun](https://github.com/batu63562). It runs on the Pi next to Klipper, predicts how much heater power the hotend *should* need, and alarms when the real heater disagrees. It catches a stalled extruder, a blocked cooling duct and gappy prints with no extra sensors. Since v0.2 it can pause the print itself. The README is unusually candid: it logs the one false pause, which happened after a nozzle swap changed the cooling. GPL-3.0.
- **[Prusa MK3S firmware for the FYSETC Cheetah V3.0](https://github.com/Zblett94/Prusa-Fysetc-Cheetah)** by [Zblett94](https://github.com/Zblett94). This ports Prusa's own MK3S firmware (3.14.1) from the 8-bit EINSy to a 32-bit STM32 board and adds the MK3.5's input shaper and pressure advance. It isn't a Klipper or Marlin swap, so the wizard, PINDA calibration and Live Z all stay. It has been tested on a real MK3S. MMU support and an SKR Mini E3 V3 build are still untested on hardware. GPL-3.0, like Prusa-Firmware. The maker says to keep a hand on the power switch for the first homing and heat-up.
- **[ELEGOO H1 HT Custom Firmware](https://github.com/lukashilverda/elegoo-h1-ht-custom-firmware)** by [lukashilverda](https://github.com/lukashilverda). Full replacement firmware for Elegoo's filament dryer, first published Nov 25. It adds dry-to-humidity mode, saved per-filament programs, live temperature and humidity graphs, and a UART telemetry stream. MIT. *Safety note: this firmware controls a heater. It includes an experimental unlock up to 100 °C. Stay with the dryer for your first cycles, as the maker asks, and keep to your filament's rated drying temperature.*
- **[Filament Storekeeper](https://github.com/benda1989/Filament-Storekeeper-esp32-hx711)** by [benda1989](https://github.com/benda1989). The usual filament scale sits on the bench. This one goes inside the spool holder: an ESP32-C3 and an HX711 load cell under bearing rollers, so the spool weighs itself while it feeds. A phone web page shows the remaining filament, and there's no server to set up. The README is in Chinese. The firmware is MIT. The printable holder is on [MakerWorld China](https://makerworld.com.cn/models/3293766), so check its license there before remixing.

## Tooling corner

Three tools from small developers, all released or created in the last two weeks.

- **[ArcLayer](https://github.com/giwrgosgeo97/arclayer)** by [giwrgosgeo97](https://github.com/giwrgosgeo97). Impasto adds a curved pass to a flat slice. ArcLayer goes all the way: it's a full Orca-style slicer that bends the layers themselves. It can follow the top surface for smooth domes, or print conical layers so steeper overhangs need no support. A collision check against a simple toolhead model lowers the curve if the nozzle might hit earlier layers. It was created Nov 19, it's Windows only and experimental, and it has only been tested on a Bambu A1. AGPL-3.0.
- **[openscad-to-step](https://github.com/forgent3d/openscad-to-step)** by [forgent3d](https://github.com/forgent3d). OpenSCAD only exports meshes. This tool runs the real OpenSCAD (compiled to WebAssembly) and rebuilds the result in build123d, so your `cylinder()` comes out as an actual cylinder in the STEP file. Each line of the generated model points back to the `.scad` call that made it. First published Nov 24. Dual-licensed: the converter is AGPL-3.0 or commercial, and the OpenSCAD fork it uses is GPL.
- **[Encrust](https://github.com/vvvlladimir/Encrust)** by [vvvlladimir](https://github.com/vvvlladimir). An open-source resin slicer that reads back the file it just wrote and checks every layer for islands, suction cups and weak necks before you pour resin. It reached beta with v0.9.0 on Nov 17. Runs on Windows, macOS, Linux or in the browser. AGPL-3.0. *Resin is a skin and eye irritant: gloves, eye protection and ventilation, every time.*

## From the bench

*Occasional section. Ethan prints something featured here on a Prusa MK3S and reports honestly on how it went.*

> *\[Ethan's bench notes go here: what was printed, print settings, what fought back, and whether it was worth the filament.\]*

## Sign-off

That's issue #1. Know a passion project that deserves more than 30 stars? Reply and tell us. Self-promotion is welcome if you built it.

**House rules.** Every pick links to the maker's own page and is credited by name. We don't re-host makers' photos; follow the links to see them. We note licenses so you know what you can remix, and we respect non-commercial terms. Weapon-related projects never appear here.

## Sources

- [3p1cball-code/impasto](https://github.com/3p1cball-code/impasto) (README and commit history, checked Dec 1, 2026)
- [Accessible3D-Edis/AccessSlice releases](https://github.com/Accessible3D-Edis/AccessSlice/releases)
- [batu63562/ender3-hotend-twin](https://github.com/batu63562/ender3-hotend-twin)
- [Zblett94/Prusa-Fysetc-Cheetah](https://github.com/Zblett94/Prusa-Fysetc-Cheetah)
- [lukashilverda/elegoo-h1-ht-custom-firmware](https://github.com/lukashilverda/elegoo-h1-ht-custom-firmware)
- [benda1989/Filament-Storekeeper-esp32-hx711](https://github.com/benda1989/Filament-Storekeeper-esp32-hx711)
- [giwrgosgeo97/arclayer](https://github.com/giwrgosgeo97/arclayer)
- [forgent3d/openscad-to-step](https://github.com/forgent3d/openscad-to-step)
- [vvvlladimir/Encrust releases](https://github.com/vvvlladimir/Encrust/releases)
- GitHub repository search by topic (3d-printing, 3d-printer, klipper, reprap, voron, toolchanger, non-planar, prusa) and by hardware (ESP32 + printer/filament/enclosure), pushed since Nov 17, 2026, under 150 stars
