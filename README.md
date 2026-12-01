# Spritke

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET 8](https://img.shields.io/badge/.NET%208-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Avalonia UI](https://img.shields.io/badge/Avalonia%20UI-8B44AC?style=for-the-badge&logoColor=white)
![SkiaSharp](https://img.shields.io/badge/SkiaSharp-0288D1?style=for-the-badge&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Windows-0288D1?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Development-success?style=for-the-badge)

Professional **pixel art and sprite animation editor** for the desktop, built with **C#**, **Avalonia UI** and **SkiaSharp**.

**Source code:** private (commercial project). A code walkthrough is available on request at **iker.cruzado.jimenez.dev@gmail.com**.

---

## What is Spritke?

Spritke brings drawing, color management, layers and frame-by-frame animation together in a single dark, distraction-free workspace, so a sprite can go from first sketch to exported animation without leaving the app. The toolset is built around how pixel artists actually work: a pencil with **Pixel Perfect** mode to keep clean one-pixel lines, eraser, bucket fill, eyedropper, lines, shapes and selection, plus **dithering**, adjustable brush size and **mirror drawing** on the X and Y axes. Colors are handled with a color wheel, brightness control, a **7-step color ramp** and saved favorite palettes, while canvas tools cover resizing, trimming, flipping, 90° rotation, automatic outlines, a pixel grid and a **3×3 tilemap preview** for seamless tiles.

Beyond drawing, Spritke includes the pieces that usually require switching between programs. **Layers** can be added, duplicated, merged, reordered, locked and faded with per-layer opacity. A **live monitor** previews the sprite at 1:1 and 2:1 scale while you work, a **reference board** keeps inspiration at hand, and a **tracing overlay** lets you place an image on the canvas and draw over it. The **animation timeline** supports playback at a chosen FPS, onion skinning with adjustable opacity, per-frame duration and tags to organize animation states, and finished work is saved in Spritke's own `.spritke` format or exported for use in games.

---

## Target Audience

Spritke is designed for **indie game developers** and **pixel artists** who need to create and animate sprites quickly, without the complexity of a general-purpose image editor. It is especially suited to small teams and solo developers who handle their own art, since tilemap preview, outlines, animation tags and export are aimed directly at game production. Its clear layout and keyboard shortcuts (shown in the status bar) also make it approachable for **students and hobbyists** taking their first steps in pixel art, while still offering the depth that experienced artists expect.

---

## Screenshots

| Desktop (Windows) — Editor Workspace |
| :---: |
| ![Editor Workspace](screenshots/spritke_editor.png) |

Drawing tools and color management on the left, the canvas in the center, the live 1:1 / 2:1 monitor, layers and tracing overlay on the right, and the animation timeline with onion skinning along the bottom.

---

## Languages & Technologies

Spritke is written in **C#** on **.NET 8**. The user interface is built with **Avalonia UI**, a cross-platform XAML framework, which keeps the door open to running on Windows, macOS and Linux from the same codebase. All canvas rendering is done with **SkiaSharp**, a high-performance 2D graphics library based on Google's Skia engine, which keeps drawing, zooming and animation playback smooth even on large canvases.

---

## © Copyright & License

Copyright © 2026 Iker Cruzado Jiménez. All rights reserved.

This repository is publicly available strictly for **portfolio purposes** and contains only documentation and images. Spritke is proprietary software: no license is granted to copy, modify, distribute, or use any part of the product for commercial or non-commercial purposes without explicit written permission from the author.
