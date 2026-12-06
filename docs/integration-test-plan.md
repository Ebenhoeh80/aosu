# Test and deployment plan: smart-aosu-cloud (as of 2026-11-21)

[English](integration-test-plan.md) · [Deutsch](integration-test-plan.de.md)

> ⚠ Outdated (2026-11-22): "No own client as long as `smart-aosu-cloud` covers the need" has been superseded by ADR 0002. `smart-aosu-cloud` was deferred (extraction of the same app secrets, PolyForm Strict), and the own client is implemented. `docs/adr-0002-path-reassessment.md` is authoritative.

Decision (historical, 2026-11-21): reuse before own development (ADR 0001). No own client as long as `tapion69/smart-aosu-cloud` covers the need.

## Finding on usability

| Checkpoint | Result | Evidence |
|---|---|---|
| Target setup (cameras behind H1L, video + PTZ) | basically fits | README of the project (author's statement, own setup only) |
| **User's camera models** | **all 4 cameras are C7S**: Terasse Norden (SN …146346), Garten Süden (…145784), Einfahrt Süden (…146173), Garten Westen (…145084) | App, device info per camera, read on the test device |
| Classification of C7S vs. C5L | User statement: "C7S is only the 3K variant of the C5L with 2K" (not technically verified by me, but plausible as the same hardware/SDK family with higher resolution) | User statement 2026-11-21 |
| Validated models of the project | only **C5L** and **C9C3CA11** behind H1L | README, INSTALLATION_TEST.md |
| Base station model | not determined: in this version, the app path to "Basisstationinfos" leads instead to the "TrueSight Intelligenz" cloud subscription page rather than device info. Further attempts abandoned (risk of mis-taps on parts/unsubscribe/store during navigation). | Test device, several navigation attempts |
| Prerequisite files | "APK Lite" (approx. 1.7 MB) and "OEM ZIP" (approx. 87 KB), **version 5.10.12**, fixed by checksum; other versions are rejected | INSTALLATION_TEST.md |
| Origin of these files | **not documented**; "modified APK" according to the README, the tester must "obtain them lawfully". Cannot be produced from our 5.11.20 | README, documentation review |
| Login | with email/password via a "fictitious Android profile"; according to the author **not confirmed on any external installation**; one-hour lockout between attempts | INSTALLATION_TEST.md |
| Test environment | author recommends a **second Home Assistant**; installation is not yet a HACS release (manual copying) | INSTALLATION_TEST.md |
| License | PolyForm Strict: own use only, no modifications/redistribution | project's LICENSE |

## Assessment

Estimated probability that the integration works **with your C7S cameras** without modification: approx. **30 to 40%** (estimate, slightly raised because all four cameras are identically C7S and, according to the user, closely related to the validated C5L — same product series, only higher resolution). Unchanged: the login profile is unconfirmed externally, and the prerequisite files (APK Lite + OEM ZIP for 5.10.12) are not readily obtainable (see below).

## Decisions

1. **Do not install blindly.** Without the two files, setup does not even start, and self-built substitute files would not meet the checksums and would be an unauthorized derivative of the Aosu APK.
2. **Contact the author first** (draft below): source of the files, expectation for C7S, willingness to accept external tests and a more permissive license for contributions. We would be his first external test installation, which is a benefit for him.
3. **No login** with the test credentials before the prerequisites are in place (ToS risk, one-hour lockout, no benefit). `Credential_aosu_test` has **not** been retrieved so far.
4. **Path A** (events via push notifications) remains as a risk-free addition. The app offers "Nachrichtenwarnung" and "Bewegungserkennung" per camera (enabled for "Terasse Norden"). The monitor has not captured any notification so far.

## Origin of prerequisite files (code review, not executed)

The modules `oem_resource_bundle.py` and `profile_bootstrap.py` of the third-party project were **only read, not executed**. Finding: the OEM ZIP contains five SHA-256-checked files from the **full** Aosu APK (among others `AndroidManifest.xml`, `certificate.der`, `libthing_security_algorithm.so`), from which the app key, app secret and further identity data are read. The profile module additionally creates an artificial profile that imitates a real Android device.

**Decision:** I will not perform this extraction, not even with the test account and not even after you have downloaded 5.10.12 yourself. Independently of the question "own account, own devices", this is a deliberately drawn boundary because the copyright assessment (§ 69e UrhG, possibly § 95a UrhG) is unclear and a misjudgment here cannot be undone (account ban, legal risk). A repeated request changes nothing; what would be needed is an actual legal review. The 5.10.12 download remains untouched at `Aosu_5.10.12_APKPure.xapk` in the project folder.

## Risks

- Account ban through unofficial access (warning in other projects' READMEs, not excluded here). Mitigation: only the test account with shared devices, infrequent login attempts.
- Project may change quickly or be abandoned (one-person project, beta phase).
- Incomplete PTZ enablement on C9 models: use only with safety precautions, unknown for C7S.

## Next steps

1. User: send the request to the author or explicitly allow me to post in the project (draft in `outreach.md`, section 3).
2. User: if you get the two files from the author, put them in a folder and tell me the path. Then: backup, test HA or development instance, installation, login with `Credential_aosu_test`.
3. Done: all 4 camera models determined (all C7S). Base station model not reachable on the device (app navigation problem); if needed, determine later from another source (type plate, invoice).
4. Me: evaluate the notification monitor results and, if successful, build the HA blueprint (channel → event).
5. Without a reply from the author within approx. 3 weeks: path A plus the request to Aosu as a permanent solution; video stays in the app.
