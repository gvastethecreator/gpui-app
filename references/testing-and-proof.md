# Testing And Proof

Read when choosing how to verify a GPUI change: logic tests, rendered captures, interaction flows, render counts, frame timing.

## Match the evidence to the claim

| Claim | Evidence | Not enough |
|---|---|---|
| State and events | `#[gpui::test]` on entities and actions | A screenshot |
| Layout and look | A rendered capture at a stated size and scale, inspected | A passing logic test |
| Interaction | A driven window: clicks, keys, assertions on resulting state | Dispatch returning ok |
| Rebuild scope | Per-view render counts across frames | Visual smoothness |
| Frame cost, fps | Optimized build, visible window, real vsync, frame timing over a burst | Debug builds, hidden windows, manual frame ticks |

Record what each check cannot prove (other DPI, other GPU, displayed cadence) instead of implying it.

## GPUI tests

- `#[gpui::test] fn name(cx: &mut TestAppContext)` needs the GPUI crate's `test-support` feature in dev-dependencies (through the wrapper crate's own `test-support` feature when one exists). A missing `TestAppContext` or `run_test` symbol is a feature-selection error: fix the command or manifest, not the product API. Check features before a cold compile; one forgotten feature cost a 37-minute build ending in 22 errors.
- `use gpui::*` imports GPUI's `test` macro and shadows the standard `#[test]`; import GPUI items explicitly in test modules.
- Leak checks: close the window (`window.remove_window()`), `run_until_parked`, then one more empty update before asserting no leaks (`GPUI_LEAK_DETECTION=1` or the `leak-detection` feature, depending on version). Asserting earlier reports even an empty view as leaked.
- Macro options: `seed`, `iterations`, `retries`; environment `SEED`, `ITERATIONS`. Async tests take `cx: &mut TestAppContext` and use `cx.run_until_parked()` and `cx.executor().advance_clock(..)` to drive timers deterministically.
- Windows in tests: `cx.add_window_view(|window, cx| ..)` or `VisualTestContext::from_window(..)`; drive with `simulate_click`, `simulate_keystrokes("cmd-s escape")`, `simulate_input`, `simulate_resize`; inspect with `debug_bounds("id")` for elements tagged `.debug_selector(..)` or `.id(..)`.
- Prove rebuild scope directly: count `render` calls with an `Rc<Cell<usize>>` in a tiny host view, draw twice, assert the count did not change for the region that should be reused. Run it at more than one rem size and scale factor when layout caching depends on them.
- Prove frame-request logic without a window: extract the "should this request a frame" decision into a pure function and unit-test it.
- `cargo test -p <app> <filter>` compiles every test in that binary; check that the filter actually selected the intended case (a zero-test run is not proof).
- Debug bounds and selectors are recorded only with `debug_assertions` plus `test-support`. An optimized build can return an empty bounds map: absence there proves nothing. Use capture coordinates in optimized runs, or a debug build when selector proof is required.

## Rendered captures and driven windows

A reusable pattern for proof without taking over the user's desktop:

1. Behind a cargo feature, open the real main window hidden (`show: false`, `focus: false`), on a chosen display when DPI matters, with an isolated data directory.
2. Read commands from a file or pipe and append one JSON result line per command.
3. Capture: render the window's current scene to an image and save a PNG with its physical size and scale factor. Captures are physical pixels; input coordinates are logical (`physical / scale_factor`).
4. Input: dispatch platform input events and keystrokes to the window; look up targets by element id (`debug_bounds`).
5. Waiting: a hidden window gets no vsync, so the driver must advance frames itself (deliver next-frame callbacks, then draw if dirty). Pass any "is visible" gates for hidden windows explicitly in the probe build.
6. Assert state through app queries, not only pixels; inspect every capture you cite.
7. Compare captures with a per-channel threshold (for example > 24/255), attribute every differing region, and repeat runs to separate live-data noise. A capture with a transient tooltip or hover is not a settled state.

Limits: manually ticked hidden frames run on the driver's schedule (each tick can take about 30 ms of wall time), so they show content, rebuild lists and frame cost, never fps. Simulated hover updates hover state from local bounds, not OS enter events. Scene readback misses native child surfaces. A cached-scene replay does not call paint, so "submitted" is not "fresh content". Probe builds do extra work (labels, counters) that inflates timings.

