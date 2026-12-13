# TimeStamps — Benutzer-, Admin- & Technik-Wiki

**TimeStamps** ist eine selbstgehostete, mandantenfähige (Multi-Tenant) Software für Arbeitszeiterfassung, Auftrags- und Leistungsbuchung sowie Einsatz- und Schichtplanung mit GoBD-konformer Protokollierung (unveränderliche SHA-256-Audit-Hash-Chain und Storno-Prinzip), serverseitigem ArbZG-/JArbSchG-/MiLoG-Schutz, DATEV-/Betriebsprüfungs-Exporten, Urlaubs- und Bundesland-Feiertagsrechner, Kiosk-Terminal, Offline-PWA, **mandantenweitem Design- & Kunden-Branding** (5 Branchen-Presets + WCAG-AA-Akzentfarbe + Hell/Dunkel-Modus) sowie einem **modularen GPS- & OpenStreetMap-Add-on** (Geofencing, Auftrags-Pins, Routen-Auswertung).

Veröffentlicht unter der **Elastic License 2.0 (ELv2)**: kostenfrei für den internen Eigenbetrieb auf eigener Infrastruktur; ein Weiterverkauf als gehosteter SaaS-Dienst für Dritte bedarf einer gesonderten Lizenzvereinbarung.

---

## Ehrlicher Entwicklungs-, Test- & Reifegrad-Hinweis

> **Stand vor produktivem Einsatz:**
> TimeStamps wird seit **November 2025** aktiv entwickelt (erster Commit **17.11.2025**, **320 Entwicklungs-Commits** über 12 Monate bis zum Clean-Room-Export im Dezember 2026).
>
> Alle bisherigen Prüfungen erfolgten **ausschließlich codeseitig und automatisiert** in Entwicklungs- und isolierten Demo-Umgebungen (Unit-, Security- und Kompatibilitätstests, Router-/Service-/Repo-Vertragstests, Alembic-Migrationsproben, Zero-Leak-Scans sowie Headless-Playwright- und Demo-Smoke-Tests).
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

Im isolierten Demo-Betrieb stellt TimeStamps den vollständig fiktiven Mandanten **„Mustermann Bau GmbH“** (`slug: mustermann-bau`) mit **9 fiktiven Rollen-Konten**, **2 Kolonnen** (*Hochbau Team Nord*, *Tiefbau Team Süd*), **3 Bauaufträgen** (`AUF-2026-01` bis `AUF-2026-03`), 10-Tage- bzw. 1-Jahres-Zeitreihen, 4 Qualifikationen mit Vorjahres- und aktuellen Stundensätzen, Zeitmodellen, Bauakte inkl. geschwärztem Foto und Audit-Hash-Chain bereit.

- **Per-Session-Sandbox, Lade-Feedback & Vergleichs-Badge:** Ein erklärendes Banner-Badge unterscheidet transparent zwischen der öffentlichen **Geteilten Demo** (stündlicher Reset) und der isolierten **Eigenen 60-Min.-Sandbox**. Über `POST /api/v1/auth/demo-sandbox` erhält jeder Besucher in `< 300 ms` eine eigene Mandanten-Kopie (HMAC-signiertes `HttpOnly`-Cookie, 60 Min. Laufzeit, max. 50 parallele Sandboxes, abgesichert per PostgreSQL-RLS). Alle Sandbox-Start- und Reset-Schaltflächen zeigen beim Klick sofort einen animierten Lade-Spinner (`Loader2`, `aria-busy`) mit Statusmeldung.
- **Geführte Spotlight-Demo-Tour, Szenario-Tutorial (`DemoScenarioGuide`) & Wiki-Direktlink:** Beim ersten Besuch im Demo-Modus führt ein rollenbewusstes SVG-Spotlight-Overlay Schritt für Schritt durch Login-Rollen, 60-Min.-Sandbox, Stempeluhr, Aufträge, Planer und Admin-Cockpit — und lässt sich jederzeit über **„Demo-Tour“** erneut starten. Über **„Szenario-Tutorial“** im Banner öffnet sich der nicht-blockierende `DemoScenarioGuide` (*„Was willst du jetzt in der Demo testen?“*) mit 5 abhakbaren Praxis-Szenarien (Mitarbeiter-Tag inkl. `★`-Schnellwahl, Auftragsbezogen & 1-Klick-Umstempeln, Kolonne führen, Vergessenes Ausstempeln vom Vortag per 1-Klick-Simulation nachholen, Admin A–Z) samt direkten Ziel-Links. Daneben verlinkt **„Handbuch & Wiki“** auf diese Dokumentation.
- **Schnellwahl-Sternchen (`QuickStampDial`, `★`) für stempelnde Rollen:** Mitarbeitende und Kolonnenführer erreichen unten rechts (mobil im `390 px`-Viewport sauber im Viertelkreis-Bogen begrenzt) per Tipp auf das schwebende `★`-Symbol bis zu 6 frei belegbare Schnellaktionen (Kommen, Pause Start/Ende, Auftrag wählen/Umstempeln, Dienstgang, Fahrt/Außendienst, Feierabend, Vortag nachholen sowie für Kolonnenführer *Kolonne stempeln*).
- **1-Klick-Rollen-Login:** Im Quellcode sind keine Klartext-Passwörter hinterlegt; Tester melden sich im Demo-UI per 1-Klick-Rollen-Button an (`POST /api/v1/auth/demo-login`). Im Produktivbetrieb (`ENVIRONMENT=production` bzw. `DEMO_MODE=false`) liefern alle Demo-Endpunkte `404` und `seed_demo.py` bricht hart ab.

