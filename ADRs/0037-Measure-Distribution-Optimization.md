# ADR-0037: Measure Distribution Optimization

## Status

Accepted

## Table of Contents
- [Context](#context)
  - [Problem Statement](#problem-statement)
  - [Architectural Reduction](#architectural-reduction)
  - [What "Optimal" Means](#what-optimal-means)
  - [Optimization Characterization](#optimization-characterization)
  - [Calibrating the Adjustment Ratio](#calibrating-the-adjustment-ratio)
- [Decision](#decision)
  - [Architectural Position](#architectural-position)
  - [Interface Contract](#interface-contract)
  - [Gaps as Springs](#gaps-as-springs)
  - [Constraints Spanning Several Columns](#constraints-spanning-several-columns)
  - [Ideal Width Semantics](#ideal-width-semantics)
  - [The Gutter: System-Start Width Delta](#the-gutter-system-start-width-delta)
  - [The Preamble: System-Start Clef and Key Signature Width](#the-preamble-system-start-clef-and-key-signature-width)
  - [The Postamble: System-End Width](#the-postamble-system-end-width)
  - [Width Allocation: Applying the Adjustment Ratio](#width-allocation-applying-the-adjustment-ratio)
  - [Variable System Widths](#variable-system-widths)
  - [Alternative: Asymmetric Cost Optimization](#alternative-asymmetric-cost-optimization)
  - [Page Breaking: Second Pass (Stage 6)](#page-breaking-second-pass-stage-6)
  - [Editorial Control Mechanisms](#editorial-control-mechanisms)
- [Protecting the Closed Semantic Model](#protecting-the-closed-semantic-model)
  - [The Problem This Solves](#the-problem-this-solves)
  - [How Complete Information Enables Optimality](#how-complete-information-enables-optimality)
  - [Semantic vs Graphical Content](#semantic-vs-graphical-content)
  - [Why This Matters](#why-this-matters)
  - [Enabling User Control](#enabling-user-control)
- [Stability Guarantees](#stability-guarantees)
  - [Stage Boundary Enforcement](#stage-boundary-enforcement)
  - [Connecting Element Adaptation](#connecting-element-adaptation)
  - [Deterministic Tie-Breaking](#deterministic-tie-breaking)
  - [Layout Is a Function of the Piece](#layout-is-a-function-of-the-piece)
  - [Caching and Incremental Recompute](#caching-and-incremental-recompute)
- [Extensions](#extensions)
  - [Evaluation Criteria](#evaluation-criteria)
  - [Exact Re-optimisation After an Edit](#exact-re-optimisation-after-an-edit)
  - [Stability Term](#stability-term)
  - [Frozen Systems](#frozen-systems)
  - [Consistency Between Adjacent Systems](#consistency-between-adjacent-systems)
  - [Ending Classes and Looseness](#ending-classes-and-looseness)
  - [Fitting Rules](#fitting-rules)
  - [Feasibility](#feasibility)
  - [End-of-System Width](#end-of-system-width)
  - [Joint System and Page Breaking](#joint-system-and-page-breaking)
- [Implementation](#implementation)
  - [Core Dynamic Programming Structure (Stage 3)](#core-dynamic-programming-structure-stage-3)
  - [Solving for the Adjustment Ratio](#solving-for-the-adjustment-ratio)
  - [Segment Cost Computation](#segment-cost-computation)
  - [Width Allocation Implementation](#width-allocation-implementation)
  - [Break Reconstruction](#break-reconstruction)
  - [Key Implementation Notes](#key-implementation-notes)
  - [Floating-Point Filters: Fast Comparisons, Exact Decisions](#floating-point-filters-fast-comparisons-exact-decisions)
- [Relationship to Knuth-Plass](#relationship-to-knuth-plass)
- [Prior Art](#prior-art)
  - [Optimal Breaking by Dynamic Programming](#optimal-breaking-by-dynamic-programming)
  - [The Space Model](#the-space-model)
  - [The Spring Model](#the-spring-model)
  - [Comparison](#comparison)
  - [What Is Specific to Ooloi](#what-is-specific-to-ooloi)
- [Consequences](#consequences)
  - [Design Principle: No Engraving Rules After Stage 2](#design-principle-no-engraving-rules-after-stage-2)
- [References](#references)

## Context

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      Six-Stage Rendering Pipeline                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Stage 1 (Fan-out)     Stage 2 (Fan-in)                                 │
│  ┌──────────────┐      ┌──────────────┐                                 │
│  │ Atom Form.   │      │   Vertical   │                                 │
│  │ & Collision  │─────▶│Reconciliation│                                 │
│  │  (parallel)  │      │              │                                 │
│  └──────────────┘      └──────────────┘                                 │
│         │                     │                                         │
│         │              stack interiors,                                 │
│         │              three records per barline                        │
│         ▼                     ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │               Stage 3: SYSTEM BREAKING (Single)                 │    │
│  │                                                                 │    │
│  │   Input: N stack interiors, N + 1 barlines with                 │    │
│  │          records mid, end and start, all ratios                 │    │
│  │                                                                 │    │
│  │   ┌─────────────────┐                                           │    │
│  │   │  System Break   │                                           │    │
│  │   │     DP O(N²)    │                                           │    │
│  │   └─────────────────┘                                           │    │
│  │            │                                                    │    │
│  │            ▼                                                    │    │
│  │   ┌────────────────────────────────────────────────────┐        │    │
│  │   │       Adjustment Ratio per System                  │        │    │
│  │   │   avail = sys_width - fixed(s,t)                   │        │    │
│  │   │                     (start[s] ... end[t])          │        │    │
│  │   │   r solves Σ g_j(r) = avail                        │        │    │
│  │   └────────────────────────────────────────────────────┘        │    │
│  │                                                                 │    │
│  │   Output: System breaks + adjustment ratios                     │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                    │                                    │
│                                    ▼                                    │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  Stage 4: ATOM POSITIONING (Fan-out per Measure)                │    │
│  │  Fill each system's width through its gaps' springs             │    │
│  │  at a ratio r′ of its own; r and the breaks unchanged           │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                    │                                    │
│                                    ▼                                    │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  Stage 5: SPANNERS & MARGINS (Fan-out per Musician)             │    │
│  │  Connecting elements + margins, compute system heights          │    │
│  │  Draws courtesy accidentals, continuations into the start form  │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                    │                                    │
│                                    ▼                                    │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  Stage 6: PAGE BREAKING (Single)                                │    │
│  │  DP O(S²) over systems using actual heights from Stage 5;       │    │
│  │  a score's cost function is not yet specified; in a part,       │    │
│  │  systems, pages and turns are chosen together (ADR-0060)        │    │
│  │  Output: Final page breaks, layout FINAL                        │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Problem Statement

Given a musical score with N measures and M staves, the system must distribute N measure stacks (where each stack represents the vertical alignment of M staves at a single temporal position) across systems and pages.

**Input constraints per stack**:
- Its column gaps, each a spring with an ideal width `w_j`, from the durations, and a blocking width `b_j`, the distance at which the atoms on either side would collide; `b_j` may exceed `w_j` (see [Gaps as Springs](#gaps-as-springs))
- `min_width`: Hard lower bound from collision detection, `Σ b_j` (atoms cannot overlap)
- `ideal_width`: Target spacing based on musical density and conventional engraving practice, `Σ w_j`
- Barline records: what each barline adds where no break falls there, where a system ends there and where a system starts there, the preamble and postamble among them as rigid blocks ([ADR-0058](0058-Variants-at-a-Break.md))
- Cost model: the badness of each system's adjustment ratio, combined into demerits (Knuth–Plass; see the segment cost model below)

**Distribution constraints**:
- System capacity: the width of each system's place ([Variable System Widths](#variable-system-widths))
- Page capacity: Fixed maximum height per page (number of systems)
- Stack atomicity: Measure stacks cannot be subdivided

**Explicit exclusions**:
Connecting elements (ties, slurs, hairpins, beams, glissandi, ottava lines) do not participate in the distribution optimization. They are computed in Stage 5 after positions are finalized, and adapt to the determined geometry.

**Objective**:
Minimize total demerits — each system's cost, derived from how far it is stretched or compressed from its ideal proportions, measured against how far it can be — while satisfying capacity constraints. The intent is that minimizing total demerits produces layouts perceived as stable and professionally typeset.

**Architectural thesis**:
Taken as a whole, the measure distribution problem couples vertical alignment, horizontal spacing, system breaks, page breaks, and connecting element geometry into a single optimization. Ooloi's staged pipeline architecture decouples these concerns, collapsing the distribution problem into a form solvable by known algorithms (specifically, Knuth-Plass style dynamic programming). The algorithm is not new, and optimal breaking by dynamic programming has been applied to music before (see [Prior Art](#prior-art)); this ADR specifies how Ooloi's pipeline reduces its own problem to that form.

### Architectural Reduction

The apparent computational difficulty of music layout arises from coupling between multiple simultaneous concerns:

- Vertical alignment across staves (O(M²) per temporal position)
- Horizontal spacing within measures (dependent on symbol collisions)
- System and page distribution (combinatorial choices)
- Connecting element geometry (dependent on final positions)

Ooloi's pipeline architecture **decouples these concerns through staged computation**:

**Stage 1-2: Vertical Coordination**
Parallel collision detection produces measure stack metrics. Each of N stacks emerges with its column gaps as springs, an ideal and a blocking width for each. Stage 2 reduces each stack to its interior and each barline to its three records, each a few sums and a short list of prestretched gaps ([Interface Contract](#interface-contract), [ADR-0058](0058-Variants-at-a-Break.md)).

**Stage 1 is width-complete**: It computes all horizontal space requirements for atoms, including lyrics, dynamics, articulations, and fixed-size anchors for spanners (e.g., "sffzpp<" letters, minimum crescendo wedge width). Stage 1 cannot compute full spanner geometry (that depends on final positions from Stage 4), but it must include all horizontal space the atom requires, including spanner attachment points. It supplies these requirements as geometry, contours and declared constraints; Stage 2 forms the widths from them ([ADR-0055](0055-Horizontal-Spacing.md#stages-1-and-2)).

**Stage 5 is height-complete**: After Stage 4 positions atoms, Stage 5 computes connecting element geometry and determines final vertical extent. System heights are definitive after Stage 5.

The vertical alignment problem is solved completely before distribution begins. This reduction is enabled by:
- Immutable data structures eliminating race conditions during parallel processing
- Rational arithmetic preserving exact proportions without floating-point accumulation
- STM coordination ensuring atomic reads of hierarchical musical structure

**Stage 3: System Breaking**
With vertical coordination complete, the problem reduces to:
- A 1-dimensional sequence of N stack interiors and N + 1 barlines' records, each a few sums (fixed width, minimum, natural width, ordinary ideal) and its prestretched gaps
- Each system's sums taken over its records, `start[s]`, its stacks' interiors, the mids of its inner barlines and `end[t]`, before the springs are fitted
- Capacity-constrained segmentation into systems using Knuth-Plass DP
- Cost function on each system's adjustment ratio (badness and demerits)
- No feedback from geometry to distribution logic
- Output: System break decisions and the adjustment ratio of each system

**Stage 4: Atom Positioning**
Fills each system's width through the springs of its gaps, positioning atoms at their actual coordinates, at a ratio of its own that fills exactly the width Stage 3 priced: under compression in proportion to the gaps' ideal widths, and under stretching through their stretch weights ([Width Allocation](#width-allocation-applying-the-adjustment-ratio)). Non-connecting visual elements (noteheads, accidentals, dynamics) are positioned from the resulting gap widths. These elements do not influence distribution.

**Stage 5: Spanners and Margins**
Ties, slurs, and spanning attachments compute geometry based on finalized atom positions from Stage 4. They adapt to the determined layout rather than influencing it. At a system start, Stage 5 draws courtesy accidentals and tie and glissando continuations into the room the leading gap's system-start form reserved ([ADR-0058](0058-Variants-at-a-Break.md#stages-4-and-5)). Determines actual system heights from vertical extent of connecting elements.

**Stage 6: Page Breaking**
In a score, a dynamic programme over the system sequence, using actual system heights from Stage 5; its cost function is not yet specified. In a part, the systems, the pages and the page turns are chosen together ([ADR-0060](0060-Page-Turns-in-Parts.md)). Produces final page breaks, completing the layout.

**Why this is architectural, not algorithmic**:
The reduction does not emerge from clever optimization techniques. It emerges from:
- Immutability preventing cascading state updates during iteration
- Semantic determinism (pitch identity, temporal ordering, accidental logic) established before layout begins
- Explicit stage boundaries preventing premature coupling
- Rational arithmetic eliminating error accumulation that would destabilize convergence

The result: the distribution problem becomes solvable by straightforward dynamic programming, whose result is guaranteed optimal for its cost function, given its inputs. The algorithm is not novel (see [Prior Art](#prior-art)).

### What "Optimal" Means

In this ADR, *optimal* always means minimal total demerits under the segment cost model specified below — badness of each system's adjustment ratio, the per-system penalty and the breakpoint penalties from `break-penalty-fn`, with the parameters in force — given the metrics Stages 1–2 supply. It is a statement about that cost function and those inputs, not about layout quality in any wider sense: a different cost function, or different upstream metrics, would have a different optimum. Where no casting off fits the page, it means least total overshoot first, then least demerits ([Feasibility](#feasibility)).

### Optimization Characterization

The distribution problem exhibits structure that admits polynomial-time exact optimization of the reduced subproblem:

**Discrete break selection**:
Dynamic programming over the sequence of N measure stacks determines optimal system break points. For each potential break location, the algorithm evaluates whether remaining measures fit within capacity (after the fixed widths of the system's records) and computes the resulting demerits. Optimal substructure holds: optimal solution for measures 1..k combined with optimal solution for measures k+1..N yields optimal solution for 1..N (where widths differ by place, for each number of systems before k).

Break selection relies on **separable system costs** and **optimal substructure**, not convexity. The dynamic programming algorithm computes the break configuration of least total cost for the discrete segmentation problem, under the stated cost function and given its inputs.

Complexity: O(N²) for system breaks, O(S²) for a score's page breaks where S = number of systems.

**Continuous width allocation**:
Within each system `[s, t)` determined by break selection, every gap receives the width its spring gives at the system's adjustment ratio `r`: the least value at which the gaps exactly fill the space remaining after the fixed widths of the system's records ([Gaps as Springs](#gaps-as-springs), [ADR-0058](0058-Variants-at-a-Break.md#what-stage-3-receives)):

```
available = system_width - fixed(s, t)
fixed(s, t) = start[s].fixed + Σ interior[i].fixed + Σ mid[k].fixed + end[t].fixed     s ≤ i < t, s < k < t
g_j(r) = max(b_j, w_j + r × k_j)        k_j = σ × w_j when r ≥ 0, max(0, w_j − b⁰_j) when r < 0
r = least r with Σ g_j(r) = available
```

This is not optimization: `Σ g_j` is continuous, piecewise linear and non-decreasing in `r`, and `r` is found exactly. Under stretching, every gap that is free to stretch does so in proportion to its ideal width, so rhythmic proportions are kept among those gaps; a gap held open by an accidental keeps its blocking width until the rest of the system catches up with it. Under compression, every gap gives up the same share of its room above its own minimum `b⁰_j`, the blocking width its atoms set, and a gap that a constraint spanning several columns holds open stops where the constraint binds ([Gaps as Springs](#gaps-as-springs)). These are the springs the breaker prices. How the system's room is shared out is Stage 4's, at a ratio of its own that fills exactly the width priced: under stretching through the gaps' stretch weights, under compression in proportion to their ideal widths, so that a stave's interval compresses as one spring however many columns other staves put inside it, and equal durations evenly spaced at their ideal widths stay so as far as the ink inside them allows. Neither ever changes `r`, the cost or the breaks ([Width Allocation](#width-allocation-applying-the-adjustment-ratio)).

**Segment cost model**:
The cost of a system is Knuth–Plass's. It is judged by its **adjustment ratio** `r`: how far its gaps are stretched or compressed, measured against how far they can go. In the glue model of Knuth and Plass, `r` is one division:

```
r = (available − Σ natural) / Σ stretch     when available ≥ Σ natural   (stretching)
r = (available − Σ natural) / Σ shrink      when available <  Σ natural   (shrinking)
```

Under springs it is the value that solves `Σ g_j(r) = available`, which Hegazy and Gourlay call the fitting force. The two coincide whenever no gap is blocked, raised or prestretched. In the baseline:

- **Shrinking is one division until a raised gap blocks.** Every gap's shrink is its room above its own minimum, `max(0, w_j − b⁰_j)`, so at `r = −1` every gap is at its blocking width. A gap whose blocking width a constraint spanning several columns has raised holds it from its shrinking kink downwards; every other gap reaches its blocking width only at `r = −1` ([Gaps as Springs](#gaps-as-springs)). While `r` stays above the segment's greatest shrinking kink, `r = (available − Σ natural) / Σ shrink`, which is `(available − Σ natural) / (Σ natural − Σ min)` where no gap is raised, from prefix sums; below it, the kinks are walked in order, downwards ([Solving for the Adjustment Ratio](#solving-for-the-adjustment-ratio)). `r = −1` is exactly `available = Σ min`, the system's collision limit, so Knuth–Plass's condition `r ≥ −1` is the feasibility condition `Σ min ≤ available` ([Feasibility](#feasibility)).
- **Stretching is one division until a prestretched gap starts to stretch.** Every ordinary gap (`b_j ≤ w_j`) stretches by `σ × w_j` per unit of `r` from `r = 0`. A prestretched gap holds its blocking width until `r` reaches its kink, `(b_j − w_j) / (σ × w_j)`, and stretches from there. While `r` stays below the segment's smallest kink, `r = (available − Σ natural) / (σ × Σ ordinary ideal)`; beyond it, the kinks are walked in order ([Solving for the Adjustment Ratio](#solving-for-the-adjustment-ratio)).

`r` is negative under compression and positive under stretching. It depends on the segment alone, so the DP stays exact.

The **badness** of the system is a function of `r` alone, not weighted by content:

```
b(r) = min(b_max, c × |r|^e)
```

Its **demerits** combine badness with a per-system penalty `l` and the penalty `p` of the break that ends it:

```
d = (l + b)² + p²      when p > 0
d = (l + b)² − p²      when p < 0
d = (l + b)²           when p = 0, and for a forced break
```

`l` is added to every system, so each additional system costs at least `l²`: the model favours fewer systems. Squaring a cubic badness makes a system's demerits grow roughly with the sixth power of `r`, so the DP strongly avoids a single very bad system, preferring to spread adjustment across several. A forced break adds no penalty term: it restricts which systems are candidates ([Editorial Control Mechanisms](#editorial-control-mechanisms)), and is never priced. The DP minimises total demerits.

**Tolerance**: an optional bound on badness. A segment whose badness exceeds it is treated as infeasible. Where that leaves part of the problem, the whole sequence or a part between locks, with no segmentation at all, the tolerance is not applied to that part, which is then broken at least demerits over the segments with `r ≥ −1`. A frozen system, a part with a single segmentation, is the simplest case ([Frozen Systems](#frozen-systems)). A part with no segmentation even then, because its measures cannot fit the places it has at any `r ≥ −1`, is broken with overshoot ([Feasibility](#feasibility)).

**Why the badness of `r`**: the adjustment ratio is what a reader sees — how far a system is stretched or compressed, measured against how far it can go. A cost weighted by content, such as `Σ (actual_i − ideal_i)²`, which with every gap stretched in proportion is `(σ × r)² × Σ ideal_i²`, makes two systems with the same adjustment ratio cost differently according to how their content is divided into measures: the same music in more, shorter measures has a smaller `Σ ideal_i²` and so costs less at the same stretch. That difference has no musical justification.

**Parameters**: the badness coefficient `c`, exponent `e`, cap `b_max`, per-system penalty `l`, tolerance and stretchability `σ` are parameters. The values of the first five are those of TeX's implementation of Knuth–Plass: `c = 100`, `e = 3` (badness "a reasonably close approximation to 100(t/s)³"), `b_max = 10000` ("infinitely bad"), `l = 10` (plain TeX's `\linepenalty`) and tolerance 200 (plain TeX's `\tolerance`). `σ` is `1/2` ([Calibrating the Adjustment Ratio](#calibrating-the-adjustment-ratio)). TeX's constants are meaningful only under that calibration.

**Two of the six are settings of the piece**, the tolerance and the per-system penalty `l` ([ADR-0016](0016-Settings.md#spacing)): how loose a system may be, and how strongly fewer systems are preferred, are the user's to say. The other four are constants, since what a user could want from them the two settings already give:

- The coefficient `c` only sets the scale of the others: multiplying it by any factor chooses the same breaks as dividing the tolerance, `l`, the cap and every break penalty by that factor.
- The exponent `e` fixes what the tolerance means: at 3, a tolerance of 200 is `r = 1.26`.
- The cap `b_max` is reached at `r = 4.64`, beyond any tolerance the setting allows.
- The stretchability `σ` is the scale stretching is measured on. Where the breaks stay the same it moves no note.

`c`, `e` and `b_max` stay TeX's. The empirical validation decides the defaults of the two settings, and the value of `σ` ([Evaluation Criteria](#evaluation-criteria)).

**Exact arithmetic**: `σ` and every ideal and blocking width are rationals, and so is every kink; `r` is the solution of a linear equation on one piece of a piecewise-linear function, so it is exact. Demerits are exact rationals — with `e = 3`, of degree six in `r` — and are still O(1) per segment. Any approximation, for example of a non-integer exponent, must be deterministic, so that every platform computes identical demerits.

**Additive separable cost model**:
- **System-level cost**: each system's demerits depend only on its own adjustment ratio and the penalty of its break — that is, on the segment alone. The `min` value participates in feasibility checking; the fixed widths of the system's records determine the available space, and through it `r`; none of them enters the cost otherwise.
- **DP operates on system-level cost units**: the dynamic programming algorithm sums per-system demerits to compute the total.

This separability enables independent evaluation of candidate break points during dynamic programming.

**Page breaking: Second-order segmentation**:
In a score, page breaking is treated as a **second segmentation pass over the system sequence, never interleaved with system breaking**. After optimal system breaks are determined, page breaks are computed independently by a second dynamic programme over the system sequence, whose cost function is not yet specified. The two are separate because page breaking needs actual system heights, which exist only once Stage 5 has built the systems; optimising both together would have to work from estimated heights (see [ADR-0028 §Trade-offs](0028-Hierarchical-Rendering-Pipeline.md#trade-offs)). In a part the two are one optimisation, which has the systems built whose heights it needs ([ADR-0060](0060-Page-Turns-in-Parts.md)).

**Deterministic outcomes**:
Given identical input (measure stacks with their bounds, system/page capacities), the algorithm produces identical output. This determinism arises from:
- Rational arithmetic (no floating-point nondeterminism)
- Immutable data structures (no timing-dependent state)
- Deterministic tie-breaking: equal costs are resolved by a secondary cost that differs for any two configurations (see [Deterministic Tie-Breaking](#deterministic-tie-breaking))
- Closed-form allocation: each system's adjustment ratio is the exact solution of a piecewise-linear equation (no iterative solver convergence)

**Path independence**: the layout depends on the piece alone, its music and its layout data, never on the sequence of edits by which the piece was reached. An edit can therefore move breaks anywhere between the locks around it, before the edit as well as after it, whenever it changes the optimum. See [Layout Is a Function of the Piece](#layout-is-a-function-of-the-piece).

### Calibrating the Adjustment Ratio

TeX's constants assume that the adjustment ratio `r` is measured against the limits of the glue. `r = −1` is the tightest line TeX permits, because glue cannot shrink beyond its shrinkability; at `r = 1` a line's glue is stretched by its full stretchability, with badness 100. If a gap's stretch and shrink both equalled its natural width, `r` would measure a deviation from the ideal rather than from those limits, and the constants would lose their meaning:

- **Compression would be nearly free.** A system at its collision limit with its gaps at 80% of their ideal widths would have `r = −0.2` and badness 0.8, which TeX's scale calls nearly perfect.
- **Tolerance 200 would admit about 126% stretch**: it bounds `100 × |r|³` by 200, so `|r| ≤ 1.26`.
- **The per-system penalty would dominate.** `l = 10` contributes at least `l² = 100` per system, while badness stays below 1 up to a deviation of about 21%. The DP would chiefly minimise the number of systems. With content spread evenly over systems of one width, it would compress systems by up to about 18% at about 10 systems, and about 15% at about 30, rather than add one.

The calibration gives `r` its meaning at both ends, and TeX's constants (`c`, `e`, `b_max`, `l` and the tolerance) are meaningful only under it:

- **Shrinking**: each gap's shrink is its room above its own minimum, `max(0, w_j − b⁰_j)`, so `r = −1` is where every gap is at its blocking width: the system's collision limit. A gap a constraint has raised gets there sooner and holds it. Knuth–Plass's limit on shrinking and this ADR's feasibility condition are then the same point.
- **Stretching**: stretch has no collision limit, so its scale is a parameter, the stretchability `σ`: each ordinary gap's stretch is `σ × w_j`. The documented starting point is `σ = 1/2`. A system whose gaps are all free to stretch then reaches `r = 1`, with badness 100, at one and a half times its ideal width: the same badness as a system at its collision limit. Tolerance 200 admits stretch up to about 63%. A prestretched gap contributes to the stretch only once `r` has passed its kink. No engraving source fixes the value of `σ`: it is where the documented constants start, and the empirical validation decides it ([Evaluation Criteria](#evaluation-criteria)).

**Kinks beyond the tolerance.** At tolerance 200, the documented starting point, no system chosen within the tolerance has `r` above about 1.26, so a prestretched gap is released in such a system only if its kink lies below that: with `σ = 1/2`, only if its blocking width is less than about 1.63 times its ideal width. Two kinds of system are not bound by the tolerance and can stretch further: a frozen system ([Frozen Systems](#frozen-systems)), and a system of a part broken without the tolerance because no segmentation of the part met it ([Optimization Characterization](#optimization-characterization)). Take a run of beamed thirty-seconds at about one height, with an eighth as the anchoring duration and the duration table at LilyPond's values ([ADR-0055 H1](0055-Horizontal-Spacing.md#h1-the-duration-table)), which give a thirty-second an ideal width of 1.5. Before a note carrying a double flat, Bravura's widths (black notehead 1.18, double flat 1.644) give a blocking width of 2.824 plus the clearance between the notehead and the accidental, and the accidental's least distance from its own notehead ([ADR-0055 H22](0055-Horizontal-Spacing.md#h22-minimum-forms)). The kink is then about 1.77 with both at 0 and 2.30 with both at 0.2, a provisional value, so such a gap is never released. With the same provisional values the gaps before a flat (1.31) and a sharp (1.44) are not released either; only the gap before a natural (1.00) is. Which gaps stay packed depends on the anchoring duration and the table ([ADR-0055 H2](0055-Horizontal-Spacing.md#h2-the-anchoring-duration), [H8](0055-Horizontal-Spacing.md#h8-very-short-values-under-stretching)).

How the calibration applies under the alternative fitting rules is stated under [Fitting Rules](#fitting-rules).

**The stretch weights and proportional placement leave the calibration alone.** The stretch weights decide which gaps take a stretched system's room, and proportional placement how a compressed system's room is shared; both act in Stage 4 on the room the breaker has already priced ([ADR-0055](0055-Horizontal-Spacing.md#the-stretch-weight), [Width Allocation](#width-allocation-applying-the-adjustment-ratio)). They never change `r`, the cost or the breaks, so `σ`, the tolerance and TeX's constants keep the meanings above, and none of them has to be moved with them. Placing a compressed system in proportion while pricing it so would not: a system whose gaps' blocking widths lay at 80% of their ideal widths would reach its collision limit at `r = −0.2`, the first case above.

## Decision

### Architectural Position

Measure distribution optimization (system breaking) is Stage 3 of the hierarchical rendering pipeline ([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md)). It receives measure stack metrics from Stages 1-2 and produces system break decisions and an adjustment ratio per system; Stage 4 positions the atoms in the width that ratio prices, at a ratio of its own.

The algorithm implements **capacity-constrained segmentation with spring-based width allocation**:
1. Dynamic programming (Stage 3) determines optimal system break points, reading every barline's records, which hold what a system start, a system end and a barline inside a system add ([ADR-0058](0058-Variants-at-a-Break.md))
2. Each system's adjustment ratio is solved exactly from its gaps' springs within the available space (after the fixed widths of its records)
3. Atom positioning (Stage 4) fills each system through its gaps' springs to compute actual positions, under stretching with the room shared out through the gaps' stretch weights
4. System heights (Stage 5) are computed from final geometry
5. Page breaking (Stage 6) is, in a score, a second dynamic programme, over systems with actual heights, whose cost function is not yet specified; in a part, systems and pages are chosen together ([ADR-0060](0060-Page-Turns-in-Parts.md))

### Interface Contract

```clojure
;; Input from Stages 1-2 (specified by ADR-0055 and ADR-0058):
{:stacks   [{:interior record} ...]                         ;; stacks 0 … N−1
 :barlines [{:mid record :end record :start record} ...]}   ;; barlines 0 … N: barline k stands before stack k
;; barline 0 has only :start, barline N only :end

;; From the layout and its pages (Variable System Widths), in stave spaces:
{:width w                ;; the width between the margins, a place's where it has no inset
 :place-widths {p w}}    ;; the width of each place with an inset, numbered from the top
;; and the layout's locks, {measure place}

;; A record: what its material adds to a system. Its springs are column gaps,
;; each gap j a spring with ideal width w_j and blocking width b_j (see Gaps
;; as Springs):
{:fixed ratio                 ;; rigid blocks, rows and fixed space
 :min ratio                   ;; Σ b_j: collision floor of its springs
 :natural ratio               ;; Σ max(w_j, b_j): width at r = 0
 :ordinary-ideal ratio        ;; Σ w_j over gaps with b_j ≤ w_j: what stretches from r = 0
 :prestretched [[w b] ...]    ;; gaps with b_j > w_j, as [ideal blocking] pairs
 :raised [[w b b0] ...]}      ;; gaps with b⁰_j < b_j ≤ w_j, as [ideal blocking own-blocking]

;; Output:
{:breaks [break-positions]    ;; Vector of indices where systems start
 :ratios [r ...]              ;; Adjustment ratio of each system (ratio)
 :places [p ...]              ;; The place of each system
 :cost total-demerits}        ;; Total demerits (ratio)
```

**Width component semantics**:

- `:fixed` — fixed space that never scales: rigid blocks (the preamble, from [ADR-0058](0058-Variants-at-a-Break.md#the-preamble-table)'s preamble table, and the postamble), the rows after a barline or a preamble, and what only a barline inside a system has; fixed space within a stack, a barline's thickness among it, is a gap of zero ideal width among the springs ([ADR-0055](0055-Horizontal-Spacing.md#atoms-and-contours))
- `:min` — the collision floor of the record's springs: the sum of its gaps' blocking widths
- `:natural` — the width of its springs at `r = 0`: each gap at its ideal width, or at its blocking width where that is larger
- `:ordinary-ideal` — the ideal width of the gaps that are free to stretch from `r = 0`
- `:prestretched` — the gaps whose blocking width exceeds their ideal width, typically a short note followed by one carrying an accidental; Stage 3 derives their kinks from `σ`
- `:raised` — the ordinary gaps whose blocking width a constraint spanning several columns has raised above their own; Stage 3 derives their shrinking kinks from them ([Constraints Spanning Several Columns](#constraints-spanning-several-columns))

**What each record holds** ([ADR-0058](0058-Variants-at-a-Break.md#every-barline-is-a-discretionary-break)):

- `interior[i]` — everything from stack `i`'s first column to its closing barline, which it owns in the form the barline takes at a system's end; the same in every layout
- `mid[k]` — stack `k`'s leading gap in its mid-system form, with any key or time change before its first note, a key change with its cancellation naturals, and what only a barline inside a system has: the start part of a barline that starts a section at the boundary, of a combined repeat `:||:` or a start repeat among them ([ADR-0055 §Barlines](0055-Horizontal-Spacing.md#barlines)), after any key or time change taking effect there, or before it where a setting keeps a repeat whole
- `end[k]` — the postamble block, for the changes taking effect at stack `k`
- `start[k]` — the preamble block, the row after it, and stack `k`'s leading gap in its system-start form, measured from the block's right edge

A system of stacks `[s, t)` takes `start[s] + Σ interior[i] + Σ mid[k] + end[t]`, over `s ≤ i < t` and `s < k < t`: the whole contract between Stage 2 and Stage 3 ([ADR-0058](0058-Variants-at-a-Break.md#what-stage-3-receives)).

Stage 4 needs every gap's `w_j` and `b_j`, and its stretch weight `s_j` ([ADR-0055](0055-Horizontal-Spacing.md#the-stretch-weight)), not only the records' sums; they stay cached with the stack (see [Caching and Incremental Recompute](#caching-and-incremental-recompute)).

**Preconditions** (guaranteed by upstream stages):
- Every interior's ideal width, its `:ordinary-ideal` and the ideal widths of its prestretched pairs together, must be positive (so every segment can stretch)
- Every interior's `:min` must be positive
- Each record is consistent with its gaps: `:natural = :min + Σ max(0, w_j − b_j)`
- Every prestretched pair has `0 ≤ w < b`; a pair with `w = 0` is fixed space, which never stretches
- Every raised triple has `0 ≤ b0 < b ≤ w`, and its gap is counted in `:ordinary-ideal`
- A record's sums are non-negative, except for the corrections of [ADR-0058](0058-Variants-at-a-Break.md#break-forms-of-constraints-across-a-barline) V5
- Barline 0 has only `:start`, and barline N only `:end`, which is empty

No feasible segmentation need exist: where none does, the systems that cannot fit overshoot their places ([Feasibility](#feasibility)).

The computation of these values by Stages 1 and 2 is specified by [ADR-0055: Horizontal Spacing](0055-Horizontal-Spacing.md) and [ADR-0058: Variants at a Break](0058-Variants-at-a-Break.md). If preconditions are violated, behavior is undefined.

Every gap has the same stretchability `σ`. A stretchability per class of gap, which [ADR-0055 H11](0055-Horizontal-Spacing.md#h11-elasticity-by-gap-class) leaves open, would change this interface: each prestretched pair would carry its own `σ`, and `:ordinary-ideal` would become `Σ σ_j × w_j` over the ordinary gaps.

### Gaps as Springs

Every column gap in a measure stack is a spring in the sense of Hegazy and Gourlay (see [The Spring Model](#the-spring-model)). The springs attach to the origins of the atoms on either side, not to their outer edges, because what the eye measures is the distance from one note to the next; the atoms themselves are boxes that cannot pass through each other. A gap `j` has:

- an **ideal width** `w_j`, the distance between atom origins that the durations call for (Stages 1–2);
- a **blocking width** `b_j`, the distance at which the atoms on either side would collide, the largest such distance over the stack's staves (Stages 1–2), or more, where a constraint spanning several columns has raised it ([Constraints Spanning Several Columns](#constraints-spanning-several-columns)); its **own blocking width** `b⁰_j` is the atoms' alone, and is `b_j` wherever no constraint has raised it;
- a **stretch** `σ × w_j` and a **shrink** `max(0, w_j − b⁰_j)`, the baseline elasticity ([Fitting Rules](#fitting-rules)).

Under an adjustment ratio `r` its width is

```
g_j(r) = max(b_j, w_j + r × σ × w_j)             when r ≥ 0
g_j(r) = max(b_j, w_j + r × max(0, w_j − b⁰_j))  when r < 0
```

A gap is **ordinary** when `b_j ≤ w_j`. It is **prestretched** when `b_j > w_j`: the atoms need more room than the durations call for, as when a short note is followed by one carrying an accidental. A prestretched gap holds its blocking width under every compression, and under stretching up to its **kink**, `κ_j = (b_j − w_j) / (σ × w_j)`, where its spring catches up with the collision; beyond that it stretches like any other gap. The accidental takes the room it needs and no more, and once the system is loose enough it costs nothing.

An ordinary gap is **raised** when a constraint has raised its blocking width above its own, `b⁰_j < b_j ≤ w_j`. It shrinks at its own rate, as if the constraint were not there, until it reaches `b_j` at its **shrinking kink**, `κ⁻_j = (b_j − w_j) / (w_j − b⁰_j)`, between −1 and 0, and holds `b_j` below it: the mirror of a prestretched gap. The constraint takes the room it needs when it needs it, and no sooner. Every other ordinary gap reaches its blocking width only at `r = −1`.

This is the engraver's principle, that everything belonging to a note, accidentals included, should fit within its proportional allocation, made exact: where it cannot fit, the allocation yields only as far as the collision requires.

These are the springs Stage 3 prices. Stage 4 places a system at its own ratio `r′`, filling exactly the width Stage 3 priced: under compression in proportion to the gaps' ideal widths, each gap `max(b_j, w_j × (1 + r′))`, and under stretching with the stretch each gap's stretch weight gives it, `σ × s_j` ([Width Allocation](#width-allocation-applying-the-adjustment-ratio)).

**Pricing and placement under compression.** The two answer different questions. Stage 3's springs measure how far a system is compressed against its collision limit, so that `r = −1` is that limit and the cost keeps its calibration ([Calibrating the Adjustment Ratio](#calibrating-the-adjustment-ratio)). Stage 4's placement decides how the room is shared, and a gap's share there adds up over time: a stave's interval between two of its atoms, which other staves' onsets split into several gaps, is placed exactly as the same interval in one gap, `max(D, W × (1 + r′))` for its ideal width `W` and its blocking width `D`, wherever no gap inside it is held at a blocking width above its share of `D`; another stave's notes inside it, or ink reaching past, can hold one. Equal durations evenly spaced at their ideal widths therefore stay so, in every stave at once, as far as the ink inside them allows. Their ideal widths can already be unequal where another stave's shorter notes fall inside them, by the controlling-duration rule ([ADR-0055 H17](0055-Horizontal-Spacing.md#h17-the-controlling-duration-rule)). Placed with Stage 3's springs, a split interval would shrink faster than an unsplit one, since its gaps, between columns at different onsets in different staves, have blocking width 0 and so their whole width to give, while an unsplit interval gives only its room above its blocking width. Priced in proportion instead, a system whose gaps' blocking widths lay at 80% of their ideal widths would reach its collision limit at `r = −0.2`, and compression would be nearly free up to it. Both stages share one set of blocking widths, so the system's minimum is the same for both, and every constraint holds in both ([Constraints Spanning Several Columns](#constraints-spanning-several-columns)).

**Why not one scale factor.** A single proportional scale factor per system requires `b_j ≤ w_j` for every gap and gives every gap the same proportional stretch and shrink. It cannot represent a prestretched gap, and a gap whose minimum equals its ideal blocks compression of its whole system. It is kept as an alternative under [Fitting Rules](#fitting-rules).

**Summaries for Stage 3.** Stage 3 never needs the gaps one by one. A segment's width at `r` depends on three sums, on its raised gaps and on its prestretched gaps:

```
Σ g_j(r) = Σ natural + r × Σ shrink
           + Σ over raised gaps with r < κ⁻_j  of  (w_j − b⁰_j) × (κ⁻_j − r)  when −1 ≤ r < 0
Σ g_j(r) = Σ natural + r × σ × Σ ordinary ideal
           + Σ over prestretched gaps with κ_j < r  of  σ × w_j × (r − κ_j)    when r ≥ 0

Σ shrink = Σ natural − Σ min + Σ over raised gaps of (b_j − b⁰_j)
```

So each record carries `:min`, `:natural`, `:ordinary-ideal`, its `:prestretched` pairs and its `:raised` triples beside its fixed width ([Interface Contract](#interface-contract)), and a segment's sums come from prefix sums ([ADR-0058](0058-Variants-at-a-Break.md#what-stage-3-receives)). Where no gap is raised, `Σ shrink` is `Σ natural − Σ min` and the shrinking side is a single line.

### Constraints Spanning Several Columns

Some minimum distances span more than one gap: a long syllable sung across a melisma, a dynamic or a word of text that must not run into the next, material crossing between staves, and two neighbouring atoms in one stave whenever other staves place columns between them. A blocking width belongs to one gap, so such a constraint is reduced to blocking widths before Stage 3 sees it, in Stage 2. The procedure:

1. For a constraint of distance `D` over gaps `j..k`: if `Σ b_i ≥ D` already, the constraint is met and nothing changes. If their natural widths reach `D`, it binds under compression: find the least `r_D` at which those gaps, as Stage 4 places a compressed system, `Σ max(b_i, w_i × (1 + r))`, reach `D` (`proportional-ratio`, [Width Allocation](#width-allocation-applying-the-adjustment-ratio)). Otherwise it binds under stretching: find the least `r_D` at which `Σ g_i(r)` reaches `D`, with the same exact solver as Stage 3 ([Solving for the Adjustment Ratio](#solving-for-the-adjustment-ratio)). Either way it uses the spanned gaps alone.
2. Raise each spanned gap's blocking width to its width at that ratio, wherever that is more than it was: under compression `b_i ← max(b_i, w_i × (1 + r_D))`, under stretching `b_i ← g_i(r_D)`. In Stage 3's springs a raised gap keeps its shrink, `max(0, w_i − b⁰_i)`, measured from its own blocking width ([Gaps as Springs](#gaps-as-springs)).

Afterwards the span is at least `D` at every ratio, priced and placed: no spanned gap is narrower than before at any ratio, and together their blocking widths are at least `D`. For a single constraint the span is exactly what it requires and no more where it binds: as Stage 4 places a compressed system, `max(D, Σ max(b_i, w_i × (1 + r′)))` at every `r′`, and as Stage 3 prices a stretched one, `max(D, Σ g_i(r))`. As Stage 3 prices a compressed system it is at least that, and can be more where the spanned gaps have blocking widths of their own, since their raises follow Stage 4's law rather than Stage 3's: a price on the safe side, never below what placement holds. Where the spanned gaps' own blocking widths are 0, as between columns at different onsets in different staves, the raises are in proportion to their ideal widths, so a stave's interval that other staves split is placed as one gap would be ([Gaps as Springs](#gaps-as-springs)). Feasibility and the calibration of `r = −1` are unchanged: at `r = −1` every gap is at its blocking width, priced and placed, and the spanned gaps together are at least `D` wide.

**When the constraint binds under stretching** (`r_D ≥ 0`), a raised gap holds its new blocking width below `r_D` and stretches as before above it: it becomes prestretched with its kink at `r_D`, or, at `r_D = 0`, a raised gap whose shrinking kink is 0, which holds its blocking width under every compression.

**When it binds under compression** (`r_D < 0`), each gap it raises is a raised gap in the sense of [Gaps as Springs](#gaps-as-springs). Placed, it follows its ideal width from `r′ = 0` and holds its new blocking width from `r_D` downwards; priced, it shrinks as before from `r = 0` and holds its new blocking width from its shrinking kink downwards. This is how a blocking force acts in Hegazy and Gourlay's model and in LilyPond's spacer ([The Spring Model](#the-spring-model)). The price is kinks on Stage 3's shrinking side: it is piecewise linear, with a kink at each raised gap's shrinking kink (the largest, if several constraints raised it) carrying the shrink of the gaps that block there, and is solved by the same walk as the stretching side, from `r = 0` downwards; a segment without raised gaps keeps the single division ([Solving for the Adjustment Ratio](#solving-for-the-adjustment-ratio)). Each record carries its raised gaps for this ([Interface Contract](#interface-contract)), and the reduction's own solver walks them too, where an earlier constraint has raised a gap that a later one spans. Feasibility stays O(1).

For example, two ordinary gaps with `w = 4` and `b = 2` under a constraint of 6: placed in proportion they are `8 × (1 + r′)` wide, which reaches 6 at `r_D = −1/4`, and each blocking width rises to 3. Placed, each gap is 3.5 at `r′ = −1/8`, where the constraint is slack, and holds 3 from `r′ = −1/4` down. Priced, each keeps its shrink of 2: each is 3.5 at `r = −1/4` and holds 3 from `r = −1/2` down, the span 6 there.

**Not adopted: recomputing the shrink.** Recomputing a raised gap's shrink from its new blocking width, `max(0, w_i − b_i′)`, would keep the shrinking side one division in every segment, every gap reaching its minimum at `r = −1` and none sooner. The gap would then not stop at `r_D`: it would become stiffer across the whole compressed range, and reach `b_i′` only at `r = −1`. With `H` the room above their minimums, before the reduction, of the ordinary gaps the constraint spans, the span would exceed `max(D, Σ g_i(r))` by

```
|r| × (1 − |r_D|) × H        when r_D ≤ r ≤ 0
|r_D| × (1 − |r|) × H        when −1 ≤ r ≤ r_D
```

and by nothing when `r ≥ 0`: most at `r_D`, by `|r_D| × (1 − |r_D|) × H`, which is at most `H / 4`. In the example each shrink would fall to 1, and at `r = −1/2` the span would be 7 rather than 6. The room would be given in every compressed system, including those in which the constraint is slack, and taken from the system's other gaps, which would compress further than the constraint requires. An engraver gives a constraint room when it needs it and not before, and LilyPond's spacer does the same. What recomputing saves, the shrinking kinks, costs Stage 3 only the walk it already makes on the stretching side, and only in segments that hold raised gaps.

**Overlapping constraints** are reduced one at a time, so a gap raised by one is fixed at its share of it rather than free to trade room with its neighbours under another, and together they can hold more room than they need. LilyPond's source accepts a loss of this kind, on the grounds that the denser result looks worse anyway.

Overlapping constraints are applied in a fixed order (by first gap, then by last), so the result is deterministic. Each raises blocking widths only, and raising a blocking width never narrows a gap at any ratio, so the order affects how room is shared, never whether a constraint holds.

```clojure
(defn reduce-span-constraint
  "Raises the blocking widths of gaps [j, k) so that together they are at
   least d wide at every adjustment ratio r ≥ -1, priced and placed
   (Stage 2). Where their natural widths reach d it binds under compression:
   r-d comes from Stage 4's proportional placement, and each gap is raised to
   max(b, w × (1 + r-d)). Otherwise it binds under stretching: r-d comes from
   Stage 3's own solver, and each gap is raised to its priced width there. A
   raised gap keeps its shrink in Stage 3's springs, measured from its own
   blocking width :b0, which it records the first time it is raised."
  [gaps j k d sigma]
  (let [span (subvec gaps j k)
        {:keys [min natural ordinary-ideal prestretched raised]} (stack-summary span)]
    (if (>= min d)
      gaps
      (let [compressed? (>= natural d)
            r-d (if compressed?
                  (proportional-ratio span d)
                  (solve-ratio d min natural ordinary-ideal
                               (add-kinks (sorted-map) prestretched sigma) sigma
                               (add-shrink-kinks (sorted-map) raised)))]
        (reduce (fn [gs i]
                  (update gs i (fn [{:keys [w b b0] :as g}]
                                 (let [b0 (or b0 b)
                                       raised-b (if compressed?
                                                  (proportional-width w b r-d)
                                                  (gap-width w b w r-d sigma b0))]
                                   (if (> raised-b b)
                                     (assoc g :b raised-b :b0 b0)
                                     g)))))
                gaps
                (range j k))))))
```

Because `r_D` depends only on the springs inside the span, the reduction is independent of where systems break, and Stage 3's inputs stay fixed before it starts. A constraint that crosses a barline is reduced over the gaps of both stacks, raising springs in their interiors and in the leading gap's mid-system form, `mid[k]`. Within a system it behaves as any other constraint does; at a break it is conservative, since the constraint may need less there (a lyric extender, say). A tie continuation or glissando end at a system start is exact: a constraint inside the leading gap's system-start form, in `start[k]`. Exact break forms for the rest are [ADR-0058](0058-Variants-at-a-Break.md#break-forms-of-constraints-across-a-barline) V5. An edit that changes such a constraint changes both stacks, which is a range edit for [Exact Re-optimisation After an Edit](#exact-re-optimisation-after-an-edit).

The reduction is mandatory and is not a setting: [ADR-0055](0055-Horizontal-Spacing.md#invariants-and-property-tests)'s Invariants 1 and 8, that no contours collide at any feasible ratio and that every constraint holds after Stage 2, depend on it. Overlapping constraints can hold more room than they need; how much is measured in the validation ([Evaluation Criteria](#evaluation-criteria)).

### Ideal Width Semantics

`ideal_width` represents **rhythmic proportionality** derived from note-value density through conventional engraving practice. `min_width` represents the **hard collision boundary** below which atoms would overlap.

**What `ideal_width` encodes**:
- Rhythmic proportionality reflecting note density
- Quarter notes occupy more space than eighths, regardless of measure count
- Nonlinear relationships from conventional engraving practice
- Musical meaning, not arbitrary aesthetic preference

**What `min_width` represents**:
- Hard feasibility floor from collision detection: contours from Stage 1, blocking widths from Stage 2
- Below this: atoms would overlap on at least one stave (unacceptable)
- At this: collision-free across all staves, but visual characteristics vary by stave

**Stack-level vs Stave-level Effects**:

Width allocation operates on **measure stacks** (vertical alignment of M staves), not individual staves. The `min_width` of a stack reflects the requirements of its **most horizontally demanding stave**. Other staves in the same stack may have sparse notation and remain visually intact even when the stack is compressed to `min_width`.

Therefore, compression effects are **stave-local**, not stack-global:
- Dense stave (e.g., rapid sixteenth notes): compressed to minimum, proportionality degraded
- Sparse stave (e.g., whole notes): adequate spacing remains, proportionality preserved
- Stack as unit: satisfies collision constraints, but individual stave visual quality varies

This reinforces **stack atomicity** as the correct abstraction boundary. The distribution algorithm operates on stacks without needing stave-aware redistribution or corrective optimization. Visual degradation under compression affects specific staves within stacks, not the system as a whole.

**Key architectural achievement**:
Collisions are resolved upstream (Stages 1–2), so the distribution never has to discover one. Where the music needs more room than proportion allows, the blocking width says exactly how much, and the springs give it that room and no more ([Gaps as Springs](#gaps-as-springs)).

**Constraint structure**:
- **Hard constraint**: every gap at or above its blocking width, so `actual_width ≥ min_width` (collision prevention)
- **Soft preservation**: every gap near its ideal width, departing from it by its spring's elasticity (proportionality maintenance)
- **No upper bound**: gaps may exceed their ideal widths under stretching

### The Gutter: System-Start Width Delta

What a system start needs is specified by [ADR-0058](0058-Variants-at-a-Break.md) as `start[k]`, the system-start record of the barline before the system's first stack: the preamble block, the row after it (a time signature taking effect there, the form at a system's start of a barline that starts a section, which a break moves there), and the leading gap's system-start form, a spring measured from the block's right edge. Courtesy accidentals for tied-to notes are part of the first atom's system-start contour, and tie continuations and glissando ends are constraints inside the start form ([ADR-0058](0058-Variants-at-a-Break.md#material-goes-where-it-is-anchored)). No separate fixed area, a gutter, stands between the preamble and the first measure. Stage 3 reads `start[k]` as numbers before breaking, so it knows exactly what every system start needs, and Stage 5 draws into room already reserved.

### The Preamble: System-Start Clef and Key Signature Width

The preamble is a rigid block from [ADR-0058](0058-Variants-at-a-Break.md#the-preamble-table)'s preamble table, one per layout, keyed by the clef and key signature in force on every stave it presents and by the font and settings. Its width enters `start[k]` as fixed width, so Stage 3 never consults the table or queries ChangeSets, and identical preambles align down the page by construction. It ends at its last item: the space after it is the leading gap's system-start form ([ADR-0058](0058-Variants-at-a-Break.md#the-blocks-are-rigid)). It never holds a key change's cancellation naturals, which stand with the change mid-system and in the postamble.

### The Postamble: System-End Width

The postamble is a rigid block in `end[k]`, the system-end record of the barline after a system's last stack: the cautionary key signature, with any cancellation naturals the change requires, and the cautionary time signature, for the changes taking effect at stack `k`, at fixed distances from the barline; it is empty where no change takes effect, at the end of the piece, after a barline that ends a movement, and when system-end cautionaries are suppressed ([ADR-0058](0058-Variants-at-a-Break.md#the-blocks-are-rigid)). The barline, and a cautionary clef before it, belong to the last measure in every position ([ADR-0055](0055-Horizontal-Spacing.md#the-bar-boundary)). The setting that suppresses system-end cautionaries is read in Stage 2 and has no page-dependent option, which is why the postamble may depend on it while the start form's courtesy reservations may not ([ADR-0058](0058-Variants-at-a-Break.md#settings)).

### Width Allocation: Applying the Adjustment Ratio

Once breaks are chosen, every gap of a system `[s, t)`, the springs of the records the breaks chose (`start[s]`, the interiors, the mids of the inner barlines and `end[t]`), receives its width within the space remaining after those records' fixed widths, at a ratio `r′` of Stage 4's own, the least at which the gaps fill exactly the width Stage 3 priced at the system's adjustment ratio `r`. At the system's natural width every gap has its natural width. Under compression Stage 4 places the gaps in proportion to their ideal widths, each `max(b_j, w_j × (1 + r′))`, so that a stave's interval compresses as one spring however many columns other staves put inside it, as far as the ink inside it allows ([Gaps as Springs](#gaps-as-springs), Pricing and placement under compression). Under stretching it shares the same room out through the gaps' stretch weights ([ADR-0055](0055-Horizontal-Spacing.md#the-stretch-weight)): each gap stretches by `σ × s_j`, `s_j` being its stretch weight, found by the same exact solver. Were every `s_j = w_j`, `r′` would be `r` under stretching.

```
available = system_width - fixed(s, t)          (the records' fixed widths)
r = least r with Σ g_j(r) = available          (from Stage 3)
actual_j = max(b_j, w_j × (1 + r′))             when r < 0, r′ the least ratio at which these fill available
actual_j = max(b_j, w_j + r′ × σ × s_j)          when r > 0, r′ the least ratio at which these fill available
actual_j = max(b_j, w_j)                        when r = 0
```

The records' fixed widths are fixed overhead; they do not participate.

This is **derivation, not optimisation**:
- Deterministic: `r` is the exact solution of a piecewise-linear equation, computed by Stage 3, and `r′` the exact solution of the system's own, by the same solver
- No gap falls below its blocking width, by construction: the `max` is part of the spring, not a defensive clamp
- Under stretching, the stretch weights decide which gaps take the room: only the white space between noteheads stretches; a gap held open by an accidental keeps its blocking width until the system has caught up with it
- Under compression, every gap gives up the same share of its ideal width, stopping at its blocking width, so a gap's share adds up over time and a stave's interval split by other staves' onsets is placed as one gap would be
- No iteration, no convergence, no tuning beyond the documented parameters
- Contained: within a fixed break configuration, a change to one stack alters only its own system's ratios
- Near-zero computational cost: O(gaps) per system, with a walk over the kinks for `r′`: under stretching the held gaps', under compression every gap's with a blocking width, at `b_j / w_j − 1`, once per chosen system

**Notes on the cost**: the system's cost is the badness of its single adjustment ratio `r`, combined into demerits (see the segment cost model under [Optimization Characterization](#optimization-characterization)), not a sum over its gaps or stacks. `r′` never enters it: the stretch weights and proportional placement change where a system's room goes, never what the system costs, so they can never move a system break. The records' fixed widths affect the cost only through the available width, and so through `r`.

**Relationship to Knuth-Plass**: a spring is Knuth–Plass glue with a blocking width; where no gap is blocked or prestretched, the springs are glue exactly. See [Relationship to Knuth-Plass](#relationship-to-knuth-plass).

### Variable System Widths

**The page decides a system's width, never its measures.** Each layout defines its pages: their size and margins, set by hand or taken from a named page size, with what every page carries and placeholders such as page numbers. Each layout has its own, since a score, its parts and a piano reduction are printed on different pages. A system stands at a *place*, its position on its page counted from the top. A place's width is the width between the page's left and right margins less the place's *insets*, its offsets from the margin on either side. The measures cast off into a system adapt to that width; the width never adapts to them.

**Three margins stand on a page, one inside the other.**

- **The printable area** is the part of the paper that can be used. It is part of the page definition, nothing is placed outside it, and it cannot be dragged.
- **The names' margin** lies within it, and is where the instrument names begin. The names stand between it and the brackets and braces at the system's start ([ADR-0059 §Names](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#names)).
- **The systems area** is where the systems stand, from the start of their staves to the end. Its left and right margins are what this ADR calls the page's margins.

The room left of the staves has two widths, one for the first system and one for every system after it, so that all of those begin at one x, whichever staves each shows and however long their names are. Each runs from the names' margin to the start of the staves, so the brackets and braces stand within it. The standard widths are piece settings, whatever the names are, so that a publisher's scores can all look alike: scores and parts have two each ([ADR-0016 §Instrument names](0016-Settings.md#instrument-names)). They hold for every layout that has not been given widths of its own. The user gives a layout its own by typing them, by dragging the margins, or with a command that calculates the widths from the names and sets them once. Ooloi never calculates them by itself. The first system's width does more than make room for names: it is a means of balancing the casting off, since it decides how closely the first system's music is set, so it can be wider than the names need. The first system's width reaches Stage 3 as that of the first page's first place. A system that begins right after a barline that ends a movement ([ADR-0059 §The End of a Movement](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#the-end-of-a-movement)) is a first system too, and has the first system's width wherever it stands.

**Insets are exceptions, held by the page.** Each page holds its insets as a map from place to inset, the left and right insets independent: either, both or neither. The margins are the rule, and a place absent from the map takes them with no inset. Engraved music insets systems where it needs to. The first system of Ravel's *Ondine* (Durand, 1909) holds an anacrusis of half a measure and one full measure, where the systems after it hold two. It stands behind the word "PIANO", inset from the left, so that it is not stretched out over a full line and comes closer to the density of the systems after it, which share one width and keep one visual rhythm; a system can make room for a marginal annotation, or be inset at both ends. Moving a margin changes every place's width by the same amount, and an inset place keeps its offset from the margin; changing an inset changes its own place alone. Dragged with Option held on macOS, or Ctrl on Windows and Linux, a system's start or end moves the margin itself, for every place ([ADR-0061](0061-Local-and-Global-Changes-in-the-User-Interface.md)). The names' margin can be dragged at one system too, and that place then keeps a names' margin of its own; no width changes, so nothing is cast off again, and the change starts at Stage 5. Whether an inset may be negative, taking a system into the margin, is not yet specified.

**A frozen system can have margins of its own.** Dragged at a [frozen system](#frozen-systems), the names' margin and the system's start and end belong to that system, not to its place. They are held with the freeze, follow the system's measures wherever casting off puts them, take precedence over the insets of the place where the system then stands, and go when the freeze is removed. A passage for players offstage, under a bracket of its own and with longer names than the rest of the score, so keeps the wider margin it needs when the music before it grows or shrinks.

**The structure, and what is fixed to it.** Dragging a margin, or a system's start or end, defines the structure: it changes the margins, that place's insets, or a frozen system's own margins, and fixes no measure. Casting off puts the measures wherever they fall within the structure. Locking fixes a measure to its place: a separate operation, with no width of its own, so that a locked system's width is its place's ([Editorial Control Mechanisms](#editorial-control-mechanisms)).

**The page's description is never pruned.** Casting off changes which places a page uses, never its insets. A page that holds fewer systems after a reflow keeps every entry of its map, and an entry applies again once a system stands at its place. A page that a reflow removes goes, with its insets.

**Where the description is held.** The page definition is part of the Layout, and each page's insets are part of its PageView ([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md#staleness-the-state-that-drives-incremental-formatting)); a frozen system's own margins are held with its freeze. All are layout data, stored with the piece ([Layout Is a Function of the Piece](#layout-is-a-function-of-the-piece)): formatting reads them and never writes them, and when it rebuilds a page's systems, the page keeps its insets. Whether left-hand and right-hand pages are defined apart is not yet specified. Margins that mirror each other, inner and outer exchanged, leave every place's width the same on either.

**Units.** The page's size, printable area, margins and insets are in millimetres, as paper is, so that a change of stave size leaves them where they are. The two widths of the room left of the staves are in stave spaces, as the names' size is, so that they hold the same names at any stave size; their millimetres are shown beside them. A place's width reaches Stage 3 in stave spaces, converted through the size of the base stave space: a division of rationals, so the breaker stays exact.

**Natural and actual width.** A system's *natural width* is its width at `r = 0`: its records' fixed widths and every gap at its natural width, `fixed(s, t) + natural(s, t)`. It is what the system's music asks for, and is called natural rather than ideal because a gap's ideal width is already `w`, which differs from its natural width wherever the gap is prestretched. A system's *actual width* is its place's width, or its own where it is frozen with margins of its own, and in this ADR's formulas `system_width` is that width. The adjustment ratio is solved from the actual width ([Gaps as Springs](#gaps-as-springs)): a result of casting off, never an input to it. A system whose actual width exceeds its natural width is stretched, and one whose actual width falls short of it is compressed.

**What a width may depend on.** A system's width is its place's, with the first system's room left of its staves where it begins right after a barline that ends a movement, or its own where it is frozen with margins of its own, and depends on nothing else. Neither exception adds to the dynamic programme's state: the barline a candidate system begins after is known from its start, and a frozen system's measures, and so its own width, before Stage 3 begins. The code in this ADR takes widths by place alone, and how the width of a movement's first system and a frozen system's own reach it is not yet specified. Stage 3 counts a candidate system's place by the number of systems before it, so the place joins the dynamic programme's state ([Core Dynamic Programming Structure](#core-dynamic-programming-structure-stage-3)). The count is a system's place for as many systems as the first page holds; beyond them, a system's place depends on where Stage 6 breaks the pages, which Stage 3 does not have, and how those places reach Stage 3 is not yet specified for a score ([Joint System and Page Breaking](#joint-system-and-page-breaking), [ADR-0028 §Trade-offs](0028-Hierarchical-Rendering-Pipeline.md#trade-offs)). In a part each page's systems are chosen with the page, so a system's place on it is known ([ADR-0060](0060-Page-Turns-in-Parts.md)).

**What Stage 3 reads**: the records ([Interface Contract](#interface-contract)), each place's width and each frozen system's own width as numbers, the locks and the cost's parameters. It never reads the page definition, an inset or a glyph.

**Architectural implications**:

1. **Break selection (DP) operates on feasibility and cost** against each candidate system's place's width. The algorithm does not assume uniform justification.
2. **Width allocation is parameterized per system** after breaks are chosen. The springs are fitted identically whatever the system width.
3. **Determinism is preserved**: given the same breaks and the same places' widths, allocation produces identical results.
4. **The place enters the state**: since a system's width depends on its place, the dynamic programme keeps one node per (breakpoint, place), as [looseness](#ending-classes-and-looseness) keeps one per (breakpoint, count).

The core property holds whatever the page: **the springs distribute whatever width the place provides** according to each gap's ideal width and its collision limit, after the fixed widths of each system's records, at its start, at its end and at its inner barlines ([ADR-0058](0058-Variants-at-a-Break.md)).

### Alternative: Asymmetric Cost Optimization

An alternative approach would treat width allocation as a constrained optimization problem:

```
minimise Σ f(ideal_i - actual_i)
subject to: Σ actual_i = available, actual_i ≥ min_i
```

where `f` is asymmetric: compression toward `min_width` penalized more heavily than expansion beyond `ideal_width`.

This general formulation is broader than the springs, which already give each gap its own stretch and shrink and a collision limit while keeping allocation in closed form ([Gaps as Springs](#gaps-as-springs)); the costs listed below apply to the general formulation.

**Potential benefits**:
- Could avoid extreme compression by preferring non-uniform expansion
- Might improve visual clarity in edge cases
- Allows encoding subtle engraving preferences

**Real costs**:
- Requires iterative solver or closed-form derivation (non-trivial)
- Allocation now influences break selection (coupling)
- Tuning parameters and heuristic behavior
- Reduced predictability
- Material implementation complexity
- Runtime cost: each of O(N×K) segments requires optimization

**Decision framework**:

This refinement should be considered **only if empirical evaluation** of the springs reveals systematic visual problems that justify the complexity. The baseline approach should be implemented first, tested on real scores (simple → complex → Elektra), and evaluated for acceptability.

If the springs prove adequate, asymmetric optimization becomes unnecessary complexity. If visual problems emerge, the specific issues will guide cost function design rather than speculative theory.

**When the springs might be insufficient**:

1. **Extreme compression**: as a system approaches `r = −1`, Stage 4 has every gap give up the same share of its ideal width, so short values, whose blocking widths are the larger part of their ideal widths, reach them first, and long values keep giving. Whether the proportions should hold that long, or long values give way sooner, is an engraving question ([Fitting Rules](#fitting-rules)). Since stacks are heterogeneous (some staves dense, others sparse), visual degradation affects only the dense staves within each stack.

2. **Mixed density across stacks**: a system with one very dense stack and several sparse ones compresses the sparse ones more in absolute terms, since they have more room. Within the dense stack, some staves may be heavily compressed while others remain adequate.

3. **Cliff avoidance**: a gap with little room above its own minimum stops early, at its blocking width, and the others carry on. Under one scale factor per system ([Fitting Rules](#fitting-rules), rule 1), one such gap would block compression of its whole system; the springs avoid that, priced and placed.

**Note on stave-local effects**: Since compression primarily affects the most demanding stave within each stack while other staves may remain visually intact, the arguments for asymmetric optimization are weaker than they might initially appear. Stack-level allocation may be adequate even under compression.

These scenarios are theoretical. The actual question is: **do they occur in real scores, and do they produce unacceptable visual results?** Implementation should validate empirically before adding complexity.

### Page Breaking: Second Pass (Stage 6)

In a score, **Stage 6: Page Breaking** is a second segmentation over the system sequence, never interleaved with system breaking. It is a dynamic programme of the same shape as Stage 3 — candidate pages `[a, b)` of systems, each judged by feasibility and a segment cost — over the actual system heights computed by Stage 5. Stage 3's cost does not carry over: it measures deviation from ideal widths, and systems have heights, not widths.

Stage 6's cost function for a score is not yet specified: how a page's fill is valued, how page parity enters, and how a page height that depends on the page — a first page carrying a title, running headers — enters the DP state. This ADR makes no optimality claim for a score's page breaks.

**In a part, the systems, the pages and the page turns are chosen together.** A part's pages must end where the player can turn, which pages made of ready-chosen systems seldom do. [ADR-0060](0060-Page-Turns-in-Parts.md) specifies that search, which is exact for its cost. It takes from this ADR what a system costs, the tolerance, the rule for equal costs, and what a measure wider than its line does.

```clojure
(defn find-page-breaks
  "Stage 6: dynamic programme over the system sequence, of the same shape as
   Stage 3, over the system heights Stage 5 computed.
   page-cost-fn — the cost of placing systems a..b-1 on one page — is not yet
   specified."
  [systems page-cost-fn]
  ...)
```

The separation exists because system heights are known only after Stage 5 has built the systems; a combined optimisation would have to work from estimated heights.

### Editorial Control Mechanisms

Users require control over layout decisions: forcing system breaks at specific points, preventing breaks within phrases, adjusting individual measure widths. These controls fall into two distinct categories requiring different architectural treatment.

**Constraints vs Preferences**:

- **Constraints** are inviolable: "This measure *must* start a new system"
- **Preferences** are costs: "Prefer breaking at rehearsal marks"

Modeling constraints as extreme penalties (e.g., cost = ∞ for forbidden breaks) conflates these categories and risks numerical instability. Ooloi handles them through separate mechanisms.

**Forced System Breaks and Locks**

A forced break makes a measure start a system. It restricts the candidates: no system spans its barline, so the DP never considers a configuration that violates it, and no record changes ([ADR-0058](0058-Variants-at-a-Break.md#where-breaks-may-fall)). Where every place is alike, the parts either side of a forced break are independent problems. Where places differ, they are not: the places after a forced break depend on how many systems precede it, so the DP runs across it, the place in its state.

A lock fixes a measure to its place, starting a system there. Its place being known, a lock partitions the problem into independent parts: the measures before it, which take the places before its place, and the measures from it on, which start at its place ([Variable System Widths](#variable-system-widths)). Where the measures before a lock are too few to fill those places, as when the measures between two locks have been deleted, the lock still holds: the measures take as many systems as they can make, one for each run of measures between the barlines where a break may fall, and the places between their last system and the lock's place stay empty.

Forced breaks and the soft preferences below decide where systems break, never where on the page a system stands: only a lock fixes a measure to its place.

```clojure
(defn break-part
  "Breaks one part of the problem: within the tolerance; where that leaves
   no segmentation, without it; where none fits even then, with overshoot
   (Feasibility)."
  [part page break-penalty-fn params]
  (or (find-optimal-breaks part page break-penalty-fn params)
      (find-optimal-breaks part page break-penalty-fn (assoc params :tolerance nil))
      (find-optimal-breaks part page break-penalty-fn (assoc params :tolerance nil :overshoot true))))

(defn distribute
  "Casts the stack sequence off. The locks, {measure place}, partition it
   into independent parts: the part before a lock takes the places before
   the lock's place, as many as its measures can fill, and the part from it
   on starts at that place. Forced and prevented breaks reach
   find-optimal-breaks as the :forced and :forbidden barlines of each part.
   Returns the parts' results joined in order, their breaks offset to the
   whole sequence."
  [input page locks break-penalty-fn params]
  (let [n (count (:stacks input))
        cuts (sort (remove zero? (keys locks)))
        parts (map vector (cons 0 cuts) (concat cuts [n]))]
    (->> parts
         (map (fn [[a b]]
                (let [first-place (if (zero? a) (get locks 0 1) (locks a))
                      ;; The most systems the part can make: one for each run
                      ;; of measures between the barlines where a break may fall
                      most (- b a (count (filter #(< a % b) (:forbidden input))))
                      systems (when (< b n) (min (- (locks b) first-place) most))]
                  (break-part (part-of input a b)
                              (assoc page :first-place first-place :systems systems)
                              break-penalty-fn params))))
         (join-parts parts))))
```

This is architecturally correct because:
- Forced breaks and locks are constraints, not preferences: realising them as restrictions on the candidates, and locks as partition boundaries, is honest
- Each part between locks is an independent subproblem with its own optimal solution
- No numerical issues from infinity-like costs
- Clear semantics: the algorithm never considers configurations that violate them

**Prevented Breaks: Forbidden Barlines**

The inverse constraint—"do not break between measures 12 and 13"—forbids a break at the barline between them. The DP skips that barline as a candidate, and no record changes ([ADR-0058](0058-Variants-at-a-Break.md#where-breaks-may-fall)). A group of measures kept together may also be folded into one stack, as an optimisation with the same result:

```clojure
(defn group-measures
  "Folds stacks a..b-1, kept together, into one stack: an optimisation of
   forbidding breaks at their inner barlines, with the same layout. The
   group's interior is its members' interiors and the mids of the barlines
   inside it; its barline records are those of the barlines at its ends."
  [{:keys [stacks barlines]} a b]
  (let [inner (concat (map :interior (subvec stacks a b))
                      (map :mid (subvec barlines (inc a) b)))]
    {:stacks   (-> (subvec stacks 0 a)
                   (conj {:interior (add-records inner)})
                   (into (subvec stacks b)))
     :barlines (into (subvec barlines 0 (inc a)) (subvec barlines b))}))
```

`add-records` adds the sums and concatenates the prestretched pairs. After breaks are determined, groups expand back to constituent stacks for width allocation. Folded or not, the layout is the same ([ADR-0058](0058-Variants-at-a-Break.md#invariants-and-property-tests), Invariant 11).

**Width Overrides: Upstream Modification**

User adjustments to individual measure widths ("stretch this measure," "compress this passage") belong upstream of Stage 3, not within it. Stage 3 consumes the stack width metrics; editorial overrides modify these inputs:

```clojure
(defn apply-width-overrides
  "Applies user width overrides to a stack's gaps, before Stage 2 groups them
   into records.

   Overrides may specify:
   - :ideal-override - New ideal width for the stack: every gap's w_j is
                       scaled by ideal-override / ideal, so their ratios hold
   - :min-override   - New minimum width for the stack: a constraint of that
                       distance across all its gaps, reduced like any other
                       constraint spanning several columns, so it can raise
                       blocking widths but never lower them

   gaps: vector of {:w ideal, :b blocking}. Returns the overridden gaps."
  [gaps {:keys [ideal-override min-override]} sigma]
  (let [ideal (reduce + 0N (map :w gaps))
        gaps (if ideal-override
               (let [k (/ ideal-override ideal)]
                 (mapv #(update % :w * k) gaps))
               gaps)]
    (if min-override
      (reduce-span-constraint gaps 0 (count gaps) min-override sigma)
      gaps)))
```

**Key principle**: The collision-derived `min_width` is a hard floor. User overrides can raise it but not lower it—atoms cannot overlap regardless of editorial intent. The `ideal_width` can be freely overridden since it represents preference, not physics. The blocks at a break are not user-adjustable per measure: their distances are house-style settings, applied alike to every system ([ADR-0058](0058-Variants-at-a-Break.md#settings)).

An `:ideal-override` scales every gap, clearances after material without duration included; whether those should take part, the leading gap's system-start form among them, is [ADR-0055 H11](0055-Horizontal-Spacing.md#h11-elasticity-by-gap-class).

**Barline Drags**

A measure's closing barline is part of that measure ([ADR-0055](0055-Horizontal-Spacing.md#the-bar-boundary)). Dragging it makes one of two edits, stored with the measure, and what persists is that edit, not a width: at another system's ratio the measure's width differs.

- **Mode (i): a transfer between the measure and the next.** The drag transfers ideal width between measure N and measure N+1, distributed over each measure's gaps. It is computed exactly against the current ratio, as a column transfer is ([ADR-0055](0055-Horizontal-Spacing.md#user-inputs)), so the barline lands under the pointer and the system's ratio is unchanged. It is stored as one transfer attached to the barline, identified by measure, not as two overrides, so that the coupling survives later edits. It is clamped where the gaps of the measure that loses width reach their blocking widths at the current ratio: N+1's when the barline moves right, N's when it moves left. The two measures' sums change individually, so the breaks may change after release.
- **Mode (ii): the measure's width.** The drag sets N's `:ideal-override`, solved exactly so that the barline lands under the pointer once the system has refitted. Every other gap in the system gives or takes room through its spring, the next measure is not edited, and since the stack's sums change, the breaks may change. At a system's end, where the barline cannot move, the measure changes width by the distance dragged and its start moves.

Stage 2 applies both modes before it groups springs into records ([ADR-0055](0055-Horizontal-Spacing.md#stages-1-and-2), step 8), so Stage 3 sees only their results.

While a drag lasts, its system is frozen, so that no measure moves to another system in mid-gesture, and so that each update refits that system alone ([Frozen Systems](#frozen-systems)). Either mode can be applied with the pointer or from the keyboard, and Ooloi supports both. With the pointer the barline follows it, every update is an edit, and the whole drag is one undo step ([ADR-0015](0015-Undo-and-Redo.md#continuous-gestures-one-undo-step)); from the keyboard the barline moves in fixed steps, each an ordinary edit and an undo step of its own. Which mode a drag takes by default, and how the other is chosen, is not yet specified ([ADR-0055 H21](0055-Horizontal-Spacing.md#h21-barline-drag-modes)).

**Dragging a System's Start or End**

A drag at a system's start or end acts on the page, not on the music: it changes its place's inset on that side, and the passage is cast off again at the place's new width ([Variable System Widths](#variable-system-widths)). At a frozen system it changes the system's own margin instead, which stays with the system. It defines the structure the measures fall within. It fixes no measure and freezes nothing, so that while it lasts measures may move into or out of the system. A place narrowed past what its system's measures need makes the system overshoot ([Feasibility](#feasibility)). How the user tells it apart from a barline drag at a system's end, Mode (ii), is not yet specified.

**Locking**

Locking fixes a measure to its place. It is an operation of its own, never the effect of a drag, and sets no width. A lock is layout data, held by the layout, keyed by its measure and naming the place it fixes it to. It partitions the casting off (Forced System Breaks and Locks, above), and a locked system's width is its place's. A lock and an inset combine, as on a new movement's first system, inset and locked at its place. A locked barline shows a lock symbol in the score. The layout data never holds locks and break marks that contradict one another: a lock at a place no later than an earlier lock's on its page, forced breaks between a lock and the lock or start before it needing more systems than the places between them, or a barline both forced and forbidden. A barline holds at most one break mark, forced or forbidden, and an edit that would make the locks and forced breaks contradict is refused, or replaces what it contradicts. Inserting or deleting measures cannot make them contradict, since the locked measures stay in order and no break mark is added. How a lock is applied and removed, whether such an edit is refused or replaces what it contradicts, what becomes of a lock whose measure is deleted, and what a lock does when the page holding its place is removed, are not yet specified.

**Soft Preferences: The break-penalty-fn Hook**

The optional `break-penalty-fn` parameter handles soft preferences that influence but do not constrain break selection. It returns the penalty `p` for selecting segment `s..t-1` as a system — in Knuth–Plass terms, the penalty of its break — which enters the demerits as `+p²` when positive and `−p²` when negative:

```clojure
;; Prefer breaks at rehearsal marks
(defn rehearsal-mark-preference [stacks s t]
  (let [start-stack (nth stacks s)]
    (if (has-rehearsal-mark? start-stack)
      -50N  ; Negative penalty = preference: subtracts p² = 2500 from the demerits
      0N)))

;; Avoid very short systems
(defn minimum-system-length-preference [stacks s t]
  (let [system-length (- t s)]
    (if (< system-length 3)
      100N  ; Positive penalty: adds p² = 10000 to the demerits
      0N)))

;; Combine multiple preferences
(defn combined-preferences [stacks s t]
  (+ (rehearsal-mark-preference stacks s t)
     (minimum-system-length-preference stacks s t)))
```

These preferences shift costs without creating hard constraints. Combined preferences add their penalties before the result is squared. The algorithm may still choose penalized configurations if total demerits are lower.

**Preferences at barlines.** Ooloi offers soft preferences as one switch, with a predefined penalty for each kind of barline a break can fall at, and for a key change and a time change taking effect at a barline, each a setting like any other: negative to draw a break to that barline, positive to keep one away from it. The penalty of a system `s..t−1` is that of the barline it ends at, `t`, and the penalties of what stands there add before squaring, so a key change at a double barline takes both. With the switch off every penalty is 0, and the casting off is the spacing's alone. The tolerance bounds them: no penalty admits a system the tolerance rejects, so a preference makes a break at its barline almost certain wherever the tolerance leaves a choice, and never certain. Their values are found on the workbench ([ADR-0057](0057-Reference-Model-of-the-Spacing-Pipeline.md#the-exploration)).

**Interaction Between Mechanisms**:

The mechanisms compose cleanly in a defined order:

1. **First**: Apply locks to partition the problem
2. **Then**: Apply width overrides and transfers to the stacks' gaps, and group the springs into records
3. **Then**: Forbid breaks at the barlines inside measure groups, folding a group into one stack where that is faster, and forbid systems that span a forced break
4. **Finally**: Run DP with soft preferences via `break-penalty-fn`

Each mechanism operates at a different level: problem partitioning, input transformation, and cost adjustment. This separation prevents the combinatorial complexity that arises when constraints and preferences are conflated into a single penalty system.

## Protecting the Closed Semantic Model

A fundamental architectural principle of Ooloi is that **rendering may never affect the semantic meaning of the internal model**. Once [ADR-0035](0035-Remembered-Alterations.md) computes accidental decisions, those decisions are final. The semantic model is closed.

### The Problem This Solves

Traditional notation software suffers from feedback loops between layout and semantics:

1. Compute layout
2. Discover system breaks
3. "We need courtesy accidentals here" - modify accidental decisions
4. Squash spacing to fit them
5. Maybe that changes system breaks
6. Iterate until "good enough" or give up

This approach has fundamental problems:
- **Non-deterministic**: Different runs may produce different results
- **Heuristic-driven**: "Good enough" is not optimal
- **Path-dependent**: The result depends on the order in which corrections were applied, so the same score can lay out differently
- **Performance-limited**: Iteration caps are necessary to prevent infinite loops

### How Complete Information Enables Optimality

The barline records eliminate feedback through **complete information** ([ADR-0058](0058-Variants-at-a-Break.md)):

1. **Stages 1–2** compute exact measure content (each gap's ideal and blocking width) + every barline's three records ([ADR-0055](0055-Horizontal-Spacing.md), [ADR-0058](0058-Variants-at-a-Break.md))
2. **Stage 3** has *complete knowledge* of every scenario at every barline: no break (`mid[k]`), system end (`end[k]`) and system start (`start[k]`)
3. **Stage 3** computes the system breaks that are optimal for its cost function, given these inputs - not heuristic, not iterative
4. **Stage 4** positions atoms in the width each system's adjustment ratio from Stage 3 prices, at a ratio of its own
5. **Stage 5** adds graphical decorations based on actual positions and computes system heights
6. **Stage 6** computes a score's page breaks by a dynamic programme over the systems, using actual system heights; its cost function is not yet specified. In a part, Stages 3 and 6 are one search ([ADR-0060](0060-Page-Turns-in-Parts.md))

A start record is not "we might need space" - it's "this is exactly how much space this system start requires." Stage 3 doesn't guess. It has full information to make, in one pass, the decision that is globally optimal for its cost function.

### Semantic vs Graphical Content

The distinction is critical:

**Semantic content** (determined by ADR-0035, immutable after Stage 1):
- Accidentals required by alteration rules
- Accidentals required by remembered alterations
- Accidentals explicitly requested (French ties)
- Bypass decisions for tied-to notes

**Graphical decorations** (added by Stage 5 based on layout):
- Courtesy accidentals at system start for bypassed tied-to notes
- Tie continuation arcs
- Visual aids that don't affect musical meaning

The semantic model remains closed. Stage 5 only adds visual decoration within pre-reserved space.

### Why This Matters

With complete information and no feedback:
- **Deterministic**: Same input always produces same output
- **Optimal**: Minimal cost under the stated cost function, given its inputs - an exact result for that function, not an approximation of it
- **Path-independent**: The result depends on the piece alone, not on the order of computation or the history of edits (see [Layout Is a Function of the Piece](#layout-is-a-function-of-the-piece))
- **Fast**: One pass through the pipeline, no convergence loops

This is the architectural achievement: problems that seemed to require feedback collapse into pure forward flow when the right information is available at the right stage.

### Enabling User Control

Complete information enables user-controllable settings that would otherwise require manual adjustment or heuristics:

```clojure
:system-break-cautionary-accidentals
  :none   ;; Never show courtesy accidentals at system breaks  
  :page   ;; Show only at page breaks
  :system ;; Show at all system breaks
```

The setting affects Stage 5 rendering only; the courtesy accidentals' room is always reserved, in the first atom's system-start contour ([ADR-0058](0058-Variants-at-a-Break.md#the-approach-to-the-music-is-a-spring)). It has to be: under `:page`, whether a system start also starts a page is decided in Stage 6, after Stage 3 has used the start records, so a reservation that depended on the setting could not know which systems need it. Changing the setting changes what Stage 5 draws in the reserved space; the distribution is unchanged, and no iteration or manual correction is involved.

**Architectural capability:** The complete-information architecture makes user-controllable courtesy accidental settings straightforward to implement—a feature that requires deterministic distribution to work without manual adjustment. Traditional architectures that lack complete information at distribution time cannot offer such settings without risking non-deterministic behavior or requiring iterative correction.

This demonstrates how complete information turns a potentially complex feature into a choice about what is drawn in space already reserved, which needs no change to the distribution. The architecture enables the feature; the feature validates the architecture.

## Stability Guarantees

### Stage Boundary Enforcement

After Stage 3 system breaking and Stage 4 atom positioning complete, measure stack positions are **finalized**. No subsequent stage modifies distribution decisions. This architectural invariant prevents feedback loops where:
- Stage 5 connecting elements request more space
- Stage 3 redistribution invalidates Stage 5 geometry
- Mutual invalidation prevents convergence

### Connecting Element Adaptation

Ties, slurs, hairpins adapt their curves and control points to fit finalized atom positions. The vast majority of musical notation admits this adaptation without requiring additional space.

At a system start, Stage 5 draws into the room the leading gap's system-start form reserved ([ADR-0058](0058-Variants-at-a-Break.md#stages-4-and-5)):
- Courtesy accidentals for tied-to notes (visual aids, not semantic accidentals)
- Tie continuations and glissando ends, each at least at its minimum length

This is **selection, not computation**. The space was pre-reserved; Stage 5 renders decorations into it.

### Deterministic Tie-Breaking

When break configurations produce identical demerits (a "tie" in cost, not a musical tie), the configuration is chosen by a secondary cost, compared only when the primary costs are equal. The secondary cost is separable — a sum of per-break terms — and differs for any two distinct configurations: for example, the sum over the configuration's breakpoints `b` of `2^−b`, which, like a binary fraction, is different for any two different sets of breakpoints. Costs are compared as pairs (primary, secondary), lexicographically. Pairs add componentwise and the lexicographic order is preserved under addition, so the DP remains exact for the pair, and the optimum is unique.

Because the choice is a property of the configuration rather than of the order in which a procedure meets candidates, every procedure that minimises the pair — the full pass, and [Exact Re-optimisation After an Edit](#exact-re-optimisation-after-an-edit) from forward and backward tables — returns the same configuration. The result is deterministic across runs, platforms and editing histories: it depends on the piece alone, its music and its layout data ([Layout Is a Function of the Piece](#layout-is-a-function-of-the-piece)). Ties are expected rather than exceptional: under rational arithmetic, identical measures produce identical costs.

In the Stage 3 code sketch a segment `[s, t)` adds its primary cost and the term `2^−t` for the breakpoint it ends at, and a candidate replaces the stored best only when its pair is lexicographically smaller.

In a part, blank pages and page breaks are compared too, in ways that add componentwise like this one, so the optimum is unique there as well ([ADR-0060 §Which of the Cheapest Layouts Is Chosen](0060-Page-Turns-in-Parts.md#which-of-the-cheapest-layouts-is-chosen)).

If editorial preferences are needed (e.g., prefer structural boundaries), they can be encoded via the optional `break-penalty-fn` parameter, which shifts costs rather than relying on tie-breaking.

### Layout Is a Function of the Piece

The layout is a function of the piece alone: of its music, and of its layout data, the decisions about layout the user has made and stored with it (locks, forced and prevented breaks, frozen systems, width overrides, transfers of ideal width, the layout's page definition and each page's insets, a pinned anchoring duration). It never depends on the route by which the piece reached its present state. Whatever sequence of edits produced a piece, with whatever undos and redos among them, in whatever order collaborators' edits arrived, and whether the piece was edited in this session or loaded from a file, its layout is the one a full pass over that piece produces. Two pieces whose values are equal, music and layout data alike, have the same layout.

Three rules keep it so:

- **Formatting reads layout data and never writes it.** Layout data changes only through edits: the user's own acts, and the changes an editing command makes as part of its edit, such as removing a transfer whose column no longer exists ([ADR-0055 H14](0055-Horizontal-Spacing.md#h14-removal-of-column-transfers)). Such changes belong to the edit's own transaction and are undone with it ([ADR-0015](0015-Undo-and-Redo.md)). A cache returns only what recomputation from the piece would give; beyond that, nothing the engine has computed, a previous layout, a previous break configuration or a previous value of a statistic, is stored and read back as an input.
- **No input depends on a previous output.** Each segment's cost depends on the segment alone, and every quantity upstream of Stage 3 is computed from the piece. A cost that compares a layout with an earlier one, or a value that resists change by remembering what it was, would make the layout depend on history, and neither is used ([Stability Term](#stability-term), [ADR-0055 H2](0055-Horizontal-Spacing.md#h2-the-anchoring-duration)).
- **Every procedure returns the same configuration.** Exact arithmetic and [Deterministic Tie-Breaking](#deterministic-tie-breaking) make the full pass and [Exact Re-optimisation After an Edit](#exact-re-optimisation-after-an-edit) return the same breaks and ratios, so incremental computation saves time and changes no result.

**Breaks move.** The break configuration Stage 3 selects is a global optimum, and a global optimum is not local. An edit to stack `m` can change system breaks after `m` and before `m`: the DP finds the configuration of least total cost for the whole sequence, and the chosen breaks are traced backwards from its end, so a change of cost at `m` can alter the choice of breaks anywhere between the locks around it, or between the forced breaks around it where every place is alike. Nor is there a point beyond which the new configuration must coincide with the previous one. This is intended: when an edit changes which layout is best, the layout changes with it.

**Keeping breaks where they are is an edit.** Where the user wants breaks to stay, the user says so, with locks, forced breaks or a frozen system ([Editorial Control Mechanisms](#editorial-control-mechanisms), [Frozen Systems](#frozen-systems)). All are layout data, stored with the piece, visible and undone like any other edit, so the layout remains a function of the piece. Locks also bound how far an edit can reach, since each part between them is optimised on its own. A forced break bounds it only where every place is alike: elsewhere an edit before it can change the number of systems before it, and with them the places after it.

**Orientation is presentation.** How a client keeps the user oriented when the layout changes, for example by keeping the edited material where it was on the screen, belongs to the frontend. It takes the layout as given and feeds nothing back into it ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)), and it is not specified here.

**Recomputation is cheap.** Stack metrics are cached (see [Caching and Incremental Recompute](#caching-and-incremental-recompute)), so re-running Stage 3 after an edit is scalar arithmetic over the cached metrics: collision detection, atom formation and vertical reconciliation are not repeated for any stack whose content did not change, and exact re-optimisation needs about K² evaluations for a single-stack edit.

**Property test.** For generated pieces and generated sequences of edits, these layouts are identical, breaks, adjustment ratios and tie-breaks included: the layout after the edits; after any of them are undone and redone; of an equal piece reached by a different sequence of edits; of the piece serialised and loaded afresh; and a full pass over the final piece.

### Caching and Incremental Recompute

Stage 3 operates over a sequence of measure stacks whose width metrics are **already finalized upstream**. In addition, Ooloi caches the following per **measure stack**:

* its gaps' ideal and blocking widths, `w_j` and `b_j`, after the reduction of constraints spanning several columns, and their stretch weights `s_j` (Stages 1–2)
* its interior record for Stage 3, and the three records of the barline before it, with that barline's index into the preamble table ([ADR-0058](0058-Variants-at-a-Break.md#the-preamble-table)); the table is one per layout, keyed by the clefs and keys in force, the font file's content hash and the settings
* `actual_width` — realized width after Stages 3–4 (each system's room shared out among its gaps by Stage 4)

This cache is authoritative at the Stage 3-4 boundary: Stage 3 consumes the records, and produces break assignments and adjustment ratios; Stage 4 fills each system through its gaps' springs to produce `actual` positions; Stage 5 consumes `actual` and never influences Stages 3-4.

#### Cached Invariants

For each stack `i` in a system `[s, t)` with adjustment ratio `r`:

* `r ≥ −1`, so every gap of the stack is at or above its blocking width, and `actual_width_i ≥ min_width_i`
* `actual_width_i` is the sum of the stack's gap widths as Stage 4 places them
* the system's actual widths sum to `available = system_width - fixed(s, t)`, the fixed widths of its records

The cache additionally implies that per-stack metrics are **stable across edits** unless the edited content is in that stack, or in a neighbour joined to it by a constraint across the barline, or is a clef change taking effect at the start of the next measure: the stack's measure draws that clef before its closing barline ([ADR-0055](0055-Horizontal-Spacing.md#the-bar-boundary)), so the change alters its Stage 1 output and its width.

#### Incremental Update Consequences

Edits affect Stages 3-4 only through changes to stack metrics:

1. **Local edit**: modifying or inserting notation in a measure updates only the affected stack's interior (and its neighbour's, where a constraint spans the barline between them) and, depending on what it touches, the records of the barlines on either side. A clef change taking effect at the start of measure M also updates M−1's, since M−1 draws it; Stage 3 needs nothing further for it, since a clef change already forces a full pass ([Exact Re-optimisation After an Edit](#exact-re-optimisation-after-an-edit)). A change to a barline, or to a key or time signature taking effect after it, updates that barline's three records.

2. **Fast path (breaks unchanged)**: Stage 3 is re-run over the cached metrics. If the resulting break configuration is unchanged, then:

   * the adjustment ratio of the system containing the edited stack may change, and with it the `actual_width` of every stack in that system; no other system's ratio changes
   * Stage 4 repositioning and Stage 5 regeneration are confined to that system and to connecting elements that touch it
   * no other systems require recomputation

3. **Ripple path (break changes)**: if the re-run produces a different break configuration:

   * unaffected stacks retain cached metrics, so the DP runs over the same scalar input as before except at the edited stack, and no upstream work is repeated for them
   * the changed breaks are not confined to the neighbourhood of the edit: they may occur after it and before it, and nothing guarantees that the new configuration coincides with the previous one beyond any particular point (see [Layout Is a Function of the Piece](#layout-is-a-function-of-the-piece))
   * `actual_width` recomputation is confined to systems whose membership or width policy changed

#### Practical Complexity

With cached stack metrics, Stage 3 runtime is dominated by DP over **scalars**, not by collision/layout work. Edit-time recomputation is typically:

* **O(size of edited measure)** for upstream recalculation of the edited stack
* plus a Stage 3 re-run: **O(N×K)** scalar segment evaluations over cached metrics, with no collision or layout work for any unchanged stack
* plus **O(K)** (where `K ≈ measures/system`) allocation for each system whose membership or adjustment ratio changed

#### Caches Change No Result

This caching strategy makes recomputation after an edit cheap: re-running Stage 3 costs scalar arithmetic over cached aggregates, and no upstream work is repeated for stacks whose content did not change. The caches are derived from the piece and change no result: a re-run over cached metrics returns exactly what a full pass from scratch returns, and may change breaks anywhere between the locks around the edit ([Layout Is a Function of the Piece](#layout-is-a-function-of-the-piece)).

## Extensions

The baseline specified above is complete and exact on its own. The mechanisms in this section extend it for speed under editing, for editorial control and for layout quality, and two that are not adopted are recorded with the reasons. Each is specified here with its cost and its effect on exactness, and every one that is available keeps the layout a function of the piece ([Layout Is a Function of the Piece](#layout-is-a-function-of-the-piece)). Which are enabled by default, and with which parameters, is decided during implementation by the empirical validation in [Consequences](#consequences) — simple scores, then complex ones, then Elektra — against the criteria below; the one exception is [Feasibility](#feasibility), which states the baseline's own condition.

### Evaluation Criteria

Visual judgement, together with measurements taken on the same scores:

- The distribution of per-system adjustment ratios `r`: minimum, maximum, variance
- The difference between adjacent systems' `r`
- The number of systems
- Running time
- How much room overlapping constraints spanning several columns hold beyond what they need: the same systems solved offline with those constraints imposed exactly, system by system, compared with the springs as Stage 2 reduces them one at a time ([Constraints Spanning Several Columns](#constraints-spanning-several-columns))
- The number of manual interventions (forced breaks, width overrides) needed to reach the layout of a reference engraving: the measure that matters most to an engraver

The test material is chosen for where the difficulty lies: chromatic passages in short values, bars that mix long values with runs of very short ones, vocal scores with dense lyrics, tight orchestral pages, music of gradually changing density, and parts with page turns. Parts with page turns evaluate the weights of [ADR-0060](0060-Page-Turns-in-Parts.md), not Stage 3 alone. The references are printed engravings, not the output of other programs.

These measurements also decide the **defaults of the per-system penalty `l` and the tolerance**, starting from TeX's values ([Optimization Characterization](#optimization-characterization)), and the **stretchability `σ`**, starting from `1/2` ([Calibrating the Adjustment Ratio](#calibrating-the-adjustment-ratio)). The three are judged together, with the badness coefficient, exponent and cap at TeX's values: TeX's constants are meaningful only under the calibration, and `σ` sets the stretch at which a system counts as badly as one at its collision limit.
### Exact Re-optimisation After an Edit

Two tables are kept with the layout: a forward table `F(s)`, the least cost of segmenting stacks `[0, s)` (the DP's `best`), and a backward table `G(t)`, the least cost of segmenting `[t, N)`, computed the same way from the end, with a `next` pointer per entry.

An edit to stack `m` changes the cost of exactly the segments that contain `m`. `F(s)` for `s ≤ m` and `G(t)` for `t > m` involve no such segment and are unchanged. Every segmentation has exactly one segment containing `m`, and by optimal substructure the parts either side of it are independently optimal, so the new optimum is

```
min over feasible [s, t) with s ≤ m < t of   F(s) + cost′(s, t) + G(t)
```

— at most about K² evaluations. Breaks are recovered through `prev` on the left and `next` on the right. The result is exact.

- **Range edits**: an edit that changes every segment intersecting a range `[a, b]` — several adjacent stacks, a width that depends on where a system ends (see [End-of-System Width](#end-of-system-width)), or a constraint spanning a barline ([Constraints Spanning Several Columns](#constraints-spanning-several-columns)) — is re-optimised by a forward DP over the window `[a − K, b + K]`, seeded from `F` and closed with `G`: O((b − a + 2K) × K).
- **A barline's records**: an edit that changes them alters every segment in which the barline is inner (`mid[k]`), every segment that starts there (`start[k]`) and every segment that ends there (`end[k]`). It is a range edit over the stacks on either side of the barline.
- **Full passes**: a change of clef or key signature alters the preamble table's entry for every later barline, and a key signature change alters the accidentals of later measures ([ADR-0035](0035-Remembered-Alterations.md)); a change to locks, or to forced or prevented breaks, changes the problem's parts or its candidates. These re-run Stage 3 in full.
- **Refresh**: after an edit, `F(s)` for `s > m` and `G(t)` for `t ≤ m` are stale. They are recomputed off the edit's critical path, O(N×K), or lazily: the next edit at `m₂` needs only the part of each table between the two edits.
- **Backward early termination** stops at the widest place's width, as the forward search does ([Key Implementation Notes](#key-implementation-notes)), so it needs no assumption on widths.
- **Places**: where widths differ by place, both tables are kept per (breakpoint, place class), and the minimum is taken over the class as well: `min over s ≤ m < t and c of F(s, c) + cost′(s, t, c) + G(t, next(c))`. The result is exact.
- **Ties** are resolved as [Deterministic Tie-Breaking](#deterministic-tie-breaking) specifies, which both the full pass and re-optimisation apply, so a piece produces the same layout however its edits arrived ([Layout Is a Function of the Piece](#layout-is-a-function-of-the-piece)).
- **Parts** keep the pages that an edit does not touch, and choose the sequence of pages again ([ADR-0060 §After an Edit to a Part](0060-Page-Turns-in-Parts.md#after-an-edit-to-a-part)).

### Stability Term

**Not adopted.** A stability term adds to each segment's demerits a charge for departing from an anchored previous layout: `d″(s, t) = d(s, t) + λ × D(s, t)`, where `D` is, for example, 1 when `s` is not a break of the anchor. `D` depends only on the segment, so the result is exact for `d + λD`, but that objective takes an earlier output as an input. The layout becomes a function of the piece and of the anchor, and the anchor a function of the route by which the piece was reached, so two routes to the same piece can give different layouts. Persisting the anchor with the piece and undoing its moves with the edits that caused them makes the result reproducible for one history, not independent of history. And wherever the term changes the result, the layout it keeps has higher demerits than the layout the piece calls for.

It contradicts [Layout Is a Function of the Piece](#layout-is-a-function-of-the-piece), and no form of it is planned. Breaks stay where they are only where the user fixes them, with locks, forced breaks or a frozen system, which are part of the piece; how a client keeps the user oriented when breaks move is presentation.

### Frozen Systems

A system the user freezes keeps its breaks: its start and end become forced breaks and breaks at its inner barlines are forbidden, using the forced breaks and forbidden barlines of [Editorial Control Mechanisms](#editorial-control-mechanisms). A freeze decides where the system breaks, never where it stands on the page: only a lock fixes a measure to its place. A freeze is a constraint, so the result is exact over the configurations that respect it, and where every place is alike it reduces work by partitioning the problem, each partition keeping its own `F` and `G`. Freezes are anchored to measure identity.

**The tolerance.** A frozen system has exactly one segmentation, so the tolerance does not apply to it: it is accepted at the badness its adjustment ratio gives.

**Drags.** A drag inside a frozen system is clamped at `r = −1`, as [ADR-0055](0055-Horizontal-Spacing.md#user-inputs) clamps column drags; at `r = −1` no gap has room left to give. A barline drag changes ideal widths only, which leaves `Σ min` as it was, so it never makes the system infeasible. A barline drag freezes its system while the drag lasts, since it changes measures' widths and with them the stacks' sums ([Editorial Control Mechanisms](#editorial-control-mechanisms)). A drag of a frozen system's start or end changes the system's own margin, which follows its measures ([Variable System Widths](#variable-system-widths)), and never the measures themselves. Where that drag, or a drag of the page's margins, leaves the system narrower than its minimum, it overshoots ([Feasibility](#feasibility)).

Whether the freeze remains after the drag is an application setting ([ADR-0043](0043-Frontend-Settings.md)), each user's own and off by default, and Ooloi supports both. It is no setting of the piece: changing it changes nothing in a piece, only what that user's next drag leaves behind, and one participant's choice never decides what another's drags do. Off, the freeze ends with the drag, however the drag ends, a lost connection included: the layout is then that of the piece as the drag left it, with what the drag set, a transfer or an override, and no freeze, exactly as if that piece had been reached any other way. What the drag set applies in whichever system its measures then fall, and breaks before and after the edit may move ([Layout Is a Function of the Piece](#layout-is-a-function-of-the-piece)). On, the freeze remains until the user removes it: it is layout data like any other freeze, the system keeps its breaks, and the drag changes nothing beyond it.

**An edit that makes a frozen system infeasible.** Two responses are excluded. Refusing the edit would need formatting inside the edit's transaction, whereas formatting runs after an edit has committed ([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md#computational-scaling-characteristics)), and it would let the layout veto a musical edit ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md)). Deleting the freeze would have formatting discard layout the user set. The freeze is kept, and the system overshoots instead: it is set at `r = −1`, every gap at its blocking width, and runs past its place's right edge, as any system that cannot fit does ([Feasibility](#feasibility)).

### Consistency Between Adjacent Systems

**Not adopted.** Neither form below is part of the baseline, and neither is planned. Badness is cubic and demerits square it, so under an exact optimum a cramped system survives next to a loose one only when every alternative costs more in total. Where that happens, an evenness term can only buy uniformity by distorting other systems, and the known risk recorded below is exactly that. TeX needs fitness classes because a line holds dozens of words; a system holds a handful of bars, and the cost already does most of the work. Both exact forms below compare a system with its neighbour in the same layout, not with an earlier layout, so they would keep the layout a function of the piece: the objection to them is musical, not structural. The forms are recorded so that the decision can be revisited if the validation shows adjacent systems that the cost fails to catch.

Two exact forms, each needing more DP state than the baseline:

- **Fitness classes**: each system is classified by its adjustment ratio `r` into a small number of bands, and adjacent systems whose bands differ by more than one are penalised. One node per (breakpoint, class): about ×4 state and work with four classes.
- **Squared difference of adjacent adjustment ratios**: `μ × (r(s, t) − r(q, s))²`, where `[q, s)` is the preceding system. The state is the (start, end) of the last system: N×K states with K transitions each, O(N×K²) — about 180,000 evaluations at N = 800, K = 15.

Keeping one node per breakpoint while adding an adjacency term makes the result an approximation (see [Comparison](#comparison)). The term carries a known risk, recorded in a comment in LilyPond's `lily/gourlay-breaking.cc`: where music becomes gradually denser, a uniformity requirement drives cramped lines to become more cramped, because the step from a cramped line of three measures to a loose line of two is large. Scores of gradually changing density are part of the evaluation of either form.

### Ending Classes and Looseness

- **Ending classes**: the class idea applied to the kind of boundary a system ends on — a phrase end, a rehearsal mark, the end of a movement. A penalty that depends only on the boundary needs no classes; `break-penalty-fn` already expresses it. Classes are needed only when the cost depends on the preceding system's ending, and multiply the state by the number of kinds.
- **Looseness**: a user control asking for more or fewer systems than the optimum. The system count joins the state, one node per (breakpoint, count): O(S×N×K), which is O(N²) with S ≈ N / K — about 640,000 evaluations at N = 800. Exact.

### Fitting Rules

Two steps are kept apart. **Ideal spacing** is derived within each stack from the durations of its notes and tuplets, in Stage 2 from the rhythm Stage 1 records ([ADR-0055](0055-Horizontal-Spacing.md#ideal-widths)). **Fitting** puts measures onto systems and makes their widths fill each system; Stage 3 decides it and Stage 4 applies it. The breaking decision depends on the fitting rule, because the DP judges each candidate system by its feasibility and cost under that rule.

Each column gap is a spring with three kinds of parameter ([Gaps as Springs](#gaps-as-springs)):

- its **ideal width**, which is where duration enters;
- its **blocking width**, which is where collision enters;
- its **elasticity**, its stretch and shrink, which decide how the ideal widths give way when a system is looser or tighter than they are.

A fitting rule is a choice of elasticity.

**The baseline: springs.** Stretch `σ × w_j`, shrink `max(0, w_j − b⁰_j)`. Under stretching, gaps free to stretch keep their proportions and prestretched gaps join at their kinks. Under compression every gap gives up the same share of its room above its own minimum: where long values have more room, they give up more, and the rhythmic hierarchy flattens; a gap with no room stays where it is and the others absorb the compression, and a raised gap stops where its constraint binds. Every gap is at its blocking width by `r = −1`, and only raised gaps get there sooner. This is the elasticity Stage 3 prices with. Stage 4 places a compressed system otherwise, in proportion to its ideal widths at a ratio of its own, as LilyPond's musical springs compress ([Width Allocation](#width-allocation-applying-the-adjustment-ratio), [The Spring Model](#the-spring-model)).

**Alternatives**, kept as candidates for the validation:

1. **Proportional, normalised by the tightest gap**. Stretch `σ × w_j`, shrink `(1 − max ρ) × w_j` with `ρ = max_j(b_j / w_j)` over the segment, carried as a running extremum, and feasibility `r ≥ −1`. One scale factor per system, so ratios between ideal widths are kept under compression as well as under stretching. It requires `b_j ≤ w_j` for every gap, and one gap at its minimum blocks compression of its whole system.
2. **Even**. Every gap has the same stretch and shrink. Under stretching, short values gain proportionally more and the hierarchy flattens; under compression, they lose proportionally more and it sharpens. Shrink is normalised by the gap with the least room, as in rule 1.
3. **Duration-weighted shrink**. Shrink `κ × v(d_j) × w_j`, weighted by a function of the gap's duration so that, for example, shorter values compress first. Under springs no cap is needed: a gap that reaches its minimum blocks there and the others carry on. Gaps then block at different ratios, so the shrinking side acquires kinks of its own and is solved like the stretching side; `r = −1` needs a definition of its own, for example the ratio at which the last gap blocks. The weighting `v` and the scale `κ` are decided with the rule.
4. **Air-only stretch**. Stretch proportional to the space between bare noteheads, `σ × (w_j − n)` with `n` a notehead's width, rather than to the whole ideal width, so that long values take most of any stretching. It is the stretch weight, which decides where a stretched system's room goes, in Stage 4, without entering the price ([ADR-0055](0055-Horizontal-Spacing.md#the-stretch-weight)). As a rule for pricing it is not adopted: the breaker would then judge a system's looseness by where the weights put the room, and they would move breaks.

Whether the hierarchy should sharpen or flatten under compression is an engraving question, decided by the empirical validation rather than by the model; which values take the stretch is decided by the stretch weights: only the white space between noteheads. The baseline is the rule this ADR's formulas and code carry for pricing; none of the alternatives is chosen until the validation decides.

**All of them keep the DP exact.** Each system's cost still depends on the segment alone, and `r` is the solution of a piecewise-linear equation built from prefix sums and the segment's kinks. Under rules 1 and 2 the shrinking side is one division; under the baseline and rule 4 it is one division in a segment without raised gaps and piecewise in one with them; rule 3 makes it piecewise in every segment. A piecewise shrinking side is solved exactly by the same walk as the stretching side. Under any rule, Stage 4 fills the system through each gap's own spring, under stretching as the stretch weights shape it.

**Who pays.** The adjustment ratio is one value for the whole system, so when a bar needs more room than its proportions give it (a run of thirty-second notes between a half note and a quarter, say), the cost is shared by every gap in the system according to its elasticity, including gaps several bars away. An engraver might prefer the long notes of the same bar to pay. That is a choice between consistency, where the same duration is treated alike across the system, and locality, where each bar settles its own debts. Locality belongs where ideal widths are formed, in Stage 2, before any fitting begins ([ADR-0055](0055-Horizontal-Spacing.md#h18-locality-within-a-bar)), and needs no change to Stage 3. The baseline is consistency; the validation decides whether locality is needed.

**The raster.** Gaps lie between columns of the stack's vertical raster, one column for each rhythmic position in any stave, and a gap's blocking width is the largest over the staves, so an accidental in one stave widens that column in every stave. Under compression the columns differ according to need; as the system loosens, columns held open by accidentals stop growing while the others catch up, until the grid is even again. No separate policy is specified; the validation decides whether one is needed.

The evaluation covers systems with one dense or incompressible measure among sparse ones, chromatic passages in short values, bars that mix long values with runs of very short ones, the behaviour of the rhythmic hierarchy under stretching and under compression, consistency in complex rhythmic contexts, and the proportionality each rule gives up.

### Feasibility

Under the baseline a system is feasible exactly when its gaps' blocking widths fit:

```
Σ min_i ≤ available          (equivalently, r ≥ −1)
```

The condition is necessary and sufficient. Every gap's shrink is its room above its own minimum, so at `r = −1` every gap is at its blocking width, a raised gap having reached it sooner and held it, and no gap is ever below it. It comes from prefix sums in O(1), and it is the same point as Knuth–Plass's limit on shrinking ([Calibrating the Adjustment Ratio](#calibrating-the-adjustment-ratio)).

Under rule 1 of [Fitting Rules](#fitting-rules), one scale factor applies to every gap, and the sufficient condition is the largest column ratio, `scale ≥ max_j(b_j / w_j)` over the segment. A stack could pass a stack-level check while one of its columns collided, so every stack would have to carry that ratio. Under the springs no such ratio is needed.

**When nothing fits.** `r` is never below −1. Where a part of the problem has no segmentation at `r ≥ −1`, because a measure is wider than its place, or because the measures before a lock cannot fit the places before its place, the systems that cannot fit are set at `r = −1`, every gap at its blocking width, so that nothing collides, and run past their place's right edge: they *overshoot*. The part is broken again, a candidate whose minimums do not fit its place taken at `r = −1` with its overshoot, `fixed(s, t) + min(s, t) − system_width`, and the search scanning every start: the result is the segmentation of least total overshoot, then of least demerits, then the tie-break. Overshoot is a sum over systems, so the result is exact; wherever a segmentation fits, its overshoot is 0 and the result is the ordinary one. The user is warned of overcramped measures; what counts as overcramped, and what follows from it, is not yet specified.

### End-of-System Width

The width at a system's end that depends on where the system breaks is `end[t]`, the end record of the barline the system ends at: the [postamble](#the-postamble-system-end-width) block, and the end corrections of [ADR-0058](0058-Variants-at-a-Break.md#break-forms-of-constraints-across-a-barline) V5. It depends only on the segment's end, costs one lookup per segment, is constant across the inner loop for fixed `t`, and keeps the result exact ([ADR-0058](0058-Variants-at-a-Break.md#what-stage-3-receives)). An edit that changes it alters every segment ending at `t` as well as those containing the edited stack, so it is a range edit for [Exact Re-optimisation After an Edit](#exact-re-optimisation-after-an-edit).

### Joint System and Page Breaking

In a score, the design separates system breaking from page breaking ([ADR-0028 §Trade-offs](0028-Hierarchical-Rendering-Pipeline.md#trade-offs)). The alternative is for Stage 3 to emit the best breaking for each system count — one node per (breakpoint, count), O(S×N×K) — and for Stage 6 to choose among them, as LilyPond's optimal page breaker does. Stage 6 would then need the heights of systems that only exist for the breaking Stages 4 and 5 actually build. The ways of supplying them each give something up:

- **Estimated heights**, as LilyPond's "pure" heights are: the breaking is chosen on estimates, and the real heights may not match — a page may overflow, or a better choice may have existed. Correcting it by re-running Stage 6 in a way that can change the breaking is iteration, which the pipeline excludes.
- **Every candidate built**: Stages 4 and 5 run for each candidate breaking, so Stage 6 chooses on real heights. Exact and unidirectional, but Stage 5 runs once per candidate; limited to a few counts around the optimum (`S − 1`, `S`, `S + 1`), it multiplies that work by the number of candidates.
- **Separation**, the design for scores: system breaks are chosen without pages in view, and pages can only end at system boundaries Stage 3 produced.

A fourth way gives none of this up, and is the design for parts: **systems built as the search asks for them**. Every page has an estimate it can never cost less than, only the pages the best layout depends on are worked out, on real heights, and the result is exact ([ADR-0060](0060-Page-Turns-in-Parts.md)). It builds 15 to 18 systems for each one used, which one stave makes cheap. A score's systems have many staves, and whether its pages are chosen this way is not decided.

**Places beyond the first page.** A system's width is its place's ([Variable System Widths](#variable-system-widths)), and its place is its position on its page, which depends on how many systems the pages before it hold: Stage 6's decision, made after Stage 3. Stage 3 counts a candidate's place by the systems before it, as on one page. That is exact for every place the first page holds, its first among them, and not beyond, where the count and the position on the page part at each page break. Where every inset lies on the first page, at a place that page holds, nothing is lost: every place beyond takes the margins. How places beyond the first page reach Stage 3 is not yet specified for a score; in a part they are known, since a page's systems are chosen with the page. Stage 3's place classes already count systems, up to the last place with an inset ([Core Dynamic Programming Structure](#core-dynamic-programming-structure-stage-3)), as the alternative above counts them for Stage 6.

Determinism holds under all four. Which of them scores take is decided by the same evaluation, and any but separation changes the ADR-0028 trade-off as well as this ADR.

## Implementation

### Core Dynamic Programming Structure (Stage 3)

The following implementation performs **Stage 3: System Breaking** - distributing measure stacks across systems:

```clojure
(defn pair<
  "Lexicographic order on [primary secondary] cost pairs."
  [[c1 k1] [c2 k2]]
  (or (< c1 c2)
      (and (== c1 c2) (< k1 k2))))

(def knuth-plass-parameters
  "Segment cost parameters, as documented starting points; the empirical
   validation decides them. All but :stretchability are TeX's, and are
   meaningful only under the calibrated adjustment ratio."
  {:badness-coefficient 100N  ;; c: badness ≈ c × |r|^e
   :badness-exponent 3        ;; e: an integer, so badness stays an exact rational
   :badness-cap 10000N        ;; b_max: "infinitely bad"
   :line-penalty 10N          ;; l: added to every system; favours fewer systems
   :tolerance 200N            ;; bound on badness beyond which a segment is infeasible
                              ;; (plain TeX's \tolerance); nil = no bound
   :stretchability 1/2})      ;; σ: stretch per unit of ideal width; an ordinary
                              ;; gap is at (1 + σ) × w at r = 1

(defn gap-width
  "Width of a gap with ideal width w, blocking width b and stretch weight s
   at adjustment ratio r: stretch σ × s, shrink max(0, w − b0), b0 its own
   blocking width, which is b unless a constraint spanning several columns
   has raised b above it. Stage 3 prices with s = w, the baseline springs;
   Stage 4 places a stretched system with each gap's stretch weight."
  ([w b s r sigma] (gap-width w b s r sigma b))
  ([w b s r sigma b0]
   (if (neg? r)
     (max b (+ w (* r (max 0N (- w b0)))))
     (max b (+ w (* r sigma s))))))

(defn stack-summary
  "Sums a sequence of gaps {:w ideal, :b blocking}, with :b0, its own
   blocking width, where a constraint has raised :b above it: the springs of
   a record, or of a span (see Interface Contract)."
  [gaps]
  (reduce (fn [acc {:keys [w b b0]}]
            (cond-> (-> acc
                        (update :min + b)
                        (update :natural + (max w b)))
              (<= b w) (update :ordinary-ideal + w)
              (and (<= b w) b0 (< b0 b)) (update :raised conj [w b b0])
              (> b w)  (update :prestretched conj [w b])))
          {:min 0N :natural 0N :ordinary-ideal 0N :prestretched [] :raised []}
          gaps))

(defn add-kinks
  "Adds prestretched gaps to a sorted map {kink Σs}. Each gap is [w b],
   priced with stretch weight s = w, or [w b s]: its kink is (b − w) / (σ × s),
   the ratio at which it starts to stretch, and from there it stretches by
   σ × s. A gap of zero weight is fixed space: it never stretches and has no
   kink."
  [kinks prestretched sigma]
  (reduce (fn [m [w b s]]
            (let [s (or s w)]
              (if (zero? s)
                m
                (update m (/ (- b w) (* sigma s)) (fnil + 0N) s))))
          kinks
          prestretched))

(defn add-shrink-kinks
  "Adds raised gaps to a sorted map {shrinking-kink Σshrink}. Each gap is
   [w b b0]: it shrinks by w − b0 from r = 0 and blocks at its shrinking
   kink (b − w) / (w − b0), between -1 and 0, where it reaches b."
  [kinks raised]
  (reduce (fn [m [w b b0]]
            (update m (/ (- b w) (- w b0)) (fnil + 0N) (- w b0)))
          kinks
          raised))

(defn solve-ratio
  "The least adjustment ratio r at which a segment's gaps fill `available`,
   or nil when they cannot (available < Σ min). min and natural are the
   segment's sums, ordinary-stretch the stretch weight of its ordinary gaps
   (their ideal width, when Stage 3 prices a segment); kinks is its sorted
   map {kink Σs}, and shrink-kinks the sorted map {shrinking-kink Σshrink}
   of its raised gaps. Exact: rationals in, rational out."
  ([available min natural ordinary-stretch kinks sigma]
   (solve-ratio available min natural ordinary-stretch kinks sigma (sorted-map)))
  ([available min natural ordinary-stretch kinks sigma shrink-kinks]
   (cond
     (< available min) nil

     (= available natural) 0N

     (= available min) -1N

     ;; Shrinking: every gap gives up the same share of its room above its own
     ;; minimum, all of it at r = -1, and a raised gap stops at its shrinking
     ;; kink. From r = 0 the slope is every ordinary gap's shrink, Σ natural −
     ;; Σ min and what the raised gaps were raised by; at each shrinking kink,
     ;; walked downwards, it drops by the shrink of the gaps that block there.
     ;; The first piece is the fast path; without raised gaps, one division.
     (< available natural)
     (loop [width natural
            r0 0N
            slope (reduce (fn [x [k h]] (+ x (* h (+ 1 k)))) (- natural min) shrink-kinks)
            ks (rseq shrink-kinks)]
       (let [[k h] (first ks)
             reach (when k (+ width (* slope (- k r0))))]
         (if (or (nil? k) (>= available reach))
           (+ r0 (/ (- available width) slope))
           (recur reach k (- slope h) (next ks)))))

     ;; Stretching: ordinary gaps stretch from r = 0; each prestretched gap
     ;; joins at its kink. The first piece is the fast path. A positive ideal
     ;; width for every interior, and a positive stretch weight wherever an
     ;; ideal width is positive, guarantee a positive slope once all kinks are
     ;; passed.
     :else
     (loop [width natural
            r0 0N
            slope (* sigma ordinary-stretch)
            ks (seq kinks)]
       (let [[k s] (first ks)
             reach (when k (+ width (* slope (- k r0))))]
         (if (or (nil? k) (<= available reach))
           (+ r0 (/ (- available width) slope))
           (recur reach k (+ slope (* sigma s)) (next ks))))))))

(defn badness
  "Badness of a system with adjustment ratio r: c × |r|^e, capped at b_max.
   A function of r alone, not weighted by content."
  [r {:keys [badness-coefficient badness-exponent badness-cap]}]
  (min badness-cap
       (* badness-coefficient
          (reduce * 1N (repeat badness-exponent (abs r))))))

(defn demerits
  "Knuth–Plass demerits of a system of badness b whose break has penalty p.
   Forced breaks are never priced: no system spans one."
  [b p {:keys [line-penalty]}]
  (let [lb (+ line-penalty b)
        d (* lb lb)]
    (cond (pos? p) (+ d (* p p))
          (neg? p) (- d (* p p))
          :else d)))

(defn add-records
  "Adds records: their fixed widths and sums add, and their prestretched
   pairs and raised triples are concatenated."
  [records]
  (reduce (fn [acc r]
            (-> acc
                (update :fixed + (:fixed r 0N))
                (update :min + (:min r 0N))
                (update :natural + (:natural r 0N))
                (update :ordinary-ideal + (:ordinary-ideal r 0N))
                (update :prestretched into (:prestretched r))
                (update :raised into (:raised r))))
          {:fixed 0N :min 0N :natural 0N :ordinary-ideal 0N :prestretched [] :raised []}
          records))

(defn find-optimal-breaks
  "Finds optimal system breaks for one part of the problem by dynamic
   programming over the records of ADR-0058, each candidate system against
   the width of its place.

   Input:
   - input: {:stacks [{:interior record} ...]
             :barlines [{:mid record, :end record, :start record} ...]
             :forbidden #{barline ...}
             :forced #{barline ...}}
            (see Interface Contract); :forbidden, optional, holds the
            barlines at which no break may fall, :forced, optional, those
            no system may span
   - page: {:width w             ;; the width between the margins
            :place-widths {p w}  ;; the width of each place with an inset
            :first-place p0      ;; the place of the part's first system
            :systems n}          ;; optional: the number of systems the part
                                 ;; must take, as the part before a lock must
           in stave spaces (Variable System Widths)
   - break-penalty-fn: Optional. Function (fn [stacks s t] -> ratio)
                       Returns the penalty p for selecting segment s..t-1 as a system;
                       it enters the demerits as +p² or -p²
                       Default: (constantly 0N) - no editorial preferences
   - params: Optional. Segment cost parameters; default knuth-plass-parameters.
             With :overshoot set, the pass of Feasibility (not shown): a
             candidate whose minimums do not fit its place is taken at
             r = -1, each state's cost carries its total overshoot first, and
             the search scans every start

   Output:
   - {:breaks [break-positions], :ratios [adjustment ratio per system],
      :places [place per system], :cost total-demerits-ratio},
     or nil when the part has no segmentation"

  ([input page]
   (find-optimal-breaks input page (constantly 0N)))

  ([input page break-penalty-fn]
   (find-optimal-breaks input page break-penalty-fn knuth-plass-parameters))

  ([{:keys [stacks barlines forbidden forced] :or {forbidden #{} forced #{}}}
    {:keys [width place-widths first-place systems] :or {place-widths {} first-place 1}}
    break-penalty-fn params]
   (let [n (count stacks)
         tolerance (:tolerance params)
         sigma (:stretchability params)
         quantities [:fixed :min :natural :ordinary-ideal]
         interior #(get-in stacks [% :interior])
         mid #(get-in barlines [% :mid])        ;; nil for barline 0
         start #(get-in barlines [% :start])
         end #(get-in barlines [% :end])

         ;; Stage 3 derives its sums once, in O(N) (ADR-0058, What Stage 3
         ;; Receives): u[i] = interior[i] + mid[i], with mid[0] empty, U its
         ;; prefix sums, and delta[s] = start[s] - mid[s]. A segment's sum of a
         ;; quantity is U[t] - U[s] + delta[s] + end[t]: O(1).
         ;; CRITICAL: Use 0N to maintain ratio domain
         U (into {} (for [q quantities]
                      [q (vec (reductions + 0N (map #(+ (get (interior %) q) (get (mid %) q 0N))
                                                    (range n))))]))
         delta (fn [s q] (- (get (start s) q) (get (mid s) q 0N)))
         segment (fn [s t q] (+ (- (nth (U q) t) (nth (U q) s)) (delta s q) (get (end t) q)))

         ;; What a record certainly takes from a system: its fixed width and
         ;; its minimum
         weight #(+ (:fixed %) (:min %))

         ;; Tie-break terms: element t is 2^-t, the secondary cost of a
         ;; segment ending at breakpoint t
         tie-term (vec (reductions (fn [x _] (/ x 2)) 1N (range n)))

         ;; Places: a candidate system's width depends on its place, the
         ;; part's first place plus the number of systems before it in the
         ;; part, so that number, its class c, joins the state. Places past
         ;; the last one with an inset are alike, so c counts no further than
         ;; that, unless the part must take an exact number of systems
         last-inset (reduce max 0 (keys place-widths))
         top (or systems (max 0 (- (inc last-inset) first-place)))
         next-class (fn [c] (if systems (inc c) (min top (inc c))))
         width-of (fn [c] (get place-widths (+ first-place c) width))
         ;; the widest place, against which the search stops
         widest (reduce max width (vals place-widths))

         ;; State arrays: for each prefix length t, a map from class to the
         ;; best [cost tie] pair reaching it, absent = unreachable; prev holds
         ;; {class [s class-before]}, ratio {class r of the system ending at t}
         ;; Length n+1 where index t represents prefix of length t
         best (transient (vec (repeat (inc n) {})))
         prev (transient (vec (repeat (inc n) {})))
         ratio (transient (vec (repeat (inc n) {})))]

     ;; Base case: the empty prefix, no system yet
     (assoc! best 0 {0 [0N 0N]})

     ;; For each prefix length t (represents stacks 0..t-1); no system ends
     ;; at a barline where a break is forbidden
     (doseq [t (range 1 (inc n))
             :when (or (= t n) (not (forbidden t)))]

       ;; Try previous break at prefix length s (represents stacks 0..s-1)
       ;; System contains stacks s..t-1. Each step leftwards extends the
       ;; segment by stack s and, below t, the barline after it: their
       ;; prestretched gaps join the accumulated kinks in O(P_s log P), their
       ;; raised gaps the accumulated shrinking kinks likewise, and their
       ;; weights the bound
       (loop [s (dec t)
              inner-kinks (sorted-map)
              inner-shrink-kinks (sorted-map)
              bound 0N]
         (when (>= s 0)
           (let [inner? (< (inc s) t)
                 inner-kinks (cond-> (add-kinks inner-kinks (:prestretched (interior s)) sigma)
                               inner? (add-kinks (:prestretched (mid (inc s))) sigma))
                 inner-shrink-kinks (cond-> (add-shrink-kinks inner-shrink-kinks (:raised (interior s)))
                                      inner? (add-shrink-kinks (:raised (mid (inc s)))))
                 bound (cond-> (+ bound (weight (interior s)))
                         inner? (+ (weight (mid (inc s)))))]

             ;; Early termination (ADR-0058): the bound counts only the records a
             ;; system starting at s certainly uses inside it, its interiors and
             ;; the mids of its inner barlines. It never decreases as s moves
             ;; left, and it leaves out start[s] and end[t], which are
             ;; non-negative, so it never exceeds fixed(s,t) + min(s,t) and never
             ;; prunes a feasible segment. It never counts mid[s], a record a
             ;; system starting at s does not use. It is compared with the
             ;; widest place, which does not depend on s
             (when (<= bound widest)

               ;; No system starts at a barline where a break is forbidden
               (when (and (or (zero? s) (not (forbidden s)))
                          (seq (nth best s)))
                 (let [fixed (segment s t :fixed)
                       ;; The segment's kinks on either side: the accumulated ones,
                       ;; and those of start[s] and end[t] for this candidate alone
                       kinks (-> inner-kinks
                                 (add-kinks (:prestretched (start s)) sigma)
                                 (add-kinks (:prestretched (end t)) sigma))
                       shrink-kinks (-> inner-shrink-kinks
                                        (add-shrink-kinks (:raised (start s)))
                                        (add-shrink-kinks (:raised (end t))))
                       p (break-penalty-fn stacks s t)]

                   ;; The candidate in each class s is reached in, at the width
                   ;; of the place that class gives it
                   (doseq [[c [prefix-cost prefix-tie]] (nth best s)
                           :when (or (nil? systems) (< c systems))]

                     ;; The adjustment ratio, or nil when the minimums do not fit
                     ;; after the records' fixed widths: r >= -1 is feasibility
                     (when-let [r (solve-ratio (- (width-of c) fixed)
                                               (segment s t :min)
                                               (segment s t :natural)
                                               (segment s t :ordinary-ideal)
                                               kinks
                                               sigma
                                               shrink-kinks)]
                       (let [b (badness r params)]

                         ;; Tolerance: badness within the optional bound
                         (when (or (nil? tolerance) (<= b tolerance))
                           ;; Demerits from badness, the per-system penalty and the
                           ;; break's penalty. The records' fixed widths enter only
                           ;; through the available width, and so through r
                           (let [d (demerits b p params)
                                 c' (next-class c)
                                 candidate [(+ prefix-cost d)
                                            (+ prefix-tie (nth tie-term t))]
                                 current-best (get (nth best t) c')]

                             ;; Update if the candidate pair is lexicographically smaller
                             ;; (absent = infinity); ties in cost are resolved by the
                             ;; secondary term
                             (when (or (nil? current-best)
                                       (pair< candidate current-best))
                               (assoc! best t (assoc (nth best t) c' candidate))
                               (assoc! prev t (assoc (nth prev t) c' [s c]))
                               (assoc! ratio t (assoc (nth ratio t) c' r))))))))))

               ;; No system spans a forced barline: the search for t ends at
               ;; the latest one before it
               (when-not (forced s)
                 (recur (dec s) inner-kinks inner-shrink-kinks bound)))))))

     ;; The result: the whole part, in the class its exact number of systems
     ;; gives, or in its best class; nil when none is reachable
     (let [prev (persistent! prev)
           ratio (persistent! ratio)
           ends (nth best n)
           c (if systems
               (when (contains? ends systems) systems)
               (when (seq ends)
                 (key (reduce (fn [a b] (if (pair< (val b) (val a)) b a)) ends))))]
       (when c
         (let [{:keys [breaks ratios]} (reconstruct-breaks prev ratio n c)]
           {:breaks breaks
            :ratios ratios
            :places (mapv #(+ first-place %) (range (count breaks)))
            :cost (first (get ends c))}))))))
```

**A segment's sums explained:**

For each candidate segment [s, t):
1. Skip it if a break is forbidden at barline `s` or `t`
2. Take each sum from the derived prefix sums, `X(s,t) = U[t].X − U[s].X + δ[s].X + end[t].X`, in O(1) ([ADR-0058](0058-Variants-at-a-Break.md#what-stage-3-receives))
3. Compute `available = system_width − fixed(s,t)`, at the width of the candidate's place
4. Check feasibility: `min(s,t) ≤ available`
5. Solve for the adjustment ratio `r`: one division until the segment's first kink on the side `available` lies, the greatest shrinking kink when shrinking and the least kink when stretching; beyond it, the kinks in order, those of the interiors and inner mids accumulated as `s` moves left, and those of `start[s]` and `end[t]`
6. Compute its badness and, within the tolerance, the system's demerits; the records' fixed widths are fixed overhead and enter only through `available`

The records' fixed widths are reserved space outside the springs; they do not participate in cost computation. `δ` is Stage 3's private arithmetic, not part of the contract: the records hold each form whole.

**Feasibility condition:**

Under the baseline, `Σ min_i ≤ available` is **necessary and sufficient**: every gap's shrink is its room above its own minimum, so at `r = −1` every gap is at its blocking width, and none is ever below it ([Feasibility](#feasibility)). `solve-ratio` returns nil exactly when it fails.

**The page, as Stage 3 receives it** ([Variable System Widths](#variable-system-widths)):

```clojure
;; No insets: every system as wide as the margins allow
{:width 160N}

;; The first system inset at the left, as Ondine's stands behind "PIANO"
{:width 160N :place-widths {1 148N}}

;; A new movement's first system at place 3, inset, its measure locked there
{:width 160N :place-widths {3 150N}}   ;; with locks {32 3}
```

The DP subtracts the fixed widths of each candidate system's records from its place's width to determine the space the springs fill.

### Solving for the Adjustment Ratio

`solve-ratio` finds the least `r` at which a segment's gaps fill the available width ([Gaps as Springs](#gaps-as-springs)):

- **Infeasible**: `available < Σ min`, so no `r ≥ −1` fits. At `available = Σ min`, `r = −1`.
- **Shrinking**: from `r = 0` the segment shrinks at `Σ shrink` per unit of `r`, `Σ natural − Σ min` and what its raised gaps were raised by ([Gaps as Springs](#gaps-as-springs)). At each shrinking kink, in decreasing order, the slope drops by the shrink of the raised gaps that block there. The walk stops on the piece that contains `available`, and `r` is one division on it. Without raised gaps, the common case, `Σ g_j(r)` is linear on `[−1, 0]` and `r = (available − Σ natural) / (Σ natural − Σ min)`.
- **Stretching**: from `r = 0` the segment grows at `σ × Σ ordinary ideal` per unit of `r`. At each kink, in increasing order, the slope grows by `σ × w` for the prestretched gaps that start to stretch there. The walk stops on the piece that contains `available`, and `r` is one division on it. When `available` is reached before the first kink, which is the common case, this is the fast path and costs what one scale factor per system does ([Fitting Rules](#fitting-rules), rule 1).

Each walk visits only the kinks between 0 and `r`. A balanced tree over the kinks carrying running sums would find the piece in O(log P) for `P` prestretched or raised gaps in the segment; the linear walk is specified for clarity, since a segment holds few such gaps and `r` passes few of them within any reasonable tolerance.

Every quantity is a rational, so `r` is exact and identical on every platform. The same function serves Stage 2, which uses it to reduce [constraints spanning several columns](#constraints-spanning-several-columns), and Stage 4, which uses it with each gap's stretch weight in place of its ideal width to place a stretched system ([Width Allocation](#width-allocation-applying-the-adjustment-ratio)).

### Segment Cost Computation

Once `r` is known, the system's cost follows ([Optimization Characterization](#optimization-characterization)):

```
r = least r with Σ g_j(r) = available
b = min(b_max, c × |r|^e)
d = (l + b)² ± p²
```

```clojure
;; Segment cost (inline in DP loop, for a feasible segment)
(let [available (- system-width (segment s t :fixed))
      r (solve-ratio available
                     (segment s t :min) (segment s t :natural) (segment s t :ordinary-ideal)
                     kinks sigma shrink-kinks)
      b (badness r params)
      d (demerits b (break-penalty-fn stacks s t) params)]
  ...)
```

This is the canonical cost definition under the ADR's contract, not an optimisation of a more complex one. The `r` it uses is Stage 3's price of the system; Stage 4 places the system at a ratio of its own, in proportion to the ideal widths under compression and through the stretch weights under stretching, and never changes `r` ([Width Allocation](#width-allocation-applying-the-adjustment-ratio)).

### Width Allocation Implementation

```clojure
(defn proportional-width
  "Width of a gap with ideal width w and blocking width b as Stage 4 places a
   compressed system at ratio r in [-1, 0]: in proportion to its ideal
   width, never below its blocking width."
  [w b r]
  (max b (* w (+ 1 r))))

(defn proportional-ratio
  "The least ratio r in [-1, 0] at which gaps {:w ideal, :b blocking}, each
   (proportional-width w b r), fill available, between their blocking widths
   and their natural widths; nil below their blocking widths. Every ordinary
   gap gives up its ideal width in proportion to r and stops at its blocking
   width, at its kink b / w - 1; a prestretched gap holds its blocking width.
   From r = 0 downwards the slope is the ordinary gaps' ideal widths, and
   drops at each kink by the ideal widths of the gaps that stop there."
  [gaps available]
  (let [min (reduce + 0N (map :b gaps))
        natural (reduce + 0N (map (fn [{:keys [w b]}] (max w b)) gaps))
        kinks (reduce (fn [m {:keys [w b]}]
                        (if (and (pos? b) (<= b w))
                          (update m (- (/ b w) 1) (fnil + 0N) w)
                          m))
                      (sorted-map) gaps)]
    (cond
      (< available min) nil
      (= available natural) 0N
      (= available min) -1N
      :else
      (loop [width natural
             r0 0N
             slope (reduce + 0N (keep (fn [{:keys [w b]}] (when (<= b w) w)) gaps))
             ks (rseq kinks)]
        (let [[k h] (first ks)
              reach (when k (+ width (* slope (- k r0))))]
          (if (or (nil? k) (>= available reach))
            (+ r0 (/ (- available width) slope))
            (recur reach k (- slope h) (next ks))))))))

(defn placement-ratio
  "The ratio at which Stage 4 places a system's gaps, which Stage 3 priced at
   r, so that they fill exactly the width priced. At the system's natural
   width it is 0. Under compression the gaps are placed in proportion to their
   ideal widths (proportional-ratio). Under stretching the room r gives the
   system is shared out through each gap's stretch weight :s, the ratio solved
   afresh over the system's gaps by the same exact solver. all-gaps holds the
   system's gaps {:w ideal, :b blocking, :s stretch weight}, a raised gap with
   :b0, its own blocking width."
  [all-gaps r sigma]
  (let [available (reduce + 0N (map (fn [{:keys [w b b0]}] (gap-width w b w r sigma (or b0 b))) all-gaps))]
    (cond
      (zero? r) 0N
      (neg? r) (proportional-ratio all-gaps available)
      :else
      (let [ordinary (filter (fn [{:keys [w b]}] (<= b w)) all-gaps)
            prestretched (keep (fn [{:keys [w b s]}] (when (> b w) [w b s])) all-gaps)]
        (solve-ratio available
                     (reduce + 0N (map :b all-gaps))
                     (reduce + 0N (map (fn [{:keys [w b]}] (max w b)) all-gaps))
                     (reduce + 0N (map :s ordinary))
                     (add-kinks (sorted-map) prestretched sigma)
                     sigma)))))

(defn allocate-widths
  "Allocates actual gap widths for one system from its adjustment ratio r,
   at the ratio placement-ratio gives.

   Used after break selection to compute final positions for rendering.
   records holds the records the breaks chose for the system [s, t), in
   order: start[s], then each stack's interior, each followed by the mid of
   the barline after it except the last, then end[t] (ADR-0058). Each is
   {:fixed ratio, :gaps [{:w ideal, :b blocking, :s stretch weight} ...]}:
   its fixed width, reserved outside the springs, and its gaps, a raised
   gap with :b0, its own blocking width.

   Returns map with:
   - :fixed - per record, its fixed width
   - :gaps - per record, the vector of its gap widths
   - :actuals - per record, its total width, fixed width included"
  [records r sigma]
  (let [placed-r (placement-ratio (into [] (mapcat :gaps) records) r sigma)
        gaps (mapv (fn [{record-gaps :gaps}]
                     (mapv (fn [{:keys [w b s]}]
                             (if (neg? r)
                               (proportional-width w b placed-r)
                               (gap-width w b s placed-r sigma)))
                           record-gaps))
                   records)]
    {:fixed (mapv :fixed records)
     :gaps gaps
     :actuals (mapv (fn [{:keys [fixed]} gs] (+ fixed (reduce + 0N gs))) records gaps)}))
```

**Why this approach**:

1. **Derivation, not optimisation**: `r` is already known, and the placement ratio is one more exact solve, through the stretch weights under stretching and in proportion to the ideal widths under compression; each gap's width is one formula
2. **Collision-safe by construction**: no gap falls below its blocking width, so there is no clamp to trust
3. **Reservation correctness**: every record the breaks chose, the blocks and rows at the system's start and end and what its inner barlines add, has exactly its required space
4. **Deterministic**: Same input always produces same output with no floating-point variation
5. **Fast**: O(gaps) per system
6. **Contained**: Within a fixed break configuration, a change to one stack alters only its own system's ratio and widths

**Verification**:
```clojure
;; r is the ratio Stage 3 solved for this system's available width
(let [{:keys [actuals]} (allocate-widths records r sigma)]
  (assert (= system-width (reduce + 0N actuals))))
```

The equality is exact, not approximate: `r` solves the system's equation exactly, and the records' sums Stage 3 used are consistent with the gaps Stage 4 applies it to ([Interface Contract](#interface-contract)).

### Break Reconstruction

```clojure
(defn reconstruct-breaks
  "Walks back through prev, a map {class [s class-before]} at each prefix,
   from prefix n in class c. Returns the breaks (indices where systems
   start) and each system's adjustment ratio, in order."
  [prev ratio n c]
  (loop [pos n, c c, breaks (), ratios ()]
    (if (zero? pos)
      {:breaks (vec breaks) :ratios (vec ratios)}
      (let [[s c-before] (get (nth prev pos) c)]
        (recur s c-before (conj breaks s) (conj ratios (get (nth ratio pos) c)))))))
```

### Key Implementation Notes

**Barline Records**:

Each stack carries its interior, and each barline its three records ([ADR-0058](0058-Variants-at-a-Break.md)). A system uses `start[s]`, its interiors, the mids of its inner barlines and `end[t]`. Stage 3 never consults the preamble table: Stage 2 has already added each entry's width to `start[k]`. The records' fixed widths:
- Are reserved from system width before the springs are fitted: `available = system_width - fixed(s, t)`
- Do not scale—they are rigid blocks and rows (the preamble, the postamble, a time signature or a barline's form at a system's start after a preamble), and what only a barline inside a system has
- Do not participate in cost computation
- Are returned per record by `allocate-widths` for rendering coordination

Their springs, the leading gaps' two forms among them, are fitted with every other gap.

**Baseline: Springs**:

The implementation fits each system by its gaps' springs. This is derivation (the exact solution of a piecewise-linear equation), not optimisation (an iterative solver):

- **Ratio**: `r` is the least value with `Σ g_j(r) = available`: one division when shrinking until a raised gap blocks, and when stretching until a prestretched gap starts to stretch
- **Placement**: under stretching, Stage 4 shares the system's room out through the stretch weights, solving its own ratio with the same function (`placement-ratio`); `r`, the cost and the breaks are unchanged
- **Reservation**: `available = system_width - fixed(s, t)`, the fixed widths of the system's records
- **No clamp**: `g_j(r) = max(b_j, w_j + r × k_j)` never falls below the blocking width
- **Fast**: O(gaps) per system to apply, essentially zero cost
- **Contained**: Within a fixed break configuration, a change to one stack alters only its own system's ratio and widths

Whether an alternative fitting rule is needed is decided by the validation, not speculatively ([Fitting Rules](#fitting-rules)).

**Extension Point: break-penalty-fn**:

The algorithm accepts an optional `break-penalty-fn` parameter with signature `(fn [stacks s t] -> ratio)`. It returns the penalty `p` for selecting segment `s..t-1` as a system, which enters the demerits as `+p²` or `−p²`. The default `(constantly 0N)` produces purely geometric optimization. The segment cost parameters (`knuth-plass-parameters`) are a further optional argument. Beyond the preferences at barlines ([Editorial Control Mechanisms](#editorial-control-mechanisms)), this ADR specifies no penalty function; editorial policy is a separate concern that can evolve independently of the core algorithm.

**Feasibility Check**:

`min(s, t) ≤ available` (the minimums must fit after the records' fixed widths), O(1) via the derived prefix sums. Under the baseline it is necessary and sufficient ([Feasibility](#feasibility)); `solve-ratio` returns nil exactly when it fails.

**Kinks**:

The inner loop visits segments in a fixed order: for fixed `t`, `s` decreases from `t-1`, so each candidate segment `[s, t)` is the previous one extended by stack `s` and, below `t`, the barline after it. The prestretched gaps of `interior[s]` and `mid[s+1]` are added to a persistent sorted map of kinks, O(P_s log P) for `P_s` such gaps and `P` in the segment, and their raised gaps to a second map, of shrinking kinks, likewise; those of `start[s]` and `end[t]` are added for the candidate alone, leaving the accumulated maps as they were. The first kink on each side, which decides whether a segment takes the fast path, is the least kink and the greatest shrinking kink of the interiors' and inner mids' and two lookups, `start[s]` and `end[t]` ([ADR-0058](0058-Variants-at-a-Break.md#what-stage-3-receives)). Rebuilding the maps for each segment instead would cost O(P log P) per segment.

**Segment Evaluation**:

Each candidate segment (s, t) requires:
1. **Sums**: O(1) for each quantity, `U[t] − U[s] + δ[s] + end[t]`
2. **Feasibility**: O(1) from those sums
3. **Kinks**: the prestretched and raised gaps of `interior[s]` and `mid[s+1]` added to the accumulated sorted maps, O(P_s log P), and those of `start[s]` and `end[t]` for the candidate
4. **Cost**: the adjustment ratio, O(1) on the fast path on either side, otherwise one step per kink passed; then badness and demerits from it

Every per-segment step is O(1) except where prestretched or raised gaps take part.

**Rational Arithmetic Throughout**:
- All numeric literals use `N` suffix: `0N`
- Preserves exact arithmetic, no floating-point contamination
- Ensures deterministic outcomes across platforms
- Ratio growth managed through Clojure's automatic normalization (gcd)
- Kinks are rationals, so the sorted map orders them exactly
- Demerits are rationals of degree six in `r` with the documented exponent, so their numerators and denominators grow faster than the widths'; evaluation remains O(1) arithmetic per segment
- Where long sums of rationals are too slow to compare, a [floating-point filter](#floating-point-filters-fast-comparisons-exact-decisions) lets doubles decide what they can decide with certainty, and rationals the rest
- The badness exponent is an integer, so badness is computed exactly; any approximation, such as for a non-integer exponent, must be deterministic

**nil Semantics for Infinity**:
- `nil` represents unreachable positions (cost = ∞)
- Avoids mixing `##Inf` (Double) with ratios
- Clean comparison: `(or (nil? x) (pair< new x))`, where each state holds a `[cost tie]` pair
- Type-safe throughout

**Transients for Local Mutation**:
- `best` and `prev` arrays use transients for performance
- Sequential processing only (no parallelism in DP loop)
- Thread safety at piece level, not within algorithm
- Converted to persistent at end

**Prefix Sums for O(1) Queries**:
- Derived once, O(N): for each quantity, `U`, the prefix sums of `u[i] = interior[i] + mid[i]` (with `mid[0]` empty), and `δ[s] = start[s] − mid[s]` ([ADR-0058](0058-Variants-at-a-Break.md#what-stage-3-receives))
- A segment's sum in O(1): `U[t] − U[s] + δ[s] + end[t]`
- Enables O(1) feasibility, and the adjustment ratio in O(1) on the fast path on either side
- Must use `0N` in reductions to maintain ratio domain
- `δ` is Stage 3's private arithmetic, not part of the contract: the records hold each form whole, and nothing in Stage 3 depends on which form is wider
- The tie-break terms `2^−t` are precomputed once, one per breakpoint

**Early Termination**:
- The inner loop stops once the bound exceeds the widest place's width, or at a forced barline, which no system spans
- The bound counts only the records a system starting at `s` certainly uses inside it: `Σ (interior[i].fixed + interior[i].min)` over `s ≤ i < t`, and `Σ (mid[k].fixed + mid[k].min)` over `s < k < t` ([ADR-0058](0058-Variants-at-a-Break.md#what-stage-3-receives))
- Monotonicity: moving `s` one stack left adds `interior[s − 1]` and `mid[s]`, both non-negative, so the bound never decreases, and the widest place's width does not depend on `s`; once the bound exceeds it, it does so for every earlier `s`
- Soundness: the bound leaves out `start[s]` and `end[t]`, which are non-negative, so it never exceeds the true requirement `fixed(s,t) + min(s,t)` and never prunes a feasible segment. The bound is the widest place's width, not `available`, which varies with `s` through `start[s]`, and with the place. It never counts `mid[s]`, a record a system starting at `s` does not use, so a start form narrower than its mid-system form needs no special handling; a bound that counted `mid[s]` could prune the optimum
- A reference check confirms both claims in exact rational arithmetic, against brute-force enumeration of every segmentation of random pieces whose start forms are narrower and wider than their mid-system forms ([ADR-0058](0058-Variants-at-a-Break.md#invariants-and-property-tests), Invariant 5)
- The check against `available` is made at each step, as the necessary feasibility condition
- Reduces effective complexity to O(N×K×C), where K is the largest number of consecutive stacks whose minimums fit within the widest place (K ≈ 15 typical) and C the number of place classes: one more than the last place with an inset, or a part's exact number of systems, and 1 where every place is alike
- **No assumption on widths**: the bound is compared with the widest place's width, which does not depend on `s`, so the search stops soundly whatever the places' widths; each candidate is then checked against its own place's width

**Complexity Analysis**:

| Operation | Complexity | Notes |
|-----------|------------|-------|
| Precomputation | O(N) | Prefix sums `U` and differences `δ` for each quantity; tie-break terms |
| Outer loop | O(N) | Each position once |
| Inner loop | O(K) typical | Early termination once the bound exceeds the widest place's width |
| Place classes | O(C) per candidate | One more than the last place with an inset, or a part's exact number of systems; 1 where every place is alike |
| Sums | O(1) | `U[t] − U[s] + δ[s] + end[t]` per quantity |
| Feasibility check | O(1) | From the segment's sums |
| Kinks | O(P_s log P) | Those of `interior[s]` and `mid[s+1]` added to the accumulated maps; those of `start[s]` and `end[t]` per candidate |
| Cost computation | O(1) fast path | Adjustment ratio from prefix sums; one step per kink passed when a raised gap blocks or a prestretched gap starts to stretch; badness and demerits from it |
| **Total (worst case)** | O(N²) | Without early termination |
| **Total (typical)** | O(N×K×C) | K ≈ 15; C = 1 where every place is alike |
| Page breaking, in a score | O(S²) | S = number of systems |

At N=800 measures, K=15: ~12,000 segment evaluations, each O(1) for feasibility and, on the fast path, for cost.

### Floating-Point Filters: Fast Comparisons, Exact Decisions

Rationals are exact, but adding up many of them is slow: each sum's denominator grows, and every addition and comparison works on longer integers. Where a search compares many such sums, Ooloi uses a **floating-point filter**. It computes each value in doubles as well, lets the doubles decide a comparison only where they are certain, and compares the rationals everywhere else. Every decision is the one exact arithmetic makes, so the result is exact and the same on every platform.

**When doubles are certain.** Two values differ with certainty when their doubles differ by more than a margin far larger than their rounding error. The margin is 10⁻⁹ of the sum of the magnitudes that were added up; the rounding error of a sum of a thousand terms is about 10⁻¹³ of it. It is measured against what was added, not against the result: where terms cancel, as a negative penalty does against demerits, a small result can carry the error of large terms.

**Otherwise the rationals decide.** Values within the margin are compared as rationals, and these are computed only then: a search that computes them for every candidate gains little from the filter. An exact tie always lies within the margin, so it reaches [Deterministic Tie-Breaking](#deterministic-tie-breaking) as a tie.

**What is never floating point.** Positions, widths, springs, ratios and costs are rationals, and so is everything one stage hands to another. A double exists only inside a search, for a comparison, and no result contains one. What a search keeps for the next one, as the search for a part's pages keeps [its estimates](0060-Page-Turns-in-Parts.md#what-is-saved-with-the-layout), can save time and never change a result.

**When to use a filter.** Only where exact arithmetic has been measured to be too slow. The exact search is kept as the definition, and a test holds the filtered search equal to it, on passages of repeated measures too, whose equal costs make the rationals decide.

**Where filters are used.** In the search for where a brace's arms are lengthened ([ADR-0059](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#a-brace-elongated-algorithmically)), and in the search for a part's systems and pages ([ADR-0060](0060-Page-Turns-in-Parts.md#where-rationals-decide)).

## Relationship to Knuth-Plass

This section defines the relationship once. Elsewhere in this ADR, "Knuth-Plass" is shorthand for it.

**Classification**: Stage 3's baseline is an optimal-segmentation dynamic program in the Knuth–Plass family (Knuth and Plass, 1981; see [Prior Art](#prior-art)). Its cost is Knuth–Plass's: the badness of each system's adjustment ratio, combined with a per-system penalty and the breakpoint penalty into demerits. Its glue is Hegazy and Gourlay's: springs with a blocking width (Hegazy and Gourlay, 1987; see [The Spring Model](#the-spring-model)).

**Mapping onto the Knuth–Plass primitives**:

| Knuth–Plass | Stage 3 |
|-------------|---------|
| Box | Atom |
| Natural width of glue | Ideal distance between atom origins, `w_j` |
| (none) | Blocking width `b_j`, the distance at which the atoms on either side collide |
| Stretchability of glue | `σ × w_j` in the baseline, with `σ` a parameter |
| Shrinkability of glue | `max(0, w_j − b⁰_j)` in the baseline, the gap's room above its own minimum |
| Legal breakpoint | Legal break position, normally a barline |
| Discretionary break: pre-break, post-break and no-break material | Every barline: `end[k]`, `start[k]` and `mid[k]` ([ADR-0058](0058-Variants-at-a-Break.md#every-barline-is-a-discretionary-break)). The post-break material includes glue, the leading gap's system-start form, which TeX's discretionaries cannot hold |
| Line length | System width less the fixed widths of the system's records |
| Adjustment ratio of a line | Adjustment ratio `r` of a system: the least `r` with `Σ g_j(r) = available`, Hegazy and Gourlay's fitting force |
| Badness, about `100 × \|r\|³`, capped | Badness `b(r) = min(b_max, c × \|r\|^e)`, starting from `c = 100`, `e = 3` |
| Demerits `(l + b)² ± p²` | Demerits `(l + b)² ± p²`, with `p` from `break-penalty-fn` |
| Line penalty `l` | Per-system penalty `l` |
| Tolerance | Optional bound on badness |

**The springs as an extension of glue**: a spring is glue with a blocking width. Where no gap is blocked, raised or prestretched, `Σ g_j(r)` is linear in `r` and the adjustment ratio is Knuth–Plass's single division. A prestretched gap, `b_j > w_j`, adds a kink where it starts to stretch. Under the baseline's shrink every gap blocks at `r = −1`, but a raised gap, which a constraint spanning several columns holds open, blocks sooner, at its shrinking kink, and so adds a kink on the shrinking side. `r = −1` is the system's collision limit, so Knuth–Plass's condition `r ≥ −1` is the feasibility condition `Σ min ≤ available` ([Calibrating the Adjustment Ratio](#calibrating-the-adjustment-ratio)).

**In the baseline**: the adjustment ratio, cubic badness, demerits with the per-system penalty, breakpoint penalties through `break-penalty-fn`, and the tolerance are Knuth–Plass's own, with parameters to be settled by validation.

**Extensions available**: The remaining Knuth–Plass features are available extensions of the baseline, not departures from it:

- Fitness classes, including classes for different kinds of system endings (the evenness forms are not adopted; see [Consistency Between Adjacent Systems](#consistency-between-adjacent-systems))
- Looseness

**The reduction is preserved**: each stack's interior and each barline's records are a fixed width, three sums, their prestretched gaps and their raised gaps. Prefix sums derived from them give feasibility in O(1), and the adjustment ratio in O(1) up to the segment's first kink on the side `available` lies; beyond it the segment's sorted kinks are walked in order. Each system's cost still depends on the segment alone.

**Exactness and DP state**: The baseline's cost has no term linking adjacent systems, so one DP node per breakpoint is enough for the result to be exact where every place is alike. The springs keep that. Where widths differ by place, a system's cost depends on the number of systems before it, so the DP keeps one node per (breakpoint, place class), as looseness keeps one per (breakpoint, count). Two extensions need more state:

- **Fitness classes**: a cost that depends on the class of the preceding system is exact only if the DP keeps one node per (breakpoint, fitness class), which multiplies the work by the number of classes. Keeping a single node per breakpoint with such a term makes the result an approximation.
- **Looseness**: aiming for a number of systems other than the optimal one requires the number of systems so far to be part of the state, one node per (breakpoint, system count).

**Adoption**: Whether looseness or ending classes are adopted is decided during implementation, by the empirical validation this ADR specifies under [Future Considerations](#consequences) (simple scores, then complex ones, then Elektra). The extensions are specified, with their costs and evaluation criteria, under [Extensions](#extensions); none is enabled by this ADR, and the evenness forms are not adopted.

Both problems share the mathematical structure enabling polynomial-time exact optimization of the reduced subproblem:
- 1-dimensional sequence with records per element and per boundary
- Capacity-constrained segmentation
- Separable cost function with optimal substructure
- A continuous, non-decreasing, piecewise-linear width function within each segment

**Explicit non-claim**:
This approach does **not** solve "general music engraving" or "optimal notation layout for all musical structures." It solves the **measure distribution subproblem** after architectural reduction has transformed it into tractable form.

The reduction is what matters: by solving vertical coordination, symbol collision, and semantic determinism in earlier stages, the distribution problem becomes structurally similar to paragraph breaking. This is not algorithmic cleverness finding a better heuristic; it is architectural separation creating a problem formulation where exact optimization applies.

**What the widths mean**:

`ideal_width` encodes rhythmic proportionality, which has musical meaning, and `min_width` encodes collision, which has physical meaning. The springs keep both. Gaps free to stretch keep their proportions under stretching, and a gap the music needs wider than its proportion gets exactly the room its collision requires. Under compression proportionality is given up, gap by gap, in proportion to each gap's room above its own minimum, and a constraint spanning several columns takes room only once it binds; the choice of shrink expresses how ([Fitting Rules](#fitting-rules)). The rigid blocks and rows at a break, and what only a barline inside a system has, are fixed overhead, outside the springs; the approach from a preamble to the first note is a spring, the leading gap's system-start form ([ADR-0058](0058-Variants-at-a-Break.md)).

**Architectural prerequisites**:

The Knuth-Plass algorithm solves a specific problem formulation: capacity-constrained segmentation of a 1-dimensional sequence with separable costs. Music layout, naively formulated, is not this problem—it couples vertical alignment, collision detection, semantic decisions, and geometry into mutual dependencies.

Ooloi's pipeline architecture transforms the problem. By the time Stage 3 executes:
- Vertical coordination is complete (Stages 1-2)
- Collision boundaries are determined (Stages 1–2)
- Semantic decisions (accidentals, beaming) are resolved (ADR-0035)
- Constraints spanning several columns are reduced to blocking widths (Stage 2)
- Every barline's three records are known, for every candidate system start and end and every barline inside a system ([ADR-0058](0058-Variants-at-a-Break.md))
- Connecting elements are deferred (Stage 5)

What remains is the Knuth-Plass problem formulation, over stack interiors and barline records.

**Why the DP runs once per pass**:

Knuth-Plass itself is efficient—O(N²) in the general case, O(N×K) with early termination. In Ooloi it runs once per layout pass, on inputs that do not change while it runs. Three preconditions of the pipeline provide this:

- **Stable scalar inputs**: Stage 3 receives stable scalar inputs from completed upstream stages. Every width it consumes is final before it begins.
- **No feedback between stages**: No later stage changes Stage 3's inputs, so the DP never has to be re-run while geometry settles.
- **Immutability**: Immutability enables precise cache invalidation: edits affect only the stacks whose upstream metrics actually changed, not the entire sequence.

At N=800 measures with K=15 measures per system, a pass is approximately 12,000 segment evaluations, each O(1) scalar arithmetic.

The pipeline stages, immutable data structures and rational arithmetic provide both the problem formulation and the conditions under which the DP runs once per pass.

## Prior Art

Stage 3 draws on three lineages: optimal breaking by dynamic programming, a model of horizontal space that separates fixed width from scalable width, and a model of the gaps between notes as springs that can block.

### Optimal Breaking by Dynamic Programming

- **Knuth and Plass**, "Breaking Paragraphs into Lines", *Software—Practice and Experience* 11 (1981), pp. 1119–1184. Optimal line breaking of paragraphs by dynamic programming over legal breakpoints; the family Stage 3 belongs to.

- **Hegazy and Gourlay**, "Optimal line breaking in music", Technical Report OSU-CISRC-8/87-TR33, Department of Computer and Information Science, The Ohio State University (1987); also in *Proceedings of the International Conference on Electronic Publishing, Document Manipulation and Typography*, Nice, April 1988, ed. J. C. van Vliet, Cambridge University Press. Described here from a scan of the report version (15 pages; NSF grant IST-8514308), a product of the MusiCopy project at Ohio State; that copy does not carry the report number.
  - **The problem.** Four ways music differs from text: the last system of a piece is always full, so early breaks must be revisable; long works should fill their last page, which can mean forcing a number of systems; clefs and key signatures repeat at every system start and change in content and width; and notes do not move linearly when a line is stretched or shrunk. The report notes that Byrd's 1984 program did first-fit (greedy) breaking and left breaks to the user, and that "there appears to be no published algorithm" that deals with these problems.
  - **The claim.** Knuth's model already handles the first three. A paragraph without fill glue has a full last line; penalties encourage or discourage breaks; TeX can force a number of lines, and Plass's method breaks pages; TeX's discretionary breaks can change the material at the end of one line and the start of the next. Only the fourth needs new theory.
  - **The model.** Springs pass through the boxes and attach to the left edges of noteheads; boxes cannot pass through each other. Each spring has an ideal width, a stretchability, a shrinkability and a blocking width at which the boxes it connects collide; a spring whose blocking width exceeds its ideal width is "prestretched". The force needed to fit a line is a piecewise-linear function of the required stretch, the line's "characteristic function", whose segments end where a spring blocks or a prestretched spring starts to stretch. This is the model of [Gaps as Springs](#gaps-as-springs).
  - **The search.** TeX's active-list dynamic program, which the report says "does not differ in any significant way" from TeX's: one best predecessor per feasible breakpoint, lines whose force falls outside a window `[f_min, f_max]` discarded, breaks only at barlines, at most (measures × maximum measures per line) evaluations. TeX's fitness classes are not mentioned. The cost is derived from the fitting force in TeX's manner; no formula is given.
  - **Efficiency.** The report places the cost in computing each line's force, never in the DP. It uses a cheap lower bound on the force, from running totals subtracted between breakpoints (prefix sums), designed never to reject a feasible line, and a fast path for forces within the first linear segment, tested with minima precomputed per measure. It observes that for `|f| < 1` most feasible lines fall in the first segment.
  - **Validation.** One 48-bar single-stave piece, Dean K. Roush's 'Lacrimosa': the breaks matched those chosen by a professional musician, who had taken a few hours over it; the program took a few seconds on a personal computer.
  - **Exactness.** The cost is separable per line, the pruning is monotone and the bound conservative, so the result is the exact optimum of its cost within the force window. The pruning is valid only because the model has no width that depends on where a line starts or ends: with widths that do, a line rejected as too long can be followed by a feasible one. That is why this ADR's early termination counts only the records a system certainly uses inside it, against the full system width ([Key Implementation Notes](#key-implementation-notes)).
  - **Relation to Stage 3.** Stage 3 was specified from Knuth and Plass before the report had been read, and its search coincides with the report's: one node per breakpoint without fitness classes, prefix sums between breakpoints, values precomputed per stack for the fast test, monotone termination. Proportional fitting normalised by the tightest gap, rule 1 of [Fitting Rules](#fitting-rules), is the report's model restricted to its first linear segment and rescaled so that the first collision falls at `r = −1`. The baseline is the full model.

- **LilyPond**:
  - `lily/gourlay-breaking.cc`, by Han-Wen Nienhuys, is present from release 0.1.1 (August 1997) until September 2006. From release 1.1.32 (February 1999) its comment reads: "This algorithms is adapted from the OSU Tech report on breaking lines." What follows describes LilyPond's code, not the report, which may differ from it.
    - In both the 0.1.1 and the 2006 revisions it is a dynamic program over legal breakpoints that keeps one best predecessor per breakpoint. For each breakpoint it tries lines ending there, extending them backwards one breakpoint at a time until a line becomes infeasible, and traces the chosen breaks back from the end.
    - In release 0.1.1 the cost of a configuration is the sum of each line's spacing energy, which is separable. The search is bounded: lines longer than a set number of measures, and lines whose energy exceeds a set bound, are not considered, and every candidate line is first evaluated with an approximate spacing solution; a candidate whose approximate energy cannot improve on the best found is skipped, and the exact spacing is computed only for a remaining candidate whose approximate solution fails its constraints. Where these bounds or the approximate screening exclude a line, the result can differ from the optimum of the cost.
    - In its 2006 form it solves the spacing problem for every candidate line, with no measure or energy bound. A line's demerits are |force| + |previous force − force| + break penalty, with a large penalty for a line that cannot satisfy its spacing constraints. The middle term depends on the previous line, and is evaluated against the single predecessor stored for the line's starting breakpoint; the result is therefore not guaranteed to minimise total demerits.
  - `lily/constrained-breaking.cc`, by Joe Neeman, is added in February 2006 and replaces it; `gourlay-breaking.cc` is removed in September 2006. It runs a dynamic program over (number of systems, breakpoint), with demerits force² + (previous force − force)² + break penalty, and solves a spring-and-rod spacing problem for every candidate line (`get_line_forces` in `lily/simple-spacer.cc`). It keeps one node per (number of systems, breakpoint), so the adjacency term is again evaluated against a single stored predecessor; with ragged-right lines the demerits reduce to force² plus break penalty, which is separable, and the result is then the exact optimum of that cost.
  - It works together with an optimal page breaker (`lily/optimal-page-breaking.cc`) and a page-turn breaker (`lily/page-turn-page-breaking.cc`). Page decisions use "pure" heights (`lily/constrained-breaking.cc`), which LilyPond's Contributor's Guide describes as estimates made before line breaking.

- **Dorico**, from its developers' published statements, not from its source. Daniel Spreadbury wrote on the Steinberg forum (December 2016) that the team had evaluated the Gourlay method and found its performance characteristics unsuitable for real-time use, that Dorico's algorithm runs one way, from the start of the layout to the end, and that tested against Gourlay's it produced very similar results much of the time. In April 2026 he wrote that the paper informed Dorico's casting off, which is greedy, with a separate remainder-distribution step at the end of each flow. The design goal stated in 2015 was to do only the minimal amount of recalculation in response to an edit. In January 2020 he wrote that note spacing cannot be adjusted with the mouse, for mostly technical reasons: Dorico would have to respace at least the system being edited, and possibly the systems after it, as the mouse moved, and could not guarantee good enough redraw performance; staves dragged vertically are drawn as an overlay standing in for them, with the music updated when the drag ends.

- **MuseScore**, from its source (`SystemLayout::collectSystem` in `src/engraving/rendering/score/systemlayout.cpp`, main branch, October 2026) and its handbook: measures are added to a system until the next one no longer fits at its natural width, and the system is then justified. Greedy.

- **Crow**, "Relaxing Knuth's Restrictions: Break-Dependent Widths in Optimal Line Breaking" (6 April 2026), https://basilcrow.com/blog/relaxing-knuths-restrictions/: widths that depend on where a line breaks, encoded as negative widths inside running totals, with a suffix-minimum floor so that pruning stays safe. Here the records hold each form whole ([ADR-0058](0058-Variants-at-a-Break.md#what-stage-3-receives)); Stage 3's private difference `δ` is the same device, and its bound needs no floor, because it counts only the records a system certainly uses.

- **PriMus** and **Neanes**, from their authors' statements, not verified at source: Christof Schardt wrote in 2015 (in a comment on Dorico's development diary) that PriMus uses TeX's total-fit algorithm modified for scores, interactively, with collisions handled by an equivalent linear operation; Basil Crow wrote in April 2026 (Steinberg forum) that his open-source Neanes editor does optimal line breaking for Byzantine neume notation.

### The Space Model

- **MuTeX**: Andrea Steinbach and Angelika Schofer, *Automatisierter Notensatz mit TeX*, master's thesis, Rheinische Friedrich-Wilhelms Universität, Bonn, 1987. Limited to a single stave; it used TeX glue to control horizontal spacing and justification, and so TeX's own line breaking.

- **MusicTeX**: Daniel Taupin, around 1991. It adds multiple staves, as a single-pass system.

- **MusiXTeX**: Daniel Taupin, Ross Mitchell and Andreas Egler, "MusiXTeX : L'écriture de la musique polyphonique ou instrumentale avec TeX", *Cahiers GUTenberg* 21 (1995), pp. 107–113.
  - The MusiXTeX manual, §1.3.1, explains why TeX glue fails for music: a line holds far fewer bars than a line of text holds words, so treating each bar as a word leaves gaps before the bar rules.
  - It divides horizontal space into *hard* space (bar rules, clefs, key signatures), which is fixed, and *scalable* space, defined in multiples of one spacing unit, `\elemskip`. One value of `\elemskip` is computed per line, so that the scalable space fills what the hard space leaves.
  - This corresponds to ADR-0037's split: the rigid blocks and rows at a break, and what only a barline inside a system has, are hard space ([ADR-0058](0058-Variants-at-a-Break.md)), and the gaps are scalable space; `\elemskip` per line corresponds to the adjustment ratio per system, which the springs apply through each gap's elasticity rather than as one multiplier. A bar rule belongs to its measure, as fixed space within it, and the approach from the preamble to the first note is scalable, a spring.
  - Its breaking pass, `musixflx` (Ross Mitchell, 1992–1997), sets a target number of lines from the total width divided by the line width, then fills lines one at a time, adding bars until a line overflows. It is greedy, not optimal.

- **TeX's discretionary breaks**: a discretionary has three parts, the material printed before a break, after it, and when no break occurs. Every barline is one ([ADR-0058](0058-Variants-at-a-Break.md#every-barline-is-a-discretionary-break)): `end[k]` is the pre-break material, `start[k]` the post-break material and `mid[k]` the no-break material. The post-break material includes glue, the leading gap's system-start form, which TeX's discretionaries cannot hold. Everything else at a barline, the barline in the form it takes at a system's end and a clef change before it, belongs to a measure in every form ([ADR-0055](0055-Horizontal-Spacing.md#the-bar-boundary)). Hegazy and Gourlay pointed to discretionaries for the clefs and keys at each system start without working them out.

- **LilyPond's break alignment**: `Break_alignment_interface::calc_positioning_done` (`lily/break-alignment-interface.cc`) places a breakable column's clef, key signature and time signature at fixed offsets from their `space-alist` entries, as rigid blocks, and `Staff_spacing::get_spacing` (`lily/staff-spacing.cc`) makes the space from the last prefatory item to the first note a spring, per item. [ADR-0058](0058-Variants-at-a-Break.md#lilypond) takes the same view. LilyPond solves the spacing afresh for every candidate line, with each column's start and end forms swapped in (`lily/simple-spacer.cc`); here the forms are records known before breaking.

### The Spring Model

- **Hegazy and Gourlay** (1987), above: springs through boxes, blocking widths, prestretched springs, and the force of a line as a piecewise-linear function.

- **LilyPond**: `lily/spring.cc` (Joe Neeman, from 2007) defines a spring by its ideal distance, its minimum distance and its inverse stretch and compression strengths. Its length under a force is the larger of the minimum and the ideal plus force times flexibility, with a blocking force below which the length is constant, including the case in which the minimum exceeds the ideal: Hegazy and Gourlay's spring. A note's spring compresses by its duration: `Spacing_spanner::note_spacing` (`lily/spacing-basic.cc`) builds it as `Spring (fraction * len, fraction * min)`, `len` the space of the shortest duration playing, `fraction` the part of it the spring spans and `min` a constant increment, so its compression strength is `fraction × (len − increment)`, in proportion to the time it spans; the collision minimum set afterwards (`Note_spacing::get_spacing` in `lily/note-spacing.cc`) changes only its blocking force. A spring compresses by its room above its minimum (`Spring::set_default_compress_strength`) only where it is built that way, as between non-musical columns. A note's spring stretches in proportion to the space between bare noteheads. Minimum distances spanning several columns, its "rods", are reduced to blocking forces on the springs they span (`Simple_spacer::add_rod` in `lily/simple-spacer.cc`): `Spring::set_blocking_force` sets a spring's minimum to its length at the rod's force and recomputes only its blocking force, never its compression strength, so the spring keeps its flexibility and holds its length below that force, as a raised gap does under [Constraints Spanning Several Columns](#constraints-spanning-several-columns). LilyPond solves the spacing afresh for every candidate line, and prices and places a line with the same springs (`get_line_forces` and `get_line_configuration`), so its compressed lines have the evenness this ADR's Stage 4 has. Its force is not calibrated to a collision limit (`lily/spring.cc`: "Typically, the force applied to a list of objects ranges from about -1 to about 1, though there are no set limits"), and compression is priced through a convex penalty, `f − 2f⁴` for `f < 0` (`Simple_spacer::force_penalty`), squared into the demerits, a line that cannot reach its width marked as not fitting. This ADR keeps the two apart: Stage 3 prices with springs calibrated so that `r = −1` is the collision limit and TeX's constants keep their meaning, and Stage 4 places a compressed system in proportion to its ideal widths, as LilyPond's springs compress ([Gaps as Springs](#gaps-as-springs), Pricing and placement under compression).

- **MuseScore**: when a system is justified (`HorizontalSpacing::justifySystem` and `stretchSegmentsToWidth` in `src/engraving/rendering/score/horizontalspacing.cpp`), each segment is a spring whose stiffness comes from its duration, and a segment already wider than its duration warrants, from a collision, does not stretch until the force reaches it: the stretching half of the model. Compression is handled separately, by re-spacing with reduced paddings and duration spacing in steps.

### Comparison

Each breaker is described against its own cost: whether the result it returns is guaranteed to be the minimum of the cost it defines.

| Breaker | Search | Cost | Exact for its own cost |
|---------|--------|------|------------------------|
| Hegazy and Gourlay, 1987 | DP, one node per breakpoint | Derived from each line's fitting force under blocking springs; no formula given | Yes, within its force window; its pruning assumes no width that depends on where a line starts or ends |
| `musixflx` (MusiXTeX) | Target line count, then lines filled one at a time | None; `\elemskip` is set to fill each line | No: greedy |
| LilyPond `gourlay-breaking.cc`, 1997 | DP, one node per breakpoint | Sum of line energies (separable) | Where its measure limit, energy bound and approximate screening do not exclude the optimal line |
| LilyPond `gourlay-breaking.cc`, 2006 | DP, one node per breakpoint | \|force\| + \|previous force − force\| + penalty | No: the adjacency term is evaluated against one stored predecessor |
| LilyPond `constrained-breaking.cc` | DP, one node per (system count, breakpoint) | force² + (previous force − force)² + penalty | Justified lines: no, for the same reason. Ragged-right lines: yes |
| LilyPond page breaking | DP over fixed lines; search over system counts | force² per page plus penalties | Page DP over fixed lines: yes. Search over system counts: no, bounded by heuristics and using estimated heights |
| Dorico (by its developers' account) | One pass from start to end, with remainder distribution at the end of each flow | Not published | No: greedy |
| MuseScore | Measures added while they fit at natural width | None | No: greedy |
| Stage 3 | DP, one node per (breakpoint, place class), per breakpoint where every place is alike | Knuth–Plass demerits (l + b(r))² ± p², from each system's adjustment ratio under blocking springs | Yes |
| Stage 6, in a score | DP over systems | Not yet specified | Not established |

**Why Stage 3 is exact**: its cost has no term linking adjacent systems, so one node per breakpoint loses nothing where every place is alike, and one per (breakpoint, place class) where places differ; every other input (`start[s]`, `end[t]`, the interiors and the mids of the inner barlines and their kinks, `break-penalty-fn`) depends only on the candidate segment, and its width only on its place, which the state carries; each system's adjustment ratio is the exact solution of the segment's own piecewise-linear equation; locks partition the problem into independent subproblems; forced and prevented breaks only reduce the set of candidates; and the early-termination bound excludes only infeasible segments (see [Key Implementation Notes](#key-implementation-notes)). In this sense Stage 3 is an exact Knuth–Plass computation over Hegazy and Gourlay's springs. Its cost is the baseline, not the full Knuth–Plass cost model; which extensions keep exactness at which cost in state is stated under [Relationship to Knuth-Plass](#relationship-to-knuth-plass).

**Why Stage 6 is not established for a score**: its cost function is not specified, and page heights that depend on the page (a first page carrying a title, running headers) require the page number, or at least its parity, in the DP state. Both are open.

### What Is Specific to Ooloi

- The combination of the three lineages over stack interiors and barline records, structured so that full Knuth–Plass remains available
- Every barline as TeX's discretionary, with three records known to the DP before it chooses breaks, which Hegazy and Gourlay pointed to for music without working it out; what is specific is the formulation, `start[s] + Σ interior + Σ mid + end[t]` under one index convention, post-break material that includes glue, and an exact early-termination bound that counts only the records a system certainly uses ([ADR-0058](0058-Variants-at-a-Break.md))
- Blocking springs summarised so that feasibility is O(1), and the adjustment ratio O(1) except where prestretched or raised gaps take part, with constraints spanning several columns reduced before breaking
- Under compression, a cost calibrated to the collision limit and a placement in proportion to the ideal widths, two springs over one set of blocking widths: a stave's interval compresses as one spring however other staves divide it, as far as the ink inside it allows, and the cost keeps TeX's meaning (LilyPond has the same placement with one set of springs, and an uncalibrated force)
- Exact rational arithmetic and a tie-break that depends only on the configuration, giving identical results on every platform and after any editing history
- Exact re-optimisation after an edit, from forward and backward tables (the technique has precedent in text layout)
- Use inside a collaborative editor, where every client must see the same layout (PriMus's author reports interactive total-fit breaking; the collaborative determinism is specific)

## Consequences

**Architectural pattern**:

This ADR demonstrates the same architectural property as [ADR-0035: Remembered Alterations](0035-Remembered-Alterations.md). In both cases, a problem that looks as though it needs heuristics, special cases, or manual correction reduces to a straightforward algorithm once the architecture provides:
- Immutable data structures
- Semantic determinism resolved before the algorithm executes
- Explicit stage boundaries preventing feedback loops
- Rational arithmetic eliminating accumulation errors

For remembered alterations, the timewalk provides temporal ordering independent of visual layout. For measure distribution, the pipeline provides collision-free metrics and every barline's records, independent of system assignment, before breaking. Both reduce coupled problems to sequential ones.

**Positive:**

1. **Exact optimization** - Polynomial-time algorithm finds the break configuration of least cost under the stated cost function, given its inputs
2. **Rhythm and collision together** - Gaps free to stretch keep their proportions; a gap the music needs wider gets exactly the room its collision requires, and no more
3. **Complete information** - Every barline's three records, known before breaking, enable optimal decisions without feedback
4. **Closed semantic model** - Rendering decorations cannot affect musical semantics
5. **Deterministic output** - The layout is a function of the piece alone: identical across platforms, sessions and editing histories
6. **Cheap recomputation** - An edit re-runs Stage 3 over cached scalar metrics, without repeating upstream work for unchanged stacks
7. **Variable system widths** - Natural handling of final systems, editorial overrides, margins and layout settings
8. **Clean stage separation** - No feedback loops with connecting elements or decorations
9. **Performance** - O(N×K) segment evaluations, each O(1) except where prestretched or raised gaps take part
10. **Rational arithmetic** - No floating-point drift across platforms
11. **Predictability** - Users can mentally model system behavior
12. **Stretch weights that never move a system break** - Which gaps take a stretched system's room is decided in Stage 4, after the breaker has priced the room: the weights change no cost, ratio or system break

**Negative:**

1. **Breaks that align protrusions** - In a score, system breaks are chosen before system heights exist, so the breaker cannot avoid breaks that align protruding symbols of adjacent systems, which force those systems apart vertically ([Joint System and Page Breaking](#joint-system-and-page-breaking)). LilyPond avoids such breaks (Han-Wen Nienhuys, in a comment of 1 July 2015 on Dorico’s development diary, part 11). The cost is accepted as the price of the one-way pipeline; any mitigation belongs to Stage 6 ([Page Breaking: Second Pass (Stage 6)](#page-breaking-second-pass-stage-6)).

**Neutral:**

1. **Two-pass approach** - System and page breaking separated in a score, not jointly optimized; in a part they are one search ([ADR-0060](0060-Page-Turns-in-Parts.md))
2. **Knuth–Plass demerits** - Badness of each system's adjustment ratio, calibrated so that `r = −1` is the system's collision limit, with TeX's badness, and TeX's tolerance and per-system penalty and the stretchability `σ = 1/2` as starting points; the defaults of the two settings, `σ` and any asymmetric treatment are settled by empirical validation
3. **Stave-local effects** - Compression affects individual staves within stacks, not uniform visual degradation
4. **Policy-free core** - Algorithm is purely geometric by default; editorial preferences can be added via optional `break-penalty-fn` without modifying the core
5. **Record storage** - Each barline carries three records beside each stack's interior, and the preamble table one entry per combination of clefs and keys; Stage 3 derives its prefix sums once; overhead is minimal
6. **Global breaks** - The break configuration is a global optimum, so an edit can change system breaks anywhere between the locks around it, before the edit as well as after it. Breaks stay where they are only where the user fixes them, with locks, forced breaks or frozen systems; keeping the user oriented is presentation ([Layout Is a Function of the Piece](#layout-is-a-function-of-the-piece))
7. **Springs, not one scale factor** - Stage 4 fills each system gap by gap, and each record's input to Stage 3 includes short lists of its prestretched and raised gaps besides its sums

**Future Considerations:**

The spring baseline should be validated empirically on real scores, against printed engravings:
1. Implement the spring baseline as specified
2. Test on real scores: simple → complex → Elektra, with material chosen for where the difficulty lies ([Evaluation Criteria](#evaluation-criteria))
3. Document visual quality, performance characteristics (including the cost of the slow path on chromatic material), edge cases
4. Only if systematic problems emerge, consider the alternative fitting rules or the general asymmetric formulation

The formal validation will determine whether the baseline approach is sufficient or whether additional complexity is justified. The specific visual issues encountered will guide cost function design rather than speculative theory.

### Design Principle: No Engraving Rules After Stage 2

Stages 3 and 4 are mathematics over springs; they contain no engraving rules. Every rule about horizontal space reaches them in one of four forms, produced upstream:

- an **ideal width**: duration, with optical corrections such as stem direction (Stages 1–2);
- a **blocking width**: the contour distance between neighbouring atoms, the largest across the staves (Stages 1–2);
- a **constraint spanning several columns**: lyrics, text, and neighbouring atoms in one stave that other staves separate by further columns, reduced to blocking widths before breaking ([Constraints Spanning Several Columns](#constraints-spanning-several-columns));
- a **variant at a break**: a barline's three records, known before breaking ([ADR-0058](0058-Variants-at-a-Break.md)).

A horizontal rule that cannot be expressed in one of these forms is a design problem to be resolved, not a pass to be added. It follows that no column moves after fitting (Stage 5 places and adjusts elements within the space the columns leave); that settings which would choose between heuristics have nothing to choose between, leaving parameters of the model (`σ`, the elasticity, the stretch weights) that express taste; and that user interventions enter as inputs, constraints or modified springs, so they survive every recomputation: a dragged column, for example, is a transfer of ideal width between its two gaps, which moves that column alone and, unless it takes a gap's ideal width below its blocking width, leaves the system's adjustment ratio and breaks unchanged. When the validation shows the baseline to be wrong, the fix is a new input or a new term in the cost or the elasticity, never a correction applied after the fact. [ADR-0055: Horizontal Spacing](0055-Horizontal-Spacing.md) organises the rules by the form each takes and the stage that produces it.

## References

- [ADR-0028: Hierarchical Rendering Pipeline](0028-Hierarchical-Rendering-Pipeline.md) (pipeline architecture, Stage 3 system breaking position, closed semantic model)
- [ADR-0035: Remembered Alterations](0035-Remembered-Alterations.md) (accidental algorithm that closes the semantic model; tied-note bypass rules inform the system-start contours of tied-to notes)
- [ADR-0055: Horizontal Spacing](0055-Horizontal-Spacing.md) (upstream computation of each gap's ideal and blocking widths, and the reduction of constraints spanning several columns)
- [ADR-0058: Variants at a Break](0058-Variants-at-a-Break.md) (the barline records Stage 3 reads, the preamble table, and the early-termination bound)
- [ADR-0057: Reference Model of the Spacing Pipeline](0057-Reference-Model-of-the-Spacing-Pipeline.md) (the model on which Stages 3 and 4 are specified before they are built, and the reference values the implementation's tests compare with)
- [ADR-0056: Glyph Geometry from Outlines](0056-Glyph-Geometry-from-Outlines.md) (glyph geometry frozen as data, so that a font file or an algorithm version is the only thing that changes it)
- [ADR-0038: Backend-Authoritative Rendering and Terminal Frontend Execution](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md) (the layout never feeds back into a musical edit; frozen systems; orientation as presentation)
- [ADR-0015: Undo and Redo](0015-Undo-and-Redo.md) (continuous gestures as one undo step; changes an edit makes to layout data are undone with it)
- [ADR-0014: Timewalk](0014-Timewalk.md) (temporal traversal providing measure discovery)
- [ADR-0029: Global Hash-Consing](0029-Global-Hash-Consing.md) (immutable data structures enabling stage separation)
- [Knuth–Plass line-breaking algorithm](https://en.wikipedia.org/wiki/Knuth%E2%80%93Plass_line-breaking_algorithm) - Wikipedia overview
- Knuth, D.E. and Plass, M.F. "Breaking Paragraphs into Lines", *Software—Practice and Experience* 11 (1981), pp. 1119–1184 - foundational algorithm
- Hegazy, W.A. and Gourlay, J.S. "Optimal line breaking in music", Technical Report OSU-CISRC-8/87-TR33, The Ohio State University (1987); also in *Proceedings of the International Conference on Electronic Publishing, Document Manipulation and Typography*, Nice, 1988, ed. J.C. van Vliet, Cambridge University Press
- LilyPond source: `lily/gourlay-breaking.cc` (1997–2006), `lily/constrained-breaking.cc`, `lily/simple-spacer.cc`, `lily/spring.cc`, `lily/spacing-basic.cc`, `lily/optimal-page-breaking.cc`, `lily/page-turn-page-breaking.cc`
- MuseScore source (main branch, October 2026): `src/engraving/rendering/score/horizontalspacing.cpp`, `src/engraving/rendering/score/systemlayout.cpp`; MuseScore Handbook 4, "Score size and spacing"
- Spreadbury, D., Dorico development diary, part 11 (June 2015), https://blog.dorico.com/2015/06/development-diary-part-11/ (including the comments by Han-Wen Nienhuys and Christof Schardt); Steinberg forum, "Casting Off" (December 2016), https://forums.steinberg.net/t/casting-off/670560; "Optimal line breaking algorithm" (April 2026), https://forums.steinberg.net/t/optimal-line-breaking-algorithm/1028999; "Dragging horizontally with mouse" (January 2020), https://forums.steinberg.net/t/dragging-horizontally-with-mouse/140219/2
- Crow, B. "Relaxing Knuth's Restrictions: Break-Dependent Widths in Optimal Line Breaking" (6 April 2026), https://basilcrow.com/blog/relaxing-knuths-restrictions/
- LilyPond source: `lily/break-alignment-interface.cc`, `lily/staff-spacing.cc` (break alignment and the space after prefatory items)
- Taupin, D., Mitchell, R. and Egler, A. "MusiXTeX : L'écriture de la musique polyphonique ou instrumentale avec TeX", *Cahiers GUTenberg* 21 (1995), pp. 107–113
- The MusiXTeX manual, §1.3.1 "The three pass system: Introduction"; `musixflx` (Ross Mitchell, 1992–1997)
- Steinbach, A. and Schofer, A. *Automatisierter Notensatz mit TeX*, master's thesis, Rheinische Friedrich-Wilhelms Universität, Bonn (1987)
- Ross, T. "The Art of Music Engraving and Processing" (1970) - proportional spacing values
- Gould, E. "Behind Bars" (2011) - modern engraving standards
