# Notes for AI coding agents

Fancytree is a jQuery tree view / tree grid plugin.
It is feature-complete and in maintenance mode: prefer small,
backward-compatible bug fixes. New features belong in the successor project
[Wunderbaum](https://github.com/mar10/wunderbaum).

## Layout

- `src/` – the sources: core `jquery.fancytree.js`, extensions
  `jquery.fancytree.<ext>.js`, skins `skin-*/` (LESS).
- `dist/` – generated release files. **Never edit by hand.**
- `test/unit/` – QUnit tests (`test-core.js`, `test-ext-*.js`, ...) with their
  HTML runners.
- `demo/`, `doc/` – demos and documentation.

## Commands

```bash
npm install
npx grunt test     # eslint + QUnit (headless) – run before finishing a change
npx grunt format   # eslint --fix with prettier
npx grunt dev      # local server + watch, for running demos and tests in a browser
```

## Code style

- Plain ES5 for browsers: `var`, `function`, no arrow functions, classes,
  `let`/`const` or modules in `src/`.
- Prettier settings from `.prettierrc`: tabs, width 80, double quotes,
  trailing commas (es5).
- Keep supporting the jQuery versions covered by `test/unit/test-jQuery-*.html`.

## Changes

- Add a test in `test/unit/` for bug fixes where practical.
- Add an entry to the topmost (unreleased) section of `CHANGELOG.md`, e.g.
  `-   [Fixed] [#1208](https://github.com/mar10/fancytree/issues/1208) Short description`
- Don't bump versions; releases are made by the maintainer.
