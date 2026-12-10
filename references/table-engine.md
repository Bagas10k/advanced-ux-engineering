# Table & spreadsheet engineering

## Pilih bentuk berdasarkan job
| Job | Pola | Kandidat |
|---|---|---|
| Membaca data sederhana | Semantic table, responsive overflow | HTML/CSS |
| Cari/filter/sort/visibility/pinning | Headless data table | TanStack Table, Tabulator |
| Edit sel, range, clipboard, fill | Spreadsheet/data grid | Handsontable, AG Grid (cek edisi) |
| Hierarki akun/BOM | Tree table/treegrid | TanStack Table, AG Grid (cek fitur) |
| Analisis multi-dimensi | Group/pivot grid | AG Grid, engine pivot sesuai kebutuhan |
| Ribuan baris terlihat | Virtualized grid | TanStack Virtual + table; Glide Data Grid (React canvas) |
| Bandingkan KPI singkat | Comparison table | Native |

Jangan mengubah tabel menjadi card tanpa menguji kebutuhan perbandingan kolom. Jangan memakai role=grid untuk tabel statis. Jangan membuat spreadsheet jika pengguna hanya membutuhkan beberapa input row.

## Desain advanced
- Density comfortable/compact sesuai frekuensi kerja; heading jelas, angka tabular rata kanan, teks rata kiri, format mata uang/tanggal locale; header sticky dan kolom identitas pinned jika membantu. Grup header, subtotal, footer total, column visibility/reorder/resize hanya jika ada kebutuhan nyata. Zebra/line separator ringan; token semantik untuk selected/hover/error.
- Toolbar: query, filter chips aktif, sort indicator, reset, hasil count yang benar, export scope eksplisit. Bulk action muncul saat selection. Sel action tidak mengganggu navigasi; jangan menjadikan seluruh row clickable tanpa alternatif keyboard.
- Mobile: prioritized columns + detail drawer, atau scroll horizontal yang jelas bila perbandingan penting; pertahankan heading/label dan akses semua informasi. Jangan menyembunyikan data finansial penting.
- Inline edit: mode view/edit eksplisit, focus dan cancel/commit, validation per sel, dirty marker, undo bila aman, konflik versi dan kegagalan network. Clipboard paste divalidasi per sel/baris, sanitasi, preview dan transaksi batch bila domain perlu.

## State/data contract
Stable row ID dari server, bukan index. Query = sort/filter/page/search/column state; pisahkan state preference (order, width, density) dari query data. Untuk server-side filtering/sort/page, API mengembalikan data dan metadata konsisten; batalkan atau abaikan respons usang. Selection lintas halaman harus eksplisit (selected IDs atau query scope dengan exclusions); backend recheck permission. Total keseluruhan dihitung server berdasarkan scope, bukan menjumlahkan halaman saat ini. Gunakan server pagination atau cursor yang stabil untuk data besar; keyset jika tepat, offset jika perlu jump page. Jangan mencampur sort/filter client hanya pada satu page dengan label seluruh dataset.

## ERP/akuntansi
Frontend hanya formatting/display; nilai moneter pakai representasi presisi domain dari API (decimal string atau minor units sesuai kontrak), jangan hitung saldo ledger dengan float JS. Periode, cutoff, mata uang, debit/kredit, saldo dan export harus konsisten. Posting jurnal, period lock, audit trail dan balancing diverifikasi server; editing grid bukan izin mengubah jurnal posted. Export server-side untuk data besar dan scope izin; lindungi CSV dari formula injection sesuai kebijakan ekspor.

## Optimasi/acceptance
TanStack Table tidak otomatis melakukan virtualization; pilih virtualizer bila profiling butuh, uji overscan, variable height, sticky/pinned intersection, scroll restore, row recycling dan fokus. Hindari render ulang semua row saat satu sel berubah. Test empty, 1 row, typical, worst-case, query race, sort/filter, page, selection, edit fail, invalid input, export, keyboard navigation. Data grid interaktif mengikuti APG grid; native table memakai th/scope/caption bila relevan. Uji screen reader khusus virtual/canvas; sediakan alternatif bila perlu.