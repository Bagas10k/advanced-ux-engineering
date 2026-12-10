# Adaptive decision — need over novelty

## Decision sequence
1. Define outcome: apa yang harus bisa dilakukan pengguna, dengan usaha dan risiko apa?
2. Identifikasi friction dari evidence (bug, workflow, metrics, screenshot, feedback, kode) dan baseline. Jika hanya preferensi visual, jangan mengarang problem bisnis.
3. Pisahkan must-have (acceptance), should-have (manfaat nyata), could-have (opsional), not-now (tidak relevan/risiko lebih besar). User preference yang eksplisit adalah requirement dalam scope, selama aman.
4. Kandidat paling kecil yang memenuhi kebutuhan: existing/native, headless, specialized, custom; pertimbangkan tidak mengubah apa pun bila tujuan sudah tercapai. Pilih desain, interaksi, engine, motion secara independen.
5. Hard gates: scope, data integrity/security, compatibility, accessibility minimum, license/cost, privacy, user control. Gagal = jangan implementasikan sampai resolved, skor tinggi tidak menghapusnya.
6. Bandingkan manfaat nyata (task success, error reduction, clarity, time, brand fit) vs cost (dependency, bundle, maintenance, learning curve, migration, cognitive load, performance). Untuk keputusan signifikan gunakan decision-matrix; unknown bukan nilai maksimal.
7. Stop bila must-have terpenuhi, tidak ada critical regression, dan optional tidak memberi manfaat yang cukup. Catat rejected enhancements singkat jika relevan.

## Complexity budget
| Tier | Pilih ketika | Contoh |
|---|---|---|
| C0 | Existing/native sudah cukup | HTML table, CSS Grid, instant state |
| C1 | Custom visual dengan interaction umum | headless primitives, CSS transition, simple reorder |
| C2 | Specialized capability nyata | virtual data grid, resize widgets, node editor |
| C3 | Domain-specific behavior unik | custom spatial engine, intensive canvas, timeline editor |
Tier ditetapkan per capability, bukan seluruh aplikasi. C3 tidak lebih baik dari C0. Reuse lebih disukai selama memenuhi kebutuhan, bukan jika menimbulkan hack rapuh. Sebuah produk dapat punya tabel C2 dan tombol C0.

## Anti-overengineering review
Setiap tambahan harus menjawab: siapa yang memakai, masalah apa, evidence apa, alternatif ringan, biaya dan rollback, apa yang terjadi bila dihilangkan. Jika jawaban tidak kuat, defer. Jangan menambah global settings, UI customization, animation engine, theme picker, plugin system, dashboard widget atau abstractions hanya karena skill mendukung. Jangan menghapus requirement agar solusi tampak sederhana. Evaluasi pilihan visual dengan job dan brand, bukan skor novelty.

## Example
Pengguna meminta tabel laporan read-only dengan sort/filter server: tidak perlu spreadsheet, drag columns, cell editing atau virtualizer bila pagination cukup. Bila kemudian meminta input batch seperti Excel dengan range/clipboard dan undo, evaluasi grid engine, tidak memaksakan HTML table dengan ratusan custom handlers.