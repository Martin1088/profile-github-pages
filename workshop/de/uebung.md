# Praxisübung: Eigene GitHub Page als persönliches Profil

[English version](../en/exercise.md)

Teil der Einheit 2 „Softwareentwicklung – Chancen durch KI“ im Workshop „Moderne Softwareentwicklung und Cloud Engineering – blind im Terminal“ (SightCity 2027).

## Worum geht es?

Du erstellst eine eigene, öffentliche Webseite mit deinem Profil, auf Deutsch und auf Englisch. Die Seite liegt kostenlos bei GitHub Pages. Du schreibst nur Text in Markdown-Dateien, GitHub macht daraus automatisch eine barrierefreie Webseite. Den Link kannst du in Bewerbungen, in der E-Mail-Signatur oder im Lebenslauf angeben.

Die Übung hat zwei Teile:

- Basis, etwa 15 Minuten, im Workshop.
- Bonus, zum Nacharbeiten zu Hause.

Für jeden Schritt gibt es zwei Wege. Wähle einen:

- Weg A: im Terminal mit `git` und der GitHub-Kommandozeile `gh`.
- Weg B: im Browser auf github.com.

## Vorbereitung

Für beide Wege:

- Ein kostenloses Konto auf github.com.
- Dein GitHub-Benutzername. In dieser Anleitung steht dafür `BENUTZERNAME`.

Zusätzlich für Weg A:

- `git` und `gh` sind installiert. Prüfen mit `git --version` und `gh --version`.
- Ein Texteditor, den du mit deinem Screenreader gut bedienen kannst, zum Beispiel `nano`, `vim`, Notepad++ oder Visual Studio Code.

## Was ist was?

- Repository: ein Projektordner bei GitHub, mit allen Dateien und ihrer Geschichte.
- Template: eine Vorlage. Aus ihr erstellst du dein eigenes Repository mit einer Kopie aller Dateien.
- GitHub Pages: der Dienst, der aus einem Repository eine Webseite macht.
- Markdown: eine einfache Textschreibweise. `## Kenntnisse` wird zur Überschrift der Ebene 2, `- Java` wird zu einem Listenpunkt.
- Commit: ein gespeicherter Zwischenstand mit kurzer Beschreibung.
- Push: Commits vom eigenen Rechner zu GitHub hochladen.

## Die Dateien der Vorlage

- `_config.yml`: dein Name, ein Satz über dich, Sprache und Farbschema.
- `index.md`: dein Profil auf Deutsch. Das ist die Startseite.
- `en/index.md`: dein Profil auf Englisch.
- `_layouts`, `_data` und `assets`: Layout und Design. Für die Übung musst du hier nichts ändern.
- `workshop/`: diese Anleitung. Der Ordner erscheint nicht auf der Webseite.

So ist eine Profilseite aufgebaut:

- Oben eine farbige Kopfleiste mit deinem Namen und einem Menü. Im Menü steht auch der Link zur anderen Sprache. Er ist mit der richtigen Sprache ausgezeichnet, damit dein Screenreader ihn korrekt vorliest.
- Darunter der Kopfbereich mit Untertitel, deinem Namen als Überschrift 1, einer kurzen Einleitung, einem Button und optional einigen Kennzahlen.
- Danach deine Abschnitte, zum Beispiel Über mich, Projekte als Karten, Kenntnisse, Werdegang als Zeitleiste und Kontakt.

Die Datei `index.md` hat zwei Teile:

- Oben, zwischen zwei Zeilen mit `---`, der Kopfteil. Hier stehen kurze Einstellungen in der Form `name: "Wert"`, zum Beispiel `title: "Erika Muster"`. Daraus entsteht der Kopfbereich der Seite.
- Darunter normaler Markdown-Text für die Abschnitte.

## Der Name deines Repositorys

Nenne dein Repository `BENUTZERNAME.github.io`, also zum Beispiel `erika-muster.github.io`. Dann ist deine Seite direkt unter `https://BENUTZERNAME.github.io` erreichbar.

Jeder Benutzer kann nur ein solches Repository haben. Wenn du es schon hast, wähle einen anderen Namen, zum Beispiel `profil`. Die Seite liegt dann unter `https://BENUTZERNAME.github.io/profil`.

---

## Basis (etwa 15 Minuten)

