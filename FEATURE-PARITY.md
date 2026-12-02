# Feature Parity Matrix — v2.0.2

**Legend:** ✅ implemented and exercised in this release's acceptance work · ◐ implemented, not individually exercised in this environment · — intentionally not applicable.

All three interfaces use the same shared recorder, capture service worker, settings, history and site-scoped element-selection storage. The side panel is Chrome's native `chrome.sidePanel` surface, not an injected overlay.

## Capture

| Feature | Popup | Side Panel | Full Studio | Notes |
| --- | --- | --- | --- | --- |
| Visible screenshot | ✅ | ✅ | ✅ | PNG/JPEG/WebP + scale |
| Full-page screenshot | ✅ | ✅ | ✅ | Stitching shared |
| Area screenshot | ◐ | ◐ | ◐ | Shared picker/engine |
| Delayed screenshot, adjustable 0–30s | ✅ | ✅ | ✅ | Side panel added in correction |
| Page content export | ✅ | ✅ | ✅ | TXT/Markdown/sanitized HTML |
| Copy page text | ✅ | ✅ | ✅ | Clipboard only on click |
| Frameless window | ◐ | ◐ | ◐ | Shared Chrome popup window |
| Interactive element picker | ✅ | ✅ | ✅ | Side panel tested with picker + Escape |
| Editable CSS selector | ✅ | ✅ | ✅ | Validated before apply |
| Clear element selection | ✅ | ✅ | ✅ | Scoped storage |
| Hide after first screen | ✅ | ✅ | ✅ | Full-page first viewport visible, later slices hidden, restored |
| Site-scoped selection | ✅ | ✅ | ✅ | Hostname-scoped; unrelated host does not inherit |
| Selection synchronized between popup/side panel | ✅ | ✅ | ✅ | Shared storage + events |

## Recording

| Feature | Popup | Side Panel | Full Studio | Notes |
| --- | --- | --- | --- | --- |
| Audio recording | ✅ | ✅ | ✅ | Digital tab audio only |
| Video recording | ✅ | ✅ | ✅ | Tab video + audio |
| Full-page auto-scroll video | ◐ | ◐ | ◐ | Shared engine directly tested; UI mode controls present and screenshotted, but start was not clicked in every interface |
| Auto-scroll speed/holds/estimate/progress | ✅ | ✅ | ✅ | Settings + per-capture controls |
| Auto-scroll pause/resume synchronization | ✅ | ✅ | ✅ | Controller test passed; recalibrates from current position |
| Auto-scroll safety limits/restoration | ✅ | ✅ | ✅ | Bottom/limit warnings; original scroll/style restored |
| Branded audio preview artwork | ✅ | ✅ | ✅ | Shared local WebP; verified popup/Side Panel/Studio/preview; video unaffected |
| Duration presets / Manual | ✅ | ✅ | ✅ | 1/2/3/5/10/15/30/60/Manual |
| Live signal monitoring | ✅ | ✅ | ✅ | Real AnalyserNode |
| Pause / Resume / Stop | ✅ | ✅ | ✅ | Idempotent finalization |
| Automatic saving | ✅ | ✅ | ✅ | Offscreen + downloads API |
| Custom media player | ✅ | ✅ | ✅ | Shared player; decoded waveform |
| Audio output format selection | ✅ | ✅ | ✅ | Per-capture override; global default unchanged |
| Video output format selection | ✅ | ✅ | ✅ | MP4/WebM + resolution/FPS |
| Recording status indicators | ✅ | ✅ | ✅ | Banner + save state |
| Auto-save with all UI closed | — | — | — | Background engine; tested outside controllers |

## Shared

| Feature | Popup | Side Panel | Full Studio | Notes |
| --- | --- | --- | --- | --- |
| Capture history | ✅ | ✅ | ✅ | Real records only |
| Output defaults | ✅ (summary) | ✅ (summary + link) | ✅ (summary) | Settings page authoritative |
| File naming settings | ✅ link | ✅ link | ✅ link | Settings |
| Download destination | ✅ link | ✅ link | ✅ link | Settings + Chrome policy |
| Light/dark/system themes | ✅ | ✅ | ✅ | Shared theme storage |
| Documentation Center | ✅ | ✅ | ✅ | Shared docs |
| Navigate to popup | — | ✅ | ✅ | `chrome.action.openPopup()` on click |
| Navigate to Side Panel | ✅ | — | ✅ | Native `sidePanel.open` gesture |
| Navigate to Studio | ✅ | ✅ | — | Separate Studio window |

## Browser limitations and alternatives

- **activeTab invocation:** Recording from the Side Panel/Studio can require invoking the extension on the target tab first. The UI explains this and directs the user to the popup; the shipping extension does not use test-only flags.
- **Native format support:** MP4/M4A and WebM depend on the Chrome build. If a native format cannot start, the original is retained and the app recommends WebM. It never renames a failed file.
- **Preview cache:** Saved previews are bounded (10 recent sets / 7 days). After pruning, use Open file/Show in folder.
- **Save As:** Chrome’s native dialog cannot be automated; not individually exercised. Automatic save is the default path.
- **OS toolbar icon:** A literal OS-level toolbar click was not automated; the popup was measured through Chrome’s action document and standard Chrome manual Load unpacked.

## Test evidence

See `TEST-REPORT.md` and `test-output/*.json` for executed results. Features marked ◐ are implemented through the shared engine but were not separately clicked in every interface in this environment; do not read the matrix as claiming all were individually tested.
