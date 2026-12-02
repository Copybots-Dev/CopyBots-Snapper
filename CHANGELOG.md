# Changelog

All notable changes to CopyBots Snapper.

## [2.0.2] — 2026-12-01

### Added
- **Full-page auto-scroll video** in Video Studio: real-time rendered top-to-bottom page recording (not screenshot stitching), five speed presets plus custom 20–1000 px/s, 0–10s intro/outro holds, live scroll progress and estimated remaining time, pause/resume synchronized with the recorder, safety duration/distance limits, sticky-element hiding after the first screen with restoration, estimated duration, and fullpage-video filenames. Exposed in popup, Side Panel and Studio; settings include speed, holds and limits.
- **Automatic saving by default**: finalization → optional local encoding → Chrome download → confirmed completion → ready. Works with every controller UI closed. Persisted download ID/status and startup reconciliation; failed saves retain the original with Retry Save/Save As/Open Preview.
- **Native Chrome Side Panel** as a third interface, opened by a user gesture from the popup, Studio or Settings. Shared recorder/state/history/settings/theme with the popup and Studio. Responsive narrow/expanded layout.
- **Site-scoped Select Element to Hide** in the Side Panel: interactive picker, editable selector, Apply, Clear, Escape cancel, and Hide After First Screen. The element remains visible in the first full-page viewport, is hidden for later slices, and is restored afterward.
- Added custom CopyBots Snapper branded artwork for audio recording previews across all application interfaces.
- Final owner-approved branding: the official product name is **CopyBots Snapper**, with no registered-trademark or trademark symbol. The custom license is owner-approved; copyright ownership and brand-artwork rights are confirmed; commercial use of lawfully created output files remains permitted.
- Complete corresponding source and LGPL/GPL license texts for the bundled MP3 encoder are included, with build/replacement instructions and a third-party inventory.
- **Custom CopyBots media player**: play/pause, time/duration, seek, volume/mute, video fullscreen, keyboard shortcuts, loading/error states and a waveform decoded from the actual audio. Used in preview and saved pending cards.
- **Output Formats settings**: Audio (MP3/WAV/WebM/M4A; bitrate, sample rate, WAV depth), Video (MP4/WebM; 480p–4K/source, 24/30/60 FPS, quality/custom bitrate, tab audio), Screenshot (PNG/JPEG/WebP, quality, scale), Document (TXT/Markdown/sanitized HTML + metadata) and File Management (auto-save, categorized folders, subfolder, history limit). Restore Recommended Defaults.
- Per-capture audio/video format overrides in popup, Side Panel and Studio; settings are snapshotted at recording start.
- Genuine local MP3 encoding via bundled LGPL-3.0 lamejs and a real PCM/WAV writer; native MP4/H.264/AAC and M4A/AAC via MediaRecorder.
- PNG/JPEG/WebP screenshot conversion and scaling for visible, full-page, area, delayed and frameless captures.
- Sanitized HTML export and metadata controls; Markdown/TXT export.
- Bounded saved-preview cache (10 sets / 7 days) so IndexedDB does not grow without limit; downloaded files/history remain.
- Public release documents: LICENSE (owner-approved), TRADEMARKS, PRIVACY, THIRD-PARTY-NOTICES, INSTALLATION, USER-GUIDE, TROUBLESHOOTING, SECURITY, CONTRIBUTING, ROADMAP, RELEASE-NOTES and GitHub issue templates.

### Changed
- Version 2.0.2 across manifest, popup, side panel, Studio, settings, preview, docs and package metadata.
- `sidePanel` permission and `side_panel.default_path`; the toolbar popup remains the default action.
- Existing v2.0.1 settings migrate once to automatic saving and the new output defaults.
- File extensions reflect the actual encoded output; actual format/codec/sample rate/channel/resolution metadata is surfaced.
- Element selections are stored per hostname, preventing application to unrelated sites.

### Fixed
- Recording could be blocked from starting after a finalized recording waited for a manual save. Auto-save now confirms completion and restores availability immediately.
- Downloads are persisted/reconciled so a service-worker restart does not duplicate a completed save.
- Side-panel capture tools now include Copy page text, adjustable delayed timer and output overrides; side-panel layout no longer overflows at narrow widths.
- Player controls replace native controls and expose fullscreen only for video.

