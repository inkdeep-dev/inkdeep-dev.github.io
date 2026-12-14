# Inkdeep

The public homepage for [Inkdeep](https://inkdeep-dev.github.io/inkdeep/), a solo text adventure
you play by typing.

It is a single static page: `index.html`, `styles.css`, and the art in `assets/`. There is no build
step and no JavaScript.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy

GitHub Pages serves this repository from the `main` branch root (Settings → Pages → Deploy from a
branch → `main` / `/`). Pushing to `main` publishes the site at <https://inkdeep-dev.github.io/>.

## Assets

The art, favicon, and social image are copied from the app in
[`inkdeep-dev/inkdeep`](https://github.com/inkdeep-dev/inkdeep):

| File | Source |
| --- | --- |
| `assets/landing-dungeon-gate.webp` | `web/public/images/static/landing-dungeon-gate.webp` |
| `assets/epilogue-fantasy-vault-dawn.webp` | `web/public/images/static/epilogue-fantasy-vault-dawn.webp` |
| `assets/shot-floors.webp`, `shot-loot.webp`, `shot-words.webp`, `shot-ending.webp` | Captured from a local run of the app against a hand-written demo model (`INK_DEEP_MODEL=demo`, seed `480`), then cropped to the encounter, inventory, free-text box, and epilogue cards |
| `assets/og-image.png` | `web/public/og-image.png` |
| `assets/favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | `web/public/` |

Keep the palette, type pairing, and interaction states aligned with
[`docs/styling.md`](https://github.com/inkdeep-dev/inkdeep/blob/main/docs/styling.md) when editing.
