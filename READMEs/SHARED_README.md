# Ooloi Shared

**For initial development setup, see [../dev-setup/](../dev-setup/)**

The shared project has a unique **dual nature** serving both as a common code library and as the integration testing/combined application platform. This dual architecture enables both code reuse and sophisticated deployment scenarios.

## Table of Contents

<img src="../img/shared-ooloi.png" alt="Ooloi Shared Architecture" align="right" width="500">

1. [Core Architecture](#core-architecture)
2. [System Architecture](#system-architecture)
3. [Architecture Roles](#architecture-roles)
4. [Directory Structure](#directory-structure)
5. [Prerequisites](#prerequisites)
6. [gRPC Infrastructure](#grpc-infrastructure)
7. [Installation](#installation)
8. [Building the Combined Application](#building-the-combined-application)
9. [Build Process Details](#build-process-details)
10. [Version Handling](#version-handling)
11. [Development](#development)
12. [Configuration and Deployment](#configuration-and-deployment)
13. [Development Commands](#development-commands)
14. [Notes](#notes)
15. [Related Documentation](#related-documentation)

## Core Architecture

The shared project is **the complete Ooloi data model and API**:

### **Primary Role: Complete Data Model**
Contains the entire Ooloi data model, business logic, and API - this IS Ooloi's core functionality.

### **Secondary Role: Network Transport & Combined Applications**
Provides gRPC infrastructure for network access and packages combined applications for deployment.

### **Project Relationship**
- **Shared**: The complete Ooloi system (data models, business logic, API)
- **Backend**: gRPC wrapper around shared (network transport layer)
- **Frontend**: Consumer of shared data model (local + remote via gRPC)

### **CRITICAL: Unified Data Representation**
**There are NO separate frontend/backend data representations.**
- Same `Pitch` record used by frontend and backend
- Same `Piece` structure, same `Musician` model, same everything
- Frontend creates identical data structures to backend
- Perfect round-trip fidelity: frontend ↔ gRPC ↔ backend use identical objects

## System Architecture

The shared project enables multiple deployment architectures through its dual nature:

### Unified Data Model Architecture
```
         ┌─────────────────────────┐
         │     SHARED PROJECT      │
         │  (Complete Ooloi Core)  │
         │                         │
         │ • All Data Models       │
         │ • All Business Logic    │
         │ • Complete API          │
         │ • Traits & Interfaces   │
         │ • Operations & Utils    │
         └─────────────┬───────────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│  Frontend   │ │   Backend   │ │  Combined   │
│  Consumer   │ │gRPC Wrapper │ │Application  │
│             │ │             │ │             │
│• UI Layer   │ │• Network    │ │• Both       │
│• Local Use  │ │  Transport  │ │  Together   │
│• gRPC Client│ │• Delegation │ │• Single JVM │
└─────────────┘ └─────────────┘ └─────────────┘
```

### Unified Data Model Usage
```
SHARED (Complete Ooloi System)
├── Frontend Local Usage
│   (create-pitch "C4" "1/4")           ← SAME Pitch record as backend
│   (pitch? some-pitch)                ← SAME predicates as backend
│
├── Frontend Remote Usage (via gRPC)
│   Frontend ──gRPC──→ Backend ──delegates──→ SAME shared functions
│   (grpc-call :create-pitch {...})     ← Returns SAME Pitch record
│
└── Backend Usage
    (create-pitch "C4" "1/4")           ← IDENTICAL to frontend
    (pitch? some-pitch)                ← IDENTICAL to frontend

KEY: Same data structures, same functions, same everything.
```

## Architecture Roles

See [ADR-0001: Frontend-Backend Separation](../ADRs/0001-Frontend-Backend-Separation.md) for the three projects, and [ADR-0023: The Data Model](../ADRs/0023-Data-Model.md) for what the model is made of, and how operations work on it.

### Combined System Architecture

The shared project includes `system.clj` and `app.clj` (in `src/app/clojure`) for combined deployment, composing all backend and frontend components into a single JVM process.

**Combined System Components (14 baseline + 1 on-demand):**
- **Shared**: thread-pool
- **Frontend (early)**: event-bus, ui-manager — start before backend so the splash screen exists to report backend startup progress
- **Backend**: piece-manager, grpc-server, http-server, cache-daemon, instrument-library, undo-manager, connection-registry, server-statistics — all defined in the backend project and wired here in the combined config. The last two are shared-state Integrant components owning the live connection registry and statistics counters; every gRPC server consumes them via refs (the in-process server always; the on-demand network gRPC server when running) so broadcast and statistics are single sources of truth across transports.
- **Frontend (late)**: grpc-clients, event-router, fetch-coordinator — connect to backend after it is running
- **On-demand**: network-grpc-server — added to the running Integrant system when the host enables a collaboration session via the application API; halted on manual termination or after a configurable grace period of no connected guests. See ADR-0036 §Hybrid Transport Architecture for the architectural decision.

For the full dependency graph, init order, conformance invariants, and the canonical `combined-config` code, see [INTEGRANT_COMPONENTS.md §5](../guides/INTEGRANT_COMPONENTS.md#5-the-combined-application-system) — the authoritative reference. Integrant initialises components in dependency order, so ui-manager (and its splash screen) is running before any backend component starts.

**Configuration Framework:**
- Declarative config specs in each project define CLI switches, env vars, defaults, and validation
- Shared machinery in `ooloi.shared.config` interprets these specs (parsing, merging, injection, error handling)
- Each project provides its own specs; the combined app merges all three

## Directory structure

```
shared/
├── cljfx/                            ; Local cljfx node override (not on a source path)
├── dev/                              ; Development helpers
│   ├── bench/                        ; Benchmark suite
│   ├── repl.clj                      ; REPL helpers
│   └── user.clj                      ; REPL user namespace
├── resources/                        ; Application resources
│   ├── app-settings/                 ; Generated frontend settings defaults
│   ├── css/                          ; Stylesheets
│   ├── i18n/                         ; Translation catalogues (PO files)
│   ├── icons/                        ; Platform-specific icons (icns, ico, png)
│   ├── music-text-fonts/             ; Text fonts for musical documents
│   ├── smufl-fonts/                  ; SMuFL notation fonts
│   └── splash/                       ; Splash screen assets
├── src/app/clojure/ooloi/shared/     ; **Combined Application**
│   ├── app.clj                       ; Application entry point
│   ├── system.clj                    ; combined-config and action-handler wiring
│   ├── splash.clj                    ; Splash screen
│   └── javafx_init.clj               ; JavaFX toolkit initialisation
├── src/main/                         ; Source code
│   ├── proto/                        ; Unified gRPC Schema
│   │   └── ooloi_service.proto       ; Complete unified gRPC schema (OoloiValue + ExecuteMethod)
│   └── clojure/ooloi/shared/         ; **Complete Ooloi System**
│       ├── api.clj                   ; Unified API entry point for all shared contracts
│       ├── async.clj                 ; Waiting for a condition an atom is about to satisfy
│       ├── build.clj                 ; Build utilities and packaging
│       ├── collaboration.clj         ; Read helpers over the combined-app system map
│       ├── config.clj                ; CLI argument, environment and default resolution
│       ├── hierarchy.clj             ; Shared type hierarchy and dispatch values
│       ├── interfaces.clj            ; Shared multimethod interface contracts
│       ├── platform.clj              ; Cross-platform directory and path management
│       ├── predicates.clj            ; Shared predicate functions (musical?, visual?, etc.)
│       ├── srv_client.clj            ; Dynamic var holding the current gRPC client
│       ├── components/               ; Integrant components owned by shared
│       │   └── thread_pool.clj       ; The application-wide Claypoole pool
│       ├── fmt/                      ; Notation formatting
│       │   └── remembered_alterations.clj ; When accidentals should be printed
│       ├── grpc/                     ; gRPC infrastructure
│       │   ├── clojure_conversion.clj ; Context-free Clojure ↔ internal map conversion
│       │   ├── protobuf_bridge.clj   ; Internal map ↔ Java protobuf objects
│       │   ├── service_builder.clj   ; ServerServiceDefinition builder
│       │   ├── transport.clj         ; In-process and network marshallers
│       │   ├── tls.clj               ; TLS certificate management
│       │   ├── headers.clj           ; gRPC metadata constants and context
│       │   └── errors.clj            ; Connection-error classification
│       ├── i18n/                     ; Localisation
│       │   ├── tr.clj                ; Localisation infrastructure
│       │   └── verify.clj            ; Build-time completeness verification
│       ├── models/                   ; **Complete Data Model**
│       │   ├── core.clj              ; Model core, macro system and system assembly
│       │   ├── musical/              ; Musical data models
│       │   │   ├── piece.clj         ; Piece - root musical container
│       │   │   ├── musician.clj      ; Musician - performer representation
│       │   │   ├── instrument.clj    ; Instrument - musical instrument definition
│       │   │   ├── staff.clj         ; Staff - stave representation
│       │   │   ├── voice.clj         ; Voice - voice within stave
│       │   │   ├── measure.clj       ; Measure - musical measure
│       │   │   ├── pitch.clj         ; Pitch - musical pitch
│       │   │   ├── chord.clj         ; Chord - multiple simultaneous pitches
│       │   │   ├── rest.clj          ; Rest - musical rest
│       │   │   ├── tuplet.clj        ; Tuplet - rhythmic grouping
│       │   │   ├── tremolando.clj    ; Tremolando - rapid alternation
│       │   │   ├── grace.clj         ; Grace - ornamental notes
│       │   │   ├── key_signature.clj ; KeySignature - key signature representation
│       │   │   ├── time_signature.clj ; TimeSignature - time signature representation
│       │   │   └── attachments/      ; Musical attachments
│       │   │       ├── articulation.clj ; Articulation markings
│       │   │       ├── dynamic.clj   ; Dynamic markings (forte, piano, etc.)
│       │   │       ├── glissando.clj ; Glissando markings
│       │   │       ├── hairpin.clj   ; Hairpin crescendo/diminuendo
│       │   │       ├── ottava.clj    ; Octave displacement markings
│       │   │       ├── slur.clj      ; Slur markings
│       │   │       └── tie.clj       ; Tie markings
│       │   └── visual/               ; Visual layout models
│       │       ├── layout.clj        ; Overall layout configuration
│       │       ├── page_view.clj     ; Page layout view
│       │       ├── system_view.clj   ; System layout view
│       │       ├── staff_view.clj    ; Staff layout view
│       │       └── measure_view.clj  ; Measure layout view
│       ├── ops/                      ; **Complete Operations**
│       │   ├── access.clj            ; Structure access using VPD addressing
│       │   ├── accidental_maps.clj   ; Letter-aware accidental maps
│       │   ├── accidentals.clj       ; Accidental vocabulary, keyword and cent representations
│       │   ├── attachment_resolver.clj ; Attachment resolution via data-only registry
│       │   ├── change_detection.clj  ; Change detection at the single VPD write funnel
│       │   ├── changes.clj           ; ChangeSet management for time sigs, key sigs, tempos
│       │   ├── clone.clj             ; Generic depth-bounded cloning for structural entities
│       │   ├── event_subscription.clj ; Subscriptions for collaborative notifications
│       │   ├── filesystem.clj        ; Backend filesystem-operations contract
│       │   ├── has_music.clj         ; VPD-scoped has-music? implementation
│       │   ├── instrument_library.clj ; Instrument library interface implementations
│       │   ├── numbering.clj         ; Automatic semantic numbering
│       │   ├── persistence.clj       ; Nippy-based persistence for musical structures
│       │   ├── piece_ref.clj         ; Piece reference resolution for shared contexts
│       │   ├── pitches.clj           ; Pitch string parsing and normalization
│       │   ├── rhythm.clj            ; Duration and rhythm processing utilities
│       │   ├── text.clj              ; Text processing (pluralization, singularization)
│       │   ├── time.clj              ; Epoch-relative timestamp utilities
│       │   ├── timewalk.clj          ; Push-based transducer traversal of piece structure
│       │   ├── undo.clj              ; Undo/redo interface implementations
│       │   ├── vpd.clj               ; VPD operations and addressing utilities
│       │   └── vpd_write.clj         ; The single funnel for writes at a VPD, and what an operation is wrapped in
│       ├── platform/                 ; Confined native interop
│       │   └── macos_alias.clj       ; Resolves a Finder alias file to its target
│       ├── smufl/                    ; SMuFL font support
│       │   └── metadata/             ; Glyph names, ranges and classes (JSON)
│       ├── specs/                    ; Test data generation
│       │   └── generators.clj        ; Test data generators for all models
│       └── traits/                   ; **All Behavioral Traits**
│           ├── attachment.clj        ; Attachment behavior trait
│           ├── has_items.clj         ; Collection behavior trait
│           ├── rhythmic_item.clj     ; Rhythmic behavior trait
│           ├── structural.clj        ; Structural trait backing the Piece Window
│           ├── takes_attachment.clj  ; Attachment acceptance trait
│           └── transposable.clj      ; Transposition behavior trait
├── test/                             ; Test suite (three source roots)
│   ├── app/clojure/                  ; Combined application integration tests
│   ├── clojure/                      ; Shared business logic tests
│   └── util/                         ; Test infrastructure macros
└── project.clj                       ; Project configuration and dependencies
```

## Prerequisites

See [../dev-setup/](../dev-setup/) for complete system requirements and platform-specific installation instructions.

## gRPC Infrastructure

The shared project contains Protocol Buffer definitions for frontend-backend communication:

### Protocol Buffer Schema

- **`ooloi_service.proto`**: gRPC service definitions

### Conversion Utilities

- **`grpc/clojure_conversion.clj`**: Context-free Clojure ↔ internal map conversion
- **`grpc/protobuf_bridge.clj`**: Internal map ↔ Java protobuf objects

### Build Integration

- `lein compile` generates unified gRPC infrastructure in `target/generated-sources/protobuf/`
- Universal `OoloiService` client/server classes used by all projects
- Supports distributed (client-server), combined (single-JVM), and in-process deployment modes

## Installation

**See [../dev-setup/](../dev-setup/) for complete installation instructions.**

Quick reference for developers who have already completed initial setup:

```bash
cd shared
lein deps         # Install dependencies
lein protoc       # Compile Protocol Buffers (required for gRPC)
lein midje        # Verify installation (takes a few minutes)
```

**Note**: The `lein protoc` command must be run in shared/ before building backend or frontend projects.

## Building the Combined Application

1. Navigate to the shared directory:
   ```bash
   cd shared
   ```

2. Run tests:
   ```bash
   lein midje
   ```
   
   The test suite includes comprehensive coverage of:
   - Protocol Buffer conversion utilities
   - Round-trip conversion symmetry for all data types

3. Build the application:
   ```bash
   lein build
   ```

   This command will perform the following steps:
   - Clean the project
   - Create an uberjar
   - Run jlink to create a custom runtime
   - Run the build function to package the application

   You will see colored output indicating the progress of each step.

4. The packaged shared application will be in the `shared/target` directory.

## Build Process Details

The build process uses the following tools and steps:

1. **Cleaning**: Removes previous build artifacts.
2. **Uberjar Creation**: Compiles the code and creates a standalone jar file.
3. **Jlink**: Creates a custom Java runtime with only the necessary modules.
4. **Jpackage**: Packages the application for distribution, creating platform-specific installers or application images.

The build process handles both SNAPSHOT (development) versions and release versions:

- For SNAPSHOT versions, it creates an app image.
- For release versions, it creates platform-specific installers (DMG for macOS, DEB for Linux, MSI for Windows).

## Version Handling

The build process automatically adjusts version numbers for compatibility with different platforms:

- SNAPSHOT suffixes are removed for the final package version.
- If the version starts with "0", it's changed to "1.0.0" for macOS compatibility.
- The original version (including SNAPSHOT if applicable) is included in the application name.

## Development

### Quick Start: What You Need for 90% of Your Code

**Whether you're developing frontend or backend, 90% of your code only needs this:**

```clojure
(ns my-namespace
  (:require [ooloi.shared.models.core :refer :all]))
```

This gives you access to:
- **All constructors**: `create-pitch`, `create-chord`, `create-measure`, etc.
- **All predicates**: `pitch?`, `chord?`, `measure?` (raw items), plus `pitch??`, `chord??`, `measure??` (timewalk tuples), etc.
- **All multimethods**: `get-duration`, `add-item`, `set-name`, etc.
- **Complete Ooloi system**: Everything you need for frontend AND backend development

**Why this works**: The shared `core` namespace IS the complete Ooloi system - frontend and backend both consume it identically.

**Architecture Reality**: Frontend and backend use SAME functions, SAME data structures, SAME everything from shared/. No conversion, no separate representations.

### Running the Combined Application

To run the application for development:

```bash
lein run
```

This will start the Ooloi combined application.

## Configuration and Deployment

**Note:** The combined application described here is the **typical end-user desktop application** - what musicians download and run on their computers. It works like any other desktop application (e.g., Sibelius, MuseScore) with all components in a single process. For distributed deployments (separate backend server + multiple frontend clients), use the backend and frontend projects directly.

The combined application supports configuration for development and advanced use cases:

### Command-Line Arguments

The combined application is a simple wrapper around backend and frontend components running in a single JVM:

```bash
# Basic combined application
lein run

# With custom configuration
lein run -- --port 10700 --ui-mode graphical
```

#### Available CLI Arguments

The combined application accepts the **union** of all backend and frontend CLI arguments:

**Backend Component Configuration:**

| **Argument** | **Values** | **Default** | **Description** |
|--------------|------------|-------------|-----------------|
| `--port PORT` | 1-65535 | 10700 | Backend gRPC server port |
| `--timeout-ms MS` | milliseconds | 5000 | Network timeout in milliseconds |
| `--cert-path PATH` | file path | platform default | Collaboration-host server's public certificate (hosting TLS on/off is the in-app "Host encryption" setting) |
| `--key-path PATH` | file path | platform default | Collaboration-host server's private key |
| `--health-port PORT` | 1-65535 | 10701 | HTTP health endpoint port |
| `--thread-pool-size N` | integer | -1 (cores−1) | Shared thread pool size |
| `--cache-daemon-interval-seconds N` | integer > 0 | 60 | Interval between hash-consing sweeps over every stored piece (ADR-0029). Must be greater than zero; a sweep's cost grows with the score, so a server holding several large scores wants a longer one than a desktop holding one |

**Frontend Component Configuration:**

| **Argument** | **Values** | **Default** | **Description** |
|--------------|------------|-------------|-----------------|
| `--ui-mode MODE` | graphical, headless | graphical | User interface display mode |

**Peer Connection Configuration:**

| **Argument** | **Values** | **Default** | **Description** |
|--------------|------------|-------------|-----------------|
| `--peer-port PORT` | 1-65535 | 10702 | Peer-to-peer connection port |
| `--auto-halt-seconds N` | integer | -1 (disabled) | Grace period before the on-demand network gRPC server halts after the last collaboration guest disconnects (per ADR-0036). Negative value = never auto-halt. Read at launch; not dynamic |

**Note on Transport:** The combined application always uses in-process transport for maximum performance. Transport is not configurable - if you need network transport, run backend and frontend separately.

### Environment Variables

The combined application accepts the **union** of all backend and frontend environment variables:

**Backend Component Environment Variables:**

| **Environment Variable** | **CLI Equivalent** | **Default** | **Description** |
|-------------------------|-------------------|-------------|-----------------|
| `OOLOI_PORT` | --port | 10700 | Backend gRPC server port |
| `OOLOI_TIMEOUT_MS` | --timeout-ms | 5000 | Network timeout in milliseconds |
| `OOLOI_CERT_PATH` | --cert-path | platform default | Collaboration-host server's public certificate (hosting TLS on/off is the in-app "Host encryption" setting) |
| `OOLOI_KEY_PATH` | --key-path | platform default | Collaboration-host server's private key |
| `OOLOI_HEALTH_PORT` | --health-port | 10701 | HTTP health endpoint port |
| `OOLOI_THREAD_POOL_SIZE` | --thread-pool-size | -1 (cores−1) | Shared thread pool size |
| `OOLOI_CACHE_DAEMON_INTERVAL_SECONDS` | --cache-daemon-interval-seconds | 60 | Interval between hash-consing sweeps over every stored piece (ADR-0029). Must be greater than zero; a sweep's cost grows with the score, so a server holding several large scores wants a longer one than a desktop holding one |

**Frontend Component Environment Variables:**

| **Environment Variable** | **CLI Equivalent** | **Default** | **Description** |
|-------------------------|-------------------|-------------|-----------------|
| `OOLOI_UI_MODE` | --ui-mode | graphical | User interface display mode |

**Peer Connection Environment Variables:**

| **Environment Variable** | **CLI Equivalent** | **Default** | **Description** |
|-------------------------|-------------------|-------------|-----------------|
| `OOLOI_PEER_CONNECTION_PORT` | --peer-port | 10702 | Peer-to-peer connection port |
| `OOLOI_AUTO_HALT_SECONDS` | --auto-halt-seconds | -1 (disabled) | Grace period before the on-demand network gRPC server halts after the last collaboration guest disconnects (per ADR-0036). Negative value = never auto-halt. Read at launch; not dynamic |

**Note on Transport:** The combined application always uses in-process transport. No transport-related environment variables are supported - if you need network transport, run backend and frontend separately.

**Configuration Precedence:** CLI arguments override environment variables, which override application defaults.

### JVM Configuration

The combined application uses sensible JVM defaults (G1GC, compact object headers, string deduplication, 50ms GC pause target) configured in `project.clj`. The built application carries the same garbage-collection flags: `lein build` passes them to the bundled JVM. The JVM automatically sizes memory based on available system resources.

**Advanced: Overriding JVM settings** (for specialized scenarios):
```bash
# Development override
JVM_OPTS="-Xmx16g" lein run

# Production override
JAVA_OPTS="-Xmx24g" java -jar target/ooloi-shared-*-standalone.jar
```

### TLS Configuration

The combined application's internal frontend↔backend channel is in-process and plaintext by construction; TLS does not apply to it. TLS is relevant to the combined app only when it **hosts a collaboration session** — the on-demand network server can serve TLS, switched by the in-app "Host encryption" setting, with cert/key supplied via launch config (the same switches/variables as the standalone backend). The shared project provides the complete TLS infrastructure used by the standalone backend (server) and guest connections (client).

#### TLS Infrastructure Overview

The shared project provides the **complete TLS infrastructure** used by both backend (server) and frontend (client):

**Three-Tier Certificate Trust Strategy:**

1. **Priority 1: Insecure Development Mode** (`:insecure-dev-mode true`)
   - Bypasses ALL certificate validation (self-signed certificates)
   - Backend: Accepts any client without validation
   - Frontend: Accepts any server without validation
   - **Use for**: Development with self-signed certificates
   - **Security**: ⚠️  NOT FOR PRODUCTION

2. **Priority 2: Explicit Certificate** (`:cert-path` + `:key-path`)
   - Backend: Uses specified certificate/key for server identity
   - Frontend: Trusts specified certificate with proper validation
   - **Use for**: Custom CA or enterprise certificates
   - **Security**: ✅ Secure with proper validation

3. **Priority 3: System Trust Store** (default when TLS enabled)
   - Backend: Auto-generates self-signed certificate in `~/.ooloi/certs/`
   - Frontend: Uses Java's built-in trusted CAs (~150 authorities)
   - **Use for**: Production with Let's Encrypt or commercial CA
   - **Security**: ✅ Fully secure - standard PKI validation

#### Common Scenarios

**Combined Mode - Internal Channel (No TLS)**

The combined app's frontend↔backend channel always uses in-process transport with no network communication:

```bash
# Combined mode - in-process communication (always)
lein run
```

**No TLS overhead** - components communicate directly in same JVM via method calls, not network. TLS does not apply to this channel.

**Combined Mode - Hosting a Collaboration Session**

When the combined app hosts a session it runs an on-demand network gRPC server (ADR-0036). That server can serve TLS: encryption on/off is the in-app **"Host encryption"** setting (off by default), and the host server's cert/key come from launch config (`--cert-path`/`--key-path`, `OOLOI_CERT_PATH`/`OOLOI_KEY_PATH`) — the same switches/variables as the standalone backend — or are auto-generated when on with no path supplied. The combined app does **not** honour `--tls` / `OOLOI_TLS`.

#### TLS Configuration Summary

| **Scenario** | **Transport** | **Encryption** | **Cert/key** | **Security** |
|--------------|---------------|----------------|--------------|--------------|
| Combined — internal channel | in-process | N/A | N/A | N/A (no network) |
| Combined — hosting a session | network (on-demand) | "Host encryption" setting | launch config, or auto-generated | per certificate (see tiers above) |

#### TLS Implementation Details

**Server-Side (Backend):**
- **Certificate Generation**: Auto-generates self-signed certificates in `~/.ooloi/certs/` when TLS enabled
- **Certificate/Key Pair**: Requires both public certificate and private key
- **Platform Support**: macOS, Linux, Windows certificate storage
- **Bouncy Castle**: Uses Bouncy Castle library for certificate generation

**Client-Side (Frontend):**
- **Certificate Discovery**: Auto-discovers certificates from `~/.ooloi/certs/` when TLS enabled
- **One-Way TLS**: Clients verify server identity (server authentication only)
- **System Trust Store**: Uses Java's built-in ~150 trusted CAs for production
- **Custom Certificates**: Supports explicit certificate paths for enterprise deployments
- **Address family (IPv4 and IPv6)**: the backend host may be a hostname, an IPv4 address, or an IPv6 literal — `NettyChannelBuilder/forAddress` takes host and port separately, so an IPv6 address needs no brackets; the development certificate's SANs cover `::1` for local IPv6 TLS

**For detailed TLS scenarios, see:**
- Backend README: Server-side TLS configuration and certificate generation
- Frontend README: Client-side TLS configuration and certificate trust
- ADR-0020: TLS Infrastructure and Deployment Architecture

## Development Commands

### Running Tests

The shared project uses Midje for comprehensive testing:

```bash
# Run all tests
lein midje

# Run specific test namespace
lein midje ooloi.shared.proto-conversion-test

# Run tests with coverage report
lein coverage
```

### Architecture Insights

**Unified Data Model Access**: Frontend and backend use IDENTICAL shared system:

```clojure
;; Frontend code (identical to backend)
[ooloi.shared.models.musical.pitch :refer [create-pitch]]     ; Same Pitch record
[ooloi.shared.interfaces :as i]                              ; Same API functions
[ooloi.shared.predicates :as p]                              ; Same predicates

;; Backend code (identical to frontend)  
[ooloi.shared.models.musical.pitch :refer [create-pitch]]     ; SAME Pitch record
[ooloi.shared.interfaces :as i]                              ; SAME API functions
[ooloi.shared.predicates :as p]                              ; SAME predicates

;; Result: (= frontend-pitch backend-pitch) => true
```

**Design Principle**: ONE data model, ONE API, used identically by frontend and backend. No conversion, no mapping, no separate representations - just the same shared objects everywhere.

**Complete System Access**: All Ooloi functionality in `shared/src` available to both frontend (local use + gRPC client) and backend (gRPC wrapper).

### Dual Nature Development Implications

**Code Library Development:**
```bash
# Developing shared code used by both projects
cd shared/
# Edit shared models, traits, interfaces
lein midje  # Test shared code in isolation
cd ../backend && lein midje  # Test backend integration
cd ../frontend && lein midje  # Test frontend integration
```

**Integration Platform Development:**  
```bash
# Developing combined application features
cd shared/
lein run  # Test combined application
# Edit integration orchestration components
lein midje  # Test integration scenarios
```

**Deployment Flexibility Benefits:**
- **Single Repository**: All three projects in one repo with shared development workflow
- **Selective Dependencies**: Frontend/backend can import only needed shared modules
- **Integration Testing**: Comprehensive testing across component boundaries
- **Combined Packaging**: Single JAR for deployment scenarios requiring both components
- **Code Reuse**: Maximum reuse while maintaining architectural boundaries

### Development Workflow Coordination

**gRPC Schema Changes** (extremely rare):
1. Edit `shared/src/main/proto/ooloi_service.proto` only if adding fundamental Clojure data types
2. Compile: `lein clean && lein compile`  
3. Test: `lein midje`

**Shared Model Changes** (normal development):
1. Edit models/traits/interfaces in `shared/src/main/clojure/`
2. Test: `lein midje` - changes automatically work across all projects
3. No compilation cascades needed - unified system handles everything

### gRPC Infrastructure Management

The shared project contains the **unified gRPC schema** used by both backend and frontend:

```bash
# Compile application (includes automatic gRPC infrastructure)
lein compile

# View generated gRPC infrastructure
ls target/generated-sources/protobuf/
```

#### Unified gRPC Schema

The shared project provides Ooloi's **unified gRPC architecture**:

- **`src/main/proto/ooloi_service.proto`** - Complete unified schema
  - **Universal OoloiValue**: Handles all Clojure data types automatically
  - **ExecuteMethod**: Single endpoint for all API methods via dynamic resolution
  - **ExecuteBatch**: Streaming operations for atomic STM transactions

#### Zero-Maintenance Architecture

**No compilation needed for**:
- New API methods in backend
- New data models or shared records
- Plugin installations
- Shared model contract changes

**Rare recompilation** only when `ooloi_service.proto` itself changes:
```bash
# Only if the unified schema structure is modified
lein clean && lein compile
```

**Development Reality**: Simple workflow:
```bash
# Make any changes - new models, API methods, plugins, etc.
lein midje  # Test your changes - no compilation cascades needed
```

### Building and Packaging

```bash
# Full build process (clean, compile, test, package combined application)
lein build

# Create standalone JAR for combined application
lein uberjar

# Clean build artifacts
lein clean
```

### Documentation Generation

```bash
# Generate API documentation
lein codox
```
The documentation will be generated in the `docs` directory.

### Development Workflow

Recommended development sequence:

1. **Make Changes**: Edit shared models, backend API methods, frontend code, etc.
2. **Test**: `lein midje` in relevant project - unified system handles everything automatically
3. **Integration**: All changes work immediately across projects via unified gRPC architecture

**Reality**: The unified system eliminates complex development workflows - just code and test!

## Notes

- Ensure all tests pass before creating the final package.
- The packaged application is platform-specific and ready for distribution.
- JavaFX is included in the project dependencies, ensuring GUI capabilities.

Remember to run tests (`lein midje`) before packaging to ensure everything is working correctly.

## Related Documentation

### Architecture Guides
- **[Polymorphic API Guide](../guides/POLYMORPHIC_API_GUIDE.md)** - Type system foundations underlying the shared model architecture
- **[Ooloi Server Architectural Guide](../guides/OOLOI_SERVER_ARCHITECTURAL_GUIDE.md)** - Server architecture built on shared model contracts
- **[gRPC Communication and Flow Control](../guides/GRPC_COMMUNICATION_AND_FLOW_CONTROL.md)** - How shared types enable network serialization
- **[Integrant Components Guide](../guides/INTEGRANT_COMPONENTS.md)** - Component lifecycle, the three-project wiring asymmetry, combined system dependency graph, startup sequence, and the full testing macro reference

### Technical Documentation
- **[ADR-0023: The Data Model](../ADRs/0023-Data-Model.md)** - What the model is made of, and how operations work on it
- **[gRPC Streaming & Threading Guide](../guides/GRPC_STREAMING_THREADING_GUIDE.md)** - Advanced streaming implementation patterns
