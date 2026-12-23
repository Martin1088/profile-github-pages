# Hands-on exercise: your own GitHub Page as a personal profile

[Deutsche Fassung](../de/uebung.md)

Part of unit 2 “Software development – opportunities through AI” in the workshop “Modern software development and cloud engineering – blind in the terminal” (SightCity 2027).

## What is this about?

You create your own public website with your profile, in German and in English. The site is hosted for free on GitHub Pages. You only write text in Markdown files, and GitHub turns them into an accessible website automatically. You can put the link in job applications, your email signature or your CV.

The exercise has two parts:

- Basic, about 15 minutes, during the workshop.
- Bonus, to continue at home.

Every step has two ways. Pick one:

- Way A: in the terminal with `git` and the GitHub command line tool `gh`.
- Way B: in the browser on github.com.

## Preparation

For both ways:

- A free account on github.com.
- Your GitHub username. This guide writes `USERNAME` for it.

Additionally for way A:

- `git` and `gh` are installed. Check with `git --version` and `gh --version`.
- A text editor that works well with your screen reader, for example `nano`, `vim`, Notepad++ or Visual Studio Code.

## Glossary

- Repository: a project folder on GitHub, with all files and their history.
- Template: a starting point. You create your own repository from it with a copy of all files.
- GitHub Pages: the service that turns a repository into a website.
- Markdown: a simple way of writing text. `## Skills` becomes a level 2 heading, `- Java` becomes a list item.
- Commit: a saved snapshot with a short description.
- Push: upload commits from your computer to GitHub.

## Files in the template

- `_config.yml`: your name, one sentence about you, language and color scheme.
- `index.md`: your profile in German. This is the home page.
- `en/index.md`: your profile in English.
- `_layouts`, `_data` and `assets`: layout and design. You do not need to change anything here for the exercise.
- `workshop/`: this guide. The folder is not published on the website.

This is how a profile page is built:

- At the top a colored bar with your name and a menu. The menu also has the link to the other language. It is marked with the correct language so your screen reader pronounces it properly.
- Below it the header area with a tagline, your name as level 1 heading, a short intro, a button and optionally some key facts.
- Then your sections, for example About me, projects as cards, skills, career as a timeline and contact.

The file `en/index.md` has two parts:

- At the top, between two lines with `---`, the front matter. It holds short settings in the form `name: "value"`, for example `title: "Erika Muster"`. The header area of the page is built from it.
- Below it normal Markdown text for the sections.

## English only

If you want an English site without a German version, do this once after step 1:

```bash
git mv -f en/index.md index.md
sed -i 's/^lang: de$/lang: en/' _config.yml
```

In the browser: copy the content of `en/index.md` into `index.md`, delete `en/index.md`, and in `_config.yml` change `lang: de` to `lang: en`.

In the steps below, read `index.md` as your English page from then on.

## The name of your repository

Name your repository `USERNAME.github.io`, for example `erika-muster.github.io`. Your site is then available directly at `https://USERNAME.github.io`.

Each user can only have one such repository. If you already have one, choose another name, for example `profile`. The site is then at `https://USERNAME.github.io/profile`.

---

## Basic (about 15 minutes)

### Step 1: Create your own repository from the template (3 minutes)

#### Way A: terminal

Log in once, if you have not done so yet. The command shows a code and opens the browser, where you enter the code:

```bash
gh auth login --hostname github.com --git-protocol https --web
```

Set your name and email for commits once:

```bash
git config --global user.name "First Last"
git config --global user.email "your-address@example.org"
```

Tip: under Settings, Emails, GitHub offers an anonymous “noreply” address. Use it here if your real address should not appear in commits.

Store your username in a variable and create the repository from the template:

```bash
GH_USER=$(gh api user --jq .login)
echo "$GH_USER"
gh repo create "$GH_USER.github.io" --public --template Martin1088/profile-github-pages --clone
cd "$GH_USER.github.io"
```

