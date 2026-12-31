# AGENTS.md

Jekyll 4 static website for the Main Vital physiotherapy practice. Based on the Serif theme with Bootstrap 5.

[README.md](README.md) is the primary reference. It documents every feature: pages, frontmatter attributes, data files, menu, announcements, hiring CTA, accordion, cookies, third-party integrations, and dev commands. Read the relevant section before you change a feature.

## Where things live
- Site settings and collections: [_config.yml](_config.yml)
- Content: `_pages/`, `_services/`, `_team/`; structured data: `_data/` (see README per feature)
- Markup: `_layouts/`, `_includes/`; styles: [assets/css/style.scss](assets/css/style.scss) (variables) + `_sass/components/`, `_sass/pages/`; JS: [assets/js/scripts.js](assets/js/scripts.js) (organized by commented sections referenced in README)
- Generated, never edit: `_site/`, `.jekyll-cache/`
- Vendored, never edit: `_sass/bootstrap/`, `_sass/libraries/`, `assets/js/bootstrap.min.js`. Override them via [_sass/_bootstrap-variables.scss](_sass/_bootstrap-variables.scss), `style.scss`, or `_sass/components/`.

## Rules
- Site content is in German and addresses visitors formally ("Sie"). Code, comments, README, and commit messages are in English.
- Images: `_sm`/`_md` suffixes are size variants (small/medium). Name new images `<Name>_md.jpeg`. Every image needs a descriptive German alt text.
- Gate any new third-party embed or script behind the `data-cookie-consent` mechanism (README › Cookies). Put its config in [_data/third-party.yml](_data/third-party.yml).
- Don't change legal content (`_pages/datenschutz.md`, `_pages/impressum.md`, PDFs in `_downloads/`) unless explicitly asked.
- When you add or change a feature, update its README section.

## Verify
There are no tests or linters. Run `bundle exec jekyll build`; it must succeed. Then check the result visually with `bundle exec jekyll serve --baseurl "/"` (README › Development) on both mobile and desktop widths.

## Git & deployment
- Every push to `main` builds and deploys to production ([.github/workflows/jekyll-docker.yml](.github/workflows/jekyll-docker.yml), rsync with `--delete`). Pull requests targeting `main` only build. Never push to `main`; work on `feature/*` branches.
- Commit messages: imperative English subject (e.g. "Add service Craniosacral-Therapie"), optionally followed by a bullet-list body.
