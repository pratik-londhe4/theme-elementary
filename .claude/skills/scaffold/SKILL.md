---
name: scaffold
description: Add a block, shortcode, settings or admin page, or service to this theme with `npx wp-tooling add`, then write the tests and implement until they pass.
---

# scaffold

Generate the class and its test stub with `@rtcamp/wp-tooling`, wire it into `Main::CLASSES`, then work test-first until it passes the gates. Don't hand-write something the engine can generate.

## 1. Pick the scaffold

`npx wp-tooling list --json` lists `{ id, category, slug, origin }`. Pick one `category/slug`; if more than one fits, ask. Entries with `origin: "remote"` fetch their manifest on first use and can fail with `EFETCHFAIL`.

## 2. Layout

One directory per kind, never one folder per feature. `<Root>` is `rtCamp\Theme\Elementary` before init; read the `autoload.psr-4` namespace in `composer.json` after it.

| Scaffold | Class directory |
|---|---|
| `wp/block-dynamic` | `inc/Modules/Blocks/` and `src/blocks/<slug>/` |
| `wp/shortcode` | `inc/Modules/Shortcodes/` |
| `wp/settings-page` | `inc/Modules/Settings/` |
| `wp/admin-page` | `inc/Modules/Admin/` |
| `wp/registrable` | `inc/Modules/<Kind>/` |

The namespace follows the directory: `<Root>\Modules\<Kind>`. Tests mirror `inc/` under `tests/php/inc/`. Read one existing class of the same kind (`AuthorBio`, `ThemeOptions`, `MediaTextInteractive`) before generating, and copy its shape.

`wp/cpt`, `wp/taxonomy`, `wp/rest`, `wp/cli`, `wp/cron` and `wp/user-role` register content, endpoints, commands or roles that must survive a theme switch, so they belong in a plugin. Tell the developer before generating one here.

## 3. Agree the tests first

Before generating anything, write a checklist of test cases from the brief: the main behaviour, empty and invalid input, missing capability, and the kind's integration point (the shortcode output, the block's render output, the settings page registration). Show it to the developer and settle it.

## 4. Generate

The engine's defaults (`Inc\...`, `includes/...`) don't match this repository, so always pass the layout:

```bash
npx wp-tooling add wp/shortcode --non-interactive --json \
  --namespace='<Root>\Modules\Shortcodes' --base_path=inc/Modules/Shortcodes \
  --tests_namespace='<Root>\Tests' --tests_path=tests/php/inc/Modules/Shortcodes \
  --tag=footer_credits
```

Inputs differ per scaffold and `--help` doesn't list them. A `--dry-run` without them fails with `EMISSINGINPUT` and lists what is missing in `missingDetails`.

The JSON result has `engine` (files written), `developer` (installs and secrets to hand over), `ai.wiring` and `ai.tests`. Print `developer.install.*` and `developer.secrets` for the developer; don't run installs and never read or write secret values. The `rtcamp/wp-primitives` requirement it always lists is already installed.

## 5. Wire it

`ai.wiring` targets a module file such as `inc/Modules/Shortcodes.php`. The theme has no modules: add the `::class` entry to `Main::CLASSES` in `inc/Main.php` and its `use` line with the other imports. Show the change and get a yes before applying it, and don't add the line twice.

## 6. Test, implement, check

1. Replace the generated test stub with the checklist from step 3 and remove every `markTestIncomplete`.
2. Run `npm run test:php` (starts the wp-env test site on port 5891, needs Docker). The new tests should fail.
3. Implement one test at a time until all pass. Never weaken an assertion to get there.
4. Run the gates on the files you wrote: `composer phpcs:fix`, `composer phpcs`, `composer phpstan`, and `npm run lint:js` and `npm run test:js` if you touched JS. Fix findings instead of adding ignores.

For a block, ask the developer to run `npm run build:dev` before testing in the editor.

What the generated code still needs: generated classes are not `final`. Make them `final` unless something extends them, and then switch `static::` to `self::`.

If the same test fails three times in a row, or the code doesn't do what you expect after rereading it, stop and tell the developer what you tried and what options you see.

## 7. Report

List the files written, the wiring applied, test results and gate results, plus what the developer still has to do (installs, a build, secrets).

## Don't

- Run `composer require`, `npm install` or a build without consent.
- Change `composer.json`, `package.json` or lockfiles beyond what the engine wrote.
- Commit, push, open a PR or change repository settings.

Engine docs: `node_modules/@rtcamp/wp-tooling/docs/ai-orchestration.md` (result format and error codes) and `docs/examples.md`.
