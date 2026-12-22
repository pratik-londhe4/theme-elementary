# Asset building

How the theme builds CSS, JavaScript, Interactivity API modules, fonts and SVGs. Edit files under `src/`; the build writes to the gitignored `assets/build/`, which is overwritten on every build. [Local development](local-development.md) has the watch and build commands, and [`webpack.config.js`](../webpack.config.js) the configuration.

## What gets built

| Source | Output | Notes |
| --- | --- | --- |
| `src/css/{frontend,admin,editor}/` | `assets/build/css/<context>/` | Extracted with `MiniCssExtractPlugin`, minified with `CssMinimizerPlugin` in production. |
| `src/js/{frontend,admin,editor}/` | `assets/build/js/<context>/` | Babel. `webpack-remove-empty-scripts` drops empty script entries, so a CSS-only folder emits no `.js`. Editor scripts build separately to keep Fast Refresh. |
| `src/js/frontend/modules/` | `assets/build/js/modules/` | Interactivity API modules only, built by the `moduleScripts` entry. |
| `src/components/<name>/<name>.{js,scss}` | `assets/build/js/components/`, `assets/build/css/components/` | The component's PHP stays in `src/components/<name>/<name>.php`. |
| `src/fonts/` | `assets/build/fonts/` | Copied. |
| `src/images/svg/` | `assets/build/images/svg/` | Optimized with SVGO. A file that fails to optimize is copied unchanged. |

The three contexts are front end, wp-admin and block editor.

## Add a script or module

`readAllFileEntries` in `webpack.config.js` finds every file in the context folders, so a new file needs no config change:

1. Add the file, for example `src/js/frontend/my-script.js`, or `src/js/frontend/modules/my-module.js` for an Interactivity module.
2. Run `npm run build:dev`.
3. Register and enqueue it in `inc/Core/Assets.php` like the existing entries. Being built doesn't enqueue it. The [`AssetLoader` reference](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/loaders.md#assetloader) lists the methods.

Files whose names start with `_` aren't built on their own. Use that for partials that other files import, such as `_variables.scss` or `_helpers.js`.

## Blocks, styles and Tailwind

Custom blocks keep their sources and `block.json` under `src/blocks/` and build into `assets/build/blocks/`; register them from that output. The starter's templates don't need a custom block.

SCSS globals and mixins live in `src/css/globals/` and `src/css/mixins/`. Tailwind has its own entry; see [Tailwind](tailwind.md).
