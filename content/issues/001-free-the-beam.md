---
title: "Free the beam"
issue: 1
date: 2027-01-01
summary: "An open driver for the Creality K1 Max's locked-up LiDAR, five quick finds from a sand table to a singing toolchanger, and three tools for warped beds, half-vase prints and scanner calibration."
draft: true
---

Support Material is a biweekly roundup of open-source 3D printing projects built by individuals who never advertised them.  "The work speaks for itself" is a fallacy. People speak for the work. Support Material speaks up for the small but mighty maker. These makers are credited, linked, and are only featured if a bigger outlet does not cover them already.

## Deep cut: setting the K1 Max's LiDAR free

**[FreeTheBeam](https://github.com/PainfulDirt/FreeTheBeam)** by [PainfulDirt](https://github.com/PainfulDirt) is an open-source driver and Klipper/Kalico integration for the "AI LiDAR" on Creality's K1 Max. It has 6 stars. Version 1.0.0 landed on December 23, and 1.1.0 arrived on New Year's Day.

**The origin story.** The K1 Max carries a laser line profiler on its toolhead that repeats to within 1–2 µm between captures. Out of the box, it only talks to Creality's closed-source middleware. Move to community firmware and a very good sensor goes dark. So the maker worked out the serial protocol and wrote a replacement with no vendor binaries in it.

**What it does.**

- **Bed meshes.** Five levels, from a 7×7 grid in about 20 seconds up to 30×30 fitted to nozzle touches.
- **First-layer check.** It scans the bare plate, prints, then scans again at layer 2 and maps the real thickness. One test print measured 0.194 mm against 0.200 mm sliced.
- **Calibration.** Pressure advance from photos of printed lines, taken with the module's own camera, plus XY skew without calipers. Flow calibration is there too, marked experimental.
- **Belt check.** New in 1.1.0: photos of the empty textured plate show how evenly each X/Y motor moves the head.

**Why it's clever.** The driver serves the same socket interface as Creality's middleware, so software written for the original doesn't notice the swap. The maker reports about 5% CPU use and roughly 15% more frames per second. The best part is the [test log](https://github.com/PainfulDirt/FreeTheBeam/blob/main/docs/tested.md), which dates each feature, gives its result, and says which ones have only been tested offline. Against 36 nozzle touches, the LiDAR mesh was off by 18.3 µm RMS and a Microprobe by 18.9 µm. The LiDAR took 35 seconds. The probe took 764.

The log is just as open about what went wrong. An early flow calibration came out about 4% low in a printed side-by-side, so it was replaced. The LiDAR also reads thin translucent lines too low, because the laser light spreads inside the plastic. That's why pressure advance and flow moved to the camera.

**At a glance**

| Item | Detail |
| --- | --- |
| Base machine | Creality K1 Max with Simple AF + Kalico |
| Other printers | Any Cartesian or CoreXY Klipper/Kalico machine with the module mounted: supported, but untested |
| Extra hardware | A helper computer such as a Raspberry Pi is recommended; running it all on the K1 itself is possible, with fewer features |
| Difficulty | Advanced: community firmware, root access, calibration |
| Status | v1.1.0, January 1, 2027; developed and tested on one K1 Max |
| Cost | Not published |
| Files | [github.com/PainfulDirt/FreeTheBeam](https://github.com/PainfulDirt/FreeTheBeam) |
| License | GPL-3.0 |

**Editor's note.** Some commands can permanently change or hang the LiDAR module. The driver refuses to send them, and the maker asks you not to work around that. They also warn never to run Creality's own sticker calibration with a glass or raised plate: it stores the wrong geometry, with no known way back. Scans bring the toolhead close to the plate, so home first and keep the bed clear. And if you own one of these modules, the connector pinout still hasn't been measured. The [pinout page](https://github.com/PainfulDirt/FreeTheBeam/blob/main/docs/pinout.md) explains how to help.

## Quick finds

Five builds from individual makers, all updated in the last two weeks, none of which we could find covered by the major 3D printing outlets.

- **[Blueprint for Klipper](https://github.com/iq860/klipper-Blueprint)** by [iQ860](https://github.com/iq860). Move an Ender 3 V2 to Klipper and its color screen stops working. This brings it back on the original cable, with no rewiring, and draws your part line by line in engineering-blueprint style as it prints. It's a beta that has run on exactly one real printer. **Check your screen's label first:** the files are for DWIN screens only, and the maker warns that flashing another make is the one mistake you can't undo from the Pi. GPL-3.0, 32 stars.
- **[Sandroid](https://github.com/carp3/Sandroid)** by [carp3](https://github.com/carp3). A 195 mm sand table in eight printed parts and about 300 g of filament or less. Two cheap 28BYJ-48 motors swing a magnet under the tray, and an ESP32 serves the controls to your phone with no app or account. The browser editor previews the grooves and turns lines orange when they're too close together. Firmware is MIT; the 3D design and guides are CC BY-NC-SA 4.0, so no selling files or prints.
- **[Dust Control 3000](https://github.com/mstaniszczak/dustcontrol3000)** by [Marcin Staniszczak](https://github.com/mstaniszczak). Switch on a machine, and its printed blast gate opens, the others close, and the shop vacuum starts. Smart plugs spot the power draw, an ESP32 moves the servos, and a Raspberry Pi runs the show. The 50 mm butterfly-gate setup is built and running; the open slide gate, 110 mm gate and battery remote haven't been built yet. **Safety note:** the vacuum can start at any time, and the maker is clear that this doesn't replace a proper filter. MIT.
- **[G-code Pen Plotter](https://github.com/Smengerl/plotter)** by [Simon Gerlach](https://github.com/Smengerl). A mostly printed A4 plotter that feeds the sheet over a roller instead of moving a bed. It runs GRBL on an Arduino Uno, and a desktop tool turns photos into line art, with optional AI styles. It's a work in progress, and the maker labels which figures are calculated rather than tested. That includes the firmware limits that stop the pen-lift solenoid overheating, so keep an eye on it. Firmware is GPL-3.0-or-later, host software MIT, hardware and docs CC BY-SA 4.0.
- **[Snapphonic Studio](https://github.com/DominikaJakubczyk/snapphonic)** by [Dominika Jakubczyk](https://github.com/DominikaJakubczyk). Your Snapmaker U1's motors, now a 57-note instrument. Import a MIDI file or write a tune in the piano roll, then set one melody for a finished print and another for a failed one. A tuning run measures the vibration of every note. It needs root access switched on, and a clear bed before you play. GPL-3.0 for the code; the bundled melodies aren't covered by that license. 6 stars.

## Tooling corner

Three small-developer tools, all updated in the last two weeks. The first one reads meshes from Prusa firmware, so it should suit an older MK3S.

- **[Bed Tape Planner](https://github.com/andrewboyley/3d-printer-tape-optimiser)** by [Andrew Boyley](https://github.com/andrewboyley). Mesh leveling bends your print to match a warped bed. This plans where to stick strips of thin, heat-resistant tape *under* the plate to flatten the bed itself. Paste a mesh from Klipper, Marlin, Prusa or RepRapFirmware into the [online version](https://bed-tape-planner.netlify.app), or run it locally and let it probe a Klipper machine. Stick four strips, measure again, and it learns how your tape behaves. That four-strip routine has only been tried in simulation so far. MIT, 5 stars.
- **[vaseweld](https://github.com/Booyaka101/vaseweld)** by [Christo Bosch](https://github.com/Booyaka101). Spiral vase mode is all or nothing in most slicers. This joins a normal slice and a vase slice of the same model at a height you choose, so you can have a solid base, a spiral body and a solid neck. It fixes the extrusion values at the seam, where hand-pasted G-code goes wrong. There's a [browser version](https://booyaka101.github.io/vaseweld/) that keeps your files local. The published proof comes from Klipper's own motion planner rather than a printer, so watch the seam on your first one. Single object, single material. MIT, 6 stars.
- **[TrueToSize](https://github.com/RawMechatronicsOrg/TrueToSize)** by [Raw Mechatronics](https://github.com/RawMechatronicsOrg). Print a test sheet, put it on an ordinary flatbed scanner, and let the scripts measure line widths at 21 µm per pixel. On the maker's Ender 3 it found an extruder slipping once per turn of its drive gear; a clean and some grease cut the variation from ±8% to ±1%. These are working scripts, not a finished tool, and they've been tried on one printer, one scanner and one plastic. The README has a whole section called "What is not proven yet." MIT, 128 stars.

## From the bench

*Occasional section. Ethan prints something featured here on a Prusa MK3S and reports honestly on how it went.*

> *\[Ethan's bench notes go here: what got printed, print settings, what fought back, and whether it was worth the filament.\]*

## Sign-off

That's issue #1. If you have a K1 Max with a LiDAR gathering dust, PainfulDirt would like to hear from you. Know a passion project that deserves more than 30 stars? Reply and tell us. Self-promotion is welcome if you built it.

**House rules.** Every pick links to the maker's own page and is credited by name. We don't re-host makers' photos without permission. We note licenses so you know what you can remix, and we respect non-commercial terms. Weapon-related projects never appear here.

## Sources

- [PainfulDirt/FreeTheBeam](https://github.com/PainfulDirt/FreeTheBeam): README, [test log](https://github.com/PainfulDirt/FreeTheBeam/blob/main/docs/tested.md), [how it works](https://github.com/PainfulDirt/FreeTheBeam/blob/main/docs/how-it-works.md) and [changelog](https://github.com/PainfulDirt/FreeTheBeam/blob/main/CHANGELOG.md)
- GitHub repository search across the topics 3d-printing, 3d-printer, klipper, reprap, voron, toolchanger, non-planar and prusa (repos pushed December 18, 2026 to January 1, 2027, under 150 stars)
- Project repos linked in each section above (star counts and dates as of January 1, 2027)
