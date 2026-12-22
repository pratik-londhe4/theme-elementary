# What the theme includes

Infrastructure every project keeps, examples you can adapt or remove, and optional development features: where each one lives and how to see it working. [Initialization](initialization.md) covers keeping, removing and toggling them.

## Theme infrastructure

These stay whichever example sets you remove. The loaders and utilities are small subclasses of the linked wp-primitives classes.

| Facility | Source | Notes | Try it |
| --- | --- | --- | --- |
| [Block-theme layout](https://developer.wordpress.org/block-editor/how-to-guides/themes/block-theme-overview/) | `theme.json`, `templates/`, `parts/`, `patterns/`, `styles/` | Edit these files directly. | Open Appearance > Editor and edit a template or style. |
| [Bootstrap and registration](../DEVELOPMENT.md#add-a-class) | `functions.php`, `inc/Main.php`, `inc/Core/`; framework: `Loader` and `Registrable` ([contracts](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/contracts.md)) | New classes go in `Main::CLASSES`. | Add a class and run `composer dump-autoload`. |
| [Asset loading](asset-building-process.md) | `inc/Core/Assets.php`, `src/css/`, `src/js/`; framework: `AssetLoader` ([loaders](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/loaders.md#assetloader)) | `assets/build/` is generated. | Run `npm run build:dev` and check the front-end assets. |
| [Components](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/loaders.md#componentloader) | `inc/Core/Components.php`, `src/components/`; framework: `ComponentLoader` | The button and card examples can be removed by init. | Render a component with `Util::component()` as shown below. |
| [Template helpers](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/loaders.md#templateloader) | `inc/Core/Templates.php`, `template-parts/`; framework: `TemplateLoader` | The author bio template belongs to the shortcode example. | Render a part with `Util::get_template()`. |
| [Runtime feature flags](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/utilities.md#featureselector) | `inc/Core/FeatureRegistry.php`, `inc/Abstracts/AbstractThemeFeature.php`; framework: `FeatureSelector` | Features extending `AbstractThemeFeature` are switched on and off under Settings > Features. | Turn an example off and reload. |
| [Logging](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/utilities.md#logger) | `inc/Core/Logger.php`, `Util::logger()`; framework: `Logger` | Writes only when `WP_DEBUG` is on. | Call `Util::logger()->info( 'Theme loaded' )` and check the debug log. |
| [Encryption service](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/docs/utilities.md#encryptor) | `inc/Core/Encryption.php`, `Util::encryption()`; framework: `Encryptor` | Needs the theme's encryption key constant. | Encrypt and decrypt a value. |
| [Quality checks](local-development.md) | `tests/`, `package.json`, `composer.json` | PHPUnit, Jest, PHPCS, PHPStan, ESLint, Stylelint. | Run the [checks](local-development.md#check-a-change). |

## Supplied examples

Every set is kept by default. Removing a set at init deletes its files and registration, and can't be undone by init.

| Init key | Source | Notes | How to see it |
| --- | --- | --- | --- |
| `block-extension` | `inc/Modules/BlockExtensions/MediaTextInteractive.php`, `patterns/media-text-interactive.php`, `src/js/frontend/modules/media-text.js` | Can be switched off under Settings > Features (`media-text-interactive`). | Insert the media and text pattern, build, and check the front-end interaction. |
| `settings` | `inc/Modules/Settings/ThemeOptions.php` | | Open the theme's settings page under Settings; save Example Text and reload. |
| `shortcode` | `inc/Modules/Shortcodes/AuthorBio.php`, `template-parts/author-bio.php` | Can be switched off under Settings > Features (`author-bio`). | Fill in a user's biography and add `[elementary_author_bio]` with that user's ID to a Shortcode block. |
| `components` | `src/components/button/`, `src/components/card/` | | Call a component from a PHP template and build its assets. |
| `patterns` | `patterns/page-creation-pattern.php` | | Create a page and pick the page-creation pattern. |

With the button example kept, in a theme initialized as Acme Blog:

```php
\rtCamp\Theme\Acme_Blog\Helpers\Util::component(
    'button',
    [ 'label' => __( 'Read more', 'acme-blog' ), 'url' => home_url( '/' ) ]
);
```

Removed examples stay in the [starter's source](https://github.com/rtCamp/theme-elementary/tree/main/inc/Modules). To write your own, use [Scaffolding](scaffolding.md) or the [Development guide](../DEVELOPMENT.md#add-a-class).

## Optional development features

These can be turned on and off at any time with `npm run init -- --enable=<key>` or `--disable=<key>`.

| Init key | Source | Default | Result | More |
| --- | --- | --- | --- | --- |
| `hmr` | `webpack.config.js`, `inc/Core/Assets.php`, `.env.local` | On | BrowserSync live reload; toggling only changes `ENABLE_HMR` and the dependencies stay installed. | [Live reload](hmr.md) |
| `tailwind` | `bin/features/tailwind/`, `webpack.config.js`, `functions.php`, `inc/Core/Assets.php`; tooling package: `@rtcamp/tailwind-config` | Off | Adds the entry and PostCSS config, declares the dependencies and sets the Tailwind constant. Run `npm install` afterwards. | [Tailwind](tailwind.md) |

The switches under Settings > Features (`author-bio`, `media-text-interactive`) only decide whether those classes add their hooks. They are unrelated to init's optional features and never delete files.
