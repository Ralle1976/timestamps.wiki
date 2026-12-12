# API-Referenz (`/api/v1`)

Die gesamte REST-API von TimeStamps ist unter `/api/v1` gemountet (`zeitralle/backend/app/api/v1/api.py`). Alle Endpunkte verlangen ein gültiges JWT (`Authorization: Bearer <token>`) außer den expliziten Health-Checks und Kiosk-/Auth-Einstiegspfaden.

- **OpenAPI / Swagger / ReDoc:** In `development` / `staging` / `test` unter `/api/v1/docs`, `/api/v1/redoc` und `/api/v1/openapi.json` aktiv; in `ENVIRONMENT=production` deaktiviert.

---

## 1. Endpunkt-Gruppen im Überblick

| Bereich | Router-Präfix / Wichtige Pfade | Hinweise |
|---|---|---|
| **Health** | `GET /health`, `GET /ready`, `GET /api/health`, `GET /api/v1/ping` | Ohne Auth |
| **Auth, MFA & Passkeys** | `POST /api/v1/auth/{login,admin/login,refresh,logout,demo-login,demo-sandbox}`, `GET /api/v1/auth/me`, `/api/v1/auth/passkeys/*`, `/api/v1/auth/mfa/*`, `/api/v1/auth/change-password` | Refresh-Rotation mit `token_version`; Demo-Endpunkte liefern in `production` `404` |
| **Zeiterfassung & Klonen** | `POST /api/v1/zeiterfassung/clockin`, `GET .../history`, `PATCH/DELETE .../entries/{entry_id}`, `zeiterfassung_meine`, `klonen` | Server-Zeitstempel, GPS-Consent-Pflicht (`422`), GoBD-Storno mit Grund |
| **Kiosk-Terminal** | `POST /api/v1/kiosk/session`, `/api/v1/kiosk/{status,auftraege,stempeln}`, `kiosk_admin` | 4-stellige PIN / Badge; 5-Minuten-Session |
| **Korrekturen & Anträge** | `/api/v1/korrekturen/*`, `/korrekturen/inbox`, `/api/v1/antraege/*`, `POST /api/v1/antraege/{id}/gegenvorschlag` | Inbox-Routen vor Param-Routen gemountet; Gegenvorschlag bei Krankheit gesperrt (`409`) |
| **Urlaub, Abwesenheiten & Kalender** | `/api/v1/abwesenheiten/*`, `/api/v1/urlaubskonten/*` (inkl. `/kollisionen`), `/api/v1/arbeitszeitkalender/*`, `/api/v1/arbeitszeitkonto/*`, `/api/v1/kalender/*` | Bundesland-Feiertagsimport & Betriebsferien |
| **Aufträge, Leistungen & Bauakte** | `/api/v1/auftraege/*`, `/leistungen/*`, `/zeitbuchungen/*`, `/api/v1/auftraege/{id}/bauakte/*` (inkl. `.../annotation`, `.../raw`, `.../lesebestaetigung`) | EXIF-Stripping, `raw_sha256`, Abteilungs-/Kolonnen-Isolation |
| **Außendienst & Regieberichte** | `/api/v1/aussendienst/buchungen/{id}/vorschlag`, `/api/v1/aussendienst/regieberichte/*` (`.../signatur`, `.../pdf`) | Serverseitige VMA-Berechnung; Signatur + PDF |
| **Planung, Schicht & Arbeitspläne** | `/api/v1/planungstafel/*`, `.../monitor/board`, `/api/v1/planung/*`, `/api/v1/schichtplan/*`, `/api/v1/arbeitsplaene/*`, `/api/v1/zertifikate/*` | DSGVO-Whitelist-Monitor (`X-Monitor-Token`); Ruhezeitprüfung |
| **Regeln, Zeitmodelle & Sätze** | `GET /api/v1/regeln/templates`, `POST /api/v1/regeln/simulate`, `.../zeitmodelle/{id}/versionen`, `/api/v1/saetze/*`, `/api/v1/tarif-slices`, `/api/v1/vier-augen/*`, `/api/v1/nachkalkulation/*`, `/api/v1/milog/status` | 45-Paar-Matrix (`422 RULE_CONFLICT`), Stichtag-Slices, Vier-Augen |
| **Monatsabschluss, DATEV & GoBD** | `/api/v1/monatsabschluesse/*` (inkl. `/retro-deltas`, `/festgehalt`), `/api/v1/lohn-export/*`, `/api/v1/datev/*`, `GET /api/v1/export/gobd-z1z2z3`, `/api/v1/audit/*` | `CLOSED_GOBD`-Festschreibung, SHA-256-Hash-Chain (`/audit/verify-integrity`) |
| **ERP-Sync & CSV/Excel-Import** | `POST /api/v1/integrations/orders/{sync,import/vorschau,import}`, `GET .../import/vorlage` | Idempotentes Upsert über `(extern_quelle, extern_id)`; `admin`-JWT |
| **GPS & OpenStreetMap** | `GET/PUT /api/v1/settings/gps`, `GET /api/v1/gps/policy`, `GET /api/v1/gps/schicht-auswertung`, `GET /api/v1/auftraege/geocode`, `/api/v1/auftraege/{auftrag_id}/standorte` | Modulares Geofencing, Nominatim-Proxy, Mehrfach-Pins & RBAC-Sichtbarkeits-Matrix |
| **Design & Kunden-Branding** | `GET /api/v1/branding`, `GET/PUT /api/v1/settings/branding` | 5 Branchen-Presets, WCAG-AA-Prüfung (`>= 4,5:1`) & Markenname; `GET /branding` für alle Mandanten-Nutzer, `PUT /settings/branding` nur `admin` |
| **Compliance & System** | `/api/v1/arbeitsunfaelle/*`, `/api/v1/jarbschg/*`, `/api/v1/gdpr/*`, `/api/v1/data-breach/*`, `/api/v1/branchen/*`, `/api/v1/settings/*`, `/api/v1/cockpit/*`, `/api/v1/inbox/*`, `/api/v1/notifications/*` | SGB VII § 193, Art. 15/33/34 DSGVO |

