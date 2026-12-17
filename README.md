# Layout CCR (Alt-1) with Cover Kolom — Monitor-Safe Layout Options

2D architectural CAD floor plan (`skala 1:100`, metric `mm`) drafted using CADCraft MCP.

## Base Layout (`main`)
![Layout CCR (Alt-1) with Cover Kolom](./layout-ccr-alt1-cover-kolom.png)

## 8 Monitor-Safe Layout Options (`feat/layout-options-monitor-safety`)
Dirancang untuk menghilangkan seluruh meja *open-back* agar monitor PC tidak bisa jatuh ke lantai apabila tersenggol atau ambruk (mengacu pada prinsip *back-to-back* & *wall-backed* dari referensi Control Room Bung Tomo).

![Perbandingan 8 Opsi Layout CCR](./options/comparison-all-8-options.png)

| Opsi | File CAD | Konsep Pengaman Monitor | Kapasitas |
| :---: | :--- | :--- | :---: |
| **1** | `options/opsi-1-bung-tomo-back-to-back.dwg` | Back-to-back L-island + dinding kiri & atas (mirip Bung Tomo) | 14 meja + Printer |
| **2** | `options/opsi-2-full-perimeter-wall.dwg` | 100% menempel dinding (4 sisi), tengah full terbuka | 14 meja + Printer |
| **3** | `options/opsi-3-cover-kolom-spine.dwg` | Pulau vertikal back-to-back menempel Cover Kolom + dinding | 15 meja |
| **4** | `options/opsi-4-alt1-backdrop-partition.dwg` | U-console Alt-1 + partisi backdrop penahan T=120 cm | 14 meja |
| **5** | `options/opsi-5-central-core-spine-pod.dwg` | 5 meja menghadap keluar mengelilingi Core Spine (CPU/UPS/kabel) | 14 meja |
| **6** | `options/opsi-6-mission-control-tiered.dwg` | 2 baris menghadap Utara ke TV Wall + partisi penahan T=120 cm | 14 meja |
| **7** | `options/opsi-7-twin-peninsula-kolom.dwg` | 2 semenanjung back-to-back kiri-kanan + meja SPV di Cover Kolom | 14 meja + Credenza |
| **8** | `options/opsi-8-high-capacity-3x2-island.dwg` | Pulau tengah back-to-back 3×2 + perimeter dinding (ekspansi) | 16 meja |

## Documentation
- `ARCHITECTURE.md` — Coordinate system, layers, blocks, clearances, and option specs
- `CHANGELOG.md` — Append-only project history
- `TODO.md` — Next steps after layout selection
