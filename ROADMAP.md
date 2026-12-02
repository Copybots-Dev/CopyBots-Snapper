# Roadmap

This roadmap separates shipped, tested and future work. It is not a promise of dates.

## Shipped in v2.0.2

- Automatic saving by default, UI-independent, with retry and original retention.
- Full-page auto-scroll video with five speed presets/custom speed, holds, progress, safety limits and element exclusion.
- Native Side Panel as a third controller.
- Site-scoped element hiding with first-screen visibility and restoration.
- Custom audio/video player with decoded waveform and keyboard controls.
- MP3, WAV, WebM/Opus and M4A/AAC audio output; MP4/H.264+AAC and WebM/VP9+Opus video output.
- PNG/JPEG/WebP screenshot output with scaling.
- TXT/Markdown/sanitized HTML document output with metadata options.
- Output Formats settings, per-capture audio/video overrides, categorized folders.
- Bounded saved-preview cache.
- Public license, brand, privacy and third-party documentation.

## Implemented and tested in this release candidate

- Audio MP3 320 kbps, WAV 16/24-bit, WebM/Opus, M4A/AAC.
- Video MP4 720p/30 and 1080p/30; WebM 720p/30 and 1080p/60.
- PNG, JPEG, WebP and scaled screenshots.
- HTML and Markdown export; side-panel element hide/full-page result.
- Side Panel open/close persistence and auto-save.
- Custom player playback, seek, volume, mute, keyboard, video fullscreen.
- Full-page auto-scroll video (bottom stop, pause/resume, restoration, five-band content, animated page).
- Automatic save with all controllers closed; pause/resume; duplicate stop; navigation stop; 60-second automatic stop.
- 31 unit tests and static package verification.

## Not yet tested / deferred

- 2-minute and 3-minute automatic stops (same code path as tested 1-minute preset).
- 1440p/4K video, 24 fps, 60 fps MP4, very long sessions, low-disk/quota failures.
- Save As native dialog, low-disk/quota, enterprise download-confirmation policy and every crash timing. Forced rejection, interrupted-download retry and one worker-restart-during-save path were tested.
- Real OS toolbar-icon click automation.
- Standard branded Chrome recording engine (popup/UI was verified manually; recording tests used Chrome for Testing 158).
- PDF, JSON, DOCX export.
- Microphone, tab+microphone, screen/window picker, webcam overlay.
- Annotations, tags, cloud sync.

## Future candidates

- Narrower/on-demand host permissions if full-page capture can retain functionality.
- Encoder capability detection UI that hides unavailable native formats before recording.
- More granular per-capture screenshot/document quality overrides in every interface.
- Automated end-to-end tests for failed encoding, interrupted downloads and restart recovery.
- Optional always-available side panel default behavior (without replacing the popup) after UX review.

Items are added only when they can be implemented locally, documented honestly and tested. No remote conversion or paid dependency is planned.
