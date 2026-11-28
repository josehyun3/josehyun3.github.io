# josehyun3.github.io

Personal homepage of Jo SeHyeon, deployed with GitHub Pages at <https://josehyun3.github.io>.

Written from scratch in plain HTML and CSS (no template, no build step). Content is based on my résumé from the Week 12 Markdown/LaTeX assignment.

## Files

| File | Purpose |
|---|---|
| `index.html` | Main page: About, Education, Projects & Experience, Contact |
| `style.css` | Styles (responsive, supports light and dark mode) |
| `favicon.svg` | Site icon |
| `404.html` | Page shown for unknown URLs |

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Edit

Edit `index.html` for content and `style.css` for appearance, then commit and push to `main`. GitHub Pages redeploys automatically; check the Actions tab for a green check.

## Deployment

Settings → Pages → Source: **Deploy from a branch**, Branch: `main` / `(root)`.
