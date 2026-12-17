# Test- & Qualitätsstand

Dieses Dokument gibt den tatsächlichen, nachweislich gelaufenen Prüf- und Reifegrad von TimeStamps wieder — ohne geschönte Behauptungen.

---

## 1. Ehrliche Reifegrad-Einordnung

- **Entwicklungsstand:** Seit **17.11.2025** aktiv entwickelt; zur Version **`v1.4.0`** (Dezember 2026) vollständig auf PostgreSQL 16 + Redis 7 + eigene `PyJWT`-Auth ohne Fremd-BaaS-Altlasten bereinigt, mit Planer 2.0, Wave-9/10A/10B/11-Modulen (Opt-in `brushed_graphite`, einheitlicher Hell/Dunkel-Modus, BMF-Reisepauschalen-Registry, Audit-Forensik, typisierter Wunschbericht-Builder), Wave-2/3-Erweiterungen (Enterprise Analytics, digitale Prüfprotokolle `TRBS 2121`/`Brandschutz`/`BGB/VOB`/`DGUV V3`, SüdWerk-2Y-Simulation, Capacitor `mobile-wrapper/`, 13 Hilfe-Wizards, NTP-DNS-SSRF-/SNTP-Hardening) sowie **17 einheitlich vertonten Walkthrough-Videos (`01–15` auf GitHub Pages + Fokus-Zoom `16–17` in der App)** ausgeliefert.
- **Praxiseinsatz:** **Bisher kein Langzeit-Praxiseinsatz in einem realen Produktivbetrieb.** Alle Nachweise stammen aus automatisierten Backend-/Frontend-Suiten, Vertragsprüfungen, Alembic-Rehearsal-Proben gegen eine Backup-Kopie, Zero-Leak-Scans sowie Live-Playwright-E2E- und Visual-Proof-Prüfungen gegen die Demo-Instanz.

---

## 2. Verifizierte Prüfbefehle & gemessene Ergebnisse (`v1.4.0`)

### 2.1 Backend (`backend/`)
```sh
python -m tests.contract_check
pytest tests/unit/ tests/compatibility/ tests/security/ -o addopts= -p no:cacheprovider -q
```
- **`contract_check`:** **445 mounted modules, 0 problems**.
- **`pytest` (`v1.4.0`):** `[ausstehend: finaler Wave-4-Lauf]` *(Basis-Stand vor Wave-4-Final-Lauf wird nach Abschluss des End-to-End-Testlaufs mit exakten `passed`/`skipped`/`failed`-Werten eingesetzt).*
- **Alembic-Kette:** Einzelner Kopf **`c0d1e2f3a4b5`** (**54 Migrationen** insgesamt; u. a. `z4d5e6f7a8b9` → `a6b7c8d9e0f1` → `b7c8d9e0f1a2` → `a8b9c0d1e2f3` → `b9c0d1e2f3a4` → `c8d9e0f1a2b3` → `d9e0f1a2b3c4` → `c0d1e2f3a4b5_help_scenarios_wizards.py`), inklusive Rehearsal-Probe auf Backup-Kopie (`run_migration.sh`), Schema-Drift-Prüfung (`check_schema_drift.py`) und DB-Role-Hardening (`harden_db_role.sh`: **13/13 Checks**).

### 2.2 Frontend (`frontend/`)
```sh
npm ci
npm run lint          # eslint --max-warnings 0
npx tsc --noEmit      # TypeScript strict
npm run test:run      # Vitest Unit-Suite
npm run build         # vite build + scripts/check-css.mjs
```
- **Gemessene Ergebnisse (`v1.4.0`):**
  - `npm run lint` (`--max-warnings 0`): `[ausstehend: finaler Wave-4-Lauf]`
  - `tsc --noEmit`: `[ausstehend: finaler Wave-4-Lauf]`
  - `vitest`: `[ausstehend: finaler Wave-4-Lauf]`
  - `npm run build`: `[ausstehend: finaler Wave-4-Lauf]`

### 2.3 Live-Verifikation, Screenshots & Walkthrough-Videos (`--mute-audio`, `1280×720`)
- **Live-Demo Playwright-Audit:** `[ausstehend: finaler Wave-4-Lauf]` (Wave 10A/10B/11, Planer 2.0 und Wave-2/3-Prüfungen laufen vor Release mit `console_errors=0`, `page_errors=0`, `5xx=0`).
- **Walkthrough-Videos:** **17 einheitlich vertonte Studio-Videos (`.webm` / `.mp4`)** in der App (`01–15` direkt auf GitHub Pages + Fokus-Zoom `16–17` `planer-wochenplan` und `planer-serien-phasen`, `1280×720` VP9 + `48 kHz` Stereo Opus).

### 2.4 Sicherheits-, Abhängigkeits- & Zero-Leak-Hygiene-Gate
```sh
python scripts/check_zero_leak.py --mode tree --fail-on-findings
```
- **Abhängigkeiten & Härtung (`v1.4.0`):** Migration auf **`PyJWT[crypto] >= 2.15.1`** (Ablösung von `python-jose`/`ecdsa`), `pydantic-settings >= 2.14.2`, npm-Overrides (`minimatch`, `glob`) mit **0 bekannten `npm audit`-Schwachstellen**, NTP-DNS-SSRF-/DNS-Rebinding-Schutz & SNTP-Validierung (`#48–#52`), ArbZG-§5-Ruhezeit- & Stempeluhr-Modul-Flag-Gates (`#38`, `#42`, `#43`).
- **Ergebnis im öffentlichen Working Tree:** **0 finding(s)** (keine Secrets, privaten IP-Adressen, internen Hostnamen, Cloud-BaaS-Reste, Altmarken, Artefakte oder lokalen Absolutpfade).

---

## 3. Umgesetzte Enterprise-Ausbaustufen & Ausblick

Alle zentralen Bausteine aus `docs/RBAC_MATRIX.md`, Wave 5–11, Planer 2.0 sowie Wave 2/3 sind in **`v1.4.0`** umgesetzt. Die vollständige Nachweismatrix und Fachspezifikationen dokumentieren [`docs/SYSTEM_CHECKLIST_UND_ABDECKUNG.md`](https://github.com/Ralle1976/timestamps/blob/main/docs/SYSTEM_CHECKLIST_UND_ABDECKUNG.md), [`docs/features/planer-2-arbeitsplatz-spec.md`](https://github.com/Ralle1976/timestamps/blob/main/docs/features/planer-2-arbeitsplatz-spec.md) und [`docs/features/PRUEFPROTOKOLLE_CHECKLISTEN_SPEC.md`](https://github.com/Ralle1976/timestamps/blob/main/docs/features/PRUEFPROTOKOLLE_CHECKLISTEN_SPEC.md). Geplante DACH-/EU-Erweiterungen dokumentiert [`docs/DACH_EU_FUTURE_LISTE.md`](https://github.com/Ralle1976/timestamps/blob/main/docs/DACH_EU_FUTURE_LISTE.md).
