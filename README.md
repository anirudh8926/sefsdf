# Lakshika & Anirudh — 3 Months 💜

A little anniversary site. Lavender theme, floating hearts & lilies, five pages:
Home, Photos, Our Song, Letter, and a scratch-to-reveal Surprise.

## Run it
It's a static site — no build step. Just open `index.html`, or serve the folder:

```bash
python3 -m http.server
# then visit http://localhost:8000
```

A local server (rather than opening the file directly) is recommended so the
saved photos in `.image-slots.state.json` load correctly.

## Files
- `index.html` — the whole site
- `support.js` — runtime for the page
- `image-slot.js` — drag-and-drop photo frames
- `.image-slots.state.json` — saved photos (hero + gallery)
- `.nojekyll` — tells GitHub Pages to serve the dotfile above

## GitHub Pages
Push to a repo, then enable Pages (Settings → Pages → deploy from `master`, root).
The `.nojekyll` file makes sure the saved photos are served.

Made with all my love. ♡
