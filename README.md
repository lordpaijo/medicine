<p align="center">
  <img src="https://github.com/lordpaijo/medicine/blob/master/logo.png" alt="Medicine Logo" width="200"/>
</p>
<h1 align="center">Medicine</h1>
<div align="center">

![C/C++](https://img.shields.io/badge/Language-C-blue)
[![GitHub stars](https://img.shields.io/github/stars/lordpaijo/medicine)](https://github.com/lordpaijo/medicine/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/lordpaijo/medicine)](https://github.com/lordpaijo/medicine/issues)
[![GitHub forks](https://img.shields.io/github/forks/lordpaijo/medicine)](https://github.com/lordpaijo/medicine/network/members)
[![GitHub commits](https://img.shields.io/github/commit-activity/m/lordpaijo/medicine)](https://github.com/lordpaijo/medicine/commits/main)
[![MIT License](https://img.shields.io/github/license/lordpaijo/medicine)](https://github.com/lordpaijo/medicine/blob/main/LICENSE)

</div>

## What is Medicine?

Medicine (from "MD-C-ine", haha) is a tiny HTTP server in C that renders Markdown as HTML.

Build:

```bash
make
```

Run:

```bash1
medicine [-p port] [-b bind-address] [docroot]
medicine -p 8080 ./site
```

### What it does:

- `*.md` / `*.markdown` files are rendered to HTML with a built-in stylesheet (add `?raw` to the URL to see the Markdown source instead)
- everything else (`.html`, `.css`, `.js`, images, ...) is served as-is
- directories serve `index.md`, `README.md` or `index.html`, or a file listing
- `/foo` falls back to `/foo.md` or `/foo.html`
- if `docroot` contains a `style.css` it is loaded after the built-in CSS, so you can restyle rendered pages without touching the code

### Markdown supported:

- headings, paragraphs, **bold**, _italic_, ~~strike~~,
- `code`, fenced code blocks, links, images (and image links, e.g. badges),
- LaTeX math: `$inline$`, `$$display$$` and ` ```math ` fences, typeset by KaTeX
  (loaded from jsDelivr; for offline use, put KaTeX's `dist` folder at `docroot/katex`).
  Write `\$` for a literal dollar sign

### What can you do with it?

- write simple websites (blogs, news, comics, etc)
- write online digital books.

---

**One forked process per connection, GET/HEAD only, no TLS, no keep-alive.**
**Hobby project: don't put it on the open internet.**
