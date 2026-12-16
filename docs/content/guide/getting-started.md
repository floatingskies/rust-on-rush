---
title: "Getting started"
order: 1
summary: "Install Rust on Rush, create a site and preview it in three commands."
---

Rust on Rush turns Markdown files and small HTML templates into a static site made
of plain HTML, CSS and JavaScript. There is no database and no server to keep
running.

## 1. Install the command

Rust 1.75 or newer is required to build the CLI.

```bash
cargo install rust-on-rush
# or from a clone of this repository:
cargo install --path .
```

The `rush` binary is now in `~/.cargo/bin`. After installing, the CLI has no
runtime dependencies.

## 2. Create a site

```bash
rush init my-site
cd my-site
rush serve
```

Open <http://127.0.0.1:4000>. The starter site already has a home page, an
about page, a posts collection and a theme that works on phones and in dark
mode.

## 3. Write your first post

Create `content/posts/my-first-post.md`:

```markdown
---
title: "My first post"
date: "2026-02-01"
tags: [notes]
summary: "One line for lists and feeds."
---

Your text here. Markdown works: **bold**, lists, links and code.
```

The file name becomes the address: `/posts/my-first-post`. Reload the preview
to see it.

## 4. Publish

```bash
rush build
```

The site is written into `dist/`. Upload that folder to any static host, or
use the GitHub Pages workflow that comes with the starter site.

## Next pages

- [Project layout](../project-layout/) shows where each file lives.
- [Commands](../commands/) lists every command and flag.
- [Templates](../templates/) explains the variables you can use.
