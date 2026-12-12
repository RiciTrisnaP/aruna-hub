# Aruna Hub v1.4

The Aruna Hub for v1.4 Hemat: the v1.4 device (vaginal swab) with the cost-down boards from v1.5,
Rp244k (Bluetooth) and Rp216k (NFC) per device at 1,000 units. Same page as `../aruna-hub/`, with
v1.4 as the active version, the v1.4 Hemat PDFs, and the original v1.4 PDFs as an archive.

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

**Deploy (Vercel):** like Inside Aruna, push only this folder to its own repository with a subtree
split, then import that repository in Vercel (framework preset "Other", no build command):

```bash
git subtree split --prefix=web/aruna-hub-v1.4 -b aruna-hub-v1.4-split
```
