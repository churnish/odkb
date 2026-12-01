---
title: Obsidian API quirks
description: Undocumented Obsidian API behaviors. Covers file write timing, race conditions, how an open note's view reloads after a vault write, Reading view's stale hidden editor, background tabs and focus, Bases config quirks, Bases views built but never loaded, what a plugin reload leaves running, rename ordering and case-only renames, which body tags the metadata cache indexes, tooltips and input suggest defaults, and workarounds.
author: 🤖 Generated with Claude Code
updated: 2026-12-01
---
# Obsidian API quirks

## Debounced disk writes (~2 seconds)

Obsidian debounces all file writes via `TextFileView.requestSave` with a **2-second** delay (documented in the TypeScript API). This applies globally — Markdown files, `.base` files, and any file managed by Obsidian's editor system.

### Implication for `vault.process()`

`vault.process(file, fn)` reads the file **from disk**, not from Obsidian's in-memory state. If Obsidian has pending in-memory changes that haven't been flushed (within the ~2s debounce window), `vault.process()` reads stale content. Writing back the transformed result overwrites the file **without** the pending changes. What becomes of them depends on the view holding them:

- **An open Markdown view merges them back**: a view that is still dirty, and was not empty when last saved, three-way merges its text with the new file text, shows a "modified externally" notice, and saves both changes — see "A vault write reloads the open view" below.
- **An open `.base` file loses them**: its view loads the outside write as a new query object, replacing its own unflushed changes — see "How an open `.base` saves and reloads" below.

### Known race condition

When a user creates a new Bases view and quickly switches its type (e.g., from table to a plugin-provided layout), the new view exists in Obsidian's memory but not on disk. If `vault.process()` runs within the debounce window, it reads the file without the new view, rewrites it, and the view is lost. Obsidian then shows "View X not found."

## A vault write reloads the open view

**Observed**: 2026-10-15 to 2026-10-16, Obsidian 1.14.4 (desktop); the dirty flag and the merge conditions read from `app.js`

After `vault.process()` or `vault.modify()` writes a note that a view shows, Obsidian reloads the view from the file:

- **The reload trails the event**: the view reads the file asynchronously, so `setViewData(fileText, false)` runs +1 to +55 ms after the vault `modify` event.
- **It fires `editor-change`**: the workspace `editor-change` event fires for that view, with `info` the `MarkdownView` — so `info.file` is the note — and the editor already holding the reloaded text. In Reading view only the current mode reloads; see "Reading view's hidden editor goes stale" below.
- **Hidden tabs reload too**: a tab that is not the selected one in its group reloads the same way.
- **A clean view is overwritten**: a view that is not dirty takes the file's text as it stands. `requestSave()` marks a view dirty, and its save clears the flag as it starts.
- **A dirty view is merged**: when a dirty view's text differs from both its last saved text and the new file text, Obsidian three-way merges the three and shows "“<name>” has been modified externally, merging changes automatically." Both changes are kept, and saved about 2s later.
- **An empty last save skips the merge**: `TextFileView.loadFileInternal` merges only when the last saved or loaded text is non-empty, so the view of a note that was empty — a note just created — takes the file's text even while dirty. Measured: text written into a new note's editor before the reload was lost.
- **No change, no reload**: a write that leaves the text unchanged fires no `modify` event and no reload. Two back-to-back writes each reload, in order, with the file text current at the time.

### Waiting for the reload

- **Check once after subscribing**: the reload's `editor-change` can fire before an awaited `vault.read()` of the same file resolves, so a wait that subscribes only after that read misses it. Check the view's state once right after subscribing.
- **Compare with line breaks normalized**: a view reports a CRLF file's text with LF line breaks, through `getViewData()` and `editor.getValue()` alike, while `vault.read()` returns the text as stored.
- **A note ending at its properties fence keeps its ending**: a reload of a note whose text ends at the closing `---` of its properties appends no line break. Live Preview appends one only on the view's initial load, which leaves the view dirty until Obsidian saves it about 2s later.

### The metadata cache lags the write

- **The cache indexes 4–7 ms after the write**: code running right after a write — another plugin's event fired right after its own write, say — still reads the old `getFileCache()` result.
- **Parse the text instead of waiting**: run the written text through `computeMetadataAsync` (see `undocumented-obsidian-apis.md`) to judge its tags, headings or properties at once.

