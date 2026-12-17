# TimeStamps — Benutzer-, Admin- & Technik-Wiki

**TimeStamps** ist eine selbstgehostete, mandantenfähige (Multi-Tenant) Software für Arbeitszeiterfassung, Auftrags- und Leistungsbuchung sowie Einsatz- und Schichtplanung mit GoBD-konformer Protokollierung (unveränderliche SHA-256-Audit-Hash-Chain und Storno-Prinzip), serverseitigem ArbZG-/JArbSchG-/MiLoG-Schutz, DATEV-/Betriebsprüfungs-Exporten, Urlaubs- und Bundesland-Feiertagsrechner, Kiosk-Terminal, Offline-PWA, **mandantenweitem Design- & Kunden-Branding** (5 Branchen-Presets + WCAG-AA-Akzentfarbe + Hell/Dunkel-Modus) sowie einem **modularen GPS- & OpenStreetMap-Add-on** (Geofencing, Auftrags-Pins, Routen-Auswertung).

Veröffentlicht unter der **Elastic License 2.0 (ELv2)**: kostenfrei für den internen Eigenbetrieb auf eigener Infrastruktur; ein Weiterverkauf als gehosteter SaaS-Dienst für Dritte bedarf einer gesonderten Lizenzvereinbarung.

---

## Ehrlicher Entwicklungs-, Test- & Reifegrad-Hinweis

> **Stand vor produktivem Einsatz:**
> TimeStamps wird seit **November 2025** aktiv entwickelt (erster Commit **17.11.2025**, **320 Entwicklungs-Commits** über 12 Monate bis zum Clean-Room-Export im Dezember 2026).
>
> Alle bisherigen Prüfungen erfolgten **automatisiert sowie visuell über Playwright-Screenshot-Audits** in Entwicklungs- und isolierten Demo-Umgebungen (Unit-, Security- und Kompatibilitätstests, Router-/Service-/Repo-Vertragstests, Leere-DB- und Rehearsal-Alembic-Proben, Zero-Leak-Scans sowie Headless-Playwright-Visual-Checks).
>
> Es hat **bisher kein Langzeit-Praxiseinsatz in einem realen Produktivbetrieb** mit laufenden monatlichen Lohn- und Stempelabrechnungen stattgefunden. Vor einem produktiven Rollout werden ein begleiteter Pilot- bzw. Parallelbetrieb sowie eine eigene rechtliche, datenschutzrechtliche und steuerliche (GoBD/ArbZG) Prüfung empfohlen.

---

## Systemarchitektur in zwei Säulen

| Säule | Schwerpunkt | Typische Module & Routen | Zielgruppe |
|---|---|---|---|
| **Säule A — Reine Zeiterfassung** | Arbeitszeit, Pausen, ArbZG-Konformität, Urlaub, Krankmeldung, Lohnabschluss | `/time-tracking`, `/dashboard`, `/stundenzettel`, `/kiosk`, `/antraege`, `/korrekturen`, `/monatsabschluss` | Beschäftigte, Lohnbuchhaltung, Betriebsprüfung |
| **Säule B — Aufträge & Ressourcenplanung** | Auftrags-/Leistungsbuchung, Bauakte, Regieberichte, Einsatztafel, Schichtzyklen, Nachkalkulation | `/auftraege`, `/auftraege/:orderId`, `/regieberichte`, `/planer`, `/schichtplan`, `/saetze` | Kolonnenführung, Disposition, Projektleitung, Controlling |

Über **Branchen-Presets** (`bau_handwerk`, `buero_agentur`, `einzelbetrieb`, `industrie_schicht`, `gastro_pflege`) passt ein Mandant die sichtbaren Module an seinen Betrieb an. Über den **Design- & Kundenbranding-Umschalter** (`/einstellungen`) lassen sich zudem 5 Farbschema-Vorlagen, eine optionale eigene Akzentfarbe (WCAG AA `>= 4,5:1`), der Markenname im Header sowie Hell-/Dunkel-Modus mandantenweit konfigurieren. Gesetzliche Pflichtregeln (ArbZG §§ 3, 4, 5, § 3b EStG, JArbSchG, MiLoG) bleiben in jedem Preset aktiv und sind nicht abschaltbar.

