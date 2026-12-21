---
title: "3D-Printed Reaction Tester: Black and Translucent PLA"
date: 2026-12-21
description: "A tap-to-react reaction tester I printed in black and translucent PLA: the ring lights up, you hit the box, an accelerometer catches the tap and an app shows your time."
slug: 3d-printed-reaction-tester
categories: ["Projects"]
tags: ["electronics", "reaction tester", "translucent PLA"]
cover:
  image: reaction-tester-lit.webp
  alt: "My 3D-printed reaction tester: a black PLA box with a translucent PLA light ring, lit orange and green"
  caption: "Photo: MizuMakes"
draft: true
---

This is a reaction tester I printed in two materials: a black PLA box with a translucent PLA ring in the lid. When the ring lights up, you hit the box. An accelerometer inside picks up the hit, and an app shows your reaction time.

<video src="reaction-tester.mp4" controls muted playsinline preload="metadata" width="360"></video>

*The tester on my desk: the ring changes color, and a hit on the box ends the round.*

## How it works

1. The LED ring under the lid lights up.
2. You hit the box as fast as you can.
3. An accelerometer inside the box senses the hit.
4. The app shows how long you took.

<!-- TODO (Jared): what does orange vs green mean? How long is the random wait? Which app, on phone or computer, and how does it connect (Bluetooth, USB)? -->

## Designed with Claude

I didn't model this one from scratch. The design was done with Claude, and I printed and built it. It needed one fix from me, though.

On the first version, the translucent ring and the black lid didn't melt together where the two materials met. With no bond holding it, the ring could push straight through the lid. So I added a lip on both sides of the ring. Now it's held mechanically from above and below instead of relying on the two plastics fusing.

That's worth remembering for any two-material print: don't count on the bond between materials to hold a part in place, and design something that locks it in.

<!-- TODO (Jared): what did you ask Claude for? Link the model files if you share them. -->

## Printing it in black and translucent PLA

![The four spools on the back of my Creator 5 Pro: translucent PLA top left, black PLA top right, white PLA bottom left, support material bottom right](creator-5-pro-filament-loaded.webp)

The box and the light ring came from the black and translucent PLA that are loaded on my printer right now: eSUN black PLA and Panchroma Translucent Natural PLA. Black blocks the light everywhere except the ring, so the LEDs only show where they're supposed to.

<!-- TODO (Jared): which printer, one print or separate parts, layer height, walls, ring thickness, and anything you changed to get the glow even. -->

## The electronics

<!-- TODO (Jared): microcontroller, accelerometer model, LED ring (how many LEDs), power (USB or battery), how the accelerometer is mounted. -->

## What I'd change next time

<!-- TODO (Jared): one or two things. -->

More of what's on my bench is in [my 3D printing setup](/posts/my-3d-printing-setup/).
