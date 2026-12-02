# Troubleshooting

## The Side Panel or Studio says Chrome has not been invoked

Chrome's `activeTab` permission is granted by a real user invocation on the target tab. Open the toolbar popup **on that tab**, then start the capture/recording from the popup, or use the popup once to authorize the tab before using the Side Panel/Studio. An automation flag, bookmark or script does not grant this permission in the shipping extension.

## The start button is disabled

Possible causes:

- A recording is finalizing or saving to Downloads.
- A retained recording is waiting for Retry Save/Save As/Discard.
- The page is a protected Chrome page, Web Store page, PDF or other restricted URL.
- Chrome has not authorized tab capture for the active tab.

The footer/status text explains the current state. Wait for “Saved successfully”, finish the retained recording, or switch to a normal website tab.

## MP4/M4A is unavailable

Chrome may expose the format but fail at runtime, especially on builds without the required native codec. CopyBots reports the failure and retains the original; choose WebM in Settings → Output Formats (audio: WebM/Opus; video: WebM/VP9). A failed MP4 is never renamed to MP4 or silently replaced.

## Download did not appear

- Check Chrome's Downloads page and any download confirmation/policy dialog.
- Check enterprise policies. CopyBots does not bypass them.
- If the download was blocked/interrupted, the recorder shows “Save failed — recording retained”. Use Retry Save, Save As, or Open Preview.
- Check free disk space. Staged media remains until the download succeeds or you discard it.

## Preview says the staged media is no longer available

The bounded preview cache keeps up to 10 recent saved recordings for 7 days. After pruning, the downloaded file still exists. Use **Open file** or **Show in folder**; the history row and download metadata remain.

## No audio in a recording

- Confirm the tab is actually playing digital audio.
- Check that the tab is not muted and Chrome's site audio is allowed.
- If Chrome cannot provide tab audio, the meter stays at −∞ and the app warns. A silent file may still be produced; do not treat silence as proof of microphone failure.
- CopyBots never requests microphone access.

## Full-page capture repeats a sticky header

Select the header with **Select Element to Hide** and apply the selector. Enable **Hide after first screen**. The element appears once in the first viewport and is hidden from later slices. If a site overlays content in a way the selector cannot hide, use the selector for an ancestor/container or hide it in the site's own UI.

## Full-page capture fails or never finishes

- Some pages block content scripts, use cross-origin frames, infinite scroll or exceed the canvas/storage safety limit.
- Cancel from the UI and try a visible capture or a smaller region.
- Ensure the target tab remains the active tab in its window; Chrome does not allow capturing a different tab silently.
- Reload the page and retry.

## Element picker does not appear

- Ensure the page is a normal website (not `chrome://`, the Web Store or a protected PDF).
- The Side Panel remains open while picking; press Escape to cancel.
- If a site blocks injected content scripts, use a selector in the CSS field and Apply, or use the popup/Studio.

## Theme does not match another interface

Themes use shared storage and a system preference. Open the interface after changing the theme, or wait a moment for synchronization. If Chrome itself is forced into high contrast, site styles may differ.

## Recordings disappear after closing a UI

The recorder lives in the offscreen document; closing a controller must not stop it. Reopen any interface and check the recording banner/pending card. If Chrome restarted or the offscreen context crashed, the app attempts to recover staged chunks; a partial file is marked clearly.

## Files contain a “(1)” suffix

Chrome's `uniquify` conflict policy adds a suffix rather than overwriting. This is intentional.

## Uninstall and data loss

Uninstalling removes extension storage/IndexedDB according to Chrome. Files already saved in Downloads are not deleted. Export important files before uninstalling.

## Reporting a bug

Use the GitHub bug-report template and include Chrome version, OS, interface mode, format selected, what you expected, what happened, and whether a download was involved. Do not attach private recordings or personal data.
