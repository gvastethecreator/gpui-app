# Animation And Frame Pacing

Read when adding motion: spinners, meters, visualizers, playheads, transitions, hover fades, progress, or anything redrawn continuously.

## Choose the driver

- **Declarative transition** (fade, slide, pulse with a fixed duration): `element.with_animation(id, Animation::new(duration).repeat().with_easing(..), |el, delta| ..)`. It requests frames for the view that renders it, so the enclosing view rebuilds every frame while it runs. Recent upstream versions honour `App::reduce_motion` here and offer `.with_max_fps(..)` and `.with_steps(n)` for throttled or stepped motion; check the locked `Animation`.
- **Continuous, frame-synced motion** (meters, visualizers, fast playheads): a self-rescheduling `window.on_next_frame` loop owned by a small view. Each tick reads the source, notifies only when the reading changed, and reschedules only while something still moves.

  ```rust
  fn next_frame(this: WeakEntity<Self>, window: &mut Window) {
      window.on_next_frame(move |window, cx| {
          let again = this.update(cx, |this, cx| this.tick(window, cx)).unwrap_or(false);
          if again { Self::next_frame(this, window); }
      });
  }
  ```

- **`window.request_animation_frame()`** from inside `render` (or prepaint/paint): notifies the current view on the next frame. Simple, but it rebuilds that whole view each frame; call it only from the small view that owns the motion and only while the motion is fast. It needs a current view: called from an `on_next_frame` callback it panicked. Notify the entity there instead.
- **Slow motion** (a playhead that moves a pixel every few hundred ms, a clock, a blinking cursor): sleep until the next visible change with `cx.spawn` + `background_executor().timer(..)`, then notify. Compute the delay from the pixel rate instead of redrawing at display rate; Zed blinks its cursor with a timer on its own entity, not with frames. Switch to frame-driven updates above roughly 30 px/s: a scrolling strip moved to `request_animation_frame` at that speed went from 4.95/11.8 to 3.88/4.8 ms draw (p50/p95).

Avoid fixed-interval timers (`timer(33ms)` loops) for motion that must look smooth: timer ticks drift against the display refresh and judder. Measured: a 33 ms timer gave 22-24 fps with 61 of 70 intervals late; the same motion on `on_next_frame` ran at 60 fps for about 1.6 ms per frame. Compute positions from elapsed time, not from tick counts, so a late frame does not slow the motion.

## Keep the per-frame rebuild small

- Put each continuously animated widget in its own `Entity` view. Hold it in element state with `window.with_global_id(id, |gid, window| window.with_element_state(gid, ..))` (valid only while the window draws, not from event handlers), not `use_keyed_state`: keyed state observes the entity and notifies the parent on every tick.
- Push props into the animated child only when they differ; an unconditional `update` + `notify` from the parent's render restarts the cascade.
- Do not wrap an animating view in a cached view; see [rendering-and-performance.md](rendering-and-performance.md).
- Hover and press fades redraw their view for the whole transition; keep them to a few elements, and keep hover changes instant inside large views.
- An animated icon that requests frames on behalf of a whole dialog rebuilds the dialog every frame. Every spinner or animated leaf is its own tiny view requesting its own frames. A toast fade moved out of the root view went from 35 fps at 11.5 ms per frame to 60 fps at 3.9 ms.

## Stop conditions

Every frame request needs an explicit stop. Stop or throttle when:

- The motion settled (value reached target, playback paused, no new data).
- The window is minimized or hidden (`window.is_visible()`, `cx.observe_window_visibility`). Some forks also throttle inactive windows; windows that must animate in the background need that throttle disabled in their window options.
- The content is clipped out of view (scrolled away, collapsed panel) or covered by a modal. Wake once when uncovered, with one shared short timer rather than one per view.
- Reduced motion is on: draw the static state and request no frames. Check the platform or app setting (`cx.reduce_motion()` where the version has it).
- A closed or exiting surface finished its exit animation; a closed surface starts in its absent state and requests nothing.
- A long-running indicator (spinner during a long wait) has run for a few seconds: drop it to a lower rate (30 fps cut one spinner's CPU from 230 to 55 ms per second). Skipping draws inside a chained `on_next_frame` keeps cadence even but still wakes the UI thread on every refresh (60-144 times a second); sleeping with a timer until the next due refresh saves those wakeups but must be checked for judder. Measure whichever you pick.

Put the decision in one pure function (visible, window visible, resources ready, data moving or settling) so it can be unit-tested without a window.

## Scene-level animation

A transform or animation stored in the scene (animated SVG transforms, compositor-driven effects) still needs frame demand. If nothing requests frames, the window never presents and the animation looks frozen. Pair it with a frame-requesting view or use a view-driven animation.

## Frame callbacks and presentation

- `on_next_frame` runs after the next frame is drawn and creates frame demand without dirtying the window.
- Zed draws only when something is dirty, but keeps its frame loop presenting for about a second after fast input so the display stays in step during bursts ([120 FPS post](https://zed.dev/blog/120fps)). Changing the presentation chain is a framework patch: measure input-to-display latency before touching it.
- Drawn is not presented: occluded, skipped or failed presentations happen. Work that needs visible pixels (capturing, measuring latency) needs a presentation signal where the version offers one.
- Measure motion quality on a visible window with real vsync; see [testing-and-proof.md](testing-and-proof.md).
