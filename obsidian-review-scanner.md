---
title: Obsidian review scanner
description: How Obsidian Community's automated review scanner rates plugin releases, which ESLint rules it runs and at what severity, how it treats disable comments, how it differs from local ESLint, and fixes for common findings.
author: 🤖 Generated with Claude Code
updated: 2026-12-14
---
# Obsidian review scanner

Obsidian Community, the plugin and theme directory at community.obsidian.md, reviews every project automatically: the first submission and every release after it. The review scanner checks that a release follows Obsidian's developer policies, that its source code follows best practices, and that it is free of known vulnerabilities and malware.

For the source code, the scanner runs `eslint-plugin-obsidianmd`, Obsidian's ESLint plugin, with a configuration built on the plugin's `recommended` config, independently of any local ESLint setup. The developer dashboard on community.obsidian.md shows each project's results.

## Key behaviors

- **Four sections, four ratings**: results are grouped into Manifest, Releases, Source code and Build verification, and each result is an Error, a Warning, a Recommendation or a Pass.
- **Errors keep a plugin out of Obsidian**: a plugin cannot be installed from within Obsidian until every error is resolved, and a release that fails the review takes the plugin out of search within 24 hours. Warnings do not block a submission, and recommendations weigh less than warnings.
- **Most lint findings are warnings**: the scanner downgrades most ESLint rules to `warn`. Security-critical rules stay errors: `no-eval`, implied eval, `no-new-func` and `no-unsanitized/*`, which are filed as security findings, plus `obsidianmd/regex-lookbehind` and `obsidianmd/no-forbidden-elements`. Findings from `@typescript-eslint/no-deprecated`, `@typescript-eslint/no-unused-vars` and a few other rules are recommendations.
- **Newer submissions get stricter layers**: the scanner has four layers, picked by when a plugin was submitted. The newest adds `@typescript-eslint/no-unsafe-*` and the two command-id rules as warnings, and these obsidianmd rules as errors: `settings-tab/no-manual-html-headings`, `settings-tab/no-problematic-settings-headings`, `sample-names`, `no-sample-code`, `platform`, `no-plugin-as-component`, `detach-leaves`, `no-static-styles-assignment`, `no-view-references-in-plugin` and `no-unsupported-api`.
- **Some rules never run**: `no-undef`, `@typescript-eslint/restrict-template-expressions`, `@typescript-eslint/no-base-to-string`, `import/no-unresolved`, `obsidianmd/validate-manifest`, `obsidianmd/validate-license` and the three sentence-case rules are off in every layer.
- **Honors disable comments**: a disable comment suppresses what it names, and an unused one is not reported. The disable-comment rules run with the `recommended` config's options: `eslint-comments/no-unlimited-disable` is an error for every plugin, and `require-description`, `disable-enable-pair` and `no-restricted-disable` are errors in the two newest layers and warnings in the two oldest.
- **Restricted rules cannot be disabled**: `no-restricted-disable` covers every `obsidianmd/*` rule except `no-misused-promises`, plus `no-console`, `no-restricted-globals`, `@typescript-eslint/no-restricted-imports`, `no-alert`, `@typescript-eslint/no-deprecated`, `@typescript-eslint/no-explicit-any`, `no-eval`, `@microsoft/sdl/no-document-write` and `@microsoft/sdl/no-inner-html`. A disable comment for one of them only swaps its finding for a `no-restricted-disable` one: fix the code instead.
- **Lints only plugin source**: test files and directories, `scripts/`, `docs/`, locale directories, `.mjs`, `.cjs`, `.mts` and `.cts` files, build and lint tool configs, `node_modules`, build output and bundled or minified JavaScript are skipped. The patterns are fixed, so a file is skipped only when its name matches one; the configuration guide of `eslint-plugin-obsidianmd` lists them all.
- **Installs and builds the plugin**: Build verification runs the first of the `build`, `build:plugin` and `compile` scripts it finds and checks that the build matches what is committed. When there is no `package.json` or the install fails, the scan reports it and switches the type-aware rules off.
- **Scans each release**: the directory checks for new releases periodically. On an entry's management page, **Check for new releases** in the **...** menu checks at once, and **Request review** forces a recheck. Results typically appear within a few minutes.
- **Preview scans**: **Review branch** on the management page scans any branch, tag or commit SHA, or the default branch when left blank, without a release.
- **Email when action is needed**: with **Action required notifications** on in the community profile, the directory sends an email when a project has test failures or other actions required to stay listed.
- **False positives**: report a wrong finding in the `#plugin-dev` channel on the Obsidian Discord.
- **Manual reviews continue**: Obsidian's team still reviews popular and featured plugins, and issues the community flags, by hand.