## Reading view's hidden editor goes stale

**Observed**: 2026-10-15 to 2026-10-16, Obsidian 1.14.4 (desktop) — measured, with the call sites read from `app.js`

A Markdown view in Reading view keeps its editor rendered but hidden behind the preview, and Obsidian stops updating it:

- **Only the current mode is updated**: in Reading view, `saveFrontmatter` and `onExternalDataChange` call `setViewData(text, false)`, which updates only the current mode. `view.editor.getValue()` can then hold text older than the file — a property added through the Properties panel stays out of it.
- **The view's own text is current**: `view.getViewData()` (it returns `this.currentMode.get()`), `view.data` and the file all hold the new text.
- **A write into the hidden editor is lost**: it fires `editor-change`, with `info` the view, but never reaches the file.
- **Switching back discards it**: on a switch back to editing, `setMode` reloads the editor from `view.data`.
- **How a note lands in Reading view**: Obsidian's own note creators open a new note with `state: { mode: 'source' }`, so it opens for editing in Source view or Live Preview. A plain `leaf.openFile(file)` follows "Default view for new tabs" instead.

### Implication

- **Read through `getViewData()`**: unless the code only runs in Source view or Live Preview, read a Markdown view's text through `getViewData()`, not `editor.getValue()`.
- **Write through the editor only while editing**: when `view.getMode()` is not `'source'`, write the file instead.

## Opening a note in a background tab

**Observed**: 2026-10-15 to 2026-10-16, Obsidian 1.14.4 (desktop) — measured, with `openFile`'s activation and `createLeafInTabGroup` read from `app.js`

- **`active: false` cannot keep a new tab in the background**: `leaf.openFile(file, { active: false })` still left the leaf active, with keyboard focus inside it. `WorkspaceLeaf.openFile` passes `active` on as `state.active ?? (this === workspace.activeLeaf)`, so `false` only skips activating the leaf again — and the leaf may already be active from its creation (next bullets).
- **`createLeafInParent` activates the new leaf**: measured with "Always focus new tabs" off, `workspace.createLeafInParent(tabGroup, index)` made the new leaf the active one and selected its tab before any `openFile`.
- **"Always focus new tabs" decides it for `getLeaf('tab')`**: `createLeafInTabGroup`, which `getLeaf('tab')` runs, activates the new leaf only when `focusNewTab` ("Always focus new tabs", on by default) is on. With it off, a Cmd+click on a link opens the note in a tab that never becomes active.
- **Send focus back explicitly**: after the open, `workspace.setActiveLeaf(previousLeaf, { focus: true })` hands the active leaf and keyboard focus back.
- **An unselected tab's editor takes a cursor, not focus**: `editor.focus()` there leaves focus where it was and does not select the tab, while `editor.setCursor()` there persists until the tab is shown.
- **`editor.hasFocus()` reads the window too**: it reads `false` whenever the window itself lacks OS focus. Judge focus by `document.activeElement`.

## Notice container stale cache

> Observed in Obsidian **1.12.1**, installer 1.11.4.

Obsidian caches the `.notice-container` DOM element in a `Map<Window, HTMLDivElement>` keyed by `activeWindow`. When the last notice in a container fades out, `Notice.hide()` detaches both the notice element and the empty container from the DOM — but does **not** remove the Map entry.

On the next `new Notice()`, the constructor finds the cached (but detached) container via `Map.get(activeWindow)`, appends the new notice to it, and never re-attaches the container to `document.body`. The notice is invisible.

### When it triggers

This only affects notices created **after all previous notices have fully faded** (animation complete + detach). If notices overlap (a new one while another is still visible), the container stays in the DOM and the bug doesn't manifest.

### Workaround

After `new Notice()`, check if the container is connected and re-attach if stale:

```typescript
const notice = new Notice("...");
const nc = (notice as { containerEl?: HTMLElement }).containerEl?.parentElement;
if (nc && !nc.isConnected) {
  activeWindow.document.body.appendChild(nc);
}
```

## `BasesEntry.getValue()` undocumented `.data` property

