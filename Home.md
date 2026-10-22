# bloodborne-runtime

Player guides (installation, game files, settings, mods, troubleshooting) are in the app,
[bloodborne-mac](https://github.com/bloodborne-native/bloodborne-mac/tree/main/docs).

- [Architecture](Architecture): how the game runs: loading, the CPU, the PS4 runtime, hooks
  in the game's code, the renderer, settings and the menu.
- [Building, running and testing](Building): build, environment, test runs, measuring.
- [Performance](Performance): what a frame costs on a Mac, what helped and what did not.
- [Stability](Stability): crashes and corruption fixed and still open, and how to investigate.
- [Native renderer](Native-renderer): the plan for drawing with each platform's own GPU API
  (milestone R5) and the Metal backend today.
- [Render adapter](Render-adapter): the project's own GPU interface, with Vulkan and Metal
  backends, and the order of the work.
- [Local trophies](Trophies): recording, edited saves, notifications.
- [Upstream](Upstream): what came from each bbport release and from other forks.
- [Credits and licenses](Credits-and-licenses)

The CPU layer and the recompiler: [bloodborne-recomp](https://github.com/bloodborne-native/bloodborne-recomp).
