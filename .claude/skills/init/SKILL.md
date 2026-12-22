---
name: init
description: Turn a fresh clone of this starter into a named theme with `npm run init`, or change its name and optional features later. Asks for every input first and confirms before installing or rewriting files.
---

# init

`npm run init` (the `@rtcamp/wp-tooling` init engine, through `bin/init.js`) does the work. This skill collects its inputs, confirms them and runs it. Don't re-implement what the engine does.

## Steps

1. Mode. No `.wp-scaffold.json` means a fresh clone (setup). If it exists the project is already set up (manage), and `npm run init -- --list` shows its state.
2. Dependencies. With consent, run `composer install` if it hasn't been run. Its `post-install-cmd` runs `npm i`, so don't run `npm install` again unless Composer was already current or ran with `--no-scripts`. Init can't run without both.
3. Clean tree. Init rewrites files in place and git is the only undo. If `git status` is not clean, ask the developer to commit or stash.
4. Inputs. Ask for everything in one message:
   - Setup: theme name (required), version (default `1.0.0`), example sets to remove, optional features.
   - Manage: which features to turn on or off.

   Get the example set keys and feature keys from `node bin/init.js --list --json`; don't hardcode them. Show what the name turns into (namespace, package, text domain, prefixes) and wait for a yes.
5. Run it:

   ```bash
   npm run init -- --name="Acme Blog" --version=1.0.0 --yes --remove-examples=shortcode,patterns --features=hmr
   npm run init -- --enable=tailwind --yes
   ```

   Bare `npm run init` opens the interactive wizard, which asks the same questions. Check `npm run init -- --help` before using a flag; don't invent one. After a successful change the wrapper runs `npm run sync-ai`, which restores `.github/instructions/primitives-php.instructions.md` after init's cleanup removes `.github/instructions/`.
6. After:
   - If Tailwind was turned on, tell the developer to run `npm install`.
   - Report the new identity, the sets removed and kept, and the features changed. The engine's own output says what it removed, so you don't need to grep for it.

## Removing examples is one-shot

Init consumes the `// wp:example:<key>` markers when it removes a set, so a second run can't remove more. Get the set right the first time. Later changes are manual: add with the scaffold skill, remove by deleting the class and its line in `Main::CLASSES`.

## Setup with a feature brief

If the developer also describes features to build (say a testimonial block and a footer credits shortcode):

1. Remove every example set in the same init run. The theme lists classes directly in `Main::CLASSES`, so there is no module to keep and empty.
2. Hand each feature to the scaffold skill, with the namespace, text domain and slug init produced so it doesn't have to work them out again.

## Don't

- Run a package manager other than the installs in step 2 without consent.
- Edit `.wp-scaffold.json` by hand.
- Commit, push or open a PR. Print those commands for the developer instead.
