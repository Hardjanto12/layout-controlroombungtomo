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
| `A-FURN-CCR` | `#8B3A3A` | Continuous | 0.25 | IPS EKSPOR (5 desks) & IPS IMPOR (5 U-console / island desks) |
| `A-FURN-ALT` | `#CC00CC` | Continuous | 0.25 | Bottom (3 desks) & right-side (1 desk) workstations |
| `A-CHAIR-SEAT` | `#008B9E` | Continuous | 0.25 | Office chair seats (inside `CHAIR` block) |
| `A-CHAIR-BACK` | `#CC6622` | Continuous | 0.35 | Office chair curved backrests (inside `CHAIR` block) |
| `A-ELEC` | ACI 7 | Continuous | 0.18 | Wall outlet/data symbols |
| `A-GRID` | `#A52A2A` | Continuous | 0.18 | Hexagonal grid bubbles `3`, `4`, `5` & leader lines |
| `A-DIM` | `#A52A2A` | Continuous | 0.13 | Linear dimensions (`ARCH_MM` dimstyle, green text) |
| `A-ANNO-TEXT` | ACI 7 | Continuous | 0.25 | Room labels, zone labels, title block |
| `A-BOUNDARY` | `#0000FF` | DASHED | 0.70 | Project scope boundary box |
| `A-PARTITION` | `#1F4E79` | Continuous | 0.35 | Protective monitor-backing partitions, spines, and core boxes |
| `A-EQUIP` | `#0066CC` | Continuous | 0.25 | TV Wall, printer stations, credenza/storage zones |

## 4. Reusable Blocks
- `CHAIR`: Office chair (`580 × 550` mm) facing `+Y` at `rotation = 0°`, inserted across all IPS EKSPOR, IPS IMPOR, and Support/Alt stations.

## 5. Monitor-Safe Redesign Options (`options/`)
All 14 options on branch `feat/layout-options-monitor-safety` eliminate open-back freestanding monitors while respecting the `150 mm` walls, `1050 × 1050 mm` Cover Kolom, and all 3 `900 mm` inward/outward door swing arcs:
1. `opsi-1-bung-tomo-back-to-back` — Back-to-back L-island anchored to left wall (4+4 island + 1 L-wing + printer) + 5 top wall desks.
2. `opsi-2-full-perimeter-wall` — 100% perimeter wall-backed (5 top, 4 left, 3 bottom, 2 right + corner printer); open center circulation.
3. `opsi-3-cover-kolom-spine` — Vertical back-to-back island anchored to Cover Kolom south face (3 west + 2 east + 1 spare/printer) + perimeter desks.
4. `opsi-4-alt1-backdrop-partition` — Preserves Alt-1 curved U-console with a `120 mm` thick, `1200 mm` high rear protective backdrop partition.
5. `opsi-5-central-core-spine-pod` — Outward-facing 5-desk pod wrapping a `2400 × 350 mm` Core Spine (CPU/UPS/cable enclosure) + perimeter desks.
6. `opsi-6-mission-control-tiered` — North-facing Mission Control rows toward north TV Wall (IMPORT/EXPORT) with a `120 mm` protective front partition behind IPS IMPOR.
7. `opsi-7-twin-peninsula-kolom` — Dual symmetric `2400 mm` back-to-back peninsulas (`1050 mm` central aisle) + Supervisor desk backed onto Cover Kolom + south credenza/printer zone.
8. `opsi-8-high-capacity-3x2-island` — High-capacity 16-desk layout (5 top + 6 center 3×2 back-to-back island + 5 perimeter) with full 360° circulation (`1125 mm` side aisles).
9. `opsi-9-unified-ips-hub` — Unified IPS EKSPOR (5) + IPS IMPOR (5) back-to-back central island (`5 × 960 mm`), with 4 Support/Alt desks + printer on the north wall and credenza on the south wall.
10. `opsi-10-column-wrapped-desk` — Wraps 3 faces (West, South, East) of the Cover Kolom as IPS IMPOR desks + 2 east-wall desks + perimeter Support/Alt desks.
11. `opsi-11-v-wing-chevron` — Symmetrical 25° Gull-Wing / V-Chevron console facing north TV Wall with continuous `120 mm` V-backdrop partition (`T=120 cm`).
12. `opsi-12-split-zone-l-booth` — Acoustically separated L-booth for IPS IMPOR (2 west wall + 3 south-facing against a `120 mm` zone divider partition) isolating Support/Alt circulation in the south-east zone.
13. `opsi-13-perimeter-briefing-table` — 100% perimeter wall-backed workstations + central rounded `1400 × 900 mm` Shift Handover / Briefing Table with 4 chairs.
14. `opsi-14-west-videowall-vertical` — Rotated west-facing orientation utilizing the unobstructed `4.4 m` left wall for a `4.1 m` Video Wall, with 5 vertical IPS IMPOR desks backed by a `120 mm` partition and a `1650 mm` central corridor.

### Open-Plan / Freestanding Options (No Rear Monitor-Backing Constraint — `opsi-15` to `opsi-20`)
15. `opsi-15-open-3tier-mission-control` — 3 open north-facing tiers so all 14 operators (IPS EKSPOR, IPS IMPOR, Support/Alt) face the north TV Wall with unobstructed sightlines.
16. `opsi-16-curved-atc-amphitheater` — 5-desk curved ATC amphitheater (0°–40°) facing north TV Wall without rear partitions.
17. `opsi-17-supervisor-command-arena` — Wide freestanding horseshoe arena for IPS IMPOR with a central Supervisor / SPV command desk overlooking all 10 IPS screens.
18. `opsi-18-diagonal-echelon-rows` — 2 parallel diagonal banks (2+3 desks rotated 25° CCW) reducing glare and enabling fast diagonal circulation.
19. `opsi-19-face-to-face-courtyard` — 2 open IPS IMPOR rows (2 north + 3 south) facing each other across a `950 mm` central collaboration courtyard.
20. `opsi-20-pentagon-roundtable-island` — Regular 5-sided pentagon console ring around a circular `Power / LAN Floor Hub` for 360° team collaboration.

## 6. Generated Artifacts
- Base (`main`): `layout-ccr-alt1-cover-kolom.{dwg,dxf,pdf,png}`
- Options (`options/`): `opsi-1-*` through `opsi-20-*` (`.dwg`, `.dxf`, `2400×2400 .png`)
- Ultra-HD Comparison Sheets: `comparison-all-8-options.png` (`9900×4980`), `comparison-opsi-9-to-14.png` (`7440×4980`), `comparison-opsi-15-to-20.png` (`7440×4980`), `comparison-all-14-options.png` (`10360×6240`), `comparison-all-20-options.png` (`10360×8300`)
