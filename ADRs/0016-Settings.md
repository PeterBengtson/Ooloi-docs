# ADR-0016: Settings

## Status

Implemented

## Table of Contents

- [Context](#context)
  - [Current Architecture Analysis](#current-architecture-analysis)
  - [Architectural Constraints from Previous ADRs](#architectural-constraints-from-previous-adrs)
  - [Configuration Requirements](#configuration-requirements)
  - [Current Architecture Foundation](#current-architecture-foundation)
  - [The Uniform API Requirement](#the-uniform-api-requirement)
- [Decision](#decision)
  - [Core Architecture Principles](#core-architecture-principles)
  - [Implementation Strategy](#implementation-strategy)
  - [Storage Efficiency](#storage-efficiency)
  - [API Consistency](#api-consistency)
  - [Default Value Management](#default-value-management)
  - [House Styles](#house-styles)
- [Rationale](#rationale)
  - [Alignment with Existing Architecture](#alignment-with-existing-architecture)
  - [Uniform Interface Achievement](#uniform-interface-achievement)
  - [Data Integrity](#data-integrity)
  - [Storage Optimization](#storage-optimization)
  - [Development Experience](#development-experience)
- [Implementation](#implementation)
- [Consequences](#consequences)
  - [Positive](#positive)
  - [Negative](#negative)
  - [Mitigations](#mitigations)
- [Alternatives Considered](#alternatives-considered)
  - [Alternative 1: Dedicated Slots for All Configuration](#alternative-1-dedicated-slots-for-all-configuration)
  - [Alternative 2: Global Configuration Registry](#alternative-2-global-configuration-registry)
  - [Alternative 3: Trait-Based Configuration Only](#alternative-3-trait-based-configuration-only)
  - [Alternative 4: Two-Tier Attribute System](#alternative-4-two-tier-attribute-system)
  - [Alternative 5: Separate Validation Layer](#alternative-5-separate-validation-layer)
  - [Alternative 6: Runtime Spec Validation](#alternative-6-runtime-spec-validation)
- [The Piece Settings](#the-piece-settings)
  - [Fonts](#fonts)
  - [Spacing](#spacing)
  - [System layout](#system-layout)
  - [Clearances](#clearances)
  - [Staves](#staves)
  - [Ledger lines](#ledger-lines)
  - [Barlines](#barlines)
  - [Brackets and braces](#brackets-and-braces)
  - [Instrument names](#instrument-names)
  - [Clefs](#clefs)
  - [Key signatures](#key-signatures)
  - [Time signatures](#time-signatures)
  - [Noteheads](#noteheads)
  - [Accidentals](#accidentals)
  - [Arpeggios](#arpeggios)
  - [Stems](#stems)
  - [Beams](#beams)
  - [Rests](#rests)
  - [Tuplets](#tuplets)
  - [Ties](#ties)
  - [Editorial system breaks](#editorial-system-breaks)
  - [Numbering](#numbering)
  - [Playback](#playback)
  - [Advanced](#advanced)
- [References](#references)
  - [Related ADRs](#related-adrs)
  - [Technical Dependencies](#technical-dependencies)
  - [Code References](#code-references)
- [Notes](#notes)

## Context

Ooloi's musical notation system requires extensive configuration capabilities for visual rendering, layout preferences, and performance characteristics. The system needs a systematic approach for managing these configuration attributes across the hierarchical structure of musical entities.

### Current Architecture Analysis

**Musical Entity Hierarchy**: Piece → Musicians → Instruments → Staves → Measures → Voices → Items
**Visual Entity Hierarchy**: Layouts → PageViews → SystemViews → StaffViews → MeasureViews

Each entity type currently uses defrecord slots that fall into two categories:
1. **Machinery Slots**: Essential for engine operation (vectors, IDs, musical structure, core data)
2. **Configuration Attributes**: Display properties, preferences, and rendering parameters

### Architectural Constraints from Previous ADRs

**ADR-0015: No Backend Application Settings**
- Backend does NOT implement application settings component
- Server deployment configuration via environment variables/config files
- User preferences stored and managed entirely by frontend clients
- "Piece-specific settings" explicitly identified as part of piece data, not separate settings

**ADR-0001: Frontend-Backend Separation**
- Backend handles authoritative piece data using STM
- Frontend manages local UI state and preferences
- Clear boundary maintained between musical content and application preferences

### Configuration Requirements

The system needs to support configuration attributes across the entity hierarchy:
- Some attributes are currently direct defrecord slots (`:name`, `:clefs`, `:num-lines`)
- Others use specialized storage (ChangeSets for time signatures)
- Future needs require a systematic approach for adding new configuration attributes
- Storage efficiency requires a mechanism for default values and optimization
- **Configuration Integrity**: Invalid settings values must be prevented at write time

Future configuration needs include:
- **Visual rendering**: beam thickness, stave spacing, note head sizes, line weights
- **Layout preferences**: margins, system breaks, page settings
- **Performance attributes**: invisible items, playback velocities, swing ratios
- **User customizations**: custom symbols, color schemes, accessibility options

### Current Architecture Foundation

**Metadata-Based Method Categorization**:
The backend uses a clean metadata-driven architecture for method dispatch:

- **Direct metadata queries**: All VPD macros use `methods-with-category` for real-time filtering by `:vpd-category` metadata
- **Pure functional approach**: On-demand filtering with `(-> @method-var meta :vpd-category)` queries
- **Category system**: `:getters`, `:objectless-get`, `:set-item`, `:set-seq`, `:set-attribute`, `:change-set-item-set`, `:change-set-seq`, `:change-set-item-remove`, `:settings-get`, `:settings-set`. `:objectless-get` serves scoped reads such as `has-music?`, which receive the whole piece and the raw VPD rather than the addressed item, and `:set-item` fans out by name prefix into adders, setters, removers, movers, reorderers and copiers.

**VPD Dispatch Architecture**:
Each category maps directly to a VPD macro through metadata filtering:

```clojure
(let [getters (methods-with-category :getters)]
(let [setters (methods-with-category :change-set-seq)]
(let [removers (methods-with-category :change-set-item-remove)]
(let [settings-getters (methods-with-category :settings-get)]
(let [settings-setters (methods-with-category :settings-set)]
```

This architecture provides the foundation for Universal Entity Settings through two additional metadata categories (`:settings-get`, `:settings-set`) with complete VPD dispatch support.

### The Uniform API Requirement

The codebase architecture principles establish that uniform interfaces are paramount and hybrid approaches where some functions are in namespace X, others in namespace Y based on implementation details are unacceptable. Any configuration solution must provide consistent API patterns regardless of underlying storage mechanisms.

## Decision

We will implement a **Universal Entity Settings Architecture** that provides configuration capabilities for any entity in Ooloi's musical and visual hierarchies while maintaining storage efficiency, API consistency, and data integrity through validation.

The settings a piece has, each with its legal values, its default and the stage of the pipeline that reads it, are listed in [The Piece Settings](#the-piece-settings).

### Core Architecture Principles

1. **Universal Applicability**: Any entity (Piece, Musician, Staff, Pitch, Layout, etc.) can have configuration settings
2. **Lazy Storage**: `:settings` maps created only when non-default values are set
3. **Unified API**: Consistent `get-<setting>`/`set-<setting>` functions regardless of storage mechanism
4. **Default Value System**: Systematic default value management with automatic cleanup
5. **VPD Integration**: Full Vector Path Descriptor support with transaction semantics
6. **Data Integrity**: Built-in validation prevents invalid settings values at write time

### Implementation Strategy

#### Settings-Backed Attribute Functions

The `defsetting` macro (`ops/access.clj`, alongside `defattribute`) generates functions that look identical to existing attribute functions but use map-based storage with optional validation:

```clojure
;; Existing direct slot attribute — dispatches on the RECORD
(defattribute Staff :name)          ; Direct field access
;; → get-name, set-name

;; Settings-backed attribute — dispatches on the HIERARCHY KEYWORD
(defsetting ::h/Staff :beam-thickness
  {:category :beams
   :default  0.5})                  ; Map-based with default
;; → get-beam-thickness, set-beam-thickness

;; Enumerated values, each with the translation key of its label
(defsetting ::h/Piece :keyless-accidentals
  {:category :accidentals
   :choices  {:standard            :piece-setting.accidentals.keyless-accidentals.standard
              :all-except-repeated :piece-setting.accidentals.keyless-accidentals.all-except-repeated
              :all                 :piece-setting.accidentals.keyless-accidentals.all}
   :default  :standard})

;; Predicate validation
(defsetting ::h/Piece :max-lookahead-measures
  {:category  :advanced
   :default   50
   :validator pos-int?})

;; Predicate validation, with the control a settings window shows
(defsetting ::h/Piece :french-ties?
  {:category  :accidentals
   :control   :checkbox
   :default   false
   :validator boolean?})
```

**Note the asymmetry in the first argument, because it is easy to get wrong and fails loudly.**
`defattribute` takes the **record** (`Staff`); `defsetting` takes the **hierarchy keyword**
(`::h/Staff`) and *throws* on anything else — it requires a keyword in the
`ooloi.shared.hierarchy` namespace. The difference is not cosmetic: a hierarchy keyword is what
lets a setting be declared against a **trait** as well as a concrete type, so
`(defsetting ::h/Structural :beam-thickness {:category :beams :default 0.5})` would install the
accessors on Piece, Musician, Instrument, Staff and Layout from one declaration. A record name cannot
express that.

**Everything else about the setting is declared in one map**, written out where the setting is
declared, since the macro reads it when it is expanded:

- **`:category`** is the group a settings window shows the setting under, and is mandatory (below).
- **`:default`** is the value the setting has until the entity is given another.
- **`:choices`**, for a setting whose values can be listed, pairs each legal value with the translation
  key of its label. The values are the validator as well, so they are stated once, and a `:validator`
  beside them is not consulted.
- **`:control`**, where the values cannot be listed, says which control a settings window is to show:
  `:text`, `:checkbox`, `:number` or `:path`. How a window chooses the control is specified in
  [ADR-0043](0043-Frontend-Settings.md#settings-window).
- **`:validator`** is a set or a predicate ([Validation Architecture](#validation-architecture)).

It is one map and not a row of further arguments because a Clojure map is itself callable as a
predicate. In a position where a validator may stand, a map of options would be read as the validator,
silently, and the mistake would show at the first write and not at the declaration.

**Category**: every setting declares the category it belongs to, and declaring it is **mandatory** —
`defsetting` throws if it is missing, so a setting cannot come into existence without a place to
appear. The category is what a settings window groups by, one tab per category, and it is declared
rather than inferred because a setting's public interface is generated from its *name*:
`:keyless-accidentals` becomes the `get-keyless-accidentals` and `set-keyless-accidentals` that
clients call. Carrying the grouping in the name instead would corrupt both, giving names that no
longer read as a complete thought where they are called, and groups that depend on a spelling
convention holding. The category is therefore separate data, recorded in the defaults registry
beside the default and the validator.

Requiring it rather than allowing it to default is deliberate. An optional category admits settings
that belong nowhere, and a window must then invent a home for them — a residual tab that accretes
whatever nobody troubled to classify, which is precisely the outcome grouping exists to prevent.
Asking the question at the point of declaration is the cheaper discipline: whoever adds a setting
knows where it belongs, and no window has to guess.

**Within a tab, settings appear in declaration order** — the order in which the `defsetting` forms
are read, neither alphabetical nor incidental — so the author of a group controls how it reads. The
defaults registry must therefore preserve that order.

**A setting that changes what is drawn declares its stage**: the first stage of the pipeline that
reads it. A change to the setting starts the recomputation there, and no earlier stage runs
([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md#the-stage-a-change-starts-from)). The stage is recorded in the
defaults registry beside the category. What the setting can move follows from its stage and is not
declared as well: notes and line breaks from Stage 1, 2 or 3, notes within a system from Stage 4,
neither from Stage 5 ([ADR-0055](0055-Horizontal-Spacing.md#spacing-settings)). A settings window shows
it beside the setting
([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md#spacing-settings-show-what-they-can-move)).
Like the category, the stage is declared rather than inferred: nothing in a setting's value or its name
reveals which stage reads it.

#### Validation Architecture

The validation system provides declarative constraints alongside setting definitions:

**Validator Types**:
- **No validator**: Defaults to `(constantly true)`, accepts any value
- **Set validator**: Validates using `contains?` for enumerated values. `:choices` gives one, the set of its values
- **Function validator**: Validates by calling predicate function

**Validation Execution**:
- Validation occurs in `set-setting` before value storage
- Invalid values throw exceptions with clear error messages
- Set validators include valid values in error messages
- Validation is uniform regardless of direct or VPD usage

**Registry Storage**: the validator is kept in the setting's entry in the defaults registry, beside its
default and its category, where a settings window finds it
([Default Value Management](#default-value-management)).

#### Usage with Full VPD Support

```clojure
;; Direct usage with automatic validation
(set-beam-thickness staff 0.8)

;; VPD usage with automatic STM transaction and validation
(set-beam-thickness [:musicians 0 :instruments 0 :staves 0] piece-ref 0.8)

;; Validation failure with clear error message
(set-keyless-accidentals piece :invalid-value)
;; => Exception: Invalid value for setting :keyless-accidentals: :invalid-value. 
;;    Must be one of: #{:standard :all-except-repeated :all}

;; Lazy storage - only non-default values stored
(get-beam-thickness staff)  ; Returns 0.5 (default) without storage overhead
```

### Storage Efficiency

- **Default Values**: Not stored in `:settings` maps, saving memory for 99.9% of entities
- **Lazy Maps**: `:settings` only created when first non-default value is set
- **Automatic Cleanup**: Setting a value to its default removes it from storage
- **Empty Map Removal**: Empty `:settings` maps are completely removed
- **Validator Storage**: Validators stored once in registry, not per-entity

### API Consistency

Users experience identical interfaces regardless of underlying storage or validation:

```clojure
;; Direct slot attributes (existing)
(get-name staff)              ; Direct field access
(set-name staff "Violin I")   ; Direct field update

;; Settings-backed attributes (new)
(get-beam-thickness staff)    ; Map access with default fallback
(set-beam-thickness staff 0.6) ; Map update with validation and cleanup logic
```

### Default Value Management

**Defaults Registry Architecture**: 

A central, dynamically-populated registry holds what each declaration says of its setting, and makes it discoverable:

```clojure
;; Central registry - populated at load time by the defsetting macro
(defonce defaults-registry (atom {}))

;; Keyed by the HIERARCHY KEYWORD the settings were declared against — the macro's
;; first argument — never by the record. Each value is a vector of pairs, a setting
;; and its entry, in declaration order:
{::h/Piece
 [[:keyless-accidentals
   {:default   :standard
    :validator #{:standard :all-except-repeated :all}  ; the values of :choices
    :category  :accidentals
    :choices   {:standard            :piece-setting.accidentals.keyless-accidentals.standard
                :all-except-repeated :piece-setting.accidentals.keyless-accidentals.all-except-repeated
                :all                 :piece-setting.accidentals.keyless-accidentals.all}
    :control   nil
    :setter    set-keyless-accidentals}]
  [:french-ties?
   {:default   false
    :validator boolean?
    :category  :accidentals
    :choices   nil
    :control   :checkbox
    :setter    set-french-ties?}]]}
```

The category rides in the same entry as the default and the validator rather than in a structure of
its own, so a settings window has everything it needs to build itself — what the setting is, what it
may be set to, and which tab it belongs on — from one lookup. Every entry carries one; there is no
uncategorised case to handle. The setter's name is there for the same reason: the window writes
through a name the declaration has proved to exist, and derives none.

The registry must also **preserve declaration order**, since that is the order in which a tab
presents its settings. A plain map does not, so the settings of each entity type are a vector of
pairs, as in the frontend settings registry
([ADR-0043](0043-Frontend-Settings.md#settings-registry)), and there is no separate index to keep in
step. Re-declaring an existing key replaces its entry in place, so that reloading a namespace does not
reorder what it declares.

#### Scope of a Setting

A setting is **strictly local to the entity it is set on**. Reading consults that entity's own
`:settings` map and falls back to the declaration default; it does not consult enclosing entities.
Setting beam thickness on a musician therefore does not change what an enclosed stave reports — the
stave returns the declaration default until a value is set on the stave itself. VPD access behaves
identically, resolving the addressed entity and reading it locally. Note also that a default belongs
to the entity type it was declared for, not to the setting: a setting declared for staves has no
meaning on a piece, and reading it there is a dispatch failure rather than a fallback.

Hierarchical defaulting — an unset entity inheriting from its container, ending at the piece — is a
natural extension of this design and is deliberately not part of it yet. Two properties would have
to be revisited first, recorded here so the possibility stays open:

- **Storing a value equal to the default removes it.** The cleanup that keeps `:settings` maps small
  leaves "explicitly set" and "never set" indistinguishable in the data. Under inheritance those are
  different intentions — pinning a value so that a later change to an enclosing entity does not move
  it is exactly what the cleanup erases — so reading would need three states where the storage
  affords two, at some cost to the efficiency this ADR prizes.
- **Entities hold no reference to their container.** A cascade can therefore only be driven where
  the path is known, which is VPD access; a direct call on an entity object could not participate.
  The two forms agree exactly today, and inheritance would separate them unless every direct caller
  moved to VPD access.

#### Which settings reach the Piece Window

Whether an entity's settings appear in the structural projection, and whether writing one notifies
subscribers, is decided by that **entity's** `non-structural-fields` declaration and not by the
setting ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a/§3b). The two follow together
by construction: the same declaration the projection strips is the one whose complement fires
`:piece-structure-changed`, so a setting cannot be visible to the window without its change being
announced, nor announced without being visible.

Piece settings are therefore projected, because some of them decide what the Piece Window *displays* —
the numeral settings of [ADR-0054](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md)
§6 govern every musician header and instrument row in it. Settings on lower entities are not, because
none of them currently does.

**The projection must be dense, and sparse storage is what forces it.** Storage omits any setting at
its default, and removes the `:settings` map once it empties — so a piece whose settings are all
default has no `:settings` key at all, and a setting returned to its default becomes
indistinguishable from one never touched. Projected raw, that tells a reader nothing: absence would
have to be resolved against the declarations, and a client resolving it against *its own* copy of
them would render from a default its build happened to hold rather than the one the piece is actually
governed by. So the projection carries **every declared setting of that entity at its effective
value** — stored value where present, declared default where absent — resolved on the authoritative
side, from the registry, at projection time. This is also consistent by construction: the effective
value is computed by the same stored-else-default rule the getters use, so the projection and
`get-<setting>` cannot disagree.

The shape is a map keyed by setting, each entry a map of its own:

```clojure
{:settings {:numbering-form      {:value :arabic  :default :arabic}
            :numbering-placement {:value :follow  :default :precede}}}
```

`:default` costs nothing to include — densification has just read it to compute the effective value —
and it earns two things. It makes "has this piece overridden the setting?" answerable from the
projection alone, and it puts the **server's** notion of the default behind the Preferences window's
per-field reset, which both decides whether that control appears and supplies the value it writes. A
client built against an older default would otherwise offer to reset a value that already *is* the
current default, and write one the server considers an override.

The nesting is what allows that, and it will earn its keep again: hierarchical defaulting needs a
further key — which level the effective value came from, the third state sparse storage cannot
express. Ordering within the map is irrelevant; order is a property of the declarations.

**The projection describes a setting's state; the registry describes how to present it.** From the
projection a client learns what a setting *is set to* and what it *would be* unset — enough to render
the value and to know whether it has been overridden, with nothing else consulted. From the registry,
which is on its classpath already, it learns category, declaration order, labels, control type and
validator. Only state crosses the wire; presentation never needs to.

**There is a second reason, and it is this ADR's own.** A setting is required to be
indistinguishable from a direct slot — "Users experience identical interfaces regardless of underlying
storage", "users don't need to know whether an attribute is a direct slot or settings-backed", and
Alternative 4 was rejected precisely for splitting the two. But a write to a direct slot of a
structural entity *announces itself*: `set-title` and `set-name` emit `:piece-structure-changed`
([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3b). So while a settings write stayed
silent, a caller promised an identical interface met a difference in observable consequence — the very
distinguishability this ADR exists to prevent. Making `:settings` structural on the Piece was
therefore required by the uniformity principle, independently of what any window needs.

**That reasoning does not stop at the Piece.** A Staff's `:name` emits, so a Staff's settings should
too, and until they do the principle is unsatisfied there. It is unsatisfied only *potentially*: no
entity below the Piece declares a setting today, so nothing yet exists to be distinguishable from.
The trigger for revisiting is therefore narrower than it looks — not "when a lower setting affects the
Piece Window" but **when any lower entity gains a setting at all**, since at that moment it becomes
distinguishable from its own slots whether or not anything renders from it.

At that moment uniformity and precision will pull against each other: uniformity says emit, while
nothing may consume the event. The question is vacuous today and is left for then, recorded rather
than answered. What must not be forgotten is that it arrives with the first lower-entity setting, and
that hierarchical defaulting and projection have to land together — one keyword per entity, small, but
not automatic.

### House Styles

**A house style is a set of piece settings, saved.** A publisher gives a piece the settings its house
style asks for, and Ooloi saves them as a house style: all the piece's settings, or a partly set up
piece.

There is no second list of what a house style can hold. Everything that can be a matter of house
style is a piece setting, from the thickness of a stave line to the font, size and placement of a
title, so a house style can decide it.

How a house style is stored and shared, and how one is applied to a piece that already has settings of
its own, is not specified.

## Rationale

### Alignment with Existing Architecture

**Maintains ADR-0015 Boundaries**: This architecture applies only to piece data entities, not backend application settings. All settings travel with piece data and are serialized with pieces, maintaining the established separation.

**Leverages ADR-0001 Separation**: Settings remain part of musical content managed by the backend, while UI preferences continue to be handled by frontend clients.

**Uses Existing Infrastructure**: VPD dispatch, STM transactions, and multimethod patterns from the current architecture provide the foundation.

### Uniform Interface Achievement

**Single API Pattern**: All settings use identical `get-<setting>`/`set-<setting>` patterns regardless of storage mechanism or validation requirements, satisfying the uniform interface architectural requirements.

**No Cognitive Load**: Users don't need to know whether an attribute is a direct slot or settings-backed, or what validation applies - the API is identical and validation is automatic.

**Future-Proof**: New configuration attributes can be added without API changes or architectural decisions.

### Data Integrity

**Declarative Validation**: Constraints defined alongside default values, making requirements explicit and discoverable.

**Fail-Fast Behavior**: Invalid values rejected at write time with clear error messages, preventing invalid state propagation.

**Zero Runtime Overhead**: The generated setter **closes over** its validator and its default directly, so validating a write consults no registry and performs no lookup. The registry holds the same values for *discovery* — a settings window enumerating what exists, and the projection densifying a piece's settings (ADR-0052 §3a) — not for the write path.

**Consistent Error Messages**: Set validators automatically include valid values in error messages for better developer experience.

### Storage Optimization

**Memory Efficiency**: 99.9% of entities store no settings data, maintaining compact representation for large pieces with 100,000+ notes.

**Performance**: Direct map access for non-default values, with automatic fallback to defaults.

**Scalability**: Approach scales to any number of setting types without per-entity overhead.

**Validator Efficiency**: One validator per setting, closed over by the generated setter and recorded once in the registry — never duplicated per entity.

### Development Experience

**Consistent Patterns**: Developers use the same macro and helper functions for all settings across all entity types.

**Automatic VPD Support**: Settings immediately work with Vector Path Descriptors and STM transactions without additional implementation.

**Clear Intent**: `defsetting` declarations make configuration attributes, defaults, and constraints explicit and documented.

**Reduced Boilerplate**: Validation defined inline with setting declaration, eliminating separate validation functions and :around methods.

## Implementation

The Universal Entity Settings architecture is implemented in `shared/src/main/clojure/ooloi/shared/ops/access.clj` with comprehensive test coverage in the corresponding test namespace.

Key implementation aspects:
- `defsetting` macro, taking a setting's declaration as one map, with runtime validation and defaults registry integration
- `get-setting`/`set-setting` helper functions with validation, lazy storage, and cleanup
- Support for both set-based and predicate-based validation
- Full VPD integration with STM transaction support
- Metadata-based method categorization for dispatch system integration
- Comprehensive specs for all validation-related types

## Consequences

### Positive

1. **Uniform Configuration API**: Consistent interface across all entity types and setting types
2. **Storage Efficiency**: Minimal memory overhead for entities using default values
3. **Architectural Consistency**: Builds on existing VPD, STM, and multimethod patterns
4. **Development Velocity**: Easy addition of new configuration attributes without architectural decisions
5. **User Experience**: Predictable API behavior regardless of underlying storage mechanisms
6. **Future Extensibility**: Foundation for plugin-defined settings and advanced customization
7. **Data Integrity**: Invalid settings prevented at write time with clear error messages
8. **Declarative Constraints**: Validation requirements explicit and co-located with definitions
9. **Reduced Boilerplate**: Eliminated separate validation functions and :around methods
10. **Collaborative Awareness**: A setting write notifies on two channels, and neither does the other's work:
    - `:piece-structure-changed` — because `:settings` is a structural slot, the write announces itself exactly as a rename does, and **every window subscribed to that piece** refetches the snapshot in which the values ride ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a). One event serves every consumer of a setting's value: a Piece Window's numeral labels and a Piece Preferences window's own controls read the same projected entries, so a collaborator's write cannot leave either showing a value the other has already been told has changed.
    - cache invalidation — the visual consequences (re-rendering after a change of beam thickness or of the default music font) travel out of the formatting pipeline, and only this channel reaches the paintlists.

    A third, payload-bearing per-setting channel was considered and rejected. It would have carried the changed key and its new value so a Preferences window could refresh one control without a refetch — but the refetch happens regardless, driven by the same write, and the projection it returns already carries every setting's value, so the second event would have delivered more precisely what the first had already brought. The cost of the coarser channel is over-signalling, accepted deliberately: a write to any setting refetches the whole projection, which is cheap because piece settings change rarely and the projection carries no measures, voices or items.

    The first channel concerns *what the piece is*, the second *what the music looks like* — the division [ADR-0052](0052-Change-Detection-and-Event-Generation.md) §6 draws for change detection generally. Settings sit deliberately across that line: they are part of what a piece *is*, and many also govern how it is *drawn*. The Piece Preferences window that presents these settings is specified in [ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §6.

### Negative

1. **Implementation Complexity**: Additional abstraction layer over direct field access
2. **Performance Overhead**: Map lookups and validation for non-default values vs direct field access
3. **Default Value Architecture**: Additional architectural decision required for default management
4. **Testing Complexity**: Must verify both direct usage and VPD dispatch patterns, plus validation behavior
5. **Migration Effort**: Existing configuration attributes may need migration to new pattern
6. **Validation Performance**: Every setter call incurs validation overhead (mitigated by fast validator execution)

### Mitigations

1. **Performance Monitoring**: Measure and optimize map lookup and validation performance in realistic scenarios
2. **Incremental Implementation**: Deploy settings pattern incrementally, maintaining existing attributes
3. **Comprehensive Testing**: Automated testing for storage efficiency, API consistency, validation, and VPD integration
4. **Clear Documentation**: Guidelines for when to use settings vs direct slots, and how to define validators
5. **Developer Tools**: Tooling to verify storage optimization and detect configuration issues
6. **Validator Efficiency**: Use `(constantly true)` default to minimize overhead for unconstrained settings

## Alternatives Considered

### Alternative 1: Dedicated Slots for All Configuration

**Approach**: Add dedicated defrecord slots for each configuration attribute

**Rejection Reasons**:
- Violates uniform interface principle (different APIs for different attributes)
- Creates storage overhead for all entities regardless of usage
- Requires defrecord modifications for each new configuration attribute
- No systematic approach to default values or validation

### Alternative 2: Global Configuration Registry

**Approach**: Separate configuration system outside of piece data

**Rejection Reasons**:
- Violates ADR-0015 decision against backend application settings
- Breaks piece data completeness (pieces wouldn't contain their configuration)
- Creates complex synchronization between piece data and configuration state
- Inconsistent with established piece-as-complete-data architecture

### Alternative 3: Trait-Based Configuration Only

**Approach**: Configuration attributes defined only by traits, not specific models

**Rejection Reasons**:
- Many configuration attributes are model-specific (beam thickness only applies to staves)
- Creates artificial abstraction where none is needed
- Complicates default value resolution and validation logic
- Reduces clarity of which entities support which settings

### Alternative 4: Two-Tier Attribute System

**Approach**: Separate macros and APIs for direct slots vs settings-backed attributes

**Rejection Reasons**:
- Violates CLAUDE.md uniform interface requirement
- Creates cognitive load for users (must know which API to use)
- Complicates VPD integration (different dispatch patterns)
- Reduces flexibility for migrating between storage approaches

### Alternative 5: Separate Validation Layer

**Approach**: Define validators separately from setting declarations, using :around methods

**Rejection Reasons**:
- Scatters validation logic away from setting definitions
- Requires verbose boilerplate (validation function, validation set, :around method)
- Disrupts reading flow when scanning setting declarations
- Makes it unclear which settings have validation and which don't
- More difficult to discover validation requirements programmatically

### Alternative 6: Runtime Spec Validation

**Approach**: Use clojure.spec for settings validation with instrumentation

**Rejection Reasons**:
- Requires separate spec definitions away from setting declarations
- Instrumentation overhead in production (or disabled validation if not instrumented)
- Less clear error messages compared to custom validation
- Overkill for simple enumeration and predicate validation
- Adds dependency on spec system for basic data integrity

## The Piece Settings

These are the settings of a piece: what each is called, what it may be set to, its default, and which stage of the pipeline reads it. They are listed by the tab of the Piece Preferences window that holds them, and within a tab in the order they stand there ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md#6-piece-settings-the-piece-preferences-window)).

**A setting marked ✓ is declared in Ooloi**, in `ooloi.shared.settings.piece`. Those without a mark are settings of [the workbench](https://www.ooloi.org/workbench.html), where each can be tried on music ([ADR-0057](0057-Reference-Model-of-the-Spacing-Pipeline.md)). **One marked † is specified but not on the workbench**: it comes there with the first example that shows it, where its default is judged. Of the notehead scale, the workbench has the thirty-seconds' alone.

Each is declared in Ooloi with the subsystem that reads it, and until then its name here is a proposal, but for `:default-music-font` and `:default-text-font`, which are decided.

**Settings whose rule is still open are not in the tables**: the correction for opposite stems ([ADR-0055 H3](0055-Horizontal-Spacing.md#h3-optical-corrections)), the clearances after a caesura and after a breath mark ([H4](0055-Horizontal-Spacing.md#h4-clearances)), the settings of multi-measure rests ([H13](0055-Horizontal-Spacing.md#h13-multi-measure-rests)), and the font and size of each type of text but the instrument names ([ADR-0047](0047-Font-Management.md#the-default-music-font-and-glyph-deviations)). A value the user has no reason to change is a constant, stated in the ADR whose rule it belongs to.

- **Setting** is the keyword, and the accessors are named from it: `:ink-clearance` gives `get-ink-clearance` and `set-ink-clearance`.
- **Control** is what the window shows the setting with. A kind of control the window lacks, such as the slider, is made with the first setting that needs it. A font size has a spinner, a field with arrows up and down, since it is a value one knows and types.
- **Legal values** and **Default**: distances, thicknesses, lengths and font sizes are in stave spaces. Where the default is the font's, it is the value the piece's default music font gives in its metadata, and changes with the font.
- **Stage** is the first stage of the pipeline that reads the setting, where a change to it starts the recomputation ([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md#the-stage-a-change-starts-from)). It is measured on the reference model, or taken from the ADR that says what reads the setting.
- **Can move** follows from the stage ([ADR-0055](0055-Horizontal-Spacing.md#spacing-settings)). Page breaks are left out of it, since any setting that changes a system's height can move them.
- **A dash** means that it is not decided.

What the settings do is specified in the ADRs of what reads them: the fonts in [ADR-0047](0047-Font-Management.md); spacing, clearances, ledger lines, the notehead scale, accidentals' positions, rests, ties and the space around barlines in [ADR-0055](0055-Horizontal-Spacing.md); clefs, key signatures and time signatures in [ADR-0058](0058-Variants-at-a-Break.md#settings); brackets, braces, instrument names and the joining of barlines in [ADR-0059](0059-Instruments-Names-Brackets-Braces-and-Barlines.md); the tolerance, the penalty per system and the preferences for system breaks in [ADR-0037](0037-Measure-Distribution-Optimization.md#editorial-control-mechanisms); which accidentals are printed in [ADR-0035](0035-Remembered-Alterations.md); and numbering in [ADR-0054](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md).

The numbering settings have Stage 5, which draws the names in the left margin. The names never set a system's width, which Stage 3 reads: they fit the room the layout gives them ([ADR-0059 §Names](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#names)).

### Fonts

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Default music font | `:default-music-font` | menu | one of Bravura, Eugene, Finale Ash, Finale Broadway, Finale Engraver, Finale Jazz, Finale Legacy, Finale Maestro, Leland, Petaluma, Sebastian, each as `{:family "…" :source :bundled}` | Bravura | 1 | notes and breaks |
| Default text font | `:default-text-font` | menu | one of Common Serif (8 styles), Crimson Pro (8), Edwin (4), Finale Ash Text, Finale Broadway Legacy Text, Finale Broadway Text, Finale Jazz Text, Finale Jazz Text Lowercase, Finale Maestro Text (4), Nepomuk (4), Old Standard (8), Petaluma Script, Splentinex (4), each as `{:family "…" :style "…" :source :bundled}` | Old Standard SemiBold | 1 | notes and breaks |
| Instrument name font | `:instrument-name-font` | menu | the default text font, or one of its choices | the default text font | 5 | neither |
| Instrument name size | `:instrument-name-size` | spinner | 1.5 – 5 | 3 | 5 | neither |
| Flat brace font | `:flat-brace-font` | menu | one of Bravura, Finale Maestro, Leland, Petaluma, each as `{:family "…" :source :bundled}` (the bundled fonts with a flat brace of their own) | Finale Maestro | 5 | neither |
| Tuplet number font | `:tuplet-number-font` | menu | the default music font, or one of the bundled music fonts with tuplet digits of their own | the default music font | 5 | neither |

### Spacing

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Spacing unit | `:spacing-unit` | menu | 1/16 (16ths), 1/8 (8ths), 3/16 (dotted 8ths), 1/4 (quarters), 3/8 (dotted quarters), 1/2 (halves), 3/4 (dotted halves), 1 (wholes), 3/2 (dotted wholes), 2 (breves) | 1/8 (8ths) | 2 | notes and breaks |
| Spacing table | `:spacing-table` | table | a map from a duration, as a share of the spacing unit, to its width: no longer value has less room than a shorter one, and none has more in proportion to its duration | the table in [ADR-0055](0055-Horizontal-Spacing.md#ideal-widths) | 2 | notes and breaks |
| Knuth–Plass tolerance | `:knuth-plass-tolerance` | slider | 0 – 2000 | 200 | 3 | notes and breaks |
| Knuth–Plass penalty per system | `:knuth-plass-penalty-per-system` | slider | 0 – 1000 | 10 | 3 | notes and breaks |

### System layout

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Between staves | `:distance-between-staves` | slider | 0 – 20 | 5 | 5 | in a part, notes and breaks |
| Between families | `:distance-between-families` | slider | 0 – 20 | 6 | 5 | in a part, notes and breaks |
| Extra space above the strings | `:extra-space-above-strings` | slider | 0 – 20 | 3 | 5 | neither |
| Between systems | `:distance-between-systems` | slider | 0 – 20 | 10 | 6 | in a part, notes and breaks |
| Between systems of one stave | `:distance-between-single-stave-systems` | slider | 0 – 20 | 8 | 6 | in a part, notes and breaks |
| Least between staves | `:least-distance-between-staves` † | slider | 0 – 20 | 3 | 6 | in a part, notes and breaks |
| Least between systems | `:least-distance-between-systems` † | slider | 0 – 20 | 6 | 6 | in a part, notes and breaks |
| Least between systems of one stave | `:least-distance-between-single-stave-systems` † | slider | 0 – 20 | 5 | 6 | in a part, notes and breaks |
| Widest opening of a page | `:widest-page-opening` † | slider | 1 – 5 | 2 | 6 | neither |
| Most staves on a page of a part | `:most-staves-on-part-page` † | spinner | 4 – 24 | 12 | 6 | in a part, notes and breaks |
| System dividers | `:system-dividers?` | checkbox | `true`, `false` | `true` | 6 | neither |
| System divider glyph | `:system-divider-glyph` | menu | `:short`, `:long`, `:extra-long` | `:short` | 6 | neither |
| System divider scale | `:system-divider-scale` | slider | 0.5 – 2 | 1 | 6 | neither |
| System divider side | `:system-divider-side` | menu | `:left`, `:right`, `:both` | `:left` | 6 | neither |
| System divider, moved sideways | `:system-divider-offset` | slider | -10 – 10 | 0 | 6 | neither |

Every distance is the white from one stave's bottom line to the next one's top line. Between staves of different sizes, the larger stave's spaces count. These are defaults: the user can change them for the whole piece, or drag staves and systems on the page, in one system, or in all of them with Option or Ctrl held ([ADR-0061](0061-Local-and-Global-Changes-in-the-User-Interface.md)). What has been dragged keeps its distance whatever the settings say, and casting off anew deletes none of it: a dragged distance is used while its system begins with the same measure, or its two systems part at the same barline, and is left unused otherwise. Words between two staves push them apart as notes do. Clef changes are used to need less height; an octave sign is the user's choice only. An instrument can have extra space of its own above and below its staves, which counts only inside a system.

The room left on a page is shared so that every gap inside a system gets the same amount, and the gap between two systems twice as much. A page that would have to be opened further than the widest opening is left short. On a page that is too full, the gaps shrink in the same way, down to the least distances.

System dividers stand between all systems of a score, never in a part, centred on the start of the staves and midway between the two systems. Where one system is indented further, they stand at the further left of the two starts, or on the right at the further right of the two ends. System divider scale draws them larger or smaller about their middle, which stays where it is. The user can drag each one, or give it another of the glyphs, which it keeps for as long as two systems part at that barline. A glyph the font lacks is Bravura's.

### Editorial system breaks

#### Soft Preferences, Thin Barline to Start Repeat

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Soft preferences | `:soft-break-preferences?` | checkbox | `true`, `false` | `true` | 3 | notes and breaks |
| Thin barline | `:break-penalty-at-thin-barline` | slider | -1000 – 1000 | 0 | 3 | notes and breaks |
| Double barline | `:break-penalty-at-double-barline` | slider | -1000 – 1000 | -700 | 3 | notes and breaks |
| Final barline | `:break-penalty-at-final-barline` | slider | -1000 – 1000 | -1000 | 3 | notes and breaks |
| Thick barline | `:break-penalty-at-thick-barline` | slider | -1000 – 1000 | -500 | 3 | notes and breaks |
| Double thick barline | `:break-penalty-at-double-thick-barline` | slider | -1000 – 1000 | -900 | 3 | notes and breaks |
| End repeat | `:break-penalty-at-end-repeat` | slider | -1000 – 1000 | -850 | 3 | notes and breaks |
| Dashed barline | `:break-penalty-at-dashed-barline` | slider | -1000 – 1000 | 300 | 3 | notes and breaks |
| Dotted barline | `:break-penalty-at-dotted-barline` | slider | -1000 – 1000 | 300 | 3 | notes and breaks |
| Start repeat | `:break-penalty-at-start-repeat` | slider | -1000 – 1000 | -850 | 3 | notes and breaks |

#### Soft Preferences, Double Repeat to Time Change

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Double repeat | `:break-penalty-at-double-repeat` | slider | -1000 – 1000 | -850 | 3 | notes and breaks |
| Tick barline | `:break-penalty-at-tick-barline` | slider | -1000 – 1000 | 0 | 3 | notes and breaks |
| Short barline | `:break-penalty-at-short-barline` | slider | -1000 – 1000 | 0 | 3 | notes and breaks |
| Reverse final barline | `:break-penalty-at-reverse-final-barline` | slider | -1000 – 1000 | -700 | 3 | notes and breaks |
| Winged start repeat | `:break-penalty-at-winged-start-repeat` | slider | -1000 – 1000 | -850 | 3 | notes and breaks |
| Winged end repeat | `:break-penalty-at-winged-end-repeat` | slider | -1000 – 1000 | -850 | 3 | notes and breaks |
| Winged double repeat | `:break-penalty-at-winged-double-repeat` | slider | -1000 – 1000 | -850 | 3 | notes and breaks |
| Double dashed barline | `:break-penalty-at-double-dashed-barline` | slider | -1000 – 1000 | -700 | 3 | notes and breaks |
| Key change | `:break-penalty-for-key-change` | slider | -1000 – 1000 | 0 | 3 | notes and breaks |
| Time change | `:break-penalty-for-time-change` | slider | -1000 – 1000 | 0 | 3 | notes and breaks |

### Clearances

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Ink clearance | `:ink-clearance` | slider | 0 – 0.4 | 0.2 | 2 | notes and breaks |
| Vertical clearance | `:vertical-clearance` | slider | -0.3 – 0.5 | 0.1 | 1 | notes and breaks |
| Rhythmic clearance | `:rhythmic-clearance` | slider | 0 – 0.4 | 0.2 | 2 | notes and breaks |
| Opening width | `:opening-width` | slider | 0 – 1 | 0.16 | 1 | notes and breaks |

### Staves

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Stave line: thickness | `:staff-line-thickness` | slider | 0.01 – 0.3 | font's `staffLineThickness` (Bravura 0.13) | 5 | neither |
| Line reduction on smaller staves | `:line-reduction-on-smaller-staves` | slider | 0 – 1 | 0.38 | 1 | notes and breaks |

### Ledger lines

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Ledger line: thickness | `:ledger-line-thickness` | slider | 0.01 – 0.3 | font's `legerLineThickness` (Bravura 0.16) | 1 | notes and breaks |
| Ledger line: full extension | `:ledger-line-extension` | slider | 0 – 0.8 | font's `legerLineExtension` (Bravura 0.4) | 1 | notes and breaks |
| Ledger line: minimum, accidental side | `:ledger-line-minimum-accidental-side` | slider | 0 – 0.8 | 0.16 | 1 | notes and breaks |
| Ledger line: minimum, other ends | `:ledger-line-minimum-other-ends` | slider | 0 – 0.8 | 0.16 | 1 | notes and breaks |
| Ledger clearance | `:ledger-clearance` | slider | 0 – 0.4 | 0.1 | 2 | notes and breaks |
| Ledger clearance: vertical reach | `:ledger-clearance-vertical-reach` | slider | 0 – 1 | 0 | 2 | notes and breaks |

### Barlines

#### Joins, Lines and Repeat Dots

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Barlines through every stave | `:barline-joins-by-type` ✓ | – | a set of barline types | `#{:final}` | 2 | notes and breaks |
| Barline: thin line | `:thin-barline-thickness` | slider | 0.01 – 0.3 | font's `thinBarlineThickness` (Bravura 0.16) | 2 | notes and breaks |
| Barline: thick line | `:thick-barline-thickness` | slider | 0.01 – 1 | font's `thickBarlineThickness` (Bravura 0.5) | 2 | notes and breaks |
| Barline: thin to thin | `:thin-to-thin-barline-separation` | slider | 0 – 1 | font's `barlineSeparation` (Bravura 0.4) | 2 | notes and breaks |
| Barline: thin to thick | `:thin-to-thick-barline-separation` | slider | 0 – 1 | font's `thinThickBarlineSeparation` (Bravura 0.4); a font without it, its `barlineSeparation` | 2 | notes and breaks |
| Barline: thick to thick | `:thick-to-thick-barline-separation` | slider | 0 – 1 | 0.3 | 2 | notes and breaks |
| Barline: repeat dot size | `:repeat-dot-size` | slider | 0.25 – 1.5 | 1 | 2 | notes and breaks |
| Barline: repeat dots to line | `:repeat-dots-to-barline` | slider | 0 – 1 | font's `repeatBarlineDotSeparation` (Bravura 0.16) | 2 | notes and breaks |

#### Double Repeats, Breaks and Changes

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Double repeat, mid-system | `:double-repeat-form` | menu | `:thin-thick-thin` (:\|I\|:), `:thin-thick` (:\|I:), `:thick-thick` (:II:), `:thin-thin` (:\|\|:) | `:thin-thick-thin` | 2 | notes and breaks |
| Start repeat at a break: double barline before it | `:double-barline-before-start-repeat-at-break?` | checkbox | `true`, `false` | `false` | 2 | notes and breaks |
| Start repeat at a system's start: dots alone | `:dots-alone-for-start-repeat-at-system-start?` | checkbox | `true`, `false` | `false` | 2 | notes and breaks |
| Key and time changes after the repeat barline | `:key-and-time-changes-after-repeat-barline?` | checkbox | `true`, `false` | `true` | 2 | notes and breaks |
| Double barline before key changes | `:double-barline-before-key-changes?` | checkbox | `true`, `false` | `false` | 2 | notes and breaks |
| Double barline before time changes | `:double-barline-before-time-changes?` | checkbox | `true`, `false` | `false` | 2 | notes and breaks |

#### Dashed, Dotted, Tick and Short Barlines

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Dashed barline: thickness | `:dashed-barline-thickness` | slider | 0.01 – 0.3 | font's `dashedBarlineThickness` (Bravura 0.16) | 2 | notes and breaks |
| Dashed barline: dash | `:dashed-barline-dash-length` | slider | 0.1 – 1 | 0.6 | 5 | neither |
| Dashed barline: gap between staves | `:dashed-barline-gap-between-staves` | slider | 0 – 2 | 0.4 | 5 | neither |
| Dotted barline: dot size | `:dotted-barline-dot-size` | slider | 0.25 – 1.5 | 1 | 2 | notes and breaks |
| Tick barline: above the top line | `:tick-barline-above-top-line` | slider | 0 – 2 | 0.5 | 5 | neither |
| Tick barline: below the top line | `:tick-barline-below-top-line` | slider | 0 – 2 | 0.5 | 5 | neither |
| Short barline: share of the stave | `:short-barline-share-of-staff` | slider | 0.1 – 1 | 0.5 | 5 | neither |

#### The Space Around a Barline

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Barline to time signature | `:barline-to-time-signature` | slider | 0 – 2 | 0.75 | 2 | notes and breaks |
| Barline to key signature | `:barline-to-key-signature` | slider | 0 – 2 | 1 | 2 | notes and breaks |
| Cautionary to the system's end | `:cautionary-to-system-end` | slider | 0 – 2 | 0.5 | 2 | notes and breaks |
| Standard distance | `:standard-distance-after-barline` | slider | 0 – 1.5 | 1 | 2 | notes and breaks |
| Stretch of the space after the barline | `:stretch-after-barline` | slider | 0 – 1 | 0.5 | 4 | notes within a system |
| Least distance at normal width | `:least-distance-to-barline` | slider | 0 – 1.5 | 0.5 | 2 | notes and breaks |
| Least distance at full compression | `:least-distance-to-barline-at-full-compression` | slider | 0 – 1.5 | 0.25 | 2 | notes and breaks |
| Least distance to a stroke | `:least-distance-from-stroke-to-barline` | slider | 0 – 1.5 | 0.5 | 2 | notes and breaks |
| Borrowing from the last note | `:borrowing-from-last-note-before-barline` | slider | 0 – 1 | 0 | 2 | notes and breaks |

### Brackets and braces

#### Brackets

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Bracket distance from the opening line | `:bracket-distance-from-opening-line` | slider | 0 – 2 | 0.45 | 5 | neither |
| Bracket thickness | `:bracket-thickness` | slider | 0.1 – 1 | font's `bracketThickness` (Bravura 0.5) | 5 | neither |
| Bracket extension | `:bracket-extension` | slider | 0 – 1 | 0.25 | 5 | neither |
| Minimum distance from bracket hooks to the music | `:bracket-hook-clearance` | slider | 0 – 1 | 0.25 | 5 | neither |

#### Sub-Brackets

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Sub-bracket distance from the opening line | `:sub-bracket-distance-from-opening-line` | slider | 0 – 2 | 0.45 | 5 | neither |
| Sub-bracket distance from vertical surface | `:sub-bracket-distance-from-vertical-surface` | slider | 0 – 2 | 0.4 | 5 | neither |
| Sub-bracket thickness | `:sub-bracket-thickness` | slider | 0.01 – 0.5 | font's `subBracketThickness` (Bravura 0.16) | 5 | neither |
| Sub-bracket hook length | `:sub-bracket-hook-length` | slider | 0.25 – 3 | 1 | 5 | neither |
| Sub-bracket hooks to the opening line | `:sub-bracket-hooks-to-opening-line?` | checkbox | `true`, `false` | `false` | 5 | neither |

#### Braces and Nesting

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Brace distance from the opening line | `:brace-distance-from-opening-line` | slider | 0 – 2 | 0.35 | 5 | neither |
| Brace maximum width | `:brace-maximum-width` | slider | 1 – 10 | 1.5 | 5 | neither |
| Brace extension | `:brace-extension` | slider | -1 – 1 | 0 | 5 | neither |
| Nested minimum distance | `:nested-bracket-and-brace-minimum-distance` | slider | 0 – 2 | 0.4 | 5 | neither |
| Nested brackets and braces | `:nested-bracket-and-brace-placement` | menu | `:ink` (as near as ink allows), `:columns` (in straight columns) | `:ink` | 5 | neither |

#### The Forms of a Brace

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Small brace scale X | `:small-brace-scale-x` | slider | 1 – 3 | 1.5 | 5 | neither |
| Small brace scale Y | `:small-brace-scale-y` | slider | 1 – 3 | 1.2 | 5 | neither |
| Small brace | `:small-brace-span` | slider | 0 – 40 | 9.25 | 5 | neither |
| Small brace elongation | `:small-brace-elongation` | menu | `:stretching`, `:algorithmic` | `:stretching` | 5 | neither |
| Standard brace | `:standard-brace-span` | slider | 0 – 40 | 10.5 | 5 | neither |
| Standard brace elongation | `:standard-brace-elongation` | menu | `:stretching`, `:algorithmic` | `:stretching` | 5 | neither |
| Large brace | `:large-brace-span` | slider | 0 – 40 | 10.5 | 5 | neither |
| Large brace elongation | `:large-brace-elongation` | menu | `:stretching`, `:algorithmic` | `:stretching` | 5 | neither |
| Larger brace | `:larger-brace-span` | slider | 0 – 60 | 21 | 5 | neither |
| Larger brace elongation | `:larger-brace-elongation` | menu | `:stretching`, `:algorithmic` | `:stretching` | 5 | neither |
| Flat brace elongation | `:flat-brace-elongation` | menu | `:stretching`, `:algorithmic` | `:algorithmic` | 5 | neither |
| Flat brace maximum width | `:flat-brace-maximum-width` | slider | 1 – 10 | 2 | 5 | neither |

### Instrument names

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Names on the first system | `:names-on-first-system` † | menu | `:full`, `:short`, `:none` | `:full` | 5 | neither |
| Names on the following systems | `:names-on-following-systems` † | menu | `:full`, `:short`, `:none` | `:short` | 5 | neither |
| Full names: alignment | `:full-name-alignment` | menu | `:centred`, `:right`, `:left` | `:centred` | 5 | neither |
| Short names: alignment | `:short-name-alignment` | menu | `:centred`, `:right`, `:left` | `:centred` | 5 | neither |
| Short names: placement | `:short-name-placement` † | menu | `:margin`, `:above-staves` | `:margin` | 5 | neither |
| Full names: players' numbers | `:full-name-player-numbers` † | menu | `:at-staves`, `:next-line`, `:not-shown` | `:at-staves` | 5 | neither |
| Short names: players' numbers | `:short-name-player-numbers` † | menu | `:at-staves`, `:next-line`, `:not-shown` | `:at-staves` | 5 | neither |
| Names and numbers: distance | `:name-and-number-distance` † | slider | 0 – 3 | 1 | 5 | neither |
| Scores: indent of the first system | `:score-first-system-indent` † | spinner | – | 24 | 3 | notes and breaks |
| Scores: indent of the following systems | `:score-following-systems-indent` † | spinner | – | 16 | 3 | notes and breaks |
| Parts: indent of the first system | `:part-first-system-indent` † | spinner | – | 6 | 3 | notes and breaks |
| Parts: indent of the following systems | `:part-following-systems-indent` † | spinner | – | 0 | 3 | notes and breaks |

### Clefs

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Percussion clefs: centred | `:percussion-clefs-centred?` | checkbox | `true`, `false` | `false` | 2 | notes and breaks |
| Left edge to clef | `:left-edge-to-clef` | slider | 0 – 2 | 0.8 | 2 | notes and breaks |
| Clef to key signature | `:clef-to-key-signature` | slider | 0 – 2 | 0.82 | 2 | notes and breaks |
| Clef to time signature | `:clef-to-time-signature` | slider | 0 – 3 | 1.52 | 2 | notes and breaks |
| Clef to start repeat | `:clef-to-start-repeat` | slider | 0 – 2 | 0.7 | 2 | notes and breaks |
| Clef change to barline | `:clef-change-to-barline` † | slider | 0 – 2 | 0.7 | 2 | notes and breaks |
| After a clef alone: standard | `:standard-distance-after-clef` | slider | 0 – 4 | 2.3 | 2 | notes and breaks |
| After a clef alone: least at normal width | `:least-distance-after-clef` | slider | 0 – 4 | 2.3 | 2 | notes and breaks |
| After a clef alone: least at full compression | `:least-distance-after-clef-at-full-compression` | slider | 0 – 4 | 2.3 | 2 | notes and breaks |
| After a clef alone: stretch | `:stretch-after-clef` | slider | 0 – 1 | 0 | 4 | notes within a system |

### Key signatures

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Key signatures: alignment | `:key-signature-alignment` | menu | `:left`, `:centred-where-identical` | `:left` | 2 | notes and breaks |
| Cancellation naturals | `:cancellation-naturals?` | checkbox | `true`, `false` | `true` | 2 | notes and breaks |
| Cancellation signature: minimum clearance | `:cancellation-naturals-minimum-clearance` | slider | 0 – 1 | 0.3 | 2 | notes and breaks |
| Cancellation signature: extra space | `:cancellation-naturals-extra-space` | slider | -0.5 – 0.5 | 0 | 2 | notes and breaks |
| Naturals to key signature: extra | `:cancellation-naturals-to-key-signature` | slider | 0 – 1 | 0.5 | 2 | notes and breaks |
| Key signature: tuck | `:key-signature-tuck` | slider | 0 – 1 | 0 | 2 | notes and breaks |
| Key signature: minimum clearance | `:key-signature-minimum-clearance` | slider | 0 – 1 | 0 | 2 | notes and breaks |
| Key signature: extra space | `:key-signature-extra-space` | slider | -0.5 – 0.5 | 0 | 2 | notes and breaks |
| Key to time signature | `:key-signature-to-time-signature` | slider | 0 – 2 | 1.15 | 2 | notes and breaks |
| Key to start repeat | `:key-signature-to-start-repeat` | slider | 0 – 2 | 1.1 | 2 | notes and breaks |
| After a key signature: standard | `:standard-distance-after-key-signature` | slider | 0 – 4 | 2.5 | 2 | notes and breaks |
| After a key signature: least at normal width | `:least-distance-after-key-signature` | slider | 0 – 4 | 0.3 | 2 | notes and breaks |
| After a key signature: least at full compression | `:least-distance-after-key-signature-at-full-compression` | slider | 0 – 4 | 0.3 | 2 | notes and breaks |
| After a key signature: stretch | `:stretch-after-key-signature` | slider | 0 – 1 | 0 | 4 | notes within a system |

### Time signatures

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Time signatures: alignment | `:time-signature-alignment` | menu | `:left`, `:centred` | `:centred` | 2 | notes and breaks |
| Time signature: between digits | `:time-signature-digit-spacing` | slider | 0 – 0.4 | 0.12 | 2 | notes and breaks |
| Time signature: plus size | `:time-signature-plus-size` | slider | 0.5 – 1 | 0.8 | 2 | notes and breaks |
| Time signature: around the plus | `:time-signature-plus-spacing` | slider | 0 – 0.6 | 0.2 | 2 | notes and breaks |
| Time to start repeat | `:time-signature-to-start-repeat` | slider | 0 – 2 | 1 | 2 | notes and breaks |
| After a time signature: standard | `:standard-distance-after-time-signature` | slider | 0 – 4 | 2 | 2 | notes and breaks |
| After a time signature: least at normal width | `:least-distance-after-time-signature` | slider | 0 – 4 | 1 | 2 | notes and breaks |
| After a time signature: least at full compression | `:least-distance-after-time-signature-at-full-compression` | slider | 0 – 4 | 1 | 2 | notes and breaks |
| After a time signature: stretch | `:stretch-after-time-signature` | slider | 0 – 1 | 0 | 4 | notes within a system |

### Noteheads

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Notehead scale | `:notehead-scale` † | table | a map from a written value, the quarter note or shorter, to its scale, 0.25 – 1 | empty: every value at the font's own size | 5 | neither |
| Augmentation dots: notehead to dot | `:notehead-to-dot-distance` | slider | 0 – 1 | the width of the font's `augmentationDot` (Bravura 0.4) | 1 | notes and breaks |
| Augmentation dots: dot to dot | `:dot-to-dot-distance` | slider | 0 – 1 | the width of the font's `augmentationDot` (Bravura 0.4) | 1 | notes and breaks |

### Accidentals

#### Which Accidentals Are Printed

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Keyless accidentals | `:keyless-accidentals` ✓ | menu | `:standard`, `:all-except-repeated`, `:all` | `:standard` | 1 | notes and breaks |
| Courtesy accidentals in other octaves | `:courtesy-accidental-for-other-octaves?` ✓ | checkbox | `true`, `false` | `true` | 1 | notes and breaks |
| Parenthesised cross-octave courtesy accidentals | `:parenthesized-courtesy-accidental-for-other-octaves?` ✓ | checkbox | `true`, `false` | `true` | 1 | notes and breaks |
| French ties | `:french-ties?` ✓ | checkbox | `true`, `false` | `false` | 1 | notes and breaks |
| Grace notes use the target key | `:grace-notes-use-target-key?` ✓ | checkbox | `true`, `false` | `true` | 1 | notes and breaks |

#### Position and Distances

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Accidental position | `:accidental-position` | menu | `:tight`, `:out` | `:out` | 5 | neither |
| Stays nearer its own note | `:accidental-stays-nearer-its-note?` | checkbox | `true`, `false` | `true` | 5 | neither |
| Stays nearer: ratio k | `:accidental-stays-nearer-ratio` | slider | 0 – 2 | 1 | 5 | neither |
| Accidental: least distance | `:accidental-least-distance` | slider | 0 – 0.6 | 0.2 | 1 | notes and breaks |
| Accidental: comfortable distance | `:accidental-comfortable-distance` | slider | 0 – 1 | 0.2 | 1 | notes and breaks |
| Between stacked accidentals | `:distance-between-stacked-accidentals` † | slider | 0 – 0.6 | 0.1 | 1 | notes and breaks |
| Accidental: from its own ledger lines | `:accidental-to-own-ledger-lines` | slider | 0 – 0.4 | 0.1 | 1 | notes and breaks |
| Accidental: own lines, vertical reach | `:accidental-own-ledger-lines-vertical-reach` | slider | 0 – 1 | 0 | 1 | notes and breaks |

#### Size and Parentheses

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Courtesy accidentals: white inside parentheses | `:courtesy-accidental-parenthesis-gap` | slider | 0 – 0.5 | 0.16 | 1 | notes and breaks |
| Courtesy accidentals: overall size | `:courtesy-accidental-size` | slider | 0.25 – 1 | 1 | 1 | notes and breaks |
| Courtesy accidentals: size inside parentheses | `:courtesy-accidental-size-inside-parentheses` | slider | 0.25 – 1 | 1 | 1 | notes and breaks |

### Arpeggios

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Arpeggio distance from the chord | `:arpeggio-distance-from-chord` † | slider | 0 – 1 | 0.2 | 1 | notes and breaks |
| Arpeggio reach past the outer noteheads | `:arpeggio-reach-past-outer-noteheads` † | slider | 0 – 1 | 0 | 1 | notes and breaks |

### Stems

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Stem: thickness | `:stem-thickness` | slider | 0.01 – 0.3 | font's `stemThickness` (Bravura 0.12) | 1 | notes and breaks |
| Stem length | `:stem-length` † | slider | 2.5 – 5 | 3.5 | 1 | notes and breaks |
| Shortened stem, no flag | `:shortened-stem-length` † | slider | – | 2.5 | 1 | notes and breaks |
| Shortened stem, one flag | `:shortened-stem-length-with-one-flag` † | slider | – | 3 | 1 | notes and breaks |
| Shortened stem, two flags or more | `:shortened-stem-length-with-more-flags` † | slider | – | 3.25 | 1 | notes and breaks |

### Beams

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Beam: thickness | `:beam-thickness` | slider | 0.01 – 1 | font's `beamThickness` (Bravura 0.5) | 1 | notes and breaks |
| Beam: spacing | `:beam-spacing` | slider | 0 – 1 | font's `beamSpacing` (Bravura 0.25, Finale Maestro 0.75) | 5 | neither |
| Beam reduction on smaller staves | `:beam-reduction-on-smaller-staves` | slider | 0 – 1 | 0.38 | 5 | neither |

### Rests

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Measure rest: extra space | `:measure-rest-extra-space` | slider | 0 – 3 | 0 | 2 | notes and breaks |
| Measure rest: padding | `:measure-rest-padding` | slider | 0 – 2 | 0 | 2 | notes and breaks |

### Tuplets

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Tuplet number shown as | `:tuplet-number-shown-as` | menu | `:nothing`, `:number`, `:ratio`, `:ratio-and-note-value`, `:ratio-and-both-note-values` | `:number` | 5 | neither |
| Tuplet number height | `:tuplet-number-height` | slider | 0.6 – 2 | 1.1 | 5 | neither |
| Tuplet note value height | `:tuplet-note-value-height` | slider | 1 – 2.5, × the number's height | 1.6 | 5 | neither |
| Tuplet colon distance | `:tuplet-colon-distance` | slider | 0 – 0.5, × the number's height | 0.13 | 5 | neither |
| Tuplet note value distance from the digit | `:tuplet-note-value-distance-from-digit` | slider | 0 – 0.5, × the number's height | 0.19 | 5 | neither |
| Tuplet number distance from the beam | `:tuplet-number-distance-from-beam` | slider | 0 – 2 | 0.5 | 5 | neither |
| Tuplet bracket shown | `:tuplet-bracket-shown` | menu | `:where-no-beam-shows-the-group`, `:always`, `:never` | `:where-no-beam-shows-the-group` | 5 | neither |
| Tuplet bracket: thickness | `:tuplet-bracket-thickness` | slider | 0.01 – 0.3 | font's `tupletBracketThickness` (Bravura 0.16) | 5 | neither |
| Tuplet bracket distance from the stems | `:tuplet-bracket-distance-from-stems` | slider | 0 – 2 | 0.4 | 5 | neither |
| Tuplet bracket overhang | `:tuplet-bracket-overhang` | slider | 0 – 1 | 0.25 | 5 | neither |
| Tuplet bracket hook length | `:tuplet-bracket-hook-length` | slider | 0 – 1.5 | 0.7 | 5 | neither |
| Tuplet bracket distance from the number | `:tuplet-bracket-distance-from-number` | slider | 0 – 1 | 0.5 | 5 | neither |

### Ties

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Minimum tie length | `:minimum-tie-length` † | slider | 0 – 2 | 1 | 2 | notes and breaks |
| Minimum tie length at a system's start | `:minimum-tie-length-at-system-start` † | slider | 0 – 3 | 1.5 | 2 | notes and breaks |

### Numbering

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Numeral form | `:numbering-form` ✓ | menu | `:arabic`, `:roman` | `:arabic` | 5 | neither |
| Placement | `:numbering-placement` ✓ | menu | `:precede`, `:follow` | `:precede` | 5 | neither |
| Full stop | `:numbering-includes-full-stop?` ✓ | checkbox | `true`, `false` | `true` | 5 | neither |

### Playback

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Grace note base duration (ms) | `:grace-note-base-duration-ms` ✓ | number field | positive integers | 85 | 1 | notes and breaks |

### Advanced

| Label | Setting | Control | Legal values | Default | Stage | Can move |
| --- | --- | --- | --- | --- | --- | --- |
| Maximum lookahead (measures) | `:max-lookahead-measures` ✓ | number field | positive integers | 50 | – | – |

## References

### Related ADRs
- [ADR-0001: Frontend-Backend Separation](0001-Frontend-Backend-Separation.md) - Architectural boundaries maintained by settings-in-piece-data approach
- [ADR-0008: Vector Path Descriptors](0008-VPDs.md) - VPD integration providing uniform access patterns
- [ADR-0015: Undo and Redo](0015-Undo-and-Redo.md) - Establishes that backend has no application settings, only piece data
- [ADR-0031: Frontend Event-Driven Architecture](0031-Frontend-Event-Driven-Architecture.md) - How a settings write reaches other clients: `:piece-structure-changed` delivered to that piece's subscribers, and why no separate per-setting event exists
- [ADR-0043: Frontend Settings](0043-Frontend-Settings.md) - Companion system for global application preferences (frontend-only); borrows validation patterns from this ADR
- [ADR-0053: The Piece Window and Piece Preferences](0053-Piece-Window-and-Piece-Preferences.md) - The Piece Preferences window presents these piece settings (§6)
- [ADR-0054: Automatic Semantic Naming and Numbering of Musicians and Instruments](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md) - Declares three numeral piece settings (form, placement, full stop) that compose a stored number into its displayed label

### Technical Dependencies
- **Methodical**: Multimethod system providing polymorphic dispatch foundation
- **STM**: Transaction system for coordinated updates across entity hierarchy
- **VPD System**: Path descriptor system enabling uniform access patterns
- **Integrant**: Component system managing piece lifecycle and references

### Code References
- `shared/src/main/clojure/ooloi/shared/ops/access.clj`: Settings implementation including `defsetting` macro, validation logic, and helper functions
- `shared/src/main/clojure/ooloi/shared/models/core.clj`: VPD wrapper macros and dispatch generation
- `shared/test/clojure/ooloi/shared/ops/access_test.clj`: Comprehensive test coverage including validation scenarios

## Notes

This architecture decision establishes the foundation for comprehensive configuration management within Ooloi's piece data while maintaining the storage efficiency critical for large musical compositions and ensuring data integrity through declarative validation.

The approach leverages existing architectural patterns rather than introducing new abstractions, ensuring consistency with established development practices and performance characteristics.

The settings system applies exclusively to piece data entities, maintaining the clear separation established by ADR-0015 between musical content (backend responsibility) and application preferences (frontend responsibility).

The validation system eliminates the verbose pattern of separate validation functions and :around methods, replacing it with inline declarative validation that makes constraints explicit and discoverable. This reduces code volume while improving clarity and maintainability.

Future enhancements may include:
- Plugin-defined settings for extensible customization
- Advanced validation combinators for complex constraints
- Settings migration tools for version compatibility
- Advanced default value inheritance patterns
- Settings export/import for user preference management
- Validation error recovery and suggestion mechanisms

The implementation should prioritize storage efficiency monitoring, validation performance testing, and comprehensive testing to validate the approach's effectiveness for large-scale musical compositions.
