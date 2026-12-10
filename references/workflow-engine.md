# Workflow, node & graph engineering

Kandidat: Mermaid untuk diagram tekstual read-only, React Flow/Vue Flow untuk editor node, Rete.js untuk visual programming, Cytoscape.js untuk graph analysis, JointJS untuk diagram interaktif, ELK.js/Dagre untuk layout otomatis jika sesuai. Jangan membuat graph editor untuk sekadar menunjukkan urutan SOP yang bisa dibaca sebagai list.

## Contract
Nodes: stable ID, type, versioned config, ports with direction/data type, position; edges: stable ID, source/target ports; graph metadata; viewport separate. Domain validation terpisah dari renderer. Aturan duplicate edges, allowed types, cycle (DAG hanya jika domain butuh), cardinality, orphan nodes, reachability, invalid config. Draft vs publish, schema migration, server permission. Posisi visual bukan urutan eksekusi; runtime workflow server-side harus memiliki idempotency, audit, retry policy, error handling sesuai kebutuhan. Jangan otomatis mengeksekusi graph hanya karena user menggambar edge.

## Advanced UX
Pan/zoom, minimap bila graph besar, fit-to-view, selection, snap, auto-layout opt-in, edge routing, collapse groups, search node, port hints dan valid/invalid drop feedback, keyboard move/connect via form/menu. Inspector terpisah, error list mengarah ke node, status execution read-only, preserve focus dan viewport. Auto-layout jangan merusak posisi manual tanpa persetujuan; preview atau undo. Jika read-only, buat text outline/detail list.

## Uji
Node/edge create/delete, invalid connection, cycle sesuai policy, disconnect, undo, cancel, import malformed, save/reload, layout resize, graph besar, keyboard, touch, permission failure. Batasi render update ke node relevan, memoize/virtualize bila engine mendukung, profile edge/label cost, cleanup subscriptions. Sanitasi label/config, jangan menjalankan kode dari imported graph.