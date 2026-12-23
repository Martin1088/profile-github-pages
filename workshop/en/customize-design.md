# Customize the design

[Deutsche Fassung](../de/design-anpassen.md)

The template comes with a finished, professional design: a colored top bar, a header area with intro and button, cards, a timeline and key facts. It adapts automatically to a light or dark system setting. All colors are checked for WCAG AA contrast.

You shape your page on four levels. After each change: commit, push, wait one or two minutes.

## 1. Choose a color scheme

In `_config.yml`:

```yaml
color_scheme: petrol
```

The options are:

- `petrol`: dark blue-green with orange. This is the default.
- `blau`: dark blue with gold.
- `gruen`: fir green with light green.
- `violett`: aubergine with pink.
- `graphit`: anthracite with yellow, very sober.

Each scheme has a light and a dark version. The visitor's device decides which one is shown.

## 2. The header area

The colored header area at the top of every page is built from the front matter of the file, the lines between the two `---`. All fields except `title` are optional. Whatever you delete does not appear.

```yaml
tagline: "Backend development"            # small text above the name
title: "Erika Muster"                     # level 1 heading
intro: "I build web services in Java."    # intro
button: "See projects"                    # button text
button_url: "#projects"                   # button target
link: "Send an email"                     # text of the link next to the button
link_url: "mailto:erika@example.org"      # link target
facts:                                    # key facts
  - value: "5"
    label: "years of experience"
```

A target starting with `#` jumps to a section on the same page. For this, the section heading gets an id, for example:

```markdown
## Projects
{: #projects}
```

## 3. Building blocks in the text

Below the front matter you write normal Markdown. Every level 2 heading (`##`) starts a new section with a divider line above it.

Four building blocks add more. You apply them with a line in curly braces directly below a list or after a link.

### Cards

For projects, services or references. Every list item becomes a card. The lines inside a list item are indented by two spaces.

```markdown
- ### Project name

  Two sentences about the project.

  [Source code on GitHub](https://github.com/…)

- ### Second project

  Text about the second project.
{: .cards}
```

### Skills list

A bold area, then the details. On the page the area is shown above the details.

```markdown
- **Programming languages** Java, Python
- **Tools** Git, Docker, Linux
{: .skills}
```

### Timeline

For career, education or club history. A numbered list. The period is in italics between asterisks, the title in bold.

```markdown
1. *2024 to present*
   **Software developer at Example Ltd.**
   REST APIs with Spring Boot.
2. *2021 to 2024*
   **Apprenticeship as IT specialist, IHK**
{: .timeline}
```

Screen readers announce the timeline as a list with the number of entries.

### Button

Any link can look like a button. The link text says what happens:

```markdown
[Send an email](mailto:erika@example.org){: .btn}
```

## 4. More pages

Every Markdown file with a `menu` entry appears in the menu at the top automatically. Example for a page “Services”:

File `en/services.md`:

```markdown
---
lang: en
ref: services
menu: "Services"
nav_order: 2
title: "My services"
intro: "What I can do for you."
---

## Consulting

Text …
```

File `angebot.md` for the German version:

```markdown
---
lang: de
ref: services
menu: "Angebot"
nav_order: 2
title: "Mein Angebot"
---

## Beratung

Text …
```

- `lang`: language of the page. The menu only shows pages in the same language.
- `ref`: links the language versions. Both files need the same value. Then the language link in the menu leads to the matching page.
- `menu`: name in the menu. Without this line the page is reachable but not in the menu.
- `nav_order`: order in the menu. The home page has 1.

The page is then available at `https://USERNAME.github.io/en/services/`.

## Advanced: your own colors

The colors are in `assets/css/style.css`. For your own scheme, copy a block like `[data-scheme="blau"] { … }` and the matching block in the dark design section, give both a new name, for example `[data-scheme="my-scheme"]`, and enter it in `_config.yml`.

Then check every color combination for a contrast of at least 4.5 to 1, for example with the WebAIM Contrast Checker at `https://webaim.org/resources/contrastchecker/`:

- `--primary` and `--accent` on the page background (light `#fdfcfb`, dark `#121414`).
- White and `--hero-accent` on `--bar`.
- `--pill-ink` on `--pill`.

`--deco` and `--glow` are decoration only and need no contrast.