> Observed in Obsidian **1.12.1**, installer 1.11.4.

`BasesEntry.getValue(propertyId)` returns `Value | null`. The official `Value` class hierarchy only exposes `toString()`, `isTruthy()`, `equals()`, `looseEquals()`, and `renderTo()`. No `.data` accessor is typed.

At runtime, `Value` subclasses store their raw data in an undocumented `.data` property:

- `PrimitiveValue<T>` (StringValue, NumberValue, BooleanValue, etc.): `.data` is the primitive value (`string`, `number`, `boolean`).
- `ListValue` (multitext properties like `tags`, `aliases`): `.data` is an array of `Value` objects or primitives.

### Accessing raw data

The plugin accesses `.data` via type assertion since it's not in the type definitions:

```typescript
const value = entry.getValue("note.author") as { data?: unknown } | null;
const data = value?.data;
if (Array.isArray(data)) {
  // multitext: data is an array
} else if (typeof data === "string") {
  // text: data is a string
}
```

### Fragility

This relies on Obsidian's internal `Value` implementation. If the internal property is renamed or restructured, access breaks silently (returns `undefined`). There is no public API alternative for extracting raw values beyond `toString()`.

## How an open `.base` saves and reloads

> Observed in Obsidian **1.14.2**.

A `.base` file's save and reload behavior depends on how it is open, and the differences make an outside write to any open form unsafe.

- **Config writes never touch disk directly.** `BasesViewConfig.set(key, value)` mutates the config's in-memory data object — `null` deletes a key, any other value (including `undefined`) is assigned — then calls the owning query's `save()`, routed to whichever save function the hosting instance registered. `get(key)` returns the raw stored value with no schema-default fallback (see "Bases `config.get()` returns the raw stored value" below). `getAll()` returns that same live data object, or a fresh empty one before anything is set.
- **A standalone tab** debounces its save 2000ms from the *first* pending change — a later change in the same window does not restart the timer — and the flush serializes whatever the view's query holds at flush time, not the value at the moment of the edit. The tab ignores its own resulting disk write (a saving flag, then an equality check against what it last wrote), but an outside write that differs is loaded as a new query object, **replacing** the tab's own unflushed changes rather than merging with them.
- **An embedded view** debounces its save 1000ms and writes the query object its last change belonged to — even when a write from elsewhere has since reloaded the embed into a newer one, so its flush can land a stale copy over that write. Unlike a standalone tab, it reloads on every change to the file, its own writes included.
- **A view written as a code block in a note** saves through a short-debounced rewrite of the block's own text in the host note — it never touches a `.base` file at all.
- **A same-content reload keeps the same config object.** `QueryController.setQuery()` re-uses the existing query object when the incoming query serializes identically to what it already holds, so a round-trip that changes nothing does not invalidate an object a caller is still holding. Any other reload assigns a new query object, and the controller re-points the active view's config to it on every update regardless.
- **The Configure view UI keeps its own reference.** Once opened, it holds the config object that was live at the time. If the file reloads underneath it into a new query object, the UI's next edit still writes to the old object, and saving from that old query hands the controller the old query back — undoing the reload.
- **Each `set()` has a real cost.** It serializes the whole query about three times — the save function's last-written copy and the controller's identical-content check — which measured about 1ms per call against a small file (20 calls took 22ms on an M4 Pro with a 715-byte base), scaling with file size.
- **Patching a live view's save methods observes nothing.** Replacing `save` or `onModify` on an already-constructed standalone view logged no calls, because the debounced save and the vault's modify listener hold references taken when the view was built. Read the file from disk with a direct filesystem read to see when a save lands.
- **Multiple visible instances of the same file race independently.** Each instance debounces and flushes on its own schedule, so when two instances of the same file are visible and initializing at once, an edit made in one can be silently discarded if the other instance's shorter flush window reloads the file first. This needs two concurrently-initializing visible instances of the same file plus an edit landing inside the other's flush window — not a path an ordinary single-instance edit reaches.

### Implication

A background write to an open `.base` file through `vault.process()` or `vault.modify()` races every mechanism above — it can be silently replaced by a pending in-memory save, or itself replace another instance's unflushed edit. Writing through `config.set()` on the config object the running instance already holds rides Obsidian's own save path instead, avoiding the race entirely outside the multi-instance case above.

