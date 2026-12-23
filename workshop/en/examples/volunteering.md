# Example: profile focusing on volunteering

[Deutsche Fassung](../../de/beispiele/ehrenamt.md)

A profile that shows engagement outside of work. Good for people starting their career, changing careers or applying for a volunteer role. The person is fictional.

## `_config.yml` (excerpt)

```yaml
title: "Samira Muster"
description: "Engagiert für digitale Teilhabe blinder und sehbehinderter Menschen."
lang: de
color_scheme: violett
```

## `en/index.md`

```markdown
---
lang: en
ref: start
menu: "Profile"
nav_order: 1
description: "Committed to digital inclusion of blind and partially sighted people."

tagline: "Digital inclusion"
title: "Samira Muster"
intro: "For many years I have helped blind and partially sighted people use digital services independently. Now I want to move into IT consulting."
link: "Send an email"
link_url: "mailto:samira.muster@example.org"

facts:
  - value: "6 years"
    label: "tech help desk"
  - value: "15"
    label: "visitors per session"
  - value: "2"
    label: "programming mentees"
---

## Volunteering

1. *2020 to present*
   **Tech help desk at the Musterstadt association for the blind**
   Monthly advice on smartphones, screen readers and braille displays.
2. *2023 to present*
   **Mentor in the “Digital dabei” programme**
   Supporting two mentees as they start programming.
{: .timeline}

## What I have learned

- **Explaining** Making technology clear without assuming jargon
- **Troubleshooting** Narrowing down and documenting problems in a structured way
- **Organizing** Planning and running events
{: .skills}

## Skills

- **Screen readers** Windows, macOS, iOS and Android
- **Programming** Basics of HTML and Python
{: .skills}

## Contact

[Send an email](mailto:samira.muster@example.org){: .btn}
```
