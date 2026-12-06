# Event pipeline: push notification → normalized event

[English](event-pipeline.md) · [Deutsch](event-pipeline.de.md)

A single source of truth for the mapping rules, implemented independently in Python (`tools/event_pipeline.py`, where `adb` runs) and Rust (`crates/aosu-core`, where desktop/HA consume), with parity tests against the same fixtures. "The same pipeline" here means: the same rules, implemented and verifiable twice — not a single shared binary, since Python (adb access) and Rust (desktop app) are separate processes.

## Important correction finding (2026-11-22)

According to the device, the Android channel name of `event.v2` is "Benachrichtigung über Klingelereignisse" (sounds doorbell-specific). But the text actually observed was "Ereignis vor Garten Süden entdeckt" — generic, **not** "Bewegung erkannt" or "Klingel gedrückt". The channel name therefore does not reliably predict what the text says. The app itself internally distinguishes "Gesamtereignisse" from "BewegungEreignisse" (see the security report in the app) — so there are probably several event subtypes that the channel name alone does not reveal.

**Consequence:** classification runs primarily via the **text content** (specific keywords), with the channel only as a weak fallback hint. Where there is no specific keyword match, we do not speculatively guess "Motion"; instead the uncertainty remains visible in the metadata (`confidence` field).

## Normalized vocabulary

`MotionDetected`, `HumanDetected`, `VehicleDetected`, `PackageDetected`, `DoorbellPressed`, `TamperDetected`, `BatteryLow`, `IntercomCall`, `DeviceOffline`, `DeviceOnline`, `UnknownVendorEvent`.

The last three (`TamperDetected`, `BatteryLow`, `IntercomCall`) are additions to the example list in the task specification, justified by channel names actually read from the device (`dismantle.v2`, `lowpower.v2`, `call.v2`) — omitting them would mean discarding documented information, which the pipeline is explicitly not supposed to do.

## Mapping table

| Channel (`mId`) | Android display name (confirmed, read from device) | Text pattern (confirmed or presumed) | Normalized type | Confidence |
|---|---|---|---|---|
| `event.v2` | "Benachrichtigung über Klingelereignisse" | `Ereignis vor <Kamera> entdeckt` (confirmed, 1 sample) | `MotionDetected` | **low** — generic text, no subtype recognizable |
| `event.v2` | — | contains "Bewegung"/"Person"/"Mensch"/"Fahrzeug"/"Auto"/"Paket"/"Klingel" (never observed yet) | `MotionDetected`/`HumanDetected`/`VehicleDetected`/`PackageDetected`/`DoorbellPressed` depending on match | medium, high only upon real observation |
| `ring.v2` | "Benachrichtigung über Klingel" | arbitrary (channel semantics unambiguous) | `DoorbellPressed` | high (channel name unambiguous) |
| `dismantle.v2` | "Benachrichtigung über demontierte Klingel ohne Erlaubnis" | arbitrary | `TamperDetected` | high |
| `lowpower.v2` | "Benachrichtigung über niedrigen Batteriezustand" | arbitrary | `BatteryLow` | high |
| `call.v2` | "Anruf durch Familie" | arbitrary | `IntercomCall` | high |
| `silence.v2` | "Sofortiges Benachrichtigung-Update" | usually no visible text | `UnknownVendorEvent` | — (function unclear, see `apk-findings.md`) |
| `default.v2` | "Andere nicht eingeordnete Benachrichtigungen" | arbitrary | `UnknownVendorEvent` | — |
| unknown channel | — | — | `UnknownVendorEvent` | — |

`DeviceOffline`/`DeviceOnline` come **not** from push notifications, but from transport/connection observation (already present as `aosu-core::EventKind::Connectivity`/`System`). In this pipeline they remain unconfirmed/unused until a real source for them exists.

## Raw data never discarded

The Python normalization (`tools/event_pipeline.py`) and the persistent store (`StoredEvent.raw_json`) carry the complete raw block (channel, title, text, `key`, timestamp). The Rust `Event` from `crates/aosu-core/src/notification_pipeline.rs`, by contrast, contains only selected metadata (`channel`, `raw_text`, `confidence`, `classification_note`, `event_id`) — the complete raw block remains in the JSONL file or the store. Unknown channels or text patterns produce `UnknownVendorEvent`, never a discarded event.

