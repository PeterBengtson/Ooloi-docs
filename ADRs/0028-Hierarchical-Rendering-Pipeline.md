# ADR-0028: Hierarchical Rendering Pipeline with Plugin-Based Formatters

## Status

Accepted

## Table of Contents

- [Context](#context)
  - [Architectural Foundation: Frontend-Backend Separation](#architectural-foundation-frontend-backend-separation)
- [Decision](#decision)
- [Six-Stage Pipeline Architecture](#six-stage-pipeline-architecture)
  - [Pipeline Stage 1: Atom Formation and Extent Calculation (Fan-Out per Measure)](#pipeline-stage-1-atom-formation-and-extent-calculation-fan-out-per-measure)
  - [Pipeline Stage 2: Raster Creation (Fan-In across Measure Stack)](#pipeline-stage-2-raster-creation-fan-in-across-measure-stack)
  - [Pipeline Stage 3: System Breaking (Single)](#pipeline-stage-3-system-breaking-single)
  - [Pipeline Stage 4: Atom Positioning (Fan-Out per Measure)](#pipeline-stage-4-atom-positioning-fan-out-per-measure)
  - [Pipeline Stage 5: Spanners and Margins (Fan-Out per Musician)](#pipeline-stage-5-spanners-and-margins-fan-out-per-musician)
  - [Pipeline Stage 6: Page Breaking (Single)](#pipeline-stage-6-page-breaking-single)
- [Atom-Relative Geometry Invariant](#atom-relative-geometry-invariant)
  - [Plugin Architecture Integration](#plugin-architecture-integration)
  - [Cross-Tree Caching Architecture: Layout Integration](#cross-tree-caching-architecture-layout-integration)
- [User Interaction Flow](#user-interaction-flow)
- [Computational Scaling Characteristics](#computational-scaling-characteristics)
- [Claypoole Integration Architecture](#claypoole-integration-architecture)
  - [Shared Threadpool](#shared-threadpool)
  - [Teardown: In-Flight Work Is Waited On by Whoever Started It](#teardown-in-flight-work-is-waited-on-by-whoever-started-it)
  - [Cancellation Contract](#cancellation-contract)
- [Caching and Incremental Processing](#caching-and-incremental-processing)
  - [Staleness: The State That Drives Incremental Formatting](#staleness-the-state-that-drives-incremental-formatting)
  - [Client-Server Event Coordination](#client-server-event-coordination)
- [Rationale](#rationale)
  - [Positive Aspects](#positive-aspects)
- [Trade-offs](#trade-offs)
- [Alternatives Considered](#alternatives-considered)
  - [Alternative 1: Hardcoded Core Notation Elements](#alternative-1-hardcoded-core-notation-elements)
  - [Alternative 2: Second-Pass Modification for System-Start Elements](#alternative-2-second-pass-modification-for-system-start-elements)
  - [Alternative 3: Dual Computation (Two Complete Measure Layouts)](#alternative-3-dual-computation-two-complete-measure-layouts)
  - [Alternative 4: Post-Hoc Spacing Adjustment](#alternative-4-post-hoc-spacing-adjustment)
- [References](#references)
  - [Related ADRs](#related-adrs)
  - [Technical Dependencies](#technical-dependencies)
  - [Performance Characteristics](#performance-characteristics)
- [Notes](#notes)

## Context

Musical notation software faces computational challenges when handling large orchestral scores containing hundreds of thousands of individual musical elements. The fundamental problem involves coordinating distinct concerns: musical logic resolution, spatial arrangement calculations, and visual rendering - each with different computational characteristics and parallelisation opportunities.

**Real-World Scalability Challenge**: Traditional notation software famously struggles with large complex scores such as Strauss's Elektra recognition scene - dense orchestral passages with intricate notation that cause performance degradation, memory exhaustion, and unresponsive editing. These scenarios expose the limitations of eager computation approaches that attempt to process entire scores regardless of user viewport or editing context.

**Architectural Purpose**: This specification addresses the scalability limitations of existing notation software when processing large orchestral scores. The 6-stage hierarchical rendering pipeline with plugin integration provides the foundation for handling complex notation efficiently across multiple CPU cores.

**Scalability Approach**: The fan-out/fan-in architecture enables parallel processing during computationally intensive stages, providing linear scaling characteristics with available CPU cores for both simple and complex musical scores.

The challenge lies in providing a unified architecture that handles both fundamental notation formatting (chord layouts, articulation placement, beam positioning) and contemporary notational extensions without architectural distinction or performance compromise.

Ooloi requires an architecture that maintains responsive editing performance with the most demanding symphonic works whilst implementing all notation formatting through a unified plugin system where canonical plugins handle standard notation alongside custom extensions.

### Architectural Foundation: Frontend-Backend Separation

Ooloi's [frontend-backend separation](0001-Frontend-Backend-Separation.md) provides multiple architectural advantages that directly inform the rendering pipeline design:

**Separation of Concerns**: Frontend remains pure UI/rendering while backend handles musical logic and computation, preventing architectural conflation and maintaining clean cognitive boundaries.

**Collaboration as Consequence**: Standalone applications operate as "collaboration groups of 1" - the same architectural patterns scale naturally to multi-user scenarios without special collaborative features.

**Performance Without Compromise**: In-process gRPC transport eliminates 99% of network overhead (36μs roundtrip measured on 2018 MacBook Pro), proving separation costs nothing performance-wise whilst enabling optimal lazy evaluation patterns.

**Type Fidelity Preservation**: Clojure defrecord instances (`Tuplet`, `Pitch`, etc.) maintain identical structure across gRPC boundaries, eliminating serialization impedance mismatch and enabling plugins to operate identically in local or distributed modes.

## Decision

Ooloi implements a **six-stage hierarchical rendering pipeline** with comprehensive plugin integration and intelligent client-server coordination:

## Six-Stage Pipeline Architecture

```mermaid
flowchart LR
    A[Measure<br/>Changes] --> B["Stage 1<br/>Atom Formation<br/>(Fan-out per measure)"]
    B --> C["Stage 2<br/>Raster Creation<br/>(Fan-in)"]
    C --> D["Stage 3<br/>System Breaking<br/>(Single)"]
    D --> E["Stage 4<br/>Atom Positioning<br/>(Fan-out per measure)"]
    E --> F["Stage 5<br/>Spanners & Margins<br/>(Fan-out per musician)"]
    F --> G["Stage 6<br/>Page Breaking<br/>(Single)"]

    B1[Rhythmic Content<br/>Musical Elements<br/>Accidental Decisions] --> B
    B --> B2[Atoms with Contours<br/>Rhythm, Declared Constraints<br/>Cached Paintlists]

    C1[Atoms and Contours<br/>Per-Staff Rhythm] --> C
    C --> C2[Unified Raster<br/>Gaps as Springs<br/>Stack Interiors, Barline Records]

    D1[Stack Interiors, Barline Records<br/>System Width] --> D
    D --> D2[Break Decisions<br/>Adjustment Ratios]

    E1[Adjustment Ratios<br/>Gaps as Springs] --> E
    E --> E2[Positioned Atoms<br/>Absolute Coordinates]

    F1[Final Atom Positions] --> F
    F --> F2[Ties, Slurs, Beams<br/>System Heights]

    G1[System Heights] --> G
    G --> G2[Page Breaks<br/>Final Layout]

    style B fill:#bbdefb,color:#000
    style C fill:#c5e1a5,color:#000
    style D fill:#fff9c4,color:#000
    style E fill:#f8bbd9,color:#000
    style F fill:#ffe0b2,color:#000
    style G fill:#d1c4e9,color:#000
```

### Pipeline Stage 1: Atom Formation and Extent Calculation (Fan-Out per Measure)

Stage 1 processes individual measures in parallel (fan-out per measure), with each measure independently calculating its rhythmic content, the geometry of its atoms, and cached visual representations. Each rhythmic position forms an "engraving atom" - noteheads, stems, accidentals, articulations positioned relative to each other as an indivisible unit. All glyph positions within an atom are relative to the atom's origin point (see [Atom-Relative Geometry Invariant](#atom-relative-geometry-invariant)), enabling atoms to be repositioned without internal recomputation.

Each atom has a left and a right contour: for every band of height, its leftmost and rightmost ink relative to its origin, the left edge of its principal notehead column ([ADR-0055](0055-Horizontal-Spacing.md#atoms-and-contours)). These contours are the extents of this stage’s title, built from the glyphs’ profiles, which are computed from the fonts’ outlines when a font is registered ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md)); Stage 5 reads the glyphs’ top and bottom profiles for vertical placement. Stage 1 also records each stave's rhythm, declares as geometry the constraints spanning several columns that the measure implies, and supplies, for every atom that can stand first in a system, its system-start contour (courtesy accidentals for tied-to notes) and the minimum forms of continuations ending at it, tie continuations and glissando ends ([ADR-0058](0058-Variants-at-a-Break.md)). It computes no widths: each gap's ideal and blocking width, and the records of each barline, are formed in Stage 2. Plugin atom hooks fire for each notational element, producing atoms with contours and cached paintlists, and may declare constraints. A measure draws, before its closing barline, a clef change that takes effect at the start of the next measure, so it reads the clef the next measure begins with ([ADR-0055](0055-Horizontal-Spacing.md#the-bar-boundary)). Once calculated, atoms remain immutable until measure content or that clef changes, or a font or a setting that changes glyph geometry, such as a ledger line's minimum protrusion ([ADR-0055](0055-Horizontal-Spacing.md#minimum-protrusion)).

**Stage 1 is width-complete**: It supplies all horizontal space requirements, including spanner anchors, as geometry and declared constraints, from which Stage 2 forms the complete width information Stage 3 needs for optimal distribution.

### Pipeline Stage 2: Raster Creation (Fan-In across Measure Stack)

Stage 2 creates a unified rhythmic raster across the vertical measure stack (fan-in) from all measures at this temporal position. When measures have different rhythmic content, reconciliation produces synchronized vertical alignment with rational rhythmic positions (including tuplet divisions like 1/3, 2/3). Each gap between neighbouring columns becomes a spring: its ideal width from the durations sounding at its left column, its blocking width from the contours on either side, the largest across the staves. Constraints spanning several columns are reduced to blocking widths, those that cross a barline in a second step across neighbouring stacks ([ADR-0055](0055-Horizontal-Spacing.md#stages-1-and-2)). Stage 2 builds the preamble table, and computes each stack's interior and each barline's three records, for no break, a system's end and a system's start ([ADR-0058](0058-Variants-at-a-Break.md)). The resulting MeasureStackFormatter keeps every gap's springs and the records for Stage 3 ([ADR-0037 §Interface Contract](0037-Measure-Distribution-Optimization.md#interface-contract)), establishing the solution space between physical feasibility (blocking widths) and musical intent (ideal widths). This unified raster with complete width metrics becomes the input for Stage 3 system breaking.

### Pipeline Stage 3: System Breaking (Single)

Stage 3 uses Knuth-Plass dynamic programming to determine optimal system break points (single pass, not parallelizable). With complete information from Stage 2, each stack's interior and each barline's records, it reads the records and nothing else, with no on-demand computation: a candidate system takes its start record, its stacks' interiors, the mids of its inner barlines and its end record ([ADR-0058](0058-Variants-at-a-Break.md#what-stage-3-receives)). The algorithm subtracts their fixed widths from the available system width, then solves exactly for each system's adjustment ratio. Each system's cost is the Knuth–Plass demerits of its adjustment ratio (ADR-0037), producing breaks that are globally optimal for that cost function, given its inputs. Output: system break decisions and an adjustment ratio per system - no atom positioning yet. After this stage, horizontal distribution is determined but atoms remain unpositioned. See [ADR-0037](0037-Measure-Distribution-Optimization.md) for the complete algorithm and distribution mathematics, and [ADR-0058](0058-Variants-at-a-Break.md) for the records.

In a part, system breaks are chosen together with the pages and the page turns, in one search with Stage 6 ([ADR-0060](0060-Page-Turns-in-Parts.md)).

### Pipeline Stage 4: Atom Positioning (Fan-Out per Measure)

Stage 4 positions atoms at their actual coordinates (fan-out per measure, parallel processing), filling the width Stage 3 priced for each system at a ratio of its own ([ADR-0037 §Width Allocation](0037-Measure-Distribution-Optimization.md#width-allocation-applying-the-adjustment-ratio)): under compression every gap gives up the same share of its ideal width, stopping at its blocking width, and under stretching the system's room is shared out through the gaps' stretch weights ([ADR-0055](0055-Horizontal-Spacing.md#the-stretch-weight)). Neither ever moves a break. Atoms are assigned final x,y coordinates from the resulting column positions. Cached paintlists from Stage 1 are positioned at absolute coordinates. Atoms are repositioned, not recreated - their internal geometry remains immutable. Output: positioned atoms ready for Stage 5 spanners.

### Pipeline Stage 5: Spanners and Margins (Fan-Out per Musician)

Stage 5 renders connecting elements using finalized atom positions from Stage 4 (fan-out per musician, parallel processing). Each musician independently generates their spanners (ties, slurs, beams, hairpins, pedal markings, ottava lines) - no cross-musician coordination required. Spanners are musician-local: ties connect notes played by the same musician, beams within the same part. Left margins are drawn (instrument names, clefs, brackets, braces, key signatures), at the positions Stage 4 gives; instrument names, brackets and braces as [ADR-0059](0059-Instruments-Names-Brackets-Braces-and-Barlines.md) specifies them. At a system start, courtesy accidentals and tie and glissando continuations are drawn into the room the leading gap's system-start form reserved ([ADR-0058](0058-Variants-at-a-Break.md#stages-4-and-5)). Each musician determines their vertical space requirements - spanners may push staves apart. Output: system heights (maximum vertical extent across all musicians in each system).

**Stage 5 is height-complete**: System heights are definitive, providing Stage 6 with complete information for page breaking.

### Pipeline Stage 6: Page Breaking (Single)

In a score, Stage 6 determines page break points by a dynamic programme over the system sequence (single pass, not parallelizable), whose cost function is not yet specified ([ADR-0037 §Page Breaking](0037-Measure-Distribution-Optimization.md#page-breaking-second-pass-stage-6)). With complete information from Stage 5 (actual system heights including all spanner vertical extent), the algorithm arranges systems vertically within page boundaries, adding or removing pages as needed. A page it rebuilds keeps its insets, and a page it removes goes with them ([ADR-0037 §Variable System Widths](0037-Measure-Distribution-Optimization.md#variable-system-widths)). Output: final page breaks, completing the layout. After this stage, all positions (horizontal and vertical) are final.

**In a part, Stages 3 and 6 are one search.** A part's pages must end where the player can turn, which pages made of ready-chosen systems seldom do. The search chooses systems, pages and turns together, and has Stages 4 and 5 build a system when it needs that system's height and cannot know it otherwise. Each system is built once, from Stage 2's records alone, and nothing it yields changes another system or an earlier stage, so a part's pipeline is one-way as a score's is ([ADR-0060](0060-Page-Turns-in-Parts.md#in-a-part-stages-3-and-6-are-one-search)).

**Why Stage 6 is separate from Stage 3 in a score**: Horizontal distribution (system breaking) cannot know vertical space requirements until Stage 5 computes spanner extent. Separating system and page breaking enables complete information at each stage. The cost is that system breaks are chosen before system heights exist, so the breaker cannot avoid breaks that align protruding symbols of adjacent systems and force those systems apart; any mitigation belongs to Stage 6 ([ADR-0037](0037-Measure-Distribution-Optimization.md#consequences)).

**Closed semantic model and algorithmic optimality:** For comprehensive discussion of how the complete-information architecture protects the closed semantic model and enables deterministic optimal distribution, see [ADR-0037: Protecting the Closed Semantic Model](0037-Measure-Distribution-Optimization.md#protecting-the-closed-semantic-model).

## Atom-Relative Geometry Invariant

**Fundamental Property**: All glyph positions within an atom are expressed relative to the atom's origin point, never as absolute coordinates. This invariant is foundational to the pipeline's efficiency.

**Atom contents (all relative to origin):**
- Notehead positions
- Accidental positions
- Stem geometry
- Articulation positions
- Flag/beam attachment points
- Collision boundaries
- Attachment points for connecting elements

**Architectural consequences:**

1. **Translation without recomputation**: Moving an atom horizontally or vertically requires only updating its origin coordinate. No internal geometry recalculation occurs.

2. **Trivial cache invalidation**: Stage 1 reruns for a measure only when its content changes; when the clef the next measure begins with changes, which it draws before its closing barline ([ADR-0055](0055-Horizontal-Spacing.md#the-bar-boundary)), so that a clef change taking effect at the start of measure M changes M−1's Stage 1 output, and with it M−1's width; or when a font, or a setting that changes glyph geometry such as a ledger line's minimum protrusion, changes the measure's atoms ([ADR-0055](0055-Horizontal-Spacing.md#minimum-protrusion)). Layout changes (system width, page height, spacing parameters) never trigger Stage 1 recomputation.

3. **Rendering becomes pure projection**: At paintlist generation time, atoms are translated to their final positions. No structural decisions remain - only coordinate transformation.

| Change Type | Stage 1 | Stage 2 | Stage 3 | Stage 4 | Stage 5 | Stage 6 |
|-------------|---------|---------|---------|---------|---------|---------|
| Edit measure M | Recompute M, with the exceptions below | Reconcile M's stack | Redistribute systems | Position atoms | Reconnect spans | May rebreak pages |
| Edit to a barline, or a drag of a barline or a column | Nothing | Reconcile the stacks beside it | Redistribute systems | Position atoms | Reconnect spans | May rebreak pages |
| System width change | Nothing | Nothing | Redistribute systems | Position atoms | Reconnect + system-start decorations | May rebreak pages |
| Change to a setting read first in Stage 3, a lock or an inset | Nothing | Nothing | Redistribute systems | Position atoms | Reconnect + system-start decorations | May rebreak pages |
| Page height change | Nothing | Nothing | Nothing | Nothing | Nothing | Rebreak pages |
| Style change (spacing) | Nothing | Reconcile | Redistribute systems | Position atoms | Reconnect + system-start decorations | May rebreak pages |
| Change to a setting read only for the stretch weights | Nothing | Stretch weights only | Nothing | Position atoms | Reconnect + system-start decorations | May rebreak pages |
| Style change (forms or fonts) | Recompute measures whose glyph geometry changes | Reconcile | Redistribute systems | Position atoms | Reconnect + system-start decorations | May rebreak pages |
| Placement setting (Stage 5 only), or the names' margin | Nothing | Nothing | Nothing | Nothing | Re-place within atoms + reconnect | May rebreak pages |
| Add/remove instrument | Recompute affected | Reconcile all | Redistribute systems | Position atoms | Reconnect | Rebreak pages |

An edit to measure M recomputes Stage 1 for M alone, with two exceptions: a clef or key signature change also recomputes every later measure it governs, and a clef change at M's start recomputes M−1, which draws it before its closing barline ([ADR-0055](0055-Horizontal-Spacing.md#the-bar-boundary)).

In a part, a change that the table brings to Stage 6 can move system breaks as well as page breaks, since the two are chosen together. A changed tempo reaches Stage 3 in a part, and only there, since it changes how long a rest lasts and so where the pages can be turned.

**Invariant enforcement**: Atoms are immutable data structures. Once Stage 1 produces an atom, its internal geometry cannot be modified. Stages 4 and 5 consume atoms; they do not mutate them. Stage 5 does adjust elements belonging to an atom to the space Stage 4 gives, such as an accidental's distance from its notehead, a ledger line's length or a stem's, within ranges the atom declares, and places loose elements such as a *pizz.* beside it ([ADR-0013](0013-Slur-Formatting.md#the-pipeline-is-one-way-and-what-stage-5-may-change)). It does so with offsets of its own, positioned data applied to the atom when it is drawn: what is drawn is the atom with Stage 5's offsets, and the cached atom is never modified ([ADR-0013](0013-Slur-Formatting.md#modifications-are-offsets)).

### Plugin Architecture Integration

Every notational element participates through a unified plugin interface with **two-stage participation**:

```mermaid
flowchart LR
    A[Musical Element] --> B[Plugin Registry]
    B --> C[Atom Hook]
    B --> D[Spanner Hook]

    C --> C1[Input: Element + Context]
    C1 --> C2[Output: Atom with<br/>Cached Paintlist]

    D --> D1[Input: Element + Final Positions]
    D1 --> D2[Output: Spanner<br/>Rendering Instructions]

    C2 --> F[Stage 1: Atom Formation]
    D2 --> G["Stage 5: Spanners and Margins<br/>(per musician)"]

    style C fill:#bbdefb,color:#000
    style D fill:#ffe0b2,color:#000
    style F fill:#c5e1a5,color:#000
    style G fill:#fff3e0,color:#000
```

#### Atom Hook (Stage 1)
Plugins produce atoms with cached paintlists for non-connecting elements:
- **Input**: Musical element data and contextual information
- **Output**: Atom containing its contours and cached paintlist (rendering instructions), and any constraints spanning several columns the element implies ([ADR-0055](0055-Horizontal-Spacing.md#formatter-conditions-and-plugins))
- **Participation**: Required for all elements with visual representation
- **Purpose**: Single-pass atom formation - contour calculation and paintlist generation happen together
- **Caching**: Paintlists are immutable and cached with the atom, positioned later by Stage 4

#### Spanner Hook (Stage 5)
Plugins generate connecting elements using finalized atom positions:
- **Input**: Musical element data with absolute final atom positions (from Stage 4)
- **Output**: Rendering instructions for elements that connect atoms (ties, slurs, beams, hairpins, etc.)
- **Participation**: Required only for elements that connect across atoms
- **Purpose**: Generate spanners that adapt to final layout using complete position information

**Plugin Examples**:
```clojure
;; Non-connecting element plugin
(defrecord ArticulationPlugin []
  (atom-hook [_ art ctx]
    ;; Stage 1: Produce atom with contours and cached paintlist
    (let [contours (calculate-contours art ctx)
          paintlist (render-glyph art)]
      (create-atom contours paintlist)))
  (spanner-hook [_ _ _] nil))

;; Connecting element plugin
(defrecord TiePlugin []
  (atom-hook [_ tie ctx]
    ;; Stage 1: declare the tie as a constraint between its two notes;
    ;; Stage 2 forms the distance from the minimum tie length
    (declare-constraint :tie (tied-notes tie ctx)))
  (spanner-hook [_ tie positions]
    ;; Stage 5: Generate tie curve using final positions
    (generate-tie-curve tie positions)))

;; Hybrid plugin - both atom and spanner
(defrecord BeamPlugin []
  (atom-hook [_ beam ctx]
    ;; Stage 1: contours reserving every stem length the beam may give,
    ;; within its declared range; no stem is drawn yet
    (let [contours (stem-envelopes beam ctx)]
      (create-atom contours nil)))
  (spanner-hook [_ beam positions]
    ;; Stage 5: beam slant, stem lengths and beam line, from final positions
    (generate-beam-and-stems beam positions)))
```

**Registry-Based Discovery**: The plugin registry maintains mappings between musical elements and their formatters, enabling runtime composition and replacement of notational elements with flexible stage participation.

### Cross-Tree Caching Architecture: Layout Integration

The MeasureStackFormatter provides vertical coordination across all staves at each measure position. This architecture is implemented through the Layout model's `stack-formatters` vector, where each formatter manages the vertical alignment and spacing of one measure position across every stave in the score.

#### Layout Model Integration

```clojure
(defrecord Layout [id page-views stack-formatters name musician-uuids sections brackets])

;; stack-formatters is a vector of MeasureStackFormatter records
;; indexed by measure position: [formatter-measure-1, formatter-measure-2, ...]
;; Each formatter coordinates the vertical stack of simultaneous measures
```

**Vertical Coordination Architecture:**

- **Stack Definition**: Each "stack" is the vertical collection of measures at the same time position across all staves (measure 1 on violin + measure 1 on viola + measure 1 on cello + etc.)

- **One Formatter Per Stack**: `stack-formatters[17]` manages measure 17 across ALL staves - ensuring consistent rhythmic spacing and width optimization for that vertical slice of the score

- **Simultaneous Content**: All measures in a stack contain simultaneous musical content that must be vertically aligned and rhythmically coordinated

**Example - String Quartet Measure 5:**
```
Violin I:    [measure 5 content]  ←
Violin II:   [measure 5 content]  ← stack-formatters[5] coordinates
Viola:       [measure 5 content]  ← all of these vertically
Cello:       [measure 5 content]  ←
```

- **Internal-Only Scope**: The stack-formatters vector is intentionally excluded from the public API - it serves purely as an internal optimization mechanism for the rendering pipeline.

**Caching Strategy:**

- Atom geometry and contours (Stage 1) are cached and only recomputed when measure content, a font or a setting that changes glyph geometry changes; each stack's springs and interior, and each barline's records (Stage 2), are recomputed when content beside them or a spacing parameter changes ([ADR-0055](0055-Horizontal-Spacing.md#stages-1-and-2)), with the preamble table cached once per layout ([ADR-0058](0058-Variants-at-a-Break.md#the-preamble-table))
- Stage 3 reads only the cached records, and each stack's actual width after Stage 4 is cached with them ([ADR-0037](0037-Measure-Distribution-Optimization.md#caching-and-incremental-recompute))

#### Cross-Tree Consistency Guarantees

**Timewalker Coordination**: All measures within a stack are processed with identical rhythmic raster data, ensuring perfect cross-stave alignment even when measures exist in different visual tree branches.

**STM Transaction Safety**: Width updates and cache invalidation occur within STM transactions, maintaining consistency across the entire layout during concurrent access.

This architecture enables the pipeline to achieve both tree structure benefits (encapsulation, modularity) and cross-tree optimization benefits (efficient constraint solving, temporal coordination) simultaneously.

## User Interaction Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant B as Backend
    participant P as Pipeline
    participant C1 as Client 1
    participant C2 as Client 2

    Note over U,C2: Phase 1: User Interaction & Frontend Processing
    U->>F: Click on stave location
    F->>F: Hit-testing & VPD resolution
    F->>B: add-note(measure-vpd, piece-id, note-data)

    Note over U,C2: Phase 2: Backend STM Transaction (36μs roundtrip)
    B->>B: STM transaction begins
    B->>B: Musical data updated (types preserved)
    B->>B: STM transaction commits
    B->>F: API response confirmation

    Note over U,C2: Phase 3: Asynchronous Pipeline Processing (100ms batch)
    B->>P: Queue affected elements for raster
    P->>P: Stage 1: Engraving atom formation<br/>(plugin atom hooks fire)
    P->>P: Stage 2: Raster and springs per stack<br/>(ideal and blocking widths, constraints, barline records)
    P->>P: Stage 3: System breaking<br/>(Knuth-Plass optimal distribution)
    P->>P: Stage 4: Atom positioning<br/>(fill each system's priced width)
    P->>P: Stage 5: Spanners and margins<br/>(per-musician connecting elements + system-start decorations)
    P->>P: Stage 6: Page breaking<br/>(if system heights changed)
    P->>B: Updated MeasureView{glyphs, curves}

    Note over U,C2: Phase 4: Event Broadcasting & Cache Invalidation
    B->>F: Event: measures-invalidated [127]
    B->>C1: Event: measures-invalidated [127]
    B->>C2: Event: measures-invalidated [127]

    F->>F: Mark measure 127 cache stale
    C1->>C1: Mark measure 127 cache stale
    C2->>C2: Mark measure 127 cache stale

    Note over U,C2: Phase 5: Lazy Visual Refresh (viewport-aware)
    alt Measure 127 visible in viewport
        F->>B: Request fresh MeasureView(127)
        B->>F: Updated paintlist data
        F->>F: Update local cache
        F->>F: Skija: paintlist → Pictures → tiles
        F->>U: Visual refresh (note appears)
    else Measure 127 not visible
        F->>F: Keep cache stale, defer until navigation
    end

    alt Client 1 viewing measure 127
        C1->>B: Request fresh MeasureView(127)
        B->>C1: Same updated paintlist (shared computation)
        C1->>C1: Render updated view
    end

    alt Client 2 not viewing measure 127
        Note over C2: Cache stays stale until user navigates there
    end
```

This sequence illustrates the complete system flow when a user adds a note, demonstrating the pipeline's lazy evaluation characteristics, asynchronous batching, collaborative event distribution, and viewport-aware client responses.

## Computational Scaling Characteristics

Independent measure analysis can run in parallel during Stage 1. Stage 4 atom positioning can run in parallel per measure, and Stage 5 spanners can run in parallel per musician. Pipeline stages naturally separate concerns, enabling different parallelisation strategies for each computational phase.

**Engraving Atom Efficiency**: The atom-relative geometry invariant provides optimal caching granularity:
- Adding notes to existing rhythmic positions → atom recalculation + positioning
- Changing note spacing → positioning only (atoms unchanged)
- Adding accidentals → atom recalculation + positioning
- Changing time signatures → positioning only (atoms unchanged)
- Changing system/page layout → positioning only (atoms unchanged) + system-start decorations
- All width/height/spacing style changes → positioning only (atoms unchanged)
- Changing a font, or a setting that changes glyph geometry such as a ledger line's minimum protrusion → atom recalculation + positioning

Memory access patterns prove favourable as each processing unit operates on distinct memory regions during parallel operations, minimising cache conflicts and false sharing between processors.

The 100-millisecond **asynchronous** batching interval amplifies computational efficiency by amortising processing costs across multiple edits, accumulating changes and processing them in optimally-sized batches. Crucially, mutating API calls return immediately without waiting for batch processing.

## Claypoole Integration Architecture

**Claypoole** provides bounded parallelism with explicit resource control for CPU-intensive layout calculations.

**Why Claypoole:** Built-in `pmap` has unpredictable performance (lazy evaluation, uncontrolled threading). Claypoole provides explicit threadpool management with deterministic lifecycle.

**Primitive choice: cp/pmap**
- Preserves input order (required for measure sequences and cross-measure elements)
- Alternatives rejected: `cp/upmap` loses ordering, `cp/pfor`/`cp/future` require manual coordination

**Where the work is not known beforehand: cp/future**
- The search for a part's pages finds out what to do next from what has come in, and must not wait for its slowest piece of work. Its tasks fetch the next piece themselves from one list, whose order is the priority, and results may come in any order ([ADR-0060 §How the Threads Share the Search](0060-Page-Turns-in-Parts.md#how-the-threads-share-the-search)). They run on the same shared pool

### Shared Threadpool

The rendering pipeline uses the shared Claypoole thread pool (see Issue #142), injected via Integrant dependency. One pool serves all parallel workloads — rendering pipeline, event bus subscriber dispatch, fetch coordinator, the frontend's Skija Picture recording, and future consumers. This prevents thread proliferation: separate pools would create 2×cores threads competing for the same hardware.

The frontend's GPU render thread is the one dedicated thread outside it, and not for reasons of load: a GPU context may be used from only one thread at a time, so the thread that owns one cannot be a pool thread ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md) §Frontend Rendering Threading Model).

**Priority via task ordering, not pool separation:** Visible measures are processed first in each batch by ordering the work queue. The 100ms batching interval already provides the priority mechanism — just order correctly within each batch. A separate priority pool would sit idle while the CPU pool is saturated (or vice versa), waste resources, and introduce priority inversion failure modes.

```clojure
;; Renderer receives shared pool via Integrant dependency injection
(defmethod ig/init-key ::renderer [_ {:keys [thread-pool]}]
  {:pool thread-pool   ; Shared Claypoole pool from :ooloi.shared.components/thread-pool
   :metrics (atom {})})

;; No halt-key! pool shutdown — the shared pool component manages its own lifecycle

;; Priority through task ordering within each batch
(let [visible-measures (filter viewport-visible? stale-measures)
      background-measures (remove viewport-visible? stale-measures)]
  (cp/pmap shared-pool format-measure
           (concat visible-measures background-measures)))
```

### Teardown: In-Flight Work Is Waited On by Whoever Started It

The shared pool's `ig/halt-key!` calls `shutdown()`, which returns immediately rather than after the workers finish. A halted pool is therefore not a quiesced pool, and the question of who waits for outstanding work has one answer.

**Where in-flight work must survive teardown, the wait belongs with whoever started it.** A subsystem that dispatches asynchronous work owns the wait for it: a piece window's close waits for that window's own refetches *as part of closing*, because the revocation it performs — which releases the piece on its last subscriber — is what invalidates them. The wait is not a step in front of the close but a step inside it, held by the resource that owns both ends: the window's hold on its piece refuses further fetches from the instant the close begins, then drains those already running, and only then revokes ([ADR-0031](0031-Frontend-Event-Driven-Architecture.md) §The piece hold). That ordering is what lets the wait be bounded without the bound deciding anything.

**A wait the owner performs still has to be joined by whoever would otherwise overtake it.** Those releases run asynchronously, and the quit's save pass deliberately does not join them one by one: the pass is already sequential, so joining per window would serialise every drain behind it for no gain. What must not overtake them is the halt, because component teardown removes the gRPC client well before the pool — so a fetch still running when the halt begins loses the client underneath it and records a failure, which [ADR-0036](0036-Collaborative-Sessions-and-Hybrid-Transport.md) §Shutdown forbids. The quit therefore waits once, after the pass and before the halt, for the condition those closes establish: that no piece is held any longer.

That is not the pool-wide drain this section rejects, and the difference is the whole point. A pool wait knows nothing about what the work needs or whose teardown invalidates it, and cannot see work a timer will submit later. Waiting for *no piece is held* names the exact obligation, names the teardown that would invalidate it, and leaves every owner still doing its own draining. The rule is not that nothing may wait before a halt; it is that a wait must know what it is waiting for.

**The application does not drain the pool before `ig/halt!`, and must not.** That remedy has been tried and is wrong twice over. First, a quit and a test end differently: a test halts abruptly from outside at whatever instant its body finishes, with startup work possibly still in flight and nothing given the chance to conclude, which is why the test harness supplies a pool wait; a quit instead runs its save pass, resolving and closing each piece window in turn, with each subsystem concluding its own work as it goes. Second, a shared-resource wait is weaker than the per-owner waits it would replace: it waits on a pool while knowing nothing about what the work needs or which component's teardown would invalidate it, it cannot see work a *timer* will submit later — a pending animation is not queued work, and no amount of quiescence detects it — and, being a wait on something shared, it invites every subsystem to stop owning its own, which is the condition that produces the problem in the first place.

A cross-cutting drain is not a stricter version of the rule. It is a different and weaker thing wearing the same clothes.

### Cancellation Contract

Only one formatting operation runs at a time. Cancellation uses global operation tracking:

```clojure
;; Global formatting coordination
(defonce ^:private current-formatting-operation (atom nil))

(def ^:dynamic *current-operation* nil)

(defn cancelled? []
  "Check if current parallel task should abort"
  (not= *current-operation* @current-formatting-operation))

(defmacro with-cancellation [& body]
  "Execute body with cancellation checking"
  `(if (cancelled?) ::cancelled (do ~@body)))
```

## Caching and Incremental Processing

Pipeline results are cached until local edits change them. The atom-relative geometry invariant ensures that Stage 1 (the most expensive computation) runs only when measure content, a font or a setting that changes glyph geometry changes - never for layout adjustments.

Invalidation works hierarchically: musical events trigger measure recalculation, which may trigger system recalculation, which may trigger page recalculation.

**These invalidations are the whole notification channel for the music.** A change to the musical content emits no structural event of any kind — its notification *is* the invalidation sequence this pipeline produces, asynchronously and at whatever granularity the recalculation determines. That is one half of a complete division: changes to the things that *contain* the music — which musicians a piece has, what they play, on how many staves, in which layouts, under what names, and the piece's settings — announce themselves immediately and synchronously with the write, as `:piece-structure-changed`, and never reach this pipeline ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §6). Settings are the one input that legitimately travels both ways: a setting like beam thickness or the default music font is part of what the piece *is* and also governs how it is *drawn*, so it announces itself structurally *and* invalidates here.

```mermaid
flowchart TD
    A[Musical Event Change] --> B[Measure Invalidation]
    B --> C{ALL Measures in<br/>System Invalidated?}
    C -->|Yes| D[System Invalidation<br/>Instead of Individual Measures]
    C -->|No| E[Individual Measure Events]
    D --> F{ALL Systems in<br/>Page Invalidated?}
    F -->|Yes| G[Page Invalidation<br/>Instead of Individual Systems]
    F -->|No| H[Individual System Events]
    G --> I[Single Page Event]
    
    E --> J[Client: Individual Measures]
    H --> K[Client: Individual Systems]
    I --> L[Client: Single Page]
    
    style A fill:#ffcdd2,color:#000
    style B fill:#ffe0b2,color:#000
    style D fill:#c8e6c8,color:#000
    style G fill:#bbdefb,color:#000
    style J fill:#e8f5e8,color:#000
    style K fill:#e8f5e8,color:#000
    style L fill:#e8f5e8,color:#000
```

**Stage 1 Caching**: Spatial analysis results persist until any element affecting measure content changes. Measures that remain completely unchanged never require recalculation. Layout changes (system width, page dimensions, spacing styles) do not invalidate Stage 1 results because atom geometry is relative to origin. A font, or a setting that changes glyph geometry such as a ledger line's minimum protrusion, does: it changes the atoms themselves.

**Conditional Processing**: Later pipeline stages process only measures that underwent earlier stage recalculation. Unchanged measures retain their cached results unless positioning changes affect their coordinates.

**Cache Granularity**: Invalidation operates at measure-level precision, ensuring that unrelated changes don't trigger unnecessary recalculations across the composition.

### Staleness: The State That Drives Incremental Formatting

Everything above describes what the pipeline recomputes and what it tells clients. This section
specifies the state that decides it: **which derived artefacts no longer reflect the inputs they were
computed from**. A stale mark is that record, and nothing else — it names work owed, at a place, of a
kind.

#### The measure is the finest unit of staleness

Nothing below a measure is ever marked. A voice, an item, a single notehead — an edit to any of them
marks the measure that contains it, and the mark says nothing about which of its contents moved.

This is a floor on precision, chosen rather than conceded. Marks exist to be **consolidated**: a set
of them collapses into the container that covers it, and that collapsing is a prefix operation on
compact VPD keys (see below). A key space whose leaves are measures makes every mark a candidate for
that collapsing on the same terms. Admitting finer keys would buy precision the formatter cannot use —
recomputation happens per measure, since a measure's spacing and beaming are settled as a whole — while
making consolidation start from a level it must first climb out of.

The consequence worth stating for anyone recording marks: **a musical VPD must be truncated to its
measure before it can mark anything.** `[:m 0 1 0 47 2]`, a voice, marks measure 47 of that stave and
carries no more.

#### Staleness lives in the piece

Marks are held in a **single top-level slot on the Piece**, not beside it and not on the individual
visual records.

**In the piece rather than beside it**, which is the opposite of where the dirty flag lives
([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §5), and the difference is principled
rather than incidental. The dirty flag describes the piece's relationship to a **file** — it is
session state, it must not survive a reload, and a save clears it. A stale mark describes the piece's
own derived content relative to its own semantics; it **must** survive a save and reload, because the
layout hierarchy does, and reopening a score with three measures outstanding must resume that work
rather than reformat the opera. Persistence is the discriminator: the flag must not persist, the
marks must.

The same difference makes marks correct to capture in undo snapshots, where the dirty flag is
deliberately excluded. See §Undo and redo below.

**In one slot rather than on each record.** The first reason is the one the regime is built on:

1. **It is what makes hierarchical consolidation practical.** The invalidation rule above collapses a
   set of marks into the container that covers them — all measures in a system become one system
   invalidation, all systems in a page become one page invalidation. Over a sparse map of compact VPDs
   that collapsing is a **prefix operation on the keys**, because a compact VPD's prefix *is* its
   container: `[:l 0 2 1 0 47]` is a measure-view whose staff-view is `[:l 0 2 1 0]`, whose system is
   `[:l 0 2 1]`, whose page is `[:l 0 2]`, whose layout is `[:l 0]`. Grouping the marks by prefix
   yields the candidate containers directly, and comparing a group's size against that container's own
   child count decides whether to collapse. No traversal of the hierarchy is involved at any point.
   With per-record slots the same question can only be answered by walking the tree and inspecting
   every child, stale or not.
2. **The visual records are the download payload.** `MeasureView`, `StaffView`, `SystemView` and
   `PageView` are what a client fetches ([ADR-0022](0022-Lazy-Frontend-Backend-Architecture.md));
   staleness is backend bookkeeping and is meaningless to a client, which keeps its own cache state.
   A slot on the record would put it on the wire.
3. **Write cost.** Marking a `MeasureView` rebuilds the path root → layout → page-view → system-view
   → staff-view → measure-view. Five hundred stale measures is five hundred path rebuilds; one
   top-level slot is one, however many marks it carries.

The map is therefore not an optimisation of per-record slots but a different structure chosen for what
it makes cheap: **the consolidation is the point, and the keys are indexed the way the consolidation
asks its question.**

#### The structure

A **sparse map from compact VPD to kind**. Absent means clean — there are no tombstones, and a clean
score carries an empty map.

The key is the **compact VPD form** ([ADR-0008](0008-VPDs.md)), which is Ooloi's default and its wire
form: `[:m 0 1 0 3]`, `[:l 0 2 1]` — never the navigator form. Two properties of that choice are
load-bearing rather than cosmetic:

- **The level is implicit in the key's length**, so the structure needs no level field and none can
  disagree with its own path. `[:l 0]` is a layout, `[:l 0 2]` a page, `[:l 0 2 1]` a system,
  `[:l 0 2 1 0]` a staff-view, `[:l 0 2 1 0 47]` a measure-view — exactly the five levels ADR-0022
  enumerates, at lengths one to five. Musically, `[:m 0 1 0]` is a stave and `[:m 0 1 0 3]` a measure.
- **The head carries the coordinate system.** `:m` marks a musical origin, `:l` a visual one, and both
  occur: a content edit arises musically, a page-height change visually. One map holds both with no
  wrapper and no tagging scheme.

**The two coordinate systems meet at consolidation, and only there.** Collapsing is a visual-hierarchy
operation — the levels a client is invalidated at are layout, page, system, stave and measure
([ADR-0022](0022-Lazy-Frontend-Backend-Architecture.md)) — so a `:l` mark consolidates by prefix
directly, while a `:m` mark is first resolved to the visual elements it affects and consolidated
after. That resolution is the pipeline's ordinary musical-to-visual mapping and costs it nothing extra.

Marking musically where the change is musical is deliberate, for two reasons. One measure edited is
stale **in every layout that presents that musician**, and a single `:m` mark covers all of them, where
`:l` marks would need one per layout kept in step. And a musical address is stable under exactly the
changes that are frequent: a system redistribution or a page rebreak renumbers no measure, whereas
every `:l` key downstream of a break shifts. Neither form is immune to insertion — a compact VPD is
positional in both spaces — but the musical space moves far less often.

**The kind is required, and a bare set of locations would defeat this pipeline's central efficiency
property.** The change table under §Atom-Relative Geometry Invariant distinguishes changes that need
Stage 1 — the expensive one — from changes for which Stage 1's results remain valid and only
repositioning is owed. A mark that records *where* but not *why* cannot express that difference, so
the pipeline would have to re-run Stage 1 conservatively on every mark, and the atom-relative geometry
invariant would buy nothing.

#### The stage a change starts from

**A mark's kind is the stage the change starts from**, 1 to 6: the first stage that reads what changed.
Every stage after it follows, and none before it runs. A setting declares its stage
([ADR-0016](0016-Settings.md#settings-backed-attribute-functions)), and a piece setting marks the whole
piece, `[]`. An edit has the stage of what it changes: 1 for a measure's notes, 2 for a barline or a
drag of a barline or a column, 3 for a lock or an inset, 5 for the margin the instrument names begin
at, 6 for the page height.

The stretch weights are the one result of Stage 2 that only Stage 4 reads
([ADR-0055](0055-Horizontal-Spacing.md#the-stretch-weight)). A setting read only for them therefore
starts at Stage 4, and every pass that reaches Stage 4 computes them afresh first.

**Marking joins; it never overwrites.** A measure marked for a style change and then edited must end
up needing Stage 1, not repositioning. Where a place already has a mark, `mark-stale!` keeps the
earlier of the two stages, whose work covers the later one's. A set of VPDs cannot express this; a map
can, in one line.

The structure is a map rather than a set for that reason and one more: should a mark need to carry
anything further, it has somewhere to go without a change of shape.

**A partial run gives what a full run gives.** After any change, a run from its stage leaves exactly
what a run of the whole piece from Stage 1 would leave, and no earlier stage has run. Both are tested,
for every setting and every kind of edit.

#### Marks are set at the origin; the pipeline derives the rest

A change marks **only where it occurred**. The upward propagation described above — a measure
triggering its system, a system triggering its page — is the pipeline's own knowledge of which stages
depend on which, and is derived at formatting time rather than written into the structure by whoever
made the change. A gesture that edits one measure of a twenty-instrument stack writes one mark; the
consequences, which may run to hundreds of altered elements across several pages, are computed and
never recorded.

This is what keeps the marking side trivial and the knowledge in one place. It also means the
structure stays small in exactly the case where the fan-out is largest.

#### Formatting is a fixpoint

**A pass over a stale element must leave neither it nor anything else stale.**

This is an invariant, not an aspiration, and the reason is a loop. A pipeline write dirties the piece
(below), autosave clears the flag, and the pipeline runs again on whatever remains stale. The cycle
terminates only because a pass converges: edit → dirty → autosave → clean → format → dirty → autosave
→ clean → nothing left stale → quiet. If any pass ever left a mark behind as a side effect of
formatting, autosave and the pipeline would drive each other indefinitely, each performing legitimate
work, with no error anywhere to show why.

#### A stale mark names work; it never licenses discarding an adjustment

Paintlists are the pipeline's output **as adjusted by the human**. A user may nudge an accidental,
reshape a slur, or convert a glyph to editable bezier paths and distort it; those edits are stored as
user data and the paintlist is recomputed to include them
([ADR-0031](0031-Frontend-Event-Driven-Architecture.md) §Key Architectural Properties). A paintlist is
therefore derived from **three** inputs — musical semantics, layout parameters, and stored user
adjustment — and only the first two are recomputable from the piece's music.

So recomputing a stale element **consumes the stored adjustments as inputs**. A stale mark says *this
must be recomputed*; it must never be read as *this may be regenerated from scratch*. Reformatting a
stale measure from semantics alone would silently erase an engraver's afternoon, and it is the single
most costly mistake available in this area — costly because nothing fails, no test notices, and the
work is simply gone.

One adjustment has an end of its own. A name or number typed in the left margin belongs to a system,
and goes when casting off gives that system another first measure
([ADR-0059 §Names](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#names)). Being stale is
never what ends it: drawn again with the same first measure, the system keeps it.

Users spend hours on these adjustments. That, and not merely the cost of reformatting Götterdämmerung,
is why the layout hierarchy is persisted rather than recomputed on open.

#### The pipeline's write dirties the piece

A formatting pass mutates the piece, so by [ADR-0052](0052-Change-Detection-and-Event-Generation.md)
§5's rule as written — any change whose resulting value is not identical to the prior one — it marks
the piece dirty. This is the rule applying, not an addition to it: §5 says *change*, never *user
change*.

The one existing exemption does not extend here. The hash-consing daemon
([ADR-0029](0029-Global-Hash-Consing.md)) writes without dirtying because its substitutions are `=` to
the values they replace, so nothing about the saved file changes. A formatting pass writes materially
new content that belongs on disk. It earns no exemption, and arranging it to write outside the funnel
in order to avoid the flag would be evading the rule rather than following it.

Two consequences follow, both correct:

- **A piece saved with outstanding marks becomes dirty again after formatting**, without the user
  touching anything. That is honest: the file's layout is genuinely out of date with respect to memory,
  and the freshly computed layout is worth saving.
- **A piece opened with outstanding marks formats itself, dirties itself, and invalidates its
  clients** — automatically, with no gesture involved. Finding and clearing outstanding staleness is
  the pipeline's own job. A part that no client has open can wait: it keeps its marks until it is
  opened, or until nothing else is waiting
  ([ADR-0060 §When a Part Is Laid Out](0060-Page-Turns-in-Parts.md#when-a-part-is-laid-out)).

#### Undo and redo

Because marks live in the piece, **every undo snapshot carries its own staleness state**, and a
restore is therefore self-consistent with no further action:

- the *before* value holds pre-edit semantics, pre-edit paintlists and no mark for that edit;
- the *after* value holds post-edit semantics, not-yet-recomputed paintlists, and the mark recording
  precisely that recomputation is owed.

Restoring either one restores a state that describes its own outstanding work. A restore therefore
does **not** mark anything stale, does not record which VPDs a gesture touched, and above all does not
diff before against after — [ADR-0052](0052-Change-Detection-and-Event-Generation.md) §1 prohibits any
downstream layer from re-deriving what changed by diffing state, and this regime needs no exception to
it. See [ADR-0015](0015-Undo-and-Redo.md) §"A restore announces; it does not detect".

#### What staleness is not

Three conditions in Ooloi describe something being out of date, and only one of them is this:

| Condition | Subject | Where it lives | Survives a reload |
|---|---|---|---|
| **Stale** (this section) | a derived artefact vs the inputs it was computed from | in the piece | yes |
| **Dirty** ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §5) | the piece vs the file it was last saved to | the Piece Manager, never the piece | no |
| **A frontend cache entry** ([ADR-0022](0022-Lazy-Frontend-Backend-Architecture.md)) | a client's copy vs the backend's | that client | no |

The third is the same condition as the first seen from the other side of the wire, and is also called
stale; but it is the client's own bookkeeping, arrived at from an invalidation event. Marks are never
sent to a client, and are not part of a paintlist payload.

### Client-Server Event Coordination

#### Batched Reformatting
The backend accumulates formatting requests and processes them at regular intervals, providing perceived real-time response whilst avoiding computational waste on rapid input sequences. The batching interval (e.g., 100ms) is a tunable policy parameter, not an architectural invariant.

#### Hierarchical Invalidation Events
Clients receive optimised invalidation notifications that respect the visual hierarchy. Deduplication logic eliminates redundant updates - if an entire page requires recalculation, individual measure invalidations within that page are automatically eliminated.

#### Lazy Visual Realisation
Clients implement demand-driven rendering data fetching. Open layouts immediately request updated rendering instructions, whilst closed layouts mark invalidated elements for cleanup and fetch data only when subsequently opened. This is [ADR-0022 §The Invalidation Invariant](0022-Lazy-Frontend-Backend-Architecture.md#the-invalidation-invariant) applied to paintlists; the invariant is stated there once and governs every backend-connected frontend cache, this one included.

**Collaborative Data Sharing**: Multiple clients requesting identical updated data receive shared computation results without triggering redundant backend processing, as all clients typically fetch identical MeasureView paintlists.

## Rationale

### Positive Aspects

1. **Scalability Architecture**: The six-stage pipeline addresses computational scalability challenges in notation software through structured parallel processing and efficient resource utilization.

2. **Parallel Processing**: Fan-out/fan-in architecture enables near-linear performance scaling with available CPU cores through independent measure processing and coordinated integration points.

3. **Unified Plugin System**: All notation formatting operates through the same plugin interface, eliminating architectural distinctions between basic and extended notation elements.

4. **Complex Score Handling**: The dependency boundaries and connecting element architecture manage the computational complexity of dense orchestral notation through proper stage separation.

5. **Multi-Core Utilization**: The architecture leverages modern multi-core hardware through parallelizable stages and efficient coordination mechanisms.

6. **Incremental Processing**: Comprehensive caching with hierarchical invalidation provides performance improvements for typical editing scenarios while maintaining scalability for complex scores.

7. **Transparent Distribution**: Type fidelity across gRPC boundaries eliminates serialization impedance, enabling plugins and musical logic to operate identically in local or distributed modes.

8. **Efficient Spatial Computation**: The atom-relative geometry invariant ensures Stage 1 runs only for changes of content, of fonts, or of settings that change glyph geometry. Layout adjustments (system breaking, page breaking, spacing changes) never trigger atom recomputation - only repositioning.

9. **Layout-Independent Atoms**: Atoms are self-contained geometric units. All internal coordinates are relative to origin, enabling translation without recomputation.

10. **Closed Semantic Model**: Rendering cannot affect musical semantics. Complete information enables optimal distribution without feedback loops or heuristics.

11. **Optimal Distribution for the Stated Cost Function**: Stage 3 has complete knowledge (every stack's interior and every barline's records, known before breaking) enabling, in one pass, system breaking that is globally optimal for its cost function ([ADR-0037](0037-Measure-Distribution-Optimization.md)), given those inputs; Stage 6 has complete system heights for a score's page breaking, whose cost function is not yet specified. In a part, systems, pages and page turns are chosen together, optimally for their cost function ([ADR-0060](0060-Page-Turns-in-Parts.md)).

## Trade-offs

This architecture breaks the circular dependencies that collapse traditional notation software (spanners ↔ spacing ↔ system breaking ↔ measure widths) by establishing strict dependency order. The trade-offs are inherent to that solution:

**Complexity concentration in Stages 3 and 6**: Global decisions (system breaking in Stage 3, page breaking in Stage 6) are made by dynamic programming — Knuth-Plass in Stage 3 ([ADR-0037](0037-Measure-Distribution-Optimization.md)), and in Stage 6 a dynamic programme over a score's systems, whose cost function is not yet specified. In a part the two are one search. This is intentional but requires sophisticated algorithms.

**Strict dependency ordering**: Spanners cannot influence spacing. System breaking cannot feed back to atom formation. This constraint is the architecture's strength, but it means certain edge cases must be resolved within stage boundaries rather than through iteration.

**System and page breaking are optimised separately in a score**: Stage 3 chooses system breaks and Stage 6 chooses page breaks; the two are not optimised jointly. The number of systems is therefore chosen without the pages in view. Stage 6 can only choose which of the system boundaries Stage 3 produced become page boundaries: it cannot move a system break, for instance to fill a page better. Optimising both together requires the heights of systems that are not used in the end. In a part, whose systems have one stave, that is what is done, and the pages end where the player can turn ([ADR-0060](0060-Page-Turns-in-Parts.md)). A system's width is its place's ([ADR-0037 §Variable System Widths](0037-Measure-Distribution-Optimization.md#variable-system-widths)), and its place depends on where the pages break, so Stage 3 knows places only as far as the first page holds its systems; how places beyond reach Stage 3 is not yet specified ([ADR-0037 §Joint System and Page Breaking](0037-Measure-Distribution-Optimization.md#joint-system-and-page-breaking)).

**Record accounting**: every barline carries a start and an end record beside its mid-system one, Stage 1 supplying the geometry and Stage 2 the records, used only where a system starts or ends there ([ADR-0058](0058-Variants-at-a-Break.md)). The preamble table keeps this small, one entry per combination of clefs and keys, but it is computation that may not be used.

**Cancellation semantics required**: Responsive editing under long-running calculations demands cooperative cancellation throughout the pipeline. This is additional coordination surface that must remain disciplined.

**Plugin surface area**: All formatting logic must implement atom and spanner hooks. This architectural uniformity is powerful but mandatory—there is no privileged code path for "simple" elements.

**Increased invalidation surface**: Hierarchical caching requires precise invalidation logic across stage boundaries. The benefit is incremental performance; the cost is architectural discipline.

These are not accidental costs. They are the necessary consequences of solving the fundamental problem: deterministic, parallelizable notation layout without circular dependencies.

## Alternatives Considered

### Alternative 1: Hardcoded Core Notation Elements
**Approach**: Implement fundamental notation formatting (chord layouts, articulation placement, beam positioning) directly in core system with plugin architecture only for extensions.
**Rejection Reasons**:
- Creates artificial architectural distinction between fundamental and extended formatting logic
- Prevents unified optimization and caching strategies across all notation elements
- Violates architectural uniformity principle where all formatting logic follows identical patterns
- Complicates maintenance by requiring separate code paths for equivalent functionality
- Limits ability to customize or replace fundamental formatting behaviors when needed

### Alternative 2: Second-Pass Modification for System-Start Elements
**Approach**: Run accidental algorithm once, then add a second pass after Stage 3 system breaking to insert semantic accidentals at system breaks.
**Rejection Reasons**:
- Introduces feedback from layout to semantic decisions
- Violates closed semantic model principle
- Creates potential for non-deterministic results
- Would require "squashing" existing content to fit additional accidentals
- Heuristic-driven rather than optimal

### Alternative 3: Dual Computation (Two Complete Measure Layouts)
**Approach**: Compute each measure twice - once for mid-system positioning, once for system-start positioning.
**Rejection Reasons**:
- Doubles Stage 1 computation for every measure
- Wasteful when only the material between a barline and the first column after it differs between scenarios
- The barline records capture exactly the difference needed without full recomputation: the leading gap's system-start form is that difference, for one gap, from geometry computed once ([ADR-0058](0058-Variants-at-a-Break.md#the-approach-to-the-music-is-a-spring))
- Memory overhead from storing two complete layouts per measure

### Alternative 4: Post-Hoc Spacing Adjustment
**Approach**: After discovering system breaks, compress existing spacing to accommodate courtesy accidentals.
**Rejection Reasons**:
- Would work in 99% of cases but breaks the guarantee that Stage 3's breaks are optimal for its cost function
- Introduces feedback loop: adjustment might change system breaks
- Requires iteration or "good enough" heuristics
- Non-deterministic results possible
- The barline records achieve the same visual result with complete information upfront ([ADR-0058](0058-Variants-at-a-Break.md))

## References

### Related ADRs
- [ADR-0000: Clojure](0000-Clojure.md) - Language providing parallel processing capabilities essential for pipeline stages
- [ADR-0001: Frontend-Backend Separation](0001-Frontend-Backend-Separation.md) - Architectural foundation enabling clean separation with transparent distribution
- [ADR-0002: gRPC Communication](0002-gRPC.md) - Communication protocol supporting efficient invalidation event transmission with type fidelity
- [ADR-0003: Plugins](0003-Plugins.md) - Plugin architecture foundation extended by mandatory two-stage compliance
- [ADR-0004: STM for Concurrency](0004-STM-for-concurrency.md) - Concurrency model supporting coordinated multi-stage updates
- [ADR-0005: JavaFX and Skija](0005-JavaFX-and-Skija.md) - Client rendering technology consuming generated rendering instructions
- [ADR-0006: SMuFL](0006-SMuFL.md) - Standardised music font providing glyph metadata for spatial calculations
- [ADR-0008: VPDs](0008-VPDs.md) - Vector Path Descriptors enabling hierarchical element addressing in invalidation events
- [ADR-0022: Lazy Frontend-Backend Architecture](0022-Lazy-Frontend-Backend-Architecture.md) - Event-driven client synchronization patterns underlying the rendering pipeline
- [ADR-0031: Frontend Event-Driven Architecture](0031-Frontend-Event-Driven-Architecture.md) - Frontend event routing consuming paintlists generated by this rendering pipeline
- [ADR-0035: Remembered Alterations](0035-Remembered-Alterations.md) - Accidental decision algorithm; semantic model that is closed before rendering
- [ADR-0038: Backend-Authoritative Rendering and Terminal Frontend Execution](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md) - GPU-accelerated terminal frontend execution of paintlists produced by this rendering pipeline
- [ADR-0037: Measure Distribution Optimization](0037-Measure-Distribution-Optimization.md) - Stage 3 algorithm, reading every barline's records from Stage 2 for system breaking
- [ADR-0060: Page Turns in Parts](0060-Page-Turns-in-Parts.md) - How a part's systems, pages and page turns are chosen in one search, in place of Stages 3 and 6
- [ADR-0055: Horizontal Spacing](0055-Horizontal-Spacing.md) - How Stages 1 and 2 produce the springs Stage 3 fits: atoms and contours, the raster, ideal and blocking widths, constraints spanning several columns, and variants at a break
- [ADR-0056: Glyph Geometry from Outlines](0056-Glyph-Geometry-from-Outlines.md) - Glyph profiles from the fonts’ outlines: Stage 1 builds contours from the left and right profiles, and Stage 5 reads the top and bottom
- [ADR-0058: Variants at a Break](0058-Variants-at-a-Break.md) - What differs where a system starts or ends: every barline's three records, produced in Stages 1 and 2 and read in Stage 3; the preamble table
- [ADR-0059: Instruments: Names, Brackets, Braces, and Barlines](0059-Instruments-Names-Brackets-Braces-and-Barlines.md) - The instrument names, brackets and braces Stage 5 draws in the left margin, and the barline joins Stage 2 reads
- [ADR-0052: Change Detection and Event Generation](0052-Change-Detection-and-Event-Generation.md) - The other half of the notification division: changes to the containers of the music announce themselves structurally and never reach this pipeline, while musical changes notify solely through the invalidations it produces

### Technical Dependencies
- **Claypoole**: Threadpool-based parallel processing library providing controlled CPU-intensive task execution, consumed via shared thread pool Integrant component (`ooloi.shared.components.thread-pool`)
- **Clojure STM**: Transaction system coordinating multi-stage updates
- **gRPC Streaming**: Bi-directional communication for real-time invalidation events
- **SMuFL Font Metadata and Font Outlines**: glyph names, anchors and engraving defaults from the metadata; glyph geometry from the profiles computed from the fonts’ outlines at registration ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md))
- **JavaFX-composited raster tiles**: Client rendering surface — Skija rasterises the score into fixed-size tiles on the GPU, and JavaFX composites them as ordinary nodes ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md))
- **Skija Graphics**: High-performance graphics rendering for complex musical elements

### Performance Characteristics
- **Batching Interval**: 100ms asynchronous processing provides optimal balance between responsiveness and computational efficiency
- **API Responsiveness**: 36μs roundtrip measured on 2018 MacBook Pro proves gRPC separation adds negligible latency
- **Memory Efficiency**: Lazy rendering data generation reduces memory footprint for large scores
- **Parallel Scaling**: Linear performance improvement with available CPU cores during formatting stages
- **Engraving Atom Efficiency**: Atom-relative geometry ensures Stage 1 recomputation only for changes of content, fonts or glyph geometry, never for layout changes

## Notes

This architectural decision establishes Ooloi's rendering pipeline as a scalable system capable of handling professional-scale musical compositions through unified plugin-based formatting for all notation elements.

The mandatory plugin compliance ensures that fundamental notation formatting (chords, articulations, beams) and custom extensions operate through identical architectural patterns, providing a foundation for comprehensive musical expression without artificial distinctions between "core" and "extended" functionality.

The six-stage approach recognises that atom formation with extent calculation, vertical reconciliation, system breaking, atom positioning, connecting element generation, and page breaking represent distinct computational problems that benefit from separation and targeted optimisation, with all formatting logic implemented through canonical and custom plugins as first-class citizens.

The atom-relative geometry invariant ensures that the expensive Stage 1 computation runs only when musical content, a font or a setting that changes glyph geometry changes. Layout adjustments - however dramatic - require only repositioning of pre-computed atoms, enabling responsive editing even during extensive reformatting operations.

The barline records ([ADR-0058](0058-Variants-at-a-Break.md)) ensure that everything a system start or end needs, the clefs and key signatures that start a system, the courtesy accidentals and tie continuations after them, and the cautionaries that end one, is accommodated with complete information, enabling distribution that is optimal for the stated cost function without feedback loops, heuristics, or iteration. The semantic model remains closed after ADR-0035; Stage 5 adds only graphical decorations that do not affect musical meaning.