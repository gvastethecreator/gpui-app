# Rendering And Performance

Read when a frame is slow, the app uses CPU while idle, a view rebuilds too often, or before adding a cached view, deferred layer or per-frame work.

## Frame model

1. Something makes the window dirty: `cx.notify()` on an entity that a view rendered, `window.refresh()`, an input event that changes state, a frame request. Nothing dirty means no frame.
2. On the frame, GPUI renders views into an element tree, then runs layout (Taffy), prepaint (bounds, hitboxes, scroll, element state) and paint (scene primitives), and presents the scene.

Which views render on that frame depends on the flavor (see [flavors-and-upgrades.md](flavors-and-upgrades.md)):

- **Upstream GPUI**: the window renders from the root. Every view's `render` runs again, except views embedded with `.cached(style)` whose entity was not notified. A notify marks the view and all its ancestors dirty, so ancestors on the path from the root to a notified view never reuse their cache.
- **Retained-mode forks** (for example `gpui-fast`, see its [retained-mode notes](https://github.com/longbridge/gpui-fast/blob/main/docs/retained-mode.md)): unchanged views, layout and text from the previous frame are reused automatically; dirty views and their ancestors are rebuilt and spliced in. In `gpui-fast` a view is reused only if nobody notified it, nothing it read changed while the window drew, no deferred element sits outside the dirty part, and each dirty view below has its own layout. Its contract: state kept outside entities, globals and lists needs an explicit `cx.notify()`, because reuse follows tracked reads.

Consequences for both:

- `cx.notify()` is the unit of cost. Each one makes a frame happen and breaks reuse along the path to the root.
- Keep the path from the root to frequently notified views thin, and make heavy siblings cacheable (upstream: wrap them in `.cached()`).
- A notify on a shared model observed by N views re-renders all N. Observers must compare what they show before notifying.
- The rebuild usually costs far more than the widget's own work: one small visual that rebuilt its window 30 times a second paid about 14 ms per frame for 0.07-0.65 ms of its own drawing.

## Invalidation scope

Measured on one large app, these changes moved frames from 25-30 ms to 8-18 ms on row hover, 28.7 to 17.2 ms mean on a 50k-row scroll, and paused CPU from 28 % to 2.5 %:

- Never notify the root or a widely observed model for frequent events (hover, wheel, playback ticks, progress); notify only the smallest entity that shows the change.
- Setters report whether anything changed; notify only then, and compare only displayed values. A continuous `f64` inside a `PartialEq` presentation struct changes every tick; compare the displayed precision (`floor()`, rounded pixels).
- Give fast-changing state (meters, clocks, toasts, spinners, status summaries) its own small entity instead of a field in a big model that heavy panels observe. A toast fade drawn by the root ran at 35 fps and 11.5 ms per frame; in its own view, 60 fps at 3.9 ms.
- Never write entity state during render, prepaint or paint. An `update` of the owner from a child's render, widths written from prepaint callbacks, and library text inputs that write caret, IME or layout state on every paint all make their host dirty every frame. Compare before writing, keep measurements in an `Rc<RefCell<_>>` outside entities, and host each input in its own small view.
- Use revision counters, not hashes or walks of large collections, in observers and render.
- When a subscription callback mutates state, notify every entity that renders that state, not only the emitter. Code that works only because an uncached parent re-renders breaks as soon as caching arrives.
- From a background result, notify only the view that asked (`cx.notify(entity_id)`), not the owner of a whole panel.
- Writing a `Global` invalidates every view that read it; compare before `set_global` / `global_mut`, especially for values recomputed in render (breakpoints, measured widths).
- Wheel handlers on elements that cannot scroll must not notify; bubbled wheel steps otherwise dirty the root on every step.
- Never `cx.new` inside per-render builder closures (tooltip builders, popover content). Create the entity lazily once and reuse it: one tooltip builder created 102 entities in 250 frames, and 1 after the fix. Use a library's lazy content builder for popovers, so closed popovers do not build their contents.

## Full refreshes

- `window.refresh()` (and `cx.refresh_windows()`) marks the whole window dirty and bypasses every view cache for that frame. Use it for global changes (theme, locale, rem size); for a local change, notify the owning view.
- GPUI itself calls `refresh()` on some events, depending on version: focus and blur, window activation, bounds changes (in some versions also a pure window move), active drags on every mouse move, keyboard/mouse modality switches. Each rebuilds every view.
  - Focus changes already repaint: do not add focus or blur subscriptions only to repaint.
  - During drags, keep per-move drop-target state cheap and local (the insertion point in the list view), apply a reorder on screen in the same frame, and persist in the background.
  - When focus changes or window drags feel heavy, check the locked source for these calls before optimizing views; replacing them with targeted notifies is a framework patch.

## View caching

- `entity.cached(style)` / `AnyView::cached(style)` reuses the view's previous subtree until that entity (or a descendant) is notified, or bounds, content mask, text style, rem size or opacity change. A cached view is laid out from `style`, not measured from content: give it a definite size.
- Good candidates: stable sibling regions with a known size (toolbars, transport controls, metadata panes, sidebars, a large table that changes rarely). Zed caches at panel and pane level. One 50k-row table cache was reused on 47 of 47 frames while other parts animated.
- Caching an ancestor of an animated or frequently notified child gains nothing: the notify path dirties it on every frame anyway, and the work only moves into prepaint. Fix the notify path first.
- Leave uncached: natural-height content (wrapping it in `size_full` to make it cacheable changes the layout), views containing continuous animation (each frame re-lays out the cached root), and views that open menus or popovers from inside (their deferred children may not draw).
- Anything that depends on live hover or focus but is not notified (hover-revealed scrollbars) shows stale on cached replay; paint it outside the cached view or notify on the change.
- Add a cache only after measuring which work it removes, and revert it if paired runs show no gain. Several plausible caches (row-color memos, intrinsic-height caches, caching a whole root child) measured no gain.

## Deferred layers

- `deferred(..)` children paint after the whole tree. Mount them only while they show something. In retained-mode forks a permanently mounted deferred element blocks reuse of its ancestor view, so every animation frame rebuilds the window: an always-mounted empty notification layer doubled draw p50 (2.1 to 4.5 ms), and splitter corner handles present whenever the pointer was on a splitter cost 5.3 instead of 1.8 ms per frame.
- Interactive affordances drawn as deferred layers (resize handles, corner grips, drag ghosts) should exist only while the pointer is near or the drag is active.

## Idle cost

- An idle window should draw zero frames. GPUI draws nothing when nothing is dirty, so idle CPU comes from the app. Count frames and UI-thread wakeups over a few seconds with nothing moving, before and after each change; a wakeup that draws nothing still costs.
- Common loops: a timer that notifies on every tick without a change; a periodic poll that calls `update` on tables or models even when no generation counter changed (use `read`, compare, return early; slow the poll while paused); event subscribers that notify without comparing what they display; media or loop timers that keep ticking while paused; a child that writes parent state during render; `use_keyed_state` holding a self-animating child; a spinner left mounted in a hidden or closed surface; an exit animation that keeps requesting frames; a paused visual that never settles (one kept drawing about 48 fps).
- Pause per-frame work when the window is minimized or hidden (`window.is_visible()`, `cx.observe_window_visibility`), when the content is scrolled out of its clip, and when a modal covers it.
- Idle cost also lives outside the UI thread: a worker that polls with short sleeps (2 ms) burned about 28 million cycles a second while paused; parking it on a condition or channel brought that to zero. Some paused states still need ticks (a prepared next item, a background deck), so gate on "work pending", not only on "paused".
- A saturated UI thread also loses input timing: missed double-clicks were traced to it.

## Heavy content

- Cache derived per-frame data keyed by its inputs (width, data identity) and reuse buffers. Recomputing an overview's bars from all bins cost 562 µs per instance per frame (11 % of a 21 ms frame).
- Many primitives (thousands of bars, cells, points): batch them into one `PathBuilder` per color and paint once, or rasterize them into a `RenderImage` that is kept until its inputs change. Free replaced images with `window.drop_image(..)`; when the replacement happens inside an entity update, do it in `cx.defer` so the window is reachable.
- Scrolling raster content: cache device-pixel tiles rather than redrawing the whole surface.
- Streaming images (video, spectrograms): keep a ring of small images, upload only new ones, and drop evicted ones. The image atlas holds immutable CPU images, so a full 720p frame costs about 1.3-2.4 ms of UI thread per frame. External GPU renderers have no zero-copy surface on every platform; a native child window is cheaper but draws over GPUI popups and ignores clipping.
- Per-frame GPU readback into a `RenderImage`: cap the resolution and double-buffer the readback (one frame of delay halved one renderer's frame cost, 25.5 to 13.2 ms).
- Spread bursts of GPU uploads across frames: generating 45 thumbnails back to back pushed the worst frame from 15.5 to 193 ms; spacing them 20 ms apart kept it at 19.7 ms.
- Build per-row extras (accessibility labels, formatted ids) only when consumed: when accessibility is active, not for every visible row on every render.
- Text shaping and wrapping are costly; see [layout-and-elements.md](layout-and-elements.md).
- Blur, backdrop and mask effects need offscreen surfaces and can disable partial redraw; measure before and after adding one.

## Foreground thread

- Prepare heavy models (sort and filter of 50k rows, database reads, saves) in a background task and swap in an immutable `Arc` snapshot. A UI-thread refresh went from 56.6 ms median to 1.44 ms; one 28-32 ms foreground callback inside a paint interval stalled every animation.
- Bulk operations (pasting thousands of items, importing a folder) yield in small quotas so input and frames keep flowing. Drain a burst of external results inside one update and notify once.
- Opening a window, or anything that re-enters the entity being updated, belongs in `cx.defer` / `window.defer`.
- Native platform calls that resize or move the window can re-enter GPUI synchronously; run them on the foreground executor after the current borrow ends.

## Measuring

Measure before and after each change, in an optimized build, on the same content, size and scale. Unoptimized code distorts everything: an FFT in an `opt-level = 0` crate took 10-17 ms per frame against 0.55 ms optimized. See [testing-and-proof.md](testing-and-proof.md) for render counters, frame timing and their limits.
