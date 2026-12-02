# CopyBots Snapper

### Browser Capture & Recording Studio

**CAPTURE. RECORD. CREATE.**

CopyBots Snapper is a local-first Chrome extension for screenshots, webpage content extraction, digital tab audio and video recording. Designed for creators, developers, researchers and productivity professionals, it brings three synchronized interfaces together in one capture studio.

## Version 2.0.2 — Official public release

The rebuilt extension has completed its developer acceptance tests and owner manual testing of installation and auto-scroll video. The official v2.0.2 release is published with the owner-approved license and final branding.

**[Download CopyBots Snapper v2.0.2](https://github.com/Copybots-Dev/CopyBots-Snapper/releases/download/v2.0.2/CopyBots-Snapper-v2.0.2.zip)**

[Complete source package](https://github.com/Copybots-Dev/CopyBots-Snapper/releases/download/v2.0.2/CopyBots-Snapper-v2.0.2-source.zip) · [SHA-256 checksums](https://github.com/Copybots-Dev/CopyBots-Snapper/releases/download/v2.0.2/SHA256SUMS.txt) · [Release notes and all assets](https://github.com/Copybots-Dev/CopyBots-Snapper/releases/tag/v2.0.2)

The complete source is provided in the attached source archive; the repository tree is currently a documentation and metadata snapshot. Use the named source archive rather than GitHub's automatically generated Source code archives.

## Capture Studio

- Visible, area, delayed and full-page screenshots in PNG, JPEG or WebP.
- Interactive element selection and Hide After First Screen to prevent repeated sticky headers during full-page captures.
- Readable webpage extraction to TXT, Markdown and sanitized HTML, plus clipboard copying.
- Frameless browser popup mode and configurable screenshot scaling.

## Audio Studio

- Digital browser-tab audio recording; no microphone permission requested.
- MP3, WAV, WebM/Opus and M4A/AAC output (native codec availability varies).
- Manual or timed recording, pause/resume, live signal monitoring and automatic saving.
- Custom media player with a decoded audio waveform and local branded preview artwork.

## Video Studio

- Browser-tab video and digital audio capture in MP4 or WebM, where supported.
- Configurable resolution, frame rate and quality, with actual capture capabilities reported.
- Full-page auto-scroll video: real-time page recording with adjustable speed, intro/outro holds, progress, synchronized pause/resume and restoration of the page.
- Automatic saving and local recovery of retained recordings when saving fails.

## Three synchronized interfaces

| Interface | Purpose |
| --- | --- |
| Quick Popup | Fast toolbar capture and recording |
| Native Chrome Side Panel | Persistent browsing and recording controls |
| Full Studio | Expanded capture, recording and history workspace |

The interfaces share one recording engine, settings, themes and history. Closing a controller does not itself stop an active recording.

## Privacy by design

The extension is designed for local processing: no accounts, telemetry, advertising, remote encoding or cloud processing. Media is staged locally, and Chrome manages downloads. Website access is used for user-initiated capture and extraction. Record only material you are authorized to capture.

## Compatibility and testing

- Manifest V3; declared minimum Chrome 116, with the optional in-app popup-opening control requiring Chrome 127 or later.
- Developer reports 31 passing unit tests and acceptance runs with Chrome for Testing 158.
- The owner reports successful manual installation and auto-scroll recording in standard Chrome.
- Older Chrome versions, some high-resolution/long-duration presets and certain recovery scenarios remain unqualified.
- Microphone recording, desktop/window recording, webcam capture, cloud sync and PDF/DOCX export are not included in this release.

## Installation and licensing

The installable ZIP is available under [GitHub Releases](https://github.com/Copybots-Dev/CopyBots-Snapper/releases). Extract the ZIP to a permanent folder, open `chrome://extensions`, enable Developer mode and select **Load unpacked**. A Chrome Web Store listing is not currently announced.

The distribution model is **source-available freeware**, not OSI-approved open source, under the owner-approved **CopyBots Free Distribution & Brand Protection License v1.0** in this repository. Free personal and internal business use, inspection, modification and free rebranded redistribution are permitted; commercial resale of the software is prohibited. Copyright is owned by CopyBots; no registered trademark is claimed. The bundled MP3 encoder is separately licensed under LGPL-3.0 with complete corresponding source. Output files you lawfully create may be used commercially. See [LICENSE](LICENSE) and [TRADEMARKS.md](TRADEMARKS.md).

## Support

Use [GitHub Issues](https://github.com/Copybots-Dev/CopyBots-Snapper/issues) for non-sensitive bug reports and feature requests. Never include credentials, private browsing data or personal recordings. Do not disclose exploitable vulnerabilities in public issues.

---

**Developed by CopyBots**  
[copybots.com](https://copybots.com)