---

## 2. Beispiel-Request: Stempeln (`POST /api/v1/zeiterfassung/clockin`)

```json
{
  "typ": "kommen",
  "auftrag_id": "uuid",
  "kolonne_id": "uuid",
  "notiz": "Baustellenbeginn",
  "gps_lat": 52.52,
  "gps_lng": 13.405,
  "gps_consent": true,
  "gps_zweck": "Zeiterfassung"
}
```
Antwort (`201 Created`): liefert u. a. `id`, `typ`, serverseitigen `timestamp`, `timestamp_gerundet`, `differenz_sekunden` und bereinigte `notiz` (XSS-sanitized).

---

## 3. Rate-Limits (`slowapi`, Redis oder In-Memory)

| Kategorie | Limit | Beispiel-Endpunkte |
|---|---|---|
| `login` | `5/minute` | `/auth/login`, `/auth/admin/login`, `/auth/demo-login` |
| `password_reset` | `3/minute` | `/auth/change-password`, `/auth/admin/reset-password` |
| `demo_sandbox` | `5/hour` | `/auth/demo-sandbox`, `/auth/demo-sandbox/reset` |
| `token_refresh` | `20/minute` | `/auth/refresh` |
| `clockin` | `10/minute` | `/zeiterfassung/clockin` |
| `kiosk_login` / `kiosk_stempeln` | `30/minute` / `60/minute` | `/kiosk/session` / `/kiosk/{status,auftraege,stempeln}` |
| `create` / `update` / `delete` | `30/min` / `60/min` / `10/min` | Anträge, Aufträge, Zeitbuchungen, Bauakte, Sync, Stornos |
| `export` / `download` | `5/minute` / `30/minute` | DATEV-, Lohn-, Analytics-, Nachkalkulations- & GoBD-Exporte |
| `history` / `admin` | `300/minute` | SPA-Leseabfragen, Cockpit, Backoffice |
| `audit` / `audit_heavy` | `200/minute` / `10/minute` | `/audit/chain` / `/audit/verify-integrity` |

---

## 4. Standard-Fehlersemantik & Enterprise-API-Vertrag (`docs/OPENAPI_CONTRACT.md`)

| Status | Bedeutung |
|---|---|
| `400` | Ungültige Anfrage / fehlende Pflichtdatei |
| `401` | Fehlender, abgelaufener oder widerrufener Token (`token_version`) |
| `403` | Fehlende Rollenberechtigung, Admin-/Prüfer-Stempelsperre, deaktiviertes Modul oder Read-Only-Schreibblockade |
| `404` | Ressource nicht gefunden (inkl. Cross-Tenant-Isolation & Demo-Endpunkte in Produktion) |
| `409` | Zustandskonflikt (`vier_augen_erforderlich`, `satz_ueberschneidung`, festgeschriebener Monat, offene Abschluss-Blocker) |
| `422` | Fachlicher Validierungsfehler (`RULE_CONFLICT` aus 45-Paar-Matrix, fehlender GPS-Consent, `VALID_TO_BEFORE_VALID_FROM`) |
| `429` | Rate-Limit überschritten (`X-RateLimit-*`-Header) |
| `502` / `503` | Externes Zielsystem (DATEV) oder Datenbank nicht bereit |

Für den weiteren Ausbau spezifiziert `docs/OPENAPI_CONTRACT.md` datumsbasierte API-Versionierung (`X-API-Version`), dedizierte Maschinen-API-Keys (`zr_live_…` / `zr_test_…` mit Scopes wie `payroll:read_approved`, `orders:read/write`, `employees:sync`) sowie einheitliche Export-Endpunkte ohne parallele Berechtigungspfade.
