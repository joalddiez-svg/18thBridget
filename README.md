# Bridget Virtudazo — A Royal Celebration

A static, Vercel-ready reconstruction using the five JPG assets supplied from the Canva invitation.

## Preview locally

Open `index.html` in a modern browser. For a local web server, run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Structure

- `index.html` — one continuous invitation page
- `assets/1.jpg` — envelope cover
- `assets/2.jpg` — November 28, 2026 invitation and gramophone artwork
- `assets/3.jpg` — 18 traditions guest lists
- `assets/4.jpg` — November 30, 2026 invitation, location guide, dress code and palette
- `assets/5.jpg` — larger map reference
- `css/style.css` — responsive layout and small interaction effects
- `js/script.js` — seal, vinyl visual interaction and map dialog

## Notes on fidelity

The supplied JPGs are flattened images, so their artwork, typography and text are preserved as supplied. The page presents them as a single continuous vertical invitation with no added navigation bar or redesigned section cards. Tapping the gold seal scrolls to the next artwork. The vinyl interaction is visual only because no original audio file was supplied. The map image opens in a dialog and links to Google Maps.

Both dates are retained exactly as they appear in the supplied images: November 28, 2026 on `2.jpg` and November 30, 2026 on `4.jpg`.

## Deploy to Vercel

1. Create a GitHub repository and upload the contents of this folder (not the ZIP file).
2. In Vercel, choose **Add New → Project** and import the GitHub repository.
3. Keep the framework preset as **Other** and leave build/output settings at their defaults.
4. Deploy. This is a static HTML/CSS/JS site and requires no build command.
