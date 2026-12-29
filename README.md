# Mosdesign M668 — Musical Christmas Lights Emulator

A self-contained, 100% offline, photorealistic browser emulator of the classic 1990s **Mosdesign M668** 25-melody musical Christmas lights controller.

## Features

- **Authentic 5-Channel SCR Lighting (`S1`–`S5`)**: 29 miniature incandescent glass bulbs across all 5 hardware outputs — Red (`S1`), Golden Yellow (`S2`), Green (`S3`), Blue (`S4`), and Clear Warm White (`S5`) — rendered via pixel-aligned additive lightmaps with tungsten warm-up and cool-down inertia.
- **25 Exact M668 Christmas Melodies**: Hardware-accurate 2-voice alternating-channel decaying square-wave chime synthesizer ($\tau = 0.39\text{ s}$) with exact ROM note frequencies and timings extracted from a real Mosdesign M668 chip recording (Web Audio `AudioWorklet` + `ScriptProcessorNode` fallback, subtle piezo EQ, and gentle RC drift).
- **Original 1990s Box Controls**:
  - **`LIGHTS`** (`OFF` / `STEADY` / `FLASH`) — 3-position slide switch controlling off, all-on steady glow, or 5-channel animated light patterns.
  - **`MUSIC`** (`OFF` / `ON`) — independent 2-position slide switch for audio playback without interrupting the lights.
  - **`PUSH`** — round red button to skip to the next melody/program.
  - **`VOLUME`** — matte rotary knob (drag, scroll wheel, click-step, or arrow keys).
  - **`POWER`** — glowing red LED indicator.
  - **Retro Casio Amber-Orange LCD Module** — standalone 90s LCD monitor resting below the controller with 7-segment track counter (`01/25`), `2×18` 5×7 dot-matrix title display, passive ghost crystal matrix, and warm side-LED amber-orange backlight that illuminates together with the lights.
- **Single-File & Zero Dependencies**: Everything (raster assets, audio synth, and sequencer) is bundled inside [`index.html`](./index.html) (~376 KB).

## Usage

Open `index.html` directly in any modern browser, or enable **GitHub Pages** on the `main` branch (`Settings → Pages → Source: Deploy from a branch → main / (root)`) to run it live at:

`https://r3mus99.github.io/mosdesign-m668/`