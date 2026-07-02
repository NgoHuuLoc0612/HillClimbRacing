# Hill Climb Racing (HCR Lite) — Web Build

This repository contains a **compiled web (WebAssembly) build** of *HCR Lite 1.2.5*, exported from the [Defold](https://defold.com/) game engine. It is a static, ready-to-run bundle rather than editable game source code — the actual game logic and assets are packed inside the Defold archive files and are not human-readable or directly editable from this repo.

## Contents

```
HillClimbRacing/
├── index.html            # Entry point / canvas host page
├── dmloader.js            # Defold engine loader (handles wasm fetch, progress bar, resizing)
├── HCRLite_wasm.js        # Emscripten/Defold JS glue code for the WASM runtime
├── HCRLite.wasm           # Compiled game engine + logic (WebAssembly binary)
├── fingersoft-logo.png    # Publisher (Fingersoft) splash logo
└── archive/                # Packed Defold game content
    ├── game0.dmanifest      # Manifest describing the packed resources
    ├── game0.arci / .arcd    # Archive index + data (compiled resources)
    ├── game1–game6.arcd      # Additional archive data shards
    ├── game0.projectc        # Compiled project settings
    ├── game0.public.der      # Public key used to verify the archive
    └── archive_files.json     # File listing/metadata for the archive
```

## What this is

- Built with the **Defold engine**'s HTML5/WASM export pipeline.
- The `archive/*.arc*` files are Defold's packed content format — all game assets (textures, sounds, levels, scripts) are compiled and bundled inside them, not stored as loose files.
- The page also wires up hooks for the **Poki SDK** (`poki_sdk_loaded`, `Module.runApp`), suggesting this build was intended for distribution on a web games portal such as Poki.

## Requirements

- A modern browser with WebAssembly support (Chrome, Firefox, Edge, Safari — all recent versions work).
- A local (or remote) **HTTP server**. The game will **not** run by double-clicking `index.html` and opening it via `file://`, since the loader blocks that and browsers won't fetch the `.wasm`/`.arc*` files over the file protocol.

## Running locally

From inside the `HillClimbRacing-main` folder, start any static file server, for example:

```bash
# Python 3
python3 -m http.server 8000

# Node.js (http-server package)
npx http-server -p 8000
```

Then open:

```
http://localhost:8000/
```

The engine loader will show a progress bar while it downloads and instantiates `HCRLite.wasm`, then boot the game onto the `<canvas>` element.

## Notes

- All game content, artwork, and the Fingersoft branding are the property of their respective owners (Fingersoft / Hill Climb Racing). This build is provided as-is for local testing/hosting purposes only.
- Because the game logic lives inside the compiled `.wasm` binary and the packed `archive/` files, this repo can't be meaningfully "edited" the way normal source code can — any changes to gameplay would require the original Defold project source, which is not included here.
