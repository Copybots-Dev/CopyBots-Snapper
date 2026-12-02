# Security Policy

## Reporting a vulnerability

**Private channel:** use GitHub Private Vulnerability Reporting for the official repository:

<https://github.com/Copybots-Dev/CopyBots-Snapper/security/advisories/new>

This channel only works after the repository owner enables **Settings → Code security → Private vulnerability reporting**. Until it is enabled, do not post exploit details publicly; open a minimal issue asking the owner to enable the private channel, without including sensitive details. No personal email address is invented or published here.

Please report security issues privately to the owner through the repository's published security/contact channel. Do not open a public issue with exploitable details, private data, tokens or recordings. If no private channel is published, open a minimal issue asking for a private contact method and do not include the sensitive details.

Include:

- Chrome version and OS.
- Extension version.
- A minimal reproduction using non-sensitive test media.
- Impact and any suggested mitigation.

## Security model

- Manifest V3 extension with no remote code, no CDN scripts, no `eval`, and no account server.
- Screenshots, page text, recordings and encoding stay on the device.
- The offscreen document owns the MediaStream/MediaRecorder and local encoders.
- Downloads use Chrome's downloads API with `conflictAction: 'uniquify'`; enterprise policies and confirmation dialogs are respected.
- HTML export is sanitized: scripts, event handlers, active embeds and unsafe URLs are removed.
- Element/area pickers and content scripts are injected only into user-selected tabs on invocation; restricted Chrome pages are refused.
- Clipboard access occurs only on an explicit Copy page text action.
- No telemetry, analytics, advertising ID or fingerprinting.

## Permissions and broad host access

`<all_urls>` is required for full-page capture and page-text extraction on arbitrary websites. The extension does not use it to observe browsing in the background, inject ads, or exfiltrate data. Users who do not need arbitrary-site capture can disable site access in Chrome's extension settings; capture on disabled sites will fail visibly.

## Third-party code

The bundled MP3 encoder (`@breezystack/lamejs`, LGPL-3.0) is local and unmodified. Its license and source are included in `vendor/lamejs/`. No other third-party runtime library is bundled. See `THIRD-PARTY-NOTICES.md`.

## Data retention

Staged media remains in IndexedDB until saved and pruned, or discarded. Saved preview media is bounded (10 recent sets, 7 days). Downloaded files are managed by Chrome and remain until the user deletes them. Uninstalling removes extension data according to Chrome.

## Status

This security policy applies to the owner-approved v2.0.2 release. No security certification or independent audit is claimed. The private reporting channel must be enabled by the repository owner before it can accept reports.
