# Ooloi Frontend Architecture Guide

> Together with the [Polymorphic API Guide](POLYMORPHIC_API_GUIDE.md) and the [Timewalking Guide](TIMEWALKING_GUIDE.md), this document forms a central gateway into Ooloi's architecture. The Polymorphic API Guide explains how musical structures are exposed and manipulated through Ooloi's polymorphic command surface. The Timewalking Guide explains how musical structure is traversed and transformed. This guide explains how those structures become an interactive, distributed, GPU‑accelerated application.
>
> This guide walks through the Ooloi frontend architecture: its principles, boundaries, event flow, rendering model, window lifecycle, settings system, localisation discipline, and collaboration context handling.
>
> It is written for architects and experienced developers — including those who are not Clojure programmers — who genuinely want to understand how Ooloi works from the inside. It assumes technical maturity and does not dilute architectural ideas, but it also does not retreat into abstraction. The aim is clarity without distance, and precision without coldness.
>
> This guide is a structural and conceptual exploration of the frontend architecture. It complements the formal ADRs and plugin documentation by focusing on how the pieces fit together, how they behave in practice, and what kind of discipline makes them cohere. Low‑level details are defined formally in the relevant ADRs, which are linked throughout; here we stay at the structural level and examine how those formal decisions become a working, coherent system.

---

## Table of Contents

