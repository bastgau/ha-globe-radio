# Brand assets

Sources and tooling for the integration's brand images. The images Home Assistant
serves live in `custom_components/globe_radio/brand/` (PNG only); the SVG sources
of the chosen design live in `docs/brand/source/`.

- `render.cjs` — SVG → PNG set (`NODE_PATH=$(npm root -g) node render.cjs <dir>`, needs Playwright).
- `preview.py` — light/dark comparison sheet of several proposals (needs Pillow).

Current design: a radio set with a Wi-Fi signal, in Home Assistant blue (`#00ABF8`) and
dark slate (`#1E293B`). `icon.svg` is the mark, `logo.svg` / `logo-dark.svg` add the "Globe Radio"
wordmark (Inter Bold) for light and dark backgrounds. There is no `dark_icon`: the icon has its
own background-independent colours and reads on both.

To regenerate the PNGs after editing the SVGs:
`NODE_PATH=$(npm root -g) node docs/brand/render.cjs docs/brand/source`, then copy the PNGs to
`custom_components/globe_radio/brand/`.

Produced with the `ha-webdesigner` workflow (`.claude/agents/ha-webdesigner.md`).
