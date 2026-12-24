# The command line

*MESH v1.0.0, December 2026*  
*Author: Jacob Simpson (DJ GLiTCH)*  
*Copyright 2026 Jacob Simpson*

**Mode: Basic and Advanced.** The command line works the same in both modes.

You can run MESH from a script, a frontend or a terminal, as well as from its window. In MESH's
folder, type `MESH.exe`, then a command. On Linux and macOS, type `./MESH`. For the whole list, type
`MESH.exe -help`, or `-h` or `-?`.

| What you want to do | Where to look |
|---|---|
| Tell the open MESH to do something, such as pause or close | [Live control commands](#live-control-commands-run-while-mesh-is-open) |
| Update MESH, check it or move its settings, with no window | [Maintenance commands](#maintenance-commands-run-with-mesh-closed) |
| Have a frontend tell MESH about each game | [Setting up your frontend](#setting-up-your-frontend) |
| See what each frontend event does | [Frontend events](#frontend-events-ledblinky-style) |
| Run MESH on a machine with no screen, such as Batocera | [Headless service mode](#headless-service-mode-batocera-and-other-appliance-systems) |
| Test MESH with simulated devices | [Debug mode](#debug-mode) |

**Examples**

```
MESH.exe -pause peripherals             free the guns for another program, for this session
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
./MESH -headless                        run with no window, on Linux or macOS
```

**How to type a command**

- Start it with `-` or `/`, in capitals or not.
- A word in `<angle brackets>` is one you fill in. One in `[square brackets]` can be left out.
- If a name or a path has a space in it, put it in quotes.
- A file with no folder, such as `health.txt`, goes in MESH's own folder.
- Give one [live command](#live-control-commands-run-while-mesh-is-open) at a time. You can put
  several [maintenance commands](#maintenance-commands-run-with-mesh-closed) on one line, such as
  `-updatemsop -verifyinstall`. MESH runs them in its own order, with the exports and `-checkhealth`
  last.

**What MESH tells your script.** MESH prints what it did, and ends with one of these exit codes.

| Exit code | What it means |
|---|---|
| 0 | It worked |
| 1 | It finished with warnings |
| 2 | It failed, or MESH refused it |
| 3 | The open MESH didn't answer a live command within 2 seconds |

**More detail**

- **To wait for the exit code,** use `Start-Process -Wait -PassThru` in PowerShell, or `start /wait`
  at a Command Prompt. Neither waits for MESH by itself. A batch file does.
- **If you mistype a command,** MESH opens its window as usual, so a frontend that adds its own
  words isn't left with no window. If there is a good command before the wrong word, MESH runs that.
  If a command takes only certain words and you give another, it is refused, with the whole list.
- **Don't leave out the `-`,** or MESH takes the word for a game that is starting.
- **If you start MESH while it is open,** the open window comes to the front, and the new one ends
  with 0.
- **If MESH ends before its window shows,** `Logs/launch.log` says why, or `Logs/crash.log` where a
  library is missing. A maintenance command's report is in `Logs/headless-last-run.txt`, except for
  the board scans, `-ffbtest` and the two frontend script commands.

## Contents

- [Live control commands (run while MESH is open)](#live-control-commands-run-while-mesh-is-open)
  - [Engine control](#engine-control)
  - [Other commands](#other-commands)
- [Maintenance commands (run with MESH closed)](#maintenance-commands-run-with-mesh-closed)
  - [Updates and the MSOP Plugin](#updates-and-the-msop-plugin)
  - [Checks and board scans](#checks-and-board-scans)
  - [Settings, frontends and tools](#settings-frontends-and-tools)
  - [Compiling data](#compiling-data)
- [Frontend events (LEDBlinky style)](#frontend-events-ledblinky-style)
  - [If you use LEDBlinky too](#if-you-use-ledblinky-too)
- [Setting up your frontend](#setting-up-your-frontend)
  - [Four ways in](#four-ways-in)
  - [LaunchBox and BigBox](#launchbox-and-bigbox)
  - [RetroFE and CoinOps](#retrofe-and-coinops)
  - [HyperSpin](#hyperspin)
  - [Event scripts and the Attract-Mode plug-in](#event-scripts-and-the-attract-mode-plug-in)
  - [What MESH has heard](#what-mesh-has-heard)
- [Control channel (UDP 8017)](#control-channel-udp-8017)
- [Headless service mode (Batocera and other appliance systems)](#headless-service-mode-batocera-and-other-appliance-systems)
  - [Batocera](#batocera)
- [Debug mode](#debug-mode)
  - [Simulated devices](#simulated-devices)

---

## Live control commands (run while MESH is open)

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
- **If a hooker program is named on Hardware Control,** MESH
  refuses `-enable peripherals`, and `-enable` turns only the lights on and ends with 2. The command
  `-disable lighting` gives that program the LED controllers. It puts the board commands back in the
  INI files MESH wrote for it. `-enable lighting` takes them out. Please restart the program after
  either.
- **MESH answers before your devices are released,** so give `-pause` a moment before you open the
  other program.
- If an engine is still switching, MESH answers at once and waits up to 30 seconds for it. A
  notification says if that wasn't enough.

### Other commands

| Command | What it does |
|---|---|
| `-event <name> [value]` | Sends an output as a game would, such as `-event TEST_damage pulse`. The value is 1 if you give none. `pulse` sends 1 then 0. Please check the name, as MESH doesn't |
| `-animation <name> [once] [reverse]` | Plays an animation on every light, such as `-animation "ocean wave"`. It plays until you stop it, or one time with `once`. `reverse` plays it the other way |
| `-animation stop` | Stops it, and the lights go back to what they were doing |
| `-animation list` | Prints every animation's name. MESH doesn't have to be open |
| `-panelview [show\|hide\|toggle]` | Shows or hides the Panel View over the game. With no word, it does the other of the two |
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
  you run a maintenance command or turn the PC off. It closes any open question or Setup Wizard
  without a change. `Logs/shutdown.log` says how each device was left and what wasn't saved.
- **What `-shutdown` does to your devices.** The lights go out first, then the guns are released.
  Lights that can report how they were are put back as they
  were.
- **While MESH is starting,** it may not answer in 2 seconds. The command then ends with 3, and MESH
  does it once it can.
- **While MESH waits for you to accept its
  licence,** it refuses all but
  `-show` and `-shutdown`.

## Maintenance commands (run with MESH closed)

These do one job with no window, and end. They work on a machine with no display too. Please close
MESH first, as they are refused with exit code 2 while it is open. `-scangp2040ce` and the two
frontend script commands also run with it open.

### Updates and the MSOP Plugin

| Command | What it does |
|---|---|
| `-update` | Updates MESH, then the MSOP Plugin and MESH's data |
| `-updatemesh` | Updates MESH only. If there is a newer one, it opens when it is done |
| `-updatemsop [stable\|beta]` | Installs or updates the MSOP Plugin in every MAME that has it on. A channel is saved as your choice |
| `-uninstallmsop` | Takes the MSOP Plugin out of every MAME, without asking |
| `-fetchcontent` | Downloads MESH's data and lists, and installs nothing |
| `-verifyinstall [file]` | Checks the plugin and its files in each MAME. It ends with 1 if one is wrong |

**More detail**

- **If `-update` or `-updatemesh` finds a newer MESH,** the command ends with 0 before MESH is
  replaced. After `-updatemesh`, the new MESH opens. After `-update`, it installs the plugin with no
  window and ends, and `Logs/headless-last-run.txt` has that result. Please put no other command on
  that line.
- `-updatemsop` uses your saved channel if you name none, which is Stable to start with. A MAME with
  the plugin turned off has it taken out. The command fetches MESH's lists each time, so it works on
  a new copy of MESH too.
- **If there is no Beta at the time,** `-update` goes back to Stable. `-updatemsop beta` installs
  the last Beta that MESH kept, or ends with 2 if it kept none.
- It asks nothing. If a MAME reads its `mame.ini` or `plugin.ini` from another folder, MESH leaves
  that file alone, names it and ends with 2. It ends with 2 as well if it couldn't change a file for
  any other reason, or couldn't fetch a list or a package it needs and has no copy of it.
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

Each prints what it finds. Name a file to save that too. On Linux and macOS, a file at the top of
the disk needs an ending, such as `/report.txt`, as MESH reads `/report` as a command. So does the
file after `-verifyinstall`.

| Command | What it does |
|---|---|
| `-checkhealth [file]` | Runs Health Checks. It ends with 1 if there are warnings |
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
| `-exportsettings <zip>` | Saves your whole setup, as Export MESH Settings Bundle does |
| `-importsettings <zip>` | Replaces your settings with those in a bundle, from any platform |
| `-resetsettings [zip]` | Puts MESH's settings back to their defaults, after saving a bundle of yours |
| `-exportsupport <zip>` | Saves the logs and settings for a bug report, as Export MESH Logs and Settings does |
| `-installfrontendscripts <frontend> [folder] [replace]` | Puts MESH's script or plug-in in `batocera`, `es-de`, `retrobat` or `attract-mode` |
| `-removefrontendscripts <frontend> [folder]` | Takes it out again. It leaves a file that isn't MESH's |
| `-extracttools <folder>` | Saves a copy of the stand-in LEDBlinky.exe and the State Output Simulator, which the Windows build has inside it |
| `-headless` | Runs MESH with no window ([Headless service mode](#headless-service-mode-batocera-and-other-appliance-systems)) |

**More detail**

- **Your keys stay on the PC.** An export leaves out your supporter key and Commercial key, and says
  so. `-exportsupport` also leaves out your device tokens and personal details.
- **If another program has a settings file open** for over 10 seconds, such as OneDrive, the export
  has that file as it was before your last change, and ends with a warning.
- **`-importsettings` and `-resetsettings`** each run alone, and work from MESH's next start. If the
  disk doesn't answer, nothing is changed.
- **After an import,** MESH says which keys this PC doesn't have, and which programs still have to
  be set up. It changes no other program's settings. Finish Setting
  Up asks about them when you next open
  MESH's window.
- **A reset** takes out your LED controllers, devices and lighting changes. What you made in your
  `User` folder stays, and the Setup Wizard doesn't open afterwards. If the bundle can't be saved,
  nothing is reset.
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
| `-compileinis` | Makes each game's INI file, and gives your hooker program its copy |
| `-compiledatabase` | Makes the MSOP Plugin's `database.lua` and installs it in every MAME with the plugin, as Compile and Install on Games > MSOP Games does |
| `-compilealias` | Makes `User/events/output_fallback_aliases.json` from the output profiles. It leaves the INI files alone |
| `-compilenames <controls.dat file> [folder]` | Makes the control names and game notes from a controls.dat release |
| `-compilecontrols <mame -listxml dump \| mame executable> [folder]` | Makes the lists of each MAME game's controls, clones, titles, BIOS and source files |
| `-compileplayers <nplayers.ini> <controls.dat file> [folder]` | Makes the list of how many can play each MAME game, and whether together or in turns |
| `-dumpsystems [folder]` | Makes `systems.json`, the list of the platforms MESH knows |

**More detail**

- **`-compileinis`** ends with 2 if it made no files, or couldn't write one for any reason but its
  being read-only or your own.
- **`-compilenames`** takes `controls.xml` or `controls.ini`, and writes `names_mame.json` and
  `details_mame.json`. If the folder has a `submitted/names_mame.json`, it adds the names for games
  that controls.dat doesn't have.
- **`-compilecontrols`** takes a list you saved from MAME's `-listxml`, or MAME itself. It writes
  `controls_mame.json`, `parents_mame.json`, `titles_mame.json`, `bios_mame.json` and
  `sources_mame.json`. The folder's `inputtypes_mame.json` names games with a gun or rotary joystick
  that MAME calls something else.
- **`-compileplayers`** writes `players_mame.json`. It goes by NPlayers first, then controls.dat,
  then the controls MAME gives each player. A clone goes by its parent. It needs the files that
  `-compilecontrols` makes, which runs first if you give both.

## Frontend events (LEDBlinky style)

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
| 2 | The frontend closed | Closes MESH too, unless you turn off Close MESH When the Frontend Closes |
| 3 | A game is starting | Lights the game's colours, plays the Game Launch Animation and loads its output profile |
| 4 | A game closed | Ends the game, with the Game Exit Animation |
| 5 | The screensaver started | Plays the Attract Animation, or the idle look if that is off |
| 6 | The screensaver stopped | Goes back to the idle look |
| 7 | You went to another platform | Remembers it, for events that name only a game |
| 8 | A menu or a list opened | The same as 7, or as 9 if it names a game |
| 9 | You highlighted a game | Shows that game's colours on your panel as you browse |
| 11 | Stop the animation | Stops one that `-animation` started |
| 10, 12, 13, 14 | Others LEDBlinky has | Nothing, except that a game kept lit after its launcher closed ends |
| 15 | Show a game's colours | Lights them until you highlight or start another, a game ends or the screensaver starts. With no game named, it is the last one launched. It plays no launch animation, and the game doesn't count as started |
| 16 and 17 | A game paused, or went on | Plays the Game Paused animation until it goes on. Panel View can show too. With no game running, it does nothing |

**How long a highlighted game stays lit** is Frontend Preview Time on Lighting >
Settings. 5 seconds by default. You can pick No browse
previews, or Until replaced.

**More detail on the events**

- **With MESH closed,** an event opens it, except 16 and 17. MESH then does what the event asked
  once it is ready, so your first game lights too. A 2 isn't kept, nor is a game sent with no number
  and no emulator. It does the ones sent while it starts in the order they came.
- **Which platform's colours.** The emulator, or the platform's name, decides. Arcade emulators
  share MAME's. If an event has neither, MESH uses the last one your frontend named, then MAME.
- **1** plays nothing if it is what started MESH.
- **2** doesn't close MESH while it starts or the Setup Wizard is open. If MESH stays open, it plays
  the Shutdown animation if Also Play When Your Frontend Quits is on. It then turns the lights off
  until your frontend does something else or a game starts, or keeps the idle look if When the
  Frontend Closes is Keep Lit.
- **3 on its own** means the last game highlighted. If the game sends its own start, as MAME does
  with the MSOP Plugin, MESH goes by that from then on, and the launch animation doesn't play again.
  DemulShooter sends a stop before its start, and that doesn't end the game.
- **4** ends only a game the frontend started. If it comes within 5 seconds of the launch, MESH
  takes it for a launcher that passed the game on, and keeps the lights until your frontend does
  something else. A screensaver or a pause doesn't count.
- **A Steam game on Windows** stays lit until Steam says it closed, or your frontend does something
  else, as above. One that Steam may still be starting stays lit for up to 30 seconds after its
  launch. **Keep Games Running When Their Launcher Closes**, on Settings >
  MESH, turns off this and the 5 seconds above.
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

**Pass Frontend Events to LEDBlinky**, on Settings > Hardware Control, sends
each call on to LEDBlinky, so it still hears your frontend. On by default. It is for Windows, and
works if LEDBlinky lights your LED controllers the whole time or between games.

- **With LEDBlinky lighting them the whole time,** it gets every call. With MESH lighting them in
  games, it gets only the ones between games. With LEDBlinky lighting them in games, MESH starts it
  with each game itself, so the switch is greyed.
- MESH starts `LEDBlinky.exe` from the folder you set, with the same words your frontend used, one
  call at a time. If you highlight games quickly, it gets the latest. MESH never takes its own
  stand-in for the real LEDBlinky, or passes on a call it made itself.

## Setting up your frontend

The steps for each frontend are in MESH too, in the Setup Wizard, on Settings > MESH >
Frontend and in Help > Guides > Frontend.

| Frontend | How to set it up |
|---|---|
| **LaunchBox and BigBox** | Press **Set Up** in MESH ([more](#launchbox-and-bigbox)) |
| **RetroFE**, **CoinOps** | Press **Set Up** in MESH ([more](#retrofe-and-coinops)) |
| **HyperSpin** | Press **Set Up** in MESH for 1.5 and older. For 2.0, set it in HyperHQ ([more](#hyperspin)) |
| **Batocera**, **ES-DE**, **RetroBat**, **Attract-Mode**, **Attract-Mode Plus** | Press **Install** in MESH ([more](#event-scripts-and-the-attract-mode-plug-in)) |
| **Maximus Arcade** | Turn LEDBlinky on for each emulator, and set its path to `MESH.exe` |
| **PinballX**, **GameEx**, **MaLa**, **AtomicFE** | Add a command before each game and one after ([more](#four-ways-in)) |

LaunchBox and BigBox are tested with MESH. The rest are Experimental, as their steps come from their
own documentation.

Closing the frontend closes MESH too, unless you turn off **Close MESH When the Frontend Closes**.
PinballX, GameEx, MaLa and AtomicFE don't tell MESH that they closed. If LEDBlinky also lights your
cabinet, please keep [Pass Frontend Events to LEDBlinky](#if-you-use-ledblinky-too) on.

### Four ways in

| Way | Frontends | How it works |
|---|---|---|
| **A program path** | LaunchBox, BigBox, Maximus Arcade | You set `MESH.exe` as the LEDBlinky program |
| **A folder** | HyperSpin, RetroFE, CoinOps | You give them MESH's `Frontend` folder. It has a small LEDBlinky.exe of MESH's own, which passes each call on |
| **Commands around each game** | PinballX, GameEx, MaLa, AtomicFE | The frontend runs MESH before and after a game. Games light as they start, but not as you browse |
| **A script or plug-in** | Batocera, ES-DE, RetroBat, Attract-Mode | The frontend runs MESH's own script at each event |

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
| **Yours** | You picked it, here or on Home |
| **Unknown** | MESH doesn't know the name, so please pick one |

**More detail on platforms**

- **Its Own Platform (Custom)**, first in every list, gives the platform's games colours of their
  own.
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
  was open then, Home offers it once it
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
| **ES-DE** | In Other Settings, turn on Enable Custom Event Scripts, and Browsing Custom Events to light games as you browse |
| **RetroBat** | Nothing |
| **Attract-Mode**, **Attract-Mode Plus** | Turn MESH on in Configure > Plug-ins. If its LEDBlinky plug-in runs `MESH.exe`, turn that off |

**More detail**

- **Which folder to pick.** Batocera's is `/userdata/system/configs/emulationstation`. ES-DE's is
  the `ES-DE` folder in your home folder. Attract-Mode's has `attract.cfg` in it, and is `.attract`
  in your home folder on Linux and macOS. RetroBat's is its main folder, such as `C:\RetroBat`.
- **On Linux and macOS,** please start MESH first, as the script reaches only an open one. On
  Windows, it starts MESH.
- **If MESH's script is from an older version,** Install brings it up to date.
- **Attract-Mode's plug-in** starts MESH on every platform. If you hold a direction, it sends only
  the game you stop on.
- **What MESH hears.** It is the frontend starting and closing, each game's start and end, the
  screensaver, and the platforms and games you browse.
- **Where the files go.** The script is `mesh-events.sh`, or `mesh-events.bat` on Windows. Batocera
  and RetroBat have one, in EmulationStation's `scripts` folder. ES-DE has one in a folder for each
  event. The plug-in is `MESH.nut`, in the `plugins` folder beside `attract.cfg`.
- **If there is a file of that name that isn't MESH's,** MESH leaves it alone. **Replace It** keeps
  a copy of it in the frontend's folder, such as `mesh-events.sh.mesh-backup-` with the date and
  time, then puts MESH's there. If it can't keep a copy, it replaces nothing.
- **From a command line,** use [`-installfrontendscripts`](#settings-frontends-and-tools).

### What MESH has heard

Each frontend's steps end with a line that says when it last spoke to MESH, and what it sent. Home
and the footer show whether your frontend is connected. If nothing has come, Health
Checks tells you. It does so with no frontend set up too,
until you answer that you use none.

If you have more than one copy of a frontend, a line says which folder MESH uses. Another says so if
LaunchBox runs from a different one. **Browse** picks another, and **Use Found Folder** goes back to
the one MESH found.

To see each call, use the Frontend Monitor.

## Control channel (UDP 8017)

The live control commands and the frontend events reach the open MESH as short text messages, on
port 8017 of the same computer. Your own program can send them too, without starting `MESH.exe`. The
User Manual's chapter The control port says how to send a command, what MESH
answers and who can send one.

**Frontend events** go to the same port. MESH doesn't answer them, and ignores a message that isn't
one of these.

| Message | What it is |
|---|---|
| `FE\|<event number>[\|<rom>][\|<emulator>]` | A [frontend event](#frontend-events-ledblinky-style), such as `FE\|3\|sf2\|MAME` |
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

## Headless service mode (Batocera and other appliance systems)

`-headless` runs MESH with no window, for a machine with no screen or desktop. Your devices, lights
and the MSOP Plugin's outputs work as usual.

**To set one up:**

1. Set MESH up on any PC with a screen.
2. Press **Export MESH Settings Bundle** on Settings > MESH > Backup & Restore, and copy the .zip to
   the machine.
3. There, run `./MESH -importsettings <the zip>`.
4. Run `./MESH -headless -checkhealth` to check it.
5. Run `./MESH -headless` to start it.

To stop it, run `./MESH -shutdown`. It closes safely, as it does if your system stops the service or
you press Ctrl+C. SIGTERM, SIGINT and SIGHUP all do it.

**More detail**

- It starts your companion software and downloads new content, as MESH does with a window.
- Live commands and frontend events work with it, except `-show`, and `-panelview` to show the view.
- MESH can't ask you anything, so it writes each question to `headless.log` in its Logs folder. On
  Windows, it writes each notification there too, and has no tray icon.

### Batocera

1. **Copy MESH there.** Unpack the portable download to `/userdata/system/mesh`. Take
   `MESH-linux-arm64-portable.tar.gz` for a Pi-class board, `MESH-linux-arm-portable.tar.gz` for one
   with a 32-bit Batocera, or `MESH-linux-x64-portable.tar.gz` for a PC.
2. **Import your settings,** as above.
3. **Add the service.** Copy the sample script from `docs/batocera/mesh` in the MESH repository to
   `/userdata/system/services/mesh`, and make it executable. Turn it on in EmulationStation, under
   System Settings > Services.
4. **Add the frontend events.** Run `/userdata/system/mesh/MESH -installfrontendscripts batocera`
   once.
5. **Add the MSOP Plugin,** if you use MAME. Before you export your settings, point a MAME on
   Emulators > MAME at Batocera's MAME folder under `/userdata`. With the service stopped, run
   `-updatemsop`, then `-verifyinstall`, which shows each folder it looked in.

**More detail**

- Only `/userdata` is kept on Batocera, so MESH has to be there.
- Batocera needs no permissions set up for serial and USB devices.

**Sinden guns on Batocera.** Your other devices and your lights work as usual there. Batocera runs
Sinden's own software to aim, and that has no way for MESH to reach the gun's recoil. Pick the
**Direct Serial** profile, and set Batocera's Sinden recoil mode to No recoil, so only MESH fires
it.

- The profile is Experimental. It sends the gun its recoil settings as MESH takes it. The gun keeps
  them until you turn it off, or the Sinden software sends its own.
- On Windows, please use one of the other Sinden profiles, as the Sinden software has the port
  there.

## Debug mode

**Advanced detail.** Debug mode is for testing MESH itself. `-debug` turns it on, and nothing else
here works without it. You can add these to any command, or start MESH's window with them. The
footer then says Debug Mode, and names each one in use.

| Switch | What it does |
|---|---|
| `-debug` | Turns debug mode on. `Logs/list-presses.log` then has each press in a dropdown's list |
| `-perflog` | Writes how long things take to `Logs/performance.log` |
| `-simulate <boards>` | Shows [simulated devices](#simulated-devices) as if they were plugged in. Give names with commas between them, or `all` |
| `-freezetest <seconds>` | Stops MESH answering once, 20 seconds after its window shows, to test `Logs/freeze.log`. 600 at most |
| `-slowscan <seconds>` | Makes a scan for simulated network devices take that long. 60 at most |
| `-slowmamecfg <seconds>` | Makes reading MAME's cfg files take that long. 60 at most |
| `-slowstart <seconds>` | Keeps the Starting Up screen for that long. 60 at most |
| `-slowshutdown <seconds>` | Keeps the Shutting Down screen for that long. 60 at most |
| `-steamgame <file>` | Reads the number of the running Steam game from a file. 0 is Steam with no game, and an empty or missing file is Steam closed |
| `-overlaypopups` | Opens lists, menus and tooltips inside MESH's window. Please close MESH first, from the tray too |

**More detail**

- **`-perflog`** has each part of MESH's start, each page as it opens, and each
  engine and game as it loads. It has a line for each game, and one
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