1. [The Frontend Is Not a Viewer](#1-the-frontend-is-not-a-viewer)
2. [Opening a Window (Minimal Example)](#2-opening-a-window-minimal-example)
3. [The Window Lifecycle Invariant](#3-the-window-lifecycle-invariant)
   - [3.6 Piece-Owned Windows](#36-piece-owned-windows)
4. [Pure Builders and Materialisation](#4-pure-builders-and-materialisation)
   - [4.1 Two-Level Abstraction](#41-two-level-abstraction)
   - [4.2 Why This Separation Exists](#42-why-this-separation-exists)
   - [4.3 cljfx Spec Over Java Interop](#43-cljfx-spec-over-java-interop)
   - [4.4 Custom cljfx Component Functions](#44-custom-cljfx-component-functions)
     - [Entity Editors](#entity-editors)
     - [What a Committed Name Becomes](#what-a-committed-name-becomes)
   - [4.5 Per-Window Reactive Renderer](#45-per-window-reactive-renderer)
   - [4.6 Style Classes — The setAll() Trap](#46-style-classes--the-setall-trap)
   - [4.7 JavaFX Event Phases and the Interactive Control Guard](#47-javafx-event-phases-and-the-interactive-control-guard)
   - [4.8 Nested TitledPane Event Handling](#48-nested-titledpane-event-handling)
5. [Event Architecture](#5-event-architecture)
   - [5.4 Local and Global Changes: Option or Ctrl](#54-local-and-global-changes-option-or-ctrl)
6. [The JAT Boundary](#6-the-jat-boundary)
   - [6.6 Teardown: Why the Application Does Not Drain the Pool](#66-teardown-why-the-application-does-not-drain-the-pool)
   - [6.7 Rendering and the JAT: Rules for the Score Viewport](#67-rendering-and-the-jat-rules-for-the-score-viewport)
7. [Rendering Pipeline](#7-rendering-pipeline)
8. [Fetch Coordination and Viewport Logic](#8-fetch-coordination-and-viewport-logic)
9. [Localisation Architecture](#9-localisation-architecture)
   - [9.8 Locale Reactivity and the Renderer Boundary](#98-locale-reactivity-and-the-renderer-boundary)
10. [Settings System](#10-settings-system)
11. [Collaboration and Transport Switching](#11-collaboration-and-transport-switching)
12. [Testing Model](#12-testing-model)
    - [12.5 Test Isolation Infrastructure](#125-test-isolation-infrastructure)
      - [The Keyboard Does Nothing Until a Window Is Clicked](#the-keyboard-does-nothing-until-a-window-is-clicked)
      - [Java Dies in `objc_msgSend` During Start-Up](#java-dies-in-objc_msgsend-during-start-up)
      - [Java Dies in `agxaAssertBufferIsValid` When a Window Grows](#java-dies-in-agxaassertbufferisvalid-when-a-window-grows)
13. [Architectural Invariants](#13-architectural-invariants)
14. [Concluding Perspective](#14-concluding-perspective)
- [Appendix: Key Bindings](#appendix-key-bindings)
- [Appendix: Upgrading JavaFX](#appendix-upgrading-javafx)
  - [Corrections That Go When JavaFX Is Fixed](#corrections-that-go-when-javafx-is-fixed)
  - [What Stays, and an Upgrade Can Break](#what-stays-and-an-upgrade-can-break)
  - [Going Through an Upgrade](#going-through-an-upgrade)

---

## 1. The Frontend Is Not a Viewer

In architectural terms, this type of frontend is sometimes called “terminal.” That word can sound dismissive, as if the frontend were merely a thin wrapper around something more important. That is not what it means here.

Terminal means that the frontend stands at the end of a decision pipeline whose authority resides elsewhere.

Ooloi’s backend is the single semantic authority for musical state. It owns pitch representation, time signatures, key signatures, remembered alterations, layout computation, and the full rendering pipeline. When a piece changes, the backend determines what that change *means* and how it affects the structure of the score.

The frontend executes those decisions — and execution in this context is serious work.

The frontend is a computationally strong system in its own right. It:

* Maintains multi‑layer caches of rendering data.
* Records Skija Pictures from paintlists and rasterises them into tiles on the GPU.
* Performs parallel computation for Picture recording and data preparation.
* Transforms UI gestures into granular backend API calls.
* Manages distributed event streams and collaboration state.

It may process vast amounts of data. It may parallelise aggressively. It may prioritise, batch, and schedule work. None of this makes it authoritative — but it does make it powerful.

Authority, in Ooloi, is defined by who decides the shape of musical truth.

The frontend does **not** hold semantic authority.

It may construct local copies of musical data, transform them, prepare command payloads, and batch mutations in order to interact smoothly with the backend. It may mutate these local representations freely. But those mutations are provisional and have no authoritative status.

Only the backend decides whether a mutation becomes part of musical truth.

If the frontend is discarded entirely and rebuilt from backend state, the musical result must be identical. This is the litmus test that governs the entire architecture (see [ADR‑0038](../ADRs/0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)).

The distinction is subtle but central:

* The backend decides.
* The frontend computes, executes, renders, and interacts.

That separation makes determinism, distributed collaboration, and multi‑mode transport possible without architectural compromise. It ensures that rendering, caching, and interaction complexity never erodes semantic closure.

The remainder of this guide explores how that principle is made real — through lifecycle control, event architecture, rendering boundaries, threading discipline, localisation invariants, and transport independence.

### A Note for Frontend Framework Developers

Developers coming from frameworks such as React, Vue, or other DOM‑centric systems may initially experience this architecture as unusually disciplined, even rigid. Modern web frameworks often encourage local component state, cascading updates, and implicit call chains through a hierarchy. Over time, that flexibility can drift into entangled state flows that are difficult to reason about.

Ooloi deliberately chooses a different balance.

The goal is not to demote the frontend or constrain frontend developers. It is to make large‑scale musical determinism possible. Scores are not ephemeral UI state; they are structured, interdependent semantic systems. A single pitch change can affect accidentals, key context, layout, spacing, and engraving decisions across large regions.

Allowing arbitrary local mutation in the UI would compromise reproducibility and distributed collaboration. Instead, Ooloi channels all semantic change through a single authoritative backend, while giving the frontend significant computational responsibility for rendering, caching, scheduling, and interaction.

If anything, this increases the frontend's architectural importance. It must remain disciplined precisely because it is powerful.

There is a further reason for this discipline that is easy to overlook: **plugins are first‑class citizens in Ooloi.**

A backend plugin — running in the server process, potentially across a network — must be able to declare that it has an associated window, settings panel, or toolbar contribution. It must be able to describe the contents of that UI, its validation rules, its localisation keys, and its event subscriptions. And it must do all of this without ever touching a JavaFX object.

This is why UI structure is expressed as pure data (cljfx specs, setting declarations, command descriptors, localisation keys). Data can travel across the wire. Data can be validated, composed, and projected by infrastructure that the plugin author never sees. An imperative widget API cannot do any of this safely.

The same principle ripples through the entire frontend:

* A plugin declares its settings as piece settings — they appear automatically in the Piece Preferences window, validated and localised ([ADR-0003](../ADRs/0003-Plugins.md) §Backend Plugin Settings).
* A plugin declares commands via data descriptors — they appear in menus with correct keyboard shortcuts and localisation.
* A plugin declares event subscriptions by category — they receive events through the same bus as core code.
* A plugin describes a window as a cljfx spec — it is materialised, lifecycle‑managed, and geometry‑persisted by the same UI Manager.

None of this requires the plugin to import JavaFX classes, manipulate scene graphs, or manage threads. The frontend infrastructure handles materialisation. The plugin speaks in data.

To make this possible, Java interop is confined to a minimal set of infrastructure files along two axes. **Window content** — the widgets and formatting inside a window — carries the only content-level interop, in `cljfx.clj` (the `ooloi-*` component internals: event filters, property listeners, style mirroring, drag-over handlers); everything else describing window content is pure cljfx data. **Window creation and management** — Stage/Scene construction, modality, geometry, lifecycle, and the window registry — is the materialisation layer, in `window.clj` (Stage/Scene building) and `ui_manager.clj` (Stage lifecycle, owner chain, registry). Every window module, event handler, and spec function outside these files operates exclusively on Clojure data. Specs compose freely from standard cljfx types (`:h-box`, `:v-box`, `:region`, `:label`, etc.) for layout and static content, plus `ooloi-*` component functions for responsive, interactive components that require JavaFX interop underneath. This vocabulary, together with the map-form event dispatch pipeline, is the complete interface between the application layer and JavaFX. Everything above it is data — generatable, testable, and portable across all transport modes.

This is what the apparent rigidity protects. It is not rigidity for its own sake. It is the structural precondition for a plugin system where third‑party extensions operate at the same level of architectural integrity as core code — across process boundaries, across network boundaries, and across trust boundaries.

The result is a system where:

* Semantic truth is centralised and deterministic.
* Rendering and interaction are high‑performance and parallel.
* Collaboration modes do not alter structural guarantees.
* Plugins participate as peers, not as guests.

This architecture preserves clarity at scale.

---

## 2. Opening a Window (Minimal Example)

Architectural discussions are clearer when grounded in something concrete. So we will begin with the simplest visible act a frontend can perform: opening a window.

In Ooloi, even this small step reflects several invariants: lifecycle authority, localisation discipline, and separation between pure description and materialisation.

### 2.1 Localisation First

There are no hardcoded user-facing strings in the frontend. This is not a stylistic preference; it is an architectural rule defined in [ADR‑0039](../ADRs/0039-Localisation-Architecture.md). The full localisation architecture is described in Section 9; here we introduce only what is needed to read the first example.

Every visible string is declared and resolved through translation keys.

In many places keys appear *indirectly* (e.g. window specs, command descriptors, notification specs). To keep build-time verification strict even when static analysis cannot “see” the eventual `tr` call site, the frontend uses `tr-declare` — a no-op key declaration function consumed by the verification tooling.

```clojure
(tr-declare
  {:hello.window/title "Hello"
   :hello.label/text  "Hello, Ooloi"})
```

The UI does not embed literal text. It references keys.

### 2.2 A Minimal Window via the UI Manager

Before looking at the example, one architectural point must be absolutely clear:

Ooloi uses **cljfx specifications** to describe UI structure.

UI content is not constructed imperatively and not mutated through widget references. It is expressed as immutable Clojure data using cljfx’s declarative model (`:fx/type`, `:children`, `:style-class`, `:text-key`, etc.). That data is then materialised into real JavaFX objects on the JavaFX Application Thread.

This is not an aesthetic choice. It is foundational to the architecture:

* It keeps UI description pure and testable.
* It allows structural reasoning about UI state.
* It keeps localisation, settings, and plugin-driven composition uniform.
* It prevents hidden state drift through ad-hoc widget mutation.

Window lifecycle is handled by the UI Manager, but window *content* is described using cljfx specs.

One detail matters for correctness: the UI Manager owns window lifecycle. Frontend code supplies a **plain map with `:window/*` metadata** describing what the window is and how to render it; it does not construct `Stage` or `Scene` directly, and it does not call `show-window!` directly ([ADR‑0042](../ADRs/0042-UI-Specification-Format.md)). It does not materialise the content either — it declares a **spec function** and a **state atom**, and the UI Manager's pipeline builds the renderer, mounts it, and tears it down.

A minimal example illustrates the pattern:

```clojure
(require '[ooloi.frontend.ui.core.window-request :as wr])

(tr-declare
  {:hello.window/title "Hello"
   :hello.label/text  "Hello, Ooloi"})

(defn- hello-content-spec [_state]
  {:fx/type :v-box
   :children [{:fx/type :label
               :text-key :hello.label/text}]})

(defn show-hello! [ui-manager]
  (wr/request-window-open! ui-manager
    {:window/id        :hello
     :window/title-key :hello.window/title
     :window/spec-fn   hello-content-spec
     :window/state     (atom {})}))
```

This shows the intended layering:

1. Window identity and lifecycle metadata are `:window/*` keys.
2. Content is a pure function of window state returning a cljfx description — **not** a materialised node. The UI Manager creates a renderer from it, so every later `swap!` of the state atom re-evaluates the spec and cljfx patches only what changed.
3. The request goes through the `window-request` facade, which supplies the event `:type` itself and publishes to `:window-requests`; the UI Manager subscriber creates the Stage.
4. User-facing strings are translation keys, resolved by `tr` **on each render pass** ([ADR‑0039](../ADRs/0039-Localisation-Architecture.md)) — which is what makes the window locale-reactive for free.

**Why the spec function rather than a materialised node.** It would be possible to build the content once with `cljfx/create-component` + `cljfx/instance` and pass the resulting node as `:window/content`. Do not: content materialised once is never re-evaluated, so its strings keep whatever locale was active when the window opened and do not follow a language change (ADR‑0042, *All Window Content Must Live Inside the Renderer Spec*). One-time materialisation is correct only where nothing a language change touches is on screen: `show-confirmation!`, which is transient and dismissed before a locale could change under it; the splash screen, gone before the user could change one; and the collaboration palette, which declares its content as `:window/content-spec` and carries no translated text (§9.8).

The pattern is consistent whether a window is simple or complex. For windows that need imperative wiring — an action handler on a specific button, a focus request after construction — the private spec function may use `ext-on-instance-lifecycle` to attach behaviour at node creation time ([ADR‑0042](../ADRs/0042-UI-Specification-Format.md)). Section 4 covers this in full.

### 2.3 What Happens Internally

When `:window-open-requested` arrives at the UI Manager's `:window-requests` subscriber, it calls `show-window!` internally. That triggers a concrete, disciplined sequence:

1. **Singleton behaviour**: if a matching window already exists (as defined by `window-id-match?`), the existing `Stage` is brought to the front, `:window-focused` is published, and the Stage is returned.
2. **First-open placement**: `place-window` treats the spec's `:x`, `:y`, `:width` and `:height` as a request — it fits the window to the screen and staggers it clear of windows already showing, so two windows asking for the same position do not open exactly on top of each other ([ADR‑0042](../ADRs/0042-UI-Specification-Format.md) §First-open placement).
3. **Geometry restoration**: if the window participates in persistence (`:window/persist?` not false), its persisted position overrides the placement, and so does its persisted size when the window is resizable — a non-resizable window's size belongs to the code that sized it for its content. That is the whole of what `show-window!` merges. Anything else a window kind remembers — a piece window's pane arrangement, a layout window's scale and scroll position — is the window's own to read from its record as it opens (§3.5).
4. **Window construction**: `register-window!` builds the `Stage` from the spec.
5. **macOS ownership**: on macOS, if a menu-bar host stage exists, the new window is owned by it so the system menu bar is inherited.
6. **Lifecycle wiring**:

   * Native close requests (the window “X”) are intercepted; a window may run its own `:window/on-close-request` hook first (a piece window asks *Save / Don't Save / Cancel* when its piece has unsaved changes — §3.3), otherwise the close routes straight through `close-window!`.
   * Geometry listeners are attached and debounced persistence is scheduled after move/resize.
   * The stage is registered under `:window/id`.
7. **Showing**: unless `:ui-mode` is `:headless`, the stage is shown, and the recorded stacking order is then reasserted (`restore-stacking-order!`): showing a window restacks the windows already open — on macOS, where every managed window is a sibling under the menu-bar host, by creation order — so the order the user left them in has to be put back.
8. **Open hook**: the window's `:window/on-open`, if declared, runs with `{:window/id :window/state :stage}`.
9. **Event publication**: a `:window-opened` event is published to the `:window-lifecycle` category.

Even this minimal path demonstrates three recurring principles:

* Lifecycle authority is centralised.
* UI structure is declared as data.
* Visible strings are represented as localisation keys.

From here, we can expand the example — adding interaction, backend calls, and rendering — while preserving these invariants.

### 2.4 Confirmation and Custom Components

Windows are the general lifecycle mechanism. Three other pieces complete the common interaction vocabulary.

**Confirmation dialogs.** `show-confirmation!` in `ooloi.frontend.ui.core.confirmation-dialog` is the blocking confirmation helper. It takes the UI Manager and a message, builds a message + button-bar spec, and shows it through the blocking entry point `show-modal!`; it blocks synchronously on the JAT via `.showAndWait` and returns `true` on OK or `false` on Cancel/Esc/close. The dialog is a transient application-modal `Stage` — never a JavaFX `Dialog` or `Alert` — that is not registered and has no ongoing lifecycle. An optional **third button** (`:third {:text-key … :value …}`) extends the binary answer for a *Save / Don't Save / Cancel* style decision: it returns a caller-supplied, non-boolean `:value` (a boolean throws — `true`/`false` stay reserved for OK/Cancel), while callers that pass none keep the unchanged binary contract. Each of the three buttons takes an optional label (`:text-key`) and `:style`, and the buttons are ordered by platform convention (`platform-order-buttons`: the affirmative last on macOS/GNOME, first on Windows, for both the two- and three-button shapes). The close gesture uses all of this — a Save / Don't Save / Cancel prompt with platform-resolved wording (`discard-label-key`, `save-changes-message-key`) and a warning-styled discard button.

**Modal dialogs in general.** A modal is a window with `:window/modality :application-modal`, built by the same core as any window. There are two entry points, distinguished by **control flow, not by modality**: `show-window!` for a registered, non-blocking modal (the normal path — e.g. the connect dialog), and `show-modal!` for a transient, blocking one (`.showAndWait`, synchronous return — used only by `show-confirmation!`). There is one modal node type, a `Stage`. Every modal is owned, on **every** platform, via `select-owner-stage` (focused managed window → macOS menu-bar-host → Windows/Linux showing non-always-on-top window); an ownerless `APPLICATION_MODAL` blocks input but loses stay-on-top-of-parent and iconify-with-parent and can render behind another window. Always-on-top decorations (the collaboration palette) never qualify as a modal's owner. *(Naming note: the operative axis is blocking-vs-async, not window-vs-modal — `show-window!` already shows modals — so `show-modal!` is named for the less important of its two properties.)* See [ADR‑0042](../ADRs/0042-UI-Specification-Format.md) §"Modal dialogs: one core, two entry points".

**Modality is a per-window property, chosen per use — not a fixed dialog trait.** The clearest case is the piece picker (the Open / Save file dialog): it opens **non-modal in Open mode**, so the newly-opened piece window can take keyboard focus as the picker closes — a shown application-modal will not yield focus to a programmatic request, which would leave the just-opened piece not-current — and **application-modal in Save / Save As**, where blocking guards a destructive write against a piece edited or switched underneath the dialog (the reason file-save dialogs are conventionally modal). The same `show-window!` core builds both; only `:window/modality` differs.

**Notifications.** The UI Manager provides a non-blocking notification overlay through convenience functions: `show-info-notification!`, `show-warning-notification!`, `show-error-notification!`, and `show-success-notification!`. Notifications auto-dismiss after a configurable delay, stack vertically in a corner of the screen, and are backed by AtlantaFX `Notification` controls materialised via the `ooloi-notification` custom component function. Application code calls the convenience wrappers; the overlay lifecycle is managed entirely by the UI Manager.

**Custom cljfx component functions.** Buttons, labels, scroll panes, menus, and notifications are expressed as custom cljfx component functions in `ooloi.frontend.ui.core.cljfx` (`ooloi-button`, `ooloi-ok-button`, `ooloi-cancel-button`, `ooloi-button-bar`, etc.). These are pure functions from props maps to cljfx description maps — not imperative builders. They handle localisation key resolution internally. Section 4.4 describes the full inventory and the architectural reason this mechanism exists.

The pattern is the same throughout: specs are pure data, materialisation happens at a controlled boundary, and every user-facing string resolves through a localisation key ([ADR‑0039](../ADRs/0039-Localisation-Architecture.md)).

---

## 3. The Window Lifecycle Invariant

The window lifecycle sits at the structural core of the frontend. It is a quiet agreement the system makes with itself about how windows come into being, how they behave, and how they disappear.

In Ooloi, window creation, showing, hiding, and closing are centralised in the UI Manager. The intention is simple: geometry persistence, event publication, macOS ownership rules, and headless compatibility should happen automatically, without each developer having to remember them every time. By gathering lifecycle responsibilities in one place, the system takes care of these details quietly and consistently.

The invariant can be stated precisely ([ADR‑0042](../ADRs/0042-UI-Specification-Format.md)):

1. **Never construct `Stage` directly in application code.**
2. **Never close a window by calling `.close` on a `Stage`.**
3. **All window open and close requests are published to `:window-requests` on the frontend event bus.** The UI Manager is the sole performer of the actual lifecycle operations.
4. **Headless mode must behave identically at the lifecycle level.**

This discipline exists so that:

* Geometry persistence (position, and size for a resizable window) is merged and stored automatically.
* Native close requests are intercepted and normalised.
* Window lifecycle events (`:window-opened`, etc.) are published consistently.
* On macOS, ownership is attached correctly so the system menu bar behaves as expected.

Centralising lifecycle control ensures that window behaviour remains deterministic, testable, and transport‑independent. Geometry persistence, event publication, macOS ownership rules, and headless compatibility happen automatically and consistently, so developers can focus on intent rather than remembering infrastructure rules.

When lifecycle control is centralised, the rest of the system can reason about windows structurally rather than defensively. That makes the frontend calmer, not stricter.

### 3.1 Compact Reference: Window Lifecycle and Custom Components

This is not a full API reference, but the most commonly used frontend entry points are:

**Window lifecycle** — application code asks the UI Manager to open, close or focus a window through the `ooloi.frontend.ui.core.window-request` facade, which publishes to `:window-requests` on the frontend event bus (the UI Manager is the sole performer of the actual operation):

```clojure
(require '[ooloi.frontend.ui.core.window-request :as wr])

(wr/request-window-open!  manager {:window/id :my-window :window/spec-fn … :window/state …})
(wr/request-window-close! manager :my-window)
(wr/request-window-focus! manager :my-window)
```

`request-window-focus!` raises the window, gives it keyboard focus and publishes `:window-focused`. It exists to hand focus to a particular window deterministically rather than leave the choice to the operating system — after a modal closes, for instance, when JavaFX would otherwise return focus to the modal's owner. `close-window!` uses the same request to bring the next window forward when the foremost one closes (§3.2).

The facade supplies the `:type` (`:window-open-requested` / `:window-close-requested` / `:window-focus-requested`) itself — forced last on an open, so a caller's spec can't override it — so call sites never hand-write the event map or the raw publish:

```clojure
;; equivalent raw form the facade wraps — prefer the facade
(eb/publish! (:event-bus manager) :window-requests
  [{:type :window-open-requested :window/id :my-window …}])
(eb/publish! (:event-bus manager) :window-requests
  [{:type :window-close-requested :window/id :my-window}])
```

**Modal dialogs (UI Manager)**

* `show-window!` — the normal path for any managed window, modal or not (`:window/modality :application-modal`): registered, non-blocking, owned. Use for async modals (e.g. the connect dialog).
* `show-modal!` `[manager spec]` — the blocking entry point: builds a *transient* modal `Stage` from a declarative spec, shows it via `.showAndWait`, and returns the outcome. Used only by `show-confirmation!`. (The real distinction from `show-window!` is blocking-vs-async, not window-vs-modal — see ADR‑0042.)
* `run-interruptible!` (`ooloi.frontend.ui.core.modal-window`) — runs cancellable background work for an async modal: off-JAT pool run, `:in-flight?` flag, Cancel→registered-canceller, raw-result / `:on-cancelled`.

**Confirmation dialogs**

* `show-confirmation!` `[manager message]` / `[manager message title-key opts]` (`ooloi.frontend.ui.core.confirmation-dialog`) — builds a message + button-bar spec, shows it through `show-modal!`, blocks on the JAT via `.showAndWait`, and returns `true` if the user confirmed (`false` on Cancel/Esc/close). An optional third button (`opts :third`) returns a caller-supplied non-boolean value instead, for a Save / Don't Save / Cancel decision.

**Notifications (UI Manager)**

* `show-info-notification!`
* `show-warning-notification!`
* `show-error-notification!`
* `show-success-notification!`

**Custom cljfx component functions** — see Section 4.4 for the full inventory.

**Common window spec keys**

The `:window/*` keys most call sites use. This is a working subset, not the allowlist — ADR-0042 §Metadata Keys carries the complete set, including `:window/type`, `:window/piece-id`, `:window/title-decorators`, `:window/always-on-top?`, `:window/on-close-request`, `:window/factory` and `:window/preserve-previous-focus-on-open?`:

| Key | Purpose |
|-----|---------|
| `:window/id` | Unique identifier for registry tracking and geometry persistence |
| `:window/content` | Materialised JavaFX Node for the window's main content |
| `:window/menu-bar` | JavaFX MenuBar to attach above the content |
| `:window/title-key` | i18n key resolved into the Stage title (use instead of raw `:title`) |
| `:window/style` | Stage style: `:decorated` (default), `:undecorated`, `:transparent`, `:utility` |
| `:window/persist?` | Whether to save and restore window geometry across sessions (default `true`) |
| `:window/resizable?` | Whether the window can be resized by the user (default `true`) |
| `:window/modality` | `:none` (default) or `:application-modal`; a modal also defaults to non-persist + non-resizable and is owned via the owner chain |
| `:window/draggable?` | Chrome-less windows only (default `true`): synthesised whole-body window drag, unless `false` (e.g. the splash) |

A piece window's title is **dynamic**, not the static `:window/title-key` above: it tracks the piece's display name — the raw `:title` when set (locale-independent), else the recorded **filename** with its `.ooloi`/`.ool` extension stripped, else the tr'd "Untitled" fallback (locale-reactive) — re-applied via `ui-manager/set-window-title!` on every structure refetch, so a first Save retitles the window from "Untitled" to the filename stem. See [ADR-0042](../ADRs/0042-UI-Specification-Format.md) §"Dynamic window titles".

`:window/menu-bar` is **platform-split**: macOS has one global system menu bar shared by every window, so piece windows attach none; Windows/Linux have no global menu, so `open-piece-window!` builds a `MenuBar` per piece window, `open-layout-window!` does the same for each layout window — whose File commands act on its piece — and `refresh-menu-text!` fans out across every open window that carries one. See [ADR-0042](../ADRs/0042-UI-Specification-Format.md) §"Platform-split menus".

**Declarative window pipeline keys** — when `:window/spec-fn` is present, the UI Manager builds a cljfx renderer with full lifecycle management (see §4.5):

| Key | Purpose |
|-----|---------|
| `:window/spec-fn` | Pure function `(state → cljfx-description)` — the renderer's `:middleware` via `wrap-map-desc` |
| `:window/handler` | Event handler function — passed as `:fx.opt/map-event-handler` |
| `:window/state` | The state atom the renderer watches — `swap!` triggers reactive re-render |
| `:window/co-effects` | Map of `{key → atom}` — each atom derefed and injected into the event before the handler |
| `:window/effects` | Map of `{key → atom}` — effect consumers that `reset!` atoms from the handler's return map |
| `:window/subscriptions` | Vector of `{:topic kw :handler fn}` — event bus subscriptions auto-subscribed on open, auto-unsubscribed on close |
| `:window/watches` | Vector of `{:ref atom :key kw :fn watch-fn}` — atom watches auto-added on open, auto-removed on close |
| `:window/stylesheets` | Vector of CSS resource path strings — auto-loaded on the scene after window opens |
| `:window/on-open` | Lifecycle hook `(fn [ctx])` — invoked with `{:window/id :window/state :stage}` after the window is shown, registered, and wired (the last open step before `:window-opened` is published) |
| `:window/on-close` | Lifecycle hook `(fn [ctx])` — invoked with `{:window/id :window/state :stage}` as the first close step, before unsubscribe/unwatch/unmount and before the Stage closes |

Every renderer window uses this pipeline: About, Settings, the Instrument Library, the piece window, the Layout window, the Piece Preferences window, the piece picker and the connect dialog. The complete lifecycle — renderer creation, mounting, registration, bus subscriptions, atom watches, stylesheet loading, and all cleanup — is fully automatic. No window module subscribes to `:window-lifecycle` directly or manages its own teardown.

Unknown `:window/*` keys throw at construction time. Non-`:window/*` keys (`:width`, `:height`, etc.) pass through to the Stage directly.

All of these respect localisation ([ADR‑0039](../ADRs/0039-Localisation-Architecture.md)), lifecycle invariants, and JAT constraints.

If you are reaching for raw JavaFX constructs in application code, you are probably bypassing an existing abstraction.

### 3.2 Active-Window Tracking

The UI Manager tracks the **foremost window** — the one that most recently gained OS focus — as its own state, in an `:active-window-id` atom. This is fundamental windowing state: any menu item or action keyed on "the window the user is working in" reads it as a *value*, deterministically, rather than sampling live focus at an arbitrary moment.

Every managed Stage carries a `focused-listener` on its `focusedProperty` (attached in `register-window!`); on focus-gain it resets `:active-window-id` and publishes `:window-focused`. Because focus-gain is a settled event, the atom always holds the last window the OS actually focused — never a mid-transition transient.

`active-piece-id` (in `ui.core.active-window`) is one consumer: it resolves the **piece the foremost window belongs to** — a piece window's `:window/id`, the `:window/piece-id` of a window a piece owns, else `nil` — by reading the atom and looking the id up in the window registry (so a closed id self-corrects to `nil`). Save and Save As read it, so with a layout or Preferences window in front they act on the owning piece. Close asks a different question, through `active-closable-window-id`: the foremost window itself, when it is a piece window or one a piece owns. Close follows the *window* rather than the piece, because with an owned window in front it closes that window and leaves the piece window open ([ADR-0053](../ADRs/0053-Piece-Window-and-Piece-Preferences.md) §7). Both the command and its enablement read the same query, and the menu re-evaluates on `:window-focused`. Reading a *settled* value avoids the race a live-focus read hits when a *window* event (such as a close) triggers the refresh mid-transition.

Beside it the UI Manager keeps a second piece of windowing state: the **focus-order record**, a vector of window ids with the most recently focused at the front, maintained by the same listener. Where the active-window id names *the* window the user is in, the record orders the ones beneath it, and it answers the question a single id cannot — which window comes next. Closing the foremost window reads it to bring the next survivor forward and focus it, so the window that has the focus next is the one the user was in before, not whichever the window system picks. The Quit save pass reads it to ask about open pieces from the top down, and the session snapshot serialises it as z-order.

A window enters the record **only on gaining focus**, never on being registered, so it records genuine focus history rather than an order nobody chose. One consequence is worth stating because it is not obvious: a window that declares it must not take focus when opened — the ambient indicators of [ADR-0042](../ADRs/0042-UI-Specification-Format.md) — is deliberately excluded, because JavaFX offers no way to show a Stage without activating it, so such a window really does take focus briefly and hand it back. Left in the record it would sit directly behind whatever regained focus, and the next close would raise it. The exclusion keys on the window's own declaration rather than on any category, so a floating palette that *wants* focus simply omits the declaration and behaves like any other window.

The Window menu's **open-window list** is another consumer. Below its static commands the menu carries a live entry for every open piece window **and for every window those pieces own** — labelled by the window's title (with its `●` dirty / `⇄` shared decorators), sorted alphabetically, and with the foremost window (the `:active-window-id` one) checkmarked; selecting an entry raises and focuses that window. Membership is therefore a question about two keys on the registry entry — `:window/type :piece`, or a `:window/piece-id` naming one — rather than a query by type alone, and an owned window is listed under its own title rather than its piece's. The list is flat, but a piece and the windows it owns are grouped together by dividers; [ADR-0053](../ADRs/0053-Piece-Window-and-Piece-Preferences.md) §5 specifies the grouping rules. A UI-Manager subscriber on `:window-lifecycle` keeps the list current — an open adds an entry, a close removes it, a focus change moves the checkmark — and the same title sink that retitles a window re-derives its menu label, so a rename or a decorator change shows on the menu at once. Because this list reads only the manager's own window registry and active-window state — never the live combined-app system map — its subscriber lives in the UI Manager itself, unlike the enablement refresh, which is wired in `start-app!` where the system-state provider is.

### 3.3 The Full Lifecycle in One View

Open, focus, and close as a single flow. **Open** fans out — one request yields `:window-opened`, `:window-shown`, and `:window-focused`. A **focus switch** re-points the active-window atom and refreshes menu enablement. **Close** is the butterfly. `File > Close` (with its `Cmd-W` accelerator) acts on the foremost window: a window a piece owns closes on its own, straight through `request-window-close!`, and its piece stays open, since it holds nothing unsaved of its own. For a piece window, `File > Close` and the native window "X" fan **in** to one shared `close-piece!` — a **clean** piece just closes; a **dirty** piece is asked *Save / Don't Save / Cancel*, where Save writes it (in place, or through the save-mode picker for an unnamed piece) then closes, Don't Save discards and closes, and Cancel keeps the window open — and the closes that proceed pass through the single real close (`request-window-close!` → `close-window!`) and fan **out** to teardown, geometry persistence, and `:window-closed`. The "X" reaches that shared path through the window's optional `:window/on-close-request` hook, so the menu item, the accelerator, and the "X" are identical. A piece window's `close-window!` also closes the windows the piece owns, alongside it (§3.6). Stadium nodes are events; the diamonds are the close decision — a decision shared with the Quit save pass, which §3.4 takes up.

```mermaid
flowchart TD
  %% ── OPEN ──
  o0(["app: request-window-open!"]) --> o1["UI-Manager: show-window!"]
  o1 --> o2["register-window!: wire Stage listeners"]
  o1 --> oe1([":window-opened"])
  o1 --> o3["window/show! (jfx)"]
  o3 --> oe2([":window-shown"])
  o3 --> o4["OS focus: focused-listener sets :active-window-id"]
  o4 --> oe3([":window-focused"])
  o1 --> o5[":window/on-open hook"]

  %% ── FOCUS SWITCH ──
  f0(["user focuses another window"]) --> f1["focused-listener: :active-window-id := it"]
  f1 --> fe1([":window-focused / :window-focus-lost"])
  fe1 --> f2["refresh-menu-text!"]

  %% ── CLOSE (butterfly: two entries in, teardown out) ──
  c0a(["File > Close / Cmd-W (active-closable-window-id)"]) --> kind{"piece window?"}
  kind -- yes --> waist["close-piece! mgr pool piece-id"]
  kind -- "no: a window the piece owns" --> rwc["request-window-close!"]
  c0b(["X button on a piece window: onCloseRequest then :window/on-close-request (own id)"]) --> waist
  waist --> res["resolve-unsaved-piece! (shared with the Quit save pass)"]
  res --> dirty{"dirty?"}
  dirty -- "no (clean)" --> rwc["request-window-close!"]
  dirty -- yes --> ask{"Save / Don't Save / Cancel"}
  ask -- "Don't Save" --> rwc
  ask -- Cancel --> ab(["abort: window stays"])
  ask -- Save --> loc{"recorded location?"}
  loc -- yes --> sp["write-piece!"]
  loc -- no --> pk["save-mode picker"]
  pk -- OK --> sp
  pk -- Cancel --> ab
  sp --> rwc
  rwc --> ce1([":window-close-requested"])
  ce1 --> cw["UI-Manager: close-window!"]
  cw --> c1[":window/on-close hook: teardown"]
  cw --> cown["close-window! on each window the piece owns, alongside"]
  cw --> ce2([":window-state-persisted"])
  cw --> c2["window/close! (jfx): Stage closes"]
  cw --> ce3([":window-closed"])
  ce3 --> f3["refresh-menu-text!"]
```

### 3.4 Quitting: the Same Decision, Across Every Piece

The close decision above is not the close path's own. `resolve-unsaved-piece!` — clean, or *Save / Don't Save / Cancel*, with Save writing in place or through the save-mode picker — is shared with the **Quit save pass**. `resolve-and-close!` wraps it into a single per-piece operation: resolve, close the window if it resolved, report whether the caller may proceed. Close is that operation run for one window; the pass is the same operation run over every piece.

Every quit gesture (the File menu's Quit/Exit item, the Ctrl+Q accelerator, macOS's Cmd+Q) dispatches `:ui/quit` to a single handler, and that handler announces and halts **nothing** until the pass has resolved every open piece window. A refusal anywhere — Cancel at the prompt, a dismissed save-mode picker, or a failed write — abandons the whole Quit: no `:app-shutting-down`, no `ig/halt!`, and the application still running. This is what stops a quit gesture from silently discarding unsaved work.

Three properties are worth stating explicitly, because each is load-bearing:

- **One at a time.** Pieces are resolved in sequence: the next is not asked until the previous one's write has completed. The user answers one dialog, not a burst of them.
- **A decision takes effect where it is made.** Each window closes as the user answers it, rather than all of them at the halt — answer Save or Don't Save and the window goes, as it would in any other application. So an abandoned Quit leaves exactly the windows that were never resolved: pieces already saved or discarded closed as they were answered, and pieces after the refusal are never asked. Cancel abandons the *quit*, not the decisions already taken — a discarded piece's changes were destroyed by the user's own Don't Save.
- **Each piece is brought forward before it is asked about.** Closing a resolved piece activates the next window in the stacking order, which is correct for an ordinary close but wrong here: with another window — an Instrument Library, say — sitting between two scores, that window takes focus and the next piece would be asked about from behind it. So the pass focuses its own subject and waits for the focus to *settle* before prompting. The wait matters beyond appearances, because a modal takes its owner from the focused window: prompting without waiting would centre the dialog on whichever window was focused before. The wait is bounded — that bound is on the window manager, not on the user — and on expiry the prompt is raised anyway rather than stalling the Quit.
- **The whole resolution occupies exactly one pool thread.** The pool is sized `cores-1`, so on a single-core machine it has one thread and anything needing a second would deadlock the shutdown. Hence `resolve-unsaved-piece!` blocks and returns its outcome instead of handing back a promise (a caller awaiting one would need a thread to park in), and performs its write directly through `write-piece!` instead of dispatching it through `save-piece!` (which would need a thread to run it while the first stayed parked). `save-piece!` remains the dispatching form for callers with nothing to wait for, and is `write-piece!` wrapped in that dispatch — so the guarantee that no write can skip its failure notification holds through both.

```mermaid
sequenceDiagram
    actor User
    participant JAT as JavaFX thread
    participant Pool as Pool (one thread)
    participant SRV as Backend
    participant IG as Integrant

    User->>JAT: Quit (menu item, Ctrl+Q, Cmd+Q)
    JAT->>Pool: the quit handler starts the save pass
    loop each open piece window, in turn
        alt clean
            Note over Pool: resolves as :clean, nothing asked
        else dirty
            Pool->>JAT: focus this piece window, and wait for it to settle
            JAT-->>Pool: the piece is now the foremost window
            Pool->>JAT: show-confirmation! (Save / Don't Save / Cancel)
            JAT-->>Pool: answer
            alt Save, location recorded
                Pool->>SRV: save-piece(piece-id)
                SRV-->>Pool: ack
            else Save, unnamed
                Pool->>JAT: show-piece-picker! in save mode
                JAT-->>Pool: destination, or :cancelled
                Pool->>SRV: save-piece(piece-id, dir-token, leaf)
                SRV-->>Pool: ack
            else Don't Save
                Note over Pool: resolves as :discarded, no write
            else Cancel
                Note over Pool: the pass stops here, this window stays open
            end
        end
        Pool->>JAT: resolved, so close this piece window now
    end
    alt every piece resolved
        Pool->>JAT: publish :app-shutting-down
        Pool->>IG: ig/halt!
        IG->>JAT: close any remaining managed windows, persisting geometry
        IG->>Pool: thread pool shuts down
    else any refusal
        Note over Pool,IG: no announcement and no halt — the unresolved windows stay open
    end
```

---

### 3.5 Three Layers of Remembered State

Ooloi keeps three kinds of remembered state in separate files, because they are not the same kind of fact — and only two of them belong to a window at all.

The first is **per-window**: where the window sat, how big it was, and whatever else its kind keeps — a piece window's two pane-expansion maps and its split-divider proportion. This is written continuously as you work — a quarter-second after you stop dragging or resizing, the moment you toggle a pane open or shut, and immediately when a window closes. It answers *how was this window arranged*.

The second is **per-session**: which windows were open when you quit, and in what order they were stacked. No per-window record can answer that. A record exists for every window the application has ever shown, and a window you closed last week leaves a record indistinguishable from one that was on screen at the moment you quit. So the session list is its own small file — an ordered list, front-most first, carrying each window's id, its kind, and its **display name** — and, a score's id *being* its piece UUID, nothing more. No geometry, no view state, nothing the per-window layer already holds. The display name is what the window's title bar shows with its status glyphs stripped off — the score's name, or its filename when it has none. It is there for one reason: so that if a score cannot be reopened next time — its file moved, deleted, or replaced since you quit — Ooloi can tell you *which* score by name. Once the file is gone, that is the only place the name still survives.

The third is **per-surface**, and it is not a window's at all. How a settings surface is arranged — which of its tiles are open, and which tab it is showing — is written under a named directory, one per surface: the App Settings window's, the Instrument Library's, and one shared by every Piece Preferences window. Each fact keeps its own small file, a map of setting to open-or-closed beside a single category, so a reader of either needs no knowledge of the other's shape and a map already on disk stays readable when the other fact is added beside it. Keying it by surface rather than by window is the whole point: opening the accidentals tile once leaves it open for every piece opened afterwards, because that is a fact about how this person likes to read settings and not about any score. A scope per piece would start every new piece closed on the first tab, so the preference could never stick, and would accumulate one directory per piece ever opened with nothing to remove them. What a window keeps here it reads **once, as it opens**, and holds in its state thereafter — its content is a pure function of that state, and a read on the render path would be a file read per row per render pass.

**The payoff is that restore reopens windows and nothing more.** On startup, each entry's kind is dispatched to the call that opens that kind of window — precisely the call the corresponding menu item makes — and from there every mechanism described above runs as it always does, because it *is* an ordinary open. The geometry merge happens because `show-window!` always does it; a score's panes come back arranged because `show-piece-window!` always seeds them. Restore contains no geometry code and no view-state code, and anything added to the per-window record in future is restored on the next open without restore knowing it exists.

That division also explains the one piece of ordering that looks odd until you see why. The Quit save pass (§3.4) closes each window as its piece is answered, and those are ordinary closes — the on-close hooks and the geometry write both run. So the pass *preserves* everything per-window, window by window, as it goes. What it destroys is precisely the per-session fact: a closed window leaves both the window registry and the focus-order record. The session list is therefore **captured before the pass runs** and **written after it succeeds** — captured first because that is the only moment it exists, written last because a Quit the user cancels must leave nothing behind on disk.

Only what can actually come back is written. A score the user saved is written; one they answered *Don't Save* on is not, since they have just said they did not want those changes. A score that needed nothing is written only if it had somewhere to be saved to in the first place — which the untouched Untitled score the application opens for you at startup does not, having never been written anywhere. Recording that one would put an entry in every session list that could not be honoured on the next launch, and launch-quit-launch is the most ordinary thing a person does.

Restoring then proceeds **one window at a time**, each fully on screen before the next begins. The work behind an open is asynchronous, so opening them all at once would leave the resulting stacking order to chance. Determinism is worth more here than haste: if you left twenty-five windows open, they come back in the order you left them, and that takes the moment it takes.

When a score in the list cannot be reopened — its file has moved, been deleted, been replaced, or gone bad since you quit — Ooloi neither stops nor fails silently. It skips that one window, tells you which score it was and why (*"'Symphony No. 5' could no longer be found"* — this is what the stored display name is for), and restores the rest of the session around the gap. The reason is as specific as it can honestly be — moved or deleted, its remembered location lost, the file now holding a different piece, a file that can't be read, one too large to open, one that is no longer an Ooloi piece, one a newer Ooloi saved, or a damaged file — each carrying its own message; only a genuinely unforeseen failure falls back to a plain "could not be reopened." The serialised open does not stall on the gap, so a missing score never holds up the windows behind it.

Two other things can keep a window from coming back, and neither is fatal either. A session left by a later version of Ooloi can name a kind of window this one does not have — that entry is skipped and named, as a missing score is. And a window that is asked for but never appears is waited for only so long: after that Ooloi gives up on it, says so, and moves on to the next. Both are the same judgement as the missing score, and it is the only one worth making — behind the window that failed there is a whole session, and none of it should be lost to one of them. An unbounded wait would lose all of it, and quietly: no error, no message, just a desktop that never finishes appearing.

Membership is decided by the same map that does the reopening. A window specification holds live atoms and functions, so it cannot be serialised and a saved list can never be replayed into a window — restore has to map a recorded kind to a *call*, which means every restorable kind needs an entry there in any case. Reading membership off that same map costs nothing extra and makes one class of mistake impossible: a window is recorded exactly when something knows how to reopen it, so there can be no entry without an opener and no opener the list quietly ignores. Dialogs and the ambient indicators have no entry and are never recorded — the collaboration pill in particular must not come back, since it means *someone is in the session right now*, and on a cold start nobody is.

See [ADR-0042](../ADRs/0042-UI-Specification-Format.md) for the full specification.

### 3.6 Piece-Owned Windows

Two kinds of window belong to exactly one piece and mean nothing without it: the piece's **Preferences** window (§10.2) and its **Layout** windows. A Layout window shows one layout — a score or a part — in a window of its own. It opens from the Layouts pane by double-clicking, by Enter or by File ▸ Open, each acting on the whole selection, so five selected parts open five windows. Its `:window/id` is the layout's own id, which makes it one window per layout: a second request for the same layout brings the existing window forward. Its title is the layout's name, its `●` and `⇄` are its piece's, and it closes by itself when its layout is deleted.

Ownership is data rather than JavaFX parenting — a Stage has one owner, and on macOS that owner is already the menu-bar host — so an owned window declares `:window/piece-id`, and that one key carries every consequence below ([ADR-0053](../ADRs/0053-Piece-Window-and-Piece-Preferences.md) §7).

- **A close cascades from the piece, never towards it.** `close-window!` on a piece window closes every window naming it, and starts doing so with its own close rather than after it: the piece window's `:window/on-close` runs, its owned windows are told to close, and its own fade begins, together. Its teardown waits for both its fade and every owned window's close to finish, so an owned window is dismantled while the piece window whose state it watches is still registered — an ordering expressed in completions, never in durations, so the piece and everything it owns fade out as one. The cascade hangs off the actual close, never `:window/on-close-request`, so a close the user cancels at the save prompt has closed nothing. Closing an owned window on its own leaves its piece open (§3.3).
- **It comes back with its piece.** A piece window's persisted record (§3.5) also holds the ids of the windows it owned, front-most first, written by its `:window/on-close` before the cascade starts. Opening the piece by any route — session restore, File ▸ Open, the picker — reopens them. They are absent from the session list, because what comes back is the piece's workspace, wanted whenever the piece is opened, where a session list is read once at launch. How each owned window was arranged stays on its own record, under its own `:window/id` — position and size as for any window, and for a layout window its scale and scroll position — so a layout window closed and reopened while its piece stays open still comes back where it was left.
- **It watches; it never subscribes.** An owned window declares a `:window/watches` entry on the piece window's state atom and reads the structural projection the piece window has already fetched. The piece's backend subscription is the piece window's alone, and its unsubscribe revokes the piece for the whole client. The watch is guarded to the projection, since the same atom carries the piece window's selection and expansion maps, which change at click speed.
- **It carries a menu bar where its platform needs one.** On Windows and Linux a layout window has its own menu bar, as a piece window does (§3.1). Save and Save As with an owned window in front act on the owning piece; Close closes the owned window (§3.2).

---

## 4. Pure Builders and Materialisation

Section 2 showed the basic pattern: a private spec function returns a cljfx description map, and a public `show-*!` function declares it — together with a state atom — in an open request the UI Manager's pipeline turns into a mounted renderer and a Stage. This section examines why that pattern exists, how it extends to the full range of UI construction, and where its firm boundaries lie.

### 4.1 Two-Level Abstraction

The architecture's essential abstraction is not “builder function versus inline map.” It is:

1. Declarative UI specification (pure data).
2. Materialisation on the JavaFX Application Thread.

Whether the specification is produced inline or by a dedicated private function is an implementation choice. In practice, the established convention is a private `*-spec` function that returns a cljfx description map, with a public `show-*!` function that declares it, as `:window/spec-fn` beside a `:window/state` atom, in an open request; the UI Manager's pipeline creates the renderer, mounts it on that atom, and hands the resulting Node to `show-window!`. This convention enables testing in the majority of cases and keeps complex specifications manageable — but the architecture's invariant is the spec-to-materialisation boundary, not the presence of a function.

### 4.2 Why This Separation Exists

The separation between declarative specification and materialisation is one of the quiet structural pillars of the frontend.

At first glance it can look like a stylistic preference: describe UI as data, then build it later. In Ooloi it is far more consequential than that. It is what allows the frontend to remain deterministic, testable, plugin‑compatible, and transport‑independent while still being computationally strong.

**Testing.**
When UI structure is expressed as pure data, most of it can be constructed and inspected without launching JavaFX at all. Builder functions can be evaluated in isolation. Specs can be validated. Structural invariants can be asserted. Around 80% of frontend logic becomes ordinary functional code, not thread‑bound widget manipulation. The JavaFX Application Thread (JAT) is only required at the final step: materialising nodes and attaching them to a scene.

**JAT discipline.**
JavaFX enforces a single UI thread. By keeping specification pure and deferring all object creation to clearly defined materialisation boundaries — the renderer the UI Manager creates and mounts for content, `show-window!` for lifecycle — the architecture makes the JAT boundary explicit. There is one production bridge (`fx/run-later!`, see Section 6), and it is visible. This clarity prevents accidental blocking, hidden cross‑thread mutation, and subtle race conditions.

**Backend‑authoritative rendering ([ADR‑0038](../ADRs/0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)).**
The backend produces authoritative paintlists. The frontend turns those into Pictures and tiles. Because UI description and rendering preparation are separated from semantic authority, the frontend can aggressively cache, batch, parallelise, and discard derived state without risking semantic drift. If all frontend state is dropped and reconstructed from backend data, the visible result must be identical. The spec → materialisation model reinforces that guarantee.

**Plugin compatibility.**
Plugins operate at the same declarative level as core code. They contribute specs, commands, settings, and UI fragments as data. They do not receive privileged access to mutable widget graphs. This keeps extension boundaries clean. A plugin can describe what it wants; the frontend infrastructure decides how and when that description becomes concrete JavaFX objects. Crucially, because specs are pure data, a backend plugin running in a remote server process can describe a window to the frontend across the wire — the spec is serialised, transmitted, and materialised without the plugin ever importing a JavaFX class. An imperative widget API would make this impossible. The declarative model is therefore not a stylistic choice; it is the structural foundation of Ooloi's plugin architecture.

**Transport independence.**
Whether the backend runs in‑process, over gRPC to a local server, or across a network to a collaboration host ([ADR‑0036](../ADRs/0036-Collaborative-Sessions-and-Hybrid-Transport.md)), the frontend’s responsibility is the same: render what it receives, express user intent as API calls, and react to invalidation events. Because semantic authority is never embedded in widget state, switching transport modes does not require architectural reinterpretation.

Taken together, this separation produces a frontend that is both powerful and calm. It can mutate local copies, prepare payloads, and manage large rendering caches — yet its structural contract remains simple: describe, materialise, execute, discard, regenerate. The musical truth remains elsewhere, and that clarity keeps the whole system coherent.

### 4.3 cljfx Spec Over Java Interop

The declarative separation described above has a corollary rule codified in [ADR‑0042](../ADRs/0042-UI-Specification-Format.md): **always prefer cljfx spec to Java interop.**

cljfx specs are pure Clojure data — maps and keywords. They compose naturally, test without a running JavaFX toolkit, and follow the single consistent materialisation path described in this section. Java interop bypasses all of this: it is imperative, JavaFX Application Thread-bound, untestable as data, and adds noise that obscures intent.

The rule is concrete: if a layout property — size, padding, alignment, spacing, max-width, style — can be expressed as a cljfx spec key, it must be. Only reach for interop when cljfx has no equivalent.

```clojure
;; ❌ Wrong — interop for a property cljfx handles declaratively
{:fx/type cljfx/ext-on-instance-lifecycle
 :on-created (fn [node] (.setMaxWidth node 500.0))
 :desc {:fx/type :v-box ...}}

;; ✅ Correct — pure spec, testable without JavaFX
{:fx/type :v-box
 :max-width 500.0
 :children [...]}
```

**Where interop is legitimate** — two narrow cases:

* `ext-on-instance-lifecycle :on-created` for one-time property bindings that have no cljfx spec equivalent (e.g. JavaFX property bindings with `.bind`).
* Wiring action handlers on pre-existing JavaFX nodes that the renderer cannot manage (e.g. `setOnAction` on a materialised control referenced by a variable).

The windowing infrastructure itself (`window.clj`, `ui_manager.clj`) necessarily creates Stages and Scenes — that is not interop in the sense of this rule; it is the materialisation layer itself.

Everything else is spec.

### 4.4 Custom cljfx Component Functions

The plugin architecture described in Section 1 requires that UI descriptions remain pure data, portable across process and network boundaries. [ADR‑0042](../ADRs/0042-UI-Specification-Format.md) specifies the mechanism. This creates a specific challenge: how does a backend plugin specify a button with a localised label when `tr` (the translation function) lives on the frontend?

The answer is a library of **custom cljfx component functions** in `ooloi.frontend.ui.core.cljfx`.

cljfx supports functions as `:fx/type` values. Each Ooloi custom component function receives an enriched props map containing Ooloi-specific keys such as `:text-key` that are not part of cljfx's standard vocabulary. It strips those keys, resolves them to standard cljfx values — calling `tr` for text keys — passes all other props through unchanged, and returns a standard cljfx description map.

```clojure
;; The function is a pure map → map transformation, and the guard is its first act
(defn ooloi-button [{:keys [text-key raw-text] :as props}]
  (assert-locale-discipline! "ooloi-button" props)
  (-> (dissoc props :text-key :raw-text :locale)
      (assoc :fx/type :button
             :text    (or raw-text (tr text-key))
             :min-width 90.0)))

;; A keyed label — the standard, and the only way to spell one
{:fx/type ooloi-button
 :text-key :common.save
 :locale   @tr/current-locale
 :on-action {:ooloi/event :ui/show-piece-settings}}

;; A string that is not a key — user data, a runtime value, a composed message.
;; No locale is passed, because none could re-resolve it.
{:fx/type ooloi-label
 :raw-text (str host ":" port)}

;; The locale travels down a composite to the children that resolve keys
{:fx/type ooloi-transposition-controls
 :tokens  [:up :major :second]
 :locale  @tr/current-locale}
```

**Write a key and a locale, or a finished string and no locale.** That is the whole of the decision, and the formatter enforces it — see §9.8 for why each half exists, and [ADR-0042](../ADRs/0042-UI-Specification-Format.md) for the specification.

**Why this matters architecturally.** This is the mechanism that makes the plugin claim in Section 1 concrete. A backend plugin can include `{:fx/type 'ooloi.frontend.ui.core.cljfx/ooloi-button :text-key :common.save}` in a cljfx spec sent over gRPC. The symbol resolves on the frontend; `tr` runs on the frontend. The plugin itself never imports JavaFX or i18n infrastructure — and cannot supply `:locale`, which is frontend state the backend has no access to by construction. The frontend injects it when it materialises a plugin-supplied spec, adding it wherever a `:text-key` appears without a `:raw-text`.

**Custom components are pure and testable.** Because they are ordinary functions from maps to maps, they can be evaluated and inspected without launching JavaFX:

```clojure
(ooloi-button {:text-key :button.ok :locale :en-GB})
;; => {:fx/type :button :text "OK" :min-width 90.0}
```

**Atomic components** handle a single element with Ooloi-enriched keys:

| Component | Ooloi keys | Output |
|-----------|-----------|--------|
| `ooloi-button` | `:text-key` + `:locale`, or `:raw-text` | `:button` with min-width 90px. Guarded: a key without a locale, or a raw string with one, throws |
| `ooloi-ok-button` | `:locale` (key defaults to `:button.ok`) | `:button` with `:default-button true`. The key default is withheld when the caller passes `:raw-text` |
| `ooloi-cancel-button` | `:locale` (key defaults to `:button.cancel`) | `:button` with `:cancel-button true`. The key default is withheld when the caller passes `:raw-text` |
| `ooloi-label` | `:text-key` + `:locale`, or `:raw-text` | `:label`. Guarded, as `ooloi-button` |
| `ooloi-checkbox` | `:text-key` + `:locale` (guarded), `:error?` | `:check-box`; the one-method boolean control. Resolves `:text-key` via `tr`; omits `:text` when none given (label via `ooloi-labelled-field`); `:selected`/`:on-selected-changed` pass through. `:error?` applies `styles/error-style` to the control, which recolours the `.box` beneath it — the control paints no background of its own |
| `ooloi-menu-item` | `:text-key` | `:menu-item` |
| `ooloi-menu` | `:text-key` | `:menu` |
| `ooloi-command-item` | `:descriptor`, `:state` | `:menu-item` with resolved text and `:disable` |
| `ooloi-dense-combo-box` | `:choices` (optional), `:locale` (optional cache-buster), `:error?` (in the `:choices` arm, which every call site takes) | Dense `:combo-box` with AtlantaFX base style-classes and ordered lifecycle (items-before-value); with `:choices`, uses cljfx cell factory pattern — items stay as keywords, `:fx/event` delivers keywords; `:locale` forces re-render so cell factories capture current `tr` |
| `ooloi-openable-pane` | `:expanded`, `:on-expanded-changed`, `:arrow-only-expand`, `:lazy-content`, `:on-drag-over`, `:on-collapsed`, `:extra-style-classes`, `:locale` | Universal primitive for all openable/closable panes. Dense TitledPane; header via cljfx-native `:text` (title) and `:graphic` (header node); content built by default, with opt-in `:lazy-content` substituting an empty VBox when collapsed (see §Declarative Convergence). Arrow-only mode wires MOUSE_CLICKED/MOUSE_PRESSED filters and style mirroring via `ext-on-instance-lifecycle`. Used by family panes, instrument editors, stave editors, and settings tiles |
| `ooloi-dense-text-field` | `:on-commit` (optional), `:error?` | Dense `:text-field` with AtlantaFX base style-classes. With `:on-commit`: fires `(on-commit text-string)` on Enter and focus loss. Without: all props pass through. `:error?` applies `styles/error-style` |
| `ooloi-dense-numeric-field` | `:on-commit` (optional), `:error?` (inherited, since it delegates) | `ooloi-dense-text-field` at six columns with `:min-width :use-pref-size`. The floor matters: a preferred width is only a hint, so without it a compressed row shrinks the field to its padding and the value disappears. The one way to describe a numeric input, and the place locale-dependent number formatting would go (values are invariant today) |
| `ooloi-dense-spinner` | `:min`, `:max`, `:value`, `:error?` | Dense `:spinner` with integer value factory; non-editable by default (small numeric ranges). `:error?` applies `styles/error-style` to the base map both arms build from, so it reaches the control whether or not an `:on-commit` wraps it |
| `ooloi-list-cell` | `:text-key` + `:locale`, or `:raw-text`; `:leading-icon`, `:trailing-icon`, `:selected?` | A `:list-view` row's describe map on the `"list-cell"` base class — the one way to describe a row, with no raw `:list-cell` describe in application code. Either icon puts the row into a graphic-only HBox: the leading `FontIcon` before the label, the trailing one pushed right by a spacer. A `:selected?` row carries `styles/selected-style`, the app-wide selection colour |
| `ooloi-dense-list-view` | (none; all props pass through) | Dense `:list-view` carrying the `"list-view"` base style class — the one way to describe a list view. The base class is not optional: cljfx's `:style-class` calls `setAll()`, so omitting it strips the class AtlantaFX's rendering is anchored to |
| `ooloi-search-field` | `:text`, `:on-text-changed` | AtlantaFX `CustomTextField` with muted magnifying glass icon (visible only when empty); `ext-instance-factory` with `["text-input" "text-field" "custom-text-field" Styles/DENSE]` |
| `ooloi-icon-button` | `:icon-literal` | Flat `:button` with `FontIcon` graphic; encapsulates `Styles/FLAT` and `ext-instance-factory` |
| `ooloi-notification` | `:text-key` or `:raw-text`, `:type`, `:icon`, `:opacity`, `:min-height` | AtlantaFX `Notification` node. Unguarded and takes no `:locale`: the UI Manager materialises it once, so nothing re-invokes it on a changed prop |
**Composite components** encode Ooloi's layout conventions, not just atomic elements:

| Component | Encapsulated layout |
|-----------|---------------------|
| `ooloi-button-bar` | Right-aligned HBox with a spacer Region; consistent button padding |
| `ooloi-layout-pane` | Plain ScrollPane carrying the `"scroll-pane"` base class — the one way to describe a scroll pane in application code. Named for its role, not its control type: this is the Layout window's viewport, carrying zoom and panning while the score itself is not yet drawn. It does not grow into the score viewport, which is not a ScrollPane around content sized to the whole score but a fixed-size region of tiles with its own logical scroll position (§6.7). Distinct from `ooloi-vscroll-pane`, whose `:fit-to-width` and panel border make it a titled panel that happens to scroll, and which therefore cannot serve content needing horizontal scrolling |
| `ooloi-vscroll-pane` | Optionally titled ScrollPane with a muted border; title style via `TITLE_4`. Guarded when titled: `:text-key` + `:locale`, or `:raw-text` |
| `ooloi-labelled-field` | HBox label + control; with optional `:description`, label + VBox[control, muted wrapped description] (tri-partite). Control-agnostic; reusable in editors and dialogs. `:error?` is a fact about the field rather than the widget in it — the argument the description already makes — so it is accepted here and passed to the `:control`, which knows how to show it. The label is not restyled: what is wrong is the value, and the label only names the field |
| `ooloi-range-field` | HBox with label, low/high sub-labels and text fields |
| `ooloi-transposition-controls` | HBox with direction/quality/interval combo-boxes and octave spinner; accepts `:locale` cache-buster |
| `ooloi-transposition-field` | nil → unchecked checkbox; non-nil → VBox with transposition controls and clef override rows; accepts `:locale` |
| `ooloi-clef-selector-field` | Clef selector: label + clef combo-box using `ooloi-labelled-field`. Uses `clef-choices` derived from `staff/valid-clefs`. Accepts `:label`, `:value`, `:locale`, `:on-value-changed`, `:disable` |
| `ooloi-written-clef` | Written clef section: clef selector row + `[+]` button (fires `:staff-aux-add`) + aux-range rows (one per `:aux-ranges` entry). Aux-range clef combos exclude default written clef and sibling aux clefs. Accepts `:clefs`, `:label`, `:id`, `:instrument-id`, `:locale`, `:editable?` |
| `ooloi-sounding-clef` | Sounding clef selector (transposing instruments only). Accepts `:clefs`, `:label`, `:id`, `:instrument-id`, `:locale`, `:editable?` |
| `ooloi-aux-range-row` | Single aux-range row: clef combo + low/high text fields + `[-]` button. Fires `:staff-aux-clef-changed` (the clef combo), `:staff-field-changed` with `:field :aux-ranges` (each half's `:on-commit`, naming its clef and its half) and `:staff-aux-remove` (the `[-]`). Requires `:dispatch`. Accepts `:clef`, `:aux-range`, `:available-clefs`, `:id`, `:instrument-id`, `:locale`, `:editable?` |
| `ooloi-musician-editor` | Musician editor built on `ooloi-openable-pane` with `:arrow-only-expand true` — the outermost of the entity editors. `:graphic` the composed numbered-name header with its doubling annotation; content VBox with the musician's `:name`, `:short-name` and `:number` rows followed by an `ooloi-instrument-editor` per instrument. **Requires `:dispatch`** (*Entity Editors*, below). Accepts `:musician`, `:numeral-settings`, `:selection`, `:expanded`, `:locale`, `:lazy-content`, and the three window-local drag callbacks `:on-musician-drag-detected`, `:on-instrument-drag-detected`, `:on-staff-drag-detected` |
| `ooloi-instrument-editor` | Instrument editor built on `ooloi-openable-pane` with `:arrow-only-expand true`. HBox graphic (name, comment, spacer, language); content VBox with labelled fields and stave editors. Passes `(permissions/allowed? :edit-staff)` as `:editable?` to each stave editor. **Requires `:dispatch`** — asserted, so a window that omits it fails at first render (*Entity Editors*, below). Accepts `:instrument`, `:locale`, `:editable?`, `:selected-staves`, `:on-staff-clicked`, `:on-staff-drag-detected` (3-arity fn wrapped in per-stave closure), `:on-collapsed`, `:on-expanded-changed`. `:on-drag-over` marks a stave drag's target instrument whether expanded or collapsed; a collapsed instrument **spring-opens** after a hover dwell (*Spring-loading*, under §The Piece Window's Panes) so the drop lands inside, rather than rejecting |
| `ooloi-staff-editor` | Stave editor built on `ooloi-openable-pane` with `:arrow-only-expand true`. HBox graphic with stave name and translated written default-clef. Content VBox with name/short-name text fields, num-lines spinner, written-clef (with aux-ranges), sounding-clef (when transposing). All controls respect `:editable?`. **Requires `:dispatch`** (*Entity Editors*, below). Accepts `:staff`, `:locale`, `:editable?`, `:transposing?`, `:instrument-id`, `:selected`, `:on-mouse-clicked`. `:on-drag-over` sets `:target-instrument-id` and `:target-staff-id` (the latter used by copy; the reorder position comes from the shared drop-target scan) |
| `ooloi-layout-editor` | Layout editor built on `ooloi-openable-pane` — the Layouts pane's peer of `ooloi-musician-editor`, built to the same pattern so a reader who has understood one entity editor finds nothing new. `:graphic` the composed layout title with its doubling annotation; content the layout's own field rows followed by the musicians it lists, each an openable-but-**empty** pane (the Layouts pane shows musicians, never their staves). `:name` is the layout's only editable field, and blanking it returns the header to its derived form — a name *override* rather than a stored title. Selection is context-scoped to `[:layout id]`, so the same musician selected in the Musicians pane or another layout does not light up here. **Requires `:dispatch`**. Accepts `:layout`, `:musicians`, `:numeral-settings`, `:selection`, `:expanded`, `:locale`, and the window-local drag callbacks `:on-layout-drag-detected`, `:on-layout-musician-drag-detected`, `:on-drag-over` |
| `ooloi-setting-row` | One row of a generated settings form: an `ooloi-openable-pane` tile titled by the setting's label, with its wrapped, muted description, its control and a per-field reset shown only when the value differs from the default. The control follows the declaration — a `:checkbox` control hint gives a checkbox, `:choices` a combo box, a numeric default a numeric field, anything else a text field — and `:validate` refuses a commit before it is dispatched. The entity-editor contract: the setting arrives as values (`:setting-key`, `:current`, `:default`), and **`:dispatch` is required**, a commit or reset being a dispatched event whose meaning the mounting window decides. Shared by the App Settings and Piece Preferences windows (§10.2) |
| `ooloi-setting-tabs` | The tabbed surface holding the rows, one tab per category, ordered by translated label so a new category needs no ordering decision; the rows within a tab keep their declared order. Reports the tab gained (never the tab lost) and takes `:selected-category` back in. Accepts `:tabs`, `:selected-category`, `:locale`; **requires `:dispatch`**. Shared by both settings windows |
| `ooloi-setting-button-bar` | The bar beneath the App Settings form: Reset All Defaults and OK, both reporting through `:dispatch` rather than acting. Accepts `:reset-all-key`, `:locale`; **requires `:dispatch`**. The Piece Preferences window has no bar (§10.2) |

These ensure consistent spatial rhythm throughout the application without repeating layout logic in every module.

**Utility helpers** — not component functions, but shared imperative helpers a UI module reaches for. `action-handler` lives in `ui/core/fx.clj`, beside `run-later!` and `assert-fx-thread!`: a menu item, a window transition and a dialog all need one, and only one of those has anything to do with building a scene graph.

| Function | Namespace | Signature | Purpose |
|----------|-----------|-----------|---------|
| `action-handler` | `ui.core.fx` | `[f]` | Returns a `javafx.event.EventHandler` that calls `(f)`, ignoring the event. Use instead of inline `reify javafx.event.EventHandler` for `.setOnAction`, `.setOnFinished` and similar no-arg wiring |

#### Entity Editors

`ooloi-musician-editor`, `ooloi-instrument-editor` and `ooloi-staff-editor` are one pattern in three
sizes, mounted by two windows that hold their data quite differently — the Instrument Library, which
owns its catalogue outright, and the Piece Window, which holds a projection of a piece it does not own.
An editor for a further entity is written by following this shape rather than inventing one.

**The shape.** An entity editor is an `ooloi-openable-pane` with `:arrow-only-expand true`, whose
`:graphic` is the entity's composed header and whose `:content` is a `:v-box` of that entity's own
editable field rows — `ooloi-labelled-field` wrapping a dense control — followed by an editor per
structural child. Nothing else nests: a musician editor contains instrument editors, an instrument
editor contains stave editors, a stave editor contains only rows.

**Every commit is one event carrying its own value.** A control builds a closure that dispatches
`{:event/type :<entity>-field-changed :id <entity-id> :field <field> :value <v>}`. There is no
accumulator, no keystroke event, and no separate blur event meaning *committed* — the value travels
with the commit, so the mounting window holds no per-field state. The event name is
`<entity>-field-changed`; a commit-shaped name such as `:<entity>-field-commit` is not used.

**`:dispatch` is a required prop, not optional plumbing.** Every component that builds commit closures
calls `assert-dispatch!` and refuses to render without one, in the manner the formatters already refuse
a `:text-key` without a `:locale`. The failure then arrives at the first render of any window mounting
the editor, rather than waiting for a user to type into a field nobody tested.

**Two routes reach the window's handler, and they are not the same route.** A commit closure calls the
`:dispatch` function the window passed down; a map-valued prop — `:on-mouse-clicked`, a combo box's
`:on-value-changed`, a button's `:on-action` — is routed by cljfx through the renderer's
`:fx.opt/map-event-handler`, the window's `:window/handler`. Both arrive at the same handler, and the
distinction matters only when testing: a mutation that breaks one leaves the other working. See
*A Direct-Dispatch Test Is No Evidence That a Control Is Wired*.

**What the window does with a commit is the window's own business.** The Instrument Library has the
record in hand and applies the result with object-form setters. The Piece Window must name the
operation instead — one granular `SRV/<setter>` on the entity's own VPD, resolved from the event's
`:id` against the live projection, dispatched off the JavaFX thread and never read back. Field
granularity is kept rather than accumulating a form and submitting it whole, which is what lets the
gRPC boundary name each undo step from the operation itself
([ADR-0015](../ADRs/0015-Undo-and-Redo.md#mutation-sites--how-resources-register-undo-steps) §Mutation
Sites): the Edit menu reads *Set Name* with nothing composed for the purpose. A handler that recognises no such field raises rather than falling
through silently, naming the level and the field, so an untaught arm surfaces as a notification.

**Where the write computation lives.** Fields that are parts of a larger value — a range half, a
transposition component, a clef override, an aux range — need a read-modify-write against the entity
as it stands, and that arithmetic is identical in both windows. It lives in `ui.core.field-edits`,
which takes the entity and the commit and returns the **writes**, `{:attr … :value …}`. A field that
is a plain slot needs nothing there; the musician handler uses `field-edits` not at all.

**It returns nothing that restates a value the entity already holds.** A commit fires at a moment the
control chose, and a moment carries no information about whether anything changed — so the question is
asked at the control for what was *typed*, and here for what was *computed*. Unticking Transposing
brings every stave's written clef into line with its sounding one, and a transposing instrument usually
reads the clef it sounds in, so most of those writes say nothing new.

**The count settles whether the writes must land together; the ACT settles what the undo step is
called.** Two questions, and neither answers the other. Reading the second off the first held only
while every write was still being sent, because the one commit that wrote more than once happened also
to be the one that deserved a name — see
[ADR-0042](../ADRs/0042-UI-Specification-Format.md) §*Consequence for undo*.

**A field row displaces the geometry a drop scan counts.** Where an editor's pane is also a drop
target, its content children are no longer only the structural children — the field rows are children
too. The shared scan tolerates this by construction: `compute-rows-drop-target-id` skips a node with
no `:id`, and `staff-drop-target-id` filters to `TitledPane`. Any scan that instead counts rows
positionally must apply the same filter, or every drop into an expanded pane lands one position late,
silently and with nothing failing.

#### What a Committed Name Becomes

A field commit does not always store what was typed, and the rules hold in both windows that mount
these editors.

**Committed text is trimmed.** Leading and trailing whitespace is stripped in
`ooloi-dense-text-field`, on both arms of its commit contract — Enter and focus loss — so every text
control in the application inherits it and no call site repeats it. That is the argument
`ooloi-dense-numeric-field` already makes for housing its own coercion there.

There is one commit route, not two arms of one. `:on-action` is a cljfx prop, replaced on every
render; the blur listener is installed once at node creation, where it can see nothing a later
render changed, so it does not commit — it fires the same `ActionEvent` Enter fires. Two triggers,
one handler.

**A blank name reverts where the entity has a derivation.** A Musician takes its name from its main
instrument and a Layout from the musicians it lists, so emptying either field means the derived
name. Written, not displayed: a name existing only as a display value is not there to be reached
for afterwards, and a layout's name is where the user starts when they come to format that layout.
A Layout's pane
header shows a derived title over an empty slot regardless, so a test of this behaviour must read
the **field** — the piece and the header are both satisfied by a field left stale.

**Written only where it differs from what is stored, which is usually not the case.** A musician's
name *is* its main instrument's until someone edits it, so the ordinary clear asks for the value
already there — and writing it would cost a call, an event, a refetch on every subscribed client and
an undo step for a field nobody changed. A name is a plain slot and never reaches the write
computation that drops an instrument's no-op writes, so the same question is asked in `name-to-write`
instead.

**The revert repaints the field, and only for the two fields that have a derivation.** A field is a
view of the model, and a commit does not otherwise touch it: the render that follows a write
repaints it. The blank revert is the exception, and the rule above is exactly why — the derived value
usually equals the stored one, so nothing is written, no event is emitted, no render follows, and the
box would stay empty showing a value the model declined. So the Musician name field and the Layout name field ask for
the revert, by name, and nothing else does. A field that stores a blank as the blank it is has no
use for one, and imposing it on every text control would put a visible revert-then-update on
gestures that never needed it.

Where there is nothing to derive from, the typed value stands. A Musician holding no instruments has
no main, and an Instrument has no derivation at all — an instrument in a piece is a copy taken from
the library at drop time with no link back, and the derivations run the other way, a musician taking
its name from its instrument. Constraining those is field validation's business, not the commit
handler's.

**A Staff name is optional, and usually absent**, so Staff stands outside this entirely and a cleared
stave name is stored as the blank it is. A stave name exists for the multi-stave instrument — an
organ's Manual and Pedal, a choir's voice parts — and the great majority of the staves in the bundled
library carry none. `:short-name` is outside it too, on every entity: an abbreviation a user does not
want is legitimately absent.

**Blank means `clojure.string/blank?`** — nil, the empty string, or any run of whitespace. The
narrower test would admit `"   "` as a name every display treats as absent, and would disagree with
`layout-automatic-name?`, which asks the same question of a stored name.

**The decision is made once**, in `name-to-write`, each caller composing only its own derivation. A
rule spelled out per entity is a rule that drifts — the argument ADR-0054 §8 makes for the numbering
pass, applying again here.

### 4.5 Per-Window Reactive Renderer

Every application window uses a **per-window reactive renderer** ([ADR‑0042](../ADRs/0042-UI-Specification-Format.md)). The renderer manages the content Node reactively; the UI Manager manages the Stage. These two responsibilities are absolute and never overlap. One-time `cljfx/create-component` + `cljfx/instance` materialisation without a renderer is reserved for three windows that a re-render could not change. `show-confirmation!` materialises a message + OK/Cancel button-bar spec, shows it through the blocking `show-modal!`, and returns a boolean synchronously via `.showAndWait`; confirmation dialogs are transient (not registered) and have no lifecycle after dismissal. The splash screen is built before the theme is loaded and gone before the user could change anything. The collaboration palette declares `:window/content-spec`, which the UI Manager materialises once, and carries no translated text. All other windows use `cljfx/mount-renderer`.

The architecture divides responsibility clearly:

* The **UI Manager** manages the Stage: creation, registry, geometry persistence, lifecycle events.
* A **cljfx renderer** manages the content Node: reactive diffs and patches driven by a private state atom.

These two responsibilities never overlap.

```
  show-*! (window module)
       │  :window-open-requested, through the window-request facade:
       │  :window/spec-fn, :window/handler, a fresh :window/state atom
       ▼
  UI Manager (:window-requests subscriber)
       │  cljfx/create-renderer
       │    :middleware — wrap-map-desc (atom value → spec)
       │    :fx.opt/map-event-handler — the window's handler
       │  cljfx/mount-renderer — the renderer watches the state atom
       │  cljfx/instance — the JavaFX Node, as :window/content
       ▼
  show-window!
  Stage → window-registry
```

Each `show-piece-window!` call publishes a fresh event with a fresh state atom, so any number of piece windows can be open simultaneously — each has fully isolated state, its own renderer, and its own lifecycle. The declarative pipeline handles renderer registration (for locale and theme reactivity) on open, and unmounts the renderer automatically on close. No window module subscribes to `:window-lifecycle` directly or manages its own cleanup.

The renderer is created with two configurations:

* **`:middleware`** — `cljfx/wrap-map-desc` transforms each new atom value into a cljfx description by calling the window's spec function with the current state.
* **`:fx.opt/map-event-handler`** — routes all map-form `:on-action` events through a single dispatcher. When a cljfx element carries `{:on-action {:ooloi/event :some-command}}` (a map, not a function), cljfx appends the JavaFX event object and calls this handler on the JAT.

Inside the UI Manager's subscriber, `cljfx/mount-renderer` sets the renderer watching the atom, and `cljfx/instance` extracts the JavaFX Node, which becomes the window's `:window/content` as the request is passed on to `show-window!`. From that point, `swap!`ing the state atom causes the renderer to diff and patch the live scene graph without recreating the Stage.

**Two-tier event routing.** Map-form events are pure data — serialisable, inspectable, loggable. The `:fx.opt/map-event-handler` dispatcher routes them:

* **Module-internal events** (navigation, selection, drag-and-drop reactions, backend data updates) are handled entirely within the window module.
* **Application-level commands** (quit, show another window) bubble out through an injected `dispatch-fn` to `system.clj`'s action handlers. The `dispatch-fn` is injected by the caller — the window module holds no direct reference to application state or action tables. This keeps each window module independently testable.

#### Declarative Event Dispatch Pipeline

The UI Manager provides a **declarative event dispatch pipeline** for interactive windows. Rather than manually constructing a renderer and wiring event handlers, a window declares its needs in the `:window-open-requested` event:

```clojure
(eb/publish! (:event-bus mgr) :window-requests
  [{:type              :window-open-requested
    :window/id         :instrument-library
    :window/spec-fn    instrument-library-spec      ;; state → cljfx description
    :window/handler    il-event-handler             ;; event → effects map (pure)
    :window/co-effects {:state *il-state}           ;; atoms derefed into event
    :window/effects    {:state *il-state}           ;; atoms reset from effects map
    :window/state      *il-state                    ;; atom the renderer watches
    :window/title-key  :menu.window.instrument-library}])
```

The UI Manager composes the handler with `cljfx/wrap-co-effects` and `cljfx/wrap-effects`, creates the renderer, mounts it on the state atom, and extracts the JavaFX Node for `show-window!`. The handler is pure: receives an event map with co-effect values merged in, returns an effects map. No side effects in the handler body.

See [ADR-0042](../ADRs/0042-UI-Specification-Format.md) §Event Dispatch Pipeline for the full specification.

#### Declarative Convergence

Every window type in Ooloi converges on the same fully declarative pattern: a single `eb/publish!` call with a data map that declares intent — spec function, event handler, state atom, subscriptions, watches, and stylesheets. The UI Manager's pipeline handles all lifecycle plumbing: renderer creation, mounting, registration, event bus subscriptions, atom watches, stylesheet loading, and cleanup on close. No window module subscribes to `:window-lifecycle` directly, calls `register-renderer!`, calls `cljfx/unmount-renderer`, or manages its own cleanup. Every renderer window uses this pipeline, without exception.

**A declared `:window/watches` entry is delivered the ref's current value when it is installed**, not only on subsequent changes ([ADR-0042 §Declared atom watches](../ADRs/0042-UI-Specification-Format.md#declared-atom-watches-windowwatches)). The open request is published to the bus and dispatched on the shared pool, so a window that both declares a watch and starts a fetch answering its own open would otherwise lose the result: the fetch lands before the watch exists. The practical consequence for a window module is that it must **not** also seed its state atom from the ref at request time — that write is the same one, only staler, and it hides the gap rather than closing it.

`ooloi-openable-pane` provides two properties every consumer can draw on: opt-in lazy content (`:lazy-content`) and built-in drag-and-drop support (`:on-drag-over` event filter). The Piece window's panes use the second throughout: instruments dragged from the Instrument Library window create Musicians and doublings in the piece; Musicians dragged onto the Layouts pane are assigned to Layouts, which is how scores and parts are made. The same `ooloi-openable-pane` with `:arrow-only-expand`, `:on-drag-over`, and `:on-expanded-changed` serves the Musicians and Layouts panels without new infrastructure. The Piece window as a whole — its two panes, drag-and-drop gestures, title, piece settings, and undo — is specified in [ADR-0053](../ADRs/0053-Piece-Window-and-Piece-Preferences.md).

Lazy content is **opt-in** (`:lazy-content true`, default off), because it carries two constraints the default avoids. First, it defers node *materialisation*, not description *construction*: the pane substitutes an empty VBox for `:content` after the caller has already built the content description, so cljfx never materialises the real nodes — but the description was still constructed. Content that is expensive to *construct* (the Instrument Library's family panes build one spec per instrument) must therefore guard construction at the call site — `:children (if expanded (specs) [])` — not via `:lazy-content`, which would build and discard every spec on each render. This is deliberate two-tier laziness: a spec-level guard for the large-list tier, `:lazy-content` for the moderate tier. Second, lazy content carries a re-render obligation: a collapsed pane shows its content only once the description is rebuilt with `:expanded true`, which only the renderer's state owner can trigger, so a `:lazy-content` consumer must bump its render state in `:on-expanded-changed` or the pane expands to an empty body. The default (`:lazy-content false`) builds content always and lets the TitledPane show/hide it — safe for naive consumers (the settings tiles of both settings windows, and the Piece window's panes). **Not provided:** a single always-efficient mechanism — deferring both construction and materialisation behind one opt-in and folding in the re-render trigger, likely by passing content as a thunk evaluated only on expand — would remove the consumer's choice between a spec-level guard and `:lazy-content` and the hand-rolled re-render wiring; it is withheld until a consumer makes the cost concrete.

New windows follow a single step: publish a `:window-open-requested` event with a data map declaring `:window/spec-fn`, `:window/handler`, `:window/state`, and optionally `:window/subscriptions`, `:window/watches`, `:window/stylesheets`, and the lifecycle hooks `:window/on-open` / `:window/on-close`. The pipeline builds the renderer, mounts it, registers it, wires all declared subscriptions and watches, loads stylesheets on the scene, runs `:window/on-open` as the last step before `:window-opened` is published, and handles all cleanup on close (running `:window/on-close` first). Locale reactivity, theme reactivity, geometry persistence, and lifecycle management are automatic.

#### A window opens empty, and is right only after being closed and reopened

The window shows nothing on its first open — empty panes, no rows, no instruments — and closing it and opening it again shows everything. The data was fetched, the atom was populated, and the view never saw it. The window is displaying stale view state, and nothing failed anywhere: no exception, no error notification, no failed request.

**This is a missed watch rather than a failed fetch.** The window declares a `:window/watches` entry to keep its view in step with a ref. The UI Manager installs that watch while registering the window, and registration happens asynchronously — the open request is published to the event bus and dispatched on the shared pool. A fetch answering that same open can complete first, particularly over in-process transport. `add-watch` reports subsequent changes and nothing else, so a watch installed after its value has already arrived never fires for it, and the view keeps whatever its state atom happened to hold. Reopening the window works because the value is in the cache by then.

Installing a watch therefore delivers the ref's current value, which closes that gap for every window ([ADR-0042 §Declared atom watches](../ADRs/0042-UI-Specification-Format.md#declared-atom-watches-windowwatches)). If a window still opens empty after that, check whether it is also seeding its own state atom from the same ref at request time: that write is staler than the delivery, and it hides the gap rather than closing it.

#### Shared interaction capabilities — the parity matrix

The Instrument Library window, the Musicians pane, and the Layouts pane are three incarnations of **one**
shared selection / expansion / drag-and-drop model, so their user-facing capabilities are kept in **parity**.
This matrix is the coordination point: when a capability is added or changed in one consumer, the matrix is
updated and the others reconciled — parity is easy to break silently otherwise. It is a thin index; the
per-consumer mechanics live in the sections below. `✓` present · `◻` planned · `—` not applicable.

| Capability | Instrument Library | Musicians pane | Layouts pane |
|---|---|---|---|
| Single-click select (`sel/select-one`, gated on `ofx/selection-click?`) | ✓ | ✓ | ✓ |
| Cmd/Shift multi-select (`sel/toggle-selection` / `sel/extend-selection`) | ✓ | ✓ | ✓ |
| Arrow-key navigation (`sel/move-selection`; a click grants focus) | ✓ | ✓ | ✓ |
| Context-scoped highlight (`:selection {:context …}`) | — one context | ✓ `:musicians` | ✓ `:layouts` / `[:layout id]` |
| Click empty space clears the selection (a row click consumes its own event) | — | ✓ | ✓ |
| Selection survives the refetch (keyed by structural id) | ✓ | ✓ | ✓ |
| Selection-on-drag (a drag on an unselected item selects it first) | ✓ | ✓ | ✓ |
| Reorder within a parent — drag (`reorder-<elem>`, shared drop-target scan) | ✓ — instrument level: own scan | ✓ | ✓ |
| Copy within a parent (`SRV/atomic [copy-<elem>]` — a structural copy clones) | ✓ | ✓ | ✓ layouts |
| Copy cross-parent (stave→instrument; instrument→musician) | ✓ | ✓ | —² |
| Cross-parent *move* — deliberately **rejected**, use copy | — | — | — |
| Spring-loading (a collapsed container opens under a hovering drag it would accept) | ✓ instrument | ✓ musician, instrument | ✓ layout |
| Multi-item drag (one `SRV/atomic` for the whole selection) | ✓ | ✓ | ✓ |
| Guarded delete — one shared guard, a single neutral confirmation iff it contains music | —¹ | ✓ | ✓ |
| Inline field-edit (field-commit → `SRV/set-*` on the entity's address) | ✓ | ✓ | ✓ layout name |
| Double-click to open / navigate | — (`>` opens) | — (`>` opens) | ✓ musician → Musicians pane |
| **Backend submission** | **en-bloc** `set-instrument-library` (full-replace + conflict-retry) | **per-gesture** `SRV/atomic` granular operations | **per-gesture** `SRV/atomic` granular operations |

¹ Instrument-Library entities are content-free **templates**, so removal needs no music-content confirmation
and no by-reference sourcing — a copy legitimately carries the value. The panes hold real piece content,
which is why their copies source **by reference** on the server: the client sends only the source's VPD,
and `add-<elem>` / `add-item` accepts that VPD as its item and resolves it to the referenced element
server-side (content never crosses the wire, resolved from the client-side structural projection the
window already holds — see [Polymorphic API Guide](POLYMORPHIC_API_GUIDE.md#the-item-can-be-a-reference-too--a-vpd-as-the-thing-to-add)) and their deletes are guarded.

² A layout lists its musicians by reference and each at most once, so there is nothing to copy from one layout
into another: `copy-musician` on a layout is refused, and a musician dragged out of one layout onto another does
nothing ([ADR-0053](../ADRs/0053-Piece-Window-and-Piece-Preferences.md) §4). A musician reaches a second layout
by being dragged there from the Musicians pane.

**The one load-bearing difference is the last row.** The library submits the whole (small, content-free)
catalogue en bloc; the panes compose one `SRV/atomic` batch of granular operations per gesture against the
large, music-bearing piece. Everything else is intended to match.

#### The Piece Window's Panes — the shared model, second incarnation

The Instrument Library window, the **Piece window's Musicians pane** and its Layouts pane are the three consumers of Ooloi's shared selection / expansion / drag-and-drop core. All three are the *same* small model in different clothes — a new pane is a re-parameterisation, not new infrastructure. The window holds its state in a per-window `*piece-state` atom, the same atom the invalidation/refetch cycle writes the piece's structural projection into; every gesture is either an internal state mutation or a composed backend call.

- **One internal dispatcher.** The window installs a single event handler as its `:window/handler`; cljfx routes every spec-emitted map event through it. It is a *self-contained dispatch world* ([ADR-0042](../ADRs/0042-UI-Specification-Format.md)): piece-internal events — a click that selects, an arrow that toggles a pane open, a key that moves the selection — mutate `*piece-state` in place; only an application-level command bubbles out to the injected dispatch function. A pane never reaches past the window.

- **Selection is one flat map with a context** — a context (which pane a selection was made in, and which layout for a musician shown inside one), a level (`:musician` / `:instrument` / `:staff`, and `:layout` in the Layouts pane), and a single anchor-first id-vector. The context matters because the same musician appears in the Musicians pane and inside every layout that lists it: tagging the selection with where the click came from confines the highlight to that occurrence rather than lighting up every copy of that musician. Mutual exclusivity is structural: there is only ever one selection. The type-agnostic selection primitives (plain / toggle / extend / arrow-move) operate on the id-vector, each caller supplying its context's ordered sibling ids — for a musician selected inside a layout, that layout's own musician order; the render derives every pane's highlight from the map, so multi-selection needs no extra rendering. The selection **survives the refetch** — the refetch replaces only the structural projection, never the selection, and its ids keep resolving to the (possibly reordered) entities, so a reorder leaves the very same entities selected. And **clicking empty pane space clears the selection**; a row click consumes its own event so it never reaches that deselect, keeping the selection (and multi-select) intact.

- **Expansion is one flat map, and every level rests closed until the user opens it** — musicians, instruments and staves in the Musicians pane, layouts and their musicians in the Layouts pane. The map is keyed by each entity's stable structural id, so a toggle survives the projection refetch, and it holds only the ids the user has touched rather than being seeded with every id on each refetch. Why a container does not open merely because it has just been created — and why a closed row still says what it holds — is [ADR-0053](../ADRs/0053-Piece-Window-and-Piece-Preferences.md) §3. That same map of explicit toggles is what the window **remembers across sessions**: on close, both panes' expansion maps and the split-divider position are written to the window's own persisted record (keyed by the piece's UUID, alongside its geometry); on reopen they are restored, so a piece comes back arranged as it was left, while a pane the user never touched rests closed. It is a *map* rather than a set because an entry records a toggle in either direction and the whole map is persisted and restored as it stands.

- **A drag-and-drop gesture composes one backend transaction.** A drop reads what was dragged and where it landed, composes the corresponding backend calls, submits them as one atomic batch, and trusts the invalidation/refetch cycle to redraw — never an optimistic local mutation. Every *copy* — a clone, held with the platform's copy modifier — is an ordinary insert followed by a re-identify step in the same transaction, so the copy stops sharing identity with its source before anything observes it: a duplicate-in-place then a fresh-id pass when source and copy share a container, an insert-by-reference then a fresh-id pass when the copy lands in a different one. And a gesture may be *refused*: dropping a musician onto a layout that already lists it composes nothing — the first refused drop in the workspace, because no musician appears twice in one score or part. The refusal is meant to be signalled with the operating system's no-drop cursor; on macOS that cursor does not appear during the refused drag-over, though the drop is refused regardless.

- **An inline field edit is one call, and what it should write is shared with the Instrument Library.** The entity editors announce every edit at field granularity, and the Piece Window keeps that granularity: a commit becomes one granular setter on that entity's own VPD, not an accumulated form submitted whole. Because it is one operation, the boundary names its undo step from the operation itself ([ADR-0015](../ADRs/0015-Undo-and-Redo.md#mutation-sites--how-resources-register-undo-steps) §Mutation Sites), so the Edit menu reads *Set Name* with nothing composed for the purpose; grouping it into an *unnamed* batch would replace that with the batch's generic label. **A composite field does not mean a batched commit** — a range half, a transposition component and a clef override are each read-modify-written into a single setter call. **What composes a batch is the act**: unticking Transposing is an atomic batch carrying an explicit name, and stays one even when dropping its no-op writes leaves it a single operation, because the name belongs to the act rather than to the count. Nothing is sent at all where the value does not differ from what the entity holds.

  Working out *what* to write is the same arithmetic in both windows, and it lives in one place: `ui.core.field-edits` takes the entity as it currently stands and the commit, and returns the **writes** — `{:attr … :value …}`, plus a stave index where a write targets a stave. Returning writes rather than a function over an entity is what lets the two windows differ where they must: the Instrument Library has the record in hand and reduces them onto it, while the Piece Window holds a projection of a piece it does not own and must name the operation instead. It returns nothing that restates a value the entity already holds, so a commit that changed nothing produces nothing to send; the count of what remains says whether those writes must land together, and the act — never the count — says what the undo step is called.

- **Spring-loading — a closed container opens under a hover.** A container collapsed when a drag begins is not a dead end: hovering a compatible drag over it opens it after a brief dwell, so the drop lands inside where it can be seen, rather than being rejected. This belongs to the drop *target*, not the drag — a closed Musician opens for a library instrument exactly as for one dragged within the pane, a closed Instrument for any stave, a closed Layout for a Musicians selection. The dwell is what makes it a spring-load rather than open-on-touch: a cursor merely passing over on its way elsewhere must not open every pane it crosses.

- **A layout references its musicians, and the API hides that entirely.** A Layout does not nest Musicians; it holds a flat vector of musician *references* — its `:musician-uuids` — so a doubling or a rename propagates to every score and part for free, and the two panes can never diverge. Yet the drop handler, and any other caller — a script, a plugin, backend code — assigns, reorders, and removes musicians in a layout with the *ordinary* musician verbs (`add-musician`, `reorder-musician`, `remove-musician`); an `:around` on each recognises a Layout target and redirects the write to reference maintenance, so no code ever needs to know the representation differs from a container that owns its musicians. The reference model is real, load-bearing, and invisible to everyone above it.

- **Deletion is guarded, uniformly.** Deleting a Musician, Instrument, Staff, or Layout routes through one guard: off the render thread it asks the backend whether *any* selected entity contains music, and only if so raises a single blocking confirmation before composing the delete — otherwise the delete proceeds with no prompt. The prompt is deliberately **neutral** — *"The selection contains music. Delete it anyway?"* — rather than naming each entity or counting them: a counted message would mislead on a mixed selection, since the whole selection is removed, not only the music-bearing part, and one uniform prompt is less for the user to parse. A layout owns no music, so its guard asks about the musicians the layout *references* — deleting a layout loses no notes, but the confirmation still protects a populated score or part from being discarded.

- **Focus is explicit, and the pane filters are shared.** Because the openable pane consumes the mouse-press that would otherwise focus it, keyboard navigation needs a deliberate focus grant on click — guarded so it never steals focus from an editor's text field or combo box. The click filters that grant focus, dispatch delete and arrow keys, accept drops, and clear the selection on an empty-space click are installed by a single shared routine that both the Musicians and Layouts panes call, parameterised by each pane's own drag handlers — the obviously-shareable wiring is shared even while the higher-level "tree pane" abstraction stays deferred. The focus grant is the kind of interaction only a real windowing test, driving genuine OS focus, can verify.

The Layouts pane is built by **replicating** this realisation — the same dispatcher, the same flat selection map at a new level, a separate per-pane expansion map, the same drop-composes-a-transaction shape — rather than by sharing a common abstraction. Extracting a shared "selectable, expandable tree pane" is deliberately deferred until the shape has stopped moving: replicate now, extract later — where what is replicated is the *pane wiring*. The lower-level pieces are shared the moment a second consumer needs them: the selection primitives, and the **drag drop-target resolution** — one geometry scan, which every piece-window reorder and the Instrument Library's stave reorder resolve through (the IL's instrument reorder carries its own implementation of the same midpoint arithmetic), so a drop lands the same way whether it is released on a row, in a gap, or in the whitespace below the last row; the enclosing scroll-pane accepts across its whole area, the scan reports the insert-after position, and the handler composes the reorder as one transaction. The Piece window as a whole is specified in [ADR-0053](../ADRs/0053-Piece-Window-and-Piece-Preferences.md).

The Layouts pane renders a layout's ordered musician references: each layout an openable pane, the musicians it lists as openable-but-**empty** panes — the Layouts pane shows musicians, never their staves; a different, simpler editor than the Musicians pane's. A layout with no name derives its header from what it lists — a part for one musician, a score for many, and an empty score for none — through the translation layer. Its expansion is tracked in a **separate map from the Musicians pane's**: a musician can appear in a layout and in the Musicians pane at once, and the two views open and close independently.

A Musicians selection dragged onto the Layouts pane composes one backend transaction — a new layout, then each dragged musician added to it — and the frontend never writes the reference vector itself: it hands the backend the musicians and the backend records the references. That add-side operation surfaced a subtlety in the value-path API. The generated vector-mutation family, given a path descriptor, writes the slot named by the operation on whatever node the path resolves to, rather than dispatching a type-specific method — so adding a musician *to a layout* is not simply the layout-typed method of the same op; it needs a path-form wrapper that redirects the write to the layout's reference vector.

One frontend rule the piece window makes concrete: **the frontend holds projections, not domain records.** The structural snapshot it renders is a reduced, plain-map projection of the backend piece — it is not composed of the piece's record types. So any backend operation the frontend feeds one of these projected entities must read its identity by plain field access, never by a record-type accessor that dispatches on the concrete class: the projection is a map, and the accessor has no method for it. A test that constructs real records instead of driving the real projected shape can pass while the running application fails on the first gesture — the data shape under test must be the one production produces, not a convenient stand-in.

### 4.6 Style Classes — The setAll() Trap

cljfx maps `:style-class` to `Node.getStyleClass().setAll(...)`. **setAll replaces the entire style class list** — it does not append. JavaFX controls set their own defaults in their constructors, including base-class names inherited from their superclass hierarchy. AtlantaFX's CSS targets those base-class selectors for borders and backgrounds. Strip a base class and the control renders without visible borders — it looks like a plain label.

The two controls most commonly affected in settings and form UIs:

| Control | ❌ Dangerous | ✅ Correct |
|---------|-------------|-----------|
| `ComboBox` | `["combo-box" "dense"]` | `["combo-box" "combo-box-base" "dense"]` |
| `TextField` | `["text-field" "dense"]` | `["text-input" "text-field" "dense"]` |

AtlantaFX's border and background CSS for `ComboBox` is on `.combo-box-base`; for `TextField` it is on `.text-input`. Strip either and the control becomes invisible against the window surface.

**The rule:** Before writing a custom `:style-class` list, look up the cljfx default for that node type. Defaults are declared in the cljfx source as `:default` on the `:style-class` prop (e.g. `cljfx.fx.combo-box`, `cljfx.fx.text-field`). Every class in the default must appear in your custom list.

**Formatter functions eliminate the risk.** The `ooloi-dense-combo-box`, `ooloi-dense-text-field`, and `ooloi-search-field` formatters in `ooloi.frontend.ui.core.cljfx` embed the correct `:style-class` lists internally. Application code using these as `:fx/type` values cannot accidentally strip a base class.

**`ooloi-dense-combo-box` with `:choices`** is the standard pattern for keyword-based dropdowns. When `:choices` is provided (a map of `keyword → tr-key-or-string`), the formatter uses cljfx's **cell factory pattern**: `:button-cell` controls how the selected value displays, `:cell-factory` `{:fx/cell-type :list-cell :describe fn}` controls how dropdown items display. Items remain as keywords throughout — no string translation, no reverse lookup. The `:on-value-changed` handler receives the keyword directly as `:fx/event`, preserving map event handler dispatch. The `:locale` cache-buster works because re-render creates new cell factory functions that capture the current `tr`. Without `:choices`, props pass through unchanged. All new dropdown menus with named options should use `:choices`.

**Tempting shortcut — do not use:** using `ext-on-instance-lifecycle :on-created` to call `.add` on the style class list avoids having to look up the defaults — but the result is not pure data, cannot be serialised over gRPC, and is inconsistent with ADR-0042. Write the complete `:style-class` list in the spec, or use the appropriate formatter.

**CSS child selectors on themed parent nodes.** Adding a custom class to a `TitledPane` — for example `"setting-tile"` — means that CSS child selectors now match TitledPane's internal structure. `.setting-tile > .content` matches the collapsible body pane. Setting any solid background colour on that pane (including `-color-bg-subtle`) can make all controls nested inside it appear borderless, because AtlantaFX simulates borders via multi-stop `-fx-background-color` layers whose outer stop blends into the parent surface. Use `transparent` for TitledPane content backgrounds when controls are placed inside.

### 4.7 JavaFX Event Phases and the Interactive Control Guard

A JavaFX mouse click is not one event but three, each with a capturing phase (event *filters*, top-down) followed by a bubbling phase (event *handlers*, bottom-up):

1. **MOUSE_PRESSED** — control interaction *begins* here. TextFields gain focus, ComboBoxes open popups, Spinner buttons fire, CheckBoxes arm.
2. **MOUSE_RELEASED** — CheckBoxes and ToggleButtons commit their state change.
3. **MOUSE_CLICKED** — synthesised after a press and release on the same node. Selection logic and focus-reclaim filters typically live here.

That ordering has a consequence which is not obvious and has caused real regressions. **A MOUSE_CLICKED filter runs *after* a control has begun its interaction on MOUSE_PRESSED but *before* it has completed it.** So a filter that calls `.requestFocus`, `.consume`, or triggers a cljfx re-render will interrupt controls mid-gesture — and which controls break depends entirely on when they commit:

| Control | Commits on | Survives a MOUSE_CLICKED focus steal? |
|---------|-----------|---------------------------------------|
| CheckBox | MOUSE_RELEASED (action event) | **Yes** — the toggle is already committed |
| Spinner | MOUSE_PRESSED (arrow buttons) | **Yes** — the value has already changed |
| ComboBox | MOUSE_PRESSED (popup opens) | **No** — the popup closes when focus is stolen |
| TextField | MOUSE_PRESSED (gains focus) | **No** — the caret vanishes when focus is stolen |

This is why the bug presents so confusingly: checkboxes and spinners keep working while combo-boxes and text fields quietly stop, in the same container, from the same filter.

**The guard.** `inside-interactive-control?` (`ui/core/cljfx.clj`) walks up from the event target checking for `TextInputControl`, `ComboBoxBase`, `CheckBox` and `Spinner`:

```clojure
;; ✅ CORRECT — the guard prevents stealing focus from an interactive control
(.addEventFilter container MouseEvent/MOUSE_CLICKED
  (reify javafx.event.EventHandler
    (handle [_ event]
      (let [target (.getTarget ^MouseEvent event)]
        (when-not (ofx/inside-interactive-control? target)
          (.requestFocus container))))))

;; ❌ WRONG — unconditional requestFocus breaks ComboBox popups and TextField focus
(.addEventFilter container MouseEvent/MOUSE_CLICKED
  (reify javafx.event.EventHandler
    (handle [_ _]
      (.requestFocus container))))
```

The guard is equally required for a MOUSE_CLICKED handler that merely updates an atom, because a cljfx re-render during MOUSE_CLICKED can recreate nodes that were mid-interaction from MOUSE_PRESSED — destroying popup state or focus just as directly as a `.requestFocus` would.

The rule this obliges — every `addEventFilter` on `MOUSE_CLICKED` in a container with interactive children guards on the event target, without exception — is specified in [ADR-0042 §JavaFX Event Phases and the Interactive Control Guard](../ADRs/0042-UI-Specification-Format.md).

### 4.8 Nested TitledPane Event Handling

When TitledPanes are nested (e.g. instrument editors containing stave editors), `Node.lookup(selector)` returns ambiguous results — depth-first search may return the inner pane's `.title` instead of the outer's. This breaks MOUSE_PRESSED consumption, causes title clicks to toggle expand, arrow clicks to double-toggle (appearing dead), and style mirroring to target wrong nodes.

**Production code uses three helper functions** (in `cljfx.clj`):

| Function | Replaces | Purpose |
|---|---|---|
| `in-own-title?` | `.lookup pane ".title"` | Walks from node to find `.title` class, verifies first TitledPane ancestor is `pane` |
| `event-for-this-pane?` | N/A | Checks event target's first TitledPane ancestor is `pane` |
| `own-lookup` | `.lookup` | Uses `.lookupAll` + ancestry filter |

**Post-D&D MOUSE_CLICKED trap**: after a drag-and-drop gesture ends, JavaFX may synthesise a MOUSE_CLICKED event if press and release targets overlap. In nested TitledPane structures, this MOUSE_CLICKED bubbles from a child pane to the parent, triggering the parent's selection handler and destroying the selection set by the drag handler. Selection handlers in D&D containers therefore gate on `ofx/selection-click?`, which combines the interactive-control guard with `(.isStillSincePress event)` — `isStillSincePress` returns `false` after a drag gesture. **This bug is invisible in Robot-based tests**, because Robot suppresses MOUSE_CLICKED after D&D; use handler-level tests with a synthetic `MouseEvent(stillSincePress=false)` instead.

**Regression tests**: `cljfx_event_test.clj` — synthetic `Event.fireEvent()` through real filter chains on the core editor components, covering nested-pane event isolation (expand/collapse, selection passthrough, modifier passthrough, drag initiation, selection highlight). `event_wiring_test.clj` — the IL-specific scroll-pane DRAG_OVER/DROPPED dispatch (`:reorder-staves`/`:copy-staff` routing, `:on-staff-drag-detected` wiring, the reorder resolving through the shared drop-target scan, `:target-staff-id`/`:target-id-copy` for COPY, expanded/collapsed acceptance). `selection_test.clj` / `dnd_test.clj` — IL selection and D&D wiring. `robot_drag_test.clj` — Robot-based integration tests verifying the full D&D pipeline with production renderer, plus handler-level `isStillSincePress` tests.

The rules this obliges — never `.lookup` on a pane that may contain nested TitledPanes, gate D&D-container selection handlers on `selection-click?`, and carry `:fx/key` on children that reorder — are specified in [ADR-0042 §Nested TitledPanes](../ADRs/0042-UI-Specification-Format.md).

---

## 5. Event Architecture

If lifecycle defines how UI elements come into existence, the event architecture defines how the system moves.

Ooloi’s frontend does not rely on implicit callback chains or cascading component updates. It uses explicit event publication, invalidation signals, and pull-based refresh. The result is a system that can scale from a single local window to a distributed collaborative session without changing its structural guarantees.

### 5.1 Three Event Systems

There are three distinct event layers, each with a different responsibility.

**1. JavaFX input events.**
Mouse movement, key presses, window resize events — these originate in JavaFX. They are immediate, local, and imperative. They are converted into frontend intents as quickly as possible.

**2. Backend Event Router ([ADR‑0031](../ADRs/0031-Frontend-Event-Driven-Architecture.md)).**
Semantic mutations do not propagate through UI state. They are sent to the backend through the polymorphic API. The backend processes them and publishes structured events describing what became stale. These are not UI instructions; they are invalidation signals.

**3. Frontend Event Bus.**
The frontend event bus is a category-based pub/sub mechanism. All frontend coordination travels through it: window lifecycle requests and results, settings changes, app lifecycle signals, collaboration status, and backend invalidations. Application code publishes requests; the UI Manager subscribes, performs the work, and publishes results. No subsystem reaches sideways into another through direct function calls on the UI Manager — the bus is the interface. The declarative window pipeline handles all lifecycle management automatically — renderer registration, event bus subscriptions, atom watches, and cleanup on close. No window module subscribes to `:window-lifecycle` directly. Settings-driven reactivity — locale changes in particular — is mediated entirely by the UI Manager, which calls `tr/set-locale!` synchronously then posts `(fx/run-later! ...)` to `swap!` all registered renderer atoms. Windows that need to react to specific settings (like the IL window reacting to language filter changes) declare `:window/subscriptions` in their open event — the pipeline subscribes on open and unsubscribes on close.

The separation is deliberate. Input, semantic mutation, and UI reaction are not collapsed into one mechanism. Each layer speaks in its own vocabulary.

Note that these are three *systems*, not three stages of one pipeline. A key press does not flow
into the Event Router; it becomes an API call, and what the Router later delivers is the backend's
answer arriving by a different road.

```
  1. JavaFX Input Events          ── gestures, keys, resize
     vocabulary: user intent         handled on the JAT, converted to intent
            │
            │ becomes a polymorphic API call (never an event)
            ▼
        [ backend ]
            │
            │ …later, and independently: the backend says what went stale
            ▼
  2. Backend Event Router         ── receives the gRPC event stream
     vocabulary: VPD staleness       classifies, coalesces, hands on
            │
            ▼
  3. Frontend Event Bus           ── category pub/sub, in-process only
     vocabulary: categories          lifecycle, settings, collaboration,
                                     and the Router's category-routed events

     (the two window-refetch events skip the bus entirely — the Router
      dispatches them straight to the piece's window)
```

### 5.2 Invalidation-Based Synchronisation

A key principle is that events signal *staleness*, not structure. It is stated once, as an invariant, in [ADR-0022 §The Invalidation Invariant](../ADRs/0022-Lazy-Frontend-Backend-Architecture.md#the-invalidation-invariant) — including the prohibition that follows from it, which this section describes but does not itself impose: a cache may not fetch in response to an invalidation when nothing is displaying its data.

When something changes — a pitch is altered, a measure is inserted, layout recomputed — the backend does not send a pre-rendered UI delta. It emits an event that tells the frontend which VPD region (Vector Path Descriptor hierarchy) is now invalid.

The frontend reacts by pulling fresh authoritative data.

This pull-based model has several consequences:

* The frontend never trusts cached semantic structure beyond its validity scope.
* Multiple invalidations can be coalesced before repaint.
* Refetches are latest-wins: a consumer that refetches applies a result only if it is newer than the last applied, so a stale refetch landing out of order is dropped and the view settles on the freshest authoritative state.
* Collaboration becomes a transport concern, not an architectural fork.
* Determinism is preserved because rendering is always derived from authoritative state.

The pattern is simple but powerful:

1. Something changes.
2. An invalidation event is published.
3. The frontend marks affected regions stale.
4. Fresh data is fetched.
5. Rendering data is regenerated.

No component assumes it “knows” the final structure based on partial updates.

The backend side of this contract — where a change is detected and how it becomes an invalidation event — is specified in [ADR-0052: Change Detection and Event Generation](../ADRs/0052-Change-Detection-and-Event-Generation.md): detection at the single VPD write funnel, structural changes emitting `:piece-structure-changed`, and emission coalesced to one event per outermost transaction.

**Two kinds of change, two channels.** Not every change travels the same way, and the split is by *subject* rather than by size:

* **The containers of the music, and how they are configured** — which musicians a piece has, what they play, on how many staves, in which layouts, under what names, and the piece's settings. A change here emits `:piece-structure-changed` for that piece, and the piece window refetches the whole structural snapshot.
* **The music itself** — pitches, measures, voices, items. A change here emits no structure event at all. Its notification is deferred entirely to the invalidations that come out of the asynchronous formatting pipeline, which name the stale regions of the visual hierarchy — the mechanism §5.3 below traces.

That is the whole division. The structural channel answers *what the piece is*; the pipeline channel answers *what the music looks like*, and neither can express the other's changes. One write can legitimately drive both: a setting such as beam thickness or the default music font is part of the piece's configuration *and* changes how the music is drawn, so it travels down both channels — refreshing what the window says about the piece, and separately what the score looks like.

A note on vocabulary: "structural" covers more than containment — besides a piece's makeup it covers its configuration. Read it as *everything about a piece that is not the music*.

**A consumer is open for as long as it is on screen, not for as long as it is being drawn.** Ooloi has very few modal dialogs, almost nothing blocks, and the UI never freezes — so a view that is open is a *live* view rather than a snapshot taken when it opened, and an invalidation arriving while it is open is answered then and there. This holds for the smallest consumers as well as the largest: an open Edit menu is displaying its undo description, so a notification that arrives while the user is looking at it refetches under them and the item's text changes in place.

It is natural to read that as a collaboration concern, and the reading is too narrow. Asynchrony is what makes a view live, and collaboration is only the most obvious of its sources: a plugin finishing a large and complex Finale MusicXML import pushes undo entries while the user has the Edit menu open, with no second user anywhere.

### 5.3 Example Flow

Consider a concrete interaction: the user changes a pitch.

1. **User interaction.**
   A key press is captured by JavaFX and translated into a frontend command.

2. **Backend mutation.**
   The command is sent through the polymorphic API. The backend applies semantic rules: accidentals, key signature context, remembered alterations, layout consequences.

3. **Invalidation event.**
   The backend publishes an event describing which regions of the visual hierarchy are stale. This is the music channel of §5.2, not the structural one: a pitch change emits no `:piece-structure-changed`, because it alters no container and no setting.

4. **Frontend reaction.**
   The Rendering Data Manager marks corresponding paintlists invalid and schedules a fetch.

5. **Fetch and redraw.**
   Fresh paintlists are requested. The Pictures and tiles built from the old ones are dropped and rebuilt off the JAT, from authoritative data. The JAT installs the finished tiles on its next pulse.

```
  Key press ──▶ Command ──▶ Polymorphic API
                                  │
                    ┌─────────────▼──────────────┐
                    │   BACKEND (authority)       │
                    │   Semantic rules applied    │
                    │   (accidentals, key context,│
                    │    layout consequences)     │
                    └─────────────┬──────────────┘
                                  │ invalidation
                    ┌─────────────▼──────────────┐
                    │   FRONTEND                  │
                    │   RDM: mark stale           │
                    │     → fetch paintlists      │
                    │     → re-record Pictures    │
                    │     → rasterise tiles (GPU) │
                    │     → install tiles (JAT)   │
                    └────────────────────────────┘
```

At no point does the frontend attempt to predict engraving side effects. It performs heavy computation — caching, Picture recording, tile rasterisation, parallel batching — but the semantic decision has already been made upstream.

Because events are explicit and category-based, the same mechanism works when the mutation originates from another collaborator across the network. The frontend does not distinguish between local and remote invalidation. The transport layer changes; the architectural contract does not.

The event system therefore acts as connective tissue. It keeps subsystems decoupled, makes invalidation explicit, and allows rendering to remain a pure derivation of authoritative state.

### 5.4 Local and Global Changes: Option or Ctrl

Most of what stands on a page stands there in every system, so a gesture on the page often has to answer one question: does it change this system, or all of them? Wherever there is that choice, Ooloi has one answer ([ADR‑0061](../ADRs/0061-Local-and-Global-Changes-in-the-User-Interface.md)). **A change is local, made where the user makes it. With Option held on macOS, or Ctrl on Windows and Linux, it is global, made in every system of the layout.** A new gesture that could be meant either way follows this.

**What is intuitive comes first, and the rule gives way to it.** Where a gesture is plainly meant for the whole score, or plainly for one place, it does what is meant, and the key makes no difference. An editor reaches as far as what it edits: the brackets and braces set in a layout's editor, in the Piece Window, stand in every system. On the page too some things are global by nature, as an instrument's place, the margins and the page numbers are, and some are local, as a title is.

**Read the key where the gesture brings it:**

| The gesture | Where the key is read |
|---|---|
| A press and drag on the page | the `MouseEvent`: `.isAltDown` on macOS, `.isControlDown` elsewhere |
| An icon dropped from a palette | the `DragEvent`, which has no modifier keys. The source offers `TransferMode/COPY_OR_MOVE`, and `.getTransferMode` gives `COPY` while the key is held |
| Delete | the `KeyEvent`, as the `MouseEvent` |

It is the key that copies in the windows ([ADR‑0053](../ADRs/0053-Piece-Window-and-Piece-Preferences.md#move-and-copy)). It is not the shortcut key: `.isShortcutDown` is Cmd on macOS, and in a click it adds to a selection (`ui.core.input`).

**Read it at every event, not only at the press**, since the user can press or release it while dragging. Each update says the whole change, worked out from what stood before the drag, and never a step from the last one. Going from global to local then leaves the other systems as they were.

**Say how far the change reaches before it is made**, in the popup beside the pointer and in the menu's own words, through `tr` as every string is.

**Call the operation that is meant.** The backend has one that makes a change in the whole layout and one that makes it at one system, and knows nothing of keys.

---

## 6. The JAT Boundary

JavaFX has a simple rule: all UI object creation and mutation must happen on a single thread — the JavaFX Application Thread (JAT). **This applies to reads as well as writes.** On macOS, reading scene graph properties from a non-JAT thread is often tolerated; on Windows it reliably returns stale or nil data. Any code that traverses or inspects a live scene graph — including test code — must do so on the JAT.

Ooloi does not fight this rule. It makes it visible.

Rather than letting thread boundaries leak unpredictably into application code, the frontend architecture draws a clear line between pure computation and UI materialisation. Almost everything can happen off the JAT. The final step — touching JavaFX objects — happens in one controlled place.

### 6.1 The Sole Production Bridge: `fx/run-later!`

The primary bridge between background work and UI execution is `fx/run-later!`, a thin wrapper around `Platform/runLater`.

Its presence is intentional. When you see `fx/run-later!`, you know two things immediately:

1. Work is crossing into the UI thread.
2. Whatever happens inside must be fast and non-blocking.

There are no hidden crossings. No implicit UI mutations from worker pools. No accidental background writes into scene graphs. The bridge is explicit.

All public functions that must run on the JAT enforce this at runtime using `fx/assert-fx-thread!`. A call from a background thread throws an `AssertionError` immediately, making violations visible at the point of the call rather than at a later scene graph mutation.

This design has a psychological benefit as well as a technical one: it keeps developers aware of when they are touching real UI state. The JAT is not a background detail. It is a boundary with meaning.

### 6.2 What Never Runs on the JAT

The JAT is for materialisation and short-lived UI updates. It is not for computation.

Heavy work runs elsewhere:

* Backend communication (including gRPC calls in collaborative mode).
* Rendering data preparation, Picture recording, and tile rasterisation and readback.
* Cache management and invalidation bookkeeping.
* File I/O and persistence.
* Layout recalculation triggered by backend invalidation.

When invalidation events arrive (Section 5), the frontend may perform substantial parallel processing before redrawing. None of that blocks the JAT. Only the final step — installing finished tiles in the scene graph — crosses the boundary. §6.7 states the rules for the score viewport in full.

The effect is a UI that remains responsive even while large orchestral scores are being recomputed or streamed from a remote backend.

`SRV/*` — the polymorphic API over gRPC — enforces this directly: it is **hard-guarded** and throws immediately if invoked on the JavaFX Application Thread, directing the caller to dispatch on a background pool. So a backend call made from a JAT context — for example a window lifecycle hook, which runs on the JAT — fails loudly and at once rather than silently freezing the UI. The remedy is always the same: run the call on a background thread (the Claypoole pool), and if a result must touch the scene graph, return it to the JAT via `fx/run-later!`. This mirrors `fx/assert-fx-thread!` (§6.1), which throws when JAT-only work is attempted off the thread; together the two guards make the boundary visible from both sides.

A third kind of guard joins these, on a different axis: where the first two make the *boundary* visible, this one makes *failure* visible. Off-thread work carries a quiet hazard, in that a future whose body throws captures the exception and never re-throws it unless the result is awaited — and the UI never awaits it. The JavaFX thread has the same problem in a starker form: a `Platform.runLater` runnable has no caller at all. An uncaught failure on either would disappear without trace — no freeze and no crash, merely a window that silently fails to do what was asked.

The coverage therefore lives where work is *dispatched*, not where it is called, so that nothing at a call site has to remember to catch. Four mechanisms feed it. The shared thread pool recovers any uncaught exception from a completed task and hands it to a per-pool error handler. The UI Manager's scheduler — the notification auto-dismiss timers and the debounced window-geometry writes — is built by the same constructor and covered the same way; its one-shot tasks are quieter than a pool's if left bare, since the throwable is deposited in a future nothing dereferences and so reaches not even stderr. Every renderer is created with an explicit `:error-handler`, which is the only thing that can see a render failure — cljfx catches those internally and never lets them escape. And an uncaught-exception handler is attached to the JavaFX thread itself, for everything on that thread which never passes through a renderer at all: `fx/run-later!` bodies, event handlers, animation callbacks.

All four arrive at one function, so a failure looks the same to the user whichever thread it happened on. In the combined application it becomes an error notification and reaches the user instead of vanishing; a standalone backend, having no UI, keeps a handler that only logs — and has no JavaFX thread to cover in the first place.

Two properties of that path are load-bearing rather than incidental, and [ADR-0017](../ADRs/0017-System-Architecture.md) §Surfacing Unexpected Runtime Failures specifies both. **Nothing on the surfacing path may raise**, because a throw there destroys the very report it was carrying — and because a failure raised while *showing* a failure would be shown, and throw again. **What reaches the screen is bounded and what reaches the record is not**: a repeat is suppressed everywhere, a distinct failure beyond the limit only on screen.

The net is a backstop for the unexpected: a failure one can anticipate, such as an unreadable file, belongs caught at its source and surfaced as typed data the application presents deliberately, well before it could arrive here as a raw exception.

### 6.3 Threading Model in Practice

Putting the pieces together:

1. **User input** occurs on the JAT.
2. The intent is converted into a backend API call.
3. Backend work happens off the UI thread.
4. Invalidation events are published.
5. Rendering data is recomputed off the JAT: paintlists fetched, Pictures recorded on the pool, tiles rasterised on the GPU render thread.
6. `fx/run-later!` hands over the minimal UI update required — for the score, finished tiles to install.

This rhythm — compute off-thread, materialise on-thread — is steady throughout the system.

Because UI structure is described as data (Section 4), most frontend logic can execute without touching JavaFX at all. The JAT becomes a thin materialisation layer rather than a central execution engine.

The result is a frontend that feels immediate while remaining architecturally composed. Threading follows a consistent, system-wide pattern rather than being redefined by each subsystem. Once that pattern is understood, it fades into the background and simply supports the work.

### 6.4 Coordinating With the JAT

Production and tests wait on the JAT differently, and conflating the two is how a test utility ends up
holding a deadline over a user's decision.

| Mechanism | Where it belongs |
|---|---|
| `fx/run-later!` | **The production default.** Fire-and-forget; the only bridge onto the JAT. Use it from event-bus handlers, startup chains, and every off-thread callback that must touch a node. |
| `promise` + `(deref p timeout-ms nil)` | **The preferred way to wait**, in production and in tests alike. Waiting on an event-bus handler, a pool-thread callback, or a window lifecycle event is a promise delivered from the callback. When waiting on *a person* — a dialog the user must answer — the deref carries no timeout at all. |
| `util.frontend/run-on-fx-thread-sync!` | **Test synchronisation only.** Blocks the caller until the JAT work completes, returns its value, propagates its exceptions, and is JAT-safe (it calls directly when already on the JAT). Its ten-second deadlock timeout is what makes it a test tool: it exists to fail a suite rather than hang it. It lives in `util.frontend`, on the test classpath, so production cannot reach it. |
| `CountDownLatch` | **Never.** A legacy Java pattern with no remaining uses anywhere in Ooloi. To wait for N callbacks, count them down in an atom and deliver a promise at zero. |
| `Thread/sleep` | On the **test runner thread** only, never on the JAT — sleeping on the JAT freezes the very pulse the test is waiting for. Never as a stand-in for a wait: use `wait-for-state` / `wait-for-event` where an atom expresses the condition, `wait-until` where nothing does (a JavaFX property is still pollable). It stays only where the delay **is** the requirement — sampling an animation mid-flight, proving something did *not* happen, or waiting on an OS-level event the JVM never reports, such as a `Stage` being mapped by the window system or `Robot`'s injected input arriving. [INTEGRANT_COMPONENTS §11](INTEGRANT_COMPONENTS.md#11-deprecated-patterns) carries the full taxonomy. |

### 6.5 `with-thread-pool`: draining the pool, and where mocks belong

**A halted pool is not a quiesced pool.** `ig/halt-key!` on the thread pool calls `shutdown()`, which
returns immediately rather than after the workers finish. A test asserting on state that pool workers
mutate must wait for `awaitTermination` before reading. `with-thread-pool` does this for you — it
awaits termination on exit and **throws** if the pool will not quiesce, since work outliving the body
means the assertions ran against an unfinished gesture. A test that halts a combined system directly
must apply the same wait to the pool itself; `util.client/halt-app!` is that wait, and every such
test goes through it rather than hand-rolling the sequence.

Whether the *application* owes the same wait at quit is a separate question, and the answer is no —
see [6.6](#66-teardown-why-the-application-does-not-drain-the-pool).

**Consequently, install mocks OUTSIDE `with-thread-pool`, not inside it:**

```clojure
(with-redefs [SRV/atomic …]          ; correct — the drain happens while
  (with-thread-pool [pool]           ; the redefs are still in place
    …))
```

The inner nesting races: the redefs unwind when the body exits, and only then does the drain run. The
failure this prevents is silent rather than loud — a gesture submits its batch, the test's promise
resolves on that batch, the body exits and restores the real collaborator, and the pool thread then
calls it for real, throwing on a thread nothing asserts on while the suite reports green.

**One redef goes the other way, and knowing which is the point.** `with-thread-pool` also carries the
failure guard: it captures `log-error` around the whole expansion — body *and* drain — and fails the
test if anything was recorded. A fact that provokes a record on purpose declares it by rebinding
`log-error`, and that rebinding belongs **inside** the macro, where it nests within the guard's
capture and absorbs. Outside, the guard's capture would be innermost, would take the record the fact
means to observe, and would fire. The two rules do not conflict: a collaborator mock must outlive the
drain because nothing else watches it, whereas the guard *is* what watches the drain. See
[INTEGRANT_COMPONENTS §9 "The failure guard"](INTEGRANT_COMPONENTS.md).

**`{:drain? false}` is the escape hatch, and it is rarely right.** Use it only where a *working* pool
is the test's subject: the event-bus latency facts saturate every thread with sleeping handlers and
assert that `publish!` returns anyway, so draining would make each test wait out the very sleep it
exists to prove nobody waits for. Everywhere else, a pool that will not quiesce is a leak, not a
slow test.

### 6.6 Teardown: Why the Application Does Not Drain the Pool

The wait §6.5 demands of tests looks, at first reading, like an obligation production is shirking — and the obvious remedy is a pool-wide drain in front of `ig/halt!` when the application quits. That remedy is wrong.

**A test and a quit end differently.** A test halts *abruptly*, from outside, at whatever instant its body happens to finish: startup work may still be in flight, and nothing has been given the chance to conclude. That is precisely what `util.client/halt-app!`'s wait is for. A quit does not end that way. It runs the save pass first, resolving and closing each piece window in turn, and every subsystem that starts asynchronous work is responsible for waiting on its own. A piece window's close waits for that window's own refetches *within* the close rather than ahead of it: releasing its hold on the piece refuses further fetches, drains those already running, and only then revokes the subscription that releasing the piece depends on ([ADR-0031](../ADRs/0031-Frontend-Event-Driven-Architecture.md) §The piece hold).

Those releases run on the pool, and the pass does not join them window by window — it is already sequential, so that would serialise every drain behind it for nothing. The **halt** is what must not overtake them: Integrant removes the gRPC client well before the pool, so a fetch still running when the halt begins loses its client and records a failure, and quitting must produce no failure record in any deployment shape ([ADR-0036](../ADRs/0036-Collaborative-Sessions-and-Hybrid-Transport.md) §Shutdown). So the quit waits once, between the pass and the halt, until no piece is held. That is not the pool-wide drain this section rejects — it names the obligation it waits for and the teardown that would invalidate it, which a pool wait cannot.

The rule this rests on — that where in-flight work must survive teardown, the wait belongs with whoever started it, and that a cross-cutting drain is a weaker thing wearing the same clothes — is specified in [ADR-0028 §Teardown](../ADRs/0028-Hierarchical-Rendering-Pipeline.md), together with the reasons a shared-resource wait cannot substitute for the per-owner waits it would replace.

### 6.7 Rendering and the JAT: Rules for the Score Viewport

The score viewport is where the JAT boundary is under the most pressure, because it is where the most work happens. Three requirements govern it, specified in [ADR-0038](../ADRs/0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md) §Governing Requirements: the GUI never freezes or stutters (R1); score content scrolls at an even 30 fps (R2); and JavaFX UI may overlap the score freely (R3). What follows is what they mean for anyone writing frontend code near the score.

**The JAT does four things per pulse, and nothing else.** It moves the tile `Group` by one translate, applying the current scroll position. It installs tiles that have finished. It shows a low-resolution tile or a placeholder wherever a tile is not ready. And it handles input, forwarding intent — scroll, zoom, selection — to the tile scheduler. Its work per pulse is bounded by the number of visible tiles.

**Nothing that renders runs on the JAT.** It never records a Skija Picture, never rasterises, never reads pixels back from the GPU, never touches a GPU context, never waits on another thread, a network call or a lock, and never does work proportional to the size of the score. Pictures are recorded on the shared Claypoole pool; tiles are rasterised and read back on a dedicated GPU render thread, which owns its GPU context because a context may be used from only one thread at a time; finished tiles reach the JAT through a single `fx/run-later!`.

**The score is not a ScrollPane.** A `ScrollPane` would route every scroll change through layout on the JAT and imply a content node hundreds of pages tall. The viewport is a fixed-size region holding the tile `Group`, with scrollbars bound to a logical scroll position the viewport holds; the scrollbars and the `AnimationTimer` that applies the scroll drive the same position.

**cljfx owns the container, never the tiles.** The tile `Group` carries no CSS classes and no managed layout, and the cljfx renderer never diffs it. Tile nodes come from a fixed pool and are recycled; nothing creates or destroys them while scrolling. Code that reaches into the tile `Group` through a spec is a mistake, whatever it is trying to do.

**A tile is shown only if what it was drawn from is still current.** Each tile records the paintlists it was built from, and the JAT installs it only if each is still, by `identical?`, the one the Rendering Data Manager holds. Paintlists are immutable values, so the value is its own version and no counter exists. A tile already on screen stays there until its replacement is installed.

**Overlapping UI goes above the tile Group.** Palettes, rulers, in-window notifications and drag feedback are ordinary JavaFX nodes placed above the tiles in the scene graph, and JavaFX composites them over the score (R3). They consume their own input before it reaches the score. Placeholders and regions without a paintlist are inert: a click there selects nothing.

**Small notation previews** — an engraving parameter in a settings window, a font in the font chooser — use the same drawing code as the score on a Skija CPU raster surface, render on a worker thread, and arrive by `fx/run-later!` as a JavaFX `Image`. They need no GPU context, so they work even where GPU initialisation has failed (ADR-0038 §Small Notation Previews).

---

## 7. Rendering Pipeline

Rendering is where Ooloi’s frontend does some of its heaviest work.

The backend decides what the score *is*. The frontend decides how to turn that decision into pixels — efficiently, incrementally, and at scale.

The rendering pipeline is therefore not decorative. It is a disciplined transformation layer that converts authoritative structural descriptions into tiles rasterised on the GPU.

### 7.1 Backend Paintlist Authority

The backend produces **paintlists** — structured, hierarchical drawing instructions derived from semantic state ([ADR‑0038](../ADRs/0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)).

A paintlist is not a bitmap and not a UI fragment. It is a deterministic description of what must be drawn:

* Glyph placements
* Stave lines
* Beams and slurs
* Accidental symbols
* Layout-derived spacing
* Structural groupings

These paintlists are authoritative. They represent the backend’s engraving decisions.

The frontend does not reinterpret them. It does not reflow spacing. It does not “fix” layout heuristically. It consumes them.

This separation is crucial: engraving logic lives in one place only.

### 7.2 The Rendering Data Manager

Between paintlists and the screen sits the **Rendering Data Manager (RDM)**.

The RDM has one responsibility: hold the backend's paintlists and know which of them are current.

It:

* Stores paintlists by VPD, at the page, system, stave and measure levels.
* Tracks which VPD regions are valid or stale.
* Is a pure data cache: its atoms are updated off the JAT, and nothing about it requires the JAT.

It holds no Pictures and no tiles. Those belong to the rendering layer, which derives them from the RDM's paintlists.

When invalidation events arrive (Section 5), nothing is redrawn at once. The affected regions are marked stale, and what needs to be fetched or rebuilt is decided by viewport priority.

This is where parallelism becomes practical. Large orchestral scores can be split into regions. Only what is visible — or about to become visible — is prioritised. Work is batched and scheduled off the JAT.

The RDM is semantically humble: everything it holds comes from backend authority.

### 7.3 Three-Level Cache

Rendering uses three distinct cache layers ([ADR-0038](../ADRs/0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md) §Three-Level Cache Architecture):

1. **Paintlists (authoritative input)**
   Cached in the Rendering Data Manager as structured drawing instructions received from the backend.

2. **Pictures (derived)**
   Skija Pictures recorded from paintlists, one per system or measure. A Picture is a recording of canvas calls: replaying it re-issues the drawing, which is far cheaper than re-walking a paintlist, but it is not pixels.

3. **Tiles (derived)**
   Fixed-size squares of the page, rasterised on the GPU from the Pictures that intersect them and composited by JavaFX. These are the pixels.

The distinction matters.

Paintlists represent engraving decisions. Pictures and tiles represent performance optimisations.

If tiles are discarded, they can be rasterised again from Pictures; if Pictures are discarded, they can be recorded again from paintlists. If paintlists are invalidated, they are refetched from the backend. At no point does the frontend invent structural data.

This layered caching enables:

* Fast scrolling: tiles already on screen are composited, not redrawn
* Zoom-level independence: a zoom change needs new tiles, not new Pictures or new paintlists
* Incremental redraw: only tiles newly exposed or invalidated are rasterised
* Memory for the derived layers proportional to the viewport, not the score

The frontend may hold large caches, but every layer below the paintlists is derived and therefore disposable.

```
           Rendering Data Manager
  ┌─────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌──────────┐
  │         │   │ Paintlists  │   │  Pictures   │   │    Tiles    │   │          │
  │ Backend │──▶│  (level 1)  │──▶│  (level 2)  │──▶│  (level 3)  │──▶│ Viewport │
  │         │   │             │   │             │   │             │   │          │
  └─────────┘   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘   └──────────┘
                       │                 │                 │
                  authoritative      derived,          derived,
                  refetch from       disposable,       disposable,
                  backend if         re-record         re-rasterise
                  invalidated        from level 1      from level 2
```

### 7.4 The Litmus Test

A simple test governs the rendering pipeline:

> If all frontend rendering state is discarded and rebuilt from backend state, the visible result must be identical.

This is not theoretical. It is a practical invariant.

Because paintlists are authoritative and Pictures and tiles are derived, the frontend can:

* Drop Pictures and tiles aggressively under memory pressure.
* Switch transport modes (local ↔ remote) without reinterpretation.
* Reconstruct state after collaboration merges.

Determinism is preserved because rendering is always a pure transformation of authoritative data.

The rendering pipeline therefore embodies the frontend’s role precisely:

* It is powerful.
* It is parallel.
* It is performance-critical.
* And it never becomes the source of musical truth.

---

## 8. Fetch Coordination and Viewport Logic

Rendering and invalidation describe *what* must be redrawn. Fetch coordination and viewport logic decide *when* and *how much* of the score is actually brought into memory and prepared for display.

Large orchestral scores are not small documents. A full piece may contain thousands of measures, multiple staves per system, and deep structural hierarchies. Treating the score as a single monolithic drawable surface would quickly exhaust memory and destroy responsiveness.

Ooloi instead treats the score as a structured, navigable space.

### 8.1 VPD Hierarchy as Address Space

The Vector Path Descriptor (VPD) hierarchy functions as an address system for rendering regions.

A VPD does not merely identify an object; it locates a region within the musical structure. Systems, measures, staves, voices, and graphical groupings all live within this hierarchical coordinate system.

When the backend publishes an invalidation event (Section 5), it does so in terms of VPD regions. The frontend does not receive a pixel rectangle to repaint. It receives a structural address that describes which musical region has changed.

This allows fetch coordination to remain semantic rather than geometric.

* A single note change invalidates the smallest containing region.
* A layout recomputation may invalidate entire systems.
* A global change (e.g. key signature) may invalidate large swathes.

Because invalidation is structural, the frontend can reason about scope precisely.

### 8.2 Lazy Fetch and Priority

The frontend does not eagerly fetch every invalid region.

Instead, it maintains a prioritised queue driven by viewport relevance:

1. Regions currently visible on screen.
2. Regions just outside the viewport (anticipatory fetch).
3. Distant regions (background priority).

When the user scrolls, zooms, or jumps to another location, priority shifts accordingly.

Fetching also runs coarse to fine. For a region entering view, the dimensions of its pages and systems are requested before their contents: backend calls return them without anything inside, they are small and fast, and they are cached locally. So even a fling gives every page it passes its final shape almost at once. The viewport never waits for any of this: a region shows a placeholder in the same pulse it scrolls into view, takes its systems' real rectangles when the dimensions arrive, and is replaced in place by real content when that is ready ([ADR-0038](../ADRs/0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md) §Progressive Refinement). Because placeholders use real dimensions, nothing on the page moves when content lands.

This design ensures that:

* Visible content is always prepared first.
* Scrolling remains smooth.
* Memory consumption remains proportional to what the user can actually see.

The backend may be capable of describing the entire score at once. The frontend chooses not to materialise it all simultaneously.

### 8.3 Viewport-Proportional Memory

The derived caches scale with the viewport, not with total score size. Paintlists scale with what has been viewed.

This principle has practical consequences:

* Pictures and tiles for off-screen regions can be evicted.
* Paintlists are not evicted for memory pressure. They accumulate as the user moves through the score, up to the whole piece, and stay valid until an invalidation names them. They go when the user closes the piece or layout that holds them.
* Distant regions are fetched at low priority, or only when the user navigates there.

Because Pictures and tiles are derived (Section 7), evicting them is safe: the frontend can always rebuild them from the paintlists it holds, and refetch paintlists from backend authority.

The combination of VPD-based addressing and viewport-driven prioritisation means that even extremely large scores behave like local, bounded scenes.

### 8.4 Scroll, Zoom, and Recomposition

Viewport changes — scroll position, zoom level, window resize — do not mutate semantic structure. They change perspective.

The frontend reacts by:

* Determining which VPD regions are newly visible.
* Scheduling fetches for missing paintlists.
* Rasterising tiles at the appropriate scale.

Zoom independence is particularly important. A Picture is a recording of drawing and has no resolution of its own, so a zoom change needs new tiles but neither new Pictures nor new paintlists, and certainly no semantic recomputation in the backend. Until sharp tiles at the new scale are ready, a low-resolution tile level is shown scaled. The two concerns remain separate.

This reinforces a recurring architectural theme:

* Semantic change originates in the backend.
* Perspective change originates in the frontend.
* Rendering bridges the two without collapsing them.

### 8.5 Collaboration Context

In collaborative mode ([ADR‑0036](../ADRs/0036-Collaborative-Sessions-and-Hybrid-Transport.md)), fetch coordination behaves the same way. Invalidation events may originate from remote mutations, but they still arrive as structural VPD addresses.

The frontend does not care whether a region became stale because of a local edit or a collaborator’s action. It marks it stale, reprioritises if necessary, and fetches authoritative data.

Transport switching therefore does not require a second fetch model. The same coordination logic applies whether the backend is in-process or remote.

The result is a frontend that scales in three dimensions simultaneously:

* Large documents.
* High zoom levels.
* Distributed collaboration.

Fetch coordination and viewport logic make that scaling predictable rather than accidental.

---

## 9. Localisation Architecture

Localisation is part of the frontend's structural discipline.

The rule is simple and strict: **no hardcoded user-facing strings**. Every visible string is represented by a translation key and resolved through the localisation subsystem ([ADR‑0039](../ADRs/0039-Localisation-Architecture.md)).

This is not primarily about translating the UI later. It is about keeping the UI describable, verifiable, and composable — especially once plugins and generated UI (such as the Settings window) enter the picture.

This section covers the developer's side: how a string becomes a key and how a key becomes text. The translator's side — the catalogues themselves, where they live on disk, plural forms per language, musical vocabulary, and the conventions governing a translated string interpolated into another — is the [Translator's Guide](TRANSLATORS_GUIDE.md), which assumes no programming and is worth reading before adding a user-facing string, if only to see what a translator will be handed.

### 9.1 Translation API: `tr` and `tr-declare`

The translation function is `tr`. It takes a keyword and returns the current-locale string.

Some keys are referenced indirectly (inside specs, command descriptors, notification specs, settings metadata). To keep build-time verification strict even when static analysis cannot see a direct `tr` call, the frontend uses `tr-declare`.

`tr-declare` is intentionally a no-op at runtime. Its role is to make the set of expected keys explicit to the verification tooling.

There is another important advantage: `tr-declare` allows the developer to provide the canonical UK English string directly alongside the code. Static analysis of `(tr ...)` call sites cannot recover the intended source-language text; it can only detect the key. By declaring keys with their real strings, the authoritative wording stays close to the implementation.

Even though the localisation pipeline can generate TODO entries in `.po` files automatically, keeping the intended English text next to the code has practical benefits:

* The developer sees the real wording immediately.
* Review and refactoring remain contextual rather than file-driven.
* The `.po` file is not the only place where meaning lives.

For this reason, it is increasingly good practice to declare keys explicitly even when they are also referenced directly through `tr`. The build tooling will handle undeclared keys, but disciplined declaration keeps language and intent structurally aligned with the code.

```clojure
(tr-declare
  {:button.ok           "OK"
   :button.cancel       "Cancel"
   :dialog.confirm.title "Confirm"})
```

### 9.2 Where Keys Appear

Localisation keys show up in several places that matter architecturally.

**Window titles.**
Window specs carry `:window/title-key`. The window subsystem resolves it through `tr` when building the JavaFX stage.

**Window titles and button labels.**
Windows follow the same principle: the window subsystem resolves `:window/title-key` for the title, and button helpers resolve OK/Cancel keys consistently (with declared defaults).

**Notifications and status UI.**
Notifications accept either raw text or a `:text-key`. When a key is provided, it is resolved through `tr` and combined with any dynamic details.

**Generated UI (Settings window).**
The Settings window is derived from the settings registry ([ADR‑0043](../ADRs/0043-Frontend-Settings.md)). That registry carries localisation keys for category names, setting descriptions, and choice labels. Because the UI is generated, key discipline is what prevents "surprise English" from leaking into the application.

The essential idea is that every string has a stable identity, whether translated immediately or not.

### 9.3 Runtime Initialisation

Localisation is initialised during frontend startup by the UI Manager.

In broad strokes:

* locales are initialised,
* a locale is selected (typically based on OS locale),
* translation resources are loaded and cached.

Because this happens before windows are shown, window titles and early startup UI (including the splash label and menu items) can be resolved through the same mechanism from the first frame.

### 9.4 GNU gettext and the `.po` Ecosystem

Ooloi uses the GNU gettext model and standard `.po` files for translations.

This is not an invention. It is a mature, widely adopted standard with decades of tooling behind it. Translators are already familiar with it. Established tools such as Poedit, Weblate, Transifex, Crowdin, Lokalise, POEditor, and OmegaT all understand `.po` files natively.

That choice has architectural implications.

* Translation files are plain text and diff‑friendly.
* The workflow is compatible with existing translator pipelines.
* No proprietary format or custom editor is required.
* Plugins can ship their own `.po` resources using the same mechanism.

Because `.po` is an externalised, standard format, localisation remains a first‑class concern without becoming a custom subsystem that Ooloi must maintain indefinitely.

### 9.5 Build-Time Verification

[ADR‑0039](../ADRs/0039-Localisation-Architecture.md) defines the verification model.

At build time, the tooling checks that:

* every referenced key exists in the translation files,
* no keys are misspelled or orphaned,
* declared keys (`tr-declare`) match what the UI expects.

This is what makes the "no hardcoded strings" invariant enforceable.

Localisation is therefore not a convention maintained by habit. It is a property upheld by tooling.

### 9.6 Default Language and Locale Model

Ooloi's source language is **UK English**. The strings provided in `tr-declare` are written in UK English and form the canonical wording of the application.

This has a structural consequence: American English is treated as a translation, just like German, French, or Swedish. There is no special case for US spelling or phrasing. If the locale is `en_US`, it resolves through the same `.po` mechanism as any other locale.

This keeps the model conceptually clean:

* There is one authoritative source language in the codebase.
* All other language variants — including American English — are translations.
* Locale switching never changes architectural behaviour; it only changes resolved strings.

Because the canonical wording lives alongside the code (via `tr-declare`), the source language remains visible during development rather than being buried in translation files.

That authority stops at the strings. Record names, API function names and keywords follow the vocabulary of the formats Ooloi interoperates with, which is why the catalogues say *stave* while the model record is `Staff`. [ADR-0039 §Source Language Scope](../ADRs/0039-Localisation-Architecture.md#source-language-scope-strings-not-identifiers) carries the boundary and the reasoning.

### 9.7 Practical Guidance

A few habits make localisation frictionless:

* Introduce keys early, even for temporary UI.
* Use `tr-declare` for keys that are only referenced indirectly.
* Prefer key-based UI specs (`:window/title-key`, dialog button keys, notification keys) rather than embedding literals.

Once you work this way for a little while, it becomes natural. The benefit is that UI composition remains clean, build verification remains strict, and the system can generate UI without accidentally hardcoding language.

### 9.8 Locale Reactivity and the Renderer Boundary

When the locale changes, `tr` immediately returns strings from the new catalog. The UI does not update itself automatically — something must drive every surface already on screen to re-resolve its strings.

The UI Manager is that something. Its `:app-settings` subscription switches the active catalog, then refreshes the menus and makes a single pass over the window registry, re-resolving each window's title, re-rendering its content, and re-fitting it when its size is content-driven. [ADR-0039 §Runtime Loading and Caching](../ADRs/0039-Localisation-Architecture.md) specifies that cascade in full; what follows is what it means for the code you write.

The mechanism that carries it is the renderer. `(swap! *state identity)` changes nothing in the atom — it makes the renderer re-evaluate the spec function with the same state. The spec calls `tr` for every visible string; those calls now return the new locale's text, and cljfx patches only what changed. Everything below follows from that one fact.

**What a locale change deliberately leaves alone.** Each of these looks like an omission and is not:

- **A window titled from data** — a piece window showing a piece's name. The name is user data, set verbatim, and the registry entry's `:title-key` is cleared, so the title step skips it: "Sonata" stays "Sonata" in every locale. Only the "Untitled" fallback is a UI string, and that one is re-resolved.
- **A window built by one-time materialisation** — the confirmation dialog and the splash screen, per the boundary rule below. Neither has a renderer to re-evaluate, and neither wants one.
- **A window with no translated text at all** — the collaboration palette is a chrome-less indicator carrying no `tr` call, and it too is materialised once.
- **Notifications** — the text is computed at the moment of the event, so no key survives to re-resolve, and a notification is transient.
- **The macOS application menu's own name** — the product name, which is not translated.

**The renderer spec is the locale-reactivity boundary.** Only content the renderer re-evaluates on `swap!` gets updated. Content built by one-time `cljfx/create-component` + `cljfx/instance` at window creation time — without `cljfx/mount-renderer` watching it — is constructed once and never revisited. This is the correct choice for truly static content (confirmation dialogs, the splash screen, the collaboration palette). For any window with locale-sensitive strings, all visible content must be returned by the spec function that the renderer's `:middleware` evaluates. Button labels, section headings, and field prompts built outside the renderer spec will silently display the locale active at window-open time and will not respond to locale changes.

**The `:locale` cache-buster for nested custom components.** The `swap! *state identity` cascade re-evaluates the top-level spec function, but cljfx's delta computation skips re-invoking nested custom component functions when their props are identical between renders. A component receiving only keyword props (e.g. `{:fx/type ooloi-transposition-controls :tokens [:up :major :second]}`) will not be re-invoked on locale change — cljfx sees identical props and reuses the old output.

The solution is to pass `@tr/current-locale` as a `:locale` prop through the formatter chain. When the locale changes, cljfx sees a different `:locale` value, re-invokes the component function, and the `tr` calls inside produce updated strings. Each component `dissoc`s `:locale` from its output and passes it to child custom components that also call `tr`. See the component table in Section 4.4 for which components accept `:locale`.

**Choosing `:text-key` + `:locale` vs `:raw-text` — a two-way decision driven by what the string *is*:** either it is a **static translation key**, passed as `:text-key` and resolved inside the formatter, with `:locale @tr/current-locale` as the cache-buster; or it is **not a key at all** and is passed as `:raw-text` — user data such as a piece name or filename, a runtime value such as a `host:port`, or a message already composed with parameters (`(tr :k {:n n})`, a notification, a confirmation). `:locale` re-resolves a *static keyword key* and can do nothing to an already-composed string, so `:raw-text` is structurally required rather than vestigial.

A call site that resolves a static key itself — `:raw-text (tr :some.key)` — does work, because a re-render recomputes the string. But it spells a keyed label in the idiom reserved for non-keys, and Ooloi carries none: prefer the key.

**Why the cache-buster is needed at all, stated once.** A spec function that writes `:text-key :some.key` hands an *unchanged keyword* to a formatter that resolves it internally. If the formatter's other props are unchanged too — and on a pure locale change they are — cljfx skips re-invoking it, and the label keeps the previous language. `:locale` is the prop that differs, and so the thing that makes the re-invocation happen. Whether a given call site is currently affected depends on its *other* props, which is why the rule cannot be "add it where it is needed": a handler written as a map is equal between renders and the label goes stale, while the same handler written as an inline closure is a fresh object each render and the label survives by accident. The rule is therefore unconditional.

**Two guards make it unavoidable.** Every formatter that resolves a caller-supplied `:text-key` through cljfx diffing — `ooloi-button`, `ooloi-label`, `ooloi-checkbox`, `ooloi-vscroll-pane` — asserts both halves:

- **`:text-key` without `:locale` throws.** A stale label waiting for a language change, and invisible to inspection: the formatter yields a finished string either way, so neither a spec nor a rendered node reveals it.
- **`:raw-text` with `:locale` throws.** A contradiction rather than a redundancy — the string is already resolved, and the call site has misread which arm it is in.

The menu formatters and `ooloi-notification` are outside this: menus are refreshed by `refresh-dynamic-items!`, a notification is materialised once, and nothing re-invokes either on a changed prop.

**What this settles.** Every user-visible string in Ooloi follows a locale change, and the formatters refuse the spelling that would not. A developer adding a surface does not have to reason about whether their labels will keep up — they will, or the code will not run. What remains a matter of judgement is only the two-way decision above: name the key, or hand over a finished string.

---

## 10. Settings System

Application settings in Ooloi are not an afterthought and not a collection of ad-hoc preference reads scattered across the UI. They form two independent systems serving different scopes:

* **Frontend app settings** — global application preferences (theme, UI language, editor preferences). Declared on the frontend with `def-app-setting`, stored in an EDN file, accessed directly through an in-process atom API. Described in full below.
* **Piece settings** — configuration that travels with piece data (beam thickness, stave spacing, accidental behaviour). Declared with `defsetting` in *shared* code, so the declarations — default, validator, category — are on both projects' classpaths; their **values** are stored in STM-managed piece state. The frontend reads and writes those values exclusively through the polymorphic API over gRPC, via `SRV/` calls, never by touching piece data directly. What a setting *is* is shared knowledge; what a piece has it *set to* belongs to the backend.

These two systems are architecturally independent. Piece settings concern musical semantics and belong to the backend. Frontend app settings concern application behaviour and belong to the frontend. Mixing the two would compromise the backend-authoritative invariant (Section 13.1).

The remainder of this section covers frontend app settings, governed by [ADR‑0043](../ADRs/0043-Frontend-Settings.md). The central idea: settings are declared once, validated centrally, stored consistently, and exposed through a uniform API. UI surfaces for editing those settings are derived from that declaration rather than hand-crafted repeatedly. Piece settings are edited through the same generated form, in the Piece Preferences window that closes §10.2.

### 10.1 `def-app-setting`

Settings are defined declaratively using `def-app-setting`.

A setting definition includes:

* A key (e.g. `:ui/theme`).
* A default value.
* Validation rules.
* Optional metadata (category, description key, choice map, etc.).

This does several important things at once.

First, defaults are structural, not implicit. The system always knows what the baseline configuration is, even before any persisted user configuration is loaded.

Second, validation is explicit. A setting can define strict validation (reject invalid values), permissive modes, or transformation logic. Invalid state is not allowed to drift silently into the application.

Third, all settings are registered in a central registry. This registry is what allows automatic Settings window generation (see below), uniform persistence, and event publication when settings change.

The frontend reads settings through a small API (`get-app-setting`, etc.) rather than directly touching storage. Mutation flows through a controlled path so that validation and event publication happen consistently.

### 10.2 Automatic Settings Window

Because settings are declared structurally, the Settings window does not need to be manually assembled field by field.

Instead:

* Settings are grouped by category.
* Categories map to tabs in the window.
* Choice maps become ComboBoxes.
* Boolean settings become checkboxes.
* Text and validated settings become TextFields.

The settings window (`app_settings_window.clj`) follows the content builder pattern ([ADR‑0042](../ADRs/0042-UI-Specification-Format.md)). `show-app-settings!` publishes the open request and the UI Manager's pipeline manages the lifecycle; because the window is registered under a fixed `:window/id`, opening it twice brings the existing instance to the front rather than creating a second. The form itself is not described in that namespace: it is three shared components in `ooloi.frontend.ui.core.cljfx` (§4.4). `ooloi-setting-tabs` is the tabbed surface, one tab per category — for an application setting, the namespace of its key — each tab holding a ScrollPane of rows. `ooloi-setting-row` is one row, an openable tile built on `ooloi-openable-pane`, whose control derives from the setting's declaration: a `:choices` entry becomes a ComboBox, a checkbox hint a CheckBox, and a text setting a TextField that commits on Enter or focus loss, put to the setting's validator first. Each row has a per-field reset button, shown when the value differs from its default. `ooloi-setting-button-bar` is the bar beneath, whose Reset All Defaults resets every setting in the tab being shown after confirmation, and whose OK button closes the window. None of the three writes anything: each dispatches an event, and the window's own handler decides what that event means.

Each setting tile renders the translated description as a Label with `:wrap-text true` and `:max-width 480.0`. Long descriptions — a sentence or two — break to multiple lines instead of stretching the row beyond the scroll-pane viewport, and the cap keeps the tile column visually consistent even when the user resizes the window wide. In choice tiles the description Label also takes `:h-box/hgrow :always` so it claims horizontal space ahead of the control block on the right (no spacer needed); in text rows the surrounding VBox already provides the width constraint. New settings must keep this pattern — a Label without `:wrap-text` widens the row to its single-line preferred width and defeats the scroll-pane's `:fit-to-width true` constraint, surprising the user with horizontal scroll or a stretched window.

The result is a window that is consistent by construction:

* Every visible string is a localisation key (Section 9).
* Validation logic lives with the setting definition.
* New settings appear automatically when declared.

There is no duplication between "settings storage" and "settings UI." The window is a projection of the registry.

**The same form, for a piece.** Each piece window's *Piece Settings…* button opens that piece's **Piece Preferences** window, which mounts the same rows and the same tabbed surface over the piece's own settings ([ADR-0053](../ADRs/0053-Piece-Window-and-Piece-Preferences.md) §6) — so the two settings surfaces are one implementation and cannot drift apart in appearance. What differs is where the values live. Which settings exist, their categories and order, labels, controls and validators come from the `defsetting` registry, which is shared code and therefore already on the frontend's classpath, so nothing about the declarations is fetched. A piece setting declares its category explicitly rather than in a key namespace, since its name generates the accessors clients call over gRPC. The values arrive in the piece's structural projection, which the window watches on the piece window's state rather than fetching or subscribing; a commit is one `SRV/` call on the piece's `[]` VPD, composed as a batch only where some of the piece's derived names depend on the setting. The window has no button bar: its only reset is per field, so there is no Reset All for an OK button to follow, and every change takes effect as it is made. It is a piece-owned window (§3.6) — one per piece, closing with its piece and reopening with it — while how it is arranged, which tiles are open and which tab is showing, is remembered once for every Preferences window rather than per piece (§3.5).

### 10.3 Validation Feedback

Validation feedback has one form, and every editor field in the application takes it. A field refuses a commit it cannot accept: it is restored to what it held before the edit; the control plays the rejection signal, its face and border fading to the danger tokens over 300 ms and back over ten seconds; and an error notification carrying a ten-second timeout says what was wrong. Focus is not interfered with, because the field holds a valid value again and Ooloi never boxes you in.

A dialog is not an exception. The Connect dialog's host and port behave exactly as an instrument's name does — the refused value goes back, the control says so, the notification says why — and nothing is disabled while the user works. A second set of rules for one window would be a second interface to learn, and disabling the way out of a dialog is the boxing-in the interface refuses.

Validation therefore runs at the commit rather than at the keystroke, which is also the only moment at which the question has an answer. A value under construction is not a value: an email address is invalid at every keystroke but the last, and a port is not a port until its digits are all there — a field that judged each keystroke could not be typed into. `:error?` marks the one invalidity this does not reach: a control displaying a value it did not produce, such as a setting read from a file written by another build.

It is driven by a uniform validation closure: `(fn [value] → nil | failure)`, where a failure is **data rather than a message** — a map naming a `:failure` type and carrying what that type needs to be described. The closure wraps whatever validation backend applies — the app settings registry, the piece settings registry, or a `clojure.spec` check on a domain field, such as an instrument's number or the pitch pair one half of a range would complete. What the spec backend is handed is always a value and never an entity built in order to be validated, because an editor is mounted over the structural projection as readily as over records. The form field formatter calls it without knowing what is behind it, so a window gets the restore and the rejection signal by passing `:validate`, and the sentence by passing `:on-reject` beside it ([ADR-0042](../ADRs/0042-UI-Specification-Format.md) §Editor Field Commits).

Turning a failure into a sentence happens once, at the point of display, through a single mapping from failure type to `tr` key — the same shape ADR-0051 uses for open and save failures. Three consequences follow: the humanisation table serves all three backends instead of one closure composing prose while the others do it their own way; the closure is independent of the locale, so a message is never composed at validation time and shown after a language change; and a failure is comparable, so a test asserts `{:failure :must-be-one-of}` rather than matching a sentence that someone may later improve.

For spec-validated domain records, the closure extracts structured failure data from `s/explain-data` and humanises it via a translatable predicate lookup table (e.g. `pos-int?` → "Must be a positive integer"). The table grows incrementally; unknown predicates fall back to `(str pred)`.

This architecture is specified in [ADR-0043 § Validation Feedback Architecture](../ADRs/0043-Frontend-Settings.md#validation-feedback-architecture).

### 10.4 Settings Events and Live Updates

When a setting changes, the system publishes an event through the frontend event bus (Section 5).

This allows subsystems to react declaratively.

For example:

* Changing `:ui/theme` triggers a theme reapplication across all windows.
* Notification positioning can be recalculated.
* Rendering parameters can be adjusted.

The UI Manager already exposes operations such as `apply-theme-to-all!` and `refresh-menu-text!`. These are invoked in response to structured events rather than direct cross-component calls.

This reinforces the broader architectural pattern:

* State change is explicit.
* Effects are triggered via event subscription.
* No subsystem reaches sideways to mutate another's internals.

### 10.5 Persistence and Scope

Settings persistence is handled centrally.

On startup:

* Defaults are established.
* Persisted values are loaded.
* Validation ensures that only acceptable values enter runtime state.

When settings are mutated:

* The new value is validated.
* The registry is updated.
* An event is published.
* Persistence is updated.

The backend does not own application settings. It owns piece data. This boundary is intentional. Settings concern application behaviour (theme, UI preferences, notification placement), not musical semantics.

Keeping this separation clean avoids a subtle but common architectural drift where UI configuration becomes entangled with domain state.

### 10.6 Architectural Role

The settings system may appear modest compared to rendering or collaboration, but it plays a stabilising role.

It ensures that:

* Configuration is predictable.
* UI generation is systematic.
* Validation is centralised.
* Changes propagate cleanly through the event system.

In a system that emphasises determinism and explicit structure, settings follow the same discipline. They are declared, validated, projected, and reacted to — never improvised.

---

## 11. Collaboration and Transport Switching

Collaboration in Ooloi grows directly out of the same architectural core ([ADR‑0036](../ADRs/0036-Collaborative-Sessions-and-Hybrid-Transport.md)). It is expressed through a stable frontend–backend contract that remains consistent across deployment topologies.

The guiding principle is straightforward: transport may vary, but architectural discipline does not.

Whether the backend runs:

* in-process (standalone desktop mode),
* as a local server instance, or
* remotely across the network in a collaborative session,

the frontend’s structural responsibilities remain the same.

### 11.1 Hybrid Transport Model ([ADR‑0036](../ADRs/0036-Collaborative-Sessions-and-Hybrid-Transport.md))

[ADR‑0036](../ADRs/0036-Collaborative-Sessions-and-Hybrid-Transport.md) defines a hybrid transport architecture in which the frontend communicates with the backend through a stable API surface, regardless of deployment topology.

From the frontend’s perspective, a backend exposes the polymorphic API, emits invalidation events, and returns authoritative paintlists. The transport layer may be:

* direct function calls (in-process), or
* gRPC over loopback or network.

The frontend architecture remains unchanged across these forms.

This continuity has immediate consequences:

* Collaboration uses the same rendering path as standalone editing.
* Event handling remains unified.
* Fetch coordination (Section 8) behaves identically.
* Caching and invalidation rules remain intact.

Transport becomes a deployment property, while the architectural contract remains stable.

### 11.2 Dynamic Server Lifecycle

In collaborative scenarios, a backend server may be started, connected to, disconnected from, or replaced during runtime.

The UI Manager and transport layer handle these transitions explicitly:

* Establishing secure connections.
* Switching transport adapters.
* Updating collaboration state indicators.
* Publishing connection lifecycle events on the frontend event bus.

Throughout these transitions, the frontend continues to operate under the same structural guarantees.

Windows behave the same way.
Invalidation remains pull-based.
Rendering continues to derive from authoritative paintlists.
Settings remain local application configuration.

Collaboration introduces additional UI elements — presence indicators, connection status, and related affordances — but these extend the interface without altering its core structure.

### 11.3 UI Invariance Across Modes

A useful architectural test is this:

> If a user ignored the status indicators, would editing and navigation feel structurally different between standalone and collaborative sessions?

They should not.

Editing, rendering, scrolling, zooming, and settings follow the same rules. Only the physical location of semantic authority changes.

This invariance is what makes the hybrid model coherent.

Because:

* semantic authority is centralised in the backend,
* invalidation is structural and explicit,
* rendering is purely derived,

switching between local and remote backends does not require reinterpretation of frontend state.

The frontend continues to perform the same role: a computationally strong execution layer at the end of a deterministic decision pipeline.

Where that pipeline runs may vary. The discipline of the frontend remains constant.

### 11.4 Frontend Permission Gating

**File:** `frontend/src/main/clojure/ooloi/frontend/permissions.clj`

The frontend uses a permission gating system to control which UI operations are available to the current user. This is **visual feedback only** — the backend is the real enforcer via gRPC interceptors (ADR-0036). The frontend gates at the handler level, not the gesture level, so all invocation paths (keyboard, menu, drag-and-drop) are covered by a single `allowed?` check per operation.

**Transport-aware stub.** The `allowed?` function checks the transport type of the current gRPC connection via `srv-client/*srv-client*`:

- **`:in-process`** (local desktop): always `true` — the user is the host
- **`:network`** (remote server): always `false` — no permissions are delivered over a network connection
- **`nil`** (tests, early init): `true`

**Operation keywords** follow a `verb-noun` convention. Stave and instrument permissions are independent — an admin can control each separately per role or person:

| Category | Keywords |
|----------|----------|
| Instrument | `:edit-instrument`, `:delete-instrument`, `:copy-instrument`, `:reorder-instrument` |
| Staff | `:edit-staff`, `:delete-staff`, `:copy-staff`, `:reorder-staff` |

**Handler gating** — mutation handlers wrap their body in `(when (permissions/allowed? :keyword) ...)`. **Editor disable gating** — `ooloi-instrument-editor` passes `(permissions/allowed? :edit-staff)` as `:editable?` to each stave editor; when `false`, all interactive controls have `:disable true`.

The design for the network arm is a check against a set of granted operations populated from the gRPC session handshake. The handler-level gating pattern and keyword vocabulary are permanent; the transport stub and the handshake check differ only inside `allowed?`.

---

## 12. Testing Model

The frontend architecture is deliberately structured so that most of it can be tested without launching a graphical application.

This is not an afterthought. It follows directly from the separation between pure specification and materialisation (Section 4), and from the explicit JAT boundary (Section 6).

Testing in Ooloi’s frontend happens at several distinct layers.

### 12.1 Headless Mode

The UI Manager supports a `:headless` mode. In this mode:

* `show-window!` does not display real JavaFX stages.
* Lifecycle events are still published.
* Geometry persistence logic still executes.
* Registration and deregistration still occur.

This allows lifecycle behaviour to be exercised in tests without requiring a visible UI. The same structural invariants apply; only the materialisation side effect is suppressed.

Headless mode ensures that window management, event publication, and persistence logic are not coupled to a running desktop environment.

Headless is orthogonal to a second thing tests routinely suppress: the **animation durations**. `with-zero-animation-times` sets them to zero, and `with-started-app` applies it by default, so most facts neither wait for fades nor depend on them. That is right where the fade is incidental — and wrong where the *ordering* is the subject, because a zero-duration fade collapses the interval in which an ordering defect can exist. The rule, and the design position the durations express, are in [ADR-0042](../ADRs/0042-UI-Specification-Format.md) §*Calm: the pace of the interface*.

### 12.2 Pure Builder Testing

Because UI structure is expressed as data (cljfx specs), most builder functions can be evaluated as ordinary pure functions.

You can:

* Construct a window spec.
* Inspect its structure.
* Assert the presence of required `:window/*` keys.
* Verify that translation keys are used instead of literals.
* Check that settings-derived UI fragments are generated correctly.

None of this requires the JavaFX Application Thread.

In practice, a large proportion of frontend logic — often around 80% — lives in this pure layer. It can be tested with standard Clojure tooling, without mocks of scene graphs or synthetic UI drivers.

### 12.3 Integration Testing

Integration tests operate at the boundary between pure description and materialisation.

These tests:

* Cross the JAT boundary intentionally.
* Materialise real stages.
* Simulate user interaction where necessary.
* Verify event publication and lifecycle wiring.

Because lifecycle entry points are centralised (`show-window!`, `close-window!`, `show-modal!`, `show-confirmation!`), integration testing can focus on those choke points rather than attempting to observe arbitrary widget state.

The explicit boundaries make integration testing narrower and more predictable.

**Cross the dispatch seam for any user-facing claim.** A test may carry a user-facing name — "Cancel closes the window", "clicking a root lists its directory" — only if it enters through the production seam and reaches the observable effect through the real wiring: fire the real node (`.fire()` on a `Button`, a synthesised `MouseEvent` through `Event/fireEvent`) or dispatch through the renderer's installed `:fx.opt/map-event-handler`. A test that calls the event-handler function directly tests the handler in isolation and is blind to the seam — the wiring between gesture and handler — which is exactly where "the mechanism exists but production never invokes it" hides; such a direct-call test may carry only the handler's name. A window whose spec emits map-form `:event/type` events must declare `:window/handler` for this seam to exist at all — without it the `:fx.opt/map-event-handler` is nil and every event is dropped. This is why `event_wiring_test.clj` fires synthetic events through real filter chains rather than calling helpers: the `.lookup`-based regressions it guards were invisible to helper-only unit tests. The litmus check before naming a test: list the links the behaviour traverses — the button, the `MouseEvent`, the `map-event-handler` / `:window/handler` — and confirm the test crosses each one its name claims.

**Crossing the seam at a virtualised list cell.** For a `Button` the seam is one call: walk the mounted
scene to the real node — picking it by JavaFX role (`.isCancelButton`, `.isDefaultButton`) rather than
by rendered text, which depends on locale — and `.fire` it. A `ListView` cell is harder, because
`VirtualFlow` defers cell creation to a **layout pulse** rather than to a synchronous `.layout()` call.
On a never-shown headless Stage the list has zero viewport height, one `applyCss`/`layout` materialises
no cells at all, `lookupAll ".list-cell"` returns empty, and firing at the resulting `nil` throws
`Event target must not be null!`. The technique that reaches the genuine cell: give the `ListView` and
scene a definite size and force `applyCss` + `layout` on the JAT; then **poll from the test thread**,
sleeping *there* between rounds so the JAT is free to run the pulse that materialises cells; each round,
`lookupAll ".list-cell"` and match the cell whose `.getItem` carries the target datum, then fire a
synthetic `MouseEvent` on it. This stays headless. If pulses never materialise cells without showing,
escalate to a genuinely shown window (`:ui-mode :graphical`) — but never hand-build a cell by driving
the cell factory with `.updateIndex`: a cell created outside `VirtualFlow`'s lifecycle is a parallel
world, and defeats the point of crossing the seam.

**A never-shown node is inert, and not only for lookups.** The cell technique above meets that
inertness in its loudest form — a `lookupAll` that comes back empty. It has a quieter one. A
registered-but-never-shown Stage builds no skin, and a control without a skin has nothing reading its
own properties; a JavaFX property that changes once and is then never read stays *invalid*, and an
`invalidated()` callback attached to it never fires again. `Tab.selected` is such a property, and
`onSelectionChanged` fires from its invalidation — so on a skinless `TabPane` the first selection is
reported and every later one is silent. This is worse than an empty lookup, because it does not look
like a test problem: the node moves, every assertion about the node passes, and only the *report* is
missing, which reads exactly like a window that never wired its handler. So a test that reaches a
mounted control forces `applyCss` and `layout` on the scene root first, and a helper that walks to
such a control does it there, where no caller has to remember. Measured on a `TabPane`: without the
pass, four consecutive selections produce one report; with it, four. Reading the property from the
test has the same effect for the same reason, and is the wrong fix — it makes the test the thing
keeping production alive.

**Cross-platform scene graph traversal.** When an integration test navigates a live scene graph (for example, walking VBox → MenuBar → Menu → MenuItem to find and fire a menu item), all of that traversal must happen inside `run-on-fx-thread-sync!`. This is not a convenience — it is a correctness requirement. On Windows, scene graph reads from the test thread return stale or nil data and produce NPE. The fix is always to move the traversal onto the JAT, never to add nil-guards in production code. When matching menu items by text, use `(tr/tr :translation-key)` rather than a hardcoded English string: `start-app!` sets the locale to the machine locale, so hardcoded strings break on non-English machines.

#### Robot Gestures Are Real Input, for the Whole Machine

**Drag-and-drop needs a Robot.** Synthetic `Event/fireEvent` cannot initiate a drag: `startDragAndDrop`
is triggered by toolkit-level input, so a D&D test needs `javafx.scene.robot.Robot` driving a real Stage
with the production renderer mounted. The shared `util.robot` namespace supplies the gestures: a click, a
double-click, a drag between two `Point2D`s, a copy-drag holding the platform copy modifier (Option on
macOS, Ctrl elsewhere), a key pressed with the platform shortcut modifier, and a modifier key pressed or
released on its own. Their Robot calls run on the JAT with brief pauses between steps, since nothing in
the JVM reports when the window system has delivered a mouse event.

**A modifier key is waited for.** A mouse press that Robot injects carries the modifier state the window
system holds when the press is posted. If a modifier's release is still on its way, the press carries the
modifier: a drag meant to be plain becomes a ⌘-drag, and nothing is dropped. Unlike a mouse event, a
modifier has an arrival any test can observe, its key event reaching the focused window's scene.
`robot-modifier!` presses or releases the key and returns once that event has arrived; it throws when no
window has focus, or when the event does not arrive in time. The copy-drag holds its modifier through it,
and so does a test that holds one across several gestures: a multi-selection presses it before the second
click and releases it before the drag. A key pressed with the shortcut modifier, `robot-shortcut-key!`,
relies on the pauses instead.

**A failed gesture leaves nothing held.** Robot presses for the whole machine, not for the test's window:
a key left down is held in every application, and through every later test. When a gesture in `util.robot`
fails, it therefore releases the mouse button and both modifiers before the failure reaches the test. The
single steps the gestures are built from, `robot-move!`, `robot-press!` and `robot-release!`, have no such
guard of their own, and a JVM that dies in mid-gesture releases nothing.

**Robot has one blind spot: it suppresses MOUSE_CLICKED after a successful drop**, so the post-D&D
synthetic-click bug described in Section 4.8 cannot be reproduced with it. That class of bug needs a
handler-level test with a `MouseEvent` constructed with `stillSincePress` false. A Robot test proves the
gesture works; it cannot prove the gesture leaves selection alone afterwards.

### 12.4 Invariants as Tests

Some of the most important guarantees in the frontend are architectural invariants rather than behavioural details.

These include:

* All user-facing strings resolve through localisation keys ([ADR‑0039](../ADRs/0039-Localisation-Architecture.md)).
* No JavaFX mutation occurs outside the JAT boundary.
* All window lifecycle operations pass through the UI Manager.
* Rendering is always derived from authoritative backend state ([ADR‑0038](../ADRs/0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)).
* Invalidation is pull-based rather than push-structural ([ADR‑0031](../ADRs/0031-Frontend-Event-Driven-Architecture.md)).

Many of these are enforced structurally (through centralised entry points and build-time verification). Others are expressed as explicit tests.

The goal is not to achieve exhaustive UI automation. It is to make architectural drift difficult.

When structure is clear, testing becomes calmer. You test pure functions where possible, integration points where necessary, and invariants continuously.

### 12.5 Test Isolation Infrastructure

Frontend tests that touch app settings, the platform directory, locale, or JavaFX stages share a common isolation namespace: `shared/test/util/frontend/util/frontend.clj` (namespace `util.frontend`), which the frontend and shared projects both have on their test classpath. Requiring it initialises JavaFX automatically — no explicit init call needed.

Three categories of process-global state make this mandatory rather than merely tidy. The **platform
directory**: settings and persistence read and write `~/.ooloi`, so an unredirected test contaminates
the developer's real files and its successors read whatever it left. The **settings atoms**: the
settings map and its loader delay are `defonce`, so one test's values bleed into every later test in
the same JVM. And the **locale**: `tr/current-locale` is a global atom that any UI Manager
initialisation overwrites with the machine locale, silently breaking a later test's translated-string
assertion. None of the three produces a failure at the point of contamination — each fails somewhere
else, later, which is why isolation is infrastructure rather than a per-test courtesy.

The namespace exposes a layered set of isolation macros. For any test that needs a UI Manager, the standard setup is `with-ui-manager`, optionally combined with `with-frontend-test-config` for settings/locale isolation:

```clojure
;; UI Manager only — no settings isolation needed
(th/with-ui-manager [mgr]
  ...)

;; Settings isolation + UI Manager
(with-frontend-test-config {:ui/theme :nord-dark}
  (th/with-ui-manager [mgr]
    (tr/set-locale! :en-GB)   ; must set after UI Manager init
    ...))
```

`with-ui-manager` creates a thread pool, event bus, and UI Manager; flushes outstanding JAT callbacks; then halts everything in the correct order. It prevents `RejectedExecutionException` teardown races from `run-later!` callbacks that fire after the pool is terminated. Access the event bus via `(:event-bus mgr)`. **Never write manual `ig/init-key`/`ig/halt-key!` boilerplate for UI Manager tests.**

`with-frontend-test-config` composes `util.common/with-test-platform-directory` — which redirects the platform directory (`~/.ooloi`) to a temp directory — and adds settings and locale isolation on top. Pass `{}` to use all registry defaults with no overrides. The override map is merged onto `(default-settings)`, which derives defaults from the live registry — so new settings added via `def-app-setting` appear automatically in every test without changes to test setup.

Additional macros for specific situations:

- **`with-event-bus`** — wrap inside `with-frontend-test-config` when the test calls `set-app-setting!` and needs the `:setting-changed` event to actually publish
- **`with-zero-animation-times`** — for notification lifecycle tests; sets all animation durations to zero so state transitions complete instantly
- **`with-stage`** — creates a JavaFX Stage on the JAT for lightweight tests that need a real Stage but not a full UI Manager
- **Visual testing modes** — show real windows during a test run, for screenshot capture or manual inspection:

  | Mode | Variable | Behaviour |
  |---|---|---|
  | Headless | *(default)* | No windows, no pauses. The CI mode. |
  | Timed | `OOLOI_UI_VISUAL=true` | Shows windows and auto-pauses ten seconds at each inspection point. |
  | Interactive | `OOLOI_UI_VISUAL_INTERACTIVE=true` | Shows windows and waits for ENTER; `t`, `h`, `q` switch mode mid-run. |

  Call `(visual-pause)` — or `(visual-pause ms)` — where an inspection point is useful. It is a no-op in headless mode, so it can be left in place.

**Where a test file goes.** A test lives beside the module it tests, mirroring the source layout — a
window's tests under that window's directory, a component's under the component's. Tests that
orchestrate the whole application, rather than one module of it, belong to the combined system's own
suite in `shared/test/app/`. Where a *helper* goes is a separate question with its own decision tree,
in [shared/test/util/README.md](../shared/test/util/README.md); the one rule that admits no exception
is that a test helper never lives in a `src/` namespace.

For the complete treatment of Integrant lifecycle, the `with-combined-system` macro, and how Integrant components are wired across all three projects, see the [INTEGRANT_COMPONENTS.md](INTEGRANT_COMPONENTS.md) guide.

#### Flushing the JavaFX Thread from a Test: the Double and Triple Flush

`run-on-fx-thread-sync!` queues its function behind whatever is already waiting on the JavaFX Application Thread, so an empty call made from the test thread is a flush: when it returns, everything queued before it has run.

**The double flush** is two such calls in sequence, `(th/run-on-fx-thread-sync! (fn [])) (th/run-on-fx-thread-sync! (fn []))`, for setup that macOS defers past the first turn of the thread.

**The triple flush** is for a control that applies its style from a `skinProperty` listener once the skin has created its internal nodes, as `ooloi-notification` does when it styles its `.container` and `ooloi-openable-pane` does when it mirrors its selection style. The first call runs `.applyCss` and `.layout` inside `run-on-fx-thread-sync!`, which creates the skin; the second, empty, lets the `Platform/runLater` the listener queued run; the third reads the style. `cljfx_styling_test.clj` holds the canonical form.

**A flush only works from the test thread.** On the JavaFX thread itself, inside another `run-on-fx-thread-sync!` for instance, the function runs at once with nothing queued ahead of it: a nested call neither waits for anything nor deadlocks.

#### A Direct-Dispatch Test Is No Evidence That a Control Is Wired

A window's controls emit map events, and cljfx routes those through the renderer's
`:fx.opt/map-event-handler` — the function the window installs as its `:window/handler`. A test that
reaches a control's event map off the *description* and calls the window's dispatch function itself
never travels that route. It hands the map to a closure the component was passed; the application
hands it to the renderer's handler. Two different closures with the same destination.

The consequence is worth stating as a measurement rather than a caution. Replace a piece window's
`:window/handler` with `(fn [_] nil)` — no click selects, no arrow expands, no field commits, every
control inert — and a suite of direct-dispatch facts covering those controls **passes in full**. Only
a test that fires the materialised control in a mounted window fails. A window covered solely by
direct-dispatch facts therefore has no evidence it is wired at all, and the failure mode is a live
control that silently reaches nothing.

At least one test per window must fire a real control in a mounted scene graph. It needs no Robot: a
Robot grants OS *focus*, and firing a button does not require focus. Find the node by a stable
property of its own — an icon literal, an id — and `.fire` it inside `run-on-fx-thread-sync!`.

#### A Collapsed Pane Keeps Its Old Bounds

Setting a pane's expansion state through the window's expansion map works as specified: the renderer
re-invokes, cljfx applies `:expanded`, and the `TitledPane` collapses. **Its `boundsInLocal` does not
follow.** In a shown window the collapsed pane goes on reporting the expanded height indefinitely —
seconds and many pulses later — because nothing forces the layout pass that would revise it. Headless,
the same pane reports the new height only if the test calls `.applyCss` and `.layout` itself.

So a height is not a reliable witness to expansion state, and anything computed from those bounds —
a Robot drag coordinate above all — is unaffected by a *programmatic* collapse. **Read `isExpanded` to
learn whether a pane is collapsed; read a height only to learn what the layout currently believes.**
Conflating the two turns one stale number into a confident conclusion about a mechanism that is
working correctly.

**A real click does revise the bounds**, and that is the difference. Clicking the disclosure arrow
drives the pane's own toggle — its animation, and the layout that follows it — so the height afterwards
is the collapsed height, and a coordinate computed from it lands where the eye would put it. A test
whose geometry depends on rows being short therefore has two routes, and they trade against each
other:

- **Size the window so the question does not arise.** Cheap, and indifferent to how the rows render —
  but it re-tunes the dependency rather than removing it, so an editor that grows again needs a larger
  window again.
- **Collapse through real clicks, then wait for the height to change before aiming.** Genuinely
  end-to-end and immune to editor growth. It costs more gestures, more wall-clock, and one more thing
  per click that can miss — and the wait must be on the height *dropping*, since the state flips long
  before the layout does.

Either way, waiting on `isExpanded` proves only that the toggle happened. Where a coordinate is about
to be computed from a bound, the bound is what must be waited on.

#### Aimable Is Not the Same Question as Present

The section above says a height is not a witness to expansion state. The same holds one step
further out: **a height is not a witness to layout at all**, and a test that waits on one before
driving a gesture is waiting on the wrong thing.

A row nested inside a container that is closed is in the scene graph already, carrying whatever
height the last layout pass gave it. So a wait for "this row has a height" is satisfied the moment
the row exists — before the container it sits in has been opened and laid out. A coordinate computed
from those bounds reports the parent's origin, the gesture is aimed into empty space below the
content, and because nothing is under the cursor there is no drag source and no `DRAG_DETECTED` at
all. The gesture does nothing, and reads as a defect in the drop handler rather than in the wait.

Every gesture that must open a container to reach its row is exposed to this — in the piece window,
every instrument- and stave-level drag.

**Two waits, because there are two questions, and one name cannot answer both honestly.**

| Helper | Waits for | For |
|---|---|---|
| `await-rows-aimable!` | the point the gesture will act on hit-tests back to the intended pane | a Robot gesture, which needs a laid-out row at a screen position |
| `await-rows-present!` | `node-by-id` returns the node at all | a test firing a synthetic event at a node, which computes no coordinate |

`await-rows-aimable!` asks the only question the gesture cares about — *will a press here land on
this row?* — which no stale bound can answer falsely, and which is equally immune to a hidden
parent, a layout still in flight, and a row scrolled out of view, each of which would defeat the
gesture too. It requires a layout, and therefore a shown window: under a headless UI manager
`show-window!` registers a Stage without ever showing it, nothing is laid out, and the question has
no answer. A headless test wants `await-rows-present!`, which is the whole of what it needs — cljfx
renders asynchronously after a state write, so a row exists only once built, and its pane filters
arrive with it.

Keeping them apart by name is the point rather than a tidiness. A single wait that answers the
weaker question where the stronger one was meant is indistinguishable from one that works, and that
is exactly how the defect above survived: the helper was named for what the caller wanted and
checked something cheaper.

#### Testing Wired Component Behaviour Without a Stage

When a test needs to verify production event listener behaviour wired into a component tree by a builder function — validation logic, CSS class changes, settings commits — the test does not need a Stage, Scene, or OS-level window focus:

```clojure
;; Settings window tests use a mounted renderer — show-app-settings!
;; opens the window and wires the reactive update cycle.
(th/with-frontend-test-config {:ui/theme :nord-light}
  (th/with-ui-manager [mgr]
    (th/await-window-event mgr :window-opened :app-settings
      (fn [] (th/run-on-fx-thread-sync!
               (fn [] (app-settings-window/show-app-settings! mgr (fn [_]))))))
    (let [stage    (:stage (get @(:window-registry mgr) :app-settings))
          outer    (first (.getChildren (.getRoot (.getScene stage))))
          tab-pane (first (.getChildren outer))
          ...]
      ;; Trigger a setting change — the renderer re-renders automatically
      (th/run-on-fx-thread-sync! (fn [] (.fire reset-btn)))
      (Thread/sleep 400)
      ;; Assert that the DOM reflects the change
      ...)
    (th/run-on-fx-thread-sync!
      (fn [] (um/close-window! mgr :app-settings)))))
```

The `with-ui-manager` macro wires the event bus (required for `set-app-setting!` to publish `:setting-changed` events). `show-app-settings!` creates a mounted renderer and subscribes to `(:event-bus mgr)` for setting changes. After a setting change, `Thread/sleep 400` allows the renderer cycle to complete. Private production functions are callable directly via `(#'ns/fn ...)`.

**`Node.focusedProperty` needs a Stage that actually has focus.** In a test process initialised via `Platform/startup`, the OS grants focus to no Stage by default — so `requestFocus()` has no effect, `focusedProperty` never changes, and its ChangeListeners never fire. The listeners are not inert; focus is simply never *granted*. Two things grant it, and which one a test needs depends on what it is proving:

- **A `javafx.scene.robot.Robot` click on a shown Stage** generates real toolkit input, and with it genuine OS focus. This is the only way to prove that a real gesture moves focus, and it is how `:active-window-id` and `active-piece-id` are tested.
- **A window shown under `{:graphical? true}`** already holds real OS focus, granted by the window manager rather than by any input. Inside such a window `requestFocus()` works normally.

The second is what a **focus-loss commit** needs. `ooloi-dense-text-field`'s `:on-commit` fires on both Enter and blur, and those are *different code*: `:on-action` is a prop, rebuilt on every render, while blur runs through a `focusedProperty` listener installed once at node creation via `ext-on-instance-lifecycle`. A test that only presses Enter has not touched the blur path at all — and blur is how a field is normally left. Drive it by requesting focus on the field and then on something else, inside a window shown `{:graphical? true}`.

**Do not reach for a Robot click to focus a field.** The listener cannot tell *how* focus was granted, only that it changed, so the click proves nothing the request does not — and it frequently fails: a click aimed at a field inside a scroll pane lands on an ancestor, the scene's focus owner comes back a container, and the field never focuses. **Nor call the listener's target function directly**, which is the false green of *A Direct-Dispatch Test Is No Evidence That a Control Is Wired* above, wearing a different hat.

**Blur to the pane header or to empty space, never to another field.** A test that ends with a text field still focused fires that field's commit during teardown, against a client already torn down — and the failure guard then aborts the whole namespace, taking every other fact's verdict with it.

**Robot is what proves a gesture reaches focus.** A Robot click on a *shown* Stage generates real toolkit input, which no other mechanism in a test process does. The canonical case is `active-piece-id` (in `ui.core.active-window`), which resolves the piece the foremost window belongs to (a piece window's `:window/id` is its piece-id; an owned window's `:window/piece-id` names its piece), returning `nil` when no piece-derivable window is foremost — the query Save and Save As target, Close reading `active-closable-window-id` instead (§3.2). It reads the `:active-window-id` atom, which the per-Stage `focused-listener` updates on real focus; `active_window_test` shows a real piece window and a real non-piece window, `robot-click!`s each with the shared `util.robot` helpers, and asserts `active-piece-id` follows focus.

**Shutdown race — JAT flush before pool halt.** `run-later!` callbacks queued during `show-window!` or `attach-notification-widget!` may still be pending on the JAT when the pool is halted, causing `RejectedExecutionException`. Drain the JAT queue with a no-op `run-on-fx-thread-sync!` before halting the pool. `with-ui-manager` performs this automatically. Never write manual pool/bus/manager boilerplate in tests.

#### Why a Field Will Not Take Focus

A `requestFocus` on a text field can be silently discarded, and the symptom names nothing: the field
reports `isFocused` false **while its Stage is focused and it is still attached to the Scene**. It
reads as though focus was denied. It was granted and then taken away.

The cause is the scene's own default focus assignment. When a Scene first gains focus, JavaFX gives
focus to its first focus-traversable node — in a piece window, the button bar's *Piece Settings…*
button. That assignment is asynchronous, so a node-level request made just before it lands is
overridden, and nothing asks again. Measured, by reading the scene at the failing assertion:

```
:focus-owner   "Button@5fbe2d7d[styleClass=button]'Piece Settings…'"
:node-focused  false
:node-in-scene true
:stage-focused true
```

**Use `util.frontend/await-node-focus!`, and assert on its result.** It requests focus and then
*waits* — woken by `focusOwnerProperty` changing, never by sampling, per the rule in
`ooloi.shared.async` that a wait must be woken by the thing it waits for. Its listener does two jobs:
it delivers when focus arrives, and it **re-requests when focus goes elsewhere**, which is what
closes the ordering race. The reclaim converges, because the default assignment happens once.

Three things are worth knowing before diagnosing a focus failure yourself, because each was proposed
with confidence here and disproved by measurement:

- **It is not window activation.** `util.frontend/await-window-focus!` waits until the UI Manager's
  `:active-window-id` names the window — its own settled record of real OS focus-gain — and until the
  Stage itself reports `isFocused`. The failure was measured to survive a wait on the record, moving
  down to the node assertion.
- **It is not a detached node.** cljfx patches the scene graph on every render, so a held reference
  *could* be an orphan; `:node-in-scene true` says it is not.
- **Polling for a settled focus owner makes it worse.** Waiting for a non-nil owner proves only that
  *some* assignment happened, not the final one, and it widens the window for the override — measured
  at 6 failures in 10 runs, against roughly 1 in 3 without it.

**Diagnose by reading the scene, not by reasoning about timing.** Assert on a map of
`:node-focused` / `:node-in-scene` / `:focus-owner` / `:stage-focused` rather than on a bare boolean.
The identity of the actual focus owner is what distinguishes every one of the cases above, and a
`=> true` throws it away.

A residue remains, roughly one run in twelve: `await-node-focus!` times out *and* the reclaim never
fires, meaning the focus owner never changed at all — the request was ignored outright and no event
followed. That case has no evidence-backed explanation. Measure it before theorising.

#### The Keyboard Does Nothing Until a Window Is Clicked

Ooloi shows two Stages nobody can see: the owner of the notification Popup, and on macOS the
menu-bar host that owns every managed window. Each is one pixel large, transparent and off the
screen. macOS gives the keyboard focus to any window that can take it, without being asked, and does
so 50 to 250 ms after the first window has opened and had the focus. The call stack at that moment
begins at `com.sun.glass.ui.Window.notifyFocus` and holds no Ooloi code. While a hidden window has
the focus every key is lost, and a click in a window brings it back.

So `init-notification-overlay!` and `init-menu-bar-host!` make their window unable to take it, with
`setFocusable(false)` on its `com.sun.glass.ui.Window`, the switch JavaFX sets on its own popups.
JavaFX has no public counterpart. The system menu bar does not need the host to have the focus:
JavaFX looks for the menus from the window that has it and follows the owners up to the host, and
with no managed window open the menus and their shortcuts still answer.

In the suites the fault shows as tests that press a key after starting Ooloi and find that nothing
received it. Two facts in `stacking_order_robot_test` hold it directly: each asks for the focus on one
hidden window and requires that the window in front keeps it, and the comment above them says how to
read a failure. To see who takes the focus in the running application, print the call stack from a
listener on the hidden Stage's `focusedProperty`.

#### Java Dies in `objc_msgSend` During Start-Up

The JVM ends with SIGSEGV in `objc_msgSend` on the thread `QuantumRenderer-0`, with
`MTLContext.nUpdateRenderTarget` called from `MTLSwapChain.createGraphics`, and leaves an
`hs_err_pid` file in the project folder. A suite run exits with 134 and no Midje verdict, and the
namespaces after the one running never run. It comes at an application start, while the notification
overlay and the first window appear.

It is a defect in JavaFX 27's Metal pipeline, which Ooloi corrects in its own copy of
`com.sun.prism.mtl.MTLSwapChain` ([ADR-0005](../ADRs/0005-JavaFX-and-Skija.md) §Correcting a Defect
in JavaFX). If it comes back, either the copy is not the class Java uses or JavaFX has changed
beneath it. `ooloi.frontend.mtl-swap-chain-test` and `ooloi.shared.mtl-swap-chain-test` hold both,
and each fact says what to do when it fails. `shared/dev/metal_crash_loop.clj` starts and stops the
graphical application until it crashes; its docstring says how to run it, and how to give it JavaFX's
own class, which on an Apple Silicon Mac crashes within a few hundred starts.

On an Intel Mac every `lein` JVM and the bundle use the ES2 pipeline (`-Dprism.order=es2`), so the
Metal swap chain does not run there.

#### Java Dies in `agxaAssertBufferIsValid` When a Window Grows

The JVM ends with SIGSEGV in `agxaAssertBufferIsValid` on the thread `QuantumRenderer-0`, with
`MTLRTTexture.nInitRTT` called from `MTLSwapChain.createGraphics`, and leaves an `hs_err_pid` file in
the project folder. A suite run exits with 134 and no Midje verdict, and the namespaces after the one
running never run. It comes when JavaFX clears the surface of a window that has just grown, such as
the notification overlay when several notifications arrive at once.

It is another defect in JavaFX 27's Metal pipeline, which Ooloi corrects in its own copy of
`com.sun.prism.mtl.MTLRTTexture` ([ADR-0005](../ADRs/0005-JavaFX-and-Skija.md) §Correcting a Defect
in JavaFX). If it comes back, either the copy is not the class Java uses or JavaFX has changed
beneath it. `ooloi.frontend.mtl-rt-texture-test` and `ooloi.shared.mtl-rt-texture-test` hold both,
and each fact says what to do when it fails. Starting and stopping the application is no way to look
for it, because the fault usually goes unnoticed. `util.window-surface` provokes it at once, and its
docstring says how to run it by hand.

#### Waiting for Window Lifecycle Events

Window opens and closes are asynchronous: the `window-request` facade publishes to `:window-requests`, the UI Manager's subscriber runs `show-window!` / `close-window!` on the JAT, and those publish `:window-opened` / `:window-closed` on `:window-lifecycle` only when they complete. A *close* is doubly deferred, even when `close-window!` is called directly — it runs the fade-out animation first and removes the window from the registry (and publishes `:window-closed`) only in the fade's `on-complete`, and for a piece window only once the windows it owns have closed too. A test that reads the registry immediately after triggering a show or close races that pipeline.

There are three distinct shapes, and choosing the wrong one is a common source of flakiness:

1. **Trigger-based wait — `await-window-event`.** The test itself triggers the open or close. This is the common case (any `with-ui-manager` test that shows or closes a window). The helper subscribes to `:window-lifecycle` *before* running the trigger (avoiding the race where the event fires before the subscription is in place), then blocks for the matching `(event-type, window-id)` event:

   ```clojure
   (th/await-window-event mgr :window-opened :my-window
     (fn [] (th/run-on-fx-thread-sync! #(my-window/show-my-window! mgr)))) => truthy

   ;; close — pair with with-zero-animation-times so the fade-out is instant
   (th/with-zero-animation-times
     (th/with-ui-manager [mgr]
       (th/await-window-event mgr :window-closed :my-window
         (fn [] (th/run-on-fx-thread-sync! #(um/close-window! mgr :my-window)))) => truthy
       (get @(:window-registry mgr) :my-window) => nil))   ; registry cleared in the fade's on-complete
   ```

   Because the registry entry is removed in the fade's `on-complete`, a `:window-closed` test must run under `with-zero-animation-times` (or redefine `window-transitions/fade-out!` to call `on-complete` immediately) — otherwise the assertion races the ~2-second fade.

2. **Autonomous-startup wait.** The window opens on its own during `start-app!`, with no test-triggered action. `await-window-event` does not fit — there is no trigger to pass. Subscribe to `:window-lifecycle` *and* pre-check the registry for the already-open case — see Combined System Tests below.

3. **Capture, not wait.** Some tests subscribe to `:window-lifecycle` to *assert that an event fired* — testing that `show-window!` / `close-window!` publish correctly — accumulating events into an atom and asserting their content. That is a capture, not a synchronisation: leave it as an explicit subscribe; do not replace it with `await-window-event`.

**Suite-vs-isolation caveat.** Some window and menu tests behave differently run alone versus in the full suite, because the global macOS system menu bar (NSMenuFX) and JavaFX `Popup` overlays are process-global, order-dependent state. A locale-switching menu test can pass in the suite but crash in isolation (the menu host is established by an earlier test); a `Popup` timing test can pass in isolation but flake in the suite. When a single namespace fails where the suite passes (or the reverse), suspect this before suspecting the change under test.

#### Combined System Tests (`with-started-app`)

Tests that exercise the full combined application lifecycle differ from `with-ui-manager` and `with-combined-system` tests in one critical way: **`start-app!` returns before the piece window is registered**. The startup sequence — splash display, startup work, splash fade-out, piece window open — is fully asynchronous. Halting the system before the piece window is registered causes `register-window!` to run against an already-terminated pool, wiring focus-change `ChangeListener`s that throw `RejectedExecutionException` into every subsequent test.

**Start the application with `with-started-app`, not with `start-app!` directly.** The macro folds in the wrapping every such test otherwise repeats, and there is no discretion about it: a test that omits any of it is not lighter, it is wrong in a way that surfaces somewhere else in the suite.

```clojure
(with-started-app [sys-atom]
  (let [mgr (:ooloi.frontend.components/ui-manager @sys-atom)]
    (th/await-app-ready mgr)
    (let [stage (:stage (th/startup-piece-window mgr))]
      ...)))
```

`sys-atom` is bound to the system **atom**, not the map — the application swaps components into it at runtime, so `@sys-atom` is the only way to see a collaboration server started mid-test.

**What the macro guarantees, so no test has to remember it:**

- **Test-config isolation** — `with-frontend-test-config`, which prevents platform-directory contamination and settings-atom bleed between tests.
- **Zero animation times** — the splash fade-out is ~2 seconds by default, and a test that halts before it completes leaves the piece window unregistered at halt time.
- **Headless UI** — `force-headless`. Unlike `with-ui-manager` and `with-combined-system`, a direct `start-app!` on `combined-config` inherits production's `:graphical` default, so without this every test flashes a real splash and piece window on screen and steals keyboard focus. Headless suppresses only `window/show!`; registration, scene assembly, menu wiring and lifecycle events are unchanged. It does **not** suppress notification toasts — the overlay is a `Popup`, not `:ui-mode`-gated.
- **Ordered teardown** — the double JavaFX-thread flush (one drains close callbacks, the second drains whatever those enqueued), the pool drain, and `ig/halt!`, in that order.
- **The failure guard** — a body that leaves an uncaught pool exception behind fails, rather than passing quietly ([Integrant Components Guide §9](INTEGRANT_COMPONENTS.md)).

**Two options are the macro's own** and are stripped before the rest of the map is forwarded to `start-app!`:

- `{:graphical? true}` runs the application with real, shown windows. Required where the behaviour under test needs one: modal-gating tests (the application-modal dialog takes its owner from a shown Stage, so the gate does not engage headless) and Robot tests (`javafx.scene.robot.Robot` needs real on-screen input). On-screen *visibility* verification belongs in the `OOLOI_UI_VISUAL` path, not the default suite.
- `{:test-config {...}}` supplies settings overrides to `with-frontend-test-config`, for a test whose subject depends on a non-default setting — a dialog that must prove it wrote *typed* values rather than the seeds it was given, say. Omitted, it is `{}`: every registry default.

Every **other** key in that map goes to `start-app!` — `:peer-port`, `:auto-halt-seconds`, `:min-splash-ms`, `:on-shutdown`, `:cert-path`, `:key-path`. Given none, `start-app!`'s own defaults apply (peer-port 10702, auto-halt-seconds -1, min-splash-ms 0), which is what almost every test wants: the network server is not bound at boot, so the port is rarely worth overriding.

**Two things remain the body's own responsibility**, because the macro cannot do them:

1. **Wait for startup readiness.** `start-app!` returns *before* the piece window is registered, so the macro cannot know when the body may safely traverse the scene graph. Call `th/await-app-ready`, which blocks until `:app-ready` — published only after the whole startup window-set has opened and registered ([ADR-0031](../ADRs/0031-Frontend-Event-Driven-Architecture.md)). Reach the startup window through `th/startup-piece-window`, which looks it up by kind: it is keyed by its **piece UUID**, never a fixed id, so `(get @(:window-registry mgr) :untitled-piece)` finds nothing.

2. **Guard macOS-specific features.** A test reading `@(:macos-menu-items mgr)` needs `(when (platform/macos?) (fact ...))`. That atom is populated by NSMenuFX and exists only on real macOS; mocking `platform/macos?` makes the system *behave* as if on macOS without populating it. Linux and Windows embedded menu bars need no guard — they are standard JavaFX structures.

**Where a test may still call `start-app!` directly.** Two shapes the macro genuinely cannot express, and both are rare enough that extending it would cost more than it saves:

- The test needs `with-frontend-test-config` **outside** another platform-directory wrapper — typically because it boots a second, independent backend with `with-system`. Both redirect `~/.ooloi` and the innermost wins, so folding the config wrapper inwards would leave the application resolving to a different temp directory than the backend it talks to. That is a change in what the test isolates, not in how it is written.
- The test **transforms the config** before starting — switching both transports to `:network`, for instance. The macro builds `combined-config` itself and offers no hook to alter it.

A site that calls `start-app!` directly for either reason carries a comment saying so, at the site; any other direct call belongs in the macro.

**The startup untitled window counts as an open piece.** Startup always opens the untitled New window ([ADR-0042](../ADRs/0042-UI-Specification-Format.md) untitled fallback), and opening a piece window subscribes its piece — so the Event Router holds a subscription from launch. A `start-app!` test that exercises the collaboration **connect / switch-to-remote** path therefore trips the outbound open-pieces gate ([ADR-0036](../ADRs/0036-Collaborative-Sessions-and-Hybrid-Transport.md): `switch-to!` refuses with `{:refused :open-pieces}` while any local piece is subscribed) unless it first clears that window. `th/close-startup-piece-window! mgr` does so: it closes the window on the JAT and waits for nothing beforehand. Nothing needs waiting for, because the close releases the window's hold on its piece, which refuses further fetches and drains those already running — the initial `get-piece-structure` read included — before revoking the subscription, so no fetch is left asking for a piece that close-on-last-release has removed ([ADR-0031](../ADRs/0031-Frontend-Event-Driven-Architecture.md) §The piece hold). The release runs off the JAT, so the test then waits for the Event Router to hold no subscription before connecting. The helper closes through `close-window!` rather than through `close-piece!`, the user-facing close: a clean startup piece closes without a prompt either way, so the direct close is the simpler teardown.

A test that explicitly closes a window closes it on the JavaFX thread, and nothing more — the flushes and the halt that follow belong to the macro:

```clojure
(with-started-app [sys-atom]
  (let [mgr (:ooloi.frontend.components/ui-manager @sys-atom)]
    ...
    (th/run-on-fx-thread-sync! #(um/close-window! mgr :app-settings))))
```

Where a body owns teardown the macro knows nothing about — a collaboration server it started, a socket it opened — keep the `try`/`finally` for that alone, **nested inside** the macro so it still runs ahead of the halt:

```clojure
(with-started-app [sys-atom]
  (try
    ...
    (finally
      (when (:ooloi.backend.components/network-grpc-server @sys-atom)
        (swap! sys-atom bsys/stop-collaboration-server!)))))
```

A mocked collaborator goes the other way — **outside** the macro, so the drain runs while the mock still stands.

#### Mocking `tr` in Tests: Multi-Arity Recursion Trap

When testing locale-sensitive rendering, you may need `tr` to return controlled strings for specific keys. `with-redefs` on `tr/tr` works, but has a non-obvious trap: `tr`'s 1-arity body calls the 2-arity **through the var**:

```clojure
([key] (tr key {}))   ; var lookup — affected by with-redefs
```

If you use `(tr k)` or `(original-tr k)` as a fallback, the 1-arity re-enters the redefed function → **stack overflow**. This applies even when `original-tr` is captured beforehand, because calling it with one argument still hits the 1-arity.

**Always call the 2-arity directly:**

```clojure
(let [original-tr tr/tr]
  (with-redefs [tr/tr (fn [k & args]
                        (case k
                          :my.specific.key "Controlled string"
                          (original-tr k (or (first args) {}))))]  ; ← 2-arity, safe
    ...))
```

---

## 13. Architectural Invariants

Architectural invariants are the quiet rules that allow the frontend to remain powerful without becoming unstable. They are not slogans, and they are not aesthetic preferences. They are structural commitments that make large‑scale determinism, collaboration, and rendering performance coexist without friction.

Each of the following invariants appears throughout this guide. Gathered together, they form the backbone of the frontend.

### 13.1 Backend Authority

All musical truth lives in the backend.

The frontend may prepare mutations, transform local copies, and batch API calls — but only the backend decides what a change *means*. Rendering, layout, accidentals, spacing, and structural relationships are never inferred in the UI.

If the frontend is destroyed and rebuilt from backend state, the musical result must be identical.

This is the anchor that makes everything else possible.

### 13.2 Terminal Rendering

The frontend is the execution layer at the end of the decision pipeline.

It performs heavy computation: caching, Picture recording, tile rasterisation on the GPU, viewport coordination, parallel preparation. None of that grants semantic authority. Rendering is always a transformation of authoritative paintlists ([ADR‑0038](../ADRs/0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)).

The frontend may be computationally strong. It remains structurally subordinate to backend semantics.

### 13.3 Pull-Based Invalidation

Events signal staleness, not structure.

When something changes, the backend emits invalidation events describing which structural regions are affected ([ADR‑0031](../ADRs/0031-Frontend-Event-Driven-Architecture.md)). The frontend marks those regions stale and pulls fresh authoritative data.

This keeps update flow explicit, coalescible, and transport-independent. It prevents hidden semantic drift through partial UI updates.

### 13.4 Explicit JAT Boundary

All JavaFX object creation and mutation occur on the JavaFX Application Thread.

Heavy computation does not.

The bridge between background work and UI materialisation is explicit (`fx/run-later!`). Because the boundary is visible, threading remains predictable. Rendering preparation, backend communication, and cache management happen off-thread; for the score, nothing that renders runs on the JAT at all, which only installs finished tiles (§6.7). Materialisation happens deliberately.

Responsiveness emerges from that discipline.

### 13.5 UI Manager Owns Lifecycle

Window creation, closing, geometry persistence, and lifecycle event publication pass through the UI Manager.

Application code does not construct `Stage` directly. It does not close windows by reaching into JavaFX objects. It expresses intent by publishing to `:window-requests` on the frontend event bus; the UI Manager subscribes, performs the structured work, and publishes the result to `:window-lifecycle`.

This centralisation ensures:

* Geometry persistence (position, and size for a resizable window) is consistent.
* macOS ownership rules are respected automatically.
* Headless mode behaves identically at the lifecycle level.
* Lifecycle events are always published.

Windows behave predictably because their lifecycle is not fragmented.

### 13.6 Pure Specification → Materialisation

UI structure is described as immutable cljfx data.

Materialisation into JavaFX objects happens at a controlled boundary.

This separation enables:

* Pure functional testing of most frontend logic.
* Plugin composition without privileged widget access.
* Clear transport switching between local and remote backends ([ADR‑0036](../ADRs/0036-Collaborative-Sessions-and-Hybrid-Transport.md)).
* Structural reasoning about UI state.

The declarative layer remains inspectable. The imperative layer remains contained.

### 13.7 Derived Caches

All frontend caches are derived.

Paintlists are authoritative input. Pictures and tiles are derived output. Viewport-specific state is derived perspective.

Because nothing in the frontend is the origin of musical truth, caches can be evicted, recomputed, and reprioritised safely. The derived caches scale with the viewport rather than the score. Collaboration does not require reinterpretation.

Derived state can always be discarded and rebuilt without loss.

### 13.8 No Hardcoded User-Facing Strings

Every visible string is represented by a localisation key and resolved through the localisation subsystem ([ADR‑0039](../ADRs/0039-Localisation-Architecture.md)).

Keys are declared (`tr-declare`) and verified at build time. UK English is the canonical source language. All other locales — including American English — are translations resolved through standard GNU gettext `.po` files.

This keeps UI generation consistent, plugin contributions safe, and language visible alongside code rather than hidden in resource files.

### 13.9 No Hardcoded Colours

All colours in the frontend use AtlantaFX semantic tokens or `Styles` constants. Literal hex values, `rgb()`/`rgba()` functions, and JavaFX `Color` constants are prohibited in theme-dependent UI code.

```clojure
;; ✅ Correct — semantic token adapts to light and dark themes
{:fx/type :label :style "-fx-text-fill: -color-fg-muted;"}

;; ❌ Wrong — breaks in one theme
{:fx/type :label :style "-fx-text-fill: #888888;"}
```

The reason is architectural, not cosmetic. UI specifications are pure data that cross boundaries — plugins send cljfx specs over gRPC. A hardcoded colour survives transport but breaks under theme switching. A semantic token survives both because it resolves at render time against the active theme's stylesheet.

AtlantaFX follows the GitHub Primer semantic colour model. Tokens describe purpose, not appearance: `-color-fg-muted` is "de-emphasised foreground text," not "medium grey." The same token resolves to different concrete values in dark and light mode automatically.

Within JavaFX UI, two narrow exceptions exist: pre-theme rendering (the splash screen, which displays before any AtlantaFX stylesheet is loaded) and theme-aware transparency overlays whose blending cannot be expressed as a single semantic token. Both are documented explicitly and not imitable by general UI code.

**The rule governs JavaFX UI, and stops at the Skija surfaces.** Score pages, notation previews and print output are drawn by Skija and are outside the theme system: they may use any colour, whether the score's own or one the user chooses. JavaFX UI laid over the score is still JavaFX UI and follows the rule. See [ADR‑0042](../ADRs/0042-UI-Specification-Format.md) §Theme-Independent Styling.

### 13.10 Renderer Spec Is the Locale-Reactivity Boundary

All locale-sensitive content — button labels, section headings, field prompts, window subtitles — must live inside the renderer spec.

The locale change cascade (`swap! *state identity` on all registered renderer atoms) only updates content that the renderer re-evaluates. Content materialised once by `cljfx/create-component` + `cljfx/instance` at window creation time is built once and never revisited. It silently displays the locale that was active when the window opened.

**Invariant:** If a window module uses a standalone `cljfx/create-component` call at window-creation time for content that contains user-visible strings, those strings will not update on locale change.

The correct model: the renderer's `:middleware` function returns a spec that includes all visible content. `cljfx/instance @(renderer @*state)` extracts the initial JavaFX Node. `cljfx/mount-renderer` keeps the renderer watching the atom. The UI Manager's pipeline does all three for every window that declares `:window/spec-fn`, and all subsequent re-renders flow through the same spec function.

For nested custom component functions that call `tr` internally on keyword props, the `:locale` cache-buster pattern (see §9.8) must be used — `swap! identity` alone is not sufficient because cljfx skips re-invoking components whose props are identical.

One-time materialisation (`cljfx/create-component` + `cljfx/instance` without a mounted renderer) is reserved for windows a re-render could not change: `show-confirmation!` — a blocking modal that returns synchronously via `.showAndWait` and has no ongoing lifecycle — the splash screen, and the collaboration palette, which carries no translated text. No other window uses it.

---

Taken together, these invariants create a frontend that is simultaneously:

* Deterministic.
* High-performance.
* Testable.
* Transport-independent.
* Extensible.

None of them exists in isolation. Each reinforces the others. Backend authority makes pull-based invalidation meaningful. Declarative specification makes JAT discipline practical. Derived caches make collaboration scalable. Localisation keys make generated UI predictable. Semantic colour tokens make theme switching transparent.

The result is coherence rather than rigidity.

When these invariants are respected, the frontend remains calm even as the musical structures it renders become large, distributed, and complex.

## 14. Concluding Perspective

A frontend like this does not emerge from taste alone. It grows out of constraints: musical determinism, distributed collaboration, GPU‑accelerated rendering, transport switching, plugin composition, localisation discipline. Each constraint could have been handled locally. Instead, they were gathered into a single structural idea: clarity of authority and clarity of boundaries.

What you have seen in this guide is a set of agreements rather than a collection of isolated tricks.

* The backend decides what music *is*.
* The frontend renders, computes, schedules, and interacts.
* Invalidation is explicit.
* Rendering is derived.
* Lifecycle is centralised.
* Strings have identity.
* Colours are semantic.
* UI is specified as data, not built as objects.
* Transport does not alter structure.

Individually, none of these ideas is revolutionary. Together, they create a system that remains calm under scale — large scores, high zoom levels, parallel rendering, remote collaborators.

If you are an architect, you may recognise a familiar pattern: authority placed deliberately in one layer, computation distributed elsewhere, and boundaries made visible rather than implicit. If you are a frontend developer, you may notice that this model asks for discipline — but it also offers something in return: predictability at scale.

The frontend is structured because it is strong; its discipline exists to support its computational weight. It performs substantial work — rendering, caching, batching, coordination — precisely because semantic truth has already been decided upstream.

And perhaps that is the deeper theme of Ooloi’s frontend architecture.

It trusts structure.

It trusts that clarity at the boundary produces freedom inside the layer.

When those boundaries are respected, the frontend can be ambitious without becoming entangled. It can scale without becoming fragile. It can collaborate without splitting into modes.

That is the spirit in which this guide should be read.

If you continue into the ADRs, you will find the colder, formal articulation of each rule. Here, the intention has been to show how those rules live together — how they become a working, coherent system.

---

For deeper formal detail, see:

* [ADR‑0031: Frontend Event‑Driven Architecture](../ADRs/0031-Frontend-Event-Driven-Architecture.md)
* [ADR‑0036: Collaborative Sessions and Hybrid Transport](../ADRs/0036-Collaborative-Sessions-and-Hybrid-Transport.md)
* [ADR‑0038: Backend‑Authoritative Rendering](../ADRs/0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)
* [ADR‑0039: Localisation Architecture](../ADRs/0039-Localisation-Architecture.md)
* [ADR‑0042: UI Specification Format](../ADRs/0042-UI-Specification-Format.md)
* [ADR‑0043: Frontend Settings](../ADRs/0043-Frontend-Settings.md)

## Appendix: Key Bindings

The application's keyboard bindings, one row per assigned accelerator. The source of truth is `command-catalogue` in `commands.clj` — every binding is declared there as an `:accelerator` on a command descriptor, and the menu system derives all platform behaviour from it (see [ADR‑0042](../ADRs/0042-UI-Specification-Format.md)). This table is a maintained view of that catalogue: it grows as commands gain bindings, and it is the conflict-check reference when assigning a new one.

`Cmd/Ctrl` denotes the platform shortcut modifier: Cmd on macOS, Ctrl on Windows and Linux. Rows marked *reserved* are stub commands — the binding is spoken for and the menu item exists (disabled), but the feature is inactive; per ADR‑0042, stubs stabilise menu structure and imply no feature commitment.

| Binding | Command | Menu |
|---|---|---|
| Cmd/Ctrl+N | New | File |
| Cmd/Ctrl+O | Open | File |
| Cmd/Ctrl+W | Close | File |
| Cmd/Ctrl+S | Save | File |
| Cmd/Ctrl+Shift+S | Save As | File |
| Cmd/Ctrl+P | Print *(reserved)* | File |
| Cmd/Ctrl+Z | Undo | Edit |
| Cmd/Ctrl+Shift+Z | Redo | Edit |
| Cmd/Ctrl+X | Cut *(reserved)* | Edit |
| Cmd/Ctrl+C | Copy *(reserved)* | Edit |
| Cmd/Ctrl+V | Paste *(reserved)* | Edit |
| Cmd/Ctrl+A | Select All *(reserved)* | Edit |
| Cmd/Ctrl+= | Zoom In | View |
| Cmd/Ctrl+− | Zoom Out | View |
| Cmd+M | Minimise | Window (macOS only) |
| Cmd/Ctrl+I | Instrument Library | Window |
| Cmd+, / Ctrl+, | Settings / Options | App menu (macOS) / Edit (Linux) / Tools (Windows) |
| Cmd+Q / Ctrl+Q | Quit / Exit | App menu (macOS) / File (Linux: Quit; Windows: Exit) |

Option on macOS, or Ctrl on Windows and Linux, held during a gesture is not in the catalogue, being no command's binding: on the page it makes a change in every system of the layout (§5.4), and in a drag of an instrument, a stave or a musician it makes a copy.

## Appendix: Upgrading JavaFX

Ooloi corrects some of JavaFX's faults and relies on some of its internal classes, nearly all of it on macOS. An upgrade can make a correction unnecessary, or break one without a word: a copied class that is out of date still compiles and still passes the facts about what it corrects. This appendix lists what to go through. JavaFX is version 27.0.1.1.

### Corrections That Go When JavaFX Is Fixed

| What Ooloi does | What happens without it | Where | It can go when |
|---|---|---|---|
| Its own copy of `MTLSwapChain` | Java dies as windows appear (JDK-8397888) | `frontend/src/main/java` | the bug is fixed in the new version |
| Its own copy of `MTLRTTexture` | Java dies when a window has grown (no report at OpenJDK) | `frontend/src/main/java` | the constructor no longer gives `nInitRTT` an array of the recorded size, or `initRTT` in `MetalRTTexture.m` no longer copies as many pixels as the surface has |
| On a Mac, starts Java with `-Dprism.maxTextureSize=8192` | a window over 4096 pixels stays blank, as on a 5K or 6K display (JDK-8396142) | `:jvm-opts` in `frontend/project.clj` and `shared/project.clj`, and `ooloi.shared.build` | with the option set to 1024, windows on a Retina display are drawn all the same |
| On a Mac, gives the native window the theme's background colour | the edges flicker white when a window is made larger | `follow-background!` in `window.clj` | without the call, in the dark theme, dragging a window larger shows no white |
| On an Intel Mac, uses the ES2 pipeline (`-Dprism.order=es2`) | Java dies in the Metal pipeline | the same places as the texture size | the Metal pipeline has been seen to hold there; Ooloi supports no Intel Macs |

OpenJDK plans its fixes for JDK-8397888 and JDK-8396142 for JavaFX 28. A plan is not a fix: look at the bug, and then try it. [ADR-0005](../ADRs/0005-JavaFX-and-Skija.md) §Correcting a Defect in JavaFX has the reasons for the two copies.

### What Stays, and an Upgrade Can Break

| What Ooloi relies on | For what | Held by |
|---|---|---|
| `com.sun.glass.ui.Window` and `com.sun.javafx.stage.WindowHelper`, which JavaFX does not publish | reaching the native window: its colour, and that the two hidden windows cannot take the focus | `ui-manager.window-test`, `stacking-order-robot-test` |
| Raising every window again after one is shown, because JavaFX rearranges them on macOS | the stacking order | `stacking-order-robot-test` |
| Disabling About and Settings again after a dialog is shown, because JavaFX rebuilds the native menu | the menu while a dialog is open | `modal-menu-gate-test` |
| Giving the focus back to a piece when the picker has closed, because macOS gives it to the owner | the window in front after Open | `file-menu-test` |
| NSMenuFX and JFA, which build on JavaFX's own menus | the application menu on macOS | `menus.native-test`, `modal-menu-gate-test` |

### Going Through an Upgrade

1. Read the new version's release notes, and look up the bugs named above on [bugs.openjdk.org](https://bugs.openjdk.org).
2. Change the version of `javafx-base`, `javafx-controls` and `javafx-graphics` in `shared/project.clj`, and in both places in `frontend/project.clj`: the dependencies and the `:test` profile. The backend uses no JavaFX.
3. Run `mtl-swap-chain-test` and `mtl-rt-texture-test` in both projects. Their version facts fail, as they are meant to. The comment above each says what to do with its class.
4. Compare JavaFX's two files in the old version and the new. An update release has its source in the repository of its line, such as `openjdk/jfx27u`, and a first release in `openjdk/jfx`. Where a class is still faulty, make the copy again from the new file, with the places marked `Ooloi`. Then change the version in the copy's header, in the four version facts and in the path in `metal_crash_loop.clj`.
5. Go through the first table, and remove what is no longer needed, with its tests and its documentation.
6. Run the tests in both tables and the facts that drag with the real mouse, and then the full suites of frontend and shared.
7. Build the application and look at it: several notifications at once, windows dragged larger in the dark theme, full screen, and the menus with a dialog open.
8. Change the version named in this appendix.

## Related Guides

* **[Polymorphic API Guide](POLYMORPHIC_API_GUIDE.md)** — How musical structures are exposed and manipulated through Ooloi's polymorphic command surface
* **[Timewalking Guide](TIMEWALKING_GUIDE.md)** — How musical structure is traversed and transformed
* **[gRPC Communication and Flow Control](GRPC_COMMUNICATION_AND_FLOW_CONTROL.md)** — Frontend–backend communication patterns
* **[MIDI in Ooloi](MIDI_IN_OOLOI.md)** — MIDI input for note entry, why the core produces no MIDI output, and how MIDI events flow through the frontend event bus to Flow Mode
* **[Server Architectural Guide](OOLOI_SERVER_ARCHITECTURAL_GUIDE.md)** — Complementary server architecture that the frontend executes against
* **[VPDs](VPDs.md)** — The address system used for rendering regions and invalidation

---
