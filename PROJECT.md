# Project definition — (Don't) Open Your Eyes Vita

## Product and boundary
A PlayStation Vita Ren'Py port package for the short horror visual novel **(Don't) Open Your Eyes**. This repository provides the Vita application metadata, LiveArea assets and installation guidance. It is not the upstream PC game and does not replace the original game's content.

## Upstream and runtime
- Original game: [via01 on itch.io](https://via01.itch.io/dont-open-your-eyes).
- Porting/runtime lineage: [Ren'Py PSVita Distribution Tool](https://github.com/SonicMastr/renpy-vita).
- Original game files remain user-supplied; do not add them to this repository without explicit redistribution rights.

## Users and target
- Users installing the port on a PS Vita with VitaShell.
- Target: PS Vita; exact firmware/runtime compatibility must be established by device testing, not by metadata CI.

## Install contract
The README specifies the original game's `game/` folder at `ux0:app/RNPYDNOPE`. The package identity must remain consistent with `sce_sys/param.sfo`.

## Architecture and dependencies
This is a static Vita package shell: `sce_sys/param.sfo`, `icon0.png`, `pic0.png`, LiveArea `template.xml`, background and startup images, plus tracked installation documentation. The Ren'Py Vita runtime and original game data are external dependencies.

## Security, accessibility and localization
Keep the source-game boundary explicit, verify all package paths and LiveArea references, preserve readable LiveArea artwork, and do not claim firmware support without a real Vita test. User-facing install documentation is English.

## Verified baseline
The repository contains Vita package metadata and tracked wiki source, not a complete copy of the original PC game. Automated validation now checks SFO, PNG and LiveArea structure. Runtime boot and save/load remain unverified on hardware.

## Release acceptance
- One valid SFO identity and four readable PNG assets.
- Well-formed LiveArea XML whose image references stay inside its contents directory.
- Installation path and upstream attribution remain accurate.
- A real Vita test records boot, save/load, suspend/resume and performance before a stable release.