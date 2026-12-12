---
layout: default
title: FAQ
parent: pic0rick
nav_order: 2
permalink: /pic0rick/faq
---

# pic0rick — Frequently asked questions

Answers to the questions people most often ask before and after ordering a pic0rick. Have a question that isn't here? Ask on [Slack](https://join.slack.com/t/usdevkit/shared_invite/zt-2g501obl-z53YHyGOOMZjeCXuXzjZow) or email [orders@un0rick.cc](mailto:orders@un0rick.cc).

1. TOC
{:toc}

---

## Ordering and what's in the box

### What do I get with the Tindie kit?

You get all three boards:

* the **main (receive) board**: RP2350, 60 Msps 10-bit ADC and AD8331 TGC amplifier;
* the **pulser (transmit) board**: MD1210 + TC6320;
* the **HV board**, which generates the +24 V and −24 V rails.

The board colours depend on the batch, for all three boards, so yours may not match the photos.

Whether a Pico comes fitted on the main board also depends on the batch: the option is given on the [Tindie page](https://www.tindie.com/products/kelu124/pic0rick-a-pico-ultrasound-pulse-echo-system/).

The boards come **without connectors**, so you can fit the ones that suit your setup. Fitting them takes a little soldering, nothing complicated. Once you add them, the result is the assembly shown in [the physical assembly of the device](https://un0rick.cc/pic0rick/getting-started#the-physical-assembly-of-the-device).

### Which connectors do I need to buy?

The connectors **are required** to run the system, and **they are not part of the kit**. What I use:

| Where | Connector | Example |
|---|---|---|
| Main (receive) board | 2x20 **female**, angled, 2.54 mm. The board edge uses 2x19 positions | [AliExpress](https://fr.aliexpress.com/item/1005013180202557.html) |
| Pulser (transmit) board | 2x8 **male**, angled, 2.54 mm, with the unused pins pulled out with tweezers | [AliExpress](https://fr.aliexpress.com/item/1005006134114792.html) |
| HV board ↔ pulser board | 2.54 mm headers, **male and female** | [AliExpress](https://fr.aliexpress.com/item/1005006434232108.html) |
| Transmit and receive | **SMA female, edge-mount** (not SMP) | [AliExpress](https://fr.aliexpress.com/item/10000000835065.html), or e.g. Amphenol 132255-11 |

Tip: not every position on these headers has a hole. On the pulser, only the 6-pin row and the 2-pin pair at the end are used. Use tweezers to pull out the extra pins before soldering. The [assembly photos](https://un0rick.cc/pic0rick/getting-started#the-physical-assembly-of-the-device) show how it looks.

### Is the firmware already flashed?

No, the firmware is not flashed by default. Flashing is a drag-and-drop of a `.uf2` file over USB, described in [Get started, step 2](https://un0rick.cc/pic0rick/getting-started#step-2-flash-the-firmware). The firmware sources are in the [pic0rick repository](https://github.com/kelu124/pic0rick/).

### Is each board tested before it ships?

Boards shipped from the fab get the fab's usual inspections, including X-ray, but I don't run a pulse-echo test on them. I can send a board that I have tested myself in France. Because those boards are imported into the EU first, they carry import tax, so they cost about €50 more, and this option isn't on Tindie yet: ask by [email](mailto:orders@un0rick.cc).

### Where are the schematics, KiCad files, BOM, firmware and Python software?

Everything is in the [pic0rick GitHub repository](https://github.com/kelu124/pic0rick/): KiCad sources, BOM, firmware, the Python library and the documentation. If something is missing, let me know.

### How much is shipping, and where does it ship from?

The latest batch ships from the fab in China. Shipping worldwide is around USD 50–70, by UPS as a tracked courier.

Production is moving to [Elecrow](https://www.elecrow.com/pic0rick.html). The previous fab in Houston does not handle fulfilment, so kits can't be shipped from the US.

### Is there a discount for students or academic projects?

Yes. I usually give **10% off** to academic projects that are happy to contribute back to the project and cite the work. Ask by [email](mailto:orders@un0rick.cc) before ordering.

### Can you supply boards in volume?

Yes, we can discuss it: terms depend on volumes, and I'm open. If you plan to produce at scale, think about the transducers too: you will need piezos at scale as well.

---

## Mechanical integration

### Do the KiCad files match the boards you ship?

Yes. The latest hardware change was to put the three boards on one panel to make fabrication easier. It didn't change the size of the boards.

### Is there a STEP or 3D model of the assembled boards?

Not of the assembled boards. KiCad gives you the panel, but not the boards with their components fitted. If you make one, please share it back with the project.

### How is the Pico mounted?

It depends on the batch: the option is given on the [Tindie page](https://www.tindie.com/products/kelu124/pic0rick-a-pico-ultrasound-pulse-echo-system/). Some users fit SMD headers so that the Pico can be removed.

### How do the boards stack, and where are the mounting holes?

The HV board stacks on the pulser through its 3x1 and 2x1 headers, as in the first photo of the [pic0rick page](https://un0rick.cc/pic0rick). The pulser plugs into the main board's PMOD connector. I haven't made mechanical drawings, so take the mounting hole positions from the KiCad files.

### How much power does it draw?

The setup is USB bus powered and draws less than 200 mA while acquiring. The exact figure depends on how much of the RP2350's processing power you use.

---

## Transducers

### Which transducers work with the pic0rick?

Single-element or dual-element piezo transducers in the **1–15 MHz** range. The easiest choice is a probe with **SMA connectors**, like the one used in the [NDT setup](https://un0rick.cc/UseCase/NDT#setup). See also the [compatible probes](https://un0rick.cc/probes) page.

For affordable probes, Yushi NDT transducers are a good starting point; Yushi also makes 10 MHz dual-element probes.

### Which transducer should I buy for a first pulse-echo test?

For basic pulse-echo on metal, I recommend:

* a **steel calibration block**;
* a **Yushi dual-element transducer**, 5 or 10 MHz depending on your use case;
* asking Yushi for **SMA connectors** on the probe (not BNC or LEMO). I contacted their sales team to get SMA on the probe used in the [NDT setup](https://un0rick.cc/UseCase/NDT).

Then connect one element to the pulser's SMA and the other to the receive SMA, and you are ready to go.

### Where do I plug the transducer?

There are two SMA connectors: **transmit** on the pulser board and **receive** on the main board.

* **Dual-element (separate TX / RX) probe:** connect the transmit element to the pulser's SMA and the receive element to the main board's SMA.
* **Single-element probe:** connect it to both SMAs through an SMA tee.

### My probe has BNC (or LEMO, or another) connector — what do I do?

The boards are designed for SMA edge connectors. Use an adapter (for example SMA-to-BNC), or solder a different connector directly onto the board. I have not tried soldering a BNC connector directly onto the board.

### Is my specific probe compatible?

I can't confirm compatibility without testing that probe. As a reference, a **10 MHz PT-04** probe has been tested with a similar front end ([test notes](https://github.com/kelu124/echomods/blob/master/include/probes/auto/NDTPiezo.md)), excited at 48 V on an earlier board. The pic0rick gives a ±24 V (48 V peak-to-peak) swing, so it should work.

### Are the default pulse settings right for my probe? Do I need matching?

It depends on the probe. The best check is to measure your actual probe, including its electrical impedance, and adjust the pulse and damping widths from there. For reference, I have used a 10 MHz dual-element probe with the board.

### Which frequency should I choose for a shallow target?

For shallow targets (a few mm to a couple of cm, for example dental or thin-material work), aim for **5–10 MHz**. A higher frequency gives better axial resolution, and a **dual-element** probe is preferable at short depths. Lower frequencies such as 1 MHz reach deeper but resolve less detail.

---

## Electrical

### What is the excitation voltage? Can I change it?

The HV board provides a **+24 V and a −24 V rail**, a 48 V swing. You can't adjust it on the pic0rick itself. To use another voltage, remove the HV board and connect your own HV supply to the exposed pins.

### What is the highest external HV supply I can use?

I use **±90 V** myself: both the pulser (MD1210 / TC6320) and the receive path's protection (MD0100) accept it. Treat ±90 V as the upper limit. Bring the voltage up progressively, and check your transducer's rated voltage first.

### How do I wire an external HV supply?

Remove the HV board. On the pulser's 2+3 header where the HV board sat, connect only **+HV, −HV and GND**, and leave **OE and 5V unconnected**. The pulser's PMOD side stays as it is: it still needs its 5V, GND and OE connections to the main board.

### What frequency range can it acquire?

The ADC samples at **60 Msps**, so in practice the useful acquisition range is **about 1 MHz to 15 MHz**.

### How long can an acquisition be?

The acquisition length is set in the firmware, which is open: you can change the buffer size as long as it fits in the RP2350's RAM (about 500 kB). For scale, at 60 Msps a 60 µs window is about 3,700 samples.

---

## Software and data

### Can I capture and export raw echo data with Python on Linux?

Yes. The board streams raw data over USB, and there is a dedicated Python library in the [pic0rick repository](https://github.com/kelu124/pic0rick/). It runs on Linux (including Ubuntu), Windows and macOS. See [Get started](https://un0rick.cc/pic0rick/getting-started) for the first acquisition.

### How many acquisitions per second can I stream over USB?

I haven't measured it. As an estimate, the USB link carries about 500,000 points per second, so with 8,000 samples per shot expect around 60 shots per second. Reaching that needs a firmware tweak so that USB sends raw bytes and not integers written as text.

---

## Other use cases

### Can I use only the receive path (e.g. for photoacoustics)?

Probably yes, though I haven't tested photoacoustics myself. For receive-only use:

* You don't need the pulser. Connect a piezo transducer, for example a ~5 MHz NDT probe, to the **receive** SMA.
* Use the trigger signal the pic0rick emits to fire your laser pulse, so that the acquisition is synchronised with the light pulse. Otherwise, adapt the firmware so that an external signal triggers the acquisition.
* The setup is a safe bet for signals **above ~1 MHz**. For lower-frequency signals (around 100 kHz), finding a suitable piezo is the hard part.

What you need: a pic0rick, a transducer, connectors to wire the piezo to the board, and a Raspberry Pi Pico (an RP2350 is recommended, and the wireless version is a nice extra).

### Can it measure thickness in thick steel, or on a drone?

Yes, the pic0rick has been used for both. A student used it on a drone for a bachelor thesis, and I'm working with a team doing drone-delivered NDT on 100 mm steel plates. See the steel acquisitions in the [example notebook](https://github.com/kelu124/pic0rick/blob/main/python/example_acquisition.ipynb).

As an example from a buyer's question, a 2 MHz 45° angle probe in 50–70 mm of carbon steel:

* expect a weaker echo through that much steel, but the TGC gain helps a lot. Back-wall echoes and larger reflectors should be workable; I can't guarantee small-defect detection at that depth;
* with shear waves at ~3.2 mm/µs, a 70 mm plate gives about 100 mm of sound path, so roughly 60 µs round trip, or ~3,700 samples at 60 Msps. That fits in the buffer (see [How long can an acquisition be?](#how-long-can-an-acquisition-be)).

For an integrated system, tell me about your power budget, power supply, materials and environment, and I can say more.

---

## Older boards

### I have a lit3-32: can it pulse above 5 V?

The lit3-32's HV7361 pulser is rated for ±100 V, but the board doesn't generate high voltage itself, so by default it pulses at 5 V. To go higher, connect an external positive and negative HV supply to its HV inputs; it has been tested up to ±75 V. See the [lit3-32 overview](https://un0rick.cc/lit3-32/overview#using-external-voltage-tested-up-to--75v) for the wiring. The lit3-32 has been deprecated since the pic0rick came out in 2024, so for a new project the pic0rick is the recommended board.

---

## Help beyond the kit

### Can you help with my research project or a custom design?

Yes. Besides the Tindie kit, I support labs, start-ups and researchers in their work (see [research](https://un0rick.cc/research)). I also design dedicated hardware as a consultant and have helped start-ups develop theirs (see [what I'm looking for](https://un0rick.cc/partners#what-i-am-looking-for) and [an example of a partnership](https://un0rick.cc/partners#example-of-a-partnership)). Get in touch at [orders@un0rick.cc](mailto:orders@un0rick.cc).
