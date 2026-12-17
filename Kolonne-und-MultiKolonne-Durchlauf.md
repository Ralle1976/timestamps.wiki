# Kolonne & Multi-Kolonne Durchlauf

Diese Anleitung zeigt den Einsatzalltag von **Kolonnenführerinnen und Kolonnenführern** auf einzelnen Baustellen sowie die **Multi-Kolonnen-Steuerung** auf Großaufträgen mit mehreren Gewerken oder parallelen Teams.

> **Walkthrough-Videos (mit Ton) vs. schriftliche Kapitel:** Die vertonten Videos [`03-kolonne-team-stempeln.webm`](https://ralle1976.github.io/timestamps/#video-03) (*Kolonne Einzelwahl*, [Direkt abspielen](https://ralle1976.github.io/timestamps/videos/03-kolonne-team-stempeln.mp4)) und [`05-multikolonne-auswertung.webm`](https://ralle1976.github.io/timestamps/#video-05) (*Bauleiter Multikolonne & Leistungsnachweis*, [Direkt abspielen](https://ralle1976.github.io/timestamps/videos/05-multikolonne-auswertung.mp4)) zeigen die getrennten Workflows live. Multi-Kolonnen-Einsatzplanung im `/planer` (Schritt 3) sowie Bauakten-Übergabe und digitale Regieberichte (Schritt 4) sind in den schriftlichen Schritten unten mit Screenshots dokumentiert.

---

## Schritt 1: Anmeldung als Kolonnenführer (*Kolonne*) oder Bauleiter (*Multikolonne*)

1. Im Modus **`kolonne`** (*Markus Weber*) steuert der Kolonnenführer ausschließlich seine zugewiesenen Mitglieder über sichtbare Kontrollkästchen (`Kolonne`) und hakt abwesende Personen einfach ab.
2. Im Modus **`multikolonne`** (*Jan Hoffmann*) werden komplette Kolonnen geschlossen und parallel über mehrere Baustellen (inkl. Auslandseinsatz Wien mit BMF-Pauschalen) gebucht — ohne Vermischung mit *Kommen/Gehen*-Knöpfen in der Kopfleiste.

![Kolonnenführer-Dashboard mit Kolonnen-Auswahl und Auftrags-Umschalter](images/19-kolonne-team-dashboard.png)

---

## Schritt 2: Kolonnen-Sammelstempeln & Team-Übersicht (`/teams`)

Unter **Disposition & Einsatz → Kolonnen & Mitarbeiter** (`/teams`) sehen Kolonnenführer im Abteilungs-/Kolonnen-Scope ihre zugeordneten Teams und steuern oben direkt den Block **`KolonnenStempelPanel` („Kolonne geschlossen stempeln“)** (`POST /api/v1/zeiterfassung/kolonne-stempeln`):

1. **Mannschaft geschlossen einstempeln:** Wählen Sie Ihre **Kolonne** sowie optional einen aktiven **Auftrag** (`Ohne Auftragsbezug` oder Kundenauftrag), haken Sie die anwesenden Mitglieder an (oder nutzen Sie **„Alle wählen“**; der zugewiesene Kolonnenführer ist mit **„Führer“** markiert) und klicken Sie auf **„Auswahl einstempeln“**.
2. **Gezielt einzeln oder komplett in den Feierabend schicken:** In jeder Mitgliederzeile schließt **„Einzeln Feierabend“** genau diese Person ab; **„Auswahl Feierabend“** bzw. **„Ganze Kolonne Feierabend“** beenden die Arbeitszeit für die gewählten bzw. alle Kolonnenmitglieder — offene Auftragsbuchungen der betroffenen Personen werden dabei automatisch mitgeschlossen, und das Panel listet transparent `gebucht`, `uebersprungen` und `abgelehnt` (inkl. ArbZG-Grund) je Mitglied.
3. **Kolonnen-Übersicht & Mitglieder:** Darunter trägt die eigene Kolonne das Abzeichen **„Eigene Kolonne“**; der verantwortliche Kolonnenführer wird namentlich angezeigt. Über das Aufklapp-Symbol prüfen berechtigte Rollen aktuelle Teammitglieder (Kolonnen werden niemals hart gelöscht, sondern nur auf **Inaktiv** gesetzt, sodass historische Auswertungen konsistent bleiben).

![Kolonnen-Übersicht mit Kolonnenführer-Zuordnung und Team-Verwaltung](images/06-admin-teams-kolonnen.png)

---

## Schritt 3: Multi-Kolonne im Planer 2.0 & Einsatzplanung (`/planer`)

Auf Großbaustellen greifen mehrere Kolonnen ineinander (z. B. *Hochbau Team Nord* + *Tiefbau Team Süd* auf demselben Auftrag oder gestaffelten Wochenschichten). Unter **Disposition & Einsatz → Einsatzplaner** (`/planer`) koordinieren Kolonnenführer und Disposition den Multi-Kolonnen-Einsatz im **Planer 2.0**:

1. **Zeithorizonte & Auftrags-Dock:** Wechseln Sie oben nahtlos zwischen **Woche**, **2 Wochen** und **Monat** (Montagsstart bzw. Monats-1., ISO-KW, Sa/So & Feiertage). Links listet das einklappbare **Auftrags-Dock** offene Baustellen mit Soll-/Ist-/Rest-Stunden-Balken für die direkte Drag-&-Drop-Zuweisung.
2. **Ressourcen-Spuren & Fehlzeiten-Schublade:** Die Tafel gruppiert Spuren für **Mitarbeiter**, **Kolonnen** (als Aggregat-Spur ohne Doppelzählung), **Fahrzeuge** und **Maschinen** samt integrierter **Fehlzeiten-Schublade** und Live-Warnungen bei Doppelbelegung, Urlaub/Krankheit, 11h-Ruhezeit (inkl. Vortag) und Wegezeit (`< 30 Min.`).
3. **Bestätigen-vor-Speichern, Woche kopieren & Ersatz-Assistent:** Änderungen werden erst über die klebende Aktionsleiste bestätigt (`POST /api/v1/planungstafel/zuweisung` / `einsaetze/bestaetigen`). Wiederkehrende Einsätze übernehmen Sie per **Woche kopieren** (mit Vorschau) oder lösen Ausfälle über den **1-Klick-Ersatz-Assistenten**.

![Ressourcenplaner mit Multi-Kolonnen-Zuordnung, Abwesenheits-Markern und Konfliktfilter](images/20-kolonne-multikolonne-planer.png)

---

## Schritt 4: Bauakten-Übergabe & Ordner-Ordnung bei Multi-Kolonnen (`/auftraege/:orderId`)

Arbeiten mehrere Kolonnen nacheinander oder parallel an einem Großauftrag, verhindert die strukturierte **Ordner-Ablage** in der Bauakte Dokumenten-Chaos:

1. **Gewerke-Ordner gezielt wählen:** Laden Sie Pläne nach *Pläne & Statik*, Tagesfotos nach *Aufmaß & Fotos* oder eigene Baustellenordner (z. B. *Rohbau West* / *Elektro OG*) per **Mehrfach-Upload** hoch.
2. **Storno- & Audit-Prüfung:** Sollte beim Schichtwechsel versehentlich ein Foto im falschen Ordner landen, verschieben berechtigte Rollen die Datei sauber (`Ordner wechseln`); Doppel- oder Fehluploads werden nach GoBD **storniert** (nicht gelöscht), sodass im **Unveränderlichen GoBD-Audit- & Storno-Verlauf** jede Änderung zwischen den Kolonnen nachvollziehbar bleibt.
3. **Regieberichte vor Ort (`/regieberichte`):** Leistungsnachweise und unproduktive Warte-/Rüstzeiten erfassen Kolonnenführer als digitalen Regiebericht inklusive Vor-Ort-Signatur des Bauherrn/Kunden.

![Auftrags-Bauakte mit Mehrfach-Upload und Gewerke-Ordnerstruktur](images/10-admin-bauakte-multi-ordner.png)

![Bauakten-Storno und unveränderlicher GoBD-Audit-Verlauf für Multi-Kolonnen](images/11-admin-bauakte-storno-audit.png)
