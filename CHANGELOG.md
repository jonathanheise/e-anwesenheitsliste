# Changelog

## 0.17 – 17.12.2026

Grundlage: Feedback der Verwaltung vom 17.12.2026.

### Behoben

- **Standort auf dem iPhone:** Die eigene Auswahlliste für den Standort ließ sich auf dem iPhone nicht bedienen. Der Standort ist jetzt ein normales Auswahlfeld. Das Handy öffnet dafür seine eigene Auswahl.

### Neu

- **Reha-Träger:** Neues Pflichtfeld in den Stammdaten.
  - Die App schlägt vor: DRV Bund, DRV Nordbayern, Agentur für Arbeit, Jobcenter.
  - Der Eintrag bleibt frei änderbar, zum Beispiel „Agentur für Arbeit Fürth“ oder „DRV Schwaben“.
  - Das PDF zeigt den Reha-Träger in der Kopfzeile als änderbares Feld.
- **ABU (ausbildungsbegleitender Unterricht):** Neues Häkchen je Tag, wie „Mehr als 8 Stunden anwesend“.
  - Das Häkchen gibt es im Bearbeitungsfenster und bei „Einträge von Hand“.
  - Bei „K“ (krank) und „U“ (Urlaub) ist das Häkchen gesperrt.
  - Der Kalender zeigt „ABU“ im Tag.
  - Das PDF zeigt „ABU“ im Zusatzfeld des Tages und zählt die ABU-Tage.
- **Dateiname:** Das PDF heißt jetzt `Maßnahmennummer_Nachname_Vorname_MM_JJJJAWHL.pdf`, zum Beispiel `RIBN202603_Mustermann_Max_12_2026AWHL.pdf`.

### Geändert

- **Maßnahme:** Der Beispieltext im Feld lautet jetzt „z. B. IWRN202609, RIBN202603, BIKN202701“. Die Verwaltung braucht die Maßnahmennummer für die Sortierung.
- **Zusatzfeld im PDF:** Das Feld unter dem Tageskürzel (für „>8 Std.“ und „ABU“) ist jetzt leicht grau hinterlegt. So erkennt man im PDF, dass man dort etwas eintragen kann.
- **Wording:** „Ich war am Wochenende da“ heißt jetzt „Ich war am Wochenende anwesend“.

### Entfernt

- **Beginn der Maßnahme:** Das Feld ist aus den Stammdaten und aus dem PDF entfernt. Der Reha-Träger ersetzt es.
- **Zeitraum-Tabelle im PDF:** Die Tabelle „Zeiträume (Werktage)“ ist entfernt. Nach Änderungen im PDF passte sie nicht mehr zum Kalender. Die Bemerkungen haben dadurch mehr Platz.

### Hinweise

- Wer schon Daten gespeichert hat, sieht beim nächsten Öffnen die Stammdaten und muss einmal den Reha-Träger eintragen.
- Die App übernimmt gespeicherte Daten aus v0.13 bis v0.16 automatisch.

## 0.16 – 14.12.2026

- Die Monatsauswahl zeigt nur den aktuellen Monat und die drei Monate davor.
- Ein Tagesfeld im PDF nimmt zwei halbe Tage auf, zum Beispiel `A/Y`.
- Das PDF hat keine Unterschriftszeilen mehr.
- Die Kopfzeile im PDF ist änderbar (Name, Reha-Nr., Aktenzeichen, Standort, Maßnahme und weitere Felder).

## 0.15 – 14.12.2026

- Jeder Tag mit „Y“ hat ein festes Feld für den Grund. Ohne Grund erzeugt die App kein PDF.
- Wenn „K“ einen anderen Eintrag ersetzt, fragt die App vorher nach.
- Feiertage lassen sich belegen.
- Neues freiwilliges Feld „E-Mail der BFW-Geschäftsstelle“. Das PDF zeigt die Adresse in der Kopfzeile.
- Neuer Hinweis „Bitte füllen Sie die Liste gewissenhaft aus“.
- Felder und Knöpfe sind am Handy 42 px hoch.

## 0.14 – 14.12.2026

- Vor dem PDF-Download müssen die Teilnehmenden die Richtigkeit ihrer Angaben bestätigen.
- Der Text im PDF lautet: „Das BFW Nürnberg und der/die Teilnehmende bestätigen …“

## 0.13 – 30.11.2026

- Zwei Seiten: Stammdaten und Anwesenheitsliste.
- Die Maßnahme ist ein freies Feld.
- Die App erzeugt nur noch das PDF, ohne E-Mail-Funktion.
