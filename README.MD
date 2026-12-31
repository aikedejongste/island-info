[![Deploy Hugo site to GitHub Pages](https://github.com/aikedejongste/island-info/actions/workflows/deploy.yml/badge.svg)](https://github.com/aikedejongste/island-info/actions/workflows/deploy.yml)
[![Markdown Lint](https://github.com/aikedejongste/island-info/actions/workflows/lint.yml/badge.svg)](https://github.com/aikedejongste/island-info/actions/workflows/lint.yml)

This repository contains a website with information for remote workers coming 
to Koh Lanta in Thailand. It provides answers to most asked questions like how
to get there, where to stay and how to get around.

The information itself is stored in Markdown files in the `content/` directory. Each
file becomes a page on [lantanomads.com](https://lantanomads.com/).

---

## Website & Deployment 🔧

The site is built with Hugo and deployed to GitHub Pages via GitHub Actions whenever you push to `main`.

Quick start locally:

1. Install Hugo: https://gohugo.io/getting-started/install
2. Preview the site: `hugo server --watch` and open http://localhost:1313
3. Build the static site: `hugo --minify` (the generated site will be in `public/`)

The workflow `.github/workflows/deploy.yml` lints the Markdown files in `content/`, builds the site with Hugo, and publishes `public/` with GitHub's own Pages actions (`actions/upload-pages-artifact` and `actions/deploy-pages`). It then submits the changed pages to IndexNow. There is no deploy branch: the Pages source is GitHub Actions.
