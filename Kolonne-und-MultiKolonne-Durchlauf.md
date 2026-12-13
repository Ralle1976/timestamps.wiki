# Kolonne & Multi-Kolonne Durchlauf

Diese Anleitung zeigt den Einsatzalltag von **Kolonnenführerinnen und Kolonnenführern** auf einzelnen Baustellen sowie die **Multi-Kolonnen-Steuerung** auf Großaufträgen mit mehreren Gewerken oder parallelen Teams.

> **Walkthrough-Video (mit Ton) vs. schriftliche Kapitel:** Das vertonte Video [`03-kolonne-team-stempeln.webm`](https://ralle1976.github.io/timestamps/#video-03) ([Direkt abspielen](https://ralle1976.github.io/timestamps/videos/03-kolonne-team-stempeln.webm), auch auf `/hilfe` und `/demo-videos`) zeigt das geschlossene Kolonnen-Sammelstempeln, das Abmelden einzelner/aller Mitglieder, die Multikolonnen-Auftragsbuchung und die Antragsprüfung. Multi-Kolonnen-Einsatzplanung im `/planer` (Schritt 3) sowie Bauakten-Übergabe und digitale Regieberichte (Schritt 4) sind in den schriftlichen Schritten unten mit Screenshots dokumentiert.

---

## Schritt 1: Anmeldung als Kolonnenführer & Kolonnen-Dashboard (`/login` → `/dashboard`)

1. Nach der Anmeldung (oder im Demo-Betrieb über den 1-Klick-Button **„Kolonnenführer“** für *Markus Weber* bzw. Szenario 3 im **„Szenario-Tutorial“**) öffnen Sie **Meine Zeit** (`/dashboard`).
2. Ist Ihr Konto einer Kolonne zugewiesen (oder mehreren bei Multi-Kolonne), erscheint über dem Stempelbereich die Auswahl **„Kolonne wählen“** (z. B. *Hochbau Team Nord*).
3. Sie stempeln zunächst Ihren eigenen Arbeitstag an — wahlweise über die Hauptkarte oder unten rechts über den **Schnellwahl-Stern (`★`, `QuickStampDial`)**, der für Kolonnenführer zusätzlich das Kürzel **„Kolonne“** (Direktsprung nach `/teams`) anbietet — und wechseln über den Umschalter auf **„Auftragsbezogen (Auftrag starten)“**, um Baustellenbuchungen für sich oder Ihre Kolonne (`Kolonne` / `Multikolonne` mit automatischer Mitgliederauflösung aus der Datenbank) zu erfassen.

![Kolonnenführer-Dashboard mit Kolonnen-Auswahl und Auftrags-Umschalter](images/19-kolonne-team-dashboard.png)

---

## Schritt 2: Kolonnen-Sammelstempeln & Team-Übersicht (`/teams`)

Unter **Disposition & Einsatz → Kolonnen & Mitarbeiter** (`/teams`) sehen Kolonnenführer im Abteilungs-/Kolonnen-Scope ihre zugeordneten Teams und steuern oben direkt den Block **`KolonnenStempelPanel` („Kolonne geschlossen stempeln“)** (`POST /api/v1/zeiterfassung/kolonne-stempeln`):

1. **Mannschaft geschlossen einstempeln:** Wählen Sie Ihre **Kolonne** sowie optional einen aktiven **Auftrag** (`Ohne Auftragsbezug` oder Kundenauftrag), haken Sie die anwesenden Mitglieder an (oder nutzen Sie **„Alle wählen“**; der zugewiesene Kolonnenführer ist mit **„Führer“** markiert) und klicken Sie auf **„Auswahl einstempeln“**.
2. **Gezielt einzeln oder komplett in den Feierabend schicken:** In jeder Mitgliederzeile schließt **„Einzeln Feierabend“** genau diese Person ab; **„Auswahl Feierabend“** bzw. **„Ganze Kolonne Feierabend“** beenden die Arbeitszeit für die gewählten bzw. alle Kolonnenmitglieder — offene Auftragsbuchungen der betroffenen Personen werden dabei automatisch mitgeschlossen, und das Panel listet transparent `gebucht`, `uebersprungen` und `abgelehnt` (inkl. ArbZG-Grund) je Mitglied.
3. **Kolonnen-Übersicht & Mitglieder:** Darunter trägt die eigene Kolonne das Abzeichen **„Eigene Kolonne“**; der verantwortliche Kolonnenführer wird namentlich angezeigt. Über das Aufklapp-Symbol prüfen berechtigte Rollen aktuelle Teammitglieder (Kolonnen werden niemals hart gelöscht, sondern nur auf **Inaktiv** gesetzt, sodass historische Auswertungen konsistent bleiben).

![Kolonnen-Übersicht mit Kolonnenführer-Zuordnung und Team-Verwaltung](images/06-admin-teams-kolonnen.png)

---

## Schritt 3: Multi-Kolonne im Ressourcenplaner & Einsatzplanung (`/planer`)

Auf Großbaustellen greifen mehrere Kolonnen ineinander (z. B. *Hochbau Team Nord* + *Tiefbau Team Süd* auf demselben Auftrag oder gestaffelten Wochenschichten). Unter **Disposition & Einsatz → Einsatzplaner** (`/planer`) koordinieren Kolonnenführer und Disposition den Multi-Kolonnen-Einsatz:

1. **Planungstafel (SOLL):** Zeigt alle Mitarbeiter zeilenweise mit ihrer Kolonnen-Zugehörigkeit (z. B. *Anna Schmidt — Hochbau Team Nord*, *Jan Hoffmann — Tiefbau Team Süd*) und markiert Konflikte durch Urlaub (`U`), Krankheit (`K` / `KO`), Doppelbelegungen oder fehlende Zertifikate.
2. **Zeithorizont & Filter:** Wechseln Sie nahtlos zwischen **1 Woche**, **2 Wochen**, **4 Wochen** und **Monat**; mit **„Nur Konflikte“** blenden Sie sofort kritische Lücken ein.
3. **Arbeitspläne & Ressourcen:** Über die Reiter oben rechts öffnen Sie auftrags-/mitarbeiterbezogene **Arbeitspläne**, die **Urlaubs- & Fehlzeiten-Matrix**, **Kapazität & Serien** sowie **Ressourcen** (Geräte/Fahrzeuge/Teams) oder erstellen eine saubere **Druck-/PDF-Ansicht** für die Baustellenbesprechung.

![Ressourcenplaner mit Multi-Kolonnen-Zuordnung, Abwesenheits-Markern und Konfliktfilter](images/20-kolonne-multikolonne-planer.png)

---

## Schritt 4: Bauakten-Übergabe & Ordner-Ordnung bei Multi-Kolonnen (`/auftraege/:orderId`)

Arbeiten mehrere Kolonnen nacheinander oder parallel an einem Großauftrag, verhindert die strukturierte **Ordner-Ablage** in der Bauakte Dokumenten-Chaos:

1. **Gewerke-Ordner gezielt wählen:** Laden Sie Pläne nach *Pläne & Statik*, Tagesfotos nach *Aufmaß & Fotos* oder eigene Baustellenordner (z. B. *Rohbau West* / *Elektro OG*) per **Mehrfach-Upload** hoch.
2. **Storno- & Audit-Prüfung:** Sollte beim Schichtwechsel versehentlich ein Foto im falschen Ordner landen, verschieben berechtigte Rollen die Datei sauber (`Ordner wechseln`); Doppel- oder Fehluploads werden nach GoBD **storniert** (nicht gelöscht), sodass im **Unveränderlichen GoBD-Audit- & Storno-Verlauf** jede Änderung zwischen den Kolonnen nachvollziehbar bleibt.
3. **Regieberichte vor Ort (`/regieberichte`):** Leistungsnachweise und unproduktive Warte-/Rüstzeiten erfassen Kolonnenführer als digitalen Regiebericht inklusive Vor-Ort-Signatur des Bauherrn/Kunden.

![Auftrags-Bauakte mit Mehrfach-Upload und Gewerke-Ordnerstruktur](images/10-admin-bauakte-multi-ordner.png)

![Bauakten-Storno und unveränderlicher GoBD-Audit-Verlauf für Multi-Kolonnen](images/11-admin-bauakte-storno-audit.png)
