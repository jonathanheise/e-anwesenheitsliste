# e-Anwesenheitsliste

Web-App für die Anwesenheitsliste der Teilnehmenden im BFW Nürnberg (Formular G 3608-00).
Die App ersetzt das Papierformular. Sie läuft im Browser auf Handy, Tablet und PC.

**App öffnen:** https://jonathanheise.github.io/e-anwesenheitsliste/

Aktueller Stand: Version 0.17 (Prototyp, Pilotphase)

## So funktioniert die App

1. Stammdaten eintragen: Name, Reha-Nr., Aktenzeichen, Standort, Reha-Träger, Maßnahmennummer.
2. Den Monat wählen.
3. Die Tage im Kalender belegen, zum Beispiel A (anwesend), K (krank) oder U (Urlaub).
4. Bei jedem Tag mit „Y“ den Grund eintragen.
5. Die Richtigkeit der Angaben bestätigen.
6. Das PDF herunterladen und an die Geschäftsstelle schicken.

Die App verschickt keine E-Mails. Die Teilnehmenden senden das PDF selbst.

## Funktionen

- **Kalender:** Ein Klick auf einen Tag öffnet das Bearbeitungsfenster. Mehrere Tage lassen sich gemeinsam bearbeiten.
- **Einträge von Hand:** Zeiträume lassen sich auch als Von-bis-Datum eintragen.
- **Halbe Tage:** Ein Tag kann vormittags und nachmittags verschiedene Kürzel haben.
- **Zusatzangaben je Tag:** „Mehr als 8 Stunden anwesend“ und „ABU“ (ausbildungsbegleitender Unterricht).
- **Feiertage:** Die App kennt die Feiertage in Bayern. Feiertage lassen sich bei Bedarf belegen.
- **Wochenende:** Wochenendtage zählen nur, wenn „Ich war am Wochenende anwesend“ angehakt ist.
- **Krank überschreiben:** Wenn „K“ einen anderen Eintrag ersetzt, fragt die App vorher nach.
- **Monatsauswahl:** Die App zeigt den aktuellen Monat und die drei Monate davor.
- **Sprachen:** Deutsch, Englisch, Französisch, Türkisch, Russisch, Ukrainisch, Arabisch, Polnisch. Das PDF ist immer auf Deutsch.
- **Ansicht anpassen:** Schriftgröße, Kontrast, Schwarz-Weiß und Abstände lassen sich einstellen.

## Das PDF

- Der Dateiname hat dieses Muster: `Maßnahmennummer_Nachname_Vorname_MM_JJJJAWHL.pdf`, zum Beispiel `RIBN202603_Mustermann_Max_12_2026AWHL.pdf`.
- Die Kopfzeile, die Tageskürzel, die Zusatzfelder und die Bemerkungen sind Formularfelder. Die Verwaltung kann sie im PDF ändern.
- Ein Tagesfeld nimmt ein Kürzel (`A`) oder zwei halbe Tage (`A/Y`) auf.
- Die Prüfung der Kürzel und die Farben laufen nur in Adobe Acrobat oder Adobe Reader. In Browsern lassen sich die Felder ändern, aber ohne Prüfung.
- Das PDF hat keine Unterschriftszeilen.

## Datenschutz

- Die App speichert alle Eingaben nur im Browser des Geräts (`localStorage`).
- Die App enthält keinen Code, der Daten an einen Server sendet.
- „Alle Eingaben zurücksetzen“ in den Stammdaten löscht die gespeicherten Daten.
- Schriften und Bibliotheken (zum Beispiel pdf-lib) sind in die Datei eingebettet. Die App lädt nichts nach.

## Technik

- Eine einzige Datei: `index.html` (HTML, CSS und JavaScript).
- Kein Build-Schritt, kein Server-Code.
- GitHub Pages veröffentlicht die Datei aus dem Branch `main`.

### Neue Version veröffentlichen

1. Die neue Version als `index.html` speichern.
2. Die Versionsnummer im Kommentar und im Speicher-Schlüssel (`STORAGE_KEY`) erhöhen.
3. Den alten Speicher-Schlüssel in `COMPATIBLE_KEYS` eintragen. Sonst verlieren die Teilnehmenden ihre gespeicherten Daten.
4. Die Änderung nach `main` pushen.

## Änderungen

Alle Änderungen im Detail stehen im [CHANGELOG](CHANGELOG.md).

| Version | Datum | Änderungen |
|---|---|---|
| 0.17 | 17.12.2026 | Feedback der Verwaltung: Standort als natives Auswahlfeld (Fehler auf dem iPhone behoben), Reha-Träger statt „Beginn der Maßnahme“, Beispiel für die Maßnahmennummer, ABU je Tag, Zusatzfeld im PDF grau hinterlegt, keine Zeitraum-Tabelle im PDF, neuer Dateiname |
| 0.16 | 14.12.2026 | Monatsauswahl nur aktueller und drei vergangene Monate, halbe Tage im PDF (`A/Y`), keine Unterschriftszeilen, Kopfzeile im PDF änderbar |
| 0.15 | 14.12.2026 | Feste Felder für den Grund bei „Y“, Rückfrage beim Überschreiben mit „K“, Feiertage belegbar, E-Mail der Geschäftsstelle im PDF, Hinweis „gewissenhaft ausfüllen“, Felder am Handy 42 px hoch |
| 0.14 | 14.12.2026 | Pflicht-Bestätigung der Richtigkeit vor dem PDF-Download |
| 0.13 | 30.11.2026 | Zwei Seiten, Maßnahme als freies Feld, nur PDF-Export |

## Kontakt

Jonathan Heise, BFW Nürnberg, Stabsstelle Digitale Bildung & KI
