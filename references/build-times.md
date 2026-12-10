# Build Times

Read when GPUI builds are slow, rebuild unexpectedly, fail for environment reasons, or when choosing a build for proof or measurement.

GPUI pulls in a few hundred crates (platform, text, GPU, image codecs). A cold build is minutes to tens of minutes; most waste comes from rebuilding that graph when nothing in it changed.

## Profiles

- Start with a baseline: `cargo build --timings` with the project's exact build command, on an otherwise quiet machine, and a pinned toolchain (`rust-toolchain.toml`) so later comparisons use the same compiler.
- Optimize dependencies even in development: `[profile.dev.package."*"] opt-level = 2` or `3`. Dependencies at `opt-level = 1` saved about 9 % of a clean build but drew 22-25 % slower in one GPUI component library's measurements, so keep 2 or 3. Use `debug = "line-tables-only"` (full debug info cost about 30 % more compile CPU in another GPUI app).
- Set `[profile.<name>.build-override]` to match the profile's optimization, as Zed does; otherwise build-script dependencies (about 400 crates in Zed) compile a second time with different settings.
- For a fast edit loop, add a custom profile that inherits `release`, keeps incremental compilation, and builds only the app (leaf) crates at `opt-level = 0` with 256 codegen units. Measured on one large app: a one-line UI change took 55 s instead of 419 s (debug) or 631 s (release); `opt-level = 1` for the app was rejected at 329 s. The first build of the profile took about 30 minutes. Another GPUI app reported about 380 s down to 20 s with the same idea on Linux. 256 codegen units used 33-35 % less CPU per incremental build than 16.
- Thin LTO in everyday builds gained nothing measurable in one GPUI music player and added about 75 s of linking; keep LTO for release packaging.
- Move hot pure code (DSP, geometry, parsing) into its own crate so it stays optimized while the app crate is not, and split a monolithic app crate: a 155k-line crate is one rustc unit (about 48 s front end and 320 s codegen per change).
- Use that loop for visual and functional proof; use full `--release` for timing numbers, profiling and packaging.
- `cargo check` (or `cargo clippy`) when a linked executable is not needed.

## Avoid accidental full rebuilds

- Cargo unifies features per build invocation. Building the app with a different package selection or feature set (`-p app --features probe` vs the launcher's own command line) rebuilds most dependencies, and the next launcher build rebuilds them again. Reuse the exact cargo arguments of the project's run script.
- Test-only features (`test-support`, profiler features) are a different build configuration from production; keep one target directory per configuration you switch between often, or accept a rebuild.
- A wrapper that always compiles one GPUI backend while the app selects another compiles GPUI twice. Run `cargo tree -i <gpui crate>` to find duplicate or unused copies: in one app GPUI crates were 62 % of total compile time and an unused copy cost 130 s of a 929 s build.
- Build scripts must declare `rerun-if-changed` for real inputs (shader sources) and `rerun-if-env-changed` for compiler-selection variables, never for their own `OUT_DIR` output. One GPUI shader build script watched its own output and dirtied the whole platform → kit → app chain on every build: a no-op build went from 277 s to 3.6 s after the fix. When Cargo rebuilds unchanged GPUI, read the fingerprint reason (`CARGO_LOG=cargo::core::compiler::fingerprint=info`) before deleting caches.
- Incremental directories grow per feature set and per worktree (14 GB seen); they are safe to delete when disk runs low.

## Windows specifics

- Release builds compile HLSL shaders with the Windows SDK's `fxc.exe`; set `GPUI_FXC_PATH` when it is not found. Debug builds compile shaders at renderer start instead.
- A rustc command line over 32,767 characters fails with `os error 206`. Recent Cargo passes one `-L` per dependency output, and a GPUI component library's graph crosses the limit (321 `-L` arguments, 32,946 characters); Cargo hands wrappers an `@argfile`, and sccache older than 0.20 expanded it. Use sccache 0.20 or newer, or build without the wrapper. sccache does not cache incremental builds, so keep incremental on only in the fast-edit profile (one GPUI app switched to `kache`, which does cache incremental crates).
- Interrupting a build and immediately starting another can leave a half-written rlib, which shows later as LNK2019 unresolved `anon.*` symbols. `cargo clean -p <crate>` for the affected crate (and its profile) fixes it; let a build exit fully before starting the next.
- "memory allocation failed" in rustc with free RAM usually means the system commit limit is exhausted by other processes; check free virtual memory before blaming the code, and retry with fewer jobs.
- Keep packaging paths short: deep output folders plus long asset names exceed the 260-character path limit in some installers.
- Linker: `rust-lld` can speed up linking, but Zed's Windows docs warn it can fail with `STATUS_ACCESS_VIOLATION`; adopt it only for the edit-loop profile and only after repeated builds and a run of the app pass.
- `split-debuginfo = "unpacked"` is not supported by MSVC (only `packed`). Cranelift and the parallel front end are nightly-only, and Cranelift does not support unwinding on Windows.
- A Dev Drive (ReFS with Defender's performance mode) is commonly estimated to save 20-30 % of build time ([Dev Drive](https://learn.microsoft.com/en-us/windows/dev-drive/)).

## Shared machines

- Run one heavy build at a time per project, with a bounded job count (`-j`), and let the first finish before starting a second.
- Wrap the build, not the app: a build slot held by a running app or a probe blocks everyone else's builds.
