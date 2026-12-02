# Release Notes — CopyBots Snapper v2.0.2

**Release status:** v2.0.2 release candidate.

## Highlights

### Automatic saving is now the default
Stop a recording (or reach its duration limit, navigate away, close the source tab, or let Chrome stop capture) and the finalized/encoded file is saved automatically to Chrome's Downloads folder. The download is confirmed before the recorder becomes ready again. No popup, Studio, Side Panel or preview window needs to remain open.

Automatic saving can be disabled in advanced settings for a manual-save workflow. v2.0.1 preferences migrate once to the new default.

### Full-page auto-scroll video
Video Studio gains a real-time full-page recording mode. A content-script controller scrolls the page at 40/80/150/300/600 CSS px/s (or 20–1000 custom), with 0–10s holds at top and bottom, live progress/remaining estimate, synchronized pause/resume, safety limits and site-scoped element hiding after the first screen. It uses the existing offscreen recorder and automatic-save pipeline, produces a real video (not stitched screenshots), names files with fullpage-video, and restores the page afterward. Requires the source tab to remain visible for smooth rendering.

### Native Chrome Side Panel
The extension now offers three official modes: Quick Popup, Native Side Panel and Full Studio. All three control the same offscreen recorder, share settings/history/theme, and support starting or stopping from any interface. The toolbar popup remains the default action.

The Side Panel includes capture, audio, video, history, settings, live recording status, pause/resume/stop, duration presets, output overrides, delayed timer, copy page text, and the full element-hide workflow.

### Selected element hiding is complete
The side panel now has **Select Element to Hide**, an editable CSS selector, Clear Selection and **Hide after first screen**. Selections are scoped by website host, synchronized with the popup, and restored after successful, failed or cancelled full-page captures. The selected sticky navigation appears exactly once in the tested full-page output.

### Genuine output formats
- **Audio:** MP3 (128/192/256/320 kbps), WAV PCM (16/24/32-bit float), WebM/Opus and M4A/AAC where supported. MP3 uses the bundled LGPL-3.0 lamejs encoder; WAV is a real RIFF/WAVE PCM writer.
- **Video:** MP4/H.264+AAC and WebM/VP9+Opus via Chrome's native MediaRecorder; 480p–4K/source targets and 24/30/60 FPS where supported. Actual resolution/frame rate is reported.
- **Images:** PNG, JPEG and WebP; 10–100% lossy quality; original/75/50/25% scaling; applied to visible, full-page, area, delayed and frameless captures, including segments.
- **Documents:** TXT, Markdown and sanitized HTML; optional title, source URL, capture date, word count and image references. Markdown preserves headings, lists, tables, links, blockquotes and code blocks where practical.

Filename extensions reflect the actual output. A failed MP3/WAV/MP4 job is never silently renamed to another format; the original recording is retained with retry/save-original options.

### Custom media player
The browser-native controls are replaced by a glass-style CopyBots player with play/pause, accurate time, seek, volume, mute, video fullscreen, loading/error states and keyboard support. Audio waveforms are decoded from the actual media. Audio previews use the shared CopyBots **Audio Capture** neon-glass cover in popup, Side Panel, Studio and standalone preview; video always shows its real frames. The cover has an optional subtle playback glow that respects reduced motion.

Added custom CopyBots Snapper branded artwork for audio recording previews across all application interfaces.

### Output Formats settings
A dedicated Settings section covers Audio, Video, Screenshot, Document and File Management, with recommended defaults, categorized output folders (off by default), base subfolder, filename preferences and Restore Recommended Defaults. Audio/video format overrides in the popup, Side Panel and Studio apply to one capture without changing the global default.

## Fixes and documentation
- Site-scoped element selection prevents stale selectors carrying to unrelated websites.
- Automatic-save state and failed-save recovery are visible; no manual Save is required in the normal path.
- Side-panel layout supports narrow and expanded widths without horizontal overflow.
- Public license, trademark, privacy, third-party notices, installation, user guide, troubleshooting, security, contribution and roadmap documents added.
- Documentation Center updated for all three modes, formats, automatic saving and limitations.
- v2.0.2 retains the version number; no increment for the side-panel correction.

## Known limitations
- Not every advertised option was executed in the automated environment. See `TEST-REPORT.md` for the exact matrix.
- Save As, low-disk/quota, enterprise download-confirmation and every crash timing are not automated. Forced save rejection/retry, canceled/interrupted download retry and one worker-restart-during-save path were tested.
- Microphone, screen/window picker, webcam, PDF/DOCX/JSON export and cloud sync are not implemented.
- A genuine OS toolbar-icon click and branded-Chrome recording engine were not automated; standard Chrome was verified manually for installation/popup.

## Licensing
The project is source-available freeware under the **owner-approved** CopyBots Free Distribution & Brand Protection License v1.0. It is not an OSI open-source license; resale is prohibited. Copyright is owned by CopyBots; no trademark registration or independent legal review is claimed. The bundled lamejs encoder is LGPL-3.0 with its own notice and complete corresponding source.

## Verification
See `TEST-REPORT.md` for executed tests, evidence, unexecuted paths and the feature-parity matrix.