![Verwaltungs-Cockpit und Private-Sandbox-Banner im Demo-Modus](images/00-home-cockpit-demo.png)

![Interaktive Spotlight-Demo-Tour auf dem Anmeldebildschirm](images/22-login-spotlight-tour.png)

---

## Wiki-Navigation

### Video-Anleitungen auf `/hilfe` (4 eingebundene `.webm`-Walkthroughs)

Auf der eingebauten Hilfeseite `/hilfe` (*Video-Anleitungen (Schritt für Schritt)*, Dateien unter [`frontend/public/videos/`](https://github.com/Ralle1976/timestamps/tree/main/frontend/public/videos)) stehen vier kommentierte Bildschirmabläufe aus dem Live-Demo-System direkt im Browser bereit:

| Video-Datei (`frontend/public/videos/`) | Abgedeckte Teilmenüs & Abläufe | Was weiterhin nur in den schriftlichen Kapiteln steht |
|---|---|---|
| [`01-mitarbeiter-stempeln.webm`](https://github.com/Ralle1976/timestamps/blob/main/frontend/public/videos/01-mitarbeiter-stempeln.webm) | Smartphone & Desktop: Kommen, frei belegbarer Schnellwahl-Stern (`★` / `QuickStampDial`), Pause Start/Ende und Dienstgang | GPS-Consent-Dialog, Offline-PWA-Outbox, Passkeys/2FA & Kiosk-PIN |
| [`02-auftrag-und-vortag.webm`](https://github.com/Ralle1976/timestamps/blob/main/frontend/public/videos/02-auftrag-und-vortag.webm) | Auftragsbezogen buchen, 1-Klick-Umbuchen auf anderen Auftrag, automatisches Auftrags-Ende bei Feierabend sowie vergessenen Vortag nachholen | Bauakte, DSGVO-Foto-Schwärzung, VMA-Rechner, Regieberichte & Wochen-Stundenzettel |
| [`03-kolonne-team-stempeln.webm`](https://github.com/Ralle1976/timestamps/blob/main/frontend/public/videos/03-kolonne-team-stempeln.webm) | Kolonnenführer: Sammelstempeln (`KolonnenStempelPanel`), einzelnes/komplettes Abmelden, Multikolonne-Auftragsbuchung & Antragsprüfung | Multi-Kolonnen-Einsatzplanung (`/planer`), Gewerke-Ordnerübergabe & GoBD-Audit der Bauakte |
| [`04-admin-komplettablauf.webm`](https://github.com/Ralle1976/timestamps/blob/main/frontend/public/videos/04-admin-komplettablauf.webm) | Admin A–Z: Zeitmodell + Mitarbeiterzuweisung (`/zeitmodelle`), Schichtplan (`/schichtplan`), Mitarbeiter & Rollen (`/mitarbeiter`) und neue Kolonne (`/teams`) | Große GPS-Karte, GPS-Routen-Timeline, Monatsabschluss/DATEV/GoBD-Export, Mandanten-Branding & Live-Monitor |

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
