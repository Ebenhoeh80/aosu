# Roadmap

[English](ROADMAP.md) · [Deutsch](ROADMAP.de.md)

See `docs/architecture.md` for the rationale behind the phase structure (built according to confirmed/presumed/unknown per layer).

## Phase 0 — project skeleton (complete)

- [x] Rust workspace with `crates/aosu-core` (transport trait, capability model, mock/local/cloud transport skeletons, diagnostics module) — 19 unit tests.
- [x] **`crates/tuya-lan-protocol`**: generic, brand-independent Tuya LAN framing extracted as a standalone, reusable crate (5 tests including a property test). See `docs/ecosystem-integration.md`.
- [x] Transport **registry** instead of a closed enum: `TransportRegistry::register(name, factory)` allows third-party code to register own transports without changing core code.
- [x] Tauri+React+TypeScript+Vite+Tailwind app skeleton under `app/` with device list and diagnostics view against mock data — 7 Vitest tests, Playwright smoke test.
- [x] Home Assistant custom component skeleton under `homeassistant/custom_components/aosu/` (config flow, camera/binary_sensor/sensor platforms against a mock backend) — 3 pytest tests for the pure Python logic.
- [x] Push notification bridge (`tools/notification_bridge.py`) — 6 pytest tests.
- [x] CI pipeline (`.github/workflows/ci.yml`): Rust tests, frontend tests+E2E, Python tests, HA lint.
- [x] Own Git repository initialized, MIT-licensed.

## Phase 1 — without protocol secrets (in progress)

- [x] `LocalTransport` skeleton: port reachability, generic Tuya frame encoding/decoding (unit-tested, public format).
- [x] `CloudTransport` skeleton: real hostnames, data types based on observed fields, clean `CredentialsRequired` return value.
- [x] Wire up the diagnostics button in the UI (`run_network_diagnostics`, part of the diagnostics center).
- [x] Rust build verified locally (see resolved blocker below) — full workspace including Tauri/WebView2 builds, 17/17 tests green, Clippy clean.
- [x] **Real cloud login + device inventory + firmware query** (2026-11-26): `crates/aosu-core/src/transports/cloud/client.rs` reads the AOSU API with signature/encryption material extracted at runtime from the user-provided APK. Live smoke test against the own account: HTTP 200, `errno=0`, 5 devices, 5 firmware versions. Credentials and sessions stay in RAM only; the Android app's pinning experiment is **not** required for this path.
- [x] **Read-only cloud event feed** (2026-11-26): `/v1/event/getImageList` was checked live with `sn[]` + `count` (`errno=0`, fields `data.list[].timeInfo.begin/end`, `eventType`, `uniformType`, `aiVision`, `sn`). Normalization permits only known categories; image URLs, event IDs and AI payloads are discarded. The test account currently returned 0 rows — the endpoint is confirmed, real event contents are not. Unit tests check time formats and mapping without live data.

## Phase 2 — dependent on external decisions

- [ ] Real `LocalTransport` authentication — blocked by the lack of a way to obtain `local_key`. The read-only cloud detail endpoint `/v1/dev/getInfoBySn` was checked on 2026-11-26 with four serial number variants and four parameter names: consistently `errno=1`, no key field is reachable there.
- [x] **Official Tuya cloud adapter created and wired up** (2026-11-26): `crates/aosu-core/src/transports/tuya_cloud.rs` uses only an own IoT project of the user (`client_id`/`client_secret`), HMAC-SHA256 signature, tokens and the documented OpenAPI endpoints. Accounts are linked via "Link App Account"; no secrets from the AOSU APK. Live URL (HLS), DP commands, PTZ payloads and cloud playback are implemented and unit-tested, but **not live-verified**; capabilities are reported as available only after a successful real call. The signature follows the official canonical form (sorted query including `grant_type=1`, lowercase body hash). Two-way talk refers only to a `tuya://` source created locally by the user in go2rtc; the app stores the base URL and stream name, never credentials. PTZ is locked by default and needs a successful STOP test; recordings need a public HTTPS callback URL.
- [ ] Tuya OEM adapter from the AOSU identity fields (`countryCode`, `tuyaUsername`, `tuyaUid`) as an **optional, user-approved** path: it requires OEM app credentials from the APK and consent to Tuya use (account/ToS risk) — not enabled without an explicit user decision. The official adapter above is the legally clean alternative.

