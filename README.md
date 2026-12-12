# Junbo Qi — personal homepage

A restrained, responsive research homepage built with Jekyll and jekyll-scholar. Pure white, charcoal typography, muted olive accents, and a single reading column keep the emphasis on the work.

## Content

- `_pages/home.md`: introduction, Contact + Social Media → Work Experience → Education → Research → Internships. StepFun is shown as a two-stage timeline: pre-employment internship (2026.04–2026.09, GUI Agents), then FTE (2026.09–present, Web Coding and 3D).
- `_data/pi.yml` supplies the English name, Chinese name and family-name-first pinyin used in the heading, page title and ProfilePage markup. It also holds aliases and profile links.
- `assets/ref.bib`: the publication list and complete author names. `pub_order` controls ordering; optional `role`, `arxiv`, `link`, `url`, `doi`, `github`, `demo`, `image`, and `file` fields are supported.
- `_data/publication_authors.yml`: ordered author names and verification sources; Junbo Qi is highlighted. Animer is credited using the source repository’s contributor list. Keep this data and BibTeX synchronized. Pelican-VL uses the official project page’s author header.
- `_layouts/bibtemplate.html`: publication rendering. Abstracts and BibTeX use native keyboard-accessible disclosures; they work without JavaScript.
- `_sass/SHB_css.scss`: layout, colors, responsive and print styles.
- `_includes/head.html`: metadata, stylesheet, optional analytics, and MathJax.
- `images/monogram.svg`: soft spark and satellite mark used by the header and favicon.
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

StepFun roles are nested in one employer timeline. Equal contributions use author asterisks with a shared legend; author emphasis is bold only.
