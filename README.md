# FlappyUFO

A small Unity game in the style of Flappy Bird: guide a damaged UFO past a series of pillars to get back to its safe house.

> **Legacy project.** FlappyUFO is a personal hobby project written in 2018 and preserved here for historical and educational purposes. It is **not actively maintained**, has not been updated since, and is provided as-is.

- **Original development year:** 2018
- **Original Unity version:** 2018.1.0f2 (`ProjectSettings/ProjectVersion.txt`)

## Gameplay

- Click the left mouse button (or tap on a touch device) to make the UFO jump.
- Fly through the gaps between pillars to score points. Hitting a pillar or the ground ends the run.
- The high score is stored locally with `PlayerPrefs`.
- Medals (gold, silver, bronze) are awarded on the game-over screen depending on the score relative to the high score.
- Other features: random pillar types, random sky background, scrolling floor, death animation, start / game-over / restart scenes.
- `Esc` quits the application on scenes that use the `StartButton` script.

Pillar speed and spacing are public fields on the `PillarGenerator` component and can be changed in the Unity Inspector.

## Opening the project

1. Install Unity. The project was created with **2018.1.0f2**. Other versions have not been tested; newer versions will likely prompt to upgrade the project, and some APIs used by the scripts (for example `Application.LoadLevel`) are obsolete in recent Unity releases.
2. Clone this repository and open the folder as a project from Unity Hub.
3. Open `Assets/FlappyUFO/Scenes/Startup.unity` and press **Play**.

The scenes in the build settings are `Startup`, `MainLevel` and `Restart`.

The current state of this repository has not been built or run as part of the 2026 repository cleanup.

## Repository layout

```
Assets/FlappyUFO/
  GFX/        textures, sprites, materials, fonts
  Models/     floor and sky meshes
  Prefabs/    pillars, player, UI elements
  Scenes/     Startup, MainLevel, Restart
  Scripts/    C# gameplay scripts
  SFX/        sound effect
ProjectSettings/, Packages/   Unity project configuration
```

Unity-generated files (`Library/`, IDE project files, etc.) are not tracked; see `.gitignore`.

## License and credits

The source code and the original project content are released under the [MIT License](LICENSE), copyright (c) 2018 ShadowNoir.

The provenance and licensing of some bundled assets (font, sound, sprites) has not been confirmed. See [ASSETS.md](ASSETS.md) before reusing or redistributing any asset.
