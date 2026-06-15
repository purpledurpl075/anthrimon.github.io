# Anthrimon API Reference (GitHub Pages source)

This directory is the source for the project's GitHub Pages site, which publishes the interactive API reference.

## Files

| File | What it is |
|---|---|
| `index.html`    | Self-contained Redoc renderer with the OpenAPI spec inlined. Served at the site root. |
| `openapi.json`  | The OpenAPI 3.1 spec straight from the running API. Also reachable as `/openapi.json` from the published site. |
| `.nojekyll`     | Tells GitHub Pages to skip Jekyll processing, which would otherwise filter underscored files and reformat HTML. |

## Publishing to GitHub Pages

1. In the repo on GitHub, go to **Settings → Pages**.
2. Source: **Deploy from a branch**.
3. Branch: `main`, folder: `/docs`. Save.
4. Pages publishes at `https://<owner>.github.io/<repo>/` within a couple of minutes.

For this repo that's `https://purpledurpl075.github.io/Anthri-mon/`.

## Regenerating

Both `index.html` and `openapi.json` are derived from the live API on the hub. To refresh after API changes:

```bash
# 1. Pull the live spec
curl -s http://127.0.0.1:8001/api/openapi.json > docs/openapi.json

# 2. Inline it into the Redoc HTML.  Reuses the same recipe that produced
#    the first version — see the git history of this file for the script.
```

(If you want a regeneration script committed alongside, say the word and we'll ship `scripts/render-api-reference.py`.)

## Local preview

```bash
cd docs && python3 -m http.server 8888
# → http://localhost:8888/
```
