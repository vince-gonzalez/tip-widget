# Changelog

All notable changes to `@f-keys/tip-widget` are documented here. This project follows [Semantic Versioning](https://semver.org).

## [0.1.1] — 2026-07-16

### Added
- README status badges (npm version, license, size, zero-dependencies, zero-network).
- `SECURITY.md` — trust model and a 2-minute self-verification guide (no funds, no keys, no network calls).
- `CHANGELOG.md`.
- `publishConfig.access: public`.

### Changed
- Packaging polish only. No runtime code changes; `<tip-stream>` behavior is identical to 0.1.0.

## [0.1.0] — 2026-07-16

### Added
- Initial release of the `<tip-stream>` web component.
- Multi-method tip QR: crypto via BIP-21 (bitcoin, ethereum, litecoin, dogecoin, bitcoincash, monero, solana) + fiat links (PayPal, Cash App, Venmo, Ko-fi, custom).
- Shadow-DOM encapsulation, `theme` (dark/light) and `accent` theming, inline JSON config.
- Client-side SVG QR rendering, copy-URI, and a `tip-select` event.
- Zero runtime dependencies; bundled MIT QR encoder (© Kazuhiko Arase).
