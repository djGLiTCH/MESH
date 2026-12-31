# MESH User Manual

*MESH v1.0.1, December 2026*  
*Author: Jacob Simpson (DJ GLiTCH)*  
*Copyright 2026 Jacob Simpson*  
*MESH: [github.com/djGLiTCH/MESH](https://github.com/djGLiTCH/MESH)*  
*MSOP Plugin: [github.com/djGLiTCH/MSOP](https://github.com/djGLiTCH/MSOP)*  
*MESH Discord: [discord.gg/eXpTvEVh8F](https://discord.gg/eXpTvEVh8F)*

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

Two things to know before you start.

- **Two devices are the exception.** Sinden lightguns and Pixelcade each need their own software
  running.
- **MESH is for Windows and Linux.** macOS and Windows on Arm have no build yet, and a later
  version brings one.

[MESH Reveal Trailer](https://youtu.be/VP63UrgsR3U)

[MESH Showcase Reel][showcase-reel]

Both videos are on YouTube and contain flashing lights.

[showcase-reel]: https://youtu.be/-8NworGVZ94

## Where to start

| If you | Please read |
|---|---|
| Are new to MESH | [Quick Setup](#1-quick-setup), from a download to a working game in a few steps |
| Want to know how it works | [Welcome to MESH](#2-welcome-to-mesh) |
| Have a game that does nothing | [What MESH needs from a game](#3-what-mesh-needs-from-a-game) |
| Have a question | [Frequently asked questions](#30-frequently-asked-questions) |
| Meet a word you don't know | [Words MESH uses](#31-words-mesh-uses) |
| Want to share what you made | [Sharing what you make](#293-sharing-what-you-make). A game's colours or a gun's model can join the official data every MESH user gets |

This manual explains every page and setting in MESH. Each chapter opens with what it is for, and
the longer ones keep the finer points under **More detail**, which you can skip on a first read.

## How to read the mode flags

MESH has two modes, Basic and Advanced ([Basic and Advanced mode](#6-basic-and-advanced-mode)). The
manual says which mode shows a page or a setting, often with one of these flags.

| Flag | What it means |
|---|---|
| **Mode: Basic and Advanced.** | It shows in both |
| **Mode: Advanced only.** | Basic hides it. To see it, change Interface Mode on Settings > MESH > Application |

If you are new to MESH, you can skip what is Advanced only.

## Contents

- [1. Quick Setup](#1-quick-setup)
  - [1.1 Get MESH](#11-get-mesh)
  - [1.2 The Setup Wizard](#12-the-setup-wizard)
  - [1.3 Your control panel](#13-your-control-panel)
  - [1.4 Check it works](#14-check-it-works)
  - [1.5 Share what you make](#15-share-what-you-make)
- [2. Welcome to MESH](#2-welcome-to-mesh)
  - [2.1 What MESH does](#21-what-mesh-does)
  - [2.2 The two parts](#22-the-two-parts)
  - [2.3 From a shot in the game to a kick in your hand](#23-from-a-shot-in-the-game-to-a-kick-in-your-hand)
  - [2.4 What you can rely on](#24-what-you-can-rely-on)
- [3. What MESH needs from a game](#3-what-mesh-needs-from-a-game)
  - [3.1 How MESH knows which game is running](#31-how-mesh-knows-which-game-is-running)
  - [3.2 What a game's outputs do](#32-what-a-games-outputs-do)
  - [3.3 Checking whether a game sends outputs](#33-checking-whether-a-game-sends-outputs)
  - [3.4 Which emulator to use](#34-which-emulator-to-use)
  - [3.5 When MESH does nothing in a game](#35-when-mesh-does-nothing-in-a-game)
- [4. Outputs by Emulator](#4-outputs-by-emulator)
  - [4.1 How to read the tables](#41-how-to-read-the-tables)
  - [4.2 All emulators](#42-all-emulators)
  - [4.3 What each tool gives](#43-what-each-tool-gives)
  - [4.4 Versions checked](#44-versions-checked)
  - [4.5 MAME](#45-mame)
  - [4.6 Keisho](#46-keisho)
  - [4.7 Supermodel](#47-supermodel)
  - [4.8 Model 2 Emulator](#48-model-2-emulator)
  - [4.9 Namco 2x Systems](#49-namco-2x-systems)
  - [4.10 Flycast](#410-flycast)
  - [4.11 Demul](#411-demul)
  - [4.12 Cxbx-Reloaded (Chihiro)](#412-cxbx-reloaded-chihiro)
  - [4.13 TeknoParrot and PC-based lightgun games](#413-teknoparrot-and-pc-based-lightgun-games)
  - [4.14 TeknoParrot's racing and other games](#414-teknoparrots-racing-and-other-games)
  - [4.15 RPCS3 (System 357)](#415-rpcs3-system-357)
  - [4.16 PCSX2](#416-pcsx2)
  - [4.17 PCSX2x6 (System 246 and 256)](#417-pcsx2x6-system-246-and-256)
  - [4.18 DuckStation](#418-duckstation)
  - [4.19 Dolphin](#419-dolphin)
- [5. Getting started and the Setup Wizard](#5-getting-started-and-the-setup-wizard)
  - [5.1 First launch](#51-first-launch)
  - [5.2 The wizard, step by step](#52-the-wizard-step-by-step)
  - [5.3 After the wizard](#53-after-the-wizard)
  - [5.4 Finish Setting Up](#54-finish-setting-up)
- [6. Basic and Advanced mode](#6-basic-and-advanced-mode)
  - [6.1 What changing the mode does](#61-what-changing-the-mode-does)
  - [6.2 What Basic hides](#62-what-basic-hides)
  - [6.3 What Basic adds](#63-what-basic-adds)
- [7. The Home page](#7-the-home-page)
  - [7.1 Getting started](#71-getting-started)
  - [7.2 Next steps](#72-next-steps)
  - [7.3 Everyday actions](#73-everyday-actions)
  - [7.4 Status boxes](#74-status-boxes)
  - [7.5 Control Panel](#75-control-panel)
  - [7.6 On every page](#76-on-every-page)
- [8. The Games tab](#8-the-games-tab)
  - [8.1 MSOP Games](#81-msop-games)
  - [8.2 Writing MSOP game profiles](#82-writing-msop-game-profiles)
  - [8.3 Game Events](#83-game-events)
  - [8.4 Output Profiles](#84-output-profiles)
  - [8.5 Fallback Aliases](#85-fallback-aliases)
- [9. The Control Panel tab](#9-the-control-panel-tab)
  - [9.1 Panel Layout](#91-panel-layout)
  - [9.2 Panel Settings](#92-panel-settings)
  - [9.3 Players](#93-players)
  - [9.4 Panel modules](#94-panel-modules)
  - [9.5 Admin Controls](#95-admin-controls)
  - [9.6 Control Labels](#96-control-labels)
  - [9.7 Where each control goes](#97-where-each-control-goes)
  - [9.8 Which player a light belongs to](#98-which-player-a-light-belongs-to)
  - [9.9 Panel Picture](#99-panel-picture)
  - [9.10 Make the Picture Look Like My Cabinet](#910-make-the-picture-look-like-my-cabinet)
  - [9.11 The layout editors](#911-the-layout-editors)
  - [9.12 The Control Panel Layout Editor](#912-the-control-panel-layout-editor)
  - [9.13 Set Up Panel](#913-set-up-panel)
  - [9.14 Game Controls & Colours](#914-game-controls--colours)
  - [9.15 Combo Trial](#915-combo-trial)
  - [9.16 Encoders](#916-encoders)
- [10. Set Up Panel](#10-set-up-panel)
  - [10.1 Describe Panel](#101-describe-panel)
  - [10.2 Lay Out Panel](#102-lay-out-panel)
  - [10.3 Query Boards](#103-query-boards)
  - [10.4 Auto-Configure Panel & Lights](#104-auto-configure-panel--lights)
  - [10.5 Map Inputs to Controls](#105-map-inputs-to-controls)
  - [10.6 Map Lights to Controls](#106-map-lights-to-controls)
  - [10.7 Check Panel](#107-check-panel)
- [11. Game Controls & Colours](#11-game-controls--colours)
  - [11.1 Painting a game](#111-painting-a-game)
  - [11.2 Game Colours](#112-game-colours)
  - [11.3 Show Official](#113-show-official)
  - [11.4 Control Panel View](#114-control-panel-view)
  - [11.5 Names and notes](#115-names-and-notes)
  - [11.6 The game list](#116-the-game-list)
  - [11.7 Import / Export](#117-import--export)
  - [11.8 Game colours beside lighting effects](#118-game-colours-beside-lighting-effects)
- [12. Combo Trial](#12-combo-trial)
  - [12.1 Picking a combo](#121-picking-a-combo)
  - [12.2 The Timeline](#122-the-timeline)
  - [12.3 The panel picture](#123-the-panel-picture)
  - [12.4 Results](#124-results)
  - [12.5 Combos in This Game](#125-combos-in-this-game)
  - [12.6 Combos in a game](#126-combos-in-a-game)
  - [12.7 The Combo Editor](#127-the-combo-editor)
- [13. Encoders](#13-encoders)
  - [13.1 The encoders](#131-the-encoders)
  - [13.2 Brook x RPEG Arcade](#132-brook-x-rpeg-arcade)
  - [13.3 GP2040-CE](#133-gp2040-ce)
  - [13.4 Ultimarc U-HID](#134-ultimarc-u-hid)
  - [13.5 Ultimarc I-PAC family](#135-ultimarc-i-pac-family)
- [14. The Peripherals tab](#14-the-peripherals-tab)
  - [14.1 Devices](#141-devices)
  - [14.2 Settings](#142-settings)
  - [14.3 Peripheral Models](#143-peripheral-models)
- [15. The Lighting tab](#15-the-lighting-tab)
  - [15.1 LED Controllers](#151-led-controllers)
  - [15.2 Effect Stacks](#152-effect-stacks)
  - [15.3 Animations](#153-animations)
  - [15.4 Settings](#154-settings)
  - [15.5 LED Controller Models](#155-led-controller-models)
- [16. LED Controllers](#16-led-controllers)
  - [16.1 Getting set up](#161-getting-set-up)
  - [16.2 Add and Map LED Controllers](#162-add-and-map-led-controllers)
  - [16.3 Each controller](#163-each-controller)
  - [16.4 Lights put back](#164-lights-put-back)
  - [16.5 Edit Lights](#165-edit-lights)
  - [16.6 Comparing the controllers](#166-comparing-the-controllers)
  - [16.7 Worked example: an ESPHome LED ring, animated LED by LED](#167-worked-example-an-esphome-led-ring-animated-led-by-led)
- [17. Effect Stacks](#17-effect-stacks)
  - [17.1 Platform and Game](#171-platform-and-game)
  - [17.2 The effects list](#172-the-effects-list)
  - [17.3 The effects MESH ships](#173-the-effects-mesh-ships)
  - [17.4 The lights](#174-the-lights)
  - [17.5 Saving your changes](#175-saving-your-changes)
  - [17.6 The Lighting Effect Stack Editor](#176-the-lighting-effect-stack-editor)
  - [17.7 Animation events](#177-animation-events)
  - [17.8 Gauges](#178-gauges)
  - [17.9 Channel Mix](#179-channel-mix)
- [18. Lighting Settings](#18-lighting-settings)
  - [18.1 Lighting Engine](#181-lighting-engine)
  - [18.2 Startup & Shutdown](#182-startup--shutdown)
  - [18.3 Idle & Attract](#183-idle--attract)
  - [18.4 During Play](#184-during-play)
  - [18.5 Game Colours](#185-game-colours)
  - [18.6 Lighting Groups](#186-lighting-groups)
  - [18.7 What every animation row has](#187-what-every-animation-row-has)
  - [18.8 When another program lights the LED controllers](#188-when-another-program-lights-the-led-controllers)
- [19. The Emulators tab](#19-the-emulators-tab)
  - [19.1 Adding your emulators](#191-adding-your-emulators)
  - [19.2 Set Up and Remove](#192-set-up-and-remove)
  - [19.3 Games MESH reads from memory](#193-games-mesh-reads-from-memory)
  - [19.4 MAME](#194-mame)
  - [19.5 RetroArch](#195-retroarch)
  - [19.6 Dolphin](#196-dolphin)
  - [19.7 DuckStation](#197-duckstation)
  - [19.8 Flycast](#198-flycast)
  - [19.9 Keisho](#199-keisho)
  - [19.10 Namco 2x Systems](#1910-namco-2x-systems)
  - [19.11 PCSX2](#1911-pcsx2)
  - [19.12 Supermodel](#1912-supermodel)
  - [19.13 TeknoParrot](#1913-teknoparrot)
- [20. The Settings tab](#20-the-settings-tab)
  - [20.1 MESH](#201-mesh)
  - [20.2 Hardware Control](#202-hardware-control)
  - [20.3 Peripherals](#203-peripherals)
  - [20.4 Lighting](#204-lighting)
  - [20.5 Companion Software](#205-companion-software)
- [21. Hardware Control](#21-hardware-control)
  - [21.1 Hardware Controller](#211-hardware-controller)
  - [21.2 Output Routing](#212-output-routing)
  - [21.3 INI Files](#213-ini-files)
  - [21.4 LEDBlinky](#214-ledblinky)
  - [21.5 DOFLinx](#215-doflinx)
  - [21.6 DOF Outputs](#216-dof-outputs)
  - [21.7 Pixelcade](#217-pixelcade)
  - [21.8 Sinden Software](#218-sinden-software)
- [22. The Diagnostics tab](#22-the-diagnostics-tab)
  - [22.1 Health Checks](#221-health-checks)
  - [22.2 Output Monitor](#222-output-monitor)
  - [22.3 Gauge Scales](#223-gauge-scales)
  - [22.4 Device Monitor](#224-device-monitor)
  - [22.5 Input Monitor](#225-input-monitor)
  - [22.6 Frontend Monitor](#226-frontend-monitor)
  - [22.7 Live Tests](#227-live-tests)
- [23. The Help tab](#23-the-help-tab)
  - [23.1 About](#231-about)
  - [23.2 Guides](#232-guides)
  - [23.3 Manuals](#233-manuals)
  - [23.4 MSOP Guides](#234-msop-guides)
  - [23.5 Changelog](#235-changelog)
- [24. The Supporter Edition](#24-the-supporter-edition)
  - [24.1 How it differs from the Standard Edition](#241-how-it-differs-from-the-standard-edition)
  - [24.2 How to get it](#242-how-to-get-it)
- [25. How everything maps, end to end](#25-how-everything-maps-end-to-end)
  - [25.1 The sequence of mappings](#251-the-sequence-of-mappings)
  - [25.2 The five layers](#252-the-five-layers)
  - [25.3 A worked trace](#253-a-worked-trace)
  - [25.4 Control remaps](#254-control-remaps)
- [26. Working with external hooker programs](#26-working-with-external-hooker-programs)
  - [26.1 Reasons to keep one](#261-reasons-to-keep-one)
  - [26.2 One program for each device](#262-one-program-for-each-device)
- [27. The command line](#27-the-command-line)
  - [27.1 Live control commands (run while MESH is open)](#271-live-control-commands-run-while-mesh-is-open)
  - [27.2 Maintenance commands (run with MESH closed)](#272-maintenance-commands-run-with-mesh-closed)
  - [27.3 Frontend events (LEDBlinky style)](#273-frontend-events-ledblinky-style)
  - [27.4 Setting up your frontend](#274-setting-up-your-frontend)
  - [27.5 Control channel (UDP 8017)](#275-control-channel-udp-8017)
  - [27.6 Headless service mode (Batocera and other appliance systems)](#276-headless-service-mode-batocera-and-other-appliance-systems)
  - [27.7 Debug mode](#277-debug-mode)
- [28. The control port](#28-the-control-port)
  - [28.1 Sending a command](#281-sending-a-command)
  - [28.2 The answer](#282-the-answer)
  - [28.3 From a script](#283-from-a-script)
  - [28.4 Who can send](#284-who-can-send)
- [29. Updates, storage and platforms](#29-updates-storage-and-platforms)
  - [29.1 Staying current](#291-staying-current)
  - [29.2 Where the data lives](#292-where-the-data-lives)
  - [29.3 Sharing what you make](#293-sharing-what-you-make)
  - [29.4 Storage modes](#294-storage-modes)
  - [29.5 Platforms](#295-platforms)
- [30. Frequently asked questions](#30-frequently-asked-questions)
  - [30.1 Games](#301-games)
  - [30.2 Frontends](#302-frontends)
  - [30.3 Lightguns, wheels and gamepads](#303-lightguns-wheels-and-gamepads)
  - [30.4 Lights](#304-lights)
  - [30.5 Other programs](#305-other-programs)
  - [30.6 Setting up](#306-setting-up)
  - [30.7 Settings, backups and portable mode](#307-settings-backups-and-portable-mode)
  - [30.8 Updates and platforms](#308-updates-and-platforms)
  - [30.9 Cost, licence and the Supporter Edition](#309-cost-licence-and-the-supporter-edition)
  - [30.10 Logs, bug reports and questions](#3010-logs-bug-reports-and-questions)
- [31. Words MESH uses](#31-words-mesh-uses)
- [32. Appendix A: Basic and Advanced quick reference](#32-appendix-a-basic-and-advanced-quick-reference)
  - [32.1 Hidden in Basic](#321-hidden-in-basic)
  - [32.2 Shown only in Basic](#322-shown-only-in-basic)
  - [32.3 Shown or folded for another reason](#323-shown-or-folded-for-another-reason)
  - [32.4 The same in both modes](#324-the-same-in-both-modes)
- [33. Appendix B: further reading](#33-appendix-b-further-reading)

---

# 1. Quick Setup

This is the shortest way from a download to a game that kicks and lights. You [get MESH](#11-get-mesh),
go through [the Setup Wizard](#12-the-setup-wizard), describe [your control
panel](#13-your-control-panel), and [check it works](#14-check-it-works).

## 1.1 Get MESH

**Download it** from [MESH's releases page](https://github.com/djGLiTCH/MESH/releases) on GitHub. On
Windows it needs nothing else installed.

| Your system | What to download | How to start it |
|---|---|---|
| Windows (64-bit) | `MESH-win-x64.zip` | Unpack it into a folder of its own and start MESH from there |
| Windows (32-bit) | `MESH-win-x86.zip` | The same |
| Linux on a 64-bit PC | `MESH-linux-x64.zip` | The same, once you have [what it needs](#linux) |
| Linux on Arm | `MESH-linux-arm64.zip`, or `MESH-linux-arm.zip` on a 32-bit system | The same |

macOS and Windows on Arm have no build yet, and a later version brings one.

## 1.2 The Setup Wizard

The wizard opens the first time you start MESH. Your choices apply once you finish, so you can look
through it first. You can run it again at any time from Home or Settings > MESH.

![The Setup Wizard's Welcome to MESH step.](manual/images/wizard-welcome.png)

| Step | What to do |
|---|---|
| 1. **Welcome** | Press Next. If you have used MESH before, you can import its settings here |
| 2. **Licence** | Read the MESH End-User Licence and turn on I accept the MESH End-User Licence |
| 3. **Appearance** | Pick your theme, and [Basic or Advanced](#6-basic-and-advanced-mode). Basic shows the everyday pages |
| 4. **Games** | Turn on I use MAME and press Search. The [other emulators](#19-the-emulators-tab) are below it, and all are optional |
| 5. **Peripherals** | If you have lightguns or force feedback devices, turn on the switch that says so. Press Scan Peripherals, tick what you play with, untick the rest and press Add Selected ([Devices](#141-devices)) |
| 6. **Lighting** | If you have [LED controllers](#led-controller) or cabinet lighting, turn on the switch that says so and press Scan LED Controllers. Untick any you don't want, then press Add Selected ([LED Controllers](#16-led-controllers)) |
| 7. **Voice Speech** | Turn on Read Control Labels Aloud After a Game Launches, if you want to hear each game's controls ([Voice Speech](#voice-speech-1)) |
| 8. **Frontend** | If you use a [frontend](#frontends), turn on I use a frontend to launch my games, then your frontend. Follow the steps it shows ([Setting up your frontend](#274-setting-up-your-frontend)) |
| 9. **Startup** | On a cabinet, turn on Start MESH Automatically on Login, so MESH is ready before your first game |
| 10. **Final Settings** | If you use MAME, leave Automatically Install and Update the MSOP Plugin on. Turn off any program you don't want MESH to change |
| 11. **Summary** | Check what it will apply, then press **Finish** |
| 12. **Support MESH** | Press **Close**. MESH then applies your choices |

[The wizard, step by step](#52-the-wizard-step-by-step) explains
each in full. To leave it for now, press **Set Up Later**. Home then has a button to carry on.

## 1.3 Your control panel

[Set Up Panel](#10-set-up-panel) opens as the wizard closes. Its six steps tell MESH what each button
is and which light is under it. Please go through it even if your controls have no lights, so that
MESH can show what each one does in a game. If your cabinet has no control panel, say so on its
first step, and you can skip the rest.

![Control Panel > Panel Layout with every setup step done.](manual/images/control-panel.png)

## 1.4 Check it works

**Start with Home.** Its [Getting started](#71-getting-started) list names anything
your setup still needs, with a button to where you put it right.

Then try these pages on the Diagnostics tab.

| Page | What to do |
|---|---|
| **Output Monitor** | Launch a supported game and watch its [outputs](#outputs) arrive |
| **Device Monitor** | Fire, and see each command MESH sends to your devices |
| **Health Checks** | Check your whole setup. Each finding you can put right has a button to its page |

If a game still does nothing, [What MESH needs from a game](#3-what-mesh-needs-from-a-game) has the
usual reasons.

## 1.5 Share what you make

If you have fixed a game's colours, or set up a device MESH didn't know, you can offer it for MESH's
official data. See [Sharing what you make](#293-sharing-what-you-make).

---

# 2. Welcome to MESH

MESH turns what happens in your games into recoil, lights and effects on your cabinet. This chapter
says what it does, the two parts it has, and how a shot in a game becomes a kick in your hand. To
set MESH up, please start with [Quick Setup](#1-quick-setup).

## 2.1 What MESH does

Many games can say what is happening in them, such as a player's ammo running low or a lamp turning
on. These are called state [outputs](#outputs). MESH receives them from each game,
turns them into one shared set of [game events](#game-events), and drives each of
your devices from those.

A game that sends no outputs gives no recoil, and its lights can't react to what happens in it. The
exceptions are some lightgun games that [MESH reads from
memory](#193-games-mesh-reads-from-memory). If your frontend names the game, MESH
can still light its Game Colours and play the animations for a game's launch and exit. [What MESH
needs from a game](#3-what-mesh-needs-from-a-game) says how to check a game.

MESH also knows what each control does in many MAME games, such as Jump or Fire. The [Panel
View](#panel-view) shows these names over the game, on a picture of your own
panel. It works whether or not your controls have lights.

## 2.2 The two parts

You install one part, the app, and it adds the other to MAME for you.

| Part | Where it runs | What it does |
|---|---|---|
| **The MSOP Plugin** | Inside MAME | Reads a supported game's memory, and gives outputs such as ammo, life, recoil, reload, damage and credits |
| **The MESH app** | On your computer | Receives the outputs and drives your hardware. It also installs the plugin and its game database, and can keep them up to date |

**The MSOP Plugin** comes from the MAME State Output Project. MAME gives outputs for some games
only, so the plugin adds them for more. Games > MSOP Games lists the ones it supports. In Basic,
that page shows once a MAME has the plugin on. MESH installs it on each MAME with Enable MSOP Plugin
on, once you finish the Setup Wizard or press **Install** on Home.

**Games MAME gives outputs for itself** need no plugin. Their outputs reach your hardware in the
same way, through an [output profile](#output-profile) for the game.

**If you use an external [hooker program](#hooker-program),** MESH also writes its
INI files for you.

## 2.3 From a shot in the game to a kick in your hand

1. You fire. Inside MAME, the MSOP Plugin sees your ammo change, or MAME gives an output of its own.
2. The output reaches MESH as a line of text, such as `MSOP_P1_Recoil = 1`.
3. MESH turns it into a shared event, `P1_Recoil`, through the game's profile ([How everything maps,
   end to end](#25-how-everything-maps-end-to-end)).
4. Native Peripheral Control sends your gun its command for a recoil. Native LED Control changes any
   light the event changes.
5. Diagnostics > Device Monitor shows each command MESH sent, with how long it took.
6. When the game ends, your guns are released. The lights go dark, or back to their [attract
   animation](#attract-animation-1).

## 2.4 What you can rely on

These hold whichever games and devices you have.

- **One set of event names.** Every game's outputs, every gun's commands and every light's effects
  meet at the same names. A game mapped once works with every device.
- **Your devices are released.** As MESH closes, it releases each device and puts out its lights. A
  light that tells MESH how it was set, such as a Hue lamp, goes back to that. If it crashes, it
  tries to do the same, and `crash.log` says whether it did. To leave your lights lit, turn on
  Retain Last Colour on Shutdown and turn off MESH Shutdown Animation, both on Lighting > Settings.
- **Your settings are saved whole.** A crash never leaves a half-written file.
- **Your existing files keep working.** MESH can run MAMEhooker INI packs as they are, once you
  choose that on Settings > Hardware Control. It writes INI files for the external program you
  choose, and imports and exports [LEDBlinky](#ledblinky-2) input maps.
- **A warning when two programs want one device.** If a program MESH knows is running and could
  drive the same device, Health Checks says so.
- **The same on every platform.** MESH is made with the same [engines](#engines)
  and tools for Windows, Linux and macOS. Something your platform can't do stays on the screen,
  greyed, with the reason.
- **Links between pages.** Health checks, notes and notifications open the page they name.
- **It fits your screen.** The window works down to 850 by 600, and opens to fit a smaller screen,
  such as an 800 by 600 cabinet. It opens where you last closed it, or on the display you pick in
  Startup Display, on Settings > MESH > Startup & Background.

If MESH is ended by force or the power goes, it can't release anything first.

---

# 3. What MESH needs from a game

MESH reacts to what a game tells it. To light a game's colours, it only needs to know which game is
running. For recoil, rumble and lights that react as you play, the game has to send
[outputs](#outputs), and few games do that with every emulator.

This chapter shows which emulator to use for each platform and how to check that a game sends its
outputs. If MESH does nothing in a game, start at [the
checklist](#35-when-mesh-does-nothing-in-a-game).

## 3.1 How MESH knows which game is running

MESH hears of a game in one of these ways.

| Who tells MESH | How | What MESH can do |
|---|---|---|
| The game, or its emulator | It sends outputs, which name the game as it starts and say when it ends. MAME does this, and so do TeknoParrot and the [other output programs](#teknoparrot-and-the-other-output-programs) | Everything |
| Your [frontend](#frontends) | Once it is set up in MESH, it names each game you launch and quit ([Setting up your frontend](#274-setting-up-your-frontend)) | Light the game's colours, play the Game Launch Animation and load the output profile, even for a game with no outputs |
| DOF, the DirectOutput Framework | Its log names a pinball table as it starts | The same, and work your lights and peripherals from the table once you name DOF's outputs ([DOF Outputs](#216-dof-outputs)) |
| MESH itself | It reads some lightgun games from the memory of PCSX2, Dolphin or Flycast ([Games MESH reads from memory](#193-games-mesh-reads-from-memory)) | What it does for a game your frontend names, with recoil, and in most games ammo. Some have life and damage too |

If a game your frontend named then sends outputs, MESH follows the game from there on.

If nobody tells MESH, it can't see the game. Your cabinet stays on its idle look and nothing reacts.
That is how it is for a RetroArch game with no frontend set up, as RetroArch's cores send no
outputs. The exceptions are the Flycast core and [Recalbox's `mame0278`
core](#recalbox).

Home's Game Monitor names the game MESH thinks is running. Its Source row says how MESH heard of it,
and reads Frontend if only your frontend has named it ([Game
Monitor](#game-monitor)).

## 3.2 What a game's outputs do

A game's outputs are what it reports as you play, such as a shot fired, the ammo left, damage taken
or a lamp turning on. The game's [output profile](#output-profile) turns each one
into a [game event](#game-events). Those events drive everything that reacts as
you play.

- Recoil, rumble and force feedback on your [peripherals](#peripheral).
- Lights that react to the game, such as a flash of red as you take damage.
- Gun LEDs, ammo displays and the game events on a marquee.

**With no outputs,** MESH can still light a game's controls in its [game
colours](#game-colours) once it knows the game is running. MESH moves nothing, so
a gun kicks only if it has a recoil of its own. The lights hold their colours through the game.

**With outputs but no output profile,** your lights and guns react only to the outputs MESH knows by
name, through the [fallback aliases](#85-fallback-aliases). MESH leaves a gun or a
force feedback device to the game until an output arrives that works it ([Device
Behaviour](#device-behaviour)). Once the game ends, you can set each output to
its game event yourself on Games > Output Profiles ([Games MESH has
seen](#games-mesh-has-seen)).

## 3.3 Checking whether a game sends outputs

Start MESH, then the game, and open Diagnostics > [Output
Monitor](#222-output-monitor). Its log fills with lines such as `MSOP_P1_Ammo = 5`
as you play. The boxes above it name the game and its output profile, as Home's **Source** and
**Profile** rows do.

| What you see | What it means | What to do |
|---|---|---|
| No game named | MESH hasn't heard of the game | Set up your frontend, or turn on the emulator's outputs |
| The game's name, and no lines as you play | Your frontend named the game, and it sends no outputs. Its colours light, and nothing reacts | See [Which emulator to use](#34-which-emulator-to-use) |
| Lines as you play, and No output profile | The game sends outputs that no profile covers yet | Set them on Games > Output Profiles once the game ends |
| Lines and a profile, but a device does nothing | The game is fine | Check that device's setup with [the checklist](#35-when-mesh-does-nothing-in-a-game) |

**Before you play, these pages say if a game is covered.**

- **Games > Output Profiles.** A game labelled OFFICIAL has a profile from MESH. One labelled SEEN
  ran with no profile, and opening it lists the outputs it sent. A game that sent none is never
  listed as SEEN ([Output Profiles](#84-output-profiles)).
- **Games > MSOP Games** lists every MAME game the [MSOP Plugin](#msop-plugin)
  gives outputs for. The plugin leaves out a game you switch off there ([MSOP
  Games](#81-msop-games)).

## 3.4 Which emulator to use

Each of MESH's output profiles is written for the program that sends the outputs. So the emulator
you pick decides whether MESH has anything to react to. An emulator that isn't here can still light
your controls in the game's colours through your frontend.

[Outputs by Emulator](#4-outputs-by-emulator) lists each game, the outputs MESH's profiles have for
it and the tools that give them.

### By platform

Each emulator with a link has a page of its own on the [Emulators tab](#19-the-emulators-tab). On
every page but MAME's, please turn on the switch at the top first, such as **Flycast Integration**,
as each is off by default. Where a page has **Set Up**, it then turns on the emulator's own setting
for you.

| Platform | What to use | What to turn on |
|---|---|---|
| Arcade games MAME runs | Standalone MAME with the MSOP Plugin | Enable MSOP Plugin, and Network as the output mode, on [Emulators > MAME](#each-mames-settings) |
| Sega Model 1 and 2 | Keisho. Supermodel gives the lamps alone | [Keisho](#199-keisho)'s outputs, with Set Up |
| Sega Model 3 | Keisho or Supermodel | [Keisho](#199-keisho)'s or [Supermodel](#1912-supermodel)'s outputs, with Set Up |
| Namco System 21, 22 and 23 | The [Namco 2x Systems](#1910-namco-2x-systems) programs | Nothing in the program |
| Sega Naomi, Naomi 2 and Atomiswave | [Flycast](#198-flycast), or its core in RetroArch | Broadcast Digital Outputs, with Set Up, for the start lamps and Ninja Assault's recoil |
| Naomi lightgun games [MESH reads](#lightgun-outputs-on-flycast) | Flycast, or its core in RetroArch, on Windows or Linux | Nothing in Flycast. MESH reads the shots, ammo, life and damage |
| Naomi lightgun games in Demul | DemulShooter. It gives recoil in the same six games, and rumble in Brave Firefighters | Its outputs |
| PC-based arcade games | [TeknoParrot](#1913-teknoparrot), with OutputBlaster, its output plugin | Enable Outputs in each game, with Set Up |
| PC-based arcade lightgun games | U-Shoot, or DemulShooter for a game U-Shoot doesn't support | The outputs in that program |
| Sega Model 2 lightgun games in the Model 2 Emulator | DemulShooter | Its outputs |
| PlayStation lightgun games | [DuckStation (Nixxou)](#197-duckstation), on Windows | Its recoil option for MAMEhooker, with Set Up |
| PlayStation 2 lightgun games [MESH reads](#lightgun-outputs-on-pcsx2) | Mainline PCSX2 | PINE, with Set Up |
| Other PlayStation 2 lightgun games | PCSX2 (Nixxou), on Windows. The gun kicks on each trigger pull, even with no ammo left | Its recoil option for MAMEhooker |
| Wii lightgun games | [Dolphin (Nixxou)](#196-dolphin) on Windows, or mainline Dolphin on Windows and Linux for the games [MESH reads](#lightgun-outputs-on-dolphin) | In Nixxou's build, its recoil option for MAMEhooker, with Set Up. It gives the recoil and rumble, and MESH adds the ammo in the games it reads. In mainline, nothing |
| Namco System 246 and 256 lightgun games, which are Cobra The Arcade, Time Crisis 3, Time Crisis 4 and Vampire Night | [PCSX2x6](#1911-pcsx2), or U-Shoot, which starts PCSX2x6 for them | PINE in PCSX2x6, with Set Up, or the outputs in U-Shoot |
| Namco System 357 lightgun games in RPCS3 | U-Shoot, or DemulShooter for Razing Storm | The outputs in that program |
| Any other platform in RetroArch | [RetroArch](#195-retroarch), for game colours and pause alone | Network Commands, with Set Up |

**U-Shoot and DemulShooter.** U-Shoot is DemulShooter's successor, so please use it wherever it
supports your game. It starts the game itself. DemulShooter still works, and runs beside the game.
You need it for Demul, the Model 2 Emulator, Chihiro games and lightgun games run in TeknoParrot.
MESH has profiles for both, as their output names differ ([U-Shoot and
DemulShooter](#u-shoot-and-demulshooter)).

**Nixxou's builds** of PCSX2, DuckStation and Dolphin run on Windows alone, and aren't updated any
more. For PlayStation lightgun games there is no other choice, as mainline DuckStation sends no
outputs. You can keep a mainline build beside it for everything else. MESH's PlayStation and Wii
profiles are written for these builds, and its PlayStation 2 ones work with PCSX2 (Nixxou) too.

**TeknoParrot's own force feedback** doesn't come from its outputs.
[TeknoParrot](#teknoparrot) says where it comes from.

### Where to get them

Please download each program from its own page here, and not from a copy on another site.

| Program | Website | Source |
|---|---|---|
| MAME | https://www.mamedev.org/ | https://github.com/mamedev/mame |
| RetroArch | https://www.retroarch.com/ | https://github.com/libretro/RetroArch |
| PCSX2 | https://pcsx2.net/ | https://github.com/PCSX2/pcsx2 |
| TeknoParrot | https://teknoparrot.com/ | https://github.com/teknogods/TeknoParrot |
| U-Shoot | None | https://github.com/argonlefou/U-Shoot |
| DemulShooter | None | https://github.com/argonlefou/DemulShooter |
| Keisho | None | https://github.com/Keisho-Emu/Keisho |
| Supermodel | None | https://github.com/trzy/Supermodel |
| Namco 2x Systems | None | https://github.com/spacestate1/namco22-decompile |
| Flycast | None | https://github.com/flyinghead/flycast |
| PCSX2 (Nixxou) | None | https://github.com/nixxou/pcsx2 |
| DuckStation (Nixxou) | None | https://github.com/nixxou/duckstation |
| Dolphin (Nixxou) | None | https://github.com/nixxou/dolphin |

### What won't work

With these, MESH lights the game's colours through your frontend, and little or nothing reacts as
you play.

| What you run | Why | What to do |
|---|---|---|
| RetroArch's cores, apart from Flycast's | They send no outputs. The MAME cores can't open MAME's network output, apart from [Recalbox's `mame0278`](#recalbox) | Use standalone MAME for arcade games |
| Mainline DuckStation | It sends no outputs | Use Nixxou's build, on Windows |
| Mainline Dolphin or PCSX2, in a game MESH doesn't read | They send no outputs. PCSX2 still tells MESH when a game pauses | Use Nixxou's build, on Windows. In PCSX2 (Nixxou), the gun then kicks on each trigger pull and nothing else reacts |
| Any other lightgun game in Flycast, such as Sega Clay Challenge or Ranger Mission | No program sends its recoil. Flycast can send its start lamps | |
| Nixxou's builds on Linux or macOS | They send Windows messages alone | For the games MESH reads, use mainline PCSX2, or mainline Dolphin on Linux |
| Demul or the Model 2 Emulator alone | Neither sends outputs | Run DemulShooter with them |
| Other arcade loaders alone, such as JConfig, OpenParrot and SpiceTools | They send no outputs | Use U-Shoot or DemulShooter for their lightgun games |
| Console emulators such as Redream, PPSSPP, Cemu and Xenia | They send no outputs | |
| TeknoParrot, Supermodel, Keisho or Flycast with its outputs off, as they are by default | They send nothing until you turn them on. MESH still reads its Naomi lightgun games from Flycast | Press Set Up on the emulator's page. Health Checks names a TeknoParrot game that has them off |

### If your emulator isn't listed

Look at the Output Monitor with a game running, as above. If lines appear as you play, the emulator
sends outputs, and you can set each one to its game event on Games > Output Profiles. If none
appear, MESH can light only the game's colours. The [FAQ](#30-frequently-asked-questions) has more on
this.

## 3.5 When MESH does nothing in a game

Work down this list. Each step names the page that puts it right.

1. **Did MESH start first?** If you started it after a MAME game, pause and unpause the game so that
   the plugin finds MESH ([If MAME starts before
   MESH](#if-mame-starts-before-mesh)).
2. **Does MESH know the game?** Home's Game Monitor names it. If it doesn't, set up your frontend on
   Settings > MESH > Frontend ([Setting up your
   frontend](#274-setting-up-your-frontend)), or turn on the emulator's outputs.
3. **Does the game send outputs?** Recoil and reactive lights need them ([Checking whether a game
   sends outputs](#33-checking-whether-a-game-sends-outputs)).
4. **Does MESH drive your devices?** You choose that on Settings > Hardware Control. MESH drives
   them by default. If it says **Nothing**, MESH drives nothing. The Setup Wizard leaves it there if
   you ticked neither peripherals nor lighting. If you chose an external program, that program
   drives your peripherals ([Hardware Control](#211-hardware-controller)).
5. **Are your peripherals set up?** On Peripherals > Devices, set Players with devices to how many
   players have one, then tick and set up each player's device ([Players and their
   devices](#players-and-their-devices)). Diagnostics > Device Monitor shows
   each command MESH sends them.
6. **Are your lights set up?** Add each [LED controller](#led-controller) on
   Lighting > LED Controllers, and tie its lights to your controls ([Add and Map LED
   Controllers](#162-add-and-map-led-controllers)). [Set Up Panel](#10-set-up-panel)
   takes you through your game controls.
7. **What does Health Checks say?** Diagnostics > Health Checks looks over your whole setup, with a
   button to the page that fixes each thing MESH can put right ([Health
   Checks](#221-health-checks)). If the MSOP Plugin sent nothing for the last MAME
   game you played, it says why.

**To test a device with no game running,** use Diagnostics > [Live
Tests](#227-live-tests). If it reacts there and not in a game, the device is fine
and the game is the one to check.

---

# 4. Outputs by Emulator

These tables show which [outputs](#outputs) MESH has for each game, and which tool
gives them. Look up your emulator in [All emulators](#42-all-emulators) to see the tools that cover it,
then find your game in that emulator's own table.

If you only want to know what to use for each platform, see [Which emulator to
use](#34-which-emulator-to-use).

Many emulators need their outputs turned on first. **Set Up**, on the emulator's page of the
[Emulators tab](#192-set-up-and-remove), does that for you on Dolphin, DuckStation,
Flycast, Keisho, PCSX2, Supermodel and TeknoParrot. MAME has its own switches on its page. In
U-Shoot, DemulShooter and PCSX2 (Nixxou), you turn the outputs on in that program.

## 4.1 How to read the tables

**Outputs** lists what MESH's [output profiles](#output-profile) have for the
game. Each column after it is a tool that can give MESH those outputs.

| Tool | What it is |
|---|---|
| MESH | Nothing else has to run. The emulator sends its outputs itself once they are turned on, or MESH reads the game's memory in [PCSX2](#lightgun-outputs-on-pcsx2), PCSX2x6, [Dolphin](#lightgun-outputs-on-dolphin) or [Flycast](#lightgun-outputs-on-flycast). TeknoParrot's outputs come from OutputBlaster, its output plugin |
| MSOP Plugin | The [MSOP Plugin](#msop-plugin) in MAME |
| U-Shoot | U-Shoot, which starts the game itself. Its ticks are for a game started from U-Shoot, and not for one run in TeknoParrot |
| DemulShooter | DemulShooter, which runs beside the game. It is the one to use with Demul |
| Nixxou's build | Nixxou's build of the emulator, on Windows only |

| In a cell | What it means |
|---|---|
| ✓ | The tool gives every output listed for the game |
| ✓ with words under it | The words say which outputs it leaves out, or the only ones it gives |
| Empty | The tool gives none of them |

If more than one tool has a tick, you need only one of them for the outputs it gives. In many
Dolphin games, Nixxou's build leaves out the ammo and MESH leaves out the rumble, so use both to
have everything. If an emulator has only one tool, a line above its table names it and there are no
ticks.

**More detail**

- Not every version of a game sends every output in its row. If nothing reacts in yours, check with
  Diagnostics > [Output Monitor](#222-output-monitor).
- A game with no row has none of these outputs in MESH's profiles. It can still react through the
  [fallback aliases](#85-fallback-aliases).
- Credits, clip size, reloads, air jets and gauges aren't in these tables.
- The line above each emulator's table names the versions it was checked on, or says that one isn't
  recorded. [Versions checked](#44-versions-checked) has them all, with the dates.

## 4.2 All emulators

Each number is how many of the emulator's games the tool gives outputs for. A game that two tools
cover is counted for both. MAME with MSOP Plugin is MAME running the plugin, and counts each game
that MAME or the plugin gives outputs for.

<!-- output tables start: written by tools/output-tables, not by hand -->

| Emulator | Games | MESH | U&#8209;Shoot | DemulShooter | Nixxou's build |
|:---|:---:|:---:|:---:|:---:|:---:|
| MAME | 55 | 26 |  |  |  |
| MAME with MSOP&nbsp;Plugin | 55 | 55 |  |  |  |
| Keisho | 64 | 64 |  |  |  |
| Supermodel | 48 | 48 |  |  |  |
| Model 2 Emulator | 6 |  |  | 6 |  |
| Namco 2x Systems | 5 | 5 |  |  |  |
| Flycast | 6 | 6 | 6 | 6 |  |
| Demul | 7 |  |  | 7 |  |
| Cxbx-Reloaded (Chihiro) | 3 |  |  | 3 |  |
| TeknoParrot and PC-based lightgun games | 93 | 9 | 82 | 82 |  |
| TeknoParrot's racing and other games | 45 | 45 |  |  |  |
| RPCS3 (System 357) | 4 |  | 3 | 4 |  |
| PCSX2 | 14 | 14 |  |  | 14 |
| PCSX2x6 (System 246 and 256) | 4 | 4 | 4 |  |  |
| DuckStation | 28 |  |  |  | 28 |
| Dolphin | 51 | 32 |  |  | 51 |

## 4.3 What each tool gives

Each number is how many games have that output from that tool. A game that two tools cover is counted in both tables.

### MESH

| Emulator | Games | Recoil | Ammo | Life | Damage | Rumble | Start Lamps | Other Lamps | Force Feedback |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| MAME | 26 | 26 |  |  | 1 | 2 | 4 |  |  |
| MAME with MSOP&nbsp;Plugin | 55 | 55 | 37 | 39 | 40 | 2 | 9 |  |  |
| Keisho | 64 | 9 | 4 | 7 | 7 | 6 | 63 | 15 |  |
| Supermodel | 48 | 2 |  |  |  |  | 48 | 14 |  |
| Namco 2x Systems | 5 | 4 |  |  |  |  | 2 |  |  |
| Flycast | 6 | 6 | 6 | 6 | 6 |  | 6 |  |  |
| TeknoParrot and PC-based lightgun games | 9 | 7 | 2 | 1 |  | 1 | 7 | 6 |  |
| TeknoParrot's racing and other games | 45 |  |  |  |  | 1 | 36 | 44 | 15 |
| PCSX2 | 14 | 14 | 14 |  |  |  |  |  |  |
| PCSX2x6 (System 246 and 256) | 4 | 4 | 4 | 4 | 4 |  |  |  |  |
| Dolphin | 32 | 32 | 20 |  |  |  |  |  |  |

### U-Shoot

| Emulator | Games | Recoil | Ammo | Life | Damage | Rumble | Start Lamps | Other Lamps |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Flycast | 6 | 6 | 6 | 6 | 6 |  | 6 |  |
| TeknoParrot and PC-based lightgun games | 82 | 75 | 45 | 56 | 63 | 29 | 63 | 3 |
| RPCS3 (System 357) | 3 | 3 |  |  |  | 3 | 3 |  |
| PCSX2x6 (System 246 and 256) | 4 | 4 | 4 | 4 | 4 |  |  | 1 |

### DemulShooter

| Emulator | Games | Recoil | Ammo | Life | Damage | Rumble | Start Lamps |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Model 2 Emulator | 6 | 5 | 4 | 6 | 6 | 2 | 6 |
| Flycast | 6 | 6 | 6 | 6 | 6 |  | 6 |
| Demul | 7 | 6 | 6 | 6 | 6 | 1 | 7 |
| Cxbx-Reloaded (Chihiro) | 3 | 3 | 3 | 3 | 3 |  | 3 |
| TeknoParrot and PC-based lightgun games | 82 | 76 | 46 | 58 | 66 | 28 | 61 |
| RPCS3 (System 357) | 4 | 4 |  |  |  | 4 | 4 |

### Nixxou's build

| Emulator | Games | Recoil | Rumble |
|:---|:---:|:---:|:---:|
| PCSX2 | 14 | 14 |  |
| DuckStation | 28 | 28 |  |
| Dolphin | 51 | 51 | 50 |

## 4.4 Versions checked

MESH's output profiles were last checked on these versions, and another version may send different outputs. If an emulator needs U-Shoot or DemulShooter, its version is the one that tool names. Not recorded means that MESH has no record of the version checked.

| Program | Version | Checked |
|:---|:---|:---|
| MAME | 0.289 | 24 December 2026 |
| Keisho | v0.9.64 | 22 December 2026 |
| Supermodel | v0.4-20261218-git-1e71a77 | 24 December 2026 |
| Model 2 Emulator | v1.1a | 22 December 2026 |
| Namco 2x Systems | 0.12.1 | 24 December 2026 |
| Flycast | v2.7 | 21 December 2026 |
| Demul | v0.7a 180428 | 22 December 2026 |
| Cxbx-Reloaded | Chihiro-DS 1.0 | 22 December 2026 |
| TeknoParrot's OutputBlaster | v0.28 | 24 December 2026 |
| RPCS3 | v0.0.27 | 24 December 2026 |
| PCSX2 | Not recorded |  |
| PCSX2 (Nixxou) | V1.1 | 22 December 2026 |
| PCSX2x6 | v0.2.22 | 24 December 2026 |
| DuckStation (Nixxou) | V1.3 | 22 December 2026 |
| Dolphin | Not recorded |  |
| Dolphin (Nixxou) | V1.3b | 22 December 2026 |
| MSOP Plugin | v9.4.5 | 24 December 2026 |
| U-Shoot | v1.5 | 31 December 2026 |
| DemulShooter | v17.10 | 22 December 2026 |

## 4.5 MAME

Checked on MAME 0.289 and MSOP Plugin v9.4.5.

| Game | Outputs | MESH | MSOP Plugin |
|:---|:---|:---:|:---:|
| Alien3: The Gun | Recoil, Ammo, Life, Damage | ✓<br><small>Recoil only</small> | ✓ |
| Area 51 | Recoil, Ammo, Life, Damage |  | ✓ |
| Area 51 / Maximum Force Duo v2.0 | Recoil, Ammo, Life, Damage |  | ✓ |
| Beast Busters | Recoil, Ammo, Life, Damage | ✓<br><small>Recoil only</small> | ✓ |
| Beast Busters: Second Nightmare | Recoil, Ammo, Life, Damage |  | ✓ |
| Behind Enemy Lines | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ |
| Born To Fight | Recoil, Ammo, Life, Damage |  | ✓ |
| Bubble Trouble - Golly! Ghost! 2 | Recoil | ✓ |  |
| CarnEvil | Recoil, Ammo, Life, Damage |  | ✓ |
| Crisis Zone | Recoil, Ammo, Life, Damage |  | ✓ |
| Crypt Killer | Recoil, Ammo, Life, Damage |  | ✓ |
| Desert Gun | Recoil | ✓ |  |
| Dragon Gun | Recoil, Life, Damage |  | ✓ |
| Evil Night | Recoil, Ammo, Life, Damage |  | ✓ |
| Ghoul Panic | Recoil, Start&nbsp;Lamps | ✓ |  |
| Golgo 13 | Recoil, Ammo, Life, Damage | ✓<br><small>Recoil only</small> | ✓ |
| Golgo 13 Kiseki no Dandou | Recoil, Ammo, Life, Damage | ✓<br><small>Recoil only</small> | ✓ |
| Golly! Ghost! | Recoil | ✓ |  |
| Gunbuster | Recoil, Damage | ✓ |  |
| The House of the Dead | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ |
| Invasion: The Abductors | Recoil, Ammo, Life, Damage |  | ✓ |
| Judge Dredd | Recoil, Ammo, Life, Damage |  | ✓ |
| Jurassic Park | Recoil, Start&nbsp;Lamps | ✓<br><small>no Start&nbsp;Lamps</small> | ✓ |
| Jurassic Park III | Recoil, Ammo, Life, Damage |  | ✓ |
| Laser Ghost | Recoil | ✓ |  |
| Lethal Enforcers | Recoil, Ammo, Life, Damage |  | ✓ |
| Lethal Enforcers II: Gun Fighters | Recoil, Ammo, Life, Damage |  | ✓ |
| Lethal Justice | Recoil, Ammo, Life, Damage |  | ✓ |
| Line of Fire / Bakudan Yarou | Recoil | ✓ |  |
| Maximum Force v1.05 | Recoil, Ammo, Life, Damage |  | ✓ |
| Mechanized Attack | Recoil, Ammo, Life, Damage | ✓<br><small>Recoil only</small> | ✓ |
| N.Y. Captor | Recoil, Ammo, Life, Damage |  | ✓ |
| Operation Thunderbolt | Recoil, Ammo, Life, Damage | ✓<br><small>Recoil only</small> | ✓ |
| Operation Wolf | Recoil, Ammo, Life, Damage | ✓<br><small>Recoil only</small> | ✓ |
| Operation Wolf 3 | Recoil, Ammo, Life, Damage |  | ✓ |
| Point Blank | Recoil, Ammo, Life, Damage |  | ✓ |
| Point Blank 2 | Recoil, Start&nbsp;Lamps | ✓ |  |
| Police Trainer | Recoil, Ammo, Life, Damage |  | ✓ |
| Rail Chase | Recoil, Start&nbsp;Lamps | ✓ |  |
| Rapid Fire | Recoil, Ammo, Life, Damage |  | ✓ |
| Revolution X | Recoil, Rumble | ✓ |  |
| Space Gun | Recoil | ✓ |  |
| Steel Gunner | Recoil, Ammo, Life, Damage | ✓<br><small>Recoil only</small> | ✓ |
| Steel Gunner 2 | Recoil, Ammo, Life, Damage | ✓<br><small>Recoil only</small> | ✓ |
| Teraburst | Recoil, Life, Damage |  | ✓ |
| Terminator 2 - Judgment Day | Recoil, Rumble | ✓ |  |
| Time Crisis | Recoil, Ammo, Life, Damage | ✓<br><small>Recoil only</small> | ✓ |
| Time Crisis II | Recoil, Ammo, Life, Damage |  | ✓ |
| Total Vice | Recoil, Ammo, Life, Damage |  | ✓ |
| Turkey Shoot | Recoil | ✓ |  |
| Under Fire | Recoil, Start&nbsp;Lamps | ✓ |  |
| Virtua Cop | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ |
| Virtua Cop 2 | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ |
| Vs. Duck Hunt | Recoil, Ammo, Life, Damage |  | ✓ |
| Zombie Raid | Recoil | ✓ |  |

## 4.6 Keisho

Checked on Keisho v0.9.64.

These games need only MESH and the emulator.

| Game | Outputs |
|:---|:---|
| Air Walkers | Start&nbsp;Lamps |
| Behind Enemy Lines | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| Cyber Troopers Virtual-On - Twin | Start&nbsp;Lamps |
| Cyber Troopers Virtual-On: Oratorio Tangram | Start&nbsp;Lamps |
| Daytona USA | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Daytona USA 2: Battle on the Edge | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Daytona USA 2: Power Edition | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Dead or Alive | Start&nbsp;Lamps |
| Desert Tank | Recoil, Rumble, Start&nbsp;Lamps, Other&nbsp;Lamps |
| Dirt Devils | Start&nbsp;Lamps |
| Dynamite Baseball | Start&nbsp;Lamps |
| Dynamite Baseball 97 | Start&nbsp;Lamps |
| Dynamite Cop | Start&nbsp;Lamps |
| Emergency Call Ambulance | Start&nbsp;Lamps |
| Fighting Vipers | Start&nbsp;Lamps |
| Fighting Vipers 2 | Start&nbsp;Lamps |
| Gunblade NY | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps |
| Hanguk Pro Yagu 98 | Start&nbsp;Lamps |
| Harley-Davidson and L.A. Riders | Start&nbsp;Lamps |
| The House of the Dead | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| INDY 500 Twin | Start&nbsp;Lamps, Other&nbsp;Lamps |
| L.A. Machineguns | Recoil, Rumble, Start&nbsp;Lamps |
| Last Bronx | Start&nbsp;Lamps |
| Le Mans 24 | Start&nbsp;Lamps, Other&nbsp;Lamps |
| The Lost World: Jurassic Park | Recoil, Rumble, Start&nbsp;Lamps |
| Magical Truck Adventure | Start&nbsp;Lamps |
| Manx TT Superbike - DX/Twin | Start&nbsp;Lamps |
| Motor Raid - Twin | Start&nbsp;Lamps |
| The Ocean Hunter | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps |
| Over Rev | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Pilot Kids | Start&nbsp;Lamps |
| Power Sled | Start&nbsp;Lamps |
| Rail Chase 2 | Life, Damage, Start&nbsp;Lamps |
| Royal Ascot II | Start&nbsp;Lamps |
| Scud Race / Sega Super GT - Twin/DX | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Sega Bass Fishing Deluxe | Start&nbsp;Lamps |
| Sega NetMerc | Rumble |
| Sega Rally 2: Sega Rally Championship | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Sega Rally Championship - Twin/DX | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Sega Ski Super G | Start&nbsp;Lamps |
| Sega Touring Car Championship | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Sega Water Ski | Start&nbsp;Lamps |
| Ski Champ | Start&nbsp;Lamps |
| Sky Target | Start&nbsp;Lamps |
| Sonic Championship | Start&nbsp;Lamps |
| Spikeout | Start&nbsp;Lamps |
| Spikeout Final Edition | Start&nbsp;Lamps |
| Star Wars | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Star Wars Trilogy Arcade | Start&nbsp;Lamps |
| Super GT 24h | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Top Skater | Start&nbsp;Lamps |
| Virtua Cop | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| Virtua Cop 2 | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| Virtua Fighter | Start&nbsp;Lamps |
| Virtua Fighter 2 | Start&nbsp;Lamps |
| Virtua Fighter 3 | Start&nbsp;Lamps |
| Virtua Racing | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Virtua Striker | Start&nbsp;Lamps |
| Virtua Striker 2 | Start&nbsp;Lamps |
| Virtua Striker 2 '98 | Start&nbsp;Lamps |
| Virtua Striker 2 '99.1 | Start&nbsp;Lamps |
| Wave Runner | Start&nbsp;Lamps |
| Wing War | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Zero Gunner | Start&nbsp;Lamps |

## 4.7 Supermodel

Checked on Supermodel v0.4-20261218-git-1e71a77.

These games need only MESH and the emulator.

| Game | Outputs |
|:---|:---|
| Air Walkers | Start&nbsp;Lamps |
| Behind Enemy Lines | Start&nbsp;Lamps |
| Cyber Troopers Virtual-On - Twin | Start&nbsp;Lamps |
| Daytona USA | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Daytona USA 2: Battle on the Edge | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Daytona USA 2: Power Edition | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Dead or Alive | Start&nbsp;Lamps |
| Desert Tank | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Dynamite Baseball | Start&nbsp;Lamps |
| Dynamite Baseball 97 | Start&nbsp;Lamps |
| Dynamite Cop | Start&nbsp;Lamps |
| Fighting Vipers | Start&nbsp;Lamps |
| Gunblade NY | Start&nbsp;Lamps |
| Hanguk Pro Yagu 98 | Start&nbsp;Lamps |
| The House of the Dead | Start&nbsp;Lamps |
| INDY 500 Twin | Start&nbsp;Lamps, Other&nbsp;Lamps |
| L.A. Machineguns | Recoil, Start&nbsp;Lamps |
| Last Bronx | Start&nbsp;Lamps |
| Le Mans 24 | Start&nbsp;Lamps, Other&nbsp;Lamps |
| The Lost World: Jurassic Park | Start&nbsp;Lamps |
| Manx TT Superbike - DX/Twin | Start&nbsp;Lamps |
| Motor Raid - Twin | Start&nbsp;Lamps |
| The Ocean Hunter | Recoil, Start&nbsp;Lamps |
| Over Rev | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Pilot Kids | Start&nbsp;Lamps |
| Power Sled | Start&nbsp;Lamps |
| Rail Chase 2 | Start&nbsp;Lamps |
| Royal Ascot II | Start&nbsp;Lamps |
| Scud Race / Sega Super GT - Twin/DX | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Sega Rally 2: Sega Rally Championship | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Sega Rally Championship - Twin/DX | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Sega Ski Super G | Start&nbsp;Lamps |
| Sega Touring Car Championship | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Sega Water Ski | Start&nbsp;Lamps |
| Sky Target | Start&nbsp;Lamps |
| Sonic Championship | Start&nbsp;Lamps |
| Star Wars | Start&nbsp;Lamps |
| Super GT 24h | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Top Skater | Start&nbsp;Lamps |
| Virtua Cop | Start&nbsp;Lamps |
| Virtua Cop 2 | Start&nbsp;Lamps |
| Virtua Fighter | Start&nbsp;Lamps |
| Virtua Fighter 2 | Start&nbsp;Lamps |
| Virtua Racing | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Virtua Striker | Start&nbsp;Lamps |
| Wave Runner | Start&nbsp;Lamps |
| Wing War | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Zero Gunner | Start&nbsp;Lamps |

## 4.8 Model 2 Emulator

Checked on Model 2 Emulator v1.1a and DemulShooter v17.10.

These games need DemulShooter.

| Game | Outputs |
|:---|:---|
| Behind Enemy Lines | Recoil, Ammo, Life, Damage, Rumble, Start&nbsp;Lamps |
| Gunblade NY | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps |
| The House of the Dead | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| Rail Chase 2 | Life, Damage, Start&nbsp;Lamps |
| Virtua Cop | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| Virtua Cop 2 | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |

## 4.9 Namco 2x Systems

Checked on Namco 2x Systems 0.12.1.

These games need only MESH and the emulator.

| Game | Outputs |
|:---|:---|
| Armadillo Racing | Start&nbsp;Lamps |
| Crisis Zone | Recoil |
| Time Crisis | Recoil |
| Time Crisis II | Recoil |
| Tokyo Wars | Recoil, Start&nbsp;Lamps |

## 4.10 Flycast

Checked on Flycast v2.7, U-Shoot v1.5 and DemulShooter v17.10.

| Game | Outputs | MESH | U&#8209;Shoot | DemulShooter |
|:---|:---|:---:|:---:|:---:|
| Confidential Mission | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps | ✓ | ✓ | ✓ |
| Death Crimson OX | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps | ✓ | ✓ | ✓ |
| The House of the Dead 2 | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps | ✓ | ✓ | ✓ |
| Lupin The Third - The Shooting | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps | ✓ | ✓ | ✓ |
| The Maze of the Kings | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps | ✓ | ✓ | ✓ |
| Ninja Assault | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps | ✓ | ✓ | ✓ |

## 4.11 Demul

Checked on Demul v0.7a 180428 and DemulShooter v17.10.

These games need DemulShooter.

| Game | Outputs |
|:---|:---|
| Brave Firefighters | Rumble, Start&nbsp;Lamps |
| Confidential Mission | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| Death Crimson OX | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| The House of the Dead 2 | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| Lupin The Third - The Shooting | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| The Maze of the Kings | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| Ninja Assault | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |

## 4.12 Cxbx-Reloaded (Chihiro)

Checked on Cxbx-Reloaded Chihiro-DS 1.0 and DemulShooter v17.10.

These games need DemulShooter.

| Game | Outputs |
|:---|:---|
| Ghost Squad | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| The House of the Dead 3 | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |
| Virtua Cop 3 | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |

## 4.13 TeknoParrot and PC-based lightgun games

Checked on TeknoParrot's OutputBlaster v0.28, U-Shoot v1.5 and DemulShooter v17.10.

| Game | Outputs | MESH | U&#8209;Shoot | DemulShooter |
|:---|:---|:---:|:---:|:---:|
| Akuma Mortis Immortal | Recoil, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Aliens: Armageddon | Recoil, Ammo, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Aliens Disco Safari | Recoil, Ammo, Rumble |  | ✓ | ✓ |
| Aliens: Extermination | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps | ✓<br><small>no Damage or Start&nbsp;Lamps</small> | ✓ | ✓ |
| Art Is Dead | Recoil |  | ✓ |  |
| Big Buck HD Wild | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ |  |
| Big Buck Hunter Reloaded | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ |  |
| Big Buck Hunter: Ultimate Trophy | Recoil |  | ✓ | ✓ |
| Block King Ball Shooter | Start&nbsp;Lamps |  | ✓ | ✓ |
| Blue Estate | Recoil, Ammo, Life, Damage |  | ✓ |  |
| Bug Busters | Ammo, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Bullseye Crackshot | Recoil, Start&nbsp;Lamps |  | ✓ |  |
| Castlevania: The Arcade | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Colt Wild West Shootout | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Cooper's 9 | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  |  | ✓ |
| DCOP | Recoil, Ammo, Life, Damage |  | ✓ | ✓ |
| Dino Invasion | Recoil, Ammo, Damage |  | ✓ | ✓ |
| Drakons Realm Keepers | Recoil, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Elevator Action: Death Parade | Recoil, Ammo, Life, Damage, Rumble |  | ✓ | ✓ |
| Elevator Action Invasion | Recoil, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Far Cry: Paradise Lost | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps |  |  | ✓ |
| Fire Hero 2023 | Recoil, Rumble, Start&nbsp;Lamps |  | ✓ |  |
| Friction | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Fright Fear Land | Recoil, Ammo, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Gaia Attack 4 | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Galaxy Rangers | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Gashaaaan | Start&nbsp;Lamps |  | ✓ |  |
| Gashaaaan Refills | Start&nbsp;Lamps |  | ✓ | ✓ |
| Ghost Squad Evolution | Recoil, Life, Damage, Start&nbsp;Lamps, Other&nbsp;Lamps | ✓<br><small>no Life or Damage</small> | ✓<br><small>no Other&nbsp;Lamps</small> | ✓<br><small>no Other&nbsp;Lamps</small> |
| Ghostbusters | Recoil |  |  | ✓ |
| Halo: Fireteam Raven | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Haunted Museum | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Haunted Museum 2 | Recoil, Ammo, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Heavy Fire: Afghanistan | Recoil, Ammo, Damage |  | ✓ | ✓ |
| Heavy Fire: Shattered Spear | Recoil, Ammo, Damage |  | ✓ | ✓ |
| Hot Shots Fire Rescue | Recoil, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| The House of the Dead 2 | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| The House of the Dead 3 | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| The House of the Dead 4 | Recoil, Ammo, Life, Damage, Rumble, Start&nbsp;Lamps | ✓<br><small>Recoil only</small> | ✓ | ✓ |
| The House of the Dead 4 Special | Recoil, Ammo, Life, Damage, Rumble, Start&nbsp;Lamps, Other&nbsp;Lamps |  | ✓ | ✓<br><small>no Other&nbsp;Lamps</small> |
| The House of the Dead: EX | Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| The House of the Dead Overkill | Recoil, Ammo, Life, Damage |  | ✓ | ✓ |
| House of the Dead Remake - Arcade Mod | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  |  | ✓ |
| House of the Dead: Scarlet Dawn | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps, Other&nbsp;Lamps |  | ✓ | ✓<br><small>no Other&nbsp;Lamps</small> |
| Jurassic Park Arcade | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps, Other&nbsp;Lamps | ✓<br><small>Start&nbsp;Lamps and Other&nbsp;Lamps only</small> | ✓<br><small>no Other&nbsp;Lamps</small> | ✓<br><small>no Other&nbsp;Lamps</small> |
| Lethal Enforcers 3 | Recoil, Ammo, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓<br><small>no Rumble</small> |
| Let's Go Island 3D | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps, Other&nbsp;Lamps | ✓<br><small>no Life, Damage or Rumble</small> | ✓<br><small>no Other&nbsp;Lamps</small> | ✓<br><small>no Other&nbsp;Lamps</small> |
| Let's Go Island: Lost on the Island of Tropics | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps | ✓<br><small>no Life or Damage</small> |  | ✓ |
| Let's Go Jungle! | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Let's Go Jungle! Special | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Luigi's Mansion Arcade | Recoil, Ammo, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Mad Bullets | Recoil, Ammo, Life, Damage |  | ✓ | ✓ |
| Mars Sortie | Recoil, Start&nbsp;Lamps |  | ✓ | ✓ |
| Mecha Tornado Arcade | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Mechanical Dinosaur | Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Medaru No Gunman | Recoil, Ammo |  | ✓ | ✓ |
| Men In Black: Arcade | Recoil, Damage, Rumble |  | ✓ | ✓ |
| Mission Impossible Arcade | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Mobile Suit Gundam: Spirits of Zeon | Recoil, Ammo, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Music Gun Gun 2 | Start&nbsp;Lamps |  |  | ✓ |
| Night Hunter Arcade 2 | Recoil, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Operation G.H.O.S.T. | Recoil, Start&nbsp;Lamps, Other&nbsp;Lamps | ✓ | ✓<br><small>no Other&nbsp;Lamps</small> | ✓<br><small>no Other&nbsp;Lamps</small> |
| Operation Wolf Returns: First Mission | Recoil, Ammo, Life, Damage |  | ✓ | ✓ |
| Plants vs. Zombies: The Last Stand | Recoil, Damage |  |  | ✓ |
| Point Blank X | Recoil, Ammo, Life, Start&nbsp;Lamps |  | ✓ | ✓ |
| Police Trainer 2 | Recoil, Ammo, Life, Damage |  |  | ✓ |
| Primeval Hunt | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ |  |
| Project Green Beat | Recoil |  |  | ✓ |
| Rabbids Hollywood Arcade | Recoil, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Raccoon Rampage | Recoil, Damage, Rumble |  | ✓ | ✓ |
| Rambo | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Raw Thrills Nerf Arcade | Recoil, Start&nbsp;Lamps |  | ✓ | ✓ |
| Reload | Recoil, Ammo |  | ✓ | ✓ |
| Robin Hood Arcade | Recoil, Start&nbsp;Lamps |  | ✓ | ✓ |
| SEGA Dream Raiders | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| SEGA Golden Gun | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Silent Hill Arcade | Recoil, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓<br><small>no Life or Damage</small> |
| Skull of Shadow | Recoil, Ammo, Life, Damage, Rumble |  | ✓ | ✓ |
| Target BRAVO | Recoil, Start&nbsp;Lamps |  | ✓ | ✓ |
| Target: Terror - GOLD | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Terminator Salvation | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Time Crisis 5 | Recoil, Ammo, Life, Damage |  |  | ✓ |
| Tomb Raider Arcade | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| Too Spicy | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  | ✓<br><small>no Ammo</small> | ✓ |
| Top Gun | Recoil, Ammo |  | ✓ |  |
| Top Gun 2 | Recoil, Start&nbsp;Lamps |  | ✓ |  |
| Transformers: Human Alliance | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps, Other&nbsp;Lamps | ✓<br><small>no Life, Damage or Rumble</small> | ✓<br><small>no Other&nbsp;Lamps</small> | ✓<br><small>no Other&nbsp;Lamps</small> |
| Transformers: Shadows Rising | Recoil, Life, Damage, Start&nbsp;Lamps |  | ✓ | ✓ |
| The Walking Dead | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps, Other&nbsp;Lamps | ✓<br><small>no Recoil, Life or Damage</small> | ✓<br><small>no Other&nbsp;Lamps</small> | ✓<br><small>no Other&nbsp;Lamps</small> |
| Wartran Troopers | Recoil, Ammo, Life, Damage, Start&nbsp;Lamps |  |  | ✓ |
| Wild West Shootout | Recoil, Ammo, Life, Damage |  | ✓ | ✓ |
| Wisdom Zombies | Recoil, Life, Damage, Rumble, Start&nbsp;Lamps |  | ✓ | ✓ |
| Zombie Crisis | Rumble, Start&nbsp;Lamps, Other&nbsp;Lamps |  | ✓ |  |

## 4.14 TeknoParrot's racing and other games

Checked on TeknoParrot's OutputBlaster v0.28.

These games need only MESH and the emulator.

| Game | Outputs |
|:---|:---|
| After Burner Climax | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Arctic Thunder | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Batman | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Battle Gear 4 | Start&nbsp;Lamps, Other&nbsp;Lamps |
| BattlePod | Other&nbsp;Lamps, Force&nbsp;Feedback |
| Cars | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Chase H.Q. 2 | Start&nbsp;Lamps, Other&nbsp;Lamps, Force&nbsp;Feedback |
| Crazy Ride | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Cruis'n Blast | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Daytona Championship USA | Start&nbsp;Lamps, Other&nbsp;Lamps, Force&nbsp;Feedback |
| Daytona Championship USA - NSE | Start&nbsp;Lamps, Other&nbsp;Lamps, Force&nbsp;Feedback |
| Dead Heat | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Dirty Drivin' | Other&nbsp;Lamps |
| The Fast and the Furious Drift | Start&nbsp;Lamps, Other&nbsp;Lamps |
| The Fast and the Furious SuperCars | Start&nbsp;Lamps, Other&nbsp;Lamps |
| GTI Club: Supermini Festa! | Start&nbsp;Lamps, Other&nbsp;Lamps, Force&nbsp;Feedback |
| H2Overdrive | Other&nbsp;Lamps |
| Harley-Davidson: King of the Road | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Hummer | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Hummer Extreme Edition | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Initial D: Arcade Stage 4 (Export) | Start&nbsp;Lamps, Other&nbsp;Lamps, Force&nbsp;Feedback |
| Initial D: Arcade Stage 5 (Export) | Start&nbsp;Lamps, Other&nbsp;Lamps, Force&nbsp;Feedback |
| Initial D: Arcade Stage 6 Double Ace | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Initial D: Arcade Stage 7 Double Ace Cross | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Initial D: Arcade Stage 8 Infinity | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Initial D: Arcade Stage Zero | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Initial D: Arcade Stage Zero Ver.2 | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Machstorm | Rumble, Other&nbsp;Lamps |
| Mario Kart: Arcade GP DX | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Moto GP (2015) | Start&nbsp;Lamps, Other&nbsp;Lamps |
| OutRun 2 Special Tours | Start&nbsp;Lamps, Other&nbsp;Lamps |
| R-Tuned: Ultimate Street Racing | Start&nbsp;Lamps, Other&nbsp;Lamps |
| SEGA Race TV | Start&nbsp;Lamps, Other&nbsp;Lamps |
| SEGA Racing Classic | Start&nbsp;Lamps, Other&nbsp;Lamps, Force&nbsp;Feedback |
| SEGA Rally 3 | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Sonic & SEGA All-Stars Racing | Start&nbsp;Lamps, Other&nbsp;Lamps, Force&nbsp;Feedback |
| Storm Racer G | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Super Bikes 2 | Start&nbsp;Lamps, Other&nbsp;Lamps |
| Virtua Tennis 4 | Start&nbsp;Lamps |
| Wacky Races | Start&nbsp;Lamps, Other&nbsp;Lamps, Force&nbsp;Feedback |
| Wangan Midnight Maximum Tune 5 | Other&nbsp;Lamps, Force&nbsp;Feedback |
| Wangan Midnight Maximum Tune 5DX | Other&nbsp;Lamps, Force&nbsp;Feedback |
| Wangan Midnight Maximum Tune 5DX+ | Other&nbsp;Lamps, Force&nbsp;Feedback |
| Wangan Midnight Maximum Tune 6 | Other&nbsp;Lamps, Force&nbsp;Feedback |
| Wangan Midnight Maximum Tune 6R | Other&nbsp;Lamps, Force&nbsp;Feedback |

## 4.15 RPCS3 (System 357)

Checked on RPCS3 v0.0.27, U-Shoot v1.5 and DemulShooter v17.10.

| Game | Outputs | U&#8209;Shoot | DemulShooter |
|:---|:---|:---:|:---:|
| Dark Escape 4D | Recoil, Rumble, Start&nbsp;Lamps | ✓ | ✓ |
| Deadstorm Pirates: Special Edition | Recoil, Rumble, Start&nbsp;Lamps | ✓ | ✓ |
| Razing Storm | Recoil, Rumble, Start&nbsp;Lamps |  | ✓ |
| Sailor Zombie | Recoil, Rumble, Start&nbsp;Lamps | ✓ | ✓ |

## 4.16 PCSX2

Checked on PCSX2 (Nixxou) V1.1. The version of PCSX2 is not recorded.

| Game | Outputs | MESH | Nixxou's build |
|:---|:---|:---:|:---:|
| Dino Stalker | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Endgame | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Guncom 2 | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Gunfighter 2 - Legend of Jesse James | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Gunvari Collection + Time Crisis with Guncon2 | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Ninja Assault | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Resident Evil - Dead Aim | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Resident Evil Gun Survivor 2 - Code Veronica | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Starsky & Hutch | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Time Crisis - Crisis Zone | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Time Crisis 2 | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Time Crisis 3 | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Vampire Night | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |
| Virtua Cop - Elite Edition | Recoil, Ammo | ✓ | ✓<br><small>no Ammo</small> |

## 4.17 PCSX2x6 (System 246 and 256)

Checked on PCSX2x6 v0.2.22 and U-Shoot v1.5.

| Game | Outputs | MESH | U&#8209;Shoot |
|:---|:---|:---:|:---:|
| Cobra The Arcade | Recoil, Ammo, Life, Damage | ✓ | ✓ |
| Time Crisis 3 | Recoil, Ammo, Life, Damage | ✓ | ✓ |
| Time Crisis 4 | Recoil, Ammo, Life, Damage, Other&nbsp;Lamps | ✓<br><small>no Other&nbsp;Lamps</small> | ✓ |
| Vampire Night | Recoil, Ammo, Life, Damage | ✓ | ✓ |

## 4.18 DuckStation

Checked on DuckStation (Nixxou) V1.3.

These games need Nixxou's build.

| Game | Outputs |
|:---|:---|
| Crypt Killer | Recoil |
| Die Hard Trilogy | Recoil |
| Die Hard Trilogy 2 - Viva Las Vegas | Recoil |
| Elemental Gearbolt | Recoil |
| Extreme Ghostbusters - The Ultimate Invasion | Recoil |
| Ghoul Panic | Recoil |
| Gunfighter - The Legend of Jesse James | Recoil |
| Guntu - Western Front June, 1944 - Tetsu no Kioku | Recoil |
| Horned Owl | Recoil |
| Judge Dredd | Recoil |
| Lethal Enforcers | Recoil |
| Lethal Enforcers I & II | Recoil |
| Maximum Force | Recoil |
| Mighty Hits Special | Recoil |
| Moorhen 3 - Chicken Chase | Recoil |
| Moorhuhn 2 - Die Jagd Geht Weiter | Recoil |
| Moorhuhn X | Recoil |
| Point Blank | Recoil |
| Point Blank 2 | Recoil |
| Point Blank 3 | Recoil |
| Policenauts | Recoil |
| Rescue Shot | Recoil |
| Resident Evil - Survivor | Recoil |
| Simple 1500 Series Vol. 24 - The Gun Shooting | Recoil |
| Simple 1500 Series Vol. 63 - The Gun Shooting 2 | Recoil |
| Star Wars - Rebel Assault II - The Hidden Empire | Recoil |
| Time Crisis | Recoil |
| Time Crisis - Project Titan | Recoil |

## 4.19 Dolphin

Checked on Dolphin (Nixxou) V1.3b. The version of Dolphin is not recorded.

| Game | Outputs | MESH | Nixxou's build |
|:---|:---|:---:|:---:|
| Arcade Shooting Gallery | Recoil |  | ✓ |
| Attack of the Movies 3-D | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Big Buck Hunter Pro | Recoil, Rumble | ✓<br><small>no Rumble</small> | ✓ |
| Chicken Blaster | Recoil, Rumble |  | ✓ |
| Chicken Shoot | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Cocoto Magic Circus | Recoil, Rumble | ✓<br><small>no Rumble</small> | ✓ |
| The Conduit | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Conduit 2 | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Dead Space: Extraction | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Deer Drive Legends | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Dino Strike | Recoil, Rumble | ✓<br><small>no Rumble</small> | ✓ |
| Eco Shooter - Plant 530 | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Fast Draw Showdown | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Ghost Squad | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Gunblade NY & L.A. Machineguns Arcade Hits Pack | Recoil, Rumble | ✓<br><small>no Rumble</small> | ✓ |
| Gunslingers | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Heavy Fire - Black Arms | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Heavy Fire - Special Operations | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Heavy Fire: Afghanistan | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| The House of the Dead 2 & 3 Return | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| The House of the Dead: Overkill | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Jurassic: The Hunted | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Link's Crossbow Training | Recoil, Rumble | ✓<br><small>no Rumble</small> | ✓ |
| Mad Dog McCree: Gunslinger Pack | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Martian Panic | Recoil, Rumble | ✓<br><small>no Rumble</small> | ✓ |
| Medal of Honor: Heroes 2 | Recoil, Rumble | ✓<br><small>no Rumble</small> | ✓ |
| Nerf N-Strike | Recoil, Rumble |  | ✓ |
| Nerf N-Strike Elite | Recoil, Rumble |  | ✓ |
| North American Hunting Extravaganza 2 | Recoil, Rumble |  | ✓ |
| NPPL Championship Paintball 2009 | Recoil, Rumble |  | ✓ |
| Pheasants Forever: Wingshooter | Recoil, Rumble |  | ✓ |
| Pirate Blast | Recoil, Rumble |  | ✓ |
| Rayman: Raving Rabbids | Recoil, Rumble | ✓<br><small>no Rumble</small> | ✓ |
| Rayman Raving Rabbids 2 | Recoil, Rumble | ✓<br><small>no Rumble</small> | ✓ |
| Rayman: Raving Rabbids: TV Party | Recoil, Rumble | ✓<br><small>no Rumble</small> | ✓ |
| Reload | Recoil, Rumble |  | ✓ |
| Remington Great American Bird Hunt | Recoil, Rumble | ✓<br><small>no Rumble</small> | ✓ |
| Remington Super Slam Hunting: Africa | Recoil, Rumble | ✓<br><small>no Rumble</small> | ✓ |
| Remington Super Slam Hunting: Alaska | Recoil, Rumble |  | ✓ |
| Remington Super Slam Hunting: North America | Recoil, Rumble |  | ✓ |
| Resident Evil: The Darkside Chronicles | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Resident Evil: The Umbrella Chronicles | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Sin & Punishment: Star Successor | Recoil, Rumble |  | ✓ |
| Sniper Elite | Recoil, Rumble |  | ✓ |
| Target: Terror | Recoil, Ammo, Rumble | ✓<br><small>no Rumble</small> | ✓<br><small>no Ammo</small> |
| Top Shot Arcade | Recoil, Rumble |  | ✓ |
| Top Shot Dinosaur Hunter | Recoil, Rumble |  | ✓ |
| Wicked Monsters Blast! | Recoil, Rumble |  | ✓ |
| Wild West Guns | Recoil, Rumble |  | ✓ |
| Wild West Shootout | Recoil, Rumble |  | ✓ |
| Zombie Panic in Wonderland | Recoil, Rumble |  | ✓ |

<!-- output tables end -->

---

# 5. Getting started and the Setup Wizard

**Mode: Basic and Advanced.**

The first time MESH starts, it opens the Setup Wizard. The wizard asks what you have, and sets MESH
up to suit. This chapter explains each step, and what happens before and after. For the short path
through it, please see [Quick Setup](#1-quick-setup).

| Part | What it covers |
|---|---|
| [First launch](#51-first-launch) | Leaving the wizard, coming back to it, and what MESH may ask as it starts |
| [The wizard, step by step](#52-the-wizard-step-by-step) | What each of its twelve steps sets |
| [After the wizard](#53-after-the-wizard) | What Finish does, and what comes next |
| [Finish Setting Up](#54-finish-setting-up) | The list MESH shows after you import settings or update MESH |

## 5.1 First launch

Your choices in the wizard apply once you press **Finish** on its Summary step and close the Support
MESH step after it.

- **To leave it for now,** press **Set Up Later**. You can use MESH without it, and the wizard
  doesn't open by itself again. Home's Getting started list keeps **Finish the Setup Wizard** at its
  top.
- **To run it again,** press **Setup Wizard** on Home or in Settings > MESH. Once you have finished
  a setup, your settings are filled in and Set Up Later reads **Cancel**.
- **If you close it with choices not applied,** it asks first. **Return to the Wizard** keeps what
  you entered, and **Close and Discard Changes** drops it.
- **Page Defaults** puts a step back to the answers a new install starts with. It is on each step
  from Appearance to Final Settings.
- **If a step is longer than the window,** **More below** and **More above** move you through it.

**What is kept without Finish.** These apply as soon as you do them, and stay if you close the
wizard. They are your acceptance of the licence, a supporter key, any import, a board's settings
changed in Configure Board, Add Pulse Strip, Piper's downloads, and a frontend's folder and its Set
Up, Install or Remove.

**If you set devices up before you run the wizard,** the switch at the top of its Peripherals or
Lighting step starts on. It does too if a program such as MAMEhooker or DOFLinx is set up for that
step. Finish turns off MESH's control of a step you leave off.

### A settings file missing or damaged

If one of MESH's main settings files is missing or damaged, MESH makes it again with its default
settings. It keeps a damaged one beside it, with a name ending in `.bad`. Once MESH has started, it
lists each file it made again. Press **Run Setup Wizard**, or **Keep Default Settings**.

**More detail**

- **If another program holds a file open,** MESH leaves it as it is. It saves no change to that file
  until MESH starts again.
- **If MESH can't save a settings file while it runs,** a notification names it. Your changes are
  then lost when MESH closes, unless a later save works.

### Accepting the licence

MESH is free for personal use under the MESH End-User Licence. You accept it on the wizard's Licence
step, once for each settings folder.

If it hasn't been accepted and the wizard doesn't open, or the licence has changed since, a window
shows it before MESH starts your devices and programs. The same window shows as you close the wizard
without accepting.

- **Accept** records it, and MESH carries on.
- **Close MESH** closes MESH, and it asks again the next time it starts.

**More detail**

- **If MESH starts minimised,** its window comes back to ask.
- **While it waits,** calls from a frontend wait too. Live control commands other than `-show` and
  `-shutdown` are refused.
- **Where it is kept.** In `licence-acceptance.json` in MESH's Settings folder, so a portable copy
  asks for itself. A Settings Bundle leaves it out. Nothing is sent anywhere.
- **With no window,** such as MESH running as a service, it asks nothing.

### Coming from the MSOP Configurator

MESH takes the place of the MSOP Configurator, and doesn't carry its settings over. If MESH finds
the Configurator's settings folder, `MSOPsettings`, it deletes the folder and says so once MESH has
started, after the wizard if that opens. If it can't delete the folder, it tries again each time it
starts. On Windows, it also deletes the Configurator itself from MESH's own folder.

On Windows, if you put MESH in the Configurator's folder and `MSOPsettings` is there too, MESH
starts in [Portable storage](#294-storage-modes), unless you have set
MESH up as Standard on this PC or it can't write to the Configurator's folder.

## 5.2 The wizard, step by step

The wizard takes you through 12 steps, in this order.

| Step | What it sets |
|---|---|
| 1. [Welcome to MESH](#welcome-to-mesh) | Nothing, unless you import settings or add a supporter key |
| 2. [Licence](#licence) | Your acceptance of the licence |
| 3. [Appearance](#appearance) | The theme, and Basic or Advanced |
| 4. [Games](#games) | Your emulators |
| 5. [Peripherals](#peripherals) | Your lightguns, wheels, pedals, gamepads and joysticks |
| 6. [Lighting](#lighting) | Your LED controllers, and LEDBlinky, Pixelcade and DOFLinx if you use them |
| 7. [Voice Speech](#voice-speech) | Whether each game's controls are read aloud |
| 8. [Frontend](#frontend) | What you launch games from, and Panel View |
| 9. [Startup](#startup) | How MESH starts and closes |
| 10. [Final Settings](#final-settings) | Which other programs MESH sets up for you |
| 11. [Summary](#summary) | Nothing. It sums up what Finish will apply |
| 12. Support MESH | Nothing. It shows [after Finish](#53-after-the-wizard) |

On a first run, you can leave any step after Licence as it is, and set it up later on its own page.
If something holds **Next**, a line beside it says what. Most programs a step asks about have a
**Website** or **GitHub** button beside their name.

### Welcome to MESH

If you are new to MESH, press **Next**.

- **Discord** opens MESH's Discord server, for questions.
- **If you have used MESH before,** bring its settings in with **Import MESH Settings Bundle** or
  **Import from a MESH Folder**. It asks before it replaces this MESH's settings, then closes MESH,
  so open it again. These are the same imports as in [Backup &
  Restore](#backup--restore).
- **If you support MESH,** add the key from your email with **Paste Supporter Key** or **Open Key
  File** ([The Supporter Edition](#24-the-supporter-edition)). With a key added, you have **Change
  Supporter Key** and a red bin that removes it, after asking.

![The Setup Wizard's Welcome to MESH step.](manual/images/wizard-welcome.png)

**More detail**

- **After an import with MESH Itself in it,** the wizard counts as finished. [Finish Setting
  Up](#54-finish-setting-up) then lists the programs the settings use, for you to choose which ones
  MESH sets up.
- **On a screen smaller than 1024 by 768,** a note says that MESH's editing pages are made for a
  larger one. Everything still works. The note goes once you have finished a setup.

### Licence

Read the MESH End-User Licence, turn on **I accept the MESH End-User Licence** and press **Next**.
Your acceptance is saved at once. When you run the wizard again, the switch is on and greyed, with
the day you accepted it. You can read it again in Help > About > Licence.

### Appearance

This step sets how MESH looks and how much it shows.

| Setting | Choices | Default |
|---|---|---|
| Theme | **Match System**, **Dark Theme** or **Light Theme** | Match System |
| Mode | **Basic** or **Advanced** ([Basic and Advanced mode](#6-basic-and-advanced-mode)) | Basic |

The theme changes as you click. MESH's own pages change mode at Finish. The wizard has every choice
in Basic too, with some under **Show advanced options**.

### Games

Turn on each emulator you use. All are off on a new install, and you can set any of them up later on
the [Emulators tab](#19-the-emulators-tab).

| Switch | What it asks for | What it is for |
|---|---|---|
| **I use MAME** | The folder of each MAME | MESH reads its games' outputs. **Install the MAME State Output Project (MSOP)**, on by default, adds outputs to more of them |
| **I use RetroArch** | The folder with `retroarch.cfg` | RetroArch's colours ([RetroArch](#195-retroarch)) |
| **I use Dolphin**, **DuckStation**, **Flycast**, **Keisho** or **Supermodel** | The emulator's folder | MESH can say whether it sends its outputs |
| **I use Namco 2x Systems** | The emulator's folder | MESH says which of its games are there. They send their outputs with nothing to turn on |
| **I use PCSX2** | PCSX2's folder | MESH can tell when a PlayStation 2 game pauses, and reads recoil and ammo in some lightgun games. With none given, it looks in PCSX2's usual data folder |
| **I use TeknoParrot** | The folder with `TeknoParrotUi.exe` | Home names its games, and Health Checks finds games with outputs off |

**To add a folder,** press **Search**. Each one MESH finds has a row of its own. You can also press
**+ Add Another MAME Folder**, or the same button for another emulator, and then **Browse**. The bin
takes a row out of this setup, and asks first if it has a folder. The first row stays.

![The Setup Wizard's Games step with a MAME install found.](manual/images/wizard-games.png)

**More detail**

- **Search for MAME** finds MAME on its own and the MAME a frontend carries, such as RetroBat's. It
  always finds one that is running, except for Batocera's own ([MAME on
  Batocera](#mame-on-batocera)).
- **A MAME folder that isn't right** holds Next until you fix, clear or remove it. MAME has to be
  v0.200 or higher. A folder that isn't RetroArch's holds Next too. If RetroArch hasn't made its
  `retroarch.cfg` yet, you can still go on. The other emulators' folders are optional and never do.
- **Each folder's name** is the folder's own until you type another ([Adding your
  emulators](#191-adding-your-emulators)).
- **A MAME's row** also has its folder layout, which MESH works out. You can set it to Standard,
  RetroBat or Custom.
- **A new MAME** starts with its output mode on Network.
- **A MAME already in MESH** keeps its settings if you remove or clear its row here. To remove it
  from MESH, visit Emulators > MAME. It asks first, as its settings and paths go with it.
- **A MAME core in RetroArch** can't run the MSOP Plugin.
- **Up to nine** of each emulator can be added. A MAME in MESH with no row here counts too, and Next
  waits while your rows would take it past nine. TeknoParrot has one folder.
- **DuckStation and TeknoParrot** are greyed on Linux and macOS, as they run on Windows only.
  Dolphin is greyed on macOS, where it keeps a game's memory private.

### Peripherals

Turn on **I have lightguns or force feedback devices, or plan to**. Then add your devices in one of
two ways.

- **Scan Peripherals** finds what is plugged in. Guns, wheels and pedals start ticked. Tick a
  gamepad or joystick if it is one you play with, and untick what you don't want. Pick each one's
  player, then press **Add Selected** ([Devices](#141-devices)).
- **By hand,** turn on a player's Lightgun, Wheel, Pedals, Gamepad or Joystick, and pick its
  profile. A lightgun may also ask for its COM port or address. **+ Add Player 2** adds the next
  player, up to four.

![The Setup Wizard's Peripherals step with peripherals switched on.](manual/images/wizard-peripherals.png)

These are under **Show advanced options** in Basic.

| Setting | What it does | Default |
|---|---|---|
| **Who controls your peripherals?** | MESH runs them, or an external program runs your Hooker INI files. That one needs the program's folder before you can go on ([Hardware Control](#21-hardware-control)) | MESH |
| **Confirm Connection at Game Start and End** | Each gun the game uses rumbles, then recoils, so you can feel that MESH has it. [Device Behaviour](#device-behaviour) has this and the rest in full | On |
| **Aspect Ratio After a Lightgun Game** | What each gun is set to afterwards, so it aims true on your menu | 16:9 |
| **Lightgun Rapid-Fire Recoil Reduction** | Skips some recoils in a game that fires faster than a gun can | On |
| **Empty Magazine Slide Hold** | Holds a gun's solenoid open after the last shot, until you reload | On |
| **Ammo Count Recoil Ladder** | Shows the bullets left on a gun's side LEDs, if it has them | On |

**More detail**

- **For a Sinden lightgun that runs through the Sinden software,** the step also asks for that
  software's folder, and whether MESH starts and closes it. A folder with no settings file MESH can
  read holds Next.
- **[Encoders](#encoder)** aren't peripherals. The Lighting step's scan finds one
  with LED control, and you set each up on Control Panel > Encoders after the wizard.
- **If nothing drives your peripherals,** as with Nothing on Hardware Control, the switch starts off
  until you have finished a setup, and Finish leaves your players as they are. If you also give
  LEDBlinky the LED controllers the whole time, Finish turns MESH's control on and sets Player Count
  to 0 instead. It keeps your players' settings.
- **Once you have finished a setup,** Finish with the switch off sets Player Count to 0.
- **If the switch is on and you have neither scanned nor added anything,** a line beside Next
  reminds you to scan. You can still go on. The Lighting step does the same.

### Lighting

Turn on **I have LED controllers or cabinet lighting, or plan to**, then press **Scan LED
Controllers**. It looks on USB and your network, and finds arcade encoders with LED control too.
Each [LED controller](#led-controller) starts ticked, except a Pulse strip on
another computer. Untick any you don't want, pick the player for a GP2040-CE and press **Add
Selected**. The list is a window named Discovered LED Controllers. Finish adds them.

![The Setup Wizard's Lighting step with lighting switched on.](manual/images/wizard-lighting.png)

| Setting | What it does | Default |
|---|---|---|
| **Let MESH Drive the Lights** | MESH lights your LED controllers. With the LEDBlinky switch on, Lights the LED Controllers sets it for you | On |
| **Enable Game Colours** | Lights your controls in each game's colours | On |
| **No Joystick or Button Colours in Lightgun Games** | Leaves the joysticks and buttons 1 to 8 without colours in a lightgun game | Off |
| **Enable Combos** | Plays effects for button combos | On |
| **Lighting Travel Direction** | Which way effects cross your panel | Right |
| **Idle**, **MESH Startup**, **MESH Shutdown**, **Game Launch** and **Game Exit Animation** | Play an animation at each of those times. Under **Show advanced options** in Basic | On |

[Lighting Settings](#18-lighting-settings) explains these, and has the rest. LEDBlinky, Pixelcade and
DOFLinx are below them on the step. They show once **I have LED controllers or cabinet lighting, or
plan to** is on, even if a Pixelcade marquee is all you have.

**More detail**

- **Each board you added** is listed under the button, with its player if it has one, and a red bin
  to take it off.
- **A GP2040-CE's player** is the seat it is for. Its lights and keys are that player's, and Finish
  lays out their panel from the board.
- **Show Map**, on a Brook x RPEG or a GP2040-CE, shows its wiring as the board reports it. It is
  read again when you close Configure Board.
- **Configure Board**, on a Brook x RPEG, an I-PAC Ultimate I/O or a U-HID, opens [its
  settings](#13-encoders). A change there goes to the board, not to Finish.

#### LEDBlinky

If you use [LEDBlinky](#ledblinky-2) or have used it, turn on **I previously used or
currently use LEDBlinky**. Set its folder with **Search** or **Browse**, then pick who lights your
LED controllers in **Lights the LED Controllers**.

| Choice | Who lights them |
|---|---|
| **MESH** | MESH, the whole time. This is the default |
| **MESH during play, LEDBlinky between games** | They take turns |
| **LEDBlinky during play, MESH between games** | They take turns the other way round |
| **LEDBlinky** | LEDBlinky, the whole time |

Only MESH's lights react to what happens in each game. [LEDBlinky](#214-ledblinky) on
Hardware Control has the same choices.

You can bring your LEDBlinky files across too. The step says how many games MESH already has colours
for, so you can judge whether you need to.

| Button | What it brings in |
|---|---|
| **Import LEDBlinky Colors.ini** | One platform's game colours |
| **Import LEDBlinky Controls** | Your colours and the names of each game's controls, for every emulator in the file |
| **Import LEDBlinky Input Map** | Your boards' maps. For each board, you pick to add it as an LED controller, use its map for one you have, or skip it |

**More detail**

- **If LEDBlinky lights them between games,** Start LEDBlinky with MESH turns on, so it has them
  before the first game. With **LEDBlinky during play, MESH between games**, Next waits for its
  folder. A folder without `LEDBlinky.exe` holds Next with any choice.
- **The Input Map import** shows with every choice but LEDBlinky the whole time.
- **The colour imports** show while MESH lights your games. They ask which platform each part of the
  file is for. A game that already has the file's colours is left as it is. If they would replace
  colours or names of your own, MESH asks first, and keeps a copy of your file beside it with `.old`
  after its name.
- **A board can be added** only if MESH has a profile for it. One with no labelled ports is left
  out.
- **Each import takes only its own file,** or a renamed copy of it.
- **On Linux and macOS,** the folder and LEDBlinky's own choices are greyed, as it is a Windows
  program. The imports still work.

#### Pixelcade

Turn on **I have a Pixelcade marquee or a Pulse strip to add**.

1. Type the address and port of the computer that runs Pixelcade's software (pixelweb), or press
   **Search**. Leave the address blank for this computer.
2. Press **Test** to see what pixelweb has.
3. In **Shows the Marquee**, pick MESH, Your Frontend, LEDBlinky or DOFLinx
   ([Pixelcade](#217-pixelcade)).
4. If you have a Pulse strip, press **Add Pulse Strip**. It adds the strip as an LED controller,
   with a light for each zone you turned on in Pixelcade's Companion.

If no light is added, check that the strip is enabled and that Pixelcade's software is up to date.
With no zones set up, you map the strip's lights yourself in Edit Lights.

#### DOFLinx

On Windows, turn on **I use DOFLinx**, which is marked Experimental, and set the folder that has
`DOFLinx.exe`, with **Search** or **Browse**. The line under it says whether DOFLinx is there. On
Linux and macOS, the settings below are greyed with the reason.

| Setting | What it does | Default |
|---|---|---|
| **DOFLinx Lights Its Own Games** | DOFLinx lights each MAME game that has a DOFLinx file | On |
| **Allow DOFLinx to Drive All LED Controllers** | Gives it every LED controller it supports in those games. Off, it has only Pixelcade and the Pulse strips, and MESH lights the rest | Off |
| **Games Without a DOFLinx File** | MESH Lights Them, or DOFLinx Lights Them | MESH Lights Them |

These are greyed while LEDBlinky lights any of your LED controllers, and the last two need the first
one on. [DOFLinx](#215-doflinx) on Hardware Control has these too, with LED
Controllers Kept From DOF.

### Voice Speech

Turn on **Read Control Labels Aloud After a Game Launches** to hear each game's controls as it
starts. It is off by default.

| Setting | What it is | Default |
|---|---|---|
| **Voice Engine** | System Voices or Piper AI Voices | System Voices |
| **Voice** | The voice that reads. **Test** reads "Button 1, Fire" with your choices here | System Default |
| **Voice Volume** | From 0 to 100% | 100% |
| **Read Again Hotkey** | A key that reads them again | None |

**For Piper AI Voices,** press **Set Up Piper** if it shows. It downloads Piper and a voice model
to start with, then picks it. If Piper is there with no voice model, press
**Download a Voice Model** to pick one.

**More detail**

- **The downloads** start at once, and the button shows the size. The line under it shows how far it
  has got. Next waits for them while Piper AI Voices is picked.
- **If Piper can't read with the voice you picked,** a line under Voice gives the reason.
- **Piper's folders, Another Program and Voice Speed** are on Settings > MESH > Voice Speech ([Voice
  Speech](#voice-speech-1)).

### Frontend

If you launch your games from a [frontend](#frontends), turn on **I use a frontend
to launch my games**. Press **Search for Frontends**, which turns on any it finds, or turn yours on
in the list.

Each one you turn on shows the steps that point it at MESH, and when MESH last heard from it. Some
have a **Set Up** or **Install** button that does it for you, at once. Most have a button that
copies what to set. [Setting up your frontend](#274-setting-up-your-frontend) covers
each one.

| Setting | What it does | Default |
|---|---|---|
| **Close MESH When the Frontend Closes** | Closes MESH along with your frontend | Off |
| **Keep Games Running When Their Launcher Closes** | Keeps a game's outputs and lights going if the program that started it closes first | On |
| **Show Panel View** | Shows a picture of your panel over a game | On |
| **Panel View Hotkey** | The key that shows it, and hides it again | None |
| **Show When a Game Pauses** | Shows it as a game pauses, if the emulator or your frontend tells MESH of the pause | Off |
| **When Your Frontend Pauses** | Beside Its Menu (on the right or the left), For 5 Seconds or Don't Show. It is greyed unless Show When a Game Pauses is on | Beside Its Menu (on the right) |
| **Show Game Colours on Unlit Controls** | Draws the colour of a control with no light too | On |

The first two show once you turn on I use a frontend to launch my games. The rest need Show Panel
View on. [Panel View](#panel-view) has the rest of its settings.

**More detail**

- **Official** beside a frontend means MESH supports it in full, which is LaunchBox and BigBox.
  **Experimental** means its steps come from the frontend's own documentation.
- **For LaunchBox,** you can also pick which of MESH's platforms each of its own is.

### Startup

These say when MESH starts and where it stays.

| Setting | What it does | Default |
|---|---|---|
| **Start MESH Automatically on Login** | Starts MESH as you log in. It suits a cabinet | Off |
| **Start MESH Minimised** | Starts it in the tray | Off |
| **Keep MESH Running in the Background** | Hides MESH to the tray when you minimise it | On |
| **Closing MESH Hides it to the Tray** | Hides it there when you close its window too | Off |
| **Show MESH Notifications** | Shows a short note, such as when a game is detected or an update arrives | On |

MESH recommends Keep MESH Running in the Background and Show MESH Notifications. With the first one
off, Start MESH Minimised starts it on the taskbar, and closing the window closes MESH.

If your Linux desktop has no tray, MESH goes to the taskbar instead. [Background
Services](#background-services) tells you how to close it there.

### Final Settings

![The Setup Wizard's Final Settings step.](manual/images/wizard-final-settings.png)

**Automatically Install and Update the MSOP Plugin** is on by default. Finish puts the plugin and
its game database on your MAMEs, and turns [Automatic Updates](#194-mame) on. With
it off, Automatic Updates stays as it was. It shows if you use MAME and the plugin, and Finish sets
up a MAME or one has the plugin already.

**Set Up Other Programs at Finish** lets MESH change the settings of the programs you chose, so that
they work with it. Each one with something to change has a row and a switch. The switches start on,
so turn off any you want left alone. The row says exactly what changes, such as "In retroarch.cfg,
Network Commands goes from off to on". Its tooltip has the whole path of the file. MESH keeps a copy
of each file first.

| Program | What its row does |
|---|---|
| **A frontend** | The same as its Set Up or Install on the Frontend step |
| **RetroArch** | Turn On RetroArch's Network Commands, in your first RetroArch folder |
| **PCSX2** | Turn On PCSX2's PINE |
| **Dolphin, DuckStation, Flycast, Keisho, Supermodel and TeknoParrot** | The same as Set Up on [the emulator's page](#19-the-emulators-tab) |
| **The Sinden software** | Apply Recommended Sinden Settings ([Sinden Software](#218-sinden-software)). It needs the folder set on the Peripherals step |

**Navigation** has Show Back Button and Mouse Back and Forward Buttons, both on by default, and Back
Key, which starts at (none). You can change all three later on Settings > MESH > Application
([Navigation](#navigation)).

**More detail**

- **If you set a value yourself,** or another program did, the row says so. Turn that row off to
  keep it.
- **A greyed switch** means the program is set up already, if it is on, or that MESH can't set it
  up, with the reason. **Auto** after its name means MESH turns this switch on or off for you.
- **Sinden's switch** starts off if turning it on would accept Sinden's recoil terms. Its line says
  where to read them.
- **A program you leave off** isn't asked about again unless you import settings, and starts off
  when you run the wizard again. So does one you took MESH out of with Remove, or pressed Leave It
  on. You can still set it up on its own page.
- **Dolphin and DuckStation** are set up on Windows only, for Nixxou's builds. TeknoParrot's turns
  on Enable Outputs in each of its games. Flycast's also turns on its core in each RetroArch that
  has it.
- **A frontend MESH can't set up** has a row that says what to set by hand. The row of one set up by
  a script says that MESH adds files of its own.
- **Next waits** while MESH is still checking a program.

### Summary

This sums up what Finish will apply, in a section for each step. It names each LED controller you
added, with its player, and each program Finish will set up. **What to do next** lists what is left
for you, such as the page for a program you left off, and Set Up Panel. To change something, press
**Back**. If it is right, press **Finish**.

![The Setup Wizard's Summary step.](manual/images/wizard-summary.png)

## 5.3 After the wizard

Once you press **Finish**, this happens in order.

1. **Support MESH** shows, the last step. Press **Close** to go on. **Donate / Tip** opens the Ko-fi
   page and leaves the wizard open, and **Add Supporter Key** adds a key.
2. **MESH applies your choices** as the wizard closes, and says so over the window until it is done.
3. **Set Up Panel opens** if one of its steps is left, whether or not your controls have lights. It
   opens on the first step left. On a first setup that is usually Describe Panel, where you say what
   each player's panel has. Nothing lights until you press a step's button ([Set Up
   Panel](#10-set-up-panel)).
4. **The Setup Health Check** shows how your setup stands, then what Finish did to each program and
   whether it ended a pause of your peripherals. If Set Up Panel opens, the check waits until you
   close it with every step done, and you see what Finish did first. Home's Getting started list
   shows the same checks meanwhile.

From then on, Home's [Getting started](#71-getting-started) list is your guide. To try
your setup, see [Check it works](#14-check-it-works).

**If a program was still open at Finish,** MESH doesn't change it yet. Home has a row for it. Close
the program, and its **Set Up** button works within about five seconds.

**More detail**

- **Which programs wait.** RetroArch, PCSX2, the Sinden software and each emulator MESH sets up. Of
  the frontends, LaunchBox, CoinOps and HyperSpin do, and the rest are set up while they are open.
- **A folder that doesn't answer in time,** such as on a network drive that is off, waits on Home
  too. MESH gives each program's folder 8 seconds to answer. A program waits there too if MESH is
  still changing its settings from an earlier press.
- **A MAME folder** has 5 seconds. One that hasn't answered shows on Emulators > MAME once it does,
  with the output mode it would have had. The plugin isn't put on it, so the report names it and
  Home's MAME and MSOP box offers the install.
- **A hooker program's folder** has 5 seconds for its INI files. If it doesn't answer, they are left
  as they were and the report says so.
- **When a waiting row goes.** Once the program is set up, once you press **Leave It**, or once you
  turn the program off. It is kept if MESH closes and starts again.
- **The Support MESH step** also lists MESH's supporters and licensees, and has **MESH Licensees**
  and **Discord** buttons. With a key added, it says which settings only a supporter can change.

## 5.4 Finish Setting Up

This list asks which of your other programs MESH may set up. It has the same rows as [Final
Settings](#final-settings), with a tick for each.

**When it shows**

- **After you import another MESH's settings,** at the next start. The settings know your programs,
  but the programs on this PC may not be set up for MESH yet. The list comes before anything else
  MESH asks, apart from the licence.
- **After MESH updates,** at the first start of the new version, if a program turned on in MESH
  isn't set up and can be.

| Button | What it does |
|---|---|
| **Set Up** | Sets up each ticked program as the wizard's Finish does, then shows the Setup Health Check with what it did. With nothing ticked, it shows the check alone |
| **Set Up Later** | Closes the list, and it doesn't open by itself again until you update MESH or import another MESH's settings. Home keeps a **Finish Setting Up** step that opens it |
| **Browse**, on a greyed row | Lets you pick the program's folder on this PC, if it was on the other PC, isn't set or is wrong. If the folder is right, MESH keeps it and reads the row again. If it isn't, MESH keeps nothing and the row says why |
| **Select All**, **Deselect All** | Tick every row that can run, or none |

**What each row can say**

- **Ticked, and not greyed,** means it can run. Untick it and press Set Up to leave the program as
  it is. MESH doesn't ask about it again, and you can still set it up on its own page.
- **Greyed and ticked** means the program is set up already.
- **Greyed and unticked** means it can't be set up here. The row gives the reason. For a folder that
  was on the other PC, it names the folder and the page that sets it.
- **Sinden's row** is left for you to tick if it would accept Sinden's recoil terms.

There can also be a row for installing the MSOP Plugin, and one for starting MESH when you log in,
if the settings you imported use them.

**More detail**

- **It shows only once the wizard is finished.** An import without MESH Itself leaves this PC's own
  wizard as it was. If you had pressed Set Up Later there, the wizard's Finish sets up the same
  programs. An import of other groups alone, such as Lighting, adds nothing to the list.
- **It asks once for each version,** at the first start with the window open. A start in the tray or
  minimised leaves it to the next one. A list still open as MESH closes shows again.
- **If everything is set up already,** the list is skipped. After an import you then see the health
  check alone.
- **After an update,** a program you said no to before has no row. A row still left from an import
  is there too. Sinden's row changes only what stops the recoil or fires it twice, so a strength you
  lowered stays. If an import left that row, or it was waiting for the Sinden software to close, it
  makes every change it named.
- **Browse** is there for RetroArch, PCSX2, the Sinden software, frontends and the MSOP Plugin. For
  another emulator, set the folder on its own page. The list's other buttons wait while it runs.
- **As the list opens,** a line covers the window while MESH reads each program.
- **Once the list closes or is skipped,** MESH may ask about [new recommended
  settings](#new-recommended-settings).
- **Starting MESH on login** is only turned on here, never off. If the system doesn't answer in
  time, MESH says so, and sets it once it does.
- **If a step of Set Up Panel is left,** Set Up shows what it did, then opens Set Up Panel. The
  health check waits, as after the wizard.
- **The step on Home** opens the list with only the rows still to do. Home has no other row for
  those programs meanwhile.
- **When the step on Home goes.** Once each row is set up, left unticked, or its program is turned
  off. A row you can still put right, such as one with a folder to set, keeps the step there. One
  you can't change says why and doesn't.

**The MSOP Plugin's row**

- **Browse** shows if a MAME with the plugin on can't be found, or isn't supported. It says which
  MAME it is for. MESH won't take a folder another MAME already uses. If a second one is missing,
  Browse stays for that one.
- **A MAME with its Directory Structure on Custom** has no Browse here. Set its paths on Emulators >
  MAME.
- **If the plugin is already being installed or updated,** Set Up waits up to five minutes for it,
  then installs it on any MAME still without it. The wizard's Finish waits too. After five minutes,
  MESH installs nothing and the report says so. Home's MAME and MSOP box still offers it.
- **A folder you pick while that runs** isn't kept, so the row asks you to Browse again once it
  ends. If MESH is still checking a folder it kept, open the list from Home again in a moment.

---

# 6. Basic and Advanced mode

MESH has two modes, so you can see only the settings you need.

| Mode | What it shows |
|---|---|
| **Basic** | What you need to run your games, players and lights with MESH's own [engines](#engines). A new install starts here |
| **Advanced** | The same, with the editors, the fine tuning and the tools for working with other programs |

**To change the mode,** visit Settings > MESH > Application and choose **Basic** or **Advanced**
under Interface Mode. The Setup Wizard's Appearance step has the same choice. MESH stays in the mode
you last chose.

## 6.1 What changing the mode does

It only hides or shows pages and controls. Nothing is changed or turned off, so a setting you made
in Advanced keeps working in Basic, out of sight.

## 6.2 What Basic hides

Each of these is a change of mode away.

| What is hidden | Where it is in Advanced |
|---|---|
| **The editors** | Adding and editing games on Games > MSOP Games. Games > Game Events and Games > Fallback Aliases. The Peripheral Models window, from Peripherals > Devices, and LED Controller Models, from Lighting > LED Controllers. In Basic, MSOP Games itself shows once a MAME has the plugin on |
| **Changing your encoders** | Control Panel > Encoders. Basic shows what each board has saved, and **Configure Boards** switches MESH to Advanced |
| **Fine tuning** | Update Rate, What Each Control Group Does and Channel Mix at Zero Shows Fallback Colours on Lighting > Settings, and each [LED controller](#led-controller)'s own send rate and brightness on Lighting > LED Controllers. You can leave these at their defaults |
| **Hooker INI files and companion programs** | INI Files, and the rows for MESH running your Hooker INI files, on Settings > Hardware Control. Settings > Companion Software |
| **MAME's output mode** | Emulators > MAME. Basic says which one is in use |
| **The MSOP Plugin's technical manuals** | Help > MSOP Guides |

[Appendix A](#32-appendix-a-basic-and-advanced-quick-reference) lists every page and control, and
what each one is for.

## 6.3 What Basic adds

Basic also has a few things of its own.

- **Getting set up.** Lighting > LED Controllers and Peripherals > Devices each have numbered steps,
  in the order that works. Each step is a button for a control on the page, or for the page or
  wizard that does it.
- **Basic Mode**, at the bottom right of a window wide enough for it, opens Settings > MESH.
- **Show advanced options**, in the Setup Wizard, holds the further choices on the Peripherals and
  Lighting steps. On Peripherals, it is open already if an external program runs your Hooker INI
  files.

![Lighting > LED Controllers in Basic mode, with its four steps in order.](manual/images/basic-getting-set-up.png)

---

# 7. The Home page

**Mode: Basic and Advanced.**

Home shows what MESH is doing and what your setup still needs.

| From the top | What it is for |
|---|---|
| [Getting started](#71-getting-started) | What is left to set up, and what needs putting right |
| [Next steps](#72-next-steps) | A choice only you can make, when there is one |
| [Everyday actions](#73-everyday-actions) | Four buttons to check your setup and lights |
| [Status boxes](#74-status-boxes) | How each part of MESH stands, and the game running now |
| [Control Panel](#75-control-panel) | A live picture of your panel |

![The Home page with every health check passing.](manual/images/home.png)

Click the MESH mark at the top to swap it for the MESH banner, and click the banner to swap it back.

## 7.1 Getting started

This list runs the same checks as [Health Checks](#221-health-checks). Each row
says what is wrong and what it means when you play, and its button takes you to where you put it
right. If nothing is wrong and no step is left, the list is one line, "All N health checks pass".
Anything that is only for your information is then in Full Report alone.

**What MESH found** is in three groups, each with its count.

| Group | What is in it | How much shows |
|---|---|---|
| **Needs Fixing**, with a red cross | Something that won't light or react | Every one |
| **Worth Checking**, with an amber warning | Something that works, but perhaps not as you want | The first four, then a count of the rest. A [program that isn't set up](#a-program-no-longer-set-up-for-mesh) always shows, ahead of these |
| **For Your Information**, in grey | Something that needs nothing done | Folded until you press its arrow |

![Home's Getting started list with something to fix, to check and to know.](manual/images/home-getting-started.png)

**Full Report** opens Health Checks and runs the checks again.

**Steps left to do** are above those groups.

| Step | When it shows | What its button does |
|---|---|---|
| **Finish the Setup Wizard** | Until you finish the wizard once, or import settings with MESH Itself | Opens the wizard |
| **Finish Setting Up** | After an import or an update of MESH, while its list has something left | Opens [the list](#54-finish-setting-up), with each program read again |
| **Continue setting up my panel** | While your cabinet has a control panel and a step of Set Up Panel is left | Opens [Set Up Panel](#10-set-up-panel) on the step it names |
| A program's own row | If the wizard or Finish Setting Up left the program waiting for you to close it | **Set Up** is greyed until the program closes. Press it then. **Leave It** stops MESH asking |

**More detail**

- **While the wizard isn't finished,** the Finish Setting Up and Continue setting up my panel steps
  don't show. After that, every step that is left shows at once.
- **When the list is read again.** As you come back to Home, and when you press Refresh Status or
  the refresh icon beside the single line.
- **A row about one MAME or one LED controller** opens its page with that one picked out, as its
  button in Health Checks does. A row with no page to open has Full Report as its button.
- **Finish Setting Up** goes once each row of its list is
  [settled](#54-finish-setting-up).
- **A program that is waiting** names the settings Set Up changes, once it has closed. One with a
  folder that didn't answer waits here too, until the folder answers. So does one that MESH was
  still changing from an earlier press, if it still needs its Set Up. After Leave It, its row goes,
  or moves to For Your Information if the program isn't set up.
- **On a small screen,** until the wizard is finished, a line at the foot says that MESH's editing
  pages are made for a larger one. You can set MESH up there and copy the Settings folder across.
- **If a check could not run,** it is in the count at the foot of the list. With nothing else to
  show, one amber line says how many findings need attention. Full Report names them.

### A program no longer set up for MESH

A program's update, or a change you make in it, can undo what Set Up did. MESH checks each time it
opens. A notification names any program that is no longer set up, each time until you set it up or
press Leave It. Home then has a row for each one, with two buttons.

- **Set Up** sets it up again, as the program's own page does. It is greyed while the program runs,
  so close the program first.
- **Leave It** stops MESH telling you each time it opens, until the program is set up again. The row
  moves to For Your Information.

A program you have turned on in MESH and never set up has a row too, such as "RetroArch is not set
up for MESH yet". It has the same two buttons, and no notification.

**More detail**

- **What MESH checks.** RetroArch, PCSX2, the Sinden software, the frontends it can set up, and each
  emulator with a Set Up of its own. It checks only the ones turned on in MESH, once the Setup
  Wizard is finished. It looks again as you open Home or Health Checks.
- **MAME and Namco 2x Systems** aren't checked here, as they have no Set Up to undo.
- **If the folder doesn't answer** when you press Set Up, the row says so until it does.
- **If only you can change the setting,** the button opens the page where you change it.
- **A frontend set up by scripts or a plugin** doesn't have to close first.
- **For the Sinden software,** Set Up changes only what stops the recoil or fires it twice, so a
  strength you lowered stays.
- **A program you said no to** in the wizard's Final Settings, or left unticked in Finish Setting
  Up, is in For Your Information from the start.
- **When a row goes.** Once the program is set up, here, on its page or in the program itself, or
  once you turn it off in MESH. On its page, the button that sets it up has a green edge until then.
- **What has no such row.** A program you took MESH out of with Remove, and settings MESH can't
  read, such as on a drive that isn't connected.

## 7.2 Next steps

A box with a blue edge shows under Getting started when there is a choice only you can make. The
first two here are labelled Next Step.

**A platform MESH doesn't know.** Your [frontend](#frontends) launched a game from
a platform MESH has no name for, such as one you renamed. Its games get none of the colours MESH
ships until you file it under a platform MESH knows.

- **File It Under...** picks the platform it really is, and its games take that platform's colours.
- **+ New Platform** keeps it as a platform of its own. You then choose its colours yourself.
- **Don't Ask Again** leaves it as it is.

![A Next Step box for a platform MESH doesn't know.](manual/images/home-next-step.png)

With LaunchBox, you can file every platform at once on Settings > MESH > Frontend
([Frontend](#frontend-1)).

A newer MESH knows more platforms. If you made something of your own for one before MESH knew it,
such as its games' colours or control names, it stays a platform of its own and its games still use
what you made. The box then asks once where to file it.

A newer MESH can also put right a platform it took for another one, such as Batocera's `neogeocd`
folder, which it read as MAME. Its games then go to their own platform. If you had made something
under the other one, the box tells you when you next launch a game from that folder. What you made
stays where it is. [Shared Data](#shared-data) lists these platforms.

- **File It Under...** opens on the other platform. Pick it and those games use what you made there.
- **Don't Ask Again** keeps them on their own platform.

**Games with no colours of their own.** You have played games that have no control colours. They
light from a Default row, or as **Games Missing Colours** on Lighting > Settings says. **Show Them**
opens [Game Controls & Colours](#11-game-controls--colours) on them, with the last one you played
picked, for you to colour in. The box stays until each has colours, or has its Game Colours turned
off. To stop MESH noting new ones, turn off Record Games Missing Colours on Lighting > Settings.

**Support MESH.** After 25 games, a line asks whether you would like to support MESH.

**Donate / Tip** opens the MESH developer's Ko-fi page. After that or **Not Now**, MESH doesn't ask
until its next major version. **Don't Ask Again** ends it for good. It never shows during a game, in
Attract or once you have a supporter key.

## 7.3 Everyday actions

These buttons check your setup and your lights at any time.

| Button | What it does |
|---|---|
| **Refresh Status** | Reads the status boxes, the Getting started list and the panel picture again. Nothing is downloaded or changed |
| **Test Mapped Lights** | Lights each mapped light white in turn, with the rest dark. Its window names the light, its player and its control. **Stop** ends it |
| **Map Lights to Controls** | Turns on each light that has no control, one at a time, for you to press the control it is on. If every light has one, it turns on each for you to check ([Map Lights to Controls](#106-map-lights-to-controls)) |
| **Setup Wizard** | Runs [the wizard](#5-getting-started-and-the-setup-wizard). Once you have finished a setup, your settings are filled in |

Test Mapped Lights needs MESH to be lighting the LED controllers (Settings > Hardware Control), and
one that is turned on with lights mapped.

## 7.4 Status boxes

Click a box's heading to open its page.

| Box | What it shows | The page it opens |
|---|---|---|
| [MAME and MSOP](#mame-and-msop) | Your MAMEs and the MSOP Plugin | Emulators > MAME |
| [Game Monitor](#game-monitor) | The game running now | Diagnostics > Output Monitor |
| Game Colours | Whether Game Colours is on, and whether effects play over it | Lighting > Settings |
| Hardware Control | What drives your peripherals and lights | Settings > Hardware Control |
| [LED Controllers](#led-controllers-and-peripherals) | Your LED controllers, and whether each player's controls all have a light | Lighting > LED Controllers |
| [Peripherals](#led-controllers-and-peripherals) | Whether MESH drives your devices, and how many are connected | Peripherals > Devices |

Each has a dot with a word beside it. They are read again as you come back to Home, and Game Monitor
changes as you play.

| Dot | Word | What it means |
|---|---|---|
| Green | Ready | It works |
| Amber | Check | It needs a look |
| Red | Problem | It is set up and can't work |
| Grey | Not Set Up, Off, Paused or Idle | Nothing is wrong |

### MAME and MSOP

This box shows how many of your MAMEs are valid, the plugin's status, the version you have and the
newest one, how many of those MAMEs use it, and their output mode.

Its button changes with what is needed. **Install**, **Update**, **Reinstall** or **Downgrade**
downloads the plugin and its game database for your release channel. It puts them on each MAME that
is turned on with Enable MSOP Plugin on, and takes the plugin off any other MAME that still has it.
[MAME](#194-mame) has the same button, with the release channel, Uninstall and
Automatic Updates.

**More detail**

- **What else the button does.** It builds your MSOP Game Editor profiles into the database, and
  updates the INI files of the [hooker program](#hooker-program) that drives your
  hardware, if one does. It keeps a copy of each file you changed.
- **With no internet,** it reads **Offline** once each MAME has the plugin, and installs the copy
  MESH kept.
- **If no MAME has the plugin on,** it reads **Uninstall** where the plugin is still installed.
  Otherwise, **Install** opens Emulators > MAME for you to turn it on.
- **If the Plugin row shows MAME not usable,** MESH can't use any MAME you have the plugin on for,
  such as with its drive unplugged. **Install** then opens Emulators > MAME, which shows why.
- **If you change the release channel,** it reads **Update**, so that you get that channel's
  version.
- **Conflict** means a MAME's Output Mode needs settling on Emulators > MAME first. **Not
  Applicable** means MESH found no Beta release, so pick the Stable channel there. The button is
  greyed for both, and while it works.
- **Output** is the mode MAME really uses. A RetroBat MAME with Ignore INI File set to Yes shows
  none under RetroBat's Ignore INI File.

### Game Monitor

| Row | What it shows |
|---|---|
| **Status** | Running, or Paused and what paused it, such as Paused by MAME. That can be the game or its emulator, your frontend, RetroArch or PCSX2 |
| **Game** | The game's name |
| **Platform** | The platform it runs on, such as Arcade (MAME) or a console |
| **Source** | Where its [outputs](#outputs) come from, such as the MSOP relay or MAME's network output with the port, Windows messages with the emulator's name, or an emulator's memory. Frontend means only your frontend has named the game ([What MESH needs from a game](#3-what-mesh-needs-from-a-game)) |
| **Frontend** | The frontend MESH last heard and when, such as LaunchBox at 21:04, or Not heard yet. It is a dash if you have none set up |
| **Colours** | The game's own colours, its parent's for a MAME clone, or the platform's default. None means neither the game nor its platform has any, and Off means Game Colours is off |
| **Profile** | The [output profile](#output-profile) loaded, and why MESH chose it, or No output profile ([Which profile a game loads](#which-profile-a-game-loads)) |

**If Profile says Guess,** MESH couldn't tell which program's profile to use. Where more than one
folder has the game, **Pin a Profile** opens it on Games > Output Profiles, for you to settle with
[Pin This Folder](#pin-this-folder).

With no game running, Status says one of these, and the other rows but Frontend show dashes.

| Status | What it means |
|---|---|
| **No game running** | MESH is waiting for one |
| **Off** | None of your MAMEs uses the MSOP Plugin. Games from other emulators still show here |
| **Port N unavailable** | Another program has the port MESH listens on |

### LED Controllers and Peripherals

Each starts with a **MESH** row. It shows whether MESH is lighting your LED controllers, or driving
your peripherals, as you chose on [Hardware Control](#211-hardware-controller). If it
isn't, it gives the reason. During a [pause](#engine-control) it shows Paused.

- **LED Controllers** then shows how many you have, how many have lights mapped, and whether each
  player's controls all have a light.
- **Peripherals** then shows how many of your devices are connected.

**More detail**

- **A game with no output profile** can have your peripherals to itself. The Peripherals box says
  so, and names each player with a lightgun MESH has taken back for the game's outputs.
- **If no device can be driven,** MESH tells you each time it starts driving your peripherals,
  though not as it opens. If your cabinet has lights alone, press **Don't remind me again**. This
  box and the Peripherals page still say what is missing.

## 7.5 Control Panel

This draws your control panel, with each control in the colour its light rests at, once you have
described your panel and mapped its lights. The heading opens [Panel
Layout](#91-panel-layout).

A line under the heading names the game shown. Beside it is how many of the controls the game needs
have a light.

![Home while Street Fighter II runs, with the panel in the game's colours.](manual/images/home-in-game.png)

| Setting | What it does |
|---|---|
| **Control Labels** | Picks how controls are named, everywhere in MESH ([Control Labels](#96-control-labels)) |
| **Show Panel Preview** | Draws All Players or one of them |
| **Player N's Module** | Picks the panel in use, for a player with more than one. A change made during a game applies from the next one ([Panel modules](#94-panel-modules)) |

**More detail**

- **With no game running,** it shows the game highlighted in your frontend. If there is none, it
  shows the controls your lights are on.
- **Which colour it shows.** The game's own, one from Lighting Groups, or the low or dim level of a
  control the game doesn't colour or use. A control that goes dark, or has an effect of its own, is
  drawn plain.
- **All Players** draws one panel with One Control Panel for All Players on, and each control's
  tooltip names its player. With it off, each player has a box of their own.

## 7.6 On every page

**Back**, at the right end of the main tabs, returns you to the page you were on. Your mouse's back
and forward buttons work too. To turn those off, give Back a key or hide it, visit Settings > MESH >
Application ([Navigation](#navigation)).

**More below** and **More above** show when a page is longer than the window. Press one to move down
or up the page.

**The footer** holds these.

| Part | What it is for |
|---|---|
| The version and edition | Standard Edition, or Supporter Edition in shimmering gold with a [supporter key](#24-the-supporter-edition). A commercial key makes it the Commercial Edition |
| Two lights | What MESH hears |
| **Fetch Updates** | Looks for updates ([Updates, storage and platforms](#29-updates-storage-and-platforms)) |
| The window icon | Puts the window back to its default size |
| The Discord icon | Opens MESH's Discord server, for questions |
| **Basic Mode** | Opens Settings > MESH, where you change to Advanced. It shows in Basic |

![The footer with a game's outputs live and the frontend connected.](manual/images/home-footer.png)

**The state outputs light**

| Colour | What it means |
|---|---|
| Grey | MESH is waiting for a game |
| Blue | A game's outputs are arriving, or the emulator that sends them is still connected. Its tooltip names the ways they arrive, which can be Relay, Network, Windows and Memory. Memory means MESH is reading the game from PCSX2, Dolphin or Flycast |
| Green | The MSOP Plugin is connected and running a MAME game. When the game ends, the light goes back to blue or grey |

**The frontend light** reads Waiting for Frontend once you have set one up ([Setting up your
frontend](#274-setting-up-your-frontend)). It turns green once MESH hears from it,
and names it if MESH can tell, such as Connected to LaunchBox. It is hidden until then if you have
no frontend set up.

**More detail**

- **Where Back goes.** To the page and its sub-tab, and on Settings > MESH and Settings > Hardware
  Control to the section too. MESH remembers the last 30 pages until it closes. Back is greyed when
  there is nowhere to go, and its tooltip names the page.
- **Unsaved changes.** A page that asks about them asks when Back leaves it too.
- **Fetch Updates and Basic Mode** are greyed while MESH starts and while it shuts down.

---

# 8. The Games tab

The Games tab says what each game sends and what MESH makes of it. Most games need nothing changed
here, as MESH ships a profile for each game it supports. Come here to switch a MAME game off, to
change what an output does, or to set up a game MESH doesn't know yet.

| Page | What it is for | Mode |
|---|---|---|
| [MSOP Games](#81-msop-games) | The MAME games the [MSOP Plugin](#msop-plugin) supports. It shows in Basic once a MAME on Emulators > MAME has the plugin on | Basic and Advanced |
| [Output Profiles](#84-output-profiles) | Which game event each output of a game is | Basic and Advanced |
| [Game Events](#83-game-events) | What each game event sets off | Advanced |
| [Fallback Aliases](#85-fallback-aliases) | The outputs MESH knows by name when a profile doesn't say | Advanced |

**More Information** on each page explains what the page is for and how to use it.

Each game's controls and colours are on Control Panel > [Game Controls &
Colours](#11-game-controls--colours).

## 8.1 MSOP Games

**Mode: Basic and Advanced. + New MSOP Game, Compile and Install and each row's edit button are
Advanced only.**

This page lists every game the MSOP Plugin supports. Every game is on by default, so switch off any
you don't want MESH to drive.

![Games > MSOP Games.](manual/images/msop-games.png)

| Control | What it does |
|---|---|
| **Search and the filter** | Show all games, the official ones, the ones you changed or the ones you added |
| **Enable Shown** and **Disable Shown** | Switch on or off every game the search and filter show, or every game if both are clear |
| **A game's switch** | Off, the plugin skips the game |
| **Play** | Starts the game in the MAME you pick in **Launch ROM Using** |

**More detail**

- The list comes from the plugin database in your MAMEs, with the games you switched off. Until the
  plugin is installed, it is your release channel's games.
- The Source column says Official for a game as MSOP ships it, and Custom for one you changed or
  added. A new game that MESH's own list doesn't describe yet, such as a new Beta game, has no
  developer, year, CHD or emulation status.
- Press a column's heading to sort by it. **Pop Out** opens the page in its own window.
- A game you switch off is marked as off in every copy of the plugin database MESH installs,
  RetroBat's too. If your own profile for the game switches it off, its switch is greyed and the
  tooltip says why.
- Play is greyed if that MAME's ROM folder has no ROM for the game, and its tooltip says why. MESH
  gives the folder 5 seconds to answer when you press it, and says so if it doesn't.

## 8.2 Writing MSOP game profiles

**Mode: Advanced only.**

You can write a profile for a MAME game MSOP doesn't support yet, or change an official one. You can
also offer it to MSOP for everyone.

1. Press **+ New MSOP Game** for a game with no profile, or the edit button on a game's row. Either
   opens the **MSOP Game Editor**.
2. Fill in the fields. There is one for each setting, a racing game's Game Type and Force Feedback
   Outputs too. **Advanced / Raw JSON Mode** shows the profile as text.
3. Press **Save MSOP Game**. If you close the window with unsaved changes, it asks first.
4. Press **Compile and Install** if the line under the buttons says a saved game isn't installed
   yet.

![The MSOP Game Editor open on a lightgun game.](manual/images/msop-game-editor.png)

**Compile and Install** builds the plugin's database, `database.lua`, with your profiles in it. It
then installs it into every MAME with the MSOP Plugin on.

Whether a saved game installs by itself depends on Automatic Updates, on Emulators >
[MAME](#194-mame).

| Automatic Updates | What a save does |
|---|---|
| **On** | Installs the game at once, or once MAME closes if it is running. The status beside the buttons says how it went |
| **Ask me** or **Off** | Waits for Compile and Install, or the next MSOP update. An amber line under the buttons counts the games waiting |

**More detail**

- Your profiles are in your User data folder, each one whole, so an MSOP update never overwrites
  them.
- A game of your own that isn't compiled yet is listed after the others, under its profile's title.
- If a compile can't finish cleanly, that MAME keeps the database it has and MESH says why. The game
  still counts as waiting.
- Installing or updating the plugin compiles your profiles too. [Use Official and Restore My
  Copy](#show-official) count as a save.

### Submit for Inclusion

**Submit for Inclusion** offers a game you added or changed to MSOP's official games. It is on the
line above the editor's closing buttons. It uses your profile as you last saved it, so save any
changes first. It then checks the profile as MSOP's maintainer does. If something is missing, such
as a MAME short name, a Game Title or Enabled on, it names it.

| Your game | What happens |
|---|---|
| MSOP doesn't ship it | MESH saves the file where you choose. It opens the Game Profile Submission form on MSOP's GitHub page, with the file's folder beside it for you to attach the file |
| MSOP already ships it | MESH opens the Existing Game / ROM Profile Correction form. Your whole profile is copied ready to paste, and the settings you changed are named. If your profile is the same as MSOP's, there is nothing to send |

Both forms open with the ROM name filled in, and the MAME version if every MAME MESH knows is the
same one. MESH sends nothing itself. You need a GitHub account, and each form asks you to agree that
MSOP may include what you send under its GPL-3.0 licence.

### Show Official

If you have changed a game that MSOP ships, the editor can show you the official profile, so you can
compare the two or go back to it.

- **Show Official**, at the right of the heading, shows the official profile, greyed, and the line
  under the heading says so. A dot marks each field where yours differs, and its tooltip gives your
  value. Turn it off and your profile comes back as it was, with any unsaved changes. Nothing is
  saved or lost.
- **Use Official**, at the left of the buttons at the foot, asks first, then puts the official
  profile back in use. The game's Source reads Official again. MESH keeps yours.
- **Restore My Copy** shows before Save MSOP Game while the official profile is in use and MESH is
  keeping yours. It puts your profile back in use as it was, and the kept copy goes.

**More detail**

- With Show Official on, each section with a difference opens. The sections go back as you had them
  once you turn it off. An override row that only yours has is named under the heading. The switch
  is off each time you open the editor.
- The copy MESH keeps is beside your profile as `<rom>.json.old`, which it never reads as a game. If
  you then press Save MSOP Game with nothing changed, the editor closes and writes nothing, so the
  copy still waits.
- If you press Use Official on the same game again, the profile in use then replaces the copy kept
  before. The question says so.
- Restore My Copy asks first if you have unsaved changes, as they go.

## 8.3 Game Events

**Mode: Advanced only.**

A game event is a name MESH uses for something that happens in a game, such as `P1_Recoil` for
player 1's shot. Output profiles turn a game's [outputs](#outputs) into these
events. This page says what each one sets off in both of MESH's
[engines](#engines), its peripherals and its lights.

An edit here changes every game, so please take care with it.

| Column | What it holds |
|---|---|
| **Type** | Trigger, for something that happens at once, or Value, for a number such as ammo |
| **Commands** | What the event sends. A command that begins with `LED_` goes to the lights, and the rest go to your peripherals |
| **Colour** | The colour Diagnostics shows the event in, as six hex digits with or without the #. It shows beside the box as you type |
| **Description** | What the event is for, on its second line |

An event written with `PX_` stands for players 1 to 4.

![Games > Game Events.](manual/images/game-events.png)

**To add an event,** press **+ Add Game Event**, which opens the New Game Event window. You can then
use the event in output profiles and lighting effects. The bin on an event of your own deletes it,
and asks first. The **↺** on one of MESH's that you have changed puts it back.

**Save Changes** saves the page. If a game is running, your changes take effect at once, and the
game's start commands aren't sent again. Unsaved changes stay on the page if you go to another. MESH
asks about them before you add an event, and as it closes. **Pop Out** opens the page in its own
window, so that you can keep it beside another tab.

**More detail**

- MESH keeps your events and changes apart from the ones it ships, so an update still arrives with
  yours on top.
- If you delete an event, any lighting effects and device profiles that use its commands keep them,
  but nothing sets them off. [Health Checks](#221-health-checks) names the
  lighting effects, and any device profile of your own. The delete is saved at once if nothing else
  is unsaved, and otherwise with your other changes.
- If you save an event with a name you already have, MESH asks whether to replace its commands.
- **+ Add Game Event** asks first if the page has unsaved changes. If you choose Discard Changes
  there, the saved events are back even if you then cancel the new one.
- A game that takes its commands from a hooker program's INI file keeps that file's commands.
- **If MESH can't read all of your Game Events file,** such as one with a letter saved in an older
  encoding, the page opens with editing off. A line on the page names the file, gives the reason and
  tells you what to do. Once you have put it right, open the page again and editing is back on.

## 8.4 Output Profiles

**Mode: Basic and Advanced.**

A game's output profile says which [game event](#game-events) each of its outputs
is. MESH ships one for each game it supports, and you can change it or write your own. This page
lists them all, along with the games MESH has seen run with no profile.

![Games > Output Profiles with Alien 3 open.](manual/images/output-profiles.png)

### The list of games

**Platform** and the search narrow the list. Each game has its platform after its name, and a label.

| Label | What it means |
|---|---|
| **OFFICIAL** | MESH's own profile |
| **EDITED** | Your changed copy of one |
| **CUSTOM** | A profile of your own |
| **SEEN** | A game that ran with no profile |
| **NO PROFILE** | A game listed only for [your settings for it](#your-settings-for-this-game), such as after you deleted its profile |
| **YOURS**, beside another | The game has settings of your own |

- **Game Names**, on by default, lists each game by its name. Off, it lists ROM names. The search
  finds either. It is the same switch as on Game Controls & Colours.
- **+ New Output Profile** starts a profile.
- **Hide Game List** folds the list away. **Pop Out** opens the page in its own window.
- **Game Events ▸**, in Advanced mode only, opens that page.

**More detail**

- MSOP is the platform of the profiles MAME's games use with the MSOP Plugin, so a game with a MAME
  profile and an MSOP one is listed twice.
- If two games have the same name, the list adds the ROM name, the disc's serial or Arcade.

### Games MESH has seen

If a game runs with no profile, MESH lists it as SEEN once it ends, with the outputs it sent. You
can then make a profile from it.

1. Open the game. MESH suggests an event for each output it can place by its name or its values,
   marked in orange.
2. Press **Keep** beside each one that is right, and pick another event for each that isn't.
3. Press **Save Output Profile**, which waits until you have settled every suggestion.

![A game MESH has seen, with an event suggested for its start lamp.](manual/images/output-profile-seen.png)

**Forget Game** takes the game off the list.

**Hold the Guns** is for a lightgun game with nothing to map. It saves a profile with no outputs
that has MESH take your guns as the game starts, with Hold Devices at Lightguns, so the [fallback
aliases](#85-fallback-aliases) can drive the recoil. **Delete Profile** undoes it.

**More detail**

- MESH lists games as SEEN while **Record Games Without an Output Profile** is on, under
  Peripherals > Settings > [Device Behaviour](#device-behaviour). On by
  default.
- A game that sends no outputs is never listed ([What MESH needs from a
  game](#3-what-mesh-needs-from-a-game)).
- Hold the Guns doesn't show for a game in a racing folder, or for one that sent a force feedback
  output.
- MESH keeps up to 16 of the values each output sent, with the lowest and the highest.
- An output that sent only 0 and 1 is suggested as its player's start lamp. One that counted down in
  whole numbers is suggested as ammo or lives. MESH never suggests something that fires a gun or a
  motor from its values alone.
- The game stays listed until it has a profile that the program it ran under would load ([Which
  profile a game loads](#which-profile-a-game-loads)).

### A profile's outputs

Each output the game sends has a row, with a **Game Event** to pick.

| Game Event | What MESH does with the output |
|---|---|
| **Not Set** | Nothing. Your lights and force feedback devices still react to it if they know its name |
| **Off** | Nothing at all, for lights or peripherals |
| A game event | What that event sets off. The whole game's events are listed first, then the output's own player's, then the other players' |

**+ Add Output** adds an output by the name the game sends. **Suggest Events** fills in each output
that isn't set, from the names of MESH's game events and the fallback aliases, or from its values
for a SEEN game. Each is marked for you to check.

Press **Save Output Profile** to save. It stays at the foot of the page as you scroll, with the
buttons beside it. If the game is running, your change takes effect at once. With unsaved changes,
MESH asks before you open or start another profile, and as it closes. They stay on the page if you
go to another tab.

**More detail**

- Save is greyed, with the reason under it, if an output is listed twice, or an event doesn't exist.
  It is greyed too if no output is set to an event, unless Hold Devices is Always, Lightguns or
  Wheels.
- With no event set, a profile that lists no outputs, or has Hold Devices at None, can also be saved
  if it sets Aspect Ratio, Input Mode or Gun Off-Screen Mode. Leave As-Is counts as set.
- A running game that drives its own peripherals takes the new profile the next time it starts. So
  does one if its new profile takes none of them.
- If the profile's file is changed outside MESH, it is opened again as you come back to the page. If
  the file can't be read or is gone, the profile is closed and the page says why. A game that had
  no profile opens the one it now has.
- With unsaved changes, yours stay, and the page says that saving replaces the changed file. If you
  press Save before the page has said so, nothing is saved and a second press saves yours.

### Game Start Settings

These are above the outputs. They say how the game starts your guns, and which of your devices MESH
takes.

| Setting | What it sets | If you leave it alone |
|---|---|---|
| **Aspect Ratio** | The shape of the picture each gun aims for | Platform Default, which is the platform's row on [Peripherals > Settings](#device-behaviour) |
| **Input Mode** | How each gun talks to the game, as a keyboard and mouse or a joystick | Platform Default |
| **Gun Off-Screen Mode** | What a shot off the screen does | Platform Default |
| **Hold Devices** | Which devices MESH takes, as below | With Outputs |
| **LED Auto** | When a gun gets its own LED lighting back. At the start, never, or after an event such as a reload | At the start |
| **Recoil While Held** | Whether a recoil the game holds on is sent again. Off sends it once, Repeat sends it at each gun's Recoil Rate Limit, and a number sends it every so many milliseconds | Off |

**Leave As-Is**, on the first three, sends the gun nothing.

| Hold Devices | What MESH takes |
|---|---|
| **With Outputs** | Your guns, if the profile's outputs drive one, and every force feedback device. It takes nothing if the profile names no output |
| **Always** | Every gun and every force feedback device, with or without outputs |
| **Lightguns** | Every gun. It takes a force feedback device only when the game sends an output for it |
| **Wheels** | Every force feedback device, and no gun |
| **None** | Nothing, so MESH drives the game's lights alone |

| Gun Off-Screen Mode | What a shot off the screen does |
|---|---|
| **Off** | Nothing from the gun. The game or MAME's plugin handles reloading |
| **Button** | Counts as a button press |
| **Normal Shot** | Counts as an ordinary shot |
| **Top-Left Corner** | Counts as a shot at that corner |

**More detail**

- With Outputs takes every gun for the sake of one while **MESH Controls All Lightguns Together** is
  on, as it is by default. With it off, MESH takes only the guns the outputs drive ([Device
  Behaviour](#device-behaviour)).
- A gamepad's rumble counts as a force feedback device.
- Aspect Ratio, Input Mode and Gun Off-Screen Mode reach every gun as the game starts, the ones MESH
  leaves to the game too, whatever Hold Devices is. A gun MESH has already released is taken for a
  moment to be told, unless the game has Lightguns on in Games That Control Their Own Peripherals.
- As the game ends, each gun gets the After a Lightgun Game settings. As those ship, the off-screen
  mode is left as the game had it.
- An off-screen mode is sent as the gun's own command. A gun with no command for it is sent nothing.
- LED Auto lists only a Trigger event that drives the lights, and not a lamp the game holds on.
- A repeated recoil follows Lightgun Rapid-Fire Recoil Reduction and Lightgun Recoil Rate Ceiling.
  It waits through a pause, and stops as the output goes back to 0 or the game ends. Your lights
  flash a held recoil every 200 ms at most.
- Most of MESH's own profiles with recoil or ammo have Lightguns, and those with a wheel's force
  feedback alone have Wheels. The rest, Flycast's games among them, have With Outputs.
- A game run from a hooker program's INI file sends what that file says.

### Player Seats and Gauge Max

**Show Player Seats and Gauge Max ▼** opens two more rows. They open by themselves if the profile
sets either.

**Player Seats** is for a game that numbers its players differently from your cabinet. It says which
cabinet player each of the game's players 1 to 4 is. **None** drops that player's outputs. By
default, each has the seat of its own number.

*Halo: Fireteam Raven* is one. It numbers its second gun as player 4 and has no player 2. So its
profile sets Game Player 4 to Player 2, and Game Player 2 to None.

Always set an output to the event of the game's own player, and let Player Seats move them.

| The game sends | Set it to | Player Seats | What MESH does |
|---|---|---|---|
| P1_CtmRecoil | P1_Recoil | Each in its own seat | Fires player 1's gun |
| P2_CtmRecoil | P2_Recoil | Each in its own seat | Fires player 2's gun |
| Player1_Gun_Recoil | P1_Recoil | Each in its own seat | Fires player 1's gun, as the name is the game's player 1 |
| P4_CtmRecoil, Halo's second gun | P4_Recoil | Game Player 4 at Player 2, Game Player 2 at None | Fires player 2's gun |
| P2_CtmRecoil, in Halo | P2_Recoil | Game Player 2 at None | Fires nothing, as Halo has no player 2 |
| GunRecoil_P1, from a PCSX2 or DuckStation game that numbers its guns the other way round | P1_Recoil | Game Player 1 at Player 2, Game Player 2 at Player 1 | Fires player 2's gun |

**Gauge Max** has a box each for Ammo, Clip, Life, Gauge and Gauge Lamp. Type the value that gauge
is full at in this game. Leave it blank for the gauge to learn that as you play
([Gauges](#178-gauges)).

**More detail**

- Recoil, lights, life and ammo gauges, slide hold and force feedback all follow the seats.
- The Output Monitor still shows the outputs of a player set to None.
- An output set to a `Global_` event belongs to the whole cabinet, so no seat moves it.
- If a game moves a player, only the outputs its profile lists fire a gun.
- An output set to another player's event works too, but the profile then no longer reads as the
  game numbers its players.
- Gauge Max is used wherever a gauge event's Max Value is Auto, unless you have pinned that gauge on
  Diagnostics > [Gauge Scales](#223-gauge-scales). For Ammo, Clip and Life, it is
  the least that gauge is full at. A player who starts with more, such as in a game set to 5 lives,
  is full at that. A pickup past it raises that player's top until they next refill from empty.

### Your settings for this game

**Show Your Settings for This Game ▼**, beside Show Player Seats and Gauge Max, opens settings of
your own for one game. They win over its profile and its platform's row. MESH keeps them in your
settings and not in the profile, so an update never changes them. Each is saved as you pick it.

- **Aspect Ratio**, **Input Mode** and **Gun Off-Screen Mode** are the same three as above. **Output
  Profile** leaves one to the profile and the platform's row.
- **Player 1's Profile** to **Player 4's Profile** pick another version of that player's gun profile
  for this game, such as the Sinden's Loud, Quiet or Silent. **Player's Own** keeps the one they
  have. Each shows only for a player with a gun that has other versions.
- **Remove Your Settings** clears them all.

A change made while the game runs takes effect at its next start.

**More detail**

- The row opens by itself for a game that has any. Type YOURS in the search to list those games.
  [Peripherals > Settings](#device-behaviour) says how many there are.
- Another version of a gun's profile changes only what the game sends. It has its own commands and
  its own recoil strength, in place of the player's Recoil Intensity. The gun goes back to the
  player's own profile as the game ends. It connects as the player's own does and keeps its
  keepalive, slide hold and ammo ladder.
- A SEEN game's guns get your Aspect Ratio, Input Mode and Gun Off-Screen Mode. Each player keeps
  their own gun profile until the game has an output profile.

### Your own profiles and MESH's

This is what happens to your profiles, and to your copies of MESH's.

- **If you change one of MESH's,** it is saved as your own copy in your User data folder, and MESH
  reads it in place of its own. It is labelled EDITED. If your copy ends up the same as MESH's, it
  is removed by itself.
- **A profile of your own** is named by its platform's folder and the game's name as its emulator
  sends it. **Delete Profile** removes it after asking, and the game then runs with no profile.
- **A folder holds one profile of each name.** If the name is taken, MESH refuses the new one, so
  please edit the one listed. The MSOP Plugin's folders count as one, apart from plain MAME's. An
  emulator's own profile, such as `hotd2@retroarch`, has a name of its own.
- **If an update ships a profile with the same name as yours,** MESH still reads yours. It is then
  labelled EDITED, and Show Official and Use Official work on it.

### Show Official for an output profile

Your copy of one of MESH's profiles, labelled EDITED, can be compared with it and put back.

- **Show Official**, at the right under the game's buttons, shows MESH's own profile, greyed. A dot
  marks each output or setting where yours differs, and its tooltip gives yours. Turn it off and
  yours comes back as it was, with any unsaved changes. Nothing is saved or lost.
- **Use Official**, at the left of the buttons at the foot, asks first, then puts MESH's profile
  back in use. MESH keeps yours.
- **Restore My Copy** shows before Save Output Profile while MESH is keeping yours. It puts your
  profile back in use as it was, and the kept copy goes.

**More detail**

- An output that only yours has is named under the title. The switch is off each time you open a
  profile.
- The copy MESH keeps is beside your profile with `.old` after its name, such as `term2.json.old`,
  which it never reads as a profile.
- If you press Use Official for the same game again, the profile in use then replaces the copy kept
  before. The question says so.
- Restore My Copy asks first if you have unsaved changes, as they go.

### Pin This Folder

Some games have a profile in more than one platform's folder, such as L.A. Machineguns in Keisho's
and Supermodel's. MESH usually works out which program is running and loads that one's. **Pin This
Folder**, under the game's name, picks the one to load when nothing proves which program is sending
([Which profile a game loads](#which-profile-a-game-loads)).

On, it pins the game to the folder of the profile you have open, in place of any other. Off, it
takes the pin away. A running game follows the change the next time it starts.

**More detail**

- Your pin comes before a program that MESH only sees running. If the outputs themselves prove which
  program sends them, MESH loads that program's profile, whatever you pinned. The one exception is
  MAME sending Windows messages without the MSOP Plugin, where the pin comes first.
- A profile from another folder says under its title where the game is pinned. If that folder no
  longer holds the game, it says the pin isn't used.
- A pinned game keeps the switch even if only one folder has it, so that you can take the pin away.
- The pins are in your settings, and Revert to Defaults leaves them alone.
- There is no switch for the MSOP Plugin's profiles, as MAME uses those, for one at the top of the
  outputs folder, or for a SEEN game.

### Game Controls & Colours ▸

This button, under the game's name, opens the same game's [controls and
colours](#11-game-controls--colours). It is greyed, with the reason in its tooltip, in these
cases.

- That page has no such game for the platform.
- The profile isn't saved yet, or it is at the top of the outputs folder.
- The game is SEEN with no profile, or listed only for your settings.

## 8.5 Fallback Aliases

**Mode: Advanced only.**

A fallback alias is an output name that MESH knows without a profile, such as `GunRecoil_P1` for
`P1_Recoil`. MESH makes the list from the names in its output profiles. It lets a game with no
profile drive your lights and guns, and fills in an output that a profile leaves unset.

| What reads them | When |
|---|---|
| The lights | For any output a game's profile leaves unset |
| The guns | For a game with no output profile, or for a gun that the game's profile leaves alone |

- **Clashes** lists each name that games use for different events, with the games on each side.
- **Compile Fallback Aliases** makes the list again, with your own profiles in it. MESH then reads
  your copy in place of its own.
- **Alias Exclusions** are output names that never become an alias, such as diagnostic lamps or
  motion motors. MESH's own are fixed. You can add yours as a pattern, such as `debug_lamp*`.

**More detail**

- There is one exception for the lights. If a profile takes a player's recoil from another output, a
  lightgun build's trigger pull, such as `TriggerPress_P1`, lights nothing, as the gun may be empty.
- A game with no output profile starts with your guns, wheels and force feedback devices left to it.
  Once an output arrives that the aliases read as a gun's event, MESH takes your guns for the rest
  of the game, or that gun alone with MESH Controls All Lightguns Together off. A game set to drive
  its own guns under [Device Behaviour](#device-behaviour) keeps them.
- In a game with a profile, an alias drives a gun only if none of the profile's own outputs do, and
  the profile doesn't list that output. It never does with Hold Devices at Wheels or None, or if
  Player Seats moves a player.
- **Your own Alias Exclusions are in your Game Events file.** If MESH can't read all of it, you can't
  add or remove one until you have put it right, and a line on the page tells you how.
- An output with the name of a game event, such as `P1_Clip` or `P1_Credits`, reaches your devices
  too, so a gun with a display shows that game's gauge.
- A name that clashes goes to the event that more than half of those games use. It is left out if no
  event has that many, or if most of the games switch it off.
- If an update brings newer aliases, MESH compiles your copy again. It keeps the names your own
  profiles add, and gains the update's.

---

# 9. The Control Panel tab

The Control Panel tab describes your cabinet's control panel, with the controls each player has and
which of them light up. The Peripherals and Lighting tabs both use it.

| Page | What it is for |
|---|---|
| [Panel Layout](#91-panel-layout) | What is on your panel, and where each control sits |
| [Game Controls & Colours](#914-game-controls--colours) | What each control does in each game, and its colour |
| [Combo Trial](#915-combo-trial) | Practising combos |
| [Encoders](#916-encoders) | The boards your buttons are wired to |

The magnifying glass beside the tabs searches Panel Layout, Combo Trial and Encoders by name, and
opens the first match.

## 9.1 Panel Layout

**Mode: Basic and Advanced.**

Panel Layout says what is on your panel. MESH uses it to draw the panel, count the controls still
without a light, judge whether a game's controls fit (Game Fit) and send moving effects across the
panel in the right order. [Set Up Panel](#10-set-up-panel), the green button at the top, takes you
through it a step at a time, and is the quickest way for most cabinets.

![Control Panel > Panel Layout with every setup step done.](manual/images/control-panel.png)

| Box | What it holds |
|---|---|
| [Panel Settings](#92-panel-settings) | Whether your cabinet has a control panel, and for how many players |
| [Players](#93-players) | Each player's buttons, movement, layout and Input Mode, and the cabinet's own controls |
| [Panel Picture](#99-panel-picture) | A drawing of your panel that you can click |

Every change is saved at once.

## 9.2 Panel Settings

**My cabinet has a control panel** says whether you have joysticks, buttons or other game controls,
with or without lights. On by default. Please leave it on even if none of them light up. MESH needs
to know what is on your panel to show you what each control does in a game ([Panel
View](#panel-view)).

If you have no control panel, such as on a cabinet that only has lightguns, turn it off. The
players' settings, the panel picture and the Control column in Edit Lights are then hidden, and Set
Up Panel needs nothing after its first step. Lights already tied to a control stay tied, and still
light in games.

**Players with a control panel** is how many players have one, from 0 to 4. 1 by default. Picking 0
turns My cabinet has a control panel off, and any other number turns it on. The number of players on
the Peripherals tab is a separate setting, so this never turns off a device.

Three buttons open the tools that fill in the rest.

- **Auto-Configure Panel & Lights** reads your [encoders](#encoder) and suggests
  each player's controls ([Auto-Configure Panel &
  Lights](#104-auto-configure-panel--lights)). It is greyed if MESH finds no encoder it
  can read.
- **Map Inputs to Controls** asks you to press each control, so MESH knows what it sends ([Map
  Inputs to Controls](#105-map-inputs-to-controls)).
- **Check Panel** lets you press each control and see that it is right ([Check
  Panel](#107-check-panel)).

## 9.3 Players

Each player has a block of settings. Under them all, the Global row has the cabinet's own controls
([Admin Controls](#95-admin-controls)).

| Setting | What it is | Default |
|---|---|---|
| **Movement** | Joystick, or a panel with buttons in its place, which is Leverless, WASD or Leverless + WASD | Joystick |
| **Game Buttons** | How many of buttons 1 to 8 the player has, or None. It reads Custom if there is a gap in them | 6 for players 1 and 2, 4 for players 3 and 4 |
| **Game Button Layout** | How the buttons are arranged | MAME Standard, 1 2 3 7 over 4 5 6 8 |
| **Misc Buttons** | Coin and Start, game buttons 9 to 16, and Guide, Touchpad and Extra 1 to 3 | Coin and Start |
| **Special Controls** | Roller, Rotary Joystick, Spinner, Spinner Button and Trackball | None |
| **Load panel layout from controller** | Whether a board that knows where its lights sit draws the panel. It shows only for a player with one | On |
| [**Input Mode**](#input-mode) | What the player's panel sends to the PC | Auto |

![Player 1's rows in the Players box.](manual/images/panel-players.png)

These buttons are under them.

- **How to Wire** shows the player's panel with each control in its standard place, and the pin its
  wire goes to.
- **+ Add a Module** is for a panel you can swap for another ([Panel modules](#94-panel-modules)).
- **↺ Reset Player N** keeps the player's game buttons from 1 to 8, all lit, and takes every other
  control off the panel, the joystick included. It also sets Movement back to Joystick, so a
  Leverless or WASD panel needs its style picked again. It lists the changes and asks first.
- **Player Control Input Map** opens to show what each button sends ([Player Control Input
  Map](#player-control-input-map)).

![How to Wire for a player on an I-PAC 2.](manual/images/how-to-wire.png)

**Revert to Defaults**, at the foot, gives every player the controls their layout is drawn with, all
lit. Those are the game buttons with any gap filled, the movement, Coin and Start. It also clears
the Admin Controls. It lists the changes and asks first.

**More detail**

- **How many buttons a player has** is their highest one. A panel with 1, 2, 3 and 7 counts seven,
  and button 7 has its place on every picture and layout.
- **Which layouts you can pick.** Those made for the player's number of buttons, and your own saved
  at that number. A layout also sets the order a moving effect crosses the buttons in. One with
  measured places, such as a Vewlix's offset rows, moves as your panel does. One without is a grid,
  so two buttons in a column light together.
- **Load panel layout from controller.** On, the board's places draw the panel, as long as it gives
  one for every game button. If it doesn't, your layout draws it. Off, your layout draws the panel
  and the layout editors open on it. Moving effects follow the same places as the picture. The
  layout you picked is kept either way.
- **Extra controls.** Buttons 9 and 10 are a gamepad's stick clicks. If your panel has a button from
  9 to 16 that a game uses, it counts in Game Fit.
- **Where the picture draws them.** Buttons 9 to 16 are under the game buttons, in two rows of four.
  Coin and Start are above the game buttons, starting over Button 1, then Guide, Touchpad and the
  Extras. A layout or a board that places them comes first.
- **How to Wire** names each pin as the board's own tools do, such as 1 SW 1 on an Ultimarc board,
  1P on a Brook x RPEG or B3 on a GP2040-CE. If MESH doesn't know the board or its pins, as for a
  U-HID, or the player has two different boards, it shows the names alone and says why. It is greyed
  for a player with no game buttons. **Save Picture** saves it as a PNG file.
- **What Revert to Defaults keeps.** Each player's layout, style of movement, Input Mode, Input Map,
  wiring and the places of their controls. The places of your Admin Controls are kept for when you
  tick them again.

### Input Mode

This tells MESH how to read your MAME bindings, so that game colours follow a game you have remapped
in MAME ([Control remaps](#254-control-remaps)). It is used while
[Follow MAME's Control Remaps](#control-remap-following) is on, as it is by
default. Auto suits most panels.

| Choice | For | How it reads MAME's bindings |
|---|---|---|
| **Auto** | Any panel | It works out which of the others your panel is, and says what it found, such as Auto (Keyboard, I-PAC 2) |
| **Keyboard** | A keyboard encoder, such as an I-PAC in keyboard mode | Each key is the button that sends it |
| **XInput** | An Xbox gamepad, or a board that acts as one, such as a Brook board in XInput mode | Joystick numbers are an Xbox gamepad's buttons |
| **DirectInput** | An encoder in DirectInput mode, such as an I-PAC | Joystick numbers are the encoder's own button numbers |

**More detail**

- **How Auto decides.** It goes by these in order.
  1. The player's [Input Map](#input-map), if every game button was pressed on one
     kind of device. Keys give Keyboard, an Xbox gamepad gives XInput, and any other game controller
     gives DirectInput.
  2. The player's board, if it is a Brook x RPEG, I-PAC Ultimate I/O, I-PAC 2, I-PAC 4, Mini-PAC or
     J-PAC. A Brook x RPEG counts once Query Device has read it. A second board of the same model,
     such as a Mini-PAC #2, doesn't count, as MESH can't tell which players are wired to it.
  3. MAME's own settings. Each MAME's box on [Emulators](#194-mame) says what those
     read.
- **Auto (not detected)** means that MAME's own settings decide, which is normal. They decide on
  **Auto (boards disagree)** too. If colours then land on the wrong buttons, pick the mode yourself.
- **Which key a button sends.** MESH uses the first of these it has.
  1. The key you pressed in Map Inputs to Controls
  2. The key the board reports
  3. The key from [LEDBlinky](#ledblinky-2)
  4. The key in MAME's global bindings
  5. MAME's default
- **If two encoders claim one button,** or two buttons send one key, a remap doesn't move it. Health
  Checks names each one.
- **An arcade stick in XInput** can number its triggers as buttons, as MAME does. MESH reads it that
  way.

### Player Control Input Map

This lists what each of the player's buttons sends. It is read only.

| The panel | What it lists |
|---|---|
| Keyboard | The key for each game button, Start and Coin, and where MESH got it |
| XInput | The gamepad button for each game button, Start and Coin, such as X for Button 1 or Back for Coin. It also says if one is marked Not Wired or isn't mapped yet |
| DirectInput | The joystick button number MESH expects for each game button. It isn't read from the board |

![Player 1's Input Map, with where each key came from.](manual/images/panel-input-map.png)

To change it, press **Map Inputs to Controls**, or **Map Again** if the player has an Input Map.
**Clear** forgets a key that came from LEDBlinky. A key the board reports is changed on
[Encoders](#13-encoders). If a button has no key MESH can use, it says why.

## 9.4 Panel modules

On some cabinets you can swap a player's panel for another, such as one with a spinner in place of
the stick. MESH calls each one a module. Each has its own buttons, layout, Input Map, images and
lights.

To add one:

1. Plug in the new panel.
2. Press **+ Add a Module** on the player, and name it. The first time, name the panel you have as
   well. The new module starts as a copy and is in use at once.
3. Set Up Panel opens for it. Change its buttons to match the real panel, then press each control in
   Map Inputs to Controls.

A player with two or more has a line under their controls.

| Control | What it does |
|---|---|
| **The picker** | **Automatic** uses the module that is plugged in. Pick one by name to use it whatever is plugged in |
| **Check Now** | Looks again for what is plugged in |
| **Rename** | Renames the module in use |
| **+ Add a Module** | Adds another |
| **Remove** | Removes the module in use, after asking |

The line below says which module is in use and why, and its name is under the player's too.

![A player with two panel modules, and the one in use.](manual/images/panel-modules.png)

**More detail**

- **When Automatic looks.** As MESH starts, as each game starts and when you press Check Now. Every
  device the module was mapped on has to be plugged in.
- **If none is plugged in, or MESH can't tell which is,** it keeps the one in use. The picker turns
  orange, and the line below it has an information icon. Plug one in and press Check Now, or pick
  one by name. A new copy can't be told apart until you map it on its own encoder. Two encoders of
  the same type in one socket can't be told apart either.
- **During a game,** each player's module stays as it is. One you pick is used from the next game. +
  Add a Module and Remove don't work until the game ends, and a message says so. They also wait
  while a layout editor is open, as Rename does.
- **While a module is being changed,** the button says so until your settings are saved. After a
  pick, the line below the picker says so. A layout editor can't be opened until it is done. If
  another program holds the settings file for more than 10 seconds, the change isn't made and MESH
  says so.
- **If a switch can't be made,** your pick is kept and the line below the picker says so. MESH tries
  again as the next game starts or when you press Check Now.
- **From a script,** `MESH.exe -profile p1 module Spinner` picks a module, and `-profile p1 module
  automatic` goes back to Automatic. A frontend's script can send the same command itself ([The
  control port](#28-the-control-port)).
- **Lights.** Each module keeps the lights you tied while it was in use. If a board that lights only
  a module not in use isn't plugged in, its box on LED Controllers is grey and says With its module.
  While MESH lights your LED controllers, Health Checks and Home still list it, and say which module
  it goes with.
- **Home** names each player's module, with the same picker. A notification names it at each switch.
- **A module's name** can have up to 32 characters. It can't be Automatic, or a name the player has
  already used.

## 9.5 Admin Controls

These are the cabinet's own controls, which belong to no player, such as Escape or the coin door.
Tick the ones you have in the **Admin Controls** picker on the Global row. None by default.

| Group | Controls |
|---|---|
| Mouse buttons, on a trackball or spinner panel | Left Click, Middle Click, Right Click |
| Menus and pausing | Escape, Pause, Menu, Configure, Select |
| Service | Service, Service 1 to 4, Test, Coin Door |
| Sound | Volume Up, Volume Down |
| Spare | Admin 1 to 4 |
| A light alone | Turbo |

No game has a colour for these. Their lights keep the effect of the Admin Controls group, and don't
go out as a game starts. One can also sit on a player's panel ([Admin Controls on a player's
panel](#admin-controls-on-a-players-panel)).

**More detail**

- **Buttons you have already wired.** Under the Global row, MESH lists each encoder button that
  sends an Admin Control's key, and says Not on your panel yet if it isn't ticked. It reads these
  from an I-PAC in keyboard mode, a Brook x RPEG and a GP2040-CE.
- **Which key is which.** MESH goes by MAME's keys, such as Esc for Escape and F2 for Service. A pin
  the board names itself, such as TEST on a J-PAC, is that control. A key one of the players'
  buttons sends stays that player's.
- **Two keys have two uses in MAME.** Minus is both Service 3 and Volume Down, and Equals is both
  Service 4 and Volume Up. Please tick the one yours is, and press it in Map Inputs to Controls.
- **Turbo** shows that turbo is on. Adding a GP2040-CE with a turbo light ties it there.

## 9.6 Control Labels

**Control Labels**, over the picture in the Panel Picture box, sets how MESH names your controls on
every page.

- **Input Map** names each control by what you pressed for it in Map Inputs to Controls. This is the
  default.
- **MAME, Arcade, Brook x RPEG, Fighter, GP2040-CE, Nintendo, PlayStation, RetroArch, RetroPad, SDL
  GameInput, SDL XInput and Xbox** name it in that style, as the [table
  below](#97-where-each-control-goes) shows.

**More detail**

- **With no Input Map,** a player's controls have MAME's names. Buttons 1 to 10 and Coin have the
  Xbox button under them too, such as Button 1 over X. A single control with no input has MAME's
  name.
- **A dash** means the style has no name for the control. A picker adds MESH's name after it.
- **Adding a GP2040-CE or a Brook x RPEG** while this is on MAME, MESH offers to switch to that
  board's names. Press Keep MAME and it won't ask again.
- **A Brook x RPEG's EB1, EB2 and EB3 (Guide)** keep those names on the pictures in every style.
- **A light's name,** given in Map Lights to Controls, is always in MAME's words.

## 9.7 Where each control goes

This table has what each style calls each place on a player's panel. The first column is the name
MESH saves, so player 1's Button 1 is `P1_BUTTON1` in its files.

| MAME | Arcade | Brook x RPEG | Fighter | GP2040-CE | Nintendo | PlayStation | RetroArch | RetroPad | SDL GameInput | SDL XInput | Xbox |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Button 1 | P1 | 1P | LP | B3 | Y | Square | Y | B | Button 3 | Button 3 | X |
| Button 2 | P2 | 2P | MP | B4 | X | Triangle | X | A | Button 4 | Button 4 | Y |
| Button 3 | P3 | 3P | HP | R1 | R | R1 | L | Y | Button 11 | Button 6 | RB |
| Button 4 | K1 | 1K | LK | B1 | B | Cross | B | X | Button 1 | Button 1 | A |
| Button 5 | K2 | 2K | MK | B2 | A | Circle | A | L | Button 2 | Button 2 | B |
| Button 6 | K3 | 3K | HK | R2 | ZR | R2 | R | R | Axis 6 + | Axis 6 + | RT |
| Button 7 | P4 | 4P | 4P | L1 | L | L1 | L2 | L2 | Button 10 | Button 5 | LB |
| Button 8 | K4 | 4K | 4K | L2 | ZL | L2 | R2 | R2 | Axis 5 + | Axis 3 + | LT |
| Button 9 | L3 | - | L3 | L3 | L3 | L3 | L3 | L3 | Button 8 | Button 9 | LS |
| Button 10 | R3 | - | R3 | R3 | R3 | R3 | R3 | R3 | Button 9 | Button 10 | RS |
| Buttons 11 to 16 | - | - | - | - | - | - | - | - | - | - | - |
| Coin | Coin | Back | Coin | S1 | Minus | Select | Select | Select | Button 5 | Button 7 | Back |
| Start | Start | Start | Start | S2 | Plus | Start | Start | Start | Button 7 | Button 8 | Start |
| Guide | - | - | - | A1 | Home | PS | - | - | Button 6 | Button 11 | Guide |
| Touchpad | - | - | - | A2 | Capture | Touchpad | - | - | - | - | - |
| Extra 1 | - | EB1 | - | - | - | - | - | - | - | - | - |
| Extra 2 | - | EB2 | - | - | - | - | - | - | - | - | - |
| Extra 3 (Guide) | - | EB3 (Guide) | - | - | - | - | - | - | - | - | - |

**An example panel.** Player 1 has a stick and eight buttons on the MAME Standard layout.

```
                 Coin  Start

                 1     2     3     7
   Joystick
                 4     5     6     8
```

These are the same eight buttons as each board or gamepad names them.

```
  Arcade         Brook x RPEG   GP2040-CE      Xbox
  P1 P2 P3 P4    1P 2P 3P 4P    B3 B4 R1 L1    X  Y  RB LB
  K1 K2 K3 K4    1K 2K 3K 4K    B1 B2 R2 L2    A  B  RT LT
```

Wire each button to the input that the board's column gives for its place, and tie the light under
it to the control at that place. On a GP2040-CE, the first button of the top row goes to B3 and its
light to player 1's Button 1.

| Buttons | MAME Standard's rows |
|---|---|
| 8 | 1 2 3 7 over 4 5 6 8 |
| 6 | 1 2 3 over 4 5 6 |
| 5 | 1 2 3 over 4 5 |
| 4 or fewer | One row, from 1 |

Another layout puts the same numbers elsewhere, such as Neo Geo (A B C D) in one row of four. The
panel picture shows where each one sits.

**More detail**

- **Fighter** is shown for eight buttons. With five or six it stops at the last kick the panel has,
  and with four or fewer every button is a punch.
- **The joystick, special controls and Admin Controls** have the same name in every style but Input
  Map. The two SDL styles call the joystick Hat 1.
- **Extra 1, Extra 2 and Extra 3 (Guide)** are a Brook x RPEG's. They send a key in every controller
  mode, so they aren't buttons 9 and 10. Each of the board's player ports has its own three, and
  they light with the Admin Controls group.
- **SDL GameInput and SDL XInput** name each place by the input MESH reads from an Xbox gamepad,
  with the Xbox word beside it, such as "Button 3 (X)". MESH reads one through GameInput if Windows
  has GameInput version 4, and through XInput if it doesn't.
- **An Input Map made with one of the two** works with the other. Once MESH has read the gamepad, it
  names each input as the gamepad sends it now. Pick the style for the one MESH reads yours through,
  and its names match your Input Map.
- **If MESH can't tell two gamepads apart,** please map yours again. Windows can give one gamepad a
  different USB ID in each of those two ways. MESH still finds it and its panel module, unless
  another of the same type could be the one meant. That is one plugged in that you haven't mapped,
  or one you have mapped that isn't plugged in.
- **If the Guide button does nothing in MESH,** Windows may be opening Game Bar with it, from an
  Xbox gamepad or an encoder in XInput mode. Turn off **Allow your controller to open Game Bar** in
  Windows Settings > Gaming > Game Bar.

## 9.8 Which player a light belongs to

Each light has two settings in [Edit Lights](#control-and-reacts-to). **Control**
decides which game colour it shows. **Reacts To** decides which player's [game
events](#game-events) it plays, such as a flash as they fire.

| Light | Control | Reacts to | What it shows in a game |
|---|---|---|---|
| A player's | One of the player's controls | That player | The game's colour for that control |
| Any Player, such as a shared trackball's | One of a player's controls | Every player | The game's colour for that control |
| An Admin Control's | An Admin Control | Every player | The effect of the Admin Controls group |
| A cabinet light, such as a marquee or a trim strip | None | Every player, or its port's player on a board with a port for each | The effect of the Other Lights group |

The groups are set under [What Each Control Group
Does](#what-each-control-group-does).

**More detail**

- **How they are set.** Set Up LED Controller Lights gives each light its board's player. Map Lights
  to Controls then gives it the player of the control you click. A cabinet light is Not a Control
  Light there.
- **On a board with a port for each player,** such as a Brook x RPEG, Map Lights to Controls ties a
  light only to its port's player's controls or to an Admin Control. One marked Not a Control Light
  reacts to its port's player, until you change Reacts To in Edit Lights.
- **On a Brook x RPEG,** Player Assignment under Auto-Configure Panel & Lights sets which player
  each port reacts to. Extra 1, Extra 2 and Extra 3 (Guide) start on Any Player.
- **In a one-player game,** every player's lights can play player 1's effects. That needs Light
  Every Player's Controls in One-Player Games on ([During Play](#184-during-play)).

## 9.9 Panel Picture

This draws your panel as you have described it. Click a control to change it. Each click moves it on
to the next of these.

| It looks | What it means |
|---|---|
| Green | It is on the panel and should light |
| A grey outline | It is on the panel, with no light in it |
| Faded, with a dashed outline | It isn't on the panel |

![The panel picture with a lit control, an unlit one and one not on the panel.](manual/images/panel-picture.png)

The four directions of a Leverless or WASD panel change together. If a button or coin slot has no
LED, set it to the grey outline. MESH then stops counting it as a light you still have to map, and a
game that uses it can still fit perfectly.

While a game runs, or you highlight one in your [frontend](#frontends), each
control with a light has a ring in its colour for that game. A line over the picture names the game.
For a game you highlight, the rings last as long as [Frontend Preview
Time](#frontend-preview-time).

**Each player's heading** says how their lights stand.

- **⚠ 2 unlit** means two controls should light and have no light tied to them.
- **2 lit off the panel** means two lights are tied to controls that aren't on the panel. It shows
  only when nothing is unlit.

Point at it to see which controls, of both kinds. **Edit Lights** comes with an unlit count, and
opens the [LED controller](#led-controller) that could light them. If more than
one could, it asks which.

**More detail**

- **If you add a light later,** map it in Edit Lights and the control counts as lit. Fill Remaining
  Buttons leaves a control with no LED alone.
- **On a GP2040-CE,** the board says which of its controls have no light, and MESH marks those for
  you, apart from any that another LED controller lights. It does so as you add the board, in
  Auto-Configure Panel & Lights and at Query Device, and says which it marked. A control with only a
  [reactive LED](#reactive-leds) counts as having a light.
- **Extra buttons.** Buttons 9 to 16, the system buttons and the special controls have no faded
  look, so taking one off the panel takes it off the picture. If the layout keeps a place for one of
  the buttons, it stays, faded.
- **The rings.** Each is the colour the light rests at, and a light that rests dark has none. With
  Live Panel Pictures on, each follows what its light is doing now ([Game
  Colours](#185-game-colours)).
- **An information icon** beside a player's name says that a board or a layout places their
  controls. It is orange if the board places only some of the buttons.
- **A Leverless + WASD panel** has two Up buttons, one for the thumb and one above Down. A game sees
  one Up, so both show the joystick's colour. Each light has its own effect, brightness and place.
  On a GP2040-CE, Query Device adds both by name.
- **To see every light a GP2040-CE reports,** run `MESH.exe -scangp2040ce`. It changes nothing.

### How lit controls are counted

MESH counts every control on a player's panel that should light, across all your LED controllers.
Buttons on one board and Coin and Start on another all count.

- **Each direction** of a Leverless or WASD panel counts on its own.
- **A joystick** counts only if it has a light, on the stick or any of its directions, as most have
  none. One with no light doesn't count against a game in Game Fit either.

The count is on each player's row in Diagnostics > Health Checks, in Home's LED Controllers box and
over each player's picture in Edit Lights. Your controls may not have lights, so Health
Checks, Home and the picture on Panel Layout only show it once a light is tied to a control or
waiting to be.

Health Checks also names these under each player.

- Every control that should light and has no light, and how many of your games with colours use it.
- Every light tied to a control that isn't on your panel. Add the control to the panel if you have
  it, or leave the light as it is.
- A stick with no light, for information, and a board that reports places for only some of the
  buttons, until you lay the rest out in a layout editor.

## 9.10 Make the Picture Look Like My Cabinet

In this box, over the panel picture, you can import an image of your panel and drag each control
onto its button. The pictures and moving effects then match your real panel.

**One Control Panel for All Players** says whether your players share a panel. On by default.

| | On, for an arcade cabinet | Off, for fightsticks, hitboxes and gamepads |
|---|---|---|
| A moving effect | Crosses every player's controls as one | Crosses each player's controls on their own |
| The picture | One drawing of the whole panel | One for each player |
| The button | **Open the Layout Editor** opens the [Control Panel Layout Editor](#912-the-control-panel-layout-editor) | **Open a Layout Editor ▾** lists each player's own [layout editor](#911-the-layout-editors) |

**More detail**

- **On,** the order is the one you place the players in, or left to right from player 1 until you
  do. It doesn't matter which LED controllers light them. Under the drawing, each player has a line
  with their LED controller, their unlit controls and Edit Lights.
- **Off,** each player's controls sweep on their own, even on one board. A small **Player N Layout
  Editor** button is at the top right of each player's picture. A player with no game buttons is
  greyed in the list.
- **A board that reports where its lights sit** has them placed at its player's spot. Two GP2040-CE
  boards then sweep as one cabinet.
- **A change here** shows at once, even on an effect that is playing, and in Home's picture.

## 9.11 The layout editors

Each player has a **Player N Layout Editor**, where you drag each control to where it sits on your
panel. Use it for a stagger, an arc or a Start button away from the rest.

![The Player 1 Layout Editor.](manual/images/layout-editor.png)

- **If your players have a panel each,** open it from Open a Layout Editor ▾, from the player's
  picture or from the player's own settings.
- **If your players share a panel,** open the [Control Panel Layout
  Editor](#912-the-control-panel-layout-editor) and press **Edit Layout** on a player.

**Save Layout** saves the layout, with any controls you added, removed or changed, and puts the
player on it. Nothing changes until then. It also turns Load panel layout from controller off, so
your layout is the one drawn. If you close with unsaved changes, it asks first.

These rows are above the drawing. The arrow beside their heading folds them away.

| Row | What it does |
|---|---|
| **Layout** | Opens another layout for this number of buttons, marked Official or Custom |
| **Controls** | Counts the controls on the panel. **Add or Remove Controls** changes which there are |
| **Selected** | Moves, lines up or changes the controls you have selected |
| **LEDs** and **Run** | Lay out a light with several LEDs, once the player has one ([LED bars](#led-bars)) |
| **Canvas** | Sets the size of the drawing |
| **Background Image** | Puts an image of your panel behind the controls ([A background image](#a-background-image)) |

**Selected**

Click a control to select it, and Ctrl+click to add others.

| Control | What it does |
|---|---|
| **Select** | Selects Buttons, Movement, Misc + special or Everything, which takes in the LED bars. **Clear** selects none |
| **X** and **Y** | Where the selection is, from the top left. Type a place and press **Set** or Enter. A group keeps its spacing |
| **Align Left**, **Align Top** | Line up two or more controls |
| **Space Evenly** | Spreads three or more evenly from left to right |
| **State** | **Lit**, **Unlit**, **Hidden** or **Delete**. A right-click on a control has the same |
| **Remove Control** | Takes the selected controls off and forgets their places, without asking. Undo brings them back |

Unlit is on the panel with no light in it, drawn with a grey ring. Hidden is off the panel with its
place kept, drawn faint and dashed. Delete takes it off and forgets its place, after asking. The
highest game button can't be hidden, as it sets how many the player has.

**The bar over the drawing**

| Control | What it does |
|---|---|
| The two magnifiers | Zoom out and in, from 50% to 400% |
| **Zoom to Fit** | Shows the whole panel, from 25% to 150% |
| **Snap to** | How far each step of a drag is, Free (0.1 pitch), Half pitch or Whole pitch. Half pitch by default, then the last you picked |
| **Show Grid** | Shows the grid controls snap to, with the whole pitches numbered along the top and left. On each time it opens |
| **Control Labels** | Changes how controls are named |
| **Undo**, **Redo** | Take back or put back each change, a whole drag being one |
| **Drag to** | What dragging the image does. Move, Resize or Crop, and Move each time it opens |

**Keys**

| Keys | What they do |
|---|---|
| Arrow keys | Move the selected controls a tenth of a pitch. With Shift, a whole pitch |
| Ctrl+Z, Ctrl+Y | Undo and Redo |
| Ctrl with the mouse wheel, or with plus or minus | Zoom. The wheel zooms on what you point at |
| Ctrl+0 | Zoom to 100% |
| The mouse wheel, zoomed in | Scrolls. With Shift, it goes from side to side |

**More detail**

- **Saving under a name.** **Save as** starts with the open layout's name, so saving updates that
  layout. Saving over one of MESH's keeps your version beside the original. MAME Standard can't be
  saved over, so a new name is filled in for you.
- **If another player uses the layout,** the note beside Save as names them in orange, as their
  panel changes too. Give it a new name to change only this player's.
- **Delete Layout** deletes one of yours, and any player using it goes to MAME Standard. For one of
  MESH's it reads **Reset Layout**, and deletes your version. Both ask first, then close the editor.
- **The canvas** is inside a light red band. Drag a control into the band and the canvas grows. To
  set it yourself, type a **Width** and **Height** and press **Set**, or press **Fit Canvas to
  Controls** to trim every side to them. It can't be smaller than the controls on it.
- **Measuring.** **Tenths** and **Millimetres** switch every length between tenths of a pitch and
  millimetres. **Button Pitch (mm)** is the distance between two buttons, from 10 to 100. 36 by
  default, for 30 mm buttons.
- **A light with no control here.** If one of the player's lights is tied to a control that isn't on
  the layout, a button under the hint line adds it.
- **Undo** goes back to when the editor opened, up to 100 changes. It leaves out importing or
  removing an image, the name and the zoom. The hint line says what changed.
- **Below 50% zoom,** the numbers at the edges are hidden and the hint line suggests zooming in to
  place controls precisely. You can still drag.
- **The window** opens at nine tenths of your display's size, then as you last left it. The drawing
  fits the window until you zoom.

### Admin Controls on a player's panel

An [Admin Control](#95-admin-controls) can sit on a player's panel.

1. Tick it in the Admin Controls picker on the Control Panel tab, if it isn't already.
2. In the player's own editor, tick it under Admin Controls on This Panel in Add or Remove Controls.
   You can also click it in the row under the drawing, or drag it up from there.

**More detail**

- Its light keeps the effect of the Admin Controls group, and doesn't take the player's game
  colours.
- It moves with the player's panel. It is saved for the player, so another player using the same
  layout doesn't get it.
- Each Admin Control has one place, so putting it here takes it from wherever it was. **Hidden**
  puts it back in the Admin row. **Delete** takes it off your cabinet's Admin Controls.
- A moving effect crosses it only with Admin Controls on under [Which Controls Join the
  Wave](#which-controls-join-the-wave), which is off by default.

### LED bars

You can lay out a light with several LEDs one LED at a time, such as a strip round the case or a
ring round a button. A moving effect then runs along it in step with the buttons.

1. Tie the light to one of the player's controls in [Edit
   Lights](#control-and-reacts-to), if it isn't already. Pick Case for a strip
   round the case.
2. Pick the light in the **LEDs** list and press **+ Add Bar**. A bar of the LEDs you haven't placed
   yet appears, with its first and last numbered and an arrow for the way they count.
3. Drag the bar into place, and drag an end to stretch it.
4. Set the rest on the **Run** row, which changes the one bar you have selected. **LEDs** is which
   ones it has, **Length** how long it is, **Reverse** which way it counts, and **Rotate** turns it
   a quarter turn.
5. Add more bars for the same light if it runs along several sides.

![A strip round the case laid out as four bars.](manual/images/layout-led-bars.png)

To take a bar off, select it and press **Remove Control**.

The count beside the list says how many LEDs you have placed. The light plays as one until each has
been placed once.

**More detail**

- The panel pictures then draw each LED where you put it, in its own colour as it plays if Live
  Panel Pictures is on. A ring a board reports, such as a GP2040-CE's, is drawn the same way.
- While Load panel layout from controller is on, places the board reports are used ahead of your
  bars.
- A light that is greyed says why. Coloured as one means its LEDs can't have colours of their own.
  LED count not read means you need to press Query Device in Edit Lights first, for a WLED segment.

### A background image

An image behind the controls lets you drag each one onto its real button. Take the picture from
straight above.

1. Press **Import Background Image**. MESH takes a PNG, JPEG, WebP, BMP or GIF, and keeps its own
   copy.
2. **Set Scale** starts by itself. Click the centres of two buttons that are next to each other, and
   the image is sized so they are one button pitch apart.
3. **Click Each Control** follows for the first image. Click each control's button as it asks, or
   press **Skip This Control**. With two or more controls selected first, it asks for those alone.
4. Press **Save Layout**, or **Save Placements** in the Control Panel Layout Editor.

The blue strip over the drawing says what to click. **Escape** stops the step and keeps the controls
you have clicked. Undo takes back all of them.

![Click Each Control asking for the next button on a panel's image.](manual/images/layout-background-image.png)

To put an image right, use these.

| Control | What it does |
|---|---|
| **Calibrate** | Has Set Scale and Click Each Control again, with the ones below |
| **Straighten**, in Calibrate | For an image taken at an angle. Click the panel's four corners from the top left, clockwise, and it is drawn square on |
| **Turn Left 0.5°**, **Turn Right 0.5°**, in Calibrate | Level an image that is nearly level |
| **Align to Image** | Once the scale is set, finds the buttons in the image and moves each control onto the nearest, within one button pitch. It asks you to click any it couldn't place |
| **Drag to** | **Move** moves the image. **Resize** has a handle on each corner. **Crop** hides what is outside its handles and never changes the file. **Reset Crop** brings it back |
| **Rotate 90°**, **Flip** | Turn the image the right way up |
| **Opacity** | How strongly it is drawn, 20%, 40%, 60%, 80% or 100%. 60% by default |
| **Remove Background Image** | Removes MESH's copy, after asking. Your own file stays |
| **Add Background Image** | Adds another, up to four, such as for a second panel beside the main one |

**More detail**

- **Turn it first.** Rotate 90°, Flip and Resize clear the scale, so you need Set Scale again after
  them. Rotate 90° and Flip clear Straighten too.
- **While the image is selected,** the arrow keys move it in place of the controls. With Drag to on
  Resize, the mouse wheel sizes it. Escape ends the selection.
- **An image MESH can't read,** such as HEIC, AVIF, TIFF or a camera's RAW, is refused with a
  message. For an iPhone's HEIC, it names the two iPhone settings that give JPEGs.
- **With more than one image,** a picker says which the row changes, and each has its own place,
  opacity and scale. To place one you add, or replace one, first select two or more controls it
  shows. Import Background Image reads **Replace Background Image** once there is one.
- **If your players share a panel,** import the image in the Control Panel Layout Editor. Each
  player's own editor shows their part of it, with only Opacity and Align to Image to change. If
  they have a panel each, import one in each player's editor.
- **Cancel** asks first, then puts the image back as it was. MESH puts it back too if it closes
  before you save. Delete Layout and Reset Layout save the image.

## 9.12 The Control Panel Layout Editor

This draws every player's controls on one panel, to scale. It is for players who share a panel, and
opens from **Open the Layout Editor**.

![The Control Panel Layout Editor with two players on one panel.](manual/images/layout-all-players.png)

- **To move a player's whole panel,** drag their coloured label, such as onto a second row.
- **To move one control,** drag it, such as the Start buttons in the middle of a two-player panel.
- **To change what a player has,** select them, then use the rows above. Layout, Controls and Canvas
  are for the selected player.
- **To change anything else for a player,** press **Edit Layout** for their own editor. LED bars,
  Delete, Remove Control, Delete Layout and Millimetres are only there.

Press **Save Placements** to keep where you have put them. A moving effect then crosses the players
as they sit, so one going down crosses the first row before the second.

**More detail**

- **What saves at once.** Picking a layout, adding or removing a control, and changing State. Cancel
  doesn't take those back. Moves and the canvas wait for Save Placements. Undo takes back a layout
  you picked. It starts afresh once you add or remove a control.
- **What Save Placements saves.** If you moved a single control or changed a canvas, it saves a
  layout of that player's own. That is their own saved layout if nobody else uses it, or a new one,
  and the note beside the button says which. A layout of MESH's, or one players share, is never
  changed. That player's Load panel layout from controller is turned off.
- **Moves you haven't saved** hold two things back. That player's layout picker waits for them, and
  Edit Layout waits for every player's.
- **An example.** With eight buttons each, pick Sega Astro / Blast City for player 1 and Sega 2P for
  player 2 for a Sega cabinet.
- **Select** has each player's panel, Admin Controls, Everything and Clear.
- **The bar** is the same as in a player's editor, with **Line Up Players** at the end to put them
  back in one line. It keeps its own zoom. Snap to starts on Free (0.1 pitch), then the last you
  picked.
- **Admin Controls** are drawn under the players. Tick them in the dropdown beside Add or Remove
  Controls, and drag each to where it sits. A moving effect crosses them only with Admin Controls on
  under [Which Controls Join the Wave](#which-controls-join-the-wave). To take
  one off your cabinet, untick it there.
- **Align to Image** looks for every player's controls together, so please drag each panel near its
  buttons first. It moves a player's whole panel, then any single control still off its button.

## 9.13 Set Up Panel

Set Up Panel takes you through describing your panel in six steps. See its own page, [Set Up
Panel](#10-set-up-panel).

## 9.14 Game Controls & Colours

**Mode: Basic and Advanced.**

See its own page, [Game Controls & Colours](#11-game-controls--colours).

## 9.15 Combo Trial

**Mode: Basic and Advanced.**

See its own page, [Combo Trial](#12-combo-trial), which has the Combo Editor too.

## 9.16 Encoders

**Mode: Basic and Advanced. You can read a board in both, and change it in Advanced.**

See its own page, [Encoders](#13-encoders).

---

# 10. Set Up Panel

**Mode: Basic and Advanced.**

**Set Up Panel** takes you through describing your control panel in six steps, so MESH knows what
each button is and which light is under it. Press the green button at the top of Control Panel >
[Panel Layout](#91-panel-layout).

![Set Up Panel on its first step, Describe Panel.](manual/images/set-up-panel.png)

| Step | What you do | It is done once |
|---|---|---|
| 1. [Describe Panel](#101-describe-panel) | Say what controls each player has | A player's controls are saved, or your cabinet has no control panel |
| 2. [Lay Out Panel](#102-lay-out-panel) | Put each control where it sits on your panel | Each player is laid out |
| 3. [Query Boards](#103-query-boards) | Let MESH read your [encoders](#encoder) | You have answered what they propose, no board can describe your panel, or every player's inputs are mapped and no Brook x RPEG waits for its answers |
| 4. [Map Inputs to Controls](#105-map-inputs-to-controls) | Press each control, so MESH knows what it sends | Every player with game buttons has an Input Map, no control is ringed orange or red, and the buttons are on the standard layout or kept as wired |
| 5. [Map Lights to Controls](#106-map-lights-to-controls) | Say which control each light is under | Every light has a control or is a cabinet light, and a Brook x RPEG's questions are answered. It isn't needed for a panel with no lights |
| 6. [Check Panel](#107-check-panel) | Press each button and see its light | Every control has an input or is marked Not Wired, and step 5 is done |

The list on the left ticks each step once it is done, however you did it, and you can open any step
from it. Set Up Panel opens on the first step left. A step that isn't done has a blue edge, and a
line in bold that says what to do. The next button to press is the green one. **Next** moves on, and
reads **Finish ✓** on the last step.

On Panel Layout, a green tick beside the button means every step is done, and an orange ! names the
next one. While a step is left, Home's Getting started lists **Continue setting up my panel** once
the Setup Wizard is finished.

**More detail**

- **If none of your controls have lights,** please still set up your panel, so that MESH can show
  you what each control does in a game ([Panel View](#panel-view)). If you have
  no LED controller set up, Map Lights to Controls reads Not needed when Native LED Control is off,
  or when you have set every control to Unlit on Describe Panel.
- **If your cabinet has no control panel,** every step after the first reads Not needed.
- **With no [LED controller](#led-controller) turned on,** the buttons on the last
  two steps are greyed, with the reason. Scan LED Controllers, on Map Lights to Controls, looks for
  yours.
- **If a GP2040-CE filled in a player's Input Map,** Map Inputs to Controls reads Not needed for
  that player.
- **If a player has more than one [panel module](#panel-module),** Set Up Panel
  names the module each step saves into. After + Add a Module, it opens on Describe Panel.
- **Map Inputs to Controls, Map Lights to Controls and Check Panel** open at nine tenths of your
  display's size, then as you last left them. Their pictures open fitted to the window.
- **Over each picture** are Control Labels and the zoom buttons, as in [a layout
  editor](#911-the-layout-editors). Below 50%, the control you point at is shown
  larger, so you can read it before you click.

## 10.1 Describe Panel

This has Panel Layout's own questions, and saves each change at once. It asks whether your
cabinet has a control panel, with or without lights, how many players have one and how you want
controls named. Then it asks for each player's Movement, Game Buttons, Misc Buttons, Special
Controls, Input Mode and Game Button Layout. [Players](#93-players) explains
each, and Load panel layout from controller. Admin Controls come last.

The **Example Layout** draws the player's controls beside the questions, or under them in a narrow
window. Point at a control for its name, and click it to set it Lit, Unlit or Hidden. The legend
shows how each looks. **How to Wire**, **↺ Reset Player N** and **+ Add a Module** are as on Panel
Layout. Once a player has two [modules](#94-panel-modules), you pick between
them at the top of their questions.

## 10.2 Lay Out Panel

This shows your panel, with a line for each player saying whether they are laid out.

- **One Control Panel for All Players** says whether your players share a panel, as on [Panel
  Layout](#910-make-the-picture-look-like-my-cabinet).
- **If they share one,** the button opens the Control Panel Layout Editor. If not, it opens the
  editor of the first player not laid out, and each player has an **Edit Layout** too.

If the picture is right as it is, press **Next** to keep it.

## 10.3 Query Boards

MESH reads your encoders as this opens, and says what they describe. It writes nothing to them.
**Query Again** reads them again, such as after you plug one in. MESH also reads them again if a
player's module changes while Set Up Panel is open.

**Review Proposal** opens [Auto-Configure Panel & Lights](#104-auto-configure-panel--lights), so you can
check what it found and apply it.

### Your Brook x RPEG and your panel

A Brook x RPEG reports four players, whatever your panel has, so MESH asks which of them are real.

1. On **Query Boards**, press **Review Proposal**. Player 1, and any player you have already
   described, start switched on. Switch on the others you have.
2. Press **Apply**. MESH describes those players for you. A port left off is left out, unless it
   belongs to a player you have described, who stays as they were. If its buttons send keys, each
   lit one is tied to the Admin Control its key is for. One MESH can't tell becomes a cabinet light.
3. On **Map Lights to Controls**, answer the board's box if there is one, and press **Save
   Answers**. It is greyed until each Admin Control is picked. Your answers are saved in MESH, and
   nothing is written to the board.

Until you have done the first two, Map Lights to Controls waits, with **Go to Query Boards**. Query
Boards isn't ticked until then either, even with every player's inputs mapped.

Each port shows how many lights it has. On Map Lights to Controls, it also says if its buttons send
keys.

**What it can ask**

| For a port your panel doesn't have | What it does |
|---|---|
| **Admin Controls** | Ties each lit button to the Admin Control you pick. MESH picks one from the button's key if it can. **No Light** makes it a cabinet light |
| **Leave Out** | Takes the port's lights out of MESH, which then doesn't light them. The board keeps the port's keys and settings |
| **Cabinet Lights** | Keeps them as cabinet lights |
| **Add Player N** | Opens Describe Panel to add that player |

![The answers for a Brook x RPEG port your panel doesn't have.](manual/images/rpeg-panel-answers.png)

| For a light with no control on your panel | What it does |
|---|---|
| **Admin Control** | Ties an extra button that sends a key, such as Extra 1, to its Admin Control. It is greyed for any other light |
| **Not on My Panel** | Keeps it as a cabinet light |
| **Add to My Panel** | Opens Describe Panel to add the control |

**More detail**

- **Recommended,** in green on the edge of an answer, marks the one MESH suggests. For a port, that
  is Admin Controls if it sends keys or you have answered one of its lights, and Leave Out if not.
  For a light, it is Admin Control for an extra button that sends a key, and Not on My Panel for any
  other.
- **Leave Out is greyed** if you have already answered one of the port's lights, as that light stays
  lit.
- **An Admin Control you pick** is added to your panel, lit, if it isn't there yet.
- **If every button is No Light,** MESH keeps the port for its keys and lights nothing on it.
- **Bring Back** is beside each port left out or kept for its keys. After it, press Query Device in
  the board's Edit Lights to add its lights again.

## 10.4 Auto-Configure Panel & Lights

This reads your encoders and suggests each player's buttons, extra controls and movement. Nothing
changes until you press **Apply**, and it never writes to a board.

It reads a Brook x RPEG, a GP2040-CE with Host Lighting switched on or an Ultimarc I-PAC Ultimate
I/O that you have added and turned on under LED Controllers. With none, the button is greyed with
the reason.

| Part of the proposal | What it shows |
|---|---|
| **Players** | A box for each board, with each player or port it has and a switch for it. Port 1 is player 1, and so on. Apply sets up the ones switched on, and the others stay as they were |
| **Control Layout (Positions)** | What the encoders found for each player, and how MESH knows. If two disagree on the movement, you pick |
| **Admin Controls** | Each Admin Control your encoders send a key for and your panel doesn't have, with a switch that starts on. Apply adds those left on to the Global row |
| **What the Devices Could Not Tell MESH** | What you need to answer yourself, and what each board couldn't report |

![Auto-Configure Panel & Lights with its proposal for a Brook x RPEG.](manual/images/auto-configure.png)

**What to check before you apply**

- **Is each player real?** A board comes from the factory set up for every player, so MESH can't
  tell a wired panel from one that isn't there. A player who matches the factory settings starts off
  with an orange line. Switch on the ones you have. On a Brook x RPEG, player 1 and players you have
  described start on.
- **Is the movement right?** An Ultimarc board wires a joystick and a hitbox to the same four pins,
  so MESH marks its answer as an assumption. If it is wrong, set Movement on Describe Panel after
  you press Apply. A GP2040-CE that lights Up and Down shows which stickless style it is. If MESH
  can't tell, it picks Leverless, so please check it.
- **Is the number of buttons right?** Apply sets Game Buttons to what the board has, in place of
  your own. If your panel has fewer, set Game Buttons again on Describe Panel.
- **Is each light right?** A control with no light on these encoders is marked unlit, unless
  something else lights it. A Coin button lit by an LED strip is one, if the strip's light isn't
  tied to Coin yet. It lights once you tie it, but Describe Panel draws it unlit until you click it
  there and pick Lit.

**More detail**

- **A key MAME uses for two Admin Controls** has a list in place of a switch, so you can say which
  it is. It starts on Not an Admin Control.
- **A GP2040-CE's layout.** If it gives a place for every one of a player's buttons, Apply saves
  them as a layout named after the board and player, such as GP2040-CE P1. If that name is taken, it
  asks **Keep Both** or **Save Over It**. The board still draws the panel until you turn Load panel
  layout from controller off.
- **A GP2040-CE's Input Map.** Apply fills this in for each player switched on, so you don't have to
  press them. The board needs to be in XInput or Keyboard mode. An Input Map you made by pressing is
  kept. If MESH can't tell the board from another controller like it, it says so, and you press that
  player's controls in [Map Inputs to Controls](#105-map-inputs-to-controls).
- **A control a GP2040-CE sends nothing for,** such as A2 (Touchpad) in XInput mode, is left without
  an input.

### Which player a Brook x RPEG's lights react to

Each port has a **Player Assignment**, Any Player or Player 1 to 4. Its lights play that player's
[game events](#game-events) and show that player's game colours.

- **Lights on this port**, folded under each port, gives each light a Player Assignment of its own.
  It follows the port's until you change it.
- **EB1, EB2 and EB3 (Guide)** start on Any Player, as they send a key in every mode. A port with
  only those three lit starts off, unless it is player 1's or a player's you have described.
- **If you switch off the port of a player you have described,** its lights that were on that player
  go to Any Player. Switching it on again moves them back.

### Which player a GP2040-CE is

Each GP2040-CE has a picker for its player.

- **Follow XInput** uses the player Windows gives the board in XInput mode, and says which that is.
- **Player 1 to Player 4** sets it by hand. This also changes the board's Player Source on LED
  Controllers to MESH mapping, and moves its lights to that player.

Windows can number controllers by the order they are plugged in. If yours change, please pick the
player by hand. A board Windows gives no player, such as one in keyboard mode, is left out until you
pick one.

## 10.5 Map Inputs to Controls

This asks you to press each control, and saves what each one sends as the player's [Input
Map](#input-map).

![Map Inputs to Controls asking for Player 1's top-left button.](manual/images/map-inputs.png)

1. Press the control outlined on the picture and named above it. MESH moves on as soon as it hears
   it.
2. Carry on through each player's game buttons, Start, Coin and stick, then the other controls and
   Admin Controls. The count shows how far you are.
3. Look over the [Review page](#the-review-page), which opens after the last one. **Review the
   Inputs** opens it sooner.
4. Press **Accept** to save.

If a control doesn't answer, use one of these.

| Button | What it does |
|---|---|
| **Back One** | Asks for the last control again |
| **Start Again** | Puts back the inputs you opened with and asks from the first control. It asks first if you have changed any |
| **Not Wired** | Marks a control with nothing to press, such as an unwired button or a lit ring. It clears any input the control has |
| **Pick From a List** | Lets you pick the input by name, then asks for the next control. You can type to search, and those keys don't count as presses |
| **Skip** | Leaves the control as it is. The Review page lists it if it has no input |

**Received** says what MESH heard and from which device, or that it has heard nothing for 5 seconds.
**Listening To** names the devices it hears. **Mapped So Far** has the last eight controls you
answered.

**More detail**

- **Once every player has an Input Map,** Set Up Panel's button opens the Review page, or The
  Standard Layout if a player's buttons are wired another way. Panel Layout's own button starts at
  the first control.
- **What it hears.** A key, a controller's button, stick or trigger, or a mouse button. MESH has to
  be in front for keys and controllers.
- **For a mouse button,** click off MESH once, then press it, as MESH hears it while the desktop or
  another program is in front. It listens there only while a window waits for a press, and never for
  keys. It asks for a mouse button only if it has a light.
- **If MESH refuses a press,** it says why. Another control may already send it, or it may be
  another player's key or controller. It may also be from a keyboard that isn't your panel, or you
  pressed two buttons at once.
- **Touchpad** isn't asked for on a panel in XInput mode, as it sends nothing there, unless the
  board sends a key for it. On Auto, a panel counts as in XInput mode if every GP2040-CE that lights
  it is in that mode. MESH reads them as this window opens. The Review page names what was left out.
- **The mouse wheel** zooms without Ctrl here, and no key does, as every key counts as a press.

### The Review page

Each control has a ring that says how it stands.

| Ring | What it means |
|---|---|
| Green | It has an input of its own |
| Orange | Please check it. Another control may send the same input |
| Red | It has no input |
| None | You marked it Not Wired, or it wasn't asked for |

![The Review page with two inputs to check and one control with no input.](manual/images/map-inputs-review.png)

**Needs a Look** lists the orange and red ones. Click one, there or on the picture, then pick what
to do.

- **Press Again** asks for it again.
- **Not Wired** marks it as having nothing to press.
- **Clear** takes its input off. If two controls are the wrong way round, clear both, then press
  each again.
- **Pick From a List** gives it an input by name, for a control MESH can't hear, such as one wired
  to another computer.

**Accept** saves everything and closes the window, or opens [The Standard
Layout](#the-standard-layout) if your buttons are wired another way. You can accept with some still
to check, and come back. Nothing is saved until then, and **Close** asks first if you have changed
anything.

**More detail**

- **A note under the picture** says if MESH can't read a player's gamepad buttons as MAME numbers
  them, and why. It goes by your first MAME, and shows only once you have added a MAME and with
  Follow MAME's Control Remaps on. If it asks you to, map that player's inputs again or check them
  on Check Panel.
- **A gamepad's input picked from the list** isn't tied to one gamepad, so it counts from any of
  that player's.

### The Standard Layout

Most games expect a player's buttons in MAME's order, 1 2 3 7 over 4 5 6 8. If yours are wired
another way, the Review page says so, and Accept saves your inputs and opens **The Standard
Layout**. Your panel works either way, so you can keep it as it is.

| Button | What it does |
|---|---|
| **Keep As Wired** | Keeps the panel as it is. It asks again only if you map different inputs |
| **I'll Rewire Later** | Closes the window. The step in Set Up Panel opens this page again |
| **Check Rewiring** | Asks you to press the places you moved. Accept then saves them, and moves each light with its button |

The places to change are ringed orange. There is a box for each way to put them right.

| Box | When it shows |
|---|---|
| **Move These Wires** | A wire is on another pin. Unplug all the wires it names, then plug each into its new pin. It uses the board's own names for the pins if MESH knows them |
| **Set These Keys Back** | A pin's key was changed in the board's own software. Set it back there |
| **Right in Keyboard Mode Only** | The board is right in its keyboard mode, but not in its game controller modes. Move each wire it names, and give its new pin the key it names |
| **Or Set It on the Board** | The board's own settings can do it without moving a wire, such as Pin Mapping in a GP2040-CE's Web Configurator, or the keys in a keyboard encoder's own software |
| **Set the Board's XInput Layout**, or **The Board's XInput Preset** | An Ultimarc board is in its XInput preset. It has the layout to set in WinIPAC |

![The Standard Layout naming the wires to move.](manual/images/standard-layout.png)

If only RetroArch reads your gamepad another way, the box is **RetroArch Reads Your Gamepad by Its
Labels**. No wire needs moving. Set RetroArch's binds or a core's remap, or press **Done**.

**Before you rewire,** see which of your emulators it would change.

- **Who Reads the Buttons** says which read them as they are sent, and which are set up to suit your
  wiring now, by MAME's settings, RetroArch's binds or a core's remap.
- **Check These After Rewiring** lists other settings you may have changed to suit it, such as
  TeknoParrot's buttons.

**Once Check Rewiring finds every button right,** the page offers **Reset MAME's Remaps** and
**Reset RetroArch's Remaps** if those were set up for the old wiring. Reset gives the buttons back
their defaults, and keeps a copy of the file beside it first. **Undo** puts back what Reset changed.

**More detail**

- **Reset and Undo need the emulator closed.** For MAME, every MAME has to be. If you have several,
  each that needs it has a box with its title from Emulators > MAME, such as MAME Instance 2
  (RetroBat).
- **If Reset can't change a file,** it names it so you can.
- **RetroBat's MAME** has no Reset while RetroBat's own setting is on Auto, as RetroBat sets those
  buttons as each game starts with a gamepad or a lightgun. The page names the buttons, so you can
  change them in RetroBat's controller settings.
- **How emulators are named.** By the platforms your [frontends](#frontends) run
  on them. Each MAME is judged on its own. If you have several, one with no platform has its title
  from Emulators > MAME.
- **If an I-PAC can't be read,** such as right after WinIPAC writes to it, MESH tries for a few
  seconds. If it still can't, it asks before checking against the keys it read last, or MAME's own
  keys if it has never read the board.
- **Start and Coin** are checked too. Buttons 9 to 16 aren't.
- **Check Rewiring** can't save while Check Panel or another window has the lights.
- **An I-PAC 4 or Mini-PAC 4 in XInput mode** first needs switching to DInput. Hold Start 1 and P1
  SW4 for ten seconds.

## 10.6 Map Lights to Controls

This turns on one light at a time, and you press the control it is under ([Map Lights to
Controls](#map-lights-to-controls)).

If one of your boards has no lights named yet, [Set Up LED Controller
Lights](#set-up-led-controller-lights) opens first. Once every light is done, the
button becomes **Check Tied Lights**, which turns on each in turn for you to check ([Check Tied
Lights](#check-tied-lights)).

**Your LED Controllers** lists each one, with its status and how many controls its lights are tied
to. **Scan LED Controllers** looks for more. A Brook x RPEG with lights your panel doesn't have asks
about them here ([Your Brook x RPEG and your panel](#your-brook-x-rpeg-and-your-panel)).

## 10.7 Check Panel

This lets you press each button and see that the right light comes on. Everything else goes dark
while it is open, and your lights come back as you close it.

![Check Panel.](manual/images/check-panel.png)

It needs a light tied to a player's control. It can't open while Edit Lights, Map Lights to Controls
or Map Inputs to Controls is open, or while DOFLinx lights a game.

### Press Test

The window opens here if a player has an Input Map. If none has, it opens on Buttons and Press Test
is greyed. It hears your panel as Map Inputs to Controls does, so keep MESH in front for keys and
controllers.

1. Press a button on your panel. Its light goes white, and its control is ringed green on the
   picture.
2. If another button's light comes on, press **Not This Light**, under Wrong light? After asking, it
   unties the light and opens Map Lights to Controls, so you can tie it again.
3. Carry on until **Left to Press** is empty. The count over the picture shows how many you have
   pressed.

An orange ring means the control has no light, its light was tied by a click, or its input is on
more than one control.

**Received** says what MESH heard and what it reached, such as "Player 1, Button 4 · light "P1
Button 4" · MAME: Button 4". The last part is the button MAME reads it as. If it hears nothing for 5
seconds, it says so and what to try. If MESH can't hear a player, click a control on the picture to
light it. That doesn't count as a press.

### The colour steps

These light your panel, and the picture in the same colours. A button in another colour than the
picture shows is tied to the wrong control. Map Lights to Controls puts it right.

| Step | What it shows |
|---|---|
| **Buttons** | Each kind of control in a colour of its own, the same for every player and whatever your games use. The colours are named above the picture |
| **Players** | Player 1 in green, 2 in blue, 3 in orange and 4 in purple |
| **Directions** | Up in green, Down in red, Left in blue and Right in yellow. It shows only if a direction has a light, as on a leverless panel |

Players and Directions show only if no player has an Input Map, as the Press Test covers both. If
more than one player has lights, the **Light** list picks one or all of them. Check Panel saves
nothing from these steps.

**The colours on Buttons**

| Control | Colour |
|---|---|
| Button 1 (X) | Blue |
| Button 2 (Y) | Yellow |
| Button 3 (RB) | Magenta |
| Button 4 (A) | Bright green |
| Button 5 (B) | Red |
| Button 6 (RT) | Cyan |
| Button 7 (LB) | Orange |
| Button 8 (LT) | Purple |
| Button 9 (LS) | Violet |
| Button 10 (RS) | Teal |
| Start | White |
| Coin | White, blinking |
| Any other control | Dark green, then brown, then white |

---

# 11. Game Controls & Colours

**Mode: Basic and Advanced.**

Control Panel > Game Controls & Colours says which colour each control has in a game, and what that
control does. MESH ships colours for about 2,000 games and lights the right ones as you play. Here
you can change them, or paint a game that has none.

![Game Controls & Colours with Street Fighter II open.](manual/images/game-controls-colours.png)

**To change a game's colours:**

1. Pick its **Platform**, such as Arcade (MAME), and pick the game in the list.
2. Change a colour in the table, or turn on **Control Panel View** and click a control on your
   panel.
3. Press **Save Game**.

What you save is your own. MESH uses it over its own colours, and an update never overwrites it.

While a game is open here, your lights show its colours as you change them, before you save. They
stop when you leave the page or a game starts.

| Section | What it covers |
|---|---|
| [Painting a game](#111-painting-a-game) | Finding a game, and giving its controls colours |
| [Game Colours](#112-game-colours) | Turning one game's colours off |
| [Show Official](#113-show-official) | Seeing MESH's own colours again, or going back to them |
| [Control Panel View](#114-control-panel-view) | Painting on a picture of your panel |
| [Names and notes](#115-names-and-notes) | What each control does, and notes about a game |
| [The game list](#116-the-game-list) | Default colours, clones, and games still to paint |
| [Import / Export](#117-import--export) | Bringing colours in from LEDBlinky and Brook x RPEG, and names from controls.dat |
| [Game colours beside lighting effects](#118-game-colours-beside-lighting-effects) | Whether a flash shows over a game's colour, and what Black does |

The lights that react as you play, such as to recoil or damage, are set on [Effect
Stacks](#17-effect-stacks).

**How MESH knows which colours to use.** In MAME, the MSOP Plugin names the game. A
[frontend](#frontends) names the game and its emulator. A console game needs a
frontend or RetroArch to tell MESH its platform. If nothing does, MESH looks the game up in MAME's
list, its [output profiles](#output-profile) and its colours. A Windows game that
MESH knows uses the Windows colours, with or without a frontend.

If no game lights in its colours, check that **Enable Game Colours** is on in [Lighting >
Settings](#185-game-colours).

## 11.1 Painting a game

### Finding the game

| Control | What it does | Default |
|---|---|---|
| **Platform** | What the game runs on, such as Arcade (MAME) or a console. It has every one MESH knows. One marked no colours yet has none until you save a game in it | Arcade (MAME) |
| **+ Add** | Adds a platform by the name your frontend gives it, or opens the one MESH already has for it | |
| **Search** | Finds a game by its name or its ROM name. You can also type a label, such as seen. An arcade name such as naomi or teknoparrot gives you a button to where those games are. The Default row always stays in the list | |
| **Show** | Lists the games with one [label](#the-labels), or All Games | All Games |
| **Game Names** | Lists games by name. Off, by ROM name. Output Profiles shares this | On |
| **+ Add Game** | Adds a game that isn't in the list, or opens one that is. Type its ROM name for MAME, the name its program reports for a Windows game, or its title for a console | |
| **Refresh List** | Reads the list again, for a game you have played or added to LaunchBox since you opened the page. The game you have open stays as it is, and the line at the bottom says how many are new | |
| **Hide Game List** | Gives the whole page to the game. **Show Game List** brings it back. Drag the list's edge to change its width | Shown |
| **Pop Out** | Opens the page in a window of its own. **Dock Back** returns it | |

**More detail**

- **Platform names** are LaunchBox's, with the manufacturer first, such as Nintendo Entertainment
  System. If MESH keeps two as one, both are named, such as Nintendo Game Boy / Game Boy Color.
- **Boards that MAME runs** are there too, such as Sega Naomi (MAME) and Capcom CPS-2 (MAME). Each
  opens Arcade (MAME) with only that board's games, so what you change there is changed in Arcade
  (MAME).
- **Boards that TeknoParrot runs,** such as Sega Lindbergh (TeknoParrot), open TeknoParrot's whole
  list. MESH's data doesn't say which board each game is for.
- **LaserDisc** is for the games that Daphne, Hypseus and Singe run. **Arcade (Modern)** is for
  modern arcade games that run on a PC by themselves.
- **How a game is named.** An arcade game has its title from MAME, TeknoParrot, DemulShooter or
  U-Shoot. A PlayStation, PlayStation 2, GameCube or Wii disc has its title if MESH knows its
  serial. Any other game has the name your frontend sends. A clone is listed under its parent. If
  two games read the same, each has its ROM name or serial after it. A PCSX2x6 game then has Arcade.
- **When you type a game's name,** capitals don't matter, and an underscore counts as a space. The
  search takes colour in UK or US spelling.
- **Point at a game in the list** for its other name.

### Giving it colours

The table has a row for each control, with its **Name**, **Colour**, a preview, and a **Hex** box.
Hex takes a colour's number, such as `#FF8000`, or its name on the web, such as Gold. Colour lists
Black first, then the others by name. A colour with no name shows as **(custom)**, which also opens
a colour picker. `#000000` is Black. The bin at the end of a row takes that control out.

| Button | What it does |
|---|---|
| **Add a control** | Adds a row. Type to search, and pick one |
| **Start From Default Palette** | Replaces the rows with the platform's Default row, or the standard palette if it has none saved |
| **Copy From Another Game** | Replaces the rows with those of any game with colours, and its names. Pick it and press **Copy Colours** |
| **Copy Player 1 to Player 2** | Gives the other players Player 1's names and colours, button for button |
| **Remove Game** | Deletes your colours and names for a game, after asking |
| **Save Game** | Saves what you changed. Nothing above is kept until you press it, except Remove Game |

If you have changes you haven't saved, MESH asks before you go to another game or platform, replace
the rows, turn Game Colours off or import from [Import / Export](#117-import--export). You can pick
**Save Changes**, **Discard Changes** or **Cancel**.

**More detail**

- **Show Controls Without a Light.** Add a control lists only those with a light on your cabinet, as
  a colour for anything else shows nowhere. Turn this on to list them all, such as to paint a game
  for other people. Off by default. If you have no lights set up yet, all are listed. A row with no
  light here is greyed, and is still saved. MESH remembers the switch.
- **To give a control a light,** press **LED Controllers ▸** under the box.
- **Copy From Another Game** lists this platform's games first, each with its platform. Type part of
  a name to shorten the list. It leaves out Default rows, games with their colours off, and clones
  that use their parent's.
- **Copy Player 1 to Player 2** names the players it copies to, such as Players 2 to 4. It adds what
  they lack, and keeps a control that only they have. If they have names or colours of their own, it
  asks first. **Copy Names Only** then leaves their colours alone. A control that belongs to no
  player isn't copied. The line at the bottom counts the copied controls with no light here.
- **Discard Changes** puts the saved rows back at once.
- **Import Shared Data and the Setup Wizard's imports** keep your unsaved changes. If saving them
  would replace something imported, the line under the game's name says what.
- **Remove Game** is for a game or Default row that MESH ships no colours or names for, or a game
  with its Game Colours off. For any other, press [Use Official](#113-show-official).
- **If you take every colour out of a game** and save it, its [Game Colours](#112-game-colours) go off.
- **If MESH can't write to one of your files,** such as one that is read-only or that another program
  is using, Save Game and Remove Game tell you why and what to do. Once you have put it right, press
  the same button again. Save Game saves nothing if it can't save the names. If it can't save the
  colours, they stay on the page as unsaved.

## 11.2 Game Colours

The green **Game Colours** switch under a game's name turns that game's colours off and on. On by
default. It saves as you click it.

**Off,** the game's controls are dark while it runs, and your effects still play as [Lights on
Unused Controls](#lights-on-unused-controls) says. The game is marked DARK, and
no longer counts as one with no colours. Your own colours are kept for when you turn it on again.
Your lights show the game dark while you have it open here too.

**More detail**

- **What still lights.** A Lighting Group set to One Colour, An Animation or a fallback colour still
  fills its lights. A gun's own light plays its effects with no game colour between them.
- **What you can't do while it is off.** The table and its buttons are greyed, and Show Official
  isn't there. You can still remove the game.
- **A clone** of a game with its colours off is dark too. Its switch is greyed and names the parent.
  Paint the clone to give it colours of its own. If you turn on a clone that has none, a line says
  which game's colours it uses.
- **For a new game that needs no lights,** press + Add Game and turn its Game Colours off.
- **MESH may suggest it.** For a MAME game with no colours, a line under its name tells you if none
  of its controls has a light on your panel, or only Coin and Start. For a lightgun game, it leaves
  out the joystick and buttons while No Joystick or Button Colours in Lightgun Games is on. There is
  no such line if a default palette lights the game. MESH never turns a game off by itself.
- **A Default row** has no switch, as it is for many games at once.
- Your colours are in the `off` folder of the folder that **Open Folder** opens.

## 11.3 Show Official

These show if you have changed a game that MESH ships colours or names for.

- **Show Official,** at the right under the game's buttons, shows MESH's own colours and names in
  the table and on your lights, to read only. A dot marks each control where yours is different.
  Point at it for yours. Turn it off to go back to yours, with any changes you hadn't saved.
- **Use Official** puts MESH's own back in use. It asks first and keeps a copy of yours.
- **Restore My Copy** brings yours back, and the copy is then gone. It shows beside Save Game while
  MESH has a copy and you haven't changed the game since. If you have unsaved changes, it asks
  first, as you would lose them.

![Show Official on for an edited game, with a dot by each difference.](manual/images/game-colours-show-official.png)

**More detail**

- A control that only yours has is named on a line under the title.
- Colours you saved stay on the buttons you saved them for. If MESH has since moved a game's
  buttons, press Use Official to get the new ones.
- Show Official is off each time you open a game.
- MESH keeps one copy of each game, in the `kept` folder of the folder that **Open Folder** opens.
  If you press Use Official again, it replaces the copy, and says so when it asks.

## 11.4 Control Panel View

**Control Panel View** shows the game's colours on a picture of your [control
panel](#control-panel), in place of the table. Off by default. The first time you
open the page with a panel set up, MESH asks whether to turn it on. Without one, the switch is
greyed.

![Control Panel View with Street Fighter II's colours.](manual/images/game-colours-panel-view.png)

- **To paint a control,** click it. Give it a name and a colour, by name, from the square, or as a
  hex number, with or without the `#`. **Remove** takes it out of the game's colours, and **Revert**
  goes back to the colour it had. Press **Save Game** to keep it.
- **To see the picture closer,** use the mouse wheel, or **Zoom In** and **Zoom Out**. Drag the
  empty part to move it. **Zoom to Fit** puts it back.
- **Clear Player** takes out all of one player's colours, after asking. It shows for a player who
  has some. Press Save Game to keep that.

**More detail**

- The picture has every control where your layout does, over your panel's image if you added one.
  Each shows its colour even if you haven't given it a light yet.
- **▸ Other Controls This Game Colours** opens the ones that aren't on your panel, and the Admin
  Controls.
- If you remapped a control in MAME or RetroArch, the picture shows it on the button you press.
  Clicking it changes the control the game names.
- The picture fits the window until you zoom. Fitted, it is never larger than 150%.

## 11.5 Names and notes

**Name** is what a control does in the game, such as Jump. MESH ships names for about 1,350 MAME
games and their clones. Most come from controls.dat, a project that records the labels on arcade
games' own panels ([controls.arcadecontrols.com](https://controls.arcadecontrols.com/)). To change
one, type your own and press Save Game. The [Panel View](#panel-view) shows the
names over your game, whether or not your controls have lights.

- **A greyed name** comes from the game's parent or its platform's Default row. Point at it to see
  which. Saving the game makes it yours.
- **To take a name away,** empty its box and save. If you remove the row, MESH keeps the name you
  gave it for when you add the control again.
- **If you saved a game with names MESH has since corrected,** and didn't change those names, MESH
  shows the right ones. Darius Gaiden and Dragon Blaze keep yours until you press Use Official.
- **▸ Control Notes** under the game's name has what the project's volunteers wrote about the game.
  A clone shows its parent's if it has none, and says so.

**The buttons under the game's name**

- **Combos (n) ▾** lists the game's combos, or its parent's if it has none. Pick one to open it in
  the [Combo Editor](#127-the-combo-editor), or press **+ New Combo**, which stands there
  alone if there are none. It is greyed while [Enable Combos](#combos) is off.
- **Output Profiles ▸** opens the game's output profile. If it has both a MAME and an MSOP one, you
  get MSOP's if the plugin is installed in one of your MAMEs. It is greyed if there is none to open,
  and says why. If more than one folder has a profile for the game, it names them and says how to
  choose.

**More detail**

- **Your names replace MESH's for the whole game.** The ones you didn't change are saved with yours.
- **A console's own buttons.** For a PlayStation, Xbox, Switch, Wii, Wii U, Super Nintendo, DS or
  3DS game, the machine's own button follows the control's name. A Super Nintendo's B shows after a
  dot, as in A · B with Xbox labels. Other platforms follow your [Control
  Labels](#control-labels).
- **A name for a control with no row** is kept, and shows once you add the control. Street Fighter
  II has Jump and Crouch for its stick, for example.
- **When a name goes with its row.** It does if it came from the platform's Default row, or if the
  game is marked NO COLOURS.
- **Start From Default Palette** keeps the game's names.
- **To write your own note,** put a `details_<platform>.json` in your User controls folder. An empty
  note there hides the one MESH ships.

## 11.6 The game list

### The labels

| Label | What it means |
|---|---|
| **OFFICIAL** | It has the colours MESH ships |
| **EDITED** | You have changed the ones MESH ships |
| **CUSTOM** | You painted it, and MESH ships none |
| **DARK** | Its Game Colours are off |
| **INHERITED** | It has its parent's colours |
| **NO COLOURS** | MESH has names or a note for it, and no colours |
| **SEEN** | You have played it, and it has no colours |
| **LIBRARY** | It is in your LaunchBox library, and has no colours |
| **`OWN HW`** | You listed it, or its whole platform, as controlling its own devices ([Device Behaviour](#device-behaviour)) |

**More detail**

- **SEEN** needs **Record Games Missing Colours** on, on Lighting > Settings. On by default. A
  pinball table is never marked.
- **NO COLOURS.** Opening one gives you a row for each control that has a name, with its colour
  blank. If you save only names, it stays marked. If you give it colours, it is CUSTOM.
- **LIBRARY** shows once MESH has found LaunchBox. A game hidden in LaunchBox is left out. Its
  arcade games are under Arcade (MAME). Once you play one, it is SEEN. MESH reads the library a few
  seconds after it starts, and again on Refresh List. The line at the bottom says so while it does.
- **A platform MESH doesn't know** is in the picker by LaunchBox's name. Pick it, and the line at
  the bottom says where to file it, on Settings > MESH > [Frontend](#frontend-1).

### Default colours

The first row in every list is **Default (Games Missing Colours)**. It is for games on that platform
with no colours of their own.

| Platform | Its Default row |
|---|---|
| Home consoles and handhelds | MESH ships one for each, in the console's own colours where it has them and white where it doesn't |
| Windows | The Xbox colours, for each player. TeknoParrot and Arcade (Modern) use it too |
| DemulShooter, U-Shoot | Coin, Start and each player's lightgun |
| MAME | MESH ships none, so [Games Missing Colours](#games-missing-colours) decides |
| Computers, LaserDisc, pinball | MESH ships none |

If MESH ships none, the row still opens with colours in it, as a start. They do nothing until you
save.

**Global Default,** the first platform in the picker, is one Default row for every platform that has
none. It does nothing until you save it.

If a game has no colours of its own or its parent's, MESH looks for them in this order.

1. The platform's Default row. For TeknoParrot, DemulShooter, U-Shoot and Arcade (Modern), the
   Windows one is next.
2. Your Global Default.
3. The Games Missing Colours setting.

To skip a Default row, remove all its colours and save it.

### Parents and clones

MAME has many versions of some games, called clones, of one parent. A clone with no colours of its
own uses its parent's, if it has any of the controls they colour. So when you paint the parent, you
paint every clone that has none of its own. If a clone lacks some or all of its parent's buttons,
those stay unused.

- **To paint a clone by itself,** press **+ Add Game** and type its ROM name. It opens with its
  parent's colours, and a note says which game they are from. Save it to give it its own.
- **Some clones have colours of their own** in MESH's data and are in the list, such as pacman.
- **To change which game is a clone's parent,** put a `parents_mame.json` in your User controls
  folder. It overrides MAME's own list, game by game.

## 11.7 Import / Export

**Import / Export** opens a window with a tool for each program.

| Tool | What it does |
|---|---|
| **Import controls.dat** | Names and notes from a newer controls.dat, or your own copy |
| **Import MAME Machine List** | The controls and clones that your own MAME knows, if it is newer than MESH's list |
| **Export LEDBlinky Controls** | MESH's colours and names with your changes, for [LEDBlinky](#ledblinky-2) to use |
| **Import LEDBlinky Controls** | Colours and names from LEDBlinky, for every emulator it has |
| **Import LEDBlinky Colors.ini** | Colours for the platform you have open |
| **Import Brook x RPEG** | Colours from the profiles its software saves |

![The Import / Export window.](manual/images/game-colours-import-export.png)

Each shows what it found before it changes anything, and you can cancel. What you import becomes
your own colours, in place of any you had for that game. The LEDBlinky and Brook x RPEG imports say
how many games that is and ask first, and **No** imports nothing. A game that already has the same
colours is left alone, so MESH's updates still reach it.

If an import replaces colours, names or notes of your own, MESH keeps your file as it was beside it,
with `.old` after its name. A later copy is numbered, such as `colours_mame.json-2.old`, so it never
replaces an earlier one.

### LEDBlinky

**Import LEDBlinky Controls** reads the game colours in a LEDBlinkyControls.xml, with LEDBlinky's
word for each control as its name. The window lists each of LEDBlinky's emulators, with the platform
it goes to. MESH picks it if it can, and you can change it, or pick Other and name a new one. Untick
what you don't want.

**Import LEDBlinky Colors.ini** reads a Colors.ini into the platform you have open, with LEDBlinky's
own forms such as `START1` and `255,0,0`.

**Export LEDBlinky Controls** writes the colours back out as one LEDBlinkyControls.xml. **Export New
File** makes a new one. **Merge Into Existing** updates the one you have, after saving a dated
backup beside it. It leaves LEDBlinky's input codes and everything MESH doesn't use as they are.
Each platform has a tick, and a LEDBlinky Emulator Name that has to match the one in LEDBlinky. Both
windows have **Select All** and **Deselect All**.

**More detail**

- **The file has to have LEDBlinky's own name,** or start with it, for both imports and the merge.
- **Several emulators can go to one platform,** as Naomi, Atomiswave and Model 2 do to Arcade
  (MAME). If two have the same game, MESH takes the one from the emulator named most like the
  platform, and lists it under In More Than One Section.
- **Which platform MESH picks.** NESiCAxLive and Taito Type X go to TeknoParrot, and Hikaru to
  Arcade (MAME). One it doesn't know is offered your frontend's name for it in lower case.
- **Defaults.** A `DEFAULT` group, or `[DEFAULT]` in Colors.ini, becomes the platform's Default row,
  and goes back out as one. Global Default takes only that.
- **A control the file has no name for** keeps the name it has. A clone with no names of its own
  takes only the file's.
- **A game with names and no colours** comes in as NO COLOURS, and has the default colours until you
  paint it. It goes out with its names, as does a control with a name and no colour. The import says
  how many there are, and how many it left out for having no name.
- **A merge** updates a game where your file has it, even under another emulator that goes to the
  same platform, and adds the ones it doesn't have. It changes a control's name only if MESH has
  one.
- **A game with its Game Colours off** goes out with its names only, as LEDBlinky has no such
  switch.
- **Crazy Taxi and Crazy_Taxi** count as one game in an import too.
- **Accented letters.** MESH reads and writes a LEDBlinkyControls.xml in the encoding it names, or
  the one its byte order mark gives. If it names UTF-8 or none but was saved in Windows' own Western
  encoding, MESH uses that. A letter the encoding doesn't have is written as an XML reference. If
  MESH can't write the encoding, a merge changes nothing. A Colors.ini is always read as UTF-8.

### Brook x RPEG

This reads the colour profiles for each game that the RPEG software saves. It swaps buttons, players
and controller modes as that software does.

- **Where the games go.** Folders named Sega Naomi and Sammy Atomiswave go to Arcade (MAME), and one
  named TeknoParrot goes to TeknoParrot. Everything else goes to the platform you have open.
- **A game with several button layouts** comes in with the one that has the most buttons.
- **It may ask two things.** One is whether to bring in the board's Extra 1, Extra 2 and Extra 3
  (Guide). The other is whether a joystick with no colour should be white, as Coin and Start are.
  Close either question to cancel the import.

### controls.dat and MAME's list

**Import controls.dat** takes either form the project publishes, `controls.xml` or `controls.ini`.
Tick the names and notes you want. A control or a game the file doesn't mention stays as it is, and
a clone keeps its parent's names for those. MESH corrects some names and notes that controls.dat
has wrong. MESH already has the current release, so importing that changes nothing.

**Import MAME Machine List** asks your MAME what each machine has, or reads a `-listxml` file you
saved. It brings in no colours. Tick the parts you want, which are machine controls, clone families,
BIOS sets and source files. A machine it doesn't mention keeps what it has, and one it does takes
its new list whole.

MESH puts seven things right as it reads the list. If you imported a list before v1.0.1, import it
again to get them all.

- **A gun that MAME describes as a stick.** The guns in Alien3 come in as guns.
- **The twist of a rotary joystick.** In Ikari Warriors it comes in as a Rotary Joystick.
- **Buttons with other numbers.** MAME's list gives how many buttons a game has, and not which
  ones. Out Run's gear is button 3, so it comes in as 3.
- **Buttons a game doesn't use.** MAME gives Final Fight three buttons, and the game uses two, so
  two come in.
- **Buttons that MAME's own keys put elsewhere.** MAME gives Asteroids five buttons. Its keys put
  turning on the stick and Fire on button 1, so the stick and buttons 1 to 3 come in.
- **Buttons that MAME counts on a pedal.** MAME lists the four buttons of Golfing Greats (Japan) on
  its pedal, and they come in as buttons 1 to 4.
- **Pedals.** MAME's list gives a player a pedal, and not how many. Out Run comes in with two, which
  are Accelerate and Brake. MESH lights [the button that works each
  one](#pedals).

## 11.8 Game colours beside lighting effects

Two settings in Game Colours on [Lighting > Settings](#185-game-colours) say how a
game's colours and your effects share a light.

**Game Colour Position**

| Choice | What you see |
|---|---|
| **Under Effect Stacks** | The game's colour, with effects such as recoil and damage over it |
| **Over Effect Stacks**, the default | The game's colour alone. No effect shows on it, not even a Start button's own lamp |
| **Set By Each Effect** | Each effect's own **Game Colour** event says where the colour goes. Without one, the colour rests under the effect |

**Flashes Fade to What Is Beneath** says how a flash ends. On by default.

| | What a flash does |
|---|---|
| **On** | Fades to what was there before it, so the game's colour shows between shots |
| **Off** | Fades to dark, and the light then eases back to its colour. A burst looks like one animation |

**Black** is a colour. It goes where Game Colour Position puts any other. With Over Effect Stacks, a
Black control stays dark and no effect shows on it. A control with no colour is different. Its
effects still play, unless [Lights on Unused
Controls](#lights-on-unused-controls) turns them off.

**More detail**

- **A pressed button's look and a combo's animation** show over the colour in every position.
- **A gun's own light** plays its events over any colour, Black too, unless you made an effect with
  Game Colour above them.
- **In the effect editor,** the first two choices hold the Game Colour event in its place, and a
  line says so. The effect keeps its own place for it.
- **With Over Effect Stacks,** Flashes Fade to What Is Beneath matters only for gun lights, and for
  lights with no game colour.
- **While a row is Black,** a line under the table says what Black does now, with **Game Colour
  Position ▸** to change it. Point at Black in the Colour list for the same words. A Lighting
  Group's colour has the same line. A gun's row has none.

---

# 12. Combo Trial

**Mode: Basic and Advanced.**

Combo Trial lets you practise combos on your own panel. It draws each step on a timeline, marks your
presses as you make them, and plays the combo's animation on your lights when you get it right. MESH
watches for the same combos while you play.

![Combo Trial with Street Fighter II and the Hadouken picked.](manual/images/combo-trial.png)

1. Pick the **Game**, the **Combo** and the **Player** trying it. Type part of a name in a box to
   shorten its list. The games are those that have a combo. For another, press **+ New** and add it
   in the Games box. **No Game**, at the end of the list, has any combo that isn't tied to a game.
2. Perform the combo. The line under the timeline says what comes next.
3. If a step goes wrong, its marker says why, so you can try again.

| Part | What it is for |
|---|---|
| [Timeline](#122-the-timeline) | The combo's steps, and how close you were on each |
| [Panel picture](#123-the-panel-picture) | The controls to press, and the ones you are holding |
| [Results](#124-results) | Your attempts, successes and best time |
| [Combos in This Game](#125-combos-in-this-game) | Which combos MESH watches for in the game you picked |
| [The Combo Editor](#127-the-combo-editor) | Making and changing combos |

## 12.1 Picking a combo

Each combo is listed with its author, and as one of these.

| Kind | What it is |
|---|---|
| **Official** | One MESH ships |
| **Modified** | One MESH ships that you have changed |
| **Custom** | One of your own |

- **Test**, the bulb beside the combo, plays its animation once on your lights and on the panel
  picture, as it would for the player you picked.
- **Edit**, the pencil, and **+ New** open the [Combo Editor](#127-the-combo-editor). So does
  **Duplicate**, on a copy of the combo.
- **Import Combo** adds a combo file that another MESH user shared.
- **Facing Left**, beside the player, judges the combo as if you stand on the right of the screen,
  so Left and Right swap. It shows if a combo uses Left or Right and works from either side.

**If a player has no Input Map,** the list says so, and MESH can't hear their panel. **Map Inputs to
Controls ▸** opens the window that puts it right.

**If the whole page is greyed,** Enable Combos is off on [Lighting >
Settings](#18-lighting-settings). **Combos Settings ▸** takes you to it, and each greyed button says
why. Your combos and records are kept.

**If only the Timeline is greyed,** the line at the top of the page says why, such as a game running
or a player with no Input Map.

### The combos MESH ships

There are eight to start from. Each is for a list of MAME games.

| Combo | Character | Games | It ends with |
|---|---|---|---|
| **Hadouken**, **Shoryuken** | Ryu and Ken | Street Fighter II, Alpha and III, X-Men vs. Street Fighter, Marvel Super Heroes vs. Street Fighter, Marvel vs. Capcom, Capcom vs. SNK | Light Punch |
| **Tatsumaki Senpukyaku** | Ryu and Ken | The same games | Light Kick |
| **Sonic Boom** | Guile | Street Fighter II, Capcom vs. SNK | Light Punch |
| **Spinning Bird Kick** | Chun-Li | Street Fighter II, Street Fighter III 3rd Strike, Capcom vs. SNK | Light Kick |
| **Berserker Barrage** | Wolverine | Marvel Super Heroes, X-Men vs. Street Fighter, Marvel Super Heroes vs. Street Fighter, Marvel vs. Capcom | Medium Punch |
| **Web Ball** | Spider-Man | Marvel Super Heroes, Marvel Super Heroes vs. Street Fighter, Marvel vs. Capcom | Heavy Punch |
| **Deathfist** | Paul Phoenix | Tekken 2 and 3 | Right Punch |

Sonic Boom and Spinning Bird Kick are charge moves, so you hold the first direction for a second.
Then you press the punch or kick together with the next direction, which can be straight or a
diagonal beside it. No two of these combos have the same steps in one game.

## 12.2 The Timeline

The timeline shows each step as a marker along a ruler in milliseconds.

| On the timeline | What it means |
|---|---|
| The name over a marker | Where the stick goes, with an octagon that has a dot where the lever is, and each button by your Control Labels, with the game's own name after it, such as Button 1 (Light Punch) |
| A numbered disc | A button, in the colour the game lights it, or grey if the game gives it none |
| The band | The time you have for a step after the one before it. Once you make a step, the next band starts from there |
| The bar after a marker | How long to hold, on a Hold. The marker says Holding until you have |
| The moving line | Now |
| A tick | You made the step in time |
| **Early** or **Late** | You missed the band, and by how many milliseconds |
| **Missed** | The band ran out before you made the step. A press well after it shows this too |
| **Wrong Control** | You pressed another button |
| **Short** | You released a hold too soon |

Under the ruler, each step after the first shows how long after the last one you pressed it, such as
180 ms. A hold shows when it was pressed. A step you haven't reached shows the time it allows, in
italics, such as ≤ 250 ms, or 120 to 250 ms if it has a Not Before.

The line under the timeline gives your time if you got it right, or how the try broke.

**Light the Next Step** shows you what to press. On your lights and on the picture, it lights the
next step's controls white and dims the rest of the player's panel to a third. It is on each time
MESH starts.

**More detail**

- MESH judges your presses alone. It can't tell whether a game would have taken the move.
- Extra stick movements don't break a try. A wrong game button does.
- Light the Next Step pauses while the combo's animation plays.
- If the player's panel lacks a button the combo needs, the page says which, and you can't try the
  combo with that player.

## 12.3 The panel picture

The picture beside the timeline shows the player's panel in the game's colours. A ring marks each
control you hold, and the combo's animation plays there too. While the page is open, your lights
show the colours, the next step and the animation. While a game runs, only the picture does.

- **Player Controls** draws the stick and main buttons alone, larger, with any second light they
  have. This is the default.
- **Whole Panel** draws the player's whole panel, with Coin and Start.
- **Pop Out**, at the picture's top right, opens it in a window of its own, which stays live while
  you are on another tab. **Dock Back**, or closing the window, puts it back.
- **The handle** between the timeline and the picture sets its width, which Revert Defaults keeps.

MESH remembers which view you picked, the width, and where you left the window.

**When MESH hears your panel**

- Combo Trial listens while MESH is in front and no game is running. During a game, MESH watches the
  game's own combos instead.
- With the picture popped out and MESH on another tab, a try counts from that window. It also counts
  from a gamepad, or an encoder that isn't in keyboard mode. A key typed in MESH's main window
  doesn't count.
- Nothing counts while any other MESH window is in front, such as the Combo Editor.
- A button that sends a mouse click isn't heard here. It is in a game, with [Read Button Presses
  Outside MESH](#button-presses) on.
- MESH reads your presses through the game's MAME or RetroArch remap, so a button you moved in MAME
  counts where you moved it to.
- With Read Button Presses Outside MESH on, it waits while a lightgun's trigger is read from its
  mouse button or key for a Dolphin game.

## 12.4 Results

Results counts your attempts, successes, best time and success rate at the combo, such as 7 of 10,
70%.

- **All Sessions** is kept when MESH closes. **This Session** counts from when MESH started.
- Your last five tries are listed under them. The list starts again when you pick another combo,
  game or player, change Facing Left, save or import a combo, or come back to the page. It does too
  as a game starts or ends.
- **Reset Records** asks first, then clears All Sessions, This Session and the list of tries.

A combo has one set of records, for every player and every game.

## 12.5 Combos in This Game

This lists each combo for the game you picked, with its description and a switch. On by default.
Turn one off to stop it in that game alone. If several characters share a move, turn off the ones
for characters you never play. With No Game picked there are no switches, as MESH doesn't watch for
those combos in any game.

If your panel sends keys or mouse buttons, **Read Button Presses Outside MESH** shows here too. It
is the same setting as in Settings > MESH > [Button Presses](#button-presses).
MESH needs it on to hear that panel in a game.

A clone with no combos of its own plays its parent's. It isn't in the Game list, so use its parent's
switches.

## 12.6 Combos in a game

While you play, MESH watches each player for the game's combos. When one is performed, its animation
plays on that player's panel or on the whole cabinet, as the combo says. That includes network
lights and Adalight strips.

These are on [Lighting > Settings](#combos), under During Play.

| Setting | What it does | Default |
|---|---|---|
| **Enable Combos** | Turns combos on, here and in games | On |
| **Combo Animations in Games** | Plays them in games. Off, Combo Trial still works | On |
| **Combo Animations On Top** | Shows the animation over the look of a pressed button | Off |

**More detail**

- MESH hears each player through their Input Map and the game's remap, so a combo from someone
  else's cabinet works on yours. In a game, a player with no Input Map is heard on their keyboard
  keys alone.
- If you finish a longer combo over a shorter one, its animation takes over.
- No combo plays while one animation is on every light, such as a game's launch or pause, or while
  LEDBlinky lights the game. While DOFLinx lights a game, combos play only on the lights DOFLinx
  doesn't have.
- MESH watches up to 64 combos in a game.
- [Input Monitor](#225-input-monitor)'s Press Reactions lines say how many combos
  a game has and for which players. They also name each combo performed, and the first five that
  broke.

## 12.7 The Combo Editor

The Combo Editor makes a combo or changes one. Open it with **Edit**, **+ New** or **Duplicate** on
Combo Trial. On Game Controls & Colours, **Combos (n) ▾** under a game's name lists its combos,
with **+ New Combo** to start one for that game.

![The Combo Editor open on the Hadouken.](manual/images/combo-editor.png)

The quickest way to make one is to perform it.

1. Press **+ New** and name the combo.
2. Pick the player, press **Record** and perform the combo, facing right. It stops a second after
   you release the last control, or when you press **Stop Recording**. Use that button if a control
   stays on, such as a latching switch. Record replaces any steps the combo has, and **Undo** brings
   them back.
3. Check the **Games** box. The game you picked is there, and you can add others. A combo with no
   game is listed under No Game, and plays in no game until you add one.
4. Pick the animation it plays in the **Show** box.
5. Press **Test** and try it, then press **Save Combo**.

| Box | What it holds |
|---|---|
| **Combo** | The name, author and description. It also shows the version, and Custom, Modified or Official |
| **Timeline** | The steps, drawn as you change them, with **Record** and **Test** |
| **Step** | The step you picked |
| **Games** | The games the combo is for |
| **Show** | The animation it plays, and where |

A number counts once you leave its box or press Enter, and one the box can't take goes back to what
it was. A step's timing that doesn't work, such as a Hold For that is too short, stays as you typed
it. If something stops the combo from being saved, a line under the boxes says what. Most greyed
buttons say why when you point at them.

### The Step box

| Setting | What it does | Range |
|---|---|---|
| **Kind** | Press, Press Together or Hold. For a diagonal, use Press and tick two directions | |
| The controls | A tick for each. The four directions, then the buttons as 1 2 3 7 over 4 5 6 8 | 1 to 4 a step |
| **Within (ms)** | How long you have after the step before. Greyed on the first step | 50 to 10,000 |
| **Not Before (ms)** | The soonest the step counts, for a link. Greyed on the first step | 0 to below Within |
| **Hold For (ms)** | How long to hold, on a Hold | 100 to 10,000 |
| **Diagonals Count** | Lets a diagonal beside the direction count, on a step with one direction | On for a hold, off for a press |

- **+ Add Step** adds one after the step you picked. **Move Earlier** and **Move Later** change the
  order, and the red bin removes the step. A combo can have up to 32 steps.
- **Control Labels**, at the box's top right, names the buttons here too. The game's own names and
  colours are those of the first game in the Games box.
- **On the timeline,** click a marker to pick its step. Drag the marker to set Within, or the left
  edge of its band to set Not Before. It moves by 10 ms, or by 1 ms while you hold Shift. The left
  and right arrow keys move the marker too.

### The Games and Show boxes

**Games.** Pick the platform, search for the game and press **+ Add Game**. The red bin takes a game
off. A MAME parent brings the clones that have no combos of their own. A combo can have up to 64
games.

| Setting in Show | What it does | Default |
|---|---|---|
| **Animation** | What plays. The ones made for combos are first. **Edit** and **+ New** open the Lighting Animation Editor, and Edit is greyed for a built-in one | Ripple |
| **Colour** | The colour of a built-in animation, by name or from the picker | White |
| **Lights** | Player's Panel or Whole Cabinet | Player's Panel |
| **Times** | How many times it plays, from 1 to 5 | 1 |
| **Match Either Side** | Lets the combo count facing left too | On |
| **Chord Tolerance (ms)** | How close together the presses of a Press Together must be, from 30 to 500 | 50 |

**Test**, the bulb here, plays the animation once on your lights. It plays on Combo Trial's picture
too, if that page is open with the same player picked, or any player for Whole Cabinet. While a game
runs, only the picture plays it. The whole run lasts 10 seconds at most.

### Record and Test

**Record** turns what the player does into steps.

- Presses made together become one Press Together, with four controls at most.
- A control held on its own for over half a second becomes a Hold, of 10 seconds at most.
- Each Within is the gap you left, with half as much again, or at least 100 ms more.

**Test**, beside it, judges the combo as you perform it, in the same way as Combo Trial. Perform it
facing right, as it is written. Your times show under the ruler, and the animation plays if you get
it right. The editor reads your panel's buttons as they are, without the game's remap.

A player with no Input Map isn't heard, and the line under the timeline says so. With Enable Combos
off, Record and Test are greyed and the bulb plays on the picture alone. You can still save.

### Saving and sharing

| Button | What it does |
|---|---|
| **Undo**, **Redo** | Step through your changes. Ctrl+Z and Ctrl+Y do the same, unless you are typing in a box. A drag counts as one change |
| **Save Combo** | Saves the combo as your own and closes the editor. A shipped combo is saved as your copy, and is then Modified |
| **Delete Combo** | Deletes a combo of your own, after asking |
| **Cancel** | Closes the editor. If you have unsaved changes, it asks first, with **Save Changes**, **Discard Changes** and **Cancel**. So does the window's close button |
| **Export Combo** | Saves the combo's file, as you last saved it, to share |
| **Submit for Inclusion** | Saves the same file and opens the form in your browser that offers it for MESH's official data ([Sharing what you make](#293-sharing-what-you-make)). The line beside it opens the MESH Contributor and Data Terms, which you offer it under |

**More detail**

- **Import Combo** asks before it replaces a combo or animation that differs from the one you have.
  If that one is your own, MESH keeps it beside the new one, with `.old` after its name. A later
  import numbers its copy, such as `fireball.json-2.old`, so it never replaces an earlier one.
- **If an imported animation has a name already in use,** by another one of yours or one of MESH's,
  it comes in under the next free name, such as Fireball 2. MESH says so.
- **Delete Combo** also keeps the file, with `.old` after its name.
- **An animation another MESH would refuse** is left out of an exported file, and the message says
  why.
- **A combo with an animation you don't have** plays Ripple in its place.
- **If your combo's file can't be read,** Save Combo and Import Combo first keep it with `.old`
  after its name, and say so. A later copy is numbered, so neither replaces an earlier one.

### Going back to the official combo

A Modified combo is your copy of one MESH ships. Show Official and Use Official show for it, and
Restore My Copy once you have used Use Official.

- **Show Official** shows the shipped combo in the editor, read only, so you can compare them. An
  amber dot marks each part that differs. The line under the heading counts them, and names a step
  only yours has.
- **To see your own value,** point at the dot beside a field. For a step, click it on the timeline,
  then point at the dot beside its number in the Step box. You can test the shipped combo, but not
  change it. Turn the switch off to go back to yours, with any changes you hadn't saved.
- **Use Official** is where Delete Combo was. It asks first, then keeps your copy with `.old` after
  its name. The editor then shows the shipped combo, as Official, and your games use it.
- **Restore My Copy**, beside Save Combo, brings your copy back. It asks first if you have unsaved
  changes.

If your kept copy can't be read, it isn't restored, and the line under the heading says why and
where it is. If the shipped combo can't be read, Show Official and Use Official don't show, and the
same line says why.

---

# 13. Encoders

**Mode: Basic and Advanced. You can read a board in both, and change it in Advanced.**

An encoder is the part of a board that turns button presses into keyboard or gamepad input. Control
Panel > Encoders shows how each of your encoder boards is set, read from the board itself. A board's
lights are set up on [LED Controllers](#16-led-controllers).

| Board | What you can change here, in Advanced |
|---|---|
| [Brook x RPEG Arcade](#132-brook-x-rpeg-arcade) | Its controller mode, and each player port's keys, stick settings, LED order and own lighting |
| [GP2040-CE](#133-gp2040-ce) on Host Lighting firmware | Its input mode, keys and own animations, and how MESH takes its lights |
| [Ultimarc I-PAC family](#135-ultimarc-i-pac-family) | The key each pin sends |
| [Ultimarc U-HID](#134-ultimarc-u-hid) | Nothing, as Ultimarc's own program sets its inputs |

![Control Panel > Encoders with a GP2040-CE plugged in.](manual/images/encoders.png)

**To change a board from Basic,** press **Configure Boards**, or **Configure Board** in a board's
own box. It switches MESH to Advanced at once. To go back, use Interface Mode on Settings > MESH >
Application. The Setup Wizard's **Configure Board** has a board's settings in Basic too.

**Changing a board is at your own risk.** A newer firmware may read what MESH writes differently
from the one MESH was made for. If a board misbehaves after a change, use the Restore buttons in its
box or its manufacturer's own tool.

**Your lights while this page is open.** MESH stops lighting each Brook x RPEG, I-PAC Ultimate I/O
and U-HID, so that it can read them. They light again once you leave the page, and close the Setup
Wizard's Configure Board window if it is open. A line at the foot of the window says so while it
lasts. Every other LED controller stays lit.

## 13.1 The encoders

Each board has a box of its own.

| Board | What is at the top of its box |
|---|---|
| One on your LED Controllers list | **LED Controller Settings**, which opens its lights |
| One that is plugged in and not on that list | **+ Add LED Controller**, which adds it with its lights read from the board, as Scan LED Controllers would. It has every encoder setting before you add it too |
| One with no LEDs, such as an I-PAC 2, I-PAC 4, Mini-PAC or J-PAC | The players that take their [Input Mode](#input-mode) from it under Auto |

- **The line at the top of the page** counts the boards on your LED Controllers list, those plugged
  in and not on it, and those with no LEDs.
- **Refresh Encoders** looks for the encoders again. Press it after you plug a board in.
- **The arrow** on a box opens it and reads that board's settings. On a Brook x RPEG, it opens
  Player Ports too.
- **Query Board**, in the box's heading, reads the board again, such as after you change it with
  another tool. It opens a closed box. A U-HID's box has none, as it has nothing to read.

### The players a board serves

The heading of a board on your LED Controllers list says which players its lights are for, once you
have mapped them. Panel Layout lists the same for each player. If something doesn't match, an amber
line inside the box says so, as do Home and Health Checks.

| What doesn't match | How to put it right |
|---|---|
| Its lights are tied to a player your panel doesn't have | Add the player on Panel Layout, or answer the port again in [Map Lights to Controls](#106-map-lights-to-controls) |
| The PC has a GP2040-CE as one player, and its lights are tied to another | Press **Re-map Lights to Player N** to move its lights to that player's controls. It asks first, and changes nothing on the board. The button goes once they match, so map the lights again if you want them back. If its lights belong to more than one player, map them again instead |

### If a board doesn't answer

- **Another program has it.** If the RPEG Controller software or WinIPAC is running, MESH names it
  and asks you to close it.
- **Another XInput device is in the way.** In XInput or Mixed mode, one can keep a Brook x RPEG's
  player ports from starting. MESH then says they do not answer. Unplug it to bring them back.
- **Two encoders upset each other.** A Brook x RPEG and a GP2040-CE on one PC can do this, even
  without MESH running. If their inputs or test lights misbehave only while both are plugged in, use
  one at a time, or put them in different modes.

![Query Device saying a Brook x RPEG's player ports do not answer.](manual/images/rpeg-ports-not-answering.png)

**More detail**

- **A box that is greyed** below its heading is for a board MESH can't find. Query Board and LED
  Controller Settings still work. While a box is working on its board, its settings and Query Board
  are greyed until it ends.
- **During a light test or a walk,** such as Map Lights to Controls, a box you open isn't read.
  Press Query Board once it has ended.
- **Boards with no LEDs** are the I-PAC 2, I-PAC 4, I-PAC 4X, Mini-PAC, Mini-PAC 4X, J-PAC and J-PAC
  V2. Each has a box while it is plugged in. On Windows, one of these in XInput mode has a box too,
  where it shows as an Xbox 360 controller.
- **+ Add LED Controller** also turns Native LED Control on, unless LEDBlinky lights your LED
  controllers. If the board can describe your panel, MESH then offers Auto-Configure Panel & Lights.
- **Which player the PC gave a GP2040-CE** comes from the board. It is the XInput player number, or
  the player the PC sent in SInput. Keyboard and Generic HID give none, so there is nothing to match
  in those modes. MESH reads it as it lights the board and each time it reads the box.
- **If a similar board is plugged in** in place of the one a box is for, the line in its heading
  turns amber and says so. A GP2040-CE's says Not detected instead. A Brook x RPEG has no such
  check.

## 13.2 Brook x RPEG Arcade

These settings are in Advanced. The first are for the whole board.

| Setting | Choices | What it does |
|---|---|---|
| **Controller Mode** | XInput, Keyboard or Mixed | What the ports are to the PC. XInput is a gamepad on every port, with EB1, EB2 and EB3 (Guide) as keys. Keyboard sends keys on every port. Mixed has P1 and P2 on XInput, and P3 and P4 on Keyboard |
| **Idle Time** | Off, 15s, 30s, 45s or 60s | How long before the board plays its idle animation. Off is recommended |
| **Attract Mode** | Off, Breathing, Rainbow or Pastel | The idle animation. Off is recommended |
| **Lighting Handover Mode** | Three answers | How the board makes way for MESH's lighting ([The lighting handover](#the-lighting-handover)) |

Each player port has its own settings under **Player Ports**. A port's heading says which mode it is
in. The two stick settings don't change the lighting.

| Setting | Choices | What it does |
|---|---|---|
| **Display Mode** | Lights Always Off, Press to Turn Light On, Press to Turn Light Off, Lights Always Lit, Rainbow or Pastel | What the port's LEDs do while MESH isn't lighting them. Lights Always Lit is recommended |
| **Brightness (%)** | 0 to 100 | How bright the port's LEDs are |
| **Stick Mode** | D-Pad, L-Stick or R-Stick | What the joystick is to a game |
| **Stick Rule** | 8-Way or 4-Way | How many directions it has |
| **Keyboard Keys** | A key for each of 17 buttons | What each button sends. Pick a key, or press **Map Keyboard Key** and then the key |
| **LED Chain** | A row for each LED | The order the button LEDs are wired in, and the colour of each |

**The LED Chain.** To add an LED, pick its button and press **+ Add LED**. Take one off with the bin
on its row. Drag a row by its handle, or use its arrows, to put the LEDs in the order they are
wired. The colour square is what that LED shows while MESH isn't lighting it, in the Display Modes
that give each LED its own colour.

![A Brook x RPEG port's settings and its LED chain.](manual/images/encoders-rpeg.png)

**What each Display Mode does**

| Display Mode | The port's LEDs |
|---|---|
| **Lights Always Lit** | Stay lit |
| **Press to Turn Light On** | Light while their button is held |
| **Press to Turn Light Off** | Stay lit, and go dark while their button is held |
| **Rainbow**, **Pastel** | Cycle through colours of the board's own |
| **Lights Always Off** | Stay dark |

**More detail**

- **Recommended,** in green beside a choice in Display Mode, Idle Time or Attract Mode, marks the
  one MESH suggests.
- **Display Mode** is called Activity in the board's own software. The two Press modes need nothing
  from the PC.
- **An orange caution sign** beside a Display Mode means it hides MESH's colours unless MESH holds
  the port. Lights Always Lit and Press to Turn Light Off don't have one.
- **When a key is sent.** Extra 1, Extra 2 and Extra 3 (Guide) send their key in every controller
  mode. Every other key is sent only by a port in Keyboard mode, as P3 and P4 are in Mixed. On a
  port in XInput mode, its row has an orange warning sign.
- **A key used twice,** on one port or on two, is outlined in orange.
- **An LED's colour** is set for Keyboard and XInput modes together. It goes to the board with the
  LED Chain.
- **During a light test or a walk,** this box's settings are greyed, as the board goes back to its
  saved settings when it ends.
- **A port that isn't a player's** says so under its heading, if you answered it so in Map Lights to
  Controls. It is an Admin Controls port, left out, or kept for its keys. Its settings here work as
  before.

### Applying and saving

A change goes to the board first, and stays only once you save it.

1. **Apply it.** What you pick under Player Ports is applied at once. The LED Chain, Controller
   Mode, Idle Time and Attract Mode wait for their own Apply button.
2. **Save it.** Press **Save All Changes to Board**, at the foot of the box. Until then, the board
   forgets the change as it restarts or MESH goes back to lighting it.

| Button | What it does |
|---|---|
| **Apply LED Chain** | Sends the chain to the port, after asking with the number of LEDs and the port. Then press Query Device in Edit Lights, so that MESH's lights follow it |
| **Apply Controller Mode** | Restarts the board in the new mode, after asking. The mode is saved, and **No** at Keep the new mode puts the last one back |
| **Apply Behaviour** | Sends Idle Time and Attract Mode, whichever you changed. **Yes** at Keep the new behaviour saves them, and **No** goes back to the saved ones |
| **Save All Changes to Board** | Saves every other change, on every port. It is greyed until you apply one |
| **Undo P1's Unsaved Changes**, at the foot of the port's Keyboard Keys | Puts that port back to its saved settings, after asking. The other ports stay as they are |
| **Restore Last Saved** | Puts the whole board back to its saved settings, after asking |
| **Restore Factory Defaults** | Puts every setting on the board back to factory, its mode, keys and LED wiring included, and saves that, after asking. The lights you have mapped in MESH stay as they are |
| **Restore Snapshot** | Puts back a copy MESH kept of the board's settings ([The snapshot](#the-snapshot)). It is greyed until MESH has one |

**More detail**

- **Brightness** is applied as you press Enter or leave the box.
- **What is read back.** MESH reads each change back from the board. If a command reaches only some
  ports, it says which it missed.
- **Apply Controller Mode** goes back to the board's saved settings first, so a change you haven't
  saved is lost. One you kept with Save Changes Temporarily is put back afterwards. The board drops
  off USB for a moment, for every program.
- **Apply LED Chain** is greyed while the chain has no LEDs.
- **If the save asks first,** MESH can't be sure the board is back on its own settings, and the save
  would keep MESH's colours too. The question advises you to turn the lighting
  [engine](#engines) off, press Restore Last Saved and make your changes again.

### The snapshot

MESH keeps a snapshot of the board's saved settings before the first save each time you run MESH,
and before each Restore Factory Defaults.

**Restore Snapshot** writes the newest one to the board and saves it. It asks first, with the time
it was taken and the serial number of port P1. MESH first keeps a snapshot of the board's saved
settings, so pressing it again puts those back. The controller mode goes back last, so the board may
restart.

**More detail**

- **What it holds.** The controller mode, and each port's settings, keys, LED chain and serial
  number. It is a file in the `encoders` folder of your User folder, and MESH never deletes one.
- **What doesn't keep one.** Apply Controller Mode and Apply Behaviour. A save while MESH is
  lighting the board doesn't either, and the next save does.
- **A snapshot from another board.** If the serial numbers differ, the question says so and its Yes
  turns red. MESH picks one from this board over a newer one from another. It won't restore one to a
  board with other player ports.
- **If it can't restore everything,** it saves nothing and puts the board back to its saved
  settings. A port with no LEDs in the snapshot keeps its own LED chain.
- **If it can't keep one,** such as when a port doesn't answer for every key, it asks before it
  saves or restores factory defaults without it. As MESH closes, it saves without one and says so.

### Unsaved changes

If you leave the page with changes you have applied and not saved, MESH asks what to do with them,
one question at a time. It doesn't ask about an LED Chain you haven't applied, and drops it, so
press **Apply LED Chain** first.

| Answer | What happens to your changes |
|---|---|
| **Save Changes Temporarily** | They last while MESH is open. The board's saved settings stay as they are, and each change is marked Temporary on its row |
| **Save Changes Permanently** | They are saved on the board. Any you kept temporarily before stay temporary |
| **Discard Changes** | They are dropped, and the board goes back to its saved settings |
| **Cancel** | Nothing, and you stay on the page. Closing the question does the same |

**To make a temporary change permanent,** press Save All Changes to Board. **Save Everything** saves
it with the rest. **Save Without the Temporary Changes**, which shows if you have other changes too,
leaves it temporary.

**More detail**

- **Temporary changes** are written again each time MESH reloads the board. Restore Last Saved,
  Restore Factory Defaults and a port's Undo end them, and so does closing MESH.
- **Closing MESH** asks the same without Save Changes Temporarily. **Cancel** keeps MESH open, with
  the changes unsaved. `MESH.exe -shutdown` asks nothing and drops the changes, and
  `Logs\shutdown.log` in your settings folder names what was left unsaved. If your system shuts
  down or you sign out, they are dropped too, and MESH names the board the next time it starts.
- **What else asks.** Starting Identify Lights or Map Lights to Controls, as each reloads the board
  when it ends. Each has all four answers, and Cancel leaves it unstarted. Apply Behaviour, Restore
  Snapshot and Change Permanently ask about that board alone.
- **If a change can't be saved or dropped,** the page or the Setup Wizard's Configure Board stays
  open, and MESH doesn't light the encoders until it is. If it has already closed, the change is
  dropped and MESH says so.
- **If a port doesn't go back** to its saved settings at Discard Changes, MESH names it.

### The lighting handover

A Brook x RPEG has lighting of its own. Its idle animation plays over MESH's lighting, and some
Display Modes hide MESH's colours. So while MESH lights the panel, it sets each port it lights to
show MESH's colours. It saves nothing on the board, and the board's own settings come back when MESH
stops.

**Lighting Handover Mode** changes this.

| Answer | What MESH does |
|---|---|
| **Change While MESH Is Open** | Makes way for its lighting while it runs, and puts the board back after. This is the default |
| **Change Permanently** | Does the same, and saves Idle Time and Attract Mode as Off on the board. Its idle animation then stays off without MESH too |
| **Leave the Board as It Is** | Changes nothing. The board's idle animation and most Display Modes show over MESH's lighting or in place of it, and its own Brightness dims MESH's colours |

The question shows the Idle Time, Attract Mode and Display Modes the board has saved. The line
beside the button names your answer, in green, or in orange for Leave the Board as It Is.

![The three answers to Lighting Handover Mode.](manual/images/encoders-lighting-handover.png)

**What MESH sets while it lights a port**

| Setting | MESH sets it to |
|---|---|
| Idle Time and Attract Mode | Off |
| Display Mode | Lights Always Lit. A port on Press to Turn Light Off stays on that |
| Brightness | Full, so that only MESH's own brightness settings dim it |

To keep each port's saved Brightness as its brightest instead, turn on **Use the board's own
brightness as MESH's 100%** in the board's box on [LED
Controllers](#send-rate-and-brightness).

**More detail**

- **When the board's settings come back.** Each time MESH stops lighting the panel, closes, or you
  remove the board on LED Controllers. If MESH doesn't close cleanly, they come back once the board
  loses power. `Logs\shutdown.log` names the Display Mode and brightness each port went back to.
- **A port with no lights mapped** is never changed.
- **Test flashes, walks and effect previews** set the ports they light in the same way, so a port on
  Lights Always Off or Press to Turn Light On still shows them. It doesn't under Leave the Board as
  It Is. A single test flash changes nothing on the board while this page is open, or while the
  board has changes you haven't saved.
- **Change Permanently** doesn't save Display Mode.
- **Health Checks** shows your answer. It also says if a board saved with its idle animation off has
  since been changed, and names each port that is saved on a Display Mode other than Lights Always
  Lit.
- **Use one Brook x RPEG,** please. You can add a second and light it. While two are plugged in,
  MESH won't change or save either, and asks you to unplug the one you aren't setting up. Your
  handover answer applies to both, and Health Checks shows one board's reading for each player
  number.

## 13.3 GP2040-CE

**What it needs**

- **GP2040-CE v0.8.0 or newer.**
- **Host Lighting Protocol (HLP) enabled.** It is off in the official firmware. You can turn it on
  in the board's Web Configurator, at Configuration > Add-Ons Configuration > Host Lighting.
  Installing other firmware can turn it off again, so please check it after you update.
- **The input mode set to Keyboard, XInput, Generic HID (DInput) or SInput.** Host Lighting doesn't
  work in the console modes. If you use XInput, please keep the add-on's XInput Lighting setting on
  Auto, which is the default, or Always On.

If the board lacks something MESH needs, MESH reads it without lighting it, and names what is
missing.

### The board now

The top of the box has the board's name and firmware, how many [reactive LEDs](#reactive-leds) it
has and a **Now** line. That line shows the input mode, the player the PC gave it and what has its
lights, which is MESH, the board's own animations or another program by name.

If another program has the lights, MESH waits for it to release them. **Take Over Lights** takes
them at once, after asking. It shows only then, while Native LED Control is connected to the board.

### Board Lighting

**Advanced only.** These are the board's own animations. They show while MESH isn't lighting it, and
under MESH's lights in Overlay. They are saved on the board.

| Setting | What it is |
|---|---|
| **Board Profile** | Which of the board's animation profiles is in use |
| **Board Animation** | The animation, or Off. Each is named by its idle effect, and its tooltip gives its pressed and case effects |
| **Animation Speed** | The speed of the idle effect |
| **Board Brightness** | The brightness of the board's animations |

### Keyboard Keys

**Advanced only.** This lists the key each control sends while the board is in Keyboard mode, from
its active profile. It also shows the board's D-pad mode.

**To change a key,** first turn on **Allow Host Lighting apps to change the keyboard mapping** on
the board, in its Web Configurator. Then pick a key beside the button, or press **Map Keyboard Key**
and then the key. The board saves it at once. With that setting off, the pickers are greyed and you
set the keys in the Web Configurator.

**More detail**

- **What isn't listed.** A direction in the Left Analog and Right Analog D-pad modes, as it moves a
  stick and sends no key, unless it is on an I/O expander or set as a Digital Direction. A macro, a
  button combination and a Dual Directional control aren't either.
- **Buttons that send a key in every mode.** The board's own Keyboard Interface has a Send Key
  column. A button ticked there sends its key in XInput, Generic HID and SInput too, and a direction
  does so only in the Digital D-pad mode. It no longer counts as a gamepad button, so the Input
  Monitor doesn't show it pressed on the board's controller. MESH takes the key as that button's
  press, and names these buttons under the list.
- **MESH changes a key** only when you pick one here.

### MESH Lighting

**Advanced only.** This is how MESH takes the board's lights. A change here is saved at once and
restarts the lighting.

| Setting | What it does | Default |
|---|---|---|
| **Take-over** | **Whole frame** gives MESH every RGB LED. **Overlay** has MESH paint over the board's animations | Whole frame |
| **Timeout (ms)** | How long the board waits, once MESH stops sending, before its own animations return. From 500 to 10000, or 0 for the firmware's own | 2000 |
| **Use the board's own brightness as MESH's 100%** | Makes Board Brightness the brightest MESH can go | Off |
| **While MESH is connected, set the board's brightness to** | Uses a brightness step of its own while MESH is connected. It saves nothing on the board, and the saved brightness comes back when MESH releases the lights | Off |

In **Overlay**, the board's animations show on a light with no colour, on one set to black, and on
one that a repeating animation leaves dark. They stay hidden while MESH fades a light from one colour
to another, and after a flash until the light's own colour returns. They also stay hidden through a
Startup, Shutdown, Game Launch or Game Exit animation, and one that a command plays once. On a light
coloured LED by LED, such as a case ring, they stay hidden while an animation travels across it.

Please leave **Use the board's own brightness as MESH's 100%** off for full colours, so that only
MESH's settings dim them. With it on, Brightness (%) and Global Brightness dim from there. A board
at half brightness with Brightness (%) at 40 lights at 20%. The same switch is in the board's box on
Lighting > LED Controllers.

### Reactive LEDs

These are the single-colour LEDs of the Reactive LED add-on, which light as you press a button. MESH
lights each one along with its button's light, at the brightness of that colour.

- **A button with a reactive LED and no RGB light** gets a light of its own in Edit Lights. If you
  have already mapped the board, Query Device adds it.
- **A button set to something MESH has no control for,** such as Turbo or a macro, gets none.
- **The board's own brightness** doesn't change them.
- **One that MESH isn't lighting** still reacts to its button, and all of them do once MESH releases
  the lights.

### Board Modes

**Input Mode** lists the modes the board's firmware has. **Switch to Selected Input Mode** saves the
one you pick and restarts the board, after asking. The question says what the mode uses on the
board. Both are in Advanced.

| Button | What it does | Mode |
|---|---|---|
| **Reboot into Controller / Gamepad** | Leaves the Web Configurator. Anything you haven't saved there is lost | Basic and Advanced |
| **Reboot into Web Configurator** | Restarts the board as a network device at 192.168.7.1, with no input or lighting. You set the board's own LED layout there | Advanced |
| **Open Web Configurator** | Opens it in your browser, once the board is in it | Basic and Advanced |
| **Reboot into Firmware Update (BOOTSEL)** | Restarts the board as an RPI-RP2 drive, ready for a firmware file | Advanced |

Each reboot asks first. The ones you can press now have a blue outline, and the rest are greyed.

**More detail**

- **A greyed mode** is one the board can't switch to, and its tooltip says why. Xbox One needs the
  board's USB host [peripheral](#peripheral), for example.
- **A mode without the lighting interface** takes the board out of MESH's sight. MESH warns you
  first, and lists the buttons to hold as you plug it in to bring it back, or says there are none.

## 13.4 Ultimarc U-HID

MESH lights a U-HID's LEDs, and doesn't read or change its inputs. Those are set with Ultimarc's own
program. Its box has a button to Ultimarc's website.

## 13.5 Ultimarc I-PAC family

The box lists each pin with its key, its shifted key and its switches. It is marked Experimental, so
please keep WinIPAC to hand for the first time you write to a board.

| Board | Its keys | Its LED switch |
|---|---|---|
| I-PAC Ultimate I/O | Shown, and can be changed | Yes |
| I-PAC 2, I-PAC 4, I-PAC 4X, Mini-PAC, Mini-PAC 4X, J-PAC V2 | Shown, and can be changed | No, as they have no LEDs |
| J-PAC, the original | Not shown. Query Board and Restore Snapshot still work | No |

![An I-PAC 2's keys, pin by pin.](manual/images/encoders-ipac.png)

**To change its keys,** in Advanced:

1. Pick each pin's key and its shifted key. **Shift Button** makes the pin the one you hold for the
   shifted keys. A board has one, so turn it off on the pin that had it. **LED** says the pin has an
   LED wired to it, which the board lights by itself as you press.
2. Press **Save All Changes to Board**. It asks first, as it changes what the board types in every
   program.

Save before you press Query Board, or close the box and open it again. Either drops key changes you
haven't saved, without asking.

**Restore Snapshot** writes back the settings as MESH last read them, after asking. MESH takes a new
snapshot each time you press Query Board or open the box. After a save, please do neither if you may
want the old keys back.

**More detail**

- **A pin marked not editable here** holds a macro, a gamepad button or an axis. Its shifted key
  can't be changed here either.
- **The snapshot** isn't kept in a file. Anything that draws this page's boxes again drops it, such
  as Refresh Encoders, changing Interface Mode, + Add LED Controller, Re-map Lights to Player N and
  a GP2040-CE's Switch to Selected Input Mode. Closing MESH or the Setup Wizard's Configure Board
  drops it too.
- **Changes you haven't written.** If you leave the page or close MESH or the Setup Wizard's
  Configure Board, it asks whether to Save Changes Permanently or Discard Changes. **Cancel** stays
  where you are, or keeps MESH open.
- **If a Brook x RPEG has unsaved changes too,** it is asked about first as you leave the page. As
  MESH closes, one question covers both.

### Switching from XInput mode

An I-PAC in XInput mode can't be read. **Switch to Keyboard Mode**, under Board Stuck in XInput
Mode?, brings it back. It is in Advanced, in the board's own box.

1. Close any running game, and unplug any other I-PAC family board that isn't in XInput mode.
2. Press **Switch to Keyboard Mode**. It asks first, then takes about a minute.

It keeps a snapshot of the board's XInput settings, in a file in the `encoders` folder of your User
folder. **Return to XInput Mode** writes that back, after asking, and only to that board. The button
works until this page's boxes are drawn again, as Refresh Encoders and changing Interface Mode do,
or MESH closes. After that, MESH offers it the next time it starts. If MESH can't write the file, it
says so and can't offer it later. Please press Return to XInput Mode first, or the board's old
settings are lost.

**More detail**

- **The keys it gets** are its factory keys, with no shifted keys. If MESH has no layout for the
  board, it writes nothing.
- **If the board has no box.** An I-PAC Ultimate I/O in XInput mode has one only if it is on your
  LED Controllers list. On Linux and macOS, no other I-PAC in XInput mode has one.
- **More than one board in XInput mode.** If more than one answers, or MESH can't tell which did, it
  writes nothing. Unplug all but the one you want.
- **On Linux and macOS,** a board in XInput mode doesn't say what it is. MESH gives it the Ultimate
  I/O's layout first, then its own once it is back and says what it is. If it still can't tell, it
  writes nothing more, and Return to XInput Mode puts the board back as it was.
- **Key changes you haven't saved** are lost with Restore Snapshot or Return to XInput Mode, and the
  question says so.
- **The next time MESH starts,** it offers to put a board it switched back into XInput mode, with
  the date and time of the switch. **No** is remembered. It knows the board by its USB serial
  number. If the board has none, MESH knows it by its USB port, so keep it in the same one. It asks
  nothing if two boards could be the one, and reads the board again before it writes.

---

# 14. The Peripherals tab

The Peripherals tab is where you set up what each player holds or drives, such as a lightgun with
recoil, a force feedback wheel or a gamepad that rumbles.

| Page | What you do there |
|---|---|
| [Devices](#141-devices) | Choose each player's devices and set each one up |
| [Settings](#142-settings) | Choose how MESH treats them in a game and between games |
| [Peripheral Models](#143-peripheral-models) | Change the profile that tells MESH what a device can do. Advanced only |

**To set up a new device:**

1. On Settings > [Hardware Control](#21-hardware-control), choose MESH to drive your peripherals.
2. Plug the device in, and press **Scan Peripherals** on Peripherals > Devices.
3. Press **Identify** to see which one moves, pick its player and press **Add**.
4. Try it on [Diagnostics > Live Tests](#227-live-tests).

An I-PAC, GP2040-CE or Brook x RPEG is part of your control panel. It is set up on Control Panel >
[Encoders](#13-encoders), and its lights on Lighting > LED Controllers.

## 14.1 Devices

**Mode: Basic and Advanced.**

This page has a box for each device, with its settings. A line at the top counts the players you
have set up, the devices switched on, and how many of those devices are connected. **Control Panel >
Encoders ▸** opens the page for an encoder board.

In Basic mode, **Getting set up** has three steps. **1 · Choose Who Controls It** opens Settings >
Hardware Control. **2 · Set Up Each Player's Gun** shows the table and the boxes. **3 · Or Let the
Wizard Do It** opens the [Setup
Wizard](#52-the-wizard-step-by-step), which asks the same things
one at a time.

![Peripherals > Devices with a lightgun for each of two players.](manual/images/peripherals-devices.png)

### The lightguns MESH supports

Each lightgun has a profile, which says what MESH can do with it.

| Lightgun | Connection | Recoil | Rumble | LED | Display | Empty magazine | Profile |
|---|---|---|---|---|---|---|---|
| RetroShooter RS3 Reaper | Serial | Yes | Yes | Bullets left | No | Slide lock | Official |
| Sinden (loud, quiet) | Sinden software | Yes | Yes | No | No | Soft click | Official |
| Sinden (silent) | Sinden software | No | No | No | No | None | Official |
| Sinden (direct serial) | Serial | Yes | No | No | No | None | Experimental |
| OpenFIRE | Serial | Yes | Yes | Yes | Yes | Solenoid hold, 2 s | Experimental |
| GUN4IR | Serial | Yes | Yes | Yes | No | Rumble hold | Experimental |
| Fusion (P.I.G.S.) | Serial | Yes | Yes | Yes | No | Rumble hold | Experimental |
| Blamcon | Serial | Yes | Yes | Yes | Yes | None | Experimental |
| Xenas X-Gun | Serial | Yes | Yes | No | Yes | None | Experimental |
| X-Gunner | Serial | Yes | Yes | No | No | None | Experimental |
| Rkade | Serial | Yes | No | No | No | None | Experimental |
| RetroShooter MX24 | Serial | Yes | With recoil | No | No | None | Experimental |
| Alien | USB HID | Yes | No | No | Yes | None | Experimental |
| AimTrak | USB HID | No | No | No | No | None | Experimental |

- **Official** profiles are tested on the gun.
- **Experimental** ones are written from the manufacturer's documentation or firmware. The Xenas
  X-Gun and X-Gunner have none published, so theirs use the commands their community shares.
- **Custom** ones are your own.
- **Empty magazine** is what the gun does when it runs out, with a game that reports ammo. All but
  the Sinden's soft click are from [Empty Magazine Slide Hold](#device-behaviour).

**More detail on each gun**

- **RetroShooter RS3 Reaper.** Its side LEDs count the bullets left as it recoils ([Ammo Count
  Recoil Ladder](#device-behaviour)). MESH can't give them a colour or an effect.
- **Sinden.** The Loud, Quiet and Silent profiles are for players 1 and 2. The direct serial one
  leaves the gun with its recoil settings until you turn it off, or the Sinden software sends its
  own.
- **AimTrak.** Its profile has no recoil yet, so MESH sends it nothing. MESH works with one on USB,
  not on Bluetooth. If yours has a recoil kit, please message the developer on MESH's Discord server
  to help test it. Once it has recoil, MESH will read the gun's firmware and strength between games,
  and say if either stops it. Ultimarc's AimTrak utility has to be closed for that.
- **Alien.** At the end of a game its recoil goes off and its display clears. Its LEDs come on with
  a game and stay on, as the gun has no command to turn them off.
- **Rkade.** At the end of a game its own auto recoil comes back on. Its ammo count stays off until
  you turn the gun off.
- **Blamcon.** The Blamcon Phaser has no solenoid, so recoil does nothing on it.
- **Two guns with the same USB ID,** such as two Aliens, can't be told apart by player. If player
  1's gun acts for player 2, hand each player the other's gun.

### Players and their devices

**Players with devices** says how many players' devices MESH drives, from None to 4. 1 by default.
Pick **None** for a cabinet with lights but no guns, wheels or gamepads. MESH then stops suggesting
that you set one up. Control panels have their own count, on Control Panel.

**What does each player have?** has a row for each player. Tick a box for a lightgun, wheel, pedals,
gamepad or joystick, and its settings appear below. The dot beside a tick is green once the device
has a model, and amber until then.

- **If you lower the number or untick a box,** MESH stops driving that device and keeps its
  settings.
- **The Cabinet row** is for a device the whole cabinet shares, such as a seat shaker. It takes a
  gamepad only, moves on a game's `Global_` events, and is Experimental.

### Scan Peripherals

**Scan Peripherals** finds what is plugged in. **Discovered Peripherals** then lists the lightguns,
wheels, pedals, gamepads and joysticks, each with a player, a profile and an **Add** button.

![Discovered Peripherals with a lightgun, a wheel and a gamepad found.](manual/images/peripherals-scan.png)

- **Pick the player.** MESH suggests the next free one, as most devices can't say. Please check it
  if some players are set up already. A gun that can say which player it is set to is set to that
  one. A gamepad is set to Cabinet, so please change it if it is a player's own.
- **Identify** moves the device, so you can tell two apart. A wheel turns left, then right, then
  centres if it has a centring spring. A gamepad or pedals rumble, and a lightgun rumbles then
  recoils. If a device has no rumble or can't be moved, a line says so. Identify is greyed, and says
  why, for a device MESH couldn't open and a gun it has no command or address for.
- **If a gun can say which player it is set to,** a line warns you when that isn't the one you
  picked.
- **Add** sets the device up for that player. MESH also turns on its control of peripherals, unless
  a [hooker program](#hooker-program) has them.
- **Add Selected** adds all you have ticked, and counts the new ones and those you already have.
  Guns, wheels and pedals start ticked. Gamepads and joysticks don't, as one may be your encoder
  board.
- **Replace** shows if the player already has a device of that kind. Add Selected leaves those
  alone. **Assigned ✓** means that the player has this device already.

**More detail**

- **If your gun isn't found,** tick Lightgun for the player, pick its model, then choose its COM
  port. The X-Gunner, Xenas X-Gun and RetroShooter MX24 have no USB ID in their profiles, so MESH
  can't find them. On macOS, MESH can't look up any gun's port, so please always do it this way.
- **An encoder in XInput mode** looks like a gamepad. MESH files an Ultimarc board under its own
  name. It files an XInput Controller as probably your encoder if you have a GP2040-CE, Brook x RPEG
  or Ultimate I/O set up. Please add one here only if it is a gamepad that rumbles.
- **A Sinden gun** is driven by its own software, so Add sets its profile only.
- **Peripherals MESH Could Not Open** is the last group, if there are any, such as a gamepad that
  another program is using. They can't be added, so close that program and scan again.
- **If Identify says MESH could not open the device,** another program has it, or it was unplugged
  after the scan. Close that program and press Identify again. If it was unplugged, scan again. A
  scan can't tell that another program has a wheel or joystick with force feedback, or a gamepad
  Windows reads through DirectInput while MESH reads its buttons.
- **A scan can't tell if a device has force feedback,** so it lists a joystick with none too. A
  gamepad that stays still on Identify may have no motors, and MESH can't tell in XInput mode.
- **(pick later)** means MESH isn't sure of the profile. Pick one on the device's box.
- **A USB HID gun** is listed once, though your system also sees it as a gamepad.
- **A gun with a USB ID for each player** can only be added as that player. If its ID can be another
  device's, it isn't ticked. A gun set as a player past 4 is named, so you can set it to 1 to 4.
- **Select All** leaves out the ones filed as your encoder, and **Deselect All** clears every tick.
  Anything you ticked that is no longer plugged in is named at the bottom, and left as it was.

### Each device's settings

Click a device's heading to open its box. Closed, it still shows the model and the
[status](#what-the-status-says).

**A lightgun**

| Setting | What it does |
|---|---|
| **Model** | The gun's profile. **Edit Model**, in Advanced, opens it in Peripheral Models |
| **COM Port** and **Baud Rate** | Where a serial gun is, and how fast MESH sends to it. **Detect** finds the port. Press it again if you move the gun to another USB port, or Windows gives it a new number |
| **Network IP : Port** and **Transport** | Where the software of a gun such as a Sinden is |
| [**Recoil Rate Limit**](#recoil-rate-limit) | The shortest time between two recoils |
| **Recoil Intensity** and **Recoil Strength** | How hard a Sinden recoils |
| **Sinden Software** | Applies the settings MESH recommends to the Sinden software ([Sinden Software](#218-sinden-software)) |
| [**Trigger**](#trigger) | The gun's trigger, for some Dolphin games |
| [**Gun Lighting**](#gun-lighting) | Whether MESH lights the gun's own LEDs |
| **Routing Mode** | One Light, for most guns. Several Lights, for one with more, such as a muzzle light and an ammo light |

![A RetroShooter RS3 Reaper's settings.](manual/images/peripherals-lightgun-box.png)

**A wheel, pedals, gamepad or joystick**

| Setting | What it does |
|---|---|
| **Model** | The device's profile. If MESH has none for that kind, it says so |
| [**FFB Device**](#ffb-device) | Which one it is, if more than one fits the profile |
| [**Force Feedback Tuning**](#force-feedback-tuning) | How strong the forces are |

**More detail**

- **Picking a model.** Take the closest one, or make your own in [Peripheral
  Models](#143-peripheral-models). Between games it is used at once. In a game it waits for the end,
  unless [Apply Peripheral Changes During a Game](#device-behaviour) is on. The command `-profile`
  picks one too ([Live control
  commands](#271-live-control-commands-run-while-mesh-is-open)).
- **The Baud Rate** is the one in the gun's profile, or 115200 if that has none. One you pick on the
  box stays until you pick another or change Model. Pick the profile's own rate to have the gun
  follow its profile again. If you change the rate in [Peripheral Models](#143-peripheral-models), MESH
  uses it once you save, press **Copy From Baseline**, open another profile or close the window.
- **A new COM port or Baud Rate** is used at once between games, whether you pick it, Detect finds
  it or you change the profile's. In a game it waits for the end, unless [Apply Peripheral Changes
  During a Game](#device-behaviour) is on. A gun that MESH only lights takes it at once, even in a
  game.
- **A USB HID gun,** such as the Alien, has no port. MESH finds it by its USB ID.
- **Detect** works on Windows and Linux. An RS3 Reaper can say which player it is set to, so Detect
  picks this player's and tells you if a gun is set to another. It asks no gun during a game.
- **Recoil Strength,** from 0 to 10, is the one set in the Sinden software. MESH reads it if it
  knows the Sinden folder. If not, you can set it here, and it starts at 10.
- **Recoil Intensity** is a percentage of that. A game starts with it, and your own setting comes
  back at the end. The Loud profile has 80, Quiet 40 and Silent 0. At 0 the gun doesn't recoil. The
  Silent profile never does, whatever you set.
- **Which command wins the light.** If a game has more than one for it, **Edit Light Priority** and
  **Edit Display Priority** put them in order ([Effect Stacks](#17-effect-stacks)). With Several
  Lights, each light and display has a button of its own.

#### Recoil Rate Limit

This is the shortest time, in milliseconds, between two recoils. The number of recoils a second is
beside it. It is the one figure both recoil switches on Peripherals > Settings go by. With both off,
it only sets how often a recoil repeats while it is held on, in a game with an output profile that
asks for that.

Picking a model fills it in. **Verified** means the figure was checked on the gun or in its
manufacturer's documentation. **Not Verified** means it wasn't. Please go no lower than the
manufacturer says the solenoid can take.

| If you type | What happens |
|---|---|
| Less than a Verified figure | It goes back to the profile's, and a line says why |
| Less than one that is Not Verified | It stays, with an orange edge |
| 0, on a gun that is Not Verified | There is no limit. The gun recoils as fast as the game asks, which can wear out or damage a solenoid |
| Nothing | It goes back to the profile's |

**More detail**

- **At 0.** While either recoil switch on Peripherals > Settings is on, a line under the box says
  so. It is red for most guns. It is orange for one that paces its own solenoid, so please check
  that setting in its firmware. Where a switch is on and a gun that does not pace itself is at 0,
  Health Checks warns you.
- **A gun that paces itself,** such as GUN4IR at 100 ms, has its own setting in its firmware. Please
  set that no higher than this one, or the gun skips recoils. Health Checks reminds you while either
  switch is on.
- **A recoil the game holds on** kicks once, as a rule. A few games' output profiles repeat it. It
  then repeats at this figure, or at one of the profile's own. At 0, it repeats every 100 ms.

#### Trigger

This is for Dolphin games that kick only when you pull the trigger ([Lightgun Outputs on
Dolphin](#lightgun-outputs-on-dolphin)). Press **Set Trigger**, then pull the
trigger within 10 seconds. Moving the gun doesn't count. The row then says which button it is, and
on which gun. **Clear** forgets it.

| How the gun is set | What to know |
|---|---|
| **Joystick or gamepad** | MESH hears it at any time |
| **Mouse** | MESH hears it only with another program or the desktop in front, so click on one before you pull |
| **Through an encoder** | MESH hears the key only with **Read Button Presses Outside MESH** on ([Button Presses](#button-presses)) |

**More detail**

- MESH reads the triggers only while Dolphin runs one of those games, and only of guns you are
  using. A mouse button or a key also needs Read Button Presses Outside MESH on, and MESH offers to
  turn it on.
- A key from the gun's own keyboard mode, a key from another keyboard or an analogue trigger can't
  be used. Please set the gun to its joystick, gamepad or mouse mode. Nor can you use a trigger that
  another player's gun has, and MESH names the player.
- If MESH can't read Dolphin's games yet, Set Trigger says what to turn on. On macOS it can't read
  them at all, so the button is greyed.

#### Gun Lighting

- **Enable Lighting Effects** has MESH light the gun's own LEDs from the game, such as red when the
  magazine is empty. On by default. Off, MESH leaves them alone. It is greyed, and says why, if the
  gun has no lights MESH can set, such as the RS3 Reaper, or while MESH isn't lighting your LED
  controllers.
- **Lightgun Drives Its Own Lights** has the gun run its own lighting instead. Off by default. It is
  greyed for every gun MESH ships a profile for, as none has a command for it. A profile of your own
  can.

**More detail**

- With **MESH Holds Lightguns Between Games** off, MESH lights the gun in games only, and the box
  says so.
- Each works as soon as you change it. If you turn one off while MESH has the gun, the gun keeps its
  own lighting until you plug it in again.
- A game's [output profile](#output-profile) can say when to hand the lights to
  the gun, but not if you have it off here ([The five
  layers](#252-the-five-layers)).
- LED commands in your own Hooker INI files still run. Health Checks tells you if they might clash.

#### FFB Device

This says which wheel or gamepad the player has. You need it if two devices fit the same profile,
such as two gamepads, as MESH otherwise picks one for each player. Adding a device from the scan
sets it for you. If a wheel is in the list twice and nothing moves, pick the other one. MESH keeps
the device's serial number if it has one, so the players stay right after a restart.

**More detail**

- **If it is unplugged,** MESH doesn't use another player's, or a different model, in its place. The
  status says what it found.
- **On Automatic,** a player with their wheel unplugged in a game may share another player's wheel,
  or have a gamepad in its place for its rumble. Once a wheel is plugged in, they go back to one
  within seconds, in the same game. Each player has their own again when there are enough. Players
  who already shared a device when MESH opened it stay on it. So do players who started on a gamepad
  because no wheel was there, and players with a Gamepad profile. To avoid sharing, pick a device
  for each player.
- **If another program has it,** the status says so. MESH may use one that is the same if no player
  has it, and goes back to yours from the next game.
- **Two of the same with no serial number** are told apart only by their order. If one is unplugged,
  MESH may give a player the other. On Windows, turn both on before you start MESH. On Linux and
  macOS, they may swap if you plug one in again.
- **Xbox gamepads on Windows** need GameInput version 4 for trigger rumble, and for more than four
  of them. Without it, MESH reads up to four, with no trigger rumble.
- **If MESH can't tell which gamepad you picked,** please pick it again. It finds an Xbox gamepad
  whichever way Windows reads it, as long as only one could be it. That can happen with two of the
  same type, or if Windows starts to read XInput Controller #1 and #2 another way.

#### Force Feedback Tuning

Each setting starts at the profile's value, marked (profile). **Revert to Profile Defaults** puts
them all back. You can also type a number in the box beside a scale. MESH uses a change 10 seconds
after your last one, or when the game ends.

| Setting | What it does |
|---|---|
| **Force Strength** | The most force any effect can have |
| **Minimum Force** | Makes weak forces strong enough to feel |
| **Resistance** | How heavy the wheel is to turn |
| **Auto-Centre** | Pulls the wheel back to the middle, for games that don't |
| **Reverse Direction** | Swaps left and right, for a wheel that turns the wrong way |

![A Logitech G27's force feedback settings.](manual/images/peripherals-wheel-box.png)

**More detail**

- The last three are for wheels and joysticks. Resistance is the spring, damper and friction, which
  Minimum Force leaves alone.
- Auto-Centre works between games only with **MESH Holds Force Feedback Devices Between Games** on.
- **If you can't feel the resistance,** turn down the centring spring in the wheel's own software.
  Many have one that MESH can't turn off.
- While MESH has the device, it sets its gain to 100 and turns its driver's auto-centre off. It
  doesn't put them back.

#### What the status says

| Status | What it means |
|---|---|
| **Connected** | MESH has it |
| **Not connected** | It isn't plugged in or isn't where its settings say, another program has it, or a Sinden's software isn't running. MESH tries again every 5 seconds |
| **Not held between games** | No game is running. MESH takes it when a game that uses it starts |
| **Released for** a game | The game has it |
| **Opening...** | MESH is connecting |
| **No address** | It has no COM port or address |
| **Engine off** | Native Peripheral Control is off or paused |
| **No match** | No device fits the profile, its Device Index is past the last one that fits, or MESH couldn't open the one that does, as another program may have it |
| **Not started** | Its profile is missing |
| **Linked · no gun** | The gun's software is running with no gun attached. Check it is plugged in and pull the trigger once |
| **Linked · no reply** | The gun's software didn't answer |

If a serial gun or any force feedback device is missing between games, you get a notification.
[Health Checks](#221-health-checks) says more.

## 14.2 Settings

**Mode: Basic and Advanced.**

These say how MESH treats your devices in a game and between games. They are on Settings >
Peripherals too. The line at the top says who drives your devices now, and **Hardware Control ▸**
changes it.

If another program drives them, most of these do nothing. The two recoil ones and Turn Peripherals
Off While a Game Is Paused are greyed, with the reason under each. Under **MESH runs your Hooker
INI files**, MESH also runs the board, sound, display, udp, hpr and app commands in your files. It
leaves the gun and wheel ones until a player has a device set up.

### Device Behaviour

**When MESH has your devices**

| Setting | What it does | Default |
|---|---|---|
| **MESH Does Not Control Peripherals Without an Output Profile** | In a game MESH doesn't know, your guns and wheels are left to the game | Always on |
| **Record Games Without an Output Profile** | Lists those games as SEEN on Games > [Output Profiles](#84-output-profiles), with the [outputs](#outputs) they sent, so you can set them up | On |
| **Games That Control Their Own Peripherals** | Leaves your guns, your wheels or both to the games you list. Off, MESH ignores the list and keeps it | On |
| **MESH Holds Lightguns Between Games** | MESH keeps your guns, and lights them, with no game running. Off, each works by itself until a game starts, and other programs can use it. Lights wired to an LED controller aren't affected | Off |
| **MESH Holds Force Feedback Devices Between Games** | The same for wheels, pedals, gamepads and joysticks. On, a game MESH doesn't know may get no force feedback | Off |
| **MESH Controls All Lightguns Together** | If a game uses one gun, MESH has them all, so an unused one stays quiet. Off, an unused gun is left to itself, and may recoil when you pull its trigger | On |
| **Apply Peripheral Changes During a Game** | Uses a change to a device 10 seconds after you make it, while you play. Off, it waits for the game to end | Off |

**As a game starts, pauses and ends**

| Setting | What it does | Default |
|---|---|---|
| **Confirm Connection at Game Start and End** | Each gun the game uses rumbles, then recoils, so you can feel that MESH has it | On |
| **Turn Peripherals Off While a Game Is Paused** | Recoil, rumble, force feedback and the rest stop as a game pauses. What is still on starts again as the game goes on | Off |
| **Game Start Settings by Platform** | The aspect ratio, input mode and off-screen mode a gun is set to for each platform. **Show Platforms** opens the list | 4:3 for MAME, Leave As-Is for the rest |
| **Game Start Settings by Game** | How many games have settings of your own. You set them on [Games > Output Profiles](#your-settings-for-this-game) | |
| **Aspect Ratio After a Lightgun Game** | What each gun is set to afterwards, so it aims true on your menu. Leave As-Is, 16:9 or 4:3 | 16:9 |
| **Input Mode After a Lightgun Game** | The same, if the game set one. Leave As-Is, Keyboard and Mouse, or Joystick | Keyboard and Mouse |
| **Gun Off-Screen Mode After a Lightgun Game** | The same, if the game set one. Please pick the one your guns use on your menu. Leave As-Is, Off, Button, Normal Shot or Top-Left Corner | Leave As-Is |

**Recoil and the empty magazine**

- **Lightgun Rapid-Fire Recoil Reduction**, on by default, is for games that fire faster than a gun
  can. MESH then skips some recoils so the rest stay in time. A game firing every 50 ms, at a gun
  with a [Recoil Rate Limit](#recoil-rate-limit) of 100 ms, gives one recoil every 100 ms, in step
  with the game.
- **Lightgun Recoil Rate Ceiling**, off by default, is a hard limit for experiments and development.
  Each recoil waits until the gun's limit has passed, so in a very fast game recoils can fall behind
  the shooting.
- **Empty Magazine Slide Hold**, on by default, holds the gun's solenoid open after the last shot,
  like a slide locking back, until you reload or for 10 seconds at most. Some guns hold it for less.
  A line for each of your guns says what it does.
- **Ammo Count Recoil Ladder**, on by default, has a gun such as the RS3 Reaper show the bullets
  left on its side LEDs as it recoils. It needs a game that reports ammo, and a `Recoil_Ammo_Ladder`
  command in the gun's profile.

**Revert to Defaults** lists what it would change and asks first. Your devices, players, listed
games and each game's own settings stay.

**More detail on who has the devices**

- **A game MESH doesn't know.** MESH takes a device back if the game sends an output for it, such as
  a recoil, and keeps it until the game ends. The first shot may be late. With MESH Controls All
  Lightguns Together on, one gun brings them all. MESH also takes them if it finds an output profile
  while you play, such as when DemulShooter starts.
- **Your other lights carry on.** A gun's own light goes out as MESH releases it. For a gun with its
  own software, such as a Sinden, MESH closes its link to that.
- **A game that sends no outputs** isn't recorded.
- **After a crash,** MESH usually takes the devices back, as it does when a game ends.
- **To list a game,** press **+ Add Game**, pick the platform and the game, and turn on
  **Lightguns**, **Force Feedback** or both. Leave the game empty for **Every Game** on that
  platform. A game's own row wins over that.
- **In a game you list,** MESH leaves those devices alone even if it has an output profile. The
  profile's board, display and sound commands still run. The game has an `OWN HW` label on Game
  Controls & Colours, and Health Checks says how many you have listed.
- **With either Holds switch on,** MESH still releases the devices in a game that has no output
  profile, or that you listed. It also releases the guns in a game that uses none.
- **With either off,** a game MESH knows plays the same. A Live Test takes the device until about
  ten seconds after your last test, and tells you as it takes it and releases it.
- **When MESH takes a wheel.** It is usually as the game starts. If the game's output profile has
  Hold Devices set to Lightguns, it is at the first force.
- **All lightguns together** changes from the next game. A driving game leaves every gun to itself.
- **Applying changes during a game** reconnects every gun and centres the wheel, so each goes quiet
  for a moment. A countdown at the top has a **Cancel**, which leaves the change for the end of the
  game. A game that controls its own peripherals always waits for its end. Please turn this off
  after you have finished testing.

**More detail on starts and ends**

- **Confirm Connection.** A gun with only one of the two does that one. In a game with no output
  profile, only the end has it, unless you press **Hold the Guns** on Games > Output Profiles. If
  you pause before it comes, with Turn Peripherals Off While a Game Is Paused on, it is left out.
- **Which start setting wins.** Your own for the game does, then the game's output profile, then the
  platform's ([The sequence of
  mappings](#251-the-sequence-of-mappings)).
- **If a gun has no command for the mode you picked for afterwards,** MESH doesn't change its mode
  for a game either, as it couldn't put it back.

**More detail on a pause**

- **Which pauses MESH hears** is in the table under [Launch, Pause &
  Exit](#launch-pause--exit). Dolphin needs your frontend to tell MESH.
- **A gun doesn't kick as soon as the game goes on.** It kicks when the game next fires. In a game
  with [Recoil While Held](#game-start-settings) on, a recoil the game still holds
  starts again a moment later. A slide held open is released, and is held again the next time the
  magazine runs out.
- **Ammo and other counts** stay on your displays. If one changed during the pause, it shows the new
  number as the game goes on.
- **A wheel** goes slack, apart from **Auto-Centre** if you have it on.
- **Lights a gun profile or an INI file turns on** go off too. For every other light, please pick
  **Lights Off** on [Game Paused Animation](#launch-pause--exit).
- **What MESH can't cut short** finishes by itself, such as a one-second rumble that a gun has
  begun. So does a line or an `rfs` script from an INI file that is already running.
- **RetroArch and PCSX2** don't tell MESH of a pause, so MESH asks them. A pause can take a quarter
  of a second to be heard. A shot in the first moment after the game goes on may not kick.
- **If you close a paused game from RetroArch's or PCSX2's own menu,** or load another game over it,
  your devices stay off until you go back to that game or start one from your frontend. If you
  change the disc in PCSX2, they come back once the game plays on.
- **If you use the switch during a pause,** it takes effect at once. Turned on, it also turns off
  what an `OnPause` line in an INI file turned on, until the game goes on. The [Hooker Program
  Compatibility Matrix](HOOKER-COMPATIBILITY-MATRIX.md#how-an-ini-file-is-laid-out) explains
  how the two work together.

**More detail on recoil**

- **Rapid-Fire Recoil Reduction** sends one recoil in every two, three or more. Slower fire isn't
  changed. The recoil stops when you stop, as nothing waits. The shot that holds the slide back is
  always sent. If you turn it off, MESH asks first, as every recoil is then sent. The row lists each
  gun's Recoil Rate Limit.
- **The Ceiling** works after the reduction. A newer recoil takes the place of one that is waiting,
  and one that waits over two seconds is skipped. Its rumble can wait behind it. Its lights don't.
- **With both off,** a gun still has the gap its profile sets between commands, such as 83 ms on the
  RS3 Reaper.
- **An external [hooker program](#hooker-program)** doesn't follow either switch.
- **Slide hold on each gun.** It needs a serial gun and a game that reports ammo. The RS3 Reaper
  locks its slide, and an OpenFIRE gun holds its solenoid for two seconds. GUN4IR and Fusion guns
  run the rumble motor for up to five. A timer always releases it. If yours has none, please ask its
  manufacturer.
- **Red when empty.** In a game that reports ammo, a gun with a colour LED, such as GUN4IR,
  OpenFIRE, Fusion or Blamcon, stays red from the last shot until you reload. It is the Empty event,
  which you can change on [Effect Stacks](#17-effect-stacks).

## 14.3 Peripheral Models

**Mode: Advanced only.**

A profile tells MESH what a device can do and how to ask for it. This window makes your own, for a
device MESH doesn't know or to change how one works.

![Peripheral Models open on the RS3 Reaper.](manual/images/peripheral-models.png)

1. Press the **Edit Model** pencil on a device's box, or **+ New Peripheral Model** at the top of
   Devices. **Peripheral Models** beside it opens the one you had open last.
2. Pick the **Device Type**.
3. Pick the closest profile under **Baseline** and press **Copy From Baseline**.
4. Change what you need, and try it with **Preview & Test**.
5. Press **Save Custom Peripheral Profile**, and pick your profile as the device's Model.

MESH's own profiles never change. If you open one and change it, MESH makes a copy that is yours.
The box you came from uses it once you press **Save Custom Peripheral Profile** or **Copy From
Baseline**, open another profile or close the window.

| Part | What it is for |
|---|---|
| **Edit** | Your own profiles. The bin deletes one, after asking |
| **Preview & Test** | Sends one command to a gun, or a short pulse to a wheel or gamepad, before you save |
| **Profile Identity** | The manufacturer, model and description |

**More detail**

- **If you change the Device Type,** you see and save only that type's parts. The others stay in the
  file as they were. If you opened one of MESH's profiles from a box and made it another kind of
  device, that box keeps its old model.
- **What you type is saved** as you leave its box, and a list or switch as you change it.
- **A new Baud Rate or USB ID, or a change between serial, network and USB HID,** in your own
  profile is saved once you press **Save Custom Peripheral Profile** or **Copy From Baseline**, open
  another profile or close the window. A box already on the profile takes it then, and keeps an
  address it has. Commands are saved as you change them, so finish the connection and the commands
  before you start a game.
- **A Device Type changed on its own** is saved as you open another profile or close the window, and
  MESH tells you. Copy From Baseline doesn't save it. In a new profile or one of MESH's own, it is
  saved only once you change something else too.
- **Save Custom Peripheral Profile** saves everything and has MESH use it now.
- **If MESH can't read a value,** such as a force of `30%`, a line under Baseline names it and says
  what MESH does. For your own profiles, Health Checks does too.
- **Testing a gun.** Pick the **Command**, and in **Test On** pick a gun, a COM port or an address.
  A USB HID gun has one for each player, or Gun 1 and Gun 2 if they share a USB ID. MESH sends to a
  gun at the Baud Rate on its box, and to a COM port at the one in this window. If a game has the
  gun, nothing is sent. During a game, nothing is sent to a USB HID gun that no player has. One you
  pick then waits for the game's end too, unless [Apply Peripheral Changes During a
  Game](#device-behaviour) is on.
- **A greyed test** has a line that says what is missing. Both tests are also greyed while one runs.
- **Testing a wheel or gamepad.** **Test Pulse** moves it as Identify does. If several fit the
  profile, its Device Index says which. With a Gamepad profile the pulse is always a rumble, as it
  is for a player. If it has no rumble, can't be moved or has Max Force at 0%, a line says so.
- **If you delete a profile a device uses,** the box says it is missing until you pick another. If
  yours had the name of one of MESH's, the device goes back to that.
- Your profiles are in your User folder, named by manufacturer and model. Going to Basic closes the
  window.

### Lightgun profiles

Each row is something a game can ask for, such as `Recoil_Trigger`, with the command your gun needs
for it. Point at a row to see what it does. Leave a row blank if your gun can't do it.

In a command, `%s%` is the value, such as the ammo left. A `|` separates commands for different
values, with the one for 0 first.

| Heading | What is under it |
|---|---|
| **Connection** | How MESH reaches the gun, by serial, network or USB HID, and its USB IDs |
| **Onboard LED Zone** | The gun's own colour light |
| **Connection and Pacing** | What is sent as MESH takes the gun and releases it, and the gaps between commands |
| **Recoil and Rumble** | Recoil, rumble and air jets |
| **Last Shot** | The shot that empties the magazine, and the slide hold |
| **Game Events**, **LEDs**, **Displays** | Damage and the like, and the gun's own lights and screen |
| **Gun Modes and Off-Screen Shots** | Aspect ratio, input mode and off-screen mode |
| **Other Commands** | Any others the profile has |

**More detail**

- **The gun's colour light.** In **Set Colour**, type the gun's command with `<R>` `<G>` `<B>` for
  the three values, or `<RGBDEC>` if it takes the colour as one number. The light then works as
  those on your LED controllers do. It is on Lighting > Effect Stacks under **Player Guns (onboard
  LEDs)**, once you pick the profile on the gun's box.
- **Off,** beside Set Colour, is optional, and the colour goes out as zero without one. With Set
  Colour blank, the gun has no colour light.
- **Zone Name** is what that light is called, Gun Light as a rule. Its effects go by the name, so if
  you change it, they have no light. MESH keeps them, and Health Checks tells you.
- **Last Shot.** `Slide_Hold` and `Slide_Release` are for Empty Magazine Slide Hold, with their two
  timings. If MESH can't read one of the timings, it doesn't hold the slide.
  `Recoil_Trigger_Last_Shot` is a different recoil for the last round. `Empty_Magazine_Trigger` is a
  click after it, sent as the ammo goes from 1 to 0. The Sinden Loud and Quiet profiles have one.
- **Air jets.** `Air_Front_Trigger` and `Air_Rear_Trigger` blow air in front of the player and
  behind. Give each an off command, a `|` and an on command. Please put the off command in
  `Connection_Close` too, so a jet stops if you leave the game.
- **A gun's board may restart as its COM port opens,** so MESH waits 1.5 seconds before the gun's
  first command. If you are sure that yours doesn't restart, set `Restarts_On_Open` to `false` under
  `Metadata` in your profile's file. If you don't know, please leave it `true`, as a gun that does
  restart would miss its first commands.
- **One player's own command.** **Show Per-Player Commands** gives a player a different one. Blank
  uses the shared one, and `false` sends none.
- **Which player the gun is.** **Player Query** is what to ask the gun, and **Reply** is its answer,
  with `%p%` for the player's number. **Wait** is how long to give it, 500 ms if blank.
- **USB IDs** are written `0x16C0:0x0F01`, one for each player, with **Other USB IDs** for other
  revisions. Detect and Scan Peripherals find the gun by them.
- **A gun with its own software** has a **Status Query**, which MESH sends before it takes the gun,
  with the answers for ready and for no gun. **Ask Every** is the gap between two queries, 3000 ms
  by default, and **Give Up After** is how long MESH asks, 90000 ms by default. **Query Ends With**
  and **Reply Ends With** are the characters that end each.
- **Under Profile Identity,** **Recoil Interval Is Verified** says that you have checked the [Recoil
  Rate Limit](#recoil-rate-limit), and Recoil Interval Note is where the figure came from. Turn on
  **Recoil Paced by Gun** if the gun's own firmware paces its solenoid. **Hold Kind** is None,
  Solenoid or Rumble, for how the gun holds its slide, and **Slide Hold Note** is the line about it.

### Force feedback profiles

A wheel, pedals, gamepad or joystick has four parts in place of commands.

| Part | What it does |
|---|---|
| **Device Matching** | Which device it is for. **SDL Name Match** is part of the device's name. **USB IDs** are for one with no name. With both blank, it fits any device, and the scan doesn't offer it |
| **Safety** | The most and least force, 60% at most if blank. The **Watchdog** stops a constant force if the game goes quiet, after 1500 ms if blank |
| **Device Behaviour** | What is unusual about it, such as turning the wrong way or having its motors swapped |
| **Force Feedback Outputs** | The effect each [game event](#game-events) has, with its scale, strength, length and motor |

**More detail**

- Each output moves the device of the player it is for. An event set to (off) does nothing. A game's
  output is found by its event first, then by its own name. If the game's output profile turns it
  off, it moves nothing.
- **Device Behaviour** also has the Alternative FFB mode, a centring spring and the **Device
  Index**. The index picks between the devices that fit the profile, with those of its own type
  first, and 0 is the first.
- Each player's own strength and direction are on [their device's box](#force-feedback-tuning).

### Advanced detail: values in a command

Put `.hex` after a value's name to write it as two hex digits, from 0 to 255, as in `%s.hex%`,
`%b1.hex%` or `%outputname.hex%`. So `udp 2 host 4048 C401%s.hex%` can send a brightness.

- Only MESH reads this. Hooker programs don't.
- If an output's name has a space, write an underscore, as in `%Speaker_2%`. If both names exist,
  the exact one wins.
- The text of a `udp` command is sent as you write it. To have MAMEhooker's rule for underscores,
  turn on Underscores as Spaces in UDP Text on [Settings > Hardware Control](#21-hardware-control).
- If you turn a value into hex twice, MESH tells you where.

---

# 15. The Lighting tab

The Lighting tab has the [LED controllers](#led-controller) that drive your
lights, what each light does in a game, the animations they play and how the lighting behaves.

| Page | What it is for | Mode |
|---|---|---|
| [LED Controllers](#16-led-controllers) | Finding your LED controllers and tying each light to its place on your panel | Basic and Advanced |
| [Effect Stacks](#17-effect-stacks) | What each light does while a game runs | Basic and Advanced |
| [Animations](#153-animations) | Making and changing the animations your lights play | Basic and Advanced |
| [Settings](#18-lighting-settings) | How the lighting behaves between games and in them | Basic and Advanced |

[LED Controller Models](#155-led-controller-models) is a window of its own, for Advanced mode. Each
game's colours are on the Control Panel tab, in [Game Controls &
Colours](#11-game-controls--colours). **Search**, the magnifying glass on the row of tabs, looks
for your words on all four pages.

**If another program lights some of them,** Settings > Hardware Control says which.
[LEDBlinky](#214-ledblinky) can have your LED controllers.
[DOFLinx](#215-doflinx) can have its own MAME games, or all of them.
[Pixelcade](#217-pixelcade) says which program shows your marquee and lights your
Pulse strips.

## 15.1 LED Controllers

**Mode: Basic and Advanced.**

See its own chapter, [LED Controllers](#16-led-controllers).

![Lighting > LED Controllers with a GP2040-CE and a WLED strip.](manual/images/led-controllers.png)

## 15.2 Effect Stacks

**Mode: Basic and Advanced.**

See its own chapter, [Effect Stacks](#17-effect-stacks).

## 15.3 Animations

**Mode: Basic and Advanced.**

An animation is a run of colours that plays once or loops. [Lighting
Settings](#18-lighting-settings), its Lighting Groups, your effects and your combos all play them.
This page is the Lighting Animation Editor, where you make your own.

![Lighting > Animations.](manual/images/animations.png)

To make one:

1. Press **+ New** and pick a pattern to start from, or pick an animation to change.
2. Set its colours on the bar, then how it moves and how long it takes.
3. Watch it in the preview and on your own lights.
4. Give it a **Name** and press **Save Animation**.
5. Pick it where you want it to play, such as on a row of Lighting Settings.

### Picking an animation

**Animation** lists every animation that has a file, with Official or Custom beside each. An
official one opens as a copy with "(Mine)" after its name, and saving makes a new animation of
yours.

- **+ New** starts one from a pattern, or imports one. The patterns are Sweep, Chase, Colour Chase,
  Wave, Pulse, Breathe, Two-Colour Swap, Fade Up and Flash.
- **Duplicate** opens a copy of the animation as it was last saved, with Copy after its name.
- **Import Shared File** brings in animations someone shared with you. If the file has only one, it
  opens here.
- **Name** is up to 60 characters, and **Description** is a line about it.

**More detail**

- The list has a group each for Made for Game Events, Made for Combos, Made for Lighting Settings,
  which gives each one's moment, and Other Animations. The names in each group are in alphabetical
  order. An empty group doesn't show.
- MESH's built-in styles, such as Rainbow Wave, have no file, so they aren't in the list. Supporter
  Special is there only with a supporter key.
- MESH asks about unsaved changes before you pick another animation, + New or Duplicate, or import a
  single animation. If that is a new version of the one that is open, it loads again.
- Unsaved changes stay while you are on another page. MESH asks about them as it closes too, but
  can't save them from that question.

### The colour bar

The bar is one cycle of the animation, from left to right. Each **stop** on it is a colour at one
place, and MESH blends from one to the next.

- **Click** the bar or a stop to choose the nearest stop. **Drag** a stop to move it, or type its
  place in **At**, from 0 to 100%.
- **Colour** is the chosen stop's colour. Pick Black or one of the Game Colours by name, or press
  the square or **(custom)** for any colour.

| Button | What it does |
|---|---|
| **+ Add Stop Here** | Adds a stop where you last clicked the bar. If you clicked a stop, it goes halfway to the next one, or to the one before if it is the last |
| **Remove Stop** | Removes the chosen stop. At least two stay |
| **Space Evenly** | Spaces the stops evenly, with the two stops of a hard edge as one |
| **Hard Edge Here** | Has the colour jump at the chosen stop, with no blend |
| **Mirror the Colours** | Has the colours go there and back in one cycle, and turns Loop Seamlessly on |
| **Stops**, with **Even Out** | Rebuilds the bar as that many evenly spaced stops, from 2 to 32. It looks the same if there are enough, though a hard edge becomes a blend |

Rest the pointer on any of these, and the bar shows what it would do.

**Loop Seamlessly** gives the end of the bar the colour of its start, so that each cycle blends into
the next.

**Undo** and **Redo**, at the top, step through your last 100 changes.

**More detail**

- Ctrl+Z and Ctrl+Y do the same as Undo and Redo, except while you type in a box. Ctrl+Shift+Z
  redoes too.
- With the bar in focus, the left and right arrows move the chosen stop by 1%, or by 10% with Shift.
- A line under the bar says if one cycle jumps to the next, where Made For is Any Moment, Idle or
  Game Paused. It also says if two stops of a travelling animation are too close together to show
  well.

### How it plays

| Setting | What it sets | Choices |
|---|---|---|
| **Motion** | How it moves | **Every Light Together**, or **Travels Across the Panel** in the order your [Lighting Groups](#186-lighting-groups) line the lights up |
| **Cycle Duration** | How long one cycle takes | 1 to 10 seconds, or up to 60 for one made for Idle or Game Paused |
| **Made For** | The moment it is for, which lists it near the top of that moment's own picker | Any Moment, Startup, Shutdown, Game Launch, Game Exit, Game Events, Combos, Game Paused, Idle |

A new animation takes its motion and its cycle from its pattern. Made For starts on Any Moment, on
Startup for Fade Up, on Game Events from an effect, or on Combos from the Combo Editor.

**Colour the Lights Outside the Sweep** is for an animation that travels. Some lights, such as your
admin buttons, aren't part of the sweep unless you add them in Lighting Groups. With this on, they
hold one colour while it plays. With it off, they play the animation by themselves, all together.

Pick that colour by name, with **Use Recommended** or with **Pick Another Colour**. The preview
rings those lights in dashed amber, and the line under the switch says how many there are.

**More detail**

- A new animation from a travelling pattern starts with Colour the Lights Outside the Sweep on. Its
  colour is the one the animation shows longest, apart from black.
- That colour is held on Lighting Settings, while your cabinet is idle, on Show on My Cabinet and in
  an effect's Background. A group's own animation, an Animation event and a combo don't use it.
- MESH's startup, shutdown, game launch and game exit play one cycle, of 10 seconds at most. Their
  pickers leave out an animation of yours with a longer one, and the editor won't save a longer
  cycle on one they already play.
- A game event or a combo plays the cycle as many times as its own Times says. A game event can also
  set a length. A combo of more than 10 seconds in all plays each cycle faster to fit.
- One made for Idle comes first for Attract too.

### Seeing it

**Preview** plays the animation on a picture of your panel and on a row of 32 LEDs, as MESH plays it
before any brightness. **Pause** stops it, and **Play Once** plays one cycle.

**Preview On** picks what the picture shows. **My Panel** is the default, and **One Player with Six
Buttons**, **Four Players** and **An LED Strip of 60** are other cabinets. **My Panel with
Single-Colour Lights** shows lights that are only on or off, which any colour but black lights.

**Travel Direction** and **Reverse** turn the preview another way. The direction your own lights use
says "(your setting)" beside it. Neither is saved with the animation. The line under them says which
way it travels.

**Show on My Cabinet** plays it over and over on your own lights as you change it, in step with the
preview. Pause, Play Once and both travel controls work on it too, and your lights go back to your
own direction afterwards.

**More detail**

- Show on My Cabinet turns on by itself the first time you open the page after MESH starts, if your
  lights can take it and no game is running.
- It gives your lights back when you leave the page, or when MESH is minimised or goes to the tray.
  It comes back when you do, if it was on and no game has the lights.
- If you turn it on and it can't play, it says why. MESH may not be driving your lights, or no light
  may be mapped yet.
- If a game starts while it plays, the game's colours don't show until you turn it off or leave the
  editor.
- Some lights take a moment to show each change, such as Philips Hue and Home Assistant, so they can
  trail the preview.
- Both travel controls are greyed for an animation that plays on every light together, and Travel
  Direction is greyed for the LED strip.

### Keeping it

- **Save Animation** saves it in the `lightinganimations` folder of your `User` folder, and it stays
  open.
- **Revert Changes** puts it back as you last saved it, or as it opened. It asks first, and Undo
  takes it back.
- **Delete Animation** deletes one of your own. It first names where the animation is used, apart
  from combos. A row of Lighting Settings that played it goes back to its default, and a combo plays
  Ripple.
- **Share This Animation**, at the top, opens Share Data with the animation ticked ([Shared
  Data](#shared-data)).

Save Animation refuses a blank name, a name another animation or a built-in style has, and a cycle
too short or too long for what the animation is made for.

Delete Animation is greyed, with the reason, for an official animation or one you haven't saved.
Share This Animation needs one of your own with every change saved.

### Its own window

**Pop Out** opens the editor in a window of its own, with your changes and Show on My Cabinet as
they were. **Dock Back**, or closing the window, brings it back to the page.

Edit and + New on Lighting Settings, on Lighting Groups, in an effect and in the Combo Editor open
it in that window too, so that the page you came from stays in view. The animation you save goes
back to where you opened it from.

**More detail**

- In the window, Save Animation closes it once the animation is saved. **Cancel** takes the place of
  Revert Changes and closes it too, asking first if you have unsaved changes.
- If you press Dock Back or close the window, the row or effect you came from still waits for you to
  save. Cancel releases it.
- In its own window, Show on My Cabinet carries on while you use MESH's other pages.

### Show Official

An animation of yours takes the place of an official one if its file has the same name. The editor
won't save one like that, but one you import from a share file or put in the folder yourself can be.
It then has two buttons more.

**Show Official**, at the right of the line that says where the animation is used, shows you MESH's
own to compare. The preview and your lights play it. You can click a stop to read its place and
colour, but change nothing, and Save Animation, Duplicate, Undo, Redo and Revert Changes wait. Turn
it off to have yours back as it was, with any unsaved changes and its Undo and Redo. It is off each
time you open an animation.

- A dot under a stop, or before a setting, marks where yours is different. Its tooltip gives yours,
  or says "Not in yours".
- A line under the bar names the stops that only yours has.

**Use Official**, in place of Delete Animation, puts the official animation back in use, after
asking you. Unsaved changes aren't kept. Your saved one is kept beside it with `.old` after its
name, and **Restore My Copy** puts it back in use.

**More detail**

- Restore My Copy asks first if the official one's copy has unsaved changes. If another animation
  has taken your copy's name since, it restores nothing and says so.
- Pressing Use Official again later replaces the copy kept before, and its question says so.

## 15.4 Settings

**Mode: Basic and Advanced.**

See its own chapter, [Lighting Settings](#18-lighting-settings).

## 15.5 LED Controller Models

**Mode: Advanced only.**

A **model** tells MESH how to drive one kind of LED controller. MESH has one for each board it
supports, so most people never need this window. Use it to change how MESH drives your board, or to
add a board with text commands of its own, such as an Arduino button deck.

It opens from Lighting > LED Controllers.

| Button | What it opens |
|---|---|
| **Edit Model**, the pencil beside a controller's Model | That controller's model |
| **LED Controller Models**, in the page's heading | The model you last had open, or a blank text-command controller the first time after MESH starts |
| **+ New LED Controller Model**, beside it | A new text-command controller |

**Edit Console Names**, in Settings > Hardware Control > [Pixelcade](#217-pixelcade),
opens it too.

![LED Controller Models open on a shipped model.](manual/images/led-controller-models.png)

**Model**, at the top of the window, lists every model with Official, Experimental or Custom beside
it.

- **MESH's own models** open read only, as each MESH update brings them up to date. **Save as Custom
  Copy** makes one of your own from it and opens that, with the same protocol and "(custom)" after
  its name. To use it, pick it as your controller's Model on LED Controllers.
- **Your own models** open for you to change. **Save Custom LED Controller Model** saves yours, and
  **Save as Copy** makes another from it and opens that. **Delete**, the red bin beside Model,
  deletes one after asking.

### A model's settings

Each setting's tooltip says what it means. They are in five groups. Identity and Connection are open
at first, and Lights and Channels, Timing and Limits, and Not Used by This Protocol are folded. No
model of MESH's with the same protocol has the settings in the last. A [text-command
controller](#a-text-command-controller) has a form of its own instead.

**A needed box** has an amber outline while it is blank, red once you leave it blank or wrong, and
green when it is right. If one still needs something, Save names it and saves nothing.

- Every model needs a **Manufacturer** and a **Model**.
- All but a text-command controller need a **Channel Style**.
- Channels, Pin Banks, Pins per Bank, Default Port and Default VID:PID are needed if every model of
  MESH's with that protocol has them.

**What the hardware fixes** shows as words with no box. That is the protocol, and the way a board
connects if it has only one. Its LEDBlinky type and DOF kind do too, if all of MESH's models with
that protocol have the same. A board that connects in several ways has a switch for each, and
**Default** picks the one MESH uses unless you pick another in the controller's box. One always
stays on.

### Trying a model

**Test On** picks one of your LED controllers with the same protocol, and **Test** tries the model
on it as it stands, with nothing saved. Its lights go red, green, blue and white for a second each,
then off. A light the model can't reach is named afterwards, such as one past its number of
channels, or a colour light on outputs that only turn on and off. The controller needs its lights
set up in [Edit Lights](#165-edit-lights) first.

**More detail**

- MESH reaches the board as it always does, so a change to the model's Connection isn't tried.
- A board MESH opens for the test gets the model's start-up lines first. One MESH is already driving
  keeps the lines it was given.
- MESH takes your LED controllers for the test and gives them back after it, even if the window
  closes.
- Test doesn't run while Map Lights to Controls or Check Panel is open, or while DOFLinx lights a
  game, and says so.
- The list has every controller you have added with that protocol, connected or not.

### A text-command controller

This is for a board that takes its commands as text and has no model in MESH. **+ New Text-Command
Controller** starts one. You type the commands its firmware takes, with a placeholder where each
value goes.

1. Fill in **Manufacturer** and **Model**. **Short Name**, up to 24 characters, and **Description**
   are yours to add.
2. Pick the **Connection**, **Serial (COM port)** or **Network (TCP)**, and set its **Baud**, 115200
   by default, or its **Port**.
3. Fill in the first **output group**. Press **+ Add Output Group** for each other kind of output
   that the firmware has commands of its own for. The red bin takes a group off, if there is more
   than one.
4. Press **Test** in **Preview & Test**, which also shows each command as you type.
5. Save it, then add your controller with it on LED Controllers ([Adding a controller by
   model](#adding-a-controller-by-model)).

| In each group | What it sets | Default |
|---|---|---|
| **Name** | What the group is, such as Button LEDs. MESH uses it if it has to say what is wrong | Outputs, then Group 2 and so on |
| **Type** | **Switched (on / off)**, **Full colour (addressable)** or **Brightness (PWM)** | Switched |
| **Channels** | How many outputs it has, up to 1,024 in all your groups. For Switched and Brightness, an RGB light takes three | 8 |
| **Starts At** | Whether the firmware counts them from 0 or from 1 | 1 |
| **On** and **Off**, **Colour** and **Off**, or **Level** and **Off** | The command for each, by its type | Blank |

| For the whole board | What it sets | Default |
|---|---|---|
| **All Off** | One command that turns every output off, sent each time MESH connects | Blank |
| **Line Ending** | What ends each line, LF, CRLF, CR or None | LF |
| **Brightness Max** | The firmware's highest level, from 1 to 65,535, which `{level}` counts up to | 255 |
| **Command End** | A mark your firmware needs at the end of each command, such as a semicolon | Blank |
| **Init Commands** | The lines sent each time MESH connects, one to a line | Blank |
| **Init Delay (ms)** | How long to wait before them, from 0 to 30,000. An Arduino Uno or Nano needs 1,500 to 2,000 | 0 |
| **Colour Names** | The firmware's own names for colours, such as `Red = FF0000`, one to a line. Needed only if a command has `{name}` in it | Blank |

| Placeholder | What MESH puts there |
|---|---|
| `{index}` | The output's number in its group, counted from Starts At |
| `{r}`, `{g}` and `{b}` | The colour's red, green and blue, from 0 to 255 |
| `{hex}` | The colour as RRGGBB |
| `{name}` | The nearest colour in Colour Names |
| `{level}` | The brightness, up to Brightness Max |
| `{level255}` and `{level100}` | The brightness, up to 255 or up to 100 |
| `{on01}` | 1 for on, 0 for off |

**More detail**

- A Switched group needs both On and Off. A Full colour or Brightness group needs no Off. MESH sends
  black or level 0 if you leave it blank.
- Test lights the first output of each group in orange for a moment, on the real board and before
  you save. It needs a COM port, a baud rate and a command, and says what is missing. It fails if
  MESH is already driving a controller on that port.
- For a board on Network (TCP), save the model and add your controller with it. Type its address,
  add its lights in Edit Lights, then use **Test On** at the top of the window.

### Saving and closing

MESH asks about unsaved changes before you close the window, open or start another model, or switch
to Basic mode. **Save Changes** saves and goes on, **Discard Changes** drops them, and **Cancel**
keeps the model open. If a save is refused, the window stays open and says why. MESH asks as it
closes too, but can't save them from that question.

**More detail**

- MESH checks a model as it saves. If it can't read a setting, it names it and saves nothing. If a
  number is out of range, MESH uses its own value for it and tells you. On a text-command controller
  it saves nothing and names the number instead, except for Brightness Max. MESH brings that into
  range, or sets it to 255 if it isn't a number.
- If you use Save as Copy, please change the Model name first, or the two read alike.
- MESH drives a copy as it drives its own model, and a scan matches your board to either. A
  text-command board is matched only to its own.
- A controller with a model you have deleted says so until you pick another.
- Only one of these windows opens at a time. The buttons that open it bring it to the front, with
  your changes as they were. If it has a question open, answer that first.
- If your lights are on, they use a model as soon as you save it.
- Your models are in the `ledcontrollers` folder of your `User` folder. If you change a file there
  by hand, MESH uses it the next time Health Checks runs, the lights start or you open LED
  Controller Models. If that model is open in the window already, pick another model and then yours
  again before you save, as a save writes what the window shows.
- If MESH can't read a file there, Health Checks names it. MESH uses its own model of that name, if
  it has one, until you put yours right. If it can read the file but not use the model in it, each
  controller on that model says why.

---

# 16. LED Controllers

**Mode: Basic and Advanced.** A few settings are Advanced only, and each says so below.

On Lighting > LED Controllers you add each [LED controller](#led-controller) MESH
drives, on your network, on USB or on a serial port, and tie its lights to the controls of your
[control panel](#control-panel).

## 16.1 Getting set up

Four steps take you from a new cabinet to lit controls. Please do them in this order.

1. **Declare your panel** on the Control Panel tab, so that MESH knows your players and their
   controls.
2. **Scan LED Controllers**, and add what it finds.
3. **Map Lights to Controls**, and press the button under each light as it comes on.
4. **Turn on game colours** in Lighting > Settings.

In Basic mode, the **Getting set up** row across the top of the page has a button for each of these.
**More Information** explains the page, and has buttons to Effect Stacks and to Lighting > Settings.

## 16.2 Add and Map LED Controllers

This section is folded until you open it.

| Button | What it does |
|---|---|
| [Scan LED Controllers](#scan-led-controllers) | Finds the controllers on your network and on USB |
| [Map Lights to Controls](#map-lights-to-controls) | Lights one light at a time, and ties it to the button you press |
| [Import LEDBlinky Input Map](#import-and-export-ledblinky-input-map) | Brings in the lights of a LEDBlinky setup you already have |
| [Export LEDBlinky Input Map](#import-and-export-ledblinky-input-map) | Writes your lights out for LEDBlinky |
| [+ Add This Model](#adding-a-controller-by-model) | Adds a controller by hand, for one a scan can't find |

### Scan LED Controllers

A scan takes about five seconds, and lists what it finds that you haven't added yet. Finds start
ticked, except a Pulse strip on another computer. Untick any you don't want and press **Add
Selected**, or press **Add** on one of them.

| Where it looks | What it finds |
|---|---|
| Your network | WLED, ESPHome, Philips Hue, Home Assistant, Nanoleaf, Art-Net and Pixelcade Pulse strips |
| USB | GP2040-CE, Brook x RPEG, LED-Wiz, Pinscape, and Ultimarc's PacLED64, PacDrive, Nano-LED, I-PAC Ultimate I/O and U-HID |

It can't find these, so please [add them by model](#adding-a-controller-by-model).

- A serial strip, such as an Adalight one.
- An Ultimarc Blue-HID.
- A board with a USB ID other than its model's.
- The second of two boards of one model that have the same USB ID.

A LED-Wiz+GP comes up as a LED-Wiz, as the two share a USB ID. Change its **Model** after you add
it.

![The LED controllers a scan found.](manual/images/led-scan.png)

**If a GP2040-CE isn't found,** please check that it is on v0.8.0 or newer with Host Lighting
Protocol (HLP) enabled, and that its input mode is Keyboard, XInput, Generic HID (DInput) or SInput.
HLP is off in the official firmware, and [GP2040-CE](#133-gp2040-ce) shows you where to turn
it on.

**If a network controller isn't found,** check that it is on the same network as MESH. A scan
doesn't reach another VLAN, or a network that blocks discovery.

Each find says Official, which is confirmed on the real hardware, Experimental, which isn't yet, or
Custom, which is a model of your own. A Brook x RPEG and a GP2040-CE also have **Show Map**, for the
board's own wiring, and **Refresh** reads it again after you change it in the board's own software.
A GP2040-CE has a player list too, which starts at the number Windows gives the board. Set it to the
player the board is wired for.

**The offer to set up your panel.** If you add a Brook x RPEG, a GP2040-CE or an I-PAC Ultimate I/O,
MESH offers once to run **Auto-Configure Panel & Lights**. It reads your
[encoders](#encoder) and shows you the panel it suggests, and nothing changes
until you accept it. The same button is on the Control Panel tab. **+ Add LED Controller**, on a
board's box on Control Panel > Encoders, makes the same offer.

**More detail**

- Adding a controller from a scan, or a Brook x RPEG or GP2040-CE that MESH reads as you add it by
  model, turns on [Native LED Control](#211-hardware-controller), unless LEDBlinky
  has your LED controllers. If an external program lit them, MESH does from then on.
- Accepting Auto-Configure Panel & Lights turns on My cabinet has a control panel.
- A Pulse strip is found if Pixelcade's software says it is on and it has at least one LED. It
  arrives with its zones as its lights. One on another computer is in amber, as it is seldom this
  cabinet's.
- A WLED controller arrives with a light for each of its segments. On DDP it has one for each LED
  output instead, if one segment covers several outputs.
- A scan also reads which connections a controller offers. If you already have an ESPHome one that
  offers its Native API, [its box says so](#esphome).
- If a WLED preset or an ESPHome switch has "override" in its name, the scan fills in Control
  Handover with it.

### Map Lights to Controls

This lights one light at a time, and you press the button it is on. MESH names the control from your
[Input Map](#input-map), so the light goes to the right player, whichever board it
is wired to.

![Map Lights to Controls.](manual/images/map-lights.png)

1. Look for the light that is on. The line above the picture gives its name, its board and its pin,
   and how far you are, such as "Light 4 of 12". It also says which player the light is for until
   you tie it.
2. Press the button it is on, or click that control on the picture.
3. Carry on until every light is done. The last page lists any control with no light, under
   **Controls With No Light**.
4. Press **Save**. Nothing is written until then. If you press **Cancel** or close the window
   instead, MESH asks what to do with your answers first. It doesn't ask if you have only skipped
   lights and picked nothing on the last page.

If you can't press it, use one of these.

| Button | When to use it |
|---|---|
| **Click It on the Picture** | The control is one MESH can't hear, such as a trackball |
| **Not a Control Light** | The light isn't on a control, such as underglow or a marquee |
| **Skip** | You want to come back to this light later |
| **Skip the Rest of This Controller** | Nothing is wired past this light on this board |
| **Back One** | You want to do the last light again |
| **Start Again** | You want to clear every answer in the window. It asks first |

**If you can't see a light on,** the pin may have nothing wired to it. After five seconds with
nothing pressed, a line says which pin, segment or cell is lit, how many lights follow on that
board, and what each skip does. That is also how to find out which pins your board uses.

**If a press does nothing,** it is on no Input Map, or two controls share it. The window says so, so
please click the control on the picture instead.

**If a player has no Input Map,** the window asks once as it opens.

| Answer | What it does |
|---|---|
| **Map Inputs First** | Opens Map Inputs to Controls, where you press each of that player's controls once. Map Lights to Controls opens after you accept them |
| **Click Instead** | Opens Map Lights to Controls now, to click that player's controls on the picture |
| **Not Now** | Closes with nothing changed |

**Which player a light goes to.** A control of a player's lights for that player. An Admin control,
such as Escape or Service, and a light that isn't on a control light for any player. A light on a
Brook x RPEG's port takes only that port's player's controls or an Admin control, unless you give it
another player's in [Edit Lights](#165-edit-lights).

**More detail on the window**

- The walk covers the lights that have a name and no control yet, on the controllers that are turned
  on.
- **Listening To**, beside the picture, names the keyboards, gamepads and mice MESH hears. **Tied So
  Far** has your last eight answers.
- **Received**, under the picture, shows what you pressed, on which device, and the control it is.
  That control is outlined for a moment as the next light comes on. If no player has an Input Map,
  there is only the picture to click, so this, Listening To and the line after five seconds don't
  show.
- The lines under the skips name what each passes, such as "pins 7 to 64 (10 lights)", and which to
  use when. Skip the Rest of This Controller shows only while another light follows on that board.
- **Map Skipped Lights**, on the last page, goes through the lights you skipped again.
- One Back One undoes the whole of a Skip the Rest of This Controller or a Nothing Lit From Here On,
  and goes back to the light you pressed it on. Start Again goes back to the first light.
- The picture has the zoom bar and Control Labels. The mouse wheel zooms by itself, as every key
  counts as a press. Zoom to Fit shows a large panel whole.
- The window doesn't open while Map Inputs to Controls, Edit Lights or Check Panel is open, or while
  DOFLinx has a game.

**More detail on what a key names**

- The Admin row shows the Admin controls you have declared on the Control Panel tab, and says so if
  there are none. One you haven't declared shows faintly if it has a light.
- If a key is on no Input Map but MAME gives it to one of your Admin controls, it is that control.
  Enter is Select and Escape is Escape. It isn't if that control has its own input or is Not Wired,
  or if MAME gives the key to two of them.
- If some players have an Input Map and another has none, a key of that player's in MESH's own key
  map names their control. Enter is then Player 3's Button 3, as in MAME's defaults.
- Tab moves between the window's buttons, so it never names a control.

**More detail on tied lights**

- If a control has two lights, the window names both. Both light with the control, so there is
  nothing to put right.
- A light takes the name of its control, such as P1 (Button 2). One that isn't on a control is named
  Cabinet light, and isn't asked about again. Edit Lights can change either.
- Each tie keeps whether you pressed or clicked it. If the player has a [panel
  module](#panel-module) in use, the tie is for that module.

#### Controls With No Light

The last page lists each player's control that has no light and isn't already Unlit, and outlines it
on the picture.

| Answer | When to use it |
|---|---|
| **Leave As Is** | You will come back to it |
| **Unlit** | The control has no LED |
| **Hidden** | The control isn't on your panel |

Unlit and Hidden are kept when you press Save. A panel's highest game button can't be Hidden, as on
the Layout Editor. No control can be for a player you declared only by a number of buttons.

#### Check Tied Lights

This button, on the last page, turns on each light that already has a control, with that control
outlined, including the ones a board named by itself. If every light is tied, the window opens on
it.

- **Press or click the control it is on.** The right one keeps the tie. Another one moves it there,
  and the light keeps its name.
- **Skip** leaves it as it is.

After you save, [Check Panel](#107-check-panel), on the Control Panel tab, lights each
button's lights as you press it. It is the next step in Set Up Panel.

#### If a controller won't open

The window says why, in plain words for one on your network. If the controller refused MESH, check
its key, token or password.

| Answer | What it does |
|---|---|
| **Turn It Off and Go On** | Turns the controller off, keeps its lights and carries on without it |
| **Go On Without It** | Leaves it out this time only |

The window offers these if none of that controller's devices opened. If no other controller has
lights to map, **Close** takes the place of Go On Without It. Check Panel needs every light, so it
stops there and offers Turn It Off and Go On or **Close**.

### Set Up LED Controller Lights

This names a light on every pin of a board with no lights named yet, such as a PacLED64 you added by
model. Map Lights to Controls offers it for a board like that if it is turned on, and Set Up Panel
runs it first.

![Set Up LED Controller Lights asking how a PacLED64 is wired.](manual/images/led-controller-lights.png)

1. **Say how the board is wired.**

   | Answer | What it means |
   |---|---|
   | **RGB Buttons** | Three pins to a button, from pin 1. For a board that can show colours |
   | **Single-Colour Lamps** | One pin to a lamp |
   | **Not This Board** | Leaves this board as it is |

2. **For RGB Buttons, say what colour the first button shows.** MESH lights it red and then green,
   and works out the board's colour order from your two answers.
3. **Tie the lights to your controls.** Map Lights to Controls opens on the new lights, and on any
   other light with no control yet.

Nothing is saved until you have answered for every board. The lights are then saved before Map
Lights to Controls opens, so cancelling that keeps them.

**If nothing lights as MESH checks the colours,** it offers [Edit Lights](#165-edit-lights), where you
name each light on the pins it is really on. Opening it ends this setup, and your answers for other
boards aren't kept. **Not This Board** leaves this one and carries on. Use it too if your wiring
skips a pin partway, as every button after the gap is then split across two lights.

**In the walk, these lights have two more answers.**

| Answer | What it does when you save |
|---|---|
| **Nothing Lit** | Removes this light |
| **Nothing Lit From Here On** | Removes this light and every later one on its board, for the pins past your last button |

**More detail**

- The window names the board each question is about, with its model, how it is connected and how far
  you are.
- If another board already has lights with names, Map Lights to Controls offers **Walk the Named
  Lights** beside it.
- The lights are named from Light 1 up. If another board already uses those names, the board's name
  goes in front.
- Each light is under its board's player until you tie it. That is your only player, or with a board
  for each player, the one in the same place in your list of controllers. Otherwise it is Any
  Player.
- Nothing Lit From Here On takes the place of Skip the Rest of This Controller. Lights named in any
  other way have neither of the two.

### Import and Export LEDBlinky Input Map

**Import LEDBlinky Input Map** takes [LEDBlinky](#ledblinky-2)'s
`LEDBlinkyInputMap.xml`, or a copy with a name that starts the same. Each board in the file has an
**Import Into** list.

- **(skip this entry)** leaves it out.
- **(add as new)** makes a new controller of that board's model, if MESH knows the board.
- **A pin board you already have** takes the file's lights in place of its own. MESH asks first and
  names each one. **No** goes back to the window.

**Export LEDBlinky Input Map** lists the pin boards you have mapped, each ticked, with **Select
All** and **Deselect All** above them. Each needs a **Type** and an **ID**.

| Box | What it is |
|---|---|
| **Type** | LEDBlinky's number for that kind of board. MESH fills it in if it knows it, and otherwise it is 0 |
| **ID** | The board's number in LEDBlinky, counted from 1 for each model |

Both must match what LEDBlinky uses, and no two boards can have the same pair. MESH then asks where
to save the file.

**More detail about importing**

- Import picks your own board of the same model and number if you have one, and otherwise a new one.
  Two boards can't go into one controller.
- A board with no labelled port lights nothing, so the window leaves it out and the import says how
  many.
- A label with no player becomes an Admin control if its name is one, such as Escape, Select or a
  mouse click. A trackball, spinner, dial, roller, rotary joystick or extra button becomes Player
  1's.
- A player's spinner comes in as their dial, and their Select or Back as their Coin. A player above
  4 comes in as Player 4.
- A mouse click can be written run together, as `LEFT_MOUSE` or `LEFTCLICK`, or the other way round,
  as `MOUSE_LEFT` or `CLICK_LEFT`. By number, `MOUSE1` is left, `MOUSE2` is right and `MOUSE3` is
  middle, as in MAME. `MOUSE` alone is left.
- A port with only keyboard codes also gives its key to a player's Input Map, marked from LEDBlinky.
  That goes for a player's buttons, Start and Coin, such as `P1B3`, `P1START` or `P1COIN`. A later
  import replaces the keys an earlier one gave. A gamepad cabinet gives none, as its keyboard codes
  are only MAME's own.
- If the file's labels and its codes put a player's buttons in a different order, the import takes
  the order from the file and changes that player's layout.
- Import doesn't run while Check Panel is open.

**More detail about exporting**

- LEDBlinky's file has letters only for red, green and blue wires, so a light with a white one comes
  back as single lamps.
- It gives input codes only to a player's buttons, Start and Coin. Any other light comes back with
  the control its label names, if there is one.
- The export says how many lights each of these covers. If you have no board it can write, a message
  lists the models it can.

### Adding a controller by model

Pick the board in **Manufacturer / Model** and press **+ Add This Model**. If the controller can say
what lights it has, MESH reads them as a scan does.

| Controller | When MESH reads it |
|---|---|
| Brook x RPEG | At once, and a window says what was read |
| GP2040-CE | At once, if exactly one without a box is plugged in. The window offers Edit Lights to check it. With several, please scan instead |
| WLED, ESPHome or Pixelcade Pulse | Once you have typed its address and left the box or pressed Enter, if nothing is mapped yet. A notification says what was read |
| Ultimarc Blue-HID | Never. Type the board's **VID:PID** in its box, as it has no fixed USB ID |

Your computer shows a board's VID:PID in Device Manager on Windows, with `lsusb` on Linux and in
System Information on macOS.

If a network controller doesn't answer or has nothing to map, the status line says so. For an
ESPHome controller on its Native API, which needs no web server, that is only a caution.

## 16.3 Each controller

Each controller has a box, which starts open. Its heading has its enable switch, its name, **Edit
Lights** and the bin, and **Encoder Settings** for a board that is also an encoder, other than a
Pinscape. The bin removes the controller and its lights at once, without asking. To keep them, turn
it off with its switch instead.

| Setting | Which controllers | What it sets |
|---|---|---|
| **Model** | All | The model MESH drives it as. **Edit Model**, beside it in Advanced mode, opens it in [LED Controller Models](#155-led-controller-models) |
| **The connection** | Those with more than one | How MESH reaches it |
| **Detected Device** | USB, if there is a choice | Which of the boards plugged in this is |
| **VID:PID Override** | USB | The board's USB ID, if it isn't the model's own. A GP2040-CE has its Board Number instead |
| **Player Source** | GP2040-CE | Which player it lights for, by **MESH mapping**, the default, or by **XInput player number** |
| **IP Address** and **Port** | Network | Where it is. The address can be a name, and a blank Port is the usual one |
| **Universe** | Art-Net | The universe its lights are on, from 0 to 32,767. If blank, it is 0. For a second universe, add the controller again |
| **Access Token** | Home Assistant | A long-lived access token, which you make in Home Assistant under Profile > Security. MESH can't list your lights without it |
| **Auth Token** | Nanoleaf | What lets MESH in. [Pairing](#nanoleaf) fills it |
| **Board Type** | GP2040-CE | What the board calls itself, for you to read |
| **COM Port** and **Baud** | Serial | Its port and speed. A blank Baud is the usual one, 115200 for WLED and ESPHome |
| **Total LEDs** | Serial | How many LEDs a frame has. If blank, MESH works it out from your lights. ESPHome takes only its exact number |
| **Send Rate** and **Brightness** | All, in Advanced mode | See [Send Rate and Brightness](#send-rate-and-brightness) |

**Test**, on a network box, checks that the controller answers, and its dot goes green or red. MESH
also checks as you open the page. **Rescan**, on a USB box, looks for the board again.

**The status line** says whether MESH can reach the controller and how many of its lights are
mapped. The enable switch goes orange if the controller is on and can't be reached. MESH can't check
one on a serial port, so the line only names the port you picked.

Above the list, **Expand All** and **Collapse All** open or fold every box. The search box finds a
controller by its name, model, address or COM port. The list beside it shows all of them, or only
the enabled, disabled, mapped or unmapped ones, with how many of each.

**More detail**

- MESH remembers a GP2040-CE by the board's own ID, so you can swap the USB ports of two of them. It
  takes the ID from a scan, as you add the board, or as it reads it on Control Panel > Encoders. It
  remembers an I-PAC Ultimate I/O in the same way, once Control Panel > Encoders has read it. The
  status line gives the ID, or a GP2040-CE's Board Number.
- If a similar board answers in place of the right one, the line goes amber and says what to do. For
  a GP2040-CE it goes red.
- While MESH drives your lights, it looks every five seconds for a board that has dropped. Its box
  shows both that and its return. MESH lights a board as it comes back and again a second later, as
  it can miss the first colours while it starts.
- MESH sets the fade a PacLED64, a Nano-LED or an I-PAC Ultimate I/O has of its own to zero each
  time it connects, as it would smear a fast animation.

### WLED

A WLED controller needs its address, which a scan fills in with a light for each segment.

![A WLED controller's settings.](manual/images/led-controllers-wled.png)

| Connection | How it works | What it suits |
|---|---|---|
| **Network** | WLED's own web address, over Wi-Fi. The default | Most strips. Each light is a WLED segment |
| **DDP** | A stream over UDP that sets every LED exactly, at any length | A long strip, or several strips on one controller |
| **E1.31** | A lighting stream, by universe | A controller another program, such as xLights, drives as well |
| **Serial** | A USB cable, with Adalight | A controller with no network |

**How many LEDs are exact on Network.** A solid colour, a wipe and a chase are exact at any length.
A pattern that gives every LED its own colour, such as a rainbow, is exact up to a number that
depends on the controller's processor. Past it, neighbouring LEDs share a colour in small blocks.

| Processor | Exact LEDs in a segment |
|---|---|
| ESP8266, or one MESH doesn't know | About 240 |
| ESP32-S2 | About 650 |
| ESP32 | About 900 |

**Control Handover** is the number of a WLED preset. MESH turns that preset on when it releases the
lights, such as after a game. Leave it blank to have the lights put back as they were. **Detect**
fills it in from the controller's own presets, taking the first with "override" in its name, or else
the first. It lists the others, so that you can type another.

MESH turns the preset on over the network. For a controller on Serial, type its IP Address while the
box is on Network, then change to Serial.

**More detail about segments**

- On Network, a light reaches its segment by its number. A light for a segment the controller
  doesn't have never shows. One shorter than its segment has a solid colour fill all of it.
- MESH reads the controller the first time it starts driving your lights, and its box names any
  light that doesn't match its segment. **Query Device**, in Edit Lights, reads it too, and offers
  to remove a light for a segment that isn't there.
- On DDP, a light starts at its own **Start**, whatever the controller's segments are.
- A segment has at most 65,535 LEDs, and Edit Lights says so if you type more.

**More detail about DDP**

- A box on Network offers **Switch to DDP** if every light has a Start and an LED Count, its Port is
  blank or 80, and the controller can take it. For that, WLED's Config > Sync Interfaces needs
  Receive UDP realtime on and Use main segment only off. A scan adds a new one on DDP under the same
  conditions.
- If one segment covers two or more LED outputs, a box on DDP, E1.31 or Serial can have a light for
  each output. A scan does that if it adds the controller on DDP, and Query Device offers it. On
  Network, each light needs a segment of its own, and Query Device says so. To make them, tick Make
  a segment for each output in WLED's Config > LED Preferences.
- Two strips joined on one output look like one strip to the controller. To find where the second
  begins, set a light's LED Count to 1 and its Start to an LED's number on DDP, then press its Test
  button. Set each strip's Start from the LED you see.

**More detail about E1.31**

| Box | What it sets | Blank | Range |
|---|---|---|---|
| **Start Universe** | The first universe the controller listens to | 1 | 1 to 63,999 |
| **DMX Address** | Where its LEDs begin in that universe | 1 | 1 to 510 |
| **Port** | The controller's E1.31 port | 5568 | |

- They must match WLED's Config > Sync Interfaces. The status line says what to set there, with the
  DMX mode, which is Multi RGB or Multi RGBW.
- Query Device reads the universe and the address, and Save Lights puts them in the box.
- A universe holds 170 RGB or 128 RGBW LEDs. WLED takes 9 universes on an ESP8266, 12 on an ESP32
  over Wi-Fi and 20 on an ESP32 with Ethernet, and LEDs past them stay dark.
- Two boxes on one controller need the same universe, address and mode.
- WLED listens on E1.31 and DDP whenever its realtime receive is on, so there is nothing to turn on
  for each game.

#### Exact LED Limit

**Mode: Advanced only.**

This sets the number of exact LEDs on Network by hand, from 50 to 900. Leave it blank and MESH goes
by the controller's processor, which suits every standard WLED. Set it only if your WLED was built
to take more. For a long strip, please use DDP instead.

**More detail**

- If the controller can't take that many, it refuses the colours. MESH then sends about 240 LEDs
  until the controller connects again, and says so in the Device Monitor. An amber line under the
  box warns of this while a number is set.
- The limit stops at 900, as that is what fits in the largest request WLED takes, which is under 16
  KB.
- These numbers, and how long WLED waits before it goes back to its own lighting, come from WLED's
  profile, `wled.json`. They can be changed there without a new MESH. The least MESH takes is a
  request of 1 KB and two LEDs. If a number is missing, out of range or listed twice, MESH uses
  WLED's own or less, and an amber line on the box names it, or says how many if there are a lot.
- That goes for the ports in the other network profiles as well, and for the shortest time between
  two updates in the LED-Wiz, Philips Hue and Home Assistant ones. The E1.31 port in WLED's profile
  and the WLED port in ESPHome's go back to their usual number with no line.

### ESPHome

An ESPHome controller needs its address, and a scan reads its lights. On Network and on the Native
API, each light shows one colour at a time. The other four connections give every LED a colour of
its own.

| Connection | What it needs in the controller's YAML |
|---|---|
| **Network** | `web_server:`. The default |
| **Native API** | `api:` |
| **Serial** | `uart:` and `adalight:`, and the `adalight` effect on the light |
| **E1.31** | `web_server:` and `e131:`, and the `e131` effect on the light |
| **E1.31 + Native API** | `api:` and `e131:`, and the `e131` effect on the light |
| **WLED UDP + Native API** | `api:` and `wled:`, and the `wled` effect on the light |

The [worked example](#167-worked-example-an-esphome-led-ring-animated-led-by-led) shows a whole YAML and
how to fill in each box.

| Box | What it sets | Blank |
|---|---|---|
| **API Encryption Key** | The base64 key from the controller's YAML, under `api:`, `encryption:`, `key:`. For a Native API connection | No key |
| **E1.31 Effect Name** | The effect's name, if your YAML renames it | E1.31 |
| **WLED Effect Name** | The same, for the `wled` effect | WLED |
| **UDP Port** | The `wled` effect's port | 21324 |
| **Control Handover** | A switch in the YAML that hands the lights to your own ESPHome automations when MESH releases them. Not on Serial | The lights go back as they were on Network and the Native API, and turn off on the others |

**A better connection.** If a scan or Query Device finds that the controller offers one, a line on
its box says so, with **Switch to** and **Dismiss**. If your YAML renames the E1.31 or WLED effect,
type its name in the box first, or MESH can't find it.

**More detail about its lights**

- MESH reads the lights over the web server, or over the Native API if the web server lists none. If
  the controller has a key, the Native API needs it in API Encryption Key. Only the web server gives
  a light's LED count, and only if the YAML has a sensor for it, named after the light and ending in
  LED Count. Otherwise the light comes in with one LED.
- A light on one of the controller's sub-devices has the sub-device's name in front, as in `Left
  Wing/Strip`. So does a Control Handover switch on one. Both work on Network and on the Native API.
  Two lights of one name on two sub-devices are then two lights. An older box with the light's name
  alone still lights it on the Native API.
- Each `wled` effect has a port of its own. If a controller has several lights with one, add an LED
  controller for each.

**More detail about connections**

- Serial has its own list of lights, by LED range, so you map them again if you change to it. MESH
  keeps the other list for when you change back.
- If a scan's web request gets no answer, the controller is added on its Native API.
- A scan sees whether the controller has a key. If one is needed and API Encryption Key is blank,
  the box has a red edge. **Switch to Native API** then asks first, as MESH can't connect until you
  type the key. **No** stays as you are, and the offer stays too.
- A light with the `e131` effect gets the offer of an E1.31 connection, with the Native API if the
  scan saw one. A light with only the `wled` effect gets WLED UDP + Native API, if MESH has seen the
  Native API or the box is already on it.

**More detail about releasing the lights**

- MESH turns the Control Handover switch on while it lights the controller. It turns it off about a
  second after it stops, or as it closes. Your YAML must act on the switch. **Detect** fills it in
  from the controller, on older ESPHome versions too, and says so if it can't connect.
- A controller with that switch, or on E1.31 or WLED UDP, may restart or drop off the network while
  MESH has it. MESH releases it once it is back, or the next time MESH starts driving your lights.
  It doesn't if it is lighting it again by then.
- As MESH closes, it writes each one it released, or couldn't, to `Logs\shutdown.log`.

### Pixelcade

This lights a Pixelcade Pulse strip through Pixelcade's own software, pixelweb. The box needs the
address of the computer that runs on, and its Port is 8080 if you leave it blank. It needs pixelweb
8.1.2 and Pulse firmware 23.12, or newer, and Pixelcade's V2 board. The marquee has its own
settings, in [Hardware Control](#217-pixelcade).

**If the box doesn't open,** it says why.

| What it says | What to do |
|---|---|
| Something is older than MESH needs | Update it in Pixelcade's Companion |
| The strip needs the V2 board | It can't be lit from a V1 board |
| The strip is turned off, or has no LEDs | Turn it on in Pixelcade's Companion |
| Pixelcade's software doesn't answer | See the reason it gives, and check the address |

**Its lights** are the zones you set up in Pixelcade's Companion. A scan reads them, and so do
**Query Device** in Edit Lights and typing an address on a box with nothing mapped yet. Each is a
run of the strip's LEDs, with a start and a count. A button comes in as a light for Map Lights to
Controls to tie. Every other part comes in as a cabinet light, such as Cabinet light Left Speaker
Ring.

**Its picture** is at the top of the panel's section in [Edit Lights](#165-edit-lights). Each part has
its own shape, a ring, a grid for a matrix or rows of 30 for a strip, and each LED shows its colour.
Click a part to find its row in the table. The parts are drawn in the order of their rows.

| Setting | Where | What it sets | Default |
|---|---|---|---|
| **First LED At** | Under each ring | Where its first LED is, in degrees clockwise from the top as you face it | 0 |
| **Counts** | Under each ring | Which way its LEDs run, **Clockwise** or **Anticlockwise** | Clockwise |
| **Effect Direction** | Under each matrix | The way MESH's own effects cross it | Left to Right |

**LED 1**, under a ring, lights its first LED for three seconds, so that you can see where it is.
With both ring settings right, MESH's effects start at the top and run clockwise.

**Left to Right** runs an effect by columns from the left as you face the matrix, each from its top.
**Top to Bottom** runs it by rows from the top, each from its left. **Right to Left** and **Bottom
to Top** are the other way. Effects that Pixelcade or DOFLinx run on the strip don't follow these
settings.

**More detail about its lights**

- A scan names a strip Pixelcade Pulse with the lowest number no LED controller has. This computer's
  comes first, and is listed once at localhost. The line under each says which computer's Pixelcade
  software lights it.
- Query Device names each zone after itself, so `left_speaker_ring` is Left Speaker Ring. It says
  which of Pixelcade's parts each is, a strip, the 5 inch or 6 inch speaker ring of 35 or 45 LEDs,
  the 8x32 or 8x8 matrix, or a button. Other sizes are named too.
- A zone you have turned off in Companion is left out. If you have no zones, MESH reads how many
  LEDs the strip has instead.
- A row that already covers a zone's first LED keeps its name.
- A matrix is drawn as a strip if its size doesn't match its LED count.
- MESH knows how a matrix is wired, by columns from the bottom right. If yours is mounted upside
  down, turn on **Flip** for it in Pixelcade's Companion. Edit Lights reads that as it opens, says
  so above the parts if it has changed, and keeps it when you press Save Lights.

**More detail about how it is lit**

- MESH sends only the LEDs that change, up to 30 times a second, or fewer if Pixelcade's software is
  slow to answer.
- As MESH starts to light the strip, it stops Pixelcade's effects on the zones it lights. The other
  zones keep theirs.
- If [**Who Lights Your Pulse Strips**](#who-lights-your-pulse-strips) is
  Pixelcade at All Times and MESH shows the marquee, each Pulse box stays off, its switch is greyed
  and a line says why. A box you add later stays off too. Another choice turns them all on again.
- Pixelcade can't report the strip's colours, so MESH can't put them back. The strip goes dark as
  MESH stops lighting it, unless MESH closes with Retain Last Colour on Shutdown on.

**More detail about the marquee's names**

- MESH sends each game under the name of Pixelcade's artwork folder for its platform, which is the
  profile's **Marquee Consoles**. An LCD marquee at an address of its own finds the artwork that way
  too.
- A platform with no folder is sent as MESH names it. If the marquee has no artwork for a game, it
  scrolls the game's name, unless No Artwork Text says otherwise.
- DemulShooter's and U-Shoot's games are sent by title and not by rom, as Pixelcade's `gun_games`
  folder names its artwork. The profile's **Marquee Titled Platforms** lists them.

### Home Assistant

**Import Lights** lists the lights in your home. Search by name, entity ID or area, tick the ones
you want and press **Add Selected**. **Select All** ticks only the lights the list shows. **Deselect
All** unticks every light, even one your search hides.

- A light with **Already mapped** beside it can't be ticked.
- A light MESH can drive directly is hidden, as that is faster and can light each LED. That goes for
  a WLED, ESPHome or Hue light, and one at the address of a controller you have added. **Show Lights
  Available Natively** shows them.

### Philips Hue

Press **Pair with Bridge**, then the round button on the bridge within 30 seconds. MESH keeps the
bridge's key, so you do this once. A bridge you reset to its factory settings needs it again.

On the **Entertainment** connection, the default, pick your **Entertainment Area**. You make one in
the Hue app, under Settings > Entertainment areas. **Refresh Areas** reads the list again after you
change it there.

MESH also keeps the certificate the bridge showed, so that no other device on your network can pose
as the bridge and read its key. A bridge you paired with an older MESH keeps the one it shows the
next time MESH connects.

### Nanoleaf

Press **Pair with Nanoleaf**, then open the device's pairing window within 30 seconds. MESH keeps
the token it gives, in **Auth Token**, and brings in the layout. If you have a token already, you
can paste it there.

- **On panels,** hold the controller's power button for 5 to 7 seconds, until its LED flashes. The
  panels flash once they are paired.
- **On Skylight and the Wi-Fi Essentials,** use Connect to API in the Nanoleaf app, under Device
  Settings.

### Send Rate and Brightness

**Mode: Advanced only.**

| Setting | What it sets | Blank | Range |
|---|---|---|---|
| **Send Rate (Hz)** | How many times a second MESH can send to this controller | The model's own rate, which the box shows | 1 to 240 |
| **Brightness (%)** | How bright this controller is beside the others | Global, so it follows Global Brightness | 1 to 100 |

MESH never sends faster than [Update Rate](#181-lighting-engine), whatever Send Rate
says.

Brightness multiplies with Global Brightness and with a game colour group's own brightness. Use it
for a board that is brighter than the rest of your panel. A test flash follows it too. It doesn't
change a board with lights that are only on or off.

**The controller's own brightness** works with these in its own way.

| Controller | What its own brightness does |
|---|---|
| GP2040-CE and Brook x RPEG | With **Use the board's own brightness as MESH's 100%** on, MESH's colours multiply with it. Off by default |
| Home Assistant, and ESPHome on Native API alone | With **Use each light's brightness for MESH's colours** on, MESH dims each light's colours by the brightness it had as MESH connected. Off by default |
| ESPHome on Network | MESH's colours replace it. Please use the Native API to keep it |
| WLED | It dims MESH's colours. With Force max brightness on in WLED's Sync settings, it doesn't on DDP, E1.31 or Serial |
| Pixelcade | It always dims MESH's colours |
| Nanoleaf | MESH doesn't change it |

**More detail**

- A Brightness of 0 is the same as blank. It doesn't turn the controller off.
- A model with no rate of its own says No limit.
- The board's own brightness doesn't change a GP2040-CE's reactive LEDs.
- With Use each light's brightness for MESH's colours on, MESH keeps to the level each light had
  until MESH restarts. It doesn't follow a change you make meanwhile, as every colour it sends
  replaces the light's brightness.
- A light you add while MESH is connected gets its level the next time MESH connects. If MESH lights
  it before then, it has none until MESH restarts. A Home Assistant light that was off as MESH
  connected has none either. A light with no level shows MESH's colours at full strength.
- On its Native API, MESH sets an ESPHome light's brightness back as your lights go idle after a
  game, before it turns the Control Handover switch off. It does so again as it disconnects, with
  the brightness switch on or off.

### Lowest supported firmware

If a board has older firmware than MESH supports, or a port too old to report it, an amber line on
its box says so. Please update it with its manufacturer's own software. The Brook x RPEG Arcade
needs V1.1.26.

MESH reads the firmware as you add the board, and each time you open its box on Control Panel >
Encoders. Open it there after an update to clear the line. The number is `Lowest_Supported_Firmware`
in the board's model.

## 16.4 Lights put back

If a controller can say how its lights were, MESH reads each one before it first lights it. It puts
it back that way a second after it stops lighting it, and as it closes.

| Controller | What it goes back to |
|---|---|
| WLED on Network, Philips Hue, Nanoleaf panels, and ESPHome on Network or its Native API | Its own power, colour, brightness and effect. A WLED playlist starts again |
| WLED on any connection, or ESPHome on any but Serial, with a **Control Handover** | What you set there |
| Home Assistant | As they were, from a scene MESH makes there and removes afterwards |
| WLED on DDP, E1.31 or Serial | Its own lighting, 2.5 seconds after MESH stops |
| ESPHome on E1.31 or WLED UDP | Off, or what its Control Handover switch does |
| GP2040-CE and Brook x RPEG | Their own lighting |
| Pixelcade, and the other USB boards | Off |
| Any other, such as a serial strip | Lighting of its own, if it has any |

**Retain Last Colour on Shutdown**, in [Lighting Settings](#182-startup--shutdown),
leaves your lights as MESH last set them when it closes. It is off by default. A Control Handover
still runs. A GP2040-CE, a Brook x RPEG and WLED on DDP, E1.31 or Serial go back to their own
lighting, and an ESPHome light on E1.31 or WLED UDP turns off.

If MESH is ended from Task Manager, crashes or loses power, your lights stay as they were at that
moment, but an ESPHome light on WLED UDP goes dark. MESH keeps what it read only while it runs, so
it can't put them back later. A GP2040-CE, and WLED on DDP, E1.31 or Serial, go back to their own
lighting whether MESH closes or stops.

`Logs\light-restore.log` lists each light MESH read and put back in this session.

**More detail about WLED**

- For one colour, MESH sets a WLED segment to the Solid effect. For a pattern, a fill bar or a
  gradient it freezes the segment, which ends a playlist. The segment then gets its own effect
  again, unfrozen, even if you had frozen it yourself in WLED.
- A controller with little memory gets its lights back in several requests. One that falls behind is
  sent only the newest colours, so that it catches up.
- On DDP, E1.31, Serial and Art-Net, MESH sends each light again every second, even for a still
  colour, to stay within WLED's own realtime timeout. Please leave that at its usual 2.5 seconds,
  over Art-Net too. Under about 1.2 seconds, the lights drop out between two sends. ESPHome on E1.31
  has no such limit.
- If you light a WLED controller from the Device Test Command Console, MESH puts it back as that
  window closes, even with a Control Handover. If MESH is lighting it by then, or the window is
  still open as MESH disconnects, it is put back at the end.

**More detail about the others**

- On its web server, an ESPHome light with separate warm and cool whites gets back everything but
  those two, as the web server takes no values for them.
- On its Native API, MESH reads an ESPHome light once, as it first connects. A change you make
  between games isn't what it goes back to.
- A Hue Entertainment area and a Nanoleaf stream are put back as MESH disconnects, after the stream
  ends.
- A Nanoleaf effect that the panels give no name for can't be put back, and Nanoleaf Essentials
  can't be read.

## 16.5 Edit Lights

**Edit Lights**, on a controller's box, opens the window that says what each of its lights is.

1. Press **Query Device**, if the controller can say what it has. Otherwise, add a light with one of
   the + Add buttons.
2. Give each light a name in **Light Description**. Check its **Type**, or on a board with pins its
   **Wiring**.
3. Say which **Control** it is on. To have [Map Lights to Controls](#map-lights-to-controls) do that
   for you, press **Save Lights** first, as it closes this window.
4. Press **Save Lights**.

![Edit Lights for a GP2040-CE lighting Player 1's buttons.](manual/images/edit-lights.png)

### The window

It has up to three parts, each with a switch at the top. At least one always shows. Drag the handle
between two to share the height.

| Part | What it shows | When it opens |
|---|---|---|
| **Show Pin Map** | The board's pins, on a board that has them | On |
| **Show Panel** | A picture of your panel, with a Pulse strip's parts above it | On, but off for a board with a pin map |
| **Show Table** | A row for each light | On |

| Button | What it does |
|---|---|
| **Query Device** | Reads what the controller has, such as its lights in order, their controls or a WLED controller's segments and outputs. For Home Assistant, use **Import Lights** in its box instead |
| **Identify Lights** | Flashes each light in turn, from the row you have selected, so that you can see which is which. **Stop Identifying** ends it |
| **Map Lights to Controls** | Closes this window and opens [the walk](#map-lights-to-controls). Save your lights first |
| **Preview Colours** | Shows a game's colours on your real panel. **As** shows if your MAME and RetroArch remaps differ for the game, and picks which to show |
| **Fill Remaining Buttons** | Gives each player's lights that have a name and no control to that player's buttons with no light on this controller, in order. It skips the buttons you have said have no LED, and lights that react to Any Player |
| **Control Labels** | Sets how the controls are named |
| **Compact View** | Makes the rows smaller. Off by default |

**More detail**

- **The height of each part.** The pin map and the panel fit again as you resize the window, and the
  table keeps at least two rows in view where there is room for them. Once you drag a handle between
  them, they keep the heights you gave them for as long as the window has room.
- **A Pulse strip's parts.** The panel's part opens tall enough for them and the first row of
  players, if there is room.
- **The picture's zoom.** Use the bar above it, or Ctrl with the mouse wheel, plus or minus. Ctrl+0
  is full size. Drag the picture's background to move it. It fits the width until you zoom, but is
  never larger than full size, and **Zoom to Fit** has it fit again. **More below** and **More
  above** take you to the next or last player's row, or part of a Pulse strip.
- **The order of the rows.** Type a place in **Order** and press Enter, drag the row by its handle,
  or use its arrows. On a Brook x RPEG, or a strip other than a Pulse, the column is **Wiring
  Order**.
- **Resequence Positions**, for a strip or a Brook x RPEG, numbers the lights again from 0 in the
  order of the rows. Each port of a Brook x RPEG starts from 0. A Pulse strip doesn't have it, as
  each part keeps its own LEDs.
- On a Brook x RPEG, Query Device also removes lights the board no longer has. ESPHome on Serial has
  no Query Device.
- If **My cabinet has a control panel** is off on the Control Panel tab, the panel picture, Control
  and Map Lights to Controls don't show.

### Lights and their types

A light's type says which colours it has.

- **On a board with pins,** set it in **Wiring**, which is also the order the light's colours are
  wired in, such as RGB or GRB.
- **On WLED, Home Assistant, Hue over Network, and ESPHome over anything but Serial,** check it in
  **Type**.
- **Any other controller** has neither.

| Type | Its channels |
|---|---|
| **RGB** | Red, green and blue |
| **RGBW** | Red, green, blue and white |
| **CCT** | Warm white (WW) and cool white (CW) |
| **RGBCCT** | All five |
| **Single** | One, with a brightness and no colour |

**On a pin map,** left-click a pin with nothing on it to add a light. On a board with colours, it
takes as many pins as **Group Default** says, in that order. With **Use RGB for New Lights** off, it
takes one. **+ Add Light** follows that switch too, which is on as the window opens.

Right-click a pin to flash it, or the whole of the light it is part of, on the real board for about
three seconds. Middle-click removes its light.

![A PacLED64's pin map in Edit Lights.](manual/images/edit-lights-pins.png)

**More detail**

- On an I-PAC Ultimate I/O the pins count down each column of three banks, so an RGB light is one
  column. From pin 49 on, a new light's colours are in the opposite order, BGR for RGB and BGRW for
  RGBW, as the board's second header is wired that way.
- A light keeps the [effect](#effect-stack) you gave it, and its game overrides,
  when you rename it. That is so even if two lights swap names.

### Control and Reacts To

| Column | What it says |
|---|---|
| **Control** | The control the light is on, such as Player 1's Button 1 or Escape. Game colours go by this |
| **Reacts To** | Which player's [game events](#game-events) the light follows, one player's or **Any Player** |

Type any part of a name in Control to search. Which controls it offers depends on Reacts To.

| Reacts To | What Control offers |
|---|---|
| A player | That player's controls, then the admin controls |
| Any Player | The admin controls, then each player's trackball, spinner, roller, rotary joystick and extra buttons |

**Changing Reacts To** from one player to another moves the control as well, so Player 1's Button 3
becomes Player 2's.

**Set All**, above the column, does the same for every light at once. It asks first if they don't
all have the same choice.

**On a Brook x RPEG** each light also has a **Port**, the player port it is wired to and where MESH
sends its colour. Control goes by the Port there, not by Reacts To, and changing the Port moves the
control. The buttons on a spare port can then be admin controls that react to any player.

**More detail**

- If you have declared a player's panel, its controls come first in the list. Those with no LED are
  under a heading of their own, then everything else. You can still give one of those a light, and
  it counts as lit while it has one.
- A control you saved earlier that the list wouldn't offer now stays under Saved Pairing until you
  change it.
- On a Brook x RPEG, a light reacts to its port's player until you pick something else. Extra 1,
  Extra 2 and Extra 3 (Guide) react to any player.
- **LED Colour Order**, on a Brook x RPEG, is the order its LEDs take their colours in. RGB is the
  default.

### Testing a light

| What you do | What happens |
|---|---|
| Press **Test** on a row | That light flashes |
| Click a button on the picture with a row selected | That light goes on that button. If it reacted to Any Player, it now reacts to that button's player |
| Click a button with no row selected | The light on that button flashes. If it has several, they flash one after another |

A flash is about three seconds, with the controller's other lights dark. On a Brook x RPEG, only
that port's other lights go dark.

Pressing Test, or anything else in a row, selects that row for good. To flash lights from the
picture, open the window again and touch no row first.

**More detail**

- If you press another test before the first has ended, it takes over, and the idle look doesn't
  show in between. A right-click on a pin and Identify Lights wait for you to press them again.
- Tests don't run during Identify Lights. Closing or saving the window ends a flash.
- A Brook x RPEG that MESH isn't lighting goes back to its own saved settings about two seconds
  after the last flash. If it has changes you haven't saved on Control Panel > Encoders, MESH leaves
  it alone, as they would be lost. It goes back once you save them, or as MESH next stops lighting
  or closes.
- While Control Panel > Encoders or the Setup Wizard's Configure Board window is open, a board goes
  back once both are closed, if MESH isn't lighting it by then.

### Saving

**Save Lights** saves the lights. If some have a problem, it lists them and asks first. **Yes**
saves anyway. MESH doesn't light the rows with a problem, and doesn't keep a row with a number it
can't read. **No** stays in the window.

It is greyed while two rows have the same light name. If you close the window with unsaved changes,
it asks first. **Yes** closes it without saving, and **No** keeps it open.

### Lights with whites

A game or an effect gives every light a colour. A light with whites shows it as near as it can.

| Type | How it shows a colour |
|---|---|
| RGBW | The white part of the colour goes on its white LED |
| CCT | The nearest white by warmth, shared between its two whites, at the colour's brightness |
| RGBCCT | Both |
| Single | The colour's brightness alone |

Query Device and Import Lights read each light's Type, on the controllers that have one ([Lights and
their types](#lights-and-their-types)). Change it if a controller got it wrong. Your own choice
stays at the next Query Device, unless it is RGB.

**For a WLED strip with whites,** set WLED too. Under Config > LED & Hardware, set each output's
Auto-calculate W channel from RGB to None or Dual. Otherwise WLED replaces the white MESH sends.

**More detail**

- MESH's pictures show a CCT light as the white it will light, and a Single light as white, or grey
  for a dim colour. If a control has one of those, the Game Colours picker shows it beside the
  colour, under On Light.
- ESPHome's web server gives only the mode a light is in at that moment. WLED says RGB for a segment
  if it works out the white itself. Check the Type of either.
- A light you imported with an older MESH stays RGB until you query it again or change it. A Home
  Assistant light can be changed, or removed and imported again.
- A CCT light on Hue, ESPHome or Home Assistant is sent a brightness and a colour temperature.
- On DDP, an RGBW or RGBCCT light gets four channels an LED, and the rest get three.
- On E1.31, WLED reads every LED the same way. If one segment is RGBW or RGBCCT, the whole
  controller gets four channels an LED, and its DMX mode must be Multi RGBW.
- An RGBW or RGBCCT light on ESPHome's E1.31 needs `channels: RGBW` in its `e131` effect.
- On Network, WLED also gets the warmth of a CCT or RGBCCT segment, as one colour temperature for
  all of it. WLED's own CCT blending decides how a neutral white lights both whites.

## 16.6 Comparing the controllers

A dash is a value that depends on your own setup, or one that isn't known.

| Column | What it says |
|---|---|
| **Connections** | How MESH can reach it |
| **Send rate** | How many times a second MESH sends to it, unless you change its Send Rate or Update Rate is lower |
| **Lights** | How many channels the board has. For WLED, it is the most LEDs in a segment that are each exact on Network |
| **Colour** | Whether each LED has its own colour, each light has one, or a light is only on or off |
| **Brightness** | How many steps of brightness each light has |
| **Live-mode timeout** | How long it waits after MESH stops before it goes back to its own lighting |
| **Fade added** | The fade it puts on each change MESH sends |
| **Lowest firmware** | The oldest firmware MESH supports |
| **Keeps its own lighting** | Whether it goes back to lighting of its own when MESH releases it, or stays dark |
| **Also an encoder** | Whether it also reads your panel's buttons |

| Controller | Connections | Send rate (Hz) | Lights | Colour | Brightness | Live-mode timeout | Fade added | Lowest firmware | Keeps its own lighting | Also an encoder |
|---|---|---|---|---|---|---|---|---|---|---|
| Adalight Generic (Arduino / FastLED sketch) | Serial | 60 | — | per LED | — | — | — | — | — | no |
| Art-Net DMX Node (any manufacturer) | Network | 44 | 512 | colour | 256 | — | — | — | — | no |
| ESPHome Generic (ESP32/ESP8266) | Network, Native API, Serial, E1.31, E1.31 + Native API, WLED UDP + Native API | 40 (60 over E1.31, 60 over E1.31 + Native API, 60 over WLED UDP + Native API) | — | per LED | — | — | none | — | yes | no |
| GP2040-CE GP2040-CE (HLP) | HID | 60 | — | colour | — | — | none | — | yes | yes |
| Groovy Game Gear LED-Wiz | HID | 50 | 32 | colour | 49 | — | none | — | no | no |
| Groovy Game Gear LED-Wiz+GP | HID | 50 | 16 | colour | 49 | — | none | — | no | no |
| Home Assistant Light Entities (Zigbee / Matter / Wi-Fi) | Network | 5 | — | colour | — | — | none | — | yes | no |
| Nanoleaf Light Panels / Shapes / Canvas / Lines / Elements | Network, Streaming | 10 | — | colour | — | — | 100 ms | — | yes | no |
| Nanoleaf Matter WiFi Essentials (Lightstrip / String Lights / Rope / Floor Lamp) | Streaming | 10 | — | per LED | — | — | 100 ms | — | yes | no |
| Philips Hue Bridge | Entertainment, Network | 25 (10 over Network) | — | colour | — | — | — | — | yes | no |
| Pixelcade Pulse | Network | 30 | — | per LED | — | — | none | — | — | no |
| Pinscape Controller (KL25Z) | HID | 60 | 128 | colour | 256 | — | none | — | no | yes |
| RPEG Electronics Brook x RPEG Arcade | HID | 60 | — | colour | 256 | — | none | V1.1.26 | yes | yes |
| Ultimarc Blue-HID | HID | 60 | 16 | on / off | 2 | — | none | — | no | no |
| Ultimarc I-PAC Ultimate I/O | HID | 60 | 96 | colour | 256 | — | none | — | no | yes |
| Ultimarc Nano-LED | HID | 60 | 60 | colour | 256 | — | none | — | no | no |
| Ultimarc PacDrive | HID | 60 | 16 | on / off | 2 | — | none | — | no | no |
| Ultimarc PacLED64 | HID | 60 | 64 | colour | 256 | — | none | — | no | no |
| Ultimarc U-HID | HID | 60 | 16 | on / off | 2 | — | none | — | no | yes |
| WLED Generic (ESP32/ESP8266) | Network, Serial, DDP, E1.31 | 40 | up to 900 LEDs | per LED | — | 2500 ms | none | — | yes | no |

## 16.7 Worked example: an ESPHome LED ring, animated LED by LED

This is an ESPHome controller with a ring of 16 LEDs, which already runs effects from its own
automations. Three additions to its YAML let MESH light each LED, and nothing already there changes.

```yaml
e131:                                # 1. the listener (UDP 5568), a top-level block of its own

web_server:                          # MESH arms the effect over this, or over api:
  port: 80

switch:
  - platform: template
    name: "PC LED Override"          # the box's Control Handover switch
    id: pc_override
    optimistic: true
    on_turn_off:                     # when MESH releases it, let the node's own logic paint again
      - globals.set:
          id: current_priority
          value: '0'
      - script.execute: evaluate_led_state

light:
  - platform: esp32_rmt_led_strip
    pin: GPIO10
    num_leds: 16
    chipset: WS2812
    channel_colors: GRB
    name: "Arcade Ring Light"
    id: arcade_ring
    effects:
      - e131:                        # 2. the effect MESH selects when it takes the light
          universe: 1
          channels: RGB              # RGBW for a light typed RGBW or RGBCCT in Edit Lights
      # ... the node's own effects stay listed here as they were

sensor:
  - platform: template               # 3. optional: Query Device reads this as the ring's size
    name: "Arcade Ring Light LED Count"
    lambda: 'return 16.0;'
    update_interval: 60s
```

The sensor's name is the light's name followed by `LED Count`, which is how MESH matches the two. A
fixed number is simplest. To have it follow the light's `num_leds`, return
`((light::AddressableLight *) id(arcade_ring).get_output())->size()` instead.

A second strip, or a partition, needs an `e131` effect of its own, with its own universe. A universe
holds 170 RGB LEDs or 128 RGBW ones, and a longer light carries on into the next ones.

Then, on the controller's box in MESH:

1. Set the connection to **E1.31**, or to **E1.31 + Native API** with your key in API Encryption
   Key. Leave **Port** as the port of the web server, 80, or of the Native API, 6053. MESH always
   sends the colours to UDP port 5568.
2. Leave **E1.31 Effect Name** blank, unless your YAML gives the effect a `name:`.
3. Press **Detect**, which sets **Control Handover** to your override switch. Your own automations
   then stand aside while MESH has the light.
4. Open **Edit Lights** and press **Query Device**. The ring comes in as one row, with its **LED
   Count** from the sensor. If you have no sensor or no `web_server:`, type 16.
5. Set **Universe** to the one in your YAML, give the light its name and its control, and press
   **Save Lights**.

When MESH releases the ring, it picks the effect `None`, turns the light off and turns the override
switch off. The switch's `on_turn_off` is what starts your own lighting again.

### The same ring over WLED UDP

**WLED UDP + Native API** is another way to do it, with a port in place of universes. E1.31 is the
better one if your controller has several lights.

1. Add a `wled:` block at the top level of your YAML, and `- wled:` under the light's `effects:`.
   The controller must be built on the Arduino framework, which isn't an ESP32's default.
2. Set the connection to **WLED UDP + Native API**, with your key in API Encryption Key.
3. Leave **WLED Effect Name** and **UDP Port** blank, unless your YAML names them. The port is 21324
   if it doesn't.

**More detail**

- A box on this connection lights one light, its first row. For a second light, give its effect
  another `port:` and add a box for it.
- An RGB light goes in frames of 489 LEDs. An RGBW one goes in a single frame, so it can have 367
  LEDs at most.
- MESH releases the light as it does on E1.31. If MESH ends without doing that, the light goes dark
  by itself three seconds later.

### Smooth animation on an ESPHome controller

**If an animation stutters,** turn off Wi-Fi power saving, which ESPHome has on by default for an
ESP32 and an RP2040. Your router then holds what MESH sends and passes it on in bursts. MESH times a
few replies each time it connects. If they are slow or uneven, it says so on the box and in the
Device Monitor.

```yaml
wifi:
  power_save_mode: none
```

**If a dim animation moves in steps,** try a lower `gamma_correct` on the light. A fade then looks
less even. It is 2.8 by default, and is worked out after the brightness, so few levels are left when
a light is dim. It is the same whether you dim it in MESH or on the controller.

**More detail**

- An animation moves up to 60 times a second on E1.31, and every 50 ms on Network and the Native
  API.
- MESH sends each colour as an instant change, so the light's `default_transition_length`, 1 second
  by default, never slows an animation.

---

# 17. Effect Stacks

**Mode: Basic and Advanced. The Game Events button at the top right is Advanced only.**

Lighting > Effect Stacks sets what your lights do while a game runs, such as flashing as you fire or
draining with your ammo. You pick a game, or a default that many games share, then give its lights
an effect.

![Lighting > Effect Stacks.](manual/images/effect-stacks.png)

An **effect** is a named list of [game events](#game-events), in order of
priority. Each event has its own colour, style and timing. The highest event with something to show
is what the light shows. An effect often ends in a resting look, which is the game's colour for that
control or a [standby](#standby) colour or animation. With neither, the light is
off while nothing happens.

**A control with a game colour shows that colour alone,** unless you change one setting. By default
the colour stays on top, so no event shows on it. To have flashes and other events play over it, set
Game Colour Position to **Under Effect Stacks** on [Lighting >
Settings](#185-game-colours). Guns, and lights the game gives no colour, play their
events either way.

| Part of the page | What it is for |
|---|---|
| [Platform and Game](#171-platform-and-game) | Pick the game or default to change |
| [The effects list](#172-the-effects-list), on the left | Every effect, to make, copy, change or delete |
| [The lights](#174-the-lights), on the right | Which effect each light runs |
| [The Lighting Effect Stack Editor](#176-the-lighting-effect-stack-editor) | Opens as you make or change an effect |

At the top right, **Game Controls & Colours ▸** opens [the page where you paint each control's
colour](#11-game-controls--colours), on the game or platform picked here. **Game Events ▸** opens
Games > Game Events, where each event's commands are set.

## 17.1 Platform and Game

These pick what you are changing. Type any part of a name to narrow either list.

| To change | Platform | Game |
|---|---|---|
| Every game | All Platforms (In-Game Default) | Greyed |
| Every game on one platform | The platform, such as MAME | All Games (MAME Default) |
| One game | Its platform | The game, such as "Galaga (galaga)" |

A light uses the most particular one it has. The game's comes first, then its platform's default,
then the In-Game Default.

What your lights show while nothing runs is set under Idle Lights on [Lighting >
Settings](#idle-animation).

**More detail**

- **How many overrides each has.** An effect set for a game or a platform is an override. The open
  Platform list says how many each platform and its games hold, and the Game list says how many each
  game has. In the Game list, games with overrides come first, under With Overrides, then the rest
  under Other Games.
- **If a switch leaves your changes unused,** a note over the lights says so, with a link to the
  switch. In-Game Default is the switch for the two defaults, and Per-Game Overrides for a game
  ([During Play](#184-during-play)).
- **The same game on two platforms.** An override belongs to a game on one platform. If another
  platform has a game of the same ROM name, it isn't changed.
- **Which games a platform lists.** It lists those it has colours for, those MESH has recorded as
  you played, and any you have given an override. A platform with no known games isn't listed,
  unless you have given it a default.

### A platform's own default

A platform's own default, such as MAME Default, is what its games play if they have no override. It
runs only while In-Game Default is on. Off, its entry is dimmed, and you can still change it.

It also plays as you browse. This is while your [frontend](#frontends) has a
platform highlighted, as on BigBox's platform wheel. Each light with an effect in that platform's
default plays it in place of its idle look, even if one idle animation plays on every light. The
other lights keep theirs. It needs Idle Animation on, never plays over attract or once the frontend
has closed, and ends as you highlight a game. The Default (Games Missing Colours) row on Game
Controls & Colours does the same for colours.

## 17.2 The effects list

This holds every effect by name. Each says Official or Custom, and where it is used, such as "3
lights, 2 games". The tooltip gives its whole name, what it does and those places. Type in the box
above the list to narrow it.

| Button | What it does |
|---|---|
| **+ New** | Makes an effect from scratch |
| **Duplicate** | Opens the editor on a copy of the one picked, with Copy after its name |
| **Edit** | Opens the one picked in the editor. A double click does too |
| **Delete**, the red bin | Deletes one of your own effects, after asking. The lights running it go back to what they would run without it |

A new effect or a copy is on no light until you assign it.

**More detail**

- **Delete is greyed** for an official effect, and for your own copy of one. To give up that copy,
  use Use Official in the editor ([Show Official](#show-official-2)).
- **Hide Effect Stacks**, above the list, gives the lights the whole page. You can also drag the
  handle beside the list to change its width. MESH keeps both.
- **Refresh List** reads your lights and effects again, such as after you edit their files. It keeps
  your unsaved changes.

## 17.3 The effects MESH ships

MESH ships sixteen effects, marked Official.

| Effect | What it does |
|---|---|
| Default Controls, Default Start Button, Default Admin, Default Other, Default Pixelcade Pulse | What a light runs until you give it another ([The built-in defaults](#the-built-in-defaults)) |
| Idle (Rainbow Wave) | A slow rainbow across every light. It is what Idle Lights start on |
| Classic Flashes | A plain flash for a death, a hit, a rumble, a shot, a reload and a health pickup, each in its own colour, over the game's colour. It suits a quieter panel or wired lamps |
| Game Colour Only | The game's colours, with no events |
| Lightgun Cabinet | For the panel and marquee lights of a gun cabinet. It rests on white |
| Racing Cabinet | For a driving cabinet. It rests on the game's colour |
| Ammo Bar (Fill + Gradient), Life Bar (Fill + Gradient) | A strip, or a run of channels, that fills like a gauge |
| Ammo Gauge, Life Gauge | One light that dims with the value |
| Lamp Colour, Button Colour | A game's own colour lamps ([Channel Mix](#179-channel-mix)) |

Two of them play these events.

| Event | Lightgun Cabinet | Racing Cabinet |
|---|---|---|
| A shot | A Flare that cools to amber | |
| A reload | A blue Sweep | |
| The magazine going empty | Three orange Pulses, then red until the reload | |
| A hit | Two red Pulses | |
| A death | A red Ripple on black | |
| A win | | Three gold Glows |
| A checkpoint | | A cyan Sweep |
| The brake, rev-limit and race-leader lamps | | Lit while the game holds them on |

### The built-in defaults

A light you haven't given an effect runs one of five built-in defaults. MESH picks it by what the
light is. All five ship as editable effects.

| Default | For | At rest |
|---|---|---|
| Default Start Button | A player's start button | The game's colour. If it has none, or events play over it, it lights as the game's own start lamp does, in its attract mode too |
| Default Controls | Any other player control | The game's colour |
| Default Admin | An Admin Control | White |
| Default Other | A light with no control | White |
| Default Pixelcade Pulse | A light on a Pixelcade Pulse with no control | Off |

The five play each event below on its own player's lights. The events that happen often are short,
and the rare ones are large.

| Event | What plays |
|---|---|
| A death | Two red Ripples out from the middle of the player's controls, 0.9 seconds each, on black |
| A hit | Two red Pulses on every light at once |
| A rumble | Four purple Pulses, some lights on as others go dark |
| A shot | A Flare out from the middle, from warm white to amber and ember red, 200 ms |
| A reload | Two blue Sweeps in to the middle, 350 ms each |
| The magazine going empty | Three orange Pulses on every light at once |
| A health pickup | A green Glow rising up the panel, 1 second |
| A coin | On the start button, three gold Pulses. On the lights of the last three defaults, a gold Sparkle, each light twinkling once. Both are on black. Default Controls plays nothing |

**More detail**

- **Direction.** A shot, a reload and a health pickup travel their own way, whatever Lighting Travel
  Direction is. A rumble follows it. If every light sits at one height, a health pickup crosses from
  left to right instead.
- **What shows beneath.** A coin and a death play on black. The others play over the light's resting
  look.
- **If an event happens again while it plays,** it starts again. Two are different. Each shot starts
  another Flare over the ones still going, so a machine gun sends out one after another. A rumble
  plays to its end first, so it keeps shaking.
- **On a light that is only on or off,** with no effect of its own, the default holds the lamp on
  and off with the animation. A Pulse blinks it, and a Ripple lights each lamp as it passes. Default
  Admin and Default Other rest off there, so the lamp isn't lit all the time. If you pick the same
  default by name, it plays as on any other light.
- **You can edit all five.** That gives you a copy of your own to assign. A light with no effect of
  its own keeps the built-in one.

## 17.4 The lights

Your lights are listed on the right, grouped by [LED controller](#led-controller).
A heading for each shows its model, players, number of lights and status. Click the status to open
that LED controller's own page, or anywhere else on the heading to open or fold it, or use **Expand
All** and **Collapse All**. They start folded. The lights on your guns are under Player Guns
(onboard LEDs).

| Column | What it shows |
|---|---|
| The tick box | Whether Assign includes the light |
| **Light** | Its name |
| **Control** | The control it is on, in the words picked under Control Labels at the top right, such as P1 · Button 1. An Admin Control has no player, such as Escape |
| **Effect** | The effect it runs. Pick another here to change this light alone |
| **Standby** | What it rests on while no event plays |
| The pencil, **Edit Effect** | Opens that effect in the editor. On a light with a built-in default, it starts a new effect from it, for that light alone |
| The bulb, **Test** | Plays the effect on the light ([Test](#test)) |

**What Effect says when it isn't an effect's name alone**

| It reads | What it means |
|---|---|
| (Default · Default Controls) | In the In-Game Default, it runs this built-in default |
| (Inherit · MAME Default · Pulse) | It runs this effect, from the default named |
| (Inherit · In-Game Default Off · Dark) | A switch on Lighting > Settings leaves it dark |
| (Missing · effect_name) | The effect you picked can't be read. It shows the effect's file name, and the light runs what it would without it |

**What Standby says**

| It reads | What it means |
|---|---|
| A style, a colour and a time | The effect's own Standby event |
| Game Colours | The game's colour for that control, set on Game Controls & Colours |
| Off | Nothing, as on Default Pixelcade Pulse |
| Gun profile | A gun with no effect picked rests as its gun profile says |
| Dark | A switch on Lighting > Settings leaves the light dark |

**More detail**

- **On a narrow window,** the control is on a second line under the light's name, and Standby has no
  column. The tooltip on Effect always says it.
- **Idle Lights** on Lighting > Settings uses the same table. Standby can also read Global with an
  animation's name there, while one idle animation plays on every light.
- **To change every light running one of your own effects,** edit it. If it is used in other places
  too, press Change Everywhere, as the main save button changes only the place you came from
  ([Saving an effect](#saving-an-effect)).

### Assign and overrides

To give several lights one effect:

1. Pick the effect in the list on the left.
2. Open a group and tick the lights. The tick in the table's heading ticks or clears every light, in
   folded groups too.
3. Press **Assign**. The button names the effect and how many lights get it, such as Assign Pulse
   White to 6 Lights. If the name is cut short, point at the button to read it whole.
4. Press **Save Changes**.

In a game or a platform's default, a light with an effect of its own there has an **Override**
label. The red bin beside it, **Remove**, gives the light back what it would run without it, once
you press Save Changes.

**Remove All Overrides** removes every one in the game or default picked, and its name says which.
It asks first, and saves at once. Your unsaved picks there go too. A narrow table leaves out the
Override label, but not the red bin.

### Test

A light's **Test** plays its effect on the real light, with your unsaved changes. The other lights
on that LED controller go dark meanwhile. It plays without a game's colours, so it can show events
that a game's colour would cover. It has two parts.

1. Each event that isn't in the short game, in the effect's order.
2. A short game of a start lamp, the gauges filling, a shot, the magazine going empty, a reload, a
   hit, a health pickup and a death.

In the first part, each kind of event plays in its own way.

| Event | What Test plays |
|---|---|
| A lamp the game holds on | It lights, then goes dark |
| A Gauge or a Clip | It fills, then empties |
| A Gauge Lamp | Half its lamps, then all of them. It plays nothing with a Max Value above 64 |
| Any other | It plays once, for as long as it lasts |

A Channel Mix plays last. It shows its red, then all three colours together, then none.

## 17.5 Saving your changes

What you pick changes only the game or default you have picked. A dot marks each light you have
changed, and its tooltip says the change isn't saved yet. The foot of the page counts them.

- **Save Changes** saves them.
- **Revert Changes** puts back what was saved, after asking.

If you move to another game, default or page with unsaved changes, MESH asks first, and so does the
Game Controls & Colours button. **Save Changes** saves them and goes on, **Discard Changes** drops
them and goes on, and **Cancel** stays where you are. If you close MESH, it asks once about every
editor together, and can't save them for you ([What a close
asks](#what-a-close-asks)).

## 17.6 The Lighting Effect Stack Editor

This makes or changes one effect, and says under its heading where it is used. One opens at a time,
so close it before you edit another.

![The Lighting Effect Stack Editor open on Racing Cabinet.](manual/images/effect-stack-editor.png)

### The events

Each event has a line of its own. **+ Add Event** adds one, and each event can be in an effect once.

| Field | What it is |
|---|---|
| **Priority** | Its place, 1 being the highest. Type a place and press Enter, drag the handle, or use the arrows to move it one place |
| **Event** | What it answers to, such as Recoil or Game Colour. Its LED_ name is in the tooltip |
| **Kind** | What it does, in the table below |
| **Colour**, **Preview**, **Hex** | Its colour, by name, by the colour square or as a hex code |
| **Test** | Plays the event on your lights ([Test in the editor](#test-in-the-editor)) |
| **Remove Event**, the red bin | Takes the event out |

Below that line are the fields for its kind.

| Kind | What it does | Its fields |
|---|---|---|
| **Flash** | Flashes as it fires | Fade In, Fade Out, Crossfade and Hold |
| **Animation** | Plays an animation as it fires | See [Animation events](#177-animation-events) |
| **Gauge** | Follows a value in the game, such as ammo ([Gauges](#178-gauges)) | Min Colour, Mid Colour, Style and Max Value |
| **Lit While On** | Stays lit while something is true, such as a lamp the game has on | None of its own |
| **Colour Mix** | Makes a colour from three game values ([Channel Mix](#179-channel-mix)) | Red Field, Green Field, Blue Field and Max Value |
| **Background** | Shows beneath the other events | Style and Cycle Duration |

A Flash, an Animation and a Lit While On also have a **Pixelcade** line ([Pixelcade](#pixelcade-2)).

**A Flash's fields**

| Field | What it sets | When blank |
|---|---|---|
| **Fade In** | How long it takes to come on | 0 ms |
| **Fade Out** | How long it takes to go | The event's own length |
| **Crossfade** | How long the resting colour takes to come back | 200 ms |
| **Hold** | How long the light stays dark before its resting colour returns | 150 ms |

Crossfade and Hold do something only with Flashes Fade to What Is Beneath off on [Lighting >
Settings](#185-game-colours). It is on by default, so a flash fades straight to what
is beneath it.

**More detail**

- **Finding an event.** Type part of its name, its kind or what it does, so health finds Life. The
  other lists narrow as you type too.
- **Where Colour is greyed.** Colour Mix and Game Colour take theirs from the game. Colour Cycle,
  Fire, Police, Rainbow, Rainbow Wave and every animation file use their own, as an animation or as
  a Background's Style. The field says which. Game Colour's Preview plays its style in white.
- **Moving Game Colour.** Its place is fixed unless Game Colour Position is Set By Each Effect. The
  editor says so, with a **Game Colours ▸** button to the setting. A gun's own light always uses the
  place in the effect.
- **A Background's Style** is Static, one of MESH's 18 styles or an animation file. The list marks
  each file official or custom. **+ New** makes an animation from a pattern, and the event uses it
  once you save. **Edit** opens an animation file, an official one as a copy of yours. It is greyed
  on a built-in style. Cycle Duration is greyed on Static. On a Standby event, it is 4000 ms when
  blank.
- **A Standby event with no colour picked** is black on Static. On another style that takes a
  colour, it uses the one Idle Animation has for that style, such as Meteor's light blue, or white.
  A colour you pick plays as you picked it, black included.
- **If a field isn't valid,** the line above the buttons says which. The effect won't save or test
  until you put it right.

### Colours and lengths

Each event starts with a colour and a length of its own. You can change both.

| Colour | What it means | Events, and how long they flash |
|---|---|---|
| Red | Hurt or stop | Damage 250 ms, death 1 second, the empty magazine, the brake and rev-limit lamps |
| Warm yellow and amber | The gun | Recoil 120 ms, the clip gauge |
| Blue | A reload | 300 ms |
| Orange | The magazine going empty | 400 ms |
| Green | Health, ammo and go | The life and ammo gauges, a health pickup and a checkpoint 400 ms |
| Purple | A force on the controls | Rumble 300 ms, force feedback 150 ms |
| Gold | A win or a coin | A win 1 second, a credit 200 ms, the race leader's lamp |
| Teal | One of the game's own gauges | Gauge and Gauge Lamp |
| White | Anything else | The start lamp, the cabinet's other lamps and any event with no colour of its own. A flash is 150 ms |

A new Empty Magazine event starts with three orange Pulses on each light alone, as in MESH's own
effects. A new Ammo or Life event starts with a red Min Colour.

**When some events fire**

| Event | When |
|---|---|
| A health pickup (`LED_Heal`) | The player's life goes up from above zero. A new credit or a continue doesn't count. Health that refills in steps counts once, at the first |
| The magazine going empty (`LED_EmptyMagazine`) | Once, at the last shot. It needs a lightgun on Peripherals and a game that reports ammo |
| Empty (`LED_Empty`) | Lit from the last shot until the reload. It needs the same |
| A coin (`LED_Credits`) | The game's credits go up, from none too, the cabinet's or a player's own. Using a credit doesn't count, and nor does the number a game starts with |

**Lamps the game holds on** stay lit while the game has them on. They are the start, brake,
race-leader (Leader in the list), rev-limit, marquee (Billboard in the list), gun holder, seat,
button and cabinet lamps, the four view-change lamps and the four select lamps. A light shows one
only if its effect has an event for it. If a game has more than one
[output](#outputs) for a lamp, it stays lit while any of them is on.

### A lightgun's own LED

A gun's own LED uses the same colours. It is red for damage, death and an empty magazine, blue for a
reload and green for a health pickup. What decides what it shows depends on whether MESH's lighting
runs it.

- **If it does,** the gun shows the events in the effect you give it. With no effect, it follows the
  order in its gun profile, or MESH's own if the profile has none.
- **If it doesn't,** such as with Native LED Control off, the gun's lights follow the commands in
  its player's settings, on Peripherals.

The rest of this section is about those commands. A gun's display always follows them.

A gun can take one command at a time that holds its light on, such as an ammo bar. If a game sends
more than one, the highest in the gun's order wins for that game. Commands that only flash, such as
a hit or a reload, are always sent.

**Routing Mode**, in each player's settings, says how the gun's lights are ordered.

- **One Light** treats the gun as one light, in the player's Light Priority order.
- **Several Lights** gives each light, or zone, an order of its own. Blamcon, GUN4IR, OpenFIRE and
  Fusion have one zone, Gun Light.

**The priority editor** sets that order. Open it from Edit Light Priority or Edit Display Priority,
or from a zone's button under Several Lights.

- Drag the commands into the order you want. Commands that only flash, and any the order doesn't
  hold, are listed below as **Always Sent**.
- Turn off a command's switch to stop it for that player.
- **Reset to Default** puts back the default order, with every command on.
- **Save Configuration** saves it. If you close it with changes, it asks first. **Yes** discards
  them and **No** keeps it open.

**More detail**

- Picking a profile sets the Routing Mode it was made for. If you save the profile with another
  mode, every player using it moves to that mode.
- A priority button is greyed, with the reason, if no game event sends that light or display a
  command.
- The health pickup and the red light for an empty magazine come from MESH alone. A [hooker
  program](#hooker-program) doesn't have them, and they aren't in the priority
  editor.

### Test in the editor

**Test** on a Flash or an Animation plays that event once, as a game would, with your unsaved
changes. Nothing is saved.

It plays on every light running the effect in the game or default you opened the editor from, and on
the light you opened it from. A light you have only now given the effect counts once you press Save
Changes. The lights rest a moment, the event plays over those below it, they rest again, then go
back to what they were showing. The other lights on those LED controllers go dark meanwhile.

Test is greyed, with the reason, on the other kinds and if no light runs the effect yet. To see
those, use a light's own Test on Effect Stacks.

### Saving an effect

Give the effect a name in plain words, and press the save button. It saves at once, with the lights
it goes on, so you don't need Save Changes on the page.

If the effect is used in other places too, your change is kept to the game or default you opened it
from. MESH saves a copy named for that place, such as "Pulse White (Galaga)". The button says what
it will do.

| The button | What it does |
|---|---|
| **Save Effect** | Saves the effect itself. From the In-Game Default, an official effect is saved as a copy |
| **Save for This Game**, **Save for This Platform**, **Save for Idle Lights**, **Save for the In-Game Default** | Saves a copy for that place, and puts it on the lights there |
| **Save as a Copy** | Saves a copy on no light, as no light there runs the effect |
| **Change Everywhere** | Changes the effect in every place it is used, after a question that names them. It shows only for an effect of your own used in other places |

An official effect is always saved as a copy, so an update never changes yours.

**Which lights the copy goes on**

- From a light, if other lights there run the effect too, MESH asks **This Light Only** or **Every
  Light Running It**.
- From a light with a built-in default, it goes on that light alone. To put it on more, use Assign.
- From the effects list, it asks **Every Light Running It** or **No Lights Yet**.

**What asks first**

| What you do | The answers |
|---|---|
| Save under the name of another of your effects | **Keep Both** adds a number to this one's name. **Replace**, with the other's name, puts this one on every light running that one. **Cancel** goes back |
| Rename an effect in use | **Rename** saves the new name and keeps its lights. **Cancel** goes back |
| **Delete Effect** | **Delete Effect** deletes it, and its lights go back to what they would run without it. **Cancel** keeps it |
| Close the editor with unsaved changes | **Yes** closes it and discards them. **No** keeps it open |

If you give an effect the name of an official one, MESH adds a number without asking.

### Show Official

A copy of your own can run in place of an official effect, if someone shares one with you or yours
is older than MESH's of the same file name. You can then compare the two in the editor, and go back.

| Button | What it does |
|---|---|
| **Show Official** | Shows the official effect, greyed, with a dot beside each thing that differs from yours. Turn it off to see yours again, unsaved changes included. It changes nothing, and you can't save while it is on. It is off each time the editor opens |
| **Use Official** | Uses the official effect on the same lights, and keeps your copy in case you want it back. It asks first, with **Use Official** or **Keep Mine**. It is in place of Delete Effect |
| **Restore My Copy** | Puts your copy back in use, in place of the one kept. It shows after Use Official, and asks first if you have unsaved changes, as they are lost |

**Revert to Default** is on an official effect you have no copy of. It puts back MESH's events and
description in place of your unsaved changes.

**More detail**

- **What the dots say.** Point at one to see your value, or "Not in yours" for an event only the
  official one has. A dot marks an event that has moved, with its priority in yours. MESH marks as
  few as it can, so adding an event at the top doesn't mark the others.
- **Events only you have** are named on a line under the heading. If a field you changed isn't
  valid, that line says the dots compare your effect as last saved.
- **Where your copy is kept.** It stays in your `lightingeffects` folder, with .old after its name.
  There is one for each effect, so using Use Official again replaces it, and the question says so.
  Importing shared data that replaces the effect does the same.
- **If MESH can't read the official effect,** neither button shows and a line above the buttons says
  why. You can't delete your copy then either, and Delete in the effects list says why as you point
  at it.

## 17.7 Animation events

An animation can play in place of a flash. Set the event's **Kind** to **Animation**, then pick one.
As it ends, the events below show again.

The **Animation** list has three groups.

- **Made for Game Events** has MESH's six, in the table below, and any of yours made for Game
  Events.
- **Built-in Styles** has the 18 that a Background event also plays. Most use the event's Colour.
- **Other Animations** has every other animation file, in its own colours. Each says whether it
  travels across the panel or lights every light together.

| Animation | What it does | Its own fields |
|---|---|---|
| **Flare** | Runs through up to three colours, and fades | Colour 2, Colour 3 |
| **Pulses** | Lights, then goes dark | On and Gap, 80 ms each when blank |
| **Glow** | Swells and falls | |
| **Sweep** | Crosses once as a soft band | |
| **Sparkle** | Lights places at random, each dying away | Density, how many. 1 to 100, 40 when blank |
| **Ripple** | Spreads a ring out from the middle of the player's controls, dimming as it goes | Width of the ring. 5 to 100, 30 when blank |

The other fields say how it plays.

| Field | What it sets | Default |
|---|---|---|
| **Plays** | **Across the Lights** plays over every light with the event, by its place on your panel. **On Each Light** plays each light alone, along its own LEDs if it has several | Across the Lights |
| **Travel Direction** | Which way it crosses the panel ([Travel Direction](#travel-direction)). It shows only on Across the Lights | Global Travel Direction |
| **Times** | How many times in a row it plays, from 1 to 100 | 1 |
| **Length** | How long one play lasts, up to 60000 ms. Pulses uses On and Gap instead | The animation's own |
| **Reverse** | Plays it the other way. It shows on Across the Lights, and on an animation that travels along a light | Off |
| **Show Colours Beneath** | Lets the events below show through its dark parts. Off, it plays on black | On |
| **Retrigger** | What happens if the event fires again while it plays | Restart |

**Retrigger** has three choices.

- **Restart** plays it again from the start.
- **Let It Finish** plays it to the end first.
- **Overlap** starts another over the ones still playing.

**More detail**

- **Edit and + New.** **Edit** opens an animation file in the Lighting Animation Editor
  ([Animations](#153-animations)), an official one as a copy that the event then
  plays. It is greyed for MESH's six and for a style. **+ New** starts one from a pattern, made for
  Game Events, and the event plays it once you save.
- **Which player's lights it plays on.** An event plays on its own player's lights, and crosses from
  the first of them, even on a panel players share. An animation that lights every light together
  starts later the further along a light is.
- **Show Colours Beneath** shows them whole where the animation is black, and partly where it is
  dim. A fading tail runs into the game's colour with no dark gap. MESH's own effects turn it off
  for a coin and for each animated death.
- **On Overlap,** each light shows the brightest of each colour, so it is never brighter than the
  animation's own colours. Up to eight play at once. A ninth ends the oldest.
- **Preview** plays the whole animation, then rests. On Overlap it plays three, a third of a run
  apart.
- **Ripple** has no Travel Direction. Each player's ring reaches that player's farthest light. On a
  strip played alone, it spreads from the strip's own middle. Reversed, it runs in from the edges. A
  light on no player's panel takes the ring from the middle of the whole panel. If a light has no
  place on the panel, the ring spreads from the middle of the wiring order, and Health Checks names
  that light.
- **Which have their own colours.** Fire, Police, Rainbow, Rainbow Wave and Colour Cycle do, as well
  as every animation file. The event's Colour is greyed for them.
- **Names.** The file of an animation you make can't take the name of one of MESH's six, so MESH
  adds a number to it. An event that plays an animation has its Kind in red.

### Travel Direction

This is which way an animation played Across the Lights crosses your panel. **Global Travel
Direction** follows [Lighting Travel Direction](#186-lighting-groups), and its name
says what that is now. Pick another to have this event go its own way.

| For | Travel Direction |
|---|---|
| An explosion, a hit or a win that bursts out | From the Middle |
| A pickup, a charge or a bonus gathering in | To the Middle |
| A wipe, a countdown or a reload | Right or Left, or Down for a fall |
| Players with a panel each, such as fightsticks or gamepads | From the Middle, so each player sees the same burst on their own panel |
| Everything else | Global Travel Direction, so one setting turns them all |

**More detail**

- **Every light needs a place.** The direction is followed only if every light it could cross has a
  place on your panel. If one hasn't, such as a button on a panel you haven't declared or a control
  hidden off the panel, the event plays in Wiring Order. This counts every light in the groups
  switched on under [Which Controls Join the
  Wave](#which-controls-join-the-wave), even those without this event. A light
  with no control counts only with Other Lights on there.
- **Health Checks names the light,** and what would place it. If none of the lights has a place, as
  on a panel you haven't declared, it names none, and nor does it if only one light is left to step
  through. If Lighting Travel Direction is Wiring Order, it names the event's own direction. It
  names the player's panel too, if each player has one.
- **From the Middle and To the Middle** go across the panel's width. The middle is halfway across
  the players' controls, or each player's own if they have a panel each.
- **Lights with several LEDs.** One you have placed LED by LED takes a place for each, or counts as
  one light in Wiring Order. A GP2040-CE's ring counts as one step. A strip coloured pixel by pixel,
  such as WLED or Adalight, moves along itself and is left out, unless placed LED by LED.
- **To see it,** use Test, as Preview shows only Reverse.

### Pixelcade

An event can play something on your Pixelcade as it fires. Pick what on its **Pixelcade** line. None
by default.

| Choice | What it plays | What to enter |
|---|---|---|
| **Marquee Overlay** | A GIF, once, over your LED marquee | Its console folder and name, such as mame/explosion. A name alone is looked for under mame |
| **Marquee Animation** | One of Pixelcade's own animations on your LED marquee | Pick from Pixelcade's list, or type it |
| **Marquee Effect** | One of Pixelcade's game event effects, once, on the marquees Game Event Effects Play On names | The same, such as generic_shot |
| **Pulse Zone Effect** | One of Pixelcade's effects on a zone of your Pulse strip | The effect, such as rainbow or fire, and its **Zone** |

Each plays only while [Game Events on the Marquee](#during-a-game) is on. The
first three also need MESH to be the one showing your marquee, and it goes back to what it showed
once they end. If that was a GIF, an LED marquee shows the game's still artwork instead.

**More detail**

- **Which events have the line.** A Flash, an Animation and a Lit While On do. A Lit While On sends
  it as its light comes on. A gauge, a Colour Mix, Standby and Game Colour have none.
- **How often it goes.** Once each time the event fires, however many lights play it. Each kind goes
  at most once each quarter of a second, counted for each effect's name on a Marquee Effect and for
  each zone on a Pulse Zone Effect. On Let It Finish, it waits for the event's run to end.
- **A Marquee Effect** still playing isn't started again, so a burst of shots doesn't queue. An LCD
  draws it in the event's colour, for at least 2.5 seconds. Beside the one picked is the game event
  it is for, if Pixelcade's list says.
- **A Pulse Zone Effect** plays in the event's colours, Times and Reverse, rounded up to whole
  seconds. Your lights on that zone wait for it to end. It ends early if the game does. The zones
  are the lights Query Device added in Edit Lights.
- **What MESH's own effects play.** Lightgun Cabinet has one for a shot, a reload, out of ammo, a
  hit and a death. Racing Cabinet has a win, a leader and a checkpoint. The built-in defaults have a
  death, a hit, a shot, out of ammo and a reload. Classic Flashes has a hit.

## 17.8 Gauges

A gauge follows a value in the game. There are five, **Ammo**, **Clip**, **Life**, **Gauge** and
**Gauge Lamp**. It shows the value as a share of its Max Value, in one of two styles.

- **Full** dims the whole light as the value falls. With a Min Colour, it changes colour instead.
- **Partial** lights that share of the light's LEDs or channels, so it fills like a bar. It needs a
  light with several, such as a strip with its LED Count set in Edit Lights. A light with one LED
  dims instead.

**Max Value** is the value that reads full.

| Max Value | What reads full |
|---|---|
| **Auto** | The game's own top, from its [output profile](#output-profile) or learned as you play |
| **A number** | That number |
| **Blank** | 1, so the light is at full colour whenever the value is above 0 |

New Ammo, Life, Gauge and Gauge Lamp events start on Auto, as MESH's own Ammo and Life effects do. A
new Ammo or Life event is green with a red Min Colour on Full, so one button turns from green to red
as it runs down. For a bar on a strip, pick Partial, as MESH's Ammo Bar and Life Bar do.

![An Ammo gauge in the Lighting Effect Stack Editor.](manual/images/effect-gauge.png)

**On a light that reacts to Any Player,** a gauge shows the player with the newest change. If player
1 shoots and then player 2 does, it moves to player 2's ammo. Until something changes, it shows
player 1. If that player's gauge has nothing to show, such as no ammo and no Min Colour, the next
player's shows, by newest change and then by player number.

### How Auto learns

On Auto, MESH takes a game's top from the Gauge Max in its output profile. If it has none, MESH
learns it as you play and keeps it for each game.

| Gauge | How it learns |
|---|---|
| Ammo, Clip, Life | From where the players start, afresh in each play |
| Gauge, Gauge Lamp, Channel Mix | From the highest value any play has reached |

A Gauge such as speed or RPM therefore reads too full in a game's first play, until the game first
reaches its top. Ammo and life usually start at their top, so they read right from the start.

**Diagnostics > [Gauge Scales](#223-gauge-scales)** shows each game's values and
where each came from. They are Pinned, Profile, Learned or This Play. While a game runs, it also
shows each player's own top. **Reset** forgets one gauge, and **Reset Game** forgets all of a
game's. A number in a gauge's **Pin** box is used as it is until you clear it, in place of the
profile's too, and nothing is learned for it.

**More detail**

- **The first 10 seconds** aren't learned from, as many games send stray values while they start. If
  MESH knows no top for the gauge yet, it follows the latest value until then. If nothing is known
  after that, the highest value so far reads full.
- **A single high value** that drops again within a fifth of a second isn't learned.
- **What Ammo, Clip and Life learn** is the value showing as those 10 seconds pass, or a player's
  first value after them. At the end of the play it replaces the one kept, higher or lower. A reload
  to 8 then reads full, even if an earlier play reached 12. What a pickup adds is never kept.
- **Each player has a top of their own** for Ammo, Clip and Life while a game runs. It is where they
  start, and never under the profile's Gauge Max.
  - A rise from empty sets it again, such as a reload. So does a rise back to where they started,
    such as going back to the regular gun.
  - A rise past it, such as a 20-round pickup, raises it.
  - Any other rise leaves it, so a part reload or a small heal reads as part full.

**An example.** The House of the Dead 2's Flycast profile gives Life a Gauge Max of 3. With the
game's default of 3 lives, a player's gauge reads like this. With the game set to 5 lives, it is
full at 5.

| What happens | The gauge |
|---|---|
| The game starts | 3/3, full |
| A hit | 2/3, two thirds |
| A life picked up | 3/3, full |
| Another life picked up | 4/4, full |
| A hit | 3/4, three quarters |
| A hit | 2/4, half |
| A life picked up, back to where the player started | 3/3, full |
| The last lives lost | 0/3, Min Colour |
| A continue | 3/3, full |

### A gauge's colours

A gauge can have three colours. It moves between them as the value rises, with Max Value above 1 or
on Auto. Pick each by its colour square, or type it.

- **Min Colour** is the colour at 0.
- **Mid Colour** is the colour halfway. It needs a Min Colour.
- **Colour** is the colour when full.

For a rev bar of green, amber and red, use a Gauge event with Min Colour green, Mid Colour amber and
Colour red. Set Style to Partial, and Max Value to Auto or the game's top RPM.

Min Colour shows at 0 only once the player has had a value above 0 in this game. Until then the
events below the gauge show, as for a player who hasn't joined. Once a player runs out, Min Colour
stays until they have some again or the game closes. A stray value as a game starts can show it
early.

### Gauge and Gauge Lamp

These two are for gauges a game has of its own.

- **Gauge** reads a number the game sends, such as speed or RPM (`P1_Gauge`).
- **Gauge Lamp** reads a gauge the game makes from its lamps (`P1_GaugeLamp`). Its value is how many
  of those lamps are on, whatever their brightness.

H2Overdrive, for example, has a ring of 24 boost lamps, and its output profile gives the same number
as its Gauge Max. On Auto and Partial, half the ring fills half the light.

## 17.9 Channel Mix

Some games send a lamp's colour as three values, for red, green and blue. The Channel Mix event
(`LED_ChannelMix`) makes one colour from them. Its Kind is Colour Mix.

MESH has two effects made with it.

- **Lamp Colour** is for a game's main colour lamp. It reads `P1_LampMixR`, `P1_LampMixG` and
  `P1_LampMixB`.
- **Button Colour** is for a colour lamp in a button.

Both have a Max Value of 1, so any value above 0 reads full, even if the game sends a brightness.

To make one of your own, set these.

- **Red Field**, **Green Field** and **Blue Field** each take the name of one value, without the
  player, such as `LampMixR`. You need at least one. A blank field stays at 0.
- **Max Value** is what reads full, 100 when blank. Enter 255 if the game sends values up to 255, or
  pick Auto. At 1, any value above 0 is full, for a game that sends each channel as on or off.

**Other colour lamps** are in only a few games. For those, make an effect with one Channel Mix event
at Max Value 1.

| Lamp | Its fields |
|---|---|
| Second lamp | `Lamp2MixR`, `Lamp2MixG`, `Lamp2MixB` |
| Billboard | `BillboardMixR`, `BillboardMixG`, `BillboardMixB` |
| Side | `SideMixR`, `SideMixG`, `SideMixB` |
| Rear | `RearMixR`, `RearMixG`, `RearMixB` |
| Speaker | `SpeakerMixR`, `SpeakerMixG`, `SpeakerMixB` |

**More detail**

- **If a game sends its channels one at a time,** MESH remembers the last value of each, so the
  light always shows one whole colour.
- **Before any value arrives,** the events below the Channel Mix show.
- **With all three at zero,** the light is black. If you turn on Channel Mix at Zero Shows Fallback
  Colours on [Lighting > Settings](#185-game-colours), which is Advanced only, the
  events below show instead.
- **A game's own white,** or another colour it makes from its red, green and blue or that can't be
  told apart from them, is switched off in its output profile, as Lamp Colour shows it.

---

# 18. Lighting Settings

**Mode: Basic and Advanced. Update Rate, Channel Mix at Zero Shows Fallback Colours and What Each
Control Group Does are Advanced only.**

Lighting > Settings sets when your cabinet lights up, what it shows at each moment and how game
colours behave.

| Section | What it sets |
|---|---|
| [Lighting Engine](#181-lighting-engine) | The brightness of every light, and how often they update |
| [Startup & Shutdown](#182-startup--shutdown) | What the lights do as MESH and your frontend open and close |
| [Idle & Attract](#183-idle--attract) | What shows between games |
| [During Play](#184-during-play) | Which games light, for which players, and what every light does as a game starts, pauses and ends |
| [Game Colours](#185-game-colours) | How a game's colours show, and what the other lights do |
| [Lighting Groups](#186-lighting-groups) | Which way a moving effect travels, and what each group of controls does |

Settings > Lighting shows this page too. The LEDBlinky, DOFLinx and Pixelcade buttons under the list
open their sections on Settings > Hardware Control.

Whether MESH lights your LED controllers is chosen on [Hardware
Control](#211-hardware-controller). If your choice leaves MESH out for some or all of
the time, a banner at the top of the page says who lights them, with a button to Hardware Control.
Some rows here are then held off ([When another program lights the LED
controllers](#188-when-another-program-lights-the-led-controllers)).

**Revert to Defaults** is at the foot of each group of settings. It lists every setting it would
change, from its value now to its default, and changes nothing until you agree. If all are at their
defaults, it says so. It leaves your [LED controllers](#led-controller) and their
maps, your [lighting effects](#effect-stack), the platforms you filed, the combos
you turned off for a game and Native LED Control as they are.

## 18.1 Lighting Engine

**Native LED Control** shows whether MESH lights your LED controllers. It is a greyed switch, with a
**Hardware Control** button to the page where you choose.

**Global Brightness** sets how bright MESH's lights are, in games and between them, in the start-up
and shutdown animations and in every test. Move the scale, or type a whole number from 1 to 100. The
lights follow as you move it. 100% by default.

**Update Rate (Advanced only)** is the most times a second MESH updates each light's animations and
fades. The choices are 30, 45, 60, 90 and 120 Hz. 60 Hz by default, which suits almost every
cabinet.

**More detail**

- Each control group follows Global Brightness unless you turn off its Follow Global switch. It then
  has a brightness of its own, which can be higher ([What Each Control Group
  Does](#what-each-control-group-does)).
- A light that is only on or off can't be dimmed.
- Update Rate matters only while a light has something to change, such as a fade. A flash starts as
  its event arrives.
- WLED, Art-Net and addressable strips are sent whole frames at an even pace. That is the lower of
  Update Rate and the controller's own Send Rate ([Send Rate and
  Brightness](#send-rate-and-brightness)).
- A slower board, such as a PacLED64, is sent the newest colours once it has taken the last ones, so
  it never falls behind.

## 18.2 Startup & Shutdown

These set what your lights do as MESH opens and closes, and as your frontend does.

![Lighting > Settings > Startup & Shutdown.](manual/images/lighting-startup-shutdown.png)

| Setting | What it does | Default |
|---|---|---|
| **MESH Startup Animation** | Plays once on every light as MESH opens, before the idle look | On, Rainbow Wipe (Power On) |
| **Also Play When Your Frontend Starts** | Plays it again as your frontend starts, fading in from the look before it | On |
| **MESH Shutdown Animation** | Plays once on every light as MESH closes | On, Rainbow Wipe (Power Off) |
| **Also Play When Your Frontend Quits** | Plays it as your frontend quits while MESH stays open, then fades to what When the Frontend Closes says | On |
| **When the Frontend Closes** | What the lights do after your frontend quits while MESH stays open | Turn Off |
| **Retain Last Colour on Shutdown** | Leaves the lights as they last were once MESH has closed | Off |

Each Also Play switch shows only while the animation above it is on.

**When the Frontend Closes** has two choices.

- **Turn Off** darkens every light, after the shutdown animation if that plays. Attract and the idle
  look then stay off until your frontend starts or sends any other event, or a game starts.
- **Keep Lit** leaves the idle look on.

**Retain Last Colour on Shutdown** decides how MESH leaves your lights. Off, MESH turns every light
off as it closes, then puts back each one that can report how it was. On, it does neither ([Lights
put back](#164-lights-put-back)). MESH Shutdown Animation still plays first, and the
one it starts with ends dark. To keep your lights lit, turn that animation off or pick one that ends
lit.

**More detail**

- **If you want MESH to close with your frontend,** turn on [Close MESH When the Frontend
  Closes](#frontend-1). MESH's shutdown animation then plays as it closes. Also Play
  When Your Frontend Quits and When the Frontend Closes do nothing then, unless you started MESH with
  `-headless`, which stays open.
- **The two frontend switches** need a frontend that tells MESH as it starts and quits, events 1 and
  2 ([Frontend events](#273-frontend-events-ledblinky-style)). They play only between
  games, and never while a start-up, shutdown, launch or exit animation is playing. If your
  frontend's start is what opened MESH, only MESH's own start-up animation plays.
- **Fade Out and Fade In.** The startup animation has Fade Out alone, as nothing shows before it.
  The shutdown animation has Fade In alone. The controls each row has are under [What every
  animation row has](#187-what-every-animation-row-has).
- **The shutdown animation** is cut at 5 seconds, its Fade In included. If Control Panel > Encoders
  is open, MESH takes back the lights on your [encoders](#encoder) first, so it
  plays on them too.
- **Turn Off and a Pulse strip.** Turn Off also clears a Pixelcade Pulse strip, so its own effects
  end.
- **Before your frontend first closes,** the idle look plays. MESH always opens lit.
- **A Pixelcade marquee** has its own When the Frontend Closes
  ([Pixelcade](#217-pixelcade)).
- **With Retain Last Colour on Shutdown on,** a controller's own Control Handover still runs. If
  LEDBlinky takes the LED controllers back as MESH closes, MESH doesn't turn them off first with it
  off either.

## 18.3 Idle & Attract

These set what your cabinet shows while no game runs. The idle look plays while you browse. The
[attract animation](#attract-animation-1) takes over once nothing has happened for a
while.

![Lighting > Settings > Idle & Attract.](manual/images/lighting-idle-attract.png)

### Idle Animation

**Idle Animation** is what shows while your [frontend](#frontends) is open and no
game runs. On by default. Off, the lights stay dark between games, apart from Attract Animation.

**Plays** picks how it plays.

- **One Animation** plays one animation on every light, Rainbow Wave to start with. This is the
  default.
- **Each Light's Own Effect** plays the effect you pick for each light under **Idle Lights**.

**Speed** multiplies the pace of either, from 0.01x to 4.00x. 1.00x is the pace the animation was
made at. Move the scale, or type a figure in the box.

**Fade** softens an animation that travels across the panel, from 0 to 2000 ms. 0 by default, which
plays the animation as it was made. It does nothing to one that changes every light together, or
while each light plays its own effect.

**Idle Lights** shows while each light plays its own effect. Press **Show Idle Lights** to open it.
It works as the table of lights on [Effect Stacks](#174-the-lights) does, with its
Assign, Override label, Remove, Save Changes and Revert Changes.

**More detail**

- **A light with no idle effect** plays MESH's attract animation, and its Inherit entry names it,
  such as "(Inherit · Attract Animation · Rainbow Wave)". If your effects hold no attract animation,
  it plays its built-in default.
- **A light with an effect for the platform** you have highlighted in your frontend plays that
  effect in place of the idle animation, while Idle Animation is on.
- **A gun's own light** plays its idle effect, then the attract animation, then its gun profile's
  own effect, whichever it has first. It follows Idle Animation, In-Game Default and Per-Game
  Overrides as other lights do.
- **MESH Holds Lightguns Between Games** decides whether MESH can light a gun between games at all
  ([Device Behaviour](#device-behaviour)). With it off, the guns' lights are
  greyed here and your picks are kept.
- **Test** on a row previews that light's idle look. It leaves out Speed.
- **Your picks are kept** whichever option you choose. If Idle Animation is off, a line over the
  table says the picks are set aside.
- **Speed never changes a game.** It leaves an effect at its own pace in play, even one used in both
  places. The start-up and shutdown animations keep their own timing too. A figure outside the range
  goes to its nearest end.
- **If you leave with unsaved picks,** or close MESH, it asks first. As you leave the page, **Save
  Changes** saves them and goes on, **Discard Changes** drops them and goes on, and **Cancel**
  stays. Moving between Lighting > Settings and Settings > Lighting asks nothing, as your picks go
  with you.

### Attract Animation

**Attract Animation** plays on every light between games, whether Idle Animation is on or off. On by
default. It starts at whichever of these comes first.

- Your frontend's screensaver starts (event 5, [Frontend
  events](#273-frontend-events-ledblinky-style)).
- MESH has heard no game, frontend event or command for the time in **Start After**. The choices are
  Never, 5, 10, 15, 30 and 60 minutes. 10 minutes by default. Never leaves it to the screensaver
  alone.

It ends as the screensaver ends, at any other frontend event or command, or as a game starts. The
idle look then comes back.

**Plays** picks what it plays.

- **A Rotation of Animations** plays the animations in its list in turn. This is the default.
- **One Animation** plays the one you pick, Rainbow Cycle to start with, at the Speed you set and
  the Direction if it has one.

A rotation has these settings.

| Setting | What it does | Choices | Default |
|---|---|---|---|
| **Each Plays For** | How long each animation plays before the next | 1, 3, 5, 10 or 20 cycles, 10, 20 or 30 seconds, or 1, 2 or 5 minutes | 5 cycles |
| **Order** | How the next one is picked | **Random**, which never plays the same one twice running, or **Sequenced (In Order)**, which goes down the list and starts again | Random |
| **The list** | Which animations take part, each with a switch and a Test button | On or off for each. **Switch All On** and **Switch All Off** are above it, with the count | See below |

**Fade** is how long the change takes into attract, out of it and between animations, up to 2000 ms.
500 ms by default, and that change never takes less than 0.3 seconds. It also softens an animation
that travels.

**More detail**

- **Pressing a button doesn't count.** If your frontend sends no events, attract can start while you
  browse. A longer Start After, or Never, avoids that.
- **What makes it wait.** Attract waits while the Setup Wizard, Edit Lights, Map Lights to Controls
  or Check Panel is open. It also waits while Set Up LED Controller Lights checks a board's colours,
  and for Test Mapped Lights and Test On in LED Controller Models. Start After counts again once the
  last of them ends. If your frontend's screensaver is still showing, attract starts at once.
- **What the list holds.** It has every animation but Game Colour Breathe, which has no colour
  outside a game. Each has its Official or Custom label.
- **What starts switched on.** Every animation does, apart from those made for one moment. Those are
  the two wipes, the two game fades, Solid Purple and any animation made for Startup, Shutdown, Game
  Launch, Game Exit or Game Paused. Any animation you add follows the same rule.
- **With none switched on,** the rotation plays nothing and the idle look stays. If you switch off
  the one playing, the next starts at once.
- **How long a cycle lasts.** Each animation plays at its own speed and direction. A number of
  cycles plays it round that many times, for at least 10 seconds and at most 5 minutes. A still
  colour has no cycle, so it plays for 30 seconds.
- **If you change Each Plays For or Fade** while an animation plays, the time it has already played
  counts. If its new time has passed, it ends at once.

### Frontend Preview Time

**Frontend Preview Time** is how long a game you highlight in your frontend keeps its colours lit
([Frontend events](#273-frontend-events-ledblinky-style)). The choices are No browse
previews, 5, 10, 15, 30 and 60 seconds, and Until replaced. 5 seconds by default.

Until replaced keeps the game lit until you highlight something else, start a game or close the
frontend, or until attract or the screensaver starts. Starting a game always lights its colours,
whichever you pick.

## 18.4 During Play

These set which games light up, and which players' controls light in them.

![Lighting > Settings > During Play.](manual/images/lighting-during-play.png)

| Setting | On | Off | Default |
|---|---|---|---|
| **In-Game Default** | Every light plays its effects in every game | A light plays its effects only in a game with an override for it. The game's colours still show | On |
| **Per-Game Overrides** | A game with its own overrides uses them while it runs | Every game uses the In-Game Default look | On |
| **Light Every Player's Controls in One-Player Games** | A one-player game lights every player's controls | It lights player 1's controls alone | Off |
| **No Joystick or Button Colours in Lightgun Games** | In a lightgun game, the joysticks and buttons 1 to 8 light as unused controls | A lightgun game is coloured as any other | Off |
| **No Colours for Players Who Sit a Game Out** | In a MAME game, the controls of a player who isn't playing light as unused controls | Every player's controls keep the game's colours | On |

What an unused control shows is set by [Lights on Unused Controls](#lights-on-unused-controls). By
default it is dark at rest, and effects such as a flash still play on it.

**Light Every Player's Controls in One-Player Games, more detail**

- The game's colours go on each player's matching controls, where the game names no colour of its
  own for them. Every player's lights play player 1's effects. A second gun's own lights stay as
  they are.
- MESH knows a one-player game from its controls data, which for a MAME game is MAME's own list. If
  it has none, a game with colours for player 1 alone counts as one.
- TeknoParrot, DemulShooter and U-Shoot games are left as they are. Their player counts come from
  the [outputs](#outputs) a game sends, and a two-gun game can name player 1
  alone.
- For a one-player game, it wins over No Colours for Players Who Sit a Game Out, and the [Panel
  View](#panel-view) dims nobody.

**No Joystick or Button Colours in Lightgun Games, more detail**

- **Which games count.** A lightgun game is one of these.
  - A game with controls or colours that name a lightgun.
  - Any DemulShooter or U-Shoot game.
  - A game MESH drives a gun for through its [output profile](#output-profile),
    from the moment MESH takes the gun.
- **If MESH misses one,** add a Lightgun control to it in Game Controls & Colours, with Show
  Controls Without a Light on.
- **What keeps its colours.** Coin, Start, buttons 9 and up, the other controls and your gun's own
  lights do. Direction buttons and twin sticks count as joysticks.
- **Your Lighting Groups still apply.** A group set to Dark stays dark, and one with a colour or an
  animation shows it. Unused Game Buttons applies to the buttons.
- An editor's preview shows a game's colours without this setting.

**No Colours for Players Who Sit a Game Out, more detail**

| The game | Who sits it out |
|---|---|
| One player | Players 2 and up |
| Two players at once | Players 3 and 4 |
| Players take turns on player 1's controls, as in Galaga, Donkey Kong and Pac-Man | Every other player. Those who take turns keep their Coin and Start |

- **On a cocktail cabinet,** with MAME set to cocktail, turn this off. Player 2 takes turns on their
  own controls there, and MESH can't tell from MAME.
- In a game with colours, Lights on Unused Controls and Lighting Groups decide those controls. In a
  game without, they keep their lighting effects alone.
- If MAME gives a player a control, that player is playing. Assault's second stick is player 2's,
  for example.
- A gun's own lights are left as they are.
- The Panel View dims the same players ([Panel View](#panel-view)). With this
  off, it dims none.

### Launch, Pause & Exit

These set what every light does as a game starts, pauses and ends. All are on by default.

| Animation | When it plays | Default |
|---|---|---|
| **Game Launch Animation** | As a game starts, before its colours show | Fade In Green, which rises to green and fades into the game's colours |
| **Game Paused Animation** | For as long as the game is paused | Game Colour Breathe, which breathes each light in its game colour, down to a quarter and back over 3 seconds |
| **Game Exit Animation** | As a game ends, before the idle look returns | Fade Out Red, which rises to red and fades to dark |

**Plays**, on Game Paused Animation, has three choices.

- **One Animation** plays the one you pick, at the Speed you set and the Direction if it has one.
  This is the default.
- **The Attract Rotation** plays the animations switched on in Attract Animation's list, by its Each
  Plays For and Order. An **Idle & Attract ▸** button opens the list, which shows even while attract
  is off. Fade is then the only other setting on the row.
- **Lights Off** turns every light off until the game goes on, a gun's own light too if MESH lights
  it. Fade is the only other setting here as well. A Pixelcade marquee keeps its own pause effect.

Its **Fade** is the change in and out, through dark. It has the same choices, default and shortest
time as Attract Animation's.

With Game Paused Animation off, a pause leaves the lights as they are.

Your peripherals have a switch of their own, [Turn Peripherals Off While a Game Is
Paused](#device-behaviour).

MESH hears of a pause from any of these.

| Source | What it needs |
|---|---|
| MAME, Keisho | Nothing. They send it themselves, and the [MSOP Plugin](#msop-plugin) sends MAME's too |
| Supermodel | `Outputs` set to `win` or `net` in `Supermodel.ini` |
| RetroArch | Network Commands on ([RetroArch](#195-retroarch)) |
| PCSX2 | PINE on ([PCSX2](#1911-pcsx2)) |
| Your frontend | Its Game Pause (event 16, [Frontend events](#273-frontend-events-ledblinky-style)). BigBox's pause screen sends it once you have pressed LaunchBox's Set Up |

**More detail**

- **Dolphin** tells no other program it is paused, so MESH hears of it only from your frontend.
  Dolphin's own Pause on Focus Loss is off by default, so MESH's window coming up doesn't pause it.
- **If more than one source says the game is paused,** it is paused until each has said it goes on.
  A game's start or end clears them all.
- **If a game ends during its launch animation,** the animation is cut short.
- **Fade In Green** fades to dark on a control the game doesn't light. It and Fade Out Red light
  each whole light at once, so Direction is greyed and Fade doesn't soften them. Fade still sets how
  long the row's Fade In and Fade Out take.
- **Game Colour Breathe** leaves a light with no game colour as the game has it. Its Test needs a
  game running. Amber Pulse (Game Paused) is made for a pause too, and you can pick any other
  animation.
- **Game Paused Animation** waits for a launch animation still playing. If you change the row while
  a game is paused, the change shows at once.
- **On a lightgun,** Game Exit Animation plays only if MESH Holds Lightguns Between Games is on.
  With it off, MESH has already released the gun.

### Combos

A [combo](#12-combo-trial) is a run of presses that plays an animation. You make and practise them on
Control Panel > Combo Trial. These settings say whether MESH uses them, and how they show in a game.

- **Enable Combos** has MESH watch for each game's combos as you play. On by default.
- **Combo Animations in Games** plays a combo's animation when a player performs it in a game it is
  tied to. On by default. Off, you can still practise on Combo Trial.
- **Combo Animations On Top** shows the animation over the look of a pressed button. It always shows
  over a game event. Off by default, so a button you press still shows its press look.

To turn one combo off for one game, use Combos in This Game on Combo Trial. **Combo Trial ▸** opens
it.

**More detail**

- **With Enable Combos off,** MESH reads no presses for combos and the other two switches are held
  off. Combo Trial, Game Controls & Colours' Combos list and the Combo Editor's Test and Record are
  greyed. **Combos Settings ▸** on Combo Trial brings you back here. A Combo Editor already open can
  still save.
- **Nothing is lost.** Every combo, each game's choices and your records are kept for when it is on
  again.
- **If LEDBlinky lights the LED controllers during play,** the last two switches are held off. Combo
  Trial still runs between games.
- **What MESH can hear.** A line under Combo Animations in Games says what may keep a combo from
  being heard.
  - A player with no Input Map is heard on their keyboard keys alone. **Map Inputs to Controls ▸**
    opens it.
  - While a game is in front, keys and mouse buttons need Read Button Presses Outside MESH on.
    **Button Presses ▸** opens it.
- A combo's animation plays on network lights and Adalight strips too.

## 18.5 Game Colours

These set how a game's colours behave as it runs. You paint the colours themselves on [Game Controls
& Colours](#11-game-controls--colours).

**Enable Game Colours** lights each control in the colours of the game running. On by default. A
light takes part once you have set its Control in Edit Lights. With this off, the settings below it
and What Each Control Group Does are hidden.

| Setting | What it does | Default |
|---|---|---|
| **Follow MAME's Control Remaps** | Puts each colour on the button that plays that control now, after a remap you made in MAME's menus | On |
| **Follow RetroArch's Control Remaps** | The same for a remap made in RetroArch's menus | On |
| [**Games Missing Colours**](#games-missing-colours) | What a game with no colours shows | Palette on the Game's Controls |
| **Record Games Missing Colours** | Lists each game you play with no colours as SEEN on Game Controls & Colours, ready to paint | On |
| [**Lights on Unused Controls**](#lights-on-unused-controls) | What happens to the lights on controls a game doesn't use | Turn them off, effects still play |
| [**Dimly Light Joysticks Without a Colour**](#lights-on-unused-controls) | Whether a joystick with no colour glows | Off |
| **Game Colour Position** | Whether effects show over a game's colour. **Under Effect Stacks** plays them over it. **Over Effect Stacks** keeps the colour steady, so none shows. **Set By Each Effect** goes by each effect's Game Colour event | Over Effect Stacks |
| **Flashes Fade to What Is Beneath** | A flash fades to what the light showed before it | On |
| **Channel Mix at Zero Shows Fallback Colours (Advanced only)** | What a Channel Mix shows while every channel reads zero | Off |
| **Live Panel Pictures** | The pictures on Home and Control Panel show what each light is doing now | On |

**More detail**

- **The two Follow switches** each have a button to that emulator's settings. A new MAME remap
  counts from the next launch. RetroArch's need RetroArch turned on under Emulators, a core MESH
  knows the buttons of, and a frontend that tells MESH which game it starts ([Control
  remaps](#254-control-remaps)).
- **Game Colour Position and Flashes Fade to What Is Beneath** are explained in [Game colours beside
  lighting effects](#118-game-colours-beside-lighting-effects).
- **Channel Mix at Zero Shows Fallback Colours** affects only a light with a Channel Mix event. Off,
  zero on every channel makes the light black. On, the events beneath it show until a channel rises,
  such as the game colour or [standby](#standby).
- **Live Panel Pictures** draws each light's colour inside the control on Home, and as a ring on
  Control Panel. Off, they show the colour each light rests at. It doesn't show brightness, so a
  light fading to dark changes all at once. A light that is off is black. It reads the lights twenty
  times a second, only while MESH is running them and a picture is in view, and changes nothing
  about them.

### Games Missing Colours

This decides what a game with no colours of its own shows.

| Choice | What shows |
|---|---|
| **Leave the Panel Dark** | No game colours |
| **Standard Arcade Palette** | MESH's built-in palette, on the joystick, dial, trackball, buttons 1 to 8, Start and Coin of players 1 to 4 |
| **Palette on the Game's Controls**, the default | The built-in palette on the controls the game uses, from MAME's control list. A game the list doesn't know gets the full palette |

It is mostly for MAME games. MESH has default colours for most other platforms, and a game with no
colours wears those.

**More detail**

- **What comes first.** A Default row for the platform does, then a [Global
  Default](#116-the-game-list) if you have painted one, then this setting.
  That is the same for MAME. TeknoParrot uses the Windows Default row. A platform MESH has no
  colours for, such as Pinball or one of your own, has no Default row to start with.
- **What isn't missing colours.** A MAME clone wears its parent's colours. A game with its Game
  Colours turned off uses no control at all and takes no palette, so Lights on Unused Controls and
  Lighting Groups decide its lights.
- **A Lighting Group can win.** A group's fallback colour, One Colour, An Animation or Dark takes
  that group's lights over this setting. Its Own Effect doesn't, so the palette still shows on the
  controls it covers ([What Each Control Group Does](#what-each-control-group-does)).
- **Home tells you** how many games you have played with no colours. **Show Them** opens Game
  Controls & Colours on them, with Show set to Seen and the last one you played picked. Show can
  list any other label too, such as Custom or No Colours. If every game you have played has colours,
  Home says nothing.
- **A pinball table is never recorded,** as MESH holds no controls for one. That covers a table
  DOF's log starts ([DOF Outputs](#216-dof-outputs)), and any game on a platform
  filed under Pinball. If MAME then starts the game with the MSOP Plugin, it counts as a MAME game
  from then on.
- **Which platforms are Pinball.** MESH files those with pinball in their name there, such as Visual
  Pinball X and The Pinball Arcade, unless the name says MAME or FinalBurn too. You can file any
  other when Home offers it.

### Lights on Unused Controls

This decides what happens to the lights on a control the game doesn't use. It works only in a game
with colours of its own, or its parent's. In any other game, those lights keep their own effects.

| Choice | The lights on unused controls |
|---|---|
| **Leave them lit as normal** | Keep their own effects. The effects MESH starts with are dark until something happens, such as damage or recoil |
| **Dim them** | Drop to a tenth of white. A light that is only on or off goes dark |
| **Turn them off, effects still play**, the default | Go dark, and still flash with the rest of the panel when something happens, such as damage or recoil |
| **Turn them off** | Stay dark for the whole game |
| **Turn off anything without a colour** | Go dark, and so does any control the game uses but names no colour for |

**Dimly Light Joysticks Without a Colour** gives a joystick the game uses, but names no colour for,
a dim glow. It covers direction buttons and analogue sticks too. Off by default, so those follow
Lights on Unused Controls. It does nothing under Leave them lit as normal or Turn off anything
without a colour, or if MESH has no control list for the game.

MESH's data can't always tell a joystick from a mounted gun or a pedal, so with it on, a lightgun
game may light a joystick it never uses. If one game needs its joystick lit, painting it on Game
Controls & Colours is the better fix.

**More detail**

- **A button the game uses but has no colour for** glows at two-fifths of white. It doesn't under
  Leave them lit as normal, where it keeps its own effect, or under Turn off anything without a
  colour.
- **If MESH has no control list for a game,** a control with no colour counts as unused. Turn off
  anything without a colour looks the same whether or not MESH has its data for the game.
- **A game with its Game Colours off** has no such glow, as every control follows this setting.
- **Which players' joysticks glow.** If a game's colours name any stick for a player, all of that
  player's sticks keep the dim glow, whatever the switch says. If they name one player and not
  another, the other isn't in the game, so nothing of theirs glows.
- **Your own colours can change which buttons count.** If the colours you painted or imported name
  other buttons than MESH's, or MESH has none, the buttons you named are the ones the game uses.
  That goes for each player you named a button for. LEDBlinky reads them the same way. Changing a
  colour on a button MESH already names doesn't alter this.
- **Boards that list every button.** MAME lists the cabinet's whole panel for every game on some
  boards, so MESH's own colours say which buttons a game uses there. They are Naomi, Atomiswave,
  Chihiro, CPS3, Taito F3, Irem M72, Cave CV1000, ST-V, PGM, PGM 2 and Neo Geo.

## 18.6 Lighting Groups

These set which way a moving effect travels across your panel, and which controls it crosses. The
**Control Panel ▸** button opens the page your panel is laid out on.

**Lighting Travel Direction** is the way a moving effect travels as you look at the panel. Right by
default.

| Choice | How it travels |
|---|---|
| **Wiring Order** | In the order of the rows in Edit Lights. It needs no layout |
| **Right, Left, Down, Up** | Across the panel that way |
| **From the Middle** | Out both ways from the middle |
| **To the Middle** | In from both edges |

**More detail**

- **Where the middle is.** It is halfway across the players' own controls, so Admin Controls on one
  side don't move it. If each player has a panel of their own, each has its own middle.
- **Whether one sweep crosses every player's controls,** or each player's on their own, is set by
  One Control Panel for All Players ([Panel Layout](#91-panel-layout)).
- **Reverse** on an animation turns Right into Left, and From the Middle into To the Middle.
- **Where controls sit.** Every control on a panel you have declared has a place. Special controls
  sit below the buttons, midway across, with a twin-stick pair either side of them, until you place
  them in a layout editor.
- **If a light has no place,** such as one for a player with no panel declared, the whole sweep
  follows Wiring Order. A case ring then counts as one step. Health Checks names the light and what
  would place it.
- **On a GP2040-CE,** a button with only a reactive LED and no place is left out of the sweep. The
  other lights keep their direction.

### Which Controls Join the Wave

A switch for each group says whether a moving effect crosses it.

| On by default | Off by default |
|---|---|
| Movement, Game Buttons, Misc Buttons, Case Lights | Special Controls, Admin Controls, Other Lights |

The lights of a group switched off all show one colour while the rest of the panel sweeps. That
colour can change as the animation plays, and a strip still moves within itself.

If you turn on a group that has a light with no place on the panel, the whole sweep follows Wiring
Order. Other Lights usually does this.

An Admin Control has a place only once you put it in a layout editor. A light with no control has
one only if its board reports it.

### What Each Control Group Does

This is **Advanced only**. It sets what each group of controls shows in a game, how bright it is and
what a pressed button does. The groups are the seven above, and Unused Game Buttons.

The table has a line for each group, with what it shows during a game, its brightness and what a
pressed button shows. Point at a line to see what the group covers. The one you pick stays picked
while MESH runs. Pick one, or move between them with **‹ Previous** and **Next ›**, to see its
settings under the table, with a sentence saying what it does now. Movement is picked first. The
three buttons above the table open Lights on Unused Controls, Games Missing Colours and Global
Brightness.

![What Each Control Group Does, the table of groups.](manual/images/lighting-groups-table.png)

**During a Game** is what the group's lights show while a game runs.

| Choice | What shows |
|---|---|
| **Game Colours** | The game's colour for each control. If it has none, Lights on Unused Controls and Games Missing Colours decide |
| **One Colour** | One colour on every light in the group, whatever the game asks for. White to start with |
| **An Animation** | One animation across the group's lights, any the idle picker offers, with Direction, Test, Edit and + New. Test plays it once on every light, not on the group's alone |
| **Its Own Effect** | The effect set for these lights on [Effect Stacks](#17-effect-stacks), with a link there |
| **Dark** | Nothing. The lights stay dark while a game runs |

Movement, Game Buttons, Misc Buttons and Special Controls start on Game Colours. Admin Controls,
Case Lights and Other Lights start on Its Own Effect. Unused Game Buttons starts on Unused Controls
Setting, its name for Game Colours.

Two switches go with these choices.

- **Use a Fallback Colour Where the Game Gives None**, under Game Colours, fills the lights the game
  gives no colour with one of yours. The game's own colours still win. Off by default, with the
  colour greyed.
- **Show the Game's Colours Where It Gives Them**, under An Animation, keeps the game's colours on
  the controls it names, with the animation on the rest. On by default. Unused Game Buttons and
  Other Lights don't have it.

**Brightness** is how bright the group is, in games and between them. **Follow Global** is on by
default and shows Global Brightness beside its name. Off, the scale sets the group's own brightness
from 0% to 100%, whatever Global Brightness is. At 0% the lights are dark.

**When Pressed** is what the group's lights show while their button is pressed in a game. Case
Lights and Other Lights read **No buttons** instead, and Unused Game Buttons reads **Set on Game
Buttons**.

| Choice | What a pressed button shows |
|---|---|
| **Nothing**, the default | Its usual look |
| **Inverted** | The opposite of its colour. A white light goes dark, a dark one goes white and a mid grey hardly changes |
| **One Colour** | A colour you pick |
| **Dark** | Nothing. Its light goes out |
| **Burst** | A colour you pick, with a ring of it sent out across the panel. It fades as it goes, within about half a second |
| **Small Burst** | The same on only the buttons beside it, for a quarter of a second |

**Unused Game Buttons React to Presses**, on Game Buttons, lets the buttons a game doesn't use react
too. It shows once Game Buttons has a look other than Nothing. Off by default.

**During a Game, more detail**

- **Unused Game Buttons** is the play buttons the running game doesn't use, from 1 to 8. You can
  give them an effect of their own while the buttons in use carry the game's colours. Its first
  choice, **Unused Controls Setting**, leaves them to Lights on Unused Controls. Every other kind of
  control a game doesn't use always follows that setting. As these buttons change with every game,
  they aren't in Which Controls Join the Wave.
- **Admin Controls and Case Lights** keep their own effect as no game's colours in MESH name an exit
  button or a case strip. If you paint one yourself, its colour shows.
- **Other Lights** covers marquees, trim and anything else with no control. It has no Game Colours
  choice, as a game can't name one of these.
- **What Its Own Effect shows at rest,** before you change it, is in this table.

  | Light | Effect | At rest |
  |---|---|---|
  | An admin button | Default Admin | White, or off if the light is only on or off |
  | A light with no control | Default Other | The same |
  | A Pixelcade Pulse with no control | Default Pixelcade Pulse | Off |
  | Any other control | Default Controls or Default Start Button | The game's colour, if it has one |

- **In a game with no colours,** a fallback colour takes the place of the palette, even under Leave
  the Panel Dark. One Colour, An Animation and Dark work in those games too. Under Its Own Effect,
  the palette shows on the controls it covers. The exception is Unused Game Buttons under Leave the
  Panel Dark, as MESH doesn't know which buttons are unused.
- **Picking a colour.** Choose one by name, or press its square or **(custom)** for the colour
  picker. A colour with no name shows its hex.

**Brightness, more detail**

- The box takes a whole number from 0 to 100. Anything else goes back to the value before. With
  Follow Global off, the scale starts at Global Brightness.
- A group set to Dark has no brightness to set.
- A group saved in an older version, as a share of Global Brightness, shows the brightness that
  gives. It is saved as its own figure at your first change.

**When Pressed, more detail**

- **Which lights react.** Only those on a USB board do. That is an Ultimarc board, a LED-Wiz, a
  Pinscape, a Brook x RPEG or a GP2040-CE. Lights on a network controller or an Adalight strip
  don't.
- **What it goes over.** A press look lies over everything else on the light, game colours and
  flashes included. The group's brightness still applies. No light reacts while a launch, exit or
  pause animation plays.
- **A quick tap** still shows, as each look is held a tenth of a second after you release the
  button. A turbo button reads as one steady look. It sends a burst at each press, at most eight at
  once.
- **Where a burst goes.** It crosses the lights that join the wave and have a place on the panel,
  from the board or from your own layout. If each player has their own panel, it stays on that one.
- **What MESH can hear.** It hears the controls your [Input Maps](#input-map)
  name, and a keyboard panel's keys. A player with no Input Map is heard on their keyboard keys
  alone. A line under the choices says which presses MESH hears.
- **Read Button Presses Outside MESH.** Keys and mouse buttons need this on while a game is in
  front. If your panel needs it, MESH asks whether to turn it on as you set a group to react. When
  you set the last group back to Nothing, it asks whether to turn it off, unless a combo or a gun's
  trigger needs it ([Button Presses](#button-presses)).
- **If LEDBlinky lights the LED controllers during play,** the choices are greyed, with the reason
  and a link.
- **If a press lights nothing,** open the [Input Monitor](#225-input-monitor)
  after a game. Its Press Reactions lines say whether MESH read presses in that game. The first
  presses are listed under their device, with the control each one named.

## 18.7 What every animation row has

The rows that play an animation share these controls, which show only while the row's switch is on.
Animation and Direction are hidden while the row plays a rotation or each light's own effect.

| Control | What it does |
|---|---|
| **Animation** | Picks the animation. Type any part of a name to narrow the list, or click it to see them all. Each name is marked Official or Custom |
| **Test** | Plays the animation once on your lights, at its own speed |
| **Edit** | Opens the animation in the Lighting Animation Editor, in its own window |
| **+ New** | Starts a new animation of your own from a pattern |
| **Direction** | Normal, or Reverse. Greyed for an animation that has none |
| **Fade** | Softens an animation that travels, from 0 to 2000 ms. 0 plays it as it was made |
| **Fade In** | Fades what the lights showed to dark before the animation starts. On by default |
| **Fade Out** | Fades the end of the animation to dark, then brings up what plays next. On by default |

Fade In and Fade Out are on the start-up, shutdown, launch and exit animations. Speed is on the
idle, attract and paused ones.

**+ New** shows each pattern with a strip of its colours. Pick one, change any colour or setting in
the editor, and the row plays it once you save.

| Patterns | How they play |
|---|---|
| Sweep, Chase, Colour Chase, Wave | Travel across the panel |
| Pulse, Breathe, Two-Colour Swap, Fade Up, Flash | Play on every light together |

**More detail**

- **The animation list** puts those made for that moment first. On the start-up, shutdown, launch
  and exit animations, it leaves out any with a cycle too long for them. Picking another animation
  puts Direction back to Normal.
- **Edit** is greyed for a built-in animation, as it has no colours to edit. An official one opens
  as a copy ([Animations](#153-animations)).
- **Fade** looks the same on every controller, as MESH does it. The start-up, shutdown, launch and
  exit animations start at 150 ms.
- **How long Fade In and Fade Out take.** Each takes the time in the Fade box, and never less than
  0.3 seconds. The animation starts that much later.
- **What Fade In and Fade Out leave alone.** A light already showing what comes next stays as it is,
  so Fade In Green runs into a game's colours with no gap. A light that is only on or off can't dim,
  so it switches at the darkest point. Test never fades in or out.
- **Import Shared File**, in + New, adds animations another MESH user shared with Share Data. If you
  add only one, it opens in the editor.

## 18.8 When another program lights the LED controllers

Settings > Hardware Control can give your LED controllers to another program for some or all of the
time. The rows here for that time are then held off, and a line at the top of the section says why,
with a **Hardware Control** button. Each row but the two combo ones has a Locked mark too.

| Who lights the LED controllers | What is held off here |
|---|---|
| MESH during play, [LEDBlinky](#ledblinky-2) between games | The start-up and shutdown animations, When the Frontend Closes, Idle Animation, Attract Animation and Frontend Preview Time |
| LEDBlinky during play, MESH between games | In-Game Default, Per-Game Overrides, the launch, paused and exit animations, Combo Animations in Games and Combo Animations On Top |
| Another program all the time, or none | All of these but the two combo rows |

[LEDBlinky](#214-ledblinky) explains the two ways of sharing.

---

# 19. The Emulators tab

The Emulators tab tells MESH where your emulators are. MESH can then follow your games, install the
[MSOP Plugin](#msop-plugin) into MAME and know when a game is paused.

It has a page each for MAME, RetroArch, Dolphin, DuckStation, Flycast, Keisho, Namco 2x Systems,
PCSX2, Supermodel and TeknoParrot, all in both modes. **Search emulator settings**, beside the tabs,
finds a setting on any page. In a narrow window, use the arrow at the edge of the tabs, or the mouse
wheel, to reach the rest.

**More Information** on each page lists the variants of the emulator MESH supports, how MESH tells
which one a folder holds, and which to use. All but RetroArch's say if U-Shoot or DemulShooter gives
that emulator's outputs too. Where MESH gives the same outputs, use MESH for most emulators, as
nothing else has to be set up ([Which emulator to
use](#34-which-emulator-to-use)).

## 19.1 Adding your emulators

Every page but MAME's and TeknoParrot's works in the same way.

1. Turn on the switch at the top, such as **Dolphin Integration**. Each is off by default.
2. Press **Search**, or **Browse** to the emulator's folder. If you type it, MESH reads it as you
   type or once you leave the box.
3. If you have another copy, press **+ Add Another**. MESH holds up to nine of each emulator.
4. Read the line under each folder, which says what MESH found there. **Open Folder** opens it.
5. Press **Set Up**, if the page has it ([Set Up and Remove](#192-set-up-and-remove)).

On the Dolphin, DuckStation, Flycast, Keisho and Supermodel pages, that line names the variant, such
as Dolphin (Nixxou). It is green if the emulator sends MESH its outputs, and amber if it doesn't,
with what you can do about it. Mainline Dolphin's is neither while Lightgun Outputs is on, as MESH
reads its games itself. Diagnostics > [Health Checks](#221-health-checks) says the
same for each folder you set, while the page's switch is on, with a button to the page.

**Search** gives each copy it finds a row. It fills an empty row first, and leaves a folder you have
already set alone.

**Each folder has a name,** beside it. MESH names it after the folder, such as PCSX2, and a second
one of that name is PCSX2 2. The name follows if you change the folder, until you type one of your
own. Clear it to have the folder's name again.

**Where Search looks**

| On Windows | On Linux and macOS |
|---|---|
| A copy that is running | A copy that is running |
| The Emulators folder of LaunchBox and BigBox, RetroBat, ES-DE, HyperSpin, RetroFE or CoinOps | Your home folder, and its Desktop, Downloads and Applications folders |
| The usual install folders on every fixed drive | On macOS, the Mac's own Applications folder |
| Your Desktop and Downloads folders, except for MAME and RetroArch | |

On Linux and macOS, MAME's Search looks only for a running copy and in MAME's usual install folders.
It leaves out Batocera's own MAME. [MAME on Batocera](#mame-on-batocera) shows
how to add it.
RetroArch's and PCSX2's look only in the folders where those keep their settings. The Setup Wizard's
Search does the same as each page's.

**More detail**

- Search uses the frontend folders set under Settings > MESH >
  [Frontend](#frontend-1), or the ones MESH finds. It fills the rows in the order
  of their paths. TeknoParrot has one folder, so a running copy comes first there.
- On Linux and macOS, a folder counts if its name starts with the first word of the emulator's, and
  it holds the program, its AppImage or a settings file MESH can read. Search passes over a copy
  running as an AppImage, as its folder goes when it closes.
- On macOS, you can also type the path of Keisho.app or Flycast.app, which counts as the same copy
  as its `Contents/MacOS` folder. Search passes over a copy that macOS runs from a temporary place.
- If Search finds more copies than there is room for, it says how many it left. At nine, + Add
  Another is greyed with the reason. In the Setup Wizard, a MAME in MESH with no row there counts
  too.
- A folder that an earlier row already has is marked in red, and MESH ignores that row.
- Removing a row asks first if a folder is set. The first row always stays.
- If Output Interception or Serve Windows Output in [Hardware
  Control](#212-output-routing) stops MESH reading the way an emulator sends, MESH
  can't hear it. The page says so, unless it is Namco 2x Systems. Set Up is then greyed, unless it
  can move the emulator to the network, as it can for Keisho and a newer Supermodel.
- Each page links to the emulator's GitHub page, and to its website if it has one.

## 19.2 Set Up and Remove

An emulator often needs one of its own settings changed before MESH can hear it. **Set Up**, at the
top of the page, changes it for you in every folder you have set, or for RetroArch in the first one.
**Remove** puts it back as it was.

| Page | What Set Up turns on |
|---|---|
| RetroArch | Network Commands, for [Game Pause](#game-pause-on-retroarch) and a game's first play |
| Dolphin and DuckStation | The outputs of Nixxou's build, on Windows |
| Flycast | Its outputs, and those of the Flycast core in each RetroArch on the RetroArch page |
| Keisho and Supermodel | Its outputs. It sets the port to 8000 where they go over the network |
| PCSX2 | What [Game Pause](#game-pause-on-pcsx2) and [Lightgun Outputs](#lightgun-outputs-on-pcsx2) need |
| TeknoParrot | Enable Outputs in each game that has it off, on Windows |

Namco 2x Systems has nothing to turn on. MAME's page has its own switches for the MSOP Plugin and
MAME's settings files ([MAME](#194-mame)).

Close the emulator before you press either one, as it can save its own settings over the change.
MESH refuses both while it runs. Set Up has a green edge while there is something to turn on. Once
every folder is set up, only Remove is left. It turns the setting off even if you turned it on
yourself, except in a [TeknoParrot](#1913-teknoparrot) game.

MESH changes these settings only when you press one of the two, press Set Up on Home, or finish the
Setup Wizard or Finish Setting Up with the emulator's switch on. If the emulator was running then,
Home offers its Set Up once it closes.

**More detail**

- MESH keeps a copy of each file beside it first, named `<file>.mesh-backup-<date and time>`. It
  changes only the lines of that setting and its port, and leaves a setting you made for one game as
  it is.
- If there is no copy to put back, Remove turns the setting off.
- MESH never makes a settings file for an emulator. If there isn't one yet, the line asks you to run
  the emulator once.
- Set Up is greyed, with the reason in its tooltip, while the page's switch is off, it needs a
  folder, or there is no settings file yet. PCSX2's needs no folder, as MESH looks where PCSX2
  usually keeps its settings. Nor does Flycast's if one of your RetroArch folders has its core.
- Set Up is also greyed for mainline Dolphin and mainline DuckStation. On Linux, Dolphin's page has
  no Set Up. Nixxou's build is the one with `MameOutputSender.exe` beside it, and it runs on Windows
  only.
- Flycast's Set Up needs RetroArch closed too if it has the core to change, as RetroArch saves the
  core's options when a game closes. The core needs to have run a game once.
- A Supermodel that sends its outputs as Windows messages can keep Set Up beside Remove. It changes
  `win` to `net`, which sends them over the network.
- A Keisho that sends its outputs as Windows messages needs nothing changed, so its Set Up is
  greyed. If Output Interception or Serve Windows Output has MESH read the network alone, Set Up is
  ready, and moves it to the network.
- Only one program can send on port 8000 at a time, so please close one game before you start
  another.

**If an emulator stops being set up,** MESH tells you. Each time it opens, it checks the emulators
in the table above, your frontends and the Sinden software. If one has changed, you get a
notification, and Home says what changed ([A program no longer set up for
MESH](#a-program-no-longer-set-up-for-mesh)).

## 19.3 Games MESH reads from memory

Some lightgun games send no recoil or ammo of their own. MESH reads them from the emulator's memory
instead, a hundred times a second, and sends each shot to your guns and lights. It changes nothing
in the game.

| Emulator | Its games | Works on |
|---|---|---|
| [Dolphin](#lightgun-outputs-on-dolphin) | 32 Wii games, 11 of them by the gun's trigger in place of its ammo | Windows and Linux |
| [Flycast](#lightgun-outputs-on-flycast) | Six Naomi games | Windows and Linux |
| [PCSX2](#lightgun-outputs-on-pcsx2) | 14 PlayStation 2 games and four arcade games | Windows, Linux and macOS |

**Lightgun Outputs**, on each of those pages, turns this on or off. On by default. The line under it
names the game and its players, or says why MESH reads nothing.

**More detail**

- A shot is the ammo falling by one, two or three. A new stage, another weapon or a loaded save
  state can read as one if it lowers the ammo by as little. A reload or a pause kicks nothing.
- MESH sends nothing for a game it reads while another game is running in MESH. It also sends
  nothing if the emulator was already running the game before your frontend's launch. That is only
  for a launch MESH knew by its title, by your own platform or, on Flycast, by a platform it runs.
  The [Frontend Monitor](#226-frontend-monitor) says so.
- If MESH can't read a game, each lightgun keeps its own recoil. That is when the emulator's
  Integration or Lightgun Outputs is off, PCSX2's PINE is off, or the game isn't in the tables. On
  Dolphin and PCSX2, MESH first gives your guns the platform's Game Start Settings.
- While a pinball table named by DOF's log is running, MESH sends nothing for the game, and the line
  under the switch and Health Checks say so. Once the table ends, the game's next shot or change
  starts it.
- If a game's life changes too fast to be a life, MESH stops sending its life and damage until you
  start the game again, and Health Checks says so. The recoil and ammo carry on.
- Each game's addresses are in a file of its own, in the `Dolphin`, `Flycast` or `PCSX2` folder of
  `memoryoutputs` in MESH's data folder. A file of the same name in your User folder replaces it
  whole. After you change one, turn Lightgun Outputs off and on again. Health Checks names a file
  MESH can't read, and why. In a file for PCSX2 or Dolphin, each player needs a `Port` of their own.
- On PCSX2 and Dolphin, MESH numbers each player's outputs by the USB port or Wii Remote that their
  gun is on. In Starsky & Hutch, player 1's gun is on port 2, so [Player
  Seats](#player-seats-and-gauge-max) in the game's output profile gives those
  outputs to player 1.

## 19.4 MAME

**Mode: Basic and Advanced.**

Each copy of MAME you have is a box under **MAME Integration**. In it you say where that MAME is,
whether it gets the MSOP Plugin, and how it sends its outputs. For most setups, set the folder,
leave the rest as it is, and press **Install** on **MSOP Plugin Status** above.

**Search**, above the boxes, finds the MAMEs on your computer. It fills an empty box first, then
adds a box for each other MAME it finds. A MAME you have already set stays as it is.

![Emulators > MAME.](manual/images/emulators-mame.png)

**+ Add Another MAME Folder** adds a box, up to nine. The red bin removes a box with all of its
settings, and asks first if a folder is set. The page always keeps one.

### Each MAME's settings

**The switch before the title** turns this MAME on or off. On by default. While it is off, the next
install takes the plugin out of this MAME, with any files MESH wrote for Legacy off-screen reload,
and leaves the rest of it alone. The arrow opens the rest of the box. Its description, its folder
and Enable MSOP Plugin show either way.

**Description** is the name MESH uses for this MAME, such as in Launch ROM Using. MESH names it
after its folder, or after RetroBat's folder for the MAME inside RetroBat. One set to Custom is
named after the folder its program is in. Type a name of your own to change it, or clear it to have
the folder's name again. A name that is only MAME's own, such as MAME or MAME 2, is left out of
those places, which then say MAME Instance 2 alone.

#### The folder

**Browse** or type the folder that holds MAME's program, such as `mame.exe` or `mame64.exe`. It
needs its `plugins` folder too, and MAME 0.200 or later. If you type it, MESH reads it once you
stop or leave the box, and the line under the box says it is checking until then. Each path has its
own **Browse** and **Open Folder**.

**Directory Structure** is how that MAME's folders are laid out.

| Choice | Use it for |
|---|---|
| **Standard** (default) | A MAME with everything in one folder |
| **RetroBat** | RetroBat's MAME. MESH picks this by itself when you set a RetroBat folder, and says so |
| **Custom** | A MAME with its folders in different places. It has a box each for `mame.exe`, `mame.ini`, `plugin.ini`, the ini folder and the plugins folder |

**ROMs Folder** is optional. MESH fills it in from `mame.ini`, or with RetroBat's `roms\mame`
folder, and uses it for **Play** on Games > MSOP Games.

**More detail**

- **Before you install the plugin into RetroBat's MAME,** set MAME's emulator to `mame64` in
  RetroBat, under Per System Advanced Configuration, and start a MAME game once. If MESH can't find
  `mame.exe` in your RetroBat folder, that isn't done yet.
- An update of RetroBat or its MAME can overwrite MESH's changes. If it does, press Update or
  Reinstall on Home.
- For Batocera's MAME, choose Custom and type the paths in
  [MAME on Batocera](#mame-on-batocera).
- The layout you pick stays until you change the folder. Custom's paths are kept if you move to
  another. Search never fills a box set to Custom.
- An `ini` folder is optional. MESH makes one when a setting needs it. If Custom's ini folder is
  blank, MESH uses the `ini` folder beside MAME's program.
- **MAME Version** shows what MESH found. **Input Mode** under it is how this MAME reads a player
  when the player's encoders don't say, from its `joystickprovider` setting. DirectInput reads the
  board's own button numbers, and XInput reads Xbox gamepad buttons. Each player's own Input Mode is
  on Control Panel ([Panel Layout](#91-panel-layout)).

#### Enable MSOP Plugin

This puts the plugin in this MAME, so that its games report their state to MESH. On by default.
**MSOP GitHub** opens the plugin's page.

- **On** puts the plugin in at the next install.
- **Off** takes it out at once. Please close MAME first. While MAME runs, the switch turns back on
  and the line under it says why.

**More detail**

- Turning the switch on or off sets MAME Output Mode back to Network, or to the one mode every MAME
  is kept on.
- Off takes the plugin's files out, with any INI files MESH wrote for Legacy off-screen reload.
  Yours stay. It also sets `stateoutput` and `offscreenreload` to 0 in `plugin.ini`. `mame.ini`
  stays as it is.
- If another MAME with the plugin on uses the same `plugins` folder, the plugin's files stay. If it
  reads the same `plugin.ini`, the plugin stays on there.

#### MAME Output Mode

This is how MAME itself sends a game's [outputs](#outputs). **Network** is the
default, and MESH and MSOP 9.4.4 and later recommend it for every MAME, with the plugin or without.
A change reaches MAME at the next install or update of the plugin.

With the plugin on, this is what each choice does.

| Mode | MAME 0.289 and later | MAME 0.288 and earlier |
|---|---|---|
| **Network** | MAME sends the game's own outputs on port 8000. The plugin sends its own to MESH | MAME sends both on port 8000 |
| **Windows** | MAME sends the game's own outputs as Windows messages. The plugin sends its own to MESH | MAME sends both as Windows messages |
| **None** or **Console** | MAME sends nothing, and the plugin sends everything to MESH | The same, with MSOP 9.4.0 or later |

Some programs need a certain mode.

- **DOFLinx.** Please keep Network, as its MAME plugin needs it.
- **Hook Of The Reaper and QMamehook.** These listen only on port 8000, and can't read Windows
  messages. With the plugin on and MAME 0.289 or later, pick None or Console, so they get the
  plugin's own outputs as well as the game's. With the plugin off, or on MAME 0.288 and earlier,
  keep Network. If either is set up and a MAME is on Windows, **Install** says **Conflict** and is
  greyed until you pick another mode.

**What other programs get.** Some outputs are made by the plugin, such as `MSOP_P1_LampStart` in
bel, hotd, jpark, vcop and vcop2, which it reads from MAME's lamps. Where the plugin sends to MESH,
another program gets them only from MESH.

- With the mode on None or Console, or on Windows with MAME 0.289 or later, MESH serves every output
  on port 8000 while the plugin is connected, apart from those it takes from DOF. A program that
  connects during a game is sent each output's value as it stands.
- With it on Windows and MAME 0.288 or earlier, turn on **Serve Network Output** on Settings >
  Hardware Control to have MESH serve them there.
- With it on Windows and MAME 0.289 or later, the game's own outputs are left out if Output
  Interception is Exclusive with Network preferred, as MESH doesn't hear them. A program that reads
  only Windows messages gets the game's own outputs from MAME, and none of the plugin's.
- With it on Network, MAME has port 8000. On MAME 0.289 and later, a program there gets the game's
  own outputs alone. **Serve Windows Output** on Settings > Hardware Control sends every output,
  apart from those from DOF, to a program that reads Windows messages, such as MAMEhooker. No MAME
  with the plugin on may be on Windows, no other MAME that sends Windows messages may be open, and
  Output Interception has to prefer Network, which it does by default.

You choose the mode in Advanced mode, where **Keep Every Instance on the Same Output Mode** sets
every MAME to one. That is off by default. Basic mode shows the mode, and says if it was chosen in
Advanced.

**More detail**

- With the plugin on, any mode but Network has a note that says what it changes. Windows is greyed
  on Linux and macOS.
- You can also make state outputs of your own on None or Console, as the plugin sends every one.

**RetroBat's Ignore INI File.** If this RetroBat setting is Yes, MAME reads no `mame.ini` and no
game's own `.ini`, and sends no outputs itself, whatever mode you pick. With the plugin on, the
plugin sends everything to MESH, which needs MSOP 9.4.0 or later on MAME 0.288 and earlier. With the
plugin off, MESH hears nothing from that MAME. The mode you picked is kept for when it is No again.

A note under the choices says when it is Yes, and Health Checks names that MAME and each game that
has it on its own. **Turn Off Ignore INI File** sets it to No in RetroBat's settings, for all of
MAME and for each of those games. **Restore Setting** puts it back.

Please close RetroBat first, as MESH changes nothing while it runs. MESH changes the setting in
RetroBat's own file and in EmulationStation's, wherever it is, and nothing else in them. It keeps a
copy beside each first.

#### MAME Off-Screen Reload Compatibility

Some lightgun games reload when you shoot off the screen, and this helps those that can't do it by
themselves. If you are unsure, please leave it at None.

| Choice | For |
|---|---|
| **None** (default) | A game that needs no help, or a cabinet with no lightgun |
| **Command Line -offscreen_reload (Legacy)** | MAME 0.200 to 0.284 |
| **Off-Screen Reload Helper Plugin (Modern)** | MAME 0.285 and later |

Legacy isn't offered on MAME 0.285 or later, and a MAME on it moves to Modern when you update to one
of those. If Legacy can't take effect, a line under the choices says why ([When Legacy has no
effect](#when-legacy-has-no-effect)).

### If MAME starts before MESH

With the plugin on, please have MESH running before you play. **Start MESH Automatically on Login**
and **Closing MESH Hides it to the Tray**, on Settings > MESH, keep it running for you.

If you start MESH after the game, pause and unpause the game, and the plugin tries to reach MESH
again.

**More detail**

- The plugin tries as the game starts, 10 seconds later, and a last time 30 seconds after that. The
  first try is hidden by the game's loading. MAME's screen says `MESH IS NOT RUNNING` after the
  second try and `MESH NOT FOUND` after the last, once each time you run MAME. It tries again at the
  next game, a reset or an unpause.
- If MESH closes during a game, the plugin tries once more 30 seconds later.
- A game the plugin has nothing for gets only the first try. So does the next game in the same MAME,
  if MESH was connected earlier.
- On MAME 0.288 and earlier with Network or Windows, MAME sends the outputs itself, so none of this
  applies.
- On some PCs, security software makes each try hold MAME for about 2 seconds, so you may see a
  brief hitch while MESH is closed. If it keeps coming back, please update the plugin.

### Control Remap Following

This box, on the MAME and RetroArch pages, says whether MESH follows the controls you remap in that
emulator's own menus. Game colours then land on the buttons you play with. MESH reads MAME's `.cfg`
files and RetroArch's `.rmp` files.

**Control Remap Setting** opens its switch, on Lighting > Settings.

### MSOP Plugin Status and Automatic Updates

**MSOP Plugin Status** is at the top of the page while any MAME has Enable MSOP Plugin on. It shows
the installed and latest version and date of the plugin and its database, and a row for each MAME.
It starts folded, with its buttons still in view.

![MSOP Plugin Status with Automatic Updates and the release channel.](manual/images/emulators-msop-status.png)

- **Install** is the same button as on Home. It can also say **Update**, **Reinstall** or
  **Downgrade**, or **Offline** if it will install from files MESH downloaded before. A line under
  the heading follows an install as it runs.
- **Uninstall** takes the plugin out of every MAME, with any INI files MESH wrote for Legacy
  off-screen reload. Yours stay. It asks first, and shows while a MAME has the plugin and no install
  is running. If an install starts before you answer, the plugin stays in.

**Automatic Updates** decides whether MESH updates the plugin as it starts.

| Choice | What happens |
|---|---|
| **Ask me** (default) | MESH asks the next time there is something to do, and remembers a yes or a no. "Just this once" has it ask again next time |
| **On** | MESH updates without asking, and takes the plugin out of a MAME that has it switched off. The Setup Wizard's **Automatically Install and Update the MSOP Plugin** picks this |
| **Off** | MESH never updates by itself. Home still shows when there is an update |

**Release Channel** is which release Install and Update use.

- **Stable** is the default, and the one most people should use.
- **Beta** gets new games first but may be unstable, so MESH asks before it switches. It shows only
  while there is a Beta. If Stable's plugin is newer, MESH offers to switch back.

The command line's update commands follow the channel too.

The line under it says whether the plugin is connected, and whether MESH is serving port 8000,
reading it or waiting for it. Health Checks says the same.

**More detail**

- You always start the first install yourself.
- An automatic update waits, and says why, while MAME runs, while a [hooker
  program](#hooker-program) you haven't chosen has the outputs, or if a MAME has a
  newer plugin than the published one. It also waits if MESH can't read a plugin file or can't tell
  whether MAME is running.
- With **On**, a game you save on Games > MSOP Games is installed at once, or once MAME closes
  ([Writing MSOP game profiles](#82-writing-msop-game-profiles)). If another install is
  running as MESH starts, the update waits for it.
- An automatic update writes to a hooker program's folder only if MESH has put files there before.
  It replaces the INI files of the same name there, but leaves the one for an output profile of your
  own. If that program is no longer the one you chose, it deletes every supported game's INI file
  there. A file you changed is copied to `Backups\Hooker Files` first ([Hardware
  Control](#using-an-external-program)).
- Home's Update works whatever you set here. It starts at once, and asks only about settings files
  that need a change and any [conflicting files](#conflicting-ini-files-and-lua-scripts).
- On Windows, MESH doesn't read port 8000 if Output Interception leaves out the network.

### The MAME Settings Files window

The plugin runs only if two of MAME's own settings files say so. `mame.ini` needs plugins on, and
`plugin.ini` needs `stateoutput` on. MESH also sets the output mode you picked. The first time one
of these files needs a change, MESH shows you this window. It lists every file of every MAME, with a
tick, its path and the changes MESH would make.

![The MAME Settings Files window, with each change ticked.](manual/images/emulators-mame-files.png)

- **Apply the Ticked Changes** makes them.
- **Untick a file** to leave it as it is. That MAME's games may then not report to MESH, and Home
  and Health Checks say so.
- **Change Nothing**, or closing the window, is the same as unticking every row.
- **To make a change yourself,** untick the row and edit the file to match what it says. The row
  won't come back.

| The row says | What it means |
|---|---|
| Set plugins to 1 | In `mame.ini`. Lets MAME load plugins at all. |
| Set output to a mode, or Add output and a mode | In `mame.ini`. The output mode you picked for this MAME. |
| Add a folder to pluginspath | In `mame.ini`. MAME doesn't look in this MAME's `plugins` folder, so MESH adds it at the end of MAME's list. |
| Set stateoutput to 1 | In `plugin.ini`. Turns the plugin on. |
| Set offscreenreload to 1 or 0 | In `plugin.ini`. Follows your off-screen reload choice. |
| Create it by running mame -createconfig | `mame.ini` is missing. MAME writes a fresh one, then MESH sets the lines above. Your other files stay as they are. |
| Create it with MAME's default plugin list | `plugin.ini` is missing. MESH writes MAME's standard list and turns the plugins on. |
| "mame.ini or plugin.ini (RetroBat BIOS overlay)" | RetroBat's second copy, which it loads to start a game. It gets the same settings, and MESH makes a short one if there is none. |
| Set stateoutput to 0, with a line that MSOP is being removed | The plugin is being taken out of this MAME. `mame.ini` is left as it is. |

**When it opens**

- During an install or update you start yourself, if a file needs a change.
- The first time an automatic update reaches a MAME. After that it makes its changes without asking.
- Shortly after MESH starts, if a MAME that has the plugin needs a change.
- Each time a file that MAME reads from another folder than its own needs a change. This is the only
  kind the Setup Wizard's Finish asks about.

Otherwise the Setup Wizard's Finish makes its changes without asking, as do an install from the
command line and turning off Enable MSOP Plugin. An install from the command line leaves a file in
another folder as it is, and says so.

**A no is remembered.** Each file has a switch in its MAME's box, under **MAME Settings Files**.
Unticking a file turns its switch off, and automatic updates and the check as MESH starts then leave
it alone. An install or update you start yourself still lists it, unticked. All are on by default,
RetroBat's two second copies' included, and you can turn one back on at any time.

**If MAME doesn't load the plugin,** that MAME's box says which file or folder stops it, and Home
and Health Checks point you to it. An install or update from Home puts it right once every file it
lists is ticked.

If the box finds nothing wrong, start the game from MAME itself and continue past its warnings, as
the plugin starts only then. If it works there, your frontend may start MAME in another folder with
its own settings files, or with `-noplugins`.

**If MAME finds a second copy of the plugin,** the box names it and offers **Remove Extra Copy**. It
can be in another folder on `pluginspath`, or deeper in the same plugins folder. Please close MAME
first, as it writes `plugin.ini` again as it closes. MESH asks, with both copies' versions, then
moves the extra one to a backup in MESH's own data folder. **Restore Extra Copy** puts it back.

**If a file couldn't be changed,** a second message says why, as do that MAME's box, Home and Health
Checks. If it changed while the window was open, run the install or update again. If it is
read-only, make it writable first.

**More detail**

- MAME can read these files from another folder than its own, such as its `ini` folder or one its
  `inipath` names. MESH changes the ones MAME reads, and the box names them if they aren't in the
  MAME folder.
- MAME can read more than one `mame.ini`. MESH changes each setting in the one MAME takes it from,
  once it can read MAME's version, as that can decide which.
- For a Custom MAME, MESH changes the `mame.ini` and the `plugin.ini` in its boxes. The box here
  says if MAME by itself reads others.
- If the box says no `mame.ini` or no `plugin.ini` is picked, please pick it first.
- A file that two MAMEs read has one row, which names both.
- If a file is a symbolic link, MESH changes the file it leads to and the link stays.
- MESH moves an extra copy only if its own `plugin.json` says it is the MSOP Plugin. It takes the
  copy's extra `stateoutput` line out of `plugin.ini` too, and Restore Extra Copy puts both back.
- If another MAME on this page uses the extra copy's folder, the box asks you to take that folder
  off `pluginspath` in `mame.ini` instead.

### Conflicting INI files and Lua scripts

A file named after a game that MSOP supports can get in the plugin's way. MESH looks for them
shortly after it starts and after each install or update, names the games, and asks before it
deletes anything.

| What MESH finds | What it asks |
|---|---|
| A game's `.ini` that names a Lua script, such as in an `autoboot_script` line | **Conflicting INI Files Detected**, whether to delete the INI files. The script stays |
| A game's Lua script in MAME's `scripts` or `lua` folder | **Conflicting Lua Scripts Detected**, whether to delete the scripts |

A no is remembered for that MAME. While it still has such files, its box shows **Delete Conflicting
INI Files** or **Delete Conflicting Lua Scripts**, which forget your no and ask again.

**More detail**

- MESH looks for a game's `.ini` in every folder on MAME's `inipath`, and in the ini folder it
  writes to. For RetroBat it looks in its two ini folders.
- Files that MESH itself wrote for Legacy off-screen reload count too, once that MAME no longer uses
  Legacy. MESH looks for them only in the ini folder it writes to. On their own they aren't asked
  about, or named as a conflict on Home, as the next update removes them.

### When Legacy has no effect

With Legacy, MESH writes a small `.ini` for each game, in the ini folder it writes to. MAME 0.200 to
0.284 reads only the first `.ini` it finds for a game along its `inipath`. A file of your own, in
the MAME folder or in that ini folder, can come before MESH's. A line under the off-screen choices
says if Legacy isn't reaching your games, and why.

| Why | What to do |
|---|---|
| RetroBat's Ignore INI File is Yes | Press Turn Off Ignore INI File |
| A `mame.ini` that MAME reads sets `readconfig` to 0 | Set it to 1 |
| The ini folder MESH writes to isn't on MAME's `inipath` | Add it there |
| MAME reads a file MESH didn't write for a game, with no off-screen line or a different one | Health Checks names the games, and says what to set in each file |

After you change `mame.ini`, go to another of MESH's tabs and come back to Emulators with no game
running, and the line is up to date. Picking an off-screen choice again doesn't read `mame.ini`
again.

**More detail**

- For Legacy, MESH never changes or deletes a game's `.ini` that it didn't write. If you have one in
  the ini folder MESH writes to, MESH doesn't add its own.
- When you leave Legacy, the next install or update deletes only the files MESH wrote.
- Health Checks names up to twelve games, then how many more there are. It does so while that MAME
  and its Enable MSOP Plugin are on.
- On RetroBat, MESH checks along the `inipath` that RetroBat's launcher gives MAME.

## 19.5 RetroArch

**Mode: Basic and Advanced.**

With **RetroArch Integration** on and your folder set, MESH gives RetroArch's games their colours.
Once you press **Set Up**, it follows their pauses too, and a game's remap on its first play.

| What MESH reads | What you get |
|---|---|
| RetroArch's playlists | Each game's platform, so console games get the right colours |
| Its remap files | Colours that follow the controls you have remapped in a core ([Control Remap Following](#control-remap-following)) |
| Its answer when MESH asks if a game is paused | The Panel View, Game Paused lighting, Turn Peripherals Off While a Game Is Paused, and a game's remap on its first play ([Game Pause on RetroArch](#game-pause-on-retroarch)) |
| The Flycast core's outputs, and its lightgun games from its memory | Recoil and lights that react to the game ([Flycast](#198-flycast)) |

RetroArch's other cores send no outputs, apart from [Recalbox's `mame0278`
core](#recalbox). For recoil, rumble and lights that react to a MAME game, use
standalone MAME with the MSOP Plugin.

**RetroArch folders** lists each copy of RetroArch you have. The folder is the one that holds
`retroarch.cfg`, or `retroarchcustom.cfg` on Batocera and Recalbox.

| System | Where it usually is |
|---|---|
| Windows | RetroArch's program folder, or `AppData\Roaming\RetroArch` |
| Linux | `~/.config/retroarch` |
| macOS | `~/Library/Application Support/RetroArch/config` |
| Batocera | `/userdata/system/configs/retroarch` |
| Recalbox | `/recalbox/share/system/configs/retroarch` |

The lines under each row say what MESH found, such as remap files and playlists, and where it read
the remaps from. After you change a remap in RetroArch, press **Re-check Folders** to read them
again. It shows once MESH can read a folder.

**More detail**

- A frontend often has a copy of RetroArch of its own, with its own remaps, so please add that one
  too. For a game your frontend launched, MESH uses the first copy with a playlist that knows the
  game. Only the first folder's games can be followed for a pause or on their first play, so please
  put the copy you play with first.
- To follow a remap, MESH needs the game in one of RetroArch's playlists or its history, as that
  tells it the core. If you turned RetroArch's history off, only a playlist does. **Follow
  RetroArch's Control Remaps** has to be on too, which it is by default.
- On Windows, Search counts a running RetroArch only if `retroarch.cfg` is beside it.
- Batocera's or Recalbox's folder has to read here as it does in the table above. If yours
  begins with a drive, such as `C:\userdata`, please type it again.
- MESH changes RetroArch's own files in three places, each time only when you ask and with a copy
  kept first. They are Network Commands below, the Flycast core's outputs from Set Up on the
  [Flycast](#198-flycast) page, and Reset RetroArch's Remaps in [The Standard
  Layout](#the-standard-layout).

### Game Pause on RetroArch

MESH can follow a RetroArch game's pause, for the Panel View, Game Paused lighting and [Turn
Peripherals Off While a Game Is Paused](#device-behaviour). For that,
RetroArch's own **Network Commands** has to be on. It is off by default, and **Set Up** turns it on
in your first folder alone.

With it on, a game your frontend launches also follows its remap on its first play in RetroArch
([RetroArch remaps](#retroarch-remaps)).

The **Game Pause** box has no setting of its own. It says whether it is on there and, while it is,
on which port. That is 55355 unless you changed it.

Network Commands lets other devices on your local network send RetroArch commands.

**More detail**

- You can turn it on in RetroArch yourself, at Settings > Network > Network Commands. The Setup
  Wizard has it too, as **Turn On RetroArch's Network Commands** ([After the
  wizard](#53-after-the-wizard)).
- MESH asks RetroArch four times a second while a game runs that your frontend launched through it,
  or a Flycast core game that MESH hears by itself. With Turn Peripherals Off While a Game Is Paused
  on, it asks 20 times a second while the game is paused, so your devices come back sooner.
- RetroArch doesn't count its menu as a pause. It pauses when another window takes its focus if its
  own **Pause Content When Not Active** is on.
- Set Up is greyed if another file that `retroarch.cfg` includes sets Network Commands, as MESH
  doesn't change that file.
- On Batocera, please put `global.retroarch.network_cmd_enable=true` in `batocera.conf`, as Batocera
  writes RetroArch's file again at each launch. The box names that setting. Recalbox's own settings
  for RetroArch have Network Commands on already.
- Each change in RetroArch's answer is a line on the Frontend Monitor.

## 19.6 Dolphin

**Mode: Basic and Advanced.**

MESH gives recoil in Dolphin's Wii lightgun games in two ways, and they work together. On Windows,
please use Dolphin (Nixxou), as it sends the recoil and rumble of more games than MESH reads. MESH
then adds the ammo count. On Linux, use mainline Dolphin with Lightgun Outputs on. U-Shoot and
DemulShooter don't support Dolphin.

| Way | Works with | What MESH gets |
|---|---|---|
| Dolphin (Nixxou) sends its outputs to MESH | Nixxou's build, on Windows | Recoil and rumble. In some games the gun kicks on each trigger pull instead |
| MESH reads the game itself ([Lightgun Outputs](#lightgun-outputs-on-dolphin)) | Any Dolphin, on Windows and Linux | Recoil, and the ammo count in most games |

Turn on **Dolphin Integration** and set your Dolphin folder. For Nixxou's build, press **Set Up**
too. It turns on that build's EnableMamehookerOutputs setting, which is off by default. Mainline
Dolphin needs nothing turned on, as it sends no outputs.

On macOS, Dolphin keeps a game's memory private, so Dolphin Integration is greyed with that reason.

**More detail**

- Nixxou's build sends its outputs as Windows messages, through `MameOutputSender.exe`.
- The setting is under Core in `Dolphin.ini`. For a portable copy that is in the `User\Config`
  folder beside the program. Otherwise it is in the folder Dolphin names in the Windows registry,
  then `Documents\Dolphin Emulator`, then `AppData\Roaming\Dolphin Emulator`.
- On Linux, a Dolphin folder is one that holds `dolphin-emu` or Dolphin's AppImage. It is optional,
  as MESH reads the games without it. With Lightgun Outputs off, the line under the folder asks you
  to turn it on.
- On Linux, Search looks for a running `dolphin-emu`, in your home folder, and where a distribution
  or the Flatpak puts it.

### Lightgun Outputs on Dolphin

[MESH reads](#193-games-mesh-reads-from-memory) the Wii lightgun games below from Dolphin's memory, with
mainline Dolphin or Dolphin (Nixxou). You change nothing in Dolphin.

**Lightgun Outputs** is on by default, and greyed while Dolphin Integration is off. The line under
it names the game and each player's Wii Remote, or says why MESH reads nothing, such as Dolphin
running as administrator.

In these games, MESH reads each shot, and the ammo count where the game gives one. They are the US
discs and WiiWare titles.

| Game | ID | Players |
|---|---|---|
| Attack of the Movies 3-D | S3AE5G | 2 |
| Big Buck Hunter Pro | SBQE4Z | 2 |
| Chicken Shoot | RCSE20 | 2 |
| The Conduit | RCJE8P | 1 |
| Conduit 2 | SC2E8P | 1 |
| Dead Space Extraction | RZJE69 | 1 |
| Deer Drive Legends | SUNEYG | 2 |
| Eco Shooter Plant 530 | W6BE01 | 1 |
| Fast Draw Showdown | WFAEJS | 2 |
| Ghost Squad | RGSE8P | 4 |
| Gunslingers | SW7EVN | 2 |
| Heavy Fire Afghanistan | SH4EFP | 2 |
| Heavy Fire Black Arms | WHYETY | 2 |
| Heavy Fire Special Operations | WHFETY | 2 |
| The House of the Dead 2 and 3 Return | RHDE8P | 2 |
| The House of the Dead Overkill | RHOE8P | 1 |
| Jurassic The Hunted | R8XE52 | 1 |
| Mad Dog McCree Gunslinger Pack | RQ5E5G | 2 |
| Resident Evil The Darkside Chronicles | SBDE08 | 2 |
| Resident Evil The Umbrella Chronicles | RBUE08 | 2 |
| Target Terror | RGDEA4 | 1 |

- **Big Buck Hunter Pro** has a count of shots, so MESH sends its recoil and no ammo.
- **The Conduit's** plain shots kick, and its charged shot doesn't.
- **The House of the Dead Overkill** works on the first save profile only.
- **Target Terror** keeps one count for both players, so only player 1's gun kicks.

Eleven more games kick as you pull the trigger ([The games that kick on the
trigger](#the-games-that-kick-on-the-trigger)).

**If Dolphin (Nixxou) sends the game's recoil itself,** MESH sends none for the rest of that game,
so a shot kicks once. It still sends the ammo.

**More detail on shots**

- In Big Buck Hunter Pro, a shot is the count of shots rising by one, two or three.
- In Attack of the Movies 3-D, MESH reads the weapon too, so a change of weapon there never kicks.
- Dolphin doesn't tell MESH of a pause, so the Panel View, Game Paused lighting and your peripherals
  follow one only if your frontend sends it.

**More detail on how a game starts**

- A game you start by hand in Dolphin opens in MESH under its GameTDB ID, such as RGSE8P.
- A game your frontend launches through Dolphin, or on a Wii or GameCube platform, starts under the
  ID that its title gives, such as RGSE8P for Ghost Squad (USA). Its output profile and Dolphin's
  row in Game Start Settings by Platform then load. If Dolphin starts the game after the launch, a
  title such as Ghost Squad, or a platform you set as its own, will do too. The launch and what MESH
  reads count as one game.
- If MESH isn't reading the game, your guns keep their own recoil until Dolphin (Nixxou) sends the
  game's outputs. MESH then takes them over.

#### The games that kick on the trigger

These games keep no count of shots, so MESH kicks a gun as its trigger is pulled. Tell MESH which
button that is, once for each gun. Press **Set Trigger** in its own settings on Peripherals >
Devices, then pull the trigger ([Each device's
settings](#each-devices-settings)). The gun has to be in a gamepad, joystick
or mouse mode, as MESH can't use a key from the gun's own keyboard mode, or a trigger that reads as
an axis.

| The trigger is | When MESH hears it |
|---|---|
| A game controller's button | Always |
| A mouse button, or an encoder board's key | Only while **Read Button Presses Outside MESH** is on, at Settings > MESH > [Button Presses](#button-presses) |

A player with no trigger set gets no recoil in these games. The line under Lightgun Outputs names
them, and any player with a trigger MESH can't hear.

| Game | ID | Players | A pull kicks |
|---|---|---|---|
| Cocoto Magic Circus | RMRE5Z | 4 | once |
| Dino Strike | SJUE20 | 4 | once |
| Gunblade NY and LA Machineguns | SQDE8P | 4 | every 160 ms while held |
| Link's Crossbow Training | RZPE01 | 1 | once, if the game takes the press as a shot |
| Martian Panic | RQ7E20 | 4 | once |
| Medal of Honor Heroes 2 | RM2E69 | 1 | every 160 ms while held, until the gun is empty |
| Rayman Raving Rabbids | RRBE41 | 2 | once, while the gun has ammo |
| Rayman Raving Rabbids 2 | RY2P41 | 2 | once |
| Rayman Raving Rabbids TV Party | RY3E41 | 2 | once |
| Remington Great American Bird Hunt | SBHEFP | 2 | once, at least 300 ms apart. Each player's own gun has to have cooled down, and player 1's has to be loaded |
| Remington Super Slam Hunting Africa | SS7EFP | 2 | once, at least 300 ms apart, once the gun has cooled down |

**More detail**

- MESH reads only these discs. Rayman Raving Rabbids 2 is the European one.
- MESH can't tell when Dolphin is paused or another program is in front, so a pull kicks then too.
  If your frontend tells MESH about the pause, [Turn Peripherals Off While a Game Is
  Paused](#device-behaviour) stops it.
- Gunblade keeps firing while its trigger is held.
- In Link's Crossbow Training, a shot taken as you release the trigger kicks nothing.
- Dolphin (Nixxou) sends the recoil of these games itself once its outputs are on, and MESH leaves
  them to it.

## 19.7 DuckStation

**Mode: Basic and Advanced.**

DuckStation (Nixxou) sends MESH the recoil of the PlayStation lightgun games it knows. In some of
them that is a kick on each trigger pull. U-Shoot and DemulShooter don't support DuckStation. Turn
on **DuckStation Integration**, set the folder and press **Set Up**, which turns on its
EnableMameHooker setting. That is off by default.

DuckStation's own builds send no outputs. Nixxou's build runs on Windows only, so on Linux and macOS
the page is greyed with that reason.

**More detail**

- Nixxou's build sends its outputs as Windows messages, through `MameOutputSender.exe`.
- The setting is under Main in `settings.ini`. MESH reads that file beside the program for a
  portable copy, and otherwise in `Documents\DuckStation`.
- A game your frontend launches starts under the serial that its title gives, such as SLUS-00481 for
  Point Blank (USA). Its output profile and DuckStation's row in Game Start Settings by Platform
  then load.
- Each lightgun has those start settings and keeps its own recoil until DuckStation (Nixxou) sends
  the game's outputs. MESH then takes them over.

## 19.8 Flycast

**Mode: Basic and Advanced.**

Flycast runs Sega's Naomi, Naomi 2 and Atomiswave games, as a program of its own and as a core in
RetroArch. MESH gets a game's outputs from it in two ways, and they work together.

| Way | What MESH gets | What it needs |
|---|---|---|
| Flycast sends its outputs | The start lamps of its lightgun games, and the recoil in Ninja Assault | **Broadcast Digital Outputs** on in Flycast, which is off until **Set Up** turns it on |
| MESH reads the game itself ([Lightgun Outputs](#lightgun-outputs-on-flycast)) | Recoil, ammo, life and damage in six lightgun games | Windows or Linux |

Turn on **Flycast Integration**, set your Flycast folder and press **Set Up**. If you use the core,
set your RetroArch folder on the [RetroArch](#195-retroarch) page and turn RetroArch Integration on.
This page then has a line for the core in each RetroArch that holds it and a `retroarch.cfg`, and
Set Up turns the outputs on in both.

For recoil, U-Shoot and DemulShooter cover the same six games, so you need neither here. If you use
one, MESH takes the game's outputs from it ([Hardware
Control](#u-shoot-and-demulshooter)). No program sends recoil for Flycast's other
lightgun games.

Flycast sends on port 8000, as MAME does, and only one program can have it. Please close MAME before
you start Flycast.

**More detail**

- MESH follows each game under MAME's name for it, so its colours are MAME's.
- Flycast sends over the network alone.
- To turn it on yourself, Broadcast Digital Outputs is under Network in Flycast's settings, and
  under Input in the core's options. A game's own setting is left as it is, and the line says how
  many games have one.
- For the core, MESH reads `config\Flycast\Flycast.opt`, or `retroarch-core-options.cfg` if
  RetroArch keeps one file for every core.
- For the program, MESH reads `emu.cfg` in the folder you set, and otherwise where Flycast keeps it.
  On Linux and macOS it reads that file with no folder set too.

| System | Where Flycast keeps `emu.cfg` |
|---|---|
| Windows | Beside `flycast.exe` |
| Linux | `$XDG_CONFIG_HOME/flycast`, or `~/.config/flycast` |
| macOS | `~/.flycast` if you have that folder, otherwise `~/Library/Application Support/Flycast` |

- If you edit `emu.cfg` by hand, the setting is `NetworkOutput` under `[network]`, with those
  capitals and nothing after its value. Flycast reads `yes ` with a space as off.
- With the switch on, Health Checks has a row for Flycast's core even with no Flycast folder set.

### Lightgun Outputs on Flycast

MESH reads these Naomi lightgun games from Flycast's memory, in Flycast and in its core in
RetroArch. You get each shot, the ammo count, each player's life, and damage as a player is hit. You
change nothing in Flycast.

| Game | Set names | Players |
|---|---|---|
| Confidential Mission | confmiss | 2 |
| Death Crimson OX | deathcox, deathcoxj, deathcoxo | 2 |
| The House of the Dead 2 | hotd2, hotd2e, hotd2o, hotd2p | 2 |
| Lupin the Third | lupinsho, lupinshoo | 2 |
| The Maze of the Kings | mok | 2 |
| Ninja Assault | ninjaslt, ninjaslta, ninjasltj, ninjasltu | 2 |

**Lightgun Outputs** is on by default, and greyed on macOS and while Flycast Integration is off. The
line under it names the game MESH reads, or says why it reads none. See [Games MESH reads from
memory](#193-games-mesh-reads-from-memory).

The start lamps come from Flycast itself, so please turn on Broadcast Digital Outputs for them.

**If another program sends the outputs too,** a shot still kicks once.

| Who sends | What MESH does |
|---|---|
| Flycast, in Ninja Assault with Broadcast Digital Outputs on | Leaves the recoil to Flycast, and sends the ammo, life and damage |
| U-Shoot or DemulShooter | Sends nothing from Flycast's memory. The Frontend Monitor says so. If you close that program and play on, MESH sends the outputs itself after 10 seconds |

**If the line says MESH can't read Flycast,** it may be running with other rights. On Windows, run
both as administrator, or both without. On Linux, run both as the same user. For the core, do that
with RetroArch.

**More detail on shots and life**

- Damage is the life falling. The life starts at 256 in Ninja Assault and 300 in Death Crimson OX,
  which counts it as 3.00. In the other four games it is the number of lives the game gives.
- A life gauge on Auto reads full as the game starts. In those four games that is so with 3 lives or
  more.
- The Alien's two-digit display shows the first two digits of a life over 99, so 256 shows as 25.

**More detail on how a game starts**

- Your frontend's launch, Flycast's outputs and what MESH reads count as one game, so the launch
  light and the spoken start play once.
- In a game MESH isn't reading, your guns get the recoil that Flycast or another program sends.

**More detail on profiles and files**

- If you saved your own copy of one of these games' output profiles, marked EDITED on Games >
  [Output Profiles](#84-output-profiles), your guns follow only the outputs it had when
  you saved it. Your lights still show the recoil. **Use Official** puts the shipped profile back,
  with the recoil, ammo, life and damage.
- MESH has no addresses for Flycast's other lightgun games or its Dreamcast games.
- Each game's file has the name of the first set in it, such as `hotd2.json`.

## 19.9 Keisho

**Mode: Basic and Advanced.**

Keisho runs Sega's Model 1, 2 and 3 games. It sends MESH their outputs, such as the start lamps and
a lightgun's recoil, once one of its own two output settings is on. Both are off by default.

Turn on **Keisho Integration**, set the folder that holds `keisho.exe` and press **Set Up**. It
turns on `outputs_network` in `keisho.ini`, and sets the port to 8000, the one MESH reads.

**More detail**

- The other setting is `outputs_windows`, which sends Windows messages, on Windows only.
- If `outputs_network` is already on with another port, Set Up changes only `outputs_network_port`.
- MESH reads `keisho.ini` beside the program if it is there, and otherwise in Keisho's settings
  folder. With no folder set, it reads the one in the settings folder.

| System | Keisho's settings folder |
|---|---|
| Windows | `%APPDATA%\Keisho` |
| Linux | `$XDG_CONFIG_HOME/keisho`, or `~/.config/keisho` |
| macOS | `~/Library/Application Support/Keisho` |

## 19.10 Namco 2x Systems

**Mode: Basic and Advanced.**

Each Namco 2x Systems program, such as `TimeCrisis.exe` or `RidgeRacer2.exe`, runs one Namco System
21, 22 or 23 game. It sends MESH its outputs on port 8000 as it runs, so there is nothing to set up
and Health Checks has no row for it. Turn on **Namco 2x Systems Integration**. The folder is
optional. With it set, the line under it says how many of the 13 programs it holds.

On Linux, MESH knows a program by the `namco-2x-systems` folder that its package or AppImage keeps
it in. Each runs there under a short name of its own. If you built one from source, set the folder
you run it from on this page. MESH then knows it, though the line says MESH finds none of the
programs there by name.

## 19.11 PCSX2

**Mode: Basic and Advanced.**

With **PCSX2 Integration** on, MESH does two things with your PlayStation 2 games.

- **Game Pause.** The Panel View, Game Paused lighting and [Turn Peripherals Off While a Game Is
  Paused](#device-behaviour) follow a game's pause.
- **Lightgun Outputs.** Your guns and lights react to each shot and to the ammo count in the
  lightgun games MESH knows ([Lightgun Outputs on PCSX2](#lightgun-outputs-on-pcsx2)).

Both need PCSX2's own **PINE** turned on, which **Set Up** does.

**PCSX2 folders** has a row for each copy of PCSX2. Leave it blank if yours is in the usual place.
If not, type the folder PCSX2 runs from or its data folder. The line under each row says whether
MESH found PCSX2 or PCSX2x6, and which `PCSX2.ini` it reads.

![Emulators > PCSX2 with a folder found and Set Up ready.](manual/images/emulators-pcsx2.png)

**PCSX2x6** is the build of PCSX2 for Namco's System 246 and 256 arcade games. Give it a row of its
own. The same switch covers both. MESH knows it by its program's name or version details, or by a
data folder named PCSX2x6.

**More detail**

- `PCSX2.ini` is in the `inis` folder of PCSX2's data folder. A portable copy's data folder is the
  program's own folder, or one inside it. PCSX2x6 has a data folder of its own, in the same places
  under its own name.

| System | PCSX2's usual data folder |
|---|---|
| Windows | `Documents\PCSX2` |
| Linux | `$XDG_CONFIG_HOME/PCSX2`, or `~/.config/PCSX2` |
| macOS | `~/Library/Application Support/PCSX2` |

- If one folder holds both builds and has no `PCSX2.ini` of its own, MESH reads both data folders.
  It reads both with no folder set too.
- On Linux and macOS, Search finds only the usual data folders with a `PCSX2.ini` in them.

### Game Pause on PCSX2

MESH asks PCSX2 four times a second whether the game is paused, or 20 times while it is paused with
Turn Peripherals Off While a Game Is Paused on. PCSX2 answers only while **PINE** is on, and it is
off by default. **Set Up** turns it on in each `PCSX2.ini` that has it off. The Setup Wizard has the
same step, as **Turn On PCSX2's PINE**.

The **Game Pause and Lightgun Outputs** box says whether PINE is on in each `PCSX2.ini` and, while
it is, on which "Slot". That is 28011 unless you changed it. Game Pause has no switch of its own.

Two things to know before you turn PINE on:

- It lets programs on this computer read and change a running game's memory and its save states.
- It serves one program at a time, and MESH holds it while PCSX2 runs. If you use another program
  that needs PINE, please turn PCSX2 Integration off while you do.

**More detail**

- To turn PINE on in PCSX2 yourself, tick **Enable** under **PINE Settings**, at Settings >
  Advanced. Advanced shows once Show Advanced Settings is on, in PCSX2's Tools menu.
- If you turn PINE on during a game, MESH hears PCSX2 from the next game you start, or once you
  change the disc.
- RetroAchievements' hardcore mode turns PINE off while it is on. The box can still say that PINE is
  on, as the file hasn't changed.
- MESH follows a game your frontend launched through PCSX2 or as a PlayStation 2 game, by its disc's
  serial or title. If the launch gives neither, it follows the first disc PCSX2 runs. If you start a
  game by hand, MESH follows it only if it is one of the lightgun games below and Lightgun Outputs
  is on.
- If you change the disc during a game your frontend launched, MESH follows the new disc as the same
  game.
- PCSX2's quick menu reads as a pause, unless you have turned off PCSX2's setting to pause for it.
- The PCSX2 you are running may use none of the files MESH reads, such as a portable copy you
  haven't added. The box then asks you to add its folder. It also names a folder that doesn't answer
  in time, and reads it once it does.
- Each change in PCSX2's answer, and each serial MESH follows, is a line on the Frontend Monitor.

### Lightgun Outputs on PCSX2

[MESH reads](#193-games-mesh-reads-from-memory) each shot and the ammo count of the games below from
PCSX2.

**Lightgun Outputs** is on by default, and greyed while PCSX2 Integration is off. It needs PINE. The
line under it names the game and which of PCSX2's USB ports each player's gun is on, or says why
MESH reads nothing. If PINE is the reason, the line at the top of the box says so in its place.

MESH reads these PlayStation 2 games, on these discs.

| Game | Discs | Players |
|---|---|---|
| Dino Stalker (Gun Survivor 3 Dino Crisis in Japan) | SLES-50930, SLES-51095, SLPM-65139, SLUS-20485 | 1 |
| Endgame | SLUS-20389 | 2 |
| Guncom 2 | SLES-52620 | 2 |
| Gunfighter 2 (Legend of Jesse James) | SLES-51289 | 2 |
| Gunvari Collection + Time Crisis with Guncon2 | SLPS-25165 | 1 |
| Ninja Assault | SLUS-20492 | 2 |
| Resident Evil (Dead Aim) | SLUS-20669 | 1 |
| Resident Evil Gun Survivor 2 (Code Veronica) | SLES-50650 | 1 |
| Starsky & Hutch | SLES-51617, SLUS-20619 | 1 |
| Time Crisis 2 | SCES-50300, SLUS-20219 | 2 |
| Time Crisis 3 | SCES-51844, SLUS-20645 | 2 |
| Time Crisis (Crisis Zone) | SLUS-20927 | 2 |
| Vampire Night | SLUS-20221 | 2 |
| Virtua Cop (Elite Edition) | SLES-51229 | 2 |

It also reads these four arcade games in PCSX2x6, which knows each by an ID in place of a disc's
serial. All but Cobra The Arcade's CBR1 version send each player's life too, and damage as they lose
one. The PlayStation 2 discs don't.

| Game | ID | Players |
|---|---|---|
| Cobra The Arcade | NM00021 | 1 |
| Time Crisis 3 | NM00012 | 1 |
| Time Crisis 4 | NM00032 | 1 |
| Vampire Night | NM00003 | 2 |

**If another program sends the game's recoil,** such as PCSX2 (Nixxou) with its recoil option on,
MESH sends no recoil, life or damage for the rest of that game, so a shot kicks once. It still sends
the ammo, the weapon and the two-player mode.

A program that sends only recoil, under another name for the game, shows itself at its first shot,
so that one shot can kick twice.

**More detail on shots**

- A save state loaded while the game is paused kicks nothing.
- MESH knows a weapon change from a shot in Time Crisis 3, in Time Crisis 4 and for player 1 in
  Crisis Zone. In the other games it sees only the new count.
- In the arcade Time Crisis 3 and 4, MESH sends outputs only while the game says it is being played.
  A second after that ends, it sends the life as 0. Each weapon has its own count. If the game gives
  you a weapon with no count, MESH sends no recoil or ammo for it, and the life carries on.
- Cobra The Arcade has two versions under one ID, and MESH tells them apart as it reads.

**More detail on how a game starts**

- A game in the tables above that you start by hand in PCSX2 opens in MESH under its disc's serial,
  or its ID in PCSX2x6.
- A game your frontend launches starts under the serial that its title gives, such as SLUS-20645 for
  Time Crisis 3 (USA). Its output profile and PCSX2's row in Game Start Settings by Platform then
  load. If the title gives no serial that MESH knows, the game gets its serial as PCSX2 loads the
  disc.
- MESH takes a launch as PCSX2's if your frontend's emulator has a name that starts with PCSX2, or
  its platform is the PlayStation 2. It also takes an arcade game under another emulator's name if
  your frontend names the game by its ID, such as NM00021. If PCSX2 starts the game after the
  launch, a title such as Vampire Night, or a platform you set as its own, will do too.
- If U-Shoot starts a PCSX2x6 game, it and MESH's own reading count as one game, as long as MESH
  read the game first or your frontend launched it. The launch light, the spoken start and the guns'
  confirm play once. If you have MESH read the controls aloud, it reads them once. If U-Shoot's
  start reaches MESH first with no launch, MESH leaves the game to U-Shoot and sends nothing of its
  own. The Frontend Monitor says so. If you close U-Shoot and play on, MESH sends the game's outputs
  itself after 10 seconds.
- A game's file can tell a game's versions apart by a value in its memory, and give a player's life
  for one version alone. If every version has its value and yours matches none, the game gets no
  recoil or ammo, and the line under the switch and Health Checks say so.

## 19.12 Supermodel

**Mode: Basic and Advanced.**

Supermodel runs Sega's Model 1, 2 and 3 games. It sends MESH their outputs once its own **Outputs**
setting is on. Run Supermodel once, so that it makes its `Supermodel.ini`. Then turn on **Supermodel
Integration**, set the folder that holds the Supermodel program, and press **Set Up**.

| Outputs | What Supermodel does |
|---|---|
| `none` | Sends nothing. Supermodel's own default |
| `win` | Sends Windows messages. Windows only |
| `net` | Sends over the network, on port 8000. Needs a Supermodel from 6 May 2026 or later |

Set Up picks `net` if your Supermodel has it, which MESH reads from the program itself, and
otherwise `win` on Windows.

**More detail**

- MESH reads `Supermodel.ini` in the `Config` folder beside the program. On Linux, with no folder
  set or no `Config` folder in it, MESH uses the one in `~/.supermodel` if you have that folder, and
  otherwise the one in `~/.config/supermodel`. If you have neither and `$XDG_CONFIG_HOME` is set, it
  uses the one in `$XDG_CONFIG_HOME/supermodel`.
- Set Up changes the Global section alone. A game with an Outputs setting of its own keeps it, and
  the line under the folder says how many do. `-outputs=` on Supermodel's command line comes before
  both, and MESH can't see it.
- With `net`, Set Up also sets `OutputsTCPPort` to 8000. With `win` it leaves the port alone. If
  `net` was already on with another port, it changes only the port. Supermodel doesn't start a game
  on `net` while another program has port 8000.
- If MESH finds `win` on a Supermodel that has `net`, and MESH reads the network, Set Up stays there
  and changes it. Remove then takes it back to `win`, and a second Remove to `none`.
- If there is no program file to read, as with an AppImage, Set Up writes `win` on Windows. On Linux
  and macOS it can't turn the outputs on, and the line says to set `net` yourself if your Supermodel
  is from 6 May 2026 or later.
- If Output Interception in [Hardware Control](#212-output-routing) has MESH read
  Windows messages alone, Set Up writes `win`. It leaves a `net` you have set, and says that MESH
  isn't reading the network.
- An older Supermodel can't be set up on Linux or macOS, so please update it. On Windows, it can't
  be set up while Output Interception or Serve Windows Output has MESH read the network alone.
  Please update it or check those two settings.

## 19.13 TeknoParrot

**Mode: Basic and Advanced.**

A TeknoParrot game sends MESH nothing until **Enable Outputs** is on for it in TeknoParrot, and it
is off by default. **Set Up** turns it on for you, in each game you have set up there.

MESH needs another program to give it a TeknoParrot game's outputs. Which one depends on the game.

| Games | What gives MESH the outputs | What you do |
|---|---|---|
| Racing and other games | OutputBlaster, TeknoParrot's output plugin, which runs inside the game | Press **Set Up**, as below. Nothing else has to run |
| Lightgun games | U-Shoot | Start the game from U-Shoot, and not from TeknoParrot |
| Lightgun games U-Shoot doesn't support | DemulShooter | Run DemulShooter with TeknoParrot |

OutputBlaster works in nine lightgun games too, most of them with fewer outputs than U-Shoot or
DemulShooter gives. [Outputs by Emulator](#413-teknoparrot-and-pc-based-lightgun-games)
lists them.

FFBlaster, TeknoParrot's own force feedback, is locked behind a paid subscription and has no public
documentation. For that reason, its compatibility with MESH can't be confirmed, but it should work.

1. Set your games up in TeknoParrot first, then turn on **TeknoParrot Integration**, which is off by
   default.
2. Press **Search**, or **Browse** to the folder that holds `TeknoParrotUi.exe`.
3. Read the line under it, which says how many games you have set up and how many have outputs on.
4. Close TeknoParrot, then press **Set Up**.

![Emulators > TeknoParrot with one game's outputs still off.](manual/images/emulators-teknoparrot.png)

The folder is optional. TeknoParrot games work without it once their outputs are on. With it, MESH
can also do this:

- The Game Monitor on Home shows the game's Source as Windows Messages (TeknoParrot).
- Diagnostics > Health Checks names the games that have their outputs off, as a warning, or as
  information once you have pressed Leave It. Outputs that are off are the usual reason for a
  TeknoParrot game with no recoil or lights.
- MESH holds your lightguns as soon as your frontend launches a game that has its outputs on.

If you turned a game on yourself, **Remove** leaves it on.

**To keep a gun's own recoil in one game,** turn Enable Outputs off for that game in TeknoParrot,
then press **Leave It** on Home. While it is on, MESH holds your lightguns in that game and fires
their recoil from its outputs. Set Up on this page turns it on again, as it does in every game.

**More detail**

- TeknoParrot is a Windows program, so on Linux and macOS the page is greyed with that reason.
- The line turns amber if the folder holds no `TeknoParrotUi.exe`. Your folder is kept while the
  integration is off.
- The Setup Wizard's Finish and Home wait for TeknoParrot to close.
- Not every game has an Enable Outputs setting. MESH leaves one without it as it is. Set Up is
  greyed if none of your games has it.
- TeknoParrot sends its outputs as Windows messages. If Output Interception or Serve Windows Output
  has MESH read the network alone, Set Up is greyed. The button in Health Checks then opens Hardware
  Control, where you check those two settings.
- If you set up another game in TeknoParrot later, Home tells you its outputs are off, with **Set
  Up** and **Leave It**. After a Remove or a Leave It, only Health Checks names it, until you press
  Set Up on this page.
- For the launch to load a game's profile, your frontend has to launch it on a TeknoParrot platform
  by the name of its TeknoParrot profile, such as Daytona3. The game then starts under MESH's own
  name for it. A name that another program's profile uses, such as LGI or Harley, or that two of
  MESH's games share, stays as it is.
- If the game's Enable Outputs is off, or MESH doesn't read your folder, each lightgun has the
  game's start settings and keeps its own recoil. MESH takes them over once the game sends outputs.

---

# 20. The Settings tab

The Settings tab holds how MESH behaves, who drives your hardware, and the settings of your
peripherals and lights.

| Page | What it sets | Mode |
|---|---|---|
| [MESH](#201-mesh) | MESH's look, updates, backups, start-up, voice and notifications | Basic and Advanced |
| [Hardware Control](#21-hardware-control) | Who drives your peripherals and LED controllers | Basic and Advanced |
| [Peripherals](#203-peripherals) | The same page as Peripherals > Settings | Basic and Advanced |
| [Lighting](#204-lighting) | The same page as Lighting > Settings | Basic and Advanced |
| [Companion Software](#205-companion-software) | Other programs to start and close with MESH | Advanced only |

**Search**, the magnifying glass on the row of tabs, looks for your words on every Settings page. It
jumps to the first match, and dims the settings that don't match.

## 20.1 MESH

**Mode: Basic and Advanced.**

A list on the left picks a section.

![Settings > MESH on Application.](manual/images/settings-mesh.png)

**Revert to Defaults** at the foot of a section puts that section back. Backup & Restore has none.
It first lists each setting it would change, with its value now and its default, and changes nothing
until you agree. If all are at their defaults, it says so. Application, Startup & Background and
Voice Speech have parts, such as Navigation or Reading Aloud, and each part has a button of its own.
It never changes MESH Storage Mode, Start MESH Automatically on Login or the frontends you chose.

### Application

**Interface Mode** is Basic or Advanced ([Basic and Advanced mode](#6-basic-and-advanced-mode)).
Basic is the default. This section's Revert to Defaults puts it back to Basic too.

**Fetch Updates**, beside **Manual Update Check**, checks for a newer MESH and downloads MSOP's
files, MESH's data and any correction to your manuals. A list then marks each file. Rest the pointer
on one to see whether it was downloaded, already up to date, taken from the cache or failed, and why
([Fetch Updates](#fetch-updates)).

**MESH Storage Mode** is where MESH keeps its settings folder.

- **Standard** keeps it in your user account. This is the default.
- **Portable** keeps it with MESH, so that the two move together. The portable download starts
  this way, and [Storage modes](#294-storage-modes) has the steps to use
  Standard with it.

Switching takes your data across and restarts MESH, after asking you ([Storage
modes](#294-storage-modes)).

**Corrected Manuals** downloads a manual that was corrected after your version of MESH came out. On
by default. You may want it off on a slow or limited connection ([Corrected
manuals](#corrected-manuals)).

**MESH Theme Mode** is **Match System**, the default, which follows your desktop as it changes, or
**Dark** or **Light**, which stay as you set them.

**Logo Style** is **Modern**, the default, a smooth mark with a rainbow ring, or **Retro**, MESH's
8-bit mark and banner. It changes the logo everywhere in MESH, with the window, taskbar and tray
icons. File Explorer, shortcuts and the Start menu keep MESH.exe's own icon.

**MESH's Windows Programs** is for Advanced mode, and is greyed on Linux and macOS. **Export to
Folder** saves a copy of two programs MESH carries into the folder you pick, the stand-in
LEDBlinky.exe in a `Frontend` folder and the State Output Simulator in a `Tools` folder.
`-extracttools` does the same.

#### The Supporter Edition's own settings

Four settings need a [supporter key](#24-the-supporter-edition). Without one, each is held at the
look in the last column under a gold lock. What you chose while you had a key is kept for when you
add one again.

| Setting | Choices | Default | Without a key |
|---|---|---|---|
| **Accent Colour**, for a selected row, a chosen option's dot and a tick | Standard, Gold, Platinum, Diamond, Ruby, Emerald, Amethyst | Gold | Standard |
| **Logo Theme**, for either Logo Style and its banner | RGB, Gold | Gold | RGB |
| **Logo Animation**, for how the logo moves | Static, Random, Sequenced (In Order), or one of thirteen animations | Random | Static |
| **Supporter Name**, for the name MESH thanks you by | Alias, Name | Alias | No name |

The gold lock, "Requires MESH Supporter Edition" beside it and **Support MESH ▸** open Help > About,
where you add a key. With a key, the lock opens and thanks you. Logo Theme and Logo Animation share
one.

**Logo Animation** plays once as MESH opens, every 30 seconds after that, and whenever the pointer
rests on the logo.

- **Random** plays a different animation each time.
- **Sequenced (In Order)** plays them one after another.
- **Radar, Spin, Eye, Carousel, Flow, Chase, Boot, Glitch, Turn, Dash, Bump, Lock-on** and
  **Redline** each play that one alone.

**More detail**

- The first time you add a key, MESH sets Accent Colour to Gold and Logo Animation to Random, unless
  you had already picked one.
- The logo moves in the footer, on Home and Help > About, on the Setup Wizard's Welcome step, on
  Starting Up and Shutting Down, and in MESH's own notifications. The window, taskbar and tray icons
  stay still. It rests while MESH is minimised or in the tray.
- The logo beside Logo Animation plays your pick straight away. Without a key it plays once, then
  the list goes back to Static and your pick isn't kept.
- Supporter Name shows on Starting Up, Shutting Down and Help > About, and in the questions as you
  add or remove a key. A name your key doesn't have is greyed, and its tooltip says what MESH uses
  instead. If it has neither, Help > About thanks you by your supporter number, and Starting Up and
  Shutting Down give no name.
- Export to Folder leaves a different file that is already there as it is. The LEDBlinky.exe works
  only from the `Frontend` folder in MESH's own folder, where MESH writes it as it starts.
- On Linux and macOS, the State Output Simulator is in a `Tools` folder beside MESH, which is inside
  MESH.app on macOS.

#### Navigation

The Setup Wizard's Final Settings step has these three too.

**Show Back Button** puts Back at the right end of the main tabs. On by default. The other two work
without it.

**Back Key** is a key that goes back. None by default. Press the button, then the key. Esc or a
click elsewhere stops waiting, and **Clear** sets it back to none.

**Mouse Back and Forward Buttons** moves between pages and their tabs, as in a browser. On by
default. Off, MESH leaves those buttons alone.

**More detail**

- The Back Key can't be a key that pages use, such as Tab, Enter, Space, Esc, the arrows, Page Up,
  Page Down, Home or End. Shift, Ctrl, Alt and the Windows key can't be used either.
- It goes back once for each press, and only when pressed on its own. It does nothing while you type
  in a box or have a list or menu open.

#### Guided Setup

**Setup Wizard** runs the wizard again, filled in with your settings. Most of it changes nothing
until you press Finish. [The Setup Wizard](#51-first-launch)
lists what is kept without it.

#### Diagnostics

**Diagnostics UI Refresh Rate (ms)** is how often the Output, Device, Input and Frontend Monitors
redraw. 250 by default. A lower number is quicker but uses more of your computer, and nothing is
lost at any setting.

**Extended Export History** lets an export from the Output or Device Monitor reach further back than
the monitor holds in memory. Off by default. MESH keeps the older lines in `Logs\` in its settings
folder.

**Disk Limit (MB)** shows while that is on. It limits the two monitors' files together, and the
oldest lines go first. 100 by default, which is about 2.2 million Output Monitor lines. 0 means no
limit, and a long session of a game with many outputs can then fill hundreds of megabytes.

**More detail**

- LED controllers' lines aren't kept.
- The files are deleted when you press a monitor's Reset Log, turn the switch off or close MESH. The
  Output Monitor's go at the next game too, with Multi-Game Log off.
- An export that is missing its oldest lines says so, with the number.

### Button Presses

A [lighting group](#186-lighting-groups) or a combo can react to the buttons on your
panel. This section decides whether MESH hears them while a game is in front.

You need it only if your panel sends keys or mouse buttons, or a lightgun's trigger does. Joysticks,
gamepads and encoders that act as game controllers are always heard. Diagnostics > [Input
Monitor](#225-input-monitor) shows what MESH hears.

**Read Button Presses Outside MESH** is off by default.

- **Off,** MESH hears your panel's keys and mouse buttons only in its own windows.
- **On,** it hears them in a game too, but only when something needs them, as below.

| What MESH hears with it on | When |
|---|---|
| Your panel's keys and mouse buttons | In a game MESH is lighting, while a group of controls reacts to a press or MESH watches for a combo |
| A lightgun's trigger set to a mouse button or an encoder's key, on Windows and Linux | While Dolphin runs one of [the games that kick on the trigger](#the-games-that-kick-on-the-trigger) |
| An encoder's key for a gun's Set Trigger, on Windows and Linux | For the 10 seconds Set Trigger waits |

The switch is greyed, and keeps its value, if no group reacts, no combo is watched and no lightgun
is in use while MESH reads Dolphin's games. MESH watches for its own combos unless you turn them
off. In Advanced, **Lighting Groups ▸** opens the groups.

**What it hears.** It takes the keys of any Ultimarc board, a Brook x RPEG or a GP2040-CE in
keyboard mode, and the buttons of every mouse, trackball and gun, each told apart. From a board it
takes only the keys your panel uses and your guns' trigger keys. Any other keyboard is heard only
while MESH is in front. MESH never takes keys while you type in one of its boxes. The game still
gets every key and click.

| System | What it needs |
|---|---|
| Windows | Nothing. MESH uses Raw Input |
| Linux | Your user in the `input` group. Run `sudo usermod -aG input $USER`, then sign out and in again. This lets every program you run read every keyboard. It works on X11 and Wayland. MESH reads them from `/dev/input` |
| macOS | The Input Monitoring permission for keys, which macOS asks for the first time. Please allow MESH under System Settings > Privacy & Security > Input Monitoring, then restart MESH |

**When MESH asks you.** If the switch is off and something you change needs it, MESH asks whether to
turn it on. Once nothing needs it, MESH asks whether to turn it off. Only Yes changes it.

MESH asks whether to turn it on when:

- you set a group of controls to react to a press
- MESH starts to watch for a combo, as when Revert to Defaults turns combos back on
- your panel's Input Maps gain keys or mouse buttons while a group or a combo needs them
- you add a player who has no Input Map while a group or a combo needs one, as MESH then uses the
  key map's keys
- you pick another panel module on Control Panel or Home, with no game running
- you set a gun's trigger to a mouse button or a key while MESH reads Dolphin's games, or turn on
  Dolphin Integration or its Lightgun Outputs with such a trigger set
- you turn the switch off while something still needs it.

**More detail**

- With the switch off, MESH still hears a mouse button outside its own windows while Map Inputs to
  Controls, Map Lights to Controls, the Press Test or Set Trigger waits for one. For Set Trigger, a
  gun in mouse mode is heard only with another program or the desktop in front.
- MESH takes every keyboard's keys, not your panel's alone, in Map Inputs to Controls, Map Lights to
  Controls, the Press Test, the combo editor and Combo Trial while each is in front. With the switch
  on, it does the same while Set Trigger waits and MESH is in front.
- MESH doesn't ask while it starts, while the Setup Wizard is open, or after an edit that leaves the
  same groups reacting. It doesn't ask when it switches panel module by itself, or at Check Now.
- If a group or a gun's trigger needs the switch and it is off, Home and Health Checks say so, with
  a button to this section. While Dolphin runs a game with recoil on the trigger, the line under
  Lightgun Outputs says it instead for a gun.
- If MESH can't read the keys and buttons, the Input Monitor's status line says why. MESH then hears
  them in its own windows alone.
- Mouse buttons need no permission on macOS if your panel sends no keys.

### Backup & Restore

| What you want to do | What to use |
|---|---|
| Keep a copy of your whole setup, or move it to another PC | [Settings Bundle](#settings-bundle) |
| Share a game's colours, a profile, a panel layout or an effect | [Shared Data](#shared-data) |
| Report a problem | [Log Files](#log-files) |

**Settings Files** has **Open MESH Settings Folder**, which opens the folder MESH's settings are in
([Where the data lives](#292-where-the-data-lives)). An amber line shows
here if MESH couldn't load one of the files.

#### Settings Bundle

A settings bundle is one .zip that holds your setup.

- **Export MESH Settings Bundle** makes one, in a folder you choose.
- **Import MESH Settings Bundle** replaces your settings with one.
- **Import from a MESH Folder** does the same from the folder another MESH keeps its settings in.
  For a portable MESH, pick the folder MESH is in. If there is a `MESH` folder beside it too, pick
  the one with the settings you want ([Storage
  modes](#294-storage-modes)).

Each first shows a list called **Contents**, with a line on what each group holds. Untick a group to
leave it out of the bundle, or to keep yours on an import.

**What a bundle holds**

- MESH's settings files. **MESH Itself** is always in an export, as an import knows a bundle by it.
- Everything in your `User` folder. That is your game colours, controls, control names and notes,
  output profiles, peripheral and LED controller profiles, panel layouts with their background
  images, effects, animations, combos and MSOP Game Editor entries. It also holds what MESH has
  learned or read, such as game events, encoder readings and gauge tops, and your own memory outputs
  files.
- The Piper voice models you downloaded. These can make a bundle large, so the list gives their
  size.
- The copies MESH kept of DOFLinx's and DOF's files before it changed them.

**What it leaves out**

- Your supporter key and Commercial key, as the export's list says. Please add them again from their
  emails on the other PC.
- The logs, memory dumps, downloads, Piper itself and the Licences and Docs folders.
- Your acceptance of MESH's licence, so the other PC asks for it again.
- The extra copies of the MSOP Plugin that MESH moved out of MAME, the copies in `Backups\Hooker
  Files`, and the bundles saved by a reset.
- The INI files MESH compiles. INI files, sounds and scripts of your own in `GamesExportINI` are
  left out too, so please copy those yourself.

**What an import does**

1. It asks you first, as what it replaces can't be recovered unless you exported it. Cancel changes
   nothing.
2. It asks what MESH asks as it closes ([What a close
   asks](#what-a-close-asks)), and releases every device.
3. It writes the files and closes MESH. Open MESH again yourself.

It never changes another program's settings. When MESH opens, [Finish Setting
Up](#54-finish-setting-up) asks which of your emulators,
frontends and other programs MESH should set up on this PC.

**More detail on an import**

- A settings file you have that the bundle lacks is listed as "None in this bundle. Yours are
  removed." It is ticked, so please untick it to keep yours. Your own data, voice models and DOFLinx
  copies are kept if the bundle doesn't have them.
- DOFLinx Backups is greyed, and this PC's copies are kept, while MESH has changes in DOFLinx's or
  DOF's files that **Remove** would need them for.
- A group that was read or learned on one PC, such as Encoder Readings or Gauge Tops, says so in its
  line.
- MESH refuses a bundle with a `mesh.json` that holds none of MESH's settings. If another settings
  file in it is damaged, or a program has one of yours open, the import stops with your settings as
  they were. MESH still closes, and names the file.
- If an import fails part of the way through, MESH puts every file back. If it can't put one back,
  it names the file and the folder that holds your copy. Please move that back before you open MESH
  again.
- An import with MESH Itself marks the Setup Wizard finished, so Home doesn't ask you to finish it.
  Finish Setting Up shows if the wizard is finished and you brought in MESH Itself, Emulators or
  External Software. An import never turns on Start MESH Automatically on Login, and Finish Setting
  Up offers it if the other PC had it on.
- The settings you bring in can hold older values, so MESH may then ask about [new recommended
  settings](#new-recommended-settings) among them.
- If the other PC had a supporter key and this one has none, MESH says so.
- Import from a MESH Folder refuses the folder this MESH is using.

**More detail on an export**

- It saves your last change first. If another program such as OneDrive has a settings file open,
  MESH waits up to 10 seconds for it, then names any it couldn't save.
- A bundle saved in your `User` folder is never put inside another. MESH takes any .zip with a
  `mesh.json` at its top for one.
- **Download Piper** in [Piper Set-Up](#piper-set-up) fetches Piper again on the other PC.

#### Shared Data

**Share Data** lists the game colours, game controls, game control names, game notes, output
profiles, peripheral profiles, LED controller profiles, panel layouts, effects and lighting
animations in your own data. It puts the ones you tick into one `.mesh-share.zip`, with your name
and a note if you like. Nothing is ticked at first. A combo is shared from the [Combo
Editor](#127-the-combo-editor) instead.

- **Games** are in a grid under their platform, with a column each for Colours, Controls, Control
  Names, Notes and Output. A tick box shows where you have one of your own.
- **Other Items** lists everything else by kind.
- **Search** and the dropdown narrow the list by name, platform, file name or kind.
- **Hide Official Data** hides the ones that are the same as MESH's own, spacing and order aside,
  which can't be shared as everyone has them. On by default. Turn it off to see them greyed.

The box at the head of a column, platform, row or kind ticks or clears everything under it that is
showing. **Expand All** and **Collapse All** open or fold every platform.

**Import Shared Data** reads such a file and lists each item as New, Changed or Same, with the new
and changed ones ticked. MESH writes the ones you keep into your own data, and never changes its
own. A game's colours, controls, names or note go into your file for that platform, beside the games
already in it. Anything else is a file of its own.

If MESH replaces a file of yours, or a game in one, it keeps the file as it was beside it with
`.old` after its name. A later copy is numbered, so it never replaces an earlier one. You can use
what you imported at once, and an output profile from the next game.

**Submit for Inclusion** offers what you made for MESH's official data. It makes the same file, then
opens its folder and the Data Submission form on MESH's GitHub page, which needs a free GitHub
account ([Sharing what you make](#293-sharing-what-you-make)). The line
beside it opens the MESH Contributor and Data Terms.

**More detail on sharing**

- MESH names and leaves out anything an import wouldn't take. If you have two profiles for one
  device, or for one game on one platform, MESH uses one of them, and names and leaves out the
  other. Background images aren't shared.
- If an effect you tick plays an animation of your own, the animation goes with it, and MESH says so
  at the end.
- An output profile is on its game's row if you also have colours, controls, names or a note for
  that game. If not, it is under Other Items with its platform.
- An animation shows how it moves in a small strip. Rest the pointer on any other item for its
  file's name.

**More detail on an import**

- **If MESH can't write to one of your files,** such as one that is read-only or that another program
  is using, it imports everything else. It then names each item it couldn't import, gives the reason
  and tells you what to do.
- MESH names each item it leaves out. It takes only a JSON object, or a game's note, that belongs in
  one of its own folders and that it can read in full. A panel layout's `Id` has to be the same as
  its file name, and a peripheral profile has to name a `Device_Type`.
- An animation has to pass the Lighting Animation Editor's own rules. One is left out if it has the
  name of another animation, the file name of one of MESH's own, fewer than two colour stops or a
  cycle MESH doesn't play.
- An item over 4 MB is left out, as is anything past 2,000 items.
- An older file can name a platform by its folder, such as `fds`. If MESH now knows that platform,
  its games go to it, so games under `fds` go to the Nintendo Entertainment System. They stay under
  `fds` if you keep that as a platform of its own. A platform you filed yourself is read the same way.
- If such a file has a game for both platforms, MESH names and leaves out the one under `fds`. It also
  leaves out the Default for `fds`, as that would light your other games too.
- A file made before v1.0.1 has games from Batocera's `neogeocd` folder under MAME, and they go there.
  Games you launch from that folder don't use them, unless you filed it under MAME. The same goes for
  `arcademodern` under MAME, `camplynx` under the Atari Lynx, `dragon64` under the Nintendo 64,
  `switch2` under the Nintendo Switch and `xboxseries` under the Xbox.
- MESH finds a peripheral profile by its name, so one from another subfolder replaces yours of the
  same name.
- MESH compares an output profile with the one it uses for that game in the same platform folder,
  which is yours if you have one. The imported one is written in its place, so you never have two.
  If the file has two for one game there, MESH offers the one it would use, and names and leaves out
  the other.
- If the file isn't a MESH share file, MESH says so.

**If you have an imported item open**

- **An output profile** open on Games > [Output Profiles](#84-output-profiles) opens
  again with what you imported. If the page has unsaved changes, MESH keeps them and says that
  saving replaces the imported profile, or that the game now has one if it had none. To keep the
  imported one, open another profile and choose Discard Changes.
- **A game** open on Control Panel > [Game Controls & Colours](#11-game-controls--colours) opens
  again too. If the page has unsaved changes, MESH keeps them and says if saving would replace the
  imported colours or names. To keep those, open another game or platform without saving.

#### Log Files

**Output Monitor ▸**, **Device Monitor ▸**, **Input Monitor ▸** and **Frontend Monitor ▸** open each
monitor.

**Export MESH Logs** puts every log into one .zip. Your user folder, account name and your
computer's name, short and full, are replaced first.

**Export MESH Logs and Settings** adds a settings bundle, as a second .zip inside that you can
import like any other. Health Checks has both buttons.

That bundle has your settings files and `User` folder, without the Piper voice models or DOFLinx's
copies. Your Home Assistant and Nanoleaf tokens, ESPHome key and Hue bridge keys are blank in it.

**Save a Memory Dump When MESH Freezes** saves a file that shows where MESH was stuck, if it freezes
for 10 seconds ([When MESH stops
answering](#when-mesh-stops-answering)). On by default on Windows.
On Linux and macOS it is off, and greyed in a build that can't save one. **Open Memory Dumps
Folder** opens the folder they are in. Neither export has them, so please send one by itself if you
are asked for it.

**More detail on the logs**

- Start with `export.log` in the .zip. It gives MESH's version, build, operating system and storage
  mode, and says which of the `standard` and `portable` folders to read first. The monitors' logs
  are in `session`, and the MSOP and INI compile results in `other`.
- Most logs keep up to 1 MB. One that passes its limit keeps its newest half and says so. A log over
  25 MB is named and left out.
- The Output Monitor's log has up to 100,000 lines of the latest game, and up to 100,000 more from
  as many as 50 games before it. The Device Monitor's has up to 100,000, and keeps the newest games'
  first. Each says how many lines it leaves out. [Extended Export History](#diagnostics) isn't in
  them, only in an export from the monitor itself.
- Each log opens with MESH's version, release date and build, and those in the `Logs` folder name
  your operating system too ([Logs](#logs)). In `crash.log`, each
  entry has them.
- A .zip you save in the `Logs` folder is never put inside another. An export with settings names
  any settings file it couldn't save.

**More detail on names in the logs**

- An account name of fewer than four letters is replaced only in a folder's path, and a computer
  name that short isn't replaced.
- An account or computer named MESH is left as it is. So is an account name that is also a MESH
  folder's, such as `User`, inside MESH's own folder.
- In the settings bundle, your user folder is replaced too. Your account and computer names are
  replaced only where they are a whole part of a path.

### Startup & Background

**Start MESH Automatically on Login** starts MESH as you sign in to your computer. Off by default.
It needs no administrator rights. If you move MESH to another folder, please turn it off and on
again.

**Start MESH Minimised** opens MESH out of sight. Off by default. It goes to the tray if Keep MESH
Running in the Background is on, or else to the taskbar. [Background Services](#background-services)
explains what happens on a Linux desktop with no tray.

**Startup Display** is the display MESH opens on, for a cabinet with more than one.

- **Where it was last closed** is the default. If that display isn't connected, MESH opens in the
  middle of the primary one.
- **Primary display** is your system's main one.
- Each connected display is listed by its name, size and side.

If the one you picked isn't connected, MESH opens on the primary one and a notification says so.
MESH knows a display by its name and size, so their order doesn't matter.

**Open at the default size** opens the window at 1000 by 920 each time, or smaller if your display
has no room. On by default. With it off, the window keeps the size it had when you closed it.
**Revert MESH Window to Default Size**, or the window icon in the footer, puts it back to that size
at any time, on the display it is on.

#### Background Services

**Keep MESH Running in the Background** puts MESH's icon in the tray, and hides MESH there when you
minimise it. On by default.

**Closing MESH Hides it to the Tray** hides MESH when you press the window's Close button. Off by
default, and it needs the tray icon. To close MESH, use **Exit MESH** on the tray icon's menu.

**The tray icon.** On Windows, click it to open MESH, or right-click it for its menu. On Linux and
macOS, use Open MESH Window on its menu. On macOS you can also click MESH in the Dock.

| On the menu | What it does |
|---|---|
| Open MESH Window | Opens MESH |
| Open MESH on Specific Display | Opens MESH on the display you pick, in the same place on it, and leaves Startup Display as it is |
| Show Panel View | Shows the [Panel View](#panel-view). Greyed while its switch is off |
| Pause MESH Control | Releases every gun, wheel and light until you untick it, run `-resume` or close MESH. `-pause` does the same. Turning an engine on again with `-enable` or on Hardware Control ends its pause too |
| Start MESH Automatically on Login, Start MESH Minimised, Keep MESH Running in the Background, Closing MESH Hides it to the Tray, Show MESH Notifications | The same switches as in Settings |
| Donate / Tip | Opens the MESH developer's Ko-fi page. A tip helps to pay for the tools and equipment needed to develop MESH |
| Discord | Opens MESH's Discord server, for questions |
| GitHub / Latest Release | Opens the newest MESH release on GitHub |
| Restart MESH | Closes MESH safely and starts it again |
| Exit MESH | Closes MESH safely |

**If your Linux desktop has no tray,** MESH goes to the taskbar when you minimise it, and when you
close it with Closing MESH Hides it to the Tray on. It keeps running there. To close it, please run
`./MESH -shutdown`, or turn Closing MESH Hides it to the Tray off and close its window. Start MESH
Minimised puts it on the taskbar there too.

**If MESH has a question for you** while its window is minimised or in the tray, the question waits
until you open MESH. The tray icon has a red dot until then, as does the taskbar button on Windows.
A question that is open as MESH goes to the tray waits there too. Windows that are open at the time
come back with MESH, where they were.

**More detail**

- With Closing MESH Hides it to the Tray on, MESH still closes when your system shuts down or you
  sign out ([What a close asks](#what-a-close-asks)). On Windows it
  also closes when another program asks it to, such as a Stream Deck's close action.
- A Stream Deck's close action reaches only a window it can see. To close MESH from the tray, give
  the button an Open action that runs `MESH.exe -shutdown`.
- If you turn Keep MESH Running in the Background off on the tray icon's menu, MESH's window opens
  first, as the icon goes.
- An offer of a new MESH version, or of the MSOP Plugin's stable release in place of a beta, doesn't
  wait in the tray. One that is open as MESH goes there closes, as No does. MESH offers it at its
  next check with the window open, and Home shows a new MESH meanwhile.
- **Test Mapped Lights** goes on while MESH is in the tray. Exit MESH stops it.
- The tray icon is MESH's crosshair in a ring. On Windows it changes with your taskbar's light or
  dark mode, as the taskbar button does. The title bar's icon and the logos in MESH follow MESH's
  own theme.
- On macOS it is a menu bar icon in one colour, and shows the app's icon with the dot while a
  question waits. On Linux it is on a dark circle.

### Panel View

Panel View shows your control panel over a game. Each button has the name of what it does in the
game, and is lit as your light is. You can use it on a panel with no lights too. The game keeps the
focus.

![The Panel View with Street Fighter II's controls.](manual/images/panel-view.png)

**Show Panel View**, at the top, lets your hotkey, the tray icon's menu, `-panelview` or a pause
show it. On by default. While it is off, the rest of this section is greyed.

**Panel View Hotkey** shows the view and hides it again, from inside a game too. None by default.
Click the box, then press Ctrl, Alt, Shift or Win with another key. **Clear** removes it.

**Show Panel View On** is the display it shows on. **Same as Startup Display** is the default, and
is used if the display you picked isn't connected.

**Show Over Exclusive Fullscreen Games** shows it over a game in exclusive fullscreen too. On by
default on Windows. Windows may minimise the game, or take it out of exclusive fullscreen, to do so.
On Linux and macOS it is greyed, as the view always shows.

| Setting | What it sets | Choices | Default |
|---|---|---|---|
| **Size** | How much of the display the view fills | 40 to 100% | 80% |
| **Position** | Where it is. Left and Right keep it to that half of the display | Centre, Top, Bottom, Left, Right | Centre |
| **Opacity** | How solid the view is. At 100% you can't see the game behind it | 50 to 100% | 94% |
| **Hide After** | How long it stays up. It always goes as the game ends. On Never, it stays until then, or until you press the hotkey again or run `-panelview` | Never, 5, 10, 15 or 30 seconds | 10 seconds |

**Show When a Game Pauses** shows the view as the game pauses, and keeps it up until the game goes
on. Off by default. Your hotkey still hides it. [Game
Paused](#launch-pause--exit) says which emulators and frontends tell MESH of a
pause.

**When Your Frontend Pauses** is for a frontend with a pause menu of its own, as BigBox has. It is
greyed while Show When a Game Pauses is off.

- **Beside Its Menu (on the right)** keeps the view to the right half of the display, clear of a
  menu on the left. This is the default.
- **Beside Its Menu (on the left)** is for a menu on the right.
- **For 5 Seconds** shows it where Position puts it, then hides it.
- **Don't Show** leaves it down, and hides one that the pause had already shown.

**Show Game Colours on Unlit Controls** gives a control with no light the colour the game has for
it. On by default. With it off, the control stays dark, as on your panel.

**Show Panel View**, the button at the foot, shows it now. The Setup Wizard's Frontend step has the
switch, the hotkey, both pause settings and Show Game Colours on Unlit Controls.

**What the view shows**

- Its heading has the game's name, its platform, and Playing, Paused, or Selected for the game
  highlighted in your frontend. With no game it says "No game running".
- If the game names only some of a player's buttons, any other button it uses keeps its usual name.
  The rest have no name, and are dimmed while their lights are off.
- If a MAME game names its controls for player 1 alone, every other player who plays has the same
  names, for the buttons they have.
- If MESH has no names for the game, each control shows its usual one.

**Players who sit a game out**

The view dims a player who has nothing to do in a MAME game and leaves their controls unnamed, and
your panel's lights rest for them too.

- In a one-player game, that is players 2 and up.
- In a game for two at once, such as Street Fighter II, that is players 3 and up.
- In a game where players take turns on player 1's controls, such as Galaga, Donkey Kong or Pac-Man,
  each other player with a turn keeps only Coin and Start. Those still give credits and start a game
  for more players. A player with no turn keeps nothing.

Nobody is rested if **No Colours for Players Who Sit a Game Out** is off. **Light Every Player's
Controls in One-Player Games** lights every player's controls in a one-player game, so nobody is
rested there either. Both are in [Lighting Settings](#184-during-play).

**More detail**

- MESH reads how many can play from NPlayers, then controls.dat, then MAME's own controls. A player
  that MAME gives a control to still plays, as Assault's second stick is player 2's.
- The view needs a panel set up on Control Panel. Each time you ask for it and it doesn't show,
  `Logs\panel-view.log` says why.
- On Windows the view never takes a click from the game. On Linux and macOS, a click on the view
  stays with it.
- As your frontend's pause menu opens, a view that the pause had shown moves beside it, and moves
  back as it closes. Hide After doesn't count while a pause keeps the view up.
- A view you had already put up as the game paused stays where it is, and goes at Hide After.

**More detail on the hotkey**

- On macOS the keys to hold are Ctrl, Option, Shift and Cmd, and Option needs Ctrl or Cmd with it.
  On Linux, Win is Super.
- Shift by itself works only with a key that types nothing, such as an F key, a number on the number
  pad, Insert to Page Down, Pause or Print Screen.
- If another program has the keys, a line under the box says so. Keys your system keeps for itself
  are refused. If [Read Again Hotkey](#reading-aloud) has the same keys, Panel View gets them.
- A keyboard encoder's shifted button or a Stream Deck's Hotkey action can send it.
- On a Wayland desktop it goes through the desktop's Global Shortcuts portal, which recent KDE
  Plasma and GNOME have. The desktop asks you to confirm it once, together with Read Again Hotkey if
  you set both, and may offer other keys.
- A Wayland desktop asks again when you pick new keys, and may ask when you turn **Show Panel View**
  back on. If you turn it down, a line under the box tells you and MESH doesn't ask for those keys
  at its next start. Please pick other keys.
- On KDE you can also change the keys later in the desktop's shortcut settings.
- If your Wayland desktop has no portal, the row is greyed. If it won't give MESH a hotkey, a line
  under the box tells you. Please set a shortcut in the desktop itself that runs `MESH -panelview`.

### Frontend

A frontend is the program you pick games from. It tells MESH which game is running, even one that
sends no outputs of its own ([What MESH needs from a game](#3-what-mesh-needs-from-a-game)).

**Which frontend do you use?** Turn on each one you use, from the fourteen listed. None is on by
default. If you use none, turn one on and off again, or Health Checks goes on asking. Each says
**Official** if it is tested with MESH, as LaunchBox and BigBox are, or **Experimental** if its
steps come from its own documentation.

**Search for Frontends** turns on the ones it finds running or in the usual folders. On Windows it
looks for LaunchBox and BigBox, Attract-Mode and Attract-Mode Plus, HyperSpin, RetroFE, ES-DE and
RetroBat. Please turn on any other yourself, and yours on Linux and macOS if it isn't running.

Each one you turn on shows how to point it at MESH, what quitting it does to MESH, and the last
thing MESH has heard from any frontend since it opened. [Setting up your
frontend](#274-setting-up-your-frontend) takes each in turn.

![Settings > MESH > Frontend with LaunchBox turned on.](manual/images/settings-frontend.png)

| Frontend | What this section gives you |
|---|---|
| LaunchBox and BigBox, HyperSpin, RetroFE, CoinOps | **Set Up** and **Remove**, which change the frontend's own settings and keep a copy of them. The path to copy is there too, if you would rather set it yourself |
| Attract-Mode, Batocera, Recalbox, ES-DE, RetroBat | **Install** and **Remove**, for the files the frontend runs. After Install, Recalbox needs a restart. Attract-Mode and ES-DE need a switch or two of their own turned on, which their steps give |
| PinballX, GameEx, MaLa, AtomicFE | A command for before each game and one for after, each with a button that copies it |
| Maximus Arcade | MESH's path, with a button that copies it |

Please close the frontend before you press Set Up or Remove. HyperSpin's Set Up is for version 1.5
and older. For HyperSpin 2.0, please set the path in HyperHQ, as its steps show.

**Close MESH When the Frontend Closes** closes MESH safely as you quit your frontend. Off by default,
so MESH stays open, ready for when you start your frontend again. [When the Frontend
Closes](#182-startup--shutdown) sets what your lights do until then. MESH stays open
with it on too if you started it with `-headless`, or if your frontend is PinballX, GameEx, MaLa or
AtomicFE, as those don't tell MESH that they have closed.

**Keep Games Running When Their Launcher Closes** is for games that start through a launcher, such
as Steam's. On by default. The launcher closes once the real game starts, so your frontend says the
game has ended. MESH ignores that if it comes within 5 seconds of the launch, and the game keeps its
colours and output profile.

**Idle & Attract ▸** opens Lighting > Settings at Frontend Preview Time.

**More detail**

- LaunchBox also has a list of your platforms, with the MESH platform that each takes its colours
  from.
- On Linux and macOS, only Attract-Mode, Batocera, Recalbox and ES-DE can be turned on, as the rest
  are Windows programs.
- The Setup Wizard's Frontend step has the same steps. So does Help > Guides > Frontend, without the
  buttons and the lines on each one's state.
- A change is saved at once. Each time MESH opens, it checks that the frontends it set up still run
  this MESH, and notifies you if one doesn't ([A program no longer set up for
  MESH](#a-program-no-longer-set-up-for-mesh)).
- A frontend's quit doesn't close MESH while the Setup Wizard is open. If your frontend opened MESH
  and closes while MESH is still starting, MESH closes once it's ready.
- A game kept running this way ends at the next thing your frontend tells MESH, apart from its
  screensaver or a pause.
- On Windows, this switch also has MESH read which game Steam is running, if Steam is on your PC. It
  does so for a game on your frontend's Steam, Windows, PC Games, Epic Games, U-Shoot, MUGEN,
  OpenBOR, Linux, Mac OS or Web Browser platform. A platform of your own filed under Windows or
  U-Shoot counts too. The game then ends as it closes in Steam, with its Game Exit Animation. Steam
  has up to 30 seconds from the launch to start it.
- A game on those platforms that Steam didn't start can keep its colours too, if it sends no outputs
  and closes between 5 and 30 seconds after its launch. They stay until your frontend's next event,
  or until the 30 seconds are over.
- A game that sends its own outputs, as U-Shoot's do, keeps its colours until those stop, even if it
  closes in Steam first. If they stop before your frontend reports the game's end, the game ends at
  that report, however soon after the launch it comes.
- A game that ran in Steam for less than 30 seconds doesn't end as it closes there, as a game's own
  launcher can close that soon. It stays lit until your frontend's next event. If your frontend
  reported its end more than 5 seconds after the launch, it also ends by itself once 30 seconds have
  passed since the launch.

### Notifications

Click a notification to open MESH on the page it is about.

**Show MESH Notifications** turns them all on or off, as does the tray icon's menu. Each kind has a
switch of its own too, and a **Test** button that sends a sample. All are on by default.

| Notification | Sent when |
|---|---|
| Start-Up Summary | MESH has started, as one summary in place of several notifications |
| Game Detected | A game has started, by its own outputs or from your frontend. It gives the game's title. A pinball table that DOF's log starts goes by its name there. If the log has only its rom, it goes by MAME's title, or by the rom if MAME has none |
| Game Has No Control Colours Yet | A game ran with no colours. It is sent once for each game, which is then listed as SEEN on Game Controls & Colours. It needs [Record Games Missing Colours](#185-game-colours) on, which is the default |
| Engines Hooking | MAME connected, or MESH started driving your peripherals or lights |
| Problems Detected | Something needs your attention, such as a device MESH couldn't open or a port another program holds |
| Question Waiting | MESH has a question while its window is minimised or in the tray |
| Update Available | There is a newer MESH, MSOP Plugin, plugin database, [Piper](#piper-set-up) or model of the voice you use. For Piper and its voice it is sent only if MESH's window is minimised or in the tray, as MESH asks otherwise |
| Install / Update Completed | An install or update of the MSOP Plugin has finished, one run from the command line included, or MESH has updated Piper or your voice model. For those two it is sent only if MESH's window is minimised or in the tray |

**Persistent Notifications** keeps each one on screen until you click it away. Off by default. Up to
six stay at once, and a seventh takes the place of the oldest.

**Where a click takes you**

- Game Has No Control Colours Yet opens Game Controls & Colours on that game.
- A board that has moved to another player opens Lighting > LED Controllers on that board.
- A device MESH skipped opens Peripherals > Devices on that device.
- An update of Piper or your voice model opens Settings > MESH > Voice Speech.
- One that has no page, such as Question Waiting, opens MESH's window.

**More detail**

- MESH's own notification, which Persistent Notifications uses, has a button that names the page, or
  **Open MESH** if it has none. Only that button opens it, and a click anywhere else puts the
  notification away.
- **On Windows,** the others come from MESH's tray icon. If Keep MESH Running in the Background is
  off there is no tray icon, so MESH shows its own for about 8 seconds. MESH running as a service
  with `-headless` shows none.
- **On Linux,** they are sent through `notify-send`, by a `-headless` service too. A click opens the
  page only with libnotify 0.7.10 or later.
- **On macOS,** the system asks the first time MESH.app starts whether MESH may show them. If you
  turn them off in System Settings, MESH shows none and Health Checks says so.
- On macOS, they come from Script Editor until you have answered that question, or if MESH runs
  outside MESH.app. A click on those opens nothing. `Logs\notifications.log` says why.
- On macOS, a click on a notification from before MESH last started only opens MESH. If MESH ends
  while it is setting up macOS's notifications, it uses Script Editor's for the next three starts,
  then tries macOS's again.
- A pinball table never sends Game Has No Control Colours Yet.

### Control Labels

This is how MESH names your controls everywhere. It changes only the names you see, never how
anything is mapped. **Input Map** is the default, and names each control by the key or button it is
mapped to, or by MAME's name if it has none.

The other twelve are MAME, Arcade, Brook x RPEG, Fighter, GP2040-CE, Nintendo, PlayStation,
RetroArch, RetroPad, SDL GameInput, SDL XInput and Xbox. The list shows what each calls the first
three buttons of a six-button player, and [Where each control
goes](#97-where-each-control-goes) has every name in one table.

You can also change it with the pickers on Home, Control Panel, Effect Stacks, Edit Lights and Game
Controls & Colours, and in the combo and Panel Layout editors.

### Voice Speech

MESH can read a game's controls aloud as it launches, and say a line of your own as MESH or a game
starts or ends. Both are off by default.

| Part | What it is for |
|---|---|
| [Reading Aloud](#reading-aloud) | Reading a game's controls as it launches |
| [Spoken Events](#spoken-events) | The lines said as MESH or a game starts or ends |
| [Voice](#voice) | The voice, its volume and its speed |
| [Piper Set-Up](#piper-set-up) | Piper and its voice models, shown only while Piper is the voice engine |
| [Speech Lines](#speech-lines) | The sound files MESH keeps so that it can speak at once |

The Setup Wizard's [Voice Speech step](#5-getting-started-and-the-setup-wizard) sets the first
switch, the engine, the voice, Voice Volume and the hotkey.

![Reading Aloud on, with the Read Again Hotkey under it.](manual/images/settings-read-aloud.png)

#### Reading Aloud

**Read Control Labels Aloud After a Game Launches** reads each control the game uses that has a
light on your panel, once the game's lights are set. It says the control's name, as [Control
Labels](#control-labels) has it, and what it does in the game, such as "Button 1, Fire". That
control's lights flash as it is read, in the colour they are showing, while the rest dim. Off by
default.

A control with no light isn't read, so please map your lights first ([Map Lights to
Controls](#map-lights-to-controls)).

**Read Each Game Once Per Session** reads each game at its first launch only, each time you run
MESH. Off by default, so a game is read at every launch. It is greyed while the first switch is off.

**Read Again Hotkey** reads the running game's controls again. You set it as you do the [Panel View
hotkey](#panel-view). None by default. It works with the first switch off too, and while the game is
paused. A press during any reading stops it.

**Revert to Defaults** puts these three back.

**What is read, and in what order**

1. Player 1's controls, with a joystick read once. It takes the game's own word for the stick, if it
   has one. Start and Coin come last.
2. Any other player's control that the game names differently, starting with the player, such as
   "Player 2, Button 1, Kick".

Another player's button that does the same as one of player 1's flashes with that line and isn't
read again. If Jump is player 1's Button 1 and player 2's Button 3, it is read once with both lit.

**What stops a reading**

- You press a button on your panel. While a game is in front, keys and mouse buttons count only with
  [Read Button Presses Outside MESH](#button-presses) on. For those, a group of controls must also
  react to a press, or MESH must be watching for a combo.
- You pause or end the game. A reading you asked for with the hotkey goes on through a pause.
- On Windows, one of the game's INI file commands plays a sound, as MESH plays one sound at a time
  there.

**More detail**

- The reading waits for the game's launch animation to end, and starts at least 4 seconds after the
  game does. On Windows it also waits for a sound an INI file is playing.
- A pinball table is never read at its launch, but the hotkey reads one. [Game
  Colours](#185-game-colours) says which games MESH treats as tables.
- If MESH isn't lighting the game, the voice tells you first and reads the controls with no lights
  flashing. It names LEDBlinky, the hooker program or DOFLinx if one of them lights the game, and
  tells you if MESH's lighting is off or paused.
- If MESH gives a game's buttons to DOFLinx, or its LED controllers to LEDBlinky during play, it
  keeps them until the reading ends or is stopped, or for 20 seconds after the game starts. With
  Read Each Game Once Per Session on, that wait comes only at a game's first launch.
- With Allow DOFLinx to Drive All LED Controllers off, MESH still lights the buttons in DOFLinx's
  games, so they flash as they are read.
- If DOFLinx or LEDBlinky has the lights by the time you press the hotkey, the voice names it first
  and no lights flash.
- A reading you ask for doesn't count as the game's reading after its launch. Nor does one stopped
  before its first line, or one where the voice failed on that line, so the game is read at its next
  launch.
- Keys that the Panel View hotkey already has stay with it, and the row says so.
- MESH running as a service with `-headless` reads your games too, if the machine it runs on [has a
  voice](#a-voice-for-the-service). The Read Again Hotkey doesn't work there, as
  it needs MESH's window.
- `Logs\read-aloud.log` has each line read, and why a reading stopped.

#### Spoken Events

MESH can say a line of your own at four moments. Each has a switch, off by default, a box for its
words and a **Test** button.

| Moment | Its words by default | When it is said |
|---|---|---|
| **MESH Starts** | MESH is ready. | Once MESH and its engines have started, but not after a restart, an update or a move of the settings folder |
| **MESH Closes** | Goodbye. | As MESH closes, which waits up to 3 seconds more for it to end, once any reading has stopped. MESH stays silent as it hides to the tray or restarts |
| **A Game Starts** | Launching {game}. | Once as each game starts. The reading of its controls waits for it |
| **A Game Ends** | Closing {game}. | As the game ends |

A game's words can hold `{game}`, `{platform}` and `{emulator}`. `{game}` is the game's name without
the versions and regions in its brackets. Its short forms are spoken as words, so "vs." is spoken as
"versus". MESH leaves out any of the three it doesn't know, with the small word before it, such as
"on", or the brackets around it. If you empty a box, MESH stays silent at that moment. A box takes
up to 300 characters.

`{emulator}` can be MAME, RetroArch, Dolphin, DuckStation, Flycast, Keisho, Namco 2x Systems, PCSX2,
Supermodel or TeknoParrot. MESH knows it from the game's outputs, your frontend and its settings, or
your TeknoParrot install. For any other emulator it is left out.

**Test** says the words now, with the running game's names, or Pac-Man's if no game is running.

**Prepare Game Lines Ahead** makes each game's start and end lines now, so that none has to be made
as you play. It covers the games in [the libraries MESH can read](#speech-lines) and those MESH has
seen start.

MESH first times a few lines, then says how many it will make, for how many games, how long that
takes and how much room they need, and asks before it goes on. **Stop Preparing** keeps the lines
made so far.

**Clear Event Lines** deletes every line kept for these moments, after asking you. It is greyed
while lines are being prepared, and when there are none. MESH's own two are made again at once if
their switches are on. The line beside it says how many there are and how much room they take.

**Limit the Room Event Lines Take** deletes the oldest of your games' lines once the lines take more
than the size in its box. Off by default. The size is 100 MB unless you change it, and can be from
10 to 10,000 MB. Preparing stops there too.

**Revert to Defaults** puts back the four switches, their words and the limit.

**More detail on making the lines**

- MESH's own two lines are made as you turn their switch on. A game's are made the first time it
  starts or ends, which takes longest with a high quality Piper voice. After that each is spoken at
  once.
- After you change the voice or its speed, or update Piper or the voice model, MESH makes its own
  two lines again by itself. If you had prepared your games' lines ahead, [it asks](#speech-lines)
  whether to prepare them again. If not, their old lines stay until you clear them.
- If you change a moment's words, its kept lines are deleted. MESH's own are made again at once, and
  a game's the next time it is said.
- Prepare Game Lines Ahead is greyed while A Game Starts and A Game Ends are both off. It waits
  while a game is running, and a bar shows how far it has got. If it has 8 lines or fewer to make,
  it makes them without asking.
- Words without `{game}` need fewer lines. A game on two platforms needs two if the words hold
  `{platform}`. Words with `{emulator}` can't be made ahead, as MESH is sure of the emulator only as
  the game runs.
- The lines are in `Cache\Events`, in a folder for each moment. Clear Speech Lines leaves them
  alone, and Clear Event Lines leaves the controls' lines alone.

**More detail on when they are said**

- A newer line stops one still being said. One that hasn't begun by then is never said.
- The start and end of a pinball table are said too.
- MESH knows neither `{platform}` nor `{emulator}` as DOF's log starts a game or a table. If MAME
  then starts that game, the line for its end has both.
- If neither your frontend nor its settings name the emulator, the line for a game's start can leave
  `{emulator}` out. The line for its end can have it, once the game's outputs show which emulator
  runs it.
- MESH running as a service with `-headless` speaks them too, if the machine it runs on [has a
  voice](#a-voice-for-the-service). Commands that end once they are done never
  do.
- `Logs\read-aloud.log` has each line said, or why one wasn't.

#### Voice

**Voice Engine** decides where the voice comes from.

- **System Voices** are the ones your system has. This is the default.
- **Piper AI Voices** are voice models for [Piper](https://github.com/OHF-Voice/piper1-gpl), a
  separate program that runs on your own computer. [Piper Set-Up](#piper-set-up) looks after it.
- **Another Program** runs a voice program you name, once for each line.

If you pick Piper AI Voices before you have Piper, **Set Up Piper** shows, with the size of the
download. One press downloads Piper and a voice model to start with, and picks that voice. In
English that is Cori, a high quality voice. The line under it shows the progress, or why it failed.

**Voice** is the voice itself.

- For System Voices, **System Default** is the one your system's own settings choose, and the rest
  of the list is every voice it has.
- For Piper, the list is every voice model in your voice models folder, by name, quality and
  language, such as "Alba, medium, English (Great Britain)". Piper's own say Official, and any other
  says Custom.
- If you have Piper but no voice model, the list is greyed and **Download a Voice Model** under it
  takes you to that row of Piper Set-Up.

**Command Line** takes the place of Voice for Another Program. Type the program first, then what it
needs, with `{text}` where the words go and `{output}` where the WAV file goes. Add `{speed}` if the
program takes one, which MESH fills in as 1.25, for example. Put a path with spaces in double
quotes.

```
"C:\Voices\voice.exe" --text {text} --out {output}
```

**Test** says the words you type in the box beside it, or "Button 1, Fire" if it is empty. Enter
does the same.

**Voice Volume** is from 0 to 100% of the voice's own full volume. 100% by default. Drag its slider
or type a number, as for Voice Speed. Your games' own sounds keep their volume.

**Voice Speed** is from 0.50x to 2.00x of its own pace, in steps of 0.05. 1.00x by default. Another
Program follows it only if its command line has `{speed}`.

**Revert to Defaults** puts back the engine, each voice, Piper's program and voice models folder,
the command line, Voice Volume and Voice Speed.

**More detail**

- A voice that can't speak stays silent, and MESH never uses another in its place. The page gives
  the reason. For a system voice, a Piper that can't run on your computer, or a Linux system with no
  `aplay` or `paplay`, press Test to see it.
- On Windows, System Voices are both its SAPI voices and its newer ones. On macOS they are the
  voices of `say`. On Linux they are speech-dispatcher's, which MESH uses through `spd-say`.
- Set Up Piper gives you Cori if your computer is set to English, whatever the country. In most
  other languages it looks for a medium quality voice in your language and country, then for the
  nearest it can find. If Piper has none that reads your language well, you get Cori too.
- If the voice model you chose is still in your voice models folder, Set Up Piper keeps it and
  downloads only Piper. If you pick another engine while it downloads, the voice model is still kept
  for Piper.
- A high quality voice like Cori takes about three times as long to make a line as a medium one. If
  your PC is slow to read a game's controls, please try Cori at medium quality, from **Download a
  Voice Model**.
- Piper's voice list reads the folder again each time you open it. The line under it tells you if
  the voice model you chose is gone, needs a newer Piper than Piper's 2023 release, or is for a
  language Piper can't read with it yet. On Windows it also tells you if Piper can't open it,
  because its file name or a folder's name has an accent or another script.
- MESH refuses a command line without `{text}` or `{output}`, and one that runs a `.bat` file, a
  `.cmd` file or `cmd`, as Windows would read the words as commands. The line under the box says so.
  MESH uses no shell, so the words reach the program as they are.
- On macOS, please give the program's full path, as a MESH started from Finder doesn't search
  Homebrew's folders.
- Test tries a command line you have typed before you leave its box.
- Voice Speed is exact for Piper and Windows' newer voices. For SAPI voices and on Linux it is close
  to the speed you choose. On macOS, `say` takes it in words a minute.

#### Piper Set-Up

This part shows while Piper AI Voices is the engine. Once MESH finds Piper and a voice model, a
green line says so, and the rows start folded behind **Show Set-Up ▸**.

**Piper Program** is the folder that holds Piper. Leave it blank to use MESH's own,
`Voices\Piper\Program` in MESH's settings folder. The line under the box says whether Piper was
found.

- **Download Piper** fetches the one made for your computer into MESH's own folder. It shows while
  the box is blank and there is no Piper in that folder. It is 14 to 20 MB.
- **Update Piper** takes its place when there is a newer release. While Piper AI Voices is your
  Voice Engine, MESH also asks you once about each new release ([Piper and your voice
  model](#piper-and-your-voice-model)).
- **Browse** picks a Piper you keep elsewhere, and **Open Folder** opens its folder.
- **Releases** opens [MESHpiper's releases](https://github.com/djGLiTCH/MESHpiper/releases) in
  your browser. If you download one yourself, take the one named for your system and processor.

**Voice Models Folder** is the folder that holds your voice models. Leave it blank to use MESH's
own, `Voices\Piper\Models` in MESH's settings folder.

- **Import Voice Model** copies in a voice model you already have. Pick its `.onnx` file, and MESH
  takes the `.onnx.json` beside it too.
- **Browse** picks a folder you keep elsewhere, and **Open Folder** opens the one in use so that you
  can copy voice models in yourself.
- **Voice Models Page** opens [Piper's voices page](https://huggingface.co/rhasspy/piper-voices),
  which lists Piper's own.

**Download a Voice Model** lists the voice models from Piper's own list, as this version of MESH
carries it. They are under a heading for each language, with each one's quality and size. Type part
of a name or a language to narrow it. Downloaded shows in green beside those you have, and Not
Downloaded in red beside the rest. **Update Ready** shows in amber beside one you have if Piper's
list has a newer model of it.

- **Voice Model Page** opens the page of the one you picked, with its licence. Each has a licence of
  its own, and some are for non-commercial use only, so please read it before you download.
- **Download Voice Model** fetches it into your voice models folder. Each is 20 to 140 MB.
- **Update Voice Model** takes its place for one that is Update Ready. It puts the newer model where
  the old one is, so a voice you chose stays chosen. MESH asks you once about a newer model of the
  voice you use, as it does about Piper.

**More detail**

- A second press cancels any of these downloads. Only one runs at a time, here and in the Setup
  Wizard alike, and the other download buttons are greyed until it ends.
- MESH checks each download before it uses it, Piper by its SHA-256 and a voice model by its size
  and MD5. If a download of Piper fails, fails its check or is cancelled, the Piper you had stays as
  it was.
- The release MESH fetches is the one this version carries, or a newer one the MESH developer has
  signed ([Updates, storage and platforms](#29-updates-storage-and-platforms)). MESH names the
  release beside the program. It learns of a newer one as it checks for its own updates, and never
  downloads Piper by itself.
- Update Piper replaces the program folder whole and leaves your voice models alone. MESH never
  offers to update a Piper you browsed to, and doesn't ask about it or its voices.
- If Piper is still reading once an update has downloaded, MESH waits for it to finish. After a
  minute it stops waiting and tells you that nothing was replaced. Your next press uses the file
  already downloaded, unless you close MESH first.
- With MESH running as a service with `-headless`, `headless.log` names a newer Piper or voice
  model, as MESH can't ask.
- The download list leaves out the voice models Piper can't speak with yet, such as those in Hebrew,
  Japanese and Thai.
- A folder you browse to can hold `piper_exe` from MESHpiper or `piper` from Piper's 2023 release.
  With the 2023 one, a download never replaces a voice model you have, as Piper may not read with
  a newer one.
- MESH won't download Piper if your voice models folder is inside the program folder.
- Any voice model made for Piper works. It is an `.onnx` file with its `.onnx.json` beside it, in
  the folder or in a folder inside it. The list takes its name from the `.onnx.json`. Import refuses
  one without its `.onnx.json`, and asks before it replaces one of the same name.
- Piper on Windows can't open a file with an accent in its name. On Windows, Import Voice Model
  takes the accents out of the name as it copies. It refuses a name in another script, such as
  Greek, and asks you to rename it first.
- A voice model you download is picked for you if you have none chosen, if the chosen one's file is
  gone, or if Piper can't open it. Pick one you import from Voice yourself.
- Open Folder makes MESH's own folder if it isn't there yet. It can't open one of yours that is
  missing.
- In portable mode, a folder inside MESH's own is still found if you move MESH.

#### Speech Lines

MESH makes each line into a sound file the first time it is needed, and keeps it so that it is said
at once the next time. The lines for Spoken Events are kept apart from these.

The **Voice** list above shows the room each voice takes, with its lines at every speed.

![Speech Lines, with its prepare button and its deletes.](manual/images/settings-spoken-labels.png)

**Prepare Speech Lines for My Games** makes the lines of every game in your frontends' libraries
ahead of time, in the voice you chose. It reads the libraries of the frontends you turned on in
[Frontend](#frontend-1), and includes the games MESH has seen start. The games you play most come
first. **Stop Preparing** keeps the lines made so far.

**Clear Speech Lines** deletes every line kept, in every voice. The line beside it says how many
there are, the room they take, the room your Piper voice models take, and the two together.

**Delete Other Voices' Speech Lines** deletes every line the voice chosen now doesn't use. They are
the lines of other voices and speeds, and those from before an update.

**Delete Other Voice Models** deletes every Piper voice model in your voice models folder but the
one chosen now. If you have none chosen, it deletes them all. Each one's `.onnx.json` goes with it.
You can download one in MESH's download list again, but any other is gone for good.

The last three ask you first, and say how many files there are and how much room they take. They are
greyed while MESH is preparing lines, and when there is nothing to delete. Delete Other Voices'
Speech Lines can be pressed while any lines are kept, and says so if they are all the chosen
voice's.

**When you change the voice or its speed,** the lines have to be made again. If you have lines in
other voices and games to prepare, MESH asks you once what to do, a few seconds after your last
change. The start and end lines of [Spoken Events](#spoken-events) are part of the same question if
you had prepared them ahead.

- **Delete Others and Prepare** deletes the lines the new voice doesn't use, then prepares your
  games in it. Your games' start and end lines in other voices are deleted too.
- **Keep Others and Prepare** keeps them, and prepares the new voice's beside them.
- **Not Now** changes nothing. Each line is made in the new voice as it is needed.

**After an update** of Piper, of the voice model you chose or of MESH itself, the same voice may
read a line differently. The lines made before it are then no longer used, and MESH asks you the
same question, once every download has ended. Not Now leaves them on your drive, and each line is
made again as it is needed. The same goes if you change between MESH's own Piper and one you browse
to, or replace the voice model with Import Voice Model.

**More detail on preparing**

- MESH reads LaunchBox's library, the `gamelist.xml` files of ES-DE, RetroBat, Batocera and
  Recalbox, Attract-Mode's romlists with its stats and favourites, and HyperSpin's databases with
  their favourites. A game in two libraries is prepared once, and a line that two games share is
  made once. Games you have hidden in LaunchBox or in a `gamelist.xml` are left out, and so is a
  game with no lit control. MESH can't read any other frontend's library, so those games are
  prepared once MESH has seen them start.
- ES-DE, RetroBat and Batocera list only the games they have scraped, played or edited. Any other
  game's lines are made as they are needed. Recalbox lists every game it finds, and MESH reads all
  its lists but those of its ports.
- The lines that belong to no one game are made first, such as Test's and those said when MESH isn't
  lighting a game. Next come the games MESH has seen launched, the most launched first. Your
  favourites follow, then the games your frontend says you have played, the most played first and
  then the latest. The rest are from A to Z.
- It works at a low priority, and only while no game is running. If you launch one, it waits and
  goes on once the game ends. It stops if your drive would have less than 1 GB free.
- Before you prepare a voice, the line under the button says "Not prepared in this voice yet." After
  that it says how far it has got and how long is left, and a bar shows the share done. Lines you
  already had are counted. If you stop it, the line says where.
- When it finishes, the line says how many lines were made, for how many games, how much room they
  take and which libraries they came from. From the next time you run MESH, it gives the day, how
  many lines are ready and which libraries they came from. A new voice or speed, an update, or
  Clear Speech Lines, makes the voice unprepared again.
- System Voices on Linux say each line as it comes and keep none, so there is nothing to prepare,
  here or in Spoken Events.
- In a simulated run, MESH makes nothing and says how many lines your games need and about how much
  room they would take. It also reads nothing aloud, and writes each line to the log.

**More detail on the files**

- They are in `Cache\Spoken Labels`, in a folder for each voice at each speed. An update that
  changes how a voice reads starts a new one.
- The lines of a speed you no longer use are kept, and used again if you go back to it.
- Piper makes all of a game's lines in one run, so it loads the voice model only once.
- They are kept at full volume, so a new Voice Volume makes none of them again and asks you nothing.
  On Windows and Linux, MESH makes a copy at your volume as it plays one.
- If you replace a Piper voice model or change the command line, the lines are made again.
- Clear Speech Lines and Delete Other Voices' Speech Lines do nothing while a game is running, and
  say so. Try again once it ends.
- Delete Other Voices' Speech Lines deletes nothing if the voice chosen now can't speak or keeps no
  lines, as MESH can't tell which lines are its own.
- The question after a change of voice or an update also gives how many lines you have, how much room
  they take and, if MESH has prepared before, about how long that many takes.
- If Piper or another program can't make a line, its own last words are in `Logs\read-aloud.log`.

## 20.2 Hardware Control

**Mode: Basic and Advanced.**

See its own chapter, [Hardware Control](#21-hardware-control).

## 20.3 Peripherals

**Mode: Basic and Advanced.**

This is the same page as Peripherals > Settings ([The Peripherals
tab](#142-settings)).

## 20.4 Lighting

**Mode: Basic and Advanced.**

This is the same page as Lighting > Settings ([Lighting Settings](#18-lighting-settings)).

## 20.5 Companion Software

**Mode: Advanced only.**

MESH can start and close other programs with itself, such as a frontend helper, a tracker or an
on-screen display. You can list up to nine.

Your hooker program, LEDBlinky and the Sinden software are set up on [Hardware
Control](#21-hardware-control) instead, and the note at the top has a button to it. MESH won't take
any of them here, even if you haven't set them up there.

1. Turn on the switch before **Companion Software**. It is off by default, and the rest is greyed
   until you do.
2. Press **+ Add Program**, or **+ Add Another Program** once you have one.
3. Turn on the entry's **Enabled**, and **Browse** to the program. MESH fills in its name if you
   haven't typed one.
4. Turn on **Auto-Launch**, **Auto-Close** or both.

| Setting | What it does | Default |
|---|---|---|
| **Enabled** | Has MESH use this entry. The rest of the entry, apart from the red bin, is greyed while it is off | Off |
| **Open File** | Starts the program now. Greyed until the path is a program that is there | |
| **Auto-Launch** | Starts the program with MESH | Off |
| **Delay (s)** | How long after MESH starts to wait, from 0 to 600 seconds. Greyed while Auto-Launch is off | 0 |
| **Auto-Close** | Closes the program with MESH, if Auto-Launch started it | Off |

The red bin removes an entry, asking first if it has a program set, and the numbers of those below
move up.

**More detail**

- Auto-Close never closes a program you started yourself or with Open File. If the program is
  already running, MESH doesn't start a second copy, and leaves that one running as it closes.
- **During its delay,** MESH doesn't start a program if you turn it, its Auto-Launch or the switch
  at the top off. It doesn't either if you remove the program, change its path, or set a LEDBlinky
  folder on Hardware Control that has it inside.
- The programs MESH won't take are Lightgun.exe, LightgunMono.exe, LEDBlinky.exe, the four hooker
  programs, and anything inside the LEDBlinky folder set on Hardware Control. The entry says so in
  red and is skipped.
- If you turn the switch at the top off, a program MESH has already started still closes with MESH
  if its Enabled and Auto-Close are on.

---

# 21. Hardware Control

**Mode: Basic and Advanced. INI Files, Pixelcade's Console Names and the rows under MESH runs your
Hooker INI files are Advanced only.**

Settings > Hardware Control decides what drives your peripherals and LED controllers. MESH drives
both by default, so most people can leave this page as it is. Change it if you use another program
beside MESH, such as a [hooker program](#hooker-program), LEDBlinky, DOFLinx or
the Sinden software, or if you have a Pixelcade. The list on the left picks a section.

| Section | What it is for |
|---|---|
| [Hardware Controller](#211-hardware-controller) | What drives your peripherals and LED controllers |
| [Output Routing](#212-output-routing) | How a game's outputs reach MESH and other programs |
| [INI Files](#213-ini-files) | The files a hooker program reads |
| [LEDBlinky](#214-ledblinky) | Sharing your LED controllers with LEDBlinky |
| [DOFLinx](#215-doflinx) | Sharing your MAME games with DOFLinx |
| [DOF Outputs](#216-dof-outputs) | Taking a pinball table's outputs from DOF |
| [Pixelcade](#217-pixelcade) | Your Pixelcade marquee and Pulse strips |
| [Sinden Software](#218-sinden-software) | Keeping your Sinden lightguns and MESH in step |

Peripherals > Settings and Lighting > Settings each say what drives their devices, with a button
back to this page.

**The folder boxes.** MESH checks a folder once you stop typing, or at once when you press Enter or
leave the box. The line under the box says what it found, in green for the right folder and amber
for a wrong one. Hooker Content Folder has no such line.

**Revert to Defaults**, at the foot of each section, puts that section back to its defaults, and
first lists every setting it would change. The folders and files you chose, the Sinden profile MESH
reads, a hooker program's launch settings and the Companion Software page stay as they are.

## 21.1 Hardware Controller

**Hardware Controller** is the choice the rest of the page follows. The line beneath it says what
your choice means.

![Who drives your devices, on Settings > Hardware Control.](manual/images/hardware-controller.png)

| Choice | What drives your devices |
|---|---|
| **MESH runs everything natively from your profiles** | MESH, for both. Your peripheral profiles drive the peripherals, and your game colours and effects light the LED controllers. This is the default. |
| **MESH runs your Hooker INI files** | MESH, for both. The peripherals follow the INI files of a hooker program, MAMEhooker packs included, in place of your profiles. |
| **An external program runs your Hooker INI files** | A hooker program drives the peripherals, from INI files MESH writes into its folder. |
| **Nothing** | Nothing. MESH still follows your games and passes their outputs on to other programs, and a Pixelcade marquee still works. |

**Native Peripheral Control** is MESH driving your peripherals, and **Native LED Control** is MESH
lighting your LED controllers. Both follow this choice, and the second also follows Lights the LED
Controllers.

A file you change outside MESH is used from the next game. An output profile or Game Events change
you save in MESH reaches a running game at once if MESH is driving your peripherals for it. With no
peripherals or no LED controllers set up, the [engine](#engines) for them waits
until you have some. Under **MESH runs your Hooker INI files**, the files still run with no
peripherals set up.

**Lights the LED Controllers** decides what lights them, and when. It shows for every choice but
Nothing, and only one program lights them at a time.

- **MESH** lights them the whole time. This is the default.
- **MESH during play, LEDBlinky between games** shares them with LEDBlinky.
- **LEDBlinky during play, MESH between games** shares them the other way round.
- **LEDBlinky** lights them the whole time, and MESH's own lighting is off.
- **The external program** lights them from its INI files. It shows only while an external program
  drives your peripherals, by that program's name once its folder is set.

[LEDBlinky](#214-ledblinky) explains how the two take turns, and has this same dropdown.

A change is made as you pick it. MESH asks first if it would stop MESH driving your peripherals or
your LED controllers, or rewrite the files in a hooker program's folder. After a rewrite, restart
the hooker program so that it reads them.

### Running your own INI files

These rows show in Advanced mode, under **MESH runs your Hooker INI files**.

- **Hooker Content Folder** is where MESH reads the files from. If it has an `ini` folder inside,
  MESH reads that. It is MESH's own GamesExportINI folder by default. Choose a MAMEhooker folder to
  use its files where they are. **Restore Default** puts MESH's folder back.
- **Allow App & File Commands** lets the files start and close programs, and copy or delete files,
  with MAMEhooker's `cmd`, `cdw`, `cpy` and `kll` commands and OutputHooker's `apl` and `apc`. Off
  by default. Please leave it off unless you trust every INI file you run.
- **Underscores as Spaces in UDP Text** sends each underscore in a `udp` command's text as a space,
  and `%comma%` as a comma, as MAMEhooker does with its own text commands. Off by default.

**More detail**

- A game with no INI file is run from its profile.
- If the folder isn't there, MESH uses GamesExportINI and does not say so.
- Commands to a lightgun or a serial device do nothing for a player with no device. If no player has
  one, Diagnostics > Device Monitor logs the first each game skips. All others run with or without a
  device. They are for boards, sound, displays, `udp` and `hpr`, and on Windows an XInput gamepad's
  rumble. App and file commands run too, if you allow them. `ffe` and `fft` never run.
- While MESH is lighting the LED controllers, LED-Wiz commands don't run. Ultimarc's `uls`, `uli`
  and `ulk` do, but only on ports that MESH doesn't light, and never on a PacDrive, U-HID or
  Blue-HID that MESH uses. An `hpr` command to a network LED controller MESH lights doesn't run
  either. In LEDBlinky's turn, all of them run. `ulf`, `uld`, `ulc` and `ulp` never run.

### Using an external program

**Hooker Program Folder** is the folder of the program that drives your peripherals. MESH recognises
Hook Of The Reaper and QMamehook, and on Windows MAMEhooker and OutputHooker. **Search** finds a
running copy or an installed one, and on Linux and macOS only a running one. It can't find a Python
version. **Browse** picks the folder, and **Open Folder** opens it. The line under the box turns
amber if the folder holds none of them, or more than one.

MESH hands over your peripherals as you make the choice, and starts the program once it recognises
it. To fill the program's folder with files, install or update the MSOP Plugin, then press **Hooker
INI Game Files** in [INI Files](#213-ini-files). Each program can drive only some lightguns, as
[Lightguns in each program](#lightguns-in-each-program)
says.

**Auto-Launch** starts the program with MESH, after its **Delay (s)** in seconds. **Auto-Close**
closes it with MESH. Both turn on each time you choose the program, and you can turn them off. They
are greyed until MESH recognises the program.

**More detail**

- MESH writes its files each time the MSOP Plugin is installed or updated. An automatic update
  writes only to a folder that an install or update you started has already filled. While
  Auto-Compile Hooker INI Files is on in [INI Files](#213-ini-files), it also writes each game's INI
  file as the game starts. Hook Of The Reaper takes its own kind of game files at an install or
  update.
- Once you have pressed Hooker INI Game Files, or a game has started with Auto-Compile on, MESH
  keeps the files right by itself. It writes them again when you change a setting they are made
  from, such as a gun's COM port. It also does so when you plug a gun in or take one out, and when
  you change between the Stable and the Beta MSOP Plugin. If a game is running, it waits for it to
  end. It may not notice a gun that is only a COM port until your next change, the end of a game or
  a **Refresh** in Health Checks. To have it noticed at once, press **Hooker INI Game Files**.
- **QMamehook** normally reads INI files from a folder of its own, so MESH starts it with `-p` and
  the `ini` folder beside it. If it is running already, please close it, then restart MESH with its
  Auto-Launch on. One you start yourself reads its own folder, unless you give it the same `-p`. If
  you have written files in its own folder, MESH leaves it reading those and tells you.
- **During its delay,** MESH doesn't start the program if you turn Auto-Launch off, change the
  folder or choose MESH in its place.
- If you choose an external program again, MESH reads the folder still in the box and starts using
  the program it finds there. The folder is there after a restart too. Nothing changes until MESH
  has read it.
- If MESH found no program in the folder you set, an external program is still your choice after a
  restart, but the box is blank.
- Unless the program lights your LED controllers, MESH leaves the LED-Wiz and Ultimarc commands out
  of the files, so the program can't light them as well. If you change what lights them, the files
  the MSOP Plugin brought are rewritten at once, and MESH writes the ones made in INI Files again a
  few seconds later.
- If you make that change while the MSOP Plugin is being installed or updated, MESH rewrites the
  files when that ends, then tells you to restart the program.
- MESH won't start a second copy of a program that is running, and closes only a copy it started. On
  Linux and macOS, MESH can see a Python version only if MESH started that program since it last
  opened. Otherwise it may start a second copy, and Health Checks may say the program isn't running.
- Choosing MESH again gives your peripherals back to MESH, and takes back the INI files it wrote in
  the program's folder. It leaves the program running, so please close it. Hook Of The Reaper keeps
  its own game files, so it can still drive a gun until you do.

**What happens to files of your own**

An install or update of the MSOP Plugin, or a rebuild from [INI Files](#213-ini-files), can change files
in the program's folder.

| When | What MESH does there |
|---|---|
| Before its first change | Zips the `ini` folder, or Hook Of The Reaper's `defaultLG` folder, beside it. MESH never writes over that zip, and makes another only if it is gone |
| The program is the one you chose, on an install or update | Replaces files that have the same name as MESH's. For Hook Of The Reaper, it replaces the whole `defaultLG\MAME_LUA` folder |
| The program is the one you chose, on a rebuild | Writes the INI files the program opens, and takes back any other it wrote there, bar any you have edited. It leaves a file of your own that the program opens, and tells you |
| The program is no longer the one you chose | Takes back the INI files a rebuild wrote, bar any you have edited. The next install or update deletes the INI file of each MSOP game from the `ini` folder and the folders inside it. For Hook Of The Reaper, it deletes `MAME_LUA` too |

A file you changed is copied first, to `Backups\Hooker Files` in MESH's settings folder. It is in a
folder named after the program, then the date and time. If a link puts the file in more than one
folder, MESH copies it once, so its copy may be in the folder there for `GamesExportINI` or another
program. If MESH can't make the zip or the copy, it leaves the file as it was and tells you.

- MESH knows its own files by `MESH-ini-files.json` in the program's folder. If you delete that,
  MESH takes the files the program opens as yours, and leaves them. To have MESH's again, delete
  those files too, then press Hooker INI Game Files.
- A file that is read-only, or that another program has open, is left as it is and named. In
  `MAME_LUA`, a read-only file you changed is copied, then goes with the folder.
- An install or update leaves the INI file for an output profile of your own as it is.

If the program's folder is also your Hooker Content Folder, MESH reads its INI files from there.

- A rebuild writes every platform's files there, each in its platform's folder. It replaces one you
  changed, once it is copied.
- A rebuild deletes a game's other INI files there if they are blank, as MESH could read one first.
- An update adds no blank file there. If the program isn't the one you chose, the update deletes
  only blank ones.
- If you then choose MESH, the files that match the ones in `GamesExportINI` stay. One that MESH
  wrote straight in the `ini` folder is taken back.

### When another program is running

Two programs driving one device get in each other's way, so MESH looks for them.

| What MESH finds | What you see |
|---|---|
| A hooker program is running that this page doesn't name | A **Possible hardware conflict** notification after you change your choice, after a live control command turns Native Peripheral Control on, or after a pause of your peripherals ends. There is also an amber row in Diagnostics > Health Checks |
| A second hooker program is running beside the one you named | An amber row in Health Checks |
| A hooker program is running while [only your peripherals are paused](#engine-control), and MESH still lights one of your guns | A notification and an amber row in Health Checks, as that program can't use the gun |
| A hooker program is running while only your peripherals are paused, and MESH still lights an LED controller that program could light too | A blue row in Health Checks with what to do if your lights flicker |
| The program you named isn't running | A red row in Health Checks |
| LEDBlinky is running when it isn't its turn to light the LED controllers | An amber row in Health Checks. Where MESH alone lights your LED controllers, there is also a **Possible LED conflict** notification after a live control command turns Native LED Control on or a pause of your lights ends |
| Pixelcade's React to Sound lights your Pulse strips while MESH lights them too | An amber row in Health Checks, and a warning under [Who Lights Your Pulse Strips](#who-lights-your-pulse-strips) |
| Pixelcade's Smart Lights is on for a kind of light that MESH lights too | A blue row in Health Checks, and a line under Test in the Pixelcade section ([Smart Lights](#smart-lights)) |

While you [pause](#engine-control) MESH, it doesn't warn you of a hooker program,
LEDBlinky or the RPEG software using the devices you paused. While your lights are paused, it doesn't
tell you of Pixelcade's React to Sound or Smart Lights either. It still tells you about a device it
keeps using.

The **Possible hardware conflict** notification doesn't come while an external program is your
choice. While a program is named, the [live control
command](#271-live-control-commands-run-while-mesh-is-open) that turns Native
Peripheral Control on is refused, and its answer gives the reason.

## 21.2 Output Routing

A game's [outputs](#outputs) tell MESH what is happening, such as a gun firing or
a lamp turning on. Emulators and output programs send them over the network, as Windows messages, or
either way.

![Settings > Hardware Control > Output Routing.](manual/images/hardware-output-routing.png)

| Program | Network | Windows messages |
|---|:---:|:---:|
| MAME, Keisho, Supermodel, TeknoParrot, DemulShooter, U-Shoot | ✓ | ✓ |
| Flycast, Namco 2x Systems | ✓ | |
| PCSX2 (Nixxou), Dolphin (Nixxou), DuckStation (Nixxou) | | ✓ |

MESH listens for both on Windows, so most people can leave this section as it is. Linux and macOS
use the network only. Change these settings if a game's outputs arrive both ways, or if another
program needs them too.

**Output Interception** decides what MESH follows. Choose Network or Windows as your **Preferred
Method**, then what happens **When Both Methods Are Present**.

- **Priority** listens to both, and follows your preferred method while it is sending. This is the
  default, with Network preferred.
- **Exclusive** listens to your preferred method only. A program that sends the other way won't be
  heard, apart from the MSOP Plugin on its own port.
- **Concurrent** listens to both, and acts once on an output that arrives twice.

**Serve Windows Output** passes every output, the MSOP Plugin's included, to a program that reads
only Windows messages, such as MAMEhooker. Off by default.

**Serve Network Output** passes outputs that arrive as Windows messages to a program that reads only
the network. Off by default.

**MSOP Ingest Port** is where the MSOP Plugin sends its outputs to MESH when MAME doesn't pass them
on itself. Leave it at 8004 unless another program uses that port.

The **DOF Outputs** button opens [DOF Outputs](#216-dof-outputs).

**More detail**

- Only one program can send on network port 8000 at a time, so close one before you start another.
- What a program reading port 8000 gets from MAME depends on MAME's output mode. [Each MAME's
  settings](#each-mames-settings) sets out each mode.
- While the MSOP Plugin is connected to MESH, MESH serves port 8000 by itself, with Serve Network
  Output on or off. With the switch on, it also serves the port during any game it hears as Windows
  messages. It never serves the port while another program is sending on it.
- While Serve Windows Output is on, MESH doesn't listen for Windows messages, unless Windows is your
  Preferred Method or a MAME with the MSOP Plugin on is set to Windows output. A program that sends
  its outputs that way won't be heard. That includes TeknoParrot, and Nixxou's builds of PCSX2,
  Dolphin and DuckStation.
- A MAME on Windows output with the plugin off is heard. It is one you added to MESH, or one named
  `mame.exe`, `mame64.exe` or `mame32.exe`.
- A MAME with the plugin on is heard in the same way if your frontend starts it on Windows output.
  Your hooker programs then get none of the plugin's outputs while it is open.
- While that MAME is open, even at its own menu, MESH stops serving and your hooker programs hear
  MAME itself. MESH serves every other game again once you close it.
- MESH goes on serving, and doesn't hear that MAME, if Output Interception is Exclusive with Network
  preferred, or if you run only one of MAME and MESH as administrator.
- Serve Windows Output doesn't run if Windows is your Preferred Method, or if a MAME with the MSOP
  Plugin on is set to Windows output. MESH then sends no Windows messages for any game.
- MESH never passes on the outputs it takes from DOF, on port 8000 or as Windows messages.
- MSOP Ingest Port takes any port from 1024 to 65535 except 8000. MESH gives the new port to each of
  your MAMEs with the plugin on, for its next start.
- On Linux and macOS, everything but the port and the DOF Outputs button is greyed, with the reason
  under it.
- If a program closes or loses its connection without ending its game, MESH ends that game itself.
  Games started by anything else carry on.
- If DemulShooter or U-Shoot runs beside a Flycast game, the game ends when Flycast or that program
  closes. If MESH can't tell which program is sending the Windows messages, only Flycast closing
  ends it.
- These settings don't affect games MESH reads from memory in PCSX2, Dolphin or Flycast.

### TeknoParrot and the other output programs

MESH takes outputs from these programs as well as from MAME, and ships output profiles for many of
their games.

| Program | Games | How its outputs are turned on |
|---|---|---|
| [TeknoParrot](#teknoparrot) | PC-based arcade games | Enable Outputs, in each game |
| [U-Shoot and DemulShooter](#u-shoot-and-demulshooter) | Arcade lightgun games, on a PC or in another emulator | Outputs, in the program's own settings |
| [Keisho](#keisho-and-supermodel) | Sega Model 1, 2 and 3 | `outputs_network` or `outputs_windows` in `keisho.ini` |
| [Supermodel](#keisho-and-supermodel) | Sega Model 1, 2 and 3 | `Outputs` in `Supermodel.ini` |
| [Namco 2x Systems](#namco-2x-systems) | Namco System 21, 22 and 23 | They are always on |
| [Flycast](#flycast) | Sega Naomi, Naomi 2 and Atomiswave | Broadcast Digital Outputs |

[The Emulators tab](#19-the-emulators-tab) has a **Set Up** button for TeknoParrot, Keisho,
Supermodel and Flycast, and [Which emulator to
use](#34-which-emulator-to-use) helps you pick one for each platform.
[Outputs by Emulator](#4-outputs-by-emulator) lists what each game sends.

Each program's profiles are in a folder with its name. Supermodel's is spelled SuperModel, and the
Namco 2x Systems programs share Namco22.

#### TeknoParrot

Each supported game has an **Enable Outputs** setting in TeknoParrot, off by default. Choose your
TeknoParrot folder on [Emulators > TeknoParrot](#1913-teknoparrot), and **Set Up**
there turns it on in every game that has it. Please close TeknoParrot first. Set Up can't run while
MESH isn't listening for Windows messages. With **TeknoParrot Integration** on, Health Checks names
the games that still have it off, apart from any that Home already names.

The outputs come from OutputBlaster, TeknoParrot's open-source output plugin, and MESH needs it for
them. If a game sends nothing with Enable Outputs on, please check that `OutputBlaster.dll` is in the
game's folder, as [OutputBlaster's page](https://github.com/Boomslangnz/OutputBlaster) explains. Most
lightgun games need U-Shoot or DemulShooter instead ([what each game
needs](#1913-teknoparrot)).

TeknoParrot's own force feedback comes from FFBlaster. It is closed source, locked behind a paid
TeknoParrot subscription, and has no public documentation. For that reason, its compatibility with
MESH can't be confirmed, but it should work.

**Colour lamps.** Many of these cabinets have lamps that change colour.

| Lamp | What lights it |
|---|---|
| The main lamp and the buttons, and the lamp Maximum Tune sends for its speaker rings | MESH's Lamp Colour and Button Colour effects |
| The woofer, side and rear lamps, and any other colour lamp | An effect you make with a Channel Mix event ([Effect Stacks](#17-effect-stacks)) |

**More detail**

- A lamp of one colour, such as Super Bikes 2's woofer, works as the cabinet light. A woofer that
  changes colour is the speaker lamp in MESH, so pick the SpeakerMix events for it.
- In Mario Kart Arcade GP DX 1.18, the colour lamp, the side lamps and the billboard's blue and
  white are switched off.
- A white that a game makes from its own red, green and blue, or that can't be told apart from them,
  is switched off.
- OutputBlaster sends Windows messages unless its own settings say otherwise. MESH then can't hear
  it if Output Interception is Exclusive with Network preferred, or while Serve Windows Output stops
  MESH listening ([Output Routing](#212-output-routing)).
- TeknoParrot names each game by its title, which MESH looks up in `events/game_name_aliases.json`.
  To add titles, copy that file into `events` in your User folder and add them to the copy. MESH
  then reads your copy alone, so keep what is already in it. Its Platform field names the profile
  folder MESH reads for these titles. MESH ships an output profile for every game in its own copy.
- Let's Go Island and Let's Go Island 3D keep a gun's motor on while the player fires, so MESH
  repeats the recoil for as long as it is on. Let's Go Island's knocker is a rumble.
- An air jet aimed at a player is that player's AirFront or AirRear event. BattlePod has one jet,
  which is AirFront.
- Aliens Extermination says only whether each player is alive, so a player's life is 1 or 0. Its
  second ammo output and its flame output are switched off, as what they carry isn't known.

#### U-Shoot and DemulShooter

U-Shoot is DemulShooter's successor. Please use U-Shoot wherever it supports your game, and
DemulShooter for the rest. U-Shoot starts the game itself. DemulShooter runs beside a game that
another program runs, such as Demul, the Model 2 Emulator or TeknoParrot.

MESH and the program can start in either order. MESH passes over a program that has no game or has
its outputs off. Please close DemulShooter with the game, as frontends do, because one left running
still names that game to MESH.

**More detail**

- Each program has profiles of its own, as their output names differ. [Versions
  checked](#44-versions-checked) says which version of each they follow. If one
  program has no profile for a game, MESH uses the other's.
- U-Shoot's games have [game colours](#game-colours) of their own, under the
  U-Shoot platform. A game with none starts from the Windows platform's colours. A platform named
  U-Shoot in your frontend is that one too.
- U-Shoot doesn't send the magazine (Clip) outputs that DemulShooter does.
- The colour lamps MESH uses from U-Shoot are the billboard in The House Of The Dead 4 Special, and
  the ceiling lamps and the zombie lamp in House of the Dead Scarlet Dawn. The single lamps MESH
  uses are the cabinet light or the holder light, and the bass shaker is a rumble. Coin blockers and
  water pumps stay off, and so does Dark Escape 4D's fan.
- Let's Go Island 3D and The House Of The Dead 4 Special work the air jets in front of and behind
  each player. Bug Busters, Dark Escape 4D and Sailor Zombie work the front one. Sega Dream Riders'
  blower is Global_AirFront, which works every player's front jet.

#### Keisho and Supermodel

Both run Sega Model 1, 2 and 3 games, and Keisho gives MESH more to work with.

| Game | From Keisho | From Supermodel |
|---|---|---|
| Virtua Cop, Virtua Cop 2, The House of the Dead, Behind Enemy Lines | Start lamp, recoil, ammo, life and damage | Start lamp |
| Gunblade NY | Start lamp, recoil, rumble, life and damage | Start lamp |
| Rail Chase 2 (rchase2) | Start lamp, life and damage | Start lamp |
| The Lost World (lostwsga) | Start lamp, recoil and rumble | Start lamp |
| L.A. Machineguns | Start lamp, recoil and rumble | Start lamp and recoil |
| The Ocean Hunter (oceanhun) | Start lamp and recoil | The same |
| The Ocean Hunter (oceanhuna) | Start lamp, recoil and rumble, with player 1's life and damage | Start lamp and recoil |
| Daytona USA, Daytona USA 2, Scud Race, Sega Rally 2, Le Mans 24, Virtua Racing, Virtua Formula | Start lamp, four view lamps and leader lamp | The same |
| Wing War | Start lamp and four view lamps | The same |
| Desert Tank | Start lamp, three view lamps, recoil and rumble | Start lamp and three view lamps |
| Sega Touring Car Championship | Start lamp, two view lamps and rev lamp | Start lamp and two view lamps |
| Virtua Fighter | Both players' start lamps | Player 1's start lamp |
| Star Wars Arcade | Start lamp and view lamp | Start lamp |
| NetMerc | Rumble, from the trigger's motor | Nothing |
| Any other Model 1 game | Start lamp | Start lamp |
| Any other Model 2 game | Start lamp, and any view and leader lamps it has | The same |
| Any other Model 3 game | Start lamp | No profile |

**More detail**

- In Keisho's lostwsga, L.A. Machineguns and oceanhuna, the recoil fires with each pull of the
  trigger and the rumble runs while it is held. The recoil in oceanhun comes from the cabinet's own
  lamp outputs.
- In Keisho, some sets of a game light its start lamps alone. They are Virtua Cop's vcopa, The House
  of the Dead's hotdo and hotdp, Rail Chase 2's rchase2a, The Lost World's lostwsgp and Wing War's
  wingwar360. Supermodel lights only wingwar360's start lamp too.
- Keisho also sends the credits of some Model 2 games, and the magazine (Clip) in Virtua Cop, Virtua
  Cop 2, The House of the Dead and Behind Enemy Lines.
- Desert Tank's three view lamps are in the opposite order in Supermodel, so its first is Keisho's
  third.
- Both programs use MAME's own names for the games, so MESH goes by the program that is sending to
  pick the profile.

#### Namco 2x Systems

MESH has profiles for five of these games, which send on the network only.

| Game | Outputs |
|---|---|
| Time Crisis, Time Crisis II, Crisis Zone | Recoil |
| Tokyo Wars | Recoil and start lamp |
| Armadillo Racing | Start lamp |

Crisis Zone's machine gun holds its recoil on through a burst, so MESH repeats it until the burst
ends. These programs use MAME's own names for the games too.

#### Flycast

Flycast sends MESH the start lamps of its lightgun games once **Broadcast Digital Outputs** is on
([Flycast](#198-flycast)). On Windows and Linux, MESH reads the recoil, ammo, life
and damage of the ones it knows from Flycast's memory ([Lightgun Outputs on
Flycast](#lightgun-outputs-on-flycast)).

Please close any MAME on network output before you start Flycast, as they share port 8000. Windows
Firewall asks about Flycast or RetroArch the first time, as each listens on your whole network.

A game **starts** in MESH as your frontend launches it. Otherwise it starts once Flycast sends an
output or, on Windows and Linux, once MESH reads the game from Flycast's memory. It **ends** when
one of these happens.

- Flycast closes, or starts another game.
- Your frontend says you have quit the game, and Flycast has closed. If Flycast has named the game
  and is still open, the game ends when Flycast closes or when your frontend launches another.
- Another program takes port 8000.
- RetroArch says it has nothing loaded, or is running another game. This needs its Network Commands
  on.

**More detail**

- Flycast sends the start lamps of Confidential Mission, Death Crimson OX, Lupin the Third, The Maze
  of the Kings, The House of the Dead 2 and Ninja Assault. It sends Ninja Assault's recoil too. MESH
  reads these same six games from Flycast's memory, so their output profiles, in the Flycast folder,
  have the start lamps, recoil, ammo, life and damage.
- If U-Shoot or DemulShooter is sending the same game's outputs, MESH uses that program's profile in
  place of Flycast's.
- If a script in your frontend waits for Flycast's window, let it wait at least as long as Flycast
  takes to load a game. A quit that arrives before Flycast has named the game ends it in MESH.
- Flycast names each game by its cartridge's title. MESH looks that up in
  `events/flycast_game_ids.json`, then in MAME's own titles for these games. If neither has it, MESH
  uses your frontend's name for the game, or the title itself if no frontend launched it. A title
  your frontend launches is looked up in the same way if its platform is Naomi, Naomi 2, Atomiswave
  or System SP. You can put a copy of that file in your User folder, as you can for
  [TeknoParrot](#teknoparrot)'s titles.

### Which profile a game loads

The same game can run in several programs, and each names its outputs in its own way. MESH works out
which program is sending the game and loads the profile made for that program. Your peripherals and
your lights follow the same profile, unless [INI files](#running-your-own-ini-files) or another
program run your peripherals.

You don't need to set anything here. The Profile row in Home's [Game
Monitor](#74-status-boxes) names the profile loaded, and the note under it says why.
Where that note says **Guess.**, you can usually settle it by pinning the game to the right profile.

**How MESH chooses**

As a game starts, MESH takes the first line of this table that fits.

| What MESH knows | The profiles it takes | The note's words |
|---|---|---|
| It reads the game from PCSX2's, Dolphin's or Flycast's memory | That emulator's | Read from PCSX2's memory, or the emulator's name in its place |
| DOF's log names the table | The DOF folder's | Named by DOF's log |
| A program it recognises is sending the outputs | That program's | DemulShooter sends the outputs, or the program's name in its place |
| MAME is sending them, and the MSOP Plugin runs the game | The MSOP Plugin's, then MAME's | MSOP Plugin connected |
| MAME is sending them on its own | MAME's, then the MSOP Plugin's | MAME sends the outputs |
| The name is a game's title from TeknoParrot | TeknoParrot's | Named in the game name aliases file |
| You pinned the game | The pinned folder's | Pinned by the user |
| It can't read the sender, and a program with a profile for the game is running | That program's | DemulShooter is running, or the program's name in its place |
| The outputs are Windows messages, one of your MAMEs is set to send those, and MAME has a profile for the game | MAME's | A MAME instance is set to send Windows messages |
| The outputs are Windows messages, and nothing more | TeknoParrot's, DemulShooter's or U-Shoot's | Outputs arrive as Windows messages |
| Your frontend launched the game | Those of the emulator it names, or of the platform it launched the game under | Named by the frontend |
| Only one folder with the game belongs to an emulator you have set up, and you have no profile of your own at the top of the outputs folder | That emulator's | The only one set up |
| None of these, and you have a profile of your own at the top of the outputs folder | Your own | Your own profile at the top of the outputs folder |
| None of these | MAME's, then the other folders by name, with the MSOP Plugin's last | Default order |

**When MESH is sure of the sender**

The first six lines prove who is sending the game. MESH then loads a profile from that sender's
folder, or one of your own at the top of the outputs folder. DemulShooter and U-Shoot also read each
other's, as do MAME and the MSOP Plugin. Where only other folders hold the game, it has no profile,
and the Game Monitor names those folders.

**When MESH has to guess**

The note says **Guess.** if more than one folder fits with nothing to tell them apart, or if none of
the folders MESH preferred has the game. A profile of your own at the top of the outputs folder is
never a guess.

To settle a guess, press **Pin a Profile** in the Game Monitor box. It opens the profile on Games >
Output Profiles, where [Pin This Folder](#pin-this-folder) makes the game load that
folder's profile from its next start. The button shows only beside a guess, where more than one
folder holds the game. The MSOP Plugin's profile can't be pinned.

A pin decides only while nothing proves the sender. A pin to a folder without a profile for the game
is not used.

**More detail on how a program is recognised**

- MESH reads which program owns the Windows output window, or which has port 8000 on Windows and
  Linux, as the game's first outputs arrive. A program it doesn't know is never taken for one it
  does.
- DemulShooter, U-Shoot, Keisho, Supermodel and the Namco 2x Systems programs are known by name.
  Flycast is known by the way it writes its outputs, whatever else is running.
- A program is also known by its folder. One that runs from the folder set on the Dolphin,
  DuckStation, Flycast, Keisho, Namco 2x Systems or Supermodel page of the Emulators tab is that
  emulator, while the page's switch is on. A renamed copy of Supermodel is still Supermodel, and the
  program Dolphin (Nixxou) starts to send its outputs is Dolphin's.
- A program in the folder of one of your MAMEs, or with the same file name as one, is MAME. A MAME
  you haven't added on [Emulators > MAME](#194-mame) is a program MESH doesn't know.
- A folder set for two emulators names neither. Nor does a folder of your operating system's own
  programs, or one on its search path.
- Where MESH can't read who has port 8000, as on a Mac, and nothing else proves the sender, the note
  ends **The sender could not be read.** MESH then knows a MAME only by the MSOP Plugin.
- If two programs with the game are running, MESH takes the one your frontend launched it with. If
  it named neither, the note says Guess.
- Running alone never points to Flycast. For a game heard as Windows messages, it never points to a
  Namco 2x Systems program either.
- If U-Shoot or DemulShooter starts the game Flycast is running, MESH moves to that program's
  profile.

**More detail on MAME and the MSOP Plugin**

- MESH takes the MSOP Plugin's profile once the plugin sends an output of its own for the game,
  other than its version. A game the plugin only passes MAME's outputs on for stays on MAME's
  profile.
- From MSOP 9.4.1, the plugin sends those as each game it has a profile for starts. An older plugin
  waits for its start-up delay, so the game starts on MAME's profile and changes over then.
- When a game changes over, the new profile's start sequence runs, without the connection confirm
  the game's start already gave. The output that proved the plugin acts under the new profile too.
- Where the plugin sends to MESH directly, MESH waits a fifth of a second for it as a game starts,
  so a game the plugin runs opens on its MSOP profile.
- If the connection to MAME drops and the same game is back the same way within a minute, MESH takes
  the MSOP profile again at once.

**More detail on games your frontend launches**

- The emulator your frontend names counts where it is DemulShooter, U-Shoot, Keisho, Supermodel, a
  Namco 2x Systems program, Flycast or TeknoParrot. Otherwise the platform decides.
- A game launched from a Naomi, Naomi 2, Atomiswave or System SP platform takes a profile from a
  folder for MAME's games first, and Flycast's is one of these.
- A game from one of those platforms gets its profile's start settings at the launch if one such
  folder alone holds it, or if your frontend names one emulator MESH knows. They wait for the
  program itself if you have pinned the game, or if only another program's folder holds it.
- A game launched by its MAME name gets them at the launch. A TeknoParrot game does if its Enable
  Outputs is on, and a PCSX2 or Dolphin game does if MESH reads that game's memory. Otherwise they
  wait for the game's outputs.
- If the program moves the game to another profile once it runs, that profile's start settings are
  sent then, once.

**More detail on the note and the log**

- The note also names any other folder that holds the game.
- Where the first folder MESH looked in has no profile for the game, the note opens by saying so, as
  in **No profile in MAME.**
- In a game with no profile, MESH hands your peripherals over. If it took them before the MSOP
  Plugin proved the sender, it keeps them until the game ends.
- An Output Monitor log export has a line for each choice under How Each Output Profile Was Picked,
  with everything it was made from. A pin that was not used is named there.

## 21.3 INI Files

**Advanced only.** Hooker programs read an INI file for each game, and MESH can write those from
your output profiles. You need this section only if you run INI files.

**Manual Compilation** rebuilds the files when you press a button.

- **Hooker INI Game Files** rebuilds the file of every game with an output profile that uses
  devices, and copies them to the folder of the program named under
  [Hardware Controller](#using-an-external-program).
- **Game Event Fallback Aliases** rebuilds the aliases used for outputs a profile doesn't set.

A file you changed is copied to `Backups\Hooker Files` before it is written over. One of your own
that the program opens is left as it is ([Using an external program](#using-an-external-program)).

**Auto-Compile Hooker INI Files** rebuilds and copies a game's file each time the game starts. Off
by default. The program opens the file at the same moment, so an edit to a profile may reach it a
game later.

**More detail**

- Auto-Compile skips a game with no output profile, a profile that uses no devices, and a pinball
  table. [Game Colours](#185-game-colours) says which games MESH treats as tables.
- **Hooker INI Game Files** waits up to 10 seconds for your MAME folders, as the files depend on
  which MSOP Plugin you have. If MESH can't tell, it names the one the files are for.
- MESH's own copies, in GamesExportINI, keep the LED-Wiz and Ultimarc commands, which MESH can leave
  out of the copies in the program's folder ([Using an external
  program](#using-an-external-program)). Where a link makes the two folders one, there is one copy
  of each file, and MESH can leave those commands out of it.

## 21.4 LEDBlinky

[LEDBlinky](#ledblinky-2) is another program that lights LED controllers. It and
MESH can share yours, with one lighting them during a game and the other between games.

![Settings > Hardware Control > LEDBlinky, sharing the LED controllers with MESH.](manual/images/hardware-ledblinky.png)

**Lights the LED Controllers** is the same choice as in [Hardware
Controller](#211-hardware-controller), so a change in either place changes both.

| Choice | During a game | Between games |
|---|---|---|
| **MESH** (the default) | MESH | MESH |
| **MESH during play, LEDBlinky between games** | MESH | LEDBlinky |
| **LEDBlinky during play, MESH between games** | LEDBlinky | MESH |
| **LEDBlinky** | LEDBlinky | LEDBlinky |

The rest of the section works once LEDBlinky has a part, and is greyed with the reason until then.
LEDBlinky runs on Windows only, so its choices are greyed on Linux and macOS.

**The folder box** is where LEDBlinky is installed. **Search** looks for it, **Browse** picks it,
and **Open Folder** opens it.

**Pass Frontend Events to LEDBlinky** passes on what your frontend tells MESH, so LEDBlinky's
speech, animations and lights as you browse carry on. On by default. Leave it on if your frontend
calls MESH where it used to call LEDBlinky.

**Auto-Launch** starts LEDBlinky with MESH, after its **Delay (s)**. Off by default. The delay is
from 0 to 600 seconds, and 0 by default.

**Auto-Close** closes LEDBlinky with MESH, if MESH started it. Off by default. Both are greyed until
the folder holds a LEDBlinky that can start.

**Revert to Defaults** in this section leaves Lights the LED Controllers as it is.

### MESH during play, LEDBlinky between games

- **Between games,** LEDBlinky lights everything. MESH's start-up, idle, attract and shutdown looks
  and its frontend previews don't show, and their rows on Lighting > Settings are greyed.
- **As you pick this,** MESH stops its own lights but doesn't start LEDBlinky, so please start it
  yourself the first time. After that, Auto-Launch, a frontend event or the end of a game starts it.
- **As a game starts,** MESH closes LEDBlinky, then lights the LED controllers.
- **As the game ends,** MESH plays its Game Exit Animation if that is on, then opens LEDBlinky, with
  the lights kept on in between.
- **If you close MESH during a game,** it opens LEDBlinky again without a shutdown animation.

### LEDBlinky during play, MESH between games

- **Between games,** MESH lights everything. It closes a LEDBlinky it finds running as its lighting
  starts.
- **As a game starts,** MESH starts LEDBlinky and passes it the game's name. It passes the emulator
  too, if your frontend has named one.
- **As the game ends,** MESH tells LEDBlinky the game has stopped, closes it and lights the LED
  controllers again.
- **If you close MESH during a game,** LEDBlinky keeps running, unless Auto-Close is on.
- In-Game Default, Per-Game Overrides and the Game Launch, Game Exit and Game Paused animations are
  greyed on Lighting > Settings, as LEDBlinky lights the game.
- Auto-Launch and Pass Frontend Events to LEDBlinky are greyed, as MESH starts LEDBlinky with each
  game. LEDBlinky then needs MESH to be open.
- If MESH reads the game's controls aloud after its launch, it keeps the LED controllers until the
  reading ends, or for 20 seconds after the game starts, then starts LEDBlinky.
- If MESH can't find or start LEDBlinky, MESH lights that game itself, using the greyed settings
  above as you left them. Health Checks and the [Frontend
  Monitor](#226-frontend-monitor) say why.

### Using MESH's lighting tools

A tool that lights the LED controllers borrows them from LEDBlinky, and gives them back a few
seconds after you finish. If you use several in a row, LEDBlinky opens again once, after the last.

| Tool | When LEDBlinky has the LED controllers |
|---|---|
| Edit Lights, Map Lights to Controls, Test Mapped Lights, Test On, Check Panel, Set Up LED Controller Lights, an Effect Stacks preview | The tool closes LEDBlinky while it runs. LEDBlinky then opens again, with the game it was lighting if there was one. |
| The animation Test buttons, Show on My Cabinet, the colour previews in Game Colours and Edit Lights | Between games, under **MESH during play, LEDBlinky between games**, they close LEDBlinky in the same way. While LEDBlinky lights a game, or has the LED controllers the whole time, they leave it running and don't show on your lights. |

**More detail on who has the LED controllers**

- **Changing your choice.** Between games it takes effect at once. During a game, a change from MESH
  to sharing, or from one way of sharing to the other, waits for the game to end. If your new choice
  has MESH light the LED controllers between games, a LEDBlinky that MESH closed for the game stays
  closed. If LEDBlinky had them the whole time, a change to sharing gives MESH the running game at
  once.
- **Choosing one program for the whole time.** Choosing LEDBlinky stops MESH's lighting at once, and
  a LEDBlinky that MESH closed for a game opens again as the game ends. Choosing MESH closes
  LEDBlinky at once, even during a game and whoever started it. Choosing the external program or
  Nothing leaves it running, and one that MESH closed for a game opens again as the game ends.
  Please close it yourself.
- **Which copy opens again.** MESH opens the copy it closed, from the folder that copy ran in. It
  uses the folder box if it couldn't tell, or if it closed none. If there is no LEDBlinky it can
  start, or one is already running, the LED controllers go dark. During a game under **LEDBlinky
  during play, MESH between games**, MESH lights them instead if it can't start LEDBlinky.
- **A folder MESH won't use.** MESH refuses its own folder, or a LEDBlinky.exe that is really MESH
  under another name. It says why, Search never picks one, and Health Checks names it. A
  LEDBlinky.exe without LEDBlinky's own files beside it still works, with a line asking you to check
  the folder.
- **A settings folder from Windows.** On Linux and macOS, MESH lights the LED controllers in
  LEDBlinky's place. Your LEDBlinky choice is kept and works again back on Windows, unless you
  change it meanwhile.

**More detail on starting and closing LEDBlinky**

- **Which frontend events are passed.** Under **MESH during play, LEDBlinky between games**, MESH
  passes the events between games, and never a game's start or end. None are passed while MESH or
  one of its tools has the LED controllers. With the folder box blank, they reach LEDBlinky only
  while it is running.
- **Auto-Launch during a game.** Under **MESH during play, LEDBlinky between games**, a start that
  falls during a game waits for it to end. LEDBlinky then opens, even if you have turned Auto-Launch
  off. If you close MESH or choose LEDBlinky for the whole time during the game, it opens only if
  Auto-Launch is still on. Any other choice drops the start. MESH never starts a second copy.
- **During its delay,** MESH doesn't start LEDBlinky if you turn Auto-Launch off, change the folder,
  or make a choice that leaves LEDBlinky out or starts it with each game.
- **Auto-Close.** A LEDBlinky that MESH opened again after a game counts as one MESH started only if
  the copy it replaced was. When MESH closes with Auto-Close on, it doesn't open LEDBlinky only to
  close it again.
- **In the Setup Wizard,** Auto-Launch is **Start LEDBlinky with MESH** on the Lighting step. It
  turns on when you pick a choice that gives LEDBlinky the LED controllers between games.
- **Health Checks** says when a game or a frontend event needs LEDBlinky.exe and it isn't there, and
  when LEDBlinky didn't start for a game or an event. It also says when LEDBlinky is running while
  MESH is lighting the LED controllers. It counts the frontend events that were passed and says when
  any reached nothing. If MESH couldn't start passing them on, it asks you to restart MESH.
- **Companion Software** won't take LEDBlinky.exe or another program in its folder, as this section
  starts it ([Companion Software](#205-companion-software)).

While MESH lights the LED controllers, a [frontend](#frontends) that calls MESH
can also show each game's control colours as you browse ([Frontend
events](#273-frontend-events-ledblinky-style)). That needs Game Colours on and a
Frontend Preview Time other than No browse previews, and doesn't happen under **MESH during play,
LEDBlinky between games**.

## 21.5 DOFLinx

DOFLinx lights MAME games from files of its own. This section shares your MAME games between DOFLinx
and MESH, so that they don't light the same lights at once. It is for Windows only, and is marked
Experimental.

![Settings > Hardware Control > DOFLinx with its button links.](manual/images/hardware-doflinx.png)

**DOFLinx Folder** is the folder that holds `DOFLinx.exe`. **Search** finds a running copy, then
looks in `C:\DOFLinx` and the usual folders on each drive.

**DOFLinx Lights Its Own Games** gives DOFLinx each MAME game it has a file for, and MESH every
other game. Off by default.

**Allow DOFLinx to Drive All LED Controllers** decides how much of the cabinet DOFLinx lights in its
games. Off by default.

| In DOFLinx's games | Off | On |
|---|---|---|
| The Pixelcade marquee and Pulse strips | DOFLinx | DOFLinx |
| LED-Wiz, Pinscape, PacDrive, PacLED64, Ultimate I/O and Philips Hue | MESH | DOFLinx |
| Every other LED controller, such as a GP2040-CE, Brook x RPEG or WLED, and the guns' own LEDs | MESH | MESH |

DOFLinx reaches the marquee and Pulse strips only if `PATH_PIXELCADE` is set in `DOFLinx.INI`.
Without it, nothing lights them in DOFLinx's games.

**Games Without a DOFLinx File** is **MESH Lights Them**, the default, or **DOFLinx Lights Them**,
which gives DOFLinx every MAME game.

These three choices are greyed, with the reason, on Linux and macOS and while
[LEDBlinky](#214-ledblinky) has a part in lighting your LED controllers. The last two are also greyed
until DOFLinx Lights Its Own Games is on. The Setup Wizard has the folder and the same choices on
its Lighting step, under **I use DOFLinx**. DOFLinx Lights Its Own Games starts on there if you
haven't set DOFLinx up yet.

**The lines under the first switch** say how things stand now. With the switch on, the first says
whether DOFLinx is running and held back from MAME, and how many MAME games have a DOFLinx file, or
names the game DOFLinx is lighting. It also says if `FORCE_ACTIVE=1` keeps DOFLinx awake, MESH can't
find `DOFLinx.INI` or DOFLinx refuses MESH, and names each MAME that isn't on Network.

The second says who lights the Pulse strips, the buttons and the marquee in DOFLinx's games, and
whether MESH reads the controls aloud.

DOFLinx needs two things from the rest of your setup.

- **MAME's output mode on Network.** It is on Emulators > MAME, in Advanced mode. DOFLinx's MAME
  plugin lights nothing on the other modes, even where MESH serves port 8000 for MAME.
- **The same rights as MESH.** Run both as administrator, or both without. DOFLinx doesn't need
  administrator rights, and if it alone has them it refuses MESH's commands.

### How a game is shared

1. Between games, MESH holds DOFLinx back from MAME. DOFLinx still wakes for your pinball tables.
2. As one of DOFLinx's games starts, MESH stops lighting the devices that are DOFLinx's in the table
   above, and DOFLinx wakes for the game. Their lights stay as MESH left them until DOFLinx changes
   them. MESH lights the rest with the game's colours, launch animation and press reactions. It
   reads the controls aloud too, if you have that on.
3. As the game ends, MESH turns DOFLinx's outputs off and takes those devices back.

**More detail**

- A game counts as DOFLinx's if its file has something in it, or hands over to another game's file
  with `USES=`.
- `FORCE_ACTIVE=1` in `DOFLinx.INI` keeps DOFLinx awake between games, so MESH can't hold it back.
  Health Checks warns you if both could then drive the same lights or marquee.
- MESH lights every MAME game while DOFLinx isn't running or refuses MESH's commands, while MESH
  can't find `DOFLinx.INI`, or if `PROCESSES` in that file doesn't list MAME.
- If the controls are read aloud after the game starts, and DOFLinx would take lights that go with
  them, MESH lights everything until the reading ends. DOFLinx gets the game then, or 20 seconds
  after the game started.
- Some of MESH's lighting tools don't open while DOFLinx lights a game, and ask you to close the
  game first. They are Edit Lights, Map Lights to Controls, Set Up LED Controller Lights, Check
  Panel, Test On, Test Mapped Lights and an Effect Stacks preview. If a game starts while one is
  open, DOFLinx gets the game when you close the tool.
- A change to Allow DOFLinx to Drive All LED Controllers is used from DOFLinx's next game. An LED
  controller [kept from DOF](#led-controllers-kept-from-dof) stays MESH's either way. If DOFLinx
  starts with `DISABLEDOF=YES`, only the marquee and the Pulse strips can be DOFLinx's.
- MESH releases DOFLinx when you close MESH, turn the switch off or give LEDBlinky a part, so that
  DOFLinx works as it did when you installed it. If you turn the switch off while MESH is lighting a
  game, it releases DOFLinx after the game. The shutdown log says whether it did as MESH closed.
  After a crash, MESH releases it the next time it starts, unless the switch is still on. Restarting
  DOFLinx while MESH is closed frees it too.
- MESH looks for `DOFLinx.INI` in the folder that `PATH_INI=` names, on a running DOFLinx or else on
  a shortcut to it in the Startup folder or DOFLinx's own. After that it looks in DOFLinx's folder
  and its config folder. DOFLinx's MAME files are in the folder that `PATH_MAME` names in
  `DOFLinx.INI`, or in DOFLinx's own. MESH only reads the MAME files. It changes `DOFLinx.INI` only
  when you use [Button Links](#button-links).
- The [Frontend Monitor](#226-frontend-monitor)'s DOFLinx lines show what MESH
  read, each command it sent with DOFLinx's answer, and who lights each MAME game.

### LED Controllers Kept From DOF

DOFLinx drives most LED controllers through DOF, and DOF opens each one it finds. That can include
the ones MESH lights. This row shows when it does, once MESH has seen DOFLinx running, and stays
while MESH is keeping any from DOF. Unless MESH is keeping any, it is hidden while both of DOFLinx's
switches are on or LEDBlinky has a part.

**Set Up** keeps DOF off the LED controllers MESH lights. MESH names each change before it makes
any, keeps a copy of each file first, and restarts DOFLinx between games if it is running.

| What MESH finds | What Set Up changes |
|---|---|
| DOF opened only LED controllers MESH lights, its cabinet file lists none, and DOFLinx starts from one shortcut in the Windows Startup folder | It adds `DISABLEDOF=YES` to that shortcut |
| DOF opened others too, or there is no such shortcut | It lists MESH's LED controllers in DOF's cabinet file, as ones for DOF to leave alone. DOF still finds the others |

**Remove** puts each file back from its copy, and restarts DOFLinx if it is running. If you pressed
Set Up in [DOF Outputs](#216-dof-outputs) after this one, press Remove there first ([Before you stop
using MESH](#before-you-stop-using-mesh)).

**More detail**

- MESH reads what DOF opened from its log, `DirectOutput.log`. If the log is missing or older than
  DOF's files, MESH asks you to start DOFLinx and press Set Up again. DOF's logging must be on in
  its global config, and not name its log by the game.
- If DOF's global config names no cabinet file, MESH makes one beside it and names it there. It
  changes nothing if a file of that name is already there, if the config names a file that is
  missing, or if `DOFLinx.INI` names no global config.
- Sometimes MESH can't tell one of its LED controllers from another DOF opened, or the cabinet file
  already lists one by hand. MESH then changes nothing, and says what you can change instead.
- During a game, both buttons change nothing and ask you to press them again once it ends.
- If MESH can't restart DOFLinx, it asks you to.
- Remove leaves a file alone if it has changed since, and keeps its copy. It deletes a cabinet file
  MESH made itself.
- Visual Pinball and PinballX each run a DOF of their own. `DISABLEDOF=YES` reaches only DOFLinx's,
  and a cabinet file reaches only the programs that read it. Health Checks names either one if its
  DOF can open an LED controller MESH lights, and you [change its cabinet file by
  hand](#keep-dof-off-your-led-controllers-by-hand).
- Neither button changes DOFLinx Lights Its Own Games.

### Button Links

With both of DOFLinx's switches on, DOFLinx lights the buttons on its LED controllers in its games,
but only a button linked in `DOFLinx.INI`. This row shows when the file links none, with a line for
each lit button to add, and stays while MESH's lines are in the file. MESH works the lines out from
your LED controllers and the keys your buttons send.

**+ Add** puts the lines at the end of `DOFLinx.INI`. MESH asks first, keeps a copy of the file and
restarts DOFLinx between games if it is running. You can also copy the lines in by hand. Each game's
own DOFLinx file still sets the colours.

**Remove** puts `DOFLinx.INI` back from its copy, if it hasn't changed since, and restarts DOFLinx
if it is running.

Each line starts with `LINK_BUT_` and the button's code. Then come DOFLinx's number for the LED
controller with the port of the light's red or only LED, the colour, and the Windows code of the
button's key. The coin line can hold several, one for each coin button. The colour is White, or MONO
for a light with one LED.

| Control | Code |
|---|---|
| Player 1's buttons | B1 to B8 |
| Player 2's buttons | B9 to B16 |
| Each player's Start | P1 to P4 |
| Every player's coin | CN |
| Escape, Pause and Menu | EX, PS and MN |

**More detail**

- MESH reads DOFLinx's number for each LED controller from `DOFLinx.log`, so DOFLinx needs to have
  run once.
- DOFLinx lights the red port and the two after it. MESH lists a light wired in another order as
  left out. It also lists a button with no key MESH knows, or on an LED controller the log doesn't
  name.
- Players 3 and 4's buttons, a button above 8 and controls not in the table have no codes. They get
  no line, and MESH doesn't list them.
- MESH's lines are no use once DOFLinx no longer lights the buttons. That is when you turn either
  switch off, or give LEDBlinky a part in the lighting. MESH asks whether to remove them if no game
  is running, and the row says so until you do. If you keep them, DOFLinx uses them in every game it
  lights.

### What Health Checks warns of

| Warning | How to put it right |
|---|---|
| MESH can't find `DOFLinx.INI` | Keep it in DOFLinx's folder or its config folder, or start DOFLinx from a shortcut that names its folder with `PATH_INI`. The row names each folder MESH looked in |
| A MAME isn't set to Network output | Set it on Emulators > MAME, in Advanced mode |
| DOFLinx refuses MESH's commands | Run both as administrator, or both without |
| DOFLinx stays awake in every game | Set `FORCE_ACTIVE` to 0 in `DOFLinx.INI`, then restart DOFLinx |
| DOFLinx can light the same LED controllers as MESH in MAME games | Press Set Up on LED Controllers Kept From DOF, or turn on both of DOFLinx's switches |
| DOFLinx can light the same LED controllers as MESH in the games MESH hands it | Press Set Up on LED Controllers Kept From DOF, or turn on Allow DOFLinx to Drive All LED Controllers |
| Visual Pinball or PinballX can light the same LED controllers as MESH | Change its cabinet file ([Keep DOF off your LED controllers by hand](#keep-dof-off-your-led-controllers-by-hand)) |
| DOFLinx lights no button in its games | Press + Add on Button Links, or turn off Allow DOFLinx to Drive All LED Controllers |
| Both can light the Pulse strips | Turn on DOFLinx Lights Its Own Games. You can also set **Who Lights Your Pulse Strips** in [Pixelcade](#217-pixelcade) to Pixelcade in Games, MESH Between Games, or turn off the strips' LED controller |
| Both send the Pixelcade marquee | Turn on DOFLinx Lights Its Own Games, or set **Shows the Marquee** to DOFLinx |
| DOFLinx's attract mode shows marquees while MESH shows the marquee | Set `ATTRACT_MARQUEE_TIME` to 0 in `DOFLinx.INI` and restart DOFLinx, or set Shows the Marquee to DOFLinx |

**More detail**

- The warnings on Network output and on refused commands show only while DOFLinx Lights Its Own
  Games is on. Only the one for Visual Pinball and PinballX shows while LEDBlinky has a part.
- DOFLinx reads `DOFLinx.INI` only as it starts, so restart it once you have saved a change. Health
  Checks then goes by the change the next time you open the page or press Refresh.
- MESH warns of shared LED controllers once it has seen how DOFLinx was started. It names the ones
  DOF's log says it opened, and any the cabinet file lists. If that log is missing or older than
  DOF's files, it names every one DOF could open.
- Once DOF's cabinet file has it leave a Pinscape alone, MESH may not know if that one is its own.
  Health Checks then says so in a blue row, and [Keep DOF off your LED controllers by
  hand](#keep-dof-off-your-led-controllers-by-hand) says what to check.
- `DISABLEDOF=YES` stops that warning, and so does `PINSCAPE=NO` for a Pinscape that isn't in
  LED-Wiz mode or in the cabinet file. DOF finds a Philips Hue bridge only if its cabinet file lists
  it.
- The warning for Visual Pinball and PinballX shows on Windows, and doesn't need DOFLinx. MESH looks
  at the DOF that B2S Server runs for Visual Pinball's tables, and at PinballX's if its DOF plug-in
  is on. It doesn't look at the DOF plug-in inside Visual Pinball 10.9, or at DOF in any other
  frontend. For Visual Pinball, it goes by whether B2S Server's plug-ins were on when a table last
  ran.
- Health Checks only reads those two programs' DOF files. If it can't read one, a row says which and
  why.
- Your frontend can also have DOFLinx show the marquee as you browse, by PinUP Popper's useDOFLinx
  or LaunchBox's DOFConnect plug-in. Health Checks names both. Please turn that off, or set Shows
  the Marquee to DOFLinx.

### Before you stop using MESH

Press **Remove** on LED Controllers Kept From DOF and on Button Links, and on MESH's Node in DOF's
Cabinet File under [DOF Outputs](#216-dof-outputs). DOF's files, DOFLinx's Startup shortcut and
`DOFLinx.INI` are then as they were before MESH, unless something else has changed them since.

LED Controllers Kept From DOF and DOF Outputs can both change the same cabinet file. Please press
Remove first on the one you set up last, as each puts the file back only if it is as its own Set Up
left it.

If MESH is already gone, the copies are in its settings folder, each in a folder named for the time
it was made.

| Copies of | Folder |
|---|---|
| Files changed by LED Controllers Kept From DOF | `Backups\DOFLinx` |
| `DOFLinx.INI`, changed by Button Links | `Backups\DOFLinx\Button Links` |
| DOF's cabinet file, changed by DOF Outputs | `Backups\DOFLinx\DOF Outputs` |

**Revert to Defaults** changes none of these files, as only Remove restores them. It puts the three
choices back to their defaults. If that stops DOFLinx lighting the buttons while MESH's links are in
`DOFLinx.INI`, it asks whether to remove them, unless a game is running.

## 21.6 DOF Outputs

DOF, the DirectOutput Framework, works the lights and toys on a pinball cabinet. Visual Pinball,
PinballX and DOFLinx all use it. This section has DOF send its outputs to MESH too, so that a
pinball table can work your lights and peripherals. DOF tells MESH only how high each output is, so
you name the outputs yourself. It is marked Experimental. On Linux and macOS, DOF's Cabinet File,
MESH's Node in DOF's Cabinet File and Read From DOFLinx are greyed, and the rest works.

### Setting it up

1. Fill **DOF's Cabinet File** with **Search** or **Browse**, then press **Set Up** on **MESH's Node
   in DOF's Cabinet File**.
2. Turn on **Outputs From DOF**.
3. Restart DOFLinx or your pinball program, and play a table. The line under Channels lists each
   channel above 0 that has no name.
4. Press **+ Add Channel**, which adds a row for the lowest of them. If you use DOFLinx, **Read From
   DOFLinx** can add them for you.
5. Type a name for each toy, and pick its **Kind** and its **Event**.

### The settings

**Outputs From DOF** has MESH listen for DOF, on this computer only, at 127.0.0.1 and port 6454. Off
by default. The line under it says whether MESH is listening and how many frames DOF has sent.

**Universe** is the number DOF's cabinet file gives MESH, from 0 to 32767. The two must match. 0 by
default.

**DOF Outputs in Games MESH Already Reads** decides what happens in a game that sends MESH outputs
of its own.

- **Ignored** uses the game's own outputs alone, and Diagnostics > Output Monitor marks DOF's as DOF
  (Not Used). This is the default.
- **Used Too** adds DOF's. Pick it only if DOF sends something the game leaves out, as your lights
  can then react to one moment twice.

A game your frontend starts that sends MESH no outputs uses DOF's either way.

**DOF's Log File** is `DirectOutput.log`, which DOF writes as a table runs. Blank by default. MESH
only reads it, for each table's name, start and end, so a table counts as a game even when no
frontend launched it ([A table as a game](#a-table-as-a-game)). The line under it says whether MESH
found it, and names the table that is running. **Search** looks where DOF usually writes it, and
**Browse** picks it.

**DOF's Cabinet File** is the file that lists what DOF sends its outputs to, often `Cabinet.xml` in
DOF's Config folder. Blank by default. **Search** finds it from DOFLinx's settings or in the folders
DOF is usually installed in. The line under it says whether the file lists MESH, and at which
address and universe. MESH changes this file only when you press Set Up or Remove, here or on [LED
Controllers Kept From DOF](#led-controllers-kept-from-dof).

**MESH's Node in DOF's Cabinet File** has two buttons. **Set Up** adds MESH to that file, or
corrects an address or universe that is wrong in a node you added yourself. MESH names each change
before it makes any, keeps a copy of the file first, and leaves the rest of the file as you wrote
it. **Remove** puts the file back from its copy.

Please press them between games, as both are refused during one. Restart DOFLinx or your pinball
program after either one.

**More detail**

- MESH starts to listen once its engines have started. A single command such as `-checkhealth`
  doesn't listen. `-headless`, which runs MESH as a service with no window, does.
- If another program has port 6454, the line under the switch says so. Close that program, then turn
  the switch off and on.
- The line under each file box turns amber, with the reason, if MESH couldn't check the file.
- DOF writes its log only while logging is on in its global config. It is in the folder the program
  was started in unless that config names another, so it is often beside your tables.
- If you change Universe after Set Up, press Remove, then Set Up again.
- Set Up adds an Art-Net node named MESH, at 127.0.0.1 in your universe. Its 512 outputs get the
  first free file number from 100, which is the DOF Config Tool's file they follow, such as
  `directoutputconfig100.ini`. You can add the same by hand.
- MESH changes only a cabinet file that is already there and that it can read. The row says why if
  it can't.
- Remove leaves the file alone if it has changed since, and says where its copy is.
- **Revert to Defaults** in this section removes every channel you named, and keeps the two file
  boxes.

**If you use more than one of these programs,** each runs a DOF of its own and may read a different
cabinet file. Its global config names the file.

| Program | Its global config |
|---|---|
| DOFLinx | The one `DIRECTOUTPUTGLOBAL` names in `DOFLinx.INI` |
| Visual Pinball, through B2S Server | `GlobalConfig_B2SServer.xml` |
| PinballX | `GlobalConfig_PinballX.xml` |

The last two are in a folder DOF searches, often its Config folder. Set Up changes one cabinet file,
so please add MESH to any other by hand. If you keep LED controllers from DOF, [list those there
too](#keep-dof-off-your-led-controllers-by-hand).

### Keep DOF off your LED controllers by hand

If Health Checks says Visual Pinball or PinballX can light an LED controller beside MESH, that
program's own DOF opens it. Health Checks only reads that DOF's files, so you list the LED
controller in the cabinet file yourself, as one for DOF to leave alone.

The same steps do it for DOFLinx, if Set Up on [LED Controllers Kept From
DOF](#led-controllers-kept-from-dof) can't tell which LED controller is MESH's.

If DOFLinx lights any of these LED controllers in its own games, first read what **More detail**
below says about its files.

1. Close the program and any DOF window you have open, as saving there writes over the file.
2. Make a copy of the cabinet file Health Checks names, then open the file in a text editor. If
   Health Checks says DOF finds no cabinet file, make one as below instead.
3. Add a `NullOutputController` inside `OutputControllers` for each LED controller, with the name
   DOF gives it.
4. If the file also lists that LED controller by its kind, such as `PacLed64`, take that entry out.
5. Save the file, then start the program again.

This has DOF leave the first PacLED64 alone.

```xml
<OutputControllers>
  <NullOutputController>
    <Name>PacLed64 1</Name>
  </NullOutputController>
</OutputControllers>
```

The name must be the one DOF gives that LED controller, which ends in its number.

| LED controller | Name of the first |
|---|---|
| LED-Wiz | `LedWiz 01` |
| Pinscape | `Pinscape Controller 01` |
| PacLED64 | `PacLed64 1` |
| Ultimate I/O | `PacUIO 0` |
| PacDrive | `PacDrive`, with no number |

If you're not sure of the number, look in `DirectOutput.log`, which DOF writes as a table, PinballX
or DOFLinx starts. Each LED controller it found by itself has a line with "Detected and added",
which ends in its name.

**If Health Checks says DOF finds no cabinet file,** make one in these steps.

1. Open the `Config` folder inside the DOF folder Health Checks names, and look for the program's
   global config. The table above this section gives its name. For DOFLinx, open the folder its
   global config is in. If it has none, open DOFLinx's folder and call the file
   `GlobalConfig_DOFLinx.xml`.
2. If it isn't there, make it with the first text below. If it is, give it the same
   `CabinetConfigFilePattern` line, in place of any it has.
3. Make `Cabinet.xml` in the same folder with the second text below, and add an entry for each LED
   controller. The one there has DOF leave the first PacLED64 alone.
4. If you made DOFLinx's global config, set `DIRECTOUTPUTGLOBAL` in `DOFLinx.INI` to its full path.
5. Start the program again.

This is the global config.

```xml
<GlobalConfig>
  <CabinetConfigFilePattern>{GlobalConfigDir}\Cabinet.xml</CabinetConfigFilePattern>
</GlobalConfig>
```

This is `Cabinet.xml`.

```xml
<Cabinet>
  <OutputControllers>
    <NullOutputController>
      <Name>PacLed64 1</Name>
    </NullOutputController>
  </OutputControllers>
</Cabinet>
```

**More detail**

- DOF then sends that LED controller nothing in any program that reads the file. That includes a toy
  wired to it, such as a solenoid. MESH can still light it from your tables, by **Outputs From DOF**
  above.
- A Pinscape in LED-Wiz mode has two names, its own and a LED-Wiz's, and needs an entry for each.
- A Philips Hue bridge needs no `NullOutputController`, only its own entry taken out.
- If you have DOFLinx light these LED controllers in its own games, it may read the same files.
  `DIRECTOUTPUTGLOBAL` in `DOFLinx.INI` names its global config, and that names its cabinet file. If
  either is the same as the program's, give DOFLinx a global config and a cabinet file of its own
  before you change anything, and name that global config there. Then restart DOFLinx.
- If MESH's own Set Up changed this file before, Remove leaves the file alone once you change it by
  hand, and keeps its copy.
- A Pinscape's number is its unit number, which you set in the Pinscape Config Tool. If you have
  two, please check there which one MESH lights, as Health Checks may not warn you of a wrong one.
- If Health Checks says MESH can't tell whether DOFLinx can light a Pinscape, check its number in
  the same way. The row can stay once the right one is listed, and then there is nothing to change.
- If the warning stays, check the spelling of `NullOutputController` and of the name. DOF passes
  over an entry it doesn't know.
- If Health Checks says DOF can't read a file, put that right first. DOF ignores the whole file for
  one slip, such as a tag left open, an entry with no name, a number it doesn't take or `False` in
  place of `false`. An accented letter in a file saved as UTF-8 can do it too.

### Channels

DOF sends MESH 512 channels, and each row here names one. MESH ignores a channel with no name.

![DOF's channels, each with a name, a kind and an event.](manual/images/hardware-dof-outputs.png)

- **Channel** is its number, from 1 to 512.
- **Name** is your name for the toy. MESH reads Left Flipper as the output `DOF_Left_Flipper`.
- **Kind** is how MESH reads it. **Switch** is on while the channel is above 0, so a fade is one
  press. **Level** follows the channel from 0 to 255.
- **Event** is the [game event](#game-events) the channel means, in every table.
- **Now** shows the channel's level at this moment.

A new row is a Switch with no Event. **Remove** on a row deletes it.

**+ Add Channel** adds a row for the lowest channel above 0 with no name. If there isn't one, it
adds the next number.

**Read From DOFLinx** adds a row for each toy that `DOFLinx.INI` links to MESH, such as Left
Flipper, Shaker or Start Button Red. A toy or a light of one colour is a Switch, and a light of
three colours is three Levels. Pick each new row's Event yourself.

**More detail**

- Read From DOFLinx needs your folder set in [DOFLinx](#215-doflinx), and DOFLinx to have run once since
  you pressed Set Up. It leaves your own rows and `DOFLinx.INI` as they are.
- If two rows have the same channel or the same name, only the first is read.
- The line under Channels lists the first 12 channels with no name, then how many more there are.

### A table as a game

DOF's outputs join the game that is running. If no game is running, a table that starts becomes a
game in MESH. That needs **DOF's Log File** set and **Outputs From DOF** on. The game is named for
the table's rom, or for the table if it has none. If DOF's log names a MAME game and MAME then
starts it, that is one game, counted and named once.

| What MESH does | For a table |
|---|---|
| Counts as a game played | Yes |
| Named by the Game Detected notification, and by [Spoken Events](#spoken-events) as it starts and ends if you have it on | Yes, by the name in DOF's log. If the log has only its rom, by MAME's title, or by the rom if MAME has none |
| Shown on the marquee | No |
| Controls read aloud | No |
| Hooker INI file compiled | No |
| Listed as a game with no colours | No |
| Listed as a game with no output profile | Yes, as it ends, if it has sent an output ([Games MESH has seen](#games-mesh-has-seen)) |

It ends when DOF finishes, when your frontend says the game has ended, or when another game starts.
It also ends if you turn Outputs From DOF off or change DOF's Log File. On Windows it also ends when
the program running DOF closes, so a table that crashes still ends.

When the game ends, another starts, or MESH or the program that sent them closes, MESH turns off
everything DOF's outputs turned on. An output DOF still holds on comes back on in the next game.

**An output profile for one table.** A channel's Event is the same in every table. To change it for
one table, save a profile on Games > Output Profiles. Give it `DOF` as the platform folder, and the
table as MESH names it as the game. Then set each `DOF_` output there. The profile wins for the
outputs it sets.

**More detail**

- MESH never replaces a running game with a table. PinballX's own use of DOF between games starts no
  game.
- A game MESH reads from an emulator's memory waits until the table ends, and Health Checks says so.
- A table played again straight away ends and starts again. A table that was already running when
  MESH began to read the log is picked up the next time you play it.
- A table uses a profile from the `DOF` folder, or one of your own at the top of the outputs folder.
  It never uses another program's profile that has the same name.
- In a game with an output profile of its own, a peripheral follows a DOF output only if that
  profile sets it. Your lights follow the channel's Event unless the profile gives that output
  another or switches it off.
- While Outputs From DOF is on and the cabinet file is set, Health Checks says if the file doesn't
  list MESH, or lists it at another address or universe. It also says when MESH can't listen, or
  when no channel has a name.

## 21.7 Pixelcade

MESH shows your games on a Pixelcade marquee through pixelweb, Pixelcade's own software. Each Pulse
strip is an LED controller, set up on [Lighting > LED Controllers](#pixelcade-1).

![Settings > Hardware Control > Pixelcade.](manual/images/hardware-pixelcade.png)

### Connecting to Pixelcade

**The Pixelcade switch**, at the top, lets MESH reach pixelweb. Off by default. The Setup Wizard's
**I have a Pixelcade marquee or a Pulse strip to add** turns it on too. With it off, MESH sends the
marquee nothing and the section is greyed, while each Pulse strip keeps its own switch.

**Pixelweb Address** and **Port** say where pixelweb is. Leave the address blank for this computer.
The port is 8080 unless you change it.

- **Scan** looks on this computer, then for pixelcade.local, then on your network. It fills in the
  address and port of the first one that answers.
- **Test** asks pixelweb what it has. The line under the boxes gives your marquee's name, kind, size
  and board, the versions of its software, any Pulse strip with its number of LEDs, and any LCD
  marquee.

**Shows the Marquee** picks the one program that shows your games on the marquee. The choices are
**MESH**, the default, **Your Frontend**, **LEDBlinky** and **DOFLinx**. If you pick another, please
turn Pixelcade on in that program. Please turn it off in the rest, so that they don't take turns
with it. Leave it on in DOFLinx if [DOFLinx Lights Its Own Games](#215-doflinx) is on, as DOFLinx then
shows its own games.

**The software MESH needs** is pixelweb 8.1.2 or newer. A V2 board also needs the latest firmware
23.12, or newer. A V1 board keeps its firmware 11. Test tells you if yours is older, and you can
update it in Pixelcade's Companion.

**More detail**

- Test asks by Pixelcade's V2 API first, then by V1 if the marquee doesn't take V2.
- With older software, the marquee still shows what MESH sends. If it doesn't take the newest call
  for the Attract Playlist, MESH starts the playlist by the older one. A Pulse strip stays with
  Pixelcade until the software is updated, and needs a V2 board.
- If your V2 board has an earlier build of the same firmware, install it again from the Update page
  in Companion. Test says so if you have a Pulse strip. The current software scrolls text on the
  board itself, so it stays smooth while a Pulse strip moves.
- A scan on Lighting > LED Controllers and a Pulse strip's own box say when the software is old too,
  and the scan says which computer to update.

### What the Marquee Shows

These choices, and the rest of this section apart from LCD Marquee, are live while **Shows the
Marquee** is MESH. Your frontend has to tell MESH of each moment ([Frontend
events](#273-frontend-events-ledblinky-style)). Without that, the marquee shows only
the games that start.

| Moment | Choices, with the default first |
|---|---|
| **When the Frontend Starts**, until the marquee shows something else | Leave It, Blank, Text, Artwork, Animation |
| **While Browsing**, for each game you highlight | Game Artwork, Platform Artwork, Leave It |
| **Browsing Platforms**, for each platform you open, or highlight on BigBox's wheel | Platform Artwork, Leave It |
| **When a Game Starts** | Game Artwork, Leave It |
| **In the Screensaver** | Blank, Attract Playlist, Clock |
| **When the Frontend Closes** | Blank, Leave It, Text, Artwork, Animation |

**Leave It** changes nothing on the marquee, and **Blank** makes it dark. Most of the others have
boxes of their own. A box left blank changes nothing on the marquee, and the grey words in it are
only an example.

- **Game Artwork** and **Platform Artwork** show Pixelcade's artwork for the game or for its
  platform.
- **Text** scrolls the words you type. **Scrolls** sets whether an LED marquee repeats them **Until
  the Next Call** or shows them **Once** and goes dark. The first is the default when the frontend
  starts, and Once is the default when it closes.
- **Artwork** shows a **Platform**, by the name of its artwork folder in Pixelcade, such as mame or
  nes. Add a **Game**'s rom name to show that game's own. For an LCD marquee, **LCD** picks an image
  or video from its own library instead. Its list has the ones for the Platform you typed, or all of
  them if Platform is blank. It needs your LCD in LCD HDMI Mode or on Its Own Address ([LCD
  Marquee](#lcd-marquee)).
- **Animation** plays one of the LED marquee's own, picked from the list or typed. An LCD marquee
  shows nothing new.
- **Clock** has a **Style**, which is Digital or one of Pixelcade's themed clocks. You set up the
  clock and the **Attract Playlist** in Companion, and both stop as the screensaver ends. A marquee
  without them is left blank.

**Wait (s)**, beside While Browsing, is how long a game, or a platform on BigBox's wheel, stays
highlighted before the marquee shows it, from 0 to 5 seconds. It is 0.5 by default, so scrolling
fast shows only the game you stop on.

**Platform** and **Animation** show beside Browsing Platforms while it is Platform Artwork. They
give one platform an LED animation in place of its artwork. The line under them names each platform
that has one. Leave Animation blank to go back to the artwork.

**No Artwork Text** is what scrolls when Pixelcade has no artwork for a game. A platform with none
scrolls its own name. Choose **The Game's Name**, the default, **The Rom Name** or **No Text**.

The text has a **Colour**, which is Pixelcade's own until you pick one, and a **Speed** from 1 to
150, where a lower number is faster. Leave Speed blank for Pixelcade's own. Both are hidden on No
Text, unless your frontend's start or close shows Text. An LCD scrolls at a speed of its own.

**Startup & Shutdown ▸** opens the page where MESH's Startup and Shutdown Animations are set. Your
Pulse strip plays those, and your lights have a When the Frontend Closes of their own there
([Startup & Shutdown](#182-startup--shutdown)).

**More detail**

- With When a Game Starts on Game Artwork, a game that starts without a frontend shows too, and a
  game launched before the Wait is over shows as it launches.
- In this section, an LCD marquee is one in LCD HDMI Mode or on Its Own Address.
- A game's artwork plays once, as you stop on it. On an LED marquee it then stays as it is through
  the launch, the game and your return to the frontend. Pixelcade is still told of both. An LCD
  marquee, or one that hasn't told MESH what it is, shows the launch and the return in full.
- Stopping on the same game again doesn't play its artwork again, unless something else has shown
  since. After you change a choice here, the next moment plays in full on every marquee.
- MESH tells Pixelcade when your frontend has started, as it shows Blank or Artwork. With any other
  choice, it does so with the first game or platform it shows.
- With While Browsing on Platform Artwork, the platform's artwork plays again as you return from a
  game. A platform's animation also plays while you browse its games, though an LCD marquee shows
  the artwork.
- Text uses No Artwork Text's Colour and Speed. It scrolls even where it is short enough to fit. An
  LCD marquee, or one that hasn't told MESH what it is, keeps scrolling it.
- You can type MESH's own name for a platform where Console Names has it.
- In the Supporter Edition, the marquee scrolls MESH SUPPORTER EDITION once in yellow every five
  minutes during your frontend's screensaver, then goes back to its screensaver look. One set to
  Blank stays dark.

### During a Game

**Game Events on the Marquee** plays the Pixelcade effects that your [effect
stacks](#17-effect-stacks) name, on your marquees or on a zone of your Pulse strip. On by default. It
also plays Pixelcade's resume effect when you unpause a game. The effects on a Pulse strip's zone
still play while another program shows the marquee.

**Game Event Effects Play On** picks **LED & LCD Marquees**, the default, **LED Marquee** or **LCD
Marquee**. It is greyed until MESH finds both, as every effect plays on the one you have. LCD
Marquee needs your LCD in LCD HDMI Mode or on Its Own Address ([LCD Marquee](#lcd-marquee)).

**Lives and Shots on the Marquee** shows the players' lives and shots during a game. On by default.
**Show Lives and Shots For (s)** is how long they stay after each change, from 1 to 30 seconds, and
is 2 by default. The game's artwork then comes back.

**More detail**

- The marquee shows one player's lives and shots, or two players' lives on two lines. They change at
  most once a second, and wait while an effect is playing. The game's artwork comes back after an
  effect too, even if one of Pixelcade's animations played before it.
- The shots are the game's own count, or the recoils MESH has counted if the game sends none.
- Pixelcade's pause effect plays as you pause a game, if your version of pixelweb has it. The oldest
  one MESH works with doesn't.

### Who Lights Your Pulse Strips

| Choice | In a game | Between games |
|---|---|---|
| **MESH at All Times** (default) | MESH, without the game's own effects from Pixelcade | MESH |
| **Pixelcade in Games, MESH Between Games** | Pixelcade, with the game's own effects | MESH |
| **Pixelcade at All Times** | Pixelcade | Pixelcade |

**More detail**

- **Pixelcade in Games, MESH Between Games** needs **When a Game Starts** on Game Artwork. On Leave
  It, MESH lights the strips in games too.
- **Pixelcade at All Times** turns off each Pulse strip on Lighting > LED Controllers and greys its
  switch, while MESH shows the marquee. The strip's lights are kept. A strip you add later stays off
  too. Picking another choice turns every Pulse strip on, one you had turned off yourself included.
- Companion's Disable Pulse Effects During Gameplay turns the strips off as each game starts. With
  **MESH at All Times**, MESH lights them again straight away. With **Pixelcade in Games, MESH
  Between Games**, they stay off until the game ends.
- Pixelcade's React to Sound lights the strips from the computer's sound, even while MESH lights
  them. If MESH lights your strips, turn it off in Companion, under Pixelcade Pulse > React to
  Sound. With **Pixelcade in Games, MESH Between Games**, you can leave it on In game only.
- While React to Sound and MESH both light the strips, MESH warns you under this setting, in
  **Test**'s answer and in Health Checks. The warning is for Pixelcade's software up to version
  8.3.1.
- Pixelcade's clock starts an effect of its own on the strips. If MESH lights them and shows the
  clock in your screensaver, it ends that effect about a second later. The clock stays on the
  marquee.
- If another program starts one of Pixelcade's effects on strips that MESH lights, MESH ends it soon
  after you stop on a game in your frontend, or a game starts or ends. The game's own effects play
  on with **Pixelcade in Games, MESH Between Games**, and so do DOFLinx's in the games it lights.
- While DOFLinx runs with **DOFLinx Lights Its Own Games** on, and is set up for Pixelcade, it lights
  the strips in each MAME game it has a file for. With **Games Without a DOFLinx File** on DOFLinx
  Lights Them, it lights them in every MAME game ([DOFLinx](#215-doflinx)).

### Smart Lights

Smart Lights, in Pixelcade's Companion, shows a game's colours on your other lights as it starts. It
can use the same WLED, GP2040-CE, Philips Hue and Home Assistant lights that MESH can. If both
programs light the same one, each draws over the other.

Pixelcade tells MESH which kinds of light it uses, but not which lights. While Smart Lights is on
for a kind that MESH lights too, a line under **Test** tells you, and a blue row in Health Checks
names the kind. MESH looks for this while the Pixelcade switch is on, or while MESH lights a Pulse
strip.

**More detail**

- If MESH controls all of the lights you chose for Smart Lights, please turn Smart Lights off in
  Pixelcade's Companion, under Settings > Smart Lights. MESH also changes those lights with what
  happens during the game.
- If Smart Lights has some that MESH doesn't control, keep it on for those alone. On the same page,
  take out the ones that both programs light.
- If MESH controls none of them, there is nothing to change. The line and the row stay, as MESH
  can't tell the difference.

### Console Names

**Edit Console Names** shows in Advanced mode. It opens LED Controller Models on the Pixelcade model
MESH uses. **Marquee Consoles** there names Pixelcade's artwork folder for each platform.

### LCD Marquee

This is how MESH reaches an LCD marquee.

- **Through pixelweb** sends it what the LED marquee gets. This is the default.
- **Its Own Address** also sends it the calls only an LCD takes, at the address you type. Test then
  asks the LCD too.

In LCD HDMI Mode, Pixelcade's LCD bar runs from the computer's second HDMI output. Test says so and
gives the LCD's address, and MESH uses that address by itself. One you type under Its Own Address
comes first.

## 21.8 Sinden Software

Sinden lightguns usually get their recoil through Sinden's own program, the Sinden Lightgun
Software, so it has to be open while you play. This section links that program to MESH. MESH can
then read your recoil settings, start and close the program for you, and point out a setting that
would stop your recoil.

![Settings > Hardware Control > Sinden Software with its settings read.](manual/images/hardware-sinden.png)

Linking is recommended, and you can also play without it ([Playing without the
link](#playing-without-the-link)). A gun on the Direct Serial profile takes its recoil straight from
MESH, so its recoil needs neither the program nor this section. The gun still aims through the
Sinden software.

The section is greyed unless MESH drives your peripherals, under the first two choices in
[Hardware Controller](#211-hardware-controller).

### Linking the software

**The Sinden Lightgun switch**, at the top, turns the whole section on or off. It comes on by itself
when you set the folder, or when a player in your Player Count gets a Sinden profile that uses the
program. With it off, MESH leaves the program alone.

**The folder box** is the folder of your Sinden software. **Search** looks for it, **Browse** picks
it, and **Open Folder** opens it. The line under it is green once MESH finds the program's settings
file there, and amber if the folder doesn't have one.

**Profile** is which of the Sinden software's settings profiles MESH reads, 0 (Default) or 1 to 9.
It starts on the one selected in the Sinden software. Each has its own strength and recoil switches,
and MESH shows the values it read under it.

**Apply Recommended Sinden Settings** changes the settings that would stop your recoil working well.
It has a green edge while there is something to change, and reads Already Applied once there isn't.
[Settings MESH can put right](#settings-mesh-can-put-right) lists them.

**Read Settings from Sinden Lightgun Software** fills in your guns' boxes from what MESH read, at
once and again as each game starts. On by default. It is for players on a profile that uses the
program. The recoil strength is filled in and locked for players 1 and 2, and the recoil server's
port for every one of them. Turn it off to type them yourself.

**Auto-Launch** starts the program with MESH, after its **Delay (s)** in seconds, with the profile
picked above. Off by default.

**Auto-Close** closes the program with MESH, if MESH started it. Off by default. Both are greyed
until the folder holds the program.

**More detail**

- Profile, the values and the Apply button show once MESH has found the settings.
- If the profile you pick has no settings file yet, MESH reads the default one and says so.
- On Windows, Search finds a running copy first. It then looks for a folder with a name that starts
  with Sinden on your Desktop, in Downloads and at the top of each fixed drive.
- **During its delay,** MESH doesn't start the program if you turn Auto-Launch or this section off,
  or change the folder.
- A change you make in the program is used from the next game. A strength MESH reads between games,
  as when you pick another Profile here, reaches connected guns at once.
- Each profile that uses the program works out its own strength from yours. Loud uses 80% of it,
  Quiet 40% and Silent none. The Sinden software has a strength for two guns only, so please type it
  for players 3 and 4.
- Once you pick a Profile in MESH, MESH stays on it until you change the folder, so pick it here if
  you start one of your Sinden profiles from a shortcut. If you then select another in the Sinden
  software, a line under Profile says the two differ.
- With Read Settings off, MESH still shows what it found. Values already filled in stay, and the
  port no longer follows the Sinden software, so please change it in both places.
- You can start MESH and the Sinden software in either order. MESH keeps trying to reach the guns
  for about a minute and a half, and tries again as a game starts or ends if no gun is attached. It
  never starts a second copy.

**More detail on the switch**

- The switch goes off by itself when there is no folder and no player in your Player Count has a
  profile that uses the program.
- If you turn the switch off yourself, it stays off and the folder is greyed too. You can turn it
  back on here, by Revert to Defaults, by setting another folder in the Setup Wizard, or by
  finishing the wizard with Apply Recommended Sinden Settings on. It also comes on when a player
  gets a profile that uses the program and none had one.
- With the switch off, your guns still work if you start the program yourself and type the recoil
  server's address in each gun's box. A copy MESH started before you turned the switch off is still
  closed with MESH if Auto-Close is on.

### Settings MESH can put right

MESH names each problem it finds by the tab and control in the Sinden software, the button that
saves the change, and the setting's name in the file. They also show in Diagnostics > Health Checks
once a player has a profile that uses the program, or Direct Serial with the Linux program. For the
Linux program, MESH names the setting in its file instead ([On Linux](#on-linux)).

| What MESH found | Where to change it |
| --- | --- |
| Recoil terms not accepted, which turns recoil off completely | Recoil tab, "I accept the terms and conditions of using the recoil functionality", then Save and Update |
| Recoil switched off | Recoil tab, "Enable Recoil", then Save and Update |
| Recoil strength is 0, so nothing is felt | Recoil tab, "Recoil Strength (Voltage)" slider, then Save and Update |
| Gun B's strength is 0 while gun A's is not, which silences player 2 only | Recoil tab, "Set LightgunB recoil strength different to LightgunA". Raise it, or clear the box, which means the same as LightgunA, then Save and Update |
| Its recoil server does not start on its own, so MESH has nothing to connect to | Recoil Outputs tab, right column, "Autostart Recoil Server on start", then Save. "Start Recoil Server" starts it for this session |
| It is set to take the emulator's outputs itself, so recoil would be driven twice | Recoil Outputs tab, left column, untick "Auto connect to emulator on start", then Save |

You can change these yourself, or press **Apply Recommended Sinden Settings**, which shows every
change with its reason and writes nothing until you agree.

**More detail**

- On Windows, the button also raises gun A's recoil strength to 10, the recommended strength. Gun B
  follows it unless it has a strength of its own.
- The first time MESH changes the file, it keeps your original beside it with `.mesh-backup` added
  to its name. It changes only the settings listed, then reads the file again to check them.
- MESH closes a copy of the program it started, makes the change and starts it again. Please close a
  copy you started yourself first, as it saves its own settings over the file when it closes.
- Agreeing to Sinden's recoil terms is your decision, so MESH's question says when they are among
  the changes.
- MESH never changes the file by itself. The same button is in each Sinden gun's box, and the change
  is offered at the end of the Setup Wizard, in Finish Setting Up and on Home ([After the
  wizard](#53-after-the-wizard)). At the end of the wizard and
  in Finish Setting Up, its switch starts on unless it would accept the recoil terms.
- Home makes the change as you press Set Up. It leaves a strength above 0 as you set it, unless the
  change was left waiting by the wizard.
- The last problem in the table is two programs driving one gun. The left side of the Recoil Outputs
  tab fires recoil from the emulator's outputs, while MESH fires it through the recoil server on the
  right side, so the recoil comes twice or fights itself.

### Playing without the link

You may prefer this if you run more than one version of the Sinden software, or look after it
yourself. Leave the folder blank, then:

1. Type the recoil server's address in each gun's box. It is 127.0.0.1:13000 by default.
2. Type your recoil strength there too. With Read Settings on, MESH uses the recommended 10 until
   you do, and the box says so with a button to this section.
3. Start the Sinden software before you play. MESH can't start or close it without the folder, and
   Companion Software won't take it.

On Windows, **Running MESH without linking it to Sinden Software?** shows here while the switch is
on and MESH has no settings to read. It lists what to check in the Sinden software yourself, which
is the recoil terms, Enable Recoil, Autostart Recoil Server and a strength above 0. Please also
untick **Auto connect to emulator on start** there.

MESH offers to link the software when you first pick a profile that uses it with no folder set.
**Enter the settings myself and stop asking** ends the offer, unless you set a folder and clear it
later. **I will set the folder in Settings** closes it without opening Settings, and MESH offers
again when you pick such a profile after its next start. There is no offer while you have the switch
turned off.

### In the Setup Wizard

A **Sinden Lightgun Software** panel shows above the players on the Peripherals step once a player
has a profile that uses the program. It says what MESH read, and what you set there is kept in this
section. **Start it with MESH** and **Close it with MESH** there are Auto-Launch and Auto-Close. On
Linux and macOS it names the files of both versions of the program.

A folder you fill in must be right before the wizard goes on. If you leave it blank, the wizard says
what playing without the link means, and MESH doesn't offer it again.

### On Linux

Sinden's program for Linux is LightgunMono, for PC, Steam Deck and Raspberry Pi. Please use the
Direct Serial profile for each gun, as this program has no recoil server and no settings profiles.

1. Install Mono and the other packages in Sinden's readme, which are `mono-complete` (`mono` on
   SteamOS), `v4l-utils` and SDL.
2. Add your user to the `video` group and to the serial port's group, so that the gun's camera and
   port work without `sudo`.
3. Set the folder to the one holding `LightgunMono.exe`, or press **Search**. On a Raspberry Pi it
   is the Application folder.
4. Press **Apply Recommended Sinden Settings**, which turns recoil on and trigger recoil off,
   accepts the terms and raises a strength of 0 to 100. On Batocera this section has no button, as
   Batocera writes these settings itself.

**More detail**

- MESH reads recoil, trigger recoil, the recoil terms and each gun's strength from 0 to 100, in
  `LightgunMono.exe.config`. It copies none of it to your guns' boxes. **Profile** is hidden, and a
  gun on a profile that uses the program says to pick Direct Serial.
- MESH can also read and change the settings of a Windows copy that you run under Wine, but can't
  start or close it.
- Direct Serial sets the gun up as MESH opens it, with recoil on and trigger recoil off. The Sinden
  software sets it up from its own file as it starts, so whichever starts last decides. The button
  makes the two agree.
- Search finds a running copy first. It then looks in Batocera's `/usr/share/sinden`, and in
  `Lightgun` and `Lightgun/Application` in your home folder. After that it looks for a folder with a
  name that starts with Sinden in your home folder, on your Desktop and in Downloads. In your home
  folder, it also looks in a `Lightgun` folder inside that one.
- Auto-Launch runs `mono-service --no-daemon LightgunMono.exe`, and adds `joystick` on a Steam Deck,
  as Sinden's own script does. Auto-Close stops only the copy MESH started, where Sinden's stop
  script stops every Mono program. If it has to force that copy to close, it removes the copy's lock
  file too. Both are greyed with the reason if Mono isn't installed.
- **On Batocera,** Auto-Launch and Auto-Close are greyed, as Batocera runs the software itself. It
  runs a copy for each gun in `/var/run/sinden`, with its own recoil and camera settings. Set the
  folder to `/usr/share/sinden`, and MESH reads the copy Batocera wrote last, or that folder's own
  file while no gun is connected. Please set Batocera's own recoil mode to No Recoil, so that only
  MESH fires the recoil.

### On macOS

The Sinden software has no macOS version. The Direct Serial profile can still fire the recoil, but
the gun can't aim, as only the Sinden software turns what its camera sees into an aim.

---

# 22. The Diagnostics tab

**Mode: Basic and Advanced.**

The Diagnostics tab shows what MESH hears and what it sends, so you can find out why a light stays
dark or a device doesn't react. Start with Health Checks.

| Page | What it answers |
|---|---|
| [Health Checks](#221-health-checks) | Is something in my setup wrong? |
| [Output Monitor](#222-output-monitor) | What is the game sending? |
| [Gauge Scales](#223-gauge-scales) | What does MESH count as a full magazine or full life? |
| [Device Monitor](#224-device-monitor) | What is MESH sending to my devices? |
| [Input Monitor](#225-input-monitor) | Does MESH hear my buttons? |
| [Frontend Monitor](#226-frontend-monitor) | Does my frontend tell MESH about each game? |
| [Live Tests](#227-live-tests) | Does a device react, with no game running? |

**If a game does nothing,** look at the Output Monitor while it runs. If nothing arrives, the game
or its emulator isn't sending [outputs](#outputs), and [What MESH needs from a
game](#3-what-mesh-needs-from-a-game) has the reasons. If they do arrive, the Device Monitor shows
whether MESH passed them on.

### What the monitors share

The Output, Device, Input and Frontend Monitors work the same way.

- **Compact View** hides all but the log, on all four at once, and MESH's own tabs. The Output
  Monitor's player boxes stay, unless you turn them off. MESH starts with Compact View off.
- **Pop Out** opens the monitor in a window of its own, until you close it or press **Dock Back**.
- **To hold the log still,** click a line. New lines are still recorded. **Ctrl+C** copies the lines
  you picked. Click the line again or press **Escape** to release it. **Reset Log** clears that
  monitor's log.
- **Exports** save the log as a text file. Each starts with the MESH version and its release date,
  when it was made and which part of the session it covers. A log from a game names the game too.
- The list shows the newest 500 lines, the newest first. An export has more.
- If you scroll down, new lines don't move the ones you are reading. A line leaves the list once
  there are 500 newer ones.
- **Wrap Text**, on by default, puts a long line on more than one row. Off, point at a line to read
  it whole. The Output Monitor doesn't have it.

## 22.1 Health Checks

Health Checks looks over your whole setup. It runs as you open the page, and **Refresh** runs it
again. It changes none of your settings.

![Diagnostics > Health Checks.](manual/images/health-checks.png)

Each finding says what is wrong, what it means when you play and how to put it right. If a page in
MESH fixes it, a button takes you there.

| Mark | What it means |
|---|---|
| Red cross | Something won't light or react |
| Amber warning | It works, but perhaps not as you want |
| Blue mark | Information |
| Green tick | The check passed |

The command line's `-checkhealth` runs the same checks and counts the crosses and warnings.

**If a row begins "MESH could not check",** something didn't answer, such as a folder on a network
drive that is off. The row names it and the folder, and goes once MESH has its answer. Refresh asks
again. MESH still checks your other folders.

**For a bug report,** press **Export MESH Logs**, which puts MESH's logs in one .zip. **Export MESH
Logs and Settings** adds your settings. [Backup & Restore](#backup--restore) says
what each one leaves out.

### What it checks

| Part of your setup | What it looks for |
|---|---|
| **MESH itself** | Game data, missing manuals, the [engines](#engines), the control port, and any settings file, output profile or file of yours that MESH couldn't read. It names a second folder with settings MESH doesn't use, and what MESH can't write to if it can't save your settings. It also names the SDL that MESH uses to read controllers and drive force feedback |
| **Your computer** | On Linux, the helper programs, libraries and permissions MESH needs. On macOS, notifications turned off |
| **Players and devices** | A player with no device, address or profile, a Sinden gun that isn't attached, and Sinden settings that would stop recoil |
| **Panel and lights** | Lights that aren't on a control, controls with no light, two buttons that send one key, presses that don't match an Input Map, and presses MESH can't hear during a game. **Game Fit** lists the controls a game needs that your panel can't show |
| **LED controllers and encoders** | A board that can't be reached, or has the wrong firmware or permission. Which program lights each gun's LEDs, and the Brook x RPEG's handover |
| **Other programs** | A hooker program, LEDBlinky, DOFLinx, Pixelcade, Visual Pinball or PinballX that could drive the same devices as MESH, and whether [Outputs From DOF](#216-dof-outputs) is working |
| **Emulators** | Whether each one sends its outputs, and whether MESH can read the games it reads from memory |
| **Your frontend** | Whether it has called MESH since MESH started. On Windows, whether LaunchBox points at this MESH |
| **Programs MESH sets up** | One that is turned on in MESH but isn't set up, or no longer is |
| **A venue's licence** | A Commercial Licence year that has ended. MESH keeps running ([About](#231-about)) |

### What the findings mean

**Native LED Control stopped.** Five lighting passes failed within a minute, so MESH put the lights
out and released their devices. A notification says so at the time, and opens Lighting > Settings.
`Logs\lighting.log` has each failure. To start it again, switch Native LED Control off and on, or
restart MESH.

**A copy ending in .bad.** MESH keeps one beside each file of yours that was damaged, in your
Settings and User folders. The row gives its date.

**Other programs**

- A hooker program that is running, but isn't the one Settings > Hardware Control names, is a
  warning. If the one it names isn't running, that is a red cross.
- A lightgun that program can't drive is a warning, which says why and what to do ([Lightguns in
  each program](#lightguns-in-each-program)).
- [LEDBlinky](#ledblinky-2) running while MESH alone has the LED controllers is a
  warning. If the two share them, it is a warning if LEDBlinky runs while MESH is lighting them.
- MESH warns you while Pixelcade's React to Sound and MESH both light your Pulse strips ([Who Lights
  Your Pulse Strips](#who-lights-your-pulse-strips)).
- A blue row tells you if Pixelcade's Smart Lights is on for a kind of light MESH lights too, as
  MESH can't tell whether they are the same lights ([Smart
  Lights](#smart-lights)).
- Some of these warnings don't come while you pause MESH, as [Hardware
  Control](#when-another-program-is-running) explains.
- [DOFLinx](#what-health-checks-warns-of) has its own table on Hardware Control.
  Its rows show once its folder is set.

**The MSOP Plugin**

- MESH warns you if the plugin sends nothing in the first 45 seconds of a game it has outputs for,
  and says why. Time spent paused doesn't count. The warning goes once outputs come or you start
  another game. With no game running, it also goes when you install or turn off the plugin, or
  change a MAME's folder.
- With MAME 0.288 or earlier set to Network, MESH warns you only if it finds the reason, such as a
  MAME that isn't listed or a fault in its files.
- A plugin with no `database.lua` is a red cross.
- On Windows with LaunchBox as your frontend, a MAME that it uses and Emulators > MAME doesn't list
  is named as information.

**RetroBat's Ignore INI File** is set to Yes for a MAME or for some of its games, so that MAME sends
no outputs itself. It is information if the plugin sends MESH everything. It is a warning if MESH
misses outputs, or if the Legacy off-screen method can't work. Its button opens that MAME, where
**Turn Off Ignore INI File** sets it to No. If the plugin needs an update, it opens Home's MAME and
MSOP box.

**A program to set up.** It is a warning until you put it right. It is information if you pressed
**Leave It**, or left it off in the Setup Wizard or Finish Setting Up ([A program no longer set up
for MESH](#a-program-no-longer-set-up-for-mesh)).

**Emulators that send outputs**

- Dolphin, DuckStation, Flycast, Keisho and Supermodel each have a row once their page is on with a
  folder set. DuckStation's is for Windows only, and Dolphin has none on macOS. It is a warning if
  the emulator sends nothing, or if MESH can't read its folder. It is information if the emulator
  sends its outputs in a way MESH isn't reading, and says what to change. Flycast has one too if a
  RetroArch you listed has its core.
- TeknoParrot's row, on Windows, shows once its page is on with a folder set. It names each game
  with Enable Outputs off, as a warning, or as information once you have pressed Leave It on Home.
  It is information too if TeknoParrot has no game set up, or none with that setting. If MESH isn't
  reading Windows messages, it says which two settings to check, and its button opens Settings >
  Hardware Control.

**Games MESH reads from memory.** PCSX2, Dolphin and Flycast each have a row for their [lightgun
outputs](#193-games-mesh-reads-from-memory), while their integration is on.

- With no game running, it gives the number of games MESH can read.
- During a game, it names the game and each player's USB port in PCSX2, or Wii Remote in Dolphin.
- If MESH reads nothing, it says why. PINE may be off in PCSX2, or the game's memory not where MESH
  expects it. Dolphin or Flycast may be running as administrator, or on Linux as another user.
- In a Dolphin game that kicks on the trigger alone, it names each player with no trigger MESH can
  hear.
- It says if Flycast and RetroArch each run a Flycast game. MESH reads the one with a game on its
  list.
- If PCSX2 or Dolphin runs a game that MESH has no addresses for, it names the game and says where a
  file for it goes. In Flycast, it names one that a file of your own lists with no addresses.
- It names another program that is sending the game's outputs, such as U-Shoot or DemulShooter.
- A file of addresses MESH can't read is a warning, with what is wrong in it. So is a life in PCSX2
  or Flycast that changes too fast to be one.
- On macOS, Flycast's row says that Flycast keeps a game's memory private.

## 22.2 Output Monitor

The Output Monitor shows every output the running game sends, as it arrives. It records from when
MESH starts, so you can open it partway through a game.

The boxes at the top are about the game, and stay after it ends.

| Box | What it shows |
|---|---|
| **Active Game** | The game's name, in green while it runs, orange while paused and red once it stops |
| **Active ROM** | The name the game was sent under, such as a ROM name, a disc's serial or a PCSX2x6 arcade game's ID |
| **Output Profile** | The [output profile](#output-profile) MESH picked, and why. It reads No output profile if there is none, and a dash for a game from another address or port. Point at it to see why at any time |
| **Unique**, **Total RX**, **Session**, **Game Status** and **Credits** | How many outputs have come, how long the game has run, and what it says of itself |

Below them, each player has a box. Its values are such as ammo and life. Its triggers, such as
recoil, flash in their event's colour and count each pulse. If the game's profile sends an output to
another event, it shows as that event.

![The Output Monitor while a two-player lightgun game runs.](manual/images/output-monitor.png)

| Setting | What it does | Default |
|---|---|---|
| **Show Log For** | Shows All Outputs, one player's lines, or System / Other for those with no player | All Outputs |
| **Player State Output Summary** | How many players' boxes show, from 1 to 4, in any game. **Auto** shows the players the game says are playing, for a game on the MSOP games list. **Off** hides them all | Auto |
| **Multi-Game Log** | Keeps the log going from one game to the next. It is off again each time MESH starts | Off |
| **IP Address** and **Port** | Which stream to watch. Another PC's address, or another MESH's or MAME's port, watches that one | 127.0.0.1 and 8000 |

**More detail**

- **If no player box shows,** no one is playing yet, or the game isn't on the MSOP games list. Pick
  a number to see the boxes anyway.
- **Show Log For** goes by the output's own name. With Halo's Player Seats, the second gun's outputs
  are under Player 4.
- **A line named MESH_MSOP** is from MESH. It says why the MSOP Plugin sent nothing. Point at it to
  read it whole.
- **If the profile names no outputs,** or holds the peripherals with nothing mapped, the Output
  Profile box says that.
- **With Multi-Game Log off,** each game starts the log afresh. Export MESH Logs still has the games
  before it, until you press Reset Log.
- **While you watch another stream,** this MESH's own isn't recorded.
- **An output you sent yourself** has a name that begins TEST_. Export Log gives its source as Live
  Test or Command Line Event.

**Export Log** says which stream brought each line, such as MSOP Relay, Network, Windows or PCSX2
Memory. It has the newest 100,000 lines.

**For a longer history,** turn on **Extended Export History** on the MESH page of Settings
([Diagnostics](#diagnostics)). Older lines then go to files in `Logs\GameEvents`,
up to a disk limit shared with the Device Monitor. They are cleared by Reset Log, by a new game with
Multi-Game Log off, and as MESH closes. If an export has lost its oldest lines, it says so at the
top.

## 22.3 Gauge Scales

A gauge on Auto needs to know what full is, such as a magazine of 6 or of 30. Gauge Scales shows
what MESH uses for each game, and lets you set it yourself. The running game is first, then each
game with a value, by platform.

| From | Where the scale comes from |
|---|---|
| **Pinned** | The number you typed in its **Pin** box. The gauge learns nothing until you clear it |
| **Profile** | Gauge Max in the game's output profile |
| **Learned** | What MESH has learned as you play. For Ammo, Clip and Life, it is what the latest play started with, so a pickup doesn't change it. For any other gauge, it is the highest in any play |
| **This Play** | The reading in the running game, if nothing else is known yet |

![Gauge Scales with a game running, and a learned and a pinned gauge for another.](manual/images/gauge-scales.png)

- **To set a scale,** play the game, as a gauge shows here only after MESH has read a value. One
  with a Gauge Max in its profile shows as soon as the game runs, and only while it does. Then type
  a whole number above 0 in **Pin** and press Enter. Clear the box to let the gauge learn again.
- **Reset** forgets what one gauge learned, and **Reset Game**, after asking, every gauge in that
  game. Your pins stay. Each gauge then learns again as you play.
- **Refresh** reads the values again.

**More detail**

- A gauge learns nothing in the first 10 seconds of a play. What it learns is saved as the game
  ends, and as MESH closes.
- If one player's top differs from the scale in Ammo, Clip or Life, a line says so, such as "Player
  2 is full at 20 for now." after a pickup. It goes once that player's top is the scale again, which
  a refill usually does. A pinned gauge has no such line.

## 22.4 Device Monitor

The Device Monitor shows every command MESH sends to your
[peripherals](#peripheral) and [LED
controllers](#led-controller), and how long each device took. **Show Devices ▼**
opens a box for each device, with its connection, what was sent, its errors, the last command and a
**Connect** button. While your lights are on, an LED controller you connect again there gets its
lights back, and is sent its model's [Init Commands](#a-text-command-controller)
first if it has any.

![The Device Monitor with a lightgun's and an LED controller's commands.](manual/images/device-monitor.png)

| Setting | What it does | Default |
|---|---|---|
| **Show Log For** | Shows one device's lines, or **Force Feedback Only** | All Devices |
| **Device Type** | Which boxes Show Devices has, All, Peripherals Only or Lighting Only. The log isn't changed | All |
| **Repeat Failures** | Logs each failed try at connecting. Off, a device logs its first failure only, until it connects and drops again. MESH starts with it off | Off |

- **Force Feedback Only** shows which wheel or gamepad each player's force feedback opened, each
  force command a profile mapped, and any effect the device refused.
- **Refresh Devices** reads your devices again.
- **Live Tests ▸** opens [Live Tests](#227-live-tests), where you can send a command to one device.

**What the log says**

| Line | What it means |
|---|---|
| A blue row | A game started or ended, a device connected or closed, or how fast a device replies. It also shows MESH taking or releasing your peripherals for a game, and turning them off and back on for its pause |
| A red row | A command or a connection failed, and the row says why |
| **(dropped, not connected)**, in red | The first command sent while the device was away. MESH has no row for the ones after it, and keeps none for later. The next **(connected)** row says how many were dropped |
| **(released)** | MESH released a lightgun. The row says how many commands the gun didn't take, if any |
| **+2 more** | Several commands went in one write, and the row names one of them. A serial gun, a WLED light and an LED controller that has a message for each port do this |
| **(reply times)** | How fast an ESPHome node answered after it connected |
| **(slow replies)** | The node answered slowly and unevenly, as one with Wi-Fi power saving on does. The row names the setting to change |

**More detail**

- The time shown for a GP2040-CE leaves out its wait for the board's own refresh.
- A wheel, a gamepad and a USB HID gun have no box here, and the Device Test Command Console doesn't
  list them.
- If your frontend starts a game and its emulator then names it, the emulator's row says it joins
  the frontend's launch. The same goes for U-Shoot starting a game that MESH already reads from
  PCSX2. Export Game Log begins at the first of the two.

### Exporting the device log

| Button | What it saves |
|---|---|
| **Export Session Log** | Everything since MESH started or the last Reset Log |
| **Export Game Log** | The latest game since MESH started, from MESH taking its devices to the newest row |

Each first lists the devices in that log, with a green dot for connected, red for disconnected or
orange for one MESH couldn't reach. Each has its number of rows, and starts ticked if it has any.
Untick any that your question isn't about, as an LED controller can have tens of thousands. The file
says which you left out. The lines for a game's start and end, and MESH's own notices, always stay
in.

**More detail**

- MESH keeps the newest 1,000,000 rows, or fewer if they fill 64 MB first. If a burst is too fast to
  keep, the export says how many rows were lost.
- An LED controller's row has its first 32 bytes, and how many more there were.
- With Extended Export History on, older rows go to files in `Logs\DeviceMonitor`, but not an LED
  controller's. Export Session Log includes them.
- If a game began before the oldest row that is left, use Export Session Log for it.
- A force feedback row has the kind FFB.

## 22.5 Input Monitor

The Input Monitor shows every press MESH hears from game controllers, your panel's keys and mouse
buttons. Press each button in turn to see that it arrives, and which control MESH takes it for.

![Diagnostics > Input Monitor.](manual/images/input-monitor.png)

This page shows presses only while it is on screen, so not while MESH is minimised or in the tray.
While it is, your panel's keys do nothing else in MESH, so a joystick can't move you off the page.
Tab still moves between the page's buttons.

| What you press | How it shows |
|---|---|
| A controller's button | Its number and gamepad name, "Button 1 (A)" |
| A stick, past half its travel | Its axis and direction, "Axis 1 -" |
| A gamepad's trigger | "Axis 6 + (RT)" |
| A D-pad or hat | "Hat 1 Up (D-pad Up)", or as a button if the controller sends it as one |
| A key | Its name in MAME |
| A mouse button | Its name |

A controller's line opens with the player your system gives it, such as Player 1, if it gives one.
Releasing a control has a line too.

After that comes the control it is on, such as "Player 1 Button 4". MESH works that out from your
[Input Map](#input-map). For a player with none, it uses MESH's key map and the
joystick's own keys, so an arrow key can show as Player 1 Up. A key set for an Admin Control shows
as that. **Control Panel ▸** opens Control Panel > Panel Layout, where Input Maps are set.

- **Show Log For** shows one device's lines.
- **Show Devices ▼** opens a box for each device. It has the name, USB IDs, type, serial and path
  where the system gives them, and what is held down now. The line beside it says how many game
  controllers MESH found, or why it can't read them.
- **Export Log** saves how your input is read, each device, and the newest 5,000 lines. Export MESH
  Logs has the same file.

**More detail**

- A button held down is one press, however long you hold it.
- A device with force feedback, such as a wheel, is listed but never read here, so that your games
  and MESH have it to themselves.

**Telling two devices apart.** MESH knows a device again by its serial, or by its USB port if it has
none. If it has neither, MESH goes by the order that devices of that model are plugged in. Two
GP2040-CE boards in XInput mode are like this, and their boxes say so. Please keep to the same order
each time.

On macOS and Linux, only keyboards and mice are known by their port, and a Bluetooth one on Linux by
its address.

**Which keys MESH reads.** Only the ones your panel can send, so nothing else you type is seen.

- They are the keys in MESH's key map and on your Input Maps, and those your joysticks and Admin
  Controls send. MESH asks an I-PAC, Brook x RPEG or GP2040-CE for its joystick's keys, and
  otherwise uses MAME's own, such as the arrow keys for player 1.
- Every key MAME names is read while you set up or test a panel, in Map Inputs to Controls, Map
  Lights to Controls, Check Panel's Press Test, Combo Trial or the Combo Editor.
- Keys are read while a MESH window is in front, and never while you type in a box. Mouse buttons
  are read while the pointer is over MESH, and with any program in front while Map Inputs to
  Controls, Map Lights to Controls, the Press Test or Set Trigger waits for a press.
- With **Read Button Presses Outside MESH** on in Settings > MESH > [Button
  Presses](#button-presses), your encoder's keys and every mouse's buttons are
  also read during a game that needs them. Another keyboard's keys still need MESH in front. Such a
  game is one where a control group reacts to presses, a combo is watched, or MESH reads a gun's
  trigger for Dolphin.

### Press Reactions

Some lines are kept even while you are on another page, so that you can find out afterwards why a
press lit nothing. They are in Export MESH Logs too.

**When a control group reacts to presses** (When Pressed, on Lighting > Settings > Lighting Groups),
they say:

- whether MESH reads the game's presses, or why not, such as LEDBlinky lighting the game
- which Input Maps, keys and controllers it reads
- how many lights on each board react, and why the others don't, such as a network board or a button
  the game doesn't use
- the first five presses that named a control, and the first five that didn't, with the reason
- as the game ends, how many presses were heard, named a control and reached a light.

**When a game has combos,** with Enable Combos and Combo Animations in Games on in [Lighting >
Settings](#combos), they say:

- how many combos MESH watches, up to 64, how many it left out past that, and for which players
- whether your panel's keys can't be heard with a game in front, as Read Button Presses Outside MESH
  is off
- each combo performed, by whom and how fast
- the first five that broke after two steps, and how, in the words of [Combo
  Trial](#122-the-timeline). A combo of two steps needs one
- as the game ends, how many were performed and how many broke.

## 22.6 Frontend Monitor

The Frontend Monitor shows every call your [frontend](#frontends) makes to MESH.
It records from when MESH starts. You can also see whether your frontend's pause screen sends Game
Pause and Game Unpause (16 and 17), and whether your marquee was sent each game. **Frontend ▸**
opens Settings > MESH > Frontend.

Each line has its time, who sent it, the call as it came, such as `3 sf2 MAME`, and what MESH did
with it. A call's time is when it came. If a call named no game, or a pause came with no game
running, the line tells you. The line above the list counts the calls, and the sources they came
from.

![The Frontend Monitor with a game launched, paused and closed.](manual/images/frontend-monitor.png)

**Show Log For** shows one source's lines.

| Source | What its lines are |
|---|---|
| A frontend, by its program's name | The calls it made |
| **A Script or Plug-in** | Calls to MESH's event port ([Frontend events](#273-frontend-events-ledblinky-style)) |
| **MESH** | Each game LEDBlinky didn't start for, and why. With Pass Frontend Events to LEDBlinky on, also each call it passed on to LEDBlinky |
| **RetroArch**, **PCSX2** | Each change in whether a game is paused, playing or not loaded, or the emulator doesn't answer |
| **PCSX2**, **Dolphin**, **Flycast** | When MESH starts and stops reading a lightgun game's memory, and why if it sends nothing for that game |
| **Steam** | A game your frontend started through Steam, with its number there, when it closed, and why MESH ended one that Steam isn't running |
| **Pixelcade Marquee** | Each marquee MESH sent, and Pixelcade's answer |
| **DOFLinx** | Where MESH found DOFLinx.INI, whether MESH shares with DOFLinx, each command and its answer, and which of them lights each MAME game |

- **Show Sources ▼** opens a box for each source, with how it reaches MESH, how many lines it has,
  when it was first and last heard, and its last line.
- **Export Log** saves the newest 5,000 lines. Export MESH Logs has the same file.

**More detail**

- A line can also say that a call waits for MESH's engines to start or for you to accept the
  licence, or is an animation left to LEDBlinky.
- MESH sends nothing for a game it reads from memory if another game holds the session, or if the
  emulator was running it before a launch that MESH takes by its title. In PCSX2 and Flycast, it
  also stays quiet if U-Shoot sends the game's outputs, and in Flycast if DemulShooter does. It
  waits another 10 seconds after that program stops the game.
- If a game stays lit after the program that started it closes, a line says so.
- If a game is launched while another program's game runs, its line shows whether it waits for that
  game to stop or is taken for the one already running.
- If DOFLinx was left on hold when MESH last closed, a line says that MESH took the hold up again.

## 22.7 Live Tests

Live Tests sends outputs and commands to your devices with no game running, and shows where each of
a game's outputs goes. It changes none of your settings. The simulated outputs and force feedback
tests need MESH to drive the device, on Settings > [Hardware Control](#21-hardware-control). The
aspect ratio tests and the Device Test Command Console don't.

### Event Mapping Audit

Pick a game, or leave it on the running one, and press **Audit**. Each row follows one of the game's
outputs.

| Column | What it shows |
|---|---|
| **Output** | What the game sends |
| **Event** | The [game event](#game-events) it becomes |
| **Hardware Commands** | What your peripherals are sent |
| **Lighting Tokens** | What your lights react to |
| **Status** | Whether it all works |

![An audit of one game's outputs.](manual/images/live-tests.png)

The Lighting block under them says which game colours the game uses, its own, a parent's or its
platform's default. It has each player's colours, how many lights are in play and which effects they
run. It says what each token does, and names one that no effect uses. While Native LED Control is
running, each gun's own light is there too. A gun with no effect that works shows as Gun Profile,
with the profile's name. A game with no output profile has nothing to audit.

### Simulated Outputs

These go through the same path as a game's own outputs. **Test Player** picks who they are for, with
All Players as the default. The line under the tests says what was sent to each player and where, or
why nothing was, such as a profile without that command.

| Test | What it does |
|---|---|
| **Device Test Command Console** | Sends one device the exact commands you type, with no game involved. As in the [Device Monitor](#224-device-monitor), an LED controller you connect again there gets its lights back |
| **Custom Output** | Sends an output by name, such as `P1_CtmRecoil` or `Credits`, if the running game's profile reads it. A value of 1 pulses a trigger, a number sets a value such as Ammo, and 0 clears it |
| **Rumble** | Buzzes a gun's rumble motor or a rumble pad |
| **Start Lamp** | Flashes the start button, if a light is on it |
| **Damage**, **Recoil**, **Reload** | Pulse those lightgun events |
| **Last Shot** | Fires the magazine's last round as a game does. With Empty Magazine Slide Hold on, a gun that can hold its slide open does so until you press Reload, or for 10 seconds at most. Some guns hold it for less |
| **4:3 Aspect**, **16:9 Aspect** | Set the gun to that shape of picture, for one left in the wrong mode |

**More detail on lightguns**

- **Between games,** with MESH Holds Lightguns Between Games off, a test takes the guns, waits until
  they are ready and releases them about ten seconds after the last one. **Test** on a gun's own
  light, on the Lighting tab, does the same. If MESH can't open the gun's port, that Test says
  whether another program has it or it can't be found.
- **If a running game holds the gun itself,** nothing is sent, and the test says so.
- **Which aspect ratio to pick.** 4:3 Aspect and 16:9 Aspect send the gun its profile's own command,
  on a USB HID gun too. The one to pick follows the game's picture and not your monitor's, so 4:3 is
  right for a 4:3 game on a widescreen. If a game has an aspect ratio in its profile, or its
  platform does, MESH sends it at each launch.
- **After an aspect ratio test,** the gun keeps that ratio until a game sends its own. With MESH
  Holds Lightguns Between Games off, it goes back to Aspect Ratio After a Lightgun Game as the test
  ends, if that setting is on.

### Force feedback tests

| Device | Tests |
|---|---|
| **Wheels and force joysticks** | Turn Left, Turn Right, Wheel Sweep, Auto-Centre, Damper, Friction, Collision and Gear Change |
| **Rumble devices**, which are gamepads, pedals and guns | Shake, Held Rumble and Surface Rumble |

- **Wheel Sweep** turns left, right and back to centre, so one press checks the steering from end to
  end. Please keep your hands off the wheel.
- **Damper and Friction** are felt by turning the wheel while they run. For **Auto-Centre**, turn it
  and take your hands off, and it should pull back.
- **A device that only rumbles** can't play the wheel tests, and the line under the tests says so.
- **Each test** stops by itself. **Stop All** stops them at once, on the Test Player's devices. A
  force the running game is holding stays off until the game next changes it.

With MESH Holds Force Feedback Devices Between Games off, a test takes the devices it needs, starts
once they are open, and releases them about ten seconds after the last test. A game that starts ends
the test.

### Developer Tools

The State Output Simulator plays a scripted game at MESH, with no game running. It is in the `Tools`
folder in MESH's folder, which is inside `MESH.app` on macOS. Its guide is beside it, as
`state-output-simulator-guide.txt`, and covers the scenarios and the command line. **Open Tools
Folder** takes you to both.

---

# 23. The Help tab

**Mode: Basic and Advanced.** MSOP Guides is Advanced only.

The Help tab is where you read about MESH, open its manuals and see what changed in each version.
You add a supporter or Commercial key here too.

| Page | What it has |
|---|---|
| [About](#231-about) | Your version of MESH, how to get help, keys, credits and the licence |
| [Guides](#232-guides) | A short guide to each part of MESH |
| [Manuals](#233-manuals) | This manual and four others, to read or print |
| [MSOP Guides](#234-msop-guides) | Technical guides for building on MSOP |
| [Changelog](#235-changelog) | What changed in each release |

Each page but Manuals lists its topics on the left, under **Sections**.

**To open this manual at the right place,** press **Offline Manual** on the tab row. It opens the
chapter for the topic you are reading in your browser, from the copy MESH keeps, so it needs no
internet. A topic with no chapter of its own, such as Credits, opens the front page.
**Online Manual** does the same with the newest copy on GitHub.

**To search,** press the magnifying glass and type two letters or more. Help goes to the first place
that has them, marks the words, and dims the parts of each topic that don't. Clear the box to see
everything again. The search doesn't cover Manuals, and covers MSOP Guides in Advanced only.

## 23.1 About

These topics say what MESH is, how to start with it and who made it.

| Topic | What it has |
|---|---|
| **About** | Your version, the developer's links, and Support MESH |
| **How It Works** | A short account of how [outputs](#outputs) reach your hardware, and when to keep another program you use. [How everything maps, end to end](#25-how-everything-maps-end-to-end) has it in full |
| **Getting Started** | The steps of a first setup ([Quick Setup](#1-quick-setup)) |
| **Supporter Edition** | What a supporter key adds and how to get one, with the same key buttons as Support MESH and one that opens the settings for supporters ([The Supporter Edition](#24-the-supporter-edition)) |
| **Credits** | Everyone MESH thanks, and the open-source parts it is built with |
| **Licence** | The MESH End-User Licence in full |
| **Disclaimer** | What MESH does and doesn't promise, and what to look after with your hardware |

### Your version of MESH

The top of the first topic has MESH's version, its release date and the source it was built from.
The line under it describes your copy, such as Windows x64 · Native · Portable.

| Word | What it means |
|---|---|
| **Native** | The build every release has |
| **Test Build** | A build made for testing |
| **Portable**, **Standard** | Where your settings are, with MESH or in your user profile ([Storage modes](#294-storage-modes)) |

**Developer**, below it, names who made MESH and has buttons for MESH's **Discord** server, where
you can ask a question, for MESH's Showcase Reel on **YouTube**, and for the **GitHub** pages of
MESH and the [MSOP Plugin](#msop-plugin). A short tour of MESH and what it needs is
at the end of the topic.

### Support MESH

- **Donate / Tip** opens the MESH developer's Ko-fi page, as on the tray icon's menu.
- **Add Supporter Key** adds the key you are emailed for supporting MESH. The [Supporter
  Edition](#242-how-to-get-it) chapter says how. MESH then thanks you by name,
  unless you asked it not to, with your supporter number, your tier, your marks and the date you
  first supported MESH.
- **Play Supporter Special** plays a light show across your cabinet. It is greyed, with a gold lock,
  until you add a supporter key.
- **MESH Licensees** opens the page of each seller and distributor licensed to carry MESH. Their
  names are above the button, read from that page as you open Help. With no internet, it says it
  couldn't read the list. The Setup Wizard's last page has the same list and button.
- **Copy Email Address** copies MESH's support address, which is for anyone who paid for MESH.

It also gives the terms MESH is shared under.

### A Commercial key

A Commercial key comes with a MESH Commercial Licence. It is only for MESH supplied by a licensed
distributor, such as an arcade cabinet builder, a paid installer or an arcade venue.

**To add one,** copy the key from its email, press **Add Commercial Key**, then **Paste Key**. If
you have the key as a file, press **Open Key File**. MESH names the licence and asks before it keeps
the key. It has to be added by the last day of its licence year, and then it stays. **Remove
Commercial Key** takes it out, after asking.

MESH is then the **Commercial Edition**. Its title, footer, About, and Starting Up and Shutting Down
screens say so, and About says who the copy is licensed to, and for which product. MESH's mark and
colours don't change.

- **If you have a supporter key too,** MESH is the Supporter Edition, and About shows both.
- **When a venue's licence year ends,** About gives the date, and Health Checks shows a warning with
  a button to About. MESH keeps running and turns nothing off. A cabinet builder's or an installer's
  key shows nothing, as the cabinets they sold or set up keep their copies.

### Credits and the licence

**Credits** thanks the private beta testers, the suppliers and the projects MESH builds on, such as
the research into arcade drive boards behind its racing force feedback. Its **Supporters** list
names those who asked to be listed, by tier, with a star for the Original Crew. MESH gets the newest
list with its updates. The suppliers have a row of their own. Click one to open its website, if it
has one.

**View Full Third-Party Notices** opens the notices for MESH's open-source parts. They are in the
`Licences` folder of MESH's settings folder, with the licence and the MESH Contributor and Data
Terms ([Where the data lives](#292-where-the-data-lives)).

## 23.2 Guides

![Help > Guides on Using MESH.](manual/images/help-guides.png)

| Guide | What it covers |
|---|---|
| **MESH App** | Where to find first setup, release channels, updates, the tray menu and MESH's own words in this manual |
| **Control Panel** | The steps of [Set Up Panel](#10-set-up-panel), then [Combo Trial](#12-combo-trial) |
| **Peripherals** | Setting up each player, looking after a solenoid, Sinden lightguns, and keeping another program on your [peripherals](#peripheral) |
| **Lighting** | From adding your [LED controllers](#led-controller) to game colours, effects and animations. Then Pixelcade, DOFLinx, DOF's outputs and [LEDBlinky](#ledblinky-2) |
| **Frontend** | Setting up each [frontend](#frontends) MESH knows, and what each event does ([Frontend events](#273-frontend-events-ledblinky-style)) |
| **Command Lines** | The two kinds of command, the exit codes and where the full list is ([The command line](#27-the-command-line)) |

## 23.3 Manuals

Each manual is a PDF, with **Open Light** and **Open Dark** for light or dark pages.

| Manual | What it covers |
|---|---|
| **User Manual** | This manual. **Open in Browser** opens it as web pages, with a switch between light and dark at the top of each. The Hooker Program Compatibility Matrix is among them |
| **Basic Mode** | Which controls Basic hides on each page |
| **Command Line** | Everything MESH can do from a script, a frontend or a terminal |
| **[Hooker Program Compatibility Matrix](HOOKER-COMPATIBILITY-MATRIX.md)** | The commands an INI file can hold, and which [hooker programs](#hooker-program) run them |
| **Roadmap** | What is planned for MESH next |

Each one names the version of MESH it is for, its date and the commit it was made from. If any were
corrected after that version came out, a line at the top of the page shows the date ([Corrected
manuals](#corrected-manuals)).

**Open Folder** opens the `Docs` folder in MESH's settings folder. The PDFs are in `Manual`, and the
web pages are in `Wiki`, where `MESH Wiki.html` is the front page. MESH comes with them in a `Docs`
folder of its own, gets new ones with each update, and puts back any that are missing as it starts.
If one is still missing, opening it says so, and [Health
Checks](#221-health-checks) lists it.

## 23.4 MSOP Guides

**Advanced only.** These are the full technical guides for building on MSOP, which are Games
Database, Database Compiler, Hooker Compiler and MAME Plugin.

## 23.5 Changelog

Changelog has the history of MESH, the Database Compiler, and the MSOP Plugin's Stable and Beta
channels. Each opens on its latest release. **Show Previous Versions** lists the ones before, if
there are any.

- **Manual Download** opens a release's own download in your browser, if it has one.
- The Database Compiler's and the plugin's releases list the database releases that came with them.

MESH gets the history with its updates. If there is none yet, the page says so. Press **Fetch
Updates** in the footer to get it ([Staying
current](#291-staying-current)).

---

# 24. The Supporter Edition

**Mode: Basic and Advanced.**

The Supporter Edition is MESH with a supporter key added. The key is the MESH developer's thanks to
those who tip to support MESH. Tips fund MESH's development, paying for the hardware and tools it is
built and tested with, and keep MESH free for personal use.

**You don't need a supporter key to use MESH.** Every feature works the same in every edition. A
supporter key adds the extras below.

| Edition | What it is |
|---|---|
| **Standard Edition** | MESH with no key. The footer says which edition you have |
| **Supporter Edition** | MESH with a supporter key |
| **Commercial Edition** | MESH with a Commercial key, for a seller who builds it into a product, an installer who sets it up or a venue that runs it, under a MESH Commercial Licence ([A Commercial key](#a-commercial-key)) |

The Commercial Edition keeps MESH's own mark and colours, and About says who the copy is licensed
to. It has no gold, thank-you or Supporter Special. With both keys, MESH is the Supporter Edition,
and About shows both.

A tip buys nothing, and a supporter key is the thank-you for it. A supporter key changes nothing in
MESH's licence for personal use.

## 24.1 How it differs from the Standard Edition

**Your name in MESH**

- Help > About thanks you by name, or by number if you ask to stay unnamed. It shows your supporter
  number, your tier, the date you first supported MESH, and the Original Crew and Supplier marks if
  your key has them.
- Starting Up shows MESH's mark, welcomes you back and thanks you for your support. Shutting Down
  shows the mark and thanks you again. Both use your name if your key has one.
- Credits in Help > About names you in every copy of MESH, if you ask to be listed. You are under
  your tier, the Original Crew or the suppliers.

**A gold look**

- MESH's mark is gold in its title bar, taskbar, tray, footer and Help > About, and Home has a gold
  banner. On macOS, its menu bar icon stays black or white, to suit the menu bar.
- MESH's title and About say Supporter Edition, and the footer says it in gold that shimmers every
  few seconds.

![The gold banner of the Supporter Edition.](manual/images/supporter-banner.png)

**On your cabinet**

- **Supporter Special** is a light show for your cabinet's lights, and joins your lighting
  animations. **Play Supporter Special** in Help > About plays it, and it plays as you first add
  your key.
- A Pixelcade marquee that MESH drives scrolls MESH SUPPORTER EDITION every five minutes during your
  frontend's screensaver. For that, set **In the Screensaver** to Attract Playlist or Clock, as it
  is Blank by default ([What the Marquee Shows](#what-the-marquee-shows)).

Home also stops asking whether you would like to support MESH, as it does with a Commercial key.

### Settings for supporters

These are on Settings > MESH > Application. With your first key, the accent and the logo turn gold,
and the logo plays a random animation. [The Supporter Edition's own
settings](#the-supporter-editions-own-settings) has every choice.

| Setting | What it does |
|---|---|
| **Accent Colour** | Sets one of seven colours for a selected row, a chosen option's dot and a tick |
| **Logo Theme** | Makes MESH's mark and banner gold or RGB |
| **Logo Animation** | Plays one of thirteen animations on MESH's mark, as MESH opens, every 30 seconds and as you point at it |
| **Supporter Name** | Picks whether MESH thanks you by your alias or your name, if your key has both |

If you remove your key, MESH keeps what you chose here for when you add one again.

## 24.2 How to get it

1. Press **Donate / Tip** in Help > About or on the tray icon's menu, and tip on the MESH
   developer's Ko-fi page.
2. The MESH developer emails you your supporter key, with its file attached.
3. [Add your key](#add-your-key) to MESH.

Your tips add up to your tier. When you reach a higher one, you are sent a new key.

| Tier | Your tips in all |
|---|---|
| **Gold** | From your first tip |
| **Platinum** | A$50 (about US$35) |
| **Diamond** | A$100 (about US$70) |

### Add your key

1. Press **Add Supporter Key** in Help > About, on Supporter Edition or under Support MESH.
2. Copy the key from the email and press **Paste Key**, or press **Open Key File** and pick the
   `.meshkey` file attached to it.
3. MESH shows who the key belongs to. Say yes to keep it.

**In the Setup Wizard,** you can add it on the first page. Copy the key, then press **Paste
Supporter Key**, or press **Open Key File**. The last step, Support MESH, has **Add Supporter Key**
too.

After that:

- **To swap in a newer key,** press **Change Supporter Key**, which is there once you have one. MESH
  asks first, and refuses an older key of your own.
- **To remove it,** press the red bin beside it. MESH asks first, and is then the Standard Edition
  again, or the Commercial Edition if you have a Commercial key.
- **On another cabinet,** add the key again, as a Settings Bundle leaves it out.

MESH checks the key as it starts, with no internet needed. The key is kept through every update, as
`supporter.meshkey` in the `Settings` folder of [MESH's settings
folder](#292-where-the-data-lives).

If MESH can't accept a key, it tells you why and what to do. The key may have been changed since it
was made, withdrawn, or made for another version of MESH. It may also need replacing, if MESH no
longer uses the signing key that made it.

A supporter key is for the person it names. By MESH's licence, one can be withdrawn if it was shared
or altered, or if its payment was later charged back.

---

# 25. How everything maps, end to end

This chapter follows an output from a game to the recoil, rumble or light it sets off, and names the
file behind each step. You don't need it to use MESH. It is for you if you want to read or edit
MESH's data by hand, or to know why a remapped button lights as it does. Each file also has a page
in MESH, linked at its step.

## 25.1 The sequence of mappings

Every output a game sends goes through the same five steps, in the same order.

| Step | What happens | An example |
|---|---|---|
| 1 | The game sends an output | `MSOP_P1_Recoil = 1` |
| 2 | MESH reads it once, wherever it arrives | Port 8004, the MSOP Plugin's by default |
| 3 | The game's output profile says which game event it is | `P1_Recoil` |
| 4 | The game event says what it sets off | `Recoil_Trigger` for the guns, `LED_Recoil` for the lights |
| 5 | Each device and light answers in its own way | The gun kicks and a light flashes |

**1. The game sends an output.** It comes from the [MSOP Plugin](#msop-plugin),
MAME itself, another emulator, or a program such as OutputBlaster, DemulShooter or U-Shoot.

**2. MESH reads it.** Outputs arrive from the plugin on `127.0.0.1:8004`, over the network on port
8000, or as Windows messages. You can change the plugin's port, 8004, with **MSOP Ingest Port** on
Settings > [Hardware Control](#212-output-routing). Some lightgun games send nothing,
so MESH reads their memory and makes the outputs itself ([below](#games-mesh-reads-from-memory)).
The Game Monitor on [Home](#game-monitor) names the output profile the game is
using, and why.

**3. The output profile says what it means.** It turns the output's name into one of MESH's [game
events](#game-events). You edit it on Games > [Output
Profiles](#84-output-profiles). If the profile leaves an output unset, or the game has
no profile, MESH can still know it by name from the [Fallback
Aliases](#85-fallback-aliases).

**4. The game event says what it sets off.** Games > [Game Events](#83-game-events)
says whether it is a Trigger or a Value, and which commands it sends.

**5. Each kind of hardware answers in its own way.**

| Hardware | What decides its answer |
|---|---|
| Guns, wheels and other devices | Each player's device profile, edited in the [Peripheral Models](#143-peripheral-models) window. It turns the command into what that device expects, sent over its own connection |
| Lights | The effects on Lighting > [Effect Stacks](#17-effect-stacks). Every light with an effect for that command reacts. Lighting > [LED Controllers](#16-led-controllers) says which channel of the board each light is on |
| [Hooker programs](#hooker-program) | The INI files MESH writes for them, with the same meanings in each program's own format ([Hardware Control](#21-hardware-control)). What a program on port 8000 gets depends on MAME's output mode ([Each MAME's settings](#each-mames-settings)) |

**Game colours** take a path of their own. [Game Controls & Colours](#11-game-controls--colours)
gives each of the game's controls its colour, and Control Panel > [Panel
Layout](#91-panel-layout) says which light is under which button.

**More detail**

- The lights read the fallback aliases for any output a profile leaves unset, with one exception
  that section names. The guns read them for a game with no output profile, and for a gun that the
  game's profile leaves alone.
- If MAME sends an output of its own for something the MSOP Plugin also sends, MESH ignores MAME's
  while it hears the plugin, so one shot gives one recoil. Without the plugin, MAME's counts. The
  INI files MESH writes for a hooker program switch MAME's off.

### Games MESH reads from memory

MESH makes these games' outputs, such as `GunRecoil_P1` and `P1_Ammo`, from what it reads in the
emulator's memory. Each game has a file that says where to look. From step 3 on, they are like any
other.

| Games | The file for each game is in |
|---|---|
| The PlayStation 2 lightgun games MESH lists, and PCSX2x6's arcade games ([PCSX2](#lightgun-outputs-on-pcsx2)) | `memoryoutputs\PCSX2` |
| The Wii lightgun games MESH lists, on Windows and Linux ([Dolphin](#lightgun-outputs-on-dolphin)) | `memoryoutputs\Dolphin` |
| The Naomi lightgun games MESH lists, on Windows and Linux ([Flycast](#lightgun-outputs-on-flycast)) | `memoryoutputs\Flycast` |

**The number in an output's name** is the player's own number on Flycast. On PCSX2 it is the USB
port of the player's gun, and on Dolphin the Wii Remote's number. If that isn't the player's own
number, [Player Seats](#player-seats-and-gauge-max) in the game's output profile
gives the outputs to the right player. A file of your own with two players on one port isn't used,
and Health Checks names it.

## 25.2 The five layers

Each layer answers one question. Each is a file, or a set of them, that you can open. The paths are
inside MESH's Official and User folders.

| Layer | File | The question it answers | Its page |
|---|---|---|---|
| 1. Output profile | `outputs/<platform>/<rom>.json`, or in `outputs/MAME/MSOP` for the MSOP Plugin's | What does this game's output mean? | Games > Output Profiles |
| 2. Game events | `events/game_events.json` | Is this event a Trigger or a Value, and which commands does it send? | Games > Game Events |
| 3. Fallback aliases | `events/output_fallback_aliases.json` | Is the output known by its name, if the profile leaves it unset or the game has none? | Games > Fallback Aliases |
| 4a. Device profile | `peripherals/<type>/<device>.json` | What does this device want for that command? | The Peripheral Models window |
| 4b. Lights | Each LED controller's channels, and the [effect stacks](#effect-stack) | Which lights react to that command, and how? | Lighting > LED Controllers and Effect Stacks |

### Across every layer

**Official and User.** MESH's own files are in the Official folder, and yours are in the User
folder. Yours win, and an update never overwrites them ([Where the data
lives](#292-where-the-data-lives)). The one exception is your compiled
fallback aliases, which MESH compiles again if an update brings newer ones.

| Data | How yours and MESH's go together |
|---|---|
| A profile or an effect | Your copy is used whole, in place of MESH's of the same name |
| Game events | Your changes are laid over MESH's file |
| Game colours | They are merged game by game |

**Triggers and Values.** A Trigger fires as its output turns to 1, or to any other number but 0. A
Value fires each time its number changes, and `%s%` in its command becomes the number.

**One entry for every player.** An entry that begins with `PX_`, such as `PX_Recoil`, stands for
`P1_` to `P4_`. One that begins with `Global_`, such as the credits, belongs to the whole cabinet,
and every player's lights read it.

**More detail**

- **A device profile's kind** comes from its `Device_Type` and not from its folder, so one you put
  anywhere in `User\peripherals\` loads. With no `Device_Type`, it is read as a lightgun.
- **A Value's command can have sections,** split by `|`, so that the number picks the command. An
  empty section sends nothing. If several devices answer one event, their sections are merged so
  that each player still gets their own command.
- **A Sinden's click on an empty magazine** is a command of its own, `Empty_Magazine_Trigger`. MESH
  sends it once, as the ammo falls from 1 to 0.
- **How a command is sent** depends on the device's profile. The same command can be a serial write,
  a HID report or a TCP message, and an output profile never needs to know.
- **`Connection_Open` and `Connection_Close`** are sent as MESH takes a device at a game's start and
  releases it at the end. If [Confirm Connection at Game Start and
  End](#device-behaviour) is on, MESH makes each gun rumble and recoil then.
- **A recoil or rumble in `Connection_Open`** is taken out before it is sent, as only that setting
  may move a gun then. It is any part that is the same as the profile's `Recoil_Trigger` or
  `Rumble_Trigger`, on its own or among others split by spaces. MESH sends the command whole if it
  is written as raw bytes, has sections, or is nothing but the recoil, as a RetroShooter MX24's is.
- **Optional commands,** such as `Slide_Hold`, are for features only some devices have, such as
  Empty Magazine Slide Hold.

### Inside an output profile

An output profile has two blocks.

- **`Outputs`** gives each output its game event, as in `"Outputs": { "Player1_Gun_Recoil":
  "P1_Recoil" }`.
- **`Settings`** holds the Game Start Settings, Player Seats and Gauge Max you see on Games >
  [Output Profiles](#game-start-settings), where each is described.

| Key | Its values in the file | If it is blank |
|---|---|---|
| `Aspect_Ratio` | `4:3`, `16:9` or `Unchanged` | The platform's row |
| `Input_Mode` | `Joystick`, `Keyboard_Mouse` or `Unchanged` | The platform's row |
| `Gun_Off_Screen` | `Disable`, `Button`, `Normal_Shot`, `Left_Corner` or `Unchanged` | The platform's row |
| `Hold_Devices` | `Always`, `Lightguns`, `Wheels` or `None` | With Outputs |
| `LED_Auto` | `Start`, `Never`, or a list such as `Start, Reload` | `Start` |
| `Recoil_While_Held` | `Repeat`, or a number of milliseconds such as `120` | One recoil each time the output turns on |
| `Player_Seats` | A list such as `P2=None, P4=P2` | Each player in the seat of their own number |
| `Gauge_Max` | A list such as `Ammo=6, GaugeLamp=24`, from `Ammo`, `Clip`, `Life`, `Gauge` and `GaugeLamp` | Each gauge learns the game's top as you play |

**More detail**

- The platform's row is in Game Start Settings by Platform, on [Peripherals >
  Settings](#device-behaviour). `Unchanged` sends nothing.
- For the first three, [your settings for the game](#your-settings-for-this-game)
  come first, then the profile, then the platform's row.
- `Gun_Off_Screen` sends each gun its profile's `Offscreen_Disable`, `Offscreen_Button`,
  `Offscreen_Normal_Shot` or `Offscreen_Left_Corner` command, after MESH takes it.
- Each of MESH's own profiles has all eight keys. One that is blank or `false` isn't set.
- A key that begins with `_`, such as `_source`, is a note, and is never read. Nor is anything else
  in the file. Health Checks, the Event Mapping Audit and the INI compile's summary log each say
  what was left unread.
- The INI files MESH writes for a hooker program don't have `Recoil_While_Held`. So a held recoil
  isn't repeated by those programs, or by MESH while it runs a game from one of those files.

## 25.3 A worked trace

1. The game sends `MSOP_P1_Recoil = 1`.
2. Its output profile maps that to `P1_Recoil`.
3. Game Events says that is a Trigger that sends `Recoil_Trigger` and `LED_Recoil`.
4. MESH looks up `Recoil_Trigger` in player 1's device profile. It is `F0.2.0.` for a GUN4IR over
   serial and `1A` for a Sinden over TCP.
5. MESH sends it, once the gun's shortest gap since its last command has passed.
6. Every light with an effect for `LED_Recoil` flashes.

## 25.4 Control remaps

If you have remapped a game's controls in MAME or RetroArch, MESH follows the remap, so each colour
is on the button that now plays that control. It knows which button is which from your [Panel
Layout](#91-panel-layout).

**Follow MAME's Control Remaps** and **Follow RetroArch's Control Remaps** turn each on, on
[Lighting > Settings](#18-lighting-settings). The Emulators tab shows [what each has
found](#control-remap-following).

The rest of this section is the full detail of how MESH reads a remap. You need it only if a button
lights where you don't expect.

### MAME remaps

MESH reads the same files MAME reads, in the same order, so the buttons that light are the ones MAME
presses a control from.

| Order | File | What it gives |
|---|---|---|
| 1 | `mame.ini`, then the game's own ini files | The folders and options for the rest |
| 2 | The controller file they name in `ctrlr` | Bindings for every game, or for some |
| 3 | `default.cfg` | The bindings you made for every game |
| 4 | The game's own cfg file | The bindings you made in that game |

**Which binding wins.** One made for a single game wins over `default.cfg`'s, even one in a
controller file. `default.cfg`'s wins over a controller file's bindings for every game. Otherwise a
later one replaces an earlier one, even if it moves the control to another player's stick or to
nothing.

**If nothing binds a control,** it is where MAME's own defaults put it ([MAME's own
defaults](#mames-own-defaults)).

**Every binding counts.** A control bound to several keys or stick buttons, as Ctrl or A or Q in
MAME's Input Assignments, lights each of them.

**More detail**

- If you have more than one MAME, MESH uses the bindings of the one with a cfg file for the game. If
  none has one, it uses the first with any bindings.
- A binding made for a single game is one with a port tag in MAME's file.
- MESH looks for a controller file in every `ctrlrpath` folder. It uses only the sections MAME
  applies to the game, so a section for `neogeo` moves the buttons of every Neo Geo game and no
  other.
- A controller file's remap table, which swaps one key or stick button for another in MAME's
  defaults, is followed too.
- Asteroids, Asteroids Deluxe and their clones have keys of their own for Fire, Thrust and Hyper
  Space or Shields. In MAME, only a binding made for the game moves those, so the same is true of
  their colours. Turning is on the stick, so a button you bind it to takes no colour.
- Game buttons 1 to 16 follow, which are the eight main buttons and any more you declare in Misc
  Buttons. On an XInput gamepad, A, B, X, Y, LB, RB and the two triggers follow, as those are the
  same on every one. The stick clicks do too, if your panel has Buttons 9 and 10. With an Input Map
  you made by pressing the buttons, every button you mapped does.

#### The ini files

MESH finds each ini file along the `inipath` that `mame.ini` sets. A later kind replaces an earlier
one. After `mame.ini` they are the ones for the game's driver source file, for its parent or BIOS,
and for the game itself. So a `ctrlr`, `cfg_directory`, `ctrlrpath`, `joystickprovider` or
`multikeyboard` set for one game counts for that game alone.

| MAME version | If another folder on the `inipath` has a second copy of a file |
|---|---|
| 0.288 and later | The first copy keeps what it sets, and the later one sets only what the first leaves unset |
| Before 0.288 | Only the first copy is read. The first `mame.ini` along the `inipath` is also read before the game's ini files, and an option in it replaces the one your `mame.ini` set |

- **Not read.** MESH doesn't know a game's orientation, screen or system type, so it leaves out
  MAME's vertical, horizontal and screen-type ini files. For MAME 0.252 and earlier, it also leaves
  out the arcade, console, computer and othersys ones.
- **On Linux and macOS,** the `inipath` begins with the `mame` folder in your home folder, as MAME's
  does. That is `$HOME/.mame`. On macOS, `Library/Application Support/mame` comes first.
- **Variables in a path** work as they do in MAME. They are `%VAR%` on Windows, and `~`, `$VAR` and
  `${VAR}` elsewhere.

#### RetroBat

RetroBat starts MAME with folders and settings of its own, which no ini file can change. For a
RetroBat MAME, MESH reads these folders and no others.

| Files | RetroBat's folder |
|---|---|
| `mame.ini` and the game's ini files | `bios\mame\ini` |
| cfg files | `saves\mame\cfg`, or `saves\mame\cfg64` with Separate CFG Folder From Libretro on |
| Controller files | `saves\mame\ctrlr` |

RetroBat's `emulatorLauncher.cfg` says where `bios` and `saves` are, and the folder with the
settings RetroBat starts MAME with. They are in your RetroBat folder unless you moved them.

MESH also reads the MAME settings you pick in RetroBat, for all of MAME and for one game. It reads
them each time it checks your MAME, which is as it starts and as you change MAME's settings in MESH.

| RetroBat setting | What it does |
|---|---|
| **Controller** | Sets the joystick provider. It is winhybrid if you pick none |
| **Ignore INI File** | At Yes, MAME reads no ini file at all |
| **Controller Profile** | Names the controller file MAME reads, if it is in `saves\mame\ctrlr`. **Game Specific** uses the one named after the game. **RetroBat Auto** is the default |

**With RetroBat Auto,** RetroBat writes a controller file of its own if it finds a gamepad or a
lightgun as a game starts. It then leaves out the controls in `default.cfg` and the game's cfg file
while the game runs. MESH reads that file as RetroBat last wrote it, and leaves those controls out
too.

MESH reads the cfg files' controls as MAME does in either of these cases.

- Autoconfigure Controllers is off.
- One player's Input Mode is Keyboard, none is XInput or DirectInput, no XInput gamepad is connected
  and Enable Gun is off. MESH can't see a lightgun, so with Enable Gun on it reads RetroBat's file.

#### What a button number means

MAME's files give each joystick button a number. What that number means depends on the player's
device, which their **Input Mode** on [Panel Layout](#91-panel-layout) says.

| The player's device | How MESH reads MAME's number |
|---|---|
| An Input Map you made by pressing each button | Through the map, whatever the gamepad. Each press keeps the number MAME gives that button |
| A DirectInput [encoder](#encoder) | As the encoder's own button number |
| An XInput gamepad or board | As the gamepad's fixed letter |
| A gamepad SDL takes for a PlayStation 4 or 5 one, such as a GP2040-CE in PS4 mode | In the order Square, Cross, Circle, Triangle, L1, R1, L2, R2. Each is where the Xbox letter it stands for would be |
| A Nintendo gamepad, under MAME's SDL providers | With A and B swapped, and X and Y swapped, as SDL 2 does by default. Diagnostics says so |
| An Xbox gamepad on Linux or macOS | As an XInput gamepad, in the order A, B, X, Y, LB, RB and the stick clicks |
| A keyboard encoder | By the key. A joystick number belongs to another device |

**Auto,** in Input Mode, works the device out from the player's [Input
Map](#input-map), then their board, then that MAME's own key bindings and
`mame.ini`.

If a button lights in the wrong place, press each one in Map Inputs to Controls. MESH then uses the
numbers it read from those presses.

**More detail on presses**

- Each press keeps the number for MAME's joystick providers, apart from `macjoy`. It keeps
  `macgame`'s for an Xbox gamepad alone. On Windows, MESH reads it from the gamepad itself if SDL
  numbers it differently.
- If you hold a second button while you press one on such a gamepad, MESH asks for it again. It
  keeps the gamepad's type with the map.
- If MESH can't know MAME's number for one of a player's buttons, it reads all of theirs the usual
  way, and Diagnostics says why. That can be a map made before MESH kept these numbers, a gamepad
  MAME's XInput doesn't see, or one of MAME's own macOS providers. Map an old one again.
- MAME's `macgame` numbers an Xbox gamepad's A, B, X, Y, LB, RB and stick clicks as `sdlgame` does,
  so MESH reads those.
- On Linux and macOS, an Xbox gamepad you mapped before you set a MAME in MESH keeps SDL's own
  numbers. Map it again.

#### MAME's joystick provider and SDL gamepads

SDL is a library that reads gamepads, and MAME can use it. It reads some of them with drivers of its
own, such as an Xbox gamepad through Windows' GameInput, or one through its HIDAPI drivers. Their
buttons then have other numbers. MESH follows those numbers in Map Inputs to Controls, the standard
layout check and the gamepad's lights.

| `joystickprovider` | What MESH does |
|---|---|
| `sdljoy` | Every gamepad has SDL's own button numbers. MESH reads a player on Auto, and the presses in Map Inputs to Controls, by those. Input Mode for that MAME says DirectInput |
| `dinput`, `winhybrid` or `auto`, on Windows, for a player in DirectInput mode | A Switch Pro, GameCube, 8BitDo, Steam or other gamepad that SDL reads through HIDAPI has the number DirectInput gives each button |

**If you change `joystickprovider` from `sdljoy`,** a map keeps the old numbers, so press the
gamepad's buttons again in Map Inputs to Controls.

**A map you saved earlier** takes the new numbers once you open it in Map Inputs to Controls or
Check Rewiring and press Accept.

**More detail**

- In DirectInput mode, PS4, PS5, Xbox and all other gamepads keep the places they were given as you
  pressed them.
- Under `sdljoy`, if MESH can't read the number of one of a gamepad's buttons, each of that
  gamepad's buttons keeps the place its label gives. That happens off Windows with a gamepad SDL 2
  has no HIDAPI driver for. A trigger MAME reads as an axis does the same.
- In DirectInput mode, if MESH couldn't read one button's number as you pressed it, that gamepad's
  buttons keep the places you pressed them for. If the player's gamepads are read in a PlayStation
  gamepad's order, they keep the places their labels give.
- RetroArch reads such a gamepad by its labels, and an XInput one too under `sdljoy`. If MAME reads
  a player's buttons on the standard layout and RetroArch doesn't, Standard Layout lists that player
  with the buttons RetroArch reads out of place. You can then set RetroArch's binds or a core remap
  to suit, or keep them as they are wired. MESH needs to know a RetroArch folder for this.
- MESH uses the numbers of a MAME built with SDL 2. One built with SDL 3 gives other numbers to a
  Nintendo gamepad, an Xbox gamepad through GameInput and any gamepad SDL 2 has no HIDAPI driver
  for.

#### MAME's own defaults

A button that no file binds lights where MAME's defaults put it. Each game button is on the
gamepad's button of the same number.

| Device | Buttons 1 to 6 | The rest |
|---|---|---|
| An XInput gamepad | A, B, X, Y, LB, RB. So Button 1 lights A, not X | Buttons 7 and 8 are the stick clicks |
| An XInput arcade stick | A, B, X, Y, LT, RT | Buttons 7 and 8 are LB and RB |

- The stick clicks light Buttons 9 and 10 where your panel has them. Otherwise they keep their own
  buttons, unless something else in the game is on those, such as Button 5 on LB.
- MESH uses these only if it knows the player has an XInput gamepad. It knows that from their Input
  Mode, which an Xbox gamepad's Input Map sets on Linux and macOS, or from a gamepad plugged in for
  them. Otherwise each button stays in its standard place.

#### Pedals

MAME also works each pedal in a game from a button, so you can drive with no pedals. MESH lights
that button in the pedal's colour, and names it for what the pedal does, such as Accelerate or
Brake.

| The player's device | Pedal 1 | Pedal 2 | Pedal 3 |
|---|---|---|---|
| A keyboard encoder, or a gamepad or board in DirectInput | Button 1 | Button 2 | Button 3 |
| An XInput gamepad or board | RT, which is Button 6 | LT, which is Button 8 | A, which is Button 4 |
| A gamepad in the PlayStation order | Button 1 | Button 4 | Button 5 |
| An XInput arcade stick | None | None | A, which is Button 4 |

- **If the game has that button too,** the button keeps its own colour and shows both names, such as
  Shift / Accelerate. The spoken tour reads that as Shift and Accelerate.
- **An XInput arcade stick** may have no button for the first two pedals in MAME 0.289, so MESH
  lights none for them.
- **An XInput gamepad with `joystickprovider` set to `sdljoy`** has its pedals on A, B and X, which
  are Buttons 4, 5 and 1. With `dinput`, the triggers work the first two as well.
- **A pedal with a light of its own** takes the pedal's colour as well.
- **In RetroArch,** pedals are on the same buttons as in DirectInput, and a core remap moves them.
- **A few games give a pedal or a button only a key,** such as the pedal in Grand Champion and the
  gears in F1 Exhaust Note. On a keyboard encoder it is on the button with that key. On a gamepad,
  or in RetroArch, no button works it, so none lights. An XInput trigger still works its pedal.
  Where the key is another player's, as for Shift Down in Super Monaco GP, MESH doesn't light its
  button.
- **With Follow MAME's Control Remaps off,** or on a gamepad MESH isn't sure of, each pedal is on
  the button of its number, such as pedal 1 on Button 1.
- **A pedal you remap in MAME's menus** isn't followed. Its colour stays on the button in the table.
- **In other emulators,** such as Supermodel, MESH doesn't know which button works a pedal, so none
  is lit for one.

#### Keys, and other players' controls

- **A control bound to another player's stick or key** moves onto that player's panel. In a
  one-player game played across the panel, player 1's buttons bound to player 2's stick light player
  2's buttons. If that panel doesn't have the button, as with one encoder shared by two players,
  nothing moves.
- **Stick 2 is player 2's panel,** read by player 2's Input Mode. A key is the button that sends it,
  where that player's panel is a keyboard encoder too.
- **Your panel's keys** come from your presses in Map Inputs to Controls, your board or a
  [LEDBlinky](#ledblinky-2) file. If none of those gives them, MESH uses MAME's
  bindings for every game. If another player's default key is added beside a button's own, it stays
  that player's. So with Ctrl or A on player 1's button 1, player 2's button 1 presses it too.
- **On a keyboard encoder,** a later binding to a stick alone leaves the earlier key in place, as
  MAME does with no stick attached.
- **A second keyboard's keys** are read only with `multikeyboard` on in `mame.ini`.
- **Start and Coin,** MAME's `START1` and `COIN1` for player 1, can move onto a game button's key
  and back. If you bind Start to button 1's key, Start's colour is on button 1, unless the game uses
  button 1 there too. That one comes first.

#### If MAME numbers your sticks the other way round

Windows can number two encoders in either order. If you rebind them in MAME, MESH still keeps each
player's buttons where they are. It does this for a player if MAME's bindings for every game put all
their buttons on one other stick, buttons 1 and 2 among them. Those bindings are in `default.cfg`
and a controller file's default section.

MAME's own order can also put a player on the wrong stick.

| Player 1 has | Player 2 has | MAME's stick 1 is |
|---|---|---|
| An XInput gamepad | A DirectInput one, such as a GP2040-CE in PS4 mode | Player 2's, as MAME numbers DirectInput gamepads first. Only on Windows, with `joystickprovider` at `winhybrid` or `auto` |
| A keyboard encoder, such as an I-PAC | A gamepad | Player 2's, as MAME doesn't number a keyboard encoder |

To put it right, bind each player's buttons to their own gamepad in MAME, in Input Assignments
(general) under Input Settings. MESH follows those bindings. Health Checks tells you who needs it,
with a row for each of these.

- A player with buttons still to be bound to their own gamepad.
- A player MESH reads on a stick that MAME doesn't give their gamepad.
- Two players MESH reads on one stick.

**More detail on those checks**

- They go by the gamepads each player's Input Map was pressed on, or by their Input Mode if the map
  has none. A gamepad that two players share, such as a Xin-Mo Dual, is one stick.
- MAME numbers every XInput gamepad by Windows' own number for it, spare ones too. The checks read
  that number now, by the gamepad's model, if Windows still names the model as it did when you
  mapped the player.
- Two gamepads of the same model can't be told apart, such as two of one Xbox gamepad or an I-PAC's
  players in XInput mode. Some wireless gamepads also give another model's name through their
  receiver. For these, the checks use the numbers from when you mapped the players, or the players'
  order.
- If a controller file fixes every stick MESH reads a player on with `mapdevice` lines, MESH takes
  it to give each player their own gamepad. The checks then name only two players fixed on one
  stick.
- They count only the players' own DirectInput gamepads. A lightgun, a wheel or any other
  DirectInput device in no player's Input Map can still move MAME's numbers without the checks
  seeing it.

### RetroArch remaps

With RetroArch Integration on, MESH follows RetroArch's own remap files and moves game colours to
the buttons you press. It uses each core's default layout, and leaves a core alone if it has no
layout for it.

- **Which file.** The game's own remap file is used if there is one, even if it moves nothing. If
  not, its folder's is used, and then the core's, as RetroArch does.
- **What a row means.** Each row of Quick Menu > Controls > Port 1 Controls says which of the game's
  inputs one of your buttons presses. So an input that two of your buttons press lights both, and
  one that none of them presses lights nothing.
- **Mapped Port** is followed. A player who plays another player's port lights that player's
  buttons, with Start and Coin on their own panel. If two players are on one port, both light it.
- **Start and Coin** follow a move within your remap. Each core's Start is RetroPad Start, and its
  Coin is RetroPad Select.

**Which emulator's remap a game follows.** A game follows the remap of the emulator that runs it,
RetroArch's or MAME's and never both. If your frontend names only a platform, such as LaunchBox's
Arcade, MESH works out the emulator from your frontend's settings.

| Frontend | How MESH knows the emulator |
|---|---|
| LaunchBox | The game's own if you set one. Otherwise it is the emulator that most of the platform's games use |
| Batocera, RetroBat and ES-DE, with MESH's event script | The game's own if you set one, from its next launch. Otherwise it is the emulator its platform runs on |
| Recalbox, with MESH's event script | The game's own if you set one, in the game's options or a `.recalbox.conf` file. Otherwise, a MAME game goes by its folder, if that is named for a MAME core or AdvanceMAME. Any other game goes by the emulator its platform runs on |
| Attract-Mode, with MESH's plug-in | The emulator the game has in its romlist |

If you add a `.recalbox.conf` file, please restart Recalbox so MESH finds it.

A game follows neither remap if it runs in Dolphin, DuckStation, Flycast, Keisho, Namco 2x Systems,
PCSX2, Supermodel or TeknoParrot. If neither your frontend nor its settings name that emulator, an
arcade game in it follows MAME's remap until you have played it once since MESH started. RetroArch
apart, an arcade game in any other emulator follows MAME's remap.

If a game is in none of RetroArch's playlists, MESH learns its core from RetroArch's history, which
has it once RetroArch has run it. When a game follows its remap for the first time depends on
RetroArch's Network Commands.

- **On.** A game your frontend launched follows it a few seconds into that first play. Network
  Commands has the same limits here as for a pause ([Game Pause on
  RetroArch](#game-pause-on-retroarch)).
- **Off.** The game follows it from the next time you pick it.

**More detail on which emulator's remap a game follows**

- **RetroBat** keeps a choice made in a game's Advanced Game Options once you have played the game,
  so MESH follows that one from then on.
- **ES-DE,** if it is set to save its gamelists on exit, saves a change as you close it. MESH
  follows the change from then on.
- **Batocera or Recalbox over the network.** MESH can't tell which emulator a platform uses if you
  haven't chosen one for it. Choose one in Batocera or Recalbox if you want MESH to know it.
- **Game Fit** counts each game in your LaunchBox library by the emulator that runs it, if only one
  does. For Batocera, Recalbox, RetroBat and ES-DE it does so only for a game you gave its own
  emulator. It counts every other game with MAME's remap, or with RetroArch's if RetroArch runs all
  your arcade platforms.

### One control on several buttons

A game control on several buttons, such as Donkey Kong's Jump on Ctrl, A and Q, lights every one of
them in its colour, as any of them presses it. The Panel View names each one Jump.

A button can show only one colour. If a remap puts several controls on one button, it has the names
of them all, such as Light Kick / Heavy Kick. Its colour is the first one's in MAME's own order,
whether a control was moved there or was its own. RetroArch's remaps go by the same order.

1. Player 1's before player 2's.
2. The lowest button number.
3. Start, then Coin.

### Remaps and one-player games

No Colours for Players Who Sit a Game Out and Light Every Player's Controls in One-Player Games, on
[Lighting > Settings](#18-lighting-settings), work before a remap does. They go by the game's own
controls. So if you move a one-player game onto player 2's side, it is still a one-player game, and
its controls light on player 2's buttons, though player 2 sits the game out. The Panel View names
and lights them the same way.

---

# 26. Working with external hooker programs

**Mode: Basic and Advanced.**

MESH can drive all of your hardware by itself, and that is what most people should use. This chapter
is for you if you would rather keep a [hooker program](#hooker-program),
LEDBlinky, DOFLinx or DOF for all or part of it.

You choose on Settings > [Hardware Control](#21-hardware-control).

## 26.1 Reasons to keep one

Find what you would like to keep, and set it up as its row says.

| You want to keep | What to do |
|---|---|
| INI files you have tuned, with their scripts, displays and sounds | Have MESH run them itself, with settings of their own in Advanced mode, or keep the program ([Hardware Controller](#211-hardware-controller)) |
| LEDBlinky's attract animations, frontend effects and speech | Give LEDBlinky the lights between games and MESH in games, or the other way round ([LEDBlinky](#214-ledblinky)) |
| DOFLinx's own files for some MAME games | Let DOFLinx light those games ([DOFLinx](#215-doflinx)) |
| DOF for the toys of a pinball table, from Visual Pinball, PinballX or DOFLinx | Let DOF run them. MESH can react to what DOF sends ([DOF Outputs](#216-dof-outputs)) |
| Something MESH doesn't do | Keep the program for that hardware |

MESH doesn't play sound on a device you pick, run a board's own fades or a U-HID's own flash
scripts, or drive IOWarrior and MaLa boards, which are no longer made.

You can also move over in steps, such as keeping your program on the guns while you try MESH's
lighting, or the other way round.

## 26.2 One program for each device

Please have only one program drive a device at a time. Two programs that write to one device get in
each other's way. If you pick a program on Hardware Control, it has your peripherals and MESH leaves
them alone. Health Checks shows that it is running your Hooker INI files, and warns you if a second
one is running ([When another program is
running](#when-another-program-is-running)).

These arrangements share your hardware safely.

| Arrangement | Hardware Controller | Lights the LED Controllers |
|---|---|---|
| MESH lights your LED controllers, and the program drives your peripherals | An external program runs your Hooker INI files | MESH |
| The program drives both | An external program runs your Hooker INI files | The external program |
| MESH drives your peripherals, and shares your LED controllers with LEDBlinky | MESH runs everything natively from your profiles | MESH during play, LEDBlinky between games, or the other way round |

In the first of these, MESH takes the commands for LED controllers out of the program's files.

### Lightguns in each program

MESH writes each program's INI files in the form that program reads, for the lightguns it can drive.
If yours can't drive one of your guns, Health Checks names it, says why and says what to do. The
other guns still work.

| Program | Lightguns MESH's files drive |
|---|---|
| **OutputHooker** | All but a Sinden on Direct Serial and a Xenas. With the Sinden software, players 1 and 2 only |
| **MAMEhooker** | All but a Sinden, either way, and a Xenas |
| **QMamehook** | OpenFIRE, GUN4IR, Blamcon, RetroShooter RS3 Reaper and Rkade |
| **Hook Of The Reaper** | Those you set up in it, from its own game files |

**More detail**

- **OutputHooker** takes COM1 to COM49, and **MAMEhooker** takes COM1 to COM9. If your gun's port is
  higher, please give it a number in that range in Windows Device Manager. Then choose that port on
  Peripherals > Devices.
- **MAMEhooker** waits 1.5 seconds as a game starts, once your guns' COM ports are open, as a gun's
  board may restart then and miss its first commands. OpenFIRE guns don't need the wait. The other
  programs have no way to wait, so please let MESH drive a gun that misses the start of a game in
  one of them.
- **QMamehook** tells guns apart by product ID, so each one needs its own. Please turn your guns on
  before you start a game, as it numbers the ones that are plugged in. If you plug one in or take
  one out during a game, close the emulator before the next one.
- **Two HID guns of one model,** such as two Aliens, can be more than OutputHooker can tell apart.
  Health Checks names the second one if so.
- **Lightgun Recoil Rate Ceiling** doesn't hold a gun's recoils back in any of these programs. It
  protects a gun's solenoid, so please let MESH drive a gun that needs it.
- **Some games have a profile for two emulators,** and the program gets the file of one. [Hooker
  Program Compatibility Matrix](HOOKER-COMPATIBILITY-MATRIX.md#games-with-two-profiles) on Help >
  Manuals lists them.

### What a device loses

While another program drives a device, it doesn't have what MESH adds.

| Device | What it does without |
|---|---|
| **Guns and wheels** | Your profiles as you edit them. A change reaches the program once its INI files are made again. They also go without Turn Peripherals Off While a Game Is Paused, though MAMEhooker turns its outputs off on a pause by itself |
| **Guns** | Rapid-Fire Recoil Reduction, the Recoil Rate Ceiling, each gun's gap between commands, Empty Magazine Slide Hold and an empty magazine cue, such as a Sinden's click |
| **LED controllers** | MESH's effects, game colours, gauges, idle animations and overrides. MESH doesn't put them out or release them as it closes |

Diagnostics > Device Monitor doesn't show what the other program sends, or how long each command
took.

**More detail**

- **Please back up the program's folder** before you first choose it. An update of the MSOP Plugin
  writes over any file there with the same name as MESH's, after it copies one you changed to
  `Backups\Hooker Files`. A rebuild leaves a file of your own that the program opens ([Using an
  external program](#using-an-external-program)).
- **Games MESH reads from memory.** With **Serve Windows Output** on, a program that reads Windows
  messages gets the outputs MESH makes for PCSX2, Dolphin and Flycast games too ([Games MESH reads
  from memory](#193-games-mesh-reads-from-memory)). It gets none if Windows is your
  Preferred Method, if a MAME with the MSOP Plugin on is set to Windows output, or while any other
  MAME that sends Windows messages is open.
- **If you write INI files,** [Hooker Program Compatibility
  Matrix](HOOKER-COMPATIBILITY-MATRIX.md) on Help > Manuals lists each command and value, and
  which program understands it. It also has the commands only MESH reads, how each program connects
  and how the files are laid out. It covers MAMEhooker 5.1, OutputHooker 1.7, QMamehook 2.2 and Hook
  Of The Reaper 1.3.6C.

---

# 27. The command line

**Mode: Basic and Advanced.** The command line works the same in both modes.

You can run MESH from a script, a frontend or a terminal, as well as from its window. In MESH's
folder, type `MESH.exe`, then a command. On Linux and macOS, type `./MESH`. For the whole list, type
`MESH.exe -help`, or `-h` or `-?`.

| What you want to do | Where to look |
|---|---|
| Tell the open MESH to do something, such as pause or close | [Live control commands](#271-live-control-commands-run-while-mesh-is-open) |
| Update MESH, check it or move its settings, with no window | [Maintenance commands](#272-maintenance-commands-run-with-mesh-closed) |
| Have a frontend tell MESH about each game | [Setting up your frontend](#274-setting-up-your-frontend) |
| See what each frontend event does | [Frontend events](#273-frontend-events-ledblinky-style) |
| Run MESH on a machine with no screen, such as Batocera | [Headless service mode](#276-headless-service-mode-batocera-and-other-appliance-systems) |
| Test MESH with simulated devices | [Debug mode](#277-debug-mode) |

**Examples**

```
MESH.exe -pause                         free your devices for another program, for this session
MESH.exe -resume                        take everything back
MESH.exe -disable lighting              turn the lights off until you enable them again
MESH.exe -event P2_Damage pulse         flash player 2's damage effect once
MESH.exe -profile p1 module Spinner     put player 1 on their Spinner module
MESH.exe -shutdown                      close MESH safely
MESH.exe -updatemsop beta               install the Beta MSOP Plugin, and stay on Beta
MESH.exe -uninstallmsop                 take the MSOP Plugin out of every MAME
MESH.exe -checkhealth health.txt        check the cabinet and keep the report
MESH.exe -exportsettings cab.zip        save the whole setup in one file
MESH.exe -exportsupport report.zip      save the logs and settings for a bug report
./MESH -headless                        run as a service with no window
```

**How to type a command**

- Start it with `-` or `/`, in capitals or not.
- A word in `<angle brackets>` is one you fill in. One in `[square brackets]` can be left out.
- If a name or a path has a space in it, put it in quotes.
- A file with no folder, such as `health.txt`, goes in MESH's own folder.
- Give one [live command](#271-live-control-commands-run-while-mesh-is-open) at a time. You can put
  several [maintenance commands](#272-maintenance-commands-run-with-mesh-closed) on one line, such as
  `-updatemsop -verifyinstall`. MESH runs them in its own order, with the exports and `-checkhealth`
  last.

**What MESH tells your script.** MESH prints what it did, and ends with one of these exit codes.

| Exit code | What it means |
|---|---|
| 0 | It worked |
| 1 | It finished with warnings |
| 2 | It failed, or MESH refused it |
| 3 | The open MESH didn't answer within 2 seconds |
| 4 | An update is replacing MESH, or a maintenance command is running. Please try again in a few minutes |

**More detail**

- **To wait for the exit code,** use `Start-Process -Wait -PassThru` in PowerShell, or `start /wait`
  at a Command Prompt. Neither waits for MESH by itself. A batch file does, and so does a shell on
  Linux or macOS.
- **If you mistype a command,** MESH opens its window as usual, so a frontend that adds its own
  words isn't left with no window. If there is a good command before the wrong word, MESH runs that.
  If a command takes only certain words and you give another, it is refused, with the whole list.
- **Don't leave out the `-`,** or MESH takes the word for a game that is starting.
- **If you start MESH while it is open,** the open window comes to the front, and the new one ends
  with 0.
- **If the open MESH is still starting,** the new one waits up to a minute for its window. If that
  window hasn't opened by then, the new one ends with 2.
- **If the open MESH is closing,** the new one waits up to a minute for it, then opens as usual.
  `-headless` and a maintenance command wait for it too, but for `-scangp2040ce` and the two
  frontend script commands, which run beside it.
- **If the open MESH is restarting,** the new one waits up to a minute for the next MESH, which then
  comes to the front. `-headless` and the commands that wait end with 2 then, as MESH is open again.
- **If an update is replacing MESH,** the new one ends with 4, so the update can finish. With
  `-update`, that lasts until the MSOP Plugin is updated too. Please start MESH or run your command
  again in a few minutes.
- **If a maintenance command is running,** the new one waits up to a minute for it, then opens as
  usual. `-headless` and a second maintenance command wait for it too. If the first one takes
  longer, they end with 4, so please try again in a few minutes. `-scangp2040ce` and the two
  frontend script commands run beside another one, so they don't wait.
- **If `-shutdown` ends a maintenance command,** a start or a `-headless` that was waiting for it
  ends with 0, and MESH doesn't open. A second maintenance command still runs.
- **If the open MESH can't show its window,** the new one gives the reason and ends with 2. That
  MESH has no window, as with `-headless` or a maintenance command of a MESH in another folder, or
  it is still closing or restarting after a minute.
- **If the open MESH doesn't answer within 2 seconds,** the new one ends with 3. That MESH may be
  busy, or another program has its port, 8017. A maintenance command of a MESH in another folder may
  not answer either.
- **On Linux with no display,** or one it can't use, MESH can't open its window. If no MESH is open
  already, it tells you why and ends with 2. Please start it with `-headless` there. The User
  Manual's chapter [Updates, storage and platforms](#linux) explains
  what a Wayland desktop needs.
- **If MESH can't make its `Logs` folder,** it names the folder it can't write to and ends with 2. A
  start with a window tells you in a message first, but one from a frontend doesn't, so that no
  message opens over a game. The help, the live control commands, the board scans, `-ffbtest` and
  the two frontend script commands work without that folder.
- **If MESH can't save your settings,** as in a folder you have locked, it runs on the settings it
  has. `-headless` names what it can't write to in the console, and so does the report of
  `-checkhealth`, which then ends with 1.
- **If MESH ends before its window shows for any other reason,** `Logs/launch.log` or
  `Logs/crash.log` gives the reason. A maintenance command's report is in
  `Logs/headless-last-run.txt`, except for the board scans, `-ffbtest` and the two frontend script
  commands.

## 27.1 Live control commands (run while MESH is open)

Each sends one command to the open MESH and prints its answer. If MESH isn't running, it ends with
2.

### Engine control

These turn MESH's control of your devices off and on. On its own, a command is for everything. Add
`peripherals` or `lighting` for one of the two.

| Command | What it does | Kept after a restart |
|---|---|---|
| `-pause [scope]` | Releases your devices | No |
| `-resume [scope]` | Ends a pause | No |
| `-disable [scope]` | Turns control off, as on Settings > Hardware Control | Yes |
| `-enable [scope]` | Turns control on, and ends a pause | Yes |
| `-led on\|off` | The same as `-enable lighting` or `-disable lighting` | Yes |
| `-peripherals on\|off` | The same as `-enable peripherals` or `-disable peripherals` | Yes |

If another program needs your guns or lights for a while, please use `-pause` and `-resume`. MESH
then has them back at its next start, even if your script never resumes. Use `-disable` for a change
you want to keep.

**More detail**

- `-resume` starts only what is still turned on. `led` and `leds` also mean lighting, and
  `-lighting` and `-leds` are the same as `-led`.
- **If a [hooker program](#hooker-program) is named on Hardware Control,** MESH
  refuses `-enable peripherals`, and `-enable` turns only the lights on and ends with 2. The command
  `-disable lighting` gives that program the LED controllers. It puts the board commands back in the
  INI files MESH wrote for it. `-enable lighting` takes them out. Please restart the program after
  either.
- **MESH answers before your devices are released,** so give `-pause` a moment before you open the
  other program.
- **`-pause peripherals` keeps your lights on.** If Native LED Control also lights one of your guns,
  MESH keeps that gun's COM port and no other program can use the gun. To free it, please send
  `-pause` on its own, which pauses your lights too. MESH shows a notification if your hooker
  program can't use a gun because of this.
- **If you change your lights or peripherals during a pause,** such as on Lighting > LED
  Controllers, on Peripherals > Devices or with `-profile`, they stay paused. MESH uses the change
  once the pause ends.
- **If you send several commands,** MESH answers each one at once. It then carries out the ones for
  your lights in the order they reach it, and does the same with the ones for your peripherals. In a
  script, please wait for each one to end before you send the next, as a later command can otherwise
  reach MESH first. Please see **To wait for the exit code** above.
- **If a change takes more than 30 seconds,** MESH drops the next command waiting for it and shows a
  notification. If MESH runs as a service, you can read this in `headless.log` in the Logs folder
  instead.
- **What you choose in MESH's window comes first.** If you turn your lights or peripherals on or off
  there, MESH drops any command still waiting for them. If you change Hardware Control or finish the
  Setup Wizard, it drops any command still waiting for either. A command you send while MESH makes
  that change waits until it's done.

### Other commands

| Command | What it does |
|---|---|
| `-event <name> [value]` | Sends an output as a game would, such as `-event TEST_damage pulse`. The value is 1 if you give none. `pulse` sends 1 then 0. Please check the name, as MESH doesn't |
| `-animation <name> [once] [reverse]` | Plays an animation on every light, such as `-animation "ocean wave"`. It plays until you stop it, or one time with `once`. `reverse` plays it the other way |
| `-animation stop` | Stops it, and the lights go back to what they were doing |
| `-animation list` | Prints every animation's name. MESH doesn't have to be open |
| `-panelview [show\|hide\|toggle]` | Shows or hides the [Panel View](#panel-view) over the game. With no word, it does the other of the two |
| `-theme light\|dark\|system` | Changes MESH's theme, and saves it |
| `-profile <player> <kind> <name>` | Changes a player's panel module or peripheral profile, and saves it |
| `-show` | Brings MESH's window to the front, from the tray too |
| `-shutdown` | Closes MESH safely. It asks nothing, as no one may be at the screen, so changes you haven't saved are lost |

**`-profile`** takes three words.

- **The player** is `p1`, `p2`, `p3` or `p4`, or `cabinet` for the Cabinet row on Peripherals >
  Devices.
- **The kind** is `module`, `lightgun`, `wheel`, `pedals`, `gamepad` or `joystick`. The cabinet
  takes `gamepad` only.
- **The name** is the one in MESH's list, or the profile's file name, such as `-profile p1 lightgun
  sinden-software-quiet`. It can be in capitals or not.
- **For a module,** `-profile p1 module automatic` lets MESH choose again. So no module can be named
  Automatic.

**More detail**

- **When a new profile is used.** Between games, it is at once. In a game, a module waits for the
  next one. A peripheral waits for the game to end, or 10 seconds with Apply Peripheral Changes
  During a Game on. One sent while another loads waits for it.
- **When a module takes a moment.** If the switch takes longer than about a second, MESH answers
  that it is still switching, and the command counts as taken. If the switch then can't be made,
  the player stays on the module in use. MESH's window says so, and `Logs\panel-modules.log` says
  why. The pick is kept, so MESH tries again as the next game starts or at Check Now.
- **When `-profile` is refused.** The player is past Players with devices, doesn't have that kind of
  device ticked or has no panel modules. It is also refused if MESH doesn't have the name, or can't
  read the file. MESH lists the names it has. If it can't save your change, it says the change lasts
  until MESH closes.
- **An animation's name** can be in capitals or not, or be its file name. If MESH doesn't have it,
  it gives you the nearest ones.
- **If your lights are paused or turned off,** MESH doesn't play the animation. If they are paused,
  its answer tells you how to end the pause. If they are still starting, such as right after
  `-resume`, the animation plays when they are ready.
- **When an animation ends.** `-animation stop` ends it, as do another `-animation`, a game's start
  or end, a frontend's event 11, and the lights being paused or turned off.
- **What an animation plays over.** It plays over the idle look, attract and a game. It waits for a
  Test or one of the four moments, such as Startup. While LEDBlinky lights your cabinet between
  games, it plays in games only.
- **When Panel View doesn't show,** MESH says why and ends with 2. It hides by itself after Hide
  After, 10 seconds by default, or when the game ends.
- **A theme with the Setup Wizard open.** Cancel there puts back the theme it opened with. Finish
  keeps the one picked in it.
- **`-shutdown` ends as MESH starts to close,** so in a script, please wait for MESH to close before
  you turn the PC off. A maintenance command waits for it by itself, up to a minute. `-shutdown`
  closes any open question or Setup Wizard without a change. `Logs/shutdown.log` shows how each
  device was left and what wasn't saved.
- **On Windows, `taskkill` closes MESH safely too.** Use `taskkill /im MESH.exe`, and please leave
  out `/f`, as that ends MESH at once. MESH asks you about [any changes you haven't
  saved](#what-a-close-asks). If another MESH window is open, such
  as the Setup Wizard, only that window closes. In a script, please use `-shutdown` instead, as it
  asks nothing.
- **On Linux and macOS, you can close MESH safely from a terminal.** Press Ctrl+C in the terminal
  MESH runs in, or send MESH SIGTERM, SIGQUIT or SIGHUP. MESH asks nothing, so any changes you
  haven't saved are lost.
- **What `-shutdown` does to your devices.** The lights go out first, then the guns are released.
  Lights that can report how they were are [put back as they
  were](#164-lights-put-back).
- **While MESH is starting,** it may not answer in 2 seconds. The command then ends with 3, and MESH
  does it once it can. If you send a command as you start MESH, it can end with 2, as MESH isn't
  open yet. Please send it again.
- **While MESH waits for you to [accept its
  licence](#accepting-the-licence),** it refuses all but
  `-show` and `-shutdown`.

## 27.2 Maintenance commands (run with MESH closed)

These do one job with no window, and end. They work on a machine with no display too. Please close
MESH first, as they are refused with exit code 2 while it is open. `-scangp2040ce` and the two
frontend script commands also run with it open.

If you run one while another is running, it waits up to a minute for it, and ends with 4 if that one
takes longer. `-scangp2040ce` and the two frontend script commands don't wait. While an update
replaces MESH, every one of them ends with 4.

### Updates and the MSOP Plugin

| Command | What it does |
|---|---|
| `-update` | Updates MESH, then the [MSOP Plugin](#msop-plugin) and MESH's data |
| `-updatemesh` | Updates MESH only. If there is a newer one, it opens when it is done |
| `-updatemsop [stable\|beta]` | Installs or updates the MSOP Plugin in every MAME that has it on. A channel is saved as your choice |
| `-uninstallmsop` | Takes the MSOP Plugin out of every MAME, without asking |
| `-fetchcontent` | Downloads MESH's data and lists, and any [correction to your manuals](#corrected-manuals). It installs nothing |
| `-verifyinstall [file]` | Checks the plugin and its files in each MAME. It ends with 1 if one is wrong |

**More detail**

- **If `-update` or `-updatemesh` finds a newer MESH,** the command ends with 0 before MESH is
  replaced. After `-updatemesh`, the new MESH opens. On Linux with no display it can't, so please
  start it with `-headless`. After `-update`, it installs the plugin with no window and ends, and
  `Logs/headless-last-run.txt` has that result. Please put no other command on that line.
- **If MESH can't look for an update or finish it,** such as with no internet, `-update` and
  `-updatemesh` give you the reason and end with 2. `-fetchcontent` does the same if MESH couldn't
  download, save or use one of its files, and it names each one.
- **If your script runs `-update` or `-updatemesh` before it starts MESH,** please have it start
  MESH whatever the exit code is, as both end with 2 on a cabinet with no internet. In a batch file,
  please don't join the two with `&&`. If MESH then ends with 4, the update is still going on, so
  please have your script try again each minute until MESH starts.
- `-updatemsop` uses your saved channel if you name none, which is Stable to start with. A MAME with
  the plugin turned off has it taken out. The command fetches MESH's lists each time, so it works on
  a new copy of MESH too.
- **If there is no Beta at the time,** `-update` goes back to Stable. `-updatemsop beta` installs
  the last Beta that MESH kept, or ends with 2 if it kept none.
- It asks nothing. If a MAME reads its `mame.ini` or `plugin.ini` from another folder, MESH leaves
  that file alone, names it and ends with 2. It ends with 2 as well if it couldn't change a file for
  any other reason, or couldn't fetch a list or a package it needs and has no copy of it.
- **If you have no MAME set up,** `-updatemsop` tells you and ends with 2. `-update` doesn't count
  that as a failure, and neither does `-updatemesh` with `-updatemsop` on one line.
- **If MESH can't use any MAME you have set up for the plugin,** such as with its drive unplugged,
  `-updatemsop` and `-update` both end with 2. If every MAME is off or has the plugin off, that
  isn't a failure.
- **If MESH can't use one of several,** it names that MAME with the reason and updates the rest. That
  isn't a failure.
- **INI files you changed** in a hooker program's folder are copied to `Backups\Hooker Files` before
  `-updatemsop` or `-compileinis` replaces or removes them. A read-only one is left as it is and
  named, which doesn't count as a failure. `-compileinis` treats one of your own that the program
  opens the same way.
- `-uninstallmsop` also clears the plugin from each `plugin.ini`, with both of RetroBat's. It takes
  out the INI files MESH wrote for Legacy off-screen reload, and leaves yours. It finds them by the
  MSOP Games list, which it fetches first. If it can't and has no copy, it ends with 2 and leaves
  them. It also ends with 2 if MESH closes before the plugin is out of any MAME. It can't run with
  `-update` or `-updatemsop`.

### Checks and board scans

Each prints what it finds. Name a file to save that too. If `-checkhealth` or `-verifyinstall` can't
save it, the command tells you and ends with at least 1. On Linux and macOS, a file at the top of
the disk needs an ending, such as `/report.txt`, as MESH reads `/report` as a command. So does the
file after `-verifyinstall`.

| Command | What it does |
|---|---|
| `-checkhealth [file]` | Runs [Health Checks](#221-health-checks). It ends with 1 if there are warnings |
| `-ffbtest [name]` | Lists your game controllers, and moves the first one with force feedback, or the one you name |
| `-scanrpeg [file]` | Lists a Brook x RPEG's connections, with the player and mode of each |
| `-scanrpegbrook [file]` | The same, then asks each port what the Brook tool asks as it connects. It names any that doesn't answer |
| `-scanultimarc [file]` | Lists each Ultimarc board's connections, and which one MESH uses for its lights |
| `-scangp2040ce [file]` | Lists each GP2040-CE with Host Lighting, with its controls and lights and what MESH can do with it. It only reads the board and takes nothing over, so MESH and other lighting software can stay open |

Please run one of the scans if a board lights only some of its lights, or the wrong ones. Run
`-scangp2040ce` before you let a board fill in a light map that you have already set up. None of
them changes a board.

**More detail**

- **`-ffbtest`** turns a wheel left, then right, then centres it if it has a centring spring. It
  rumbles a gamepad. It ends with 1 if no controller opens, or if the one it opened refuses the
  move. A device with no rumble ends with 0. It also gives each controller's serial number, or its
  SDL ID, which is what MESH knows it by.
- **`-scanrpegbrook`** needs the Brook tool closed too. It gives the time each answer took. Both
  Brook scans look for USB ID 0C12, and the Ultimarc one for D209.
- **`-scanultimarc`** also gives each connection's report IDs and sizes, its name and serial, and
  whether Ultimarc's own software would use it. For an I-PAC, it has the configuration IDs that MESH
  reads and writes with, or why it uses none.
- **`-scangp2040ce`** has the pin and action of each control and light, the keys, animations and
  input modes, the reactive LEDs, what the firmware can do, and the rows Query Device would fill in.
  On Linux, if MESH isn't allowed to open the board, it gives you the rule to add.
- **If you name no file,** three of them write one beside MESH, `scanrpeg.txt`, `scanrpegbrook.txt`
  or `scangp2040ce.txt`.
- A scan or `-ffbtest` runs alone, so put no other command on the line.

### Settings, frontends and tools

| Command | What it does |
|---|---|
| `-exportsettings <zip>` | Saves your whole setup, as [Export MESH Settings Bundle](#backup--restore) does |
| `-importsettings <zip>` | Replaces your settings with those in a bundle, from any platform |
| `-resetsettings [zip] [replace]` | Puts MESH's settings back to their defaults, after saving a bundle of yours |
| `-exportsupport <zip>` | Saves the logs and settings for a bug report, as Export MESH Logs and Settings does |
| `-installfrontendscripts <frontend> [folder] [replace]` | Puts MESH's script or plug-in in `batocera`, `recalbox`, `es-de`, `retrobat` or `attract-mode` |
| `-removefrontendscripts <frontend> [folder]` | Takes it out again. It leaves a file that isn't MESH's |
| `-extracttools <folder>` | Saves a copy of the stand-in LEDBlinky.exe and the State Output Simulator, which the Windows build has inside it |
| `-headless` | Runs MESH with no window ([Headless service mode](#276-headless-service-mode-batocera-and-other-appliance-systems)) |

**More detail**

- **Your keys stay on the PC.** An export leaves out your supporter key and Commercial key, and says
  so. `-exportsupport` also leaves out your device tokens and personal details.
- **If another program has a settings file open** for over 10 seconds, such as OneDrive, the export
  has that file as it was before your last change, and ends with a warning.
- **`-importsettings` and `-resetsettings`** each run alone, and work from MESH's next start. If the
  disk doesn't answer, nothing is changed.
- **After an import,** MESH says which keys this PC doesn't have, and which programs still have to
  be set up. It changes no other program's settings. [Finish Setting
  Up](#54-finish-setting-up) asks about them when you next open
  MESH's window. MESH may then ask about [new recommended
  settings](#new-recommended-settings) too.
- **A reset** takes out your LED controllers, devices and lighting changes. What you made in your
  `User` folder stays, and the Setup Wizard doesn't open afterwards. If the bundle can't be saved,
  nothing is reset.
- **If a reset's bundle has the name of a file already there,** nothing is saved or reset, and the
  command ends with 2. Give the bundle another name, or add `replace` to save it in that file's
  place.
- **If a reset can't change one of your settings files,** such as one another program has open for
  over 10 seconds, MESH names it with the reason and the command ends with 2. Your old settings are
  in the bundle, so give the next one another name.
- **To undo a reset,** import its bundle. If you name no file, it is saved beside the Settings
  folder, as `MESH-settings-before-reset-` with the date and time. If your settings had no
  `mesh.json`, MESH says the bundle can't be imported, so copy its files back into the Settings
  folder yourself.
- **The script commands** look in the usual folder if you name none. Attract-Mode has none on
  Windows, so please name it. If there is a file of the same name that isn't MESH's, it is left
  alone and the command ends with 1. Add `replace` to keep a copy of it and put MESH's there. It
  ends with 2 if the folder isn't that frontend's, or MESH can't write to it.
- **`-extracttools`** puts them in `<folder>\Frontend` and `<folder>\Tools`, and leaves a different
  file already there alone. It ends with 1 if it left one, and with 2 if it couldn't save one or
  this MESH doesn't have them inside. The LEDBlinky.exe works only from a `Frontend` folder in
  MESH's own folder.
- **`-headless` with another maintenance command** runs that one where there is no display, such as
  `-headless -checkhealth` over SSH. It can't go with an import or a reset.

### Compiling data

You need these only if you work on MESH's data. If you name no folder, each one writes to MESH's own
data.

| Command | What it does |
|---|---|
| `-compileinis` | Makes each game's INI file, and gives your [hooker program](#hooker-program) its copy |
| `-compiledatabase` | Makes the MSOP Plugin's `database.lua` and installs it in every MAME with the plugin, as Compile and Install on Games > MSOP Games does |
| `-compilealias` | Makes `User/events/output_fallback_aliases.json` from the [output profiles](#output-profile). It leaves the INI files alone |
| `-compilenames <controls.dat file> [folder]` | Makes the control names and game notes from a controls.dat release |
| `-compilecontrols <mame -listxml dump \| mame executable> [folder]` | Makes the lists of each MAME game's controls, clones, titles, BIOS and source files |
| `-compileplayers <nplayers.ini> <controls.dat file> [folder]` | Makes the list of how many can play each MAME game, and whether together or in turns |
| `-dumpsystems [folder]` | Makes `systems.json`, the list of the platforms MESH knows |

**More detail**

- **`-compileinis`** ends with 2 if it made no files, or couldn't write one for any reason but its
  being read-only or your own. It waits up to 10 seconds for your MAME folders, as the files depend
  on which MSOP Plugin you have. If it can't tell, it names the one the files are for.
- **`-compilenames`** takes `controls.xml` or `controls.ini`, and writes `names_mame.json` and
  `details_mame.json`. If the folder has a `submitted/names_mame.json`, it adds the names for games
  that controls.dat has none for. It also corrects some names and notes that controls.dat has
  wrong, and names some buttons it leaves out.
- **`-compilecontrols`** takes a list you saved from MAME's `-listxml`, or MAME itself. It writes
  `controls_mame.json`, `parents_mame.json`, `titles_mame.json`, `bios_mame.json` and
  `sources_mame.json`. The folder's `inputtypes_mame.json` names games with a gun or rotary joystick
  that MAME calls something else. Its `buttonnumbers_mame.json` lists the buttons a game uses,
  where they aren't 1 up to the number of buttons MAME gives it. Its `pedals_mame.json` gives
  the pedals of each game with more than one, or with none that works.
- **`-compileplayers`** writes `players_mame.json`. It goes by NPlayers first, then controls.dat,
  then the controls MAME gives each player. A clone goes by its parent. It needs the files that
  `-compilecontrols` makes, which runs first if you give both.

## 27.3 Frontend events (LEDBlinky style)

A frontend that can talk to LEDBlinky can talk to MESH in the same way. It runs `MESH.exe` with a
number for what happened, and the game and its platform.

```
MESH.exe <event number> [rom] [emulator]
MESH.exe <rom> [emulator]
```

For example, `MESH.exe 3 sf2 MAME` says that Street Fighter II is starting. The second form has no
number and means the same.

| Event | What happened | What MESH does |
|---|---|---|
| 1 | The frontend started | Plays the Startup animation, if Also Play When Your Frontend Starts is on |
| 2 | The frontend closed | Turns your lights off until your frontend is back or a game starts. MESH stays open, unless you turn on [Close MESH When the Frontend Closes](#frontend-1) |
| 3 | A game is starting | Lights the game's colours, plays the Game Launch Animation and loads its output profile |
| 4 | A game closed | Ends the game, with the Game Exit Animation |
| 5 | The screensaver started | Plays the [Attract Animation](#attract-animation), or the idle look if that is off |
| 6 | The screensaver stopped | Goes back to the idle look |
| 7 | You went to another platform | Remembers it, for events that name only a game |
| 8 | A menu or a list opened | The same as 7, or as 9 if it names a game |
| 9 | You highlighted a game | Shows that game's colours on your panel as you browse |
| 11 | Stop the animation | Stops one that `-animation` started |
| 10, 12, 13, 14 | Others LEDBlinky has | Nothing, except that a game kept lit after its launcher closed ends, and a launched game no longer waits for another one to stop |
| 15 | Show a game's colours | Lights them until you highlight or start another, a game ends or the screensaver starts. With no game named, it is the last one launched. It plays no launch animation, and the game doesn't count as started |
| 16 and 17 | A game paused, or went on | Plays the [Game Paused animation](#launch-pause--exit) until it goes on, or turns the lights off if you picked that. It turns your peripherals off too if [Turn Peripherals Off While a Game Is Paused](#device-behaviour) is on. Panel View can show as well. With no game running, it does nothing |

**How long a highlighted game stays lit** is Frontend Preview Time on [Lighting >
Settings](#frontend-preview-time). 5 seconds by default. You can pick No browse
previews, or Until replaced.

**More detail on the events**

- **With MESH closed,** an event opens it, except 16 and 17. MESH then does what the event asked
  once it is ready, so your first game lights too. A 2 isn't kept, nor is a game sent with no number
  and no emulator. It does the ones sent while it starts in the order they came.
- **As MESH closes,** an event that can open MESH waits up to a minute for it, then opens it again.
  A 2 and a game you only highlight don't wait, nor does any event on Linux with no display. If more
  than one event waits, they can arrive in any order. If MESH is restarting, they go to the new one.
- **While an update replaces MESH,** an event does nothing.
- **On Linux with no display,** an event still reaches an open MESH, such as one you started with
  `-headless`. If none is open, MESH tells you why it can't open its window, and ends with 2. For
  16 and 17, it does nothing and ends with 0.
- **Which platform's colours.** The emulator, or the platform's name, decides. Arcade emulators
  share MAME's. If an event has neither, MESH uses the last one your frontend named, then MAME.
- **1** plays nothing if it is what started MESH.
- **2** plays the Shutdown animation if Also Play When Your Frontend Quits is on. It then turns the
  lights off until your frontend does something else or a game starts, or keeps the idle look if When
  the Frontend Closes is Keep Lit. With Close MESH When the Frontend Closes on, it closes MESH
  instead. It doesn't while the Setup Wizard is open, or if you started MESH with `-headless`. If your
  frontend opened MESH and closes while MESH is still starting, MESH closes once it's ready.
- **3 on its own** means the last game highlighted. If the game sends its own start, as MAME does
  with the MSOP Plugin, MESH goes by that from then on, and the launch animation doesn't play again.
  DemulShooter sends a stop before its start, and that doesn't end the game.
- **3 while another program's game is running** leaves that game its colours and output profile
  until it stops, or until the launched game sends its own start. The launched game then has its
  own, unless your frontend has done something else since. A screensaver, a pause or a launcher's
  quit doesn't count. [A table that DOF's log started](#a-table-as-a-game) ends
  at the launch, and so does a [Flycast game](#flycast) your frontend has already
  quit.
- **3 less than 30 seconds after another program's game began** means that game. MESH takes the two
  for one, and shows the idle look once it stops.
- **4** ends only a game the frontend started. If it comes within 5 seconds of the launch, MESH
  takes it for a launcher that passed the game on, and keeps the lights until your frontend does
  something else. A screensaver or a pause doesn't count. A game that sent its own outputs and has
  stopped them ends at once.
- **A Steam game on Windows** stays lit until Steam says it closed, or your frontend does something
  else, as above. One that Steam may still be starting stays lit for up to 30 seconds after its
  launch. **Keep Games Running When Their Launcher Closes**, on [Settings >
  MESH](#frontend-1), turns off this and the 5 seconds above.
- **8 in Attract-Mode and BigBox** opens a menu of platforms, where each 9 is a platform and not a
  game. No game is shown then. In BigBox, a Pixelcade marquee shows the platform.
- **16 and 17** are the frontend's pause alone. The game's own pause is separate. Dolphin tells no
  other program when it pauses, so MESH needs these two for it.

**More detail on how to write them**

- An underscore in a platform's name counts as a space, as in Nintendo_Entertainment_System.
- Put a game's name in quotes if it has spaces. After an event number, with the emulator last, MESH
  reads it whole without them.
- A number that isn't an event, with an emulator after it, is a game. So `MESH.exe 1942 mame` starts
  the game 1942. A number that isn't an event starts no game by itself. An open MESH ignores it, and
  if MESH is closed, it opens.
- An LEDBlinky animation, such as `random.lwax`, plays nothing in MESH, and doesn't open it. An open
  MESH passes it on to LEDBlinky.

### If you use LEDBlinky too

**Pass Frontend Events to LEDBlinky**, on Settings > [Hardware Control](#21-hardware-control), sends
each call on to LEDBlinky, so it still hears your frontend. On by default. It is for Windows, and
works if LEDBlinky lights your LED controllers the whole time or between games.

- **With LEDBlinky lighting them the whole time,** it gets every call. With MESH lighting them in
  games, it gets only the ones between games. With LEDBlinky lighting them in games, MESH starts it
  with each game itself, so the switch is greyed.
- MESH starts `LEDBlinky.exe` from the folder you set, with the same words your frontend used, one
  call at a time. If you highlight games quickly, it gets the latest. MESH never takes its own
  stand-in for the real LEDBlinky, or passes on a call it made itself.

## 27.4 Setting up your frontend

The steps for each frontend are in MESH too, in the Setup Wizard, on Settings > MESH >
[Frontend](#frontend-1) and in Help > Guides > Frontend.

| Frontend | How to set it up |
|---|---|
| **LaunchBox and BigBox** | Press **Set Up** in MESH ([more](#launchbox-and-bigbox)) |
| **RetroFE**, **CoinOps** | Press **Set Up** in MESH ([more](#retrofe-and-coinops)) |
| **HyperSpin** | Press **Set Up** in MESH for 1.5 and older. For 2.0, set it in HyperHQ ([more](#hyperspin)) |
| **Batocera**, **Recalbox**, **ES-DE**, **RetroBat**, **Attract-Mode**, **Attract-Mode Plus** | Press **Install** in MESH ([more](#event-scripts-and-the-attract-mode-plug-in)) |
| **Maximus Arcade** | Turn LEDBlinky on for each emulator, and set its path to `MESH.exe` |
| **PinballX**, **GameEx**, **MaLa**, **AtomicFE** | Add a command before each game and one after ([more](#four-ways-in)) |

LaunchBox and BigBox are tested with MESH. The rest are Experimental, as their steps come from their
own documentation.

MESH stays open when you close the frontend, unless you turn on **Close MESH When the Frontend
Closes**. PinballX, GameEx, MaLa and AtomicFE don't tell MESH that they closed. If LEDBlinky also
lights your cabinet, please keep [Pass Frontend Events to LEDBlinky](#if-you-use-ledblinky-too) on.

### Four ways in

| Way | Frontends | How it works |
|---|---|---|
| **A program path** | LaunchBox, BigBox, Maximus Arcade | You set `MESH.exe` as the LEDBlinky program |
| **A folder** | HyperSpin, RetroFE, CoinOps | You give them MESH's `Frontend` folder. It has a small LEDBlinky.exe of MESH's own, which passes each call on |
| **Commands around each game** | PinballX, GameEx, MaLa, AtomicFE | The frontend runs MESH before and after a game. Games light as they start, but not as you browse |
| **A script or plug-in** | Batocera, Recalbox, ES-DE, RetroBat, Attract-Mode | The frontend runs MESH's own script at each event |

The first three are for Windows, as those frontends are. So is RetroBat. MESH greys the ones your
platform doesn't have.

**The commands around each game** are these. In place of rom and system, put your frontend's own
words for the game and its platform, and keep the quotes. MESH has a button that copies them.

```
"MESH.exe" 3 "rom" "system"      before each game
"MESH.exe" 4                     after each game
```

**More detail**

- MESH writes the `Frontend` folder on Windows as it starts. If your account can't change MESH's
  folder, please move MESH to one it can.
- To set LaunchBox yourself, open Tools > Options > Integrations > LEDBlinky, tick Enable LEDBlinky
  and set Path to LEDBlinky.exe file to `MESH.exe`. BigBox uses the same setting.

### LaunchBox and BigBox

Close LaunchBox and BigBox, then press **Set Up**. It turns Enable LEDBlinky on, points it at this
MESH and has BigBox's pause screen tell MESH too. **Remove** puts back what LaunchBox had before.

**Your platforms.** Once LaunchBox is turned on, MESH lists each of its platforms with the MESH
platform it takes its colours from. If one is wrong, pick another. MESH never changes LaunchBox's
own list.

| Label | What it means |
|---|---|
| **Suggested** | MESH picked it from the platform's name |
| **Yours** | You picked it, here or on Home, or MESH kept it as you had made something for it |
| **Unknown** | MESH doesn't know the name, so please pick one |

**More detail on platforms**

- **Its Own Platform (Custom)** gives the platform's games colours of their own. It is first in each
  list, except for a platform MESH has by the same name, such as Windows.
- **Arcade boards,** such as Sega Naomi or Capcom CPS-2, take MAME's colours. Sega Lindbergh, Sega
  RingEdge, Namco System ES3 and Raw Thrills take TeknoParrot's.
- **LaserDisc** is for platforms named Daphne, Hypseus, Singe, LaserDisc or American Laser Games.
- **If you pick a board for a platform of your own,** its games take that board's colours.
- **Arcade (Modern)** is for modern arcade games that run on a PC by themselves. A game there with
  no colours has Windows' own, as do Linux, Mac OS and web browser games.
- MESH knows every platform in LaunchBox's own list, so only one you named yourself is Unknown.
- To go back to MESH's pick, pick it again. Settings saves a change at once, and the wizard when you
  press Finish.
- Other frontends have no list that MESH reads. Their platforms come to Home one at a time, as you
  play.

**More detail on Set Up**

- **Which LaunchBox.** MESH finds one that is running, or in a LaunchBox folder in your user folder,
  at the top of a drive, or in Games or Arcade there. For another, press **Browse**. MESH uses the
  one you pick, even with a different one open. A LaunchBox on another PC has to be set up in its
  own options.
- **What it changes.** The settings are in LaunchBox's `Data\Settings.xml` and `Data\Emulators.xml`.
  MESH keeps a copy of each beside it first, such as `Settings.xml.mesh-backup-` with the date and
  time. It leaves everything else in them alone, and only reads `Data\Platforms.xml`, which has your
  platforms.
- **While LaunchBox or BigBox is open,** Set Up and Remove wait, as each saves its settings when it
  closes. A line asks you to close both.
- **In the Setup Wizard,** Set Up works at once. If you don't press it, Finish does it. If LaunchBox
  was open then, [Home offers it](#53-after-the-wizard) once it
  is closed.
- **Remove** puts LaunchBox's own setting back even if you have moved MESH. If it finds nothing from
  before, it turns Enable LEDBlinky off.
- **A line under the steps** says whether LaunchBox points at this MESH.

**More detail on BigBox's pause screen**

- LaunchBox runs a Pause Script and a Resume Script for each emulator. Set Up puts a line at the
  start of each that sends MESH 16 or 17. Your own script stays after it.
- **If an emulator has no script,** MESH leaves it alone, and says how many do. On that emulator's
  Pause Screen page in LaunchBox, type a comment line into each, then press Set Up again.
- **If you add an emulator later,** press Set Up again.
- **If the pause screen doesn't reach MESH,** check the path to MESH. LaunchBox may not read a
  letter that isn't plain English. Move MESH to another folder and press Set Up again.
- A line looks like `Run, "<MESH's path>" 16, , UseErrorLevel ; MESH`. The end of it stops an error
  showing if you move MESH. One you wrote yourself counts too.

### RetroFE and CoinOps

Press **Set Up**, and pick RetroFE's folder the first time. It is the one with `settings.conf` in
it, or a `core` folder. MESH points it at the `Frontend` folder. **Remove** puts back what it had.
RetroFE uses the change when it next starts.

**More detail**

- **What it changes.** It is the `LEDBlinkyDirectory` line. RetroFE reads that from `settings.conf`,
  then `settings1.conf` to `settings15.conf`, then `settings_saved.conf`, and the last one wins.
  MESH changes the one that wins, or adds the line to `settings.conf`. It keeps a copy of the file
  first.
- **Remove** takes the line out if there was none before, and leaves it blank if MESH finds nothing
  from before.
- **If the line is in `settings_saved.conf`,** MESH leaves it, as RetroFE writes that file. Please
  take the line out yourself, as MESH says.
- **CoinOps has to be closed,** with any RetroFE. RetroFE by itself can stay open.
- **If Set Up says it can't,** MESH's LEDBlinky.exe may not be there yet, or the path to MESH may
  have a letter that isn't plain English. Move MESH, or set the folder yourself.

### HyperSpin

**HyperSpin 1.5 and older.** Close HyperSpin and HyperHQ, then press **Set Up**. MESH looks in
`C:\HyperSpin`, and asks for the folder if it isn't there. **Remove** puts back what it had, or
takes out a line that MESH added. HyperSpin has no documentation for this setting.

**HyperSpin 2.0.** In HyperHQ, open Settings > HyperSpin > Lights and set LEDBlinky Executable Path
to the LEDBlinky.exe in MESH's `Frontend` folder. MESH shows the folder, with a button that copies
it. Set Up doesn't take a 2.0 folder.

**More detail**

- Set Up changes `Settings\Settings.ini`, and keeps a copy first. In its `[LEDBlinky]` section, it
  sets `Active` to `true` and `Path` to MESH's `Frontend` folder.
- If Remove finds nothing from before, it turns `Active` off.
- Set Up changes nothing until MESH's LEDBlinky.exe is in its `Frontend` folder, or if that folder's
  path has a letter that isn't plain English. Move MESH, or set the folder yourself.

### Event scripts and the Attract-Mode plug-in

Pick your frontend and press **Install**. If MESH can't find its folder, it asks. **Remove** takes
MESH's file out.

| Frontend | What else to do |
|---|---|
| **Batocera** | Start MESH as a service ([Batocera](#batocera)) |
| **Recalbox** | Restart Recalbox, and start MESH as a service ([Recalbox](#recalbox)) |
| **ES-DE** | In Other Settings, turn on Enable Custom Event Scripts, and Browsing Custom Events to light games as you browse |
| **RetroBat** | Nothing |
| **Attract-Mode**, **Attract-Mode Plus** | Turn MESH on in Configure > Plug-ins. If its LEDBlinky plug-in runs `MESH.exe`, turn that off |

**More detail**

- **Which folder to pick.** Batocera's is `/userdata/system/configs/emulationstation`. Recalbox's is
  its share, `/recalbox/share`, or the same share opened over your network. ES-DE's is the `ES-DE`
  folder in your home folder. Attract-Mode's has `attract.cfg` in it, and is `.attract` in your home
  folder on Linux and macOS. RetroBat's is its main folder, such as `C:\RetroBat`.
- **On Linux and macOS,** please start MESH first, as the script reaches only an open one. On
  Windows, it starts MESH.
- **If MESH's script is from an older version,** Install brings it up to date.
- **Attract-Mode's plug-in** starts MESH on every platform. If you hold a direction, it sends only
  the game you stop on.
- **What MESH hears.** It is the frontend starting and closing, each game's start and end, the
  screensaver, and the platforms and games you browse.
- **Where the files go.** The script is `mesh-events.sh`, or `mesh-events.bat` on Windows. Batocera
  and RetroBat have one, in EmulationStation's `scripts` folder. ES-DE has one in a folder for each
  event. Recalbox has one in its share's `userscripts` folder, with a name that starts with `MESH`
  and lists the events it takes, so please don't rename it. The plug-in is `MESH.nut`, in the
  `plugins` folder beside `attract.cfg`.
- **If there is a file of that name that isn't MESH's,** MESH leaves it alone. **Replace It** keeps
  a copy of it in the frontend's folder, such as `mesh-events.sh.mesh-backup-` with the date and
  time, then puts MESH's there. If it can't keep a copy, it replaces nothing.
- **From a command line,** use [`-installfrontendscripts`](#settings-frontends-and-tools).

### What MESH has heard

Each frontend's steps end with a line that says when it last spoke to MESH, and what it sent. Home
and the footer show whether your frontend is connected. If nothing has come, [Health
Checks](#221-health-checks) tells you. It does so with no frontend set up too,
until you answer that you use none.

If you have more than one copy of a frontend, a line says which folder MESH uses. Another says so if
LaunchBox runs from a different one. **Browse** picks another, and **Use Found Folder** goes back to
the one MESH found.

To see each call, use the [Frontend Monitor](#226-frontend-monitor).

## 27.5 Control channel (UDP 8017)

The live control commands and the frontend events reach the open MESH as short text messages, on
port 8017 of the same computer. Your own program can send them too, without starting `MESH.exe`. The
User Manual's chapter [The control port](#28-the-control-port) says how to send a command, what MESH
answers and who can send one.

**Frontend events** go to the same port. MESH doesn't answer them, and ignores an event that isn't
one of these.

| Message | What it is |
|---|---|
| `FE\|<event number>[\|<rom>][\|<emulator>]` | A [frontend event](#273-frontend-events-ledblinky-style), such as `FE\|3\|sf2\|MAME` |
| `FE\|<animation>.lwax[\|...]` | An LEDBlinky animation, which goes on to LEDBlinky alone |
| `FEP\|<caller>\|<text>\|<event number>[\|<rom>][\|<emulator>]` | The same event as `MESH.exe` sends it, with the program that called and its exact words |

**More detail**

- `FE` and `FEP` have to be in capitals. No part of an `FE` can have a `|` in it. `FEP`'s text is in
  UTF-8 and base64, and is what LEDBlinky is given.
- **If another program has port 8017,** or your system refuses it, Health Checks says that commands
  and frontend events can't reach MESH. It also warns if the port is open and nothing in MESH reads
  it.
- With Pass Frontend Events to LEDBlinky on, a program that sends an event can have MESH start
  `LEDBlinky.exe` with its words.

## 27.6 Headless service mode (Batocera and other appliance systems)

`-headless` runs MESH with no window, for a machine with no screen or desktop. MESH starts as it
does with a window. Your devices, lights, companion software and the MSOP Plugin's
[outputs](#outputs) work as usual, and it downloads new content.

**To set one up:**

1. Set MESH up on any PC with a screen.
2. Press **Export MESH Settings Bundle** on Settings > MESH > Backup & Restore, and copy the .zip to
   the machine.
3. There, run `./MESH -importsettings <the zip>`.
4. Run `./MESH -headless -checkhealth` to check it.
5. Run `./MESH -headless` to start it.

To stop it, run `./MESH -shutdown`. It closes safely and asks nothing. On Linux and macOS,
Ctrl+C, SIGTERM, SIGQUIT and SIGHUP do it too, so your system can stop the service.

On Windows, it also closes safely if you close the terminal you started it from, shut down or sign
out. MESH then leaves out your shutdown animation, or cuts it short, as Windows gives it only a few
seconds.

**More detail**

- Live commands and frontend events work with it, except `-show`, and `-panelview` to show the view.
- **If a maintenance command is running,** it waits up to a minute for it, then starts. If the
  command takes longer, it ends with 4. If `-shutdown` ends the command, it ends with 0.
- **While an update replaces MESH,** it ends with 4. If your system starts a failed service again, it
  tries again by itself. Please have it wait a minute between tries, as some systems give up after a
  few quick ones.
- **When your frontend closes,** it stays open, even with Close MESH When the Frontend Closes on.
  Your lights play the shutdown animation, then stay dark until your frontend is back or a game
  starts. They stay lit if [When the Frontend Closes](#182-startup--shutdown) is Keep
  Lit.
- **It reads aloud** as MESH with a window does, apart from the Read Again Hotkey, if the machine
  [has a voice](#a-voice-for-the-service). That is
  [your games' controls](#reading-aloud) and your
  [Spoken Events](#spoken-events), whichever you turned on in your settings.
- **While it starts,** it keeps a frontend event until your devices and lights are ready. If you
  send `-pause`, they stay off until you send `-resume`. If you stop it, MESH starts nothing more
  and closes.
- **Ctrl+C on Windows** stops it in the terminal you started it from, even if you press it to stop
  another command there. PowerShell takes the key itself at its own prompt, so MESH keeps running
  then. In Command Prompt, Ctrl+Break stops it too.
- **If another program has port 8017,** or your system refuses it, live commands, frontend events
  and `-shutdown` don't reach MESH. It tells you as it starts, and each other way to stop it still
  closes it safely.
- **If your version's manuals were corrected,** it downloads the correction after it starts, and
  puts it in the `Docs` folder of its settings folder. If you don't want this, please turn off
  **Corrected Manuals** on Settings > MESH > Application before you export your settings.
- **If MESH now recommends a different value for a setting,** it changes nothing, and names the
  setting in `headless.log` each time it starts. Open MESH with its window to choose. If this
  PC has no screen, choose on the PC you set MESH up on, then import its settings again.
- **If there is a newer Piper, or a newer model of the voice you use,** it downloads neither, and
  names each in `headless.log` each time it starts. Open MESH with its window to update them.
- **If Home would ask about a platform,** such as one MESH doesn't know, it writes the question in
  `headless.log` the first time you launch a game from it, and each time MESH starts. Open MESH with
  its window to answer. If this PC has no screen, stop MESH and save its settings with
  `-exportsettings`. Import them on the PC you set MESH up on and answer on Home. That replaces the
  settings there, so export those first if you want them back. Then import that PC's settings here
  and start MESH again.
- **If it has no settings,** it runs with MESH's defaults. Please stop it, import yours, then start
  it again.
- **If it doesn't work as you expect,** read what it printed as it started, then `headless.log` in
  its Logs folder. If MESH is already open, it tells you and ends with 2.
- MESH can't ask you anything, so it writes each question to `headless.log`. On Windows, it writes
  each notification there too, and has no tray icon.

### A voice for the service

On Windows and macOS, the service has the voices that MESH with a window has. On Linux, what the
machine needs depends on the [Voice Engine](#voice) in your settings.

| Voice Engine | What the machine needs |
|---|---|
| System Voices | `spd-say`, from speech-dispatcher |
| Piper AI Voices | `aplay` or `paplay`, and Piper itself |
| Another Program | `aplay` or `paplay`, and the program your command line names |

**To put Piper there,** download it for the machine from [MESHpiper's
releases](https://github.com/djGLiTCH/MESHpiper/releases), and unpack it into
`Voices/Piper/Program` in MESH's settings folder. MESH doesn't tell you of a newer release for a
Piper you put there yourself, or of a newer model of its voice.

| The machine | Its download |
|---|---|
| A PC with Linux | `MESH-Piper-linux-x64.tar.gz` |
| An Arm board with a 64-bit system, such as a Raspberry Pi | `MESH-Piper-linux-arm64.tar.gz` |
| An Arm board with a 32-bit system | `MESH-Piper-linux-arm.tar.gz` |

Before you export your settings for a machine with another operating system, please check these on
Settings > MESH > Voice Speech.

- **With Piper AI Voices,** leave **Piper Program** and **Voice Models Folder** blank. MESH then
  looks in its settings folder on each machine, and the settings bundle brings your voice models.
- **With System Voices,** pick **System Default**, as each operating system has its own voices.
- **With Another Program,** type the command line that the other machine runs.

If the service doesn't read as you expect, `read-aloud.log` in its Logs folder has each line it
read, and why a reading failed if MESH knows the reason.

### Batocera

MESH can run on Batocera as a service, with no window. It starts and stops with Batocera, and
follows each game you pick, launch and quit. It is Experimental, as it has been tried on Batocera 44
in a virtual machine alone. [Batocera's own documentation](https://wiki.batocera.org) has more on its
folders and services.

The download to take depends on what Batocera runs on.

| Batocera on | Download |
|---|---|
| A 64-bit PC | `MESH-linux-x64-portable.tar.gz` |
| An Arm board with a 64-bit Batocera, such as a Raspberry Pi 3, 4, 5 or Zero 2 | `MESH-linux-arm64-portable.tar.gz` |
| An Arm board with a 32-bit Batocera, such as a Raspberry Pi 2 | `MESH-linux-arm-portable.tar.gz` |
| Raspberry Pi 1 or Zero, a 32-bit PC, or a RISC-V board | None, as MESH isn't made for their processors |
| Anything with Batocera 36 or older | None, as that Batocera is too old for MESH |

Some boards never had a Batocera newer than 36, such as the PS5000 and PS7000 handhelds, the
PowKiddy A13 and some TV boxes.

1. **Copy MESH there.** Unpack the portable download to `/userdata/system/mesh`.
2. **Turn on Batocera** on the PC you set MESH up on. It is on Settings > MESH > Frontend.
3. **Add its RetroArch folder** on that PC. On Emulators > RetroArch, make
   `/userdata/system/configs/retroarch` your first folder.
4. **Add its MAME** on that PC, if you play MAME games. [MAME on Batocera](#mame-on-batocera) has
   what to put in each box.
5. **Export your settings** from that PC, as above.
6. **Import them on Batocera** with `/userdata/system/mesh/MESH -importsettings <the zip>`.
7. **Add the service.** Make the folder `/userdata/system/services`, as a new Batocera has none.
   Copy the sample script from `docs/batocera/mesh` in the MESH repository to
   `/userdata/system/services/mesh`, and make it executable. Turn it on in EmulationStation, under
   System Settings > Services.
8. **Add the frontend events.** Run `/userdata/system/mesh/MESH -installfrontendscripts batocera`
   once.
9. **Restart Batocera.** It starts MESH.

**More detail**

- **As the service stops,** its script waits up to 30 seconds for MESH to release your lights and
  devices. If MESH is still running after that, the script's log tells you.
- **The script's log** is `/userdata/system/logs/mesh-service.log`. It also has what MESH printed as
  it started, so please read it first if your devices don't work.
- **To replace MESH with a newer one,** stop the service with `batocera-services stop mesh`. Unpack
  the new download over the one in `/userdata/system/mesh`, then restart Batocera. Your settings
  stay as they are.
- **To have MESH update itself,** stop the service the same way, then run
  `/userdata/system/mesh/MESH -headless -updatemesh`. MESH is replaced once the command has ended,
  so please wait a minute before you restart Batocera.
- **If you edit the script on Windows,** save it with Unix line ends, or Batocera can't run it.
- Only `/userdata` is kept on Batocera, so MESH has to be there. It can be on any kind of drive
  that Batocera offers for it.
- Batocera needs no permissions set up for serial and USB devices.
- **For a voice,** Batocera has `aplay`, and a voice program named `espeak`. To use it, pick Another
  Program as the Voice Engine before you export your settings, with the command line
  `espeak -w {output} {text}`.

**Sinden guns on Batocera.** Your other devices and your lights work as usual there. Batocera runs
Sinden's own software to aim, and that has no way for MESH to reach the gun's recoil. Pick the
**Direct Serial** profile, and set Batocera's Sinden recoil mode to No recoil, so only MESH fires
it.

- The profile is Experimental. It sends the gun its recoil settings as MESH takes it. The gun keeps
  them until you turn it off, or the Sinden software sends its own.
- On Windows, please use one of the other Sinden profiles, as the Sinden software has the port
  there.

#### MAME on Batocera

Batocera plays MAME games with a RetroArch core unless you choose another, and its MAME cores send
MESH no outputs. In Batocera, choose the standalone MAME as the emulator for your MAME games.

On the PC you set MESH up on, add a MAME on Emulators > MAME. Set its Directory Structure to
**Custom**, and type these in its boxes. MESH can't find them on that PC, as they are Batocera's, so
you can leave the lines it shows under them. If you set MESH up on Batocera itself, please type the
same paths there, as **Search** leaves this MAME out.

| Box | What to type |
|---|---|
| mame.exe File | `/usr/bin/mame/mame` |
| mame.ini File | `/userdata/system/configs/mame/mame.ini` |
| plugin.ini File | `/userdata/system/configs/mame/plugin.ini` |
| ini Folder | `/userdata/system/configs/mame/ini` |
| plugins Folder | `/userdata/saves/mame/plugins` |

Once your settings are on Batocera, add the MSOP Plugin there.

1. Play one MAME game and quit it. Batocera makes MAME's folders as the first one starts.
2. Stop the service with `batocera-services stop mesh`.
3. Run `/userdata/system/mesh/MESH -headless -updatemsop`.
4. Run `/userdata/system/mesh/MESH -headless -verifyinstall`, which shows each folder it looked in.
5. Start the service again with `batocera-services start mesh`.

### Recalbox

MESH can run on Recalbox as a service, with no window. It starts and stops with Recalbox, and
follows each game you pick, launch and quit. It is Experimental, as it has been tried on Recalbox
10.1.2 in a virtual machine alone. [Recalbox's own documentation](https://wiki.recalbox.com) has
more on its share and its scripts.

The download to take depends on what Recalbox runs on.

| Recalbox on | Download |
|---|---|
| A 64-bit PC | `MESH-linux-x64-portable.tar.gz` |
| Raspberry Pi 4 or 5, Odroid Go Advance, Anbernic RG353 | `MESH-linux-arm64-portable.tar.gz` |
| Raspberry Pi 3 or Zero 2, Odroid XU4 | `MESH-linux-arm-portable.tar.gz` |
| Raspberry Pi 1 or Zero, or a 32-bit PC | None, as MESH isn't made for their processors |
| Raspberry Pi 2 | None, as its Recalbox is too old for MESH |

1. **Copy MESH there.** Unpack the portable download to `/recalbox/share/mesh`.
2. **Add the service.** Copy the sample script from `docs/recalbox/mesh` in the MESH repository to
   `/recalbox/share/system/custom.sh`. Recalbox runs a file of that name as it starts and as it
   shuts down.
3. **Turn on Recalbox** on the PC you set MESH up on. It is on Settings > MESH > Frontend.
4. **Add its RetroArch folder** on that PC. On Emulators > RetroArch, make
   `/recalbox/share/system/configs/retroarch` your first folder.
5. **Export your settings** from that PC, as above.
6. **Import them on Recalbox** with
   `bash /recalbox/share/system/custom.sh run -importsettings <the zip>`.
7. **Add the frontend events.** Run
   `bash /recalbox/share/system/custom.sh run -installfrontendscripts recalbox` once.
8. **Restart Recalbox.** It starts MESH, and finds the event script.

**More detail**

- **Run each MESH command through the script,** with `run` before it. Recalbox's share is usually an
  exFAT drive, where no program can be started. The script copies MESH to `/overlay/mesh` on
  Recalbox's own disk, which takes about 120 MB there, and runs it from that copy. Your settings
  stay in `/recalbox/share/mesh`.
- **If you have a `custom.sh` already,** keep yours. Copy the sample to
  `/recalbox/share/mesh/custom.sh`, and add `bash /recalbox/share/mesh/custom.sh "$@"` to yours as a
  line of its own. Then use that path in the steps above.
- **If you edit the script on Windows,** save it with Unix line ends, or Recalbox can't run it.
- **To replace MESH with a newer one,** unpack its download over the one in `/recalbox/share/mesh`,
  then restart Recalbox. Your settings stay as they are. If MESH updates itself, the script puts the
  new one in the share as MESH stops.
- **As Recalbox shuts down,** the script waits up to 30 seconds for MESH to release your lights and
  devices. If MESH is still running after that, the script's log tells you.
- **The script's log** is `/recalbox/share/mesh/mesh-service.log`. It has what MESH printed as it
  started, or the reason if MESH can't start on your Recalbox. Please read it first if your devices
  don't work.
- **You can add the event script from another PC too.** On Settings > MESH > Frontend, turn on
  Recalbox, press Install and pick its share on your network. Restart Recalbox after.
- **For a voice,** MESH has nothing to use on Recalbox yet. Recalbox has no voice program, and one
  put in its share usually can't be started.
- **For MAME games,** choose the `mame0278` core in Recalbox, which its PC, Pi 4 and Pi 5 versions
  have. It sends MAME's outputs to MESH with nothing to set up. Recalbox's other MAME cores send
  none, and no core can use the MSOP Plugin.

## 27.7 Debug mode

**Advanced detail.** Debug mode is for testing MESH itself. `-debug` turns it on, and nothing else
here works without it. You can add these to any command, or start MESH's window with them. The
footer then says Debug Mode, and names each one in use.

| Switch | What it does |
|---|---|
| `-debug` | Turns debug mode on. `Logs/list-presses.log` then has each press in a dropdown's list |
| `-perflog` | Writes how long things take to `Logs/performance.log` |
| `-simulate <boards>` | Shows [simulated devices](#simulated-devices) as if they were plugged in. Give names with commas between them, or `all` |
| `-freezetest <seconds>` | Stops MESH answering once, 20 seconds after its window shows, to test [`Logs/freeze.log`](#when-mesh-stops-answering). 600 at most |
| `-slowscan <seconds>` | Makes a scan for simulated network devices take that long. 60 at most |
| `-slowmamecfg <seconds>` | Makes reading MAME's cfg files take that long. 60 at most |
| `-slowstart <seconds>` | Keeps the Starting Up screen for that long. 60 at most |
| `-slowshutdown <seconds>` | Keeps the Shutting Down screen for that long. 60 at most |
| `-steamgame <file>` | Reads the number of the running Steam game from a file. 0 is Steam with no game, and an empty or missing file is Steam closed |
| `-overlaypopups` | Opens lists, menus and tooltips inside MESH's window. Please close MESH first, from the tray too |

**More detail**

- **`-perflog`** has each part of MESH's start, each page as it opens, and each
  [engine](#engines) and game as it loads. It has a line for each game, and one
  every 15 seconds with the processor time and memory. The `MESH_PERFLOG` environment variable does
  the same, with `-debug`.
- **If a number is over the most,** MESH ignores the switch.
- **Without `-debug`,** the footer says Debug Switches Ignored.
- **Restart MESH** and an update keep the switches.
- A headless run's log and a scan's report name them too.

### Simulated devices

`-simulate` adds a pretend device for each name. A group's name adds each device in it, except where
the table says not. `all` adds every device except those marked "not in `all`".

![The Simulated Boards window.](manual/images/simulated-boards.png)

**Boards**

| Name | What it stands for |
|---|---|
| `rpeg` | A Brook x RPEG Arcade on firmware V1.1.26 |
| `rpegidle` | The same, with each port's own idle lighting on. In place of `rpeg`, and not in `all` |
| `rpegstuck` | The same, with ports that never answer. In place of `rpeg`, and not in `all` |
| `gp2040ce` | A GP2040-CE with HLP_v1.0, as a Haute42 COSMOX M Ultra Gen 2 |
| `ipac`, `ipac4` | An I-PAC 2 and an I-PAC 4 |
| `ipacheld` | The I-PAC 2 with another program using it. In place of `ipac`, and not in `all` |
| `bluehid` | An Ultimarc Blue-HID, as USB ID 1209:000A |
| `ledwiz` | A LED-Wiz |
| `pinscape` | A Pinscape Controller |
| `pacled64`, `pacdrive`, `nanoled`, `uhid` | The Ultimarc boards of those names. Group `ultimarc` |

**Lights on a network or serial port**

| Name | What it stands for |
|---|---|
| `wled` | A WLED 16.0.1 controller on an ESP32 |
| `esphome` | An ESPHome 2026.10.1 device with one light |
| `artnet` | An Art-Net device with one output, on universe 0 |
| `nanoleaf`, `nanoleafessentials` | Nanoleaf panels, and an Essentials strip |
| `homeassistant` | A Home Assistant with three lights. It takes any token |
| `hue` | A Philips Hue bridge with three lights |
| `adalight` | A strip of 60 LEDs, on the serial port Simulated-Adalight. Set its Total LEDs to 60 |

**Lightguns**, group `guns`

| Name | What it stands for |
|---|---|
| `rs3`, `gun4ir`, `openfire`, `fusion`, `blamcon`, `rkade`, `xenas`, `xgunner` | The guns of those names, each on a serial port such as Simulated-RS3 |
| `mx24` | A RetroShooter hub with two MX24 guns |
| `sindenserial` | A Sinden gun on a serial port |
| `sindensoftware` | The Sinden software with two guns, at 127.77.0.8:13000 |
| `aimtrak`, `alien` | An Ultimarc AimTrak and a YingLucky Alien, for player 1 |
| `aliens` | Two Aliens with one USB ID, for players 1 and 2. Not in the group |

**Wheels and gamepads**

| Name | What it stands for |
|---|---|
| `g29`, `g27`, `g25`, `t300rs`, `csw` | Wheels, which are three from Logitech, a Thrustmaster T300 RS and a Fanatec ClubSport V2.5. Group `controllers`, with the next three |
| `sidewinder` | A SideWinder Force Feedback 2 joystick |
| `gamepad` | A gamepad with rumble |
| `pedals` | Pedals with rumble |
| `dinputpad` | A gamepad that Windows reads through DirectInput. In place of `gamepad`, not in `all`, and not in the group |
| `gp2040cepad`, `gp2040cepad2` | Two GP2040-CE boards in XInput mode. Group `pads`, with the next four |
| `ipacpad` | An I-PAC 2 in game controller mode |
| `xbox360pad` | An Xbox 360 Controller, as GameInput numbers its buttons |
| `gp2040ceps4` | A GP2040-CE in PS4 mode |
| `switchpro` | A Nintendo Switch Pro Controller |
| `xbox360xinput` | The Xbox 360 Controller, as XInput numbers its buttons. In place of `xbox360pad`, not in `all`, and not in the group |

**Marquees, other programs and your own profiles**

| Name | What it stands for |
|---|---|
| `pixelcadeledv2` | A Pixelcade LED marquee on the V2 board, at 127.77.0.10:18080. Group `pixelcade`, with the next two |
| `pixelcadepulse` | A Pulse strip of 528 LEDs in eight zones |
| `pixelcadelcd` | An LCD marquee, at 127.77.0.11:18081 |
| `pixelcadepulse8`, `pixelcadenozones` | A Pulse strip of 794 LEDs in five zones, and one that refuses its zones. Name one in place of `pixelcadepulse` |
| `pixelcadeelsewhere` | A second Pulse strip on another computer, with an older pixelweb. Name it with the others |
| `pixelcadeledv1`, `pixelcadelcdlegacy` | The V1 board at 127.77.0.12:18082, and an older LCD marquee at 127.77.0.13:18083. Group `pixelcadelegacy` |
| `doflinx` | DOFLinx, on the pipe MESH-simulated-DOFLinx, so a real one hears nothing |
| `ledblinky` | LEDBlinky, starting nothing. `Logs\simulated-run.log` says what MESH would start it with. Not in `all` |
| `dof` | DOF, sending a table with eight toys to MESH |
| `customgun`, `customhidgun`, `customled` | A gun on a serial port, a USB HID gun and an LED controller, for profiles of your own. Each shows what it was sent. `customgun` is on port Simulated-Custom-Gun. `customled` is on Simulated-Custom-LED and at 127.77.0.9:7777. Group `custom` |

**What a simulated run does**

- **The Simulated Boards window** opens from the button beside Debug Mode in the footer. It shows
  each device's lights, what it was sent and how many frames a second it gets. Point at a wheel's
  line to see when its last forces began and ended, in milliseconds. Press the pretend gamepads'
  buttons there too. The I-PACs show nothing, so they aren't listed.
- **Your real devices are left alone.** MESH finds none of them and writes nothing to them, and
  leaves the keyboard's lock lights as they are. Close a MESH that is open on them first.
- **It has its own settings,** in a folder named as yours with `-Simulated` after it. They start as
  a copy of yours, with your real devices and other programs taken out. `Logs\simulated-run.log`
  there has what was. With `ledblinky`, LEDBlinky's folder and its part in Lights the LED
  Controllers stay. You can't change Storage Mode.
- **Nothing else changes.** It doesn't start LEDBlinky, DOFLinx, a hooker program, the Sinden
  software or your companion software. It changes no file of MAME, a frontend, a hooker program or
  Sinden. A file you pick yourself, such as an export, is still saved. `-updatemsop` and
  `-uninstallmsop` are refused. A notification says so the first time. Whether MESH starts as you
  log in stays as it is. It still reads MAME's outputs, and checks for updates.

**More detail**

- **Finding the lights.** A network scan finds them, each at an address from 127.77.0.1 up. If your
  system doesn't allow that, as on macOS or Linux, they are at 127.0.0.1 with ports of their own,
  which the scan fills in. The Hue bridge needs port 443. If it can't have it, it is left out and
  MESH says so.
- **Pairing.** The Nanoleaf and the Hue bridge pair at once, with no button to press.
- **Serial ports.** Only the pretend ones are listed.
- **Finding the Pixelcades.** A scan finds the V2 board, a Pulse strip and `pixelcadeelsewhere`. For
  the LCD marquees and the V1 board, type the address on Settings > Hardware Control > Pixelcade.
- **On macOS,** the Sinden software, `customled` and the Pixelcades are at 127.0.0.1, on the same
  ports. A box set to that address isn't kept for the next start.
- **An I-PAC you switch to XInput** stays there until MESH restarts, as Switch to Keyboard Mode is
  refused.
- **The Alien, Xenas X-Gun and X-Gunner** do what MESH's profiles say, as there is no document of
  their commands.
- **If MESH doesn't know a name,** or you give none, it ends with 2 and says why.
- **With fewer than all four Ultimarc boards,** some have the numbers they would have on a cabinet
  without the others.

---

# 28. The control port

**Mode: Basic and Advanced.** The control port works the same in both.

A frontend, a script or any other program on the same computer can control MESH while it is open,
without starting `MESH.exe`. It sends a short text message to MESH, and MESH answers with what it
did, or why it refused. You need this chapter only if you write such a script or program.

1. Send the command as one UDP datagram to `127.0.0.1`, port 8017.
2. Read the answer, which MESH sends back to the address and port the command came from.

`MESH.exe`'s own [live control
commands](#271-live-control-commands-run-while-mesh-is-open) do the same, and print
the answer. That chapter explains what each command does.

## 28.1 Sending a command

A command is UTF-8 text, `CMD|<command>|<words>`, with a `|` between its parts. Parts in square
brackets can be left out.

| Send | Does the same as |
|---|---|
| `CMD\|pause`, `CMD\|resume`, `CMD\|enable` or `CMD\|disable`, then `\|peripherals` or `\|lighting` for one [engine](#engines), or nothing for both | `-pause`, `-resume`, `-enable`, `-disable` |
| `CMD\|led\|on`, `CMD\|led\|off` | `-led` |
| `CMD\|peripherals\|on`, `CMD\|peripherals\|off` | `-peripherals` |
| `CMD\|event\|<name>[\|<value>]` | `-event` |
| `CMD\|animation\|<name>[\|once][\|reverse]`, `CMD\|animation\|stop` | `-animation` |
| `CMD\|panelview\|show`, `CMD\|panelview\|hide`, `CMD\|panelview[\|toggle]` | `-panelview` |
| `CMD\|theme\|light`, `CMD\|theme\|dark`, `CMD\|theme\|system` | `-theme` |
| `CMD\|profile\|<player>\|<kind>\|<name>` | `-profile` |
| `CMD\|show` | `-show` |
| `CMD\|shutdown` | `-shutdown` |

- **Capitals.** `CMD` has to be in capitals, or MESH passes over the message with no answer. The
  rest can be in any case, but please send an event's name as MESH shows it.
- **A profile's player** is `p1`, `p2`, `p3`, `p4` or `cabinet`.
- **A profile's kind** is `module`, `lightgun`, `wheel`, `pedals`, `gamepad` or `joystick`. The
  cabinet takes `gamepad` only.
- **A profile's name** is everything after the kind, so it can have a `|` in it. No other part can.

## 28.2 The answer

MESH answers each command with one datagram.

```
DONE|<command>|<text>
REFUSED|<command>|<text>
```

| Part | What it is |
|---|---|
| `DONE` | MESH took the command |
| `REFUSED` | MESH didn't take it, or took only part of it |
| `<command>` | The command you sent, in lower case, or `?` if you sent none |
| `<text>` | What MESH did or will do next, or why it refused, in words for a person |

The text can have a `|` in it, so split the answer at its first two only.

For example, if player 1 has no Trackball module, MESH answers like this.

```
CMD|profile|p1|module|Trackball
REFUSED|profile|Player 1 has no module named 'Trackball'. The ones there are Main, Spinner and automatic.
```

A module that takes longer than about a second to switch is answered `DONE` while MESH goes on with
it.

```
CMD|profile|p1|module|Spinner
DONE|profile|Player 1's pick is Spinner. MESH is still switching to it.
```

**What MESH refuses**

- A command it doesn't know, or a wrong word in one.
- An animation, a module or a profile it doesn't have. It doesn't check an event's name, so a
  mistyped one is answered `DONE` and does nothing.
- An animation while your lights are paused or turned off, or between games while LEDBlinky has your
  LED controllers. If your lights are still starting, MESH answers `DONE` and plays it when they are
  ready.
- A profile for a device that isn't ticked on Peripherals > Devices, or for a player past **Players
  with devices** there.
- A Panel View asked to show that can't, or `show` while MESH runs [with no
  window](#headless).
- Any command as MESH closes.
- Every command but `show` and `shutdown`, while MESH waits for you to [accept its
  licence](#accepting-the-licence).

**More detail**

- **Slow work.** If a command starts something slow, such as an engine or a device reconnecting, the
  answer comes before it is finished. The text says what happens next.
- **Partly done.** With a hooker program named on Settings > Hardware Control, `CMD|enable` turns
  the lights on, leaves the peripherals off and answers `REFUSED`. `CMD|enable|peripherals` and
  `CMD|peripherals|on` do nothing there and are refused.
- **A profile that can't be saved** is answered `DONE`, and the text says it lasts until MESH
  closes.
- **While MESH starts,** a command waits and is answered once MESH can take it. That can be longer
  than your script waits. A profile waits for up to a minute, and is then refused.
- **You don't have to read the answer.** MESH takes the command either way.
- **Frontend events** get no answer.

## 28.3 From a script

Each of these sends one command, waits up to 2 seconds for the answer and prints it. The first picks
a Sinden profile for player 1, who needs a lightgun ticked on [Peripherals >
Devices](#141-devices). Put your own profile's name in its place. The second turns
MESH's dark theme on, and MESH saves that.

PowerShell:

```powershell
$udp = [System.Net.Sockets.UdpClient]::new([System.Net.IPEndPoint]::new([System.Net.IPAddress]::Loopback, 0))
$udp.Client.ReceiveTimeout = 2000
$mesh = [System.Net.IPEndPoint]::new([System.Net.IPAddress]::Loopback, 8017)
$bytes = [System.Text.Encoding]::UTF8.GetBytes('CMD|profile|p1|lightgun|sinden-software-quiet')
[void]$udp.Send($bytes, $bytes.Length, $mesh)
$from = [System.Net.IPEndPoint]::new([System.Net.IPAddress]::Any, 0)
try { [System.Text.Encoding]::UTF8.GetString($udp.Receive([ref]$from)) } catch { 'No answer' }
$udp.Close()
```

Python:

```python
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.bind(("127.0.0.1", 0))
s.settimeout(2)
s.sendto(b"CMD|theme|dark", ("127.0.0.1", 8017))
try:
    state, command, text = s.recvfrom(65535)[0].decode("utf-8").split("|", 2)
    print(state, text)
except (socket.timeout, ConnectionResetError):
    print("No answer")
```

## 28.4 Who can send

Any program on the same computer can send MESH a command, as it could by running `MESH.exe`. Another
computer can't, as MESH listens on `127.0.0.1` alone. Please send to that address and not to
`localhost`, which can mean another one on some computers.

[Control channel](#275-control-channel-udp-8017) on the command line page lists the
frontend events this port takes too, and what Health Checks says if another program is using it.

---

# 29. Updates, storage and platforms

**Mode: Basic and Advanced.**

| Part | What it covers |
|---|---|
| [Staying current](#291-staying-current) | Updating MESH, its data, its manuals, the MSOP Plugin and Piper, with or without the internet |
| [Where the data lives](#292-where-the-data-lives) | Each folder MESH uses, and its logs |
| [Sharing what you make](#293-sharing-what-you-make) | Offering your colours, profiles and more to every MESH user |
| [Storage modes](#294-storage-modes) | Keeping your settings in your user profile or with MESH |
| [Platforms](#295-platforms) | What to set up on Linux and macOS |

## 29.1 Staying current

MESH checks for updates as it starts, for itself, its data, its manuals, the MSOP Plugin and Piper.

| What | How it updates |
|---|---|
| **MESH** | It asks you first |
| **MESH's data**, such as game colours and profiles | By itself |
| **A correction to the manuals**, made after your version came out | By itself ([Corrected manuals](#corrected-manuals)) |
| **[Piper](#piper-set-up)** and the voice model you use | It asks you first ([Piper and your voice model](#piper-and-your-voice-model)) |
| **The [MSOP Plugin](#msop-plugin)**, its game database and a [hooker program](#hooker-program)'s INI files | From Home's MAME and MSOP box. Once the plugin is installed, **Automatic Updates** on [Emulators > MAME](#194-mame) can do it as MESH starts. You pick the Stable or Beta channel there too |

### MESH itself

If there is a newer MESH, it asks whether to download and install it, and shows what changed. **No**
keeps the one you have. **Yes** downloads it, closes MESH and starts the new one.

**More detail**

- **If MESH starts in the tray or minimised,** it doesn't ask. A notification says an update is
  available. Open MESH and press **Fetch Updates**, and it asks you.
- **Before it closes,** MESH asks [what a close asks](#what-a-close-asks), and you can still call
  the update off. It then releases your devices and closes the programs it started that have
  Auto-Close on.
- **If you start MESH while an update replaces it,** that start ends, so the update can finish. If
  you started the update in MESH, the new one then opens as usual.
- **If a release has no build for your platform,** MESH says so, links to the releases page and
  stays as it is.
- **From the command line,** `-updatemesh` and `-update` update without asking. A
  [headless](#headless) service doesn't update itself.
- **After an update,** [Finish Setting
  Up](#54-finish-setting-up) may open the first time you start
  MESH with its window open, to ask about a program that MESH can now set up. MESH may also ask
  about [new recommended settings](#new-recommended-settings).

### New recommended settings

A new version of MESH can recommend a different value for a setting. MESH leaves yours as it is, and
**New Recommended Settings** opens to ask. It lists each setting that still has the value MESH used
to recommend, with the new value and what it does.

| Button | What it does |
|---|---|
| **Change** | Changes each ticked setting to the new value. They all start ticked, so untick any you want to keep |
| **Keep My Settings** | Changes nothing. Closing the list does the same |

MESH asks once, and you can change any of these settings later on its own page.

**More detail**

- **If you picked the old value yourself,** the setting is listed too, as MESH can't tell. Untick it
  to keep your value.
- **If you keep your value,** MESH asks about that setting again if a later version recommends
  another value.
- **If [Finish Setting Up](#54-finish-setting-up) opens too,**
  it comes first.
- **If MESH starts in the tray or minimised,** the list waits until you open the window. It also
  waits while another program is in front, a game runs, MESH checks for updates or another MESH
  window is open.
- **After you import settings,** MESH may ask again the next time it starts, as the ones you brought
  in can hold older values.
- **A [headless](#headless) service** can't ask, so it changes nothing and names
  each setting in its log.

### Piper and your voice model

If Piper AI Voices is your Voice Engine, MESH asks you when there is a newer Piper or a newer model
of the voice you use. **Piper and Voice Model Updates** opens after MESH starts, and lists each one
with the size of its download.

| Button | What it does |
|---|---|
| **Update Now** | Opens Settings > MESH > Voice Speech and downloads each ticked update there, Piper first. They all start ticked, so untick any you want to keep as it is |
| **Not Now** | Downloads nothing. Closing the list does the same |

MESH asks once about each update. You can still download it later with **Update Piper** or **Update
Voice Model** in [Piper Set-Up](#piper-set-up).

**More detail**

- **Once the downloads end,** MESH asks once whether to prepare your speech lines again, if you have
  any ([Speech Lines](#speech-lines)). You can use MESH while they run. If you
  are on another page when they end, a message there tells you how they went. If MESH is in the tray
  or minimised, a notification does.
- **If a download fails,** Voice Speech gives the reason and you keep what you had. The other one is
  still downloaded. MESH asks about the one that failed the next time it starts.
- **If you cancel,** both stop, and MESH doesn't ask about them again. One already updated stays.
- **If [New Recommended Settings](#new-recommended-settings) opens too,** it comes first.
- **If MESH is in the tray or minimised,** a notification takes the place of the list. MESH doesn't
  ask about those updates again.
- **The list waits** while another program is in front, a game runs, MESH checks for updates or
  updates itself, Piper or a voice model is downloading, or MESH has another window or question
  open.
- **[Fetch Updates](#fetch-updates)** looks for both again, so the list can open then too.
- **If you turn off Update Available or Show MESH Notifications,** on Settings > MESH >
  Notifications, MESH doesn't ask.
- **If you use a Piper you browsed to or put there yourself,** MESH doesn't ask about it or its
  voices.
- **After you import settings,** MESH may ask again about an update you have answered.
- **A [headless](#headless) service** can't ask, so it changes nothing and names
  each update in its log.

### Corrected manuals

If a manual is corrected after a release, MESH downloads the correction and uses it straight away. A
correction is only for the version of MESH you have, so your manuals always match your MESH. Help >
Manuals shows the date they were corrected.

MESH looks for a correction after each start, and when you press [Fetch Updates](#fetch-updates). A
correction to the User Manual is about 32 MB, and you can use MESH while it downloads.

**Corrected Manuals**, on Settings > MESH > Application, turns this on or off. On by default. With
it off, MESH keeps the manuals it has, including any correction it has already downloaded.

**More detail**

- **After you update MESH,** you have the new version's own manuals.
- **If a manual is open in another program,** MESH may not be able to replace it. Help > Manuals and
  the Fetch Updates list let you know. Please close the manual and press Fetch Updates, or start
  MESH again.
- **If you move MESH,** please move its `Docs` folder with it. MESH corrects only the manuals it came
  with.
- **From the command line,** `-fetchcontent` downloads a correction, and its report shows whether it
  did.

### Downloads the developer signed

The MESH developer signs a record of each release, with the size and SHA-256 of its downloads. MESH
checks a new MESH, its data and a newer Piper against that record before it uses them. A correction
to the manuals has a signed record of its own, which MESH checks in the same way.

- A download that doesn't match isn't used, and MESH keeps what it has.
- If no signed record covers a newer MESH, MESH says it could not confirm that the update came from
  the MESH developer. It installs nothing and links to the releases page.
- A newer Piper with no signed record isn't offered. Download Piper then fetches the release that
  MESH carries.

### Fetch Updates

**Fetch Updates** checks again without a restart. It is in the footer, and beside Manual Update
Check on Settings > MESH > Application. You need it if a release came out while MESH was open, or if
MESH started with no network.

It looks for a newer MESH, and for a newer [Piper and voice model](#piper-and-your-voice-model). It
also downloads the plugin's files, the list of supported games, MESH's data and any [correction to
your manuals](#corrected-manuals). The plugin's files, MESH's data and a correction are downloaded again
only where they have changed. A list on the Application page then shows whether each file was
downloaded, already up to date, taken from the cache or failed. Point at a row for the reason. If
there is no newer MESH, it tells you that yours is up to date.

The button turns green for a few seconds once every file has been checked with no fault. If the
check stopped early or a file could not be refreshed, it goes straight back to **Fetch Updates**
instead.

With no network, it uses the files it already has. If the check stops for another fault, it asks
whether to open MESH's releases page in your browser.

### Working offline

MESH keeps what it downloads in its `Cache` folder, so a cabinet with no internet keeps working. The
plugin is there for both channels, so you can also install it or switch channel. The portable
download comes with the cache filled.

**If a download stops part way** as MESH starts, MESH gives up once nothing has arrived for 30
seconds. It then opens with the files it already has.

**If MESH's own data is missing,** such as after a first start with no network, MESH says so and
Health Checks names what is missing. MESH can do very little until the data arrives. Any one of
these brings it in.

- Press **Fetch Updates** while online, or start MESH again.
- Download MESH again from its releases page. The portable download has the data.
- Put the release's `mesh-data.zip` in `Cache`, in [MESH's settings folder](#292-where-the-data-lives),
  and start MESH again.

### What a close asks

MESH asks up to two questions before it closes, updates, imports settings or switches storage mode.

1. **Changes you haven't saved to an encoder board.** It is the question on Control Panel >
   Encoders, without Save Changes Temporarily ([Unsaved changes](#unsaved-changes)).
   **Cancel** calls it off, and MESH stays open.
2. **Windows and pages with unsaved changes.** It names each one, such as the Game Editor, a panel
   layout or the Setup Wizard. **Yes** discards those changes and goes on. **No** goes back to MESH,
   and your unsaved changes stay. If you import settings from the Setup Wizard, it doesn't name the
   wizard, as the import ends it.

**If you press Exit MESH or Restart MESH with the Setup Wizard open,** the wizard asks first, and
MESH goes on closing once you discard its changes. If a window over the wizard has unsaved changes,
such as a panel layout, it asks instead. Press Exit MESH or Restart MESH again after you answer it.
Configure Board is the exception. MESH asks about its board, then goes on to the wizard by itself.

**If MESH is in the tray,** its window comes back to ask about unsaved changes. Any other question
or dialog waiting there is closed, as **Cancel** closes it.

**If a window is still working as you close MESH,** such as a scan adding what it found, MESH stays
open, on screen or in the tray. Close it again once that has finished. If MESH was in the tray, an
update that was ready is called off, and MESH offers it again at its next check.

**If your system shuts down or restarts, or you sign out,** MESH closes without asking, so no
question keeps your PC waiting. It releases your lights and devices first, so for a few seconds
Windows may show MESH as an app it is waiting for. Unsaved changes are lost. The next time MESH
starts, a notification names each window, page or board that had some. If you have turned off **Show
MESH Notifications** or **Problems Detected**, look in `shutdown.log`, which lists them too.

MESH saves its own settings as it closes, without asking. The command `-shutdown` asks nothing, and
lists what wasn't saved in `shutdown.log`. On Linux and macOS, it is the same when you [close MESH
from a terminal](#other-commands).

**If a settings file couldn't be saved,** as another program had it open, MESH says so the next time
it starts, and `shutdown.log` names the file. Your last changes to it may be lost. If the disk is
full or doesn't answer, MESH may not be able to say so.

## 29.2 Where the data lives

MESH keeps everything in one settings folder. To open it, press **Open MESH Settings Folder** on
Settings > MESH > Backup & Restore. It is a MESH folder in your user profile. In [Portable
storage](#294-storage-modes), it is the folder MESH is in, or a MESH folder beside it. On a Wayland
desktop, MESH also keeps [a small file for its hotkeys](#linux) in your user profile.

MESH's data is in two layers, as plain JSON files.

- **Official** is what MESH ships. An update replaces it, so please don't edit it.
- **User** is what you make. If both have the same item, MESH uses yours. Every editor in MESH saves
  here.

Both hold game controls and colours, [output profiles](#output-profile),
[peripheral](#peripheral) and LED controller models, panel layouts, effects,
animations and more.

| Folder | What is in it |
|---|---|
| `Settings` | Your settings, in a file each for MESH, emulators, other programs, lighting, each game's own lighting, your control panel, your peripherals and encoders, and your LED controllers. Your supporter and Commercial keys and [your acceptance of the licence](#accepting-the-licence), `licence-acceptance.json`, are here too. So is `hooker-files.json`, the list of hooker program folders MESH has written INI files in. A Settings Bundle leaves those out |
| `Official` | The data MESH downloads |
| `User` | Everything you make or change, and what MESH learns, such as gauge scales |
| `Compiled` | What MESH builds from Official and User |
| `GamesExportINI` | The INI file MESH writes for each game. You can put packs of INI files, sounds and scripts here. If you change one MESH wrote, MESH copies it to `Backups\Hooker Files` before writing over it |
| `Cache` | Downloads kept for [working offline](#working-offline). None of your data is in it. If you clear it, do so while you have internet, as MESH downloads the files again |
| `Voices` | Piper and its voices |
| `Backups` | Copies MESH kept of other programs' files before it changed them. `Backups\DOFLinx` has those for DOFLinx and DOF, with DOFLinx's Startup shortcut. **Remove**, on [Settings > Hardware Control](#215-doflinx), puts each back if it hasn't changed since. `Backups\ExtraMsopPlugins` has a second copy of the MSOP Plugin that MESH took out of a MAME, for [Restore Extra Copy](#the-mame-settings-files-window). Please keep the folder while MESH's changes are in place |
| `Backups\Hooker Files` | A copy of each file you changed in a hooker program's folder or in `GamesExportINI`, made before MESH replaced or removed it. Each is in a folder for the program, then the date and time. Files in `GamesExportINI` that MESH has no record of writing go in one zip, in `Backups\Hooker Files\GamesExportINI`, before a rebuild of every game first changes them. MESH deletes none of them, so delete the ones you no longer want |
| `Logs` | [MESH's logs](#logs) |
| `Memory Dumps` | What a [freeze](#when-mesh-stops-answering) saved |
| `Licences` | The licence (`LICENCE.txt`), the Contributor and Data Terms (`CONTRIBUTOR-TERMS.txt`) and the third-party notices (`THIRD-PARTY-NOTICES.txt`). MESH writes all three again at each start |
| `Docs` | The manuals as PDFs in `Docs\Manual`, and this one as web pages in `Docs\Wiki`, with the [Hooker Program Compatibility Matrix](HOOKER-COMPATIBILITY-MATRIX.md). [Corrected manuals](#corrected-manuals) go here too |

An update leaves User alone, except for `User\events\output_fallback_aliases.json`. MESH makes that
file, and makes it again when it ships a newer one.

MESH's own folder has `Tools`, for the State Output Simulator and its guide. On Windows it also has
the memory dump tool, and `Frontend` with the stand-in LEDBlinky.exe.

### Logs

**To report a bug,** press **Export MESH Logs and Settings** on Settings > MESH > Backup & Restore
or on Health Checks. It puts the logs and your settings in one .zip, without your keys and tokens,
and takes out your account and computer names. **Export MESH Logs** has the logs alone. Open an
issue on MESH's GitHub with the Bug Report form, and attach the .zip. If you aren't sure it is a
bug, please ask on MESH's Discord server first.

| Log | What it tells you |
|---|---|
| `crash.log` | Each crash, and each fault MESH carried on from, with the build it happened in. For a crash, it shows whether your devices were released. A start stopped by a missing or damaged library is here too |
| `launch.log` | A start that ended before a window showed, and a frontend's call that opened MESH |
| `freeze.log` | Each time MESH stopped answering, and the memory dump that goes with it |
| `shutdown.log` | How each device, and DOFLinx, was released at a close or an update, and what it answered, settings not saved in time, the windows, pages and boards left unsaved when MESH closed without asking, and an update that couldn't replace MESH |
| `peripherals.log` | Your peripherals, with force feedback |
| `lighting.log` | Each lighting pass that failed, and what stopped the lighting |
| `lightgun-software.log` | Each time MESH started, closed or left running a gun's software, and the result of Apply Recommended Sinden Settings |
| `light-restore.log` | How MESH found each light before it changed it, and each one put back, since MESH started |
| `led-map-wipes.log` | Each time an LED map was saved empty and what saved it, or your LED controllers couldn't be read |
| `panel-view.log` | Each time Panel View was asked for and didn't show, and why |
| `panel-modules.log` | Each change to a [panel module](#panel-module), and why one failed |
| `read-aloud.log` | What MESH read aloud, and why a reading stopped or didn't start |
| `setup-wizard.log` | Each Set Up, from the wizard or from Home, with its result |
| `headless.log` | What a headless service did, each question it couldn't ask, why port 8017 didn't open, and what MESH can't write to if it can't save your settings. On Windows, each notification it couldn't show is here too |
| `notifications.log` | On macOS, each change in how MESH shows notifications, and why |
| `mesh-keys.log` | A start where MESH couldn't read its own list of withdrawn keys |
| `updater-error.log`, `headless-last-run.txt` | The error that ended a command-line run, and the report of the last one |
| `performance.log` | Timings, with `-debug` and `-perflog` ([The command line](#27-the-command-line)) |
| `list-presses.log` | Each press in a dropdown's list, in debug mode |
| `GameEvents`, `DeviceMonitor` | The monitors' older lines, with Extended Export History on. MESH deletes them as it closes, and Export MESH Logs leaves them out. To keep them, export from the monitor first |

**More detail**

- Two more logs are where their files are made, `Compiled\msop\compile_log.txt` and
  `GamesExportINI\MESH_Hooker_INI_Compiler_Summary.txt`. An export has both.
- In Portable storage, an export also has the logs an earlier Standard session left.
- A simulated run has its own settings folder. Its `simulated-run.log` names each time it kept a
  real device out. With `ledblinky`, it also says what MESH would have started LEDBlinky with.

### When MESH stops answering

Please wait for MESH to answer, or close it. Then send **Export MESH Logs** with your report, as
`freeze.log` says what MESH was doing.

On Windows, MESH also saves a memory dump if it stops for 10 seconds, which shows where in its code
it was stuck. It is a few MB, and MESH keeps the newest three. An export never includes one, as it
can hold whatever was in memory. `export.log` in the .zip names any you have, so you can send one if
you are asked to.

**Save a Memory Dump When MESH Freezes** turns this on or off, on Settings > MESH > Backup &
Restore. On by default. **Open Memory Dumps Folder** is beside it. A released MESH can't save one on
Linux or macOS, so the switch is greyed there.

**More detail**

- `freeze.log` has each time MESH stopped for a second or more, with the page and your last click.
  From 5 seconds, it adds the open windows, the running game and each engine, and more lines follow
  until MESH answers.
- While MESH starts, only a stop of over 30 seconds is noted.

## 29.3 Sharing what you make

If you have fixed a game's colours, or set up a device MESH didn't know, you can offer it for MESH's
official data. Once it is accepted, every copy of MESH gets it with its next data update. Yours
stays in your User folder too.

1. On Settings > MESH > Backup & Restore, press **Submit for Inclusion**.
2. Tick what you want to share, and add your name and a note if you like.
3. Press **Save and Open the Form**, and pick where to save the file. MESH opens the Data Submission
   form on its GitHub page, and the file's folder.
4. On the form, attach the file and say what it is. You can also say how you tried it, and give a
   name to be credited in MESH, its changelog and the file itself. Name anything you took from
   someone else, with its licence.
5. Tick the permission line and send it.

![Submit for Inclusion with a game's colours ticked.](manual/images/submit-for-inclusion.png)

You need a free GitHub account for the form. MESH sends nothing by itself, and each submission is
reviewed before it is accepted.

| What you can share | Where you make it |
|---|---|
| Game colours and controls, with their names and notes | [Game Controls & Colours](#11-game-controls--colours) |
| Peripheral profiles | [Peripheral Models](#143-peripheral-models), Advanced only |
| [LED controller](#led-controller) profiles | [LED Controller Models](#155-led-controller-models), Advanced only |
| Output profiles | [Output Profiles](#84-output-profiles) |
| Panel layouts | [Panel Layout](#91-panel-layout) |
| Effects and lighting animations | [Effect Stacks](#17-effect-stacks) and [Animations](#153-animations) |
| Combos | [Combo Editor](#127-the-combo-editor) |

**An effect** takes any animation of yours that it plays with it. **A combo** does too, and has its
own **Submit for Inclusion**, in the Combo Editor, which opens the same form.

**The terms.** You offer it under the MESH Contributor and Data Terms. The line beside each Submit
for Inclusion names them, and their title opens them. MESH keeps a copy in its Licences folder, as
`CONTRIBUTOR-TERMS.txt`. If it can't write the copy, the link opens the terms on GitHub.

## 29.4 Storage modes

**MESH Storage Mode**, on Settings > MESH > Application, says where the settings folder is.

| Location | Where it is | When to use it |
|---|---|---|
| **Standard** | A MESH folder in your user profile. On Windows, it is `%APPDATA%\MESH` | On most PCs. MESH itself can be anywhere |
| **Portable** | For the portable download, the folder MESH is in. For any other, a `MESH` folder beside it | On a cabinet's drive or a USB stick you move between PCs |

When you switch, MESH asks first, then asks [what a close asks](#what-a-close-asks) and restarts.

- **Going to Portable** copies your data, and leaves the Standard copy where it was. It replaces any
  `MESH` folder already beside MESH.
- **Going to Standard** moves your data back. It replaces the Standard copy, and removes the folder
  beside MESH. The portable download can't switch while it keeps its settings in the folder it is in.

**To use Standard with the portable download:**

1. Copy only the MESH program and its `Docs` and `Tools` folders to a folder that has no `MESH` folder
   in it.
2. Start MESH there. It downloads its data again, so it needs the internet once.
3. Bring your settings in with [Import from a MESH Folder](#settings-bundle).

**To replace a portable MESH with a newer one,** and keep your settings as they are:

1. Close MESH.
2. Unpack the portable download somewhere else.
3. Copy everything in the download over the folder MESH is in. On Windows, that is everything inside
   the download's `MESH` folder.

Please don't copy the portable download of v1.0.0 or before over a newer MESH. Its blank `mesh.json`
replaces yours, and MESH's own settings go back to their defaults.

**More detail**

- MESH starts in Portable by itself if there is a MESH folder beside it, or if it is in a folder
  that has `MESH-portable.txt` or `Settings\mesh.json`. The portable download has
  `MESH-portable.txt`. On Windows, it can also do so [in the MSOP Configurator's
  folder](#coming-from-the-msop-configurator).
- If MESH is in Standard, a portable download unpacked beside it is left alone until you open it. Once
  you do, both use the settings in the download's folder, so please unpack it somewhere else.
- If both the folder MESH is in and a `MESH` folder beside it have settings, MESH uses the `MESH`
  folder's. If that one has `MESH-portable.txt` too, MESH uses those in the folder it is in. You can
  bring the others in with [Import from a MESH Folder](#settings-bundle). [Health
  Checks](#221-health-checks) and `headless.log` name the folder MESH isn't using.
- A portable copy on a network share can make MESH pause as it starts.
- If MESH can't switch, such as when it can't write to the folder, it says why.
- If MESH can't make its `Logs` folder beside your settings, it doesn't start, and a message names
  the folder it can't write to. That happens to a new portable MESH in `Program Files` or on a
  read-only drive, and on Linux where the folder belongs to another user, such as `root`. Give your
  account permission to write there, or copy a portable MESH to a folder of your own.
- If you lock the folder once MESH is set up, MESH still starts, on the settings it has. It can't
  save what you change. On Windows, it can't save to a settings file you have marked read-only
  either. [Health Checks](#221-health-checks) names what MESH can't write to, and
  so does the console of `-headless`.

## 29.5 Platforms

MESH is made to be the same on Windows, Linux and macOS. Outputs sent as Windows messages,
TeknoParrot and LEDBlinky are for Windows alone, as no other system has them. MESH works with
DOFLinx and DOF on Windows alone, though DOFLinx has a Linux version too. Dolphin Integration works
on Windows and Linux, but not on macOS.

| Platform | The build to use |
|---|---|
| Windows on a 64-bit or 32-bit PC | The newest release |
| Linux on a PC, or on 64-bit or 32-bit Arm | The newest release |
| macOS and Windows on Arm | None yet. A later version brings one |

If you start MESH while it is already running, the open window shows, even if it was hidden. A MESH
you started with `-headless` has no window to show ([Headless service
mode](#276-headless-service-mode-batocera-and-other-appliance-systems)).

### Linux

**What MESH needs.** Your system must have glibc 2.35 or later, which Ubuntu has from 22.04 on.
MESH can't start on an older system.

MESH also needs these, and most desktops have them already.

| Library | On Ubuntu 24.04 |
|---|---|
| ICU, for sorting, dates and numbers in your language | `libicu74` |
| OpenSSL 3 | `libssl3t64` |
| X11, with ICE and SM | `libx11-6`, `libice6`, `libsm6` |
| Fontconfig and FreeType | `libfontconfig1`, `libfreetype6` |
| The C++ runtime | `libstdc++6` |
| zlib | `zlib1g` |

MESH starts without ICU, and Health Checks then says it is missing. Without OpenSSL it can't start,
and says so.

On a Wayland desktop, MESH's window also needs XWayland. A MESH you start with `-headless` doesn't
([Headless service
mode](#276-headless-service-mode-batocera-and-other-appliance-systems)).

A Wayland desktop gives a hotkey only to a program it knows. While you have a [Panel View
Hotkey](#panel-view) or a [Read Again Hotkey](#reading-aloud)
set there, MESH keeps a small file at
`~/.local/share/applications/io.github.djglitch.MESH.desktop`. It adds nothing to your menus, and
MESH removes it once you clear both. If you delete MESH with a hotkey still set, please delete that
file too. MESH's icon is in `~/.local/share/mesh`, and that folder can go with it.

**What MESH uses.** Health Checks says if the one for sounds, notifications or speech is missing.

| For | It needs |
|---|---|
| Sounds, and speech by Piper or another program | `aplay` or `paplay` |
| Notifications | `notify-send` |
| Speech by System Voices or an INI file | `spd-say` |
| Serial guns | Your user in the `dialout` group, or `uucp` on some distributions |
| The tray icon on GNOME | The AppIndicator extension |

If your desktop has no tray, [Background Services](#background-services) tells
you where MESH goes when you minimise or close it.

**A USB HID board** needs a udev rule before MESH can open it. Without one, LED Controllers,
Encoders, Query Board and Health Checks say MESH has no permission to read the board, and give you
the lines to add.

1. Put the lines in a file with a name that sorts before `73-seat-late.rules`, such as
   `/etc/udev/rules.d/70-mesh-board.rules`.
2. Run `sudo udevadm control --reload-rules`.
3. Unplug the board and plug it in again.

There is one line for each of the board's USB IDs, with the IDs in lower case hex. A Brook x RPEG
has two. This one is for vendor ID d209 and product ID 0420.

```
KERNEL=="hidraw*", ATTRS{idVendor}=="d209", ATTRS{idProduct}=="0420", TAG+="uaccess", MODE="0660", GROUP="input"
```

**More detail**

- The rule lets in the user at the desktop, and anyone in the `input` group. If you run MESH over
  SSH, as a service or headless, add that user to `input`.
- A GP2040-CE has a rule file of its own, `docs/linux/70-mesh-gp2040ce.rules` in the MESH
  repository. Copy it to `/etc/udev/rules.d/`, then do steps 2 and 3. It opens only the board's
  lighting interface, so its keyboards stay closed, and so does its controller in Keyboard and
  Generic HID modes.
- If you set a USB ID override in the GP2040-CE's web configurator, its ID changes. Add a line for
  the new one.

### macOS

MESH needs macOS 14 or later.

1. The download holds MESH.app. Move it to Applications and open it.
2. The first time, macOS says it can't check the app, as MESH isn't notarised. Open System
   Settings > Privacy & Security and choose **Open Anyway**.

If macOS says the app is damaged, run this in Terminal.

```
xattr -dr com.apple.quarantine /Applications/MESH.app
```

**Notifications.** macOS asks whether MESH may show them the first time MESH.app starts. If they are
off for MESH in System Settings > Notifications, none show, and Health Checks says so while Show
MESH Notifications is on.

**The portable bundle** is a plain folder that you start from a terminal. Its notifications come
from Script Editor.

---

# 30. Frequently asked questions

The link at the end of each answer has the detail.

| Section | What it answers |
|---|---|
| [Games](#301-games) | Why a game does nothing, and which emulators work |
| [Frontends](#302-frontends) | Whether you need one, and how MESH works with it |
| [Lightguns, wheels and gamepads](#303-lightguns-wheels-and-gamepads) | Recoil, a gun's light and force feedback |
| [Lights](#304-lights) | Dark buttons, mapping and a game's colours |
| [Other programs](#305-other-programs) | LEDBlinky, DOFLinx, MAMEhooker and Pixelcade |
| [Setting up](#306-setting-up) | The Setup Wizard, modes and voices |
| [Settings, backups and portable mode](#307-settings-backups-and-portable-mode) | Where your settings are, and how to back them up or reset them |
| [Updates and platforms](#308-updates-and-platforms) | How MESH updates, and where it runs |
| [Cost, licence and the Supporter Edition](#309-cost-licence-and-the-supporter-edition) | What MESH costs, who may use it, and keys |
| [Logs, bug reports and questions](#3010-logs-bug-reports-and-questions) | How to get help |

## 30.1 Games

### Why does MESH do nothing in my game?

It is usually one of these.

- The game sends no [outputs](#outputs), so MESH doesn't know what happens in it.
- MESH doesn't know which game is running.
- Your devices are set to another program on Settings > Hardware Control.
- A device isn't set up yet.

The checklist takes each in turn ([When MESH does nothing in a
game](#35-when-mesh-does-nothing-in-a-game)).

### How can I tell whether a game sends outputs?

1. Start MESH and open Diagnostics > Output Monitor.
2. Start the game and play it for a little.

If the log fills with lines, the game sends outputs. If Active Game has its name and no lines
follow, it sends none. One line as it starts, tagged Frontend, is only your frontend naming the
game.

Some emulators send nothing until you turn their outputs on, such as TeknoParrot, Supermodel and
Flycast, so please check that first ([Checking whether a game sends
outputs](#33-checking-whether-a-game-sends-outputs)).

### How does MESH know which game is running?

A game that sends outputs tells MESH its name. A [frontend](#frontends) you have
set up in MESH names every game it starts. Home's Game Monitor shows the game, and its **Source**
row says how MESH heard of it ([How MESH knows which game is
running](#31-how-mesh-knows-which-game-is-running)).

### Should MESH be running before I start a game?

Yes, please start MESH first. On a cabinet, turn on **Start MESH Automatically on Login** on
Settings > MESH > Startup & Background.

If a MAME game is already running, pause it and unpause it, so the [MSOP
Plugin](#msop-plugin) can find MESH ([If MAME starts before
MESH](#if-mame-starts-before-mesh)).

### Which emulators does MESH work with?

| Emulator or program | What MESH gets from it |
|---|---|
| **MAME**, standalone | Outputs from the MSOP Plugin for the games on Games > MSOP Games, and MAME's own for many others |
| **TeknoParrot, DemulShooter, U-Shoot, Flycast, Keisho, Supermodel, the Namco 2x Systems programs, Dolphin (Nixxou), DuckStation (Nixxou), PCSX2 (Nixxou)** | The outputs they send |
| **Dolphin, PCSX2, Flycast** | Some lightgun games send no outputs. Turn on the emulator's switch on Emulators, and MESH reads their shots and ammo from memory. PCSX2 needs its own PINE setting on too, and MESH then follows its pause |
| **RetroArch** | The game from your frontend, its platform from RetroArch's playlists, and when it is paused |

Some of these work on Windows only. See [The Emulators tab](#19-the-emulators-tab) for each, and
[Which emulator to use](#34-which-emulator-to-use) for the best one for
each platform.

### Does MESH work with RetroArch?

Partly. MESH lights a RetroArch game in its colours when your frontend starts it, but most RetroArch
games don't make MESH react as you play. Its cores send no outputs, except for the Flycast core and
[Recalbox's `mame0278` core](#recalbox).

For recoil, rumble and lights that react to a MAME game, please use standalone MAME with the MSOP
Plugin ([RetroArch](#195-retroarch)).

### Why does my TeknoParrot game do nothing?

Its **Enable Outputs** setting in TeknoParrot is probably off. On Emulators > TeknoParrot, turn the
switch on and choose your TeknoParrot folder. Then close TeknoParrot and press **Set Up**, which
turns Enable Outputs on in each game that has it. Health Checks names any game that still has it off.

If it is a lightgun game, it may need another program. MESH gets most of their outputs from U-Shoot or
DemulShooter ([TeknoParrot](#1913-teknoparrot)).

### What happens in a game that has no output profile?

MESH uses the outputs it knows by name, and leaves the rest. Your guns and force feedback devices
stay with the game until such an output comes for them.

If the game sent any outputs, it is on Games > Output Profiles as SEEN once it ends. There you can
set what each of its outputs does ([Games MESH has seen](#games-mesh-has-seen)).

## 30.2 Frontends

### Do I need a frontend?

No. MESH follows a game that sends outputs without one. A frontend adds the games that send none, so
they light in their [game colours](#game-colours) ([Setting up your
frontend](#274-setting-up-your-frontend)).

### Which frontends does MESH work with?

They are all on Settings > MESH > Frontend, with the steps for each ([Four ways
in](#four-ways-in)).

| Marked | Frontends | What it means |
|---|---|---|
| **Official** | LaunchBox and BigBox | They are tested with MESH |
| **Experimental** | HyperSpin, RetroFE, CoinOps, ES-DE, RetroBat, Batocera, Recalbox, Attract-Mode and others | The steps come from the frontend's own documentation. [Batocera](#batocera) and [Recalbox](#recalbox) have been tried in a virtual machine too |

### Does MESH close when I quit my frontend?

It stays open, ready for when you start your frontend again. Your lights play MESH's shutdown
animation, then stay dark until your frontend is back or a game starts. You can keep them lit instead
with [When the Frontend Closes](#182-startup--shutdown).

If you want MESH to close too, turn on **Close MESH When the Frontend Closes** on Settings > MESH >
Frontend ([Frontend](#frontend-1)). MESH then puts out its lights and releases your
devices first. If your MESH closes and you want it to stay open, turn that off.

PinballX, GameEx, MaLa and AtomicFE don't tell MESH when they close, so MESH stays open after them,
and your lights stay as they are.

### How do I check that MESH hears my frontend?

Diagnostics > Frontend Monitor shows each call from your frontend, newest first. Your frontend's
steps on Settings > MESH > Frontend also end with when MESH last heard from it, and Home's Game
Monitor has a Frontend row ([What MESH has heard](#what-mesh-has-heard)).

## 30.3 Lightguns, wheels and gamepads

### Which lightguns does MESH support?

The table in The Peripherals tab lists each gun, and what MESH drives on it ([The lightguns MESH
supports](#the-lightguns-mesh-supports)).

The profiles for the RetroShooter RS3 Reaper, and for the Sinden through its own software, are
**Official**, as they are tested on the gun. The others are **Experimental**.

### Why does my gun not recoil?

Press a recoil test on Diagnostics > Live Tests. If the gun kicks there, the gun is set up, so look
at the game instead.

If it doesn't kick, check these.

- Settings > Hardware Control has MESH driving your [peripherals](#peripheral).
- The gun is ticked and set up for its player on Peripherals > Devices.
- A Sinden set to use its own software has that software open, with recoil on in it ([Sinden
  Software](#218-sinden-software)).

A few guns have no recoil to test, such as an AimTrak, or a Sinden on its silent profile
([Devices](#141-devices)).

### Why does my gun recoil at every trigger pull outside a game?

MESH leaves your guns alone between games, so each keeps its own trigger recoil and lighting. To
stop that, and have MESH light them then too, turn on **MESH Holds Lightguns Between Games** on
Peripherals > Settings ([Device Behaviour](#device-behaviour)).

### Why is my lightgun's light off between games?

As a game ends, MESH puts out the gun's light and releases the gun. What the light does next is up
to the gun, and on some it stays off. To have MESH light it between games, turn on **MESH Holds
Lightguns Between Games** on Peripherals > Settings ([Device
Behaviour](#device-behaviour)).

### Why does force feedback do nothing?

It needs a game that sends outputs. Your wheel, pedals, gamepad or joystick also has to be ticked
for its player on Peripherals > Devices, with a profile that fits it.

The device's status there says what is missing. **Not connected** means MESH sees no game controller
at all. **No match** means that none fits the profile, that its Device Index is past the last one
that fits, or that MESH couldn't open the one that does. The force feedback tests on Diagnostics >
Live Tests turn a wheel or shake a gamepad with no game running ([Each device's
settings](#each-devices-settings)).

### Why does a game MESH doesn't know get no force feedback?

MESH may be holding your devices, as only one program can drive a wheel at a time. It does so if you
turned on **MESH Holds Force Feedback Devices Between Games** on Peripherals > Settings, which is
off by default. With it off, your devices are free when no game that MESH drives is running ([Device
Behaviour](#device-behaviour)).

### A game drives its own guns or force feedback. Can MESH leave them alone?

Yes. Add the game to **Games That Control Their Own Peripherals** on Peripherals > Settings, and
pick Lightguns, Force Feedback or both. MESH then leaves those devices to the game, and still drives
the other kind ([Device Behaviour](#device-behaviour)).

### Is my I-PAC, GP2040-CE or Brook x RPEG a peripheral?

No. It is an [encoder](#encoder), which is part of your control panel, so set it
up on Control Panel > Encoders. If it has LEDs, it is also an [LED
controller](#led-controller), so add it on Lighting > LED Controllers too
([Encoders](#13-encoders)).

## 30.4 Lights

### Which LED controllers does MESH support?

| Connection | LED controllers |
|---|---|
| **Your network** | WLED, ESPHome, Philips Hue, Home Assistant, Nanoleaf and Art-Net devices, and Pixelcade Pulse strips |
| **USB** | GP2040-CE, Brook x RPEG, Ultimarc PacLED64 and PacDrive families, LED-Wiz, Pinscape and others |
| **Serial** | A strip, which you add by its model |

**Scan LED Controllers** finds those on your network and USB. See [Comparing the
controllers](#166-comparing-the-controllers) for all of them.

### Why do my buttons stay dark?

Press **Test Mapped Lights** on Home, which flashes each mapped light in turn.

If they don't flash, check these ([Add and Map LED
Controllers](#162-add-and-map-led-controllers)).

- **Lights the LED Controllers** on Settings > Hardware Control has MESH in it.
- The controller is on Lighting > LED Controllers, with its switch on.
- Each light is tied to its control.

If they flash but stay dark in a game, check that Home's Game Monitor names the game. Then look at
**Enable Game Colours** and **Games Missing Colours** on Lighting > Settings. If they are dark only
between games, look at **Idle Animation** there ([Lighting Settings](#18-lighting-settings)).

### What is the quickest way to set up a control panel?

Press **Set Up Panel**, the green button on Control Panel > Panel Layout. It takes you through six
steps, from describing your panel to checking each control, and opens on the first one you haven't
done ([Set Up Panel](#10-set-up-panel)). It works whether or not your controls have lights.

### What does Map Lights to Controls do?

It ties each light to the control it is under. MESH lights one light at a time, and you press the
button that is lit. If MESH can't hear that control, such as a trackball, click it on the picture
instead. Please do [Map Inputs to Controls](#105-map-inputs-to-controls) first, unless
your board filled in the Input Map for you. Without one, you click each control on the picture ([Map
Lights to Controls](#map-lights-to-controls)).

### Why does a light react to the wrong player?

Check **Reacts To** for that light in Edit Lights. It picks the player that the light reacts to. The
control over the light decides its colour in a game, and not its player ([Which player a light
belongs to](#98-which-player-a-light-belongs-to)).

### A game's colours are wrong or missing. Can I change them?

Yes, on Control Panel > Game Controls & Colours. MESH uses your colours over its own.

**Games Missing Colours**, on Lighting > Settings, is for a MAME game with no colours of its own.
Most other platforms have a default of their own ([Game Controls &
Colours](#11-game-controls--colours)).

## 30.5 Other programs

### Can I keep LEDBlinky or DOFLinx beside MESH?

Yes, on Windows, and both are on Settings > Hardware Control.

- **[LEDBlinky](#ledblinky-2)** can light your LED controllers between games while
  MESH does so during play, or the other way round.
- **DOFLinx** can light the MAME games it has a file for, and MESH lights the rest.

Please have only one program drive a device at a time ([Working with external hooker
programs](#26-working-with-external-hooker-programs)).

### Can I keep MAMEhooker and my INI files?

Yes, in either of two ways. You choose on Settings > Hardware Control
([Hardware Controller](#211-hardware-controller)).

- **MESH runs your INI files itself,** with MAMEhooker packs too.
- **MESH writes the files** for MAMEhooker, OutputHooker or QMamehook, and that program drives your
  peripherals. Press **Hooker INI Game Files** in INI Files there, which shows in Advanced. Each
  program can drive only some lightguns ([Lightguns in each
  program](#lightguns-in-each-program)).

Hook Of The Reaper plays from game files of its own, which come with the MSOP Plugin ([Using an
external program](#using-an-external-program)).

### Does MESH work with Pixelcade?

Yes. MESH shows the game on the marquee through Pixelcade's own software, pixelweb, and a Pulse
strip is an LED controller. Turn it on in the Setup Wizard, or on Settings > Hardware Control >
Pixelcade ([Pixelcade](#217-pixelcade)).

### Can a script or another program control MESH?

Yes. A script can run `MESH.exe` with a command while MESH is open. A program on the same computer
can send the same commands to `127.0.0.1:8017` over UDP. MESH answers each one with what it did, or
why it refused ([The control port](#28-the-control-port)).

## 30.6 Setting up

### Can I run the Setup Wizard again?

Yes, at any time, from Home or from Settings > MESH. It opens with your settings filled in, and most
of them change only when you press **Finish** ([The wizard, step by
step](#52-the-wizard-step-by-step)).

### What do Basic and Advanced mode change?

Only what MESH shows. Basic has what you need to run your games, players and lights. Advanced adds
finer settings, the editors for events and models, and the tools for other programs. What you set in
Advanced keeps working in Basic ([Basic and Advanced mode](#6-basic-and-advanced-mode)).

### How do I have MESH read a game's controls aloud?

Turn on **Read Control Labels Aloud After a Game Launches**, on Settings > MESH > Voice Speech or in
the Setup Wizard. MESH then reads each game's controls as it starts, by the names you chose under
Control Labels ([Voice Speech](#voice-speech-1)).

### What are Piper voices, and what does Set Up Piper do?

Piper is a separate program that reads aloud on your computer, with voices made for it. On
Settings > MESH > Voice Speech, or in the Setup Wizard, pick **Piper AI Voices** as the Voice Engine
and press **Set Up Piper**. It downloads Piper and a voice model to start with, and picks that
voice. **Download a Voice Model** has the rest ([Piper Set-Up](#piper-set-up)).

### Does Piper update by itself?

No. MESH asks you once about each new Piper, and about a newer model of the voice you use ([Piper
and your voice model](#piper-and-your-voice-model)). **Update
Piper** and **Update Voice Model** on Settings > MESH > Voice Speech do the same whenever you like.

### Why does a Piper voice take a while to speak?

The first time a line is needed, Piper has to make it, and a high quality voice takes longer than a
medium one ([Voice](#voice)). **Prepare Speech Lines for My Games** makes them
ahead of time ([Speech Lines](#speech-lines)).

## 30.7 Settings, backups and portable mode

### Where does MESH keep my settings?

In its settings folder. Press **Open MESH Settings Folder**, on Settings > MESH > Backup & Restore,
to open it. It is a MESH folder in your user profile. In portable mode, it is the folder MESH is in,
or a MESH folder beside it ([Where the data
lives](#292-where-the-data-lives)).

### What is portable mode?

It keeps your settings with MESH, for a cabinet's drive or a USB stick. The portable download starts
this way. For any other, set **MESH Storage Mode** to Portable on Settings > MESH > Application. MESH
copies your data to a `MESH` folder beside it and restarts ([Storage
modes](#294-storage-modes)).

### How do I back up my setup or move it to another PC?

1. Press **Export MESH Settings Bundle** on Settings > MESH > Backup & Restore. It puts your
   settings and what you have made in MESH in one .zip.
2. On the other PC, press **Import MESH Settings Bundle** there, or on the Setup Wizard's first
   step. It replaces the settings on that PC, after asking, so export those first if you want to
   keep them.
3. MESH closes. Start it again.
4. MESH then lists the programs to set up on that PC, such as RetroArch and the MSOP Plugin ([Finish
   Setting Up](#54-finish-setting-up)).

The bundle leaves out your supporter key and any Commercial key, so please add each again from its
email. It also leaves out INI files, sounds and scripts you put in `GamesExportINI` yourself, so
copy those over ([Backup & Restore](#backup--restore)).

### Will an update overwrite what I have made?

No. What you make goes in MESH's User folder, and an update replaces only the Official one ([Where
the data lives](#292-where-the-data-lives)).

MESH keeps your settings too. If it now recommends a different value for one, it [asks you
first](#new-recommended-settings).

A [hooker program](#hooker-program)'s own folder is different, as an update of the
MSOP Plugin writes INI files there. If you changed one, MESH copies it to `Backups\Hooker Files`
before it replaces or removes it.

### How do I put my settings back to their defaults?

- **For one section,** press **Revert to Defaults** at its foot. It lists what it would change and
  asks first.
- **For everything,** close MESH and run `MESH.exe -resetsettings`. It saves a bundle of your
  settings first, which can bring it all back. Your LED controllers and your lighting changes for
  games are removed. Your control panel, peripherals and lighting settings go back to their
  defaults, so you set them up again. The colours, profiles and effects you have made stay
  ([Settings, frontends and tools](#settings-frontends-and-tools)).

## 30.8 Updates and platforms

### How does MESH update?

MESH checks as it starts. If there is a newer version, it shows what changed and asks whether to
install it. If MESH started in the tray or minimised, a notification tells you instead. To check
again without a restart, press **Fetch Updates** in the footer. MESH installs only what the MESH
developer has signed ([Staying current](#291-staying-current)).

### Does MESH need an internet connection?

No. It needs one only for updates and other downloads, and it keeps those for when you are offline.
For a cabinet that is never online, use the portable download, which has MESH's data and the MSOP
Plugin with it ([Working offline](#working-offline)).

### Does MESH run on Linux and macOS?

Yes on Linux, on a PC or an Arm board such as a Raspberry Pi. macOS has no build yet, and a later
version brings one.

MESH works with a few things on Windows only, such as TeknoParrot, DOFLinx and LEDBlinky
([Platforms](#295-platforms)).

## 30.9 Cost, licence and the Supporter Edition

### What does MESH cost?

Nothing for personal use, and every feature works the same in every edition. A business needs a MESH
Commercial Licence ([The Supporter Edition](#24-the-supporter-edition)).

### Who may use MESH?

- **At home.** Anyone may use MESH for personal use with their household and guests, on the
  computers and cabinets they own or control.
- **To test it.** Any organisation may test MESH once for 30 days. After that it needs a MESH
  Commercial Licence or the MESH developer's permission by email. The test is for its own use only,
  and not for a venue's floor, a customer's cabinet or earning money.
- **For a business.** A business, a venue or a paid installer that uses MESH commercially needs a
  MESH Commercial Licence or the MESH developer's written permission.

A museum, school, registered charity or non-profit community club may ask for permission by email
for non-commercial use, and a supplier may ask for permission as a hardware partner to test and
support its own products with MESH.

The full licence is in Help > About, under Licence ([About](#231-about)).

### Why does MESH ask me to accept the licence?

It asks once for each settings folder, in the Setup Wizard or as it starts, and again only if the
licence changes. Your answer stays on this PC, and MESH sends nothing ([Accepting the
licence](#accepting-the-licence)).

### What is the Supporter Edition?

It is MESH with a supporter key, the MESH developer's thanks to those who tip to support MESH. It
adds a few extras, such as a gold mark, a thank-you by name and the Supporter Special light show.
You don't need one to use any feature ([How it differs from the Standard
Edition](#241-how-it-differs-from-the-standard-edition)).

### How do I get a supporter key and add it?

1. Press **Donate / Tip** in Help > About and tip on the MESH developer's Ko-fi page.
2. The MESH developer emails you your key. You get one from your first tip.
3. Press **Add Supporter Key** in Help > About, then **Paste Key** or **Open Key File** ([How to get
   it](#242-how-to-get-it)).

### Do I need to add my key again after an update?

No. MESH keeps it through every update. You need to add it again only on another PC, as a Settings
Bundle leaves it out ([How to get it](#242-how-to-get-it)).

## 30.10 Logs, bug reports and questions

### Where are the logs?

In the `Logs` folder of MESH's settings folder. To put them all in one .zip, press **Export MESH
Logs** on Diagnostics > Health Checks, or on Settings > MESH > Backup & Restore
([Logs](#logs)).

### How do I report a bug?

1. Press **Export MESH Logs and Settings**, beside Export MESH Logs. The .zip leaves out your user
   folder's name, your device tokens and your keys.
2. Open an issue on MESH's GitHub with the Bug Report form, and attach the .zip
   ([Logs](#logs)).

### What should I do if MESH stops answering?

Please wait for it to answer, or close it. Then send **Export MESH Logs** with your report, as
`freeze.log` says where MESH stopped ([When MESH stops
answering](#when-mesh-stops-answering)).

### Where can I ask a question?

On MESH's Discord server, where you can also talk about MESH with other users. To open it, press the
Discord icon in the footer, or **Discord** in Help > About ([About](#231-about)) or on
the tray icon's menu.

---

# 31. Words MESH uses

MESH has a few words of its own. Each has a link to the page that says more.

| If it is about | See |
|---|---|
| **A game** | [Game colours](#game-colours), [Game events](#game-events), [Output profile](#output-profile), [Outputs](#outputs), [Platform](#platform) |
| **Your devices** | [Control panel](#control-panel), [Encoder](#encoder), [Input Map](#input-map), [LED controller](#led-controller), [Model](#model), [Panel module](#panel-module), [Peripheral](#peripheral) |
| **Lights** | [Attract animation](#attract-animation-1), [Effect stack](#effect-stack), [Idle](#idle), [Standby](#standby) |
| **How MESH runs** | [Basic and Advanced mode](#basic-and-advanced-mode), [Engines](#engines), [Handover](#handover), [Hardware Control](#hardware-control), [Headless](#headless), [Official and User](#official-and-user), [Portable](#portable) |
| **Other programs** | [Frontends](#frontends), [Hooker program](#hooker-program), [LEDBlinky](#ledblinky-2), [MSOP Plugin](#msop-plugin) |

### Attract animation

What your lights play once your frontend's screensaver starts, or once MESH has heard nothing from a
game or your frontend for a time you choose, as an arcade machine does to draw players in. Until
then they show their [idle](#idle) look ([Attract
Animation](#attract-animation)).

### Basic and Advanced mode

Two ways of showing MESH. Basic leaves out the pages and settings most cabinets never need, and
Advanced shows them. Changing the mode never changes a setting ([Basic and Advanced
mode](#6-basic-and-advanced-mode)).

### Control panel

The buttons, sticks and other controls on your cabinet. You draw yours in MESH on Control Panel >
Panel Layout, and your lights and colours follow it ([Panel
Layout](#91-panel-layout)).

### Effect stack

A list of the game events a light reacts to, each with a colour, a style and a timing. The most
important is first, and the first one that is happening shows on the light ([Effect
Stacks](#17-effect-stacks)).

### Encoder

The board that turns your panel's button presses into gamepad or keyboard input, such as an I-PAC.
Some, such as a GP2040-CE or a Brook x RPEG, are an [LED controller](#led-controller) too. An
encoder isn't a [peripheral](#peripheral) ([Encoders](#13-encoders)).

### Engines

The two parts of MESH that drive your devices. Native LED Control drives your lights. Native
Peripheral Control drives your lightguns, wheels, pedals, gamepads and joysticks. [Hardware
Control](#hardware-control) says whether each one runs.

### Frontends

Programs you pick your games in, such as LaunchBox, RetroFE or HyperSpin. One you have set up in
MESH tells it which game is starting and when it ends ([Setting up your
frontend](#274-setting-up-your-frontend)).

### Game colours

The colour each control has in a game. They follow the game's real arcade panel where there is one,
and you can change them ([Game Controls & Colours](#11-game-controls--colours)).

### Game events

One set of names for what happens in any game, such as `P1_Recoil`. MESH turns a game's
[outputs](#outputs) into these. Your guns and lights react to them, so a game you set up once works
with all your devices ([Game Events](#83-game-events)).

### Handover

MESH releasing a device, cleanly, so that something else can use it. It does this when it closes, or
when you give the device to another program. Unless you change it, it also releases your guns and
force feedback devices between games ([What you can rely
on](#24-what-you-can-rely-on)).

### Hardware Control

The page of Settings where you choose what drives your peripherals and your LED controllers. It can
be MESH, another program or nothing ([Hardware Control](#21-hardware-control)).

### Headless

MESH running with no window, as a service on a cabinet, such as one with Batocera or Recalbox. See
[Headless service
mode](#276-headless-service-mode-batocera-and-other-appliance-systems).

### Hooker program

A program that reads a game's outputs and drives your devices from a file for each game, such as
MAMEhooker with its INI files. MESH can run those INI files itself, or write them for a program you
keep ([Working with external hooker programs](#26-working-with-external-hooker-programs)).

### Idle

The time between games. What your lights show then is Idle Animation, on Lighting > Settings. By
default it is a slow rainbow across every light, and you can give each light its own effect instead
([Idle Animation](#idle-animation)).

### Input Map

MESH's record of which input on your board each of a player's controls is wired to. MESH needs it to
know which control you pressed. Map Inputs to Controls makes it, which is a step of Set Up Panel,
and a GP2040-CE can fill it in for you ([Map Inputs to
Controls](#105-map-inputs-to-controls)).

### LED controller

A board or device that drives lights, such as a GP2040-CE, an Ultimarc PacLED64, a WLED strip or a
Philips Hue bridge ([LED Controllers](#16-led-controllers)).

### LEDBlinky

A lighting program that many frontends work with. MESH can take its place, pass your frontend's
events on to it on Windows, and import and export its files ([Frontend events (LEDBlinky
style)](#273-frontend-events-ledblinky-style)).

### Model

The description of one kind of device, such as one make of gun, that tells MESH how to talk to it.
MESH has one for each device it supports. You can make and edit them in Advanced ([Peripheral
Models](#143-peripheral-models), [LED Controller
Models](#155-led-controller-models)).

### MSOP Plugin

A plugin that runs inside MAME and sends outputs for the games it supports. It comes from the MAME
State Output Project. MESH can install it and keep it up to date ([The two
parts](#22-the-two-parts)).

### Official and User

The two layers of MESH's data. Official is what MESH ships, and an update replaces it. User is what
you make. An update leaves it alone, and MESH uses yours first ([Where the data
lives](#292-where-the-data-lives)).

On a device's profile or a frontend, Official means that it is tested with MESH, and Experimental
means that it isn't yet. A profile you made is marked Custom.

### Output profile

The file that says which [game event](#game-events) each of a game's outputs becomes ([Output
Profiles](#84-output-profiles)).

### Outputs

What a game tells other programs as you play, such as that a lamp is on or how much ammo is left.
MAME calls them state outputs ([What a game's outputs
do](#32-what-a-games-outputs-do)).

### Panel module

A part of a modular cabinet that a player can swap, such as a spinner in place of the stick. Each
has its own buttons, layout and Input Map ([Panel modules](#94-panel-modules)).

### Peripheral

A device that MESH drives for a player, such as a lightgun with recoil, a force feedback wheel or a
gamepad that rumbles ([The Peripherals tab](#14-the-peripherals-tab)).

### Platform

For a game, it is what the game runs on, such as MAME, TeknoParrot or a console. For MESH itself, it
is Windows, Linux or macOS ([Platforms](#295-platforms)).

### Portable

MESH with its settings in the folder it is in, or in a `MESH` folder beside it, and not in your user
profile. It is for a cabinet's drive or a USB stick ([Storage
modes](#294-storage-modes)).

### Standby

What a light shows when no event in its effect is happening. It is a colour or an animation at the
bottom of the [effect stack](#effect-stack). Many effects rest on the game's colour instead ([Effect
Stacks](#17-effect-stacks)).

---

# 32. Appendix A: Basic and Advanced quick reference

This is the full list of what each mode shows, page by page. Anything not listed is the same in
both. [Basic and Advanced mode](#6-basic-and-advanced-mode) explains the two, and how to change
mode.

## 32.1 Hidden in Basic

**Whole pages**

| Page | What it is for |
|---|---|
| Games > Game Events | The [game events](#game-events) that MESH turns a game's [outputs](#outputs) into. A wrong edit here affects every game |
| Games > Fallback Aliases | The outputs MESH knows by name when a game's [output profile](#output-profile) doesn't say, or it has none |
| Settings > Companion Software | Programs that MESH starts and closes with it. Those you set up in Advanced still start in Basic |
| Help > MSOP Guides | Technical guides to the [MSOP Plugin](#msop-plugin) and its compilers |

**Parts of a page**

| Page | Hidden in Basic | What it is for |
|---|---|---|
| Games > MSOP Games | **+ New MSOP Game**, **Compile and Install** and each game's edit button | Writing game profiles. In Basic, you can turn the shipped games on and off |
| Games > Output Profiles | **Game Events ▸** | Opens Games > Game Events |
| Control Panel > Encoders | The settings that write to a board, and the two warnings about them | A setting saved on a board changes it for every program |
| Control Panel > Encoders, on a GP2040-CE | **Board Lighting**, **Keyboard Keys** and **MESH Lighting**, the input mode picker, and the reboots into the Web Configurator and for a firmware update | Board Lighting, Keyboard Keys and the input mode are saved on the board. MESH Lighting is what MESH tells the board each time it connects. Basic shows the rest of a board's settings, to read only |
| Peripherals > Devices | **Edit Model** on each device, **+ New Peripheral Model** and **Peripheral Models** | Making and changing [peripheral](#peripheral) models. MESH has one for every gun it supports, and a gun's own LEDs work in Basic too |
| Lighting > LED Controllers | **Edit Model** on each controller, **+ New LED Controller Model** and **LED Controller Models** | Making and changing [LED controller](#led-controller) models |
| Lighting > LED Controllers | Each controller's **Send Rate (Hz)**, **Brightness (%)** and own brightness, and a WLED controller's **Exact LED Limit** | Tuning one controller. Left blank, Send Rate follows the model, Brightness follows Global Brightness, and MESH works out Exact LED Limit |
| Lighting > Effect Stacks | **Game Events ▸** | Opens Games > Game Events |
| Lighting > Settings, Lighting Engine | **Update Rate** | The default, 60 Hz, suits almost every setup |
| Lighting > Settings, Lighting Groups | **What Each Control Group Does** | What each group of controls does in a game and as you press it. The defaults suit any panel |
| Lighting > Settings, Game Colours | **Channel Mix at Zero Shows Fallback Colours** | What a Channel Mix at zero shows. Off by default, so the light is dark |
| Emulators > MAME | Each MAME's output mode, and **Keep Every Instance on the Same Output Mode** | Basic shows the mode in use. MESH keeps one already set until you turn Enable MSOP Plugin on or off, which sets Network, or the one mode you keep every MAME on |
| Settings > MESH, Application | **MESH's Windows Programs** | The programs that come inside MESH on Windows, with Export to Folder. Greyed on Linux and macOS |
| Settings > MESH, Button Presses | **Lighting Groups ▸** | Opens What Each Control Group Does. It shows only while no control group reacts to a press and no combo is watched |
| Settings > Hardware Control | **INI Files** | Compiling INI files for a [hooker program](#hooker-program) |
| Settings > Hardware Control, with MESH running your Hooker INI files | **Hooker Content Folder**, **Allow App & File Commands** and **Underscores as Spaces in UDP Text** | Finer points of those files. The choice itself, and the settings for an external program, stay in Basic |
| Settings > Hardware Control, Pixelcade | **Edit Console Names** | Opens LED Controller Models on Pixelcade's model |

## 32.2 Shown only in Basic

Advanced leaves these out.

- **Getting set up,** the steps at the top of Lighting > LED Controllers and Peripherals > Devices.
- **Basic Mode,** at the bottom right of the window, if the window is wide enough. It opens
  Settings > MESH.
- **Two notes on Control Panel > Encoders.** The page has one with a Configure Boards button that
  switches MESH to Advanced. Each board but a U-HID has one with **Configure Board**, which does the
  same and opens that board's settings.

## 32.3 Shown or folded for another reason

The mode isn't the only thing that decides what you see.

- **Games > MSOP Games** shows in Basic once the MSOP Plugin is on for a MAME on Emulators > MAME.
  Advanced always shows it, so you can write a game before you use the plugin.
- **MSOP Plugin Status** on Emulators > MAME starts folded in both modes. Click its heading to open
  it.
- **The Setup Wizard** keeps more choices under **Show advanced options** on its Peripherals and
  Lighting steps in Basic. The Lighting step's [LEDBlinky](#ledblinky-2) part always
  shows.

## 32.4 The same in both modes

These are some you may wonder about.

- Every Diagnostics page, with the Device Monitor.
- Emulators > TeknoParrot and every other page of Emulators, with the rest of Emulators > MAME.
- **MESH Storage Mode**, **Corrected Manuals**, **Control Labels**, Backup & Restore and the search
  on Settings.
- **Lightgun Rapid-Fire Recoil Reduction**, **Lightgun Recoil Rate Ceiling** and **Empty Magazine
  Slide Hold** on Peripherals > Settings.
- The list and buttons on Effect Stacks, and the rest of Lighting > Settings.
- Everything in the Edit Lights window.
- **Import LEDBlinky Input Map** and **Export LEDBlinky Input Map** on Lighting > LED Controllers.
- **Import / Export** on Control Panel > Game Controls & Colours, which has the Game Colours imports
  and exports in every mode.

---

# 33. Appendix B: further reading

MESH comes with four more documents. To read one, open Help > Manuals and press **Open Light** or
**Open Dark** beside it ([Manuals](#233-manuals)).

| Document | Read it when | File |
|---|---|---|
| **Basic Mode** | You want what Basic mode hides as a document of its own. It has [Basic and Advanced mode](#6-basic-and-advanced-mode) and [Appendix A](#32-appendix-a-basic-and-advanced-quick-reference) | `BASIC-MODE.pdf` |
| **Command Line** | You run MESH from a script, a [frontend](#frontends) or a terminal. It has [The command line](#27-the-command-line) | `COMMAND-LINE.pdf` |
| **[Hooker Program Compatibility Matrix](HOOKER-COMPATIBILITY-MATRIX.md)** | You write INI files for a [hooker program](#hooker-program), and want to know which programs run each command | `HOOKER-COMPATIBILITY-MATRIX.pdf` |
| **Roadmap** | You want to know what is planned for MESH next, and in which order | `ROADMAP.pdf` |

The files are in `Docs\Manual` in MESH's settings folder. The dark one of each ends in `-dark.pdf`.