### Schritt 1: Eigenes Repository aus der Vorlage erstellen (3 Minuten)

#### Weg A: Terminal

Einmalig anmelden, falls noch nicht geschehen. Der Befehl zeigt einen Code an und öffnet den Browser, dort gibst du den Code ein:

```bash
gh auth login --hostname github.com --git-protocol https --web
```

Einmalig deinen Namen und deine E-Mail für Commits festlegen:

```bash
git config --global user.name "Vorname Nachname"
git config --global user.email "deine-adresse@example.org"
```

Tipp: GitHub bietet unter Settings, Emails eine anonyme „noreply“-Adresse an. Die kannst du hier eintragen, wenn deine echte Adresse nicht in den Commits stehen soll.

Benutzernamen in eine Variable speichern und das Repository aus der Vorlage erstellen:

```bash
GH_USER=$(gh api user --jq .login)
echo "$GH_USER"
gh repo create "$GH_USER.github.io" --public --template Martin1088/profile-github-pages --clone
cd "$GH_USER.github.io"
```

Prüfen, ob alles da ist:

```bash
ls
```

Du solltest unter anderem `index.md`, `en` und `_config.yml` hören.

#### Weg B: Browser

1. Öffne `https://github.com/Martin1088/profile-github-pages`.
2. Suche den Schalter „Use this template“. Er öffnet ein Menü. Wähle „Create a new repository“.
3. Im Formular: Bei „Repository name“ trägst du `BENUTZERNAME.github.io` ein.
4. Wähle „Public“. GitHub Pages ist mit einem kostenlosen Konto nur für öffentliche Repositorys verfügbar.
5. Aktiviere den Schalter „Create repository“.

Screenreader-Tipp: Auf GitHub-Seiten kommst du mit der Überschriften-Navigation (Taste H) und der Schalter-Navigation (Taste B) schnell zu den wichtigen Bereichen.

### Schritt 2: Das Profil anpassen (7 Minuten)

Alle Stellen, die du ändern sollst, beginnen mit dem Wort `TODO`. Für die Basis reicht es, wenn du diese Dinge änderst:

- In `_config.yml`: `title` (dein Name), `description` und `github_username`. Wenn du magst, wähle bei `color_scheme` eine Farbe: `petrol`, `blau`, `gruen`, `violett` oder `graphit`.
- Im Kopfteil von `index.md`: `tagline` (dein Berufsfeld), `title` (dein Name), `intro` (ein bis zwei Sätze über dich) und bei `link_url` deine E-Mail-Adresse.
- Die Kennzahlen unter `facts`: anpassen oder alle Zeilen von `facts:` bis zur letzten `label`-Zeile löschen.
- Darunter die Abschnitte „Über mich“ und „Kenntnisse“.

Wichtig im Kopfteil: Lass die Anführungszeichen um die Werte stehen und ändere nur den Text dazwischen. Die Zeilen unter `facts` beginnen mit Leerzeichen. Diese Einrückung muss bleiben.

Die englische Seite `en/index.md` bearbeitest du im Bonus. Willst du keine englische Seite, lösche den Ordner `en`. Der Sprachlink im Menü verschwindet dann von selbst.

Abschnitte, die du nicht brauchst, darfst du löschen oder umbenennen. Jede `TODO`-Stelle, die übrig bleibt, ist später auf der Webseite zu sehen.

#### Weg A: Terminal

Alle `TODO`-Stellen mit Zeilennummer auflisten:

```bash
grep -n TODO _config.yml index.md
```

Dateien im Editor öffnen, zum Beispiel:

```bash
nano _config.yml
nano index.md
```

In `nano` speicherst du mit Strg+O und Enter und beendest mit Strg+X.

Keine englische Seite gewünscht? Dann:

```bash
git rm -r en
```

Danach zählen, wie viele `TODO` übrig sind:

```bash
grep -c TODO index.md
```

#### Weg B: Browser

1. Öffne in deinem neuen Repository die Datei `_config.yml` aus der Dateiliste.
2. Aktiviere den Schalter „Edit this file“. Alternativ drückst du auf der Dateiseite die Taste E.
3. Ändere den Text im Editorfeld. Mit NVDA oder JAWS wechselst du dafür in den Fokusmodus.
4. Aktiviere den Schalter „Commit changes…“. Im Dialog kannst du eine kurze Beschreibung eingeben, zum Beispiel „Name eingetragen“. Bestätige mit „Commit changes“.
5. Wiederhole das für `index.md`.

