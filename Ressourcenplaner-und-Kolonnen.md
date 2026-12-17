# Ressourcenplaner, Kolonnen & Sätze

Dieses Kapitel beschreibt Einsatzplanung, Kolonnensteuerung, Schichtzyklen, den Regel-Simulator sowie Qualifikationen und zeitlich versionierte Stundensätze.

---

## 1. Einsatzplanung, Kolonnen & Arbeitspläne

### 1.1 Planungstafel, Sammelstempeln & Kapazitäts-Konfliktprüfung (`/planer`, `/teams`)
- **Kolonnen & Sammelstempeln (`/teams`):** Beschäftigte werden Kolonnen zugeordnet (im Demo-Seed z. B. *Hochbau Team Nord* unter Markus Weber und *Tiefbau Team Süd* unter Jan Hoffmann). Kolonnenführer sehen und koordinieren ihre eigene Kolonne; Disposition und Projektleitung planen mandantenweit. Über **`KolonnenStempelPanel`** (*„Kolonne geschlossen stempeln“*, `POST /api/v1/zeiterfassung/kolonne-stempeln`) stempeln Kolonnenführer (für ihre eigene Kolonne) und Admins ausgewählte oder alle Mitglieder geschlossen ein (`kommen`) bzw. einzeln oder komplett in den Feierabend (`gehen`, inkl. optionaler Auftragsverknüpfung und Auto-Abschluss offener Auftragsbuchungen). Im Modus `multikolonne` löst der Buchungsservice die aktiven Kolonnenmitglieder serverseitig direkt aus der Datenbank auf.
- **Einsatzplaner (`/planer`):** Visuelle Tafel für Mitarbeitende, Kolonnen und Maschinen inklusive gespeicherter Ansichten, Serieneinsätzen (`/api/v1/planung/serien`) und mobiler Mitarbeiter-Bestätigung unter `/meine-termine` (heißt im Menü für Mitarbeitende **„Meine Termine“** und erscheint für Admins/Disposition kontextabhängig als **„Team-Termine“**).
- **Konflikte & Ersatzsuche (`/api/v1/planung/konflikte`):** Erkennt Doppelbelegungen, Urlaubs-/Krankheits-Sperrzeiten, fehlende/abgelaufene Zertifikate (`/zertifikate`) sowie ArbZG-Ruhezeitverletzungen und schlägt freien Ersatz vor (`/eintraege/{id}/ersatz`).

![Ressourcenplaner mit Planungstafel SOLL und Kolonnen-Zuordnung](images/03-ressourcenplaner-kolonnen.png)

