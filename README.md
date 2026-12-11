# Digitizing path finder

A browser app that reads a piece of artwork and draws a suggested machine-embroidery digitizing path. Everything runs in the browser: images are never uploaded anywhere.

## What it does

- Reduces the artwork to a set number of thread colors and splits it into stitch objects.
- Picks a stitch type for each object from its width: running stitch under 1 mm, satin from 1 to 7 mm, tatami fill above that.
- Orders objects back to front, then searches every color order (up to six colors) for the one with the fewest trims.
- Routes each move between same-color objects under shapes that a later color will cover, so it needs no trim. Moves that can't be hidden get a trim when they're longer than the trim limit.
- Lists each object with its size, stitch angle, underlay, pull compensation and a rough stitch count. Objects can be moved earlier or later, with undo.

## Reading the path image

| Mark | Meaning |
| --- | --- |
| Numbered circle | Object number, placed at its entry point (green ring = start) |
| Arrow | Sewing direction from entry to exit |
| Red dots with a dark edge | Same-color travel hidden under a later color |
| Plain red dots | Same-color travel left showing; a black bar across it means a trim |
| Yellow dashes | Move to the next color (color change) |
| Orange triangles | Overlap: point from the color on top toward the color it covers |
| Black square | End of the design |

## Settings

Thread colors, design width in mm, speck size to ignore, trim threshold, detail level, fabric (woven, knit, towel, cap), whether the background is left unstitched, and whether each color stays together. Settings are remembered in the browser.

## Running it

It's a static site with no build step.

- **Locally:** run any static server in this folder, for example `python3 -m http.server 8000`, then open http://localhost:8000. Opening `index.html` straight from disk also works, but offline install needs a server.
- **GitHub Pages:** in the repository, open Settings → Pages, choose "Deploy from a branch", pick `main` and `/ (root)`, and save. The app is then at `https://<your-user>.github.io/<repo-name>/`.

Once served over HTTPS it can be installed as an app from the browser (the install icon in the address bar in Chrome or Edge) and works offline.

## Limits

This is a planning aid, not an auto-digitizer: it doesn't write stitch files (DST, PES, EMB). Stitch counts and sew times are rough. It works best on clean, flat logo-style artwork; photos break into many small objects, so use fewer colors and a larger speck size for them.

## Files

- `index.html` – the whole app (markup, styles and script)
- `manifest.webmanifest`, `sw.js`, `icons/` – install and offline support
