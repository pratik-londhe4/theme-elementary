# Development guide

How to add code to the theme by hand, with test-first examples. Read it after [initialization](docs/initialization.md). Generated classes ([Scaffolding](docs/scaffolding.md)) follow the same pattern.

The examples use a theme initialized as Acme Blog: namespace `rtCamp\Theme\Acme_Blog`, text domain `acme-blog`. Use the values from your own `composer.json` and `style.css`. Run commands from the theme directory.

`vendor/rtcamp/wp-primitives/` is the [framework](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/index.md), installed by Composer. Don't edit it; `composer install` overwrites it. `inc/` is the project's code.

## Where code goes

| Location | Purpose |
| --- | --- |
| `inc/Main.php` | `Main::CLASSES` lists every class the theme loads. |
| `inc/Core/` | Services that are always loaded. |
| `inc/Modules/<Kind>/` | Features, one folder per kind (`Settings/`, `Shortcodes/`, `BlockExtensions/`). |
| `inc/Helpers/` | Static helpers. |
| `templates/`, `parts/`, `patterns/`, `styles/`, `theme.json` | Block theme markup and configuration. |
| `src/` | JS, CSS, component and block sources, built into `assets/build/`. |
| `tests/php/inc/` | PHPUnit tests, mirroring `inc/`. |

Namespaces follow PSR-4 from `inc/`: `rtCamp\Theme\Acme_Blog\Modules\ReadingTime` is `inc/Modules/ReadingTime.php`. Don't add `classmap` autoloading.

Every PHP file starts with `declare( strict_types = 1 );`, uses full parameter and return types, and has `@package` / `@since` docblocks. PHPCS requires `self::` inside a `final` class, and exception and error classes written fully qualified (`\WP_Error`) without a `use` import. [AGENTS.md](AGENTS.md) lists the other conventions.

## How a class gets loaded

`functions.php` loads Composer through `inc/Autoloader.php` and calls `Main::get_instance()`. `Main` passes `Main::CLASSES` to the framework `Loader`, which instantiates each class. For a `Registrable` it calls `register_hooks()`, unless the class is `ConditionallyRegistrable` and `can_register()` returns false. A `Shareable` instance is kept in `Main`'s container for `get_shared()`.

A class that isn't in `Main::CLASSES` never runs, even though it autoloads. The framework's [architecture page](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/architecture.md) explains the loop.

## Picking a base

| Feature | Extends / implements |
| --- | --- |
| Settings page | `AbstractSettingsPage` |
| Other admin page | `AbstractAdminPage` |
| Dynamic block rendered by a class | `AbstractBlock` |
| Shortcode | `AbstractShortcode` |
| Feature admins can switch off on the Features settings page | `AbstractThemeFeature` (see `AuthorBio`) |
| Anything else that adds hooks | `Registrable` |
| The same, only in some contexts | `ConditionallyRegistrable` |

Post types, taxonomies, REST endpoints and other content that must survive a theme switch belong in a plugin; see [plugin-elementary's development guide](https://github.com/rtCamp/plugin-elementary/blob/main/DEVELOPMENT.md#add-a-post-type). The [abstracts reference](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/abstracts.md) covers each base class.

A `ConditionallyRegistrable` class decides at load time whether to add its hooks:

```php
final class DevToolbarExtension implements ConditionallyRegistrable {
	public function can_register(): bool {
		return defined( 'WP_DEBUG' ) && WP_DEBUG;
	}

	public function register_hooks(): void {
		// Add dev-only hooks here.
	}
}
```

## Adapt an included example

This needs the author bio shortcode example. Add an assertion for `By Ada Lovelace` to the render test in `tests/php/inc/Modules/Shortcodes/AuthorBioTest.php`, run `npm run test:php -- --filter AuthorBioTest` and check that it fails. Then change the name line in `template-parts/author-bio.php` to:

```php
<p class="elementary-author-bio__name">
	<?php echo esc_html( sprintf( __( 'By %s', 'acme-blog' ), $name ) ); ?>
</p>
```

Init renames the namespace, text domain and constants, but not the `elementary` prefixes inside the examples: the shortcode tag, CSS classes, option names and settings page slug keep them. The `author-bio` feature is on by default under Settings > Features. Put `[elementary_author_bio]` in a Shortcode block, check that the front end shows "By" and the author's name, and rerun the test.

## Add a class

This feature appends a notice to post content. Start with the test, `tests/php/inc/Modules/ReadingTimeTest.php`:

```php
<?php

declare( strict_types = 1 );

namespace rtCamp\Theme\Acme_Blog\Tests\inc\Modules;

use rtCamp\Theme\Acme_Blog\Modules\ReadingTime;
use rtCamp\Theme\Acme_Blog\Tests\TestCase;

final class ReadingTimeTest extends TestCase {
	public function test_appends_the_notice(): void {
		$this->assertSame(
			'Article body<p class="acme-blog-reading-time">Reading time: about one minute</p>',
			( new ReadingTime() )->append_notice( 'Article body' )
		);
	}

	public function test_leaves_empty_content_unchanged(): void {
		$this->assertSame( '', ( new ReadingTime() )->append_notice( '' ) );
	}
}
```

Create `inc/Modules/ReadingTime.php` with `append_notice()` returning `$content` unchanged, and run `npm run test:php -- --filter ReadingTimeTest`; the first test should fail. Then implement it:

```php
<?php

declare( strict_types = 1 );

namespace rtCamp\Theme\Acme_Blog\Modules;

use rtCamp\WPPrimitives\Contracts\Interfaces\Registrable;

final class ReadingTime implements Registrable {
	public function register_hooks(): void {
		add_filter( 'the_content', [ $this, 'append_notice' ] );
	}

	public function append_notice( string $content ): string {
		if ( '' === trim( $content ) ) {
			return $content;
		}

		return $content . '<p class="acme-blog-reading-time">'
			. esc_html__( 'Reading time: about one minute', 'acme-blog' )
			. '</p>';
	}
}
```

Add the class to `Main::CLASSES`, keeping the existing entries:

```php
// inc/Main.php
use rtCamp\Theme\Acme_Blog\Modules\ReadingTime;

public const CLASSES = [
	// Keep every existing entry here.
	ReadingTime::class,
];
```

Rerun the test and open a post; the notice follows the content. The [contracts reference](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/contracts.md) covers `Registrable` and the other interfaces.

## Troubleshooting

| Symptom | Check and next action |
| --- | --- |
| Class autoloads but nothing happens | Is it in `Main::CLASSES`? Does the namespace match the PSR-4 prefix and the file path? Run `composer dump-autoload`. |
| Shortcode or hook missing | Check that `register_hooks()` adds it, and run the focused test. For an `AbstractThemeFeature`, check that the feature is on under Settings > Features. |
| A block or script is missing | Run `npm run build:dev` and check that the file exists under `assets/build/`. |
| PHP error on the page | Start from the first file and line in the error, then run the focused test and `composer phpcs`. |
| Admin notice about the Composer autoloader | Run `composer install`. |

Finish with the checks in [Local development](docs/local-development.md#check-a-change).
