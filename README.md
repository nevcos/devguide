# Dev Guide

Working rules for AI agents and humans: https://devguide.fcosta.dev/ (Markdown: https://devguide.fcosta.dev/index.md)

- `_includes/*.md`: one file per section. `_includes/guide.md` sets their order.
- `index.md`: the HTML page, with a table of contents.
- `markdown.txt`: the same content as plain Markdown, served at `/index.md`.
- `llms.txt`: points AI tools to `/index.md` (llmstxt.org format).
- `_layouts/default.html`: the page shell and styles.
- `CHANGES.md`: review notes. Not on the site.
