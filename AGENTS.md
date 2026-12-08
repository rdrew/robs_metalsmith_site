# AGENTS.md — Rob's Metalsmith Site

## Commands
| Task | Command |
|------|---------|
| Install | `npm install` |
| Build | `npm run build` → outputs to `build/` |
| Dev (live reload) | `npm run dev` → BrowserSync at `http://localhost:3000` |
| Preview build | `npm run serve` → static server at `http://localhost:8080` |
| Lint | `npx eslint .` (no config; uses defaults) |

## Architecture
- **Static site generator**: Metalsmith (ESM, Node 20)
- **Templating**: Handlebars (`layouts/`, `partials/`)
- **Content**: Markdown in `src/` with YAML front matter
- **Styling**: tufte-css + small additions in `src/css/site.css`
- **Deploy target**: Cloudflare Pages (see `wrangler.jsonc` → `build/`)

## Key Files
- `metalsmith.js` — build pipeline, site metadata, custom plugins
- `lib/tufte-notes.js` — custom Markdown plugin for `{{sn:}}` (sidenote) and `{{mn:}}` (margin note)
- `layouts/page.hbs` — default page layout
- `layouts/posts.hbs` — posts index layout

## Content Conventions
Front matter for posts:
```yaml
---
title: My post
subtitle: Optional
date: 2026-11-12
layout: page.hbs
---
```
Special syntax (processed by `tufte-notes.js`):
- `{{sn: text}}` → numbered sidenote
- `{{mn: text}}` → margin note
- Raw HTML allowed (`<figure>`, `<div class="fullwidth">`, etc.)

## Gotchas
- `build/` is gitignored and wiped on every build (`.clean(true)`)
- tufte-css fonts (`et-book/`) are copied from `node_modules` post-build because they're referenced relatively
- `site.base` in `metalsmith.js:27` must be set if hosting under a subfolder (e.g., `/mysite`)
- No test suite; lint is the only verification
- ESM only (`"type": "module"` in package.json)