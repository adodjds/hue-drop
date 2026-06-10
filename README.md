# 🎨 Hue Drop

A tiny web app that generates **bold yet calm** color palettes. Click *Shuffle*
(or hit <kbd>Space</kbd>) for five fresh colors, then click any swatch to copy
its hex code.

## How the colors work

Each shuffle picks a random base hue and one of a few **harmony schemes**
(analogous, golden-angle, or a gentle fan). The whole set shares one
saturation/lightness band, so the palette stays **bold** (real, saturated color)
while feeling **calm** (cohesive, no clashing). Text color on each swatch is
auto-chosen for readable contrast.

## Run locally

It's a single static file — just open it:

```bash
# any static server works, e.g.
npx serve .
# then visit the printed URL
```

Or simply double-click `index.html`.

## Deploy to Vercel

This repo is ready to ship as-is (pure static, no build step).

**Option A — dashboard**
1. Push this folder to a Git repo (GitHub/GitLab/Bitbucket).
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Framework preset: **Other**. No build command, no output dir needed.
4. Click **Deploy**.

**Option B — CLI**
```bash
npm i -g vercel
vercel        # preview deploy
vercel --prod # production deploy
```

`vercel.json` enables clean URLs and a couple of sensible security headers.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app (markup, styles, logic) |
| `vercel.json` | Static-deploy config |
| `README.md` | You're reading it |
