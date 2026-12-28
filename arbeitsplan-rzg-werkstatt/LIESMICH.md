# Arbeitsplan RZG KK9 · Werkstatt (1914-1945)

Eigener Online-Arbeitsplan für die **Werkstatt-Fassung** der RZG-Einheit «Vom Ersten zum Zweiten Weltkrieg 1914-1945» (Praktikum nach GK V7: 15 DL von der Start-DL DL00 bis DL18 mit DL09a/b und DL10a/b, Pflichtposten P, Wahlposten ★, Exit-Ticket, Lernkontrollen in DL 11 und 18). Er ist eine Kopie von `../arbeitsplan-rzg` mit eigenem Datenbereich. **Der bisherige RZG-Tracker und der Deutsch-Tracker bleiben unverändert.**

**Adresse:** https://kingofwar1918.github.io/klassentracker/arbeitsplan-rzg-werkstatt/ · Beamer: `…/arbeitsplan-rzg-werkstatt/?beamer=1`

## Was getrennt ist
- **Datenbank:** eigener Bereich `/arbeitsplan-rzg-werkstatt` im selben Firebase-Projekt (`arbeitsplan-kk9`). Stand, Ziele, FLK und Interessen mischen sich nicht mit `/arbeitsplan` (Deutsch) und `/arbeitsplan-rzg` (RZG V2).
- **Gerätespeicher:** eigener Präfix `arbeitsplan_rzg_werkstatt_kk9.`; Namen und Farbe auf den iPads sind getrennt (eigener Klassenlink).
- **Exporte:** Dateinamen `arbeitsplan_rzg_werkstatt_kk9_…`.

