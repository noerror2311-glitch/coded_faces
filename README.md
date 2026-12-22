# Coded Faces — Drone Show Generator

A zero-dependency, browser-only web app where **anyone can upload a photo and name** to generate an animated drone show (takeoff → rotating 3D sphere → swirl → dot-matrix portrait + name + fireworks) and share it with anyone.

## How to Use

1. Open `index.html` in any modern browser (or visit `http://localhost:5787/coded%20faces/` while `_server.js` is running).
2. Drop or upload any portrait photo (JPG, PNG, or WebP) and type a name.
   - Photos are processed **100% locally in your browser** — nothing is ever uploaded to any server.
3. Fine-tune the result with:
   - **Drag-to-pan crop thumbnail** + **Zoom**
   - **Background mode** (`Auto Cutout`, `Oval Vignette`, `Remove Light BG`, `Remove Dark BG`) + **BG Removal Strength**
   - **Feature Contrast** and **Dot Density** (`Light`, `Medium`, `Dense`)
   - **5 Glow Palettes** (`Rose-Gold`, `Champagne`, `Blossom`, `Cyber Cyan`, `Moonlight`)
4. Click **Launch Drone Show** to watch the full animation.
   - Hover near the bottom edge for controls: **Replay**, **Pause**, **Firework**, **Loop**, **Save PNG**, **Share**, and **Create / Edit**.
   - Click anywhere in the night sky to launch a firework!

## Sharing With Anyone

- **Download `.html`**: Generates a single standalone HTML file (`<name>-drone-show.html`) you can send directly on WhatsApp, email, or Drive — works offline with zero dependencies.
- **Copy Share Link**: Compresses the portrait dots and name directly into the URL hash (`#s=...`). Anyone opening a hosted link skips straight into the full-screen drone show!
  - To let friends anywhere open share links, host this folder for free by dragging `coded faces/` onto **Netlify Drop**, or pushing it to **GitHub Pages** / **Vercel**.
