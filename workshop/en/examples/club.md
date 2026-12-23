# Example: website for a club or group

[Deutsche Fassung](../../de/beispiele/verein.md)

The template also works for a small website for a group, meetup or club. The club is fictional.

Legal note: in Germany, club websites often need a legal notice (“Impressum”) too. Find out what applies to you.

Tip: create a separate GitHub account or organization for the club, so several people can maintain the site.

## `_config.yml` (excerpt)

```yaml
title: "Code-Treff Musterstadt"
description: "Offener Treff für blinde und sehbehinderte Menschen, die programmieren lernen wollen."
lang: de
color_scheme: gruen
```

## `en/index.md`

```markdown
---
lang: en
ref: start
menu: "Home"
nav_order: 1
description: "Open meetup for blind and partially sighted people who want to learn programming."

tagline: "Learning to code together"
title: "Code-Treff Musterstadt"
intro: "We are an open group of blind, partially sighted and sighted people. No previous knowledge needed. Everyone is welcome."
button: "Next meeting"
button_url: "#meetings"
link: "Send an email"
link_url: "mailto:code-treff@example.org"
---

## Meetings
{: #meetings}

- **First Tuesday of every month** 6 to 8 pm
- **Venue** Musterstadt community centre, room 2, step-free access
{: .skills}

## What we do

- ### Projects

  Working together on small projects, for example command line tools in Python.

- ### Sharing

  Exchanging experience with screen readers and development tools.

- ### Workshop weekend

  Two days on a focus topic once a year.
{: .cards}

## Join us

Just drop by. If you have questions beforehand, write to us.

[Send an email](mailto:code-treff@example.org){: .btn} [Legal notice](../impressum/)
```
