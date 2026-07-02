# M10 Portfolio Website (Quarto)

A four-page portfolio website built with Quarto, to be published to **Quarto
Pub** and **GitHub Pages**.

## Pages

| File | Page |
|------|------|
| `index.qmd` | Home (photo, career aspiration, skills, education) |
| `dashboard.qmd` | Interactive Summer Olympics dashboard |
| `shiny-apps.qmd` | Essay on Shiny Apps |
| `shinylive.qmd` | Essay on Shiny Live |

All pages are wired together in `_quarto.yml`.

---

## 0. One-time setup

1. Install **R** and **RStudio** (RStudio bundles Quarto). Standalone Quarto:
   <https://quarto.org/docs/get-started/>
2. The dashboard uses **R + plotly**. Install the packages once by running this
   in the RStudio console:
   ```r
   source("install.R")
   ```
   (This installs dplyr, tidyr, ggplot2, plotly, and DT.)
3. Replace the placeholders:
   - In `_quarto.yml` and `index.qmd`, change `YOUR-USERNAME` / `YOUR-REPO`
     and the LinkedIn / email links to your own.
   - Your photo is already in `images/profile.png` — swap it if you like.

---

## 1. Preview / render locally

```bash
# from inside the M10 folder
quarto preview        # live preview in your browser
# or
quarto render         # builds the site into the docs/ folder
```

The rendered HTML lands in `docs/` (set by `output-dir: docs` in `_quarto.yml`).

---

## 2. Publish to Quarto Pub

```bash
quarto publish quarto-pub
```

The first time, it opens a browser to authorize your Quarto Pub account, then
gives you a public URL like `https://YOUR-NAME.quarto.pub/portfolio/`.
**Copy that URL for submission.**

---

## 3. Publish to GitHub Pages

### a. Create the repo and push
```bash
git init
git add .
git commit -m "M10 Quarto portfolio website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

### b. Turn on Pages
Because `output-dir` is `docs`, the built site is committed in `/docs`.
In your repo: **Settings → Pages → Build and deployment → Source: Deploy from
a branch → Branch: `main`, Folder: `/docs` → Save.**

After a minute your site is live at
`https://YOUR-USERNAME.github.io/YOUR-REPO/`.
**Copy that URL for submission.**

> Alternatively, `quarto publish gh-pages` will create and push a `gh-pages`
> branch automatically — if you use that, set Pages source to the `gh-pages`
> branch / root instead.

---

## 4. What to submit

1. Quarto Pub URL — `https://YOUR-NAME.quarto.pub/...`
2. GitHub Pages URL — `https://YOUR-USERNAME.github.io/YOUR-REPO/`
3. GitHub repo URL — `https://github.com/YOUR-USERNAME/YOUR-REPO`
