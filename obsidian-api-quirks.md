---
title: Obsidian API quirks
description: Undocumented Obsidian API behaviors. Covers file write timing, race conditions, how an open note's view reloads after a vault write, Read view's stale hidden editor, Markdown post-processor timing and re-rendering, background tabs and focus, `workspace.changeLayout()` on mobile, Bases config quirks, Bases views built but never loaded, what a plugin reload leaves running, rename ordering, case-only renames and moves made outside Obsidian, which body tags the metadata cache indexes, tooltips and input suggest defaults, and workarounds.
author: 🤖 Generated with Claude Code
updated: 2026-12-14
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

**Observed**: 2026-10-15 to 2026-10-16, Obsidian 1.14.4 (desktop)

After `vault.process()` or `vault.modify()` writes a note that a view shows, Obsidian reloads the view from the file:

- **The reload trails the event**: the view reads the file asynchronously, so `setViewData(fileText, false)` runs +1 to +55 ms after the vault `modify` event.
- **It fires `editor-change`**: the workspace `editor-change` event fires for that view, with `info` the `MarkdownView` — so `info.file` is the note — and the editor already holding the reloaded text. In Read view only the current mode reloads; see "Read view's hidden editor goes stale" below.
- **Hidden tabs reload too**: a tab that is not the selected one in its group reloads the same way.
- **A clean view is overwritten**: a view that is not dirty takes the file's text as it stands. `requestSave()` marks a view dirty, and its save clears the flag as it starts.
- **A dirty view is merged**: when a dirty view's text differs from both its last saved text and the new file text, Obsidian three-way merges the three and shows "“<name>” has been modified externally, merging changes automatically." Both changes are kept, and saved about 2s later.
- **An empty last save skips the merge**: Obsidian merges only when the last saved or loaded text is non-empty, so the view of a note that was empty — a note just created — takes the file's text even while dirty. Measured: text written into a new note's editor before the reload was lost.
- **No change, no reload**: a write that leaves the text unchanged fires no `modify` event and no reload. Two back-to-back writes each reload, in order, with the file text current at the time.

### Waiting for the reload

- **Check once after subscribing**: the reload's `editor-change` can fire before an awaited `vault.read()` of the same file resolves, so a wait that subscribes only after that read misses it. Check the view's state once right after subscribing.
- **Compare with line breaks normalized**: a view reports a CRLF file's text with LF line breaks, through `getViewData()` and `editor.getValue()` alike, while `vault.read()` returns the text as stored.
- **A note ending at its properties fence keeps its ending**: a reload of a note whose text ends at the closing `---` of its properties appends no line break. Edit view appends one only on the view's initial load, which leaves the view dirty until Obsidian saves it about 2s later.

### The metadata cache lags the write

- **The cache indexes 4–7 ms after the write**: code running right after a write — another plugin's event fired right after its own write, say — still reads the old `getFileCache()` result.
- **Parse the text instead of waiting**: run the written text through `computeMetadataAsync` (see `undocumented-obsidian-apis.md`) to judge its tags, headings or properties at once.

## Read view's hidden editor goes stale

**Observed**: 2026-10-15 to 2026-10-16, Obsidian 1.14.4 (desktop)

A Markdown view in Read view keeps its editor rendered but hidden behind the preview, and Obsidian stops updating it:

- **Only the current mode is updated**: in Read view, a Properties panel edit and an outside write to the file update only the current mode. `view.editor.getValue()` can then hold text older than the file — a property added through the Properties panel stays out of it.
- **The view's own text is current**: `view.getViewData()`, `view.data` and the file all hold the new text.
- **A write into the hidden editor is lost**: it fires `editor-change`, with `info` the view, but never reaches the file.
- **Switching back discards it**: on a switch back to editing, the editor reloads from `view.data`.
- **How a note lands in Read view**: a note Obsidian's own commands create opens for editing, in Source view or Edit view, whatever "Default view for new tabs" says. A plain `leaf.openFile(file)` follows "Default view for new tabs" instead; `state: { mode: 'source' }` opens it for editing.

### Implication

- **Read through `getViewData()`**: unless the code only runs in Source view or Edit view, read a Markdown view's text through `getViewData()`, not `editor.getValue()`.
- **Write through the editor only while editing**: when `view.getMode()` is not `'source'`, write the file instead.

