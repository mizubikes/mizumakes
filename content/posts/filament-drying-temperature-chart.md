---
title: "Filament Drying Temperature Chart by Material"
date: 2026-11-29
description: "A filament drying temperature chart for PLA, PETG, ASA, TPU, PC and nylon from Bambu, Prusa and Polymaker data, with times and spool limits."
slug: filament-drying-temperature-chart
categories: ["Guides"]
tags: ["filament drying", "nylon", "PETG", "TPU", "dryer"]
cover:
  image: "/images/Parts-printed-in-printer.png"
  alt: "Desktop 3D printer on a workbench"
  caption: ""
  relative: false
draft: false
---

*MizuMakes may earn a commission from links in this post.*

Here is the short version of the filament drying temperature chart: dry PLA at about 45–55 °C, PETG at 55–65 °C, ASA and ABS at 70–85 °C, TPU at 60–70 °C, PC at 75–85 °C and nylon at 80–90 °C, for 4–12 hours. Where you land inside a range depends on the maker, the spool, and the dryer you own. Every number below is a manufacturer recommendation for that maker's own product, not a universal constant, so treat it as a starting point and check the data sheet for the spool in your hand.

The reason to care is mechanical. Water trapped in the filament flashes to steam in the hot end, and you get voids, poor bonding between layers, and surface blisters. Layer adhesion is already the weak axis of a printed part, and wet filament makes it worse. If you're printing a bracket or a snap fit, that's the difference between a part that holds and one that delaminates at the first real load. For more on that weak axis, see [3D print strength: walls vs infill vs orientation](/posts/3d-print-strength-walls-infill-orientation/).

## Filament drying temperature chart by material

Three makers publish enough detail to build a useful table: Bambu Lab, Prusa and Polymaker. The columns below show where they agree and where they don't. Bambu's figures are for a forced-air oven.

| Material | Bambu Lab (oven) | Prusa | Polymaker |
|---|---|---|---|
| PLA | 50 °C, 8 h | 45 °C, 6 h | 55 °C, 6 h |
| PETG | 60–65 °C, 8 h | 55 °C, 6 h | 60 °C, 6 h |
| ASA | 75–85 °C, 8 h (ABS/ASA) | 80 °C, 4 h | 70 °C, 7 h |
| TPU | 70 °C, 8 h | 60 °C, 4–6 h | not verified |
| PC | 75–85 °C, 8 h | 85 °C, 5 h (PC Blend) | 75 °C, 6 h (PolyLite PC) |
| Nylon / CF nylon | 75–85 °C, 8–12 h | 90 °C, 6 h (PA11-CF) | 80 °C, 12 h (PA6-CF); 100 °C, 8 h (CoPA) |

Two things stand out. First, the spread for the same polymer can be 10–20 °C. Polymaker's CoPA nylon runs at 100 °C while Bambu stops at 75–85 °C for its nylon grades. Second, the times differ by a factor of two for ASA (4 h vs 8 h). That doesn't mean one maker is wrong. It reflects different spool sizes, dryer airflow, and how each company validated its own material.

Fiber-filled grades generally follow the base polymer. A PETG-CF spool dries like PETG, and a PA-CF spool dries like nylon. Bambu's AMS table lists PETG-CF at the same 65 °C for 12 h as plain PETG.

For the hot end of the range, Bambu lists 100–140 °C for 8–12 hours for PPA-CF and PPS-CF. A hobby dryer can't do that. That's oven territory.

## Why do manufacturers give different drying temperatures for the same filament?

Each maker is describing its own formulation on its own spool in its own equipment. A PLA with a lower glass transition (roughly 55–60 °C is the commonly cited softening zone) needs a gentler cycle than one with a higher-heat additive package. The practical rule is to start at the lower temperature in the range and extend the time rather than raising the temperature.

There's a hard ceiling for PLA. One guide notes that PLA starts to soften around 55–60 °C, so wraps can fuse or the spool can deform if you push it. Prusa gives the same warning in general terms: don't exceed the listed temperatures or the filament will soften and stick together.

Time works the same way in reverse. Prusa's guidance is to stick to the recommended times to prevent overdrying, so longer is not free. For nylon, Prusa's general advice is at least 4 hours at a temperature below 90 °C, which is a floor and a ceiling, not a target.

## Will my filament dryer or AMS reach these temperatures?

Check this before buying anything. A common single-spool dryer like the SUNLU S2 has a 70 °C maximum. Against the table above, that covers PLA, PETG and TPU comfortably. It falls short of Bambu's 75–85 °C for ASA, PC and nylon. One review roundup notes that a 70 °C unit handles 6 of the 10 materials in Bambu's chart. You can still dry nylon in a 70 °C unit by running it longer, but expect a compromise, and expect to print from the box.

SUNLU's store price was listed around $44.99 as of November 18, against a $79.99 list price, so check current pricing. If you only run PLA, PETG and TPU, a [SUNLU Filament Dryer S2](https://www.amazon.com/s?k=SUNLU+Filament+Dryer+S2&tag=mizubikes-web-20) class unit is enough. If you plan on nylon or PC, buy a dryer rated to 85–90 °C or use a convection oven with a separate thermometer. Prusa warns that home ovens measure temperature poorly and many can't go low enough for PLA.

