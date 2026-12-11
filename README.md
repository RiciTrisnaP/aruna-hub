# Aruna Hub

One page that gathers everything about Aruna HPV Home: both websites, the key PDFs, the 3D/CAD
models per version with their PCB PDFs, related claude.ai artifacts, and the project timeline.

- `index.html`: the page (no build step; fonts from Google Fonts).
- `pdf/`: the PDFs the page links to. The v1.5 documents (investor, cost estimate, R&D plan) are
  exports of their Claude Docs; the v1.4 ones are kept as an archive. PCB PDFs come from
  `cad/v1.4_*/kicad` and `cad/v1.5_*/kicad`.
- `img/`: one 720 × 450 WebP render per model version, from `cad/<version>/renders/`.

Download buttons use the claude.ai downloads capability when the page runs as an artifact, and a
plain download link everywhere else (e.g. on Vercel). The CAD .zip packages are not published yet.

Serve the folder with any static server (`python3 -m http.server`) and open `index.html`.
Published artifact copy: https://claude.ai/artifact/A14YpSgThMdfSjcavSf58z

**Deploy (Vercel):** like Inside Aruna, push only this folder to its own repository with a subtree
split, then import that repository in Vercel (framework preset "Other", no build command):

```bash
git subtree split --prefix=web/aruna-hub -b aruna-hub-split
```
