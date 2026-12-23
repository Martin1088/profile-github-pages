# Design anpassen

[English version](../en/customize-design.md)

Die Vorlage hat ein fertiges, professionelles Design: farbige Kopfleiste, Kopfbereich mit Einleitung und Button, Karten, Zeitleiste und Kennzahlen. Es passt sich automatisch an ein helles oder dunkles Systemdesign an. Alle Farben sind auf Kontrast nach WCAG AA geprüft.

Du gestaltest deine Seite auf vier Ebenen. Nach jeder Änderung: committen, pushen, ein bis zwei Minuten warten.

## 1. Farbschema wählen

In `_config.yml`:

```yaml
color_scheme: petrol
```

Zur Auswahl stehen:

- `petrol`: dunkles Blaugrün mit Orange. Das ist die Voreinstellung.
- `blau`: Dunkelblau mit Gold.
- `gruen`: Tannengrün mit Hellgrün.
- `violett`: Aubergine mit Rosa.
- `graphit`: Anthrazit mit Gelb, sehr nüchtern.

Jedes Schema hat eine helle und eine dunkle Fassung. Welche angezeigt wird, entscheidet das Gerät der Besucher.

## 2. Der Kopfbereich

Der farbige Kopfbereich oben auf jeder Seite entsteht aus dem Kopfteil der Datei, also den Zeilen zwischen den beiden `---`. Alle Felder außer `title` sind optional. Was du löschst, erscheint nicht.

```yaml
tagline: "Backend-Entwicklung"            # kleiner Text über dem Namen
title: "Erika Muster"                     # Überschrift 1
intro: "Ich baue Webservices in Java."    # Einleitung
button: "Projekte ansehen"                # Text des Buttons
button_url: "#projekte"                   # Ziel des Buttons
link: "E-Mail schreiben"                  # Text des Links neben dem Button
link_url: "mailto:erika@example.org"      # Ziel des Links
facts:                                    # Kennzahlen
  - value: "5"
    label: "Jahre Berufserfahrung"
```

Ein Ziel mit `#` springt zu einem Abschnitt derselben Seite. Dafür bekommt die Überschrift des Abschnitts eine Kennung, zum Beispiel:

```markdown
## Projekte
{: #projekte}
```

## 3. Bausteine im Text

Im Text unter dem Kopfteil schreibst du normales Markdown. Jede Überschrift der Ebene 2 (`##`) beginnt einen neuen Abschnitt mit einer Trennlinie davor.

Vier Bausteine machen daraus mehr. Du setzt sie mit einer Zeile in geschweiften Klammern direkt unter eine Liste oder hinter einen Link.

### Karten

Für Projekte, Angebote oder Referenzen. Jeder Listenpunkt wird eine Karte. Die Zeilen in einem Listenpunkt sind mit zwei Leerzeichen eingerückt.

```markdown
- ### Projektname

  Zwei Sätze zum Projekt.

  [Quellcode auf GitHub](https://github.com/…)

- ### Zweites Projekt

  Text zum zweiten Projekt.
{: .cards}
```

### Kenntnisliste

Fett gedruckter Bereich, daneben die Details. Der Bereich steht auf der Seite über den Details.

```markdown
- **Programmiersprachen** Java, Python
- **Werkzeuge** Git, Docker, Linux
{: .skills}
```

### Zeitleiste

Für Werdegang, Ausbildung oder Vereinsgeschichte. Eine nummerierte Liste. Der Zeitraum steht kursiv in Sternchen, der Titel fett.

```markdown
1. *2024 bis heute*
   **Softwareentwicklerin bei Beispiel GmbH**
   REST-Schnittstellen mit Spring Boot.
2. *2021 bis 2024*
   **Ausbildung zur Fachinformatikerin, IHK**
{: .timeline}
```

Screenreader lesen die Zeitleiste als Liste mit Anzahl der Einträge vor.

### Button

Jeder Link kann wie ein Button aussehen. Der Linktext sagt, was passiert:

```markdown
[E-Mail schreiben](mailto:erika@example.org){: .btn}
```

## 4. Weitere Seiten

Jede Markdown-Datei mit einem `menu`-Eintrag erscheint automatisch im Menü oben. Beispiel für eine Seite „Angebot“:

Datei `angebot.md`:

```markdown
---
lang: de
ref: angebot
menu: "Angebot"
nav_order: 2
title: "Mein Angebot"
intro: "Was ich für dich tun kann."
---

## Beratung

Text …
```

Datei `en/services.md` für die englische Fassung:

```markdown
---
lang: en
ref: angebot
menu: "Services"
nav_order: 2
title: "My services"
---

## Consulting

Text …
```

- `lang`: Sprache der Seite. Das Menü zeigt nur Seiten derselben Sprache.
- `ref`: verbindet die Sprachfassungen. Beide Dateien brauchen denselben Wert. Dann führt der Sprachlink im Menü zur passenden Seite.
- `menu`: Name im Menü. Ohne diese Zeile ist die Seite erreichbar, steht aber nicht im Menü.
- `nav_order`: Reihenfolge im Menü. Die Startseite hat 1.

Die Seite ist danach unter `https://BENUTZERNAME.github.io/angebot/` erreichbar.

## Für Fortgeschrittene: eigene Farben

Die Farben stehen in `assets/css/style.css`. Für ein eigenes Schema kopierst du einen Block wie `[data-scheme="blau"] { … }` und den passenden Block im Abschnitt für das dunkle Design, gibst beiden einen neuen Namen, zum Beispiel `[data-scheme="mein-schema"]`, und trägst ihn in `_config.yml` ein.

Prüfe dann jede Farbkombination auf einen Kontrast von mindestens 4,5 zu 1, zum Beispiel mit dem Contrast Checker von WebAIM unter `https://webaim.org/resources/contrastchecker/`:

- `--primary` und `--accent` auf dem Seitenhintergrund (hell `#fdfcfb`, dunkel `#121414`).
- Weiß und `--hero-accent` auf `--bar`.
- `--pill-ink` auf `--pill`.

`--deco` und `--glow` sind nur Schmuck und brauchen keinen Kontrast.
