# Maintain the starter

For changes to the starter itself. Test init in a throwaway clone outside this checkout, so its output can't leak into this repository, and never run init on the starter.

## Release validation

Record `git rev-parse HEAD`, the Node and PHP versions, the framework revision in `composer.lock` and the tooling revision in `package-lock.json`.

1. Follow [Getting Started](../getting-started.md) for the `wp-env` and existing-site routes, with a fresh install from the declared sources, not a local engine.
2. Run interactive init and a separate non-interactive setup. Check identity, kept examples, `.wp-scaffold.json` and the Git step.
3. Remove each example set in a fresh clone. Check the deleted files and `Main::CLASSES`, then run `composer dump-autoload` and `php -l` on the touched files before loading WordPress.
4. Turn each optional feature on and off. Run `npm install` before checking the Tailwind output.
5. Start WordPress, activate the theme, build, and check a source edit on the front end and in the editor.
6. Follow the [scaffolding example](../scaffolding.md) and the [manual examples](../../DEVELOPMENT.md), and check paths, registration, behaviour and the focused tests.
7. Build the docs and check the links, before and after init cleanup.

If you can't run a step, report what was missing. Don't call an untested path verified.

### Cleanup checks

After init, check that the Copilot files (`.github/copilot-instructions.md`, `prompts/`, `instructions/`), `languages/` and this repository's own files are gone: `.gitattributes`, `.github/CODEOWNERS`, the issue forms and their `config.yml`, `.github/labels.yml`, `SECURITY.md`, `.github/workflows/documentation.yml`, `.github/workflows/release-starter.yml` and `.github/release-starter/`. The other workflows and the PR template stay, and so do `bin/init.js`, the Claude skills and the docs. `sync-ai` puts back only `.github/instructions/primitives-php.instructions.md`. In a `composer create-project` copy the repository files were never there: `.gitattributes` export-ignores them, and its list must match `cleanup.targets` in `bin/scaffold.config.js`. Run `npm run pot` to check the language file can be recreated.

### Checks