### Schritt 3: Veröffentlichen (3 Minuten)

#### Weg A: Terminal

Änderungen speichern und hochladen:

```bash
git add -A
git commit -m "Profil angepasst"
git push
```

GitHub Pages einschalten:

```bash
gh api -X POST "repos/$GH_USER/$GH_USER.github.io/pages" -f "source[branch]=main" -f "source[path]=/"
```

Wenn die Antwort sagt, dass die Seite schon existiert („already exists“ oder Status 409), ist Pages bereits aktiv. Das ist in Ordnung.

#### Weg B: Browser

Deine Änderungen sind mit dem Commit in Schritt 2 schon gespeichert. Jetzt Pages einschalten:

1. Öffne im Repository den Reiter „Settings“.
2. Wähle in der Seitennavigation „Pages“.
3. Unter „Build and deployment“ bei „Source“: „Deploy from a branch“.
4. Bei „Branch“: `main` und Ordner `/ (root)`. Aktiviere „Save“.

### Schritt 4: Ergebnis prüfen (2 Minuten)

Der Aufbau der Seite dauert meist ein bis zwei Minuten.

#### Weg A: Terminal

```bash
gh api "repos/$GH_USER/$GH_USER.github.io/pages/builds/latest" --jq .status
```

Sobald `built` erscheint, ist die Seite online. Adresse anzeigen:

```bash
gh api "repos/$GH_USER/$GH_USER.github.io/pages" --jq .html_url
```

#### Weg B: Browser

Lade die Seite „Settings, Pages“ neu. Oben steht dann „Your site is live at“ mit dem Link zu deiner Seite.

#### Für beide Wege

Öffne deine Seite im Browser und höre sie mit deinem Screenreader durch:

- Liest der Screenreader deutsch vor?
- Ist dein Name die Überschrift der Ebene 1?
- Kannst du mit der Taste H von Abschnitt zu Abschnitt springen?
- Findest du mit der Taste D (NVDA) die Bereiche Navigation, Hauptinhalt und Fußzeile?
- Wird der Menüpunkt „English“ mit englischer Aussprache vorgelesen?

Geschafft! Du hast eine eigene Webseite.

---

## Bonus (zum Nacharbeiten)

Die Bonusaufgaben sind unabhängig voneinander. Nimm, was dich interessiert.

### Bonus 1: Profil vervollständigen

Fülle die übrigen Abschnitte aus: Projekte, Werdegang, Kontakt. Prüfe danach mit `grep -n TODO index.md`, dass keine Platzhalter mehr übrig sind.

Eigene Abschnitte sind ausdrücklich erwünscht, zum Beispiel „Sprachen“, „Ehrenamt“ oder „Weiterbildung“. Achte auf die Reihenfolge der Überschriften: Ebene 2 (`##`) für Abschnitte, Ebene 3 (`###`) für Einträge darin. Keine Ebene überspringen.

### Bonus 2: Englische Fassung

Fülle `en/index.md` aus. In der Datei steht auch eine `description`: ein Satz über dich auf Englisch für Suchmaschinen und den Seitenfuß.

```bash
grep -n TODO en/index.md
```

Halte beide Fassungen inhaltlich gleich. Wenn du später etwas änderst, ändere es in beiden Dateien.

### Bonus 3: Texte mit KI verbessern oder übersetzen

KI-Werkzeuge helfen, aus Stichpunkten gut lesbare Sätze zu machen oder die deutsche Fassung ins Englische zu übertragen. Beispiel für eine Anfrage:

> Formuliere aus diesen Stichpunkten einen kurzen, sachlichen Absatz für mein Profil. Maximal drei Sätze, ohne Übertreibungen, in der Ich-Form: …

Wichtig:

- Gib keine privaten Daten in Online-Dienste ein, die du nicht kennst. Eine lokale KI auf deinem eigenen Rechner ist die sichere Wahl. Das Projekt „accessible-job-manager“ aus Einheit 2 zeigt, wie das geht.
- Lies jeden Vorschlag selbst durch. Die KI kennt dich nicht und erfindet manchmal Dinge. Was auf der Seite steht, musst du im Gespräch vertreten können.

