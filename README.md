# Texture Baker

Turn any photo into a seamless, tileable PBR texture set — right in the browser, no uploads, no build step.

**Live:** https://sabertoothlyon.github.io/texture-baker/

## What it does

- **Seamless tiling** — offset-blend mode shifts the photo half a tile and cross-fades the seams away (feather slider controls the fade width); mirror mode kaleidoscopes it for mathematically perfect edges.
- **Normal map** — Sobel gradient of the luminance, sampled wrap-around so it tiles too. Strength slider, height invert, and a green-channel flip for DirectX pipelines (OpenGL green-up by default).
- **Roughness map** — remapped luminance with invert, contrast, and level controls.
- **AO / cavity map** — crease darkening from blurred-vs-local height plus fine cavity detail.
- **Live previews** — 1×1 / 2×2 / 3×3 tile view (tap any map thumbnail to tile-view it) and a lit sphere/plane preview with adjustable light angle.
- **Export** — diffuse, normal, roughness, and AO as PNGs at 512 / 1024 / 2048.

Drop a photo anywhere on the page, paste one, or start from the built-in procedural stone sample. The source is centre-cropped square. Everything runs locally in a single `index.html` (~24 KB) — your photos never leave the device.

## How it was verified

Headless Chromium against a deliberately non-tileable synthetic image (diagonal gradient + coloured blobs): mean edge discontinuity across the tile seam dropped from **295.9** (raw) to **1.49** with offset blend — the same as ordinary interior pixel steps — and **0** in mirror mode. All four PNG exports generate at the selected size with sane statistics (normal-map channel means ≈ 128 / 128 / 254), downloads fire, and the page runs with zero console/page errors in portrait and desktop viewports.

Built by Andy Lyon ([@sabertoothlyon](https://github.com/sabertoothlyon)) with Muse.
