# edin-lens-preview

Preview only. This is the grade-lens build that used to be deployed as the
Vercel project `edin-lens-preview`, now published on GitHub Pages by the
workflow in `.github/workflows/pages.yml`.

- Preview: https://ya7iaboy91.github.io/edin-lens-preview/
- Production is not here. It stays on Vercel: https://edin-grade-lens.vercel.app/
  Nothing in this repo is used to build or deploy production.

`site/` holds the built static files exactly as the Vercel preview served them,
with one change: asset URLs are prefixed with `/edin-lens-preview/` so they
resolve under the Pages project path.

To publish a new preview build: replace the contents of `site/` with the new
build, commit, push to `main`. The workflow publishes it. No Vercel deploy, so
Vercel's deploy limits do not apply.
