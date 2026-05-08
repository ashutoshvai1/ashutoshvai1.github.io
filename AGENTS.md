# Repository Guidelines

## Project Structure & Module Organization

This repository is a static single-page personal website for GitHub Pages.

- `index.html` contains the full page structure, copy, navigation anchors, and inline SVG diagram.
- `styles.css` contains all styling, responsive layout rules, color variables, and component classes.
- `README.md` documents local preview and deployment.
- `assets/` is used for downloadable or visual assets referenced from the page, such as `assets/cv.pdf`.

Keep changes scoped: update content in `index.html`, presentation in `styles.css`, and deployment notes in `README.md`.

## Build, Test, and Development Commands

There is no build step or package manager in this repo. Preview the site directly:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. You can also open `index.html` directly in a browser for a quick check. Before committing, verify that navigation anchors, external links, and `assets/cv.pdf` still resolve.

## Coding Style & Naming Conventions

Use two-space indentation for HTML and CSS. Keep semantic HTML elements (`header`, `main`, `section`, `article`, `nav`) and preserve accessible labels where present. CSS uses kebab-case class names such as `site-header`, `section-shell`, and `work-card`; follow that pattern for new components.

Prefer editing existing CSS custom properties in `:root` for shared colors, spacing, and shadows. Keep border radii restrained at `8px` unless matching an existing element. Avoid adding external dependencies unless they are necessary for a static GitHub Pages deployment.

## Testing Guidelines

No automated tests are configured. Use manual browser testing for each change:

- Check desktop and mobile widths.
- Confirm text does not overlap or overflow.
- Test sticky navigation and in-page links.
- Confirm downloadable assets and external profile links work.

If adding JavaScript later, introduce a lightweight test or lint command and document it here.

## Commit & Pull Request Guidelines

Recent commits use short, imperative summaries, for example `Improve hero infographic and positioning copy` and `Refine efficient ML positioning`. Follow that style: one concise sentence describing the visible change.

Pull requests should include a brief summary, screenshots for visual changes, and notes on manual browser checks performed. Link related issues when applicable.
