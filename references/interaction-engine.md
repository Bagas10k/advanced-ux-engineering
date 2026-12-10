# Interaction engineering — drag, resize, gesture

## Pattern → kandidat
| Pola | Kandidat |
|---|---|
| Reorder list, Kanban | SortableJS, dnd kit (adapter sesuai stack), FormKit DnD |
| Dashboard grid & resize | Gridstack, React Grid Layout |
| Freeform drag/rotate/resize/snap | Moveable, Interact.js |
| Carousel/swipe/coverflow | Native scroll snap, Embla, Swiper, Keen Slider |
| Gesture kompleks | Native Pointer Events, use-gesture (adapter sesuai stack) |
| Resizable pane | CSS/native pointer handling, Split.js, React Resizable Panels |

## State machine
Idle → candidate (pointer down/keyboard pick) → active (threshold terpenuhi) → preview/drop target → commit atau cancel → settle. Simpan ID, original position, target, bounds, input modality, operation ID. Drag preview ephemeral; commit state hanya pada drop valid. Escape/pointercancel/lostpointercapture/route change mengembalikan state dan membersihkan listener/scroll lock. Jangan simpan setiap pointer move ke server. Gunakan transform/RAF atau API engine; final posisi dari state/layout model.

## Advanced behavior
Handle terlihat dan hit area cukup; activation threshold/delay mencegah drag tak sengaja; drag jangan membajak scroll mobile. Gunakan pointer capture jika sesuai; touch-action hanya pada area yang perlu, jangan nonaktifkan zoom global. Hit testing, collision strategy, snap grid/guides, bounds, min/max size, auto-scroll, placeholder, drag overlay, drop indicator, nested targets, multi-select bila benar-benar diperlukan. Hindari layout shift ketika drag ghost keluar dari flow. Gunakan satu pemilik transform; wrap elemen jika motion dan drag masing-masing perlu transform.

Keyboard: menyediakan move up/down/left/right atau pick/drop dengan cancel, pengumuman status, focus restore; untuk kanban sediakan menu Move to column. Resize dengan kontrol keyboard/angka. Carousel: previous/next, label, posisi, fokus slide tersembunyi, jangan autoplay default; jika autoplay ada kontrol pause dan hormati reduced motion. Hindari konflik horizontal swipe dengan browser gesture.

## Persistence dan safety
Commit urutan melalui stable IDs, validate unique IDs/bounds/izin server, gunakan revision untuk konflik. Optimistic update hanya reversibel; rollback dan pesan error. Reorder visual tidak boleh dianggap permission atau mengubah urutan akuntansi yang sah tanpa business rule. Test invalid target, cancel, drop di luar, nested scroll, touch, keyboard, reduced motion, reload, network fail, simultaneous updates.