## Add view creates a `table` view first

**Observed**: 2026-09-25, Obsidian 1.14.2 (installer 1.14.2)

A view added through Obsidian's own Add view is created as `type: table`, the default layout, and the user picks another layout afterwards. That switch is an ordinary config edit, so it reaches disk only when the debounced save flushes (see "How an open `.base` saves and reloads" above). Until then the `.base` file still reads `table`.

- **A file-reading classifier sees the stale type**: code that reads the file to decide whether a view is one of its own skips the new view. Measured: a plugin's first-time setup for the new view, keyed on the file, landed 2058ms after the type switch.
- **Classify from the in-memory config**: whenever the answer feeds a render, read the view's type from its live `config`, NEVER from the file.
- **Not every new view passes through `table`**: a view written with its target type from the start — in a `.base` file a plugin creates itself, say — and one made with Duplicate view, which copies the source view's type, never do.

For the data loss a `vault.process()` write risks in the same window, see "Known race condition" above.

## A Bases layout switch keeps the view's data

**Observed**: 2026-09-27, Obsidian 1.14.2 (read from `app.js`)

A view's settings live in one data object that every layout reads, so switching a view's layout hands the same keys to the next layout.

- **Own properties vs data**: `type`, `name`, `filters`, `groupBy`, `order`, `sort`, `limit` and `summaries` are properties of the view config itself. Every other key lives in its data object — the one `getAll()` returns and `set()` writes.
- **A layout switch changes only `type`**: the Configure view page reassigns `type` on the same config object, so the data object and every key in it carry into the new layout, including keys the new layout never reads.
- **Unknown keys round-trip**: Obsidian saves keys it does not recognize, so one view's data can hold the keys of every layout it has been, core and plugin-provided alike.
- **Core layouts read shared names**: Cards reads `cardSize` (slider 50–800, default 200), `image`, `imageFit` and `imageAspectRatio`. Kanban reads `image`, `imageFit`, `imageAspectRatio`, `columnWidth` (200–500, default 280), `hideEmptyGroups` and `groupOrder`. Table reads `rowHeight` and `columnSize`, and List reads `markers`, `indentProperties` and `separator`. Cards and Kanban treat `imageFit: 'contain'` as contain and any other value as cover; their Cover option stores `''`.

### Implication

- **Never delete a key you do not own**: a view type that cleans its data against an allowlist erases every other layout's settings the moment a view is switched to it. Delete only keys your own plugin wrote.
- **A key named like a core one is shared**: when a custom layout also reads `cardSize` or `imageFit`, the core layout reads the same value back after a switch. Dropping it as default-equal against your own default changes what the core layout shows, since its default differs.

## Bases `config.get()` returns the raw stored value

**Observed**: 2026-09-25, Obsidian 1.14.2 (installer 1.14.2), read from `app.js`. An earlier note, observed on 1.12.1 (installer 1.11.4), said `get()` fell back to the schema default; 1.14.2 does not.

- **No fallback**: `BasesViewConfig.get(key)` returns `data?.[key]`, so a key the view does not store reads `undefined`. `getAll()` returns `this.data || {}` (app.js 1.14.2 L136285): the live `data` object, or a fresh `{}` while nothing is stored.
- **`set(key, null)` deletes the key**: `set()` runs `null === t ? delete this.data[e] : (this.data[e] = t), this.query.save()` (L136311), so `null` is the only value that removes a key — see "How an open `.base` saves and reloads" above for where the save goes. A patch format that uses `null` for "remove this key" therefore applies through `set()` as is, and a test stand-in for the config matches Obsidian only if its own `set(key, null)` deletes and its `getAll()` returns the live object.
- **Schema defaults live in the settings UI only**: each control in the view settings menu shows `config.get(key) ?? option.default`. A reader that wants the same value for an absent key must apply its own default.

### Implication for dynamic defaults

- **Panel and render can disagree**: a schema default computed at runtime (e.g., merged with a settings template) reaches only the settings UI. The control shows it for an absent key while `config.get()` returns `undefined`, so the reader must resolve the same fallback itself.
- **A cleared picker shows the default again**: a property picker clears with `set(key, undefined)`. `get()` then returns `undefined`, the YAML dumper drops the key on save, and the next time the menu is shown the control displays the schema default.