## Markdown post-processors

**Observed**: 2026-12-14, Obsidian 1.16.1

- **One detached block per call**: a post-processor receives one block element per call — the block's wrapper, before it is attached to the page. `ctx.containerEl` is the section container, in Read view, embeds, hover popovers and Canvas alike.
- **Image embeds finish a microtask later**: a local image embed gains its `image-embed` class and its `img` a microtask after the post-processor runs, so a post-processor that inspects embeds must defer the check (with `queueMicrotask`, say).
- **Registering re-renders nothing already open**: the static `MarkdownPreviewRenderer.registerPostProcessor` fires no `post-processor-change` event (undocumented) and leaves every open view as it was rendered. To apply the processor to open views, call `previewMode.rerender(true)` on Read view leaves, and the undocumented `leaf.rebuildView()` (see `undocumented-obsidian-apis.md`) on Canvas leaves and on Live Preview leaves that show embedded notes.
- **`rebuildView()` loses scroll offset**: on a Live Preview leaf with a tall embed it kept the top line, but lost about 158 px of scroll offset.
- **A late sort order can miss a re-render**: a processor registered with a sort order after 0 did not run on a block that another plugin re-rendered in a popout once that plugin had finished loading late; one registered with sort order -1 did.

## Opening a note in a background tab

**Observed**: 2026-10-15 to 2026-10-16, Obsidian 1.14.4 (desktop)

- **`active: false` cannot keep a new tab in the background**: `leaf.openFile(file, { active: false })` still left the leaf active, with keyboard focus inside it. `false` only keeps `openFile` from activating the leaf, and the leaf may already be active from its creation (next bullets).
- **`createLeafInParent` activates the new leaf**: measured with "Always focus new tabs" off, `workspace.createLeafInParent(tabGroup, index)` made the new leaf the active one and selected its tab before any `openFile`.
- **"Always focus new tabs" decides it for `getLeaf('tab')`**: `getLeaf('tab')` activates the new leaf only when `focusNewTab` ("Always focus new tabs", on by default) is on. With it off, a Cmd+click on a link opens the note in a tab that never becomes active.
- **Send focus back explicitly**: after the open, `workspace.setActiveLeaf(previousLeaf, { focus: true })` hands the active leaf and keyboard focus back.
- **An unselected tab's editor takes a cursor, not focus**: `editor.focus()` there leaves focus where it was and does not select the tab, while `editor.setCursor()` there persists until the tab is shown.
- **`editor.hasFocus()` reads the window too**: it reads `false` whenever the window itself lacks OS focus. Judge focus by `document.activeElement`.

## `workspace.changeLayout()` on mobile

**Observed**: 2026-12-14, Obsidian 1.16.1

- **The sidebars are gone while it runs**: while `changeLayout()` rebuilds the layout, the sidebar splits are torn down: `workspace.leftSplit` and `workspace.rightSplit` are null, and `rootSplit` is momentarily unavailable.
- **The left drawer is built before `leftSplit` points to it**: building the new left drawer calls its views button's `setOptions` while `workspace.leftSplit` is still null, so a wrapper on that button's prototype `setOptions` must not dereference `workspace.leftSplit`.
- **Code that reads them meanwhile throws**: a patched sidebar views button handler, or another plugin's layout autosave calling `getLayout()`, throws in that window.
- **Only a throw inside the rebuild breaks it**: a sidebar views button handler runs inside the rebuild, so its throw rejects the promise `changeLayout()` returned and leaves the app blank, with no sidebars, until a restart. A plugin's autosave throws in its own call: the rebuild finishes and the promise settles (measured on the Pixel, 2026-12-14). Nothing broken is saved, and an app restart restores the last layout.
- **Reorder sidebar tabs in place instead**:
  1. **Missing views**: `getLeftLeaf(false)` or `getRightLeaf(false)`, then `setViewState()`.
  2. **Order**: the undocumented `split.removeChild(leaf)`, then `split.insertChild(i, leaf)`, on the sidebar split (see `undocumented-obsidian-apis.md`).
  3. **Extras**: `detach()`.
  4. **Save**: `requestSaveLayout()`.
