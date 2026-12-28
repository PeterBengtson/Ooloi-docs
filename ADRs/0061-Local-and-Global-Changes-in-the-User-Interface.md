# ADR-0061: Local and Global Changes in the User Interface

## Status

Accepted

How far a change reaches, and how the user decides it. Where a change could be made in one system or in all of them, one rule holds throughout Ooloi's frontend: on the score page that Skija draws, for what is dropped on it from a palette, in its context menus and from the keyboard. Where there is no such choice, as in an editor for the whole layout, there is nothing for it to decide.

- **What is intuitive comes first.** The rule is for changes that could be meant either way, and gives way where a gesture is plainly meant for one system or for all of them.
- **A change is local.** It is made where the user makes it: in that system, at that barline, at that place on the page.
- **Option on macOS, or Ctrl on Windows and Linux, makes it global.** With the key held, the same gesture changes every system of the layout.
- **The key always means more.** In a drag that copies it makes one more of a thing; on the page it makes a change in more systems.
- **Where there is no choice, the key makes no difference.** Some editors, and some things on the page, are global or local by nature.
- **The user sees how far a change reaches before it is made.**

## Table of Contents

- [Context](#context)
- [Decision](#decision)
  - [What Is Intuitive Comes First](#what-is-intuitive-comes-first)
  - [A Change Is Local](#a-change-is-local)
  - [Option or Ctrl Makes It Global](#option-or-ctrl-makes-it-global)
  - [Global or Local by Nature](#global-or-local-by-nature)
  - [Seen Before It Is Made](#seen-before-it-is-made)
  - [Where Local and Global Changes Are Kept](#where-local-and-global-changes-are-kept)
  - [The Key Is the Frontend's](#the-key-is-the-frontends)
- [Alternatives Considered](#alternatives-considered)
- [Consequences](#consequences)
- [Open Items](#open-items)
- [Related ADRs](#related-adrs)

## Context

Most of what stands on a page of music stands there many times. The strings' bracket is at the start of every system, and so is the distance between the flutes' stave and the oboes'. A user who changes one of them can mean that one, or all of them. Both are ordinary: a bracket taken away from the whole score, and a stave moved away from a low note in one system. Only the user knows which is meant.

If each gesture settled that for itself, one would change a system and the next the whole score, and the user would have to learn which does which. A change to the whole score made from one page also changes pages that nobody is looking at.

## Decision

### What Is Intuitive Comes First

The interface does what its user expects of it, and that counts for more than any rule. The rule here is for changes that could be meant either way: it gives them one answer, so that the user need not learn them gesture by gesture. Where a gesture is plainly meant for the whole score, or plainly for one place, it does what is meant, and the rule gives way. Which of these choices the user can set, as a preference of the application or of the piece, is open ([Open Items](#open-items)).

### A Change Is Local

On the page, a gesture changes what it is made on, where it is made. A bracket removed at one system is removed there. A stave dragged up or down takes a distance of its own in that system. A barline broken between two staves is broken there, and the next one is not. A name typed in the left margin is that system's; the instrument's own name, which every system shows, is changed on the instrument.

So nothing changes out of sight, and what has changed is seen where it was changed.

### Option or Ctrl Makes It Global

With Option held on macOS, or Ctrl on Windows and Linux, the same gesture changes the same thing in every system of the layout:

| Gesture | Local | Global, with Option or Ctrl held |
| --- | --- | --- |
| A bracket or a brace added, removed, changed, made longer or shorter, or moved past another | in this system | in every system |
| A stave dragged up or down | its distance in this system | its distance in every system |
| A system dragged up or down | its distance from the system above it | every system's distance from the one above it |
| A system's start or end dragged | this place on the page | every place: the page's margin moves |
| A barline joined, broken, hidden or given a type | the barlines selected | every barline there is |

**Global means the whole of the layout on the page, and no other layout.** A piece's scores and parts are layouts of their own. What belongs to the music is in all of them, however it is given: a barline's type is the piece's, and shows wherever that barline stands ([ADR-0059 §A Barline's Type](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#a-barlines-type)).

**The key always means more.** A drag that copies is made with the same key ([ADR-0053 §Move and copy](0053-Piece-Window-and-Piece-Preferences.md#move-and-copy)): in the Piece Window, in the Instrument Library, and at an instrument's name on the page, it makes one more instrument, stave or musician. The two meanings never meet, since a thing can be copied and the way it stands on the page cannot.

**It counts in a drag, not in a click.** On Windows and Linux Ctrl-click also adds to a selection, or takes away from it. A press that moves is a drag, and one that does not is a click.

### Global or Local by Nature

The key decides where there is a choice, and there is not always one. Some editors, and some things on the page, are global or local by nature, and for them the key makes no difference:

- **An editor reaches as far as what it edits.** The brackets and braces set in a layout's editor, in the Piece Window, are the layout's, and stand in every system.
- **What is the same on every page is global.** An instrument's place in the score is the same in every system, a page's margin runs past all of them, and the page numbers are placed for all pages at once. Moving, adding or deleting an instrument, or dragging a margin, changes them all.
- **What stands in one place is local.** A title stands where it is placed, and a column of notes has nowhere else to be changed.

### Seen Before It Is Made

- **While the button is down, everything that will change is drawn changed**, in every system in view.
- **A popup beside the pointer says how far the change reaches**: This system or Every system, This barline or Every barline.
- **The key can be pressed or released during the drag.** The change becomes global or local at once. Each step is worked out from what stood before the drag, so the systems that are no longer to change stand as they did. The whole drag is one step of Undo ([ADR-0015 §Continuous Gestures: One Undo Step](0015-Undo-and-Redo.md#continuous-gestures-one-undo-step)).
- **A context menu offers both.** Its commands are local, and its last item, In Every System, opens the same commands as global ones. At a barline that item is At Every Barline.
- **From the keyboard the key does the same.** Delete removes a selected bracket in its system, and Option-Delete, or Ctrl-Delete, in every system.

### Where Local and Global Changes Are Kept

**Both are the layout's.** A global change is said once, for the layout, so a system added later has it too. A local one is the same kind of entry, kept by the measure its system begins with: it holds while a system begins with that measure, stays unused while none does, and is never deleted by casting off. Two things have rules of their own: a system's start and end are kept by their place on the page ([ADR-0037 §Variable System Widths](0037-Measure-Distribution-Optimization.md#variable-system-widths)), and a name typed in the left margin goes when its system gets another first measure ([ADR-0059 §Names](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#names)).

**A barline's entry is always its own.** A global command gives an entry to every barline there is, and leaves nothing behind that would decide for one not yet written ([ADR-0059 §No Hidden State](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#no-hidden-state)).

**A system changed by itself keeps its change.** A global change is what every system has that has no local one of the same kind, so a stave the user has moved in one system stays where it was put. Only in the system where the global change is made does it replace a local one, so that the user gets what they see. Remove Override, in the context menu, takes a local change away, and the system then has what every other has.

### The Key Is the Frontend's

The backend knows nothing of keys. It has an operation that makes a change in the whole layout and one that makes it at one system, and the frontend calls the one the key asks for. A script or a plugin calls the one it means.

## Alternatives Considered

- **A switch between local and global**, in a toolbar or a palette. It is left in the wrong position, and the next change goes where it was not meant.
- **Each thing with a reach of its own**, global for a bracket and local for a stave. It would often give what was wanted without a key, but it has to be learnt thing by thing, and a bracket changed on one page would change pages that nobody is looking at.
- **Global without the key, local with it.** The gesture made without a thought should be the one that does least.
- **A question after the change**, this system or every system. It would stop the work after every drag.
- **Another key.** Shift extends a selection. Alt opens the menu bar on Windows, and moves the window on many Linux desktops. An icon dropped from a palette tells the page of no key at all, only whether the drag is a move or a copy, and that is decided by Option on macOS and by Ctrl elsewhere.

## Consequences

### Positive

- One rule wherever there is a choice, and one meaning for the key throughout Ooloi.
- The gesture made without a thought changes least.
- One system can differ from the rest without the rest being touched.

### Negative

- A bracket meant for the whole score needs the key when it is made on the page, though not in the layout's editor.
- Option and Ctrl are not free for anything else in a drag on the page. The choice between the two ways of dragging a barline needs another means ([ADR-0055 H21](0055-Horizontal-Spacing.md#h21-barline-drag-modes)).

## Open Items

- **Preferences.** Which of these choices become preferences, of the application or of the piece. Settled by use.

## Related ADRs

- [ADR-0015: Undo and Redo](0015-Undo-and-Redo.md) - One drag, one step of Undo
- [ADR-0037: Measure Distribution Optimization](0037-Measure-Distribution-Optimization.md) - Places, insets and margins
- [ADR-0042: UI Specification Format](0042-UI-Specification-Format.md) - Menus and windows
- [ADR-0053: Piece Window and Piece Preferences](0053-Piece-Window-and-Piece-Preferences.md) - The grammar of drags, drops and deletions, and the key that copies
- [ADR-0055: Horizontal Spacing](0055-Horizontal-Spacing.md) - Columns and barlines dragged sideways, each step an edit
- [ADR-0059: Instruments: Names, Brackets, Braces, and Barlines](0059-Instruments-Names-Brackets-Braces-and-Barlines.md) - The gestures on the score page
