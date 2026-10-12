# Junbo Qi — personal homepage

A restrained, responsive research homepage built with Jekyll and jekyll-scholar. Warm off-white, charcoal typography, muted olive accents, and a single reading column keep the emphasis on the work.

## Content

- `_pages/home.md`: introduction, experience, and education. Current focus: foundation-model Web Coding and 3D at StepFun.
- `_data/pi.yml`: contact and profile links.
- `assets/ref.bib`: the complete publication list, unchanged by the redesign. `pub_order` controls ordering; optional `role`, `arxiv`, `link`, `url`, `doi`, `github`, `demo`, `image`, and `file` fields are supported.
- `_layouts/bibtemplate.html`: publication rendering. Abstracts and BibTeX use native keyboard-accessible disclosures; they work without JavaScript.
- `_sass/SHB_css.scss`: layout, colors, responsive and print styles.
- `_includes/head.html`: metadata, stylesheet, optional analytics, and MathJax.
- `images/monogram.svg`: site favicon.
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

The layout adapts to narrow mobile screens without hiding content. Text links replace icon-font dependencies. System fonts keep the design usable without third-party font requests. Skip navigation, visible keyboard focus, semantic headings, reduced-motion support, and print styles are included. MathJax continues to render mathematical notation in publication titles. Analytics loads only when its corresponding ID is configured.

## Deployment

Pushes to `main` trigger `.github/workflows/jekyll-deploy.yml`. The existing Jekyll build publishes to GitHub Pages. Repository **Settings → Pages → Source** must be **GitHub Actions**.

MIT. See `LICENSE`.
