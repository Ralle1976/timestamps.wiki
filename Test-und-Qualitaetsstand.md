# Test- & Qualitätsstand

Dieses Dokument gibt den tatsächlichen, nachweislich gelaufenen Prüf- und Reifegrad von TimeStamps wieder — ohne geschönte Behauptungen.

---

## 1. Ehrliche Reifegrad-Einordnung

- **Entwicklungsstand:** Seit **17.11.2025** aktiv entwickelt; zur Version `v1.1.0` (Wave 5, Dezember 2026) vollständig auf PostgreSQL 16 + Redis 7 + eigene Auth ohne Fremd-BaaS-Altlasten bereinigt, UI/Dark-Mode auf semantische `--zr-*`-Tokens harmonisiert, mit großer Desktop-/Vollbild-GPS-Karte, Bauakten-Mehrfach-Upload, flexiblen Kundenmerkmalen (`/merkmale`), 12 granularen Mitarbeiterrechten, Konten-Ledger (`+/-`), 4-Quadranten-Leistungen, `X-API-Key` REST-API sowie **13 einheitlich vertonten Walkthrough-Videos (`01–13`)** ausgeliefert.
- **Praxiseinsatz:** **Bisher kein Langzeit-Praxiseinsatz in einem realen Produktivbetrieb.** Alle Nachweise stammen aus automatisierten Backend-/Frontend-Suiten, Vertragsprüfungen, Alembic-Rehearsal-Proben gegen eine Backup-Kopie, Zero-Leak-Scans sowie Live-Playwright-E2E- und Visual-Proof-Prüfungen gegen die Demo-Instanz.

---

## 2. Verifizierte Prüfbefehle & gemessene Ergebnisse (`v1.1.0`)

### 2.1 Backend (`backend/`)
```sh
python -m tests.contract_check
pytest tests/unit/ tests/compatibility/ tests/security/ -o addopts= -p no:cacheprovider -q
```
- **`contract_check`:** **376 mounted modules, 0 problems**.
- **`pytest`:** **2055 passed, 74 skipped, 0 failed** (`74 skipped` betreffen datenbank-/Redis-/POSIX-gebundene Integrations-Checks, die getrennt gegen laufende Dienste geprüft werden).
- **Alembic-Kette:** Einzelner Kopf (`z4d5e6f7a8b9` über `z1a2b3c4d5e6 -> z2b3c4d5e6f7 -> z3c4d5e6f7a8 -> z4d5e6f7a8b9`), inklusive Rehearsal-Probe auf Backup-Kopie (`run_migration.sh`), Schema-Drift-Prüfung (`check_schema_drift.py`: `ERGEBNIS: OK`) und DB-Role-Hardening (`harden_db_role.sh`: **13/13 Checks**).

### 2.2 Frontend (`frontend/`)
```sh
npm ci
npm run lint          # eslint --max-warnings 0
npx tsc --noEmit      # TypeScript strict
npm run test:run      # Vitest Unit-Suite
npm run build         # vite build + scripts/check-css.mjs
```
- **Gemessene Ergebnisse nach Wave-5-Abschluss:**
  - `npm run lint` (`--max-warnings 0`): **0 Fehler / 0 Warnungen**
  - `tsc --noEmit`: **0 Fehler**
  - `vitest`: **42 Testdateien / 234 Tests bestanden (0 failed)**
  - `npm run build`: grün inkl. `check-css.mjs` (`OK index-k2bS5k_0.css, map-CcXJxNtP.css`, `88.971 Bytes`)

### 2.3 Live-Verifikation, Screenshots & Walkthough-Videos (`--mute-audio`, `1280×720`)
- **Live-Demo Playwright-Audit:** **27 Desktop- & Mobil-Ansichten**, `console_errors=0`, `page_errors=0`, `5xx=0`, `overflow=0`, mehrstufige visuelle Bildprüfung (u. a. Dreispalten-Drawer, Berechtigungen, Konten-Ledger + Urlaubskonto-Korrekturspalte, Zeitmodelle, Merkmale, Hilfe-Video-Hub) ohne Beanstandungen abgeschlossen.
- **Walkthrough-Videos:** **13 einheitlich vertonte Studio-Videos (`.mp4` & `.webm`)** (`01–13`, `1280×720` VP9 + `48 kHz` Stereo Opus) lokal aus dem Live-System erstellt, per Frame-Check visuell verifiziert und live per `HTTP 200` (`video/webm`) bestätigt.

### 2.4 Zero-Leak-Hygiene-Gate
```sh
python scripts/check_zero_leak.py --mode tree --fail-on-findings
```
- **Ergebnis im öffentlichen Working Tree:** **0 finding(s)** (keine Secrets, privaten IP-Adressen, internen Hostnamen, Cloud-BaaS-Reste, Altmarken, Artefakte oder lokalen Absolutpfade).

---

## 3. Umgesetzte Enterprise-Ausbaustufen & Ausblick

Alle früher offenen Hauptpunkte aus `docs/RBAC_MATRIX.md` (12 granulare Berechtigungen, Abteilungsisolation, Konten-Ledger `+/-`, flexible Kundenmerkmale, Mitarbeiter-Lebenszyklus-Historie, 4-Quadranten-Leistungen und langlebige `X-API-Key`-Zugänge für Pull-/Push-ERP-Syncs) sind produktiv in `v1.1.0` umgesetzt. Neuere Ausbaustufen (Wave 9 `brushed_graphite`, Wave 10B BMF-Reisepauschalen, Wave 11 Audit-Forensik & Wunschbericht-Builder sowie Planer 2.0) dokumentieren [`docs/SYSTEM_CHECKLIST_UND_ABDECKUNG.md`](https://github.com/Ralle1976/timestamps/blob/main/docs/SYSTEM_CHECKLIST_UND_ABDECKUNG.md) und [`docs/features/planer-2-arbeitsplatz-spec.md`](https://github.com/Ralle1976/timestamps/blob/main/docs/features/planer-2-arbeitsplatz-spec.md). Geplante DACH-/EU-Erweiterungen (z. B. Soka-Bau/BUAK/GAV, GAEB X84/X86 und signierte Report-Parameter für kleine lokale KI-Modelle) dokumentiert [`docs/DACH_EU_FUTURE_LISTE.md`](https://github.com/Ralle1976/timestamps/blob/main/docs/DACH_EU_FUTURE_LISTE.md).
