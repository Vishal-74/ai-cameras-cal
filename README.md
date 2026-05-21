# AI OPEX Cost Calculator

Static single-page calculator for AI operational costs (30-camera wildlife surveillance).

## Deploy on Vercel

### Option 1 — Drag & drop (easiest, no install)

1. Go to <https://vercel.com/new>
2. Drag this folder (`ai-opex-calculator`) onto the page.
3. Click **Deploy**. Done — you'll get a `*.vercel.app` URL in ~10 seconds.

### Option 2 — Vercel CLI

```bash
npm i -g vercel
cd ai-opex-calculator
vercel              # first deploy (preview)
vercel --prod       # promote to production
```

### Option 3 — GitHub

```bash
cd ai-opex-calculator
git init && git add . && git commit -m "init"
gh repo create ai-opex-calculator --public --source=. --push
```

Then import the repo at <https://vercel.com/new> — every push auto-deploys.

## Local preview

```bash
npx serve .
# or
python3 -m http.server 8000
```