## Bases YAML normalization strips default values

> Observed in Obsidian **1.8.9**, installer 1.7.7.

When Obsidian writes `.base` files, it strips YAML properties whose values match the schema default. For example, setting `rightPropertyPosition: right` (the default) causes the line to be removed entirely on the next write cycle.

### Implication

After testing with a non-default value (e.g., `rightPropertyPosition: column`), reverting to the default in the UI removes the YAML line rather than writing `rightPropertyPosition: right`. Code that checks for the presence of a YAML key to determine whether it was explicitly set cannot distinguish "explicitly set to default" from "never set."

### Workaround

Accept that default-valued properties are absent from YAML, and resolve an absent key against the reader's own defaults at read time. `config.get()` returns `undefined` for it (see "Bases `config.get()` returns the raw stored value" above).

## Bases view options have no change callback

**Observed**: 2026-09-25, API 1.13.1 typings; re-run behavior read from `app.js` 1.14.2.

No `Bases*Option` type — nor the shared `BasesOption` base interface, nor `BasesOptionGroup` — declares an `onChange`; the only per-control hook is `shouldHide?: () => boolean`. A setting that depends on another can therefore only be hidden and ignored when read — never cleared or reset when the other one changes.

- **Re-run trigger**: after every control's own `set(key, value)` call, Obsidian calls `updateHiddenOptions()`, which re-invokes `shouldHide()` for every control across all groups in the panel — not just the control that changed.
- **Group auto-hide**: for a `"group"`-type control that isn't itself hidden by its own `shouldHide()`, `updateHiddenOptions()` also hides the group when every one of its items is hidden — the group stays visible only while at least one item inside it is.
- **Groups cannot nest**: `BasesAllOptions` is `BasesOptions | BasesOptionGroup<BasesOptions>` — a group's `items` are typed as `BasesOptions[]`, the leaf-option union, never `BasesAllOptions[]`. A group cannot contain another group.

## Bases can build a view it never loads

**Observed**: 2026-12-01, Obsidian 1.15.1 (installer 1.15.0), read from `app.js`

`QueryController.update()` (app.js 1.15.1 L118484) builds a view from its factory and hands it to `addChild()`, which loads a child only while the controller itself is loaded (L46235).

- **Built after its leaf closed**: a `.base` file view sets its query once its file read resolves (`loadFileInternal()` L130764, then `setViewData()` L144464, `setQuery()`, `update()`), and an embedded base once its own read resolves (`loadFile()` L118760). Neither checks after the `await` that it is still loaded. When the leaf or embed unloads during the read — a popout closed while its base is opening, say — the unloaded controller still runs `update()` and constructs a view that is never loaded.
- **`unload()` skips a never-loaded component**: `Component.unload()` returns at once unless `_loaded` is set (L46226), so neither the registered cleanups nor `onunload()` run when the controller later drops the view through `removeChild()` or `clear()`.
- **Subscribe in `onload()`, never the constructor**: anything a Bases view's constructor registers outlives a view built this way, and its handlers keep running against a dead view, whose closed popout's document no longer behaves like a live one (see "A closed popout's `document.fonts.ready` is `undefined`" in `electron-popout-quirks.md`). What `onload()` registers exists only for a loaded view, so it goes when the view unloads.

## A plugin reload leaves its open Bases views running

**Observed**: 2026-09-25, Obsidian 1.14.2 (installer 1.14.2)

`app.plugins.disablePlugin()` followed by `enablePlugin()` does re-evaluate `main.js` — module-level state is new afterwards — but every open Bases view the plugin registered stays in place, still running the previous module's code.

