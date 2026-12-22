---
title: "Fix ABS and ASA Warping: Chamber, Bed, Fan Settings"
date: 2026-12-09
lastmod: 2026-12-22
description: "How to fix ABS and ASA warping: chamber and bed temperatures from the data sheets, fan and brim settings, and design changes that keep corners flat."
slug: fix-abs-asa-warping
categories: ["How-To"]
tags: ["ABS", "ASA", "warping", "enclosure", "bed adhesion"]
cover:
  image: "/images/Parts-printed-in-printer.png"
  alt: "Enclosed 3D printer with the door closed on a workbench"
  caption: ""
  relative: false
draft: false
---

*MizuMakes may earn a commission from links in this post.*

To fix ABS and ASA warping, keep the whole part warm and stop it cooling unevenly. Close the enclosure and heat soak it, run the bed at the top of the filament's range, turn the part fan off for the early layers, and fuse a wide brim to the part. Bed temperature alone rarely saves a large part. The chamber matters more.

The rest of this post covers why those steps work, what the data sheets say about each one, and which design changes stop you fighting the same corner lift on every print.


**From my bench:** ASA is what I use for outdoor parts, like the custom headset spacer on my Factor road build. I print ABS and ASA on my [Creator 5 Pro](/posts/why-i-chose-flashforge-creator-5-pro/) because it has a heated chamber. My P1S doesn't do as well with those materials: the layers don't bond to each other as well. On the Creator 5 Pro I start with glue on its textured PEI plate and add a brim only if a part needs it. Even with the heated chamber, I've seen a small amount of lifting on prints with a large surface area in ASA and ABS.

## Why do ABS and ASA warp?

Both plastics shrink as they cool from extrusion temperature. The top layers cool and contract while the lower layers are still held at bed temperature, and that difference pulls the corners up. One forum explanation puts it simply: a smaller gap between extrusion temperature and surrounding temperature means less shrinkage stress. A hotter chamber and bed reduce the delta between molten and cooled plastic, which reduces the forces that pull the edges up.

The glass transition explains why the bed numbers sit so high. Polymaker's ASA data sheet lists a glass transition of 98 °C. One troubleshooting guide puts ABS near 105 °C and argues that a bed at 100–110 °C keeps the first few millimetres soft enough to relieve stress instead of storing it. Bambu's ABS sheet reports no glass transition figure, so treat the 105 °C number as a rule of thumb, not a TDS value.

ASA is not immune. Prusa describes ASA as warping less than ABS, but Prusa also notes that ASA can still shrink and detach even with the bed at 110 °C. Less warp-prone is not the same as warp-free.

## How do you fix ABS and ASA warping? Start with the chamber

The chamber is the biggest lever. Bambu's ABS and ASA data sheets both list a chamber temperature of 45–60 °C. Members of a Voron community who print ASA regularly report aiming for 45 to 60 °C at the part, after a 20 to 40 minute heat soak. They add that a 10 °C swing in chamber temperature can separate flat corners from a failed print.

A passive enclosure can get you part of the way. Guides for sealed printers suggest setting the bed to 100 °C and letting the enclosure soak for 10 to 15 minutes before a large print. Starting with a cold chamber means the first layers are laid down in cool air, and the chamber only warms up after the damage is done. If you're choosing between a tent and a rigid enclosure, I compared them in [the ABS and ASA enclosure guide](/posts/best-3d-printer-enclosure-abs-asa/).

Hotter isn't free. One older ASA guide recommends 40–60 °C chamber temperatures when the extruder isn't water cooled, to avoid heat creep. If you get clogs after the chamber passes about 60 °C, back it off before you change anything else.

## What bed temperature should you use?

The manufacturers disagree, so use the data sheets as a starting range and tune from there.

