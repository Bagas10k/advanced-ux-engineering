# Context, mode and scope control

Mode dipilih otomatis dari tugas dan keadaan kode, bukan dari kata kunci semata. Pilih satu mode utama dan tambahkan modifier bila relevan; mode bukan izin memperluas perubahan.
| Mode | Trigger | Deliverable / batas |
|---|---|---|
| Greenfield | UI baru belum ada | Fondasi minimal + flow nyata; pakai convention repo jika ada |
| Brownfield | Perbaikan UI existing | Baseline, diagnosis, perubahan terisolasi, regression check |
| Enhancement | Tambah kemampuan tertentu | Pertahankan kontrak; hanya capability yang diminta |
| Optimization | Performa/friksi terukur | Baseline, bottleneck, delta, jangan redesign tanpa alasan |
| Audit | Review/rekomendasi | Read-only findings, prioritas dan bukti; tidak edit/install |

Contoh: tambah drag dashboard lama = brownfield + enhancement, bukan greenfield. Ganti font = brownfield L1, bukan redesign. UI lambat = optimization, profil sebelum mengganti engine.

## Change levels (ceiling, bukan target)
| Level | Scope | Syarat |
|---|---|---|
| L0 | Audit/read-only | Tidak ada perubahan kode/dependency |
| L1 | Visual/token lokal | Lock layout, behavior, domain, state; cek contrast/reflow |
| L2 | UX/interaction/flow | Acceptance tugas, focus, responsive, error, regresi |
| L3 | Component enhancement | Contract/API compatibility, reusable bila dibutuhkan |
| L4 | Engine/dependency migration | Hard gates, baseline, adapter/PoC bila perlu, rollback, otorisasi |
| L5 | Architecture restructure | Impact map, proposal, migrasi, persetujuan eksplisit |
Naik level hanya jika tujuan tak tercapai dengan level sekarang; bila melampaui scope/otorisasi, jelaskan trade-off sebelum perubahan. Tidak semua penambahan package L4; dependency baru tetap membutuhkan hard gates, dan migrasi engine tidak otomatis diizinkan.

## Context signals
Job utama dan sekunder, user novice/expert, frekuensi, waktu kritis, konsekuensi kesalahan, data typical/peak, perangkat/input, jaringan, locale, brand, design maturity, reuse, budget, release window. Bedakan bukti dari asumsi. Jangan membuat persona atau riset palsu. Bila tidak ada data pengguna, gunakan task walk-through dan laporkan hipotesis.

## Risk tier dan effort
- Rendah: lokal/reversibel, tidak menyentuh kontrak; baca modul relevan, acceptance singkat, uji perubahan.
- Menengah: flow/komponen/shared token; cek consumers, state dan regression, capture before-after jika browser ada.
- Tinggi: data edit massal, transaksi/permission, engine/arsitektur, accessibility-critical; baseline, decision record, test representatif, rollback, approval sesuai scope.
- Kecil bukan berarti abaikan a11y/data safety; besar bukan berarti membuat semua template atau membaca semua modul.