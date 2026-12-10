# Layout And Elements

Read when building element trees, custom drawing, hit testing, text, images, SVG, popups or theme values.

## Div and flex layout

- `div()` maps to a Taffy flexbox node; styling methods mirror Tailwind (`flex`, `flex_col`, `gap_2`, `p_4`, `size_full`, `flex_1`, `min_w_0`, `overflow_hidden`). Lengths: `px(..)` is logical pixels, `rems(..)` scales with the window's rem size. Physical pixels = logical × `window.scale_factor()`.
- In a flex column, give the body below a header `flex_1()` (plus `min_h_0()` when it scrolls), not `h_full()`. Full height plus a header overflows by the header's height and cuts off the last line.
- Text that should ellipsize needs a width bound on every ancestor up to the constraining one: `min_w_0()` on flex children, `overflow_hidden()`, `text_ellipsis()` / `truncate()`. Wrappers that grow to content defeat it.
- Forward explicit size and min/max constraints to a component's outer root. A control that sizes an inner node can take the whole parent and give siblings zero size.
- Component size presets on inner elements can override the caller's text size, line height, icon size and gap. Check that explicit caller styles reach the content.
- Negative margins inside a scroll container can count as overflow and produce a spurious scrollbar. Scroll extent must come from real layout overflow, not from the union of child bounds.
- A conditional scrollbar gutter (reserve space only when scrolling) can loop: the gutter shrinks content, which removes the overflow, which removes the gutter. Resolve it once per layout pass, or reserve the gutter permanently.
- Container-size-dependent layouts must not let the container's size depend on its own content, or layout oscillates between frames.
- There is no fit-content size: children of a column stretch across it. Use `self_start()` (or an explicit width) for a child that should hug its content.
- `canvas` has no intrinsic size. Inside flex layouts give it an explicit height (`h_full()`, `size_full()`, a fixed height), or it lays out at zero height and draws nothing.
- Taffy measure callbacks cannot re-enter layout. Size-from-content tricks that remember last frame's height show one stale frame per change; prefer layouts that resolve in one pass.

## Popups and layering

- `deferred(child)` keeps the child's layout in place but paints it after all ancestors, on top. Use it for menus, popovers, tooltips and drag previews. `.with_priority(n)` orders deferred siblings.
- Deferred content paints outside its parent's layer: a parent's opacity, mask, clip or capture does not apply to it.
- Mount deferred and overlay layers only while they have content. An always-mounted deferred layer at the root can stop cached-view reuse and make the root rebuild every frame (see [rendering-and-performance.md](rendering-and-performance.md)).
- Measure a floating popup as its own layout root (or deferred), not as an absolute child inside a scroll container, or opening it shifts the content behind it.
- Give a popup one bounded scroll surface sized from the space beside its anchor, measured after the trigger has published its bounds in prepaint.
- A closed popup must drop its hitboxes, focus traps and accessibility nodes, even while an exit animation still draws it.
- Painted overlays over interactive content (toasts, notices, banners) need `.occlude()`. Calling `stop_propagation` in their click handler is too late: the element underneath already received `MouseDown`.

## Custom drawing

- `canvas(prepaint, paint)`: `prepaint(bounds, window, cx) -> T` computes geometry once per layout; `paint(bounds, T, window, cx)` emits primitives with `window.paint_quad(..)`, `window.paint_path(..)` (`PathBuilder`), `window.paint_image(..)`, text via shaped lines. Use it for waveforms, meters, charts, timelines.
- Implement `Element` directly (`request_layout`, `prepaint`, `paint`) when the drawing needs its own layout node, child elements or element state. When it clips or offsets a child (sticky header, viewport), apply the same `window.with_content_mask(..)` in both prepaint and paint; clipping only paint leaves hidden rows clickable through their hitboxes.
- Snap custom geometry to device pixels (`(x * scale).round() / scale` with `window.scale_factor()`) so edges line up with GPUI's own quads. Check fractional scales (125 %, 150 %): unsnapped bounds can cause resize loops and off-by-one window sizes.
- `paint_quad` does not normalize corner radii; clamp them to half the shorter side yourself. To draw a slice of a rounded shape, paint the whole shape under `with_content_mask`.
- Porting CSS shadows: GPUI's `BoxShadow` blur radius is about half of the CSS value (CSS 50 px ≈ GPUI 25 px).
- Path rendering internals change between versions and forks (tessellation, stored bounds). Build round caps and joins from public API (filled unions of rectangles and arcs), keep your own bounds, and do not test against path internals.
- Hit testing: create a `Hitbox` with `window.insert_hitbox(bounds, HitboxBehavior::Normal)` in prepaint, then check `hitbox.is_hovered(window)` and register mouse listeners in paint.
- Measuring an element's bounds: use a prepaint bounds callback where the version has one. A full-size `canvas` child added only to read bounds is an extra layout child and can change the parent's size.
- Precompute geometry off the paint path: downsample to the pixel width, cache per width and zoom, and reuse until data or size changes. A paint closure that walks raw data every frame scales with data size, not pixels.
- Element `paint` must not write to entities. A write during prepaint or paint that does not change a value still counts as a change in forks that track reads, and the reading view rebuilds every frame. Compare against the last published value before writing.

