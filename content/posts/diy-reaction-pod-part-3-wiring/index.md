---
title: "DIY Reaction Pod, Part 3: Wiring the XIAO, Accelerometer and LED Ring"
date: 2026-12-21
description: "How I wired my DIY reaction pod: XIAO ESP32-C6, ADXL345 on SPI, a 16-LED WS2812B ring and a switched LiPo. Wiring diagram, pin map and the loose-contact lesson."
slug: diy-reaction-pod-part-3-wiring
categories: ["Projects"]
tags: ["electronics", "reaction tester", "ESP32", "wiring"]
cover:
  image: /posts/diy-reaction-pod-part-3-wiring/reaction-pod-wiring-cover.webp
  alt: "Wiring diagram for my DIY reaction pod: XIAO ESP32-C6, GY-291 accelerometer, 16-LED ring, LiPo and slide switch"
  caption: "Diagram: MizuMakes"
  relative: false
  hiddenInSingle: true
draft: false
---

*MizuMakes may earn a commission from links in this post.*

> **DIY Reaction Pod series**
> 1. [3D printing the pod](/posts/diy-reaction-pod-part-1/)
> 2. [Programming: firmware, games and the iPhone app](/posts/diy-reaction-pod-part-2-programming/)
> 3. **Wiring** (this post)

This is how pod 1 of my [DIY reaction pod](/posts/diy-reaction-pod-part-1/) is wired: a XIAO ESP32-C6, an ADXL345 accelerometer that senses hits, a 16-LED ring, and a LiPo with a slide switch. Everything fits in an 80 × 60 × 30 mm printed case, so the wiring has to be short and solid.

## Wiring diagram

[![Wiring diagram for the DIY reaction pod. The GY-291 connects to the XIAO on D1 to D4 plus 3V3 and GND. The LED ring's data comes from D6 through a 330 ohm resistor. The ring's 5V and the switch's middle pin join the XIAO's BAT+ pad. The battery's negative, the ring's GND and the BAT− pad share one ground.](reaction-pod-wiring.svg)](reaction-pod-wiring.svg)

*Tap the diagram to open it full size.*

## Parts

| Part | What I used | Notes |
|---|---|---|
| Microcontroller | [Seeed XIAO ESP32-C6](https://www.amazon.com/s?k=Seeed+XIAO+ESP32C6&tag=mizubikes-web-20) | Native USB, onboard LiPo charger and antenna |
| Accelerometer | [GY-291 ADXL345 board](https://www.amazon.com/s?k=GY-291+ADXL345&tag=mizubikes-web-20) | Wired for 4-wire SPI. Not the GY-521, which is an MPU-6050 and I2C-only |
| LED ring | [16 × WS2812B ring, 45 mm OD](https://www.amazon.com/s?k=WS2812B+16+LED+ring+45mm&tag=mizubikes-web-20) | Mine came with JST-SM pigtails on DI and DO |
| Battery | [EEMB LP603449 LiPo, 3.7 V 1100 mAh](https://www.amazon.com/s?k=EEMB+LP603449&tag=mizubikes-web-20) | 34.5 × 51 × 6.3 mm. I cut off the 2.0 mm plug |
| Switch | Same Sky SLW-121586-5A-D slide switch | SPDT, rated 0.5 A. Look-alikes are rated as low as 50 mA, so check the rating |
| Resistor | 330 Ω | On the ring's data line, at the XIAO end |
| Capacitor | [100–220 µF capacitor](https://www.amazon.com/s?k=100uF+capacitor+assortment&tag=mizubikes-web-20) | Across the ring's spare 5V/GND pads. Small, because there's only about 8 mm above the ring |
| Wire | [28 AWG silicone wire](https://www.amazon.com/s?k=28+AWG+silicone+wire&tag=mizubikes-web-20) | Soldered straight to the pads |

## Pin map

| From | To XIAO pin | GPIO |
|---|---|---|
| ADXL345 SCL | D1 | 1 |
| ADXL345 SDO | D2 | 2 |
| ADXL345 SDA | D3 | 21 |
| ADXL345 CS | D4 | 22 |
| ADXL345 VCC | 3V3 | — |
| ADXL345 GND | GND | — |
| Ring DIN, through 330 Ω | D6 | 16 |

D6 shares the UART TX line, so the ring flickers briefly at boot. It's harmless.

## Power: switch first, ring on the battery

The battery goes through the switch before anything else:

1. **Battery −** to the XIAO's **BAT− pad**.
2. **Battery +** to one **outer pin** of the switch.
3. The switch's **middle pin** to the XIAO's **BAT+ pad**. The third pin is unused.
4. The ring's **5V wire** to **BAT+** too, after the switch.

The BAT pads are on the back of the XIAO, at the end opposite the USB-C port. Check polarity with a meter before soldering: with USB plugged in and no battery, BAT+ reads about 4.2 V.

I first had the ring's power on the XIAO's 5V (VBUS) pin. That pin only has power when USB is plugged in, so on battery alone the ring would be dead. Moving it to BAT+ solves that. The ring runs fine on the LiPo's 3.7–4.2 V, and the 3.3 V data signal reads reliably at that voltage.

All the grounds (ring, accelerometer and battery) go to one shared ground net.

To charge, plug USB-C into the XIAO with the **switch ON**. The red LED flashes while charging and goes out when it's full.

## The loose-contact lesson

My first pod's accelerometer worked on some resets and not on others. The ADXL345 has a fixed ID register that should read 0xE5, and mine kept coming back 0x00 on some boots. The chip was fine. The problem was a loose contact in a header joint.

The fix:

- **Solder wires straight to the pads**, one wire per pin, instead of headers or Dupont jumpers.
- **Check the ID before building a board in.** For pods 2 to 4, every GY-291 gets tested for 0xE5 first.
- **Check the ring pigtail colors with a meter.** I reused the cut DO-side pigtail as the lead to the XIAO, since it mates with the DI plug, and cheap leads sometimes swap colors.

## Mounting matters for hit detection

How the electronics are mounted changes what the accelerometer sees:

- The GY-291 is screwed flat to the base plate with two M2.5 self-tapping screws.
- The pod has to be bolted rigidly to whatever it's on. Foam tape, Velcro or a gasket soaks up the hit before the sensor sees it.

How the pod turns accelerometer readings into hits is in [Part 2](/posts/diy-reaction-pod-part-2-programming/). The case these parts go into is in [Part 1](/posts/diy-reaction-pod-part-1/).
