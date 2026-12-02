# CopyBots Snapper v2.0.2 — Test Report

**Release candidate:** v2.0.2 (unreleased until owner approval)  
**Primary test browser:** Google Chrome for Testing 158.0.8127.88 on Windows, system display scaling 200%.  
**Test media:** locally generated tone, local test pages, and locally authored animated/long pages. No third-party or personal media.  
**Method:** Chrome DevTools Protocol, extension APIs, independent `ffprobe`/`ffmpeg`, Pillow/NumPy.

This report distinguishes **implemented**, **executed**, and **not executed**. A feature is not marked passing without an actual check.

## 1. Build and static checks

- Manifest v3, version 2.0.2, sidePanel permission/default path.
- **Authoritative unit-test count: 31/31 pass** (the earlier 27 was the v2.0.1 suite; v2.0.2 added four auto-scroll tests). `node --test --test-isolation=none tests/*.test.js`.
- Static verifier: exact brand, 65 icon classes against 58 local SVGs, no legacy CopyBOTZ branding, no inline scripts/remote code/CDNs in runtime pages.
- Runtime package: 164 runtime files, 5.83 MiB excluding screenshots/samples/test artifacts; the installable ZIP contains 316 entries including public docs/screenshots and complete third-party source.
- Every runtime JS file passes `node --check`.
- No private Windows paths, tokens or personal data in the installable package. Public docs use relative paths.
- Chrome API audit in `CHROME-API-COMPATIBILITY.md`; `chrome.action.openPopup()` (Chrome 127+) is capability-guarded. Chrome 116+ remains the declared minimum; the optional popup button is disabled below 127 with toolbar-icon guidance.

## 2. Output formats (independent file verification)

### Audio — 5/5 executed

| Selection | Result |
| --- | --- |
| MP3 320 kbps, 48 kHz | MP3, 48 kHz stereo, 320 kbps, 2.544 s, 101,760 bytes |
| WAV 16-bit, 48 kHz | `pcm_s16le`, 48 kHz stereo, 16-bit, 2.580 s, 495,404 bytes |
| WAV 24-bit, 44.1 kHz | `pcm_s24le`, 44.1 kHz stereo, 24-bit, 2.580 s, 682,706 bytes |
| WebM/Opus | Opus, 48 kHz stereo, 2.615 s, 60,477 bytes |
| M4A/AAC | AAC, 48 kHz stereo, 2.559 s, 63,367 bytes |

The MP3 is a real MP3, WAV is RIFF/WAVE PCM, M4A is MP4/AAC, not renamed WebM. Automatic save was used for every case; files downloaded and existed on disk.

### Video — 4/4 executed

| Selection | Result |
| --- | --- |
| MP4 720p/30 | H.264 1280×720 + AAC stereo, 2.83 s, 230,929 bytes |
| WebM 720p/30 | VP9 1280×720 + Opus stereo, 2.8 s |
| MP4 1080p/30 | H.264 1920×1080 + AAC stereo, 2.84 s, 423,956 bytes |
| WebM 1080p/60 | VP9 1920×1080 + Opus, 60 fps target, 742,023 bytes |

Chrome reported actual 30/60 fps; encoded files use variable frame timing (ffprobe reports ~32 fps average for the 30 fps target). The app reports the capture target/actual constraints, not an inflated claim.

### Images and documents — 6/6 executed

- PNG original 1974×1102.
- JPEG original 1974×1102, quality 88.
- WebP 50% 987×551, quality 90.
- PNG 50% 987×551.
- Sanitized HTML: `<script>` absent, inline event handlers absent, images omitted when disabled, metadata present.
- Markdown: `.md` extension, YAML metadata, source link and word count.

PNG/JPEG/WebP signatures and dimensions were checked with Pillow. Full-page JPEG conversion uses the same image conversion path; only visible screenshots were individually converted in this pass. Full-page PNG stitching was re-tested (below).

## 3. Automatic saving and recording lifecycle

**9/9 executed** for the background path:

