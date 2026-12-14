# Mitarbeiter, Stempeln & Aufträge

Dieses Kapitel deckt die täglichen Abläufe für Beschäftigte im Feld und im Büro sowie für die Kolonnenführung ab.

---

## 1. Anmeldung, Profil & Passkeys (`/login`, `/passwort`)

- **Regulärer Login & Multi-Geräte-Passkeys:** Anmeldung per E-Mail-Adresse und Passwort oder registriertem **WebAuthn-Passkey** (Face ID / Fingerabdruck / Hardware-Token). Pro Mitarbeiter lassen sich unter `/passwort` **mehrere Geräte parallel** hinterlegen, nutzen und einzeln verwalten (z. B. Firmenhandy, privates Smartphone, Tablet, Laptop oder **Windows Hello**); auf dem Server liegt nur der öffentliche kryptografische Schlüssel.
- **Live-Demo-Sandbox-Banner, Demo-Tour, Szenario-Tutorial & Wiki-Direktlink (`DEMO_MODE=true`):** Im Demo-Betrieb zeigt das obere Hinweis-Banner per Vergleichs-Badge transparent den Unterschied zwischen der öffentlichen **Geteilten Demo** (*Mustermann Bau GmbH*, stündlicher Reset) und der per 1-Klick startbaren **Eigenen 60-Min.-Sandbox** (mit sofortigem Lade-Spinner beim Starten/Zurücksetzen). Über **„Demo-Tour“** lässt sich die interaktive SVG-Spotlight-Tour jederzeit wiederholen; **„Szenario-Tutorial“** öffnet den nicht-blockierenden **`DemoScenarioGuide`** mit 5 interaktiven Praxis-Szenarien (inkl. 1-Klick-Simulation *„Vortag simulieren“* für vergessenes Ausstempeln). **„Handbuch & Wiki“** öffnet direkt die illustrierte Dokumentation.
- **Pflicht-2FA (TOTP):** Ist mandantenweit eine rollenbasierte 2FA-Pflicht aktiv, liefert `/api/v1/auth/login` eine 5-Minuten-Challenge (`totp`, `passkey` oder `setup_required`) inklusive Einmal-Recovery-Codes.
- **Profil & Sprache:** Unter `/passwort` verwalten Mitarbeitende ihr Passwort, Passkeys, Web-Push-Benachrichtigungen sowie die Sprache der Oberfläche (6 Sprachen inkl. RTL-Unterstützung).
- **Getrenntes Admin-Portal:** Konten der Rolle `admin` melden sich bei aktivem `ADMIN_LOGIN_SEPARATE=true` ausschließlich über `/admin/login` an (`/auth/login` verweist Admins mit `403 admin_portal_required`).

---

## 2. Stempeln: Kommen, Pause, Gehen & Kiosk

### 2.1 Live-Stempeluhr, exklusiver Erfassungsmodus, `★`-Schnellwahlbogen & Vortags-Check (`/time-tracking`, `/dashboard`, mobil `/m/stempeln`)
1. **Strikt exklusiver Erfassungsmodus je Person:** Jeder Beschäftigte erhält über `/mitarbeiter` genau **einen** Modus (`kommen_gehen`, `auftragsbezogen`, `kolonne` oder `multikolonne`). Ein Konto sieht niemals gleichzeitig *Kommen/Gehen* und *Auftragsbezogen* — Kopfleiste (`HeaderStampBar`), Dashboard, `/time-tracking` und der Schnellwahl-Stern passen sich exakt diesem Modus an.
2. **Kommen / Pause / Gehen (`kommen_gehen`) vs. Auftragsbuchung (`auftragsbezogen`):** Im Modus `kommen_gehen` werden Tagesschichten und Pausen gestempelt; im Modus `auftragsbezogen` wird direkt auf aktive Projekte und Positionen (inkl. produktiver vs. unproduktiver Rüstzeit) gebucht. Bei **Feierabend (`gehen`)** beendet das Backend eine noch laufende Auftrags-`Zeitbuchung` automatisch mit demselben Zeitstempel.
3. **`QuickStampDial` (`★`-Schnellwahlbogen unten rechts):** Für alle stempelnden Rollen (ausgeblendet für reine Verwaltungs-/Admin-Konten) schwebt unten rechts in Daumen-Reichweite der Stern-Button (`★`). Ein Tipp spannt die ausgewählten Aktionen in einem radialen Viertelkreis-Bogen (`-178°` bis `-96°`) auf, der auch auf schmalen `390 px`-Smartphones sauber im Sichtfeld bleibt ohne rechts abzuschneiden. Über das Zahnrad-Symbol im Innenbogen belegen Mitarbeitende bis zu **6 Aktionen** frei (im Browser gespeichert):
   - **Kommen** (`Arbeit starten`), **Pause** (`Pause starten` bzw. dynamisch `Pause Ende`), **Auftrag** (`Auftrag wählen / Umstempeln` → `/dashboard?modus=auftrag`), **Dienstgang**, **Fahrt / Außendienst**, **Feierabend (Gehen)**, **Vortag nachholen** (→ `/antraege?tab=zeit`) sowie für Kolonnenführer **Kolonne stempeln** (→ `/teams`). Direkte Stempel lösen bei aktiviertem GPS-Add-on ebenfalls den `GpsConsentModal`-Dialog aus.
