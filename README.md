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
| `assets/setup-fantasy-gatehouse.webp` | `web/public/images/static/setup-fantasy-gatehouse.webp` |
| `assets/market-of-mirrors.webp` | `web/public/images/scenes/a-market-of-mirrors-sells-216aadeb.webp` |
| `assets/epilogue-fantasy-vault-dawn.webp` | `web/public/images/static/epilogue-fantasy-vault-dawn.webp` |
| `assets/adventure.webp` | `docs/screenshots/adventure.webp` |
| `assets/og-image.png` | `web/public/og-image.png` |
| `assets/favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | `web/public/` |

Keep the palette, type pairing, and interaction states aligned with
[`docs/styling.md`](https://github.com/inkdeep-dev/inkdeep/blob/main/docs/styling.md) when editing.
