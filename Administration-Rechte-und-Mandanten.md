# Administration, Rechte & Mandanten

Dieses Kapitel fasst das Rollen- und Berechtigungsmodell (RBAC), Compliance-Workflows (GoBD, ArbZG, JArbSchG, SGB VII, DSGVO), den Bundesland-Feiertagsrechner sowie den 3-stufigen Monatsabschluss zusammen.

---

## 1. Rollenmodell & Abteilungs-/Kolonnen-RBAC

Die Berechtigungsprüfung erfolgt serverseitig über `MitarbeiterRolle` und die datenbankgestützte Identitätsauflösung — niemals auf Basis vertrauenswürdiger Client-Claims.

### 1.1 Aktive Rollen (`docs/ROLLEN_MATRIX.md`)

| Rolle | Bereich | Selbst-Stempeln | Aufträge anlegen | Exporte (DATEV/GoBD/PDF) | Kern-Scope |
|---|---|---|---|---|---|
| `mitarbeiter` | Feld | **Ja** | Nein (`403`) | Nein (`403`) | Eigene Stempel, Zeiten, Anträge, Stundenzettel, eigene Auftrags-Bauakten |
| `kolonnenführer` | Feld | **Ja** | Nein (`403`) | Nein (`403`) | Eigene Zeiten + eigene Kolonne (`/teams`), Einsatzplaner, Regieberichte, Arbeitsunfälle |
| `disponent` | Backoffice | Optional (Default `false`) | Je Mandant | — | Tages-Cockpit, Inbox, Einsatz- & Kapazitätsplanung, Regieberichte |
| `projektleiter` | Backoffice | Optional (Default `false`) | Je Mandant | — | Auftrags-, Leistungs- & Bauaktensteuerung, Planung, Arbeitsunfälle |
| `sachbearbeiter_lohn` | Backoffice | Optional (Default `false`) | Nein | Lohn/DATEV/Abschluss | Lohn-Auswertung, 3-Stufen-Monatsabschluss, Retro-Deltas, Zeitmodelle, Sätze |
| `pruefer_readonly` | Prüfung | **Strikt Nein** (`403`) | Nein (`403`) | Nur lesen (Audit/Cockpit) | Betriebsprüfung/Revision: alle schreibenden HTTP-Methoden werden mit `403` blockiert |
| `admin` | Mandanten-Admin | **Strikt Nein** (`403` bei `check_admin_readonly_kein_stempel`) | **Ja** | **Ja** | Vollständige Mandantenverwaltung, Branchen-Presets, Kiosk, Integrationen, Vier-Augen |

- **Abteilungs- & Kolonnen-Isolation:** Feldrollen und Abteilungs-/Kolonnen-Verantwortliche sehen ausschließlich die Beschäftigten, Anträge und Bauakten ihrer eigenen Kolonne/Abteilung; Mandanten-Grenzen (`tenant_id`) werden bei jedem Query durchgesetzt (Cross-Tenant liefert `404`).
- **Strikte DSGVO-Export-Sperre:** Personenbezogene Sammel-Exporte (CSV, PDF, DATEV, GoBD) sind für `mitarbeiter` und `kolonnenführer` sowohl in der UI als auch im Backend gesperrt.

*(Hinweis zum Enterprise-Zielmodell in `docs/RBAC_MATRIX.md`: Für die weitere Enterprise-Ausbaustufe ist zusätzlich eine entkoppelte 3-stufige Freigabekette aus `stempel_pruefer` → `freigeber` → `lohn_uebertraeger` inkl. `erfasst_eigene_zeit` als Rechtebündel spezifiziert; siehe [Test- & Qualitätsstand](Test-und-Qualitaetsstand).)*

### 1.2 Zentrale Mitarbeiter-, Merkmal-, Konten- & Rechteverwaltung (`/mitarbeiter`, `/merkmale`, `/urlaubskonto`, `/integrationen`)

Über **Mitarbeiter & Modelle → Mitarbeiter & Rollen** (`/mitarbeiter`, `MitarbeiterPage`) sowie die Endpunkte `/api/v1/mitarbeiter` und `/api/v1/merkmale` verwalten Administratoren Konten, Voraussetzungs-Checks, granulare Einzelrechte und Kontenbewegungen zentral:

