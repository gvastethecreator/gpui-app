---
name: gpui-app
description: "GPUI (Zed's Rust UI framework) apps and component libraries: views, entities, elements, rendering cost, animation, input, tests, builds, fork upgrades. Use when writing, reviewing, profiling, or upgrading code built on gpui, gpui-component, or a gpui fork."
---

# GPUI App

Work on an application or component library built on GPUI ([zed-industries/gpui](https://github.com/zed-industries/gpui)), or a fork or wrapper that keeps its model (`Entity`, `Render`, `Window`, `App`, elements). Applies to new code, reviews, performance fixes and dependency upgrades.

GPUI changes fast and forks diverge. Trust the locked source over memory: an API name, signature or behavior is confirmed only when it appears in the version the project builds.

## Process

1. Identify the GPUI flavor.
   - Read the workspace `Cargo.toml` and `Cargo.lock`: crates.io `gpui` (+ `gpui_platform`), a git `rev` of zed-industries/gpui or of the older Zed monorepo, or a fork/wrapper (renamed `package =`, `[patch]`, vendored `third_party/` copy). Read any vendoring notes beside a vendored copy.
   - Find the source to grep: the vendored folder, `~/.cargo/registry/src/*/<crate>-<version>`, or `~/.cargo/git/checkouts/<repo>-*/<rev>`.
   - Done when flavor, exact version or revision, local patches and the source path used for API lookup are known. See [flavors-and-upgrades.md](references/flavors-and-upgrades.md) for forks, wrappers and upgrades.

2. Place the change at the right seam.
   - Stateful UI with its own lifecycle: an `Entity<T>` view implementing `Render`. Stateless composition: a `RenderOnce` component or a function returning `impl IntoElement`. Custom geometry, hit testing or per-frame drawing: `canvas` or a custom `Element`. Slow work: a background task that updates the entity through a weak handle.
   - Read the branch reference before editing; each holds the rules and traps for its area.
   - Done when the owning entity, the element that draws it, and the event that invalidates it are named.

3. Implement against the frame cost.
   - Nothing dirty, no frame. On a frame, upstream GPUI re-renders every view from the root except `.cached()` views off the notified path; retained-mode forks also reuse unchanged views. `cx.notify()` is the unit of cost: notify only the entity whose rendered output changed, after checking that it changed. Never write entity state during render, prepaint or paint.
   - Keep continuous motion (meters, spinners, progress, playback position) in the smallest view that owns it, keep its ancestor path thin, and make heavy siblings cacheable. A large view that rebuilds on every animation frame is the most common GPUI performance defect.
   - Keep the foreground thread free: decode, I/O, analysis and sorting go to the background executor; the foreground applies results.
   - Done when every new `notify`, frame request, subscription and spawned task has a stated trigger and stop condition.

4. Prove it at the cheapest seam that observes the behavior.
   - State and event logic: `#[gpui::test]` with `TestAppContext`. Rendering and interaction: a rendered capture or a driven window. Frame rate and frame cost: an optimized build with frame timing, never a debug build or a manually ticked hidden window.
   - Done when each claim (logic, visual, performance) has evidence of its own kind, and unproven ones are listed. See [testing-and-proof.md](references/testing-and-proof.md).

## References

Load only the branch the task touches. Numbers in them were measured on one large Windows app; treat them as orders of magnitude.

- [state-and-entities.md](references/state-and-entities.md): adding state, views, subscriptions, async tasks, element or keyed state; reentrancy panics.
- [rendering-and-performance.md](references/rendering-and-performance.md): slow frames, idle CPU, views rebuilding, full refreshes, `.cached()`, `deferred`, heavy drawing, foreground stalls.
- [layout-and-elements.md](references/layout-and-elements.md): flex layout bugs, popups and layering, `canvas` or custom `Element`, hitboxes, text, opacity, images, theme, multiple windows.
- [lists.md](references/lists.md): collections beyond a few dozen rows; `uniform_list`, `list`/`ListState`, scrolling, drag reordering.
- [animation-and-frame-pacing.md](references/animation-and-frame-pacing.md): any motion; choosing the frame driver, stop conditions, reduced motion.
- [input-focus-actions.md](references/input-focus-actions.md): shortcuts, actions, key contexts, focus, mouse, hover and tooltips, drag and drop.
- [testing-and-proof.md](references/testing-and-proof.md): choosing evidence; `#[gpui::test]`, `test-support`, capture harnesses, render counts, frame timing.
- [build-times.md](references/build-times.md): slow or repeated builds, build profiles, Windows build failures.
- [flavors-and-upgrades.md](references/flavors-and-upgrades.md): identifying the GPUI source, forks and wrappers, vendoring a patch, upgrading.