Ergänzend lässt sich das **modulare GPS- & OpenStreetMap-Add-on** pro Mandant aktivieren: Aufträge erhalten georeferenzierte OSM-Standort-Pins mit Grün-/Gelb-/Rot-Geofence-Radien, Stempelvorgänge nutzen ein freiwilliges DSGVO-Opt-in mit jederzeit möglichem Widerruf/Pausieren und die Auswertung (`/auswertung` → *GPS & Route*) visualisiert Wegpunkte mit Streuungsschutz unter strikter Rollen-Sichtbarkeits-Matrix.

---

## Technologie-Stack

| Schicht | Technologien |
|---|---|
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, Zustand, PWA (IndexedDB-Offline-Outbox) |
| **Backend** | FastAPI (Python 3.12), SQLAlchemy 2.0 async (`asyncpg`), Alembic, Pydantic |
| **Datenbank & Cache** | PostgreSQL 16 (Row-Level-Security für Demo-Sandboxes), Redis 7 (`slowapi` Rate-Limiting) |
| **Sicherheit & Auth** | Eigenes `/auth`-System (bcrypt, JWT HS256, Refresh-Token-Rotation mit `token_version`, WebAuthn Passkeys, TOTP-2FA, Fernet-Verschlüsselung für SMTP-/DATEV-Secrets) |
| **Deployment** | Docker Compose (`docker-compose.selfhost.yml`) hinter Nginx/Caddy mit HTTPS |

---

## Demo-Modus (`DEMO_MODE=true`)

Im isolierten Demo-Betrieb stellt TimeStamps den vollständig fiktiven Mandanten **„Mustermann Bau GmbH“** (`slug: mustermann-bau`) mit **9 fiktiven Rollen-Konten** (je Beschäftigtem genau **ein** exklusiver Erfassungsmodus: *Kommen/Gehen*, *Auftragsbezogen*, *Kolonne* oder *Multikolonne*), **2 Kolonnen** (*Hochbau Team Nord*, *Tiefbau Team Süd*), **6 Bauaufträgen** (`AUF-2026-00` bis `AUF-2026-05` inkl. Auslandsmontage Wien mit BMF-Pauschale), 10-Tage- bzw. 1-Jahres-Zeitreihen, 4 Qualifikationen mit Vorjahres- und aktuellen Stundensätzen, Zeitmodellen, Bauakte inkl. geschwärztem Foto und Audit-Hash-Chain bereit.

