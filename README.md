# Unicorn Studio Clone

A static HTML/CSS clone of the **Unicorn Studio** WebGL editor effect.

## Features

- 🪟 3D **Unicorn** text rendered with `MeshPhysicalMaterial` — translucent glass (`transmission: 0.78`), so the background bokeh shows through the letters
- 🌌 Horizontal-flowing **bokeh streaks** (130 particles) with looping shader animation
- ✨ Pulsing **sparkle pinpricks** (30 particles)
- 🌀 Procedural **PMREM environment map** (animated blue hotspots) — gives the chrome its reflective sheen
- 🖱️ **Mouse-driven parallax** — the text tilts, drifts and rotates as you move the cursor; the camera also parallaxes for depth
- 💡 `UnrealBloom` post-processing for the soft glow
- 📱 Responsive canvas, mobile-friendly overlay text

## Stack

- Pure HTML + inline ES module
- [Three.js 0.160](https://threejs.org/) loaded from `esm.sh` / `unpkg` / `cdn.jsdelivr.net` (auto-fallback)
- `droid_serif_bold` typeface for the 3D text (also with `helvetiker_regular` fallback)

## Run locally

Because it uses ES modules and `fetch`, it must be served over HTTP — opening `index.html` directly with `file://` won't work.

```bash
cd D:\minimax\unicorn-studio-clone
python -m http.server 8765 --bind 127.0.0.1
# then open http://127.0.0.1:8765/
```

## Files

- `index.html` — single-file entry: markup, styles, and the entire WebGL scene
- `styles.css` — overlay/badge typography and loading splash
