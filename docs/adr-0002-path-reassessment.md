# ADR 0002: Reassessment — is smart-aosu-cloud really the best path?

[English](adr-0002-path-reassessment.md) · [Deutsch](adr-0002-path-reassessment.de.md)

Status: decided 2026-11-21. Supersedes the prioritization in ADR 0001, section "Update 2026-11-21", **point H**.

## Hard error in the last assessment

I had silently treated `smart-aosu-cloud` as "reuse instead of own development" and thereby implicitly classified it as lower-risk than a self-built client. That is not correct. Checked (read only, `oem_resource_bundle.py`): the integration **extracts exactly the same secrets** (app key, app secret, certificate, native key data) from the full Aosu APK that I had classified as off-limits for an own client. It is third-party code crossing the same boundary, not a path that avoids it. The legal uncertainty (§ 69e/§ 95a UrhG) and the ToS/account-ban risk are **identical**, regardless of who wrote the extraction code. Reuse here lowers development effort, not risk.

## Reassessment of all paths

| Path | Success probability | Effort | Legal uncertainty | Maintainability | Dependencies |
|---|---|---|---|---|---|
| **A. Push notifications → HA event client** | Technically certainly feasible; whether events are sufficient in content is open (so far 0 captured in 55 min, reason unclear: no events or notifications disabled) | small | **none** (own phone, reading own notifications is a standard function, no ToS involvement) | high (only depends on Aosu continuing to send push notifications, which Alexa/Google also need) | Android device with the app, permanently reachable |
| **B. Use smart-aosu-cloud** | 30–40% for video/PTZ, *if* the extraction is performed | small (code exists) | **as high as own development**, see above | **low**: one-person project, 100 commits in 4 days (= high fluctuation, not stability), PolyForm Strict forbids us to fix/fork it ourselves if needed | Author, exact 5.10.12 files, unverified login profile |
| **C. Collaboration with the author** | unclear, quick to ask once, response time cannot be influenced | very small | does not change the legal situation of B, only who writes the code | depends on a single person | — |
| **D. Alternative OSS projects** | none found apart from B and Thingino (different problem, see E) | — | — | — | already researched, no further hits expected |
| **E. Thingino-like local firmware replacement** | listed only for C5L hardware, unconfirmed for C7S; not a cloud client but the opposite (local, no account) | high, hardware risk (bricking), loss of warranty | **low** (flashing one's own hardware is legally clear) | high (active community project) | physical access, misses the stated goal of a "cloud client" |
| **F. Deeper analysis of login/cloud communication** | would anyway end at the extraction boundary again (TLS is encrypted, bypassing pinning needed) | medium–high | increases rather than decreases (pinning bypass is itself a gray area) | — | — |
| **G. Local interface on the H1L** | 0 LAN traffic observed in the test so far | small, but **blocked**: H1L only remote, no physical access | low | — | **depends on you**: access to the H1L |
| **H. Official request to Aosu** | low for an API, but the only way to legally move the boundary | very small | none | — | Aosu's willingness to respond |

## Decision

**Path A becomes the primary, immediately implementable path.** It is the only one that is actually a "working, maintainable, legally unobjectionable cloud client", even if initially only for events, not video. This is not a compromise out of convenience, but the only result that actually meets the stated criteria (effort, risk, maintainability).

**Path B (smart-aosu-cloud) is downgraded from "primary path" to "deferred".** It remains documented but is not pursued until either (a) a real legal assessment of the extraction question exists, or (b) you explicitly decide to bear the risk yourself and I only help with configuration (not participating in the extraction itself). That is unchanged from the last decision.

**Path C (contact the author)** remains as a secondary action but does not change the priority, because it does not solve the core problem (legal situation).

**Video remains unresolved for now.** That is more honest than covering it up with B.

## Next concrete step (no further research)

1. ~~Run the push notification monitor again...~~ **Done, 2026-11-22.** A real motion notification arrived (`event.v2` channel). Confirmed: the text contains the camera name in plain text ("Ereignis vor <Kamera> entdeckt"). **So path A can attribute cameras — the previously open question is answered positively.** Details and two parser bugs found in the process (greedy `key=` regex, closing parenthesis not removed in "String (...)" text): `docs/apk-findings.md`, fix in `tools/notification_bridge.py` (`extract_camera_name`, tests in `tests/test_notification_bridge.py`).
2. Next step: build the HA automation/blueprint (channel + `camera_name` → event entity); that is the actual "cloud client" for events. Still open: whether the other channels (`lowpower.v2`, `dismantle.v2`, `call.v2`) also carry the same camera name in the text — so far only `event.v2` has been observed for real.
3. Video remains open until H1L access (path G) or an Aosu reply (path H) is available.
