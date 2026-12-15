---
title: "Bambu Lab H2C Release Date, Price and Specs Confirmed"
date: 2026-12-15
description: "Bambu Lab H2C release date, price history and specs: what's confirmed (Vortek hotends, 350 °C, 65 °C chamber) and what to check before buying."
slug: bambu-lab-h2c-release-date-price-specs
categories: ["Printers"]
tags: ["bambu lab", "h2c", "vortek", "multi-material"]
cover:
  image: "/images/Parts-printed-in-printer.png"
  alt: "Enclosed desktop 3D printer printing a part"
  caption: ""
  relative: false
draft: false
---

*MizuMakes may earn a commission from links in this post.*

The Bambu Lab H2C release date is no longer a rumor: it launched in November 2025 and has been shipping for about a year. Launch price in the US was $2,399, and the street price has since slid to roughly $2,000. This post sorts out what is confirmed on the H2C, where sources disagree, and what the specs mean for functional parts.

If you landed here from an older "is it coming?" article, the answer is yes, and it's settled. The open questions now are about price timing and whether a Vortek hotend changer fits how you print. For the rest of the 2026 lineup, see [Bambu Lab's new printers for 2026 and their release dates](/posts/bambu-lab-new-printers-2026/).

## What is the Bambu Lab H2C release date?

Tom's Hardware lists the release date as November 18, 2025. One roundup says that date applied to the EU, UK, Canada, Australia and China, and that US sales began on December 2, 2025. A price tracker also puts US sales opening in December 2025. One tracker lists November 13, 2025 instead, so treat the exact day as slightly fuzzy. What is not fuzzy is that it has been on sale for a year.

## How much does the H2C cost now?

The H2C has had a messy price history, and Bambu has moved its own reference price. At launch it was $2,399, which was $400 more than the comparable H2D. There is no single-color version, so the AMS Combo is the entry point.

On September 22, 2026, the store's reference price moved from $2,399 to $2,199. After that, sales were measured against the new number.

| Period | H2C Combo (US) |
| --- | --- |
| Launch (late 2025) | $2,399 |
| Regular price after Sept. 22, 2026 | $2,199 |
| Fall Sale, Sept. 16-22 | $2,099 |
| Black Friday, Oct. 27 to Dec. 1 | $1,899 |
| Christmas sale (from Dec. 1) | $1,999 |

So the Christmas price is $100 above the Black Friday low, and that sale is listed as running until January 5, 2027. Sale prices change, so confirm on the store page before you order. Laser editions cost more. At launch the 10W laser version was $2,949. During Black Friday the 10W was $2,249 and the 40W was $2,699. I'd skip the laser if you only care about functional parts. For a full price rundown across the lineup, see [Bambu Lab's extended Black Friday prices](/posts/bambu-lab-extended-black-friday-prices-december-2026/).

