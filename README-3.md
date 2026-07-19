# Nursing Bio-Data Passport

A single-page bio-data form for nursing professionals seeking overseas placement. No server, no database — everything runs in the browser, and "Submit" opens a printable PDF copy.

## Files
- `index.html` — the entire app (this is the only file that matters)
- `vercel.json` — tells Vercel to serve it as a plain static site

## Deploy it — step by step

### 1. Put it on GitHub
1. Go to [github.com/new](https://github.com/new) and create a new repository (e.g. `nursing-biodata-portal`). Keep it **Public** or **Private**, either works.
2. On your computer, open the folder containing `index.html` and `vercel.json`, then run:
   ```
   git init
   git add .
   git commit -m "Nursing bio-data portal"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/nursing-biodata-portal.git
   git push -u origin main
   ```
   (Replace `YOUR-USERNAME` with your GitHub username.)

   No git installed / prefer not to use the terminal? On the new repo page, click **uploading an existing file** and drag in `index.html` and `vercel.json` directly.

### 2. Deploy it on Vercel
1. Go to [vercel.com/new](https://vercel.com/new) and sign in with your GitHub account.
2. Click **Import** next to the `nursing-biodata-portal` repository.
3. Leave all settings as default — no build command or framework needed, Vercel will detect it as a static site.
4. Click **Deploy**.
5. After about a minute, Vercel gives you a live link like `nursing-biodata-portal.vercel.app` — that's your portal, shareable with anyone.

### Updating it later
Any time you edit `index.html` and push the change to GitHub (`git add . && git commit -m "update" && git push`), Vercel redeploys automatically within a minute — no extra steps.
