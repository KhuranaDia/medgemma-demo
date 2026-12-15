# medgemma

Interactive HTML slide presentation on implementing Medical LLMs (**MedGemma 1.5 4B**, **MedGemma 27B**, **Med42-v2**, **OpenBioLLM**, **Lingshu**, **BioMistral**, **MEDITRON**, **Reasoning-Medical-27B**, and closed reference benchmarks) inside **HealOpera** & **Cognie** (CereBree AI Pvt. Ltd.).

## Structure

- `index.html` — 11-section presentation deck with keyboard/pager slide navigation (`ArrowLeft` / `ArrowRight` / `PageUp` / `PageDown`), interactive open/closed benchmark filter, interactive GPU VRAM sizing explorer, Cognie pipeline diagrams, and CereBree AI rollout roadmap.
- `assets/` — Local stylesheets, SVG icons, motion, WebGL sky/painterly canvas, and interactive modules.
- `favicon.svg` & `share.jpg` — App icon and Open Graph preview image.

## Running locally

Serve over HTTP so ES module assets and interactive canvases load cleanly on any device:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/` in your browser. Use `← Prev` / `Next →` buttons or keyboard arrows to step through slides.
