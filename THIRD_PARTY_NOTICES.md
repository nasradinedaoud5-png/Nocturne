# Third-party notices

Sonarel is built with the open-source components below. Each keeps its own licence;
their licence texts ship with the packages (`node_modules/<package>/LICENSE`) and must be
kept when the application is distributed.

**This list covers the direct dependencies only** (checked on 2026-11-03 from the `license`
field of each package). Indirect dependencies were **not** analysed: regenerate a full
report before each public release (for example with `npx license-checker --production`).

## Bundled in the application (`dependencies`)

| Package | Licence |
|---|---|
| react, react-dom | MIT |
| vite, @vitejs/plugin-react, @tailwindcss/vite | MIT |
| music-metadata | MIT |
| electron-updater | MIT |
| taglib-wasm 2.5.1 (writes tags into audio files) | MIT; contains TagLib, LGPL-2.1-or-later / MPL-1.1 |
| @msgpack/msgpack (used by taglib-wasm) | ISC |
| buffer | MIT |
| idb-keyval | Apache-2.0 |
| lucide-react (icons) | ISC |
| @fontsource/syne, @fontsource/plus-jakarta-sans, @fontsource/jetbrains-mono (fonts) | SIL Open Font License 1.1 |

TagLib is used unmodified, as the separate file `resources/app.asar.unpacked/node_modules/taglib-wasm/dist/taglib-web.wasm`,
which can be replaced by another build. Its licence text and the instructions to rebuild it are in the same package
(`legal/COPYING.LGPL`, `NOTICE`).

## Build and packaging tools (`devDependencies`)

electron, electron-builder, tailwindcss, tsx, concurrently, wait-on, autoprefixer,
@types/* : MIT. typescript : Apache-2.0.

## Online services contacted by the optional track identification

iTunes Search API (Apple), MusicBrainz and Cover Art Archive (MetaBrainz Foundation).
Their terms of use apply to the data and images they return; check them before any
commercial release.