- **Mobile keeps a layout file of its own**: phones and tablets save their layout to `.obsidian/workspace-mobile.json`, desktop to `.obsidian/workspace.json`.

## A notice can land in a detached container

> Observed in Obsidian **1.12.1**, installer 1.11.4.

A `Notice` appears in the `.notice-container` of the window that is `activeWindow` when it is created, and a window reuses the same container element for its later notices. When the last notice in a container fades out, the empty container leaves the DOM along with it.

The next `new Notice()` in that window still lands in that same container, now detached, and the container is not put back into `document.body`. The notice is invisible.

### When it triggers

This only affects notices created **after all previous notices have fully faded** (fade-out finished and the container removed). If notices overlap (a new one while another is still visible), the container stays in the DOM and the bug doesn't manifest.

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

Access `.data` through a type assertion, since it is not in the type definitions:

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

This relies on the undocumented `data` property of a `Value`. If that property is renamed or restructured, access breaks silently (returns `undefined`). There is no public API alternative for extracting raw values beyond `toString()`.

## How an open `.base` saves and reloads

> Observed in Obsidian **1.14.2**.

A `.base` file's save and reload behavior depends on how it is open, and the differences make an outside write to any open form unsafe.

- **Config writes reach disk only through a delayed save.** `BasesViewConfig.set(key, value)` changes the config's live data at once — `null` deletes the key, any other value (including `undefined`) is stored — and the file changes only when the open base saves, on the schedules below. `get(key)` returns the raw stored value with no schema-default fallback (see "Bases `config.get()` returns the raw stored value" below). `getAll()` returns that same live data object, or a fresh empty one before anything is set.
- **A standalone tab** saves 2000ms after the *first* unsaved change — a later change in that window does not push the save back — and writes the config as it stands when the save lands, not as it stood at the edit. The tab does not reload from its own save, but an outside write with different content reloads it into a new config object, **discarding** the tab's unsaved changes rather than merging with them.
- **An embedded base** saves 1000ms after a change and writes the config object that change was made on — even when a write from elsewhere has since reloaded the embed into a newer one, so its save can land a stale copy over that write. Unlike a standalone tab, it reloads on every change to the file, its own saves included.
- **A base written as a code block in a note** saves by rewriting the block's own text in the host note shortly after a change — it never touches a `.base` file at all.
- **A same-content reload keeps the same config object.** When the file reloads with content identical to what the view holds, the view keeps its config object, so an object a caller still holds stays live. A reload with any other content gives the view a new config object: the view's `config` points at the new one, while a reference taken before the reload still points at the old one.
- **The Configure view panel keeps its own reference.** Once opened, it holds the config object that was live at the time. If the file reloads underneath it into a new config object, the panel's next edit still goes to the old object, and the save that follows puts the old object's content back in the file and in the view — undoing the reload.
- **Each `set()` has a real cost.** One call took about 1ms against a small file (20 calls took 22ms on an M4 Pro with a 715-byte base), and the cost grows with the file's size.
- **Patching a live view's save methods observes nothing.** Wrapping the save and file-change methods of an already-built standalone view logged no calls while the view went on saving and reloading. Read the file from disk with a direct filesystem read to see when a save lands.
- **Multiple visible instances of the same file race independently.** Each instance saves and reloads on its own schedule, so when two instances of the same file are visible and initializing at once, an edit made in one can be silently discarded if the other instance's shorter save delay reloads the file first. This needs two visible instances of the same file initializing at once plus an edit landing inside the other's save delay — not a path an ordinary single-instance edit reaches.

### Implication

A background write to an open `.base` file through `vault.process()` or `vault.modify()` races every behavior above — it can be silently replaced by a pending in-memory save, or itself replace another instance's unsaved edit. Writing through `config.set()` on the config object the running instance already holds goes through the open base's own delayed save instead, avoiding the race entirely outside the multi-instance case above.

## Add view creates a `table` view first

**Observed**: 2026-09-25, Obsidian 1.14.2 (installer 1.14.2)

A view added through Obsidian's own Add view is created as `type: table`, the default layout, and the user picks another layout afterwards. That switch is an ordinary config edit, so it reaches disk only when the debounced save flushes (see "How an open `.base` saves and reloads" above). Until then the `.base` file still reads `table`.

