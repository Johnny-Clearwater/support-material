---
title: "A globe in 320 tiles"
issue: 1
date: 2026-12-15
summary: "A 1.5 m relief globe printed tile by tile, five quick finds from a non-planar lamp slicer to Klipper on a Core One+, and three tools for decorating, stenciling and taming an MK3S."
draft: true
---

Support Material is a biweekly roundup of open-source 3D printing projects built by individuals who never advertised them.  "The work speaks for itself" is a fallacy. People speak for the work. Support Material speaks up for the small but mighty maker. These makers are credited, linked, and are only featured if a bigger outlet does not cover them already.

## Deep cut: a 1.5 m relief globe, printed one tile at a time

**[geoshell](https://github.com/huge-globe/geoshell)** by [huge-globe](https://github.com/huge-globe) is the code and hardware for a globe 1,500 mm across the equator, built from 320 printed terrain tiles. It has 21 stars. Two weeks ago it didn't exist publicly.

**The idea.** Take NOAA's ETOPO 2022 elevation data, wrap it onto an icosahedron, split each of the 20 faces into 16 tiles, and print every one of them. Relief is exaggerated 5×, which sounds like a lot until you do the math: at this scale, Everest stands just 5.2 mm proud. The repo doesn't ship STL files, because the full globe is about 18 GB. You run the generator and it builds the tiles you ask for.

**How it goes together.**

- Each tile is a thin terrain shell over a smooth back, about 220 mm per side and at least 4 mm thick. Neighbors share the same back along their edges, so the seams line up.
- Tiles print in back-to-back pairs on one plate, joined by a snap-off fin. That's 160 pairs for the whole globe.
- The frame is a geodesic skeleton: 42 printed hubs (30 six-way, 10 five-way, 2 polar) and 120 aluminium struts in 16 mm tube.
- Each tile sits on three steel pins that land on magnets in printed joint plates. Joints are shimmed with M5 washers until the seams close.

**Why it's clever.** Tiles print *standing on a side wall*, not lying flat. The README's reasoning: gentle slopes printed flat turn into visible contour steps, and standing them up hides that. Pin pockets and posts are shaped to print without supports. Even the gluing is jigged: printed guides hold each pin at the right depth and angle. And the logs are honest about the small stuff. The M5 hole in the stalks grew from 4.6 to 4.7 mm because a full-length screw was miserable to drive. Bambu Studio's desktop app ignores the seam painting baked into the files, so you set seam position to Nearest by hand. Prints run 5–15% longer than the slicer claims.

**What it costs in plastic and time.** The maker publishes per-pair figures: a land pair at 0.08 mm layers takes about 17–19 hours and 172–180 g of PETG; an ocean pair at 0.16 mm takes about 11 hours and 183 g. By our own arithmetic (not the maker's), all 160 pairs come to roughly 28 kg of filament and somewhere between 1,800 and 3,000 printer-hours. This is a commitment, not a weekend.

**At a glance**

| Item | Detail |
| --- | --- |
| Printer used | Bambu Lab P2S, 0.4 mm nozzle, textured PEI; presets included |
| Bed needed | 256 × 256 mm |
| Material | PETG (Bambu PETG Basic at 240 °C) |
| Difficulty | Advanced: long print campaign, metal frame, shimming |
| Status | Tile pairs, pins, hubs and fits proven. Hub load test, strut clamp, polar tiles and stand still unproven |
| Build machine | About 5 GB of RAM per tile pair at full detail; first run downloads ~2.4 GB of elevation data |
| Cost | Not published |
| Files | Generator and frame hardware at [github.com/huge-globe/geoshell](https://github.com/huge-globe/geoshell) |
| License | MIT (code). ETOPO 2022 data is public domain (NOAA) |

**Editor's note.** If 1.5 m is too much globe, the generator accepts `--diameter-mm 750`. Nobody has printed one yet, and the README warns small tiles come out relatively thick with short fins. Somebody please be first, and tell us.

## Quick finds

Five builds from individual makers, all updated in the last two weeks, none of which we could find covered by the major 3D printing outlets.

- **[sliceup](https://github.com/youdontknowwork/sliceup)** by [youdontknowwork](https://github.com/youdontknowwork). A non-planar slicer in your browser that skips the STL entirely. You draw a shape, and it writes one continuous strand of G-code, with Still (spiral), Sinus, Vortex and Wave modes. It's built for lamps and vases, with an optional socket opening, foot and diffuser. Output targets Klipper and Bambu printers; it's a public beta confirmed on the A1, A1 mini and a RatRig V-Core 4. It writes raw G-code without a normal slicer's checks, so stay with the printer on the first run of any new shape. The maker also notes PLA softens around 55 °C: use low-power LED bulbs, and leave mains wiring to a qualified person. AGPL-3.0.
- **[Open Deck](https://github.com/mateomodar/Open-Deck)** by [mateomodar](https://github.com/mateomodar). A local-only, multi-printer dashboard on a Waveshare 7" ESP32-S3 touchscreen, with progress, previews, temperatures, filament, and pause/resume/stop. It speaks Bambu, Creality, PrusaLink and Moonraker, though only Bambu and the Creality SparkX i7 are tested on hardware so far. Flash it from the browser. PolyForm Noncommercial 1.0.0: personal use is fine, commercial use needs the maker's permission.
- **[Doso](https://github.com/NavidArd/doso)** by [Navid](https://github.com/NavidArd). A printed coffee-bean doser that weighs every dose. A tilted disc with 12 pockets lifts beans into a chute while a load cell under the hopper watches the weight drop. The firmware learns how much each pocket delivers and sizes its bursts to land on target, and it backs up and shakes if beans jam. The first unit's three 18 g doses checked out at 18.1–18.2 g on a separate scale. Firmware is PolyForm Noncommercial 1.0.0; CAD, print files and docs are CC BY-NC-SA 4.0. Selling builds or parts is not allowed, and the "Doso" name and logo aren't licensed.
- **[ELEGOO H1 HT custom firmware](https://github.com/lukashilverda/elegoo-h1-ht-custom-firmware)** by [Lukas Hilverda](https://github.com/lukashilverda). Replacement firmware for ELEGOO's single-spool dryer, adding humidity-controlled drying up to 96 hours, custom filament profiles, live graphs, power-loss recovery and spool rotation. Beta 0.20 shipped December 10. **Safety note:** this firmware controls a heater. The maker says long-duration and thermostat testing are still pending, and warns that the experimental temperature-limit override can overheat or permanently damage the unit. Keep the factory limit, supervise test cycles, and keep a copy of the stock firmware. MIT licensed.
- **[coreone-firmware](https://github.com/packerlschupfer/coreone-firmware)** by [packerlschupfer](https://github.com/packerlschupfer). Klipper on a Prusa Core One / Core One+, running on the stock boards via a Raspberry Pi. It ports the good stuff: phase stepping, loadcell probing, loadcell clog detection, and the color display. The maker's own machine has 207 prints on it over about 5½ months. Read the warnings first: installing means snapping off a breakaway tab on the board, which is permanent and sets Prusa's tamper flag, and a full restore needs an ST-Link. Not affiliated with Prusa. GPL-3.0.

## Tooling corner

Three small-developer tools, all updated in the last two weeks. The last one is a fix MK3S owners will want.

- **[Impasto](https://github.com/3p1cball-code/impasto)** by [3p1cball-code](https://github.com/3p1cball-code). Takes a print you've *already* sliced in Bambu Studio and adds one raised, multi-color decorative pass on top: contours, patterns, text, images or SVG, drawn in a browser editor. It builds a height map from the top surface, splits strokes so the nozzle always travels uphill, and can check moves against toolhead profiles borrowed from PancakeSlicer. Your original G-code is left untouched. Tested on an A1 mini in LAN mode. AGPL-3.0-or-later.
- **[easyeda-3d-stencil](https://github.com/ShanQuea/easyeda-3d-stencil)** by [ShanQuea](https://github.com/ShanQuea). An EasyEDA Pro extension that turns your PCB into an FDM-printable solder paste stencil, with a frame that clamps the board so there's no alignment fiddling. Pick your nozzle and it sets thickness, aperture compensation and clearance, then flags holes that would clog and ribs that are too thin. It also exports DXF/SVG for laser cutting, and there's a browser version. Apache-2.0.
- **[OctoPrint-PrusaResetMode](https://github.com/jacopotediosi/Octoprint-PrusaResetMode)** by [Jacopo Tediosi](https://github.com/jacopotediosi). An MK2–MK3S+ resets whenever OctoPrint connects, which can kill a print in progress. The fix has been a hidden serial command that OctoPrint's terminal won't send, because it starts with `;`. This plugin gives you two buttons for it. Two caveats from the author: every toggle writes to the USB chip's EEPROM (rated for 100,000 writes), and you must re-enable reset mode before flashing firmware. Tested on an MK3S+. AGPL-3.0.

## From the bench

*Occasional section. Ethan prints something featured here on a Prusa MK3S and reports honestly on how it went.*

> *\[Ethan's bench notes go here: what got printed, print settings, what fought back, and whether it was worth the filament.\]*

## Sign-off

That's issue #1. If you start a geoshell globe, we want progress photos (link us; we won't re-host them). Know a passion project that deserves more than 30 stars? Reply and tell us. Self-promotion is welcome if you built it.

**House rules.** Every pick links to the maker's own page and is credited by name. We don't re-host makers' photos without permission. We note licenses so you know what you can remix, and we respect non-commercial terms. Weapon-related projects never appear here.

## Sources

- [huge-globe/geoshell](https://github.com/huge-globe/geoshell) (figures from the README as of Dec 15, 2026)
- [GitHub topic: prusa](https://github.com/topics/prusa) and [GitHub topic: voron](https://github.com/topics/voron), sorted by recently updated
- GitHub repository search across topics 3d-printing, 3d-printer, klipper, reprap, voron, toolchanger and non-planar (repos pushed Dec 1–15, 2026, under 150 stars)
- Project repos linked in each section above (star counts and dates as of Dec 15, 2026)
