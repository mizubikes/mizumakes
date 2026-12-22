---
title: "DIY Reaction Pod, Part 1: 3D Printing a BlazePod-Style Trainer"
date: 2026-12-21
lastmod: 2026-12-22
description: "I built a DIY reaction pod: a black and translucent PLA case, a 16-LED ring and an accelerometer that senses hits. Slap it on a wall or bolt it to a soccer rebound board."
slug: diy-reaction-pod-part-1
categories: ["Projects"]
tags: ["electronics", "reaction tester", "translucent PLA", "ESP32"]
cover:
  image: /posts/diy-reaction-pod-part-1/reaction-tester-lit.webp
  alt: "My 3D-printed reaction pod: a black PLA case with a translucent PLA light ring, lit orange and green"
  caption: "Photo: MizuMakes"
  relative: false
draft: false
---

*MizuMakes may earn a commission from links in this post.*

> **DIY Reaction Pod series**
> 1. **3D printing the pod** (this post)
> 2. Programming: firmware, games and the iPhone app *(coming soon)*
> 3. [Wiring: the XIAO, accelerometer, LED ring and battery](/posts/diy-reaction-pod-part-3-wiring/)

This is a reaction pod I'm building: a DIY take on BlazePod-style trainers. When the ring lights up, you hit the pod. An accelerometer inside senses the hit, and the time shows up in the app on my phone.

The same pod is meant to work two ways. On a wall, it's a reaction pod you slap when it lights up. Bolted to a solid soccer rebound board, it becomes a target for kick drills. The first batch is four pods.

<video src="reaction-tester.mp4" controls muted playsinline preload="metadata" width="360" style="max-width:100%;height:auto"></video>

*Pod 1 on my desk, lighting up and reacting to hits.*

## How it works

1. The 16-LED ring under the lid lights up.
2. You hit the pod.
3. An ADXL345 accelerometer inside senses the impact.
4. The pod measures your reaction time and sends it to an iPhone app over Bluetooth.

The pod also runs games on its own, picked with its button and shown by the ring's color:

| Game | Ring color | What you do |
|---|---|---|
| Free play | Green | Hit it whenever, it flashes on every hit |
| Reaction | Blue | 10 rounds: hit it as soon as it lights |
| Speed | Yellow | As many hits as you can in 30 seconds |
| Power | Red | 5 kicks, measuring how hard each one hits |
| Go/no-go | Purple | 15 rounds: hit on "go", hold back on "no-go" |

## Designed with Claude

I didn't model this one in CAD by hand. Claude wrote the case as a Python script that generates the parts, so changing a dimension means editing a number and regenerating the files. I printed and built it, and the first print needed a fix from me.

The lid is black PLA with a translucent ring set into it, printed as one two-color part. On the first version, the translucent ring and the black lid didn't melt together where the two materials met, so the ring could push straight through. I added a 1 mm lip along both sides of the ring, the inner edge and the outer edge, so the black lid holds it in place instead of depending on the two plastics fusing. The next version of the case also adds eight thin ribs under the ring, set between the LEDs, to support it from underneath. They cost about 6% of the light.

That's the lesson I'd pass on for any two-material print: don't count on the bond between materials to hold a part in place. Design something that locks it in.

## Printing it in black and translucent PLA

![The four spools on the back of my Creator 5 Pro: translucent PLA top left, black PLA top right, white PLA bottom left, support material bottom right](creator-5-pro-filament-loaded.webp)

The lid prints face-down on my [Flashforge Creator 5 Pro](/posts/why-i-chose-flashforge-creator-5-pro/), with the black and translucent PLA that are loaded on it right now: [eSUN black PLA](https://www.amazon.com/s?k=eSUN+PLA+black&tag=mizubikes-web-20) for the case and [Panchroma Translucent Natural PLA](https://www.amazon.com/s?k=Panchroma+PLA+Translucent+Natural&tag=mizubikes-web-20) for the 1.2 mm light ring. Each material has its own toolhead, so a two-color part like this doesn't need any filament swapping. Black blocks the light everywhere except the ring.

<video src="printing-timelapse.mp4" poster="printing-timelapse-poster.webp" autoplay loop muted playsinline preload="metadata" width="720" style="max-width:100%;height:auto"></video>

*From the Creator 5 Pro's camera: a plate of pod parts printing, with the flat base plates in front and the front shells growing behind them.*

One plate holds every part for two pods: both two-color front shells, plus the mid-plates and base plates, using two toolheads with 0.4 mm nozzles. The printer's estimate for the whole plate was 483 minutes, just over 8 hours, and 113.5 g of PLA. Since each color has its own toolhead, the two-color shells don't add filament swaps or a big purge to that.

![The Creator 5 Pro's print screen for a plate of two reaction pods: 483 minutes and 113.5 g of PLA, two toolheads with 0.4 mm nozzles](two-pod-plate-print-estimate.webp)
*The print screen for the two-pod plate, from Flashforge's app.*

The case is 80 × 60 × 30 mm with 3 mm walls, in four parts:

- **Front shell:** black PLA, with the translucent ring printed into it
- **Mid-plate:** holds the LED ring about 8 mm below the diffuser
- **Base plate:** cradles the battery and the microcontroller, with standoffs for the accelerometer board
- **Screws:** self-tapping screws straight into the plastic, with no heat-set inserts

## What's inside

The full wiring, with a diagram, is in [Part 3](/posts/diy-reaction-pod-part-3-wiring/). Here's the short version:

| Part | Job |
|---|---|
| [Seeed XIAO ESP32-C6](https://www.amazon.com/s?k=Seeed+XIAO+ESP32C6&tag=mizubikes-web-20) | The brain: runs the games, Bluetooth, and the LiPo charger |
| [GY-291 (ADXL345) accelerometer](https://www.amazon.com/s?k=GY-291+ADXL345&tag=mizubikes-web-20), on SPI | Senses hits, sampling 1,600 times a second |
| [16 × WS2812B LED ring](https://www.amazon.com/s?k=WS2812B+16+LED+ring+45mm&tag=mizubikes-web-20), 45 mm across | The light |
| [3.7 V 1100 mAh LiPo (EEMB LP603449)](https://www.amazon.com/s?k=EEMB+LP603449&tag=mizubikes-web-20) | Power, charged over the XIAO's USB-C port |
| 0.5 A slide switch | On/off, and a hard cutoff for storage |

On the bench, hits peaked anywhere from 1 g to 24 g. The pod sets its own trigger level above the background noise. A three-hit calibration sets it from the weakest of the three, so soft hits still count. How that works in code is in Part 2.

## What I learned

- **Solder the sensor wires.** My first pod's accelerometer kept dropping out on some resets. The cause was a loose header joint, not the chip. Wires soldered straight to the pads, one per pin, fixed it.
- **Mount it rigidly.** Foam tape or Velcro soaks up the hit before the accelerometer sees it. The pod needs to be bolted to the board, and the sensor board screwed flat to the base.
- **Lock multi-material parts mechanically.** See the lip fix above.

## What's next

Pods 2 to 4 are waiting on parts. After that, the pods will link to each other wirelessly so the app can run multi-pod games: random targets, sequences, and two-player colors. I'm also designing a floating front face with a microswitch for wall mode.

Part 2 covers the programming: the hit detection, the games and the iPhone app. [Part 3](/posts/diy-reaction-pod-part-3-wiring/) covers the wiring. More of what's on my bench is in [my 3D printing setup](/posts/my-3d-printing-setup/).
