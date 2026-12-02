# C-MOOR website (Quarto)

A rebuild of c-moor.org as a [Quarto](https://quarto.org) website — static files,
free hosting, version-controlled with Git. The design follows the FT_Mockup.png
homepage mockup (dark teal + orange, audience-first structure).

## What each file does

| File | What it is |
|---|---|
| `_quarto.yml` | **Site-wide settings**: page titles, the top navigation bar, footer, theme, output folder. If a change should appear on every page, look here first. |
| `_brand.yml` | **Colors and fonts** for the whole site in one place (Quarto's "brand" system). Change a color here and buttons, links, and headings update everywhere. |
| `styles.css` | Custom layout styles for the homepage sections (hero, stat band, cards, chips, panels). Plain CSS you already know. |
| `index.qmd` | The homepage. It is mostly a list of `{{< include partials/... >}}` lines that paste each section in verbatim, plus one live "listing". |
| `partials/*.html` | One HTML file per homepage section (hero, stats, reflections, teach, students, mentor+internships, funders, closing CTA). Edit a section here — each is independent. |
| `teach.qmd`, `students.qmd`, etc. | Regular content pages. Plain Markdown (Quarto-flavored). Headings, lists, tables, links — like an R Markdown doc without code chunks. |
| `reflections/` and `news/` | Folders of small `.qmd` posts. Each has YAML front matter (`title`, `date`, `description`, `categories`). |
| `assets/` | Logo, favicon, and the two placeholder graphics. Swap in real photos here. |

## Everyday workflow

```bash
quarto preview .        # live-reloading preview at http://localhost:4200
# ... edit files, save, browser refreshes automatically ...
quarto render           # build the final site into _site/
```

The content of `_site/` is what gets deployed — nothing else.

## How the "News and opportunities" section works

The homepage section marked `::: {#news-block .news-grid}` is a Quarto
**listing**: it automatically collects every file in `news/`, sorted by date.
To publish a news item you only create a new file:

```
news/2027-02-something.qmd
```

with front matter like:

```yaml
---
title: "Our NSF R25 was funded!"
date: 2027-02-10
description: One sentence shown on the homepage card.
categories: [Opportunity]
---
```

Render, and it appears on the homepage and on `news.qmd`. The Reflections
page works the same way with the `reflections/` folder.

## Things to know (learned the hard way)

- **Quarto's markdown parser is picky about HTML.** That is why homepage
  sections live in `partials/*.html` and are pasted in with
  `{{< include ... >}}` instead of being typed directly into `index.qmd`.
  Inside a `.qmd` file, an HTML block that contains lines indented 4+ spaces
  can get mis-parsed as code. Keep that rule in mind if you add HTML inline.
- `_brand.yml` in this Quarto version uses `typography: {fonts, base, headings}`.
  (The public brand.yml spec says `body`; Quarto validates `base`.)
- `format: html: page-layout: full` gives pages the full width; the homepage
  needs it, content pages don't care.

## Publishing (free, two main options)

Both host the static `_site/` folder — no server, no cost.

1. **GitHub Pages** (recommended):
   - Put this folder in a GitHub repo.
   - In the repo settings, publish from a `gh-pages` branch or GitHub Action
     (`quarto publish` can set this up for you: `quarto publish gh-pages`).
   - Point the existing `c-moor.org` DNS at the Pages URL (GitHub calls this a
     custom domain; add a CNAME record with your DNS provider).
2. **Netlify / Cloudflare Pages**: drag-and-drop the `_site/` folder or
   connect the repo; both have free tiers and handle the custom domain for you.

Because the site is plain static files, reviewers' crawlers and screen readers
see real, fast HTML — a good look during a federal review cycle.

## Placeholders to replace before launch

- `assets/hero-placeholder.svg` and `assets/teach-placeholder.svg` → real photos.
- `assets/logo.svg` → the official C-MOOR logo file (this is a recreation).
- `[bracketed]` text throughout (stats, quote, workshop date, testimonial).
- Forum URL in `_quarto.yml` (currently a TODO pointing at GitHub).
- Footer: currently one line; can be expanded into columns like the mockup.

---

# Publishing and previews (GitHub Actions)

The site publishes itself. Nobody on the team needs to run `quarto render` on
a server or log into a hosting dashboard.

## The normal workflow

1. Create a branch, make your edits (e.g. add a news post), open a **pull
   request**.
2. Within a few minutes, a bot comment appears on the PR with a link to a
   **live preview** of your version of the site:
   `https://c-moor.org/pr-preview/pr-<PR-number>/`
3. Push more commits to the branch and the preview updates itself.
4. When the PR looks good, **merge it**. The live site at `c-moor.org`
   updates automatically a minute or two later, and the preview folder is
   cleaned up.

Previews are unlisted — nothing on the live site links to them — but anyone
who knows the exact URL could still open one. Don't put draft content in a
preview that must stay secret.

## Previewing before you open a PR

The PR preview is for review and sign-off. Before you get that far, use one
of these two faster loops so that only *finished* work ever opens a PR.

### Loop 1 — on your own laptop (same as OTTR books)

1. Install Quarto: <https://quarto.org/docs/get-started> (one download).
2. In the repo folder, run:

   ```bash
   quarto preview .
   ```

3. A browser tab opens at `http://localhost:<port>` (the port prints in the
   terminal — Quarto picks a free one and shows it). Edit any `.qmd` file and
   save: the page refreshes automatically. This watches the whole site, so
   you can navigate normally.

This is read-only live preview — nothing is written back to `_site/`, and
nothing leaves your computer.

### Loop 2 — on Zo (for AI-assisted edits)

When you ask Zo to make changes, Zo edits the copy in your workspace, runs
`quarto render`, and serves the result from a private staging server on your
Zo machine:

**https://cmoor-website-preview-syork.zo.computer**

It is private (requires signing in to your Zo account), it always reflects
the *current working copy* — ahead of `main`, ahead of any PR — and it
updates the moment Zo re-renders. Treat it as "the rough draft": poke it,
request changes freely. Only when it looks right does a branch + PR get
opened, at which point the GitHub preview gives you the final check.

**Suggested rhythm:** iterate on the Zo staging site → when happy, open one
PR containing the whole change → review the GitHub preview → merge. One PR
per *feature*, not per tweak, keeps notification noise down.

### Taming notifications

- Watch level: set **Custom → Issues and Pull Requests** for the repo, or
  unwatch it entirely and rely on @-mentions.
- Each PR comment triggers an email; batched PRs are the main fix (above).
- In Settings → Notifications you can also route GitHub mail to a filtered
  folder so it never lands in your primary inbox.

## The two workflows

Both live in `.github/workflows/`:

- **`publish.yml`** — on every merge to `main`: install Quarto → render →
  deploy `_site/` to the `gh-pages` branch (which GitHub Pages serves).
  Uses `JamesIves/github-pages-deploy-action` with `clean-exclude:
  pr-preview` so that merging never deletes PR previews.
- **`preview.yml`** — on every PR: render and deploy to `pr-preview/pr-N/`,
  comment the link on the PR, and delete the folder when the PR closes.
  Uses `rossjrw/pr-preview-action`, which handles deploy, update, comment,
  and cleanup in one step.

## One-time repository setup checklist

After the repo is created on GitHub:

1. **Settings → Pages → Source: "Deploy from a branch", branch `gh-pages`,
   folder `/ (root)`.** (The branch won't exist until the first successful
   run of `publish.yml` — run it manually via **Actions → Publish site →
   Run workflow** if needed.)
2. **Custom domain:** add `www.c-moor.org` under Settings → Pages → Custom
   domain, and point DNS at GitHub Pages (four A records or a CNAME —
   GitHub's docs show exact values). Keep "Enforce HTTPS" checked once the
   certificate is issued.
3. Both workflows use only the built-in `GITHUB_TOKEN` — no secrets to
   configure.

## If a page runs R code at render time

Everything so far renders without R. If you add a `.qmd` page with R chunks
(```{r} ```) that should execute during rendering, add the two `r-lib`
setup steps listed (commented out) in `publish.yml` and `preview.yml`.
Note `execute: freeze: auto` is already set in `_quarto.yml`: code only
re-runs when its inputs change, keeping builds fast.

## How to add an instructor profile

1. Copy `instructors/katherine-cox.qmd` (the template file) to
   `instructors/first-last.qmd` (lowercase, hyphenated).
2. Save the photo in `instructors/img/first-last.jpg` — square, about
   800 px, renamed for humans.
3. Edit the front matter: `title` (name), `description` (one-line role),
   `image` (path to the photo), `categories` (institutions). Edit the body
   (About, Education, ...).
4. Push the branch and open a pull request — the preview link will appear
   as a comment. Merge when reviewed; the live site updates ~1 min later.

No other files need to change: the Instructors page is a "listing" that
picks up every profile in `instructors/` automatically (same pattern as
news). Each profile page references its own small stylesheet
(`instructors/profile.css`) that hides Quarto's automatic title block,
since the photo header replaces it.
