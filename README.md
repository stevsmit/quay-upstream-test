# Project Quay documentation

Upstream Project Quay documentation site built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

## Preview locally

```bash
python3 -m venv .venv
.venv/bin/pip install mkdocs-material
.venv/bin/mkdocs serve
```

Open http://127.0.0.1:8000/

## Layout

| Path | Role |
|---|---|
| `docs/` | Book Markdown (site content) |
| `mkdocs.yml` | Nav, theme, and build config |

Edit Markdown under `docs/` and open a PR. The GitHub Actions workflow publishes to GitHub Pages on pushes to `main`.
