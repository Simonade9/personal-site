# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start dev server at http://localhost:4321
npm run build     # Build for production (outputs to dist/)
npm run preview   # Preview the production build locally
```

## What This Site Is

A personal LinkTree-style landing page for Qingyi Wang. It links out to four separate external sites:
- Photography site (URL TBD)
- Personal blog (URL TBD)
- GitHub: https://github.com/qingyiwang
- PM portfolio (URL TBD)

The site is intentionally a single page — all content lives in `src/pages/index.astro`. There is no routing, no components directory, and no backend.

## Architecture

Everything is in `src/pages/index.astro`. The page has two sections:

1. **Frontmatter** (between `---` fences) — a `links` array that drives all the link cards. To add, remove, or update a link, edit this array only. Each entry has `label`, `href`, `description`, and `icon`.

2. **Template + styles** — the HTML and scoped CSS are written inline in the same file. The design uses a dark theme (`#0f0f13` background, `#7c3aed` purple accent).

External links (`href` starting with `http`) open in a new tab automatically. Placeholder links use `"#"` until the external sites exist.

## Styling Conventions

- All styles are written inline in the `.astro` file using a `<style>` block — no external CSS files or frameworks
- Color palette: background `#0f0f13`, surface `#16161f`, border `#2a2a35`, accent `#7c3aed` / `#a78bfa`
- No JavaScript — the site is fully static
