# bloodborne-runtime

**Status and next steps:** the renderer's in [Native renderer](Native-renderer#the-layers)
(the only place they are kept); open crashes and corruption in [Stability](Stability#open).

Player guides (installation, game files, settings, mods, troubleshooting) are in the app,
[bloodborne-mac](https://github.com/bloodborne-native/bloodborne-mac/tree/main/docs).

- [Architecture](Architecture): how the game runs: loading, the CPU, the PS4 runtime, online
  play, hooks in the game's code, the renderer, settings and the menu.
- [Building, running and testing](Building): build, environment, test runs, measuring,
  diagnostics.
- [The PS4 layers](PS4-layers): what stands in for a PS4 in this repository, and what is left.
- [Performance](Performance): what a frame costs on a Mac, what helped and what did not.
- [Stability](Stability): crashes and corruption fixed and still open, and how to investigate.
- [Native renderer](Native-renderer): milestone the native renderer, drawing with each platform's own GPU API:
  progress, the Metal backend today, what comes next.
- [Render adapter](Render-adapter): the specification of the adapter, the project's own GPU
  interface with Vulkan and Metal backends.
- [Local trophies](Trophies): recording, edited saves, notifications.
- [Upstream](Upstream): what came from each bbport release and from other forks.
- [Credits and licenses](Credits-and-licenses)

The CPU layer and the recompiler: [bloodborne-recomp](https://github.com/bloodborne-native/bloodborne-recomp).
