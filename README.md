# Animated Weapon Skins

Original weapon skins by **HK560**.

This package contains six independently toggleable mods: Alternator, CAR, Charge Rifle, Kraber, R-201, and Volt. All models, materials, and textures are loose files; there are no VPKs. Previous skin fixes are retained.

## Install

1. Close the game.
2. Remove the previous `HK560.AnimatedSkins` package folder completely. Do not merge over the old version: its combined mod would remain active.
3. Move this `HK560.AnimatedSkins` folder into `Titanfall2/R2Northstar/packages`.
4. Move any earlier individual HK skin/fix mods out of active mods/packages folders.
5. Enable or disable the six `HK560 - ... Animated Skin` mods individually in the mod menu, then restart the game.

Only the six HK skins are included. Primrose, Wojak, and Spinny Alternator are not included.

## Scope coverage

The supplied CAR assets contain four custom sight materials and textures. The other supplied skins do not include corresponding custom sight materials. This package preserves the supplied scope coverage; it does not invent replacement scope textures.

## Credits and verification

Original skins and weapon assets: HK560. Cover illustration uses the supplied in-game screenshots as references.

Asset checksums and archive integrity verified. In-game testing is still required.

## Client and package

Built for Titanfall 2 / Ion. The tested client elsewhere in this set is [Ion 1.31.15 Patch 1](https://github.com/r2ion/Ion/releases/tag/v1.31.15_1); the Thunderstore Ion dependency may install an older packaged build. This is the **normal HK pack**, not the custom Primrose Kraber combination. It contains six HK modules and no compatibility/effect layer. Existing stock-skin model fixes are retained. Packaging is AI-assisted.

## Repository downloads

Text manifests and materials are in `package/`. Complete original model/texture assets are attached to the release, with checksums in `ASSET_INDEX.json`.

The full normal-pack ZIP is 2,899,907,599 bytes. GitHub's release-asset limit requires two download parts. Download both parts plus `HK560-DOWNLOADS.json` and `Join-HK560-Zip.ps1` from release 1.1.0 into one directory, then run the join script. It reconstructs and verifies the complete ZIP with SHA-256 `a7b2c5ba04d53c98716817dd60710895151f6b2937a5cd3b082ef30fc56cc8ed`.

The desktop delivery already contains the complete single ZIP and does not need joining. The two GitHub parts are not independently installable mods.

## Included settings fix

This ZIP includes Large Profile Config Fix 1.0.2. A separate profile-fix package is not required, including for manual installation. It handles local settings/profile files from 16,383 bytes through 1 MiB, using the original game parser and an exact supported-engine check.

The same guarded DLL ships in the other mods in this set. When multiple copies are installed, one process-wide claim permits a single active config hook. Other copies stay idle. Existing standalone copies are also safe: the engine entry signature prevents a second hook. The older standalone package can be removed after installing these bundled versions and restarting.

Fully restart Ion after installing or removing a package with native plugins. Ion discovers package plugins independently of cosmetic-module toggles, so disabling a skin alone does not unload this fix. The fix does not choose authentication/P2P consent for you; it preserves saved choices. Source, build instructions and tests: [Large Profile Config Fix 1.0.2](https://github.com/GabanKillasta/Large-Profile-Config-Fix/tree/v1.0.2).
