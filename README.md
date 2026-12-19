# Imprint cookie cutter maker

Turn your own SVG or PNG drawing into a 3D-printable cookie cutter with imprint lines. It runs entirely in the browser, and your file is never uploaded.

**Try it: [cookie-cutter.ronny.lv](https://cookie-cutter.ronny.lv/)**

![3D preview of a generated cutter](docs/screenshot-3d.png)

![Cookie plan showing the cut line and the imprint lines](docs/screenshot-plan.png)

## How it works

1. Open an SVG or PNG, or drop it anywhere on the page.
2. The biggest closed shape becomes the cutting edge. Everything else becomes an imprint: stroked lines turn into ridges and filled shapes into raised areas. You can change the job of any part.
3. Pick a dough preset, adjust the size, then download the STL and print it.

## Development

The whole tool is one file, `index.html`. Open it in a browser or serve the folder with any static server. Every push to `main` deploys it to GitHub Pages.