Check that everything is there:

```bash
ls
```

Among others you should hear `index.md`, `en` and `_config.yml`.

#### Way B: browser

1. Open `https://github.com/Martin1088/profile-github-pages`.
2. Find the button “Use this template”. It opens a menu. Choose “Create a new repository”.
3. In the form, enter `USERNAME.github.io` as “Repository name”.
4. Choose “Public”. With a free account, GitHub Pages is only available for public repositories.
5. Activate the button “Create repository”.

Screen reader tip: on GitHub pages, heading navigation (H key) and button navigation (B key) take you quickly to the important areas.

### Step 2: Customize your profile (7 minutes)

Everything you should change starts with the word `TODO`. For the basic part, it is enough to change these things:

- In `_config.yml`: `title` (your name), `description` and `github_username`. If you like, choose a color at `color_scheme`: `petrol`, `blau` (blue), `gruen` (green), `violett` (violet) or `graphit` (graphite).
- In the front matter of `index.md`: `tagline` (your field), `title` (your name), `intro` (one or two sentences about you) and your email address at `link_url`.
- The key facts under `facts`: adapt them or delete all lines from `facts:` to the last `label` line.
- Below that, the sections “Über mich” (about me) and “Kenntnisse” (skills).

Important in the front matter: keep the quotes around the values and only change the text between them. The lines under `facts` start with spaces. This indentation must stay.

You will edit the English page `en/index.md` in the bonus part. If you do not want an English page, delete the folder `en`. The language link in the menu then disappears by itself.

You may delete or rename sections you do not need. Every `TODO` left over will be visible on the website.

#### Way A: terminal

List all `TODO` places with line numbers:

```bash
grep -n TODO _config.yml index.md
```

Open the files in your editor, for example:

```bash
nano _config.yml
nano index.md
```

In `nano`, save with Ctrl+O and Enter and quit with Ctrl+X.

Count how many `TODO` are left:

```bash
grep -c TODO index.md
```

#### Way B: browser

1. In your new repository, open the file `_config.yml` from the file list.
2. Activate the button “Edit this file”. Alternatively press the E key on the file page.
3. Change the text in the editor field. With NVDA or JAWS, switch to focus mode for this.
4. Activate the button “Commit changes…”. In the dialog you can enter a short description, for example “Add my name”. Confirm with “Commit changes”.
5. Repeat this for `index.md`.

### Step 3: Publish (3 minutes)

#### Way A: terminal

Save and upload your changes:

```bash
git add -A
git commit -m "Customize profile"
git push
```

Turn on GitHub Pages:

```bash
gh api -X POST "repos/$GH_USER/$GH_USER.github.io/pages" -f "source[branch]=main" -f "source[path]=/"
```

If the answer says the site already exists (“already exists” or status 409), Pages is already active. That is fine.

#### Way B: browser

Your changes were already saved with the commit in step 2. Now turn on Pages:

1. Open the tab “Settings” in your repository.
2. Choose “Pages” in the side navigation.
3. Under “Build and deployment”, set “Source” to “Deploy from a branch”.
4. Set “Branch” to `main` and folder `/ (root)`. Activate “Save”.

### Step 4: Check the result (2 minutes)

Building the site usually takes one to two minutes.

#### Way A: terminal

```bash
gh api "repos/$GH_USER/$GH_USER.github.io/pages/builds/latest" --jq .status
```

As soon as it says `built`, the site is online. Show the address:

```bash
gh api "repos/$GH_USER/$GH_USER.github.io/pages" --jq .html_url
```

#### Way B: browser

Reload the page “Settings, Pages”. At the top it now says “Your site is live at” with the link to your site.

#### Both ways

Open your site in the browser and listen to it with your screen reader:

- Does the screen reader use the right language?
- Is your name the level 1 heading?
- Can you jump from section to section with the H key?
- Can you find the navigation, main content and footer regions with the D key (NVDA)?
- Is the menu item for the other language pronounced in that language?

