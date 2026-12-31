# Basic and Advanced mode

*MESH v1.0.1, December 2026*  
*Author: Jacob Simpson (DJ GLiTCH)*  
*Copyright 2026 Jacob Simpson*

MESH has two modes, so you can see only the settings you need.

| Mode | What it shows |
|---|---|
| **Basic** | What you need to run your games, players and lights with MESH's own engines. A new install starts here |
| **Advanced** | The same, with the editors, the fine tuning and the tools for working with other programs |

**To change the mode,** visit Settings > MESH > Application and choose **Basic** or **Advanced**
under Interface Mode. The Setup Wizard's Appearance step has the same choice. MESH stays in the mode
you last chose.

## Contents

- [What changing the mode does](#what-changing-the-mode-does)
- [What Basic hides](#what-basic-hides)
- [What Basic adds](#what-basic-adds)
- [Appendix A: Basic and Advanced quick reference](#appendix-a-basic-and-advanced-quick-reference)
  - [Hidden in Basic](#hidden-in-basic)
  - [Shown only in Basic](#shown-only-in-basic)
  - [Shown or folded for another reason](#shown-or-folded-for-another-reason)
  - [The same in both modes](#the-same-in-both-modes)

---

## What changing the mode does

It only hides or shows pages and controls. Nothing is changed or turned off, so a setting you made
in Advanced keeps working in Basic, out of sight.

## What Basic hides

Each of these is a change of mode away.

| What is hidden | Where it is in Advanced |
|---|---|
| **The editors** | Adding and editing games on Games > MSOP Games. Games > Game Events and Games > Fallback Aliases. The Peripheral Models window, from Peripherals > Devices, and LED Controller Models, from Lighting > LED Controllers. In Basic, MSOP Games itself shows once a MAME has the plugin on |
| **Changing your encoders** | Control Panel > Encoders. Basic shows what each board has saved, and **Configure Boards** switches MESH to Advanced |
| **Fine tuning** | Update Rate, What Each Control Group Does and Channel Mix at Zero Shows Fallback Colours on Lighting > Settings, and each LED controller's own send rate and brightness on Lighting > LED Controllers. You can leave these at their defaults |
| **Hooker INI files and companion programs** | INI Files, and the rows for MESH running your Hooker INI files, on Settings > Hardware Control. Settings > Companion Software |
| **MAME's output mode** | Emulators > MAME. Basic says which one is in use |
| **The MSOP Plugin's technical manuals** | Help > MSOP Guides |

[Appendix A](#appendix-a-basic-and-advanced-quick-reference) lists every page and control, and
what each one is for.

## What Basic adds

Basic also has a few things of its own.

- **Getting set up.** Lighting > LED Controllers and Peripherals > Devices each have numbered steps,
  in the order that works. Each step is a button for a control on the page, or for the page or
  wizard that does it.
- **Basic Mode**, at the bottom right of a window wide enough for it, opens Settings > MESH.
- **Show advanced options**, in the Setup Wizard, holds the further choices on the Peripherals and
  Lighting steps. On Peripherals, it is open already if an external program runs your Hooker INI
  files.

![Lighting > LED Controllers in Basic mode, with its four steps in order.](manual/images/basic-getting-set-up.png)

## Appendix A: Basic and Advanced quick reference

This is the full list of what each mode shows, page by page. Anything not listed is the same in
both. [Basic and Advanced mode](#basic-and-advanced-mode) explains the two, and how to change
mode.

### Hidden in Basic

**Whole pages**

| Page | What it is for |
|---|---|
| Games > Game Events | The game events that MESH turns a game's outputs into. A wrong edit here affects every game |
| Games > Fallback Aliases | The outputs MESH knows by name when a game's output profile doesn't say, or it has none |
| Settings > Companion Software | Programs that MESH starts and closes with it. Those you set up in Advanced still start in Basic |
| Help > MSOP Guides | Technical guides to the MSOP Plugin and its compilers |

**Parts of a page**

| Page | Hidden in Basic | What it is for |
|---|---|---|
| Games > MSOP Games | **+ New MSOP Game**, **Compile and Install** and each game's edit button | Writing game profiles. In Basic, you can turn the shipped games on and off |
| Games > Output Profiles | **Game Events ▸** | Opens Games > Game Events |
| Control Panel > Encoders | The settings that write to a board, and the two warnings about them | A setting saved on a board changes it for every program |
| Control Panel > Encoders, on a GP2040-CE | **Board Lighting**, **Keyboard Keys** and **MESH Lighting**, the input mode picker, and the reboots into the Web Configurator and for a firmware update | Board Lighting, Keyboard Keys and the input mode are saved on the board. MESH Lighting is what MESH tells the board each time it connects. Basic shows the rest of a board's settings, to read only |
| Peripherals > Devices | **Edit Model** on each device, **+ New Peripheral Model** and **Peripheral Models** | Making and changing peripheral models. MESH has one for every gun it supports, and a gun's own LEDs work in Basic too |
| Lighting > LED Controllers | **Edit Model** on each controller, **+ New LED Controller Model** and **LED Controller Models** | Making and changing LED controller models |
| Lighting > LED Controllers | Each controller's **Send Rate (Hz)**, **Brightness (%)** and own brightness, and a WLED controller's **Exact LED Limit** | Tuning one controller. Left blank, Send Rate follows the model, Brightness follows Global Brightness, and MESH works out Exact LED Limit |
| Lighting > Effect Stacks | **Game Events ▸** | Opens Games > Game Events |
| Lighting > Settings, Lighting Engine | **Update Rate** | The default, 60 Hz, suits almost every setup |
| Lighting > Settings, Lighting Groups | **What Each Control Group Does** | What each group of controls does in a game and as you press it. The defaults suit any panel |
| Lighting > Settings, Game Colours | **Channel Mix at Zero Shows Fallback Colours** | What a Channel Mix at zero shows. Off by default, so the light is dark |
| Emulators > MAME | Each MAME's output mode, and **Keep Every Instance on the Same Output Mode** | Basic shows the mode in use. MESH keeps one already set until you turn Enable MSOP Plugin on or off, which sets Network, or the one mode you keep every MAME on |
| Settings > MESH, Application | **MESH's Windows Programs** | The programs that come inside MESH on Windows, with Export to Folder. Greyed on Linux and macOS |
| Settings > MESH, Button Presses | **Lighting Groups ▸** | Opens What Each Control Group Does. It shows only while no control group reacts to a press and no combo is watched |
| Settings > Hardware Control | **INI Files** | Compiling INI files for a hooker program |
| Settings > Hardware Control, with MESH running your Hooker INI files | **Hooker Content Folder**, **Allow App & File Commands** and **Underscores as Spaces in UDP Text** | Finer points of those files. The choice itself, and the settings for an external program, stay in Basic |
| Settings > Hardware Control, Pixelcade | **Edit Console Names** | Opens LED Controller Models on Pixelcade's model |

### Shown only in Basic

Advanced leaves these out.

- **Getting set up,** the steps at the top of Lighting > LED Controllers and Peripherals > Devices.
- **Basic Mode,** at the bottom right of the window, if the window is wide enough. It opens
  Settings > MESH.
- **Two notes on Control Panel > Encoders.** The page has one with a Configure Boards button that
  switches MESH to Advanced. Each board but a U-HID has one with **Configure Board**, which does the
  same and opens that board's settings.

### Shown or folded for another reason

The mode isn't the only thing that decides what you see.

- **Games > MSOP Games** shows in Basic once the MSOP Plugin is on for a MAME on Emulators > MAME.
  Advanced always shows it, so you can write a game before you use the plugin.
- **MSOP Plugin Status** on Emulators > MAME starts folded in both modes. Click its heading to open
  it.
- **The Setup Wizard** keeps more choices under **Show advanced options** on its Peripherals and
  Lighting steps in Basic. The Lighting step's LEDBlinky part always
  shows.

### The same in both modes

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
