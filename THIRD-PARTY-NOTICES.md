# Third-Party Notices

CopyBots Snapper v2.0.2 ships no remote libraries, fonts, icon fonts or CDNs. The following components and provenance statements apply.

## Bundled MP3 encoder — @breezystack/lamejs 1.2.7

- **Purpose:** local MP3 encoding in the offscreen document.
- **Runtime file:** `vendor/lamejs/dist/lamejs.iife.js`, SHA-256 `0be202ec162aa3042d5c5c4e6288ad326cff8cec7312c2894a0a91ad2f9aeda1`.
- **License:** LGPL-3.0 (upstream package declaration); full LGPL-3.0 and GPL-3.0 texts are included as `LICENSE-LGPL-3.0.txt` and `LICENSE-GPL-3.0.txt` alongside the upstream `LICENSE` notice.
- **Exact source:** `vendor/lamejs/source/` contains the complete upstream source tree at commit `1fb0ef5fa177413107e2e107d054a9b994e3f79c` (2023-10-17), from <https://github.com/gideonstele/lamejs> (the repository referenced by the package metadata). Source archive SHA-256: `af8f08f0ff9a13777f2ffff737b48e40019b53a4b21db270dd62e829574e2b83`.
- **Build/replacement instructions:** `vendor/lamejs/SOURCE.md` gives the exact `npm install` / `npm run build` steps, output paths, expected artifact SHA, replacement procedure and the requirement to re-run MP3 tests.
- **Modification:** the upstream IIFE build is used unmodified.
- **LGPL rights:** the CopyBots custom license does not override LGPL/GPL rights for this component. Recipients may inspect, modify and rebuild the library from the included complete source. The component remains separately identified and is not relicensed.
- **Machine-readable inventory:** `THIRD-PARTY-INVENTORY.json`.
- **No warranty:** see the upstream license texts.

## Chrome / Chromium APIs

The extension uses documented Chrome extension APIs (`activeTab`, `tabs`, `scripting`, `downloads`, `storage`, `tabCapture`, `offscreen`, `clipboardWrite`, `sidePanel`) and platform media APIs (`MediaRecorder`, Web Audio, Canvas, IndexedDB). Chrome and Chromium are separate products under their own licenses; no Chrome source is bundled.

## Icons and visual artwork

- The 58 SVG interface icons in `assets/icons/` were authored for CopyBots Snapper and are part of the project's brand assets. Reuse in modified distributions is restricted by `LICENSE` and `TRADEMARKS.md`.
- The robot mascot, laser header artwork, extension icons and branding images in `assets/branding/`, `assets/effects/` and `assets/extension-icons/` are CopyBots brand assets. The owner has confirmed copyright ownership of CopyBots and approved the source-available freeware terms, including the supplied brand artwork. They are not licensed for reuse as a modified product's identity.
- The supplied **Audio Capture** artwork is stored as `assets/branding/audio-capture-cover.png` (original 1672×941) and a locally generated optimized WebP `audio-capture-cover.webp` for extension playback. It is CopyBots brand artwork, not a third-party stock image; no separate license is granted for reuse in modified distributions.
- No Font Awesome, Material Icons, Google Fonts or other third-party icon/font packages are bundled.
- The interface uses the operating system's font stack; no font files are redistributed.

## Development-only tools (not shipped in the installable extension)

- Node.js built-in test runner and scripts under `tests/` and `tools/`.
- CDP test harness uses Node's built-in `WebSocket`/`fetch`.
- `ffmpeg`/`ffprobe` are used only by the developer for independent verification and are **not** bundled, required, invoked or downloaded by the extension.
- Python/Pillow/NumPy are used only for test-image analysis and are not shipped.
- Chrome for Testing is used only by the developer for automated acceptance testing and is not shipped.

## No external conversion service

CopyBots does not upload media to any external service. There is no external FFmpeg installation requirement. If a format cannot be produced locally, the extension reports the failure and preserves the original recording.

## License compatibility note

The installable package includes the LGPL-3.0 lamejs component with its license and source. The CopyBots custom license applies to the project's own code and brand assets, not to the third-party component. The owner should review distribution obligations with counsel before publishing binaries. This notice is not legal advice.
