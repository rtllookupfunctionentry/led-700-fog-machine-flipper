# LED-700 fog machine remote for Flipper Zero

All 23 buttons of the 433.92 MHz remote that comes with the "LED-700" fog machine, model **ZQ10140** (black metal box, 8 RGB LEDs), captured with a Flipper Zero, decoded, and rebuilt as clean `.sub` files.

> **Status:** the colour buttons are **tested and working** on the real machine. ON, OFF, the effects and brightness haven't been tried yet, but they were captured and rebuilt the same way and are expected to work. The untouched captures are included too.

## Quick start

1. Copy the [`LED-700_Remote`](LED-700_Remote) folder to `SD Card/subghz/` on your Flipper.
2. Open **Sub-GHz → Saved → LED-700_Remote**.
3. Pick a button and press **Send** once. Each file already repeats its code five times.

Start with `04_Red`, `05_Green` and `24_Light_Off`, which are easy to confirm by eye.

**Will it work on your machine?** Unknown. Every code starts with `20 CD`. That could be shared by every LED-700 or be specific to this one remote, and a single remote can't settle it. If you try it, please open an issue with the model number from your data plate and say whether it worked.

## Using it as an on-screen remote

The [`subghz_remote`](subghz_remote) folder has map files for the third-party **Sub-GHz Remote** app ([source](https://github.com/DarkFlippers/SubGHz_Remote)), so you can press buttons instead of opening files one at a time. The app has five buttons per map, so the remote is split into five maps:

| Map | Up | Down | Left | Right | OK |
|---|---|---|---|---|---|
| `LED-700_1_Main` | ON | OFF | Brightness ▼ | Brightness ▲ | Light off |
| `LED-700_2_Effects` | Jump | Gradual change | Pulse change | Telescopic | Light off |
| `LED-700_3_Colors_Basic` | Red | Green | Blue | Yellow | Light off |
| `LED-700_4_Colors_Blue` | Light blue | Deep blue | Cyan | Turquoise | Indigo |
| `LED-700_5_Colors_Pink` | Light pink | Dusty pink | Magenta | Purple | Violet |

1. Copy the `LED-700_Remote` folder to `SD Card/subghz/` as above. The maps point to that exact location, so don't rename or move it.
2. Copy the `.txt` files to `SD Card/subghz/remote/`. This is the folder used by the Momentum version of the app; other versions may use a different one.
3. Open **Sub-GHz Remote** and choose a map.

## The fog machine

The LED-700 is a small party/stage fogger with `LED -700` printed on the side. The actual model number is on the data plate: **ZQ10140**, confirmed on the machine these files were captured from. It's also sold as **ZQ10140US**, under various brand names or none.

A [photo of another unit's data plate](https://www.ebay.com/itm/146950274099) names the manufacturer as **Dongguan Tong Global Industrial Co., Ltd.** (China).

### What's on it

- **Front:** one nozzle surrounded by 8 LEDs that light the fog as it leaves
- **Top:** fluid tank with a white screw cap, and a tube feeding fluid into the body
- **Back:** one power switch for both fog and lights, indicator lamp, power socket with fuse, and a fluid level window. Some units also have a 3-pin "Manual controller" socket ([not for audio or DMX](#the-3-pin-manual-controller-socket))
- **In the box:** machine, power cable, one remote, manual, bracket and two screws

### Specifications

These come from the product charts and details in three listings for this machine ([1](https://www.ebay.com/itm/198039500415), [2](https://www.ebay.com/itm/407396563781), [3](https://www.ebay.com/itm/146950274099)). They're seller figures, not measurements, and they don't always agree.

| Spec | Listed value |
|---|---|
| Power | 700 W |
| Voltage | Two versions: AC 220–240 V 50 Hz, or AC 110–120 V 60 Hz (from data plates) |
| Lights | 8 × 3 W RGB LEDs |
| Tank | 250–260 ml (one listing says 150 ml) |
| Warm-up | 2–3 minutes |
| Fog per burst | about 20 seconds (listed from 17 to 30) |
| Reheat between bursts | about 20 seconds |
| Fog distance | 2–4 m |
| Size | 9.8 × 5.1 × 5.1 in (about 25 × 13 × 13 cm) |
| Weight | 4 lb (about 1.8 kg) |
| Fuse | 5 A (printed on one unit) |
| Remote range | 50 m without interference (one listing) |

> **Check the voltage on your own data plate before plugging it in.** The ZQ10140 comes in two versions. The machine these files were captured from is marked **AC 220–240 V, 50 Hz**, while the one in the listing photo is marked **AC 110–120 V, 60 Hz**. The product charts say "110–220 V", which suggests one machine handles both. The plates say otherwise.

### Using it

From the instructions in the listing images:

1. Fill the tank so the metal end of the fluid tube is fully covered.
2. Switch on at the back and let it warm up for 2–3 minutes. The lights need this switch on too, so nothing on the remote works without it.
3. Press the fog button on the remote for a burst of about 20 seconds. It then reheats by itself before the next one.
4. Pick light colours with the remote. You can use the lights without making fog, but the machine still has to be switched on, so expect the heater to warm up as well.

### The 3-pin "Manual controller" socket

It looks like an XLR socket, but it's for a **wired remote**: a button on a cable that makes fog. A [very similar machine's manual](https://manuals.plus/asin/B0CR15FVT7) calls it the "Wired Remote Control Jack".

> **Warning: don't plug audio, DJ or DMX gear into it.** On some fog machines the wired remote switches the pump directly, so the pins can carry **mains voltage**. I found no pinout for the ZQ10140, so treat the socket as live: don't probe it or connect anything except a wired remote made for this exact model. The same plug doesn't mean the same wiring.

I found no sign of DMX support on this machine, such as a DMX label or a way to set an address.

### How this kind of machine works

1. A heating element warms a metal block. A thermostat controls its temperature.
2. When fog is triggered, a small pump pushes water-based fluid from the tank through the hot block.
3. The fluid vaporises, leaves through the nozzle, and condenses into fog in the cooler air.
4. Pumping cools the block. Once it drops too far, the thermostat blocks fogging until it has reheated.

That last step matters when testing these files: **a cold machine may ignore a perfectly good ON signal.** The LED buttons are a better first test. Short bursts with pauses also keep fog available longer than one continuous run.

### Care and safety

The warnings printed on the back say: indoor use only, keep dry, adult supervision, never run it without liquid, **don't point the fog at people**, unplug before changing the fuse, and use only the same size and type of fuse.

The rest is based on the manual for a comparable 700 W machine, the [Eliminator Amber Fog 700 LED](https://goknight.com/content/documentation/Amber%20FOG%20700%20LED%20User%20Manual.pdf). It is a different product, so your own manual takes priority.

- Use water-based fog fluid only. Never add oil, fuel or perfume.
- Don't run it dry: that damages the pump and heater.
- Switch it off and unplug it before refilling, and when you're done. The heater keeps running while it's switched on.
- Keep it at least 1 m from anything flammable, and keep the vents clear.
- Clean it about every 40 hours of use by running cleaning solution through it in a ventilated space.
- If it rattles or makes little fog, switch it off and check the fluid level, hose and filter.

Also remember that the nozzle gets hot, and that fog can set off smoke detectors. Because a remote can start the machine, don't trigger it when you can't see it.

## The remote

The remote has 23 buttons. The first four rows are laid out on a three-column grid and the last three rows have four columns. Each code is the button's position, counted left to right and top to bottom:

| | | | |
|---|---|---|---|
| `01` ON | *(blank, `02`)* | `03` OFF | |
| `04` Red | `05` Green | `06` Blue | |
| `07` Jump | `08` Gradual change | `09` Pulse change | |
| `10` Telescopic | `11` Brightness ▲ | `12` Brightness ▼ | |
| `13` Yellow | `14` Dusty pink | `15` Indigo | `16` Light blue |
| `17` Light pink | `18` Cyan | `19` Turquoise | `20` Deep blue |
| `21` Magenta | `22` Purple | `23` Violet | `24` Light off |

- **ON / OFF** should control the fog. The machine comes with only this remote, its instructions mention a fog button, and the lights have their own **Light off** button. Not tested yet.
- **Jump, Gradual change, Pulse change, Telescopic** are the light effects, named as printed. "Telescopic" is hard to read in the photo I worked from, and may be a translation of a "breathing" effect.
- **Buttons 13–23** have no printed names. The colour names are guesses from a product image, and the colours printed on real remotes may look different.
- **`02` is never sent.** It falls exactly on the empty space between ON and OFF, which suggests the same electronics are used for a 24-button version.

Buttons were matched to codes by recording order. The numbering and that gap at `02` fit the layout exactly.

## The signal

**It's radio, not infrared.** One product chart says "IR Remote Control", but the codes were captured at 433.92 MHz and the colour buttons work when sent from a Flipper's Sub-GHz radio.

The manufacturer also holds an FCC certification for a 433.92 MHz remote, [2BDUY-ZQ01011](https://fccid.io/2BDUY-ZQ01011). It covers its party lights and a different-looking remote. The ZQ10140 isn't on its [model list](https://fccid.io/2BDUY-ZQ01011/Letter/Model-Difference-6988798), so it shows the company uses this frequency, not that the two remotes share codes.


| Property | Value |
|---|---|
| Frequency | 433.92 MHz (as tuned on the Flipper) |
| Modulation | OOK / ASK, Flipper preset AM650 (`FuriHalSubGhzPresetOok650Async`) |
| Encoding | Pulse width, 1:3 ratio |
| Length | 32 bits, most significant bit first |
| Code type | Fixed: no rolling code or encryption |

### Timing

Measured over 85 complete frames from all 23 captures:

| Part | Nominal | Measured median | Measured range |
|---|---|---|---|
| `0`: on, then off | 400 / 1200 µs | 409 / 1200 µs | 357–453 / 1148–1244 µs |
| `1`: on, then off | 1200 / 400 µs | 1209 / 392 µs | 1161–1255 / 350–448 µs |
| End pulse | 400 µs | – | – |
| Gap between repeats | 12 000 µs | 12 064 µs | – |

One frame is 32 × 1600 + 400 + 12 000 = **63.6 ms**. Each capture holds 3–4 complete copies from one press.

### Code layout

```text
  20 CD       01        FE
 └──┬──┘   └──┬──┘   └──┬──┘
 address    button    button inverted (error check)
```

- **Address (16 bits):** `20 CD` in every capture.
- **Button (8 bits):** the decimal position written as hex digits (BCD). Button 10 is `0x10`, not `0x0A`.
- **Check (8 bits):** every bit of the button byte flipped, so `button XOR check = FF`.

This is the same address / command / inverted-command layout as the extended NEC infrared protocol, sent by radio with different timing.

Worked example, **ON**:

```text
hex   2    0    C    D    0    1    F    E
bits  0010 0000 1100 1101 0000 0001 1111 1110
```

### All codes

| Button | Code | Button | Code | Button | Code |
|---|---|---|---|---|---|
| ON | `20CD01FE` | Telescopic | `20CD10EF` | Cyan | `20CD18E7` |
| OFF | `20CD03FC` | Brightness ▲ | `20CD11EE` | Turquoise | `20CD19E6` |
| Red | `20CD04FB` | Brightness ▼ | `20CD12ED` | Deep blue | `20CD20DF` |
| Green | `20CD05FA` | Yellow | `20CD13EC` | Magenta | `20CD21DE` |
| Blue | `20CD06F9` | Dusty pink | `20CD14EB` | Purple | `20CD22DD` |
| Jump | `20CD07F8` | Indigo | `20CD15EA` | Violet | `20CD23DC` |
| Gradual change | `20CD08F7` | Light blue | `20CD16E9` | Light off | `20CD24DB` |
| Pulse change | `20CD09F6` | Light pink | `20CD17E8` | | |

### Why the Flipper's normal Read doesn't recognise it

The pulses look just like Princeton (PT2262 / EV1527 style), with the same 1:3 ratio and similar timing. But the Flipper's [Princeton decoder](https://github.com/Next-Flip/Momentum-Firmware/blob/dev/lib/subghz/protocols/princeton.c) only accepts frames of exactly 24 bits, and this remote sends 32. No other built-in decoder picked it up either, so it had to be recorded with **Read RAW**.

The same 24-bit check applies when loading saved Princeton files, so these codes can't be stored as Princeton key files. That's why everything here is in RAW format.

## The capture files

| Folder | Contents |
|---|---|
| [`LED-700_Remote`](LED-700_Remote) | **Use these.** Rebuilt from the decoded codes with exact 400 / 1200 / 12 000 µs timing |
| [`subghz_remote`](subghz_remote) | Map files for the Sub-GHz Remote app |
| [`raw_captures`](raw_captures) | The original recordings with only the filenames changed. Try these if a clean file doesn't work |

Captured on 2026-12-23 with a Flipper Zero running Momentum firmware (`mntm-dev`, `d3f89dfe`).

The original recordings contain 3–4 complete copies of the code, often a partly garbled first one, and random noise after the button is released. The noise is just the receiver turning up its gain once the signal stops. The clean files contain five perfect repeats and nothing else, so they're consistent and quicker to send.

In both sets of `.sub` files, `RAW_Data` is a list of durations in microseconds: positive means transmitting, negative means silent. This is the start of `01_ON.sub`, which spells out `0010`:

```text
RAW_Data: 400 -1200 400 -1200 1200 -400 400 -1200 ...
```

## Before you transmit

Only use these on equipment you own or have permission to control, and follow your local radio rules. 433.92 MHz is not licence-free everywhere.
