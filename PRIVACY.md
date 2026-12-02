# Privacy Policy

**CopyBots Snapper v2.0.2** is a local-first Chrome extension. It has no accounts, no telemetry, no analytics, no advertising, and no cloud processing. The source code can be inspected to verify these statements.

## What is processed, and where

- **Screenshots** are captured by Chrome, stitched and converted locally in extension code, then saved through Chrome's downloads API.
- **Page text** is extracted locally from the active tab. TXT, Markdown and sanitized HTML are generated locally.
- **Audio and video recordings** are captured from the user-selected tab through Chrome's `tabCapture` API. The microphone is not requested.
- **Encoding** (MP3 via the bundled local lamejs encoder, WAV PCM writing, native MP4/M4A through Chrome) runs locally in the extension's offscreen document and pages.
- **Staging** uses IndexedDB (`copybots-snapper-media`) on the user's device. Media chunks and, where applicable, an encoded output are retained until the recording is saved and the bounded preview cache prunes them, or until the user discards them.
- **Settings, capture history and active-recording metadata** are stored in `chrome.storage.local`.
- **Downloads** are handled by Chrome using the user's configured Downloads folder, filename rules, enterprise policies and any confirmation dialogs. CopyBots never bypasses those controls.
- **Nothing is uploaded.** There is no remote conversion, remote storage, account server, telemetry endpoint or third-party analytics. The bundled MP3 encoder executes locally and loads no remote code.

## Permissions

| Permission | Why it is requested |
| --- | --- |
| `activeTab` | User-invoked access to the current tab for capture/recording |
| `tabs` | Source tab metadata, lifecycle, target picker, delayed capture and Side Panel source |
| `scripting` | Full-page capture, page text, element picker, area selection, frameless controls |
| `downloads` | Save/show/open files and confirm download completion |
| `storage` | Local settings, history, active recording state, element selection |
| `tabCapture` | Digital tab audio and video capture |
| `offscreen` | Persistent recording, encoding, image conversion and delayed timers |
| `clipboardWrite` | Explicit “Copy page text” action |
| `sidePanel` | Native Chrome Side Panel interface |
| `<all_urls>` | Existing screenshot and page-text features on arbitrary sites |

`<all_urls>` remains broad because the product captures and extracts content from any website the user chooses. It is not used for background reading, advertising or analytics. Chrome's permission and site-access controls still apply. A future release may request host access more narrowly or on demand if the feature set permits it.

## No accounts or tracking

There is no sign-in, account, subscription, advertising ID, fingerprinting, telemetry or usage analytics. The extension does not transmit captured content, filenames, history, settings or diagnostics anywhere.

## User controls and deletion

- **Discard** removes the staged recording and its local IndexedDB data; it does not delete a file already saved to Downloads.
- **History → Clear history** removes local history rows; saved files remain.
- **Staged recordings** can be discarded from the pending card or preview.
- **Saved previews** are bounded: only the newest saved media sets (up to 10, younger than 7 days) remain staged for in-app playback. Older staged media is pruned; the downloaded files and history metadata remain, and Open file/Show in folder still work.
- **Active and unsaved recordings are never pruned** by the saved-preview cleanup. That cleanup only selects records with a saved timestamp. An in-progress, paused, ready-to-save or failed-save recording remains until it is saved/discarded through the recording lifecycle or the user clears it.
- **`<all_urls>` host access** is used because screenshots, full-page capture, page-text export, the element picker and auto-scroll must operate on whatever page the user invokes the extension on, including pages opened after install. `activeTab` alone is insufficient for a persistent Side Panel/Studio controlling an already-open tab. Narrower optional-host permission is a future candidate but was not shipped because it would break core advertised flows without a redesign.
- **Uninstalling** the extension removes its extension storage and IndexedDB data according to Chrome's behavior. Files already saved in Downloads are **not** deleted.
- Chrome's own download history and file-retention rules are controlled in Chrome.

## Recording responsibility

You are responsible for recording only content you are authorized to capture and for complying with applicable law, website terms, confidentiality obligations and the rights of others. The extension provides a visible recording indicator and does not attempt to hide or bypass Chrome's capture indicators or permission prompts.

## Children

The extension is not directed at children and does not knowingly collect personal information. It has no server-side data collection.

## Changes

Material privacy changes will be documented in `CHANGELOG.md` and the release notes. This policy describes v2.0.2. There is no hosted privacy service to contact; use the official repository's issue tracker for privacy questions that do not contain sensitive information.

## Status

This policy applies to the owner-approved v2.0.2 release. It describes the actual local processing and retention behavior of the package. No independent legal or privacy certification is claimed.
