# Checkliste: Barrierefreies Profil auf GitHub Pages

[English version](../en/accessibility-checklist.md)

Gehe die Punkte der Reihe nach durch. Die meisten prüfst du direkt in `index.md`, `en/index.md` und `_config.yml`, einige auf der fertigen Webseite mit deinem Screenreader.

## Sprache

- [ ] In `_config.yml` steht die Hauptsprache, zum Beispiel `lang: de`. So wählt der Screenreader die richtige Stimme.
- [ ] Die englische Seite `en/index.md` hat im Kopfteil `lang: en`.
- [ ] Beide Sprachfassungen haben denselben `ref`-Wert. Dann erscheint der Sprachlink im Menü, richtig ausgezeichnet.
- [ ] Einzelne Absätze in einer anderen Sprache sind ausgezeichnet, zum Beispiel `<p lang="en">I am a software developer.</p>`.
- [ ] Beide Sprachfassungen sind inhaltlich gleich und aktuell.

## Überschriften

- [ ] Jede Seite hat genau eine Überschrift der Ebene 1. Sie kommt aus `title` im Kopfteil. Im Text steht deshalb keine Zeile mit einem einzelnen `# `.
- [ ] Abschnitte sind Ebene 2 (`##`), Einträge darin Ebene 3 (`###`).
- [ ] Keine Ebene ist übersprungen, also kein `####` direkt nach `##`.
- [ ] Die Überschriften sind kurz und sagen, was folgt. Test: Liste der Überschriften im Screenreader aufrufen, zum Beispiel mit NVDA+F7. Verstehst du die Seite nur anhand dieser Liste?

## Links

- [ ] Jeder Linktext sagt, wohin er führt. Also `[Mein Projekt auf GitHub](…)`, nicht `[hier](…)` und nicht die nackte Adresse.
- [ ] Links auf Dateien nennen Format und Größe, zum Beispiel „Lebenslauf als PDF (120 KB)“.
- [ ] E-Mail-Links sind als solche erkennbar, zum Beispiel „E-Mail: name@example.org“.

## Listen und Tabellen

- [ ] Aufzählungen sind echte Listen mit `- ` am Zeilenanfang.
- [ ] Keine Tabellen für das Layout. Tabellen nur für echte Tabellendaten, und dann mit Kopfzeile.

## Bilder

- [ ] Jedes Bild hat einen Alternativtext: `![Porträtfoto von Erika Muster](foto.jpg)`.
- [ ] Rein schmückende Bilder haben einen leeren Alternativtext: `![](linie.png)`.
- [ ] Kein Text als Bild. Wichtige Informationen stehen immer als echter Text auf der Seite.

## Text

- [ ] Kurze Sätze, klare Wörter, Abkürzungen beim ersten Mal ausgeschrieben, zum Beispiel „Industrie- und Handelskammer (IHK)“.
- [ ] Keine Hervorhebung nur durch Farbe oder Großbuchstaben. Für Betonung `**fett**` sparsam einsetzen.
- [ ] Keine Emojis als Aufzählungszeichen oder Ersatz für Wörter. Screenreader lesen jedes Emoji mit seinem Namen vor.

## Design

- [ ] Die mitgelieferten Farbschemata sind geprüft. Wenn du eigene Farben in `assets/css/style.css` eingetragen hast: Kontrast zwischen Text und Hintergrund mindestens 4,5 zu 1. Mehr dazu in [Design anpassen](design-anpassen.md).
- [ ] Buttons (`{: .btn}`) haben einen Text, der sagt, was passiert, zum Beispiel „E-Mail schreiben“ statt „Klick hier“.
- [ ] Die Seite auf 200 Prozent vergrößern (Strg und Plus). Alles bleibt lesbar, ohne seitlich zu scrollen.

## Datenschutz

- [ ] Keine Telefonnummer, keine Wohnadresse, kein Geburtsdatum.
- [ ] Nur eine E-Mail-Adresse, die öffentlich sein darf.
- [ ] Bedenke: Auch gelöschte Inhalte bleiben in der Versionsgeschichte des Repositorys sichtbar.

## Abschlusstest

- [ ] Jede Sprachfassung einmal komplett mit dem Screenreader von oben nach unten lesen lassen.
- [ ] Die Seite mit der Tab-Taste durchgehen. Jeder Link ist erreichbar und verständlich.
- [ ] Optional: automatische Prüfung mit `npx pa11y "https://BENUTZERNAME.github.io"`.
