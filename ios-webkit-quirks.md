---
title: iOS WebKit quirks
description: Platform-specific bugs in iOS WebKit (WKWebView) affecting content-visibility, IntersectionObserver, CSS scroll-state(), a -webkit-line-clamp stray ellipsis beside a float, compositor layer shifts, touch hit-testing, long-press image drag, click synthesis, and the restyle cost of untyped :has() arguments on every DOM insert and how batching inserts limits it — plus hover media queries on iPad and the native requestUrl transport.
author: 🤖 Generated with Claude Code
updated: 2026-12-14
---
# iOS WebKit quirks

## content-visibility: hidden + IntersectionObserver loop

Toggling `content-visibility: hidden` via IntersectionObserver causes an infinite reflow loop on iOS WebKit (WKWebView). The cycle: IO callback toggles class → geometry changes → IO re-fires → class toggles back → repeat. Flickering is persistent and never stops, even after all user interaction ceases.

**Root cause**: iOS WebKit re-evaluates IntersectionObserver entries when `content-visibility: hidden` changes an observed element's geometry. Chromium does not.

**Fix**: Use `content-visibility: auto` (browser-managed) on mobile instead of IO-driven toggling. Guarded via `Platform.isMobile` at the call site.

**Observed**: 2026-02-11, iOS.

## content-visibility: auto + masonry measurement

`content-visibility: auto` causes iOS WebKit to return the `contain-intrinsic-height` fallback (e.g., 300px) from `offsetHeight` for off-screen cards, even after an initial accurate measurement. This breaks masonry layout — positions are calculated from wrong heights, producing large gaps between cards. Chromium returns accurate heights regardless.

**Root cause**: iOS WebKit reports intrinsic fallback height for off-screen elements with `content-visibility: auto` when read via `offsetHeight`/`getBoundingClientRect()`. A ResizeObserver feedback loop compounds the issue — height changes from `auto` kicking in trigger re-measurement with wrong values.

**Fix**: Add a `.measuring` class (which forces `content-visibility: visible !important`) around height reads in both the full layout and incremental (infinite scroll) layout paths.

**Observed**: 2026-02-11, iOS.

## CSS scroll-state() container queries

`CSS.supports('container-type', 'scroll-state')` returns `false` on iOS WebKit (tested 2026-02-11, Obsidian early access via TestFlight). The `@container scroll-state(stuck: top)` rule is silently ignored — progressive enhancement, no errors.

## `-webkit-line-clamp` keeps a stray ellipsis beside a float

**Observed**: 2026-11-30, macOS system WebKit 22625.2.8.11.9 (Safari 27.2), in an offscreen WKWebView. iOS and iPadOS run the same engine but were not measured.

**Setup**: a legacy clamp container (`display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: N`) whose block child holds text with a float at its start, and the float holds a line of its own — an inline glyph, a text run, an inline-block, or a flex container whose `::before` draws a label.

**Symptom**: text that exactly fills N lines still ends in `…`. Chromium shows none. At `N = 1` the float's own line can also become the clamped one: a second `…` inside the float, or the text block cut short (measured 17.25px tall for 19.5px).

**Root cause**: the legacy clamp (`RenderDeprecatedFlexibleBox::applyLineClamp`) paints the `…` on line N provisionally, then looks up the block holding the last formatted line (`blockContainerForLastFormattedLine`) and lays it out again with a limit one past its line count, to take the `…` back off text that fits. The lookup walks render children from the last, recursing into each `RenderBlock` child before testing that child's own lines, so it descends into the float, or any nested block with lines, and returns that block instead of the text's. The take-back runs on the wrong block and the provisional `…` stays.

**Fix**: leave the lookup nothing to take inside the float.

