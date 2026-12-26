# War of the Letters

Ein Weltraum-Shooter, bei dem du nebenbei schneller tippen lernst. Brennende Meteore mit Buchstaben, Zahlen und Sonderzeichen stürzen auf deinen Planeten. Drückst du die richtige Taste, schießt die Kanone sie ab.

![Startbildschirm](screenshot.jpg)

## Spielen

**[Jetzt im Browser spielen](https://thoaq.github.io/war-of-the-letters/)**

Oder `index.html` herunterladen und im Browser öffnen. Keine Installation, keine weiteren Dateien nötig. Du brauchst eine Tastatur (deutsches Layout) und am besten einen Browser mit WebGL2.

## Spielmodi

- **Angriffswellen:** Meteore mit einzelnen Zeichen, am Ende jeder Welle ein oder mehrere Bosse.
- **Nur Bosse:** Ausschließlich Wörter, ab drei Bossen pro Runde. Ein Einschlag kostet ein Leben. Mit eigener Bestenliste.

## Regeln

- **Wellen:** Triff die Zeichen in beliebiger Reihenfolge, bevor sie einschlagen. Ein Einschlag kostet ein Leben. Kleine Meteore sind weit hinten und langsamer, große sind vorn und schneller.
- **Boss:** Am Ende jeder Welle kommt ein Wort, das du von links nach rechts tippen musst. Bei einem Fehler stürzt der fällige Buchstabe ab. Erwischst du ihn noch, ist das Leben gerettet. Mit steigender Welle folgen mehrere Bosse direkt aufeinander, jeder schneller als der vorige. Schlägt ein Boss ein, kostet das zwei Leben.
- **Serie:** Fehlerfreie Treffer erhöhen den Multiplikator. Nach 25 Treffern ist die Bombe geladen. Ein Fehler vorher halbiert die Ladung.
- **Lernen:** Zeichen, die du oft verfehlst, kommen häufiger. Nach jeder Welle siehst du Anschläge pro Minute, Trefferquote und Problemtasten.

| Schwierigkeit | Start | Neue Zeichenart | Ein Boss mehr | Leben |
|---|---|---|---|---|
| Kadett | Grundreihe (asdf jklö) | alle 5 Wellen | alle 5 Wellen, höchstens 3 | 5 |
| Pilot | ganzes Alphabet | alle 5 Wellen | alle 3 Wellen, höchstens 5 | 4 |
| Kommandant | ganzes Alphabet, schnell | alle 3 Wellen | alle 2 Wellen, höchstens 6 | 3 |

## Steuerung

| Taste | Wirkung |
|---|---|
| Zeichen | Schuss |
| Leertaste | Bombe, wenn geladen |
| Esc | Pause |
| Alt+Enter | Vollbild |
| 1, 2, 3 | Spiel starten (im Menü) |
| M | Modus wechseln (im Menü) |

## Technik

Eine einzige HTML-Datei ohne Bibliotheken. Die 3D-Grafik entsteht in WebGL2-Shadern, ohne WebGL2 gibt es eine einfachere 2D-Darstellung. Soundeffekte und Musik berechnet das Spiel selbst. Die vier Musikstücke werden mit steigender Welle schneller und bedrohlicher. Bestenliste und Einstellungen bleiben im Browser gespeichert.

Tempo, Punkte und Wörter stehen gesammelt am Anfang des Skripts in `index.html`.

## Lizenz

[MIT](LICENSE)
