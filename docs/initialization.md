# Initialize and manage the theme

`npm run init` turns the starter into a named theme and records your choices. Later runs change the identity and optional features. [`bin/init.js`](../bin/init.js) wraps the init engine from `@rtcamp/wp-tooling`, and [`bin/scaffold.config.js`](../bin/scaffold.config.js) configures it.

## Before init

Run it from the theme root, the directory with `package.json`, `composer.json` and `bin/init.js`. Install the dependencies first ([Getting Started](getting-started.md#2-install-dependencies)); the engine is in `node_modules/@rtcamp/wp-tooling`. Then check that the working tree is clean:

```bash
git status --short
```

Init rewrites and deletes files in place, and Git is the only undo.

## CLI or AI

`npm run init` runs the interactive wizard, or takes flags for a scripted run. The `/init` skill installs dependencies if you agree, runs the same engine with flags, and can pass a feature brief on to `/scaffold`. Init removes the Copilot prompts in `.github/prompts/` from the new project; the Claude skills stay.

## What the wizard asks

1. Name the theme. A first run has no `.wp-scaffold.json`, so init starts in setup mode. The setup confirmation defaults to No.
2. Review the identity. Accept the derived values or edit any field. For `Acme Blog`: namespace `rtCamp\Theme\Acme_Blog`, package `rtcamp/acme-blog`, text domain `acme-blog`, function prefix `acme_blog_`, constant prefix `ACME_BLOG`, CSS prefix `acme-blog-`, version `1.0.0`.
3. Select capabilities. One prompt lists the five example sets and the two optional features. Space toggles, Enter confirms. Unchecking an example set removes it.
4. Apply. Init writes `.wp-scaffold.json`, regenerates the Composer autoloader and removes the starter-only files (see Cleanup below). The wrapper then runs `npm run sync-ai`.
5. Git and hooks. A first run offers to start a new Git repository. The default is No. Yes deletes the existing `.git` and its history, so decline if you want to keep it or are inside another repository. After a new repository, hook installation defaults to Yes and the first commit is made for you. `--yes` skips this step.

Defaults: every example set kept, HMR on, Tailwind off.

For a scripted first run without any example set:

```bash
npm run init -- --name="Acme Blog" --version=1.0.0 --yes --remove-examples
```

### Capability keys

| Example sets (keep or remove once) | Optional features (toggle any time) |
| --- | --- |
| `block-extension`, `settings`, `shortcode`, `components`, `patterns` | `tailwind`, `hmr` |

What each set contains is listed in [Included features](features.md#supplied-examples).

## What changes

| Area | Result |
| --- | --- |
| Identity | Name, version, text domain, package, namespace and the function, constant and CSS prefixes are replaced in `style.css`, `functions.php`, `composer.json`, `package.json` and every file or file name that contains a starter token. |
| Version | Written to `style.css` and `package.json`. |
| Examples | Removed sets lose their files and their lines in `Main::CLASSES`. Kept sets stay, without their markers. |
| Optional features | `hmr` edits `.env.local`. `tailwind` adds its entry stylesheet, config and dependencies. |
| State | `.wp-scaffold.json` records the identity and feature choices. Don't edit it by hand. |
| Cleanup | Removes the Copilot files (`.github/copilot-instructions.md`, `prompts/`, `instructions/`), `languages/` (including the starter POT file) and this repository's own files: `.gitattributes`, `.github/CODEOWNERS`, the bug and feature issue forms and their `config.yml`, `.github/labels.yml`, `SECURITY.md`, the docs workflow and the release workflow, config and manifest (`.github/workflows/release-starter.yml`, `.github/release-starter/`). A `composer create-project` copy never has the repository files. The other workflows, the PR template and `dependabot.yml` stay. |
| AI instructions | `sync-ai` puts back `.github/instructions/primitives-php.instructions.md`. The prompts and `copilot-instructions.md` stay removed. |

Init doesn't generate a POT file. Run `npm run pot` when preparing translations; it runs WP-CLI inside wp-env, so start wp-env first.

## Review the result

1. `npm run init -- --list` shows the kept sets and feature states.
2. `style.css`, `functions.php`, `composer.json`, `package.json` and `.wp-scaffold.json` show the name, namespace, prefixes and version.
3. In `git diff`, the removed example files and the cleanup targets are gone.
4. The theme activates and the kept examples load.

Run any install command init printed, then commit.

## Change things later

You can change the identity and optional features again later. Removing examples happens once: init consumes the markers, so a later run can't restore a removed set or remove another. To recover an example, copy it from a clean checkout of the starter. To add code, use [Scaffolding](scaffolding.md).

Bare `npm run init` on an initialized project opens manage mode. Other commands:

```bash
npm run init -- --list                   # read-only status
npm run init -- --list --json            # one machine-readable line
npm run init -- --enable=tailwind --yes  # change one feature
npm run init -- --disable=hmr --yes
npm run init -- --features=hmr --yes     # set the exact enabled set
npm run init -- --help                   # options for your installed engine
```

`--features` replaces the whole enabled set; `--enable` and `--disable` change one feature. Don't combine them. For JSON without npm's banner, run `node bin/init.js --list --json`. `--reinit` doesn't restore examples.

### Optional dependencies

- HMR: toggling only changes `ENABLE_HMR` in `.env.local`, which is per developer. See [Live reload](hmr.md).
- Tailwind: turning it on adds dependencies and files; run `npm install` afterwards. See [Tailwind](tailwind.md).

## Troubleshooting

| Symptom | Check and next action |
| --- | --- |
| Engine can't load | Finish installing dependencies in the theme root and check that `node_modules/@rtcamp/wp-tooling` exists. |
| Option rejected | Run `npm run init -- --help`; flags differ between setup and manage mode. |
| Interrupted setup | Check the diff and `.wp-scaffold.json`. Restore the pre-init checkout if needed rather than running setup again. |
| Feature enabled but package missing | Run the install command init printed. |
| An example set is missing | Run `npm run init -- --list`. If it was removed, copy it from a clean checkout of the starter. |
| Git step fails | The theme changes are done; configure Git and finish the repository setup by hand. |
| Copilot prompts are gone | Cleanup removes them; use the Claude skills or the CLI. |

The engine itself is documented in [wp-tooling](https://github.com/rtCamp/wp-tooling/tree/main/node-packages/wp-tooling); `--help` shows the options of the installed version.
