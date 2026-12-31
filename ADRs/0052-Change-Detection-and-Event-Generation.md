# ADR-0052: Change Detection and Event Generation

## Status

Accepted

## Table of Contents

- [Context](#context)
- [Decision](#decision)
  - [1. One detection point](#1-one-detection-point)
  - [2. Detection keys on the VPD shape](#2-detection-keys-on-the-vpd-shape)
  - [3. Structural change emits :piece-structure-changed](#3-structural-change-emits-piece-structure-changed)
  - [3a. The structural projection: get-piece-structure](#3a-the-structural-projection-get-piece-structure)
    - ["Structural" is a GUI scope, not the general term](#structural-is-a-gui-scope-not-the-general-term)
    - [What the projection returns](#what-the-projection-returns)
    - [Why :settings is structural on the Piece alone](#why-settings-is-structural-on-the-piece-alone)
    - [How an entity declares its structural fields](#how-an-entity-declares-its-structural-fields)
    - [The projection is plain maps, not records](#the-projection-is-plain-maps-not-records)
    - [Kept and dropped, per entity](#kept-and-dropped-per-entity)
    - [Naming, and the virtual session fields](#naming-and-the-virtual-session-fields)
  - [3b. Detection: the slot flag](#3b-detection-the-slot-flag)
  - [4. Exactly one event per outermost transaction](#4-exactly-one-event-per-outermost-transaction)
  - [5. The dirty flag](#5-the-dirty-flag)
  - [6. Two emission regimes](#6-two-emission-regimes)
  - [7. Formatting-pipeline invalidations](#7-formatting-pipeline-invalidations)
- [Sequence Diagrams](#sequence-diagrams)
  - [From a structural change to the refetched window](#from-a-structural-change-to-the-refetched-window)
  - [One event per outermost transaction](#one-event-per-outermost-transaction)
  - [From a Save to the retitled window](#from-a-save-to-the-retitled-window)
- [Rationale](#rationale)
- [Consequences](#consequences)
- [Related Decisions](#related-decisions)

## Context

Pieces exist only on a backend and change only through accepted API operations ([ADR-0040](0040-Single-Authority-State-Model.md)). The frontend holds no authoritative piece state; it reacts to change by invalidate → refetch ([ADR-0022](0022-Lazy-Frontend-Backend-Architecture.md), [ADR-0031](0031-Frontend-Event-Driven-Architecture.md)), and an event names what is now stale rather than carrying a delta.

What no decision has yet fixed is the step before delivery: *how a backend mutation becomes an event at all.* The event registry ([ADR-0018](0018-API-gRPC-Interface-and-Events.md)) and the frontend bus ([ADR-0031](0031-Frontend-Event-Driven-Architecture.md)) define what an event is and where it goes; they do not define how the backend decides to emit one, how many, or once per what. Left unspecified, that decision is reinvented per feature, drifts between call sites, and becomes the natural home of the failure where the mechanism exists but production never invokes it.

This ADR fixes that mechanism: where change is detected, what shape of mutation it keys on, how a structural change becomes the `:piece-structure-changed` event, how multiple changes in one transaction collapse to a single event, how a piece's unsaved state is tracked, and how the same mechanism will later feed the formatting pipeline. It is foundational: the piece window, collaboration, undo/redo, and eventually rendering all stand on it.

Foundations this builds on:

- **[ADR-0040](0040-Single-Authority-State-Model.md)** — single authority; the frontend observes, the backend owns and mutates.
- **[ADR-0022](0022-Lazy-Frontend-Backend-Architecture.md)** — invalidation is staleness, not structure; events carry identifiers of what changed, not the change itself.
- **[ADR-0018](0018-API-gRPC-Interface-and-Events.md) / [ADR-0031](0031-Frontend-Event-Driven-Architecture.md)** — the event registry and the frontend bus categories an emitted event flows through.
- **[ADR-0015](0015-Undo-and-Redo.md)** — undo/redo, whose mutation sites and replay reuse this mechanism; and the normative-prose / illustrative-code register this ADR follows.

## Decision

### 1. One detection point

Change is detected at the single backend write funnel through which every VPD mutation passes — adders, removers, setters, movers, sequence writes, attribute writes, and the `individuate` self-transform alike. Detection lives there and nowhere else; no downstream layer re-derives what changed by diffing state. That funnel is the only place that holds the prior and the resulting piece value together, and it is the transaction boundary at which emission is correct and at which piece undo capture is taken — the latter in the backend gRPC handler (§4; [ADR-0015](0015-Undo-and-Redo.md)).

A property the rest of this decision depends on follows directly: because detection is at one funnel, a newly added mutation cannot silently escape it, and a change cannot be reported twice by two layers that disagree.

### 2. Detection keys on the VPD shape

Every mutator has two dispatch shapes. The **VPD form** — `(op [vpd] piece-or-id args)` — is the form every client and the frontend use, because VPDs serialise across the wire and object pointers do not. The **object form** operates on a value in hand and is used by local construction and internal composition.

Detection keys on the VPD form. The object form is out of band: constructing a piece, or internally assembling a value before it is stored, must not emit invalidations or mark anything dirty — there is no subscriber and no user edit there, only the VPD path represents an accepted operation on live, observable state.

*Maintenance* is not out of band. A VPD write is the operation's object form applied at an address: inside the one transaction the object at the VPD is fetched, the object form is applied to it, and what comes back is put in its place. So whatever an object form refuses, prunes or keeps in order holds for every client, and is written once. Only what the object does not know has to stand on the VPD form, where the piece is in hand: an instrument knows nothing of the layouts that refer to its staves, so an `:around` on the VPD form of `remove-staff` sees to them; see [ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §4, the reference-maintenance family.

### 3. Structural change emits `:piece-structure-changed`

The structural entities — Piece, Musician, Instrument, Staff, Layout — carry the `::h/Structural` trait (`hierarchy.clj`) and emit `:piece-structure-changed` for the affected piece when one of them is mutated through the VPD path. Membership is the trait, tested with the `structural?` predicate (`predicates.clj`); each structural entity additionally declares, co-located with its model, the `non-structural-fields` set the projection uses (§3a). A new structural entity — including one defined by a plugin — opts in by deriving `::h/Structural` and declaring its `non-structural-fields`, with no change to the funnel.

The event is the standard invalidation: it names the piece and reports its structure stale; it carries no structural payload, and the frontend responds by refetching the structural snapshot. The set of mutations the trait covers is exactly the set that changes what `get-piece-structure` projects — membership, ordering, identity, naming, stave participation, and settings across those five entities — and the covered set and the projection are kept in agreement by construction (§3b states the detection rule).

What the trait does **not** cover is the music: measures, voices and items. A content edit emits no structure event at all; its notification is the business of the formatting pipeline (§6 states the division, §7 the pipeline side).

The event type `:piece-structure-changed` is registered as an amendment to [ADR-0018](0018-API-gRPC-Interface-and-Events.md). It is a **piece event**: `send-piece-event` delivers it only to clients subscribed to that piece, and [ADR-0031 §Per-Piece Event Routing](0031-Frontend-Event-Driven-Architecture.md#per-piece-event-routing) routes it per-piece to that piece's window through the piece subscription (`subscribe-to-piece-events`) — **not** through a shared bus category. That section is the canonical account of how every `:piece-*` event is routed. The name is `:piece-structure-changed` throughout; the earlier `:piece-structure-invalidated` is retired.

### 3a. The structural projection: `get-piece-structure`

#### "Structural" is a GUI scope, not the general term

**"Structural" here is a GUI scope, not the general term.** It means the *makeup* of a piece as shown and rearranged in the **Piece Window** — its Musicians, their Instruments, those Instruments' Staves, and the piece's Layouts (rooted at the Piece): the entities a user manipulates there by drag-and-drop. The Structural trait exists to serve that window — what it displays (`get-piece-structure`) and what a structural change notifies it to refetch (`:piece-structure-changed`) — and has no consumer outside it. It is not the computer-science sense of "structural", and it is not the musical content. Everything below follows from that scope.

#### What the projection returns

The snapshot the frontend refetches is produced by `get-piece-structure`, which returns the piece reduced to its **structural fields**, recursively. It is a *keep-the-structural, drop-the-non-structural* projection, not an allowlist of named fields: every editable definitional field (transposition, ranges, `:clefs`, family, short-names, …) is kept automatically, and a new structural slot added later is kept for free. Dropped at every level are the large or content-bearing fields — measures, voices and items; the per-level change-sets; the layout visual hierarchy; and internal counters. These dropped fields are permanent piece content, not transient: the axis is *structural vs non-structural*, never *permanent vs temporary*.

#### Why `:settings` is structural on the Piece alone

**`:settings` is dropped on every entity except the Piece.** The exception is not a concession: some piece settings decide what the Piece Window *displays* — the numeral settings of [ADR-0054](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md) §6 govern every musician header and instrument row in it — and this projection is what that window renders from. Keeping them here is what makes them visible to it, and, because §3b reads the same declaration, is also what makes a write to one announce itself. The two arrive together by construction: a setting cannot be visible to the window without its change being announced, nor announced without being visible.

There is a second reason, from [ADR-0016](0016-Settings.md)'s own uniformity principle: a setting must be indistinguishable from a direct slot, and a write to a direct slot of a structural entity announces itself — `set-title` and `set-name` emit, as the §3b table below records. A silent settings write therefore gave a caller promised an identical interface a difference in observable consequence. Making `:settings` structural on the Piece was required by that principle independently of what any window needs, which is why the exception corrects an inconsistency rather than introducing one. ADR-0016 §"Which settings reach the Piece Window" carries the argument in full, including why it does not yet bind below the Piece.

That is the whole reason the exception is safe: being structural on the Piece removes the staleness rather than tolerating it. And it removes it for *every* consumer at once — the Piece Window's numeral labels and a Piece Preferences window's own controls read the same projected entries, so neither can display a value the other has already been told has changed. A dedicated per-setting event was considered for the Preferences window and rejected: the refetch happens regardless, driven by the same write, and the projection it returns already carries every setting's value ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §6 states the reasoning). Two channels, then, not three: this one for what the piece *is*, and cache-invalidation for what the music *looks like*. Neither does the other's work.

The cost accepted is over-signalling: a write to *any* piece setting refetches the projection, including settings no label depends on. This is deliberate and cheap — piece settings change rarely, and the projection carries no measures, voices or items. Should it ever stop being cheap, the precise alternative is to make projection-bearing a per-setting declaration rather than a per-entity one; that is more machinery for precision worth little at this frequency.

**When settings become hierarchical, this must be revisited.** Musicians, Instruments and Staves are all displayed and rearranged in the Piece Window, so the moment a setting on one of them can affect what is shown there — directly, or through a cascade resolving against it — its `:settings` must become structural in the same way. Otherwise the window renders from values it cannot see and is never told have changed. One keyword per entity, but not automatic: hierarchical defaulting and projection have to land together.

#### How an entity declares its structural fields

Membership in the structural set is the `::h/Structural` trait (`hierarchy.clj`), tested with the `structural?` predicate; each structural entity additionally declares the set of fields the projection drops via a `non-structural-fields` `defmethod`, co-located with its model. The **same** `non-structural-fields` set is read by both the projection (which strips it) and the detection (§3b, which fires on a write to a slot outside it), so the kept fields and the covered set cannot drift. A new structural entity — core or plugin — opts in by deriving `::h/Structural` and declaring its `non-structural-fields`, with no central map and no change to the funnel or the projection. The recursive `structural-fields` helper keeps each node's structural fields and recurses into the structural children it retains.

#### The projection is plain maps, not records

**The projection is plain maps, not records — and that is a contract, not an implementation detail.**
`structural-fields` reduces each record into a map, so what the frontend holds is a `Musician`-shaped
map, never a `Musician`. Every consumer of a projected entity must therefore read its fields by plain
keyword access — `(:id x)` — and never through a record-typed accessor. The distinction is not
cosmetic: a `defattribute` multimethod such as `get-id` dispatches on the record type and throws on a
plain map, so code written against records fails on the first projected value it meets. The same
constraint binds tests hardest, because it is invisible from inside one: a test that builds its input
with `create-musician` is exercising a data shape production never produces, and can pass against code
the running application throws on. Any test of code that is fed from the projection must feed it a
projected map.

**A projected map does not go back into an operation.** An operation is given a record and refuses a map
in its place. Where the window puts a musician of the projection in a layout, it sends the id alone
([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §4).

**Build such a fixture with `structural-fields` itself, never with a hand-listed set of keys.** The
projection *drops the non-structural* rather than *listing the structural*, so a fixture that
enumerates today's kept fields silently omits every field added afterwards, while continuing to look
correct — the imitation diverges from the projection at exactly the moment the divergence matters.
Passing a record through the real helper costs one call and cannot drift.

**The mirror rule binds the Instrument Library, and the two fail in opposite directions.** The library
holds real `Instrument` records containing real `Staff` records ([ADR-0045](0045-Instrument-Library.md)),
being the source of the copies that go into pieces, so *its* fixtures must be records and are built
through `map->instrument`, which converts nested staves. A bare map there fails where a record would
work; a record in a piece window's fixture passes where it should fail. Neither window's tests can
catch the other's mistake, which is why both halves are stated here together.


#### Kept and dropped, per entity

**Structural fields kept / non-structural fields dropped, per entity:**

| Entity | non-structural (dropped) | structural (kept) |
|---|---|---|
| every node **except Piece** | `:settings` | — |
| Piece | `:time-signatures` `:key-signatures` `:tempos` `:barline-types` `:family-barline-types` | `:id` `:title` `:musicians` `:layouts` `:settings` |
| Musician | `:instrument-changes` | `:id` `:name` `:short-name` `:number` `:barline-break-before?` `:barline-break-after?` `:instruments` |
| Instrument | `:key-signature-overrides` `:barline-types` `:next-id` | `:id` `:name` `:short-name` `:number` `:language` `:family` `:subfamily` `:transposition` `:range` `:amateur-range` `:comment` `:staves` `:brackets` `:barline-break-before?` `:barline-break-after?` `:extra-space-above` `:extra-space-below` |
| Staff | `:measures` `:key-signature-overrides` `:clef-changes` `:barline-types` | `:id` `:name` `:short-name` `:clefs` `:num-lines` `:barline-break-before?` `:barline-break-after?` |
| Layout | `:page-views` `:stack-formatters` `:barlines` | `:id` `:name` `:musician-uuids` `:sections` `:brackets` `:brackets-over-one-stave?` |

A Layout's `:musician-uuids` is the ordered vector of musician references that determines which musicians the layout renders, and so whether it is a score or a part ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md)). It is structural: changing which musicians a layout lists, or their order, changes the makeup shown in the Piece Window, so the projection keeps it and a write to it fires the event (§3b).

An Instrument's `:brackets` and a Layout's `:sections`, `:brackets` and `:brackets-over-one-stave?`, what stands in a score's left margin ([ADR-0059](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#brackets-and-braces-as-data)), are structural as every definitional field is: they say how the piece's instruments are organised, the projection keeps them, and a write to one fires the event.

**Where barlines break is structural; a barline changed in the music is not.** The `:barline-break-before?` and `:barline-break-after?` of a Musician, an Instrument and a Staff say how the instruments are organised, as their brackets do, and the editors show them. The barline types of the piece, its instrument families, an instrument and a stave, and a Layout's `:barlines`, the user's joins, breaks and hidden parts, each belong to a barline at one place in the music ([ADR-0059](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#barlines-as-data)). The projection drops them, and a write to one is silent, though it marks the piece dirty as every change does (§5).

#### Naming, and the virtual session fields

**Naming.** Entity naming is `:name` (with `:short-name` only where a score abbreviates the label — Instrument, Staff, Musician), read and written through `get-name`/`set-name`. The piece's human label is `:title` (no short name), through a separate `get-title`/`set-title` family — the head of a title-block family (subtitle, composer, arranger, … added later). Musician `:name` (derived from its **main** instrument, and re-derived when a structural gesture installs a different main — [ADR-0054](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md)) and Layout `:name` (initial value derived from its musicians) are user-overridable slots; the derivations themselves are out of scope here. A `:name` may never be blank — on a Musician, a Layout or an Instrument. Where the entity has a derivation to fall back on, committing a blank reverts to it and the derived name is **written**, never merely shown over an empty slot: a name held only as a display value is not there to be reached for afterwards, and these are names the user works from — a layout's is where they start when they come to format that layout. Where there is none — an Instrument, which is copied from the library rather than linked to it, and a Musician holding no instruments — a blank is an illegal field value, refused through the record spec as any other illegal value is. Staff `:name` is outside the rule entirely: a stave name exists for the multi-stave instrument and single-stave instruments carry none, so a blank there is the ordinary case. `:short-name` is outside it on every entity. Blank means `clojure.string/blank?` — nil, empty, or all whitespace — and committed text is trimmed before any of this applies. The filename is never piece *data* — it is external catalogue state ([ADR-0012](0012-Persisting-Pieces.md) provenance) — but it **is** surfaced in the projection as a **virtual `:filename` field**: conj'd at projection time from the piece's recorded provenance (the leaf only, never the path — [ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md)), looked up in the Piece Manager by the piece's own id rather than read from the piece. It is one of a small family of **virtual session/catalogue fields** the projection surfaces this way — conj'd from Piece-Manager (or session) state, looked up by the piece's id, never stored in the piece and so never captured by undo/redo. The window title's two decorators ride the same pattern: `:dirty` (the dirty flag of §5) drives the `●`, and — host-side — `:shared` (true when a network guest has this piece subscribed) drives the `⇄`; both are conj'd per piece exactly as `:filename` is, and the one reactive title watch reads all three from each refetched projection (see [ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §5). Unlike the recorded location — which is *both* projected (as `:filename`) *and* separately queried (`piece-location`, for the Save-vs-picker decision, [ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md)) — `:dirty` reaches the frontend through the projection **only**: Save enablement (`active-piece-dirty?`) and the close decision (`piece-window-dirty?`) both read the projected `:dirty` off the refetched `*piece-state`, never a direct query. `piece-dirty?` is a server-side reader — the projection conj's through it and `save-piece` clears through it — never called from the frontend. Reading `:dirty` only off the projection the window already holds is the whole point of surfacing it as a virtual field. A piece with no recorded location has no `:filename`. The window title derives from `:title`, falling back to that filename with its `.ooloi`/`.ool` extension stripped, then to "Untitled" via `tr` on the frontend.

### 3b. Detection: the slot flag

Detection is a single O(1) test at the funnel, never a diff. Every VPD write arrives with the entity it mutates and the **slot** it writes — the attribute or collection key. A write emits `:piece-structure-changed` iff **the entity is structural and the written slot is not one of its non-structural fields**: `(and (structural? entity) (not (contains? (non-structural-fields entity) slot)))`. A non-structural entity fails `structural?` and never emits; a write to a non-structural slot of a structural entity — content, a change-set, or `:settings` on any entity below the Piece — is silent. A write to a **piece** setting emits, `:settings` being structural there (§3a), which is what keeps the Piece Window's labels current.

This reuses the §3a multimethod unchanged: the *same* set the projection strips is the set whose complement, on a structural entity, fires the event. Projection and detection read one declaration and cannot drift. There is no projection consed before and after, and no value comparison — only set membership on the slot being written, so the cost is constant regardless of piece size.

Because the test keys on the *slot* and not merely the entity, it is precise where a coarser entity-only rule would over-signal: `Staff` and `Layout` are structural, but `:measures` and `:page-views` are content, so adding a measure or a page-view is silent — while renaming that same `Staff` fires. A coarser entity-only rule would emit on those content writes; the slot flag spends nothing on them and emits nothing.

| VPD write | entity | slot | non-structural? | emits |
|---|---|---|---|---|
| add / remove / set / move / copy / reorder musician | Piece | `:musicians` | no | **yes** |
| … layout | Piece | `:layouts` | no | **yes** |
| … instrument | Musician | `:instruments` | no | **yes** |
| … stave | Instrument | `:staves` | no | **yes** |
| add / remove / move a musician in a layout | Layout | `:musician-uuids` | no | **yes** |
| `set-brackets` / `set-sections` | Instrument / Layout | `:brackets` / `:sections` | no | **yes** |
| `set-barline-break-before?` / `set-barline-break-after?` | Musician / Instrument / Staff | `:barline-break-before?` / `:barline-break-after?` | no | **yes** |
| `set-name` / `set-title` | Musician / Instrument / Staff / Layout / Piece | `:name` / `:title` | no | **yes** |
| `individuate` (re-id a structural entity in place) | Musician / Instrument / Staff / Layout | `:id` | no | **yes** |
| `add-measure` | Staff | `:measures` | yes | no |
| `add-page-view` | Layout | `:page-views` | yes | no |
| `join-barlines`, `hide-barlines` and the other operations on a layout's barlines | Layout | `:barlines` | yes | no |
| `set-barline-type` | Piece | `:barline-types` | yes | no |
| `add-voice` / `add-item` | Measure / Voice | `:voices` / `:items` | not a structural entity | no |
| any object-form op | — | — | — | no (§2) |

**One row replaces a whole entity rather than writing a slot: `individuate`.** Every other structural write above sets a single slot; `individuate` (ADR-0053 — the copy-with-fresh-ids step of a clone gesture) instead swaps the addressed structural entity for a re-id'd clone of itself and its children. The slot it *reports* to the funnel is the one it regenerates — `:id` — so, `:id` being structural on every entity, it emits like any structural-slot write and coalesces (§4) with the `add` it is composed with.

**One non-VPD op emits deliberately: `save-piece`.** The projection carries a virtual `:filename` (§3a), so recording a new location *does* change what `get-piece-structure` returns even though no piece slot was written. After a full save records provenance, `save-piece` therefore calls the emission seam directly — one `:piece-structure-changed` for the piece — so a subscribed piece window refetches and retitles. It runs outside any transaction, so no coalescing gate (§4) is involved; it is the single deliberate exception to the object-form silence of §2, made because it alters a projected field. A plain re-save to the already-recorded path changes no projected field and stays silent.

### 4. Exactly one event per outermost transaction

Emission is deferred to commit by dispatching through an agent: an action dispatched inside a transaction is held until that transaction commits and is discarded if it retries. Emission therefore never fires from an uncommitted or replayed attempt, and never from inside the `dosync` itself.

Deferral fixes timing, not multiplicity: N changes that each dispatch would commit N events. A composed transaction — several mutations grouped for atomicity, up to an import of thousands of items — must produce **exactly one** structural event, not one per inner change. This is achieved with a transaction-scoped gate, bound by the coalescing scope below: the first structural change within the scope schedules the single emission and records that it has done so; later changes in the same transaction see the gate set and add nothing.

The gate is held in a **ref**, so that it rolls back in lockstep with the discarded dispatch when the transaction retries — the STM rollback-on-retry semantics ([ADR-0004](0004-STM-for-concurrency.md)) that an atom would not give. A non-transactional flag would survive a retry while its dispatch was discarded, and the committed transaction would then emit nothing. The gate lives **outside the piece** — it is transaction coordination, not musical content — and is fresh per outermost transaction.

The coalescing scope is the macro `with-coalesced-structural-change`: it binds a fresh gate ref and opens the transaction, so the structural changes within it collapse to one event. It is needed only for composition. A **lone** mutation outside any scope is the degenerate case — no gate is bound, so it emits directly (its one change, its one event), paying none of the gate's overhead on the engine's hot path. A bare `dosync` is *not* a coalescing scope: it gives atomicity but binds no gate, so its inner operations each emit — composition that must collapse to a single event goes through `with-coalesced-structural-change`, never a bare `dosync`.

**Where this lives, and the seam.** The gate, the scope, and the slot test (§3b) are the change-detection system, and they live in a dedicated home (`shared/ops/change_detection.clj`) — so the write funnel's location is unchanged while the detection system has room to grow the content and formatting regimes (§6–§7). Emission crosses the shared→backend boundary by **dependency inversion**: the funnel names the operation — *a structural change occurred for this piece* — through a protocol declared in the shared tier and implemented in the backend, which broadcasts on the event stream. This is the seam `PieceResolver` already uses, not a runtime lookup of a server component. A context with no backend implementation — a pure-shared test, a frontend-local value manipulation — has no subscriber and emits nothing, which is the §2 object-form exclusion seen from the other side.

**Undo capture stands beside the gate.** `with-coalesced-structural-change` exists for the structural gate alone. Piece undo capture keys on the *same* outermost-transaction boundary — a discrete gesture is one transaction and one undo step; a continuous gesture, a drag committed as it moves, is one transaction per update and still one undo step, each later transaction amending the entry the first pushed ([ADR-0015](0015-Undo-and-Redo.md#continuous-gestures-one-undo-step)) — but does not extend this primitive: the backend gRPC handler that owns the transaction (`execute-atomic-operations` for an `SRV/atomic` batch; the single-method handler, wrapped as a batch of one, for a lone call) reads the piece value before and after that boundary and pushes one undo entry, or amends its gesture's ([ADR-0015](0015-Undo-and-Redo.md)). The gate stays structural-coalescing only; undo capture sits beside it, spanning content as well as structure, and is taken only on the client-facing `SRV/` surface — a backend-internal `api/` mutation registers no undo step *automatically*, backend code that wants one registering it deliberately through `push-undo!` ([ADR-0015](0015-Undo-and-Redo.md) §Automatic Capture and Deliberate Registration). The confinement is what keeps a formatting pass — a funnel writer, and so a dirtying one (§5) — off the undo stack. Its label is derived from the operation at the boundary, not named at the mutation site.

### 5. The dirty flag

A piece is dirty when it has changed since it was last saved. Dirtiness is **OR-accumulated**: any VPD change whose resulting value is not identical to the prior value sets the flag; a change that leaves the value untouched leaves the flag as it was, so a no-op never masks earlier unsaved changes. This test is broader than the structural one of §3b: it reads the funnel's identity comparison *above* the structural-slot narrowing, so a change that emits no `:piece-structure-changed` — an added measure, a new time signature, a changed piece setting — still marks the piece dirty. Structure names the subset the Piece Window refetches; dirtiness spans every unsaved change, structural or not, and the two sets do not coincide. The flag is cleared only by a successful save, and **derived — not set —** by undo and redo, which ask whether the state they restored differs from what was last saved.

**Why a restore derives rather than carries.** Dirtiness is a relation between the piece and a file, and a restore changes only one side of it. A flag captured with the snapshot describes that relation as it stood during the edit, and a save between capture and restore moves the other side — after which the captured value inverts in both directions: an undo *away* from the saved state reports clean, a redo *back onto* it reports dirty. Nothing recorded at capture can prevent this, because what moved was not the piece.

So the Piece Manager retains the value each piece is clean with respect to: set when the piece enters the manager — the loaded value on open, the fresh value on new — and replaced by every successful save. A restore compares against it and sets the flag accordingly, reporting the flip in the same way the mutators do so the caller emits `:piece-dirty-changed` exactly once.

Forward, nothing consults it: dirtiness is accumulated at the funnel exactly as described above, and the comparison exists only for a piece that arrives at a state by some route other than editing forward into it. A continuous gesture that ends where it began is edited forward into its state, and its undo entry is removed ([ADR-0015](0015-Undo-and-Redo.md#continuous-gestures-one-undo-step)); whether that removal also derives the flag against the baseline, as a restore does, is not yet specified. The comparison is `=`, as the save's own is and for the same reasons — it short-circuits on identity, and a restore writes a value the undo entry already holds, so the ordinary case costs nothing while a hash-consing sweep between save and restore leaves an equal-but-not-identical value that must still count as clean.

The dirty flag is held by the Piece Manager, beside the piece, and **never inside the piece value**. Were it a field of the piece, setting it would itself be a change the detector would see and undo/redo would capture, and a save could not clear it without mutating content. It is read through a reader and set through the manager's own function: session state about a piece, not part of the piece's identity or content.

**Staleness marks are the deliberate opposite, and the contrast is the clearest way to state either.** The formatting regime's stale marks — which record that a derived visual artefact no longer reflects the inputs it was computed from — live **inside** the piece, in a top-level slot ([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md) §Staleness). Both placements follow from the same question, asked of different subjects. This flag describes the piece's relationship to a **file**: it must not survive a reload, a save clears it, and undo restores rather than sets it. A stale mark describes the piece's own derived content relative to its own semantics: it **must** survive a reload, because the layout hierarchy it describes does, and a score reopened with three measures outstanding must resume that work rather than reformat from the beginning. Persistence is the discriminator — this flag must not persist, those marks must — and it is also why marks are correctly captured by undo snapshots where this flag is correctly excluded.

**A formatting pass is a dirtying writer.** The pipeline mutates the piece when it recomputes, so by the rule above — any change whose resulting value is not identical to the prior one — it marks the piece dirty. That is the rule applying rather than an addition to it: this section says *change*, never *user change*. The single existing exemption does not extend to it. The hash-consing daemon writes without dirtying because its substitutions are `=` to what they replace, so nothing about the saved file changes ([ADR-0029](0029-Global-Hash-Consing.md)); a formatting pass writes materially new content that belongs on disk. The consequences — a saved piece becoming dirty again once formatting completes, and a piece opened with outstanding marks dirtying itself with no gesture involved — are correct, and are stated with their reasoning in ADR-0028 §"The pipeline's write dirties the piece".

**How the flag reaches the frontend.** The reader is `piece-dirty?`, a `PieceManagerOps` seam op read only server-side; the `get-piece-structure` projection conj's its value as the virtual `:dirty` field (§3a), so the frontend learns dirtiness from the projection it already refetches — never a direct query. Each *flip* emits a per-piece `:piece-dirty-changed` through the shared `PieceChangeNotifier` seam (`notify-piece-change! [piece-id event-type]` — the same seam `:piece-structure-changed` uses, parameterised by type): `mark-piece-dirty!` on the funnel's `false→true` (deferred to commit, §4), `clear-piece-dirty!` on `save-piece`'s `true→false` (a direct emit, outside any transaction). Only the transition fires — an already-dirty mark or already-clean clear is silent, so ~two events per save cycle. The subscribed window refetches on the event, so `:dirty` updates and the title's `●` ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §5), Save enablement, and the close decision all follow. `:piece-dirty-changed` is catalogued in [ADR-0031](0031-Frontend-Event-Driven-Architecture.md).

**Identity preservation — the requirement this flag and the detector both rest on.** The "not identical to the prior value" test above, and the change detector's no-op gate at the write funnel (`(not (identical? before after))`, §3b), only suppress a no-op write if that write actually returns the *identical* structure. The object form of every operation therefore returns the object itself where nothing changes — a value set that is already there, an element moved to where it stands — compared with `identical?`, never `=` (an `=` deep-compare would be O(n) and would torpedo the write path), and the VPD form then returns the piece itself. A no-op write thus yields an identical result: the detector emits nothing and the dirty flag is left as it was. The same contract binds any operation that can be a *semantic* no-op, not only the generic set mutators: `add-musician-reference` — the `:around` that records a musician in a layout's `:musician-uuids` — returns the layout, and so the piece, identically when the musician is already listed, so a duplicating add fires no event and never dirties the piece. That is how the model enforces "a musician appears at most once in a score or part" ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md)) without an exception: duplication is absorbed as a no-op, and the identity gate does the rest.

**A deferred write clears the flag only if the piece is unchanged since its snapshot, and that comparison is `=`.** Saving a piece splits in two: the snapshot is taken the instant the user asks, and the write happens later on the save queue ([ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md) §7). That opens a window in which the piece can be **edited**, since a user carries on working while a large score is being frozen. Clearing the flag on completion regardless would mark as saved a piece whose latest edit exists nowhere but memory — so the user quits without being asked and loses it. The clear is therefore conditional on the piece still being equal to the value that was written.

**The comparison is `=` and not `identical?`, and the reason is the hash-consing daemon.** A sweep landing in that same window replaces the piece value with one that is `=` to it and merely not `identical?` ([ADR-0029](0029-Global-Hash-Consing.md)). Under `identical?` the sweep would block the clear and leave a genuinely saved piece showing as modified — the daemon becoming visible, which ADR-0029 forbids outright. `=` is exactly the equivalence the daemon preserves and an edit does not.

So this document's two comparisons are used in the two places their costs fit, and the difference is not an inconsistency. The funnel's no-op gate uses `identical?` and never `=`, because it sits on the write path where a deep compare over an arbitrary subtree is O(n). This clear is not on the write path: it happens once per save, on the save queue's own thread, after the file is already written.

**What `=` costs on a score that may be an entire Wagner opera**, since "use `=`" must not be recorded as free:

- **Unchanged — O(1) at any size.** The ref still holds the very value that was snapshotted, and `=` short-circuits on identity before comparing anything. This is the ordinary case: a save with no concurrent edit and no sweep.
- **Edited — proportional to depth, not size.** `=` returns false at the first difference, and every sibling subtree on the way down is dismissed by an identity check.
- **A sweep landed in the window — a real deep traversal**, because the substituted values are `=` but not `identical?`, so identity short-circuiting cannot help. Rare, on the queue's thread, after the file is written, and it ends in the flag correctly clearing.

The cost is accepted because of where it falls: the correctness-critical question is whether the piece was *edited*, and inequality is found quickly. Only confirming equality after a transparent rewrite is slow. Were it ever to matter, the O(1) answer is a generation counter bumped by the funnel and therefore blind to the daemon by construction — not adopted, because it is new state for a question existing values can answer.

**Two write funnels, one identity test.** A VPD mutation reaches the piece through one of two funnels, and dirty reads the same `(not (identical? before after))` at each. The general funnel carries the adders, removers, movers, sequence writes, attribute writes, change-set writes and the `individuate` self-transform; its set mutators are the ones above, gating on `identical?` and never `=`, because the value they carry is arbitrary — a whole `:measures` vector, a subtree — where an `=` compare would be the O(n) cost the write path cannot bear. A change-set write (a tempo, a signature, a clef, an instrument change) compares with `=`: the value at one position is small and may arrive over the wire as a fresh object, and a write of the whole set goes through every position in any case. Where nothing differs, the change set comes back identical, and so does the piece. Piece settings travel through a separate funnel, `vpd-mutate-setting`, which observes the same no-op-returns-identical invariant through its own gate: `identical?` first, then `=`, on the setting value. Here `=` is admissible because a setting is a small scalar, and it is needed because a setting arriving over the wire may be a fresh object — `=` to the stored value but not `identical?` to it (a non-cached number, a string) — so an `identical?`-only gate would rebuild the piece and mark a genuine no-op as dirty. (`=` short-circuits on identity within `Util/equiv`, so the leading `identical?` reads for clarity and mirrors the general funnel's gate rather than earning any speed.) A settings write whose value differs marks the piece dirty; a **piece** setting additionally emits `:piece-structure-changed`, `:settings` being structural on the Piece (§3a), while a setting on any lower entity does not. Note that this funnel reports the slot `:settings` and not the individual setting key, which the setter closes over — so the emission is per-write, not per-setting, and cannot currently be made selective without threading that key through.

### 6. Two emission regimes

One detection mechanism feeds two regimes. They differ in granularity, but the deeper difference is in **subject** — and stating it that way is what keeps them apart:

- **The containers of the music, and how they are configured.** What the piece consists of and how it is set up: membership, ordering, identity, naming, stave participation, and — since piece settings became structural (§3a) — configuration. A change here emits a single `:piece-structure-changed` per transaction, and the subscribed window refetches the whole structural snapshot — no delta, no finer-grained structural events ([ADR-0040](0040-Single-Authority-State-Model.md): the frontend refetches canonical state). The event reaches only that piece's subscribers — per-piece, never broadcast (§3; [ADR-0031](0031-Frontend-Event-Driven-Architecture.md)).
- **The music itself.** Measures, voices, items, the change-sets. A change here emits **no** structure event at all. Its notification is deferred entirely to the invalidations that come out of the asynchronous formatting pipeline (§7), which name what has gone stale in the visual hierarchy.

That is the complete division, and it is a purity property rather than an implementation detail. The projection answers *what the piece is and how it is configured*; the pipeline answers *what the music looks like*. Neither regime can express the other's changes, and neither is consulted about them. A content edit cannot reach the window's panes, and a rename cannot reach the paintlists.

**A caveat on the name.** "Structural" covers more than containment. Besides who plays what, on how many staves and in which layouts, it covers each entity's configuration — which is not containment at all. The trait, the event and the multimethod carry the name regardless; read it as *everything about a piece that is not the music*, which is the line the trait actually draws, rather than literally the piece's structure.

**One write can legitimately drive both regimes, and that is not a contradiction.** A piece setting is projected, so writing one emits `:piece-structure-changed` — but a setting such as beam thickness or the default music font also changes how the music is *drawn*, and that consequence travels as formatting invalidations. The two are not alternatives and must never be collapsed into one event: one refreshes what the window says the piece is, the other refreshes what the score looks like. §3a records the same separation from the settings side, and [ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §6 from the window's.

Both regimes honour the same principle: an event carries identifiers of what is stale, not a delta ([ADR-0022](0022-Lazy-Frontend-Backend-Architecture.md)). The single-event-per-transaction rule of §4 is **specific to structure** and must not be read as governing formatting.

### 7. Formatting-pipeline invalidations

This is the other half of the division in §6: how a change to the **music** — and to anything else that alters how the music is drawn — becomes visible. This ADR specifies where change is *detected*; the regime that turns a musical change into visible output is specified in **[ADR-0028 §Staleness: The State That Drives Incremental Formatting](0028-Hierarchical-Rendering-Pipeline.md#staleness-the-state-that-drives-incremental-formatting)**, which is its home. Read that section for the state, its structure, and the invariants; what belongs here is only how it meets this mechanism.

- **A single change may produce more than one invalidation, at different levels of the visual hierarchy** — layout, page, system, stave, measure (the levels [ADR-0022](0022-Lazy-Frontend-Backend-Architecture.md) enumerates). *Which* levels and *how many* are the formatting engine's decision, not the detector's; the sequence is consolidated by subsumption, a containing invalidation absorbing the finer ones it covers, under the rule ADR-0028 states.
- **Detection marks; the pipeline derives.** A change records a stale mark at the level where it occurred, with the stage it starts from, and nothing more. The fan-out — a measure implying its system, a system implying its page — is the pipeline's own knowledge of its stage dependencies, computed at formatting time and never written into the marks. This is the §1 rule seen from the formatting side: one detection point, and no downstream layer re-deriving what changed by diffing state.
- **Undo needs no part in it.** Because the marks live in the piece, an undo snapshot carries its own staleness state, so a restore is self-consistent without marking, recording touched VPDs, or diffing before against after ([ADR-0015](0015-Undo-and-Redo.md) §"A restore announces; it does not detect").
- **Its inputs are not only content edits.** A **setting** that governs how the music is drawn — beam thickness, the default music font — reaches the pipeline too, on top of the structure event its write already emits (§6). Settings are therefore the one place where both regimes fire for a single write, and legitimately so.
- **A formatting pass dirties the piece** (§5), and formatting must be a fixpoint or autosave and the pipeline drive each other indefinitely. ADR-0028 states the invariant and the reason.

These invalidations are forward staleness signals out of formatting; they do not let the renderer renegotiate semantic or layout decisions — the rendering boundary holds.

## Sequence Diagrams

### From a structural change to the refetched window

A single structural mutation — here, adding a musician — detected at the funnel, emitted once on commit, and consumed by the piece window as invalidate → refetch.

```mermaid
sequenceDiagram
    participant FE as Piece Window<br/>(*piece-state)
    participant SRV as SRV / gRPC
    participant BE as Backend<br/>(vpd-transact funnel)
    participant AG as Notifier agent
    participant ER as Event Router

    FE->>SRV: add-musician [vpd] piece-id m
    SRV->>BE: ExecuteMethod (VPD form)
    Note over BE: dosync alters piece-ref,<br/>then the structural trait fires
    Note over BE: first change in the tx, so the gate is set<br/>and one send is held to commit
    BE-->>SRV: {:ok ...}
    SRV-->>FE: {:ok ...}
    BE->>AG: on commit, dispatch
    AG->>ER: :piece-structure-changed {:piece-id}
    ER->>FE: :piece-structure-changed (per-piece → this window)
    FE->>SRV: get-piece-structure [] piece-id
    SRV->>BE: ExecuteMethod
    BE-->>SRV: structural snapshot
    SRV-->>FE: snapshot
    Note over FE: apply to *piece-state (latest-wins: newer :timestamp only),<br/>then cljfx re-renders
```

### One event per outermost transaction

A composed transaction with many structural changes yields exactly one event; the gate is set once, and because it is a ref it rolls back with the transaction so a retry still emits exactly once.

```mermaid
sequenceDiagram
    participant OP as Composed op<br/>(with-coalesced-structural-change: Import XML)
    participant SC as Transaction scope<br/>(gate ref)
    participant AG as Notifier agent
    participant ER as Event Router

    OP->>SC: open outermost scope (dosync, gate = false)
    OP->>SC: change 1 (add-musician)
    Note over SC: gate false, so set true and<br/>schedule one send (held to commit)
    OP->>SC: changes 2 ... N
    Note over SC: gate true, so schedule nothing
    Note over SC,AG: on retry the held send is discarded<br/>and the gate ref rolls back, re-scheduling once
    SC-->>AG: commit, dispatch exactly one
    AG->>ER: one :piece-structure-changed {:piece-id}
```

### From a Save to the retitled window

A full save records new provenance and emits one event — not a VPD mutation, but a change to the projection's virtual `:filename` (§3a). The window refetches, and the title watch retitles from the new filename with its extension stripped.

```mermaid
sequenceDiagram
    participant FE as Piece Window<br/>(*piece-state, title watch)
    participant SRV as SRV / gRPC
    participant BE as Backend<br/>(save-piece)
    participant PM as Piece Manager<br/>(provenance)
    participant ER as Event Router

    FE->>SRV: save-piece piece-id dir-token leaf
    SRV->>BE: ExecuteMethod
    Note over BE: append .ooloi unless .ool/.ooloi,<br/>write the file
    BE->>PM: record-piece-provenance {:path :modified}
    BE->>PM: record-piece-baseline — what was written is what the piece is now clean against
    Note over PM: the baseline is established when the piece enters<br/>the manager and replaced by every successful save,<br/>so a restore can always ask what a save would reproduce
    BE->>ER: :piece-structure-changed {:piece-id} (direct emit)
    BE-->>SRV: true
    SRV-->>FE: true
    ER->>FE: :piece-structure-changed (per-piece → this window)
    FE->>SRV: get-piece-structure [] piece-id
    SRV->>BE: ExecuteMethod
    Note over BE,PM: project the piece, conj :filename<br/>= provenance leaf (extension intact)
    BE-->>SRV: snapshot {..., :filename "score.ooloi"}
    SRV-->>FE: snapshot
    Note over FE: apply to *piece-state — the title watch sees<br/>:filename change → set-window-title! "score"<br/>(.ooloi/.ool stripped)
```

## Rationale

- **One funnel** makes detection both unforgettable and unambiguous: a new mutator cannot escape it, and two layers cannot disagree about what changed.
- **Keying on the VPD shape** is not an implementation accident but the boundary of accepted, observable operations — exactly the set that should notify, and the only set a remote client can express.
- **Agent deferral plus a ref gate** is the one combination correct under both retry and composition; deferral alone multiplies events, and a non-transactional flag drops them on retry.
- **A declarative trait** keeps the structural set honest and extends to plugin-defined entities without touching the funnel.
- **Dirty outside the piece** keeps undo/redo and save clean and follows the same separation as every other piece-adjacent piece of session state.
- **Coarse structure, fine formatting** lets the cheap central structural signal stay simple while leaving the formatting regime the multiplicity it genuinely needs.

## Consequences

- The structural slice — the trait, the agent-deferred emit, and the single-event coalescing including its retry behaviour — is built first, alongside the introduction of `:piece-structure-changed` and the piece window's real backend connection.
- The transaction scope of §4 is reused: undo/redo grouping names the same scope, so a composed operation is one named undo step *and* one event by the same boundary. A continuous gesture spans many such boundaries, one event each, and stays one undo step ([ADR-0015](0015-Undo-and-Redo.md#continuous-gestures-one-undo-step)).
- The dirty flag is built when a piece window can display it; capturing and restoring dirty within undo/redo snapshots arrives with piece-content undo/redo.
- Composition is written with the scope primitive, not a bare `dosync`, wherever a single event — or a single named undo step — is wanted.
- Detecting content changes for automatic undo labelling, and the formatting-pipeline invalidations of §7, are later consumers that extend this mechanism without changing §1–§4.

## Related Decisions

- [ADR-0040: Single Authority State Model](0040-Single-Authority-State-Model.md)
- [ADR-0022: Lazy Frontend-Backend Architecture](0022-Lazy-Frontend-Backend-Architecture.md)
- [ADR-0018: API, gRPC Interface and Events](0018-API-gRPC-Interface-and-Events.md)
- [ADR-0031: Frontend Event-Driven Architecture](0031-Frontend-Event-Driven-Architecture.md)
- [ADR-0015: Undo and Redo](0015-Undo-and-Redo.md)
- [ADR-0053: The Piece Window and Piece Preferences](0053-Piece-Window-and-Piece-Preferences.md)
- [ADR-0054: Automatic Semantic Naming and Numbering of Musicians and Instruments](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md)
