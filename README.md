# OakShelf website

The site at https://oakshelfapp.github.io: plain HTML, no build step. GitHub Pages serves the root of `main`, so **every push to `main` goes live**.

Preview: `python -m http.server 8000`, then open http://localhost:8000.

- `privacy.html` is the only copy of the policy: the app links to it. Change its date with its text.
- `app-ads.txt` must stay at the root: AdMob reads it there.
- The page colors in `index.html` are the ten in the app.
- Book covers and spines use the color pairs of the app's generated covers (`BookCover.kt`).
- App screenshots come from the Design Catalog, in English. `og.png` is the first screen of the page at 1200 × 630.
- Fonts are under the SIL Open Font License, see `fonts/`.