### Verified (summary; see TEST-REPORT)
- Audio: MP3 320, WAV 16/24-bit, WebM/Opus, M4A/AAC with independent ffprobe checks.
- Video: MP4 720p/30 and 1080p/30; WebM 720p/30 and 1080p/60, with H.264/AAC and VP9/Opus verified.
- Screenshots: PNG/JPEG/WebP + 50% scaling; HTML sanitization; Markdown export.
- Side Panel: real-click open, shared recorder, close persistence, auto-save, narrow/wide layout; element hide/full-page with sticky nav appears once.
- Custom player: audio/video, decoded waveform, seek, volume, mute, keyboard, fullscreen.
- Automatic save with no controller UI; pause/resume; duplicate stop; source navigation; 60s automatic stop.
- 31 unit tests and static package verification.

### Known gaps
- 2/3-minute automatic stops, 1440p/4K, 24 fps, MP4 60 fps, Save As and some recovery scenarios not fully automated; specific interrupted-download retry and worker-restart-during-save scenarios passed.
- Microphone, screen/window picker, webcam, PDF/DOCX/JSON and cloud sync not implemented.
- OS toolbar-icon automation and branded-Chrome recording engine not automated; manual standard Chrome install/popup verified.

## [2.0.1] — 2026-12-01

### Fixed
- **Action popup collapsed to a 25px strip.** A `max-width: 419px` media query set `width: 100vw`, locking the popup to Chrome’s initial 25px viewport before layout could size it. Removed viewport-relative sizing and set an explicit fixed 460×580 surface before JavaScript initializes.
- **Full-page capture failed while a UI was open.** Async runtime message listeners in the popup and Studio returned a Promise, which Chrome treated as an early empty response and starved the worker’s real slice reply. These listeners are now synchronous and return `false`.
- **Full-page stitcher could deadlock** if a slice request never resolved. Added request timeouts, stale-run recovery and a cancel path.
- **Saved/previewed WebM files had unknown duration.** Added a dependency-free local EBML duration patcher so previews and downloads report finite duration and seek correctly without re-encoding.
- **Toasts covered the Open Full Studio button** and the live meter could sit below the fold during capture. Repositioned toasts, moved the live meter above the start action, hid fixed duration/start controls while recording, and reset scroll when capture starts.
- **Target tab activation for captures from Studio.** The target tab is activated within its own window before `captureVisibleTab`, so a background target is not silently replaced by another tab.
- Corrected UTF-8 double-encoding in runtime HTML/JS/JSON (legacy brand glyph, dashes and quotes rendered as mojibake).

### Changed
- Popup is now **460×580**, with a 19px rounded outer shell, rounded internal panels, and a dedicated **Settings** tab alongside Capture, Audio, Video and History.
- Added a full-width **Open Full Studio** action to the popup footer.
- Popup screenshots recaptured in both themes and with an active recording.
- Version bumped to **2.0.1** across manifest, UI, settings, docs and package metadata.

### Verified
- 27/27 unit tests, static package verifier, capture suite 5/5, audio 9/9, video 7/7, recorder edge cases 3/3, popup layout/scaling checks.
- See `TEST-REPORT.md` for environment, evidence and untested paths.

## [2.0.0] — 2026-12-01

### Added
- Complete Manifest V3 reconstruction of CopyBots Snapper with the existing visible/full-page/delayed/area screenshot, page-text, element-hide and frameless-window features.
- Persistent **Audio Studio**: direct digital tab-audio capture via `tabCapture` + offscreen `MediaRecorder`; recording survives popup close; real timer, remaining time, pause/resume, real analyser meter, source-tab lifecycle handling and recovery.
- **Video Studio**: tab video with digital tab audio, resolution/frame-rate caps, actual-dimension reporting, shared duration/stop/preview/save infrastructure.
- Chunked IndexedDB staging, idempotent finalization, download confirmation, retryable saves, real history, preview window and Save As.
- Exact duration presets (1, 2, 3, 5, 10, 15, 30, 60 minutes, Manual) with accessible snapping slider.
- Universal collision-safe naming, optional Downloads subfolder, auto-save and local settings.
- Rebuilt premium dark/light interface, 460px popup, wide Studio window, robot mascot, laser header, local SVG icon set and documentation center.
- Local-only privacy model; no accounts, telemetry or CDN dependencies.

### Known gaps at 2.0.0
- WAV/MP3, microphone modes, screen/window picker, webcam overlay, side panel, annotations and recording tags are not implemented.
- Sticky headers repeat unless hidden; very large pages segment or stop at the safety limit.
- Branded Chrome removed command-line `--load-extension`; testing used Chrome for Testing.

## [1.8.8] — prior baseline

- Original visible/full-page screenshot, page text copy, delayed capture, element hide and frameless window implementation.
- Original popup and documentation center under the earlier CopyBOTZ naming.
