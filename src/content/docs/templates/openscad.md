---
title: OpenSCAD Template
description: System-agnostic OpenSCAD (Manifold) parametric 3D CAD template with openscad-unstable, orca-slicer, print-profile.json, just, and headless preview rendering.
---

The `openscad` template scaffolds a self-contained parametric 3D CAD project using `openscad-unstable` (Manifold backend), `orca-slicer` (headless G-code estimation & `.3mf` export on Linux), a baseline `print-profile.json`, `just` build/preview recipes, and automatic headless rendering support on Linux.

## Toolchain & Dependencies

Provided declaratively via `openscad/flake.nix` across `x86_64-linux`, `aarch64-linux`, and `aarch64-darwin`:

- **`openscad-unstable`**: Modern OpenSCAD release featuring the fast **Manifold** CSG backend, binary STL export, 3MF export, and the interactive GUI.
- **`orca-slicer` (Linux only)**: Headless G-code slicing, exact print-time/filament estimation (`--export-statistics`), pre-configured `.3mf` export, and interactive GUI previewing, with bundled Bambu Lab profiles exposed via `ORCA_BBL_PROFILES`.
- **`jq` & `just`**: Task runner wrapping STL/3MF export, slicer profile merging, G-code estimation, isometric PNG preview rendering, GUI launch, and cleanup.
- **`mesa` (Linux only)**: Included automatically on Linux (`pkgs.lib.optionals pkgs.stdenv.hostPlatform.isLinux`) and exposed via `OPENSCAD_MESA_PREFIX` so `just preview` uses self-contained `llvmpipe` surfaceless EGL in headless shells and CI (including non-NixOS runners like `ubuntu-latest`) without a display server.

## Project Layout

```text
.
├── .envrc             # Runs `use flake` for direnv
├── .gitignore         # Ignores .direnv/, build/, and editor backups
├── flake.nix          # System-agnostic devShell (openscad-unstable, jq, just; mesa & orca-slicer on Linux)
├── flake.lock         # Pinned nixpkgs input
├── justfile           # Task runner recipes (build, preview, estimate, export-3mf, orca)
├── main.scad          # Starter parametric rounded mounting plate
└── print-profile.json # Baseline PETG Bambu P2S process overrides (customize per project)
```

## Baseline Slicer Profile (`print-profile.json`)

Each project starts with a diffable `print-profile.json` merged onto `Bambu Lab P2S 0.4 nozzle` + `0.20mm Standard @BBL P2S` + `Generic PETG @BBL P2S`:

- `4` wall loops, `5` top/bottom shell layers, `Arachne` wall generator
- `25%` gyroid infill, `0` supports, `0` skirt loops, `no_brim`, `aligned` seam

Modify `print-profile.json` per project whenever a part needs different infill (e.g. `15%` for thick compression blocks), supports, or brims.

## Task Runner (`justfile`)

| Command                               | Action                                                                                             |
| :------------------------------------ | :------------------------------------------------------------------------------------------------- |
| `just`                                | Lists available recipes                                                                            |
| `just build [file]`                   | Exports binary STL into `build/<stem>.stl` using `--backend=Manifold`                              |
| `just build-3mf [file]`               | Exports 3MF into `build/<stem>.3mf` using `--backend=Manifold`                                     |
| `just preview [file]`                 | Renders a `1200×900` isometric PNG preview into `build/<stem>.png` (uses software EGL if headless) |
| `just estimate [file] [profile]`      | Runs headless `orca-slicer` and prints exact G-code time, filament grams, layers, and top features |
| `just export-3mf [file] [out] [prof]` | Exports a pre-configured `.3mf` project with `print-profile.json` baked in                         |
| `just orca [file] [profile]`          | Opens `[file]` in OrcaSlicer GUI with `print-profile.json` pre-applied                             |
| `just gui [file]`                     | Launches the interactive OpenSCAD GUI on `[file]` (defaults to `main.scad`)                        |
| `just clean`                          | Removes `build/`                                                                                   |

## Quick Start

```bash
nix flake new -t github:SYKwong/flake-templates#openscad my-3d-part
cd my-3d-part
direnv allow  # or: nix develop
just build
just preview
just estimate
```

## Quirks

- **Why `openscad-unstable`?** Stable `openscad` (`2021.01`) in `nixpkgs` predates the Manifold backend and renders complex boolean models orders of magnitude slower.
- **Headless rendering:** On Linux without `DISPLAY` set (e.g., SSH, Docker, or GitHub Actions), `just preview` automatically uses Nix's bundled Mesa `llvmpipe` driver with `EGL_PLATFORM=surfaceless` and `QT_QPA_PLATFORM=offscreen`—no X server or host GPU driver required.
- **Linux-only `orca-slicer`:** `pkgs.orca-slicer` in `nixpkgs` targets Linux platforms (`x86_64-linux`, `aarch64-linux`) and is conditionally included so `aarch64-darwin` evaluation stays clean.
- **Supported systems:** Targets `x86_64-linux`, `aarch64-linux`, and `aarch64-darwin`.
