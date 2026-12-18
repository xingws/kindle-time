# AGENTS.md

## What this is

A static, no-build web page that shows a full-screen clock (time, date, Chinese lunar date) in the Kindle experimental browser. Served from GitHub Pages at https://lecepin.github.io/kindle-time/ (also http://ktime.leping.fun/). There is no package.json, bundler, test suite, or CI — just files committed to the repo root.

## Layout

| File | Role |
| --- | --- |
| `index.html` | Markup + inline CSS. Loads `calendar.min.js` then `index.min.js`. |
| `index.js` | Human-readable source for the clock logic. **Not loaded by the page.** |
| `index.min.js` | Babel-transpiled ES5 build of `index.js`. This is what actually runs. |
| `calendar.min.js` | Vendored [calendar.js](https://github.com/jjonline/calendar.js) lunar calendar (global `calendar`). Do not hand-edit. |
| `time.ttf` | Seven-segment display font used for the clock digits. |

## Critical: edit source, then rebuild the bundle

`index.html` only loads `index.min.js`, so changes to `index.js` have no effect until the bundle is regenerated. `index.min.js` is committed; there is no script that does this. After editing `index.js`, regenerate it with Babel, e.g.:

```sh
npx @babel/cli index.js --out-file index.min.js --presets @babel/preset-env
```

The existing bundle is plain ES5 (`"use strict"`, `var`, `function`, `String.prototype.concat` instead of template literals), so `@babel/preset-env` with no targets reproduces the current style. Keep the two files in sync and commit them together.

## Kindle browser constraints

The target is an old, non-updating WebKit engine on e-ink hardware — favor maximum compatibility:

- Ship ES5 in `index.min.js`; avoid APIs that Kindle WebKit lacks (no `fetch`, no modern `Date` formatting helpers, etc.). Historical commit `8c83d8e` ("fix: kindle compatibility") exists because of this.
- Keep `-webkit-`-prefixed CSS (`-webkit-transform-origin`).
- E-ink is monochrome and slow: avoid animations, transitions, and shadows.

## Behavior notes

- **Timezone is hardcoded to UTC+8.** `render()` computes local time, adds the offset, then adds 8 hours, so the clock always shows China time regardless of the device timezone (working around Kindle timezone bugs). All date fields are read via `getUTC*`.
- Renders once per second with `setInterval`; DOM writes are guarded by `if (innerHTML != newText)` to avoid needless e-ink refreshes.
- URL query parameters (parsed by `geturl`, read into `config`):
  - `fs` — clock font size in rem (default `7`); date = `fs/2.5`, lunar line = `fs/4`.
  - `r` — rotation in degrees (default `0`), applied as a CSS transform.
  - `l` — `en` for English weekday labels; otherwise Chinese (`星期X`).
  - `s` — `1` / `true` appends seconds in a smaller `.sec` span; off by default because it forces a per-second e-ink refresh.
  - Example: `?fs=10&r=90`. Documented in `README.md`.
- The `.app` element is absolutely positioned at 50%/50% and translated back with `translate3d(-50%,-50%,0)`, so the transform string in JS must keep both the rotation and the translate.

## Previewing

`index.html` uses relative script paths, so open it over HTTP rather than `file://` if fonts/scripts misbehave:

```sh
python3 -m http.server
```

## Conventions

Commits are small and use mixed plain (`Update index.html`) and conventional (`feat:`, `fix:`, `build:`) subjects. `README.md` is the Chinese default; `README.en.md` is the English version, and the two link to each other at the top.