- **Nothing rebuilds a Bases view**: `registerBasesView` (app.js 1.14.2 L170695) only adds to the Bases plugin's `registrations` map, and the plugin's unload only deletes that entry. `QueryController.update()` (L147133) builds a new view only when the config's `type` differs from the live view's, and a reload changes no type.
- **Ordinary views are rebuilt**: the workspace rebuilds every leaf of a plugin view type registered with `registerView` on `view-registered`/`view-unregistered` (L167310).
- **Diagnostic trap**: a stale open view reads exactly like a reload that never re-read `main.js`. The reload did re-read it; the open view kept the old code.
- **Confirming every view runs the current build**: collect the views reachable from the leaves (see "Finding every controller" in `undocumented-obsidian-apis.md`) and check that they share one constructor — or, where several view classes extend one shared parent class, one parent class: `Object.getPrototypeOf(Object.getPrototypeOf(view)).constructor`. A view left from the previous load carries a different one.

To rebuild the stale views, see "Replacing a view in place" in `undocumented-obsidian-apis.md`.

### What triggers an in-place reload

Obsidian never watches `main.js` itself: the plugin manager's `raw` handler reacts only to an enabled plugin's `data.json`. An in-place reload — a disable, then an enable, without restarting the app — comes only from:

- **`installPlugin`**, on install AND update (L171688): it runs `disablePlugin`, then `enablePlugin(id, true)`, when the plugin is loaded.
- **The CLI's `plugin:reload`**.
- **The Restricted mode toggle**.
- **The plugin's own toggle** in the Community plugins settings.
- **Third-party plugins** such as Hot Reload.

When a plugin reloads in place on an iPad, the likely trigger is Hot Reload itself (unconfirmed). It is not desktop-only, it tracks plugin folders that contain `.git`, and on mobile it needs only the vault `raw` event, which fires for whatever iOS's native file watcher reports. When it fires, it shows a `Plugin "<id>" has been reloaded` notice.

### The plugin's stylesheet is missing for part of the reload

During an in-place reload the plugin's stylesheet is absent from the disable until after `onload` resolves:

- **Removed first**: `Component.unload` (L53915) runs registered cleanups last-registered first, then `onunload()`. `loadCSS` registers the stylesheet's `detach()` after `onload`, so the stylesheet is gone before the cleanups `onload` registered run, and before `onunload()`.
- **Inserted last**: `loadPlugin` runs `load()`, then `loadCSS()`.

Measured, with the `changed` events of `app.plugins` (see `undocumented-obsidian-apis.md`):

| Time | Event |
|---|---|
| 825ms | Stylesheet removed |
| 893ms | `changed` from the disable, before the new module exists |
| 953ms | Stylesheet inserted |
| 996ms | `changed` from the enable, with the stylesheet present |

- **Rebuild on the first `changed`, not in `onload`**: the first `changed` a freshly loaded module can hear is the enable's, and the stylesheet is back by then. A view rebuilt while it is missing lays out unstyled — measured: a view that sizes its first render from layout filled only one batch (20 items, content 2.1 panes tall) instead of 50, and stayed that way until scrolled.
- **Scroll drifts while unstyled**: one open view's scroll went from 1400px to 3669px while the stylesheet was gone, and a rebuild that carried its position over landed at 1836px. Because the stylesheet goes first on unload, only a snapshot taken before the disable starts sees the styled layout.

## Renaming a file

### The vault `rename` event fires before `renameFile` resolves

**Observed**: 2026-10-12 (Android) and 2026-10-15 (macOS desktop), Obsidian 1.14.4; the call order read from `app.js`

`app.fileManager.renameFile(file, newPath)` runs the rename inside a queued link update, and the vault's `rename` event fires in the middle of it:

1. **Collects links first**: it waits until the metadata cache is clean, then walks every reference in the vault, recording where each resolves, so the wait before the rename grows with the vault.
2. **Renames**: the adapter moves the file and the vault fires `rename`, so every `rename` handler runs here.
3. **Rewrites links, then resolves**: only after updating the collected links does the promise resolve.

Measured: the event fired 53–73ms after the call on a Pixel 8a (GrapheneOS) and 111ms after it in a desktop vault; the promise resolved about 4–5ms after the event on both.

- **A `rename` handler runs before the caller continues**: code that awaits `renameFile` and then records the new path, to tell its own renames from the user's, records it too late for its own `rename` handler. Set any such marker before the call.
- **A rename started inside that window resolves before it happens**: while one rename's link update is running, another `renameFile` call joins its batch and resolves at once. Measured on desktop: a `renameFile` called from a `rename` handler resolved 2ms before its own `rename` event, with the file still at its old path.
- **The link prompt holds the promise open**: with "Automatically update internal links" off and links to rewrite, Obsidian asks first, and `renameFile` resolves only after the user answers.

