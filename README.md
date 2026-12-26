# skaj-review-temp

[![Static Web Build](https://img.shields.io/badge/Build-Kotlin%2FWasm%20PWA-7F52FF?logo=webassembly&logoColor=white)](#tech-stack--architecture)
[![Status](https://img.shields.io/badge/Purpose-Review%20Deployment-blue)](#overview)

Static Kotlin/Wasm (Compose Multiplatform + Skiko) Progressive Web App (PWA) review build for **Skaj** (`اسکج تست`).

## Overview

This repository hosts compiled static web artifacts (`webApp.js`, WebAssembly binaries, Skiko runtime, Compose resources, and PWA manifest) for reviewing the Persian RTL web interface of [Skaj](https://github.com/AmirrezaHakam/Skaj).

## Key Features

- **Pre-Built Kotlin/Wasm Bundle:** Ready-to-serve static files (`index.html`, `webApp.js`, `skiko.wasm`, and application Wasm module).
- **RTL Progressive Web App:** Configured with `lang="fa"`, `dir="rtl"`, standalone `manifest.webmanifest`, splash screen, and PWA icons (`icon-192.png`, `icon-512.png`, `apple-touch-icon.png`).
- **Bundled Compose Resources:** Includes compiled assets under `composeResources/` and static review roster data (`review_roster.json`).

## Tech Stack & Architecture

- **Runtime:** WebAssembly (`skiko.wasm` + Kotlin/Wasm module) and JavaScript (`webApp.js`, `skiko.mjs`)
- **UI & Styling:** Compose Multiplatform Web (`index.html`, `styles.css`, `composeResources/`)
- **PWA Metadata:** `manifest.webmanifest`

## Local Preview

Because browsers require HTTP(S) with valid MIME types to load `.wasm` modules, serve the repository root with any static HTTP server (for example, Python's built-in server):

```bash
git clone https://github.com/AmirrezaHakam/skaj-review-temp.git
cd skaj-review-temp
python3 -m http.server 8080
```

Then open `http://localhost:8080` in a modern WebAssembly-capable browser.

## Project Structure

```text
.
├── composeResources/         # Compiled Compose Multiplatform resources
├── index.html                # RTL HTML entry point and loading splash screen
├── manifest.webmanifest      # PWA manifest (fa / rtl)
├── styles.css                # Splash screen and base page styles
├── webApp.js                 # Compiled Kotlin/Wasm loader script
├── skiko.mjs / skiko.wasm    # Skiko graphics runtime
├── review_roster.json        # Static review dataset
└── icon-*.png / favicon.*    # App and browser icons
```

## Contributing & Security

- For application source changes, see the main [Skaj](https://github.com/AmirrezaHakam/Skaj) repository and read [CONTRIBUTING.md](CONTRIBUTING.md).
- To report a security issue, see [SECURITY.md](SECURITY.md).
- Deployment history is tracked in [CHANGELOG.md](CHANGELOG.md).

## License

No license file is currently present in this repository. All rights reserved by the repository owner unless otherwise specified.