### 1.1a Planer 2.0 — Dispositions-Arbeitsplatz (`/planer`)
Der überarbeitete Dispositions-Arbeitsplatz (**Planer 2.0**) vereint Wochen-, 2-Wochen- und Monatsplanung in einer gemeinsamen Tafel ohne automatisches Speichern beim bloßen Ziehen (*Bestätigen-vor-Speichern*):
- **Kalender-Horizonte & Markierungen:** Umschaltbar zwischen **Woche** (83 px/Tag mit `Slot · Auftrag`-Chips), **2 Wochen** (58 px/Tag) und **Monat** (22 px/Tag mit bis zu vier Schicht-Bändern). Woche und 2 Wochen beginnen stets montags, der Monat am 1.; ISO-Kalenderwochen, Wochenenden (Sa/So), Feiertage und die Heute-Spalte sind klar gekennzeichnet.
- **Einklappbares Auftrags-Dock & Ressourcen-Spuren:** Links listet das Dock aktive/pausierte Aufträge mit Suche (Nummer/Name/Ort), Soll-/Ist-/Rest-Stunden-Balken und abgeleiteten *„bisher eingeplant“*-Qualifikationen/-Geräten. Die Tafel gruppiert Spuren für **Mitarbeiter**, **Kolonnen** (Aggregat-Spur ohne Doppelzählung in den Kopfsummen), **Fahrzeuge** und **Maschinen** (inklusive Fahrzeug-/Maschinen-Hauptressourcen über Migration `a8b9c0d1e2f3`) samt integrierter **Fehlzeiten-Schublade**.
- **Aktionsleiste, Schnellaktionen, Woche kopieren & Ersatz-Assistent:** Oben steuern die klebende Aktionsleiste (`aria-live="polite"`) sowie Schnellaktionen (*„+ Einsatz / Serientermin“*, *„+ Projektphase planen“*, *„Entwürfe bestätigen“* via `POST /api/v1/planungstafel/einsaetze/bestaetigen`) jede Änderung mit Live-Vorschau vor dem Speichern. Über **Woche kopieren** (`POST /api/v1/planungstafel/woche-kopieren` mit `dry_run`-Vorschau) werden bestehende Wochenpläne unter Prüfung aller Abwesenheiten, Feiertage, 11h-Ruhezeiten und Bedienpflichten übertragen; bei Konflikten schlägt der **1-Klick-Ersatz-Assistent** (`GET /api/v1/planungstafel/ersatzvorschlag`) sofort freie Mitarbeitende vor.
- **Atomarer Batch & erweiterte Konfliktprüfung (`POST /api/v1/planungstafel/zuweisung`):** Plant 1–50 Ziele über bis zu 62 Tage (max. 500 Einsätze) atomar in einem Request mit AuditLog-Eintrag (`zuweisung_einsaetze`). Genehmigte Abwesenheiten werden pro Tag übersprungen und transparent gemeldet; die Live- und Server-Prüfung umfasst neben harten Konflikten (`doppelbelegung`, `abwesenheit`, `maschinenkonflikt`, `auftrag_inaktiv`, `ruhezeit` inkl. `vortag_einsaetze` für den ersten Sichttag) auch den weichen Hinweis `wegezeit` (`< 30 Min.` Abstand zwischen zwei verschiedenen Aufträgen am selben Tag, `GET /api/v1/planungstafel/hinweise`).
- **Fokus-Zoom-Walkthroughs (Videos `16–19`):** Auf GitHub Pages und im App-Hilfe-Hub (`/hilfe`, `/demo-videos`) ergänzen [`planer-wochenplan.webm`](https://ralle1976.github.io/timestamps/#video-16) ([MP4](https://ralle1976.github.io/timestamps/videos/planer-wochenplan.mp4)), [`planer-serien-phasen.webm`](https://ralle1976.github.io/timestamps/#video-17) ([MP4](https://ralle1976.github.io/timestamps/videos/planer-serien-phasen.mp4)), [`ersatz-assistent.webm`](https://ralle1976.github.io/timestamps/#video-18) ([MP4](https://ralle1976.github.io/timestamps/videos/ersatz-assistent.mp4)) und [`schichten-auswertung.webm`](https://ralle1976.github.io/timestamps/#video-19) ([MP4](https://ralle1976.github.io/timestamps/videos/schichten-auswertung.mp4)) diesen Abschnitt live.

### 1.2 Bidirektionale Arbeitspläne (`/api/v1/arbeitsplaene`)
- Ermöglicht die wechselseitige Planung sowohl aus **Mitarbeiter-Sicht** als auch aus **Auftrags-Sicht** (`AuftragWorkplanPutRequest` über `mitarbeiter_ids`, Zeitraum, Kolonne und `PlanStatus` wie `ENTWURF`), inklusive Konfliktprüfung und optionaler begründeter Ausnahmefreigabe.

### 1.3 Abkoppelbarer DSGVO-Zweitmonitor (`/planer/monitor`)
- Stellt für Werkstatt- oder Leitstands-Displays eine streng gefilterte **Whitelist-Ansicht** bereit (`GET /api/v1/planungstafel/monitor/board`).
- **Datenschutz:** Keine Krankheitsdiagnosen, keine AU-Details und keine Lohn-/Kostensätze — Abwesenheiten erscheinen neutral als *„Abwesend“*.
- **Authentifizierung:** Über revokierbare Geräte-Tokens (`X-Monitor-Token`, optional mit PIN) oder ein reguläres Backoffice-JWT.

### 1.4 Modulares GPS-Geofencing, OSM-Pin-Picker & Routen-Auswertung
- **Modulares GPS-Geofencing (`/einstellungen`, `GET /api/v1/gps/policy`):** Pro Mandant optional aktivierbar (`aus`, `optional`, `aussendienst_pflicht`, `immer_pflicht_mit_consent`). Stempelungen werden per Haversine-Distanz gegen den nächstgelegenen aktiven Auftrags-Standort in Zonen bewertet (**Grün** im Zielradius, **Gelb** in der Toleranzzone, **Rot** außerhalb). Ein **Streuungs-Schutz** (*Anti-False-Red*) vergibt bei grober Ortung (z. B. Android Fused Location / WLAN / Desktop-IP über `gps_max_accuracy_m` oder Überschneidung des Genauigkeitskreises mit der Toleranzzone) ehrlich den Status `uncertain_accuracy` statt Falsch-Rot.
- **OSM-Auftrags-Pin-Picker (`/auftraege`, `GET /api/v1/auftraege/geocode`, `/api/v1/auftraege/{id}/standorte`):** Verwaltung und Disposition hinterlegen pro Auftrag **1..N Standort-Pins** (z. B. *Haupteingang* als Primär-Pin + *Liefertor Hinterhof*) per OpenStreetMap-Nominatim-Adresssuche, Klick/Drag auf der Karte oder Doppelklick zur Positionsübernahme — inklusive optionaler auftragsspezifischer Grün-/Gelb-Radien.

![OpenStreetMap-Auftrags-Pin-Picker mit Grün- und Gelb-Geofence-Zonen](images/04-osm-auftrags-pin-picker.png)

- **OSM-Routen- & Zeitachsen-Viewer (`/auswertung` → Tab *„GPS & Route“*, `GET /api/v1/gps/schicht-auswertung`):** Synchronisierte Ansicht aus chronologischen Schicht-Wegpunkten (Schicht A + B: Kommen, Auftragswechsel, Pause, Gehen) links und OpenStreetMap-Karte rechts mit Luftlinien-Route, Grün-/Gelb-/Rot-Auftragszonen, halbtransparenten Genauigkeitskreisen (`±accuracy_m`) und Fused-Location-Warnhinweis — strikt gefiltert durch Abteilungs-/Kolonnen-RBAC und die mandantenweite Sichtbarkeits-Matrix.

![OpenStreetMap-Routen- und Zeitachsen-Viewer mit chronologischen Wegpunkten](images/05-osm-gps-route-timeline.png)

---

## 2. Schichtplanung & 45-Paar-Regel-Simulator

### 2.1 Schichtplanung (`/schichtplan`)
- Verwaltet Schichtdefinitionen (Früh `F`, Spät `S`, Nacht `N`, Wochenende `WE`, Frei `FREI`), Schichtgruppen, Zyklen inkl. **Run-Length-Validierung** (`POST /schichtplan/zyklen/validieren` gegen mind. 11 h Ruhezeit nach ArbZG § 5), Tausch-Workflows (`/tausche`) und Zuschlags-Vorschauen (`/zuschlaege`).

### 2.2 Arbeitszeitmodelle (5 Typen inkl. Arbeitstagen & Befristung) & Regel-Simulator (`/zeitmodelle`, `/api/v1/regeln/*`)
- **Alle 5 Modelltypen:** Wochenmodell, Monatsmodell, Jahresmodell (inkl. konkreter Arbeitstage je Monat/Tag), Saisonmodell und **Gleitzeit-Ampelkonto** (mit `sollstunden` + `arbeitstage`), jeweils vererbbar und im bestehenden Zuweisungsblock nachträglich befristbar (`PATCH /api/v1/zeitmodelle/zuweisungen/{id}`). Im Zweifelsfall zeigen `08-zeitmodelle-und-simulator.webm` und `/hilfe` Schritt für Schritt Einrichtung und Simulator-Beweis.
- **7 Onboarding-Vorlagen:**
  1. `FULLTIME_40H` (Vollzeit 40 h)
  2. `CRAFT_MON_THU_85_FRI_60` (Handwerk Mo–Do 8,5 h, Fr 6,0 h + 15 Min. Karenz)
  3. `PARTTIME_20H` (Teilzeit 20 h)
  4. `FLEXTIME_AMPEL` (Gleitzeit mit Ampelkonto)
  5. `SHIFT_CYCLE_3` (3-Schichtbetrieb)
  6. `MINIJOB_2026_603` (Minijob-Grenze)
  7. `APPRENTICE_U18_JARBSCHG` (Azubi unter 18 nach JArbSchG)
- **45-Paar-Ausschlussmatrix (`PAIRWISE_EXCLUSION_MATRIX`):** Prüft alle 45 Kombinationen aus 10 Regelmerkmalen. Unzulässige Paare blockieren hart mit `422 RULE_CONFLICT` (`HARD_BLOCK`); risikobehaftete Kombinationen (`WARN_ACK`) erfordern eine auditierte `PolicyRiskAcknowledgement` mit Rechts-/BV-Referenz.
- **Live-Simulator (`POST /api/v1/regeln/simulate`):** Berechnet gegen eine Testschicht (Soll, Stempelung, Pause, Auftrag) sofort Nettozeit, Karenzabzug, Rundung, § 3b-Zuschläge und Compliance-Blocker ohne Produktivdaten zu verändern.
- **Bi-temporale Versionierung:** Regeländerungen gelten erst ab `effective_from` und lassen vergangene Abrechnungszeiträume unangetastet.

---

## 3. Qualifikationen & zeitlich hinterlegte Stundensätze (`/saetze`)

TimeStamps trennt **Lohnsatz** (Vergütung), **internen Kostensatz** (Kalkulation), **Verrechnungssatz** (Kundenpreis) und **Zuschlagssatz** — jeweils mit Gültigkeitszeitraum (`gueltig_von` / `gueltig_bis`).

### 3.1 Demo-Seed-Qualifikationen & Stundensätze (`scripts/demo_seed/qualifikation_saetze.py`)

Der fiktive Demo-Mandant *Mustermann Bau GmbH* belegt die zeitliche Historisierung mit folgenden 4 Qualifikationen (aktuelles Jahr plus Vorjahressatz `gueltig_von` / `gueltig_bis` Vorjahr für historische Nachkalkulationen):

| Qualifikation | Aufgabenbereich | Aktueller Lohnsatz (€/h) | Aktueller Kostensatz (€/h) | Vorjahres-Lohnsatz (€/h) | Vorjahres-Kostensatz (€/h) |
|---|---|---:|---:|---:|---:|
| **Maurer/in** | Mauerwerk, Rohbau und Ausbauarbeiten | **26,50 €** | 21,00 € | 25,30 € | 20,10 € |
| **Betonierer/in** | Bewehrung, Einbau und Betonierarbeiten | **27,80 €** | 22,50 € | 26,60 € | 21,60 € |
| **Polier/in** | Baustellenleitung, Ausführung und Disposition | **31,40 €** | 24,00 € | 30,20 € | 23,10 € |
| **Bauleiter/in** | Bauleitung, Aufmaß und Bauherrenbetreuung | **38,00 €** | 29,50 € | 36,80 € | 28,60 € |

Ergänzend werden im Demo-Seed beispielhafte **Leistungspositionen** (`auftraege_leistungen.py`) und **Mitarbeiter-Stundensätze** (aktuelles Jahr vs. Vorjahr) sowie geplante Tarif-Slices (`wave2a_daten.py`, z. B. Tarifsatz `MAURER` `47,50 €/h`) angelegt, um Stichtags-Abfragen und Soll-Ist-Nachkalkulationen zu demonstrieren.

### 3.2 Schutzregeln, Stichtag-Tarife, § 3b EStG & MiLoG
- **Keine Überschneidungen:** Überlappende Satzzeiträume liefern `409 satz_ueberschneidung`.
- **Vier-Augen bei Rückwirkung:** Änderungen mit `gueltig_von < heute` erfordern den Vier-Augen-Freigabe-Workflow (`409 vier_augen_erforderlich`).
- **Stichtag-Tarife (`/api/v1/tarif-slices`):** Partitionieren Tarifsätze anhand eines `reference_date` in `current`, `scheduled` und `historical` und protokollieren jede Anlage atomar in `/api/v1/audit-history`.
- **§ 3b EStG & MiLoG:** Strikte Trennung zwischen arbeitsrechtlicher Nachtarbeit (23:00–06:00 Uhr, ArbZG § 2 Abs. 3) und steuerfreien Zuschlägen nach § 3b EStG (20:00–06:00 Uhr 25 %, Kernnacht 00:00–04:00 Uhr 40 % bei Beginn vor 00:00 Uhr, inkl. 50 €/h- bzw. 25 €/h-Deckelung). `GET /api/v1/milog/status` prüft Lohnsätze gegen den Mindestlohn (`DEFAULT_MINDESTLOHN_EUR=13.90`).
- **Nachkalkulation (`POST /api/v1/nachkalkulation/berechnen`):** Bewertet Buchungen stets mit den zum jeweiligen Leistungsdatum gültigen historischen Sätzen (CSV/PDF-Export).
