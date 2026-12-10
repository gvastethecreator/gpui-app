# Input, Focus And Actions

Read when adding keyboard shortcuts, actions, focus handling, mouse or hover behavior, tooltips, menus, popovers, or drag and drop.

## Actions and key bindings

- Declare actions with the `actions!(namespace, [Name, ...])` macro (or `#[derive(Action)]` for actions with data), bind them with `cx.bind_keys([KeyBinding::new("ctrl-s", Save, Some("Editor"))])`, and handle them with `.on_action(cx.listener(Self::save))` on an element inside the matching `.key_context("Editor")`.
- Dispatch walks from the focused element up through its ancestors. A binding is active only when its context predicate matches the focused path, so an element without `track_focus` (or without a focused descendant) never receives its key actions.
- Context predicates compose (`"Workspace && !Input"`); deeper contexts win. Give text inputs and tables their own contexts so single-key global shortcuts do not fire while typing. Never reuse an input's context name (`"Input"`) on non-input elements: it disables every `!Input` shortcut there.
- Key bindings resolve before a focused element's raw key handlers, including `capture_key_down`. So bare global keys (arrows, Space) hijack focused trees and tabs, and an ancestor binding (a dialog's Enter mapped to Confirm) beats a focused button's own Enter/Space activation. Reserve the keys a focused widget handles itself with `NoAction` bindings in its own key context. To record a shortcut typed by the user, use a keystroke interceptor (`cx.intercept_keystrokes`).
- Handle Escape and Enter through actions (`on_action(Cancel)`), not raw `on_key_down`, so they bubble predictably. Enter in a text input bubbles into an ancestor dialog's Confirm unless the input or dialog opts out.
- Past a handful of shortcuts, keep one command table (id, default keystroke, context predicate, action constructor) that generates the `KeyBinding`s, menu entries and conflict checks, instead of scattering `bind_keys` calls.
- The keymap has no media keys; use the OS's media-key hooks for those.
- Propagation defaults differ: action handlers stop at the first bubble-phase handler unless it calls `cx.propagate()`; mouse and key event handlers propagate unless they call `cx.stop_propagation()`. A control that handles a shared action (Confirm, Cancel) and still propagates lets the surrounding dialog handle it too; check library controls for `propagate()` calls.
- When a child stops propagation, a parent's bubble handler never runs. If the parent must see the event, use a capture handler guarded by the mouse button. Prefer bubble-phase `on_action` on containers over `capture_action`, which also blocks child menus that use the same action types.
- `KeyBinding` parsing may need an `&App` for the platform keyboard mapper. Validate a keymap in a `#[gpui::test]` rather than a plain unit test.
- Dispatching an action proves dispatch, not that a handler accepted it; assert the resulting state.

## Focus

- Each focusable thing owns a `FocusHandle` from `cx.focus_handle()`, stored in its struct, attached with `.track_focus(&handle)`, and focused with `window.focus(&handle)` (or `handle.focus(window)` depending on version). Implement `Focusable` for views that expose one.
- Make Tab-reachable handles tab stops (`cx.focus_handle().tab_stop(true)` where the version has it). Restore focus to a sane default from `cx.on_focus_lost`.
- Components that create their own keyed focus handle can ignore the caller's `track_focus`. Verify keyboard routing after wrapping a library control.
- Before a menu item's handler runs, return focus to where the menu was opened from. Otherwise a dialog opened by the handler records the closing menu as its return target, and focus is lost when the dialog closes, so app-level actions stop arriving.
- Popovers capture the previous focus when they open: focus the trigger on mouse-down first.
- Restore focus synchronously on close, never from a delayed timer, which can steal focus from a popup opened in between.
- Move focus from event handlers or before the frame, never during prepaint or paint (debug builds panicked when a menu refocused in prepaint).
- A newly mounted element is absent from the previous frame's dispatch tree. Check the actual focus chain before running "focus was lost" recovery.
- GPUI does not scroll a focused descendant into view by default. Reveal it explicitly once per focus change, innermost scroll container first, and include the focus ring's width; rings drawn outside bounds are clipped by `overflow_hidden` or scroll ancestors.
- Show focus rings on keyboard modality only (focus-visible), while pointer clicks still move real focus. On Windows, a repeated `MouseMove` at the same position can arrive after a key press; it must not end keyboard modality.

## Mouse, hover and tooltips

- Interactive handlers (`on_click`, `on_mouse_down`, `on_hover`, `tooltip`, `cursor_*`) need a stateful element: give the `div` an `.id(...)`.
- An element has one hover listener slot in some versions and libraries: a managed tooltip owns `on_hover`, so a second `on_hover` on the same element is silently replaced. Track hover on a child element.
- Build tooltips lazily and reuse one tooltip view per trigger; creating a new entity on every hover churns entities.
- Hover and press fade transitions redraw the owning view for their whole duration; reserve them for a few elements.
- Outside-click dismissal must ignore clicks on nested popups' live hitboxes (submenus painted with `deferred`), or a submenu click closes its parent.
- A nested scroll container at its limit should pass the wheel to its parent; older versions swallowed it.
- Pointer gestures (knob or fader drags, custom splitters) must end when the window deactivates (`cx.observe_window_activation`): the mouse-up can be delivered to another window.
- Custom title bars: call `window.start_window_move()` from `on_mouse_down` on the drag region, unless a child already handled the event. Give title-bar buttons their own hitboxes so the drag region does not swallow their clicks.
- Wheel handlers on elements that cannot scroll should neither consume nor notify on bubbled wheel events.
- `.context_menu(..)` and similar library builders need a stateful (`.id(..)`) element.

## Drag and drop

- Internal drags: `.on_drag(value, |value, offset, window, cx| cx.new(|_| preview))` on the source (the preview is a `Render` view; keep it cheap), `.drag_over::<T>(|style, ..| ..)` and `.on_drop(cx.listener(|this, value: &T, window, cx| ..))` on targets, one typed `on_drop` per payload kind. In the drop handler, call `cx.stop_propagation()` and defer follow-up action dispatch with `cx.defer_in(window, ..)`.
- External files arrive as `ExternalPaths` drops: `.drag_over::<ExternalPaths>(..)` for the hint, `.on_drop(cx.listener(|this, paths: &ExternalPaths, ..| ..))` on the target, `group_drag_over` to light up a larger region. Validate extensions and existence after the drop.
- Use a keystroke interceptor to cancel a drag with Escape, and make the consumed keystroke skip raw key listeners so another component does not also react.
- A drag that commits on release needs drop targets that exist before release: if they appear only during a drag, let a frame render between the move and the release when testing.
