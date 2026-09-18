# Purlo docs

Public developer documentation for the [Purlo](https://api.purlo.dev) image API,
published to **https://docs.purlo.dev** via GitHub Pages (MkDocs Material).

## Source of truth

The Markdown in `docs/` is **synced from the private `goodliff/purlo` repo's
`docs/` folder** — that repo is where the docs are authored and kept in step with
the code. Only the public pages live there (internal ops runbooks are in that
repo's `internal-docs/`, never here). Edit the docs in `goodliff/purlo` and
re-run the sync; treat this repo's `docs/` as generated.

## Local preview

```bash
pip install mkdocs-material
mkdocs serve   # http://127.0.0.1:8000
```

## Deploy

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the site and
publishes it to GitHub Pages. The custom domain is set by `docs/CNAME`.
