# OakShelf website

The site at https://oakshelfapp.github.io: plain HTML, no build step. GitHub Pages serves the root of `main`, so **every push to `main` goes live**.

Preview: `python -m http.server 8000`, then open http://localhost:8000.

- `privacy.html` is the only copy of the policy: the app links to it. Change its date with its text.
- `app-ads.txt` must stay at the root: AdMob reads it there.
- When a store page is live, turn its `<span>` in `.stores` into an `<a href>` and drop "Coming soon". Change the answer to "When can I install it?" too.
- `img/logo.svg` is the app's Home header: the books from `icon.svg` and the name in Source Serif 4 SemiBold, drawn as a path.
- The page colors in `index.html` are the ten in the app.
- App screenshots and `img/next-chapter.mp4` are recordings of the real app, in English, with a sample library; the thumb dot in the video is drawn on. Private shelves refuse screenshots, so that one comes from the Design Catalog. `og.png` is the first screen of the page at 1200 × 630.
- The phone to try under "Nothing but the words" is the app's own sheet rebuilt in HTML: change it when the app's sheet changes.
- The sample library is public domain books with their original covers, from Project Gutenberg: https://www.gutenberg.org/ebooks/N with N = 120, 215, 289, 1257, 1342, 2852, 17396, 28885, 34206, 43936. The chapter list of *The Thousand and One Nights* is made up to show a very long contents.
- Fonts are under the SIL Open Font License, see `fonts/`.
