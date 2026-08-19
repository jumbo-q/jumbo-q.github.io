# jumbo-q.github.io

Source for [https://jumbo-q.github.io](https://jumbo-q.github.io) — a single-page personal homepage built with [Jekyll](https://jekyllrb.com/) and [jekyll-scholar](https://github.com/inukshuk/jekyll-scholar), deployed to GitHub Pages via GitHub Actions.

The whole site is one page: a short bio, a full publication list, and a brief experience summary. There is no navbar and no other routes besides a `404` page.

## Structure

```
_config.yml              site metadata, contact/footer info, jekyll-scholar config
_data/pi.yml              name, current role, education, contact/profile links
_data/news.yml            short timeline shown in the sidebar
_pages/home.md            the entire page content (bio, publications, experience)
_pages/404.md             fallback page
_includes/sidebar.html    profile card + news, rendered next to the main content
_includes/head.html       <head>, meta tags, MathJax, analytics
_includes/footer.html     footer (contact / affiliation / location)
_layouts/homelay.html     two-column layout used by home.md
_layouts/bibtemplate.html per-entry template used to render each bibliography item
assets/ref.bib            publication list (BibTeX, consumed by jekyll-scholar)
_sass/SHB_css.scss        page styling (single theme, no theme switcher)
images/                   background image, optional profile photo / banner
.github/workflows/        CI: build with Jekyll, deploy to GitHub Pages
```

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://127.0.0.1:4000/`.

To just build the static output into `_site/`:

```bash
bundle exec jekyll build
```

## Editing content

- **Bio / experience**: edit `_pages/home.md` directly.
- **Name, role, contact links**: edit `_data/pi.yml`. `photo` and `dblp`/`github`/`email`/`scholar`/`researchgate`/`cv` are all optional — leave a field unset (or commented out) and it simply won't render.
- **Publications**: add a BibTeX entry to `assets/ref.bib`. Useful optional fields on top of the standard BibTeX ones:
  - `role` — short tag shown next to the author line (e.g. `First Author`).
  - `pub_order` — two-digit string (`01`, `02`, ...) controlling manual display order; the list is *not* sorted by date.
  - `arxiv` / `url` / `doi` / `link` / `github` / `demo` — outbound link buttons.
  - `image` — filename under `images/papers/`; if the file doesn't exist, no image box is rendered.
- **News**: edit `_data/news.yml`, most recent first.
- **Site-wide info**: `_config.yml` — title, description, deploy `url`, footer `affiliation`/`location`/`contact`.
- **Background / colors**: `images/miaomiao.png` and the `body` selector in `_sass/SHB_css.scss`.

## Deployment

Pushing to `main` triggers `.github/workflows/jekyll-deploy.yml`, which builds the site with Bundler/Jekyll and publishes it to GitHub Pages using `actions/deploy-pages`. In the repository settings, **Settings → Pages → Build and deployment → Source** must be set to **GitHub Actions** (not "Deploy from a branch") for this to take effect.

## License

MIT. See `LICENSE`.