Run the commands in [Local development](../local-development.md#check-a-change). Report failures that already existed separately from regressions, and keep throwaway smoke tests out of the committed suite.

### Record validation results

Put the results in the pull request or release notes: date, starter commit (and uncommitted changes), dependency revisions, Node and PHP versions, environment and local overrides. Give one row per route, init mode, removal or feature selection, example, build and check, with the command, expected and actual result, and pass, fail or blocked. For the docs, record the builder revision and the link check results before and after cleanup.

## Dependency updates

| Dependency | Where it is declared | When bumping |
| --- | --- | --- |
| `rtcamp/wp-primitives` | `composer.json` (`^2.1.0`), `composer.lock` | Run `composer update rtcamp/wp-primitives -W`, then `npm run sync-ai` and commit the refreshed `.github/instructions/primitives-php.instructions.md`. Move the pinned docs links (`grep -rnE "wp-primitives/(blob\|tree)/v" AGENTS.md README.md DEVELOPMENT.md docs`) to the new tag. |
| `webpack-dev-server` | `package.json` (`devDependencies`, and an `overrides` entry pointing at it) | It was pinned to 6.0.0 because 6.1.0's client compared the combined hash of the two `--experimental-modules` compilers with the page's hash, and the block editor reloaded in a loop under `npm start`. Dependabot has since moved it to 6.2.1. After any bump, check that an edit to a block's `edit.js` hot-applies without a reload. The `overrides` entry is needed too: alone it would nest the version under `@wordpress/scripts`, where `webpack-cli` can't find it. |

## Local dependency development

To test an unreleased change to a shared package, use a throwaway clone of the starter and a separate checkout of the package. Install the clone normally first.

```bash
git clone https://github.com/rtCamp/wp-tooling.git '/absolute/path/to/wp-tooling'
git clone https://github.com/rtCamp/wp-primitives.git '/absolute/path/to/wp-primitives'
```

Record the revision under test. The tooling override needs the monorepo's `node-packages/wp-tooling/` layout, not the published package. The [wp-tooling](https://github.com/rtCamp/wp-tooling/blob/main/CONTRIBUTING.md#development-setup) and [wp-primitives](https://github.com/rtCamp/wp-primitives/blob/v2.1.0/CONTRIBUTING.md#development-setup) contributing guides cover their own setup.

In the throwaway clone, point only the tooling declaration at the checkout:

```bash
npm pkg set 'devDependencies.@rtcamp/wp-tooling=file:/absolute/path/to/wp-tooling/node-packages/wp-tooling'
npm install --install-links
```

For framework work, add a Composer `path` repository pointing at `/absolute/path/to/wp-primitives` and run `composer update rtcamp/wp-primitives -W`. The checkout's version must satisfy `^2.1.0`.

Afterwards, restore the dependency lines and the repository entry and regenerate the lockfile. Never commit absolute paths or local overrides, and check a clean install from the declared sources.

## Documentation publishing

[`.github/workflows/documentation.yml`](../../.github/workflows/documentation.yml) renders `docs/` with the shared [Docusaurus action](https://github.com/rtCamp/action-docusaurus-build). `README.md`, `DEVELOPMENT.md` and `CONTRIBUTING.md` stay on GitHub and the site links to them. Don't add Docusaurus dependencies or generated site files here. The workflow only runs in `rtCamp/theme-elementary`; init removes it and `.gitattributes` export-ignores it.

- The workflow's `sidebar` input sets the navigation order; pages need no front matter. `docs/internal/` is linked from Contributing and isn't in the sidebar.
- Pull requests build only. Pushes and manual runs on `main` also deploy to GitHub Pages. Set Settings > Pages > Source to GitHub Actions and allow `main` in the `github-pages` environment; no token is needed.
- Keep the action pinned to a reviewed SHA and build the site with a new SHA before moving it.

To build locally, clone the builder and run its CLI:

```bash
node /path/to/action-docusaurus-build/cli.mjs build \
  --source /path/to/theme-elementary \
  --repository rtCamp/theme-elementary \
  --out-dir /tmp/theme-elementary-docs
```

The build fails on broken internal links and links to missing repository files. It doesn't fully check external links, anchors or the root Markdown pages. Update incoming links when a page moves.

## Releasing the theme

Starter releases are cut by [release-please](https://github.com/googleapis/release-please) (`.github/workflows/release-starter.yml`), from the config and manifest in `.github/release-starter/`. Init cleanup removes the workflow and that folder, so projects made from the starter don't inherit them; projects release by hand with `npm run release:bump` and `npm run release:changelog`.

1. Pull requests are squash-merged, so each PR title becomes one Conventional Commit on `main`. release-please reads those subjects and keeps a release pull request open that bumps the version in `package.json`, `package-lock.json` and `style.css` (between the `x-release-please-start-version` and `x-release-please-end` lines), and writes the next `CHANGELOG.md` section.
2. The title's type sets the version: `fix:` is a patch, `feat:` a minor, and `feat!:` (or a `BREAKING CHANGE:` footer) a major. A change to what init generates, a renamed script or file that projects rely on, or a raised minimum version is a `feat!:`. `docs:`, `test:`, `ci:`, `chore:` and `refactor:` don't release. Dependabot titles use `build` (`.github/dependabot.yml`), which is listed under Changed and does release, because `composer create-project` installs the latest tag. Merging a pull request only updates the release pull request; merge that one when you want to release.
3. When you want to release, run the [release validation](#release-validation) against the release pull request's branch, reword its entries if a title reads badly, then squash-merge it. release-please tags `vX.Y.Z` and publishes the GitHub release with that section as the notes.

The release pull request is opened with `GITHUB_TOKEN`, so GitHub starts no workflow runs on it, and the PR title check is not a required status check for that reason. A GitHub App token in the workflow would give the release pull request its own runs. Never push a `v*` tag or edit `.github/release-starter/manifest.json` by hand.

## Keeping AI tooling in step

- [`AGENTS.md`](../../AGENTS.md) holds the conventions. `CLAUDE.md` only imports it, and `.github/copilot-instructions.md` adds the code review rules.
- The workflows live once, in `.claude/skills/<name>/SKILL.md`. The Copilot prompts in `.github/prompts/` link to them, so only the skill needs editing.
- When a command, path or PHPCS rule changes, update `AGENTS.md` in the same pull request.
- After a `rtcamp/wp-primitives` update, run `npm run sync-ai` and commit the refreshed `.github/instructions/primitives-php.instructions.md`.

## Known gaps

Fix these in their own pull requests, with a reproduction and revision.

- Turning Tailwind on breaks some checks: one PHP test expects it off, the CSS lint rules reject Tailwind directives, and the manifest lint wants the added dependency keys sorted.
- Early translation of feature descriptions can print notices that break login headers when diagnostics are displayed. Log diagnostics instead of displaying them when checking login. Recorded 2026-09-15 against framework v1.0.1; recheck.
- Init cleanup removes the Copilot files in the theme, while plugin-elementary keeps them. Decide which behaviour both starters should have.
