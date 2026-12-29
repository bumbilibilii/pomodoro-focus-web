# Pomodoro Focus Timer

A minimal, single-file Pomodoro web timer built with vanilla HTML, CSS, and JavaScript--no frameworks, build steps, or external audio files required.

**Live Demo:** `https://bumbilibilii.github.io/pomodoro-focus-web/` *(enable GitHub Pages in repository settings)*

## Features

- **Accurate drift-free countdown** synced via timestamps (stays accurate in background tabs)
- **Three modes:** Focus, Short Break, and Long Break (auto-switches after every 4th focus session)
- **Circular SVG progress ring** with dynamic color themes and live browser tab title updates
- **Session persistence** via `localStorage` to track completed sessions and total focus minutes
- **Synthesized chime** using the Web Audio API
- **Keyboard shortcuts:** `Space` to start/pause, `R` to reset

## Usage

Open `index.html` directly in any modern browser, or deploy with **GitHub Pages** (`Settings` -> `Pages` -> `Deploy from a branch` -> `main`).

## License

MIT License
