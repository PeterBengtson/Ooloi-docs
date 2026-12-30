# ADR-0042: UI Specification Format

## Status

Implemented

## Table of Contents
- [Context](#context)
  - [Problem Statement](#problem-statement)
  - [Requirements](#requirements)
  - [Existing Patterns](#existing-patterns)
- [Decision](#decision)
  - [Approach](#approach)
  - [Metadata Keys](#metadata-keys)
  - [First-open placement: fit, stagger, and column overflow](#first-open-placement-fit-stagger-and-column-overflow)
  - [Calm: the pace of the interface](#calm-the-pace-of-the-interface)
    - [The principle](#the-principle)
    - [And it never boxes you in](#and-it-never-boxes-you-in)
    - [Every window participates](#every-window-participates)
    - [The pace is chosen: every timing in the interface, by name](#the-pace-is-chosen-every-timing-in-the-interface-by-name)
    - [The two interpolators, and which answers a user act](#the-two-interpolators-and-which-answers-a-user-act)
    - [The breath: one curve for whatever pulses](#the-breath-one-curve-for-whatever-pulses)
    - [A shortened duration is exceptional](#a-shortened-duration-is-exceptional)
    - [Correctness never depends on a duration](#correctness-never-depends-on-a-duration)
    - [When to zero the durations in a test, and when not to](#when-to-zero-the-durations-in-a-test-and-when-not-to)
  - [Dynamic window titles: raw :title vs the :window/title-key fallback](#dynamic-window-titles-raw-title-vs-the-windowtitle-key-fallback)
  - [Modal dialogs: one core, two entry points](#modal-dialogs-one-core-two-entry-points)
  - [Content Builder Pattern](#content-builder-pattern)
  - [Custom cljfx Component Functions](#custom-cljfx-component-functions)
  - [Editor Field Commits: One Event Per Control, Carrying Its Value](#editor-field-commits-one-event-per-control-carrying-its-value)
    - [A control commits once, and the commit carries its value](#a-control-commits-once-and-the-commit-carries-its-value)
    - [A commit carries a change, or it is not a commit](#a-commit-carries-a-change-or-it-is-not-a-commit)
    - [A commit can be refused, and refusing it has two halves](#a-commit-can-be-refused-and-refusing-it-has-two-halves)
    - [Two triggers, one handler — a trigger installed once must not carry per-render data](#two-triggers-one-handler--a-trigger-installed-once-must-not-carry-per-render-data)
    - [The event is named for what happened, not for the mechanism](#the-event-is-named-for-what-happened-not-for-the-mechanism)
    - [A component that builds commit closures requires a dispatch function, and asserts it](#a-component-that-builds-commit-closures-requires-a-dispatch-function-and-asserts-it)
    - [A control either hands its handler to cljfx or invokes it itself, and only the first takes a map](#a-control-either-hands-its-handler-to-cljfx-or-invokes-it-itself-and-only-the-first-takes-a-map)
    - [A spinner commits every click, and a held arrow once](#a-spinner-commits-every-click-and-a-held-arrow-once)
    - [Consequence for undo — one commit is one named step](#consequence-for-undo--one-commit-is-one-named-step)
  - [Per-Window Reactive Renderer](#per-window-reactive-renderer)
    - [Architecture](#architecture)
    - [How it works](#how-it-works)
    - [Window lifecycle hooks: :window/on-open and :window/on-close](#window-lifecycle-hooks-windowon-open-and-windowon-close)
    - [Map events and dispatch](#map-events-and-dispatch)
    - [Boundary invariants](#boundary-invariants)
    - [When to use a renderer](#when-to-use-a-renderer)
    - [Declared atom watches: :window/watches](#declared-atom-watches-windowwatches)
    - [Event Dispatch Pipeline](#event-dispatch-pipeline)
  - [JavaFX Event Phases and the Interactive Control Guard](#javafx-event-phases-and-the-interactive-control-guard)
  - [Nested TitledPanes: Ambiguous Lookup and the Post-Drag Click](#nested-titledpanes-ambiguous-lookup-and-the-post-drag-click)
  - [Architectural Invariants](#architectural-invariants)
  - [Theme-Independent Styling](#theme-independent-styling)
    - [Two Levels of Styling](#two-levels-of-styling)
    - [cljfx Declarative Specs — The Preferred Path](#cljfx-declarative-specs--the-preferred-path)
    - [The setAll() Rule — Include Base Classes](#the-setall-rule--include-base-classes)
    - [AtlantaFX Style Class Reference](#atlantafx-style-class-reference)
    - [CSS Semantic Token Reference](#css-semantic-token-reference)
    - [-style Constants — Semantic Styling via One Namespace, Two Mechanisms](#-style-constants--semantic-styling-via-one-namespace-two-mechanisms)
    - [How many background stops a control paints, and why you must not infer a token from one](#how-many-background-stops-a-control-paints-and-why-you-must-not-infer-a-token-from-one)
    - [Cascade mechanism — inspection point and reference values](#cascade-mechanism--inspection-point-and-reference-values)
    - [Established Usage Patterns](#established-usage-patterns)
    - [Documented Exceptions](#documented-exceptions)
    - [Font Handling](#font-handling)
    - [Theme State Ownership and Propagation](#theme-state-ownership-and-propagation)
    - [Icons — Ikonli Material Design 2](#icons--ikonli-material-design-2)
  - [Command Descriptors (Menu Specialisation)](#command-descriptors-menu-specialisation)
  - [Accelerator Architecture](#accelerator-architecture)
  - [Dynamic Enablement and the Modal Menu Gate](#dynamic-enablement-and-the-modal-menu-gate)
  - [Validation Strategy](#validation-strategy)
  - [Window Manager Integration](#window-manager-integration)
  - [Application startup: window-set, menu, and readiness](#application-startup-window-set-menu-and-readiness)
    - [Platform-split menus](#platform-split-menus)
    - [macOS native integration](#macos-native-integration)
- [Benefits](#benefits)
- [Trade-offs](#trade-offs)
- [Alternatives Considered](#alternatives-considered)
  - [Constructor Functions](#constructor-functions)
  - [Defrecords with Protocol Conversion](#defrecords-with-protocol-conversion)
- [Comparison to Musical Elements](#comparison-to-musical-elements)
  - [Why Musical Elements Use Defrecords](#why-musical-elements-use-defrecords)
  - [Why UI Specs Use Maps](#why-ui-specs-use-maps)
  - [The Pattern](#the-pattern)
- [Integration Points](#integration-points)
  - [With cljfx Rendering](#with-cljfx-rendering)
  - [With Persistence Layer](#with-persistence-layer)
  - [With gRPC/Plugin Communication](#with-grpcplugin-communication)
  - [With Event Handler Resolution](#with-event-handler-resolution)
- [Consequences](#consequences)
- [Related ADRs](#related-adrs)

## Context

### Problem Statement

Ooloi needs a format for specifying UI elements (windows, notifications) that:

1. **Works across boundaries** - Backend and backend plugins must be able to define UI that frontend renders
2. **Supports lifecycle management** - Windows need automatic persistence, event handling, cleanup
3. **Enables plugin independence** - Backend plugins shouldn't need frontend-specific code
4. **Serializes over gRPC** - UI specs from backend/backend plugins must cross network boundary
5. **Integrates with cljfx** - Must work naturally with cljfx's declarative UI approach (backend and frontend plugins)
6. **Handles diverse types** - Persistent windows, auto-dismiss notifications
7. **Supports local plugins** - Frontend plugins can use direct callbacks without serialization

### Requirements

**Functional Requirements:**
- Window lifecycle management (create, track state, save on close, restore on reopen, cleanup)
- Type differentiation (persistent windows, notifications, custom components)
- Backend plugin support (define UI in backend/plugin code, serialize over gRPC, no frontend dependency)
- Frontend plugin support (define UI with direct cljfx, use callback functions or symbolic handlers)
- Event integration (symbolic handlers for serialization, direct functions for local plugins)

**Non-Functional Requirements:**
- Simplicity - obvious how to create UI
- Flexibility - new window types without framework changes
- Type Safety - errors caught early (compile or runtime)
- Debuggability - clear error messages, inspectable data
- Performance - no serialization overhead

### Existing Patterns

**Musical Elements** (Pitch, Rest, Measure):
- Defrecords implementing traits
- Constructor functions with clojure.spec validation
- Hash-consing for performance
- Serialize via protobuf conversion

**Events** (gRPC event system):
- Pure maps (NOT defrecords)
- Namespace-qualified keywords (`:type`, `:piece-id`, `:client-id`)
- Runtime validation via custom functions (`validate-event-structure`)
- Serialize directly over gRPC
- Example: `{:type :piece-invalidation :piece-id "123" :measures [1 2 3]}`

**Design Requirement:**
> "Backend and plugins (both backend and frontend) describe UI using **cljfx maps directly** - no translation layer needed."

**Plugin Context:**
- **Backend plugins**: Send cljfx maps over gRPC with symbolic event handlers (maps)
- **Frontend plugins**: Use cljfx maps locally with direct callback functions or symbolic handlers

Per ADR-0039, all user-facing strings use translation keys (`:window/title-key`, `:text-key`, etc.), resolved by frontend via `(tr key)` at render time.

## Decision

### Approach

UI specifications are **pure Clojure maps** conforming to cljfx structure, augmented with `:window/` namespace-qualified metadata for lifecycle management.

Backend plugins store their configuration as piece settings ([ADR-0016](0016-Settings.md)), and how their settings UI is generated is settled in [ADR-0043](0043-Frontend-Settings.md) §Settings Window rather than here — see [ADR-0003](0003-Plugins.md) §Backend Plugin Settings. Frontend provides all custom windows. Backend-described dialog capability via gRPC is an extensibility point for future use:

```clojure
;; Backend plugin sending a window spec over gRPC (future extensibility)
;; Custom ooloi components referenced by qualified symbol (resolved on the frontend).
{:window/id :plugin-config
 :window/persist? true
 :window/title-key :plugin.config.title  ; → "Plugin Configuration"
 :window/content {:fx/type :v-box
                  :children [{:fx/type :text-field
                              :prompt-text-key :plugin.config.api-key-prompt}  ; future: custom component resolves via tr
                             {:fx/type 'ooloi.frontend.ui.core.cljfx/ooloi-button
                              :text-key :common.save
                              :on-action {:event/type :plugin/save-settings}}]}}

;; Frontend plugin uses var directly (no gRPC boundary, no serialization)
;; and publishes a :window-open-requested event to :window-requests, or builds content nodes via cljfx
{:window/id :local-tool
 :window/title-key :tool.palette.title
 :window/content (cljfx/instance
                   (cljfx/create-component
                     {:fx/type :v-box
                      :children [{:fx/type ooloi-button
                                  :text-key :common.save
                                  :on-action (fn [e] (save-local-data!))}]}))}
```

### Metadata Keys

**`:window/id`** (keyword, required for persistent windows)
- Unique identifier for this window
- Used for state persistence lookup
- Example: `:main-editor`, `:plugin-config`, `:tool-palette`

**`:window/persist?`** (boolean, default true)
- Whether to save/restore window geometry (position, size) across sessions
- Persistent (default): main windows, tool palettes
- Non-persistent: splash screen (`:window/persist? false`), notifications (no Stage)

**`:window/factory`** (keyword, optional)
- Factory-dispatch content source: names a factory registered in the UI Manager's
  `:window-factory-registry` via `register-window-factory!`. The `:window-open-requested`
  pipeline calls that factory with the event's `:window/data` and uses the returned JavaFX
  Node as the window content — one of three mutually-exclusive content sources
  (`:window/content-spec`, `:window/factory`, `:window/spec-fn`); a window declares exactly one.
- The imperative / plugin path: no factory is registered today, so it has no production
  users yet — it exists for backend-described and plugin windows (see Problem Statement).

**`:window/type`** (keyword, optional)
- Semantic classification of the window — *what kind* of window this is. Every window carries
  one: `:piece`, `:instrument-library`, `:palette` for the ambient indicators, and `:dialog` for
  About, Settings, the piece picker and the connect dialog, with `:layout` arriving alongside
  layout windows. `show-piece-window!` sets `:window/type :piece`; `register-window!` stores it
  verbatim on the window-registry entry.
- **The library type names its library.** It is `:instrument-library`, not `:library`: other
  libraries are foreseen — clef libraries and their kind — and each will be its own window with
  its own restorer, so the type names the specific library rather than reserving the general
  term for whichever arrives first.
- It is **not** a content source: the `:window-open-requested` pipeline never reads it, so it
  rides alongside whichever of `:window/content-spec` / `:window/factory` / `:window/spec-fn`
  builds the content. Its purpose is to *query and group* windows by role —
  the UI Manager's by-type registry accessor returns the entries whose `:window/type` is in a
  given set, and `ui-manager/piece-windows` is its `#{:piece}` call; the startup window-set
  gates on `(empty? (piece-windows mgr))` ("no piece window on-screen → open one New"), and
  session restore reopens each window as its recorded type (see §*Two layers: per-window state,
  and session membership*). A companion query reads
  `:window/type` the *other* way — from the **foremost** window:
  `ui.core.active-window/active-piece-id` answers "which piece is the user acting on?" by
  resolving the piece of the currently active window — a `:piece` window's `:window/id` *is* its
  piece-id; a `:layout` window's `:window/piece-id` names its parent piece (so Save reaches the
  piece even from a layout window over it) — or `nil` when no piece-derivable window is foremost.
  It reads the UI Manager's deterministic `:active-window-id` atom (updated by each Stage's
  `focused-listener` on real OS focus-gain), not live focus, so it is a settled value with no
  window-transition race. It is the query the File-menu piece actions (Save / Save As / Close)
  target, and that Close enablement gates on.
- **Distinct from `:window/factory`, and the two never overlap.** `:window/type` answers *what
  the window is* — a classification, read after the window is registered. `:window/factory`
  answers *how its content is built* — a registry dispatch, consumed during construction (and
  `dissoc`ed before registration). They are orthogonal axes: a window may carry both, e.g. a
  factory-built dialog — `:window/factory :plugin-config` (build) + `:window/type :dialog`
  (classification). The factory is keyed by a `factory-key`, never by a `:window/type`.

**`:window/piece-id`** (string, optional — present exactly on piece-**owned** windows)
- Names the piece a window belongs to, for a window that is *not itself* the piece window. A piece
  window needs no such key, its `:window/id` being its piece-id already; a Piece Preferences window
  or a layout window does, and carrying this key is what makes it **piece-owned**
  ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §7, which specifies the category and its
  rules). `register-window!` stores it verbatim on the registry entry.
- **Ownership is expressed as data here rather than through JavaFX parenting, and must be.** A Stage
  has exactly one owner, and on macOS that owner is already the menu-bar host, through which every
  managed window inherits the system menu bar (§*macOS Behaviour*); re-pointing it at the piece
  window would cost the owned window its menu bar. A Stage closed by the toolkit would also bypass
  `close-window!` and so skip geometry persistence, watch removal, renderer unmount and the
  `:window-closed` announcement — the very things centralising the lifecycle exists to guarantee.
- **`close-window!` cascades on it.** Closing a piece window closes every registered window whose
  `:window/piece-id` is that piece, and does so *before* the piece window's own teardown, so each
  owned window is dismantled while the state it watches still belongs to a live window. The cascade
  hangs off the **actual close**, never `:window/on-close-request`: a piece window may prompt before
  closing and the user may cancel, and a cancelled close must not have already closed the windows it
  owns.
- **It does not confer session membership, and does not need to.** Membership is decided by
  `:window/type` against the restorable set (§*Two layers: per-window state, and session
  membership*), and a piece-owned window's type is absent from it, so it never enters the session
  list. It is nonetheless restored: an owned window that was open when its piece was last closed is
  reopened **when that piece opens**, by whichever route — startup restore, File ▸ Open, the picker
  (never the Window menu, which lists only windows already open and merely focuses the one selected)
  — because **the piece window's own registry record** remembers it, alongside the
  interior view state that record already carries. That record is the frontend's, keyed by the
  piece's UUID and local to this machine; nothing about how a user arranged their windows is ever
  written into the piece, which would make one person's desktop everybody's. So it comes back with
  its piece and never without it, and it comes back the same way however the piece was reached; a
  session list, read once at launch, could only manage the first.
  See [ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §7.
- **It is how an owned window reaches the piece's state.** The owned window declares a
  `:window/watches` on the piece window's state atom, found in the registry by piece id; the
  pipeline adds the watch on open and removes it on close. It must **not** take a piece subscription
  of its own — that is client-to-backend, one per client and piece, and its unsubscribe would revoke
  delivery for every other consumer in the client ([ADR-0031](0031-Frontend-Event-Driven-Architecture.md)
  §*Two kinds of subscription*).
- **File-menu commands divide on it.** `active-piece-id` resolves it, so **Save** and **Save As**
  act on the owning piece when an owned window is foremost — the owned window has no save of its
  own, so the command has one available meaning. **Close** does not: it acts on the foremost window
  itself, closing that window and leaving its piece window open.

**First-open position and size** (plain `:x` / `:y` / `:width` / `:height`, optional)
- A window's position and size before any persisted geometry exist are ordinary `:x` / `:y` / `:width` / `:height` in the spec — not `:window/*` keys. `show-window!` merges persisted geometry over them, so they govern only the first-ever open (see §"Established Usage Patterns: Floating windows → Ambient indicators" for how the collaboration palette computes its first-open `:x` / `:y`). There is no dedicated `:window/default-*` key.
- What the spec states is a **request**, not a placement: the UI Manager fits it to the screen and staggers it clear of the windows already there. See §*First-open placement: fit, stagger, and column overflow* below.

### First-open placement: fit, stagger, and column overflow

A first-open position and size are what a window **asks for**. What it gets is that request fitted to
the screen and moved clear of the windows already on it. This is one mechanism for every window kind,
applied by the UI Manager, so no window module carries placement logic of its own and a new window
kind inherits the behaviour by declaring a position at all.

Given a requested origin and a default size, placement proceeds thus:

1. **Candidates cascade from the origin.** The *n*-th candidate position is the origin offset by
   `n × (stagger-step, stagger-step)`, for `n = 0, 1, 2 …`.
2. **Every candidate is fitted to the screen.** The width and height are trimmed so the window's right
   and bottom edges stay within the screen's visual bounds. A window therefore becomes effectively
   smaller the further down and to the right it is placed, and — this being unconditional rather than
   part of the collision path — a window at `n = 0` whose default size would overhang the screen is
   trimmed just the same. **No resizable window ever opens with an edge off-screen.**

   **A non-resizable window is never trimmed.** `:window/resizable? false` says the size is
   code-controlled — the window is sized to hold its content — so shrinking it does not make it fit,
   it makes it wrong, cutting off the very thing it was sized for. This is the same reason
   `show-window!` refuses to restore a *persisted* size for such a window, and the two refusals are
   one rule seen twice: nothing outside the spec may resize a window that declares it cannot be
   resized. The consequence for placement is that such a window cannot shrink its way down a
   diagonal — a candidate takes it at full size or not at all — so its cascade is more limited than a
   resizable window's and reaches the give-up arm sooner. One that fits nowhere overhangs, which is
   the honest outcome: a window larger than the screen and forbidden to shrink has no placement that
   is both on-screen and correct, and showing it whole is the lesser failure.
3. **A candidate already occupied is passed over.** Coinciding with the position of any window
   currently on screen — not merely one of the same kind — advances *n*.
4. **A column that runs out overflows to the next.** When the fitted size has fallen below
   `minimum-size-fraction` of the size the window asked for, there is no usable room left down this
   diagonal, so placement returns to the origin's y with `n = 0` and the x advanced by `column-step`,
   and repeats from there.

   **The floor is relative to the request, not absolute, and not relative to the screen.** "Too small
   to be worth opening here" is a property of the window rather than of the display: a confirmation
   dialog and a score window disagree entirely about whether 400 × 300 is usable, and an absolute
   figure is wrong at both ends — on a large display it lets a window shrink far below what it asked
   for before overflowing, and on a small one it can exceed what a small window wanted in the first
   place. A window states the size it needs by requesting it; the fraction says how much of that it
   may lose and still be worth placing. This needs no constant tuned per display and differs per
   window kind for free.
5. **When there is no room left at all, the request stands.** Columns march rightwards and are
   themselves fitted, so each is narrower than the last, and eventually none can hold a window of the
   minimum size. Placement then stops looking and returns the **requested origin**, fitted to the
   screen but unstaggered.

**That last step is what makes placement terminate, and it is not a detail.** Without it the search
has no end: a column too narrow for the minimum triggers an overflow, and the next column is narrower
still, so the condition that ends one column creates the next. A window opened on a full screen would
hang the application rather than appear. Giving up returns the one position always available — the one
that was asked for — and the visible consequence is that windows overlap once the screen is full,
which is what a full screen means and what every desktop does. Staggering is a courtesy for the common
case, not a guarantee to be preserved at the cost of opening the window at all.

**Persisted geometry is exempt from all of it.** A window the user has moved or resized comes back
exactly where they left it — never staggered, never trimmed, however many windows share that position.
Placement applies to a *first* open, and the stagger exists precisely to give a window with no
remembered place one that does not hide its predecessor; a remembered place is the user's own decision
and is not second-guessed. This is why the merge order in `show-window!` matters: placement computes
the request, persisted geometry overrides it.

The mechanism and its constants belong to the UI Manager, beside `show-window!`, which is their only
reader. They are deliberately *not* housed with the screen-edge insets the floating surfaces share:
those are read by several independent surfaces, whereas placement is performed in exactly one place
and a window kind that wants it declares a position and receives it. A separate home would be
indirection with no second consumer.

| Constant | Value | What it governs |
|---|---|---|
| `stagger-step` | 22.0 on macOS, 20.0 elsewhere | The per-candidate offset, applied in both axes, so successive windows cascade down and to the right in the host platform's manner |
| `column-step` | 200.0 | The x advance when a column is exhausted; large enough that the new column reads as a separate run rather than a continuation of the old |
| `minimum-size-fraction` | 2/3 | How far a window may be trimmed before its column counts as full — as a fraction of **the size that window asked for**, not an absolute |

**The step follows the host platform, and has two arms rather than three.** macOS cascades at 22
points and Windows at 20, so each is matched. Linux is given the Windows value, not one of its own,
because there is nothing there to match: on Linux window placement belongs to the window manager
rather than to the toolkit, and the managers differ from one another — several place windows centred
or by a fit-finding heuristic and cascade not at all. A third constant would encode a convention that
does not exist. The platform test is `ooloi.shared.platform/macos?`, never a raw
`System/getProperty` read.

Placement measures against the **primary screen's visual bounds** — the usable area, excluding the
menu bar and dock — as the floating surfaces do.

**`:window/style`** (keyword, optional)
- JavaFX StageStyle: `:decorated` (default), `:undecorated`, `:transparent`, `:utility`
- Example: `:undecorated` for splash screen and About window
- When `:transparent` is chosen, `build-window!` automatically sets the Scene fill to `Color/TRANSPARENT`. This is the natural inference for the TRANSPARENT style (otherwise the Scene's default opaque fill would defeat the purpose of choosing TRANSPARENT). Used by floating palettes (see §"Established Usage Patterns: Floating windows") to render a non-rectangular shape with a transparent surround.

**`:window/resizable?`** (boolean, default true)
- When `false`, calls `(.setResizable stage false)`. Use for fixed-size windows like the splash screen, the About window, and floating palettes.

**`:window/always-on-top?`** (boolean, default false)
- When `true`, calls `(.setAlwaysOnTop stage true)`. The window stays z-ordered above other application windows.
- Always-on-top affects z-order only, not keyboard focus — the window does not steal focus while idle.
- Used by floating palettes (currently the collaboration palette; future tool palettes and inspectors) so the indicator remains visible while the user works in piece or instrument-library windows.

**`:window/preserve-previous-focus-on-open?`** (boolean, default false)
- When `true`, `show-window!` captures the currently-focused window via the UI Manager's focus tracking, calls `.show()` on the new stage, then `fx/run-later!`s a `(.requestFocus previous-stage)` so opening the window does not steal focus from the user's current input context.
- JavaFX has no `Window.setFocusable(false)`; this restore-on-open pattern is the JavaFX-idiomatic workaround for windows that must appear without disrupting an in-progress typing/editing flow.
- Click-driven focus changes after open are normal Stage behavior — once the window is open, clicking into it (e.g., a text field, an icon button) takes focus as usual.
- **The window genuinely takes focus on the way past, and this has a consequence.** Because JavaFX cannot show a Stage without activating it — `Window.focusedProperty` is read-only, `setFocused` is package-private, and there is no `setFocusable` or `setAutoRequestFocus` — the restore-on-open pattern is *show, take focus, hand it back*. The focus-gain is real, so the window's `focused-listener` fires like any other's. The UI Manager therefore **excludes windows declaring this key from its focus-order record**, the ordering that decides which window is brought forward when the foremost one closes. Without that exclusion an ambient indicator would sit in the record directly behind whatever regained focus, and the next close would raise and focus the indicator instead of a real window.
- **The declaration is per window, not per category.** Nothing in the mechanism knows what a "palette" is. A window that must not disturb an in-progress editing flow declares the key and is excluded from the focus order; a window that legitimately wants focus — a palette carrying a search field, say — simply omits it and behaves like any other window, entering the focus order and being eligible to come forward on a close. Both remain possible by construction, and no category-level rule should be introduced that forecloses either.
- Used by floating palettes. The collaboration palette declares it. Whether any given tool palette declares it follows from whether that palette needs keyboard focus of its own — an icon palette (noteheads, accidentals) has no reason to take focus away from the score, while one with a text field does.

**`:window/draggable?`** (boolean, default true)
- Consulted only for **chrome-less** windows (`:window/style :transparent` / `:undecorated`). A chrome-less window has no native title bar, so `register-window!` synthesises whole-body window dragging — unless this key is `false`. Decorated windows ignore the key entirely; the OS title bar moves them.
- The opt-out (`false`) is for transient chrome-less windows that must not be repositioned. The splash screen sets it; ambient indicators (the collaboration palette) leave it at the default and are draggable.
- See §"Established Usage Patterns: Floating windows → Ambient indicators" for the drag gesture itself (grab-offset translation, click/drag threshold, interactive-control guard).

**`:window/title-decorators`** (vector of maps, default `[]`)
- Generic title-decoration mechanism, part of the standard `show-window!` machinery, auto-provided to every Ooloi window. A window opts in by declaring decorators; the default empty vector means no prefix.
- Each entry: `{:glyph "<char>" :watches [atom1 atom2 ...] :predicate (fn [v1 v2 ...] boolean)}`. The predicate's arity matches the number of `:watches` (each value passed in declaration order — the dereferenced contents at the moment of evaluation). The UI Manager adds a watch on every entry in `:watches`; on any change, re-evaluates predicates and concatenates the glyphs of those returning truthy (in declaration order), prefixing the result to the window's **base title**.
- The base title is a window's current display name when one is set imperatively via `set-window-title!` (a dynamic, non-`tr` title — e.g. a piece window showing the piece's `:title` or its filename), else the tr-resolved `:window/title-key` (a fixed or fallback title). One composer (`compose-window-title`) serves both cases: `set-window-title!` stores the raw display name and feeds the composer (it no longer sets the Stage title directly), and the decorator watches re-apply through the same composer — so a **dynamic-title** window carries glyphs exactly as a fixed-title one does. This is what lets the piece window's `●` ride its ever-changing name.
- The predicate may consult additional state beyond its arguments (closing over `sys-atom`, helpers, etc.) — the `:watches` declaration is *what triggers re-evaluation*, not necessarily *what the predicate reads*. The decoupling lets a predicate be a function of broader system state while keeping the watch surface narrow.
- The locale-change pipeline (already re-applying titles via `tr`) composes with this — the decorator prefix is re-prepended after each tr re-resolution.
- Spec authors do not invent ad-hoc title prefixes; they declare decorators, and the UI Manager handles re-application on state change.
- See "Established Usage Patterns: Window state glyph paradigm" below for the established glyph alphabet (`●` dirty, `⇄` shared) and ordering convention. The semantics of *when* a window is "shared" (the predicate body) are domain-specific and documented in ADR-0036 §"Per-Window Indicators and Floating Palette."

**`:window/menu-bar`** (JavaFX MenuBar, optional)
- Pre-built MenuBar instance to attach to the window's VBox root
- On macOS with `:use-system-menu-bar true`, the bar integrates with the system menu

**`:window/content`** (JavaFX Node, optional)
- Content node to add to the window's VBox root with `VGrow/ALWAYS`
- Produced by content builder functions (see Content Builder Pattern below)
- When neither `:width` nor `:height` is specified, the Scene sizes itself from content

**`:window/title-key`** (keyword, optional)
- ADR-0039 translation key resolved via `tr` at render time for the window title
- Example: `:window/title-key :window.tool-palette.title` → title "Tools"
- When present, overrides any `:title` value in the spec

**`:window/modality`** (keyword, default `:none`)
- Declares the window's JavaFX modality: `:none` (default, non-modal) or `:application-modal` (blocks input to all other Ooloi windows while shown).
- Keyword-valued (not boolean) so a future modality kind (e.g. window-modal, once multiple piece windows exist) is a non-breaking *addition* — a new value plus one branch — not a boolean→keyword contract migration. Only the values with consumers now are built.
- `build-window!` translates `:application-modal` → `.initModality APPLICATION_MODAL` before the Stage is shown; `:none`/absent leaves JavaFX's default (`NONE`). Interop stays confined to the boundary files (`window.clj` / `ui_manager.clj`).
- Modality is a **window property**, not a separate UI type — a modal is a window with `:window/modality`, opened through the same `show-window!` pipeline as any other window. A modal window additionally receives an owner and non-persist/non-resizable defaults — see "Modal dialogs: one core, two entry points" below.

**`:title`** (string, optional)
- Raw JavaFX Stage title string, passed directly to `Stage.setTitle()`
- This is the **low-level target** that `:window/title-key` resolves into — `build-window!` calls `(tr title-key)` and places the result in `:title`
- `:window/title-key` takes precedence: if both are present, the resolved translation replaces `:title`
- Spec authors must use `:window/title-key` for all titles — all user-facing strings must be localisable per ADR-0039
- No production code passes hardcoded UI strings via `:title`; static window titles go through `tr-declare` + `:window/title-key`. (Titles that track *user data* — the piece name — are set as raw text through `set-window-title!`; see "Dynamic window titles" below.)

### Calm: the pace of the interface

Where a window opens is settled above. The pace at which it arrives and leaves is settled here, and it
is a design position rather than a default.

#### The principle

**The principle.** The person using this software is a musician trying to think about music, and every
uninvited visual element is a small interruption of that thinking. So the interface does not perform its
capabilities: nothing appears unbidden, nothing flashes, nothing demands acknowledgement. When Ooloi has
something to say it informs and withdraws, organically and gently. This is not minimalism as a style
choice, and it is not decoration — it is a constraint on behaviour, and the timings below are its
measure.

#### And it never boxes you in

**And it never boxes you in.** The same regard for the user's attention forbids taking it hostage.
Ooloi does not freeze while it works: a long import or a large save proceeds while the composing
carries on around it, and the undo chain may change under an open menu, because time here does not
wait to be asked. A preference takes effect as it is made rather than on the far side of an OK
button. A control that refuses a value says so and lets the user go, rather than holding focus until
what it holds is acceptable. Where a question genuinely has to be answered — whether unsaved work is
to be discarded — it is asked, and that is the exception the rule tolerates rather than the pattern
it is built from.

#### Every window participates

**Every window participates.** A window fades in when shown, fades out when closed, and dims when it
loses focus. This is foundational rather than per-window: no kind opts out, the splash screen included,
and the same is true of the surfaces that are not windows — a notification's slot grows and collapses,
and an ambient indicator's glyph breathes on a continuously varying cycle with **no metronome cadence**
([ADR-0036](0036-Collaborative-Sessions-and-Hybrid-Transport.md) §*Per-Window Indicators*). One
atmosphere, not a set of local choices.

#### The pace is chosen: every timing in the interface, by name

**The pace is chosen.** The window constants live in one place, `window-transitions`, and apply to every
window: `window-fade-in-ms` **1000**, `window-fade-out-ms` **2000**, `window-focus-gain-ms` and
`window-focus-loss-ms` **150** each, and `window-focus-dim` **-0.15** while unfocused. A close is
deliberately slower than an open. The notification constants sit with the notification lifecycle in the
UI Manager and follow the same rule: a slot grows over `entrance-height-ms` **700** while its
notification fades in over `entrance-fade-ms` **1000**; it remains for `notification-dismiss-ms`
**10000**, long enough to be read without being waited on; and it fades out over `exit-fade-ms` **3000**
while its slot collapses over `exit-height-ms` **1500** — slowly enough not to snatch itself away. The
splash screen is held for `min-splash-ms` **2000** however quickly the system starts, so a fast launch
does not flash past. A form control refusing a commit answers with the rejection signal, whose two
constants sit with it in `rejection`: it arrives over `rejection-fade-in-ms` **300** and leaves over
`rejection-fade-out-ms` **10000**, the same span the notification beside it is readable for, so the two
are one gesture rather than two of different lengths. These are the interface's pace, not tuning
parameters, and they are not shortened to make anything feel faster.

#### The two interpolators, and which answers a user act

**The two curves are chosen by category, not by speed.** `organic` is for what arrives or leaves of
its own accord; `organic-snap`, which reaches its value sooner and still settles gently, is for what
answers something the user has just done. Focus gain takes the second at 150 ms, and the rejection
signal takes it too — a refusal answers a user act, so it arrives promptly, and then withdraws on the
first curve because by then nothing is demanding anything. Both live in `window-transitions` and are
public for that reason: a second copy of their control points elsewhere is how an atmosphere stops
being one.

#### The breath: one curve for whatever pulses

**Whatever pulses to show a state breathes on one curve.** It is a third category beside the two
above: what neither arrives nor answers, but continues. The collaboration palette's glyph breathes on
it ([ADR-0036](0036-Collaborative-Sessions-and-Hybrid-Transport.md) §*Per-Window Indicators*), and so
does a selection on the score page, in the glyph's colour as the active theme gives it
(§*Theme-Independent Styling*). Each breath runs from where the last one ended to a level drawn
afresh, uniformly, from the element's band, over a duration drawn afresh, uniformly, from
`breath-min-duration-ms` **1800** up to `breath-max-duration-ms` **3200**, eased by JavaFX's
`Interpolator/EASE_BOTH`, which accelerates over the first fifth of the breath and decelerates over the
last; the next breath begins as one ends. No two breaths are therefore alike: a rise and a fall differ in
length and in depth, and a breath may go on rising or falling where the last one did. That is what gives
the pulse its organic quality and denies it a metronome cadence. Only the band belongs to the element:
the collaboration glyph's opacity runs from `breath-min-opacity` **0.1** to `breath-max-opacity`
**1.0**, its first breath setting out from full; a selection's band belongs to the selection's
appearance. The constants and the cycle (`next-breath-cycle`, `play-breath-cycle!`) live with the
palette's breath in the UI Manager.

#### A shortened duration is exceptional

**A shortened duration is exceptional and states its reason where it is applied.** The application has
one such exception, and it is the model for any other: the Quit save pass floors `window-fade-out-ms` at
`quit-fade-out-ms` **500** for its duration, because the pass waits for each piece's window to finish
before bringing the next one forward and asking about it, and at the full duration that reads as dawdling
when the application is on its way out. It is applied as a **floor, never a ceiling**, so a caller that
has already set a shorter fade keeps it, and it is restored however the pass ends.

#### Correctness never depends on a duration

**Correctness never depends on a duration, and that is what keeps the pace free to change.** Nothing in
the window lifecycle is sequenced by elapsed time: a window's teardown waits for its own fade to finish
*and* for every window it owns to finish closing, each reporting completion, rather than for any computed
interval. An interval derived from an animation length is a fact about that animation rather than about
the ordering it stands for, and it becomes wrong — silently — the moment the animation changes. See
§*Window Manager Integration* and [ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §7, where a
piece and every window it owns fade out together and vanish as one object.

#### When to zero the durations in a test, and when not to

**`with-zero-animation-times` removes the thing under test, if the thing under test is the ordering.**
Zeroing the durations is the right tool for a fact whose subject lies elsewhere and which should not wait
for animations, and the combined-application harness applies it by default for exactly that reason. But a
zero-duration fade collapses the interval in which an ordering defect can exist — an owned window's close
completes *inside* its owner's, so an ordering that is wrong at 2000 ms looks right at zero. A fact whose
subject *is* the sequencing therefore runs at the real durations and says so in its own comment.

### Dynamic window titles: raw `:title` vs the `:window/title-key` fallback

The two title keys above set a window's title **once**, at build. A window whose title must
*track domain state* — the piece window, titled by the piece's name — instead uses
`ui-manager/set-window-title! [manager window-id title fallback-key]`, which chooses between the
two mechanisms by whether `title` is blank:

- **Non-blank** (e.g. `"Sonata"`): the piece's name is **raw text**, set verbatim via `:title`
  and never translated. The registry entry's `:title-key` is *cleared*, so the locale pipeline —
  which re-resolves `:window/title-key` windows on a locale change — leaves it untouched: "Sonata"
  stays "Sonata" in every locale.
- **Blank** (`""`, a freshly created piece): the title falls back to `fallback-key`
  (`:window.untitled-piece.title` → "Untitled"), tr-resolved, and the entry *keeps* that
  `:title-key`, so the locale pipeline re-translates it on a locale change.

The rule, then: **`:title` is raw text; `:window/title-key` is a translation key — two distinct
mechanisms, two distinct keys.** A locale change re-resolves the tr fallback but never a raw name.
This is consistent with ADR-0039, not an exception to it: the piece *name* is user data, not a UI
string, so it is correctly raw; only the "Untitled" fallback is a UI string, and that is localised.
The piece window re-applies its title on open and on every `:piece-structure-changed` refetch — a
watch on the window state calls `set-window-title!` — so `set-title` (a structural change, ADR-0052)
updates the window title live. What that watch passes as the `title` argument is not the raw `:title`
alone but a derived **display name**: the raw `:title` when set, else the recorded **filename** with
its `.ooloi`/`.ool` extension stripped ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a
surfaces that filename as a virtual `:filename` in the projection), else blank — so the "Untitled"
fallback resolves only when a piece has neither a name nor a saved location. A first Save therefore
retitles the window from "Untitled" to the filename stem even while `:title` is still blank. The piece window's title — this display name plus its `●`/`⇄` decorators — is specified in [ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §5.

### Modal dialogs: one core, two entry points

A modal is a window with `:window/modality` ≠ `:none`. Every modal Stage is built by the same core (`build-window!` + owner chain + modal defaults); there are two entry points, distinguished by **control flow**, not by modality:

- **Async / registered — `show-window!`.** The normal path. Opens a managed, non-blocking window (modal or not), registered in the window-registry with geometry persistence and lifecycle events; returns the Stage. Used by every managed dialog, including the "Connect to other Ooloi…" modal. A window opened via `:window-open-requested` with `:window/modality :application-modal` is registered, application-modal, and owned.
- **Blocking / transient — `show-modal!`.** A synchronous "ask, then continue" path: builds a transient modal Stage (not registered), shows it via `.showAndWait`, and returns the outcome when dismissed. Its sole consumer is `show-confirmation!` (a message + OK/Cancel button bar → boolean, plus an optional third button that returns a caller-supplied non-boolean value). There is exactly one modal node type — a `Stage`; the former cljfx `:alert` / `javafx.scene.control.Dialog` path is removed.

**Naming note.** The axis distinguishing the two entry points is *blocking vs async*, not *window vs modal* — `show-window!` already shows modals. `show-modal!`'s name foregrounds modality rather than its actual nature (blocking, transient, synchronous-return), so a future revision may rename it to a "blocking dialog" name. The name is retained for now to avoid churn; the operative distinction is the one stated here.

**Owner chain — a modal is always owned.** Per the JavaFX `Stage` contract an owned stage stays on top of its parent and iconifies/closes with it; an ownerless `APPLICATION_MODAL` still blocks input but loses stay-on-top-of-parent and iconify-with-parent and can render *behind* another window (JDK-8222456). Owner selection is therefore a z-order/parenting concern on **every** platform — not, as the legacy macOS `initOwner` was, only the menu-bar-inheritance concern. The shared helper `select-owner-stage` resolves the owner through a fallback chain, taking the first hit:
1. the **focused managed window** (the window the user is acting in; always-on-top decorations never qualify, because they never take keyboard focus);
2. **macOS only** — the menu-bar-host "mother" Stage (guarantees a macOS modal is never ownerless);
3. **Windows/Linux only** — any showing, non-always-on-top managed window (last resort, when nothing is focused and there is no mother window).

Always-on-top windows (e.g. the collaboration floating palette) never qualify as a modal's owner on any platform — owning a modal to a decoration that opens and closes on its own would tie the modal to the wrong lifecycle.

**Modal defaults.** A modal window defaults to `:window/persist? false` and `:window/resizable? false` (each overridable per spec), applied before `show-window!`'s persistence read so a modal neither restores nor saves geometry — a prompt that never drifts.

**Interruptible background work.** An async modal that runs an operation the user must be able to cancel mid-flight uses `run-interruptible!` in `ooloi.frontend.ui.core.modal-window`. It runs a supplied work fn off the JAT on the shared Claypoole pool, drives an `:in-flight?` flag in the dialog's state atom (so the spec can show a spinner and disable controls), wires a Cancel to a canceller the work registers, and on completion delivers the work's **raw** return value to `:on-result` (or calls `:on-cancelled` if cancelled). It is operation-agnostic — it knows nothing about what the work does, how to interrupt it, or how to classify the result; the consumer supplies the work, its canceller, and the result interpretation. Work that registers no canceller is simply non-interruptible.

### Content Builder Pattern

UI elements that need custom content — splash screens, About windows, piece windows, settings windows — follow the **content builder pattern**. A private content function constructs the content; the public `show-*!` function materialises it and publishes a `:window-open-requested` event to `:window-requests`. The UI Manager subscriber handles everything else: Stage creation, theming, registry, platform concerns.

```clojure
;; about.clj — private spec function returns a cljfx description map
(defn- about-content-spec [manager]
  ;; Returns a cljfx description map — materialised by show-about! via create-component/instance
  {:fx/type :stack-pane
   :children [... {:fx/type cljfx/ext-on-instance-lifecycle
                   :on-created (fn [btn]
                                 (.setOnAction btn
                                   (reify EventHandler
                                     (handle [_ _]
                                       (eb/publish! (:event-bus manager) :window-requests
                                         [{:type :window-close-requested :window/id :about}])))))
                   :desc (ofx/ooloi-ok-button {})}]})

(defn show-about! [manager dispatch-fn]
  (eb/publish! (:event-bus manager) :window-requests
    [{:type             :window-open-requested
      :window/id        :about
      :window/content   (cljfx/instance (cljfx/create-component (about-content-spec manager)))
      :window/title-key :window.about.title}]))

;; system.clj — one-line delegation
show-about-fn (fn [] (about/show-about! mgr dispatch-fn))
```

**The contract:**
- The content function is private (`defn-`). The public API is `show-*!`.
- A private `*-spec` function returns a cljfx description map; `show-*!` materialises it
  via `cljfx/create-component` + `cljfx/instance`.
- The content function never imports Stage, Scene, or StageStyle.
- The materialised Node is placed in `:window/content` in the `:window-open-requested` event.
- The UI Manager handles Stage creation, theming, registry tracking, and platform behaviour (e.g. `initOwner` on macOS).

This pattern ensures all windows go through the same path regardless of their content complexity.

### Custom cljfx Component Functions

cljfx supports **functions as `:fx/type` values**. Ooloi uses this mechanism to define a library of custom component functions in `ooloi.frontend.ui.core.cljfx`. Each function:

1. Receives an Ooloi-enriched props map (with `:text-key`, layout conventions, Ooloi-specific keys)
2. `dissoc`s Ooloi-specific keys so they don't leak to cljfx
3. Resolves Ooloi keys to standard cljfx values (`:text-key` → `:text` via `(tr text-key)`, etc.)
4. Passes all other props through unchanged (`:style-class`, `:disable`, `:on-action`, etc.)
5. Returns a standard cljfx description map

```clojure
;; Definition — pure function, map → map. The guard is the first thing it does.
(defn ooloi-button [{:keys [text-key raw-text] :as props}]
  (assert-locale-discipline! "ooloi-button" props)
  (-> (dissoc props :text-key :raw-text :locale)
      (assoc :fx/type :button
             :text (or raw-text (tr text-key))
             :min-width 90.0)))

;; A keyed label — the standard. The key names the string; the locale busts the cache.
{:fx/type ooloi-button
 :text-key :common.save
 :locale   @tr/current-locale}

;; A string that is not a key — a piece name, a filename, a host:port, a message already
;; composed with parameters. No locale can re-resolve it, so none is passed.
{:fx/type ooloi-label
 :raw-text (str host ":" port)}

;; Composite component — encapsulates layout convention
{:fx/type ooloi-button-bar
 :children [{:fx/type ooloi-ok-button  :locale @tr/current-locale}
            {:fx/type ooloi-cancel-button :locale @tr/current-locale}]}
```

**The text mechanism is a two-way decision, driven by what the string *is*.** Either it is a **static translation key** — passed as `:text-key`, resolved inside the formatter, with `:locale @tr/current-locale` as the cache-buster — or it is **not a key at all**, and is passed as `:raw-text`. The second arm covers user data (a piece name, a filename), runtime values (a `host:port`), and messages already composed with parameters (`(tr :k {:n n})`, a notification, a confirmation). `:locale` re-resolves a *static keyword key* and can do nothing to an already-composed string, so `:raw-text` is structurally required rather than vestigial.

There is no third arm. A call site that resolves a static key itself — `:raw-text (tr :some.key)` — works, because a re-render recomputes the string, but it spells a keyed label in the idiom reserved for non-keys. Ooloi carries none.

**Two guards make the decision unavoidable.** Every formatter that resolves a caller-supplied `:text-key` and is re-invoked by cljfx diffing asserts both:

- **`:text-key` without `:locale` throws.** The key is resolved inside the formatter, so it is re-resolved only when cljfx re-invokes it — which happens only on a changed prop. A key with no locale beside it is a stale label waiting for a language change, and nothing can detect it by reading a spec or a rendered node: the formatter yields a finished string either way.
- **`:raw-text` with `:locale` throws.** A contradiction rather than a redundancy: the string is already resolved, and the call site has misread which arm it is in.

The guarded formatters are `ooloi-button`, `ooloi-label`, `ooloi-checkbox` and `ooloi-vscroll-pane`. The menu formatters (`ooloi-menu-item`, `ooloi-menu`, `ooloi-command-item`) and `ooloi-notification` are outside the mechanism: menus are refreshed by `refresh-dynamic-items!` and a notification is materialised once by the UI Manager, so nothing re-invokes them on a changed prop and a cache-buster there would be a prop that can do nothing.

**Why this matters for the ADR-0042 vision:** The spec format requires that backend plugins describe UI using keyword-based specs over gRPC — no frontend-specific code, no `tr` calls. The custom component functions are the resolution mechanism: a plugin writes `{:fx/type ooloi-button :text-key :some.key}`, and `tr` runs at render time on the frontend where the locale is known.

A plugin cannot supply `:locale`, and must not: the locale is frontend state, and [ADR-0039](0039-Localisation-Architecture.md) makes the backend locale-free by construction. **The frontend therefore injects it at the boundary**, when it materialises a plugin-supplied spec — walking the spec tree and adding `:locale` wherever a `:text-key` appears without a `:raw-text`, which is the guards' rule inverted. Two properties are required of that injection: it happens during **spec evaluation**, so each render carries the locale then current rather than the one the spec arrived with; and it is **recursive**, because a plugin spec is a tree whose nested formatters need it too.

**One boolean control.** Per the one-method principle, application code never uses a raw `:check-box`; the `ooloi-checkbox` formatter is the single boolean control (resolves `:text-key` via `tr`, accepts `:locale`, omits its label when an enclosing `ooloi-labelled-field` supplies one). A checkbox — most compact, pure cljfx spec, consistent with the dense control vocabulary — is the boolean paradigm, not a toggle switch (see [ADR-0043](0043-Frontend-Settings.md)).

**Testing:** Custom component functions are pure — testable without JavaFX:

```clojure
(fact "ooloi-button resolves text-key and sets min-width"
  (ooloi-button {:text-key :button.ok :locale :en-GB})
  => (contains {:fx/type :button :text "OK" :min-width 90.0}))

(fact "ooloi-button passes through arbitrary props"
  (ooloi-button {:text-key :button.ok :locale :en-GB :style-class ["accent"] :disable false})
  => (contains {:style-class ["accent"] :disable false}))
```

**One-method principle:** Application code never uses raw `:fx/type :combo-box`, `:text-field`, or bare `:button` directly. Every control type has a corresponding formatter. This means the `:style-class` setAll() complexity (see below) is contained in exactly one place — the formatter function — and call sites cannot accidentally strip a base class.

These formatters exist specifically for dense form controls:

| Formatter | Encapsulates |
|-----------|--------------|
| `ooloi-dense-combo-box` | `["combo-box" "combo-box-base" Styles/DENSE]` style-class set; with `:choices`, handles keyword↔label translation (see below) |
| `ooloi-dense-text-field` | `["text-input" "text-field" Styles/DENSE]` style-class set |
| `ooloi-dense-numeric-field` | `ooloi-dense-text-field` narrowed to six columns and given `:min-width :use-pref-size`, so a compressed row cannot shrink the field below the width that shows its value. The one way to describe a numeric input; also the home for locale-dependent number formatting should it ever be wanted (the value is invariant today) |
| `ooloi-search-field` | `ext-instance-factory` wrapping AtlantaFX `CustomTextField` + `["text-input" "text-field" "custom-text-field" Styles/DENSE]`; muted magnifying glass icon visible only when empty |
| `ooloi-icon-button` | `ext-instance-factory` wrapping `FontIcon` + `["button" Styles/FLAT]` |

The complete component inventory is in the `ooloi.frontend.ui.core.cljfx` namespace.

**`ooloi-dense-combo-box` uses a custom lifecycle, not the `:combo-box` keyword.** The standard cljfx ComboBox lifecycle has no `:prop-order`, so `advance-composite-component` iterates its ~17 inherited props in hash-set order — non-deterministic. When both `:items` and `:value` change simultaneously (as they do on every locale switch), hash ordering may apply `:value` first. JavaFX's SelectionModel then fails to match the new value against the old items list, clears the selection, and the ComboBox shows blank. The custom lifecycle adds `:prop-order {:items 0 :value 1}`, guaranteeing `:items` is applied first on every advance. This is why the one-method principle matters here beyond style-class safety: the formatter enforces the correct lifecycle, not just the correct CSS classes.

**Keyword↔label translation with `:choices` (cell factory pattern).** When a ComboBox represents a set of named options (language filter, sort order, transposition direction), `:choices` is the standard pattern. Callers provide a map of `keyword → tr-key-or-string`, keyword `:items` and `:value`, and receive keywords back in `:on-value-changed` via `:fx/event`:

```clojure
{:fx/type  ofx/ooloi-dense-combo-box
 :choices  {:all :instrument-library.language.all
            :de  :instrument-library.language.german
            :fr  :instrument-library.language.french}
 :items    [:all :de :fr]
 :value    :de
 :locale   locale                        ;; cache-buster: forces re-render on locale change
 :on-value-changed {:event/type :my-event}}
```

The formatter uses cljfx's **cell factory pattern** internally: `:button-cell` (a function returning a describe map) controls how the selected value displays, and `:cell-factory` `{:fx/cell-type :list-cell :describe fn}` controls how dropdown items display. Items remain as keywords throughout — no string translation or reverse lookup. The `:on-value-changed` handler receives the keyword directly as `:fx/event`.

This is the idiomatic cljfx approach for non-string ComboBox items. It preserves map event handler dispatch (cljfx merges `:fx/event` into the map and dispatches), works with the `:locale` cache-buster (new cell factory functions capture the current `tr` on re-render), and keeps specs at the data level (keywords transport over gRPC).

Without `:choices`, all props pass through unchanged (for cases where items are already strings or the caller manages display directly).

### Editor Field Commits: One Event Per Control, Carrying Its Value

Editor components — the entity editors and the field rows they are built from — are reused by more
than one window, and the windows that mount them hold their data differently: one owns the records it
edits, another holds a projection of state owned elsewhere. These rules make a control's edit
intelligible to any of them without the control knowing which it is in.

#### A control commits once, and the commit carries its value

The event is
`{:event/type :<entity>-field-changed :id <entity-id> :field <field> :value <v>}`, where `:value` is
already of the field's own type — a String from a text field, a parsed number from the numeric field,
an Integer from a spinner. A field whose value is one half of a larger one names its half in the event
rather than assembling the whole. The mounting window therefore holds **no per-field state**: there is
nothing to accumulate between a keystroke and a commit, and nothing to reconcile if the commit never
comes.

The rejected alternative was two events per field — a keystroke event carrying the text, and a blur
event meaning *committed* that carried nothing. Nothing better was available at the time:
`:on-focused-changed` is a property listener, and cljfx discards the observable, so a blur handler
receives a bare boolean with no route back to the control that lost focus. The consequence was an
accumulator per mounting window and a validation pass on every character typed. Placing the value in
the commit removes both, and removes them for every window that mounts an editor rather than for the
one that noticed.

#### A commit carries a change, or it is not a commit

A control commits at a *moment*, and a moment says nothing about whether anything was typed. The two
groups below differ here as they differ everywhere else: a checkbox or combo box commits *because* the
toolkit reported that its value changed, so it cannot fire on an unchanged one, while a text field or
numeric field commits when Enter is pressed or focus moves, and a spinner whenever a key or the mouse
button is let go in it or focus moves — events that arrive whether or not the user touched anything.
The self-invoking group must therefore establish for itself what the other group is given: **a commit
is dispatched only where the value differs from the one the control displays.**

The comparison belongs to the control, because the control is what holds both values — the model's, as
its `:text` or `:value` prop, and the user's, as its contents. Each level compares what *it* considers
the value, and the two compose rather than duplicate: a text field asks whether the text it would send
differs from the text it shows, and the numeric field wrapping it asks whether the *number* differs, so
`03` typed over a displayed `3` passes the first question and stops at the second. A spinner compares
against the `:value` it was last rendered with, or against what it has sent since.

Nor is anything validated. A value already in the model was accepted when it was written, so asking
again answers the same question and could only refuse something the piece already contains.

**Below the control, the same question is asked of what a commit *means*** rather than of what was
typed, because a value can be computed rather than entered. Unticking Transposing brings every stave's
written clef into line with its sounding one, and a transposing instrument usually reads the clef it
sounds in, so most of those writes restate what is already there. A name cleared to ask for its
derivation back is the same case from the other end: a musician's name is its main instrument's until
someone edits it, so the ordinary clear asks for the value already stored. Neither reaches the backend.

What the rule buys is one sentence long: tabbing through an entity's fields to read them costs nothing.
Without it every focus move is a write, an event, a refetch on each subscribed client, and an undo step.

#### A commit can be refused, and refusing it has two halves

A commit is not unconditional. A control takes `:validate`, a closure `(fn [value] → nil | failure)`
asked at the moment of the commit and before anything is dispatched. A `nil` accepts, and the commit
proceeds as above. Anything else refuses it: the value is put back to what the control displayed
before, the rejection signal plays on the control, `:on-commit` is never called, and the failure is
handed to `:on-reject`. Nothing downstream learns of the edit, so a mounting window needs no arm for a
value that was refused. `:validate` is optional; a control without one commits any value that differs
from the one it displays, and asks nothing further. A field that is one half of a larger value is
validated as that half, matching the half its commit already names.

The two halves of a refusal are split because they need different things. **Putting the value back,
and saying so on the control**, is the control's, because it holds the node: only it can restore what
is displayed and fade the thing the user was looking at. **Saying what was wrong, in a sentence**, is
the mounting window's, because a notification needs the UI Manager, and giving one to a leaf would
drag a component reference down the tree of every window that mounts a field. So the failure leaves as
a callback and the window turns it into a message — which is also what lets one editor serve two
windows that hold their data quite differently, since what a refusal *means* is decided by whichever
window mounted the field. What the user sees is specified in
[ADR-0043](0043-Frontend-Settings.md) §*Validation Feedback Architecture*.

Neither half keeps state. The restore, the signal and the report all happen inside the one commit, so
there is nothing for a later render to clear, and an editor of refusable fields keeps no per-field
error map. `:error?` (§*Theme-Independent Styling* → *Form controls*) is the standing counterpart and
marks a different condition: a value that is on display and stays wrong, rather than a commit that
never happened.

What the closure consults is the caller's business, and a control knows only that a failure is not
`nil`: a setting is put to the validator its registry entry declares, an entity field to the spec for
that field.

#### Two triggers, one handler — a trigger installed once must not carry per-render data

A control committing on both Enter and blur has two triggers and must still have exactly one handler.
`:on-action` is a prop, replaced every render; a blur listener is installed once at node creation
and cljfx never revisits it — `ext-on-instance-lifecycle` calls `:on-created` from `create` alone. A
listener carrying its own copy of the commit logic therefore freezes whatever that logic closed over
at creation, and the two routes diverge silently, one acting on current data and the other on the
first render's. So blur *fires* the event rather than performing the commit.

#### The event is named for what happened, not for the mechanism

`<entity>-field-changed`; a control
does not emit a `-field-commit` variant, and there is no separate event family for a sub-field of a
larger value.

#### A component that builds commit closures requires a dispatch function, and asserts it

The mounting window supplies `:dispatch`; the component checks it and refuses to render without one, in
the same manner that a formatter refuses a `:text-key` unaccompanied by a `:locale`. The failure then
occurs at the first render of any window mounting the editor, rather than when a user types into a
field no test covered. The cost is that every call site declares `:dispatch`, which is the same price
the locale guard charges for `:locale`, and is paid for the same reason.

#### A control either hands its handler to cljfx or invokes it itself, and only the first takes a map

Which one it is follows from when the control commits. A checkbox, combo box or list view commits when the toolkit reports that its value changed,
so the handler is an ordinary cljfx prop — `:on-selected-changed`, `:on-value-changed` — and may be a
function *or* a map: for a map, cljfx merges the new value in as `:fx/event` and dispatches it through
the renderer's `:fx.opt/map-event-handler`. A text field, numeric field, spinner or search field
commits at a moment the **component** chooses — Enter, blur, focus loss, a button let go — and no JavaFX
property reports that moment carrying the committed value, so the component holds the handler and calls it. Its
prop takes a function only, and a map passed to one is a *map lookup* returning nil rather than an
error, which is why it is asserted in the manner `:dispatch` is. The asymmetry is not a wart to be
filed off by giving every control one prop name: the two groups differ because their commits are
different events, one reported to the control and one decided by it, and a shared name would hide that
rather than resolve it. It follows that a serialised spec can drive the first group and not the
second — which costs nothing, because the frontend provides all custom windows (§*Approach*) and a
plugin wanting value input declares settings and has its form generated
([ADR-0043](0043-Frontend-Settings.md) §Settings Window) rather than describing controls.

**A control of the first group that can refuse takes the second group's route.** The toolkit has
already changed the value by the time any listener runs, so a control carrying `:validate` holds the
listener itself: left to cljfx, the commit is dispatched from a listener on that same property before
the refusal has been decided, and the restore then sends the old value after the refused one — two
writes for one edit, and two undo steps, the first carrying a value the backend refuses. Holding the
listener means the dispatch is made once, and only for a value that was accepted. This is a lifecycle
rather than a formatter, because the caller's handler may still be a map: routing one needs the
renderer's `:fx.opt/map-event-handler`, which lives in cljfx's opts and is never visible to a
component function, so the handler is turned into a callable by cljfx's own event-handler lifecycle
and parked on the node for the listener to find.

#### A spinner commits every click, and a held arrow once

A spinner commits when the mouse button or a key is let go in it, and when it loses the focus. A click
on an arrow therefore takes effect at once: the piece is marked unsaved while the focus is still in the
spinner, and closing the window straight after a click loses nothing. Each click is one write and one
undo step. An arrow or a key held down is sent once, when it is let go: routing each increment to a save
would turn one gesture into a stream of writes and of undo steps.

Text that is not a whole number, or no text at all, counts as the number the spinner held, which is
shown again, and nothing is committed. A missing value is shown as 0, or as the nearest number the range
allows, since a window is drawn as a whole and a spinner without a number would keep all of it off the
screen.

These rules belong to the spinner component rather than to its call sites, so every spinner obeys them
and a future one inherits them. For the same reason, the string-to-number coercion belongs to the
numeric field component, whose stated purpose is owning it.

#### Consequence for undo — one commit is one named step

Because a commit is one operation rather than an accumulated form, a mutation
boundary that derives undo descriptions from the operation invoked needs nothing composed for the
purpose: one commit becomes one named step.

**What decides whether a commit composes a batch is the act, not the number of operations the act turns
out to need.** Two independent questions meet here and neither answers the other: whether the writes
must land together is a fact about the writes, while what the step is *called* is a fact about the
gesture. A batch is composed when either demands it — several operations that must commit as one, or an
act whose own name reads better to the user than the operation's would
([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §4) — and an atomic commit carrying no name is a
defect rather than a default.

Reading the name off the count is the error this forecloses, and that reading held only by coincidence:
while every write was still being sent, the one commit that wrote more than once happened also to be the
one that deserved a name. Once writes that change nothing stop being sent, unticking Transposing commonly
reduces to the single write clearing the transposition — and read off the count, the Edit menu would call
it *Set Transposition*, naming the mechanism, for an act the user knows as stopping transposition on an
instrument the label would no longer mention. The Transposing and clef-override checkboxes each perform
two acts, and each act is named for itself.

### Per-Window Reactive Renderer

Every application window uses a **per-window cljfx renderer** managed by the declarative pipeline. The renderer manages the **content** node reactively; the UI Manager manages the **Stage**. These two responsibilities are absolute and never overlap.

#### Architecture

```
┌────────────── window module (e.g. piece_window.clj) ─────────────┐
│                                                                   │
│  show-piece-window! publishes:                                    │
│    {:type              :window-open-requested                     │
│     :window/id         piece-id                                   │
│     :window/spec-fn    piece-window-spec                          │
│     :window/handler    dispatch-fn                                │
│     :window/state      (atom {})                                  │
│     :window/subscriptions [...]  ;; optional                      │
│     :window/watches       [...]  ;; optional                      │
│     :window/stylesheets   [...]  ;; optional                      │
│     :window/on-open       fn     ;; optional                      │
│     :window/on-close      fn}    ;; optional                      │
│                                                                   │
└──────────────────────────────────┼────────────────────────────────┘
                                   │ eb/publish! :window-requests
                                   ▼
┌──────────────── UI Manager pipeline ─────────────────────────────┐
│                                                                   │
│  1. Compose handler (wrap-co-effects, wrap-effects if declared)  │
│  2. Create renderer (wrap-map-desc + map-event-handler)          │
│  3. Initial render: @(renderer @*state)                          │
│  4. Mount renderer: cljfx/mount-renderer                         │
│  5. Extract Node: cljfx/instance → :window/content               │
│  6. show-window! → Stage → window-registry                       │
│  7. register-renderer! (locale/theme reactivity)                 │
│  8. Subscribe declared :window/subscriptions                     │
│  9. Add declared :window/watches                                 │
│ 10. Load declared :window/stylesheets                            │
│ 11. Run :window/on-open hook                                     │
│                                                                   │
│  On close-window!:                                               │
│  1. Run :window/on-close hook (window still live)               │
│  2. Unsubscribe all stored bus handlers                          │
│  3. Remove all stored atom watches                               │
│  4. Unmount renderer                                             │
│  5. Persist geometry, close Stage, remove registry entry         │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

Map event flow:
  Button click
    │ cljfx appends :fx/event, calls map-event-handler
    ▼
  dispatch-fn (injected from system.clj)
    ├─ module-internal events ──► window module handler
    └─ app commands ────────────► action-handlers (system.clj)
                                   :ui/show-piece-settings → fn
                                   :ui/quit → fn
                                   ...
```

#### How it works

1. `show-piece-window!` publishes a `:window-open-requested` event with a data map declaring `:window/spec-fn`, `:window/handler`, `:window/state`, and optionally `:window/subscriptions`, `:window/watches`, `:window/stylesheets`, and the lifecycle hooks `:window/on-open` / `:window/on-close`.
2. The UI Manager's pipeline composes the handler with `cljfx/wrap-co-effects` and `cljfx/wrap-effects` (if declared), then creates a renderer with:
   - **`:middleware`** — `cljfx/wrap-map-desc` transforms each new atom value into a cljfx description by calling the spec function with the current state.
   - **`:fx.opt/map-event-handler`** — routes all map-form `:on-action` values through the composed handler.
   - **`:error-handler`** — routes a render failure to the surfacing boundary ([ADR-0017](0017-System-Architecture.md) §Surfacing Unexpected Runtime Failures). This is not optional and cannot be supplied elsewhere: cljfx catches `Throwable` around the render and hands it to this handler, so a render failure never escapes to any uncaught handler and nothing else can observe one. Without it the cljfx default applies — a stack trace to a stream nobody is watching in a running application, and nowhere at all in a packaged one, so a piece window that fails to render simply stops updating in silence.
3. The renderer is called once with the initial state. `cljfx/mount-renderer` then keeps it watching the atom.
4. `cljfx/instance` extracts the JavaFX Node. This is passed as `:window/content` to `show-window!`.
5. The pipeline registers the renderer for locale/theme reactivity, subscribes all declared event bus subscriptions, adds all declared atom watches, and loads all declared stylesheets.
6. On close, `close-window!` automatically runs the window's `:window/on-close` hook first (while the window is still fully live), then unsubscribes all bus handlers, removes all atom watches, unmounts the renderer, persists geometry, and closes the Stage. No window module manages its own cleanup.

Each `show-piece-window!` call publishes a fresh event with a fresh state atom, so any number of piece windows can be open simultaneously with fully isolated state.

#### Window lifecycle hooks: `:window/on-open` and `:window/on-close`

Two optional keys carry per-window setup and teardown that the declarative keys do not cover. Each is `(fn [ctx])`, where `ctx` is `{:window/id :window/state :stage}` (the state is the renderer's atom). They are **symmetric**:

- **`:window/on-open`** runs **last** when opening — after the Stage is shown, registered, and every `:window/subscriptions` / `:window/watches` / `:window/stylesheets` is wired. The window is fully live.
- **`:window/on-close`** runs **first** when closing — before any unsubscribe, unwatch, or unmount, and before the Stage closes. The window is still fully live.

So opening wires everything and *then* calls `on-open`; closing calls `on-close` and *then* tears everything down — last-in-first-out symmetry, with the window fully present in both callbacks.

They are **additive** to `:window/subscriptions` / `:window/watches`, which remain the declarative path for event-bus subscriptions and atom watches. The hooks exist for setup the UI Manager cannot express declaratively because it must not depend on the collaborating component. The piece window is the first consumer: on open it registers its per-piece handler and then subscribes to its piece's backend events (`add-piece-handler!` and `subscribe-to-piece` on the Event Router), and on close it performs the mirror (`unsubscribe-from-piece`, then `remove-piece-handler!`) — the callbacks are supplied from `system.clj`, closing over the Event Router, so the UI Manager wires the hooks without itself depending on the Event Router. Other window types (layout, MIDI) use the same pair for their own open/close steps.

**`:window/on-close-request` — intercepting the close *before* it happens.** `:window/on-open` / `:window/on-close` run *during* the lifecycle transition and cannot cancel it. A window that must **decide whether to close** — a piece window asking whether to save a dirty piece, Save / Don't Save / Cancel, where **Cancel aborts** — has to intercept *before* `close-window!` commits. That is a third optional key, **`:window/on-close-request`** — a `(fn [])` the window carries. `register-window!`'s native `onCloseRequest` handler (the X button) consumes the event and, if the window declares this callback, runs it *instead of* `close-window!`; otherwise it closes directly, as before. The callback owns the decision and ends by calling `request-window-close!` once it is ready — so `close-window!` still performs the real close, and `:window/on-close` still runs its teardown then. This keeps the interception decoupled: `ui_manager` invokes a value it does not understand; `system.clj` supplies the piece window's callback (the shared `close-piece!`), which File > Close and its keyboard accelerator call too — so the menu item, the accelerator, and the X button take the identical path. **Do not conflate the two:** `:window/on-close-request` runs *before* the close and may abort it; `:window/on-close` runs *during* the close and cannot.

#### Map events and dispatch

Map-form `:on-action` values are pure data (serialisable, inspectable). The `:fx.opt/map-event-handler` is the window module's complete internal event dispatch system.

Routing follows a two-tier strategy:

- **Module-internal events** are handled entirely within the window module. Navigation, selection, drag-and-drop reactions, and backend-update reactions live here.
- **App-level commands** (e.g., `:ui/show-piece-settings`) are delegated through `dispatch-fn` to the application's `action-handlers`. The `dispatch-fn` is injected by the caller — the window module has no direct reference to application state or action tables.

This keeps each window module a **self-contained dispatch world**: internal events never leave the module; commands that affect the wider application bubble out through `dispatch-fn` only.

#### Boundary invariants

- **Renderers manage content nodes, never Stages.** The windowing infrastructure is unaware of renderers; renderers are unaware of Stages.
- **`dispatch-fn` is injected, not captured.** `show-*!` functions receive it as a parameter. Window modules have no direct reference to application state or action tables. This keeps modules independently testable.
- **State atoms are private.** Only the owning module writes to them. Callers cannot mutate window state directly.
- **State updates from any source are safe.** `swap!` may come from user interactions, event bus subscriptions, atom watches (library data changes), or settings changes. The renderer reacts uniformly.
- **Cleanup is automatic.** No window module subscribes to `:window-lifecycle`, calls `register-renderer!`, calls `cljfx/unmount-renderer`, or manages its own teardown. The pipeline does it all.

#### When to use a renderer

**Use a renderer for all application windows.** Every window that goes through `show-window!` uses `cljfx/mount-renderer` + a private state atom. `swap!`ing the state atom from any source — user interactions, event bus subscriptions, or settings changes such as locale — causes the renderer to diff and patch the live scene graph without Stage recreation. This is what makes locale and theme reactivity automatic for free.

**Use `cljfx/create-component` + `cljfx/instance` once** (no renderer) only for `show-confirmation!`, which materialises a message + OK/Cancel button-bar spec and shows it through the blocking entry point `show-modal!`, returning a boolean synchronously. Confirmation dialogs are transient — not registered, no ongoing lifecycle — and are built as a `Stage` like every modal (the former cljfx `:alert` / `Dialog` path is gone). See "Modal dialogs: one core, two entry points".

**Locale reactivity pattern.** The declarative pipeline automatically registers each window's renderer with the UI Manager via `register-renderer!` during `show-window!`. When the UI Manager receives a `:setting-changed` event for `:ui/locale`, it calls `tr/set-locale!` synchronously on the event bus thread, then posts `(fx/run-later! ...)` to the JAT to call `(swap! *state identity)` on every registered renderer atom. The renderer re-evaluates the spec after the locale is already updated. Windows do not subscribe to `:app-settings` for locale — the UI Manager mediates locale reactivity through the renderer registry. On close, `close-window!` automatically unmounts the renderer, unsubscribes all declared event bus subscriptions, and removes all declared atom watches.

**Renderer spec is the locale-reactivity boundary.** Only content inside the renderer spec updates when the locale changes. One-time materialisation (`cljfx/create-component` + `cljfx/instance` without `cljfx/mount-renderer`) produces content constructed once and never re-evaluated again. For a window to be locale-reactive, all its visible content — button labels, headings, field prompts — must be returned by the spec function that the renderer's `:middleware` evaluates on each render cycle. Content built outside the renderer spec silently retains the locale active at window-open time.

#### Declared atom watches: `:window/watches`

**The symptom this section explains: a window that opens empty, and is correct only after being closed and reopened.** Its panes show nothing on first open — no instruments, no rows, no data — while closing the window and opening it again shows everything. The data was fetched, the atom was populated, and yet the view never saw it. That combination has one usual cause: the watch feeding the view was installed *after* the value it needed had already arrived, and `add-watch` fires only on subsequent changes, so a watcher registered late never sees the update it missed.

A window whose view derives from a ref outside its own state atom declares that dependency rather than wiring it by hand. Each entry is `{:ref <ref> :key <key> :fn <watch-fn>}`, and the UI Manager installs it while registering the window:

```clojure
:window/watches
[{:ref *instrument-library :key ::view-state
  :fn  (fn [_ _ _ new-lib] (swap! *vs assoc :library new-lib))}]
```

**Installing a watch delivers the ref's current value.** `add-watch` on its own fires only on *subsequent* changes, and that is not sufficient here. A window's open request is published to `:window-requests` and dispatched on the shared pool, so anything written to the ref between the request and the mount falls into the gap: the watch does not yet exist when the write happens, and it never fires for a value it did not witness change. The window then renders whatever its state atom happened to hold — for a cache answering that same open, nothing — and stays wrong until it is closed and reopened. The pipeline therefore calls the watch fn once at installation, with `nil` as the old value and the ref's current value as the new one. The old value is `nil` rather than the current value deliberately: a watch fn guarding on `old != new` would otherwise skip the very delivery this exists to make.

This is the guard the async test helpers already apply — `wait-for-state` and `wait-for-event` both test their predicate against the current value before relying on the watcher, because a watcher registered after the fact has already missed what it was waiting for. The window pipeline owes its consumers the same guarantee, and owes it centrally: a per-window opt-in would make the gap the default for every window that forgets it.

**The consequence for callers is that they must not seed the view themselves.** A caller that also writes the ref's value into its state atom at request time performs the same write from the same ref, earlier and therefore staler, duplicating what the contract already guarantees. The Instrument Library did precisely this, and that seeding is what made the defect look impossible: the value was demonstrably being written, just never the one that mattered.

On close, `close-window!` removes every declared watch, so the pair is symmetric — installation delivers, removal detaches.

**Watch the narrowest ref that carries what the window needs, and guard the callback.** `add-watch` fires on *every* change to its ref, so a watch declared on a ref carrying more than the window's interest runs on unrelated activity — a ref holding a view's selection and expansion state alongside the data another window follows will fire on every click.

**The cost is not the call; it is what an unguarded callback then does.** A wakeup that compares two values and returns is negligible, and stating the rule as though it were about that would misplace it. But a callback written without the comparison performs its whole effect on every unrelated change: a title watch would dispatch to the JAT, swap the registry entry, recompose the title, set it on the Stage and re-derive the Window-menu labels — for each window declaring it — because a selection moved in another window. That is real work, and the guard is what turns it back into a no-op.

So where the value of interest is not separately addressable, the ref cannot be narrowed and the obligation moves into the callback: **derive the value from the old and new states and do nothing when they are equal.** Narrowing the ref is preferred where it is available, and a value that later gains its own ref takes the watch with it, at which point the guard becomes redundant rather than load-bearing.

Note the interaction with the delivery contract above: installation calls the fn with `nil` as the old value precisely so that a guard of this shape does not skip it.

#### Event Dispatch Pipeline

The UI Manager provides a **declarative event dispatch pipeline** for windows that need to handle user interactions through pure functions. Rather than each window module manually constructing a renderer and wiring event handlers, a window declares its needs in the `:window-open-requested` event and the UI Manager builds the pipeline uniformly.

This is the standard mechanism for all interactive windows — instrument library, piece windows, plugin-contributed windows, and the future Skija rendering layer. It is the first event handling infrastructure in the application; the pattern it establishes is permanent.

##### Architecture

```
                           :window-open-requested event
                           ┌──────────────────────────────────────────┐
                           │  :window/spec-fn    spec-fn              │
                           │  :window/handler    handler-fn           │
                           │  :window/co-effects {:state *state}      │
                           │  :window/effects    {:state *state}      │
                           │  :window/state      *state               │
                           └────────────┬─────────────────────────────┘
                                        │
                           UI Manager builds pipeline:
                                        │
                                        ▼
  ┌───────────────────────────────────────────────────────────────────┐
  │                    Composed dispatch function                     │
  │                                                                   │
  │   wrap-co-effects ─► deref each atom in :window/co-effects       │
  │        │              merge values into event map                  │
  │        ▼                                                          │
  │   handler-fn ────► pure: event-with-values → effects-map         │
  │        │              {:state new-value}                           │
  │        ▼                                                          │
  │   wrap-effects ──► reset! each atom in :window/effects           │
  │                    from the corresponding effects-map entry       │
  └───────────────────────────────────────────────────────────────────┘
                                        │
                           cljfx renderer created with:
                           :middleware       → wrap-map-desc(spec-fn)
                           :map-event-handler → dispatch function
                                        │
                ┌───────────────────────┼───────────────────────┐
                │                       │                       │
                ▼                       ▼                       ▼
  cljfx/mount-renderer       cljfx/instance              show-window!
  watches *state              extracts Node              Stage → registry
```

User interaction flow:

```
  Mouse click / key press
    │
    │  cljfx appends :fx/event, calls map-event-handler
    ▼
  dispatch function (composed pipeline)
    │
    │  1. wrap-co-effects: deref *state → inject values
    │  2. handler-fn: pure computation → {:state new-value}
    │  3. wrap-effects: (reset! *state new-value)
    │
    │  Atom change triggers:
    ▼
  cljfx renderer re-evaluates spec-fn
    │  diffs old spec vs new spec
    │  patches only changed JavaFX nodes
    ▼
  Updated scene graph (reactive, no Stage recreation)
```

##### Co-effects and effects

The pipeline separates state reading from state writing, making the handler a pure function.

**The problem:** a handler that derefs atoms to read state and calls `reset!` to write it is impure — it cannot be tested without constructing real atoms, and its dependencies are invisible.

**Co-effects** solve the read side. Instead of the handler derefing `*state` directly, the pipeline derefs it and injects the current value into the event map under a named key. The handler receives `{:event/type :click :state {:selected [:oboe]}}` — pure data, no atoms.

**Effects** solve the write side. Instead of the handler calling `reset!`, it returns a map describing what should change: `{:state {:selected [:flute :oboe]}}`. The pipeline reads each key, finds the corresponding atom, and resets it. The handler never touches mutable state.

The result: `(event-map → effects-map)`. Input is data, output is data. The handler is a pure function — testable with ordinary `=` assertions, no JavaFX, no mocking, no threading. This is the same pattern as re-frame (ClojureScript) and the Elm architecture; cljfx provides the composition machinery natively via `wrap-co-effects` and `wrap-effects`.

This pattern carries every form of user interaction in the application — not only mouse clicks, but button actions, keyboard events, text field changes, combo box selections, drag-and-drop, and any other JavaFX callback that cljfx routes through `map-event-handler`: instrument selection, drag-and-drop reordering, piece window navigation, Skija score manipulation, keyboard shortcuts, and plugin-contributed UI actions.

##### Declarative window event keys

In addition to the standard `:window/*` keys (`:window/id`, `:window/title-key`, etc.), the dispatch pipeline introduces five new keys on the `:window-open-requested` event:

| Key | Purpose |
|-----|---------|
| `:window/spec-fn` | Pure function `(state → cljfx-description)` — the renderer's `:middleware` via `wrap-map-desc` |
| `:window/handler` | Pure function `(event-with-co-effects → effects-map)` — the event handler |
| `:window/co-effects` | Map of `{key → atom}` — each atom is derefed and injected into the event before the handler sees it |
| `:window/effects` | Map of `{key → atom}` — effect consumers that `reset!` atoms from the handler's return map |
| `:window/state` | The state atom the renderer watches — `swap!` triggers reactive re-render |

##### How the pipeline works

When the UI Manager's `:window-open-requested` subscriber sees `:window/spec-fn`, it:

1. Composes the handler: `(-> handler-fn (wrap-co-effects producers) (wrap-effects consumers))` — using `cljfx/make-deref-co-effect` for each co-effect atom and `cljfx/make-reset-effect` for each effect atom.
2. Creates a cljfx renderer with `wrap-map-desc` (from the spec function) and `:fx.opt/map-event-handler` (from the composed dispatch function).
3. Initial-renders via `@(renderer @*state)` to produce the first component.
4. Mounts the renderer on the state atom via `cljfx/mount-renderer`.
5. Extracts the JavaFX Node via `cljfx/instance` and passes it as `:window/content` to `show-window!`.

The handler function is pure: it receives the event map with co-effect values merged in, and returns an effects map describing what state changes should occur. No side effects in the handler body.

```clojure
;; Handler receives event with co-effect values injected.
;; Returns effects map — keys correspond to :window/effects entries.
(fn [{:keys [event/type value]}]
  (case type
    :instrument-clicked {:state (assoc value :selected [(:id event)])}
    {}))
```

##### Why this matters

- **Purity.** Handlers are testable without JavaFX — they are pure functions from maps to maps.
- **Uniformity.** The UI Manager handles all pipeline plumbing; window modules declare intent.
- **Plugin compatibility.** Event maps are data — serialisable over gRPC. Backend plugins can specify handler behaviour as data maps per the symbolic event handler pattern.
- **Extensibility.** The same pipeline carries mouse events from the Skija rendering layer, drag-and-drop in the instrument library, and keyboard shortcuts in piece windows. It is the single dispatch mechanism for all user interaction.

##### Materialisation paths

The `:window-open-requested` handler supports four materialisation paths:

1. **`:window/content-spec`** — materialise a cljfx data spec to a Node via `create-component` + `instance`.
2. **`:window/factory`** — look up a registered factory by type keyword (the imperative/plugin path; see `register-window-factory!`).
3. **`:window/spec-fn`** — create a full renderer + dispatch pipeline from declarative keys (this section). **The standard path for all renderer windows.** All four windows (About, Piece, Settings, Instrument Library) use this path.
4. **Pass-through** — the event already contains a pre-built `:window/content` Node. Used by the splash screen.

Paths 1 and 2 support plugin-contributed windows. Path 4 exists for unusual windows that manage their own content (splash screen). The manual approach of building a renderer in the window module and passing a pre-built Node is no longer used by any production window.

### JavaFX Event Phases and the Interactive Control Guard

A JavaFX mouse click is three events, each with a capturing phase (event *filters*, top-down) followed by a bubbling phase (event *handlers*, bottom-up): **MOUSE_PRESSED**, where control interaction begins — TextFields take focus, ComboBoxes open popups, Spinner buttons fire, CheckBoxes arm; **MOUSE_RELEASED**, where CheckBoxes and ToggleButtons commit; and **MOUSE_CLICKED**, synthesised after a press and release on the same node, where selection logic and focus-reclaim filters typically live.

The consequence is not obvious and has caused real regressions. **A MOUSE_CLICKED filter runs after a control has begun its interaction on MOUSE_PRESSED but before it has completed it.** A filter that calls `.requestFocus`, `.consume`, or triggers a cljfx re-render therefore interrupts controls mid-gesture, and which controls break depends on when each commits: a CheckBox (committed on release) and a Spinner (committed on press) survive, while a ComboBox loses its popup and a TextField its caret. That is why the failure presents so confusingly — checkboxes and spinners keep working while combo-boxes and text fields quietly stop, in the same container, from the same filter.

**Rule: every `addEventFilter` on `MOUSE_CLICKED` in a container with interactive children checks `inside-interactive-control?` on the event target before performing any side effect. No exceptions.** The predicate walks up from the event target checking for `TextInputControl`, `ComboBoxBase`, `CheckBox` and `Spinner`. The guard is equally required for a handler that merely updates an atom: a cljfx re-render during MOUSE_CLICKED can recreate nodes that were mid-interaction from MOUSE_PRESSED, destroying popup state or focus as directly as a `.requestFocus` would.

### Nested TitledPanes: Ambiguous Lookup and the Post-Drag Click

`Node.lookup(selector)` searches depth-first and returns the first match, so on a TitledPane containing nested TitledPanes it may return a *child's* `.title` rather than the pane's own. The symptoms are a title click that toggles the wrong pane, an arrow click that double-toggles and so appears dead, and style mirroring applied to the wrong node.

**Rule: never use `.lookup` on a TitledPane that contains, or may later contain, nested TitledPanes.** Three helpers replace it: `in-own-title?` (walks from a node to its `.title` and verifies the first TitledPane ancestor is this pane), `event-for-this-pane?` (the same check against an event target), and `own-lookup` (`.lookupAll` plus an ancestry filter).

**A drag-and-drop gesture synthesises a trailing MOUSE_CLICKED** when press and release targets overlap, and in a nested structure it bubbles from child to parent, firing the parent's selection handler and destroying the selection the drag handler just set. Selection handlers in drag-and-drop containers therefore gate on `selection-click?`, which combines the interactive-control guard with `(.isStillSincePress event)` — false after a drag. This defect is **invisible to Robot-based tests**, which suppress MOUSE_CLICKED after a drag; it is reachable only by a handler-level test with a synthetic `MouseEvent` whose `stillSincePress` is false.

**Anything installed once must not capture what can change.** `ext-on-instance-lifecycle`'s `:on-created` runs when a node is built and never again; `:on-advanced` fires only when the *instance* changes, so a node reused for a different item has its props refreshed and everything installed at creation left alone. This covers every `:on-created` installation, not only a pane's event filters: a control's focus listener is installed the same way and goes stale the same way. Whatever it closed over goes on naming whichever item occupied that position when the node was built — so a pane toggles, selects or marks as drop target the wrong row, and a field commits its value to the wrong entity.

So a filter takes its identity from the node rather than from a closure. The row's identity rides on `:user-data`, an ordinary setter prop that cljfx re-applies on every advance, and the filter reads it from the node when the event arrives and hands it to the callback — which therefore takes the identity as an argument instead of closing over it. `:user-data` rather than `:id` because an id is a string and an identity need not be: a musician shown inside a layout is keyed by the pair naming that occurrence. Nothing about a row is captured, so nothing about a row can go stale.

Where a pane's identity cannot change — a settings tile, an instrument-family pane, anything in a list that never reorders — a callback closing over it captures nothing that changes and is unaffected by this rule.

Reconciliation order is then a question of efficiency rather than correctness. A child spec under drag reordering still carries `:fx/key` where it can, so cljfx moves nodes instead of re-patching every one of them — but no behaviour depends on it, and omitting it costs work rather than correctness.

### Architectural Invariants

**All Windowing Goes Through the UI Manager**

Window lifecycle is event-driven. Application code publishes `:window-open-requested` to the `:window-requests` category on the frontend event bus. The UI Manager subscribes, creates the Stage internally via `show-window!`, and publishes `:window-opened` to `:window-lifecycle`. No application code calls `show-window!` directly.

Content builders produce nodes. The UI Manager produces windows.

```clojure
;; ✅ CORRECT — publish a request; UI Manager creates window internally
(eb/publish! event-bus :window-requests
  [{:type             :window-open-requested
    :window/id        :splash
    :window/content   root
    :window/style     :undecorated}])

;; ❌ WRONG — calling show-window! directly bypasses the event-driven architecture
(um/show-window! mgr {:window/id :splash
                       :window/content root
                       :window/style :undecorated})

;; ❌ WRONG — Direct Stage creation bypasses all infrastructure
(let [stage (Stage. StageStyle/UNDECORATED)
      scene (Scene. root)]
  (.setScene stage scene)
  (.show stage))
```

**Invariant:** If code imports `javafx.stage.Stage` or `javafx.scene.Scene` to create new instances, it is violating this invariant. Only the windowing infrastructure (`window.clj`, `ui_manager.clj`) may do so.

**macOS Platform Behaviour:** On macOS, `register-window!` owns *non-modal* secondary windows to the menu-bar-host Stage so they inherit the system menu bar (without it, focused secondary windows show a blank menu bar). *Modal* windows are owned differently — via the all-platform `select-owner-stage` chain (focused window → menu-bar-host → showing non-always-on-top window), which is a z-order/parenting concern rather than a menu-bar one. See "Modal dialogs: one core, two entry points".

**All Window Close Is Event-Driven**

Application code publishes `:window-close-requested` to `:window-requests`; the UI Manager subscriber calls `close-window!` internally. `close-window!` performs three operations in sequence: persists the window's geometry to disk, closes the Stage, and publishes a `:window-closed` lifecycle event. Bypassing it loses geometry persistence and breaks lifecycle event consumers.

Native close (the window's X button) is intercepted by `onCloseRequest` wiring in `register-window!`, which consumes the JavaFX event and delegates to `close-window!` directly — no event bus round-trip for native close. Component shutdown (`halt-key!`) iterates the window registry and calls `close-window!` for each open window.

```clojure
;; ✅ CORRECT — publish a close request
(eb/publish! event-bus :window-requests
  [{:type :window-close-requested :window/id :settings}])

;; ❌ WRONG — calling close-window! directly bypasses the event-driven architecture
(um/close-window! mgr :settings)

;; ❌ WRONG — bypasses persistence and lifecycle events entirely
(.close stage)
```

**Invariant:** If code calls `.close` on a Stage outside of the windowing infrastructure (`window.clj`), or calls `close-window!` from outside the UI Manager's own event subscriber, it is violating this invariant.

**Theme Application is Automatic**

The window manager infrastructure automatically applies the configured UI theme (AtlantaFX) to all windows and notifications. Developers never specify theme details in UI specifications.

**Invariant:** Theme selection is infrastructure, not specification data.

```clojure
;; ✅ CORRECT - Developer writes pure cljfx
{:fx/type :stage
 :window/id :tool-palette
 :scene {:fx/type :scene
         :root {:fx/type :v-box
                :children [...]}}}

;; ❌ WRONG - Never specify theme in spec
{:fx/type :stage
 :window/id :tool-palette
 :theme :nord-dark  ; NO - theme is infrastructure
 :scene {:fx/type :scene
         :stylesheets ["atlantafx.css"]  ; NO - automatic
         :root {:fx/type :v-box
                :children [...]}}}
```

**Implementation:**
- Theme preference stored in settings (ADR-0043)
- `build-window!` in `window.clj` calls `(theme/apply-theme!)` when constructing each
  Stage — theme is applied as a global JavaFX user agent stylesheet, so all Scenes
  receive it automatically
- Theme changes propagate to all open windows via `apply-theme-to-all!` in the UI Manager, which also calls `refresh-menu-text!` to update dynamic menu items (e.g. "Switch to Light Mode")

**Benefits:**
- Visual consistency enforced by architecture
- Plugins don't need theme knowledge
- Theme changes don't require spec updates
- Separation of concerns (specification vs presentation)

**All Window Content Must Live Inside the Renderer Spec**

The locale change cascade (`swap! *state identity` on all registered renderer atoms) only updates content that the renderer re-evaluates on each pass. Content materialised once by standalone `cljfx/create-component` + `cljfx/instance` at window creation time — without `cljfx/mount-renderer` watching it — is built once and never revisited.

**Invariant:** If a window module builds any user-visible content via a standalone `cljfx/create-component` call outside the renderer, that content will not update on locale change. It will silently display the locale that was active when the window opened.

The correct model: the renderer's `:middleware` function returns a complete spec that includes all visible content. `cljfx/instance @(renderer @*state)` extracts the initial JavaFX Node; `cljfx/mount-renderer` keeps the renderer watching the atom. All subsequent re-renders flow through the same spec function.

**Threading: JavaFX Application Thread Required**

All UI Manager operations that create, modify, or close JavaFX objects must be called on the JavaFX Application Thread (JAT). This is a JavaFX platform constraint, not an Ooloi-specific rule.

**Functions that require the JAT:**
- `show-window!`, `register-window!`, `close-window!` — Stage lifecycle
- `build-window!` — Stage construction
- `show-notification!`, `dismiss-notification!`, `build-notification!` — Notification overlay operations
- Any `build-*-content!` function that creates JavaFX nodes
- `show-confirmation!` — blocks on `.showAndWait`

**Enforcement:** `build-window!` and `build-notification!` include an explicit `assert (Platform/isFxApplicationThread)`. Other functions document the requirement in their docstring. Calling from the wrong thread produces unpredictable JavaFX behaviour (visual corruption, race conditions, silent failures).

**For callers on a background thread:** Use `fx/run-later!` to post work to the JAT:

```clojure
;; ✅ CORRECT — post to JAT from background thread
(fx/run-later!
  (fn [] (wr/request-window-open! mgr {:window/id :tool-palette ...})))

;; ❌ WRONG — calling directly from background thread
(future (wr/request-window-open! mgr {:window/id :tool-palette ...}))
```

(Note the entry point: application code publishes a request and never calls `show-window!` itself
— see §Architectural Invariants. The threading rule above is about *which thread* you publish from;
the invariant is about *what you call*. Both hold at once, and the ❌ example is wrong on the
thread only.)

**Plugin implication:** Backend plugins sending specs over gRPC are unaffected — the frontend's gRPC handler is responsible for dispatching to the JAT. Frontend plugins that call UI Manager functions directly must ensure they are on the JAT or use `fx/run-later!`.

**Translation Key Resolution**

Keys ending in `-key` (`:window/title-key`, `:text-key`) are ADR-0039 translation keys, resolved to localised strings by calling `(tr key)` at render time. Resolution happens inside `build-window!` (for `:window/title-key`) and inside custom component functions like `ooloi-button` (for `:text-key`), not in the spec author's code:

1. The spec author writes `:window/title-key :window.settings.title`
2. The rendering function calls `(tr :window.settings.title)` → `"Settings"`
3. The resolved string is set as the Stage's `:title`

The spec author never calls `tr` — the rendering infrastructure does. This ensures localisation is consistent and the spec remains language-neutral (important for specs crossing gRPC from backend plugins where `tr` is not available).

**Unresolved keys:** If a `-key` value has no translation registered, `tr` returns the key itself as a string (e.g., `":window.settings.title"`). This is a development-time indicator, not a silent failure.

**Icons:** Ikonli Material Design 2 icons (`ikonli-javafx` + `ikonli-material2-pack`) provide font-based icons as JavaFX `Node` instances via `FontIcon`. Icons are referenced by string literals (e.g. `"mdal-info"`, `"mdmz-warning"`) — no enum imports needed from Clojure.

```clojure
(import '[org.kordamp.ikonli.javafx FontIcon])

(FontIcon. "mdal-info")              ; Create icon from literal
(doto (FontIcon. "mdal-check")
  (.setIconSize 24))                 ; With explicit size
```

`FontIcon` can be passed to any JavaFX method accepting `Node`, including `Notification.setGraphic()`, `Button.setGraphic()`, `MenuItem.setGraphic()`, etc.

**Icon colour:** Ikonli icons inherit the `-fx-icon-color` CSS property from their parent control. AtlantaFX severity classes (`.success`, `.warning`, `.danger`, `.accent`) set this property, so icons placed inside severity-styled controls (e.g. notifications) pick up the correct colour automatically.

**Current icon usage:**

| Icon Literal | Where | Purpose |
|-------------|-------|---------|
| `mdal-info` | `cljfx.clj` | Default icon for `:info` notifications |
| `mdal-check` | `cljfx.clj` | Default icon for `:success` notifications |
| `mdmz-warning` | `cljfx.clj` | Default icon for `:warning` notifications |
| `mdal-error` | `cljfx.clj` | Default icon for `:error` notifications |
| `mdmz-undo` | `app_settings_window.clj` | Reset-to-default button beside each setting field |

**Icon packs:** Only Material Design 2 (`ikonli-material2-pack`) is currently included. Additional packs (Feather, FontAwesome, etc.) can be added as separate dependencies if needed. Browse available icons: [Material2 cheat sheet](https://kordamp.org/ikonli/cheat-sheet-material2.html).

**Notification opacity:** Notifications are semi-transparent by default (0.8 opacity) for a lighter visual presence. Configurable per-notification via `:opacity` in the spec.

### Theme-Independent Styling

All UI styling in Ooloi must work identically in dark and light mode without code changes. This is achieved through two complementary mechanisms provided by [AtlantaFX](https://mkpaz.github.io/atlantafx/): **style classes** for component-level styling and **CSS semantic tokens** for inline CSS when style classes don't cover the need. Both adapt automatically when the theme changes.

**Why this matters for plugins:** UI specifications are pure data (maps) that cross boundaries — a backend plugin sends a cljfx spec over gRPC, and the frontend renders it. If a plugin hardcodes `#888888` for muted text, it breaks in one theme. If it uses `"text-muted"` as a style class, it works in every theme the frontend supports. Theme independence is not cosmetic — it is a serialization and interoperability requirement.

**The theme governs JavaFX UI, and stops at the Skija surfaces.** Score pages, notation previews and print output are drawn by Skija ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)) and are outside the theme system: they may use any colour, whether the score's own, carried in its paintlists, or one the user chooses. Nothing in this section constrains them. One thing drawn on the score page follows the theme by choice rather than by this rule: a selection takes the colour of the collaboration palette's glyph, `-color-success-fg` as the active theme resolves it, and changes when the theme does, so that whatever pulses in Ooloi pulses in one colour (§*The breath: one curve for whatever pulses*). JavaFX UI laid over a score — palettes, rulers, notifications — is still JavaFX UI, and follows the rule in full. Frontend source remains under the grep invariant test below, so a colour literal that Skija-side code does carry, such as a placeholder texture's, is marked `;; colour-literal-allowed:` with its reason like any other.

#### Two Levels of Styling

**Level 1 — Style Classes (preferred).** AtlantaFX's [`Styles`](https://mkpaz.github.io/atlantafx/apidocs/atlantafx.base/atlantafx/base/theme/Styles.html) class provides named string constants for typography, severity, elevation, borders, and interactive states. These map to CSS classes that AtlantaFX themes define. Use style classes whenever possible.

**Level 2 — CSS Semantic Tokens (when needed).** When no style class covers the requirement (e.g., a custom background colour for a specific panel), use AtlantaFX's CSS custom properties (`-color-fg-default`, `-color-danger-muted`, etc.) in inline CSS. These resolve to theme-appropriate values at runtime.

**Prohibited:** Literal hex values (`#888`), `rgb()`/`rgba()` functions, and JavaFX `Color` constants in theme-dependent contexts. See [Documented Exceptions](#documented-exceptions) below for the narrow cases where this is acceptable.

#### cljfx Declarative Specs — The Preferred Path

[cljfx](https://github.com/cljfx/cljfx) is Ooloi's declarative UI layer. Its `:style-class` property accepts a vector of strings — exactly what `Styles` constants evaluate to. This is the **preferred** way to apply styling because the result is pure data that serializes over gRPC:

```clojure
;; ✅ PREFERRED — cljfx declarative spec (pure data, serializable)
{:fx/type :label
 :text "Section Header"
 :style-class ["title-2" "text-muted"]}

;; ✅ PREFERRED — cljfx spec using Styles constants (evaluated at definition time)
{:fx/type :label
 :text "Section Header"
 :style-class [Styles/TITLE_2 Styles/TEXT_MUTED]}

;; ✅ ACCEPTABLE — Java interop for dynamic mutations after construction
(-> (.getStyleClass node) (.addAll [Styles/TITLE_2 Styles/TEXT_MUTED]))

;; ❌ WRONG — bare strings without constants (fragile, undiscoverable)
(-> (.getStyleClass node) (.add "title-2"))

;; ❌ WRONG — inline CSS for something a style class handles
(.setStyle node "-fx-font-size: 24; -fx-text-fill: #888;")
```

**When to use Java interop:** Only for dynamic style mutations on already-constructed nodes (e.g., re-applying a theme-dependent inline `:style` on an existing overlay Region when the active theme changes). Initial construction should use cljfx specs wherever possible.

**Plugin implication:** A backend plugin that includes `:style-class ["title-2" "accent"]` in its cljfx spec will render correctly on any Ooloi frontend regardless of the active theme. The string values are stable AtlantaFX API — they don't change between themes.

#### The setAll() Rule — Include Base Classes

**cljfx's `:style-class` calls `getStyleClass().setAll()`**, which replaces the *entire* default style class list. It does not add to the defaults — it replaces them.

JavaFX controls ship with default style classes that AtlantaFX uses as CSS selectors for border and background rendering. When you specify `:style-class` in a cljfx spec, those defaults are gone unless you include them explicitly.

**Controls where this matters most:**

| Control | JavaFX defaults | AtlantaFX border CSS selector |
|---------|-----------------|-------------------------------|
| `ComboBox` | `["combo-box" "combo-box-base"]` | `.combo-box-base` |
| `TextField` | `["text-input" "text-field"]` | `.text-input` |
| `TextArea` | `["text-input" "text-area"]` | `.text-input` |
| `Button` | `["button"]` | `.button` |

**Wrong and correct:**

```clojure
;; ❌ WRONG — strips "combo-box-base"; control renders without visible border
{:fx/type :combo-box
 :style-class ["combo-box" Styles/DENSE]}

;; ✅ CORRECT — includes all three: both defaults plus DENSE
{:fx/type :combo-box
 :style-class ["combo-box" "combo-box-base" Styles/DENSE]}

;; ❌ WRONG — strips "text-input"; control renders without visible border
{:fx/type :text-field
 :style-class ["text-field" Styles/DENSE]}

;; ✅ CORRECT — includes all three: both defaults plus DENSE
{:fx/type :text-field
 :style-class ["text-input" "text-field" Styles/DENSE]}
```

**To check the defaults for any control:** look in the cljfx jar source (e.g. `cljfx/fx/combo_box.clj`) for the `:style-class` property's `:default` value. That is the list you must reproduce when specifying `:style-class`.

**Tempting shortcut — do not use:** using `ext-on-instance-lifecycle :on-created` to call `.add` on the style class list sidesteps the need to know the defaults, but it breaks the pure-data spec paradigm. The result is no longer serialisable over gRPC, no longer testable without JavaFX, and is inconsistent with ADR-0042's core requirement. There is one correct approach: write the complete `:style-class` list in the spec.

**Formatter functions eliminate the risk entirely.** The `ooloi-dense-combo-box`, `ooloi-dense-text-field`, and `ooloi-search-field` formatters in `ooloi.frontend.ui.core.cljfx` embed the correct `:style-class` list internally. Application code that uses these formatters as `:fx/type` values cannot accidentally strip a base class — the formatter enforces the correct set unconditionally.

**Consequence of stripping base classes:** AtlantaFX simulates control borders using multi-stop `-fx-background-color` layers — the outermost stop is the border paint, the inner stop is the fill. The border-rendering CSS rule is anchored to the base selector (e.g. `.combo-box-base`). Without that class on the node, the rule never fires and the control appears as plain text on the background with no visible border.

#### AtlantaFX Style Class Reference

The [`Styles`](https://mkpaz.github.io/atlantafx/apidocs/atlantafx.base/atlantafx/base/theme/Styles.html) class in `atlantafx.base.theme` provides these constants. Each is a `public static final String` that evaluates to the CSS class name shown.

**Typography:**

| Constant | CSS Class | Effect |
|----------|-----------|--------|
| `TITLE_1` | `"title-1"` | Largest heading |
| `TITLE_2` | `"title-2"` | Second heading |
| `TITLE_3` | `"title-3"` | Third heading |
| `TITLE_4` | `"title-4"` | Smallest heading |
| `TEXT` | `"text"` | Standard body text |
| `TEXT_BOLD` | `"text-bold"` | Bold body text |
| `TEXT_CAPTION` | `"text-caption"` | Caption/small text |
| `TEXT_MUTED` | `"text-muted"` | De-emphasised text (theme-aware grey) |
| `TEXT_SUBTLE` | `"text-subtle"` | Even lighter de-emphasis |
| `TEXT_SMALL` | `"text-small"` | Reduced font size |

**Severity / Accent:**

| Constant | CSS Class | Effect |
|----------|-----------|--------|
| `ACCENT` | `"accent"` | Theme accent colour |
| `SUCCESS` | `"success"` | Green success state |
| `DANGER` | `"danger"` | Red error/danger state |
| `WARNING` | `"warning"` | Yellow/orange warning state |

**Elevation:**

| Constant | CSS Class | Effect |
|----------|-----------|--------|
| `ELEVATED_1` | `"elevated-1"` | Subtle shadow |
| `ELEVATED_2` | `"elevated-2"` | Medium shadow |
| `ELEVATED_3` | `"elevated-3"` | Prominent shadow |
| `ELEVATED_4` | `"elevated-4"` | Maximum shadow |

**Buttons:**

| Constant | CSS Class | Effect |
|----------|-----------|--------|
| `FLAT` | `"flat"` | No background until hover |
| `BUTTON_CIRCLE` | `"button-circle"` | Circular button |
| `BUTTON_ICON` | `"button-icon"` | Icon-only button (no text padding) |
| `BUTTON_OUTLINED` | `"button-outlined"` | Border, no fill |

**Backgrounds:**

| Constant | CSS Class | Effect |
|----------|-----------|--------|
| `BG_DEFAULT` | `"bg-default"` | Standard background |
| `BG_INSET` | `"bg-inset"` | Recessed background |
| `BG_SUBTLE` | `"bg-subtle"` | Subtle differentiation |
| `BG_NEUTRAL_MUTED` | `"bg-neutral-muted"` | Neutral muted background |
| `BG_NEUTRAL_EMPHASIS` | `"bg-neutral-emphasis"` | Neutral prominent background |

**Borders:**

| Constant | CSS Class | Effect |
|----------|-----------|--------|
| `BORDERED` | `"bordered"` | Standard border |
| `BORDERED_DEFAULT` | `"bordered-default"` | Default colour border |
| `BORDERED_MUTED` | `"bordered-muted"` | Muted border |
| `BORDERED_ACCENT` | `"bordered-accent"` | Accent colour border |
| `BORDERED_SUCCESS` | `"bordered-success"` | Success colour border |
| `BORDERED_DANGER` | `"bordered-danger"` | Danger colour border |
| `BORDERED_WARNING` | `"bordered-warning"` | Warning colour border |

**Layout / Behaviour:**

| Constant | CSS Class | Effect |
|----------|-----------|--------|
| `DENSE` | `"dense"` | Reduced padding/spacing |
| `INTERACTIVE` | `"interactive"` | Hover/click visual feedback |
| `STRIPED` | `"striped"` | Alternating row colours (tables) |
| `LEFT` | `"left"` | Left alignment |
| `CENTER` | `"center"` | Centre alignment |
| `RIGHT` | `"right"` | Right alignment |
| `TOP` | `"top"` | Top alignment |
| `BOTTOM` | `"bottom"` | Bottom alignment |

**Utility Methods:**

`Styles` also provides `addStyleClass(Node, String...)`, `removeStyleClass(Node, String...)`, and `toggleStyleClass(Node, String)` for imperative use. In Clojure these are less useful than direct `.getStyleClass` manipulation, but plugins targeting Java interop may use them.

#### CSS Semantic Token Reference

When inline CSS is needed (and no style class suffices), use AtlantaFX's CSS custom properties. These resolve to theme-appropriate values automatically. Apply via `:style` in cljfx specs or `.setStyle` in interop:

```clojure
;; ✅ CORRECT — semantic token adapts to theme
{:fx/type :label
 :text "Status"
 :style "-fx-text-fill: -color-fg-muted;"}

;; ❌ WRONG — hardcoded colour breaks in other theme
{:fx/type :label
 :text "Status"
 :style "-fx-text-fill: #888888;"}
```

AtlantaFX follows the [GitHub Primer colour system](https://primer.style/foundations/color). Tokens are organised into functional categories that describe *purpose*, not *appearance*. The same token resolves to different concrete colours in dark vs light mode.

**Available Functional Tokens:**

| Category | Tokens | Purpose |
|----------|--------|---------|
| **Foreground** | `-color-fg-default`, `-color-fg-muted`, `-color-fg-subtle`, `-color-fg-emphasis` | Text and icon colours at varying prominence levels |
| **Background** | `-color-bg-default`, `-color-bg-overlay` | Surface colours for panels, popups, overlays |
| **Border** | `-color-border-default`, `-color-border-muted`, `-color-border-subtle` | Separator and outline colours |
| **Accent** | `-color-accent-fg`, `-color-accent-muted`, `-color-accent-subtle`, `-color-accent-emphasis` | Primary brand/info colour in four intensities |
| **Success** | `-color-success-fg`, `-color-success-muted`, `-color-success-subtle`, `-color-success-emphasis` | Positive/confirmation colour in four intensities |
| **Warning** | `-color-warning-fg`, `-color-warning-muted`, `-color-warning-subtle`, `-color-warning-emphasis` | Caution colour in four intensities |
| **Danger** | `-color-danger-fg`, `-color-danger-muted`, `-color-danger-subtle`, `-color-danger-emphasis` | Error/destructive colour in four intensities |
| **Neutral** | `-color-neutral-emphasis-plus`, `-color-neutral-emphasis`, `-color-neutral-muted`, `-color-neutral-subtle` | Grey tones for secondary UI elements |

**Choosing Tokens — Intensity Levels:**

Each severity category offers four intensity levels. Choose based on the UI element's role:

- **`-fg`**: Use as text colour on a default or subtle background. High contrast.
- **`-muted`**: Use as background for medium-emphasis surfaces (e.g., notification backgrounds). Good contrast with `-color-fg-default` text.
- **`-subtle`**: Use as background for low-emphasis surfaces. Lighter tint, less prominent.
- **`-emphasis`**: Use as background for high-emphasis elements (e.g., badges, pills). Often requires `-color-fg-emphasis` text for contrast.

**Invariant:** Scale tokens (`-color-base-0` through `-color-base-9`, `-color-accent-0` through `-color-accent-9`, etc.) must NOT be used. They are raw palette values that do not adapt semantically across themes. Always use the functional tokens above.

#### `-style` Constants — Semantic Styling via One Namespace, Two Mechanisms

All semantic style specification in the frontend lives in one namespace: `ooloi.frontend.ui.core.styles`. Each public `def` in that namespace is a JavaFX inline `:style` string that names one visual concept — a severity state, a selection state, a panel surface, a text role, a muted icon. The single-source-of-truth rule is: for any visual concept that requires more than a single AtlantaFX style class, there is exactly one constant in `styles`, and every call site applies that constant. No ad-hoc inline style strings, no stylesheet files for severity rendering, no duplicated CSS fragments across call sites.

The namespace is **open**: additional states (focus, hover, disabled, custom severity, further secondary-text variants) add further `-style` constants following the same patterns without touching any call site.

The constants split into two structural categories by mechanism, but both share the same call-site shape (`:style styles/foo` in a cljfx spec, or `(.setStyle node styles/foo)` on a Java-constructed Node). The category a constant belongs to is determined by whether its target control uses AtlantaFX's multi-stop `-fx-background-color` simulated-border structure.

##### Category 1 — Lookup Variable Cascade (form field error styling)

**Targets:** `TextField`, `ComboBox`, `Spinner`, `CheckBox` — controls whose AtlantaFX theming uses a multi-stop `-fx-background-color` layer where the outer stop references `-color-border-default` and the inner stop references `-color-bg-default` to simulate a border. Direct `-fx-background-color` on these controls destroys the multi-stop structure and erases the simulated border; the lookup variable cascade is the only mechanism that changes their appearance while preserving the border. A `CheckBox` carries that structure on its `.box` sub-node rather than on the control itself, and the cascade reaches it there: set on the control, it retints the box and leaves the label's text alone unless the foreground slot is redefined with it.

**A second cascade target — control interiors painted from a lookup variable.** Some AtlantaFX controls paint their interior from a lookup variable rather than a direct property. A `ListView`'s cells paint from `-color-bg-default` (the `.list-view` control node itself has *no* background — `.getBackground()` is `nil`), and they ignore both a direct `-fx-background-color` and `-fx-control-inner-background`. To retint a list's interior surface, redefine the lookup variable over the subtree (`-color-bg-default: -color-bg-subtle`) — the same cascade, but a single slot rather than the three-slot border-preservation pattern. This is `list-surface-style`, applied to the piece picker's listing pane.

**Mechanism:** JavaFX CSS supports lookup variables (`-color-bg-default`, `-color-fg-default`, `-color-border-default`, and the full AtlantaFX semantic token set) that cascade from the node they are defined on to all descendants. AtlantaFX themes define these variables globally; redefining them on any node overrides the cascade for that subtree. Each Category 1 constant redefines exactly three tokens — `-color-bg-default`, `-color-fg-default`, `-color-border-default` — so AtlantaFX's own painting rules pick up the new values on the target node without any per-control tweaking.

**Three-slot pattern.** Form-field error constants use the same three slots: background, foreground, border. This is not an accident — the three-slot pattern is what makes the cascade preserve the simulated border uniformly across every form control. Surface-tint constants like `list-surface-style` are the exception: with no border to preserve, they redefine only the slot they need (`-color-bg-default`).

Two cascade constants exist. `list-surface-style` is the single-slot kind, redefining `-color-bg-default` to tint the piece picker's listing surface. `error-style` is the three-slot kind, and marks a form control displaying a value that is invalid and stays invalid — a dialog field the user has still to fix, or a control showing a value written by another build. The form controls carry it through an `:error?` prop rather than a call site attaching a style string: the state belongs to the control, so the control is told what is true of it.

**Why not notifications or selection?** Notifications use AtlantaFX's separate `-color-notify-bg` token system (see Notification Styling below). Selection uses a direct `-fx-background-color` property (Category 2) because the lookup variable cascade leaks into nested children — containers can nest selectable items (musicians → instruments → staves), and a cascade would make descendants appear selected. A direct property confines the highlight to the target node only.

##### Category 2 — Direct Property Strings Using Semantic Tokens

**Targets:** `ScrollPane` wrappers, `Label` nodes, `FontIcon` nodes, and other regions that do not use AtlantaFX's multi-stop simulated-border structure. For these controls, the correct mechanism is setting a JavaFX CSS property directly to a value that references an AtlantaFX semantic token (`-color-bg-subtle`, `-color-fg-muted`, etc.). The right-hand side is resolved by AtlantaFX at theme load time, so the visual effect tracks theme changes automatically. There is no simulated-border structure to preserve, and no cascade is required — the direct property is what the target control actually reads.

**Mechanism:** one `-fx-*` property per concept, or a small bundle of properties that together describe one visual concept, using semantic tokens on the right-hand side.

| Constant | CSS string | Used by |
|---|---|---|
| `selected-style` | `-fx-background-color: -color-accent-muted;` | Instrument and stave tiles: applied via `:style` when the tile is in the selection set |
| `panel-style` | `-fx-border-color: -color-neutral-muted; -fx-border-width: 1; -fx-background-color: -color-bg-subtle;` | Bordered panel surfaces: `ooloi-vscroll-pane` wrappers in piece window panes and instrument library family scroll area |
| `muted-text-style` | `-fx-text-fill: -color-fg-muted;` | Secondary labels: instrument-editor comment and staves labels, staff-editor clef label, app-settings choice and text descriptions |
| `subtle-text-style` | `-fx-text-fill: -color-fg-subtle;` | Tertiary labels: instrument-editor language label, piece-window empty-state placeholders |
| `search-icon-style` | `-fx-icon-color: -color-fg-muted; -fx-font-family: 'Material Icons';` | Muted Material Icons rendered via `FontIcon` (search field magnifying glass and similar) |

`selected-style` uses a direct `-fx-background-color` rather than a lookup variable cascade because containers can nest selectable children (musicians → instruments → staves), and a cascade would leak into descendants, making them appear selected. A direct property confines the highlight to the target node only. The mirror pattern (`.title` and `.content` set to `transparent`) lets the parent's direct background show through without propagating to children.

`panel-style` bundles three properties (border colour, border width, background) into one constant because they describe one visual concept — a bordered panel surface — and splitting them would invite inconsistent reuse. `search-icon-style` fuses icon colour and font family for the same reason: every site that wants a muted Material Icon wants both, and splitting the constant would force every caller to compose the same two strings.

**Category 2 constants do not follow the three-slot pattern.** The three-slot pattern is specific to the lookup variable cascade mechanism — it exists to preserve AtlantaFX's multi-stop border simulation, which is a property of Category 1 targets only. Category 2 constants set direct properties the target control actually reads; they have as many properties as the concept demands.

##### Ooloi vocabulary, not AtlantaFX vocabulary

Ooloi constants use Ooloi vocabulary. Notification constants are prefixed `notification-` (e.g. `notification-error-style`) to distinguish them from the form field constant of the same concept, `error-style`. The underlying AtlantaFX tokens (`-color-danger-muted`, `-color-notify-bg`, `-color-fg-muted`, `-color-bg-subtle`) remain as AtlantaFX named them — that is their vocabulary, not ours. The constants insulate the rest of the codebase from AtlantaFX's naming choices so that Ooloi plugins, tests, and call sites see a semantic vocabulary rooted in Ooloi's own domain concepts.

##### Grep invariant test

`frontend/test/clojure/ooloi/frontend/ui/core/colour_invariants_test.clj` scans all `.clj` files under `frontend/src/main/clojure/` for hex literals, `rgb(...)`/`rgba(...)` strings, `javafx.scene.paint.Color` constructors, and hardcoded `-fx-*-color` values. Lines with a `;; colour-literal-allowed: <reason>` comment are allowlisted; every other match is a build failure. A separate invariant check forbids inline `:style "-fx-..."` string literals outside `styles.clj` itself — every inline `:style` at a call site must reference a constant from the `styles` namespace.

#### How many background stops a control paints, and why you must not infer a token from one

A control's rendered background stops cannot be mapped back to the lookup variables that produced them, and nothing should try. The shapes differ, measured: a `TextField` and a `ComboBox` paint **two** stops, a `Spinner` paints **one**, and a `CheckBox` paints **none** — it leaves that to the `.box` its skin creates. So a rule of the form "the first stop is the border, the second is the face" holds for the controls it was written against and fails silently on the next one, painting or animating toward the wrong colour in whichever theme nobody happens to be looking at.

Where a token's **value** is wanted rather than a control's appearance, resolve the token instead: give the node a flat `-fx-background-color` of it and read the single colour that comes back. This works on any control, including one that paints no background of its own, because the reading gives it one. It also works for a token under a redefinition — reading `-color-bg-default` on a node carrying `error-style` yields whatever `error-style` makes it, so a value can be resolved without naming the token it is redefined to.

A token has one value whatever paints from it. That is what makes this survive a widget the code has never met: it either draws from the tokens in question and is affected, or does not and is left alone, with no rule to add either way.

#### Cascade mechanism — inspection point and reference values

Tests and debugging sessions that read paint state on AtlantaFX-themed input controls must read the correct JavaFX property and compare against the values below. The facts in this section are the specification for how Category 1 styling is observable from JavaFX.

**Inspection point.** `.getBackground().getFills()` — NOT `.getBorder().getStrokes()`. AtlantaFX does not use JavaFX's `Border` API. It simulates borders using a multi-stop `-fx-background-color` layer in which the outer stop references `-color-border-default` and the inner stop references `-color-bg-default`. `.getBorder()` returns `nil` on an AtlantaFX-themed text field. The two fills in `.getBackground().getFills()` are what must be read.

**Inspection point for control interiors (ListView).** A `ListView`'s own `.getBackground()` is `nil` — AtlantaFX paints the interior on the cells. Read the `.list-cell` fill (`.lookup(".list-cell")` → `.getBackground().getFills()`), not the `.list-view` node. `list-surface-style`'s render test in `cljfx_styling_test.clj` asserts the cell fill changes from baseline under the cascade and resolves differently per theme. The general rule it embodies: a colour or surface constant is verified by reading the *rendered* colour, never by a spec-level "constant applied" assertion — which passes even when the token, property, or mechanism is wrong.

**Reference values (Nord Dark).** Each row below is the result of applying a `:style` string to a `TextField` in a real Scene with the AtlantaFX Nord Dark stylesheet loaded, calling `.applyCss()` and `.layout()`, then reading `.getBackground().getFills()`:

| `:style` applied | Result `[outer stop, inner stop]` |
|---|---|
| Baseline (no override) | `[#5e6675, #2e3440]` — border default, bg default |
| `-color-bg-default: #ff0000;` | `[#5e6675 unchanged, #ff0000 cascaded]` |
| `-color-border-default: #ff0000;` | `[#ff0000 cascaded, #2e3440 unchanged]` |
| `-color-bg-default: -color-danger-muted; -color-border-default: -color-danger-emphasis;` | `[#bf616a, #684651]` — `danger-emphasis`, `danger-muted` |
| `-fx-background-color: #ff0000;` (direct) | `[#ff0000]` — multi-stop structure destroyed, single flat fill |

**Four invariants of the cascade mechanism:**

1. **Lookup variables cascade lazily.** Redefining `-color-*-default` on a descendant node is resolved through the parent chain at style application time, not at parse time. The JavaFX CSS engine evaluates lookup variables when it applies styles, so a redefinition in an inline `:style` string is picked up by AtlantaFX's own rules on the same pass.
2. **The cascade is non-destructive.** Redefining the *values* a multi-stop structure references preserves the structure itself. A Category 1 constant changes what `-color-bg-default` and `-color-border-default` resolve to inside the target node's subtree; AtlantaFX's own multi-stop rule is still the thing painting the control, so the simulated border is preserved.
3. **Direct `-fx-background-color` is the wrong mechanism for Category 1 targets.** It replaces the multi-stop layer with a single flat colour, erasing the simulated border entirely. Inline strings like `-fx-background-color: -color-accent-muted;` on a `TextField` produce a control without a border. Direct `-fx-background-color` is however the correct mechanism for Category 2 targets (see `panel-style`, `selected-style`) — regions that do not use multi-stop simulated borders.
4. **Self-referencing declarations resolve.** `-color-bg-default: -color-bg-default;` does not produce a CSS loop. The right-hand side is resolved against the parent scope because the current scope is in the process of being declared. Self-references can be used to force a node's cascade scope to re-read theme defaults, clearing any inherited styling from an ancestor. However, self-referencing `-color-fg-default: -color-fg-default;` on a node whose foreground is painted by that same token causes the value to resolve to null/transparent — the declaration and consumption are on the same node, creating a circular reference. This was discovered when `selected-style` as a Category 1 cascade made TitledPane disclosure arrows invisible.

Layer 1 tests read `.getBackground().getFills()` after `.applyCss()`, assert the returned list has the expected number of stops, and compare each stop to `Color/rgb` values encoding the exact Nord-palette hex values above.

#### Established Usage Patterns

The following patterns are established in the Ooloi codebase. New UI code should follow these conventions.

**Notifications** (severity-typed popup messages):

Notifications are shown via `(um/show-notification! mgr spec)` where `spec` is a map with `:message` (string), `:type` (`:info`, `:success`, `:warning`, `:error`), and optional `:timeout-ms` (auto-dismiss delay) and `:opacity` (default 0.8). Notifications do not create a Stage — they are rendered into a shared overlay Popup attached to the primary window.

The notification component (`ooloi-notification` in `ooloi.frontend.ui.core.cljfx`) is an `ext-instance-factory` that materialises an AtlantaFX `Notification` control. It resolves `:text-key` via `tr`, sets a default icon from the type, and applies the matching `notification-*-style` constant to the `.container` child node inside the Notification. `build-notification!` in `ui_manager.clj` is the materialisation wrapper called by the notification system.

**Why `.container` and not the Notification node itself:** AtlantaFX `Notification` extends `Control` (not `VBox`). The visual background and border are rendered on `.container` — an HBox child created by the Notification's Skin. Setting `-fx-background-radius` or `-color-notify-bg` on the Notification control has no effect on `.container`'s appearance. Since the Skin is instantiated lazily (not during construction), the style is applied via a `skinProperty` listener that fires when the Skin creates `.container`, followed by a `Platform/runLater` to ensure `.lookup(".container")` resolves.

**Overlay geometry, and why the stack is bounded.** Each notification occupies a **slot** — a `VBox` whose preferred height is one notification's minimum height plus the inter-notification spacing, carrying a square `Rectangle` clip bound to its own width and height, and animating its `maxHeight` from zero on entrance. The slots stack inside a single overlay `VBox` held by an always-on-top `Popup`. In the default bottom-right position the newest slot is inserted at index 0 and the Popup's anchor tracks the `VBox`'s height, so the stack grows *upward* from the corner with its lower edge pinned.

**Why the Popup's size follows its contents.** The Popup is exactly as large as the notifications it holds: no height when there are none, growing and shrinking with its slots. A Popup of fixed size covers its corner of the screen whether or not anything is showing, and takes the clicks meant for the windows beneath it. The slots animate their height so that the stack moves rather than jumps: an arriving notification's space opens before it fades in, and a leaving one fades out before its space closes, so the others glide into place. Both make the Popup's native window change size many times per notification. On macOS that exposes two defects in JavaFX's Metal pipeline, which Ooloi corrects in JavaFX rather than by keeping the Popup still ([ADR-0005](0005-JavaFX-and-Skija.md) §Correcting a Defect in JavaFX).

That geometry is why the number of notifications is capped rather than left to grow. Beyond the screen's capacity the topmost slots — the newest — are pushed above the screen edge, where they cannot be read or dismissed until the ones below them have been. An unbounded stack therefore displays *less* than a bounded one, behind an always-on-top column occupying that side of the screen. The bound is applied where notifications enter the registry, and counts only those that wait to be dismissed; see [ADR-0017](0017-System-Architecture.md) §Surfacing Unexpected Runtime Failures for the suppression rules that go with it.

**Notification token system.** AtlantaFX notifications use their own token system (`-color-notify-bg`, `-color-notify-fg`, `-color-notify-border`), NOT the generic `-color-bg-default` cascade. The `notification-*-style` constants target `-color-notify-bg` for the severity background and include corner radius. `notification-info-style` applies corner radius only — no background override, it uses the theme's default notification background.

Severity rendering is applied inline via `.setStyle` on `.container` — no CSS stylesheet file is involved. The style classes (`Styles/SUCCESS`, `Styles/WARNING`, `Styles/DANGER`) stay on the Notification node's style-class list because they set `-fx-icon-color` correctly; they do not conflict with the inline style on `.container`.

| Notification type | Style class (icon colour) | `-style` constant (on `.container`) |
|-------------------|---------------------------|---------------------|
| `:info` | `"notification"` `Styles/ELEVATED_2` | `styles/notification-info-style` |
| `:success` | `"notification"` `Styles/SUCCESS` `Styles/ELEVATED_2` | `styles/notification-success-style` |
| `:warning` | `"notification"` `Styles/WARNING` `Styles/ELEVATED_2` | `styles/notification-warning-style` |
| `:error` | `"notification"` `Styles/DANGER` `Styles/ELEVATED_2` | `styles/notification-error-style` |

Every type has its own constant. `notification-info-style` applies corner radius only (theme default background). The other three override `-color-notify-bg` with the severity-appropriate muted token.

**Window content** (headings, placeholder text):

| Purpose | Style classes | Example |
|---------|---------------|---------|
| Section heading | `Styles/TITLE_2` | Piece window placeholder |
| De-emphasised text | `Styles/TEXT_MUTED` | Placeholder/hint text |
| Combined heading + muted | `[Styles/TITLE_2 Styles/TEXT_MUTED]` | "Temporary Piece Window" label |

**Floating windows** (small auxiliary windows shown via `show-window!` — never bypassing the UI Manager):

*The baseline: most floating windows are not a category at all.* A floating window *with* chrome is simply a **non-modal decorated window** — the ordinary `show-window!` default (the blocking variety is `show-modal!`). Ooloi already has these: About, Settings, the Instrument Library, Piece windows. A MIDI-playback transport, a non-blocking inspector, or any "floating controls" window is the same thing — a decorated, non-modal, possibly `:window/always-on-top?` window. The OS chrome provides move, resize, and close for free; nothing special is needed, and such windows need no entry here. They are non-blocking dialogs, and the baseline already serves them.

Only **two patterns depart from that baseline**, and they diverge on chrome, resizing, and how the user moves them. The dividing question is whether the window's surface is *expressive* (a single shaped, coloured indicator) or *operational* (a grid of controls). They do not share a spec-key profile, with each other or with the baseline.

---

**1. Ambient indicators** (status presence — chrome-less, shaped, always-on-top):

This is the one genuine departure from the baseline — a window with *no* chrome.

The established pattern for small ambient indicators (session presence; future status pips). Chrome-less by design: the shape and colour *are* the signal, which native chrome forbids — this is the surface where styling is unrestricted, the deliberate counterpart to the monochrome title-bar glyph (see §"Window state glyph paradigm"). Spec-key profile:

| Spec key | Value | Purpose |
|----------|-------|---------|
| `:window/style` | `:transparent` | Allows the Scene fill to be transparent so non-rectangular shapes render cleanly. Auto-inferred Scene fill. |
| `:window/resizable?` | `false` | Content-sized; resizing is not a user need. |
| `:window/always-on-top?` | `true` | Stays visible above primary content windows. |
| `:window/preserve-previous-focus-on-open?` | `true` | Opening the window does not steal focus from the user's current input context — and, because the window nonetheless takes focus briefly on the way past, this is also what excludes it from the UI Manager's focus-order record, so it is never brought forward when another window closes. See §Metadata Keys for the mechanism. |
| `:window/persist?` | `true` (default) | Position memory inherits the standard `wire-geometry-listeners!` mechanism — debounced continuous persistence across unclean exits and within-session close→reopen cycles. |

Shape is achieved declaratively in the cljfx content spec via `-fx-background-radius` on the root container (pill, capsule, or full circle by parameter) plus `Styles/ELEVATED_3` for drop-shadow elevation. The shadow renders into a transparent margin around the painted shape — a uniform `:padding` on the outer StackPane — so it does not clip at the window edge. The first instance — the **collaboration palette** (`frontend/ui/app/collaboration_palette.clj`) — uses pill geometry and the `⇄` glyph. Each ambient indicator lives in a sibling `frontend/ui/app/<name>_palette.clj` namespace publishing its own `show-…!` / `close-…!` helpers against this profile.

*First-open position.* A chrome-less window gets no usable default placement — the OS/JavaFX auto-centres it, which is wrong for an ambient surface — so an ambient indicator **must supply explicit `:x` / `:y`** in its spec. The persisted-geometry merge in `show-window!` overrides these whenever saved geometry exists, so the explicit coordinates govern only the first-ever open. The *policy* for computing them is per-indicator: the collaboration palette mirrors the notification overlay to the opposite right-hand corner (ADR-0036).

*Drag-to-reposition.* A chrome-less window has no title bar, so the UI Manager synthesises window movement for chrome-less styles: a press-and-drag anywhere on the body translates the Stage, feeding the same `wire-geometry-listeners!` persistence path. A small movement threshold separates a drag from a click, so a stationary click still dispatches the body action; presses landing on an interactive control (the close badge, any button) do not initiate a drag (the `inside-interactive-control?` guard). The hover cursor switches to an open/closed hand over the draggable surface, replacing the missing title-bar affordance. This lives in `register-window!` in the UI Manager, keyed off chrome-less style, so every ambient indicator is repositionable with no per-palette code.

A chrome-less window opts out of dragging with **`:window/draggable? false`** (default `true`; the key is consulted only for chrome-less windows — decorated windows are always moved by their native title bar). The opt-out exists for transient chrome-less windows that must not be repositioned: the splash screen (`:undecorated`) sets it, since it is centred and short-lived. Ambient indicators leave it at the default and are draggable.

*Generic frame helper.* The StackPane wrapper, `Styles/ELEVATED_3` elevation, and hover-reveal close badge are provided as a single reusable function `palette-frame-spec` in `frontend/ui/core/palette.clj`. Concrete indicators call it with caller-supplied pieces:

| Key | Meaning |
|---|---|
| `:content` | cljfx node spec for the centre (a Label, a meter — anything). |
| `:background-style` | inline `:style` string for the StackPane (background colour, corner radius). Use a `styles.clj` constant. |
| `:dispatch-fn` | action dispatcher; the close badge calls it with `{:ooloi/event …}`. |
| `:dismiss-event` | keyword the close badge publishes on click. |
| `:close-button-id` | string node id (must be unique per Scene; convention `"<palette-name>-close"`). |

The frame helper exists so a new ambient indicator costs only the indicator-specific concerns (content, colours, dismiss event, lifecycle wiring) — never the close-badge plumbing or the StackPane scaffolding. The collaboration palette is the canonical worked example.

Animations (the breathing opacity cycle on the collaboration palette's glyph) follow the notification-animation precedent: long-lived `Timeline` lifecycle in `ui_manager.clj`, animation references held on manager atoms keyed by window-id, lifecycle bound to window open/close, duration constants tunable for tests.

---

**2. Tool palettes** (operational — decorated, resizable, reflowing):

This is not a departure from the baseline but a *specialisation* of it — a non-modal decorated window that adds resizing and reflowing-grid content. A tool palette's surface is entirely clickable controls — icons that insert notes, accidentals, key changes, dynamics, and so on. The ambient indicator's chrome-less whole-body drag cannot apply: there is no free surface to grab, and every pixel is an action target. Tool palettes therefore use **native decorated chrome** (this ADR sanctions native chrome): the OS title bar is the move handle, the window edges are the resize handles, and the OS provides minimise/close. None of it is synthesised; all of it is cross-platform. Spec-key profile:

| Spec key | Value | Purpose |
|----------|-------|---------|
| `:window/style` | `:decorated` | Native title bar = move handle; window edges = resize handles. No synthesised gesture. |
| `:window/resizable?` | `true` | The palette is reshaped by the user; content reflows. |
| `:window/persist?` | `true` (default) | Both size and position are remembered. |
| `:window/always-on-top?` | optional | A palette may float above content or sit among windows, per palette. |

Content is a reflowing grid — a JavaFX `FlowPane` / `TilePane` of icon buttons — so **orientation is emergent from the window's aspect ratio**: dragging the palette wide-and-short flows the icons into a horizontal strip, narrow-and-tall into a vertical strip, square into a grid. No explicit orientation control is needed; the window's shape is the orientation control.

A tool palette is a free-floating decorated window like every other Ooloi window. Ooloi is a multi-window application — each window is an independent top-level Stage managed by the UI Manager, with no shell or dock host — so tool palettes do not dock; there is no main window to dock into.

Tool palettes are a separate category with their own concrete namespace pattern (`frontend/ui/app/<name>_tool_palette.clj`). They do **not** use the ambient `palette-frame-spec` helper, the chrome-less drag gesture, or the explicit-`:x`/`:y` first-open rule (a decorated window places and sizes sensibly without help). Their specification and first implementation are tracked separately; this entry records the architectural decision that they are a distinct category from the ambient indicator, not a variant of it.

*Whether a palette takes keyboard focus is a property of the individual palette, not of the category.* The common case does not: a palette of icons that **select** what a subsequent click on a layout will insert — a quarter note, a harp diagram, a time-signature change — has no text entry and no reason to take focus away from the score the user is about to click into. Such a palette still shows selection state, so the user can see what is armed; selection and focus are independent, and conflating them is the mistake to avoid. But the category cannot forbid focus outright: a palette carrying a search field must receive keystrokes to be usable at all. The rule is therefore per palette, decided by whether the palette has anything to type into.

This is not merely a preference, because focus determines what the rest of the application believes the user is working on. `:active-window-id` follows keyboard focus, and `active-piece-id` derives from it by asking whether the active window is `:window/type :piece`. A palette that takes focus therefore makes `active-piece-id` nil, which disables File ▸ Close and Save As and turns the Save / Save As / Close actions into silent no-ops. Any palette that does take focus — the search-field case — must be reconciled with that, either by excluding it from the active-window record as ambient indicators are excluded, or by deriving the active piece from something other than raw focus. Deciding *how* belongs with the first palette that needs it; no spec key is introduced here, because none has a consumer yet.

**Window state glyph paradigm** (title-bar state indicators):

The `:window/title-decorators` mechanism uses a stable glyph alphabet, common across all windows. Glyphs prefix the tr-resolved title; cross-platform per-character title-bar colouring is not possible without abandoning native chrome, so glyphs are monochrome (OS-determined colour) — colour signals for state live in dedicated UI surfaces (e.g., the collaboration palette's green pill), not in title bars.

| Glyph | Codepoint | Meaning | First consumer |
|-------|-----------|---------|----------------|
| `●` | U+25CF | Modified / dirty (unsaved local changes) | Piece windows (future) |
| `⇄` | U+21C4 | Shared (window's subject is participating in a collaboration session) | IL window |

When multiple glyphs apply, they prefix in this canonical order: **dirty first, shared second**. Rationale: dirty is the more urgent, actionable state — the user can act on it (save); shared is a stable role marker. Piece windows showing both would render `● ⇄ Untitled Piece`. The piece window applies both — its `●` from the dirty flag ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §5) and its `⇄` from the `piece-shared?` predicate — as specified in [ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §5.

Windows opt in by declaring `:window/title-decorators` (see §Metadata Keys). The default `[]` means no prefix — the entire existing window population continues to render unchanged unless deliberately opted in. New state classes (e.g., read-only, view-only) should add to the alphabet here and document their ordering relative to existing glyphs before being adopted by individual windows.

**Form controls** (settings window, input validation):

| Purpose | Approach | Usage |
|---------|----------|-------|
| Flat icon button (reset) | `Styles/FLAT` style class | Reset-to-default buttons beside settings fields |
| Invalid input | `:error?` prop on formatter | Set declaratively at render time — the formatter applies the Category 1 `styles/error-style` via `:style` when `:error? true`. Carried by the dense text field, numeric field, combo box, spinner and checkbox, and threaded to its `:control` by `ooloi-labelled-field` |
| A refused commit | `rejection/play!` on the node | Imperative, because it is an event rather than a state: the field is restored, so what it holds is valid again and a standing colour would say otherwise. Face and border fade to the danger tokens and back, and the node's own style is put back when it finishes |
| Asking whether a value is acceptable | `:validate` prop on formatter | A closure `(fn [value] → nil \| failure)`, asked at the commit; a failure refuses it, and the control restores and signals rather than committing (§*Editor Field Commits* → *A commit can be refused*) |
| Reporting a refusal | `:on-reject` prop on formatter | Handed the failure once the value is back, carrying it to the window that mounted the field — the only place holding the UI Manager a notification needs |

`ooloi-dense-text-field`, `ooloi-dense-combo-box`, `ooloi-dense-spinner`, and `ooloi-labelled-field` all accept an `:error?` boolean prop. `ooloi-labelled-field` threads `:error?` through to its nested `:control`. A caller sets it from whatever tells it the displayed value is invalid and stays so:

```clojure
{:fx/type ofx/ooloi-dense-text-field
 :text-key :instrument.name
 :error? (not (setting-known-good? current))
 :on-action ...}
```

The declarative prop eliminates all dynamic style-class mutation for validation. There is no `.addStyleClass`/`.removeStyleClass` pair; the cljfx diff applies the correct `:style` on each render.

`:validate` and `:on-reject` are the transient counterpart: a refusal restores, signals and reports within the one commit, so a caller passing them keeps no state at all and an editor needs no per-field error map.

**Tile selection** (instrument and stave editors):

Tile-based editors (instrument library, stave editor) use `styles/selected-style` for the selected tile. The constant is assigned inline via `:style` in the tile's cljfx spec when the tile is in the selection set. `selected-style` is a Category 2 direct property (`-fx-background-color: -color-accent-muted;`) — NOT a lookup variable cascade — because containers can nest selectable children (musicians → instruments → staves), and a cascade would leak into descendants, making them appear selected. The mirror pattern (`.title` and `.content` set to `-fx-background-color: transparent;`) lets the parent's direct background show through without propagating.

**Windows** (About, Settings):

| Purpose | Approach | Notes |
|---------|----------|-------|
| Window title bar | `Styles/TITLE_3` or `Styles/TITLE_4` | Depending on window size |
| OK / Cancel buttons | Standard Button (no extra class) | AtlantaFX default styling is sufficient |
| Action buttons | `Styles/ACCENT` | For primary action emphasis |

**Plugin guidelines:** Plugins should use the same patterns. A plugin notification uses `:style-class (into ["notification"] [(get type->severity type)])`. A plugin window heading uses `:style-class ["title-3"]`. The string values (not the Java constants) travel over gRPC — `"title-3"` and `Styles/TITLE_3` are the same string at runtime.

#### Documented Exceptions

Three cases permit literal colour values in frontend source. Every occurrence must carry a `;; colour-literal-allowed: <reason>` comment — the grep invariant test enforces both the comment and its non-empty reason.

1. **Pre-theme rendering (splash screen).** The splash renders before AtlantaFX themes are loaded. It uses hardcoded CSS strings for branding colours that are constant regardless of theme: `:style "-fx-background-color: #1a1a2e;"` for the background, `:style "-fx-text-fill: white; ..."` for the progress label, and `:color "#000000cc"` for the drop shadow effect. These are cljfx spec properties, not Java API calls — but the colour values themselves are intentionally non-adaptive.

2. **Theme-aware transparency overlays.** The About window's translucent background implements both light and dark appearances directly using `rgba()` values that are chosen per-theme at construction time. This is legitimate because transparency blending over arbitrary content cannot be expressed as a single semantic token — the overlay must know the target luminance. The theme-branching logic lives in the shared `overlay-style` helper in `ui_manager.clj`; `about.clj` calls the helper rather than duplicating the literals. A custom `-color-scrim-*` semantic token could be introduced if a photographic scrim state becomes needed elsewhere, but currently adds indirection without semantic value.

3. **Skija surfaces.** Colours drawn by Skija — on score pages, notation previews and print output — are outside the theme system (§Theme-Independent Styling). Most arrive as data, in paintlists or from the user, and appear in no source file; a literal that Skija-side code does carry is marked like the two cases above.

#### Font Handling

Ooloi relies on the platform's system font as selected by JavaFX — no application-wide font override. AtlantaFX themes set font metrics (size, weight, family) through their CSS; the `Styles` typography classes (`TITLE_1` through `TITLE_4`, `TEXT`, `TEXT_BOLD`, `TEXT_CAPTION`, `TEXT_SMALL`) adjust size and weight relative to this base.

**Preferred approach:** Use `Styles` typography classes for all text sizing and weight. They respect the platform font and adapt to theme changes.

```clojure
;; ✅ PREFERRED — typography class handles size and weight
{:fx/type :label
 :text "Section Header"
 :style-class ["title-3"]}

;; ✅ ACCEPTABLE — interop equivalent
(-> (.getStyleClass label) (.add Styles/TITLE_3))
```

**When style classes are insufficient:** If a specific font size or weight is genuinely needed beyond what the typography classes provide (e.g., branding text in the splash screen), inline CSS font properties are acceptable. However, font *colour* must still use style classes or CSS semantic tokens — never hardcoded values, except in the documented exceptions above.

```clojure
;; Acceptable for special-purpose sizing (splash branding)
{:fx/type :label
 :style "-fx-font-size: 14px; -fx-font-weight: bold; -fx-text-fill: white;"}
;; Note: white text here is a documented exception (pre-theme rendering)
;; Outside of documented exceptions, always use style classes or semantic tokens
```

**Font family overrides are discouraged.** Specifying `-fx-font-family` ties the UI to a font that may not exist on all platforms. If a specific font family is ever required (e.g., for music-specific glyphs), it should be declared as a project-level decision and loaded as a resource, not hardcoded in individual components.

#### Theme State Ownership and Propagation

Theme independence works only if exactly one place owns which theme is active. That owner is the
`:ui/theme` **app setting** (ADR-0043) — not the theme namespace, not the UI Manager, not any window.
`ui/core/theme.clj` provides pure functions only: the theme-keyword → stylesheet-URI mapping,
`apply-theme!` (sets the global user-agent stylesheet), and the `toggle-theme!` / `set-dark-mode!`
convenience writers. It holds no state; it reads the current theme from the setting.

A theme change therefore travels the ordinary settings path, with no special case:

1. Something writes `:ui/theme` — the Settings window, a menu command, or `toggle-theme!`.
2. The settings system publishes `{:type :setting-changed :key :ui/theme …}` on the `:app-settings`
   category of the frontend event bus (ADR-0031).
3. The UI Manager's `:app-settings` subscriber calls `apply-theme-to-all!`.

`apply-theme-to-all!` sets the global user-agent stylesheet once, and because a UA stylesheet
propagates to every Scene automatically, no window, renderer or menu host needs per-scene stylesheet
manipulation. What it must handle are the three things the UA stylesheet cannot reach:

- **Dynamic menu text.** It calls `refresh-menu-text!`, because some labels name the *other* theme
  ("Switch to Light Mode"), so the theme change alters the text, not merely the styling.
- **Inline styles.** It walks the window registry for nodes whose inline style is theme-branched —
  identified by the CSS id `#theme-dependent-overlay` — and recomputes them. These exist only under
  the documented transparency-overlay exception above; a node styled by tokens needs nothing.
- **Notification severity.** The notification overlay Stage picks up the global UA theme like any
  other Scene. Its severity colours are applied inline to the skin's container node, and are token
  references, so they re-resolve without intervention.

The native window behind a Stage needs nothing from this pass. On macOS `build-window!` gives it the
colour of the root's background and has it follow that background, so it changes when the stylesheet
does. It shows for a frame or two in the new strip whenever a window is made larger, because JavaFX's
Metal pipeline paints after macOS has enlarged the window, and left to JavaFX it is white.

The rule that generalises: **anything that cannot be expressed as a token is a propagation
obligation.** Every entry in the list above exists because something escaped the token system, and
each is therefore a cost of the corresponding exception — which is the practical argument for keeping
those exceptions as narrow as they are.

#### Icons — Ikonli Material Design 2

Icons are font glyphs, not images, supplied by [Ikonli](https://kordamp.org/ikonli/) — the
`ikonli-javafx` and `ikonli-material2-pack` artifacts, declared in both `shared/project.clj` and
`frontend/project.clj`. This follows from theme independence: a font glyph takes its colour from CSS,
so it adapts across themes; a bitmap does not, and would need a second asset per theme.

An icon is a `FontIcon` node constructed from a **string literal** (`"mdal-info"`, `"mdmz-warning"`) —
no enum import is needed from Clojure — and being a `Node` it can go anywhere JavaFX accepts one:
`Notification.setGraphic`, `Button.setGraphic`, `MenuItem.setGraphic`.

```clojure
(FontIcon. "mdal-info")
(doto (FontIcon. "mdal-check") (.setIconSize 24))
```

**Colour is inherited, never set.** `FontIcon` takes the `-fx-icon-color` CSS property from its parent
control, and the AtlantaFX severity classes (`.success`, `.warning`, `.danger`, `.accent`) set that
property. An icon placed inside a severity-styled control is therefore correctly coloured with no code
— and setting an icon colour explicitly is the same violation as any other hardcoded colour.

The established conventions: notification severities use `mdal-info`, `mdal-check`, `mdmz-warning` and
`mdal-error` for `:info`, `:success`, `:warning` and `:error` respectively; `mdmz-undo` marks a
reset-to-default control.

### Command Descriptors (Menu Specialisation)

Menu items in Ooloi are defined as **command descriptors** — pure maps that each describe a single menu command. A command descriptor holds everything needed to render a menu item: the i18n text key, the keyboard accelerator, an enablement predicate, and the action handler. This eliminates duplication — each command is defined once, and the menu bar is generated from the collection of descriptors.

```clojure
;; A command descriptor — one per menu action
{:id :ui/connect
 :text-key :menu.file.connect                    ; ADR-0039 translation key
 :accelerator {:key :O :mods [:shortcut :shift]}  ; Platform-aware shortcut
 :enabled? (fn [state] (:backend-ready? state))    ; When is this command available?
 :on-action {:event/type :ui/connect-dialog}}      ; What happens when selected
```

A small pure rendering function transforms each descriptor into a cljfx menu-item map. At render time, it applies the `:enabled?` predicate against current UI state to produce a concrete `:disable` boolean, and resolves `:text-key` to `:text` via `tr` (consistent with ADR-0039 — no translation keys in a materialised cljfx map):

```clojure
;; What the rendering function produces from the descriptor above
{:fx/type :menu-item
 :text "Connect to server…"      ; resolved from :menu.file.connect via tr
 :accelerator {:key :O :mods [:shortcut :shift]}
 :disable true   ; result of (not ((:enabled? cmd) current-state))
 :on-action {:event/type :ui/connect-dialog}}
```

The menu bar itself is also pure data. A function assembles descriptors into a cljfx MenuBar spec, and the result is rendered like any other cljfx component. This is the same pure-map-to-cljfx pattern used for windows.

**Accelerators** in Ooloi always use `:mods [:shortcut ...]` — never hardcoded `:meta` or `:control`. The `:shortcut` modifier resolves to Cmd on macOS and Ctrl on other platforms at the JavaFX/cljfx level.

**macOS system menu bar** (the menu bar embedded in the macOS top bar rather than in the window frame) is controlled by `:use-system-menu-bar` on the MenuBar spec. MenuBar specs are produced by the UI toolkit layer, which injects this flag based on an injectable OS predicate. Developer-authored and plugin-authored specs never contain this flag — infrastructure decides, specifications don't know.

**Stub commands** are descriptors with `(constantly false)` as their enablement predicate and no `:on-action`. They exist to stabilise menu structure during early development. They are intentionally inert and do not imply feature commitment.

### Accelerator Architecture

Keyboard shortcuts must work whether the menu bar lives in the window, in the macOS system bar, or in
the native application menu — three surfaces, so three layers:

1. **MenuItem accelerators.** `build-menu-item!` calls `.setAccelerator` on each item. This is what
   serves a menu bar present in the scene graph — the per-window bars on Windows and Linux.
2. **Scene-level accelerators (Windows/Linux only).** `collect-accelerators` derives
   `KeyCodeCombination` → handler pairs from the command catalogue, taking every command that carries
   both an `:accelerator` and an `:on-action`. They are registered in a `:window/on-open`, bound to
   that window's own scene, because the embedded menu bar exists per window. **Every window that can
   act on a piece registers them, and only those windows do**: `open-piece-window!` for a piece
   window and `open-layout-window!` for a layout window — the two production call sites, and the same
   pair that build the bars. Not used on macOS: there the system menu bar already carries MenuItem
   accelerators as native key equivalents (layer 1).
3. **Native Cocoa accelerators.** `setup-macos-app-menu!` gives the application-menu items native key
   equivalents via `native-modifier-map`, which maps to `META_DOWN` rather than `SHORTCUT_DOWN` —
   NSMenuFX inspects `getMeta()` directly and does not resolve the platform-agnostic modifier.

**A spinner leaves the shortcuts to the menus.** macOS tries the menus only with a key press that
nothing in the window has used, and JavaFX's spinner uses up every key press while its number can be
typed. So `ooloi-dense-spinner` passes on every press with the shortcut key down, except those that work
on the text of the number, such as Cut, Copy, Paste and Select All. Undo is not among them: Cmd-Z in a
spinner is Ooloi's undo, never that of the text.

The catalogue is the source of truth for every binding; the maintained table of current assignments is
in the [Frontend Architecture Guide](../guides/FRONTEND_ARCHITECTURE_GUIDE.md) §*Appendix: Key Bindings*.

Note the asymmetry with the `:shortcut` rule above: **specifications** always use `:mods [:shortcut …]`,
and only layer 3 — infrastructure, not specification — translates it to a native modifier.

### Dynamic Enablement and the Modal Menu Gate

Menu enablement is not fixed at materialisation. It is re-evaluated continuously, through one seam.

**The single-source seam.** `refresh-menu-text!` re-evaluates every command's `:enabled?` predicate
against the **live** combined-app system map — read from a provider installed once at startup, not
threaded in by the caller — and applies the result to **both** menu surfaces in one pass:

- **Surface A** — the JavaFX `MenuBar`: File/Edit/View and the rest, on every platform, including the
  `useSystemMenuBar` bar on macOS. Each item's stored `:enabled?` predicate is re-evaluated and
  `.setDisable` applied; Glass reflects that into the macOS system bar.
- **Surface B** — the macOS application menu (About, Settings). Its enabled state must be set on the
  native `NSMenuItem` through JFA, because a JavaFX `.setDisable` on the item *handle* does not
  propagate: the converter binds no `disableProperty`. See §*macOS native integration* above for the
  interop, and for why this additionally requires `autoenablesItems` to be NO.

The refresh is **idempotent**, and that is what makes it reliable. Because it reads the one live
source, any trigger — a locale change, a collaboration-state change, undo/redo, a theme toggle, a
window lifecycle event — produces correct enablement, and the menu cannot be left stale by whichever
refresh happened to run last. Sourcing the state inside the refresh rather than from the caller is
load-bearing: a stateless caller resolving predicates against an empty map would otherwise clobber
enablement that another seam had just set correctly.

**The modal gate.** An `APPLICATION_MODAL` window blocks input to every other *window* — but a menu
surface is not a window, and the macOS system menu bar in particular is not subject to that block. So
without intervention a structural command (New, Open, a locale change) could fire from behind a modal,
against state the modal assumes is frozen. The gate closes this by making effective enablement carry
one extra live term:

```clojure
(and (not (application-modal-open? manager))
     ((:enabled? cmd) live-state))
```

`application-modal-open?` is true when either modal entry point is blocking input: a **registered**
`APPLICATION_MODAL` Stage in the window registry — the `show-window!` path, where the Stage itself is
the source of truth — **or** the transient blocking dialog from `show-modal!`, which is not registered
and so raises a flag on the manager for the duration of its nested event loop.

Because the refresh already re-evaluates *every* item, ANDing this single term gates all commands
uniformly: no blanket disable, and no per-item bookkeeping to restore afterwards. When the modal
closes, the next idempotent refresh re-evaluates with the modal absent and each command returns to its
own predicate.

The two paths drive the refresh differently, and the blocking one has a subtlety worth stating.
The registered path rides the `:window-lifecycle` bus (`:window-shown` / `:window-hidden` /
`:window-closed`) — the same subscriber seam every other refresh uses. The blocking path drives the
refresh from inside `show-modal!`: raise the flag and refresh (disable) *before* `.showAndWait`, then
**re-assert after the show** via `.setOnShown` and a deferred refresh, then lower the flag and refresh
(restore) in a `finally`. The re-assertion is not belt-and-braces: showing the Stage makes Glass
re-sync the `useSystemMenuBar` native menu and reset the application submenu's `autoenablesItems` to
YES, so a Surface B disable applied only before `.showAndWait` is clobbered by the on-display
validation pass.

Platform differences follow from where the items live. On macOS, About and Settings are gated on
Surface B, while Quit, Hide, Hide Others and Show All are unconditionally valid and stay enabled. On
Windows and Linux, About/Settings/Quit are ordinary MenuBar commands gated on Surface A like any
other. The notification overlay is a separate Stage and `Popup`, not in the window registry and not a
menu item, so the gate has no path to it and notification dismissal is unaffected.

### Validation Strategy

```clojure
(defn validate-window-spec
  "Validates window specification map following ADR-0018 event validation pattern.

   Validates:
   - Persistent windows must have :window/id
   - Position/size maps have correct structure
   - Field names are kebab-case keywords

   Note: :fx/type is NOT expected in window specs. It is added internally by
   build-window! when constructing the cljfx stage description. Window specs
   passed to show-window! are plain maps with :window/* keys and :window/content.

   Returns: spec if valid
   Throws: ExceptionInfo with descriptive message if validation fails"
  [spec]
  (when-not (map? spec)
    (throw (ex-info "Window spec must be a map" {:spec spec})))

  (when (and (not (false? (:window/persist? spec))) (not (:window/id spec)))
    (throw (ex-info "Persistent window must have :window/id" {:spec spec})))

  spec)  
```  
  
### Window Manager Integration

The implementation uses an atom + lock architecture for thread-safe persistence. Window geometry is persisted on close (immediate), move, and resize (debounced 250ms) — not just on shutdown. An in-memory atom is the source of truth; disk writes are serialized via a lock. `show-window!` restores persisted geometry on open. Windows with `:window/persist? false` (e.g. splash screen) skip both persistence and restore.

```clojure
;; show-window! restores persisted geometry (when :window/persist? is true, the default)
(defn show-window! [manager spec]
  (let [persisted (when (get spec :window/persist? true)
                    (persistence/get-persisted-geometry (:window/id spec)))
        merged-spec (if persisted
                      (merge spec
                             {:x     (get-in persisted [:position :x])
                              :y     (get-in persisted [:position :y])
                              :width  (get-in persisted [:size :width])
                              :height (get-in persisted [:size :height])})
                      spec)
        stage (register-window! manager merged-spec)]
    ...))

;; register-window! wires debounced geometry listeners (when :window/persist? is true)
;; Each property change resets a 250ms timer; persist fires once when changes stop
(defn- wire-geometry-listeners! [stage window-id manager]
  ;; Listeners on xProperty, yProperty, widthProperty, heightProperty
  ;; Each calls schedule-geometry-persist! which debounces via ScheduledExecutorService
  ...)

;; close-window! cancels any pending debounce timer and persists immediately
(defn close-window! [manager window-id]
  (when-let [stage (get @(:window-registry manager) window-id)]
    ;; Cancel pending debounce — close persists immediately
    (when-let [pending (get @(:geometry-timers manager) window-id)]
      (.cancel pending false))
    (let [geom (window/stage-geometry stage)]
      ;; Geometry only — whatever else a window kind keeps is written by its own
      ;; :window/on-close, which has already run by here
      (persistence/persist-window!
        {:id window-id :title (:title geom)
         :position {:x (:x geom) :y (:y geom)}
         :size {:width (:width geom) :height (:height geom)}
         :state :normal}))
    (window/close! stage)
    ...))

;; persist-window! is thread-safe: atom swap + disk write under lock
(defn persist-window! [state-map]
  (ensure-loaded!)
  (swap! window-states merge-window-state state-map)
  (locking persistence-lock
    (save-window-state @window-states)))
```

**Several writers, one record.** `merge-window-state` (inside `persist-window!`) is a **shallow merge** into the entry matching `:id`, not a replace: keys the incoming map omits are preserved. This lets more than one writer update a window's record independently. **The geometry writers write geometry and nothing else** — `:position`, `:size`, `:title`, `:state` — because they hold a Stage and nothing else, so any further value they wrote could only be a constant, and a constant landing on top of a real one is how a remembered value is lost. Whatever a window kind keeps besides geometry is therefore written from its own `:window/on-close`, where that value lives: a **layout window** persists its scale and its scroll position (the ScrollPane's `hvalue`/`vvalue` — a fraction of the scrollable extent rather than a pixel offset, so it still means something when the window comes back a different size), and a **piece window** persists its **interior view state** — both panes' `>` expansion maps and the split-divider proportion — and with it **which windows the piece owned and in what order they were stacked** — and only that. Each owned window's own arrangement stays on its own record, reached by its own `:window/id` and merged by `show-window!` as any window's is; what the piece's record adds are the two facts no per-window record can express, that the window was open at all and where it sat in the stack. This is the same division the next paragraph draws between the registry and the session list, applied one level down, and it is what lets an owned window come back when its piece opens without ever entering the session list ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §7). The two coexist on the one record, keyed by the piece's UUID (stable across sessions): the on-close write runs first, while the window is still live, and `close-window!`'s geometry write follows in the same close, neither clobbering the other. On open, `show-piece-window!` seeds the expansion maps from the record and applies the divider *after* layout via `Platform.runLater` — setting a `SplitPane` divider before it lays out is unreliable (JDK-8092863). A record carrying only geometry — every window kind that keeps nothing of its own, and every not-yet-arranged piece — restores exactly as before.

**Two layers: per-window state, and session membership.** The record above answers *how was this window arranged* — where it sat, how big it was, and whatever else its kind keeps. It cannot answer *was it open*. A record exists for every window that has ever been shown, and nothing in it distinguishes a window the user closed last week from one that was on screen when the application quit. That second fact is not per-window at all; it is a property of the session. So it lives in its own file beside `window-registry.edn`: an ordered list of the windows open at quit, front-most first, written once at quit and read once at startup. Each entry carries `:window/id`, `:window/type`, and `:window/title`, and nothing else — no geometry, no view state, and no separate piece id, since a piece window's `:window/id` *is* its piece UUID (a string; see [ADR-0012](0012-Persisting-Pieces.md)) and recording it twice would duplicate state the registry already holds. `:window/title` is the window's *undecorated* display name — the piece's `:title`, or its filename stem when saved-but-untitled, without the `●`/`⇄` glyphs (see §*Dynamic window titles* above; ADR-0053 §5): a display fact, never a path — a filename may be stored and shown, a path may not ([ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md)). It is here because it is the one thing that survives a piece the next launch cannot reopen: the title would need the file that failed to load, and the filename lives in the unreachable catalogue, so without it a skipped piece could not be named to the user. This is not the duplicated state the piece-id rule guards against — the display name is the window's human label, recoverable from nowhere else once the piece is ungettable.

The division of labour between the two layers is strict, and it is what keeps restore small: **restore reopens windows; it does not restore their state.** The startup restore arm dispatches each entry's `:window/type` to the call that opens that kind of window — the same call the corresponding menu item makes — and from that point every mechanism above runs unchanged. `show-window!` merges the persisted geometry; the window kind's own open path seeds whatever interior state it keeps, as it does when the user opens that window by hand. Restore therefore contains no geometry code and no view-state code, and it inherits every future addition to the per-window record for free.

**Membership is the restorer map.** A window spec holds live atoms, `spec-fn`s and handlers, so it cannot be serialised and a snapshot can never be replayed into a window. Restore must map a recorded type to a *call*, which means every restorable window kind needs one entry in that map regardless. Deriving membership from the same map costs nothing further and removes a whole class of drift: a window is snapshot-eligible exactly when something knows how to reopen it, so there can be no entry without an opener and no opener the session list ignores. Types absent from the map — dialogs, ambient indicators — are simply never recorded. The cost, stated plainly, is that a new restorable window kind takes one declaration, and omitting it means the window does not come back.

**A recorded type the map does not hold is skipped, not fatal.** Deriving membership removes the drift *within* a build; it cannot speak for a file written by a different one. The session list is data read from disk, so it can name a window kind this build has no restorer for — a downgrade, or a kind withdrawn between versions. Such an entry is skipped exactly as an unresolvable piece is: a persistent error notification naming the window by its `:window/title` through `:notification.restore.unknown-type` — *"this version of Ooloi doesn't have that kind of window"* — and the walk carries on. It carries its own message rather than the generic one because the condition is detected and specific, which is the same rule the failure types below follow.

**A piece the list names but `open-by-uuid` cannot reopen is skipped, not fatal.** The file may have moved, been deleted, been replaced, or become corrupt since the last quit — every entry was restorable when written, so any failure means something changed underneath it. Restore skips that window (it opens none, and the serialised one-at-a-time walk does not stall on the gap) and raises a persistent error notification that **names the piece by its `:window/title`** and states a per-type reason. **Every** `open-by-uuid` failure type ([ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md) §7) carries its own message — the file was moved or deleted (`:piece-not-found`); its location is no longer known (`:piece-not-in-catalogue`); the file now holds a different piece (`:piece-uuid-mismatch`); it cannot be read (`:file-access-denied`); it is too large for the available memory (`:insufficient-memory`); it is no longer an Ooloi piece (`:not-an-ooloi-piece`); a newer version of Ooloi saved it (`:unsupported-piece-format`); it is damaged or unreadable (`:invalid-piece-file`); its recorded location is no longer a file (`:invalid-file-selection`); or a different piece with the same identity is already open (`:piece-uuid-collision`) — and only the genuinely unforeseen `:open-failed` falls back to a plain "could not be reopened." None are lumped. The mapping — `{:open-failure <type>}` → a `:notification.restore.*` `tr` key, `%{name}` interpolated — is `restore-failure-message-key`, one auditable place: a `case` of ten explicit arms with `:open-failed` as the sole default. The rest of the session restores around the gap. This reuses [ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md) §7's typed-failure → notification contract, but not its `open-piece-token!` entry point, whose own `cp/future` would break the one-at-a-time ordering.

**Timing follows from the same division.** The Quit save pass ([Frontend Architecture Guide §3.4](../guides/FRONTEND_ARCHITECTURE_GUIDE.md#34-quitting-the-same-decision-across-every-piece)) closes each window as its piece is resolved, and those are ordinary closes: the `:window/on-close` hooks run and the immediate geometry write runs, per window, correctly. What the closes destroy is only the per-session fact — a closed window leaves both the window registry and the focus-order record. The session list is therefore **captured before the pass**, because that is the only moment it exists, and **written after the pass succeeds**, because an abandoned quit must leave nothing behind on disk.

**Only what can actually be restored is written.** A piece the pass resolved as `:saved` is written — it now has a location, whether it already had one or the save-mode picker supplied it. A `:discarded` piece is never written: the user has just said they did not want those changes, and restoring the window would contradict them. A `:clean` piece is written only if a location was already recorded for it at capture. That last condition is not a nicety — a piece minted by New carries no location, so nothing recorded one for it, and the untouched untitled piece the application opens at startup would otherwise be written into every snapshot and fail to resolve on every subsequent launch.

**Restore reads the list; it does not consume it.** The file is left in place once startup has processed it, and is replaced wholesale by the next quit that succeeds. It is a *record of the last session*, not a message handed from one run to the next, and the distinction only matters when a run ends badly: after a crash, a kill, or a power loss, the list from the last clean quit is still there, so the next launch reopens that session rather than presenting an empty desktop. Replaying it is idempotent — reopening the windows you left open is exactly what leaving them open asked for. This mirrors `window-registry.edn`, which is likewise never removed.

The cost is accepted knowingly: a list whose entries have become unresolvable will report them at every launch until a clean quit rewrites it, since only a quit ever replaces the file. That is a notification each time, not a failure — an entry that cannot be resolved is skipped and the rest of the session restores around it — and the alternative trades it for losing the session outright whenever the application does not exit cleanly, which is the worse bargain.

**Restore opens one window at a time**, waiting for each to be registered and on screen before opening the next. The opens are asynchronous — resolving a piece by UUID is a backend call, and the window is built on the JavaFX thread — so firing them concurrently leaves registration order, and therefore the restored stacking order, undetermined. Determinism is the requirement here, not speed: a session of twenty-five windows takes as long as it takes.

**But it does not wait for ever.** Each wait is bounded; on expiry restore gives up on that window with the generic "could not be reopened" message — nothing at that point knows why it failed to arrive — and moves to the next entry. The bound spans only the window's construction and its registration, the backend resolution having already completed before the wait begins, so it is generous, and expiring on a slow but correct open costs a spurious notification and a window landing out of stacking order. An unbounded wait costs incomparably more: a restorer that starts an open which never registers would park the walk for the life of the process, taking every remaining window, the untitled fallback and `:app-ready` with it — and silently, since nothing throws and nothing is written. This is the same bargain the Quit save pass strikes on its own waits, for the same reason: on expiry, proceed rather than stall.

### Application startup: window-set, menu, and readiness

Startup is orchestrated by `start-app!` in a fixed order, so that "the application is ready" means "its windows are on screen", not merely "the process launched":

1. **Splash.** `start-app!` shows the splash screen and brings the system up behind it (backend components, gRPC, the UI Manager).
2. **Menu host.** When the splash closes, the menu host is installed *first*. On macOS this is the single global system menu bar (see *Platform-split menus* below); on Windows/Linux there is no global menu, so the per-window bars instead arrive with their windows in step 3.
3. **The startup window-set.** `open-startup-windows!` then opens the initial set of windows. There is no fixed "open the untitled piece" step; the rule is an **invariant** — *if no piece window would be on screen, open one*. First the **restore arm** reopens the windows recorded in the session list (§*Two layers: per-window state, and session membership*), one at a time and back-most first so the recorded stacking order is reproduced, skipping any piece whose UUID no longer resolves. Then, if that left **no piece window** on screen — no session at all, or every recorded piece skipped — the **untitled fallback** runs: mint one New untitled, unsaved backend piece (`SRV/new-piece`, off the JAT) and open its subscribed window through `open-piece-window!`. Note the fallback gates on *piece* windows specifically, so a session that restored only the Instrument Library still falls through to a New piece. The set is whatever actually opens.
4. **Readiness last.** `:app-ready` is published only once the whole window-set has opened and registered — never partway. `open-startup-windows!` owns the signal and fires it when the set settles, so a restore that opens nothing, or fails partway, cannot starve readiness (the ADR-0031 ordering guarantee).

Every startup window is keyed by its **piece UUID**, like any other piece window — there is no distinguished `:untitled-piece` id. Code that needs "the startup piece window" looks it up by kind (`ui-manager/piece-windows`), never by a fixed id.

#### Platform-split menus

Both the menu structure and the menu bar's location are platform-specific, by design.

The menus themselves are declared per platform in `menus.clj`, and differ only in where the three
standard application commands sit — which is a parity decision, not a structural one:

| Platform | Menus | About / Settings / Quit |
|---|---|---|
| macOS | File, Edit, View, Collaboration, Window, Help | In the NSMenuFX application menu |
| Windows | File, Edit, View, Collaboration, Tools, Window, Help | Exit in File, Options in Tools, About in Help |
| Linux | File, Edit, View, Collaboration, Window, Help | Quit in File, Settings in Edit, About in Help |

Each platform's structure is assembled from **shared item fragments** — file items, edit items, view
items, collaboration items — so a command is declared once and placed per platform; a separator is the
keyword `:---`. The Collaboration menu carries the session commands (host, terminate, invite, connect,
disconnect); the Collaborators *panel* toggle belongs under Window with the other panel toggles.

Where the bar *lives* is likewise platform-specific:

- **macOS** has one **global system menu bar**, installed once at startup (step 2) and shared by every window. No window attaches a menu of its own; a second bar inside a window would duplicate a menu already on screen.
- **Windows / Linux** have no global menu, so **each window that can act on a piece carries its own**. `open-piece-window!` and `open-layout-window!` are platform-sensitive: on those platforms each builds a `MenuBar` for the window it opens and attaches it (with the command accelerators) to that window's scene; on macOS neither attaches one. Every window that can act on a piece therefore has a working menu on every platform, however it was opened — New, Open, session restore, a double-click on a layout, or a piece reopening the windows it owned.

**The bar is the ordinary platform bar in both cases, never a reduced one.** Each command carries its own `:enabled?`, and those predicates read the foremost window: Close acts on the window in front, Save and Save As on the piece that owns it, File ▸ Open keeps its two meanings. So a layout window takes the same bar a piece window does and the commands decide for themselves what is available from it — no per-window-kind menu structure, and nothing to keep in step.

Because the menu can exist in *many* places on Windows/Linux (one bar per such window), dynamic menu-text updates — locale changes, enablement-driven labels — go through a **multi-bar `refresh-menu-text!`**: it walks the whole window registry and refreshes a bar wherever it finds one, and updates the single global bar on macOS. Walking the registry rather than a list of window kinds is what makes a kind that later acquires a bar need no change there. The command descriptors (the menu *items*) are identical across platforms; only their *placement* and *refresh fan-out* differ.

The same multiplicity governs one further piece of per-menu state. Each **Edit** menu records itself while it is pulled down, through show and hide handlers installed where the bar is built — the one point every bar on every platform passes through. The undo/redo items' text is a backend-supplied description that may be fetched only while something is displaying it ([ADR-0015](0015-Undo-and-Redo.md) §Description Localisation), and "something" here is an open Edit menu, of which there may be several.

The same multi-bar fan-out carries one further piece of dynamic content: the Window menu's live list of the open piece windows, spliced below the static commands on each surface by `refresh-window-menus!` — the sibling of `refresh-menu-text!`, iterating the same per-window bars and macOS host bar. Unlike the command items, these entries are driven by the window registry rather than the command descriptors; see [ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §5.

#### macOS native integration

The macOS global menu bar above is not only *placed* differently — its **application menu**, the bold
app-name menu carrying About, Hide, Hide Others, Show All and Quit, cannot be built with JavaFX at
all. Ooloi reaches past the toolkit into Cocoa to build it. *Why* it does so, which libraries were
chosen, and Ooloi's position on the unmaintained one are in
[ADR-0005](0005-JavaFX-and-Skija.md) §*Going Past the Toolkit*; what follows is how it works and what
to watch for.

Platform detection is always `platform/macos?` from `ooloi.shared.platform` — never a raw
`System/getProperty` check.

**The conversion chain.** A native menu click ends up invoking an ordinary JavaFX event handler,
through five steps:

1. `setup-macos-app-menu!` builds JavaFX `MenuItem`s with `onAction` handlers, as anywhere else.
2. `MenuToolkit.setApplicationMenu` calls `MenuConverter.convert`, which iterates them.
3. `MenuItemConverter.convert` wraps each JavaFX `EventHandler` in a `FoundationCallback` — a JNA
   callback registered with the Objective-C runtime.
4. Native `NSMenuItem`s are created via `initWithTitle(title, callbackSelector, keyEquivalent)`, with
   that callback as target.
5. On a click, AppKit sends the callback selector to the callback target, which invokes the JavaFX
   handler.

**The standard items and how each is wired.** Three go through the callback chain; three are answered
by the system directly.

| Item | ObjC selector | Target | How it is built |
|---|---|---|---|
| About Ooloi | FoundationCallback | callback target | JavaFX MenuItem, `onAction` → action-handlers |
| Settings… ⌘, | FoundationCallback | callback target | JavaFX MenuItem with accelerator |
| Hide Ooloi ⌘H | `hide:` | NSApp | `MenuToolkit.createHideMenuItem` → JFA proxy |
| Hide Others ⌥⌘H | `hideOtherApplications:` | NSWorkspace | `MenuToolkit.createHideOthersMenuItem` → JFA proxy |
| Show All | `unhideAllApplications:` | NSApp | native target/action, patched after conversion — see below |
| Quit Ooloi ⌘Q | FoundationCallback | callback target | JavaFX MenuItem, `onAction` → action-handlers |

**The menu title.** A JavaFX application's bold menu-bar title defaults to "java".
`set-native-app-menu-title!` reaches `NSApplication.sharedApplication.mainMenu.itemAtIndex(0)`
through JFA and sets both the item title and its submenu title to "Ooloi" natively.

##### Known NSMenuFX defects, and their workarounds

**Show All sends the wrong selector.** `MacNativeAdapter.showAllWindows()` calls `[NSApp unhide:]`
rather than `[NSApp unhideAllApplications:]`. `unhide:` merely reverses `hide:` for the current
application, so after "Hide Others" — the one situation in which a user reaches for Show All — it is
a no-op. JFA's `NSApplication` interface does not declare `unhideAllApplications`, so the fix patches
the native item directly, after NSMenuFX has finished converting:

```clojure
;; Overwrite the Show All item's target/action, bypassing the buggy callback.
(let [ns-app      (NSApplication/sharedApplication)
      app-submenu (.submenu (.itemAtIndex (.mainMenu ns-app) 0))
      show-all    (.itemAtIndex app-submenu 6)]        ; 0-indexed position
  (.setTarget show-all (ObjcToJava/toID ns-app))
  (.setAction show-all (Foundation/createSelector "unhideAllApplications:"))
  ;; Disable auto-validation so manual setEnabled: states hold. The BOOL must be an
  ;; ID-wrapped 0 inside an explicit Object[] — see the interop rules below.
  (Foundation/invoke (ObjcToJava/toID app-submenu)
                     "setAutoenablesItems:" (into-array Object [(ID. (long 0))])))
```

This replaces a four-hop chain (native click → callback → JavaFX handler → message send) with the
direct native target/action pair a Cocoa application would use.

**`setAutoenablesItems: NO` will not stay set.** Without it, `NSMenuValidation` re-evaluates — and
re-enables — items every time the menu is displayed, so any manual `setEnabled: NO` is undone. But
setting it once at construction is *not enough*: JavaFX/Glass re-syncs the `useSystemMenuBar` native
menu at startup and on window lifecycle events, resetting `autoenablesItems` back to YES. Verified by
reading the property back at runtime. **It must therefore be re-asserted on every refresh** — the
application-modal menu gate does so on the same pass that sets the items' enabled state, after the
re-sync. The trade-off is that Hide Others and Show All no longer auto-grey when inapplicable, which
is acceptable since both are effectively always valid.

**A cautionary case: this call was silently broken and nothing noticed.** It was originally written in
the bare-argument form, which raises `No matching method` because Clojure does not auto-pack varargs —
and the exception was swallowed by a surrounding `try`. Auto-validation was never actually disabled.
Nothing appeared wrong, because Show All worked anyway (NSApp answers `unhideAllApplications:`
regardless of validation state), so the defect stayed invisible until the modal gate needed a manual
disable to hold. Two lessons carried in the rules below: interop that *appears* to work may never have
executed, and a `try` around native calls hides exactly that.

##### JFA `Foundation.invoke` — two rules that are not obvious

When JFA's typed proxies lack a method, `Foundation.invoke` sends an arbitrary Objective-C message.
Two interop rules govern it, and violating either fails **silently**:

```clojure
;; 1. Selector arguments are Java varargs (Object...), and Clojure does NOT auto-pack a
;;    bare trailing argument. They must be an explicit Object[]:
(Foundation/invoke target-id "isEnabled"   (into-array Object []))       ; no args
(Foundation/invoke target-id "setEnabled:" (into-array Object [arg]))    ; one arg
;;    A bare argument raises IllegalArgumentException: No matching method invoke found.

;; 2. An ObjC primitive (BOOL, integer) must be an ID wrapping the numeric value — it
;;    marshals as the raw native word. A java.lang.Boolean or Integer is accepted and
;;    then IGNORED: the message is sent, but the argument never reaches the parameter.
(Foundation/invoke item-id "setEnabled:" (into-array Object [(ID. (long 0))]))  ; NO
(Foundation/invoke item-id "setEnabled:" (into-array Object [(ID. (long 1))]))  ; YES
```

- `Foundation/invoke(ID, String, Object...)` — builds the selector from the string and sends it.
- `Foundation/createSelector(String)` — returns a `Pointer` for `NSMenuItem.setAction`.
- `ObjcToJava/toID(Object)` — extracts the native Foundation ID from a JFA proxy.
- `ID` (`de.jangassen.jfa.foundation.ID`) — wraps a native word. Construct `(ID. (long n))` to pass a
  primitive; read a BOOL return with `(.booleanValue (Foundation/invoke id "isEnabled" (into-array Object [])))`.

Both rules were verified at runtime against the live native menu. This is how the codebase closes gaps
in JFA's interface declarations without forking it — and, more generally, it is the escape hatch that
makes any future NSMenuFX defect patchable from outside ([ADR-0005](0005-JavaFX-and-Skija.md)).

##### Testing against the native app menu: it is process-global, and it kills the JVM

The application menu is **one per process**, installed once by `setup-macos-app-menu!`. Two
consequences govern every test that touches it, and both have cost real debugging time.

**A failed native index terminates the process.** Indexing past the end of an `NSMenu` raises an
Objective-C `NSInternalInconsistencyException` — *"Invalid parameter not satisfying: index <
[_itemArray count]"* — which aborts the JVM with `SIGABRT` (exit 134). It is **not** a Java exception:
the surrounding `(try … (catch Exception _))` never sees it, no Clojure stack is printed, and the
run dies where it stands rather than failing a check. `.numberOfItems` is available directly on the
JFA proxy (no `Foundation/invoke` needed) and is the way to ask before indexing.

**Per-manager state is not evidence that the process-global menu exists.** A UI Manager's
`:macos-menu-items` atom is populated by `setup-macos-app-menu!` — but a *test* can populate it
directly, and one does, to assert that `refresh-menu-text!` relabels those items. That same function
ends by calling `set-macos-app-menu-enablement!`, which reaches into the native menu. If the process
never installed it, the submenu is empty and the run aborts.

This produces a failure with a memorably misleading signature: **the namespace passes in a suite and
kills the JVM when run alone.** In a suite, some earlier namespace has already installed the
process-global menu, so the native call succeeds. Alone, nothing has. It looks like load-order
non-determinism and is nothing of the kind.

So, for any test that drives `refresh-menu-text!` or otherwise reaches the app menu:

- If the subject is **the native menu**, install it first — `init-menu-bar-host!`, as
  `menu_bar_test` and `stacking_order_test` do.
- If the subject is **something else** that merely happens to route through it — menu-item text,
  locale refresh — stub `menus/set-macos-app-menu-enablement!`. It is a collaborator, not the
  thing under test.
- Never take a populated `:macos-menu-items` as licence to touch the native menu.

**Production verifies the layout before indexing it, so this is no longer only a test hazard.** The
guidance above is about not *provoking* the abort from a test; it left the same abort reachable in a
running application, since the two sites that index the app submenu — the Show All patch and the
application-modal menu gate — did so on the strength of an expected layout. They now read
`.numberOfItems` first and raise an ordinary `ex-info` when the submenu is shorter than the index
they need, which the surrounding catch records. An unexpected menu therefore degrades to a recorded
failure rather than killing the process.

This matters beyond tidiness: an aborted process is the one failure mode no boundary can report.
The catches at these sites exist to keep failures visible, and an Objective-C exception walks past
every one of them — so the only defence is not to make the call that raises it. The measured case:
in a JVM that has not run `setup-macos-app-menu!`, the main menu holds a single item titled "java"
whose submenu holds **zero**, so indexing it at 0 was already out of range.

**Catch `LinkageError` beside `Exception` at every native site.** `UnsatisfiedLinkError`,
`NoClassDefFoundError` and `ExceptionInInitializerError` — the three ways a native library fails to
load, and the ones these sites will meet on a platform without Cocoa — are all `LinkageError`
subclasses, and nothing else is. `catch Exception` alone misses them; `catch Throwable` catches them
but also swallows `StackOverflowError`, which ADR-0017 warns can destroy the very diagnostic it was
carrying. Naming `LinkageError` matches the clause to the condition, which is what ADR-0017's rule
on deliberate catches requires.

## Benefits

✅ **Matches event pattern** - Events already use pure maps with namespace-qualified keys  
✅ **Fulfills design requirement** - "plugins send cljfx maps directly"  
✅ **Zero serialization complexity** - Maps serialize over gRPC transparently  
✅ **Maximum flexibility** - Any cljfx component works immediately  
✅ **Plugin-friendly** - Standard cljfx + `:window/` metadata  
✅ **Simple validation** - Custom validator like `validate-event-structure`  
✅ **Namespace separation** - `:window/`, `:fx/`, `:event/` domains clear  
✅ **No translation layer** - Direct rendering via cljfx  
✅ **Extensible** - New metadata keys don't break existing code  

## Trade-offs

❌ **No compile-time type safety** - Typos caught at runtime  
❌ **No IDE autocomplete** - Can't discover available `:window/` keys  
❌ **Less documentation** - No defrecord docstring or field docs  
❌ **Runtime validation only** - Errors appear when window created  

## Alternatives Considered

### Constructor Functions

Provide constructor functions (e.g., `create-dialog-spec`, `create-window-spec`) that return validated cljfx maps with proper metadata. Functions offer API guidance and parameter validation while still producing pure data.

**Rejected because:**
- Adds unnecessary abstraction layer between plugin and UI
- Requires plugins to import constructor functions (shared dependency)
- Less flexible - each window type needs a constructor
- Inconsistent with event pattern (events use raw maps)
- Doesn't align with design requirement: "plugins send cljfx maps directly"

### Defrecords with Protocol Conversion

Use defrecords for UI specifications with compile-time type safety, then convert to cljfx maps via protocol at render time.

**Rejected because:**
- Breaks plugin architecture - defrecords don't serialize simply over gRPC
- Requires complex transit serialization in gRPC layer
- Two-step process (create record → convert to map) adds complexity
- Contradicts existing event pattern (pure maps)
- Directly contradicts ADR-0038: "plugins send cljfx maps directly"
- Musical elements use defrecords because they're domain models with behavior; UI specs are transient boundary data

## Comparison to Musical Elements

### Why Musical Elements Use Defrecords

Musical elements (Pitch, Rest, Measure) are **domain models with behavior**:

1. **Long-lived** - Exist throughout composition lifecycle
2. **Complex relationships** - Hierarchical structure, VPD addressing
3. **Trait membership** - Implement RhythmicItem, TakesAttachment, etc.
4. **Cached** - Hash-consing for memory efficiency
5. **Local computation** - Methods operate on musical semantics
6. **Type-based dispatch** - Different behavior for Pitch vs Rest vs Chord

Musical elements need:
- Compile-time type safety (can't accidentally create invalid Pitch)
- Protocol dispatch (same operation, different implementations)
- Performance optimization (hash-consing)
- Rich behavior (duration calculations, transposition, etc.)

### Why UI Specs Use Maps

UI specifications are **transient data crossing boundaries**:

1. **Short-lived** - Created on demand, rendered, discarded
2. **No behavior** - Pure data describing what to render
3. **Serialization-heavy** - Cross gRPC boundary frequently
4. **Plugin-generated** - Backend/plugins define UI
5. **Declarative** - Describe structure, not behavior
6. **Flexible schema** - New metadata shouldn't break existing code

UI specs need:
- Simple serialization (already works with gRPC)
- Plugin independence (standard cljfx knowledge)
- Flexible extension (new `:window/` keys)
- No compilation requirement (dynamic plugin loading)

### The Pattern

**Domain models** (long-lived, behavioral) → Defrecords + Traits
**Boundary data** (transient, descriptive) → Pure Maps + Validation

This is consistent with how events work: they're boundary data, so they're maps.

## Integration Points

### With cljfx Rendering

```clojure
;; Frontend code publishes a request; the UI Manager creates the Stage internally.
;; It does NOT call show-window! — see §Architectural Invariants — and it does NOT
;; materialise content itself with create-component, which would freeze that content
;; at the locale active when the window opened (§All Window Content Must Live Inside
;; the Renderer Spec). It declares a spec-fn and a state atom, and the pipeline does
;; the rest.
(defn show-about! [manager dispatch-fn]
  (fx/assert-fx-thread!)
  (wr/request-window-open! manager
    {:window/id        :about
     :window/type      :dialog
     :window/spec-fn   (fn [_] (about-content-spec manager))
     :window/handler   dispatch-fn
     :window/state     (atom {:_v 0})
     :window/title-key :window.about.title}))

;; Theme application is global — one call sets the UA stylesheet for all windows
;; (Application/setUserAgentStylesheet sets it once for the entire application)
(theme/apply-theme!)
;; All Scenes inherit the theme automatically — no per-scene stylesheet manipulation
```

### With Persistence Layer

```clojure
;; Geometry persists on every close, move, and resize via atom + lock.
;; close-window! captures geometry before closing:
(persistence/persist-window!
  {:id window-id :title (:title geom)
   :position {:x (:x geom) :y (:y geom)}
   :size {:width (:width geom) :height (:height geom)}
   :state :normal})

;; On window open, show-window! restores persisted geometry:
(when-let [persisted (persistence/get-persisted-geometry (:window/id spec))]
  ;; Merge persisted x/y/width/height into spec, overriding defaults
  ...)

;; JavaFX property listeners on xProperty, yProperty, widthProperty,
;; heightProperty trigger persist-window! on every move and resize.
;; No shutdown-only save — state is always current on disk.
```

### With gRPC/Plugin Communication

```clojure
;; Plugin/backend sends UI request
(api-call client "show-dialog"
  {:fx/type :stage
   :window/id :plugin-settings
   :window/title-key :plugin.settings.title  ; → "Plugin Settings"
   :scene {:fx/type :scene
           :root {:fx/type :v-box
                  :children [...]}}})

;; Frontend receives, validates, and publishes the open request —
;; never calling show-window! itself (§Architectural Invariants)
(defn handle-show-dialog [manager spec]
  (validate-window-spec spec)
  (wr/request-window-open! manager spec))

;; No serialization issues - it's just a map
```

### With Event Handler Resolution

**Backend Plugins (Over gRPC):**

Backend and remote plugins use symbolic event handlers (maps) because functions don't serialize over gRPC. For Ooloi-standard translation, they use `ooloi-button` (the custom component var), referenced by qualified symbol:

```clojure
;; Backend plugin sends ooloi-button spec with symbolic handler
{:fx/type 'ooloi.frontend.ui.core.cljfx/ooloi-button
 :text-key :common.save   ; → "Save" resolved by ooloi-button via tr
 :on-action {:event/type :plugin/save-settings
             :plugin-id :my-plugin}}
;; NOTE: future capability — backend-described dialogs not yet implemented
```

**Frontend Plugins (Local):**

Frontend plugins reference Clojure vars directly — no serialization needed:

```clojure
;; Frontend plugin uses ooloi-button var directly, with function handler
{:fx/type ooloi-button
 :text-key :common.save   ; → "Save"
 :on-action (fn [event] (save-local-settings!))}

;; OR using symbolic handlers if preferred for consistency with backend plugins
{:fx/type ooloi-button
 :text-key :common.save
 :on-action {:event/type :frontend-plugin/save-settings}}
```

**Key Distinction:**
- **Serialization boundary determines handler format and how `:fx/type` is expressed**
- Backend plugins → qualified symbols (serializable), symbolic handlers (required)
- Frontend plugins → direct var references, direct functions (allowed) or symbolic (optional)
- Same spec structure, different serialisation form of `:fx/type`

## Consequences

**Positive:**
- Backend plugins can define UI using standard cljfx knowledge
- Frontend plugins can use direct callback functions (no serialization overhead)
- No translation layer needed between backend and frontend
- gRPC serialization works transparently for backend plugins
- New window types don't require framework changes
- Consistent with existing event pattern
- Simple to reason about and debug
- Automatic theme application ensures visual consistency
- Theme changes apply system-wide without spec updates
- Plugin location (backend vs frontend) determines handler format naturally

**Negative:**
- Runtime validation only (no compile-time safety)
- No IDE autocomplete for `:window/` metadata keys
- Documentation must be explicit (no defrecord field docs)
- Typos in metadata keys caught at runtime

**Neutral:**
- Validation function must be maintained as `:window/` keys evolve
- Documentation needs to clearly explain metadata key usage
- Plugin developers need to understand `:window/` namespace convention

## Related ADRs

- **ADR-0018:** API gRPC Interface and Events - Establishes event structure pattern (pure maps)
- **ADR-0038:** Backend-Authoritative Rendering - Defines cljfx responsibilities ("Windows, menus, input handlers")
- **ADR-0039:** Localisation Architecture - Requires all UI strings use translation keys
- **ADR-0003:** Plugins - Plugin architecture requirements
- **ADR-0043:** Frontend Settings - Application preferences system with registry-driven Settings window
- **ADR-0053:** The Piece Window and Piece Preferences - The piece window consuming this format: title decorators, dynamic title, and the spec-fn window pipeline
- **ADR-0061:** Local and Global Changes in the User Interface - How far a gesture on the page reaches, and the key that makes it global
