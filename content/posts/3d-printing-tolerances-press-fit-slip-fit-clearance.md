---
title: "3D Printing Tolerances: Clearances for Press and Slip Fits"
date: 2026-12-13
lastmod: 2026-12-22
description: "3D printing tolerances explained: clearance numbers for press fits, slip fits, and holes, plus slicer hole compensation and a test coupon method."
slug: 3d-printing-tolerances-press-fit-slip-fit-clearance
categories: ["Design"]
tags: ["tolerances", "press fit", "hole compensation", "clearance"]
cover:
  image: "/images/Parts-printed-in-printer.png"
  alt: "Several 3D printed plastic parts with holes and pins laid out on a workbench"
  caption: ""
  relative: false
draft: false
---

*MizuMakes may earn a commission from links in this post.*

For 3D printing tolerances on a calibrated FDM printer, assume about ±0.2 mm of accuracy and design the gap for the fit you want. As a starting point, that is roughly 0 to −0.1 mm net (a slight interference) for a press fit, +0.2 to +0.4 mm on the diameter for a slip fit, and +0.4 mm or more for a loose fit. These are starting points, not constants. A well-calibrated FDM printer holds about ±0.2 mm in XY, and Prusa's design guidance warns that no universal tolerance value exists, because geometry, orientation, calibration, settings, and material all matter.

The rest of this post covers why holes print small, how to turn those numbers into CAD dimensions, and how to calibrate with a ten-minute test print instead of a six-hour failure.


**From my bench:** I design my own parts in SolidWorks (like my [soldering wire holder](/posts/wire-holder/)), and clearances are where those parts succeed or fail. My first multi-color job on the Creator 5 Pro was a print-in-place [flexi unicorn](/posts/flexi-unicorn-multicolor-creator-5-pro/), and its joints only work if the printer holds its clearances. That's why I run the toolhead offset calibration before any multi-tool job.

## What are realistic 3D printing tolerances for FDM?

Published figures vary with the machine class. One accuracy survey puts desktop FDM around ±0.5 mm and industrial FDM around ±0.2 mm. For mid-range machines, one guide lists ±0.08 to 0.2 mm in XY and ±0.1 to 0.25 mm for holes. Your own printer, nozzle, and material will land somewhere in that spread.

Tolerance also stacks across a mating pair. If a peg grows 0.15 mm and the hole shrinks 0.15 mm, the real interference is 0.30 mm. That is why a gap that looks generous in CAD can bind on the bench.

## Why do 3D printed holes come out too small?

Three things push in the same direction. Slicers turn circles into polygons, extruded lines bulge inward at corners, and inner contours shrink as they cool. Small FDM holes often come out 0.1 to 0.3 mm undersize. Pins and bosses, by contrast, come out close to size or slightly over, so the same nominal gap feels tighter on a hole than on a slot.

Orientation matters too. A vertical hole (axis along Z) stays rounder. Horizontal holes sag at the top, so use a 45° teardrop top or a removable sacrificial bridge layer. If you print a bearing bore or pin hole with its axis horizontal and leave it round, expect an egg shape.

## How much clearance for a press fit, slip fit, or loose fit?

The table below is my synthesis of published starting values for a 0.4 mm nozzle, PLA or PETG, and a printer with calibrated flow. Gaps are **diametral** (hole minus pin), measured on the printed parts.

| Fit | Diametral gap | Typical use |
| --- | --- | --- |
| Press / interference | −0.1 to 0 mm | Magnets, dowels, bushings |
| Snug / locating | 0 to +0.2 mm | Removable lids, alignment pins |
| Slip / sliding | +0.2 to +0.4 mm | Shafts, sliders, drawers |
| Loose / free | +0.4 to +0.6 mm | Bolt clearance, parts that must drop in |

**The gaps I actually use:** my starting gaps, in inches, are about 0.003 in (0.08 mm) for a press fit, 0.006 in (0.15 mm) for snug, 0.010 in (0.25 mm) for slip and 0.020 in (0.5 mm) for loose. Those are total gaps, hole minus pin, and even the press fit is a small positive gap rather than interference, because printed holes come out a little undersize. They're starting points, not rules: they vary with the part's geometry and the material, so I adjust from there. When a fit really matters, I sometimes print just a small section of the part first to check it before committing to the whole print.

The sources disagree, which is a useful reminder that these are ranges. One guide gives −0.1 to −0.2 mm for a press fit, 0 to +0.1 for a snug push, and +0.2 to +0.4 for a sliding fit. Another gives −0.05 to 0 for a press fit and +0.2 to +0.3 for a slide. A print-service guide that doesn't assume hole compensation lists 0.2 to 0.3 mm for a press fit and 0.4 to 0.6 mm for a slip fit, and that works because FDM holes print small, so the positive CAD gap closes up.

The number to watch is per side versus diametral. A 5.00 mm pin in a 5.20 mm hole is 0.20 mm of diametral clearance, or 0.10 mm per side. Mixing the two conventions is the most common reason a copied clearance chart fails. For parts that move, Prusa suggests at least 0.3 mm as a first value, which for a pin means 0.3 mm per side. That is a conservative starting number for hinges and print-in-place work.

## How do you set X-Y hole compensation in the slicer?

Correct the systematic error once in the slicer, then design with round numbers in CAD. In OrcaSlicer and Bambu Studio the settings sit under Quality, Precision, as X-Y Hole Compensation and X-Y Contour Compensation. They do different jobs. Hole compensation changes only the circular hole, and contour compensation moves the outer outline while leaving the hole unchanged.

The procedure is simple. Print a test piece with a few known holes, measure them, and take the average error. Divide that error by two and enter the result as the hole compensation value. If a hole measures 0.5 mm too small, +0.25 mm of compensation corrects it.

