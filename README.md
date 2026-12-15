<h1 align="center">Graphicsgale - Pixel Art and Sprite Animation Editor for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ffa500?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Graphicsgale - pixel art editor, sprite animation, onion skinning, palette editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Graphicsgale on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://xuealexander.github.io/graphicsgale/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-layer onion skin opacity controls under the Animation menu, so ghost frames can be tuned individually instead of globally.
* Fixed a crash when exporting animated GIFs with more than 120 frames and a non-default disposal method.
* Improved zoom and pan responsiveness on high-DPI displays by caching the nearest-neighbor scaling buffer between frames.
* Removed the legacy 256-color-only palette limit in the Palette window; Aseprite and RIFF palettes now load with full 32-bit entries.
* Updated the bundled PNG encoder to a newer libpng build, fixing incorrect alpha handling on 16-bit RGBA exports.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Per-layer onion skin opacity, GIF export crash fix, high-DPI zoom |
| 2026.1 | 2026-01-07 | 32-bit palette loading, new PNG encoder, frame timing dialog |
| 2025.4 | 2025-11-19 | Tile preview panel, selection feathering, ICO export fix |
| 2025.3 | 2025-09-30 | Grid snapping in animation mode, undo history raise to 200 |
| 2025.2 | 2025-08-12 | Palette sort and merge tools, keyboard shortcut editor |

## Core features

* Frame-by-frame animation with a timeline that supports per-frame delays and loop markers.
* Onion skinning that shows previous and next frames as translucent overlays while drawing.
* Palette editing with index sorting, color swapping, and import from PSD, RIFF, and ACT files.
* Pixel-level selection tools including rectangular, lasso, and magic wand with tolerance control.
* Layer support with blend modes, visibility toggles, and independent opacity per layer.
* Export to GIF, PNG, BMP, JPEG, ICO, and animated GIF with disposal method selection.
* Grid and tile preview panels for aligning sprite sheets and repeating patterns.
* Keyboard shortcut editor for remapping tools, palette actions, and frame navigation.

## Migration from previous versions

Version 2026.2 changes how onion skin settings are stored: the global value in `Graphicsgale.ini` is now read as a fallback only, and per-layer opacity lives in the document's own layer metadata. Projects saved in 2026.1 or earlier open without conversion, but any custom onion skin percentage you set previously will apply to all layers until you adjust it per layer. The 256-color palette ceiling is gone, so old palettes load unchanged while newly saved ones may contain 32-bit entries that older builds cannot read.

Before upgrading, copy your `Graphicsgale.ini` and the `Palettes` folder from `%APPDATA%\Graphicsgale` to a backup location. Install 2026.2 over the existing folder, then open Tools > Preferences > Import Settings and point it at the backed-up INI to carry over shortcuts, grid defaults, and recent file lists. If you keep projects on a shared drive, keep a 2025.x or 2026.1 install available for opening files saved by the new build.

## FAQ

### Can Graphicsgale open Aseprite files directly?

Aseprite `.ase` and `.aseprite` files load with layers, frames, and palettes intact, though timeline tags are imported as loop markers only.

### Why does my exported GIF show the wrong background color?

The GIF encoder uses the first palette index as the transparent color unless you set a background index in the Export dialog. Check the disposal method there as well.

### Does onion skinning work in indexed color mode?

Yes, onion skin overlays render in indexed mode, but the ghost color is derived from the current palette rather than a fixed tint.

### Can I batch export a sprite sheet as separate frames?
​
File > Export > Frames writes each frame to its own file using a numbered suffix you define, and works with PNG, BMP, and JPEG targets.

## Notes

Graphicsgale is a product of HUMANBALANCE Ltd. Windows is a trademark of Microsoft Corporation. Aseprite and Photoshop are trademarks of their respective owners. File format names are used for identification only.

<!-- m:45a2626b8b -->

