# Beispiel: Profil für die Bewerbung

[English version](../../en/examples/job-application.md)

Ein vollständig ausgefülltes Profil für die Stellensuche. Es ist auch die Lösung der Übung. Die Person ist erfunden.

## `_config.yml` (Auszug)

```yaml
title: "Erika Muster"
description: "Fachinformatikerin für Anwendungsentwicklung mit Schwerpunkt Backend und Barrierefreiheit."
lang: de
github_username: "erika-muster"
color_scheme: petrol
```

## `index.md`

```markdown
---
lang: de
ref: start
menu: "Profil"
nav_order: 1

tagline: "Backend-Entwicklung"
title: "Erika Muster"
intro: "Fachinformatikerin für Anwendungsentwicklung. Ich baue Webservices mit Java und Spring Boot und arbeite am liebsten im Terminal."
button: "Projekte ansehen"
button_url: "#projekte"
link: "E-Mail schreiben"
link_url: "mailto:erika.muster@example.org"

facts:
  - value: "2 Jahre"
    label: "Berufserfahrung im Backend"
  - value: "IHK"
    label: "Abschluss als Fachinformatikerin"
  - value: "3"
    label: "Open-Source-Projekte"
---

## Über mich

Ich bin blind und arbeite mit Screenreader und Braillezeile. Mein Schwerpunkt sind REST-Schnittstellen und automatisierte Tests. Ich suche eine Stelle in der Backend-Entwicklung, gern in einem Team, das Barrierefreiheit ernst nimmt.

## Projekte
{: #projekte}

- ### Terminal-Notizen

  Ein kleines Kommandozeilenwerkzeug für Notizen in Markdown, mit Volltextsuche und Export als HTML.

  **Python** · Click, SQLite

  [Quellcode auf GitHub](https://github.com/erika-muster/terminal-notizen)

- ### Raumbuchung

  Interne Webanwendung zur Buchung von Besprechungsräumen. In der Ausbildung habe ich die Schnittstelle und die Tests gebaut.

  **Java** · Spring Boot, PostgreSQL
{: .cards}

## Kenntnisse

- **Programmiersprachen** Java mit Spring Boot, Python
- **Werkzeuge** Linux, Bash, Git, Docker, erste Erfahrungen mit Kubernetes
- **Hilfsmittel** Screenreader NVDA und Orca, Braillezeile
{: .skills}

## Werdegang

1. *2024 bis heute*
   **Softwareentwicklerin bei Beispiel GmbH**
   REST-Schnittstellen mit Spring Boot, Einführung automatischer Barrierefreiheitstests.
2. *2021 bis 2024*
   **Ausbildung zur Fachinformatikerin für Anwendungsentwicklung, IHK**
   Beispiel GmbH, Musterstadt.
{: .timeline}

## Kontakt

Ich bin offen für Stellen im Backend, remote oder im Raum Musterstadt.

[E-Mail schreiben](mailto:erika.muster@example.org){: .btn} [GitHub-Profil](https://github.com/erika-muster)
```
