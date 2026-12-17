# API-Referenz (TimeStamps FastAPI v1)

Vollständige, direkt aus dem aktiven Router-Mount (`app/api/v1/api.py` + `app/main.py`) extrahierte Übersicht aller **478 OpenAPI-Operationen** (`388` eindeutige Pfade, **74 Tags**).

---

## Grundlagen, Auth & Sicherheit

- **Basis-URL (Standard):** `/api/v1`
- **Authentifizierung:** Bearer JWT (`HS256`, Issuer `timestamps`) über `/api/v1/auth/login` (Mitarbeiter/Kolonne), `/api/v1/auth/admin/login` (getrenntes Admin-Portal), optional WebAuthn-Passkeys (`/api/v1/auth/passkeys/*`) / TOTP-2FA (`/api/v1/auth/mfa/*`) sowie langlebige Maschinen-Schlüssel per Header **`X-API-Key`** (`/api/v1/integrations/api-keys`, SHA-256 gehasht, Scopes `read` / `read_write` / `admin`).
- **Mandanten-Isolation:** Jeder geschützte Datenzugriff filtert strikt nach `tenant_id` (`get_current_tenant_id`).
- **Rate-Limiting:** Login (`5/min` je Client-IP hinter `X-Forwarded-For`), Passwort-Reset (`3/min`), globale Schutzlimits über Redis 7 (`slowapi`).
- **OpenAPI-Schutz in Produktion:** `/api/v1/openapi.json`, `/docs` und `/redoc` sind bei `ENVIRONMENT=production` serverseitig deaktiviert (`None`) und per Nginx mit `404` geblockt.

---

## Inhaltsverzeichnis nach Modulen / Tags

