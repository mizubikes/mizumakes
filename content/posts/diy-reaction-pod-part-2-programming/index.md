---
title: "DIY Reaction Pod, Part 2: Programming the Pod and a Prototype iPhone App"
date: 2026-12-21
description: "How the DIY reaction pod's firmware and prototype iPhone app were built with Claude Code: hit detection on an ADXL345, five games on the pod, and Bluetooth to a SwiftUI app."
slug: diy-reaction-pod-part-2-programming
categories: ["Projects"]
tags: ["electronics", "reaction tester", "ESP32", "Claude Code"]
cover:
  image: /posts/diy-reaction-pod-part-2-programming/reaction-pod-firmware-flow-cover.webp
  alt: "Diagram of the reaction pod's software: accelerometer, hit detection, game logic, LED ring, button and the iPhone app over Bluetooth"
  caption: "Diagram: MizuMakes"
  relative: false
  hiddenInSingle: true
draft: false
---

> **DIY Reaction Pod series**
> 1. [3D printing the pod](/posts/diy-reaction-pod-part-1/)
> 2. **Programming** (this post)
> 3. [Wiring](/posts/diy-reaction-pod-part-3-wiring/)

I didn't hand-write the code for my [DIY reaction pod](/posts/diy-reaction-pod-part-1/). Claude Code wrote both halves: the firmware that runs on the pod, and a prototype iPhone app. I used Claude Code on my Windows PC for the firmware, flashing the board over USB, and in Xcode on a Mac for the app. My job was describing what I wanted, testing it on the real pod, and feeding back what went wrong.

This post covers what the code does and the problems we hit. The case is in [Part 1](/posts/diy-reaction-pod-part-1/) and the wiring is in [Part 3](/posts/diy-reaction-pod-part-3-wiring/).

## How it fits together

[![Diagram of the pod's software. The ADXL345 feeds a high-pass filter, a two-sample hit check and a 40 ms peak window. Hits go to the game logic on the pod, which drives the LED ring, reads the button, and exchanges events and commands with the iPhone app over Bluetooth.](reaction-pod-firmware-flow.svg)](reaction-pod-firmware-flow.svg)

*Tap the diagram to open it full size.*

The important design choice is that the pod does all the work. It senses the hit, runs the game and times your reaction itself. The app only starts games, changes settings and shows results. So Bluetooth lag never affects your time, and the pod still works with no phone at all.

## Turning shakes into hits

The accelerometer is an ADXL345, read over SPI at 1,600 samples a second with its ±16 g range. A hit is a short spike, but the pod also feels slow movement and vibration, so the firmware cleans the signal in steps:

1. **High-pass filter at 20 Hz.** This removes gravity and slow movement, leaving only sharp changes.
2. **Total acceleration.** It combines the three axes, so a hit counts from any direction.
3. **Hit check.** The reading has to cross the threshold on two samples in a row, which ignores single-sample glitches.
4. **Peak window.** For 40 ms after the trigger, it records the biggest reading as the hit's strength.
5. **Lockout.** For 100 ms after a hit it ignores new triggers, so one slap doesn't count twice.

On the bench, hits peaked anywhere from 1 g to 24 g, with background noise around 0.1–0.3 g. The pod never sets its threshold below six times the noise it measures. A three-hit calibration sets the threshold to 40% of the weakest of the three hits, so soft hits still count. The threshold and LED brightness are saved on the board, so they survive a power cycle.

## Five games on the pod

The pod runs games on its own. A short press on the button steps through them (the ring blinks the game number), holding it for 1 second starts one, and holding it for 4 seconds in free play runs the calibration.

| Game | Ring color | What it does |
|---|---|---|
| Free play | Green | Flashes on every hit |
| Reaction | Blue | 10 rounds, timing how fast you hit after it lights |
| Speed | Yellow | Counts hits in 30 seconds |
| Power | Red | 5 kicks, measuring how hard each one hits |
| Go/no-go | Purple | 15 rounds. Hit on "go", hold back on "no-go" (about 70% are "go") |

## The prototype iPhone app

The app is SwiftUI with Apple's CoreBluetooth framework, written by Claude Code and built in Xcode on my Mac. It has three tabs:

- **Play:** pick a game, start it and see results as they come in.
- **Pod:** the pod's settings, like sensitivity and brightness.
- **History:** earlier results.

It reconnects on its own to the pod it used last. The pod advertises over Bluetooth Low Energy as "Rebound" plus a short ID, and talks to the app through two channels: one for commands from the app (start a game, change the threshold or brightness) and one for events from the pod (each hit, reaction time, score, and fouls in go/no-go).

It's a prototype, installed with Apple's free developer signing for testing. Apps installed that way expire after 7 days and have to be reinstalled from Xcode.

## Problems we ran into

- **No serial output.** The XIAO ESP32-C6 printed nothing over USB until "USB CDC On Boot" was enabled in the board settings.
- **Antenna.** The C6 can use its onboard antenna or an external one, and the firmware has to set its RF switch to the onboard antenna before starting Bluetooth.
- **Bluetooth library changes.** Newer versions of the ESP32 Arduino core changed some Bluetooth function signatures, so compile errors there were a known risk going in.
- **Flicker at boot.** The LED data pin shares the board's serial TX line, so the ring flickers briefly at power-on. It's harmless, so we left it.
- **Testing without hardware.** Claude Code also wrote a small simulation of the hit detector that runs on a PC, so changes to the detection logic could be checked before flashing the pod.

## What's next

The next step is four pods working together. The plan is for the pod connected to the phone to act as a hub and talk to the others over ESP-NOW, the ESP32's direct radio link. That enables games like random targets, sequences and two-player colors. The pod that gets hit times the reaction itself, so radio lag doesn't skew the result.

More of what's on my bench is in [my 3D printing setup](/posts/my-3d-printing-setup/).
