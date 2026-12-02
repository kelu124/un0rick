---
layout: default
title: FAQ
parent: pic0rick
nav_order: 1
permalink: /pic0rick/faq
---

# pic0rick — Frequently asked questions

Answers to the questions people most often ask before and after ordering a pic0rick. Have a question that isn't here? Ask on [Slack](https://join.slack.com/t/usdevkit/shared_invite/zt-2g501obl-z53YHyGOOMZjeCXuXzjZow) or email [orders@un0rick.cc](mailto:orders@un0rick.cc).

1. TOC
{:toc}

---

## Ordering and what's in the box

### What do I get with the Tindie kit?

The kit contains the receive (main) board, which is black, the transmit (pulser) board, which is yellow, and the high-voltage stage, plus the microcontroller. In the current batch an **RP2350 (Pico 2) is already fitted** on the main board.

The boards come **without connectors**, so you can fit the ones that suit your setup. Once you add them, the result is the assembly shown in [the physical assembly of the device](https://un0rick.cc/getting-started#the-physical-assembly-of-the-device).

### Which connectors do I need to buy?

The connectors **are required** to run the system, and **they are not part of the kit**. What I use:

| Where | Connector | Example |
|---|---|---|
| Main (black) board | 2x20 **female**, angled, 2.54 mm. The board edge uses 2x19 positions | [AliExpress](https://fr.aliexpress.com/item/1005013180202557.html) |
| Pulser (yellow) board | 2x8 **male**, angled, 2.54 mm (cut from a 2x10 strip) | [2x10 strip on AliExpress](https://fr.aliexpress.com/item/4000908360057.html) |
| HV board ↔ pulser board | 2.54 mm headers, **male and female** | [AliExpress](https://fr.aliexpress.com/item/1005006434232108.html) |
| Transmit and receive | **SMA female, edge-mount** (not SMP) | [AliExpress](https://fr.aliexpress.com/item/10000000835065.html), or e.g. Amphenol 132255-11 |

Tip: not every position on these headers has a hole. On the pulser, only the 6-pin row and the 2-pin pair at the end are used. Use tweezers to pull out the extra pins before soldering. The [assembly photos](https://un0rick.cc/getting-started#the-physical-assembly-of-the-device) show how it looks.

### Where are the schematics, KiCad files, BOM, firmware and Python software?

Everything is in the [pic0rick GitHub repository](https://github.com/kelu124/pic0rick/): KiCad sources, BOM, firmware, the Python library and the documentation. If something is missing, let me know.

### How much is shipping, and where does it ship from?

The latest batch ships from the fab in China. Shipping to the US is usually around USD 50.

---

## Transducers

### Which transducers work with the pic0rick?

Single-element or dual-element piezo transducers in the **1–15 MHz** range. The easiest choice is a probe with **SMA connectors**, like the one used in the [NDT setup](https://un0rick.cc/UseCase/NDT#setup). See also the [compatible probes](https://un0rick.cc/probes) page.

For affordable probes, Yushi NDT transducers are a good starting point; Yushi also makes 10 MHz dual-element probes.

### Can I use a dual-element (separate TX / RX) transducer?

Yes. There are two SMA connectors: **transmit** on the pulser board and **receive** on the main board. Connect the transmit element to the pulser's SMA and the receive element to the main board's SMA.

### My probe has BNC (or LEMO, or another) connector — what do I do?

The boards are designed for SMA edge connectors. Use an adapter (for example SMA-to-BNC), or solder a different connector directly onto the board. I have not tried soldering a BNC connector directly onto the board.

### Is my specific probe compatible?

I can't confirm compatibility without testing that probe. As a reference, a **10 MHz PT-04** probe has been tested with a similar front end ([test notes](https://github.com/kelu124/echomods/blob/master/include/probes/auto/NDTPiezo.md)), excited at 48 V on an earlier board. The pic0rick gives a ±24 V (48 V peak-to-peak) swing, so it should work.

### Which frequency should I choose for a shallow target?

For shallow targets (a few mm to a couple of cm, for example dental or thin-material work), aim for **5–10 MHz**. A higher frequency gives better axial resolution, and a **dual-element** probe is preferable at short depths. Lower frequencies such as 1 MHz reach deeper but resolve less detail.

---

## Electrical

### What is the excitation voltage? Can I change it?

The HV board provides a **+24 V and a −24 V rail**, a 48 V swing. You can't adjust it on the pic0rick itself. To use another voltage, remove the HV board and connect your own HV supply to the exposed pins.

### What frequency range can it acquire?

The ADC samples at **60 Msps**, so in practice the useful acquisition range is **about 1 MHz to 15 MHz**.

---

## Software and data

### Can I capture and export raw echo data with Python on Linux?

Yes. The board streams raw data over USB, and there is a dedicated Python library in the [pic0rick repository](https://github.com/kelu124/pic0rick/). It runs on Linux (including Ubuntu), Windows and macOS. See [Get started](https://un0rick.cc/getting-started) for the first acquisition.

---

## Other use cases

### Can I use only the receive path (e.g. for photoacoustics)?

Probably yes, though I haven't tested photoacoustics myself. For receive-only use:

* You don't need the pulser. Connect a piezo transducer, for example a ~5 MHz NDT probe, to the **receive** SMA.
* Use the trigger signal the pic0rick emits to fire your laser pulse, so that the acquisition is synchronised with the light pulse. Otherwise, adapt the firmware so that an external signal triggers the acquisition.
* The setup is a safe bet for signals **above ~1 MHz**. For lower-frequency signals (around 100 kHz), finding a suitable piezo is the hard part.

What you need: a pic0rick, a transducer, connectors to wire the piezo to the board, and a Raspberry Pi Pico (an RP2350 is recommended, and the wireless version is a nice extra).

---

## Help beyond the kit

### Can you help with my research project or a custom design?

Yes. Besides the Tindie kit, I support labs, start-ups and researchers in their work (see [research](https://un0rick.cc/research)). I also design dedicated hardware as a consultant (see [what I'm looking for](https://un0rick.cc/partners#what-i-am-looking-for)). Get in touch at [orders@un0rick.cc](mailto:orders@un0rick.cc).