- **A glyph**: make the svg or img inside the float `display: block`, so the float holds no line.
- **Text in the float**: make the float `display: table`. Its children are table sections, which are not block containers, so the walk stops at the table. Inert in Chromium.
- **A one-line clamp of its own** on the text inside the table (`display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 1; overflow: hidden`), so its line stays out of the outer clamp's budget.
- **A width cap needs wrappable text**: a table never shrinks below its content's minimum width, so a `max-inline-size` on the table holds only when the text inside can wrap (`white-space: normal; word-break: break-all`). The inner clamp then draws the `…` at the cap, in place of `nowrap` and `text-overflow`.
- **Centering without flex**: a flex container that centered a pseudo-element label becomes the table, so center with `padding-block-start: calc((1lh - <label height>) / 2)` instead of `align-items`. A border on the label adds to its height and needs a matching negative `margin-block-start`.

**Not fixed**: at `N = 1`, WebKit drops the genuine `…` on some over-long texts beside a float (13 of 42 measured), with or without the fix. Chromium keeps it.

**WebKit `main`**: the lookup (`LegacyLineClampUpdater`) reads an inline container's own line boxes first and no longer descends into its floats. No Safari release carrying it has been tested.

## Opacity on `<a>` inside absolute-positioned elements

Changing `opacity` on an `<a>` element inside a `position: absolute` container causes iOS WKWebView to momentarily shift the container horizontally before snapping back. The shift is visible to users but undetectable by JavaScript (`getBoundingClientRect()` reports no change) — it occurs at the compositor layer.

**Trigger**: Obsidian's `a.mobile-tap { opacity: 0.5 }` rule (applied on touchstart, removed on touchend) on title links inside absolutely positioned items.

**Fix**: Override with `.item-title a.mobile-tap { opacity: 1; filter: opacity(0.5); }` — `filter: opacity()` is visually identical but uses a different compositor pipeline that doesn't trigger the shift. Do NOT add `transition: filter` — animating the filter also triggers the same compositor shift.

**Observed**: 2026-02-21, iOS.

## iOS text selection loupe blocks custom long-press interactions

iOS's native text selection loupe (magnifier) is driven by `UILongPressGestureRecognizer` at the UIKit layer — it operates BEFORE web events reach JavaScript. Any custom long-press interaction (hold-to-drag, long-press menus) on or near text content will trigger the loupe after ~300ms.

**What does NOT work**:
1. `selectstart` `preventDefault()` — the event never fires on iOS for touch selections.
2. `user-select: none` on parent containers — iOS checks the element directly under the finger, ignoring parent rules.
3. `getSelection().removeAllRanges()` on pointermove — loupe is already shown by the time JS runs.
4. `pointermove` `preventDefault()` in capture phase — pointer events are too late in the event chain.
5. Full-screen overlay with `pointer-events: auto` — blocks all input.
6. Overlay with `pointer-events: none` — iOS ignores it.

**Fix**: `touchmove` `preventDefault()` in **capture phase** during the interaction. Touch events operate closer to UIKit's native gesture recognizer layer than pointer events — this is the only mechanism that reaches the native layer to block the loupe.

```js
const blockTouchMove = (ev) => ev.preventDefault();
document.addEventListener('touchmove', blockTouchMove, {
  passive: false,
  capture: true,
});
// Remove on interaction end
```

**Observed**: 2026-03-09, iPadOS 18.

## Long-press image drag retargets on `draggable="false"` rather than cancelling

WebKit's long-press-to-drag affordance on `<img>` is a separate mechanism from HTML5 drag-and-drop, and it answers to none of the properties that switch the desktop path off. `draggable="false"` is the one that does reach it — as a redirect, not an off switch.

| Property | Governs | Effect on long press |
|---|---|---|
| `draggable="false"` on the image | The desktop HTML5 DnD path | **Retargets** — the drag moves to the nearest draggable ancestor |
| `-webkit-user-drag: none` | The same desktop path, via CSS | None observed |
| `touch-action` on the image | That element's own default touch behaviour | None — neither `pan-y` nor `none` stopped `dragstart` |
| `touch-action: none` on a container | Default touch behaviour over the container's own box | The only case the suppression was ever demonstrated for, and it does not reach descendants |

