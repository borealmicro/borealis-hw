# Borealis hardware

**Borealis** is a replacement controller for Nanoleaf light panels: a small ESP32 board that plugs into a panel, powered over USB-C, and runs the panels as a Matter light (Apple Home, Google Home, Alexa) with scenes, music-reactive effects and automatic brightness from an ambient light sensor. It also has a local HTTP/UDP API, used by the Borealis app and the Home Assistant integration. borealis-A1 drives Nanoleaf Aurora (Light Panels); borealis-S1, for Nanoleaf Shapes, is in development.

**This repository** holds the hardware: schematics, PCB layouts and the files to have the boards made.

KiCad design files for Borealis controllers, which run the [Borealis firmware](https://github.com/borealmicro/borealis-fw) and drive Nanoleaf light panels.

| borealis-A1 (Nanoleaf Aurora) | borealis-S1 (Nanoleaf Shapes) |
|---|---|
| ![borealis-A1, the Nanoleaf Aurora controller](borealis-A1/borealis-A1-render.png) | ![borealis-S1, the Nanoleaf Shapes controller](borealis-S1/borealis-S1-render.png) |
| [Schematic (PDF)](borealis-A1/borealis-A1-schematic.pdf) | [Schematic (PDF)](borealis-S1/borealis-S1-schematic.pdf) |

## Boards

Each board has its own folder, named `borealis-<family><revision>`:

| Board | Family | Module | Status | Firmware model / hardware version |
|---|---|---|---|---|
| [`borealis-A1`](borealis-A1) | Nanoleaf Aurora (Light Panels) | ESP32-C3 | Current (release 1.0) | `aurora` / `A1` |
| [`borealis-S1`](borealis-S1) | Nanoleaf Shapes | ESP32-S3 (WROOM-1, N8R2) | In development: first prototypes | `shapes` / `S1` (planned) |

The letter is the panel family (**A** = Aurora, **S** = Shapes) and the number is the board revision; the silkscreen carries the same name (`Rev.A1`). The firmware reports the family as `model` and the board name without the prefix as `hardware_version` (`A1`) in `GET /api/v1/device`, and a release's `manifest.json` uses both to pick which image a controller can install. Matter's numeric HardwareVersion is the revision number (1).

## Layout

```
borealis-hw/
├── lib/                          # shared by every board
│   ├── borealis.kicad_sym        # symbols
│   ├── borealis.pretty/          # footprints (VEML7700, mics, Nanoleaf connector and linker pads, ...)
│   └── 3dmodels/                 # STEP models for those footprints
├── borealis-A1/                  # Nanoleaf Aurora
│   ├── borealis-A1.kicad_pro     # controller: schematic and PCB
│   ├── borealis-A1.step          # 3D model of the assembled board
│   ├── borealis-A1-schematic.pdf # schematic, for reading without KiCad
│   ├── borealis-A1-render.png    # isometric 3D render
│   ├── borealis-A1.csv / .xml    # bill of materials
│   ├── nanoleaf-connector.kicad_pro  # connector board (PCB only)
│   └── production/               # files sent to the fab, one folder per build
│       ├── A0/, A1/              # gerbers.zip, BOM and placement (.csv)
│       └── GERBER-nanoleaf-connector.zip
└── borealis-S1/                  # Nanoleaf Shapes
    ├── borealis-S1.kicad_pro     # controller: schematic and PCB (2 layers)
    ├── borealis-S1.step          # 3D model of the assembled board
    ├── borealis-S1-schematic.pdf
    ├── borealis-S1-render.png    # isometric render; -top and -bottom views too
    ├── borealis-S1.csv / .xml    # bill of materials
    └── production/S1/            # gerbers.zip, BOM and placement (.csv)
```

Each board folder's `fp-lib-table` and `sym-lib-table` point at `../lib`, so open a board with its folder kept next to `lib/`. The designs need KiCad 10.

## Adding a board

1. Create `borealis-<family><revision>/` next to the existing boards.
2. Copy `fp-lib-table` and `sym-lib-table` from `borealis-A1/`, so the new project uses the shared libraries.
3. Put new symbols, footprints and 3D models in `lib/`; reference 3D models as `${KIPRJMOD}/../lib/3dmodels/...`.
4. Put the files you order with in the board's own `production/` folder.
5. Export the schematic PDF and render as below.

A new revision of an existing family (e.g. `borealis-A2`) gets its own folder too, so the files a board was made from stay unchanged.

## Regenerating the PDF and render

After changing a design, refresh its schematic PDF and render from the board's folder. `kicad-cli` ships with KiCad (on macOS it's in `KiCad.app/Contents/MacOS/`):

```bash
kicad-cli sch export pdf -o borealis-A1-schematic.pdf borealis-A1.kicad_sch
kicad-cli pcb render -o borealis-A1-render.png --width 2400 --height 1600 --quality high --rotate '-45,0,45' --zoom 0.9 borealis-A1.kicad_pcb
```

Replace `A1` with the board's name (e.g. `S1`). borealis-S1 also has flat top and bottom views, rendered the same way with `--side top` or `--side bottom` in place of `--rotate`.

The committed render is then cropped to the board, with a small transparent margin.

## Borealis repositories

| Repository | What it holds |
|---|---|
| [borealis-fw](https://github.com/borealmicro/borealis-fw) | Controller firmware (ESP-IDF, esp-matter) and the API reference |
| **borealis-hw** (this one) | Hardware: KiCad schematics, PCBs and production files |
| [borealis-ha](https://github.com/borealmicro/borealis-ha) | Home Assistant integration (HACS) |
| borealis-mobile | The Borealis app for iOS and Android (private) |

## License

[CC BY-SA 4.0](LICENSE).
