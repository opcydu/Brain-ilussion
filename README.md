# Descent: How the Brain Invents What You See

An interactive scroll-driven visual and auditory descent through five layers of perception into a 3D brain scan, ending in a quiet reflection on predictive processing and sensory construction.

> *"You don’t see the world. You see your brain’s best guess."*

## What It Explores

The experience follows a continuous scroll path across five perceptual layers, a closing hypothesis section, and a dark epilogue:

1. **Cortex · Expectation** — Noise resolves into faces and shifting patterns as predictions lock onto incomplete cues.
2. **Visual Cortex · Drift** — Retinotopic rings warp with motion and scroll velocity, leaving lingering afterimage ghosts.
3. **Association · Salience** — Peripheral signals dim when still, a blind spot appears beside your gaze, and brief flashes can be caught.
4. **Thalamus · Time** — Pointer position shifts rhythm speed while holding pointer or `Shift` floods the sensory field.
5. **Brainstem · Ground** — Activity settles into a steady pulse and harmonic rings as the descent reaches its base.

## Interactive Features

- **3D Brain Scan & Spatial Probe:** Built with Three.js (`r128`) featuring a front-clipping plane (`clipFront()`) with cut-edge highlights, internal structures revealed by scan depth, a volumetric neuron cloud, and pathway filaments with traveling pulses. Hovering or clicking on points, nuclei, or tracts triggers local wave propagation and pathway pulses.
- **Scroll & Navigation:** Smooth vertical scrolling, section rail indicators, keyboard shortcuts (`1`–`5` to jump layers, `Home` to return to the surface), and quick actions in the finale (`Return to cortex` and `Send a calming wave`).
- **Multilingual UI:** Switch live between **EN**, **PL**, and **RU** (auto-detected from browser language with manual override).
- **Optional Generative Sound:** Web Audio API ambient drone and subtle interaction cues, initialized only after an explicit click and automatically disabled when `prefers-reduced-motion` is active.
- **Reduced Motion Support:** Respects `prefers-reduced-motion: reduce` by dampening motion and disabling generative audio.

## Tech Stack

- **HTML5 & CSS3** (custom properties, responsive layout, `prefers-reduced-motion` and safe-area support)
- **Three.js (`r128`)** for the 3D brain geometry, shaders, raycasting, and neuron cloud
- **Canvas 2D** for layer-specific visual phenomena and background gradients
- **Web Audio API** for optional low-pass filtered ambient sound and cues

## Running Locally

Because the app is a single-file build (`descent-inside-scan-v10.html`) loading Three.js and Google Fonts over HTTPS, you can open it in a browser or serve it from a local static server:

```bash
# Example using Python
python3 -m http.server 8080
```

Then open `http://localhost:8080/descent-inside-scan-v10.html`.

## Author

Created by [opcydu](https://github.com/opcydu).
