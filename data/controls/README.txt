Game control files
==================

MESH reads these files to know each game's controls, the colour of each one and what it does. An
update replaces them, so please don't change them here.

Your own changes
----------------
To change a game's colours, use Control Panel > Game Controls & Colours in MESH. Your changes are
saved in your User controls folder, which Open Folder on that page opens. An update never replaces
the files there.

A file of yours has the same name as the one here, and holds only the games you changed. MESH uses
your entry for a game in place of the whole entry here. Every other game follows these files.

If you saved a game with names MESH has since corrected, and didn't change those names, you see the
right ones. Darius Gaiden and Dragon Blaze keep yours. Your file stays as it is.

What each file holds
--------------------
  colours_<platform>.json    The colour of each control in that platform's games.
  names_mame.json            What each control does in a MAME game, such as Jump.
  details_mame.json          A note on a MAME game's controls, shown under the game on Game Controls
                             & Colours. An empty note of yours hides the one here.
  controls_<platform>.json   The controls each game has.
  inputtypes_mame.json       The MAME games with a control that MAME lists as another type, such as
                             a mounted gun that it lists as a joystick. MESH doesn't read one of
                             yours.
  buttonnumbers_mame.json    The buttons a MAME game uses, where they aren't 1 up to the number MAME
                             gives it. Final Fight uses two of its three, and Out Run's one button
                             is 3. Asteroids turns with the stick, so three of its five are on
                             buttons. It also has the buttons that a game gives only a keyboard key,
                             such as the gears in F1 Exhaust Note. MESH also reads it to follow a
                             button you remap in MAME. It doesn't read one of yours.
  pedals_mame.json           The pedals a MAME game has, where that isn't one for each player. Out
                             Run has two. MAME also works a pedal from a button, and MESH reads this
                             file to light it. It doesn't read one of yours.
  players_mame.json          How many can play each MAME game, and whether they play together or take
                             turns.
  titles_<platform>.json     The title of each game.
  parents_mame.json          The parent of each MAME clone. A clone with no entry of its own uses its
                             parent's colours, names and notes.
  bios_mame.json             The BIOS each MAME game runs on, such as neogeo.
  sources_mame.json          The driver file of each MAME game. MESH needs it and the BIOS to read
                             MAME's own controller files.
  systems.json               The platforms MESH knows, with their names. MESH writes this file, and
                             doesn't read one of yours.

Colours
-------
Each game is listed by its rom name, with a colour for each control.

    "ikaruga": { "P1_BUTTON1": "Red", "P1_JOYSTICK": "#20FF80" }

A colour is White, Red, Blue, Yellow, Green, Cyan, Teal, Orange, Lime, Violet, Purple, Brown,
Magenta or a value such as #20FF80. An entry named "_default" is for every game on that platform
that has none of its own.

Naomi and Atomiswave games are in colours_mame.json, as MAME runs them and they have MAME's rom
names.

PC games
--------
PC games are on four platforms, which are teknoparrot, demulshooter, ushoot, and windows for any
other PC game. Each uses its own files alone. A TeknoParrot, DemulShooter or U-Shoot game with no
colours there uses the "_default" in colours_windows.json. If that is empty too, the game uses
your Global Default, then the Games Missing Colours setting.

Where the names, notes and players come from
--------------------------------------------
Most of the names and notes are from controls.dat 0.141.1, which its volunteers wrote. MESH adds
names for games that controls.dat has none for, and corrects some that are wrong.

players_mame.json is made from NPlayers by Nomax, (c) 2004-2025 Made Of Dreams Corp. (release
0.278, 6 July 2025, http://nplayers.arcadebelgium.be), then from controls.dat, then from the players
MAME lists. Sets that NPlayers says are no game are left out, and so is a clone that would say the
same as its parent. This file is an adaptation of NPlayers and is licensed, as NPlayers is, under
the Creative Commons Attribution-ShareAlike 3.0 Unported License
(https://creativecommons.org/licenses/by-sa/3.0/). Please see THIRD-PARTY-NOTICES.txt.