## Integration point: JSONL file

`tools/notification_bridge.py --jsonl-out <Pfad>` writes one normalized event per line (appending). Both the Home Assistant integration (`binary_sensor.py` in "Notification-Bridge" mode, `push_log_backend.py`) and the desktop client (`NotificationLogTransport`, registry name `push-log`, selectable in settings) read the same file — no shared process, but the same data source and format.

## Canonical vocabulary in the Rust core

`aosu-core::EventKind` uses short, Rust-idiomatic variants internally (`Motion`, `Person`, `Vehicle`, `Package`, `Doorbell`, `LowBattery`, `Tamper`, `IntercomCall`). For everything consumer-side (Tauri DTOs, later also logs), `EventKind::wire_name()` translates these into the canonical vocabulary above (`MotionDetected`, `HumanDetected`, …). This is a deliberate naming-convention difference between the languages, not a silent deviation — secured by its own test (`device::tests::wire_name_matches_the_canonical_vocabulary_from_event_pipeline_doc`).

## Verified parity (as of 2026-11-22)

- `tools/event_pipeline.py::normalize()` and `crates/aosu-core/src/notification_pipeline.rs::normalize()` are verified independently against the same test cases (same channels, same keywords, same confidence levels).
- `crates/aosu-core/tests/real_data.rs` reads a **real recording, anonymized only in the camera name** (`tests/fixtures/real_capture_anonymized.jsonl`) — the same file is also under `tests/fixtures/` for the Python side (`test_ha_push_log_backend.py`). Parity is thus checked not only against synthetic cases but against real device data.

## Event Platform: persistent store (as of 2026-11-22)

The event pipeline normalizes individual lines; the **event store** turns them into a durable, queryable history. Two independent but schema-identical implementations, each with its own SQLite file per process (no shared write access needed, since both sides can re-read the same JSONL source independently):

- Rust: `crates/aosu-core/src/event_store.rs` (`rusqlite`, `bundled` feature) — used by the desktop client via `NotificationLogTransport` (registry name `push-log`), which creates the SQLite file `<jsonl-pfad>.sqlite` next to the JSONL source.
- Python: `tools/event_store.py` (standard library only, `sqlite3`) — same schema, independently verified against the same real fixture (`tests/test_event_store.py`).

### Schema versioning

Constant `SCHEMA_VERSION = 1` (both languages). The `schema_meta` table holds exactly one row with the version the file was created with. When opening an existing file, the stored version is checked against the constant:

- if it matches, the file opens normally.
- if it does not match, opening **fails loudly** (no silent migration, no risk of data loss through automatic schema changes) — no migration logic currently exists. A future schema change must either (a) increase `SCHEMA_VERSION` and add an explicit migration function per language, or (b) remain backward-compatible (new, optional columns only).

### Data model (`StoredEvent` / `events` table)

| Field | Meaning |
|---|---|
| `id` | Unique ID derived deterministically from the raw content of the line (hash) — makes repeated ingestion of the same JSONL file idempotent (`INSERT OR IGNORE`), no duplicate on restart. |
| `timestamp_ms` | Timestamp in milliseconds since epoch. |
| `event_type` | Canonical type from the vocabulary above. |
| `channel` | Android channel name (raw value, for diagnostics). |
| `camera_name` | Camera name, if known (`None`/`null` possible). |
| `confidence` | Classification confidence ("high"/"low"/…, see mapping table). |
| `classification_note` | Free-text rationale for the classification (e.g. "generic text, defaulted"). |
| `raw_json` | The complete original line — never discarded, not even for an unknown `event_type`. |

Feature set (identical in both languages, see tests): ingestion with dedup and error report (`inserted`/`duplicates`/`malformed`, including error text samples), query with filters (camera, type, time period, full-text search) and pagination, device activity (events per camera, last seen, categories), analytics (today, by camera, by type, 14-day history), export (JSON, CSV), retention (delete by age and/or maximum number of rows).