### Bonus 4: Design anpassen

Farbschema wählen, Bausteine wie Karten, Zeitleiste und Kennzahlen nutzen, weitere Seiten mit eigenem Menüpunkt anlegen: Wie das geht, steht in [Design anpassen](design-anpassen.md).

### Bonus 5: Barrierefreiheit prüfen

Gehe die [Checkliste Barrierefreiheit](checkliste-barrierefreiheit.md) durch.

Zusätzlich kannst du deine Seite automatisch prüfen lassen. Dafür brauchst du Node.js:

```bash
npx pa11y "https://BENUTZERNAME.github.io"
npx pa11y "https://BENUTZERNAME.github.io/en/"
```

Das Werkzeug gibt gefundene Probleme als Text im Terminal aus. Eine automatische Prüfung findet aber nur einen Teil der Probleme. Dein eigener Test mit dem Screenreader bleibt wichtig.

### Bonus 6: Lebenslauf als Datei verlinken

Lege deinen Lebenslauf als barrierefreies PDF in das Repository, zum Beispiel als `lebenslauf.pdf`, und verlinke ihn in `index.md`, zum Beispiel als Button im Abschnitt Kontakt:

```markdown
[Lebenslauf als PDF (120 KB)](lebenslauf.pdf){: .btn}
```

Nenne im Linktext das Format und die Größe. So wissen alle vorher, was sie beim Öffnen erwartet. Denk an den Datenschutz: Entferne Telefonnummer, Wohnadresse und Geburtsdatum aus der öffentlichen Version.

### Bonus 7: Profil-README auf GitHub

GitHub zeigt auf deiner Profilseite `https://github.com/BENUTZERNAME` eine eigene Vorstellung an, wenn du ein Repository mit genau deinem Benutzernamen anlegst und darin eine `README.md` schreibst. Verlinke dort deine neue GitHub Page:

```bash
gh repo create "$GH_USER" --public --add-readme --clone
```

---

## Nicht nur für Bewerbungen: Beispielprofile

Die Vorlage passt für viele Zwecke. Im Ordner [beispiele](beispiele/) findest du vollständig ausgefüllte Profile zum Anschauen und Übernehmen:

- [Bewerbung](beispiele/bewerbung.md): Profil für die Stellensuche. Das ist auch die Lösung dieser Übung.
- [Selbstständigkeit](beispiele/selbststaendigkeit.md): Angebot, Referenzen und Kontakt für Freiberufliche.
- [Ehrenamt](beispiele/ehrenamt.md): Engagement und Erfahrungen außerhalb des Berufs.
- [Verein](beispiele/verein.md): Kleine Webseite für eine Gruppe oder einen Verein.

Die Beispiele sind optional. Kopiere den Inhalt in deine `index.md` und passe ihn an. Die englischen Fassungen liegen in [workshop/en/examples](../en/examples/).

## Häufige Probleme

- Die Seite zeigt „404“: Warte zwei Minuten und lade neu. Prüfe in Schritt 3, ob Pages eingeschaltet ist und der Branch `main` gewählt ist.
- Die Seite hat kein Design, nur reinen Text: Prüfe, ob die Ordner `_layouts` und `assets` noch da sind.
- Der Aufbau schlägt fehl (Status `errored`) oder der Kopfbereich ist leer: Meist ist der Kopfteil von `index.md` oder `_config.yml` fehlerhaft. Werte müssen in Anführungszeichen stehen, zum Beispiel `title: "Profil: Erika Muster"`. Einrückungen nur mit Leerzeichen, nie mit Tabulator. Die beiden Zeilen mit `---` müssen bleiben.
- Der Sprachlink fehlt im Menü: Beide Sprachfassungen brauchen im Kopfteil denselben Wert bei `ref`, zum Beispiel `ref: start`.
- Deine Überschrift steht doppelt: Schreib im Text keine Überschrift mit einem einzelnen `#`. Die Überschrift 1 kommt aus `title`.
- `git push` wird abgelehnt: Du hast vermutlich zusätzlich im Browser etwas geändert. Hole die Änderungen zuerst mit `git pull` und pushe dann erneut.
- `gh` meldet, du seist nicht angemeldet: `gh auth login` aus Schritt 1 wiederholen.