- [Abwesenheiten](#abwesenheiten) (6)
- [Analytics](#analytics) (15)
- [Anträge](#antraege) (9)
- [Arbeitspläne](#arbeitsplaene) (5)
- [Arbeitsunfaelle (MS 15)](#arbeitsunfaelle-ms-15) (8)
- [Arbeitszeitkalender](#arbeitszeitkalender) (6)
- [Arbeitszeitkonto](#arbeitszeitkonto) (6)
- [Audit Log](#audit-log) (10)
- [Auftrags-LV (GAEB)](#auftrags-lv-gaeb) (3)
- [Aufträge](#auftraege) (7)
- [Aussendienst (MS 14)](#aussendienst-ms-14) (6)
- [Auth](#auth) (13)
- [Bauakte (Wave 3A)](#bauakte-wave-3a) (10)
- [Benachrichtigungen & i18n (§12.1 / §12.5)](#benachrichtigungen-i18n-12-1-12-5) (7)
- [BMF-Pauschalen (Wave 10B)](#bmf-pauschalen-wave-10b) (3)
- [Branchen (MS 13)](#branchen-ms-13) (4)
- [Branding](#branding) (1)
- [Client Telemetry](#client-telemetry) (2)
- [Cockpit](#cockpit) (1)
- [Data Breach (DSGVO)](#data-breach-dsgvo) (8)
- [DATEV](#datev) (3)
- [Einstellungen](#einstellungen) (20)
- [Export](#export) (12)
- [GDPR/DSGVO](#gdpr-dsgvo) (10)
- [GPS & OpenStreetMap](#gps-openstreetmap) (9)
- [Health](#health) (4)
- [Hilfe-Szenarien](#hilfe-szenarien) (6)
- [Hinweise (MS 13)](#hinweise-ms-13) (6)
- [Historie & Stichtag (§12.3)](#historie-stichtag-12-3) (3)
- [Inbox & Nachbearbeitung (D1 / §12.2)](#inbox-nachbearbeitung-d1-12-2) (9)
- [Integrationen](#integrationen) (10)
- [JArbSchG](#jarbschg) (6)
- [Kalender](#kalender) (2)
- [Kiosk-Terminal (MS 13)](#kiosk-terminal-ms-13) (5)
- [Kiosk-Verwaltung (MS 13)](#kiosk-verwaltung-ms-13) (7)
- [Kolonnen](#kolonnen) (8)
- [Korrekturen](#korrekturen) (13)
- [Leistungen](#leistungen) (4)
- [Lohn-Export](#lohn-export) (9)
- [Merkmale (Wave 5)](#merkmale-wave-5) (5)
- [MFA](#mfa) (5)
- [MiLoG](#milog) (2)
- [Monatsabschluss](#monatsabschluss) (10)
- [Nachkalkulation](#nachkalkulation) (2)
- [Passkeys (WebAuthn)](#passkeys-webauthn) (8)
- [Pausenautomatik (MS 13)](#pausenautomatik-ms-13) (4)
- [Planung](#planung) (39)
- [Planungstafel](#planungstafel) (24)
- [Prüfprotokolle](#pruefprotokolle) (4)
- [Regeln & Simulator (D2)](#regeln-simulator-d2) (3)
- [Regieberichte (MS 14)](#regieberichte-ms-14) (7)
- [Root](#root) (1)
- [Saetze](#saetze) (12)
- [Schichtplan](#schichtplan) (11)
- [Stundenzettel (MS 13)](#stundenzettel-ms-13) (7)
- [Stundenzettel-Entscheidungen (MS 13)](#stundenzettel-entscheidungen-ms-13) (3)
- [Urlaubskonten](#urlaubskonten) (9)
- [Vier-Augen](#vier-augen) (4)
- [Zeitbuchungen](#zeitbuchungen) (7)
- [Zeiterfassung](#zeiterfassung) (8)
- [Zeitmodelle](#zeitmodelle) (9)
- [Zertifikate (MS 13)](#zertifikate-ms-13) (4)

---

## Abwesenheiten

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/abwesenheiten` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Abwesenheitskatalog + Betriebsferien lesen (Auth, Tenant-Isolation). |
| `POST` | `/api/v1/abwesenheiten` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Katalog-Eintrag anlegen (Admin); doppelter Code → 409 |
| `GET` | `/api/v1/abwesenheiten/betriebsferien` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Betriebsferien lesen, optional auf ein Jahr gefiltert |
| `POST` | `/api/v1/abwesenheiten/betriebsferien` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Betriebsferien anlegen (Admin); Überlappung → 409, falscher Zeitraum → 400 |
| `DELETE` | `/api/v1/abwesenheiten/betriebsferien/{ferien_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Betriebsferien löschen (Admin); unbekannt → 404 |
| `PATCH` | `/api/v1/abwesenheiten/katalog/{code}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Katalog-Eintrag ändern (Admin); unbekannter Code → 404. |

## Analytics

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/analytics/arbeitsnachweis` | Authentifizierter Benutzer (JWT / `X-API-Key`) · Mandant-isoliert | Zeitraum- und Mitarbeiter-Arbeitsnachweis (`json`, `csv`, `xlsx`, `pdf`, inkl. `EFZG > 42 Tage`-Hinweis). |
| `GET` | `/api/v1/analytics/betriebsstatistik` | Authentifizierter Benutzer (JWT / `X-API-Key`) · Mandant-isoliert | Betriebsstatistik: Produktivität, Plan-SOLL vs. Stempel-IST, Rückstellungen, Kolonnen & Monate (`json`, `csv`, `xlsx`, `pdf`). |
| `GET` | `/api/v1/analytics/dsgvo-konformitaet` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert | DSGVO-Konformitätsauswertung (Art. 7 GPS, Art. 17, Art. 33/34, Fotos, PIN, Aufbewahrung; `json`, `csv`, `pdf`). |
| `GET` | `/api/v1/analytics/export/csv` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | CSV-Monatsbericht (Semikolon, UTF-8-BOM, Dezimalkomma). |
| `GET` | `/api/v1/analytics/export/datev` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | DATEV-Lohnartenexport (Normal-/Ueber-/Zuschlagsstunden). |
| `GET` | `/api/v1/analytics/export/pdf` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | PDF-Monatsbericht (offline mit reportlab erzeugt). |
| `GET` | `/api/v1/analytics/fehlzeiten` | Authentifizierter Benutzer (JWT / `X-API-Key`) · Mandant-isoliert | Fehlzeitenstatistik inkl. Krankenquote & Bradford-Faktor (`json`, `csv`, `xlsx`, `pdf`). |
| `GET` | `/api/v1/analytics/feldzeit` | Authentifizierter Benutzer (JWT / `X-API-Key`) · Mandant-isoliert | Feldzeit-Statistik: Baustelle vs. Fahrtzeit (bezahlt/unbezahlt), km, VMA, 3-Monats-Frist & GPS-Quote (`json`, `csv`, `xlsx`, `pdf`). |
| `GET` | `/api/v1/analytics/leistungsnachweis` | Authentifizierter Benutzer (JWT / `X-API-Key`) · Mandant-isoliert | Auftragsbezogener Leistungsnachweis (`laufend`, `abgeschlossen`, `alle` inkl. BMF-VMA). |
| `GET` | `/api/v1/analytics/uebersicht` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | KPI-Kennzahlen + Verlaufsserie fuer Woche oder Monat. |
| `GET` | `/api/v1/analytics/wunschbericht/spalten` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert | Katalog der whitelisted Spalten, Filter und Gruppierungen für den Wunschbericht-Builder. |
| `POST` | `/api/v1/analytics/wunschbericht` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert | Typisierte Wunschbericht-Auswertung (0 Roh-SQL, max. 366 Tage, strikte `tenant_id`-Isolation). |
| `POST` | `/api/v1/analytics/wunschbericht/export` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert | Wunschbericht-Export als CSV, XLSX oder PDF inkl. GoBD-Hinweiskopf. |
| `GET` | `/api/v1/analytics/zeitkarte` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Wochenzeitkarte oder Monatszeitkarte pro Mitarbeiter inkl. Lohn-Vorbereitungs-Summen. |
| `GET` | `/api/v1/analytics/zeitkarte/pdf` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Druckfertiges A4-PDF der Zeitkarte (Rohstempel oder Bewertet) inkl. Unterschriftszeilen. |

## Anträge

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/antraege` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | List all leave requests for current user. |
| `POST` | `/api/v1/antraege` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Create a new leave/absence request. |
| `GET` | `/api/v1/antraege/vorschau-tage` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Preview net working days, holidays, Betriebsferien, and estimated hours. |
| `GET` | `/api/v1/antraege/{antrag_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Get single leave request by ID (own requests only). |
| `PATCH` | `/api/v1/antraege/{antrag_id}/approve` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Approve or reject a leave request (Admin only). |
| `POST` | `/api/v1/antraege/{antrag_id}/gegenvorschlag` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Admin macht Gegenvorschlag (Daten/Typ/Grund); Original bleibt unberuehrt. |
| `POST` | `/api/v1/antraege/{antrag_id}/gegenvorschlag-ablehnen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Besitzer lehnt Gegenvorschlag ab -> Status 'abgelehnt', Originaldaten bleiben. |
| `POST` | `/api/v1/antraege/{antrag_id}/gegenvorschlag-annehmen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Besitzer nimmt Gegenvorschlag an -> Kontingent pruefen, Werte uebernehmen, genehmigt. |
| `PATCH` | `/api/v1/antraege/{antrag_id}/withdraw` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Withdraw a leave request (owner only, only if OFFEN). |

## Arbeitspläne

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/arbeitsplaene/auftraege/{auftrag_id}` | `require_planer_oder_backoffice` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Order workplan: assigned employees, planned hours, crew and schedule slots. |
| `PUT` | `/api/v1/arbeitsplaene/auftraege/{auftrag_id}` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Plan assignment for an order with per-employee department RBAC, conflict check and GoBD audit. |
| `GET` | `/api/v1/arbeitsplaene/mitarbeiter/{mitarbeiter_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Employee workplan: scheduled slots, Schichtplan/time-model target hours, and absences. |
| `PUT` | `/api/v1/arbeitsplaene/mitarbeiter/{mitarbeiter_id}` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Upsert planned workplan slots with RBAC, conflict check and atomic GoBD audit. |
| `POST` | `/api/v1/arbeitsplaene/sync` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Idempotent bidirectional workplan push/sync for ERP/external scheduling systems. |

## Arbeitsunfaelle (MS 15)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/arbeitsunfaelle` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Liste der Unfall-Dokumentationen des Mandanten (neueste zuerst). |
| `POST` | `/api/v1/arbeitsunfaelle` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Neue Unfall-Dokumentation (Status 'erfasst'); Nummer und Meldefrist |
| `DELETE` | `/api/v1/arbeitsunfaelle/{unfall_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Storno statt Loeschung (GoBD) - admin/kolonnenfuehrer mit Pflicht-Grund. |
| `GET` | `/api/v1/arbeitsunfaelle/{unfall_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Einzelabruf: Backoffice-Rollen oder die betroffene Person (Art. 15). |
| `PUT` | `/api/v1/arbeitsunfaelle/{unfall_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Bearbeitung nur im Status 'erfasst' (nach BG-Meldung: Storno + |
| `POST` | `/api/v1/arbeitsunfaelle/{unfall_id}/abschluss` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Abschluss der Doku: erfasst\|gemeldet -> abgeschlossen. |
| `POST` | `/api/v1/arbeitsunfaelle/{unfall_id}/meldung` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | BG-Meldung registrieren: erfasst -> gemeldet (unveränderlich). |
| `GET` | `/api/v1/arbeitsunfaelle/{unfall_id}/pdf` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Melde-PDF herunterladen; erzeugte Bytes werden je Unfall als |

## Arbeitszeitkalender

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/arbeitszeitkalender` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aktiven Kalender + Feiertagsliste des eigenen Tenants lesen |
| `PUT` | `/api/v1/arbeitszeitkalender` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Kalender setzen/aktualisieren (Admin, Upsert); require_admin liest die |
| `POST` | `/api/v1/arbeitszeitkalender/feiertage` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Feiertag anlegen (Admin); Konflikt bei vorhandenem (tenant, datum) → 409 |
| `POST` | `/api/v1/arbeitszeitkalender/feiertage/importieren` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Feiertage einer DACH-Region für ein Jahr importieren (Admin); |
| `DELETE` | `/api/v1/arbeitszeitkalender/feiertage/{datum}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Feiertag löschen (Admin); 404 wenn nicht vorhanden |
| `GET` | `/api/v1/arbeitszeitkalender/feiertagsvorschlag` | Authentifizierter Benutzer (JWT) | Vorschau der Feiertage einer DACH-Region für ein Jahr (ohne |

## Arbeitszeitkonto

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/arbeitszeitkonto/bewegungen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Soll-/Haben-Kontenbewegungen (`auszahlung`, `korrektur`, `uebertrag`, `verfall`) abrufen. |
| `POST` | `/api/v1/arbeitszeitkonto/bewegungen` | `admin` / `sachbearbeiter_lohn` (`require_lohn_schreiber`) · Mandant-isoliert (`tenant_id`) | Ueberstunden-Auszahlung oder Korrektur GoBD-fest buchen (`CLOSED_GOBD` blockiert `409`). |
| `POST` | `/api/v1/arbeitszeitkonto/bewegungen/{bewegung_id}/storno` | `admin` / `sachbearbeiter_lohn` · Mandant-isoliert (`tenant_id`) | Bestehende Kontobewegung per Gegenbuchung GoBD-konform stornieren. |
| `GET` | `/api/v1/arbeitszeitkonto/monat` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Monatssummen (Soll/Ist/Saldo/Urlaub/Krank) aus den arbeitstag-Zeilen. |
| `POST` | `/api/v1/arbeitszeitkonto/recalc` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Berechnet arbeitstag-Tage + arbeitszeitkonto-Fortschritt neu |
| `GET` | `/api/v1/arbeitszeitkonto/tage` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Tagesaggregate des Ist-Abgleichs; ohne user_id die eigenen Tage. |

## Audit Log

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/audit/bereich/{bereich}` | Authentifizierter Benutzer (JWT) | Aenderungshistorie fuer einen konkreten Fachbereich (neueste zuerst). |
| `GET` | `/api/v1/audit/chain` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | Get audit log entries with hash-chain information |
| `GET` | `/api/v1/audit/entry/{entry_id}` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | Get detailed information for a specific audit log entry |
| `GET` | `/api/v1/audit/forensik` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert | Zeitstempel-korrelierte Forensik-Zeitachse inkl. 8 deterministischer Anomalie-Marker. |
| `GET` | `/api/v1/audit/health` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | Quick health check of audit log integrity |
| `POST` | `/api/v1/audit/manual-check` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) | Manually trigger integrity check and log results |
| `GET` | `/api/v1/audit/objekt/{entitaet_typ}/{entitaet_id}` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | Vollstaendige Aenderungshistorie eines Objekts (neueste zuerst). |
| `GET` | `/api/v1/audit/suche` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | Zeitbereichs- & Volltextsuche ueber `audit_log` und `audit_change_history`. |
| `GET` | `/api/v1/audit/verfahrensdokumentation` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert | Dynamische GoBD-/BetrVG-Verfahrensdokumentation (`json` oder `markdown` Download). |
| `GET` | `/api/v1/audit/verify-integrity` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | Verify integrity of the audit log hash-chain |

## Auftrags-LV (GAEB)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `DELETE` | `/api/v1/auftraege/{auftrag_id}/lv` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Alle Leistungs-Zeilen des Auftrags loeschen (z. B. vor Neu-Import). |
| `GET` | `/api/v1/auftraege/{auftrag_id}/lv` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Leistungsverzeichnis-Zeilen des Auftrags (nach Pos-Nr sortiert). |
| `POST` | `/api/v1/auftraege/{auftrag_id}/lv/import` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | GAEB-Datei in das Leistungsverzeichnis des Auftrags importieren. |

## Aufträge

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/auftraege` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | List aufträge of the tenant (optional is_active/status filters). |
| `POST` | `/api/v1/auftraege` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Create an auftrag — admin only. kolonne_id (AUF-023) wird gegen |
| `DELETE` | `/api/v1/auftraege/{auftrag_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Soft delete (is_active=False) — preserves historical data integrity |
| `GET` | `/api/v1/auftraege/{auftrag_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Get a single auftrag. Cross-tenant access returns 404. |
| `PATCH` | `/api/v1/auftraege/{auftrag_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Update an auftrag — admin only (inkl. kolonne_id-Zuweisung). |
| `GET` | `/api/v1/auftraege/{auftrag_id}/stats` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Ehrliche 501: Ist-Stunden pro Auftrag erfordern eine auftrag- |
| `PATCH` | `/api/v1/auftraege/{auftrag_id}/status` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Update auftrag status — admin only. Erlaubte Werte gemäss |

## Aussendienst (MS 14)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/aussendienst/buchungen/{zeitbuchung_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aussendienst-Felder zur Auftragsbuchung; null wenn keine existiert. |
| `PUT` | `/api/v1/aussendienst/buchungen/{zeitbuchung_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aussendienst-Felder speichern (upsert, absent = Feld bleibt). |
| `GET` | `/api/v1/aussendienst/buchungen/{zeitbuchung_id}/vorschlag` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | VMA-Vorschlag aus der Buchungsdauer (R 9.11 LStR). |
| `GET` | `/api/v1/aussendienst/dreimonatsfrist` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Prüft die 3-Monats-Frist für steuerfreie VMA (§ 9 Abs. 4a Satz 6 EStG) inkl. 28-Tage-Reset. |
| `GET` | `/api/v1/aussendienst/status` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Modul-Status fuer alle Rollen (Frontend-Gating ohne 403-Rauschen). |
| `GET` | `/api/v1/aussendienst/vma-pauschalen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Stichtagsversionierte BMF-Verpflegungs- und Übernachtungspauschalen inkl. Aktualitätswarnung. |

## Auth

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `POST` | `/api/v1/auth/admin/login` | Öffentlich / Rate-Limited | Dedicated Admin-Portal login (/admin/login). Rejects non-admin accounts |
| `POST` | `/api/v1/auth/admin/reset-password` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Admin sets a new password for an employee of the own tenant |
| `POST` | `/api/v1/auth/change-password` | Authentifizierter Benutzer (JWT) | Change own password. token_version is bumped (revokes all |
| `POST` | `/api/v1/auth/demo-login` | Öffentlich / Rate-Limited | 1-click role login for DEMO_MODE=true only (404 in production). |
| `POST` | `/api/v1/auth/demo-sandbox` | Öffentlich / Rate-Limited | Creates (or returns active) per-session isolated demo sandbox bound via HttpOnly cookie. |
| `POST` | `/api/v1/auth/demo-sandbox/reset` | Öffentlich / Rate-Limited | Resets caller's private demo sandbox cleanly from the Mustermann template (< 300 ms). |
| `GET` | `/api/v1/auth/demo-status` | Öffentlich / Rate-Limited | Returns whether public DEMO_MODE is active and active per-session sandbox metadata. |
| `POST` | `/api/v1/auth/login` | Öffentlich / Rate-Limited | Employee/team login with email+password. Admin accounts are directed to |
| `POST` | `/api/v1/auth/logout` | Authentifizierter Benutzer (JWT) | Logout: bump token_version -> all refresh tokens of the user are |
| `GET` | `/api/v1/auth/me` | Authentifizierter Benutzer (JWT) | Current identity from the DB row resolved by get_current_user. |
| `POST` | `/api/v1/auth/password-reset-confirm` | Öffentlich / Rate-Limited | Set the new password with the token from the mail. verify_token |
| `POST` | `/api/v1/auth/password-reset-request` | Öffentlich / Rate-Limited | Request a reset link. Always the same 202 answer (no user |
| `POST` | `/api/v1/auth/refresh` | Öffentlich / Rate-Limited | Exchange a refresh token for a new pair. Access tokens are |

## Bauakte (Wave 3A)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/auftraege/{auftrag_id}/bauakte` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Chronologischer Bauakte-Stream (strikt isoliert je Kolonne/Buchung; Lohn/Prüfer 403). |
| `POST` | `/api/v1/auftraege/{auftrag_id}/bauakte/dokumente` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Upload von JPEG/PNG/WebP/PDF mit strikter Magic-Byte-Pruefung, Ordner & Pillow-EXIF-Strip. |
| `DELETE` | `/api/v1/auftraege/{auftrag_id}/bauakte/dokumente/{dok_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | GoBD Soft-Storno eines fehlerhaften Uploads inkl. Audit-Eintrag. |
| `PATCH` | `/api/v1/auftraege/{auftrag_id}/bauakte/dokumente/{dok_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Verschiebt ein aktives Bauakte-Dokument GoBD-nachvollziehbar in einen Ordner. |
| `POST` | `/api/v1/auftraege/{auftrag_id}/bauakte/dokumente/{dok_id}/annotation` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Speichert eingebrannte Foto-Markierungen/DSGVO-Schwaerzung neben unveraendertem Rohbild. |
| `GET` | `/api/v1/auftraege/{auftrag_id}/bauakte/dokumente/{dok_id}/file` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | download_bauakte_file |
| `POST` | `/api/v1/auftraege/{auftrag_id}/bauakte/dokumente/{dok_id}/lesebestaetigung` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | post_lesebestaetigung |
| `GET` | `/api/v1/auftraege/{auftrag_id}/bauakte/dokumente/{dok_id}/raw` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Liefert unveraendertes Rohbild (403 fuer Feldrollen sobald DSGVO-Schwaerzung vorliegt). |
| `POST` | `/api/v1/auftraege/{auftrag_id}/bauakte/eintraege` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | post_bauakte_nachricht |
| `DELETE` | `/api/v1/auftraege/{auftrag_id}/bauakte/eintraege/{eintrag_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | GoBD Soft-Storno statt physischem Loeschen. |

## Benachrichtigungen & i18n (§12.1 / §12.5)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/notifications/live-alerts` | Authentifizierter Benutzer (JWT) | Evaluate active §12.1 alerts (Target reached opt-in, 9:30/9:45/10:00 ArbZG, open punch). |
| `GET` | `/api/v1/notifications/preferences` | Authentifizierter Benutzer (JWT) | get_preferences |
| `PUT` | `/api/v1/notifications/preferences` | Authentifizierter Benutzer (JWT) | update_preferences |
| `POST` | `/api/v1/notifications/push-subscribe` | Authentifizierter Benutzer (JWT) | Register or reactivate browser Web-Push subscription for current user. |
| `POST` | `/api/v1/notifications/push-unsubscribe` | Authentifizierter Benutzer (JWT) | Deactivate Web-Push subscription (never deletes history silently). |
| `POST` | `/api/v1/notifications/test-dispatch` | Authentifizierter Benutzer (JWT) | Trigger test Web-Push or Email fallback (emails strictly blocked in DEMO_MODE). |
| `GET` | `/api/v1/notifications/vapid-public-key` | Authentifizierter Benutzer (JWT) | Return configured VAPID public key (never exposes private key). |

## BMF-Pauschalen (Wave 10B)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/vma/aktualitaet` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Zustand der BMF-Pauschalen für einen Zeitraum (max. 366 Tage) vor Auswertung und Export. |
| `POST` | `/api/v1/vma/aktualitaet/bestaetigen` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Jahres-Bestätigung genau dieses BMF-Tabellenstandes durch den Admin (inkl. Audit-Eintrag). |
| `POST` | `/api/v1/vma/sync` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Lädt einen BMF-Tabellenstand via `BMF_PAUSCHALEN_QUELLE_URL` (`https://`) oder JSON-Upload. |

## Branchen (MS 13)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/branchen/einstellungen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Effective settings of the tenant. Without a settings row the default |
| `PUT` | `/api/v1/branchen/flags` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Overrides single module flags (partial). Unknown keys are rejected with 422. |
| `PUT` | `/api/v1/branchen/preset` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Chooses the preset. Overrides are deleted, preset_gewaehlt_am is set. |
| `GET` | `/api/v1/branchen/presets` | Authentifizierter Benutzer (JWT) | Catalog: presets with their module matrix and the module labels. |

## Branding

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/branding` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aktives Mandanten-Branding inklusive verfuegbarer Presets fuer alle Mandanten-Nutzer. |

## Client Telemetry

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `POST` | `/api/v1/client-errors` | Öffentlich / Rate-Limited (`30/min`) | Batch-Ingest für Mobile-Wrapper- und Client-Fehlerberichte (`202 Accepted`, doppelte PII-Redaktion). |
| `POST` | `/api/v1/telemetry/client-errors` | Öffentlich (optional JWT) / Rate-Limited | Sanitisierte Frontend-Client-Error-Telemetrie mit Breadcrumbs (`202 Accepted`, PII-bereinigt). |

## Cockpit

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/cockpit/kpi` | Backoffice (`admin`, `disponent`, `projektleiter`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Live-Kennzahlen des Backoffice-Cockpits. |

## Data Breach (DSGVO)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/data-breach/list` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Listet alle Datenpannen für den aktuellen Tenant (Admin/Prüfer). |
| `POST` | `/api/v1/data-breach/report` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Meldet eine neue Datenpanne gemäß DSGVO Art. 33. |
| `GET` | `/api/v1/data-breach/{breach_id}` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Ruft die Details einer Datenpanne ab (Admin/Prüfer, nur eigener Tenant). |
| `POST` | `/api/v1/data-breach/{breach_id}/classify` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Klassifiziert das Risiko einer Datenpanne (Art. 33(3)(a)). Admin-only. |
| `POST` | `/api/v1/data-breach/{breach_id}/notify-authority` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Benachrichtigt Aufsichtsbehörde (Art. 33). 72h-Frist. Admin-only. |
| `POST` | `/api/v1/data-breach/{breach_id}/notify-users` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Benachrichtigt betroffene Personen (Art. 34). Admin-only. |
| `POST` | `/api/v1/data-breach/{breach_id}/remediation` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Dokumentiert Remediations-Maßnahme (Art. 33(3)(d)). Admin-only. |
| `GET` | `/api/v1/data-breach/{breach_id}/timeline` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Ruft die vollständige Timeline einer Datenpanne ab (Admin/Prüfer). |

## DATEV

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `PUT` | `/api/v1/datev/einstellungen` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | DATEV-Zugangsdaten je Mandant hinterlegen. Secret wird mit dem |
| `GET` | `/api/v1/datev/status` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | DATEV-Konfigurationsstand des Mandanten (Secret nie im Response). |
| `POST` | `/api/v1/datev/upload` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Lohndaten-Paket hochladen: lokale Formatpruefung (DATEV-Kriterien, |

## Einstellungen

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/settings/aussendienst` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Modul-Flag + verfuegbare Branchen-Presets. |
| `PUT` | `/api/v1/settings/aussendienst` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aussendienst Pro ein-/ausschalten (Default AUS, opt-in). |
| `POST` | `/api/v1/settings/aussendienst/preset/{key}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Branchen-Preset anwenden (setzt das Modul-Flag vor). |
| `GET` | `/api/v1/settings/arbzg` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Effektive ArbZG-Auswertungszeitzone lesen (Default `Europe/Berlin`). |
| `PUT` | `/api/v1/settings/arbzg` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | ArbZG-Auswertungszeitzone setzen (IANA-validiert, Audit-Eintrag). |
| `GET` | `/api/v1/settings/branding` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aktuelles Mandanten-Branding und Theme-Presets. |
| `PUT` | `/api/v1/settings/branding` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Mandanten-Branding und Theme-Preset speichern (inkl. WCAG-AA-Kontrastprüfung). |
| `GET` | `/api/v1/settings/clock-drift` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Clock-Drift-Warn- und Blockschwellen lesen. |
| `PUT` | `/api/v1/settings/clock-drift` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Clock-Drift-Policy speichern (Audit-Eintrag). |
| `DELETE` | `/api/v1/settings/mail` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Back to the server defaults. |
| `GET` | `/api/v1/settings/mail` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Stored mail server settings (without the password). |
| `PUT` | `/api/v1/settings/mail` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Store the mail server (upsert). smtp_password absent = keep the stored |
| `POST` | `/api/v1/settings/mail/test` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Test mail to the admin's own address - with the sent values or, |
| `GET` | `/api/v1/settings/mfa-policy` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aktuelle 2FA-Pflicht des Mandanten. |
| `PUT` | `/api/v1/settings/mfa-policy` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | 2FA-Pflicht setzen: Schalter + Rollenliste (Rollen werden gegen das |
| `GET` | `/api/v1/settings/mindestlohn` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | The tenant's threshold and the effective value. |
| `PUT` | `/api/v1/settings/mindestlohn` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Set the threshold; null = server default. |
| `GET` | `/api/v1/settings/zeitquelle` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Zeitquelle (`server` / `ntp`) und öffentliche NTP-Server des Mandanten lesen. |
| `PUT` | `/api/v1/settings/zeitquelle` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Zeitquelle & NTP-Hosts speichern inkl. Cache-Invalidierung und GoBD-Audit. |
| `POST` | `/api/v1/settings/zeitquelle/test` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Live-NTP-Synchronisationsprüfung inkl. DNS-SSRF-/SNTP-Validierung. |

## Export

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `POST` | `/api/v1/export/archive` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Archiviert einen verarbeiteten Export (10 Jahre Aufbewahrung, GoBD). |
| `GET` | `/api/v1/export/gobd-z1z2z3` | `require_lohn_oder_pruefer` · Authentifizierter Benutzer (JWT) | GoBD Z1/Z2/Z3 Betriebsprüfungs-ZIP (GDPdU index.xml + CSVs + SHA-256-Prüfprotokoll). |
| `GET` | `/api/v1/export/jobs` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Export-Historie des eigenen Mandanten. |
| `POST` | `/api/v1/export/jobs` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Legt einen Export-Job an (Status PENDING). Verarbeitung via /jobs/{id}/process. |
| `GET` | `/api/v1/export/jobs/{job_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Job-Details inkl. Protokoll und Archivierung (tenant-scoped). |
| `PATCH` | `/api/v1/export/jobs/{job_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Integritätsfelder werden ausschließlich serverseitig gesetzt (GoBD). |
| `GET` | `/api/v1/export/jobs/{job_id}/download` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Lädt die Exportdatei herunter (Pfad muss unter EXPORT_DIR liegen). |
| `POST` | `/api/v1/export/jobs/{job_id}/process` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Verarbeitet den Job synchron (Datei + SHA256 unter EXPORT_DIR). |
| `POST` | `/api/v1/export/protokoll` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | create_export_protokoll |
| `GET` | `/api/v1/export/templates` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | list_export_templates |
| `POST` | `/api/v1/export/templates` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | create_export_template |
| `PATCH` | `/api/v1/export/templates/{template_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | update_export_template |

## GDPR/DSGVO

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/gdpr/data-usage-info` | Authentifizierter Benutzer (JWT) | Informiert User über gespeicherte Daten und deren Verwendung |
| `GET` | `/api/v1/gdpr/deletion-requests` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Alle DSGVO-Löschanträge des Mandanten auflisten (Admin only). |
| `POST` | `/api/v1/gdpr/deletion-requests` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Eigene DSGVO-Löschung (Pseudonymisierung) beantragen (Art. 17 DSGVO). |
| `GET` | `/api/v1/gdpr/deletion-requests/{request_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Einzelnen DSGVO-Löschantrag abrufen (Admin only). |
| `POST` | `/api/v1/gdpr/deletion-requests/{request_id}/approve` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Löschantrag genehmigen und Pseudonymisierung ausführen (Admin only). |
| `POST` | `/api/v1/gdpr/deletion-requests/{request_id}/reject` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Löschantrag mit Pflichtbegründung ablehnen (Art. 17(3) DSGVO, Admin only). |
| `GET` | `/api/v1/gdpr/export-my-data` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Exportiert ALLE Personendaten des aktuellen Users (Art. 15 DSGVO) |
| `GET` | `/api/v1/gdpr/export-my-data/custom` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Exportiert ausgewählte Datenkategorien (selektiver Export) |
| `GET` | `/api/v1/gdpr/health` | Authentifiziert / Mandant-isoliert | Health Check für GDPR-Service |
| `GET` | `/api/v1/gdpr/my-data-summary` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Gibt eine Übersicht über gespeicherte Daten (ohne vollständigen Export) |

## GPS & OpenStreetMap

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/auftraege/geocode` | Authentifizierter Benutzer (JWT) | OpenStreetMap Nominatim Adresssuche fuer Auftragspins (Verwaltung/Disposition). |
| `GET` | `/api/v1/auftraege/{auftrag_id}/standorte` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Alle aktiven Standort-Pins eines Auftrags. |
| `POST` | `/api/v1/auftraege/{auftrag_id}/standorte` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Neuen Standort-Pin am Auftrag anlegen (mit AuditLog). |
| `DELETE` | `/api/v1/auftraege/{auftrag_id}/standorte/{standort_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Standort-Pin deaktivieren (Soft Delete + AuditLog fuer historische Wegpunkte). |
| `PATCH` | `/api/v1/auftraege/{auftrag_id}/standorte/{standort_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Auftrags-Standort (Position, Name, Radien, Primaer-Pin) anpassen. |
| `GET` | `/api/v1/gps/policy` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aktive GPS-Stempel-Policy fuer den angemeldeten Benutzer. |
| `GET` | `/api/v1/gps/schicht-auswertung` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Chronologische Schicht-Wegpunkte & Zonen-Auswertung unter Department-RBAC. |
| `GET` | `/api/v1/settings/gps` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aktuelle mandantenbezogene GPS- & OSM-Konfiguration. |
| `PUT` | `/api/v1/settings/gps` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | GPS-Add-on, Radien, Genauigkeitsschwelle & Sichtbarkeits-Matrix speichern (mit AuditLog). |

## Health

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/health` | Öffentlich (Health/Info) | API Health Check |
| `GET` | `/api/v1/ping` | Öffentlich (Health/Info) | Simple ping endpoint for API health check |
| `GET` | `/health` | Öffentlich (Health/Info) | Health Check für Load Balancer / Monitoring |
| `GET` | `/ready` | Öffentlich (Health/Info) | Readiness Check - prüft DB-Verbindung |

## Hilfe-Szenarien

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/help/scenarios` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Listet globale und mandanteneigene interaktive Hilfe-Szenarien (Filter nach Modul/Kategorie/Rolle). |
| `GET` | `/api/v1/help/scenarios/{scenario_id_or_slug}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Lädt ein Hilfe-Szenario inkl. sortierter Wizard-Schritte per UUID oder Slug. |
| `POST` | `/api/v1/help/scenarios` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Legt ein mandantenspezifisches Hilfe-Szenario inkl. AuditLog an. |
| `PATCH` | `/api/v1/help/scenarios/{scenario_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aktualisiert Metadaten eines mandanteneigenen Hilfe-Szenarios. |
| `PUT` | `/api/v1/help/scenarios/{scenario_id}/steps` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Ersetzt die geordneten Wizard-Schritte eines mandanteneigenen Szenarios. |
| `DELETE` | `/api/v1/help/scenarios/{scenario_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Löscht ein mandanteneigenes Hilfe-Szenario inkl. Audit-Protokollierung. |

## Hinweise (MS 13)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/hinweise` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | All visible hints, critical first, plus the rules they were judged by. |
| `GET` | `/api/v1/hinweise/einstellungen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | regeln_lesen |
| `PUT` | `/api/v1/hinweise/einstellungen` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | The complete rule set; unknown keys or values out of range are 422. |
| `POST` | `/api/v1/hinweise/quittieren` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Hides one hint for seven days; an unknown key is 404. |
| `POST` | `/api/v1/hinweise/uebersicht-mail` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Sends the open hints to the admin's own address; 422 without a mail server. |
| `GET` | `/api/v1/hinweise/zaehler` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Only the counts - the header bell asks for them often. |

## Historie & Stichtag (§12.3)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/audit-history` | Authentifizierter Benutzer (JWT) | Generic append-only §12.3 change history viewer with field/actor filters. |
| `GET` | `/api/v1/tarif-slices` | Authentifizierter Benutzer (JWT) | List valid_from rate slices partitioned into current, scheduled (future) and historical. |
| `POST` | `/api/v1/tarif-slices` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Schedule a current or future effective-dated rate slice without mutating past dates. |

## Inbox & Nachbearbeitung (D1 / §12.2)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `POST` | `/api/v1/inbox/auto-pause` | Backoffice (`admin`, `disponent`, `projektleiter`) · Authentifizierter Benutzer (JWT) | Register an open Auto-Pause conflict ticket (order stays unclipped until resolved). |
| `POST` | `/api/v1/inbox/auto-pause/{konflikt_id}/override` | Authentifizierter Benutzer (JWT) | D1 Button 3 (BAG 5 AZR 51/24): Restore wage, keep raw_order_min, log §4 ArbZG notice. |
| `POST` | `/api/v1/inbox/auto-pause/{konflikt_id}/remind` | Authentifizierter Benutzer (JWT) | D1 Button 2: Send reminder to employee & transition to REMINDED_EMPLOYEE. |
| `POST` | `/api/v1/inbox/auto-pause/{konflikt_id}/resolve-break` | Authentifizierter Benutzer (JWT) | D1 Button 1: Add real >=15m break, synchronizing wage & order (1 Wahrheit). |
| `POST` | `/api/v1/inbox/nachbearbeitungen` | Authentifizierter Benutzer (JWT) | §12.2 M4 Post-shift edit submission -> PENDING_APPROVAL (never mutates raw Zeiteintrag). |
| `GET` | `/api/v1/inbox/nachbearbeitungen/meine` | Authentifizierter Benutzer (JWT) | §12.2 M4 Employee self-service list showing PENDING_APPROVAL / APPROVED / REJECTED. |
| `POST` | `/api/v1/inbox/nachbearbeitungen/{antrag_id}/approve` | Authentifizierter Benutzer (JWT) | §12.2 D1 Supervisor approval: records GoBD correction/supercession & clears R8 block. |
| `POST` | `/api/v1/inbox/nachbearbeitungen/{antrag_id}/reject` | Authentifizierter Benutzer (JWT) | §12.2 D1 Supervisor rejection requiring >= 5 char reason. |
| `GET` | `/api/v1/inbox/overview` | Backoffice (`admin`, `disponent`, `projektleiter`) · Authentifizierter Benutzer (JWT) | D1 Inbox combining Auto-Pause conflicts (with 30d repeat counter), PENDING_APPROVAL edits & R8 counts. |

## Integrationen

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/integrations/api-keys` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert | Alle X-API-Key-Schluessel des Mandanten auflisten (ohne Klartext-Secret). |
| `POST` | `/api/v1/integrations/api-keys` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert | Neuen X-API-Key (`read`, `read_write`, `admin`) mit Einmal-Klartext erzeugen. |
| `DELETE` | `/api/v1/integrations/api-keys/{token_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert | X-API-Key revisionssicher widerrufen. |
| `GET` | `/api/v1/integrations/abwesenheiten/export` | Backoffice (`admin`, `disponent`, `projektleiter`) · JWT / `X-API-Key` · Mandant-isoliert | Bidirectional pull of approved absences and sick notices (department-scoped). |
| `GET` | `/api/v1/integrations/mitarbeiter/export` | Backoffice (`admin`, `disponent`, `projektleiter`) · JWT / `X-API-Key` · Mandant-isoliert | Bidirectional pull of employee master & department metadata without credentials. |
| `POST` | `/api/v1/integrations/orders/import` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · JWT / `X-API-Key` · Mandant-isoliert | Import festschreiben; ungueltige Zeilen werden gezaehlt, nicht gespeichert. |
| `GET` | `/api/v1/integrations/orders/import/vorlage` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · JWT / `X-API-Key` | Leere CSV-Vorlage mit den erwarteten Spalten. |
| `POST` | `/api/v1/integrations/orders/import/vorschau` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · JWT / `X-API-Key` · Mandant-isoliert | Dry-Run des Imports: zeigt je Zeile anlegen/aktualisieren/Fehler. |
| `POST` | `/api/v1/integrations/orders/sync` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · JWT / `X-API-Key` · Mandant-isoliert | Idempotenter Auftrags-Upsert je (extern_quelle, extern_id). |
| `GET` | `/api/v1/integrations/zeitbuchungen/export` | Backoffice (`admin`, `disponent`, `projektleiter`) · JWT / `X-API-Key` · Mandant-isoliert | Bidirectional pull of non-cancelled order bookings & time entries (department-scoped). |

## JArbSchG

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/jarbschg/compliance/{employee_id}` | Authentifizierter Benutzer (JWT) | Ermittelt den Compliance-Status für einen Mitarbeiter (tenant-scoped). |
| `POST` | `/api/v1/jarbschg/profiles` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) | Erstellt ein neues Jugendschutz-Profil für einen Mitarbeiter (admin-only). |
| `GET` | `/api/v1/jarbschg/profiles/{employee_id}` | Authentifizierter Benutzer (JWT) | Ruft das Jugendschutz-Profil eines Mitarbeiters ab (tenant-scoped). |
| `GET` | `/api/v1/jarbschg/restrictions/{employee_id}` | Authentifizierter Benutzer (JWT) | Ruft die aktuellen Restriktionen für einen jugendlichen Mitarbeiter ab. |
| `POST` | `/api/v1/jarbschg/validate` | Authentifizierter Benutzer (JWT) | Validiert eine geplante Arbeitszeit vor der Buchung (tenant-scoped). |
| `GET` | `/api/v1/jarbschg/violations/{employee_id}` | Authentifizierter Benutzer (JWT) | Ruft alle Verstöße für einen Mitarbeiter im Zeitraum ab (tenant-scoped). |

## Kalender

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/kalender/matrix` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Team-/Kolonnen-Matrix fuer einen beliebigen Zeitraum (max. 92 Tage). |
| `GET` | `/api/v1/kalender/mitarbeiter` | `require_planer_oder_backoffice` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aktive Mitarbeiter fuer Auswahlfelder (Klon-Ziel, Matrix-Filter), department/crew scoped. |

## Kiosk-Terminal (MS 13)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/kiosk/auftraege` | Kiosk-Terminal / PIN | Active orders of the tenant for the order button (at most 200). |
| `DELETE` | `/api/v1/kiosk/session` | Kiosk-Terminal / PIN | The terminal drops its token; the server holds no session state. |
| `POST` | `/api/v1/kiosk/session` | Kiosk-Terminal / PIN | PIN or badge against the tenant's accesses; 429 while the login lock runs. |
| `GET` | `/api/v1/kiosk/status` | Kiosk-Terminal / PIN | Open shift, running break, last stamp and the legal next step. |
| `POST` | `/api/v1/kiosk/stempeln` | Kiosk-Terminal / PIN | Kommen/pause_start/pause_ende/gehen for the identified employee. |

## Kiosk-Verwaltung (MS 13)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/kiosk/verwaltung` | Kiosk-Terminal / PIN | zugaenge_lesen |
| `DELETE` | `/api/v1/kiosk/verwaltung/{mitarbeiter_id}/badge` | Kiosk-Terminal / PIN | badge_widerrufen |
| `POST` | `/api/v1/kiosk/verwaltung/{mitarbeiter_id}/badge` | Kiosk-Terminal / PIN | Issues a badge; the token is shown in this answer only and never stored. |
| `POST` | `/api/v1/kiosk/verwaltung/{mitarbeiter_id}/entsperren` | Kiosk-Terminal / PIN | zugang_entsperren |
| `DELETE` | `/api/v1/kiosk/verwaltung/{mitarbeiter_id}/pin` | Kiosk-Terminal / PIN | pin_entfernen |
| `PUT` | `/api/v1/kiosk/verwaltung/{mitarbeiter_id}/pin` | Kiosk-Terminal / PIN | Sets a four-digit PIN; a duplicate inside the tenant is refused (422). |
| `POST` | `/api/v1/kiosk/verwaltung/{mitarbeiter_id}/sperren` | Kiosk-Terminal / PIN | zugang_sperren |

## Kolonnen

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/kolonnen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | List kolonnen of the tenant (optional is_active filter), scoped by department/crew RBAC. |
| `POST` | `/api/v1/kolonnen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Create a kolonne — admin only. kolonnenführer_id (Umlaut im Schema) |
| `DELETE` | `/api/v1/kolonnen/{kolonne_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Soft delete (is_active=False) — preserves historical data integrity. |
| `GET` | `/api/v1/kolonnen/{kolonne_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Get a single kolonne incl. memberships. Cross-tenant access |
| `PATCH` | `/api/v1/kolonnen/{kolonne_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Update a kolonne — admin only (name/beschreibung/kolonnenführer_id). |
| `GET` | `/api/v1/kolonnen/{kolonne_id}/members` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | List memberships of a kolonne (kolonne_mitglied, ORG-014). |
| `POST` | `/api/v1/kolonnen/{kolonne_id}/members` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Add a membership — admin only. Validiert user_id gegen den Mandanten. |
| `DELETE` | `/api/v1/kolonnen/{kolonne_id}/members/{user_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Remove a membership — admin only. War die Kolonne die Haupt-Kolonne |

## Korrekturen

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/korrekturen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Eigene Korrekturantraege, neueste zuerst. |
| `POST` | `/api/v1/korrekturen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Korrekturantrag zu einem eigenen, nicht stornierten Eintrag stellen. |
| `GET` | `/api/v1/korrekturen/inbox` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Offene Antraege und Rueckfragen mit Diff und ArbZG-Auswirkung. |
| `GET` | `/api/v1/korrekturen/inbox/zaehler` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Badge-Zahlen fuer die Navigation (offen / Rueckfrage). |
| `GET` | `/api/v1/korrekturen/{antrag_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Antrag lesen: eigener Antrag oder (als Sachbearbeiter) jeder des Mandanten. |
| `POST` | `/api/v1/korrekturen/{antrag_id}/ablehnen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Antrag ablehnen — Begruendung ist Pflicht, der Mitarbeiter liest sie. |
| `POST` | `/api/v1/korrekturen/{antrag_id}/antwort` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Mitarbeiter beantwortet die Rueckfrage; der Antrag geht zurueck in die Inbox. |
| `POST` | `/api/v1/korrekturen/{antrag_id}/freigeben` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Korrektur freigeben: neuer Eintrag + Storno des Originals, atomar. |
| `POST` | `/api/v1/korrekturen/{antrag_id}/gegenvorschlag` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Admin macht Gegenvorschlag ohne stilles Ueberschreiben des Stempels/Antrags. |
| `POST` | `/api/v1/korrekturen/{antrag_id}/gegenvorschlag-ablehnen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Besitzer lehnt Gegenvorschlag ab -> Status 'abgelehnt', Original bleibt unberuehrt. |
| `POST` | `/api/v1/korrekturen/{antrag_id}/gegenvorschlag-annehmen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Besitzer nimmt Gegenvorschlag an -> atomarer Ersatz-Eintrag + Storno Original. |
| `POST` | `/api/v1/korrekturen/{antrag_id}/rueckfrage` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Rueckfrage an den Mitarbeiter: der Antrag bleibt in der Inbox. |
| `POST` | `/api/v1/korrekturen/{antrag_id}/zurueckziehen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Mitarbeiter zieht seinen noch nicht entschiedenen Antrag zurueck. |

## Leistungen

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/auftraege/{auftrag_id}/leistungen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | List Leistungen des Auftrags (Standard-Leistungen zuerst). |
| `POST` | `/api/v1/auftraege/{auftrag_id}/leistungen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Create a Leistung on an auftrag — admin only. |
| `DELETE` | `/api/v1/leistungen/{leistung_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Soft delete (is_active=False) — bestehende Buchungen behalten |
| `PATCH` | `/api/v1/leistungen/{leistung_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Update a Leistung — admin only. stundensatz=null entfernt den |

## Lohn-Export

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/lohn-export/laeufe` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Export-Historie des Mandanten (neueste zuerst). |
| `POST` | `/api/v1/lohn-export/laeufe` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Festschreibung: erzeugt die Datei und bucht das Ledger (atomar). |
| `GET` | `/api/v1/lohn-export/laeufe/{batch_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Lauf mit allen festgeschriebenen Positionen. |
| `GET` | `/api/v1/lohn-export/laeufe/{batch_id}/datei` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Ausgelieferte Datei; die Pruefsumme muss zur Festschreibung passen. |
| `GET` | `/api/v1/lohn-export/laeufe/{batch_id}/standard-ini` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Steuerdatei eines DATEV-LuG-Laufs (Standard.ini). |
| `GET` | `/api/v1/lohn-export/mappings` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Mandantenregeln plus DATEV-Standard (Transparenz fuer die Buchhaltung). |
| `PUT` | `/api/v1/lohn-export/mappings` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Ersetzt die Mandantenregeln vollstaendig (PUT-Semantik). |
| `GET` | `/api/v1/lohn-export/profile` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Verfuegbare Profile inkl. CSV-Spalten (fuer die Oberflaeche). |
| `POST` | `/api/v1/lohn-export/vorschau` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Dry-Run: zeigt Delta und Formatpruefung, ohne festzuschreiben. |

## Merkmale (Wave 5)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/merkmale/definitionen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Mandanten-Merkmale (`mitarbeiter`, `auftrag`) auflisten. |
| `POST` | `/api/v1/merkmale/definitionen` | Tenant-Admin (`admin`) · Mandant-isoliert (`tenant_id`) | Neues Merkmal (`text`, `boolean`, `select`) inkl. Filter-Flag anlegen. |
| `PATCH` | `/api/v1/merkmale/definitionen/{definition_id}` | Tenant-Admin (`admin`) · Mandant-isoliert (`tenant_id`) | Merkmal-Definition aktualisieren oder aktiv/inaktiv schalten. |
| `GET` | `/api/v1/merkmale/werte/{ziel_typ}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Gesetzte Merkmalwerte fuer alle sichtbaren Mitarbeiter/Auftraege laden. |
| `PUT` | `/api/v1/merkmale/werte/{ziel_typ}/{entitaet_id}` | Berechtigt (`admin` / Berechtigung) · Mandant-isoliert (`tenant_id`) | Merkmalwerte eines Mitarbeiters oder Auftrags speichern. |

### Ergaenzte Mitarbeiter- & Zuweisungs-Endpunkte (Wave 5)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/mitarbeiter/voraussetzungen` | Berechtigt · Mandant-isoliert | Pruefung auf vorhandene Zeitmodelle, Qualifikationen und Kolonnen vor Neuanlage. |
| `GET` | `/api/v1/mitarbeiter/{mitarbeiter_id}/historie` | Berechtigt · Mandant-isoliert | Lückenlose Lebenszyklus-Historie (Eintritt, Abteilungs-/Modellwechsel, Austritt). |
| `PUT` | `/api/v1/mitarbeiter/{mitarbeiter_id}/berechtigungen` | Tenant-Admin (`admin`) · Mandant-isoliert | 12 granulare Einzelrechte + Sichtbarkeits-Scope je Mitarbeiter setzen. |

## MFA

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `POST` | `/api/v1/auth/mfa/recovery-login` | Authentifiziert / Mandant-isoliert | 2FA-Schritt mit einmaligem Recovery-Code statt TOTP. |
| `POST` | `/api/v1/auth/mfa/setup` | Authentifiziert / Mandant-isoliert | Secret + otpauth-URI. Access-Token (freiwilliges Setup) oder |
| `GET` | `/api/v1/auth/mfa/status` | Authentifizierter Benutzer (JWT) | Status fuer die Einstellungs-/Sicherheits-Seite: Pflicht? aktiv? |
| `POST` | `/api/v1/auth/mfa/verify` | Authentifiziert / Mandant-isoliert | Ersten gueltigen Code einreichen: aktiviert TOTP, liefert die |
| `POST` | `/api/v1/auth/mfa/verify-login` | Authentifiziert / Mandant-isoliert | 2FA-Schritt nach dem Login: mfa-Token + TOTP-Code -> Token-Pair. |

## MiLoG

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/milog/aktualitaet` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Prüft die Mandanten-Prüfschwelle gegen die DE-Mindestlohn-Staffel (2026: 13,90 € / 2027: 14,60 €). |
| `GET` | `/api/v1/milog/status` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | MiLoG-Status (§2 Unterschreitung, §17 Aufzeichnung) für einen |

## Monatsabschluss

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `PATCH` | `/api/v1/monatsabschluesse/mitarbeiter/{user_id}/festgehalt` | `require_lohn_schreiber` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aktiviert/deaktiviert Festgehalt-Doppelzahlungs-Schutz am Mitarbeiter (§5.3). |
| `GET` | `/api/v1/monatsabschluesse/periode-cockpit` | `require_lohn_oder_pruefer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | D6 Cockpit: OPEN / REVIEW_LOCKED / CLOSED_GOBD, R8-Blocker, Festgehalt-Schutz & Retro-Deltas. |
| `GET` | `/api/v1/monatsabschluesse/retro-deltas` | `require_lohn_oder_pruefer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | get_retro_deltas |
| `POST` | `/api/v1/monatsabschluesse/retro-deltas` | `require_lohn_schreiber` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Legt ein Nachberechnungs-Delta fuer einen bereits geschlossenen Vormonat an. |
| `GET` | `/api/v1/monatsabschluesse/status` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Eigene 12-Monats-Status-Sicht eines Jahres (Stufe je Monat) |
| `GET` | `/api/v1/monatsabschluesse/uebersicht` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Alle aktiven Mitarbeiter eines Monats mit Stufe/ArbZG-Status (Admin) |
| `POST` | `/api/v1/monatsabschluesse/{jahr}/{monat}/freigabe` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Stufe 1: eigene Freigabe des Monats; bereits festgeschrieben → 409 |
| `GET` | `/api/v1/monatsabschluesse/{user_id}/{jahr}/{monat}/checkliste` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Blocker-Checkliste eines Mitarbeiters für einen Monat (Admin, |
| `POST` | `/api/v1/monatsabschluesse/{user_id}/{jahr}/{monat}/festschreibung` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Stufe 3: Lohn-Festschreibung (Admin); Stufe 2 fehlt → 409, |
| `POST` | `/api/v1/monatsabschluesse/{user_id}/{jahr}/{monat}/pruefung` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Stufe 2: Vorgesetzten-Prüfung (Admin); Stufe 1 fehlt → 409, |

## Nachkalkulation

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `POST` | `/api/v1/nachkalkulation/berechnen` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | berechnen |
| `POST` | `/api/v1/nachkalkulation/export` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | exportieren |

## Passkeys (WebAuthn)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/auth/passkeys` | Authentifizierter Benutzer (JWT) | Eigene registrierte Smartphones/Passkeys auflisten (nur Metadaten). |
| `POST` | `/api/v1/auth/passkeys/login/options` | Authentifiziert / Mandant-isoliert | Challenge fuer direkten Passkey-Login (mit optionaler E-Mail oder Discoverable Passkey). |
| `POST` | `/api/v1/auth/passkeys/login/verify` | Authentifiziert / Mandant-isoliert | Direkter Passkey-Login (Face ID / Fingerabdruck), respektiert Admin-Portal-Trennung. |
| `POST` | `/api/v1/auth/passkeys/mfa/options` | Authentifiziert / Mandant-isoliert | 2FA-Challenge fuer Passkey nach erfolgreichem Passwort-Check. |
| `POST` | `/api/v1/auth/passkeys/mfa/verify` | Authentifiziert / Mandant-isoliert | 2FA-Schritt mit Passkey/Face ID abschliessen -> Token-Pair. |
| `POST` | `/api/v1/auth/passkeys/register/options` | Authentifiziert / Mandant-isoliert | WebAuthn-Registrierungs-Challenge erzeugen (Access-Token oder mfa-Token). |
| `POST` | `/api/v1/auth/passkeys/register/verify` | Authentifiziert / Mandant-isoliert | Registrierungs-Signatur pruefen und Public Key speichern. |
| `DELETE` | `/api/v1/auth/passkeys/{passkey_id}` | Authentifizierter Benutzer (JWT) | Eigenen Passkey entfernen (mit Audit-Eintrag). |

## Pausenautomatik (MS 13)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `POST` | `/api/v1/pausen-automatik/ausfuehren` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Writes the missing breaks of the period as manual, audited pause pairs. |
| `GET` | `/api/v1/pausen-automatik/einstellungen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | einstellungen_lesen |
| `PUT` | `/api/v1/pausen-automatik/einstellungen` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Activates the automation and stores duration, placement and fixed time. |
| `POST` | `/api/v1/pausen-automatik/vorschau` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | What the run would add - without writing anything. |

## Planung

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/planung/einstellungen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | einstellungen_lesen |
| `PUT` | `/api/v1/planung/einstellungen` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | einstellungen_speichern |
| `GET` | `/api/v1/planung/eintraege` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | eintraege_liste |
| `POST` | `/api/v1/planung/eintraege` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | eintrag_anlegen |
| `GET` | `/api/v1/planung/eintraege/{eintrag_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | eintrag_lesen |
| `PATCH` | `/api/v1/planung/eintraege/{eintrag_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | eintrag_aendern |
| `GET` | `/api/v1/planung/eintraege/{eintrag_id}/ersatz` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | eintrag_ersatz |
| `POST` | `/api/v1/planung/eintraege/{eintrag_id}/ersetzen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | eintrag_ersetzen |
| `GET` | `/api/v1/planung/eintraege/{eintrag_id}/konflikte` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | eintrag_konflikte |
| `POST` | `/api/v1/planung/eintraege/{eintrag_id}/status` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | eintrag_status |
| `GET` | `/api/v1/planung/horizont` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | horizont |
| `GET` | `/api/v1/planung/kapazitaet` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | kapazitaet |
| `GET` | `/api/v1/planung/konflikte` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | konflikte_liste |
| `GET` | `/api/v1/planung/maschinenzeiten` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | maschinenzeiten_liste |
| `POST` | `/api/v1/planung/maschinenzeiten` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | maschinenzeit_anlegen |
| `GET` | `/api/v1/planung/maschinenzeiten/auftrag/{auftrag_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Actual hours and cost per order (MS 4 input). |
| `POST` | `/api/v1/planung/maschinenzeiten/{eintrag_id}/storno` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | maschinenzeit_storno |
| `GET` | `/api/v1/planung/meine-termine` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Own released appointments inside the horizon (default today + horizon). |
| `POST` | `/api/v1/planung/meine-termine/{eintrag_id}/bestaetigen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Only the employee's own entry, only from freigegeben. |
| `GET` | `/api/v1/planung/qualifikationen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | qualifikationen_liste |
| `POST` | `/api/v1/planung/qualifikationen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | qualifikation_anlegen |
| `PATCH` | `/api/v1/planung/qualifikationen/{qualifikation_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | qualifikation_aendern |
| `GET` | `/api/v1/planung/ressourcen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | ressourcen_liste |
| `POST` | `/api/v1/planung/ressourcen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | ressource_anlegen |
| `POST` | `/api/v1/planung/ressourcen/mitarbeiter/sync` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | One resource per employee without one; a blind call creates nothing. |
| `GET` | `/api/v1/planung/ressourcen/{ressource_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | ressource_detail |
| `PATCH` | `/api/v1/planung/ressourcen/{ressource_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | ressource_aendern |
| `POST` | `/api/v1/planung/ressourcen/{ressource_id}/qualifikationen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | nachweis_anlegen |
| `DELETE` | `/api/v1/planung/ressourcen/{ressource_id}/qualifikationen/{qualifikation_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | nachweis_entfernen |
| `POST` | `/api/v1/planung/ressourcen/{ressource_id}/sperrzeiten` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | sperrzeit_anlegen |
| `DELETE` | `/api/v1/planung/ressourcen/{ressource_id}/sperrzeiten/{sperrzeit_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | sperrzeit_entfernen |
| `POST` | `/api/v1/planung/ressourcen/{ressource_id}/stundensaetze` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | satz_anlegen |
| `DELETE` | `/api/v1/planung/ressourcen/{ressource_id}/stundensaetze/{satz_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | satz_entfernen |
| `GET` | `/api/v1/planung/serien` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | serien_liste |
| `POST` | `/api/v1/planung/serien` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | serie_anlegen |
| `GET` | `/api/v1/planung/serien/{serie_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | serie_lesen |
| `PATCH` | `/api/v1/planung/serien/{serie_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | serie_aendern |
| `POST` | `/api/v1/planung/serien/{serie_id}/generieren` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | serie_generieren |
| `POST` | `/api/v1/planung/serien/{serie_id}/vorschau` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | serie_vorschau |

## Planungstafel

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/planungstafel/ansichten` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | list_ansichten |
| `POST` | `/api/v1/planungstafel/ansichten` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | create_ansicht |
| `DELETE` | `/api/v1/planungstafel/ansichten/{ansicht_id}` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | delete_ansicht |
| `PUT` | `/api/v1/planungstafel/ansichten/{ansicht_id}` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | update_ansicht |
| `GET` | `/api/v1/planungstafel/board` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | get_board |
| `POST` | `/api/v1/planungstafel/einsaetze` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | create_einsatz |
| `POST` | `/api/v1/planungstafel/einsaetze/bestaetigen` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Entwürfe der Tafel atomar bestätigen (`geplant` → `bestaetigt`). |
| `PUT` | `/api/v1/planungstafel/einsaetze/{einsatz_id}` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | update_einsatz |
| `POST` | `/api/v1/planungstafel/einsaetze/{einsatz_id}/storno` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | storno_einsatz |
| `GET` | `/api/v1/planungstafel/ersatzvorschlag` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | 1-Klick-Ersatz-Assistent: freie Mitarbeitende für einen Konflikt-Einsatz ermitteln. |
| `GET` | `/api/v1/planungstafel/hinweise` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Bedienpflicht-, Wegezeit- und Horizont-Hinweise für einen Planungszeitraum. |
| `GET` | `/api/v1/planungstafel/maschinen` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | list_maschinen |
| `POST` | `/api/v1/planungstafel/maschinen` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | create_maschine |
| `DELETE` | `/api/v1/planungstafel/maschinen/{maschine_id}` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | deaktiviere_maschine |
| `PUT` | `/api/v1/planungstafel/maschinen/{maschine_id}` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | update_maschine |
| `GET` | `/api/v1/planungstafel/monitor/board` | Authentifiziert / Mandant-isoliert | DSGVO-maskierter Payload: Whitelist-Schema ohne Krankheitsgrund, |
| `GET` | `/api/v1/planungstafel/monitor/geraete` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | list_monitor_geraete |
| `POST` | `/api/v1/planungstafel/monitor/geraete/{geraet_id}/revoke` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | revoke_monitor_geraet |
| `PUT` | `/api/v1/planungstafel/monitor/pin` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | set_monitor_pin |
| `POST` | `/api/v1/planungstafel/monitor/pin/verify` | Authentifiziert / Mandant-isoliert | verify_monitor_pin |
| `POST` | `/api/v1/planungstafel/monitor/token` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Geraete-Token erzeugen. Der Klartext geht genau einmal heraus — |
| `POST` | `/api/v1/planungstafel/ressourcen` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Fahrzeug-/Maschinen-Schnellanlage direkt aus der Planungstafel. |
| `POST` | `/api/v1/planungstafel/woche-kopieren` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Woche-auf-Woche kopieren (`dry_run`-Vorschau oder Echtlauf inkl. Konfliktprüfung & Audit). |
| `POST` | `/api/v1/planungstafel/zuweisung` | `require_planer` · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Atomarer Batch-Endpunkt für Planer-2.0-Zuweisungen (1–50 Ziele, bis 62 Tage, Ruhe-/Wegezeitprüfung). |

## Prüfprotokolle

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/pruefprotokolle/vorlagen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Alle typisierten Handwerker-Prüfprotokoll-Vorlagen (`TRBS 2121`, Brandschutz, `BGB/VOB`, `DGUV V3`). |
| `GET` | `/api/v1/pruefprotokolle/vorlagen/{schluessel}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Einzelne Prüfprotokoll-Vorlage anhand ihres Schlüssels laden. |
| `POST` | `/api/v1/pruefprotokolle/pruefen` | Authentifizierter Benutzer (JWT, kein `pruefer_readonly`) · Mandant-isoliert (`tenant_id`) | Pflichtfelder, Checklisten-Antworten & automatische Sperrvermerke prüfen. |
| `POST` | `/api/v1/pruefprotokolle/export/pdf` | Authentifizierter Benutzer (JWT, kein `pruefer_readonly`) · Mandant-isoliert (`tenant_id`) | Deterministisches A4-PDF für das geprüfte Protokoll erzeugen. |

## Regeln & Simulator (D2)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `POST` | `/api/v1/regeln/simulate` | Backoffice (`admin`, `disponent`, `projektleiter`) · Authentifizierter Benutzer (JWT) | D2 Live Simulator calling pure Wave-1 calc_engine (raises 422 RULE_CONFLICT on invalid pair). |
| `GET` | `/api/v1/regeln/templates` | Backoffice (`admin`, `disponent`, `projektleiter`) · Authentifizierter Benutzer (JWT) | Return all 7 onboarding templates and 45-pair exclusion matrix metadata. |
| `POST` | `/api/v1/regeln/zeitmodelle/{modell_id}/versionen` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Save bi-temporal rule snapshot effective_from with matrix check, acks & audit_change_history. |

## Regieberichte (MS 14)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/aussendienst/regieberichte` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Liste der Regieberichte des Mandanten (neueste zuerst), Filter je |
| `POST` | `/api/v1/aussendienst/regieberichte` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Neuer Regiebericht (Status 'offen'); Bericht-Nummer serverseitig. |
| `DELETE` | `/api/v1/aussendienst/regieberichte/{bericht_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Storno statt Loeschung (GoBD) - admin/kolonnenfuehrer mit Pflicht-Grund. |
| `GET` | `/api/v1/aussendienst/regieberichte/{bericht_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Einen Regiebericht lesen (ohne PDF-/Signatur-Bytes). |
| `PUT` | `/api/v1/aussendienst/regieberichte/{bericht_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Bearbeitung nur im Status 'offen' (nach Signatur: Storno + Neuanlage). |
| `GET` | `/api/v1/aussendienst/regieberichte/{bericht_id}/pdf` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Kunden-PDF herunterladen; stored bytes are the evidence, 'offen' |
| `POST` | `/api/v1/aussendienst/regieberichte/{bericht_id}/signatur` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Touch-/Maus-Signatur anwenden: Status 'signiert', serverseitiger |

## Root

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/` | Öffentlich (Health/Info) | Root endpoint - API Info |

## Saetze

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `POST` | `/api/v1/saetze/mitarbeiter-stundensaetze` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | stundensatz_erstellen |
| `GET` | `/api/v1/saetze/mitarbeiter-stundensaetze/{mitarbeiter_id}` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | stundensaetze_lesen |
| `POST` | `/api/v1/saetze/qualifikation-saetze` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | qualifikation_satz_erstellen |
| `GET` | `/api/v1/saetze/qualifikation-saetze/{qualifikation_id}` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | qualifikation_saetze_lesen |
| `GET` | `/api/v1/saetze/qualifikationen` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | qualifikationen_lesen |
| `POST` | `/api/v1/saetze/qualifikationen` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | qualifikation_erstellen |
| `PUT` | `/api/v1/saetze/qualifikationen/{qualifikation_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | qualifikation_aendern |
| `PUT` | `/api/v1/saetze/saetze/{satz_typ}/{satz_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | gueltig_bis einer bestehenden Version setzen (Schliessen). |
| `GET` | `/api/v1/saetze/verrechnungssaetze` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | verrechnungssaetze_lesen |
| `POST` | `/api/v1/saetze/verrechnungssaetze` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | verrechnungssatz_erstellen |
| `GET` | `/api/v1/saetze/zuschlagssaetze` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | zuschlagssaetze_lesen |
| `POST` | `/api/v1/saetze/zuschlagssaetze` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | zuschlagssatz_erstellen |

## Schichtplan

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/schichtplan/definitionen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | list_definitionen |
| `POST` | `/api/v1/schichtplan/definitionen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | create_definition |
| `GET` | `/api/v1/schichtplan/gruppen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | list_gruppen |
| `POST` | `/api/v1/schichtplan/gruppen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | create_gruppe |
| `GET` | `/api/v1/schichtplan/plan` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | get_plan |
| `POST` | `/api/v1/schichtplan/tausche` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | tausche_schicht |
| `POST` | `/api/v1/schichtplan/zuordnungen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | create_zuordnung |
| `GET` | `/api/v1/schichtplan/zuschlaege` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | get_zuschlaege |
| `GET` | `/api/v1/schichtplan/zyklen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | list_zyklen |
| `POST` | `/api/v1/schichtplan/zyklen` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | create_zyklus |
| `POST` | `/api/v1/schichtplan/zyklen/validieren` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Validiert ein Schichtmuster vor dem Speichern und liefert eine Vorschau (kein DB-Write). |

## Stundenzettel (MS 13)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/stundenzettel/` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) · `require_stempel_berechtigung` | Sheets of the year. user_id only for admins; everyone else sees their own. |
| `POST` | `/api/v1/stundenzettel/` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) · `require_stempel_berechtigung` | Creates the draft of one week (kw_start must be a Monday). |
| `GET` | `/api/v1/stundenzettel/inbox` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Submitted sheets waiting for approval, oldest first. |
| `GET` | `/api/v1/stundenzettel/kundennachweis` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | PDF of the approved hours on one order; 404 without any. |
| `GET` | `/api/v1/stundenzettel/{bogen_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Owner or backoffice. |
| `POST` | `/api/v1/stundenzettel/{bogen_id}/abgeben` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) · `require_stempel_berechtigung` | abgeben |
| `PUT` | `/api/v1/stundenzettel/{bogen_id}/positionen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) · `require_stempel_berechtigung` | Replaces the whole matrix of an own draft; hours of 0 are dropped. |

## Stundenzettel-Entscheidungen (MS 13)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `POST` | `/api/v1/stundenzettel/{bogen_id}/freigeben` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Approves a submitted sheet (four eyes) and recalculates the week. |
| `POST` | `/api/v1/stundenzettel/{bogen_id}/storno` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Cancels a whole approved sheet with a reason and recalculates the week. |
| `POST` | `/api/v1/stundenzettel/{bogen_id}/zurueckgeben` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Returns a submitted sheet to its owner with a reason (>= 3 characters). |

## Urlaubskonten

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/urlaubskonten` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Alle Urlaubskonten eines Jahres mit Live-Stand (Admin) |
| `POST` | `/api/v1/urlaubskonten` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Urlaubskonto anlegen (Admin); doppeltes Konto → 409, |
| `GET` | `/api/v1/urlaubskonten/bewegungen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Urlaubskonto-Buchungen (+/- Korrektur, Uebertrag, Verfall, Auszahlung) lesen. |
| `POST` | `/api/v1/urlaubskonten/bewegungen` | `admin` / `sachbearbeiter_lohn` (`require_lohn_schreiber`) · Mandant-isoliert (`tenant_id`) | Urlaubskonto-Bewegung GoBD-fest buchen (`CLOSED_GOBD` blockiert `409`). |
| `POST` | `/api/v1/urlaubskonten/bewegungen/{bewegung_id}/storno` | `admin` / `sachbearbeiter_lohn` · Mandant-isoliert (`tenant_id`) | Urlaubskonto-Bewegung per Gegenbuchung stornieren. |
| `GET` | `/api/v1/urlaubskonten/kollisionen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Team-Kollisionen für einen Zeitraum (genehmigte Abwesenheiten von |
| `GET` | `/api/v1/urlaubskonten/matrix` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Mitarbeiter-Zeitachsen-Matrix (1W / 2W / 4W / Monat) inkl. Kollisionen |
| `GET` | `/api/v1/urlaubskonten/me` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Eigener Urlaubskonto-Stand (Jahresanspruch, anteilig, Übertrag, |
| `PATCH` | `/api/v1/urlaubskonten/{konto_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Urlaubskonto ändern (Admin); unbekannt → 404, |

## Vier-Augen

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/vier-augen` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | freigaben_lesen |
| `POST` | `/api/v1/vier-augen/anfordern` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | freigabe_anfordern |
| `POST` | `/api/v1/vier-augen/{freigabe_id}/ausfuehren` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | freigabe_ausfuehren |
| `POST` | `/api/v1/vier-augen/{freigabe_id}/entscheiden` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | freigabe_entscheiden |

## Zeitbuchungen

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/zeitbuchungen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Liste eigener Buchungen (neueste zuerst). mitarbeiter_id/auftrag_id |
| `POST` | `/api/v1/zeitbuchungen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Startet Buchungen (bei Kolonne je Mitglied eine). Ohne auftrag_id |
| `GET` | `/api/v1/zeitbuchungen/aktiv` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Offene Buchung(en): eigene; mitarbeiter_id nur fuer berechtigte Rollen. |
| `POST` | `/api/v1/zeitbuchungen/umstempeln` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Beendet eine laufende eigene Buchung und startet atomar den naechsten Auftrag inkl. GPS-Wegpunkt. |
| `DELETE` | `/api/v1/zeitbuchungen/{buchung_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Storno statt Delete (GoBD) — admin/kolonnenfuehrer mit Pflicht-Grund |
| `PATCH` | `/api/v1/zeitbuchungen/{buchung_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Notiz einer Buchung korrigieren (stornierte bleiben gesperrt). |
| `PATCH` | `/api/v1/zeitbuchungen/{buchung_id}/beenden` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Offene Buchung beenden (end = jetzt, oder explizit im Request). |

## Zeiterfassung

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `POST` | `/api/v1/zeiterfassung/clockin` | Authentifizierter Benutzer (JWT) · `require_stempel_berechtigung` · Mandant-isoliert (`tenant_id`) | Clock in/out for authenticated user. |
| `DELETE` | `/api/v1/zeiterfassung/entries/{entry_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Storniert einen Zeiteintrag statt ihn physisch zu loeschen (GoBD). |
| `PATCH` | `/api/v1/zeiterfassung/entries/{entry_id}` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Update time entry (restricted to notiz only). |
| `POST` | `/api/v1/zeiterfassung/entries/{entry_id}/klonen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Eintrag GoBD-konform auf einen Kollegen/einen anderen Tag klonen. |
| `POST` | `/api/v1/zeiterfassung/entries/{entry_id}/klonen/vorschau` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Konflikt-Vorschau ohne zu schreiben (Pflichtschritt vor dem Klonen). |
| `GET` | `/api/v1/zeiterfassung/history` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Get time entry history for authenticated user. |
| `PUT` | `/api/v1/zeiterfassung/meine/einstellungen` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Aktiviert oder deaktiviert das eigene Selbst-Stempeln (nur eigenes Konto, K-6). |
| `GET` | `/api/v1/zeiterfassung/meine/status` | Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Eigener Stempel-Status fuer Header-Widget & Cockpit-Panel (K-3: nur eigene Daten). |

## Zeitmodelle

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/zeitmodelle` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | Alle aktiven Zeitmodelle des Mandanten (optional inkl. deaktivierter). |
| `POST` | `/api/v1/zeitmodelle` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Zeitmodell anlegen (Konfig validiert; 400 bei Validierungsfehler). |
| `GET` | `/api/v1/zeitmodelle/prognose` | Authentifizierter Benutzer (JWT) | Soll-Stunden eines Mitarbeiters fuer einen Zeitraum (Modell oder |
| `DELETE` | `/api/v1/zeitmodelle/{modell_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Zeitmodell GoBD-konform deaktivieren (Soft-Delete statt hartem Loeschen). |
| `PUT` | `/api/v1/zeitmodelle/{modell_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Zeitmodell aktualisieren (Revalidierung der Konfiguration). |
| `GET` | `/api/v1/zeitmodelle/{modell_id}/zuweisungen` | `require_admin_oder_pruefer` · Authentifizierter Benutzer (JWT) | Zuweisungen eines Zeitmodells. |
| `POST` | `/api/v1/zeitmodelle/{modell_id}/zuweisungen` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Mitarbeiter einem Zeitmodell zeitlich zuweisen. gueltig_bis NULL = |
| `PATCH` | `/api/v1/zeitmodelle/zuweisungen/{zuweisung_id}` | Tenant-Admin (`admin`) · Authentifizierter Benutzer (JWT) | Bestehende Zeitmodell-Zuweisung nachträglich befristen (`gueltig_bis`). |

## Zertifikate (MS 13)

| Methode | Pfad | RBAC / Schutz | Zweck |
|---|---|---|---|
| `GET` | `/api/v1/zertifikate` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | All certificates; optional by employee or expiring within N days. |
| `POST` | `/api/v1/zertifikate` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | anlegen |
| `DELETE` | `/api/v1/zertifikate/{zertifikat_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Sets is_active = false; the row stays. |
| `PATCH` | `/api/v1/zertifikate/{zertifikat_id}` | Verwaltung / Leitung (`admin`, `kolonnenführer`, `projektleiter`, `disponent`) · Authentifizierter Benutzer (JWT) · Mandant-isoliert (`tenant_id`) | Only the fields that are sent change; null clears a date or the note. |