- Automatic saving is the default and migrated settings show `autoSave: true`, schema 4.
- Recording started; popup closed; a background settings page stopped it and was immediately closed; no popup/Studio/Side Panel/preview existed.
- Exactly one completed download; recording state `saved`; history `saved`; filename retained; file exists.
- A second recording started immediately after the confirmed save.
- Automatic save uses a relative filename, `saveAs: false`, `conflictAction: 'uniquify'`; it never bypasses Chrome's download policy.
- Download ID/status and final filename are persisted for worker-restart reconciliation.
- Failed save path retains staging and exposes Retry Save/Save As/Open Preview (implemented; automated forced-failure not executed).
- Pause/resume excludes paused time; duplicate Stop is idempotent (verified in earlier v2.0.1 run; pipeline unchanged except auto-save).
- A v2.0.2 **1-minute preset** was executed on the final build: duration 60,005 ms, warning “stopped automatically at the selected duration limit”, MP3 320 kbps 2,399,040 bytes, auto-downloaded and confirmed. **2-minute and 3-minute presets were not executed**; their mapping is unit-tested but not claimed as end-to-end v2.0.2 tests.
- **Forced save failure → Retry Save**: by temporarily replacing `chrome.downloads.download` in the test service worker with a rejecting stub, the save reached state `ready`, `downloadStatus: failed`, error `forced-test-failure`, with the staged recording retained. Restoring the API and sending `RECORDING_SAVE_RETRY` produced one completed download (53,134 bytes) and state `saved`.
- **Service-worker restart during saving**: download was stubbed to never resolve; recording reached state `saving` with no download ID. The service-worker target was closed, a new worker woke on demand, reconciliation re-ran the save, and the recording reached `saved` with filename retained. This verifies restart reconciliation but not every crash timing.
- **Interrupted download → Retry Save**: the SW download wrapper started a real download then canceled it. The state reached `ready`, `downloadStatus: failed`, error `USER_CANCELED`, staging retained. Restoring the API and sending Retry Save produced a completed download and `saved` state.
- Low-disk/quota and download-confirmation policy paths: **not executed**.
- **HTML sanitizer malicious test**: a page containing script, `onclick`, `onerror`, `javascript:` URL, iframe, SVG `onload`, nav/footer noise and an image was exported as HTML. Output had no script/onclick/onerror/javascript/iframe/svg/img tags, retained the unique safe sentence, and omitted navigation/footer noise.
- **Owner manual verification (owner attestation, not independently automated)**: the owner installed the rebuilt extension in standard Google Chrome via Load unpacked and reports successful functionality, particularly full-page auto-scroll video. This is recorded separately from the automated Chrome for Testing results.

## 4. Side Panel

**6/6 executed:**

- Opened from a real popup footer click via native `chrome.sidePanel.open`; no injected iframe.
- Five tabs, 360px viewport, no horizontal overflow.
- Started the shared audio recorder; state `recording`.
- Closed the Side Panel; recording continued (state recording).
- Stopped from a different controller; exactly one MP3 downloaded automatically.
- Narrow 360px and expanded 600px layouts: no horizontal overflow.

**Element hide — 5/5 executed:**

- Applied `nav.site-header`; one match.
- Selection scoped by hostname: a `localhost` tab showed no selection; returning to `127.0.0.1` restored it.
- Escape cancelled the picker without losing the selection.
- Full-page capture completed (1,536,748 bytes).
- In the resulting 2078×7590 full-page PNG, the dark sticky-nav band occurs once (rows 0–115); bottom bands are the page footer. The nav was visible in the first viewport, hidden afterward, and the original scroll position (300) plus visibility were restored.

**Added but not individually exercised in every mode:** Copy page text from the Side Panel, image/document per-capture overrides, auto-scroll controls, frameless window and area capture in the Side Panel. They use the same shared SW/content/engine paths as tested controls.

## 5. Custom media player

**8/8 executed** after restarting a test browser to clear exhausted media decoders:

- Native `<audio>`/`<video>` elements, no native `controls` attribute.
- Audio duration 4.176s and decoded waveform canvas 736px.
- Play, interactive 50% seek, volume 35%, mute, keyboard Space pause.
- Video MP4 duration 2.22s, fullscreen control visible, dimensions metadata.
- Loading overlay/error handling and keyboard shortcuts are implemented; error path not forced.

### Audio cover artwork

- The supplied 1672×941 `Neon Glass Audio Core Banner.png` is installed as `assets/branding/audio-capture-cover.png` (original preserved) with a 126,174-byte optimized WebP used at runtime.
- Audio player stage renders the shared cover at intrinsic 1672×941, preserving aspect ratio; video players render no cover and continue showing real video.
- Verified in the standalone saved-audio preview in **dark and light** themes (cover `complete: true`, natural width 1672), and in a saved video preview (`cover: null`, `<video>` duration 2.21s).
- The same shared `shared/media-player.js` is used by popup pending cards, Side Panel, Studio and preview, so no duplicate artwork or component exists. The cover is loaded from the local extension path; no remote image.
- A subtle glow runs only while audio is playing and is disabled under `prefers-reduced-motion`. It is decorative CSS, not a fake audio visualizer.
- **Final branding audit:** all product text, manifest/UI badges, docs, README, release notes, issue templates and public screenshots use **CopyBots Snapper** with no registered-trademark or trademark symbol. The audio-cover artwork was cleaned to remove the old glyph, and all application screenshots were regenerated from the rebranded build. Third-party legal notices remain unchanged.

## 6. Full-page auto-scroll video

**9/9 executed** on the five-band article at Rapid 600 px/s, 1s holds, 720p/30, WebM:

