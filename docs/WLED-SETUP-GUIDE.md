# WLED Setup Guide

*MESH v1.0.1, January 2027*  
*Author: Jacob Simpson (DJ GLiTCH)*  
*Copyright 2026 Jacob Simpson*

**Mode: Basic and Advanced.**

This guide takes you from a new board to LED strips that MESH lights as you play, such as one that
runs round your cabinet. It covers what to buy, how to wire it, how to set up WLED and how to add it
to MESH. You don't need to have used WLED before.

WLED is free firmware for small Wi-Fi boards that control addressable LED strips. MESH sends it
colours over your network, so a strip can show a game's colours, flash as you fire, drain with your
ammo or play an animation. It can light arcade buttons too, if they have the right LEDs inside. See
[Lighting your buttons with WLED](#lighting-your-buttons-with-wled).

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
- [Set up your strips in WLED](#set-up-your-strips-in-wled)
  - [One strip as one light](#one-strip-as-one-light)
  - [One strip in several parts](#one-strip-in-several-parts)
  - [A strip on each output](#a-strip-on-each-output)
  - [A mix of both](#a-mix-of-both)
  - [Save your segments](#save-your-segments)
  - [If you have changed WLED's settings](#if-you-have-changed-wleds-settings)
- [Add it to MESH](#add-it-to-mesh)
  - [Choose what your strips do](#choose-what-your-strips-do)
  - [Which connection to use](#which-connection-to-use)
  - [When a game ends](#when-a-game-ends)
- [Lighting your buttons with WLED](#lighting-your-buttons-with-wled)
  - [Add each button to MESH](#add-each-button-to-mesh)
  - [When each button needs a segment](#when-each-button-needs-a-segment)
  - [Your buttons' colours](#your-buttons-colours)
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
3. [Tell WLED about your strip](#set-up-your-strips-in-wled), and divide it into parts if you want them
   to light separately.
4. In MESH, press **Scan LED Controllers** on Lighting > LED Controllers, and
   [add what it finds](#add-it-to-mesh).
5. Press **Identify Lights** to check each light, then choose what it does in a game.

### Which setup is yours

| Your LEDs | Follow |
|---|---|
| One strip that lights up as a whole, such as one round your cabinet | [One strip as one light](#one-strip-as-one-light) |
| One strip with parts that light separately, such as each side of your cabinet | [One strip in several parts](#one-strip-in-several-parts) |
| Several strips, each with a data wire of its own | [A strip on each output](#a-strip-on-each-output) |
| Several strips, and at least one is in several parts | [A mix of both](#a-mix-of-both) |
| Arcade buttons with addressable (ARGB) LEDs inside | [Lighting your buttons with WLED](#lighting-your-buttons-with-wled) |
| Several boards, an RGBW strip, a grid of LEDs or a USB cable in place of Wi-Fi | One of the setups above, then [Other setups](#other-setups) |

### Words this guide uses

| Word | What it means |
|---|---|
| **Firmware** | The program that runs on the board. Putting it on the board is called flashing |
| **LED controller** | MESH's name for a board that drives LEDs. Each one has its own box on Lighting > LED Controllers |
| **Addressable** | Each LED can show its own colour. Shops often call these ARGB LEDs |
| **Output** | One data pin on the board, with a strip wired to it |
| **GPIO** | The number of a pin on the board |
| **Segment** | A part of a strip that WLED treats as one light, such as the left side of your cabinet. A strip starts as one segment |
| **Light** | Anything MESH colours on its own. On a strip, a light is usually one segment |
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
most outputs, and it is the only one with a WLED build for a network cable. The table starts with the
best choice, and **Recommended** marks the boards worth buying new.

**MESH's guides aren't endorsements.** Please research any product they mention before you buy it, and
don't assume that it will work with your setup.

| Rank | Board | Recommended | Outputs | Segments | Network cable | Pick it if |
|:---:|---|:---:|---|---|:---:|---|
| 1 | **ESP32** | ✓ | Up to 16 | 32, or 64 with PSRAM | ✓ | You want the safe choice |
| 2 | **ESP32-S3** | ✓ | Up to 12 | 32, or 64 with PSRAM | | You want a newer board for several strips |
| 3 | **ESP32-C3** | ✓ | Up to 2 | 32 | | You have one or two strips and want a small board |
| 4 | **ESP32-S2** | | Up to 12 | 32 | | You already have one |
| 5 | **ESP8266** | | Up to 3 | 16 | | You already have one, for a few short strips |

PSRAM is extra memory that some boards have. The seller lists it.

**Any of these has enough segments for most cabinets.** A strip needs one for each part that lights
separately, and the one round the cabinet in this guide has three.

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
  short of power. Connect a strip that runs round a cabinet at both ends.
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
   **Save & Connect**.
4. Put your phone or laptop back on your own network.

![WLED's Wi-Fi settings.](manual/images/page-wled-wifi.png)

**To open WLED from then on,** type its address in a browser on the same network. Your router lists the
board under a name that starts with **wled-**, with its address beside it. The first time you open it,
WLED asks to share details of your hardware with its developers. That is your choice, and MESH works
either way.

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

MESH also takes WLED's name in place of a number, such as `wled-cabinet.local`. The name is **mDNS
address** on the same page. Please don't leave it blank, as MESH's scan needs it.

![A fixed address and a name in WLED.](manual/images/page-wled-address.png)

## Set up your strips in WLED

WLED numbers its LEDs in one long run that starts at **0**. A strip of 120 LEDs is 0 to 119. If you
have several strips, each one carries on from the last.

### One strip as one light

This is the simplest setup. The example is a strip of 120 LEDs that runs up one
side of the cabinet, across the top and down the other side. At 30 LEDs a metre, that is 4 metres.

![Wiring for one strip as one light.](manual/images/drawing-wled-one-strip-wiring.png)

![One strip as one light, round the cabinet.](manual/images/drawing-wled-one-strip-layout.png)

The wiring drawing has power at the start of the strip. Connect it at the far end too, as the strip is
long.

1. In WLED, go to **Config > LED & Hardware**.
2. Type your supply's rating in **Maximum PSU Current**, such as 8000 for 8 A. It starts at 850 mA,
   which makes a long strip dim, or leaves it dark.
3. Under LED outputs, choose your strip's type. A WS2812B is **WS281x RGB**, and an SK6812 RGBW is
   **SK6812/WS2814 RGBW**.
4. Type how many LEDs the strip has in **Length**, and choose the pin its data wire is on in **Data
   GPIO**.
5. Press **Save**.

![An output for a strip of 120 LEDs in WLED.](manual/images/page-wled-leds.png)

**If red shows as green,** change the strip's Color Order. Most WS2812B strips use GRB.

That is all WLED needs. It treats the whole strip as one segment, and sets that up again each time it
starts. Go to [Add it to MESH](#add-it-to-mesh), where the scan adds the strip as one light with a
**Start** of 0 and an **LED Count** of 120.

### One strip in several parts

Divide the strip if you want its parts to light separately. This example is the same strip with the
same wiring. Its left side can follow Player 1, its right side can follow Player 2, and its top can
follow both.

![Wiring for one strip in several parts.](manual/images/drawing-wled-one-strip-parts-wiring.png)

![One strip in several parts, round the cabinet.](manual/images/drawing-wled-one-strip-parts-layout.png)

Each part is a segment, with a **Start LED** and a **Stop LED**. The Stop LED is the first one after
the segment, so Start 0 and Stop 50 is LEDs 0 to 49.

1. Set the strip up as in [One strip as one light](#one-strip-as-one-light).
2. On the **Segments** tab, press the arrow on Segment 0 to open it. Set its Stop LED to 50. Press the
   pencil and type Left Side, then press the tick.
3. Press **Add segment** for each other part. Type its name and the numbers below, then press its tick.
4. [Save a preset](#save-your-segments), or WLED forgets the parts when it restarts.

| Segment | Start LED | Stop LED | In MESH, Start | In MESH, LED Count |
|---|---|---|---|---|
| Left Side | 0 | 50 | 0 | 50 |
| Top | 50 | 70 | 50 | 20 |
| Right Side | 70 | 120 | 70 | 50 |

![Three segments on WLED's Segments tab.](manual/images/page-wled-segments.png)

Leave **Grouping** at 1 and **Spacing** at 0. You can cut a strip at a corner and join it again with
three wires, for +5 V, GND and data. It is still one strip to WLED.

**An effect that moves along a strip follows its wiring.** This strip is wired in one continuous run, up
the left side and down the right side. The same effect therefore travels up one side and down the other,
and an ammo bar fills from the bottom on the left and from the top on the right.

**MESH will soon let you reverse a segment,** so that effects travel the same way on both sides. Until
then, WLED can reverse a strip that has an output to itself, with **Reversed** on that output.

### A strip on each output

This example has three strips, each on a pin of its own. They light the marquee, the space under the
panel and the coin door.

![Wiring for a strip on each output.](manual/images/drawing-wled-separate-strips-wiring.png)

![A strip on each output, on the cabinet.](manual/images/drawing-wled-separate-strips-layout.png)

1. On **Config > LED & Hardware**, set the first output. Press **+** to add one for each other strip,
   and give each its type, **Data GPIO** and **Length**.
2. Leave **Start** as WLED fills it in, and **Custom bus start indices** off.
3. Tick **Make a segment for each output**, and press **Save**.
4. On the **Segments** tab, press **Reset segments**. Each strip becomes a segment. Name each one, and
   press its tick.
5. [Save a preset](#save-your-segments).

![The last of three outputs in WLED.](manual/images/page-wled-outputs.png)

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
3. Change Segment 0's Stop LED to 24, and name it Marquee. Name Segment 1 Under Panel. Press the tick
   on each one.
4. Press **Add segment** for each speaker. Use the numbers below, and press its tick.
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

WLED forgets your segments when it restarts, unless a preset brings them back. You don't need one for a
strip that is one light.

1. On the **Presets** tab, press **+ Preset** and name it.
2. Leave **Use current state** and **Save segment bounds** on, and **Checked segments only** off.
3. Tick **Apply at boot**, and press **Save**.

![A preset that WLED applies as it starts.](manual/images/page-wled-preset.png)

### If you have changed WLED's settings

MESH works with WLED's own defaults for these, so only check them if you have changed something. They
are on **Config > Sync Interfaces**, under Realtime.

| Setting | Value | What happens otherwise |
|---|---|---|
| **Receive UDP realtime** | On | MESH can't light it over DDP or E1.31 |
| **Use main segment only** | Off | Most of your lights stay dark |
| **Timeout** | 2500 ms | Under about 1200 ms, your lights drop out about once a second |
| **DMX start address** | 1 | Your lights can land on the wrong LEDs |
| **Realtime LED offset** | 0 | Every light moves along the strip |

**Force max brightness** is your choice. With it off, WLED's own brightness slider dims MESH's
colours.

## Add it to MESH

MESH finds your board with a scan of your network, and adds a light for each of its segments.

1. Go to **Lighting > LED Controllers** and press **Scan LED Controllers**. Leave your controller
   ticked, and press **Add Selected**.
2. Check the connection in its box. **DDP** suits most strips. If it is on **Network** and the box
   offers **Switch to DDP**, press that.
3. Press **Edit Lights**. Check that each light has a **Start** and an **LED Count**, and press **Query
   Device** if any are missing.
4. Press **Identify Lights**, which flashes each light in turn.
5. Choose **Reacts To**. A light follows one player's game events, or those of **Any Player**. In the
   example, the left side follows Player 1, the right side Player 2 and the top Any Player.
6. Leave **Control** blank, as it is for a light on a button.
7. Press **Save Lights**.

![The strip round the cabinet, in Edit Lights.](manual/images/edit-lights-wled.png)

A strip rests on white in a game, until an event lights it. You can change that on Lighting > Effect
Stacks, under Default Other.

**If the scan doesn't find it,** pick **WLED Generic (ESP32/ESP8266)** in Manufacturer / Model and
press **+ Add This Model**. Type its address in **IP Address** and press Enter, and MESH reads its
segments. A scan only finds controllers on the same network as MESH.

**If you change your segments later,** clear each changed light's Start and LED Count in Edit Lights,
press **Query Device**, then press **Save Lights**. Query Device doesn't replace numbers you already
have.

**If nothing lights in a game,** check Settings > Hardware Control. **Lights the LED Controllers** must
be on a choice that has MESH in it.

### Choose what your strips do

| You want | Go to |
|---|---|
| A strip that flashes as you fire, or drains with your ammo or life | Lighting > Effect Stacks |
| To make or change an animation | Lighting > Animations |
| One colour or one animation on every strip while you play | Lighting > Settings, under Other Lights |
| What your strips do between games | Lighting > Settings |

An LED Count lets MESH draw inside a light. Ammo can drain along it, and a rainbow can move through
it. Without one, the whole light is one colour at a time.

MESH has an **Ammo Bar** and a **Life Bar** ready for a strip. Each one shortens and turns from green to
red as the value runs down.

### Which connection to use

| Connection | What it suits | What to know |
|---|---|---|
| **DDP** | Most strips | Every LED is exact at any length. There is nothing to turn on in WLED |
| **Network** | A few short strips | WLED's own look comes back exactly after a game. It is slower, and every light needs a segment |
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

## Lighting your buttons with WLED

WLED suits light strips best, but it can light arcade buttons if each one has an **addressable LED**
inside. Their data wires join in a chain, from one button to the next, and WLED treats the whole chain
as one strip.

**Most lit arcade buttons aren't like this.** A button with a plain LED, or an RGB LED with a wire for
each colour, needs an LED controller made for buttons, such as a PacLED64. See
Choosing an LED Controller.

### Add each button to MESH

On **DDP**, a button doesn't need a segment in WLED. MESH lights each one by its own Start and LED
Count, so WLED can keep the whole chain as one segment.

1. Wire the chain to an output of its own. Set it up as in
   [One strip as one light](#one-strip-as-one-light), with the number of LEDs in the chain as its
   **Length**.
2. [Add the controller to MESH](#add-it-to-mesh), and check that it is on **DDP**.
3. In **Edit Lights**, the scan has added the chain as one light. Change that one to your first button,
   with its own name, Start and LED Count.
4. Press **+ Add Segment** for each other button. Type its name, **Start** and **LED Count**. MESH fills
   in the Segment number, and WLED doesn't need to have it.
5. Press **Save Lights**, then **Map Lights to Controls**. MESH lights each button in turn, and you
   press the one that is on.

This example is eight buttons with one LED in each.

| Light | Start | LED Count |
|---|---|---|
| Button 1 | 0 | 1 |
| Button 2 | 1 | 1 |
| Button 3 | 2 | 1 |
| And so on, up to Button 8 | 7 | 1 |

![Eight buttons in Edit Lights.](manual/images/edit-lights-wled-buttons.png)

**If a button has several LEDs,** count them all. With four in each, the buttons start at 0, 4, 8 and
12, and each has an LED Count of 4.

**If the board has strips as well,** the chain's numbers carry on from them. With a strip of 120 LEDs on
output 1 and the buttons on output 2, Button 1 starts at 120.

### When each button needs a segment

On **Network**, MESH lights each button by its segment, so each one needs a segment of its own in WLED
and a [preset](#save-your-segments) to keep them. [Choosing a board](#choosing-a-board) lists how many
segments each board holds. DDP is the better choice for a panel of buttons.

### Your buttons' colours

A button shows a game's own colours once it has a **Control**. To see or change them, go to Control
Panel > Game Controls & Colours.

**If a button has a game colour,** it shows that colour alone, so no flash or other event shows on it.
To have them play over the colour, set Game Colour Position to **Under Effect Stacks** on Lighting >
Settings.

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
   **Data GPIO**, the **Length** and the arrows on the strip.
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
| A button lights the one beside it | Count its Start again from 0, with every LED before it |
| An effect travels the wrong way along a strip | It follows the strip's wiring. See [One strip in several parts](#one-strip-in-several-parts) |
| The segments are gone after a restart, or don't change | Press each one's tick, then [save a preset](#save-your-segments) with **Apply at boot** on |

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
