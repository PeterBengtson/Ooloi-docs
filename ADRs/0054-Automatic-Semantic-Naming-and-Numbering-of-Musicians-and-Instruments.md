# ADR-0054: Automatic Semantic Naming and Numbering of Musicians and Instruments

## Status

Implemented

## Table of Contents

- [Context](#context)
- [Decision](#decision)
  - [1. Numbering is automatic, and it stays out of the way](#1-numbering-is-automatic-and-it-stays-out-of-the-way)
  - [2. Two dimensions: the instrument axis and the musician axis](#2-two-dimensions-the-instrument-axis-and-the-musician-axis)
  - [3. When a number appears, and when it goes: the crossings and the freeze](#3-when-a-number-appears-and-when-it-goes-the-crossings-and-the-freeze)
  - [4. Discontinuities never block: fill the gap and say so](#4-discontinuities-never-block-fill-the-gap-and-say-so)
  - [5. Numbers are model state; the displayed name is composed](#5-numbers-are-model-state-the-displayed-name-is-composed)
  - [6. Numerals: three piece settings](#6-numerals-three-piece-settings)
  - [7. The doubling annotation](#7-the-doubling-annotation)
  - [8. Where it plugs in: the helper and the gestures](#8-where-it-plugs-in-the-helper-and-the-gestures)
- [Sequence Diagrams](#sequence-diagrams)
  - [Dropping a second flute: numbering rides the gesture](#dropping-a-second-flute-numbering-rides-the-gesture)
- [Rationale](#rationale)
- [Consequences](#consequences)
- [Related Decisions](#related-decisions)

## Context

Orchestral parts are numbered. There are two flutes and they are Flute 1 and Flute 2; there are eight horns and they run I to VIII. A player often plays more than one instrument — a *doubling* — and the doublings are numbered too, on a count of their own: a piece with a dedicated piccolo player and three flutes, the first of whom also plays piccolo, has **two** piccolos in it, and they are Piccolo 1 (the dedicated player) and Piccolo 2 (the first flautist's doubling). The number a player carries on one instrument does not predict the number they carry on another: the first flautist is Flute 1 and Piccolo 2 at once. This is not an edge case or an inconsistency to be tidied away — it is how scores have been numbered for as long as players have doubled, and it encodes real information about who plays what.

Setting this up by hand is tedious, and in the conventional workflow it is worse than tedious: numbering an instrument, renumbering a section when a player is added, keeping the doubling counts straight — these are spread across dialogs, property panels, and modes, and the burden of keeping them consistent falls on the user. It is exactly the kind of clerical bookkeeping that the Piece Window ([ADR-0053](0053-Piece-Window-and-Piece-Preferences.md)) is built to abolish: assembling a piece is dragging visible things onto visible places and seeing the result at once, not working through nested dialogs to tell the program what it could have worked out itself.

The Musician and Instrument models already carry the two fields this needs — a `:number` (a nilable positive integer) and a `:short-name` — on both records. What has been missing is the behaviour that fills `:number` in: nothing writes it yet. This ADR specifies that behaviour. It is deliberately *not* part of [ADR-0053](0053-Piece-Window-and-Piece-Preferences.md): that ADR describes the window, which "introduces no semantic state of its own" and "decides nothing about the piece," whereas numbering *does* decide something about the piece — it computes and writes each entity's number. Numbering is a semantic behaviour that the window's gestures *trigger*, and it belongs in its own decision.

## Decision

### 1. Numbering is automatic, and it stays out of the way

As the user assembles a piece — dragging an instrument from the Instrument Library, cloning a musician, dropping a doubling into a player, deleting an instrument or the player holding it, reordering another — Ooloi numbers the musicians and instruments for them. Most of those gestures are drag-and-drop; a deletion is a keypress, and it numbers too, since removing one of a pair leaves a survivor that must lose its number (§3). The user writes no numbers, opens no numbering dialog, and enters no mode. The numbers simply appear, correct, as a consequence of the structural gesture the user already made, and the user goes on thinking about the music.

This is a frontend behaviour, not a backend one. **The API never renumbers anything of its own accord.** The polymorphic operations set and read `:number` when asked and do nothing more; a script, a plugin, or a collaborator writing through the API directly changes no numbers as a side effect. Numbering is what the Piece Window's *gestures* do — the frontend, having composed the structural edit a drop entails, also composes the `set-number` calls that edit's numbering entails, and submits them together. Everything downstream — the Piece Window's own panes, the engraved score, extracted parts — reads the numbers the gesture wrote; nothing recomputes them behind the user's back.

The governing principle is [ADR-0053 §2](0053-Piece-Window-and-Piece-Preferences.md)'s: direct manipulation, no modes, and no dialog raised "to gather routine input." Numbering is the same idea carried one step further — not merely *edited* without a dialog but *computed* without one, so that the correct numbers are a property of the drop rather than a task the drop leaves behind. It is domain knowledge doing the user's clerical work: musical all the way down, and quiet.

### 2. Two dimensions: the instrument axis and the musician axis

Numbering runs on two independent axes.

**The instrument axis is piece-wide, by name.** Every instrument that shares a `:name` is counted together across the whole piece, wherever it sits — a player's main instrument and another player's doubling of the same instrument are the same kind and share one count. Three flutes anywhere in the piece are Flute 1, 2, 3; the two piccolos of the introductory example — one a main instrument, one a doubling — are Piccolo 1 and Piccolo 2. The count is by the exact `:name`, and since an instrument's transposition lives *in* its name (the bundled library stores `"Horn in F"`, `"Horn in E♭"`, and so on as distinct names, [ADR-0045](0045-Instrument-Library.md)), a Horn in F and a Horn in D are different kinds and are never numbered together — which is the correct notational behaviour, obtained for free.

**The musician axis mirrors the main instrument.** A musician's displayed number is the number of its **main instrument** — the first (top) instrument in its `:instruments` vector, the one the following instruments are doublings of. It is not an independent count of same-named players. The dedicated piccolo player of the example is the *only* player whose main instrument is a piccolo, yet it is numbered Piccolo 1 — because there are two piccolo *instruments* in the piece and its main instrument is the first of them. So the musician follows its main instrument, and the two axes need not agree: the first flautist is the musician **Flute 1** (its main instrument is Flute 1) whose doubling is **Piccolo 2** (the second piccolo in the piece). The numbers in one dimension do not map onto the other, and the model does not force them to.

**The musician takes its identity from its main.** Not its number alone: a musician's `:name` and `:short-name` are its main instrument's too — seeded when the musician is created, and re-derived when a structural gesture installs a different main. They are ordinary stored fields on the Musician, not a view onto the instrument; the automation fills them in as a convenience, and the user may edit them afterwards. This is a help, not an equivalence, and the distinction matters: a player holding four clarinets of different sizes may be called `Multi-Clarinet Guy` — a name no main instrument would ever produce — and nothing in Ooloi overwrites it. The field's *content* is entirely unconstrained: it may describe the desk (`Reed 2`), or simply be the performer — `Erik`, `Michelle` — with nothing in it relating to an instrument at all. What it may not be is empty; clearing it asks for the derivation back (§3). Ooloi seeds it from the main because that is the useful default, not because the two are bound.

```
> Multi-Clarinet Guy
  - Clarinet in E♭
  - Clarinet in B♭
  - Clarinet in A
  - Basset horn
```

§3 states exactly when the automation writes these fields and when it leaves them alone.

In the diagrams that follow, `>` marks a musician — its header line — and `-` an instrument within it. Each entity carries the number the automation assigns; how that number is composed into the visible label — Arabic or Roman, before or after the name — is the presentation concern of §6, so by default `Flute 1` is shown on screen as `1. Flute`. A dedicated piccolo player, with two flutes the first of which also plays piccolo, stands as:

```
> Piccolo 1
  - Piccolo 1
> Flute 1 (also Picc. 2)
  - Flute 1
  - Piccolo 2
> Flute 2
  - Flute 2
```

The piece holds two piccolos — one a main instrument, one a doubling — so they are Piccolo 1 and Piccolo 2. The first flautist is Flute 1 on its own axis while doubling Picc. 2 on the other, because the dedicated player already holds Piccolo 1: the two counts are independent, and neither predicts the other.

A kind that appears only once takes no number: a lone flute is "Flute", a single cor anglais is "Cor anglais", each with `:number` nil. Numbering is what distinguishes members of a set of like instruments; with only one, there is nothing to distinguish.

### 3. When a number appears, and when it goes: the crossings and the freeze

The whole of numbering is governed by one invariant and two crossings.

**The invariant: a number, once set, is never silently changed.** Automatic numbering only ever writes a number onto something that had none — it assigns to `nil`. It never rewrites an existing non-nil number to a different value, whether that number was placed by the automation or by the user's own hand. There is no lock and no record of who set a number; the protection is simply that the automation writes to `nil` and nowhere else. This is what lets the user override any number and trust it to stand.

**The first crossing — one becomes two — is the only time an existing object is numbered.** Adding a second instrument of a name where exactly one existed, unnumbered, numbers *both*, in the order they stand in the piece: the upper one takes 1 and the lower one 2. Before, there was one of a kind and nothing to distinguish; after, there are two, and both must be told apart. This is a first assignment to each (each was `nil`), not a rewrite, so the invariant holds. Every later addition to an already-numbered kind touches nothing existing — the newcomer alone takes a number (§4).

A lone flute carries no number:

```
> Flute
  - Flute
```

Drag in a second, and the crossing numbers both — the one already there takes 1, the newcomer 2:

```
> Flute 1
  - Flute 1
> Flute 2
  - Flute 2
```

**The second crossing — two becomes one — is the only time a number is removed.** Removing an instrument so that exactly one of its name remains clears that survivor's number back to `nil`: the lone survivor of a section reverts to the bare name. This is the mirror of the first crossing, and it is the sole exception to the invariant — the one case in which the automation changes an existing number, and it changes it only to `nil`. Removing an instrument that leaves *two or more* of its name renumbers nothing: the remaining numbers stand exactly as they were, holes and all.

#### Deleting an instrument, or deleting the player holding it: both cross

**The crossing turns on the kind's count, not on which gesture emptied it.** An instrument leaves the piece when the user deletes the instrument itself, and equally when the user deletes the *player* holding it — a musician's deletion takes its instruments with it. Both are removals, so both can carry a kind across a crossing, and both are numbering gestures: delete one of two flautists and the remaining flute reverts to the bare name exactly as it would had the flute been deleted from within its player. The rule is stated in terms of instruments because instruments are what carry numbers (§2), never to confine it to one route by which an instrument can go.

So `handle-delete!` folds the numbering pass into **both** its piece-scoped musician arm and its instrument arm. Its *layout-scoped* arm is the exception, and not an inconsistency: deleting a musician row inside a Layout drops that layout's reference only, so no instrument leaves the piece and no kind changes count.

The reverse empties a section back out. Delete one of those two flutes and a single flute remains, which loses its number and reverts to the bare name:

```
> Flute
  - Flute
```

The musician axis follows from the instrument axis by the mirror of §2: whenever a crossing sets or clears the number of an instrument that is some musician's *main* instrument, that musician's number is set or cleared to match. A doubling's number never moves its player's number — the player mirrors only its first instrument.

Because these are the only writes numbering makes, it is inherently self-limiting. It assigns to the unnumbered and clears the last survivor, and between those two events it leaves every number alone.

**The musician axis is re-derived, not frozen.** The invariant above governs the instrument axis, where a number names a part that may already hold music: deciding that Oboe III is henceforth Oboe II helps nobody, so a hole in a section stands until a user closes it. A musician's fields answer a different question — *which player is this* — and a gesture that changes the player's main changes the answer. So when a gesture installs a different instrument at the top of a musician's list — a doubling dropped above the main, a deletion that promotes a doubling, a reorder that lifts one to the top — that musician's name, short-name and number are re-derived from the new main. Drag-and-drop sets up the structure, and the naming and numbering that belong to it; that is the help it exists to give, and the user is free to adjust the result afterwards.

**The automation overwrites only what it wrote itself.** Before re-deriving, each field is compared with the *outgoing* main's: where they still agree, the value is the automation's own earlier output and is replaced; where they differ, the user has taken the field over and it is left untouched. A musician still reading `Clarinet in B♭` plainly matches its old main and follows the new one; `Multi-Clarinet Guy` matched no clarinet, so no gesture renames him. There is no lock, no flag and no record of who set what — the comparison *is* the record, just as the instrument axis's protection is simply that it writes to `nil` and nowhere else. A hand-edit therefore stands, and the automation never reaches into a name it did not create. One consequence is accepted rather than solved: because the comparison cannot tell *which* edit caused a divergence, renaming the main instrument by hand also reads as the user having taken the musician's name over, and that musician then keeps its name through every later gesture. It fails in the safe direction — the automation declines to write rather than overwriting what it should not — and the remedy is a single edit to the musician's own name.

**Emptying the field asks for the derivation back.** The comparison above governs what a *gesture* may overwrite; it says nothing about what the *user* may ask for. Committing an empty name is that request: a `:name` may never be blank, so the field reverts to the main instrument's name and the derived value is written, not merely shown. A player with no main has nothing to revert to, and there a blank is refused rather than derived. The full rule, across every entity that carries a name, is in [ADR-0052](0052-Change-Detection-and-Event-Generation.md). One consequence belongs here: the restored name again equals its main's, so the header's parenthesis returns to its *also* form (§7) — clearing the name releases the user's override on both surfaces at once.

The automation also declines to write a value that would not change. A reorder that leaves the main where it was, or a field already equal to the new main's, produces no operation at all — so a gesture's batch, and the undo step it becomes, carries only writes that alter something, and "re-derive only when the main changed" needs no rule of its own.

**A player left with no main keeps its name and loses its number.** Deleting a player's last instrument is allowed — an empty player is a legitimate transient, and the composers already create one inside every whitespace drop's own transaction — but it leaves nothing to derive an identity from. So the name and short-name stand, being the last thing written and possibly the user's own; the number is cleared, under the same comparison, because a player belonging to no kind belongs to no set, and an ordinal that distinguishes nothing is noise. This is the two→one crossing carried onto the musician axis. Dropping an instrument back in lands at index 0 and is therefore a main replacement, so the player's identity resumes from the new main: the whole exchange falls out of rules already stated.

**What the gesture creates enters unnumbered.** The freeze draws its line at the gesture's edge: it protects what existed *before* the gesture, never what the gesture itself makes. An entity a gesture creates — an instrument dropped from the library, or a cloned musician or instrument — carries no number into the pass. Where the gesture carries a **value** — a library instrument dropped into the piece — the handler strips the number as it resolves the drag, before anything is composed; it belongs there rather than in the composers because one composer serves both a library value and a source VPD, so only the handler is a place where a value is always in hand. Where the gesture works **by reference** — a clone, whose copy is made server-side and inherits the source's number — nothing local can be stripped, so the resulting projection models the copy as unnumbered and the pass's own operation overwrites the inherited value inside the same transaction. That is safe rather than lucky: a clone always leaves its kind with two or more members, so the pass always assigns the copy a number. So a cloned `Flute 1` enters the pass unnumbered and takes the next free number, rather than carrying a second `1` that the freeze could then never repair; and a library instrument a user happened to number does not smuggle that number into the piece. What existed is frozen; what is created is the pass's to number, and the invariant's "writes only to `nil`" stays literally true.

### 4. Discontinuities never block: fill the gap and say so

Freezing existing numbers means the numbering can become discontinuous — delete Flute 2 from a section of three and 1 and 3 remain, with a hole at 2. The automation neither closes such holes by renumbering (the invariant forbids it) nor stops to ask the user what to do. It acts deterministically and *tells* the user what happened, through the ordinary notification surface ([ADR-0043](0043-Frontend-Settings.md)) — never a modal, never a question that blocks the gesture.

**On an addition, the newcomer takes the smallest available number.** Not "the next number" — the smallest positive integer not currently in use for that name. Adding a flute to a section numbered 1, 3 gives the newcomer **2**, closing the hole; adding one to a section numbered 1, 4 also gives **2**, leaving the hole at 3 still open. The gesture always produces a valid, deterministic result, and existing numbers are never touched — only the newcomer fills the slot.

**A notification reports the outcome, coloured by it.** The notification is not a nag on every drop; it fires only when the numbering was non-standard, and its colour is the news:

- **A green notification** when an addition closes the last remaining hole, leaving the kind fully consecutive again — 1, 3 becomes 1, 2, 3. The numbering is whole once more, and the user is told so.
- **A warning notification** when the kind is left or made discontinuous — its numbers no longer exactly 1..n. An addition that fills one hole but leaves another (1, 4 becomes 1, 2, 4); a deletion that opens an interior hole (1, 2, 3 becomes 1, 3); or a deletion of the lowest, so the run no longer starts at 1 (1, 2, 3 becomes 2, 3).
- **Silence** when nothing is notable — a plain append onto a kind already 1..n, a deletion of the *highest* that leaves the rest exactly 1..n (1, 2, 3 becomes 1, 2), and the two-becomes-one clearing (which leaves a single unnumbered instrument, not a hole).

Green comes only from a gap-closing addition; a deletion can never produce it, because a deletion never renumbers and so can never close a hole. A kind is *consecutive* precisely when its numbered instruments are exactly 1..n (n their count); a kind with no numbers at all is trivially so, which is why first numbering a section — one becoming two — is silent rather than green. "Closed" means *fully* consecutive: an addition that closes one hole while another remains is a warning, not a green, because the kind is still discontinuous.

**A gesture can touch more than one kind** — a musician cloned with its doublings, a multi-selection deleted across kinds — and each kind speaks for itself: one notification per kind with a non-`none` signal, carrying that kind's own colour. A gesture that leaves Piccolo with a gap while making Flute whole raises two — a warning, *"Piccolo numbering has a gap."*, and a green, *"Flute numbering is complete again."* — rather than one line mixing the two, which could only be coloured by one at the other's expense, and the colour is the news. The count is bounded by the *distinct kinds* a gesture touched, never by the entities it moved: a twelve-musician delete spanning three kinds raises three notifications, not twelve, and one of twelve flutes raises a single notification. Both colours auto-dismiss; neither demands an acknowledgement.

### 5. Numbers are model state; the displayed name is composed

The `:number` a musician or instrument carries is authoritative model state, held on the record and written by `set-number`. It is emphatically **not** a display value derived on the fly in one window. Both `:number` and `:short-name` are structural slots of their (structural) records, so writing one emits `:piece-structure-changed` and appears in the structural projection ([ADR-0052 §3](0052-Change-Detection-and-Event-Generation.md)) — which is precisely why a gesture's `set-number` calls reach the Piece Window's panes at all, through the ordinary change-detection-then-refetch cycle, with nothing decorated onto the projection by hand.

Storing the number in the model, rather than deriving it for one view, is what lets *every* consumer read the same number. The Piece Window renders it in its tree; the engraved score renders it in stave labels and part titles — and the score is composed by the backend into authoritative paintlists ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)), where "engraving logic lives in one place only" and the frontend never reinterprets. Pages and systems draw the number from the model; they do not, and must not, depend on a string some editor happened to build. A number that lived only in a Piece Window derivation would be invisible to the very output the piece exists to produce.

The **displayed name** — "1. Flute", "3. Trompete in B♭" — is not stored anywhere. It is composed on demand from the integer, the entity's name, and the numeral settings (§6), by a single pure function that every surface calls: the Piece Window for its tree, the backend for its paintlists, so the two cannot diverge. This obeys the rendering litmus of [ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md): discard every composed name, recompute from the stored integers and names, and the result is identical. The model holds numbers; the surfaces render strings. A name or number the user has typed over in the left margin of the score page is layout data, and is drawn as it stands for as long as its system begins with the same measure ([ADR-0059 §Names](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#names)).

**A Layout's `:name` is the one exception, and it is a name rather than a display value.** Where the automation generates it, the composed string is what is stored, numeral included — `Part: 5. Violin`, exactly what the pane header shows. That is not a rendering decision written back into the model but the consequence of a field showing what is stored: a name whose numeral existed only on screen would leave the layout's own Name field and its header disagreeing, and that discrepancy invites the user to repair it by typing the numeral in, which takes the layout out of the automation's hands for good. A musician's or an instrument's `:number` is untouched by this: it remains an integer, and its label is composed at render as above.

**Being stored does not make it fixed. A computed name follows the values it is computed from.** A layout's name is composed from the musicians it lists — their names, their numbers — and from the numeral settings those numbers are composed under, and a change to any of them makes the stored string wrong. So each of them re-derives it: the field commits that set a musician's name or number, the instrument commit that changes what a player is named after, the gestures whose numbering pass moves a member's number, the membership changes that alter who is listed at all, and a change to any of the three numeral settings. Each re-derivation rides its own cause's transaction, so undo takes them together and a layout is never left naming something its piece no longer contains.

What limits this is §3's comparison and nothing else: the automation rewrites only a name that is still its own output — blank, or equal to what the layout's members derived under the settings in force before the change. A name the user typed matches neither and stands, exactly as `Multi-Clarinet Guy` does on the musician axis. **The comparison asks under the outgoing settings, and that is load-bearing rather than incidental:** asked under the new ones, a piece turning Roman would read every Arabic name the automation had written as one the user typed, and freeze the lot beyond the reach of any later gesture. A write whose derived name equals the one already stored is dropped, so a change no layout's name depends on costs nothing.

### 6. Numerals: three piece settings

How a number joins its name to make a displayed label is governed by three piece settings ([ADR-0016](0016-Settings.md)), declared with `defsetting` and read over the polymorphic API like any other piece setting. They control presentation only — the stored `:number` is always a plain integer. The one place a composed numeral is *stored* is a Layout's `:name` (§5), and changing one of these three re-derives every layout name that is still the automation's own, in the same transaction as the setting itself.

- **Numeral form** (`:numbering-form`) — Arabic or Roman. Default Arabic.
- **Placement** (`:numbering-placement`) — the numeral precedes or follows the name. Default precede.
- **Full stop** (`:numbering-includes-full-stop?`) — whether the numeral carries a full stop. Governs every numeral form, so `III.` is as expressible as `3.`. Default on.

**The three are independent, and each is read on its own.** The form decides which numeral is written, the full stop whether that numeral carries one, and the placement which side of the name it goes on. All eight combinations are therefore expressible, and none of them silently ignores a setting — a user who toggles the full stop sees it change whichever form and placement are in force:

| | precede | follow |
|---|---|---|
| **Arabic, full stop** | `3. Trompete in B♭` | `Trompete in B♭ 3.` |
| **Arabic, no full stop** | `3 Trompete in B♭` | `Trompete in B♭ 3` |
| **Roman, full stop** | `III. Trompete in B♭` | `Trompete in B♭ III.` |
| **Roman, no full stop** | `III Trompete in B♭` | `Trompete in B♭ III` |

The numeral wraps the **whole** name, transposition qualifier included — never the middle of it. The full stop belongs to the numeral rather than to the join, which is always a single space. With the defaults — Arabic, precede, full stop on — a third trumpet in B♭ is `3. Trompete in B♭`: the German ordinal convention those three defaults exist to produce.

The setting is named for the punctuation rather than for a numeral form, because it is not confined to one: *full stop* rather than *period* since a period, in a program about music, is a phrase structure.

**Roman numerals are written in ASCII letters** — `III`, not the precomposed Unicode numeral `Ⅲ`. The precomposed codepoints stop at Ⅻ, their coverage across text fonts is unreliable, and they defeat copy and search.

**The representable range is 1–3999.** Roman numerals have no zero and no negative, and 4000 upward requires the vinculum, which is not supported. **A number outside that range is written as its Arabic digits, whatever the form setting says** — so a musician numbered 4000 reads `4000 Flute` under the Roman form. This is not a tolerance for bad data but a property of the boundary it sits on: `:number` is an unvalidated attribute, so any value can be written through the API by a script, a plugin, or a collaborator, and composing a label is a rendering act. A renderer states what it was given; it does not fail, and it does not silently substitute something else. An exception here would cost a stave label or a paintlist ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)).

Which name the numeral wraps depends on where the label appears, and this is fixed, not a setting: the **main instrument** — the musician's header, its own row — is always shown in **full** form, from `:name`; the **doublings list** (§7) is always shown in **short** form, from `:short-name`, for compactness. So the same third trumpet reads `3. Trompete in B♭` where it is a main instrument and `3. Tr. in B♭` where it appears as another player's doubling. The numeral settings apply identically to both; only the choice of name string differs.

Counting and identity always key on `:name`, never on the composed string or the short name: `:name` groups a kind and counts it (§2), while `:short-name` and the numeral settings only decide how the resulting number is shown.

### 7. The doubling annotation

A musician that plays more than one instrument is shown, in the Piece Window, with a muted parenthetical after its name naming what it doubles on, in short-name form — a flautist who also plays piccolo reads `Flute (also Picc.)`:

```
> Flute (also Picc.)
  - Flute
  - Piccolo
```

Where the instruments are numbered, the annotation carries their numbers too — `Flute 1 (also Picc. 2)`. The list is not a stored field — it *is* the musician's instruments after the first, `(rest (:instruments musician))`, rendered in short-name form through the same composer as everything else, so the doubling numbers (`Picc. 2`, `Tr. in B♭ 3`) fall out with no special handling. It is styled like an instrument's comment — quiet, secondary to the name — and it never touches `:name`, which stays clean for the identity comparison that numbering depends on.

**When the header does not name an instrument, the parenthesis lists them all.** The word *also* presumes the header already names the player's main instrument, which holds whenever the musician's name matches it. Where the user has given the player a name of their own it does not: `Multi-Clarinet Guy` names no instrument, and a performer's own name — `Erik` — names one even less, so a list of what he *also* plays would silently omit the very instrument he leads with. So the same comparison that governs re-derivation (§3) chooses the form of the annotation — where the musician's name matches its main's, the parenthesis reads *also* and lists the doublings; where it differs, the connector is dropped and the parenthesis lists **every** instrument the player holds, main included, in the same short-name-with-number form:

```
> Flute 1 (also Picc. 2)
> Erik (Cl. in E♭, Cl. in B♭, Cl. in A, Bass. hn.)
```

A player with a single instrument and a name of their own is annotated too — `> Solo Guy (Vln.)` — because without it nothing on the collapsed row would say what they play. One comparison, two consumers: it decides what a gesture may overwrite, and it decides how the header reads.

**A part's header carries the annotation on the same terms, under the layout's own comparison.** A layout listing exactly one musician is headed by that musician, and the annotation follows the header — but only where the layout's stored name is still the automation's own (§5). A name the user typed stands alone: it says what the user wanted the part called, and appending what its player doubles on would decorate a title they chose. So the layout axis's comparison has the two consumers the musician axis's has, and for the same reason.

**A player holding nothing says so.** With no instruments there is neither a main to name nor doublings to list, so the parenthesis carries a marker instead: `Erik (playing no instrument)`. It is a statement about the player rather than about the row — a childless row is easy to overlook, and the parenthesis is already where this header says what the player holds. Like the connector, it is an ordinary interface string with its own `tr` key across every interface locale — and like the connector it is translated **without** the brackets: the string is `playing no instrument`, exactly as the connector's is `also`. The parentheses belong to the annotation's own form and are added once where it is rendered, so neither translation carries punctuation, and no locale can vary it.

The connector word is short and localised. In English it is **also** — "Flute 1 (also Piccolo 2)" — chosen over a longer phrase for compactness, and it reads naturally in every language: Italian *anche*, German *auch*, Swedish *även*, and so on. It is an ordinary interface string, a `tr` key translated across all of Ooloi's interface locales, and it is **not** confined to the four languages the instrument library ships names in ([ADR-0045](0045-Instrument-Library.md)). The connector therefore follows the *interface* language while the instrument names follow the *score* language, and the two need not agree — a Swedish interface over Italian instrument names reads `Flauto (även Ott.)`. That mixture is acceptable because the annotation is a Piece Window editing convenience; the engraved score expresses doublings in its own way (instrument-change indications in the music, the front-of-score instrumentation list), not by this header suffix.

### 8. Where it plugs in: the helper and the gestures

Numbering is a small amount of code reached from a few places. One shared helper computes it; the gestures that change instrumentation call it.

**The helper is a pure function of the projection and the gesture.** Given the piece's current structural projection and the structural edit about to be made, it returns the `set-number` operations that edit implies — integers assigned, and `nil`s cleared, across the affected instruments and their players' main-instrument mirror — together with each affected kind's own discontinuity signal: none, closed (green), or open (warning), one per kind, since §4 raises one notification per kind. **The pass is scoped to the *affected kinds*** — the `:name`s the gesture inserts or removes — and touches nothing outside that set: an instrument of an untouched kind is never read or written, whatever its number, and the mirror is set for a musician whose main instrument's number this pass changed. This scoping, not any after-the-fact diff, is what upholds the §3 freeze: a lone instrument a user numbered by hand, or an unnumbered pair a script assembled, survives a gesture on another kind untouched. It returns *only* number operations; it builds no names, because names are composed downstream by the surfaces (§5). Keeping it one function is deliberate: numbering must not be reimplemented per gesture.

**The gestures append its output to their own atomic batch.** The Piece Window already composes each structural gesture into a single `SRV/atomic` batch of operations submitted as one backend transaction ([ADR-0053 §4](0053-Piece-Window-and-Piece-Preferences.md)). The numbering `set-number` operations ride in that same batch. The handlers that add, clone, or delete instruments and musicians — `handle-il-drop!`, `handle-instruments-clone!`, `handle-musicians-clone!`, and `handle-delete!`, through the composers they already call (`il-drop-on-musicians-whitespace->atomic-ops`, `add-instruments-to-musician->atomic-ops`, `pw-instruments-drop-on-musicians-whitespace->atomic-ops`, `copy-musicians->atomic-ops`, `delete-instruments->atomic-ops`, `delete-musicians->atomic-ops`) — call the helper and fold its operations in before submitting. Gestures that change no instrumentation — reordering musicians, layout edits, stave edits — do not call it. An instruments reorder changes no counts either and so runs no numbering pass, but it can install a different main, and therefore carries the re-derivation described below.

**Renaming an instrument is a numbering gesture, though it moves nothing.** A kind is counted by its exact `:name` (§2), so a rename takes the instrument out of one kind and puts it into another and changes the count of both — two oboes become one oboe and one cor anglais, each the only member of its kind, and §3's two→one crossing clears both numbers. It is the one numbering gesture that is not a drag or a keypress but a field commit, and the pass runs for it wherever the renamed instrument sits: a main and another player's doubling of the same instrument are one kind, so a rename at any index crosses alike.

Because the numbering rides the gesture's batch, it inherits every property of that batch: one transaction, one `:piece-structure-changed` event, one undo step ([ADR-0053 §4](0053-Piece-Window-and-Piece-Preferences.md), [ADR-0052 §4](0052-Change-Detection-and-Event-Generation.md)). Undoing a drop undoes its numbering in the same step; there is no second transaction and no separate history entry. And because the numbers are written *by* the gesture and only *read* back through the refetch, the display never writes — there is no reactive path from projection to `set-number`, and so no possibility of the feedback loop a projection-driven renumbering would risk.

**Installing a new main re-derives the musician, and so does editing the one it has.** Three gestures can put a different instrument at the top of a musician's list: a doubling dropped at index 0, a deletion that promotes a doubling to main, and an instruments reorder. A fourth occasion is not a replacement at all — a commit that changes the main's own name, short-name or number, which leaves the player describing something it no longer holds. All four re-derive that musician's fields from the main as it then stands, under the self-limiting comparison of §3 — the automation replaces those fields only where they still match the outgoing main's, which a rename satisfies exactly as a replacement does, the outgoing main being the same instrument under its former name. A newly created musician needs none of this: its fields are seeded from its first instrument as it is made.

**Two occasions, kept apart.** A musician's fields are written on two distinct occasions, and the design keeps them separate. The first is the mirror: the pass changed the number of an instrument that is some musician's main, and the number alone follows. The second is a main replacement: the gesture changed *which* instrument is main, and name, short-name and number are all taken from the new one. The first is intrinsic to the numbering pass and computed with it; the second is not — an instruments reorder changes no counts and no kinds, so no numbering pass runs for it at all, and yet the musician must still be re-derived. Where both apply to the same musician, the replacement supersedes the mirror.

One ordering detail matters, and the design would be wrong without it. The re-derivation reads the new main out of the projection — where a freshly created instrument is still `nil`, since what a gesture creates enters unnumbered (§3). So before it runs, the pass's own instrument assignments are applied to a local copy of that projection, and the re-derivation reads the number the batch is about to write rather than the `nil` the projection still holds. Without that step, "the replacement supersedes the mirror" would *wipe* the player's number in precisely the case where the pass had just given its new main one. Only the instrument assignments are applied, never the mirror's own musician operations, which would corrupt the comparison by pitting a number the pass had just written against the outgoing main's. It is a local prediction of the batch, computed from the source before submission — not a read of any result.

## Sequence Diagrams

### Dropping a second flute: numbering rides the gesture

A piece holds one flute, unnumbered. The user drags a second flute from the Instrument Library onto empty space in the Musicians pane. The gesture creates the new musician *and* crosses one-into-two, so the helper returns the number operations that number both flutes, and they ride the same batch. One transaction, one event, one refetch.

```mermaid
sequenceDiagram
    participant U as User
    participant PW as Piece Window<br/>(*piece-state)
    participant NH as Numbering helper
    participant SRV as SRV / gRPC
    participant BE as Backend<br/>(STM)
    participant ER as Event Router

    U->>PW: drag second Flute → Musicians pane
    Note over PW: compose the structural ops<br/>(add-musician, add-instrument, individuate)
    PW->>NH: (projection, gesture)
    Note over NH: one→two crossing —<br/>existing Flute → 1, new Flute → 2<br/>(and each player's mirror)
    NH-->>PW: set-number ops + signal none
    Note over PW: append set-number ops<br/>to the same batch
    PW->>SRV: SRV/atomic [ …structural + set-number… ] piece-id
    SRV->>BE: ExecuteMethod (one batch)
    Note over BE: one STM transaction —<br/>structure and numbers commit together
    BE-->>SRV: {:ok}
    SRV-->>PW: {:ok}
    Note over BE: structural coalescing → exactly one event
    BE->>ER: :piece-structure-changed {:piece-id}
    ER->>PW: :piece-structure-changed (per-piece → this window)
    PW->>SRV: get-piece-structure [] piece-id
    SRV->>BE: ExecuteMethod
    BE-->>SRV: structural snapshot (with :number on both flutes)
    SRV-->>PW: snapshot
    Note over PW: render → Flute 1 and Flute 2,<br/>composed from the stored integers
```

## Rationale

- **The hard work belongs to the software.** Numbering musicians, instruments, and doublings correctly — across the two axes, honouring the freeze — is exactly the clerical labour that the tool should absorb so that the user does not. Doing it automatically during the drop the user already made is the least intrusive place to do it, and the most musical.
- **Quiet by default, and never boxed in.** The feature adds no mode, no dialog, and no question that blocks the work. In the common case it is silent; in the rare discontinuous case it acts deterministically and reports through a non-blocking notification. This is [ADR-0053 §2](0053-Piece-Window-and-Piece-Preferences.md)'s direct-manipulation principle extended from editing to computation — the software recedes so the user can attend to the music, not to bookkeeping.
- **Computed on the input side, so it is atomic and cannot loop.** Composing the `set-number` operations into the gesture's own batch makes numbering part of one transaction, one event, and one undo step, and leaves the display a pure reader of the result. A projection-driven renumbering would instead write in reaction to the very event a write produces, and would have to be proven convergent to avoid an unbounded loop; the input-side design has no such path.
- **Stored in the model, so every surface agrees.** The number is real state, not a view's derivation, because the engraved score and extracted parts must render it as surely as the Piece Window does, and they read the model. One shared composer turns the stored integer into the shown label everywhere, so the tree and the page cannot disagree.
- **The automation respects the user, on both axes.** On the instrument axis it only ever numbers the unnumbered and clears the last survivor, so a number the user sets by hand is safe. On the musician axis, where a gesture must be free to re-derive a player's identity from a new main, the same respect is obtained by comparison rather than by refusal: the automation replaces only values that still match what it last wrote, so a name the user has changed is left alone. The protection is strong for names, whose divergence is unmistakable, and weak for the musician's number, which in the ordinary case equals its main's and is therefore indistinguishable from the automation's own output — a limit worth stating plainly, and of little consequence, since the number a user would want to correct is the instrument's. Numbering assists; it does not seize control.

## Consequences

- **Three new piece settings** — numeral form, placement, and the full stop — are added with `defsetting` ([ADR-0016](0016-Settings.md)) and, being user-visible, carry translated labels across every interface locale. Their defaults render `3. Trompete in B♭`.
- **The numbering helper is a new shared function**, and the composed-name function it feeds is shared between the Piece Window and the backend's paintlist generation, so both render numbers identically. Neither introduces a stored composed string of its own; both derive from the model. A Layout's `:name` is stored composed, but by the gesture that writes it rather than by either of these (§5).
- **The Piece Window's add, clone, and delete handlers gain a call to the helper** and fold its operations into their existing `SRV/atomic` batch; the instruments reorder, which runs no numbering pass, folds in the musician re-derivation alone. No new event, transaction, or undo boundary is created — both reuse the gesture's.
- **The `:number` and `:short-name` fields already exist** on both Musician and Instrument as structural slots, so their writes are detected and projected by construction ([ADR-0052 §3](0052-Change-Detection-and-Event-Generation.md)); no model or change-detection change is required.
- **Numbering is a property of Piece Window gestures, not of the model.** A piece edited through the API alone — by a script, a plugin, or a collaborator not driving these gestures — is not renumbered, consistent with the API never renumbering of its own accord. Numbers written by a gesture are, of course, shared with every collaborator through the ordinary projection, like any other structural state.
- **The doubling connector is a normal interface string**, translated across all interface locales and independent of the instrument-name languages, so an interface language and a score language that differ produce a mixed but acceptable annotation in the Piece Window only.
- **No modal is introduced.** The discontinuity case is handled by a deterministic result and a non-blocking notification, so [ADR-0053 §2](0053-Piece-Window-and-Piece-Preferences.md)'s policy — modals only to confirm an irreversible loss — stands unamended.
- **A concurrent same-kind drop can duplicate a number — a documented consequence, not a bug to code around.** When two collaborators add the same kind at the same moment, each computes its number against a pre-transaction state that lacks the other's addition, so both can land the same value. The freeze forbids the self-healing global renumber that would repair this automatically — it would rewrite user-set numbers — so the duplicate is left for a user to correct, protected like any other number once set. This is the price of the override guarantee, and a small one: simultaneous same-kind drops on one piece are rare, and the outcome is a visible, correctable duplicate, never lost or corrupted state.
- **A rename and a concurrent structural gesture can race, with the same character as the duplicate above.** If one collaborator renames a musician while another's gesture replaces that musician's main, the gesture's comparison runs against a projection that may not yet carry the rename, so whether the rename survives depends on ordering. The outcome is visible on the next refetch and corrected by retyping the name; no state is lost or corrupted.

## Related Decisions

- [ADR-0012: Persisting Pieces](0012-Persisting-Pieces.md)
- [ADR-0016: Settings](0016-Settings.md)
- [ADR-0023: Shared Model Contracts](0023-Shared-Model-Contracts.md)
- [ADR-0031: Frontend Event-Driven Architecture](0031-Frontend-Event-Driven-Architecture.md)
- [ADR-0038: Backend-Authoritative Rendering and Terminal Frontend Execution](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)
- [ADR-0039: Localisation Architecture](0039-Localisation-Architecture.md)
- [ADR-0040: Single Authority State Model](0040-Single-Authority-State-Model.md)
- [ADR-0042: UI Specification Format](0042-UI-Specification-Format.md)
- [ADR-0043: Frontend Settings](0043-Frontend-Settings.md)
- [ADR-0045: Instrument Library](0045-Instrument-Library.md)
- [ADR-0052: Change Detection and Event Generation](0052-Change-Detection-and-Event-Generation.md)
- [ADR-0053: The Piece Window and Piece Preferences](0053-Piece-Window-and-Piece-Preferences.md)
