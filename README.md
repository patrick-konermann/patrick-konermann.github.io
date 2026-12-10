# Patrick Konermann – research homepage

Source of https://patrick-konermann.github.io, built with Jekyll on the
[Academic Pages](https://github.com/academicpages/academicpages.github.io) template.
GitHub Pages rebuilds the site automatically after every push to `master`.

## Where things are

- `_pages/about.md` – home page (About Me)
- `_pages/publications.html`, `_pages/working_papers.html` – list pages; the entries come from `_publications/`
- `_pages/teaching.html` – teaching tables (edit the rows directly)
- `_pages/404.md` – "page not found" page
- `_publications/` – one file per paper
  - published papers: `category: manuscripts`; the title links to the DOI (`link:`),
    with `ssrn:`, `appendix:` and `series:` shown in the line below
  - working papers: `category: conferences` and `status: working`; the title links to SSRN (`ssrn:`)
  - `coauthors:` list (name, affiliation, homepage); `excerpt:` is the abstract
- `_data/navigation.yml` – top menu
- `_config.yml` – site and author settings (sidebar entries, description, Google verification)
- `files/` – CV and online appendices (PDF)
- `images/` – photo (`profile.jpg`), BI logo, favicons

## Look and behaviour

- `_sass/theme/_bi_dark.scss` – colours (BI design manual)
- `_sass/layout/` – layout styles; `_includes/` – page building blocks
- `_includes/icon.html` – the four sidebar icons (inline SVG)
- `assets/js/site.js` – collapsing menu and footer spacing
