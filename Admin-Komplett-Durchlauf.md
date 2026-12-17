# Admin-Komplett-Durchlauf (Einrichtung bis Monatsabschluss)

Diese Schritt-für-Schritt-Anleitung führt Administratoren und Backoffice-Leitungen einmal vollständig von oben bis unten durch alle Module von **TimeStamps** — inklusive Mandanten-Setup, Kolonnen & Mitarbeitenden, Aufträgen mit großer Desktop-GPS-Karte, Bauakte mit Multi-Upload/Ordnern/GoBD-Storno, GPS-Routenauswertung, ArbZG-Compliance sowie Design- & Kunden-Branding.

> **Hinweis zu Screenshots & Video-Abdeckung:** Alle Abbildungen wurden gegen den Live-Demo-Stand („Mustermann Bau GmbH“) in Hell- und Dunkel-Darstellung (`1280×720`) erstellt und visuell geprüft. Insgesamt **19 einheitlich vertonte Walkthrough-Videos** (alle `01–19` direkt im **[Video-Player](https://ralle1976.github.io/timestamps/)** sowie auf `/hilfe` und `/demo-videos`) begleiten diesen Leitfaden — insbesondere [`04-admin-komplettablauf.webm`](https://ralle1976.github.io/timestamps/#video-04), [`06-mitarbeiter-merkmale-historie.webm`](https://ralle1976.github.io/timestamps/#video-06), [`07-berechtigungen-und-konten.webm`](https://ralle1976.github.io/timestamps/#video-07), [`08-zeitmodelle-und-simulator.webm`](https://ralle1976.github.io/timestamps/#video-08), [`09-planer-schichtplan-regiebericht.webm`](https://ralle1976.github.io/timestamps/#video-09), [`10-auswertung-monatsabschluss-datev.webm`](https://ralle1976.github.io/timestamps/#video-10), [`11-kiosk-und-gobd-audit.webm`](https://ralle1976.github.io/timestamps/#video-11), [`12-rest-api-und-erp-schnittstelle.webm`](https://ralle1976.github.io/timestamps/#video-12), [`14-ressourcenplaner-auslastung-vr-cockpit.webm`](https://ralle1976.github.io/timestamps/#video-14), [`15-api-sandbox-rechtskompass-gobd.webm`](https://ralle1976.github.io/timestamps/#video-15) sowie die Glas-Studio-Fokus-Zooms [`16`–`19`](https://ralle1976.github.io/timestamps/#video-16).

---

## Schritt 1: Anmeldung im getrennten Admin-Portal (`/admin/login`)

Bei aktiviertem `ADMIN_LOGIN_SEPARATE=true` melden sich Konten mit der Rolle `admin` über das separate Verwaltungs-Portal `/admin/login` an (normale Mitarbeitende nutzen `/login`).

![Standard-Anmeldeseite im hellen Tageslicht-Design](images/01-login-light.png)

1. Öffnen Sie `/admin/login`.
2. Im produktiven Betrieb geben Sie E-Mail und Passwort (plus ggf. TOTP-2FA oder WebAuthn-Passkey) ein.
3. Im Demo-Betrieb (`DEMO_MODE=true`) starten Sie optional über **„Eigene Demo-Sandbox starten“** (sofortiges Lade-Feedback) eine isolierte 60-Minuten-Mandantenkopie (abgesichert per PostgreSQL-RLS) und klicken auf **„Als Demo-Admin anmelden“**. Im grünen Sandbox-Banner stehen zudem jederzeit **„Demo-Tour“** und **„Handbuch & Wiki“** bereit.
4. In der Sachbearbeiter-Inbox (`/korrekturen`), Wochen-/Monats-Zeitkarte und GPS-Routenauswertung zeigen **Zeitzonen-Badges** automatisch `event_timezone` samt Vergleich **Ortszeit · Berlin** für alle Auslands-Stempel an.

![Getrenntes TimeStamps Admin-Portal mit Demo-Sandbox-Option](images/02-admin-login-dark.png)

![Sachbearbeiter-Korrektur-Inbox mit Zeitzonen-Badge für Auslands-Stempel](images/25-clerk-timezone-badge-inbox.png)

---

## Schritt 2: Tages-Cockpit & Hell-/Dunkel-Umschaltung (`/cockpit`)

Nach dem Login landen Verwaltungsrollen im **Tages-Cockpit**. Über das Mond-/Sonnen-Symbol oben rechts wechseln Sie jederzeit zwischen **Hell (Tageslicht)** und **Dunkel (Nachtschicht)** mit warmen, kontrastgeprüften (`>= 4,5:1`) Semantik-Tokens.

![Admin-Tages-Cockpit im hellen Tageslicht-Design](images/03-admin-cockpit-light.png)

![Admin-Tages-Cockpit im dunklen Nachtschicht-Design](images/04-admin-cockpit-dark.png)

---

## Schritt 3: Mitarbeiter, Rollen & Kolonnen (`/mitarbeiter`, `/teams`)

### 3a. Zentrale Mitarbeiter- & Rollenverwaltung (`/mitarbeiter`) & Merkmale (`/merkmale`)
Unter **Mitarbeiter & Modelle → Mitarbeiter & Rollen** (`/mitarbeiter`, `MitarbeiterPage`) prüft ein Statusband vor Neuanlagen automatisch alle Voraussetzungen (**Zeitmodelle, Qualifikationen, Kolonnen**, `GET /api/v1/mitarbeiter/voraussetzungen`), bevor Stammdaten, Rollen, Merkmale, Lebenszyklus-Historie und Konten gepflegt werden:

1. Klicken Sie auf **„+ Neuer Mitarbeiter“**, geben Sie Vor-/Nachname, geschäftliche (und optional durch Admin/Lohn geschützte private) Kontaktdaten, **Personalnummer**, **Namenskürzel**, **Abteilung** (inkl. Stammabteilung), **Qualifikation**, Start-Zeitmodell, **Rolle** (`mitarbeiter`, `kolonnenführer`, `disponent`, `projektleiter`, `sachbearbeiter_lohn`, `admin`, `pruefer_readonly`) sowie den **exklusiven Erfassungsmodus** ein.
2. Über **Merkmale (Eigene Felder)** (`/merkmale`) definieren Administratoren beliebige Zusatzattribute (`text`, `boolean`, `select`) für Mitarbeitende oder Aufträge — filterrelevante Attribute (z. B. *Konfektionsgröße*, *Arbeitsschuhgröße*, *Kranzugang*) erscheinen direkt als wählbare Tabellenspalten und Filter auf `/mitarbeiter` und `/auftraege`.
3. Im **Detail-Drawer** (`MitarbeiterDetailDrawer`) wechseln Sie nahtlos durch 4 Reiter: **Stammdaten & Merkmale** (inkl. Ausscheiden/Wiedereintritt), **Lebenszyklus-Historie** (Eintritt, Beförderung, Zeitmodell-/Abteilungswechsel, Austritt), **Konten (`+/-`)** (Auszahlungen/Korrekturen mit GoBD-Gegenbuchungs-Storno) und **Berechtigungen** (Datenschutz-Pro/Contra-Abschottung + 12 einzeln schaltbare Rechte).
4. **Zwei-Konten-Prinzip & Kolonnenführer-Einrichtung:** Für Backoffice-Rollen (`admin`, `disponent`, `projektleiter`, `sachbearbeiter_lohn`, `pruefer_readonly`) setzt das Backend `erfasst_eigene_zeit` automatisch auf `false`; für `kolonnenführer` und `mitarbeiter` bleibt das Selbst-Stempeln aktiv (*„Stempelt selbst“*). Um jemanden als Kolonnenführer einzusetzen, wählen Sie hier die Rolle **`Kolonnenführer`** **und** bestimmen die Person anschließend unter `/teams` als verantwortlichen Führer der Kolonne.

### 3b. Kolonnen, Kolonnenführer & Sammelstempeln (`/teams`)
Unter **Disposition & Einsatz → Kolonnen & Mitarbeiter** (`/teams`) verwalten Sie aktive und deaktivierte Kolonnen (Soft-Delete statt hartem Löschen, damit historische Buchungen auswertbar bleiben):

1. Klicken Sie auf **„+ Neue Kolonne“**, vergeben Sie Namen, Beschreibung und benennen Sie optional einen **Kolonnenführer**.
2. Auf den Kolonnenkarten löst die Oberfläche den Namen des Kolonnenführers automatisch lesbar auf und markiert zugewiesene Teams.
3. Über die Filter-Schaltflächen **Aktiv / Inaktiv** wechseln Sie zwischen laufenden und archivierten Kolonnen; über das Aufklapp-Symbol pflegen Sie direkte Mitgliederzuweisungen.
4. Über das oben eingeblendete **`KolonnenStempelPanel`** (*„Kolonne geschlossen stempeln“*) können Admins bei Bedarf ebenfalls ausgewählte oder alle Mitglieder einer Kolonne geschlossen ein- oder ausstempeln (für Admins selbst bleibt das eigene Stempeln aus Revisionsgründen gesperrt).

![Kolonnen-Verwaltung mit aufgelösten Kolonnenführer-Namen und Aktiv-/Inaktiv-Filter](images/06-admin-teams-kolonnen.png)

---

## Schritt 4: Arbeitszeitmodelle & 45-Paar-Regelsimulator (`/zeitmodelle`)

Unter **Mitarbeiter & Modelle → Zeitmodelle & Regeln** (`/zeitmodelle`) konfigurieren Sie gesetzliche und tarifliche Arbeitszeitregeln:

1. Wählen Sie eine der **7 Onboarding-Vorlagen** (`FULLTIME_40H`, `CRAFT_MON_THU_85_FRI_60`, `PARTTIME_20H`, `FLEXTIME_AMPEL`, `SHIFT_CYCLE_3`, `MINIJOB_2026_603`, `APPRENTICE_U18_JARBSCHG`).
2. Die **45-Paar-Ausschlussmatrix** blockiert unzulässige Merkmalskombinationen automatisch (`422 RULE_CONFLICT`).
3. Im **Live-Rechen-Simulator** prüfen Sie gegen eine Testschicht sofort Brutto-/Nettozeit, Karenzabzug, Pausenautomatik nach ArbZG § 4 und steuerfreie § 3b-EStG-Zuschläge ohne Produktivdaten zu verändern.

![Arbeitszeitmodelle, 7 Vorlagen und 10-Stufen-Rechensimulator](images/05-admin-mitarbeiter-zeitmodelle.png)

---

## Schritt 5: Aufträge, große Desktop-GPS-Karte, OSM-Nadel & Zonen-Schwellenwerte (`/auftraege`)

Unter **Aufträge & Baustellen-Akte → Aufträge & Leistungen** (`/auftraege`) pflegen Sie Kundenaufträge, Leistungsverzeichnis-Positionen und **georeferenzierte Baustellen-Standorte** (OpenStreetMap).

1. Wählen Sie links einen Auftrag (z. B. *Neubau Kita Sonnenblume (`AUF-2026-01`)*) — Sie sehen rechts die hinterlegten Leistungen sowie direkt darunter die **große Desktop-GPS-Karte** (`440 px` Kartenhöhe auf Desktop).
2. Über die OpenStreetMap-Suche, einen Klick auf die Karte oder **Drag-&-Drop der Pin-Nadel** setzen bzw. korrigieren Sie die Zielkoordinaten.
3. Für jeden Standort sehen Sie die klare **Grün / Gelb / Rot Schwellenwert-Legende** (Standard `<= 100 m` Grün = Zielzone, `<= 300 m` Gelb = Toleranzzone, `> 300 m` Rot = außerhalb; Streuungsschutz über `gps_max_accuracy_m`, Standard `150 m`) und passen die Radien bei Bedarf direkt pro Standort an.
4. Über **„Vollbild“** vergrößern Sie die Baustellenkarte mit 1 Klick auf die gesamte Bildschirmfläche; mit **Esc** oder **„Schließen“** kehren Sie zurück.

![Aufträge mit großer Desktop-GPS-Karte, Standort-Pins und Grün/Gelb/Rot-Radien](images/07-admin-auftraege-gps-map.png)

![1-Klick Vollbild-Modus der Auftrags-GPS-Karte mit allen Standort-Pins](images/08-admin-auftraege-gps-fullscreen.png)

---

## Schritt 6: GPS-Timeline-Viewer & alle GPS-Statuswerte (`/auswertung` → *GPS & Route*)

Unter **Auswertung & Zeitkarten** (`/auswertung`) im Tab **„GPS & Route“** prüfen Berechtigte gemäß der mandantenweiten Sichtbarkeitsmatrix die erfassten Schicht-Wegpunkte (Kommen, Auftragswechsel, Pause, Gehen):

1. Wählen Sie Mitarbeiter (z. B. *Lukas Becker*) und Zeitraum (*Heute* oder *7 Tage*).
2. Links erscheinen chronologische Wegpunkte mit Distanz, Genauigkeitskreis (`±m`) und Zonenbewertung; rechts zeichnet die **OpenStreetMap-Routenkarte** (ebenfalls mit 1-Klick-Vollbild-Schalter) die Tagesroute und Genauigkeitskreise.

![GPS-Timeline-Viewer mit OpenStreetMap-Route, Zonen-Legende und Streuungsschutz](images/09-admin-gps-route-timeline.png)

### Erfasste GPS- & Zonen-Statuswerte im Überblick

| Bereich | Statuswert (`API`) | Bedeutung im Betrieb |
|---|---|---|
| **Erfassung** | `captured_high_accuracy` | Präzises GNSS-Signal (Desktop `<= 25 m`, Mobil `<= 65 m`) |
| **Erfassung** | `captured_coarse_or_fused` | Grobe Ortung (WLAN / Funkzelle / Android Fused Location) — schützt vor Fehlalarmen |
| **Erfassung** | `permission_denied` | Browser-/Geräteberechtigung verweigert |
| **Erfassung** | `signal_unavailable` | Kein Positions-Fix empfangbar (z. B. Tiefgarage / Rohbau) |
| **Erfassung** | `timeout` | Zeitüberschreitung der Geolocation-Abfrage |
| **Erfassung** | `not_supported` | Endgerät oder Kontext unterstützt keine Geolocation |
| **Erfassung** | `skipped_by_user` | Beschäftigte/r hat freiwillig *„Ohne Standort stempeln“* gewählt |
| **Erfassung** | `disabled_by_policy` | GPS-Add-on im Mandanten deaktiviert (`gps_addon_aktiv = false` oder `aus`) |
| **Quelle** | `gnss_candidate` / `fused_or_network_possible` / `unavailable` | Heuristische Unterscheidung zwischen echtem GNSS-Fix und Netzwerk-/Fused-Ortung |
| **Plattform** | `android` / `ios` / `desktop` | Erkanntes Endgerät für abgestimmte Genauigkeits- und Hilfe-Hinweise |
| **Zonen-Ampel** | `green` / `yellow` / `red` | Abstand `<= radius_green_m`, `<= radius_yellow_m` bzw. darüber |
| **Zonen-Ampel** | `uncertain_accuracy` | **Anti-False-Red**: Genauigkeitskreis schneidet die Toleranzzone oder überschreitet `gps_max_accuracy_m` |
| **Zonen-Ampel** | `unknown` | Keine Koordinaten oder kein aktiver Auftrags-Standort hinterlegt |

---

## Schritt 7: Bauakte mit Multi-Upload, Ordnerstruktur & GoBD-Storno (`/auftraege/:orderId`)

Über den Button **„Bauakte & Fotos“** am Auftrag (oder direkt aus der Baustellenliste) öffnen Sie die revisionssichere Auftrags-Bauakte.

1. **Ordner & Gewerke anlegen/filtern:** Standardmäßig stehen *Allgemein*, *Pläne & Statik*, *Aufmaß & Fotos*, *Regie & Protokolle* und *Abnahme* bereit; über **„+ Ordner anlegen“** fügen Sie auftragsspezifische Gewerke-Ordner (z. B. *Elektro OG*) hinzu.
2. **Mehrfach-Upload (`multiple` & Drag-&-Drop):** Ziehen Sie bis zu mehrere Baupläne (PDF) und Baustellenfotos (JPEG, PNG, WebP bis je `10 MB`) gleichzeitig in die Dropzone. Eine Fortschrittsanzeige prüft jede Datei einzeln; EXIF-/GPS-Kameradaten werden serverseitig entfernt.
3. **Verschieben & DSGVO-Schwärzung:** Aktive Dokumente lassen sich nachträglich in andere Ordner umhängen (`PATCH .../dokumente/{id}`); auf Fotos können Gesichter oder Kennzeichen geschwärzt werden (Original bleibt separat mit `raw_sha256` archiviert).

![Bauakte mit Gewerke-Ordnern, Zählern und Mehrfach-Upload-Fortschritt](images/10-admin-bauakte-multi-ordner.png)

4. **GoBD-Rechte & Storno-Transparenz:** Ein klarer Status-Hinweis zeigt stets die aktiven GoBD-Rechte (*Backoffice/Admin darf alle Dateien mit Pflichtbegründung stornieren; eigene Uploads durch Ersteller*). Ein physisches Löschen gibt es nicht — fehlerhafte Uploads werden mit Pflicht-Stornogrund markiert und über **„Stornierte anzeigen“** sowie den **Unveränderlichen GoBD-Audit- & Storno-Verlauf** jederzeit nachgewiesen.

![Bauakte nach GoBD-Storno mit Stornierte-Filter und unveränderlichem Audit-Verlauf](images/11-admin-bauakte-storno-audit.png)

---

## Schritt 8: Monatsabschluss, ArbZG-Compliance & DATEV-/GoBD-Exporte (`/monatsabschluss`)

Unter **Zeitkarten & Lohn → Monatsabschluss** (`/monatsabschluss`) durchläuft die Lohnabrechnung den 3-stufigen Abschluss:

1. **Stufe 1 (Mitarbeiter-Freigabe)** → **Stufe 2 (Vorgesetzten-Prüfung mit Blocker-Checkliste gegen offene Korrekturen, unpaarige Stempel oder unbestätigte ArbZG-Hinweise)** → **Stufe 3 (GoBD-Festschreibung `CLOSED_GOBD`)**.
2. Der **Festgehalt-Doppelzahlungsschutz** verhindert versehentliche Stundenlohn-Übergaben für Festgehalt-Empfänger.
3. Direkt aus der Periodenansicht starten Sie **DATEV LODAS / LuG**, **Lexware CSV** sowie das vollständige **GoBD Z1/Z2/Z3 Betriebsprüfungspaket (`.zip`)** inkl. `index.xml` und SHA-256-Prüfprotokoll.

![Monatsabschluss-Cockpit mit 3-Stufen-Status, Blocker-Prüfung und DATEV-/GoBD-Exporten](images/12-admin-compliance-arbzg.png)

---

## Schritt 9: Mandanten-Einstellungen, Design-Branding, GPS-Matrix & SMTP (`/einstellungen`)

Unter **Compliance & System → Mandant & Einstellungen** (`/einstellungen`) verwalten Administratoren alle mandantenweiten Vorgaben:

1. **Branchen-Presets & Module (`/einstellungen/branchen`):** Wählen Sie das passende Branchen-Preset und schalten Sie optionale Module (Schichtplan, Aufträge, Bauakte, Regieberichte) gezielt ein oder aus.
2. **Design & Kunden-Branding:** Testen Sie 5 kuratierte Farbschemata (`bau_orange`, `industrie_blau`, `buero_smaragd`, `obsidian_gold`, `alpin_graphit`), setzen Sie optional eine eigene Akzentfarbe (WCAG-AA-Kontrastprüfung `>= 4,5:1` live + serverseitig) sowie einen eigenen Firmennamen im Header und schalten Sie den mandantenweiten Standard zwischen **Hell (Tageslicht)** und **Dunkel (Nachtschicht)** um.
3. **GPS- & OSM-Add-on sowie 4-Rollen-Sichtbarkeitsmatrix:** Konfigurieren Sie Modus, Standard-Grün-/Gelb-Radien, `gps_max_accuracy_m`, Aufbewahrungsfrist und die Sichtbarkeit je Rollenklasse.
4. **SMTP & Mindestlohn:** Hinterlegen Sie Fernet-verschlüsselte SMTP-Zugangsdaten für Passwort-Resets und prüfen Sie den MiLoG-Mindestlohn-Schwellenwert.

![Mandanten-Einstellungen im hellen Tageslicht-Design mit Branchen-Modulen und Branding](images/13-admin-einstellungen-branding.png)

![Mandanten-Einstellungen im warmen Nachtschicht-Dunkelmodus](images/14-admin-einstellungen-dark.png)

---

## Schritt 10: Abgekoppelter Leitstands- & Werkstatt-Monitor (`/planer/monitor`)

Für Großbildschirme in der Werkstatt oder im Dispositions-Leitstand steht unter `/planer/monitor` der **DSGVO-Zweitmonitor** zur Verfügung:

- Zeigt ausschließlich freigegebene Einsatzdaten über ein separates, jederzeit widerrufbares **Monitor-Token** (`X-Monitor-Token`).
- Filtert strikt alle sensiblen Daten heraus: keine Krankheitsdiagnosen, keine Lohnsätze — Abwesenheiten erscheinen neutral.

![DSGVO-konformer Zweitmonitor-Einstieg im abgedunkelten Leitstands-Layout](images/21-admin-live-monitor.png)

---

## Schritt 11: Erweiterte Module (`v1.4.0`)

1. **Digitale Handwerker-Prüfprotokolle (`/auftraege` → Tab *Prüfprotokolle*):** Erstellen Sie normgerechte Checklisten für `TRBS 2121` (Gerüstbau-Freigabe & tägliche Sichtprüfung), Brandschutz/Heißarbeiten, `BGB/VOB`-Abnahme und `DGUV V3` inklusive automatischem Sperrvermerk bei sicherheitskritischen Mängeln und A4-PDF-Export (`/api/v1/pruefprotokolle/*`).
2. **Audit-Forensik & Wunschbericht-Builder (`/audit`, `/auswertung`):** Prüfen Sie unter `/audit` die zeitstempel-korrelierte Forensik-Zeitachse inkl. 8 deterministischer Anomalie-Marker und erstellen Sie unter `/auswertung` (Tabs *Feldzeit*, *Betriebsstatistik*, *DSGVO-Audit*, *Leistungsnachweis*, *Arbeitsnachweis* & *Wunschbericht*) whitelisted Auswertungen ohne Roh-SQL als CSV, XLSX oder PDF.
3. **BMF-Reisepauschalen & NTP-Zeitquelle (`/einstellungen`):** Bestätigen Sie in der Karte *BMF-Reisepauschalen* den gültigen Jahresstand (`POST /api/v1/vma/aktualitaet/bestaetigen`) und konfigurieren/testen Sie bei Bedarf den öffentlichen NTP-Zeitserver-Abgleich (`GET/PUT /api/v1/settings/zeitquelle`, `POST .../test` mit DNS-SSRF-Schutz).
4. **VR/AR-Schaltzentrale (`/cockpit/vr`) & Rechtskompass (`/rechtskompass`):** Nutzen Sie die 3D-/WebXR-Steuerzentrale für Live-KPIs und Schnellportale sowie den öffentlichen EU/DACH-Rechtskompass für transparente Nachweise (inkl. `GET /api/v1/audit/verfahrensdokumentation`).
