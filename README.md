# aosu-desktop (working title)

[![Sponsor on GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20on%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Donate via PayPal](https://img.shields.io/badge/%E2%9D%A4%20Donate-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Buy Me a Coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)

**Language:** **English** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md)



Independent open-source project (MIT licence) for a Linux and Windows desktop client for Tuya-based camera ecosystems. Aosu is the first supported ecosystem, not the only possible one. Not affiliated with Aosu/Glazero. No source code, graphics or trademarks of the original app are used.

## Status: complete product UI, real data paths for inventory and events; media only with an authorised adapter

**Release v0.1.1 (2 December 2026):** maintenance release with updated dependencies; no functional changes. Details in [RELEASE_NOTES.md](RELEASE_NOTES.md) and [CHANGELOG.md](CHANGELOG.md); German versions in [RELEASE_NOTES.de.md](RELEASE_NOTES.de.md) and [CHANGELOG.de.md](CHANGELOG.de.md).

The application is **fully usable without any real camera, without a cloud account and without a resolved `local_key`** — that is intentional: device inventory, event history, notification centre, diagnostics centre and settings all work against simulated devices. In addition, there are real read-only paths: cloud inventory/firmware and the cloud event feed (`/v1/event/getImageList`; `errno=0` verified live, currently no rows on the test account), as well as `push-log`. Live view, two-way talk, recordings, PTZ and commands are operable in the UI but only take effect with a licensed, verified transport. The official Tuya adapter is implemented and unit-tested, but still **not verified live**. Why real authentication took so long: `docs/adr-0001-client-strategy.md`, `docs/adr-0002-path-reassessment.md`.

### What a new user can do (without hardware)

1. Start the app → the introduction explains what is real and what is simulated.
2. Browse the **device inventory**, filter (manufacturer/status), sort, grouped by manufacturer — including a second, deliberately fictional manufacturer ("Kestrel Labs") to check the architecture.
3. **Click into a device**: overview, **Media & Control**, diagnostics, transport, events, notifications, metadata. The media tab shows only real responses from the active transport; unsupported features appear as errors, never as an invented stream or command.
4. **Event history** with timeline, severity filter and search.
5. **Notification centre**: mark as read, filter by severity.
6. **Diagnostics centre**: capability report, network port scan, export as JSON.
7. **Settings**: switch between the registered transports (`mock`, `kestrel-mock`, `local`, `cloud`, `push-log`, `tuya-cloud`). `push-log` reads real push recordings from a JSONL file and derives events, device activity, analytics and exports from them. For `cloud` and `tuya-cloud`, the password and the Tuya client secret respectively remain in RAM for this session only.

## What works today

| Area | Path | Status (checked 2026-11-26) |
|---|---|---|
| Rust core (`Transport` trait, capability model, diagnostics, registry, event store) | `crates/aosu-core` | 89/89 tests green, 5 live probes deliberately ignored (1 E2E with a real recording) |
| Real cloud login, device list, firmware query and event feed | `crates/aosu-core/src/transports/cloud` | verified live: HTTP 200, `errno=0`, 5 devices, 5 firmware versions; `/v1/event/getImageList` responds with `errno=0` and observed fields (test account: 0 rows). Credentials in RAM only, image URLs/IDs discarded |
| Official Tuya cloud adapter (own IoT project, "Link App Account") | `crates/aosu-core/src/transports/tuya_cloud.rs` | compiles and unit-tested; live, talk, DP commands, PTZ payloads and cloud playback are wired up but **not verified live**. No APK secrets; configuration/token/stream URLs process-local only |
| Reusable Tuya LAN protocol | `crates/tuya-lan-protocol` | 5/5 tests green, brand-independent |
| Desktop app (Tauri + React), complete product UI including the media tab | `app/` | 58/58 Vitest, 7/7 Playwright; offline fallback knows all 6 registry transports; DTOs without mock fallback for live/talk/recordings/commands |
| Home Assistant integration (model + notification bridge) | `homeassistant/custom_components/aosu` | 12/12 tests green |
| Push bridge, event pipeline and store | `tools/notification_bridge.py`, `tools/event_pipeline.py`, `tools/event_store.py` | 44/44 tests green (14 bridge, 16 pipeline, 10 store, 4 LAN probe) |
| Passive LAN diagnostics | `tools/lan_probe.py` | accessible via the UI |

See the respective `README.md` in `app/` and `homeassistant/` for development commands, `docs/ROADMAP.md` for progress and `docs/ecosystem-integration.md` for the platform architecture.

## Contributing: check your own base station over LAN

If you have an H1L on your own network, a passive test helps (read-only and port check, no login, no cloud):

```
python tools/lan_probe.py --listen 120
python tools/lan_probe.py --host <IP of the H1L>
```

Please post results as an issue without serial numbers, MAC addresses or account data.

## Limits

No extraction of OEM app keys, no bypassing of protection mechanisms, no access to other people's accounts or devices. The Tuya adapter uses only an own IoT project and the documented OAuth link "Link App Account"; `client_secret`, tokens, stream URLs and session data stay in RAM and are never logged or stored. Live media remain locked as long as no proven, license-compliant path exists: two-way talk needs local go2rtc, cloud recordings a publicly reachable HTTPS callback URL, PTZ a successful STOP test. See [SECURITY.md](SECURITY.md).

## ❤️ Support this project

<div align="center">

**I develop and maintain this project in my spare time and pay the running costs myself — my time, electricity, tools and IT equipment.**

Sponsoring is voluntary and does not entitle anyone to support, features or response times. Every contribution, however small, helps. Thank you! 🙏

  <img src="https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20on%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors" height="42">
</a>
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Donate%20via%20PayPal-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate via PayPal" height="42">
</a>
  <img src="https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee" height="42">
</a>

</div>

## License

MIT, see [LICENSE](LICENSE). All own findings, documents and scripts in this project are covered by this licence. Third-party projects (e.g. `smart-aosu-cloud`, PolyForm Strict) are only linked and evaluated; their code is not adopted.
