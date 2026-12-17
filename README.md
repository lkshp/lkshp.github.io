# Personal site (Hugo + GitHub Pages)

Markdown in, website out. Push to `main` and GitHub builds and publishes it.

## Run it locally

Install Hugo (the "extended" edition, version 0.146 or newer; CI uses 0.167.0, so match that if you can): https://gohugo.io/installation/. Node is **not** needed.

```
hugo server
```

Open http://localhost:1313. It reloads when you save. A broken math formula shows up here as an error naming the page.

## How the tabs work

The header shows one row of tabs: every top-level folder under `content/` that has an `_index.md`, plus top-level pages like `about.md`. Order comes from `weight:` in the front matter; the label comes from `linkTitle:` (or `title:` if there's none).

- **Writings is one flat list of posts**, newest first, 30 per page. Each post shows its title and subtitle, nothing else. There are no categories or sub-tabs. Put posts directly in `content/writings/` (a post filed in a subfolder still shows up in the same list).
- **Things I like is a single page**, `content/things-i-like.md`. Each `##` heading in it is a section (Music, Books, ...), with an underline; `###` headings (At IITM, Near my place, Chennai) sit inside Places.
- **Projects** lists its sub-sections (BT study drive, Maths Notes, ...) on its own page; they are not header tabs.
- A section page like Projects shows its own text (whatever you write in its `_index.md`), then its sub-sections, then its pages, newest first.
- New tab: make a folder with an `_index.md` (or a single `.md` file) with a `title:` and `weight:`. Nothing else to edit.
- Headings: `#` and `##` get a line underneath; `###` and below are plain bold.

## Adding a post

```
hugo new writings/my-post.md
```

creates `content/writings/my-post.md` with this front matter ready to fill in:

```
---
title: "My post"
subtitle: "One line that tells the reader what it's about"
date: 2026-10-15
---
```

The list shows only title and subtitle. `date` decides the order (newest first) and is shown on the post's own page. Leave `subtitle` out and only the title shows. `toc: true` adds a table of contents to a post.

Or just copy a `.md` file in.

## Images, video, math, code

- **Image used by one page:** make that page a folder (`my-post/index.md`) and put `pic.png` next to it; write `![alt](pic.png)`. VS Code's preview shows it too.
- **Image used in many pages:** put it in `static/images/` and write `![alt](/images/pic.png)`.
- **Compress images before committing.** Git keeps every version forever.
- **YouTube:** `{{< youtube VIDEO_ID >}}`. Other embeds: paste the raw `<iframe>` into the markdown.
- **Math:** `$inline$` and `$$display$$`. Rendered at build time with KaTeX. For a literal dollar sign write `\$`.
- **Code:** normal fenced blocks with a language name; light and dark colours are included.

## Deploy

1. Create a **public** repo named exactly `YOUR-USERNAME.github.io`.
2. In this folder: `git init -b main`, `git add .`, `git commit -m "first commit"`, `git remote add origin git@github.com:YOUR-USERNAME/YOUR-USERNAME.github.io.git`, `git push -u origin main`.
3. On GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions.** If the first run already failed because this wasn't set, re-run it from the Actions tab.
4. After about a minute the site is at `https://YOUR-USERNAME.github.io`.

You never edit `baseURL`; the workflow supplies the real address.

## Replace before publishing

- `hugo.toml`: `title` and `author`
- `content/_index.md`, `content/about.md`, `content/links.md`, `content/things-i-like.md`
- Delete `content/writings/feature-demo/` (the demo post)

## Things that will bite you

- **The repo is public, history included.** `draft: true` only hides a page from the site; the file is still readable on GitHub. Keep unfinished work outside the repo (or in `drafts/`, which `.gitignore` excludes).
- **A math typo fails the build, and so the deploy.** Previewing with `hugo server` first catches it.
- **Future-dated pages are not published** until their date. The site doesn't rebuild by itself on that date; the next push does. Date-only dates are read as India time (`timeZone` in `hugo.toml`).
- **External requests:** the KaTeX stylesheet (jsDelivr, math pages only) and YouTube embeds. Nothing else.
- **Email on the Links page is public** and will be scraped for spam.