## Local enforcement

`eslint-plugin-obsidianmd` runs the same guideline checks locally. Its configuration guide documents the scanner's configuration, including a scanner-equivalent config to copy.

Its `recommended` config (0.6.0) sets the scanner's disable-comment rules as errors, with the same `no-restricted-disable` list, so a local lint reports any disable comment the scanner would. A local config can restrict more rules on top, the `eslint-comments/*` rules themselves for one, so that no comment can switch the checks off.

## Common issues and solutions

### `no-explicit-any` — disabling not allowed

The scanner forbids `eslint-disable` for `@typescript-eslint/no-explicit-any`: `eslint-comments/no-restricted-disable` reports the comment. Fix by adding proper type augmentations instead.

### Sentence case for UI text (`obsidianmd/ui/sentence-case`)

The rule is off in the `recommended` config, and the scanner never runs it. When a local config turns it on, it checks string literals, and template literals without `${…}`, passed to UI methods (`.setName()`, `.setDesc()`, `.setPlaceholder()`), but not variable references. To keep intentionally lowercase text (e.g., property name placeholders), extract the string to a `const`.

### Lookbehind regex (`obsidianmd/regex-lookbehind`)

Lookbehinds (`(?<=...)`) are not supported on iOS < 16.4, and the scanner reports them as errors. Replace with capture groups. Example: `(?<=\s|^)#tag` becomes `(^|\s)#tag` with the capture group returned in the replacement.

### Undescribed directive comments

All `eslint-disable` and `eslint-enable` comments must include a description after `--` (`eslint-comments/require-description`). Example: `// eslint-disable-next-line rule-name -- reason why`.

### Static style assignment (`obsidianmd/no-static-styles-assignment`)

The rule catches direct property assignments like `element.style.left = 'auto'` but does NOT catch computed property access like `element.style[prop] = value`. To avoid lint errors for static assignments, move them to CSS classes instead of setting inline.

### `prefer-create-el` — the suggested fix does not compile

The rule's message tells you to replace `doc.createElement('div')` with `doc.win.createDiv()`. That does **not** typecheck. `createEl`/`createDiv`/`createSpan` are declared on Obsidian's `interface Node` (`obsidian.d.ts`), not on `Window`.

Call them on the parent element instead — but note they **append** to that element, so they only substitute for `createElement` when the append is unconditional. Detached creation (`insertBefore`, `after`, deferred parenting, conditional append) must stay `ownerDocument.createElement`.

### `prefer-active-doc` flags every bare `document`

The recommended config of `eslint-plugin-obsidianmd` 0.6.0 runs `prefer-active-doc` as a warning, so every bare `document` is flagged, fallbacks such as `el.ownerDocument ?? document` included. Its suggestion, `activeDocument`, is the focused window's document: wrong wherever the code means the main window's document (app-wide state Obsidian mirrors into popouts) or the document an element lives in. Judge each hit by what the code means, not by the rule's suggestion.

### `prefer-instanceof` and `no-deprecated` cannot both pass

With the `obsidian` 1.16 typings, `eslint-plugin-obsidianmd` 0.6.0's `prefer-instanceof` warns on a plain `instanceof DOMClass` and asks for `.instanceOf()`, while the typings mark `.instanceOf()` deprecated since 1.16.0, so the switch only trades the warning for `@typescript-eslint/no-deprecated`. Which one is right depends on `minAppVersion`: below 1.16, `instanceof` fails for a popout's nodes and `.instanceOf()` is the correct call; from 1.16, plain `instanceof` works across windows. Code that never sees a popout node (phone-only paths) is correct either way.

### `eslint --fix` coverage and per-rule scoping

