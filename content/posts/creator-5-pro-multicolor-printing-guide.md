---
title: "How to Print Multiple Colors on the Flashforge Creator 5 Pro"
date: 2026-11-08
lastmod: 2026-12-22
description: "Step-by-step multi-color printing on the Flashforge Creator 5 Pro: calibration, loading filament, assigning colors in Flash Studio, the prime tower, and toolhead mapping."
slug: creator-5-pro-multicolor-printing-guide
categories: ["How-To"]
tags: ["Flashforge", "Creator 5 Pro", "multi-color", "multi-material", "toolchanger"]
cover:
  image: "/images/creator-5-pro-color-painting.webp"
  alt: "Painting a model in four colors in Flash Studio for the Flashforge Creator 5 Pro"
  caption: ""
  relative: false
draft: false
---

*MizuMakes may earn a commission from links in this post.*

**Short answer:** to print multiple colors on the Flashforge Creator 5 Pro, load each color into its own toolhead, then set that toolhead's material and color on the printer's screen. In Flash Studio, assign colors to the model and slice with the prime tower on. When you send the job, map each slicer color to the matching toolhead. The printer swaps whole toolheads instead of unloading and reloading filament, so there's no long purge between colors.

I came to the Creator 5 Pro from a [Bambu P1S with an AMS](/posts/bambu-p1s-review-1000-hours/), and the multi-color workflow is different enough that it's worth walking through. This is the setup I'm using, and the example throughout is a four-color flexi unicorn I painted in Flash Studio. The full build is in my [flexi unicorn project post](/posts/flexi-unicorn-multicolor-creator-5-pro/). If you're still deciding on the printer, I covered [why I chose the Creator 5 Pro over the Bambu H2D](/posts/why-i-chose-flashforge-creator-5-pro/).

**My take:** I think the Creator 5 Pro is an incredible deal: four toolheads with a heated chamber, and I got mine on sale for $749 over Black Friday. The tool changes are faster than I expected, so swapping heads doesn't drag out a multicolor print. It gets my multicolor jobs, like the parts for my soccer rebound project and colorful toys for my kids. Large prints that need one material, or two at most, still go on my P1S.

## How multi-color works on a toolchanger (and why it wastes less)

An AMS-style system feeds every color through one nozzle. On each color change it pulls the old filament out, pushes the new one in, and purges until the color runs clean. Tester Anton Månsson puts that at roughly 60–90 seconds per swap.

The Creator 5 Pro has four independent toolheads, each with its own filament already loaded. A color change parks one toolhead and picks up another. Parked heads idle at about 100–120 °C and preheat before they're picked up, and a drip protector on each dock keeps them from oozing while they wait. Månsson measured about 22 seconds per color change, prime tower included.

The waste difference is the headline. On his four-color test model, the Creator 5 Pro used 100.6 g of filament on the prime tower in total. Bambu Studio estimated 656.6 g for the same model on an AMS printer, 581 g of it purge. Flashforge's "zero purge waste" marketing goes too far, though. Notebookcheck measured [36 g of waste on a 16 g four-color Benchy](https://www.notebookcheck.net/Four-print-heads-less-waste-Creator-5-Pro-tested.1364964.0.html) at factory settings, because every print still primes each tool. Expect low waste, not none.

If you're still deciding between this approach and Bambu's dual-nozzle-plus-AMS setup, I compared the two head to head in [Flashforge Creator 5 Pro vs Bambu X2D](/posts/creator-5-pro-vs-bambu-x2d/).

## Step 1: Run the toolhead offset calibration first

Four toolheads only line up if the printer knows exactly where each nozzle sits relative to the others. The Creator 5 Pro measures this automatically. It prints alignment patterns, measures the XY offset of each head, and checks Z with a short test line from each. Reviewers put the toolhead routine at about 15–20 minutes, longer if you run full calibration with bed leveling and vibration compensation.

Run it:

- when the printer is new
- after every firmware update
- after moving the printer
- after a crash or failed print that may have knocked a toolhead

Månsson skipped it after a firmware update and saw fine text get noticeably worse. Misaligned heads show up first as color boundaries that don't meet cleanly, so if your seams look offset, recalibrate before you change any slicer settings.

## Step 2: Load filament and set material and color on the printer

The Creator 5 Pro has no RFID, so the printer doesn't know what you loaded until you tell it. Load each spool into its toolhead, then set the **material type** and an approximate **color** for that toolhead on the touchscreen.

This is my one real gripe with the Creator 5 Pro. Swapping filament doesn't take long, but it isn't very automated: the toolhead has to heat up first, and sometimes I have to give the filament a little push to make sure it feeds in properly. I wish that part were quicker and more hands-off.

Get the material type right. If the material in your sliced file doesn't match what's set on the printer, the print won't start. Månsson hit this with PP, which had no preset on the machine, and had to pick the closest material instead. The color on the screen only helps you map toolheads later, but the material type is enforced.

