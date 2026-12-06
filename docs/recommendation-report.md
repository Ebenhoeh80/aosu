# Recommendation report: open-source desktop replacement for Aosu (com.glazero.android 5.11.20)

[English](recommendation-report.md) · [Deutsch](recommendation-report.de.md)

> ⚠ Outdated (2026-11-22): the recommendation has been superseded by ADR 0002 and the implemented code. `docs/adr-0002-path-reassessment.md` is authoritative (path A "push events" primary, `smart-aosu-cloud` deferred). This document is kept as a historical draft.

As of: 2026-11-21 · Status: outdated (draft, before implementation) · Sources: APK inventory (REA 6.10.1), two research workers (web search, partly only search snippets)

## 1. Confirmed facts

- The app contains Tuya SDK components: `libThingCameraSDK`, `libThingP2PSDK`, `libthing_security`, `libThingSmartLink`, `assets/thing_uni_plugins`. It also includes Agora RTC/RTM, React Native (Hermes), Getui push and own libraries `libglazero-iot` / `libglazero-security`.
- The manufacturer's Tuya connection is thus confirmed. **Not confirmed** is whether the devices run through the public Tuya cloud or through a proprietary Glazero cloud (HomeBase devices).
- There is no known project and no HA integration specifically for AOSU. An HA community thread (2025) mentions neither RTSP nor ONVIF nor a local API (unverified).

## 2. Project inventory (excerpt, relevant ones first)

| Project | License | Use for us | Note |
|---|---|---|---|
| go2rtc (Tuya source) | check before use | WebRTC stream backend, two-way audio | Smart API: Tuya smart account, Smart Life not supported; cloud API needs the "IoT Video Live Stream" subscription |
| DanEng1982/tuya-rtsp-bridge | MIT (per worker) | Windows installer, RTSP, PTZ via LAN | Activity unclear |
| seydx/tuya-ipc-terminal | MIT (per worker) | Go engine WebRTC to RTSP | Activity unclear |
| tuya/tuya-device-sharing-sdk | MIT (per worker) | Device API, no video | Use with OEM apps unconfirmed |
| Official HA Tuya integration | HA Core | Basis for entities | Camera live stream limited |
| xtend_tuya (HACS) | check | Additional entities | Only if the camera lands in the Tuya account |
| Scrypted Tuya plugin | check | Alternative | Needs its own IoT project |

License information comes from worker reports and must be checked at the source before any reuse.

## 3. Decision rule (70%)

No project demonstrably covers 70% of the target function for Aosu. The streaming projects cover live view, but only if the camera is reachable in a supported Tuya account. That is unverified for Aosu. Events, recordings, device management and pairing are mostly missing.

## 3a. Update after APK and device measurement (2026-11-21)

Details in `apk-findings.md`. Summary: Aosu uses the Tuya SDK with **Glazero's own cloud** (`api.aosulife.com`). During live view there was **no LAN traffic** to the camera or the H1L base station; control and video ran via cloud connections (HTTPS, MQTT-TLS, UDP/relay). The H1L is at a different site and only reachable remotely, so a LAN test is currently not possible. Therefore:

- Path 2 (public Tuya route, go2rtc, Smart Life) is very likely **not** usable for Aosu. This has not been officially checked.
- A local interface on the H1L (Tuya LAN on UDP 6666/6667, TCP 6668) is **unconfirmed** and can only be checked at the H1L's site.

## 4. Ranked paths (updated)

New ranking: (a) documentation and architecture design with an open interface layer (possible now); (b) LAN check of the H1L on site, then a local client if possible (blocked, site access); (c) client against the Glazero cloud only with key extraction (not authorized, legally delicate). The original list follows for traceability.

### Original list

1. **Compatibility test first (high confidence, small effort):** With a real Aosu camera, check whether it is reachable via Smart Life QR/device sharing or go2rtc. The result decides everything else.
2. **If reachable: extend rather than build anew.** Tauri/React desktop client with go2rtc or tuya-rtsp-bridge as stream backend. On the HA side use go2rtc plus xtend_tuya, no own integration.
3. **If not reachable: static APK analysis** of the cloud endpoints and auth flows (JADX, documentation only). Reverse engineering the app keys and the P2P protocol only after separate approval, due to legal risks (ToS, circumvention of protection measures) and lack of verifiability without a device.
4. **Own full reimplementation:** not recommended.

## 5. Open points

- Does the user own an Aosu camera and an account for testing?
- Tuya streaming costs/quotas and ToS regarding third-party clients (official documentation not found).
- Confirm the licenses of go2rtc, xtend_tuya and device-sharing-sdk at the source.
- Check the activity of the MIT projects (last commit).
