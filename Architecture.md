OpenTaan is an open server for the TAAN online game client. It has two services:
a .NET game server that speaks the client's binary TCP protocol, and a Spring
Boot back office that lets operators look after accounts and the in-game
economy. They share one PostgreSQL database and a set of contracts, and no code.

This page is the map. Each section says how a part fits with the others and
links to where its detail lives in the repository. Where the two disagree, the
repository is right.

## Two problems shape the design

- **The protocol has no specification.** The client has 343 packet types, and a
  wrong byte does not produce an error: the client hangs or quits. So
  correctness is defined as agreement with reference sessions, byte for byte,
  and not as code that looks right. That reference data is derived from the
  client's own files, so it is supplied locally and never committed.
- **The back office moves value.** An economy adjustment changes what a player
  owns. So it is built with the controls a bank would expect: an API contract
  written before the code, a permission check on every endpoint, four-eyes
  approval and idempotency keys on gold adjustments, and an append-only,
  hash-chained audit trail.

## The system

```mermaid
flowchart LR
    client["Game client"] -- "TCP :2180<br/>game and messenger connections" --> game["game-server<br/>.NET 10"]
    operator["Operator"] -- "OpenID Connect sign-in" --> keycloak["Keycloak"]
    operator -- "REST :8080<br/>bearer token" --> admin["admin-server<br/>Spring Boot 4 · Java 25"]
    admin -. "token signing keys" .-> keycloak
    game -- "its own SQL" --> db[("PostgreSQL 18")]
    admin -- "JPA, schema validated" --> db
    flyway["Flyway"] -- "applies database/migrations<br/>before either service starts" --> db
    admin -. "planned: approved adjustments,<br/>kick and mute" .-> game
```