Dry your filament before a long multi-color job. A wet spool strings more, and strings from a parked or freshly picked-up toolhead end up as wisps of the wrong color on your part. The Creator 5 Pro's spools hang outside with no drying system, so pre-dry anything that's been open a while. My [filament drying guide](/posts/how-to-dry-filament-dryer-box-vs-dehydrator-vs-heated-bed/) covers temperatures and times.

## Step 3: Set up Flash Studio

Flashforge's slicer for the Creator 5 series is **Flash Studio**, a Flashforge fork of OrcaSlicer. Standard OrcaSlicer and Orca-Flashforge also work with the right printer profile. If you've used Bambu Studio or OrcaSlicer, the layout will feel familiar.

![Flash Studio's Printer and Filament panels with four numbered filament slots](/images/flash-studio-filament-panel.webp)
*The Printer and Filament panels in Flash Studio's Prepare tab. Each numbered slot is one toolhead.*

1. In the **Printer** panel, select the **Flashforge Creator 5** printer profile and your nozzle (0.4 mm hardened steel by default).
2. In the **Filament** panel, set one filament per color you plan to use, up to four slots. Click the pencil icon next to a slot to edit its settings.
3. Set each filament's type and color to match what's loaded on the printer. The colors in the slicer are only for your preview, but the types have to match the printer.

## Step 4: Assign colors to the model

There are three ways to color a model, the same as in other Orca-based slicers:

- **Separate objects or parts.** If the model comes as separate pieces, like a multi-part 3MF or several STLs, select each part and set its filament. This gives the cleanest color boundaries because they follow real geometry.
- **Split a single model.** Some single-body models can be split into parts, which you then color individually. Not every model splits cleanly.
- **Paint it.** Use the color painting tool to brush colors onto surfaces, or fill whole faces at once. This is how you add a logo or accent color to a model designed in one color, and it's how I colored the unicorn.

### How painting works in Flash Studio

![Painting a multi-color model in Flash Studio, with the Filaments, Tool type, Brush size, and Section view controls](/images/creator-5-pro-color-painting.webp)
*Flash Studio's color painting panel. Each numbered swatch is one filament, which maps to one toolhead.*

1. **Set a base filament.** Assign the main color to the whole object first. Here that's the white body. Everything you don't paint prints in this color.
2. **Open the paint tool.** Select the model and click the color painting button in the top toolbar. A panel opens with your **Filaments** across the top, numbered 1 to 4.
3. **Pick a filament, then paint.** Click a numbered swatch and brush over the area you want in that color. In the screenshot, filament 2 (pink) is the mane, 4 (red) is the horn, and 1 (purple) is the hooves, tail, and eyes.
4. **Choose the right tool type.** The circle brush is for general painting. The other tool types fill whole faces or areas at once, which is faster and cleaner on a separate feature like a horn or a hoof, because the color stops at the edge of the geometry.
5. **Adjust as you go.** **Brush size** sets the brush width. The **Vertical** and **Horizontal** checkboxes limit painting to surfaces facing that way. **Section view** cuts away part of the model so you can reach hidden areas, like the gaps between the unicorn's body segments.
6. **Fix mistakes.** Paint over an area with the base filament to undo it, or use **Erase all** to start over. **Remap filaments** swaps which filament a painted color uses, without repainting. Click **Done** when you're finished.

A small tip from painting this one: zoom in close at feature edges. The color boundary follows the triangles of the mesh, so a sloppy brush stroke near an edge shows up as a jagged line on the print.

A note on MakerWorld files: multi-color 3MF projects made for Bambu printers often need remapping on the Creator 5 Pro. You'll usually need to reselect the printer, the plate, and each filament profile before it slices correctly.

## Step 5: Keep the prime tower on

Each time a toolhead is picked up, it primes a small amount on the prime tower before printing on your part. That gets the pressure in the nozzle back to normal and wipes off any ooze from parking. It's also where most of the Creator 5 Pro's waste goes, but it's far less than an AMS purge.

Leave it on, especially for your first prints. Turning it off saves a few grams but invites blobs and strings at every color boundary. Two things to know:

- **The tower grows with the number of changes, not the number of colors.** A model that alternates colors every layer makes a tall, busy tower. If you can, design accent colors so they sit in a band of layers instead of scattered through the whole height.
- **Priming into infill is an option** in some setups, but the prime tower is the default. Stick with the tower until your results are consistent.

## Step 6: Send the job and map toolheads

![Two painted unicorns sliced and ready to print on the Creator 5 Pro build plate](/images/creator-5-pro-unicorn-sliced.webp)
*Two unicorns on one plate in the slicer. Check the preview before you send it, because painting mistakes are easy to spot here.*

Slice, then send the job to the printer. In the send step, match each color in your sliced file to the toolhead that has that filament loaded. If a color won't map, check the material type on the printer for that toolhead. A type mismatch blocks the job.

For a sense of scale, a plate of parts for two of my [reaction pods](/posts/diy-reaction-pod-part-1/), two-color front shells in black and translucent PLA plus four flat plates, was estimated at 483 minutes and 113.5 g of filament on my Creator 5 Pro.

Before you hit print on a long job, run something small. A four-color Benchy takes about 45 minutes on the Creator 5, according to 3DWithUs, and it'll show you right away whether your offsets and mapping are correct.

## Step 7: Deal with the startup purge

At the start of each print, the Creator 5 Pro purges each toolhead it's about to use. That purge drops under the bed, and there's no chute or bin to catch it, so it piles up inside the machine. Reviewers called it out as a real annoyance. The community fix is a printed purge bin that sits under the purge location. Print one early, and clear it out every few jobs.

## Beyond color: using the four toolheads for functional parts

Color is the obvious use, but four independent toolheads are more useful for function than for looks. Because each material has its own nozzle, you can combine materials that would be a headache through a single-nozzle AMS:

- **Support interfaces.** Print PLA parts with a PETG support interface, or PETG parts with a PLA interface. The two don't bond well, so supports peel off cleanly and leave a smooth underside.
- **Soluble supports.** PVA or BVOH supports for internal geometry you can't reach with pliers.
- **Soft and rigid together.** TPU pads, grips, or gaskets on a rigid body. Each material has its own toolhead, so TPU never has to travel through a shared path.
- **Non-bonding pairs.** For materials that won't stick to each other, use the slicer's interlocking beam option to mechanically lock the two together at the interface.

Plan the load path when you mix materials. The joint between two different plastics is the weak plane, so put it in shear or compression rather than peel. That's the same rule as layer lines: the boundary is where parts fail. My [PLA vs PETG](/posts/pla-vs-petg/) and [outdoor filament](/posts/pla-vs-petg-vs-asa-outdoor-prints/) guides cover how each material behaves.

One limit: you can't mix nozzle sizes in a single print. The slicer has no way to assign a different nozzle diameter to each toolhead, so all four print with the same nozzle size in a given job. If that matters to you, the [Bambu Lab H3C](/posts/bambu-lab-h3c-toolchanger-specs-price/) plans mixed-diameter toolpaths, at about three times the price.

## Troubleshooting multi-color prints

| Problem | Likely cause | Fix |
|---|---|---|
| Print won't start | Material type in the file doesn't match the printer | Set the toolhead's material on the screen to match the slicer |
| Color boundaries don't line up | Toolhead offsets out of date | Rerun toolhead calibration, especially after firmware updates |
| Wisps of one color on another | Wet filament or ooze from a parked head | Dry the spool; keep the prime tower on |
| MakerWorld 3MF won't slice right | Built for a Bambu printer | Reselect printer, plate, and filament profiles |
| Repeated clogs | Old, brittle filament | Swap in a fresh spool before you take the hotend apart |
| Mess under the bed | Startup purge has nowhere to go | Print a purge bin and empty it regularly |
| More waste than expected | Many color changes per layer | Group accent colors into fewer layers; check tower settings |

**My Creator 5 Pro kept clogging, and it wasn't the printer.** It was an old spool of PLA that had been sitting in my garage for a long time and had gone brittle. I replaced it with a fresh spool and the clogs stopped. If you're getting clogs, check the filament before you take the hotend apart.

If you're still shopping, here's the [Flashforge Creator 5 Pro](https://flashforge.sjv.io/c/7560185/3092803/38200?partnerpropertyid=9289592&u=https%3A%2F%2Fwww.flashforge.com%2Fproducts%2Fflashforge-creator-5-pro), and here's [why I chose it over the Bambu H2D](/posts/why-i-chose-flashforge-creator-5-pro/).

## Sources

- [Anton Månsson: Creator 5 and 5 Pro tested](https://www.antonmansson.com/3d-printing-blog/flashforge-creator-5-breakdown)
- [3DWithUs: Creator 5 hands-on, multi-color test prints](https://3dwithus.com/flashforge-creator-5-hands-on-review-4-toolhead-3d-printer)
- [Notebookcheck: Creator 5 Pro tested](https://www.notebookcheck.net/Four-print-heads-less-waste-Creator-5-Pro-tested.1364964.0.html)
- [Flashforge: Creator 5 Pro (official)](https://flashforge.sjv.io/c/7560185/3092803/38200?partnerpropertyid=9289592&u=https%3A%2F%2Fwww.flashforge.com%2Fproducts%2Fflashforge-creator-5-pro)
- [Flashforge: Orca-Flashforge multi-color workflow](https://www.flashforge.com/a/docs/ad5x/print-via-orca-flashforge)
