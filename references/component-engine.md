# Component, form, overlay, editor and media engineering

| Capability | Native/reuse | Kandidat advanced |
|---|---|---|
| Accessible primitives | button/dialog/select | Radix UI, Base UI, Ark UI, React Aria, Headless UI |
| Positioning | CSS, Popover API (support check) | Floating UI |
| Form | native controls/validation | React Hook Form, FormKit, Zod/Valibot untuk schema bila sesuai |
| Mask/format | Intl, inputmode | IMask |
| Command/search | input+list | cmdk, KBar (cek stack) |
| Rich text | textarea | Tiptap, Lexical, Quill |
| Code | textarea/pre | CodeMirror, Monaco |
| Calendar/timeline | list, CSS Grid | FullCalendar, vis-timeline, Frappe Gantt |
| File upload | input type=file | Uppy, FilePond |
| Crop/image | native preview | Cropper.js, Pintura (cek lisensi) |
| Notifications/onboarding | inline status | Sonner, Toastify, Driver.js, Shepherd.js |
| Audio | native audio | WaveSurfer.js |
| State machine | reducer/state local | XState bila state kompleks |

## Overlay
Choose tooltip for supplementary info, popover for small interactive context, menu for actions, dialog for blocking decision, drawer for detail/task. Maintain focus, dismissal via Escape when safe, outside click policy, collision/flip/shift, scroll clipping, portal stacking, focus restoration; no arbitrary z-index wars. Non-modal popover not modal focus trap. Tooltip not interactive menu. Use tokens and layer scale.

## Form & input
Labels, description, required, errors near controls, first invalid focus on submit; preserve entered data on recoverable error. Validation client assists, server authoritative; abort stale async validation, avoid errors before user interaction, disable duplicate submit only during actual request. Conditional fields clear/keep explicitly; read-only vs disabled semantics; locale aware masks with caret/IME/paste support, don't parse currency with float if accounting. Combobox async debounce, paging, accessible keyboard, selected ID independent of results. Multi-step form save progress only with suitable privacy/permissions. Do not store sensitive values in browser preferences.

## Editor, files & media
Rich text schema and migration, sanitize untrusted content on render/server, URL protocol allowlist, paste policy, undo/redo, autosave/conflict. Code editor lazy-load and avoid executing input. Upload progress/abort/retry, type/size validation server-side, authorization, safe filename, storage isolation, scan per policy; no secrets in URLs/logs. Image crop orientation/aspect ratio, original preservation as required. Calendar timezone, DST, overlap, permissions and keyboard alternative to drag; timeline fallback list. Notifications for transient feedback, persistent inline errors for actionable failures; never toast-only critical state.