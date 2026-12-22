# Add a feature with CLI or AI

`npx wp-tooling add` generates a class and its test stub from the `@rtcamp/wp-tooling` scaffold catalogue. The `/scaffold` skill runs the same command, then writes the tests and the implementation. The engine only writes new files: you add the class to `Main::CLASSES` yourself, or the skill does it after you approve the change.

The example adds an `acme_blog_site_name` shortcode to Acme Blog that returns the escaped site title.

## Before generating

Finish [initialization](initialization.md). Take your namespace from `composer.json`; the examples use `rtCamp\Theme\Acme_Blog` and text domain `acme-blog`.

Classes go under `inc/Modules/<Kind>/` and tests under `tests/php/inc/`, mirroring `inc/`. Every class is registered directly in `Main::CLASSES`; the theme has no modules. Block sources go in `src/blocks/` and build into `assets/build/blocks/`.

Post types, taxonomies, REST controllers, CLI commands, cron jobs and user roles belong in a plugin, so they survive a theme switch. Generate them there.

## CLI route

List the available scaffolds:

```bash
npx wp-tooling list --json
```

Preview the shortcode with this theme's paths:

```bash
npx wp-tooling add wp/shortcode --non-interactive --json --dry-run \
  --namespace='rtCamp\Theme\Acme_Blog\Modules\Shortcodes' \
  --base_path=inc/Modules/Shortcodes \
  --tests_namespace='rtCamp\Theme\Acme_Blog\Tests\inc\Modules\Shortcodes' \
  --tests_path=tests/php/inc/Modules/Shortcodes \
  --tag=acme_blog_site_name --class=SiteName
```

Remove `--dry-run` to generate `inc/Modules/Shortcodes/SiteName.php` and `tests/php/inc/Modules/Shortcodes/SiteNameTest.php`. The wiring snippet in the output names a module file; in this theme, add the entry to `Main::CLASSES` in `inc/Main.php` instead:

```php
\rtCamp\Theme\Acme_Blog\Modules\Shortcodes\SiteName::class,
```

Keep the existing entries. The output also lists `rtcamp/wp-primitives` under installs; it is already installed.

Add a failing test to the generated test class:

```php
/**
 * Render the site name with HTML escaped.
 */
public function test_escapes_the_site_name(): void {
    update_option( 'blogname', 'Acme & Partners' );
    $this->assertSame( 'Acme &amp; Partners', do_shortcode( '[acme_blog_site_name]' ) );
}
```

Extend the theme's `Tests\TestCase` and keep the generated registration test. Then make `render()` return:

```php
return esc_html( get_bloginfo( 'name' ) );
```

Add a plain-title case and run `npm run test:php -- --filter SiteNameTest` and the PHP checks in [Local development](local-development.md#check-a-change).

## AI route

In Claude Code, describe the feature:

```text
/scaffold Add an acme_blog_site_name shortcode to Acme Blog that returns the
escaped WordPress site title. Use SiteName under inc/Modules/Shortcodes,
tests under tests/php/inc/Modules/Shortcodes, and register it in Main::CLASSES.
Test registration, a plain title, and a title containing an ampersand.
```

The skill confirms the conventions and a test checklist with you, shows the wiring change before applying it, writes failing tests, implements the feature and runs `composer phpcs:fix`, `composer phpcs`, `composer phpstan` and the tests. It asks before installing or building anything. Review the diff and the test results.

Generated code is held to the same checks as hand-written code ([`phpcs.xml.dist`](../phpcs.xml.dist), [`phpstan.neon.dist`](../phpstan.neon.dist), [`eslint.config.mjs`](../eslint.config.mjs), [`.stylelintrc.json`](../.stylelintrc.json)); [AGENTS.md](../AGENTS.md) lists the conventions.

## Verify and continue

Add `[acme_blog_site_name]` in a Shortcode block; the front end shows the site title with any HTML escaped.

Each scaffold's inputs and defaults are in its `scaffold.json` in the [scaffold catalogue](https://github.com/rtCamp/wp-tooling/tree/main/node-packages/wp-tooling/scaffolds), and the [engine reference](https://github.com/rtCamp/wp-tooling/blob/main/node-packages/wp-tooling/docs/ai-orchestration.md#2-the-engine-surface) covers the options. The [shortcode reference](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/abstracts.md#abstractshortcode) lists what a shortcode class can override.

## Troubleshooting

| Symptom | Check and next action |
| --- | --- |
| Files appear under `includes/` or in the wrong namespace | Pass `--namespace`, `--base_path` and the test flags shown above, and check the `--dry-run` output first. |
| `EMISSINGINPUT` | Add the inputs listed in `missingDetails` and run it again. |
| Shortcode shows as literal text | Check `Main::CLASSES`, the namespace and path, and the active theme. |
| Feature runs twice | It is listed twice in `Main::CLASSES`. Keep one. |
| Generated block has no assets | Run `npm run build:dev` and check that `assets/build/blocks/<block>/` exists. |
