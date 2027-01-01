# MESH (Modern Emulator State Hub)

[![Licence: MESH End-User Licence](https://img.shields.io/badge/Licence-MESH_End--User_Licence-2F9BFF.svg?labelColor=16181E)](LICENSE.md)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux-9A5CFF.svg?labelColor=16181E)](#what-it-runs-on)
[![Built with](https://img.shields.io/badge/Built%20with-.NET%2010%20%2F%20Avalonia-512BD4.svg?labelColor=16181E&logo=dotnet&logoColor=white)](https://avaloniaui.net)
[![Wiki](https://img.shields.io/badge/Wiki-Read_the_Manual-27AE60.svg?labelColor=16181E&logo=github&logoColor=white)](https://github.com/djGLiTCH/MESH/wiki)
[![Discord](https://img.shields.io/badge/Discord-Join_the_Server-5865F2.svg?labelColor=16181E&logo=discord&logoColor=white)](https://discord.gg/eXpTvEVh8F)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D8V5271HKL)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="imgs/banners/MESH_Banner_Light.png">
    <img src="imgs/banners/MESH_Banner_Dark.png" alt="MESH (Modern Emulator State Hub)" width="1408">
  </picture>
</p>

If you are new to MESH, or would like to know how something works, please visit the
**[MESH wiki](https://github.com/djGLiTCH/MESH/wiki)**. It is the full user manual, and it explains every
page and setting in MESH. [Quick Setup](https://github.com/djGLiTCH/MESH/wiki/Quick-Setup) is the best place
to start, as it takes you from a download to a working game in a few steps.

MESH (Modern Emulator State Hub) makes your arcade cabinet react to the games you play. As a game
runs, MESH reads what happens in it, such as a shot fired, a hit taken or a credit added. It turns
each one into recoil, rumble, force feedback, reactive lighting and displays on the devices
you have.

MESH works with MAME, TeknoParrot, DemulShooter, U-Shoot and the other emulators and games that
report what happens in them. Before a game starts, MESH lights your controls in that game's own
panel colours as your frontend picks it. It drives every device itself, with no vendor drivers to
install, and it can also run the output hooker programs you already use. It installs and updates
the MSOP Plugin on every MAME you add, so MAME can report on many more games.

MESH runs on Windows and Linux. You tell it once which emulators and frontend you use and
what your cabinet has, and the Setup Wizard walks you through it. From then on MESH installs,
updates, checks and drives your whole setup from one place.

<table align="left"><tr><td>

[<img src="imgs/videos/mesh-reveal-trailer-thumbnail.jpg" width="370" alt="The MESH Reveal Trailer, with four arcade cabinets lit in colour, one with a steering wheel and a driving seat.">](https://youtu.be/VP63UrgsR3U)

[MESH Reveal Trailer](https://youtu.be/VP63UrgsR3U)

</td></tr></table>
<table align="left"><tr><td>

[<img src="imgs/videos/mesh-showcase-reel-thumbnail.jpg" width="370" alt="The MESH Showcase Reel, with a lightgun, a lit control panel, a driving seat and two arcade cabinets lit in colour.">][showcase-reel]

[MESH Showcase Reel][showcase-reel]

</td></tr></table>
<br clear="both">

Both videos are on YouTube and contain flashing lights.

[showcase-reel]: https://youtu.be/-8NworGVZ94

---

## What MESH drives

MESH speaks to each device itself, with no DLL from its manufacturer. The exceptions are Sinden lightguns
and Pixelcade, which need their own software running too.

| Your devices | What MESH works with |
| :-- | :-- |
| **Lightguns** | RetroShooter, Sinden, OpenFIRE, GUN4IR, Blamcon and others, with recoil, rumble, and the gun's own LEDs and display where it has them |
| **Force feedback devices** | Wheels, pedals, gamepads and joysticks |
| **LED controllers** | GP2040-CE v0.8.0 or newer, Brook x RPEG, GGG LED-Wiz, Pinscape, and Ultimarc's PacLED64, PacDrive, Nano-LED, I-PAC Ultimate I/O, U-HID and Blue-HID |
| **LED strips and smart lights** | WLED, ESPHome, Art-Net and DMX, Adalight, Philips Hue, Nanoleaf and Home Assistant |
| **Marquees** | Pixelcade marquees, with their Pulse lighting |

The user manual explains what MESH can do with each
[lightgun](https://github.com/djGLiTCH/MESH/wiki/The-Peripherals-tab#devices) and each [LED
controller](https://github.com/djGLiTCH/MESH/wiki/LED-Controllers).

## What MESH knows about your games

**Recoil and ammo.** More than 230 lightgun games give MESH their recoil, and more than 120 give
their ammo. They run in MAME, TeknoParrot, U-Shoot, DemulShooter, Dolphin, DuckStation, PCSX2 and
others. [Outputs by Emulator](https://github.com/djGLiTCH/MESH/wiki/Outputs-by-Emulator) lists what each game
gives, racing games included.

**TeknoParrot games.** MESH needs another program to give it a TeknoParrot game's outputs. For racing and
other games, that is OutputBlaster, TeknoParrot's output plugin, and MESH can turn its outputs on for you.
Lightgun games need U-Shoot, which starts the game itself, or DemulShooter, which runs with TeknoParrot.
OutputBlaster works in nine lightgun games too, most of them with fewer outputs. The user manual lists
[what each game needs](https://github.com/djGLiTCH/MESH/wiki/The-Emulators-tab#teknoparrot).

FFBlaster, TeknoParrot's own force feedback, is locked behind a paid subscription and has no public
documentation. For that reason, its compatibility with MESH can't be confirmed, but it should work.

**Real panel colours.** MESH lights your buttons, joysticks, trackballs and other controls in the
colours of the game's own panel, for more than 1,750 MAME games and their clones, and for gun cabinets
in U-Shoot and DemulShooter.

**Real control names.** MESH knows what each control does in about 1,350 MAME games and their clones,
such as Jump or Fire. The [Panel View](https://github.com/djGLiTCH/MESH/wiki/The-Settings-tab#panel-view) shows the names over the
game, on a picture of your own panel. It works whether or not your controls have lights.

**The game you pick.** Frontends such as LaunchBox, BigBox, RetroFE, HyperSpin, Batocera, Recalbox,
ES-DE, RetroBat and Attract-Mode tell MESH the game you pick, once you have [set yours
up](https://github.com/djGLiTCH/MESH/wiki/The-command-line#setting-up-your-frontend).

## MESH and hooker programs

A hooker program turns a game's outputs into commands for your devices. MESH does this itself, with
every device and every game set up in one place. MESH's Native Peripheral Control covers what a hooker
program does, and more, and it's the recommended choice.

If you'd rather keep your existing MAMEhooker INI files, MESH can run them itself as an option, with no
hooker program needed.

Where you need an external hooker program, OutputHooker is the recommended one, and MESH writes its INI
files for you, as it does for MAMEhooker and QMamehook. Each program gets its files in the form it reads. A
few lightguns work in only some of these programs, and MESH's Health Checks names any that yours can't drive.

Hook Of The Reaper reads only part of the MAMEhooker INI format, so MESH gives it per-game files of its own
instead.

Please back up the hooker program's folder first, as MESH writes its files there. [Working with external
hooker programs](https://github.com/djGLiTCH/MESH/wiki/Working-with-external-hooker-programs) explains how to share your
devices between the two.

The [Hooker Program Compatibility
Matrix](https://github.com/djGLiTCH/MESH/wiki/Hooker-Program-Compatibility-Matrix) lists what each program
runs, and the few INI commands that still need a hooker program.

## MESH and the MSOP Plugin

The MSOP Plugin, from the MAME State Output Project, runs inside MAME and reports what happens in
each game it supports, such as ammo, damage and recoil. MESH installs it, keeps it up to date and
turns what it reports into commands for your devices. Games that MAME reports on itself need no
plugin. The plugin and its list of supported games live in the [MSOP
repository](https://github.com/djGLiTCH/MSOP).

## What it runs on

Each release is a native build for each system below, with no .NET to install first. MESH is built on
.NET 10 and Avalonia.

| Your system | Download |
| :-- | :-- |
| Windows, 64-bit | `MESH-win-x64.zip` |
| Windows, 32-bit | `MESH-win-x86.zip` |
| Linux on a 64-bit PC | `MESH-linux-x64.zip` |
| Linux on 64-bit Arm | `MESH-linux-arm64.zip` |
| Linux on 32-bit Arm | `MESH-linux-arm.zip` |

Each has a portable bundle too, with `-portable` in its name. It is everything in one folder with the MSOP
Plugin's downloads, so a cabinet can be set up with no internet connection.

macOS and Windows on Arm have no build yet, and the [Roadmap](docs/ROADMAP.md) shows what is planned. The
user manual's [Platforms](https://github.com/djGLiTCH/MESH/wiki/Updates-storage-and-platforms#platforms) section has what a Linux PC needs.

MESH updates itself, once you agree to a new version. Help > About names the build you have.

## Getting started

1. Download MESH from its [releases page](https://github.com/djGLiTCH/MESH/releases), and unpack it into
   a folder of its own.
2. Start it. The Setup Wizard opens and walks through your emulators, devices, lighting and
   frontend, with the recommended answers already picked.
3. Launch a supported game, and your cabinet reacts.

If you would like help along the way, please visit [Quick Setup](https://github.com/djGLiTCH/MESH/wiki/Quick-Setup)
on the MESH wiki, which takes you through each step.

**For MAME games,** please use standalone MAME, best with the MSOP Plugin. Recoil, rumble and lights that
react as you play need the game's outputs, and RetroArch's cores send none, except for the Flycast core
and Recalbox's `mame0278` core.

## The documents

You can read the User Manual, Basic Mode, Command Line and the Hooker Program Compatibility Matrix on the
[MESH wiki](https://github.com/djGLiTCH/MESH/wiki). Every download also comes with all five documents as
PDFs, with light or dark pages, so that you can read them without an internet connection. To open them,
please go to Help > Manuals. **Open in Browser** beside the User Manual opens it as web pages, with the
Hooker Program Compatibility Matrix among them.

The WLED Setup Guide is newer than MESH v1.0.1, so please read it on the wiki, or download it as a PDF with
[light](docs/WLED-SETUP-GUIDE.pdf) or [dark](docs/WLED-SETUP-GUIDE-dark.pdf) pages.

| Document | What it has |
| :-- | :-- |
| **[User Manual](https://github.com/djGLiTCH/MESH/wiki)** | Every page and setting in MESH, starting with Quick Setup |
| **[Basic Mode](https://github.com/djGLiTCH/MESH/wiki/Appendix-A-Basic-and-Advanced-quick-reference)** | Which controls Basic mode hides on each page |
| **[Command Line](https://github.com/djGLiTCH/MESH/wiki/The-command-line)** | Everything MESH can do from a script, a frontend or a terminal, headless runs on Batocera and Recalbox included |
| **[Hooker Program Compatibility Matrix](https://github.com/djGLiTCH/MESH/wiki/Hooker-Program-Compatibility-Matrix)** | The commands an INI file can hold, and which hooker programs run them |
| **[WLED Setup Guide](https://github.com/djGLiTCH/MESH/wiki/WLED-Setup-Guide)** | How to wire LED strips to a WLED board, set up WLED and add it to MESH |
| **[Roadmap](docs/ROADMAP.md)** | What is planned for MESH next |

---

## Licensing & Third-Party Software

MESH is licensed under the **MESH End-User Licence 1.0**.

The rules in brief:
* **✅ Free for personal use.** You, your household and your guests may use MESH for free on any computers and cabinets you own or control. A friend may set it up for you where nobody is paid, and you may do the same for them.
* **✅ Videos, streams and shows.** Gameplay, reviews and guides that feature MESH may earn money, unless they are made by or for a business to sell or advertise computers, cabinets or drives with MESH on them, paid set-up of MESH or a venue that runs it. Showing your own cabinet at a free event where nobody pays to play is personal use too.
* **❌ No commercial use without a licence.** Any organisation may test MESH once for 30 days. After that it needs a MESH Commercial Licence or the MESH developer's permission by email. A business, a venue or a paid installer that uses MESH commercially needs a MESH Commercial Licence or the MESH developer's written permission. A museum, school, registered charity or non-profit community club may ask for permission by email for non-commercial use, and a supplier may ask for permission as a hardware partner to test and support its own products with MESH.
* **❌ No distribution.** Without a licence from the MESH developer, you may not host, mirror, share, sell or bundle MESH, or pre-install it on a computer, cabinet or drive.
* **❌ No changes to MESH itself.** You may not modify or reverse engineer MESH beyond what the law allows. You may use its editors and settings, and the files you make with them are yours to share.
* **⚠️ Your hardware is your responsibility.** MESH is provided as is. You are responsible for your wiring, power supplies, solenoids, motors and recoil, and for following each manufacturer's instructions.

The data you offer for inclusion in MESH is covered by the [MESH Contributor and Data Terms](CONTRIBUTOR-TERMS.md). To ask about a licence or a permission, email supportmesh at gmail dot com. The rules above are a brief, and [LICENSE.md](LICENSE.md) has the full terms.

Paid for a product or service that came with MESH? Check that the seller holds a MESH Commercial Licence. Every licensed seller and distributor is listed on the [MESH Licensees](https://gist.github.com/djGLiTCH/2b0d21b303edf6545aee5ef2b9d1cb1b) page, which Help > About and the Setup Wizard's closing page show inside MESH. To report MESH sold or bundled without a licence, email supportmesh at gmail dot com.

MESH bundles the permissive open-source components below. Their complete attribution and full licence texts are in `THIRD-PARTY-NOTICES.txt`, which **View Full Third-Party Notices** opens in Help > About > Credits.

MESH keeps that file in the `Licences` folder of its settings folder, with the licence as `LICENCE.txt` and the Contributor and Data Terms as `CONTRIBUTOR-TERMS.txt`. The portable download has its settings folder in the MESH folder.

| Component                                                                       | Purpose                                                               | Licence            |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ------------------ |
| [Avalonia](https://avaloniaui.net) (incl. platform packages)                    | Cross-platform UI framework                                           | MIT                |
| [HidSharp](https://www.zer7.com/software/hidsharp)                              | Cross-platform USB HID, for encoders, LED controllers and USB guns    | Apache-2.0         |
| [Bouncy Castle](https://www.bouncycastle.org)                                   | Cryptography (Philips Hue Entertainment DTLS, ESPHome Noise)          | MIT                |
| [SkiaSharp](https://github.com/mono/SkiaSharp) / Skia                           | 2D rendering (native Skia © Google Inc.)                              | MIT / BSD-3-Clause |
| [HarfBuzzSharp](https://github.com/mono/SkiaSharp) / HarfBuzz                   | Text shaping                                                          | MIT / Old MIT      |
| ANGLE (Windows)                                                                 | OpenGL ES translation layer (© The ANGLE Project Authors)             | BSD-3-Clause       |
| [Inter typeface](https://github.com/rsms/inter)                                 | Bundled UI font                                                       | SIL OFL 1.1        |
| [SDL3](https://www.libsdl.org) (via [SDL3-CS](https://github.com/ppy/SDL3-CS) ) | Game controllers, wheels and force feedback                           | zlib / MIT         |
| CommunityToolkit.Mvvm, System.IO.Ports and other .NET libraries                 | Framework support                                                     | MIT                |

**No vendor driver DLLs are required or bundled.** MESH speaks each device's protocol itself, among them Ultimarc's, GGG LED-Wiz, Pinscape, Brook x RPEG, the GP2040-CE Host Lighting Protocol, Adalight, WLED, DDP, E1.31, ESPHome, Philips Hue, Nanoleaf, Home Assistant, Pixelcade and Art-Net / DMX. Each is implemented from publicly documented wire protocols, and no code from those projects is included.

*Art-Net™ Designed by and Copyright Artistic Licence.*

---

## Share what you make

Community contributions of data are welcome, and none of them needs code. You can offer any of these
that you made or corrected in MESH:

- Game colours and controls, with their names and notes
- Output profiles, peripheral profiles and LED controller profiles
- Panel layouts, effects, lighting animations and combos

Once one is accepted, every copy of MESH picks it up with its next data update, so one person's fix
lights a game right on every cabinet that plays it.

1. Press **Submit for Inclusion** on Settings > MESH > Backup & Restore, or in the Combo Editor for a
   combo. MESH saves what you share as one file, and opens the **Data Submission** form on its GitHub
   page.
2. Attach the file to the form, agree to the terms on it and send it. You need a free GitHub account.

MESH sends nothing by itself, and every submission is reviewed before it joins the official data. The
user manual's [Sharing what you make](https://github.com/djGLiTCH/MESH/wiki/Updates-storage-and-platforms#sharing-what-you-make) section has
each step in full.

---

## Bugs, Features & Contributing

To report a bug, suggest an idea or share data, open the **Issues** tab on GitHub and pick a form.

| Form | Use it for |
| :-- | :-- |
| **Bug Report** | Anything in MESH that doesn't work as it should. Please attach the .zip that **Export MESH Logs and Settings** saves, from Diagnostics > Health Checks |
| **Feature Request** | A new idea or an improvement |
| **Data Submission** | The game colours, controls and profiles you made ([Share what you make](#share-what-you-make)) |
| **Sponsored Feature Request** | A feature or a hardware integration you would like to back with a tip |

MESH takes contributions of data and no pull requests to its code. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to help, and the [MESH Contributor and Data Terms](CONTRIBUTOR-TERMS.md) cover the data you offer.

To ask a question or talk about MESH with other users, join [MESH's Discord server](https://discord.gg/eXpTvEVh8F).

---

## Support MESH

MESH is free for personal use, and it is made by one person, Jacob Simpson (DJ GLiTCH). It has taken a great deal of time to build, and a lot of money spent on lightguns, encoders, LED controllers and other hardware, so that every device MESH supports has been tried with it rather than guessed at. If MESH has brought your cabinet to life, a tip on Ko-fi helps cover that equipment and that time, and keeps MESH free for everyone's personal use. In MESH itself, the tray icon's menu has Donate / Tip too.

In appreciation, supporters receive the [Supporter Edition](#the-supporter-edition), with a few small extras such as a gold MESH, the Supporter Special light show for their cabinet and their name in the credits.

**Sponsoring Features:** If you would like to back a specific feature or hardware integration with a tip, please open a **Sponsored Feature Request** in the GitHub Issues tab first, so that we can talk it through before you tip. A sponsorship is a tip like any other. It promises no feature, fix, date or support, and it changes nothing in MESH's licence.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D8V5271HKL)
[![Discord](https://img.shields.io/badge/Discord-Join_the_Server-5865F2?style=for-the-badge&labelColor=16181E&logo=discord&logoColor=white)](https://discord.gg/eXpTvEVh8F)

---

## The Supporter Edition

The Supporter Edition is MESH with a supporter key added. The key is the MESH developer's thanks to those who tip to support MESH.

Tips fund MESH's development, paying for the hardware and tools MESH is built and tested with, and keep MESH free for personal use.

Every feature works the same in every edition. A key adds some extras, and MESH needs none of them to drive your cabinet.

### How it differs from the Standard Edition

MESH with no key is the Standard Edition, as its footer shows. A supporter key adds these extras.

* MESH wears a gold mark in its title bar, taskbar, tray, footer and Help > About, and a gold banner on Home. Logo Theme on Settings > MESH > Application picks RGB in place of the gold.
* MESH's title and About show Supporter Edition, and the footer names it in gold that shimmers every few seconds.
* Help > About thanks you, by name unless you ask to stay unnamed, with your supporter number, your tier, the date you first supported MESH and the Original Crew and Supplier marks your key carries.
* Your key carries your alias and your name, and Supporter Name on Settings > MESH > Application picks which MESH thanks you by, Alias by default.
* Credits in Help > About names you where you ask to be listed, under your tier, the Original Crew or the suppliers, in every copy of MESH.
* The Starting Up screen shows MESH's mark, welcomes you back by name where your key carries one and thanks you for your support. The Shutting Down screen shows the mark and thanks you again, by name.
* Logo Animation on Settings > MESH > Application plays one of thirteen animations on MESH's mark, and Accent Colour colours a selected row, a chosen option's dot and a tick.
* The first key you add turns the accent Gold and Logo Animation Random, unless you have picked either before.
* Supporter Special, a light show kept for supporters, joins your cabinet's lighting animations. Play Supporter Special in Help > About plays it, and it plays by itself as the key is first added.
* A Pixelcade marquee scrolls MESH SUPPORTER EDITION once every five minutes while your frontend's screensaver plays.
* For this, set In the Screensaver on Settings > Hardware Control > Pixelcade to Attract Playlist or Clock, as it is Blank by default.
* Home never asks whether you would like to support MESH.

The Commercial Edition is MESH with a Commercial key added, for a seller who builds MESH into a product, an installer who sets it up or a venue that runs it under a MESH Commercial Licence.

The Commercial Edition keeps MESH's own mark and colours, and About shows who the copy is licensed to. It brings no gold, thank-you or Supporter Special.

A supporter key leaves MESH's licence for personal use as it is. With both keys MESH is the Supporter Edition, and About shows both.

### How to get it

1. Tip on the MESH developer's Ko-fi page, from Donate / Tip in Help > About or on the tray icon's menu.
2. Your tips add up to your tier, Gold from your first tip, Platinum from a total of A$50 (about US$35) and Diamond from A$100 (about US$70).
3. Once you reach Gold, the MESH developer emails you your supporter key with its file attached. Reaching a higher tier brings a new key, which replaces the one MESH holds.
4. In MESH, choose Add Supporter Key in Help > About, on Supporter Edition or under Support MESH. Copy the key from the email and choose Paste Key, or choose Open Key File for the attached file.
5. Or, on the Setup Wizard's first page, choose Paste Supporter Key or Open Key File.
6. MESH shows who the key belongs to and asks before keeping it.

MESH checks the key itself at every start, with no connection needed, and keeps it in your settings folder through every update.

With a key, Add Supporter Key reads Change Supporter Key and swaps in a newer key, asking first. The red bin beside it removes the key, and MESH is the Standard Edition again.

If MESH cannot accept a key, it tells you why and what to do. The key may have been changed since it was made, withdrawn or made for another version of MESH.

The [Supporter Edition](https://github.com/djGLiTCH/MESH/wiki/The-Supporter-Edition) page of the user manual has the same details.

---

## Credits

MESH is made by one person and shaped by its community. It would not be possible without the arcade emulation and cabinet communities, and a huge thanks goes to everyone who tests releases, reports issues and helps shape its design.

**Special Mentions (Private Beta Testers):**

- **Muggins**, for tireless testing of every release and a steady stream of quality-of-life suggestions. MESH would not be what it is today without them.
- **Hexxed**, for testing new design ideas, suggesting improvements, and having many architectural discussions with me, including conjuring several unique and one-off scenarios that make MESH the most flexible and powerful tool out there.
- **Endprodukt**, for testing releases and sharing suggestions for improvement.
- **magicray1028**, **Cineaste**, **gStAv** and **JoeViking245**, for testing MESH and talking it through with me over its long development.

**Supplier Sponsors:**

- **Ray from RPEG**, who sponsored a [Brook x RPEG Arcade Encoder](https://rpegelectronics.com/collections/rpeg-custom-arcade-products/products/rpeg-x-brook-arcade-encoder), which allowed me to provide official support for this amazing 4-player arcade encoder, and also assisted with testing various lighting features throughout the private beta.
- **Andy from Sinden**, who sponsored a [Sinden Lightgun](https://www.sindenshop.com/products/sinden-lightgun-with-recoil), which allowed me to provide official support for this amazing lightgun.
- **Al from Pixelcade**, who is sponsoring a [Pixelcade marquee and Pulse kit](https://pixelcade.org), which allows me to develop and test official support for Pixelcade's marquees and Pulse lighting.
- If you are a supplier that would like to sponsor a product so I can validate it with MESH for official support, then please feel free to reach out.


Thanks also to the authors of the ecosystem MESH interoperates with:

- **[DemulShooter](https://github.com/argonlefou/DemulShooter) / [U-Shoot](https://github.com/argonlefou/U-Shoot)** (Argonlefou), which bring lightgun support and state outputs to many more games across several emulators, every one of them supported in MESH, and for the initial Lua script concept that sparked the idea for the MSOP project.
- **[OutputBlaster](https://github.com/Boomslangnz/OutputBlaster)** (Boomslangnz), the output plugin that emits arcade PC games' state outputs on the channels MESH reads, and the source of the output names in MESH's shipped TeknoParrot output profiles.
- **[MAMEhooker](https://dragonking.arcadecontrols.com/static.php?page=aboutmamehooker)** (Howard Casto)
- **[OutputHooker](https://github.com/PolybiusExtreme/OutputHooker)** (PolybiusExtreme)
- **[QMamehook](https://github.com/SeongGino/QMamehook)** (SeongGino)
- **[Hook Of The Reaper](https://github.com/6Bolt/Hook-Of-The-Reaper)** (6Bolt)
- **[LEDBlinky](https://www.ledblinky.net)** (Arzoo), with control and colour files MESH reads and writes so both programs can share the same arcade cabinet.
- **[controls.dat](https://controls.arcadecontrols.com/)** (Kevin Jonas / SirPoonga, Howard Casto and its volunteers), the project that documents the labels arcade games carried on their own control panels. Most of MESH's control names for MAME games come from it, and so does the number of players where NPlayers has none for a game.
- **[NPlayers](http://nplayers.arcadebelgium.be)** (Nomax, (c) 2004-2025 Made Of Dreams Corp.), the list of how many play each MAME game and whether together or in turns, from which MESH ships `data/controls/players_mame.json` under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
- The **[MAME Development Team](https://www.mamedev.org)**, for the emulator that makes all of this possible.
- **Aaron Giles**, **Vas Crabb**, **Miodrag Milanovic** and **Nicola Salmoria**, the authors of the MAME output code MESH both reads and speaks. Aaron Giles wrote the Win32 output protocol (`win32_output.cpp`), which MESH speaks to serve hooker programs that read Windows messages. Vas Crabb wrote the network output module (`network.cpp`), and MESH serves its wire format on port 8000. Miodrag Milanovic wrote the console and output module framework, and the core output manager (`emu/output.cpp`) is the work of Nicola Salmoria, Aaron Giles and Vas Crabb. Every hooker program listed above depends on their work as much as MESH does.

---

Copyright © 2026 Jacob Simpson (DJ GLiTCH)