- Starts, scrolls from top, real progress reported (37% at 3s, max scroll 3244).
- Selected sticky nav hidden after first screen.
- Pause freezes both scroll and recording; resume continues from the same position (1556→1763 after 350ms).
- Reaches bottom automatically, auto-saves; warning states the bottom was reached.
- Filename uses `-fullpage-video-`; WebM file 1,298,435 bytes, playable.
- Original scroll (300) and nav visibility restored.
- Five sampled video frames show red, green, blue, gold and purple sections in order; the file contains the actual five bands.
- A separate animated page run produced a 7.246s video; both lazy panels loaded, all reveal cards became visible, original scroll restored, and intro-hold video frames differ (real page animation captured in real time).

**Not executed:** each of the five speed presets individually (Rapid executed; preset mapping and estimates unit-tested), 2/3/5/10s hold combinations, distance-limit and duration-limit infinite-page stops, manual-wheel interruption UI, Cancel-with-confirmation discard, inner scroll-container mode (not shipped), and background-tab throttling measurements. Standard tab video and screenshot suites were rechecked separately.

Sample: `samples/copybots-snapper-fullpage-autoscroll-demo.webm` (real animated-page recording), `samples/autoscroll-animated-frame.png`.

## 7. Screenshots and standard Chrome

- **Exact final installation ZIP acceptance (clean profile, Chrome for Testing 158):** extracted 316-entry ZIP; Settings v2.0.2 loaded; screenshot auto-saved (PNG file created); audio recording auto-saved (MP3, 51,840 bytes); full-page auto-scroll video auto-saved (WebM, 2,412,629 bytes) with bottom-reached warning and scroll position restored to 300; History contained the saved recordings; Studio and Side Panel (Captures/Audio/Video/History/Settings) opened; action popup measured 460×580 with v2.0.2 badge and no brand symbol. This verifies the packaged runtime, not just the source tree.
- Actual action popup: screenshots confirm **460×580**, v2.0.2, five tabs, Side Panel + Full Studio footer.
- Standard branded Chrome 158 loaded v2.0.1 manually via `chrome://extensions → Load unpacked`; v2.0.2 popup screenshots were captured from the actual action popup in Chrome for Testing. Standard Chrome was not re-run for the final 2.0.2 bits.
- A literal OS toolbar-icon click was not automated. The action API opens the same popup document; the popup was measured at 460×580. Chrome 158 removed `--load-extension` for automated branded Chrome.
- Recording tests use Chrome's official `--auto-accept-this-tab-capture` and allowlisted-extension-id test switches because programmatic popup opening does not grant `activeTab`. Shipping code does not use those switches.

## 8. Security, privacy and dependencies

- No remote scripts, CDNs, telemetry, analytics, accounts, eval or remote conversion in runtime files. The only runtime `fetch()` is the same-origin/blob media URL used for waveform decoding.
- `<all_urls>` is retained for arbitrary-site capture/text/picker/full-page/auto-scroll. `activeTab` alone cannot support a persistent Side Panel/Studio controlling an already-open tab. A narrower optional-host design was investigated but not shipped; it would break advertised flows without a redesign.
- Tab targets are resolved through `chrome.tabs.get`, restricted-scheme checks and active-tab checks before capture/recording/messaging. No arbitrary URL is sent to the recorder.
- HTML export sanitizer malicious test passed: script/SVG/iframe/`on*`/`javascript:`/image tags removed; safe content retained.
- Recording media remains local in IndexedDB until saved/discarded; automatic downloads go through Chrome. Saved-preview pruning selects only records with `savedAt`; active/unsaved/failed-save recordings are not pruned by that cleanup.
- No API keys, credentials, signing keys, private paths, browser profiles or personal recordings are in either ZIP. Test-only browser flags are used only by the test launcher; shipping source contains no such requirement.
- **Dependency:** only `@breezystack/lamejs` 1.2.7 (LGPL-3.0) is bundled at runtime. Complete corresponding source at upstream commit `1fb0ef5fa177413107e2e107d054a9b994e3f79c`, full LGPL/GPL texts, artifact SHA, notices and build/replacement instructions are under `vendor/lamejs/`; machine-readable inventory in `THIRD-PARTY-INVENTORY.json`.
- **Limitation:** the exact `lamejs` IIFE is the unmodified npm artifact; a local byte-for-byte rebuild was blocked by the audit toolchain (pnpm lockfile version/esbuild spawn), so reproducibility is documented but not proven. This is disclosed in `vendor/lamejs/SOURCE.md`.
- A private vulnerability-reporting channel is prepared in `SECURITY.md` using GitHub Private Vulnerability Reporting; the repository owner must enable it before publication. No personal email or fake endpoint is published.

## 9. Feature parity

See `FEATURE-PARITY.md` for the per-interface matrix. It marks implemented-but-not-individually-exercised controls honestly.

## 10. Verdict

The core automatic-save pipeline, all four audio outputs, MP4/WebM video, PNG/JPEG/WebP, TXT/Markdown/HTML, custom player, Side Panel, site-scoped element hiding and full-page auto-scroll video are implemented and have executed evidence. The release is not a claim that every preset, error path or interface button was individually automated. Remaining unexecuted paths are listed above and in `ROADMAP.md`; they must not be presented as tested.

**Owner approval and legal/trademark review are required before public distribution.**
