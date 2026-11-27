# Bridget Virtudazo — A Royal Celebration

A static, Vercel-ready reconstruction built around the five JPG exports supplied in this conversation. The supplied artwork is displayed unchanged, preserving its original text, illustrations, colors, lists, and page proportions.

## Project contents

- `index.html` — page structure and navigation
- `css/style.css` — responsive layout and presentation
- `js/script.js` — mobile navigation, clickable wax-seal jump, and vinyl visual animation
- `assets/1.jpg` through `assets/5.jpg` — supplied original JPG artwork

## Run locally

Open `index.html` in a browser, or run a local static server from this folder, for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to Vercel

1. Create a GitHub repository, for example `bridget-invitation`.
2. Upload the contents of this folder to the repository root (not the enclosing ZIP folder).
3. In Vercel, choose **Add New → Project**, import the GitHub repository, and deploy.
4. Use the following settings for this plain static site:
   - Framework preset: **Other**
   - Build command: leave blank
   - Output directory: `.` (repository root)
   - Install command: leave blank
5. Deploy. Vercel will provide a `.vercel.app` URL.

## Accuracy and known limitations

- The five supplied JPGs are retained as-is and form the visual source of truth for the sections represented in them.
- The first image has a transparent clickable hotspot over the wax seal that scrolls to the main invitation image. The navigation links jump to the supplied artwork sections.
- The vinyl control animates a CSS record graphic, but does not play music: no original audio file was supplied.
- The supplied artwork includes both November 28, 2026 and November 30, 2026. Both are preserved; this project does not decide which date is authoritative.
- The HAR supplied earlier lists Canva media URLs, but the HAR is sanitized and does not embed the image bodies. The JPGs supplied separately are used locally, so the site does not depend on those Canva URLs.
- The screenshots do not expose the original Canva source animations, exact font files, or full source-level interactions. This implementation preserves the supplied visual artwork rather than claiming to reproduce inaccessible source behavior exactly.
