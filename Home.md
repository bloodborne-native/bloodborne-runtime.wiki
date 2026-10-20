# bloodborne-runtime

What runs Bloodborne (PS4, CUSA03173 1.09) outside a PS4: it loads the game's executable, provides
the PS4 system libraries the game calls, and draws its graphics through Vulkan (MoltenVK on macOS,
or experimentally its own Metal encoding: [Native renderer](Native-renderer)) with a renderer
derived from [shadPS4](https://github.com/shadps4-emu/shadPS4). It is built on
[bbport](https://github.com/deadinside28/bloodborne_pc) by deadinside28, whose releases keep being
merged here (now 0.51).

**Players:** the app and its guides are in [bloodborne-mac](https://github.com/bloodborne-native/bloodborne-mac)
([wiki](https://github.com/bloodborne-native/bloodborne-mac/wiki)).

## Pages

- [Building from source](Building-from-source): build, run, environment variables, developer tools.
- [How it works](How-it-works): the translator, the runtime, the renderer.
- [macOS performance](macOS-performance): what limits the game on Apple GPUs, and what was changed.
- [Opening-video stability](Stability): release comparison and assertion inventory.
- [Native renderer](Native-renderer): the plan for drawing with each platform's own GPU API, and
  what was measured.
- [Upstream notes](Upstream-notes): bbport's design notes and change logs.
- [Credits and licenses](Credits-and-licenses)

| Repository | |
|---|---|
| [bloodborne-recomp](https://github.com/bloodborne-native/bloodborne-recomp) | The recompiler and bbcpu (the `recomp/` submodule) |
| **bloodborne-runtime** | Loads the game: the PS4 libraries, the renderer |
| [bloodborne-launcher](https://github.com/bloodborne-native/bloodborne-launcher) | The independent launcher: profiles, saves and settings |
| [bloodborne-mac](https://github.com/bloodborne-native/bloodborne-mac) | Packages the launcher as the macOS app |

## Stretched geometry fixed (2026-10-18)

The stretching/vertex explosion and missing walls after visiting several areas were MoltenVK
drawing data from past 4 GiB in the imported guest memory pool. Bindings from 3 GiB now use a
second import of the pool's upper part, so no offset reaches 4 GiB (`BB_POOL_SPLIT=0`: off).
On the Iosefka's Clinic route the split stayed clean and the same build without it stretched.
[Stability](Stability#stretching-the-cause-and-the-fix-2026-10-18) has the evidence.

## Stability check (2026-10-13)

Five further isolated openings and two self-contained downloaded-package openings completed,
all observed as successful; one package check used an empty project cache. Packaged copied-save
gameplay passed a 90-second hold at 47.3 FPS and 22.9 ms p90. No fault, GPU assertion or
invalid-mutex panic appeared. Historical faults remain on the watch list, and N4 remains
paused. [Stability](Stability) records the excluded mixed-driver check and test limits.

[App 0.7.0](https://github.com/bloodborne-native/bloodborne-mac/releases/tag/v0.7.0) fixes the stretched
geometry (vertex explosions), missing walls, black sky and objects popping in after playing
for a while, and adds local trophy
tracking to the launcher. [App 0.6.0](https://github.com/bloodborne-native/bloodborne-mac/releases/tag/v0.6.0)
introduced the launcher, profiles/saves and changelog notices.