## Finding what rebuilds

- Count renders per view type per frame. On an idle window, every non-zero steady count is a loop to explain.
- Attribute notifies to call sites: wrap `cx.notify()` in a `#[track_caller]` helper (or use a fork's built-in counters) that records `(view type, file:line)` in a test build.
- Typical findings and fixes are in [rendering-and-performance.md](rendering-and-performance.md).

## Budgets

Default targets for a desktop GPUI app at 60 Hz, adjusted per project after a measured baseline:

- Frame draw p95 ≤ 8 ms (half of 16.7 ms, leaving room for presentation, the compositor and a loaded machine), p99 ≤ 12 ms, no frame over 50 ms in normal use. Zed budgets 8.33 ms for 120 Hz.
- Animations at the display rate.
- Idle: 0 frames; process CPU below 0.5 % of one core. Minimized or hidden: 0 UI frames.
- Input to frame submission: p50 ≤ 10 ms, p95 ≤ 16 ms.
- Upgrades and refactors: no measured case more than 10 % worse at p95.

## Frame timing

- Use an optimized build (`--release` or a profile with optimized dependencies and app). Debug GPUI is several times slower and distorts relative costs.
- Quick check: `GPUI_MEASUREMENTS=1` prints `frame duration` per draw to stderr in recent upstream (Zed's docs still name it `ZED_MEASUREMENTS`; check the locked source).
- Upstream also offers a `profiler` feature with a frame overlay (`Window::set_debug_frame_overlay_mode`) and per-view phase timing, an `inspector` feature (view caching is off while picking), and `bench-support` with `#[gpui::bench]` and a headless renderer; check the locked version. Benchmarks must not enable `test-support` or use `TestAppContext`.
- Measure a burst on a visible, active window: fps = (draws − 1) / (last draw start − first draw start). Keep warm-up, captures, resizes and input outside the measured interval, and run one measurement at a time.
- Report percentiles (p50/p95/p99) of draw time, input-to-submit and present-call time, not means alone. Interleave a frozen baseline binary and the candidate, at least two runs each, and compare ratios; one before/after pair is an observation, not a proven speedup. CPU percent misleads when a harness draws a fixed number of frames.
- In-app timing measures CPU submission, not displayed frames. For displayed cadence use an OS present trace (PresentMon or ETW on Windows). PresentMon live capture needs administrator rights, and an output file holding only a byte-order mark is not a capture. Do not export large ETW traces to XML (130 MB of ETL became 1.9 GB of partial XML); ETW "Ready" time is scheduling wait, not draw cost.
- Know what a timer covers: one wrapped around `Window::draw` excludes path packing, GPU uploads and `Present`. Lists of the N slowest frames miss cheap frames that were late. An event missing from a bounded journal is unknown, not zero.
- Measurement code runs on the UI thread too: writing per-command JSON unbuffered inflated maximum frame times from about 20 ms to 52-62 ms. Buffer it or move it off the thread, and never compare a profiler-instrumented binary against a production one.
- For whole-process hot spots use a sampling profiler (samply) or Tracy spans; Zed documents both in its [performance guide](https://github.com/zed-industries/zed/blob/main/docs/src/performance.md).
- Keep the same content, window size, scale factor and refresh rate across compared runs; record them. Runs at different scales or refresh rates belong in separate groups.
- Background activity on the machine (other builds, user input) invalidates a run; note it and rerun rather than averaging it in.
- CPU time per thread on Windows has coarse (15.625 ms) granularity: it cannot attribute single frames, and zero does not prove idle. Use `QueryThreadCycleTime` for cycle counts, or sample process CPU once a second over the measured wait.
- Present success is not scanout; DXGI frame statistics can be stale or zero. Treat them as hints and keep their failures visible.
- Native visible-window runs take the foreground; keep them few and short when someone is using the machine.

## Upstream references

- Testing concepts: https://gpui.rs/docs/ (`docs/src/concepts/testing.md` in https://github.com/zed-industries/gpui)
- Benchmark skill shipped with GPUI: https://github.com/zed-industries/gpui/blob/main/.agents/skills/gpui-bench/SKILL.md
