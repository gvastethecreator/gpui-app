# Flavors And Upgrades

Read when identifying which GPUI a project runs, looking up an API, vendoring a patch, or upgrading GPUI or a wrapper.

## Flavors

- **Upstream**: since December 2026 GPUI lives in its own repository, [zed-industries/gpui](https://github.com/zed-industries/gpui) ([announcement](https://zed.dev/blog/gpui-own-repository)), published on crates.io as `gpui` plus `gpui_platform` (standalone apps call `gpui_platform::application()`; libraries depend on `gpui` alone). Docs: https://gpui.rs/docs/. Older projects pin a git `rev` of `crates/gpui` inside [zed-industries/zed](https://github.com/zed-industries/zed); that path no longer exists on Zed's `main`, so re-point such pins at the next upgrade.
- Pre-1.0: every minor release can break APIs. Upgrade `gpui` and `gpui_platform` together and read the release notes' breaking-changes section. Upstream's README also asks apps to copy some `[patch.crates-io]` entries, because Cargo ignores `[patch]` in dependencies.
- The upstream repository ships its own `AGENTS.md` and agent skills (for example `gpui-bench`); read them when contributing to GPUI or benchmarking it.
- **Published snapshots and forks**: crates.io packages that republish or fork GPUI under another name, often split into `-macros`, `-platform` and per-OS crates (`<name>-windows`). Examples: `gpui-pre` (an unmodified weekly snapshot of Zed's GPUI) and `gpui-fast` (Longbridge's experimental performance fork with retained views: unchanged views, layout and text are reused and spliced into the next frame; its code sits in `fast/` modules with small hooks into Zed's code, synced weekly). In December 2026 the `main` branches of `gpui-fast` and `gpui-kit` moved onto the official `gpui` 0.3.0. Forks change frame-pipeline rules, so upstream docs can be wrong for them; their own diagnostics (rebuild reasons, splice counters) are often the fastest route to a cause.
- **Component libraries and wrappers**: Longbridge's `gpui-component` / `gpui-base` (styled controls: buttons, inputs, tables, popovers, dialogs, menus) and the umbrella `gpui-kit` ([longbridge/gpui-kit](https://github.com/longbridge/gpui-kit)) select a GPUI backend through a cargo feature. A wrapper can compile two GPUI copies when it always builds one backend and the app selects another: check `cargo tree -i <gpui-crate>`, and expect double compile time. Newer wrapper releases may make the unused backend an optional default feature (`gpui-kit` 0.12+ for `gpui-pre`); disable it with `default-features = false`.
- The code may import the crate under an alias (`gpui = { package = "...", ... }`). Search manifests for `package =` before assuming upstream.

## Look up APIs in the locked source

- Grep the exact version the lockfile resolves: vendored `third_party/<pkg>/src`, `~/.cargo/registry/src/*/<pkg>-<ver>/src`, or `~/.cargo/git/checkouts/<repo>-*/<rev>/crates/gpui/src`.
- Read the doc comment on the function you call. Frame-related methods (`request_animation_frame`, `on_next_frame`, `cached`, `use_keyed_state`) carry behavior notes that decide correctness.
- Upstream examples live in `crates/gpui/examples/`; they compile against that revision only.
- Concept docs worth reading once: [contexts](https://github.com/zed-industries/gpui/blob/main/crates/gpui/docs/contexts.md), [key dispatch](https://github.com/zed-industries/gpui/blob/main/crates/gpui/docs/key_dispatch.md), [Ownership and data flow in GPUI](https://zed.dev/blog/gpui-ownership), [rendering at 120 FPS](https://zed.dev/blog/videogame).

## Vendoring a patch

Patch only for a demonstrated defect or missing capability with no app-side workaround. Keep the record beside the vendored code:

1. Copy the published package unchanged into `third_party/<pkg>`, override it with `[patch.crates-io] <pkg> = { path = "third_party/<pkg>" }`, keep its version, licenses and notices.
2. Record per package: version, upstream provenance (git SHA, or "crates.io, no VCS info"), and the SHA-256 of the published `.crate`. List the related packages used unpatched.
3. One dated entry per patch: symptom, cause, change, scope (callers left unchanged), regression evidence, what stays unproven. Mark patched lines with a short comment naming the patch.
4. Prefer opt-in APIs (a new builder method or option) so default behavior stays upstream and the patch is easy to drop.
5. Put a focused regression test beside the patched code. A vendored crate that is not a workspace member may be unable to run its own dev-dependency tests under the app's lockfile; test through the closest workspace consumer and record the vendor tests as unrun rather than changing workspace membership.

## Staying current

Small frequent updates cost less than large jumps; one jump across three wrapper releases needed a three-way merge of five vendored packages. A cadence that worked:

- Rust toolchain: pinned in `rust-toolchain.toml`, raised every stable release or two (Zed raises it every 6-8 weeks), in a commit of its own.
- Ordinary lockfile crates: monthly, excluding the patched GPUI, layout and platform crates.
- `cargo audit`: weekly and before every release.
- GPUI fork or wrapper: every 4-6 weeks, or sooner when upstream ships a performance fix you need. Before writing a new local patch, update first: upstream may already have the fix.
- Upstream GPUI itself: read monthly what the fork has not picked up yet.

Do updates in a dependency window with no open work on the same files, on a separate branch and target directory, one heavy job at a time.

## Upgrading GPUI or a wrapper

1. Read the vendoring record and the upstream changelog or commit range. Inspect a dry-run lock update before applying it. Never run a blanket `cargo update` with patched GPUI crates: it can swap registry copies in for the patched ones. Update named packages, and treat Cargo's "patch was not used" warning as an error.
2. When already behind, jump straight to the newest release rather than stepping through intermediate ones; each stop repeats the merge work (one upgrade touched 154 patched files that had also changed upstream).
3. First commit: import the new published sources unchanged. Second commit: three-way merge of the local patches, with the previously published version as base. Do the merge in a staging directory, then integrate once.
4. Review clean merges as carefully as conflicts: duplicated fields and initializers, builder methods that stopped forwarding, changed callback arguments. A clean merge that compiles can still drop behavior.
5. Sort every patch into kept, dropped (upstream now does it; name the upstream symbol), obsolete (subsystem rewritten), and new. Record upstream changes deliberately not taken and why.
6. Expect API breaks between snapshots. Seen in one jump: a blanket `IntoElement`, non-generic `Path` built through `PathBuilder`, `WindowBounds::centered(Option<DisplayId>, ..)`, `Keystroke::parse` limited to static strings (`parse_with_os` at runtime), `KeyBinding::load` needing `&App`, `on_scroll_wheel` renamed `on_scroll`.
7. Remove a vendor entirely once a published release contains all its fixes.
8. Verify: `cargo tree` for the target platform (one GPUI copy, expected features), `cargo audit`, the changed controls' existing regressions, then rendered proof of the affected screens. Compile success is not behavior proof.
9. Re-measure idle frames, rebuild counts and frame cost after every upgrade, and do not trust a note that "upstream does this now": one component-library update doubled draw p50 (2.1 to 4.5 ms), and a fix believed adopted upstream came back as per-frame rebuilds. Expect deliberate pixel changes (antialiasing, translucent overlaps, tooltip timing) and attribute each one in before/after captures.
10. Never mix two copies of the GPUI crate in one graph: their `Entity` and element types are incompatible.

## Known upstream gaps worth checking before patching

These were missing in at least one recent GPUI snapshot; confirm in the locked version:

- No letter spacing in text layout.
- No extension filter in the Windows open-file dialog (`PathPromptOptions`).
- No automatic scroll-into-view for a focused descendant.
- Published snapshots can ship inconsistent test fixtures (missing font assets or macro crates referenced by tests); replace the broken harness piece and keep the assertions.
