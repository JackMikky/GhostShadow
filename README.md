# GhostShadow

A Unity URP & Shader Graph project demonstrating a character Ghost Shadow (afterimage) VFX along with a third-person test scene.

## Requirements & Environment

- **Unity Version**: `2022.3.62f3` (upgraded from `2022.3.28f1`)
- **Render Pipeline**: Universal Render Pipeline (URP) `14.0.12`
- **Color Space**: Linear

### Package Dependencies (`Packages/manifest.json`)

| Package / Asset | Version | Purpose |
| --- | --- | --- |
| `com.unity.render-pipelines.universal` | `14.0.12` | URP rendering and Shader Graph support |
| `com.unity.cinemachine` | `2.10.3` | Third-person follow camera control |
| `com.unity.inputsystem` | `1.14.0` | Input System actions and keyboard/mouse/gamepad bindings |
| `com.unity.textmeshpro` | `3.0.9` | UI text rendering |
| `com.unity.timeline` | `1.7.7` | Timeline sequencing support |
| `com.unity.visualscripting` | `1.9.4` | Visual Scripting support |
| `Starter Assets - ThirdPerson` | `1.1.5` | Third-person character controller and base animations (`Assets/StarterAssets/`) |

---

## Technical Overview

### 1. Ghost Shadow System (`GhostShadowEffect` + `GhostShadow.shadergraph`)
- **Mesh Baking & Spawning**: [`Assets/Scripts/GhostShadowEffect.cs`](Assets/Scripts/GhostShadowEffect.cs) iterates over the character's `SkinnedMeshRenderer` components at `refreshRate` intervals (default `0.05s`) while active, bakes each current pose into a static `Mesh` via `SkinnedMeshRenderer.BakeMesh`, and spawns temporary ghost objects at `shadowPosition`.
- **Material Instancing & Fade-Out**: Each spawned ghost creates a `Material` instance from `ghostMaterial` with `mat.enableInstancing = true`, fades its alpha via the `GhostFadeOut` coroutine (`fadeRefreshRate`), and destroys the temporary object after `meshDestorytime` (default `3s`).
- **Shader Properties**: [`Assets/Shaders/GhostShadow.shadergraph`](Assets/Shaders/GhostShadow.shadergraph) combines `Fresnel Effect` and `Sample Gradient` for rim glow and time-based color/alpha falloff, exposing:
  - `_EimissionIntensity`: Emission intensity (default `2`)
  - `_ColorTime`: Normalized lifetime progress computed via `Remap(liveTime, 0, this.liveTime, 0, 1)`
  - `_Alpha`: Opacity driven by the fade-out coroutine
  - `_FresnelPower`: Fresnel falloff exponent

### 2. Wave Ground Shader (`WaveGround.shadergraph`)
- [`Assets/Shaders/WaveGround.shadergraph`](Assets/Shaders/WaveGround.shadergraph) uses `Polar Coordinates`, `Twirl`, `Rotate`, `Simple Noise`, and `Scene Color` nodes to create animated ground ripple/refraction visuals, exposing `_Speed` and `_Remap` properties (used by `Assets/Materials/WaveGround.mat`).

### 3. Third-Person Camera Controller (`PlayerCameraController`)
- [`Assets/Scripts/PlayerCameraController.cs`](Assets/Scripts/PlayerCameraController.cs) drives the `Cinemachine3rdPersonFollow` body component of a `CinemachineVirtualCamera` using the Input System ([`StarterAssets.inputactions`](Assets/StarterAssets/InputSystem/StarterAssets.inputactions)):
  - **Camera Zoom (`OnCamera`)**: Adjusts `CameraDistance` via mouse scroll, clamped between `minDis` (`5`) and `maxiDis` (`12`) with default `standerdDis = 10` and speed `0.25`.
  - **Shoulder View Switch (`OnViewChanger`)**: Cycles `CameraSide` between left (`0.25`), center (`0.5`), and right (`0.75`).

### 4. Editor Utility (`FolderInitialTool`)
- [`Assets/Scripts/FolderInitialTool.cs`](Assets/Scripts/FolderInitialTool.cs) adds the **`Folder Creater/Creat Init Folders`** menu item to create standard folders (`Materials`, `Scripts`, `Prefabs`, `Shaders`, `Textures`, `Models`) under `Assets/`.

---

## Controls (`TestScene`)

| Input | Action |
| --- | --- |
| `W / A / S / D` / Arrow Keys / Left Stick | Move |
| Mouse Delta / Right Stick | Look |
| `Space` / Gamepad South | Jump |
| `Left Shift` | Sprint & trigger Ghost Shadow VFX |
| Mouse Scroll | Zoom camera distance |
| `B` | Switch camera shoulder side (Left / Center / Right) |

---

## Project Structure

```text
Assets/
├── Materials/          # Ghost shadow and ground materials (GhostShadow.mat, GhostShaow_Sphere.mat, WaveGround.mat)
├── Prefabs/            # Scene prefabs (PlayerArmature.prefab, Plane.prefab)
├── Scenes/             # Test scenes (TestScene.unity, SampleScene.unity)
├── Scripts/            # Core scripts (GhostShadowEffect.cs, PlayerCameraController.cs, FolderInitialTool.cs)
├── Settings/           # URP quality and renderer assets (Balanced / HighFidelity / Performant)
├── Shaders/            # Shader Graph assets (GhostShadow.shadergraph, WaveGround.shadergraph)
└── StarterAssets/      # Starter Assets ThirdPerson controller and input actions
```

## License

This project is licensed under the [MIT License](LICENSE).
