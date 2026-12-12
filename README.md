# HK560 Animated Skins â€” compatibility pack

Six animated HK560 weapon skins: R-201, Alternator, Kraber, CAR, Charge Rifle and Volt. Includes the R201 default-skin correction, Spinny Alternator animations, Primrose Kraber effects and the supplied scope compatibility assets.

Built and checked with **Ion 1.31.15 Patch 1**. The Thunderstore Ion dependency is an older packaged build; install the tested [Ion GitHub release](https://github.com/r2ion/Ion/releases/tag/v1.31.15_1) if needed.

Install through a mod manager. For manual installation, extract this ZIP into its own folder under `Titanfall2/R2Northstar/packages/`, then fully restart Ion. Do not use live mod reloads for these native packages.

## Installation and compatibility

Remove older HK560 skin/compatibility folders and separate Spinny, Primrose, Wojak and HK560.SkinFix replacements before installing this complete pack. Keep the bundled `mods/` tree intact. The six weapon skins and compatibility layer are separate internal modules. The download is large because it includes the original animated texture frames and CAR VPK; they have not been downsampled or stripped.

## Changes

Nine runtime colour outputs no longer bloat the player profile; identical writes are skipped. Idle polling is reduced, invalid timing inputs use fallbacks, viewmodel/victim checks were added, beam effects are cleaned up, and kill-reactive colours receive kill timestamps.

These compatibility changes still need broader live weapon/effect testing. A local match test was blocked by an unrelated Animated Clan Tag server-script error.

## Credits

Original animated skins and artwork: **HK560**. Included integrations retain their original Spinny Alternator, S2.Primrose and Wojak attribution. Packaging and compatibility fixes: GabanKillasta. No ownership of third-party artwork is claimed.
This project is AI-assisted. Third-party artwork and code retain their original ownership and notices.

## Repository and downloads

Text scripts and metadata are in `package/`. Complete install/upload ZIPs are attached to this repository's GitHub releases, including binary textures/models that are too large for ordinary Git commits. `ASSET_INDEX.json` records every payload file and SHA-256. Do not install the source tree as a complete mod without the matching release assets.
