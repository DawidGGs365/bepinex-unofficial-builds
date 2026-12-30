# BepInEx — Unofficial Automated Builds

> **This is not the official BepInEx project.**
> This repository contains **no BepInEx source code**. It runs a GitHub
> Actions workflow that builds upstream BepInEx and republishes the output.
>
> Official project: https://github.com/BepInEx/BepInEx
> Official bleeding edge builds: https://builds.bepinex.dev/projects/bepinex_be

## What this is

The workflow runs daily, on every push to this repo, and on manual trigger:

1. Gets the latest commit on upstream's `master` branch.
2. Skips the build if the `edge` release already has that commit.
3. Otherwise clones upstream and runs its own build script
   (`./build.sh --target Publish`).
4. Replaces the `edge` release with the new build.

## Releases

There is **only one release, tagged `edge`**, holding the newest successful
build. Its title is the 7-character upstream commit hash (e.g. `db8da7b`).

Older builds are **not kept**. If you depend on a particular build, save your
own copy.

`edge` builds are experimental: a successful build does not mean it was
tested in any game.

## What is and isn't modified

No BepInEx source, project files or build configuration are changed. Only the
`bin/dist/*.zip` outputs are published. Any `.nupkg` packages the build
produces are not collected or distributed.

GitHub's automatic "Source code" archives on the release contain **this
repository**, not BepInEx. Use the source link in the release description.

## License

BepInEx is licensed under **LGPL-2.1**. Each release includes an unaltered copy
of the upstream license (`LICENSE-BepInEx.txt`) and links to the exact source
it was built from. This repository claims no ownership over BepInEx.

## Reporting issues

- **Bug in BepInEx itself:** first reproduce it with an official build, then
  report it [upstream](https://github.com/BepInEx/BepInEx/issues).
- **Bug in this automation** (failed build, missing release): open an issue
  here.
