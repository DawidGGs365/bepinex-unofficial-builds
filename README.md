# BepInEx — Unofficial Automated Builds

> **This is not the official BepInEx project.**
> This repository contains **no BepInEx source code of its own**. It exists
> solely to run a GitHub Actions workflow that builds the real, upstream
> BepInEx project and republishes the output as GitHub Releases.
>
> Official project: **https://github.com/BepInEx/BepInEx**
> Official Discord / docs / support: see the upstream repo.
> Official bleeding edge builds: https://builds.bepinex.dev/projects/bepinex_be

## What this is

A small automation pipeline that, once a day:

1. Checks `BepInEx/BepInEx`'s `master` branch for a new commit.
2. If (and only if) that exact commit hasn't already been built, clones it
   fresh and compiles it using **BepInEx's own, unmodified build script**
   (`./build.sh --target Publish` — the same command the upstream project
   uses in its own CI).
3. Publishes the resulting `.zip` artifacts here as a GitHub Release,
   **tagged with the exact upstream commit SHA it was built from**.

If upstream hasn't changed since the last run, the build is skipped
entirely — no duplicate releases, no wasted builds.

## What is and isn't modified

**Nothing is modified.** This pipeline checks out BepInEx at an exact
commit and runs their own, completely untouched `build.sh --target
Publish` — no source files, project files, or build configuration are
changed before or during the build.

The build does also produce `.nupkg` packages as a side effect of
BepInEx's own build system; those are simply never collected or
published by this pipeline (we don't push to any NuGet feed), but no
step is altered to prevent them from being generated. Only the
`bin/dist/*.zip` outputs — the same artifacts BepInEx's own official CI
produces — are republished here.

## Where each release came from

Every release is tagged with the **full upstream commit SHA** it was
built from, and its release notes link directly to:

- The exact upstream commit: `https://github.com/BepInEx/BepInEx/commit/<sha>`
- The exact upstream source tree at that commit:
  `https://github.com/BepInEx/BepInEx/tree/<sha>`

This means you can always verify precisely what was built, by reading the
same source yourself at the linked commit.

## License

BepInEx is licensed under **LGPL-2.1**. Each release includes an unaltered
copy of the upstream `LICENSE` file (`LICENSE-BepInEx.txt`). This
repository claims no ownership over BepInEx or any code within it — it
is purely a rebuild-and-republish automation layer around the public,
unmodified upstream project.

## Reporting issues

- **Bug in BepInEx itself?** → report it upstream:
  https://github.com/BepInEx/BepInEx/issues
- **Bug in this automation** (e.g. a build that silently failed, a
  release that didn't publish, duplicate tags)? → open an issue in *this*
  repo.

## Why this exists

To have a convenient, versioned, always-up-to-date source of BepInEx
builds pinned to a specific commit, for use as a build dependency
elsewhere, without manually tracking upstream commits by hand.
