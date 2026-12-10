# Layout, grid & photo composition

## Pattern catalog
- Uniform grid: kartu seragam, katalog dengan perbandingan; CSS Grid auto-fit/minmax dan ratio stabil.
- Bento grid: editorial/dashboard ringkas, beberapa focal card dengan span berbeda. Gunakan CSS Grid dan container queries bila cocok; tidak perlu engine drag jika statis.
- Masonry: tinggi gambar bervariasi, galeri inspirasi; CSS native hanya jika browser target mendukung dengan fallback, atau Masonry/Muuri/React Photo Album sesuai kebutuhan. Jangan pakai untuk data tabular berurutan penting.
- Justified rows: foto dengan aspect ratio beragam namun tinggi baris seragam, pertahankan crop policy; React Photo Album atau algoritme teruji.
- Staggered/editorial: ritme visual dengan focal point dan whitespace; jaga urutan baca DOM, hindari overlap teks.
- Gallery/detail: thumbnail grid + lightbox (PhotoSwipe), zoom, swipe, counter, close, prev/next, focus restore.
- Dynamic/filterable: Muuri/Isotope jika filtering/reorder perlu relayout dinamis; animasikan perpindahan, jangan dua engine menulis transform yang sama.

## Engineering
Gunakan grid/flow native sebelum library. Definisikan min/max item width, spacing token, layout breakpoint berdasarkan container, ratio, crop focal point, dan urutan baca. Jangan mengasumsikan semua foto rasio sama. Reserve space via width/height/aspect-ratio untuk mencegah layout shift; gunakan srcset/sizes sesuai ukuran, lazy-load gambar di bawah fold, prioritize hanya aset LCP yang benar. Jangan mengubah urutan visual jika merusak tab order atau urutan baca. Gambar informatif butuh alt sesuai konteks; dekoratif alt kosong. Fallback gambar gagal tanpa menggeser layout. Lightbox tidak memerlukan data resolusi penuh sampai dibutuhkan.

## Uji
Portrait, landscape, square, gambar sangat panjang, teks panjang, 1/2/banyak item, resize, filter, orientation, gagal load, keyboard, zoom 200%, reduced motion. Uji reflow tanpa flicker saat gambar masuk; pastikan scroll/focus tidak melompat. Untuk bento, jangan menjadikan semua card berukuran besar/berwarna mencolok; hierarchy berdasarkan job.