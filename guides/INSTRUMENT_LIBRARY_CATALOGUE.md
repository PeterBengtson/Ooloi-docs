# Bundled Instrument Library

## Table of Contents

- [Overview](#overview)
- [Woodwinds](#woodwinds)
  - [Flutes](#flutes)
  - [Double Reeds](#double-reeds)
  - [Clarinets](#clarinets)
  - [Saxophones](#saxophones)
  - [Bassoons](#bassoons)
- [Brass](#brass)
  - [Modern Horns](#modern-horns)
  - [Wagner Tubas](#wagner-tubas)
  - [Historical Horns (Old Notation)](#historical-horns-old-notation)
  - [Trumpets](#trumpets)
  - [Trombones](#trombones)
  - [Tubas](#tubas)
- [Percussion](#percussion)
  - [Timpani](#timpani)
  - [Pitched Percussion](#pitched-percussion)
  - [Unpitched Percussion](#unpitched-percussion)
- [Special Effects](#special-effects)
- [Other](#other)
  - [Bagpipes](#bagpipes)
  - [Japanese Flute](#japanese-flute)
  - [Ocarinas](#ocarinas)
  - [Folk Plucked](#folk-plucked)
  - [Electronics](#electronics)
- [Keyboards](#keyboards)
- [Plucked Instruments](#plucked-instruments)
  - [Harp](#harp)
  - [Plucked Strings](#plucked-strings)
- [Voices](#voices)
  - [Choirs](#choirs)
  - [Solo Voices](#solo-voices)
- [Strings](#strings)
  - [Sections and Solos](#sections-and-solos)
  - [Divisi](#divisi)
- [Early Instruments](#early-instruments)
  - [Recorders](#recorders)
  - [Baroque Woodwinds](#baroque-woodwinds)
  - [Renaissance and Early Baroque Winds](#renaissance-and-early-baroque-winds)
  - [Baroque Strings](#baroque-strings)
  - [Baroque Brass](#baroque-brass)
  - [Baroque Keyboards and Plucked](#baroque-keyboards-and-plucked)
- [References](#references)

---

## Overview

Ooloi ships with a bundled instrument library covering the full modern symphony orchestra and
beyond: woodwinds, brass, strings, percussion, keyboards, plucked instruments, voices, choirs,
special-effect instruments, and a selection of historical instruments.

Each instrument appears in up to four language editions — Italian, German, French, and English —
with names and abbreviations drawn from standard orchestral tradition. Instruments whose names
do not vary across these languages carry fewer editions. Every edition is a separate entry
with its own identity. The bundled library contains **315 instruments** across eight families,
yielding **1,176 language-specific library entries**:

| Family | Instruments | Entries |
|---|---:|---:|
| Woodwinds | 61 | 241 |
| Brass | 62 | 245 |
| Percussion | 66 | 219 |
| Other | 27 | 84 |
| Keyboards | 24 | 93 |
| Plucked | 12 | 45 |
| Voices | 21 | 84 |
| Strings | 42 | 165 |
| **Total** | **315** | **1,176** |

The bundled library is a starting point, not a closed set. Any instrument not listed here —
whether a historical reconstruction, a microtonal variant, a folk instrument, or a newly
invented sound source — can be added by the user at any time through the Instrument Library
window and is saved permanently to the user's library.

**Transposing instruments** are marked with their transposition interval relative to written
pitch: "major second below written" means the instrument sounds a major second lower than
the note on the page. Non-transposing instruments show "—" in the Transposition column.

**Barlines** break before and after the instruments whose staves are read together, and before
and after those that stand alone: every instrument of the keyboard family, whatever its number
of staves, the harp, the kora, the marimba and the glass harmonica on great staves, the
cimbalom, the zither, every choir and every solo voice, the electronics and the tape. Their
barlines join their own staves and no others. Within an organ the pedal stave breaks them before
it, so that they join the two manual staves and stop there; within a choir every stave does,
leaving the words between the staves clear. Every other instrument says nothing, the percussion
included, and is joined to its neighbours or broken from them as the rest of the score decides
([ADR-0059 §Barlines Joined and Broken](../ADRs/0059-Instruments-Names-Brackets-Braces-and-Barlines.md#barlines-joined-and-broken)).

**Extra space** above or below the staves is given to the voices and to percussion without
definite pitch. Every choir and every solo voice, the narrator included, has 2 stave spaces more
below each stave, for the words. Percussion and special effects on a single line stand 1 stave
space closer to the stave above. Percussion without definite pitch on five lines stands 2 closer:
the drum kit, temple blocks, tom-tom, rototoms, timbales, bongos, congas, agogô, djembe, tabla
and cajón. Every other instrument has none, the tuned percussion and the cowbells included. The
space counts between the staves of a system, never from one system to the next
([ADR-0045 §Instrument Fields](../ADRs/0045-Instrument-Library.md#instrument-fields)).

**Subfamilies** say what each instrument is within its family, whatever its size, key, language or
notation: the clarinets in E♭, B♭ and A, the basset horn and the bass clarinet in either notation
are all `:clarinets`. The 315 instruments have 120 between them:

| Family | Subfamilies |
|---|---|
| Woodwinds | `:flutes` `:oboes` `:clarinets` `:saxophones` `:bassoons` `:recorders` `:chalumeaux` `:cornetts` `:crumhorns` `:shawms` `:sorduns` `:dulcians` `:duduks` |
| Brass | `:horns` `:wagner-tubas` `:tenor-horns` `:mellophones` `:trumpets` `:cornets` `:flugelhorns` `:trombones` `:baritone-horns` `:euphoniums` `:tubas` `:ophicleides` `:serpents` `:sackbuts` |
| Percussion | `:timpani` `:mallets` `:tubular-bells` `:crotales` `:kalimbas` `:glass-harmonicas` `:steel-pans` `:gongs` `:drums` `:tom-toms` `:rototoms` `:drum-kits` `:cymbals` `:triangles` `:tambourines` `:castanets` `:claves` `:wood-blocks` `:guiros` `:maracas` `:rutes` `:sleigh-bells` `:wind-chimes` `:bell-trees` `:vibraslaps` `:flexatones` `:cabasas` `:brake-drums` `:metal-junk` `:hammers` `:lions-roars` `:bongos` `:congas` `:timbales` `:agogos` `:djembes` `:tablas` `:cajons` `:wind-machines` `:anvils` `:slapsticks` `:ratchets` `:ships-bells` `:thunder-machines` `:cowbells` `:sirens` |
| Other | `:bagpipes` `:shakuhachis` `:ocarinas` `:zithers` `:cimbaloms` `:kotos` `:shamisens` `:sitars` `:ouds` `:koras` `:bouzoukis` `:balalaikas` `:domras` `:electronics` |
| Keyboards | `:pianos` `:organs` `:harpsichords` `:celestas` `:accordions` `:harmoniums` `:melodicas` `:harmonicas` `:ondes-martenot` `:theremins` `:mellotrons` `:synthesizers` `:clavichords` |
| Plucked | `:harps` `:guitars` `:electric-basses` `:banjos` `:mandolins` `:ukuleles` `:lutes` |
| Voices | `:choirs` `:solo-voices` `:narrators` |
| Strings | `:solo-violins` `:solo-violas` `:solo-violoncellos` `:solo-double-basses` `:violins` `:violas` `:violoncellos` `:double-basses` `:viols` `:hurdy-gurdies` |

---

## Woodwinds

### Flutes

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Piccolo | treble | Octave above written | |
| Flute | treble | — | |
| Alto Flute in G | treble | Perfect fourth below written | |
| Bass Flute | treble | Octave below written | |

### Double Reeds

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Oboe | treble | — | |
| Oboe d'amore in A | treble | Minor third below written | |
| English Horn in F | treble | Perfect fifth below written | Cor anglais |
| Bass Oboe | treble | Octave below written | |
| Heckelphone | treble | Octave below written | |

### Clarinets

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Clarinet in E♭ | treble | Minor third above written | |
| Clarinet in D | treble | Major second above written | |
| Clarinet in C | treble | — | |
| Clarinet in B♭ | treble | Major second below written | |
| Clarinet in A | treble | Minor third below written | |
| Alto Clarinet in E♭ | treble; bass | Major sixth below written | Standard American concert band instrument |
| Basset Horn in F | treble; bass | Perfect fifth below written | |
| Bass Clarinet — French notation | treble | Major ninth below written | See notation variants below |
| Bass Clarinet — German notation | bass | Major second below written | See notation variants below |
| Contrabass Clarinet — French notation | treble | Two octaves + major second below written | |
| Contrabass Clarinet — German notation | bass | Major ninth below written | Bass clef absorbs one octave |

**Notation variants for Bass Clarinet and Contrabass Clarinet**

Two professional notations coexist in the published literature, differing in transposition interval and default clef. Both variants are included in the library.

| Variant | Default clef | Transposition |
|---|---|---|
| Bass Clarinet — French notation | treble | Major ninth below written |
| Bass Clarinet — German notation | bass | Major second below written |
| Contrabass Clarinet — French notation | treble | Two octaves + major second below written |
| Contrabass Clarinet — German notation | bass | Major ninth below written |

### Saxophones

All saxophones are written in treble clef; the alto and tenor also carry bass clef as an
auxiliary clef. They share a common fingering system but transpose against concert pitch by
different intervals depending on the size of the instrument.

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Sopranino Saxophone in E♭ | treble | Minor third above written | Rare; used in some military and chamber music |
| Soprano Saxophone in B♭ | treble | Major second below written | |
| Alto Saxophone in E♭ | treble; bass | Major sixth below written | |
| Tenor Saxophone in B♭ | treble; bass | Major ninth below written | |
| Baritone Saxophone in E♭ | treble | Major thirteenth below written | |
| Bass Saxophone in B♭ | treble | Two octaves + major second below written | Rare; mainly 19th-century band repertoire |
| Contrabass Saxophone in E♭ | treble | Two octaves + major sixth below written | Extremely rare |

### Bassoons

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Bassoon | bass; tenor | — | |
| Contrabassoon | bass | Octave below written | |
| Contrabass Sarrusophone | bass | Octave below written | Metal double reed; French orchestral substitute for contrabassoon |

---

## Brass

### Modern Horns

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Horn in F | treble; bass | Perfect fifth below written | Modern standard; bass clef uses same transposition as treble |
| Tenor Horn in E♭ | treble | Major sixth below written | British brass band instrument; "Alto Horn" is the American name; Althorn (German); Saxhorn alto (French); Flicorno contralto (Italian) |
| Mellophone in F | treble | Perfect fifth below written | Band substitute for horn; forward-facing bell for marching |

### Wagner Tubas

Wagner tubas are played by horn players (identical mouthpiece and fingering). No single
notation standard exists: transposition and clef both vary by composer and even by work.
The bundle carries the conventions that actually appear in the core repertoire.

**Modern F-horn convention.** Both tubas are written in treble clef transposing a perfect
fifth below written, exactly like Horn in F. This is what Éditions Plamondon recommends for
new parts and the dominant default in modern editions. It lets horn players switch between
horn and Wagner tuba parts without mental recalibration.

**Historical "basso" transposition.** The tenor in B♭ sounds a major ninth below written
("B♭ basso") and the bass in F sounds a perfect twelfth below written (octave-displaced F).
This is the transposition Bruckner and Strauss both use. The clef, however, splits them:

- **Bruckner** (Symphonies 7, 8, 9) writes the basso transposition in **bass clef**.
- **Strauss** (e.g. *Elektra*, *Eine Alpensinfonie*) writes the same basso transposition in
  **treble clef**. This is also Sibelius's default for Wagner Tuba and what Éditions
  Plamondon identifies as the most common engraving of the instrument today.

Wagner's own *Ring* uses a different, inconsistent set of conventions: B♭ "alto" and F parts
sounding a major second and a perfect fifth below written in *Das Rheingold*; unusual keys
such as E♭ tenor tuba and C or B♭ bass tuba in *Die Walküre* and *Siegfried*. These Ring
variants are not in the bundle; when performing from those parts, use the modern
F-horn entries and transpose by hand, or add a user-library entry with the required
transposition.

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Tenor Wagner Tuba in B♭ | treble; bass | Perfect fifth below written | Modern F-horn convention; recommended for new parts |
| Bass Wagner Tuba in F | treble; bass | Perfect fifth below written | Modern F-horn convention; recommended for new parts |
| Tenor Wagner Tuba in B♭ (Strauss basso, treble) | treble | Major ninth below written | B♭ basso; Strauss (*Elektra*, *Alpensinfonie*); Sibelius default |
| Bass Wagner Tuba in F (Strauss basso, treble) | treble | Perfect twelfth below written | Octave-displaced F; Strauss |
| Tenor Wagner Tuba in B♭ (Bruckner basso, bass clef) | bass | Major ninth below written | B♭ basso; Bruckner 7, 8, 9 |
| Bass Wagner Tuba in F (Bruckner basso, bass clef) | bass | Perfect twelfth below written | Octave-displaced F; Bruckner 7, 8, 9 |

For the full taxonomy of transpositions across the Ring Cycle, Bruckner's symphonies, the
Dorico/MuseScore/Sibelius defaults, and the practical consequences for modern performers,
see Éditions Plamondon's [*Notation for Wagnertuba: The Definitive Guide*](https://editionsplamondon.com/blogs/news/notation-for-wagnertuba-the-definitive-guide).

### Historical Horns (Old Notation)

Natural horns in various keys appear in Classical and Romantic scores. In these works the bass
clef follows *old notation*: the written note sounds one octave higher than under modern
convention, which is equivalent to adding an octave to the treble clef transposition. Treble
and bass clef therefore yield different transposition intervals for the same instrument.

These horns take no key signature, their accidentals written out: each carries a keyless key
signature among its key signature overrides
([ADR-0034 §Instruments Without a Key Signature](../ADRs/0034-Key-Signature-Architecture.md#instruments-without-a-key-signature)).

| Instrument | Treble clef | Bass clef (old notation) |
|---|---|---|
| Horn in C | Octave below written | Concert pitch |
| Horn in D | Minor 7th below written | Major 2nd above written |
| Horn in E♭ | Minor 6th below written | Major 3rd above written |
| Horn in E | Major 6th below written | Minor 3rd above written |
| Horn in F | Perfect 5th below written | Perfect 4th above written |
| Horn in G | Perfect 4th below written | Perfect 5th above written |
| Horn in A | Minor 3rd below written | Major 6th above written |
| Horn in B♭ alto | Major 2nd below written | Minor 7th above written |
| Horn in B♭ basso | Major 9th below written | Major 2nd below written |

### Trumpets

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Trumpet in C | treble | — | Modern standard |
| Trumpet in D | treble | Major second above written | Baroque clarino register |
| Trumpet in E♭ | treble | Minor third above written | Baroque clarino; also modern piccolo variant |
| Trumpet in E | treble | Major third above written | Baroque clarino register |
| Trumpet in F (orchestral) | treble | Perfect fifth below written | 19th-century low orchestral instrument; Mahler, Berg, Schoenberg, Webern |
| Piccolo Trumpet in F | treble | Perfect fourth above written | High register; Baroque clarino variant |
| Trumpet in G | treble | Perfect fifth above written | Baroque clarino register |
| Trumpet in A | treble | Minor third below written | Standard alternative to B♭ trumpet in sharp keys |
| Piccolo Trumpet in A | treble | Major sixth above written | High register; Baroque clarino variant |
| Trumpet in B♭ | treble | Major second below written | Modern standard |
| Piccolo Trumpet in B♭ | treble | Minor seventh above written | High register; one octave above standard B♭ |
| Cornet in B♭ | treble | Major second below written | Separate entry from trumpet |
| Soprano Cornet in E♭ | treble | Minor third above written | Leads the brass band |
| Flugelhorn in B♭ | treble | Major second below written | Conical-bore; warmer tone than trumpet; *flicorno soprano* (Italian); *bugle* (French) |
| Bass Trumpet in C | treble; bass; tenor | Treble: octave below written; bass/tenor: concert pitch | Treble clef notation (trumpet players) transposes an octave; bass/tenor clef (trombone players) is at concert pitch |

### Trombones

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Soprano Trombone | treble | — | |
| Alto Trombone | alto; treble | — | |
| Tenor Trombone | bass; tenor | — | |
| Bass Trombone | bass | — | |
| Contrabass Trombone | bass | — | |
| Cimbasso | bass | — | Valved contrabass trombone; Verdi, Puccini, film scoring |

### Tubas

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Baritone Horn in B♭ (orchestral) | bass | — | Narrower bore than euphonium; concert pitch in bass clef; *flicorno tenore* (Italian); *saxhorn baryton* (French) |
| Baritone Horn in B♭ (brass band) | treble | Major ninth below written | British brass band notation |
| Euphonium (orchestral) | bass | — | Concert pitch in bass clef; orchestral and wind ensemble notation |
| Euphonium (brass band) | treble | Major ninth below written | British brass band notation; whole part in treble clef |
| Bass Tuba | bass | — | |
| Contrabass Tuba | bass | — | |
| Sousaphone in B♭ (concert band) | bass | — | B♭ bass; concert pitch in bass clef; marching and concert band |
| Sousaphone in B♭ (brass band) | treble | Major ninth below written | British brass band notation |
| Bombardon in E♭ (military band) | bass | — | E♭ bass; concert pitch in bass clef |
| Bombardon in E♭ (brass band) | treble | Major sixth below written | E♭ bass in British brass band; treble clef notation |
| Bombardon in B♭ (military band) | bass | — | B♭ bass; concert pitch in bass clef; Berg's *Wozzeck* (military stage band) |
| Bombardon in B♭ (brass band) | treble | Major ninth below written | B♭ bass in British brass band; treble clef notation |
| Ophicleide | bass | — | 19th-century keyed brass; precursor to the tuba; Mendelssohn, Berlioz, early Verdi |

---

## Percussion

### Timpani

| Instrument | Clef(s) | Notes |
|---|---|---|
| Timpani | bass | Standard orchestral timpani; single stave |
| Piccolo Timpani | bass | Small timpani; higher pitch range |

Both take no key signature, their accidentals written out, as the horns in old notation do.

### Pitched Percussion

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Glockenspiel | treble | Two octaves above written | 1 stave |
| Xylophone | treble | Octave above written | 1 stave |
| Marimba | treble | — | 1 stave |
| Marimba (Great Stave) | treble; bass | — | 2 staves |
| Vibraphone | treble | — | 1 stave |
| Tubular Bells | treble | — | 1 stave; Chimes / Röhrenglocken |
| Crotales | treble | Two octaves above written | 1 stave; Antique Cymbals |
| Crotale | treble | Two octaves above written | 1 stave; single instrument, specific pitch |
| Kalimba | treble | — | 1 stave; Thumb piano / mbira; Crumb, Reich |
| Glass Harmonica | treble; bass | — | 2 staves; Glass armonica |
| Soprano Steel Pan | treble | — | 1 stave; Tenor pan; highest register |
| Alto Steel Pan | treble | — | 1 stave; Double tenor |
| Tenor Steel Pan | treble | — | 1 stave |
| Baritone Steel Pan | treble | — | 1 stave; Guitar pan |
| Tuned Gongs | treble | — | 1 stave; Pitched; Puccini, Messiaen, Britten |
| Bass Steel Pan | bass | — | 1 stave |

### Unpitched Percussion

**Drums**

| Instrument | Notes |
|---|---|
| Bass Drum | |
| Snare Drum | Side Drum |
| Tenor Drum | |
| Military Drum | |
| Tom-tom | |
| Rototoms | Pitch-shifting drums; Carter, Boulez |
| Drum Kit | Standard kit: bass drum, snare, hi-hat, toms, ride, crash |

**Cymbals and Gongs**

| Instrument | Notes |
|---|---|
| Crash Cymbals | |
| Suspended Cymbal | |
| Ride Cymbal | |
| Sizzle Cymbal | Riveted suspended cymbal |
| Chinese Cymbal | |
| Tam-tam | |
| Finger Cymbals | |

**Small and Hand Percussion**

| Instrument | Notes |
|---|---|
| Triangle | |
| Tambourine | |
| Castanets | |
| Claves | |
| Wood Block | |
| Temple Blocks | |
| Guiro | |
| Maracas | |
| Rute | Birch-switch bundle |
| Sleigh Bells | Jingle bells; Mahler, Bartók |
| Wind Chimes | Mark tree / bar chimes |
| Bell Tree | Vertically mounted graduated bells |
| Vibraslap | |
| Flexatone | Schoenberg, Khachaturian |
| Cabasa | |

**Other Unpitched**

| Instrument | Notes |
|---|---|
| Brake Drum | Automotive brake drums; roughly pitched metal |
| Metal Junk | Unspecified scrap metal; Bengtson (*Schakt*), Varèse |
| Hammer | Mallet on wooden box (Kasten) |
| Lion's Roar | String drum; Varèse |
| Ship's Bell | Low-pitched metal bell, struck in pairs; Britten (*Peter Grimes*) |

**Latin and World Percussion**

| Instrument | Notes |
|---|---|
| Bongos | |
| Congas | |
| Timbales | |
| Agogô | Double bell |
| Djembe | West African goblet drum |
| Tabla | Indian; pair of drums (bayan + dayan) |
| Cajón | Peruvian box drum |

---

## Special Effects

| Instrument | Notes |
|---|---|
| Wind Machine | Windmaschine / Machine à vent; rotating ribbed cylinder |
| Thunder Machine | Donnermaschine / Machine à tonnerre; large drum or metal sheet |
| Cowbells | Herdenglocken / Cloches de vache; multiple pitched cowbells |
| Slapstick (Whip) | Peitsche / Fouet; two flat boards |
| Ratchet | Ratsche / Crécelle; notched rotating wheel |
| Anvil | Verdi, Wagner |
| Siren | Varèse, Ligeti |

---

## Other

Instruments outside standard orchestral, chamber music, and marching band practice. Includes folk instruments, sound effects, and other specialist instruments.

### Bagpipes

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Great Highland Bagpipe | treble | Major second below written | Chanter written in B♭ key signature |
| Uilleann Pipes | treble | — | Irish bellows-blown pipes; D chanter |
| Northumbrian Smallpipes | treble | — | English bellows-blown smallpipes |

### Japanese Flute

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Shakuhachi | treble | — | Japanese end-blown bamboo flute |

### Ocarinas

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Soprano Ocarina | treble | — | |
| Alto Ocarina | treble | — | |
| Bass Ocarina | treble | — | |

### Folk Plucked

| Instrument | Staves | Transposition | Notes |
|---|---|---|---|
| Zither | 2 | — | Austrian/Bavarian; melody + accompaniment staves |
| Cimbalom | 2 | — | Hungarian hammered dulcimer; concert pitch |
| Koto | 1 | — | Japanese 13-string zither |
| Kora | 2 | — | West African 21-string harp-lute; great stave |
| Shamisen | 1 | — | Japanese 3-string lute |
| Sitar | 1 | — | Indian; with sympathetic strings |
| Oud | 1 | — | Middle Eastern/North African fretless lute |
| Bouzouki | 1 | — | Greek tetrachordo; four double courses; C3–E5 |
| Bouzouki (Irish) | 1 | — | GDAD tuning; flat-backed; G2–E5 |
| Balalaika Prima | 1 | — | Soprano range |
| Balalaika Sekunda | 1 | — | Alto range |
| Balalaika Alto | 1 | — | |
| Balalaika Bass | 1 | — | |
| Balalaika Contrabass | 1 | Octave below written | |
| Domra Piccolo | 1 | — | |
| Domra Prima | 1 | — | Also called "Soprano" in English sources |
| Domra Alto | 1 | — | |
| Domra Bass | 1 | — | |

### Electronics

| Instrument | Stave lines | Notes |
|---|---|---|
| Electronics | 0 | Electroacoustic; no stave lines |
| Tape | 0 | Fixed-media playback; no stave lines |

---

## Keyboards

| Instrument | Staves | Transposition | Notes |
|---|---|---|---|
| Piano | 2 | — | |
| Electric Piano | 2 | — | Rhodes, Wurlitzer, and similar; concert pitch |
| Organ (Manuals) | 2 | — | Manuals only |
| Organ | 3 | — | Two manual staves + pedal |
| Hammond Organ | 2 | — | Two manuals |
| Harpsichord | 2 | — | Both 1- and 2-manual instruments notated on 2 staves |
| Celesta | 2 | Octave above written | |
| Harmonium | 2 | — | Reed organ |
| Accordion | 2 | — | |
| Bandoneón | 2 | — | Bisonoric; Argentine tango; great stave |
| Concertina (English) | 1 | — | Unisonoric; same note in/out |
| Concertina (Anglo) | 1 | — | Bisonoric; different notes in/out |
| Melodica | 1 | — | Blow organ / pianica |
| Chromatic Harmonica | 1 | — | Button-operated chromatic scale |
| Diatonic Harmonica | 1 | — | Key specified per piece |
| Ondes Martenot | 1 | — | Electronic monophonic; keyboard or ribbon controller |
| Theremin | 1 | — | Electronic; no physical contact; continuous pitch |
| Prepared Piano | 2 | — | Objects placed on/between strings; Cage |
| Tack Piano | 2 | — | Tacks in hammer felts; honky-tonk timbre |
| Toy Piano | 1 | — | Cage, Crumb; usually 2–3 octave range |
| Mellotron | 1 | — | Tape-replay keyboard; Beatles, King Crimson |
| Synthesizer | 2 | — | Keyboard-based; concert pitch |

---

## Plucked Instruments

### Harp

| Instrument | Staves | Transposition | Notes |
|---|---|---|---|
| Harp | 2 | — | Double-action |

### Plucked Strings

| Instrument | Staves | Transposition | Notes |
|---|---|---|---|
| Guitar | 1 | Octave below written | Classical guitar |
| Electric Guitar | 1 | Octave below written | Lead / rhythm |
| Electric Guitar (7-string) | 1 | Octave below written | Extended range |
| Electric Bass | 1 | Octave below written | 4-string |
| Electric Bass (5-string) | 1 | Octave below written | Extended lower range |
| Electric Bass (6-string) | 1 | Octave below written | Extended upper and lower range |
| Banjo | 1 | — | 5-string; bluegrass and folk |
| Mandolin | 1 | — | |
| Ukulele | 1 | — | |

---

## Voices

### Choirs

Each choir below is a single instrument entry comprising multiple staves — a choir is a group
of singers on a unified set of staves, exactly as a string section is a group of players on a
single stave.

| Instrument | Staves | Notes |
|---|---|---|
| SATB Choir | 4 | Standard mixed chorus |
| SATB Choir (Great Stave) | 2 | SA on treble stave, TB on bass stave |
| SAB Choir | 3 | Three-part mixed chorus |
| SSAATTBB Choir | 8 | Eight-part single chorus (2S, 2A, 2T, 2B) |
| SA Choir | 2 | Women's or children's two-part |
| SSA Choir | 3 | Three-part women's or children's chorus |
| SSAA Choir | 4 | Two soprano + two alto parts |
| TB Choir | 2 | Men's two-part |
| TTBB Choir | 4 | Two tenor + two bass parts |
| Boys' Choir | 2 | Soprano and alto staves; *Knabenchor* (German); *Maîtrise* (French); *Coro di voci bianche* (Italian) |

### Solo Voices

| Voice | Clef(s) | Notes |
|---|---|---|
| Soprano | treble | |
| Mezzo-Soprano | treble | |
| Contralto | treble | |
| Counter-tenor | treble | |
| Tenor | treble 8vb | Octave-displaced clef encodes the 1-octave shift |
| Baritone | bass | |
| Bass-Baritone | bass | |
| Bass | bass | |
| Basso profondo | bass | Lowest bass voice |
| Voice | treble | No gender or age specification |
| Narrator | — | Sprechstimme; Schoenberg, Walton, melodrama tradition |

---

## Strings

String instruments appear in **section** and **solo** variants. Violins ship in three section
variants — **Violins** (unified), **Violin I**, and **Violin II**. Section instruments
additionally appear in divisi configurations for two, three, four, and six parts.

### Sections and Solos

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Violins | treble | — | Section (unified) |
| Violin I | treble | — | Section |
| Violin II | treble | — | Section |
| Violin | treble | — | Solo |
| Violas | alto; treble | — | Section; alto clef default |
| Viola | alto; treble | — | Solo; alto clef default |
| Violoncellos | bass; tenor; treble | — | Section |
| Violoncello | bass; tenor; treble | — | Solo |
| Double Basses | bass; tenor; treble | Octave below written | Section |
| Double Bass | bass; tenor; treble | Octave below written | Solo |

### Divisi

Divisi configurations are available for section instruments. Violins, Violin I, and Violin II
each ship with their own divisi variants.

| Instrument | Staves |
|---|---|
| Violins div. 2 | 2 |
| Violins div. 3 | 3 |
| Violins div. 4 | 4 |
| Violins div. 6 | 6 |
| Violin I div. 2 | 2 |
| Violin I div. 3 | 3 |
| Violin I div. 4 | 4 |
| Violin I div. 6 | 6 |
| Violin II div. 2 | 2 |
| Violin II div. 3 | 3 |
| Violin II div. 4 | 4 |
| Violin II div. 6 | 6 |
| Violas div. 2 | 2 |
| Violas div. 3 | 3 |
| Violas div. 4 | 4 |
| Violas div. 6 | 6 |
| Violoncellos div. 2 | 2 |
| Violoncellos div. 3 | 3 |
| Violoncellos div. 4 | 4 |
| Violoncellos div. 6 | 6 |
| Double Basses div. 2 | 2 |
| Double Basses div. 3 | 3 |
| Double Basses div. 4 | 4 |
| Double Basses div. 6 | 6 |

---

## Early Instruments

Early instruments are grouped here for convenience but belong to their standard families —
viols are strings, sackbuts are brass, traverso and chalumeau are woodwinds, clavichord and
lautenwerk are keyboards, lute and theorbo are plucked instruments.

### Recorders

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Garklein Recorder in C | treble 15ma | — | Sopranissimo; octave-displaced clef encodes the 2-octave shift |
| Sopranino Recorder in F | treble 8va | — | Octave-displaced clef encodes the 1-octave shift |
| Soprano Recorder in C | treble 8va | — | Descant; octave-displaced clef encodes the 1-octave shift |
| Alto Recorder in F | treble | — | Treble |
| Tenor Recorder in C | treble | — | |
| Bass Recorder in F | bass | — | |
| Contrabass Recorder in C | bass | — | |

### Baroque Woodwinds

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Traverso | treble | — | One-keyed Baroque transverse flute in D; D4–A6 |
| Oboe da caccia in F | treble | Perfect fifth below written | Curved-body Baroque oboe; distinct from English horn |
| Soprano Chalumeau in C | treble | — | Denner family; F3–C5 |
| Alto Chalumeau in F | treble | Perfect fifth below written | Denner family; B♭2–F4 sounding |
| Tenor Chalumeau in C | treble | Octave below written | Denner family; F2–C4 sounding |
| Bass Chalumeau in F | treble | Octave + perfect fifth below written | Denner family; B♭1–F3 sounding |

### Renaissance and Early Baroque Winds

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Cornettino | treble | Perfect fourth above written | Sopranino of the cornett family; C4–D6 sounding |
| Treble Cornett | treble | — | Standard Zink (Cornetto); A3–A5 |
| Mute Cornett | treble | — | Cornetto muto; integral mouthpiece; A3–A5 |
| Tenor Cornett (Lizard) | treble | — | S-curved body; C3–C5 |
| Serpent | bass | — | Bass of the cornett family; Bb1–Bb4 |
| Soprano Crumhorn | treble | — | Capped double reed; C5–D6 |
| Alto Crumhorn | treble | — | Most commonly played size; G4–A5 |
| Tenor Crumhorn | treble | — | C4–D5 |
| Bass Crumhorn | bass | — | F3–G4 |
| Soprano Shawm | treble | — | Loud double reed; C4–D6 |
| Alto Shawm | treble | — | G3–A5 |
| Tenor Shawm | treble | — | C3–D5 |
| Bass Shawm | bass | — | Bombard/Bombardone; F2–G4 |
| Sordun | bass | — | Capped double reed; quieter than crumhorn; cylindrical bore; F2–F4 |
| Soprano Dulcian | treble | — | Exilent; C4–D6 |
| Alto Dulcian | treble | — | G3–A5 |
| Tenor Dulcian | bass | — | C3–D5 |
| Bass Dulcian | bass | — | Chorist; Renaissance bassoon; C2–G4 |
| Duduk | treble | — | Armenian double reed; cylindrical bore; A3–D5 |
| Alto Sackbut | alto | — | Renaissance/Baroque trombone; A2–E5 |
| Tenor Sackbut | bass | — | E2–C5 |
| Bass Sackbut | bass | — | Bb1–G4 |
| Contrabass Sackbut | bass | — | E1–C4 |

### Baroque Strings

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Violino piccolo | treble | Minor third above written | Small violin tuned a minor third above standard; Bb3–G7 sounding |
| Viola d'amore | treble | — | Six or seven strings + sympathetic strings; A3–E6 |
| Violoncello piccolo | bass | — | Five-string cello; C2–E6 |
| Treble Viol | treble | — | Dessus de viole; D4–G6 |
| Tenor Viol | alto | — | Taille de viole; A2–A4 |
| Bass Viol | bass | — | Viola da gamba; D2–D5 |
| Hurdy-gurdy | treble | — | Cranked wheel; Vivaldi, Schubert; medieval and folk revival; G3–G5 |
| Violone | bass | Octave below written | Baroque string bass; D1–D4 sounding |

### Baroque Brass

| Instrument | Clef(s) | Transposition | Notes |
|---|---|---|---|
| Corno da caccia in C | treble | — | Natural hunting horn; C4–C6 sounding |
| Corno da caccia in D | treble | Major second above written | D4–D6 sounding |
| Corno da caccia in F | treble | Perfect fourth above written | F4–F6 sounding |
| Corno da caccia in G | treble | Perfect fifth above written | G4–G6 sounding |
| Tromba da tirarsi | treble | Major second above written | Baroque slide trumpet; A3–A5 sounding |

### Baroque Keyboards and Plucked

| Instrument | Staves | Transposition | Notes |
|---|---|---|---|
| Clavichord | 2 | — | C2–E6 sounding |
| Lute | 1 | Octave below written | 11-course Baroque lute; A1–F5 sounding |
| Theorbo | 1 | — | Long-neck continuo lute (chitarrone); A0–A4 sounding |
| Lautenwerk | 2 | — | Harpsichord with gut strings; F1–F6 sounding |

---

## References

- [Dolmetsch Online — Sounding Ranges and Clefs](https://www.dolmetsch.com/musictheory26.htm) — systematic table of professional and amateur ranges, transposition intervals, and standard clefs for every orchestral instrument
- [Orchestral Library — Range Tables](https://www.orchestralibrary.com/reftables/rang.html) — orchestral instrument ranges with written and sounding pitch
- [ADR-0045: Instrument Library](../ADRs/0045-Instrument-Library.md) — architectural decisions behind the Instrument Library: record format, persistence, versioning, and collaborative editing
