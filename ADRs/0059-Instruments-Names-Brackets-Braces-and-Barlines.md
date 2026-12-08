# ADR-0059: Instruments: Names, Brackets, Braces, and Barlines

## Status

Accepted

What a score shows of its instruments at the start of each system, and how they divide its barlines: their names, the brackets and braces that group their staves, and where a barline runs on from one stave to the next and where it breaks.

- **The instruments decide.** An instrument's full name, short name and staves are defined in the Instrument Library and copied into the piece with the instrument ([ADR-0045](0045-Instrument-Library.md)); each layout draws the instruments it lists ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md)). Where brackets and braces go and where barlines break follow from those instruments, for instance between instrument groups.
- **Brackets and braces stand in the left margin.** Left of the system's opening line, they follow the system's x and its place's inset, and move no spring.
- **A bracket clears the ink beside it.** Its ends run further out where a hook would come too near its stave's clef, key or time signature, measured on the glyphs' bottom and top profiles ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md)).
- **A brace takes its form from its span.** SMuFL's five brace forms, the font's own or Bravura's, chosen by the height the brace covers and drawn proportionally, never wider than a maximum.

A single bracket and a single brace are specified here in full, and the reference model computes them ([ADR-0057](0057-Reference-Model-of-the-Spacing-Pipeline.md)); brackets and braces nest two deep. How nested brackets and braces stand beside each other, where names stand and which name each system shows, and the rule by which barlines are joined or broken are open items.

## Table of Contents