| Filament | TDS bed temp | Chamber / enclosure | Part fan | HDT at 0.45 MPa |
|---|---|---|---|---|
| [Bambu ASA](https://www.amazon.com/s?k=Bambu+Lab+ASA+filament&tag=mizubikes-web-20) | 80–100 °C, with glue | 45–60 °C | 0–80% | 100 °C |
| [Polymaker PolyLite ASA](https://www.amazon.com/s?k=Polymaker+PolyLite+ASA+filament&tag=mizubikes-web-20) | 75–95 °C | Enclosure advised | Off | 103 °C |
| [Prusament ASA](https://www.amazon.com/s?k=Prusament+ASA+filament&tag=mizubikes-web-20) | 110 ± 5 °C | Skirt or enclosure recommended | 30% (0–50%) | 93 °C |
| Bambu ABS | 80–100 °C | 45–60 °C | 0–80% | 87 °C |

The bed ranges barely overlap: Polymaker tops out at 95 °C and Prusament starts at 105 °C. That mostly reflects the plate and test conditions each vendor assumed. Polymaker's range assumes a PC or textured PEI plate. If you're fighting corner lift, run the top of your filament's range. Community guidance for ABS and ASA generally lands at 95–110 °C for ABS and 100–110 °C for ASA. Don't drop the bed after the first layer, which is a habit carried over from PLA profiles.

The plate surface matters as much as the number. A greasy or worn plate will release at any temperature, so see [how bad bed adhesion ruins prints](/posts/bed-adhesion-failure-glue-cleaning-skin-oils/) and [textured vs smooth PEI](/posts/textured-pei-vs-smooth-pei-vs-cool-plate/). A thin layer of glue stick on clean PEI is the usual recommendation.

## Part cooling fan: how low should it go?

This is where the sources disagree. Polymaker's ASA sheet says off. Prusament lists 30%, within a 0–50% range. Bambu's sheets allow up to 80%, though Bambu's stock profiles are far lower. One breakdown of those profiles shows ABS at 10–60% and ASA at 25–35%, with no cooling for the first 3 layers.

My rule, based on the sources, is fan at 0% for solid geometry. Allow roughly 10–25% for overhangs and bridges only. One guide runs 0–25% and keeps it off for the first layers, with a little more for bridges. Heavy cooling trades warping for a different failure. The same guide lists cracks between layers on tall parts as the result of upper layers cooling too fast.

That matters because layer adhesion is already the weak axis. Polymaker's ASA sheet shows tensile strength of 43.8 MPa in X-Y but 32 MPa in Z, and elongation at break of 6.7% versus 1.65%. A chilled, poorly fused layer line only makes that worse. For orientation and wall-count choices, see [walls vs infill vs orientation](/posts/3d-print-strength-walls-infill-orientation/).

## How do you fix ABS and ASA warping on an open printer?

You can improve your odds, but there's a size limit. One guide says small parts under about 80 mm can work on an open machine with the bed at 110 °C, no part fan, and a draft-free room of 22 °C or more. The same source says that for larger ABS parts contraction force overwhelms any consumer printer's bed adhesion. I'd treat that as a practical rule, not a measured one.

If you must print open-frame, stack the measures:

- Print a draft shield, which is a thin wall around the whole part that traps a pocket of warm air.
- Use a wide brim. One guide suggests 10–15 mm, or a raft, for ABS and ASA without an enclosure.
- Block room drafts and air conditioning. Cold air on a half-finished part is a common cause of mid-print warping.

If you print a lot of ABS or ASA, an enclosure is cheaper than the filament you'll waste without one.

## Brim, corners, and part geometry

A brim only works if it fuses to the part. A Bambu forum user recommends setting the brim-to-object gap to 0.0 mm and widening the brim to 8–10 mm. The same thread prefers a fused brim to a raft. Brim ears are a lighter option for boxy parts. OrcaSlicer has a mouse ear brim type, and Bambu Studio lets you paint ears onto chosen corners.

Geometry does the rest:

- **Round the base corners.** A chamfer or fillet gives the shrinkage force less leverage than a sharp 90° corner.
- **Keep the largest flat face on the bed**, and keep it away from the enclosure walls.
- **Avoid huge flat footprints** where possible. Split a long part and join the halves with fasteners; see [heat set inserts vs printed threads](/posts/heat-set-inserts-vs-printed-threads-vs-captive-nuts/) for joining options.
- **Consider seam placement.** One Bambu forum poster reported less warping with random seams than with aligned seams started in a corner. That is anecdotal, so test it on your own part.

## Dry filament and check the first layer

Moisture won't cause warping directly, but it ruins the layer bonding you're relying on. Bambu's ABS sheet lists drying at 80 °C for 8 hours and a saturated water absorption of 0.65%. Polymaker's ASA sheet gives 70 °C for 7 hours. For other materials see the [filament drying temperature chart](/posts/filament-drying-temperature-chart-by-material/).

Then print the first layer hot and slow. One setup guide suggests a 20 mm/s first layer. A first layer that is too thin or cold is a more common cause of corner lift than a wrong bed number.

## When warping isn't the real problem

Warping is a symptom of printing a dimensionally unstable material in the wrong conditions. Choose a different material in these cases:

- The part is large, flat, and thin, and you don't have an enclosure.
- You need ABS-level heat resistance but your printer can't hold the chamber warm.
- The part sees sustained load near its HDT. TDS HDT figures are short-term test values, not continuous-use ratings. One reported oven test had ASA start sagging around 110 °C and fail around 120 °C with a weight on it, but creep begins well below that.

For outdoor parts that aren't hot, PETG is far less fussy; see [PCTG vs ASA vs PETG](/posts/pctg-vs-asa-vs-petg/) and [what ASA is](/posts/what-is-asa-filament/).

## A starting profile

For a closed printer, start here and adjust one variable at a time:

1. Dry the filament to the TDS spec.
2. Heat the bed to 100–110 °C (within your filament's range) and soak the chamber for at least 15 minutes. Allow up to 30–40 minutes if the chamber is passive.
3. Nozzle at the middle-to-upper end of the TDS range; one guide lists ABS 235–255 °C and ASA 240–260 °C.
4. Fan off for the first 3 layers, then 0% for solid features and low for overhangs.
5. 8–10 mm brim with zero gap, plus corner fillets in the model.
6. Don't open the door mid-print.

ABS and ASA also release fumes. They emit styrene and ultrafine particles while printing, so ventilate the room, not the part.

## Sources

- [Bambu Lab ABS technical data sheet (V3.0)](https://store.bblcdn.com/s7/default/23b4cf2b83d5470bb96d19970b5f3ae8/Bambu_ABS_Technical_Data_Sheet_V3.pdf)
- [Bambu Lab ASA technical data sheet (V3.0)](https://wiki.bambulab.com/filament-acc/abs-asa-pc/6eaf4c432d1d4014a1975e55a55ed00b.pdf)
- [Polymaker PolyLite ASA technical data sheet (V6.0)](https://cdn.shopify.com/s/files/1/0548/7299/7945/files/PolyLite_ASA_TDS_EN_V5.4.pdf)
- [Prusament ASA product page](https://prusament.com/materials/prusament-asa/)
- [TeamFDM: ASA warping, why it happens and what fixes it](https://www.teamfdm.com/blogs/entry/22-asa-warping/)
- [PrintPal: ABS vs ASA settings, enclosure and warping](https://printpal.io/wiki/abs-asa-complete-guide)