## Event pipeline (complete, 2026-11-22)

First real push notification from an Aosu camera received and expanded into a complete normalization pipeline verified in parallel in two languages — see `docs/event-pipeline.md` for the mapping table and the correction finding (channel name does not reliably predict content).

- [x] `tools/event_pipeline.py`: normalized event vocabulary (`MotionDetected`…`UnknownVendorEvent`), text-based classification with confidence level, raw data never discarded — 16 tests.
- [x] `crates/aosu-core/src/notification_pipeline.rs`: the same rules in Rust, parity tests against the same cases — 11 tests.
- [x] `EventKind` extended with `Vehicle`, `Package`, `IntercomCall`; `wire_name()` translates into the canonical vocabulary for everything consumer-side.
- [x] `Event.metadata`: raw data/confidence/classification note, never discarded, also in the Rust model.
- [x] **Real end-to-end proof**: `crates/aosu-core/tests/real_data.rs` reads an anonymized but otherwise unchanged real recording; the same file also tests the Python side (`tests/test_ha_push_log_backend.py`).
- [x] `NotificationLogTransport` (registry name `push-log`): reads the JSONL file, selectable in desktop settings (path field appears automatically).
- [x] Home Assistant "Notification-Bridge" mode: `binary_sensor.py` creates motion and tamper sensors per observed camera from the same file — the first HA path working with real data, not just mock.
- [ ] Known gap: HA reads by polling, no real push from the file into HA.
- [ ] Not yet observed: whether other channels (`lowpower.v2`, `dismantle.v2`, `call.v2`) also carry the camera name in the text, and whether more specific keywords (person/vehicle/package) actually occur in practice.

## Event Platform (complete, 2026-11-22)

The event pipeline, taken as the most mature production feature, was expanded into a complete, persistent platform — explicitly *no* further protocol/auth/transport research, but depth on real data. Rationale/schema see `docs/event-pipeline.md` section "Event Platform: persistent store".

- [x] **Persistent event store**, two languages, same schema, schema versioning documented and checked fail-safe: `crates/aosu-core/src/event_store.rs` (SQLite via `rusqlite`, 18 tests) and `tools/event_store.py` (stdlib `sqlite3`, 10 tests including parity against the real fixture).
- [x] Idempotent ingestion (dedup via content hash), query with filters (camera/type/time period/full-text) and pagination, device activity, local analytics (today/by camera/by type/14-day history), export (JSON/CSV), configurable retention (by age and/or row count) — survives app restarts.
- [x] `NotificationLogTransport` converted to the store (previously: file re-parsed on every call, no persistence). `rusqlite::Connection` is not `Sync`, but the `Transport` trait requires it — store encapsulated internally with a `Mutex`.
- [x] `Transport` trait extended with `query_events`/`event_analytics`/`device_activity`/`export_events`/`apply_event_retention`, default implementation `Unsupported` for transports without an event store (Mock/Local/Cloud/Kestrel) — no `Option<&EventStore>` downcasting needed, mutex access remains fully encapsulated in `NotificationLogTransport`.
- [x] Tauri commands (`query_events`, `device_activity`, `event_analytics`, `export_events`, `apply_event_retention`) without mock fallback — an error here usually means "transport has no store", not "no Tauri runtime", and should not be obscured by invented demo figures.
- [x] New app area **"Event Platform"** (`app/src/EventPlatform.tsx`): timeline with filter/search/pagination, device activity, analytics (14-day bars), export buttons (JSON/CSV as file download), retention controls — honestly shows `ErrorNotice` when the active transport (e.g. Mock) has no store, instead of empty/invented data.
- [x] Complete test coverage: 7 new Rust unit tests in `notification_log.rs` for the trait extension, 10 new Python tests, 6 new Vitest tests (`EventPlatform.test.tsx`), 1 new Playwright E2E test (honest error state in mock mode), 4 new `api.ts` tests (no silent mock fallback).

## Product development phase (parallel to phase 2, not blocked by it)

Goal: a complete user journey against mock devices, regardless of the outcome of phase 2.