4. **Offener Vortag (vergessenes Ausstempeln):** `GET /api/v1/zeiterfassung/meine/status` erkennt ein offenes `kommen` vom Vortag ohne passendes `gehen` und blendet in der Stempeluhr ein klares Warnbanner mit Direktsprung zu `/antraege?tab=zeit` ein (im Demo-Modus auch per 1-Klick über *„Vortag simulieren“* im `DemoScenarioGuide` testbar).
5. **Server-Zeitstempel & geschützter Geräte-Zeitzonen-Guard:** Die gültige Buchungszeit vergibt der Server. Standardmäßig zeigt die Stempeluhr nur einen kompakten, schreibgeschützten Chip (*„Erkannte Geräte-Zeitzone: Europe/Berlin“*), damit im Inland niemand versehentlich ein fremdes Land wählt. Erst nach Klick auf **„Auslands-Einsatz ändern“** öffnet sich die IANA-Auswahl (inkl. Warnhinweis, Ortszeit-/Berlin-Vergleich und **„Auf Geräte-Zeitzone zurücksetzen“**). Alle Stempelzeilen, Korrekturen und Zeitkarten markieren Auslandsbuchungen sichtbar mit einem **Zeitzonen-Badge** (*Ortszeit HH:MM · Berlin HH:MM*).
6. **GPS-Einwilligung (DSGVO Opt-in & Widerruf):** Bei aktiviertem GPS-Add-on fragt beim Stempeln ein nicht-blockierender Einwilligungs-Dialog (`GpsConsentModal`) mit Plattform-Hilfe (iOS Safari, Android Chrome, Desktop) nach der Standortfreigabe (*„Standort teilen & stempeln“* vs. *„Ohne Standort stempeln“*). Koordinaten werden ausschließlich im Stempelmoment erfasst (kein Hintergrund-Tracking) und zusammen mit `gps_consent` und `gps_zweck` transaktional protokolliert; ohne ausdrückliche Einwilligung liefert der Endpunkt bei übermittelten Koordinaten `422`. Mitarbeitende können ihre Einwilligung jederzeit direkt an der Stempeluhr über **„Pausieren“ / „Aktivieren“** widerrufen bzw. wieder erteilen und ihre Consent-Historie über die DSGVO-Selbstauskunft (`gps_consent`) einsehen.

