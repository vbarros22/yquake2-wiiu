# Yamagi Quake II for the Wii U

[![Wii U build](https://github.com/vbarros22/yquake2-wiiu/actions/workflows/wiiu.yml/badge.svg?branch=wiiu)](https://github.com/vbarros22/yquake2-wiiu/actions/workflows/wiiu.yml)

**Quake II, The Reckoning and Ground Zero on the Wii U**, running natively under [Aroma](https://aroma.foryour.cafe/).

This is a port of [Yamagi Quake II](https://github.com/yquake2/yquake2). It uses the game's OpenGL 3.2 renderer unchanged, drawing through
[gx2gl](https://github.com/vbarros22/gx2gl), an OpenGL 3.3 implementation on top of the Wii U's GX2.

> **Version 0.3.0** · tested on one real Wii U (Aroma) · you need your own copy of the game data
>
> Made with supervised AI; every ✅ below was checked by a person on a physical console. [How it was made ↓](#how-this-port-was-made)

**[⬇ Download the latest release](https://github.com/vbarros22/yquake2-wiiu/releases)**

| | |
|---|---|
| ![Fighting in the base game](wiiu/screenshots/base-fight.jpg) | ![Lava caves](wiiu/screenshots/lava-cave.jpg) |
| ![Storage room](wiiu/screenshots/base-crates.jpg) | ![Picking The Reckoning in the mods menu](wiiu/screenshots/mods-menu.jpg) |

<sub>Captured on a Wii U at 1080p.</sub>

---

## What works

| | Meaning |
|---|---|
| ✅ | Works, verified on a real console |
| ⚠️ | Works, with a caveat |
| 🚧 | Not implemented yet (could be) |
| ❔ | Not tested yet |

### Games

| | Status | Notes |
|---|:---:|---|
| Quake II (full game) | ✅ | the `.pak` files from Steam, GOG or the CD |
| The Reckoning (`xatrix`) | ✅ | Game → mods |
| Ground Zero (`rogue`) | ✅ | Game → mods |
| Saving and loading | ✅ | each game keeps its own saves |
| Quake II demo | ❔ | `pak0.pak` from the demo should work |
| Other mods | ⚠️ | only mods without game code of their own: their maps and models run on the base game's code |
| Mods with their own game code (CTF, Zaero…) | 🚧 | can be built in the same way as the mission packs |
| Multiplayer, LAN and online | 🚧 | single player only |

### Graphics and sound

| | Status | Notes |
|---|:---:|---|
| OpenGL 3.2 renderer (`gl3`) | ✅ | through gx2gl |
| TV and GamePad | ✅ | the TV picture is mirrored to the GamePad, at the TV's resolution (720p or 1080p) |
| Shader cache on the SD card | ✅ | the first run compiles shaders, later runs load them (`sd:/wiiu/apps/yquake2/shadercache/`) |
| Sound effects | ✅ | |
| Music | ❔ | Ogg Vorbis tracks in `baseq2/music/` should play; the original CD audio isn't read |
| Stencil shadows (`gl_shadows`), MSAA | 🚧 | |
| Map on the GamePad screen | 🚧 | planned |

### Controls and system

| | Status | Notes |
|---|:---:|---|
| GamePad buttons and sticks | ✅ | |
| Pro Controller | ✅ | together with the GamePad: either one plays, and it can be connected while playing |
| Wii Remote + Nunchuk | ✅ | free aim with the pointer, as in Wii shooters (needs a Sensor Bar) |
| Classic Controller | ❔ | |
| GamePad rumble, touch screen look | 🚧 | planned |
| On-screen keyboard | 🚧 | planned (console commands, player name) |
| HOME Menu, closing the game | ✅ | |
| Crash and slow-frame log | ✅ | `sd:/wiiu/apps/yquake2/yquake2.log` |

---

## Installing

1. Copy `yquake2.wuhb` to `sd:/wiiu/apps/`.
2. Copy the game data to `sd:/wiiu/apps/yquake2/baseq2/`: the `.pak` files from your copy's `baseq2` folder (Steam, GOG or the CD).
3. Mission packs (optional): copy each pack's `.pak` files, and its `music/` folder if you have one, next to `baseq2`.

```
sd:/wiiu/apps/yquake2.wuhb
sd:/wiiu/apps/yquake2/baseq2/pak0.pak
sd:/wiiu/apps/yquake2/xatrix/pak0.pak    The Reckoning (optional)
sd:/wiiu/apps/yquake2/rogue/pak0.pak     Ground Zero (optional)
```

Open the mission packs in **Game → mods**. Configs, savegames and screenshots go to each game's folder, and the log of the last run to
`sd:/wiiu/apps/yquake2/yquake2.log`.

## Controls

The image is shown on the TV and mirrored to the GamePad.

| Button | Action |
|---|---|
| Left stick / right stick | move / look |
| ZR | fire |
| ZL or A | jump |
| B | crouch |
| R / L | next / previous weapon |
| X | inventory |
| Y | use item |
| D-pad left / right | previous / next item |
| D-pad down | drop item |
| D-pad up or − | help computer (current objective) |
| Right stick click | center view |
| Left stick click | nothing (left free for Aroma's screenshot button) |
| + | menu |

### Wii Remote + Nunchuk

| Button | Action |
|---|---|
| Nunchuk stick | move |
| Pointer | aim: the view follows the pointer and keeps turning near the edge of the screen |
| B (trigger) | fire |
| A | jump |
| Z | crouch |
| C | use item |
| D-pad left / right | previous / next weapon |
| D-pad up / down | next / previous item |
| 1 | inventory |
| 2 | center view |
| − | help computer |
| + | menu |

In the menus the D-pad or the Nunchuk stick moves, A confirms and B goes back. Pointer aiming needs a powered Sensor Bar.

There are two ways to aim, chosen with "wii remote aim" in Options → Controls → Customize gamepad:

- **free aim** (default), as in most Wii shooters: the crosshair follows the pointer and your shots go where it is, while the
  camera stays put. The camera only turns while the crosshair is near the edge of the screen, faster further out.
- **move camera**, as in [ioQuake3-U](https://github.com/Mayo1970/ioQuake3-U) (Quake III for Wii U): the view itself follows the pointer, and outside a small dead zone
  it keeps turning.

The same menu has "wii remote turn speed" (both modes) and "wii remote camera range" (move camera only). All the settings are
also in the console:

| Setting | Default | What it does |
|---|---|---|
| `wiimote_pointer_deadzone` | 0.12 | how far from the middle (0 to 1) the view starts turning on its own |
| `wiimote_pointer_sensitivity` | 0.20 | turning speed |
| `wiimote_pointer_maxdelta` | 50 | cap on the turning speed |
| `wiimote_pointer_yawrange` | 40 | degrees the view is offset with the pointer at a side edge |
| `wiimote_pointer_pitchrange` | 24 | the same, up and down |
| `wiimote_pointer_invert` | 0 | 1 inverts up and down |
| `wiimote_pointer_mode` | 1 | 1 free aim, 0 move camera |
| `wiimote_freeaim_box` | 0.6 | free aim: how far from the middle (0 to 1) the crosshair can go before the camera turns |
| `wiimote_freeaim_reach` | 0.85 | free aim: pointer offset that puts the crosshair at the screen's edge |

There is no "use" button in Quake II: doors, switches and lifts work when you walk into them, a few when you shoot them.
In the menus, A confirms and B goes back. Change the bindings in Options → Gamepad; they are saved to `config.cfg`.

## Known issues

- Starting a map, or switching to a mission pack, takes a few seconds while textures load; the first run of each map also compiles its
  shaders.

## Reporting problems

Every run writes `sd:/wiiu/apps/yquake2/yquake2.log`. Besides the console output, it lists slow frames with where the time went, and for
crashes the faulting address and a backtrace. Please [open an issue](https://github.com/vbarros22/yquake2-wiiu/issues) with the log and a photo
of the screen if something looks wrong.

---

## Building

GitHub Actions builds every push (`.github/workflows/wiiu.yml`); the `.wuhb` is in the run's artifacts. To build locally you need
devkitPro (devkitPPC, wut, `wiiu-sdl2`) and the [gx2gl SDK](https://github.com/vbarros22/gx2gl/releases):

```sh
git clone https://github.com/yquake2/xatrix ../xatrix    # optional, The Reckoning
git clone https://github.com/yquake2/rogue ../rogue      # optional, Ground Zero
cmake -S wiiu -B build-wiiu -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/WiiU.cmake \
      -DGX2GL_SDK=/path/to/gx2gl-sdk -DXATRIX_SRC=$PWD/../xatrix -DROGUE_SRC=$PWD/../rogue
cmake --build build-wiiu
```

The game code and the renderer, normally loaded as libraries, are linked into the executable. Each is first combined into one object
whose only global symbol is its entry point, so their copies of shared code don't clash with the engine's. The Wii U code is in
`src/backends/wiiu/` and `src/client/vid/glimp_wiiu.c`.

## How this port was made

The code was written with an AI assistant (Claude), supervised and directed by a person who built every change, ran it on a Wii U and
reported back with logs and photos. Nothing is marked ✅ without that. Most problems were found the same way: the port writes detailed
logs, and fixes went in only after a log showed the cause.

## Credits and license

- [Yamagi Quake II](https://github.com/yquake2/yquake2) and its [mission pack](https://github.com/yquake2/xatrix)
  [ports](https://github.com/yquake2/rogue), based on id Software's Quake II source. The original upstream README is in
  [README.yquake2.md](README.yquake2.md).
- [devkitPro / wut](https://github.com/devkitPro/wut), [SDL2 for the Wii U](https://github.com/devkitPro/SDL),
  [gx2gl](https://github.com/vbarros22/gx2gl) and [CafeGLSL](https://github.com/vbarros22/CafeGLSL).
- [ioQuake3-U](https://github.com/Mayo1970/ioQuake3-U) by Mayo1970: the reference for the Wii Remote pointer aiming.
- Wii U port by vbarros22.

GPL version 2, like Yamagi Quake II: see [LICENSE](LICENSE). Quake II's game data is not included and is not free: you need your own copy.
