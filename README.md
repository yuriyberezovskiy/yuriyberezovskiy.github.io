# Yurii Berezovskyi — portfolio

One-page portfolio. Plain HTML + CSS, no build step, hosted on GitHub Pages.

```text
index.html        page markup
styles.css        all styles (colors and fonts are CSS variables at the top)
assets/
  avatar.jpg      profile photo (320×320)
  og-image.png    link preview image (LinkedIn, Telegram, Slack)
  favicon.svg
.nojekyll         tells GitHub Pages to serve files as-is
```

## Deploy to GitHub Pages

1. Create a public repository named **`yuriyberezovskiy.github.io`**.
2. Push these files to the `main` branch:

   ```bash
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin git@github.com:yuriyberezovskiy/yuriyberezovskiy.github.io.git
   git push -u origin main
   ```

3. Repository → **Settings → Pages** → Source: _Deploy from a branch_, Branch: `main` / `(root)` → Save.
4. In a minute the site is live at `https://yuriyberezovskiy.github.io`.

## Update your photo

Replace `assets/avatar.jpg` with a square photo (320×320 or larger), keeping the same file name.

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
