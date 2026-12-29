# ADR-0059: Instruments: Names, Brackets, Braces, and Barlines

## Status

Accepted

What a score shows of its instruments at the start of each system, and how they divide its barlines: their names, the brackets and braces that group their staves, and where a barline runs on from one stave to the next and where it breaks.

- **The instruments decide.** An instrument's full name, short name and staves are defined in the Instrument Library and copied into the piece with the instrument ([ADR-0045](0045-Instrument-Library.md)); each layout draws the instruments it lists ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md)). Where brackets and braces go follows from what those instruments say, where barlines break from what the instruments, their staves and the musicians who play them say, and both from whether the layout is organised in sections, each by a rule of its own.
- **Brackets and braces stand in the left margin.** Left of the system's opening line, they follow the system's x and its place's inset, and move no spring.
- **Names fit the room the layout gives them**, broken over lines where they are too long. They never set it, so a changed name moves no system.
- **Four kinds of mark.** Beside the bracket and the brace, a bar, a bracket without hooks, and a sub-bracket, a thin line with square hooks.
- **A bracket clears the ink beside it.** Its ends run further out where a hook would come too near its stave's clef, key or time signature, measured on the glyphs' bottom and top profiles ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md)).
- **A brace takes its form from its span.** SMuFL's five brace forms, the font's own or Bravura's, the flat brace from a font of the user's choosing, chosen by the height the brace covers and drawn proportionally, never wider than a maximum; beyond it a form is elongated by stretching, or algorithmically, in its arms alone.
- **A name is centred on the staves it covers**, all of an instrument's, those a brace joins, or one. Each instrument says which of its names are shown, and a stave left alone in a system shows its own.
- **A barline's type is the most specific one given**: a stave's, an instrument's, a family's or the piece's. Where two neighbouring staves' types differ, or both are tick barlines or both short barlines, the barline breaks between them, and it is as wide as its widest stroke.
- **The user can override both**: join or break any barline between any two neighbouring staves, hide any part of it, and add, remove or change any bracket or brace. The layout holds all of it.

Brackets, braces, bars and sub-brackets are specified here in full, and the reference model computes them ([ADR-0057](0057-Reference-Model-of-the-Spacing-Pipeline.md)). They nest to any depth, normally the smaller outside the larger, each moved in from the left until its ink is a minimum distance from the one inside it, each as near as its ink allows or those of one level in a straight column. Instrument names stand in a column left of them all, centred unless the user chooses its right or its left edge. The value of that minimum distance is an open item.

## Table of Contents

