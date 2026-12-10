# Decision matrix — library intelligence

## Hard gates (gagal satu = eliminasi sampai terselesaikan)
- Kesesuaian runtime, framework/version, browser, SSR/hydration, build target, platform dan dependency policy.
- Semua must-have dapat diimplementasi tanpa fork rapuh; proof of concept jika belum jelas.
- Lisensi core, plugin dan fitur yang dipakai sah untuk deployment yang dituju; biaya/komersial disetujui. Jangan mengasumsikan edisi gratis mencakup fitur enterprise.
- Tidak ada kerentanan relevan yang belum ditangani berdasarkan audit/advisory yang tersedia; sumber paket resmi, integritas lockfile. Hindari install script yang tak dipercaya. Jangan menjalankan perbaikan audit paksa.
- Accessibility dan security minimum dapat dipenuhi; tidak memindahkan otorisasi ke client atau mewajibkan pengiriman data sensitif ke pihak ketiga.

## Kandidat
A: reuse/native; B: headless; C: specialized/full UI engine; D: custom implementation. Kandidat yang jelas tidak relevan cukup dicatat gugur. Bandingkan minimal dua pendekatan yang layak untuk keputusan signifikan. Untuk fitur sederhana, gunakan native tanpa scoring panjang.

## Skor berbobot (0–5 per kriteria)
| Kriteria | Bobot |
|---|---:|
| Functional fit & completeness | 25 |
| Integrasi dan maintainability | 20 |
| Performance & bundle delta | 15 |
| Visual control & token integration | 15 |
| Accessibility & input modality | 15 |
| Lisensi/biaya jangka panjang dan kesehatan ekosistem | 10 |

Skor = sum(bobot * rating / 5), maksimum 100. Rating 0 = gagal/tidak mendukung, 1 = sangat sulit, 2 = banyak kompromi, 3 = cukup, 4 = baik, 5 = terbukti sangat baik. Unknown tidak boleh dianggap 5: tandai `U`, cari bukti; jika belum bisa, nyatakan hasil provisional, bukan ranking final. Gunakan dokumentasi resmi, lockfile, test, build measurement, demo lokal bila ada. Sesuaikan bobot bila tugas mengharuskan; catat alasan sebelum menilai.

Prefer skor >= 75 sebagai default, bukan aturan kelulusan universal. Bila selisih <= 5, pilih opsi dengan dependency baru, API surface, dan biaya migrasi paling kecil selama hard gates lulus. Jika tidak ada yang lolos, persempit scope atau lakukan spike reversibel; jangan memaksakan kandidat. Contoh: tabel HTML 82 vs data grid 80 untuk laporan read-only -> HTML. Untuk spreadsheet editable, native mungkin gagal must-have clipboard/range selection -> pertimbangkan engine.

## Cara memverifikasi
1. Identifikasi package manager dan versi yang dikunci. Cek `package.json`/lockfile, import existing, serta dokumentasi resmi versi terkait. Jangan mencampur contoh API major yang berbeda.
2. Cek peer dependencies, module format, SSR/client-only, tree-shaking, browser targets, adapter framework, lisensi dan fitur berbayar.
3. Cek advisory, release/repo resmi, docs dan issue yang relevan; jangan menilai kesehatan hanya dari bintang/umur release.
4. Jika berwenang, buat spike minimal di branch/lokasi sesuai repo; ukur build dan flow aktual. Tidak ada browser? catat keterbatasan dan jangan klaim benchmark.
5. Pakai package manager repo, pertahankan lockfile, jangan ganti package manager atau upgrade dependency tak terkait. Jangan install lewat URL/script acak.
6. Catat decision, versi terpilih dan tanggal cek, sumber, bundle delta, risiko, fallback serta strategi migrasi. Registry diperbarui berdasarkan bukti, bukan tebakan.

## V2 proportionality and uncertainty
Before scoring, confirm a real capability gap and that user scope permits it. No scoring ceremony for small native edits. Must-have capability is a hard gate; optional features beyond need receive no extra fit score. Compare incremental cost against installed engine, not only full package size. Include migration/regression cost for existing projects, user learning and maintenance. If unknown rating has material impact, provide range or mark provisional, never coerce unknown to zero/five to justify a preference. The score is engineering aid, not a claim of objectively best library. Reuse wins only when it actually fulfills requirements. Do not install for evaluation unless authorized; documentation/isolated spike can be enough. Recheck official docs at time of implementation.