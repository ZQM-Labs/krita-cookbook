# Krita Cookbook — create and validate reusable 2D game-art source assets

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs</strong><br>
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A **Krita cookbook** for game art: sprites, textures, animation frames, and export pipelines. Patterns are written for game artists working in Krita, where layers, palettes, and export presets keep a game's art set consistent. It is intended for game developers and artists producing 2D game art. Validate each pattern against your own game, Krita version, and operating environment before adopting it.

## Purpose and scope

A staged Krita cookbook for 2D game-art creation. The current first pattern provides an SVG lantern source, palette metadata, and a Node.js source-contract test; it does not establish editor rendering or game-engine import compatibility. Patterns 02–04 remain planned.

## Status

**Status:** Active, public — first sprite source and export manifest implemented. The automated contract checks do not launch Krita or certify visual quality.

**What this repository is:** Krita patterns — sprites, textures, animation frames, and export pipelines for game art.

**What it contributes:** Part of the ZQM Labs game-development portfolio, and a sibling to the ZQM Computing geospatial cookbook series.

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Who this is for

Game developers and artists producing 2D game art in Krita, especially sprites and textures.

## Prerequisites

- Krita 5.3.4.1 (as of Oct 2026; verify the current version before use) (fleet-verified on Node-1; version pinned per pattern at fill time)
- Synthetic reference art for the examples
- A game client that can load the exported PNG/WebP art

## Quickstart

Requires Node.js 20+ for the source contract tests:

```sh
cd examples/01-first-sprite
npm test
```

Open `examples/01-first-sprite/lantern.svg` in Krita to rasterize and edit the source. See that pattern's README for the intended export contract and limitations.

## Examples / Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | `01-first-sprite` | Implemented source/manifest | Transparent lantern SVG source, shared palette, intended PNG/WebP export sizes, and automated contract checks |
| 02 | `02-texture-workflows` | Planned | Seamless textures and tileable surfaces for game worlds |
| 03 | `03-animation-frames` | Planned | Frame-by-frame sprite animation with onion skin and export |
| 04 | `04-palette-pipeline` | Planned | Palettes, brushes, and export presets shared across a game's art set |

## Repository layout

```text
krita-cookbook/
├── .github/workflows/examples.yml
├── examples/01-first-sprite/
│   ├── lantern.svg
│   ├── palette.json
│   ├── sprite-contract.test.mjs
│   ├── package.json
│   └── README.md
├── README.md
└── LICENSE
```

## Roadmap

- First pattern pass: first sprite (01), then texture workflows (02)
- Second pass: animation frames (03) and palette pipeline (04)

## Validation

The examples workflow uses Node.js 20 to run the sprite/palette contract test in `examples/01-first-sprite`. It validates the documented source structure, not rasterization in Krita, exported PNG dimensions, color appearance, transparency, animation, or engine import. Open the SVG in Krita and follow the pattern README's export contract before treating an asset as usable in a game.

## Coordinate reference systems and spatial semantics

Not applicable to the documented scope: this repository provides creative-application workflows and asset-authoring patterns, not a geospatial data-processing contract. Any spatial coordinates embedded in a game or asset format require their own documented reference and axis conventions.

## Data provenance and licensing

The first pattern provides a source SVG and palette fixture; it does not include third-party art or a complete game asset pack. Record origin, license, attribution, color profile, and modifications for future brushes, textures, fonts, and imported artwork. Repository code and fixture are MIT-licensed; Krita and third-party assets retain their own terms.

## Performance and operational limits

No rasterization time, file size, texture memory, animation performance, or device rendering benchmark is established. Node tests validate source contracts only. Verify exported dimensions, alpha channel, color profile, compression, and visual quality in the intended runtime and target devices.

## Security

Treat imported SVG, image files, brushes, plugins, and scripts as untrusted. Review external references and embedded content before opening or installing assets. Do not include private source artwork, credentials, or unlicensed material in public fixtures. Keep editable source files separate from optimized delivery exports.

## Relationships

- **3D assets:** [Blender cookbook](https://github.com/ZQM-Labs/blender-cookbook) documents a separate generated 3D-asset pattern.
- **Game runtime:** [Phaser cookbook](https://github.com/ZQM-Labs/phaser-cookbook) and [Godot cookbook](https://github.com/ZQM-Labs/godot-cookbook) cover browser/engine integration; import and rendering must be tested separately.
- **Map content:** [Tiled cookbook](https://github.com/ZQM-Labs/tiled-cookbook) covers structured map assets, not a Krita runtime dependency.

## Maintenance

Maintained independently by ZQM Labs. The sprite contract uses Node.js 20; the editor target is Krita as documented by the pattern README. Recheck the source SVG, palette schema, export settings, and runtime import behavior before expanding the pattern set.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE).


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
