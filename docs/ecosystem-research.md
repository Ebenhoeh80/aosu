# Ecosystem research on Aosu (as of 2026-11-21)

[English](ecosystem-research.md) · [Deutsch](ecosystem-research.de.md)

Sources: GitHub search API (repos, README, file tree, commits, issues), web search, Aosu and Home Assistant forums. Codeberg returned HTTP 429 (not evaluated). GitLab returned no relevant hits. Code was read only for evaluation; nothing was adopted.

## Relevant projects

| Project | Content | Status | License | Suitability |
|---|---|---|---|---|
| **tapion69/smart-aosu-cloud** (HA custom integration, Python, French) | Cloud integration for Aosu: login with AOSU email/password, video and PTZ for **C5L and C9C behind H1L** (according to the author "confirmé" in 0.8.10 on the development setup), optional H1L IP for LAN paths, MQTT/KCP/ICE diagnostics | Very active (approx. 100 commits 11.–14.11.2026), 345 files, 57 tests, 4 issues, no releases, version 0.8.13-beta44-rc3. Described by itself as **experimental** and "not validated on a second installation" | **PolyForm Strict 1.0.0**: private/non-commercial use permitted, **no redistribution, no modifications, no derivative works** | Best suited for own use. Not usable as a basis for an own project (license). |
| R0M107/Aosu-API | Empty shell (README, 2 files), roadmap without code. Warns: Aosu ToS forbid unofficial API access, account suspension possible | One tag old | MIT | No use |
| wltechblog/thingino-installers | Alternative firmware (Thingino) for **C5L**, local RTSP after reflashing | Active | – | Different model only, loss of warranty, not relevant to your devices |
| Dicklesworthstone/franken_surveillance_system | Rust research project, names "AOSU P1 Max" as a test candidate | Active | NOASSERTION | No Aosu protocol knowledge apparent |
| idn-kop/AOSUNLOCKER, aosudh, remaining hits | Same name, unrelated | – | – | Irrelevant |

Forums (confirmed): Aosu staff say battery cameras support neither ONVIF nor RTSP nor NAS/NVR, and video is accessible only via the app or the local aosuBase. No reply from Aosu to the request for an integration or API. No reports of account bans (only a warning in the R0M107 README). Statements about domains (`api-us/api-eu.aosulife.com`) in an HA forum post come from an AI output and are unsubstantiated; `api.aosulife.com` is confirmed in the APK.

## Important technical findings from smart-aosu-cloud (author's statements, not checked ourselves)

- The video/control layer runs over **Tuya infrastructure** (Thing-4-HTTP-Offer, MQTT `smart/mb/in`, WebRTC with TURN/KCP), while the Aosu cloud supplies the device list and mapping. That matches our measurements (HTTPS, MQTT-TLS, UDP relay).
- The author reads the required app data **at runtime from an APK (version 5.10.12) provided by the user themselves and an OEM ZIP** and supplies no keys in the repository. Other app versions are rejected. We have 5.11.20.
- There are LAN paths for the H1L (ICE/LAN signaling) with an optional private H1L IP. Whether they work without cloud is open.
- Open point from the author: a **standalone C9C** (without H1L) still has no validated video.

## Conclusion for us

The path "use existing project" fulfills the 70 percent rule (video, PTZ, device list for exactly your setup of H1L plus cameras), but **not** as a code base, only for own use. See the update in `adr-0001-client-strategy.md`.
