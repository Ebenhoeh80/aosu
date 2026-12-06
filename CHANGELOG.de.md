# Changelog

[English](CHANGELOG.md) · [Deutsch](CHANGELOG.de.md)

## [Unreleased]

### Hinzugefügt

- Französische (`README.fr.md`) und spanische (`README.es.md`) READMEs. Die Sprachleisten aller README-Fassungen verlinken jetzt English, Deutsch, Français und Español.

### Geändert

- Entwurfsdokumente in `docs/` sind jetzt englisch-primär: `docs/<name>.md` ist die maßgebliche Fassung, die deutschen Originale bleiben als `docs/<name>.de.md` erhalten, und beide verlinken aufeinander. Die englischen Fassungen sind maschinell übersetzt und warten noch auf eine Prüfung durch Muttersprachler.

## [0.1.1] - 2026-12-02

### Geändert

- RustCrypto-Stack auf `md-5` 0.11, `sha2` 0.11, `hmac` 0.13, `aes` 0.9 und `cbc` 0.2 aktualisiert; die MD5-Hex-Ausgabe und der AES-CBC-Code nutzen jetzt die APIs aus digest 0.11 und cipher 0.5.
- Frontend-Testumgebung auf `jsdom` 31 und Node 24 aktualisiert, wie von jsdom 31 vorausgesetzt.
- Redundante Duplikate `README.en.md`, `CHANGELOG.en.md` und `RELEASE_NOTES.en.md` entfernt. `README.md`, `CHANGELOG.md` und `RELEASE_NOTES.md` sind die kanonischen englischen Dateien; die deutschen Gegenstücke bleiben `.de.md`.

### Prüfung

- Rust: `cargo test -p aosu-core -p tuya-lan-protocol --all-features` (95 Unit-Tests und 1 Real-Daten-Test), `cargo fmt --all -- --check`, `cargo clippy -p aosu-core -p tuya-lan-protocol -- -D warnings`.
- Frontend: `npm ci`, `npx tsc --noEmit` und `npm test` (13 Dateien, 58 Tests).

## [0.1.0] - 2026-11-29

### Hinzugefügt

- Erstes Release aller Manifest-Versionen (`0.1.0` in `crates/aosu-core`, `crates/tuya-lan-protocol`, `app/src-tauri` und `app/package.json`).
- Vollständige Produktoberfläche: Gerätebestand, Medien- und Steuerungs-Tab, Ereignisverlauf, Benachrichtigungs- und Diagnose-Zentrum, Einstellungen mit Transportwechsel. Nicht unterstützte Aktionen melden ehrlich einen Fehler statt einen erfundenen Stream oder Befehl zu zeigen.
- `crates/aosu-core`: `Transport`-Trait, Capability-Modell, Mock-/Local-/Cloud-Transports, plugin-basierte Diagnose und der offizielle Tuya-Cloud-Adapter.
- `crates/tuya-lan-protocol`: markenunabhängiges LAN-Protokoll mit 5 geprüften Tests.
- `app/`: Tauri-React-TypeScript-Shell mit Vitest- und Playwright-Tests.
- HA-Integrationsgerüst, `tools/lan_probe.py` und `tools/notification_bridge.py`.
- Analysen und ADRs (`docs/apk-findings.md`, `docs/architecture.md`, `docs/adr-0001-client-strategy.md`, `docs/adr-0002-path-reassessment.md`), LICENSE (MIT), CONTRIBUTING, SECURITY und CODE_OF_CONDUCT.
- `.github/workflows/ci.yml`: CI für Rust, Frontend, Python und HA-Lint.

### Behoben

- Aosu-Cloud-Transport (PR #14): echter Login, Geräteliste und Firmware-Abfrage gegen die Live-API; Zugangsdaten und Tokens bleiben nur im RAM.
- Tuya-Signatur (PR #17): kanonische URL, lowercase Body-Hash und `grant_type=1` entsprechen jetzt der offiziellen Signaturvorschrift.
- Geräteliste (PR #18): `from=sharing` wird zuerst versucht, bei leerem Ergebnis ungefiltert wiederholt; nackte JSON-Arrays werden akzeptiert.
- `cargo audit` wieder grün: `cookie` 0.18.2 → 0.18.3 (RUSTSEC-2026-0594) und `rusqlite` 0.32 → 0.43 (RUSTSEC-2026-0459). Nur drei dokumentierte Warnungen ohne Fix (`chrono`, `proc-macro-error`, `glib`).
- Review-Follow-ups aus PR #17: unbekanntes `sn` und unbekannte Kategorien werden verworfen statt dem ersten Gerät zugeschrieben zu werden.

### Bekannte Grenzen

- Livebild, Gegensprechen, Aufnahmen, PTZ und Befehle sind verdrahtet und unit-getestet, aber **nicht live verifiziert** (Leserecht auf dem Testkonto, kein go2rtc, keine HTTPS-Callback-URL, kein STOP-Test).
- Der Ereignis-Endpunkt antwortet live `errno=0`, auf dem Testkonto aber `count=0`.
- Keine OEM-Secrets, keine APK-Schlüssel und keine Zugangsdaten im Repository.
- Prüfstand: CI-Lauf `46163782592` für Commit `4549f22` grün (Rust, Frontend, Python, HA-Lint und CodeQL).
