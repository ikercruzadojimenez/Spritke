# Spritke

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET 10](https://img.shields.io/badge/.NET%2010-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Avalonia UI](https://img.shields.io/badge/Avalonia%20UI-8B44AC?style=for-the-badge&logoColor=white)
![SkiaSharp](https://img.shields.io/badge/SkiaSharp-0288D1?style=for-the-badge&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Windows-0288D1?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-2.0.0-success?style=for-the-badge)
![Price](https://img.shields.io/badge/Price-Free-success?style=for-the-badge)

Fast, portable **pixel art and sprite animation editor** for the desktop, built with **C#**, **Avalonia UI** and **SkiaSharp**. It opens instantly, fits in a single executable and exports straight to your game engine.

**Free to download and use.**

[![Download for Windows](https://img.shields.io/badge/Download-Windows%2010%20%2F%2011-7c3aed?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/ikercruzadojimenez/Spritke/releases/latest/download/Spritke.exe)
[![Claude Desktop extension](https://img.shields.io/badge/Claude%20Desktop-Extension%20(.mcpb)-555555?style=for-the-badge)](https://github.com/ikercruzadojimenez/Spritke/releases/latest/download/Spritke.mcpb)

Single portable executable, no installation needed. **`Spritke.mcpb`** is an optional extension to create pixel art with [Claude Desktop](https://claude.ai/download): double-click it to install it. All versions and release notes are on the [Releases](https://github.com/ikercruzadojimenez/Spritke/releases) page.

> **Windows SmartScreen:** the executable is not code-signed yet, so Windows may show a *"Windows protected your PC"* warning the first time you run it. Click **More info → Run anyway**.

**Source code:** private. A code walkthrough is available on request at **iker.cruzado.jimenez.dev@gmail.com**.

---

## What is Spritke?

Spritke brings drawing, color management, layers and frame-by-frame animation together in a single dark, distraction-free workspace, so a sprite can go from first sketch to exported animation without leaving the app. The toolset is built around how pixel artists actually work: a pencil with **Pixel Perfect** mode to keep clean one-pixel lines, eraser, bucket fill, eyedropper, lines, shapes, **dithering**, adjustable brush size and **mirror drawing** on the X and Y axes. Colors are handled with a color wheel, brightness control, a **7-step color ramp** and saved palettes (with `.hex`, `.gpl` and `.pal` import and export), while canvas tools cover resizing, trimming, flipping, 90° rotation, automatic outlines, a pixel grid, an **8, 16 or 32 px guide grid** and a **3×3 tilemap preview** for seamless tiles.

Selection works in three modes (rectangle, lasso and by color), and any of them can **add with Shift and subtract with Alt**. Color selection has an adjustable **tolerance** and an option to include diagonals, which makes it easy to pick shapes out of imported images.

Beyond drawing, Spritke includes the pieces that usually require switching between programs. **Layers** can be added, duplicated, merged, reordered, locked and faded with per-layer opacity and **blend modes** (Normal, Multiply and Add). A **live monitor** previews the sprite at 1:1 and 2:1 scale while you work, a **reference board** keeps inspiration at hand, and a **tracing overlay** lets you place an image on the canvas and draw over it. The **animation timeline** supports playback at a chosen FPS, onion skinning, per-frame duration and tags to organize animation states (Idle, Run, Attack...).

---

## Made for game production

- **Collision boxes and pivot per frame.** Draw **hitboxes**, **hurtboxes** and **solid** boxes, and place a **pivot point**, on every frame. They are game metadata: they show on the canvas and in the preview but never in the exported image, and they can be copied to a whole animation tag or to every frame.
- **Engine-ready export.** PNG, **spritesheet + JSON** (Unity / Godot) and animated GIF, with pixel-perfect scaling from 1x to 16x and export per animation tag. The spritesheet JSON includes each frame's collision boxes and pivot.
- **Spritesheet import.** Slice an existing sheet into frames, as a new project or appended to the current one.
- **Command line.** Export without opening the window, for build scripts:
  `Spritke.exe hero.spritke --export hero.png --sheet --scale 2 --tag Run`
  `--new 32x32` starts directly on a blank canvas of that size.

---

## Create pixel art with Claude (optional)

Spritke has an optional **extension for Claude Desktop** (`Spritke.mcpb`, installed with a double click). It lets you ask Claude to draw sprites, animate them and set up their collision boxes with Spritke's own engine, check the result, and open it in the editor to keep working by hand. It runs on your computer and uses your own Claude account.

*Spritke's Claude Desktop extension is an independent project; it is not affiliated with, sponsored or endorsed by Anthropic.*

---

## Comfortable to use

- **Spanish and English**, switchable at any time without restarting.
- **Every action has a keyboard shortcut**, and all of them can be changed in the Controls window (F1).
- Autosave with crash recovery, and a welcome screen with quick canvas sizes and recent projects.
- **Works offline and collects no data.**

---

## Target Audience

Spritke is designed for **indie game developers** and **pixel artists** who need to create and animate sprites quickly, without the complexity of a general-purpose image editor. It is especially suited to small teams and solo developers who handle their own art, since collision boxes, tilemap preview, animation tags and engine-ready export are aimed directly at game production. Its clear layout and keyboard shortcuts also make it approachable for **students and hobbyists** taking their first steps in pixel art, while still offering the depth that experienced artists expect.

---

## Screenshots

| Desktop (Windows) — Editor Workspace |
| :---: |
| ![Editor Workspace](screenshots/spritke_boss2.png) |

Drawing tools and color management on the left, the canvas in the center, the live 1:1 / 2:1 monitor, layers with blend modes and the tracing overlay on the right, and the animation timeline with tags and onion skinning along the bottom.

| Collision Boxes and Pivot |
| :---: |
| ![Collision Boxes and Pivot](screenshots/spritke_collisions.png) |

A knight sprite with its collision data visible: the **hurtbox** (green) covers the body, the **solid** box (blue) is used for terrain collisions, the **hitbox** (red) follows the sword slash, and the **pivot** (yellow) sits between the feet. None of it is drawn into the exported image.

---

## Languages & Technologies

Spritke is written in **C#** on **.NET 10** and ships as a single self-contained executable for 64-bit Windows 10 and 11. The user interface is built with **Avalonia UI**, a cross-platform XAML framework, which keeps the door open to macOS and Linux from the same codebase. All canvas rendering is done with **SkiaSharp**, a high-performance 2D graphics library based on Google's Skia engine, which keeps drawing, zooming and animation playback smooth even on large canvases.

---

## © Copyright & License

Copyright © 2026 Iker Cruzado Jiménez. All rights reserved.

**The program** is free to download and use, for personal or commercial work, under its own [end-user license](https://github.com/ikercruzadojimenez/Spritke/releases/latest/download/LICENCIA.txt). Third-party licenses: [AVISOS-DE-TERCEROS.txt](https://github.com/ikercruzadojimenez/Spritke/releases/latest/download/AVISOS-DE-TERCEROS.txt). The sprites and animations you create with Spritke are yours.

**Privacy:** Spritke and its Claude Desktop extension work offline and collect no data. See the [privacy policy](PRIVACY.md) and the [legal notice](LEGAL-NOTICE.md) (Spanish and English). Spritke uses third-party software under the MIT, BSD and OFL licenses (see [AVISOS-DE-TERCEROS.txt](https://github.com/ikercruzadojimenez/Spritke/releases/latest/download/AVISOS-DE-TERCEROS.txt)). Contact: **iker.cruzado.jimenez.dev@gmail.com**.

**This repository** is public for **portfolio purposes** and to distribute the program through its releases; it contains only documentation and images. Its contents may not be copied, modified or redistributed without written permission from the author. The source code is not public.
