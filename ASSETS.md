# Asset Credits and Licensing Status

This file records what is known about the non-code assets in `Assets/FlappyUFO/`.

**Status: OWNER REVIEW REQUIRED.** The repository history and file metadata do not document where most assets came from. No attribution or license has been assumed. Items marked *unconfirmed* must be verified by the repository owner before the project is relied on as fully MIT-licensed.

## Covered by the repository license

- C# scripts in `Assets/FlappyUFO/Scripts/` (authored for this project; MIT, copyright 2018 ShadowNoir).
- Scenes, prefabs, materials and project settings (Unity project data created for this project).

## Assets requiring owner confirmation

| Asset | Path | What is known | Status |
|---|---|---|---|
| Font "RetroNumber" | `GFX/Fonts and Skins/RetroNumber.TTF` | No copyright or license string is embedded in the font file. Origin unknown. Fonts are frequently distributed under licenses that restrict redistribution. | **Unconfirmed - possible blocker** |
| Sound effect | `SFX/Beep.ogg` | Ogg Vorbis file whose encoder metadata shows a 2014 date. No author or license information. | **Unconfirmed** |
| Player sprite | `GFX/Player/UFO.png`, `GFX/DieAnimation/Die0001-0009.png` | No embedded metadata. | **Unconfirmed** |
| Pillar textures | `GFX/Pillars/PillarColumn.png`, `pillarTop.png` | No embedded metadata. | **Unconfirmed** |
| Sky backgrounds | `GFX/Sky/Sky01-03.png` | No embedded metadata. Backgrounds are a common place for third-party art. | **Unconfirmed** |
| Floor texture | `GFX/Floor/DownSideAnimate0001.png` | No embedded metadata. | **Unconfirmed** |
| UI graphics | `GFX/UI/` (`GameOver`, `Logo`, `Icon`, `Medal*`, `newScore`, `Restart`, `restartTap`, `taptoStart`) | No embedded metadata for most; `restartTap.png` carries only editor software tags. | **Unconfirmed** |
| 3D models | `Models/Floor.FBX`, `Models/SkySprite.FBX` | Simple meshes, probably authored for the project. No metadata checked. | **Unconfirmed** |
| Personal logo | `GFX/UI/Kiavash2kLogo.png` | Personal branding of the original author (the "Kiavash2k" handle). The handle also appears as the company name and bundle identifier in `ProjectSettings/ProjectSettings.asset` and in `AddComponentMenu` paths in the scripts. | Owner decision: keep or remove branding |

Because the 2018 repository contains no notes about asset origin, the owner should:

1. State for each item above whether it is original work, or give its source and license.
2. Replace or remove any asset that cannot be documented, or that was taken from a source whose terms do not allow redistribution.
3. Update this file with the confirmed information.

## Third-party code

No third-party code or Unity packages are included (`Packages/manifest.json` has no dependencies).