- [Context](#context)
  - [Where an Instrument Is Defined](#where-an-instrument-is-defined)
  - [Where It Is Used](#where-it-is-used)
  - [Where It Is Drawn](#where-it-is-drawn)
  - [Brace Forms in the Fonts](#brace-forms-in-the-fonts)
  - [Other Programs](#other-programs)
- [Decision](#decision)
  - [The Left Margin Stands Outside the System](#the-left-margin-stands-outside-the-system)
  - [Brackets](#brackets)
  - [A Bracket Clears the Ink Beside It](#a-bracket-clears-the-ink-beside-it)
  - [Braces](#braces)
  - [A Brace Takes Its Form from Its Span](#a-brace-takes-its-form-from-its-span)
  - [A Brace Is Never Wider Than Its Maximum](#a-brace-is-never-wider-than-its-maximum)
  - [A Form a Font Lacks Is Bravura's](#a-form-a-font-lacks-is-bravuras)
  - [Braces over Reduced Staves](#braces-over-reduced-staves)
  - [Nesting](#nesting)
  - [Barlines Joined and Broken](#barlines-joined-and-broken)
  - [Names](#names)
  - [Settings](#settings)
- [Invariants and Property Tests](#invariants-and-property-tests)
- [Alternatives Considered](#alternatives-considered)
- [Consequences](#consequences)
  - [Positive](#positive)
  - [Negative](#negative)
- [Open Items](#open-items)
- [References](#references)
  - [Related ADRs](#related-adrs)
  - [External References](#external-references)

## Context

### Where an Instrument Is Defined

The Instrument Library holds `Instrument` records containing `Staff` records, the same types a piece holds ([ADR-0045 §Instrument Record Format](0045-Instrument-Library.md#instrument-record-format)). An instrument carries its full name (`:name`, "Clarinetto in Si♭"), its short name for score labels (`:short-name`, "Cl."), its number among like instruments (`:number`), its family (`:family`: `:woodwind`, `:brass`, `:percussion`, `:other`, `:keyboard`, `:plucked`, `:voice`, `:strings`, read in that order as the canonical score order), and its staves (`:staves`). Each stave carries a name and a short name of its own, "Mano destra" and "M.d." on a piano's upper stave.

How an instrument's staves are bracketed or braced is to be defined in the same place, as fields of the library's records. When a musician is given an instrument, the piece receives a copy of the library's record and is independent of the library from then on.

### Where It Is Used

A piece's layouts are its scores and parts. Each holds `:musician-uuids`, the musicians it presents, in order, as references to the piece's musicians: a layout listing many is a score, a layout listing one is a part ([ADR-0053 §3](0053-Piece-Window-and-Piece-Preferences.md#3-anatomy-the-two-panes)). A name shown in a layout is composed by one function from the stored name, the stored number and the numeral settings ([ADR-0054 §5](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md#5-numbers-are-model-state-the-displayed-name-is-composed)), the same function the Piece Window uses, so that the two never disagree.

### Where It Is Drawn

Stage 5 draws the left margin: "Left margins are drawn (instrument names, clefs, brackets, braces, key signatures), at the positions Stage 4 gives" ([ADR-0028 §Pipeline Stage 5](0028-Hierarchical-Rendering-Pipeline.md#pipeline-stage-5-spanners-and-margins-fan-out-per-musician)). Clefs and key and time signatures are the preamble, specified in [ADR-0058](0058-Variants-at-a-Break.md); this ADR covers what the instruments add beside them.

Barlines are earlier. Whether a barline joins two neighbouring staves decides what its least distances guard: a barline guards every height, "between two staves only where it joins them" ([ADR-0055 §The Space Around a Barline](0055-Horizontal-Spacing.md#the-space-around-a-barline)). The joins are therefore an input to Stage 2, which forms the widths around every barline, and the reference model takes them as one (`raster.barline_groups`, `raster.stack_gaps`'s `joins` and `barline_joins`).

### Brace Forms in the Fonts

SMuFL defines `brace` and recommends four alternates of it: `braceSmall`, `braceLarge`, `braceLarger` and `braceFlat`, from a brace for a single stave to a flat one for many ([SMuFL, Staff brackets and dividers](https://smufl.formats.music/latest/tables/staff-brackets-and-dividers.html)). A font declares the alternates in its metadata, among its `optionalGlyphs` or under `brace` in its `glyphsWithAlternates`, so a form is found by its name through either ([ADR-0047](0047-Font-Management.md)). In the fonts Ooloi bundles:

| Font | Its own forms | Bravura's |
| --- | --- | --- |
| Bravura | all five | |
| Finale Maestro, Leland, Petaluma | all five | |
| Eugene | `braceSmall`, `brace`, `braceLarge`, `braceLarger` | `braceFlat` |
| Sebastian | `brace` | the four alternates |
| Finale Ash, Broadway, Engraver, Jazz, Legacy | none | all five |

Petaluma declares its four alternates without bounding boxes in its metadata; they are present, their boxes taken from their outlines. The five Finale fonts have no `bracketTop` or `bracketBottom` either.

### Other Programs

MuseScore chooses the brace form by the number of staves it covers (one `braceSmall`, two `brace`, three `braceLarge`, four or more `braceLarger`, `braceFlat` never), stands it 0.35 stave spaces from the system's barline (`akkoladeBarDistance`), and its brackets 0.45 (`bracketDistance`), 0.45 thick (`bracketWidth`), running 0.25 past the outer staves, 0.5 with Leland. LilyPond draws its braces from a font of its own with a glyph for every height, its width 2 pt plus 18/575 of its height (`feta-braces.mf`), the nearest height taken, with a `padding` of 0.3 (`SystemStartBrace`), and its brackets 0.45 thick with a `padding` of 0.8 (`SystemStartBracket`). Neither measures a bracket's hooks against the ink beside them.

## Decision

### The Left Margin Stands Outside the System

Brackets and braces stand wholly left of the system's opening line, a bracket's hooks excepted, which curl over the outer staves. Each is placed from the system's x, the opening line, so it follows the system wherever the page puts it, its place's inset among it ([ADR-0037 §Variable System Widths](0037-Measure-Distribution-Optimization.md#variable-system-widths)). Neither moves a spring, a note or a break: Stages 1 to 4 compute the same with or without them.

### Brackets

A bracket encloses a group of instruments in a score, such as all the woodwinds, all the brass or all the strings.

A bracket is drawn as SMuFL draws a bracket of variable height: a line, with `bracketTop` and `bracketBottom` at its ends, each with its origin at the line's left edge (`allocation.bracket`).

- **Its line** is Bracket thickness wide, by default the font's `bracketThickness`, its right edge Bracket gap left of the opening line.
- **It covers** the staves from the top line of its upper stave to the bottom line of its lower stave, or its one line where that stave has one, and runs at least Bracket extension past each.

### A Bracket Clears the Ink Beside It

Each end runs further out where its hook would come nearer than Bracket clearance to the ink of its stave's first items: the clef, key and time signature of the outer staves, over which the hooks curl. The ink is measured on the glyphs' bottom and top profiles ([ADR-0056 §Four Profiles per Glyph](0056-Glyph-Geometry-from-Outlines.md#four-profiles-per-glyph)): `bracketBottom`'s highest ink against the lowest ink of the bottom stave's items, `bracketTop`'s lowest against the highest of the top stave's, wherever across x the two come within the clearance of each other. A glyph whose bands straddle the frame's counts in every band it meets, so that no profile understates the ink.

![A bracket over a five-line and a one-line stave at the starts of two systems, its hooks clear of the clef and the time signatures](../img/braces_brackets/bracket-system-starts.png)

*The Rite of Spring, the timpani and the gran cassa from 186, the starts of the first two systems on the part page: the bracket over a five-line and a one-line stave, its hooks clear of the bass clef and the time signatures, left of the page's margin. From the workbench, in Bravura.*

### Braces

A brace covers the staves from the top line of its upper stave to the bottom line of its lower, its origin on the bottom line and its ink's rightmost point Brace gap left of the opening line (`allocation.brace`). It is scaled by its span over the four stave spaces of a stave's height, a brace being one em, a stave's height, tall.

![A piano's two staves under one brace at the start of Ondine](../img/braces_brackets/brace-ondine.png)

*Ondine, the opening measures: the piano's two staves under one brace. From the workbench, in Bravura.*

### A Brace Takes Its Form from Its Span

The form is chosen by the span the brace covers, its height in stave spaces, not by the number of staves. Four settings give the forms their bands, each the span its form covers above the one before: Small brace from no span, then Standard brace, Large brace and Larger brace, and above them all the flat brace. A span at a band's end takes the next form. The defaults are midway between the spans of one, two, three, four or five, and six staves 6.5 stave spaces apart, so that the forms change at 9.25, 19.75, 30.25 and 51.25: the small brace for one stave, the standard brace for two, the large brace for three and the larger brace for four or five. Dragging the staves of a grand staff apart moves its brace on to a flatter form.

![Braces over one, two, three, four and six staves: braceSmall, brace, braceLarge, braceLarger and braceFlat](../img/braces_brackets/brace-forms.png)

*The braces example at one, two, three, four and six staves, 6.5 stave spaces apart, at the default settings: `braceSmall`, `brace`, `braceLarge`, `braceLarger` and `braceFlat`, each with its proportion across (x/y), the span it covers and the white between the staves. The flat brace is narrowed across to the maximum width. From the workbench, in Bravura.*

### A Brace Is Never Wider Than Its Maximum

A brace is scaled proportionally, as SMuFL has it, except that it is never wider than Brace maximum width: where proportional scaling would make its ink wider, it is narrowed across to that width, and only a tall brace reaches it. Its width and rightmost point are read from its left and right profiles.

### A Form a Font Lacks Is Bravura's

Every font has every form. A form the font lacks is drawn from Bravura, which has all five, at the same rules, and so are a bracket's ends where the font lacks `bracketTop` and `bracketBottom`, as every glyph a font lacks is ([ADR-0047 §Bravura Supplies Every Missing Glyph](0047-Font-Management.md#bravura-supplies-every-missing-glyph)). A font that has the form but declares no bounding box for it has it, its box taken from its outline.

### Braces over Reduced Staves

A brace over reduced staves is computed in those staves' own stave spaces, and its gap, its bands and its maximum width are scaled with them, as every profile on a reduced stave is scaled by its factor ([ADR-0056 §Transformations](0056-Glyph-Geometry-from-Outlines.md#transformations)): a harmonium's brace above a piano at a smaller size is the piano's brace at that size. A brace over staves of different sizes is an open item ([B7](#open-items)).

![A harmonium's two smaller staves and a piano's two staves, each pair under its own brace](../img/braces_brackets/braces-two-sizes.png)

*A harmonium over a piano at Rastral 3: each instrument's brace, the harmonium's at its staves' smaller size. From the workbench, in Bravura.*

### Nesting

Brackets and braces nest two deep: for instance a bracket over the strings and, within it, a brace over the first and second violins; or a bracket over an eight-part choir, SSAATTBB, and within it a brace over each pair of its voices, SS, AA, TT and BB. How a nested bracket or brace stands beside the one enclosing it is an open item ([B1](#open-items)).

### Barlines Joined and Broken

Whether a barline joins two neighbouring staves is decided from the instruments the layout lists, for instance joined within an instrument group and broken between groups, and reaches Stage 2 as an input for every pair of neighbouring staves. The rule that decides it is an open item ([B3](#open-items)).

### Names

An instrument's names are its full name and short name, and its staves' own, composed with its number by ADR-0054's function. Which a system shows, and where they stand, are open items ([B2](#open-items)).

### Settings

Each is read only in Stage 5 and moves neither a note nor a line break ([ADR-0053 §Spacing Settings Show What They Can Move](0053-Piece-Window-and-Piece-Preferences.md#spacing-settings-show-what-they-can-move)). Distances are in stave spaces. The defaults other than the font's and the maximum width are placeholders, to be checked against engraved scores.

| Setting | Default | What it is |
| --- | --- | --- |
| Bracket thickness | the font's `bracketThickness` (Bravura 0.5) | the bracket's line, across |
| Bracket extension | 0.25 | how far the line runs past the outer staves, at least |
| Bracket gap | 0.45 | the white between the line and the opening line |
| Bracket clearance | 0.25 | the least white between each hook and the ink of its stave's first items |
| Small brace | 9.25 | the span the small brace covers, from none |
| Standard brace | 10.5 | the span the standard brace covers above the small brace's |
| Large brace | 10.5 | the span the large brace covers above the standard brace's |
| Larger brace | 21 | the span the larger brace covers above the large brace's; the flat brace above it |
| Brace maximum width | 3.0 | the greatest width of a brace's ink |
| Brace gap | 0.35 | the white between the brace's ink and the opening line |

The bands are deltas on each other, so what a reader needs is their running sum: on the workbench each band shows beside its name where it starts and where it ends.

## Invariants and Property Tests

1. **No spring moves.** Removing every bracket and brace leaves every column, ratio and break of Stages 1 to 4 unchanged.
2. **The form is a function of the span.** Two braces of one span under the same settings have the same form, in any system and any layout; a span at a band's end takes the next form.
3. **A brace is never wider than its maximum**, and a brace narrower than it is drawn proportionally.
4. **A bracket's hooks keep their clearance** from the ink of the outer staves' clefs, key and time signatures, measured on their bottom and top profiles.
5. **Every font has every form**, its own or Bravura's.

The reference model's allocation cases hold these values for every font it computes, the bracket over staves with clefs and the brace over spans across every band, at two gaps, two sets of bands and three maximum widths ([ADR-0057](0057-Reference-Model-of-the-Spacing-Pipeline.md)).

## Alternatives Considered

- **The form by the number of staves**, as MuseScore chooses it. The span is what the eye judges: a grand staff whose staves stand far apart needs a longer, flatter brace than one whose staves stand close.
- **Width and aspect as settings of their own.** Two controls that both changed the brace's width, one through the form and one through its proportions, could not be read apart. The bands decide the form and a single maximum bounds the width.
- **Bravura's brace as the unit of width.** A brace's width measured against one font's brace makes that font a constant in every other font's layout; the maximum width is in stave spaces, the same for every font.

## Consequences

### Positive

- A brace follows the actual height it covers, so the same staves take the same brace on every system and in every layout, and a brace's form changes only when its span does.
- Every font draws every brace form.
- A bracket's ends clear the clefs and signatures beside them by measured ink, whatever the font.

### Negative

- A font that lacks a form draws Bravura's in its place, a brace whose style may differ from the font's own.
- The joins of barlines are an input to Stage 2, so a change to how an instrument's staves are grouped changes widths, not only drawing.

## Open Items

| Item | Question | Settled by |
| --- | --- | --- |
| B1: Nesting | How a nested bracket or brace stands beside the one enclosing it: their order from the opening line, the white between them, and where an enclosing bracket's ends stand | Design, on the workbench |
| B2: Names | Which name each system shows, full or short; where a name stands beside its staves and its bracket or brace; names of an instrument's staves | Design, on the workbench, then engraved scores |
| B3: Barlines joined and broken | The rule by which a barline joins or breaks between neighbouring staves from their instruments' groups and types; whether it is a setting of the score | Design |
| B4: The library's fields | The fields of the Instrument Library's records that say how an instrument's staves are bracketed or braced. They mark brackets and braces within one instrument's staves as well as across instruments, a choir being one instrument with several staves | Design, with [ADR-0045](0045-Instrument-Library.md) |
| B5: Score and part | Which brackets, braces and names a part shows, a part listing one musician | Design |
| B6: The left margin's width | Whether the names, brackets and braces set a system's inset, or the inset is the page's and they must fit within it | Design, with [ADR-0037](0037-Measure-Distribution-Optimization.md) |
| B7: Braces over staves of different sizes | The scale of a brace whose staves are not all of one size | Design, on the workbench |

## References

### Related ADRs

- [ADR-0028: Hierarchical Rendering Pipeline](0028-Hierarchical-Rendering-Pipeline.md): Stage 5, which draws the left margin
- [ADR-0037: Measure Distribution Optimization](0037-Measure-Distribution-Optimization.md): the page's places and their insets, which the left margin follows
- [ADR-0045: Instrument Library](0045-Instrument-Library.md): where an instrument's names, family and staves are defined
- [ADR-0047: Font Management](0047-Font-Management.md): how a glyph is found by its name, alternates included
- [ADR-0053: The Piece Window and Piece Preferences](0053-Piece-Window-and-Piece-Preferences.md): layouts, scores and parts, and the settings' classes
- [ADR-0054: Automatic Semantic Naming and Numbering of Musicians and Instruments](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md): the composed name
- [ADR-0055: Horizontal Spacing](0055-Horizontal-Spacing.md): the space around a barline, which the joins bound
- [ADR-0056: Glyph Geometry from Outlines](0056-Glyph-Geometry-from-Outlines.md): the bottom and top profiles the bracket's clearance is measured on, and the scaling of profiles on reduced staves
- [ADR-0057: Reference Model of the Spacing Pipeline](0057-Reference-Model-of-the-Spacing-Pipeline.md): the reference model, which computes brackets and braces
- [ADR-0058: Variants at a Break](0058-Variants-at-a-Break.md): the preamble beside which brackets and braces stand

### External References

- SMuFL, [Staff brackets and dividers](https://w3c.github.io/smufl/latest/tables/staff-brackets-and-dividers.html): `brace`, its four recommended alternates, `bracketTop` and `bracketBottom`, and the implementation notes on scaling a brace and drawing a bracket of variable height
- MuseScore source: `bracket.cpp` (`setStaffSpan`), `tlayout.cpp` (`layoutBracket`), and the style values `akkoladeBarDistance`, `bracketDistance` and `bracketWidth`
- LilyPond source: `mf/feta-braces.mf`, and `SystemStartBrace` and `SystemStartBracket` in `scm/define-grobs.scm`
