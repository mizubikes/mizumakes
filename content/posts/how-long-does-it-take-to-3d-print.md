---
title: "How Long Does It Take to 3D Print? Real Print Times"
date: 2026-12-18
lastmod: 2026-12-22
description: "How long does it take to 3D print? Real FDM print times by part size, layer height, nozzle, and material, plus how to estimate before you slice."
slug: how-long-does-it-take-to-3d-print
categories: ["How-To"]
tags: ["print time", "layer height", "volumetric flow", "slicer settings"]
cover:
  image: /posts/my-3d-printing-setup/printer.jpg
  alt: "My Bambu Lab P1S with AMS, the printer behind most of my print-time numbers"
  relative: false
draft: false
---

*MizuMakes may earn a commission from links in this post.*

How long does it take to 3D print a functional part? On a modern CoreXY printer, expect about 20 minutes for a 20 mm cube, 1.5 to 3 hours for a palm-sized bracket, and 8 to 15 hours for a part that fills most of the plate. An older bed-slinger usually takes two to five times longer for the same part. Those figures assume 0.2 mm layers on a 0.4 mm nozzle. Layer height, nozzle size, and the material's melt rate can swing the number more than the printer's headline speed does.

**Where I'm coming from:** my [Bambu P1S](/posts/bambu-p1s-review-1000-hours/) has about 1,200 hours on it, almost all of it functional parts: bike parts, things for my kids, fixes around the house. Since November it shares the bench with a [Flashforge Creator 5 Pro](/posts/why-i-chose-flashforge-creator-5-pro/). The size tables below come from published calculators and guides. The nozzle, layer-height and failure notes come from my own printing.

## How long does it take to 3D print by part size?

Two reference points show how steeply time climbs. One calculator, run at 50 mm/s with 0.2 mm layers and 20% infill, puts a 20 mm cube at about 22 minutes, a 60 × 40 × 30 mm part at about 2 hours (28.5 g), and a 100 mm cube at roughly 20 hours 25 minutes (311 g). That is a slow, conservative speed, but the shape of the curve holds on any machine.

For a fast printer, one weight-based guide lists a small 60 mm part (15 to 30 g) at 1.5 to 2.5 hours, a 100 mm part (50 to 80 g) at 3 to 5 hours, and a 180 mm tall, full-plate part (150 to 300 g) at 8 to 15 hours.

| Part | Fast CoreXY | Older bed-slinger |
|---|---|---|
| Calibration cube, 20 mm | ~20 min | ~45 min or more |
| Small bracket, ~60 mm, 15–30 g | 1.5–2.5 h | 3–6 h |
| Enclosure, 120 × 120 × 60 mm | 2–3.5 h | 4–7 h |
| 100 mm part, 50–80 g | 3–5 h | 6–12 h |
| Full-plate part, 150–300 g | 8–15 h | 20 h+ |

The enclosure row comes from a comparison that lists 2 to 3.5 hours on a modern high-speed printer versus 4 to 7 hours on a legacy Ender-class machine. The other rows are my interpolation from the sources above, so treat them as planning ranges.

Scaling is not linear. Doubling a model's dimensions doubles the layer count and quadruples the area of each layer. A 2-hour part scaled up 2x lands closer to 12–16 hours than 4.

A real example from my own printer: a full plate of parts for two of my [DIY reaction pods](/posts/diy-reaction-pod-part-1/), two two-color front shells plus four flat plates in PLA with 0.4 mm nozzles, was estimated at 483 minutes (just over 8 hours) and 113.5 g on my Creator 5 Pro.

## What does the printer's speed spec actually change?

Speed ratings overstate the gain on small parts. Take the Bambu Lab P2S: 600 mm/s toolhead speed, 20,000 mm/s² acceleration, and a 40 mm³/s hotend flow limit. A benchmark of a Benchy-style test boat on the P1S (same acceleration class) took about 18 minutes, against 41 minutes on an Ender 3 V3 SE. That is roughly a 2.3x gain from a printer with a far higher speed rating. Small parts never reach top speed because the head is constantly turning corners. One forum user reported a deliberately fast Benchy that still took 44 minutes with a slow-flow filament profile. The limit there was flow, not motion.

What decides the time is volumetric flow. Bambu's own wiki gives the formula: layer height × line width × print speed. A hotend can only melt so much plastic per second. A rough floor for any part is its mass divided by that melt rate. One calculator uses grams × 806.5 ÷ flow rate, times an overhead factor. By that math, 50 g of PLA on a 25 mm³/s printer takes about 30 minutes.

