<div align="center">

<img src="assets/texpack_icon.png" alt="TexPack Studio Icon" width="96" height="96" />

# TexPack Studio

**Instant Drag-and-Drop PBR Texture Channel Packer & Batch Optimizer for Unreal Engine, Godot & Unity**

*Drop loose `AO`, `Roughness`, `Metallic`, `BaseColor` & `Normal` maps → pick your engine → click **Start** → get clean ORM / Mask Maps in under 1 second.*

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D4?style=flat-square&logo=windows)](#requirements)
[![Standalone](https://img.shields.io/badge/Dependencies-Zero%20Installs-8B5CF6?style=flat-square)](#requirements)
[![Download](https://img.shields.io/badge/Download-v1.0.0%20(.exe)-10B981?style=flat-square)](https://github.com/Harshcodde/texpack-studio/releases/latest)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-EF4444?style=flat-square)](#license)

</div>

> **Also check out [MeshPrep Studio](https://github.com/Harshcodde/meshprep-studio)** ([Free on itch.io](https://harshcodde.itch.io/meshprep-studio)) — our free companion 3D batch optimizer & headless Blender PBR baker for Unity, Godot, Unreal & Roblox.

---

## App Preview

<div align="center">
  <img src="docs/preview_ui.png" alt="TexPack Studio Desktop UI" width="100%" />
</div>

---

## Real Channel Packing Results (3 Maps → 1 Packed ORM / Mask Map)

<div align="center">
  <img src="docs/preview_results.png" alt="TexPack Studio PBR Channel Packing Results" width="100%" />
</div>

---

## Why TexPack Studio?

Game engines hate loose grayscale PBR textures — loading separate `AO`, `Roughness`, and `Metallic` PNGs wastes **3× VRAM and texture samplers**, and Unity vs. Unreal disagree on Smoothness inversion and DirectX vs. OpenGL Normal map Y-axes.

**TexPack Studio** solves this in **3 clicks**, 100% offline and standalone (no Photoshop, no Substance, no Blender, no Python needed), and **never overwrites your source files**.

---

## How It Works (3 Steps)

1. **Choose Target** — Pick **Unreal Engine**, **Godot / glTF**, **Unity (Mask Map)**, or **Batch Resize & Convert**.
2. **Add Texture Files** — Drag & drop loose PBR maps or entire folders; TexPack Studio automatically groups `BaseColor`, `AO`, `Roughness`, `Metallic`, `Normal`, `Height`, and `Emissive` by material name (supports Substance, Quixel, Poly Haven, Blender & MeshPrep Studio naming!).
3. **Click Start** — NumPy-accelerated packing exports clean textures to `<input_folder>/TexPack_Export/` in milliseconds.

Need custom channel layouts? Expand **`▸ Advanced Settings`** to map any `R / G / B / A` slot (`ao`, `roughness`, `metallic`, `smoothness`, `height`, `opacity`, `black`, `white`), toggle per-channel **Invert**, flip Normal Y (`OpenGL ↔ DirectX`), batch resize (`512` / `1K` / `2K` / `4K`), convert formats (`PNG`, `TGA`, `WEBP`, `JPG`), or export as `.zip`.

---

## One-Click Engine Presets

| Preset | Packed Map | Channel Layout | Normal Orientation |
| :--- | :--- | :--- | :--- |
| **Unreal Engine** | `<Mat>_ORM` (RGB) | `R: AO` • `G: Roughness` • `B: Metallic` | Flipped to **DirectX (`-Y`)** |
| **Godot / glTF** | `<Mat>_ORM` (RGB) | `R: AO` • `G: Roughness` • `B: Metallic` | Kept as **OpenGL (`+Y`)** |
| **Unity (Mask Map)** | `<Mat>_MaskMap` (RGBA) | `R: Metallic` • `G: AO` • `B: 0` • `A: Smoothness (1-Rough)` | Kept as **OpenGL (`+Y`)** |
| **Batch Resize & Convert** | Individual maps | Resizes & converts all textures to 2K PNG without repacking | Configurable |

---

## Verified Speed & Features

- **~0.55 seconds per 1K material set** (NumPy-vectorized channel stacking + Lanczos resampling).
- **Live Channel Preview Strip:** Click any detected material row to inspect `BaseColor`, `Packed ORM/Mask`, and `Normal` thumbnails right inside the app.
- **Smart PBR Fallbacks:** Missing `AO` fills white (`1.0`), missing `Metallic` fills black (`0.0`), and `Roughness ↔ Smoothness` auto-inverts cleanly for Unity.
- **100% Standalone Windows `.exe`:** Zero external software or Python installs needed.
- **Companion Tool:** Pairs seamlessly with **[MeshPrep Studio](https://github.com/Harshcodde/meshprep-studio)** (batch 3D mesh optimizer & Blender PBR baker).

---

## Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **External Dependencies:** **None** (100% standalone `.exe`!)

---

## Download & Quick Start

1. Download **`TexPackStudio.exe`** (and optional `Sample_PBR_Textures.zip`) from the **[Latest Release (v1.0.0)](https://github.com/Harshcodde/texpack-studio/releases/latest)** or **[itch.io](https://harshcodde.itch.io/texpack-studio)**.
2. Double-click **`TexPackStudio.exe`**.
3. Drag a folder of PBR textures onto the window, pick your engine, and click **Start**.

---

## License

**Copyright © 2026 Harsh Yadav. All Rights Reserved.**

This software is proprietary. Viewing or downloading this repository or its compiled releases does **not** grant permission to copy, modify, redistribute, resell, or create derivative works from TexPack Studio. See [LICENSE](LICENSE) for full terms.
