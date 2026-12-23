# Checklist: an accessible profile on GitHub Pages

[Deutsche Fassung](../de/checkliste-barrierefreiheit.md)

Go through the items in order. You can check most of them directly in `index.md`, `en/index.md` and `_config.yml`, some on the finished website with your screen reader.

## Language

- [ ] `_config.yml` contains the main language, for example `lang: de`. This makes the screen reader choose the right voice.
- [ ] The English page `en/index.md` has `lang: en` in its front matter.
- [ ] Both language versions have the same `ref` value. Then the language link appears in the menu, correctly marked up.
- [ ] Single paragraphs in another language are marked up, for example `<p lang="de">Ich bin Softwareentwicklerin.</p>`.
- [ ] Both language versions have the same content and are up to date.

## Headings

- [ ] Every page has exactly one level 1 heading. It comes from `title` in the front matter, so the text contains no line with a single `# `.
- [ ] Sections are level 2 (`##`), entries inside them level 3 (`###`).
- [ ] No level is skipped, so no `####` directly after `##`.
- [ ] Headings are short and say what follows. Test: open the list of headings in your screen reader, for example with NVDA+F7. Can you understand the page from this list alone?

## Links

- [ ] Every link text says where it leads. So `[My project on GitHub](…)`, not `[here](…)` and not the bare address.
- [ ] Links to files mention format and size, for example “CV as PDF (120 KB)”.
- [ ] Email links are recognizable as such, for example “Email: name@example.org”.

## Lists and tables

- [ ] Lists are real lists with `- ` at the start of the line.
- [ ] No tables for layout. Tables only for real tabular data, and then with a header row.

## Images

- [ ] Every image has alternative text: `![Portrait photo of Erika Muster](photo.jpg)`.
- [ ] Purely decorative images have empty alternative text: `![](line.png)`.
- [ ] No text in images. Important information is always real text on the page.

## Text

- [ ] Short sentences, clear words, abbreviations spelled out the first time.
- [ ] No emphasis by color or capital letters alone. Use `**bold**` sparingly for emphasis.
- [ ] No emojis as bullet points or instead of words. Screen readers read every emoji by its name.

## Design

- [ ] The included color schemes are checked. If you added your own colors in `assets/css/style.css`: contrast between text and background at least 4.5 to 1. More in [Customize the design](customize-design.md).
- [ ] Buttons (`{: .btn}`) have a text that says what happens, for example “Send an email” instead of “Click here”.
- [ ] Zoom the page to 200 percent (Ctrl and plus). Everything stays readable without horizontal scrolling.

## Privacy

- [ ] No phone number, no home address, no date of birth.
- [ ] Only an email address that may be public.
- [ ] Remember: deleted content stays visible in the repository history.

## Final test

- [ ] Let your screen reader read each language version completely from top to bottom.
- [ ] Go through the page with the Tab key. Every link is reachable and understandable.
- [ ] Optional: automatic check with `npx pa11y "https://USERNAME.github.io"`.