If you use Bambu's AMS hardware, the ceilings are fixed. The wiki lists 65 °C maximum for the AMS 2 Pro and 85 °C for the AMS HT. That makes the AMS 2 Pro a PLA/PETG tool, and ABS, ASA, PC and nylon belong in the HT. I cover the differences in [AMS vs AMS 2 Pro vs AMS HT](/posts/bambu-lab-ams-vs-ams-2-pro-vs-ams-ht/). Bambu also warns that mixed loads are risky. When you dry a higher-temperature filament, PLA and TPU must come out first or they'll soften and deform.

## How do you dry on the heated bed, and what changes?

Bambu publishes separate heated-bed numbers because the plate is hotter than the air around the spool. Its figures are 60–70 °C for 12 hours for PLA Basic, 75–85 °C for 12 hours for PETG, and 90–100 °C for 12 hours for ABS, ASA, PC and fiber-filled nylon. These are plate temperatures, not filament temperatures, so don't copy them into an oven or dryer.

The method needs a lid. Bambu says to flip the filament every 6 hours and cover it with the packaging box or a PC box. The filament closest to the plate runs hotter, which is why the flip matters. It also only works on an enclosed printer with spools rated for the plate temperature.

For a more complete rundown of methods, see [how to dry filament: dryer box vs dehydrator vs heated bed](/posts/how-to-dry-filament-dryer-box-vs-dehydrator-vs-heated-bed/).

## Which materials must be dried, and which are optional?

This is where the chart turns into engineering judgment. Bambu marks some materials as required before use even when new. One summary of its guidance lists nylon, TPU, PC, PVA and PETG-HF in that group. Its PLA page says PLA can generally be used out of the box without drying, with exceptions for silk, CF and wood grades.

Nylon is the extreme case. Prusa says badly stored polyamide can take on up to about 10% of its weight in water. If you're printing a gear, bushing or CF nylon bracket, treat drying as part of the print process, not a fix for when something goes wrong. Polymaker's PA6-CF sheet also calls for annealing at 90 °C for 2 hours, and a dry spool is the starting point for getting the layer strength that justifies using nylon in the first place.

PVA is the outlier in the chart. Bambu's H3C guide specifies 85 °C for 18 hours for pre-drying, while Raise3D recommends 80 °C for 8–12 hours. Some dryer presets use 45 °C. Pick the maker's number for your brand. Because PVA re-wets so quickly, Bambu says to put it into a dry environment immediately after drying, without waiting for it to cool.

TPU also needs attention. Bambu's TPU guide says to always dry TPU before printing, and notes that the AMS 2 Pro's 65 °C ceiling is below the recommended TPU drying temperature. See the [TPU printing guide](/posts/tpu-printing-guide-settings-direct-drive-brands/) for the print settings that follow.

## What does drying not fix?

Drying removes absorbed water. It doesn't undo damage already done. One guide notes that drying can't reverse hydrolytic degradation, so a spool left wet for months in humid air may never fully recover. I'd treat that as a reasonable caution rather than a hard rule, since it's from a secondary source.

Symptoms can also mislead. Popping and stringing can come from incorrect temperature, retraction or flow settings as well as moisture. If a freshly dried spool still strings, tune before drying again. The order is in [best slicer settings to reduce stringing](/posts/best-slicer-settings-to-reduce-stringing/).

Last, check the spool. Prusa notes older black Prusament spools can be heated safely up to 45 °C before the cardboard core loosens, while newer spools (from October 2025) handle 90 °C. A spool rated below your drying temperature is the real limit. Respool onto a heat-rated spool if needed.

## Storage after drying

Drying only matters if the filament stays dry. Bambu's TPU guide recommends storing in a sealed environment below 20% RH, and Bambu notes PVA stays dry for only about 1–3 days in a 20% RH environment. For nylon, PVA and TPU, print from the dryer or a sealed box with desiccant. For PLA and PETG, a sealed bag with desiccant between sessions is usually enough.

## Sources

- [Bambu Lab Wiki: PLA usage and drying recommendations](https://wiki.bambulab.com/en/filament/pla)
- [Bambu Lab Wiki: ABS / ASA / PC usage guide](https://wiki.bambulab.com/en/filament/abs_asa_pc)
- [Bambu Lab Wiki: PVA printing guide for H3C / P3C](https://wiki.bambulab.com/en/h3c/manual/pva-printing-guide)
- [Prusa Knowledge Base: Polyamide (Nylon)](https://help.prusa3d.com/article/polyamide-nylon_167188)
- [Prusa Knowledge Base: Drying filament](https://help.prusa3d.com/article/drying-filament_332086)
- [Polymaker: PolyMide PA6-CF product info sheet](https://polymaker.com/wp-content/tech-docs/PolyMide_PA6-CF_PIS_EN_V1.4.pdf)
- [SUNLU FilaDryer S2 product page](https://www.sunlu.com/products/filadryer-s2-filament-dryer)
