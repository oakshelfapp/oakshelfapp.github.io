# OakShelf website

The site at https://oakshelfapp.github.io: plain HTML, no build step. GitHub Pages serves the root of `main`, so **every push to `main` goes live**.

Preview: `python -m http.server 8000`, then open http://localhost:8000.

- `privacy.html` is the only copy of the policy: the app links to it. Change its date with its text.
- `app-ads.txt` must stay at the root: AdMob reads it there.
- The page colors in `index.html` are the ten in the app.
- App screenshots and `img/next-chapter.mp4` are recordings of the real app, in English, with a sample library; the thumb dot in the video is drawn on. Private shelves refuse screenshots, so that one comes from the Design Catalog. `og.png` is the first screen of the page at 1200 × 630.
- The Aa panel is the app's own sheet rebuilt in HTML: change it when the app's sheet changes.
- Book covers and texts are Standard Ebooks editions, dedicated to the public domain (CC0 1.0): https://standardebooks.org.
- Fonts are under the SIL Open Font License, see `fonts/`.
