# Test- & Qualitätsstand

Dieses Dokument gibt den tatsächlichen, nachweislich gelaufenen Prüf- und Reifegrad von TimeStamps wieder — ohne geschönte Behauptungen.

---

## 1. Ehrliche Reifegrad-Einordnung

- **Entwicklungsstand:** Seit **17.11.2025** aktiv entwickelt (320 Entwicklungs-Commits bis zum Clean-Room-Export). Enthält alle Module von Wave 1–4 sowie Wave 3C / §12.4 (Kommen/Gehen, Aufträge, Arbeitspläne, Antrags-Gegenvorschläge, Bundesland-Feiertage, Zeitzonen, Bauakte/Außendienst, Abteilungs-RBAC, Stichtag-Tarife, GoBD-Hash-Chain).
- **Praxiseinsatz:** **Bisher kein Langzeit-Praxiseinsatz in einem realen Betrieb.** Alle bisherigen Nachweise stammen aus automatisierten Test-Suites, statischen Vertragsprüfungen, Demo-Seeds und Headless-Browser-Prüfungen.

---

## 2. Verifizierte Prüfbefehle & gemessene Ergebnisse

### 2.1 Backend (`zeitralle/backend`)
```sh
python -m tests.contract_check
pytest tests/unit/ tests/compatibility/ -o addopts= -p no:cacheprovider
```
- **Aktueller Stand (`feat/timestamps-ui-theme`):** **2009 Backend-Tests** sowie **370 mounted modules** (aufbauend auf dem Basisstand aus `docs/QA_DEMO_HILFE_REPORT.md` mit **818 passed**, **70 skipped** datenbank-/Redis-/POSIX-gebundenen Integrations-Checks, **2 deselected**, **0 failed**).
- Abgedeckte Bereiche umfassen u. a. `DEMO_MODE`-Isolation (`password-reset-confirm` → `403`, `seed_demo.py` Produktions-Guard), Mandanten-Branding & WCAG-AA-Kontrastprüfung, GPS-/OSM-Geofencing & RBAC-Redaction, ArbZG-/§ 3b-Berechnungen, 45-Paar-Regel-Matrix, GoBD-Soft-Storno, Hash-Chain-Integrität, `event_timezone`-Verarbeitung, IDOR-/Abteilungs-RBAC-Härtung sowie Gegenvorschläge.

### 2.2 Frontend (`zeitralle/frontend`)
```sh
npm ci
npm run lint          # eslint --max-warnings 0
npx tsc --noEmit      # TypeScript strict
npm run test:run      # Vitest Unit-Suite
npm run build         # vite build + scripts/check-css.mjs
```
- **Gemessene Ergebnisse (`feat/timestamps-ui-theme`):** `tsc --noEmit` (0 Fehler), `eslint --max-warnings 0` (0 Warnungen), `vitest` (**223 Frontend-Vitest-Tests** bestanden, erweitert gegenüber dem Basisstand von 10 Testdateien / 56 Tests), `vite build` + CSS-Bundle-Check (`check-css.mjs`) grün.

### 2.3 Playwright Visual- & Interaktions-Proof (`1280×720` & `390×844`)
- Geprüft auf Desktop (`1280×720`) und Mobile (`390×844`) ohne horizontale Überläufe (`scrollWidth === clientWidth`) und ohne JS-Page-Errors:
  - `InfoTooltip`: Pointer- vs. Fokus-Trennung, Kontrast `~4.83:1` (`text-gray-500`), Escape/Outside-Click und Viewport-Clamping.
  - `/hilfe`: Vollständige deutsche Dokumentation, Suchfilter (`ArbZG` → 3 Treffer), Akkordeon-Interaktion und Direktlinks.
  - `DEMO_MODE` Login & 1-Klick-Rollen-Anmeldung (*Mustermann Bau GmbH* → `/dashboard`).

### 2.4 Zero-Leak-Hygiene-Gate
```sh
python zeitralle/scripts/check_zero_leak.py --mode all --fail-on-findings
```
- Erzwingt im Clean-Room-Export `Ralle1976/timestamps` Freiheit von Secrets, privaten IP-Adressen, internen Hostnamen und absoluten lokalen Rechnerpfaden.

---

## 3. Bekannte Architektur-Aufgaben aus den Vertragsaudits

Die Dokumente `docs/RBAC_MATRIX.md` und `docs/OPENAPI_CONTRACT.md` benennen transparent offene Struktur-Refactorings für die nächste Enterprise-Ausbaustufe (auf Basis `main @ 9fc9a15`):
1. **Rollen-Konsolidierung:** Vereinheitlichung von `BACKOFFICE_ROLES` und `ADMIN_ROLES` auf eine zentrale Enum-/Helper-Quelle sowie Umsetzung der 3-stufigen Freigabekette (`stempel_pruefer` → `freigeber` → `lohn_uebertraeger`) mit `erfasst_eigene_zeit` als Rechtebündel.
2. **Export-Endpunkt-Konsolidierung:** Abgleich von `/analytics/export/datev` und `/lohn-export/*` auf einen einzigen autorisierten Exportpfad ohne parallele Berechtigungslogik.
3. **Maschinen-API-Keys (`zr_live_…`):** Einführung dedizierter API-Keys mit Scopes (z. B. `payroll:read_approved`) zur Ablösung menschlicher Admin-JWTs im ERP-Sync.
