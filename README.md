# Yuantai Zhang's academic homepage

Plain HTML/CSS/JS, no build step; served by GitHub Pages from `main`.

- `index.html`: home page; `gallery.html`: photo gallery.
- Add photos: `python3 tools/add_photos.py <folder or files>` (needs Pillow), then edit
  titles and `featured` (1, 2, ... = home-page order) in `photos.json` and run
  `python3 tools/add_photos.py --build`. Published copies have all metadata, GPS included, stripped.
- Preview locally: `python3 -m http.server 8766` and open http://localhost:8766.