- [Context](#context)
  - [Where an Instrument Is Defined](#where-an-instrument-is-defined)
  - [Where It Is Used](#where-it-is-used)
  - [Where It Is Drawn](#where-it-is-drawn)
  - [Brace Forms in the Fonts](#brace-forms-in-the-fonts)
- [Decision](#decision)
  - [What Each Object Says](#what-each-object-says)
  - [What Decides](#what-decides)
  - [Instrument Groups](#instrument-groups)
- [Brackets and Braces](#brackets-and-braces)
  - [Brackets and Braces as Data](#brackets-and-braces-as-data)
  - [The User's Changes, by Their Meaning](#the-users-changes-by-their-meaning)
    - [What an Entry Says](#what-an-entry-says)
    - [Where a Mark Stands](#where-a-mark-stands)
    - [When an Instrument Joins](#when-an-instrument-joins)
    - [What a Gesture Changes](#what-a-gesture-changes)
  - [The Left Margin Stands Outside the System](#the-left-margin-stands-outside-the-system)
  - [Brackets](#brackets)
    - [A Bracket Clears the Ink Beside It](#a-bracket-clears-the-ink-beside-it)
    - [Bars and Sub-brackets](#bars-and-sub-brackets)
  - [Braces](#braces)
    - [A Brace Takes Its Form from Its Span](#a-brace-takes-its-form-from-its-span)
    - [A Brace Is Never Wider Than Its Maximum](#a-brace-is-never-wider-than-its-maximum)
    - [A Brace Elongated Algorithmically](#a-brace-elongated-algorithmically)
    - [A Form a Font Lacks Is Bravura's](#a-form-a-font-lacks-is-bravuras)
    - [Braces over Reduced Staves](#braces-over-reduced-staves)
  - [Nesting](#nesting)
  - [Settings](#settings)
- [Names](#names)
- [Barlines](#barlines)
  - [Barlines Joined and Broken](#barlines-joined-and-broken)
  - [A Barline's Type](#a-barlines-type)
  - [The End of a Movement](#the-end-of-a-movement)
  - [Barlines as Data](#barlines-as-data)
    - [The Fields](#the-fields)
    - [Barline Types](#barline-types)
    - [The Layout's Barlines](#the-layouts-barlines)
    - [Examples, from the Simplest](#examples-from-the-simplest)
    - [What the Rule Gives](#what-the-rule-gives)
- [No Hidden State](#no-hidden-state)
- [Gestures on the Score Page](#gestures-on-the-score-page)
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

The Instrument Library holds `Instrument` records containing `Staff` records, the same types a piece holds ([ADR-0045 §Instrument Record Format](0045-Instrument-Library.md#instrument-record-format)). An instrument carries its full name (`:name`, "Clarinetto in Si♭"), its short name for score labels (`:short-name`, "Cl."), its number among like instruments (`:number`), its family (`:family`: `:woodwind`, `:brass`, `:percussion`, `:other`, `:keyboard`, `:plucked`, `:voice`, `:strings`, read in that order as the canonical score order), and its staves (`:staves`). A stave can have a name and a short name of its own, as an organ's pedal has, and so can a brace over some of the instrument's staves, as the one over an organ's manuals has ([Names](#names)).

An instrument's own brackets and braces, and where it and its staves break barlines, are defined in the same place, as fields of the library's records ([What Each Object Says](#what-each-object-says)). When a musician is given an instrument, the piece receives a copy of the library's record and is independent of the library from then on.

### Where It Is Used

A piece's layouts are its scores and parts. Each holds `:musician-uuids`, the musicians it presents, in order, as references to the piece's musicians: a layout listing many is a score, a layout listing one is a part ([ADR-0053 §3](0053-Piece-Window-and-Piece-Preferences.md#3-anatomy-the-two-panes)). A name shown in a layout is composed by one function from the stored name, the stored number and the numeral settings ([ADR-0054 §5](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md#5-numbers-are-model-state-the-displayed-name-is-composed)), the same function the Piece Window uses, so that the two never disagree.

### Where It Is Drawn

Stage 5 draws the left margin: "Left margins are drawn (instrument names, clefs, brackets, braces, key signatures), at the positions Stage 4 gives" ([ADR-0028 §Pipeline Stage 5](0028-Hierarchical-Rendering-Pipeline.md#pipeline-stage-5-spanners-and-margins-fan-out-per-musician)). Clefs and key and time signatures are the preamble, specified in [ADR-0058](0058-Variants-at-a-Break.md); this ADR covers what the instruments add beside them.

Barlines are earlier. Whether a barline joins two neighbouring staves decides what its least distances guard: a barline guards every height, "between two staves only where it joins them" ([ADR-0055 §The Space Around a Barline](0055-Horizontal-Spacing.md#the-space-around-a-barline)). The joins are therefore an input to Stage 2, which forms the widths around every barline, and the reference model takes them as one (`raster.barline_groups`, `raster.stack_gaps`'s `joins` and `barline_joins`). Its rule, `barlines.system_barlines`, gives them, with each stave's type at each barline and the parts of it the user has hidden.

### Brace Forms in the Fonts

SMuFL defines `brace` and recommends four alternates of it: `braceSmall`, `braceLarge`, `braceLarger` and `braceFlat`, from a brace for a single stave to a flat one for many ([SMuFL, Staff brackets and dividers](https://smufl.formats.music/latest/tables/staff-brackets-and-dividers.html)). A font declares the alternates in its metadata, among its `optionalGlyphs` or under `brace` in its `glyphsWithAlternates`, so a form is found by its name through either ([ADR-0047](0047-Font-Management.md)). In the fonts Ooloi bundles:

| Font | Its own forms | Bravura's |
| --- | --- | --- |
| Bravura | all five | |
| Finale Maestro, Leland, Petaluma | all five | |
| Eugene | `braceSmall`, `brace`, `braceLarge`, `braceLarger` | |
| Sebastian | `brace` | `braceSmall`, `braceLarge`, `braceLarger` |
| Finale Ash, Broadway, Engraver, Jazz, Legacy | none | `braceSmall`, `brace`, `braceLarge`, `braceLarger` |

Whatever the music font, the flat brace drawn is that of the Flat brace font, a setting of its own ([A Form a Font Lacks Is Bravura's](#a-form-a-font-lacks-is-bravuras)).

Petaluma declares its four alternates without bounding boxes in its metadata; they are present, their boxes taken from their outlines. The five Finale fonts have no `bracketTop` or `bracketBottom` either.

## Decision

The decision has three parts. The left margin: which brackets and braces stand, how they are stated, how each is drawn and nested, with the settings that govern the drawing ([Brackets and Braces](#brackets-and-braces)), and the names beside them ([Names](#names)). The barlines: where each joins and breaks, its type, how they are stated, and what the rule gives ([Barlines](#barlines)). And what the user does to both on the score page: the principle its commands follow ([No Hidden State](#no-hidden-state)), and the gestures themselves ([Gestures on the Score Page](#gestures-on-the-score-page)). All three rest on what each object says, what decides between them, and the groups the instruments form, which come first.

### What Each Object Says

What the left margin shows and where barlines break follow from what these objects say. In the musical hierarchy, what an instrument and its staves say starts in the Instrument Library and can be changed in the piece, where the instrument is its own copy; a musician exists only in the piece:

| Object | Left margin | Barlines |
| --- | --- | --- |
| Musician | Nothing | Whether they break before it, after it, or both |
| Instrument | Its family, which says what section it stands in; its own brackets and braces, over all or some of its staves, or shared with its neighbours as the violins' brace is; its name and its braces' names, and which names are shown | Whether they break before it, after it, or both; the type of any barline at its staves |
| Stave | Its own name; nothing about brackets and braces | Whether they break before it, after it, or both; the type of any barline at it |
| Piece | Nothing | The type of every barline that is not thin, and of any barline for a family; which types run through every stave; where the user has marked that a movement begins |

In the visual hierarchy, what stands in a score or part is decided on the layout, and the views hold it as drawn:

| Object | Left margin | Barlines |
| --- | --- | --- |
| Layout | Which families are sections in it, if any, and what each stands under; whether a mark stands over one stave by itself; the brackets and braces the user has added, removed or changed | What the user has joined, broken or hidden |
| System view | Its brackets, braces and instrument names, in its paintlist ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md#hierarchical-paintlist-structure)), with the user's adjustments to them | The line that opens the system, and each barline's stretches between staves |
| Measure view | Nothing | Its closing barline's stretch across its own stave |
| Page and stave views | Nothing | Nothing |

Which brackets and braces stand is decided for the layout, and a system can differ from it: a change made on the page is made in that system, or in every system with Option or Ctrl held, and one made in the layout's editor is made in every system ([ADR-0061](0061-Local-and-Global-Changes-in-the-User-Interface.md)). Each covers those of its staves that a system shows, since a stave silent throughout a system can be suppressed there ([B12](#open-items)). One that joins instruments needs two of them in the system, or a stave by itself that it may stand over ([Where a Mark Stands](#where-a-mark-stands)). How one of them looks in one system, moved or reshaped there, is an adjustment to what is drawn. It is the user's data too, held with the view that draws it, and reformatting takes it in and never discards it ([ADR-0028 §Staleness](0028-Hierarchical-Rendering-Pipeline.md#a-stale-mark-names-work-it-never-licenses-discarding-an-adjustment)). How it follows when its measures move to another system is an open item ([B10](#open-items)).

### What Decides

Every question the left margin and the barlines answer has a default, and the objects above can each say something more specific. Each table runs from the default, at the top, to the most specific, at the bottom. Brackets and braces add up: what each row states stands together with what the rows above it state, and only the user's change replaces anything. In the other tables, the lowest row that applies decides.

**Which brackets and braces stand** over a run of staves:

| From the default up | Stated in | Counts in | Stands |
| --- | --- | --- | --- |
| Nothing | | every layout | |
| A section's mark | the instruments' `:family`, which says what section each is in, and the layout's `:sections`, which says which families are sections and the kind of each | a layout organised in sections; a section of one instrument of one stave only where the layout's `:brackets-over-one-stave?` is on | nearest the staves |
| A group's mark | an entry with a `:group` in the `:brackets` of each instrument of the group ([Instrument Groups](#instrument-groups)) | a layout organised in sections, over two or more neighbours of one family that name the same group; over one instrument of one stave, as a section's | outside its section's mark, in the order of the instruments' lists, from the staves outwards |
| An instrument's own mark | an entry without a `:group` in the instrument's `:brackets` | every layout; over one stave by itself where its entry has `:one-stave?` or the layout's `:brackets-over-one-stave?` is on | outside its section's mark, in the order of the instrument's list, from the staves outwards |
| The user's change | the layout's `:brackets` | that layout alone | in the place of the mark it is about; where it is about none of those above, added outside everything it overlaps; an entry for one system, there, in place of one for every system ([The User's Changes](#the-users-changes-by-their-meaning)) |

**A stave's type at a barline** ([A Barline's Type](#a-barlines-type)):

| From the default up | Stated in |
| --- | --- |
| Thin | |
| The piece's type | the piece's `:barline-types` |
| Its family's type | the piece's `:family-barline-types` |
| Its instrument's type | the instrument's `:barline-types` |
| Its own type | the stave's `:barline-types` |

**Whether a barline joins two neighbouring staves** ([Barlines Joined and Broken](#barlines-joined-and-broken)):

| From the default up | Stated in |
| --- | --- |
| Joined | |
| Broken by a stated break: by the upper's musician after it or the lower's before it, where they are two; by the upper's instrument after it or the lower's before it, where they are two; by the upper stave after it or the lower before it, within one instrument; or, in a layout organised in sections, by a change of section | `:barline-break-before?` and `:barline-break-after?` of the musician, the instrument and the stave; the layout's `:sections` |
| Joined, where the barline's type is one that runs through every stave | the piece's setting `:barline-joins-by-type`, `#{:final}` by default |
| The user's entry for the two at that barline | the layout's `:barlines`, under the measure the barline closes |
| Broken, whatever is stated, where the two staves' types differ there, or both are tick barlines or both short barlines | the types, as the second table gives them |

**Whether a part of a barline is drawn** ([The Layout's Barlines](#the-layouts-barlines)): a part between two staves the barline does not join is never drawn; any other part is decided so:

| From the default up | Stated in the layout's `:barlines` |
| --- | --- |
| Drawn | |
| Hidden, by the part's own entry at that barline | the part under the measure |

Whether a hidden part keeps its space is read with the entry that hides it.

### Instrument Groups

In orchestral music the woodwinds, the brass and the strings have a bracket each, or in some scores a long brace. Pianos, harps and marimbas have none, and the percussion varies from score to score. In a chamber piece for flute, oboe and violin no section has a bracket, though one may stand around all three. What decides is how the score is organised, not how many play: an orchestral score has a woodwind section at the top, a brass section under it, a string section at the bottom or near it, and anything in between.

- **An instrument's family says what section it stands in** (`:family`). A section is the neighbouring instruments of one family.
- **The layout says which families are sections, and what each stands under**: a bracket, a brace, a bar or a sub-bracket. Any family can be one, the percussion among them, and the strings can have a long brace or a bar where the woodwinds and the brass have brackets. Each section of two or more instruments stands under its kind, and a family the layout does not name has none. Barlines break wherever the section changes: between two sections, and between a section and a family the layout does not name. Between two families it does not name, they run through.
- **A section of one stave stands under its kind where the layout says so.** A section of one instrument with one stave, a lone horn among the brass, has nothing to join, and by default no bracket; where the layout's Brackets and braces over one stave is on, it stands under its section's kind as a larger section does, as some publishers' scores show it. A section of one instrument of several staves is left as it is, its own brace or bracket saying what it needs.
- **A layout is organised in sections where it names any.** By default it names none, and barlines run through from one family to the next. One that is put in sections starts with brackets on the woodwinds, the brass and the strings, for the user to change. Layouts of one piece can differ in this.
- **An instrument can name a group within its section**, as the first and second violins do within the strings, by an entry in its own `:brackets` whose `:group` is a keyword, `:violins` for the violins ([How a group is formed](#brackets-and-braces-as-data)). In a layout in sections, two or more neighbours that name the same group stand under a bracket or brace of their own. The library gives an instrument the groups it starts with, and in a piece, where the instrument is its own copy, they can be changed.
- **The user has the last word.** Any bracket or brace can be added, removed or changed, and the layout holds the change, as it holds the overrides of barlines. So a bracket is put around all the instruments of a chamber piece, the strings' bracket is made to begin below a solo violin that stands above them, and the trumpets and the trombones of a big band are given one each.

**How families and groups combine.** A family makes a section, and a group lies within one. They are two statements on the instrument, `:family` and an entry with a `:group`, and both count only where the layout is organised in sections. Take a string orchestra, Violino I, Violino II, Viola, Violoncello and Contrabbasso, each violin with `:group :violins`, as the library gives them:

| The layout's `:sections` | What stands |
| --- | --- |
| `{}`, not organised in sections | nothing: neither the strings' section nor the violins' group counts |
| `{:strings :bracket}` | a bracket over all five, the strings' section, nearest the staves; and a brace over the two violins, their group, outside it |
| `{:strings :brace}` | a long brace over all five, and the violins' brace outside it |

An instrument's own marks, which name no group, stand in every layout: a piano after these strings keeps its brace in each of the three, and stands in no section of theirs, its family being `:keyboard`.

What an instrument says of its brackets and braces and what it says of its barlines ([Barlines Joined and Broken](#barlines-joined-and-broken)) are two statements.

## Brackets and Braces

### Brackets and Braces as Data

What stands in the left margin is stated in four fields, and each holds only what nothing else says. A field called `:brackets` holds braces, bars and sub-brackets as well.

| Field | What it says | Its form |
| --- | --- | --- |
| The instrument's `:brackets` | what stands over its own staves, or is shared with its neighbours | a list, from the staves outwards |
| The layout's `:sections` | which families are sections, and what each stands under | a map from family to kind |
| The layout's `:brackets-over-one-stave?` | whether a mark stands over one stave by itself | a boolean, false by default |
| The layout's `:brackets` | what the user has changed | a list, from the staves outwards |

**An order is written down only where nothing else knows it.** Which of two brackets stands nearer the staves is known nowhere else, so brackets are always in a list. Which of two instruments stands higher is known by the layout, so no entry says it.

**The instrument's `:brackets`** is a list, from the staves outwards, of what its family does not say. The bracket or brace of its section is never in it. Each entry is a map:

- **Every entry has a `:kind`**, `:bracket`, `:brace`, `:bar` or `:sub-bracket`: a bar is a bracket without hooks, and a sub-bracket a thin line with square hooks ([Bars and Sub-brackets](#bars-and-sub-brackets)). The rule that finds what stands treats every kind alike; what a kind looks like is decided where it is drawn.
- **With `:group`**, an entry belongs to the group its `:group` gives, and covers the staves of every instrument in that group, as below; it is drawn only in a layout organised in sections.
- **With `:staves`**, it covers those of the instrument's staves, the first and the last by position, counted from 0. The library's staves have no ids to be named by, so they are named by their places, and a place changes when staves do. An edit that adds, removes or moves a stave therefore adjusts the positions with it, so that the entry keeps to its staves.
- **With neither**, it covers all the instrument's own staves, however many there are: a piano given a third stave keeps its brace over all of them.
- **With `:one-stave? true`**, it stands over one of its staves by itself too, where the others are not shown. In the library every instrument that one player reads on several staves has it, the pianos, the organs, the harp and the accordion among them. A divided string section and a choir have not, and follow the layout.
- **With `:name` and `:short-name`**, an entry with `:staves` names the staves it covers, together: `{:kind :brace :staves [0 1] :name "Manual" :short-name "Man."}` over an organ's manuals ([Names](#names)). The name is the instrument's data, and stays where the user removes the brace from a layout.

**How a group is formed.** A group is declared nowhere but in the instruments that make it up. Each of them holds, in its own `:brackets`, an entry with a `:group`, whose value is a Clojure keyword: in `{:group :violins :kind :brace}`, the group is `:violins`. That value is free. No list of groups exists, any keyword is valid, and whoever writes the entry chooses it; it is not the instrument's `:name`, and not its `:family`. In a layout organised in sections, and in no other, the groups are formed from the layout's instruments in order from the top:

- **A group is a run of neighbours with the same `:group`.** Two or more instruments next to each other in the layout, each holding an entry whose `:group` is the same keyword, are one group, and its bracket or brace covers all their staves.
- **A group lies within its section.** The run ends where the family changes, so that neighbours of two families with the same `:group` are two runs.
- **One instrument is no group.** An instrument none of whose neighbours holds an entry with its `:group` has nothing drawn for it, unless it has one stave and the layout's `:brackets-over-one-stave?` is on.
- **An instrument without that `:group` splits the run.** Standing between two that have it, it leaves two runs, each a group only where it has two or more instruments.
- **The topmost instrument's kind is drawn.** Where the instruments of a group give it different kinds, the group stands under the kind of the topmost instrument's entry.
- **A group stands at the place furthest from the staves.** Where its instruments hold its entry at different places in their lists, the group stands at the furthest of those places.

**The library's groups.** Every violin in the bundled library holds an entry with `:group :violins`: its 60 violin records, unnumbered, first, second and divisi, in each of its languages. Twelve carry `[{:group :violins :kind :brace}]`, and the 48 divisi records `[{:group :violins :kind :brace} {:kind :brace}]`, their own brace over their divisi staves standing outside the group's, the smaller outside the larger ([Nesting](#nesting)). No other instrument in the library holds a `:group`. A user makes a group by giving the instruments that are to form it entries with the same `:group`, in the piece, where each instrument is its own copy.

| The layout's instruments, from the top, each with the `:group` of its entry where it has one | The groups formed, in a layout in sections, with that setting off |
| --- | --- |
| Violino I `:violins`, Violino II `:violins`, Viola, Violoncello | one: a brace over the two violins, outside the strings' bracket, as drawn below |
| Violino I `:violins`, Viola, Violino II `:violins` | none: the viola splits the run into two runs of one instrument |
| Violino I `:violins`, Viola, Violoncello | none: one instrument is no group |
| Violino I `:violins`, Violino II `:violins`, Viola `:violins` | one: a brace over all three, the viola's entry having `:group :violins` too |
| Flauto I `:flutes`, Flauto II `:flutes`, Oboe | one: a brace over the two flutes, a group the user has made |

In a layout with no sections, none of these is drawn.

Each figure in this section is the drawing of the data above it, cut to the system's start; from the reference model, in Bravura.

```clojure
;; a flute, a trumpet, violas
[]
```

<img src="../img/braces_brackets/brackets-none.png" width="150" alt="A flute, a trumpet and violas, in a layout with no sections, with no bracket or brace">

```clojure
;; first violins, and second violins the same
[{:group :violins :kind :brace}]
```

<img src="../img/braces_brackets/brackets-violins-group.png" width="150" alt="First and second violins, violas and a cello in a layout whose strings are a section under a bracket: the violins' brace outside the strings' bracket">

In a layout whose strings are a section under a bracket, as here, the violins' brace stands outside it.

```clojure
;; a piano, a harp
[{:kind :brace :one-stave? true}]
```

<img src="../img/braces_brackets/brackets-piano.png" width="150" alt="A piano's two staves under its brace">

```clojure
;; an organ: the manuals
[{:kind :brace :staves [0 1] :one-stave? true}]
```

<img src="../img/braces_brackets/brackets-organ.png" width="150" alt="An organ's three staves, a brace over the two manual staves and none over the pedal stave">

```clojure
;; SSAATTBB
[{:kind :bracket}
 {:kind :brace :staves [0 1]}
 {:kind :brace :staves [2 3]}
 {:kind :brace :staves [4 5]}
 {:kind :brace :staves [6 7]}]
```

<img src="../img/braces_brackets/brackets-ssaattbb.png" width="150" alt="A choir's eight staves under a bracket, with a brace over each pair outside it">

```clojure
;; Ligeti's piano: the larger brace outside the smaller
[{:kind :brace :staves [1 2]}
 {:kind :brace}]
```

<img src="../img/braces_brackets/brackets-ligeti.png" width="150" alt="A piano's three staves, a brace over the lower two and a larger brace over all three outside it">

**The layout's `:sections`** gives each family that is a section its kind, and is empty where the layout is not organised in sections:

```clojure
:sections {:woodwind   :bracket
           :brass      :bracket
           :percussion :bracket
           :strings    :brace}
```

<img src="../img/braces_brackets/brackets-sections.png" width="150" alt="A flute, an oboe, a horn, a trumpet, the timpani, a gran cassa, a violin, violas and a cello: the woodwind, the brass and the percussion each under a bracket, the strings under a long brace">

**The layout's `:brackets-over-one-stave?`** is true where a mark stands over one stave by itself too: a section or a group of one instrument, or a mark whose other staves are gone or not shown ([Where a Mark Stands](#where-a-mark-stands)). It is false by default. A flute, an oboe, a horn, a violin and a cello, the woodwind, the brass and the strings each a section under a bracket: the horn, alone in its section, stands under none by default.

```clojure
:brackets-over-one-stave? false
```

<img src="../img/braces_brackets/brackets-one-stave-off.png" width="150" alt="The horn, alone among the brass, with no bracket">

With it on, the horn stands under its section's bracket:

```clojure
:brackets-over-one-stave? true
```

<img src="../img/braces_brackets/brackets-one-stave-on.png" width="150" alt="The horn under a bracket of its own">

**The layout's `:brackets`** holds what the user has changed.

### The User's Changes, by Their Meaning

Each entry in the layout's `:brackets` keeps one change as what it means: the strings' bracket is a brace, the violins' brace is gone, a bracket stands over the timpani and the gran cassa. It does not say which staves that is. The rule finds them in the instruments as they stand, so an entry holds when instruments are added, deleted, moved or copied, and no entry refers to anything by an id. What the instruments and the sections put there by themselves is not stored in it: where the user has changed nothing, the list is empty.

| What the user does | What the list has |
| --- | --- |
| makes the strings' bracket a brace | `{:family :strings :kind :brace}` |
| removes the violins' brace | `{:group :violins :kind :none}` |
| drags the upper end of the strings' bracket down past a solo violin | `{:family :strings :without [{:subfamily :solo-violins}]}` |
| drags the lower end of the woodwinds' bracket down over the horns | `{:family :woodwind :with [{:subfamily :horns}]}` |
| drags the violins' brace past the strings' bracket, nearer the staves | `{:group :violins}` and then `{:family :strings}` |
| puts a bracket over the first two of four horns | `{:over [{:name "Horn" :number 1} {:name "Horn" :number 2}] :kind :bracket}` |
| makes that bracket a brace | the same entry, its `:kind` `:brace` |
| changes any of these back | nothing about it |

These hold in every system: they are made in the layout's editor, or on the page with Option or Ctrl held ([ADR-0061](0061-Local-and-Global-Changes-in-the-User-Interface.md)). **A change made in one system is the same entry with `:system-from`**, the measure that system begins with, counted from 0. There it stands in place of the entries for every system about the same mark, and everywhere else it says nothing:

```clojure
{:group :violins :kind :none :system-from 57}   ; no brace over the violins in the system that begins with measure 57
```

It is unused while no system begins with that measure, and casting off never deletes it. Remove Override takes it out, and the system has again what every other has.

How a mark looks in one system, dragged some distance or reshaped there, is not in the list. It is an adjustment to what is drawn, kept with that system's view ([What Each Object Says](#what-each-object-says)).

A flute, an oboe, a bassoon, the timpani, a gran cassa and first and second violins, the woodwind and the strings each a section under a bracket and the violins naming their group's brace: first without these entries, then with them.

```clojure
:brackets [{:family :woodwind :kind :brace}                                     ; another kind here
           {:family :strings :kind :none}                                       ; removed
           {:group :violins :kind :none}                                        ; removed
           {:over [{:subfamily :timpani} {:subfamily :drums}] :kind :bracket}]  ; added
```

<img src="../img/braces_brackets/brackets-user-before.png" width="150" alt="The woodwinds under a bracket, the timpani and the gran cassa under nothing, the violins under the strings' bracket with their brace outside it"> <img src="../img/braces_brackets/brackets-user-after.png" width="150" alt="The woodwinds under a brace, the timpani and the gran cassa under a bracket, the violins under nothing">

#### What an Entry Says

**What it is about:**

| The entry has | It is about |
| --- | --- |
| `:family` | the mark of that family's section, whoever plays in it |
| `:group` | the mark of that group |
| `:over` | the instruments it describes, over which the user has put a mark. Where it describes one instrument alone, by name and number, it is about that instrument's own mark, over all its staves or those `:staves` gives |
| `:family` or `:group`, with `:over` | where there are several such sections or groups, the one with an instrument that `:over` describes, as the lower of two string orchestras |

**What stands there** is its `:kind`: one of the four, or `:none` where the user has removed the mark. An entry without a `:kind` leaves the kind as the instruments and the sections have it, and says only where the mark stands or how far it goes. Where the list speaks of a section, a group or an instrument, it says everything that stands for it: a brace put outside the strings' own bracket is `{:family :strings}` and then `{:family :strings :kind :brace}`.

**How far it goes:** `:without` describes instruments the mark leaves out, and `:with` instruments it takes in as well.

**How an instrument is described:** by its own fields.

| The description | What it describes |
| --- | --- |
| `{:subfamily :oboes}` | every oboe, whatever its size or key, the English horn among them |
| `{:name "Violin I"}` | every instrument of that name |
| `{:name "Horn" :number 2}` | the second horn, whichever instrument that is. One without a number is number 1 |
| `{:name "Organ" :number 1 :staves [0 1]}` | some of one instrument's staves, the first and the last by position, counted from 0 |

A mark describes each of its instruments as widely as it can without describing any that it leaves out. Over all the oboes it says `{:subfamily :oboes}`; over the first two of four horns it gives each by name and number.

**The order** is the list's, from the staves outwards. An entry about a section's, a group's or an instrument's own mark has that mark's place ([Nesting](#nesting)), and any other stands outside everything it overlaps. But each entry stands outside every earlier one it overlaps, so the list can give any order, whichever staves the marks cover. Where one section's mark is drawn out over another section, the upper section's stands nearer the staves.

**An entry whose mark stands in several places** can be changed in one of them. That place then gets an entry of its own, and the old entry goes on describing the others. A gesture leaves every entry alone whose mark it doesn't touch.

Where a layout's only strings are first and second violins, the strings' bracket and the violins' brace cover the same two staves, and the entries tell them apart. Without an entry, both stand:

<img src="../img/braces_brackets/brackets-violins-both.png" width="150" alt="The two violins under the strings' bracket, their brace outside it">

```clojure
:brackets [{:group :violins :kind :none}]   ; the user has removed the brace
```

<img src="../img/braces_brackets/brackets-violins-bracket.png" width="150" alt="The two violins under the bracket alone">

```clojure
:brackets [{:family :strings :kind :none}   ; the user has removed both
           {:group :violins :kind :none}]
```

<img src="../img/braces_brackets/brackets-violins-none.png" width="150" alt="The two violins under nothing">

#### Where a Mark Stands

**Over each run of neighbours it is about.** Two string orchestras have a bracket each, and timpani set among the woodwinds divide their bracket in two. One of its instruments by itself has nothing to be joined to, and the mark does not stand there.

**Over one stave by itself** a mark stands where one of these holds:

- **The layout's `:brackets-over-one-stave?` is on.** It decides for every mark that has one stave to stand over, whether the others are deleted, taken out of the layout or not shown in the system. A mark the user has put over several instruments stands over one of them alone only where it joins none elsewhere.
- **The user has put the mark over that one stave.**
- **The mark is an instrument's own, and its entry has `:one-stave? true`**, as a piano's has: where one of its two staves is hidden, the other keeps the brace.

A user has put a bracket around three woodwinds, `{:over [{:subfamily :flutes} {:subfamily :oboes} {:subfamily :bassoons}] :kind :bracket}`:

| What happens | The staves, from the top | The bracket stands | As drawn, a violin below |
| --- | --- | --- | --- |
| Nothing | flute, oboe, bassoon | from the flute to the bassoon | <img src="../img/braces_brackets/user-bracket-nothing.png" width="150" alt="A bracket from the flute to the bassoon"> |
| The bassoon is moved to the top | bassoon, flute, oboe | from the bassoon to the oboe | <img src="../img/braces_brackets/user-bracket-moved.png" width="150" alt="A bracket from the bassoon, now at the top, to the oboe"> |
| A clarinet is put in among them | flute, oboe, clarinet, bassoon | from the flute to the bassoon, over the clarinet too, which has joined it | <img src="../img/braces_brackets/user-bracket-inserted.png" width="150" alt="A bracket from the flute to the bassoon, over the clarinet between them"> |
| The bassoon is deleted, or taken out of the layout | flute, oboe | from the flute to the oboe | <img src="../img/braces_brackets/user-bracket-deleted.png" width="150" alt="A bracket from the flute to the oboe"> |
| The bassoon is silent, and not shown in one system | flute, oboe, in that system | from the flute to the oboe in that system | <img src="../img/braces_brackets/user-bracket-suppressed.png" width="150" alt="The bassoon not shown: a bracket from the flute to the oboe"> |
| All three are deleted | none of them | nowhere, until such instruments are there again | <img src="../img/braces_brackets/user-bracket-all-deleted.png" width="150" alt="The violin alone, with no bracket"> |

**An entry stays when its instruments go.** It draws nothing while the layout has none that it describes, and its mark stands again when they are put back, or others that fit the descriptions ([No Hidden State](#no-hidden-state)).

**The descriptions follow the instruments.** An operation that renames an instrument renames it in the entries of every layout, the old name staying beside the new where others have it, and one that adds, removes or moves a stave keeps the positions in `:staves` on their staves, as in the instrument's own list. A gesture that gives or takes away numbers ([ADR-0054](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md)) changes the descriptions with them, so that each goes on describing the same instrument. Where a deletion leaves one instrument of a name, that one loses its number: what described it by its number describes number 1, and what described number 1 describes the number it had.

#### When an Instrument Joins

An instrument put into the score, whether new, copied or moved there, is under a mark that describes it as soon as it stands beside another that the mark describes, and nothing is written. So a section's and a group's own marks take in those of the family and the group, and no others. A mark the user has put over several instruments, or drawn out over others, can also be joined by one it does not describe, and where that one is put decides:

| Where it is put | It joins |
| --- | --- |
| Between two instruments the mark covers | where it is of a family the mark covers there, a tuba among trombones but not a flute; and always where the mark covers more than one family |
| Beside the first or the last the mark covers | where it has that instrument's name and its other neighbour has not; or where it is of that instrument's subfamily, its other neighbour is not, and the mark leaves out none of that subfamily there |
| Beside the first or the last, in any other case | only where it is a copy of an instrument the mark covers |
| Anywhere else | never |

So a sub-bracket over two tenor trombones that leaves out the bass trombone takes in a third tenor and not an alto, and a flute put between two trombones divides their mark.

**Several put in together** are taken one at a time, those nearest the mark first, each as if those not yet taken were not there. Two horns put below the last of two under a mark both join it. A horn put beyond a tuba does not, since it stands beside the tuba.

An instrument that the mark describes by some of its staves is described whole where it is put between two that the mark covers.

What joins is added to the entry's `:over`, or to its `:with`, and described no more widely than the entry describes its like: beside Horns 1 and 2 it is Horn 5. The gesture does this in its own step, as it gives the numbers ([ADR-0054](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md)). An operation called through the API adds nothing to an entry.

#### What a Gesture Changes

A gesture puts a mark over some staves, drags an end of one, drags one past others, gives one another kind or removes it, in one system or in every one ([ADR-0061](0061-Local-and-Global-Changes-in-the-User-Interface.md)). **What the user touches is what changes, there and nowhere else**: every other mark stands as it did.

**What is seen decides what the mark then is:**

- **Over a whole section or group, it is theirs**, so an instrument that comes to them comes under it. Dragged in until it covers one instrument, it is that instrument's, and the rest of the section has none until it is dragged out again.
- **A mark put back is the one that was there.** Where the user has removed a section's, a group's or an instrument's own mark, one of its kind put over the same staves is that mark again, in its own place, and the list says nothing about it.
- **Two of a section's marks are one when one is dragged over the other**, and two again when it is dragged back.
- **An end dragged in leaves out the instruments that are seen to be left out**, and none that the system doesn't show.
- **Dragged past others, it passes every place of what one entry says, or none of them.**

| What the user does | What the list has |
| --- | --- |
| removes the strings' bracket, then puts a bracket over the strings | nothing |
| puts a brace over all of the brass, which has its bracket | `{:family :brass}` and then `{:family :brass :kind :brace}` |
| drags the woodwinds' bracket in to the flute alone | `{:over [{:name "Flute" :number 1}] :kind :bracket}` and `{:family :woodwind :kind :none}` |
| drags the bracket of the first of two string orchestras down over the harp and the second | `{:family :strings :with [{:subfamily :harps}]}` |
| drags it back | nothing |
| has a sub-bracket over the horns, two of them above a trumpet and two below it, and drags the upper one down to the third horn | `{:over [{:name "Horn" :number 3} {:name "Horn" :number 4}] :kind :sub-bracket}` and `{:over [{:name "Horn" :number 1} {:name "Horn" :number 2} {:subfamily :trumpets} {:name "Horn" :number 3}] :kind :sub-bracket}`, both over the third horn |

**The list says no more than it needs**, so a change that is taken back leaves nothing behind. Two things it doesn't keep, and only Undo brings them back: the order the user gave two marks that no longer meet, and the staves a system hides that a mark covered before it was one instrument's.

The reference model's `bracket_changes` writes the list so, for each of these gestures.

### The Left Margin Stands Outside the System

Brackets and braces stand wholly left of the system's opening line, a bracket's hooks excepted, which curl over the outer staves. Each is placed from the system's x, the opening line, so it follows the system wherever the page puts it, its place's inset among it ([ADR-0037 §Variable System Widths](0037-Measure-Distribution-Optimization.md#variable-system-widths)). Neither moves a spring, a note or a break: Stages 1 to 4 compute the same with or without them.

### Brackets

A bracket encloses a group of instruments in a score, such as all the woodwinds, all the brass or all the strings ([Instrument Groups](#instrument-groups)).

A bracket is drawn as SMuFL draws a bracket of variable height: a line, with `bracketTop` and `bracketBottom` at its ends, each with its origin at the line's left edge (`allocation.bracket`).

- **Its line** is Bracket thickness wide, by default the font's `bracketThickness`, its right edge Bracket distance from the opening line left of it.
- **It covers** the staves from the top line of its upper stave to the bottom line of its lower stave, or its one line where that stave has one, and runs at least Bracket extension past each.

#### A Bracket Clears the Ink Beside It

Each end runs further out where its hook would come nearer than Minimum distance from bracket hooks to the music to the ink of its stave's first items: the clef, key and time signature of the outer staves, over which the hooks curl. The ink is measured on the glyphs' bottom and top profiles ([ADR-0056 §Four Profiles per Glyph](0056-Glyph-Geometry-from-Outlines.md#four-profiles-per-glyph)): `bracketBottom`'s highest ink against the lowest ink of the bottom stave's items, `bracketTop`'s lowest against the highest of the top stave's, wherever across x the two come within the clearance of each other. A glyph whose bands straddle the frame's counts in every band it meets, so that no profile understates the ink.

<img src="../img/braces_brackets/bracket-system-starts.png" width="410" alt="A bracket over a five-line and a one-line stave at the starts of two systems, its hooks clear of the clef and the time signatures">

*The Rite of Spring, the timpani and the gran cassa from 186, the starts of the first two systems on the part page: the bracket over a five-line and a one-line stave, its hooks clear of the bass clef and the time signatures, left of the page's margin. From the workbench, in Bravura.*

#### Bars and Sub-brackets

Two more kinds of mark stand where a bracket or a brace can: in an instrument's entries, as a section's kind, and in the user's changes. The reference model draws them as `allocation.bar` and `allocation.sub_bracket`.

- **A bar** is a bracket without hooks: a line Bracket thickness wide, Bracket distance from the opening line left of it, its ends level with the outer lines of the staves it covers. A string quartet can stand under one.
- **A sub-bracket** is a thin line with a square hook at each end, standing where the older scores have a brace: outside the main bracket or the bar, over the first and second violins, or over each pair of a choir's or a wind section's players. Its line and its hooks are Sub-bracket thickness wide, by default the font's `subBracketThickness`. Each hook runs right from the line's left edge Sub-bracket hook length long, its outer edge level with the outer line, and the hooks' tips stand Sub-bracket distance from the opening line left of it, where nothing stands inside it. A sub-sub-bracket, for divisi, is a sub-bracket one level further out; nesting gives it.

Neither runs past the staves, and neither clears the music beside it as a bracket's hooks do, since nothing of either curls over a stave. In nesting, a sub-bracket's ink is its line and its hooks, so the hooks' tips keep the minimum distance from whatever stands inside it, measured on the ink like every other mark's ([Nesting](#nesting)). Over a one-line stave alone, every mark is as tall as the barline there, from a space above the line to a space below it.

A string quartet under a bar, and first and second violins under a sub-bracket outside the strings' bracket; each figure in this section is the drawing of the data above it, cut to the system's start, from the reference model, in Bravura:

```clojure
;; the layout
:sections {:strings :bar}
```

<img src="../img/braces_brackets/bar.png" width="150" alt="A string quartet under a bar">

```clojure
;; first and second violins
[{:group :violins :kind :sub-bracket}]
;; the layout
:sections {:strings :bracket}
```

<img src="../img/braces_brackets/sub-bracket.png" width="150" alt="The violins' sub-bracket outside the strings' bracket">

**A sub-bracket outside a vertical surface** keeps a distance of its own from it. Where the mark inside it is a bracket, a bar or another sub-bracket, whose ink it faces is a vertical line, it keeps Sub-bracket distance from vertical surface from that line in place of Nested minimum distance, so that at 0 its hooks' tips touch the line, as most contemporary scores draw it. Outside a brace it keeps Nested minimum distance, and a bracket or a bar standing outside a sub-bracket keeps it too. The distance is chosen pair by pair as the nesting measures each mark against each one inside it, so it holds at every height, also where a sub-bracket meets a brace at some heights and a bracket at others. The violins' sub-bracket above stands at its default, 0.4; at 0 its hooks' tips touch the bracket's line:

<img src="../img/braces_brackets/sub-bracket-touching.png" width="150" alt="The violins' sub-bracket, its hooks' tips touching the strings' bracket">

**Its hooks can run on to the opening line**, a common variation: where Sub-bracket hooks to the opening line says so, a sub-bracket at the second level, with only brackets or bars inside it, has its hooks continue across them exactly to the opening line, whatever the distance. It stands where nesting puts it, placed by its ordinary hooks; only its hooks are drawn longer. A sub-bracket at the first level, at any further level, or with another sub-bracket or a brace inside it keeps its hooks as they are. The violins' sub-bracket with Sub-bracket hooks to the opening line on:

<img src="../img/braces_brackets/sub-bracket-to-opening.png" width="150" alt="The violins' sub-bracket, its hooks running across the strings' bracket to the opening line">

### Braces

A brace covers the staves from the top line of its upper stave to the bottom line of its lower, its origin on the bottom line and its ink's rightmost point Brace distance from the opening line left of it (`allocation.brace`). It is scaled by its span over the four stave spaces of a stave's height, a brace being one em, a stave's height, tall.

- **Brace extension** takes every brace's ends past its outer lines, or short of them where it is negative, alike at both ends, from −1 to 1 stave space, 0 by default. The form is still chosen by the span, from line to line; the brace is drawn to the height its ends give it.
- **Small brace scale X** and **Small brace scale Y** scale the small brace, the brace over one stave, across and upwards, so that it can be heavier than the font draws it, since the font's own is too slight over one stave. X makes it that many times as wide as its proportions give, 1.5 by default; Y makes it that many times as tall as its stave, 1.2 by default, scaled about the stave's middle so that it runs past each outer line by half what it gains, as a larger glyph would. The two are independent: its width is X times its proportions' whatever Y is. Brace extension adds to its ends after the scaling. The maximum width still bounds it.

<img src="../img/braces_brackets/brace-ondine.png" width="600" alt="A piano's two staves under one brace at the start of Ondine">

*Ondine, the opening measures: the piano's two staves under one brace. From the workbench, in Bravura.*

#### A Brace Takes Its Form from Its Span

The form is chosen by the span the brace covers, its height in stave spaces, not by the number of staves. Four settings give the forms their bands, each the span its form covers above the one before: Small brace from no span, then Standard brace, Large brace and Larger brace, and above them all the flat brace. A span at a band's end takes the next form. The defaults are midway between the spans of one, two, three, four or five, and six staves 6.5 stave spaces apart, so that the forms change at 9.25, 19.75, 30.25 and 51.25: the small brace for one stave, the standard brace for two, the large brace for three and the larger brace for four or five. Dragging the staves of a grand staff apart moves its brace on to a flatter form. A band of 0 covers no span, so its form is never used; with all four at 0 every brace is the flat brace.

<img src="../img/braces_brackets/brace-forms.png" width="932" alt="Braces over one, two, three, four and six staves: braceSmall, brace, braceLarge, braceLarger and braceFlat">

*The braces example at one, two, three, four and six staves, 6.5 stave spaces apart, at the default settings: `braceSmall`, `brace`, `braceLarge`, `braceLarger` and `braceFlat`, each with its proportion across (x/y) or that it is elongated algorithmically, the span it covers and the white between the staves. The small brace is 1.5 times as wide and 1.2 times as tall as the font draws it, the large and larger braces are narrowed across to the maximum width, and the flat brace, Finale Maestro's, is elongated algorithmically. From the workbench, in Bravura.*

#### A Brace Is Never Wider Than Its Maximum

A brace is scaled proportionally, as SMuFL has it, except that it is never wider than Brace maximum width, 1.5 stave spaces by default; the flat brace has a maximum of its own, Flat brace maximum width, 2 by default, since the flat brace of the font it comes from wants more width than the others ([A Form a Font Lacks Is Bravura's](#a-form-a-font-lacks-is-bravuras)). Where proportional scaling would make its ink wider, the brace is drawn at the size at which its ink is exactly that wide, and the height it still lacks is added in one of two ways, chosen for each form:

- **Elongated by stretching**: the whole brace is stretched upwards evenly, its tips and cusp with it. This is the brace narrowed across to the maximum width.
- **Elongated algorithmically**: the arms alone are lengthened; the tips and the cusp keep the shape the font gives them ([A Brace Elongated Algorithmically](#a-brace-elongated-algorithmically)).

Either way the brace is exactly the maximum width. Its width and rightmost point are read from its left and right profiles.

<img src="../img/braces_brackets/brace-forms-max-width-3.png" width="932" alt="Braces over one, two, three, four and six staves at a maximum width of 3.0">

*The same braces at a Brace maximum width of 3.0: the standard, large and larger braces at their own proportions; the small brace scaled as before, and the flat brace, which has a maximum width of its own, as before. From the workbench, in Bravura.*

#### A Brace Elongated Algorithmically

Engraved braces stop growing wider after two or three staves; above that only their arms grow, the tips and the cusp keeping their size. A brace elongated algorithmically does the same with its font's own outline, taken at the size where it reaches the maximum width.

- **Nothing moves sideways.** Every point of the outline keeps its x; each moves only upwards, by a function f of its height, so the brace stays exactly the maximum width.
- **The tips and the cusp are fixed.** Measured on the outline at one em tall: each tip's zone runs from the brace's end inwards, and the cusp's zone from the cusp outwards, through every height at which either edge of the stroke bends more sharply than 1 per stave space, passing over gentler stretches shorter than 5% of the glyph's height; each tip's zone covers at least 6% of the height, the cusp's at least 4% on either side. A run of sharp bending shorter than 0.5% of the height is a join between the outline's segments, not a curl. In the fixed zones f′ = 1.
- **Each arm on its own.** Between a tip's zone and the cusp's lies an arm. The two arms are measured and lengthened separately, since a font's arms are not exact mirror images; a bend within an arm is the arm's own shape, and stays in it.
- **One smooth hump of stretch.** On each arm f′ = 1 + λg, where g rises by a smoothstep (3u² − 2u³) from 0 at one end of the arm to 1 at its peak and falls by a smoothstep to 0 at the other. f′ and its slope are continuous, so the outline gains no corner, and λ gives each arm half the height the brace lacks.
- **The peak.** Of seventeen positions from 10% to 90% along the arm: those at which the stretch adds the fewest inflections to the arm's two edges, and of those the one whose sharpest bend is gentlest, measured against the sharpest the font draws on that edge of the arm.

**Measured once per font, decided per span.** What the search reads that does not depend on the span, each form's zones and arms and its edges' slopes and second derivatives at 1,000 heights, is measured once per font file and stored beside the font's profiles ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md#brace-measurements-frozen-beside-the-profiles)). The peak depends on the height the brace lacks, so it is decided for each span, from the measurement alone: in floating point where every comparison the decision rests on holds by a margin far larger than the comparison's rounding error, and in exact arithmetic otherwise, so that every decision is the one exact arithmetic makes ([ADR-0037](0037-Measure-Distribution-Optimization.md#floating-point-filters-fast-comparisons-exact-decisions)).

The values are placeholders, found on the workbench.

<img src="../img/braces_brackets/brace-elongation.png" width="1978" alt="Braces over three, four, five, six and ten staves, each elongated by stretching and algorithmically">

*The braces example at three, four, five, six and ten staves, 6.5 stave spaces apart, each brace twice: elongated by stretching, with its proportion across (x/y), then elongated algorithmically; the flat braces Finale Maestro's. From the workbench, in Bravura.*

#### A Form a Font Lacks Is Bravura's

Every font has every form. A form the font lacks, the flat brace excepted, is drawn from Bravura, which has all five, at the same rules, and so are a bracket's ends where the font lacks `bracketTop` and `bracketBottom`, as every glyph a font lacks is ([ADR-0047 §Bravura Supplies Every Missing Glyph](0047-Font-Management.md#bravura-supplies-every-missing-glyph)). A font that has the form but declares no bounding box for it has it, its box taken from its outline.

**The flat brace comes from a font of its own.** Every flat brace is drawn from the Flat brace font, whatever the piece's music font, at the same rules: that font's outline, its measurement and its elongation, and its maximum width, Flat brace maximum width. The setting offers only the fonts that have a flat brace of their own: Bravura, Finale Maestro, Leland and Petaluma among those Ooloi bundles. Its default, Finale Maestro, was chosen on the workbench. Where the Flat brace font is the music font, the piece's own flat brace is drawn.

#### Braces over Reduced Staves

A brace over reduced staves is computed in those staves' own stave spaces, and its gap, its bands and its maximum width are scaled with them, as every profile on a reduced stave is scaled by its factor ([ADR-0056 §Transformations](0056-Glyph-Geometry-from-Outlines.md#transformations)): a harmonium's brace above a piano at a smaller size is the piano's brace at that size. A brace over staves of different sizes is an open item ([B7](#open-items)).

<img src="../img/braces_brackets/braces-two-sizes.png" width="533" alt="A harmonium's two smaller staves and a piano's two staves, each pair under its own brace">

*A harmonium over a piano at Rastral 3: each instrument's brace, the harmonium's at its staves' smaller size. From the workbench, in Bravura.*

### Nesting

Brackets and braces nest to any depth. A bracket over the strings can hold a brace over the first and second violins; a bracket over an eight-part choir, SSAATTBB, a brace over each pair of its voices, SS, AA, TT and BB; and a brace over a piano's three staves another brace over the lower two, as in an étude by Ligeti.

**Normally the smaller stands outside the larger**: the violins' brace stands left of the strings' bracket or long brace, and the choir's four braces left of its bracket. Ligeti's étude is the exception: the brace over all three staves stands outside the one over the lower two. So the instruments state the order, from the staves outwards, and the user can give any other on the layout, whichever staves the marks cover ([The User's Changes](#the-users-changes-by-their-meaning)).

**A section's bracket or brace stands nearest the staves**, inside everything its instruments state.

**Each stands outside every earlier one it overlaps.** Those that do not overlap each other, as the choir's four braces, stand in line.

**Each is moved in from the left until its ink is a minimum distance from what stands inside it**, across and up and down alike. The distance is a setting, Nested minimum distance, but a sub-bracket's from the line of a bracket, a bar or another sub-bracket inside it, Sub-bracket distance from vertical surface ([Bars and Sub-brackets](#bars-and-sub-brackets)); each pair of marks keeps its own, and the ink is measured height by height on the left and right profiles of both as they are drawn ([ADR-0056 §Four Profiles per Glyph](0056-Glyph-Geometry-from-Outlines.md#four-profiles-per-glyph)). So a bracket outside a brace keeps clear of the brace's cusp, which points towards it, and nothing in the margin collides, whatever the font and however deep the nesting. The user can then drag any of them, as an adjustment to what is drawn ([What Each Object Says](#what-each-object-says)).

**Each as near as its ink allows, or those of one level in a straight column**, as the setting Nested brackets and braces says. A mark that overlaps none inside it is at the first level, and any other is one level further out than the outermost it overlaps. The first level stands at its own distance from the opening line, the bracket's, the bar's, the sub-bracket's or the brace's. At each further level:

- **As near as ink allows**, the default: each moves in until its own ink stops it, so that a level of marks of different widths need not line up.
- **In straight columns**: those of one level and one kind are moved alike, the one that needs most room deciding for all of them, so that a level stands in line however its marks differ.

The two placements differ only where the marks of one level and one kind need different room: where, at their heights, they face ink of different widths inside them.

The woodwinds under a bracket, with a sub-bracket over the two flutes, and the strings under a long brace, with a sub-bracket over the two violins: the two sub-brackets stand at one level, the flutes' outside the bracket's line and the violins' outside the brace's upper arm. Each faces a thin line at its own height, so the two placements put them a tenth of a stave space apart, which no figure at this size shows. From the reference model, in Bravura:

```clojure
;; the flutes
[{:group :flutes :kind :sub-bracket}]
;; the violins
[{:group :violins :kind :sub-bracket}]
;; the layout
:sections {:woodwind :bracket, :strings :brace}
```

<img src="../img/braces_brackets/nesting-ink.png" width="150" alt="Flutes under a sub-bracket outside the woodwinds' bracket, and violins under a sub-bracket outside the strings' long brace">

**A bracket's ends stand where they would if it stood alone** at the opening line, clear of the clef, key and time signature of the staves it ends on, however far out it stands. So brackets that end on the same stave end at the same height.

`allocation.left_margin` places them all. The distance's value is an open item ([B1](#open-items)).

### Settings

Each is read only in Stage 5 and moves neither a note nor a line break ([ADR-0053 §Spacing Settings Show What They Can Move](0053-Piece-Window-and-Piece-Preferences.md#spacing-settings-show-what-they-can-move)), except Brackets and braces over one stave, which decides what stands and is read with the layout. Distances are in stave spaces. Two defaults come from the font; the defaults marked as placeholders are to be checked against engraved scores. They stand in this order, under these names, wherever they are shown.

| Setting | Default | What it is |
| --- | --- | --- |
| Bracket distance from the opening line | 0.45, a placeholder | the white between the line and the opening line; the bar's too |
| Bracket thickness | the font's `bracketThickness` (Bravura 0.5) | the bracket's line, across; the bar's too |
| Bracket extension | 0.25, a placeholder | how far the line runs past the outer staves, at least |
| Minimum distance from bracket hooks to the music | 0.25, a placeholder | the least white between each hook and the ink of its stave's first items |
| Sub-bracket distance from the opening line | 0.45, a placeholder | the white between the hooks' tips and the opening line, where nothing stands inside |
| Sub-bracket distance from vertical surface | 0.4, Nested minimum distance's | the least white between a sub-bracket and the line of a bracket, a bar or another sub-bracket nested inside it; at 0 the hooks touch it |
| Sub-bracket thickness | the font's `subBracketThickness` (Bravura 0.16) | the sub-bracket's line and hooks, across |
| Sub-bracket hook length | 1 | how far each hook runs from the line's outer edge to its tip |
| Sub-bracket hooks to the opening line | off | whether a sub-bracket at the second level, with only brackets or bars inside it, has its hooks run on to the opening line |
| Brace distance from the opening line | 0.35, a placeholder | the white between the brace's ink and the opening line |
| Brace maximum width | 1.5 | the greatest width of a brace's ink, the flat brace's excepted |
| Brace extension | 0 | how far every brace's ends run past its outer lines, or short of them, from −1 to 1 |
| Nested minimum distance | 0.4, a placeholder | the least white between a mark and what stands inside it |
| Nested brackets and braces | as near as ink allows | each mark as near as its ink allows, or those of one level and kind in a straight column |
| Brackets and braces over one stave | off | whether a bracket or a brace stands over one stave by itself |
| Small brace scale X | 1.5 | how many times as wide as its proportions give the small brace is drawn |
| Small brace scale Y | 1.2 | how many times as tall as its stave the small brace is drawn, about the stave's middle |
| Small brace | 9.25, a placeholder | the span the small brace covers, from none |
| Small brace elongation | by stretching | how a small brace wider than the maximum gains height: by stretching, or algorithmically |
| Standard brace, and its elongation | 10.5, a placeholder; by stretching | the span the standard brace covers above the small brace's |
| Large brace, and its elongation | 10.5, a placeholder; by stretching | the span the large brace covers above the standard brace's |
| Larger brace, and its elongation | 21, a placeholder; by stretching | the span the larger brace covers above the large brace's; the flat brace above it |
| Flat brace elongation | algorithmically | the same for the flat brace |
| Flat brace font | Finale Maestro | the font every flat brace is drawn from, one of those with a flat brace of their own |
| Flat brace maximum width | 2 | the greatest width of the flat brace's ink |

The bands are deltas on each other, so what a reader needs is their running sum: on the workbench each band shows beside its name where it starts and where it ends.

## Names

A name can belong to an instrument, to a brace over some of its staves, or to a stave. Each has a full name and a short name, and the instrument's is composed with its number by ADR-0054's function. A name is centred on the staves it covers:

| Whose name | For instance | Where it stands |
| --- | --- | --- |
| The instrument's | "Piano", "Organ" | Centred on all the instrument's staves |
| A brace's | "Manual" over an organ's two manual staves; "Soprano" over the two soprano staves of an eight-part choir | Centred on the brace's staves |
| A stave's | An organ's "Pedal"; "R.H." and "L.H." on a piano; "S1" and "S2" under the brace named "Soprano"; "Soprano" in a choir on four staves | At its own stave |

**Each instrument says which of its names are shown**, in two statements: whether its own name is shown, and what its staves show, which is no names, one for each brace, or one for each stave. With one for each brace, a stave under no named brace shows its own name, as an organ's pedal does. Where the instrument's name is shown beside others, it stands left of them, centred on all its staves, at the distance that Names and numbers: distance sets. The library gives an instrument what it starts with, and in a piece, where the instrument is its own copy, the user can change both:

| Instrument | Its own name | Its staves' names |
| --- | --- | --- |
| A piano, a harp, an organ, and every other that is not a choir | Shown | None |
| A choir with named braces, such as SSAATTBB | Not shown | One for each brace: "Soprano", "Alto", "Tenor", "Bass" |
| Any other choir | Not shown | One for each stave |

An organ shows "Organ" because "Manual" and "Pedal" do not say, among other instruments, which instrument they belong to. It can show those two instead, or all three. A choir can show "S1", "S2", "A1" and so on, one for each stave, and two like choirs are told apart by showing their own names beside their staves'. The hands of a keyboard instrument need no names while both are there.

**A stave left alone shows its own name**, whatever its instrument shows otherwise. A stave is alone where a system shows no other stave of its instrument, or no other of those its brace joins, the rest being suppressed there ([B12](#open-items)). Its own name then stands in the place of the brace's: the second sopranos without the first are "S2", not "Soprano". Where it is the only stave of its instrument and the instrument's name is shown, the two are one label, the instrument's name first: "Piano L.H.", since "L.H." does not say which instrument it is. A stave without a name of its own, such as one of a divided string section's, shows what it shows in company.

**The first system shows full names, the following ones short names.** Names on the first system and Names on the following systems ([ADR-0016 §Instrument names](0016-Settings.md#instrument-names)) each say full, short or none, since an orchestral score needs names throughout, and a piece for one or a few instruments that never hides a stave may need none after the first system. **An empty short name shows nothing** where short names are shown: the full name does not take its place, so that one instrument can be left unnamed after the first system while the others keep their short names.

**A new movement begins with a first system.** A system that begins right after a barline that ends a movement, a final barline or one the user has marked ([The End of a Movement](#the-end-of-a-movement)), shows the names Names on the first system says, and has the first system's room left of its staves ([ADR-0037 §Variable System Widths](0037-Measure-Distribution-Optimization.md#variable-system-widths)). After any other barline, a system is one of those that follow.

**In a part, the instrument's own name never stands in the left margin.** A part, a layout for one musician, bears its instrument's name on its pages instead: in a text box at the top left of the first page, and in a header on each page after it, which the layout's pages carry as they carry the page number ([ADR-0037 §Variable System Widths](0037-Measure-Distribution-Optimization.md#variable-system-widths)). The names of the instrument's staves stand in the margin as in a score: a choir's part shows its voices' names, and a piano's left hand standing alone is "L.H.", without "Piano". A layout for several musicians, such as one for the first and the second flute together, shows its names as a score does.

**Neighbours with one name share it.** Where instruments with the same name and one stave each stand next to each other, the name stands once, centred on all their staves, with each player's number at its own stave: "Horn in F" once, and 1, 2, 3 and 4. The user can change this for any group, either way: a name for each player where Ooloi would share it, or a shared one where it wouldn't. The shared name is the instrument's name as it stands. Ooloi never makes a plural of it.

The names say who shares, so no setting for each instrument family is needed. A transposing instrument's key is part of its name ([ADR-0054](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md)), so horns in F and horns in E have two names. Violin I and Violin II are two names in the Instrument Library, and each keeps its own. A harp or a piano keeps its own too, since its name is already centred on its own staves.

**A shared name's numbers stand each at its own stave by default**, so that the reader sees which player a stave belongs to, which matters most on the later systems, where some of the staves may be hidden. They can stand together on the line below the name instead, or not be shown. Full names and short names each have a setting for it, Full names: players' numbers and Short names: players' numbers ([ADR-0016 §Instrument names](0016-Settings.md#instrument-names)), since many engraved scores number the players on the first system and not after it. **Where some of those who share a name are left out of a system, the ones that remain always show their numbers**, whatever the setting says: "Horn in F" with 3 and 4, at their own staves where the setting shows none. One that remains alone has its name and number as one label, "Horn in F 3". Without the numbers, two horns of four would read as the first two. How a number is written follows the piece's numbering settings ([ADR-0054 §6](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md#6-numerals-three-piece-settings)).

**Every name and number in the left margin is a text box on the score page, and the user can edit it.** An edit changes the text that stands there, in that system, never the instrument's name. Within a system, the rule is the one for the names of musicians and layouts in the Piece Window (ADR-0054 [§3](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md#3-when-a-number-appears-and-when-it-goes-the-crossings-and-the-freeze) and [§5](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md#5-numbers-are-model-state-the-displayed-name-is-composed)):

- **While a system begins with the same measure, Ooloi overwrites only what it wrote itself.** When casting off changes where the system ends, or when a name, a number or a setting its texts are composed from changes, Ooloi writes afresh every text that is still its own: blank, or equal to what it composed before the change. A text the user typed is neither, and stands.
- **When casting off gives a system another first measure, Ooloi writes all its names and numbers afresh**, those the user typed among them. It is the measure itself that counts, not its number, so measures added earlier in the piece change nothing as long as the system still begins where it did. A [frozen system](0037-Measure-Distribution-Optimization.md#frozen-systems) keeps its measures, and so its texts.
- **Emptying a text box asks for Ooloi's own text back.** A name is therefore not hidden by emptying it.

**Names fit their room, never the room the names.** Names stand between the names' margin and the brackets and braces, and the layout says how wide that room is: one width for the first system, one for every other, and a width of its own where the user has given a system one ([ADR-0037 §Variable System Widths](0037-Measure-Distribution-Optimization.md#variable-system-widths)). Until a layout is given widths of its own, they are the piece's standard widths, those of a score or those of a part ([ADR-0016 §Instrument names](0016-Settings.md#instrument-names)). A command calculates the two widths from the names and sets them for the layout, once, when the user asks for it; after that they are values like any other. A name too long for its room is broken over two or more lines, and the user can choose where. One that does not fit even so, such as a single long word, is drawn whole and sticks out to the left, past the names' margin: Ooloi neither cuts nor shrinks it, nor widens the room, but lets the user know that it does not fit. Changing a name, or the staves a system shows, therefore moves no system and no line break.

**Names stand in a column**, left of the brackets and braces and as wide as the widest of the system's names, those of its hidden staves among them, so that hiding a stave moves no name. In the column a name is centred, ends at the right edge, near the staves, or starts at the left edge. The full names and the short names each have a setting for it, Full names: alignment and Short names: alignment ([ADR-0016 §Instrument names](0016-Settings.md#instrument-names)), both centred by default. Centred names form one balanced column, however different their lengths, and printed scores centre them: Breitkopf & Härtel's from the nineteenth century, and Bärenreiter's *Neue Bach-Ausgabe*, among many. The two settings are apart because the names differ: full names vary much in length, so their alignment shows at once, while short names are nearly equal, and a house may want a straight edge there and not on the first system.

**Short names can stand above their staves instead**, over the start of each stave, as some older orchestral scores have them. Short names: placement ([ADR-0016 §Instrument names](0016-Settings.md#instrument-names)) says which, and the margin is the default. Full names always stand in the margin. The room for names is the layout's and never follows the names, so changing the setting moves no system and no line break; the systems whose names stand above can then be given less room, or none.

**The names have a font and a size of their own**, Instrument name font and Instrument name size ([ADR-0016 §Fonts](0016-Settings.md#fonts)), as each type of text has ([ADR-0047 §The Default Music Font and Glyph Deviations](0047-Font-Management.md#the-default-music-font-and-glyph-deviations)): the default text font until the user gives them another, and a size in stave spaces, the same for full names and short names.

**One setting keeps names and numbers at their distance**, Names and numbers: distance ([ADR-0016 §Instrument names](0016-Settings.md#instrument-names)), 1 stave space by default. In a system without players' numbers it is the distance from the right edge of the widest name to the brackets and braces. In a system with numbers at their own staves, the numbers stand at that distance from the brackets and braces, and the widest name at the same distance from the numbers.

## Barlines

### Barlines Joined and Broken

What stands in the left margin and where the barlines inside the score break are two separate decisions, and neither follows from the other. The line that opens a system belongs to the left margin and runs through all its staves; a system of a single stave has none. Every other barline is joined or broken between each pair of neighbouring staves, and the result reaches Stage 2 as an input.

- **An instrument says where it breaks barlines**: before it, after it, or both. A piano, a harp and a marimba do both, so that their barlines join their own staves and no others.
- **A stave can say the same**, within its instrument. An organ's pedal stave breaks barlines before it, so that they join the two manual staves and stop there; every stave of a choir breaks them before it, leaving the words between the staves clear, in whatever order its staves stand.
- **A musician can say the same**, so that a player who doubles has the barlines joined across their own instruments and broken from their neighbours: a percussionist with several instruments, laid out by player, or a pianist doubling celesta.
- **Breaks only add.** What a musician, an instrument and a stave say is never in conflict: each can only break, and two staves are broken where any of them says so.
- **An instrument that says nothing takes part.** A cor anglais among the woodwinds is joined to its neighbours as they are to each other.
- **Barlines break wherever the section changes, in a layout organised in [sections](#instrument-groups)**: between two sections, for instance the woodwinds and the brass of an orchestral score, and between a section and a family the layout does not name. Between two families it does not name, and in a layout not organised in sections, they run through, and stop only where a musician, an instrument or a stave says so: in a piano trio they join the violin and the cello and break at the piano.
- **Some types of barline run through every stave**, whatever the instruments and their staves say. The piece names them, in a setting that holds for every layout, by default the final barline alone; the thick and the double thick barline follow the instruments, the staves and the sections as the others do. Where it names none, a final barline breaks where the others do; where it names the double barline too, a double barline closing a passage for harmonium and piano runs through both.
- **The rule reads the staves a system shows.** Two staves with a stave between them suppressed in a system stand together there, and are joined or broken as the rule says of them: what the suppressed stave says of its own barlines says nothing of theirs, and the user's entry for the two holds wherever they stand together.
- **The user has the last word.** Any barline can be joined or broken between any two neighbouring staves, whatever the musicians, the instruments, the staves and the types forced to join say, except where the two staves' types differ there, which leaves nothing one stroke could join, or where both are tick barlines or both short barlines, which are never drawn between staves ([A Barline's Type](#a-barlines-type)).
- **The user can hide any part of a barline**: its stretch across a stave, its stretch between two staves, or the whole of it, through the full stack. Barlines hidden across the staves and drawn between them are the *Mensurstriche* of early-music editions. A hidden part is not drawn, and by default it gives up its space: each stave keeps room for the widest of the strokes still drawn at it, its own and those between it and its neighbours, so that *Mensurstriche* keep room for their strokes and a barline hidden through the full stack leaves none. Where the user chooses, a hidden part keeps its place and its space instead, and guards the ink beside it as if it were drawn; the choice is made with the parts hidden, and stays with them, so that one score can have *Mensurstriche* in one passage and a hidden barline that keeps its space in another. A hidden part that keeps its space is read only in Stage 5 and moves nothing; one that gives it up is an input to Stage 2, as a break is.

The fields that state all of this are in [Barlines as Data](#barlines-as-data), and each case is drawn in its [examples](#examples-from-the-simplest).

### A Barline's Type

**The piece gives each barline its type, and a family, an instrument or a stave can give one of its own** for that barline, where the others keep the piece's, so that one measure can close with different barlines on different staves. Each stave's type at a barline is the most specific given: its own, else its instrument's, else its family's, else the piece's, and thin where none gives one. A family's type is held by the piece, so that it reaches every layout and every part; an instrument's and a stave's are held on their own records, as their breaks are. A repeat can be given for one location as any other type can.

**Two neighbouring staves whose types differ are broken at that barline**, since a stroke cannot change on its way from one stave to the next. This comes before the user's entries, which can join only what one stroke can draw, and so a type the piece forces to join every stave joins two staves only where both have it.

**Tick and short barlines are never joined.** Two neighbouring staves are broken where the barline is a tick barline on both or a short barline on both, before the user's entries and the types forced to join, since each is a single thin line on its own stave and is never drawn between staves ([ADR-0055 §Barlines](0055-Horizontal-Spacing.md#barlines)).

**A winged repeat's wings stand at the outer ends of each run of staves its barline joins**: a top wing on the run's highest stave and a bottom wing on its lowest, so that a run of joined staves takes one pair of wings and a stave joined to nothing takes both ([ADR-0055 §Barlines](0055-Horizontal-Spacing.md#barlines)).

**A barline is as wide as its widest stroke.** Each narrower stroke, of a narrower type or on a stave of a smaller size, stands with its right edge on the barline's, so that the barline ends at one x through its stack, and each stave keeps its least distances from its own stroke ([ADR-0055 §Barlines](0055-Horizontal-Spacing.md#barlines)). The piece's type stays the barline's for what follows from the barline itself: whether it ends a movement ([The End of a Movement](#the-end-of-a-movement)), the repeats that start a section, and the penalty the soft preferences give a break there ([ADR-0037 §Editorial Control Mechanisms](0037-Measure-Distribution-Optimization.md#editorial-control-mechanisms)). A family's, an instrument's or a stave's type changes what is drawn and the widths, and nothing else.

**A barline that starts a section, split by a system break, follows its barline in both its parts**: its form at the system's end and its form at the next system's start ([ADR-0055 §Barlines](0055-Horizontal-Spacing.md#barlines)) take the barline's joins, its types and its hidden parts, an override or a hidden part at the barline reaching both. Each of its forms is taken from the staves that count a stroke at it, so such a barline hidden through the full stack and giving up its space takes no room at either end, nor within a system.

The types themselves are listed in [Barline Types](#barline-types), and each of these cases is drawn in the [examples](#examples-from-the-simplest).

### The End of a Movement

**A final barline ends a movement, and the user can mark any other barline as the end of one**, such as the end repeat that closes a minuet, or the double barline before a movement that follows without a pause. The barline is drawn as before; what comes after it is a new movement:

- A key or time change taking effect there is not announced at the end of a system, and a key change cancels nothing ([ADR-0055 §The Bar Boundary](0055-Horizontal-Spacing.md#the-bar-boundary)).
- A system that begins right after it is a first system, with the names and the room left of its staves that the piece's own first system has ([Names](#names)).

**The piece holds the marks**, as it holds the barlines' types, so that the score and every part follow them. They are a sorted map from the measure a movement begins with, counted from 0, to a map of what the user has said about that movement. A mark on a barline is stored for the measure after it, and is an empty map where nothing else is said:

```clojure
{80 {}}    ; the barline after the eightieth measure is marked: a movement begins with the eighty-first
```

- **An entry says that a movement begins there**, whatever the barline before it.
- **A final barline needs no entry**, since it ends a movement by itself. There, an entry only adds what the user says about the movement.
- **The first movement can have an entry too**, at `0`, though no barline comes before it.

Stage 2 reads the marks, as it reads the barlines' types.

**Only a final barline ends a movement without a mark.** An end repeat and a double barline stand within a movement more often than at its end, so Ooloi does not take either for the end of one.

**The mark can be found where it was made** ([No Hidden State](#no-hidden-state)). A marked barline looks like any other, so its context menu says that it is marked, and takes the mark away. The field's name and the menu's wording are an open item ([B14](#open-items)).

**A piece's movements are found by searching, never stored.** The first begins with the piece, and each of the others with the measure after a final barline or with an entry of the map. The search goes through the piece's barline types and the map from the beginning, both of which hold only what the user has set, and never through the measures. That is quick enough on the longest score that nothing is cached, so there is no cache to clear when a measure, a barline or a mark changes. A movement's number is its place in that order. A list of them can be shown in the user interface, they can be numbered on the page, and a movement in which a part has nothing but rests can be found, and marked "Tacet" there.

### Barlines as Data

Barlines are stated in fields of the musician, the instrument, the stave, the piece and the layout, and in one setting of the piece. Each field holds only what nothing else says: at its default it says nothing, and the barline follows the rest.

#### The Fields

| Where | Field | What it says | Its form | Default |
| --- | --- | --- | --- | --- |
| Musician, instrument, stave | `:barline-break-before?` | whether barlines break between it and the one before it | a boolean | `false` |
| Musician, instrument, stave | `:barline-break-after?` | whether barlines break between it and the one after it | a boolean | `false` |
| Piece | `:barline-types` | the type of each barline that is not thin | a map from a barline to a type other than `:thin` | `{}` |
| Piece | `:family-barline-types` | each family's own types | a map from a family to a map from a barline to a type | `{}` |
| Instrument, stave | `:barline-types` | its own types | a map from a barline to a type | `{}` |
| Piece, a setting | `:barline-joins-by-type` | the types that run through every stave, in every layout | a set of types | `#{:final}` |
| Layout | `:barlines` | what the user has joined, broken and hidden | a map from a barline to its parts ([The Layout's Barlines](#the-layouts-barlines)) | `{}` |

- **A barline is given by the measure it closes**, counted from 0: `15` is the barline after the sixteenth measure, `71` the one after the seventy-second. Nothing else stands for a barline: its lines, dots and width follow from its type and the settings.
- **A break is `true` or `false`**, and only `true` says anything. A musician's break stands between it and its neighbouring musicians, an instrument's between it and its neighbouring instruments, and a stave's between it and its neighbouring staves within its instrument.
- **A family** is one of the eight of [Where an Instrument Is Defined](#where-an-instrument-is-defined): `:woodwind`, `:brass`, `:percussion`, `:other`, `:keyboard`, `:plucked`, `:voice` and `:strings`.
- **`:thin` stands where it says something.** A stave's, an instrument's or a family's `:thin` makes the barline thin there whatever the piece's type is. The piece's map never holds it, since a barline the piece does not give is thin.

#### Barline Types

A type is one of seventeen keywords, the types of [ADR-0055 §Barlines](0055-Horizontal-Spacing.md#barlines). The last five start a section, and take a form of their own at a system's end and at a system's start. Each is drawn here as the barline after the first of two measures, on two staves that nothing breaks, given by the piece as `{0 :dashed}` gives the dashed barline; from the reference model, in Bravura.

| Keyword | The barline | As drawn |
| --- | --- | --- |
| `:thin` | a thin line | <img src="../img/barlines/type-thin.png" width="270" alt="A thin barline through two staves"> |
| `:double` | two thin lines | <img src="../img/barlines/type-double.png" width="270" alt="A double barline through two staves"> |
| `:final` | a thin and a thick line | <img src="../img/barlines/type-final.png" width="270" alt="A final barline through two staves"> |
| `:thick` | a thick line | <img src="../img/barlines/type-thick.png" width="270" alt="A thick barline through two staves"> |
| `:double-thick` | two thick lines | <img src="../img/barlines/type-double-thick.png" width="270" alt="A double thick barline through two staves"> |
| `:dashed` | a dashed line | <img src="../img/barlines/type-dashed.png" width="270" alt="A dashed barline through two staves and between them"> |
| `:double-dashed` | two dashed lines | <img src="../img/barlines/type-double-dashed.png" width="270" alt="A double dashed barline through two staves and between them"> |
| `:dotted` | a line of dots | <img src="../img/barlines/type-dotted.png" width="270" alt="A dotted barline through two staves and between them"> |
| `:tick` | a stroke across the stave's top line, never drawn between staves | <img src="../img/barlines/type-tick.png" width="270" alt="A tick barline across each stave's top line, nothing between the staves"> |
| `:short` | a line across the middle of the stave, never drawn between staves | <img src="../img/barlines/type-short.png" width="270" alt="A short barline across the middle of each stave, nothing between the staves"> |
| `:end-repeat` | dots, a thin and a thick line | <img src="../img/barlines/type-end-repeat.png" width="270" alt="An end repeat through two staves"> |
| `:winged-end-repeat` | an end repeat with wings | <img src="../img/barlines/type-winged-end-repeat.png" width="270" alt="A winged end repeat through two staves, its wings at the top and the bottom"> |
| `:start-repeat` | a thick and a thin line, and dots | <img src="../img/barlines/type-start-repeat.png" width="270" alt="A start repeat through two staves"> |
| `:combined-repeat` | an end repeat and a start repeat in one, in the form a setting gives | <img src="../img/barlines/type-combined-repeat.png" width="270" alt="A combined repeat through two staves"> |
| `:reverse-final` | a thick and a thin line | <img src="../img/barlines/type-reverse-final.png" width="270" alt="A reverse final barline through two staves"> |
| `:winged-start-repeat` | a start repeat with wings | <img src="../img/barlines/type-winged-start-repeat.png" width="270" alt="A winged start repeat through two staves, its wings at the top and the bottom"> |
| `:winged-combined-repeat` | a combined repeat with wings | <img src="../img/barlines/type-winged-combined-repeat.png" width="270" alt="A winged combined repeat through two staves, its wings at the top and the bottom"> |

**A stave's type at a barline** is the most specific given: its own, else its instrument's, else its family's, else the piece's, and `:thin` where none gives one ([A Barline's Type](#a-barlines-type)).

#### The Layout's Barlines

The layout's `:barlines` holds the user's entries, each for one part of one barline: a map from the barline, given by the measure it closes, counted from 0, to a map from the part to the entry. What has an entry, the user has selected and changed; what has none does as the rule says. Here, with the staves' ids written as words, the barline closing the sixteenth measure is hidden across the violin and broken between the violin and the cello:

```clojure
;; the layout
:barlines {15 {violin          {:hidden true}
               #{violin cello} {:barline :break}}}
```

**The layout holds the overrides and what is hidden**, as it holds its locks: user data that formatting reads and never writes ([ADR-0037 §Layout Is a Function of the Piece](0037-Measure-Distribution-Optimization.md#layout-is-a-function-of-the-piece)). Two staves are neighbours only in a layout, and another layout may have an instrument between them. An override says join or break for one barline and one pair of staves, and holds in every system where the two stand together, also where a stave between them is suppressed there ([B12](#open-items)). Where there is none, the barline follows the instruments and its type, and goes on following them when they change. Overrides and hidden parts refer to their staves by their ids, so they are kept consistent with the piece as the layout's references to its musicians are ([ADR-0053 §The Ordinary Musician API, on a Layout](0053-Piece-Window-and-Piece-Preferences.md#the-ordinary-musician-api-on-a-layout)): remapped when the piece is cloned, and removed when a stave they refer to is deleted.

| Key | The part of the barline |
| --- | --- |
| a stave's id | the stretch across the stave |
| a set of two staves' ids | the stretch between the two, wherever they stand together in a system |

| In the entry | Its value | For | What it says |
| --- | --- | --- | --- |
| `:barline` | `:join` | two staves | the barline joins them |
| `:barline` | `:break` | two staves | the barline breaks between them |
| `:hidden` | `true` | any part | the part is not drawn, and gives up its space |
| `:retain-space` | `true` | a part with `:hidden true` | the hidden part keeps its space |

- **An entry holds `:barline`, `:hidden` or both**, and `:retain-space` stands only beside `:hidden true`. `:barline` stands only for two staves, since a join or a break is between two.
- **Nothing is stored for a barline as a whole.** One broken from top to bottom has an entry for each two neighbouring staves, and one hidden from top to bottom an entry for each stave and each two neighbouring staves.
- **The ids refer to staves of the musicians the layout lists**, and any other is refused. The two staves of a pair are a set because the layout knows their order.
- **A part is hidden where its own entry hides it, and drawn otherwise**, so that a part shown again has no entry that says so.

What decides whether a barline joins two neighbouring staves, and whether a part of it is drawn, is in [What Decides](#what-decides).

#### Examples, from the Simplest

Staves are given by their ids, which the examples write as words. Each figure is the drawing of the data above it, in 4/4, over four measures unless the example says otherwise; from the reference model, in Bravura.

**Nothing stated.** Every field is at its default: every barline is thin, and joins every two neighbouring staves in a layout not organised in sections. Here a violin, a cello and a piano, the piano's two staves under its own brace.

```clojure
;; the piece
:barline-types {}, :family-barline-types {}
;; each musician, instrument and stave
:barline-break-before? false, :barline-break-after? false
;; the layout
:barlines {}
```

<img src="../img/barlines/nothing-stated.png" width="306" alt="A violin, a cello and a piano over four measures, every barline thin and joined through all four staves">

**A final barline.** The four measures end with one. It runs through every stave, since the piece's setting names `:final` by default.

```clojure
;; the piece
:barline-types {3 :final}
```

<img src="../img/barlines/final-barline.png" width="306" alt="The same, the barline after the fourth measure a final barline through all four staves">

**Several types.** A double barline after the first measure, a start repeat after the second, an end repeat after the third and a final barline after the fourth:

```clojure
;; the piece
:barline-types {0 :double, 1 :start-repeat, 2 :end-repeat, 3 :final}
```

<img src="../img/barlines/several-types.png" width="306" alt="The same with a double barline, a start repeat, an end repeat and a final barline">

**A piano among other instruments.** Its barlines join its own two staves and no others: in a piano trio they join the violin and the cello, and break at the piano.

```clojure
;; the piano
:barline-break-before? true, :barline-break-after? true
```

<img src="../img/barlines/piano-trio.png" width="306" alt="The piano trio, its barlines joined between the violin and the cello and between the piano's two staves, and broken above the piano">

**An organ.** The pedal stave breaks barlines before it, so that they join the two manual staves and stop there.

```clojure
;; the organ's pedal stave
:barline-break-before? true
```

<img src="../img/barlines/organ.png" width="286" alt="An organ's three staves, the barlines joined between the two manual staves and broken above the pedal stave">

**A player who doubles.** A percussionist playing tam-tam and gran cassa, laid out by player between a flute and a violin: the barlines join the player's instruments and break from the neighbours.

```clojure
;; the percussionist
:barline-break-before? true, :barline-break-after? true
```

<img src="../img/barlines/player-who-doubles.png" width="300" alt="A flute, a tam-tam, a gran cassa and a violin, the barlines joined between the two percussion staves and broken above and below them">

**A layout in sections.** A flute, an oboe, a horn, a trumpet, a violin and a cello, over three measures, in a layout organised in sections: the barlines join within each section and break between them.

```clojure
;; the layout
:sections {:woodwind :bracket, :brass :bracket, :strings :bracket}
```

<img src="../img/barlines/sections-break.png" width="304" alt="Six staves in three sections, each under a bracket, the barlines joined within each section and broken between them">

**A stave suppressed.** A violin, a piano and a cello, over three measures, the piano breaking barlines before and after it: broken around the piano.

```clojure
;; the piano
:barline-break-before? true, :barline-break-after? true
```

<img src="../img/barlines/suppressed-shown.png" width="306" alt="A violin, a piano and a cello, the barlines broken above and below the piano">

The piano suppressed in the system: the violin and the cello stand together there and are joined, since what the piano says of its barlines says nothing of theirs.

<img src="../img/barlines/suppressed-hidden.png" width="301" alt="The violin and the cello alone in the system, their barlines joined">

**A family's type.** A flute, a violin and a cello. The strings close the second measure with a dashed barline, where the flute's is thin, and the flute and the violin are broken there, their types differing.

```clojure
;; the piece
:family-barline-types {:strings {1 :dashed}}
```

<img src="../img/barlines/family-type.png" width="301" alt="After the second measure, a thin barline on the flute and a dashed barline through the violin and the cello, broken between the flute and the violin">

**An instrument's type.** A trumpet, the timpani and a violin. The timpani keep a thin barline where the piece has a double one.

```clojure
;; the piece
:barline-types {1 :double}
;; the timpani
:barline-types {1 :thin}
```

<img src="../img/barlines/instrument-type.png" width="286" alt="After the second measure, a double barline on the trumpet and the violin and a thin one on the timpani, broken between them">

**A stave's type, narrower than another's.** A violin and a cello, over three measures, the violin's own double barline over the cello's thin one, broken between them and ending at one x:

```clojure
;; the violin
:barline-types {1 :double}
```

<img src="../img/barlines/narrower-stroke.png" width="301" alt="After the second measure, a double barline on the violin and a thin barline on the cello, broken between them, their right edges in line">

**The types that run through every stave.** A harmonium and a piano, each breaking barlines before and after it, a double barline after the second measure and a final barline after the fourth. By default the final barline alone runs through both instruments.

```clojure
;; the piece
:barline-types {1 :double, 3 :final}
;; the piece's setting, by default
:barline-joins-by-type #{:final}
```

<img src="../img/barlines/forced-default.png" width="310" alt="A harmonium and a piano, the double barline broken between them and the final barline through both">

With none named, the final barline breaks where the others do:

```clojure
;; the piece's setting
:barline-joins-by-type #{}
```

<img src="../img/barlines/forced-none.png" width="310" alt="The same, the final barline broken between the two instruments too">

With the double barline named too, it runs through both:

```clojure
;; the piece's setting
:barline-joins-by-type #{:final :double}
```

<img src="../img/barlines/forced-double.png" width="310" alt="The same, the double barline and the final barline through both instruments">

**A winged repeat.** In a piano trio over three measures, the piano breaking barlines before and after it, a winged end repeat after the second measure: a pair of wings on the violin and the cello, which it joins, and a pair on the piano.

```clojure
;; the piece
:barline-types {1 :winged-end-repeat}
```

<img src="../img/barlines/winged-runs.png" width="306" alt="A winged end repeat in a piano trio, its wings at the top of the violin and the bottom of the cello, and at the top and the bottom of the piano">

**A repeat split by a system break.** Eight measures cast off on two systems, a combined repeat where they break: an end repeat ends the first system and a start repeat starts the next.

```clojure
;; the piece
:barline-types {2 :combined-repeat}
```

<img src="../img/barlines/split-repeat.png" width="323" alt="A violin and a cello on two systems, the first ending with an end repeat and the second starting with a start repeat">

**Two staves joined at one barline.** In the piano trio, the cello and the piano's upper stave, which the piano's break parts, joined at the barline after the second measure:

```clojure
;; the layout
:barlines {1 {#{cello piano-upper} {:barline :join}}}
```

<img src="../img/barlines/joined-at-one-barline.png" width="306" alt="The piano trio, the barline after the second measure joined between the cello and the piano">

**Two staves broken at every barline.** The piano's two staves, barred apart throughout, with an entry at each barline:

```clojure
;; the layout
:barlines {0 {#{piano-upper piano-lower} {:barline :break}}
           1 {#{piano-upper piano-lower} {:barline :break}}
           2 {#{piano-upper piano-lower} {:barline :break}}
           3 {#{piano-upper piano-lower} {:barline :break}}}
```

<img src="../img/barlines/broken-at-every-barline.png" width="306" alt="The piano trio, every barline broken between the piano's two staves">

**A part hidden.** The barline after the second measure, not drawn across the violin:

```clojure
;; the layout
:barlines {1 {violin {:hidden true}}}
```

<img src="../img/barlines/part-hidden.png" width="306" alt="The piano trio, the barline after the second measure missing across the violin's stave">

**A whole barline hidden.** A violin and a cello in quarter notes. The barline after the second measure is hidden and gives up its space, so that the notes run on as within a measure; the one after the third is hidden and keeps its space. Each is hidden across both staves and between them.

```clojure
;; the layout
:barlines {1 {violin           {:hidden true}
              #{violin cello}  {:hidden true}
              cello            {:hidden true}}
           2 {violin           {:hidden true, :retain-space true}
              #{violin cello}  {:hidden true, :retain-space true}
              cello            {:hidden true, :retain-space true}}}
```

<img src="../img/barlines/whole-barline-hidden.png" width="301" alt="A violin and a cello in quarter notes, the barline after the second measure gone with its space, the one after the third gone with its space kept">

***Mensurstriche.*** Four voices, each breaking barlines before and after it, the piece ending with a final barline: the barlines after the first three measures joined between the staves and hidden across them. The final barline has no entry, and is drawn whole, since its type runs through every stave.

```clojure
;; the layout, the same entries at each of the three barlines
:barlines (zipmap [0 1 2]
                  (repeat {#{soprano alto} {:barline :join}
                           #{alto tenor}   {:barline :join}
                           #{tenor bass}   {:barline :join}
                           soprano {:hidden true}
                           alto    {:hidden true}
                           tenor   {:hidden true}
                           bass    {:hidden true}}))
```

<img src="../img/barlines/mensurstriche.png" width="286" alt="Four voices, the barlines drawn between the staves alone, and the final barline whole">

**A score and its part.** An entry holds in its own layout alone: the piano's two staves are barred apart in the score, and joined in the piano's part, which has no entry.

```clojure
;; the score
:barlines {0 {#{piano-upper piano-lower} {:barline :break}}
           1 {#{piano-upper piano-lower} {:barline :break}}
           2 {#{piano-upper piano-lower} {:barline :break}}
           3 {#{piano-upper piano-lower} {:barline :break}}}
```

<img src="../img/barlines/score.png" width="306" alt="The piano trio's score, the piano's two staves barred apart at every barline">

```clojure
;; the piano's part
:barlines {}
```

<img src="../img/barlines/part.png" width="303" alt="The piano's part, its two staves joined">

#### What the Rule Gives

For each barline of a system, the rule gives four things, each in order from the top of the staves the system shows:

| Key | One for each | Its value |
| --- | --- | --- |
| `:joins` | two neighbouring staves | `true` where the barline joins them, `false` where it breaks between them |
| `:types` | stave | the stave's type there |
| `:across` | stave | the part across the stave: `{}` drawn, `{:hidden true}` hidden and giving up its space, `{:hidden true, :retain-space true}` hidden and keeping it |
| `:between` | two neighbouring staves | the part between them, in the same form |

**What is drawn of a barline** is given by the rule for each stave a system shows and each two neighbouring staves: drawn, hidden giving up its space, or hidden keeping it, by the part's own entry ([The Layout's Barlines](#the-layouts-barlines)). A part between two staves the barline does not join is never drawn, whatever `:between` says, and hiding it changes nothing. Stage 5 draws each stave's own stroke, of its own type, its right edge on the barline's.

## No Hidden State

**Hidden state is anything Ooloi keeps that will decide what happens later where the user has done nothing, with nothing to show the user that it will.** An order to break every barline, kept and obeyed in measures not yet written, would be hidden state: a measure added long afterwards would be broken between its staves, and nothing on the page would say why. The commands on the score page leave none behind, with one exception, given at the end of this section.

The reasons are the user's:

- **It cannot be foreseen.** Adding a measure would do more than add a measure, and what more it did would depend on something done long before, perhaps by somebody else.
- **It cannot be explained.** The page shows the broken barline and not its cause, so that it looks like a fault.
- **It cannot be undone where it is seen.** Mending that barline leaves the cause in place, and the next measure added is broken too.

What follows for the commands and for what they store:

- **A command acts once, on what is selected.** "Every barline" can mean each barline there is, or each there will ever be. A command means the first.
- **Select All selects everything, and a command changes all of it**, the final barline with the rest. Nothing selected is left out on the user's behalf, since an exception is one more thing to discover. To keep the final barline as it is, the user takes it out of the selection, or sets it again afterwards.
- **What is to hold throughout is said of what it is true of**: the breaks of a musician, an instrument or a stave, a layout's sections, and the types that run through every stave, which the barline palette shows as pressed. Each can be found, read and changed, and a measure added later follows it.
- **What is stored is what the user did, at the place where it was done.** Each stave and each two neighbouring staves have an entry of their own, so there is one place to look for what the user has changed, and one place to change it back.
- **An entry can be found where it was made.** A hidden segment glows when it is selected, and the context menu offers Show there; it offers Remove Override wherever the user has joined or broken two staves, even where the entry has no effect at present.
- **A global change is not hidden.** A bracket or a distance given to the whole layout is seen in every system, so a system added later has what the others show ([ADR-0061](0061-Local-and-Global-Changes-in-the-User-Interface.md)).

An entry for two staves is without effect while their types differ, or while a stave shown between them keeps them apart. It is kept, and holds again when they can be joined: it is the user's own choice for those two staves at that barline, and is never applied anywhere else.

The price is a step now and then: the final barline set again after a change to everything, or a change given again to measures added later. In both cases the page shows the user what is left to do.

**The user's brackets and braces are the exception.** An entry about instruments that are gone is kept with nothing on the page to show it, and its mark stands again when they, or others like them, are put back. Two violins are joined by a brace, one is deleted, and with another violin in its place the brace is there again. What comes back is what the user made for those instruments, and it is seen, and can be removed, where it stands.

## Gestures on the Score Page

What the user does to barlines, to brackets and braces, and to instruments on the score page, and in the editors, which follow it. Where a gesture could change one system or all of them, it changes the one, and with Option held on macOS, or Ctrl on Windows and Linux, all of them ([ADR-0061](0061-Local-and-Global-Changes-in-the-User-Interface.md)).

**A barline is made of segments**: one across each stave a system shows, and one between each two staves that stand together in it, whether drawn or not: the parts that [the layout's barlines](#the-layouts-barlines) have entries for. A click on a segment, or where one would fall, selects it; Shift-click selects the rectangle from the first selected to it, across barlines and staves; Cmd-click, Ctrl-click on Windows and Linux, adds or removes one. A rectangle holds the same staves and pairs at every barline, whatever a system suppresses. A click elsewhere clears the selection. There is one selection: selecting segments clears a selection of instruments, and the other way round.

**What is selected glows**, rather than being inverted: each barline's run of neighbouring selected segments as one strip with rounded corners about the barline, in the colour and on the curve [ADR-0042](0042-UI-Specification-Format.md) gives whatever pulses (§*The breath: one curve for whatever pulses*, §*Theme-Independent Styling*), drawn over the music and moving nothing. A segment broken or hidden glows where it would fall.

**A context click on the selection opens its commands**: a right-click, a two-finger click, or Ctrl-click on macOS, none of which selects. On a segment that is not selected, it selects that segment alone first, as a click would; elsewhere it opens nothing. The menu offers only the commands that change something at a selected segment, since a context menu shows what applies to what was clicked; each writes the layout's entries of [Barlines as Data](#barlines-as-data):

| Command | Applies to | What it does |
| --- | --- | --- |
| Join Between Staves | segments between staves | `{:barline :join}` at that barline for that pair |
| Break Between Staves | segments between staves | `{:barline :break}` at that barline for that pair |
| Remove Override | segments between staves | removes that barline's own join or break, so that the barline does what the rest says ([invariant 6](#invariants-and-property-tests)) |
| Hide | any segment | `{:hidden true}`, the space given up |
| Hide, Retaining Space | any segment | `{:hidden true, :retain-space true}`, the space kept |
| Show | any segment | removes the segment's hiding |
| Invert | any segment | what is drawn is hidden and what is not drawn is drawn, two staves the barline does not join joined, except where they can never be joined, which it leaves as they are, by the least change that does it, so that inverting twice draws again what was drawn at first; a hidden part that kept its space comes back without it |
| Barline Type | segments across staves | the type, chosen from the types' icons, as a drop gives it |

- **A command changes exactly what is selected** ([No Hidden State](#no-hidden-state)): every selected segment it applies to, a final barline's among them, and no other. Where whole barlines are selected, a command gives each stave and each two neighbouring staves it applies to an entry of their own at each of those barlines, and stores nothing for the barline as a whole, so that any of them can be changed back by itself. A measure or a stave added later has no entry: the barlines there are drawn, joined and broken as the rule says ([What Decides](#what-decides)).
- **Breaking and hiding are both offered between two staves.** Breaking settles whether the barline joins them, and joining or removing the override undoes it; hiding settles whether the stroke is seen, and showing undoes it, the joins as they were. With hiding's default, a hidden stretch between two staves is drawn and spaced as a broken one; hiding a whole barline, and showing it again with its joins intact, is what needs both.
- **Break Between Staves and then Invert give *Mensurstriche*** over the passage selected, and inverting again gives barlines through the staves alone, so neither needs a command of its own.
- **"Between Staves"** keeps a bare "Break" on a barline from reading as a system break.
- **Whether the menu bar offers these commands too**, and their shortcuts, are an open item ([B13](#open-items)).

**A barline's type is also given by a drop**: dropped on a barline, a type goes to every segment of it where none of its segments, or all of them, are selected, and to the selected segments alone where some are, so that one measure can close with different barlines on different staves; a selection of segments between staves alone counts as none, a gap having no type of its own. A type that goes to every segment is the piece's for that barline, and clears the staves', the instruments' and the families' own types there, so that the barline ends as asked; one that goes to the selected segments alone is each of their staves' own. Dropped on a barline that has selected segments, the type goes to every barline that has them, each in the same way; dropped on one that has none, to that barline alone.

**The barline palette** holds the seventeen types' icons in two rows: thin, double, thick, double thick, dashed, double dashed, dotted, tick and short, and under them start repeat, end repeat, double repeat, winged start repeat, winged end repeat, winged double repeat, reverse final and final. The double repeat's icon shows the form its setting gives ([ADR-0055 §Barlines](0055-Horizontal-Spacing.md#barlines)), so that the palette shows what a drop draws. Dropped on a barline, an icon gives it its type, as above; and each is a button with two states, pressed where the piece runs its type through every stave (`:barline-joins-by-type`, [Barlines as Data](#barlines-as-data)), the final barline's alone by default, but the tick's and the short barline's, which have no pressed state, since neither is ever drawn between staves. It is a button for each type on a field, as the instrument palette's names are, with no title, and looks so wherever it appears: on the workbench, in Ooloi's editors and on the score page. The palette on the workbench is the template for the barline controls of Ooloi's editors.

**A bracket or a brace is changed where it stands**, at the start of a system, whether the rule has put it there or the user. Its palette holds the four kinds, bracket, brace, bar and sub-bracket, with no pressed state.

| Gesture | What it does |
| --- | --- |
| An icon dropped on a stave | the mark stands over that stave, outside whatever is there already; dropped between two staves, over both |
| Either end dragged up or down | it covers the staves from its other end to the nearest one |
| Dragged sideways past another that it overlaps | the two change places, closer to the staves or further out |
| A context click | offers the three other kinds in its place, over the same staves, and Remove; where there are several systems, the same for all of them under In Every System |
| A click | selects it |
| Delete, or a drag off the staves | removes it |

- **While it is dragged, it is drawn as it will be**, every step worked out from what stood before, and what is drawn when the button is released is what is kept. A drag called off leaves nothing behind.
- **A popup beside the pointer says what will happen** before the button is released: that the mark will be removed, and, where there are several systems, whether the change is for this one or for every one. The key can be pressed and let go of as long as the drag lasts.
- **A selected mark glows as a strip about itself**, as wide to either side as a barline's glow. There is one selection for brackets and braces, barlines, instruments and the strokes between systems.

What each gesture leaves in the layout's list is under [What a Gesture Changes](#what-a-gesture-changes).

**An instrument on the score page** follows [ADR-0053](0053-Piece-Window-and-Piece-Preferences.md) §4's grammar of drags, drops and deletions. An instrument dragged in from the Instrument Library shows a line in every system at the boundary between instruments where it would land, and dropped there it is a new musician in that place. An instrument's name is the handle for the instrument: a click selects it, glowing as the segments do, Shift-click and Cmd-click extending; dragged, its line shows where it would go, and it moves there; dragged off the score, deleted with Delete, or deleted from its menu, a context click on its name, it is deleted, guarded as ADR-0053 guards a deletion. The brackets, braces and barlines then follow the instruments as they stand.

## Invariants and Property Tests

1. **No spring moves.** Removing every name, bracket and brace leaves every column, ratio and break of Stages 1 to 4 unchanged.
2. **The form is a function of the span.** Two braces of one span under the same settings have the same form, in any system and any layout; a span at a band's end takes the next form.
3. **A brace is never wider than its maximum**, the flat brace than its own, and a brace narrower than it is drawn proportionally. A brace elongated algorithmically is exactly the maximum width, its tips and cusp exactly as at the size where it reaches it, and its outline gains no corner.
4. **A bracket's hooks keep their clearance** from the ink of the outer staves' clefs, key and time signatures, measured on their bottom and top profiles.
5. **Every form is there whatever the music font**: its own or Bravura's, the flat brace always the Flat brace font's.
6. **An override decides.** Between the two staves it names, a barline joins or breaks as the override says, whatever the musicians, the instruments, the staves, the sections and the types that run through say, except where invariants 20 and 24 break it. With the override removed, it does what they say.
7. **The left margin and the barlines are independent.** Changing a bracket, a brace or a name changes no join, and changing a join changes no bracket, brace or name. Which families are sections is the one thing that decides both.
8. **Hiding that keeps its space moves nothing.** Hiding any part of a barline, or all of it, with its space kept, leaves every column, ratio and break unchanged.
9. **The order is the one stated.** Of two brackets or braces that overlap, the later stands outside the earlier, in every system but one where the user has changed their order.
10. **What the user has changed decides the mark it is about.** With the entry removed, what the instruments and the layout's sections say stands there again.
11. **A user's mark follows its instruments.** Deleting or hiding an instrument, or cloning the piece, takes nothing out of an entry, and renaming an instrument, to a name and number no other has, changes nothing that stands.
12. **Nested brackets and braces never collide.** As Ooloi places them, at no height is the ink of one nearer than the distance set for the two to the ink of the one inside it, in any font and at any depth. A sub-bracket's hooks run on to the opening line are the exception, and cross what is inside it.
13. **A mark stands where its placement says.** In straight columns, the marks of one level and one kind are moved alike, one of them standing exactly the distance set for the two from what is inside it, or all of them at their own distance from the opening line; as near as ink allows, each stands exactly the distance set for the two from what is inside it, or at its own distance from the opening line.
14. **Brackets that end on the same stave end at the same height**, at whatever level they stand.
15. **A bar's and a sub-bracket's ends lie on their outer lines**, at whatever level they stand, and a sub-bracket's hooks keep their length as it moves, unless they run on to the opening line.
16. **The rule treats every kind alike.** Renaming the kinds, in the instruments, the sections and the user's changes alike, renames what stands and changes nothing else.
17. **The setting Brackets and braces over one stave adds, and changes nothing else.** On, it adds the marks that have one stave to stand over; every other stands as it does without it.
18. **Breaks only add.** A break stated by a musician, an instrument or a stave never joins two staves, and removing one never breaks two.
19. **The most specific type decides.** A stave's type at a barline is its own where it gives one, else its instrument's, else its family's, else the piece's, and thin where none does.
20. **Staves of differing types are broken.** Two neighbouring staves whose types differ at a barline are never joined there, whatever the user's entries and the types forced to join say.
21. **A barline ends at one x.** Every stroke of a barline has its right edge on the barline's, and the barline is as wide as its widest stroke.
22. **Hiding joins and breaks nothing.** Hiding or showing any part of a barline changes no join and no type.
23. **A split barline follows its barline.** Where a system break splits a barline that starts a section, both its parts have the barline's joins, types and hidden parts.
24. **Tick and short barlines are never joined.** Two neighbouring staves whose barline is a tick barline on both or a short barline on both are never joined there, whatever the user's entries and the types forced to join say.
25. **A command changes what is selected, and nothing else.** Every selected segment a command applies to ends as the command says, except that two staves invariants 20 and 24 break stay broken; the entries and the types of every other segment are as they were, and a measure added later has no entry.

The reference model's allocation cases hold the bracket's and the brace's values for every font it computes: the bracket over staves with clefs and the brace over spans across every band, at two gaps, two sets of bands and three maximum widths; the same braces elongated algorithmically at two maximum widths; the flat brace from another font and at its own maximum; the small brace scaled across, upwards, and both ways, alike and apart; every brace extended past its staves and short of them; and brackets, braces, bars and sub-brackets nested up to four deep over one to ten staves, in straight columns and as near as the ink allows, the larger innermost and outermost. Its rule cases hold generated layouts of every kind of mark, the workbench's arrangements as published scores show them, and both again with sections of one stave bracketed ([ADR-0057](0057-Reference-Model-of-the-Spacing-Pipeline.md)). The barlines' rule cases hold each situation of the four steps and of the types, generated layouts, the arrangements and the orchestral example, with their hidden parts, and tick and short barlines broken whatever is stated, with generated layouts over all seventeen types; and the spacing's cases hold barlines of several types and barlines hidden, giving up their space or keeping it, a split repeat among them, every type added to the ten closing a measure and starting a section, at a break and with a key change there, and the dashes, ticks, short barlines and wings Stage 5 places, the wings at full size and reduced.

## Alternatives Considered

- **The form by the number of staves.** The span is what the eye judges: a grand staff whose staves stand far apart needs a longer, flatter brace than one whose staves stand close.
- **Width and aspect as settings of their own.** Two controls that both changed the brace's width, one through the form and one through its proportions, could not be read apart. The bands decide the form and a single maximum bounds the width. The small brace alone has scales of its own, Small brace scale X and Small brace scale Y, one across and one upwards, so that no two of its controls change its width: a maximum can only narrow a brace, and the brace over one stave is the one that needs to be made heavier than its font draws it.
- **Bravura's brace as the unit of width.** A brace's width measured against one font's brace makes that font a constant in every other font's layout; the maximum width is in stave spaces, the same for every font.
- **A straight piece inserted in each arm.** At its most upright point an arm still leans, by up to about eight degrees in the bundled fonts, so the joins show as kinks. Only some flat braces have truly vertical stretches.
- **A stretch weighted everywhere by how upright the arm is.** Where an arm passes near vertical more than once the stretch has several humps, and the edges gain waves.
- **The peak at the arm's most upright point, or always at its middle.** The first bends an arm sharply where the stretch falls away beside a tip; the second, in some flat braces, bends it more sharply than the font does. No single placement suits every form, so it is found for each arm.
- **The flat brace exempt from the maximum.** At its own proportions Bravura's flat brace is 3.16 to 5.52 stave spaces wide over six to ten staves; the flat braces of Hofmeister's engraving of Mahler's Second Symphony are 2.2 wide at 57 tall.
- **Barlines broken wherever a bracket or a brace ends.** One bracket can cover a choir whose barlines break between its voices, and one double barline can run through several groups. A single rule for both could express neither.
- **An instrument's section stated beside its family.** Every woodwind, brass and string instrument would say the same thing twice, and one the user adds to the library would have no bracket until it was said again. What the family cannot tell, a soloist from the section, is one change on the layout.
- **The score's organisation detected from its instruments.** An orchestral score can be told by its sections and their order, but a wind band, a brass band and a big band are organised in sections too, each in its own way, so every kind of ensemble would need a definition of its own. A layout that says it needs none.
- **The score's organisation held by the piece.** It is the score that is organised, and one piece can have layouts organised differently.
- **A pair's name stated on its upper stave**, the lower having none. The upper stave would then have no place for a name of its own, "S1" or "R.H.", and naming the lower would move the pair's name.
- **The hands told from a brace over two staves.** A brace also joins a divided string section and a choir on a great stave, and a divided viola left alone would be called "R.H.".
- **Brackets and braces stated on the staves.** Which staves belong together is said by the instrument that holds them; a stave speaks for itself alone.
- **A section's bracket or brace stated on its instruments.** A score with long braces would need every instrument of every section changed.
- **The order worked out from the size.** It would be right for every score but one whose larger brace stands outside.
- **The user's changes kept by the staves they cover.** That says where a mark stood when it was changed, and not what was meant. With the strings' bracket removed, a double bass added below would bring it back; made a brace, it would stay over the old strings, with a new bracket beside it over them all.
- **The instruments of a mark named by their ids.** A copy has new ids, and so has an instrument put in another's place, so neither would be under the mark.
- **Which brackets and braces stand, decided in each system's view alone.** A bracket removed would have to be removed in every system, and again in each system a later casting off adds.
- **A barline's type held as a time signature is.** A time signature holds until the next change; a barline's type is that barline's alone.
- **The marks that end a movement held as a time signature is.** What holds until the next change is stored only where it differs from what is in force, so the second of two marks that say nothing more would be lost.
- **Each movement's number stored.** A movement marked between two others would change every number after it, and a final barline would need an entry that could disagree with it.
- **A setting for each type that can run through.** Naming the types in one set says the same, and a type added later needs no setting of its own.
- **Overrides of barlines held by the piece.** Neighbours in one layout need not be neighbours in another, so an override for a pair of staves has a meaning only in the layout where they stand together.
- **An entry for every barline.** One entry would stand for all of them, and for measures not yet written, so that a measure added to the piece would be joined, broken or hidden as nobody had asked, with nothing on the page to say why. It would also cut or hide the final barline with the rest. What holds throughout is stated where it can be seen: by the musicians, the instruments and the staves, by the layout's sections, and by the types that run through every stave.
- **An entry for a whole barline.** A join, a break or a hiding stored for the barline as a whole would hold for staves added later, which nobody had selected. No two staves could be given back to the rule by themselves: with their own entry removed, they would go on doing what the whole barline's says. And a part hidden with the whole could be shown only by an entry saying that it is not hidden.
- **Breaking at every stave as a third state of a type.** A type either runs through every stave or follows the rest. Breaking at every stave is what the user's entries, the breaks of a musician, an instrument or a stave, and the score page's gestures already do, at whatever level is wanted.
- **The breaks as a map of what is said before and after.** A break is the only thing a musician, an instrument or a stave can say about where barlines run, so two booleans say all of it.
- **A narrower barline centred on a wider one, or placed by a setting.** Strokes ending at different places read as ragged; with their right edges together, a barline ends at one x through its stack.
- **Hiding that always keeps its space.** A barline hidden through a passage would leave holes in the music where nothing is drawn. Most hiding wants the space gone, and *Mensurstriche* keep room only for the strokes still drawn.

## Consequences

### Positive

- A brace follows the actual height it covers, so the same staves take the same brace on every system and in every layout, and a brace's form changes only when its span does.
- Every font draws every brace form.
- A bracket's ends clear the clefs and signatures beside them by measured ink, whatever the font.
- Any barline can be joined, broken or hidden anywhere without changing an instrument.

### Negative

- A font that lacks a form other than the flat brace draws Bravura's in its place, a brace whose style may differ from the font's own.
- A form whose arm thickens and thins gradually along its whole length loses that taper when elongated algorithmically, its heavy middle growing long; elongating such a form by stretching keeps it, and by default every form but the flat brace is elongated by stretching.
- The joins of barlines are an input to Stage 2, so a change to them, by an instrument, a barline's type or an override, can change widths, not only drawing; so can hiding a part that gives up its space.
- A barline is as wide as its widest stroke, so a double barline given to one stave widens that barline for every stave of the stack.
- An override holds in its own layout alone: a barline broken between a piano's two staves in the score is broken in the piano's part only where it is overridden there too.
- A stave added to a score where a barline has been broken or hidden from top to bottom has its barline there as the rule says, drawn, and joined to its neighbours or broken from them, until the user breaks or hides it there too.
- A solo violin directly above the strings stands under their bracket until the user changes it.
- The room for the names is not recomputed when a name changes, so a name made longer can be broken over lines until the user sets the room again.
- A mark described widely takes in what is added later: a sub-bracket over all the oboes stands over an English horn put beside them, and over two oboes of a stage band.
- Where Brackets and braces over one stave is on, a single stave of orchestral violins has the violins' brace as well as the strings' bracket, since nothing tells it from one whose neighbours have been deleted.
- Barlines are named by the measures they close, and a bracket's change in one system by the measure that system begins with, so an edit that inserts or deletes measures has to move the piece's types and the layouts' entries after it, as it has to move the layouts' locks.

## Open Items

| Item | Question | Settled by |
| --- | --- | --- |
| B1: Nesting | The value of the minimum distance between a bracket or brace and the one it stands outside | Design, on the workbench, then engraved scores |
| B2: Names | Whether full names return where a new movement starts | Settled: they do. A system that begins right after a barline that ends a movement is a first system ([Names](#names)) |
| B3: Types of barline | Whether the thick and the double thick barline run through every stave by default; what the two parts of a repeat follow where a system break splits it, and whether an override or a hidden part at its barline reaches both | Settled, on the workbench: the final barline alone runs through by default ([Barlines Joined and Broken](#barlines-joined-and-broken)); both parts of a split repeat follow its barline ([A Barline's Type](#a-barlines-type)) |
| B4: The library's data | What the bundled percussion says of its barlines, since it varies from score to score | Settled: nothing. The percussion states no breaks of its own, and is joined or broken as the rule says; percussion laid out by player is the musician's breaks ([Barlines Joined and Broken](#barlines-joined-and-broken), [ADR-0045](0045-Instrument-Library.md)) |
| B5: Score and part | Which brackets and braces a part shows, a part listing one musician. Settled for names: every name but the instrument's own ([Names](#names)) | Design |
| B6: The left margin's width | Whether the names, brackets and braces set a system's inset, or the inset is the page's and they must fit within it | Settled: the layout sets it, and they fit within it ([Names](#names), [ADR-0037 §Variable System Widths](0037-Measure-Distribution-Optimization.md#variable-system-widths)) |
| B7: Braces over staves of different sizes | The scale of a brace whose staves are not all of one size | Design, on the workbench |
| B8: A brace editor | A brace editor in Ooloi, an alternative to the fonts' forms for those who want full control of a brace's shape; it might also design brackets | Design |
| B9: The barline fields' names | What the fields of [Barlines as Data](#barlines-as-data) are called, and their keys | Settled: [Barlines as Data](#barlines-as-data) |
| B10: Adjustments in one system | How the user's adjustment to a bracket, a brace or a name as drawn in one system follows when its measures move to another; the same question for everything a system view draws. Settled for the text of a name or a number: it goes when casting off gives the system another first measure ([Names](#names)). Whether it comes back if a system later begins with that measure again is open, since formatting never writes layout data ([ADR-0037](0037-Measure-Distribution-Optimization.md#layout-is-a-function-of-the-piece)) | Design, with [ADR-0028](0028-Hierarchical-Rendering-Pipeline.md) |
| B11: Hidden stave lines and cutaway | A stave's lines can be hidden in any measure. A whole layout can be cut away, and so can an instrument, a stave or a measure on its own, as for an ossia or a cue. What a cutaway stave leaves out, what its barlines do there, and which statement decides where they differ | Design |
| B12: Suppressed staves | A stave can be marked for suppression in every system where it is silent throughout, and the other staves close up. An instrument's staves can be suppressed one by one, so that a piano's left hand can stand alone ([Names](#names)). An ossia is marked so, and cut away in its silent measures where it is shown. What may carry the mark; whether the first system shows every stave; and how the widths of a system's start and end follow the staves it shows | Design, with [ADR-0058](0058-Variants-at-a-Break.md#open-items) V6 |
| B13: The score page's commands in the menu bar | Whether the menu bar offers the commands of the score page's context menus ([Gestures on the Score Page](#gestures-on-the-score-page)), from the same command descriptors, dimmed there where they do not apply; and which shortcuts they have, once the score page has a keyboard map | Design, with [ADR-0042](0042-UI-Specification-Format.md#command-descriptors-menu-specialisation) |
| B14: The mark that ends a movement | The name of the piece's field for the marks, the wording of the commands that set and remove one, and what the user can say about a movement in its entry, such as a title ([The End of a Movement](#the-end-of-a-movement)) | Design |

## References

### Related ADRs

- [ADR-0028: Hierarchical Rendering Pipeline](0028-Hierarchical-Rendering-Pipeline.md): Stage 5, which draws the left margin
- [ADR-0037: Measure Distribution Optimization](0037-Measure-Distribution-Optimization.md): the page's places and their insets, which the left margin follows; the user data a layout holds and formatting only reads
- [ADR-0045: Instrument Library](0045-Instrument-Library.md): where an instrument's names, family and staves are defined
- [ADR-0047: Font Management](0047-Font-Management.md): how a glyph is found by its name, alternates included
- [ADR-0053: The Piece Window and Piece Preferences](0053-Piece-Window-and-Piece-Preferences.md): layouts, scores and parts, and the settings' classes
- [ADR-0054: Automatic Semantic Naming and Numbering of Musicians and Instruments](0054-Automatic-Semantic-Naming-and-Numbering-of-Musicians-and-Instruments.md): the composed name
- [ADR-0055: Horizontal Spacing](0055-Horizontal-Spacing.md): the space around a barline, which the joins bound
- [ADR-0056: Glyph Geometry from Outlines](0056-Glyph-Geometry-from-Outlines.md): the bottom and top profiles the bracket's clearance is measured on, the left and right profiles by which nested brackets and braces are placed, and the scaling of profiles on reduced staves
- [ADR-0057: Reference Model of the Spacing Pipeline](0057-Reference-Model-of-the-Spacing-Pipeline.md): the reference model, which computes brackets and braces
- [ADR-0058: Variants at a Break](0058-Variants-at-a-Break.md): the preamble beside which brackets and braces stand

### External References

- SMuFL, [Staff brackets and dividers](https://w3c.github.io/smufl/latest/tables/staff-brackets-and-dividers.html): `brace`, its four recommended alternates, `bracketTop` and `bracketBottom`, and the implementation notes on scaling a brace and drawing a bracket of variable height
