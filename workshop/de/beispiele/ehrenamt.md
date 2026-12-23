# Beispiel: Profil mit Schwerpunkt Ehrenamt

[English version](../../en/examples/volunteering.md)

Ein Profil, das Engagement außerhalb des Berufs zeigt. Gut geeignet für Menschen am Berufsanfang, beim Quereinstieg oder für eine Bewerbung um ein Ehrenamt. Die Person ist erfunden.

## `_config.yml` (Auszug)

```yaml
title: "Samira Muster"
description: "Engagiert für digitale Teilhabe blinder und sehbehinderter Menschen."
lang: de
color_scheme: violett
```

## `index.md`

```markdown
---
lang: de
ref: start
menu: "Profil"
nav_order: 1

tagline: "Digitale Teilhabe"
title: "Samira Muster"
intro: "Seit vielen Jahren helfe ich blinden und sehbehinderten Menschen, digitale Angebote selbstständig zu nutzen. Jetzt möchte ich in die IT-Beratung wechseln."
link: "E-Mail schreiben"
link_url: "mailto:samira.muster@example.org"

facts:
  - value: "6 Jahre"
    label: "Technik-Sprechstunde"
  - value: "15"
    label: "Ratsuchende pro Termin"
  - value: "2"
    label: "Mentees in der Programmierung"
---

## Ehrenamt

1. *2020 bis heute*
   **Technik-Sprechstunde im Blindenverein Musterstadt**
   Monatliche Beratung zu Smartphone, Screenreader und Braillezeile.
2. *2023 bis heute*
   **Mentorin im Programm „Digital dabei“**
   Begleitung von zwei Mentees beim Einstieg in die Programmierung.
{: .timeline}

## Was ich dabei gelernt habe

- **Erklären** Technik verständlich vermitteln, ohne Fachbegriffe vorauszusetzen
- **Fehlersuche** Probleme strukturiert eingrenzen und dokumentieren
- **Organisation** Veranstaltungen planen und durchführen
{: .skills}

## Kenntnisse

- **Screenreader** Windows, macOS, iOS und Android
- **Programmierung** Grundlagen in HTML und Python
{: .skills}

## Kontakt

[E-Mail schreiben](mailto:samira.muster@example.org){: .btn}
```
