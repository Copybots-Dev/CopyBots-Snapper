# User Guide

## 1. The three interface modes

| Mode | How to open | Purpose |
| --- | --- | --- |
| Quick Popup | Toolbar icon | Fast 460×580 controls |
| Native Side Panel | Popup footer, Studio header, or Settings | Persistent controls while browsing |
| Full Studio | Popup footer or header | Wide capture/recording workspace |

All three are controllers of the same recorder. A session started in one mode is visible in the others; closing a controller does not stop recording. Do not open multiple recordings: the shared engine prevents a second active session.

## 2. Capture

Open the extension on the website tab you want.

- **Visible screenshot** captures the current viewport.
- **Full-page screenshot** scrolls and stitches the document. Very large pages are segmented or stopped at a safety limit; nothing is silently cropped.
- **Area screenshot** lets you drag a rectangle.
- **Delayed screenshot** waits 0–30 seconds (adjustable) and captures only if the original tab is still active.
- **Page content** extracts the main readable article/content and saves TXT, Markdown or sanitized HTML.
- **Copy page text** copies the extracted readable text to the clipboard.
- **Frameless window** opens a Chrome popup window with floating capture controls; the OS window frame cannot be removed.
- **Select Element to Hide** activates the interactive picker. Click the element in the page, or type a CSS selector and press Apply. Escape cancels the picker. The selection is scoped to the current website host and synchronized with the Side Panel.

### Hide after first screen

For full-page capture, the selected element is visible in the first captured viewport, then hidden for subsequent slices. The page's original visibility/style is restored when capture finishes, fails or is cancelled. Use this for sticky navigation, cookie bars or floating widgets.

## 3. Audio recording

1. Open the popup/Side Panel on the tab playing audio.
2. Choose an output format and duration.
3. Start. Tab audio is captured digitally; the microphone is never used.
4. Pause/resume as needed.
5. Stop or reach the duration limit.
6. The file is encoded if needed and saved automatically; wait for Chrome's confirmation.

Output formats:

- **MP3** — 128/192/256/320 kbps, 44.1/48 kHz/original.
- **WAV PCM** — 16-bit, 24-bit or 32-bit float.
- **WebM/Opus** — 128/192/256/320 kbps target.
- **M4A/AAC** — where Chrome provides AAC.

If a format cannot be produced, the original capture is retained and you can Retry Save, Save As, or open the preview. A failed MP3/WAV is never silently saved as a differently named file.

## 4. Video recording

Choose MP4 or WebM, resolution (480p/720p/1080p/1440p/4K/original), frame rate (24/30/60) and quality. Chrome reports the actual captured resolution and frame rate; the app does not upscale or claim higher values.

Video includes digital tab audio by default. If Chrome cannot provide it, the video is saved silently with a visible warning.

## 5. Automatic saving

Automatic saving is the default. After finalization/encoding, CopyBots downloads to Chrome's configured Downloads location and waits for Chrome to report completion. Only then does the recorder become ready for another session.

- On failure: **Retry Save**, **Save As**, **Open Preview** are shown; staged media is retained.
- Advanced manual-save mode: Settings → File management → turn off automatic saving. The finalized recording stays staged with Save/Discard controls.
- Categorized folders and a base Downloads subfolder are optional and disabled by default.
- Existing files are never overwritten; Chrome adds a unique suffix.

## 6. Custom media player

The preview and saved pending cards use a custom CopyBots player. Play/pause, seek, volume, mute, fullscreen (video) and keyboard controls are available. The audio waveform is decoded from the actual media.

Saved media remains playable for a bounded period (up to 10 recent saved recordings, younger than 7 days). After pruning, use **Open file** or **Show in folder**. Downloaded files are never deleted by pruning.

## 7. Output settings

Settings → **Output Formats** has five categories:

- Audio: format, bitrate, sample rate, WAV depth.
- Video: format, resolution, frame rate, quality, custom bitrate, tab audio.
- Screenshot: PNG/JPEG/WebP, quality for lossy, scale.
- Document: TXT/Markdown/HTML and metadata options; HTML is sanitized.
- File management: automatic saving, categorized folders, base subfolder, filename title, history limit, discard confirmation, show folder after save.

**Restore Recommended Defaults** resets only output preferences. Theme, history and recordings are not deleted.

Per-capture audio/video format selections in the popup, Side Panel and Studio apply to that recording only; they do not change the global default. Recording settings are snapshotted at start, so changing Settings during a recording does not change that session.

## 8. History and privacy

History lists real captures/recordings and saved downloads. Removing history does not delete downloaded files. All processing is local. See [PRIVACY.md](PRIVACY.md).

## 9. Keyboard and accessibility

Controls have visible focus. The custom player supports Space/K play-pause, arrow-key seek, M mute and F fullscreen. Tabs are keyboard-navigable. Reduced-motion preferences are respected where implemented.

## 10. Limitations

See [README.md](README.md) and [TEST-REPORT.md](TEST-REPORT.md). Microphone, screen/window picker, webcam, PDF/DOCX and cloud processing are not implemented.
