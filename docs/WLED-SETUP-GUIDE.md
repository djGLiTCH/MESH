# WLED Setup Guide

*MESH v1.0.1, January 2027*  
*Author: Jacob Simpson (DJ GLiTCH)*  
*Copyright 2026 Jacob Simpson*

**Mode: Basic and Advanced.**

This guide takes you from a new board to LED strips that MESH lights as you play. It covers what to
buy, how to wire it, how to set up WLED and how to add it to MESH. You don't need to have used WLED
before.

WLED is free firmware for small Wi-Fi boards that control addressable LED strips. MESH sends it
colours over your network, so a strip can show a game's colours, flash as you fire, drain with your
ammo or play an animation.

The steps were written for WLED v16.1.0, the newest release in January 2027. A newer one may name a
setting differently.

**MESH doesn't check WLED for updates,** so please look for them yourself. New releases often have
security fixes, and keeping up with them is highly recommended. See
[Keep WLED up to date](#keep-wled-up-to-date).

## Contents

- [Before you start](#before-you-start)
  - [Which setup is yours](#which-setup-is-yours)
  - [Words this guide uses](#words-this-guide-uses)
- [What you need](#what-you-need)
  - [Choosing a board](#choosing-a-board)
- [Wiring](#wiring)
  - [Power](#power)
  - [The data wire](#the-data-wire)
- [Install WLED](#install-wled)
  - [Put WLED on the board](#put-wled-on-the-board)
  - [Join your Wi-Fi](#join-your-wi-fi)
  - [Keep WLED up to date](#keep-wled-up-to-date)
  - [Keep its address the same](#keep-its-address-the-same)
- [Set up the LEDs in WLED](#set-up-the-leds-in-wled)
  - [Settings to check first](#settings-to-check-first)
  - [One strip in several parts](#one-strip-in-several-parts)
  - [A strip on each output](#a-strip-on-each-output)
  - [A mix of both](#a-mix-of-both)
  - [Save your segments](#save-your-segments)
- [Add it to MESH](#add-it-to-mesh)
  - [Choose what your lights do](#choose-what-your-lights-do)
  - [Which connection to use](#which-connection-to-use)
  - [When a game ends](#when-a-game-ends)
- [Other setups](#other-setups)
  - [Several boards or a long run](#several-boards-or-a-long-run)
  - [RGBW strips](#rgbw-strips)
  - [A grid of LEDs](#a-grid-of-leds)
  - [A USB cable](#a-usb-cable)
  - [E1.31](#e131)
- [If something isn't right](#if-something-isnt-right)
  - [Nothing lights](#nothing-lights)
  - [The colours are wrong](#the-colours-are-wrong)
  - [The wrong LEDs light](#the-wrong-leds-light)
  - [It flickers or lags](#it-flickers-or-lags)
- [WLED's own pages](#wleds-own-pages)

---

## Before you start

1. [Wire the strip](#wiring) to the board and its power supply.
2. [Install WLED](#install-wled) from its web page, and join it to your Wi-Fi.
3. [Set your LED outputs](#set-up-the-leds-in-wled) in WLED, and divide them into segments.
4. In MESH, press **Scan LED Controllers** on Lighting > LED Controllers, and
   [add what it finds](#add-it-to-mesh).
5. Press **Identify Lights** to check each light, then choose what it does in a game.

### Which setup is yours

Count the data wires that run from the board to your LEDs.

| Your LEDs | Follow |
|---|---|
| One data wire, to one strip that lights several places | [One strip in several parts](#one-strip-in-several-parts) |
| A data wire for each strip, and each strip lights one place | [A strip on each output](#a-strip-on-each-output) |
| Several data wires, and at least one strip that lights several places | [A mix of both](#a-mix-of-both) |
| Several boards, an RGBW strip, a grid of LEDs or a USB cable in place of Wi-Fi | One of the three above, then [Other setups](#other-setups) |

### Words this guide uses

| Word | What it means |
|---|---|
| **Firmware** | The program that runs on the board. Putting it on the board is called flashing |
| **LED controller** | MESH's name for a board that drives LEDs. Each one has its own box on Lighting > LED Controllers |
| **Output** | One data pin on the board, with a strip wired to it |
| **GPIO** | The number of a pin on the board |
| **Segment** | A run of LEDs that WLED treats as one light, such as your marquee |
| **Light** | Anything MESH colours on its own, such as a button or a marquee. On WLED, a light is usually one segment |
| **Preset** | A look you save in WLED, with a number from 1 to 250 |

## What you need

- **A board** that WLED supports. See [Choosing a board](#choosing-a-board).
- **An addressable LED strip,** on which each LED can show its own colour. The common one is the
  WS2812B. WLED lists the others on its
  [compatible LED strips](https://kno.wled.ge/basics/compatible-led-strips/) page.
- **A power supply** for the strip, with the same voltage as the strip. See [Power](#power).
- **A USB cable** that carries data. Some only charge, and your computer can't see the board through
  them.
- **A fuse** for the strip's power. See [Power](#power).
- **A level shifter** for a 5 V strip, which WLED highly recommends. See
  [The data wire](#the-data-wire).

### Choosing a board

Please pick an original **ESP32** if you are buying one. WLED supports it the most widely, it has the
most outputs, and it is the only one with a WLED build for a network cable.

| Board | Outputs | Segments | Network cable | Pick it if |
|---|---|---|:---:|---|
| **ESP32** | Up to 16 | 32, or 64 with PSRAM | ✓ | You want the safe choice |
| **ESP32-S3** | Up to 12 | 32, or 64 with PSRAM | | You want a newer board for several strips |
| **ESP32-C3** | Up to 2 | 32 | | You have one or two strips and want a small board |
| **ESP32-S2** | Up to 12 | 32 | | You already have one |
| **ESP8266** | Up to 3 | 16 | | You already have one, and it has few lights |

PSRAM is extra memory that some boards have. The seller lists it.

**Count your lights before you choose.** Each one usually needs a segment of its own. A two-player
panel with ten lit buttons for each player needs 20, which is more than an ESP8266 holds.

**A network cable is steadier than Wi-Fi.** The WT32-ETH01, the ESP32-POE and some QuinLED boards
have a socket for one.

## Wiring

Please turn the power off before you change any wiring, and ask someone qualified about anything on
the mains side of a power supply.

### Power

LED strips need far more current than the board can give them. WLED counts 55 mA for each LED of a
common 5 V strip at full white, so 100 LEDs need about 5.5 A.

- **Give the strip its own supply.** WLED's advice is to take no more than 1 A from the board's own
  5 V pin.
- **Match the voltage.** A 12 V supply can destroy a 5 V strip.
- **Join the grounds.** Connect the supply's negative wire to the strip and to the board's GND pin.
  If you have several supplies, join all their grounds, but never their positive wires.
- **Feed a long strip at several points.** The far end turns dim or yellow at full white if it is
  short of power.
- **Fit a fuse.** WLED's own wiring diagrams state that fuses aren't optional. Put it on the supply's
  positive wire, close to the supply. It must be rated for no more than your wire can carry and your
  supply can give. If you have several strips, WLED recommends a fuse for each one.
- **Use wire that is thick enough.** Thin wire gets hot and can start a fire. WLED links to a
  [power, wire and fuse calculator](https://wled-calculator.github.io/).
- **Power the board from USB,** as the drawings in this guide do, or from a 5 V supply through its
  5 V pin. Please don't connect both at once, unless the board's manufacturer tells you it is safe.

WLED works out the supply you need on its LED & Hardware page, once you have typed how many LEDs you
have.

### The data wire

- **Connect it to the start of the strip.** The arrows printed on a strip point away from the board.
- **Keep it short.** WLED's advice is half a metre or less where you can, and never more than 10 metres.
- **Add a level shifter.** The board sends data at 3.3 V, and a 5 V strip is made for a higher voltage.
  A short wire can work without one, but the first LEDs may flicker or show random colours. It needs
  5 V and GND of its own. The [Adafruit Pixel Shifter](https://www.adafruit.com/product/6066) is one
  made for LED strips, and it has screw terminals.
- **Note the GPIO number** of the pin you use, as WLED asks for it. On an ESP8266 D1 mini, the D
  numbers printed on the board aren't the GPIO numbers. D4 is GPIO 2, for example.
- **On an ESP32 with PSRAM,** GPIO 16 and 17 aren't free, as its memory uses them. Use others, such as
  18 and 19.

WLED has [wiring diagrams](https://kno.wled.ge/basics/wiring-guides/) for other strips and supplies.

## Install WLED

### Put WLED on the board

1. Plug the board into your computer.
2. Open [install.wled.me](https://install.wled.me) in Chrome or Edge on a desktop or laptop.
3. Choose the newest release, then the build for your board from the table below.
4. Press **Install**, and pick the board's port. On Windows, it is COM and a number.
5. Wait until it finishes before you unplug the board.

| Your board | Mode | Build |
|---|---|---|
| A common ESP32 | Basic | Plain |
| An ESP32 with a network socket | Basic | Ethernet |
| An ESP32 with PSRAM, such as an ESP32 Wrover | Advanced, with Memory on PSRAM (ESP32 Wrover) | Plain |
| An ESP32-S3 | Advanced, with its flash size and memory | Plain |
| An ESP32-S2 or ESP32-C3 | Basic for 4 MB of flash, or Advanced with its flash size | Plain |
| An ESP8266 with 4 MB of flash, such as a NodeMCU or D1 mini | Basic | Plain |
| An ESP8266 with 1 MB or 2 MB of flash | Advanced, with its flash size | Plain |

The board's seller lists its flash size and memory. You don't need the Audioreactive build, as MESH
sends the colours itself.

**If you don't see a port,** try another USB cable first. Then install the driver for the board's USB
chip, which is usually a CP2102 or a CH34x. WLED's install page links to both.

### Join your Wi-Fi

The installer may offer to put the board on your Wi-Fi. If it doesn't:

1. On your phone or laptop, join the Wi-Fi network named **WLED-AP**. Its password is **wled1234**.
2. Open **http://4.3.2.1** in a browser.
3. Go to **Config > WiFi & Network**. Press **Scan**, pick your network, type its password and press
   **Save**.
4. Put your phone or laptop back on your own network.

These boards use 2.4 GHz Wi-Fi, so pick that network if your router has two.

**For a network cable,** set **Ethernet Type** to your board on the same page.

**On an ESP8266,** tick **Disable WiFi sleep** there too. WLED advises it for connection problems, and
it is already on for an ESP32.

### Keep WLED up to date

WLED's developers fix security problems and other faults in new releases, so please check for one when
you first set up your board and every so often after that. MESH doesn't check your WLED version, tell
you about a new one or install it.

1. In WLED, go to **Config > Security & Updates**. The version you have is at the bottom of the page.
2. Press **Backup presets** and **Backup configuration**, and keep both files.
3. Press **Update WLED**. The page shows the version you have and the latest release.
4. If the latest one is newer, press **Auto update**. If your WLED doesn't have that button, download
   the file for your board from [WLED's releases](https://github.com/wled/WLED/releases) and upload it
   on the same page.

Each release's notes list what it fixes, and anything to do before you update.

### Keep its address the same

MESH finds the controller by its IP address, such as 192.168.1.50. Your router can give it a new one
after a power cut, so please fix it in one of these ways.

- **On your router,** reserve the address for the board. This is the best way. Routers call it a DHCP
  reservation or a static lease.
- **In WLED,** type a **Static IP**, a **Static gateway** and a **Static subnet mask** under your
  network on Config > WiFi & Network. The gateway is usually your router's address, and the mask is
  usually 255.255.255.0. Pick an address outside the range your router gives out.

MESH also takes WLED's name in place of a number, such as `wled-marquee.local`. The name is **mDNS
address** on the same page. Please don't leave it blank, as MESH's scan needs it.

## Set up the LEDs in WLED

WLED numbers its LEDs in one long run that starts at **0**. A strip of 60 LEDs is 0 to 59. If you have
several strips, each one carries on from the last.

A segment has a **Start LED** and a **Stop LED**. The Stop LED is the first one after the segment, so
Start 0 and Stop 30 is LEDs 0 to 29.

### Settings to check first

**On Config > LED & Hardware**

- **Maximum PSU Current** starts at 850 mA, which makes a long strip dim, or leaves it dark. Type your
  supply's rating, such as 6000 for 6 A.
- **The LED type** must match your strip. A WS2812B is **WS281x RGB**, and an SK6812 RGBW is
  **SK6812/WS2814 RGBW**.
- **The order of its colours** is set in Color Order. Most WS2812B strips use GRB. Change it if red
  shows as green.

**On Config > Sync Interfaces, under Realtime**

These are all WLED's own defaults, so only check them if you have changed something.

| Setting | Value | What happens otherwise |
|---|---|---|
| **Receive UDP realtime** | On | MESH can't light it over DDP or E1.31 |
| **Use main segment only** | Off | Most of your lights stay dark |
| **Timeout** | 2500 ms | Under about 1200 ms, your lights drop out about once a second |
| **DMX start address** | 1 | Your lights can land on the wrong LEDs |
| **Realtime LED offset** | 0 | Every light moves along the strip |

**Force max brightness** is your choice. With it off, WLED's own brightness slider dims MESH's
colours.

### One strip in several parts

This example is a strip of 60 LEDs. The first 30 light the marquee. The strip then runs down to the
front of the control panel, and lights Player 2's side and then Player 1's.

![Wiring for one strip in several parts.](manual/images/drawing-wled-one-strip-wiring.png)

![One strip in several parts, on the cabinet.](manual/images/drawing-wled-one-strip-layout.png)

You can cut the strip at a corner and join it again with three wires, for +5 V, GND and data. It is
still one strip to WLED.

1. On **Config > LED & Hardware**, set the output's type, its **GPIO** and a **Length** of 60. Press
   **Save**.
2. On the **Segments** tab, open Segment 0. Set its Start LED to 0 and its Stop LED to 30, and name it
   Marquee.
3. Press **Add segment** for each of the others, and use the numbers below.
4. [Save a preset](#save-your-segments).

| Segment | Start LED | Stop LED | In MESH, Start | In MESH, LED Count |
|---|---|---|---|---|
| Marquee | 0 | 30 | 0 | 30 |
| Player 2 Edge | 30 | 45 | 30 | 15 |
| Player 1 Edge | 45 | 60 | 45 | 15 |

Leave **Grouping** at 1 and **Spacing** at 0. A strip behind a row of buttons divides in the same way,
with a segment for each button.

### A strip on each output

This example has three strips, each on a pin of its own. They light the marquee, the space under the
panel and the coin door.

![Wiring for a strip on each output.](manual/images/drawing-wled-separate-strips-wiring.png)

![A strip on each output, on the cabinet.](manual/images/drawing-wled-separate-strips-layout.png)

1. On **Config > LED & Hardware**, set the first output. Press **+** to add one for each other strip,
   and give each its type, **GPIO** and **Length**.
2. Leave **Start** as WLED fills it in, and **Custom bus start indices** off.
3. Tick **Make a segment for each output**, and press **Save**.
4. On the **Segments** tab, press **Reset segments**. Each strip becomes a segment. Name each one.
5. [Save a preset](#save-your-segments).

| Output | Segment | Length | In MESH, Start | In MESH, LED Count |
|---|---|---|---|---|
| 1 | Marquee | 30 | 0 | 30 |
| 2 | Under Panel | 20 | 30 | 20 |
| 3 | Coin Door | 10 | 50 | 10 |

The coin door starts at 50, as WLED counts through all three strips.

**Config > Pin Info** shows what each pin is used for, if you aren't sure which are free.

### A mix of both

This example has two outputs. The first is a strip of 40 LEDs, for the marquee and a ring round each
speaker. The second is a strip of 20 under the panel.

![Wiring for a mix of both.](manual/images/drawing-wled-mix-wiring.png)

![A mix of both, on the cabinet.](manual/images/drawing-wled-mix-layout.png)

1. Set both outputs as in [A strip on each output](#a-strip-on-each-output), with a **Length** of 40
   and 20. Tick **Make a segment for each output**, and press **Save**.
2. On the **Segments** tab, press **Reset segments**.
3. Change Segment 0's Stop LED to 24, and name it Marquee. Name Segment 1 Under Panel.
4. Press **Add segment** for each speaker, and use the numbers below.
5. [Save a preset](#save-your-segments).

| Segment | Name | Start LED | Stop LED | In MESH, Start | In MESH, LED Count |
|---|---|---|---|---|---|
| 0 | Marquee | 0 | 24 | 0 | 24 |
| 1 | Under Panel | 40 | 60 | 40 | 20 |
| 2 | Right Speaker | 24 | 32 | 24 | 8 |
| 3 | Left Speaker | 32 | 40 | 32 | 8 |

The segments don't have to be in the strip's order. Set your outputs first, as a change to them can
make WLED build its segments again.

### Save your segments

WLED forgets your segments when it restarts, unless a preset brings them back.

1. On the **Presets** tab, press **+ Preset** and name it.
2. Leave **Use current state** and **Save segment bounds** on, and **Checked segments only** off.
3. Tick **Apply at boot**, and press **Save**.

## Add it to MESH

1. Go to **Lighting > LED Controllers** and press **Scan LED Controllers**. Leave your controller
   ticked, and press **Add Selected**.
2. Check the connection in its box. **DDP** suits most strips. If it is on **Network** and the box
   offers **Switch to DDP**, press that.
3. Press **Edit Lights**. The scan adds a light for each segment. Check that each one has a **Start**
   and an **LED Count**, and press **Query Device** if any are missing.
4. Press **Identify Lights**, which flashes each light in turn.
5. Choose the **Control** for each light that is on a button or another control. Leave it blank for a
   marquee, underglow or a speaker.
6. Choose **Reacts To**. A light follows one player's game events, or those of **Any Player**.
7. Press **Save Lights**.

A light with no control rests on white in a game. You can change that on Lighting > Effect Stacks,
under Default Other.

**If the scan doesn't find it,** pick **WLED Generic (ESP32/ESP8266)** in Manufacturer / Model and
press **+ Add This Model**. Type its address in **IP Address** and press Enter, and MESH reads its
segments. A scan only finds controllers on the same network as MESH.

**If you change your segments later,** clear each changed light's Start and LED Count in Edit Lights,
press **Query Device**, then press **Save Lights**. Query Device doesn't replace numbers you already
have.

**If nothing lights in a game,** check Settings > Hardware Control. **Lights the LED Controllers** must
be on a choice that has MESH in it.

### Choose what your lights do

| You want | Go to |
|---|---|
| A game's own colours on your buttons | Control Panel > Game Controls & Colours |
| Lights that flash as you fire, or drain with your ammo | Lighting > Effect Stacks |
| To make or change an animation | Lighting > Animations |
| What your lights do between games | Lighting > Settings |

**If a button has a game colour,** it shows that colour alone, so no flash or other event shows on it.
To have them play over the colour, set Game Colour Position to **Under Effect Stacks** on Lighting >
Settings.

An LED Count lets MESH draw inside a light. Ammo can drain along it, and a rainbow can move through
it. Without one, the whole light is one colour at a time.

### Which connection to use

| Connection | What it suits | What to know |
|---|---|---|
| **DDP** | Most strips | Every LED is exact at any length. There is nothing to turn on in WLED |
| **Network** | A few short lights | WLED's own look comes back exactly after a game. It is slower, and every light needs a segment |
| **E1.31** | A controller that another program, such as xLights, drives too | WLED's settings have to match MESH's. See [E1.31](#e131) |
| **Serial** | A controller with no network | It needs a USB cable to the computer. See [A USB cable](#a-usb-cable) |

MESH can also light WLED over **Art-Net**, but each light is one LED and nothing moves inside it. It is
only worth using if something else needs WLED on Art-Net.

**How many LEDs are exact on Network.** A solid colour is exact at any length. A pattern with a
different colour on every LED, such as a rainbow, is exact up to these numbers. Past them,
neighbouring LEDs share a colour.

| Board | Exact LEDs in a segment |
|---|---|
| ESP8266 | About 240 |
| ESP32-S2 | About 650 |
| ESP32 | About 900 |

WLED, in LED Controllers, has every setting of each connection.

### When a game ends

- **On DDP, E1.31 and Serial,** WLED goes back to its own lighting 2.5 seconds after MESH stops. While
  MESH is lighting it, an LED that isn't part of any light stays dark.
- **On Network,** MESH puts each light back as it was, about a second after it stops.
- **To choose the look yourself,** save it as a preset in WLED and type its number in **Control
  Handover** in the controller's box. MESH turns that preset on as it releases the lights. It does
  this over your network, so for a controller on Serial, type its IP Address while the box is on
  Network, then change to Serial.

## Other setups

### Several boards or a long run

Add each board to MESH as an LED controller of its own. Each one numbers its LEDs from 0.

WLED warns that more than 800 LEDs on one output can bring lag, so please divide a longer run over
several outputs, or over two boards.

### RGBW strips

1. Set the output to your strip's own type, such as **SK6812/WS2814 RGBW**.
2. Set **Auto-calculate W channel from RGB** to **None** or **Dual**, so that WLED doesn't replace the
   white MESH sends.
3. In MESH, press **Query Device** in Edit Lights and check that each light's **Type** is RGBW.

### A grid of LEDs

Set it up on **Config > 2D Configuration**, and leave **Respect LED Maps** on. MESH lights a grid as one
long run of LEDs, so an animation follows the run and doesn't draw a picture.

### A USB cable

Choose **Serial** in the controller's box, then its **COM Port**. Type how many LEDs the board has
altogether in **Total LEDs**.

**Baud** must match **Baud rate** in WLED, on Config > Sync Interfaces. Both start at 115200, which is
about 37 updates a second for 100 LEDs, and fewer for more. A higher number on both is faster, if your
board can take it.

### E1.31

In WLED, go to **Config > Sync Interfaces**.

1. Set **Type** to E1.31 (sACN), and leave **Multicast** off.
2. Set **Start universe** to 1 and **DMX start address** to 1, or to what your other program uses.
3. Set **DMX mode** to Multi RGB, or to Multi RGBW if any of your strips are RGBW.
4. Press **Save**, and restart the board.

In MESH, choose **E1.31** in the controller's box. Type the same numbers in **Start Universe** and
**DMX Address**, or leave them blank for 1. The status line names the DMX mode WLED needs.

A universe holds 170 RGB LEDs, or 128 RGBW ones. WLED reads 9 universes on an ESP8266, 12 on an ESP32
and 20 on an ESP32 with the Ethernet build. Any LEDs past them stay dark, so use DDP for a strip that
long.

## If something isn't right

### Nothing lights

1. Close MESH and turn the strip on from WLED's own page. If it stays dark, check the power, the
   **GPIO**, the **Length** and the arrows on the strip.
2. In MESH, check that the controller is turned on, and press **Test** in its box. The dot goes green if
   it answers.
3. Check that each light has a Start and an LED Count in Edit Lights.
4. Leave **Port** blank.
5. Check **Lights the LED Controllers** on Settings > Hardware Control.

Diagnostics > Device Monitor shows what MESH is sending.

### The colours are wrong

| What you see | What to do |
|---|---|
| Red shows as green or blue | Change the strip's Color Order in WLED |
| A long strip is dim, or goes dark on bright colours | Raise **Maximum PSU Current** to your supply's rating |
| Everything is dim | Raise WLED's brightness, or tick **Force max brightness** |
| White looks wrong on an RGBW strip | See [RGBW strips](#rgbw-strips) |
| A rainbow is in blocks | The segment is too long for Network. Use DDP |
| The far end is yellow or dim at full white | Connect the power at more points |
| Colours shift along the strip on E1.31 | Set **DMX mode** to the one MESH's status line names |

### The wrong LEDs light

| What you see | What to do |
|---|---|
| Every light is moved along | Check **DMX start address** is 1 and **Realtime LED offset** is 0 |
| Only part of the strip lights | Turn **Use main segment only** off |
| A second strip lights in the wrong place | Its Start counts from the first strip, so it isn't 0 |
| The segments are gone after a restart | [Save a preset](#save-your-segments) with **Apply at boot** on |

### It flickers or lags

| What you see | What to do |
|---|---|
| The first LEDs flicker | Shorten the data wire, or add a level shifter |
| Lights drop out about once a second | Set **Timeout** back to 2500 |
| It stutters | Check **Signal strength** under WLED's **Info**, then move the board or use a network cable |
| A long strip is slow | Use DDP, with no more than 800 LEDs on an output |
| WLED's own effects fight with MESH | Stop any other program, WLED timer or second WLED that controls this one |

## WLED's own pages

| Page | Where |
|---|---|
| Getting started | [kno.wled.ge](https://kno.wled.ge/basics/getting-started/) |
| The boards it supports | [Compatible hardware](https://kno.wled.ge/basics/compatible-hardware/) |
| Common mistakes | [Top 5 mistakes](https://kno.wled.ge/basics/top5_mistakes/) |
| Several strips on one board | [Multi-strip](https://kno.wled.ge/features/multi-strip/) |
| Segments | [Segments](https://kno.wled.ge/features/segments/) |
| Presets | [Presets](https://kno.wled.ge/features/presets/) |
| Downloads | [WLED's releases](https://github.com/wled/WLED/releases) |
