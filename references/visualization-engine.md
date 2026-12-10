# Visualization & map engineering

## Pemetaan job
Trend -> line; comparison -> bar/dot; part-to-whole -> stacked bar/donut jika kategori sedikit; distribution -> histogram/box; correlation -> scatter; intensity -> heatmap; hierarchy -> treemap; flow -> Sankey jika arus nyata; financial OHLC -> candlestick; location/route -> map. Jangan memakai 3D dekoratif yang mendistorsi data atau donut untuk banyak kategori. Tampilkan unit, timeframe, timezone, source/updated state dan scope.

Kandidat: Chart.js untuk grafik umum; Apache ECharts untuk variasi dan interaksi kaya; Recharts/Nivo untuk integrasi React; Plotly untuk kebutuhan scientific; D3 untuk bespoke visualization dengan biaya implementasi lebih tinggi; Leaflet/MapLibre untuk peta. Gunakan library existing terlebih dahulu. Cek tile/provider terms, atribusi, biaya, kuota dan privasi lokasi. Peta bukan wajib jika alamat/list mencukupi.

## Advanced patterns
Cross-filter/brush, zoom, linked highlights, threshold band, drill-down, annotations, comparison period dan tooltip. Gunakan filter model tunggal, debounce network, sync tooltip hanya jika bermakna. Drill-down punya breadcrumb/back. Warna konsisten per seri; gunakan token dan redundant encoding (label, pattern, marker). Nilai null bukan nol; gap sesuai makna. Bar umumnya baseline nol; axis nonzero untuk line bila dibutuhkan dengan label jelas. Tampilkan aggregate/decimation dengan label; jangan menghilangkan spike penting. Hindari dual-axis yang membingungkan.

## Performance, a11y, domain
ResizeObserver terkontrol, dispose chart/listener saat unmount; update series tanpa recreate jika engine mendukung. Downsample/aggregate jika volume tinggi, server-side bila tepat. Alternatif tabel/ringkasan yang bisa diakses, keyboard bila chart interaktif, tooltip bukan satu-satunya sumber informasi. Chart akuntansi memakai data authoritative API, bukan hasil sum float dari tampilan; period filter, posted/draft, currency, missing data dan total konsisten. Test 0, null, negatif, outlier, dataset besar, label panjang, mobile, error, export dan theme switch.