`--fix` autofixes a large share of `obsidianmd/*` warnings (112 of 142 in one plugin's pass). It is not safe to run repo-wide unscoped:

- Fixes for multiple rules land at once, so unrelated files in a dirty tree get rewritten.
- `no-global-this` autofixes are crude — it strips `as typeof globalThis` casts and rewrites `Window & typeof globalThis` to `Window & typeof window`, which compiles but reads badly.

Scope every run: `npx eslint <explicit file paths> --fix --rule '{"obsidianmd/<rule>":"warn"}'`. Always re-run `tsc --noEmit` afterwards — `prefer-window-timers` changes the return type of every fixed call from `NodeJS.Timeout` to `number`.

### Obsidian's `moment` export reads as unsafe-any

**Observed**: 2026-10-21, `obsidian` typings 1.13.1, `eslint-plugin-obsidianmd` 0.4.2

- **Symptom**: the scanner reports `no-unsafe-call`, `no-unsafe-member-access`, `no-unsafe-assignment` and `no-unsafe-return` ("an `error` typed value") on every direct `moment(...)` call and every method called on its result. They are warnings, from the newest layer, the only one that runs these rules.
- **Cause**: `obsidian.d.ts` types its `moment` export as `typeof Moment` through `import * as Moment from 'moment'`. The scanner's environment does not resolve the `moment` package, so the export becomes an error type. Obsidian's other exports stay typed.
- **Local lint cannot show it**: locally `moment` resolves (it is a dependency of the `obsidian` package), so the `no-unsafe-*` rules of the `recommended` config find nothing.
- **Fix**: narrow the export once to a local structural type and route every call through it. An `as unknown as` assertion is not flagged:

  ```ts
  import { moment } from 'obsidian';

  interface MomentDate {
    format(format: string): string;
    isValid(): boolean;
  }

  const createMoment = moment as unknown as (
    input?: string,
    format?: string,
    strict?: boolean
  ) => MomentDate;
  ```

  Declare only the methods the plugin calls, so the type stays honest without the `moment` package's own types.

- **Reproduce locally** (valid only for this unresolved-`moment` case):
  1. Copy the plugin's sources, `eslint.config.js`, `package.json`, `manifest.json` and `tsconfig.json` into `<dir>/<plugin>/`.
  2. Build `<dir>/node_modules/` as one symlink per entry of the real `node_modules/`, leaving out `moment`.
  3. Set `"preserveSymlinks": true` in the copied `tsconfig.json`. Without it TypeScript follows the symlinks back to the real tree and finds `moment`. A `paths` mapping of `moment` to a missing file does NOT hide it.
  4. Run ESLint. The `recommended` config already runs the five rules; under a config that turns them off, add `--rule '{"@typescript-eslint/no-unsafe-assignment":"warn","@typescript-eslint/no-unsafe-call":"warn","@typescript-eslint/no-unsafe-member-access":"warn","@typescript-eslint/no-unsafe-return":"warn","@typescript-eslint/no-unsafe-argument":"warn"}'`.

### Unused eslint-disable directives

The scanner does not report a directive that suppresses nothing, but the `recommended` config sets `reportUnusedDisableDirectives` to `error`, so local ESLint fails on one: remove it.

The two runs can disagree about which directives are used, since the scanner switches some rules off and resolves dependencies in its own environment (see the `moment` section above).

- **Needed only locally**: keep the directive, with a description. The scanner neither needs nor reports it.
- **Needed only by the scanner**: a directive cannot help, since local ESLint reports it as unused. Fix the code instead.

### CSS lint warnings (`!important`, `:has`)

**Observed**: 2026-10-17, the plugin directory's CSS lint

The scanner's CSS lint reports both as warnings, which do not block a submission.

- **`!important`**: the lint flags every one. Prefer setting, on the element itself, a variable Obsidian's winning rule reads; keep `!important`, with a comment naming the competing selector and its specificity, only where that rule is gated on state classes and sets a literal value. See `obsidian-css-specificity.md`.
- **`:has()`**: the lint flags every one, citing broad selector invalidation, however narrowly it is anchored; Obsidian's own `app.css` uses 14 `:has()` selectors (1.14.4). Replace one where something else can stand in:
  - **A state the script already knows**: when the plugin's own code adds or removes what the `:has()` tests, set a class or attribute there instead — an attribute on a list's rows container kept only while the list has entry rows, for one.
  - **`display: contents`**: when the `:has()` only draws a hidden element's text elsewhere, give the element `display: contents` instead. It has no box, so a check for shown elements skips it, while its children render in its place as real text; see `declarative-settings-api.md`.
  - A `:has()` nested inside another `:has()` is discarded by Electron outright; see `electron-css-quirks.md`.
- **Local check**: a local `@eslint/css` rule flags every `:has()` — `css/selector-complexity` with `disallowPseudoClasses: ['has']`, as a warning to match the directory. `@eslint/css` cannot parse SCSS, so a plugin written in SCSS that keeps its compiled `styles.css` untracked lints that compiled file: compile the SCSS (`npm run css`, say) before `eslint .`, or there is no CSS to lint.
