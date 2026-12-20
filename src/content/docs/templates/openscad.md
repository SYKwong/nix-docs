---
title: OpenSCAD Template
description: System-agnostic OpenSCAD (Manifold) parametric 3D CAD template with openscad-unstable, just, and headless preview rendering.
---

The `openscad` template scaffolds a self-contained parametric 3D CAD project using `openscad-unstable` (Manifold backend), `just` build/preview recipes, and automatic headless rendering support on Linux.

## Toolchain & Dependencies

Provided declaratively via `openscad/flake.nix` across `x86_64-linux`, `aarch64-linux`, and `aarch64-darwin`:

- **`openscad-unstable`**: Modern OpenSCAD release featuring the fast **Manifold** CSG backend, binary STL export, 3MF export, and the interactive GUI.
- **`just`**: Task runner wrapping STL/3MF export, isometric PNG preview rendering, GUI launch, and cleanup.
- **`mesa` (Linux only)**: Included automatically on Linux (`pkgs.lib.optionals pkgs.stdenv.hostPlatform.isLinux`) and exposed via `OPENSCAD_MESA_PREFIX` so `just preview` uses self-contained `llvmpipe` surfaceless EGL in headless shells and CI (including non-NixOS runners like `ubuntu-latest`) without a display server.

## Project Layout

```text
.
├── .envrc       # Runs `use flake` for direnv
├── .gitignore   # Ignores .direnv/, build/, and editor backups
├── flake.nix    # System-agnostic devShell (openscad-unstable, just, mesa on Linux)
├── flake.lock   # Pinned nixpkgs input
├── justfile     # Task runner recipes
└── main.scad    # Starter parametric rounded mounting plate
```

## Task Runner (`justfile`)

| Command                 | Action                                                                                             |
| :---------------------- | :------------------------------------------------------------------------------------------------- |
| `just`                  | Lists available recipes                                                                            |
| `just build [file]`     | Exports binary STL into `build/<stem>.stl` using `--backend=Manifold`                              |
| `just build-3mf [file]` | Exports 3MF into `build/<stem>.3mf` using `--backend=Manifold`                                     |
| `just preview [file]`   | Renders a `1200×900` isometric PNG preview into `build/<stem>.png` (uses software EGL if headless) |
| `just gui [file]`       | Launches the interactive OpenSCAD GUI on `[file]` (defaults to `main.scad`)                        |
| `just clean`            | Removes `build/`                                                                                   |

## Quick Start

```bash
nix flake new -t github:SYKwong/flake-templates#openscad my-3d-part
cd my-3d-part
direnv allow  # or: nix develop
just build
just preview
```

## Quirks

- **Why `openscad-unstable`?** Stable `openscad` (`2021.01`) in `nixpkgs` predates the Manifold backend and renders complex boolean models orders of magnitude slower.
- **Headless rendering:** On Linux without `DISPLAY` set (e.g., SSH, Docker, or GitHub Actions), `just preview` automatically uses Nix's bundled Mesa `llvmpipe` driver with `EGL_PLATFORM=surfaceless` and `QT_QPA_PLATFORM=offscreen`—no X server or host GPU driver required.
- **Supported systems:** Targets `x86_64-linux`, `aarch64-linux`, and `aarch64-darwin`.
