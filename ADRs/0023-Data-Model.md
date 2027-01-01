# ADR-0023: The Data Model

## Status

Implemented

## Table of Contents

- [Context](#context)
- [Decision](#decision)
  - [A Semantic Model](#a-semantic-model)
  - [Immutable Data](#immutable-data)
  - [Records and Maps](#records-and-maps)
  - [Traits](#traits)
  - [Operations Belong to No Type](#operations-belong-to-no-type)
  - [What Follows from an Operation: `:around` Methods](#what-follows-from-an-operation-around-methods)
  - [What the Model Refuses](#what-the-model-refuses)
  - [What It Allows](#what-it-allows)
  - [Not Object-Oriented](#not-object-oriented)
  - [One Model Everywhere](#one-model-everywhere)
  - [How an Operation Reaches the API](#how-an-operation-reaches-the-api)
- [Alternatives Considered](#alternatives-considered)
- [Consequences](#consequences)
  - [Positive](#positive)
  - [Negative](#negative)
- [Related Decisions](#related-decisions)

## Context

Everything in Ooloi starts from the model of a piece. Accidentals are decided from it and pages are formatted from it. It is played, saved, sent over the network, and edited by people and by plugins. That asks three things of it:

- **It holds the meaning of the music.** How long is this note? Which key is in force here? Where does this slur end? What the model cannot answer has to be guessed.
- **It is the same everywhere**: in the backend, in the frontend, on the wire between them and in a file. Two versions of a model come to differ.
- **It is open.** A plugin brings things that Ooloi does not know, and they have to take part in what is done with the others.

[ADR-0010](0010-Pure-Trees.md) decides how the parts of a piece hang together: as a pure tree, with references by id. This ADR decides what the parts are, and how operations work on them.

## Decision

**The data model is semantic and made of immutable data. What an operation has to recognise is a record, and what is only held and read is a map. Traits say what a thing can do. Operations belong to no type, and nothing in the model is object-oriented.**

### A Semantic Model

The model's types are the things of music: a piece, a musician, a stave, a voice, a pitch, a slur. Its traits are what those things can do, such as lasting for a time or holding other things. Its operations are what is asked of them or done to them: `get-duration`, `add-voice`, `set-key-signature`.

How the music looks on the page is worked out from this ([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md)) and kept apart from it, in the views of a layout: its pages, systems, staves and measures, with their glyphs and curves. The music is never read back from the page.

### Immutable Data

A piece is a tree of values. A change gives a new piece, which shares with the old one everything that is the same, and the old one is still there as it was. Any function can read a part of a piece, compare it or hand it on, with nothing to lock and nothing to copy.

### Records and Maps

When something new is added to the model, a new musical element or new data about one, the first question is whether it should be a record or a plain map. There is one rule for it:

**What an operation has to recognise is a record. What is only held and read is a map.**

A record is a map with a type. The type says what the thing is, and operations decide by it what to do. It adds very little. This is a time signature of 2+3/4, as data:

```clojure
{:descriptor "2+3/4"
 :groups     [{:count [2 3] :duration 1/4}]
 :duration   5/4
 :unit-form  :default
 :alternate-descriptor nil
 :alternate-groups     nil}
```

It is a `TimeSignature` because operations have to know that it is one: `get-duration` asks it for the length of a measure.

Where no operation has to choose, there is no type. A range, a transposition, a stave's clefs, a tempo and a change of instrument are plain maps:

```clojure
{:sounding->written [:up :major :second]}   ; the transposition of a clarinet in B♭
{:bpm 120 :beat-unit 1/4}                   ; a tempo
{:instrument-id (get-id piccolo)}           ; a player takes up the piccolo
```

Something new is a map too, unless an operation has to dispatch on it or a trait has to apply to it.

### Traits

A trait says what a thing can do. `::RhythmicItem` is for what has a duration, `::HasItems` for what holds items, `::TakesAttachment` for what can carry a slur or a dynamic. `hierarchy.clj` gives the types their traits with Clojure's `derive`, and a type has as many as apply to it. A tuplet, for example, has a duration, holds items and can be transposed.

A method written for a trait serves every type that has the trait and no method of its own. This holds for a plugin's types as well: a record that derives from `::RhythmicItem` has its duration read and set by the methods that are there.

### Operations Belong to No Type

`get-duration` belongs neither to the pitch nor to the chord. It is a multimethod, declared in `interfaces.clj`, and chooses its method by the type of its first argument. The question is the same for all of them, and each answers it in its own way: a pitch has a duration of its own, a chord has that of its pitches, and a tuplet's follows from its ratio.

So a new type answers the operations that exist, and a new operation is answered by the types that exist. Neither changes what is already there.

An operation on a part of a piece has two forms. One is given the thing itself. The other is given a piece and the thing's address in it, a VPD ([ADR-0008](0008-VPDs.md)), and applies the first form there ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §2).

### What Follows from an Operation: `:around` Methods

Some changes entail others. A musician removed from a piece has to leave the layouts that list them. A pitch added to a chord has to take its place among the other pitches. Such a rule stands in an `:around` method, which runs the operation itself through `next-method` and sees to what follows:

```clojure
(m/defmethod i/add-pitch :around Chord
  [chord new-pitch & [position]]
  (let [result (next-method chord new-pitch position)]
    (if (> (count (:pitches result)) 1)
      (assoc result :pitches (sort-chord-pitches (:pitches result)))
      result)))
```

The rule is written once and holds for every caller, whether that is the user interface, a plugin or another operation. The operation itself stays as simple as it was. Such a rule stands in the file of the model whose rule it is, and so does one that only the piece can see to, which is written for the operation's VPD form.

### What the Model Refuses

Every record has a spec, which asks for its type and says what its fields may hold. The `create-` functions, the setters and the adders hold what they are given to its spec, and refuse what does not fit. A map does not pass for a record, nor one record for another. So a wrong value is refused where it is given, and does not turn up later, somewhere else, as a mistake in the music.

It refuses what is wrong, and never what is unfinished. Music is built up from nothing, so a voice can be empty, a triplet can hold one note, and a measure can hold less music than its time signature says. It can hold more as well: a measure or a tuplet may be overfull.

**Whatever is added to a record gets its spec with it.** The spec has the field's own name, in the model's file. The setter holds what it is given to it, and the model's own spec names the field too, so that the `create-` function does the same. A piece saved before the field existed lacks it, so what such a piece has in its place when it is opened is decided when the field is added.

### What It Allows

Some things are allowed that may look like mistakes, each for a reason:

- **Notes that belong together can differ.** The pitches of a chord and the two items of a tremolando can have different durations, where the lowest pitch's and the first item's counts, and a tied note can be changed by itself. They are changed one at a time, so on the way from one state to the next they differ.
- **Two things can have the same id.** A copy by reference is an add followed by `individuate`, and between the two the piece has both. A client that leaves out the second leaves it so.
- **A layout's name can be empty**, and a new layout's is.
- **A piece opened from a file is not held to its spec**, since one saved by an earlier Ooloi can lack what has been added since.

### Not Object-Oriented

Ooloi is in no way object-oriented. Object orientation binds data, state and behaviour together in objects, and the ties between objects are one more source of spaghetti code. In Ooloi's model no type owns its operations, no record inherits from another, and nothing in a record changes. Where Ooloi's documents speak of an *object*, as in the object form of an operation, they mean a value: a part of a piece, as it is.

The inspiration is CLOS, the Common Lisp Object System, on which Igor Engraver's semantic model rested. In CLOS, methods belong to generic functions and not to classes. Ooloi takes three ideas from it and applies them to immutable data:

- **Generic functions**, which choose a method by what they are given. Clojure's multimethods do the same.
- **Multiple inheritance**, here of traits alone, through `derive`.
- **Method combination**, by which an `:around` method encloses the others. Clojure's own multimethods have none, so Ooloi's are those of the [Methodical](https://github.com/camsaul/methodical) library.

### One Model Everywhere

The types, the traits and the operations are defined once, in the `shared` project ([ADR-0001](0001-Frontend-Backend-Separation.md)), and used by the frontend and the backend alike. A value sent from one to the other arrives as what it was, its type included ([ADR-0002](0002-gRPC.md)). There is no second set of types for the client, and nothing to translate.

One thing is sent in another form on purpose: what the Piece Window shows of a piece's structure is a projection, in plain maps ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a).

A plugin written in Clojure defines its types once as well, and they work on both sides. One written in another language makes the model's things with the `create-` functions, and sends data of its own as maps ([ADR-0003](0003-Plugins.md)).

### How an Operation Reaches the API

The declaration of an operation says where it is found:

```clojure
(m/defmulti ^{:vpd-category :getters :api true} get-duration
  "Gets the duration of a musical item."
  dispatch-on-first-arg-type)
```

`:api` puts it in `ooloi.shared.api`, and so within reach of the frontend's `SRV` and of clients in other languages ([ADR-0018](0018-API-gRPC-Interface-and-Events.md)). `:vpd-category` says what kind of operation it is, from which its VPD form is generated, but for a few that are written by hand. No list of operations is kept anywhere. Only the `create-` functions are listed, in `api.clj`, since they are ordinary functions with no such declaration.

## Alternatives Considered

- **Objects**, with methods and state of their own. See [Not Object-Oriented](#not-object-oriented).
- **A record for everything.** Every type has to be defined, made by a function and known by name, and for what is only held and read that gives nothing in return. A map can be written as it is, in any language.
- **A map for everything**, with its type under a key. Multimethods can dispatch on such a key too, but it would be data like any other, which can be left out, misspelt or overwritten. A record gets its type when it is made.
- **Clojure's protocols.** They choose by class alone, so a method cannot be written for a trait, and nothing can stand around one.
- **Clojure's own multimethods.** They know traits but not `:around` methods. What follows from an operation would have to be written into it, or be left to each caller to remember.

## Consequences

### Positive

- A new thing in the music is a record with a spec, a `create-` function and its traits, in a namespace of its own. The methods of those traits serve it at once.
- A new value is a map with a spec, and needs nothing more.
- Since nothing changes, undo can keep the piece as it was ([ADR-0015](0015-Undo-and-Redo.md)), a piece can be saved while it is being edited ([ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md)), and equal notes can be one and the same in memory ([ADR-0029](0029-Global-Hash-Consing.md)).
- The frontend, the backend and the plugins cannot come to differ on what a piece is.

### Negative

- A record is a map, so nothing stops code from changing one with `assoc`, past its spec and its `:around` methods. The model is changed through its operations.
- What an operation does cannot always be read in one place, since its `:around` methods belong to it. They are for what must always follow, and for nothing else.
- Multimethods, `derive` and method combination are less familiar to most programmers than classes.

## Related Decisions

- [ADR-0000: Clojure](0000-Clojure.md) - The language, and what it brings with it from Common Lisp
- [ADR-0008: VPDs](0008-VPDs.md) - How a part of a piece is addressed
- [ADR-0010: Pure Trees](0010-Pure-Trees.md) - How the parts of a piece hang together
- [ADR-0033: Time Signature Architecture](0033-Time-Signature-Architecture.md) and [ADR-0034: Key Signature Architecture](0034-Key-Signature-Architecture.md) - Two records that are data throughout
- [ADR-0052: Change Detection and Event Generation](0052-Change-Detection-and-Event-Generation.md) - How a change in the model becomes an event
- [Polymorphic API Guide](../guides/POLYMORPHIC_API_GUIDE.md) - How to use the model
