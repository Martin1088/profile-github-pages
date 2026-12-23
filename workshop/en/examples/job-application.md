# Example: profile for job applications

[Deutsche Fassung](../../de/beispiele/bewerbung.md)

A completely filled-in profile for a job search. It is also the solution to the exercise. The person is fictional.

## `_config.yml` (excerpt)

```yaml
title: "Erika Muster"
description: "Fachinformatikerin für Anwendungsentwicklung mit Schwerpunkt Backend und Barrierefreiheit."
lang: de
github_username: "erika-muster"
color_scheme: petrol
```

## `en/index.md`

```markdown
---
lang: en
ref: start
menu: "Profile"
nav_order: 1
description: "IT specialist for application development focusing on backend and accessibility."

tagline: "Backend development"
title: "Erika Muster"
intro: "Qualified IT specialist for application development. I build web services with Java and Spring Boot and prefer working in the terminal."
button: "See projects"
button_url: "#projects"
link: "Send an email"
link_url: "mailto:erika.muster@example.org"

facts:
  - value: "2 years"
    label: "backend experience"
  - value: "IHK"
    label: "qualified IT specialist"
  - value: "3"
    label: "open source projects"
---

## About me

I am blind and work with a screen reader and braille display. My focus is REST APIs and automated testing. I am looking for a position in backend development, ideally in a team that takes accessibility seriously.

## Projects
{: #projects}

- ### Terminal notes

  A small command line tool for notes in Markdown, with full text search and HTML export.

  **Python** · Click, SQLite

  [Source code on GitHub](https://github.com/erika-muster/terminal-notizen)

- ### Room booking

  Internal web application for booking meeting rooms. During my apprenticeship I built the API and the tests.

  **Java** · Spring Boot, PostgreSQL
{: .cards}

## Skills

- **Programming languages** Java with Spring Boot, Python
- **Tools** Linux, Bash, Git, Docker, first experience with Kubernetes
- **Assistive technology** NVDA and Orca screen readers, braille display
{: .skills}

## Career

1. *2024 to present*
   **Software developer at Example Ltd.**
   REST APIs with Spring Boot, introduced automated accessibility tests.
2. *2021 to 2024*
   **Apprenticeship as IT specialist for application development, IHK**
   Example Ltd., Musterstadt, Germany.
{: .timeline}

## Contact

I am open to backend positions, remote or in the Musterstadt area.

[Send an email](mailto:erika.muster@example.org){: .btn} [GitHub profile](https://github.com/erika-muster)
```
