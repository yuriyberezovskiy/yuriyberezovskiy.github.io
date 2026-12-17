# Yuriy Berezovskiy — portfolio

One-page portfolio. Plain HTML + CSS, no build step, hosted on GitHub Pages.

```text
index.html        page markup
styles.css        all styles (colors and fonts are CSS variables at the top)
assets/
  avatar.svg      placeholder — replace with your photo
  og-image.png    link preview image (LinkedIn, Telegram, Slack)
  favicon.svg
.nojekyll         tells GitHub Pages to serve files as-is
```

## Deploy to GitHub Pages

1. Create a public repository named **`<your-username>.github.io`**.
2. Push these files to the `main` branch:

   ```bash
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin git@github.com:<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```

3. Repository → **Settings → Pages** → Source: _Deploy from a branch_, Branch: `main` / `(root)` → Save.
4. In a minute the site is live at `https://<your-username>.github.io`.

## Add your photo

Put a square photo (400×400 or larger) at `assets/avatar.jpg` and change the `src` of the `<img class="avatar">` in `index.html` from `assets/avatar.svg` to `assets/avatar.jpg`.

## Link preview

`og:image` in `index.html` uses a relative path. Some apps need an absolute URL — after the first deploy, change it to `https://<your-username>.github.io/assets/og-image.png`.

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