- **Voraussetzungen & Lebenszyklus-Historie (`/api/v1/mitarbeiter/voraussetzungen`, `/{id}/historie`):** Vor Neuanlagen prüft das UI automatisch verfügbare Zeitmodelle, Qualifikationen und Kolonnen. Geschützte private Kontaktdaten (`email_privat`, `telefon_privat`) werden ausschließlich an `admin` und `sachbearbeiter_lohn` ausgeliefert (`None` für alle anderen Rollen); Austritt/Wiedereintritt befristen offene Zeitmodelle automatisch, erhöhen `token_version` und dokumentieren jeden Statuswechsel lückenlos in `mitarbeiter_historie`.
- **Flexible Merkmale (`/merkmale`, `/api/v1/merkmale`):** Mandanten können eigene Zusatzfelder vom Typ `text`, `boolean` oder `select` für Mitarbeitende und Aufträge anlegen — wahlweise filterrelevant für Tabellenfilter sowie vor der DSGVO-Löschung sauber abgeräumt.
- **Granulare 12 Einzelrechte & Datenschutz-Abschottung (`MitarbeiterDetailDrawer` Tab 4):** Pro Beschäftigtem lassen sich Sichtbarkeits-Scope (*Keine / Eigene Kolonne / Eigene Abteilung / Mandant*) und 12 konkrete Funktionsschalter konfigurieren (inkl. Pro/Contra-Datenschutzhinweis). Backoffice-Konten bleiben dabei strikt an `erfasst_eigene_zeit = false` gebunden (`check_admin_readonly_kein_stempel`).
- **Konten-Ledger (`+/-`) & Korrekturspalte (`/urlaubskonto`, `/api/v1/arbeitszeitkonto/*`, `/api/v1/urlaubskonten/*`):** Überstunden-Auszahlungen und manuelle Kontokorrekturen (Urlaub/Überstunden) werden über `KontoBewegung` gebucht (`auszahlung`, `korrektur`, `uebertrag`, `verfall`), achten die `CLOSED_GOBD`-Monatssperre (`409`) und können nicht gelöscht, sondern ausschließlich per begründeter Gegenbuchung storniert werden. Die Zeitkarte (`zeitkarte_layers.py`) und `/urlaubskonto` weisen Resturlaub und Korrekturen konsistent mit `konto_stand()` aus.
- **REST-API (`X-API-Key` unter `/integrationen`):** Administratoren erzeugen SHA-256-gehashte API-Schlüssel mit Scope (`read`, `read_write`, `admin`) bei einmaliger Klartextanzeige — sowohl für reinen Datenabruf (Zeitkarten, DATEV, Auswertungen) als auch bidirektionalen ERP-Auftragsimport und Leistungsrückfluss (`X-API-Key`-Header).
- **Synchronisierte Kolonnen-Zuweisung & exklusiver Erfassungsmodus:** Wird in `/mitarbeiter` eine Haupt-Kolonne (`kolonne_id` bzw. `clear_kolonne: true`) gesetzt oder geändert, hält das Backend die Tabelle `KolonneMitglied` automatisch synchron. Zudem weist der Administrator hier verbindlich **genau einen Erfassungsmodus** (`kommen_gehen`, `auftragsbezogen`, `kolonne` oder `multikolonne`) zu, damit Feldmitarbeitende und Kolonnenführung niemals widersprüchliche Stempelflächen parallel sehen. Um jemanden als verantwortlichen **Kolonnenführer** einzusetzen, wird in `/mitarbeiter` die Rolle `kolonnenführer` gewählt **und** in `/teams` die Person als Führer der jeweiligen Kolonne benannt.
- **Erweiterte Auswertung, BMF-Auslands-VMA & GoBD-Ereignis-Suche (`/auswertung`, `/auftraege`, `/audit`):**
  - **Arbeitsnachweis & Fehlzeitenstatistik (`/auswertung`):** Flexibler Zeitraum, Einzel- oder Alle-Mitarbeiter-Filter, Kranken-/Ausfallquote, Bradford-Faktor, Monats- & Vergleichsdiagramme sowie Export als CSV, XLSX und PDF.
  - **Auftragsbezogener Leistungsnachweis (`/auftraege` & `/auswertung`):** 4-Quadranten-Leistungen (`ist_produktiv × ist_bezahlt`: produktiv/unproduktiv × bezahlt/unbezahlt), Budget-Soll vs. Ist, verknüpfte Bautagesberichte sowie **BMF-Auslands- & Übernachtungspauschalen** (Tabellenstand 2026 nach BMF-Schreiben vom 05.12.2025, z. B. Wien/Österreich 50 €/33 € + 117 € Hotel inkl. Mahlzeitenkürzung 20/40/40 % und sichtbarem Aktualitätshinweis über `/api/v1/aussendienst/vma-pauschalen`).
  - **Forensische Audit-Suche & GoBD-Archiv (`/audit`):** `GET /api/v1/audit/suche` korreliert Zeitbereich, Objekttyp (`zeitmodell`, `zeiteintrag`, `mitarbeiter`) und Bearbeiter über `audit_log` und `audit_change_history` samt 1-Klick-Export `GoBD Z1/Z2/Z3 (.zip)`.
