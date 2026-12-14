---
title: Obsidian UI behavior
description: How native Obsidian UI behaves at runtime — Native interface's buttons over the image lightbox and other overlays, Native interface's command palette on iOS, Native interface's menus and ribbon on phones, the image lightbox's drag panning, double-click zoom, touch gestures and swipe navigation, loading and focus, which mouse events count as touch-made, mobile press feedback, safe-area insets and Native interface under mobile emulation, Cards view's failed-cover retry, the 1.16 sidebar drawers, Canvas card classes, link suggester rows, and editor stacking and paint containment.
author: 🤖 Generated with Claude Code
updated: 2026-12-14
---
# Obsidian UI behavior

How some of Obsidian's own UI behaves, observed and measured at runtime. Useful when a plugin replicates one of these surfaces and wants native parity, or needs to predict how native UI reacts next to its own. None of this is public API, and all of it can change without notice. For the history stack a back press steps through, see `undocumented-obsidian-apis.md`.

## Image lightbox

Obsidian's own image viewer, opened by clicking an image in Read view.

### Native interface's buttons over an overlay

**Observed**: 2026-12-13, Obsidian 1.16.1 (installer 1.15.0), Android (Pixel 8a), Native interface on

- **The buttons are native views**: with Native interface on (`has-native-chrome` on the body), the navbar, its + button and the view header's buttons are drawn outside the web page, over it, so no z-index covers them.
- **The lightbox carries `data-covers-native-chrome="true"`**: the lightbox element is a direct child of `body` with that attribute, and while it is open the native buttons hide.
- **Closing adds `is-closing` and keeps the attribute**: on close the lightbox gains `is-closing`, and leaves the page about 225ms later. The native buttons fade back once `is-closing` is added.
- **Any direct body child with the attribute does the same**: a plugin overlay given the attribute hides the native buttons too, even when it is set after the overlay joins the page, and adding `is-closing` brings them back.
- **The `lightbox` class does nothing for this**: an overlay carrying `lightbox` without the attribute leaves every native button showing, and a native button lying over the overlay's own controls takes their taps.

### Mouse drag panning

**Observed**: 2026-09-24, Obsidian 1.14.2 (installer 1.14.2)

- **Zoomed only, from the image only**: a primary-button press on the displayed image starts a pan only while the zoom level is above 1. It first stops any glide still running.
- **A drag with a 5px threshold**: the drag ignores a non-primary pointer, listens on the event's window for `pointermove`, `pointerup`, `pointercancel`, `dragstart`, `drop` and `contextmenu` (and for `keydown`, where Escape cancels, and `keyup`), and starts the drag only once the pointer has moved 5px from where it went down. It never captures the pointer.
- **The first move carries the whole threshold**: once the drag starts, the lightbox adds `is-grabbing` to its document's `body`, and the first applied move covers the full distance traveled since `pointerdown`.
- **Release glides and swallows one click**: on release it starts its momentum glide, and for one task a capture-phase `click` listener on its media container cancels the next `click`. A click on the container anywhere but an image closes the lightbox, and with no pointer capture, the `click` after a drag lands on whatever is under the pointer.

Pointer capture makes the swallow unnecessary for that case: in Chromium, the `click` that follows a captured drag fires on the capture target, not on the element under the pointer at release (measured, Electron 43, trusted CDP input, a drag from the image released over the backdrop).

### Double-click zoom

**Observed**: 2026-09-24, Obsidian 1.14.2 (installer 1.14.2)

- **Touch-made double-clicks are rejected**: a `dblclick` on the displayed image zooms, unless the lightbox opened under 300ms ago or the event counts as touch-made (see "Touch-synthesized mouse events").

### Touch gestures and swipe navigation

**Observed**: 2026-09-25, Obsidian 1.14.2 (installer 1.14.2)

