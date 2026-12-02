# Installation

## Requirements

- Google Chrome 116 or newer (Chrome 158 is the primary tested build). The optional Quick Popup button inside Side Panel/Studio/Settings requires Chrome 127+; on Chrome 116–126 it is disabled and the toolbar icon remains the supported way to open the popup.
- A desktop operating system supported by current Chrome.
- Enough free disk space for Chrome's Downloads folder and temporary IndexedDB staging.

## Load the unpacked extension

1. Obtain `CopyBots-Snapper-v2.0.2.zip`.
2. Extract it to a permanent folder. The folder must contain `manifest.json` at its root; do not point Chrome at the ZIP itself.
3. Open `chrome://extensions`.
4. Turn on **Developer mode** (top-right).
5. Click **Load unpacked** and select the extracted folder.
6. Pin **CopyBots Snapper** from the Extensions menu.
7. Open a normal website tab and click the toolbar icon.

Do not move or delete the folder while Chrome is using the unpacked extension.

## First recording

1. Open the popup on the tab whose audio/video you want.
2. Choose **Audio** or **Video**.
3. Choose a duration preset (or Manual), format and quality.
4. Press **Start**.
5. Stop from the popup, Side Panel or Studio, or let the duration limit stop it.
6. The file is finalized, encoded if necessary, saved automatically to Chrome's Downloads folder, and confirmed. The recorder becomes ready again.

If Chrome asks for a capture permission, accept it. The extension never requests microphone access.

## Side Panel

Open it from:

- the popup footer → **Side Panel**;
- Full Studio header → panel icon;
- Settings header → **Side Panel**.

The Side Panel is Chrome's native side panel, not an injected overlay. Chrome may require a user gesture to open it; use one of the buttons rather than a script or bookmark.

Starting a recording from the Side Panel may require the extension to have been invoked on the target tab first. If Chrome reports that the extension has not been invoked, open the popup once on that tab and start from there. The recorder then remains shared across all three interfaces.

## Permissions

Chrome will list `activeTab`, `tabs`, `scripting`, `downloads`, `storage`, `tabCapture`, `offscreen`, `clipboardWrite`, `sidePanel` and access to all sites. The broad host access is required for full-page capture and page-content extraction on arbitrary sites. See [PRIVACY.md](PRIVACY.md).

## Updating

Replace the extracted folder contents with the new version, then click **Reload** on `chrome://extensions`. Settings and history are stored in extension storage; recordings are staged in IndexedDB. Back up important downloads independently.

v2.0.1 settings migrate automatically to v2.0.2 defaults, including enabling automatic saving once. A later explicit “manual save” preference is preserved.

## Uninstalling

Removing the extension removes its extension storage and IndexedDB data according to Chrome. Files already saved in Downloads are **not** deleted. Export or save anything you need before uninstalling.

## Enterprise / managed Chrome

Chrome policies may block unpacked extensions, require publisher verification, disable `tabCapture`, or force download confirmation. CopyBots respects those policies; it does not attempt to bypass them. Ask your administrator if capture or downloads are blocked.

## Troubleshooting

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md).