- **GoBD-Nachvollziehbarkeit & Soft-Deaktivierung:** Konten werden über **Deaktivieren / Aktivieren** (`is_active`) geschaltet statt gelöscht; jede Anlage und Änderung wird in `change_history` (`mitarbeiter_angelegt`, `mitarbeiter_aktualisiert`) und in der Audit-Hash-Chain protokolliert.

---

## 2. Vier-Augen-Prinzip, MFA & Mandanten-Einstellungen (`/einstellungen`)

- **Vier-Augen-Prinzip (`/api/v1/vier-augen/*`):** Ein DB-CHECK (`Anforderer != Freigeber`) erzwingt zwei verschiedene Personen bei:
  1. Rückwirkenden Satzänderungen (`gueltig_von < heute`)
  2. Wiedereröffnung abgeschlossener Exportzeiträume (`export_wiedereroeffnung`)
  3. Admin-MFA-Resets (`mfa_reset`)
- **Branchen-Presets (`/einstellungen/branchen`):** Wahl aus `bau_handwerk`, `buero_agentur`, `einzelbetrieb`, `industrie_schicht`, `gastro_pflege` oder gezielte Modul-Flags (`PUT /api/v1/branchen/flags`).
- **Mandanten-Theme- & Kundenbranding-Umschalter (`/einstellungen`):**
  - **5 kuratierte Branchen-Presets:** `bau_orange` (*Bau-Orange*), `industrie_blau` (*Industrie-Blau*), `buero_smaragd` (*Büro-Smaragd*), `obsidian_gold` (*Obsidian-Gold*) und `alpin_graphit` (*Alpin-Graphit*).
  - **Optionale Markenfarbe & WCAG-AA-Kontrastprüfung:** Eigene Akzentfarbe (`#RRGGBB`) per Farbwähler oder Hex-Eingabe — sowohl Frontend als auch Backend prüfen vor dem Speichern das Kontrastverhältnis auf Weiß (`>= 4,5:1` nach WCAG AA; darunter blockiert `422`).
  - **Markenname, Hell/Dunkel-Modus & Live-Vorschau:** Optionaler individueller Firmenname im Header (`brand_name_override`, max. 64 Zeichen, Standard `TimeStamps`), Umschalter zwischen *Hell (Tageslicht)* und *Dunkel (Nachtschicht)* sowie sofortige Live-Vorschau mit *„Vorschau verwerfen“* vor der mandantenweiten Speicherung (protokolliert im Audit-Log unter `branding_aktualisiert`).
  - **API:** `GET /api/v1/branding` (für alle authentifizierten Mandanten-Nutzer zum Laden des aktiven Themes) sowie `GET/PUT /api/v1/settings/branding` (`admin`).

![Mandanten-Theme- und Kundenbranding-Umschalter mit Branchen-Presets, WCAG-AA-Kontrastprüfung und Team-Termine-Navigation](images/06-admin-mandanten-theme.png)
- **Modulares GPS- & OpenStreetMap-Add-on (`/einstellungen`, `GET/PUT /api/v1/settings/gps`):**
  - Aktivierungsschalter (`gps_addon_aktiv`), Erfassungs-Modus (`aus`, `optional`, `aussendienst_pflicht`, `immer_pflicht_mit_consent`), Standard-Radien (Grün/Gelb/Rot), Anti-False-Red-Genauigkeitsschwelle (`gps_max_accuracy_m`, Standard `150 m`) und DSGVO-Aufbewahrungsfrist (`gps_retention_days`, 7–3650 Tage).
  - **RBAC-GPS-Sichtbarkeitsmatrix:** Vier mandantenweite Schalter steuern in Kombination mit der Abteilungs-/Kolonnen-Isolation, wer Karten und Koordinaten in der Auswertung einsehen darf:

| Matrix-Flag | Zielrollen | Sichtbarkeits-Scope |
|---|---|---|
| `gps_sichtbar_admin` | `admin` | Mandantenweit alle Mitarbeitenden |
| `gps_sichtbar_zentral_hr` | `pruefer_readonly`, mandantenweite `sachbearbeiter_lohn` | Mandantenweit (nur lesend) |
| `gps_sichtbar_abteilungsleiter` | `disponent`, `projektleiter`, `kolonnenführer`, bereichsbezogene `sachbearbeiter_lohn` | Strikt auf eigene Abteilung / Kolonne begrenzt |
| `gps_sichtbar_mitarbeiter_eigene` | `mitarbeiter` (und eigene Stempel) | Ausschließlich eigene Stempel-Karten; fremde Koordinaten strikt gesperrt |

  Ist die Sichtbarkeit für eine Rolle deaktiviert, maskiert das Backend Koordinaten, Karte und Distanzen serverseitig (`gps_redacted: true`), während Arbeitszeiten und Statuswerte erhalten bleiben.