- **Pointer events, touch only**: horizontal swipe navigation, drag-down dismiss, pinch-to-close and double-tap zoom all respond to pointer events whose `pointerType` is `touch`, and not to a mouse or pen. A touch double-tap zooms this way, not through the `dblclick` zoom above, which ignores touch-made events.
- **Arming a swipe**: a swipe starts once the finger has moved more than 20px sideways and more than 2.5 times as far sideways as vertically. While zoomed, it starts only while the drag pulls the image away from an edge it already sits at, within 10px.
- **Committing**: a release steps to the next image when moving faster than 0.4 px/ms — while zoomed, only once the swipe also covers 10% of the width — or once it covers 33% of the width. Anything less springs back over 200ms.
- **The slide**: the outgoing image slides to 50px past the edge, over 300ms from rest and proportionally less the further the release already carried it, never under 80ms. The incoming one slides in from 20% on the other side and fades in over 250ms, both on `cubic-bezier(0.4, 0, 0.22, 1)`.
- **Arrow keys swap instantly, on every platform**: the arrow keys (see "Keyboard and focus" below) step on every platform, and an arrow step skips the slide.

Every image in the set starts downloading at open — see "Loading" below.

### Loading: the lightbox never streams

**Observed**: 2026-09-25, Obsidian 1.14.2 (installer 1.14.2), Electron 43

- **Every image starts loading at open**: opening the lightbox builds one `img` per image in the note, each with `decoding="async"` and its `src` already set.
- **The opening image waits for `load`**: when the lightbox opens from an image on the page, it holds that image, its backdrop and its title bar at opacity 0, and starts its open animation only once the image is complete. A picture still downloading therefore shows nothing there, while the same picture in the note behind paints its rows as they arrive — notes stream, and so do Cards view cards (observed by eye), but the lightbox does not.
- **A step to a downloading image paints nothing either**: an arrow step to a still-streaming picture updated the title and showed an `img` reading `naturalWidth` 2400, `complete` false, opacity 1 and visible, yet nothing painted, while the dimmed note behind showed that picture's rows.

Precondition: the step case was measured only in a desktop popout, where the lightbox's `img` elements, `src` included, belong to the main window's document, so their downloads start there (see `electron-popout-quirks.md`). The main window was not measured.

### Keyboard and focus: no trap

**Observed**: 2026-09-26, Obsidian 1.14.2 (installer 1.14.2), Electron 43 — desktop popout, Read view, trusted CDP key input

- **Tab leaves the lightbox**: it focuses its own container (`tabindex="-1"`) on open. Tab moves focus to the focusable controls behind it — the view header's buttons in the measured case — and further Tabs cycle through those, never returning to the lightbox, which stays open.
- **Rings show under the dim**: nothing traps focus, so the control focused behind the lightbox draws its focus ring under the dimmed backdrop.
- **Its keys work only while focus is inside it**: Escape, `=`/`-`, the arrow keys and Space act only while focus is in the lightbox container, which carries the `keydown` listener. Space closes it on `keyup`, not `keydown`.

## Native interface's command palette

**Observed**: 2026-12-13, Obsidian 1.16.1, iOS 27.2.1 (iPhone), Native interface on

- **Its search field is native**: the palette's input is drawn outside the web page, so while it holds the keyboard `document.activeElement` is `body` and no page element takes focus.
- **A command starts with the keyboard already up**: a command picked from the palette runs while the palette's keyboard is still showing, so whatever the command focuses meets a keyboard owned by native UI, not by the page.
- **Compare like with like**: a command run from the palette and the same action started by a tap inside the page reach the page with different keyboard and focus states, so keyboard behavior measured one way says nothing about the other.

## Native interface on phones

**Observed**: 2026-12-13 to 2026-12-14, Obsidian 1.16.1, Android (Pixel 8a) with Native interface on; tablet emulation on macOS

