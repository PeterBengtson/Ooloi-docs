# ADR-0051: Filesystem Operations — Real and Virtual

## Status

Under implementation

## Table of Contents

- [Context](#context)
- [Decision](#decision)
- [Detailed Design](#detailed-design)
  - [1. The Boundary: No Path Crosses It](#1-the-boundary-no-path-crosses-it)
  - [2. Opaque Tokens](#2-opaque-tokens)
  - [3. The Operations](#3-the-operations)
  - [4. Real and Virtual: One Contract](#4-real-and-virtual-one-contract)
  - [5. Security Invariants](#5-security-invariants)
  - [6. Token Lifetime and the Connection Registry](#6-token-lifetime-and-the-connection-registry)
  - [7. Transport Transparency and Errors](#7-transport-transparency-and-errors)
  - [8. The Seams](#8-the-seams)
  - [9. Authorisation Classes and How the Owner Assigns Them](#9-authorisation-classes-and-how-the-owner-assigns-them)
- [Rationale](#rationale)
- [Consequences](#consequences)
  - [Positive](#positive)
  - [Negative / Costs](#negative--costs)
  - [Neutral](#neutral)
- [Related Decisions](#related-decisions)
- [Implementation Notes](#implementation-notes)
- [Future Considerations](#future-considerations)

## Context

Ooloi's frontend never browses a backend's storage directly. Under the single-authority model ([ADR-0040](0040-Single-Authority-State-Model.md)) pieces exist only on a backend and change only through accepted operations; under frontend/backend separation ([ADR-0001](0001-Frontend-Backend-Separation.md)) that backend may be in the same process or on another machine entirely. A frontend that read directories, resolved paths, or opened files directly would assume a local filesystem that may not exist — and, when connected to a remote backend, would expose that machine's storage layout across the wire.

Yet the application must let users find, open, and save pieces, and must let other subsystems rely on the same operations: administering a backend's storage, and the collaboration access model that shows each user a different catalogue — regardless of whether that backend is in-process or remote, since the backend is the same either way. (Import, Upload, and Export are related but distinct — they stream a file's content between client and backend rather than browsing storage; see §1.) Today there is no architectural home for *how* those operations work. The piece persistence layer ([ADR-0012](0012-Persisting-Pieces.md), [ADR-0007](0007-Nippy.md)) reads and writes pieces at explicit paths; it knows nothing of navigation, of remote backends, or of who may see what. The custom piece picker, and the File-menu operations New, Open, Save, and Save As, all need a single consistent contract beneath them — and that contract must hold identically whether the storage behind it is a local filesystem, a virtual hierarchy a host presents to a guest, or, later, object storage or a database.

This ADR defines that contract: the operations, the identifiers they exchange, the security boundary they enforce, and the seams at which identity, access, serialisation, and transport plug in. It is deliberately not a "picker" decision — the picker is one consumer among several.

Foundations this builds on:

- **[ADR-0040](0040-Single-Authority-State-Model.md)** — the frontend observes and operates on backend state and reads no resource directly.
- **[ADR-0001](0001-Frontend-Backend-Separation.md)** — two deployment shapes: a combined application (in-process backend, able to host or join over the network) and a standalone backend server. Frontend-only deployment is obsolete; a backend is always present.
- **[ADR-0018](0018-API-gRPC-Interface-and-Events.md)** — the universal `ExecuteMethod` endpoint carries every API call; new server operations need no `.proto` change.
- **[ADR-0046](0046-Reference-Passing-In-Process-Transport.md)** — in-process calls pass Clojure values by reference, network calls serialise, and the handler is identical across both.
- **[ADR-0012](0012-Persisting-Pieces.md) / [ADR-0007](0007-Nippy.md)** — a piece's identity (an embedded string UUID) and its serialised byte format.
- **[ADR-0036](0036-Collaborative-Sessions-and-Hybrid-Transport.md) / [ADR-0021](0021-Authentication.md)** — who a caller is, and which pieces they may reach.

## Decision

We define a **backend filesystem-operations contract** addressed entirely through **opaque tokens**, identical across real and virtual storage:

1. **No path crosses the boundary.** The frontend never sends or receives an operating-system path. Directories are named by opaque tokens the backend mints; files are opened by opaque tokens; a file is written by naming a destination directory token and a leaf filename (§1–2).
2. **A small operation set:** `list-filesystem-roots`, `list-filesystem-directory`, `open-piece`, `save-piece`, `clone-piece`, `delete-piece`, `piece-location`, and — defined but deferred (see Future Considerations) — `move-piece` (§3).
3. **One contract, real or virtual.** The same operations and tokens serve a local filesystem, a virtual hierarchy, and future object or database backends; only the backend's token resolution differs (§4).
4. **Security is structural.** Opaque tokens make path disclosure and path traversal impossible by construction; filename inputs are validated to leaf names; the backend's chosen roots are the navigable ceiling (§5).
5. **Tokens are session-scoped backend state**, held on the calling client's connection-registry entry and discarded when that client disconnects (§6).
6. **The contract is transport-blind and reports failure as data** (§7).
7. **Identity, access, serialisation, and transport are seams, not contents.** This ADR owns the operation contract; it delegates piece identity to ADR-0012, authorisation to ADR-0036/0021, byte format to ADR-0007, and transport to ADR-0046 (§8).

## Detailed Design

### 1. The Boundary: No Path Crosses It

The frontend's relationship to storage is interrogative, never direct: it asks the backend *"what is here?"* and renders the answer. It does not enumerate directories, resolve paths, or read bytes itself. This is the single-authority principle (ADR-0040) applied to the filesystem, and it is what makes a remote backend indistinguishable from a local one: the same question is asked of both, and only the answer's content — and its boundaries — differ.

The boundary is the gRPC call, in-process or networked alike. A value that crosses it is exposed: it can be read from client memory, logs, or the wire. Therefore **no operating-system path is ever placed in any value that crosses the boundary** — not as an argument, not in a result, not encoded inside a token. This holds in-process as strictly as over the network, because the in-process backend is the same code that, the moment a network server is enabled, begins answering remote callers. A contract that admitted paths in-process would leak them the instant the application hosted a session.

One clarification, because the rule is about the *backend's* storage, not every filesystem everywhere. **Reading or writing a file on the client's *own* machine — Import and Upload inbound, Export outbound — is a separate path, and not part of this contract.** Import and Upload read a local file and stream its *content* to the backend, which creates the piece; Export is the mirror — the backend produces the content, streams it to the frontend, and the frontend saves it to a local file with full local-filesystem access. A native file dialog is appropriate at these ends: it is the *client's* filesystem, not a backend's. No path crosses the boundary in any of them; bytes do. All are ordinary frontend↔backend streaming — the same transport-blind pattern as events and playback (ADR-0046) — and the backend at the other end is identical whether in-process or remote, so none of it is remote-only or tied to any deployment. What this contract forbids is the frontend *browsing or reading a backend's storage*; it never forbids the client reading or writing its own file.

### 2. Opaque Tokens

Two kinds of identifier travel across the boundary, both opaque to the frontend:

- A **dir-token** denotes a directory (a container). It is the argument to `list-filesystem-directory` (navigate into it) and the destination for `save-piece` (write into it).
- A **file-token** denotes an existing file. It is the argument to `open-piece`, `delete-piece`, and `move-piece`.

A token is a string the backend mints and the frontend round-trips without interpretation. Its only verbs, from the frontend's side, are *send it back*. The frontend never constructs a token, never parses one, never infers structure from one. The backend holds the mapping from token to real location; the token itself carries no path information of any kind.

Filenames are different from tokens, and the asymmetry is deliberate: a leaf filename (`symphony.ool` or `symphony.ooloi`) is safe to display and safe for a user to type, and `save-piece` accepts one directly. You **reference an existing thing by its token** (it was listed, so a token exists for it); you **create a new thing by naming it** within a directory token (it does not yet exist, so there is no token to round-trip). A file's identity to the user is its name; its identity to the contract is its token.

### 3. The Operations

| Operation | Input | Returns | Authorisation | Notes |
|---|---|---|---|---|
| `list-filesystem-roots` | — | `[{:name :token}]` | read | Backend-curated entry points; the navigable ceiling |
| `list-filesystem-directory` | dir-token | `[{:name :type :modified? :token}]` | read | Lazy, per-directory; result is disposable cache |
| `open-piece` | file-token | piece-id, or a typed open-failure (§7) | read | Resolve → load → deserialise, register, collision-check per ADR-0012 |
| `open-by-uuid` | piece UUID | piece-id, or a typed open-failure (§7) | read | The identity inverse of `open-piece`: resolve the UUID to a location through the persistent catalogue → `open-piece`'s load tail → verify the embedded UUID matches. For persistent references (session restore) that hold a UUID, not a token |
| `piece-location` | piece-id | `{:dir-token :file-token}`, or `nil` | read | The piece's recorded location as opaque tokens — `nil` when it was never saved. No path crosses the boundary (§1); tokens are minted-once-and-reused (§6). The Save action branches on it |
| `save-piece` | piece-id, dir-token, filename | a handle delivering an ack or a typed save-failure (§7) | save | Validate filename (leaf-only) → enforce a known extension (append `.ooloi` unless already `.ool`/`.ooloi`) → resolve → write (Nippy, ADR-0007); record location. A plain `save-piece` (piece-id alone) re-writes to the recorded location |
| `clone-piece` | piece-id, dir-token, filename | a handle delivering an ack or a typed save-failure (§7) | save | Save As: clone the piece (regenerate structural ids only, share all content by reference), then write the clone value (Nippy); the clone is not registered |
| `delete-piece` | file-token | ack, or a typed delete-failure (§7) | delete | Internal; no File-menu item initially |
| `move-piece` | file-token, dest-dir-token | ack | administrative | See [Future Considerations](#future-considerations); defined, deferred |

**A note on operation names.** Only the two listing operations carry `filesystem` in their names, because navigating storage structure is their purpose — they are the one place this contract makes the filesystem visible. The operations that act on a piece (`open-piece`, `save-piece`, `clone-piece`, `delete-piece`, `piece-location`, `move-piece`) name the piece, not the filesystem: under [ADR-0012](0012-Persisting-Pieces.md) a piece is not a file, the filesystem is the abstracted backing, and naming it on every operation would foreground exactly what the architecture abstracts away.

`list-filesystem-roots` bootstraps navigation. `list-filesystem-directory` needs a dir-token to act on, and `list-filesystem-roots` is the only source of the first one; without it the frontend would have nothing to navigate from. Each entry's `:type` (`:directory`, `:piece`, `:other`) tells the frontend which operation applies, and the backend re-checks the resolved target's type on use (`open-piece` rejects a dir-token, and so on). Listings carry **no UUID**: a piece's UUID lives inside its file, on the same serialised path as everything else (ADR-0012), so it is unknowable without deserialising — and listing a directory must not deserialise every piece in it.

**Links resolve to their target.** A listing entry that *points to* a directory — a POSIX symbolic link, or a macOS Finder alias — is a directory to the user and is classified `:directory`, navigable like any other. The backend follows the whole chain to the final on-disk target (symlink→symlink, alias→alias, and mixed symlink↔alias hops) and addresses the entry's token at that target, so navigating the link descends into the real directory; the same applies when the target is a file. Symlinks resolve through the JVM (`getCanonicalFile`); macOS aliases are opaque bookmark files that `.isDirectory` cannot see through, so a small confined native step (CoreFoundation via JNA, macOS-only) resolves them. This is *filesystem-browsing correctness* — following a link to what it denotes — and is distinct from the deferred **favourites/bookmarks** (Future Considerations): those are persistent, user-curated *application* references to a location, not entries the filesystem itself presents.

That macOS-alias step is a **legitimate backend native dependency**: the backend project declares `net.java.dev.jna/jna`, the JNA jar is cross-platform, and the CoreFoundation access is lazily loaded behind a `macos?` guard, so the namespace loads on every platform. It does **not** contradict ADR-0044's "no native dependencies in application code" — that stance is **MIDI-specific** (the CoreMidi4J SPI provider keeps native MIDI code out of application logic), not a blanket rule that the backend must be native-free. Native code is admitted where it is the right tool and confined behind a boundary — here, a small platform-guarded resolver.

**`open-piece` is one-directional: token in, piece-id out.** Because the UUID is inside the file, you cannot open *by* UUID **from a cold browse** — the UUID does not exist as a known value until the file has been read. The backend resolves the file-token to a location, loads and deserialises the piece, registers it under its embedded UUID (detecting collisions per ADR-0012), and returns the piece-id. On this path the UUID is a *product* of opening, not an input to it.

**`open-by-uuid` is the inverse, for a UUID already known.** A persistent reference holds a piece's UUID, not a token — tokens do not survive a session (§6). `open-by-uuid` takes that UUID, resolves it to a location through the persistent catalogue (backend-internal: the location never crosses the boundary, §1), then runs `open-piece`'s **identical** load tail — load → deserialise → register under the embedded UUID — and verifies the loaded piece's embedded UUID equals the one requested, since the file at that location may since have become a different piece. The only difference from `open-piece` is the head: an identity-keyed catalogue lookup in place of token resolution. Its consumer is session restore — re-opening the pieces that were open at last quit; further consumers are possible but unbuilt. It returns a piece-id or a typed open-failure (§7) — an unresolvable UUID, a stale location, or a UUID mismatch — surfaced through the same single unbypassable entry point as `open-piece`'s.

**`save-piece` writes a piece to a named destination.** The destination is always a dir-token the user navigated to plus a leaf filename — never a path, never a UUID (a UUID is identity, not a location). `save-piece` writes the piece's bytes at the resolved location and records that location on the piece's provenance, so a subsequent plain `save-piece` (piece-id alone) re-writes there with no picker. The two File-menu variants are **different operations**:

- **Save** (`save-piece`) writes the current piece to its recorded location, keeping its UUID — or, if it has none recorded, prompts through the picker in save mode.
- **Save As** (`clone-piece`) is *export a copy*: the backend clones the piece — regenerating **only** the structural identifiers (the piece's string UUID *and* every Musician/Instrument/Staff/Layout `:id`, so the copy shares no identity with the original) and **sharing everything else with the original by reference** (all musical content, the change-sets, names, and definitional fields; the model is immutable, so a later edit copies-on-write) — and writes the clone's bytes to the chosen destination. The clone is **not registered** and the current in-memory piece is untouched; to work on the copy you open it. Because the structural ids are regenerated, the clone also **remaps** each layout's `:musician-uuids` to the new musician ids, and the staves its `:brackets` names to the new staves' ([ADR-0012](0012-Persisting-Pieces.md), [ADR-0053](0053-Piece-Window-and-Piece-Preferences.md)), so the copy's layouts reference its own musicians rather than the original's.

**New (`new-piece`) is not a filesystem operation.** It mints an in-memory piece with a fresh UUID (ADR-0012); the piece touches storage only at its first Save (`save-piece`).

**`piece-location` answers "where is this piece stored?" — as tokens, never a path.** For a piece with a recorded location it returns a `dir-token` and a `file-token` minted for the calling client (§6, reusing an existing token where one already maps to that location); for a piece that has never been saved — a New'd piece — it returns `nil`. The frontend learns the location only as opaque tokens (§1); *has a location* is simply `(some? …)`. This is the query the Save action consults to choose its path: no recorded location → prompt through the picker in save mode; a location recorded → write directly with a plain `save-piece`, no picker. The recorded location lives on the piece's provenance in the piece manager (the authoritative record), so the query is transport-blind and correct whether the piece is local or on a collaboration host — the frontend never reaches into backend state to read a path, which would break both the boundary (§1) and frontend/backend separation (ADR-0001).

**File extensions: `.ooloi` and `.ool`.** Ooloi recognises two piece-file suffixes, treated identically. On the read side, `list-filesystem-directory` types a file ending in either as `:piece` (everything else is `:other`); `open-piece` itself does not gate on the suffix — it validates the bytes (§7), and the picker may hand it any file the user selected. On the write side, `save-piece` **enforces** a known suffix: it appends `.ooloi` to the destination leaf unless the leaf already ends in `.ool` or `.ooloi`, so the written file — and the location recorded on the piece's provenance, hence the projected `:filename` and the window title ([ADR-0052](0052-Change-Detection-and-Event-Generation.md) §3a) — always carries one. The frontend does not enforce this; the write boundary does. `.ooloi` is the default the enforcement adds; `.ool` is the accepted shorter alternative, never generated.

### 4. Real and Virtual: One Contract

The operations above do not change with the storage behind them. Only the backend's resolution of a token changes:

```mermaid
graph TD
    T["opaque token (no path data)"] --> R["backend resolver"]
    R -->|local filesystem| FS["filesystem path"]
    R -->|virtual hierarchy| V["host-curated node"]
    R -->|object storage| S3["object key"]
    R -->|database| DB["row / blob"]
    FS --> IO["persistence writer / reader"]
    V --> IO
    S3 --> IO
    DB --> IO
```

On a local backend the resolver maps a token to a real path, and the abstraction is thin enough that browsing looks like browsing your own disk. On a remote backend the resolver maps a token to whatever virtual hierarchy the host chooses to present — not its directory tree, but the slice it offers the caller. Object storage and a database are the same shape again: a different resolver, the same tokens and operations. The frontend cannot tell which is behind a token, and does not need to.

This is why building the contract opaque from the start, in-process included, is not premature generality: it is what lets a new storage backend be a backend-only change, with no frontend branch and no protocol change. The persistence layer already abstracts its sinks and sources (file, in-memory buffer, network socket) behind a writer/reader pair; resolution simply produces the appropriate one.

**The structure itself.** What `list-filesystem-roots` and `list-filesystem-directory` expose is a *virtual structure* — virtual directories mapped to real storage. Every backend has one, because the combined application's in-process backend and a dedicated server run the *same* backend components (ADR-0001); the only difference is whether a frontend is attached. So a combined app that hosts a session presents this structure to the clients that connect, and what they meet is exactly that: virtual directories containing real files. This is not a server-product feature added later — it is a property of the backend, present from the start.

Locally it can be a thin pass-through: the user browsing their own machine sees the operating system's own hierarchy — the Finder-style sidebar — and defines nothing. A *curated* structure matters when the backend hosts: the host shapes what guests see, decoupled from the real layout on disk.

**Virtual directories carry stable identities, distinct from session tokens.** A token is ephemeral (§6); a virtual directory's identity is durable. That distinction is what makes "open where I last saved", favourites, and bookmarks possible at all — you cannot remember a token, but you can remember a stable directory identity and have the backend resolve it to a fresh listing on demand.

**Structure and access are orthogonal, and compose.** The structure is server-wide and administrator-defined; access (ADR-0036) is per-user. A given caller's `list-filesystem-roots` / `list-filesystem-directory` is the structure *filtered by* that caller's grants — the same backend yielding different worlds to different people. In-process single-user has neither a curated structure nor a filter: just the OS pass-through, everything permitted. Defining and administering the structure is the host or administrator's responsibility, its mechanics deferred (see [Future Considerations](#future-considerations)).

### 5. Security Invariants

Three properties follow structurally from the token model:

- **No disclosure.** A token carries no path, so a leaked token reveals nothing about the server's storage layout — no home-directory usernames, no neighbouring users' locations, no tree above the caller's view.
- **No traversal.** A caller can submit only tokens the backend minted, each already bound to a vetted location; there is no path to manipulate into `../../`. The one place client-supplied text reaches the filesystem is the `save-piece` filename, which is therefore **validated to a leaf name** — separators, `..`, and absolute markers rejected.
- **Sandbox by roots.** The caller holds only tokens the backend handed out — roots from `list-filesystem-roots`, children from `list-filesystem-directory`. There is no token for the parent of a root, so the backend's chosen roots are the navigable ceiling. The sandbox is the absence of an upward token, not a check that can be forgotten.

### 6. Token Lifetime and the Connection Registry

Navigation tokens are per-client backend state. They are minted as the backend lists a directory and held on that client's entry in the shared connection registry (ADR-0036 / ADR-0024) under a `:nav-tokens` key, beside the existing `:piece-subscriptions`. The calling client is identified by the client-id the authentication interceptor places in the gRPC context (ADR-0021); an operation reads that id, consults that client's tokens, and resolves only tokens it minted for that client. One client therefore cannot resolve another's tokens, and a guessed or forged token simply misses. A token is minted **once per (client, location) and reused**: re-listing a directory — or re-calling `list-filesystem-roots` — returns the *same* token for each entry rather than minting afresh, which is what keeps the per-session count bounded (the diagram's *reused within the session*). A miss is never silent: under the uniform error contract (no silent nils — [POLYMORPHIC_API_GUIDE §Error Surfacing](../guides/POLYMORPHIC_API_GUIDE.md)), an unresolvable token throws and surfaces at `SRV/*` as **`No such filesystem token`**, and a token that resolves to the wrong type throws likewise — **`Filesystem token is not a directory`** from `list-filesystem-directory`, while `open-piece` makes the equivalent token-miss and not-a-file checks but reports them — and every other known open failure — as **typed data** rather than throwing (§7).

```mermaid
stateDiagram-v2
    [*] --> Minted: backend lists a directory
    Minted --> Resolved: client returns the token
    Resolved --> Resolved: reused within the session
    Resolved --> Discarded: client disconnects
    Minted --> Discarded: client disconnects
    Discarded --> [*]
```

Token lifetime is the connection's lifetime: when the client disconnects, gracefully or by the cancel-handler backstop, its registry entry is removed and its tokens vanish with it — the same cleanup path that already discards its subscriptions and event queue. No separate store and no eviction policy are introduced; a browsing session mints a bounded number of tokens and they are reclaimed with the connection. A token therefore does not survive reconnection. Persistent references — to a piece, or to a location for favourites and "last saved" — are the business of stable identities (the piece's UUID, a virtual directory's stable id) resolved through the catalogue (§[Future Considerations](#future-considerations)), never of tokens. The frontend keeps no token cache: navigation is always a live query — cheap, because in-process calls are reference-passed (ADR-0046) and listings are small and fetched lazily per directory.

### 7. Transport Transparency and Errors

The operations are ordinary API calls over the universal `ExecuteMethod` endpoint (ADR-0018), so they require no `.proto` change. Under ADR-0046 the in-process transport passes the call's Clojure values by reference and the network transport serialises them, but the handler is identical in both cases; tokens and filenames are plain strings that cross either way unchanged. The contract is thus transport-blind: the opacity discipline is a property of the handler, not of whether bytes were produced.

Failures travel as data on both transports. The server catches the operation's `Throwable`, records statistics, and returns `{:success false :error "<message>" :result nil}`; it does not rethrow, so the message is never truncated into a gRPC status. The client-side `SRV/*` wrapper inspects `:success` and throws `ex-info` carrying the server's exact message. A not-found, a denial, and a rejected traversal are each reported this way, each carrying its own error code — they are detected on different paths and are not conflated. Whether an unauthorised caller is *shown* a uniform message, so it cannot learn which pieces exist, is a presentation decision for the access model (ADR-0036), not a property of this contract.

This thrown-exception path is the **backstop for the genuinely unexpected** — the failure nobody foresaw. On the combined desktop application such a thrown failure is caught off the JavaFX thread by the general error net and surfaced as a generic internal-error notification (the standalone backend has no UI and simply logs it — ADR-0036 §Notification Model). A *known* failure of a specific operation must not travel this path; it is caught at source and returned as typed data, below.

#### Known open failures: typed data, not exceptions

`open-piece` is the operation that makes the distinction explicit, because a user points it at arbitrary bytes: a file that is not a piece, a truncated or corrupt one, a file that vanished between listing and open, one the caller may not read, one too large for the heap, one a later Ooloi wrote in a format this one cannot read, or one whose embedded UUID collides with a piece already open. None of these is a defect in Ooloi — each is an expected outcome of opening a file, and each deserves its own message. So `open-piece` catches them at source and returns them as **typed data**: a successful API result of the form `{:open-failure <type>}`, never a thrown exception. The frontend discriminates by shape — a bare piece-id string is success, a map is a failure — and translates the `:open-failure` type through `tr` into a specific notification. Only the unforeseen escapes to the thrown-exception backstop above.

The taxonomy is **decoupled from the picker**: `open-piece` validates the bytes itself and assumes nothing about how the file-token was chosen. The picker may hand it any file the user selected — not only a `.ooloi` — so a legitimately-selected non-piece file is a normal path here, not an edge case.

| `:open-failure` type | Condition |
|---|---|
| `:invalid-file-selection` | the token does not resolve, or resolves to a directory rather than a file |
| `:file-missing` | the file existed at listing time but is gone when opened |
| `:file-access-denied` | the file cannot be read — a permission or I/O denial |
| `:invalid-piece-file` | the bytes are not a readable piece — not Ooloi's serialised format, or a damaged/truncated one (the deserialiser cannot tell these apart; ADR-0007) |
| `:not-an-ooloi-piece` | the bytes deserialise cleanly to a value that is not a Piece |
| `:unsupported-piece-format` | the file's `:format` is newer than this reader's, so a later Ooloi wrote it ([ADR-0007](0007-Nippy.md) §The File Format). Refused before anything is built or thawed, so no piece is registered |
| `:insufficient-memory` | deserialising exhausts the available heap — a very large piece, or a decompression bomb; the heap limit is JVM-configurable |
| `:piece-uuid-collision` | the piece's embedded UUID is already managed under a *different* file provenance — a variant collision (ADR-0012), detected on open |
| `:piece-uuid-mismatch` | (`open-by-uuid` only) the file at the catalogue's recorded location holds a *different* piece — its embedded UUID is not the one requested (the file changed since it was catalogued). Checked before registering, so the mismatched piece is never registered |
| `:piece-not-in-catalogue` | (`open-by-uuid` only) the requested UUID has no entry in the persistent catalogue — its location is unknown, so it cannot be opened |
| `:piece-not-found` | (`open-by-uuid` only) the catalogue has an entry for the UUID, but the file at that recorded location is gone (moved or deleted outside Ooloi) — a stale locator; the piece cannot be found at its known location |
| `:open-failed` | any other, unforeseen failure of the open operation — the catch-all, so no known-path failure reaches the backstop |

**A piece whose fonts the backend does not have is refused in the same way**, for `open-piece` and `open-by-uuid` alike: a piece records the exact version of every font it draws on, and these are checked before it is registered ([ADR-0047](0047-Font-Management.md#piece-font-manifest-and-version-matching)). This failure carries, beside its type, each font that is missing or differs, so that the notification can name them.

**Every typed failure must reach the user as a visible error notification.** Returning `{:open-failure <type>}` is only half the contract: the caller translates the type through `tr` and raises an error notification — the persistent, user-dismissed tier ([ADR-0043](0043-Frontend-Settings.md) §Error Display) — so the user sees *"This isn't a valid Ooloi piece"* rather than silence or a generic internal error. Notification is a frontend capability gated on UI-Manager presence ([ADR-0036](0036-Collaborative-Sessions-and-Hybrid-Transport.md) §Notification Model): a standalone backend that calls `open-piece` receives the typed data and shows nothing. **The surfacing is a single, unbypassable entry point.** A file-token becomes an open piece only through one frontend function: it calls `open-piece` off the JavaFX thread, and on a `{:open-failure <type>}` result it raises the persistent error notification — translating the type through a single pure mapping (`:open-failure` type → `tr` key) — while on a piece-id it invokes a success continuation that opens the piece window. Every caller goes through it — File > Open today, single-user session restore, recent-files, and upload later — so no caller can reach `open-piece` and skip the surfacing, and the type→message mapping and the notification live in exactly one auditable place. This is the same make-the-boundary-unbypassable discipline as the JAT-thread guards and the pool error net: the architecture prevents the mistake rather than asking each caller to remember.

The catch spans both `Exception` and `OutOfMemoryError` (the latter is an `Error`, which a plain `Exception` catch would miss); every other `Error` still flows to the backstop. The file format carries a version stamp ([ADR-0007](0007-Nippy.md) §The File Format), so a file written by a later Ooloi is named as such, `:unsupported-piece-format`, rather than reported as a damaged one.

#### Known save failures: typed data, not exceptions

The write side follows the same discipline, for the same reason: a known failure of a save is an expected outcome, not a defect, and must reach the user as its own specific message rather than the generic internal-error backstop. So `save-piece` and `clone-piece` return success as an **ack** (`true`) and every known failure as **typed data** — `{:save-failure <type>}` — never a thrown exception. The frontend discriminates by shape exactly as it does for opens (a map is a failure), and translates the `:save-failure` type through `tr` into a specific notification. An exception on this path means a *program error*, and only that escapes to the thrown-exception backstop.

The taxonomy is narrower than `open-piece`'s, and deliberately so: the only client-supplied free text that reaches a save is the **filename** — the destination is a token the user navigated to, not text they typed — so the failures centre on that one input and on the write itself, not on interpreting arbitrary bytes.

| `:save-failure` type | Condition |
|---|---|
| `:invalid-filename` | the filename is not a single leaf name — it contains a path separator, `..`, or an absolute-path marker (§5) |
| `:invalid-destination` | the dir-token does not resolve, or resolves to a file rather than a directory |
| `:file-access-denied` | the write is refused — a permission or I/O denial |
| `:insufficient-space` | the write fails for lack of free space at the destination |
| `:insufficient-memory` | serialising exhausts the available heap — a very large score; the mirror of `open-piece`'s `:insufficient-memory`, since freezing a score can exhaust a heap as thawing one can. An `OutOfMemoryError` is an `Error`, so a plain `Exception` catch misses it and the catch here spans it deliberately |
| `:save-failed` | any other, unforeseen failure of the write — the catch-all, so no known-path failure reaches the backstop |

`:insufficient-space` is **best-effort**: the JVM raises no distinct exception for a full disk — it is an `IOException` whose text varies by operating system and locale — so it is recognised by inspecting the I/O error, and an unrecognised write `IOException` falls through to `:save-failed` rather than being mislabelled. `save-piece` and `clone-piece` share this taxonomy because they share the destination-validation and write path; `clone-piece` adds no new save-failure types, only the clone step before the write.

#### The write is deferred, and its outcome arrives on a handle

A save splits in two. Resolving the piece to a **snapshot** and working out the destination happen on the calling thread, immediately; the **write** is submitted to the save queue and happens later. `save-piece` and `clone-piece` therefore return a **handle** rather than the outcome itself, and a caller derefs it to obtain the ack or the typed failure. The taxonomy above is unchanged — where it is delivered has changed, not what it says.

Three things follow from that, and each is a requirement rather than an observation.

**The snapshot must be immediate**, so the file records the score as it was when the user asked rather than when the disk got round to it. A save queued behind a large one must not silently pick up later edits.

**Destination resolution stays on the calling thread**, and not merely by preference: resolving a dir-token reads the client-id from the gRPC context, and that context does not survive a hop to another thread. Which is also where the two validation failures belong — `:invalid-filename` and `:invalid-destination` are known before any I/O is attempted. They are nevertheless delivered **through the handle**, already resolved, so a caller discriminates one shape rather than two.

**Writes are serialised**, one at a time in submission order, and **parallel saves are not desirable** rather than merely unnecessary. Not for safety — a write is staged to a sibling temporary file and moved over its destination once complete, so it leaves the file complete or unchanged, never partial. For three reasons that all point the same way: nobody waits on a write, so parallelism reduces no latency anyone perceives; two writes to one path would resolve arbitrarily instead of in the order asked; and competing large writes divide disk throughput so both take longer than either alone. Reads are deliberately the opposite — parallel, and bounded by the shared pool — because a read has someone waiting and two reads of a file cannot interfere.

Nothing that reports a save may run before the write lands: the recorded location, the dirty flag and `:piece-structure-changed` all follow completion. And the dirty flag additionally clears only if the piece is unchanged since its snapshot — see [ADR-0052](0052-Change-Detection-and-Event-Generation.md) §5, which states why that comparison is `=` and what it costs.

**The surfacing mirrors `open-piece-token!` exactly.** A save reaches the filesystem through **one** frontend entry point — it calls `save-piece` (or `clone-piece`) off the JavaFX thread, and on a `{:save-failure <type>}` result raises the persistent error notification, translating the type through a single pure mapping (`:save-failure` type → `tr` key), while on the ack it invokes a success continuation. Save, Save As, and the Save chosen when closing an unnamed piece all go through it, so no caller can reach a write and skip the surfacing, and the type→message mapping lives in exactly one auditable place — the same make-the-boundary-unbypassable discipline the read side uses.

#### Known delete failures: typed data, not exceptions

`delete-piece` follows the same discipline, for **uniformity** and **robustness**, even though it is internal — no File-menu item, and nothing surfaces its outcome today. It returns `true` (ack) on success and every known failure as `{:delete-failure <type>}` data, so an uncaught exception never reaches the backstop and a future delete consumer inherits a ready taxonomy rather than a special case. The types mirror the read side where they map:

| `:delete-failure` type | Condition |
|---|---|
| `:invalid-file-selection` | the file-token does not resolve, or resolves to a directory rather than a file |
| `:file-missing` | the file existed at listing time but is gone when the delete runs |
| `:file-access-denied` | the delete is refused — a permission or I/O denial |
| `:delete-failed` | any other, unforeseen failure of the delete — the catch-all, so no known-path failure reaches the backstop |

The typed data is defined **ahead of its consumer**: no frontend surfacing maps `:delete-failure` yet (delete has no menu), so the value is returned but not yet translated to a notification. When a delete feature lands, it consumes this taxonomy through the same single-entry-point discipline the read and write sides use.

### 8. The Seams

This ADR owns the operation contract and nothing else. Everything adjacent plugs in at a defined seam:

| Concern | Owner | How it plugs in |
|---|---|---|
| Caller identity | ADR-0021 | client-id from the authenticated gRPC context |
| Authorisation | ADR-0036 | interceptor enforces each operation's class; the access registry filters `list-*` results before they leave the backend; the frontend gates visually |
| Piece identity | ADR-0012 | `open-piece` registers under the embedded UUID with the file's provenance (path + modification time), distinguishing an idempotent reopen (same provenance) from a variant collision (same UUID, different provenance) per ADR-0012; Save As (`clone-piece`) clones the piece — regenerating the structural identifiers only (piece UUID + every sub-entity `:id`), sharing all content by reference — and persists the clone unregistered |
| Byte format | ADR-0007 | `open-piece`/`save-piece` delegate (de)serialisation to the persistence writer/reader |
| Transport | ADR-0046 | reference-passing vs serialisation; identical handler |
| Governed by | ADR-0040 / ADR-0001 | single authority; separation; a backend is always present |

The composition is clearest in the three canonical flows.

**Open:**

```mermaid
sequenceDiagram
    participant F as Frontend (picker)
    participant B as Backend (fs-ops)
    participant P as Persistence (ADR-0007)
    participant M as Piece Manager (ADR-0012)
    F->>B: SRV/list-filesystem-roots
    B-->>F: [{name, dir-token}]
    F->>B: SRV/list-filesystem-directory(dir-token)
    B-->>F: [{name, type, modified, token}]
    Note over F: user selects a piece entry
    F->>B: SRV/open-piece(file-token)
    B->>B: resolve token → location (reject if unknown / wrong type)
    B->>P: load bytes, deserialise
    P-->>B: piece
    B->>M: register under embedded UUID (collision-check)
    M-->>B: piece-id
    B-->>F: piece-id
```

`open-piece` ends at the returned piece-id. A client does not begin receiving that piece's change events as part of opening it: subscription is a separate seam ([ADR-0031](0031-Frontend-Event-Driven-Architecture.md)), performed by the windowing layer through the Event Router when it opens the piece window and unwound when the window closes. The same holds for a freshly minted `new-piece`. This contract neither subscribes nor unsubscribes.

**Open by UUID (session restore):**

```mermaid
sequenceDiagram
    participant F as Frontend (restore)
    participant B as Backend (fs-ops)
    participant C as Piece Catalogue
    participant P as Persistence (ADR-0007)
    participant M as Piece Manager (ADR-0012)
    Note over F: pieces open at last quit — UUIDs only, no tokens
    F->>B: SRV/open-by-uuid(uuid)
    B->>C: catalogue-resolve(uuid)
    C-->>B: locator | nil
    Note over B: nil → typed open-failure (skip-and-notify)
    B->>P: load bytes from locator, deserialise
    P-->>B: piece
    B->>M: register under embedded UUID (collision-check)
    M-->>B: piece-id
    B->>B: verify embedded UUID == requested (else typed failure)
    B-->>F: piece-id | {:open-failure <type>}
```

The `P` and `M` legs are the *same load tail* as Open — only the head differs: a tokenless `catalogue-resolve` in place of token resolution, plus the embedded-UUID verify (the file at that location may since have become a different piece). The frontend passes a UUID, never a token — restore is tokenless (§6) — and the catalogue lookup and the resolved location stay backend-internal; the piece-id or a typed `{:open-failure <type>}` returns through the same single unbypassable surfacing point (§7).

**Save As (export a copy):**

```mermaid
sequenceDiagram
    participant F as Frontend (save mode)
    participant B as Backend (fs-ops)
    participant C as Clone (ADR-0012)
    participant P as Persistence (ADR-0007)
    F->>B: SRV/list-filesystem-roots
    B-->>F: named roots, each a dir-token
    F->>B: SRV/list-filesystem-directory(dir-token)
    B-->>F: entries (navigate inward to the destination dir)
    Note over F: user chooses the destination dir, types a filename
    F->>B: SRV/clone-piece(piece-id, dir-token, filename)
    B->>B: validate filename (leaf-only)
    B->>C: clone — regenerate structural ids only, share all content by reference
    C-->>B: clone value (unregistered)
    B->>B: resolve dir-token → location
    B->>P: write the clone value (Nippy) at location / filename
    P-->>B: ok
    B-->>F: ack
```

The clone regenerates only the structural identifiers — the piece's UUID and every Musician/Instrument/Staff/Layout `:id` — and shares everything else with the original by reference. It is not registered, the original piece is untouched, and there is no "record location" step: the copy is not a managed piece, and to work on it you open it.

### 9. Authorisation Classes and How the Owner Assigns Them

Every operation carries an authorisation class — `read` for `list-filesystem-roots`/`list-filesystem-directory`/`open-piece`, `save` for `save-piece`, `delete` for `delete-piece`, and an administrative class for `move-piece`. These are the same classes ADR-0036 already defines for collaboration (a host holds read, write, save, print, delete, and management; a guest holds a granted subset). This ADR does **not** invent a parallel permission system and does **not** introduce a distinct "create" capability: writing a new file is a `save`, gated like any other.

Assignment is ADR-0036's, not this ADR's. The host or administrator holds every class and grants subsets to others by email; the gRPC interceptor enforces each call before it executes; the frontend mirrors the grants as visual gating only (the backend remains the sole enforcer). The two halves meet at `list-*`: the access registry filters listings so a guest sees only the slice granted to them, while the host sees the full catalogue — the same dialog against the same backend yielding different worlds.

Until the collaboration access model is built, the backend runs free-for-all: every class is permitted, and the local user implicitly holds all of them. The contract is built permission-agnostic from the start, exactly so that access-filtering of listings and per-operation enforcement can layer on later without changing any operation's shape.

## Rationale

**Why opaque tokens, and not paths, UUIDs, or OS file identifiers.** Paths disclose and invite traversal. UUIDs are identity, not location, and are unknowable before a file is read, so they cannot drive a cold browse. Operating-system file identifiers (the inode on macOS and Linux, the NTFS File ID on Windows) are volume-scoped, reused after deletion, absent from virtual and object backends, and unevenly exposed on the JVM (the standard library returns no file key on Windows) — they re-couple the contract to a local filesystem, the precise coupling being removed. An opaque token is the only identifier that is simultaneously path-free, location-bearing, and backend-agnostic. Where a stable file identity is genuinely wanted, it belongs server-side, behind the token, never on the wire.

**Why one contract for real and virtual.** Building it opaque from the start makes a remote backend a change of *answers*, not of *interface*. Object and database storage then extend token resolution alone — a backend-only change; the frontend and the operation shapes never learn they exist.

**Why session-scoped tokens on the registry.** Navigation is a session activity, and the connection registry already holds per-client state with exactly the right lifecycle. Placing `:nav-tokens` there reuses the existing cleanup and the existing caller-identity seam, rather than inventing a store that would have to be reaped separately.

## Consequences

### Positive

- One contract serves the picker, New/Open/Save/Save As, administering a backend's storage, and remote, object, and database storage. (Import, Upload, and Export are the separate ingestion/egress path — §1 — not consumers of this contract.)
- Path disclosure and path traversal are impossible by construction, not by vigilance.
- No frontend branches on deployment; remote is identical in shape to local.
- A new storage backend is a backend-only resolver change — no protocol change, no frontend change.

### Negative / Costs

- Tokens do not survive reconnection. Persistent references (recent files, bookmarks, session restore) must key on a stable identity — a piece's UUID, or a virtual directory's stable id — and resolve through a catalogue, not on tokens.
- The backend carries per-client navigation state. It is bounded and reclaimed on disconnect, but it is state.
- Filename input must be validated at the boundary; a missed validation re-opens traversal through the one client-supplied string.

### Neutral

- Recent files and bookmarks are per-user state keyed by UUID — whether they live in frontend settings (ADR-0043) or per-user on the backend is deferred (see Future Considerations) — resolved through the catalogue. They consume this contract but are not part of it.
- The picker is a consumer: it renders `list-*` results and round-trips tokens. Its presentation is out of scope here.

## Related Decisions

- [ADR-0040: Single Authority State Model](0040-Single-Authority-State-Model.md) — the frontend reads no resource directly.
- [ADR-0001: Frontend-Backend Separation](0001-Frontend-Backend-Separation.md) — the backend may be local or remote; one is always present.
- [ADR-0018: API, gRPC Interface and Events](0018-API-gRPC-Interface-and-Events.md) — the `ExecuteMethod` surface these operations ride.
- [ADR-0046: Reference-Passing In-Process Transport](0046-Reference-Passing-In-Process-Transport.md) — transport-blind handler; errors as data.
- [ADR-0047: Font Management](0047-Font-Management.md) — the fonts a piece records, without which it is not opened.
- [ADR-0012: Persisting Pieces](0012-Persisting-Pieces.md) / [ADR-0007: Nippy](0007-Nippy.md) — piece identity and byte format at the seam.
- [ADR-0036: Collaborative Sessions and Hybrid Transport](0036-Collaborative-Sessions-and-Hybrid-Transport.md) / [ADR-0021: Authentication](0021-Authentication.md) — caller identity and authorisation.
- [ADR-0022: Lazy Frontend-Backend Architecture](0022-Lazy-Frontend-Backend-Architecture.md) — listings are fetched per-directory on demand and are disposable.
- [ADR-0053: The Piece Window and Piece Preferences](0053-Piece-Window-and-Piece-Preferences.md) — Save As clones a piece whose layouts carry `:musician-uuids`, which the clone remaps.

## Implementation Notes

- The operations are non-VPD server functions, implemented in a `shared/ops/` namespace and reached on the backend through the `*server-component*` map (which carries `:connection-registry`), with the caller's client-id read from the gRPC context. This is the established per-client server-operation pattern; the event-subscription operations are the canonical model. The frontend calls them as `SRV/list-filesystem-directory`, `SRV/open-piece`, and so on, with no `.proto` change.
- `open-piece` and `save-piece` delegate (de)serialisation to the existing persistence writer/reader abstraction; token resolution produces the appropriate writer or reader — a file path today, an object key or database row later.
- The frontend treats every token as opaque: it is only ever stored and returned, never parsed. A debug or test build must not introduce path-bearing tokens, even in-process, as that would normalise a leak.

## Future Considerations

- **Move (investigation outcome).** A `move-piece(file-token, dest-dir-token)` belongs in the contract conceptually: it is opaque-token-clean, and because a piece's identity is its embedded UUID, moving the file changes no identity — references resolve correctly once the catalogue re-resolves the UUID to its new location. It is a storage-administration operation for the host or administrator, not a File-menu action, and is therefore **defined now but deferred**: it has no consumer until storage administration is built — its other prerequisite, the catalogue, now exists. This is backend work, regardless of how the backend is deployed. Recording it here keeps the contract whole and prevents it being bolted on later as an exception.
- **Delete (`delete-piece`)** is part of the contract and is needed internally — overwrite, cleanup, and administration — but carries no File-menu item initially.
- **The persistent catalogue** (embedded UUID → tagged storage locator) is the companion to this contract, **now built** as a second store in the Piece Manager: loaded from EDN at init, written on every save/open, awaited at halt — durable across restarts, backend state whether the backend runs with a frontend or headless. It is what lets a persistent reference resolve a piece no longer in memory: `open-by-uuid` reads it (`catalogue-resolve` → locator, backend-internal — the locator never crosses the boundary, §1); a stale locator (the file moved or was deleted outside Ooloi) degrades gracefully to a typed open-failure (§7). Its value is a *tagged* locator (`{:kind :filesystem :path}` today), so alternative storage backends slot in without a schema change. Its first consumer is single-user session restore; per-user access over it comes with the collaboration access model, and `move-piece` (above) re-resolves through it.
- **Alternative storage backends.** Where a backend keeps its pieces — a local filesystem, an SQL database, an object store, or anything else a writer/reader can target — is *general backend configuration*: neither cloud-specific nor deployment-specific. A combined-app user can point their own backend at a database or a local object store on their own machine, exactly as a dedicated server can. It extends token resolution only, is built when that storage is needed, and is never tied to how or where the backend runs.
- **Access-filtered listings** — the per-user "shared with me" slice — layer onto `list-filesystem-roots`/`list-filesystem-directory` when the collaboration access model lands, filtering results by the access registry before they leave the backend.
- **Virtual-structure administration.** On any backend that hosts, the roots and directories are an administrator-defined virtual structure mapping virtual directories to real storage (§4). Defining and editing that structure — and who holds the right to — is administration by the host or administrator, persisted as EDN under the platform storage folder alongside the collaborator and piece-access registries (ADR-0036, `~/.ooloi/…`). It is **not** a standalone-server feature: the in-process backend needs it the moment it hosts. Its mechanics — the management surface (the *Collaborators* window administers the access half; a structure surface administers the namespace), the persistence format, and fine-grained administrative permissions — are deferred to the collaboration / hosting work and require no new ADR: identity is ADR-0021, the persisted registries and storage location are ADR-0036, and the window contract is ADR-0042. This ADR only requires that `list-filesystem-roots` / `list-filesystem-directory` resolve whatever structure and grants the backend holds.
- **Recent files, favourites, and "last saved".** These are persistent *per-user* state, not session state — so they live neither in the ephemeral connection registry nor as tokens, but as stable identities (a piece UUID, a virtual directory's stable id). Whether they are frontend state (ADR-0043, per installation) or backend per-user state (the ADR-0036 collaborator registry, following the user across clients in the Google Docs manner) is deferred; the latter fits the hosted model better. Either way the backend resolves the stored identity to a fresh listing — the frontend still queries, and never caches tokens.
