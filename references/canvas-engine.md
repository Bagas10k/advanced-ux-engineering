# Canvas & visual editor

## Pilih renderer
DOM/CSS untuk objek sedikit dan kontrol aksesibilitas; SVG untuk diagram/vector yang perlu DOM-level semantics; Canvas 2D (Konva, Fabric) untuk editor banyak objek; PixiJS untuk rendering 2D intensif; Three.js untuk 3D yang memang dibutuhkan; tldraw/Excalidraw untuk whiteboard (cek lisensi dan model integrasi); GrapesJS untuk visual builder. Jangan memakai GPU engine untuk form biasa.

## Model dan sistem koordinat
Document model versioned: entity ID, type, geometry, properties, z-order, parent, assets, constraints. Viewport pan/zoom terpisah dari world coordinates. Transform pointer screen ke world; handle devicePixelRatio, resize, fit-to-view, zoom anchor. Renderer bukan sumber kebenaran domain. Gunakan command model untuk edit/undo/redo; coalesce drag menjadi satu command; redo invalidated oleh edit baru; batas history/memory. Selection/multi-select, marquee, snap guides, alignment, resize handles, layer panel, lock/hide, contextual controls sesuai job. Hindari konflik gesture pan/drag/zoom.

## Persistence & safety
Autosave debounced + explicit save/status, version/conflict handling, recovery, migration, validate imported JSON/SVG/assets; sanitasi konten, batas ukuran dan tipe file, jangan menjalankan script atau menyuntikkan HTML tak tepercaya. Cross-origin images dapat taint canvas; pakai sumber yang berizin/CORS benar. Export png/svg/pdf hanya bila engine/kontrak benar-benar mendukung, uji fidelity dan fonts. Kolaborasi multiuser bukan sekadar websocket; butuh conflict strategy/CRDT/OT sesuai domain, jangan tambahkan jika tidak diminta.

## Accessibility & perf
DOM toolbar/layers/inspector dengan label dan keyboard; alternatif edit posisi via input/menu, text representation bagi konten penting. Virtual/cull offscreen, spatial index jika profil membuktikan, batch drawing, cache static layer seperlunya, lazy load aset, cleanup GPU/listener. Uji zoom ekstrem, high DPI, input keyboard/touch, undo/redo, save/reload, corrupt import, max objects, export, screen reader alternatif.