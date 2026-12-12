# Junbo Qi — personal homepage

A responsive personal homepage built with Jekyll and jekyll-scholar. Section headings sit beside the content on desktop and above it on narrow screens.

## Content

- `_pages/home.md` contains the introduction, work history, internships, education, research and contact details.
- `_data/pi.yml` holds the name variants, aliases and profile links. Edit `research_area` to update both the introduction and current StepFun role. Update the bilingual description in `_config.yml` when the research area changes.
- `assets/ref.bib`: the publication list and complete author names. `pub_order` controls ordering; optional `role`, `arxiv`, `link`, `url`, `doi`, `github`, `demo`, `image`, and `file` fields are supported.
- `_data/publication_authors.yml`: ordered author names and verification sources; Junbo Qi is highlighted. Animer is credited using the source repository’s contributor list. Keep this data and BibTeX synchronized. Pelican-VL uses the official project page’s author header.
- `_layouts/bibtemplate.html`: publication rendering. Abstracts and BibTeX use native keyboard-accessible disclosures; they work without JavaScript.
- `_sass/SHB_css.scss`: layout, colors, responsive and print styles.
- `_includes/head.html`: metadata, stylesheet, optional analytics, and MathJax.
- `images/monogram.svg`: soft spark and satellite mark used by the header and favicon.
- `images/surface.svg` is the wireframe illustration in the desktop introduction.
- `_config.yml`: site title, description, URL, and bibliography settings.

## Develop

Use Ruby and Bundler versions compatible with `Gemfile.lock` (CI uses Ruby 4.0):

```sh
bundle install
bundle exec jekyll serve
```

Visit `http://127.0.0.1:4000`. For a production build:

```sh
JEKYLL_ENV=production bundle exec jekyll build
```

## Design and accessibility

The layout adapts to narrow mobile screens without hiding content. Text links replace icon-font dependencies. The original system sans-serif typography keeps the design usable without third-party font requests. Skip navigation, visible keyboard focus, semantic headings, reduced-motion support, and print styles are included. MathJax continues to render mathematical notation in publication titles. Analytics loads only when its corresponding ID is configured.

## Deployment

Pushes to `main` trigger `.github/workflows/jekyll-deploy.yml`. The existing Jekyll build publishes to GitHub Pages. Repository **Settings → Pages → Source** must be **GitHub Actions**.

`robots.txt` points to `sitemap.xml`, which lists only the canonical homepage. Keep the 32-character hexadecimal `.txt` file at the site root for [IndexNow verification](https://www.indexnow.org/documentation). Submissions are manual after publishing a content change.

MIT. See `LICENSE`.
