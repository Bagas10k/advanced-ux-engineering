# Workspace & customizable dashboard

## Pilihan
Static dashboard/bento: CSS Grid. Grid dashboard drag/resize: Gridstack atau React Grid Layout. Split view: Split.js atau React Resizable Panels. Dockable workspace/tab groups: Dockview, FlexLayout (cek framework). Floating windows: Moveable/Interact.js hanya jika free positioning perlu; hindari desktop metaphor di mobile.

## Contract
Widget registry: ID/type, min/max width/height, allowed roles, capability flags, component factory, data scope, default layout. Layout schema versioned: widgetId, x/y/w/h atau dock tree, breakpoint/profile, order, collapsed, user preference revision. Keep widget data/state separate. Server permission selalu otoritatif, sembunyikan widget tanpa izin dan abaikan preference ilegal. Jangan menyimpan token auth, query sensitif atau payload data bisnis di preference.

## Advanced UX
Mode edit layout eksplisit; drag handles, ghost placeholder, collision policy (push/compact/swap), min/max, snap, resize handles, add/remove widget, reset ke default dengan konfirmasi bila hilang konfigurasi. Save/cancel atau autosave dengan status jelas. Keyboard Move/Resize via menu dan kontrol. Mobile: stack ordered widgets, bukan memaksa grid desktop kecil; gunakan layout per breakpoint, jangan menimpa preference desktop akibat viewport resize. Widget error terisolasi, skeleton/empty per widget, panel resize tidak memicu request tiap pixel. Lazy mount widget berat, central query/cache untuk data scope sama, jangan subscribe duplikat.

## Persistence
Prefer server profile untuk cross-device, local storage hanya non-sensitive bila sesuai; debounce save, schema validation/migration, conflict revision, fallback default jika rusak. Jangan menyimpan state tiap pointermove. Beri cara reset dan restore. Test add/remove, overlap, min/max, drag cancel, mobile, reload, role changed, invalid layout, network error, concurrent save, keyboard.