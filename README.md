# Miyav Render Engine 0.2.0
Windows x64 C++20 Vulkan sandbox for stylized lighting experiments.

![Phase 02 sandbox](docs/benchmarks/PHASE_02.png)

## Run
Install Visual Studio with Desktop development with C++, CMake and Ninja. Use a Vulkan 1.3 driver supporting D32 depth and sampling. In PowerShell at the repository root:

~~~powershell
.\run.ps1 -Config Release
.\run.ps1 -Config Debug -SandboxArgs @('--model','assets/models/pyramid.glb')
~~~

Pass --texture followed by a local PNG or JPEG path to override the paper grain with one repeating sRGB albedo. Use trusted files. Images are resampled to 256 square and require UVs for variation. See the [import contract](docs/decisions/0002-static-mesh.md). --seconds N sets a timed exit. --no-vsync requests low latency.

| Keys | Action |
| --- | --- |
| W / S | Dolly toward or away from target |
| A / D | Pan sideways |
| E / Q | Raise / lower target |
| Arrow keys | Orbit |
| R | Reset camera |
| F1 / F2 / F3 | Panel / wireframe if available / timing |
| F11 / Esc | Fullscreen / exit |

Use the lighting selector to compare Cel ramp, Half-Lambert and Lambert. Sun angle, elevation, intensity, material tint, grain, ramp blend and shadow visibility are interactive. GPU intervals come from timestamps. FPS is calculated from CPU loop intervals and includes waiting.

## Checks
Run .\test.ps1 -Config Debug then .\test.ps1 -Config Release sequentially. Run .\tests\integration\models.ps1 after building to exercise three model formats and PNG loading. Use .\validate.ps1 on an interactive desktop for a 310 second check with a separate resize and fullscreen exercise.

[Build guide](docs/development/BUILD_GUIDE.md) · [Project state](PROJECT_STATE.md) · [Architecture](docs/architecture/ENGINE_OVERVIEW.md) · [Phase report](docs/development/PHASE_02_TEST_REPORT.md)
# ArcRenderEngine
