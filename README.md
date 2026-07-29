# Image Compressor

A free, static image compressor that runs entirely in the browser. Drop in a JPG, PNG, or WEBP file and it's resized and re-encoded on-device — nothing is uploaded, nothing touches a server.

Compared to most compressor tools, downloads keep the **original filename** with a `-compress` tag added (e.g. `vacation.jpg` → `vacation-compress.jpg`), so you always know which file is which.

## Features

- Drag-and-drop or click-to-choose, multiple files at once
- JPG, PNG, and WEBP support
- Live quality slider — recompresses instantly as you drag
- Optional PNG → JPEG conversion for much smaller files (drops transparency)
- Per-file size comparison and percent saved
- "Download all" for batch export
- Zero dependencies, zero build step — one HTML file

## Run it locally

Just open `index.html` in a browser. No server, no install, no build.

## Deploy to GitHub Pages (free, no domain needed)

1. Create a new **public** repository on GitHub.
2. Upload `index.html` (drag it into the repo page, or `git push`).
3. Go to **Settings → Pages**, and under "Build and deployment" set **Source: Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. Wait about a minute — your site will be live at:
   `https://<your-username>.github.io/<repo-name>/`

Every time you push a change to `index.html`, the live site updates automatically within a minute or two.

## License

MIT — see [LICENSE](LICENSE).
