# Contributing

CopyBots Snapper is source-available freeware under the owner-approved CopyBots Free Distribution & Brand Protection License. Contributions are welcome, but the project is **not** an OSI open-source project and commercial redistribution is prohibited.

## Before contributing

- Read `LICENSE`, `TRADEMARKS.md` and `THIRD-PARTY-NOTICES.md`.
- Do not add code that uploads captures, recordings or page content.
- Do not add remote scripts, CDNs, telemetry, analytics or obfuscated code.
- Do not add a dependency without documenting its exact version, license, source and why it must be bundled.
- Do not use CopyBots branding in a fork or derivative product name.

## Development

```powershell
node --test --test-isolation=none tests/*.test.js
node tools/verify-extension.mjs
```

Syntax-check runtime JS before submitting. Test in a clean Chrome profile with **Load unpacked**. Use locally generated media only; never commit personal recordings, browser profiles, secrets, tokens or private paths.

## Pull requests

Include:

- a clear description of the problem and the change;
- the affected interface(s): popup, Side Panel, Studio, settings, docs;
- tests run and actual results;
- any new permission or format, with a local-verification note;
- screenshots for UI changes, using generated test data.

Do not claim untested behavior. If a format or platform path could not be verified, state it explicitly.

## Licensing of contributions

By submitting a contribution, you confirm you have the right to contribute it and grant CopyBots permission to distribute it under the project's license. Do not contribute code or assets under a license incompatible with the project's distribution model. Third-party assets must retain their notices.

## Branding

Bug reports and documentation may factually refer to CopyBots Snapper. Forks must use a different product name/logo and must not imply endorsement. See `TRADEMARKS.md`.

## Code of conduct

Be respectful and constructive. Do not publish private data, credentials or recordings in issues, pull requests or test artifacts.