Dashed lines are planned or out of band. Everything else runs today, and
[`docker-compose.yml`](https://github.com/ILPAL/opentaan-server/blob/main/docker-compose.yml)
starts it on one machine.

| Part | Built with | Port | Its job |
|---|---|---|---|
| [`game-server`](https://github.com/ILPAL/opentaan-server/tree/main/game-server) | .NET 10, C# | 2180 (TCP) | Speaks the client's protocol. Keeps accounts, characters, matches, friends and soulmates. |
| [`admin-server`](https://github.com/ILPAL/opentaan-server/tree/main/admin-server) | Spring Boot 4, Java 25 | 8080 (HTTP) | The operators' back office: account lookup, gold adjustments, the audit trail. |
| PostgreSQL 18 | | not published | The only copy of everything that lasts. |
| Flyway | | | Applies [`database/migrations`](https://github.com/ILPAL/opentaan-server/tree/main/database), then exits. |
| Keycloak | | 8081 | Operator sign-in, and the roles each operator holds. |

The two services use different runtimes on purpose. The game server needs
close control over bytes, sockets and tasks; the back office is where enterprise
conventions matter most. They agree through files any language can read, the
OpenAPI contract and the migrations, never through a shared library
([ADR 0002](https://github.com/ILPAL/opentaan-server/blob/main/docs/adr/0002-two-runtimes.md),
[ADR 0003](https://github.com/ILPAL/opentaan-server/blob/main/docs/adr/0003-contracts-before-code.md)).

## The game server

### Three projects, one direction

```mermaid
flowchart TD
    host["OpenTaan.GameServer<br/>listener, sessions, dispatcher,<br/>handlers, stores"]
    protocol["OpenTaan.Protocol<br/>packet codecs"]
    transport["OpenTaan.Transport<br/>framing, encryption, handshake keys"]
    host --> protocol
    host --> transport
```

- **Transport** turns a byte stream into frames and back: lengths, checksums,
  the packet cipher and its seed schedule. It knows nothing about what a frame
  holds.
- **Protocol** reads and writes what is inside a frame. Each packet is a record
  with a `TryRead` and a `Write`, written by hand. Reading never throws on bad
  input and never trusts a length. Each packet names itself once, in
  `[WireClass("…")]`, and the id that leads its bytes is computed from that name.
- **GameServer** is the executable. Its folders follow the game: `Accounts`,
  `Characters`, `Channels`, `Lobby`, `Rooms`, `Matches`, `Chat`, `Friends`,
  `SoulMates`, `Messenger`, `PlayTime`. Only `Storage` talks to PostgreSQL.

`OpenTaan.Architecture.Tests` fails the build if Transport depends on the game,
the database or hosting; if Protocol depends on Transport or any of those; or if
anything outside `Storage` uses the database driver.

### A connection's life

Every connection arrives on port 2180. The client opens up to three over a
session:

```mermaid
sequenceDiagram
    participant C as Game client
    participant G as game-server :2180
    C->>G: 1. Check or create the account
    G-->>C: Answer, and the client closes the connection
    C->>G: 2. The game connection: the server speaks first, with the handshake
    Note over C,G: Login, character, channel, lobby, rooms, matches, chat
    G-->>C: On lobby entry: the messenger's address
    C->>G: 3. The messenger: the client speaks first
    Note over C,G: Friends, soulmates and whispers
```

- **One session per connection,** run as tasks, not threads. A read loop
  answers requests one at a time and in order; a write loop is the only code
  that sends. A handler queues its reply and never waits on the network, so a
  client that stops reading costs its own connection and nobody else's.
- **Every packet has a rule.** `PacketDispatcher` holds the table: handled,
  answered without decoding, dropped, or logged and closed. Closing is
  deliberate. The client never re-sends a request, and some screens stay locked
  until their reply comes, so a silent drop leaves a player stuck; a closed
  connection is something they at least see.
- **Accounts belong to the server, not a connection,** because the client
  creates an account on one connection and logs in on another. An account is
  live on one connection at a time.
- **The messenger is the one connection opened at an address the server hands
  out.** The other two go where the player pointed the client. With no
  `Channels:Server:PublicAddress` set, each client is told the address its own
  game connection arrived at, so it works over a VPN as well as on a local
  network. A configured address wins, for hosts behind NAT or in a container.
  See [Hosting over a VPN](https://github.com/ILPAL/opentaan-server/blob/main/game-server/README.md#hosting-over-a-vpn).

The full connection rules are in the game server's
[README](https://github.com/ILPAL/opentaan-server/blob/main/game-server/README.md#connections).

### State

- **Live state is in memory,** in one process: channels and their places,
  lobbies, rooms and matches in progress, the accounts logged in. Checking a
  limit and taking a place are one step under one lock, so two players cannot
  both take a room's or a channel's last place.
- **What lasts is in PostgreSQL, as its only copy,** through SQL the game server
  writes itself
  ([ADR 0011](https://github.com/ILPAL/opentaan-server/blob/main/docs/adr/0011-the-database-is-the-game-servers-only-copy.md)).
  Each store has an interface and an in-memory twin, and both pass the same
  contract tests.
- **Payments are kept once.** What a match pays each character is keyed by the
  match and the character, and saved with its effect on the character in one
  transaction, so a retry cannot pay twice.

## The admin server

- **Contract first.** The API is
  [`contracts/openapi/admin-api.yaml`](https://github.com/ILPAL/opentaan-server/blob/main/contracts/openapi/admin-api.yaml).
  The build generates Java interfaces from it and the controllers implement
  them, so the code cannot drift from the contract.
- **Roles in Keycloak, permissions in code.** Keycloak says who an operator is
  and which roles they hold. Which permissions a role grants is a reviewed
  change in `application.yml`, and every endpoint checks one permission
  ([ADR 0005](https://github.com/ILPAL/opentaan-server/blob/main/docs/adr/0005-roles-in-keycloak-permissions-in-code.md)).
- **Layers that cannot be skipped.** ArchUnit fails the build if an endpoint
  has no permission check, a controller reaches a repository or sees a database
  row, or a service knows about HTTP.
- **Gold adjustments under four-eyes approval.** Below a threshold an
  adjustment is approved at once; at or above it, a second operator must decide.
  Every request carries an `Idempotency-Key`. Both rules are enforced in the
  code and again by database constraints
  ([ADR 0006](https://github.com/ILPAL/opentaan-server/blob/main/docs/adr/0006-dual-control-and-idempotency-enforced-twice.md)).
- **A transactional outbox.** An approved adjustment and its event for the game
  server are written in one transaction, so neither exists without the other
  ([ADR 0007](https://github.com/ILPAL/opentaan-server/blob/main/docs/adr/0007-outbox-for-approved-adjustments.md)).
  Delivering those events is planned.
- **An audit trail the database builds.** Every operator change, and every read
  of a player's account, adds an entry in the same transaction. Triggers make
  the table append-only and number and hash-chain each entry; the admin server
  recomputes the chain in Java as a second implementation
  ([ADR 0008](https://github.com/ILPAL/opentaan-server/blob/main/docs/adr/0008-audit-chain-built-by-the-database.md)).

The details: the admin server's
[README](https://github.com/ILPAL/opentaan-server/blob/main/admin-server/README.md).

## The data

Both services use one database, so neither owns the schema: the migrations do
([ADR 0004](https://github.com/ILPAL/opentaan-server/blob/main/docs/adr/0004-migrations-own-the-schema.md)).
Flyway applies them before either service starts, and neither service runs DDL.
At startup the admin server checks its mappings against the tables, and the game
server checks that the migration it needs has been applied. Each refuses to
start otherwise.

The tables in use, and who writes them:

| Tables | Written by | Read by |
|---|---|---|
| `accounts`, `characters` | game server | game server; admin server, read-only and without the password hash |
| `character_parts`, `character_friends`, `character_soul_mates`, `character_soul_mate_invitations`, `character_soul_mate_bonuses` | game server | game server |
| `matches`, `match_payments`, `match_cards` | game server | game server |
| `economy_adjustments`, `outbox_events` | admin server | admin server; the game server once delivery is built |
| `audit_entries` | admin server inserts; triggers number and chain | admin server |

Every migration keeps working with the previous release of each service, so the
database can be upgraded first. A column that holds a value the client is sent
has a check that the value fits the field it is sent in. The rules are in the
database's [README](https://github.com/ILPAL/opentaan-server/blob/main/database/README.md).

## How correctness is checked

- **The game protocol: bytes, not types.** A codec that writes a field in the
  wrong place and reads it back with the same mistake passes a round trip. So
  each codec is checked against the reference sessions: every recorded body is
  replayed through it byte for byte, and read again from the reference data's
  own field layout. Those tests skip, visibly, where the reference data is
  absent, as it is in CI.
- **Real sockets, real database.** Sessions are tested on loopback sockets, and
  the stores on PostgreSQL 18 with the real migrations, through Testcontainers on
  the Java side.
- **Concurrency is tested, not assumed:** two operators deciding one adjustment
  at once, eight writers on the audit chain, eight players creating rooms in a
  channel that holds three, two players picking the same result card.
- **The whole stack on every pull request.** The `stack` workflow starts the
  compose file, signs operators in through Keycloak, takes a large adjustment
  through four-eyes approval into the outbox, and checks the audit trail it
  left.

| Workflow | What it runs |
|---|---|
| `game-server` | Build and every test of the .NET solution |
| `admin-server` | `./mvnw verify`, with integration tests on Testcontainers |
| `stack` | The whole stack, end to end |
| `security` | Image and Dockerfile scans and an SBOM per image, on every change and weekly |

Every check, and what each one caught while the code was built:
[How correctness is checked](https://github.com/ILPAL/opentaan-server/blob/main/docs/correctness.md).

## Security

Operators sign in through Keycloak; the browser client uses authorization code
with PKCE. Every password is a Docker secret read from a file, never an
environment variable or a committed value
([ADR 0009](https://github.com/ILPAL/opentaan-server/blob/main/docs/adr/0009-secrets-are-files.md)).
Players' passwords are kept only as PBKDF2-HMAC-SHA256 hashes with a salt per
account. No game client file is in the repository, in its original form or
converted
([ADR 0010](https://github.com/ILPAL/opentaan-server/blob/main/docs/adr/0010-no-game-client-files.md)).
What is protected, from whom, and what is still open:
[the threat model](https://github.com/ILPAL/opentaan-server/blob/main/docs/security/threat-model.md).

## Not built yet

- **The control channel** from the admin server to the game server: a signed
  connection that delivers approved adjustments from the outbox, and live
  actions such as disconnecting a session.
- **An operator portal** served by the admin server.
- **Observability** through OpenTelemetry, and a double-entry ledger for in-game
  currency.

The order of work: [the roadmap](https://github.com/ILPAL/opentaan-server/blob/main/docs/roadmap.md).

## Read more

| | |
|---|---|
| [README](https://github.com/ILPAL/opentaan-server/blob/main/README.md) | Running the stack, and the status of each part |
| [Decision records](https://github.com/ILPAL/opentaan-server/blob/main/docs/adr/README.md) | Each decision with its alternatives and consequences |
| [Game server](https://github.com/ILPAL/opentaan-server/blob/main/game-server/README.md) | Codecs, connections, channels, rooms, matches |
| [Admin server](https://github.com/ILPAL/opentaan-server/blob/main/admin-server/README.md) | Economy adjustments, the audit trail |
| [Database](https://github.com/ILPAL/opentaan-server/blob/main/database/README.md) | Migration rules and what each migration does |
| [Correctness](https://github.com/ILPAL/opentaan-server/blob/main/docs/correctness.md) | Every check, and what it caught |
| [Threat model](https://github.com/ILPAL/opentaan-server/blob/main/docs/security/threat-model.md) | What is protected, and what is still open |
