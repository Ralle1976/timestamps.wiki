# Mitarbeiter-Komplett-Durchlauf (Tagesablauf im Feld & Büro)

Diese Schritt-für-Schritt-Anleitung begleitet Mitarbeitende von der Anmeldung über das tägliche Kommen/Gehen mit `★`-Schnellwahlbogen und optionaler GPS-Einwilligung, Auftragswechsel und Bauakten-Dokumentation bis hin zu eigenen Zeitkorrekturen und Urlaubs-/Abwesenheitsanträgen.

> **Walkthrough-Videos (mit Ton) vs. schriftliche Kapitel:** Im Browser-Player sowie auf `/hilfe` und `/demo-videos` stehen die vertonten Live-Videos [`01-mitarbeiter-stempeln.webm`](https://ralle1976.github.io/timestamps/#video-01) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/01-mitarbeiter-stempeln.webm), *Kommen, Pause, Schnellwahl-Stern ★ & Dienstgang*) und [`02-auftrag-und-vortag.webm`](https://ralle1976.github.io/timestamps/#video-02) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/02-auftrag-und-vortag.webm), *Auftragsbezogen buchen, umbuchen & vergessenen Vortag nachholen*) bereit. Die weiteren Themen dieses Durchlaufs (GPS-Einwilligung im Detail in Schritt 3, Auftrags-Bauakte/Foto-Upload in Schritt 5 sowie Anträge, Korrekturen & Termine in Schritt 6) sind bewusst in den nachfolgenden schriftlichen Abschnitten mit Screenshots beschrieben und haben keine eigenen Einzelvideos.

---

## Schritt 1: Anmeldung & 1-Klick Demo-Rolle (`/login`)

1. Öffnen Sie `/login` und melden Sie sich mit Ihrer persönlichen E-Mail-Adresse und Passwort — oder einem unter **Konto, Sprache & Push** registrierten **WebAuthn-Passkey** (Face ID / Fingerabdruck / Windows Hello) — an.
2. In der Demo-Umgebung genügt auf `/login` ein Klick auf **„Mitarbeiter“** (bzw. vorab **„Eigene Demo-Sandbox starten“** mit sofortigem Lade-Spinner für eine private 60-Minuten-Kopie). Die **Spotlight-Demo-Tour** führt direkt durch Rollen, Sandbox und **„Handbuch & Wiki“**; im oberen Banner startet **„Szenario-Tutorial“** zudem den interaktiven **`DemoScenarioGuide`** (Szenario 1 *Mitarbeiter-Tag*, Szenario 2 *Auftragsbezogen* und Szenario 4 *Vergessenes Ausstempeln vom Vortag*).

![Anmeldeseite für Mitarbeitende mit Spotlight-Demo-Tour und Wiki-Direktlink](images/22-login-spotlight-tour.png)

---

## Schritt 2: Tages-Start, Kommen/Gehen & Pause (`/dashboard`)

Auf der Startseite **Meine Zeit** (`/dashboard`) sehen Sie oben den Modus-Umschalter (**Kommen / Gehen (Tageszeit)** vs. **Auftragsbezogen (Auftrag starten)**), Ihre Tages-/Wochen-/Monats-Summen sowie den großen Stempelbereich:

1. Prüfen Sie bei Bedarf die kompakt erkannte **Geräte-Zeitzone** (*„Erkannte Geräte-Zeitzone: Europe/Berlin“*) — erst nach Klick auf **„Auslands-Einsatz ändern“** lässt sich bei Auslandsbaustellen eine abweichende `event_timezone` (z. B. `Asia/Makassar`) wählen oder wieder per **„Auf Geräte-Zeitzone zurücksetzen“** aufheben.
2. Ergänzen Sie optional eine kurze Stempel-Notiz (z. B. Baustellentor oder Hinweis).
3. Klicken Sie auf **„Arbeit starten (Kommen)“**, während der Schicht auf **„Pause starten“** / **„Pause beenden“** und zum Schichtende auf **„Feierabend (Gehen)“** — oder nutzen Sie jederzeit den schwebenden **Schnellwahl-Stern (`★`, `QuickStampDial`)** unten rechts. Ein Tipp spannt Ihre bis zu 6 Wunsch-Aktionen (Kommen, Pause Start/Ende, Auftrag/Tätigkeit umbuchen, Dienstgang, Feierabend, Vortag nachholen) im daumenfreundlichen Viertelkreis-Bogen auf (auch bei `390 px` Mobilbreite ohne Überlappung oder Rechtsabschneiden) und lässt sich über das Zahnrad-Symbol individuell anpassen.
4. Auslandsbuchungen werden in den Tageszeilen mit dem klaren **Zeitzonen-Badge** (*Ortszeit · Berlin*) markiert. Fehlt vom Vortag das Ausstempeln, erscheint automatisch ein Hinweisbanner mit Direktsprung zur Nachbearbeitung (`/antraege?tab=zeit`).
5. Alle Zeitstempel vergibt revisionssicher der Server; beim regulären **Feierabend (`Gehen`)** schließt das Backend eine noch aktive Auftragsbuchung automatisch mit ab. Fehlt unterwegs das Mobilfunknetz, speichert die PWA den Vorgang in der **IndexedDB-Offline-Outbox** und überträgt ihn später chronologisch (`FIFO`).

![Grünes Sandbox-Banner mit Handbuch & Wiki, Demo-Tour und geschütztem Stempelbereich](images/23-sandbox-banner-demo-tour.png)

![Aktiver Auslands-Einsatz mit Zeitzonen-Warnhinweis und Rücksetz-Button](images/24-auto-timezone-guard.png)

---

## Schritt 3: Freiwillige GPS-Einwilligung & Live-Status (`GpsConsentModal`)

Ist im Mandanten das modulare GPS-Add-on aktiv, fragt TimeStamps beim ersten Stempeln oder nach Klick auf **„Aktivieren“** per nicht-blockierendem Dialog nach Ihrer Entscheidung:

1. **„Standort teilen & stempeln“:** Übermittelt Koordinaten und Genauigkeitsradius (`±m`) **ausschließlich im Stempelmoment** (kein Hintergrund-Tracking!).
2. **„Ohne Standort stempeln“:** Bucht Ihre Arbeitszeit sofort ohne Positionsdaten (Status `skipped_by_user`).
3. Über die Statusleiste direkt unter dem Stempelbereich können Sie Ihre Einwilligung jederzeit **pausieren** oder wieder **aktivieren**; auf dem Bildschirm erscheinen klare Rückmeldungen zu Erfassungsstatus (`captured_high_accuracy`, `captured_coarse_or_fused`, `permission_denied`, `signal_unavailable`, `timeout`).

![DSGVO-konformer GPS-Einwilligungsdialog beim Stempeln](images/16-mitarbeiter-gps-consent.png)

---

## Schritt 4: Auftragsbuchung & eigene Zeiten prüfen (`/time-tracking`)

Unter **Zeiterfassung** (`/time-tracking`) buchen Sie Schicht-B-Zeiten direkt auf Baustellen und prüfen Ihre heutigen Buchungen:

1. Wechseln Sie im Bereich **Auftragsbuchung** zwischen Einzelauftrag, internem Sammelauftrag oder (sofern Sie eine Kolonne führen) Kolonnenbuchung.
2. Trennen Sie zwischen betriebsinternen Hinweisen (`intern_notiz`) und kundentauglichen Leistungsbeschreibungen (`kunden_leistungsbeschreibung`).
3. Unten in der Buchungshistorie korrigieren Sie Notizen direkt oder stornieren Fehlbuchungen GoBD-konform mit Pflichtbegründung (sofern der Monat noch nicht abgeschlossen ist).

![Zeiterfassungs-Ansicht mit Sync-Indikator, Arbeitszeitkarte und Stempelbereich](images/17-mitarbeiter-meine-zeiten-antraege.png)

---

## Schritt 5: Auftrags-Bauakte, Mehrfach-Foto-Upload & eigene Storno-Rechte (`/auftraege/:orderId`)

Für Aufträge, denen Sie oder Ihre Kolonne zugewiesen sind (oder auf die Sie gebucht haben), öffnen Sie die **Auftrags-Bauakte**:

1. Wählen Sie einen passenden Zielordner (z. B. *Aufmaß & Fotos* oder *Pläne & Statik*).
2. Laden Sie einzelne oder mehrere Baustellenfotos bzw. PDFs gleichzeitig hoch — GPS-/EXIF-Kamera-Metadaten entfernt das Backend beim Speichern automatisch.
3. Im Bauakten-Banner erkennen Sie transparent Ihre Rolle: **Eigene selbst hochgeladene Dateien** dürfen Sie bei Bedarf mit Pflichtbegründung GoBD-konform stornieren; fremde Dateien bleiben geschützt und sind ausschließlich vom Backoffice stornierbar.

![Auftrags-Bauakte aus Mitarbeitersicht mit Ordnern, Projekt-Chat und Foto-Upload](images/18-mitarbeiter-bauakte-foto.png)

---

## Schritt 6: Eigene Anträge, Korrekturen & Termine (`/antraege`, `/korrekturen`, `/meine-termine`)

1. **Abwesenheiten (`/antraege`):** Reichen Sie Urlaub, Überstundenabbau (`FZA`), Sonderurlaub oder Krankmeldungen ein. Bei Urlaubs-Überschneidungen erhalten Sie ggf. einen **Gegenvorschlag** Ihres Vorgesetzten, den Sie annehmen oder ablehnen können; Krankmeldungen gelten mit Erfassung direkt als *angezeigt* (§ 5 EFZG).
2. **Stempel-Korrekturen (`/korrekturen`):** Wurde ein Kommen- oder Gehen-Stempel vergessen, reichen Sie die Korrektur samt Begründung ein — Vorgesetzte können genehmigen oder einen Gegenvorschlag senden.
3. **Freigegebene Termine (`/meine-termine`):** Prüfen Sie Ihre vom Planungsbüro freigegebenen kommenden Einsätze innerhalb des mandantenweiten Sichtbarkeits-Horizonts.

> **Datenschutz-Hinweis:** Personenbezogene Sammel-Exporte über andere Mitarbeitende sind für Feldrollen im Backend und UI strikt gesperrt (`403`); unter **Konto, Sprache & Push** (`/passwort`) exportieren Sie jederzeit Ihre eigene DSGVO-Selbstauskunft und verwalten Passkeys, Push-Benachrichtigungen sowie 6 Oberflächensprachen.