> **Walkthrough-Videos (mit Ton) auf `/hilfe` & im Browser:** [`01-mitarbeiter-stempeln.webm`](https://ralle1976.github.io/timestamps/#video-01) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/01-mitarbeiter-stempeln.webm), *Kommen, Pause, Schnellwahl-Stern ★ & Dienstgang*) und [`02-auftrag-und-vortag.webm`](https://ralle1976.github.io/timestamps/#video-02) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/02-auftrag-und-vortag.webm), *Auftrag buchen/umbuchen & vergessenen Vortag nachholen*) zeigen diese Abläufe direkt im Live-System; Kiosk (`11`), 4-Quadranten-Leistungen (`10`), Regieberichte (`09`), Offline-PWA, Bauakte und Anträge sind ergänzend im Video-Hub (`01–12`) sowie schriftlich erläutert.

![Mobile Live-Stempeluhr mit Einsatz-Zeitzone und Auftragsbuchung](images/01-mitarbeiter-smartphone-stempeln.png)

![DSGVO-GPS-Einwilligungsdialog beim mobilen Stempeln](images/02-dsgvo-gps-einwilligung.png)

### 2.2 Stationäres Kiosk-Terminal (`/kiosk`)
- Gedacht für gemeinsame Werkstatt- oder Baustellen-Tablets ohne persönliches Passwort-Login.
- Authentifizierung per **4-stelliger PIN** oder **QR-/Badge-Code** (`POST /api/v1/kiosk/session`), die eine auf 5 Minuten begrenzte Terminal-Sitzung zum Stempeln von Kommen/Pause/Gehen und zur Auftragsauswahl öffnet.

### 2.3 Offline-PWA (`timestamps-offline`)
- Bei fehlender Netzverbindung landen Stempelungen, Notiz-Updates, Stornos und Auftragsbuchungen in einer lokalen **IndexedDB-Warteschlange (*Outbox*)**.
- Sobald Netz anliegt, überträgt die Sync-Engine alle Buchungen streng chronologisch (**FIFO**) samt lokalem Ereigniszeitstempel (`occurred_at_utc`) und `event_timezone`. Der Server protokolliert zusätzlich `server_received_at_utc` für die GoBD-Nachvollziehbarkeit.
- Lehnt der Server eine nachgereichte Buchung fachlich ab (`409` festgeschriebener Monat, `422` Regelverstoß), bleibt sie als sichtbarer **Konflikt** erhalten und geht nie stillschweigend verloren.

---

## 3. Auftragsbezogene Buchung, Bauakte & Außendienst

### 3.1 Umstempeln auf Aufträge & Leistungen (`/auftraege`, `/api/v1/zeitbuchungen`)
- Mitarbeitende und Kolonnenführer buchen Arbeitszeit direkt auf bestehende aktive Aufträge und deren Leistungsverzeichnis-Positionen (inkl. GAEB-Kennzeichnung bei aktivem `gaeb`-Flag). Das Anlegen und Bearbeiten von Aufträgen selbst bleibt der Verwaltung (`admin`) vorbehalten.
- **Zwei-Ebenen-Notizen:**
  - `intern_notiz`: ausschließlich betriebsintern sichtbar (z. B. Kran-Standzeit, Materialengpass).
  - `kunden_leistungsbeschreibung`: für Kundennachweise und digitale Regieberichte bestimmt.

![Smartphone-Ansicht der 1-Klick-Auftragsbuchung für Einzel-, Kolonnen- und Multikolonnen-Aufträge](images/01b-mitarbeiter-smartphone-auftraege.png)

### 3.2 Auftrags-Bauakte & DSGVO-Foto-Schwärzung (`/auftraege/:orderId`)
- Bündelt chronologische Baustellen-Nachrichten (`intern` / `kundenrelevant`), Fotos und Dokumente (JPEG, PNG, WebP, PDF) mit Magic-Byte-Prüfung und automatischem **EXIF-Metadaten-Stripping**.
- **Zugriffsisolation:** Feldrollen sehen ausschließlich Bauakten der Aufträge, denen ihre Kolonne zugewiesen ist oder auf die sie gebucht haben (`pruefer_readonly` und reine Lohnrollen erhalten `403`).
- **Foto-Schwärzung:** Markierungen und schwarze DSGVO-Balken (Gesichter, Kennzeichen) werden in eine bearbeitete PNG-Vorschau gebrannt; das unveränderte Original bleibt revisionssicher mit `raw_sha256`-Prüfsumme getrennt unter `.../raw` abrufbar.

### 3.3 Außendienst Pro & Digitaler Regiebericht (`/regieberichte`)
- **Verpflegungsmehraufwand (VMA):** Serverseitige Berechnung nach R 9.11 LStR (8h-/24h-Pauschale) sowie Fahrtzeit und Kilometer über `/api/v1/aussendienst/buchungen/{zeitbuchung_id}/vorschlag` — Eurobeträge können vom Client nicht manipuliert werden.
- **Digitaler Regiebericht:** Anlegen (`offen`) → Positionen pflegen → Vor-Ort-Touch-/Maus-Signatur des Kunden (`POST .../signatur` mit PNG, Unterzeichner, Zeitstempel und SHA-256-Nachweis → Status `signiert`) → gebrandetes Kunden-PDF (`GET .../pdf`). Stornierung erfolgt GoBD-konform mit Pflichtgrund (`DELETE`).

---

## 4. Storno, Korrektur-Gegenvorschläge, Urlaub & Stundenzettel

### 4.1 GoBD-Storno & Korrektur-Workflow (`/korrekturen`)
- **Kein physisches Löschen:** Stornierte Stempelungen werden mit `is_storniert = true` und zwingendem **Stornogrund** markiert.
- **Korrekturen & Gegenvorschläge:** Vergessene oder fehlerhafte Stempelungen werden als Korrekturantrag eingereicht. Vorgesetzte können in `/korrekturen/inbox` genehmigen, ablehnen oder einen geänderten **Gegenvorschlag** senden, den der Mitarbeiter annehmen oder ablehnen kann.

### 4.2 Urlaub, Gegenvorschläge, Krankmeldung & Stundenzettel
- **Abwesenheitsanträge (`/antraege`):** Urlaub (`urlaub`), Überstundenabbau (`fza`), Sonderurlaub (`sonderurlaub`) und unbezahlte Freistellung (`unbezahlt`) starten als `offen`. Admins können bei Überschneidungen einen **Antrags-Gegenvorschlag** (`POST /api/v1/antraege/{id}/gegenvorschlag`) mit alternativen Daten/Gründen unterbreiten; das Original bleibt bis zur Entscheidung unverändert.
- **Krankmeldung (`krank`, `krank_ohne_lfz`):** Keine Genehmigungssache — wird mit Status **`angezeigt`** erfasst (§ 5 EFZG bzw. Langzeit-AU > 6 Wochen nach § 44 SGB V) und erlaubt ausdrücklich keinen Gegenvorschlag (`409`).
- **Urlaubskonto (`/urlaubskonto`):** Zeigt Jahresanspruch, Resturlaub, Übertrag und Verfall; das Backoffice sieht Team-Kollisionen (`GET /api/v1/urlaubskonten/kollisionen`).
- **Wochen-Stundenzettel (`/stundenzettel`):** Matrix **Auftrag × Montag–Sonntag** für Büro-/Projektarbeit (Anlegen → Positionen → Einreichen → Backoffice-Prüfung → Kundennachweis-PDF).
