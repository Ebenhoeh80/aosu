# aosu-desktop – Release-Hinweise

[English](RELEASE_NOTES.md) · [Deutsch](RELEASE_NOTES.de.md)

## v0.1.1 – 2026-12-02

**Wartungsrelease.** Keine funktionalen Änderungen; dieses Release liefert den aktuellen Abhängigkeits- und Toolchain-Stand.

### Geändert

- RustCrypto-Stack auf `md-5` 0.11, `sha2` 0.11, `hmac` 0.13, `aes` 0.9 und `cbc` 0.2 aktualisiert.
- Frontend-Tests verwenden `jsdom` 31 und Node 24.
- Redundante `.en.md`-Duplikate entfernt; die englische Dokumentation bleibt in `README.md`, `CHANGELOG.md` und `RELEASE_NOTES.md`, mit deutschen `.de.md`-Gegenstücken.

### Prüfung

- Rust: 95 Unit-Tests und 1 Real-Daten-Test bestanden; `cargo fmt` und `cargo clippy -D warnings` sauber.
- Frontend: `npm ci`, `tsc --noEmit` und 58 Vitest-Tests bestanden.

### Installation

Wie bei v0.1.0: Quellstand oder Build aus diesem Tag verwenden. Für die Desktop-App `cargo build --workspace` und `npm run build` im `app/`-Verzeichnis ausführen. Für Home Assistant das Verzeichnis `homeassistant/custom_components/aosu` als benutzerdefinierte Integration einbinden (Mock-Backend).

## v0.1.0 – 2026-11-29

**Erstes Release.** Alle Manifest-Versionen stehen auf `0.1.0`; es gibt keinen Versionssprung gegenüber dem letzten `main`-Stand. Die UI ist ohne echte Kamera, ohne Cloud-Konto und ohne gelösten `local_key` vollständig nutzbar – Gerätebestand, Ereignisse, Benachrichtigungen, Diagnose und Einstellungen arbeiten gegen simulierte Geräte.

### Echt verifiziert

- Aosu-Cloud: Login, Geräteliste (5 Geräte) und Firmware-Abfrage (5 Versionen), `errno=0`. Zugangsdaten und Session-Tokens bleiben nur im RAM; keine Geheimniswerte im Repository.
- Ereignis-Endpunkt `/v1/event/getImageList`: `errno=0`, auf dem Testkonto `count=0`. Bild-URLs, Event-IDs und KI-Payloads werden verworfen.
- `push-log` liest echte lokale Push-Aufzeichnungen.
- CI-Lauf `46163782592` für Commit `4549f22` grün (Rust, Frontend, Python, HA-Lint, CodeQL).

### Nicht live verifiziert

- Der offizielle Tuya-Cloud-Adapter ist implementiert und unit-getestet, aber ohne Live-Autorisierung geprüft. Livebild, Gegensprechen, DP-Befehle, PTZ-Payloads und Cloud-Playback bleiben gesperrt, bis ein autorisierter Adapter und ein STOP-Test vorliegen.
- Aufnahmen benötigen eine öffentlich erreichbare HTTPS-Callback-URL; Gegensprechen eine lokale `go2rtc`-Quelle.
- Es gibt bewusst keine erfundenen Demo-Medien und keinen erfundenen Befehlserfolg.

### Installation

Quellstand oder Build aus diesem Tag verwenden; `docs/ROADMAP.md` beschreibt die nächsten Schritte. Für die Desktop-App: `cargo build --workspace` und `npm run build` im `app/`-Verzeichnis. Für Home Assistant das Verzeichnis `homeassistant/custom_components/aosu` als benutzerdefinierte Integration einbinden (Mock-Backend).
