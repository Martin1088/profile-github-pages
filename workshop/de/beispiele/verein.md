# Beispiel: Webseite für einen Verein oder eine Gruppe

[English version](../../en/examples/club.md)

Die Vorlage eignet sich auch für eine kleine Webseite einer Gruppe, eines Stammtischs oder eines Vereins. Der Verein ist erfunden.

Rechtlicher Hinweis: Auch Vereinsseiten brauchen in Deutschland oft ein Impressum. Informiere dich, was für euch gilt.

Tipp: Lege für den Verein ein eigenes GitHub-Konto oder eine Organisation an, damit mehrere Personen die Seite pflegen können.

## `_config.yml` (Auszug)

```yaml
title: "Code-Treff Musterstadt"
description: "Offener Treff für blinde und sehbehinderte Menschen, die programmieren lernen wollen."
lang: de
color_scheme: gruen
```

## `index.md`

```markdown
---
lang: de
ref: start
menu: "Start"
nav_order: 1

tagline: "Gemeinsam programmieren lernen"
title: "Code-Treff Musterstadt"
intro: "Wir sind eine offene Gruppe von blinden, sehbehinderten und sehenden Menschen. Vorkenntnisse sind nicht nötig. Alle sind willkommen."
button: "Nächster Termin"
button_url: "#termine"
link: "E-Mail schreiben"
link_url: "mailto:code-treff@example.org"
---

## Termine
{: #termine}

- **Jeden ersten Dienstag im Monat** 18 bis 20 Uhr
- **Ort** Begegnungszentrum Musterstadt, Raum 2, barrierefrei erreichbar
{: .skills}

## Was wir machen

- ### Projekte

  Gemeinsam an kleinen Projekten arbeiten, zum Beispiel Kommandozeilenwerkzeugen in Python.

- ### Austausch

  Erfahrungen mit Screenreadern und Entwicklungswerkzeugen teilen.

- ### Workshop-Wochenende

  Einmal im Jahr zwei Tage zu einem Schwerpunktthema.
{: .cards}

## Mitmachen

Komm einfach vorbei. Wenn du vorher Fragen hast, schreib uns.

[E-Mail schreiben](mailto:code-treff@example.org){: .btn} [Impressum](impressum/)
```
