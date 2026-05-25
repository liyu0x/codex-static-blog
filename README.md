# Codex Static Blog

A GitHub Pages blog powered by Jekyll and managed with Sveltia CMS.

## Site

- Public site: <https://liyu0x.github.io/codex-static-blog/>
- Admin UI: <https://liyu0x.github.io/codex-static-blog/admin/>

## How it works

- Jekyll reads Markdown posts from `_posts/` and generates static HTML.
- The homepage is `index.md` using `_layouts/home.html`.
- Post pages use `_layouts/post.html`.
- Visual content editing is provided by Sveltia CMS in `admin/`.
- GitHub Pages deploys from the `main` branch root.

## Writing posts manually

Create a Markdown file in `_posts/` with this filename pattern:

```text
YYYY-MM-DD-post-slug.md
```

Example front matter:

```yaml
---
title: "My post title"
description: "Short summary for the homepage."
date: 2026-05-25 12:00:00 +0200
draft: false
---
```

Set `draft: true` to keep a post out of the public homepage.

## Visual editing

Open the admin UI and connect it to GitHub. The CMS edits Markdown files directly in this repository.