**`draggable="false"` retargets, it does not cancel.** WebKit drops the image as the drag source and hands the press to the nearest draggable ancestor, which then lifts with its own payload. An image inside a draggable card therefore drags the card, and that retargeting is the fix for an image that would otherwise lift bare, with nothing attached.

**`touch-action` is not inherited.** A rule on a container never lands on the image the finger is actually pressing, so every container-level `touch-action` written to suppress this missed the pressed element. The container demonstration below is therefore not evidence about the image.

**`setDragImage()` is accepted but ignored.** On a WebKit system-initiated drag, calling it on the event's `dataTransfer` neither throws nor changes anything — the preview stays WebKit's own snapshot of the pressed element. A custom drag ghost has to come from somewhere else.

**Symptom when nothing opts out**: a long press starts a system drag and fires the drag-lift haptic, then aborts with no payload if the element has no draggable data. The user feels a vibration for a drag that never happens.

**Fix**: set `draggable="false"` on the image and give the ancestor that should be dragged the payload you want lifted. `touch-action` on the image is not a substitute — measured at both `pan-y` and `none`, neither stopped `dragstart`. Obsidian's own image lightbox sets `touch-action: none` on its media container *and* `draggable="false"` at element creation; only the second of those reaches the image.

**Diagnostic trap**: an ancestor's `touch-action` reads like coverage and is not. Because the property does not inherit, a grep that finds `touch-action: none` on the container and stops there reports an opt-out the image never receives. Check the rule that actually matches the pressed element.

**Scope carefully.** `touch-action: none` disables *all* default touch behaviour over the box it applies to, including any long-press drag you actually want. Where a long press is a real affordance — dragging an image out into a document, for instance — the opt-out must be scoped to the modes that do not offer it.

**Observed**: 2026-08-10, corrected 2026-08-28 on iOS. The original reading — `draggable` inert, `touch-action` the only property that reaches the affordance — was inferred from the host app's own suppression rather than measured. The corrections above are measured.

## WKWebView compositor touch routing bypasses main-thread hit-test

WKWebView's compositor/scrolling thread maintains its own hit-test tree for touch routing that is **disconnected** from the main thread's hit-test tree (used by `elementFromPoint()` and synthesized clicks). A `position: fixed` element can pass `elementFromPoint()` checks on the main thread while the compositor routes the actual touch to a different element underneath.

**Example**: `elementFromPoint(200, 20)` returns `.view-header-title` (inside a fixed header), but the actual `touchstart` event lands on `.layout-container` (scroll content below). The compositor's stale hit-test tree doesn't reflect recent `classList` or style changes on fixed elements.

**Implications**:
- **`elementFromPoint()` is unreliable** for verifying touch reachability on iOS — it tests the main-thread tree, not the compositor tree.
- **`classList` changes on `position: fixed` elements** (e.g., adding a class that changes `pointer-events`, `transform`, `opacity`) do NOT synchronously update the compositor hit-test regions. Neither `offsetHeight` flush nor `elementFromPoint()` reliably forces a compositor hit-test tree rebuild.
- **Inline style changes** (`element.style.pointerEvents = 'auto'`) are more reliable than class-based changes for affecting compositor touch routing, though not guaranteed.

**Workaround**: Control touch interception via structural properties (e.g., `min-height` to expand/collapse the layout box) rather than `pointer-events` class toggles. The compositor respects layout geometry more reliably than style-only changes.

**Observed**: 2026-04-02, iOS 26.4.

## WKWebView ignores `preventDefault()` on touchstart for click synthesis

Calling `preventDefault()` on a non-passive `touchstart` listener (even with `capture: true`) does **NOT** prevent WKWebView from synthesizing a compatibility click event. This contradicts the spec and Chromium behavior, where `preventDefault()` on `touchstart` suppresses the entire click sequence.

**Trigger**: Touch a `position: fixed` element → a JS handler changes layout (showing hidden toolbars, say) → WKWebView synthesizes a click ~300ms later on the original touch target (now potentially repositioned or behind other content).

