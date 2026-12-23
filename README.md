# Bubble Client

A free, open-source, Wurst-style hacked client for Minecraft: Java Edition 26.3
running on Sunrise / Starling (Android). It is one Sunrise native mod (`.smod`,
Rust) that compiles in Starling under **Options > Mods > Compile**.

Bubble Client is a port of [Wurst](https://www.wurstclient.net/)
([Wurst7](https://github.com/Wurst-Imperium/Wurst7), GPL-3.0). Module names,
command names and behaviour follow Wurst. Bubble Client is licensed under
GPL-3.0 (see `LICENSE`); Wurst's authors and contributors keep credit for the
original design and logic.

## What it does today (v0.1.0, Milestone 1)

- Module registry with on/off state and settings: toggle (checkbox), slider,
  mode, and keybind.
- Wurst-style `.` commands in chat (never sent to the server):

  | Command | What it does |
  | --- | --- |
  | `.help [command]` | Show help. |
  | `.t <hack> [on\|off]` | Toggle a hack (alias `.toggle`). |
  | `.enabledhax` | List enabled hacks. |
  | `.features` | List every hack in this build. |
  | `.settings <hack>` | List a hack's settings. |
  | `.setmode <hack> <setting> <value>` | Change a mode setting. |
  | `.setslider <hack> <setting> <value>` | Change a slider setting. |
  | `.setcheckbox <hack> <setting> <on\|off>` | Change a checkbox setting. |
  | `.bind <hack> [key]` | Show or set a hack's key. |
  | `.unbind <hack>` | Clear a hack's key. |
  | `.binds` | List keybinds. |

- Keybinds: one registered key mapping per hack in **Options > Controls**
  (category **Bubble Client**), bindable in-game with `.bind`.
- HUD: **Bubble Client v0.1.0** logo at top-left and the list of enabled hacks
  at top-right. F1 hides it with the rest of the HUD.
- Load sign: a chat line when you enter a world.
- State (on/off and settings) is saved to
  `<game dir>/sunrise-mod-data/bubble_client/state.txt`.
- Five working hacks:
  - **AutoSprint** - sprints when you walk forward (setting: All directions).
  - **Timer** - changes the client tick speed (setting: Speed 0.1 to 10.0).
  - **NoFog** - removes world fog.
  - **NoFireOverlay** - hides the fire overlay when you burn.
  - **NoBackground** - removes the dark background behind screens.

## Build and test

```sh
cargo sunrise-mod check    # type-check against the pinned SDK
cargo test                 # test the registry and commands without the game
cargo sunrise-mod build    # pack target/sunrise-mod/bubble_client.smod
```

The pinned Sunrise build is in `sunrise-mod.toml`. On the phone, copy the
`.smod` into the Starling folder, open **Options > Mods**, enable it and tap
**Compile**. See `ROADMAP.md` for the full Wurst feature checklist.

## Licence

GPL-3.0-only. See `LICENSE`.
