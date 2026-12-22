# Getting started

This guide creates a theme named Acme Blog from the starter, activates it on a local WordPress site and checks that a source edit reaches the front end. Run commands from the theme directory unless a step says otherwise.

## Prerequisites

- Git
- Composer 2
- PHP 8.2 or later, for Composer and the PHPCS and PHPStan checks
- Node and npm matching [`.nvmrc`](../.nvmrc) (24.22.1). `@wordpress/env` 12 needs Node 24.
- Docker, running, for the `wp-env` site and the PHP tests

You can use an existing local WordPress install instead of the `wp-env` site, but the PHP tests still run in Docker. On VIP, follow the [VIP local development guide](https://docs.wpvip.com/local-development/) for the project setup.

## 1. Get the starter

Composer's install hook runs `npm i`, so select the Node version first (`nvm install && nvm use`). Composer gives you a copy without this repository's Git history and installs both Composer and npm dependencies, so you can skip step 2:

```bash
composer create-project rtcamp/theme-elementary acme-blog
cd acme-blog
git init
git add .
git commit -m "chore: start from theme-elementary"
```

Or clone it:

```bash
git clone https://github.com/rtCamp/theme-elementary.git acme-blog
cd acme-blog
nvm install
nvm use
```

The first commit gives you a baseline to review init's changes against. The folder name is the theme's directory in WordPress, which is what `wp theme activate` takes.

## 2. Install dependencies

```bash
composer install
```

Composer's install hook also runs `npm i`, so don't run `npm install` again unless you passed `--no-scripts`. If installation fails, see [initialization troubleshooting](initialization.md#troubleshooting).

## 3. Name the theme

With a clean working tree, run init:

```bash
git status --short
npm run init
```

Enter Acme Blog as the name. For this walkthrough, keep the examples and the default features (HMR on, Tailwind off). [Initialization](initialization.md) explains each prompt, including cleanup and the optional Git step.

In Claude Code you can run the skill instead. It can also do step 2 for you:

```text
/init Set up this theme as "Acme Blog". Keep the examples and default features.
```

The Copilot prompts in `.github/prompts/` run the same skill. With other assistants, use the CLI.

Check `style.css`, the namespace in `composer.json`, `.wp-scaffold.json` and the removed files. Init changes the display name; the directory stays `acme-blog`. Commit before you start on features.

## 4. Start WordPress

```bash
npm run wp-env start
npm run wp-env run cli -- wp theme activate acme-blog
npm run build:dev
```

[`.wp-env.json`](../.wp-env.json) mounts the theme on PHP 8.2 at port 5890. The PHP tests use a separate site defined in [`.wp-env.tests.json`](../.wp-env.tests.json). Open [the site](http://localhost:5890) and [the admin](http://localhost:5890/wp-admin/), log in with `admin` / `password`, check that Acme Blog is the active theme under Appearance, and open the Site Editor to check that the templates load.

If the theme lives in an existing WordPress project instead, start that project's environment, activate the theme there and run `npm run build:dev` here.

## 5. Make a visible edit

```bash
npm run start:assets
```

Add `body { outline: 3px solid red; }` to `src/css/frontend/styles.scss`, wait for the rebuild and refresh the front end. Remove the rule and stop the watcher with Ctrl+C.

[Local development](local-development.md) covers automatic reload, the block dev server, the checks and production builds. Next, look at the [supplied features](features.md), [generate a class](scaffolding.md) or [write one by hand](../DEVELOPMENT.md).
