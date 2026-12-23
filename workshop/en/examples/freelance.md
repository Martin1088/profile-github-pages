# Example: profile for freelancers

[Deutsche Fassung](../../de/beispiele/selbststaendigkeit.md)

A profile for self-employed people: what do I offer, what have I done, how can people reach me? The person is fictional.

Legal note: in Germany and some other countries, business websites must have a legal notice (“Impressum”) with name and postal address, for example as a separate page. How to add more pages is explained in [Customize the design](../customize-design.md). Find out what applies to you.

## `_config.yml` (excerpt)

```yaml
title: "Jonas Beispiel"
description: "Freiberuflicher Webentwickler für barrierefreie Webseiten und Prüfungen nach WCAG."
lang: de
color_scheme: graphit
```

## `en/index.md`

```markdown
---
lang: en
ref: start
menu: "Home"
nav_order: 1
description: "Freelance web developer for accessible websites and WCAG audits."

tagline: "Accessible web development"
title: "Jonas Beispiel"
intro: "I build and audit accessible websites. As a blind developer, I test every site myself with a screen reader and braille display."
button: "Book a first call"
button_url: "mailto:kontakt@example.org"
link: "See references"
link_url: "#references"

facts:
  - value: "40+"
    label: "websites audited"
  - value: "WCAG 2.2"
    label: "audit standard"
  - value: "30 min"
    label: "free first call"
---

## Services

- ### WCAG audits

  I audit existing websites against the Web Content Accessibility Guidelines and write a clear report with suggested fixes.

- ### Development

  New accessible websites with static site generators: fast, secure and easy to maintain.

- ### Training

  Workshops for development teams: testing with a screen reader, from the basics to daily practice.
{: .cards}

## References
{: #references}

1. *2025*
   **Accessibility audit for an online shop**
   40 pages, report with 120 findings, support up to the re-audit.
2. *2024*
   **Website for a counselling centre**
   New site with a clear heading structure and plain language.
{: .timeline}

## How I work

I work remotely and charge a daily rate or a fixed price. A first 30-minute call is free.

[Send an email](mailto:kontakt@example.org){: .btn} [Legal notice](../impressum/)
```
