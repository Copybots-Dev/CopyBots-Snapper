# GitHub Release Draft — v2.0.2

**Status: draft for owner review. Not tagged, pushed, or published.**

- Repository: <https://github.com/Copybots-Dev/CopyBots-Snapper>
- Tag: `v2.0.2`
- Title: **CopyBots Snapper v2.0.2**
- Release assets:
  - `CopyBots-Snapper-v2.0.2.zip`
  - `CopyBots-Snapper-v2.0.2-source.zip`
  - `SHA256SUMS.txt`

## Release notes

CopyBots Snapper v2.0.2 is a local-first Chrome extension for screenshots, readable page text and persistent tab audio/video recording.

### Highlights

- **Automatic saving by default** — finalized/encoded files save to Chrome's Downloads folder and are confirmed before the recorder is ready again. Works with every controller closed.
- **Native Chrome Side Panel** — a third controller beside the Quick Popup and Full Studio, sharing one recorder, settings, history, theme and site-scoped element selection.
- **Full-page auto-scroll video** — real-time top-to-bottom page video with speed presets/custom speed, opening/ending holds, progress, synchronized pause/resume, safety limits and element exclusion. Not screenshot stitching.
- **Genuine formats** — MP3/WAV/WebM/Opus/M4A-AAC audio; MP4/H.264-AAC and WebM/VP9-Opus video; PNG/JPEG/WebP screenshots; TXT/Markdown/sanitized HTML documents.
- **Custom media player** with decoded waveform, seek, volume/mute, fullscreen and keyboard controls.
- **CopyBots Audio Capture artwork** across audio previews; video previews keep real recorded frames.

### Requirements

Chrome 116+; the optional Quick Popup button inside Side Panel/Studio/Settings requires Chrome 127+ and is disabled with toolbar-icon guidance on older versions. Recording normally requires invoking the extension on the target tab.

### Privacy

No accounts, telemetry, analytics, remote uploads or remote conversion. All capture, recording and encoding is local. Chrome download policies are respected. See `PRIVACY.md`.

### Known limitations

Not every advertised setting/path was automated. 2/3-minute stops, 1440p/4K, 24 fps, MP4 60 fps, Save As and some interface-specific capture controls remain untested. Inner scroll-container mode is not shipped. Specific forced/interrupted download retry and worker-restart-during-save scenarios passed; not every recovery timing was tested. Microphone, screen/window picker and PDF/DOCX are not implemented. See `TEST-REPORT.md`, `FEATURE-PARITY.md` and `FINAL-RELEASE-AUDIT.md`.

### License

Source-available freeware under the **owner-approved** CopyBots Free Distribution & Brand Protection License v1.0: free use/modification/rebranded redistribution, no commercial resale. Not OSI open source. No trademark registration or independent legal review is claimed. Bundled lamejs is LGPL-3.0 with complete source and license texts under `vendor/lamejs/`.

## Pre-publication checklist

- [ ] Owner confirms copyright owner/legal entity and artwork rights.
- [ ] Owner confirms the owner-approved `LICENSE`; no independent legal review is claimed.
- [ ] Owner confirms final unbranded product name **CopyBots Snapper** (no symbol).
- [ ] Owner enables GitHub Private Vulnerability Reporting.
- [ ] Owner confirms repository history/import strategy (this workspace is not a Git checkout).
- [ ] Owner runs/accepts final standard-Chrome installation and auto-scroll verification.
- [ ] Owner approves the final audit and checksums.
- [ ] Tag `v2.0.2`, push source (never force-push), attach ZIPs and SHA file.
- [ ] Keep ZIPs as release assets; do not use them as a substitute for Git source.
- [ ] Only after approval: publish the release and submit to Chrome Web Store if desired.

Do not publish this draft until approved.