### A case-only rename fails on Android shared storage

**Observed**: 2026-10-11 to 2026-10-12, Obsidian 1.14.4, Pixel 8a (GrapheneOS); the adapter check read from `app.js`

- **The filesystem folds case**: Android's shared storage resolves names case-insensitively — `test -e /storage/emulated/0/DOCUMENTS` succeeds with only `Documents` present.
- **The mobile adapter assumes it does not**: before renaming, an adapter throws `Destination file already exists!` when the destination exists, unless the adapter is flagged case-insensitive and the two paths differ only in case. The desktop adapter sets that flag by probing its filesystem; the mobile adapter hard-codes it to `false`, and its probe does nothing.
- **So `Note.md` → `note.md` throws**: the destination "exists" because it is the source itself. `vault.rename`, `fileManager.renameFile` and `adapter.rename` all end in that check.
- **Two steps work**: rename to a temporary sibling name that exists in no case first, then to the target. Not measured on iOS.

## Which body tags the metadata cache indexes

**Observed**: 2026-10-13, Obsidian 1.14.4; re-run 2026-10-15 — each case parsed with `computeMetadataAsync` (see `undocumented-obsidian-apis.md`)

| The tag sits | Indexed | Example → tags |
|---|---|---|
| On a line that opens an HTML block | No | `<div>#x</div>` → none |
| In a fenced code block, a `cardlink` or `embed` card's `title:` included | No | `title: #x` in a `cardlink` block → none |
| On the closing line of a multi-line HTML comment | No | `<!--`, `c`, `--> #x a` → none |
| In any part of a `%%` comment: the opener's tail, an inner line, the closer's tail | Yes | `x %% #t %% y` → `#t` |
| In a callout's title | Yes | `> [!note] #ct` → `#ct` |
| In `<script>` content or a hidden element inside a paragraph | Yes | `a <script>#x</script>` → `#x` |

- **The comment's closer line belongs to its `html` section**: the cache files a multi-line `<!-- … -->` as one `html` section, closer line included, so text after `-->` there is never tag-indexed — while Reading view shows it, as plain text.
- **Indexing ignores visibility**: a tag inside `<span hidden>` or `<script>` in a paragraph is indexed although Reading view shows none of it. For which lines open an HTML block, see `reading-view-inline-html.md`.
- **The cache trails typing**: Obsidian re-indexes a note when its file is modified, which for an open note happens only once the editor's debounced save lands. A tag being typed is absent from `getFileCache()` until then, so code reacting to it at once must read it from the text. For the lag behind a vault write, see "The metadata cache lags the write" above.

## Tooltips have no public hide

**Observed**: 2026-10-15, Obsidian 1.14.4 (read from `app.js`)

- **The API can only show one**: `displayTooltip()` and `setTooltip()` are public; the function that hides the tooltip on screen is module-private.
- **Empty content is a no-op**: `displayTooltip(el, '')` returns at once, so it neither hides nor replaces the tooltip on screen.
- **Obsidian hides its own through that private function**: the Add exclusion dialog behind the Excluded files setting shows its empty-filter error with `displayTooltip(input, message, { classes: ['mod-error'] })` and calls the private hide 2s later on the dialog window's timer. A plugin showing an error tooltip the same way has no call that takes it down.

## `AbstractInputSuggest` defaults

**Observed**: 2026-10-15, Obsidian 1.14.4 (read from `app.js`)

- **`limit` cuts after `getSuggestions()`**: the returned array is sliced to `limit` (100 by default; 0 disables the cut) before rendering, so a row appended last — a "Create …" entry after the matches, say — is the first one cut.
- **The default `selectSuggestion()` only calls back**: it runs the callback passed to `onSelect()` and nothing else. It neither writes the input nor closes the popover; the override or the callback has to call `setValue()` and `close()`.
- **`setValue()` fires no `input` event**: it assigns the input's `value` (a contenteditable's `innerText`) directly, so nothing listening for `input` hears it — the suggester's own refresh included.
