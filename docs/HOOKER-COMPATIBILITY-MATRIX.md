# Hooker Program Compatibility Matrix

*MESH v1.0.0, December 2026*  
*Author: Jacob Simpson (DJ GLiTCH)*  
*Copyright 2026 Jacob Simpson*

This document is for anyone who writes INI files for a hooker program. It lists each command and value
an INI file can hold, and which programs run it. You don't need it to use MESH.

MESH's Hooker INI Compiler writes one INI file for each game, in MAMEhooker's `gamename.ini` format.
MAMEhooker, OutputHooker and QMamehook read that format, and so does any other hooker program that uses
it. MESH runs these files too. Each program reads the format in its own way, so MESH gives each one files in the
form it reads, as [Which commands MESH writes](#which-commands-mesh-writes) says.

## Contents

- [The programs covered](#the-programs-covered)
  - [Which commands MESH writes](#which-commands-mesh-writes)
  - [When MESH runs an INI file](#when-mesh-runs-an-ini-file)
  - [When a game sends its own output too](#when-a-game-sends-its-own-output-too)
  - [Hook Of The Reaper](#hook-of-the-reaper)
- [How each program gets a game's outputs](#how-each-program-gets-a-games-outputs)
  - [What MAME's output mode changes](#what-mames-output-mode-changes)
- [INI commands](#ini-commands)
  - [Serial, network and HID](#serial-network-and-hid)
  - [Timing, buffers and scripts](#timing-buffers-and-scripts)
  - [LED controllers](#led-controllers)
  - [Rumble and force feedback](#rumble-and-force-feedback)
  - [Sound, speech and displays](#sound-speech-and-displays)
  - [Programs and files](#programs-and-files)
  - [Other commands](#other-commands)
  - [Commands only MESH has](#commands-only-mesh-has)
- [Values and how lines are written](#values-and-how-lines-are-written)
  - [Underscores and spaces](#underscores-and-spaces)
  - [The order values are filled in](#the-order-values-are-filled-in)
- [How an INI file is laid out](#how-an-ini-file-is-laid-out)
- [The folder your files go in](#the-folder-your-files-go-in)
  - [The copies in another program's folder](#the-copies-in-another-programs-folder)
  - [Display windows](#display-windows)
- [What to know about each program](#what-to-know-about-each-program)

---

## The programs covered

| Program | Version | What it runs |
|---|---|---|
| **MESH** | v1.0.0 | INI files, or your profiles without any |
| **MAMEhooker** | 5.1 | INI files |
| **OutputHooker** | 1.7 | INI files |
| **QMamehook** | 2.2 | INI files, for lightguns on a serial port |
| **Hook Of The Reaper** (HOTR) | 1.3.1 | Its own files for lightguns, and INI files for other devices |

A later version of a program may run more than its column says, so check its own changelog before you
rely on an **N**. Each column comes from the program's public source where it has one, and from its own
documentation where it doesn't.

The tables use these letters.

| Letter | Meaning |
|---|---|
| **Y** | It runs the command. |
| **P** | It runs part of it. The words under the table say which part. |
| **N** | It doesn't run it. |
| **?** | Its documentation doesn't say. |

### Which commands MESH writes

The files MESH writes hold the commands in your peripheral profiles and your game's output profile. MESH's own
copy of a game's file, in `GamesExportINI`, has them all. The copy a hooker program opens is in that program's
form, with only the commands it runs. These forms follow each program's source code, and MAMEhooker's follows
its documentation. They haven't been tried with a real lightgun yet, so please check each of yours in one game
first.

| In the file | OutputHooker 1.7 | QMamehook 2.2 | MAMEhooker 5.1 |
|---|---|---|---|
| **The file a program opens** | `ini\<rom>.ini` | `ini\<rom>.ini` | `ini\MAME\<rom>.ini` |
| **A gun's COM port**, `COM3` in MESH's own copy | Its number, as in `cmo 3` | The gun's place in QMamehook's list, as in `cmo 1` | Its number, as in `cmo 3` |
| **The steps at a game's start and end** | Commas between them | Commas between them | Commas between them |
| **A command of several words**, such as `S6 F3x2x1` | A `cmw` for each word | One `cmw`, as it is | One `cmw`, with `_` for each space |
| **Two commands for one output** | Each has its own `nll\|` | They share one `nll\|` | They share one `nll\|` |
| **A pause** | Left out, as it can't wait | Left out, as it can't wait | `wat 500` |

These lines start an OpenFIRE on COM3 that is player 1's and the only gun plugged in, with **Confirm Connection at
Game Start and End** off. With it on, as it is by default, the gun's rumble and recoil follow.

| Program | The start line |
|---|---|
| **OutputHooker 1.7** | `MameStart=cmo 3 baud=9600_parity=N_data=8_stop=1,cmw 3 S6,cmw 3 F3x2x1,cmw 3 M1x2` |
| **QMamehook 2.2** | `MameStart="cmo 1 baud=9600_parity=N_data=8_stop=1", cmw 1 S6 F3x2x1 M1x2` |
| **MAMEhooker 5.1** | `MameStart=cmo 3 baud=9600_parity=N_data=8_stop=1,cmw 3 S6_F3x2x1_M1x2` |

HOTR plays most games from files of its own, so MESH writes no INI file where one could take their place. It gets
the games with a profile straight in `outputs\MAME`, in the form OutputHooker's have.

#### Lightguns a program can't drive

MESH leaves a gun out of a program's INI files if the program can't drive it from them, and the other guns keep
all their commands. Health Checks names each one, says why and says what to do.

HOTR can also drive a gun from its own game files, so for HOTR the table covers the INI files alone. Health Checks
names no gun there.

| Lightgun | Program | Why |
|---|---|---|
| A Sinden on Direct Serial, or a Xenas | All of them | Its commands are raw bytes, and these programs send text |
| The Sinden software | QMamehook, MAMEhooker, HOTR | They have no network commands |
| The Sinden software, for player 3 or 4 | OutputHooker | It has two network connections |
| Fusion, RetroShooter MX24, X-Gunner, and any HID gun | QMamehook | It isn't on QMamehook's list |
| Two guns with one product ID, as two Rkades have | QMamehook | It can't tell which is which, and it may stop before it reaches the last gun on its list |
| A gun on a COM port above 49, or at a baud rate they don't know, such as 230400 | OutputHooker, HOTR | They refuse the whole file for one |
| A HID gun that is unplugged, beside another gun the program can drive | OutputHooker, HOTR | They refuse the whole file for one |
| The second of two HID guns with the same USB IDs, where each shows more than one HID interface | OutputHooker, HOTR | They count interfaces, so its number would be the first gun's |
| A serial gun that is unplugged, with another plugged in | QMamehook | It has no place in its list |
| A serial gun, if the program's folder is also the Hooker Content Folder | OutputHooker, QMamehook, MAMEhooker | The files there stay in MESH's form |

#### What a gun does without

- **Lightgun Recoil Rate Ceiling** doesn't hold a gun's recoils back in any of these programs. It protects a gun's
  solenoid, so please let MESH drive a gun that needs it.
- **The pauses at a game's start and end** are left out for OutputHooker, QMamehook and HOTR, which can't wait. The
  rumble and the recoil that confirm a gun then come together.
- **An output with more than two parts**, such as `a|b|c`, is left blank for QMamehook, which knows only off and on.

#### When the files change

MESH writes a program's files again by itself when they no longer fit your setup. That is when you change a
setting they are made from, such as a gun's COM port, and when you plug a gun in or take one out.

- MESH waits for a game to end first, as the program has read that game's file already.
- MESH may not notice a gun that is only a COM port until your next change, the end of a game or a Refresh in Health
  Checks. Hooker INI Game Files writes the files at once.
- QMamehook numbers the guns that are plugged in, so please turn yours on before you start a game. If one comes or
  goes while MESH is closed, a command can reach the wrong gun until MESH next starts.
- QMamehook lists the guns again only as it connects to a game. If you plug one in or take one out during a game,
  please close the emulator before the next one.
- A profile you edit reaches the files at the next compile.
- If you choose MESH or another program, MESH takes back the files it wrote in the first one's folder.

#### Games with two profiles

A program opens a file by the game's name alone, and some games have a profile for more than one emulator. If you
use the MSOP Plugin on any MAME, the profile for it makes the file for each game it supports. For these games, the
file fits the first emulator, and the second one's outputs may do nothing.

| The file fits | It may not fit | Games |
|---|---|---|
| DemulShooter | Flycast | confmiss, deathcox, deathcoxo, hotd2, hotd2o, hotd2p, lupinsho, mok, ninjaslt, ninjaslta, ninjasltj, ninjasltu |
| DemulShooter | U-Shoot | 2spicy, le3, sha |
| Flycast | U-Shoot | hotd2e |
| Keisho | Supermodel | lamachin, oceanhun, oceanhuna |

To choose for yourself, save the profile you want at the top of your own `outputs` folder. That one always makes
the file, for every program but HOTR.

### When MESH runs an INI file

Choose **MESH runs your Hooker INI files** on Settings > Hardware Control. Your files then win over
what MESH would send by itself.

MESH runs every command there with or without a device set up, except those that go to a player's own
device. `cmw`, `tss`, `ghd`, `cmo`, `css`, `cmc`, `tsc` and `tsd` do nothing until MESH drives that device.

### When a game sends its own output too

A game the MSOP Plugin runs can also send an output of its own for the same thing, such as a recoil. Where
its output profile gives both the same job, the INI files MESH writes switch the game's own output off.
A hooker then fires one recoil and not two.

### Hook Of The Reaper

HOTR drives lightguns in most games from its own files. It keeps one file for each game,
`defaultLG/<rom>.txt`, and a profile for each gun.

The MSOP Database Compiler writes those game files, one for each game MSOP supports. If HOTR is the
program you chose on Settings > Hardware Control, MESH installs them into its `defaultLG` folder and keeps
them up to date, on both the stable and the beta channel. If you choose another program later, those files
stay. The next install or update of the MSOP Plugin takes out only the `MAME_LUA` folder and the INI files
of MSOP's games. Each game file holds these outputs, as the game has them.

- Recoil and reload for each player.
- Ammo, for a display only.
- Life and damage.
- The start lamps.
- Credits.

**More detail**

- If the `defaultLG` folder held files MESH didn't write, MESH first keeps the folder as it was in a zip
  beside it.
- Before an update replaces a file MESH didn't write, MESH copies it to `Backups/Hooker Files` in its
  settings folder. The `MAME_LUA` folder inside `defaultLG` is treated the same way.

## How each program gets a game's outputs

Hooker programs listen for a game's outputs in one of two ways. Some connect to network port 8000 on
the same PC (`127.0.0.1:8000`), and some read Windows messages.

| Program | Listens to | What to do |
|---|---|---|
| **MAMEhooker 5.1** | Windows messages only | Turn on **Serve Windows Output**, and it gets every output. |
| **OutputHooker 1.7** | Port 8000 and Windows messages | It gets MAME's own outputs from port 8000. For every output, turn on **Serve Windows Output** and set OutputHooker's preferred source to Windows messages. |
| **QMamehook 2.2** | Port 8000 only | Keep MAME on **Network**, and it gets MAME's own outputs. |
| **HOTR 1.3.1** | Port 8000 only | The same as QMamehook. |

With QMamehook or HOTR, a MAME 0.289 or later that has the MSOP Plugin on can be set to **None** or
**Console**, which gets the plugin's outputs too. With the plugin off, those two send nothing. Never set a
MAME to **Windows** for either program, as MESH then won't install or update the plugin on any of your MAMEs.

**Serve Windows Output** and **Serve Network Output** are on Settings > Hardware Control, on Windows
only.

### What MAME's output mode changes

MESH sets every version of MAME to Network unless you pick another mode. On MAME 0.289 and later, and on
None or Console, the MSOP Plugin sends its outputs to MESH on a port of its own. That is `127.0.0.1:8004`,
unless you change **MSOP Ingest Port** on Settings > Hardware Control.

| MAME's output mode | What is on port 8000 |
|---|---|
| **Network** | The game's own outputs, from MAME. On MAME 0.288 and earlier, the plugin's are there too. |
| **Windows**, MAME 0.289 and later | Every output, from MESH, while the plugin is connected to it. |
| **Windows**, MAME 0.288 and earlier | Every output, from MESH, with **Serve Network Output** on. |
| **None** or **Console** | Every output, from MESH, while the plugin is connected to it. |

With the plugin off, **Windows** needs **Serve Network Output** on every version of MAME, and **None** and
**Console** send nothing.

**More detail**

- A program that connects to MESH during a game is sent each output's value as it stands.
- MESH never serves port 8000 while another program, such as MAME, is sending on it.
- MESH sends no Windows messages of its own while a MAME with the MSOP Plugin on is set to Windows output,
  while Windows is the Preferred Method, or while any other MAME that sends Windows messages is open.
- While it does send them, MESH listens for a MAME's alone, so it won't hear another program that sends its
  outputs that way. It hears no MAME, and goes on sending, if Output Interception is Exclusive with Network
  preferred, or if you run only one of MAME and MESH as administrator.
- MESH never passes on the outputs it takes from DOF, on port 8000 or as Windows messages.
- OutputHooker's default method is Priority. It follows one source at a time and prefers the network, so
  it never sends a command twice.
- On MAME 0.289 and later with Windows output, MESH leaves out the game's own outputs if Output
  Interception is Exclusive with Network preferred.
- On MAME 0.288 and earlier with None or Console, the game's own outputs need MSOP 9.4.0 or later.

## INI commands

The commands are in groups, each with what to know about it underneath. HOTR's column is for INI
files. If a file holds one command marked **N** in that column, HOTR refuses the whole file.

### Serial, network and HID

| Command | What it does | MESH | MAMEhooker 5.1 | OutputHooker 1.7 | QMamehook 2.2 | HOTR 1.3.1 |
|---|---|---|---|---|---|---|
| `cmo` | Opens a COM port | Y | Y | Y | Y | Y |
| `cmc` | Closes a COM port | Y | Y | Y | Y | Y |
| `css` | Sets a COM port's speed and format | Y | Y | Y | N | Y |
| `csl` | Sets a COM port's DTR and RTS lines | N | Y | N | N | N |
| `cmr` | Reads from a COM port into a buffer | N | Y | N | N | N |
| `cmw` | Writes text to a COM port | Y | Y | P | Y | Y |
| `tsc`, `tsd` | Opens and closes a TCP connection | Y | N | P | N | N |
| `tss` | Sends text over TCP | Y | N | P | N | N |
| `udp` | Sends over UDP, as text (type 1) or hex (type 2) | Y | N | Y | N | N |
| `hpr` | Sends an HTTP POST | Y | N | P | N | N |
| `ghd` | Writes bytes to a HID device | Y | Y | Y | N | Y |

- **The COM port.** MESH takes its name or its number, so `cmo COM3` and `cmo 3` are the same. OutputHooker
  takes only the number. QMamehook takes the gun's place in its own list and not the port's number.
- **`cmo`, `css` and `cmc`** connect and disconnect the player's device on that COM port. The speed
  comes from the player's box on Peripherals > Devices, whatever the file says. QMamehook runs `cmo` only on
  the `MameStart` line, and `cmc` only on the `MameStop` line.
- **`tsc` and `tsd`** do the same for a player's network device. The address comes from the same tab.
  OutputHooker has connections 1 and 2 only, for these and for `tss`.
- **`tss`** to the Sinden software is refused where it would stop that software.
- **`cmw`** in OutputHooker sends only the text before the first space.
- **`hpr`** is written `hpr <url> [content-type] <body>`. OutputHooker needs the content type. MESH uses
  `application/json` without one, for a body that starts with `{` or `[`. Give the type for any other body, as
  MESH takes its first word to be the type. MESH skips an `hpr` that goes to a device Native LED Control is
  driving.
- **The body of an `hpr`** ends at its first space in OutputHooker, so write one for it with no spaces. In MESH
  it ends at its first comma outside quotes, `{}` and `[]`. In an `.mhs` script, each line is one command.
- **`ghd`** gives a vendor ID, a product ID and a device number. The next part says how MESH counts.

#### Which device a `ghd` number means

MESH counts the HID interfaces that have those two IDs, in the order of their device paths. Where a
player's lightgun has those IDs, it counts lightguns instead, once each. Two Aliens are devices 1 and 2,
however many interfaces each one shows.

**More detail**

- Which Alien is device 1 doesn't follow the players. It stays the same while the guns stay plugged in
  as they are.
- Some gun profiles name the interface to write to, as the AimTrak's does. MESH then writes to that
  interface of each gun, and writes nothing to a gun without it.
- A `ghd` line you wrote that counts such guns by their interfaces may find no gun, or another one.
- In the files MESH writes, a player's HID gun is numbered among the cabinet's HID guns with the same
  IDs, in player order. A player who is switched off, or on another kind of profile, isn't counted.
- OutputHooker and HOTR count every HID interface with those IDs as a device, and write to the one they count,
  whichever a profile names. MESH leaves the second of two such guns out of their files where the two counts differ.

### Timing, buffers and scripts

| Command | What it does | MESH | MAMEhooker 5.1 | OutputHooker 1.7 | QMamehook 2.2 | HOTR 1.3.1 |
|---|---|---|---|---|---|---|
| `nll` | Does nothing. In MESH, `nll <ms>` waits that long | Y | Y | Y | N | Y |
| `wat` | Waits for a number of milliseconds | Y | Y | N | N | N |
| `sbf`, `ibf`, `bmo` | Set a buffer, change one character of it, and do sums | Y | Y | N | N | N |
| `rfs`, `lop`, `lfs`, `kls` | Run an `.mhs` script file, once or in a loop | Y | Y | N | N | N |

No command waits in every program. `nll <ms>` waits only in MESH, and `wat` waits only in MESH and
MAMEhooker. OutputHooker's own check of a file reports `wat` as an error. MESH writes `nll <ms>` in its own copy
and `wat` in MAMEhooker's, and leaves the pauses out for the other programs.

MESH also keeps each gun's shortest gap between commands as it sends them. That is the profile's
`Command_Interval_ms` after every command, and its Recoil Rate Limit between recoils while Lightgun
Recoil Rate Ceiling is on.

### LED controllers

| Command | What it does | MESH | MAMEhooker 5.1 | OutputHooker 1.7 | QMamehook 2.2 | HOTR 1.3.1 |
|---|---|---|---|---|---|---|
| `lws`, `lwp`, `lwc`, `lwr`, `lwk` | Light a LED-Wiz | Y | Y | Y (not `lwr`) | N | N |
| `uls`, `uli`, `ulk` | Light an Ultimarc PacDrive or PacLED64 | Y | Y | Y | N | Y |
| `ulf`, `uld` | Set an Ultimarc board's fade time, and the delay between the steps of a script stored on it | N | Y | Y (`ulf` only) | N | Y (`ulf` only) |
| `ulc`, `ulp` | Work with the scripts stored on an Ultimarc U-HID | N | Y | N | N | N |

MESH fades lights itself, and sets the board's own fade time to zero as it connects, so it doesn't run
`ulf`. OutputHooker accepts a `ulc` line, which it means for one light's colour, and does nothing with it. It
does nothing with an `lwr` line either, unless one more word follows the pulse rate.

#### While Native LED Control is on

With Native LED Control off, MESH runs every command marked **Y**. With it on, a board has two things
that want to light it, so it depends on the board.

| Board | What happens to the command |
|---|---|
| An Ultimarc board MESH's lighting doesn't drive | It runs as it does with Native LED Control off. |
| A PacLED64, a Nano-LED or an I-PAC Ultimate I/O that MESH's lighting drives | `uls` and `uli` run on pins with no light mapped to them. `ulk` puts out only the pins the INI file lit. |
| A PacDrive, U-HID or Blue-HID that MESH's lighting drives | It is skipped, as every write sets the whole board. |
| Any LED-Wiz, lit by MESH or not | It is skipped, for the same reason. |

Map a pin if you want effects and game colours on it. Leave it unmapped if your INI file should light it.

#### Which board a device number means

A device number counts the boards that are plugged in, starting at 1. If a board is plugged in or taken
out during a game, the numbers after it move.

- **LED-Wiz.** They are counted in product ID order. Device 1 is the plugged-in board with the lowest unit
  number, whatever that number is.
- **Ultimarc.** They are counted in product ID order, then version number. The count takes in the
  PacDrive, U-HID, Nano-LED, PacLED64, Ultimate I/O, ServoStik, USB Button and Blue-HID.

**More detail**

- A ServoStik or USB Button takes a number and is sent nothing.
- MESH counts Ultimarc boards as Ultimarc's own library does, with one exception. Where a board has a
  lower version number than one with a lower product ID, the library goes by the order Windows lists
  them in. MESH keeps to product ID order.
- A Blue-HID has no Ultimarc ID. MESH takes any HID interface on usage page 1 with nine-byte input and
  output reports to be one, and sends it the Blue-HID's message for 16 outputs. Another manufacturer's
  device of that shape is counted and sent the message too.
- An interface isn't taken for a Blue-HID if it has Ultimarc's vendor ID and the product ID of another
  board in the list above. Nor is a keyboard, keypad, mouse or pointer. Windows keeps those for itself, so
  Ultimarc's library doesn't count them either.
- MESH sends each board its own USB reports. A LED-Wiz gets SBA and PBA reports, a PacDrive gets a 16-bit
  mask, and a PacLED64 gets a report for each pin, which is the report ID and four bytes.

### Rumble and force feedback

| Command | What it does | MESH | MAMEhooker 5.1 | OutputHooker 1.7 | QMamehook 2.2 | HOTR 1.3.1 |
|---|---|---|---|---|---|---|
| `xip`, `xia` | Rumble a gamepad through XInput | Y (Windows) | Y | N | N | N |
| `dff`, `ffa`, `ffb` | Force feedback and rumble | P (Windows) | Y (`dff`, `ffa`) | Y (`ffb`, `ffa`) | N | N |
| `ffe`, `fft` | Play and change force feedback effect files | N | Y | N | N | N |

MESH plays these as gamepad rumble, through XInput.

**More detail**

- XInput has no joystick numbers of MAMEhooker's kind and no direction for a force. The strength in
  MAMEhooker's `ffa` therefore drives both motors. MESH turns each gamepad off once its time is up.
- MAMEhooker's `ffa` has six values and OutputHooker's has five, so MESH tells them apart by the count.
  OutputHooker's gives a strength for each motor, and MESH uses both.
- Force feedback wheels and `.ffe` files don't work through these commands.
- An I-PAC in XInput mode looks like an Xbox 360 gamepad, and takes rumble as a change to its settings.
  While one is in that mode, MESH sends no rumble to a gamepad with that identity, or to one it can't
  identify. Other gamepads rumble as usual.

### Sound, speech and displays

| Command | What it does | MESH | MAMEhooker 5.1 | OutputHooker 1.7 | QMamehook 2.2 | HOTR 1.3.1 |
|---|---|---|---|---|---|---|
| `ply`, `pya` | Play a wav, now or after the one playing | Y | Y | Y (`ply` only) | N | N |
| `dsp`, `dss` | Play a wav on a chosen sound device, and stop or replay it | P | Y | N | N | N |
| `spk` | Speaks text | Y | Y | N | N | N |
| `lds`, `sds`, `sdf` | Show artwork on a second screen, change it and save a picture of it | Y | Y | N | N | N |
| `kbd` | Lights the lock keys' lights on a keyboard | Y (Windows) | Y | N | N | N |

- **`ply`** in OutputHooker takes a file in its own `sounds` folder, by a name with no spaces. If the file isn't
  there, OutputHooker shows an error and loads nothing after that line.
- **`dsp`** plays on your default sound device, once or in a loop. MESH ignores the device, volume and
  balance in the command. **`dss`** works in full.
- **`spk`** uses the voice of your operating system, which is SAPI on Windows, `say` on macOS and
  `spd-say` on Linux.
- **`kbd`** works by pressing the lock key.

### Programs and files

| Command | What it does | MESH | MAMEhooker 5.1 | OutputHooker 1.7 | QMamehook 2.2 | HOTR 1.3.1 |
|---|---|---|---|---|---|---|
| `cmd`, `cdw` | Start a program, and wait for it with `cdw` | Y (switch) | Y | N | N | N |
| `apl`, `apc` | Start a program and close it | Y (switch) | N | Y | N | N |
| `cpy`, `kll` | Copy a file and delete one | Y (switch) | Y | N | N | N |

These can start and close programs, and change your files, so MESH runs them only with **Allow App &
File Commands** on. It is on Settings > Hardware Control, under MESH runs your Hooker INI files, and it
is off by default.

While `cdw` waits, the commands behind it wait too, as in MAMEhooker. MESH ignores the window state in
`cmd` and `cdw`. It follows the one in `apl`, where 1 is hidden, 2 is minimised and 3 is maximised.

### Other commands

| Command | What it does | MESH | MAMEhooker 5.1 | OutputHooker 1.7 | QMamehook 2.2 | HOTR 1.3.1 |
|---|---|---|---|---|---|---|
| `ref` | Looks for devices again | Y | Y | N | N | N |
| `smp` | Multiplies a value | N | Y | N | N | N |
| `lwa` | Plays a LED-Wiz animation file | N | Y | N | N | N |
| `log`, `qut` | Write the program's log, and close the program | N | Y | N | N | N |
| `iws`, `iwc`, `iwr`, `iwk` | Light an IOWarrior | N | Y | N | N | N |
| `mls`, `mlc`, `mlr`, `mlk` | Light a MaLa board | N | Y | N | N | N |
| `lhs`, `lhc`, `lhr`, `lhk` | Light an IOWarrior 40 set up as a LED-Wiz | N | Y | N | N | N |
| `wii` | Lights and rumbles a Wii Remote | N | Y | N | N | N |
| `lpt`, `lpe` | Write to a parallel port | N | Y | N | N | N |

In MESH, these take their place.

- **`smp`.** Use `bmo`.
- **`lwa`.** Turn the animation into an `.mhs` script.
- **`log`.** Export a log from Diagnostics > Device Monitor or Output Monitor.
- **`qut`.** An INI file can't close MESH.

The boards that `iws`, `mls` and `lhs` light are no longer made. A Wii Remote needs Bluetooth pairing and
a parallel port needs a driver of its own, and MESH has neither.

### Commands only MESH has

Use these only in files for MESH. OutputHooker reports a command it doesn't know as an error, and MAMEhooker
writes a syntax error in its log.

| Command | How to write it | What it does |
|---|---|---|
| `evt` | `evt <output> [value]` | Sends an output to your lights and peripherals as if the game had sent it. `evt P1_Damage 1` plays the damage effect and sends the gun's damage command, so the file needn't name any hardware. |
| `osd` | `osd <duration_ms> <text>` | Shows text at the bottom centre of the main screen, over the game, and then hides it. `osd 2000 LOW_AMMO!` shows LOW AMMO! for two seconds. |

**More detail**

- An `evt` with no value sends 1.
- An `evt` can set off another `evt`, up to three in a row. MESH stops there, so two that set each other off
  can't go round for ever.
- Where a profile repeats a recoil while the trigger is held, the line's own `evt` commands are sent with the
  first recoil alone.
- The time for `osd` is from 250 ms to 60 seconds. The text never takes the focus from the game.

## Values and how lines are written

| Feature | MESH | MAMEhooker 5.1 | OutputHooker 1.7 | QMamehook 2.2 | HOTR 1.3.1 |
|---|---|---|---|---|---|
| `%s%`, the output's value | Y | Y | Y | Y | Y |
| `%s%` among the bytes of a `ghd` | Y | ? | Y | N | Y |
| `%b1%` to `%b10%`, the buffers | Y | Y | N | N | N |
| `%outputname%`, another output's value | Y | Y | N | N | N |
| `%rom%`, `%parent%` and `%driver%` | Y | Y | N | N | N |
| `%comma%`, a comma in the text | Y | Y | N | N | N |
| `_` for a space in text | Y | Y | N | N | N |
| `%b%s%%`, one value inside another | Y | Y | N | N | N |
| `%s.hex%`, a value as a hex byte | Y (MESH only) | N | N | N | N |
| `%d1%` and `%d0%`, a value's digits | N | N | N | N | Y (its own gun files) |
| `D:<ms>`, a delay inside a line | N | N | N | N | Y (its own gun files) |
| `\|` between what to do for each value | Y | Y | P | P | Y |
| `,` between commands | Y | Y | Y | Y | Y |
| `0xNN` and `"text"` in a `cmw` | Y (MESH only) | N | N | N | Y (its own gun files) |

- **`|` in OutputHooker.** It splits a line at its commas first, so a `|` covers only the command it is in.
  In `nll|cmw 1 a,cmw 1 b`, the second command runs at 0 too. In a file for OutputHooker alone, give each
  command its own, as in `nll|cmw 1 a,nll|cmw 1 b`. MESH splits a line at each `|` first, so it would send
  only one of the two. OutputHooker also passes over an empty part, so write `nll` there.
- **`|` in QMamehook.** It knows only off and on, and goes by the value's last digit, so 10 counts as off. On
  such a line, its `%s%` is 0 or 1 and not the value.
- **`|` on `MameStart` and `MameStop`.** MESH runs every part in turn, and OutputHooker runs only the first.
  Commas between the commands work in MESH, OutputHooker and QMamehook.
- **`%s%` in a `ghd`.** Write two for a number of two digits. The first gives the tens and the second the
  units, so use them where you would want `%d1%` and `%d0%`. One alone sends only the first digit, so 12
  sends 1. A value over 99 sends its first two digits. OutputHooker does the same.
- **`%parent%` and `%driver%`.** MESH doesn't hold a game's parent or driver, so both give the ROM name.
- **`.hex`.** It gives `00` to `FF`, for 0 to 255. A value above that gives `FF`, and one below 0 or one that
  isn't a number gives `00`. Don't use it on a buffer that already holds hex, as MESH reads the buffer as a
  decimal number. MESH warns you if you do.
- **`0xNN` and `"text"`.** A `cmw` that starts with `0x` and holds only these is sent as raw bytes, as a
  Xenas gun needs. OutputHooker sends the characters themselves. QMamehook does too, but leaves out the quotes.
  A profile that needs this says so in its description, and works in full only in MESH, or in HOTR from its own
  gun files.
- **`\xHH`, `\r`, `\n`, `\t`, `\0` and `\\`.** MESH sends each of these in a `cmw` as the one byte it names, as
  a Sinden on Direct Serial needs. OutputHooker sends the characters themselves. QMamehook changes them as it
  reads the file, so don't rely on them there.

### Underscores and spaces

MAMEhooker reads `_` as a space in variable names and in the text a command sends. MESH does the same in the
text of `cmw`, `tss`, `spk` and `osd`, in what `sbf` and `ibf` put in a buffer, and in the options `cmd` and
`cdw` give a program. A `cmw` sent as raw bytes keeps its underscores.

`udp` is OutputHooker's command, so MESH sends its text as written, as OutputHooker does. If your file was
written for MAMEhooker's rule, turn on **Underscores as Spaces in UDP Text**. It is on Settings > Hardware
Control, under MESH runs your Hooker INI files. It also reads `%comma%` as a comma. It never changes a hex
`udp`.

One case differs from MAMEhooker. If a game has outputs named both `Speaker_2` and `Speaker 2`, then
`%Speaker_2%` gives the one with the underscore in MESH, and the one with the space in MAMEhooker.

### The order values are filled in

`%s%` is filled in first, then every other value. That is why `%b%s%%` works.

In MESH, a `%` inside the output's own value is only ever text. A value of `%led1%` is sent as those six
characters, and not read as the output `led1`. MAMEhooker's documentation doesn't say what it does here.
Games send numbers in practice, so you are unlikely to meet this.

## How an INI file is laid out

| Part of the file | What MESH does |
|---|---|
| `[Output]` or `[Outputs]` | Reads either. MAMEhooker writes the first, and its readme names the second. |
| `default.ini` | Uses it for every output and `[General]` line the game's own file leaves out or leaves empty. The game's file wins, as in MAMEhooker. |
| `MameStart`, `MameStop` | Runs the first as a game loads. Runs the second as the game ends, as another one loads, and as Native Peripheral Control stops. A `\|` on these lines goes between steps, and MESH runs them all in order. |
| `MameHookerStart`, `MameHookerStop` | Runs them as Native Peripheral Control starts and stops, every step in order. MESH reads the first from `default.ini`, and the second from there or from the last game's file. |
| `StateChange` | Runs it each time any output changes, beside that output's own line. |
| `OnPause`, or the older `Pause` | Runs it when the `pause` output changes, from MAME or from the MSOP Plugin. |
| `OnRotate` | Runs it when an output with a name that starts with `Orientation` changes. |
| `[KeyStates]`, with its `RefreshTime` | Not supported. MESH doesn't watch the keyboard for these. |

An output's line runs each time its value changes, which includes going from on to off. Use `|` to say what
to do for each value. A value past the last part uses the last part, and so does one that isn't a number.

MAMEhooker turns everything off when a game pauses. MESH doesn't, so write an `OnPause` line if you want
it. For something that happens on a key press, use a program made for keys, or MAME's own hotkeys.

## The folder your files go in

MESH reads INI files from the `GamesExportINI` folder in its settings folder. You can copy a MAMEhooker
pack into it. **Hooker Content Folder** on Settings > Hardware Control can point MESH at another folder. If
that folder isn't there, MESH uses `GamesExportINI` and doesn't say so.

```
GamesExportINI/
  default.ini                  used under every game's file
  <rom>.ini                    a file you add, which wins over the one MESH wrote
  <platform>/<rom>.ini         the files MESH writes
  ini/                         MAMEhooker's own layout. If it is there, MESH reads
                               it in place of the top folder
  scripts/<name>.mhs           scripts for rfs and lfs
  displays/default.dis         the place and size for a display that gives none
  displays/<name>/<name>.dis   display artwork, with its pictures
  sounds/                      sounds
```

If you change a file MESH wrote, MESH copies yours to `Backups/Hooker Files` before it replaces or removes
it.

**More detail**

- A script may use `BREAK` and `lop`. MESH stops at 5,000 commands, so a loop with no end can't hold up
  everything else.
- MESH reads `default.dis` only from the top of `displays/`. A display takes from it any of its position,
  width and height that its own file leaves blank.
- In the name of a picture inside a `.dis`, `%rom%` gives the ROM name, and `%rpd%` tries the ROM name and
  then `default`.
- A sound's path can be a full one, or one inside this folder, such as `sounds\hit.wav`.

### The copies in another program's folder

MESH can also write the files into a hooker program's own `ini` folder. It writes the one file the program opens
for each game, in the form [Which commands MESH writes](#which-commands-mesh-writes) describes.

- **LED controllers.** The files leave out the LED-Wiz and Ultimarc commands unless **Lights the LED Controllers**
  on Settings > Hardware Control gives the program your LED controllers. A hooker program runs every command in a
  file, and an LED controller can take commands from only one program.
- **A file of your own.** If a file with a command in it is already where the program opens it, a compile leaves
  it and tells you. To use MESH's, delete yours and compile again. An update of the MSOP Plugin replaces it, after
  it copies it to `Backups/Hooker Files`.
- **If MESH reads its own files from that folder,** it writes every platform's files there in MESH's form, each
  in its platform's folder as in `GamesExportINI`. A compile replaces one you changed, once it is copied to
  `Backups/Hooker Files`. The program can't drive a serial lightgun from them. Health Checks says so and what to
  do.

### Display windows

A display window sits over everything on its screen, has no border and never takes the focus from the game.

- **Position.** The numbers in the `.dis` file are desktop pixels, as in MAMEhooker, so a negative one
  reaches a screen to the left or above. A position that is on no screen is used as written, and the window
  is never moved.
- **A game that changes the resolution.** MESH remembers which screen the artwork is on, so it stays there
  when Windows moves your screens. In MAMEhooker it stays at the old position.
- **One at a time.** Opening a display closes the last one. A new game or stopping MESH's peripherals closes
  it too.
- **`sdf`** always saves a PNG, whatever the file's name ends in.

## What to know about each program

**MAMEhooker 5.1** is for Windows only. The format is its own, and it has the most commands for scripts. Its
documentation doesn't say how it treats `%s%` among the bytes of a `ghd`, so a gun's digits may not show
there.

**OutputHooker 1.7** has the widest choice of devices after MESH, and adds the network commands `tsc`, `tss`,
`udp` and `hpr`. It shows an error for a command it doesn't know, such as `wat` or `D:`, and doesn't load the
rest of that file. It sends `%d1%` as text. Never put `wat`, `D:` or `%d1%` in a file for it.

**QMamehook 2.2** is for serial lightguns, and only those on its list. They are OpenFIRE (`0xF143`), GUN4IR
(`0x2341`), Blamcon (`0x3673`) and RS3 (`0x0483`). An Rkade has GUN4IR's ID, so it is taken too. On Linux you
have to load the RS3's driver by hand. It runs `cmo`, `cmw` and `cmc`, and no other command.

- **The number in each command** is the gun's place in QMamehook's list, and not the Windows COM port. The list is
  in product ID order, lowest first, unless you start it with `-s`. MESH works the number out for that order, so
  please don't use `-s` with MESH's files. Any Arduino has GUN4IR's ID, so it takes a place too.
- **The folder it reads** is `%LOCALAPPDATA%\QMamehook\ini` unless you start it with `-p`. MESH starts it with `-p`
  and the `ini` folder beside it. If you start it yourself, do the same, as in
  `QMamehook.exe -p "C:\QMamehook\ini"`.
- **If a file in its own folder has a command in it,** MESH starts it without `-p`, so your files there still work.
  The compile then tells you that MESH's aren't read.

**Hook Of The Reaper 1.3.1** has its features for guns in its own gun files, and not in INI files.

- Digits (`%d1%`), delays (`D:`) and raw bytes.
- The AimTrak's recoil command.
- A gap between commands for each gun. That is 250 ms for an AimTrak, 40 to 65 ms for an Alien, and 110 or
  145 ms for an RS3's `Z0`.

**MESH** runs the whole of MAMEhooker's language that this document marks **Y**, from an INI file or from your
profiles as a game plays. It also has these of its own.

- It drops commands that have waited too long, so a burst of them can't build up a delay.
- MESH's lighting can drive a gun's own light. It does so while it runs, for a serial gun with **Enable
  Lighting Effects** on and a profile that has a light. The light commands (`LED_*`) in that gun's profile
  aren't sent then. With **Enable Lighting Effects** off they aren't sent either, nor written into INI
  files. For every other gun they are sent as usual. MESH can't leave them out of an INI file it runs, so
  turn off **Enable Lighting Effects** or that gun may flicker.
- A profile can repeat a recoil while the trigger is held (`Recoil_While_Held`). The files MESH writes don't
  have this, so a program that runs them, MESH included, fires one recoil each time the output turns on.
