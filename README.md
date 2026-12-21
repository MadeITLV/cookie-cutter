# Imprint cookie cutter maker

Turn your own SVG or PNG drawing into a 3D-printable cookie cutter with imprint lines. It runs entirely in the browser, and your file is never uploaded.

**Try it: [cookie-cutter.ronny.lv](https://cookie-cutter.ronny.lv/)**

![3D preview of a generated cutter](docs/screenshot-3d.png)

![3D preview of the cookie the cutter makes](docs/screenshot-cookie.png)

![Cookie plan showing the cut line and the imprint lines](docs/screenshot-plan.png)

## How it works

1. Pick a dough preset and the size of the cookie.
2. Open an SVG or PNG, or drop it anywhere on the page. The biggest closed shape becomes the cutting edge. Everything else becomes an imprint: stroked lines turn into ridges and filled shapes into raised areas.
3. Check the 3D cutter. The “3D cookie” tab shows the cookie it will make, with the imprint pressed in to its real depth.
4. Download the STL and print it.

That is the simple view. The "Advanced" switch at the top of the page shows the rest: the job of every part, the imprint depth, the supports behind the ridges, the cutting edge and the lip.

## Development

The whole tool is one file, `index.html`. Open it in a browser or serve the folder with any static server. Every push to `main` deploys it to GitHub Pages.
