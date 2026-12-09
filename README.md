# Adrita Dey — Editable Portfolio

This is the corrected, portable website package. Open `index.html` locally or deploy the folder to a static host.

## What is included
- `index.html` — site structure and approved homepage copy
- `styles.css` — approved visual styling, DM Sans display text, responsive layout and existing motion
- `app.js` — project cards and case-study rendering
- `data.js` — project cards, summaries and asset index
- `data/project-content.json` — editable, source-ordered case-study content and image placements
- `data/project-content.js` — browser-ready version of the same case-study data
- `assets/` — original Google Sites Takeout images (178 files)
- `CONTENT_MAP.md` — project/source mapping notes

## Corrected case-study layout
Case studies now render text and images in the sequence found in the original **Published** Google Sites HTML. Images are no longer appended as one unrelated gallery at the end. Short image labels that immediately followed an image in the source are retained as figure captions. Original Figma prototype links in the SecondHome source are retained as links.

## Edit the content
1. Open `data/project-content.json` in a text editor.
2. Each project has a `blocks` array. Blocks appear in display order.
3. Text block types: `h1`, `h2`, `h3`, `h4`, `p`, `li`.
4. Image blocks use `type: "image"`, a relative `src`, and optional `caption`.
5. Link blocks use `type: "link"`, `href`, and `text`.
6. After editing JSON, regenerate `data/project-content.js` by wrapping the same JSON object as `window.PROJECT_SOURCE = ...;` (or edit both files consistently).

## Run locally
Double-click `index.html`. If the browser restricts local files, run a static server from this folder, for example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy
Upload the **contents of this folder**, not the ZIP itself, to a static host. `index.html` must remain at the published root. All asset paths are relative.
