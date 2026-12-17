# Changelog

All notable changes to the **Layout CCR (Alt-1) with Cover Kolom** CAD project are recorded here.

## [1.3.0] - 2026-12-17 (branch `feat/layout-options-monitor-safety`)
### Added
- Drafted 6 new **Open-Plan / Freestanding** CAD layout options (`options/opsi-15-*` through `options/opsi-20-*`, each exported as `.dwg`, `.dxf`, and `2400×2400 px` `.png`) without modifying any existing Options 1–14, bringing the total to **20 options**:
  - Opsi 15: 3-Tier Open Mission Control (Semua Hadap Utara)
  - Opsi 16: Curved ATC Amphitheater (Terbuka Hadap Utara)
  - Opsi 17: Supervisor-Centric Command Arena (Terbuka)
  - Opsi 18: Diagonal Echelon Rows (Miring 25 Derajat)
  - Opsi 19: Face-to-Face Open Courtyard Pods
  - Opsi 20: Pentagon 360-deg Roundtable Island (Terbuka)
- Generated Ultra-HD comparison sheets: `options/comparison-opsi-15-to-20.png` (`7440×4980 px`) and `options/comparison-all-20-options.png` (`10360×8300 px`).
- Updated `README.md` and `ARCHITECTURE.md` to document both Monitor-Safe (Opsi 1–14) and Open-Plan (Opsi 15–20) option sets.

## [1.2.0] - 2026-12-17 (branch `feat/layout-options-monitor-safety`)
### Added
- Drafted 6 additional monitor-safe CAD layout options (`options/opsi-9-*` through `options/opsi-14-*`, each exported as `.dwg`, `.dxf`, and `2400×2400 px` `.png`), bringing the total to **14 options**:
  - Opsi 9: Unified IPS Hub (IPS EKSPOR 5 + IPS IMPOR 5 Back-to-Back)
  - Opsi 10: Column-Wrapped Command Desk (3 Sisi Cover Kolom)
  - Opsi 11: V-Wing Chevron Console + Partisi V (120cm)
  - Opsi 12: Split-Zone L-Booth (IPS & Support Terpisah Partisi)
  - Opsi 13: Perimeter + Meja Briefing Shift di Tengah
  - Opsi 14: West Video-Wall Orientation (IPS IMPOR Vertikal Hadap Barat 4.1m TV Wall)
- Generated Ultra-HD comparison sheets: `options/comparison-opsi-9-to-14.png` (`7440×4980 px`) and `options/comparison-all-14-options.png` (`10360×6240 px`).
- Updated `README.md` and `ARCHITECTURE.md` with all 14 layout options.

## [1.1.2] - 2026-12-17 (branch `feat/layout-options-monitor-safety`)
### Changed
- Re-rendered all 8 layout option previews (`options/opsi-1-*.png` through `options/opsi-8-*.png`) at native `2400×2400 px` and regenerated `options/comparison-all-8-options.png` at Ultra-HD `9900×4980 px` (1:1 without downscaling) for crisp zoom inspection.

## [1.1.1] - 2026-12-17 (branch `feat/layout-options-monitor-safety`)
### Changed
- Renamed all `CCR IMPOR` and `CCR EKPOR` / `CCR EKSPOR` labels to `IPS IMPOR` and `IPS EKSPOR` across the base drawing (`layout-ccr-alt1-cover-kolom.{dwg,dxf,pdf,png}`), all 8 redesign options (`options/opsi-1-*` through `options/opsi-8-*`), `options/comparison-all-8-options.png`, and project documentation.

## [1.1.0] - 2026-12-17 (branch `feat/layout-options-monitor-safety`)
### Added
- Created branch `feat/layout-options-monitor-safety` from `main` before introducing layout redesigns.
- Added architectural layers `A-PARTITION` (monitor-backing spines/backdrops) and `A-EQUIP` (TV Wall, printer, credenza zones).
- Drafted 8 distinct, 100% monitor-safe CAD layout options (`options/opsi-1-*` through `options/opsi-8-*`, each exported as `.dwg`, `.dxf`, and `.png`) eliminating open-back monitor fall risk:
  - Opsi 1: Bung Tomo L-Island (Back-to-Back)
  - Opsi 2: Full Perimeter Wall-Backed (100% Dinding)
  - Opsi 3: Cover-Kolom Spine Island (Back-to-Back)
  - Opsi 4: Alt-1 U-Console + Partisi Backdrop 120cm
  - Opsi 5: Central Core-Spine Pod (U-Terbalik)
  - Opsi 6: Mission Control (Tiered + Video Wall)
  - Opsi 7: Twin Peninsula + Supervisor Kolom
  - Opsi 8: High-Capacity 3x2 Island + Perimeter (16 Meja)
- Generated `options/comparison-all-8-options.png` 4×2 side-by-side visual comparison grid.
- Updated `README.md`, `ARCHITECTURE.md`, and `TODO.md` with option specs and selection checklist.

## [1.0.0] - 2026-12-17
### Added
- Created metric CAD floor plan via CADCraft MCP matching reference layout `Layout CCR (Alt- 1) with Cover Kolom (skala 1:100)`.
- Configured 15 architectural CAD layers (`A-WALL`, `A-WALL-HATCH`, `A-COLS`, `A-COLS-COVER`, `A-DOOR`, `A-DOOR-SWING`, `A-FURN-CCR`, `A-FURN-ALT`, `A-CHAIR-SEAT`, `A-CHAIR-BACK`, `A-ELEC`, `A-GRID`, `A-DIM`, `A-ANNO-TEXT`, `A-BOUNDARY`) and `ARCH_MM` dimension style.
- Drafted 150 mm walls with `ANSI31` hatch, structural columns with `AR-CONC` hatch, Cover Kolom with `AR-SAND` hatch, and 3 single-swing 900 mm doors.
- Created reusable `CHAIR` block and placed 14 desks + 14 chairs (5 CCR EKPOR, 5 U-console CCR IMPOR, 3 bottom desks, 1 right desk) plus wall electrical/data symbols.
- Added hexagonal grid axes (`3`, `4`, `5`), linear dimensions (`6000`, `3000`, `3300`, `3000`, `6450`), blue dashed boundary box, and title block.
- Exported `layout-ccr-alt1-cover-kolom.dwg`, `layout-ccr-alt1-cover-kolom.dxf`, `layout-ccr-alt1-cover-kolom.pdf`, and `layout-ccr-alt1-cover-kolom.png`.
- Added `ARCHITECTURE.md`, `CHANGELOG.md`, `TODO.md`, `README.md`, and `.gitignore`.
- Initialized Git repository on branch `main`.