**Workaround**: Use `preventDefault()` on `touchend` (not `touchstart`) via a non-passive listener — this reliably suppresses click synthesis on WKWebView. Alternatively, register a one-shot capture click listener that calls `stopPropagation()` + `preventDefault()` to eat the synthesized click.

**Observed**: 2026-04-02, iOS 26.4.

## iPadOS CSS cursor property

iPadOS does not support the CSS `cursor` property (except `text`). Apple locks cursor appearance at the system level — no web API workaround exists. Custom cursors (e.g., `cursor: col-resize` on drag handles) have no effect.

**Observed**: 2026-03-09, iPadOS 18.

## An iPad with a hover-capable input matches `any-hover`

**Observed**: 2026-09-25, iPadOS, version not recorded — an iPad Air M3, in Obsidian

| Media query | iPad with a hover-capable input |
|---|---|
| `(any-hover: hover)` | Matches |
| `(any-pointer: fine)` | Matches |
| `(hover: hover)` | No match |
| `(pointer: fine)` | No match |
| `(pointer: coarse)` | Matches |

The probe does not say which input made the `any-*` queries match — a hovering Apple Pencil or a trackpad — so the claim that either one makes `any-hover` match on iPadOS is confirmed for at least one of the two. An iPhone matches none of the hover or fine queries.

- **`any-hover` does not rule out touch**: a rule or check that gates touch behavior on `any-hover` also governs finger input on such an iPad. A script check that reads the same two `any-*` queries through `matchMedia()` is true there too.
- **Name touch states in every hover lock**: when an `@media (any-hover: hover)` block locks behavior behind a desktop hover state, a state the touch tap path sets must also be named inside it, or the behavior stays locked on such an iPad.

See `obsidian-ui-behavior.md` for how Obsidian's own press feedback treats a trackpad hover and a Pencil hover on a tablet.

## `requestUrl` is a native call on iOS, not WKWebView networking

**Observed**: 2026-09-25, iOS, version not recorded; Obsidian 1.14.2

On iOS, Obsidian's `requestUrl` is a native call through Capacitor's `App` plugin, not a WKWebView fetch.

- **Outside the page's cache and tools**: it neither shares the page's HTTP cache nor appears in the Web Inspector network panel.
- **Several full-size copies per response**: the body crosses the native bridge as base64 text and is decoded back into bytes in the page, so an image passes through several full-size copies in the JS heap before the caller can even build a `Blob` from it.
- **Failure messages**: `Request failed. The request timed out.` after about 60s, and `Request failed. The network connection was lost.`
- **No patching from the console**: a Capacitor plugin object is a Proxy whose get trap returns a fresh wrapper on every read, so its methods cannot be monkey-patched from the console. Timing iOS requests needs instrumentation built into the plugin itself.

On desktop, `requestUrl` is an IPC call to Electron's main process instead — see `undocumented-obsidian-apis.md`.

### Telling a memory kill from a crash

A memory kill leaves a `JetsamEvent-…ips` file under Settings → Privacy & Security → Analytics & Improvements → Analytics Data, naming the killed process. A genuine crash leaves a report named after the app instead.

## Regular expressions: lookbehind and long repetitions leave the JIT

**Observed**: 2026-12-12, JavaScriptCore of macOS 27.2 (`jsc`, the engine WKWebView runs)

A pattern that runs on every value a view draws must stay in JavaScriptCore's compiled regex code, or it slows down and starts failing on long input where V8 keeps working.

- **Lookbehind is never compiled**: a pattern holding `(?<=…)` or `(?<!…)` runs in the interpreter. `jsc --dumpCompiledRegExpPatterns=true` prints `Can't JIT this regular expression` for it. Measured on a link-scanning pattern: about ten times slower on ordinary text, and matches dropped once a run of about 4,000 backslashes reached the lookbehind. Lookbehind also needs iOS 16.4 or later at all (see `obsidian-review-scanner.md`).
- **Unbounded repetition falls back on long input**: a `(?:…)*` group that consumes text one chunk per iteration leaves compiled code at about 12,000 iterations and loses every match at about 460,000. V8 throws `Maximum call stack size exceeded` at about 3.4 million. Bound the group (`{0,256}`) and let the outer `exec` loop resume where it stopped, which keeps the scan linear and the same in both engines.
- **Check it with `jsc`**: `/System/Library/Frameworks/JavaScriptCore.framework/Versions/A/Helpers/jsc --dumpCompiledRegExpPatterns=true script.js` shows, per pattern, whether it compiled. Time the same pattern in Node as the V8 control.

