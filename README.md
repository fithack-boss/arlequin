# Arlequín · La Chocolatería

Single-file static homepage for an artisan chocolatería in Bogotá.
Everything (HTML, CSS, JS, and product images) lives in `index.html` —
no build step, no dependencies.

## Run locally
Just open `index.html` in a browser, or serve the folder:
```bash
npx serve .
```

## Deploy to Vercel

**Option A — GitHub (recommended)**
1. Create a new GitHub repo and push this folder:
   ```bash
   git init
   git add .
   git commit -m "Arlequín homepage"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
2. On vercel.com → **Add New → Project → Import** the repo.
3. Framework preset: **Other**. Build command: *(leave empty)*.
   Output directory: `./`. Click **Deploy**.

**Option B — Vercel CLI**
```bash
npm i -g vercel
vercel        # preview
vercel --prod # production
```

Vercel auto-serves `index.html` at the root, so no extra configuration is required.
