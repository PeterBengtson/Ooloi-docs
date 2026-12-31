# Architectural Decision Records

Technical decisions that shaped Ooloi's architecture, organized by architectural progression.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Core Language & Runtime](#core-language--runtime)
- [Data Architecture & Storage](#data-architecture--storage)
- [Musical Intelligence](#musical-intelligence)
- [System Infrastructure](#system-infrastructure)
- [Client-Server Architecture](#client-server-architecture)
- [Extensibility & Interoperability](#extensibility--interoperability)
- [Backend: Rendering & Layout](#backend-rendering--layout)
- [Frontend: Execution & UI](#frontend-execution--ui)
- [Audio Architecture](#audio-architecture)
- [Platforms & Distribution](#platforms--distribution)

## Architecture Overview

These decisions establish Ooloi as a **collaborative music notation system** with:

### Core Technologies
- **Clojure** for functional programming and immutable data structures
- **Integrant** for component lifecycle and dependency management
- **gRPC** for efficient frontend-backend communication
- **JavaFX + Skija** for high-performance UI rendering
- **STM** for thread-safe concurrent operations

### Key Architectural Patterns
- **Pure tree structures** with ID-based cross-references for data integrity
- **Vector Path Descriptors (VPDs)** for hierarchical addressing throughout the system
- **Timewalk coordination** for proper temporal ordering of musical elements
- **Configuration-driven deployment** supporting multiple operational modes
- **Component-based architecture** with proper resource management

### Production Readiness
- **Multi-deployment support**: standalone backend server and combined desktop app (frontend + backend in one JVM); no frontend-only deployment
- **Security architecture**: TLS infrastructure with auto-generated certificates and pluggable authentication
- **Operational integration**: structured error handling, health monitoring, graceful shutdown
- **Resource safety**: comprehensive cleanup handling for partial initialization failures
- **Collaboration features**: real-time multi-user editing with conflict resolution

These architectural decisions form the foundation for a **professional-grade music notation system** capable of supporting both individual composers and collaborative musical workflows.

## Core Language & Runtime

Foundational technology choices that enable functional programming and safe concurrency.

- **[0000-Clojure](0000-Clojure.md)**: Choice of Clojure as primary language
- **[0004-STM-for-concurrency](0004-STM-for-concurrency.md)**: Software Transactional Memory for thread safety

## Data Architecture & Storage

Representing and persisting musical data with immutability, efficiency, and hierarchical addressing.

- **[0023-Data-Model](0023-Data-Model.md)**: The semantic data model, the same everywhere: immutable data, records for what operations have to recognise and plain maps for the rest, traits, operations that belong to no type, and `:around` methods, inspired by CLOS and in no way object-oriented
- **[0007-Nippy](0007-Nippy.md)**: Serialization format
- **[0008-VPDs](0008-VPDs.md)**: Vector Path Descriptors for hierarchical addressing
- **[0010-Pure-Trees](0010-Pure-Trees.md)**: Immutable tree structures with ID-based references
- **[0011-Shared-Structure](0011-Shared-Structure.md)**: Data sharing optimizations
- **[0012-Persisting-Pieces](0012-Persisting-Pieces.md)**: Piece persistence strategy
- **[0016-Settings](0016-Settings.md)**: Settings architecture and persistence strategy, and the list of all piece settings with their defaults, legal values and stages
- **[0029-Global-Hash-Consing](0029-Global-Hash-Consing.md)**: Global hash-consing for immutable musical objects with Nippy integration

## Musical Intelligence

Defining the semantic rules of music notation independent of visual layout.

- **[0014-Timewalk](0014-Timewalk.md)**: Temporal coordination system for musical traversal
- **[0026-Pitch-Representation-and-Operations](0026-Pitch-Representation-and-Operations.md)**: String-based pitch representation with factory-based transposition system
- **[0033-Time-Signature-Architecture](0033-Time-Signature-Architecture.md)**: Comprehensive time signature system supporting standard, additive, fractional, and irrational meters with string-based notation
- **[0034-Key-Signature-Architecture](0034-Key-Signature-Architecture.md)**: Key signature architecture supporting standard modes, keyless notation, custom accidentals, per-octave variations, and microtonal systems
- **[0035-Remembered-Alterations](0035-Remembered-Alterations.md)**: Temporal accidental tracking system with wave pattern, measure boundary behavior, courtesy accidentals, and house style settings

## System Infrastructure

Component lifecycle, transaction management, and security foundations.

- **[0015-Undo-and-Redo](0015-Undo-and-Redo.md)**: Undo/redo implementation approach
- **[0017-System-Architecture](0017-System-Architecture.md)**: Component lifecycle management and system startup
- **[0020-TLS-Infrastructure-and-Deployment-Architecture](0020-TLS-Infrastructure-and-Deployment-Architecture.md)**: TLS security infrastructure and certificate management

## Client-Server Architecture

Distributing authority and coordinating state between backend and frontend.

- **[0001-Frontend-Backend-Separation](0001-Frontend-Backend-Separation.md)**: Clean separation of concerns
- **[0002-gRPC](0002-gRPC.md)**: Communication protocol between frontend and backend
- **[0009-Collaboration](0009-Collaboration.md)**: Multi-user editing approach
- **[0018-API-gRPC-Interface-and-Events](0018-API-gRPC-Interface-and-Events.md)**: Automated API-gRPC generation and server-to-client event notification architecture
- **[0019-In-Process-gRPC-Transport-Optimization](0019-In-Process-gRPC-Transport-Optimization.md)**: Performance optimization for combined deployments
- **[0021-Authentication](0021-Authentication.md)**: Pluggable authentication architecture with JWT-based security
- **[0022-Lazy-Frontend-Backend-Architecture](0022-Lazy-Frontend-Backend-Architecture.md)**: Lazy frontend-backend architecture with systematic lazy evaluation for collaborative scale
- **[0024-gRPC-Concurrency-and-Flow-Control-Architecture](0024-gRPC-Concurrency-and-Flow-Control-Architecture.md)**: Flow control architecture for event streaming with gRPC concurrency analysis
- **[0025-Server-Statistics-Architecture](0025-Server-Statistics-Architecture.md)**: Comprehensive statistics collection for operational visibility and test validation
- **[0036-Collaborative-Sessions-and-Hybrid-Transport](0036-Collaborative-Sessions-and-Hybrid-Transport.md)**: Hybrid transport architecture enabling dynamic collaboration sessions with role-based permissions and email-based invitations
- **[0040-Single-Authority-State-Model](0040-Single-Authority-State-Model.md)**: Single-authority state model where pieces exist only on server; operations-only API with capability symmetry but authority asymmetry
- **[0045-Instrument-Library](0045-Instrument-Library.md)**: Server-side singleton instrument registry with optimistic locking, lazy frontend caching, event-driven synchronisation, and a bundled library covering the full orchestral repertoire from Bach to Messiaen
- **[0046-Reference-Passing-In-Process-Transport](0046-Reference-Passing-In-Process-Transport.md)**: Reference-passing marshallers eliminating Clojure-protobuf conversion overhead for in-process gRPC, completing the optimisation chain started by ADR-0019
- **[0051-Filesystem-Operations-Real-and-Virtual](0051-Filesystem-Operations-Real-and-Virtual.md)**: Backend filesystem-operations contract over opaque tokens — list, open, save, delete, move — identical across real and virtual storage and across in-process and network transport; no OS path crosses the boundary, security (disclosure, traversal, sandbox) is structural, and identity, access, and serialisation are seams to ADRs 0012, 0036, and 0007
- **[0052-Change-Detection-and-Event-Generation](0052-Change-Detection-and-Event-Generation.md)**: How a backend mutation becomes an event — detection at the single VPD write funnel, a declaratively-conferred trait emitting `:piece-structure-changed` for structural changes, agent-deferred emission coalesced to exactly one event per outermost transaction, the per-piece dirty flag held by the Piece Manager outside the piece value, and the coarse-structure versus fine-formatting invalidation regimes that drive the frontend's invalidate→refetch

## Extensibility & Interoperability

Plugin architecture and external format interchange.

- **[0003-Plugins](0003-Plugins.md)**: Plugin architecture for extensibility
- **[0030-MusicXML](0030-MusicXML.md)**: MusicXML interoperability with comprehensive importer/exporter

## Backend: Rendering & Layout

Computing visual layout and engraving decisions from semantic musical data.

- **[0013-Slur-Formatting](0013-Slur-Formatting.md)**: Convex half-hull slur shape with copper plate aesthetics (rounded endpoints, variable thickness); foundational algorithms for point collection and hull calculation
- **[0028-Hierarchical-Rendering-Pipeline](0028-Hierarchical-Rendering-Pipeline.md)**: Six-stage rendering pipeline with plugin-based formatters for professional music engraving
- **[0037-Measure-Distribution-Optimization](0037-Measure-Distribution-Optimization.md)**: Capacity-constrained optimal segmentation in the Knuth–Plass family, fitting each system by blocking springs (Hegazy and Gourlay), with exact optimisation of the stated cost
- **[0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)**: Backend-authoritative rendering with terminal frontend execution and GPU-accelerated vector rendering
- **[0055-Horizontal-Spacing](0055-Horizontal-Spacing.md)**: How Stages 1 and 2 produce ADR-0037's springs — every horizontal rule in one of four forms (ideal width, blocking width, constraint spanning several columns, variant at a break); atoms with origins and contours built from glyph outlines (ADR-0056); the raster of columns and its gap classes; ideal widths from an exact interpolated duration table, an anchoring duration and the controlling duration; blocking widths from contours and clearances; column drags stored as transfers of ideal width; generative property tests for the invariants, with values settled by measuring printed engravings
- **[0056-Glyph-Geometry-from-Outlines](0056-Glyph-Geometry-from-Outlines.md)**: Glyph geometry for layout read from the fonts’ outlines and never rendered — four profiles per glyph (left, right, bottom, top), bounded exactly from outside by de Casteljau subdivision in rational arithmetic, computed once at font registration and frozen as data keyed by the font file’s content hash and the algorithm’s version, so that layout only reads them; SMuFL cut-outs kept as a cross-check at registration and a statement of the designer’s intent
- **[0057-Reference-Model-of-the-Spacing-Pipeline](0057-Reference-Model-of-the-Spacing-Pipeline.md)**: An exact, executable model of the pipeline's Stages 1 to 5, as far as horizontal spacing, casting off and beams reach, kept in two implementations that agree exactly: a Python reference that computes every figure about spacing, casting off, beams and glyph geometry in the ADRs, and a self-contained, public JavaScript version in which every setting is live; each stage it covers specified on it before it is built, with reference values as the contract for the Clojure implementation's tests; the exploration's loop of eye, model and plate, by which principles are found before they are built; every horizontal rule folded into one model, which keeps spacing fast and predictable
- **[0058-Variants-at-a-Break](0058-Variants-at-a-Break.md)**: What differs where a system starts or ends: every barline a discretionary break in TeX's sense, with three records (no break, system end, system start) beside each stack's interior, so that a system is start + interiors + mids + end; rigid preamble blocks from one table keyed by the clefs and keys in force, identical down the page by construction; rigid postamble blocks; material at a break placed by where it is anchored, with no separate gutter or no-break width; the approach to the first note as the system-start form of the leading gap, measured from the preamble as from a wall; rows of prefatory items rigid wherever they stand; all known before breaking, with an exact early-termination bound
- **[0059-Instruments-Names-Brackets-Braces-and-Barlines](0059-Instruments-Names-Brackets-Braces-and-Barlines.md)**: What a score shows of its instruments at each system's start, and how they divide its barlines, decided from the instruments defined in the Instrument Library and listed by each layout: brackets and braces in the left margin, following the system's x and its inset and moving no spring; a bracket's ends clearing the clefs and signatures beside them, measured on the glyphs' bottom and top profiles; a brace's form, SMuFL's five, chosen by the span it covers through four band settings, drawn proportionally and never wider than a maximum, Bravura's where the font lacks it; what the instrument, the stave and the layout each say, as maps; sections read from the instruments' families, the layout saying which families are sections, by default none, and whether each has a bracket or a long brace, with barlines broken between them; groups within a section, as the violins, stated by the instruments; brackets and braces nested to any depth, in a stated order, normally the smaller outside the larger, any of them added, removed or changed by the user; a name centred on the staves it covers, read from which staves have names; barline joins an input to Stage 2, decided apart from the left margin by the instruments, their staves and the barline's type, any barline joined, broken or hidden by the user and the choice held by the layout; a barline's type a keyword, and the types that run through every stave named by the piece, by default the final barline alone; the white between nested brackets and braces, which name each system shows and what a repeat split by a system break follows open
- **[0060-Page-Turns-in-Parts](0060-Page-Turns-in-Parts.md)**: A part's systems, pages and page turns chosen together, in one optimisation that is exact for its cost: systems close to their natural width, pages filled unless their systems would stand too far apart, facing pages alike, turns priced by the seconds of rest around them, and blank pages before movements where they help; a search that estimates every page from below, works out only the pages the best layout depends on, and has a system built only where its height matters; every core at work, and exact decisions through a floating-point filter; an edit worked out at its own place, and what has been found out saved with the layout

## Frontend: Execution & UI

Executing rendering decisions and handling user interaction.

- **[0005-JavaFX-and-Skija](0005-JavaFX-and-Skija.md)**: UI framework and rendering technology
- **[0006-SMuFL](0006-SMuFL.md)**: Adoption of SMuFL as the sole font standard for musical symbol rendering
- **[0047-Font-Management](0047-Font-Management.md)**: Font registry component with dual Skija/JavaFX registration, bundled-first loading, local font discovery, exact version matching for pieces, and multi-user font consistency
- **[0048-SMuFL-Glyph-Selection-Architecture](0048-SMuFL-Glyph-Selection-Architecture.md)**: Class-driven glyph selection mechanism: logical keywords → SMuFL classes → three-level cascade (house style → piece → local) → font availability filtering, with full class inventory and the additional-glyphs mechanism for historical variants
- **[0049-Clef-Registry](0049-Clef-Registry.md)**: Clef registry mapping keywords to structured definitions (class, line/space, pitch, additional-glyphs); first concrete implementation of the ADR-0048 glyph selection architecture, with 17 default clefs and support for user-defined clefs
- **[0031-Frontend-Event-Driven-Architecture](0031-Frontend-Event-Driven-Architecture.md)**: Separate event systems with Event Router for frontend-backend event synchronization
- **[0032-Flow-Mode](0032-Flow-Mode.md)**: Ooloi Flow Mode – stateful modal keyboard input paradigm revival
- **[0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)**: Backend-authoritative rendering with terminal frontend execution and GPU-accelerated vector rendering
- **[0039-Localisation-Architecture](0039-Localisation-Architecture.md)**: Frontend-only localisation with PO files, single translation API, and build-time verification — see the [Translator's Guide](../guides/TRANSLATORS_GUIDE.md) for the translator-facing companion
- **[0042-UI-Specification-Format](0042-UI-Specification-Format.md)**: Pure cljfx maps with namespace-qualified keys for UI specifications; plugin-friendly format with gRPC serialization and window lifecycle management
- **[0043-Frontend-Settings](0043-Frontend-Settings.md)**: Global application settings with atom-based storage, EDN persistence, translated choice labels, and registry-driven Settings window
- **[0053-Piece-Window-and-Piece-Preferences](0053-Piece-Window-and-Piece-Preferences.md)**: The Piece Window — a live view and workspace over the backend-authoritative piece: the Musicians and Layouts panes, drag-and-drop assembly composed into atomic `SRV/atomic` gestures (one `:piece-structure-changed` event, one named undo step), the dynamic title with dirty and shared decorators, the per-piece Piece Preferences window, and everything under backend undo/redo
- **[0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md)**: Naming and numbering as a consequence of the drop rather than a task it leaves behind — the piece-wide instrument axis counted by exact name (transposition included), the musician taking its name, short-name and number from its main instrument, the freeze that writes only to `nil` beside the comparison that overwrites only the automation's own output, holes reported by a non-blocking signal instead of silently closed, three numeral settings composing the shown label, and the doubling annotation
- **[0061-Local-and-Global-Changes-in-the-User-Interface](0061-Local-and-Global-Changes-in-the-User-Interface.md)**: How far a change made on the page reaches where there is a choice: local, in the system where it is made, or global, in every system of the layout, with Option held on macOS or Ctrl on Windows and Linux; one key that always means more; the reach seen before the change is made; a system changed by itself keeps its change

## Audio Architecture

Playback generation delegated to frontend plugins with backend coordination.

- **[0027-Plugin-Based-Audio-Architecture](0027-Plugin-Based-Audio-Architecture.md)**: Frontend plugin-based audio architecture with complete backend-frontend audio separation
- **[0041-Ooloi-Virtual-Instrument-Definition-OVID](0041-Ooloi-Virtual-Instrument-Definition-OVID.md)**: YAML-based virtual instrument definition with canonical technique taxonomy, calibration requirements, and fallback generators
- **[0044-MIDI-Input-Library-and-Boundary-Architecture](0044-MIDI-Input-Library-and-Boundary-Architecture.md)**: `javax.sound.midi` as single MIDI API, CoreMidi4J as macOS SPI provider, and hard input boundary filter accepting only note and sustain messages

## Platforms & Distribution

The authoritative record of which `(os, arch)` pairs Ooloi targets, and the reasoning behind those choices.

- **[0050-Platform-Support-Policy](0050-Platform-Support-Policy.md)**: Supported platforms (macOS `aarch64`, Windows `x86_64`, Linux `x86_64`); Apple Silicon-only decision with the four-case Rosetta matrix, JVM-under-Rosetta pathology, build-on-target discipline, and Apple's deprecation timeline. The single source of truth for "what does Ooloi run on?"
