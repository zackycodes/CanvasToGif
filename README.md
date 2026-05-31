# 🎨 Pixel Art GIF Animation Studio
A lightweight, single-file browser application for creating pixel art and compiling it into animated .gif loops in real-time. Built entirely with vanilla HTML5, CSS3, and JavaScript, it features an on-the-fly LZW GIF encoder that handles the processing directly in your browser without external dependencies.

## 🚀 Features
- 32x32 Grid Canvas: Optimized layout grid.
- Real-Time Preview Engine: A live looping window running alongside your canvas so you can instantly see your animations in motion.
- Intuitive Timeline Manager: Easily create new frames, duplicate layers, reorder, or delete frames in a visual bottom strip.
- Vanilla LZW GIF Encoder: An integrated, client-side encoder that packages raw canvas data structures directly into browser-ready .gif files.
- Custom Playback Controls: Tweak your loop speeds with custom delay settings (60ms, 100ms, or 200ms).

## 🛠️ Tech Stack
- Frontend: HTML5 Canvas API, CSS Grid/Flexbox
- Engine Core: Custom vanilla JavaScript implementation of the LZW (Lempel-Ziv-Welch) compression structure for GIF rendering.

## 📖 How to Use
- __Draw__: Use the Pencil Tool to paint and the Eraser to clean up pixels. Select colors via the active paint palette wrapper.
- __Animate__: Add new frames or duplicate your active frame using the timeline controls below the canvas.
- __Export__: Select your frame delay speed and click Export .GIF File to compile and download your loop instantly.

## 👀 The Vision Ahead
- __Advanced Drawing ToolkitLayer Support__: Add a layer stack system (background, midground, foreground) with alpha opacity controls to make animating complex scenes easier.

- __Essential Vector Tools__: Implement standard pixel-art utilities like Bucket Fill (Flood Fill), Marquee Selection, and a Line/Shape Tool to speed up the drawing workflow.

- __Onion Skinning__: Display a translucent overlay of the previous and next frames on the main viewport, giving animators a visual guide for smoother motion tracking.


