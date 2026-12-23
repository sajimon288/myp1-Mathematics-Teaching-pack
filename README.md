# MYP 1 (Year 7) Mathematics — Teaching Pack

Interactive IB MYP 1 / Year 7 mathematics teaching pack (single-page app, sign-in removed).

## Publish with GitHub Pages

### Option A — GitHub Actions (recommended)

1. Create a new **public** GitHub repository, e.g. `myp1-teaching-pack`.
2. From this folder, push the files:

```bash
git remote add origin https://github.com/YOUR-USERNAME/myp1-teaching-pack.git
git push -u origin main
```

3. On GitHub open **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **GitHub Actions**.
5. The included workflow (`.github/workflows/pages.yml`) deploys automatically on every push to `main`.
6. Your site will be live at:

```text
https://YOUR-USERNAME.github.io/myp1-teaching-pack/
```

### Option B — Deploy from branch (no Actions)

1. Push the repo as above.
2. Open **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then **Save**.
5. Your site will be live at the same URL.

## Files

| File | Purpose |
|---|---|
| `index.html` | The MYP 1 (Year 7) Mathematics teaching pack |
| `etonhouse_logo.png` | Logo referenced by the page |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |
| `.github/workflows/pages.yml` | Automatic GitHub Pages deployment |
| `netlify.toml` | Optional Netlify configuration |
| `robots.txt` | Search engine settings |

## Notes

- No build step or server is needed — it is fully static.
- Progress is saved in each student's own browser.
- Keep `index.html` and `etonhouse_logo.png` together in the same folder.
- After changing the teaching pack locally, copy it to `index.html` and run:

```bash
git add .
git commit -m "Update MYP 1 teaching pack"
git push
```