- **A file-reading classifier sees the stale type**: code that reads the file to decide whether a view is one of its own skips the new view. Measured: a plugin's first-time setup for the new view, keyed on the file, landed 2058ms after the type switch.
- **Classify from the in-memory config**: whenever the answer feeds a render, read the view's type from its live `config`, NEVER from the file.
- **Not every new view passes through `table`**: a view written with its target type from the start — in a `.base` file a plugin creates itself, say — and one made with Duplicate view, which copies the source view's type, never do.

For the data loss a `vault.process()` write risks in the same window, see "Known race condition" above.

## A Bases layout switch keeps the view's data

**Observed**: 2026-09-27, Obsidian 1.14.2

A view's settings live in one data object that every layout reads, so switching a view's layout hands the same keys to the next layout.

- **Own properties vs data**: `type`, `name`, `filters`, `groupBy`, `order`, `sort`, `limit` and `summaries` are properties of the view config itself. Every other key lives in its data object — the one `getAll()` returns and `set()` writes.
- **A layout switch changes only `type`**: the Configure view page reassigns `type` on the same config object, so the data object and every key in it carry into the new layout, including keys the new layout never reads.
- **Unknown keys round-trip**: Obsidian saves keys it does not recognize, so one view's data can hold the keys of every layout it has been, core and plugin-provided alike.
- **Core layouts read shared names**: Cards reads `cardSize` (slider 50–800, default 200), `image`, `imageFit` and `imageAspectRatio`. Kanban reads `image`, `imageFit`, `imageAspectRatio`, `columnWidth` (200–500, default 280), `hideEmptyGroups` and `groupOrder`. Table reads `rowHeight` and `columnSize`, and List reads `markers`, `indentProperties` and `separator`. Cards and Kanban treat `imageFit: 'contain'` as contain and any other value as cover; their Cover option stores `''`.

### Implication

- **Never delete a key you do not own**: a view type that cleans its data against an allowlist erases every other layout's settings the moment a view is switched to it. Delete only keys your own plugin wrote.
- **A key named like a core one is shared**: when a custom layout also reads `cardSize` or `imageFit`, the core layout reads the same value back after a switch. Dropping it as default-equal against your own default changes what the core layout shows, since its default differs.

## Bases `config.get()` returns the raw stored value

**Observed**: 2026-09-25, Obsidian 1.14.2 (installer 1.14.2). An earlier note, observed on 1.12.1 (installer 1.11.4), said `get()` fell back to the schema default; 1.14.2 does not.

- **No fallback**: `BasesViewConfig.get(key)` returns the stored value, so a key the view does not store reads `undefined`. `getAll()` returns the live data object, or a fresh `{}` while nothing is stored.
- **`set(key, null)` deletes the key**: any other value, `undefined` included, is stored, and every `set()` then saves the query, so `null` is the only value that removes a key — see "How an open `.base` saves and reloads" above for where the save goes. A patch format that uses `null` for "remove this key" therefore applies through `set()` as is, and a test stand-in for the config matches Obsidian only if its own `set(key, null)` deletes and its `getAll()` returns the live object.
- **Schema defaults live in the settings UI only**: each control in the view settings menu shows the stored value, or the option's `default` when none is stored. A reader that wants the same value for an absent key must apply its own default.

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

**Observed**: 2026-09-25, API 1.13.1 typings; re-run behavior measured in Obsidian 1.14.2.

No `Bases*Option` type — nor the shared `BasesOption` base interface, nor `BasesOptionGroup` — declares an `onChange`; the only per-control hook is `shouldHide?: () => boolean`. A setting that depends on another can therefore only be hidden and ignored when read — never cleared or reset when the other one changes.

- **Re-run trigger**: after every control's own `set(key, value)` call, Obsidian re-invokes `shouldHide()` for every control across all groups in the panel — not just the control that changed.
- **Group auto-hide**: for a `"group"`-type control that isn't itself hidden by its own `shouldHide()`, Obsidian also hides the group when every one of its items is hidden — the group stays visible only while at least one item inside it is.
- **Groups cannot nest**: `BasesAllOptions` is `BasesOptions | BasesOptionGroup<BasesOptions>` — a group's `items` are typed as `BasesOptions[]`, the leaf-option union, never `BasesAllOptions[]`. A group cannot contain another group.

