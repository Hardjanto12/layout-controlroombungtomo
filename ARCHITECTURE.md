# Architecture — Layout CCR (Alt-1) with Cover Kolom

## 1. Project Overview
2D architectural CAD floor plan drafted via CADCraft MCP in **millimeters (mm)**, scale **1:100**, matching the reference layout `Layout CCR (Alt- 1) with Cover Kolom`.

## 2. Coordinate System & Key Dimensions
- **Origin `(0, 0)`**: Intersection of Grid `3` (bottom wall centerline) and the upper-left vertical wall centerline.
- **Horizontal (X-axis)**:
  - Upper-left wall centerline: `x = 0`
  - Lower-left partition wall (Ruang Teknisi & Sparepart): `x = 300`
  - Mid dimension split: `x = 3300` (`3300` mm from `x = 0`)
  - Right wall centerline / structural columns: `x = 6300` (`3000` mm from `x = 3300`; total `6300` mm top, `6450` mm bottom from `x = -150`)
- **Vertical (Y-axis)**:
  - Grid `3`: `y = 0`
  - Grid `4`: `y = 6000` (`6000` mm from Grid `3`)
  - Grid `5`: `y = 9000` (`3000` mm from Grid `4`)
- **Wall thickness**: `150` mm (`±75` mm from centerline).
- **Doors**: 3 single-swing doors, `900` mm clear leaf width (`40` mm leaf thickness, 90° dashed swing arc).
- **Columns & Cover Kolom**:
  - Top-right structural column: `400 × 400` mm centered at `(6300, 9000)`.
  - Interior structural column: `400 × 800` mm at `(3100..3500, 5750..6550)` wrapped with Cover Kolom (`1050 × 1050` mm total footprint at `(3100..4150, 5750..6800)`).

## 3. CAD Layer Structure
| Layer | Color | Linetype | Lineweight (mm) | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `A-WALL` | `#2E8B57` | Continuous | 0.30 | Masonry/partition wall outlines |
| `A-WALL-HATCH` | `#66BB66` | Continuous | 0.09 | Wall fill (`ANSI31`, scale 25) |
| `A-COLS` | `#4B3D8E` | Continuous | 0.35 | Structural columns & `AR-CONC` hatch |
| `A-COLS-COVER` | `#800080` | Continuous | 0.25 | Cover Kolom enclosure & `AR-SAND` hatch |
| `A-DOOR` | `#C71585` | Continuous | 0.18 | Door leaves and jambs |
| `A-DOOR-SWING` | `#C71585` | HIDDEN | 0.13 | 90° door swing arcs |
| `A-FURN-CCR` | `#8B3A3A` | Continuous | 0.25 | CCR EKPOR (5 desks) & CCR IMPOR (5 U-console desks) |
| `A-FURN-ALT` | `#CC00CC` | Continuous | 0.25 | Bottom (3 desks) & right-side (1 desk) workstations |
| `A-CHAIR-SEAT` | `#008B9E` | Continuous | 0.25 | Office chair seats (inside `CHAIR` block) |
| `A-CHAIR-BACK` | `#CC6622` | Continuous | 0.35 | Office chair curved backrests (inside `CHAIR` block) |
| `A-ELEC` | ACI 7 | Continuous | 0.18 | Wall outlet/data symbols |
| `A-GRID` | `#A52A2A` | Continuous | 0.18 | Hexagonal grid bubbles `3`, `4`, `5` & leader lines |
| `A-DIM` | `#A52A2A` | Continuous | 0.13 | Linear dimensions (`ARCH_MM` dimstyle, green text) |
| `A-ANNO-TEXT` | ACI 7 | Continuous | 0.25 | Room labels, zone labels, title block |
| `A-BOUNDARY` | `#0000FF` | DASHED | 0.70 | Project scope boundary box |

## 4. Reusable Blocks
- `CHAIR`: Office chair (`580 × 550` mm) facing `+Y` at `rotation = 0°`, inserted 14 times across CCR EKPOR (5), CCR IMPOR (5), and bottom/right stations (4).

## 5. Generated Artifacts
- `layout-ccr-alt1-cover-kolom.dwg` — Native DWG drawing
- `layout-ccr-alt1-cover-kolom.dxf` — Interoperable DXF drawing
- `layout-ccr-alt1-cover-kolom.pdf` — Exported PDF sheet
- `layout-ccr-alt1-cover-kolom.png` — 1800×1800 rendered preview