## Text

- Text shaping is the expensive part of text. Use the window's shaped-line cache (`window.text_system()`) and never shape in a fresh text system; when truncating, derive the truncated line from the already shaped layout instead of reshaping. Fixing cold shaping of every table cell took a refresh draw from 29.7 to 23.7 ms.
- Line clamping and wrapping caches must be keyed by every input that changes the wrap, including `max_lines` and width. Wrapped text is re-laid out for every new width, so live window resizing re-wraps all visible paragraphs.
- Letter spacing is absent in some versions. Where added, it belongs in the text runs used for shaping (not paint offsets), and ellipsis candidates must be measured with the same spacing.
- Text painted on transparent, offscreen or scaled layers needs grayscale antialiasing; subpixel (ClearType) text there shows color fringes.
- When visual text ellipsizes, give the element an accessible label with the full text where the version supports accessibility.

## Opacity, color and effects

- `Styled::opacity` multiplies the alpha of every primitive separately (not CSS group opacity), so overlapping children show through each other on a faded card, and `opacity(1.0)` on a child does not undo a parent's value. Fade a group only where the version offers group or layer compositing; otherwise fade the colors of a flat element.
- `Hsla::opacity(f)` multiplies the existing alpha; pass the factor, not a premultiplied value.
- Blur, backdrop and mask effects cost a full-viewport offscreen surface each and can disable partial redraw. Use them sparingly, release them on frames without effects, and measure the frame cost.

## Images and SVG

- `img(source)` loads and decodes asynchronously; keep decoded images in an image cache keyed by source and size. Decode thumbnails at display size, not original resolution.
- `svg().path(..)` rasterizes at the drawn size and caches the result; changing size or color every frame re-rasterizes.
- For a scene-level animation (a transformed SVG or sprite), something must still request frames; a transform that is not paired with frame requests never presents.

## Theme values

- Keep colors, radii and spacing in one theme struct exposed as a `Global` (or the component library's theme), and read it in `render`. A theme switch then becomes one global update plus `window.refresh()`.
- Derive state colors from tokens (`token.opacity(0.45)`) instead of adding new literals.
- Apply app-wide text features (tabular numbers, font fallback) once at the root, not on every element.
- Test layouts that cache sizes at more than one rem size and scale factor.

## Element trees

- In debug builds, long inlined builder chains can overflow the main thread's stack (1 MiB on Windows; one panel's render frame measured 848 KB). Split large render sections into functions marked `#[inline(never)]` returning `AnyElement` (that panel dropped to 88 bytes) instead of raising the stack size.
- `.id(..)` turns a `Div` into `Stateful<Div>`; branches (`when`, `when_some`, `if`) that mix stateful and plain elements fail to type-check. Convert with `.into_any_element()`.

## Multiple windows

- `cx.open_window(WindowOptions { .. }, |window, cx| cx.new(..))` per window; each has its own root view, focus and frame schedule. Persist a secondary window's bounds when it closes.
- Give each window its own interactive state entities (slider, scroll and bounds state). One state shared by two windows makes each window overwrite the other's bounds.
- Cached platform flags can disagree with the OS: a minimized window can still report visible, and "active" may lag. Check the OS state when correctness depends on it.
- Floating tool windows: a pop-up window kind, no title bar, transparent background where the platform supports it, fixed size.
- Hidden windows (`show: false`, `focus: false`) are useful for tests and captures; some code paths gate on visibility and need an explicit override in that mode.
