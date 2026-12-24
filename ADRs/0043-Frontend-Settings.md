# ADR-0043: Frontend Settings

## Status

Implemented

## Table of Contents
- [Context](#context)
  - [Architectural Boundary](#architectural-boundary)
  - [Requirements](#requirements)
- [Decision](#decision)
  - [Architecture Overview](#architecture-overview)
  - [Setting Definitions](#setting-definitions)
  - [Validation Architecture](#validation-architecture)
  - [Validation Feedback Architecture](#validation-feedback-architecture)
    - [Uniform Closure Interface](#uniform-closure-interface)
    - [Why a failure is data rather than a message](#why-a-failure-is-data-rather-than-a-message)
    - [Error Display](#error-display)
    - [The Rejection Signal](#the-rejection-signal)
    - [s/explain-data Humanisation Path](#sexplain-data-humanisation-path)
  - [Translation Integration](#translation-integration)
  - [Storage](#storage)
  - [API](#api)
  - [Settings Registry](#settings-registry)
  - [Settings Window](#settings-window)
- [Rationale](#rationale)
  - [Single Source of Truth for Defaults](#single-source-of-truth-for-defaults)
  - [Lazy Loading Eliminates Ordering Dependencies](#lazy-loading-eliminates-ordering-dependencies)
  - [Separation from Backend Settings](#separation-from-backend-settings)
  - [Atom Over Integrant Component](#atom-over-integrant-component)
  - [Validation Pattern Consistency](#validation-pattern-consistency)
  - [Translation Key Convention](#translation-key-convention)
- [Implementation](#implementation)
- [Testing Settings-Dependent Code](#testing-settings-dependent-code)
  - [with-frontend-test-config — the Primary Wrapper](#with-frontend-test-config--the-primary-wrapper)
  - [default-settings — Registry-Derived Defaults](#default-settings--registry-derived-defaults)
  - [with-event-bus — Tests That Publish Setting Events](#with-event-bus--tests-that-publish-setting-events)
- [Consequences](#consequences)
  - [Positive](#positive)
  - [Negative](#negative)
  - [Mitigations](#mitigations)
- [Alternatives Considered](#alternatives-considered)
  - [Integrant Component](#integrant-component)
  - [Extend ADR-0016 (Backend Settings)](#extend-adr-0016-backend-settings)
  - [Property Files or JSON](#property-files-or-json)
  - [Defaults in Separate Resource File](#defaults-in-separate-resource-file)
  - [Explicit Startup Init](#explicit-startup-init)
- [Related ADRs](#related-adrs)
- [Related Guides](#related-guides)
- [Code References](#code-references)

## Context

### Architectural Boundary

[ADR-0015](0015-Undo-and-Redo.md) establishes that the backend has no application settings — only piece data. [ADR-0016](0016-Settings.md) implements per-piece, per-entity settings within piece data using `defsetting`, multimethods, VPD dispatch, and STM transactions. These are backend concerns that travel with the piece.

The frontend needs its own global settings system for application-wide preferences that persist across sessions, independent of any piece. Examples: theme selection, UI language, editor preferences.

These two systems are fundamentally different:

| | Backend ([ADR-0016](0016-Settings.md)) | Frontend (this ADR) |
|---|---|---|
| **Scope** | Per-piece, per-entity | Global, app-wide |
| **Storage** | defrecord `:settings` map, serialized with piece | EDN file on disk |
| **Lifecycle** | Lives with piece data | Persists across app sessions |
| **Mechanism** | Multimethods, VPD dispatch, STM | Atom, write-through to disk |
| **Validation** | Set, with tr-keyed choice labels or without, or predicate | Set with tr-keyed choice labels, or predicate |
| **API** | Generated `get-<name>` / `set-<name>` per setting | Generic `get-app-setting` / `set-app-setting!` |
| **UI integration** | Category, choices map with translated labels and control, for the Piece Preferences window ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §6) | Choices map with translated labels and control, for the Settings window |

### Requirements

1. **Persistence**: Settings survive application restarts
2. **Defaults**: Ship default values as a generated classpath resource, always available
3. **Validation**: Prevent invalid values at write time (enumerated choices or predicate)
4. **Translation**: Setting names, descriptions, and choice labels must be translatable ([ADR-0039](0039-Localisation-Architecture.md))
5. **Introspection**: A registry of all settings enables automatic Settings window generation
6. **Simplicity**: No component machinery — settings are global state, an atom is the honest representation
7. **Write-through**: Every change persists immediately — settings change rarely, I/O cost is negligible

## Decision

### Architecture Overview

Frontend settings use a `defonce` atom holding a map of namespaced keywords to values. Settings are lazy-loaded on first access: defaults from a generated classpath resource, overridden by the user's settings file (if it exists). Every change writes the full map to disk immediately and publishes a `:setting-changed` event on the frontend event bus ([ADR-0031](0031-Frontend-Event-Driven-Architecture.md)).

A settings registry (separate from the settings atom) holds metadata about each setting: default value, validator, and choice labels. Default values are declared in `def-app-setting` alongside validation rules. A `lein frontend-settings` build task generates the defaults resource file from these declarations — the generated file is the runtime artifact, not a hand-maintained source of truth. This registry enables the Settings window to enumerate settings by category and render appropriate controls.

### Setting Definitions

Each setting is defined using `def-app-setting` and a corresponding `tr-declare`. Default values are declared in `def-app-setting` alongside validation rules — `def-app-setting` is the single source of truth for each setting's default, validation, and UI metadata.

```clojure
(tr-declare
  {:setting.ui.theme            "Theme"
   :setting.ui.theme.desc       "Visual theme for the application"
   :setting.ui.theme.nord-dark  "Dark"
   :setting.ui.theme.nord-light "Light"})

(def-app-setting :ui/theme
  {:default :nord-dark
   :choices {:nord-dark  :setting.ui.theme.nord-dark
             :nord-light :setting.ui.theme.nord-light}})
```

Settings use namespaced keywords with the namespace as category:
- `:ui/theme` — category `:ui`, setting `:theme`
- `:editor/auto-save` — category `:editor`, setting `:auto-save`

Categories map to tabs in the Settings window.

### Validation Architecture

Two validation modes, mirroring [ADR-0016](0016-Settings.md)'s pattern:

**Choices map** — for enumerated values. The map keys are the valid values; the map values are `tr` keys for display labels. Validation is automatic (`contains?` on keys). The Settings window renders a dropdown.

```clojure
(def-app-setting :ui/theme
  {:default :nord-dark
   :choices {:nord-dark  :setting.ui.theme.nord-dark
             :nord-light :setting.ui.theme.nord-light}})
```

**Validator function** — for open-ended values. A predicate function that returns truthy for valid values. Validator-based settings include an optional `:control` key that declares the UI control type for the Settings window:

```clojure
(def-app-setting :user/email
  {:default   ""
   :validator valid-email?
   :control   :text})

(def-app-setting :editor/auto-save
  {:default   true
   :validator boolean?
   :control   :checkbox})

(def-app-setting :editor/font-size
  {:default   12
   :validator pos-int?
   :control   :number})
```

**Control type rules:**
- `:choices` present → dropdown (always; `:control` ignored if supplied)
- `:validator` + `:control` → render the declared control
- `:validator` without `:control` → text field (safe default)

Supported control types: `:text`, `:checkbox`, `:number`, `:path`. This is a small, closed set — extensible later if needed. The boolean control is a **checkbox**, not a toggle switch: it is the most compact control, a pure cljfx spec (`:check-box`, no interop), and consistent with Ooloi's uniformly dense control vocabulary. It is materialised through the `ooloi-checkbox` formatter, per ADR-0042's one-method principle (application code never uses a raw `:check-box`). Inferring control type from the predicate function (e.g. detecting `boolean?`) is unreliable because function equality is not guaranteed in Clojure; explicit declaration eliminates all ambiguity.

Invalid values throw exceptions with clear error messages, matching [ADR-0016](0016-Settings.md)'s fail-fast behaviour.

**Closed mutation surface:** `set-app-setting!` refuses to set keys that are not registered via `def-app-setting`. This ensures every writable key has validation rules and a corresponding default — no unregistered keys can enter the settings map through the public API.

### Validation Feedback Architecture

The validation architecture above defines *what* is valid. This section defines how validation errors are communicated to the user.

#### Uniform Closure Interface

Ooloi uses three distinct validation backends:

| Backend | Where | Mechanism |
|---------|-------|-----------|
| App settings (this ADR) | `def-app-setting` registry | `:choices` map or `:validator` predicate |
| Piece settings ([ADR-0016](0016-Settings.md)) | `defsetting` registry | `:choices` map or `:validator` predicate, beside a required `:category` and an optional `:control` |
| Domain records | `create-instrument`, `create-staff` | `clojure.spec.alpha` |

All three throw at their write boundary, which is right for a write and useless for an editor: a UI needs to ask whether a value *would* be accepted without suffering the consequences of its not being. Rather than each editor knowing which validation system to call, a uniform closure wraps the mechanism.

**The contract is `(fn [value] → nil | failure)`.** `nil` means valid. A failure is **data, not a message**: a map naming a `:failure` type and carrying whatever that type needs in order to be described.

```clojure
;; App setting — wraps the registry entry
(fn [value]
  (let [{:keys [choices validator]} (registry-entry setting-key)]
    (cond
      (and choices (not (contains? choices value)))
      {:failure :must-be-one-of :choices choices}  ; the map itself: the i18n keys are in it

      (and validator (not (validator value)))
      {:failure :invalid-value :value value})))

;; Domain field — wraps clojure.spec, over the value the commit would produce
(fn [value]
  (when-let [problems (seq (::s/problems (s/explain-data ::instrument/range value)))]
    {:failure :spec-violation :problems problems}))
```

**What the spec backend is handed is a value, never an entity assembled in order to be validated.** A field is put to the spec named after the attribute it writes, and a field editing part of a wider value is put to the whole of that value — a range half to the pair it would complete, since `::instrument/pitch-range` reads the low and the high together. Building a would-be record instead would be both unnecessary and impossible in the general case: an editor is mounted over the structural projection as readily as over records ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a), and a projection is a plain map holding a structural subset, missing by design the fields a record spec requires.

The closure captures its validation context at construction time. Consumers call it uniformly without knowing whether a predicate, a choices map, or a full `clojure.spec` is behind it.

#### Why a failure is data rather than a message

The same discipline [ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md) applies to open and save failures, and it earns three things here.

**A failure becomes a sentence in one place.** A single pure mapping from failure type to `tr` key serves all three backends, rather than each composing its own prose. That matters most for the spec backend, whose predicate humanisation is a growable table (below): as data, that table is part of the one mapping instead of living inside one closure while the other two build strings their own way.

**The closure is independent of the locale.** A message composed inside it would be composed at *validation* time — a moment, not a render — and so would be right only for as long as nothing changed language in between. Composing at the point of display is the rule the rest of the interface already follows for every keyed label.

**A failure becomes comparable.** A test asserts `{:failure :must-be-one-of}` rather than matching a sentence, so it says what it means, and improving the wording of a message does not break facts about validation.

#### Error Display

An editor field refuses a commit it cannot accept, and puts the field back to what it held before the edit:

1. **The field is restored, explicitly.** A field is a view of the model, and a commit does not otherwise touch it: the render that follows a write repaints it. A refused commit writes nothing, so no render follows, and without the restore the field would go on displaying text the model declined.
2. **The control plays the rejection signal** (below).
3. **`show-error-notification!` displays the failure, translated at that moment, with a `:timeout-ms` of ten seconds.** Once the field has reverted, the notification is the only remaining evidence that an edit was refused, which is why the duration is chosen rather than inherited; the dismiss timer pauses while the pointer rests on the notification.

Nothing is retained between renders: no notification id to track, no timer to clear, no `:error?` to unset later, and no per-field error map for a window to keep.

**The three steps do not all belong to the same place, and that is what `:on-reject` is for.** A control holds the node, so the restore and the signal are its: only it can put text back and fade the thing the user was looking at. Only a window holds the UI Manager a notification needs, and giving one to a leaf would drag a component reference down the tree from every window that mounts a field. So the formatter takes `:validate`, and when a commit is refused it restores, signals, declines to call `:on-commit`, and hands the failure to `:on-reject` — a callback written beside `:on-commit`, from the same scope, which dispatches the refusal as an event the mounting window answers with the manager it already holds.

The division follows from what each side can reach rather than from preference, and it is what lets one editor serve two windows that hold their data quite differently: what a refusal *means* is decided by whichever window mounted the field.

Focus is left alone. The field holds a valid value once it has been restored, so there is nothing to keep the user in it for, and keeping them there would contradict the rule the interface is built on — Ooloi never freezes and never boxes you in ([ADR-0042](0042-UI-Specification-Format.md) §Calm).

**This is the whole of it, and it holds in every window.** A dialog assembling a value that does not yet exist — the Connect dialog's host and port — behaves exactly as an instrument's name does: the refused value goes back, the control says so, and the notification says why. No action is blocked and no button is disabled. A second set of rules for one window would be a second interface to learn, and disabling the way out of a dialog is precisely the boxing-in the interface refuses.

Validation therefore runs at the commit, never at the keystroke. A field is asked whether the value would be accepted at the moment the user says they are done with it, and not before — which is also the only moment at which the question has an answer. A value under construction is not a value: an email address is invalid at every keystroke but the last, and a port is not a port until its digits are all there. A field that judged each keystroke could not be typed into.

`:error?` marks the one kind of invalidity this does not reach: **a control displaying a value it did not produce** — a setting read from a file written by another build, which the load path preserves without validating (§Storage). Nothing was refused there, so there is nothing to put back, and the state stands until the user changes it.

`:error? true` applies `styles/error-style`, a Category 1 lookup variable cascade redefining the background, foreground and border tokens on the control's subtree so AtlantaFX's multi-stop painting keeps its simulated border while showing danger colours. Three slots, because a value that is both displayed and invalid is wrong in every part of the control that can say so.

**A persistent error notification remains the tier for a failure that is not transient** — a file that will not open, a connection that will not establish. The user has nothing to correct in place, so the notification waits until it is dismissed.

This uses existing infrastructure with no new UI components. A future refinement may anchor messages to the field itself for stronger spatial association; the closure interface stays as it is, and only the consumer changes.

#### The Rejection Signal

A refused commit is signalled on the control itself, because the notification sits at the edge of the screen and does not say which field was refused.

The control's face and border fade to the danger tokens and back — in over 300 ms, out over ten seconds. The foreground is left untouched: the value on display is valid again once the field has been restored, and a text field's foreground is the user's own text while a checkbox's is the field's name, so colouring either would say something untrue.

The mechanism is the cascade `error-style` uses, with two slots interpolated rather than fixed. JavaFX interpolates neither an inline style string nor a CSS colour, so the danger and background tokens are resolved to concrete colours and the interpolated pair is written into the cascade as the animation runs.

Its pace follows [ADR-0042](0042-UI-Specification-Format.md) §Calm, which separates what arrives of its own accord from what answers a user act: the entrance takes the prompt curve that focus gain takes, the withdrawal the slow one every unbidden arrival takes. A refused commit answers a user act, so it arrives promptly; nothing demands acknowledgement, so it withdraws slowly. The signal is a fade, never a flash.

Every form control carries it — text field, numeric field, combo box, spinner and checkbox — since a validator may reject a combination of fields rather than a single value, and any of them can be the control that was edited when it does.

#### `s/explain-data` Humanisation Path

For spec-validated domain records (instruments, staves), `s/explain-data` provides structured failure information:

- `:in` — which field failed (e.g. `[:number]`, `[:range]`)
- `:val` — the rejected value
- `:pred` — the predicate that failed (e.g. `pos-int?`, `hz<=`)

The `:pred` values fall into a small, closed set that can be mapped to `tr` keys incrementally:

| Predicate | Translation key |
|-----------|----------------|
| `pos-int?` | `:validation.must-be-positive-integer` |
| `string?` | `:validation.must-be-text` |
| `hz<=` | `:validation.low-must-not-exceed-high` |
| `valid-families` | `:validation.must-be-valid-family` |
| `valid-clef-set` | `:validation.must-be-valid-clef` |

This table is part of the one failure-to-`tr`-key mapping described above, not a second mechanism inside the spec closure: the closure returns the problems as data, and they are humanised where every other failure type is. An unmapped predicate falls back to `(str pred)`, and the table grows as translations are added. `s/nilable` fields produce two problems per failure — the predicate branch and a nil branch — and the nil branch is dropped, since it says only that the field is not permitted to be absent, which is never the thing the user got wrong.

### Translation Integration

All user-facing strings follow [ADR-0039](0039-Localisation-Architecture.md). Translation keys use a convention derived from the setting keyword:

| Purpose | Convention | Example |
|---------|-----------|---------|
| Setting name | `:setting.<category>.<name>` | `:setting.ui.theme` |
| Description | `:setting.<category>.<name>.desc` | `:setting.ui.theme.desc` |
| Choice label | `:setting.<category>.<name>.<value>` | `:setting.ui.theme.nord-dark` |
| Category tab | `:setting-category.<category>` | `:setting-category.ui` |

Every key a setting can produce is declared in a `tr-declare` ([ADR-0039](0039-Localisation-Architecture.md) invariant 7). That is the whole of the requirement: how a call site assembles the keyword is beside the point, and the settings windows do assemble theirs — `:setting.<category>.<name>` and its `.desc` sibling are built from the setting's own namespace and name. The scanner finds those keys in the `tr-declare`, never at the call site, which is exactly the data-driven case it is built to tolerate.

### Storage

**Defaults resource:** `shared/resources/app-settings/defaults.edn`
- **Generated** by `lein frontend-settings` from `def-app-setting` declarations — not hand-maintained
- Ships with the application, always available via `io/resource`
- Accessible from shared tests
- Contains the complete default settings map

```edn
;; GENERATED — do not edit. Run: lein frontend-settings
{:ui/theme :nord-dark}
```

**User settings file:** Platform-specific via `platform/get-platform-directory`
- Path: `~/.ooloi/app-settings/settings.edn` (Unix/macOS) or `%APPDATA%/Ooloi/app-settings/settings.edn` (Windows)
- Created on first setting change (not on startup)
- Contains the **complete effective settings map** — not a diff or overlay
- The file is replaced in its entirety on every write

**Merge strategy:** Defaults loaded from resource, then overridden by user file. This merge is necessary to pick up new settings added in future versions — the user file from an older version won't contain them.

**Forward compatibility:** Unknown keys in the user file are preserved unconditionally. Validation applies only to `set-app-setting!` calls, never on load. The load path does not reject or drop any keys, ensuring that a newer version's settings file remains readable by an older version.

**Write-through:** Every `set-app-setting!` call writes the full settings map to disk immediately, atomically. Settings change rarely (user toggles a preference); the I/O cost is negligible. The write goes through `ooloi.shared.ops.atomic-io`, which stages the new content in a sibling temp file and moves it over the target, so a crash mid-write cannot corrupt the settings file — the previous version remains intact until the move completes. That writer is not specific to settings: **every file Ooloi writes into the platform directory goes through it**, whatever its format. The criterion is not the serialisation but the value of what is already there — a file whose previous contents are irreplaceable and whose truncation harms the next read earns staging, which is why it covers the window registry, the session list, the tile states, the piece catalogue, the instrument library, the TLS certificate and key, and the bundled locale files as well as this one.

### API

Module: `frontend/src/main/clojure/ooloi/frontend/app_settings.clj`

```clojure
;; Read a setting (lazy-loads on first access)
(get-app-setting :ui/theme)    ; => :nord-dark

;; Write a setting (validates, updates atom, writes to disk, publishes event)
(set-app-setting! :ui/theme :nord-light)

;; Register a setting definition (called at namespace load time)
(def-app-setting :ui/theme
  {:default :nord-dark
   :choices {:nord-dark  :setting.ui.theme.nord-dark
             :nord-light :setting.ui.theme.nord-light}})
```

**Event integration:** Every `set-app-setting!` call publishes a `{:type :setting-changed :key <key> :old-value <old> :new-value <new> :timestamp <ms>}` event to the `:app-settings` category on the frontend event bus ([ADR-0031](0031-Frontend-Event-Driven-Architecture.md)). The UI Manager subscribes to this category and dispatches reactions — e.g. a theme change triggers `apply-theme-to-all!`, a locale change calls `tr/set-locale!` then refreshes all registered renderer atoms.

**Lazy loading:** Settings are loaded on first `get-app-setting` or `set-app-setting!` call, not at an explicit startup point. This eliminates ordering dependencies in the startup sequence. The load itself is a pure EDN file read with no dependency on i18n or other infrastructure — so even if `:ui/language` is an app setting, the i18n system can safely call `get-app-setting` during `set-locale!` without circular dependencies.

**Thread safety:** First access can occur from multiple threads simultaneously (e.g. UI thread + i18n init). The lazy load uses a `delay` to guarantee exactly-once evaluation: the `delay` performs the merge of defaults and user file, and the settings atom is initialized from the realized delay. The `delay` is thread-safe by JVM guarantee — concurrent derefs block until the single evaluation completes. Settings load exactly once with no interleaved partial state.

`def-app-setting` is a function, not a macro. It performs a `swap!` into the registry atom — no code generation is needed (unlike [ADR-0016](0016-Settings.md)'s multimethod generation). A macro could theoretically provide compile-time validation that referenced tr keys exist, but this would create a build-time dependency on the i18n scanner that doesn't exist in that direction. The existing build-time i18n verification already catches missing keys separately.

### Settings Registry

A `defonce` atom holding metadata for all registered settings, including defaults, as a vector of pairs in declaration order:

```clojure
[[:ui/theme         {:default :nord-dark
                     :choices {:nord-dark  :setting.ui.theme.nord-dark
                               :nord-light :setting.ui.theme.nord-light}}]
 [:user/email       {:default   ""
                     :validator valid-email?
                     :control   :text}]
 [:editor/auto-save {:default   true
                     :validator boolean?
                     :control   :checkbox}]]
```

It is a vector and not a map because a tab shows its settings in the order they are declared, which a map does not keep. Declaring a key again replaces its entry in place, so reloading a namespace reorders nothing.

Every `def-app-setting` call populates the registry with the default value, validation rules, and UI metadata. Since defaults and validation come from the same declaration, they cannot diverge.

The registry enables:
- **Settings window generation**: enumerate all settings, group by category (keyword namespace), render appropriate controls (dropdown for choices, declared control type for validators)
- **Validation**: `set-app-setting!` looks up the validator/choices from the registry
- **Reset to default**: the Settings window reads the `:default` from the registry
- **Defaults resource generation**: `lein frontend-settings` extracts `:default` values from the registry to produce the classpath resource

### Settings Window

The settings registry provides everything needed to generate a Settings window:

- **Tabs**: one per category (`:ui`, `:editor`, etc.), labels via `tr` with convention `:setting-category.<category>` (e.g. `(tr :setting-category.ui)`)
- **Controls**: deterministic mapping from registry metadata:
  - `:choices` → dropdown (always)
  - `:validator` + `:control :text` → text field
  - `:validator` + `:control :checkbox` → checkbox
  - `:validator` + `:control :number` → text field, with the typed string coerced (see below)
  - `:validator` + `:control :path` → path picker
  - `:validator` + no `:control` → text field (default)

  **What makes a field numeric is the default's type, not `:control`.** The Settings window
  reads the setting's declared default and treats a `number?` default as numeric throughout —
  in how the committed string is coerced, in how the row is laid out, and in which control it
  holds. Coercion looks at the same fact: an integer default means the text is parsed as a
  `Long`, and anything else is passed through unchanged. So a setting whose default is a number
  behaves numerically whether or not it declares `:control :number`, and `:number` renders no
  differently from a plain text field — the declaration states intent and reserves the hook, and
  nothing more. A parse failure yields `nil`, which the validator then rejects.

- **Row shape and control follow that same fact.** A **numeric** default gets the choice-row
  shape: the description on the left, capped at `:max-width 480.0`, and the control in the
  right-hand column that cap creates — level with every ComboBox in the window. Its control is
  `ooloi-dense-numeric-field`, six columns wide, carrying `:min-width :use-pref-size` so that an
  enclosing HBox cannot compress it below the width that shows its value. That floor is not
  decoration: a preferred width is only a hint, and without it a narrow window shrinks the field
  to its own padding — measured at 24 pixels — leaving a control that is present and focusable
  and displays no digit at all. Any **other** default gets the description on its own line with a
  full-width `ooloi-dense-text-field` beneath it, since a hostname or an email address needs the
  room. Because layout, control and coercion all read the same declared default, they cannot
  drift apart; adding a setting whose default is a number requires no layout decision at all.
- **Labels**: setting name via `(tr :setting.ui.theme)`, description via `(tr :setting.ui.theme.desc)`. Description Labels render with `:wrap-text true` and `:max-width 480.0` so long descriptions (a sentence or two) break to multiple lines instead of stretching the row beyond the scroll-pane viewport. New settings must keep this — a setting whose description Label omits `:wrap-text` widens the row to its single-line preferred width and defeats the scroll-pane's `:fit-to-width true` constraint.
- **Choice labels**: `(tr :setting.ui.theme.nord-dark)` → "Dark"
- **Validation feedback**: a field is validated when it commits, through the uniform closure interface (see [Validation Feedback Architecture](#validation-feedback-architecture)). A refused commit restores the field to the value it held before the edit, plays the rejection signal, and raises an error notification that expires.

The Settings window is implemented in `app_settings_window.clj` (`frontend/src/main/clojure/ooloi/frontend/ui/app/app_settings_window.clj`), consuming the registry to generate the UI automatically. It follows the content builder pattern ([ADR-0042](0042-UI-Specification-Format.md)): a private `build-full-content-spec` returns a cljfx description map for the complete window content, and `show-app-settings!` (public) handles lifecycle via the UI Manager.

What the user sees is not described in that namespace. The row and the tabbed surface holding the rows are shared components — `ooloi-setting-row` and `ooloi-setting-tabs` — mounted equally by the Piece Preferences window ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §6), so the two settings surfaces are one implementation and cannot drift apart in appearance. The bar beneath, `ooloi-setting-button-bar`, is mounted by this window alone. What stays with this window is what is its own: which settings exist and how they are grouped, how its `tr` keys are derived, what a setting's current value and default are, and what writing one means. Each tab holds a ScrollPane of setting rows — a Tile with a ComboBox for choices, a Tile with a TextField for validator-based settings — each with a per-field reset button; the bar beneath provides Reset All Defaults, scoped to the tab being shown, and an OK button that does nothing but close the window.

**The OK button is here because Reset All is.** A destructive batch invites a deliberate way out of the window that follows it, so the two belong together. A settings surface offering no Reset All needs neither, which is why the Piece Preferences window has no bar at all: its per-field reset is the only reset it offers, and in a window where every change takes effect as it is made there is nothing for an OK button to do.

The builder is a **pure function of the window's state**, which is what keeps it evaluable as ordinary data. The window remembers which of its tiles are open and which tab it was showing, and reads both **once, as it opens**, into that state — never on the render path, since the builder runs once per setting on every render pass and a read there would be a file read per row per pass. Neither belongs in the window's geometry record: they are kept under the window's own scope, beside the Instrument Library's and the one shared by every Piece Preferences window ([Frontend Architecture Guide §3.5](../guides/FRONTEND_ARCHITECTURE_GUIDE.md)). What is stored for the tab is the **category** — the namespace of the setting's keyword, carried as a keyword — and never its translated label: the surface orders its tabs by that label, so a stored label would stop matching the moment the interface language changed, and the window would silently fall back to the first tab.

## Rationale

### Single Source of Truth for Defaults

Each setting's default value is declared exactly once, in its `def-app-setting` call. The classpath resource file is generated from these declarations by `lein frontend-settings` — it is a build artifact, not a source of truth. This eliminates the risk of divergence between declaration and resource: there is only one declaration site. This mirrors [ADR-0016](0016-Settings.md)'s pattern where `defsetting` declares the default inline.

### Lazy Loading Eliminates Ordering Dependencies

Settings are loaded on first access, not via an explicit init call. This eliminates startup ordering concerns entirely. In particular, since `:ui/locale` is an app setting, the i18n system can read it during `set-locale!` without requiring settings to be loaded before `init-locales!`. The load is a pure EDN file read — no dependency on i18n, JavaFX, or any other infrastructure.

### Separation from Backend Settings

[ADR-0016](0016-Settings.md) provides per-piece, per-entity settings using multimethods, VPD dispatch, and STM transactions. These are fundamentally different concerns: piece settings travel with musical data and use backend machinery; app settings are global user preferences persisted locally. Combining them would obscure both systems and violate the boundary established by [ADR-0015](0015-Undo-and-Redo.md).

### Atom Over Integrant Component

Application settings are inherently global state. Wrapping them in an Integrant component would add dependency injection ceremony without changing their nature. An atom is the honest representation — it is what it is, with no lifecycle pretence.

### Validation Pattern Consistency

The two-mode validation (set-based, predicate-based) mirrors [ADR-0016](0016-Settings.md)'s proven pattern. Frontend adds translated choice labels for UI rendering — a natural extension that the backend doesn't need because it has no user-facing settings UI.

### Translation Key Convention

The `setting.<category>.<name>` convention enables systematic key derivation while keeping all keys as literals in source (satisfying [ADR-0039](0039-Localisation-Architecture.md) invariant 7). The build-time scanner finds keys in `tr-declare` maps; runtime `tr` calls use keys from the registry (variables, silently skipped by scanner — this is the intended data-driven pattern documented in ADR-0039).

## Implementation

The frontend settings system is implemented in `frontend/src/main/clojure/ooloi/frontend/app_settings.clj` with:

- `def-app-setting` — registers setting metadata (default, choices/validator) in the registry
- `get-app-setting` — reads from settings atom; lazy-loads on first call
- `set-app-setting!` — validates, updates atom, writes to disk, publishes `:setting-changed` event

Default values are declared in `def-app-setting` and extracted into `shared/resources/app-settings/defaults.edn` by the `lein frontend-settings` build task. User settings are stored separately, in `settings.edn` under the platform-specific directory via `platform/get-platform-directory "Ooloi" "app-settings"`. The two files are distinct: `defaults.edn` is generated and lives on the classpath, `settings.edn` is the user's and lives on disk.

**The extraction is not optional.** `get-app-setting` reads the merge of those two files, not the registry, so a setting declared in `def-app-setting` without regenerating `defaults.edn` reads as `nil` at runtime — a failure that surfaces far from its cause, in whatever code consumes the setting. Run `lein frontend-settings` in the same change that adds the declaration.

The Settings window (`app_settings_window.clj`) consumes the registry to generate UI controls automatically, following the content builder pattern (ADR-0042). `system.clj` maps the `:ui/show-app-settings` action handler to a one-line delegation to `show-app-settings!`.

## Testing Settings-Dependent Code

Tests that exercise code reading or writing app settings must isolate three categories of global state: the platform directory, the settings atoms, and the locale. The `util.frontend` test namespace provides the standard toolkit.

### `with-frontend-test-config` — the Primary Wrapper

```clojure
(with-frontend-test-config {:ui/theme :nord-dark}
  (th/with-ui-manager [mgr]
    (tr/set-locale! :en-GB)   ; must set after UI Manager init — it reads OS locale on init
    ...))
```

Pass a settings override map merged onto `(default-settings)`. Pass `{}` to use all registry defaults. `with-frontend-test-config` composes `util.common/with-test-platform-directory` — which redirects the platform directory to a temp location — and layers frontend state isolation on top: it snapshots and restores the settings atoms, rebinds `load-defaults` to return the controlled map, and saves/restores `tr/current-locale`. Combine with `with-ui-manager` for any test that also needs a UI Manager — never use raw `ig/init-key`/`ig/halt-key!` boilerplate.

### `default-settings` — Registry-Derived Defaults

```clojure
(th/default-settings)  ; => {:ui/theme :nord-dark, ...all registered settings at defaults}
```

Returns a map of every registered setting at its declared default, derived from the live registry. When a new `def-app-setting` is added, `default-settings` picks it up automatically — **provided the namespace that declares it has been loaded**. `def-app-setting` registers a setting as a load-time side effect, so the registry contains only settings whose declaring namespace has been required, directly or transitively. A test that relies on `with-frontend-test-config {}` to serve a setting's default must therefore require that namespace: a test exercising the Instrument Library's `:instrument-library/language-filter`, for instance, needs `[ooloi.frontend.settings.instrument-library]` (a side-effecting require, no alias). Omit it and the setting is absent from the registry when the namespace runs alone — `get-app-setting` returns nil, the code under test sees no default, and the failure hides in the full suite (another namespace loads the setting) while surfacing only when the test runs standalone. Always use `(merge (th/default-settings) overrides)` rather than hand-writing a settings map — hand-written maps silently omit new settings, causing nil-reference failures in production code that reads them. The correct response when a test breaks because a new setting was added is to ensure `default-settings` is used, not to add nil-guards to production code.

### `with-event-bus` — Tests That Publish Setting Events

`set-app-setting!` publishes a `:setting-changed` event only when the new value differs from the stored value, and only when an event bus has been wired in via `init-event-bus!`. Tests that exercise this event path must use `with-event-bus`:

```clojure
(with-frontend-test-config {}
  (with-event-bus
    (set-app-setting! :ui/theme :nord-light)  ; triggers :setting-changed event
    ...))
```

Tests that only call `get-app-setting` do not need `with-event-bus`.

## Consequences

### Positive

1. **Simple and honest**: Global state in an atom — no unnecessary machinery
2. **Persistent**: Settings survive restarts via write-through EDN
3. **Introspectable**: Registry enables automatic Settings window generation
4. **Translatable**: Full i18n integration for names, descriptions, and choice labels
5. **Validated**: Invalid values prevented at write time
6. **Consistent**: Validation patterns mirror [ADR-0016](0016-Settings.md) (set/predicate)
7. **Accessible**: Defaults on classpath, available from all test suites
8. **Forward-compatible**: Unknown keys in user file preserved across upgrades
9. **No ordering dependencies**: Lazy loading eliminates startup sequence constraints
10. **Single source of truth**: Default values declared once in `def-app-setting`, resource file generated
11. **Event-driven reactions**: Setting changes publish to frontend event bus, enabling decoupled responses

### Negative

1. **Global mutable state**: Atom is accessible from anywhere — no dependency injection discipline
2. **Full file rewrite**: Every setting change rewrites the entire file (acceptable for small files)
3. **Lazy load timing**: First access incurs file I/O (negligible for small EDN files)

### Mitigations

1. Global state is the honest representation of app settings — injection would add ceremony without benefit
2. Settings files are small (tens of entries); full rewrite is negligible I/O
3. First-access load is a single small file read; subsequent accesses are pure atom derefs

## Alternatives Considered

### Integrant Component

Wrap settings in an Integrant component with init/halt lifecycle.

**Rejected because:**
- Settings are inherently global — component wrapping adds ceremony without changing the nature
- Every module reading a setting would need the component injected as a parameter
- The lifecycle is trivial (load a file, keep an atom) — doesn't warrant component machinery
- Existing pattern (`theme.clj` uses `defonce` atom) works well

### Extend ADR-0016 (Backend Settings)

Add frontend settings to the existing backend settings ADR.

**Rejected because:**
- Fundamentally different systems: per-piece vs global, STM vs atom, VPD vs plain map
- [ADR-0016](0016-Settings.md) explicitly states it applies "exclusively to piece data entities"
- Merging would obscure both systems
- Different validation needs (backend has no UI, frontend needs translated choice labels)

### Property Files or JSON

Use standard Java properties or JSON instead of EDN.

**Rejected because:**
- EDN is native to Clojure — no conversion needed
- EDN preserves keywords, which are the setting keys
- Consistent with existing persistence patterns (window state uses EDN)
- EDN supports all Clojure data types without custom serialization

### Defaults in Separate Resource File

Maintain default values in a hand-edited resource file (`settings.edn`), separate from `def-app-setting` declarations.

**Rejected because:**
- Creates two locations where developers must look to understand a setting (definition + resource file)
- Risk of divergence: a developer adds `def-app-setting` but forgets to update the resource file (or vice versa)
- Generating the resource file from `def-app-setting` declarations eliminates this class of error entirely
- `def-app-setting` with `:default` mirrors [ADR-0016](0016-Settings.md)'s `defsetting` pattern — consistency across the codebase

### Explicit Startup Init

Require `load-app-settings!` call in system.clj startup sequence.

**Rejected because:**
- Creates ordering dependency: settings must load before any consumer
- If `:ui/language` is a setting, i18n init must happen after settings init
- Lazy loading eliminates this constraint entirely
- First-access load is a negligible cost for small EDN files

## Related ADRs

- [ADR-0015: Undo and Redo](0015-Undo-and-Redo.md) — Establishes that backend has no application settings; user preferences managed by frontend
- [ADR-0016: Settings](0016-Settings.md) — Backend per-piece entity settings; validation pattern (set/predicate) borrowed here
- [ADR-0039: Localisation Architecture](0039-Localisation-Architecture.md) — Translation integration, `tr`/`tr-declare` API, literal key constraint
- [ADR-0031: Frontend Event-Driven Architecture](0031-Frontend-Event-Driven-Architecture.md) — Frontend event bus; `set-app-setting!` publishes `:setting-changed` events
- [ADR-0042: UI Specification Format](0042-UI-Specification-Format.md) — Window patterns for Settings window implementation

## Related Guides

- [ADR-0044: MIDI Input Library and Boundary Architecture](0044-MIDI-Input-Library-and-Boundary-Architecture.md) — Device selection persistence via `def-app-setting` is cited in ADR-0044 as a consequence of the MIDI input architecture
- [MIDI in Ooloi](../guides/MIDI_IN_OOLOI.md) — MIDI device selection is stored as `:midi/input-device-id` in the frontend settings system; the Settings window auto-generates a dropdown populated with currently available physical input devices

## Code References

- `frontend/app_settings.clj` — Settings system implementation
- `frontend/ui/app/app_settings_window.clj` — Settings window (content builder pattern, ADR-0042)
- `shared/resources/app-settings/defaults.edn` — Generated defaults resource (produced by `lein frontend-settings`)
- `frontend/ui/core/theme.clj` — Theme module consuming settings
- `shared/platform.clj` — Platform-specific directory paths
- `frontend/ui/core/persistence.clj` — Existing EDN persistence pattern
- `shared/test/util/frontend/util/frontend.clj` — Test isolation infrastructure: `with-frontend-test-config`, `default-settings`, `with-event-bus`
