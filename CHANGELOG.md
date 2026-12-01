# Changelog

[English](CHANGELOG.md) · [Deutsch](CHANGELOG.de.md)

## [Unreleased]

## [0.1.0] - 2026-11-29

### Added

- First release of all manifests (`0.1.0` in `crates/aosu-core`, `crates/tuya-lan-protocol`, `app/src-tauri` and `app/package.json`).
- Complete product surface: device inventory, media and control tab, event timeline, notification and diagnostics centres, settings with transport switching. Unsupported actions report an honest error instead of showing a fake stream or command.
- `crates/aosu-core`: `Transport` trait, capability model, mock/local/cloud transports, plugin-based diagnostics and the official Tuya cloud adapter.
- `crates/tuya-lan-protocol`: brand-independent LAN protocol with 5 verified tests.
- `app/`: Tauri-React-TypeScript shell with Vitest and Playwright tests.
- HA integration scaffold, `tools/lan_probe.py` and `tools/notification_bridge.py`.
- Analyses and ADRs (`docs/apk-findings.md`, `docs/architecture.md`, `docs/adr-0001-client-strategy.md`, `docs/adr-0002-path-reassessment.md`), MIT LICENSE, CONTRIBUTING, SECURITY and CODE_OF_CONDUCT.
- `.github/workflows/ci.yml`: CI for Rust, frontend, Python and HA lint.

### Fixed

- Aosu cloud transport (PR #14): real login, device list and firmware query against the live API; credentials and tokens stay in RAM only.
- Tuya signature (PR #17): canonical URL, lowercase body hash and `grant_type=1` now follow the official signing specification.
- Device list (PR #18): `from=sharing` is tried first and repeated without the filter when empty; bare JSON arrays are accepted.
- `cargo audit` green again: `cookie` 0.18.2 → 0.18.3 (RUSTSEC-2026-0594) and `rusqlite` 0.32 → 0.43 (RUSTSEC-2026-0459). Three documented warnings remain without a fix (`chrono`, `proc-macro-error`, `glib`).
- Review follow-ups from PR #17: unknown `sn` and unknown categories are discarded instead of being assigned to the first device.

### Known limits

- Live view, two-way talk, recordings, PTZ and commands are wired and unit-tested but **not live verified** (read-only test account, no go2rtc, no HTTPS callback URL, no STOP test).
- The event endpoint responds `errno=0` live but `count=0` on the test account.
- No OEM secrets, APK keys or credentials in the repository.
- Verification: CI run `46163782592` for commit `4549f22` green (Rust, frontend, Python, HA lint and CodeQL).

### Deutsch

Die vollständige deutsche Fassung steht in [CHANGELOG.md](CHANGELOG.md); beide Dateien beschreiben dasselbe Release.
