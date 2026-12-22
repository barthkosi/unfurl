# Unfurl (`AGENTS.md`)

This repository is a static, zero-build-step Open Graph image editor. Cloudflare Workers Assets (`wrangler.jsonc`) serve the repo root as-is, and `watch.js` serves the same files locally with live reload. The homepage is `index.html` at `/`.

## Default UI Template & Component Library (`components/interface/`)

When restyling Unfurl, **look in `components/interface/` first** and reuse the shared Icon Factory workbench UI rather than inventing one-off controls or styles:

- **`styles/color.css`** — Semantic color tokens (light theme default + `[data-theme="dark"]`).
- **`styles/typography.css`** — Font family variables (`--font-sans` defaults to `Manrope`; override `--font-sans` in the tool's own CSS if a different typeface is requested), size/metric tokens (`--body-sm/md/lg-size`, `--label-xs/sm/md/lg-size`), and the responsive typography scale (`.display`, `h1`–`h6` / `.h1`–`.h6`, `.body-sm`/`.body-md`/`.body-lg`, `.label-xs`/`.label-sm`/`.label-md`/`.label-lg`).
- **`components/interface/components.css`** — Default stylesheet that `@import`s `color.css` and `typography.css`, includes global base/reset rules, and defines the workbench layout shell and interface component styles.
- **`components/interface/components.js`** — Exposes `window.IF` with vanilla JS factories for tabs, sections, inputs, sliders, switches, dropdowns, color swaps, and standard SVG icons.
- **`index.html`** — The live Unfurl editor: OG canvas, floating toolbar, export popover, and a three-tab sidebar (Controls, Layout, Layers).
- **`style.css`** — Tool-only styles layered on top of the shared kit, including the OG viewport, preset cards, and layer rows.
- **`components/interface/template.html`** — Copy of the starter skeleton. Its stylesheet and script paths are relative to `components/interface/`; the root `index.html` is the file to edit.

### Reference Implementation

Keep shared tokens, layout, and controls in `components/interface/`, and put Unfurl-specific markup, canvas code, and CSS in the root files.

## Building Unfurl

1. Edit `index.html` and `style.css`. Add extra scripts or assets next to them as needed.
2. Link the shared UI kit with root-relative paths (`components.css` automatically imports `color.css` and `typography.css`):
   ```html
   <link rel="stylesheet" href="./components/interface/components.css" />
   <link rel="stylesheet" href="style.css" />
   <script src="./components/interface/components.js"></script>
   ```
3. Run `npm run watch` (or `npm run dev`) and open `http://localhost:5501/`. The server serves the repo root and reloads the browser when files change.
4. Do not add a bundler or build step — files in this repo are served statically as-is.
5. Keep this a single-tool repo: one editor at `/`, with shared UI in `components/interface/` and tokens in `styles/`.