If you want to compare retailers, here is an [H2C search on Amazon](https://www.amazon.com/s?k=Bambu+Lab+H2C&tag=mizubikes-web-20).

## What are the confirmed H2C specs?

The H2C is built on the H2D platform and adds a hotend-swapping rack. A fixed left hotend plus six swappable induction hotends gives one job seven dedicated melt zones. The shared platform numbers, all from Bambu's own spec page or reviews that cite it:

- **Speed:** 1,000 mm/s toolhead speed and 20,000 mm/s² acceleration.
- **Temperatures:** 350 °C nozzles, a 65 °C actively heated chamber and a 120 °C bed.
- **Flow:** 40 mm³/s maximum hotend flow, measured with Bambu ABS at 280 °C on a single-wall test model.
- **Bed:** a flexible steel plate with a textured PEI plate included.
- **Size and weight:** 492 x 514 x 626 mm and 32.5 kg.

Build volume is where sources disagree. Bambu's mode table gives 325 mm of X on the left hotend, 305 mm on the right, and 300 mm with both nozzles. The store headline figure of 330 x 320 x 325 mm is the combined envelope. That is 20 mm narrower than the H2D's 350 mm combined width. If a part is near 300 mm wide, check which nozzle mode your slicer will use.

## Does Vortek replace a real tool changer?

Not quite. Reviewers describe it as swapping only the hotend rather than the whole toolhead, unlike a Snapmaker U1 or Prusa XL. That means two nozzles are active at once, not seven. For context on a true toolchanger from Bambu, see [the H3C specs and price](/posts/bambu-lab-h3c-toolchanger-specs-price/).

The waste numbers are the main selling point. Bambu's own example, a 6+6-color dinosaur, purges 532 g on the H2C against 3,032 g on the H2D. That is a vendor figure from a chosen model, so real savings depend on your part. A functional part in one material gets no benefit from it.

The hotends heat to printing temperature in about 8 seconds on PLA. Bambu also publishes flow limits per hotend:

| Vortek hotend | Max volumetric speed |
| --- | --- |
| 0.2 mm stainless | 2 mm³/s |
| 0.4 mm hardened, standard | 25 mm³/s |
| 0.6 and 0.8 mm hardened, standard | 30 mm³/s |
| 0.4, 0.6 and 0.8 mm hardened, high flow | 40 mm³/s |

Those numbers were measured on PLA Basic, per the product page. The 40 mm³/s headline spec is for ABS in the single-wall test, so don't assume your engineering filament will hit it at full wall count.

## What are the known limits before you buy?

**No mixed nozzle sizes.** One reseller says mixing nozzle diameters in a single job is not supported by firmware, though Bambu has hinted it may come. A Teaching Tech first-impressions video also flags this limit, along with slower startup, software bugs and a reduced bed size. Those notes come from launch-era testing, so check the current firmware notes.

**Left nozzle sets the size.** One forum user notes the right side takes the diameter of whatever is installed. A 0.6 mm left nozzle with one 0.6 in the rack makes it behave like an H2D. Plan the left nozzle first.

**Abrasive filament needs care.** Bambu's compatibility guidance says some carbon-fiber materials aren't recommended on certain high-flow hotends, even when the nozzle is wear resistant. Read Bambu's hotend and material table before buying PA-CF or similar. For background, see [which filaments need a hardened steel nozzle](/posts/hardened-steel-nozzle-abrasive-filaments/). Material choices for CF parts are in [PLA-CF vs PETG-CF vs PA-CF](/posts/pla-cf-vs-petg-cf-vs-pa-cf/).

**TPU and AMS feeding.** One comparison argues the H2C's dependence on the AMS limits it with TPU and abrasive materials compared with the H2D. I'd treat that as a caution and verify it against Bambu's wiki for your filament.

## Is the H2C worth it for functional parts?

For a single-material bracket, enclosure or fixture, the H2C is overbuilt. The parts of it that matter for engineering work, such as the 65 °C chamber, 350 °C nozzle and hardened hardware, also exist on cheaper machines. The extra money buys purge-free multi-material printing.

It makes sense if you print assemblies with a support interface material, multi-color labeled fixtures, or many nozzle sizes loaded on the rack. A 65 °C chamber is also useful for ABS and ASA, as covered in [fixing ABS and ASA warping](/posts/fix-abs-asa-warping/). If the chamber is your priority, compare against [the X2D vs H2D differences](/posts/bambu-lab-x2d-vs-h2d/) first.

It makes less sense if you mostly print single-material parts, need parts wider than about 300 mm in two-nozzle mode, or want a mature, simple setup.

One note on drying and feeding: with multiple AMS units feeding seven materials, humidity control matters more. See [AMS vs AMS 2 Pro vs AMS HT](/posts/bambu-lab-ams-vs-ams-2-pro-vs-ams-ht/).

## Sources

- [Tom's Hardware: Bambu Lab H2C review](https://www.tomshardware.com/3d-printing/bambu-lab-h2c-review)
- [Bambu Lab: H2C technical specifications](https://bambulab.com/en-eu/h2c/specs)
- [Bambu Lab US store: H2C induction hotend flow ratings](https://us.store.bambulab.com/products/h2c-induction-hotend-standard-high-flow)
- [CNC Kitchen: The H2C review](https://www.cnckitchen.com/blog/the-h2c-review-better-than-a-toolchanger)
- [BambuHub: Bambu price tracker](https://bambuhub.net/bambu-price-tracking)
- [3dp.sale: Bambu Lab Christmas sale 2026](https://www.3dp.sale/events/bambu-lab-christmas)
- [Bambu Hub: H2C and Vortek explained](https://bambuhub.net/articles/bambu-h2c-explained)
