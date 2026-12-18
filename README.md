# Personal site

A minimal Jekyll blog, built and hosted by GitHub Pages.

## Writing a post
Add a Markdown file to `_posts/` named `YYYY-MM-DD-some-title.md`:

```markdown
---
title: Some title
description: One-line summary (used for link previews).
---

Your text here.
```

Commit and push; GitHub Pages rebuilds the site in a minute or so.

## Editing the site
- Name, tagline and footer links: `_config.yml`
- About page: `about.md`
- Design: `assets/css/style.css` (colors are variables at the top)

## Previewing locally (optional)
```sh
bundle install
bundle exec jekyll serve
```
Then open http://localhost:4000.