- [x] **Device inventory**: search, filters (manufacturer/status), sorting, grouping by manufacturer, status overview (`app/src/DeviceInventory.tsx`).
- [x] **Device detail**: overview/**Media & Control**/diagnostics/transport/events/notifications/metadata tabs; unknown fields are explicitly shown as "unknown" instead of hidden (`app/src/DeviceDetail.tsx`). The media tab calls real Tauri commands; if the transport does not support them, an honest error message appears instead of an invented stream or motion.
- [x] **Event history**: timeline, search/severity/type filters, grouping of consecutive identical events (`app/src/EventHistory.tsx`).
- [x] **Notification center**: severity filter, read/unread, acknowledgement workflow (`app/src/NotificationCenter.tsx`).
- [x] **Diagnostics center**: capability report + network scan + runtime info, JSON export (`app/src/DiagnosticsCenter.tsx`, `aosu_core::DiagnosticsBundle`).
- [x] **Settings**: real transport switching via the registry, including session-only configuration for `cloud` and `tuya-cloud` (no password/`client_secret` on disk); sections without a real backing are explicitly marked "not yet implemented" rather than hidden (`app/src/Settings.tsx`).
- [x] **Onboarding**: guided introduction (what is real/simulated/experimental), skippable, once only (`app/src/Onboarding.tsx`).
- [x] **Offline mode**: `app/src/api.ts` falls back to mock data for inventory, events, notifications, transport list and diagnostics; the entire app including E2E tests runs without any Tauri runtime. Media, commands and event platform calls deliberately have **no** mock fallback and show real errors.
- [x] **Error handling**: `ErrorNotice` component (explanation + likely cause + suggestion) instead of raw error messages.
- [x] **Mock ecosystem expanded**: 6 devices across all health states (Healthy/Degraded/Offline/Unsupported/PartiallySupported), simulable network failure (`MockTransport::simulate_network_failure`).
- [x] **Multi-vendor validation**: a second, deliberately fictional manufacturer "Kestrel Labs" (`crates/aosu-core/src/transports/vendor2_mock.rs`), implemented independently, reachable via the registry as `kestrel-mock` — proves the architecture boundary without a real second device.
- [x] **Real installable Windows build verified**: `npx tauri build` produces both an MSI (`aosu-desktop_0.1.0_x64_en-US.msi`, 5.7 MB) and an NSIS installer (`aosu-desktop_0.1.0_x64-setup.exe`, 3.7 MB), built locally via the GNU toolchain workaround. "Install and try it without a development environment" is therefore really possible, not just `npm run dev`.
- [ ] Accessibility: baseline present (semantic roles, `aria-label`, keyboard-operable tabs/buttons), no systematic screen reader/contrast audit.
- [ ] Assignment of individual devices to their own transport (currently: one global active transport for the whole app).

## Security checks (as of 2026-11-21)

- `npm audit`: 0 vulnerabilities (after upgrading vite/vitest/@vitejs/plugin-react, see commit history).
- `cargo audit`: 0 vulnerabilities (CVE level). 3 notices about unmaintained/unsound transitive dependencies of Tauri/wry itself (`chrono`, `proc-macro-error`, `glib`), no fix available upstream — outside our control, carried along as information in CI.

## Known blockers

| Blocker | Impact | Workaround |
|---|---|---|
| ~~MSVC build tools missing, installation requires admin elevation~~ **resolved** | — | Workaround instead of MSVC: `winget install BrechtSanders.WinLibs.POSIX.UCRT --scope user` (no admin needed) + `rustup toolchain install stable-x86_64-pc-windows-gnu` + `rustup default stable-x86_64-pc-windows-gnu` + project-local `.cargo/config.toml` with MinGW linker path. Thus the full workspace including Tauri/WebView2 builds locally. CI still uses native MSVC on `windows-latest`. |
| ~~No GitHub remote configured~~ **done 22.11.2026** | — | `origin` = `https://github.com/Ebenhoeh80/aosu` (public); PR #14 with read-only cloud transport merged on 26.11., all checks green |
| No own Tuya IoT project / no linked accounts | The official Tuya adapter compiles and is unit-tested but not live-verified | User creates an IoT project and links the app accounts via "Link App Account"; secrets stay session-only |
| No public HTTPS callback URL / no local go2rtc / no STOP test | Cloud recordings, two-way talk and PTZ remain blocked even with a Tuya project | Optionally set `callbackBase`, `go2rtcBase` and `ptzEnabled` only after a successful STOP test |
| No release tag and no release workflow | Releases cannot be triggered autonomously | Releases only via tag `v*` after manifest check; infrastructure must be created first |
