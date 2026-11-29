# K Balaji - Portfolio

A static portfolio site (plain HTML, CSS and JavaScript). No build step needed.

## Deploy on Vercel

### Option A: Vercel website (easiest, via GitHub)
1. Create a new GitHub repository (for example `portfolio`) and upload `index.html` and `vercel.json`.
2. Go to vercel.com, sign in with GitHub, click **Add New > Project**, and import the repository.
3. Leave Framework Preset as **Other**, leave Build Command and Output Directory empty, and click **Deploy**.
4. Every push to the repository redeploys the site automatically.

### Option B: Vercel CLI
```
npm i -g vercel
cd balaji-portfolio
vercel          # preview deployment
vercel --prod   # production deployment
```

## Before you deploy
- In `index.html`, search for `const GH=` and replace each project's `gh` link with the real repository URL.
- Add a `live` link for each project if you want a Live button.
- Confirm the LinkedIn URL in the hero section.
