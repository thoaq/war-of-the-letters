# War of the Letters

Ein Weltraum-Shooter, bei dem du nebenbei schneller tippen lernst. Brennende Meteore mit Buchstaben, Zahlen und Sonderzeichen stürzen auf deinen Planeten. Drückst du die richtige Taste, schießt die Kanone sie ab.

![Startbildschirm](screenshot.jpg)

## Spielen

**[Jetzt im Browser spielen](https://thoaq.github.io/war-of-the-letters/)**

Oder `index.html` herunterladen und im Browser öffnen. Keine Installation, keine weiteren Dateien nötig. Du brauchst eine Tastatur (deutsches Layout) und am besten einen Browser mit WebGL2.

## Regeln

- **Wellen:** Triff die Zeichen in beliebiger Reihenfolge, bevor sie einschlagen. Ein Einschlag kostet ein Leben.
- **Boss:** Am Ende jeder Welle kommt ein Wort, das du von links nach rechts tippen musst. Bei einem Fehler stürzt der fällige Buchstabe ab. Erwischst du ihn noch, ist das Leben gerettet.
- **Serie:** Fehlerfreie Treffer erhöhen den Multiplikator. Nach 25 Treffern ist die Bombe geladen. Ein Fehler vorher halbiert die Ladung.
- **Lernen:** Zeichen, die du oft verfehlst, kommen häufiger. Nach jeder Welle siehst du Anschläge pro Minute, Trefferquote und Problemtasten.

| Schwierigkeit | Start | Neue Zeichenart | Leben |
|---|---|---|---|
| Kadett | Grundreihe (asdf jklö) | alle 5 Wellen | 5 |
| Pilot | ganzes Alphabet | alle 5 Wellen | 4 |
| Kommandant | ganzes Alphabet, schnell | alle 3 Wellen | 3 |

## Steuerung

| Taste | Wirkung |
|---|---|
| Zeichen | Schuss |
| Leertaste | Bombe, wenn geladen |
| Esc | Pause |
| Alt+Enter | Vollbild |

## Technik

Eine einzige HTML-Datei ohne Bibliotheken. Die 3D-Grafik entsteht in WebGL2-Shadern, ohne WebGL2 gibt es eine einfachere 2D-Darstellung. Soundeffekte und Musik werden beim Laden berechnet. Bestenliste und Einstellungen bleiben im Browser gespeichert.

Tempo, Punkte und Wörter stehen gesammelt am Anfang des Skripts in `index.html`.

## Lizenz

[MIT](LICENSE)
