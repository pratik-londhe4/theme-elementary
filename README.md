<h1 align="center">Theme Elementary</h1>

<p align="center"> <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--2.0--or--later-blue.svg" alt="License: GPL-2.0-or-later"></a> <img src="https://img.shields.io/badge/PHP-8.2%2B-777bb4.svg" alt="PHP 8.2+"> <img src="https://img.shields.io/badge/WordPress-block%20theme-21759b.svg" alt="WordPress block theme"> </p>

<p align="center"> Starter <a href="https://developer.wordpress.org/block-editor/how-to-guides/themes/block-theme-overview/">block theme</a> for new rtCamp theme projects. </p>

<p align="center"> <img src="https://user-images.githubusercontent.com/59014930/187202051-df015d4a-f885-40cb-9fc9-c13991d3216d.png" alt="Theme Elementary preview" width="100%"> </p>

---

A new block theme starts from this repository's structure, examples, asset build, checks and CI. It depends on:

- [`rtcamp/wp-primitives`](https://github.com/rtCamp/wp-primitives) (Composer): the base classes, loaders and utilities that the classes in `inc/` build on. Its API is documented in [its own docs](https://github.com/rtCamp/wp-primitives/tree/v2.1.0/docs).
- [`@rtcamp/wp-tooling`](https://github.com/rtCamp/wp-tooling) (npm): `npm run init`, `npx wp-tooling add`, the shared lint configs and the release scripts.
- [`rtCamp/wp-shared-workflows`](https://github.com/rtCamp/wp-shared-workflows): the reusable CI jobs that `.github/workflows/test-measure.yml` calls.

`Elementary Theme`, `elementary-theme` and `rtCamp\Theme\Elementary` are placeholders; `npm run init` renames them.

## Get started

```bash
composer create-project rtcamp/theme-elementary my-theme
```

Or clone this repository. Then follow [Getting Started](docs/getting-started.md) to install, name the theme and run it in a local WordPress site.

## What is included

- Infrastructure every project keeps: bootstrap and loader, asset registration, menus, theme supports, components and templates, a logger, an encryption service, a feature registry with a settings page, and PHPUnit, Jest, PHPCS, PHPStan, ESLint and Stylelint configs.
- Five example sets: a media and text block extension, a theme options page, an author bio shortcode, button and card components, and a page-creation pattern. Init keeps or removes each set.
- Two optional development features: HMR live reload (on by default) and Tailwind CSS.

[Included features](docs/features.md) says where each one lives.

## Documentation

| Task | Guide |
| --- | --- |
| Name the theme and choose what ships | [Initialization](docs/initialization.md) |
| Run WordPress locally, build, check a change | [Local development](docs/local-development.md) |
| See what the starter provides | [Included features](docs/features.md) |
| Generate a class with its test | [Scaffolding](docs/scaffolding.md) |
| Build CSS, JS and blocks | [Asset building](docs/asset-building-process.md) |
| Write a class by hand | [Development guide](DEVELOPMENT.md) |
| Contribute to this starter | [Contributing](CONTRIBUTING.md) |

[AGENTS.md](AGENTS.md) holds the conventions for coding assistants; `CLAUDE.md` imports it. The skills in [`.claude/skills/`](.claude/skills/) run init (`/init`), add a class with its tests (`/scaffold`) and add tooling (`/setup`). The Copilot prompts in [`.github/prompts/`](.github/prompts/) point to the same skills. [`.github/copilot-instructions.md`](.github/copilot-instructions.md) holds the instructions for Copilot code review. Init removes the Copilot files from new projects; see [initialization](docs/initialization.md#what-changes).

## Folder structure

```
functions.php                # entry: constants, Autoloader::autoload(), Main::get_instance()
inc/                         # PSR-4 root: rtCamp\Theme\Elementary\ is inc/
  Autoloader.php             # loads vendor/autoload.php; shows an admin notice if it is missing
  Main.php                   # Main::CLASSES lists everything the theme loads
  Abstracts/                 # AbstractThemeFeature, for features on the Features settings page
  Core/                      # always loaded: Assets, Menu, ThemeSetup, Components, Templates, Encryption, FeatureRegistry, Logger
  Helpers/Util.php           # static helpers
  Modules/                   # example features: BlockExtensions/, Settings/, Shortcodes/
src/                         # sources (blocks, components, css, js, fonts, images), built into assets/build/
theme.json  style.css        # theme config and header
templates/ parts/ patterns/  # block templates, template parts, patterns
styles/                      # theme.json style variations
template-parts/              # PHP partials
tests/php/inc/               # PHPUnit, mirroring inc/
tests/js/                    # Jest
bin/                         # init wrapper, scaffold config, helper scripts
docs/                        # these guides; docs/internal/ is for maintainers of this starter
```

Init can remove the example folders; see [Included features](docs/features.md).

## License

[GPL-2.0-or-later](LICENSE)

<p align="center"> <a href="https://rtcamp.com"><img src="https://n8e0ka87m9.gdcdn.us/kfnbt046p8/GitHub_Banner.webp" alt="rtCamp — high-performance enterprise WordPress" width="100%"></a> </p>
