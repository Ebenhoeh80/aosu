# Architecture: Aosu desktop client (as of 2026-11-26, after H1L network findings and cloud/Tuya check)

[English](architecture.md) · [Deutsch](architecture.de.md)

## Dual goal: Aosu client and Tuya platform

Every design decision here is checked against two questions: (1) Does this build a working Aosu client? (2) Could the same piece also be the basis of a broader open-source Tuya camera platform? Where both are possible with reasonable extra effort, the more generic variant is chosen — see `docs/ecosystem-integration.md` for the concrete consequences (separate `tuya-lan-protocol` crate, extensible transport registry instead of a closed enum, planned integration points to go2rtc/Frigate/Scrypted).

Principle unchanged: a transport counts as "supported" only once it has been validated. Every layer below separates **confirmed** (directly observed) from **presumed** (derived) and **unknown**.

## 1. Desktop application architecture

```
UI (React, TypeScript, Vite, Tailwind, shadcn/ui)
   |  Tauri commands / events
Core (Rust): device model, event bus, configuration, diagnostics, plugin registry
   |  trait Transport
Transports (interchangeable, see sections 3-4)
```

- **Confirmed:** this is the target architecture already defined in ADR 0001, not a new assumption.
- **Unknown:** none, a pure design decision.
- **Fully buildable today:** project skeleton (Tauri+Rust+React/TS/Vite/Tailwind), CI with lint/test, Vitest+Playwright, complete UI (device list, device detail including media tab, settings, event feed) against a **mock transport implementation** for inventory/events. The media tab deliberately has **no** mock fallback: streams, audio and commands always come from the active transport; otherwise an honest error message appears.

## 2. Abstraction layer: `trait Transport`

```rust
trait Transport {
    fn discover(&self) -> Vec<Device>;
    fn devices(&self) -> Vec<Device>;
    fn events(&self, since: Timestamp) -> Stream<Event>;
    fn live(&self, device: &Device) -> Result<MediaStream, Unsupported>;
    fn talk(&self, device: &Device) -> Result<AudioChannel, Unsupported>;
    fn recordings(&self, device: &Device, range: TimeRange) -> Vec<Recording>;
    fn command(&self, device: &Device, cmd: Command) -> Result<(), Unsupported>;
    fn capability_report(&self) -> CapabilityReport; // pro Fähigkeit: supported/unsupported/unknown
}
```

- **Confirmed:** pure design decision, no external dependency.
- **Buildable today:** complete, including unit tests against a mock implementation.

## 3. Device communication layer (local: H1L)

| | Status |
|---|---|
| H1L reachable, TCP 6668 open (standard Tuya local port) | **Confirmed** |
| RTSP(554)/HTTP(80/443/8080)/MQTT(8883)/8554/8899 closed | **Confirmed** |
| Generic Tuya framing (magic bytes, CRC) accepted at transport level, then immediately closed without a response | **Confirmed** |
| Session state (live view active/inactive) does not change the behaviour | **Confirmed** |
| Cause: protocol/version mismatch (leading hypothesis) vs. manufacturer-specific modification | **Presumed**, not distinguishable |
| Whether media/status access works locally (without cloud) | **Unknown** |
| `local_key` obtainable by lawful, non-destructive means | **Unknown**, no path identified so far |

- **Dependency risk: high** — completely blocked without `local_key`.
- **Buildable today without a key:** `LocalTransport` skeleton that turns the already written and tested frame encoding/decoding (magic bytes, CRC, generic format from `tools/tuya_fingerprint*.py`) into a reusable, unit-tested module and cleanly returns `Unsupported`/`Unauthenticated`. This is real, testable progress without needing the secret.

## 4. Cloud communication layer (Glazero API / Tuya media layer)

| | Status |
|---|---|
| API host `api.aosulife.com`, H5 host `home.aosulife.com` | **Confirmed** (app strings) |
| MQTT-TLS:8883, HTTPS:443, UDP relay during live view, no LAN traffic | **Confirmed** (own measurement) |
| `SignInterceptor` with static salt for the Glazero API signature exists | **Confirmed** (code read; as of 2026-11-26 salt and AES material are read at runtime from the user-provided APK, never written into the repo) |
| Login response contains `sid`, `uid`, `countryCode`, `tuyaUsername`, `tuyaUid` | **Confirmed** (field names from an own read-only login; no values stored) |
| Network security config without pin set, `cleartextTrafficPermitted` only as a basis | **Confirmed** |
| Programmatic `ThingCertificatePinner` actively used in the Tuya SDK layer | **Confirmed** |
| Whether the Glazero layer itself (`api.aosulife.com`) is additionally pinned programmatically | **Unknown**, experiment prepared but (still) not approved/executed |
| Media handshake requires a Tuya SDK session key from the OEM secret | **Presumed for the OEM path** (general Tuya architecture pattern, not verified specifically for Aosu) |
| `/v1/event/getImageList` responds `errno=0` with `data.list[].timeInfo`/`eventType`/`uniformType`/`aiVision`/`sn` | **Confirmed** (own read-only check 2026-11-26; test account currently returns 0 rows) |
| The official Tuya OpenAPI with an own IoT project and "Link App Account" is the legally clean media path | **Confirmed** (Tuya docs 2026-11-26); adapter implemented but not live-verified |

