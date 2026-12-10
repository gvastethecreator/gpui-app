# State And Entities

Read when adding or changing app state, views, subscriptions, async work, or element-local state.

## Model

- `App` owns every entity. `Entity<T>` is a strong, cloneable handle; `WeakEntity<T>` does not keep the entity alive. Read with `entity.read(cx)`, mutate with `entity.update(cx, |state, cx| ...)`.
- Inside an update the closure receives `&mut Context<T>`: `cx.notify()` marks this entity's views dirty, `cx.emit(event)` sends a typed event (requires `impl EventEmitter<E> for T`), `cx.observe(&other, ..)` runs after every `notify` of `other`, `cx.subscribe(&other, ..)` runs on each event `other` emits.
- Mutating inside `update` does not notify by itself, and `emit` does not replace `notify`. Observer and subscriber callbacks run after the outermost update finishes, not inline.
- A view is an entity whose type implements `Render`. `render(&mut self, window, cx)` must be a pure function of state: no I/O, no locks held for long, no `update` of other entities or writes to globals (see [rendering-and-performance.md](rendering-and-performance.md) for the rebuild loops this causes).
- Give each part that changes often (clock, meter, list, input, waveform) its own `Entity` view, held by the parent as a field. Children that need the owner hold a `WeakEntity` and only `read` it during render.
- `Subscription` values cancel on drop. Store them in the owning struct (`_subscriptions: Vec<Subscription>`); `.detach()` only when the observer should live as long as both entities.
- Reentrancy: updating an entity that is already being updated panics ("already being updated"), even through another entity. Defer the second update with `cx.defer(..)` / `cx.defer_in(window, ..)` / `window.defer(..)`, or emit an event and react in the subscriber. Opening a window from inside an update is a common trigger; open it in `cx.defer`.

## Notify discipline

- Notify the entity whose rendered output changed, and only after comparing old and new values; [rendering-and-performance.md](rendering-and-performance.md) has the measured rules.
- Prefer `emit` + targeted `subscribe` over `observe` when observers care about one kind of change; `observe` fires on every `notify`, including unrelated ones.
- Coalesce bursts (progress, scans, streaming results): update state as data arrives, notify at most once per frame or per meaningful step.
- Shared read-mostly data (catalogs, settings, theme) belongs in a model entity or a `Global`; views observe the slice they display instead of being notified for every write.

## Async and background work

- `cx.spawn(async move |this, cx| ..)` runs on the foreground thread; `this` is a `WeakEntity<T>`. Do the heavy part with `cx.background_executor().spawn(..)` (`cx.background_spawn(..)` where the version has it), then `this.update(cx, |state, cx| ..)` with the result. A failed upgrade means the view is gone: stop quietly.
- Hold the returned `Task` in the struct to tie the work to the entity; dropping a `Task` cancels it. `.detach()` only for fire-and-forget work that must outlive its starter.
- Replace, don't stack: when a new request supersedes an old one (search, filter, preview), assign the new `Task` over the old field so the stale one is cancelled, or check a generation counter before applying results.
- Timers: `cx.background_executor().timer(duration).await` inside a spawned task. A polling loop that notifies on every tick costs a frame each tick; notify only when the polled value changed. End the loop when `this.update(..)` returns `Err` (the entity was dropped).

## Element and keyed state

- `window.use_keyed_state(key, cx, init)` / `window.use_state(cx, init)` create an `Entity<S>` tied to an element id and **observe it: every `notify` on that state re-renders the view that created it**. Good for `RenderOnce` component state (focus handle, scroll handle, gesture state) keyed by a stable id; wrong for a self-animating child, which then rebuilds its parent every frame.
- For per-frame or high-frequency element state, use `window.with_global_id(id, |global_id, window| window.with_element_state(global_id, |prev, window| ..))` inside a custom element, or make the animated part its own view entity.
- Element state lives only while the element with the same `ElementId` path renders in consecutive frames. Give list rows and repeated children stable ids (row key, not index, when rows reorder); `use_state` keys by call site and collides inside loops.
