# ADR-0055: Horizontal Spacing

## Status

Accepted

The architecture is decided: the forms in which horizontal engraving rules reach Stage 3, what Stages 1 and 2 compute and in which form, and the invariants that hold between them. Values and several policies are open. Each is an entry in [Open Items](#open-items), which is amended in place as [the exploration](#the-exploration) settles it. One open item reaches beyond values: a stretchability per class of gap would change ADR-0037's interface ([H11](#h11-elasticity-by-gap-class)). The material that differs at a break, once H10, is specified by [ADR-0058](0058-Variants-at-a-Break.md).

![Ledger lines and accidentals from outline profiles: sharps, flats and naturals](../img/hegazy-gourlay/ledger-outlines-mixed.gif)

*Ledger lines and accidentals from outline profiles, as a bar of chromatic sixteenths with sharps, flats and naturals is dragged from its tightest to loose and back. The springs place the notes, and ledger lines give way on both sides of every accidental as far as its ink requires. Minimum protrusion 0.16 on both sides; the accidental tight to its notehead; stays nearer its own note on, at k = 1. A conceptual model, not rendered by Ooloi: Bravura's glyphs, drawn from the font's outlines, its outline profiles and its engraving defaults are real; the clearances, the opening width and the duration widths are placeholders.*

## Table of Contents

- [Context](#context)
  - [Scope](#scope)
  - [What Horizontal Spacing Must Achieve](#what-horizontal-spacing-must-achieve)
  - [How Engravers Reason](#how-engravers-reason)
  - [Sources of Truth](#sources-of-truth)
- [Decision](#decision)
  - [The Four Forms](#the-four-forms)
  - [Stages 1 and 2](#stages-1-and-2)
  - [Atoms and Contours](#atoms-and-contours)
  - [The Raster and Gap Classes](#the-raster-and-gap-classes)
  - [The Bar Boundary](#the-bar-boundary)
  - [Ideal Widths](#ideal-widths)
  - [Blocking Widths](#blocking-widths)
  - [Constraints Spanning Several Columns](#constraints-spanning-several-columns)
  - [Formatter Conditions and Plugins](#formatter-conditions-and-plugins)
  - [Variants at a Break](#variants-at-a-break)
  - [Elasticity by Gap Class](#elasticity-by-gap-class)
  - [Spacing Settings](#spacing-settings)
    - [Minimum Protrusion](#minimum-protrusion)
    - [Opening Width](#opening-width)
    - [Accidentals in Parentheses](#accidentals-in-parentheses)
    - [The Stretch Weight](#the-stretch-weight)
    - [The Space Around a Barline](#the-space-around-a-barline)
    - [Barlines](#barlines)
    - [Accidental Position](#accidental-position)
    - [Stays Nearer Its Own Note](#stays-nearer-its-own-note)
    - [Notehead Scale](#notehead-scale)
  - [User Inputs](#user-inputs)
  - [Inspection](#inspection)
  - [Invariants and Property Tests](#invariants-and-property-tests)
- [The Exploration](#the-exploration)
- [Open Items](#open-items)
- [Consequences](#consequences)
- [Alternatives Considered](#alternatives-considered)
- [Prior Art](#prior-art)
- [References](#references)

## Context

### Scope

[ADR-0028](0028-Hierarchical-Rendering-Pipeline.md) defines the six-stage rendering pipeline. [ADR-0037](0037-Measure-Distribution-Optimization.md) begins where Stage 3 receives each measure stack's interior and each barline's records ([ADR-0058](0058-Variants-at-a-Break.md)). It treats every gap between neighbouring columns as a spring with an ideal width and a blocking width, fits the springs of each candidate system, chooses the breaks, and has Stage 4 fill each system through its gaps' springs.

This ADR specifies how Stages 1 and 2 produce those springs from the music: what an atom's horizontal geometry is, how columns and gaps are formed, how each gap's ideal and blocking widths are derived, which rules become constraints spanning several columns, and the geometry and springs from which the material that differs at a break is computed. It ends at ADR-0037's [Interface Contract](0037-Measure-Distribution-Optimization.md#interface-contract) and at [ADR-0058](0058-Variants-at-a-Break.md), which specifies the variants at a break as barline records, and does not restate the model beyond them.

Read first, in ADR-0037: [Gaps as Springs](0037-Measure-Distribution-Optimization.md#gaps-as-springs), [Interface Contract](0037-Measure-Distribution-Optimization.md#interface-contract), [Constraints Spanning Several Columns](0037-Measure-Distribution-Optimization.md#constraints-spanning-several-columns), and its [design principle](0037-Measure-Distribution-Optimization.md#design-principle-no-engraving-rules-after-stage-2): Stages 3 and 4 contain no engraving rules, and every rule about horizontal space reaches them as an ideal width, a blocking width, a constraint spanning several columns or a variant at a break. This ADR is where those rules live.

Terms used throughout:

- **Atom**: everything at one rhythmic position in one stave that moves as a unit ([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md)): the noteheads of every voice at that onset, their stems and flags, accidentals, dots, articulations and the like. Its geometry is relative to its **origin**.
- **Column**: a position in a measure stack at which any stave has an atom, or which material without duration occupies, such as a barline.
- **Gap**: the space between two neighbouring columns of a stack; a spring in ADR-0037's sense, with an **ideal width** `w` and a **blocking width** `b`.
- **Adjustment ratio** `r`, **stretchability** `σ`, **ordinary**, **prestretched**, **kink**, **fixed space**: as in ADR-0037.
- **Minimum form**: the least horizontal extent an element can acceptably take, held in its atom's contour when its comfortable form is wider ([Atoms and Contours](#atoms-and-contours)).
- **Stave space**: the unit of every width in this ADR, at the system's stave size. All widths are exact rationals.

### What Horizontal Spacing Must Achieve

Spacing must reflect duration, but not in proportion to it. A whole note does not take four times the space of a quarter: linear spacing opens gaps so wide that the eye loses the line, and equal spacing destroys the rhythm the notation exists to show. Engraving practice grows the space by a step for each doubling of duration, a roughly logarithmic relationship. A half note is not twice a quarter; it is a different kind of event, and its space has to say so. Whether the step is a constant amount or a constant factor is part of [H1](#h1-the-duration-table).

The symbols are physical. Noteheads, stems, accidentals, dots and articulations have extent, and no two may collide. Legibility needs more than the absence of collision: notation can be collision-free and still too cramped to read. And an accidental must belong unmistakably to its note.

When spacing fails, it fails in specific ways. A note carrying an accidental looks late, because the accidental was given room at the note's expense. An accidental drifts toward the previous note, and which note it belongs to becomes ambiguous. Dense passages collapse into clusters. None of this is cosmetic: spacing is how a reader sees the rhythm.

The literature describes results, not procedures. Gould (2011) and Ross (1970) record proportions, clearances and conventional arrangements, but no algorithm; font geometry, kerning, extreme durations and dotted values are left to the engraver's judgement. A program has to make explicit what the tradition leaves tacit, and fitting the result to the width of a system is a further problem, which ADR-0037 solves.

### How Engravers Reason

Before measuring anything, an engraver makes a few judgements that govern everything after. They are seldom stated, but they can be read from engraved music. This ADR formalises them. Where a claim about practice is untested, it is marked as a hypothesis for [the exploration](#the-exploration).

1. **The dominant rhythmic value.** A passage has a prevailing pulse, in quarters or eighths or sixteenths, around which it is read; it sets the visual tempo of the page. Here it is the anchoring duration of the duration table ([H2](#h2-the-anchoring-duration)).
2. **A comfortable norm.** The engraver imagines the passage as it would look if nothing were tight and nothing forced. It is neither a minimum nor the result of a constraint, but the reference against which every later compromise is judged. Here it is each gap's ideal width, the rest length of its spring.
3. **Hierarchy.** Long values read as anchors and short values as motion. This is why spacing grows more slowly than duration. Here it is the shape of the duration table ([H1](#h1-the-duration-table)).
4. **Physical reality intrudes.** Accidentals, dots, ledger lines and articulations may need more room than the norm gives, or limit how far it can be compressed, and the compromise is negotiated from the norm. Here it is the blocking width, and the springs of ADR-0037.
5. **Sacrifice locally; keep the hierarchy as long as possible.** When space is short, the engraver compresses where it costs least and flattens the spacing uniformly only under severe constraint. *Hypothesis.* How compression is shared is ADR-0037's [fitting rule](0037-Measure-Distribution-Optimization.md#fitting-rules); whether the hierarchy the eye reads is the distance between notes or the white space between them is open ([H16](#h16-distance-or-white-space)); whether a bar's long values should give room to its very short ones is [H18](#h18-locality-within-a-bar).
6. **Connecting elements adapt.** Slurs, ties and beams are drawn to the spacing; they do not determine it. Here, Stage 5 places elements within the space Stage 4 gives and never changes note spacing ([ADR-0013](0013-Slur-Formatting.md)). Anything an element needs horizontally is declared before Stage 3.
7. **Small things give way first.** In a tight passage the engraver shortens ledger lines and tucks accidentals closer to their notes before giving up the rhythm; in a loose one they take their comfortable forms. Shortened ledger lines are documented practice; how far accidentals give way is a *hypothesis*. Here it is the minimum form, held in the contour, which Stage 5 expands into whatever space the system has been given ([Atoms and Contours](#atoms-and-contours)).

### Sources of Truth

Three authorities answer different questions:

- **SMuFL metadata**: can this exist without collision? The outlines ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md)), bounding boxes and anchors of the font that supplies each glyph ([ADR-0006](0006-SMuFL.md), [ADR-0047](0047-Font-Management.md)), read as exact rationals. Engraving values such as stave line thickness and stem width are piece settings, not font properties (ADR-0047 §Per-Font Metadata).
- **The engraving literature**, Gould (2011) and Ross (1970): would this be considered correct engraving? Proportions, clearances and conventions. Values recorded from them here are provisional until verified against the books, with page references ([H15](#h15-verification-against-gould-and-ross)).
- **Printed editions in the plate-engraving tradition**: does it look as engravers made it? They are the arbiter wherever the first two leave a choice ([The Exploration](#the-exploration)). The output of other notation programs is not a reference.

Collision-free but cramped is unprofessional; well proportioned but colliding is impossible. Both must hold.

## Decision

### The Four Forms

Every horizontal rule takes one of four forms, each produced before Stage 3:

| Form | What it carries | Produced in | Specified in |
|---|---|---|---|
| Ideal width | Duration, through the duration table, with optical corrections; after a barline, the standard distance, raised as far as the ink before the note requires; after a breath mark or caesura, an ideal clearance | Stage 1 (rhythm, atoms), Stage 2 (per gap) | [Ideal Widths](#ideal-widths), [The Raster and Gap Classes](#the-raster-and-gap-classes), [The Space Around a Barline](#the-space-around-a-barline) |
| Blocking width | The distance between neighbouring atoms' contours with minimum clearances, the largest across the staves | Stage 1 (contours), Stage 2 (per gap) | [Atoms and Contours](#atoms-and-contours), [Blocking Widths](#blocking-widths) |
| Constraint spanning several columns | A minimum distance over several gaps | Declared in Stage 1 or formed in Stage 2; reduced in Stage 2 | [Constraints Spanning Several Columns](#constraints-spanning-several-columns) |
| Variant at a break | Material that differs where a system starts or ends, or exists only mid-system: a barline's three records | Before Stage 3 | [The Bar Boundary](#the-bar-boundary), [ADR-0058](0058-Variants-at-a-Break.md) |

Elasticity is not a fifth form: it is a parameter of ADR-0037's model, which may differ by class of gap ([Elasticity by Gap Class](#elasticity-by-gap-class)). Nor is a minimum form: it is how an element enters the contour, and so the blocking width, when it can be drawn tighter than it would like to be ([Atoms and Contours](#atoms-and-contours)). User interventions enter in one of the four forms ([User Inputs](#user-inputs)). A horizontal rule that fits none of them is a design problem to be resolved here, not a pass to be added after Stage 2.

### Stages 1 and 2

**Stage 1** runs per measure, in parallel, and is cached by content ([ADR-0029](0029-Global-Hash-Consing.md)). It does the heavy geometric work and no spacing arithmetic. It:

- resolves column assembly and forms atoms ([Atoms and Contours](#atoms-and-contours));
- computes each atom's origin and contours, and the attachment points and contours of material without duration;
- records, for each element with a minimum form, both its minimum and its comfortable form; the contour holds the minimum ([Atoms and Contours](#atoms-and-contours));
- records each stave's rhythm: every note and rest, with its onset and duration as exact rationals, tuplets and dots included;
- records what the correction for opposite stems needs: stem directions and the notes' positions on the stave;
- declares, as geometry, the constraints spanning several columns that its own content implies: which atoms or glyphs, and of what kind (ties, lyrics, elements that reserve room, plugin reservations);
- supplies, for every atom that can stand first in a system, its system-start contour, which holds courtesy accidentals for tied-to notes, and the minimum forms of continuations ending at it, tie continuations and glissando ends ([ADR-0058](0058-Variants-at-a-Break.md#the-approach-to-the-music-is-a-spring)); and the geometry of its closing barline both as it ends a system and as it stands mid-system, including a start repeat that a break moves to the next system's start ([The Bar Boundary](#the-bar-boundary)).

Stage 1's results depend on the measure's content, the fonts that supply its glyphs and the settings that change glyph geometry, such as the minimum protrusions of ledger lines ([Minimum Protrusion](#minimum-protrusion)). They never depend on the duration table, the anchoring duration, the clearances, spacing distances such as the minimum tie length or the barline's distances, `σ`, the floor `ε`, or anything in another measure, with one exception: a measure draws before its closing barline a clef change that takes effect at the start of the next measure, so it reads the clef the next measure begins with, and that clef is part of its cache key ([The Bar Boundary](#the-bar-boundary)). That is what keeps Stage 1 parallel, and its caches valid when any spacing parameter changes.

**Stage 2** runs per measure stack, in two steps. First, for each stack, it:

1. merges the staves' onsets into the raster of columns and forms the gaps, the first stack's leading gap in its system-start form, its only one, from the preamble table's entry for the clefs and keys it begins with ([The Raster and Gap Classes](#the-raster-and-gap-classes), [Constraints Spanning Several Columns](#constraints-spanning-several-columns));
2. computes each gap's ideal width ([Ideal Widths](#ideal-widths));
3. computes each gap's blocking width, forms the constraints between atoms of one stave that are not neighbours, and turns the constraints Stage 1 declared into distances ([Blocking Widths](#blocking-widths), [Constraints Spanning Several Columns](#constraints-spanning-several-columns));
4. applies measure-width overrides, those set by barline drags among them ([ADR-0037](0037-Measure-Distribution-Optimization.md#editorial-control-mechanisms), [User Inputs](#user-inputs));
5. reduces the constraints that lie within the stack, by ADR-0037's procedure.

Then, across neighbouring stacks, it:

6. reduces the constraints that cross a barline, over the gaps of every stack they span;
7. builds the preamble table, and computes every other leading gap's system-start form, with what a measure rest needs ([Constraints Spanning Several Columns](#constraints-spanning-several-columns)), and each postamble block, from Stage 1's geometry ([ADR-0058](0058-Variants-at-a-Break.md#where-the-records-are-computed));
8. applies the user's column transfers, and the transfers barline drags make between neighbouring stacks ([User Inputs](#user-inputs));
9. groups the springs into each stack's interior and each barline's three records for Stage 3 ([ADR-0058](0058-Variants-at-a-Break.md#what-stage-3-receives)), and keeps every gap's `w` and `b`, and its stretch weight `s` ([The Stretch Weight](#the-stretch-weight)), with their provenance, for Stage 4 and for [inspection](#inspection).

**Provenance.** For every blocking width, Stage 2 records what set it: the stave or row of text, the ink that meets and the clearance that applied, or the constraint spanning several columns that raised it, with its `r_D`: under compression the ratio of Stage 4's proportional placement at which the constraint binds, which depends on its gaps alone, and which an inspection of a laid-out system shows as the system's priced ratio at which Stage 4 reaches it, so that it reads against the ratio of the system ([ADR-0037](0037-Measure-Distribution-Optimization.md#constraints-spanning-several-columns)). For every ideal width it records how it was formed: the table entries it lies between, the controlling duration, each optical correction, and any transfer. Nothing in the pipeline reads provenance, so it changes no width (Invariant 9).

Beyond its own stack, Stage 2 reads only finished output of earlier work: the anchoring duration, where it is derived from the music ([H2](#h2-the-anchoring-duration)); the previous stack's closing barline, where the leading gap begins and whose start repeat the next system's start record holds at a break ([The Bar Boundary](#the-bar-boundary)); the clefs and keys in force at each measure, for the preamble table; and, in its second step, the first step's gaps of the stacks a constraint spans. All are forward dependencies; nothing flows back.

A change to the duration table, the anchoring duration, the clearances, a spacing distance or `σ` re-runs Stage 2 and Stage 3. It re-runs no Stage 1 geometry. A change to a setting read only for the stretch weights, such as the floor `ε` or the stretch of the space after a barline, re-runs only Stage 2's stretch weights and the stages from Stage 4 on: it changes no record, so it never re-runs Stage 3 and never moves a system break.

### Atoms and Contours

**Column assembly.** Before any spacing, Stage 1 resolves the horizontal arrangement within each atom:

- seconds within a chord, displaced to the other side of the stem, the displaced head overlapping the stem by half the stem's thickness, a constant that follows the font through the stem;
- voices at the same onset whose noteheads would collide, offset or, at a unison where the noteheads allow, shared;
- stacked accidentals;
- dots, aligned, a rest's after its ink at their own height, on the outline profiles;
- arpeggio signs;
- articulations, on their side;
- clef, key and time signature changes, before the note that follows them ([The Space Around a Barline](#the-space-around-a-barline)).

All of it is local to one atom in one stave, which is why it belongs to Stage 1 and runs in parallel. The rules are engraving rules ([H5](#h5-column-assembly)). This ADR fixes only where they run and what they produce: the atom's geometry, and from it its contours.

**Origins.** Springs attach at origins ([ADR-0037](0037-Measure-Distribution-Optimization.md#gaps-as-springs), after Hegazy and Gourlay), so an origin is the point the rhythm aligns.

- A note atom's origin is the left edge of its principal notehead column: the noteheads where an undisplaced note would sit, on the stem's normal side (left of an up-stem, right of a down-stem; for a stemless chord, the side its stem would take). Where voices at one onset are offset, it is the principal column of the voice that is not displaced; column assembly decides which that is ([H5](#h5-column-assembly)).
- A rest's origin is the left edge of the rest.
- Material without duration that forms a column, a barline, a breath mark or a caesura, has two attachment points: the left and right edges of its ink. Its own width is a gap of fixed space between them, in ADR-0037's sense: a gap of zero ideal width, which never stretches or shrinks. A barline's thickness, for example, is fixed space within the stack that owns the barline. A clef, key or time signature change forms no column: it is ink before the column that follows it, as an accidental is ([The Space Around a Barline](#the-space-around-a-barline)).

**Contours.** Each atom has a left and a right profile. For every horizontal band of height, the profiles give the leftmost and the rightmost ink in that band, relative to the origin.

- Profiles come from the glyphs’ outlines, read from the font files and frozen as data ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md)), with stems and ledger lines as rectangles from engraving values.
- SMuFL’s cut-outs are a cross-check at registration and a statement of the designer’s intent ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md#smufl-cut-outs)).
- Ink is compared as ink, whatever glyph it comes from. A contour keeps apart only the ink a rule names: noteheads, rests and dots, for rhythmic order, and ledger lines and accidentals, which meet within a vertical reach of their own, by default only in the line's own band ([Blocking Widths](#blocking-widths)).
- Profiles are step functions with rational breakpoints.
- An atom in a stave drawn at reduced size contributes profiles scaled by that stave's size.
- An element with a minimum form contributes its minimum form ([What Stage 5 may change](#atoms-and-contours), below).
- **The system-start contour.** An atom that can stand first in a system has a second contour for that position, which holds the courtesy accidentals a tied-to note shows there as ink before its origin. Stage 2 reads it only for the leading gap's system-start form ([ADR-0058](0058-Variants-at-a-Break.md#the-approach-to-the-music-is-a-spring)).
- **Openings.** Before Stage 1 builds an atom’s contours, it fills every opening in a glyph’s profile whose mouth is narrower than the opening width `h`, measured along the band axis: a closing of the step function, which fills a notch to the level of its lips. Openings at least `h` wide remain for tucking ([Opening Width](#opening-width)).

Contours replace ADR-0028's four-directional extents. A box overstates the blocking width wherever a glyph's corner is empty: the notch of an accidental, the open side of a flag, a displaced notehead. A box with cut-outs still overstates it elsewhere ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md), Figures 1 and 3). Each overstatement makes a gap prestretched that need not be, and the spacing turns irregular for geometry no reader sees. LilyPond computes the minimum distance between neighbouring columns from horizontal skylines, profiles of the same kind, built from glyph outlines (`lily/stencil-integral.cc`), as Ooloi’s profiles are ([Prior Art](#prior-art)).

**Ledger lines** are part of the atom and its contours. The full extension `E` sets how far a ledger line projects beyond its notehead. It is a piece setting, into which a font's `legerLineExtension` can be imported ([ADR-0047](0047-Font-Management.md#per-font-metadata)); Bravura's is 0.4 stave spaces on each side, so a ledger line under a black notehead 1.18 stave spaces wide is 1.98 wide. At close spacing the ledger lines of neighbouring notes would touch, and engravers shorten them. A ledger line therefore has a minimum form, the shortest acceptable ledger line, which the minimum protrusions set ([Minimum Protrusion](#minimum-protrusion)) and from which the blocking width is computed; Stage 5 lengthens it into the space Stage 4 gives, up to its full extension ([H6](#h6-ledger-lines)).

**Immutability.** Atoms are cached with their contours. Stage 4 positions them; Stage 5 adjusts elements to the space Stage 4 gives and never moves an atom or a column. It may adjust geometry the earlier stages produced, such as a stem length, an articulation's offset, an accidental's distance from its notehead or a ledger line's length, within ranges the atom declares in Stage 1, in one bounded pass that is not recursive and never moves the rhythmic raster ([ADR-0013](0013-Slur-Formatting.md#the-pipeline-is-one-way-and-what-stage-5-may-change)). Every such adjustment is an offset, Stage 5's own output applied to the atom when it is drawn, so the cached atom is never modified ([ADR-0013](0013-Slur-Formatting.md#modifications-are-offsets)).

**What Stage 5 may change.** No column moves after Stage 4, so every horizontal adjustment Stage 5 makes is of one of three kinds, and each element's formatter declares which applies to it ([Formatter Conditions and Plugins](#formatter-conditions-and-plugins)):

- **Within a reserved envelope.** An adjustment bounded by a declared range stays, band by band, within the horizontal extent Stage 1's contours reserved for it. The contour reserves the envelope of the range: for a stem, every height its tip and any flag can reach; for an articulation, every position it can take.
- **From a minimum form into given space.** An element whose comfortable form is wider than the least it can acceptably take declares both. Its contour holds the minimum form, so the blocking widths reflect what the music needs at its tightest. Stage 5 expands it toward its comfortable form only into space Stage 4 has given, checked against everything already placed. A tight system gets the minimum form and a loose one the comfortable form, and nothing flows back. Ledger lines are of this kind, lengthening toward their full extension, and so is an accidental taking its comfortable distance from its notehead where the system leaves room and the accidental position allows it ([Accidental Position](#accidental-position)). The minimum and comfortable forms are geometry, set by column assembly, glyph metrics and the settings that change an atom's geometry, the vertical clearance among them, never by the other clearances or any other spacing parameter, so Stage 1 stays independent of the spacing parameters (Invariant 4).
- **Into whatever room exists.** An element whose condition is loose, such as a text box, reserves nothing, and Stage 5 places it wherever the space allows, checked against everything already placed.

Where two expansions compete for the same space, as the ledger lines of neighbouring notes do, or an accidental and the previous note's ledger line, they share it by a fixed rule, so the result is deterministic whatever order Stage 5 meets them in: equal shares, except that between an accidental with its own ledger lines and the previous note's ledger lines facing it the accidental position decides ([H22](#h22-minimum-forms), [Accidental Position](#accidental-position)).

This is not an exception to the rule that no column moves: a minimum form never asks for room, it only takes room the springs have already given. A tight system loses nothing it needed, and a loose one gains the comfortable forms without a pass back to Stage 3.

Stage 1 can reserve envelopes and minimum forms only if the declared ranges and forms are available to it, which is a requirement on the Slur and Tie Geometry ADR and on the beaming ADR.

### The Raster and Gap Classes

**Columns.** Stage 2 merges every stave's onsets into one ordered sequence of rational positions; each distinct onset is a column, tuplets exact. Barlines, breath marks and caesuras, material without duration that occupies horizontal space, also form columns. Such a column may share an onset with a note column, as a breath mark does with the note after it; it then comes first. A clef, key or time signature change forms no column: it belongs to the column that follows it, as ink before that column's atom in its stave ([The Space Around a Barline](#the-space-around-a-barline)). Columns and the ink of changes that share an onset come in a fixed order, provisionally a breath mark or caesura, then a clef change, then a key and a time signature change, then any grace notes, then the note column, though a clef change may instead follow the grace notes ([H19](#h19-order-of-kinds-at-one-onset)). Whether grace notes form columns of their own is [H7](#h7-grace-notes).

**Gaps** run from one column's right attachment point (for an atom, its origin) to the next column's origin or left attachment point. Each gap has a **class**, given by the columns at its ends, which decides how its widths are derived:

- **A gap leaving a column with duration** carries that column's duration space, up to the next column with a later onset ([Ideal Widths](#ideal-widths)). A bar's last note has its space up to the barline, which belongs to its measure ([The Space Around a Barline](#the-space-around-a-barline)). The gap's blocking width comes from the contours ([Blocking Widths](#blocking-widths)).
- **A gap leaving a barline** runs from its right attachment point to the next origin, and the barline's settings give its widths: an ideal width of the standard distance to the origin, raised only as far as the ink before the origin requires, and a blocking width from the least distances ([The Space Around a Barline](#the-space-around-a-barline)).
- **A gap leaving a breath mark or a caesura** runs from its right attachment point to the next origin. Its ideal width is the contour distance with the ideal clearance after a breath mark or caesura, and its blocking width the contour distance with the clearance between ink and ink ([H4](#h4-clearances)).
- **Columns at different onsets may meet in different staves.** Where no stave has atoms at both ends of a gap, only the constraints spanning it give it a blocking width, and it may be 0: at full compression, which a page shows only in extreme circumstances ([The Space Around a Barline](#the-space-around-a-barline)), notes that are not simultaneous may stand at one place. Within a stave, rhythmic order keeps every pair of onsets apart ([Blocking Widths](#blocking-widths)). No floor keeps such columns apart: full compression is extreme, the rhythm can no longer be seen there, and room added at it would serve only a reading of it as an ordinary compression.
- **The class also selects the gap's elasticity** ([Elasticity by Gap Class](#elasticity-by-gap-class)).

**Staves are compared only with themselves.** A contour meets only contours of the same stave, or of the same row of text, such as a lyric line or a line of dynamics. Material that crosses between staves contributes to the contours of every stave it reaches; Stage 1 records its geometry with its measure, and Stage 2 assigns it to the staves.

**Measure rests** are not on the raster. A stave whose measure holds no note shows a measure rest, a whole rest in every time signature, and has no column in the measure. Where no stave holds a note, the measure has one column, at its start, whose controlling duration is the measure's length, the time signature's in force; every stave's measure rest spans the measure from where its leading gap begins, and nothing else keeps the closing barline from the column. The rest constrains the stave's whole span of the measure, across every gap of the stack from where the measure's leading gap begins to its closing barline. Its distance is its least width: the rest's own width, the duration space of the measure's length, an extra space, and a padding on each side. These are by default 0, so that a measure holding only rests keeps the space of its rhythmic value; they are read in Stage 2. Stage 5 places the rest centred in the space its measure has been given. How the constraint meets the leading gap's two forms is under [Constraints Spanning Several Columns](#constraints-spanning-several-columns); the width of a multi-measure rest is [H13](#h13-multi-measure-rests).

### The Bar Boundary

Material at a barline has up to three forms, as a discretionary break in TeX has: what is printed mid-system, what ends a system there, and what starts the next. [ADR-0058](0058-Variants-at-a-Break.md#every-barline-is-a-discretionary-break) gives every barline a record for each: `mid[k]` where no break falls, `end[k]` where a system ends and `start[k]` where one starts. Everything else at a barline belongs to a measure in every form:

- **A stack owns its closing barline**, of whatever kind, in the form it takes at a system's end: the gap from its last column to the barline, and the barline's own width as fixed space. Every measure has one, and it is part of the measure's width wherever the measure falls, so the postamble reserves nothing for it. No barline is wider at a system's end than mid-system, and the last note lends the barline the same share of its space wherever the measure falls ([The Space Around a Barline](#the-space-around-a-barline)). The last measure of a piece, and often of a section, ends with a final or a double barline, but that is the measure's own barline, the same wherever the measure falls.
- **What a barline that starts a section adds mid-system is no-break material.** A combined repeat `:||:` ends a system as its end part, and a start repeat, a reverse final or a winged start repeat at the boundary as a plain barline. The start part, which mid-system stands at the boundary, is no-break material of that boundary: fixed space in `mid[k]`, counted only when the boundary falls inside a system. At a break it moves to the start of the next system, into the rigid row of `start[k]` ([ADR-0058](0058-Variants-at-a-Break.md#the-blocks-are-rigid)). Where a key or time change takes effect at the boundary, the start part stands after the change mid-system too, in the rigid row after the barline, as it does at a system start, unless a setting keeps a repeat whole and puts the change after it ([Barlines](#barlines)).
- **A stack owns its leading gap**, from the previous stack's closing barline (its right attachment point) to the stack's first column. Stage 2 reads that barline's type and contour from the previous stack's Stage 1 output. The gap has a mid-system and a system-start form, and [ADR-0058](0058-Variants-at-a-Break.md#every-barline-is-a-discretionary-break) groups both with the barline before the stack, in its records, because that is where they differ; the stack owns the gap all the same.
- **Changes at a boundary belong to measures.** A clef change that takes effect at the start of a measure is drawn before the barline by the measure before it, which includes it on examining the next measure; at a system's end it is the cautionary clef, the same glyph. A key or time signature change is drawn after the barline by the measure it begins. It belongs to that measure, and takes a form for each position, all in the records of the barline before it ([ADR-0058](0058-Variants-at-a-Break.md#every-barline-is-a-discretionary-break)): mid-system, the rigid row after the barline in `mid[k]`; at a system's end, the cautionary key and time signatures of the postamble block in `end[k]`; at the next system's start, the new key in the preamble block, from the preamble table, and a new time signature in the row after it, in `start[k]`.
- **At a system start there is no barline before the stack.** The preamble block and the row after it stand in its place, in `start[k]`, and the leading gap's system-start form runs from their right edge, which is a wall ([ADR-0058](0058-Variants-at-a-Break.md#the-blocks-are-rigid)).

A key change's cancellation naturals stand with it mid-system and in the postamble, never at a system start. A final barline ends a movement, and so does any other barline the user marks as the end of one ([ADR-0059 §The End of a Movement](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#the-end-of-a-movement)): a change taking effect after it has no cautionary at a system's end, and a key change there cancels nothing ([ADR-0058](0058-Variants-at-a-Break.md#every-barline-is-a-discretionary-break)).

### Ideal Widths

**The duration table** is a setting of the piece, the Spacing table ([ADR-0016](0016-Settings.md#spacing)): a sorted map from the duration ratio `ρ = d / d_ref` to a width in stave spaces, both rationals.

- Between entries, the width is linear in `ρ`; beyond the first and last entries, it is their value.
- Entries may sit at any duration, dotted and tuplet values included, so a value can be set by measurement wherever it matters. Elsewhere, interpolation supplies it.
- Every positive rational duration therefore has an ideal width, exact and identical on every platform. No logarithm is computed and no floating point is used ([ADR-0037](0037-Measure-Distribution-Optimization.md), exact arithmetic).
- No longer value has less room than a shorter one, and none has more in proportion to its duration (Invariant 3). A table that breaks either is refused.

Interpolating linearly between powers of two approximates a logarithmic table closely:

- **With a constant step of 1.2 stave spaces per doubling**, the largest difference is about 0.10 stave spaces (0.103), near 1.44 times a power of two. A dotted value, at 1.5 times, differs by 0.10.
- **Under a rule of √2 per doubling**, the largest difference is 1.8 per cent of the width: 0.06 between a quarter of 3.5 and a half.

An entry at the dotted value removes the difference wherever measurement shows it matters. The values themselves are [H1](#h1-the-duration-table).

**The anchoring duration** `d_ref` fixes where the table sits. A table is only a shape: how much more room a quarter gets than an eighth. Something has to fix its position in stave spaces, and since the table is indexed by `ρ`, changing `d_ref` moves every duration along it. How `d_ref` is set is [H2](#h2-the-anchoring-duration). Five things are decided now:

- It is set before Stage 2, from the music or by the user.
- It never depends on systems, which are chosen from the widths it produces.
- It may be derived from a reduction over Stage 1's output across a section or a piece, a forward dependency.
- It is a function of the piece alone: of the music, and of any value the user has pinned and any section the user has begun. It never depends on the value it had before an edit, so no rule with hysteresis sets it, and the layout stays a function of the piece ([ADR-0037](0037-Measure-Distribution-Optimization.md#layout-is-a-function-of-the-piece)).
- Where it changes, every stack that uses it is re-spaced, and ADR-0037's [re-optimisation after an edit](0037-Measure-Distribution-Optimization.md#exact-re-optimisation-after-an-edit) falls back to a full pass. The user may pin it, and may begin a new section with a value of its own.

**The controlling duration.** For a gap leaving a column `c` with duration, the controlling duration `d_ctrl` is the shortest duration among the notes and rests, in any stave of the stack, that sound at `c`: those beginning at or before `c` and ending after it. Grace notes are never among them, since their metric duration is zero; if they form columns of their own, those columns take their widths from a grace table ([H7](#h7-grace-notes)). With `c′` the next column with a later onset:

```
w = space(d_ctrl) × (t(c′) − t(c)) / d_ctrl  +  optical corrections
```

A long value therefore spans the shorter values sounding with it. Take a half note in one stave against a quarter and two eighths in another. The gaps are the quarter's space, then an eighth's, then an eighth's: with a quarter at 3.5 and an eighth at 2.5, the half spans 8.5 stave spaces, not the 5.0 it would have alone. In some combinations it spaces equal values unequally, which is [H17](#h17-the-controlling-duration-rule).

**Optical corrections** are additive adjustments to a gap's ideal width, for configurations the eye misjudges. There is one, for **opposite stems**. The eye sees the distance between stems as well as the distance between noteheads, so an up-stem followed by a down-stem looks too close, and a down-stem followed by an up-stem too far apart. The correction gives the first pair more space and the second less.

- **It is a setting, off by default.** Where stems point different ways, the noteheads and the stems cannot both be evenly spaced, and it is the noteheads that show the rhythm.
- **It applies only in a layout with one stave.** The illusion is local to a stave, but a correction moves a column that every stave of the layout shares, and would disturb the spacing of the others. A flute part has the correction, and so does the score of a piece for solo flute; a piano part and an orchestral score do not. A player who doubles changes instrument on the same stave, so a part for flute and piccolo has it too.
- **It is known from Stage 1's output.** Stage 1 records the stem directions and the notes' positions, and Stage 2 adds the correction to the gap between the two notes. It never depends on attachments (Invariant 2), nor on the length a stem is drawn with: Stage 5 decides a beamed stem's, and may adjust any other's ([ADR-0013](0013-Slur-Formatting.md)).

How large it is, is [H3](#h3-optical-corrections).

**A rest or a wide notehead has no correction.** The space that follows a note or a rest comes from durations alone, whatever the width of its sign. In Bravura an eighth rest is 0.19 stave spaces narrower than a black notehead and a whole note 0.51 wider; space that followed those widths would be uneven between equal durations, and would change with the font. What keeps a note from beginning before a wide sign ends is rhythmic order, which counts a rest as a notehead ([Blocking Widths](#blocking-widths)).

**Attachments never change duration space.** Accidentals, articulations, ledger lines and displaced noteheads change contours, and so blocking widths, never the ideal width of a gap leaving a column with duration, nor a controlling duration. The one exception is a measure's last gap: the barline's least distance at normal width keeps any ink clear of the barline, attachments included, and raises that gap's ideal width as far as this requires ([The Space Around a Barline](#the-space-around-a-barline), [H9](#h9-the-last-note-before-a-barline)). The gap after a barline is not duration space: its ideal width is the standard distance, raised only as far as the ink before the note requires. An accidental therefore takes room only when its gap's blocking width exceeds the width its spring gives at the system's ratio, and then exactly as much as the collision requires ([ADR-0037](0037-Measure-Distribution-Optimization.md#gaps-as-springs)). This is the engraver's rule, that everything belonging to a note fits within its allocation, made exact, and it is why a note with an accidental does not look late. A dot is different: it changes the duration, and with it the ideal width; its ink, like any other, changes only the contour.

```clojure
(defn duration-space
  "Ideal space, in stave spaces, for duration d under anchoring duration
   d-ref. table is a sorted map from ρ = d / d-ref to width, both rationals
   (house-style data, H1): linear in ρ between entries, the end values beyond
   them. Exact."
  [table d d-ref]
  (let [rho (/ d d-ref)
        [k0 v0] (first (rsubseq table <= rho))
        [k1 v1] (first (subseq table >= rho))]
    (cond
      (nil? k0) v1
      (nil? k1) v0
      (= k0 k1) v0
      :else (+ v0 (* (- rho k0) (/ (- v1 v0) (- k1 k0)))))))

(defn gap-ideal
  "Ideal width of the gap leaving a column with duration: the space of the
   controlling duration d-ctrl, in proportion to the time dt to the next
   column with a later onset, plus the gap's optical corrections (H3)."
  [table d-ref d-ctrl dt correction]
  (+ (* (duration-space table d-ctrl d-ref) (/ dt d-ctrl))
     correction))
```

### Blocking Widths

**Between two atoms of one stave at neighbouring columns**, the blocking width is the least distance between their origins at which no ink of the left atom comes nearer than the clearance between ink and ink to ink of the right atom at the same height. Bands of height count as meeting when they come within a vertical clearance of each other, so that ink at slightly different heights is still kept apart. Ink with a minimum form counts in that form. A ledger line and an accidental meet only where the accidental's ink comes within a vertical reach of the line's height: Stage 1 cuts the line against the accidental's outline and Stage 5 lengthens it into the room the springs give, so the vertical clearance between bands does not apply between them, and they keep a clearance of their own ([Minimum Protrusion](#minimum-protrusion), [H4](#h4-clearances)). The reach is 0 by default, so they meet only in the line's own band and a line can run in between a sharp's crossbars; raised, the accidental's ink above and below the line counts as well, and the line stops short of it.

**The vertical clearance** is a setting, one value for every sign, 0.1 by default, and it may go below 0. Stage 1 reads it between an accidental and the other ink of its own atom, Stage 2 between atoms. At 0 and above it is how far apart in height two signs may be and still meet. Below 0 it is how far one sign may reach past the edge of another and still slide under or over it: where the bottom edge of one overlaps the top edge of the other, the two meet only if they share more height than that, and then at every height they share. A sign whose top and bottom both lie within another's height stands beside it and always meets it, as a ledger line meets a stem; otherwise a sign lower than the value would pass through a taller one. The edges are each sign's own, so below 0 the signs of two atoms are compared pair by pair, never through a contour that joins several. An accidental always counts as beside its own notehead. A ledger line takes no value below 0 against other ink, or the next notehead could stand over the line's end, and nor does ink beside a barline ([The Space Around a Barline](#the-space-around-a-barline)).

**Rhythmic order.** Within a stave, a note's noteheads never begin before the previous note's noteheads and dots end: the right atom's noteheads keep a clearance from the left atom's noteheads and augmentation dots, at whatever height they stand. It is a rule of rhythmic order rather than of collision, so the vertical clearance plays no part in it, and a dotted note's dots count as part of its width. A rest counts as a notehead, its glyph the head and its dots its dots, on either side of the pair. Only the right atom's noteheads count: its accidental may still tuck under or over the left atom, as far as their contours allow. Ledger lines count in neither atom, since they reserve only their minimum forms. Like every distance between contours, it is a blocking width between neighbouring columns, and a constraint spanning several columns where other staves place columns between the two atoms ([Constraints Spanning Several Columns](#constraints-spanning-several-columns)). Its clearance is one value, whether a notehead or a dot ends the left atom ([H4](#h4-clearances)).

**Atoms that are not neighbours.** An atom's ink can reach past its neighbour where the neighbour has none at that height, as a high articulation can over a low note. For every atom, Stage 2 also constrains each earlier atom of the same stave whose right profile can still reach it past the atoms between. It walks back until none can. These are constraints spanning several columns.

**Clearances** are named by the situation they serve, in stave spaces, for legibility and not merely for avoiding collision ([H4](#h4-clearances)): between ink and ink, for every blocking width; between a ledger line and another note's accidental, which meet within the vertical reach between them; rhythmic order's; and, where a gap's ideal width is a clearance, the ideal clearance after a breath mark or caesura. Two further values complete them: the vertical clearance, and that vertical reach. None is keyed by the glyphs that meet: the outline profiles already say where each glyph's ink is, so a new symbol needs no entry.

**A gap's blocking width** is the largest over the staves, and rows of text, that have atoms at both of its columns, and 0 where none has. A stave with an atom at the left column and none at the right meets its next atom further on. That distance spans several gaps and is a constraint ([Constraints Spanning Several Columns](#constraints-spanning-several-columns)).

```clojure
(defn- ledger-and-accidental?
  "Whether one band is a ledger line's and the other an accidental's."
  [a b]
  (= #{:ledger-line :accidental} (hash-set (:role a) (:role b))))

(defn- vertical-pad
  "The height within which two bands meet: the vertical reach ledger-vpad
   between a ledger line and an accidental, by default 0: only where they
   share height; the vertical clearance vpad between all other ink, never
   below 0 where either band is a ledger line's."
  [a b vpad ledger-vpad]
  (cond (ledger-and-accidental? a b)            ledger-vpad
        (some #{:ledger-line} (map :role [a b])) (max vpad 0)
        :else                                   vpad))

(defn- beside?
  "Whether one band's sign stands beside the other's: its bottom and top both
   within the other's height."
  [a b]
  (or (<= (:bottom a) (:bottom b) (:top b) (:top a))
      (<= (:bottom b) (:bottom a) (:top a) (:top b))))

(defn- slides-past?
  "Whether, at a pad below 0, one band's sign passes under or over the
   other's: neither is beside the other, and they share no more height than
   the pad allows."
  [a b pad]
  (and (neg? pad)
       (not (beside? a b))
       (<= (- (min (:top a) (:top b)) (max (:bottom a) (:bottom b)))
           (- pad))))

(defn- bands-meet?
  "Whether two bands meet: within their vertical pad of each other, and below
   0 where they share height, unless the one's sign slides past the other's."
  [a b vpad ledger-vpad]
  (let [pad   (vertical-pad a b vpad ledger-vpad)
        reach (max pad 0)]
    (and (not (slides-past? a b pad))
         (< (:y0 a) (+ (:y1 b) reach))
         (< (:y0 b) (+ (:y1 a) reach)))))

(defn blocking-width
  "The least distance between the origins of two atoms of one stave at which
   no ink of the left atom comes nearer than its clearance to ink of the right
   atom. right-profile is the left atom's, the bands of each of its signs:
   {:y0 :y1 :x :bottom :top}, x the sign's rightmost ink in the band, bottom
   and top the sign's own edges. left-profile is the right atom's, x the
   leftmost ink, negative where ink lies left of its origin. Bands of ledger
   lines and accidentals carry :role, :ledger-line or :accidental; this
   function reads nothing else about what the ink is. Elements with a minimum
   form appear in that form. clearance is the clearance between ink and ink,
   ledger-clearance the clearance between a ledger line and an accidental
   (H4), vpad the vertical clearance, which may be below 0, and ledger-vpad
   the vertical reach within which a ledger line and an accidental meet.
   Exact."
  [right-profile left-profile clearance ledger-clearance vpad ledger-vpad]
  (reduce max 0N
          (for [r right-profile
                l left-profile
                :when (bands-meet? r l vpad ledger-vpad)]
            (+ (:x r)
               (if (ledger-and-accidental? r l) ledger-clearance clearance)
               (- (:x l))))))
```

### Constraints Spanning Several Columns

Stage 1 declares, as geometry, those its own content implies. Stage 2 forms those between atoms of one stave, since only it knows the columns, turns every declared constraint into a distance from the spacing parameters, and reduces them all to blocking widths by ADR-0037's [procedure](0037-Measure-Distribution-Optimization.md#constraints-spanning-several-columns). They come from:

- **Atoms of one stave that are not neighbouring columns**: either other staves separate them by further columns, or an earlier atom's ink reaches past its neighbour. The distance comes from their contours, as for a blocking width. In polyphonic music this is the commonest case.
- **Ties.** A tie needs at least the minimum tie length, a piece setting, between its noteheads.
- **Hairpins, glissandi and tremolos between two notes.** Each needs a minimum length between its ends.
- **Lyrics.** Neighbouring syllables of one line need their minimum gap, or room for a hyphen. How a syllable aligns with its note is [H12](#h12-elements-that-reserve-room).
- **Elements whose formatter condition reserves horizontal room** ([Formatter Conditions and Plugins](#formatter-conditions-and-plugins)).
- **Material crossing between staves.**
- **Measure rests**, across their measure's whole span ([The Raster and Gap Classes](#the-raster-and-gap-classes)).

**Constraints across a barline**, such as a tie, a melisma or a word, are reduced in Stage 2's second step, over the finished gaps of every stack they span. They are applied in a fixed order across the piece, by first gap and then by last, as ADR-0037 orders overlapping constraints within a stack, so every stack sees the same result. A constraint can span several barlines; it then couples every stack it spans.

If a boundary such a constraint crosses becomes a break, the reduction is conservative, as ADR-0037 states. A tie continuation or glissando end at the next system's start is exact: it is a constraint inside the leading gap's system-start form ([ADR-0058](0058-Variants-at-a-Break.md#the-approach-to-the-music-is-a-spring)). Elsewhere the constraint may need less at a break, as a lyric extender does, or something of its own at the system's end and the next system's start, as a tie or glissando starting at a system's end, a hyphen at a system's end and a syllable that overhangs a system's start do; their exact break forms are [ADR-0058](0058-Variants-at-a-Break.md#break-forms-of-constraints-across-a-barline) V5 ([H12](#h12-elements-that-reserve-room)).

**A measure rest and the leading gap's two forms.** A measure rest's constraint lies within its stack but spans the leading gap, which has a mid-system and a system-start form ([ADR-0058](0058-Variants-at-a-Break.md#the-approach-to-the-music-is-a-spring)). Stage 2's first step reduces it over the mid-system form and the measure's gaps after it, as it reduces every constraint within a stack, so `mid[k]` and the interior hold it exactly where no break falls. The system-start form leaves the interior as that reduction left it. Where the start form's blocking width and the blocking widths of the interior gaps it spans together fall short of the rest's distance, only the start form's blocking width is raised, by that shortfall, keeping its own blocking width for its shrink. So `start[k]` holds the rest at a break, and no interior differs between layouts. After a repeat kept whole before a key or time change, as a setting allows ([Barlines](#barlines)), the start form is the narrower: a system that starts there has the start repeat last before the music, where inside a system the change is. The constraint is there reduced over the start form and the measure's gaps first, the interior taking what that asks of it, and then over the mid-system form and that interior. The measure is then no wider than its rest needs in either layout, and a system that starts at the repeat is laid out the same with the setting on or off. Where the start form is the wider, a measure at a system start can keep more room than its rest needs: the conservatism ADR-0037 accepts at a break. The first stack's leading gap has only its system-start form, and Stage 2's first step forms it with the stack's other gaps. The constraint is then reduced over it and the measure's gaps together, by ADR-0037's procedure, in the order every constraint within a stack takes.

### Formatter Conditions and Plugins

An element's formatter declares its placement condition as data: for example, "directly above or below the note" for a staccato, or "loosely adjacent" for a text box. One declaration serves two phases.

- **Spacing, Stages 1 and 2.** The condition decides which form the element takes:
  - a condition that travels with the note makes the element part of the atom's contour, on the side Stage 1 has fixed;
  - a condition with a minimum form makes the element part of the atom's contour in that form, and declares the comfortable form Stage 5 may expand it toward;
  - a condition that must not run into a neighbour becomes a constraint spanning several columns;
  - a loose condition reserves nothing.
- **Placement, Stage 5.** The solver places the element within the space Stage 4 has given, satisfying the condition, and never moves an atom or a column ([ADR-0013](0013-Slur-Formatting.md)). An element that is part of an atom's contour may move only within the extent its contour reserved. An element with a minimum form may expand only into space Stage 4 has given, sharing contested space by the fixed rule of [H22](#h22-minimum-forms). An element that reserved nothing may go wherever the space allows, checked against everything already placed.

Stage 5 can only use room that exists. Anything an element must have, it declares in the spacing phase; anything it would merely like, it may declare as a comfortable form, and receives where the system allows.

ADR-0028's Stage 1 [atom hook](0028-Hierarchical-Rendering-Pipeline.md) produces atoms, with their contours and any minimum forms, and may also declare constraints spanning several columns. A plugin participates in both phases through its hooks; it cannot add a pass after Stage 2.

### Variants at a Break

The material that differs where a system starts or ends, or exists only mid-system, is specified by [ADR-0058](0058-Variants-at-a-Break.md): every barline carries three records, for no break, a system's end and a system's start, and each stack an interior. Stage 2 computes them, and the preamble table, from the same contours and clearances as everything else ([Stages 1 and 2](#stages-1-and-2)). The barline that closes a measure, and a cautionary clef before it, belong to that measure in every position ([The Bar Boundary](#the-bar-boundary)), so no record holds anything for them.

### Elasticity by Gap Class

ADR-0037's baseline elasticity applies to every gap: stretch `σ × w`, shrink `max(0, w − b)`, the springs the breaker prices with; Stage 4 places a compressed system in proportion to its ideal widths, every gap `max(b, w × (1 + r′))` at a ratio of its own, so that a stave's interval compresses as one spring however other staves' onsets divide it, as far as the ink inside it allows ([ADR-0037](0037-Measure-Distribution-Optimization.md#gaps-as-springs)). A class of gap may need elasticity of its own. A barline gap that yields "only in cramped conditions" is the first candidate, and the leading gap's system-start form another ([ADR-0058](0058-Variants-at-a-Break.md#open-items) V3); both are a matter of shrinking: a shrink weight per class is ADR-0037's alternative 3, generalised from duration to class. A stretchability per class is possible too, but it changes ADR-0037's interface: each prestretched pair carries its own `σ`, and the ordinary sum becomes `Σ σ_j × w_j`. Until [H11](#h11-elasticity-by-gap-class) is settled, the baseline applies to every class. The stretch weights are not elasticity in this sense: they never reach Stage 3, and decide only how Stage 4 shares out a stretched system's room ([The Stretch Weight](#the-stretch-weight)), the space after a barline included ([The Space Around a Barline](#the-space-around-a-barline)).

### Spacing Settings

The defaults are meant to give musical results on their own, and settings let the user move them. Each setting does one job, and none needs another adjusted to it for the spacing to stay correct: any of them may be moved alone. What a setting can change follows from the stage that reads it:

- **Read in Stage 1 or 2**, it changes what the music reserves, and can move notes and system breaks.
- **Read first in Stage 3**, as the tolerance and the soft preferences' penalties are, it changes which breaks are chosen, and can move system breaks and the notes with them.
- **Read only in Stage 4**, it shares out room the breaker has already priced, and can move notes within a system but never a system break.
- **Read only in Stage 5**, it spends room the springs have already given, and moves neither a note nor a system break.

Page breaks are another matter: anything that changes a system's height can move them, whichever stage reads it ([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md#atom-relative-geometry-invariant)).

This is the difference a user most needs to see before moving a setting, so each spacing setting declares the first stage that reads it, and what it can move follows ([ADR-0016](0016-Settings.md)), the settings window shows it beside the setting ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md#spacing-settings-show-what-they-can-move)), and inspection names the setting behind what it marks ([Inspection](#inspection)).

Their values belong to the house style, and their defaults are entries in the register of [the exploration](#the-exploration).

#### Minimum Protrusion

How far a ledger line must still protrude from its notehead when something is in its way is a setting, one for each kind of end:

- **Minimum protrusion, accidental side**, `B`: an end of a ledger line that faces its own note's accidental, where the accidental's profile meets the line within the vertical reach between them. The line is measured against the accidental's outline at the heights that reach covers, by default only the line's own, and no table of pairs is needed.
- **Minimum protrusion, neighbour side**, `B′`: every other end, whether it faces a neighbouring atom (its accidental, its ledger lines or its notehead) or a barline, including a left end with no accidental of its own at that height.

Each is a measurement in stave spaces from 0 up to the full extension `E`, or the state `:full`. `E` is a piece setting, into which a font's `legerLineExtension` can be imported ([ADR-0047](0047-Font-Management.md#per-font-metadata)). `:full` resolves to `E` whatever `E` is, now or later, so a line set never to shorten never does; a number above `E` resolves to `E`. A value is resolved when it is read, and reading never rewrites the stored setting. Together the two are [H6](#h6-ledger-lines)'s shortest acceptable ledger line.

![Ledger lines and accidentals: three settings, four staves](../img/hegazy-gourlay/ledger-settings.gif)

*Ledger lines and accidentals, as a bar of chromatic sixteenths is dragged from its tightest to loose and back. Each stave changes one setting from the stave above. Stave 1 sets the minimum protrusion on the accidental side to the full extension; stave 2 lets those lines shorten to 0.16; stave 3 keeps each sharp from ending nearer the previous note than its own; stave 4 keeps every sharp tight to its notehead. A conceptual model, not rendered by Ooloi: Bravura's glyphs, drawn from the font's outlines, its outline profiles and its engraving defaults are real; every other value is a placeholder. Stave 4 is the bar of the sharps figure below, with the same values.*

**Stage 1.** The minimum protrusions are forms, read by column assembly ([H5](#h5-column-assembly)), not spacing parameters, so Stage 1 depends on them and stays independent of the spacing parameters (Invariant 4). For each note with an accidental, Stage 1:

1. places the accidental at its tightest offset, as close to its notehead as both the least distance between them ([H22](#h22-minimum-forms)) and its own ledger lines at `B` allow, band by band against the accidental’s outline profile ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md)), within the vertical reach of its own lines;
2. records its comfortable offset, outside full-length lines on its side and at its comfortable distance from the notehead;
3. builds the atom's contours with the accidental at its tightest offset, its own-side lines at whatever extent the tight accidental leaves them, up to `E`, and every end that faces a neighbour at `B′`.

A line passing where the accidental’s ink is narrower therefore keeps more of its length than one beside its full width. At `B = :full` the accidental always stands outside full-length lines, and its tightest and comfortable offsets differ only where its comfortable distance from its notehead exceeds its least ([H22](#h22-minimum-forms)). The distance between an accidental and its own ledger lines belongs to the atom's geometry, set by column assembly, and so does how far above and below its own lines the accidental's ink counts, their vertical reach: the clearances govern distances between atoms ([H4](#h4-clearances)), the reach between a ledger line and another note's accidental among them, and Stage 1 reads none of them but the vertical clearance ([Blocking Widths](#blocking-widths)). A reach above 0 shortens the lines first, down to `B`; the accidental moves out, and the note takes more room, only where a line that short would still meet it.

![Ledger lines and accidentals from outline profiles: sharps, flats and naturals](../img/hegazy-gourlay/ledger-outlines-mixed.gif)

*Ledger lines and accidentals from outline profiles, as at the head of this ADR: each accidental is met by its own outline, with no rule for any glyph, and ledger lines give way on both sides of it.*

![Ledger lines and sharps from outline profiles](../img/hegazy-gourlay/ledger-outlines-sharps.gif)

*The same with sharps only, A5 to C7. At the tightest, C6's ledger lines enter the sharp of C♯6 from the left and C♯6's own lines from the right, where only the sharp's stems have ink: the upper pair between its crossbars. Each stops at its clearance from the ink. Values as in the figure at the head of this ADR.*

**What it moves.** Through the contours, the minimum protrusions set blocking widths, so they change spacing and can move system breaks: they are settings Stages 1 and 2 read ([Spacing Settings](#spacing-settings)). With Bravura's outline profiles and the placeholder clearances of the four-stave figure above, a sharp's gap between two notes at one stave position needs 2.576 stave spaces with `B` at 0.16, and 2.675 at `:full`. Stage 5 lengthens each end into the room Stage 4 gives, from its minimum up to `E` ([What Stage 5 may change](#atoms-and-contours)).

**The rhythmic raster.** Where neighbouring notes' ledger lines would collide, the lines give way and the notes keep the positions their durations give them. No rule looks back at the previous note for this. The lines reserve only their minimum forms, so they never push notes apart; Stage 5 lengthens each end into the room the springs gave, clear of everything already placed; and two ends facing each other at one height share the space between them by [H22](#h22-minimum-forms)'s fixed rule, keeping the minimum clearance between them. `B′` is the setting for this behaviour: below `E` the raster holds and the lines give way, and at `:full` the lines claim their room and the notes move apart instead. An end facing a barline is lengthened only as far as the barline's least distance for ink allows at the system's ratio: `m` at normal width and above, and under compression a distance between `m` and `m_min` in proportion to the ratio (Invariant 18). The gap was sized with the end at `B′`, so that much room is always there.

#### Opening Width

Outline profiles let a glyph tuck into any opening in its neighbour: from outlines, both of C6’s ledger lines slip into the sharp of C♯6, one of them between its bars, 0.04 stave spaces short of its stem ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md#where-two-glyphs-meet), Figure 4). Engravers use some openings and not others. Which ones a neighbour may use is a setting, the opening width `h`, a measurement in stave spaces: Stage 1 fills every opening narrower than `h` before it builds an atom’s contours ([Atoms and Contours](#atoms-and-contours)).

The opening width is a form, read in Stage 1 like the minimum protrusions, so it can move notes and system breaks ([Spacing Settings](#spacing-settings)), and Stage 1 stays independent of the spacing parameters (Invariant 4). The profiles [ADR-0056](0056-Glyph-Geometry-from-Outlines.md#frozen-as-data) caches are pure geometry: changing `h` changes contours, never the cached profiles, and never invalidates them. Its value is [H25](#h25-the-opening-width).

#### Accidentals in Parentheses

A courtesy accidental drawn in parentheses ([ADR-0035](0035-Remembered-Alterations.md#accidental-settings)) is one piece with one outline: SMuFL's `accidentalParensLeft`, the accidental and `accidentalParensRight`, placed box to box. Column assembly places it as it places any accidental, against its note's ink and its own ledger lines, and every later stage reads it as an accidental: the parentheses take their room in the contours, and nothing downstream needs to know they are there. Three settings shape it, so that a house style controls each proportion:

- **The white within**: the distance between each parenthesis and the accidental, between their SMuFL boxes, at full size. By default 0.16, about the white LilyPond leaves between its parentheses' ink and the accidental: its parentheses' ink begins 0.2 inside their box, less half the pen at their tips (`draw_paren` in `mf/feta-macros.mf`), and `parenthesize` sets them against the accidental's box with no padding (`lily/accidental.cc`).
- **The size**: the whole thing's size as a share of its own, the parentheses, the accidental and the white together, scaled about the piece's origin on its note's line or space. By default 1.
- **The accidental's size**: the accidental's size within its parentheses, as a share of the whole's: a cautionary accidental drawn smaller between its parentheses, as Durand's plate of *Ondine* sets it. By default 1, LilyPond's, which draws a parenthesised accidental at its own size.

All three are forms, read in Stage 1 like the opening width, so they can move notes and system breaks ([Spacing Settings](#spacing-settings)). The opening width closes the piece's outline as it closes any glyph's; the white within lies inside the outline, so the opening width never fills it.

#### The Stretch Weight

When a system is looser than its ideal widths, only the white space stretches: the part of each duration's space beyond the notehead at its start. Stretching then multiplies every white space by the same factor, so the ratios between white spaces, through which the eye reads a passage's rhythmic hierarchy, are the same at every looseness. Long values, which are mostly white space, take most of the room, and short ones stay together. Under compression the weights do nothing.

**The stretch weight.** Stage 2 gives every gap a stretch weight `s` beside its ideal and blocking widths. For a gap leaving a column with duration, with `S` the space of its controlling duration and `f = (t(c′) − t(c)) / d_ctrl` the part of that duration it spans ([Ideal Widths](#ideal-widths)):

```
s = max(min(f × ε, w), w − f × min(n, max(0, S − ε)))
```

`n` is the width of the piece's default black notehead at full size, from its notehead mapping and the font that supplies that glyph ([ADR-0047](0047-Font-Management.md#per-font-metadata), [ADR-0048](0048-SMuFL-Glyph-Selection-Architecture.md)). `ε` is a floor, 0.1: no gap's weight falls below `f × ε`, or below its whole ideal width where that is less, so no gap with any width becomes rigid, whatever optical corrections or transfers it carries. It is a constant, since it is only a safeguard: it moves no break, and how much room short notes have is the duration table's to say. Fixed space has `s = 0`, and the gap after a barline `k_D × D` ([The Space Around a Barline](#the-space-around-a-barline)). A gap after a breath mark or a caesura has `s = w` until [H11](#h11-elasticity-by-gap-class) decides otherwise. The weight of a gap leaving a grace column, if grace notes form columns, is open ([H7](#h7-grace-notes)): `s = w` would let a grace group stretch with the system, against H7's intent, and faster than the short values beside it.

- A gap that spans its controlling duration's whole space and holds nothing else has `s = max(ε, S − n)`: its white space.
- The notehead is taken once from each controlling duration's space, shared among the gaps it controls in proportion to time, so how much that space stretches does not depend on how other staves' onsets divide it into gaps.
- Whatever else a gap's ideal width holds (optical corrections, transfers, width overrides) adds to its weight or takes from it in full, down to the floor.
- A gap of zero ideal width never stretches.
- The weight depends on durations and `n`, never on attachments, as Invariant 2 requires of ideal widths.

**Where it acts.** The weights never reach Stage 3. The breaker prices every candidate system with the springs, every gap's stretch its ideal width ([ADR-0037](0037-Measure-Distribution-Optimization.md#calibrating-the-adjustment-ratio)), so `σ`, the tolerance and TeX's constants keep their meaning, and the weights can never move a system break. Stage 4 then shares each stretched system's room out through the weights: each gap stretches by `σ × s`, at the ratio at which the system's gaps fill the width the breaker gave it, found by the same exact solver ([ADR-0037](0037-Measure-Distribution-Optimization.md#width-allocation-applying-the-adjustment-ratio)). Pricing through the weights instead would let them change how loose a system counts, and so move breaks in passages whose appearance they do not change; `σ` or the tolerance would then have to be moved with them.

**Values.** That only the white space stretches is decided by reasoning: it keeps the ratios between white spaces at every looseness, where stretching the whole distance keeps the ratios between distances instead and lets the white of short values grow fastest ([Alternatives Considered](#alternatives-considered)). It is also LilyPond's default (`Spacing_spanner::note_spacing` in `lily/spacing-basic.cc`: "Stretch proportional to the space between canonical bare noteheads"), which floors the stretch at 0.1, and `ε` starts at that 0.1. Both are recorded in the house-style register with source, date and status ([The Exploration](#the-exploration)). A column whose controlling value is a rest takes the same `n`, since the width of a rest's sign gives no space of its own ([Ideal Widths](#ideal-widths)): equal durations stay equal under stretching, whether they are notes or rests.

#### The Space Around a Barline

The space before a note is governed by the kind of item that precedes it: a barline, a clef change, a key change or a time change. Each kind has four settings of its own, and there is no table of glyph pairs:

- **Standard distance** `D`: from the item to the rhythmic column, the notehead, at normal width and above.
- **Least distance at normal width** `m`: the least distance from the item to any ink before the notehead, at normal width and above. An accidental, an arpeggio line, a user-defined symbol or a notehead displaced to the left of its stem comes this close rather than push the whole column right.
- **Least distance at full compression** `m_min`: the least distance to the first ink at full compression (`r = −1`), approached in proportion as a system compresses.
- **Stretch** `k_D`: the share of the standard distance that stretches as white space does when a system stretches.

Each is a distance from the item to whatever ink follows it, measured on the outline profiles ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md)), so it holds for any ink alike. They are ordered `m_min ≤ m ≤ D`. A barline has two settings more, the least distance to a stroke `q` and the borrowing from the last note `β`, so the four kinds hold 18 settings.

**A clef change before a barline has one setting**, the distance from the clef's right edge to the barline, 0.7 by default. It is the same at every ratio, as the distances between the signs of a preamble are ([ADR-0058](0058-Variants-at-a-Break.md#settings)), so the clef stands alike before every barline, and at a system's end, where it is the cautionary clef. No accidental can stand between the two, so there is no smaller distance to come to. It is read in Stage 2.

After a barline the defaults are `D` 1.0, `m` 0.5, `m_min` 0.25, `k_D` 0.5, `q` 0.5 and `β` 0. After clef, key and time changes `k_D` is 0, and the other defaults are open ([H26](#h26-changes-before-a-note)). How the settings are arranged in the settings window, so that the kinds and the settings read as one grid, is open as well ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md)).

Their purpose is to keep the rhythm across barlines as proportional as possible. In a score of forty staves, one accidental in one stave should not push every stave's first note to the right by its full width. An engraver places that accidental closer to the barline than the standard distance, and so do these settings.

![The first column after a barline](../img/hegazy-gourlay/first-column.png)

*The first column after a barline, at normal width and fully compressed, for six kinds of first atom: none, a sharp, a flat, a natural, two stacked accidentals and an arpeggio. The settings at their defaults, shown as sliders. Brackets give the distance from the barline to the first ink, in the colour of the setting that sets it, and to the notehead in grey; the pale band is the space after the barline when nothing stands before the notehead. Fully compressed, the flat, the natural and the plain note, whose stem faces the barline, keep the least distance to a stroke; the sharp, the stacked pair, a sharp outermost, and the arpeggio come to the least distance at full compression. A conceptual model, not rendered by Ooloi: Bravura's glyphs drawn from the font's outlines, contacts measured on their outline profiles; other values are placeholders.*

**After a barline.** The gap from a barline to the first column has ideal width `w = max(D, m + e, q + e_q)`, blocking width `b = max(m_min + e, q + e_q)` and stretch weight `k_D × D`. `e` is how far the first atom's ink reaches left of its origin, whatever that ink is; `e_q` is how far it reaches in the bands where its left edge, facing the barline, is a stroke, and the `q + e_q` terms drop out for an atom without one. The first column is shared by every stave, so its ideal and blocking widths are the largest over the staves. Under compression the breaker prices it shrinking from `w` towards `b` in proportion to `r`, as every gap is priced under ADR-0037's baseline, and Stage 4 places it, as every gap, at `max(b, w × (1 + r′))`. As the system stretches it grows by `σ × r′ × k_D × D`, `r′` being the ratio at which Stage 4 places the system. Like any gap's weight, its weight gains or loses in full what a column drag transfers into or out of its ideal width, down to 0 ([User Inputs](#user-inputs)).

This is the shape every duration gap has: an ideal width measured between origins, and a blocking width from the ink. The ideal width follows the ink only as far as the least distance at normal width requires. The gap is never prestretched, since `b ≤ w`, so it adds no kink to the breaker. Setting `m` to `m_min` lets ink come as close at normal width as at full compression; setting `m` to `D` keeps the full standard distance to any ink, and an accidental then pushes the column. The formulas hold whatever the settings' order: an `m` above `D` takes the notehead with it, and an `m_min` above `m` makes the gap prestretched.

`D`, `m`, `m_min` and `q` are read in Stage 2, so they can move notes and system breaks. `k_D` is read only for the stretch weights, so it can move notes within a system but never a system break ([Spacing Settings](#spacing-settings)).

**A wall.** For spacing, a barline guards every height: its least distances hold for ink above and below the stave as within it, though it is drawn the height of the stave, and between two staves only where it joins them ([ADR-0059 §Barlines Joined and Broken](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#barlines-joined-and-broken)). Otherwise an accidental, a ledger line or a notehead high above or far below the stave would not be held back at all, and under compression could stand over the barline or beyond it, seeming to belong to the other measure.

![One accidental in a stack of staves](../img/hegazy-gourlay/stack.gif)

*One accidental, a sharp, in a stack of staves. The first column is shared by every stave, so wherever one stave's notehead must move, the whole column moves. Above, normal width, still; below, the same stacks at one adjustment ratio, from full compression to TeX's tolerance. With the defaults the sharp moves the column 0.70, where a standard distance measured to the first ink would move it 1.20; the third panel sets the least distance at normal width to 0.25, and the column moves 0.45. Each panel ends in a double barline, Bravura's two lines 0.4 apart. Fully compressed, the first panel's column stops at 0.5, where the D5s' stems face the barline; the sharp, which is no stroke, comes to 0.25. A conceptual model, not rendered by Ooloi: Bravura's glyphs drawn from the font's outlines, contacts measured on their outline profiles; other values are placeholders.*

**The stretch `k_D`.** As a system stretches, every note's white grows in the same proportion, `σ × r′`, and the space after the barline grows by `k_D` times that proportion. At 1 it keeps its proportion to every note's white; at 0 it does not grow. With the figure's values the space after the barline is 0.413 of a quarter's white at normal width, and at `r = +1` still 0.413 at `k_D` = 1, 0.327 at 0.5 and 0.235 at 0. A measure that opens with an accidental stretches by `k_D × D` too, the same amount as one that does not: the stretch belongs to the standard distance, not to the width an accidental adds. A stretch weight is measured in stave spaces of white, a gap of weight `s` stretching as a note with `s` of white does, and expressing this one as a share of `D` makes it independent of the duration table and of `D` itself. The default, 0.5, lets half the standard distance stretch as white space does and keeps the other half fixed.

![Stretching the space after a barline](../img/hegazy-gourlay/stretch.gif)

*The stretch of the space after a barline at 0, 0.5, the default, and 1, on a whole note, two halves and four quarters, from full compression to r = +1. The rows are identical down to normal width and part only as the system stretches; at 1 the space after the barline keeps its proportion to every note's white. Fully compressed, the space after the first barline comes to 0.25 before the whole note, and to 0.5 before the halves and quarters, whose stems face the barline. A conceptual model, not rendered by Ooloi: Bravura's glyphs drawn from the font's outlines; other values are placeholders.*

**After a change, `k_D` is 0.** A change announces the note that follows and belongs with it, so its distance to that note holds however loose the line. The room goes into the previous note's duration space, which runs up to the change and stretches, so the gap opens before the change. A barline belongs to neither note, and half of its space stretches.

**A change belongs to what follows it.** A clef, key or time change within a measure is ink before the column that follows it, placed by the rule accidentals follow: everything belonging to a note fits within its allocation. The change sits in the previous note's white where it fits, and widens the gap only as far as it must; it enters the springs only through the blocking width of the gap before its note, so duration space never depends on it. A key change appears in every stave, and the widest stave decides. A clef before a barline belongs to the barline in the same way. After a barline, a key or time change stands in a rigid row after the barline, and its distance to the note is the leading gap's spring, with the settings of its kind ([ADR-0058](0058-Variants-at-a-Break.md#rows-of-items-are-rigid-wherever-they-stand)).

**Items in a row are rigid.** In a row of items, each item is a rigid box, and each distance to the next is the distance for that pair of kinds of item, measured from box to box and fixed at every ratio ([ADR-0058](0058-Variants-at-a-Break.md#settings)); only the last item's distance to the note follows `D`, `m` and `m_min`.

**How an attached change's distance compresses.** Within a measure, atoms are rigid in Hegazy and Gourlay's model, so a change's distance to its note can shrink towards its least distance at full compression only as a minimum form, as a ledger line does: Stage 1 reserves the least distance, and Stage 5 widens it towards the standard distance as room allows ([What Stage 5 may change](#atoms-and-contours)). How a row of changes within a measure compresses towards its note is [ADR-0058](0058-Variants-at-a-Break.md#open-items) V12. After a barline a change is not attached to its note: its distance to it is a spring, so it stands at its standard distance at normal width. What a change belongs to in a stave with no atom at its onset is open ([H26](#h26-changes-before-a-note)).

**Before a barline.** The barline belongs to its measure, its thickness included. The last note's gap runs from its origin to the barline's left edge, and its ideal width is the last note's duration space, as LilyPond's `space-to-barline` measures it ([Prior Art](#prior-art)). The barline's least distances guard both its sides: before a barline as after it, any ink keeps `m` at normal width and above and comes no nearer than `m_min` at full compression, approached in proportion. One pair serves both sides because a least distance keeps ink legible beside a vertical line, whichever side the ink is on; a single least distance of 0.25 before the barline at every ratio leaves an eighth's flag 0.28 and a sixteenth's 0.25 from the barline at normal width. A separate pair for the space before a barline, if one is ever wanted, defaults to following the barline's pair, so that adding it changes no existing score or house style, and the settings' storage allows for that.

**Strokes.** Ink whose edge facing the barline runs parallel to it for at least a stave space keeps the least distance to a stroke `q`, on both sides of a barline and at every ratio: a stem, a flat's or a natural's upright, a user symbol with a straight edge. It is found on the outline profiles, so no glyph is named: an edge counts as a stroke where its profile stays within 0.02 of one value over at least 1 stave space of the barline as drawn: along its stave, and between two staves where it joins them. Both values are constants, since they only recognise a stroke; how far away it is kept is the setting `q`. Whether it does is an input for each barline and each pair of neighbouring staves, never assumed, and [ADR-0059](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#barlines-joined-and-broken) specifies how it is decided. Stage 2 reads only that, never the distance between the staves. A sharp's uprights are recessed behind its bars and run less than a space each, so a sharp is no stroke; flags, dots and noteheads are curved. The reason is optical: two parallel lines closer than a double barline's (Bravura's `barlineSeparation`, 0.4) read as one. The default is just wider than that and equal to `m`, so with the defaults it acts only under compression. Its commonest case is the first note of a measure with its stem down, any note on or above the middle line, whose stem runs alongside the barline; before a barline, a last note with its stem up.

**Borrowing from the last note** `β`: the share of the barline's thickness `T` and of the standard distance after it that is taken from the last note's space. The last note's gap has blocking width `b`, the least distance measured band by band, `q` where the facing edge is a stroke and `m_min` elsewhere; ideal width `max(b_m, S − β × (T + D))`, `b_m` being the same measure with `m` in place of `m_min` and `S` the last note's duration space; and stretch weight its white less `β × k_D × D`. At 0 the barline and the space after it come on top of the last note's space, as in LilyPond. At 1, wherever the least distances do not set the gap, the next measure's first note stands where the last note's own space ends, at normal width and stretched alike: the rhythm runs on across the barline. A measure borrows wherever it falls, at a system's end too, so its width is the same in every position ([The Bar Boundary](#the-bar-boundary)). The least distances limit what a note can lend: an eighth's or a sixteenth's flag needs the room, so short flagged notes lend nothing.

![The space before a barline](../img/hegazy-gourlay/before-barline.gif)

*The space before a barline at borrowing 0, the default, 0.5 and 1, from full compression to r = +1. Four measures, each opened by a barline: a dotted half and a quarter; two quarters, a dotted quarter and an eighth; a double-dotted half and two sixteenths; a whole note. Flags and dots are Bravura's, the flags unbeamed. Above each barline that a measure follows, a bracket from the ink that sets the barline's least distance to the barline; below, from the last note to the next measure's first note, grey as far as the last note's own space reaches, or further where the two notes' ink needs more room, then coloured for what the barline adds. The last measure borrows too, though no measure follows it. A conceptual model, not rendered by Ooloi: Bravura's glyphs drawn from the font's outlines, contacts measured on their outline profiles; other values are placeholders.*

At normal width, with the figure's placeholders (LilyPond's duration table with an eighth as the anchoring duration, and one dot's width from notehead to dot and between dots):

| Last note | Its space `S` | The least distances need | Borrowing 0: ink to barline, barline adds | Borrowing 1: ink to barline, barline adds |
| --- | --- | --- | --- | --- |
| Quarter, stem up | 3.60 | 1.68 (the stem, a stroke) | 2.42, +1.16 | 1.26, +0.00 |
| Eighth, flagged | 2.40 | 2.62 (the flag) | 0.50, +1.38 | 0.50, +1.38 |
| Sixteenth, flagged | 1.80 | 2.68 (the flag) | 0.50, +1.61 | 0.50, +1.61 |

Nothing in the model knows what a flag is. Between notes the least distance is the outline profiles' clearance, band by band. At full compression two sixteenths, the higher first, would nest closer than a notehead's width, the higher note's flag clearing the lower note's stem; rhythmic order holds the second notehead clear of the first ([Blocking Widths](#blocking-widths)). Before a barline the same profiles give the flag's distance. The figures' stems are an octave from the note nearest the stem's end, shortened when they point away from the middle line (Roush and Gourlay's rule); how Ooloi decides stem length belongs to a later decision.

**Full compression.** The figures show `r = −1` because that is where the settings' compressed values are defined, not because scores usually look like that. Under ADR-0037's cost, a system at normal width has demerits of 100, at `r = −0.5` about 506 and at `r = −1` 12,100, so the breaker adds a system long before it reaches full compression. Full compression appears where breaks are forced, and otherwise only in a short passage between forced breaks with slightly too much music for one system and too little for two. The values at full compression also set where full compression is: `m_min` and `q` enter the blocking widths, whose sum is the system's minimum width, so raising them makes the breaker add systems sooner.

**A hidden barline.** A part of a barline the user hides gives up its space by default, and keeps it where the user chooses ([ADR-0059 §Barlines Joined and Broken](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#barlines-joined-and-broken)). Each stave counts the widest of the strokes still drawn or kept at it: its own across it, and those between it and the staves the barline joins it to. The barline is as wide as the widest any stave counts, and each stave keeps its least distances from what it counts, so *Mensurstriche*, drawn between the staves and hidden across them, are spaced as barlines, and a part that keeps its space moves nothing. Where a stave counts nothing at a barline, the boundary is spaced there as between two notes: nothing after it, no standard distance, stretch or least distance, and within a system its notes either side are kept apart across the barline as one stave's notes are. Its last note keeps `m_min`, and `q` where its edge facing the barline is a stroke, from the barline's right edge, but not `m`, in every position, since a measure's interior is the same wherever it stands ([ADR-0058](0058-Variants-at-a-Break.md)); at a system's end the end record adds what `m` asks beyond that, measured to the end of the stave lines. A barline hidden through the full stack, its space given up, has no width.

#### Barlines

A measure closes with a barline of one of twelve types: thin, double, final, thick, double thick, end repeat, dashed, double dashed, dotted, tick, short or winged end repeat. Its width is fixed space in the measure that owns it ([The Bar Boundary](#the-bar-boundary)), a gap of zero ideal width ([Atoms and Contours](#atoms-and-contours)): its lines and the white between them, every distance measured edge to edge, and for an end repeat its dots before them. Fourteen settings give them:

- **Lines**: the thickness of a thin line, of a thick line and of a dashed barline;
- **The white between lines**: two thin lines (a double barline), a thin and a thick line (a final barline or a repeat), two thick lines (a double thick barline);
- **Dots**: the size of a repeat's dots and of a dotted barline's dots, each a share of the font's repeat dot, and the white between a repeat's dots and its thin line;
- **Dashes**: a dashed barline's dash, and the white between its dashes between two staves it joins;
- **Ticks and short barlines**: how far a tick barline reaches above and below the stave's top line, and a short barline's share of the stave's height.

Each line's thickness, the white between lines and a repeat's dots are by default the font's own engraving values ([ADR-0047](0047-Font-Management.md#per-font-metadata)), but the white between two thick lines, for which SMuFL has no key, is 0.3 stave spaces. The rest are Ooloi's own: the size of a repeat's dots and of a dotted barline's dots, each 1, the font's own repeat dot, so that the dots of traditional dotted barlines, often smaller than a repeat's, are a setting; a dash of 0.6 stave spaces, 0.4 of white between dashes between staves, a tick reaching 0.5 above the top line and 0.5 below it, and a short barline's share of ½. The font's dash and gap are not read, since a dashed barline's dashes follow the stave lines, a space apart. The widths are read in Stage 2, where they enter the measure as fixed space, the dots' sizes among them, since a repeat's width includes its dots and a dotted barline is as wide as its dot; the dashes, the ticks, the short barlines and the wings only in Stage 5, which places them. The dots' sizes are shares, not distances: through staves of a smaller size they stay as given, the dot itself taking the staves' size.

**A tick barline and a short barline** are each a single thin line on its own stave, never drawn between staves: the joins rule breaks every pair of staves at them, whatever is stated ([ADR-0059 §Barlines Joined and Broken](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#barlines-joined-and-broken)). In Stage 2 each is a thin barline over the whole stave, its width, least distances and strokes a thin barline's, so that a measure's width does not depend on where its notes stand against a shorter stroke. **A winged end repeat** is an end repeat with wings on its thick line, its width an end repeat's, the wings adding nothing.

**A barline's type may differ from stave to stave**, where a section, an instrument or a stave gives one of its own for that barline ([ADR-0059 §Barlines as Data](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#barlines-as-data)). Its width is then its widest stroke's. Each narrower stroke, of a narrower type or on a stave of a smaller size, stands with its right edge on the barline's right edge, so that a barline ends at one x through its stack, and the notes of each stave keep their least distances from that stave's own strokes, not from the barline's full width. Two neighbouring staves whose types differ are broken at that barline, since a stroke cannot change on its way down. The piece's type stays the barline's for what follows from the barline itself: whether it ends a movement, the barlines that start a section, and the penalty the soft preferences give a break there ([ADR-0037 §Editorial Control Mechanisms](0037-Measure-Distribution-Optimization.md#editorial-control-mechanisms)). A section's, an instrument's or a stave's type changes only what is drawn and the widths.

**Barlines that start a section** stand at the boundary between two measures, and have a form for each position ([The Bar Boundary](#the-bar-boundary)):

| Barline | Mid-system | At a system's end | At a system's start |
| --- | --- | --- | --- |
| Start repeat | thick, thin, dots | thin, or double | thick, thin, dots, or dots alone, in the row of `start[k]` |
| Combined repeat | dots, thin, thick, thin, dots; dots, thin, thick, dots; dots, thick, thick, dots; or dots, thin, thin, dots | end repeat | start repeat, in the row of `start[k]` |
| Reverse final | thick, thin | thin | thick, thin, in the row of `start[k]` |
| Winged start repeat | thick with wings, thin, dots | thin, or double | winged start repeat, in the row of `start[k]` |
| Winged double repeat | dots, thin, thick with wings, thick with wings, thin, dots | winged end repeat | winged start repeat, in the row of `start[k]` |

The form at a system's end is the closing barline of the measure before, part of its interior; what the mid-system form adds beyond it is fixed space in `mid[k]`; the form at a system's start stands in `start[k]`'s rigid row ([ADR-0058](0058-Variants-at-a-Break.md#material-goes-where-it-is-anchored)). A setting gives the combined repeat its form mid-system: dots, thin, thick, thin, dots by default; dots, thin, thick, dots, an end repeat with a second pair of dots after it; dots, thick, thick, dots, LilyPond's `:..:`; or dots, thin, thin, dots, its lines a double barline's white apart. It is a setting and not a type for each form, since the four mean the same and a piece draws its double repeats alike. It is read in Stage 2. Every form ends a system as an end repeat and starts the next as a start repeat. The winged double repeat has the one form mid-system whatever that setting, and the winged repeats' widths are their plain forms' widths, the wings adding nothing.

Two more settings choose the repeats' forms at a break, as house style, both off by default:

- **A double barline before a start repeat at a break.** A start repeat or a winged start repeat ends the system before it with a double barline in place of a thin one. That is its form at a system's end, so the measure before owns a double barline wherever it falls, inside a system too, where a key or time change takes effect at the start repeat and the double barline stands before the change, unless the change follows the whole repeat. Its whole form inside a system is as wide either way, the double barline's width taken from what the form adds in `mid[k]`. A reverse final keeps its thin line.
- **A start repeat of dots alone at a system's start.** A start repeat at a system's start, the one a double repeat starts the next system with among them, is its dots alone, where the preamble already frames the staves. The dots stand where the start repeat stands, after the preamble at the distance for a repeat, the approach after them a barline's, and `start[k]`'s row is narrower by the lines and the white between them. A winged start repeat keeps its lines, its wings standing on its thick line, and a start repeat inside a system, after a key or time change, keeps them too.

**Where a key or time change takes effect at the boundary** inside a system, a repeat stands whole and the change follows it, by the setting for changes after the repeat barline, below. With that setting off, and at a reverse final either way, the barline is split around the change as at a break: the barline takes its form at a system's end, a thin line, a double barline before a start repeat where the setting above says so, an end repeat or a winged end repeat, and its form at a system's start, a start repeat with its lines, a reverse final or a winged start repeat, stands after the change in the rigid row after the barline, as it stands after the key and time signatures at a system start. A combined repeat at a key change then reads, inside a system, as an end repeat, the key change and a start repeat. The form at a system's start stands at the distance for its pair after the change, a key or time signature to a start repeat ([ADR-0058](0058-Variants-at-a-Break.md#settings)), at one column across the staves after the furthest change, a stave without a change measuring nothing to it, and the approach after it is a barline's, as at a system start. The row is fixed space in `mid[k]`; what that form adds is there, in place of the whole form's. Their widths come from the settings above: the lines, the white between a thin and a thick line, between two thick lines for the combined repeat in its form of two thick lines and for the winged double repeat, between two thin lines for its form of two thin lines and for a double barline before a start repeat, and a repeat's dots with the white between them and their line. The forms at a break: a start repeat, a reverse final and a winged start repeat draw nothing of themselves at a system's end, where the measure before closes with its thin line or the double barline, and all of themselves at the next system's start, a start repeat its dots alone where the setting says so, and a combined repeat ends a system as an end repeat and starts the next as a start repeat, a winged double repeat as a winged end repeat and a winged start repeat.

**Key and time changes after the repeat barline** is a setting, as house style, on by default. With it on, a start repeat or a combined repeat, plain or winged, stands whole where a key or time change takes effect at it inside a system, and the change follows it: start repeat, key signature, time signature, where the split barline reads thin barline, key signature, time signature, start repeat. On follows printed editions: in the first German edition of Chopin's Waltz in D flat major, Op. 70 No. 3 (Berlin, 1855), the new key signature follows the repeat, and in Henle's edition of Beethoven's Op. 111 the new time signature does. Breitkopf & Härtel's edition of Brahms's 'Der Jäger', Op. 22, from the 1920s has the same order. It keeps the repeat whole, where splitting it opens what looks like a measure with no music in it, and a combined repeat keeps its form. Off is the order Elaine Gould's *Behind Bars* gives. The whole repeat is in its mid-system form, so a combined repeat keeps the form its setting gives it, and no double barline stands before a start repeat there. The row after it holds the changes alone, the first at the distance from a barline to a key or time signature, measured from the repeat's right edge, and the approach to the first note is that of the row's last change. A reverse final, which repeats nothing, stands after the changes either way. What stands at a break is the same either way: the cautionary key and time signatures at the system's end, and the start repeat last in the row at the next system's start. The setting is read in Stage 2, and the repeat and the row after it are fixed space in `mid[k]`.

**A double barline before a key change, and before a time change**, are two settings, as house style, each off by default, for the practice of some older editions. With one on, a thin barline before a change of its kind is drawn as a double barline, inside a system and at a system's end alike, where the cautionary stands after it: the measure before owns its closing barline wherever it falls, so the double barline's width is part of that measure ([The Bar Boundary](#the-bar-boundary)). Where a key and a time change fall at one barline, either setting is enough. A barline of any other type keeps its own, and where a barline's type differs from stave to stave, the staves whose own is thin take the double barline and the others keep theirs. The settings change what is drawn and its width, and nothing else: the barline is still a thin one for the joins between staves ([ADR-0059 §Barlines Joined and Broken](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#barlines-joined-and-broken)) and for the soft preferences ([ADR-0037 §Editorial Control Mechanisms](0037-Measure-Distribution-Optimization.md#editorial-control-mechanisms)), where a key change and a time change have penalties of their own, so a house style attracts no system break. Both are read in Stage 2.

**Dots are placed by rule in Stage 5**, drawn with the font's repeat dot (`repeatDot`) at the size their setting gives, scaled about the glyph's origin:

- **A repeat's two dots** stand either side of the stave's middle, in the first space out from the middle wider than a dot at its size and a stave line, at its middle, so that a smaller dot can stand in a space a larger one does not fit. Where there is none, they stand half the nearest line's distance either side of the middle if the middle space is wider than a dot and a line, and otherwise a dot's height beyond the outermost line, as on a one-line stave.
- **A dotted barline's dots** stand one stave space apart, centre to centre, on the stave positions of one parity within the barline's extent less half a space at each end: the parity with more dots off the stave's lines, and of two with as many, the one with more dots. Between two staves the barline joins, they are spread evenly, half the spacing from each stave, their number the distance in stave spaces rounded half up.

**Dashes, ticks, short barlines and wings are placed by rule in Stage 5 too**, each stave's in its own stave spaces:

- **A dashed barline's dashes** are centred on the stave's lines, a dash on each line between the outer two and half a dash on each outer line, its outer end on the line, so that the dashes stand a space apart, the barline visibly reaches both outer lines, and no gap falls on a line. Between two staves the barline joins, half a dash stands against each stave's outer line, making a whole dash centred on it with the stave's own half dash, and the distance between them is divided into equal parts, their number the distance over a dash and the white between dashes there, rounded half up, at least one, with a dash centred on each division point.
- **A double dashed barline** is two such lines, each with its dashes as a dashed barline's, the white between two thin lines (a double barline's) between them; its width is the two lines' thicknesses and that white, and it is joined and broken as a dashed barline is.
- **A tick barline** runs across the stave's top line, from the setting below it to the setting above it.
- **A short barline** covers its share of the stave's height, rounded up to whole spaces and centred: the second line to the fourth on five lines, one space on three, three spaces on six. On a stave less than two spaces high it covers one space centred on its bottom line.
- **A winged repeat's wings** are SMuFL's bracket terminals: `bracketTop` and `bracketBottom` on a start repeat's thick line, curling towards the music it repeats, and `reversedBracketTop` and `reversedBracketBottom` on an end repeat's, each Bravura's where the font lacks it ([ADR-0047](0047-Font-Management.md#bravura-supplies-every-missing-glyph)). A top wing stands at the top of the highest stave of each run of staves the barline joins and a bottom wing at the bottom of the lowest. Each attaches as a bracket's terminal attaches to its line: a start repeat's with its origin at the thick line's left edge, an end repeat's with its outline's rightmost point on the line's right edge, read from the outline ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md)). Each is drawn at the size of the staves its stroke goes through, the largest's where they differ, and runs further out, its line with it, where it would come nearer than the bracket's clearance to the glyphs drawn beside it on its stave, measured on their bottom and top profiles as a bracket's hooks are measured against the items they curl over.

#### Accidental Position

When Stage 4 has given a gap more than its blocking width, who receives the spare room on an accidental's side is a setting, the accidental position, with two values:

- **`:out`**, out past the ledger lines: the accidental's own-side ledger lines take the room first, and the accidental moves away from its notehead with them, up to its comfortable offset ([Minimum Protrusion](#minimum-protrusion)); then the previous note's ledger lines facing it lengthen, up to `E`. Whatever is left stays as white space.
- **`:tight`**, tight to its notehead: the accidental stays at its tightest offset in every system, its own-side lines keep whatever extent it leaves them, and the room goes to the previous note's facing lines.

The accidental position is read only in Stage 5, so it spends room the springs have already given and never moves a note or a system break ([Spacing Settings](#spacing-settings)); changing it changes only what Stage 5 draws (Invariant 16). In this one competition, between an accidental with its own ledger lines and the previous note's ledger lines facing it, it takes the place of [H22](#h22-minimum-forms)'s equal shares, which remain the rule elsewhere, as between two ledger lines at one height. The rule depends only on the geometry of one gap: an atom's expansions on its left belong to the gap on its left, and those on its right to the gap on its right, so the result never depends on the order in which Stage 5 meets them (Invariant 5). The accidental's distance from its notehead is a Stage 5 offset like any other ([Atoms and Contours](#atoms-and-contours)). The default is `:out`, which matches the plate-engraving tradition most closely.

#### Stays Nearer Its Own Note

Whether an accidental may end up nearer the previous notehead than its own is a setting: a switch, on or off, with a ratio `k` behind it. With `d_own` the distance from the accidental to its own notehead, and `d_prev` the distance from the previous atom's notehead to the accidental, the setting, when on, requires

```
d_prev ≥ k × d_own
```

The previous atom is the nearest earlier atom in the same stave, whatever columns of other staves lie between. It holds the noteheads of every voice at its onset, so a notehead of another voice standing just before the accidental counts, as it does for the eye.

**How nearness is measured.** Both distances are white space between ink, measured on the contours band by band, as blocking widths are ([Blocking Widths](#blocking-widths)). `d_own` is the narrowest white between the accidental and its own notehead. `d_prev` is the narrowest white between the accidental and the previous atom's noteheads, at the heights where they meet by the vertical clearance: every notehead counts at its own height, and the nearest sets `d_prev`, so a chord needs no rule for which of its noteheads counts. Where no notehead of the previous atom meets the accidental, the condition holds, since no notehead stands at its height for it to be nearer to. Both distances are linear in the accidental's offset from its notehead, so the offset at which the condition binds is exact. How ink at slightly different heights should count, and what the setting does where the previous atom has no notehead or a barline or a system start comes between, are [H23](#h23-stays-nearer-its-own-note).

**Where it acts.** The setting is read only in Stage 5. Where the condition binds, Stage 5 moves the accidental towards its notehead and shortens its own-side ledger lines, never below `B` ([Minimum Protrusion](#minimum-protrusion)): it narrows the choice the accidental position makes within the accidental's range ([Accidental Position](#accidental-position)), and moves no note or system break (Invariant 16). Where even the tightest offset cannot meet the condition, the accidental stays at its tightest offset and the failure is reported for inspection: Stage 5 cannot create room. At `B = :full` the accidental always stands outside full-length lines, so the setting has only the difference between its comfortable and its least distance from its notehead to give.

**Values.** The setting is on by default, which matches the plate-engraving tradition most closely, and `k` starts at 1.

#### Notehead Scale

A house style may draw the black noteheads of some written values smaller than the font's regular head while keeping the spacing the regular head is given, as Durand's 1909 plate of Ravel's *Ondine* appears to set its thirty-seconds, which lightens a dense texture. The notehead scale is a setting: a table from a written value to a scale, above 0 and at most 1, every value 1 by default.

- **Keyed on the written value.** Dots and tuplet ratios leave the entry unchanged: a dotted thirty-second and a thirty-second in a triplet take the thirty-second's scale.
- **Black noteheads only**, every written value among them settable.
- **The font's own head, scaled.** A font's small notehead glyph is not used: it is an optical variant for small staves, not a smaller head. Bravura's `noteheadBlackSmall`, 1.408 × 1.128 stave spaces, is larger than its `noteheadBlack`, 1.18 × 1.0.

**Read in Stage 5 only.** Stages 1 to 4 compute from the regular head: contours, ideal and blocking widths, rhythmic order, accidentals' tightest offsets and ledger lines' minimum forms. The scale therefore moves no note and no system break (Invariant 16), and what Stage 5 draws stays within the contour Stage 1 reserved for the regular head ([What Stage 5 may change](#atoms-and-contours), Invariant 1).

**The drawn head** is the regular glyph scaled about its baseline, so that it stays centred on its line or space, and about its stem anchor's x (`stemDownNW` for a down-stem, `stemUpSE` for an up-stem; for a stemless note, the side its stem would take), then moved away from its stem by the least distance that keeps it inside the regular head's outline profiles, band by band. Scaled about its baseline alone, a tilted head would stand outside them on its stem side, by up to 0.009 stave spaces at a scale of 0.9 in the bundled fonts. The stem is unchanged.

**Its ledger lines** are measured from the drawn head: each end reaches at most the full extension `E` past it, and at least its minimum protrusion past it, `B` where it meets the note's own accidental and `B′` elsewhere ([Minimum Protrusion](#minimum-protrusion)). Stage 1 reserved each line at its minimum past the regular head, so Stage 5 only shortens it.

**Its accidental** keeps the white it has to its notehead: it moves in by the head's retreat, its contact with the regular head less its contact with the drawn one on the outline profiles, never nearer the note's other ink than its least distance, nor its own ledger lines at their minimum past the drawn head than its distance from them. The drawn head lies inside the regular one, so the accidental only ever moves in, into room its own head left, and its distance from its own notehead, which stays nearer its own note reads, is what it was.

**Shared noteheads.** Column assembly decides in Stage 1 whether voices at a unison share a notehead as if every scale were 1 ([H5](#h5-column-assembly)), so that the scale stays out of Stage 1; Stage 5 draws a shared head at the largest scale among the notes sharing it.

**Values.** Every scale is 1 by default, which draws every notehead at the font's size. Which values a house style scales, and by how much, is for the plates ([The Exploration](#the-exploration)).

### User Inputs

**Column drags.** The user sees the columns on the page and can drag them. A drag is stored as a transfer of ideal width between the column's two neighbouring gaps: the gap on the side the column moves toward loses `Δ`, and the gap on the other side gains it.

- **The transfer.** With both gaps ordinary, moving a column by `δ` takes `Δ = δ / (1 + σr)` when the system is stretched, `r` being the ratio at which Stage 4 places it through the stretch weights ([The Stretch Weight](#the-stretch-weight)), and `Δ = δ / (1 + r)` when it is compressed, `r` there the ratio at which Stage 4 places it in proportion. In general, as when a neighbouring gap is prestretched, or stands at its blocking width ([ADR-0037](0037-Measure-Distribution-Optimization.md#gaps-as-springs)), `Δ` is the least transfer that moves the column by `δ` under the springs Stage 4 places the system with, found exactly.
- **The clamp.** A drag is clamped at the current ratio, so that neither gap becomes narrower than its blocking width. At `r = −1` every gap is at its blocking width and no column can move.
- **What changes.** While both gaps' ideal widths stay at or above their blocking widths, the stack's sums are unchanged: a transfer leaves `Σ w`, `Σ` shrink and `Σ` stretch where they were. Where neither gap is a raised gap, every candidate system's ratio, and so the breaks, stay as they were, and only the dragged column moves. A raised gap's shrinking kink depends on its ideal width, so a transfer to or from one moves the kink, and a candidate system compressed beyond it may take another ratio; the breaks may then change. The stretch weights follow ideal widths one for one, so a transfer also leaves their sum where it was, and with it the ratio at which Stage 4 places a stretched system, unless the losing gap's weight reaches its floor; the system's other columns then move a little, and the breaks still hold.
- **When the sums change.** Under stretching, the clamp can let the losing gap's ideal width fall below its blocking width, while its width at the current ratio stays above it. This system's ratio is still unchanged, but the gap is now prestretched and the stack's sums change, so the breaks may change. It is a real request for more room.

Each transfer is attached to its column, identified by measure, rhythmic position and kind, since a breath mark can share an onset with a note, and for a grace column by its offset as well, since a grace group has several columns at one onset ([H19](#h19-order-of-kinds-at-one-onset)). Stage 2 applies it after the reductions, and clamps it there so that no ideal width falls below zero, ADR-0037's precondition: the gaps it was made against may have changed since. A reduction raises blocking widths only, so every constraint holds whatever the ideal widths, and a transfer can neither break one nor change what a reduction reserved. A transfer persists until the user removes it, or until an edit removes it as part of itself: when its column no longer exists, or when its measure is reformatted ([H14](#h14-removal-of-column-transfers)).

```clojure
(defn drag->transfer
  "The ideal width moved between a column's neighbouring gaps when the user
   drags it by delta (positive to the right) in a system placed at ratio r,
   under stretching the ratio at which the stretch weights place it: the left
   gap gains it and the right gap loses it. Both gaps ordinary, with
   stretchability sigma and stretch weights that follow their ideal widths.
   nil at r = -1, where no column can move. The caller clamps delta so that
   neither gap becomes narrower than its blocking width."
  [delta r sigma]
  (cond
    (>= r 0) (/ delta (+ 1 (* sigma r)))
    (> r -1) (/ delta (+ 1 r))
    :else nil))
```

**Barline drags.** A barline belongs to the measure it closes ([The Bar Boundary](#the-bar-boundary)). Dragging it makes one of two edits, and what persists is that edit, not a width: at another system's ratio the measure's width differs. ADR-0037 specifies both ([Editorial Control Mechanisms](0037-Measure-Distribution-Optimization.md#editorial-control-mechanisms)).

- **Mode (i): a transfer between the measure and the next.** The drag transfers ideal width between measure N and measure N+1, distributed over each measure's gaps, computed exactly against the current ratio as a column transfer is, so the barline lands under the pointer and the system's ratio is unchanged. It is one transfer attached to the barline, identified by measure, not two overrides, so that the coupling survives later edits. It is clamped where the gaps of the measure that loses width reach their blocking widths at the current ratio, and Stage 2 applies and clamps it as it does a column transfer. The two measures' sums change individually, so the breaks may change after release.
- **At a system's start or end.** A drag there acts on the page, not on the music: it changes its place's inset on that side, or a frozen system's own margin, fixes no measure and freezes nothing ([ADR-0037](0037-Measure-Distribution-Optimization.md#editorial-control-mechanisms)). How the user tells it apart from Mode (ii) at a system's end is not yet specified.
- **Mode (ii): the measure's width.** The drag sets N's ideal-width override, solved exactly so that the barline lands under the pointer after the system refits. The system's other gaps give or take room through their springs, the next measure is not edited, and the breaks may change. At a system's end, where the barline cannot move, the measure changes width by the distance dragged and its start moves.

While a drag lasts its system is frozen; whether the freeze remains afterwards is an application setting, each user's own and off by default. Off, the freeze ends with the drag however the drag ends, and the layout is that of the piece as the drag left it ([ADR-0037](0037-Measure-Distribution-Optimization.md#frozen-systems)). Both modes are also reachable from the keyboard in fixed steps, each an ordinary edit. Which mode is the default, and how the other is chosen, is [H21](#h21-barline-drag-modes).

**Measure-width overrides**, such as "stretch this measure", are specified by ADR-0037's [Width Overrides](0037-Measure-Distribution-Optimization.md#editorial-control-mechanisms). **The anchoring duration** may be pinned, and a new section begun with a value of its own ([H2](#h2-the-anchoring-duration)). **Element offsets**, such as dragging a dynamic or a text, are Stage 5 placements relative to the element's anchor. They are not spacing inputs.

**Drags are edits.** Every update of a drag is a backend edit, followed by a fetch of the paintlists it invalidates, as every visible change is under [ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md); no frontend draws a preview of a drag. Updates therefore arrive at the cadence of the pipeline's batched formatting ([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md#client-server-event-coordination)) and of invalidation delivery ([ADR-0031](0031-Frontend-Event-Driven-Architecture.md)), not at the pointer's: roughly six to ten updates a second, which is sufficient, so drags have no regime of their own ([H20](#h20-drags-as-edits)). Each update carries the value for the pointer's current position, never an increment, and one update is in flight at a time. Each is a transaction, and the whole drag is one undo step, under ADR-0015's rule for continuous gestures ([ADR-0015](0015-Undo-and-Redo.md#continuous-gestures-one-undo-step)).

### Inspection

Inspection shows the springs and why each has its widths. Its overlays are drawn from the cached results of Stages 2 to 4, with Stage 2's provenance ([Stages 1 and 2](#stages-1-and-2)). The backend generates them as paintlists, as it does everything that is drawn ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)); the frontend only requests and draws them.

- **The raster lane** shows each gap's spring, free or held; what holds a held one, from provenance; the ratio at which it is released, its kink; and each gap's share of the system's adjustment, which under stretching is the share its stretch weight gives it.
- **A lane per stave and per row of text** shows, for each pair of consecutive atoms, the distance given, the least distance needed and the ideal the pair would have alone, marked slack, tight or violated. Invariant 1 excludes a violation; the mark exists so that a failure is seen.
- **Minimum forms** are marked where Stage 5 drew an element short of its comfortable form, with how much of the way it got, what it gave way to (an accidental, a neighbouring ledger line, a notehead) and which setting set its minimum, so that a ledger line or accidental cut back by a tight system is visible as such.
- **Accidentals held nearer their own notes** by the setting are marked, and so are those for which it could not be met ([Stays Nearer Its Own Note](#stays-nearer-its-own-note)).
- **The system's width as a function of `r`**, as the breaker prices it, with its kinks and the tolerance.

In a full score, lanes are shown only for the staves that bind, or on demand. A layer for engravers states the same things in engraving terms, without `r`: how much room a gap has given up or gained, what holds it, and at what looseness it would be released. Line style distinguishes the gap classes: duration springs, clearance springs, fixed space, and grace springs if grace notes form columns ([H7](#h7-grace-notes)). Inspection never offers to disable the reduction of constraints spanning several columns ([ADR-0037](0037-Measure-Distribution-Optimization.md#constraints-spanning-several-columns)).

### Invariants and Property Tests

The boundary between Stages 1–2 and Stage 3 is specified by properties, tested generatively over random measures and random stacks. They are what lets the exploration change values without changing the architecture.

1. **No collision at any feasible ratio, before or after Stage 5.** For any rational `r ≥ −1`, placing the columns as Stage 4 does, in proportion to the ideal widths under compression and through the stretch weights under stretching, and as the breaker prices them by ADR-0037's `g_j(r)`, leaves no two contours of one stave or row of text overlapping with their minimum clearances, whether or not their atoms are neighbours. The same holds for what Stage 5 draws: an adjustment within its declared range keeps an atom's ink inside its contours; an element Stage 5 expands from its minimum form stays within the space Stage 4 gave, clear of everything already placed; and a loose element is placed clear of everything already placed ([Atoms and Contours](#atoms-and-contours)). The test draws the adjustments from their declared ranges, and the expansions from the full range between minimum and comfortable forms. It covers the blocks, rows and start forms at a break as well ([ADR-0058](0058-Variants-at-a-Break.md#invariants-and-property-tests) Invariant 7).
2. **Attachments never change duration space.** With durations and stem directions fixed, adding or removing accidentals, articulations or ledger lines, or displacing noteheads, changes no controlling duration and no ideal width of a gap leaving a column with duration, except where the barline's least distance at normal width raises a measure's last gap to keep that ink clear of the barline ([The Space Around a Barline](#the-space-around-a-barline), [H9](#h9-the-last-note-before-a-barline)). A grace group, if grace notes form columns ([H7](#h7-grace-notes)), may divide the duration space before its main note among its own gaps, but never changes its total.
3. **The duration table is monotone and sub-linear.** Its width never decreases as the duration grows, and its width divided by duration never increases.
4. **Stage 1 is independent of spacing parameters.** Changing the duration table, the anchoring duration, a clearance other than the vertical one, a spacing distance, `σ` or `ε` changes no Stage 1 output, minimum and comfortable forms included. Settings that change an atom's geometry, such as the minimum protrusions, the opening width and the vertical clearance, are inputs to Stage 1, not spacing parameters.
5. **Determinism.** Identical content gives identical contours, records and gap lists, whatever the order in which staves, measures and stacks are processed, and whatever sequence of edits produced the piece. A cache returns only what recomputation from the piece would give, and no value computed before an edit, the anchoring duration included, is otherwise an input to a result computed after it ([ADR-0037](0037-Measure-Distribution-Optimization.md#layout-is-a-function-of-the-piece)). Stage 5's expansions of minimum forms are identical whatever the order in which it meets them ([H22](#h22-minimum-forms)).
6. **Scale invariance.** Widths are in stave spaces at the system's stave size; changing that size changes none of them. A stave drawn at reduced size contributes contours scaled by its ratio, and text sized in absolute units is converted at the system's size.
7. **Drag neutrality.** A transfer between two gaps, neither of them raised by a constraint spanning several columns, that keeps both gaps' ideal widths at or above their blocking widths leaves the stack's `:min`, `:natural`, `:ideal`, `:ordinary-ideal`, `:prestretched` and `:raised` unchanged.
8. **Sound reduction.** After Stage 2, every constraint spanning several columns holds at every `r ≥ −1`, under ADR-0037's springs and through the stretch weights.
9. **Provenance is inert.** Recording provenance or not changes no width, record, ratio or break.
10. **Minimum forms never ask for room.** Replacing an element's comfortable form by a wider one, with its minimum form unchanged, changes no width, record, ratio or system break; only what Stage 5 draws.
11. **Stretch weights never move a system break.** Changing a setting read only for them changes no record, no ratio or cost Stage 3 computes, and no system break; for a system at or below its natural width it changes nothing at all.
12. **Weights equal to the ideal widths are the priced springs.** Stage 4, run with every gap's stretch weight equal to its ideal width, places every stretched system at the ratio the breaker priced: a test of Stage 4's solver against Stage 3.
13. **Minimum protrusions only reserve.** Raising `B` or `B′` never narrows a blocking width, and changes no ideal width or stretch weight.
14. **The full extension holds.** At `B = :full`, no ledger-line end that faces its own note's accidental is drawn shorter than `E`.
15. **Every end at or beyond its minimum.** Every ledger-line end is drawn at or above its minimum protrusion, in every system, measured from the notehead as drawn ([Notehead Scale](#notehead-scale)).
16. **Stage 5 settings never move a note.** Changing a setting read only in Stage 5, such as the accidental position, stays nearer its own note or the notehead scale, changes no width, record, ratio or system break; only what Stage 5 draws.
17. **An accidental stays nearer its own note where it can.** With that setting on, every accidental in every system has `d_prev ≥ k × d_own`, unless even its tightest offset cannot give it; such an accidental stands at its tightest offset, and the failure is reported.
18. **A barline guards every height.** At every ratio, no ink before or after a barline, above, below or within the stave, stands nearer the barline than its least distance at that ratio: `q` for a stroke, otherwise `m` at normal width and above, and under compression a distance between `m` and `m_min` in proportion to the ratio. A postamble's ink is held the same way ([ADR-0058](0058-Variants-at-a-Break.md#invariants-and-property-tests) Invariant 8).
19. **A change after a barline keeps the barline's distance.** At every ratio, a key or time change after a barline stands at the barline's least distance at normal width, the first item of a rigid row ([ADR-0058](0058-Variants-at-a-Break.md#rows-of-items-are-rigid-wherever-they-stand)), and no Stage 5 adjustment moves it nearer.
20. **The gap after a barline is never prestretched.** Its blocking width never exceeds its ideal width, whatever its first atoms, while its settings keep their order.
21. **Rhythmic order holds.** At every ratio, in every stave, each notehead begins at least its clearance after the previous atom's noteheads and dots end.

## The Exploration

The architecture is fixed so that the exploration can only change values and inputs, never add a pass. It is how the open items close.

- **Parameters are data.** The duration table, the anchoring rule, the clearances, the optical corrections, the elasticities, the settings of the space around a barline, and the minimum and comfortable forms live in a house-style structure. Each value records its source, its date and its status: provisional, verified against the literature, or measured.
- **A principle begins with the eye.** The trained eye notices what looks wrong, or natural, and names the principle; the reference model shows its consequences in every case at once, and printed engraving is part of the same loop ([ADR-0057](0057-Reference-Model-of-the-Spacing-Pipeline.md#the-exploration)).
- **The reference is printed engraving.** Editions in the plate-engraving tradition are measured: the stave space from the stave lines; the distance from one notehead's left edge to the next, and the white space between them; each for every duration, in loose and in tight systems of the same edition. Each measurement records the edition, page and system. The output of other notation programs is not used.
- **The procedure** is measurement, then a value in the house-style data, then the register entry updated with its date and evidence. The property tests hold throughout.

What it decides is listed in [Open Items](#open-items). Several items share evidence. The same measurements of loose and tight systems settle the duration table ([H1](#h1-the-duration-table)), the behaviour of very short values ([H8](#h8-very-short-values-under-stretching)), what the eye keeps under compression ([H16](#h16-distance-or-white-space)) and how far small things give way ([H22](#h22-minimum-forms)).

## Open Items

| ID | Item | Form | Stage | Decided by |
|---|---|---|---|---|
| [H1](#h1-the-duration-table) | The duration table | Ideal width | 2 | Measurement |
| [H2](#h2-the-anchoring-duration) | The anchoring duration | Ideal width | Before 2 | Reasoning, then measurement |
| [H3](#h3-optical-corrections) | Optical corrections | Ideal width | 2 | Settled in part: design; the size by measurement |
| [H4](#h4-clearances) | Clearances | Blocking width, ideal width | 2 | Literature and measurement |
| [H5](#h5-column-assembly) | Column assembly | Contour | 1 | Literature |
| [H6](#h6-ledger-lines) | Ledger lines | Contour (minimum form) | 1, 5 | Literature and measurement |
| [H7](#h7-grace-notes) | Grace notes | Raster, ideal width, contour | 1–2 | Measurement |
| [H8](#h8-very-short-values-under-stretching) | Very short values under stretching | Ideal width | 2 | Measurement |
| [H9](#h9-the-last-note-before-a-barline) | The last note before a barline | Gap class | 2 | Settled in part: design; the rest by experiment |
| [H10](#h10-no-break-material-and-the-system-start) | No-break material and the system start | Variant at a break | 2–3 | Settled by ADR-0058 |
| [H11](#h11-elasticity-by-gap-class) | Elasticity by gap class | Parameter | 2–4 | Measurement, with ADR-0037 |
| [H12](#h12-elements-that-reserve-room) | Elements that reserve room | Constraint | 1–2 | Settled in part by ADR-0058; the rest design and measurement |
| [H13](#h13-multi-measure-rests) | Multi-measure rests | Constraint | 1–2 | Literature |
| [H14](#h14-removal-of-column-transfers) | Removal of column transfers | User input | 2 | Design |
| [H15](#h15-verification-against-gould-and-ross) | Verification against Gould and Ross | All | — | Literature |
| [H16](#h16-distance-or-white-space) | Distance or white space | ADR-0037 fitting rule | 3–4 | Stretching settled: reasoning; compression by measurement |
| [H17](#h17-the-controlling-duration-rule) | The controlling-duration rule | Ideal width | 2 | Reasoning and measurement |
| [H18](#h18-locality-within-a-bar) | Locality within a bar | Ideal width | 2 | Measurement |
| [H19](#h19-order-of-kinds-at-one-onset) | Order of kinds at one onset | Raster | 2 | Literature |
| [H20](#h20-drags-as-edits) | Drags as edits | User input | — | Settled: design, with ADR-0015, ADR-0028 and ADR-0038 |
| [H21](#h21-barline-drag-modes) | Barline drag modes | User input | — | Design |
| [H22](#h22-minimum-forms) | Minimum forms | Contour | 1, 5 | Literature and measurement |
| [H23](#h23-stays-nearer-its-own-note) | Stays nearer its own note | Contour; blocking width in its variant | 5; 2 in its variant | Design and measurement |
| [H24](#h24-lines-under-their-own-accidental) | Lines under their own accidental | Contour | 5; 1 in its variant | Design |
| [H25](#h25-the-opening-width) | The opening width | Contour | 1 | Measurement, with ADR-0056 |
| [H26](#h26-changes-before-a-note) | Changes before a note | Contour (minimum form); blocking width | 1–2, 5 | Settled in part by ADR-0058; the rest design, with reference models of key and time signatures |

### H1: The duration table

The default table's entries, dotted and tuplet entries included; a piece may have a table of its own ([Ideal Widths](#ideal-widths)). Two starting points:

- **As recorded from Gould and Ross**, provisional ([H15](#h15-verification-against-gould-and-ross)): sixteenth 1.3–1.5, eighth 2.5, quarter 3.5, half 5.0, whole 4.8–5.0.
- **LilyPond's default**, with an anchoring duration of an eighth ([Prior Art](#prior-art)): thirty-second 1.5, sixteenth 1.8, eighth 2.4, quarter 3.6, half 4.8, whole 6.0.

The recorded values are not self-consistent:

- A rule of √2 per doubling, a constant factor, fits the eighth, quarter and half. It would give 1.75 for the sixteenth and 7.0 for the whole note.
- A constant step per doubling, the logarithmic form LilyPond and Gourlay use, fits those three as well, and fits the recorded sixteenth better.
- At 1.3–1.5 the sixteenth sits at or near its collision limit: Bravura's black notehead is 1.18 wide, leaving 0.1–0.3 of air.
- The recorded whole note, at 4.8, is smaller than the half note at 5.0, which the table cannot hold (Invariant 3). The observation belongs to [H9](#h9-the-last-note-before-a-barline).

These recorded values presuppose a prevailing value of about a quarter ([H2](#h2-the-anchoring-duration)).

### H2: The anchoring duration

Whether `d_ref` is fixed, set by the user, or derived from the music; over what scope (bar, section, piece); and by what statistic. What is already fixed is listed under [Ideal Widths](#ideal-widths).

Starting point: LilyPond's. It takes the shortest duration that starts in each measure, uses the most frequent of these across the piece, and never goes above a dotted eighth (`base-shortest-duration`, 3/16 by default), with sections the user can begin.

This item needs reasoning in depth before measurement:

- A fixed anchor leaves fast music at its collision limit at its ideal widths, with no room to compress and a cost that cannot see the crowding.
- An anchor derived from the music couples a section, so one edit can re-space it. A statistic such as LilyPond's can change when a single bar changes. Damping it by remembering earlier values would make the anchoring duration depend on the order of edits, which [Ideal Widths](#ideal-widths) excludes; a value that must hold is pinned by the user, as part of the piece.
- The engraver's dominant value is a pulse, whereas LilyPond's statistic is the most common shortest value. Which of the two the anchor follows is part of this item.

### H3: Optical corrections

**Settled.** The one optical correction is for opposite stems: a setting, off by default, that applies only in a layout with one stave. Rests and wide noteheads have none ([Ideal Widths](#ideal-widths)). With one stave there is nothing to combine, and the correction always falls in the gap between the two notes.

Three questions remain, with starting points from LilyPond:

- **How large it is.** LilyPond's is 0.5 stave spaces for stems that overlap completely, and is scaled by how far they overlap; its source cites Wanske for it. Proposed: the overlap is taken from the interval between the two notes. For two stems of the normal length, 3.5, the interval is the height they share, up to an octave, and it is known in Stage 1 for beamed notes as for others.
- **An up-stem before a barline, and an up-stem after a rest.** Whether the correction holds there too. LilyPond gives the first half its correction for opposite stems, up to a quarter space.
- **Stems in the same direction.** Whether they need a correction where the notes lie far apart in height. LilyPond's is 0.25, omitted when accidentals stick out of the right-hand note; under Invariant 2 that condition cannot be adopted as it stands.

LilyPond's exceptions, a correction of its own under a kneed beam and none after an unbeamed note with a long flag, are reference points, not rules: the correction applies under one condition that holds for every configuration.

### H4: Clearances

The values of the clearances ([Blocking Widths](#blocking-widths)): between ink and ink; between a ledger line and an accidental; rhythmic order's; the ideal clearance after a breath mark or caesura; the vertical clearance; and the vertical reach between a ledger line and another note's accidental. The space around a barline is not among them: the barline's settings govern it ([The Space Around a Barline](#the-space-around-a-barline)). The vertical reach is 0 by default, for a note's own accidental as for another's: a ledger line and an accidental meet only in the line's own band, as the minimum protrusions measure ([Minimum Protrusion](#minimum-protrusion)), and a line can run in between a sharp's crossbars. Whether a house style raises either, so that lines stop short of the accidental's ink above and below them, is for the plates. The literature describes accidentals largely through examples rather than measurements, especially in chords.

**Successive columns.** With noteheads alone, two heads a second apart in successive columns, the higher first, would be allowed 1.09 between origins by Bravura's outlines and the placeholder clearances, less than a notehead's width, because the clearance acts only within the vertical clearance. Rhythmic order holds them at 1.38, a notehead's width and the placeholder clearance ([Blocking Widths](#blocking-widths)). Its clearance is open here with the rest.

**Ink that overlaps in height by a hair.** Bravura's double sharp is 1.008 stave spaces tall, so on a note a third below the previous one it reaches 0.008 into the previous notehead's lowest band, and no vertical clearance of 0 or more lets it tuck under that notehead. LilyPond has two settings that bear on this (Internals Reference, 2.24): `skyline-vertical-padding`, the vertical padding of a column's skylines (0.15 for a NoteColumn, 0.08 for a PaperColumn), the counterpart of the vertical clearance; and `extra-spacing-height`, a pair added to an object's vertical extent for horizontal spacing only, for each kind of object. The vertical clearance may therefore go below 0 ([Blocking Widths](#blocking-widths)), as one value named by its situation and never by a pair of glyphs. The value from which that double sharp tucks under the notehead is the font's: −0.01 in Bravura, −0.10 in Leland, −0.30 in Petaluma.

### H5: Column assembly

The rules for seconds in chords, offsets between voices (including which voice is displaced), shared unisons, stacking accidentals, aligning dots and placing arpeggio signs. They may warrant a decision of their own. This ADR fixes that they run in Stage 1 and produce the atom's geometry, including, for an accidental, its minimum and comfortable distances from its notehead ([H22](#h22-minimum-forms)), and that a unison is shared or offset as if every notehead were at its regular size ([Notehead Scale](#notehead-scale)).

### H6: Ledger lines

The shortest acceptable ledger line: the values of the two minimum protrusions ([Minimum Protrusion](#minimum-protrusion)), which form the ledger line's minimum and from which blocking widths are computed; and how Stage 5 lengthens ledger lines into the space Stage 4 gives, up to their full extension. Neighbouring ledger lines that compete for the same space share it by [H22](#h22-minimum-forms)'s rule.

Two further settings are candidates, each read only in Stage 5 and each only ever shortening a line, so neither asks for room (Invariant 10):

- **An even stack**: all of a note's ledger lines on one side take the shortest extent among them, so a lower line is never shorter than the one above it. It gives up the length a line gains where an accidental’s outline leaves room.
- **Symmetric ends**: each ledger line is shortened equally at both ends.

Whether either is needed, and its default, is for the plates.

### H7: Grace notes

Whether grace notes are part of the main note's atom or form columns of their own, and their spacing. The starting point:

- **Columns of their own, timed backwards from the main note.** A grace note's offset is its position within its group as the timewalk gives it, counted from zero by written durations ([ADR-0014](0014-Timewalk.md) §5), minus the group's total written duration: minus its own written duration and those of the grace notes after it, so that the group ends at its main note. Inside tuplets the timewalk scales those positions by the product of the ratios of the tuplets that contain the group (`walk-item!` in `ooloi.shared.ops.timewalk`), and the total is taken on the same scale. Stage 1 derives the offsets, and they order raster columns and nothing else. The positions [ADR-0035](0035-Remembered-Alterations.md) gives grace notes for accidentals and playback depend on tempo, and are never used for spacing.
- **Width from the preceding gap.** The group's ideal width is taken out of the duration space of the gap before its main note, at most all of it, so that the total does not change (Invariant 2) and the bar lengthens only where blocking widths require it. A group last in its measure takes it from the bar's last gap, which runs to the barline ([H9](#h9-the-last-note-before-a-barline)).
- **At the start of a measure.** A group at position 0 of a measure after the first is displayed after the barline, though it sounds at the end of the previous measure ([ADR-0035](0035-Remembered-Alterations.md)). What precedes it is the space after the barline, or after a change at the start of the measure, or at a system start the leading gap's system-start form, after the preamble block and the row after it, so the stack holds no duration space before it. How a group sits within that start form is [ADR-0058](0058-Variants-at-a-Break.md#open-items) V7. Taking the width from the previous measure's last gap would cross the stack boundary, against [The Bar Boundary](#the-bar-boundary). Whether the group then counts as ink before its main note's origin, so that the barline's settings govern it as they govern an accidental ([The Space Around a Barline](#the-space-around-a-barline)), is open.
- **Elasticity.** Grace gaps have no stretchability, so a group keeps its spacing as the system loosens. That changes ADR-0037's interface, and belongs to [H11](#h11-elasticity-by-gap-class). Their stretch weight in Stage 4 is open too: `s = w` would let a group stretch with the system, and faster than the short values beside it ([The Stretch Weight](#the-stretch-weight)).
- **Widths.** Grace notes take no part in the controlling duration ([Ideal Widths](#ideal-widths)); grace columns take their widths from a grace table, starting from LilyPond's values, 1.6 and 0.8 in place of 2.0 and 1.2.
- **After-graces.** A grace group always precedes an item, so after-graces attach to the following column rather than to a fixed fraction of the previous note's duration. Where engravers place them is a question for the plates.
- **Across staves**, grace columns merge by offset, so groups with different written durations share no columns, and their last notes need not align. This too is a question for the plates.

This keeps what LilyPond's `strict-grace-spacing` intends, that grace notes do not lengthen the bar, while keeping their columns in the raster, so that their accidentals count and their room is checked ([Prior Art](#prior-art)). Grace notes may warrant a decision of their own.

### H8: Very short values under stretching

Values whose ideal width lies below their blocking width are prestretched. They stay at their blocking width as the system stretches, until their kink, while everything else gains space. Whether a run of thirty-seconds should stay packed in this way, or the table should keep very short values above their blocking widths, is a matter of the table ([H1](#h1-the-duration-table)), settled by measurement.

The tolerance bounds how far a system stretches. At tolerance 200, ADR-0037's documented starting point, no system chosen within the tolerance has `r` above about 1.26, so in such a system a gap whose kink lies above that is never released ([ADR-0037](0037-Measure-Distribution-Optimization.md#calibrating-the-adjustment-ratio)). A frozen system, and a system of a part broken without the tolerance because no segmentation of it met it, can stretch further. With an eighth as the anchoring duration and LilyPond's table, beamed thirty-seconds have an ideal width of 1.5. Before a note carrying a double flat the kink is about 1.77 even with no clearance and no least distance between the accidental and its notehead ([H22](#h22-minimum-forms)); with both at a provisional 0.2 the gaps before flats (1.31) and sharps (1.44) are held too. The anchoring duration moves this ([H2](#h2-the-anchoring-duration)): with a sixteenth, a thirty-second is 1.8 and the double flat's kink lies between 1.14 and 1.58, so the gap is held unless the two come to less than about 0.11; with a thirty-second, it is 2.4, and every such gap is released.

### H9: The last note before a barline

**Settled.** The bar's last note has its space up to the barline, which belongs to its measure, its thickness included, as LilyPond measures it. The borrowing from the last note decides how much of the barline and of the space after it comes out of that space, from none to all of it, so the rhythm can run on across the barline without the last note's space crossing the stack boundary; a measure borrows wherever it falls ([The Space Around a Barline](#the-space-around-a-barline)). The recorded observation that a whole note alone in its bar is spaced like a half note bears on the borrowing's default.

Three questions remain:

- **The least distance at normal width and attachments.** Before a barline, the least distance at normal width keeps any ink clear of the barline, attachments included, so an attachment can raise the last gap's ideal width. An eighth-note chord with a second, its upper notehead displaced to the right of its up-stem, widens its bar at normal width. Invariant 2 makes this its one exception. Two alternatives stay open for experiment:
  - **The note's own ink only, at normal width.** The least distance at normal width counts the noteheads in their normal positions, the stem, the flag and the dots; attachments are held back by the least distance at full compression alone, through the blocking width. Invariant 2 then holds without exception, and an attachment may stand nearer the barline than `m` at normal width.
  - **A spring with a least width at normal width.** The last gap keeps its duration space as ideal width and gains a least width at normal width, from which it shrinks to its blocking width under compression. Invariant 2 holds without exception, but ADR-0037's springs gain a form, and its interface with them.
- **Dots near a barline.** At heavy compression a dotted last note in the second or third space can bring its dot to the least distance from the barline, near where Bravura's repeat dots stand (`repeatBarlineDotSeparation`, 0.16), so that it may read as half a repeat sign. It bites only near `r = −1`, and is the likeliest reason for a separate least distance before the barline.
- **Borrowing before a change within a measure**: whether the borrowing applies to the space before a clef, key or time change within a measure, which runs up to the change.

### H10: No-break material and the system start

**Settled by [ADR-0058](0058-Variants-at-a-Break.md).** Every barline carries three records, for no break, a system's end and a system's start:

- **Barlines that start a section.** What one adds mid-system beyond the form it takes at a system's end is fixed space in `mid[k]`; at a break its form at a system's start stands in the rigid row of `start[k]` ([ADR-0058](0058-Variants-at-a-Break.md#the-blocks-are-rigid)).
- **Cancellation naturals** never stand at a system start: a key change's naturals stand with it mid-system and in the postamble ([ADR-0058](0058-Variants-at-a-Break.md#the-blocks-are-rigid)).
- **The space at a system start.** The preamble is a rigid block that ends at its last item, and the space after it is the leading gap's system-start form, a spring measured from the block's right edge, with the settings of the kind of item the row ends with ([ADR-0058](0058-Variants-at-a-Break.md#the-approach-to-the-music-is-a-spring)).
- **The postamble** is a rigid block in `end[k]`, its distances those for its pairs of items ([ADR-0058](0058-Variants-at-a-Break.md#the-blocks-are-rigid)).

### H11: Elasticity by gap class

Whether any class of gap, the barline gap first, needs elasticity of its own:

- **On the shrinking side**, a weight per class depends on ADR-0037's alternative 3. The leading gap's system-start form is a candidate class here too ([ADR-0058](0058-Variants-at-a-Break.md#open-items) V3).
- **On the stretching side**, a stretchability per class changes ADR-0037's interface.
- **Drags.** A column dragged between gaps of different classes no longer leaves the stack's stretch unchanged.

The space after a barline is settled on the stretching side without a stretchability of its own: the breaker prices it with `σ × w` like any gap, and Stage 4 shares out the room through its weight, `k_D × D` ([The Space Around a Barline](#the-space-around-a-barline)). Its settings fix its width at normal width and at full compression; how it shrinks between the two is the baseline, and whether it should yield only in cramped conditions is still this item. Two further candidates:

- **Width overrides.** A measure-width override scales every gap, the space after a barline included ([ADR-0037](0037-Measure-Distribution-Optimization.md#editorial-control-mechanisms)); whether that space should take part is open.
- **The grace class**, with no stretchability ([H7](#h7-grace-notes)). A gap with `σ = 0` has no kink, so a held grace gap is never released, and ADR-0037's `add-kinks` would have to pass over it as it passes over a gap of zero ideal width. Under stretching, the span from the note before a grace group to its main note then grows by `σ` times the group's ideal width less than the same span without the group, unless the rest of the preceding gap takes over the group's stretch.

The share bars of the inspection view, each gap's share of the system's adjustment ([Inspection](#inspection)), are the instrument for judging them.

### H12: Elements that reserve room

Several questions belong here:

- Which elements reserve horizontal room by default: dynamics, text, chord symbols, fingerings, figured bass.
- The minimum lengths of hairpins, glissandi and tremolos between notes.
- The room for laissez-vibrer ties.
- The minimum gaps of lyrics, and how a syllable aligns with its note.
- What constraints across a barline need at a break. Tie continuations and glissando ends at a system start are settled: constraints inside the leading gap's system-start form ([ADR-0058](0058-Variants-at-a-Break.md#the-approach-to-the-music-is-a-spring)). Exact break forms for the rest, a tie or glissando starting at a system's end, a hyphen at a system's end, a syllable overhanging a system's start, are ADR-0058 V5.

### H13: Multi-measure rests

The width of a multi-measure rest. The space a measure rest needs within its measure is under [The Raster and Gap Classes](#the-raster-and-gap-classes).

### H14: Removal of column transfers

What counts as reformatting a measure, so that the engine removes its transfers. This is specified with the editing commands. Removing a transfer is part of the edit that causes it, made by the editing command rather than by formatting, carried in that edit's transaction and undone with it, as ADR-0037 requires of every change to layout data ([ADR-0037](0037-Measure-Distribution-Optimization.md#layout-is-a-function-of-the-piece)).

### H15: Verification against Gould and Ross

The values recorded here as Gould's and Ross's have not been checked against the books: the duration table in [H1](#h1-the-duration-table) and the orders [H19](#h19-order-of-kinds-at-one-onset) records from Gould pp. 7, 93 and 436, which were read in excerpts and are provisional until checked against the book. Each needs a page reference before it is called verified.

### H16: Distance or white space

The two candidates for sharing compression behave differently:

- **ADR-0037's baseline** shrinks each gap in proportion to its room above its own minimum. White space then shrinks fairly evenly, and the ratios between notehead distances flatten.
- **Its alternative 3 with `v ≡ 1`** keeps the distance ratios exactly until gaps block, and squeezes the white space around short notes hardest.

Which one engravers kept is measurable in printed editions: the same values in loose and tight systems of one edition, with distance and white space each measured. The choice belongs to ADR-0037; the evidence comes from here. Under stretching the question is settled: only the white space stretches, so the ratios between white spaces hold at every looseness ([The Stretch Weight](#the-stretch-weight)). Whether compression should read the same way is open.

### H17: The controlling-duration rule

The shortest note sounding at a column sets its gap's space. Where another stave's onsets fall inside a value, the rule can space equal values unequally.

Take a dotted quarter and an eighth against two quarters, with a quarter at 3.5 and an eighth at 2.5. The gap after the second quarter's onset is controlled by that quarter until the eighth begins (1.75), and by the eighth after it (2.5). The two quarters therefore get 3.5 and 4.25.

Whether that is right, or each stave's own rhythm should be weighed, is open. LilyPond shares the rule.

### H18: Locality within a bar

ADR-0037 asks who pays when a bar needs more room than its proportions give, such as a run of thirty-seconds between a half note and a quarter. Its answer is that, under one adjustment ratio, every gap in the system pays.

Locality would have the long values of the same bar give room to the short ones before any fitting. That is a rule on ideal widths within a bar, formed in Stage 2. Whether it is needed is settled by measurement. The anchoring duration ([H2](#h2-the-anchoring-duration)) is a different matter: an anchor per bar would widen the whole bar, long values included.

### H19: Order of kinds at one onset

Columns that share an onset, and the ink of the changes before a column, come in a fixed order, so that a column transfer can name its column ([User Inputs](#user-inputs)) and a change stands in the same place in every stave. The provisional order is a breath mark or caesura, then a clef change, then a key signature change, then the grace notes by offset, if they form columns ([H7](#h7-grace-notes)), then the note column; a clef change may instead follow the grace notes, as below. Clef, key and time signature changes form no columns: the order places their ink before the column that follows them ([The Space Around a Barline](#the-space-around-a-barline)). A time signature changes only at the start of a measure ([ADR-0033](0033-Time-Signature-Architecture.md)), where it follows the key signature; a clef change there is drawn before the barline ([The Bar Boundary](#the-bar-boundary)).

What the literature reached so far says, the Gould pages read in excerpts and provisional ([H15](#h15-verification-against-gould-and-ross)):

- **A breath mark first.** Gould places it just before the following note or barline (p. 436), and LilyPond's horizontal order before a clef (`break-align-orders` in `scm/define-grobs.scm`). Placed there, as a column of its own at the following onset, it closes the space of the note before it and lengthens the bar by its width and the clearance after it. Placed instead at the end of the note it follows, it travels with that note, as part of its atom's contour ([Formatter Conditions and Plugins](#formatter-conditions-and-plugins)), within that note's space, and takes room only where it would collide. Ooloi supports both; which applies, by house style or for each breath mark, is not yet specified.
- **A clef before a key signature**, as at a barline: Gould (p. 93) and LilyPond's order agree.
- **A clef before or after grace notes.** A clef before the grace notes is the default of the MNX format, which records a clef after the grace notes, and a clef within a run of them, as cases of their own. One engraved example in Gould (p. 7) places a grace note before a clef change. The two orders read differently: a clef before the grace notes applies to them, while one after them applies only from the main note, so the grace notes are read in the clef in force before it. Ooloi supports both; how a score records which order a clef change takes is not yet specified.
- **Not found**: where a key signature goes relative to grace notes, and the order of a breath mark and a caesura at one point. Gould has been read only in parts.

These are starting points; the literature and printed engravings decide ([Sources of Truth](#sources-of-truth)).

### H20: Drags as edits

**Settled.** Every update of a drag is a backend edit ([User Inputs](#user-inputs)), so a drag updates at the cadence of the pipeline's batched formatting, about 100 ms ([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md#client-server-event-coordination)), and of invalidation delivery, about 50 to 100 ms ([ADR-0031](0031-Frontend-Event-Driven-Architecture.md)), not at the pointer's: roughly six to ten updates a second. That cadence is sufficient, and drags have no regime of their own. The documented latency target for a visible edit, under 150 ms at the 95th percentile ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)), sets no rate.

**What an update costs.** An update re-runs only what its edit invalidates. Stage 1 is untouched: a spacing drag changes ideal widths, never content, and no Stage 1 result depends on them ([Stages 1 and 2](#stages-1-and-2)). Stage 2 re-runs for the stacks whose gaps the drag changes, one for a column drag and one or two for a barline drag. A column drag leaves every stack's sums as they were unless a gap becomes prestretched ([User Inputs](#user-inputs)), and a barline drag freezes its system ([ADR-0037](0037-Measure-Distribution-Optimization.md#frozen-systems)), so an update refits the one system being dragged, and no break moves and no later system is refitted. Stages 4 and 5 run for that system, and the paintlists it invalidates are fetched only by the clients displaying them ([ADR-0022](0022-Lazy-Frontend-Backend-Architecture.md)). With one update in flight, a dragging client asks for no more work than the pipeline completes, however fast the pointer moves.

Each update is a transaction, and the drag is one undo step however many transactions it takes, under ADR-0015's rule for continuous gestures ([ADR-0015](0015-Undo-and-Redo.md#continuous-gestures-one-undo-step)): the gesture carries an identifier, each of its transactions amends the entry its first one pushed, and another client's entry coming on top splits it in two. Each update carries the value for the pointer's current position, never an increment, and one update is in flight at a time, since the server runs a client's requests concurrently.

### H21: Barline drag modes

Which of a barline drag's two modes ([User Inputs](#user-inputs)), the transfer between the measure and the next or the measure's own width, a drag takes by default, and how the other is chosen: a toggle, or a modifier key other than Option and Ctrl, which make a change global ([ADR-0061](0061-Local-and-Global-Changes-in-the-User-Interface.md)).

### H22: Minimum forms

Which elements besides ledger lines have a minimum form, what each element's minimum and comfortable forms are, and the fixed rule by which expansions that compete for the same space share it ([Atoms and Contours](#atoms-and-contours)).

- **Ledger lines**: the minimum protrusions on either side ([Minimum Protrusion](#minimum-protrusion)) and the full extension `E` ([H6](#h6-ledger-lines)).
- **Accidentals**: the least and the comfortable distance from an accidental to its notehead, and its distance and vertical reach from its own ledger lines, set by column assembly ([H5](#h5-column-assembly)). Whether accidentals in a stack also have a compact and a comfortable arrangement, or only their distance from the noteheads gives way, is part of this item. So is which ledger-line ends count as facing a note's own accidental when accidentals are stacked in a chord.
- **Other candidates**: dots and their distance from the notehead, articulation offsets beside the note, and the arpeggio sign's distance from the chord.
- **Sharing.** Competing expansions, such as the ledger lines of neighbouring notes, share the free space by a rule that depends only on the geometry, never on the order in which Stage 5 meets them (Invariant 5). Starting point: each expansion receives an equal share of the free space, and whatever one of them cannot use, because it reaches its comfortable form first, goes to the other. Between an accidental with its own ledger lines and the previous note's ledger lines facing it, the accidental position decides instead ([Accidental Position](#accidental-position)).

The same measurements of loose and tight systems that settle [H1](#h1-the-duration-table) show how far ledger lines and accidentals give way in printed engravings.

### H23: Stays nearer its own note

Three questions remain about the setting ([Stays Nearer Its Own Note](#stays-nearer-its-own-note)):

- **Ink at nearby heights.** A previous notehead counts fully where it meets the accidental by the vertical clearance, and not at all elsewhere. Whether nearness should instead fall off with the vertical distance, as the eye's does, is for the reference model's switches ([ADR-0057](0057-Reference-Model-of-the-Spacing-Pipeline.md#the-exploration)). The true distance between the inks would make the offset at which the condition binds irrational; the larger of the horizontal and the vertical gap keeps it exact.
- **Where there is no previous notehead.** What the setting does where the previous atom is a rest, and where a barline or a system start comes between the accidental and the previous atom.
- **A variant that adds space.** The setting could instead be enforced in Stage 2, so that the tightest configuration already meets it: as a blocking width, or as a constraint spanning several columns where the two atoms are not neighbours. With `c_prev` the contact from the previous atom's noteheads to the accidental and `c_own` from the accidental to its notehead, both origin to origin and band by band ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md#where-two-glyphs-meet)), and `d_own` the accidental's distance from its notehead at its tightest offset, the distance between the two atoms' origins must be at least `c_prev + c_own + (1 + k) × d_own`. It fits [the four forms](#the-four-forms) and needs no new pass, but it reserves room, so it moves notes and can move breaks. The setting would then have three values: off, by shortening ledger lines, and by adding space. At `B = :full`, once the difference between the accidental's comfortable and least distances from its notehead is spent, it is the only way left to meet the condition.

### H24: Lines under their own accidental

A candidate setting, a switch, on or off: a note’s own-side ledger lines are drawn at full length under a tight accidental, which stands over them. One question must be settled before it is specified, because its two answers are read in different stages:

- **Keep the tightest offset.** The accidental stays at its tightest offset, where stave 4 of the ledger-settings figure places it, and its own-side lines are drawn at full length under it. The setting is read only in Stage 5, so no note or system break moves (Invariant 16).
- **Come in to the least distance.** With the lines no longer in its way, the accidental comes in to its least distance from its notehead ([H22](#h22-minimum-forms)). The setting is then a form, read in Stage 1: contours change, and notes and system breaks can move.

With the figure’s outline profiles and placeholders, the least distance and stave 4’s tightest offset are both 0.2 stave spaces: the sharp’s own lines do not hold it away from its notehead.

### H25: The opening width

The value of the opening width `h` ([Opening Width](#opening-width)), for the plates to decide; and whether a font designer’s declared cut-outs are honoured as openings regardless of `h` ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md#open-items), G6).

### H26: Changes before a note

Within a measure, a clef, key or time change is ink before the column that follows it; after a barline it stands in a rigid row ([ADR-0058](0058-Variants-at-a-Break.md#rows-of-items-are-rigid-wherever-they-stand)). Its settings govern its distance to whatever follows it ([The Space Around a Barline](#the-space-around-a-barline)). Its stretch `k_D` is 0. Open, to be settled with reference models of key and time signatures:

- **The defaults** of the standard distance, the least distance at normal width and the least distance at full compression after a clef change, a key change and a time change: nine values. LilyPond's values are a reference ([Prior Art](#prior-art)). Translated into these settings they give candidates, not decisions:

  | After | LilyPond's `space-alist` entry | Candidate `D` / `m` / `m_min` |
  | --- | --- | --- |
  | A clef change | `(next-note . (extra-space . 1.0))` | 1.0 / 0.5 / 0.25 |
  | A key change | `(first-note . (shrink-space . 2.5))` | 2.5 / 1.5 / 1.25 |
  | A time change | `(first-note . (semi-shrink-space . 2.0))` | 2.0 / 1.25 / 1.0 |

  LilyPond measures each distance from the right edge of the item to the next column, which its code suggests is the notehead's left edge. At the ideal width it keeps the padded outlines at least 0.3 apart, and its rods hold them a default padding of 0.1 apart at the limit; the candidate least distances add the padding LilyPond gives the item (1.0 after a key signature, 0.8 after a time signature) and the following ink to those two figures. A key signature has no `next-note` entry, so its 2.5 holds within a measure as at a measure's start. Translated the same way, LilyPond's barline gives 0.9 / 0.5–0.6 / 0.3–0.4 against this ADR's 1.0 / 0.5 / 0.25, so the candidates are a starting place, within about a tenth of a stave space.
- **The stretch after a clef change.** LilyPond agrees that the space after a key or time change does not stretch, since its shrinkable spaces have no stretchability, but lets the whole space after a clef within a line stretch: `k_D` 1 in these terms, where this ADR has 0.
- **Items in a row: settled by ADR-0058.** A row of items is rigid, each distance the one for its pair of kinds of item, as LilyPond keys them, measured from box to box at every ratio ([ADR-0058](0058-Variants-at-a-Break.md#settings)). After a barline, the distance to a time signature is one of them; the distance to a key signature is [ADR-0058](0058-Variants-at-a-Break.md#open-items) V8.
- **After a barline: settled by ADR-0058.** A change after a barline stands in a rigid row, and its distance to its note is a spring with the settings of its kind, so at normal width it stands at its standard distance from its note ([ADR-0058](0058-Variants-at-a-Break.md#rows-of-items-are-rigid-wherever-they-stand)). Rows of changes within a measure are ADR-0058 V12.
- **A stave with no atom at the change's onset.** A key change appears in every stave, but a stave may have a measure rest there, which is not on the raster, or a note held through the change; a part may have nothing else in the measure. What the change belongs to in such a stave, and in a measure with no column at its onset, is open.
- **Changes as walls**, or whether ink high above or far below the stave may pass over them.
- **The least distance to a stroke after a change**, as after a barline, or not. On Bravura's outlines only the percussion clefs, the natural and the digit 1 have a straight edge on their right side, the digit's set 0.19 in from its rightmost ink; the G, F and C clefs, sharps, flats and the other time-signature glyphs have none. After key and time changes the candidate least distances exceed 0.5. The least distance to a stroke could therefore apply after every kind of item, as a property of strokes rather than of barlines, and bind only after a percussion clef.

## Consequences

**Positive:**

1. **One place for every rule.** Every horizontal rule is located by its form and the stage that produces it, and Stages 3 and 4 stay free of engraving rules.
2. **A safe exploration.** Values change; passes do not. The property tests guard the invariants while values are tuned.
3. **Exact geometry.** Contours give blocking widths without spurious prestretched gaps, and an accidental takes exactly the room its collision needs.
4. **Stage 1 stays heavy, parallel and cached.** None of its work depends on spacing parameters, so tuning them never repeats it. Settings that change forms, such as the minimum protrusions, are not spacing parameters: changing one re-runs Stage 1 for the measures whose forms it changes.
5. **Determinism.** Tables of rationals and linear interpolation replace logarithms and floating point.
6. **Drags rarely reflow.** A dragged column moves alone, and the breaks hold, unless a gap's ideal width falls below its blocking width.
7. **Plugins are first-class in both phases.** They reserve room in Stage 1 and place within it in Stage 5.
8. **Spacing can be inspected.** Provenance and the overlays show why every gap has its widths, and change none of them.
9. **Adaptive without feedback.** Minimum forms let a tight system take compact forms and a loose one comfortable forms, with no pass back to Stage 3: the blocking widths reflect what the music needs at its tightest, and Stage 5 spends only room the springs have already given.
10. **Stretch weights that never move a system break.** Which gaps take a stretched system's room is decided in Stage 4, after the breaker has priced the room: only the white space stretches, so a passage's rhythmic hierarchy holds at every looseness, and the casting off is untouched.
11. **Proportional rhythm across barlines.** Ink before a measure's first note comes nearer the barline than the notehead before it pushes the column, so one accidental in one stave does not move every stave's first note by its full width; and a barline keeps all ink at its distances, at every height and on both its sides.

**Negative:**

1. **Contours cost more than boxes**, in computation and in memory in Stage 1. They are cached with the atoms.
2. **An anchor derived from the music couples a section.** If one is chosen, an edit can re-space the section, and re-optimisation after a local edit falls back to a full pass.
3. **Constraints across barlines couple every stack they span** in Stage 2's second step.
4. **Interpolation is approximate.** Linear interpolation approximates a logarithmic shape between entries, by about 0.10 stave spaces at the starting values. More entries reduce it.
5. **Nothing is validated yet.** The values are unvalidated until the exploration. This ADR fixes forms, not appearance.
6. **Every barline carries three records.** What only a barline inside a system has is part of `mid[k]`, and Stage 3 sums the mids of a system's inner barlines ([ADR-0058](0058-Variants-at-a-Break.md#every-barline-is-a-discretionary-break)).
7. **Drags follow the pipeline, not the pointer.** Every update is an edit, so a drag updates at the cadence of batched formatting and invalidation delivery, roughly six to ten times a second, which is sufficient ([H20](#h20-drags-as-edits)). The drag is one undo step, split only where another client's edit comes between its updates ([ADR-0015](0015-Undo-and-Redo.md#continuous-gestures-one-undo-step)).
8. **Minimum forms are drawn short of comfort where the system is tight.** A system the breaker has compressed shows shortened ledger lines and tucked accidentals rather than asking for more room. That is the engraver's own trade, but the cost function does not see it; the inspection view marks it ([Inspection](#inspection)).

**Changes to other decisions:**

- **ADR-0028:**
  - Its Stage 1 four-directional extents, measured from an atom's centre, are replaced by contours relative to the origin defined here.
  - Ideal and blocking widths are formed in Stage 2, from Stage 1's rhythm and contours.
  - The atom hook may declare constraints spanning several columns, and minimum forms.
  - A measure reads the clef the next measure begins with, which it draws before its closing barline ([The Bar Boundary](#the-bar-boundary)).
  - A change to a setting read only for the stretch weights re-runs Stage 2's stretch weights and the stages from Stage 4 on, never Stage 1 or Stage 3 ([The Stretch Weight](#the-stretch-weight)).
  - Stage 1 re-runs for a measure when its content changes, when the clef the next measure begins with changes, and when a font or a setting that changes its glyph geometry changes, such as a minimum protrusion; a spacing parameter alone never re-runs it.
  - A setting read only in Stage 5, such as the accidental position, stays nearer its own note or the notehead scale, re-runs Stage 5 and what follows it, never an earlier stage ([Spacing Settings](#spacing-settings)).
- **ADR-0037:**
  - Its `ADR-00XX` references point here.
  - Where it places ideal widths or blocking widths in Stage 1, they become Stages 1–2: Stage 1 supplies the geometry, Stage 2 the widths. This affects Ideal Width Semantics, Fitting Rules (including its note on who pays) and How Complete Information Enables Optimality; the material at a break is [ADR-0058](0058-Variants-at-a-Break.md)'s.
  - Semantic accidentals enter its widths through the atoms' contours, and so through blocking widths, not through ideal widths.
  - A measure's closing barline, in the form it takes at a system's end, and a clef change drawn before it, are part of the measure's width, so its postamble holds cautionary key and time signatures only.
  - What a repeat barline adds mid-system is no-break material, in `mid[k]`, which a system counts at its inner barlines ([The Bar Boundary](#the-bar-boundary), [ADR-0058](0058-Variants-at-a-Break.md)).
  - Its preamble is a rigid block from ADR-0058's preamble table, showing the clef and the key in force.
  - A barline drag either transfers ideal width between its measure and the next or sets its measure's width override ([User Inputs](#user-inputs)).
  - Under stretching, Stage 4 places a system through the stretch weights, at a ratio of its own; the ratio, cost and breaks Stage 3 computes are unchanged ([The Stretch Weight](#the-stretch-weight)).
  - Under compression, Stage 4 places a system in proportion to its ideal widths, at a ratio of its own, so that a stave's interval compresses as one spring however other staves' onsets divide it, as far as the ink inside it allows; the ratio, cost and breaks Stage 3 computes are unchanged, and constraints spanning several columns are reduced under the same proportional law.
  - Its alternative 4, air-only stretch, is the stretch weight, applied in Stage 4; as a rule for pricing it is not adopted.
- **ADR-0015:** a continuous gesture, such as a drag, is one undo step however many transactions it takes ([ADR-0015](0015-Undo-and-Redo.md#continuous-gestures-one-undo-step)).
- **ADR-0013:** Stage 5 places elements within the space Stage 4 gives ([ADR-0013](0013-Slur-Formatting.md#the-pipeline-is-one-way-and-what-stage-5-may-change)). Every adjustment it makes inside an atom either stays within the envelope the atom's contours reserved or, for an element with a minimum form, expands only into space Stage 4 has given, so the declared ranges and the minimum and comfortable forms must be available to Stage 1 ([Atoms and Contours](#atoms-and-contours)). The adjustments are offsets, Stage 5's own output applied when the atom is drawn, so the cached atom is never modified ([ADR-0013](0013-Slur-Formatting.md#modifications-are-offsets)).

## Alternatives Considered

1. **Bounding boxes.** Four extents per atom, measured from its centre. Rejected: they overstate blocking widths wherever a glyph's corner is empty, and create prestretched gaps from geometry no reader sees.
2. **Accidentals adding to the ideal width.** Rejected: the note looks late, and the rhythm the ideal width encodes is distorted. Under springs an accidental takes room only when its collision requires it.
3. **Clearance rules without geometry.** Fixed clearances by element type serve common cases, and fail in dense accidentals and in dotted textures of several voices. Rejected as the sole basis. Clearances are kept, applied between contours. They are named by the situation they serve, never keyed by the pair of glyphs that meet: such a table grows with every symbol, and the outline profiles already state where each glyph's ink is.
4. **An anchoring duration per system.** Rejected: systems are chosen from the widths it would produce.
5. **Horizontal adjustment in Stage 5.** Rejected:
   - A column belongs to every stave of its stack, and Stage 5 runs per musician without coordination.
   - Widening one gap means narrowing others or overflowing the system, a second fitting outside Stage 3's cost.
   - The collision guarantee holds only at the widths Stages 3 and 4 computed.

   Minimum forms are not this: they move no column and widen no gap, but let an element take room a gap already has.
6. **Absolute offsets for dragged columns.** An offset added after fitting collides or jumps when an edit elsewhere changes the system's ratio. Rejected in favour of transfers of ideal width.
7. **Logarithms in floating point.** Rejected: results would differ between platforms, against ADR-0037's determinism.
8. **Comfortable forms in the contour.** Reserving every element at its comfortable form would make blocking widths reflect a comfort the music does not need, so tight systems would be refused room they could have had, and more gaps would be prestretched. Rejected in favour of minimum forms.
9. **A stretch dial.** A setting `λ` from 0 to 1 deciding which gaps take a stretched system's room: at 0 the whole distance from one note to the next, every gap in proportion to its ideal width, as the breaker prices it; at 1 only the white space; between the two, a share of each. Rejected: values between 0 and 1 keep neither the ratios between distances nor those between white spaces. At 0, short values gain white fastest, so beamed groups drift apart and the hierarchy collapses towards the bare ratio of distances. With a quarter at 3.5, a sixteenth at 1.5 and Bravura's black notehead, the white of a quarter against a sixteenth's is 7.25 at the ideal widths, 3.80 and 3.20 when each gap has grown by half and by the whole of its ideal width, and 2.33 in the limit; with the white space alone stretching it is 7.25 throughout. Proportional notation needs the distance reading, under compression as well as under stretching, and under compression that is a fitting rule in the breaker's springs ([ADR-0037](0037-Measure-Distribution-Optimization.md#fitting-rules), alternative 3 with `v ≡ 1`), which moves breaks. If proportional notation is taken up, it is a reading a house style carries, or a single switch spanning Stages 3 and 4, not a dial.

   ![The stretch dial at 0, 0.5 and 1](../img/hegazy-gourlay/stretch-dial.gif)

   *The stretch dial at 0, 0.5 and 1, as one bar's barline is dragged from its tightest to loose and back. The gauges show the breaker's ratio, the same in every row: the dial decides only where the room goes. A conceptual model, not rendered by Ooloi: the glyphs are Bravura's, drawn from the font's outlines, and Bravura's metrics and engraving defaults are real; every other value is a placeholder. The blocking widths are computed from the glyphs' bounding boxes, not from the outline profiles of [ADR-0056](0056-Glyph-Geometry-from-Outlines.md).*
10. **A table of pairs for the space after a barline.** LilyPond keys the space after a barline by what follows it, each entry one of several kinds of space ([Prior Art](#prior-art)). Rejected: settings per kind of item before a note, each a distance to whatever ink follows, measured on the outline profiles, cover any ink, an accidental, an arpeggio or a symbol of the user's, with no pair to add when a new symbol appears.
11. **Nearness by bounding boxes.** Measuring an accidental's distances from the previous notehead and from its own between the glyphs' boxes, for stays nearer its own note. Rejected: a box measures horizontal extent at every height at once, so an accidental that the blocking widths let tuck beside a notehead at another height counts as nearer the previous note than its own, or as overlapping it, where the inks never face each other and the eye sees nothing wrong. It would also be a second geometry beside the contours, against [ADR-0056](0056-Glyph-Geometry-from-Outlines.md), and would depend on boxes a font's metadata may state wrongly. Measured on the contours, nearness counts only ink that faces ink ([Stays Nearer Its Own Note](#stays-nearer-its-own-note)).

## Prior Art

- **LilyPond** (source, as read in October 2026):
  - `Spacing_options::get_duration_space` in `lily/spacing-options.cc` gives a duration `d` the space `(2.0 + log₂(d / d_ref)) × 1.2` stave spaces when `d ≥ d_ref`, and grows linearly below it. Its comment cites Gourlay's "Spacing a Line of Music".
  - `Spacing_spanner::calc_common_shortest_duration` in `lily/spacing-spanner.cc`:
    - takes the shortest duration starting in each measure;
    - uses the most frequent of these;
    - never goes above `base-shortest-duration`, 3/16 by default (`scm/define-grobs.scm`).
  - `set_column_rods` in the same file sets the minimum distance from each column to every earlier column whose overhang can still reach it.
  - In `lily/spacing-basic.cc`, a musical column's spring takes its length from the shortest duration playing there, in proportion to the time to the next column, and stretches in proportion to the space between bare noteheads: `fraction × max(0.1, len − increment)`, with `len` the shortest duration's space, `fraction` the part of it up to the next column, and `increment`, `spacing-increment` (1.2 by default), serving as "canonical notehead width". The same increment is the duration table's step per doubling (`Spacing_options::get_duration_space` in `lily/spacing-options.cc`).
  - `Note_spacing::get_spacing` in `lily/note-spacing.cc`:
    - takes a gap's minimum from horizontal skylines;
    - adjusts its ideal by the actual width of the left notehead or rest;
    - measures to the barline when one follows (`space-to-barline`).
  - `BarLine`'s `space-alist` gives the next note a `semi-fixed-space` of 0.9 (internals reference, version 2.26). `Staff_spacing::get_spacing` in `lily/staff-spacing.cc` makes half of a semi-fixed space fixed, and both its stretchability and its compressibility the other half.
  - The `space-alist` entries in `scm/define-grobs.scm` key each distance by the item that follows: `Clef` gives a following note `extra-space` 1.0, a barline 0.7, a key signature 0.82 and a time signature 1.52; `KeySignature` gives the first note `shrink-space` 2.5 and a time signature 1.15; `TimeSignature` gives the first note `semi-shrink-space` 2.0; `BarLine` gives a key signature 1.0 and a time signature 0.75. `Staff_spacing::get_spacing` measures each from the item's right edge, uses `next-note` only within a line and `first-note` otherwise and where no `next-note` entry exists, makes the shrinkable kinds unstretchable, and keeps a gap of at least 0.3 beyond the padded outlines; `generate_springs` in `lily/spacing-spanner.cc` sets the rods' default padding at 0.1.
  - `Break_alignment_interface::calc_positioning_done` in `lily/break-alignment-interface.cc` places a breakable column's prefatory items, clef, key signature and time signature, at fixed offsets from their `space-alist` entries: rigid blocks, as [ADR-0058](0058-Variants-at-a-Break.md#lilypond) has them.
  - `Note_spacing::stem_dir_correction` in the same file as `Note_spacing::get_spacing` adds space for an up-stem followed by a down-stem and removes it for the reverse, citing Wanske, p. 138:
    - the default `stem-spacing-correction` is 0.5, scaled by how far the stems overlap;
    - the default `same-direction-correction` is 0.25.
  - `merge_springs` in `lily/spring.cc` combines the staves' springs by averaging their ideal distances, taking the largest minimum, and keeping the ideal at least 0.3 above it.
  - `Separation_item::set_distance` in `lily/separation-item.cc` turns the distance between neighbouring skylines into a minimum distance between columns.
  - `lily/stencil-integral.cc` and `lily/open-type-font.cc` build skylines from a glyph’s FreeType outline, adding its Bézier curves in short segments, with a quantisation unit of 0.2.
  - Grace notes:
    - `Moment` has a main part and a grace part (`lily/include/moment.hh`). Grace music starts at minus its own length in the grace part and runs forward to the main note's moment (`lily/grace-music.cc`, `lily/grace-iterator.cc`).
    - By default each grace time step has a musical column of its own in the main spacing. The springs between grace columns come from `GraceSpacing`, with values of 1.6 and 0.8 in place of 2.0 and 1.2, under a source comment that grace notes should not stretch much (`lily/spacing-basic.cc`). Grace notes are ignored when the shortest duration is found (`lily/spacing-spanner.cc`).
    - `strict-grace-spacing` makes grace columns float: the main notes are spaced first, and the grace notes are placed to the left of their main notes (`lily/spacing-loose-columns.cc`). The snippet that documents it, from version 2.25.81, records two open issues: that accidentals are then ignored (issue 6876), and that LilyPond does not check whether the grace notes have room (issue 2630, which reports collisions with what precedes them).
    - `\afterGrace` places grace notes after a fraction of the main note's duration, 3/4 by default (`afterGraceFraction` in `ly/music-functions-init.ly`).
- **Hegazy and Gourlay** (1987): springs that pass through boxes and attach to the left edges of noteheads, blocking widths, and prestretched springs ([ADR-0037](0037-Measure-Distribution-Optimization.md#the-spring-model)). Their example is a pair of flats that stops a spring from shrinking as the measure is compressed.
- **Gourlay, "Spacing a Line of Music"** (1987): cited by Hegazy and Gourlay for the logarithmic dependence of ideal spacing on duration, and by LilyPond's source. Not consulted directly.
- **Wanske, *Musiknotation*** (1988): cited by LilyPond's source for the stem-direction correction. Not consulted directly.
- **SMuFL**: glyph bounding boxes, the cut-out anchors and the engraving defaults, among them `legerLineExtension`. Bravura's metadata supplies the figures quoted here. The cut-out anchors are a cross-check at registration ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md#smufl-cut-outs)).

## References

- [ADR-0006: SMuFL](0006-SMuFL.md)
- [ADR-0013: Slur Formatting](0013-Slur-Formatting.md) (what Stage 5 may adjust)
- [ADR-0014: Timewalk](0014-Timewalk.md) (grace note positions within a group)
- [ADR-0015: Undo and Redo](0015-Undo-and-Redo.md) (a drag as one undo step)
- [ADR-0028: Hierarchical Rendering Pipeline](0028-Hierarchical-Rendering-Pipeline.md)
- [ADR-0029: Global Hash-Consing](0029-Global-Hash-Consing.md)
- [ADR-0031: Frontend Event-Driven Architecture](0031-Frontend-Event-Driven-Architecture.md) (invalidation delivery)
- [ADR-0033: Time Signature Architecture](0033-Time-Signature-Architecture.md)
- [ADR-0034: Key Signature Architecture](0034-Key-Signature-Architecture.md)
- [ADR-0035: Remembered Alterations](0035-Remembered-Alterations.md) (which accidentals Stage 1 draws; grace notes at the start of a measure)
- [ADR-0037: Measure Distribution Optimization](0037-Measure-Distribution-Optimization.md) (including the undoing of layout changes made in response to an edit)
- [ADR-0038: Backend-Authoritative Rendering and Terminal Frontend Execution](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md) (drags as edits; inspection as paintlists)
- [ADR-0047: Font Management](0047-Font-Management.md)
- [ADR-0048: SMuFL Glyph Selection Architecture](0048-SMuFL-Glyph-Selection-Architecture.md)
- [ADR-0056: Glyph Geometry from Outlines](0056-Glyph-Geometry-from-Outlines.md)
- [ADR-0057: Reference Model of the Spacing Pipeline](0057-Reference-Model-of-the-Spacing-Pipeline.md) (the model the figures come from; how principles are found)
- [ADR-0058: Variants at a Break](0058-Variants-at-a-Break.md) (the barline records; the preamble table; rows of items)
- [ADR-0059: Instruments: Names, Brackets, Braces, and Barlines](0059-Instruments-Names-Brackets-Braces-and-Barlines.md) (which staves a barline joins)
- Gould, E. *Behind Bars: The Definitive Guide to Music Notation*, Faber Music (2011)
- Ross, T. *The Art of Music Engraving and Processing*, Hansen Books (1970)
- Hegazy, W.A. and Gourlay, J.S. "Optimal line breaking in music", Technical Report OSU-CISRC-8/87-TR33, The Ohio State University (1987)
- Gourlay, J.S. "Spacing a Line of Music", Technical Report OSU-CISRC-10/87-TR35, The Ohio State University (1987)
- Wanske, H. *Musiknotation: Von der Syntax des Notenstichs zum EDV-gesteuerten Notensatz*, Schott (1988)
- SMuFL specification, W3C Music Notation Community Group: https://www.w3.org/2021/03/smufl14/
- LilyPond source: `lily/spacing-options.cc`, `lily/spacing-spanner.cc`, `lily/spacing-basic.cc`, `lily/note-spacing.cc`, `lily/staff-spacing.cc`, `lily/spring.cc`, `lily/separation-item.cc`, `lily/stencil-integral.cc`, `lily/open-type-font.cc`, `lily/spacing-loose-columns.cc`, `lily/include/moment.hh`, `lily/grace-music.cc`, `lily/grace-iterator.cc`, `ly/music-functions-init.ly`, `ly/engraver-init.ly`, `scm/bar-line.scm`, `scm/define-grobs.scm`
- LilyPond Snippets, "Positioning grace notes with floating space" (2.25.81 and later), https://lilypond.org/doc/v2.27/Documentation/snippets/rhythms-_002d-positioning-grace-notes-with-floating-space; LilyPond issues 6876, https://gitlab.com/lilypond/lilypond/-/issues/6876, and 2630, https://gitlab.com/lilypond/lilypond/-/issues/2630
- MNX, W3C Music Notation Community Group, rhythmic position object: https://w3c-cg.github.io/mnx/docs/mnx-reference/objects/rhythmic-position/
