# Vorlage: Persönliches Profil mit GitHub Pages

[English below](#template-personal-profile-with-github-pages)

Mit dieser Vorlage erstellst du in wenigen Minuten eine eigene, barrierefreie Webseite mit deinem Profil, auf Deutsch und auf Englisch. Zum Beispiel für Bewerbungen, die Selbstständigkeit, ein Ehrenamt oder einen Verein. Du schreibst nur Text in Markdown. GitHub Pages macht daraus kostenlos eine Webseite mit professionellem Design, angelehnt an [martin1088.github.io](https://martin1088.github.io): farbige Kopfleiste, Kopfbereich mit Einleitung und Button, Karten, Zeitleiste und Kennzahlen. Fünf Farbschemata stehen zur Wahl, jeweils hell und dunkel und auf Kontrast nach WCAG AA geprüft.

Die Vorlage gehört zur Praxisübung in Einheit 2 des Workshops „Moderne Softwareentwicklung und Cloud Engineering – blind im Terminal“ auf der SightCity 2027.

## Schnellstart im Terminal

```bash
GH_USER=$(gh api user --jq .login)
gh repo create "$GH_USER.github.io" --public --template Martin1088/profile-github-pages --clone
cd "$GH_USER.github.io"
grep -n TODO _config.yml index.md en/index.md
```

Im Browser: Auf dieser Seite den Schalter „Use this template“ und dann „Create a new repository“ wählen.

## Inhalt

- `index.md`: dein Profil auf Deutsch, die Startseite. Alle Stellen zum Anpassen beginnen mit `TODO`.
- `en/index.md`: dein Profil auf Englisch.
- `_config.yml`: Name, Beschreibung, Sprache und Farbschema.
- `_layouts/default.html`: das Seitenlayout mit Menü, Sprachumschalter und Kopfbereich.
- `assets/css/style.css`: Design und Farbschemata.
- `_data/i18n.yml`: Texte der Oberfläche auf Deutsch und Englisch.

Workshop-Materialien auf Deutsch:

- [Übung: Schritt für Schritt, Basis und Bonus](workshop/de/uebung.md)
- [Checkliste Barrierefreiheit](workshop/de/checkliste-barrierefreiheit.md)
- [Design anpassen: Farbschema, Bausteine, weitere Seiten](workshop/de/design-anpassen.md)
- [Beispielprofile: Bewerbung, Selbstständigkeit, Ehrenamt, Verein](workshop/de/beispiele/)

Der Ordner `workshop` erscheint nicht auf deiner Webseite. Du kannst ihn in deinem eigenen Repository behalten oder löschen.

---

# Template: personal profile with GitHub Pages

[Deutsch oben](#vorlage-persönliches-profil-mit-github-pages)

With this template you create your own accessible website with your profile in a few minutes, in German and English. For example for job applications, freelancing, volunteering or a club. You only write text in Markdown. GitHub Pages turns it into a website for free, with a professional design based on [martin1088.github.io](https://martin1088.github.io): a colored top bar, a header area with intro and button, cards, a timeline and key facts. There are five color schemes, each light and dark and checked for WCAG AA contrast.

The template belongs to the hands-on exercise in unit 2 of the workshop “Modern software development and cloud engineering – blind in the terminal” at SightCity 2027.

## Quick start in the terminal

```bash
GH_USER=$(gh api user --jq .login)
gh repo create "$GH_USER.github.io" --public --template Martin1088/profile-github-pages --clone
cd "$GH_USER.github.io"
grep -n TODO _config.yml index.md en/index.md
```

In the browser: on this page, choose the button “Use this template” and then “Create a new repository”.

## Contents

- `index.md`: your profile in German, the home page. Everything to change starts with `TODO`.
- `en/index.md`: your profile in English.
- `_config.yml`: name, description, language and color scheme.
- `_layouts/default.html`: the page layout with menu, language switch and header area.
- `assets/css/style.css`: design and color schemes.
- `_data/i18n.yml`: interface texts in German and English.

Want an English-only site? See “English only” in the exercise.

Workshop materials in English:

- [Exercise: step by step, basic and bonus](workshop/en/exercise.md)
- [Accessibility checklist](workshop/en/accessibility-checklist.md)
- [Customize the design: color scheme, building blocks, more pages](workshop/en/customize-design.md)
- [Example profiles: job application, freelance, volunteering, club](workshop/en/examples/)

The `workshop` folder is not published on your website. You can keep it in your own repository or delete it.