## Inhalt der Vorlage
Pro DL: Input (Rückblick, Wissensbite, Kurzinput), Startauftrag, Pflichtposten P1…, Wahlposten W1… ★, Vertiefung ★, Abschluss mit Exit-Ticket und 💡 Frage wählen. In DL 6, 11 und 18 zusätzlich die Lernkontrolle (35'). Keine Daten: Datum und Abgabedaten der Hausaufgaben trägst du in «Bearbeiten» ein. Interessenfragen, Wissensbite und Vertiefungslinks wie im RZG-Tracker V2.

## Regeln (wichtig)
`regeln.json` enthält **alle drei Bereiche**: Deutsch und RZG wie in den beiden Trackern im Repository (Stand 12.11.2026), dazu der neue Bereich. Sie ersetzt in der Firebase-Konsole den ganzen Regelinhalt.
- Nach dem Einspielen funktionieren Deutsch- und RZG-Tracker wie vorher (ihre Regeln sind Wort für Wort gleich wie im Repository). Gelten in Firebase noch ältere Regeln, kommen mit dem Einspielen auch die neueren Deutsch-Regeln dazu (Sperre für archivierte DL und für den Stand «korrektur»).
- **Ab jetzt die Regeln nur noch aus dem Werkstatt-Tracker kopieren.** Der Knopf «Regeln kopieren» im Deutsch- oder RZG-Tracker kennt den Werkstatt-Bereich nicht; wer dort kopiert und veröffentlicht, schaltet den Werkstatt-Tracker wieder aus.

## Einrichtung (einmalig, ca. 5 Minuten)
1. Erledigt am 17.11.2026: Der Ordner `arbeitsplan-rzg-werkstatt` liegt im Repository `klassentracker`. GitHub Pages veröffentlicht Änderungen nach 1-2 Minuten.
2. Adresse öffnen → Tab «Lehrperson» → mit dem Lehrer-Konto anmelden (wie Deutsch und RZG).
3. Rote Karte «Regeln einspielen» → «Regeln kopieren» → Firebase-Konsole → Realtime Database → Regeln: ganzen Inhalt ersetzen → «Veröffentlichen» → in der App «Erneut prüfen».
4. «Arbeitsplan aus Vorlage laden» (15 DL, Daten 07.01.2027 bis 20.05.2027 schon eingetragen). Der Knopf erscheint nur, solange die Datenbank leer ist. Steht dort noch ein älterer Plan (DL01-DL18), zuerst unter Bearbeiten «Alles löschen» (vor dem Praktikum gibt es noch keinen Stand der Klasse), dann laden.
5. Bearbeiten → Lernende → echte Namen eintragen (nur auf diesem Gerät) → «Link kopieren» → neuen Klassenlink posten. Jedes iPad öffnet ihn einmal.
6. Kontrolle: Deutsch- und RZG-Tracker kurz öffnen; beide zeigen ihren Stand wie vorher.

## Datenschutz
Wie im RZG-Tracker: in Datenbank und Repository nur Farbnamen, keine Namen. Ende der Einheit: CSV «Daten» und «💡 Interessen» exportieren, dann «Alles löschen» (löscht nur den Werkstatt-Bereich).

Gebaut mit `bauen_werkstatt.py` aus `arbeitsplan-rzg/index.html` (Stand ffe7f92) und den Werkstatt-Heften DL 1-18 (12.11.2026). Geprüft: Regeln der bisherigen Bereiche identisch mit dem Deutsch- und dem RZG-Tracker im Repository; Demo-Modus im Browser (Mein Plan, Klasse, Lehrperson) ohne Fehler. Ein Test gegen die echte Datenbank war hier nicht möglich. Stand 17.11.2026: Regeln nochmals mit dem Repository verglichen (Deutsch- und RZG-Tracker, Stand 7884b91): gleich.

## Stand 10.12.2026: Vorlage nach GK V7
- 15 DL: DL00 Start (Versailles, Rollenspiel, Lernlandkarte), DL07, DL08, DL09a, DL09b, DL10a, DL10b, DL11-DL18, mit Datum aus dem GK V7. DL01-DL06 (Teil 1) sind nicht mehr in der Vorlage.
- Produkt 1 und Lernapp entfernt; neu Bildkarten-Posten (DL 7 W3, DL 8 W5, DL 9a W4, DL 9b W4, DL 10a W4, DL 10b W4, DL 11 W3/W4, DL 13 W1, DL 14 W3, DL 15 W2) mit Kartennummern unter «Wo». DL 17 ohne Vortrag und Feedback (P3 = Artikel 1).
- Interessenfragen: DL00 die drei Fragen aus DL 6 (Wissensbite DL 7), DL09a die Fragen aus DL 9, DL09b die Fragen aus DL 10. DL10a und DL10b haben noch keine Fragen; ihr Abschluss lautet nur «Exit-Ticket». Eigene Fragen lassen sich in der App unter Bearbeiten ergänzen.
- Nur `DATEN.vorlage`, der Kommentar dazu und der Text der Einrichtungskarte haben sich geändert; Regeln, Datenbankpfad und Programmcode sind gleich.

## Stand 22.12.2026: Bildkarten-Posten zu zweit
- DL 13 W1, DL 14 W3 und DL 15 W2 heissen in der Vorlage neu «zu zweit (oder allein)». Sonst ist nichts geändert.
- Ist der Arbeitsplan schon aus der Vorlage in die Datenbank geladen, ändert die neue Datei ihn nicht: dort die drei Texte unter «Bearbeiten» anpassen oder den Plan neu laden.

## Stand 23.12.2026: Interessenfragen DL 10a und DL 10b
- DL10a: Baby auf dem Titelbild, Olympia 1936, falsche Bilder im Netz (Wissensbites in PPT DL 10b). DL10b: Jugendliche gegen die HJ, Künstler gegen Hitler, Genf 1932 (Wissensbites in PPT DL 11). Der Abschluss heisst neu «Exit-Ticket, 💡 Frage wählen».
- DL09a, DL09b, DL10a, DL10b verweisen auf die Vertiefungskarten DL 9a, 9b, 10a und 10b.
- Ist der Plan schon geladen: in «Bearbeiten» die Interessenfragen aus der Vorlage laden.

## Stand 23.12.2026: Lernapps verlinkt
- DL07 bis DL15, DL17 und DL18 haben neu den freiwilligen Zusatz «Lernapp, Kapitel …» mit Knopf «📱 Lernapp öffnen» (DL16 bewusst nicht). Die Apps liegen im Repository `Lernapps`: `rzg-zwischenkriegszeit/` und `rzg-ns-zweiter-weltkrieg/`.
- Schon geladener Plan: Auftrag unter «Bearbeiten» von Hand ergänzen; unter «Wo» «Lernapp Zwischenkriegszeit» oder «Lernapp Zweiter Weltkrieg» eintragen, dann erscheint der Knopf.

## Stand 28.12.2026: Lernspiel verlinkt
- DL07 bis DL15, DL17 und DL18 haben neu den freiwilligen Wahlposten «Lernspiel» mit Knopf «🎮 Lernspiel öffnen» (DL16 bewusst nicht).
- Schon geladener Plan: Auftrag unter «Bearbeiten» von Hand ergänzen; unter «Wo» «Lernspiel Zwischen den Kriegen» eintragen, dann erscheint der Knopf.
