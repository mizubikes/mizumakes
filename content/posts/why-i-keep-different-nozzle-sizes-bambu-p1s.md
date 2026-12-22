---
title: "Why I Keep 0.2 to 0.8 mm Nozzles for My Bambu P1S"
date: 2026-12-21
description: "I keep Bambu P1S hotends from 0.2 to 0.8 mm and pick one per project: 0.2 for fine detail, 0.8 for big or fast parts, 0.4 and 0.6 for everything else."
slug: why-i-keep-different-nozzle-sizes-bambu-p1s
categories: ["Accessories"]
tags: ["nozzles", "hotend", "Bambu Lab", "P1S", "print time"]
cover:
  image: /images/bambu-hotend-nozzle-holder-0-2-to-0-8.webp
  alt: "My Bambu P1S hotends in 0.2, 0.4 and 0.8 mm sitting in a stepped holder on the bench"
  caption: "Photo: MizuMakes"
  relative: false
draft: false
---

My [Bambu P1S](/posts/bambu-p1s-review-1000-hours/) doesn't keep one nozzle in all the time. I keep hotends from 0.2 mm up to 0.8 mm in a holder next to the printer, and I pick the size for each project. Fine detail gets the 0.2. Big parts, or fast work that doesn't need detail, get the 0.8. Everything else goes on the 0.4 or the 0.6.

Most people leave the 0.4 mm that came with the printer in forever. That's fine, but it means every print pays the same price in time, whether it's a tiny label or a plate-sized bracket. Nozzle size is one of the biggest levers on print time, and on a Bambu changing it is a whole-hotend swap.

## Which nozzle I use for what

| Nozzle | What I use it for | The trade-off |
|---|---|---|
| 0.2 mm | Small parts and fine details that need crisp edges | Slowest, so it only goes in when detail is the point |
| 0.4 mm | In-between parts that need a bit more detail than the 0.6 gives | The stock size most profiles are tuned for |
| 0.6 mm | My default for most functional parts | Layer lines show a little more |
| 0.8 mm | Large projects where strength matters more than looks, and faster work that doesn't need fine detail | Coarse surface, small features soften |

The 0.6 mm is the one that lives in the printer most of the time. It prints a lot of my models 30 to 40% faster than the 0.4, and for brackets, mounts and fixes around the house the slightly more visible layer lines don't matter. I covered how nozzle size and layer height drive print time in [how long it takes to 3D print](/posts/how-long-does-it-take-to-3d-print/).

The 0.2 mm is the opposite. It's slow, so I only put it in for small parts where sharp edges and small text actually matter.

The 0.8 mm is for the other end: big prints where getting the part done fast matters more than how the surface looks.

## Why not just change layer height?

Layer height and nozzle size work together. A common rule is to keep layer height below about 75% of the nozzle diameter, because thicker layers bond poorly. So a 0.4 mm nozzle tops out around 0.3 mm layers, while a 0.6 or 0.8 opens up much thicker layers and wider lines. That's where the time saving comes from. Staying on the 0.4 and just raising layer height only gets you part of the way.

The same works in reverse. A 0.2 mm nozzle lays down fine lines that a 0.4 can't, which is what makes small text and sharp corners come out clean.

## Swapping hotends on the P1S

On Bambu's P1 and X1 printers you swap the whole hotend, not just the nozzle tip. Bambu's hotend replacement guide says its hotends can be installed cold, which avoids the oozing and leaking you get when swapping a hot nozzle, and that you should power the printer off before working on the toolhead.

Two things to do after a swap:

- **Update the nozzle on the printer.** Bambu's guide says to sync the nozzle information on the device when you change to a different nozzle, and that nozzle changes have to be made on the printer itself.
- **Pick the matching nozzle in Bambu Studio.** The slicer has separate printer presets for each nozzle size. Slicing for a 0.4 while a 0.8 is installed gives you a bad print.

Bambu prints the nozzle size on each hotend's heatsink, and keeping them in a holder by the printer keeps them sorted and within reach.

## Hardened steel and abrasive filaments

Bambu's hotends come with either a stainless steel or a hardened steel nozzle. On Bambu's US store hotend listings, the 0.2 mm hotend is stainless and the 0.4, 0.6 and 0.8 mm are offered in hardened steel. Hardened steel is what you want for carbon-fiber and other abrasive filaments, which wear through softer nozzles. My [hardened steel nozzle guide](/posts/hardened-steel-nozzle-abrasive-filaments/) covers which filaments need one.

This is also the trade-off that pushed me toward my second printer. On the P1S, changing nozzle or material means swapping hardware. On my [Flashforge Creator 5 Pro](/posts/why-i-chose-flashforge-creator-5-pro/), each of the four toolheads keeps its own nozzle and material, so carbon-fiber nylon can stay on hardened steel without me swapping anything. The P1S is still my fast PLA and PETG machine, and that's where having the whole range of nozzles pays off.

## Bottom line

If you only print one kind of part, the stock 0.4 mm nozzle is fine. If your prints range from small detailed pieces to big functional parts, a 0.6 or 0.8 mm hotend is a cheap way to speed up the big ones, and a 0.2 covers the fine detail the stock nozzle can't.

More of my setup is in [my 3D printing setup](/posts/my-3d-printing-setup/).

## Sources

- [Bambu Lab Wiki: Replace the hotend (X1 and P1 series)](https://wiki.bambulab.com/en/x1/maintenance/replace-hotend)
- [Bambu Lab US store: hotend listings by nozzle size and material](https://us.store.bambulab.com/en/pages/promotions/Hotends-Bulk-Sale)
