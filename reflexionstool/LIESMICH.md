# Reflexionstool Kleinklasse

Die Lernenden schreiben nach der Arbeit einen kurzen **Rapport** («Was habe ich gemacht?») und eine **Reflexion** (gut gelungen, schwierig, nächstes Mal besser). So üben sie in allen Fächern, was sie in der Lehre bei Projekten brauchen. Die Lehrperson sieht die Stände online und kann alles als Word-Datei herunterladen.

**Adresse für die Klasse:** https://kingofwar1918.github.io/klassentracker/reflexionstool/

**Adresse für die Lehrperson:** https://kingofwar1918.github.io/klassentracker/reflexionstool/?ansicht=lehrer (gleiches Login wie beim Arbeitsplan)

Stand: 28.11.2026

## Ablauf für die Lernenden

| Schritt | Was | Hilfen |
|---|---|---|
| 1 Start | Datum (Standard: heute), Fach, «Daran habe ich gearbeitet», Dauer | Auswahl zum Antippen |
| 2 Rapport | «Was habe ich gemacht?» | Satzanfänge zum Antippen, Wörter-Hilfe (Verben in der Vergangenheit), zwei Beispiele |
| 3 Reflexion | gut gelungen, schwierig (freiwillig), nächstes Mal besser, Zufriedenheit mit drei Gesichtern | Satzanfänge und Beispielformulierungen pro Feld |
| 4 Abgeben | Rapport nochmals lesen, Selbstkontrolle mit vier Haken, abgeben | Rückfrage vor dem Abgeben |

- Nach dem Abgeben ist der Rapport gesperrt (auf dem Gerät und in der Datenbank).
- Angefangene Rapporte bleiben unter «Angefangen» und lassen sich weiterschreiben oder löschen.
- Auf einem geteilten Gerät: «Person wechseln».
- «Word-Datei herunterladen» erzeugt die Datei direkt auf dem Gerät (alle eigenen Rapporte). «Teilen …» erscheint nur, wo das Gerät es anbietet.

## Ansicht für die Lehrperson

- Übersicht pro Kürzel: abgegeben, angefangen, neu, «schreibt gerade», zuletzt geändert. Aktualisiert sich alle 5 Sekunden.
- Person antippen: alle Einträge im Wortlaut, «Gesehen» setzen, einzelne Einträge löschen, Word-Datei pro Person.
- «Name (nur auf diesem Gerät)»: Vorname zum Kürzel, bleibt im Browser der Lehrperson und steht dann auch in der Word-Datei.
- «Word: alle»: eine Datei, eine Person pro Seite.
- «Aufräumen»: Am Ende einer Einheit zuerst Word-Datei speichern, dann alle Einträge in der Datenbank löschen. Auf den Geräten der Lernenden bleiben sie erhalten.

## Texte anpassen

Alles steht in `index.html` oben im Block `DATEN`: Fächer, Dauer, Satzanfänge, Wörter-Hilfe, Beispiele, Mindestlängen, Checkliste, Kopfzeile der Word-Datei. Eine Zeile pro Satzanfang.

## Datenschutz

- Der **Vorname bleibt auf dem Gerät** (für Begrüssung und Word-Datei). In die Datenbank geht nur das **Kürzel** (zwei Buchstaben, wird vorgeschlagen).
- Die Texte liegen unter `/reflexion/eingaben/<zufällige Gerätekennung>`. **Lesen kann nur die Lehrperson** nach dem Login. Lernende und Unbeteiligte können nichts lesen, auch nicht den eigenen Eintrag.
- Lernende schreiben ohne Anmeldung. Die Regeln begrenzen Felder, Typen und Längen. Abgegebene Einträge lassen sich nicht mehr ändern oder löschen (ausser durch die Lehrperson).
- Datenbank in der EU (europe-west1), Firebase-Projekt `arbeitsplan-kk9` (gleich wie die Arbeitspläne), oberster Pfad `reflexion`.
- Keine Noten, keine Bewertungen in der Datenbank.

## Einrichtung

Erledigt am 28.11.2026: Die Regeln sind in Firebase veröffentlicht (Projekt `arbeitsplan-kk9`), die Online-Einsicht läuft.

In Firebase gelten seit dem 29.11.2026 vier Zweige: `arbeitsplan`, `arbeitsplan-rzg`, `arbeitsplan-rzg-werkstatt` und `reflexion`.

**Bei späteren Regel-Updates:**

- `regeln.json` ist in allen vier Ordnern (`arbeitsplan`, `arbeitsplan-rzg`, `arbeitsplan-rzg-werkstatt`, `reflexionstool`) identisch und entspricht dem Stand in Firebase, mit `LEHRER_UID` statt der echten UID. Die Kopierkarten der vier Apps enthalten denselben Text. Einspielen aus jedem Tool behält alle anderen.
- Kommt ein neues Tool in dieselbe Datenbank, den neuen Zweig in **alle** Regeldateien und Kopiertexte eintragen.
- Regeln vor einer Änderung zuerst in der Firebase-Konsole lesen und nur ergänzen.
- Fehlen die Regeln einmal, zeigt die Lehreransicht die rote Karte «Regeln einspielen» mit Kopierknopf (UID eingesetzt): Firebase-Konsole → Realtime Database → Regeln → ganzen Inhalt ersetzen → Veröffentlichen.

## Auf dem iPad

- Adresse in Safari öffnen → Teilen → «Zum Home-Bildschirm». Danach startet die App auch ohne Netz.
- Immer am gleichen Ort öffnen (Home-Bildschirm **oder** Safari): Die beiden haben getrennte Speicher.
- Ohne Netz: weiterschreiben und abgeben geht. Der Eintrag ist als «wird noch gesendet» markiert und geht später automatisch an die Lehrperson.
- Nach einem Update: App einmal schliessen und neu öffnen (GitHub Pages braucht bis zu 10 Minuten).

## Geprüft

- 45 Regelfälle gegen die Regeln durchgerechnet (Lernende, fremdes Konto, Lehrperson, bestehende Tools unverändert).
- 52 Ablaufschritte im Browser: erster Start, Fehleingaben, Satzanfänge, Abgeben, Offline-Puffer, Neuladen, Lehreransicht live, Gesehen, Löschen, Aufräumen, Zustand vor dem Einspielen der Regeln.
- Word-Dateien geöffnet und gerendert (A4 hoch, Arial 11, Kopfzeile mit zwei Kästen, Fusszeile mit Seitenzahl).
- Live-Prüfung am 28.11.2026 nach dem Veröffentlichen: 12 Zugriffe gegen die echte Datenbank (ohne Login nichts lesbar, ungültige Einträge abgewiesen, Entwurf schreiben und löschen möglich, Arbeitspläne unverändert lesbar). Der Testeintrag ist wieder gelöscht.
- Live-Prüfung am 29.11.2026 nach dem Veröffentlichen des Werkstatt-Zweigs: 12 Zugriffe gegen die echte Datenbank (Werkstatt öffentlich lesbar, privat gesperrt, Arbeitspläne und Reflexionstool unverändert). Der Testeintrag ist wieder gelöscht.
- Noch offen: Test auf den Schul-iPads (Home-Bildschirm, Word-Download).

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die ganze App (vollständig, direkt bearbeitbar) |
| `regeln.json` | Sicherheitsregeln der ganzen Datenbank (Stand in Firebase), `LEHRER_UID` ersetzen |
| `sw.js`, `manifest.webmanifest`, `icon-*.png` | Start ohne Netz und Symbol für den Home-Bildschirm |
