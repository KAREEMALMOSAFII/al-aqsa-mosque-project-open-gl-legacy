# Al-Aqsa Mosque: OpenGL walkthrough (legacy)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A 3D walkthrough of the Al-Aqsa Mosque compound, written in C++ with legacy (fixed-function) OpenGL. This was a university graphics project. You walk around the site in first or third person, with day, midday, sunset and night skies, collision against the buildings, and sound effects.

> Legacy code: it targets Windows and Visual Studio 2012, and uses GLAUX, GLUT and DirectSound, all of which are old. It is kept here as a record of the project.

## Features

- **First-person and third-person camera** with a walking figure, switched at runtime.
- **Collision detection** when walking, so you cannot pass through walls.
- **Four skyboxes:** day, midday, sunset and night.
- **3DS model loading** (`Model_3DS`) for trees, rocks and props, plus procedurally drawn geometry for the Dome of the Chain, arches, floor and the mosque itself (`mosque.cpp`, `arch.cpp`, `DomeOfThechain.cpp`, `FLOOR.cpp`).
- **Textured surfaces** loaded from BMP files (`texture.cpp`, `3DTexture.cpp`).
- **Sound** through DirectSound (`Sound.cpp`, `Wave.cpp`), including a door-creak effect when the door swings.

## Controls

| Key | Action |
| --- | --- |
| `W` / `S` | Walk forward / back (with collision) |
| `A` / `D` | Strafe left / right |
| `Q` / `E` | Turn left / right |
| `Up` / `Down` | Move the camera up / down |
| `F` | Toggle first-person and third-person view |
| `Numpad 1` to `4` | Switch the time of day |
| `Tab` / `Ctrl` | Swing the door |

## Build and run

Windows only.

1. Open `FourthProject.sln` in Visual Studio 2012 (toolset v110), or a newer Visual Studio that can retarget the project.
2. The project links `GLAUX.lib`, `GLU32.lib`, `OPENGL32.lib` and `glut32.lib`. You need GLUT and GLAUX installed for your toolchain; GLAUX is not shipped with recent Windows SDKs, so you may have to supply it yourself.
3. Build and run the `Debug` configuration. Keep the working directory at `FourthProject/`, because textures, models and sounds are loaded from there by relative path.

I have not rebuilt it with a current Visual Studio, so expect to fix the project settings when retargeting.

## Layout

```
FourthProject.sln
FourthProject/
├── Source.cpp            WinMain, window and OpenGL setup, input, main loop
├── camera.cpp, mosque.cpp, arch.cpp, DomeOfThechain.cpp, FLOOR.cpp, SKYBOX.cpp
├── Model_3DS.cpp         3DS model loader
├── texture.cpp, 3DTexture.cpp
├── Sound.cpp, Wave.cpp   DirectSound playback
├── *.3ds, *.bmp, *.jpg   models and textures
└── *.wav                 sound effects
```

## Credits and licences

The skybox textures come from a third-party creator; their terms are in `FourthProject/Permissions.txt` (credit the author, and do not redistribute the textures on their own). Check the licences of the other bundled 3D models, textures and sounds before reusing them outside this project.

## Repository note

Build output and IDE files used to be committed and are now ignored via `.gitignore`. They are still in the Git history, which is why the repository is large.
