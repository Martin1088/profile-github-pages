# Beispiel: Profil für die Selbstständigkeit

[English version](../../en/examples/freelance.md)

Ein Profil für Freiberufliche: Was biete ich an, was habe ich schon gemacht, wie erreicht man mich? Die Person ist erfunden.

Rechtlicher Hinweis: Für geschäftliche Webseiten gilt in Deutschland die Impressumspflicht. Dann gehören Name und eine ladungsfähige Anschrift auf die Seite, zum Beispiel als eigene Seite `impressum.md`. Wie du weitere Seiten anlegst, steht in [Design anpassen](../design-anpassen.md). Informiere dich, was für dich gilt.

## `_config.yml` (Auszug)

```yaml
title: "Jonas Beispiel"
description: "Freiberuflicher Webentwickler für barrierefreie Webseiten und Prüfungen nach WCAG."
lang: de
color_scheme: graphit
```

## `index.md`

```markdown
---
lang: de
ref: start
menu: "Start"
nav_order: 1

tagline: "Barrierefreie Webentwicklung"
title: "Jonas Beispiel"
intro: "Ich entwickle und prüfe barrierefreie Webseiten. Als blinder Entwickler teste ich jede Seite selbst mit Screenreader und Braillezeile."
button: "Erstgespräch vereinbaren"
button_url: "mailto:kontakt@example.org"
link: "Referenzen ansehen"
link_url: "#referenzen"

facts:
  - value: "40+"
    label: "geprüfte Webseiten"
  - value: "WCAG 2.2"
    label: "Prüfgrundlage"
  - value: "30 Min."
    label: "kostenloses Erstgespräch"
---

## Angebot

- ### Prüfung nach WCAG

  Ich prüfe bestehende Webseiten nach den Web Content Accessibility Guidelines und schreibe einen verständlichen Bericht mit Lösungsvorschlägen.

- ### Entwicklung

  Neue, barrierefreie Webseiten mit statischen Seitengeneratoren: schnell, sicher und leicht zu pflegen.

- ### Schulung

  Workshops für Entwicklungsteams: Testen mit dem Screenreader, von den Grundlagen bis zum Alltag.
{: .cards}

## Referenzen
{: #referenzen}

1. *2025*
   **Barrierefreiheitsprüfung für einen Onlineshop**
   40 Seiten, Bericht mit 120 Befunden, Begleitung bis zur erneuten Prüfung.
2. *2024*
   **Webseite für eine Beratungsstelle**
   Neue Seite mit klarer Überschriftenstruktur und Leichter Sprache.
{: .timeline}

## Arbeitsweise

Ich arbeite remote und rechne nach Tagessatz oder Festpreis ab. Ein erstes Gespräch von 30 Minuten ist kostenlos.

[E-Mail schreiben](mailto:kontakt@example.org){: .btn} [Impressum](impressum/)
```
