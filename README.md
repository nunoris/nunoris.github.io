# nunoris.github.io

Portfolio website of Nuno Rissanen, industrial designer based in Helsinki, Finland.

**Live site:** https://nunoris.github.io

## Overview

A minimal, single-page portfolio: white background, black Helvetica type, no build step and no dependencies. Everything lives in one file, `index.html` (HTML, CSS and JavaScript), and is served directly by GitHub Pages.

### Pages

Navigation uses hash routes, so every page has its own shareable link:

| Route | Content |
| --- | --- |
| `#` (front page) | Selected projects (`HOME.projects`) as large images, including the Slicer and Glass lathe tools |
| `#projects` | Project categories |
| `#<category>` | Projects in one category, e.g. `#furniture` |
| `#<project>` | A single project with images, text and prev/next links, e.g. `#lounge-chair` |
| `#index` | Flat A–Z list of all projects, with an image preview on hover |
| `slicer/` | Vase mode slicer, a separate single-file tool in `slicer/index.html`, linked under Tools. Printer data from OrcaSlicer profiles |
| `glass/` | Lasisorvi, a drinking glass modeller in `glass/index.html` (Finnish), linked under Tools. `sketchA.webp` and `sketchB.webp` hold the sketch sheets used as starting shapes |
| `#contact` | Contact details and social links |
| `#about` | Portrait and a short bio |

Animations are subtle (page transitions, cursor preview in the Index, images fading in on scroll) and are turned off for visitors who prefer reduced motion.

## Editing content

All content is in the **DATA block** near the bottom of `index.html`, marked `DATA: edit to update the site`:

- `CATEGORIES` — category slugs and display names.
- `PROJECTS` — one entry per project: `slug`, `title`, `cat` (category slug), `client`, `year`, `text` (list of paragraphs). Add `images: ["images/name-1.jpg", ...]` to use real photos; until then a placeholder drawing (`shape`) is shown.
- `HOME` — which projects are shown on the front page, in order. A project with `href` (the web tools) links to that page instead of a case study.
- `CONTACT` and `ABOUT` — contact lines and bio paragraphs.
- `PLACEHOLDER` — set to `false` once the content is real, to hide the placeholder notes.

Put photos in an `images/` folder in the repository root and reference them by relative path.

## Deployment

Pushing to `main` publishes the site via GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root). The empty `.nojekyll` file tells Pages to serve the files as-is.

> Status: the site structure is finished; projects, photos and texts are still placeholders.
