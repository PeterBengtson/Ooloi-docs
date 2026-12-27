# ADR-0060: Page Turns in Parts

## Status

Accepted

The decision is made: in a part, the systems, the pages and the page turns are chosen together, in one optimisation over the whole part that is exact for its cost. A score keeps its two passes, system breaks first and page breaks after them ([ADR-0037](0037-Measure-Distribution-Optimization.md#page-breaking-second-pass-stage-6)).

- **Systems close to their natural width come first**, `r` near 0. The number of systems and of pages is no aim.
- **A page turn is priced by the seconds of rest around it.** A right-hand page ends in a rest wherever the music has one at a reasonable cost to the spacing.
- **Pages are filled from top to bottom**, the last included, as long as their systems then stand no more than twice as far apart as is natural. The user can change that limit. A page with too few systems is left short.
- **A page has twelve staves at the most**, as the orchestra librarians ask, or as many as the user allows.
- **Facing pages look alike.** A blank page can stand before a movement.
- **The layout is exact, and always the same.** No other layout costs less, and where several cost the same, one rule chooses.
- **In a part, Stages 3 and 6 are one search.** It works out only the pages that the best layout depends on, and has a system built only where its height matters.
- **An edit is worked out at its own place**, and what the search has found out is saved with the layout.

The costs are judged by eye, on four orchestral parts from the first page to the last. Some points are still open ([Open Items](#open-items)).

## Table of Contents

- [Context](#context)
  - [A Player Turns the Page](#a-player-turns-the-page)
  - [Pages Filled First Miss the Rests](#pages-filled-first-miss-the-rests)
  - [What Is Asked of a Part's Pages](#what-is-asked-of-a-parts-pages)
- [Decision](#decision)
  - [In a Part, Stages 3 and 6 Are One Search](#in-a-part-stages-3-and-6-are-one-search)
  - [What the Systems of a Part Cost](#what-the-systems-of-a-part-cost)
  - [What the Pages of a Part Cost](#what-the-pages-of-a-part-cost)
  - [How Many Staves a Page Has](#how-many-staves-a-page-has)
  - [How Far a Page Is Opened](#how-far-a-page-is-opened)
  - [What a Page Turn Costs](#what-a-page-turn-costs)
  - [Blank Pages and Facing Pages](#blank-pages-and-facing-pages)
  - [Which of the Cheapest Layouts Is Chosen](#which-of-the-cheapest-layouts-is-chosen)
- [The Search](#the-search)
  - [Two Prices for Every Page](#two-prices-for-every-page)
  - [The Least Cost Before and After Each Barline](#the-least-cost-before-and-after-each-barline)
  - [One Round of the Search](#one-round-of-the-search)
  - [Estimating a Page from Below](#estimating-a-page-from-below)
  - [Working Out the Pages That End at One Barline](#working-out-the-pages-that-end-at-one-barline)
  - [An Unfinished Page That Can No Longer Be Good Enough](#an-unfinished-page-that-can-no-longer-be-good-enough)
  - [An Unfinished Page That Another Is as Good As](#an-unfinished-page-that-another-is-as-good-as)
  - [Which Systems Are Built](#which-systems-are-built)
  - [Where Rationals Decide](#where-rationals-decide)
  - [How the Threads Share the Search](#how-the-threads-share-the-search)
  - [What Makes the Search Fast](#what-makes-the-search-fast)
- [Edits, Opening and Saving](#edits-opening-and-saving)
  - [After an Edit to a Part](#after-an-edit-to-a-part)
  - [When a Part Is Laid Out](#when-a-part-is-laid-out)
  - [What Is Saved with the Layout](#what-is-saved-with-the-layout)
- [Invariants and Property Tests](#invariants-and-property-tests)
- [Measured on Real Parts](#measured-on-real-parts)
- [Alternatives Considered](#alternatives-considered)
- [Prior Art](#prior-art)
  - [Page Turns](#page-turns)
  - [Shortest Paths Evaluated Lazily](#shortest-paths-evaluated-lazily)
- [Consequences](#consequences)
- [Open Items](#open-items)
- [References](#references)

## Context

### A Player Turns the Page

A part is a layout that lists one musician ([ADR-0059 §Where It Is Used](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#where-it-is-used)). That musician plays from it, and turns the page with a hand the music may need. Where a part's pages end is therefore a matter of performance as well as of looks. The orchestra librarians' guidelines say it plainly: "The page layout should allow each player ample time to turn the page. Consider the tempo of the music and the playing technique of the instrument when determining how many bars of rest must be at the page-turn" ([MOLA](#external-references)).

Two facing pages lie open together, so the player turns after every other page: after a right-hand page, never after a left-hand one.

### Pages Filled First Miss the Rests

Few barlines have enough rest around them, and pages filled without regard to turns seldom end at one. In the 835 real parts measured below, 87% of the turns would then have less than two seconds of rest ([Measured on Real Parts](#measured-on-real-parts)).

To reach a rest, a page must take a measure more or a measure less, or several, and that takes other systems: fewer, more, or broken elsewhere. Pages made of the systems that Stage 3 has already chosen can only end where one of those systems ends, and most turns in a string part then still have too little rest ([Alternatives Considered](#alternatives-considered)). In a part, system breaks and page breaks cannot be chosen one after the other.

![The pages of a violin part laid out twice: with the turns ignored, none of seven has two seconds of rest; with systems, pages and turns chosen together, six of seven have more than seven seconds and one has 2.5](../img/page-turns/part-both-ways.svg)

*The first violin of Beethoven's Fifth Symphony, laid out both ways, on the pages of [Measured on Real Parts](#measured-on-real-parts). The number at each turn is the silence around it. The first turn falls in the oboe's cadenza, where the violins wait, and the second between two movements. Good turns cost this part one page more, and a blank page at the front.*

### What Is Asked of a Part's Pages

- **The spacing is kept.** Every system stays close to its natural width. A good turn is worth a little stretching, and no more than that.
- **There is time to turn**, in seconds and not in measures, and the player can see it before turning.
- **The pages look even.** They are filled from top to bottom unless their systems would then stand too far apart, facing pages hold about as many systems, and no page has all the empty room.
- **The layout depends on the piece alone**, not on the order of the edits or on the computer ([ADR-0037 §Layout Is a Function of the Piece](0037-Measure-Distribution-Optimization.md#layout-is-a-function-of-the-piece)).
- **It follows every edit**, while the user works.

As few pages as possible is not among them. A part with one page more and a rest at every turn is the better part.

## Decision

In this ADR a *measure* is also a run of whole measures of rest drawn as one multi-measure rest. A part has `n` measures. Barline `i` stands before measure `i`, counted from 0, and barline `n` ends the part. Page `(i, j)` holds the measures from barline `i` to barline `j`. The formulas are for systems of one stave.

### In a Part, Stages 3 and 6 Are One Search

Stages 1 and 2 are the same for a part as for a score ([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md)). After them one search chooses the systems, the pages and the turns. One sum is minimised over the whole part: the cost of the systems, of the pages, of the turns, of blank pages and of facing pages that differ.

What a page costs depends on the heights of its systems, which only Stage 5 knows. So the search has Stages 4 and 5 build a system when it needs that system's height and cannot know it otherwise ([Which Systems Are Built](#which-systems-are-built)). When it has ended, the systems of the chosen layout that are not built yet are built, and the part is complete.

**The pipeline stays one-way.** Each system is built once, from Stage 2's records, and what comes out depends on that system alone. It changes no other system, no width and no earlier stage: the search asks for heights, and nothing it has been given is ever revised ([ADR-0037 §Stage Boundary Enforcement](0037-Measure-Distribution-Optimization.md#stage-boundary-enforcement)).

**The result is exact.** No other division of the part into systems and pages, with blank pages or without, costs less, and of several that cost the same it is always the same one. The tempo is part of the piece, so a changed tempo can move a part's pages.

### What the Systems of a Part Cost

A system costs what Stage 3 makes it cost, less what a perfect system costs there:

```
dem(r) = (l + b(r))² − l²          b(r) = min(b_max, c × |r|^e)

cost of a system = dem(r) ± p²
```

Here `r` is its adjustment ratio and `p` the penalty of the barline it ends at, signed as in Stage 3; `l`, `c`, `e` and `b_max` are Stage 3's too ([ADR-0037 §Optimization Characterization](0037-Measure-Distribution-Optimization.md#optimization-characterization)).

| `r` | 0 | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 1 |
|---|---|---|---|---|---|---|---|---|---|
| `dem(r)` | 0 | 2 | 17 | 61 | 169 | 406 | 899 | 1,862 | 12,000 |

With `l²` taken off, a system at its natural width costs nothing. The number of systems is then no aim in itself, and neither is the number of pages: what is sought is `r` close to 0 in every system, together with good turns.

The candidates are Stage 3's. `r` is taken in the system's own width, which is another where the system begins a movement ([ADR-0037 §Variable System Widths](0037-Measure-Distribution-Optimization.md#variable-system-widths)). The end of a movement is a forced break, so each movement is a part of the problem by itself: it is broken within the tolerance where it can be, and otherwise over every system with `r ≥ −1`. The same holds for the stretches between other forced system breaks. Where the measures between two neighbouring barlines at which a break may fall are wider than their line, they are a system of their own at `r = −1` and run past its edge, which is the least overshoot there is ([ADR-0037 §Feasibility](0037-Measure-Distribution-Optimization.md#feasibility)). A movement that holds such measures cannot be broken within the tolerance, so its other systems are not held to it either.

### What the Pages of a Part Cost

A page's height `H` is counted from the top line of its first system to the bottom line of its last. With `q` systems, each a stave of height `h`, it has `q − 1` gaps. A gap behaves as a spring does. It has a natural size `V`, a least size `V_min`, and `need`, the room the ink on either side of it asks for: the most, over every place where ink of the two systems lies one above the other, of how far the upper system reaches below its stave and the lower above its own, with a clearance. A page opened by `y`, or closed where `y` is below 0, has the gaps

```
max(V, need_a) + y               y ≥ 0
max(V + y, need_a, V_min)        y < 0            a = 1 … q − 1
```

`y` is the value nearest 0 at which staves and gaps fill the page exactly, the solution of a piecewise-linear equation, as `r` is. A page with room left over shares it equally among its gaps. One that is too full closes them evenly, each until it has come down to its need or to `V_min`; where even that is not enough, the systems make no page. In a page of one system `y` is all the room below it. A page has room for `⌊(H + V_min) / (h + V_min)⌋` systems at the most, and [the number of its staves](#how-many-staves-a-page-has) has a limit too.

Between two systems of one stave each, `V` is 8 stave spaces and `V_min` 5. As soon as either of the two has more staves, they are 10 and 6. All four are piece settings, the same for parts and scores.

![Three pages: with every gap at its natural size V and room left over at the foot; opened by y, so that the gaps share that room; and closed by y, where one gap is held open by its need](../img/page-turns/gaps-of-a-page.svg)

*The gaps of a page at their natural size, opened, and closed.*

A page pays in one of two ways:

- **Filled.** Its ratio is `u = y / (V − V_min)`, 0 when no gap is opened or closed and −1 when they are closed as far as `V_min`, and it costs `dem(u)`, on the systems' scale.
- **With room to spare**, where `y > 0`. It costs `150 + 3000 × f²`, with `f` the share of `H` that is left over at `y = 0`.

The second way is what lets a page hold fewer systems where a good turn asks for it. Because `f` is squared, the same room costs least when it is shared out: two facing pages that leave `f₁` and `f₂` cost least, for the same sum, when the two are equal. So facing pages come out alike, and no page is left with all the empty room. How the page is drawn does not depend on which way it pays.

### How Many Staves a Page Has

A page has at most `N` staves, those of all its systems together. `N` is a piece setting, 12 by default, from 4 to 24. It holds in parts only: a page of a string quartet's score has 16 staves as soon as it holds four systems. A system that has more than `N` staves by itself still gets a page, and stands on it alone.

- **Twelve is the most that the orchestra librarians allow.** "Up to twelve staves may be used as long as symbols are not crowded and clarity of the notational elements is maintained" ([MOLA](#external-references)). Engraved parts keep to it. Of 760 full pages in five sets of orchestral parts, 711 have twelve staves or fewer, and none has more than 14.
- **Staves are counted, not systems**, so that one number serves every instrument. It gives a flute twelve systems to a page and a harp six, which is also the most that the engraved harp parts examined have.
- **High and low notes need no number of their own.** MOLA asks for eight to ten staves where an instrument plays many ledger lines. The engraved parts make no such difference, and here a system whose notes reach far takes the room it needs (`need`).
- **It matters on large paper.** With staves of 7.5 mm and margins of 20 mm, A4 has room for twelve systems 8 stave spaces apart, and B4 (JIS) for fifteen. At 24 nothing is limited any more on B4, with staves of 7 mm or larger.
- **It takes possibilities away and changes no price.** A page with too many staves is not a candidate, and every other page costs what it did ([Measured on Real Parts](#measured-on-real-parts)).

### How Far a Page Is Opened

A page with few systems can only be filled by spreading them. On a page with room for eleven systems 8 stave spaces apart, seven are filled out at 16, which looks well, and four at 36, which does not. A part whose last page is half empty is as good to play from as any. So a page is opened only as far as a limit, `S` times the natural distance:

| The page | is opened by |
|---|---|
| can be filled within the limit, `y ≤ (S − 1) × V` | its own `y` |
| cannot, and faces one that can, with a `y` of 0 or more | that page's `y` |
| cannot, and faces no such page | 0 |

`S` is a piece setting, 2 by default, from 1, where no page is opened at all, to 5. Parts and scores share it.

- **Opening a page is only a means of filling it.** Where the limit does not let a page be filled, its systems gain nothing by standing further apart than is natural, and the rest of the page is left blank.
- **Facing pages lie open together.** Of two pages with seven and six systems, the first can be filled and the second cannot. Each by itself, their systems would stand 16 and 8 apart, side by side. Opened as far as the first, the second looks like it, and ends a little higher up.
- **The limit changes no price.** What a page costs depends on how much room is left over, and not on where on the page that room is. The search, the layout it finds and what is saved with it are the same for every `S`.

Engravers went no further. In the piano and chamber music examined, two systems stand at most 21 stave spaces apart, against 10 to 14 on an ordinary page. The widest engraved page found in six sets of orchestral parts has eight systems 13.5 apart, where 8.5 is usual (Dvořák's Eighth Symphony, Novello, London 1892). A short movement with a page of its own was not stretched to fill it. The Introduction of Rimsky-Korsakov's suite from *Mlada* (Belaieff, Leipzig 1895) takes two to six systems in sixteen of the seventeen parts examined: they stand at their usual distance, and the room left over is around the headings and at the foot. In the first violins it takes nine, and they fill the page.

### What a Page Turn Costs

A turn is priced by the silence around it, in seconds at the tempo in force, from the last note before the barline to the first note after it:

| Silence `s` | Cost of the turn |
|---|---|
| 4 seconds or more | 0 |
| from 2 up to 4 seconds | 500 × (4 − s), and "V.S." (*volti subito*) is printed |
| under 2 seconds | 10,000 − 2,500 × s |

- **Measures of rest stand before the turn, not after it.** 1,000 is added where the next page begins with whole measures of rest and less than four seconds of rest stand before the turn. A player who sees the rest before turning knows there is time; one who finds it after the turn has hurried for nothing.
- **A turn between movements costs nothing**, unless one movement runs into the next. It is then priced as at any other barline.
- **After a blank right-hand page** the turn is priced at the barline before the blank page.
- There is no turn after the last page.

`turn(j)` is this cost for a turn at barline `j`, 0 at the part's beginning and end. It depends on the barline alone.

### Blank Pages and Facing Pages

**A blank page can stand before a movement**, one at the most, and nowhere else. It costs `B`: 500, and 300 before the first movement. It moves every page after it to the other side, so that a movement that fits on two pages can stand on two facing pages, with no turn in it. The first page is a right-hand page unless a blank page stands before it.

**Facing pages should look alike.** `C = 150` is added where one of two facing pages is filled and the other has room to spare. A blank page counts as filled here, and so does the page that is missing beside the first page or the last.

**The figures are weights on one scale**, so each can be read as a system that is stretched or squeezed too far: 500 is what one system costs at `r = 0.53`, 1,000 at 0.61, 5,000 at 0.85 and 10,000 at 0.97. They decide which layout is the best, and never whether the search finds it.

### Which of the Cheapest Layouts Is Chosen

Several layouts can cost exactly the same, above all where measures repeat. Two layouts are compared by five things in turn, and the first in which they differ decides:

1. the cost: the lower;
2. the number of blank pages: the fewer;
3. the barlines at which systems begin, by the rule of [ADR-0037 §Deterministic Tie-Breaking](0037-Measure-Distribution-Optimization.md#deterministic-tie-breaking);
4. the barlines at which pages begin, by the same rule;
5. the barlines at which blank pages stand, by the same rule.

That rule, `Σ 2^−b`, can be read directly from two sets of barlines: at the earliest barline that is in only one of them, the other comes first. Two layouts that agree in all five are the same layout, so the best one is unique. All five add up along a layout, so every stretch of the best layout is the best way between its ends, and dynamic programming finds it exactly.

## The Search

### Two Prices for Every Page

**A page depends on nothing outside it.** What it costs follows from its own measures: not from its side, the turn after it, or anything before or after. The page it faces needs to know only which way it pays. So every possible page has two prices, each the least over all the ways to divide its measures into systems:

```
P₀(i, j)    Σ (cost of its systems) + dem(u)                filled
P₁(i, j)    Σ (cost of its systems) + 150 + 3000 × f²       with room to spare
```

Once found, a price serves every layout that contains the page, and a layout is a path from page to page.

There are too many possible pages to work out them all, 210,000 in a part of 22 pages. So each price is either *known*, with the systems that give it, or *estimated*: a number that the price is certain to lie above.

```
estimate both prices of every possible page
repeat
    find the least that any layout can cost, taking known prices and estimates alike
    if all pages of every layout that costs as little are known: the best of these is the result
    work out the pages they lack, and others that a layout nearly as cheap can contain
```

**Why no layout costs less.** An estimate lies below the price it stands for, so no layout costs less than its sum with estimates in it. When every page of the layouts with the least sum is known, that sum is what they cost, and no layout can cost less, or cost the same without being among them. This holds however rough the estimates are, and in whatever order pages are worked out: both decide how long the search takes, never what it finds.

**Of a page's two prices, the dearer can be useless.** Where one is more than `C` above the other, the page is never paid for in that way, since the other way costs less even beside a page that differs. Such a price counts as ∞. So once one of the two is known, the other is looked for only up to `C` above it, `C` included.

### The Least Cost Before and After Each Barline

Two tables hold the best ways through the part. `A_L(j)`, `A₀(j)` and `A₁(j)` are the least that everything before barline `j` costs: `A_L` when a left-hand page comes next, `A₀` and `A₁` when a right-hand page does, facing a page that is filled, blank or missing (0) or one with room to spare (1). `Z_L(i)`, `Z₀(i)` and `Z₁(i)` are the least that everything after barline `i` costs, in the same three situations. With `P_k` the known price or the estimate, `k` and `1 − k` the two ways to pay:

```
A₀(0) = 0,  A_L(0) = A₁(0) = ∞

A_k(j) = min over i of      A_L(i) + P_k(i, j)
A_L(j) = min over i, k of   min(A_k(i), A_{1−k}(i) + C) + P_k(i, j) + turn(j)

Z_L(n) = Z₀(n) = 0,  Z₁(n) = C

Z_L(i) = min over j, k of   P_k(i, j) + Z_k(j)
R_k(i) = min over j of      P_k(i, j) + turn(j) + Z_L(j)
Z_k(i) = min(R_k(i), R_{1−k}(i) + C)
```

In `A_k(j)` the page that ends at `j` is a left-hand one, in `A_L(j)` a right-hand one, after which the player turns.

At a barline where a movement begins, barline 0 among them, a blank page may stand. All three values are formed as above first, and then

```
A₀ ← min(A₀, A_L + B)                                 a blank left-hand page
A_L ← min(A_L, min(A₀, A₁ + C) + B + turn)            a blank right-hand page
Z_L ← min(Z_L, B + Z₀)
Z₀ ← min(Z₀, B + turn + Z_L)
Z₁ ← min(Z₁, C + B + turn + Z_L)
```

each from the values as they were before the blank page.

**One page holds measure `x`.** Take any measure `x`: the middle one for a whole part, the first changed one after an edit. Every layout has exactly one page that contains it, so the least that any layout can cost is the least over those pages alone, `i ≤ x < j`, and both ways to pay, of

```
on a left-hand page     A_L(i) + P_k(i, j) + Z_k(j)
on a right-hand page    min(A_k(i), A_{1−k}(i) + C) + P_k(i, j) + turn(j) + Z_L(j)
```

`A` is then needed up to barline `x` only, and `Z` from barline `x + 1`. The same tables over the known prices alone give the best layout that can already be drawn, whose cost is a limit from above.

### One Round of the Search

A round enters the results that have come in, brings both tables up to date, `A` from the first barline at which a changed page ends and `Z` from the last at which one begins, and finds the layouts of least cost. If all their pages are known, the search has ended. If not, the unknown ones are what it waits for.

The others worth working out are those that a layout under a limit can contain. In round 1, 2, 3, … the limit is

```
min(the best layout known, the least cost + 300 + 10 × (round − 1))
```

raised by twice the margin of [Where Rationals Decide](#where-rationals-decide), so that layouts of equal cost are under it too. The least cost of a layout that contains page `(i, j)` in way `k` is the lower of the two sums above, for any `i` and `j`. A price that is not known goes on the list when this is under the limit, and it is wanted up to its estimate plus what is left up to the limit: if it costs more, no layout under the limit contains it. Every awaited page is then on the list, and the search makes sure of it: for one that is not, it would wait forever. Only pages between the first barline at which an awaited page begins and the last at which one ends are considered, and the tables are brought up to date as far as those two barlines. So after an edit the work stays where it is needed.

**The pages that end at the same barline are worked out together**, since they share their lower systems. Each such barline is one piece of work. Those with an awaited page come first, then the others, each group by the least that a layout with one of its pages can cost. The next round begins as soon as the awaited ones have come in, with whatever else is finished by then; the rest of the list goes on being worked out until the new list takes its place.

### Estimating a Page from Below

The systems of a page are tied together by its height: the room one gap needs is taken from the others. The estimate frees them from one another by putting a price `λ` on that room (a Lagrangian relaxation, [Shortest Paths Evaluated Lazily](#shortest-paths-evaluated-lazily)). For a page of `q` systems with `g = q − 1` gaps, let

```
left = H − q × h − g × V
E_z  = Σ max(0, need_a − (V − z))
```

`left` is what is over when no gap needs more than `V`, and is below 0 where the gaps must be closed. `E_z` is what the gaps need beyond `V − z`, for a depth `z` from 0 to `V − V_min`. How the page is filled limits it:

| The page is | Its filling costs | Possible for | `E_z` at the most | `E₀` at the least |
|---|---|---|---|---|
| filled, opened by `y` | `dem(y / (V − V_min))` | `y` from 0 to `left / g` | `left − g × y + g × z` | `left − g × y` |
| filled, closed by `y` | `dem(y / (V − V_min))` | `y` from the greater of 0 and `−left / g` to `V − V_min` | `left + g × max(z, y)` | `left` |
| with the share `f` of `H` to spare | `150 + 3000 × f²` | `f × H` above 0, up to `left` | `left − f × H + g × z` | `left − f × H` |

Let `α_k(q, z, λ)` be the least, over all those states of a page that pays in way `k`, of what the filling costs less `λ × E_z`, with `E_z` at its most where `λ ≥ 0` and at its least where `λ < 0`, for which `z = 0`. In a page of one system it is what filling it costs, and it is ∞ where there is no such state. Along a row the sum falls and then rises, or does only one of the two, so its least is found by halving, but with care in two places. In the first row `y` is taken no further than where `b` reaches `b_max`, at `y = (b_max / c)^(1/e) × (V − V_min)`: beyond that the filling costs the same however far the page is opened, far more than `λ` can make up for, and the halving would be led astray. The second row is taken in two parts, since `E_z` begins to grow only where `y` passes `z`: up to `z` the sum only rises, and from there on it does as the others. These numbers depend on the page's height alone and are worked out once. Then no page of `q` systems that pays in way `k` costs less than

```
Σ (cost of its systems) + λ × Σ max(0, need_a − (V − z)) + α_k(q, z, λ)
```

and the least of this over every division into `q` systems is a shortest path, in which each system carries the room for the gap above it, the page's first system none. What a gap needs depends on the system above it as well. Each system is therefore charged the least that any system which can stand above it can make its gap need where `λ ≥ 0`, and the most where `λ < 0`; before the systems are built, the limits of what they can need serve ([Which Systems Are Built](#which-systems-are-built)).

Every pair of `z` and `λ` gives a valid estimate. Fourteen are used, for `V − V_min` = 3 stave spaces; the greatest is taken, and then the least over `q`:

| `z` | `λ` |
|---|---|
| 0 | −60, −25, −9.7, −4, 0, 4, 12, 40 |
| 1 | 30, 125 |
| 2 | 125, 600 |
| 3 | 300, 2,500 |

High prices serve crowded pages, negative ones pages with room to spare. One run from a barline gives the estimates of all the pages that begin there. All of this is floating point, so each `α` is lowered by 0.05. Rounding then never lifts an estimate above its price, and never gives up an [unfinished page](#an-unfinished-page-that-can-no-longer-be-good-enough) that could still cost exactly what its cap allows.

### Working Out the Pages That End at One Barline

The pages are built from the foot upwards: every system that ends at barline `j`, every system that can stand above each of those, and so on, up to the barlines at which the wanted pages begin. An *unfinished page* is a list of systems, the lowest ending at `j` and each beginning where the one above it ends. `wanted`, `estimate` and `cap` belong to one page and one way to pay:

```
for step = 25, 50, 100, …, while a wanted price is left to look for
    look for each of them up to a cap
        cap₀ = min(wanted₀, estimate₀ + step)
        cap₁ = min(wanted₁, estimate₁ + step, cap₀ + C)
    take up every system that ends at j, as a page of one system
    for v = 1, 2, …, and for each unfinished page of v systems, the cheapest first
        take up each system that can stand above it, as a page of v + 1 systems
    a price that was not found lies above its cap as it now stands: that becomes its estimate,
        or ∞ if nothing was given up on the way,
        or if the page's other price is known and the cap lies C above it

to take up a page
    if a wanted page begins at its first barline, price it as that page in both ways,
        and keep each price that is within its cap and better than the one kept
    keep it as an unfinished page if it can still be good enough and no other is as good
```

A price is left to look for while it is not known and its estimate lies below what it is wanted up to, which is no more than `C` above the page's other price where that is known. `cap₀ + C` counts only where `P₀` is looked for as well. A price whose cap does not lie above its estimate waits for the next step. When a price is found, its cap falls to it, and the cap of the page's other price to `C` above it. About half of all prices that are found are found in the first step, where few unfinished pages have to be kept.

### An Unfinished Page That Can No Longer Be Good Enough

An unfinished page is given up when no page made from it can come within its cap. For each of the fourteen pairs of `z` and `λ`, let `T_k(q, i)` be the least that `q` systems from the first barline of a wanted page to barline `i` can cost, with `λ` charged for the gap above each but the first, begun at `−cap_k` of that page. One run down from all the wanted first barlines gives it for every `q` and `i`. An unfinished page of `v` systems that cost `Y`, the top one beginning at barline `i`, is of use for pages of `v + q` systems that pay in way `k` only while, for each of the fourteen,

```
Y + λ × (E_z + max(0, need − (V − z))) + T_k(q, i) + α_k(v + q, z, λ) < 0
```

where `E_z` is what its gaps need so far and `need` what the gap above its top system needs, both at the least where `λ ≥ 0` and at the most where `λ < 0`. It carries the list of the numbers of systems and ways to pay for which this holds, and is given up when none is left. One run can serve both ways to pay, begun at `−max(cap₀, cap₁ − C)`: its result, plus the least amount over the wanted pages by which that maximum exceeds `cap_k`, is no higher than `T_k` and takes its place. `T` is not worked out again when a cap falls on the way: it is then lower than it could be, and still valid.

The sum at `λ = 0`, without `α`, also tells how much the filling of such a page may cost at the most. That gives `y_max`, how far the page can be opened or closed when it is filled, the greatest `y` with `dem(y / (V − V_min))` no more than that; and `f_max`, how much of it can be left over, the greatest `f` with `150 + 3000 × f²` no more than that.

### An Unfinished Page That Another Is as Good As

Two unfinished pages with the same top system and the same number of systems can be continued by the same systems. Let the second cost `δ` more than the first. With the same systems above, their pages differ only by `δ` and by what filling them costs, and the second is given up for pages of `q` systems where filling always costs less than `δ` more with the first one's gaps than with its own. Two things can make it cost more, and each must stay below `δ` by more than the margin of [Where Rationals Decide](#where-rationals-decide): at `δ` itself the two pages could cost the same, and the second could come first by the rule.

- **The first one's gaps need less room, by `Δ` in all**, so that its page is emptier. Opened by `y + Δ / (q − 1)` where the second's page is opened by `y`, it costs `dem((y + Δ / (q − 1)) / (V − V_min)) − dem(y / (V − V_min))` more, an opening below 0 counted as 0. This grows with `y` until the first one's page is opened so far that `b` reaches `b_max`. It is taken there, or at the greatest `y` there can be where that is less: what the second's page has left when no gap above needs more than `V`, divided by `q − 1`, and no more than `y_max`. With room to spare the difference is `3000 × ((f + Δ / H)² − f²)`, with `f` bounded in the same way, by `f_max`.
- **The first one's gaps need more room**, so that its page is more crowded. This is asked only where they can take more room than the second's at some closing. They cannot where they take no more with every gap at `V`, at `V_min`, and at each need of either page that lies between, since from one of these to the next the room changes evenly. Without this, two pages whose gaps are alike would both be kept wherever `δ` is less than one step of closing costs, and the search would take many times as long. Where the second's page is closed by `y`, the first's is closed no further than until its own gaps take no more room than the second's do then. `y` is taken from 0 to the lesser of `y_max` and `V − V_min` in eight equal steps, and at each of the nine values the cost of the first one's closing is held against that of the second's at the value before, so that the comparison holds in between too. For pages with room to spare only `y = 0` is taken, and `C − 150` is added where that is more than 0: the first one's page may have no room to spare where the second's has, and then counts as filled beside a page that does not.

This is asked for each number of systems and each way to pay that the second can still become. Each new unfinished page is held against those already kept. For it an unfinished page carries the room its gaps take when they are closed by 0, 1, 2 and 3 stave spaces, up to `V − V_min`. That room is convex in the closing, so between two of these values it lies below the line that joins them, and above the lines through the neighbouring ones; the first one's is taken at its most, the second's at its least.

**Two cost exactly the same**, or differ by less than rounding can tell. One is then given up only where the gaps of the two are alike: taken in order of size, each `max(V, need)` equals the other's, and no `need` of the one is larger than the other's. A page with the one never costs more for its filling, whatever stands above. If its systems cost less, or the same and it comes first by [the rule](#which-of-the-cheapest-layouts-is-chosen), the other is given up. Otherwise both are kept.

Whatever is given up because it costs too much, or for another that costs less, counts as given up on the way, and so does a finished page that costs more than its cap: the page asked for can then exist at a higher price than was looked for.

### Which Systems Are Built

A gap's size depends on how far its two systems reach towards one another, and much of that is known before either exists. What belongs to one measure, its noteheads, accidentals, articulations and dynamics, reaches as far in every system as it does in its measure. A system therefore reaches at least as far as its furthest-reaching measure, which Stage 1 knows.

What spans notes, such as beams, slurs, hairpins and tuplet brackets, gets its place in Stage 5, when the system is built, and may reach further. How much further has a limit, which the rule for each kind states: the longest stem a beam may give, the highest arch a slur may have. So every gap has a least and a greatest `need` before its systems are built, and the real one lies between them.

**A system is built only where what it holds could ask for more room than there is.** The gap has `V` as it is, and where the greatest need is no more than `V` its size is known whatever the spanners turn out to do. Everything is therefore reckoned with both limits, each comparison at its worst. A gap is *uncertain* while its greatest need is above both its least one and `V_min`. The systems beside a page's uncertain gaps are taken through Stages 4 and 5 in three cases only:

- **An unfinished page would be given up for another if the limits were at their best, and is not at their worst**, for a number of systems and a way to pay that it can still become. At their worst, the second one's gaps need their most and the first one's their least for "needs less", and the other way round for "needs more". The systems beside the uncertain gaps of both are built, and the question is asked again.
- **A finished page could still be within its cap, and the least and the greatest needs of its gaps do not give the same `y`.** The systems beside its uncertain gaps are built, and the page is priced again.
- **Two pages, finished or not, are compared exactly**, because rounding could decide between them ([Where Rationals Decide](#where-rationals-decide)).

An unfinished page carries the limits that held when it was made. When a system beside one of its gaps is built for another page, they are wider than they need be, and still valid. They are worked out again before anything is built for this one.

This happens mostly where notes lie far from the stave, or where several voices share it. A system that has been built keeps its height, for this search and for those after it, until a measure of it changes. The need of a gap is known exactly once both its systems are.

### Where Rationals Decide

`r` and `u` solve piecewise-linear equations, `dem` is a polynomial, and a silence is a duration at a tempo, so every cost is a rational. Tables, estimates and unfinished pages are reckoned in doubles, through a [floating-point filter](0037-Measure-Distribution-Optimization.md#floating-point-filters-fast-comparisons-exact-decisions): where two sums differ by more than the margin, `10⁻⁹ × (1 + v)` for a sum whose terms come to `v` in magnitude, the doubles decide. A cap lets a page through that lies above it by less than the margin. Three comparisons can fall within the margin, and are settled in rationals:

- **Two finished pages with the same first and last barline**: the cheaper by its exact cost, and where that is the same, the one whose systems come first by the rule.
- **Two unfinished pages whose systems cost the same**, as above.
- **The layouts of least cost, at the end.** From the pages that contain measure `x`, the tables are followed to both ends of the part, and every way is kept that belongs to a layout within the margin: the amounts by which its pages, and those before them, lie above the least are added up, and may come to no more than the margin. Unknown pages among them are the ones the search waits for. If there are none, the best of these few layouts is found by dynamic programming over them, by exact cost and the four rules after it.

What two sides both pay is taken out before anything is added up. In 99 of 100 such comparisons nothing is left, so exactness costs no time worth mentioning.

After the search, the `y` of each page in the layout is held to the limit `S` in rationals too, since a page can stand exactly at it. On a page of 124 stave spaces with a natural distance of 8, seven systems do.

### How the Threads Share the Search

Every core works, on the shared pool ([ADR-0028 §Shared Threadpool](0028-Hierarchical-Rendering-Pipeline.md#shared-threadpool)):

- **What must be added up comes first**: the estimates of the pages from each barline, which are independent of one another, and in each round the two tables, `A` on one thread and `Z` on another.
- **Then the list of the round**, one barline a piece. A thread takes the next piece as soon as it is free.
- **The round ends itself.** The thread that brings in the last awaited piece begins the next round. If all of them have come in while the list was being made, the thread that made it does.
- **No thread waits for something that has not begun.** A thread that needs the other table and finds it not begun works it out itself; one that finds nothing to do goes back to the pool. So any number of searches, and everything else, can share the pool.
- **Two threads never build the same system.** Where both need it at the same moment, the first builds it and the second waits for it. It has begun, and building a system waits for nothing.

**Results may come in any order.** A price that is known is never replaced, and an estimate only ever rises. A piece of work is passed over where results for its barline have come in since the round that made its list began, or where another thread is still working at that barline for an earlier list. What that thread brings is then waited for in its place, and what it leaves open goes on the next list. Which pages have been worked out when the search ends therefore depends on timing, and the layout does not. A cancelled search stops between two pieces of work ([ADR-0028 §Cancellation Contract](0028-Hierarchical-Rendering-Pipeline.md#cancellation-contract)), and what it has found out stays valid.

### What Makes the Search Fast

| What is done | What it gives |
|---|---|
| A page is worked out by itself | It serves every layout, on either side of an opening, and is still valid after an edit elsewhere |
| The best ways to each barline and on from it are kept | An edit is worked out at its own place, however long the part is |
| What has been found out is saved with the layout | A full search is needed once for each part, and it can run ahead in the background |
| Only the pages that the best layout and those nearly as cheap can contain are worked out | 12 to 15 prices in 10,000 are known in the end |
| Many pages are worked out in each round | Four to six rounds find the layout with seven threads, 14 to 21 with one |
| Unfinished pages are given up early | 120 to 180 are kept for each barline worked at, in all its steps together, of all the ways its systems can be combined |
| Systems are built only where their height is needed and not already known | 15 to 19 are built for each one used, of the 60 to 90 that could be |
| Every core works, and none waits for the slowest page | The next round begins when what it waits for has come |

The figures are the middle cases of the parts in [Measured on Real Parts](#measured-on-real-parts).

![Every possible page of a viola part as a grey field, by the measure it begins with and how many measures it holds; the few worked out the first time lie in short lines around those chosen, and after an edit only some beside the edit are worked out](../img/page-turns/pages-worked-out.svg)

*The viola part of Amy Beach's Symphony, Op. 32: the pages worked out, of all that are possible, the first time and after a note was added in the middle. Each dot is a page.*

## Edits, Opening and Saving

### After an Edit to a Part

An edit changes only the pages that contain a changed measure, and every layout has one page that contains the first of them. The search therefore goes on from what the one before it found out, with `x` the first changed measure:

1. **The systems that contain a changed measure are priced again**, and the gaps beside them. Whether the tolerance applies to the movement is settled again; where that changes, all the movement's systems do, and the whole movement counts as changed. Where an edit has joined two movements or divided one, each side of it is compared with the movement it belonged to before.
2. **Every page that lies wholly before the change or wholly after it keeps what is known of it**, prices and estimates, since a page counts its measures from its own first. The others are estimated anew. Systems that lie outside the change and have been built keep their heights.
3. **The tables keep their values**, `A` up to the first changed measure and `Z` from the barline after the last one, as far as no turn there has changed its cost, and no movement begins where none did before, or the other way round, since a blank page can stand there.
4. **The search goes on** as for a whole part, from round 1. The pages it needs may lie before or after the change.

The result is the one a full search gives, and the time hardly depends on how long the part is. Measures added or taken away, and a changed stretch of any length, are treated in the same way: the pages after the change only move along. Where measures were only taken away, the changed pages are those that reach across the cut, and `x` is the measure after it, or the part's last.

**A search leaves the findings it goes on from as they were.** What it changes of them it copies first, which costs little, since an edit concerns few pages. An edit can then be undone, or a search cancelled and begun again, and the next one goes on from the same findings. If two searches wrote into the same ones, the tables of one would no longer fit the prices it reads, and it could wait forever.

- **A changed silence**, as when a note is entered in a measure of rest, changes what a turn costs at the barlines around it, as far as the rest goes. A changed tempo does so as far as the tempo lasts. The pages keep their prices, and the tables are brought up to date from the first barline, or back from the last, whose turn has changed. Where no measure has changed, `x` is the one that this first barline begins.
- **A movement's end set or taken away** changes its barline, and with it the measure before. The system that begins after it has another width, and whether a system may cross it changes too. The measures on both sides of it therefore count as changed.
- **A clef or key change** changes how every later system begins, up to the next one, and so the pages that contain such a system.
- **A change to the page's height, to the distances between systems or to `N`** ([How Many Staves a Page Has](#how-many-staves-a-page-has)) changes every page, and the search begins anew. The systems' costs and heights are kept.
- **Another limit `S`** ([How Far a Page Is Opened](#how-far-a-page-is-opened)) changes no price, so nothing is searched. The systems keep their pages and are only given new places on them.

### When a Part Is Laid Out

A part is laid out when it is first opened, or before that: when nothing else waits, Ooloi lays out the parts that have no layout yet, one at a time, and stops as soon as the user edits or opens something. The result is the same whenever it is computed.

A part whose music was changed while it was closed is brought up to date when it is opened, or in the background, from the measures marked as stale ([ADR-0028 §Staleness](0028-Hierarchical-Rendering-Pipeline.md#staleness-the-state-that-drives-incremental-formatting)).

### What Is Saved with the Layout

What the search has found out is saved with the layout: the estimates of every possible page, the prices that are known with where their systems end, and how far each system that has been built reaches above and below each of its measures. A piece opened from disk can therefore be edited as quickly as one that has been open all along.

An estimate may lie as far below its price as one likes, so two bytes hold it: `⌊3500 × log₂(1 + e)⌋`, at most 65,534, where `e` is the estimate, or 0 if that is below 0; 65,535 stands for ∞. For every barline of the page with a negative penalty, its last one included, `p²` is added to the estimate first and taken off again when it is read, since the price can then be below 0 too. Each is stored as the difference from that of the page that begins one barline earlier and ends at the same one, which compresses well. A part of about twenty pages takes 0.7 MB after compression, one of an opera's length 3.

These findings are a cache in the sense of [ADR-0037 §Layout Is a Function of the Piece](0037-Measure-Distribution-Optimization.md#layout-is-a-function-of-the-piece). A known price is the one that working the page out again would give, and an estimate says only what a page cannot cost less than. Where they are missing, or were made by another version of the search, they are computed again, and the layout is the same.

## Invariants and Property Tests

Each is a property test over generated parts, with measures repeated so that costs tie, measures wider than their line, movements that cannot be broken within the tolerance, and some pages as tall as a real part's, since there are mistakes that show only where a page holds many systems. *The same layout* means the same systems, pages and blank pages.

1. **The best of every possibility.** On parts short enough to go through every layout, the search returns the one that going through them all gives, under several sets of weights.
2. **The same with any number of threads**, and with the pieces of work finished in any order.
3. **The same whatever is known of the heights beforehand**: every system built from the start, none, or any of them.
4. **The same after an edit as from nothing**, for every kind of edit, those that join two movements or divide one among them, one after another, for several that go on from the same findings, and after a search that was cancelled.
5. **The same after saving and opening**, with all the findings, with some, and with none.
6. **The same in rationals alone.** With the filter switched off, every comparison made in rationals, nothing changes.
7. **No estimate lies above its price**, for every possible page of a short part, and at every step of the search.
8. **Every page is full, or short by the rule.** On every page of two systems or more that can be filled within the limit, staves and gaps add up to the page's height. Every other page is opened by as much as [How Far a Page Is Opened](#how-far-a-page-is-opened) says. No gap is smaller than its need or than `V_min`. With another `S`, systems, pages and costs stay as they were. No page of two systems or more has more than `N` staves.
9. **A system's height is its own.** A system built for the search equals the one built for the page, whichever search asked for it, and building it changes no record of Stage 2.
10. **Turns move pages, not prices.** With another tempo, every page's two prices stay as they were.

## Measured on Real Parts

835 parts, 442 from twenty orchestral works from Bach to Lili Boulanger ([Hauptstimme](https://github.com/MarkGotham/Hauptstimme)) and 393 from string quartets ([OpenScore String Quartets](https://github.com/OpenScore/StringQuartets)), on pages with room for eleven systems 8 stave spaces apart:

| | Turns left out of account | Chosen together |
|---|---|---|
| Systems | 68,584 | 68,274 |
| Pages with music | 6,552 | 6,806 |
| Blank pages | 0 | 447 |
| Nine systems in ten have `r` within | 0.20 of 0 | 0.24 of 0 |
| Page turns | 3,062 | 2,977 |
| with 4 seconds or more | 280 (9%) | 2,320 (78%) |
| with 2 up to 4 seconds | 106 (3%) | 578 (19%) |
| with less than 2 seconds | 2,676 (87%) | 79 (3%) |
| Parts with a turn of less than 2 seconds | 715 of 754 | 62 of 733 |

A turn after a blank first page is not counted, since nothing has been played yet. The last 79 turns are all in string parts, 66 in the quartets and 13 in the orchestra. In every one of them more than two pages of music, 2.2 to 6.0, lie between the nearest places with two seconds of rest. Two facing pages hold no more than two, so a turn has to fall in between.

With `S = 2`, 134 of the 6,806 pages with music cannot be filled within the limit, and all of them have six systems or fewer. 54 end their part, 17 another movement, and 63 stand inside one. 32 of them face a page that is filled, and are opened as far as that one.

These figures are without [a limit to the number of staves](#how-many-staves-a-page-has). With `N = 12` one of the 835 parts is laid out differently, where a page had 13 systems. On B4 (JIS), with staves of 7.5 mm and margins of 20 mm, most pages have 14 or 15 systems without the limit, and there it tells:

| On B4 | Without a limit | `N = 12` |
|---|---|---|
| Pages with music | 5,359 | 6,474 |
| Page turns with 2 seconds or more | 99% | 98% |
| Nine systems in ten have `r` within | 0.22 of 0 | 0.24 of 0 |
| Pages that cannot be filled within `S = 2` | 147 | 597 |

**The result is the same however it is reached.** On 300 short parts, under five sets of weights, the layout was held to that of going through every possible one: the same systems, pages and blank pages every time, also after edits. On all 835 parts it was the same with one, three and seven threads, and with every system's height known from the start. A second program, written from this description and not from the first, finds the same layouts for all of them.

How many pages have to be worked out, and how many unfinished ones kept, has no useful bound that is known beforehand, so the speed is a matter of measurement. Times on an M3 with four fast and four slow cores, seven of eight threads at work. The second figure in each pair adds a millisecond for each system built, which is what Stages 4 and 5 are taken to need for one stave; for whole parts it is measured on every fourth of them:

| | Middle case | 9 in 10 under | Slowest |
|---|---|---|---|
| A whole part, the first time: orchestral | 0.02 / 0.24 s | 0.05 / 0.52 s | 0.16 / 0.99 s |
| quartets | 0.01 / 0.27 s | 0.07 / 0.71 s | 0.36 / 1.5 s |
| of an opera's length, 61 pages | 0.24 / 2.0 s | | |
| After an edit of a measure or less, parts of 3 to 22 pages | 0.01 / 0.02 s | 0.02 / 0.06 s | 0.07 / 0.14 s |
| After 4 to 32 measures copied in, copied over others or cut | 0.01 / 0.03 s | 0.02 / 0.12 s | 0.36 / 0.65 s |
| After an edit of a measure or less, an opera's length | 0.01 / 0.02 s | 0.02 / 0.04 s | 0.03 / 0.15 s |

The slowest edit copies 32 measures of dense tremolo into a viola part of 22 pages. The first part laid out after the program has started takes longer, since its code is not compiled yet: 0.9 / 2.3 s for the one of an opera's length.

## Alternatives Considered

The percentages are of turns with less than two seconds of rest, on 120 invented parts: first for winds, then for strings.

| Alternative | Why not |
| --- | --- |
| Stage 3's systems, and pages chosen among their ends for good turns | 30% and 81% of the turns still have too little rest. The systems end in the wrong places, and no choice of pages can move them |
| The same, with Stage 3 asked for one to three systems more or fewer in all | 12% and 68%. Another number of systems moves every break a little, but seldom to where a rest is |
| Each page with its own number of systems, taken from Stage 3's best for each number | 1% and 23%, but the best layout there is in only 203 of 300 short parts: the systems are chosen without regard to the page's height |
| One dynamic programme over the whole part, barline by barline, that carries the unfinished page along | Exact, but slow on long string parts, where thousands of unfinished pages must be carried at every barline, and nothing of it can be used again after an edit |
| The part divided at the rests where a turn is allowed, and each stretch between two of them laid out by itself | A rest is then either long enough or not, however close to the limit it is. Where more than two pages of music lie between two such rests, a turn has to fall in between, and nothing chooses the best place for it |
| Estimated heights instead of real ones | The result is the best for heights that no page has. Here estimates only decide which pages are worked out |
| Laying out a part only when the user asks for it | Not needed: after an edit it takes a few hundredths of a second |
| Every comparison in rationals | The same layouts, but five seconds for the pages of 150 measures: the sums grow long. The filter gives the same decisions |
| `l²` charged for every system, as in Stage 3 | The search then prefers few systems and few pages, and stretches them to save one |
| Empty room at one price wherever it stands | It gathers on one page, which is left half empty beside a full one. The square of its share spreads it, and makes facing pages alike |
| A turn without rest at a hundred times its present cost | Pages are packed tight and systems stretched to save a single turn |
| Every page filled, however few its systems | Four systems stand 36 stave spaces apart, where 8 is natural, and two at the very top and the very foot of the page |
| A page that cannot be filled opened as far as the limit allows | Its systems are spread, and the page is left short all the same |
| Every page opened by itself | Of two facing pages with seven and six systems, one has them twice as far apart as the other |

## Prior Art

### Page Turns

- **Renz**, *Algorithms and Data Structures for a Music Notation System based on GUIDO Music Notation* (dissertation, Darmstadt, 2002), §4.5, extends Hegazy and Gourlay's line breaking to the filling of pages. Of its three aims, systems neither too tight nor too loose, pages all filled, the last included, and page turns at musically sensible places, it calls the third "far from being solved by any automatic system for music notation".
- **LilyPond**'s page-turn breaker allows a turn at a rest of at least a given written length, a whole note by default, whatever the tempo (`lily/page-turn-engraver.cc`). It chooses among these turns by dynamic programming; each stretch between two of them is laid out by itself, on estimated heights, and may leave a page blank (`lily/page-turn-page-breaking.cc`, `lily/constrained-breaking.cc`).
- **Orchestra librarians** ask for time to turn rather than for a method. MOLA: "It is preferable for a multi-measure rest to be at the end of a page." The New Zealand Symphony Orchestra: "Aim for page turns in multi-rests where possible – front covers, blank pages and blank half pages are all acceptable to achieve good page turns".

What is specific to Ooloi is that systems, pages and turns are chosen in one optimisation that is exact for its cost, on the real heights of the systems, and that it follows every edit.

### Shortest Paths Evaluated Lazily

A part's pages are a shortest path whose steps, the pages, are too costly to work out all of. Two ideas from shortest-path problems make the search:

- **Lazy evaluation.** Dellin and Srinivasa ([ICAPS 2016](https://arxiv.org/abs/1603.03490)): the best path is chosen on estimates that are never too high, only its steps are worked out, and the choice is made again until the best path holds no estimate. The search for a part works out the steps of every path that is nearly as good at the same time, so that a few rounds are enough and every core has work.
- **A price on a shared resource.** Handler and Zang (*Networks* 1980): a limit that ties a path's steps together is replaced by a price for each unit used, which gives a bound from below by ordinary shortest paths (a Lagrangian relaxation). In a part, the resource is the room on a page.

## Consequences

### Positive

- **Parts that can be turned.** 97% of the turns in the parts measured have two seconds of rest or more, against 13% when turns are left out of account.
- **The spacing is kept.** Nine systems in ten have `r` within 0.24 of 0, against 0.20 when turns are left out of account.
- **Exact, and the same for everyone.** The layout is a function of the piece, whatever the computer, the number of cores or the order of the edits.
- **Quick enough to follow every edit**, however long the part is.
- **Everything is weighed on one scale.** Systems, pages, turns and blank pages are paid for in the same units, so any weight can be judged as so much stretching of one system.

### Negative

- **More systems are built than used**, 15 to 19 for each one the first time. One stave makes them cheap; a score's many staves would not.
- **Parts grow a little longer**: 4% more pages with music, and one blank page to every fifteen of them.
- **More is saved**: 0.7 MB for a part of about twenty pages.
- **Scores and parts are broken in two ways**, and both have to be kept right.
- **The search is intricate.** It is fast because it leaves almost everything undone, and every reason to leave something undone must hold. The test against every possible layout is what guards it, and it is run whenever the search changes.

### Neutral

- **An edit can move systems and pages anywhere in the part**, as the best layout of the whole can change with any of its measures.

## Open Items

| Item | Question | Settled by |
| --- | --- | --- |
| T1: Distances in a part | The natural and the least distance between a part's systems are settled ([What the Pages of a Part Cost](#what-the-pages-of-a-part-cost)). Open is the clearance, 1 stave space in the measurements above | The plates |
| T2: The reach of what spans notes | How far beyond its notes each kind may reach. The measurements above allow 2 stave spaces more than drawn, above and below | The rules for beams, slurs, hairpins and tuplet brackets |
| T3: Very few systems on a page | How far apart they may be drawn, as in a part or a movement too short to fill a page | Settled: twice as far as is natural, unless the user sets another limit ([How Far a Page Is Opened](#how-far-a-page-is-opened)) |
| T4: Four seconds | Whether that is where "V.S." is no longer needed, and whether it differs between instruments | Players |
| T5: Parts with several staves | The formulas for a page whose systems have several staves, as the harp's: how the room between a system's staves and the room between systems share it, and what it costs. Those above are for one stave | With the distances in scores |
| T6: Players who can turn while they play | Whether a turn costs less at the keyboard, and where two players share a stand | Players |
| T7: Pages that differ | Insets at any place but the first system's, left-hand and right-hand pages of different heights, a heading on the first page | With the page definition of [ADR-0037 §Variable System Widths](0037-Measure-Distribution-Optimization.md#variable-system-widths) |
| T8: What the user has fixed | Locks to a place, and page breaks set by hand | With [ADR-0037 §Editorial Control Mechanisms](0037-Measure-Distribution-Optimization.md#editorial-control-mechanisms) |
| T9: A repeat that goes back over a turn | Whether the turn back has a cost of its own | Players |
| T10: Settings | Which of the weights the user can change, besides the distances, the limit `S` and the number of staves `N`, and what the setting for the per-system penalty does in a part, where the number of systems is no aim | The workbench |
| T11: Where the findings are held | What has been found out when a search ends depends on timing, so two pieces with the same music can hold different findings. Neither a comparison of two pieces nor change detection may count that as a difference | The implementation, with [ADR-0052](0052-Change-Detection-and-Event-Generation.md) |
| T12: A turn without enough rest | What the user is told, and whether Ooloi writes "V.S." by itself | The interface's design |

## References

### Related ADRs

- [ADR-0037: Measure Distribution Optimization](0037-Measure-Distribution-Optimization.md): the cost of a system, the tolerance, tie-breaking, the floating-point filter, and how scores are broken
- [ADR-0028: Hierarchical Rendering Pipeline](0028-Hierarchical-Rendering-Pipeline.md): the stages, the shared pool, cancelling and stale marks
- [ADR-0055: Horizontal Spacing](0055-Horizontal-Spacing.md): the widths and springs the systems are made of
- [ADR-0059: Instruments: Names, Brackets, Braces, and Barlines](0059-Instruments-Names-Brackets-Braces-and-Barlines.md): what a part is, and where a movement ends
- [ADR-0052: Change Detection and Event Generation](0052-Change-Detection-and-Event-Generation.md): what counts as a change to a piece

### External References

- MOLA, *Guidelines for Music Preparation* (Major Orchestra Librarians' Association, mola-inc.org)
- New Zealand Symphony Orchestra, [*Score and Parts Preparation Guidelines*](https://assets.sounz.org.nz/sites/default/files/2024-02/Score-and-Parts-Preparation-Guidelines.pdf)
- Renz, K. *Algorithms and Data Structures for a Music Notation System based on GUIDO Music Notation*, dissertation, Technische Universität Darmstadt, 2002, <https://guido.grame.fr/papers/kai_renz_diss.pdf>
- Dellin, C. and Srinivasa, S. "A Unifying Formalism for Shortest Path Problems with Expensive Edge Evaluations via Lazy Best-First Search over Paths with Edge Selectors", *Proceedings of ICAPS* 2016, pp. 459–467, <https://arxiv.org/abs/1603.03490>
- Handler, G. and Zang, I. "A dual algorithm for the constrained shortest path problem", *Networks* 10 (1980), pp. 293–309
- LilyPond source, master branch: [`lily/page-turn-engraver.cc`](https://gitlab.com/lilypond/lilypond/-/blob/master/lily/page-turn-engraver.cc), [`lily/page-turn-page-breaking.cc`](https://gitlab.com/lilypond/lilypond/-/blob/master/lily/page-turn-page-breaking.cc)
- The parts measured: [Hauptstimme](https://github.com/MarkGotham/Hauptstimme) (MIT) and [OpenScore String Quartets](https://github.com/OpenScore/StringQuartets) (CC0)