## Bases can build a view it never loads

**Observed**: 2026-12-01, Obsidian 1.15.1 (installer 1.15.0)

A Bases view is a child component of its `QueryController`, and `addChild()` loads a child only while the parent itself is loaded.

- **Built after its leaf closed**: a `.base` file view and an embedded base build their view only once their file read resolves, and do so even when the leaf or embed unloaded during the read — a popout closed while its base is opening, say. The unloaded controller then constructs a view that is never loaded.
- **`unload()` skips a never-loaded component**: `Component.unload()` does nothing on a component that was never loaded, so neither the registered cleanups nor `onunload()` run when the controller later drops the view through `removeChild()` or `clear()`.
- **Subscribe in `onload()`, never the constructor**: anything a Bases view's constructor registers outlives a view built this way, and its handlers keep running against a dead view, whose closed popout's document no longer behaves like a live one (see "A closed popout's `document.fonts.ready` is `undefined`" in `electron-popout-quirks.md`). What `onload()` registers exists only for a loaded view, so it goes when the view unloads.

## A plugin reload leaves its open Bases views running

**Observed**: 2026-09-25, Obsidian 1.14.2 (installer 1.14.2)

`app.plugins.disablePlugin()` followed by `enablePlugin()` does re-evaluate `main.js` — module-level state is new afterwards — but every open Bases view the plugin registered stays in place, still running the previous module's code.

- **Nothing rebuilds a Bases view**: registering a Bases view type, or unregistering it on unload, leaves every open view of it in place. A view is rebuilt only when its config's `type` changes, and a reload changes no type.
- **Ordinary views are rebuilt**: the workspace rebuilds every leaf of a plugin view type registered with `registerView` when that type is registered or unregistered.
- **Diagnostic trap**: a stale open view reads exactly like a reload that never re-read `main.js`. The reload did re-read it; the open view kept the old code.
- **Confirming every view runs the current build**: collect the views reachable from the leaves (see "Finding every controller" in `undocumented-obsidian-apis.md`) and check that they share one constructor — or, where several view classes extend one shared parent class, one parent class: `Object.getPrototypeOf(Object.getPrototypeOf(view)).constructor`. A view left from the previous load carries a different one.

To rebuild the stale views, see "Replacing a view in place" in `undocumented-obsidian-apis.md`.

### What triggers an in-place reload

Obsidian never watches `main.js` itself: of an enabled plugin's files, a change on disk reaches it only for `data.json`. An in-place reload — a disable, then an enable, without restarting the app — comes only from:

- **`installPlugin`**, on install AND update: it disables, then re-enables, a plugin that is loaded.
- **The CLI's `plugin:reload`**.
- **The Restricted mode toggle**.
- **The plugin's own toggle** in the Community plugins settings.
- **Third-party plugins** such as Hot Reload.

When a plugin reloads in place on an iPad, the likely trigger is Hot Reload itself (unconfirmed). It is not desktop-only, it tracks plugin folders that contain `.git`, and on mobile it needs only the vault `raw` event, which fires for whatever iOS's native file watcher reports. When it fires, it shows a `Plugin "<id>" has been reloaded` notice.

### The plugin's stylesheet is missing for part of the reload

During an in-place reload the plugin's stylesheet is absent from the disable until after `onload` resolves:

- **Removed first**: `Component.unload` runs registered cleanups last-registered first, then `onunload()`, and the stylesheet is gone before the cleanups `onload` registered run, and before `onunload()`.
- **Inserted last**: the stylesheet returns only after `onload` resolves.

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

**Observed**: 2026-10-12 (Android) and 2026-10-15 (macOS desktop), Obsidian 1.14.4

`app.fileManager.renameFile(file, newPath)` moves the file partway through the call, as one step of a link update, and the vault's `rename` event fires at that point:

1. **Waits before the move**: the file does not move until the metadata cache has finished indexing, and the wait before the move grows with the number of links in the vault.
2. **Moves the file**: the file moves and the vault fires `rename`, so every `rename` handler runs here.
3. **Rewrites links, then resolves**: links to the file are updated, and only then does the promise resolve.

Measured: the event fired 53–73ms after the call on a Pixel 8a (GrapheneOS) and 111ms after it in a desktop vault; the promise resolved about 4–5ms after the event on both.