- **Menus are native**: a `Menu` shows as a native menu and puts no `.menu` element in the page, so CSS aimed at `.menu` and DOM queries for menu items find nothing. Only non-native menus push onto the history stack (see "What pushes onto it" in `undocumented-obsidian-apis.md`).
- **No ribbon**: the ribbon is not shown, so an action offered only as a ribbon icon cannot be reached there; give it a command too. Only on an iOS foldable does the native vertical bar carry the ribbon menu (not measured on one).
- **Tablets keep the ribbon**: a tablet with Native interface on still shows the ribbon (reported on an iPad, not measured). Tablet emulation is no guide to it: under tablet emulation the ribbon was hidden, and emulation cannot produce Native interface (see "Safe-area insets and mobile emulation" below).

## Touch-synthesized mouse events

**Observed**: 2026-09-24, Obsidian 1.14.2 (installer 1.14.2); the `dblclick` shape measured in Electron 43 (Chromium 150) and in Obsidian on iPadOS (version not recorded)

Obsidian treats some mouse events as made by touch: the lightbox's double-click zoom, `aria-label` tooltips and the `mobile-tap` hover marking all ignore them.

- **A `PointerEvent`** counts as touch when its `pointerType` is not `mouse`, or when the mouse has not yet moved twice since the last touch began.
- **Any other `MouseEvent`** counts as touch while a touch is down, for 400ms after the last touch ends, and in the iOS/iPadOS app (`Platform.isIosApp`) for 100ms after any scroll.
- **Only the main window's input counts**: touches, scrolls and mouse moves in a popout do not change how a later event counts.
- **Apple Pencil counts as touch**: WebKit fires `touchstart`/`touchend` for Pencil contact too, with `touchType: 'stylus'`, so a Pencil tap counts as a finger tap does.
- **`dblclick` only ever meets the `MouseEvent` conditions**: in Chromium, and in WebKit for a trackpad double-click on iPadOS (a Mac trackpad through Universal Control), `dblclick` is a plain `MouseEvent` with no `pointerType`. Only the `MouseEvent` conditions above — a touch still down, one that ended under 400ms ago, or a recent scroll in the iOS/iPadOS app — make it count as touch.
- **A double-tap on a `touch-action: none` surface fires no `dblclick` at all**: neither a finger nor a Pencil double-tap produced one on iPadOS, measured on a full-screen `touch-action: none` overlay.

## Mobile press feedback (`mobile-tap`)

**Observed**: 2026-09-24, Obsidian 1.14.2 (installer 1.14.2)

On mobile, and under desktop mobile emulation, Obsidian marks a pressed control with the `mobile-tap` class, and `app.css` styles that class control by control.

- **Target**: a single-finger touch in the main window adds `mobile-tap` to the nearest of the touched element and its ancestors that is a link or button or carries `.tappable`, `.is-clickable`, `.clickable-icon`, `.text-icon-button` or `.suggestion-item` — or, with none, to the touched element itself.
- **Removal**: at once when the finger moves more than 5px or the touch is canceled; otherwise after the lift, once the press has lasted 300ms in all, and never sooner than 10ms after `touchend`.
- **Mouse hover marks it too**: hovering those controls with a pointer that counts as a real mouse adds the class, and leaving removes it — so a trackpad or mouse hover on a tablet dims a control the same way a press does. A Pencil hover arrives as `pointerType: 'pen'`, which counts as touch, so it marks nothing.
- **The icon dim**: `.clickable-icon.mobile-tap svg` takes `--icon-opacity-hover`, which `.is-mobile` sets to `0.65` against `--icon-opacity: 1`.
- **`.tappable` carries no styles of its own**: it only opts an element into `mobile-tap`. Under `body.emulate-mobile`, it and the other tappable selectors get `touch-action: manipulation`.

A plugin control gets native press feedback by matching one of those selectors — `.clickable-icon` on an icon button brings the icon dim with it. See `ios-webkit-quirks.md` for a WebKit layer shift that the opacity change on `a.mobile-tap` triggers.

## Safe-area insets and mobile emulation

**Observed**: 2026-09-24, Obsidian 1.14.2 (installer 1.14.2); the popout inset measured in Electron 43

