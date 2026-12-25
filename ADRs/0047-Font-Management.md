# ADR-0047: Font Management

## Status

Under implementation

## Table of Contents

- [Context](#context)
- [Decision](#decision)
  - [Font Registry Component](#font-registry-component)
  - [Dual Registration](#dual-registration)
  - [Metadata Loading](#metadata-loading)
    - [Per-Font Metadata](#per-font-metadata)
    - [Spec-Level Metadata](#spec-level-metadata)
    - [Resolving a Glyph's Name](#resolving-a-glyphs-name)
    - [Required Anchor Data](#required-anchor-data)
    - [The Profile Cache](#the-profile-cache)
  - [Bundled Fonts](#bundled-fonts)
    - [Bravura Supplies Every Missing Glyph](#bravura-supplies-every-missing-glyph)
    - [Downloading the Bundled Fonts](#downloading-the-bundled-fonts)
  - [Local Font Discovery](#local-font-discovery)
  - [User-Supplied Fonts](#user-supplied-fonts)
  - [The Default Music Font and Glyph Deviations](#the-default-music-font-and-glyph-deviations)
  - [Piece Font Manifest and Version Matching](#piece-font-manifest-and-version-matching)
    - [One Version for Everyone](#one-version-for-everyone)
    - [Opening with a Newer Version](#opening-with-a-newer-version)
    - [Fonts Carried by the Piece](#fonts-carried-by-the-piece)
  - [Font Notifications](#font-notifications)
  - [UI Integration](#ui-integration)
- [Rationale](#rationale)
  - [Why bundled-first](#why-bundled-first)
  - [Why discovery without silent substitution](#why-discovery-without-silent-substitution)
  - [Why exact version matching for pieces](#why-exact-version-matching-for-pieces)
  - [Why dual registration](#why-dual-registration)
  - [Why not automatic OS font installation](#why-not-automatic-os-font-installation)
- [Consequences](#consequences)
- [References](#references)
  - [Related ADRs](#related-adrs)
  - [External References](#external-references)

---

## Context

[ADR-0006](0006-SMuFL.md) establishes SMuFL as Ooloi's sole font standard for musical symbol rendering. This ADR addresses the concrete question of how SMuFL fonts are loaded, managed, and kept consistent across the two rendering paths (Skija for score rendering, JavaFX for UI controls) and across multiple clients in a collaborative session.

The rendering pipeline is backend-authoritative (ADR-0038). The backend computes layout — glyph positions, stem lengths, beam angles, spacing — from the metadata of specific font versions. The frontend renders the resulting paintlists using the corresponding typefaces. A piece is not drawn from a single font: it has a default music font, and its settings may draw any number of glyphs from other SMuFL fonts. If the two sides disagree about which font supplies a glyph, or use different versions of the same font, the result is misaligned notation. Font management exists to prevent this.

Two distinct rendering paths consume the same font data. The Skija GPU rendering layer draws musical notation in the score; JavaFX draws SMuFL glyphs in UI controls — clef selectors, symbol palettes, toolbars, and any other control that displays a musical symbol. For every glyph, both paths must use the same font from the same source, governed by the same metadata, at all times. The font registry exists to enforce this invariant.

---

## Decision

### Font Registry Component

The font registry is an Integrant component with a standard lifecycle. Its state is a map of registered fonts keyed by family and style, as each font's name table gives them, and by the content hash of the font file. Edwin's regular, italic, bold and bold italic are four fonts of one family, and two versions of one of them are two entries, since two open pieces may each need their own ([One Version for Everyone](#one-version-for-everyone)). Each entry contains:

| Field | Type | Description |
|---|---|---|
| `:font-bytes` | `byte[]` | Raw font file data |
| `:skija-typeface` | `Typeface` | Skija typeface, created via `Typeface/makeFromData` |
| `:javafx-family` | `String` | Family name as returned by `Font.loadFont` |
| `:metadata` | `map` | Parsed SMuFL JSON (glyphs, anchors, bounding boxes, engraving defaults), with the glyph profiles computed from the font’s outlines ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md)), shipped with a bundled font and cached for any other ([The Profile Cache](#the-profile-cache)) |
| `:source` | keyword | One of `:bundled`, `:local`, `:user-supplied` |
| `:version` | `String` | Font version string extracted from the font's name table |
| `:content-hash` | `String` | Content hash of the font file; keys its glyph profiles and is recorded in the piece font manifest ([Piece Font Manifest and Version Matching](#piece-font-manifest-and-version-matching)) |

**Fonts are loaded when they are needed, Bravura first.** The component initialises while the splash screen is showing, under a splash message of its own: it loads Bravura, its glyph profiles included ([The Profile Cache](#the-profile-cache)), and runs the local discovery scan. Every other font is loaded, its profiles with it, when a piece that draws on it is created or opened, an opened piece's font manifest naming the fonts it needs ([Piece Font Manifest and Version Matching](#piece-font-manifest-and-version-matching)), or when a piece's settings first draw on it; a notification reports the loading ([Font Notifications](#font-notifications)). The component halts by releasing Skija typeface resources.

**A font is kept as long as an open piece uses it.** The registry knows, for each font, which open pieces draw on it:

| What happens | What the registry does |
|---|---|
| A piece is created | loads the fonts its settings name by default |
| A piece is opened | loads the fonts its manifest names |
| A font is changed in a piece, by an edit, an undo or a redo | loads the font now drawn on, and releases the one replaced if no open piece draws on it |
| A piece is closed | releases the fonts no other open piece draws on |

Releasing a font drops its bytes, its metadata and its profiles, so that the fonts of closed pieces occupy no memory; its Skija typeface goes by the rule below, and JavaFX keeps every font it has loaded for the lifetime of the JVM. Bravura is never released, since it supplies every glyph another font lacks ([Bravura Supplies Every Missing Glyph](#bravura-supplies-every-missing-glyph)).

Both sides keep this account, since the backend lays a piece out with its fonts' metrics and each client draws it with the fonts themselves. A piece is closed for the backend when its last client releases it ([ADR-0022](0022-Lazy-Frontend-Backend-Architecture.md#event-subscription-management), *Piece Lifetime*), and for a client when that client gives up its own hold on it ([ADR-0031](0031-Frontend-Event-Driven-Architecture.md#the-piece-hold-both-subscriptions-as-one-resource)).

**A typeface is released only once nothing can still draw with it.** Skija Pictures record references to the typefaces they draw with, and Pictures are replayed on worker threads and on the GPU render thread ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md) §Frontend Rendering Threading Model). The registry therefore never releases a typeface while a Picture or tile built from it may still be in use: it releases it after the caches built from it have been dropped.

### Dual Registration

Each font is registered with both rendering systems from the same source bytes:

1. **Skija**: `Typeface/makeFromData` creates a typeface from the byte array. The rendering pipeline references this typeface when drawing musical symbols in the score.
2. **JavaFX**: `Font.loadFont` on an `InputStream` over the same bytes registers the font family with JavaFX's internal font system. UI controls reference the font by family name.

Both registrations happen in a single function. There is no path by which one rendering system can see a font the other cannot.

### Metadata Loading

The font registry consumes two distinct layers of SMuFL metadata: spec-level metadata that defines the universal vocabulary and classification of all SMuFL glyphs, and per-font metadata that describes which glyphs a specific font provides and their metrics.

#### Per-Font Metadata

Each SMuFL font ships with a companion `metadata.json` file conforming to the SMuFL specification. The registry parses this JSON when it loads the font, reads the glyphs' profiles ([The Profile Cache](#the-profile-cache)), and stores both alongside the font. The metadata includes:

- **Glyph names → codepoints**: the mapping from canonical SMuFL names to Unicode Private Use Area codepoints, the font's own glyphs and alternates among them ([Resolving a Glyph's Name](#resolving-a-glyphs-name)).
- **Glyph bounding boxes**: per-glyph extents in stave spaces, checked against the glyphs’ profiles when the profiles are computed ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md#invariants-and-property-tests)).
- **Glyph profiles**: computed from the outlines ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md)), keyed by the font file’s content hash and the profile algorithm’s version, shipped with a bundled font and computed and cached for any other ([The Profile Cache](#the-profile-cache)). Layout reads glyph geometry from them.
- **Anchor points**: stem attachments, optical centres, and other positioning data.
- **Engraving defaults**: the stave line thickness, stem width, beam spacing and similar values the font's designer recommends.

The rendering pipeline reads all glyph metrics from the registry. There is no separate metadata loading path.

**A glyph's metrics come from the font that supplies it.** Casting off and horizontal positioning use the actual widths and extents of the glyphs being drawn: a notehead drawn from one font is spaced by that font's notehead, never by another font's. Spacing a piece by the metrics of a font it is not drawn with would be wrong in every measure.

**Engraving values are piece settings, not font properties.** Stave line thickness, stem width, beam spacing and the like are settings of the piece ([ADR-0016](0016-Settings.md)), and the piece's settings are part of its house style, which overrides whatever a font recommends. A font's engraving defaults are therefore defaults, not values: each such setting follows the font that draws the music until the piece gives it a value of its own, which a house style may do for any of them. A value SMuFL has no key for, or one a font's metadata lacks, takes a default of Ooloi's own; a font without `thinThickBarlineSeparation` takes its `barlineSeparation`, from which SMuFL divided it.

#### Spec-Level Metadata

Independent of any specific font, the SMuFL specification defines three JSON files that describe the universal glyph vocabulary and its organisation. These are bundled at `shared/src/main/clojure/ooloi/shared/smufl/metadata/` and loaded once at registry initialisation (they are font-independent and never change between fonts):

| File | Contents | Purpose |
|---|---|---|
| `glyphnames.json` | Canonical name, Unicode codepoint, and description for every glyph in the SMuFL specification | Authoritative glyph vocabulary. The rendering pipeline, UI controls, and any component that references a SMuFL glyph by name resolves it through this file. |
| `classes.json` | Named groupings of functionally related glyphs (e.g., `clefsG` contains all G clef variants, `noteheadSetDefault` contains the standard notehead set) | Glyph classification. Drives user-facing glyph selection: when a user chooses an alternative visual variant for a notation element, the class determines which glyphs are valid alternatives. |
| `ranges.json` | Named ranges of glyphs as they appear in the SMuFL specification layout, with descriptions (e.g., `medievalAndRenaissanceClefs`, `rests`, `noteheads`) | Broader organisational groupings. Used alongside classes to discover related glyphs across historical periods and notation systems. |

**Why both layers are necessary.** Per-font metadata tells the registry what a specific font *can render* and how (metrics, bounding boxes). Spec-level metadata tells the registry what the glyphs *are* and how they relate to each other (classification, vocabulary). The intersection — glyphs that exist in the spec AND are present in a registered font — determines what the application can offer the user from that font at any given moment.

**Glyph classification drives the glyph selection mechanism.** The classes from `classes.json` define which glyphs are valid visual alternatives for each notation element. The full glyph selection mechanism — the three-level cascade (house style → piece → local), two selection patterns (single glyph vs. set), the `:additional-glyphs` mechanism for historical variants, and the complete class inventory — is specified in [ADR-0048: SMuFL Glyph Selection Architecture](0048-SMuFL-Glyph-Selection-Architecture.md).

**Font availability filtering.** Not every SMuFL font implements every glyph. When the user is presented with visual alternatives for a notation element, the choices offered from each registered font are the intersection of the element's SMuFL class membership and that font's glyph inventory (from its per-font metadata). A glyph a font lacks is simply not offered from that font; the same glyph from another registered font may be. No error, no placeholder — each font's capabilities are respected silently.

#### Resolving a Glyph's Name

Ooloi names every glyph by its SMuFL name, and a name resolves to a code point in the first of these that declares it:

1. **`glyphnames.json`**: the specification's glyphs, at the code points the specification gives them ([Spec-Level Metadata](#spec-level-metadata)).
2. **The font's `optionalGlyphs`**: the glyphs a font defines beyond the specification's, at code points of its own.
3. **The font's `glyphsWithAlternates`**: the alternates of a glyph of the specification, each by its name and code point.
4. **The font's `ligatures`**: glyphs that combine others, at code points of their own.

The stylistic alternates SMuFL recommends are declared in either of the font's first two tables, as the font's designer chose. The brace's four sizes, `braceSmall`, `braceLarge`, `braceLarger` and `braceFlat`, are among Bravura's and Petaluma's optional glyphs, and among Eugene's and Leland's alternates of `brace`. The name is the key in whichever table declares it, so a glyph is found by its name wherever its font declares it, and a glyph no name reaches is not read, even where the font's file draws something at its code point.

**A glyph is present** where its name resolves to a code point the font's file draws. A glyph of the specification is present only where the font's metadata also gives its bounding box (`glyphBBoxes`). A glyph the font declares itself, among its optional glyphs or alternates, needs none: where the metadata gives it no bounding box, its box is the bounds of its outline's points, on-curve and off, which hold every point of its ink ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md)). Petaluma declares its brace sizes so.

#### Required Anchor Data

SMuFL makes every key of a font's metadata optional except `fontName` and `fontVersion`. Ooloi requires more, because high-quality engraving needs high-quality metadata. Layout attaches stems to noteheads, flags to stems, and other glyphs to the notes they belong to at the points the font's designer gives in `glyphsWithAnchors`: never at points taken from another font, and never at a default the specification suggests in their absence. A glyph's anchors, like its metrics, come from the font that supplies it.

**Stem and flag attachments are required.** A font must give stem attachments on its noteheads (`stemUpSE`, `stemDownNW`) and flag attachments on its flags (`stemUpNW`, `stemDownSW`). A font whose metadata has none of either kind is rejected: it is not registered, whether bundled, found by the local scan or supplied by the user, and the user is told what its metadata lacks. Leipzig is an example: a SMuFL font whose metadata gives stem attachments for its noteheads but no attachment for any of its flags. It is not bundled, and Ooloi does not use it.

**A glyph without an anchor its use needs is withheld from that use.** Where a font gives a required kind for some glyphs and not others, and for every other anchor a use reads (a repeat offset to join a tessellating line, a notehead origin to align a notehead that has a side bearing, the corners of a grace-note slash, split-stem attachments), a glyph that lacks the anchor is treated, for that use, as a glyph the font does not have (the font availability filtering above). A font without the grace-note slash anchors offers its eighth-note flag for notes, but not for slashed grace notes. Registration records, for each font, what it withholds and why.

**Cut-outs are not required.** They are not a source of geometry ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md#smufl-cut-outs)), so a font without them loses nothing.

#### The Profile Cache

A font's glyph profiles are computed once per font file, by the function [ADR-0056](0056-Glyph-Geometry-from-Outlines.md#frozen-as-data) specifies, and read wherever they are needed after that.

- **A bundled font's profiles are part of the application.** They are computed by that function and committed with the application's sources as resources, one file beside each font file in `shared/resources/`, which records the font's content hash and the algorithm's version; loading checks both against the font and reads nothing that does not match. They are read when the font is loaded ([Font Registry Component](#font-registry-component)). They are never copied out of the application: unlike the translation catalogues ([ADR-0039](0039-Localisation-Architecture.md)), profiles are derived data that nobody edits.
- **Any other font's profiles are cached in the platform directory**, in `glyph-profiles` under the directory `get-platform-directory` gives: `~/.ooloi/glyph-profiles` on macOS and Linux, `%APPDATA%\Ooloi\glyph-profiles` on Windows. There is one file per font file and algorithm version, named by both. When such a font is registered and its file is not there, its profiles are computed in the background on two threads and the file is written atomically, so that a partial file is never read as a complete one. The file is read when the font is loaded; a file that cannot be read is computed again.
- **A font carried by a piece brings its profiles with it** ([Fonts Carried by the Piece](#fonts-carried-by-the-piece)). They are checked as a bundled font's are, and computed as any other font's where they do not match.
- **Nothing else invalidates a cache.** A changed font file has another content hash and a changed algorithm another version; a cache under either is never read.
- **A music font's brace measurements are stored beside its profiles**, by the same rules, in a file of their own under a version of their own ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md#brace-measurements-frozen-beside-the-profiles)): a bundled font's as `<font file name>.braces` beside its font file and its `<font file name>.profiles`; any other font's in `glyph-profiles` as `<content hash>-v<version>.braces`, beside its `<content hash>-v<version>.profiles`, each named by the version of its own algorithm. They are computed and read with the profiles, and the two files are linked by the font file's content hash alone, which each records: neither refers to the other, and either is computed again without the other. A text font has no brace file.

Computing a font's profiles takes from seconds to about three minutes, depending on the font; reading a set takes under a second ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md#consequences)).

### Bundled Fonts

Ooloi ships with eleven SMuFL-compliant notation fonts as JAR resources in `shared/resources/smufl-fonts/`, each with its companion SMuFL metadata JSON. Text fonts for lyrics, expression markings, and other text-alongside-music live in `shared/resources/music-text-fonts/`: the notation fonts' companions, and six text fonts of their own: Old Standard, in eight styles, Ooloi's default text font, and Common Serif, Crimson Pro, Edwin, Nepomuk and Splentinex. The bundled fonts are read only from there, on the classpath of all three projects: the standalone backend lays pieces out with the fonts and their profiles, the frontend draws with them, and the packaged application holds each file once.

**Bundled notation fonts:**

| Font | Style | Developer | License |
|---|---|---|---|
| Bravura (v1.482) | Traditional engraved (SMuFL reference) | Steinberg | SIL OFL |
| Finale Maestro | Traditional engraved (classic Finale) | MakeMusic | SIL OFL |
| Finale Engraver | Traditional engraved (Urtext influence) | MakeMusic | SIL OFL |
| Finale Legacy | Traditional engraved (Petrucci style) | MakeMusic | SIL OFL |
| Leland (v0.80) | Traditional engraved (SCORE-inspired) | MuseScore | SIL OFL |
| Sebastian (v1.35) | Traditional engraved (distinct character) | Florian Kretlow & Ben Byram-Wigfield | SIL OFL |
| Eugene (v1.45) | Traditional engraved (French, c. 1900) | Mikko Patama | SIL OFL |
| Petaluma (v1.065) | Handwritten (Real Book jazz) | Steinberg | SIL OFL |
| Finale Jazz | Handwritten (bold jazz) | MakeMusic | SIL OFL |
| Finale Broadway | Handwritten (theatre/copyist) | MakeMusic | SIL OFL |
| Finale Ash | Handwritten (legendary AshMusic) | MakeMusic | SIL OFL |

**Bundled text fonts of their own:**

| Font | Style | Developer | License |
|---|---|---|---|
| Old Standard (v2.7; semi-bold and extra-bold v1.1) | Modern serif of late 19th- and early 20th-century editions; Latin, Greek and Cyrillic; small capitals; regular, semi-bold, bold and extra-bold, each with its italic | Alexey Kryukov, revised by Robert Alessi and Antonis Tsolomitis; semi-bold and extra-bold by Peter Bengtson, inspired by Đuro Živković's Old Music Standard | SIL OFL, without Reserved Font Names of its own; the semi-bold's and extra-bold's italic *f*, flat, natural and sharp are after those of Bravura, whose name is reserved (`OldStandard-OFL.txt` beside the fonts) |
| Common Serif (v1.050) | Book serif derived from Libertinus Serif; Latin, Greek, Cyrillic and Hebrew; small capitals; regular, medium, semi-bold and bold, each with its italic | Stefan Peev, from the work of Philipp H. Poll and Khaled Hosny | SIL OFL, with Reserved Font Names 'Common Serif', 'Linux Libertine', 'Biolinum' and 'STIX Fonts' (`CommonSerif-OFL.txt` beside the fonts) |
| Crimson Pro (v1.004) | Old-style book serif, a redesign of Crimson; Latin; no small capitals; regular, medium, semi-bold and bold, each with its italic | Jacques Le Bailly, from Sebastian Kosch's Crimson | SIL OFL, no Reserved Font Name declared (`CrimsonPro-OFL.txt` beside the fonts) |
| Edwin (v0.54) | New Century Schoolbook; Latin, Greek and Cyrillic; no small capitals; regular, italic, bold and bold italic | MuseScore, from URW++'s C059 | SIL OFL, with Reserved Font Name 'Edwin' (`Edwin-OFL.txt` beside the fonts) |
| Nepomuk (v2.65) | The text type of engraved music plates, late 19th to mid-20th century; Latin, with Greek in the regular; small capitals in the regular and bold; regular, italic, bold and bold italic | Florian Kretlow and Ben Byram-Wigfield | SIL OFL, with Reserved Font Name 'Nepomuk' (`Nepomuk-OFL.txt` beside the fonts) |
| Splentinex (v1.000) | Plantin revival; Latin; small capitals in the regular; regular, italic, bold and bold italic | Ben Byram-Wigfield, reworked by Daniel Benjamin Miller | SIL OFL, no Reserved Font Name declared (`Splentinex-OFL.txt` beside the fonts) |

Old Standard is the [Old Standard font family](https://github.com/PeterBengtson/Old-Standard-font-family), release 1.1. Its regular, italic, bold and bold italic are the revision CTAN's OldStandard package carries, unchanged, the more comprehensive of the design's two builds. Its semi-bold and extra-bold, each with its italic, are made from them with every stroke thicker, so that words hold their own beside stave lines, stems and noteheads, and stay legible at the smallest sizes. The design's other build, Google Fonts' Old Standard TT, is TrueType, in three styles without a bold italic, with about 940 glyphs against CTAN's 1,850 to 1,930, no small capitals and no Greek, though its version number, 3.000, is the higher. A replacement is taken from the font family's releases, and that family's own regular, italic, bold and bold italic from CTAN, never from the higher number.

Academico and Splentino are not bundled. Academico is, like Edwin, a version of New Century Schoolbook, and is distributed only inside another program's installer. So is Splentino, whose name is reserved; Splentinex is its freely distributed derivative.

Bravura is the canonical fallback: it is always available, always loads first, and is the default music font of a piece whose house style names no other. Old Standard's eight styles are Ooloi's default text fonts: its semi-bold is the default text font of a piece whose house style names no other.

#### Bravura Supplies Every Missing Glyph

A glyph the font drawing it lacks ([Resolving a Glyph's Name](#resolving-a-glyphs-name)) is drawn from Bravura: its outline, bounding box, anchors and profiles are Bravura's, in stave spaces as the font's own are, and so, for a brace form, is its brace measurement, read from Bravura's brace file ([The Profile Cache](#the-profile-cache)). A font with no arrow quarter-tone accidentals draws Bravura's; a font with no brace sizes draws Bravura's braces, except the flat brace, which is always the Flat brace font's ([ADR-0059](0059-Instruments-Names-Brackets-Braces-and-Barlines.md)).

The fallback is global. Every path that resolves a glyph resolves it the same way, through the registry: layout's metrics and profiles, the score's paintlists, and the UI controls that show a glyph ([UI Integration](#ui-integration)). A glyph the font lacks is Bravura's in all of them, so the score and the interface never disagree about it.

This governs drawing, not choosing. Where the user chooses among visual alternatives, a glyph a font lacks is still not offered from that font ([Font availability filtering](#spec-level-metadata)).

Bundled fonts are the tested, known-good pairing with the rendering pipeline. A specific version of each font is validated against the layout engine before each Ooloi release, its metadata included: every bundled font carries the required anchor data ([Required Anchor Data](#required-anchor-data)). Upgrading a bundled font is an application release, not a user action — the TeX model applies here. Knuth does not let users swap in a different Computer Modern and expect the same line breaks; the font and the layout engine are a tested pair.

#### Downloading the Bundled Fonts

**The font management UI offers the bundled fonts for download**, so that the user can install them and use them in other programs too. Ooloi writes the files to the user's own computer, and the user installs them as any other font; Ooloi itself installs nothing ([Why not automatic OS font installation](#why-not-automatic-os-font-installation)).

- **What is written** is the font file, unchanged, with its licence, which the SIL Open Font License asks to go with every copy, and for a music font its SMuFL metadata, which other SMuFL programs need. Profiles and brace measurements are Ooloi's own and are not included.
- **The files come from the client's own application**, so that they land on the user's computer whatever backend the client is connected to.
- **An installed copy changes nothing in Ooloi.** The local scan finds the same version with the same content hash as the bundled font, which is no difference and is not reported ([Local Font Discovery](#local-font-discovery)). When a later Ooloi bundles a newer version, the installed copy is the older one, and is reported as any other version is. Pieces made with it can still be opened as they were, since it is there.

### Local Font Discovery

After loading Bravura, the registry scans for locally installed SMuFL-compliant fonts. Font files and SMuFL metadata JSON are stored in separate locations on all platforms — the OS font system knows nothing about SMuFL metadata. The scanner must search both sets of directories and correlate results by font family name. The set of platforms Ooloi actually ships for is defined in [ADR-0050: Platform Support Policy](0050-Platform-Support-Policy.md); the tables below cover all three supported OSes.

**Font file locations (standard OS font directories):**

| Platform | User | System |
|---|---|---|
| **macOS** | `~/Library/Fonts/` | `/Library/Fonts/` |
| **Windows** | `%LOCALAPPDATA%\Microsoft\Windows\Fonts\` | `C:\Windows\Fonts\` |
| **Linux** | `~/.local/share/fonts/` | `/usr/share/fonts/`, `/usr/local/share/fonts/` |

**SMuFL metadata locations (separate, per the SMuFL specification):**

| Platform | User | System |
|---|---|---|
| **macOS** | `~/Library/Application Support/SMuFL/Fonts/<name>/<name>.json` | `/Library/Application Support/SMuFL/Fonts/<name>/<name>.json` |
| **Windows** | `%LOCALAPPDATA%/SMuFL/Fonts/<name>/<name>.json` | `%COMMONPROGRAMFILES%/SMuFL/Fonts/<name>/<name>.json` |
| **Linux** | `$XDG_DATA_HOME/SMuFL/Fonts/<name>/<name>.json` | `$XDG_DATA_DIRS/SMuFL/Fonts/<name>/<name>.json` |

A font file found in an OS font directory with matching metadata in a SMuFL directory is a fully discoverable SMuFL font; it is registered only if its metadata carries the required anchor data ([Required Anchor Data](#required-anchor-data)). A font file without metadata but matching a known SMuFL font family name (e.g., Bravura, Petaluma, Leland) is flagged as a potential SMuFL font but cannot be fully registered without its metrics. Metadata found without a corresponding font file is ignored.

When the scan finds a font already present in the registry (same family name), the registry compares version strings and content hashes. If the local font differs from the bundled one in either, the registry **does not substitute it**. On first detection, it posts a **permanent alert notification** informing the user that a different version, or a different file with the same version string, was found locally. Clicking the notification opens the font management UI, where the user chooses which version to use.

The notification persists until resolved. If the user **dismisses** the notification without making a choice, it reappears at the next startup — the unresolved version difference has not gone away. If the user **opens the font management UI and makes an explicit version choice**, that choice is persisted and the notification does not reappear. The font management UI remains accessible at any time for the user to change the decision later. A choice holds for the pieces opened after it; a piece that is open keeps the version it has ([One Version for Everyone](#one-version-for-everyone)).

Discovery without silent substitution. Nothing changes without an explicit user decision, and decisions once made are respected permanently.

### User-Supplied Fonts

The font management UI allows the user to load additional SMuFL fonts from arbitrary file paths. These go through the same registration pipeline: load bytes, parse metadata, validate SMuFL compliance and the required anchor data ([Required Anchor Data](#required-anchor-data)), compute the glyph profiles unless the cache holds them ([The Profile Cache](#the-profile-cache)), register with Skija and JavaFX, add to registry. A font that fails validation is registered with neither, since JavaFX keeps a loaded font for the lifetime of the JVM. No system installation is required — Skija loads typefaces from byte arrays, not from the OS font system.

The user-supplied fonts the registry knows are persisted in application settings and registered again at startup. If one is no longer available at its stored path, it is not registered and a notification says so; a piece that draws glyphs from it cannot be opened until it is available again, unless the piece carries it ([Piece Font Manifest and Version Matching](#piece-font-manifest-and-version-matching)).

### The Default Music Font and Glyph Deviations

There is no single font for a piece. Each piece has a **default music font**, which supplies every glyph the piece draws unless a setting says otherwise. On top of it the user may define **deviations** for any number of glyphs — all the dynamics from another SMuFL font, say, or a single notehead. A deviation names the glyph and the registered font that supplies it. Both are piece settings ([ADR-0016](0016-Settings.md)), part of the piece's house style, and both resolve through the glyph selection cascade of [ADR-0048](0048-SMuFL-Glyph-Selection-Architecture.md): house style, then piece, then the individual element. Each stores a font's family name and source, not a file path; the registry resolves the fonts when the piece is opened.

A piece has these font preferences:

- **Default music font** is the font described above.
- **Default text font** is the font the piece's text is set in, Old Standard's semi-bold by default. It says which font, and has no size.
- **A font and a size for each type of text**, such as instrument names, titles, tempo indications, expression marks, rehearsal marks and lyrics, so that the user need not choose them for each text. The font is the default text font, and follows it, until the user gives the type a font of its own. The size is in stave spaces, so that the text grows and shrinks with the stave, and is shown in points beside it: how many points it comes to depends on the layout's stave size.
- **Flat brace font** is a deviation with a preference and a default of its own: the font every flat brace is drawn from, so that no font takes Bravura's flat brace merely for lacking one of its own. It offers only the fonts that have a flat brace of their own, Finale Maestro by default ([ADR-0059 §A Form a Font Lacks Is Bravura's](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#a-form-a-font-lacks-is-bravuras)).

A flat brace is measured, elongated and bounded by its own maximum width in the font it comes from, as every glyph's metrics come from the font that supplies it, and the manifest records that font as it records every deviation's.

Backend layout computation and frontend drawing resolve every glyph to the same font. Changing the default music font or a deviation is a setting change like any other: the backend lays out again with the metrics of the fonts now supplying those glyphs, and invalidates what changed — the whole piece for the default music font, only the regions that draw the affected glyphs for a deviation. On the frontend, the Pictures and tiles built from the replaced paintlists are dropped and rebuilt off the JavaFX Application Thread, with the previous tiles or placeholders on screen until the rebuild lands, so a change of font never freezes the window ([ADR-0038](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md) §Three-Level Cache Architecture).

### Piece Font Manifest and Version Matching

Each piece records every font its layout draws on, each by family name, style, exact version string and the content hash of its font file. This is a **hard constraint**, not advisory metadata. The fonts are of two kinds:

- **Notation fonts**: the default music font and every font a deviation names, the flat brace's among them.
- **Text fonts**: every font the piece's text is set in. The width of a text decides layout as a glyph's does: the widths of the instrument names decide where a name is broken over lines, and how wide the left margin becomes when the user has it computed from them ([ADR-0059 §Names](0059-Instruments-Names-Brackets-Braces-and-Barlines.md#names)).

**The backend refuses to open a piece whose fonts it does not have.** Once the file is read, and before the piece is registered, every font in its manifest is looked for, among those the piece carries ([Fonts Carried by the Piece](#fonts-carried-by-the-piece)), the bundled fonts, those found on the computer and those the user has added, at its exact version and with the same content hash. If any is missing, or differs in either, the piece is not opened, and there is no degraded or approximate rendering. The refusal is returned as typed data, as every known failure to open a piece is ([ADR-0051](0051-Filesystem-Operations-Real-and-Virtual.md#known-open-failures-typed-data-not-exceptions)), and carries each font that failed: its family and style, the version the piece requires, and what was found in its place. The client raises one error notification that names them all ([Font Notifications](#font-notifications)).

The content hash is recorded because a font file can change without its version string changing, and glyph profiles are keyed by the file ([ADR-0056](0056-Glyph-Geometry-from-Outlines.md#frozen-as-data)): a mismatched hash is refused exactly as a mismatched version is.

This is the only honest position given the rendering architecture. The backend computes layout — glyph positions, stem lengths, beam angles, spacing — from a specific font version's metrics. A different version of the same font may have different stem widths, altered anchor points, or changed bounding boxes. Rendering with a mismatched version produces subtly incorrect output with no visible cause. Refusing to open the piece is better than drawing it incorrectly.

#### One Version for Everyone

**An open piece has exactly one version of each font, and it changes only while nobody has the piece open.** The backend lays the piece out with that version, and every client draws with it. Two people who work on one piece never see it in two versions of a font.

- **A client on another computer needs the same version.** A font the piece carries, the backend passes on to it ([Fonts Carried by the Piece](#fonts-carried-by-the-piece)). Any other it must have itself, and it checks its own fonts before it shows the piece, since the backend can answer only for the fonts on the computer it runs on. A client that lacks one is told which font and version it needs, and the font management UI provides the path to acquire and register it.
- **What an open piece draws on is what the open piece records, not what its file does.** The two differ from the moment a piece is opened with a newer version until it is saved, and whoever opens it in the meantime joins the piece as it is open.

#### Opening with a Newer Version

**Where a font differs only in that a newer version is there, the user is offered to open the piece with it.** The piece is then laid out again with the newer version, whose version and content hash its manifest takes. Layout and drawing agree, as they must, and what may differ from before is spacing and the breaks. What the user has adjusted by hand is kept, as in any new layout ([ADR-0028](0028-Hierarchical-Rendering-Pipeline.md#staleness-the-state-that-drives-incremental-formatting)). A newer version of a bundled font comes with a newer Ooloi, so that without the offer every piece made with the older one would be refused.

- **The offer is made only when a piece is opened from its file**, and nobody then has it open. The user who opens it answers for everyone, and whoever opens it afterwards is asked nothing.
- **Only a newer version is offered, never an older.** Two people with different versions of Ooloi, passing a file between them, would otherwise have the piece laid out again at every opening. A piece made with a newer version than the computer has is refused, with the version it needs.
- **The file is unchanged until the piece is saved.** Closed without saving, the piece keeps the version it had.
- **A font that is missing altogether is refused**, whatever other fonts are there.

#### Fonts Carried by the Piece

**The user can have a piece carry the fonts it draws on, where their licences allow it.** Such a piece opens anywhere exactly as it was made: on a computer that has a newer version of the font, an older one, or none. There is then nothing to refuse and nothing to offer.

- **A commercial font is never carried, and never passed on to another client.** Only two kinds of font are carried: the bundled fonts, all under the SIL Open Font License, which allows it and asks that the copyright notice and the licence go with the font; and a font whose own file names an open licence. Every other font is taken to be commercial, and the user cannot override that. An openly licensed font whose file does not say so is therefore not carried either, which costs less than spreading a font its designer sells.
- **The embedding permissions in a font file (`fsType`) do not decide it.** They are wrong in both directions: some openly licensed fonts restrict embedding there, and some commercial ones do not.
- **The font file is carried whole and unchanged**, so that its content hash is the one the manifest records, with its licence and, if it is a music font, its SMuFL metadata.
- **Its glyph profiles come with it**, and a music font's brace measurements, so that the piece can be laid out as soon as it is opened, where computing them could take minutes. They are the same files that are stored for any font, and are read by the same rule: only if they match the font's content hash and the algorithm's version ([The Profile Cache](#the-profile-cache)).
- **What it adds to the file** is mostly the profiles: about 7 MB for Bravura, of which the font itself is 0.4 MB, 5 MB for Finale Maestro and 2.4 MB for Old Standard's semi-bold. A piece in the default fonts grows by about 15 MB, which is why carrying them is a choice.
- **The fonts are beside the piece in its file, not in the piece**, since they are no part of what an undo restores or of what a client fetches as the piece's structure.
- **A carried font serves the piece that carries it.** It is not added to the user's own fonts.

### Font Notifications

The registry reports what it does, so that the user can see which fonts are in use and why one is not. Information fades by itself; warnings and errors stay until the user dismisses them ([ADR-0036](0036-Collaborative-Sessions-and-Hybrid-Transport.md#notification-model)).

| Kind | What it reports |
|---|---|
| Information | Fonts loaded, and for which piece |
| | Fonts released |
| | New music fonts found on the computer |
| | A font's profiles being computed, and when they are ready ([The Profile Cache](#the-profile-cache)) |
| Warning | A font on the computer differs from the bundled one in version or content ([Local Font Discovery](#local-font-discovery)) |
| | A music font found without its SMuFL metadata, which cannot be registered |
| | A font the user supplied is no longer at its stored path ([User-Supplied Fonts](#user-supplied-fonts)) |
| Error | A font rejected, and what its metadata lacks ([Required Anchor Data](#required-anchor-data)) |
| | A font file that cannot be read |
| | A piece not opened because fonts are missing or differ, each named with the version required ([Piece Font Manifest and Version Matching](#piece-font-manifest-and-version-matching)) |

- **One notification reports one event, however many fonts it concerns.** Ten fonts rejected by one scan are one notification that names ten. The number of notifications that wait to be dismissed is limited, and one above the limit is not shown, so a notification for each font would hide some of them.
- **What happens while the splash screen is showing is reported when it has closed.** Notifications cannot be shown before then.
- **The backend reports what happened as data**, and each client writes the text in its own language ([ADR-0039](0039-Localisation-Architecture.md)). A standalone backend has no notifications, and writes to its log.

### UI Integration

A JavaFX control displaying a SMuFL glyph sets its text content to the appropriate Unicode Private Use Area codepoint and its font family to the JavaFX family name, from the registry, of the font that supplies that glyph. No image files, no SVG paths, no special rendering. It is a character in a font.

When the font supplying a glyph changes, every UI control displaying that glyph updates because its font family resolves to the new typeface. The mechanism is JavaFX's standard font resolution, not a custom invalidation system.

This applies to clef selectors, key signature displays, note value selectors, articulation palettes, and any other UI element that shows a musical symbol. The same glyph the Skija score renderer draws appears in the UI through JavaFX's normal text layout — one font for each glyph, two rendering paths, one source of truth.

---

## Rationale

### Why bundled-first

The rendering pipeline is backend-authoritative (ADR-0038). The backend computes glyph metrics, bounding boxes, and anchor points from SMuFL metadata to produce paintlists; the frontend renders those paintlists using the corresponding typefaces. If the two sides disagree about which font supplies a glyph — or use different versions of the same font — the result is misaligned notation. Bundling a specific, tested version of each font and loading it by default eliminates this class of defect.

### Why discovery without silent substitution

A system-installed font might be a newer version with different stem widths, altered anchor points, or additional glyphs. Silently preferring it over the bundled version produces layout drift with no visible cause — the user sees different output and has no way to diagnose why. The notification pattern gives the user the information and the choice without risking invisible rendering changes.

### Why exact version matching for pieces

A font version is not an aesthetic preference — it is a layout parameter. Bravura 1.392 and Bravura 1.400 may differ in stem widths, anchor point positions, bounding box extents, or engraving defaults. The backend computes layout from these values. If a client renders the resulting paintlist with a different font version, glyph positions will not match the computed layout. The misalignment may be subtle — a stem slightly too long, a beam at a slightly wrong angle — but it is real, and there is no way for the user to diagnose it.

The alternative — "best effort" rendering with a close-enough version — was rejected. It trades a clear, actionable error ("you need Bravura 1.392") for silently incorrect output. In a multi-user environment, it would mean different participants see different renderings of the same piece with no indication that anything is wrong. Exact matching is strict, but it is the only position consistent with the backend-authoritative rendering model.

Opening a piece with a newer version, when the user agrees to it, is not best effort: the piece is laid out again from the newer version's own values, and what is drawn matches what was computed ([Opening with a Newer Version](#opening-with-a-newer-version)). It is the user's choice because spacing and breaks may move.

### Why dual registration

Skija and JavaFX maintain separate font systems. Skija loads typefaces explicitly from data; JavaFX resolves fonts by family name from its internal registry. Both need access to the same font for different purposes. Registering both from the same source bytes in a single operation guarantees they are always in agreement.

### Why not automatic OS font installation

We considered having Ooloi install its bundled SMuFL fonts into the operating system's font directories so they would be available to other applications. This was rejected.

Ooloi does not need OS-installed fonts for its own rendering. The registry loads fonts from JAR resources as byte arrays — `Typeface/makeFromData` for Skija, `Font.loadFont` on an InputStream for JavaFX. Both are process-scoped and require no system installation. The bundled-first architecture is entirely self-contained.

Java provides no API for OS-level font installation. The entire operation is platform-specific: a file copy to `~/Library/Fonts/` on macOS (which auto-detects the new font), a file copy plus registry entry plus a `AddFontResource` Win32 call via JNA on Windows, and a file copy plus `fc-cache` on Linux. SMuFL metadata JSON must be written to a separate set of platform-specific directories defined by the SMuFL specification — there is no API for this either, only a filesystem convention. Three platform code paths, each with different post-copy requirements, maintained indefinitely.

The benefit — making bundled SMuFL fonts available to other applications — does not justify the cost. Users who want the fonts system-wide download them from the font management UI ([Downloading the Bundled Fonts](#downloading-the-bundled-fonts)) and install them through the normal OS mechanisms. Ooloi should not take on responsibility for fonts it places into the OS: version management across Ooloi upgrades, cleanup on uninstall, and potential conflicts with user-installed versions of the same font all become Ooloi's problem for no gain to Ooloi's own rendering.

---

## Consequences

**Positive**

- Rendering is deterministic: the same font version is used for layout computation and drawing, across backend and frontend, regardless of what the user has installed locally.
- SMuFL glyphs appear in both the score and UI controls from the same font, with no image assets or special rendering paths.
- Users choose a piece's default music font and may draw any number of glyphs from other SMuFL fonts. The aesthetic choice is theirs; the rendering invariant is maintained by the architecture, glyph by glyph.
- Local font discovery respects the user's agency — newer versions and alternative fonts are surfaced, not ignored — without introducing silent rendering changes. Dismissed notifications reappear until the user makes an explicit choice; resolved choices are permanent.
- In multi-user environments, exact font version matching guarantees all participants see identical rendering. There is no class of "works on my machine" font drift.
- The font registry is a clean Integrant component with no global state; it can be started and stopped in tests.
- Every glyph is attached at the points its own designer gave it.
- A piece that carries its fonts opens exactly as it was made on any computer, and in any later Ooloi ([Fonts Carried by the Piece](#fonts-carried-by-the-piece)).
- Loading a bundled font costs nothing but reading its precomputed profiles, and only Bravura's are read at startup; no other font's profiles occupy memory except while an open piece draws on it ([Font Registry Component](#font-registry-component)).

**Negative**

- Some SMuFL fonts cannot be used, and some offer fewer glyphs than they contain. SMuFL leaves every anchor optional: a font without stem or flag attachments is rejected, and a glyph without an anchor its use needs is withheld from that use ([Required Anchor Data](#required-anchor-data)).
- Upgrading bundled fonts requires an Ooloi release. Users who want a newer version of a bundled font before the next release must use the local font path and explicitly opt in.
- The local font scan adds startup time proportional to the number of fonts installed on the system. The scan should be bounded (check known directories, match known family names or metadata files, do not parse every installed font).
- JavaFX's `Font.loadFont` registers fonts globally for the JVM lifetime. If multiple font versions of the same family are loaded (bundled and user-supplied), JavaFX's family name resolution may be ambiguous. The registry must manage this — either by loading only the versions an open piece's manifest names, or by qualifying family names.
- Registering a font that is not bundled computes its profiles once, which takes from tens of seconds to a few minutes; a later registration of the same file reads the cache ([The Profile Cache](#the-profile-cache)).
- Exact version matching means a client cannot open a piece created with a font version it does not have, unless the piece carries the font or the user accepts a newer version. This is intentional friction: the user is told exactly what is needed and can acquire it through the font management UI. The alternative — silent misrendering — is worse.

---

## References

### Related ADRs

- [ADR-0006: SMuFL](0006-SMuFL.md) — adopts SMuFL as the sole font standard; this ADR implements the management layer
- [ADR-0048: SMuFL Glyph Selection Architecture](0048-SMuFL-Glyph-Selection-Architecture.md) — class-driven glyph selection mechanism built on the spec-level metadata this ADR loads
- [ADR-0005: JavaFX and Skija](0005-JavaFX-and-Skija.md) — frontend rendering framework; Skija draws the score, JavaFX draws the UI
- [ADR-0003: Plugins](0003-Plugins.md) — plugin system that may extend SMuFL-based notation with specialised symbols
- [ADR-0016: Settings](0016-Settings.md) — the default music font, glyph deviations and engraving values are piece settings
- [ADR-0043: Frontend Settings](0043-Frontend-Settings.md) — the user-supplied fonts the registry knows are stored in application settings
- [ADR-0017: System Architecture](0017-System-Architecture.md) — Integrant component lifecycle
- [ADR-0028: Hierarchical Rendering Pipeline](0028-Hierarchical-Rendering-Pipeline.md) — consumer of font metrics for spatial calculations
- [ADR-0022: Lazy Frontend-Backend Architecture](0022-Lazy-Frontend-Backend-Architecture.md) — how long a piece stays open in the backend, and with it its fonts
- [ADR-0031: Frontend Event-Driven Architecture](0031-Frontend-Event-Driven-Architecture.md) — a client's hold on a piece, and with it on the piece's fonts
- [ADR-0036: Collaborative Sessions and Hybrid Transport](0036-Collaborative-Sessions-and-Hybrid-Transport.md) — which notifications fade and which stay
- [ADR-0051: Filesystem Operations, Real and Virtual](0051-Filesystem-Operations-Real-and-Virtual.md) — failures to open a piece as typed data, a missing font's among them
- [ADR-0038: Backend-Authoritative Rendering and Terminal Frontend Execution](0038-Backend-Authoritative-Rendering-and-Terminal-Frontend-Execution.md) — rendering invariant: backend layout and frontend drawing must agree on which font supplies each glyph; a change of font invalidates Pictures and tiles through the ordinary route
- [ADR-0056: Glyph Geometry from Outlines](0056-Glyph-Geometry-from-Outlines.md) — glyph profiles, computed from the outlines once per font file, shipped with the bundled fonts and cached for any other, keyed by the font file’s content hash and the algorithm’s version
- [ADR-0039: Localisation Architecture](0039-Localisation-Architecture.md) — the platform directory, where the profiles of fonts that are not bundled are cached
- [ADR-0059: Instruments: Names, Brackets, Braces, and Barlines](0059-Instruments-Names-Brackets-Braces-and-Barlines.md) — brackets and braces, whose brace sizes are found by name among a font's optional glyphs or alternates

### External References

- [SMuFL Specification](https://www.w3.org/2021/03/smufl14/index.html) — Standard Music Font Layout, W3C Community Group
- [Bravura](https://github.com/steinbergmedia/bravura) — reference SMuFL font, canonical fallback for Ooloi
- [Old Standard font family](https://github.com/PeterBengtson/Old-Standard-font-family) — Ooloi's default text font, in eight styles, free to download for use in other programs
- [SMuFL metadata specification](https://www.w3.org/2021/03/smufl14/specification/font-specific-metadata.html) — JSON metadata format for glyph bounding boxes, anchors, and engraving defaults