- **Per-Session-Sandbox, Lade-Feedback & Vergleichs-Badge:** Ein erklärendes Banner-Badge unterscheidet transparent zwischen der öffentlichen **Geteilten Demo** (stündlicher Reset) und der isolierten **Eigenen 60-Min.-Sandbox**. Über `POST /api/v1/auth/demo-sandbox` erhält jeder Besucher in `< 300 ms` eine eigene Mandanten-Kopie (HMAC-signiertes `HttpOnly`-Cookie, 60 Min. Laufzeit, max. 50 parallele Sandboxes, abgesichert per PostgreSQL-RLS). Alle Sandbox-Start- und Reset-Schaltflächen zeigen beim Klick sofort einen animierten Lade-Spinner (`Loader2`, `aria-busy`) mit Statusmeldung.
- **Geführte Spotlight-Demo-Tour, Erklärbär Demo-Start, Szenario-Tutorial & Video-Hilfe:**
  - **Erklärbär Demo-Start auf `/login`:** Zeigt neben den 1-Klick-Rollen den direkten Wegweiser für *Mitarbeiter*, *Kolonnenführer* und *Admin*, die einheitlich vertonten Video-Anleitungen (`01–19`, davon `01, 13, 16–19` frisch im Standard-Design *Modernes Glas-Studio + Büro-Smaragd* — alle `01–19` direkt im App-Player unter `/hilfe` und `/demo-videos` sowie im **[GitHub-Pages-Player](https://ralle1976.github.io/timestamps/)**) sowie die kompakte Übersicht zu Offline-FIFO-Sync, GoBD-/ArbZG-Schutz, Docker-Setup und Backup-Pflicht (ergänzt durch die 2-stufige Hilfe auf `/hilfe` — *Stufe 1: Grundlagen & Reihenfolge* vs. *Stufe 2: Detailwissen, Merkmale, Berechtigungen & REST-API* — sowie `/demo-videos` mit 13 interaktiven Hilfe-Wizards).
  - **Nicht-blockierende Spotlight-Tour & Szenario-Tutorial (`DemoScenarioGuide`):** Beim ersten Besuch im Demo-Modus hebt ein nicht-blockierendes SVG-Spotlight-Overlay (schließbar per Klick, `Esc` oder Tour-Wechsel; Ziel-Buttons bleiben direkt anklickbar) Rollen, 60-Min.-Sandbox, Stempeluhr, Aufträge, Planer und Admin-Cockpit hervor und lässt sich jederzeit über **„Demo-Tour“** neu starten. Über **„Szenario-Tutorial“** im Banner öffnet sich der nicht-blockierende `DemoScenarioGuide` (*„Was willst du jetzt in der Demo testen?“*) mit 5 abhakbaren Praxis-Szenarien (Mitarbeiter-Tag inkl. `★`-Schnellwahl, Auftragsbezogen & 1-Klick-Umstempeln, Kolonne führen, Vergessenes Ausstempeln vom Vortag per 1-Klick-Simulation nachholen, Admin A–Z) samt direkten Ziel-Links. Daneben verlinkt **„Handbuch & Wiki“** auf diese Dokumentation.
- **Schnellwahl-Sternchen (`QuickStampDial`, `★`) für stempelnde Rollen:** Mitarbeitende und Kolonnenführer erreichen unten rechts (mobil im `390 px`-Viewport sauber im Viertelkreis-Bogen begrenzt) per Tipp auf das schwebende `★`-Symbol bis zu 6 frei belegbare Schnellaktionen (Kommen, Pause Start/Ende, Auftrag wählen/Umstempeln, Dienstgang, Fahrt/Außendienst, Feierabend, Vortag nachholen sowie für Kolonnenführer *Kolonne stempeln*).
- **1-Klick-Rollen-Login:** Im Quellcode sind keine Klartext-Passwörter hinterlegt; Tester melden sich im Demo-UI per 1-Klick-Rollen-Button an (`POST /api/v1/auth/demo-login`). Im Produktivbetrieb (`ENVIRONMENT=production` bzw. `DEMO_MODE=false`) liefern alle Demo-Endpunkte `404` und `seed_demo.py` bricht hart ab.

![Verwaltungs-Cockpit und Private-Sandbox-Banner im Demo-Modus](images/00-home-cockpit-demo.png)

![Interaktive Spotlight-Demo-Tour auf dem Anmeldebildschirm](images/22-login-spotlight-tour.png)

---

## Wiki-Navigation

### [Video-Anleitungen (mit Ton)](https://ralle1976.github.io/timestamps/) — 19 Praxis-Szenarien (A–Z)

Alle **19 einheitlich mit Studio-Stimme vertonten Bildschirmabläufe** (48 kHz Opus / H.264 MP4, Chrome/Playwright Live-Aufnahmen — `01, 13, 16–19` bereits im aktuellen Design *Modernes Glas-Studio + Büro-Smaragd*, `02–12` & `14–15` zeigen die identischen Kernfunktionen noch in der vorherigen Optik bis zum finalen Feature-Freeze; alle `01–19` direkt in `/hilfe` & `/demo-videos` sowie im **[Video-Player auf GitHub Pages](https://ralle1976.github.io/timestamps/)**) decken das komplette System ab (Quelldateien unter [`frontend/public/videos/`](https://github.com/Ralle1976/timestamps/tree/main/frontend/public/videos)):

| Video-Anleitung (einheitliche Studio-Vertonung) | Kategorie & Rolle | Abgedeckte Teilmenüs & Abläufe | Was weiterhin schriftlich vertieft wird |
|---|---|---|---|
| [`01-mitarbeiter-stempeln.webm`](https://ralle1976.github.io/timestamps/#video-01) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/01-mitarbeiter-stempeln.mp4)) | 1. Ersteinweisung · Mitarbeiter (*Kommen/Gehen*) | Stempeluhr, frei belegbarer Schnellwahl-Stern (`★` / `QuickStampDial`), Pause Start/Ende und Dienstgang | GPS-Consent-Dialog, Offline-PWA-Outbox, Passkeys/2FA & Kiosk-PIN |
| [`02-auftrag-und-vortag.webm`](https://ralle1976.github.io/timestamps/#video-02) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/02-auftrag-und-vortag.mp4)) | 1. Ersteinweisung · Monteur (*Auftragsbezogen*) | Ausschließlich Auftrags- und Leistungsbuchung ohne Kommen/Gehen-Duplikat, produktive/unproduktive Zeiten & Vortag nachholen | Bauakte, DSGVO-Foto-Schwärzung, VMA-Rechner, Regieberichte & Stundenzettel |
| [`03-kolonne-team-stempeln.webm`](https://ralle1976.github.io/timestamps/#video-03) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/03-kolonne-team-stempeln.mp4)) | 1. Ersteinweisung · Kolonnenführer (*Kolonne*) | Zugewiesene Kolonnen-Mitglieder per Kontrollkästchen buchen/abmelden, Team-Übersicht & Anträge prüfen | Gewerke-Ordnerübergabe & GoBD-Audit der Bauakte |
| [`04-admin-komplettablauf.webm`](https://ralle1976.github.io/timestamps/#video-04) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/04-admin-komplettablauf.mp4)) | 1. Ersteinweisung · Admin Gesamtüberblick | Verwaltungs-Cockpit, korrekte Einrichtungs-Reihenfolge (*Zeitmodelle → Mitarbeiter → Aufträge*) & Monatsüberblick | Große GPS-Karte, Routen-Timeline & Mandanten-Branding |
| [`05-multikolonne-auswertung.webm`](https://ralle1976.github.io/timestamps/#video-05) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/05-multikolonne-auswertung.mp4)) | 1. Ersteinweisung · Bauleiter (*Multikolonne*) | Komplette Kolonnen parallel buchen, Bauakte & Auftrags-Leistungsnachweis inkl. BMF-Auslands-VMA & Hotel | GAEB-Leistungsverzeichnis-Import & historische Tarif-Slices |
| [`06-mitarbeiter-merkmale-historie.webm`](https://ralle1976.github.io/timestamps/#video-06) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/06-mitarbeiter-merkmale-historie.mp4)) | 2. Stammdaten · Admin / Personal | Voraussetzungs-Prüfung, PNr./Kürzel/Qualifikation, flexible Merkmale (`/merkmale`, Spalten & Filter) & Lebenszyklus-Historie | Massenimport & DSGVO-Löschung nach Aufbewahrungsfrist |
| [`07-berechtigungen-und-konten.webm`](https://ralle1976.github.io/timestamps/#video-07) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/07-berechtigungen-und-konten.mp4)) | 2. Stammdaten · Admin / Lohnbüro | Abteilungs-Abschottung (Datenschutz Pro/Contra), 12 Einzelrechte & Soll-/Haben-Kontenbewegung (`+/-` inkl. Korrekturspalte & GoBD-Storno) | Vier-Augen-Freigabe bei rückwirkenden Satzänderungen |
| [`08-zeitmodelle-und-simulator.webm`](https://ralle1976.github.io/timestamps/#video-08) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/08-zeitmodelle-und-simulator.mp4)) | 2. Stammdaten · Admin / Arbeitszeitrecht | Alle 5 Zeitmodell-Typen (Woche/Monat/Jahr/Saison/Gleitzeit) inkl. Arbeitstagen, Befristung & 10-Phasen-Rechensimulator | JArbSchG- & Mutterschutz-Prüfmatrix im Detail |
| [`09-planer-schichtplan-regiebericht.webm`](https://ralle1976.github.io/timestamps/#video-09) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/09-planer-schichtplan-regiebericht.mp4)) | 3. Planung & Lohn · Disponent / Bauleitung | SOLL-Ressourcenplaner, Live-DSGVO-Zweitmonitor (`/planer/monitor`), 4-Gruppen-Schichtplan & digital signierter Regiebericht | Druck-/PDF-Export & benutzerdefinierte Kalenderansichten |
| [`10-auswertung-monatsabschluss-datev.webm`](https://ralle1976.github.io/timestamps/#video-10) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/10-auswertung-monatsabschluss-datev.mp4)) | 3. Planung & Lohn · Lohnbüro / Admin | 4-Quadranten-Leistungen (`produktiv/unproduktiv × bezahlt/unbezahlt`), Zeitkarten-Diagramme, Monatsabschluss & DATEV LODAS / LuG | Retro-Deltas & Festgehalt-Doppelzahlungsschutz |
| [`11-kiosk-und-gobd-audit.webm`](https://ralle1976.github.io/timestamps/#video-11) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/11-kiosk-und-gobd-audit.mp4)) | 4. Audit, Kiosk & API · Admin / Prüfer | Stationäres Kiosk-Wandterminal (PIN/Badge), SGB-VII-Unfallmeldung & kryptographische SHA-256 GoBD-Auditkette | GoBD-Z1/Z2/Z3-ZIP-Struktur & GDPdU-Prüftabellen |
| [`12-rest-api-und-erp-schnittstelle.webm`](https://ralle1976.github.io/timestamps/#video-12) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/12-rest-api-und-erp-schnittstelle.mp4)) | 4. Audit, Kiosk & API · Admin / IT | Langlebige `X-API-Key`-Schlüssel (`read`, `read_write`, `admin`), Einmal-Anzeige, Einweg-Abruf & bidirektionaler ERP-Sync | Detaillierte Header-, Fehlercode- & Curl-Referenz in [`API-Referenz`](API-Referenz) |

| [`13-design-varianten-mitarbeiterfoto-rechtssicherheit.mp4`](https://ralle1976.github.io/timestamps/#video-13) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/13-design-varianten-mitarbeiterfoto-rechtssicherheit.mp4)) | 2. Stammdaten & Branding · Admin / DSGVO | 4 Optische Stil-Varianten × 5 Farbwelten, optionales Mitarbeiterfoto (DSGVO Art. 6, EXIF-Strip) & EuGH/BAG/MiLoG/GoBD-Übersicht | Benchmark & Mobile-Architektur in [`docs/`](https://github.com/Ralle1976/timestamps/tree/main/docs) |
| [`14-ressourcenplaner-auslastung-vr-cockpit.webm`](https://ralle1976.github.io/timestamps/#video-14) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/14-ressourcenplaner-auslastung-vr-cockpit.mp4)) | 3. Planung & VR · Disponent / Admin | Ressourcenplaner-Auslastung, 3D-Icons, Zweitmonitor & WebXR VR/AR Admin-Schaltzentrale (`/cockpit/vr`) | Planer-2.0-Spec & Sculta-Assets in [`docs/features/planer-2-arbeitsplatz-spec.md`](https://github.com/Ralle1976/timestamps/blob/main/docs/features/planer-2-arbeitsplatz-spec.md) |
| [`15-api-sandbox-rechtskompass-gobd.webm`](https://ralle1976.github.io/timestamps/#video-15) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/15-api-sandbox-rechtskompass-gobd.mp4)) | 4. Audit & API · Prüfer / Entwickler | Öffentlicher EU/DACH-Rechtskompass (`/rechtskompass`), GoBD-Verfahrensdoku & isolierte REST-API-Sandbox (`api-showcase/`) | Rechtliche Abgrenzungen in [`docs/compliance/LEGAL_BASIS_AND_LIMITATIONS.md`](https://github.com/Ralle1976/timestamps/blob/main/docs/compliance/LEGAL_BASIS_AND_LIMITATIONS.md) |
| [`planer-wochenplan.webm`](https://ralle1976.github.io/timestamps/#video-16) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/planer-wochenplan.mp4)) *(Fokus-Zoom 16, Glas-Studio)* | 3. Planung · Disponent (Planer 2.0) | Wochen-/2-Wochen-Ansicht, einklappbares Auftrags-Dock, Drag-&-Drop-Zuweisung mit Bestätigen-vor-Speichern & Ruhezeit-Prüfung | [Ressourcenplaner, Kolonnen & Sätze](Ressourcenplaner-und-Kolonnen) |
| [`planer-serien-phasen.webm`](https://ralle1976.github.io/timestamps/#video-17) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/planer-serien-phasen.mp4)) *(Fokus-Zoom 17, Glas-Studio)* | 3. Planung · Disponent (Planer 2.0) | Serientermine, Projektphasen, Woche-kopieren-Vorschau, 1-Klick-Ersatz-Assistent & Fahrzeug-/Maschinenspuren | [Ressourcenplaner, Kolonnen & Sätze](Ressourcenplaner-und-Kolonnen) |
| [`ersatz-assistent.webm`](https://ralle1976.github.io/timestamps/#video-18) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/ersatz-assistent.mp4)) *(Fokus-Zoom 18, Glas-Studio)* | 3. Planung · Disponent (Planer 2.0) | Erkannten Abwesenheits-/Kolonnen-Konflikt per Ersatz-Assistent öffnen, geeigneten Ersatz wählen & Einsatz direkt umbuchen | [Ressourcenplaner, Kolonnen & Sätze](Ressourcenplaner-und-Kolonnen) |
| [`schichten-auswertung.webm`](https://ralle1976.github.io/timestamps/#video-19) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/schichten-auswertung.mp4)) *(Fokus-Zoom 19, Glas-Studio)* | 3. Planung & Lohn · Admin / Lohnbuchhaltung | Schichtraster mit ArbZG-Prüfung, Zeitkarte, Auftrags-Leistungsnachweis & 3-Stufen-Monatsabschluss inkl. GoBD-Zip | [Ressourcenplaner, Kolonnen & Sätze](Ressourcenplaner-und-Kolonnen) |

### Geführte Schritt-für-Schritt-Durchläufe (mit Screenshots)
- [Admin-Komplett-Durchlauf](Admin-Komplett-Durchlauf) — Einrichtung, Mitarbeiter & Rollen (`/mitarbeiter`), Kolonnen, große GPS-Karte, GPS-Statuswerte, Bauakte (Multi-Upload/Ordner/GoBD-Storno), ArbZG-Compliance, Design-Branding & Live-Monitor
- [Mitarbeiter-Komplett-Durchlauf](Mitarbeiter-Komplett-Durchlauf) — Stempeln, `★`-Schnellwahlbogen (`QuickStampDial`), Pause, Vortag nachholen, GPS-Einwilligung, Auftragsbuchung, Bauakte/Foto & Anträge
- [Kolonne & Multi-Kolonne Durchlauf](Kolonne-und-MultiKolonne-Durchlauf) — Kolonnen-Sammelstempeln (`KolonnenStempelPanel`), Kolonnenführer-Alltag, Multi-Kolonnen-Planer, Ordner-Übergabe & Regieberichte

### Modul- & Technik-Handbuch
- [Mitarbeiter, Stempeln & Aufträge](Mitarbeiter-Stempeln-und-Auftraege)
- [Ressourcenplaner, Kolonnen & Sätze](Ressourcenplaner-und-Kolonnen)
- [Administration, Rechte & Mandanten](Administration-Rechte-und-Mandanten)
- [API-Referenz](API-Referenz)
- [Self-Hosting & Installation](Self-Hosting-und-Installation)
- [Test- & Qualitätsstand](Test-und-Qualitaetsstand)

---

## Erweiterungen aus Wave 9, Wave 10B, Wave 11 & Planer 2.0

Ergänzend zum obigen Kernstand bildet dieses Repository folgende Ausbaustufen ab (Details im Repo unter `DESIGN.md`, `docs/SYSTEM_CHECKLIST_UND_ABDECKUNG.md` und `docs/features/planer-2-arbeitsplatz-spec.md`):

- **Wave 9 — Opt-in Oberflächen-Variante `brushed_graphite` (Prototyp):** Schaltbare 5. UI-Variante unter *Einstellungen → Design & Kunden-Branding* (`theme/brushedGraphite.ts` + `.css`, Migration `c8d9e0f1a2b3` für den `ui_variant`-CHECK-Constraint). Rendert stets auf Dunkelbasis mit umschaltbarer Tiefe (*Satin* vs. *Graphit*), feiner Canvas-Bürstung, Chrom-Lichtkante und kontrastgeprüften (`>= 4,5:1`) Status-Tokens — die 4 Standardvarianten bleiben unverändert.
- **Wave 10B — BMF-Reisepauschalen-Registry & Export-Prüfung:** Stichtagsversionierte Registry der Verpflegungs- und Übernachtungspauschalen (`GET /api/v1/vma/aktualitaet`, `GET /api/v1/aussendienst/vma-pauschalen`, `POST /api/v1/vma/sync`, `POST /api/v1/vma/aktualitaet/bestaetigen`, Migration `d9e0f1a2b3c4`), Admin-Jahresbestätigung (`BmfPauschalenCard`) und automatische Hinweisprüfung im Leistungsnachweis sowie vor Exporten (*„Aktualität der BMF-Auslandspauschalen prüfen — Standard ohne Gewähr“*).
- **Wave 11 — Audit-Forensik & Wunschbericht-Builder:**
  - **Audit-Forensik (`/audit`, `GET /api/v1/audit/forensik`):** Zeitstempel-korrelierte Zeitachse über Stempel, Stornos, Korrekturen, 4-Augen-Freigaben, Sätze, Zeitmodelle, Stammdaten, Konten und Abschlüsse inklusive 8 deterministischer Anomalie-Marker (Icon + Form + Text, u. a. `NACH_FESTSCHREIBUNG`, `RUECKWIRKEND`, `SPAET_ERFASST`, `DRIFT_SPITZE`, `NACHTSTEMPEL`, `EIGENENTSCHEID`, `HAEUFUNG_STORNO`, `HAEUFUNG_KORREKTUREN`), lesbar für `admin` und `pruefer_readonly`.
  - **Wunschbericht-Builder (`/auswertung`, `/api/v1/analytics/wunschbericht/*`):** Vollständig typisierter Berichts-Builder mit whitelisted Spalten, Filtern und Gruppierungen (max. 366 Tage, null Roh-SQL, strikte `tenant_id`-Isolation) sowie CSV-/XLSX-/PDF-Export mit GoBD-Hinweiskopf.
- **Planer 2.0 (Dispositions-Arbeitsplatz `/planer`):** Überarbeitete Plantafel mit Horizont-Umschalter (*Woche / 2 Wochen / Monat*), Auftrags-Dock, Ressourcen-Spuren (Mitarbeiter, Kolonne als Aggregat, Fahrzeug, Maschine), Bestätigen-vor-Speichern-Aktionsleiste, Atomar-Batch (`POST /api/v1/planungstafel/zuweisung`), 11h-Ruhezeitprüfung inklusive Vortag und weicher Wegezeit-Warnung (`< 30 min`). Siehe [Ressourcenplaner, Kolonnen & Sätze](Ressourcenplaner-und-Kolonnen).
- **Wave 10A — Einheitlicher Hell/Dunkel-Modus:** Durchgängige Rangfolge (`timestamps_color_mode` → OS `prefers-color-scheme` → `light`), Pre-Paint-`theme-color`, einheitlicher Schalter in allen App-Headern und in der API-Sandbox (`api-showcase/`) sowie identisches Token-Verhalten auf öffentlichen und geschützten Routen.
- **Wave 2/3 (`v1.4.0`) — Enterprise Analytics, Digitale Prüfprotokolle, SüdWerk-2Y-Demo & Mobile-Wrapper:**
  - **Enterprise Analytics (`/auswertung`):** Neue Auswertungs-Tabs für *Feldzeit* (`/api/v1/analytics/feldzeit`), *Betriebsstatistik* (`/api/v1/analytics/betriebsstatistik`), *DSGVO-Konformität* (`/api/v1/analytics/dsgvo-konformitaet`), *Leistungsnachweis* (inkl. BMF-Pauschalen) und *Arbeitsnachweis* (`EFZG > 42 Tage`-Hinweis).
  - **Digitale Handwerker-Prüfprotokolle (`/auftraege`, `/api/v1/pruefprotokolle/*`):** Vorlagen für `TRBS 2121` (Gerüstbau), Baustellen-Brandschutz/Heißarbeiten, `BGB/VOB`-Abnahmeprotokoll und `DGUV V3` mit Pflichtfeld-Validierung, automatischem Sperrvermerk und PDF-Export.
  - **SüdWerk-2Y-Simulation & 13 Hilfe-Wizards (`help_scenarios`):** 2-Jahres-Demo-Seed (105 Mitarbeitende) und datenbankgestützte interaktive Wizards (`Migration d1e2f3a4b5c6`, 55 Migrationen).
  - **Capacitor Mobile-Wrapper (`mobile-wrapper/`):** Optionale iOS-/Android-Shell mit Biometrie-Sperre, Hardware-Keychain/Keystore, Foreground-Only-GPS und doppelt redigiertem Crash-Reporting (`POST /api/v1/client-errors`).
- **Sicherheitshärtung (`v1.4.0`):** Migration auf `PyJWT[crypto] >= 2.15.1` (`0` bekannte npm-/Dependabot-Schwachstellen), NTP-DNS-SSRF-/DNS-Rebinding-Schutz & strenge SNTP-Validierung (`zeitserver_service.py`), lückenlose ArbZG-§5-Ruhezeitprüfung bei `pause_ende` sowie striktes Stempeluhr-Modul-Flag-Gate (`403 MODUL_STEMPELUHR_AUS`).