Done! You have your own website.

---

## Bonus (to continue at home)

The bonus tasks are independent. Pick what interests you.

### Bonus 1: Complete your profile

Fill in the remaining sections: projects, career, contact. Then check with `grep -n TODO index.md` that no placeholders are left.

Your own sections are very welcome, for example “Languages”, “Volunteering” or “Further training”. Keep the heading order: level 2 (`##`) for sections, level 3 (`###`) for entries inside them. Do not skip a level.

### Bonus 2: English version

Fill in `en/index.md`. The file also has a `description`: one sentence about you in English for search engines and the page footer.

```bash
grep -n TODO en/index.md
```

Keep both versions in sync. When you change something later, change it in both files.

### Bonus 3: Improve or translate texts with AI

AI tools help turn bullet points into readable sentences or translate the German version into English. Example prompt:

> Turn these bullet points into a short, factual paragraph for my profile. At most three sentences, no exaggeration, first person: …

Important:

- Do not enter private data into online services you do not know. A local AI on your own computer is the safe choice. The project “accessible-job-manager” from unit 2 shows how.
- Read every suggestion yourself. The AI does not know you and sometimes makes things up. You must be able to stand behind everything on the page in a conversation.

### Bonus 4: Customize the design

Choose a color scheme, use building blocks like cards, timeline and key facts, add more pages with their own menu item: see [Customize the design](customize-design.md).

### Bonus 5: Check accessibility

Go through the [accessibility checklist](accessibility-checklist.md).

You can also check your site automatically. This needs Node.js:

```bash
npx pa11y "https://USERNAME.github.io"
npx pa11y "https://USERNAME.github.io/en/"
```

The tool prints any problems it finds as text in the terminal. Automatic checks only find some problems, though. Your own test with a screen reader remains important.

### Bonus 6: Link your CV as a file

Put your CV as an accessible PDF into the repository, for example as `cv.pdf`, and link it in `en/index.md`, for example as a button in the contact section:

```markdown
[CV as PDF (120 KB)](../cv.pdf){: .btn}
```

Mention format and size in the link text, so everyone knows what to expect. Mind your privacy: remove phone number, home address and date of birth from the public version.

### Bonus 7: Profile README on GitHub

GitHub shows your own introduction on your profile page `https://github.com/USERNAME` if you create a repository named exactly like your username with a `README.md` in it. Link your new GitHub Page there:

```bash
gh repo create "$GH_USER" --public --add-readme --clone
```

---

## Not only for job applications: example profiles

The template works for many purposes. The folder [examples](examples/) contains completely filled-in profiles to look at and reuse:

- [Job application](examples/job-application.md): profile for a job search. This is also the solution to this exercise.
- [Freelance](examples/freelance.md): services, references and contact for self-employed people.
- [Volunteering](examples/volunteering.md): engagement and experience outside of work.
- [Club](examples/club.md): small website for a group or club.

The examples are optional. Copy the content into your `en/index.md` and adapt it. The German versions are in [workshop/de/beispiele](../de/beispiele/).

## Common problems

- The site shows “404”: wait two minutes and reload. Check in step 3 that Pages is turned on and the branch `main` is selected.
- The site has no design, just plain text: check that the folders `_layouts` and `assets` are still there.
- The build fails (status `errored`) or the header area is empty: usually the front matter of a page or `_config.yml` has an error. Values must be in quotes, for example `title: "Profile: Erika Muster"`. Indent with spaces only, never with tabs. Both `---` lines must stay.
- The language link is missing from the menu: both language versions need the same `ref` value in their front matter, for example `ref: start`.
- Your heading appears twice: do not write a heading with a single `#` in the text. The level 1 heading comes from `title`.
- `git push` is rejected: you probably also changed something in the browser. Get those changes first with `git pull`, then push again.
- `gh` says you are not logged in: repeat `gh auth login` from step 1.
