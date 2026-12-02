# aosu-desktop – Release notes

[English](RELEASE_NOTES.md) · [Deutsch](RELEASE_NOTES.de.md)

## v0.1.1 – 2026-12-02

**Maintenance release.** No functional changes; this release ships the current dependency and toolchain state.

### Changed

- RustCrypto stack upgraded to `md-5` 0.11, `sha2` 0.11, `hmac` 0.13, `aes` 0.9 and `cbc` 0.2.
- Frontend tests use `jsdom` 31 and Node 24.
- Redundant `.en.md` duplicates removed; English documentation remains in `README.md`, `CHANGELOG.md` and `RELEASE_NOTES.md`, with German `.de.md` counterparts.

### Verification

- Rust: 95 unit tests and 1 real-data test passed; `cargo fmt` and `cargo clippy -D warnings` clean.
- Frontend: `npm ci`, `tsc --noEmit` and 58 Vitest tests passed.

### Installation

Same as v0.1.0: use the source or a build from this tag. For the desktop app, run `cargo build --workspace` and `npm run build` in `app/`. For Home Assistant, include `homeassistant/custom_components/aosu` as a custom integration (mock backend).

## v0.1.0 – 2026-11-29

**First release.** All manifests are at `0.1.0`; there is no version jump from the last `main` state. The UI is fully usable without a real camera, cloud account or resolved `local_key` – device inventory, events, notifications, diagnostics and settings work against simulated devices.

### Verified for real

- Aosu cloud: login, device list (5 devices) and firmware query (5 versions), `errno=0`. Credentials and session tokens stay in RAM only; no secret values in the repository.
- Event endpoint `/v1/event/getImageList`: `errno=0`, `count=0` on the test account. Image URLs, event IDs and AI payloads are discarded.
- `push-log` reads real local push recordings.
- CI run `46163782592` for commit `4549f22` green (Rust, frontend, Python, HA lint, CodeQL).

### Not live verified

- The official Tuya cloud adapter is implemented and unit-tested but not checked with live authorisation. Live view, two-way talk, DP commands, PTZ payloads and cloud playback stay disabled until an authorised adapter and a STOP test exist.
- Recordings require a publicly reachable HTTPS callback URL; two-way talk requires a local `go2rtc` source.
- There are deliberately no fake demo media and no fake command success.

### Installation

Use the source or a build from this tag; `docs/ROADMAP.md` describes the next steps. For the desktop app: `cargo build --workspace` and `npm run build` in the `app/` directory. For Home Assistant, include `homeassistant/custom_components/aosu` as a custom integration (mock backend).
