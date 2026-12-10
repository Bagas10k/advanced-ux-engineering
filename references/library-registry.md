# Library registry — candidate catalog

Registry bukan whitelist, rekomendasi instalasi massal, atau daftar versi terbaru. Nama dan homepage adalah titik awal pencarian. Verifikasi package ID, versi, adapter, lisensi core/plugin, pemeliharaan, browser, SSR, security dan API pada dokumentasi resmi saat dipilih. Tidak semua entri telah diverifikasi langsung pada saat penyusunan. Jangan menambah dependency hanya karena tercantum di sini.

| Capability | Kandidat | Cocok untuk / batas keputusan | Rujukan resmi |
|---|---|---|---|
| Data table | TanStack Table | Headless; desain sendiri; virtualization terpisah | https://tanstack.com/table/ |
| Data grid | AG Grid | Enterprise grid; cek Community vs Enterprise per fitur | https://www.ag-grid.com/ |
| Spreadsheet | Handsontable | Edit sel/range/clipboard; cek lisensi produksi | https://handsontable.com/ |
| Data grid | Tabulator | JavaScript grid dengan UI siap pakai | https://tabulator.info/ |
| Data table | DataTables | Tabel administratif; cocok jika stack existing mendukung | https://datatables.net/ |
| Canvas grid | Glide Data Grid | React, rendering canvas; evaluasi aksesibilitas | https://grid.glideapps.com/ |
| Virtualization | TanStack Virtual | Headless list/row/column virtualizer | https://tanstack.com/virtual/ |
| Virtualization | React Virtuoso | React list/grid; cek kebutuhan table | https://virtuoso.dev/ |
| Virtualization | react-window | React windowing sederhana | https://github.com/bvaughn/react-window |
| Dashboard | Gridstack | Drag/resize widget grid | https://gridstackjs.com/ |
| Dashboard | React Grid Layout | React layout widget responsive | https://github.com/react-grid-layout/react-grid-layout |
| Drag/drop | dnd kit | Custom sensors, collision dan sorting; cek adapter/version | https://dndkit.com/ |
| Drag/drop | SortableJS | Reorder list dan antar-list | https://sortablejs.github.io/Sortable/ |
| Drag/drop | FormKit Drag and Drop | Interaksi reorder berbasis data; cek adapter | https://drag-and-drop.formkit.com/ |
| Drag/resize | Interact.js | Pointer interaction, snap/resize | https://interactjs.io/ |
| Transform | Moveable | Freeform resize/rotate/scale/snap | https://daybrush.com/moveable/ |
| Gesture | use-gesture | Gesture hook/adapters | https://use-gesture.netlify.app/ |
| Carousel | Swiper | Slider, effects, touch | https://swiperjs.com/ |
| Carousel | Embla | Custom carousel | https://www.embla-carousel.com/ |
| Carousel | Keen Slider | Slider dan touch | https://keen-slider.io/ |
| Masonry | Masonry | Packing grid; cek kondisi maintenance | https://masonry.desandro.com/ |
| Dynamic grid | Muuri | Sorting/filter/layout animation; cek maintenance | https://muuri.dev/ |
| Dynamic grid | Isotope | Filter dan relayout; cek lisensi penggunaan | https://isotope.metafizzy.co/ |
| Photo layout | React Photo Album | React justified/masonry/columns | https://react-photo-album.com/ |
| Lightbox | PhotoSwipe | Zoom dan gallery fullscreen | https://photoswipe.com/ |
| Motion | Motion | Layout/shared element, gesture, spring | https://motion.dev/ |
| Motion | GSAP | Timeline/scroll animation; cek terms/plugin | https://gsap.com/ |
| Motion | Anime.js | JS/SVG animation | https://animejs.com/ |
| Motion | AutoAnimate | Reflow animasi sederhana | https://auto-animate.formkit.com/ |
| Motion | React Spring | Spring physics untuk UI | https://www.react-spring.dev/ |
| Motion assets | Lottie | Animasi ilustrasi; cek runtime/aset | https://airbnb.io/lottie/ |
| Motion assets | Rive | Interactive illustration/state machine; cek terms | https://rive.app/ |
| Smooth scroll | Lenis | Smooth scroll jika benar dibutuhkan; jangan hijack scroll | https://lenis.darkroom.engineering/ |
| Chart | Apache ECharts | Banyak tipe chart, interaksi | https://echarts.apache.org/ |
| Chart | Chart.js | Grafik umum | https://www.chartjs.org/ |
| Chart | ApexCharts | Grafik bisnis; cek lisensi terkini | https://apexcharts.com/ |
| Chart | Recharts | React composable charts | https://recharts.org/ |
| Chart | Nivo | React visualization | https://nivo.rocks/ |
| Chart | Plotly.js | Scientific/interactive charts | https://plotly.com/javascript/ |
| Visualization | D3 | Bespoke data visualization; implementasi lebih mahal | https://d3js.org/ |
| Map | Leaflet | Peta 2D; cek tiles/attribution | https://leafletjs.com/ |
| Map | MapLibre GL JS | Vector map; cek provider/attribution | https://maplibre.org/ |
| Node editor | React Flow | React interactive node/edge | https://reactflow.dev/ |
| Node editor | Vue Flow | Vue interactive node/edge | https://vueflow.dev/ |
| Node editor | Rete.js | Visual programming | https://retejs.org/ |
| Graph | Cytoscape.js | Graph visualization/analysis | https://js.cytoscape.org/ |
| Diagram | JointJS | Diagram interaktif; cek edisi/plugin | https://www.jointjs.com/ |
| Diagram | Mermaid | Text-to-diagram, bukan visual editor | https://mermaid.js.org/ |
| Graph layout | ELK.js | Layout graph otomatis | https://github.com/kieler/elkjs |
| Graph layout | Dagre | Directed graph layout | https://github.com/dagrejs/dagre |
| Canvas | Konva | Interactive 2D canvas | https://konvajs.org/ |
| Canvas | Fabric.js | Object/image editing | https://fabricjs.com/ |
| Whiteboard | tldraw | Infinite canvas; cek production license | https://tldraw.dev/ |
| Whiteboard | Excalidraw | Sketch/whiteboard | https://excalidraw.com/ |
| Renderer | PixiJS | 2D rendering intensif | https://pixijs.com/ |
| Renderer | Three.js | 3D; bukan komponen UI standar | https://threejs.org/ |
| Visual builder | GrapesJS | Website/template editor | https://grapesjs.com/ |
| Physics | Matter.js | Simulasi fisika 2D; bukan motion UI wajib | https://brm.io/matter-js/ |
| Split pane | Split.js | Panel resize | https://split.js.org/ |
| Split pane | React Resizable Panels | React split panel | https://github.com/bvaughn/react-resizable-panels |
| Docking | Dockview | Dockable workspace; cek adapter | https://dockview.dev/ |
| Docking | FlexLayout | React docking layout | https://github.com/caplin/FlexLayout |
| Positioning | Floating UI | Tooltip/popover/menu placement | https://floating-ui.com/ |
| Headless | Radix UI | Accessible React primitives | https://www.radix-ui.com/ |
| Headless | Base UI | React unstyled components | https://base-ui.com/ |
| Headless | Ark UI | Headless primitives lintas adapter | https://ark-ui.com/ |
| Headless | Headless UI | React/Vue primitives; cek adapter | https://headlessui.com/ |
| Accessibility | React Aria | Accessible interaction primitives React | https://react-spectrum.adobe.com/react-aria/ |
| Form | React Hook Form | React forms | https://react-hook-form.com/ |
| Form | FormKit | Form engine; cek framework | https://formkit.com/ |
| Schema | Zod | Schema validation; tidak menggantikan server | https://zod.dev/ |
| Schema | Valibot | Schema validation | https://valibot.dev/ |
| Input | IMask | Input masks | https://imask.js.org/ |
| Command | cmdk | React command palette | https://cmdk.paco.me/ |
| Command | KBar | React command palette; cek maintenance | https://github.com/timc1/kbar |
| Editor | Tiptap | Rich text; cek fitur premium | https://tiptap.dev/ |
| Editor | Lexical | Rich text framework | https://lexical.dev/ |
| Editor | Quill | Rich text | https://quilljs.com/ |
| Code editor | Monaco | IDE-like code editor | https://microsoft.github.io/monaco-editor/ |
| Code editor | CodeMirror | Modular code editor | https://codemirror.net/ |
| Calendar | FullCalendar | Calendar scheduling; cek premium views | https://fullcalendar.io/ |
| Timeline | vis-timeline | Interactive timeline | https://visjs.github.io/vis-timeline/ |
| Gantt | Frappe Gantt | Project timeline | https://frappe.io/gantt |
| Upload | Uppy | Upload workflow | https://uppy.io/ |
| Upload | FilePond | Upload/preview | https://pqina.nl/filepond/ |
| Image | Cropper.js | Image cropping | https://fengyuanchen.github.io/cropperjs/ |
| Image | Pintura | Image editing; cek lisensi | https://pqina.nl/pintura/ |
| Audio | WaveSurfer.js | Waveform | https://wavesurfer.xyz/ |
| Onboarding | Driver.js | Product tours | https://driverjs.com/ |
| Onboarding | Shepherd.js | Guided tours; cek license | https://shepherdjs.dev/ |
| Feedback | Sonner | Toast; cek adapter | https://sonner.emilkowal.ski/ |
| Feedback | Toastify | Toast; verifikasi package/adapter (nama ambigu) | https://apvarun.github.io/toastify-js/ |
| State machine | XState | Complex interaction state | https://stately.ai/docs |
| Component dev | Storybook | Dev-only component catalog/test | https://storybook.js.org/ |
| Visual testing | Chromatic | Hosted visual testing; approval data/cost | https://www.chromatic.com/ |
| Browser testing | Playwright | E2E, visual evidence; dev dependency | https://playwright.dev/ |
| Accessibility test | axe-core | Automated checks; manual still required | https://github.com/dequelabs/axe-core |

## Native-first capabilities
HTML table/form/dialog, CSS Grid/Flexbox, container queries, scroll snap, sticky, aspect-ratio, CSS transitions, WAAPI, View Transition API, Pointer Events, ResizeObserver, IntersectionObserver, Intl. Check support/fallback on target browsers; native APIs are not automatically accessible or supported in every browser.

## Verified reference anchors during preparation
- TanStack headless table and separate virtualizer: https://tanstack.com/table/latest/docs/overview ; https://tanstack.com/table/latest/docs/framework/react/guide/virtualization
- AG Grid edition-specific modules: https://www.ag-grid.com/react-data-grid/installation/
- Motion layout and reduced motion: https://motion.dev/docs/react-layout-animations ; https://motion.dev/docs/react-accessibility
- Browser view transition feature detection: https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API/Using
- APG grid and keyboard conventions: https://www.w3.org/WAI/ARIA/apg/patterns/grid/ ; https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/

Record evidence at selection time; do not treat a `latest` documentation URL as matching the locked major version.