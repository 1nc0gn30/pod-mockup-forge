<div align="center">
  <img src="assets/hero-banner.svg" alt="POD Mockup Forge Banner" width="100%" />
  <h1>POD Mockup Forge</h1>
  <p>Print-on-Demand mockup scene renderer, print-zone aspect-fit calculator, 10-slot Etsy carousel planner, and Etsy photo compliance auditor.</p>
  <p>
    <img src="https://img.shields.io/badge/version-2.5.0-blue?style=flat-square" alt="version 2.5.0" />
    <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="license MIT" />
    <img src="https://img.shields.io/badge/python-3.10%2B-yellow?style=flat-square" alt="python 3.10+" />
    <img src="https://img.shields.io/badge/stdlib-zero_deps-lightgrey?style=flat-square" alt="zero dependencies" />
  </p>
</div>

| Version | Local endpoint | Templates | Tests |
| :--- | :--- | :--- | :--- |
| `2.5.0` | `http://127.0.0.1:8119` | 8 across `apparel`, `drinkware`, `wall_art`, `accessories` | 31 collected via `pytest` |

- **Repository**: `https://github.com/1nc0gn30/pod-mockup-forge`
- **Zoth Studio v2 Dossier**: `https://zoth.nullai.tech/tools/pod-mockup-forge`

---

## 30-Second Quickstart

```bash
git clone https://github.com/1nc0gn30/pod-mockup-forge.git
cd pod-mockup-forge
pip install -e .
python3 server.py --port 8119
```

Verify from a second terminal:

```bash
curl -s http://127.0.0.1:8119/health
curl -s http://127.0.0.1:8119/api/templates
```

---

## How It Fits Together

```mermaid
flowchart LR
    CLI["bin/pod-mockup-forge\nCLI (list/render/fit/pack/audit/server/mcp)"] --> S["server.py\nThreaded HTTP :8119"]
    UI["public/ Canvas workstation"] --> S
    MCP["MCP stdio server\n(mcp_server.py, 6 tools)"] --> E["composite_engine.py\naspect-fit + SVG scenes"]
    S --> T["templates.py\n8 product templates"]
    S --> E
    S --> P["image_probe.py\nPNG/JPEG/GIF/WebP headers"]
    S --> A["etsy_specs.py\nauditor + 10-slot plan"]
    E --> OUT["SVG scene spec"]
    A --> OUT2["Compliance score + carousel plan"]
```

---

## CLI & API Reference

| Interface | Command / Route | Purpose |
| :--- | :--- | :--- |
| CLI | `./bin/pod-mockup-forge --help` | List options and subcommands |
| CLI | `./bin/pod-mockup-forge --version` | Print `pod-mockup-forge 2.5.0` |
| CLI | `./bin/pod-mockup-forge --status` / `--json` | Service status and template summary |
| CLI | `./bin/pod-mockup-forge list --category apparel --json` | List templates, optional filter `apparel`, `drinkware`, `wall_art`, `accessories` |
| CLI | `./bin/pod-mockup-forge render --template gildan_18000_flatlay --color "#F5F5DC" --json` | Render SVG/JSON scene spec |
| CLI | `./bin/pod-mockup-forge render --template gildan_18000_flatlay --output-svg /tmp/mockup.svg` | Write SVG scene to file |
| CLI | `./bin/pod-mockup-forge fit --aw 4500 --ah 5400 --tw 800 --th 1000 --json` | Aspect-fit placement inside a print zone |
| CLI | `./bin/pod-mockup-forge pack --json` | 10-slot Etsy carousel plan |
| CLI | `./bin/pod-mockup-forge audit --width 2700 --height 2025 --mb 3.2 --json` | Audit dimensions against Etsy standards |
| CLI | `./bin/pod-mockup-forge audit --file banner.png --json` | Probe a real image file, then audit |
| CLI | `./bin/pod-mockup-forge server --port 8119` | Launch HTTP server on `127.0.0.1:8119` |
| CLI | `./bin/pod-mockup-forge mcp` | Start stdio JSON-RPC 2.0 MCP server (6 tools) |
| TUI | `./bin/pod-mockup-forge-tui --help` / `--json` | Unicode Braille status view and telemetry |
| `GET` | `/health` (alias `/api/health`) | Service health, version (`2.5.0`), port, uptime |
| `GET` | `/api/stats` | Telemetry counters (`mockups_rendered`, `photo_audits_performed`, `packs_planned`) |
| `GET` | `/api/templates` | All templates, print-zone coordinates, color palettes |
| `GET` | `/api/carousel_plan` | 10-slot Etsy listing photo carousel plan |
| `POST` | `/api/render` | Render scene spec (`template_id`, `artwork_url`, `color_hex`, `watermark`) |
| `POST` | `/api/audit` | Audit compliance (`width_px`, `height_px`, `file_size_mb`) |

---

## Overview

