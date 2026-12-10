# Advanced UI/UX Engineering System V2.0 — Adaptive Intelligence
Paket skill Markdown modular berbahasa Indonesia untuk coding agent. Pengembangan dari V1.0, mencakup seluruh siklus UX/UI web: discovery, flow, IA, visual design, layout, theme, motion, interaction, data, workspace, component, responsive, accessibility, performance, library selection, safe migration dan quality gates. Prinsip: capability advanced tersedia, bukan diwajibkan. Pilih solusi paling sederhana yang memenuhi seluruh kebutuhan.

## Instalasi
Salin folder `advanced-ux-engineering/` lengkap ke direktori skill agent yang mendukung format SKILL.md. Ganti versi lama dengan versi ini setelah menyimpan backup jika diperlukan; jangan mengaktifkan dua skill dengan nama sama sekaligus. Lokasi discovery bergantung agent. Jika agent tidak mendukung discovery otomatis, arahkan untuk membaca SKILL.md dan referensi relatif sesuai routing. Jangan letakkan di public web root atau production bundle. Tidak ada npm install, script runtime, atau perubahan aplikasi otomatis dari paket ini.

## Pemakaian
> Gunakan skill advanced-ux-engineering. Deteksi mode kerja secara otomatis, audit konteks repo, pilih pendekatan sesuai kebutuhan dan batas perubahan. Jangan menambah library, fitur, dekorasi atau animasi tanpa alasan. Jaga fungsi existing, design token, data, aksesibilitas dan performa. Validasi hasil dan laporkan apa yang benar-benar diuji.

Contoh: `Ubah palet dashboard ini tanpa mengubah layout dan behavior` → Brownfield L1. `Buat dashboard widget yang bisa disusun ulang` → Enhancement dengan engine hanya jika perlu. `Audit UX saja` → read-only. `Bangun aplikasi baru` → Greenfield. Agent membaca modul relevan, bukan seluruh paket.

## Peta paket
- SKILL.md: aturan inti, router dan execution protocol.
- references/: 27 modul teknik/keputusan, termasuk registry kandidat library yang diwarisi dari V1.
- templates/: kontrak UX, keputusan, profil visual/motion, validasi; opsional menurut risiko.
- evaluations/scenarios.md: skenario pengujian kepatuhan agent, belum dieksekusi.
- CHANGELOG.md: perubahan dari V1.

## Batasan
Skill adalah instruksi, bukan engine yang dieksekusi otomatis, bukan jaminan hasil desain, dan belum diuji di repo/runtimes coding agent nyata. Fokus web; platform native perlu adapter dan praktik platform masing-masing. Registry bukan daftar versi/lisensi terbaru; verifikasi official docs saat dipilih. Durasi dan skor adalah titik awal keputusan, bukan standar universal. Tidak semua aspek perlu digunakan pada setiap tugas. User/repo tetap sumber otorisasi untuk perubahan, biaya, dan deploy.
## Public edition

Edisi publik mempertahankan versi 2.0 dan panduan teknis; contoh personal digeneralisasi. Skill pendamping eksternal opsional berikut tidak dibundel: `ambient-sonification-flow`, `design-token-system`, `figcraft-ui-routing`, `ui-build-standard`. Gunakan hanya jika tersedia dan sesuai kebutuhan; alur inti tetap dapat digunakan tanpa paket tersebut.

Tidak ada lisensi yang disertakan atau ditetapkan dalam edisi ini.