![GPS- und OpenStreetMap-Einstellungen mit Radien-Vorschau und 4-Rollen-Sichtbarkeitsmatrix](images/07-admin-gps-rollenmatrix.png)
- **SMTP & Geheimnisschutz:** SMTP-Passwörter werden über `SETTINGS_ENCRYPTION_KEY` **Fernet-verschlüsselt** gespeichert; `SMTP_ALLOW_PRIVATE_HOSTS=false` schützt im Standard gegen SSRF auf interne Netzziele.
- **Feiertage nach Bundesland & Betriebsferien (`/api/v1/arbeitszeitkalender`):** Importiert gesetzliche Feiertage für alle **16 deutschen Bundesländer** und verwaltet Betriebsferien sowie Soll-Arbeitszeitkalender.

---

## 3. 3-Stufen-Monatsabschluss & Retro-Deltas (`/monatsabschluss`)

1. **Stufe 1 — Mitarbeiter-Freigabe (`POST /{jahr}/{monat}/freigabe`):** Beschäftigte bestätigen ihre Monatsstunden inkl. optionalem Kommentar.
2. **Stufe 2 — Vorgesetzten-Prüfung (`POST /{user_id}/{jahr}/{monat}/pruefung`):** `GET .../checkliste` prüft vorab auf offene Blocker (offene Schichten, fehlende Stempel, offene Anträge/Korrekturen, unbestätigte ArbZG-Verstöße → `409`). ArbZG-Hinweise verlangen eine explizite Kenntnisnahme (`arbzg_bestaetigt: true`).
3. **Stufe 3 — Lohn-Festschreibung (`POST /{user_id}/{jahr}/{monat}/festschreibung`):** Friert den Monat als **`CLOSED_GOBD`** ein. Nachträgliche Korrekturen verändern niemals den eingefrorenen Monat, sondern erzeugen signierte **Retro-Deltas** (`POST /api/v1/monatsabschluesse/retro-deltas`) im offenen Folgemonat.
- **Festgehalt-Doppelzahlungsschutz:** `PATCH .../festgehalt` verhindert die versehentliche Doppelvergütung regulärer Sollstunden im Lohnexport.

---

## 4. Audit-Hash-Chain, DATEV, GoBD Z1–Z3 & Compliance

- **Audit-Hash-Chain v2 (`/api/v1/audit/*`):** Jeder relevante Zustandswechsel wird in derselben Datenbank-Transaktion mit `sequence_number`, `previous_hash` und `current_hash` verkettet. `GET /api/v1/audit/verify-integrity` prüft die Kette jederzeit lückenlos auf Manipulationen.
- **DATEV & Lohn-Export (`/api/v1/lohn-export/*`, `/api/v1/datev/*`):** Dry-Run-Vorschau, festschreibende Export-Läufe mit SHA-256-Prüfsumme und Lohnarten-Mapping, DATEV-Lohnimportdatenservice mit Fernet-verschlüsselten Zugangsdaten und lokaler `pruefe_format()`-Prüfung vor Upload.
- **GoBD Z1/Z2/Z3 Betriebsprüfungspaket (`GET /api/v1/export/gobd-z1z2z3`):** Erzeugt ein deterministisches ZIP inkl. GDPdU-`index.xml`, `mitarbeiter.csv`, `zeiteintraege_roh.csv`, `monatsabschluesse.csv`, `retro_deltas.csv`, `aenderungshistorie.csv` und SHA-256-`pruefprotokoll.txt` (inkl. CSV-Formel-Injektionsschutz und `Cache-Control: no-store, private`).
- **Arbeitsunfälle (SGB VII § 193) & JArbSchG:** Erfassung (`/api/v1/arbeitsunfaelle/*`), Überwachung der 3-Tage-BG-Meldefrist, BG-Melde-PDF; medizinische Angaben gelangen niemals in Audit- oder Anwendungslogs.
- **DSGVO (`/api/v1/gdpr/*`, `/api/v1/data-breach/*`):** Selbstauskunft (`export-my-data`), Löschworkflow unter Wahrung gesetzlicher GoBD-Aufbewahrungsfristen sowie Meldeprozess nach Art. 33/34 DSGVO.
