# PUKUPET — Public Demo

Playable demo build of **PUKUPET**, a one-button pet-care game for YouTube Playables.
This repository holds only the distribution build; the source repository stays private.

- Demo: https://play-mogupet.github.io/pukupet-demo/
- Build: `index.html` (single-file game) + `pets-atlas.png` (sprite atlas)
- Initial bundle: ~49 KB (HTML gzip + atlas), 62 KB HTML
- UI language of this build: Japanese (`ja-JP`) — in Playables the SDK supplies the player's language (ja / ko / en / zh-Hant)

The `main` branch is served directly by GitHub Pages (`.nojekyll` present).

## What is in the demo

- Hatching, feeding, bathing, one-button walk (20 s)
- 12 species, 3 growth stages, offline decay
- Coins and a small shop

## Notes

- Ad SDK calls are intentionally absent in this demo build.
- No analytics, no accounts, no personal data.