That 30 minutes is a floor, not a forecast. The weight-based guide above puts a 50 g part at about 3.3 hours on a fast printer. Outer walls, small features, bridges, and layer changes all run well below the flow ceiling. For planning, use roughly 15 g/h on a fast CoreXY with default profiles, and let your slicer refine it.

## How do layer height and nozzle size change print time?

Layer height is the biggest lever. Compared with 0.2 mm, one guide gives a multiplier of 1.6x for 0.12 mm and 0.71x for 0.28 mm. The same source's 50 g example runs 3.3 hours at 0.20 mm, 5.3 hours at 0.12 mm, and 2.1 hours at 0.32 mm. Halving layer height roughly doubles time because layer count doubles. A 60 mm tall part needs 300 layers at 0.2 mm and 600 at 0.1 mm.

I only drop that low when the part is mostly looks. My [four-color flexi unicorn](/posts/flexi-unicorn-multicolor-creator-5-pro/), a 77 × 39 × 49 mm toy, printed at 0.10 mm layers on the Creator 5 Pro to keep the curves smooth and give the color boundaries more layers to land on. That costs time, so for functional parts I go straight back to 0.20 mm.

A bigger nozzle helps more. A 0.6 mm nozzle at 0.4 mm layers can cut print time 50 to 60% against a 0.4 mm nozzle at 0.2 mm on large, plain parts. If your printer supports it, a [high-flow hotend or 0.6 mm hardened nozzle](https://www.amazon.com/s?k=Bambu+Lab+High+Flow+Hotend&tag=mizubikes-web-20) is a better speed upgrade than chasing acceleration numbers. Bambu says its high-flow nozzle can cut print time by up to 30%, tested with PLA Basic, 15% infill, and a 300 mm cube. That is a best case on a large part.

My own number is more modest than that 50 to 60% best case. I keep hotends from 0.2 to 0.8 mm for my P1S, and I pick one per project rather than leaving one nozzle in for everything.

![My P1S hotends in a stepped holder on the bench: 0.2, 0.4 and 0.8 mm hotends in their slots, with spares in the tray below](/images/bambu-hotend-nozzle-holder-0-2-to-0-8.webp)
*My P1S hotends, labeled by nozzle size, in a holder next to the printer.*

- **0.2 mm:** fine details and small parts that need crisp edges. It's the slowest, so it only goes in when detail is the point.
- **0.4 and 0.6 mm:** everything in between. The [0.6 mm is my default](/posts/my-3d-printing-setup/) and prints a lot of my models 30 to 40% faster than the 0.4. The layer lines show a little more, which doesn't matter on a functional part.
- **0.8 mm:** large projects, or faster work that doesn't need fine detail.

More on how I pick and swap them in [why I keep 0.2 to 0.8 mm nozzles for my P1S](/posts/why-i-keep-different-nozzle-sizes-bambu-p1s/).

There is a strength cost to going too thick. A common rule is to stay below about 75% of nozzle diameter, because above that the layers bond poorly and the part can split along layer lines. Layer adhesion is already the weak axis, so on a load-bearing part I would pick 0.2–0.24 mm on a 0.4 mm nozzle and save the 0.28 mm for hidden or jig parts.

## Does infill or wall count matter more for print time?

Less than people expect. Dropping from 20% to 10% gyroid saves a modest slice of total time, since infill prints fast and sparse while perimeters print slowly and solid. The same source points out that for strength, extra walls give more per minute than extra infill. That matches the load-path reasoning in [3D print strength: walls vs infill vs orientation](/posts/3d-print-strength-walls-infill-orientation/). Add walls where the load goes, and don't chase infill percentage.

Orientation matters for time too, because it sets layer count and support volume. Laying a part flat cuts layers but may put the load across layer lines. Decide on strength first, then optimize time within that orientation.

## Which materials print slower?

Material sets a melt-rate ceiling, and the slicer slows the toolhead to stay under it. At a 0.2 mm layer and 0.45 mm line, speed is the max volumetric speed divided by 0.09. A calculator that tabulates Bambu Studio presets gives these values:

| Profile | Max flow (mm³/s) | Implied max speed (mm/s) |
|---|---|---|
| Bambu PLA Basic (X1C) | 21 | ~233 |
| Bambu PETG HF (X1C) | 21 | ~233 |
| Generic ABS | 15 | ~167 |
| Generic PLA / Generic PETG | 12 | ~133 |
| Generic TPU | 3.2 | ~36 |

Those figures come from Bambu Studio preset values, and I worked out the speed column myself. Carbon-fiber nylons and PET are slower still. Bambu's wiki recommends under 100 mm/s and about 8 mm³/s for PET-CF and PAHT-CF. That is roughly 89 mm/s at the same layer and line width, which is about a third of the PLA Basic number. A part that takes 3 hours in PLA can easily take 6 or more in a CF nylon or TPU. See the [PLA-CF vs PETG-CF vs PA-CF comparison](/posts/pla-cf-vs-petg-cf-vs-pa-cf/) and the [TPU printing guide](/posts/tpu-printing-guide-settings-direct-drive-brands/) for what those materials need beyond slower speed.

Third-party filament often tops out lower than the vendor's own high-speed formulations. Lowering the max volumetric speed a few mm³/s is normal, and the printer simply slows down where it would otherwise starve the nozzle.

## What time isn't in the slicer estimate?

The slicer number covers motion and extrusion. Heat-up and cool-down come on top, and for engineering materials they are real. On the P2S, Bambu's wiki says the printer preheats for 5 minutes with a bed under 90 °C, and for 30 minutes at 90 °C or above, because it has no active chamber heater. Users commonly report waiting about 15 minutes, or until the chamber reaches roughly 50 °C for ABS. For ASA, one guide adds 30 to 60 minutes of cooling inside the closed chamber before removal. A 2-hour ASA part is closer to 3 hours of occupied printer. The warping mechanics are in [fixing ABS and ASA warping](/posts/fix-abs-asa-warping/).

Drying is the other hidden block. Wet filament doesn't print slower, but it forces reprints, which is the most expensive time of all.

A failed print costs more time than any slicer setting. My P1S has mostly been a hit-print-and-walk-away machine, and the failures I've had on it were filament problems that I caught by hand. The worst failure I've written up was adhesion: a [flexi dog whose tail segment let go](/posts/bed-adhesion-failure-glue-cleaning-skin-oils/) partway through, after which the printer spent the rest of the print laying spaghetti. For print-in-place parts with lots of small footprints, a washed plate and a thin coat of glue stick now come before I hit print.

## How can I estimate print time before slicing?

Pick the method that matches what you have:

1. **From CAD:** estimate part mass (volume × density × shell-plus-infill fraction), then divide by roughly 15 g/h for a fast printer at default settings. Use about 6–8 g/h for a budget bed-slinger, based on the weight table's slower printer classes.
2. **From the slicer:** read the time-by-feature breakdown. If outer walls dominate, layer height and wall speed are your levers. If infill dominates, use a bigger nozzle or sparser infill.
3. **From the flow limit:** if the estimate seems too slow, check the filament's max volumetric speed. Bambu notes that an unexpectedly slow print often traces back to that setting.

Printer choice also matters, but within limits. If you are weighing machines on speed, the [Prusa Core One vs Bambu Lab P2S comparison](/posts/prusa-core-one-vs-bambu-lab-p2s/) covers the functional-part tradeoffs beyond raw numbers.

## When should you not chase speed?

Slow down for parts where the mechanism matters more than the clock. Snap fits, press fits, and sealing surfaces depend on dimensional accuracy, which suffers at high accelerations and with a flow-starved nozzle. Heat-exposed ASA, ABS, and nylon need a warm chamber, and rushing the preheat is the usual cause of layer splits. Fast profiles also hide under-extrusion, which shows up as weak layers rather than a visible defect. For a bracket that carries load, a 40-minute saving is not worth a part that fails along its layer lines.

For everything else, the efficient order is: raise layer height where surface doesn't matter, move to a 0.6 mm nozzle for large parts, add walls instead of infill, and check the filament's flow limit before blaming the printer.

## Sources

- [Bambu Lab P2S technical specifications](https://bambulab.com/en/p2s/specs)
- [Bambu Lab wiki: volumetric speed](https://wiki.bambulab.com/en/knowledge-sharing/volumetric-speed)
- [Bambu Lab wiki: P2S first-layer optimization guide](https://wiki.bambulab.com/en/p2s/troubleshooting/first-layer-printing-optimization-guide)
- [Bambu Lab wiki: PET-CF / PAHT-CF filament guide](https://wiki.bambulab.com/en/filament/petcf_ppacf)
- [Tom's Hardware: fastest 3D printers benchmarked](https://www.tomshardware.com/news/3d-printer-speed-hierarchy)
- [3DPrintCalcs: typical print times by size](https://3dprintcalcs.uk/answers/how-long-does-a-3d-print-take/)
- [Bambu High Flow Hotend for H2/P2S](https://us.store.bambulab.com/products/bambu-high-flow-hotend-h2-p2s)
