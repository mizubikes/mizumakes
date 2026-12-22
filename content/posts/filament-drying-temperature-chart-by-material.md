---
title: "Filament Drying Temperature Chart by Material"
date: 2026-11-30
lastmod: 2026-12-22
description: "A filament drying temperature chart by material, built from Bambu, Prusa and Polymaker data, with times, spool limits, and dryer ceilings."
slug: filament-drying-temperature-chart-by-material
categories: ["Materials"]
tags: ["filament drying", "dryer", "nylon", "PETG", "moisture"]
cover:
  image: "/images/filament-drying-temperature-chart-by-material-cover.webp"
  alt: "Creality SpacePi X4L two-chamber filament dryer, its display showing 75 °C for PA-CF"
  caption: "Creality SpacePi X4L filament dryer. Image: Creality"
  relative: false
draft: false
---

*MizuMakes may earn a commission from links in this post.*

The short version of any filament drying temperature chart: PLA around 45–55 °C, PETG around 55–65 °C, ASA and ABS around 70–85 °C, TPU 60–70 °C, PC 75–85 °C, and nylon or PA-CF 80–100 °C. Times run 4–12 hours depending on the material and how wet the spool is. The catch is that makers disagree by 10–20 °C for the same polymer, so the chart below shows each maker's numbers side by side instead of one "universal" value.

**What I actually do:** I don't dry the PLA and PETG I print most often. They go straight from the spool onto the printer. I dry TPU when it starts stringing, and sometimes ABS and ASA, in a filament dryer box. The one time PLA gave me real trouble, it was an old spool that had sat in my garage for a long time and gone brittle, and it clogged my [Creator 5 Pro](/posts/why-i-chose-flashforge-creator-5-pro/) until I swapped in a fresh one. So treat the numbers below as what to run when a spool needs it, not a step before every print.

This matters for functional parts because water in the melt flashes to steam at the nozzle. That leaves voids and weak layer bonds, and layer adhesion is already the weak axis. Bambu's own data on PA6-CF is a good illustration: flexural strength is listed at 151 MPa versus 95 MPa, and modulus at 5460 versus 3560 MPa, between its dry and humid states. If you want the how-to on equipment, see [dryer box vs dehydrator vs heated bed](/posts/how-to-dry-filament-dryer-box-vs-dehydrator-vs-heated-bed/). This post is the numbers.

## Filament drying temperature chart by material

These are manufacturer-published settings for specific products. Bambu figures are for a forced-air convection oven. Prusa figures are for Prusament. Polymaker figures are as compiled by third-party trackers from its data sheets, so check your own spool.

| Material | Bambu Lab (oven) | Prusament | Polymaker (compiled) |
| --- | --- | --- | --- |
| PLA | 50 °C, 8 h | 45 °C, 6 h | 55 °C, 6 h |
| PETG | 60–65 °C, 8 h | 55 °C, 6 h | 60–65 °C, 6 h |
| ASA / ABS | 75–85 °C, 8 h | ASA 80 °C, 4 h | ASA 70 °C, 7 h |
| TPU | 70 °C, 8 h | 60 °C, 4–6 h | TPU95 70 °C, 8 h |
| PC | 75–85 °C, 8 h | PC Blend 85 °C, 5 h | PolyLite PC 75 °C, 6 h |
| PA6-CF / PET-CF / nylon | 80 °C, 8–12 h | PA11-CF 90 °C, 6 h | CoPA 100 °C, 8 h; PA6-CF20 100 °C, 10 h |

Two more entries from Bambu's tables. PPA-CF is listed at 100–140 °C for 8–12 hours, which is beyond most spool plastics and any consumer dryer, so it is an oven-only job. PVA is listed at 80 °C for 8–12 hours.

## Why do manufacturers disagree on drying temperature?

The spread is real. Prusa dries its PETG at 55 °C while Bambu Lab uses 65 °C for PETG Basic. Part of the reason is the formulation. Part is the equipment: a forced-air oven, a still-air dryer box, and a heated bed all transfer heat differently. Part is the spool, which I cover below.

The temperature ceiling is the polymer's softening behavior, not a target. PLA has a glass transition around 60 °C, while ABS sits around 105 °C. That is why PLA gets the lowest setting and ABS and nylon get much hotter ones. Water leaves faster as you get closer to the transition, which is why the safe margin is narrow. It also explains why TPU and PLA need to come out of a chamber before you run a hot cycle. Bambu says to remove PLA and TPU first when drying hotter materials like ABS or PETG, or they can soften and deform.

The practical rule: use the numbers on your spool or the maker's page. Use the table above for sanity checks and for no-name filament, where you should start at the low end of the range.

## How long should you dry filament?

Time depends on how much water is in the spool, how thick the wound filament is, and how well air moves through it. Published times run from 4–6 hours for Prusament TPU to 8–12 hours for PA6-CF.

Two points on time:

First, more is not always better. Prusa tells users to stick to its recommended times to prevent overdrying. Bambu also warns that PC can become brittle after repeated heating and cooling cycles.

Second, the published times assume a particular starting point. Polymaker's PolyDryer times are based on samples exposed to 25 °C and 70% RH for five days. A spool that has sat open for months needs longer. Nylon is the worst case: Bambu notes that PA-based filaments absorb a lot of moisture after about three months in open air, and after that they become very difficult to dry in a conventional convection oven at 80 to 90 °C. Seal nylon from day one.