## A `:has()` with an untyped argument restyles the whole document on every insert

**Observed**: 2026-12-14, iOS 27.2 (Simulator) and iOS 27 (iPhone), Obsidian 1.16.1; the Chromium control on Android (Obsidian's WebView, Chromium 159)

A `:has()` whose argument gives WebKit no tag or class to filter on — `:has(> :not(img, br))`, or an argument built on `:not(:not(img) ~ *)` — makes WebKit test every inserted element against it, wherever in the document it is inserted. When such a `:has()` sits in a sibling relation off the rule's subject, WebKit re-checks the whole document on every DOM insert or remove anywhere.

- **Cost per inserted element**: about 0.7 ms while nothing the rule matches is displayed, and 16–17 ms while matching content is displayed anywhere in the document — in a split view beside the one being edited, say. A lazy image loading into a matched element cost 37–67 ms.
- **Narrowing the scope does not help**: an ancestor `:where()` prefix, `@scope`, or a `:where()` before each `:has(` left the per-insert cost unchanged (`@scope` about 8% slower). The scope only narrows which elements match during the re-check.
- **Typing the argument can make it worse**: replacing the universal sibling argument with a typed one (`~ img`), limiting `~ *` to one tag, or splitting `:is(a, b)` into separate typed `:has()` arguments raised inserts of ordinary content blocks to over 100 ms. Typing a child argument with a `:where(p) >` prefix on its `:only-child` and `:nth-child(… of …)` options did help: an element insert went from 1.44 to 0.34 ms. Measure each change.
- **Nesting under a `:has()` parent**: a nested rule with `&` after a combinator (`.a:has(.b) + & > p`), under a parent selector that contains `:has()`, expands `&` to an `:is()` of the whole parent selector, which WebKit re-checks on every DOM insert or remove: about 8 ms per insert and remove, against about 1.3 ms for the same rule written out at top level.
- **The fix is render-time classes**: classes the code sets when it renders, in place of `:has()` tests on content, removed the cost. A block insert went from about 21 ms to 0.46 ms, a lazy image load from about 67 ms to 0.06 ms, and element inserts returned to baseline.
- **Code can pay it once per batch**: the style resolve forced after inserting elements into the page costs a fixed amount per resolve under such a stylesheet, about 1.5 ms on the iPhone, whatever the number of elements inserted: about 0.75 ms each for two, 0.375 ms each for four, 0.2 ms each for eight. Code that inserts several elements and then reads their layout should insert them all, read them all, then write, rather than insert and read one element at a time. Doing so halved a card mount, from 4.4 to 2.2 ms per card.
- **Precondition: measure in Mobile Safari, flush after each toggle**: Safari's automation copy, the one WebDriver drives, inflates every insertion into the page, to about 17 ms with no stylesheets loaded, so measure in Mobile Safari in the Simulator or on the device. After toggling a sheet's `disabled`, force a style flush before timing, or the old rule set is measured. Time style apart from layout with `getComputedStyle(el).color`, which resolves every element waiting for style, before `offsetHeight`. `performance.now()` has 1 ms resolution on iOS, so average 100 or more samples.
- **Chromium does not pay it**: on Android the same stylesheets cost nothing measurable on element inserts, and the typing changes above measured 1–3% slower there, within noise.
- **Precondition: one variant per page load**: benchmark each variant on a freshly loaded page. Running the slow stylesheet in a page inflated every variant measured after it in that page — cause unconfirmed, likely sticky `:has()` invalidation flags left on ancestors — so an A/B comparison must reload between variants.

See `obsidian-review-scanner.md` for the lint that flags every `:has()`.