- **Dependency risk: medium** — login, device inventory, firmware and the event feed are really reachable without bypassing pinning. Media and control paths remain unconfirmed via the AOSU API; the Tuya adapter is implemented but not live-checked without an own IoT project.
- **Really working today (2026-11-26):** `CloudTransport` with real signature calculation, login, device list, firmware query and normalized event feed; verified with HTTP 200/`errno=0`, 5 devices and 5 firmware versions. Credentials, session tokens and APK material stay in RAM only; image URLs, event IDs and AI payloads are discarded. `live`, `talk`, `recordings` and `command` still honestly return `Unsupported`. The Tuya identity fields in the login response are a confirmed but not enabled approach for an OEM adapter.
- **Official Tuya adapter (2026-11-26):** `tuya-cloud` in the registry uses only `client_id`/`client_secret` from an own IoT project, HMAC-SHA256, tokens and documented endpoints for live HLS, go2rtc WebRTC, DP commands, PTZ payloads and cloud playback. No APK secrets, no secrets on disk or in the log. Live, talk, recording and command UI are operable through it, but are only to be regarded as "supported" after a successful live check. Constraints: go2rtc for two-way audio, public HTTPS callback URL for HLS keys, PTZ only after a successful STOP test.

## 5. Optional Home Assistant integration layer

- **Confirmed:** HA supports custom components with config flow and entity platforms (standard knowledge, no Aosu-specific risk).
- **Confirmed:** no PTZ entity needed (all four test cameras are C7S without PTZ control in the app).
- **Presumed:** push notifications could feed event entities once the content is confirmed.
- **Unknown:** whether notifications contain per-camera attribution at all (0 of expected ~1/h captured in two measurement windows, cause unclear).
- **Buildable today:** complete HA custom component skeleton (`manifest.json`, `config_flow.py` for account/optional H1L IP, entity platforms `camera`/`binary_sensor`/`sensor`/`light`), wired against the mock transport implementation — installable and testable in a real HA development instance before any real transport exists.

## 6. Plugin architecture

- Design decision, no external dependency risk: registration of further `Transport` implementations via `TransportRegistry` (among others `cloud`, `push-log`, `tuya-cloud`; in future e.g. an official Aosu API if ever granted, or a Thingino-based local client for correspondingly flashed hardware).
- **Buildable today:** trait-object-based registry, configuration selection, documented extension point. The UI only shows real responses from the active transport; unsupported actions appear as errors, not as simulated data.

## 7. Logging and diagnostics

- **Buildable today, high value, no risk:** structured logging (`tracing` in Rust) with a fixed redaction rule (never log credentials/tokens/`local_key` — consistent with `SECURITY.md`). A "diagnostics" button in the UI that productizes the already checked, purely passive probes (`tools/lan_probe.py`: port scan, optional UDP listening) and displays a capability report (`CapabilityReport`).

## Development roadmap: what is buildable today without protocol auth

**Phase 0 — immediately, no external dependency:**
1. Project skeleton (Tauri/Rust/React/TS/Vite/Tailwind), CI, Vitest+Playwright skeleton.
2. `trait Transport` + `CapabilityReport` model, fully unit-tested.
3. Mock transport implementation (fake devices/events) → complete, demonstrable UI.
4. Logging/diagnostics module including redaction rule and "diagnostics" button (port scan productized).
5. Plugin registry skeleton.

**Phase 1 — still without key/secret:**
6. `LocalTransport` skeleton: TCP connect + generic Tuya frame encoding/decoding, unit-tested against the public format, clean `Unauthenticated` return value.
7. `CloudTransport` skeleton: real hostnames, data types according to observed fields, clean `CredentialsRequired` return value.
8. HA custom component skeleton, wired against the mock transport, installable in a development instance.
9. Push notification bridge (path A) as a standalone module that can run independently.

**Phase 2 — dependent on external decisions, not up to me alone:**
10. Real `LocalTransport` authentication — blocked by the lack of a way to obtain `local_key`.
11. ~~Real `CloudTransport` authentication — blocked by the open pinning experiment.~~ **Done 2026-11-26:** login, device list, firmware and event feed run live without bypassing pinning; APK material at runtime only, no secrets on disk.

Phases 0 and 1 are fully implemented and deliver a runnable, testable, demonstrable application. Phase 2 is no longer completely blocked: inventory/events are real; media/commands need either the not-yet-live-verified official Tuya adapter or an explicit user decision on the OEM path.