## Which filaments need drying before functional prints?

The materials differ in how forgiving they are. Bambu splits them into two groups: it marks drying as required for PLA Wood, every TPU grade, PC, PVA, the PA and PET carbon- and glass-filled grades, PPA-CF and PPS-CF, and only recommended for plain PLA, PETG, ABS and ASA.

For PLA, Prusa's position is that drying is not usually necessary, but 45 to 50 °C for 4 to 6 hours helps if you see stringing, bubbling or rough surfaces after long storage. I'd treat PLA as dry-on-symptoms. PETG brackets and enclosures are worth a preventive dry if the spool has been open for a few weeks. See [best PETG brands compared on TDS numbers](/posts/best-petg-filament-brands-functional-parts/) for which ones publish drying data.

Nylon, PA-CF, PC and TPU are the ones where I would treat drying as part of the process, not a repair. For carbon-filled grades, the filler does not absorb water; the base polymer does, so use the base polymer's schedule, and see [PLA-CF vs PETG-CF vs PA-CF](/posts/pla-cf-vs-petg-cf-vs-pa-cf/) for how much the matrix matters for strength. Note that CF filaments also need [a hardened steel nozzle](/posts/hardened-steel-nozzle-abrasive-filaments/).

A wet spool doesn't show up as a single clean failure. It looks like popping, stringing, rough surfaces, and layers that delaminate under load. If a part is going to carry a load, dry before you print it, not after it fails. Prusa's own storage targets show how much tighter the humidity limits get: PLA below 30% RH, PETG, TPU, PVA, PC and BVOH below 20%, and ASA below 30% and ideally below 10%.

## Can your dryer or AMS actually reach the number?

Check the equipment ceiling before you commit a spool to a cycle. For Bambu's units, the AMS 2 Pro maxes out at 65 °C and the AMS HT at 85 °C. That means for ABS, ASA, PC, TPU and nylon, Bambu's table warns the AMS 2 Pro may not dry them fully. For the full comparison, see [AMS vs AMS 2 Pro vs AMS HT](/posts/bambu-lab-ams-vs-ams-2-pro-vs-ams-ht/).

Standalone dryers have the same issue. The SUNLU FilaDryer S2 and S4 are rated to 70 °C, which covers PLA, PETG and ASA but sits below Bambu's 75–85 °C for PA and PC. Polymaker says its own PolyDryer's highest range is 68–73 °C. If you want to see what a 70 °C-class dryer looks like, search for the [SUNLU FilaDryer S2](https://www.amazon.com/s?k=SUNLU+FilaDryer+S2&tag=mizubikes-web-20). A forum user's anecdote suggests some people have had success with PET-CF and PAHT-CF in dryers that top out at 70 °C, but that means longer cycles and is not what the maker specifies. Treat it as a workaround. For nylon you plan to use for real parts, a dryer that reaches 80 °C or an oven is the cleaner answer.

The heated bed is another route on enclosed printers. Bambu's bed settings are higher than its oven numbers because the heat comes from one side: 90–100 °C for 12 hours for PA6-CF and 80 °C for 12 hours for PETG. You need a cover over the spool, and Bambu says to flip the spool every 6 hours.

## What can go wrong when drying?

The main failure is overheating the spool. Drying PLA at PETG temperatures can deform the spool, fuse outer wraps together and leave a spool that won't feed. The spool itself can also be the limit: Bambu's data sheets list PLA and PETG on a spool rated to 70 °C and ABS, ASA, PC, TPU and nylon on one rated to 90 °C. Prusa also noted that its older black spools can safely be heated only to 45 °C without extra steps.

Home ovens are the other trap. Home ovens often don't hold low temperatures exactly, and an overshoot softens PLA and warps spools, so use an oven thermometer rather than trusting the dial.

Last, drying and storage are separate jobs. Prusa states its Drybox is for keeping filament dry during printing, not for drying wet filament. Dry first, then seal it with fresh desiccant or print from a dryer. A dry spool left on an open shelf is wet again within days for nylon and weeks for PETG.

## Quick decision guide

If the spool is PLA and prints cleanly, leave it alone. If it is PETG or ASA and has been open a while, dry it at the maker's number, or at the low end of the range for unknown brands. If it is TPU, PC, nylon or any CF/GF engineering grade, dry before every critical print and keep it sealed while printing. And check the dryer's real ceiling before you trust a cycle.

## Sources

- [Bambu Lab Wiki: PET-CF / PPA-CF / PPS-CF / PA6-CF usage guide](https://wiki.bambulab.com/en/filament/petcf_ppacf)
- [Bambu Lab Wiki: ABS / ASA / PC usage guide](https://wiki.bambulab.com/en/filament/abs_asa_pc)
- [Bambu Lab Wiki: PETG usage guide](https://wiki.bambulab.com/en/filament/petg)
- [Prusa Knowledge Base: Drying filament](https://help.prusa3d.com/article/drying-filament_332086)
- [Polymaker Wiki: PolyDryer FAQ](https://wiki.polymaker.com/polymaker-products/accessories/polydryer-tm)
- [Nanopack: Filament drying temperature chart (Polymaker data sheet compilation)](https://nanopack.org/materials/drying-3d-printer-filament/)
