# AI Coding Agent Instructions - bsnlandaman.github.io

## Project Overview

This is a **GitHub Pages personal portfolio site** (`bsnlandaman.github.io`). The repository serves as both the source and deployment target for a static landing page hosted on GitHub Pages.

- **Type**: Static HTML site (single page)
- **Deployment**: GitHub Pages (automatic via main branch)
- **Framework**: None (vanilla HTML + inline CSS)
- **Current Status**: "Under Maintenance" placeholder page

## Architecture & File Structure

### Core Files

- **`index.html`** — The only page. Contains:
  - Complete HTML structure with semantic markup
  - Inline CSS with CSS variables for theming (dark mode, accent colors)
  - Responsive design (mobile breakpoint at 520px)
  - Metadata and Open Graph support
  - Hardcoded date in `<span id="updated">` element (currently `2025-12-05`)

### Important Patterns

1. **CSS Variables** — Color scheme uses `:root` variables (`--bg-1`, `--bg-2`, `--accent`, `--muted`, `--text`). All styling references these for consistency.

2. **Responsive Design** — Mobile-first approach with single `@media (max-width:520px)` breakpoint for smaller screens.

3. **Semantic HTML** — Uses proper elements: `<main role="main">`, `<article>`, heading hierarchy. Accessibility is a consideration.

4. **Inline Styling** — No separate CSS file. Keep all styles in `<style>` tag within `<head>`.

## Development Workflow

### Editing & Testing

- **Local testing**: Open `index.html` directly in a browser (file:// protocol works).
- **No build step** — Edit HTML directly and refresh browser to see changes.
- **Git workflow**: Push changes to `main` branch → GitHub Pages auto-deploys within seconds.

### Manual Date Updates

The "Last updated" date in the footer (`<span id="updated">`) must be manually updated when making significant changes. Currently shows `2025-12-05`. Use YYYY-MM-DD format.

## Common Modification Patterns

### Updating Status Badge

Located in: `<div>` with `<span class="status">Under Maintenance</span>`

- Change the status text and color by modifying `.status` CSS class if needed.

### Adding Content

- Maintain structure: wrap new content in `.card` > `<article>` for styling consistency.
- Reference CSS variables for colors and sizing.
- Test at mobile viewport (≤520px) to ensure responsive layout.

### Styling Changes

- Update `.card`, `.wrap`, `h1`, `p.lead`, `.status`, `.footer`, `.meta` classes as needed.
- Remember to adjust both color values and spacing in tandem.
- Test gradient background rendering across browsers.

## External Integrations

- **GitHub link** in metadata points to `https://github.com/bsnlandaman`
- No API calls, no external dependencies, no JavaScript frameworks
- All content is static HTML

## Key Decisions & Rationale

- **No frameworks** → Minimal, fast-loading site prioritizes performance and simplicity.
- **Inline CSS** → Single file reduces HTTP requests and deployment complexity.
- **CSS variables** → Enables easy theming and maintenance of color schemes.
- **GitHub Pages** → Automatic deployment from main branch; no CI/CD config needed.

## Common Tasks

| Task | How-To |
|------|--------|
| Change title/heading | Edit `<h1>` and `<title>` tag |
| Update description | Edit meta description and `.lead` paragraph |
| Modify colors | Update `:root` CSS variables or specific class colors |
| Add external links | Add `<a>` tags with `target="_blank" rel="noopener"` |
| Update date | Change `#updated` span text to YYYY-MM-DD format |
| Change layout spacing | Edit `.card { padding }` or `.wrap` flex properties |

## Conventions

- **Naming**: CSS classes use lowercase hyphen-separated names (`.lead`, `.status`, `.meta`).
- **Formatting**: Inline styles within HTML; no separate stylesheet.
- **Accessibility**: Use semantic HTML, maintain heading hierarchy, include alt text for any future images.
- **Color system**: Always derive from `:root` variables, never hardcode colors inline.
