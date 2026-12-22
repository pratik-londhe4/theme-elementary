# Tailwind CSS

Tailwind v4 is optional and off by default. When it is on, `GenerateTailwindThemePlugin` reads `theme.json` and writes `_tailwind-theme.css`, which maps the WordPress presets to Tailwind utility namespaces, so a color, font size or spacing value set in `theme.json` is also a Tailwind class. The normal asset build compiles the stylesheet.

## Setup

```bash
npm run init -- --enable=tailwind --yes
npm install
```

This adds the entry and PostCSS config, declares the packages and turns on the theme's Tailwind constant. Webpack needs no change.

## What to edit

| File | Purpose |
| --- | --- |
| `theme.json` | The presets the tokens come from: colors, font sizes, font families, spacing and shadows. |
| `src/css/frontend/tailwind.css` | The entry. Edit and commit it. |
| `src/css/frontend/_tailwind-theme.css` | Generated tokens, rewritten on every build and gitignored. Don't edit it. |
| `postcss.config.js` | Re-exports the shared PostCSS config. |
| `assets/build/css/frontend/tailwind.css` | The compiled stylesheet, enqueued while Tailwind is on. |

The entry scans the project for class names. It imports Tailwind's theme and utilities but not Preflight, a CSS reset that conflicts with the block editor's base styles and `wp-block-styles`. The shared preset is documented in [tailwind-config](https://github.com/rtCamp/wp-tooling/blob/main/node-packages/tailwind-config/README.md).

## Verify a change

Add `class="underline"` to an element in a template, rebuild, and check the front end. Tailwind only scans files, so classes stored only in the database aren't generated.

If compilation fails, check that `npm install` finished and that the entry and token file exist. Restart a running watcher after changing dependencies. To turn Tailwind off, run `npm run init -- --disable=tailwind --yes`, then `npm install`, and rebuild. Check your entry for changes you want to keep first.
