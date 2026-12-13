# Nikita Brahmbhatt, CPA — Portfolio Website

A static portfolio website for **Nikita Brahmbhatt, CPA · CA** (Georgia-licensed Certified Public Accountant and Chartered Accountant), covering tax compliance, tax planning, multi-state taxation, IRS representation, and financial reporting.

- LinkedIn: https://www.linkedin.com/in/nikita-brahmbhatt-937119b5/

## Structure

- `index.html` — page content (About, Expertise, Experience, Credentials, Contact)
- `styles.css` — styling (responsive, no framework)
- `script.js` — mobile nav, footer year, reveal-on-scroll
- `favicon.svg` — site icon
- `render.yaml` — Render Blueprint for free static-site deployment

## Deploy on Render (free)

This repo is set up as a Render **Static Site** (free plan) via `render.yaml`:

1. In the [Render Dashboard](https://dashboard.render.com/), choose **New → Blueprint** (or **New → Static Site**).
2. Connect this GitHub repository.
3. Render reads `render.yaml`: no build command, publish path `.` (repo root).
4. Deploy — the site is served from Render's CDN on the free plan, and every push to `main` redeploys automatically.

## Local preview

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```
