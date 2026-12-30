# Ink Penguins — Vercel main site

This is the split, Vercel-ready version of the public Ink Penguins site. The admin page is **not** included here.

## Files

```
index.html          ← home page
whitelist.html      ← whitelist form
checker.html        ← checker page
thankyou.html       ← confirmation page
css/styles.css      ← styles
js/config.js        ← X handle + Apps Script URL
js/app.js           ← shared helpers
js/whitelist.js     ← quests + submit
js/checker.js       ← checker
assets/             ← logo, cover, penguin images
vercel.json         ← Vercel static config
```

The Apps Script backend URL is already set in `js/config.js`.

## Deploy on Vercel — dashboard

1. Go to Vercel → **Add New → Project**.
2. Import the GitHub repo or upload this folder.
3. If the repo root contains this folder, set **Root Directory** to `vercel-main-site`.
4. Framework Preset: **Other**.
5. Build Command: leave empty.
6. Output Directory: leave empty (or `.`).
7. Click **Deploy**.

## Deploy on Vercel — CLI

```bash
cd vercel-main-site
npx vercel
```

For production:

```bash
npx vercel --prod
```

## After deploy

- Home: `https://your-project.vercel.app/`
- Whitelist: `https://your-project.vercel.app/whitelist.html`
- Checker: `https://your-project.vercel.app/checker.html`
- Admin stays separate: upload `admin.html` on its own; it is not linked here.

Do **not** replace this with the single-file HTML. This folder loads each page, stylesheet, script and image as separate files, which is what Vercel serves best.
