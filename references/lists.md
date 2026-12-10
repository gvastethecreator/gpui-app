# Lists And Virtualization

Read when rendering collections: tables, track or file lists, logs, chat, trees, grids.

## Choose the element

- `uniform_list(id, item_count, |range, window, cx| -> Vec<impl IntoElement>)`: every row has the same height. GPUI measures one item (the first, rendered offscreen) and lays out the rest arithmetically, so 100k rows cost only the visible range. Default for tables and long lists.
- `list(state: ListState, |ix, window, cx| -> AnyElement)`: rows of different heights. `ListState::new(count, ListAlignment::Top | Bottom, overdraw)` caches measured heights; call `state.reset(count)` when the whole data set changes, `state.splice(old_range, new_count)` for local inserts and removals so unchanged rows keep their cached heights, and `state.remeasure()` (where present) when width or font changes invalidate every height. Keep the `ListState` in the view struct; creating it in `render` discards the cache and scroll position each frame.
- A plain `div().children(..)` with `overflow_y_scroll()` lays out and paints every child: fine for tens of rows, not hundreds.

## Rules

- Make the virtualized list itself the scroll container. A full-height list inside an outer scroll container sees its whole height as visible and renders every row unless the implementation intersects with the ancestor's content mask.
- Put row spacing inside the row height unless the locked `uniform_list` source reads `style.gap`. Versions that ignore `gap_y` make total height, reveal and clamping disagree with what is drawn.
- `uniform_list` measures one item (index 0 by default; some versions let you pick it). Make sure that item is representative: an empty or header-like first row gives every row the wrong height.
- When the row height is known, supply it (where the version or library allows) instead of letting the list render a row to measure; one table component rendered and laid out its first cell twice per column to infer a height it already had (prepaint 16.7 to 14.7 ms once passed).
- The render closure runs for visible rows on every rebuild of the owning view. Keep it to lookups into prepared data: format strings, sort, filter and group in a background task when the data changes, not per row per frame. Build per-row extras (accessibility labels, search highlights, formatted ids) only when they are consumed.
- Large table models (50k-100k rows): sort and filter off the UI thread into `u32` index vectors over immutable row data, and swap in an `Arc` snapshot; keep the row model in a GPUI-free crate so it can be tested without a window. Zed builds its project panel entries in the background the same way.
- To open a large view instantly, keep a snapshot of the rows that were visible and show it while the full model loads.
- Wide tables need column virtualization too: 350 columns with non-virtual headers dropped one table from 60 to 20 fps.
- Covers and thumbnails in rows: decode in the background at display size and keep a byte-budgeted LRU of textures, dropping evicted images.
- Give each row a stable `ElementId` derived from the item key, not the index, when rows reorder; hover, element state and focus follow the id.
- Rebuild cost is the owning view's: a list inside a view that notifies on every playback tick re-renders its visible rows on every tick. Move the fast-changing part (progress, playing indicator) into its own small view or a row-level element that reads shared state.
- Variable heights: keep one per-row height cache shared by virtualization, total height, paging and reveal; recompute only rows whose content or available width changed.

## Scrolling

- `UniformListScrollHandle` with `.track_scroll(&handle)` and `handle.scroll_to_item(ix, ScrollStrategy::...)`; `ListState::scroll_to_reveal_item(ix)` for `list`.
- Scroll-to-item resolves after the target has been laid out. A reveal requested before the first layout (on open) is consumed with no geometry. To reveal a row right after opening or changing data, request it from `window.on_next_frame` and cancel it if focus or the target moved in between.
- `ListState` (for `list`) and `ScrollHandle` / `UniformListScrollHandle` are different scroll models; scrollbar, focus-reveal and wheel code written for one does not cover the other.
- Wheel scrolling moves one step per event with no easing, which feels rigid next to animated scrolling. If it must feel smooth, animate the offset yourself with frame callbacks.
- Drag reordering: edge auto-scroll is not built in; implement it in `on_drag_move` (start within about 48 px of the edge). Drags do not cross windows.
- Keep focus handles per row identity, not per index.
- A `ScrollHandle` shared by several viewports must not keep a single "last hovered" hitbox; hover reveal then flickers between them.
- Scrollbars that react to hover or focus must paint outside cached content, and their owner must notify when that state changes.
