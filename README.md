# ATMC Blue Team Field Guide

One-page static landing hub for `#atmcblueteam`: six curated free blue-team learning resources, a contact email, and a small live-channel link. No build step, no trackers, no cookies, no external requests.

## Preview

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/`.

## Before deploy

- Replace `hello@example.com` in `index.html` (header and footer) with the real contact address.
- Confirm `og:url`, `og:image` and `twitter:image` in `index.html` point at the final Pages URL.

## Deploy

Public repo `atmc-blueteam-fieldguide`, GitHub Pages from `main` / repository root. Content edits to `index.html` keep the printed QR URL valid.

## Notes

- No analytics, cookies, forms, comments or external assets. Fonts, icons and `app.js` are local.
- Fonts are self-hosted Latin `woff2` with `font-display: swap` and system fallbacks; licenses are in `assets/fonts/OFL.txt`.
- The live channel is hack.chat only (`https://hack.chat/?atmc-blue-7q4x`): messages don't persist.
- The QR is generated after deploy from the exact Pages URL and is not stored in this repo.
