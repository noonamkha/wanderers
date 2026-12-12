# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"Wanderer" is a single-page React 19 + Vite app (plain JSX, no TypeScript, Ant Design UI) that drops the user at a random Google Street View panorama, either anywhere on earth or inside a chosen continent, country or sub-area (province / district / ward). It also opens coordinates from the URL, a pasted Google Maps pair, or a location search. It is deployed to GitHub Pages.

## Commands

```bash
npm run dev        # Vite dev server
npm run build      # production build into dist/
npm run preview    # serve the build
npm run lint       # ESLint (flat config, eslint.config.js)
npm run gadm       # download GADM boundary zips into public/gadm/ and build public/gadm/search-index.json
npm run gadm:index # rebuild src/gadm-index.json from gadm.org + Natural Earth (rarely needed)
```

There is no test suite.

Setup: copy `.env.example` to `.env.local` and set `VITE_GOOGLE_MAPS_API_KEY`. Then run `npm run gadm` once. `public/gadm/` is gitignored because the GADM licence forbids redistribution, so area selection, the location search and country lookup don't work until it is downloaded. The download is large and skips files that already exist.

## Deployment

`.github/workflows/deploy.yml` builds and deploys to GitHub Pages on every push to `master`. CI runs `npm run gadm` and caches `public/gadm`, keyed on `src/gadm-index.json` and `scripts/build-search-index.mjs`. The production API key comes from a repo secret. `vite.config.js` uses `base: './'` so the build works under `/<repo>/`. Fetch runtime assets with `import.meta.env.BASE_URL`, never `/`.

## Architecture

Nearly all the UI and logic is in one file, `src/App.jsx`, about 1,900 lines. `src/gadm.js` holds the geography helpers.

**Google Maps usage keeps costs at zero.** The panorama and the mini map are **Maps Embed API iframes** (`EmbedStreetView`, `MiniMap`), which are free but cannot be controlled or read from code. Finding panoramas uses `StreetViewService.getPanorama` through `@googlemaps/js-api-loader` `importLibrary`, which is not billed. Keep it that way: don't switch to the JS `StreetViewPanorama` / `Map` classes. Because of this:
- The app never knows the viewer's live position. Position, date and place come from the lookup data.
- Each panorama or map gets a new iframe (`key={src}`) instead of a changed `src`, because changing `src` adds browser-history entries.
- Screenshots (`captureTab`, the C shortcut and the copy button) use `getDisplayMedia`, since the iframe's pixels can't be read. This only works on desktop.

**Panorama search pipeline** (top of `App.jsx`):
- `findRandomPano(areas)` picks a random point. With an area chosen, the point is inside the area's real GADM polygon (`randomPointIn`). The function searches with a radius scaled to the area (`searchRadius`) and rejects results outside the polygon.
- `findNearestPano` handles typed or URL coordinates, widening the radius in steps 50 m → 1 km → 50 km.
- `usableNear` works around removed or restricted user-uploaded photos, which the search returns but the viewer can't show. It checks non-Google imagery by id (`checkPano`) and searches rings around a broken result.
- `panoDates` builds the capture-date list. It reads the undocumented `data.time` (the Date is found by type) and, for a user photo, merges in Google's own imagery at the same spot (within `SAME_SPOT_METERS`).

**Navigation / URL / history.** `show(data, history)` in the `Wanderer` component is the single place a found panorama is displayed. It writes the URL as `?lat,lng`, the same format as coordinates copied from Google Maps, and stores `{ pano }` in `history.state`. A `popstate` handler reopens that panorama by id on Back / Forward. `startFromUrl` accepts `?lat=..&lng=..` or any `lat, lng` pair in the query string.

**Geography data (GADM 4.1)** in `src/gadm.js`:
- `src/gadm-index.json` is committed. It lists each country's code, name, levels used (max 4: 0 to 3), continent, ISO2 code and bounding box. It drives `COUNTRIES` and `CONTINENTS`.
- `public/gadm/gadm41_<CODE>_<level>.json.zip` holds the original GADM files. `loadLevel` fetches and unzips them (fflate) on demand and caches the promise; on failure it drops the cache entry so the load can be retried.
- `public/gadm/search-index.json` holds names only (no borders) for every level 1 to 3 area, nested by GID. It powers the location search (`useLocationSearch`, with accent-folding via `fold`).
- `countryAt` identifies the country by checking the countries whose bounding box contains the point, smallest first, with point-in-polygon.
- An "area" is `{ code, level, gid }`. GADM names have their spaces stripped, so `prettyName` puts them back. That function is duplicated in `scripts/build-search-index.mjs`; keep the two in sync.

**State and layout.** User settings are kept in `localStorage` through `loadSetting` / `saveSetting`: selection, map visibility, zoom, panel width and collapsed state, and `modeTheme` for light/dark mode. The `App` root wraps `Wanderer` in an antd `ConfigProvider` for the dark/light algorithm, and `ModeThemeContext` carries the theme. Layout differs between phone (`useIsPhone`: bottom location sheet, double tap to go) and desktop (a resizable side panel with a pinnable mini map). Keyboard shortcuts are handled in one `keydown` effect: Space goes to a new place, S opens search, C copies with a screenshot. They are ignored while typing in a field and when Ctrl, Cmd or Alt is held. Flags are emoji drawn with a bundled Noto Color Emoji subset font (`src/index.css`) so they also render on Windows.

## Conventions

- 4-space indentation. Comments explain *why*, especially quirks of the Google and GADM APIs. Keep that style when changing the code.
- Respect the GADM licence (non-commercial, no redistribution). Never commit `public/gadm/`.
