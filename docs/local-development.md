# Local development

Running WordPress, editing source, checking a change and building for an initialized theme. Commands run from the theme directory; the examples assume the folder is `acme-blog`.

## Start and stop WordPress

```bash
npm run wp-env start
npm run wp-env run cli -- wp theme activate acme-blog
```

| Site | URL | Used for |
| --- | --- | --- |
| Development | `http://localhost:5890` (`admin` / `password`) | Manual testing |
| Tests | `http://localhost:5891` | The PHPUnit suite ([`.wp-env.tests.json`](../.wp-env.tests.json)); `npm run test:php` starts it |

Each has its own database. `wp theme activate` takes the folder name, not the theme name. Stop them with `npm run wp-env stop` and `npm run wp-env -- stop --config=.wp-env.tests.json`. If the ports are taken, set `WP_ENV_PORT`: `WP_ENV_PORT=5892 npm run wp-env start`, or `WP_ENV_PORT=5893 npm run test:php` for the test site.

With an existing WordPress install, start and activate it the usual way and run the commands below from this directory.

## Edit source and see the result

| Edit | Output / purpose |
| --- | --- |
| `theme.json`, `templates/`, `parts/`, `patterns/`, `styles/` | Theme configuration and block markup; no build needed. |
| `src/css/`, `src/js/` | `assets/build/css/` and `assets/build/js/`. |
| `src/js/frontend/modules/` | Interactivity modules in `assets/build/js/modules/`. |
| `src/components/<name>/<name>.{js,scss}` | `assets/build/js/components/<name>.js` and `assets/build/css/components/<name>.css`. The component PHP stays in `src/components/`. |
| `src/blocks/` (when you add blocks) | `assets/build/blocks/`. |
| `inc/`, `template-parts/` | PHP. Loads on the next request. |

`assets/build/` is generated; don't edit it. [Asset building](asset-building-process.md) covers entry names and enqueueing.

| Command | What it runs |
| --- | --- |
| `npm start` | Both watchers below, in parallel. |
| `npm run start:assets` | Watches `src/css` and `src/js`; BrowserSync live reload on port 3001 when HMR is on. |
| `npm run start:blocks` | Block dev server with Fast Refresh for block editor components. |
| `npm run build:dev` | One-off development build of assets and blocks. |

If the Site Editor ignores an edit to a template file, the template was probably customized in WordPress; reset the customization first.

### Automatic reload

Copy `.env.local.example` to `.env.local` (gitignored) and set `WP_HOST` to your site's hostname; for `wp-env` use `WP_HOST=localhost`. HMR is on by default and needs `WP_ENVIRONMENT_TYPE` to be `local`, which `wp-env` sets. Block Fast Refresh also needs `SCRIPT_DEBUG`. See [Live reload and block HMR](hmr.md) for HTTPS, custom ports and turning it off.

## Check a change

Run the focused test first, then everything before opening a pull request.

```bash
# PHP tests in the wp-env test site. pretest:php starts it and runs composer install there if needed.
npm run test:php -- --filter AuthorBioTest   # one test class
npm run test:php                             # the whole suite

# PHP style and static analysis, on the host (PHP 8.2+).
composer phpcs         # PHPCS (rtCampWP ruleset)
composer phpcs:fix     # PHPCBF, fixes what it can
composer phpstan       # PHPStan

# JavaScript, CSS and package.json.
npm run test:js
npm run lint:js
npm run lint:css
npm run lint:package-json
```

`npm test` runs `test:js` and `test:php`, and `npm run lint:all` runs the four lint scripts. The test site has `WP_DEBUG` on, which the logger tests need. After editing `.wp-env.tests.json`, restart the test site with `npm run wp-env -- start --config=.wp-env.tests.json`.

CI runs the same checks through [`.github/workflows/test-measure.yml`](../.github/workflows/test-measure.yml), using the jobs in [wp-shared-workflows](https://github.com/rtCamp/wp-shared-workflows).

## Build for delivery

```bash
npm run build:prod
```

`assets/build/` is gitignored, so your deployment has to run this build (or an equivalent) before the theme goes live.

## Troubleshooting

| Symptom | Check and next action |
| --- | --- |
| `wp-env` won't start | Run `docker info` and start Docker. For a port in use, set `WP_ENV_PORT`. |
| Front-end assets return 404 | Run `npm run build:dev` and check that the theme is active. |
| CSS rebuilds but the page doesn't reload | Check `WP_ENVIRONMENT_TYPE`, the watcher and the BrowserSync port; see [HMR](hmr.md). |
| HTTPS reload is blocked | Check that `WP_SSL_KEY` and `WP_SSL_CERT` point to certificates for the site's hostname; see [HMR](hmr.md). |
| New PHP class doesn't load | Check the namespace, path and `Main::CLASSES`; see the [Development guide](../DEVELOPMENT.md#add-a-class). |
