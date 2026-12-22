# Live reload and block editor HMR

`npm start` runs two watchers in parallel:

- `start:assets` runs BrowserSync on port 3001 in snippet mode, so the site URL doesn't change. CSS changes are injected without a reload; PHP, HTML and JS changes reload the page.
- `start:blocks` runs webpack-dev-server with Fast Refresh on port 8887 (`BLOCKS_DEV_SERVER_PORT`) once you have block sources. Changes to block editor components are swapped in without a reload, and block state is kept.

## Requirements

PHP only enqueues the BrowserSync client when `WP_ENVIRONMENT_TYPE` is `local`. Block Fast Refresh also needs `SCRIPT_DEBUG`. `wp-env` sets both; for other sites add to `wp-config.php`:

```php
define( 'WP_ENVIRONMENT_TYPE', 'local' );
define( 'SCRIPT_DEBUG', true );
```

Copy `.env.local.example` to `.env.local` (gitignored) and set `WP_HOST` to the site's hostname without protocol or port. For `wp-env` it is `localhost`.

```
WP_HOST=yoursite.local
```

## How it works

`start:assets` runs `wp-scripts start` without `--hot`, using `webpack.config.js`. When webpack rebuilds into `assets/build/`, BrowserSync tells the browser. It watches `assets/build/css/**/*.css`, `assets/build/js/frontend/**/*.js`, `assets/build/js/modules/**/*.js`, and `**/*.php` and `**/*.html` outside `vendor/` and `assets/build/`. BrowserSync is added to the scripts config only, so a single instance starts.

PHP enqueues the client from `{scheme}://{host}:3001/browser-sync/browser-sync-client.js`, taking the scheme and host from `is_ssl()` and `home_url()`.

`start:blocks` runs `wp-scripts start --hot` with `webpack.blocks.config.js`, a wrapper around the `@wordpress/scripts` config. The wrapper:

- removes the `/build` proxy that wp-scripts adds, which block HMR doesn't use and which is hardcoded to `localhost:8887`
- sets the port from `BLOCKS_DEV_SERVER_PORT`
- limits `allowedHosts` to `localhost` and `WP_HOST`, so the HMR WebSocket works on a custom hostname without accepting any host

## Settings in `.env.local`

| Key | Default | Effect |
| --- | --- | --- |
| `ENABLE_HMR` | on | `0`, `false`, `no` or `off` stops both the BrowserSync server and the PHP client. `npm run init -- --disable=hmr` sets it. The dependencies stay installed. |
| `DISABLE_BS` | off | `1`, `true`, `yes` or `on` stops PHP enqueuing the client; the server still runs. |
| `BS_PORT` | 3001 | BrowserSync port. If you change it, also set the client URL constant below. |
| `BLOCKS_DEV_SERVER_PORT` | 8887 | Block dev server port. plugin-elementary uses 8886 and `wp-env` 8888 and 8889, so the plugin and theme can run together. No PHP constant is needed. |
| `WP_SSL_KEY`, `WP_SSL_CERT` | | Certificate paths for an HTTPS site, so the client on port 3001 is served over HTTPS too. The site's certificate covers any port. |

To load the client from another port, host or proxy, define the URL in `wp-config.php`. It replaces the derived URL.

```php
define( 'ELEMENTARY_THEME_BROWSER_SYNC_URL', 'https://yoursite.local:3002/browser-sync/browser-sync-client.js' );
```

LocalWP on macOS keeps its certificates in `~/Library/Application Support/Local/run/router/nginx/certs/<domain>.key` and `.crt`.

BrowserSync needs its own port because proxy mode would change the site URL and break WordPress redirects and cookies.

If reload doesn't work, check `WP_ENVIRONMENT_TYPE`, `ENABLE_HMR`, the watcher output, ports in use, and certificate or WebSocket errors in the browser console.

See also [Local development](local-development.md) and [Asset building](asset-building-process.md).