- **Variables over `env()`**: `app.css` declares `:root { --safe-area-inset-top|bottom|left|right: env(safe-area-inset-*) }`, and native styles read the variables.
- **Mobile emulation fakes a notched phone**: `body.emulate-mobile` overrides them to 59px top, 34px bottom and 0 on both sides, so desktop emulation exercises safe-area layout without a device. `env(safe-area-inset-*)` itself still computes 0px on every side, so CSS that reads `env()` directly sees no insets under emulation (observed 2026-12-14, Obsidian 1.16.1). `app.emulateMobile(true)` sets a local storage flag and reloads the window; `app.emulateMobile(false)` clears it and reloads.
- **Emulation on macOS reports iOS**: under emulation, `Platform.isMobile` is true, `Platform.isDesktop` and `Platform.hasPhysicalKeyboard` are false, and `Platform.isIosApp` takes the value of `Platform.isMacOS` — so on a Mac, code gated on `isIosApp` runs.
- **Nothing zeroes them in popouts**: a popout body carrying `emulate-mobile` computes `--safe-area-inset-top` as 59px. Obsidian sets all four to `0` inline only on the body of a Markdown editor it hosts in an `iframe`.
- **No Native interface under emulation**: emulation cannot produce Native interface — the body never carries `has-native-chrome` — so layout under Native interface needs a device (observed 2026-12-14, Obsidian 1.16.1).

See `android-chromium-quirks.md` for Android, where `env()` resolves to `0px`.

## Cards view: a failed cover retries only through item recycling

**Observed**: 2026-09-26, Obsidian 1.14.2 (installer 1.14.2); the CSS behavior measured in Electron 43

Bases' Cards view has no retry for a cover that failed to load. It retries only as a side effect of how it reuses card elements:

- **Visible cards keep their element**: when the visible range updates, a card that stays visible keeps the DOM element it already had.
- **Entering cards may take a reused element**: a card scrolling into view can be drawn into an element that last showed another card, or into a new one.
- **The cover is written only when it changes**: an element's cover `background-image` is rewritten only when the value differs from the one it last showed.
- **Chromium does not refetch on a same-value write**: re-setting a failed `background-image` to the same value fetches nothing, while going through `none` or another URL first fetches it again (see `image-loading-quirks.md`).

So a card that scrolls out and back, and lands in an element that last showed another card, retries its picture. A card that stays on screen, or lands back in its own element, keeps the failure.

## Sidebar drawers (Obsidian 1.16)

**Observed**: 2026-12-14, Obsidian 1.16.1, under tablet emulation

- **A new wrapper around the tab switcher**: the switcher sits in a new `.workspace-drawer-tab-bar`, so `.workspace-drawer-active-tab-container > .workspace-drawer-tab-options` matches nothing.
- **Core views show no nav buttons**: core sidebar views moved their actions to a "…" button beside the switcher, so `.nav-buttons-container` rules reach only plugin views.
- **Modal and sidebar backgrounds match**: on mobile, `--modal-background` equals `--mobile-sidebar-background`.

## Canvas cards

**Observed**: 2026-12-14, Obsidian 1.16.1

A file card's content carries `.canvas-node-content.markdown-embed.is-loaded`. A text card never gets `is-loaded`.

## Link suggester rows

**Observed**: 2026-12-14, Obsidian 1.16.1

A row for an unresolved link renders identically to a row for a file at the vault root: no note, flair or attribute sets one apart, so CSS cannot tell them apart.

## Editor stacking and paint containment

**Observed**: 2026-12-14, Obsidian 1.16.1, Electron 43.8.4

- **`.cm-scroller` is the lines' stacking context**: it carries `z-index: 0`, so editor lines stack within it, and the secondary-selection layer sits at `z-index: -2`. For a `z-index` on `.cm-line` itself, see "`z-index: 0` on `.cm-line` breaks CM6 click-to-position" in `electron-css-quirks.md`.
- **Non-editable lines clip their children**: a non-editable `.cm-line`, such as a horizontal rule's line, carries `contain: paint`, which clips children that overflow it. An `hr` with a 2px border inside a 1px-tall line box paints 1px, though its computed style reports 2px.