- **A `rename` handler runs before the caller continues**: code that awaits `renameFile` and then records the new path, to tell its own renames from the user's, records it too late for its own `rename` handler. Set any such marker before the call.
- **A rename started inside that window resolves before it happens**: while one rename's link update is running, another `renameFile` call joins its batch and resolves at once. Measured on desktop: a `renameFile` called from a `rename` handler resolved 2ms before its own `rename` event, with the file still at its old path.
- **The link prompt holds the promise open**: with "Automatically update internal links" off and links to rewrite, Obsidian asks first, and `renameFile` resolves only after the user answers.

### A move made outside Obsidian is a delete plus a create

**Observed**: 2026-12-13 to 2026-12-14, Obsidian 1.16.1

- **Two events, no rename**: Obsidian reads a file moved or renamed outside it — a shell `mv`, a tool that renames on disk — as a delete of the old path and a create of the new one.
- **Links are not rewritten**: links to the file keep the old path, so `[[Old name]]` stops resolving.
- **Path-keyed data drops the file**: plugin data keyed by path loses the file as it would on a delete, and plugins that act on new files treat it as new (see `templater-quirks.md`).
- **A synced move arrives the same way**: a move made inside Obsidian on one device reaches another device through a file sync service (iCloud Drive, Syncthing) as new files there.
- **Move through `renameFile` to keep links**: `app.fileManager.renameFile(file, newPath)` rewrites links to the file when "Automatically update internal links" is on. The Obsidian CLI's `move` goes through it (see `obsidian-cli-quirks.md`).

### A case-only rename fails on Android shared storage

**Observed**: 2026-10-11 to 2026-10-12, Obsidian 1.14.4, Pixel 8a (GrapheneOS)

- **The filesystem folds case**: Android's shared storage resolves names case-insensitively — `test -e /storage/emulated/0/DOCUMENTS` succeeds with only `Documents` present.
- **The mobile adapter assumes it does not**: before renaming, an adapter throws `Destination file already exists!` when the destination exists. The desktop adapter detects a case-insensitive filesystem and lets a rename that changes only case through; the mobile adapter treats every filesystem as case-sensitive.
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

- **The comment's closer line belongs to its `html` section**: the cache files a multi-line `<!-- … -->` as one `html` section, closer line included, so text after `-->` there is never tag-indexed — while Read view shows it, as plain text.
- **Indexing ignores visibility**: a tag inside `<span hidden>` or `<script>` in a paragraph is indexed although Read view shows none of it. For which lines open an HTML block, see `read-view-inline-html.md`.
- **The cache trails typing**: Obsidian re-indexes a note when its file is modified, which for an open note happens only once the editor's debounced save lands. A tag being typed is absent from `getFileCache()` until then, so code reacting to it at once must read it from the text. For the lag behind a vault write, see "The metadata cache lags the write" above.

## Tooltips have no public hide

**Observed**: 2026-10-15, Obsidian 1.14.4

- **The API can only show one**: `displayTooltip()` and `setTooltip()` are public, and no public call hides the tooltip on screen.
- **Empty content is a no-op**: `displayTooltip(el, '')` returns at once, so it neither hides nor replaces the tooltip on screen.
- **Obsidian's own error tooltips hide on their own**: the Add exclusion dialog behind the Excluded files setting shows its empty-filter error as a `mod-error` tooltip on the input, which disappears 2s later. A plugin showing an error tooltip with `displayTooltip(input, message, { classes: ['mod-error'] })` has no call that takes it down.

## `AbstractInputSuggest` defaults

**Observed**: 2026-10-15, Obsidian 1.14.4

- **`limit` cuts after `getSuggestions()`**: the returned array is sliced to `limit` (100 by default; 0 disables the cut) before rendering, so a row appended last — a "Create …" entry after the matches, say — is the first one cut.
- **The default `selectSuggestion()` only calls back**: it runs the callback passed to `onSelect()` and nothing else. It neither writes the input nor closes the popover; the override or the callback has to call `setValue()` and `close()`.
- **`setValue()` fires no `input` event**: it assigns the input's `value` (a contenteditable's `innerText`) directly, so nothing listening for `input` hears it — the suggester's own refresh included.
