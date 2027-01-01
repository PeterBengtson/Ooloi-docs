# Ooloi Shared Source Directory

This is the developer reference for the Ooloi shared library — the core of the system that both
frontend and backend build on. It covers architecture, data models, namespace organisation, code
conventions, invariants, and testing. Whether you are working on shared models, backend operations,
or tracing a production code path, this is the starting point.

## Table of Contents

- [Project Architecture](#project-architecture)
- [Directory Structure](#directory-structure)
  - [Key Directories](#key-directories)
- [Data Model](#data-model)
- [Core Data Flow](#core-data-flow)
- [Namespace Organisation: How to Import](#namespace-organisation-how-to-import)
  - [Quick Start](#quick-start)
  - [Most Important Namespaces](#most-important-namespaces)
  - [Frontend and Backend Usage](#frontend-and-backend-usage)
  - [Decision Tree: Which Namespace to Use?](#decision-tree-which-namespace-to-use)
- [Architectural Invariants](#architectural-invariants)
- [Adding New Multimethods](#adding-new-multimethods)
- [Unified gRPC Architecture](#unified-grpc-architecture)
- [Code Conventions](#code-conventions)
- [Testing Infrastructure](#testing-infrastructure)
- [Build & Test Commands](#build--test-commands)
- [Deeper Topics](#deeper-topics)

## Project Architecture

Ooloi is a three-project repository:

```
Ooloi/
├── shared/     # Core models, traits, interfaces, predicates — consumed by both backend and frontend
├── backend/    # Server, piece management, complex operations
└── frontend/   # UI components, rendering, user interaction
```

**The shared project is the core library.** It contains the complete Ooloi data model, all
multimethods, predicates, and operations. Both backend and frontend are consumers — they add
capabilities on top of what shared defines, but the shared code is where all musical and visual
data structures live.

**Combined app entry point**: `shared/src/app/clojure/ooloi/shared/system.clj` is the production
entry point for the combined desktop application. It orchestrates startup, wires all action handlers
(windows, menus, lifecycle events), and connects all component events.
`frontend/src/main/clojure/ooloi/frontend/system.clj` is a **test harness only** — it mirrors the
frontend portion of `combined-config` so the frontend project's own test suite can exercise component
lifecycle in isolation. It is not deployed as an application (the frontend project has no `:main`
entry). When tracing production code paths for windows, menus, and startup, always look in
`shared/system.clj` first.

## Directory Structure

```
shared/src/main/clojure/ooloi/shared/
├── api.clj                   ; Unified API entry point for all shared contracts and operations
├── async.clj                 ; Waiting for a condition an atom is about to satisfy
├── build.clj                 ; Build and packaging utility
├── collaboration.clj         ; Read helpers over the combined-app system map for collaboration
├── config.clj                ; Data-driven CLI argument, environment and default resolution
├── hierarchy.clj             ; Shared type hierarchy and dispatch values
├── interfaces.clj            ; Shared multimethod interface contracts
├── platform.clj              ; Cross-platform directory and path management
├── predicates.clj            ; Shared predicate functions (musical?, visual?, etc.)
├── srv_client.clj            ; Dynamic var holding the current gRPC client for SRV/* calls
├── components/               ; Integrant components owned by shared
│   └── thread_pool.clj       ; The application-wide Claypoole pool
├── fmt/                      ; Notation formatting
│   └── remembered_alterations.clj ; Determines when accidentals should be printed
├── grpc/                     ; gRPC infrastructure
│   ├── clojure_conversion.clj ; Context-free Clojure ↔ internal map conversion
│   ├── protobuf_bridge.clj   ; Internal map ↔ Java protobuf objects
│   ├── service_builder.clj   ; ServerServiceDefinition builder for Clojure-native handlers
│   ├── transport.clj         ; Marshallers for in-process and network communication
│   ├── tls.clj               ; TLS certificate management for client and server
│   ├── headers.clj           ; gRPC metadata constants and context management
│   └── errors.clj            ; Connection-error classification for the client
├── i18n/                     ; Localisation
│   ├── tr.clj                ; Localisation infrastructure
│   └── verify.clj            ; Build-time completeness and plural integrity verification
├── models/                   ; **Complete Data Model**
│   ├── core.clj              ; Model core and macro system
│   ├── musical/              ; Musical data models
│   │   ├── piece.clj         ; Piece - root musical container
│   │   ├── musician.clj      ; Musician - performer representation
│   │   ├── instrument.clj    ; Instrument - musical instrument definition
│   │   ├── staff.clj         ; Staff - stave representation
│   │   ├── voice.clj         ; Voice - voice within stave
│   │   ├── measure.clj       ; Measure - musical measure
│   │   ├── pitch.clj         ; Pitch - musical pitch
│   │   ├── chord.clj         ; Chord - multiple simultaneous pitches
│   │   ├── rest.clj          ; Rest - musical rest
│   │   ├── tuplet.clj        ; Tuplet - rhythmic grouping
│   │   ├── tremolando.clj    ; Tremolando - rapid alternation
│   │   ├── grace.clj         ; Grace - ornamental notes
│   │   ├── key_signature.clj ; KeySignature - key signature representation
│   │   ├── time_signature.clj ; TimeSignature - time signature representation
│   │   └── attachments/      ; Musical attachments
│   │       ├── articulation.clj ; Articulation markings
│   │       ├── dynamic.clj   ; Dynamic markings (forte, piano, etc.)
│   │       ├── glissando.clj ; Glissando markings
│   │       ├── hairpin.clj   ; Hairpin crescendo/diminuendo
│   │       ├── ottava.clj    ; Octave displacement markings
│   │       ├── slur.clj      ; Slur markings
│   │       └── tie.clj       ; Tie markings
│   └── visual/               ; Visual layout models
│       ├── layout.clj        ; Overall layout configuration
│       ├── page_view.clj     ; Page layout view
│       ├── system_view.clj   ; System layout view
│       ├── staff_view.clj    ; Staff layout view
│       └── measure_view.clj  ; Measure layout view
├── ops/                      ; **Complete Operations**
│   ├── access.clj            ; Structure access using VPD addressing
│   ├── accidental_maps.clj   ; Letter-aware accidental maps
│   ├── accidentals.clj       ; Accidental vocabulary, keyword and cent representations
│   ├── attachment_resolver.clj ; Attachment resolution via data-only registry
│   ├── change_detection.clj  ; Change detection at the single VPD write funnel
│   ├── changes.clj           ; ChangeSet management for time sigs, key sigs, tempos
│   ├── clone.clj             ; Generic depth-bounded cloning for structural entities
│   ├── event_subscription.clj ; Subscriptions for real-time collaborative notifications
│   ├── filesystem.clj        ; Backend filesystem-operations contract
│   ├── has_music.clj         ; VPD-scoped has-music? implementation
│   ├── instrument_library.clj ; Instrument library interface implementations
│   ├── numbering.clj         ; Automatic semantic numbering
│   ├── persistence.clj       ; Nippy-based persistence for musical structures
│   ├── piece_ref.clj         ; Piece reference resolution for shared contexts
│   ├── pitches.clj           ; Pitch string parsing and normalization
│   ├── rhythm.clj            ; Duration and rhythm processing utilities
│   ├── text.clj              ; Text processing (pluralization, singularization)
│   ├── time.clj              ; Epoch-relative timestamp utilities
│   ├── timewalk.clj          ; Push-based transducer traversal of piece structure
│   ├── undo.clj              ; Undo/redo interface implementations
│   ├── vpd.clj               ; VPD operations and addressing utilities
│   └── vpd_write.clj         ; The single funnel for writes at a VPD, and what an operation is wrapped in
├── platform/                 ; Confined native interop
│   └── macos_alias.clj       ; Resolves a Finder alias file to its target
├── smufl/                    ; SMuFL font support
│   └── metadata/             ; Glyph names, ranges and classes (JSON)
├── specs/                    ; Test data generation
│   └── generators.clj        ; Test data generators for all models
└── traits/                   ; **All Behavioral Traits**
    ├── attachment.clj        ; Attachment behavior trait
    ├── has_items.clj         ; Collection behavior trait
    ├── rhythmic_item.clj     ; Rhythmic behavior trait
    ├── structural.clj        ; Structural trait backing the Piece Window
    ├── takes_attachment.clj  ; Attachment acceptance trait
    └── transposable.clj      ; Transposition behavior trait
```

**⚡ CRITICAL**: This IS the complete Ooloi system. Frontend and backend are consumers that use
this unified data model and API — no separate representations exist.

### Key Directories

**Core System Files:**
- `api.clj` - Public API surface; re-exports everything interned by `models/core.clj`
- `hierarchy.clj` - Shared type hierarchy and dispatch values
- `interfaces.clj` - Complete multimethod interface definitions
- `predicates.clj` - All type checking functions

**Complete Data Model:**
- `models/` - All Ooloi data structures (musical and visual)
  - `core.clj` - Model core and macro generation; also the system assembly layer, interning every
    `interfaces` var tagged `:api`/`:vpd-category`. This is the namespace imported with `:refer :all`
  - `musical/` - Complete musical data model (piece, musician, instrument, etc.)
  - `visual/` - Complete visual layout model (layout, views, etc.)

**Complete Operations:**
- `ops/` - All Ooloi operations and algorithms
  - `timewalk.clj` - Musical structure traversal
  - `attachment_resolver.clj` - Attachment resolution
  - All other operations used by both frontend and backend

**System Infrastructure:**
- `grpc/clojure_conversion.clj`, `grpc/protobuf_bridge.clj` - gRPC conversion layers
- `specs/generators.clj` - Test data generation for all models
- `traits/` - All behavioral mixins used across the system

## Data Model

Ooloi uses the following unified tree structure for all musical elements (used identically by
frontend and backend):

```
Piece
├── musicians
│   └── instruments
│       └── staves
│           └── measures
│               └── voices
│                   └── items (Pitch, Chord, Rest, Tuplet, Tremolando, Grace, etc.)
└── layouts
    └── page-views
        └── system-views
            └── staff-views
                └── measure-views
                    ├── glyphs
                    └── curves
```

The entire structure is always a pure tree, making serialization and deserialization
straightforward. Cross-references are implemented as ID references, not pointers. IDs are lazily
assigned to objects as needed.

**Model-specific operations**: Each model file contains the most basic operations for that model,
such as adding and deleting nested items. More complex or abstract operations (formatting,
traversal) are placed in the `ops/` directory.

## Core Data Flow

The shared system files have a strict dependency ordering that must never be violated:

```
predicates.clj → interfaces.clj → models/musical|visual/*.clj → models/core.clj → api.clj
```

Each layer may only depend on layers to its left:

- `predicates.clj` — pure predicate functions, no model dependencies
- `interfaces.clj` — multimethod declarations using predicates for dispatch; no model implementations
- `models/*.clj` — data structures and model-specific implementations; may use interfaces and predicates
- `models/core.clj` — assembles the complete system; imports and re-exports everything
- `api.clj` — public API surface for external consumers

**The key constraint**: Files that import `interfaces` or `predicates` directly cannot also import
`core`. Importing `core` would create a circular dependency because `core` imports everything,
including the very files that imported it. This constraint applies to all architecture-sensitive
files — `predicates.clj`, `interfaces.clj`, and any model file use selective imports from specific
namespaces, not `core :refer :all`.

**PieceResolver protocol**: In shared contexts, the `PieceResolver` protocol requires an
explicit `[ooloi.shared.ops.piece-ref]` require. Without it, the protocol functions exist but
implementations may not be loaded, causing runtime failures. Add this require explicitly in any
shared-layer namespace that resolves piece references. The protocol has two methods for two
intents: `resolve-into-piece` returns the piece **value** — for readers such as the getter
funnel, with no ref allocated for a bare value — while `resolve-into-piece-ref` returns a
**Ref**, for writers that `alter` it in STM. Both accept a value, a ref, or a string id; the
backend resolves ids through the piece store, the frontend rejects them to force gRPC.

## Namespace Organisation: How to Import

Ooloi's shared system provides a carefully structured namespace organisation for the complete system
used by both frontend and backend.

### Quick Start

**For 90% of your code (both frontend and backend), you only need this:**

```clojure
(ns my-namespace
  (:require [ooloi.shared.models.core :refer :all]))
```

This gives you access to:
- **All constructors**: `create-pitch`, `create-chord`, `create-measure`, etc.
- **All predicates**: `pitch?`, `chord?`, `measure?` (raw items), plus `pitch??`, `chord??`, `measure??` (timewalk tuples)
- **All multimethods**: `get-duration`, `add-item`, `set-name`, etc.

**Why this works**: The shared `core` namespace IS the complete Ooloi system used identically by
frontend and backend.

The 10% that uses selective imports are architecture-constrained files (`predicates.clj`,
`interfaces.clj`, model files) — they cannot use `core :refer :all` without creating circular
dependencies (see [Core Data Flow](#core-data-flow)).

**Alternative selective imports (for specific use cases):**

```clojure
(ns my-namespace
  (:require [ooloi.shared.models.musical.pitch :refer [create-pitch]]
            [ooloi.shared.interfaces :as i]
            [ooloi.shared.predicates :as p]))
```

### Most Important Namespaces

#### 1. `ooloi.shared.models.*` - **DATA MODEL CONSTRUCTORS**
- **What it contains**: `create-pitch`, `create-piece`, `create-musician`, etc.
- **When to use**: When creating new musical or visual data structures
- **Frontend usage**: ✅ Same functions as backend
- **Backend usage**: ✅ Same functions as frontend

#### 2. `ooloi.shared.predicates` - **TYPE CHECKING**
- **What it contains**: `pitch?`, `chord?`, `measure?` (raw items) and `pitch??`, `chord??` (timewalk tuples)
- **When to use**: For type checking and validation
- **Frontend usage**: ✅ Same predicates as backend
- **Backend usage**: ✅ Same predicates as frontend

#### 3. `ooloi.shared.interfaces` - **UNIFIED API**
- **What it contains**: `get-duration`, `add-item`, `set-name`, etc.
- **When to use**: For all data manipulation operations
- **Frontend usage**: ✅ Same API as backend (via local calls or gRPC)
- **Backend usage**: ✅ Same API as frontend

### Frontend and Backend Usage

**Frontend Consumer Pattern:**
```clojure
(ns my-frontend-component
  (:require [ooloi.shared.models.musical.pitch :refer [create-pitch]]  ; Same as backend
            [ooloi.shared.interfaces :as i]                           ; Same as backend
            [ooloi.shared.predicates :as p]))                         ; Same as backend

;; Creates identical objects to backend
(def my-pitch (create-pitch :note "C4" :duration 1/4))  ; Same function, same Pitch record
(p/pitch? my-pitch)                                     ; Same predicate as backend
(i/get-duration my-pitch)                               ; Same interface as backend
```

**Backend Consumer Pattern:**
```clojure
(ns my-backend-service
  (:require [ooloi.shared.models.musical.pitch :refer [create-pitch]]  ; SAME as frontend
            [ooloi.shared.interfaces :as i]                           ; SAME as frontend
            [ooloi.shared.predicates :as p]))                         ; SAME as frontend

;; Creates identical objects to frontend
(def my-pitch (create-pitch :note "C4" :duration 1/4))  ; SAME function, SAME Pitch record
(p/pitch? my-pitch)                       ; SAME predicate as frontend
(i/get-duration my-pitch)                 ; SAME interface as frontend
```

**Key Point**: Frontend and backend use identical imports and functions. No separate
representations exist.

### Decision Tree: Which Namespace to Use?

1. **Creating data structures?**
   → Use `[ooloi.shared.models.* :refer [create-*]]`

2. **Type checking?**
   → Use `[ooloi.shared.predicates :as p]`

3. **Data manipulation?**
   → Use `[ooloi.shared.interfaces :as i]`

4. **Complex operations?**
   → Use `[ooloi.shared.ops.* :as *]`

5. **Are you frontend or backend?**
   → **Doesn't matter** - use the same shared namespaces!

## Architectural Invariants

These constraints must never be violated. They exist to maintain correctness, performance, and
testability across the system.

### VPD Addressing
Vector Path Descriptors (VPDs) are the primary addressing mechanism for musical elements. Always
use precise `boundary-vpd` scope to limit the work a traversal does — never traverse the entire
piece tree when a narrower scope is correct. Broad traversals cause unnecessary work and make
behaviour harder to reason about.

### STM Transactions
All piece mutations must use `dosync` blocks for ACID compliance. Ooloi uses Clojure's Software
Transactional Memory for concurrent piece management. Never mutate piece state outside a `dosync`
block — partial updates will corrupt piece state and produce non-deterministic behaviour.

### Timewalk Results
Every item returned from a timewalk is a `[item vpd position]` tuple. Always use the helper
functions `item`, `position`, and `vpd` to destructure timewalk results — never destructure by
position directly, as the tuple structure may evolve and helpers provide stable access. The
double-question-mark predicates (`pitch??`, `chord??`, etc.) operate on these tuples.

### Multimethod Dispatch
Never add a `:type` parameter or any other magic dispatch parameter to a multimethod for test
convenience. Dispatch must reflect real semantic distinctions in the domain. Test-driven dispatch
hacks leak into production and obscure what the multimethod is actually selecting on.

### Production Code Purity
- Never create test-specific function variants (e.g., `create-real-foo` / `create-test-foo`).
  Tests must exercise production code through production code paths.
- Never adapt production code to accommodate broken test setups. When a test fails because a mock
  is incomplete or a test assumption is wrong, fix the test — never add nil-guards, fallbacks, or
  alternate code paths to production to make the test pass.

### Integrant Component Design

When extracting or adding Integrant components, the dependency graph should be visible in the
config map, not hidden in `init-key` bodies that reach into sibling components' fields. When a
consumer reads state from a sibling component, that state usually wants to be its own component
with an explicit `ig/ref`. See [INTEGRANT_COMPONENTS §2a — Component Design Principles](../guides/INTEGRANT_COMPONENTS.md#2a-component-design-principles)
for the full heuristic and worked example.

## Adding New Multimethods

When adding a new operation to the Ooloi API:

1. **Define it in `interfaces.clj`** with metadata — `:api true` to expose it through `api`/`SRV`,
   and/or `:vpd-category <cat>` for automatic VPD integration. A non-VPD operation (a singleton or
   a piece-level service) uses `:api` *without* `:vpd-category` and a constant dispatch fn (see the
   Polymorphic API Guide, "Non-VPD Singleton API Functions").
2. **Add implementations in the appropriate model file(s)** — each model file holds the
   implementations for its type (`defattribute` / `defvector` / `m/defmethod`).

That is the whole procedure. **Re-export through `core`, `api`, and `SRV` is automatic and
metadata-driven — there is no manual export list for multimethods.** `models.core` interns every
`interfaces` var tagged `:api` or `:vpd-category`; `api`'s `core-operations` is *derived* from the
`models.core` vars tagged `:api`. The only hand-maintained list is `constructor-functions` in
`api.clj`, for the `create-*` plain functions (which are not multimethods, so they are not
auto-harvested).

## Unified gRPC Architecture

The shared system provides the complete gRPC infrastructure for frontend-backend communication:

### Universal ExecuteMethod Pattern
- **Single endpoint**: `ExecuteMethod` handles all API calls via dynamic resolution
- **Perfect fidelity**: `OoloiValue` preserves all Clojure data types automatically
- **Zero maintenance**: New API methods work immediately without regeneration

### Consumer Relationship
```
SHARED (Complete Ooloi System)
├── Frontend Local Usage
│   (create-pitch :note "C4" :duration 1/4)  ← SAME function as backend
│   (pitch? some-pitch)                      ← SAME predicate as backend
│
├── Frontend Remote Usage (via gRPC)
│   Frontend ──gRPC──→ Backend ──delegates──→ SAME shared functions
│   (grpc-call :create-pitch {...})          ← Returns SAME Pitch record
│
└── Backend Usage
    (create-pitch :note "C4" :duration 1/4)  ← IDENTICAL to frontend
    (pitch? some-pitch)                ← IDENTICAL to frontend

⚡ KEY: Same data structures, same functions, same everything!
```

## Code Conventions

### Copyright Header

All new source files begin with the following header, placed before the namespace declaration
with one blank line after:

```clojure
;; Copyright © 2024-2027 Peter Bengtson
;;
;; This Source Code Form is subject to the terms of the Mozilla Public
;; License, v. 2.0. If a copy of the MPL was not distributed with this
;; file, You can obtain one at https://mozilla.org.
;;
;; This Source Code Form is "Incompatible With Secondary Licenses",
;; as defined by the Mozilla Public License, v. 2.0.

(ns ooloi.example.namespace
  ...)
```

### Defrecord Documentation

Document `defrecord` types in the **namespace docstring**, not as comments. Comments are invisible
to documentation generators (Codox); namespace docstrings appear in generated API docs. Include a
"Record Structure" section with field descriptions. See `time_signature.clj` and
`key_signature.clj` as reference examples.

### Namespace Import Strategy

- **90% of code**: Use `[ooloi.shared.models.core :refer :all]` — this gives access to all
  constructors, predicates, and multimethods in one import.
- **Architecture-constrained files** (`predicates.clj`, `interfaces.clj`, model files): Use
  selective imports from specific namespaces. These files cannot use `core :refer :all` without
  creating circular dependencies (see [Core Data Flow](#core-data-flow)).

### Code Comments

- **Functional comments**: Explain non-obvious logic liberally.
- **No test-reference comments**: Never add comments like `; For Test 40` in production code.
  Tests and production code are separate concerns.
- **No temporary comments**: Remove any comments added as implementation scaffolding once the
  implementation is complete.

### Methodical Multimethods

Use Methodical (`m/defmulti` and `m/defmethod`) for defining and implementing multimethods — not
core Clojure's `defmulti`/`defmethod`. Methodical provides better composability and tooling.

### Specter

Using Specter for nested data structure updates is highly encouraged. Specter transforms that
would otherwise require deeply nested `update-in` calls are clearer and less error-prone with
Specter navigators.

### Shared Behaviors

Define shared behaviors (traits) in `traits/`, one file for each. Implement model-specific behaviors
in individual model files. Use docstrings everywhere for collaborative development.

## Testing Infrastructure

Ooloi provides six test helper namespaces — `util.common`, `util.server`, `util.client`,
`util.frontend`, `util.instrument-library`, `util.filesystem` — with macros that handle all
lifecycle boilerplate. **Never use `CountDownLatch`**: there are none left anywhere in Ooloi,
tests or production. Use `th/run-on-fx-thread-sync!` in tests, or a `promise` for callback
coordination.

The test helpers live on the test classpath and nowhere else. A test helper may never be placed
in a production (`src/`) file — see [shared/test/util/README.md](../../../../../test/util/README.md).

That rule runs one way. A helper wanted by **both** sides is a different thing: there is one
implementation and it lives in production, because tests can require production code and production
cannot require tests. `ooloi.shared.async` holds the waiting helpers `wait-for-state` and
`wait-for-event` for exactly that reason, and `util.common` re-exports the two names so existing
test call sites keep them. The test is who uses it — both sides means production, tests alone means
the `util.*` namespaces.

### `util.frontend` — JavaFX test helpers

Used in `frontend/test/` and `shared/test/app/` (system integration tests).

```clojure
(require '[util.frontend :as th])
```

| Macro / Function | Purpose |
|---|---|
| `run-on-fx-thread-sync! f` | Runs `f` on the JavaFX thread, blocks until complete, returns the value. Lives in `util.frontend`, on the test classpath — production uses `fx/run-later!` plus a promise. |
| `with-frontend-test-config {overrides}` | Composes `with-test-platform-directory` (platform-dir isolation) plus settings and locale isolation. Controls `load-defaults` via the overrides map. |
| `with-event-bus` | Creates a live event bus for the duration of body. Required when calling `set-app-setting!` with a value that differs from the stored value. |
| `default-settings` | Returns all registry settings at their defaults. Use as base for `load-defaults` mocks. |
| `with-zero-animation-times` | Sets all animation durations to zero for lifecycle tests. |
| `with-thread-pool [pool]` / `[pool {:size n}]` | Creates a Claypoole thread pool for the duration of body. Defaults to size 2. |
| `with-ui-manager [mgr]` / `[mgr {:pool-size n :ui-mode mode :extra-config {}}]` | Creates pool + event bus + UI manager; flushes JAT callbacks before halting. Defaults: pool-size 2, ui-mode :headless. |
| `with-empty-undo-redo` | Clears undo/redo stacks before and after body. Prevents test-to-test leakage. |
| `with-stage [stage-spec test-fn]` | Lifecycle wrapper for Stage-based visual tests. Handles creation, visual mode, and cleanup. |

**Double FX flush** (macOS deferred setup): use two sequential calls — `(th/run-on-fx-thread-sync! (fn [])) (th/run-on-fx-thread-sync! (fn []))`. Never nest `run-on-fx-thread-sync!` calls — that deadlocks.

### `util.common` — Shared test helpers

Used across all three projects.

```clojure
(require '[util.common :as tc])
```

| Macro / Function | Purpose |
|---|---|
| `with-test-platform-directory` | Redirects `platform/get-platform-directory` to a fresh temp directory for the body, then deletes it. The single platform-dir isolation primitive: isolates any test that touches `~/.ooloi` (piece catalogue, instrument library, TLS certs). Used directly by backend/shared tests, composed by `with-frontend-test-config`, and wrapped by the piece-manager-booting macros (`with-server`, `with-system`, `with-combined-system`, `with-piece-manager`, `with-shared-components`) so those isolate `~/.ooloi` by default. |
| `with-saved-atom [atom-expr & body]` | Saves and restores an atom's value around body. Prevents state leakage between tests. |

### `util.instrument-library` — Instrument Library test helpers

Used in shared and backend IL tests.

```clojure
(require '[util.instrument-library :as il])
```

| Macro / Function | Purpose |
|---|---|
| `with-loaded-test-bundle` | Replaces `load-bundle` with a stable test fixture covering all eight instrument families. |

### `util.server` — server-side gRPC test helpers

Used in shared and backend tests.

```clojure
(require '[util.server :refer :all])
```

| Macro / Function | Purpose |
|---|---|
| `with-server [s]` / `with-server [s :in-process]` | Starts gRPC server + HTTP health server, runs body, stops both. Default 100ms startup delay. |
| `with-system [sys {}]` | Full backend Integrant system with automatic halt. |
| `with-srv-client c` | Binds client to `SRV/*` dynamic context so all `SRV/` calls use it automatically. |

### `util.client` — client-side gRPC and combined-system test helpers

Used only in shared (integration) tests. The client-side helpers live in a
separate namespace because their requires transitively pull in frontend code
(`ooloi.frontend.grpc.event-client`, `ooloi.shared.system`). Both `util.server`
and `util.client` sit in `shared/test/util/backend/`; the backend project
reaches that root via `:resource-paths` (no Midje auto-discovery), so backend
tests can require util.server but never auto-load util.client.

```clojure
(require '[util.client :refer :all])
```

| Macro / Function | Purpose |
|---|---|
| `with-clients s [[c1 "id1"] [c2 "id2"]]` | Creates and registers multiple clients with automatic cleanup. Clients inherit TLS settings from server. Add `:non-registered` to defer registration; add a config-override map to vary client config. |
| `register-client-with-server c s` | Explicit registration helper for `:non-registered` clients. Returns the gRPC streaming call (truthy on success). |
| `create-client-component "id" s` + `disconnect-client c` | Manual client lifecycle for tests that need to halt the client mid-body. |
| `with-combined-system [sys]` | All 11 application components, in-process gRPC transport, headless UI. Use for combined-system integration tests (frontend → backend pipeline, JAT callbacks). |

For the full source-root layout, classpath consumption matrix, and the decision
tree for where to put a new test helper, see
[`shared/test/util/README.md`](../../../../../test/util/README.md).

**Typical patterns:**

```clojure
;; FX thread — render a spec and inspect the result
(let [root (th/run-on-fx-thread-sync!
             #(cljfx/instance (cljfx/create-component (build-spec))))
  (instance? TabPane root) => true)

;; Settings isolation
(th/with-frontend-test-config {:ui/theme :nord-dark}
  (th/with-event-bus
    (settings/get-app-setting :ui/theme) => :nord-dark))

;; gRPC client/server
(with-server [s :in-process]
  (with-clients s [[c "test-user"]]
    (with-srv-client c
      (SRV/create-rest :duration 1/4))))
```

## Build & Test Commands

All lein commands require the correct working directory — always `cd` to the project root before
running lein. Running lein from the wrong directory produces `LOAD FAILURE` errors that resemble
compilation bugs.

```bash
# Shared project (run from shared/)
cd /path/to/Ooloi/shared && lein midje    # All shared tests
cd /path/to/Ooloi/shared && lein build

# Backend project (run from backend/)
cd /path/to/Ooloi/backend && lein midje   # All backend tests
cd /path/to/Ooloi/backend && lein build
cd /path/to/Ooloi/backend && lein codox   # Generate API documentation
cd /path/to/Ooloi/backend && lein coverage # Coverage report
```

All three test suites (shared, backend, frontend) must pass for project success.

## Deeper Topics

For detailed information on specific architectural topics, see these guides:

- **[POLYMORPHIC_API_GUIDE.md](../guides/POLYMORPHIC_API_GUIDE.md)** - Complete guide to Ooloi's dual-dispatch polymorphic API
  - VPD vs object dispatch patterns
  - Constructors, accessors, and mutators
  - Threading macros and return value guarantees
  - VPD addressing for remote operations

- **[VPDs.md](../guides/VPDs.md)** - Vector Path Descriptors usage patterns
  - Compact vs navigator forms
  - Addressing across the musical tree
  - Remote operation patterns

- **[TIMEWALKING_GUIDE.md](../guides/TIMEWALKING_GUIDE.md)** - Musical structure traversal
  - Replaces recursive descent with transducer-based temporal coordination
  - Practical timewalk usage
  - Transducer composition patterns
  - Real-world examples

- **[OOLOI_SERVER_ARCHITECTURAL_GUIDE.md](../guides/OOLOI_SERVER_ARCHITECTURAL_GUIDE.md)** - Server architecture
  - STM-based piece management
  - Concurrency patterns
  - Thread-safety guarantees
