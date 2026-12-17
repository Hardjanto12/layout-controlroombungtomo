# Layout CCR (Alt-1) with Cover Kolom — 14 Monitor-Safe Layout Options (IPS IMPOR & IPS EKSPOR)

2D architectural CAD floor plan (`skala 1:100`, metric `mm`) drafted using CADCraft MCP.

## Base Layout (`main`)
![Layout CCR (Alt-1) with Cover Kolom](./layout-ccr-alt1-cover-kolom.png)

## 14 Monitor-Safe Layout Options (`feat/layout-options-monitor-safety`)
Dirancang untuk menghilangkan seluruh meja *open-back* agar monitor PC tidak bisa jatuh ke lantai apabila tersenggol atau ambruk (mengacu pada prinsip *back-to-back* & *wall-backed* dari referensi Control Room Bung Tomo).

### Ultra-HD Comparison Sheets
- **All 14 Options (`10360 × 6240 px`)**: [`options/comparison-all-14-options.png`](./options/comparison-all-14-options.png)
- **Batch 1 — Options 1–8 (`9900 × 4980 px`)**: [`options/comparison-all-8-options.png`](./options/comparison-all-8-options.png)
- **Batch 2 — Options 9–14 (`7440 × 4980 px`)**: [`options/comparison-opsi-9-to-14.png`](./options/comparison-opsi-9-to-14.png)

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
| **9** | `options/opsi-9-unified-ips-hub.dwg` | IPS EKSPOR (5) + IPS IMPOR (5) menyatu back-to-back di tengah | 14 meja + Printer/Credenza |
| **10** | `options/opsi-10-column-wrapped-desk.dwg` | 3 sisi Cover Kolom dijadikan konsol + perimeter dinding | 14 meja + Printer |
| **11** | `options/opsi-11-v-wing-chevron.dwg` | Konsol V-Wing / Chevron 25° + partisi V-Backdrop T=120 cm | 14 meja |
| **12** | `options/opsi-12-split-zone-l-booth.dwg` | Booth L untuk IPS IMPOR terpisah partisi zona dari Support | 14 meja + Printer |
| **13** | `options/opsi-13-perimeter-briefing-table.dwg` | 100% perimeter dinding + Meja Briefing Shift di tengah | 14 meja + Briefing |
| **14** | `options/opsi-14-west-videowall-vertical.dwg` | Baris vertikal IPS IMPOR hadap Barat ke Video Wall 4,1 m + partisi | 14 meja + Printer |

## Documentation
- `ARCHITECTURE.md` — Coordinate system, layers, blocks, clearances, and option specs
- `CHANGELOG.md` — Append-only project history
- `TODO.md` — Next steps after layout selection
