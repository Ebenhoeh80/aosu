# Ecosystem integration: from the Aosu client to a Tuya platform

[English](ecosystem-integration.md) · [Deutsch](ecosystem-integration.de.md)

This document records which parts of the project are deliberately kept brand-independent and where the boundary to Aosu-specific code lies. Nothing here delays the primary Aosu client — these are decisions that choose the more generic variant at equal effort.

## What is already brand-independent

| Building block | Location | Status |
|---|---|---|
| Tuya LAN frame format (magic bytes, CRC, framing) | `crates/tuya-lan-protocol` | **Own crate**, knows nothing about Aosu/Glazero, only the open Tuya protocol. Any Tuya-based client (also for other brands) can use it. |
| `Transport` trait, `Device`/`Capability` model | `crates/aosu-core` | Brand-independent: `Device.model`/`Device.kind` are free strings, the `Capability` enum knows no Aosu specifics. |
| Transport registry | `crates/aosu-core/src/registry.rs` | No longer a closed enumeration: `TransportRegistry::register(name, factory)` allows registering another brand adapter without changing core code (no dynamic loading of `.dll`/`.so`, but the same trust model as any other Rust dependency). |
| Passive network diagnostics | `crates/aosu-core/src/diagnostics.rs` | Pure port scan, no Aosu reference. |

## What deliberately remains Aosu-specific

- `CloudTransport` (hostnames `api.aosulife.com`, `Gz-Sign` field names) — that is inherently manufacturer-specific and belongs in `aosu-core`, not in the generic crate.
- The Home Assistant integration (`homeassistant/custom_components/aosu`) deliberately carries the domain `aosu` because it is *the* Aosu client, not a platform. The reusable building blocks underneath it (`aosu-core`, `tuya-lan-protocol`) are nevertheless already structured so that a second HA integration for another Tuya brand could use the same crates.
- `tools/notification_bridge.py` has the Aosu app package ID and channel names hard-wired — that is appropriate because notification formats differ per app; generalizing without a second example would be speculation.

## Planned integration points (not yet implemented, design prepared)

As soon as a `Transport` delivers real media data (`live()` returns more than an error message), the following connections are possible without an architecture change, because `MediaStreamHandle` already exists as its own type instead of being coupled directly to a UI component:

- **go2rtc/Frigate:** `MediaStreamHandle` could describe a locally generated RTSP or WebRTC source that go2rtc/Frigate consume as a standard camera input — no special integration needed, only an adapter that translates the handle into a go2rtc stream configuration.
- **Scrypted:** the same reasoning via its plugin interface.
- **Community device adapters:** a second brand client would need only a new `Transport` implementation plus registration in the `TransportRegistry` — UI and Home Assistant bridge remain unchanged because both work exclusively against `dyn Transport` and `CapabilityReport`, never against a specific brand.

## Deliberately not built now

- True dynamic plugin loading (`.dll`/`.so` at runtime) — high security risk (execution of untrusted native code) for a benefit already achieved by the compile-time registry.
- A generic "Tuya cloud client" abstraction — there is no second cloud provider as a comparison point yet; that would be speculation rather than generalization from observation.
