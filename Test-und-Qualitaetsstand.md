# Test- & Qualitätsstand

Dieses Dokument gibt den tatsächlichen, nachweislich gelaufenen Prüf- und Reifegrad von TimeStamps wieder — ohne geschönte Behauptungen.

---

## 1. Ehrliche Reifegrad-Einordnung

- **Entwicklungsstand:** Seit **17.11.2025** aktiv entwickelt; zur Version `v1.0.0` (Dezember 2026) vollständig auf PostgreSQL 16 + Redis 7 + eigene Auth ohne Supabase-Altlasten bereinigt, UI/Dark-Mode auf semantische `--zr-*`-Tokens harmonisiert, mit großer Desktop-/Vollbild-GPS-Karte, Grün-/Gelb-/Rot-Schwellenwert-Verwaltung sowie Bauakten-Mehrfach-Upload, Gewerke-Ordnern (`ordner`) und GoBD-Storno-Audit-Verlauf ausgeliefert.
- **Praxiseinsatz:** **Bisher kein Langzeit-Praxiseinsatz in einem realen Produktivbetrieb.** Alle Nachweise stammen aus automatisierten Backend-/Frontend-Suiten, Vertragsprüfungen, Alembic-Rehearsal-Proben gegen eine Backup-Kopie, Zero-Leak-Scans sowie Live-Playwright-E2E- und Visual-Proof-Prüfungen gegen die Demo-Instanz.

---

## 2. Verifizierte Prüfbefehle & gemessene Ergebnisse (`v1.0.0`)

### 2.1 Backend (`zeitralle/backend`)
```sh
python -m tests.contract_check
pytest -o addopts= tests/unit/ tests/compatibility/ tests/security/ -q
```
- **`contract_check`:** **370 mounted modules, 0 problems**.
- **`pytest`:** **2003 passed, 74 skipped, 0 failed** (`74 skipped` betreffen datenbank-/Redis-/POSIX-gebundene Integrations-Checks, die getrennt gegen laufende Dienste geprüft werden).
- **Alembic-Kette:** Einzelner Kopf (`z1a2b3c4d5e6`), inklusive verifiziertem `downgrade` (`y1a2b3c4d5e6`) → `upgrade head` (`z1a2b3c4d5e6`), Schema-Drift-Prüfung (`check_schema_drift.py`: `OK`) und SQL-Objektprüfung (`check_sql_objects.py`: `OK`).

### 2.2 Frontend (`zeitralle/frontend`)
```sh
npm ci
npx tsc --noEmit      # TypeScript strict
npm run lint          # eslint --max-warnings 0
npx vitest run        # Vitest Unit-Suite
npm run build         # vite build + scripts/check-css.mjs
```
- **Gemessene Ergebnisse nach letztem UI-Commit:**
  - `tsc --noEmit`: **0 Fehler**
  - `eslint --max-warnings 0`: **0 Warnungen / 0 Fehler**
  - `vitest`: **39 Testdateien / 224 Tests bestanden**
  - `npm run build`: grün inkl. `check-css.mjs` (`OK`, `82.980 Bytes` CSS-Bundle)

### 2.3 Rehearsal-Probe & Live-Smoke
- **Rehearsal auf Backup-Kopie (`rehearsal-db`):** `run_migration.sh`, `downgrade -> upgrade`, `check_schema_drift.py` (`OK`), `check_sql_objects.py` (`OK`), `harden_db_role.sh` (**13/13 Checks**), `e2e_smoke.py` gegen MailHog-SMTP-Sink (**83 passed, 0 failed**).
- **Produktiv-Umstellung:** Migration auf `z1a2b3c4d5e6`, Rolling-Swap und `prod e2e_smoke.py` (**77 passed, 0 failed**); anschließende Frontend-Politur-Rebuilds gegen Produktions- und Demo-Container via `/health` (`200`) und HTTP `200` bestätigt.

### 2.4 Live Playwright E2E- & Visual-Proof (`--mute-audio`, `1280×720`)
- **Playwright E2E-Suite (`npx playwright test --reporter=list`):** **18 sofort bestanden + 1 flaky (`zeiterfassung.spec.ts` im Retry #1 bestanden → 19/19 grün, 0 failed)** gegen die Live-Demo-Instanz inklusive Auth, Rate-Limit, Passwort-Reset, Anträgen, Stempeln+Storno, Mandanten-Einstellungen & Design-Branding-Wechsel (temporäre E2E-Konten direkt im Anschluss deaktiviert).
- **Visuelle Abnahme & Walkthroughs:** **20 aktuelle Live-Screenshots** im Wiki (`images/`) sowie **3 H.264-`.mp4`-Walkthroughs** (`1280×720`, `25 fps`) erstellt und per Frame-Inspektion visuell gegengeprüft.

### 2.5 Zero-Leak-Hygiene-Gate
```sh
python zeitralle/scripts/check_zero_leak.py --mode tree --fail-on-findings
```
- **Ergebnis im aktuellen Working Tree:** **0 finding(s)** (keine Secrets, privaten IP-Adressen, internen Hostnamen, Supabase-Reste, KI-Artefakte oder lokalen Absolutfade).

---

## 3. Bekannte Architektur-Aufgaben für künftige Ausbaustufen

Die Dokumente `docs/RBAC_MATRIX.md` und `docs/OPENAPI_CONTRACT.md` dokumentieren offen geplante Enterprise-Erweiterungen:
1. **Rollen-Konsolidierung:** Vereinheitlichung von `BACKOFFICE_ROLES` und `ADMIN_ROLES` auf eine zentrale Enum-/Helper-Quelle sowie Umsetzung der entkoppelten 3-stufigen Freigabekette (`stempel_pruefer` → `freigeber` → `lohn_uebertraeger`).
2. **Export-Endpunkt-Konsolidierung:** Abgleich von `/analytics/export/datev` und `/lohn-export/*` auf einen gemeinsamen autorisierten Exportpfad.
3. **Maschinen-API-Keys (`zr_live_…`):** Einführung dedizierter API-Keys mit granularen Scopes für automatisierte ERP-/Lohn-Synchronisationen.
