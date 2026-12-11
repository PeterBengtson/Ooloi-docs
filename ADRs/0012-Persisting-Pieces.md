# ADR-0012: Persisting the Pure Tree Structure — Integer ID References and Piece Identity

## Status

Implemented

## Table of Contents
- [Context](#context)
- [Decision](#decision)
- [Detailed Design](#detailed-design)
  - [1. Pure Tree Structure](#1-pure-tree-structure)
  - [2. Integer ID Reference Management](#2-integer-id-reference-management)
  - [3. Serialization and Deserialization](#3-serialization-and-deserialization)
  - [4. Piece Identity: UUID as Primary Key](#4-piece-identity-uuid-as-primary-key)
- [Rationale](#rationale)
- [Consequences](#consequences)
  - [Positive](#positive)
  - [Negative](#negative)
- [Related Decisions](#related-decisions)
  - [Neutral](#neutral)
- [Implementation Notes](#implementation-notes)
- [Future Considerations](#future-considerations)

## Context

Ooloi deals with complex musical structures that include elements referencing other elements. The system needs to efficiently handle these structures during runtime operations, serialization, and deserialization. Key considerations include:

1. Musical pieces can be extremely large, potentially containing hundreds of thousands of musical elements.
2. Some musical elements (e.g., slurs, dynamics) may reference other elements that appear later in the piece.
3. Efficient updates and consistency maintenance are crucial for performance and correctness.
4. The system needs to handle serialization and deserialization of these complex structures.
5. The solution should align with Clojure's philosophy of immutable data structures while addressing the practical needs of the domain.
6. The persistence mechanism should support handling large files efficiently.
7. The solution should be compatible with Nippy, our chosen serialization library.
8. The system should be able to handle future extensions and modifications to data structures.

## Decision

We will implement a comprehensive approach to managing the pure tree structure with integer ID references and persistence in Ooloi, using:

1. A pure tree structure for representing the musical piece.
2. Integer IDs for referencing elements across the tree.
3. A system for managing relationships between musical elements using these integer IDs.
4. A piece-level string UUID as the piece's stable primary key, embedded in the piece data and regenerated only on explicit transfer to a different server.

This approach will maintain the benefits of Clojure's immutable data structures while pragmatically handling references between elements.

## Detailed Design

### 1. Pure Tree Structure

The Ooloi Piece is organized as a pure tree:

- Pieces contain Musicians and Layouts
- Musicians have Instruments
- Instruments have Staves
- Staves have Measures
- Measures have Voices
- Voices contain musical items (Rests, Pitches, Chords, Tuplets, Tremolandos, etc.)

### 2. Integer ID Reference Management

Elements that can be referenced implement the TakesAttachment trait:
- These elements have an `end-id` field to store their unique ID.
- Elements that reference others store the ID of their endpoint in an `end` field.
- Each Instrument maintains its own ID counter for generating unique IDs within its scope.

### 3. Serialization and Deserialization

- Serialization: The piece is serialized with Nippy in the registry-first format ([ADR-0007](0007-Nippy.md) §The File Format): each distinct shared object once, in a registry ahead of the piece, which refers to it. Integer ID references are written as they stand.
- Deserialization: The registry's entries are built first, through their caching constructors, and the piece is then thawed with every reference to an entry resolved and every integer ID reference intact.
- **Hash-consing survives the round trip**: a reopened piece shares its objects through the global cache exactly as a newly constructed one would ([ADR-0029: Selective Hash-Consing](0029-Global-Hash-Consing.md)).

### 4. Piece Identity: UUID as Primary Key

The integer ID references above identify elements *within* a piece. A separate identifier names the **piece itself**: a string UUID that is the piece's stable primary key.

**Assigned at creation, never changed.** Every piece gets a UUID when it is created. It does not change when the piece is renamed, transposed, restructured, or has its content replaced — identity is decoupled from representation; name, location, format, and content are metadata layered on a stable identity. The UUID is Ooloi's equivalent of a DOI: external references (a publisher's catalogue entry, a plugin's per-piece configuration, a rights-management record, a collaboration invitation) can hold a UUID and trust it indefinitely.

**Embedded in the piece, not an external registry.** The UUID lives in the piece data itself and is serialized with it, on the same Nippy path as everything else above. A piece is therefore self-describing: loading a file on any server immediately yields its UUID with no external lookup, so file-and-registry desynchronisation is impossible by construction. The Piece Manager's registry key *is* the embedded UUID itself — not a separate key derived from or assigned alongside it.

**Server-persistent.** The same file loaded on the same server always yields the same UUID; the UUID survives save/load round-trips unchanged.

**Regenerated only on server transfer — explicitly.** When a piece is registered on a *different* server (uploaded, or copied into a new pool), its UUID is regenerated, the old UUID is discarded, and the new UUID is written back to the file before registration. This is an explicit, auditable act, not automatic: two copies of one original file on two servers are correctly two different pieces with different UUIDs. Cloning — duplicating a piece — likewise produces a new UUID; the copy is a different piece that merely shares content at the moment of cloning, and their histories diverge from that point.

**Cloning regenerates identifiers only, not content.** Duplicating a piece (Save As, [ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md)) regenerates every **structural** identifier — the piece's string UUID *and* every Musician/Instrument/Staff/Layout `:id` (the keyword ids of *Three distinct identifiers* below) — so the copy shares no identity with the original, and the two can be open side by side without their selections or drag-and-drop colliding. It regenerates **only** those identifiers. Everything else is shared with the original by reference at the moment of cloning: all musical content, the change-sets, names, transpositions, ranges — every non-identifier value. The model is immutable, so this sharing is safe; a later edit to either copy copies-on-write, and the two histories diverge from there. The exceptions to *shared by reference* are the two fields by which a Layout names other parts of its piece: `:musician-uuids` holds the ids of musicians ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md)), and `:brackets`, the user's changes to brackets and braces, names the staves they cover by theirs ([ADR-0059](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#the-users-changes-by-the-staves-covered)). Those ids are among the ones regenerated, so cloning **remaps** both to the new ids rather than sharing the original's — otherwise the copy's layouts would point at the original's musicians and staves.

**Collision handling.** The UUID's permanence is a guarantee *within* the system; the filesystem is outside it. A raw file copy — duplicating an `.ooloi` file in Finder or Explorer, bypassing Ooloi — produces a duplicate UUID. Two mitigations keep the model coherent:

- **Collision detection on open** — the Piece Manager detects when a piece being opened carries a UUID already held by a different, currently-managed piece, and warns the user rather than producing undefined behaviour. "Different" is decided by **file provenance** — the resolved file's path and modification time, recorded in the registry entry beside the managed ref. Reopening the *same* file (same UUID, same provenance) is idempotent: the UUID is returned and the managed ref preserved, with no re-registration. A *different* provenance for an already-managed UUID — a different path, or the same path with a changed modification time — is the variant collision detected here; it is reported as a thrown error carrying the existing and incoming provenance, and never silently overwrites the incumbent.
- **UUID regeneration command** — a user command (file menu / piece settings) that assigns a fresh UUID and saves the file. It is the prescribed resolution for every collision scenario: an out-of-band file copy, distributing a template (each recipient regenerates before treating the file as their own), restoring a backup beside a live version, or importing/converting from another format (assignment on import is the same operation as regeneration).

**Storage-backend opacity.** The identity model is independent of how pieces are stored — local filesystem, S3 / object storage, or a database. The UUID is embedded in the piece data; where that data is stored is irrelevant to identity. How that storage is navigated, listed, opened, and saved — over a real filesystem or a virtual hierarchy, in-process or across the network — is the filesystem-operations contract of [ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md).

**The durable UUID → location index.** Resolving a UUID to *where its piece is stored* — needed to re-open a piece no longer held in memory, as single-user session restore does — is a durable **catalogue** the Piece Manager owns beside its in-memory registry: embedded UUID → a tagged, storage-opaque locator (`{:kind :filesystem :path}` today), recorded for every piece whether open or not. It is a location *index*, not an identity registry — identity stays embedded in the piece (above); the catalogue only records where each UUID's piece currently lives, and a stale entry degrades gracefully rather than corrupting identity. Its operation surface — `open-by-uuid` and the typed-failure taxonomy — is specified in [ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md); its store mechanics (written through the provenance recorders, persisted on every mutation, best-effort) are in the [Piece Manager Guide](../guides/PIECE_MANAGER_GUIDE.md).

**Name, location, and identity are three separate things.** A desktop app fuses them — the file *is* the piece, its filename *is* its name — and Ooloi deliberately does not:

- **Name → `:title`** — the piece's human work name, and piece *data*: round-tripped by `get-title`/`set-title`, present in the `get-piece-structure` projection ([ADR-0052](0052-Change-Detection-and-Event-Generation.md)), user-editable, blank (`""`) by default; the window title derives from it, falling back to the filename (below) and then to "Untitled" via `tr` when both are blank.
- **Location → filename** — external **provenance**, and *never* piece data: the resolved file's path and modification time, held only in the Piece Manager registry entry beside the managed ref (for the collision detection above). It is never embedded in the piece and never *written into* piece data — but `get-piece-structure` does surface it as a **virtual `:filename` field**, conj'd at projection time from the provenance (the leaf, never the path — [ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md)), so the window title can fall back to it. (A blank `:title` therefore takes the filename, its `.ooloi`/`.ool` extension stripped, as the window-title default — a name derived *from* the filename — while the filename itself is never written *into* piece data.)
- **Identity → UUID** — the stable primary key (this section): embedded in the piece, surfaced as `:id` in the projection, unchanged by rename or save/load.

They vary independently: rename a piece (`:title` changes), move or copy its file (filename changes), reopen it (same UUID) — none of the three implies the others.

**Three distinct identifiers — do not conflate.** This ADR defines two of them; the third lives elsewhere:

1. **Integer ID references** (§2) — cross-element references *within* a piece (slurs, ties, dynamics), scoped per Instrument. Internal referencing, not identity.
2. **Piece-level UUID** (this section) — the piece's primary key; the collaboration access key and the authorised-access target for JWT claims.
3. **Structural entity UUIDs** ([ADR-0010](0010-Pure-Trees.md) / [ADR-0011](0011-Shared-Structure.md)) — keyword `:id` slots on Musicians, Instruments, Staves, and Layouts (each embedding a UUID, e.g. `:musician-<uuid>`), generated at creation, whose purpose is GUI selection and drag-and-drop survival across the invalidate/refetch cycle. UI identity — neither piece identity nor cross-element reference.

The access model that uses the piece-level UUID as a collaboration key, and the two-tier authentication boundary (in-process: no authentication; network: full JWT/TLS), are specified in [ADR-0036](0036-Collaborative-Sessions-and-Hybrid-Transport.md) and [ADR-0021](0021-Authentication.md) and are not restated here.

## Rationale

1. The pure tree structure simplifies many operations and allows for straightforward serialization and deserialization.
2. Integer ID references provide a clean way to represent relationships between elements across the tree.
3. This approach maintains the ability to represent complex musical relationships while keeping the overall structure simple.

## Consequences

### Positive

- Efficient handling of referenced structures in large musical pieces.
- Preserves exact structure of pieces, including relationships between elements, across serialization cycles.
- Compatible with Nippy serialization.
- Maintains consistency of references across updates.
- Simplifies the overall data structure by maintaining a pure tree.
- Allows for straightforward serialization and deserialization.
- **Small files and fast opens**: each shared object is written once, so the benchmark's 1000-measure piece writes a 49 KB file that opens in 69 ms on an Apple M3, against 183 KB and 1.23 s with every object written in full, its ID references preserved either way ([ADR-0029](0029-Global-Hash-Consing.md) §Measured Performance Results).

### Negative

- Requires careful management of integer IDs to maintain consistency.
- Special handling is needed when copying or deleting measures to maintain ID integrity.

## Related Decisions

- [ADR-0010: Pure Trees](0010-Pure-Trees.md) - Tree structure foundation that this persistence model builds upon
- [ADR-0007: Nippy](0007-Nippy.md) - Serialization technology chosen for persistence implementation
- [ADR-0008: VPDs](0008-VPDs.md) - VPD addressing system that gets persisted as part of the structure
- [ADR-0029: Selective Hash-Consing](0029-Global-Hash-Consing.md) - The shared objects a file holds once and a reopened piece shares again, with ID references untouched
- [ADR-0036: Collaborative Sessions and Hybrid Transport](0036-Collaborative-Sessions-and-Hybrid-Transport.md) - Uses the piece-level UUID as the collaboration access key
- [ADR-0021: Authentication](0021-Authentication.md) - JWT claims target the piece-level UUID for authorised access
- [ADR-0053: The Piece Window and Piece Preferences](0053-Piece-Window-and-Piece-Preferences.md) - Introduces `:musician-uuids`, the layout-to-musician references cloning must remap

### Neutral

- Developers need to be aware of the ID reference system when modifying the system.
- May require synchronization considerations if concurrent processing is implemented in the future.

## Implementation Notes

1. Implement the pure tree structure using Clojure's immutable data structures.
2. Develop a system for generating and managing integer IDs within each Instrument.
3. Implement serialization and deserialization using Nippy.
4. Develop a testing suite to verify correct handling of ID references, including complex musical scenarios.
5. Implement robust mechanisms for maintaining consistency of ID references during updates and deletions.

## Future Considerations

1. Explore implementing concurrent processing for further performance improvements.
2. Develop tools for analyzing and visualizing ID references to aid in debugging and optimization.
3. Investigate lazy loading techniques for referenced structures in extremely large pieces.
4. Monitor and profile ID reference operations in real-world usage to identify optimization opportunities.
5. Explore optimizations for traversing and processing structures with ID references in very large musical pieces.
6. Consider implementing a diff-based serialization for storing revision histories efficiently.
