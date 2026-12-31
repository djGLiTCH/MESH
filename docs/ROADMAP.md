# Roadmap

*MESH v1.0.1, December 2026*  
*Author: Jacob Simpson (DJ GLiTCH)*  
*Copyright 2026 Jacob Simpson*

This document shows what is planned for MESH after v1.0.1. The versions are in their planned order,
and each has a subject of its own.

Plans can change as people use MESH and share what they need. No version has a date, and nothing here
is a promise.

## Contents

- [What a version's numbers mean](#what-a-versions-numbers-mean)
- [v1.0.x, fixes and small improvements](#v10x-fixes-and-small-improvements)
- [v1.1.0, lightguns and emulators](#v110-lightguns-and-emulators)
- [v1.2.0, lighting priority](#v120-lighting-priority)
- [v1.3.0, pinball and DOF](#v130-pinball-and-dof)
- [v1.4.0, displays, connections and other systems](#v140-displays-connections-and-other-systems)
- [Share your ideas](#share-your-ideas)

---

## What a version's numbers mean

Each MESH version has three numbers, such as v1.2.3. The one that changed tells you what kind of
release it is.

| Number | Name | What to expect |
|---|---|---|
| First | Major | A big change to how MESH works. You may need to set some things up again, and the changelog tells you which |
| Second | Feature | New features, such as the versions planned below |
| Third | Fix | Fixes and small improvements. Your setup carries on as it was |

When a number goes up, the ones after it start again at 0. After v1.0.4, the next feature release is
v1.1.0.

## v1.0.x, fixes and small improvements

These come in one or more releases before v1.1.0, such as v1.0.2 and v1.0.3.

- **Controls you remap.** In MAME, MESH follows a pedal, stick direction, dial or trackball you move to
  other buttons. In RetroArch, it follows more of what you can remap, Neo Geo games included.
- **Button colours.** The colours of MAME games are checked against the original cabinets. More
  driving games name what each button does, and fewer games light a button they don't use.
- **Batocera and Recalbox.** MESH puts in its own service script and keeps it up to date.
- **Lightguns on your network.** MESH uses a lightgun's new address without a restart.
- **A smoother window.** MESH keeps responding while it makes a big change, such as when you change the
  theme.
- **Windows on Arm and macOS.** The first downloads for both, once they pass their tests.

## v1.1.0, lightguns and emulators

- **U-Shoot.** MESH helps you set it up, so that its settings suit your guns and lights.
- **Lightgun input modes.** Each player's lightgun can have its own input mode for a game or a
  platform. Today, one mode goes to every gun.
- **Emulator pages.** You can change or remove any copy of PCSX2 and RetroArch in their lists, the
  first one included.
- **Voices.** You can choose the speaker of a Piper voice that has more than one.

## v1.2.0, lighting priority

- **One setting for who lights your games.** You pick MESH, LEDBlinky or DOFLinx for your games, and
  MESH or LEDBlinky for the time between them.
- **Lighting shared by priority.** You put the three in order, and each game is lit by the first one
  that has effects made for it. You can also pick one for a single game.
- **Changes between animations.** You choose how one animation gives way to the next.

## v1.3.0, pinball and DOF

- **Pinball and arcade games on one cabinet.** Set Up covers Visual Pinball and PinballX as well as
  DOFLinx, so that DOF, the DirectOutput Framework, doesn't open the LED controllers MESH lights.
- **Visual Pinball's own DOF plugin.** Health Checks names the LED controllers it can open. This
  part waits for Visual Pinball's next full release.
- **MAME lightgun games.** MESH and DOFLinx can both run in the same game.

## v1.4.0, displays, connections and other systems

- **Displays.** MESH shows scores and a small picture of your control panel on a display in your
  cabinet.
- **Connections.** Other programs can read what MESH knows about the game you are playing.
- **Other systems.** Linux and macOS get more of what MESH does on Windows.

## Share your ideas

If something you need isn't here, please ask for it on [MESH's Discord
server](https://discord.gg/eXpTvEVh8F), or open a **Feature Request** on [MESH's GitHub
page](https://github.com/djGLiTCH/MESH/issues).