POD Mockup Forge generates SVG and HTML5 Canvas product mockups across apparel, drinkware, wall art, and accessory templates while auditing output dimensions, aspect ratios, and file sizes against Etsy photo requirements. The Python HTTP server, CLI, binary image header prober, and stdio MCP server run entirely on the Python 3.10+ standard library.

### Core Modules

- **Template Library (`templates.py`)**: Structured product definitions (`gildan_18000_flatlay`, `comfort_colors_1717_hanger`, ceramic mugs, canvas wall art, tote bags) with canvas dimensions, printable zone bounding coordinates, blend modes, and garment color swatches.
- **Composite Engine (`composite_engine.py`)**: Computes aspect-fit scaling and offset coordinates, generates layered SVG mockup scenes, and optionally applies diagonal anti-scraper watermark overlays.
- **Binary Image Header Probe (`image_probe.py`)**: Reads pixel width, pixel height, and file size directly from PNG, JPEG, GIF, and WebP files without external imaging libraries.
- **Etsy 2026 Photo Compliance Auditor (`etsy_specs.py`)**: Evaluates minimum long-edge resolution (`>=2000 px`), thumbnail aspect ratio (`4:3` / `5:4` / `1:1`), and file size caps (`<=20 MB`), plus generates a 10-slot Etsy listing photo carousel plan.

---

## MCP Server (`pod-mockup-forge mcp`)

Start the stdio JSON-RPC 2.0 MCP server via `./bin/pod-mockup-forge mcp` or `PYTHONPATH=src python3 -m pod_mockup_forge.mcp_server`.

Exposed MCP tools:

1. `mockup_list_templates` — List mockup templates with optional category filter (`apparel`, `drinkware`, `wall_art`, `accessories`).
2. `mockup_generate_scene` — Generate SVG/JSON mockup scene spec (`template_id`, `artwork_url`, `color_hex`, `watermark`).
3. `mockup_calculate_aspect_fit` — Compute print-area aspect-fit dimensions, offsets, and scale factor.
4. `mockup_batch_generate_listing_pack` — Generate a 10-slot Etsy carousel listing plan.
5. `mockup_audit_etsy_compliance` — Audit pixel dimensions and file size against Etsy photo standards.
6. `mockup_add_watermark_protection` — Generate an SVG diagonal watermark overlay grid.

On ZothOS v3.4.0, `pod-mockup-forge` and `pod-mockup-forge-tui` are installed in `/usr/local/bin` and paired with Zoth Studio v2 (`https://zoth.nullai.tech/tools/pod-mockup-forge`):

```bash
./bin/pod-mockup-forge-tui --help
./bin/pod-mockup-forge-tui --json
```

---

<details>
<summary>Repository tree</summary>

```
pod-mockup-forge/
├── server.py                              # Daemon entrypoint binding 127.0.0.1:8119
├── bin/
│   ├── pod-mockup-forge                   # CLI entrypoint wrapper
│   └── pod-mockup-forge-tui               # ZothOS v3.4.0 Unicode U+2800 Braille TUI
├── src/pod_mockup_forge/
│   ├── templates.py                       # Apparel, drinkware, wall art & accessory templates
│   ├── composite_engine.py                # Aspect-fit bounding math & SVG scene synthesizer
│   ├── image_probe.py                     # Pure-stdlib PNG/JPEG/GIF/WebP dimension reader
│   ├── etsy_specs.py                      # Etsy photo compliance auditor & 10-slot pack planner
│   ├── server.py                          # Threaded HTTP server with Origin CSRF guard
│   ├── mcp_server.py                      # JSON-RPC 2.0 stdio MCP server (6 tools)
│   └── cli.py                             # Command-line interface
├── public/                                # Browser Canvas compositor & audit workstation
└── tests/                                 # Unit, hardening, bind-host & CSRF origin tests
```

</details>

---

## Testing & Verification

```bash
python3 -m pytest -q
```

Test suites cover:

- `tests/test_mockup_forge.py` — Template schemas, aspect-fit bounding boxes, SVG scene generation, 10-slot carousel planning, and Etsy compliance scoring.
- `tests/test_hardening.py` — Input validation, SVG escaping, and binary image header probing (`PNG`/`JPEG`/`GIF`/`WebP`).
- `tests/test_bind_host.py` — Default `127.0.0.1` loopback binding and `ZOTH_BIND_HOST` IP parsing.
- `tests/test_origin_guard.py` — CSRF `Origin` header validation on mutating POST routes.

---

## Support

This project is 100% free and open-access with zero paywalls or feature gates. Optional support: [Buy Us a Coffee (Stripe)](https://buy.stripe.com/3cIfZg27PdKo2D64Ocfw40X) · Solana Tip: `GG2eQbVh8ut1BK6j1A2tz7pSySdLpD38BgyEhGcxdXoK`.

## License

MIT License — Engineered by **Neal Frazier Tech (`@1nc0gn30`) • [NullAI Platform](https://nullai.tech)**. Copyright (c) 2026 [Neal Frazier](https://nealfrazier.tech).
