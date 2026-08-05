# Dishank Vora — Portfolio (Magical Academy Theme)

A single-page, self-contained portfolio site. No build step, no dependencies to install — it's just `index.html` plus a `resumes/` folder with your three role-tailored resumes for the download buttons in the Contact section.

## Deploy to Vercel — pick whichever is easiest

### Option A — Drag and drop (fastest, 2 minutes, no account setup beyond signing in)
1. Go to **https://vercel.com/new** and sign in (GitHub, GitLab, or email).
2. You'll see a box that says "Deploy a project" — drag the whole `portfolio` folder (the one containing `index.html` and `resumes/`) straight into it.
3. Vercel auto-detects it as a static site — no framework, no build command needed. Click **Deploy**.
4. In ~10 seconds you'll get a live URL like `dishank-portfolio.vercel.app`.

### Option B — Vercel CLI (if you have Node.js installed)
```bash
npm install -g vercel
cd portfolio
vercel --prod
```
Follow the prompts (link to your Vercel account, accept defaults). It'll print your live URL when done.

### Option C — GitHub + Vercel import (best if you want auto-deploys on every future edit)
1. Create a new GitHub repo (e.g. `dishank-portfolio`) and push this folder to it:
   ```bash
   cd portfolio
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/DishankV/dishank-portfolio.git
   git push -u origin main
   ```
2. Go to **https://vercel.com/new**, click **Import Git Repository**, pick the repo.
3. Framework preset: **Other** (it's plain static HTML — no build command, no output directory needed).
4. Click **Deploy**. From now on, every `git push` auto-deploys.

## Custom domain (optional)
In the Vercel dashboard → your project → **Settings → Domains** → add a domain you own, or claim a free `*.vercel.app` subdomain of your choice under **Settings → Domains → Edit**.

## Editing content later
Everything lives in one file, `index.html`:
- Text content is in the HTML body, organized by `<section id="...">` (about, skills, journey, grimoire, academy, achievements, contact).
- Colors and fonts are CSS custom properties at the very top of the `<style>` block (the `:root { ... }` section) — change a value there and it updates everywhere.
- To add a new project, copy one `<article class="page-card">...</article>` block in the `#grimoire` section and edit it.
- Swap files in `resumes/` any time — just keep the filenames matching the `href` values in the Contact section, or update the `href`s to match new filenames.

## Notes
- Fully responsive from ~320px phones up through desktop; the mobile nav becomes a slide-in panel under 860px.
- Respects `prefers-reduced-motion` — particle effects, the custom cursor, and the typewriter animation are disabled for anyone with that OS setting on.
- The custom "wand spark" cursor only activates on devices with a fine pointer (mouse/trackpad) — it's automatically off on touch devices.
- The fantasy theme (magic circles, grimoire, runes) is an original design inspired by the wizarding-academy genre generally — no copyrighted names, characters, or crests from any specific book/film/anime franchise are used, so there's no IP risk in using or sharing this publicly.
