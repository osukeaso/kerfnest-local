# KerfNest Local

Local DXF/SVG repair, kerf compensation, true-shape nesting, and G02/G03 arc recovery. Runs in a single standalone HTML file (Rust/Wasm, `CSP connect-src 'none'`) or as a Windows x64 CLI. Zero bytes leave your machine.

- **Live browser app (no upload):** https://kerfnest-local.pages.dev/ (mirror: https://osukeaso.github.io/kerfnest-local/)
- **Buy offline license (Card / Apple Pay):** https://framepulse-8k.pages.dev/checkout?product=kerfnest-local
- **Instant offline license (Base USDC):** https://polar-license-worker.x402-arbitrage-node.workers.dev/buy?product=kerfnest-local
- **Downloads (`v1.0.0`):** https://github.com/osukeaso/kerfnest-local/releases/tag/v1.0.0 (`KerfNest-Windows-x64.zip`, `KerfNest-Pages.zip`)

![KerfNest Local preview](preview.png)

## What it does

- Removes collinear and overlapping duplicate lines (common in Illustrator DXF exports).
- Closes open contour gaps up to a configurable threshold (default `0.05 mm`).
- Offsets outer profiles and holes by half the kerf width in integer coordinates (`100,000 units/mm`).
- Packs parts onto a sheet or irregular scrap contour using convex-decomposed Minkowski-sum NFP, including nesting smaller parts inside holes and respecting grain angles.
- Recovers `G02`/`G03` arcs from tessellated polylines via dynamic-programming circle and G1 biarc fitting.
- Extracts remnant sheet boundaries from a photo using a portrait white A4 sheet as a homography reference.

## Usage

Open the [live browser app](https://osukeaso.github.io/kerfnest-local/) (or `index.html` from `KerfNest-Pages.zip`) and drop one or more DXF/SVG files.

CLI (Windows x64):

```powershell
.\kerfnest.exe examples\bearing.dxf
.\kerfnest.exe examples\flange.svg --config examples\demo.json
.\kerfnest.exe part.dxf --sheet remnant.svg --key-file token.txt --out job.dxf
.\kerfnest.exe part.dxf --photo stock.jpg --threshold 32
.\kerfnest.exe part.dxf --config settings.json --key-file token.txt --out job.nc
```

`--out` writes `.dxf` (`LINE`/`ARC`), `.svg`, or `.nc`/`.gcode` (XY, mm, `G90`, `G17`, `G94`, relative `I`/`J`, `M3`/`M5`, default `S0`). Always check G-code origin, power range, and toolpaths in your machine simulator before cutting.

## Benchmarks

Measured on Windows x64 CLI (startup to JSON output):

| Input | Time | Placed | In holes | Yield | Arcs / Lines |
| --- | ---: | ---: | ---: | ---: | ---: |
| `bearing.dxf` (60 mm dup + 0.05 mm gap) | 0.068 s | 2 / 2 | 1 | 2.77% | 7 / 5 |
| `flange.svg` (`demo.json`) | 0.864 s | 5 / 5 | 1 | 45.03% | 50 / 25 |
| `flange.svg` (`stress.json`) | 2.077 s | 10 / 10 | 2 | 45.53% | 100 / 50 |

## License & Export

Preview, healing diagnostics, and nesting run free. Exporting `.dxf`, `.svg`, or `.nc` requires an offline Ed25519 key (no server check at runtime).

- Single pass: $4
- Pro monthly: $19
- Lifetime: $79
