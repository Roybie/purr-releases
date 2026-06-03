# purr releases

This repo exists only to host the downloadable release bundles for **purr**, the 2D game framework. It carries no source. Each tagged release here attaches one install bundle per host OS:

- `purr-windows-<version>.zip`
- `purr-macos-<version>.zip` (contains `Purr.app`)
- `purr-linux-<version>.zip`

Every bundle is a self-contained offline export toolkit: the host runtime and CLI, the cross-target stubs that `purr build --target all` fuses onto your game, and the prebuilt web runtime. No toolchain needed.

Grab the latest from the [Releases](https://github.com/Roybie/purr-releases/releases) page.

The bundles are built and published automatically by the release pipeline in the main purr repository.
