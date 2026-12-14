---
title: Doc index
description: Index of all cross-plugin knowledge files — when and why to read each one.
author: 🤖 Generated with Claude Code
updated: 2026-12-14
---
# Doc index

> [!important]
> While an effort is made to keep these docs continuously up to date, all content is generated with Claude Code and may contain inaccuracies — verify important information.

| Doc | Read before |
|---|---|
| `undocumented-obsidian-apis.md` | Using an undocumented Obsidian property or method: Bases internals, the history stack and back press, `app.customCss`, `app.dragManager`, `computeMetadataAsync`, `app.metadataTypeManager`, `app.mobileNavbar`, `requestUrl` logging, `obsidian://` decoding, `leaf.rebuildView()`, a split's `insertChild`/`removeChild`, the Backlinks component's collapse flags. |
| `ios-webkit-quirks.md` | Touching content-visibility, `IntersectionObserver`, scroll-state container queries, `-webkit-line-clamp` beside a float, touch on `position: fixed`, long-press image drag, click synthesis, iPad `any-hover`, iOS `requestUrl`, a regular expression that runs on every drawn value, a `:has()` selector (invalidation cost on DOM inserts), or code that inserts several elements and then reads their layout. |
| `electron-popout-quirks.md` | Running `document`, `window`, observers, `requestAnimationFrame`, `instanceof`, `createEl`, `new Image()` or `fonts.ready` in code that may run in a popout window. |
| `image-loading-quirks.md` | Swapping, clearing or prefetching an `img` source or `background-image`, reading `naturalWidth`/`complete`, or setting `decoding` / `img.decode()`. |
| `obsidian-api-quirks.md` | Using `vault.process()`/`modify()`, `Notice`, `openFile`, the metadata cache after a write, Bases `config.get()`/`set()` and view options, plugin reload, `rename` ordering, a file moved outside Obsidian, `AbstractInputSuggest`, Markdown post-processors, `workspace.changeLayout()` on mobile, or any file I/O that races Obsidian's debounced writes. |
| `declarative-settings-api.md` | Building a settings tab with `getSettingDefinitions()` (Obsidian 1.13+): re-evaluation, `render` and `update()`, row matching, batching, search indexing, keyboard navigation. |
| `android-chromium-quirks.md` | Using CSS environment variables, DOM timing, scroll, animations, `navigator.share` or `blob:` downloads in Android's WebView. |
| `webkit-compositor-constraints.md` | Doing scroll-concurrent DOM work or touch gestures on iOS/iPadOS: momentum-killing APIs, `scrollTop` writes, double-rAF, layer promotion. |
| `obsidian-review-scanner.md` | Fixing findings from Obsidian Community's review scanner, answering CSS lint warnings, adding eslint-disable comments, or submitting or releasing a plugin. |
| `electron-css-quirks.md` | Writing nested `:has()`, `-webkit-line-clamp`, `hyphens: auto`, text-heavy `opacity` transitions, `.cm-line` `z-index`, `scrollTop` corrections, `calc-size()` rounding, or `invert()` filter transitions. |
| `obsidian-css-specificity.md` | Overriding CSS on an Obsidian-owned element, removing `!important`, naming a plugin class, or relying on stylesheet load order. |
| `read-view-inline-html.md` | Reproducing the text Read view shows for a line with inline HTML or an HTML block. |
| `obsidian-ui-behavior.md` | Replicating native UI: Native interface's buttons under an overlay, its native menus and missing ribbon on phones, the image lightbox's gestures, `mobile-tap`, safe-area insets, Bases Cards' failed-cover retry, the 1.16 sidebar drawers, Canvas cards, link suggester rows, or editor line stacking and `contain: paint`. |
| `templater-quirks.md` | Relying on Templater's trigger on new file creation, folder templates or Excluded folders, or moving or syncing files that hold Templater code into a vault where Templater runs. |
| `obsidian-cli-quirks.md` | Running the Obsidian CLI (`obsidian`): placing `vault=`, moving files with `move`, or reading a value back from `eval code=`. |
