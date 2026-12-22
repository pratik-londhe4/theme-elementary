# AGENTS.md

Starter for an rtCamp WordPress block theme, built on [`rtcamp/wp-primitives`](https://github.com/rtCamp/wp-primitives). `Elementary Theme`, `elementary-theme` and `rtCamp\Theme\Elementary` are placeholders that `npm run init` renames in a new project. Leave them alone in this repository.

## Commands

- `composer phpcs` (PHPCS), `composer phpcs:fix` (PHPCBF), `composer phpstan`
- `npm run test:php` (PHPUnit in the wp-env test site, needs Docker), `npm run test:js`, `npm test` for both
- `npm run lint:all` (CSS, JS, PHP, package.json), `npm run build:dev`, `npm run build:prod`
- `npm run init`: names the theme and removes unwanted example sets. It rewrites files in place, so run it on a clean tree.
- `npx wp-tooling add <category>/<slug>`: generates a class and its test. `npx wp-tooling list --json` lists what it can generate.

## Layout

- `functions.php` defines the constants, loads `inc/Autoloader.php` and boots `Main`.
- `inc/Main.php`: `Main::CLASSES` lists every class the theme loads. There are no modules.
- `inc/Core/`: services that are always loaded. `inc/Modules/<Kind>/`: example features. `inc/Helpers/Util.php`: static helpers, including accessors for the logger, encryption, templates and components.
- Block theme files: `theme.json`, `templates/`, `parts/`, `patterns/`, `styles/`. `template-parts/` holds PHP partials for the template loader.
- `src/` builds into `assets/build/` (generated, gitignored).
- `tests/php/inc/` mirrors `inc/`: `inc/Core/Menu.php` is tested in `tests/php/inc/Core/MenuTest.php`, extending `Tests\TestCase`.

PSR-4: `rtCamp\Theme\Elementary\` is `inc/`, `rtCamp\Theme\Elementary\Tests\` is `tests/php/`.

## Conventions

- A class runs only if `Main::CLASSES` lists it.
- Extend the framework abstract for the job (`AbstractBlock`, `AbstractShortcode`, `AbstractSettingsPage`, `AbstractAdminPage`) instead of calling the registration functions yourself. Anything else that adds hooks implements `Registrable`. A feature that admins can switch off on the Features settings page extends `AbstractThemeFeature`.
- Put styling and markup in `theme.json`, patterns and template parts before PHP.
- Post types, taxonomies and other content that must survive a theme switch belong in a plugin, not the theme.
- `Singleton` is for `Main` only. Add `Shareable` only when another class fetches the instance with `get_shared()`.
- Ship a PHPUnit test with every new or changed class.
- Check `current_user_can()` before writes and give every REST route a real `permission_callback`. PHPCS checks escaping, nonces and prepared SQL, but not these.
- `inc/Modules/` classes and the example components and patterns are demos that init can remove. Keep the `// wp:example:<key>` marker pairs in `inc/Main.php` intact; init reads them.
- `functions.php` and `patterns/*.php` can be requested directly, so they start with an `ABSPATH` guard. Class files don't need one.
- Don't edit `vendor/` or `assets/build/`.

PHPCS (the `rtCampWP` ruleset) decides style and `composer phpcs:fix` fixes most findings. Two rules generated code often gets wrong:

- Use `self::` in a `final` class. Use `static::` only where a subclass can override the member. The synced `.github/instructions/primitives-php.instructions.md` still says `static::`; follow PHPCS.
- Reference exception and error classes fully qualified, with no `use` import: `\RuntimeException`, `\WP_Error`. Other global classes such as `WP_Post` can be imported, but an import used only in a docblock fails as unused.

## More

- [DEVELOPMENT.md](DEVELOPMENT.md) covers adding classes by hand; [docs/](docs/index.md) covers setup, init, scaffolding and assets.
- Framework API: the source in `vendor/rtcamp/wp-primitives/inc/` and the [wp-primitives docs](https://github.com/rtCamp/wp-primitives/tree/v2.1.0/docs).
- `.claude/skills/` holds the `init`, `scaffold` and `setup` workflows. The Copilot prompts in `.github/prompts/` load the same files; init removes them from new projects.
- Ask before running `npm run init`, installing packages, or running git commands that change history or a remote.