There are caveats:

Hole compensation only applies to layers where the hole is a closed loop. Layers where side holes break the loop get no hole compensation and only the outer contour setting applies. A horizontal through-bore therefore ignores the hole setting. One calculator notes that horizontal through-bores form open layer contours, so hole-only compensation has no effect.

The value is also material-specific. One forum user observed that hole compensation needs adjusting for each filament and setting. Keep a separate value per material and nozzle, and retest after you change flow or temperature. Using both hole and contour compensation together has also produced artifacts. A Bambu forum thread describes the compensation appearing to double when both are on, so change one at a time.

## Does filament choice change your tolerances?

Mostly through shrinkage, and mostly on large parts. A printed-part study summarized by 3DCalculators measured PLA at 0.35 to 0.63% in XY and PETG at 0.54 to 0.76%. Other guides publish different ranges, such as 0.2 to 0.3% for PLA and 0.7 to 0.9% for ABS and ASA. The ranges overlap, but the ordering holds: PLA is the most stable, PETG is close behind, and ABS/ASA are worse.

Scale matters more than the percentage. A 10 mm boss loses about 0.02 mm to PLA shrinkage, which is noise next to the hole undersizing above. On a 100 mm enclosure, 0.6% is 0.6 mm, and that is where it hurts. One guide suggests adding about 0.05 to 0.1 mm to PLA clearances when printing PETG.

For ABS and ASA, the warping fixes in [Fix ABS and ASA Warping: Chamber, Bed, Fan Settings](/posts/fix-abs-asa-warping/) matter as much as any clearance number. If you're choosing a PETG for fit-critical parts, diameter consistency is worth checking on the TDS, as in [Best PETG Filament Brands for Functional Parts (TDS Compared)](/posts/best-petg-filament-brands-functional-parts/). Note that TDS values describe injection-molded or ideal specimens. They don't predict printed dimensions, so calibrate on your own prints.

## Do printed press fits loosen over time?

Yes. Plastics creep and stress-relax. DuPont notes that plastic creeps and stress-relaxes under a press fit, so some loosening should be expected. For printed parts, a PLA press fit under constant stress relaxes over months, and faster anywhere warm. A press-fitted bearing near a stepper motor is exactly that case.

More interference doesn't fix it. At 0.2 to 0.3 mm of interference you split perimeters or crack layer lines instead of gripping harder. A better approach is mechanical retention: a shoulder with a retaining cap, or a slotted socket, holds a bearing more reliably than interference alone. Crush ribs help too, because round interference holes concentrate hoop stress and crack along layer lines.

For anything that carries torque or gets reassembled, skip the press fit and use hardware. [Heat Set Inserts vs Printed Threads vs Captive Nuts](/posts/heat-set-inserts-vs-printed-threads-vs-captive-nuts/) covers that decision. Because layer adhesion is the weak axis, the wall count around a bore also matters. [3D Print Strength: Walls vs Infill vs Orientation](/posts/3d-print-strength-walls-infill-orientation/) explains how to keep the bore's hoop stress on continuous perimeters.

## How do you test a fit before the real print?

Print a small coupon first. Make a pin and a row of holes in 0.1 mm steps; one guide suggests holes from 9.8 to 10.4 mm with a 10 mm pin. Note which hole pushes in firmly and which slides freely, and record them as your press-fit and slip-fit numbers for that material. If the fit is wrong, adjust the dimension by 0.05 mm and reprint the coupon, not the long part.

Measure rather than guess. A set of digital calipers resolves 0.01 mm, which is finer than the printer's accuracy. Also measure the actual pin or bearing you're mating to. Never assume a nominal size.

Two more design details: chamfer the leading edge about 0.5 mm so the parts self-align, and expect elephant's foot at the bottom. That bulge is 0.1 to 0.3 mm on the bottom one or two layers, so chamfer the bottom edge of any part that must seat flat.

## When should you not rely on a printed fit?

Don't use printed holes where you need a true machined fit, such as precision bearing seats or datum surfaces. On a 50 mm diameter, an H7 hole can be at most 0.025 mm oversize, and printed parts can't reliably hold ISO fits. For those holes, printing the hole slightly undersized and bringing it to size with a drill or reamer is the most reliable method.

Also avoid tight fits in PLA anywhere hot. PLA's glass transition is around 60 °C, with a heat deflection temperature of 57 °C under 0.45 MPa on Bambu Lab's PLA Basic data sheet. Interference relaxes quickly near that. For hot environments, see [HT-PLA vs PETG: Annealed Heat Resistance Compared](/posts/ht-pla-vs-petg-annealing-heat-resistance/). Finally, apply tight tolerances only where the function needs them. Tolerance only the critical features and let a general note cover the rest.

## Sources

- [Bambu Lab Wiki: XY hole and contour compensation](https://wiki.bambulab.com/en/software/bambu-studio/xy-hole-contour-compensation)
- [Bambu Lab Wiki: 3D print shrinkage and hole compensation](https://wiki.bambulab.com/en/knowledge-sharing/3d-prints-shrinkage)
- [3DCalculators: Do 3D printed parts shrink?](https://3dcalculators.com/blog/do-3d-printed-parts-shrink)
- [Orinovate: 3D-printed hole tolerances](https://design.orinovate.com/en/library/learn/3d-printing-hole-tolerance)
- [3D Services USA: Snap fits, press fits, and clearances](https://3dservicesusa.com/blog/snap-fit-press-fit-3d-printed-assemblies)
- [Wyntek: Tolerances and fits (summarizing Prusa guidance)](https://wyntek.tech/wiki/tolerances-and-fits)
