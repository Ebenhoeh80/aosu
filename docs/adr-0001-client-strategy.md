# ADR 0001: Strategy for an Aosu/H1L "cloud client"

[English](adr-0001-client-strategy.md) · [Deutsch](adr-0001-client-strategy.de.md)

Status: decided 2026-11-21 · User's goal: a stable, maintainable, legally defensible client; reverse engineering is not an end in itself.

## Context (documented)

- App = Tuya SDK with **Glazero's own cloud** (`api.aosulife.com`), login and signatures using app keys in native libraries (`apk-findings.md`).
- In the test, live view ran via cloud connections (HTTPS, MQTT-TLS 8883, UDP relay) with no LAN traffic to the camera/H1L.
- Official third-party integration according to the app and the manufacturer's forum: **only Alexa and Google Assistant** (voice control/smart display). The manufacturer states in the support forum that battery cameras do not support ONVIF/RTSP/NAS/NVR (forum statement, not officially verified).
- No public developer API found. No open-source client or HA integration for Aosu known (HA community threads).
- The app generates push notifications with separate channels: `event`, `ring`, `lowpower`, `dismantle`, `call`, `default` (measured on the test device, all active).

## Evaluated options

Probabilities are my estimates, not measured values.

| # | Option | Evidence | Effort | Maintenance | Risk | Success | Decision |
|---|---|---|---|---|---|---|---|
| A | **Events via push notifications** (HA Companion App "Last notification" + channel ID, optionally a own listener) | channels confirmed on the device; text content not yet | very small | small (depends on notification format) | low, only own app and account | ~85% for event/doorbell/battery | **Yes, first** |
| B | **Official request to Aosu** (API/integration access) and GDPR access/data portability (Art. 15, 20) | no public API known | small | none | none | ~10% API, ~60% some answer/export | **Yes, in parallel** (draft in `outreach.md`) |
| C | **Check the base station locally** (passive, `lan_probe.py`; forum mentions open port 80 on the H1L, unconfirmed) | weak | small, requires site access | depends on the result | low | ~15% usable interface | **Yes, once site is accessible** |
| D | App mirroring (Android device with the official app, screen → RTSP) for live view | technically works, not tested | medium | high (UI automation) | low (unmodified app) | ~60% | Deferred, only if live view in HA is essential |
| E | Alexa/Google as a video path | video only on Echo Show/Nest Hub, no consumer API | n/a | n/a | n/a | <5% | **Reject** |
| F | Tuya path (Smart Life, go2rtc, Tuya cloud project) | Aosu uses its own cloud domain | small | n/a | n/a | <10% | **Reject** |
| G | **Direct client against `api.aosulife.com`** using keys obtained from the app and a recreated signature/login procedure | technically plausible, but only after key extraction | large | **very high** (private API changes without notice, risk of account ban) | **legally unclear** (see below) | ~50% initially, poor long-term | **Not pursued** |

**Correction 2026-11-21, second update:** The classification of `smart-aosu-cloud` as a lower-risk path made here under "option H" was wrong (reasoning and new prioritization in `adr-0002-path-reassessment.md`). Path A (push notifications) is the primary path, not `smart-aosu-cloud`.

## Update 2026-11-21 (after deeper research, `ecosystem-research.md`)

New option **H: use the existing `tapion69/smart-aosu-cloud` integration.** According to the author, it covers video and PTZ for cameras behind an H1L (development setup, not validated by third parties). Time effort: small. Maintenance: with the author; project very active but experimental and tied to APK 5.10.12. Risks: (1) logging in with your Aosu account through a non-official client — the ToS prohibit unofficial access, account suspension is possible; (2) the integration needs its own copy of APK 5.10.12, which you must obtain lawfully; (3) the PolyForm Strict license permits private use only, **no forking, extending or redistribution**. Success probability for your setup (H1L plus cameras): approx. 60% (estimate, due to lack of third-party validation). Therefore: **use rather than rebuild**; an own client would be a duplicate without a licensing basis for reuse and is discarded. The user's decision regarding the account and the risk is still open. Paths A (events via push notifications) and B (request to Aosu) remain as additions without account risk.

## Decision (status before the update)

Architecture "**Aosu Bridge**", built from legal building blocks instead of a recreated cloud protocol:

1. **Events (A):** Android device with the official Aosu app, with the HA Companion App on it. Notifications from the package `com.glazero.android` are translated by channel ID into HA events (motion, doorbell, low battery, tamper). No interference with the app, no protocol knowledge needed.
2. **Official path (B):** request to Aosu and GDPR access/data portability. Draft: `docs/outreach.md`.
3. **Local path (C):** passive check of the H1L on site. Only if it exposes an interface will a `LocalTransport` be built (see `architecture.md`).
4. **Live view (D)** only if A to C do not cover the need.

The transport contract from `architecture.md` remains valid. A `CloudTransport` will only be built if Aosu grants access (B).

## Why not G

This path requires extracting keys from the app's native libraries and imitating the app towards the cloud. To the best of my understanding (not legal advice), this touches: the narrow exception of § 69e UrhG (decompilation only for interoperability, strict purpose limitation; § 69d Abs. 3 covers only observation/testing in normal operation), Aosu's terms of use (breach of contract, account suspension) and § 202c StGB if preparation tools for unauthorized access are created. With your own account and your own devices, criminal liability is unlikely, but the situation is unclear, and the maintenance risk argues against G anyway. **If you are interested in G, a legal assessment is required beforehand.**

## Smallest necessary validation (decision-relevant)

Capture a real Aosu notification and check whether title/text contain the camera and event type (channel IDs are known, text content is not). Without this, it is unclear whether A can distinguish cameras. Procedure: after the next motion event, check the Companion App's "Last notification" attribute in HA, or read it via `adb shell dumpsys notification --noredact` before the message is swiped away.

## Work packages (prioritized)

1. Validate the notification format (small).
2. HA blueprint/automation for channel → event, with a test against a recorded example.
3. Send the request to Aosu (user).
4. H1L LAN check on site.
5. Only then decide on D or `LocalTransport`.
