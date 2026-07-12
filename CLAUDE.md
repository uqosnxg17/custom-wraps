# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is a **static content repository**, not a software project — there is no source code, build system, package manager, linter, or test suite. It hosts downloadable PNG templates and example wrap designs for Tesla's in-car "Paint Shop" custom wrap feature. Every change is either a documentation edit (Markdown) or an image asset add/update.

## Repository structure

Each vehicle model gets its own top-level directory, always laid out identically:

```
<model>/
├── README.md          # Model-specific page: template preview + example gallery
├── template.png        # Blank wrap template users download and edit (1024x1024, or 1024x768 for cybertruck)
├── vehicle_image.png    # Thumbnail used in the main README's model-picker table (900x1000)
└── example/
    └── *.png            # Finished example wraps shown in the model's README gallery
```

Current model directories: `cybertruck`, `model3`, `model3-2024-base`, `model3-2024-performance`, `modely`, `modely-2025-base`, `modely-2025-performance`, `modely-2025-premium`, `modely-l`.

The root `README.md` is the entry point: it explains the end-user workflow (download template → edit → save as PNG → load onto USB → apply in-car) and links to each model directory via a table of `vehicle_image.png` thumbnails. The root `images/` directory holds screenshots used only in the root README (e.g. `paint-shop-wraps-ct.png`, `paint-shop-wraps-m3.png`), not per-model assets.

## Conventions to follow

- **Per-model README pattern**: every `<model>/README.md` follows the same template — H1 title (`# <Model Name> Custom Wraps`), a one-line intro linking back to `../` for full setup instructions, a "Template" section linking/embedding `template.png`, an "Examples" section with a grid of `<a><img></a>` pairs (one per file in `example/`, width `150`), and a closing `[← Back to main page](../)` link. When adding a new model, copy this structure exactly; when adding an example image, add one more `<a href="example/X.png"><img src="example/X.png" width="150"/></a>` line to the gallery.
- **Image specs mirror the in-car requirements** described in the root README: PNGs, 512x512–1024x1024, ≤1 MB, filenames using only alphanumerics/underscores/dashes/spaces (max 30 chars). Templates in this repo are sized at the upper bound (1024x1024, cybertruck's is 1024x768); `vehicle_image.png` thumbnails are consistently 900x1000.
- **Example filenames** are `Title_Case_With_Underscores.png` matching the display name (e.g. `Cosmic_Burst.png`, `Digital_Camo_Green.png`) — keep new examples consistent with this naming.
- Keep the root README's model-picker table and each model's README in sync when adding, renaming, or removing a model directory or its examples — there is no generation script, so these are hand-maintained and can drift if only one side is updated.
