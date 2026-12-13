# Kolonne & Multi-Kolonne Durchlauf

Diese Anleitung zeigt den Einsatzalltag von **Kolonnenführerinnen und Kolonnenführern** auf einzelnen Baustellen sowie die **Multi-Kolonnen-Steuerung** auf Großaufträgen mit mehreren Gewerken oder parallelen Teams.

---

## Schritt 1: Anmeldung als Kolonnenführer & Kolonnen-Dashboard (`/login` → `/dashboard`)

1. Nach der Anmeldung (oder im Demo-Betrieb über den 1-Klick-Button **„Kolonnenführer“** für *Markus Weber*) öffnen Sie **Meine Zeit** (`/dashboard`).
2. Ist Ihr Konto einer Kolonne zugewiesen (oder mehreren bei Multi-Kolonne), erscheint über dem Stempelbereich die Auswahl **„Kolonne wählen“** (z. B. *Hochbau Team Nord*).
3. Sie stempeln zunächst Ihren eigenen Arbeitstag an und wechseln über den Umschalter auf **„Auftragsbezogen (Auftrag starten)“**, um Baustellenbuchungen für sich oder Ihre Kolonne zu erfassen.

![Kolonnenführer-Dashboard mit Kolonnen-Auswahl und Auftrags-Umschalter](images/19-kolonne-team-dashboard.png)

---

## Schritt 2: Kolonnen- & Team-Übersicht prüfen (`/teams`)

Unter **Disposition & Einsatz → Kolonnen & Mitarbeiter** (`/teams`) sehen Kolonnenführer im Abteilungs-/Kolonnen-Scope ihre zugeordneten Teams:

1. Die eigene Kolonne trägt das Abzeichen **„Eigene Kolonne“**; der zugewiesene Kolonnenführer wird namentlich angezeigt.
2. Über das Aufklapp-Symbol am rechten Rand prüfen Sie aktuelle Teammitglieder und ordnen bei Bedarf weitere Mitarbeitende zu oder tragen Wechsel ein.
3. Kolonnen werden niemals hart gelöscht, sondern nur auf **Inaktiv** gesetzt, sodass bestehende Stunden-, Auftrags- und Bauakten-Auswertungen konsistent erhalten bleiben.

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
