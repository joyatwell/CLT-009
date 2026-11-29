# Externalized Research Operations: MKP Secretome for DFU

A single-page interactive portfolio piece. It turns the worked example *Sourcing and Scoping an Externalized Program* into a web app.

- One file (`index.html`): plain HTML/CSS/JS, no build step, no backend.
- Fonts come from Google Fonts. Everything else is inline.
- Works in light and dark mode and at phone width.

## Run locally
```bash
python3 -m http.server 8080
```
Then open http://localhost:8080.

## Deploy
**GitHub Pages:** push this folder to a repo, then go to Settings → Pages and pick Deploy from branch `main`, folder `/ (root)`.

**Vercel:** `npx vercel` from this folder, or import the repo in the Vercel dashboard (framework preset: Other, no build command).

## Editing content
All program data is in the `<script>` block at the bottom of `index.html`, in plain arrays: `VENDORS`, `PLAN` (timeline months for each mode), `STEPS`, `OPS` and `RISKS`.
