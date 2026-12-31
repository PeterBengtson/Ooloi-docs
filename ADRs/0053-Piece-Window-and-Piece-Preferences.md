# ADR-0053: The Piece Window and Piece Preferences

## Status

Implemented

## Table of Contents

- [Context](#context)
- [Decision](#decision)
  - [1. The window is the piece's manifestation](#1-the-window-is-the-pieces-manifestation)
  - [2. Direct manipulation, not modes or dialogs](#2-direct-manipulation-not-modes-or-dialogs)
  - [3. Anatomy: the two panes](#3-anatomy-the-two-panes)
    - [Opening a layout](#opening-a-layout)
    - [Every level rests closed until it is opened](#every-level-rests-closed-until-it-is-opened)
    - [The window remembers its layout](#the-window-remembers-its-layout)
  - [4. Drag-and-drop across the workspace](#4-drag-and-drop-across-the-workspace)
    - [Move and copy](#move-and-copy)
    - [Spring-loaded expansion](#spring-loaded-expansion)
    - [Shared selection and drag infrastructure](#shared-selection-and-drag-infrastructure)
    - [Where a drop lands](#where-a-drop-lands)
    - [References, not copies](#references-not-copies)
    - [The ordinary musician API, on a layout](#the-ordinary-musician-api-on-a-layout)
    - [The complete verb family, and two layers](#the-complete-verb-family-and-two-layers)
    - [A layout never refers to what is gone](#a-layout-never-refers-to-what-is-gone)
    - [A musician appears at most once in a layout](#a-musician-appears-at-most-once-in-a-layout)
    - [One gesture is one transaction](#one-gesture-is-one-transaction)
    - [An inline edit is one call, unless a name is derived from it](#an-inline-edit-is-one-call-unless-a-name-is-derived-from-it)
    - [Destructive gestures are guarded](#destructive-gestures-are-guarded)
    - [A gesture is a network-transparent ACID transaction](#a-gesture-is-a-network-transparent-acid-transaction)
  - [5. The window title](#5-the-window-title)
  - [6. Piece Settings: the Piece Preferences window](#6-piece-settings-the-piece-preferences-window)
    - [Spacing settings show what they can move](#spacing-settings-show-what-they-can-move)
  - [7. Piece-owned windows](#7-piece-owned-windows)
  - [8. Everything under undo/redo](#8-everything-under-undoredo)
- [Sequence Diagrams](#sequence-diagrams)
  - [A drag-and-drop gesture: one batch, one event, one undo step](#a-drag-and-drop-gesture-one-batch-one-event-one-undo-step)
  - [A settings change: two channels, for the piece and for the score](#a-settings-change-two-channels-for-the-piece-and-for-the-score)
- [Rationale](#rationale)
- [Consequences](#consequences)
- [Related Decisions](#related-decisions)

## Context

The Piece Window is Ooloi's central workspace: the place where a piece is assembled, where its musicians and layouts are arranged, and from which its scores and parts are opened. Most of a working session happens here. Yet the window has had no single architectural home — its behaviour was implied across a dozen decisions, each contributing a fragment (the pieces' structure, undo, settings, collaboration, the rendering boundary, the UI specification format, change detection) without any one of them describing the window whole.

This ADR is that description. It states what the window *is*, what it shows, how each gesture within it reaches the backend, how its title behaves, how a piece's own settings are edited, and how everything done in it is undoable. The window is specified here as the destination — the finished workspace — in the present tense, as invariants, not as a sequence of steps towards it.

Foundations this builds on:

- **[ADR-0040](0040-Single-Authority-State-Model.md)** / **[ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)** — the piece exists only on the backend and the frontend is terminal; the window shows and manipulates state it does not own.
- **[ADR-0022](0022-Lazy-Frontend-Backend-Architecture.md)** / **[ADR-0031](0031-Frontend-Event-Driven-Architecture.md)** — an event names what is stale, not a delta; per-piece events are routed to the piece's window.
- **[ADR-0052](0052-Change-Detection-and-Event-Generation.md)** — how a backend mutation becomes the single `:piece-structure-changed` event the window consumes, and the structural projection it refetches.
- **[ADR-0042](0042-UI-Specification-Format.md)** — the UI specification format, the declarative window pipeline, and the title-decorator and modal machinery the window is built from.
- **[ADR-0016](0016-Settings.md)** / **[ADR-0043](0043-Frontend-Settings.md)** — piece settings, and the frontend settings window whose interface the Piece Preferences window mirrors.
- **[ADR-0015](0015-Undo-and-Redo.md)** — backend undo/redo, one stack per piece.
- **[ADR-0011](0011-Shared-Structure.md)** / **[ADR-0012](0012-Persisting-Pieces.md)** — the piece as a pure tree of musicians and layouts, and its UUID identity.

## Decision

### 1. The window is the piece's manifestation

A Piece Window is a live view of, and a workspace over, one piece. The piece exists only on the backend ([ADR-0040](0040-Single-Authority-State-Model.md)); the window holds no authoritative piece state of its own. What it shows is a projection of backend state — the structural snapshot ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a) for its panes, paintlists ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)) for the scores and parts opened from it — refetched whenever the backend reports that projection stale. Every edit the user makes is an accepted operation submitted to the backend, never a local mutation the backend later reconciles: there is nothing to reconcile, because the window never held a competing copy.

The litmus test of [ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md) governs the window as it governs rendering — discard the window entirely, rebuild it from backend state, and the result is identical. The window is fully recomputable from model and layout and introduces no semantic state of its own. It decides nothing about the piece; it presents what the backend has decided, and turns the user's gestures into operations the backend will decide upon.

### 2. Direct manipulation, not modes or dialogs

The window is operated by direct manipulation: the user drags, drops, clicks, and edits in place. It has no application modes — no state in which the same gesture means different things — and it opens a modal dialog only to confirm an irreversible loss, never to gather routine input.

This is a deliberate reversal of the older style in which arranging a score means working through a nested sequence of modal dialogs, and in which the meaning of a click depends on which tool or mode happens to be active. That style pushes the program's state machine onto the user, who must hold it in the head; it is the source of mode errors, where the correct gesture in the wrong mode does the wrong thing; and each dialog interrupts the work to ask a question out of its context. Direct manipulation removes that burden. Assembling a piece — adding a musician, giving it an instrument, placing it in a score, extracting its part — is a matter of dragging visible things onto visible places and seeing the result at once. The structure is edited where it is shown, in the panes that show it.

Inline editing displaces the settings-dialog habit as well: a musician's or a stave's definitional fields are edited in the pane, in place, rather than in a window that opens over the work and must be dismissed before the work resumes. The only dialogs the window raises are the confirmations of destructive acts (§4) and the Piece Preferences window (§6), and the latter is a calm, non-blocking surface rather than a modal interruption.

### 3. Anatomy: the two panes

A Piece Window is a `BorderPane`: a `SplitPane` fills its centre and a button bar sits along the bottom. The split pane holds the window's two panes — **Musicians** on the left, **Layouts** on the right.

The window is built from a pure spec function and the declarative window pipeline ([ADR-0042](0042-UI-Specification-Format.md)). `piece-window-spec` is a pure function of the window's state returning the cljfx description of the BorderPane, its two panes, and the button bar; `show-piece-window!` publishes one `:window-open-requested` event carrying that spec function, the window's event handler, and its state atom, and the UI Manager's pipeline does the rest — renderer, mounting, registration, locale and theme reactivity, geometry persistence, and teardown. Each call opens an independent window with isolated state, so any number of pieces are open at once. The window's lifecycle hooks carry what the declarative keys cannot express: `:window/on-open` and `:window/on-close` subscribe and unsubscribe it from its piece's backend events ([ADR-0031](0031-Frontend-Event-Driven-Architecture.md)), and the close gesture — the native window-close (`:window/on-close-request`), File > Close, and its keyboard shortcut, all routed through one `close-piece!` — resolves unsaved changes before the window goes, **gated on the dirty flag first**: a **clean** piece just closes — with or without a recorded location — an unedited piece is never prompted; a **dirty** piece is *asked* — Save, Don't Save, or Cancel — through the platform-customary confirmation ([ADR-0042](0042-UI-Specification-Format.md)). **Save** writes it — a *named* piece (one with a recorded location) in place, a *no-location* (Untitled) piece through the save-mode picker (cancellable, [ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md)) — then closes; **Don't Save** discards and closes, writing nothing (a named piece's file on disk is untouched, an unnamed piece is never recorded); **Cancel** leaves the window open, the piece unchanged. A Close *asks*; it never silently saves — the explicit Save gesture is the only unprompted write. The dirty term reads the closing window's projected `:dirty` ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §5), the same field Save enablement reads.

**The Musicians pane** shows the piece's musicians, top to bottom, each an openable pane over its instruments and their staves. A musician, an instrument, or a stave is edited in place: opening it reveals its definitional fields — name, short name, transposition, ranges, clefs — edited inline (§2), never in a separate dialog.

**The Layouts pane** shows the piece's layouts, its scores and parts. Each Layout carries **`:musician-uuids`**, an ordered vector of the UUIDs of the musicians it renders; the pane reads that vector to draw each layout's contents in order. A layout listing many musicians is a score; a layout listing one is a part; the distinction is the length of the vector, not a separate kind of thing. Single-clicking a musician shown within a layout selects it; double-clicking navigates to that musician in the Musicians pane and opens its editor there in place — the select-and-open interaction the Instrument Library uses for its instruments, over the shared selection model (§4). Because the same musician appears in the Musicians pane and in every layout that lists it, the selection is tagged with the context it was made in, so the highlight is confined to the occurrence clicked rather than lighting up every copy. The Layouts pane is a second, layout-oriented view onto the same musicians the Musicians pane shows; it never holds a copy of them.

**The button bar** carries the window's actions, among them the button that opens this piece's Preferences window (§6).

#### Opening a layout

A layout opens into a window of its own — its score or its part (§7) — by three routes, and **all three act on the selection** rather than on a row. Select five parts and any of them gives five windows.

**Double-clicking** a layout opens every selected layout. Where the row double-clicked is not already selected the first click selects it, replacing what was selected before, so double-clicking a single row opens exactly that layout — not as a special case but as the same rule over a selection of one. Where the row *is* part of a multi-selection, every member opens, and a gesture on any one of them will do it.

**Enter** does the same from the keyboard, on whatever is selected. It is not a convenience bolted onto the mouse gesture but the same act reached without one: a pane navigated by arrow keys needs a way to open what the arrows have reached, and a user who never touches the mouse must be able to work the pane at all. This is Ooloi's established activate gesture rather than a rule invented here — the piece picker already opens the selected entry on Enter, over the same `activate-key?` predicate, and the Layouts pane is its second consumer.

**Enter inside an editor field commits that field and opens nothing.** Enter already means *commit* in every editable row (§2, and [ADR-0042](0042-UI-Specification-Format.md) §*Editor Field Commits*), and a layout can be open with its name field focused, so the two meanings meet on the same key. The one in the field wins, because that is where the user is typing. This is the rule the pane already applies to Delete — which deletes the selection, except inside a field, where it deletes a character — and Enter joins it rather than being excepted from it.

**File ▸ Open**, and its accelerator, is the same act again from the menu.

Acting on the selection rather than the row is what makes multi-selection in the Layouts pane worth having. The pane already assembles a selection to drag as a unit (§4); were opening confined to the row under the cursor, a composer extracting a wind section would open its parts one after another for no reason but that.

Open reads the **foremost** window, so it changes meaning only where the meaning is unambiguous: a Piece Window with layouts selected is the one context in which Open opens layouts. Everywhere else — no selection, a selection of musicians rather than layouts, or any other window in front — it keeps its other meaning and raises the piece picker to open a piece ([ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md)). One command, two objects, decided by what is in front of the user and what is selected in it; the command is never disabled, because there is always one of the two it can do.

#### Every level rests closed until it is opened

A container opens because the user asked to see inside it, never because it has just been created: dragging an instrument in to make a Musician, the user already knows what they dragged, so opening the new row to show it spends the editing surface on something the gesture has already said. Neither pane's closed row hides what it holds — a Musician's header carries the doubling annotation, which names every instrument the player holds ([ADR-0054](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md) §7), and a Layout with no name of its own takes its title from what it lists, so a score of ten musicians says as much on its row. The one gesture that does need to see inside a container — placing a doubling into an existing Musician — is served by the spring-loaded expansion of §4, which opens the hovered target under the drag.

#### The window remembers its layout

Beyond where it sits on screen, a piece window persists how its two panes were arranged, so reopening a piece restores the workspace exactly as it was left. Each pane's `>` expansion — which musicians, instruments, and staves are open in the Musicians pane, which layouts and their musicians in the Layouts pane — and the `SplitPane` divider position ride the window's own persisted record (the geometry record of [ADR-0042](0042-UI-Specification-Format.md), keyed by the piece's UUID, stable across sessions, [ADR-0012](0012-Persisting-Pieces.md) §4), written as the window closes and read back as it opens. Only explicit toggles are recorded — the expansion state is a map, not a set — so a pane the user never touched rests closed, and a piece last saved before this state was ever recorded opens closed throughout.

### 4. Drag-and-drop across the workspace

Every change to the piece's *makeup* — what it contains, and in what order — is a drag, a drop, or a deletion. The gestures form a small, uniform grammar; what a drop does is determined by what is dragged and where it lands. Editing an entity's own definitional fields is the other half of the window's work and takes a different route, stated at the end of this section.

| Drag | Onto | Result |
|---|---|---|
| An Instrument Library instrument | empty space in the Musicians pane | A new Musician is created, wrapping a copy of the instrument |
| An Instrument Library instrument | an existing Musician | The instrument is added to that Musician as a doubling |
| An instrument dragged out of a Musician, with the clone modifier held | empty space in the Musicians pane | A new Musician is created, wrapping a copy of that instrument |
| An instrument dragged out of a Musician, with the clone modifier held | a *different* Musician | The instrument is copied into that Musician as a doubling; the source Musician keeps its own |
| A stave, with the clone modifier held | elsewhere within its own Instrument | The stave is cloned in place, with a freshly regenerated id |
| A stave dragged out of an Instrument, with the clone modifier held | a *different* Instrument | The stave is copied into that Instrument (appended); the source Instrument keeps its own |
| A Musician, with the clone modifier held | the Musicians pane | The whole Musician is cloned — a second musician with the same instruments and freshly regenerated structural ids |
| A Musician | elsewhere within the Musicians pane | The musician is reordered |
| One or more Musicians | empty space in the Layouts pane | A new Layout is created whose `:musician-uuids` are exactly the dragged musicians — many make a score, one makes a part |
| A Musician | a position within an existing Layout | The musician's uuid is inserted into that layout's `:musician-uuids` at the drop position |
| _(double-click)_ | a Layout | Every selected layout's own window opens, showing its score or part — as **File ▸ Open** also does (§3) |

#### Move and copy

**Move and copy.** The transfer mode follows the platform convention, carried by JavaFX's `TransferMode/COPY_OR_MOVE` so the operating system supplies the drag cursor that distinguishes the two. A plain drag **moves**: it reorders within a pane, or assigns a musician to a layout — the musician stays where it is and the layout gains a reference to it. A drag with the clone modifier held (⌥ on macOS, Ctrl elsewhere) **copies**: it clones the dragged entity, regenerating the structural ids of the copy. On the score page the same key makes a change in every system of the layout ([ADR-0061](0061-Local-and-Global-Changes-in-the-User-Interface.md)). The one drag that is always a copy, whatever the modifier, is a drag out of the Instrument Library: the library is global and authoritative ([ADR-0045](0045-Instrument-Library.md)), a catalogue the piece copies from rather than a container it draws from, so dropping a library instrument always leaves a fresh copy in the piece and never depletes the library.

#### Spring-loaded expansion

**Spring-loaded expansion.** A container closed at the moment of a drag is not a dead end. Hovering a compatible drag over a *collapsed* container — a stave over a closed Instrument, an instrument over a closed Musician, a Musicians selection over a closed Layout — opens it after a short dwell, so the drop lands inside where the user can see it, rather than being rejected. The behaviour belongs to the drop *target*, not the drag: a container opens for any drag it would accept, whatever the drag's source or window (an Instrument-Library instrument opens a closed Musician exactly as a within-pane one does). The dwell distinguishes a deliberate hover from a cursor merely passing over on its way elsewhere. A drop needs no dwell: a closed container that accepts one opens at once, however quickly the drop follows, so that what was dropped is seen to land.

#### Shared selection and drag infrastructure

**Shared selection and drag infrastructure.** Selection and drag-and-drop are shared infrastructure, not per-pane code. The Instrument Library and both piece-window panes use the same openable-pane component — its drag-over event filter and its selection support — and the same selection model: **one selection, tagged with the context it was made in** (which pane, and which layout for a musician shown inside one), so the same musician — which appears in the Musicians pane and in every layout that lists it — highlights only where it was clicked, not in every copy. A multi-selection is assembled in a pane and dragged as a unit (all of a piece's musicians selected and dragged to the Layouts pane at once), and clicking a selectable entity selects it. Selection-on-drag holds throughout: beginning a drag on an unselected entity selects it first.

#### Where a drop lands

**Where a drop lands is one calculation, not one per surface.** A reorder needs an answer to a single
question — *between which two rows was the cursor released?* — and that question has one answer
everywhere, so it is computed in one place: `compute-rows-drop-target-id`, a scan over any container's
rows, with `staff-drop-target-id` wrapping it for an instrument editor's stave rows. The drop lands
after the **last row whose visual midpoint lies above the cursor** in scene coordinates, or at the
front when the cursor is above all of them. Consequently an off-row release is never a special case. The enclosing scroll pane accepts the
drag across its **whole viewport**, so a release in a gap between rows, on a header, or below the last
row is resolved by the same arithmetic rather than rejected; the drop handler receives an insert
position, not a hovered row, and never needs a fallback for "released on nothing".

Two consequences of *what a drop means* fall out of that one calculation. **A move excludes the
dragged rows from the scan** — they are about to vanish from their old places — so a drop inside the
dragged block resolves to the row above it and the gesture is a no-op by value rather than an error to
detect. **A copy counts every row**, because the original stays put and the copy belongs at the
cursor. And because a container marks itself as the hovered one, a drop over a *foreign* container is
a no-op: a gesture that resolves a position in one container but lands in another does nothing, which
is what makes cross-container drags an explicit part of the grammar above rather than an accident of
geometry.

#### References, not copies

**References, not copies.** Because a layout holds `:musician-uuids` — references at musician granularity, never copies — the two panes cannot diverge. Adding an instrument to a musician, a doubling, appears in every score and part that lists that musician with no further edit, and renaming a musician renames it wherever it appears; reordering within one layout, by contrast, touches only that layout's vector. The Musicians pane owns the musicians; the Layouts pane composes them by reference.

#### The ordinary musician API, on a layout

**The ordinary musician API, on a layout.** That a layout *references* musicians rather than *owning* them is an implementation choice the API hides completely. The standard polymorphic musician operations work on a layout target as though it nested Musicians: `add-musician` on a layout records a reference, `reorder-musician` on a layout reorders its references, and cloning a piece remaps them — each carried, transparently, by `:around` methods on the generic operation (the reference-maintenance family). A client's VPD form applies the object form at its address ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §2), so each obligation is written once, where it can be met. What the layout can do alone, recording, reordering or dropping a reference, is an `:around` on the object form. What only the piece knows, whether a musician is in it and which staves were theirs, is an `:around` on the VPD form. Removal has two scopes and the one verb serves both: removing a musician from a *layout* drops only that reference — the musician stays in the piece and in every other score or part — while deleting the musician from the *piece* additionally prunes its reference from every layout that listed it (referential integrity). A caller — the window's drop handler, a script, a plugin, or backend code — writes the natural operation and never needs to know, or work around, the flat-id-vector representation. And because `:musician-uuids` is a structural slot of the Layout, every such write is detected and projected *by construction* ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3), so the coverage is complete with no per-operation wiring; should a future gesture need an operation not yet redirected to a layout, a failing test surfaces the one missing `:around` rather than a silent gap.

#### The complete verb family, and two layers

**The complete verb family, and two layers.** The redirect is not special to `add`/`reorder`/`remove`: every musician verb works on a layout target, each an operation on its references.

| On a layout `[:l n]` | Effect on `:musician-uuids` |
|---|---|
| `add-musician … M` | append `(:id M)`, `M` a musician of the piece, or a map with only the id of one (idempotent — at most once) |
| `remove-musician … idx` | drop the idx-th reference; the musician stays in the piece |
| `reorder-musician … ids target` | id-based block reorder of the references |
| `get-musician … idx` | resolve the idx-th reference → the referenced `Musician` |
| `get-musicians …` | resolve every reference → the `Musician`s, in the layout's order |
| `set-musician … idx M` | set the idx-th reference `= (:id M)`, `M` as for `add-musician` |
| `move-musician … from to` | index-based reposition of one reference |
| `copy-musician … src to` | **refused (throws)** — a layout lists each musician at most once, so a reference cannot be duplicated |

**A musician is given in full, or by the id alone, and anything else is refused.** The id, `{:id …}`, is all that a layout needs. It still means the same musician when someone else has reordered them in the meantime, which a VPD does not. It is what the window sends, since what it holds of a musician is a map of the projection and not a Musician ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a).

Reads resolve to `Musician` records in the layout's order (not the piece's). **`copy-musician` on a layout is refused — it throws**: a layout lists each musician at most once (uniqueness — `add-musician` is idempotent), so a reference cannot be duplicated, and there is no `individuate` to rescue it (a `[:l n idx]` VPD cannot descend into a musician). To place a distinct copy of a musician in a layout, clone it at the piece (`copy-musician []` clones — a structural copy is a fresh-id clone) and reference the clone with `add-musician [:l n]`. `copy` is the one musician verb that does not extend to a layout. These are the api/SRV surface. Beneath them is a second, **backend-only** family — the internal accessors of the `:musician-uuids` vector itself: `get-`/`set-musician-uuid`, `get-`/`set-musician-uuids`, `add-`/`remove-musician-uuid`, declared `:vpd-category` **without `:api`**. No client ever calls a `*-musician-uuid` operation or writes `:musician-uuids` directly; the public verb maintains the vector on the caller's behalf, through the reference-maintenance family, which uses those internal accessors as its primitives. `set-musician-uuids` (internal primitive) and `set-musician [:l n]` (public verb) are different operations at different layers, not two names for one. The internal vector is declared `:no-move :no-copy` (and, without `:has-id`, has no `reorder-musician-uuid`): not a claim that a layout cannot be moved-within — it plainly can, through `move-musician [:l n]` — but only that the redirects maintain the vector through whole-vector `set-musician-uuids`, so per-item mover primitives on the internal vector are never needed. (`copy-musician [:l n]` is refused, above — a reference cannot be duplicated — which is a separate matter from the internal vector's `:no-copy`.)

#### A layout never refers to what is gone

**No operation leaves a layout referring to a musician the piece does not have, or to a stave that none of the musicians it lists has.** A layout refers by id to its musicians, in `:musician-uuids`, and to staves, in its barlines (`:barlines`, [ADR-0059](0059-Instruments-Names-Brackets-Braces-and-Barlines.md)). No musician, instrument or stave knows that a layout refers to it. Each operation keeps the references right by itself, by VPD and, where it has the piece in hand, in its object form, since a plugin may call any one of them; nothing is repaired afterwards.

| Operation | What it does about the references |
|---|---|
| `remove-musician`, `remove-instrument`, `remove-staff` | drops those to what is gone: from every layout where it is deleted from the piece, from the one layout where a musician is taken out of it. An id that something in the piece still has is kept, so that an instrument moved to another musician keeps what is said of its barlines |
| `set-musician`, `set-instrument`, `set-staff`, `set-layout` | writes the same object back, edited, and throws where its id is not the one in that position. References to staves the edited object no longer has are dropped. On a layout, `set-musician` changes which musician the position refers to, and the references to the staves of the one no longer listed are dropped |
| `add-layout`, `set-layout` | drops references to staves of musicians the layout does not list, and throws for an id that nothing in the piece has |
| `add-musician` and `set-musician` on a layout | throws for an id that is no musician's in the piece |
| `set-barlines` on a layout, and the operations on its selected barlines | throws for an id that is no stave's of a musician the layout lists. `remove-barline-overrides` and `show-barlines`, which only take away, find nothing there to change |
| `individuate` | throws on a musician, an instrument or a stave where a layout refers to it, or to one of its staves, or a musician's instrument change refers to it, and nothing else in the piece has that id. A copy just added passes |

**A musician's instrument changes are kept right in the same way.** Each refers by id to one of the musician's own instruments. `remove-instrument` takes the changes to that instrument along, and a copied musician changes between its own.

The user's brackets and braces, `:brackets`, refer to nothing by id. They describe instruments by what these say of themselves, and an operation that renames an instrument renames it there too ([ADR-0059 §The User's Changes, by Their Meaning](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#the-users-changes-by-their-meaning)).

A refusal is thrown inside the transaction, so that nothing is written, and its message holds the id, the operation and the layout, since only the message reaches a client ([Polymorphic API Guide](../guides/POLYMORPHIC_API_GUIDE.md#error-surfacing-contract-response-data-client-side-throw)).

**Musicians, instruments, staves and layouts are set one at a time.** No operation gives a whole list of them: adding, removing, reordering, copying and setting one cover every use. An id is read with `get-id`, and no client sets one.

#### A musician appears at most once in a layout

**A musician appears at most once in a layout.** A score or part lists each of its musicians once. This is a model invariant, enforced on *every* path, `api`/`SRV` included: adding a musician already listed is a no-op that returns the piece identically — no `:piece-structure-changed`, no dirty flag ([ADR-0052](0052-Change-Detection-and-Event-Generation.md)) — and never an error the caller must handle, because duplication is not a fault but a request the model simply absorbs. The gesture honours it too: a Musicians selection dropped onto a layout that already lists any of them is **refused** — the whole drop composes nothing, the first refused drop in the workspace: the descendant drag-over filter overrides the pane-wide accept with an empty transfer-mode set. Its intended affordance is the operating system's *no-drop* cursor, though on macOS that cursor does not currently appear during the refused drag-over (its behaviour on Windows and Linux is unverified); the refusal itself holds on every platform. A drop onto empty space always creates a fresh layout, which can never duplicate.

#### One gesture is one transaction

**One gesture is one transaction.** Every gesture above is a single atomic operation on the piece. The window does not stream a gesture to the backend as separate edits and leave the backend to infer their grouping; it composes the gesture itself into an explicit list of backend calls and submits that list as one `SRV/atomic` batch — a vector of `{:method-name :vpd :piece-id :parameters}` operations executed inside one backend STM transaction. Dragging several musicians onto the Layouts pane to make a score is therefore not several operations but one: the window builds the call list — add a new layout, then `add-musician` each dragged musician onto it (the backend records each reference in the layout's `:musician-uuids`; the window never writes that vector, and no client operation sets it) — submits it once, and the backend commits it once. This differs from how the Instrument Library edits its catalogue, where the backend derives the effective change from a submitted new version ([ADR-0045](0045-Instrument-Library.md)); the Piece Window knows the calls a gesture comprises and groups them itself.

That single transaction yields, by [ADR-0052](0052-Change-Detection-and-Event-Generation.md), exactly one `:piece-structure-changed` event for the piece — its structural coalescing scope collapses the transaction's changes to one event — delivered per-piece to this window, which refetches the structural snapshot and re-renders. And by [ADR-0015](0015-Undo-and-Redo.md) the same transaction boundary is one named undo step. One gesture is one transaction, one event, one refetch, and one entry on the piece's undo stack.

#### An inline edit is one call, unless a name is derived from it

**An inline edit is one call.** A gesture that changes the piece's makeup composes a list of operations because it *is* several operations. Editing an entity's own field is not: a name, an abbreviation, a number, a range, a transposition, a clef is one slot on one entity, and it reaches the piece as one granular call on that entity's own VPD — `(SRV/set-<attr> vpd piece-id value)`, addressed `[:m mi]`, `[:m mi ii]`, `[:m mi ii si]` by level. The editors announce every edit at field granularity and the window keeps that granularity; it does not accumulate a form and submit an entity, which is how the Instrument Library edits its catalogue ([ADR-0045](0045-Instrument-Library.md)) and deliberately not how a piece is edited.

Being one operation, such an edit needs no name from its caller: the gRPC boundary derives the undo step's label from the operation it invoked ([ADR-0015](0015-Undo-and-Redo.md) §Mutation Sites), so the Edit menu offers to undo *Set Name* with nothing composed for the purpose. Grouping a lone call into a batch would take that away and substitute the batch default, which is a worse label for a truer one.

**Unless the slot it writes is one some other name is derived from.** A musician takes its identity from its main instrument and a layout takes its name from the musicians it lists ([ADR-0054](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md) §5), so a commit to one of those slots can leave another entity describing something the piece no longer contains. What follows rides the commit's own transaction, because undo must take them together: undoing a rename alone would restore the name and leave the part still called after what it became. The same holds for the three numeral settings, whose window is not this one — a layout's name is composed under them, so changing one re-derives every layout name still in the automation's hands.

Such a commit is therefore a batch, and the only batch in the window that does not name its own act: it carries the key its lone call would have derived, so *Set Name* is what the Edit menu reads whether or not anything followed. Propagation is a consequence of the edit rather than a second act, and telling the user it happened would describe their gesture back to them as something larger than it was.

**A composite field does not mean a batched commit.** Several fields are parts of a larger one — a range half names one end of a map its setter takes whole, a transposition component names one token of a vector, a clef override lives inside the transposition map — and a commit to any of them is a read-modify-write against the entity as it stands, producing one setter call and no more. What a field *looks* like decides nothing.

**And nothing a commit writes is a value the entity already holds.** A commit fires at a moment the control chose, and a moment says nothing about whether anything was typed ([ADR-0042](0042-UI-Specification-Format.md) §*A commit carries a change*), so the question is asked at the control for what was typed and again at the write computation for what was derived. Unticking Transposing brings each stave's written clef into line with its sounding one, and a transposing instrument usually reads the clef it sounds in; a name cleared to ask for its derivation back usually asks for the name already stored. Neither is sent. Tabbing through an entity's fields to read them therefore costs nothing at all — no call, no event, no refetch, no undo step.

**Unticking Transposing** is the one commit that can imply more than one operation, clearing the instrument's transposition and bringing each of its staves' written clefs into line ([ADR-0045](0045-Instrument-Library.md) §Transposition). It is an `SRV/atomic` batch like any other gesture — one transaction, one event, one refetch and one named undo step, exactly as a drop's is — and it carries an explicit name because **the act deserves one**, not merely because it has several operations to compose. Once the no-op stave writes are dropped it commonly reduces to a single operation, and it is a named batch still.

**A clearer name is the second reason to compose a batch, and it is the one case in which a batch of a
single operation is right.** How a step is labelled is [ADR-0015](0015-Undo-and-Redo.md) §*Mutation
Sites*: a lone call keys on its own method name, while a batch's caller supplies an explicit
`:undo-key`. So where a derived label would name the *mechanism* rather than the *act* — a drop onto a
musician is *add a doubling*, whatever call implements it — composing a batch is how the user is shown
what they did, and is worth doing for that reason alone. This is why a drag-and-drop gesture is a named
batch however few operations it collapses to.

The complete rule, over both reasons: **a single `SRV/` call wherever one suffices, since the label
comes free; an `SRV/atomic` batch where more steps are required, or where a name clearer to the user is
wanted.** Only an *unnamed* batch of one loses anything, substituting the generic default for a derived
label — the case ruled out above.

**A field edit is governed by both reasons, not only the first.** It was once excepted here — its shape
said to follow its operation count alone — and that exception is withdrawn: the checkbox acts above are
named batches of a single operation, which is precisely the case this arm exists for. What the count
still settles is whether writes must land together; what the *act* settles is what the step is called,
and neither answers the other.

Both routes end in the same place. A field write lands on a structural slot, so it announces itself through the ordinary change-detection cycle ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3b), the window refetches, and the pane redraws — the rename appearing in every layout that lists the renamed musician, layouts holding references rather than copies.

#### Destructive gestures are guarded

**Destructive gestures are guarded.** Deletion is the one gesture that can lose work, and it alone is confirmed. Deleting a Layout, an Instrument, or a Musician that contains music raises a confirmation — the blocking OK/Cancel dialog `show-confirmation!` ([ADR-0042](0042-UI-Specification-Format.md), "Modal dialogs: one core, two entry points") — before the operation is composed; deleting one that contains no music, a freshly created musician or an empty layout, proceeds without a prompt. The prompt is a single, **neutral** one — *"The selection contains music. Delete it anyway?"* — for every entity and any selection, rather than one that names the entity or counts the music-bearing items: on a mixed selection a counted prompt would understate what is removed, since the whole selection is deleted and not only its music-bearing part, and a uniform prompt is less for the reader to weigh. "Contains music" means there is musical content — measures with notes or rests — in the staves the entity owns, or, for a layout, in the staves of the musicians it references. The check itself is cheap: it is a bounded timewalk ([ADR-0014](0014-Timewalk.md)) over those staves whose transducer halts at the first musical item it discovers — a note, a rest, or anything else — so an entity that holds any content is settled by that first item rather than by traversing the rest. This early exit is inherent to the mechanism: the timewalker is a true push transducer, driving the reducing function as each item is discovered and stopping the traversal itself the moment that function returns `reduced`. Once confirmed, a deletion is an ordinary structural operation: one `SRV/atomic` batch, one event, one undo step, undoable like any other.

#### A gesture is a network-transparent ACID transaction

**A gesture is a network-transparent ACID transaction.** Because a gesture is one `SRV/atomic` batch, it is atomic, consistent, isolated, and durable — and it stays so across the network. When the window is a remote guest's, connected over gRPC to another Ooloi's backend ([ADR-0036](0036-Collaborative-Sessions-and-Hybrid-Transport.md)), the batch is still one transaction, executed on the host backend's STM exactly as a local batch is ([ADR-0046](0046-Reference-Passing-In-Process-Transport.md): the handler is identical across in-process and network transport). It is **not** two-phase-committed across machines, because there is nothing to commit across: Ooloi's backend is the single authority and its STM the single serialisation point ([ADR-0004](0004-STM-for-concurrency.md), [ADR-0040](0040-Single-Authority-State-Model.md)). What is distributed is the clients, not the state. No collaborator ever observes a partial gesture — half a score, or a musician added to a layout but not yet to the piece — and there is no last-write-wins reconciliation, because writes serialise through one STM rather than racing across many. This is the concrete editing surface of the model in which a piece is a database with a permanent identity ([ADR-0012](0012-Persisting-Pieces.md)) and distributed ACID access: a guest's drag-and-drop gesture is a transaction on that database, carried over gRPC and serialised with everyone else's.

### 5. The window title

A Piece Window's title is the piece's **display name**, prefixed to show two pieces of session state.

The display name tracks the piece. It is the piece's `:title` when the piece has one, set as raw text and identical in every locale — a piece named "Sonata" reads "Sonata" under any interface language, because the name is user data rather than a translatable interface string ([ADR-0039](0039-Localisation-Architecture.md)). Failing a title, it is the piece's recorded **filename** with its `.ooloi`/`.ool` extension stripped — the filename is external catalogue state surfaced into the structural projection as a virtual `:filename` field ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a). Failing both — a piece with neither a name nor a saved location — it is the localised fallback "Untitled". A watch on the window's state re-applies the title on open and on every `:piece-structure-changed` refetch, so setting the piece's title, or a first Save that records a filename, retitles the window live: an untitled piece becomes its filename stem the moment it is first saved.

The two prefix glyphs are applied through the generic `:window/title-decorators` mechanism ([ADR-0042](0042-UI-Specification-Format.md)): `●` when the piece is dirty, having unsaved changes (the dirty flag of [ADR-0052](0052-Change-Detection-and-Event-Generation.md) §5), and `⇄` when the piece is shared. When both apply, `●` comes first. **A piece's owned windows carry both glyphs exactly as its piece window does** — a layout window is dirty when its piece is and shared when its piece is, because each states something about the piece rather than about the window, and a part showing no `●` while its score shows one would be saying the two disagree. A piece window is **shared** when the user is a remote guest — their frontend is connected to another Ooloi's backend, so every piece they see is the host's — or when the user is a host and at least one network guest has subscribed to this piece. This is the `piece-shared?` predicate — the reused guest-side `frontend-on-network?` test, or the host-side `piece-subscribed-by-network?` (a network guest carrying this piece in its subscriptions) — composing on the general `⇄` mechanism of [ADR-0036](0036-Collaborative-Sessions-and-Hybrid-Transport.md).

**The decorators are reactive through the projection, not computed once.** Both glyphs recompute whenever the window refetches its structural projection — through the *same* watch that retitles the window on a new `:filename`. `get-piece-structure` carries the state as virtual fields beside `:filename` ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a): `:dirty` (the §5 flag, looked up in the Piece Manager by the piece's id) and, host-side, `:shared` (a network guest has this piece subscribed). The watch reads them from each refetched snapshot and re-applies `●`/`⇄` alongside the display name, so the one reactive path that turns an untitled piece into its filename stem also toggles the glyphs. The refetch fires on `:piece-structure-changed` and — for a dirty flip that no structural change accompanies (a content or settings edit, a plain re-save) — on `:piece-dirty-changed`; the host-side `:shared` flip refetches on a network guest's subscribe/unsubscribe. The **guest-side** `⇄` is the one part that does *not* project: a remote guest sees *every* piece as shared, which is the frontend-local `frontend-on-network?` fact — the host backend cannot know its client is a guest — re-applied to every window the piece owns as well as to the piece window itself, on connect/disconnect. So `●` is exactly the projected `:dirty`, while `⇄` is `frontend-on-network?` OR the projected host-side `:shared` — and an owned window reads both from the piece window's state through the watch it already declares, rather than refetching a projection of its own. New decorators added later surface their state the same way: a virtual field on the projection (or a frontend-local test), read by the one title watch.

**The display name is also how the window is found — on the Window menu.** A working session has several pieces open at once, and the application's Window menu lists every open piece window by exactly this decorated display name, below its static commands. The entries are sorted alphabetically — case-insensitively, by the base name with the `●`/`⇄` glyphs ignored, so a dirty or shared window keeps its alphabetical place rather than jumping to where its glyph would sort. The window the user is acting on — the foremost one — is checkmarked; selecting any entry raises that window and gives it focus. Opening a piece window adds its entry and closing one removes it, and the entry's label tracks the title *live*, through the same sink that retitles the Stage: a rename, a first Save (Untitled → filename stem → name), or a `●`/`⇄` flip re-derives the menu label with no separate machinery. This is standard desktop Window-menu behaviour — the macOS Human Interface Guidelines and the Windows/Linux convention alike place the open-window list at the menu's tail — and it is how the session's open pieces are navigated between. **Every window a piece owns is listed there too, in the same flat list** — its layout windows and its Preferences window alongside the piece window itself. Each is listed under its own title, and an owned window's title names **its own subject**. For a layout window that subject is its layout, so it is titled by the layout's name — the name the user gave that score or part, and the one they look for. For a Preferences window it is the piece, that window's subject being the piece's own configuration and nothing else, so it is titled for the piece it belongs to. The rule is the subject rather than the distance from the piece: where a window's subject *is* the piece, naming the piece is naming its subject. The list stays flat rather than nesting a submenu per piece, because the menu's purpose is switching quickly, which a hover-and-traverse works against; nesting would also bury the frontmost-window checkmark a level down, and that checkmark is how the user sees where they are.

**Flat, but not undifferentiated: a piece and the windows it owns are grouped by dividers.** A piece with owned windows open is preceded by a divider, followed immediately by those windows, and closed by another; a piece with none stands alone and takes no dividers of its own. Two dividers never fall adjacent — where one group closes and the next opens, that is one divider — and a divider is never the last item, so a group that ends the list simply does not close. Pieces sort alphabetically as before, and a piece's owned windows sort within its group rather than among the whole list, so they sit with the piece they belong to. This is what makes the flat list navigable at the scale a real session reaches: a divider is a grouping the eye reads at a glance and costs nothing to traverse, where a submenu costs a hover and a second aim.

### 6. Piece Settings: the Piece Preferences window

Each piece carries its own settings — the configuration that travels with the piece: accidental behaviour, stave spacing, the default music font and any glyphs drawn from other fonts, notehead mappings, and the rest. These are **piece settings** ([ADR-0016](0016-Settings.md)): declared with `defsetting` in *shared* code, so their declarations — default, validator, category — are available to backend and frontend alike, while their **values** are held in the piece's STM-managed state and, because the frontend reads no piece data directly ([ADR-0040](0040-Single-Authority-State-Model.md)), are reached only through the polymorphic API over gRPC. The distinction matters: what a setting *is* is shared knowledge; what a particular piece has it *set to* is the backend's alone. Piece settings live on the Piece, so their VPD is always `[]`:

```clojure
(SRV/get-keyless-accidentals [] piece-id)
(SRV/set-keyless-accidentals [] piece-id :all-except-repeated)
```

Those per-setting calls are how a value is written, and how a window may read one directly. But neither window needs them to *display* settings, because a piece's settings arrive in the structural projection: `:settings` is structural on the Piece ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a), carried **dense** — every declared setting as `{:setting {:value effective :default declared}}` — and refreshed by the ordinary `:piece-structure-changed` refetch. So the Piece Window renders its numeral labels ([ADR-0054](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md) §6) with no per-setting query on any render path, and a numeral change reaches every subscribed window through a refetch it already performs.

**This is why the Preferences window needs no metadata call.** Everything it must know divides in two, and neither half requires a fetch of its own. **State** comes from the projection, authoritative and backend-resolved: what each setting is set to, and what it would be unset — so the per-field reset measures against the server's default, not the client's. **Presentation** comes from the registry the frontend already holds, `defsetting` living in shared code on both classpaths: category, declaration order, labels, control type, validator. No call carries the declarations across, because they were never on the far side.

One consequence follows, and the window resolves it in one direction: a client's declarations and a server's piece can disagree across versions. The window's rows are built from the registry rather than from the projection, so a setting the server holds but this build does not know — arriving with a value but no label, category or control — has no row and is not shown. There is nothing to render it as, and a value under no name tells the reader less than its absence does. The converse is benign: a setting this build knows but the piece's server does not simply has no projected value, and its row is omitted.

The **Piece Preferences window** presents these settings for one piece. At the level of interface it works as the frontend application-settings window does ([ADR-0043](0043-Frontend-Settings.md)) — the same declarative fields, the same per-field reset to default, the same inline validation and error styling — but where the app-settings window reads and writes a frontend atom, the Preferences window reads and writes the backend over `SRV/`. It is a normal managed window, not a modal interruption.

**The one difference in what it offers is deliberate: this window has no button bar.** The app-settings window carries Reset All Defaults, and a destructive batch of that kind invites a considered way out of the window beside it, which is what its OK button is for. Piece Preferences offers no such batch — a reset here is per field, aimed at the one setting whose row it sits in — so there is nothing for a Reset All to scope and nothing for an OK button to follow it with. Every change this window makes takes effect as it is made, so leaving it is closing it.

That correspondence extends to how the settings are **grouped**. Both windows are tabbed, one tab per category, because a user who has met one preferences surface has thereby met both: changing how a piece behaves should not require learning a second idiom. This is a commitment about what the user sees, and it is worth stating plainly because the two windows reach it by entirely different routes. An application setting carries its category in its key — `:ui/theme` and `:collaboration/connect-port` are namespaced keywords, and that window reads the namespace to decide the tab. A piece setting cannot do the same, because its public interface is generated from its name: `defsetting` turns `:keyless-accidentals` into the `get-keyless-accidentals` and `set-keyless-accidentals` that clients call over gRPC, and a namespace would be dropped in that derivation, leaving accessors that name nothing. A piece setting therefore declares its category **explicitly**, beside its default and its validator ([ADR-0016](0016-Settings.md)), and the window builds its tabs from that declaration. Declaring it is mandatory, so no setting can arrive without a tab to live on and the window never needs a residual bin for the unclassified. The grouping is deliberately not encoded in the setting's name: a name must read as a complete thought where it is called, and folding the category into it produces neither good names nor reliable groups. Same surface, different mechanism, and the difference does not reach the user.

Within a tab, settings appear in the order they were declared — again as in the application-settings window. Order is therefore a matter of authorship rather than accident: related settings can be placed together, and the one a reader most likely wants can be put first, which alphabetical ordering would scatter and insertion-order-by-chance would leave to whoever edited the file last.

The window also remembers how it was arranged — which of its tiles are open, and which tab it was showing — and that memory is **the user's rather than the piece's**. It is held under a single scope shared by every Preferences window, so opening the accidentals tile once leaves it open for every piece opened afterwards. This is the same judgement as the grouping above: how a person prefers to read a settings surface is not a property of any score, and storing it with one would be both wrong and useless — each new piece would start closed on the first tab, so the preference could never stick, and a directory would accumulate for every piece ever opened with nothing to remove them. It is therefore kept apart from what a piece window persists, which is a piece's own ([Frontend Architecture Guide §3.5](../guides/FRONTEND_ARCHITECTURE_GUIDE.md)). What is recorded for the tab is the category, never its rendered label: the tabs are ordered by translated label, so a stored label would cease to match as soon as the interface language changed and the window would quietly open on the wrong tab.

Two independent event flows keep the windows and the score correct, and their separation is deliberate:

- Because `:settings` is a **structural** slot of the Piece, a setting write emits **`:piece-structure-changed`** exactly as a rename does ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a), and every window subscribed to that piece refetches the structural snapshot the values ride in. **One event serves every consumer of a setting's value.** The Piece Window's numeral labels ([ADR-0054](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md) §6) and the Preferences window's own controls read the same projected entries, so neither can display a value the other has already been told has changed. It is also what makes two Preferences windows on two clients agree: a collaborator's write reaches both through a refetch each already performs, with nothing added for the purpose. This event never triggers paintlist fetching.
- The **visual consequence** of a setting change travels separately, as ordinary cache-invalidation. Having changed the setting, the backend issues the invalidations the change entails, and those flow through the normal Fetch Coordinator pipeline ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md), [ADR-0031](0031-Frontend-Event-Driven-Architecture.md)): changing the default music font invalidates the whole piece and the score is recomputed, while drawing one notehead from another font, or changing one notehead mapping, invalidates only the affected noteheads. The granularity is the backend's decision, carried as identifiers of what is stale, not as a delta ([ADR-0022](0022-Lazy-Frontend-Backend-Architecture.md)).

The structure event refreshes what a window says the *piece is*; the invalidation events refresh the *score*. Neither does the other's work.

A dedicated per-setting event was considered and rejected. It would carry the changed key and its new value so a Preferences window could refresh one control without a refetch — but the refetch happens regardless, driven by the same write, and the projection it returns already carries every setting's value. The second event would deliver, more precisely, information the first has already brought. The cost of the coarser channel is over-signalling — a write to any setting refetches the whole projection — and [ADR-0016](0016-Settings.md) accepts it deliberately: piece settings change rarely, and the projection carries no measures, voices or items.

The first flow is about the piece; the second is about the music. That is the division [ADR-0052](0052-Change-Detection-and-Event-Generation.md) §6 draws for change detection generally — changes to the things that *contain* the music announce themselves structurally, while changes to the music itself emit no structure event and defer to the asynchronous formatting pipeline. Settings sit across that line on purpose: they are part of what a piece *is*, and many of them also govern how it is *drawn*.

#### Spacing settings show what they can move

Settings that shape horizontal spacing differ in one way that matters to the user more than any other: what moving one can move ([ADR-0055](0055-Horizontal-Spacing.md#spacing-settings)). One read in Stage 1 or 2 changes what the music reserves, and can move notes and line breaks; one read first in Stage 3 changes which breaks are chosen, and can move line breaks and the notes with them; one read only in Stage 4 shares out room the breaker has already priced, and can move notes within a system but never a line break; one read only in Stage 5 spends room already given, and moves neither a note nor a line break. Any of them can change a system's height, and with it where pages break. Each such setting declares the first stage that reads it, beside its category ([ADR-0016](0016-Settings.md)); what it can move follows, and the window shows that beside the setting's control. Like everything else the window presents, it comes from the declaration, so no fetch carries it.

### 7. Piece-owned windows

Some windows belong to exactly one piece and have no purpose without it: the Preferences window of §6, and the Layout window a double-click opens from the Layouts pane (§4). This section is one rule for both, and for any that follow.

A piece-owned window declares **`:window/piece-id`**, and the UI Manager closes it when that piece's window closes. Ownership is carried as data rather than by JavaFX parenting, for two reasons: a Stage has exactly one owner, and on macOS that owner is already the menu-bar host, through which every managed window inherits the system menu bar ([ADR-0042](0042-UI-Specification-Format.md)); and a Stage closed by the toolkit behind the UI Manager's back would skip geometry persistence, watch removal, renderer unmount and the `:window-closed` announcement. The cascade therefore runs inside `close-window!`, keyed on `:window/piece-id`, and it begins **with** the close rather than after it: the piece window's `:window/on-close` hook runs, the windows it owns are told to close, and the piece window's own fade starts, all in the same moment. The piece window's teardown then waits on two things — its own fade finishing, and every owned window finishing its close — so each owned window is dismantled while the state it watches still belongs to a live window, **whatever the fade durations are**. The sequence is expressed in completions and never in elapsed time; an interval computed from an animation length would be a fact about that animation rather than about the ordering it stands for. It hangs off the **actual close**, never `:window/on-close-request`: a piece window may prompt before closing and the user may cancel, and a cancelled close must not have already closed the windows it owns.

**A piece and everything it owns therefore fade out together, at the same rate, and vanish as one object** — and this is an invariant rather than a by-product of the sequencing. Ownership is data, so nothing in the toolkit makes an owned window behave as part of its owner, and the shared dissolve is the only place a user ever sees the relation. It is deliberately asymmetric with opening, where owned windows are restored one at a time in stacking order: a workspace is *assembled*, and the order and placement of its windows are things the user will act on, whereas closing the piece is one decision about one thing.

A piece-owned window is **not modal** — it is a normal managed window, as §6 says of the Preferences window. It is **not a *global* singleton**, as the application-settings window is: three open pieces have three Preferences windows. It *is* a singleton **per the thing it presents**, and that comes free rather than being enforced — its `:window/id` derives from that thing, so a second request for the same subject brings the existing window forward instead of opening another. Which thing that is differs by window, and the distinction is load-bearing: a piece has one settings surface, so a Preferences window is one per **piece**; a piece has many layouts, so a Layout window is one per **layout**, and a piece with twelve layouts may have twelve of them open at once. This is why `:window/id` and `:window/piece-id` are two keys rather than one — the first names the window's own subject, the second the piece it belongs to, and for a Layout window those are different things. Deriving the id from the piece would collide every layout window of one piece onto a single id. That id is never decomposed to recover the piece; `:window/piece-id` is the authoritative association, and encoding the same fact twice is what a structured id would do. And it **comes back with its piece, and only with its piece**. An owned window that was open when the piece was last closed is reopened when that piece opens — by any route: session restore at startup, File ▸ Open, the picker. The Window menu is not among those routes and cannot be: it lists only windows already open (§5), so selecting an owned window's entry there raises and focuses that window rather than opening anything. It is absent from the session membership list, which records only what restore dispatches directly; what remembers it is **the piece window's own registry record** — the geometry record of [ADR-0042](0042-UI-Specification-Format.md), keyed by the piece's UUID — alongside the pane-expansion maps and the split-divider proportion it already carries, and `show-piece-window!` seeds it on every open exactly as it seeds those. That record is the frontend's and local to the machine it runs on. **Nothing about how a user arranged their windows is written into the piece**, which is shared: the piece carries its identity and its music ([ADR-0012](0012-Persisting-Pieces.md) §4), and a window arrangement stored there would make one collaborator's desktop everybody's.

That is the whole reason it belongs on the piece's record rather than in the session list. What is being restored is **the piece's workspace**, not the session: a composer who leaves a part window on the second monitor and the Preferences window open wants both back when they next open that piece, and wants the same thing whether they reach it at startup or halfway through the afternoon. A session list is read once, at launch, and could only give the first.

Two records are involved, and they divide exactly as the window registry and the session list do ([ADR-0042](0042-UI-Specification-Format.md) §*Window Manager Integration*). **An owned window's own record holds how it was arranged**, reached by its own `:window/id`. `show-window!` merges its position on every open, as for any window, and its size where the window is resizable. A layout window also keeps its scale factor and scroll offset in that record: it writes them as it closes and reads them back as it opens, a Preferences window having nothing to scale or scroll. **The piece's record holds only what no per-window record can express** — that the window was open at all, and where each sat in the stacking order. Keeping arrangement off the piece's record is not tidiness but correctness: a layout window closed and reopened on its own, its piece never closing, must come back where it was, and the only record that close writes is its own.

It reads the piece's state by **watching**, not by subscribing. The window declares a `:window/watches` on the piece window's state atom, reached from the window registry by piece id; the UI Manager adds the watch when the window opens and removes it when it closes ([ADR-0042](0042-UI-Specification-Format.md)).

**An owned window's interest is the structural projection alone**, and its watch is guarded accordingly ([ADR-0042](0042-UI-Specification-Format.md) §*Declared atom watches*, the narrowest-ref rule). The layout window's title follows its layout's name and its `●` and `⇄` follow the piece's dirty and shared flags — all under one key — while the piece window's state atom holds a great deal besides: the selection, both panes' expansion maps, the window's dispatcher. The projection is not separately addressable, a window's renderer mounting a single ref and its spec function rendering from one deref, so the watch is necessarily on the whole atom and the callback must derive its value from the old and new states and do nothing when they are equal. Unguarded, a click that merely moves a selection in the piece window would have each owned window recompose and re-apply its title and re-derive the Window menu; guarded, it costs a comparison. The piece window's own title watch is written this way and is the pattern to follow.

Two different subscriptions must be kept apart here, because only one of them is constrained. **A client subscribes to a piece once.** The backend holds each client's subscriptions as a set, so a repeat subscribe is idempotent while an unsubscribe revokes the piece for that client outright — and, under close-on-last-release ([ADR-0022](0022-Lazy-Frontend-Backend-Architecture.md)), may close the piece on the backend if no other client holds it. That lifecycle belongs to the piece window, which subscribes when it opens and unsubscribes when it closes; a piece-owned window never issues either call. **Inside the client, there is no such limit** — any number of components may consume the events that one subscription brings, and the frontend event machinery exists to let them.

A piece-owned window simply has no reason to consume them directly. The projection it displays has already been fetched and applied by the piece window in answer to that same event, so taking delivery of the event itself would buy a duplicate round-trip and a second copy of one snapshot. It watches the result instead of re-deriving it.

**File-menu commands divide by what their object is.** A command follows the *piece* when the owned window has no competing meaning for it, and the *window* when it does. **Save** and **Save As** resolve through `:window/piece-id` and act on the owning piece — the Preferences window commits every field immediately over `SRV/`, so it has no save of its own and the command has exactly one available meaning. **Close** acts on the foremost window itself: with a Preferences or Layout window in front, it closes that window and leaves the piece window open.

### 8. Everything under undo/redo

Every edit made in the window is undoable, and undo belongs to the backend, not to the window. Piece undo/redo is Tier 1 backend undo ([ADR-0015](0015-Undo-and-Redo.md)): the backend keeps one undo/redo stack per piece, shared across every client subscribed to that piece, and emits a lightweight `:undo-state-changed` notification when a stack changes — delivered, like every other piece event, only to that piece's subscribers and to no one else. (A globally shared resource such as the Instrument Library is the other case in [ADR-0015](0015-Undo-and-Redo.md)'s delivery table: having no subscription to scope it, its undo state does reach every connected client.) The window consumes undo state — it enables and labels its Undo and Redo affordances from those notifications — but it neither owns nor stores history.

Because a gesture is one transaction (§4), it is one undo step. The structural coalescing scope of [ADR-0052](0052-Change-Detection-and-Event-Generation.md) §4 and the undo grouping of [ADR-0015](0015-Undo-and-Redo.md) key on the same outermost-transaction boundary, so the multi-musician score of §4 is a single entry on the piece's undo stack, exactly as it is a single `:piece-structure-changed` event; undoing it removes the score in one step. Structural and content edits alike are grouped by that boundary, so "one gesture, one undo step" holds across the whole window.

## Sequence Diagrams

### A drag-and-drop gesture: one batch, one event, one undo step

Several musicians are dragged onto the Layouts pane to make a score. The window composes the gesture's backend calls, submits them as one `SRV/atomic` batch, and the transaction yields exactly one event and one undo step.

```mermaid
sequenceDiagram
    participant U as User
    participant PW as Piece Window<br/>(*piece-state)
    participant SRV as SRV / gRPC
    participant BE as Backend<br/>(STM)
    participant UM as Backend Undo Manager
    participant ER as Event Router

    U->>PW: drag selected musicians → Layouts pane
    Note over PW: compose the gesture's call list<br/>(add-layout, add-musician per musician)
    PW->>SRV: SRV/atomic [ …ops… ] piece-id
    SRV->>BE: ExecuteMethod (one batch)
    Note over BE: one STM transaction —<br/>all ops commit together
    BE->>UM: one named undo step (the transaction boundary)
    BE-->>SRV: {:ok}
    SRV-->>PW: {:ok}
    Note over BE: structural coalescing → exactly one event
    BE->>ER: :piece-structure-changed {:piece-id}
    ER->>PW: :piece-structure-changed (per-piece → this window)
    PW->>SRV: get-piece-structure [] piece-id
    SRV->>BE: ExecuteMethod
    BE-->>SRV: structural snapshot (layouts, :musician-uuids)
    SRV-->>PW: snapshot
    Note over PW: apply to *piece-state →<br/>the Layouts pane shows the new score
```

### A settings change: two channels, for the piece and for the score

Changing the default music font in the Piece Preferences window refreshes every window subscribed to that piece over one channel — the Preferences window included, watching the piece window's refetched state — and recomputes the score over a second, entirely separate one.

```mermaid
sequenceDiagram
    participant U as User
    participant PP as Piece Preferences<br/>window
    participant PW as Piece Window
    participant SRV as SRV / gRPC
    participant BE as Backend<br/>(STM)
    participant ER as Event Router
    participant FC as Fetch Coordinator
    participant SC as Score view

    U->>PP: change the default music font
    PP->>SRV: SRV/set-music-font [] piece-id value
    SRV->>BE: ExecuteMethod
    Note over BE: STM — :settings is a structural slot,<br/>so the write announces itself
    BE-->>SRV: {:ok}
    SRV-->>PP: {:ok}
    par structure channel
        BE->>ER: :piece-structure-changed {:piece-id}
        ER->>PW: refetch get-piece-structure
        PW->>SRV: get-piece-structure
        SRV-->>PW: snapshot incl. dense :settings
        PW-->>PP: watch fires → controls re-render
    and invalidation channel
        BE->>ER: cache-invalidation (font → whole piece)
        ER->>FC: mark stale
        FC->>SRV: fetch fresh paintlists
        SRV->>BE: ExecuteMethod
        BE-->>SRV: paintlists
        SRV-->>FC: paintlists
        FC->>SC: new paintlists — Pictures and tiles rebuilt off the JAT (ADR-0038)
    end
```

## Rationale

- **One manifestation, no local state.** Because the window owns no piece state, it inherits the stability of single authority: there is no reconciliation to get wrong, and the two panes cannot drift, since the Layouts pane references the musicians rather than copying them.
- **Direct manipulation over modes and dialogs.** Editing where things are shown removes the state machine the user would otherwise have to hold, and with it the class of mode errors; a modal appears only to confirm a loss.
- **One gesture, one transaction.** The window composing each gesture's call list and submitting it as one `SRV/atomic` batch is what makes a gesture atomic, undoable in a single step, and observed whole by every collaborator.
- **References at musician granularity.** Holding `:musician-uuids` on the layout, keyed to the musician and not to its instruments, is what makes a doubling or a rename propagate to every score and part for free.
- **Two channels for a setting.** Separating the settings-window refresh from the score's cache-invalidation keeps each event simple, and stops a settings change from being mistaken for a rendering fetch.

## Consequences

- Introducing `:musician-uuids` makes it a **structural** field of the Layout: it is kept by the structural projection and a write to it emits `:piece-structure-changed`, so the Layouts pane refetches when a musician is added to, removed from, or reordered within a layout ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a and §3b list it among the Layout's structural slots).
- Because layouts reference musicians by uuid, cloning a piece — Save As ([ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md)), which regenerates every structural identifier ([ADR-0012](0012-Persisting-Pieces.md)) — must **remap** each layout's `:musician-uuids` from the original musician ids to the regenerated ones, and deleting a musician must **prune** its uuid from every layout's vector. Both are maintenance obligations on the reference, specified at those operations and cross-referenced here.
- The Piece Preferences window and the application-settings window share their interface vocabulary ([ADR-0043](0043-Frontend-Settings.md)); the only difference is where the values live.
- Several piece and layout windows may be open over one piece at once; each subscribes to the same per-piece events and reads the same per-piece undo stack, and they stay consistent by refetching, never by messaging one another.

## Related Decisions

- [ADR-0004: STM for Concurrency](0004-STM-for-concurrency.md)
- [ADR-0011: Shared Structure](0011-Shared-Structure.md)
- [ADR-0012: Persisting Pieces](0012-Persisting-Pieces.md)
- [ADR-0014: Timewalk](0014-Timewalk.md)
- [ADR-0015: Undo and Redo](0015-Undo-and-Redo.md)
- [ADR-0016: Settings](0016-Settings.md)
- [ADR-0022: Lazy Frontend-Backend Architecture](0022-Lazy-Frontend-Backend-Architecture.md)
- [ADR-0031: Frontend Event-Driven Architecture](0031-Frontend-Event-Driven-Architecture.md)
- [ADR-0036: Collaborative Sessions and Hybrid Transport](0036-Collaborative-Sessions-and-Hybrid-Transport.md)
- [ADR-0038: Backend-Authoritative Rendering and Terminal Frontend Execution](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)
- [ADR-0040: Single Authority State Model](0040-Single-Authority-State-Model.md)
- [ADR-0042: UI Specification Format](0042-UI-Specification-Format.md)
- [ADR-0043: Frontend Settings](0043-Frontend-Settings.md)
- [ADR-0045: Instrument Library](0045-Instrument-Library.md)
- [ADR-0046: Reference-Passing In-Process Transport](0046-Reference-Passing-In-Process-Transport.md)
- [ADR-0051: Filesystem Operations, Real and Virtual](0051-Filesystem-Operations-Real-and-Virtual.md)
- [ADR-0052: Change Detection and Event Generation](0052-Change-Detection-and-Event-Generation.md)
- [ADR-0054: Automatic Semantic Naming and Numbering of Musicians and Instruments](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md)
