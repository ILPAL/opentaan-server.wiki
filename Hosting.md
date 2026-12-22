This page is for anyone running a game server for other players: getting it up,
letting players in over a VPN or the internet, and keeping their accounts safe.
How the server is built is on the [Architecture](Architecture) page.

> **Read the [legal notice](https://github.com/ILPAL/opentaan-server#legal-notice)
> first.** Hosting a server that other people play on may need permission from
> whoever holds the rights to the game, and in some countries a licence to
> provide online game services. You are responsible for what you run.

## What you need

- A computer that stays on while people play.
- A way for players to reach it: a VPN that the host and every player join, or
  a public address (see [Hosting on the internet](#hosting-on-the-internet)).
- **Docker** (Docker Desktop on Windows or macOS, Docker Engine on Linux), or,
  to run from source, **.NET SDK 10.0.201 or later, PostgreSQL 18 and Flyway**.
- [git](https://git-scm.com), to get the code and its updates.
- Every player needs their own, lawfully obtained copy of the game client,
  connecting to the host's address on TCP port 2180.

Playing needs only the game server and its database, on one port, TCP 2180.
The admin server and Keycloak in the same repository are for operators, and can
stay off.

## The one setting that matters: the address

Players connect to the address they give their client. Friends, whispers and
soulmates use a second connection, the messenger, which the client opens at an
address the server tells it. When that address is wrong, the client shows no
error: a friend request does nothing, and the client sends no other until it
is restarted.

That address is the setting `Channels:Server:PublicAddress`:

| Players reach the server | Run with Docker | Run from source |
|---|---|---|
| Over a VPN | The host's address on the VPN | Leave it unset |
| On the host's local network | The host's local address | Leave it unset |
| Through a port forward, or on a cloud server | The public address | The public address |

Unset, the server tells each player the address their own connection arrived
at, so players on the VPN, on the local network and on the host itself can all
play at once. Inside Docker, the server cannot see that address, so with Docker
the setting is needed and every player uses that one address. With the VPN's
address, players on the host's local network join through the VPN too.

The client is told the port `Channels:Server:PublicPort`, which is the server's
own port, 2180, unless set. Set it only when players connect to a different port
from the one the server listens on, for example when Docker publishes the server
on another port.

## Run with Docker

1. Get the code:

   ```sh
   git clone https://github.com/ILPAL/opentaan-server.git
   cd opentaan-server
   ```

2. Create the passwords, in a terminal that has `openssl` (on Windows, Git Bash
   has it). The compose file names both files, though only the database's is used
   to play:

   ```sh
   openssl rand -base64 32 | tr -d '\n' > secrets/db_password
   openssl rand -base64 32 | tr -d '\n' > secrets/keycloak_admin_password
   ```

3. Tell the server its address. Create `docker-compose.override.yml` next to
   `docker-compose.yml`; Docker Compose reads it on its own with every command:

   ```yaml
   services:
     game-server:
       environment:
         Channels__Server__PublicAddress: "10.6.0.2"
   ```

   Replace `10.6.0.2` with the host's address on the VPN, as the VPN software
   shows it, or with the address from the table above.

4. Start the game server and its database:

   ```sh
   docker compose up -d --build game-server
   ```

   This starts PostgreSQL, applies the migrations with Flyway, then starts the
   game server, and nothing else.

5. Read the log, and compare it with [Check it works](#check-it-works):

   ```sh
   docker compose logs -f game-server
   ```

**Docker Desktop and the connection limit.** One address may hold 32
connections, and each player uses two. Docker Desktop, on Windows and macOS, may
show every player to the server as one address. Then players past about 16 are
refused, and the log says `Refused a connection from …: AddressFull`. If it does,
raise the limit in the same override file:

```yaml
services:
  game-server:
    environment:
      Channels__Server__PublicAddress: "10.6.0.2"
      GameServer__MaxConnectionsPerAddress: "200"
```

## Run from source

1. Install the .NET SDK 10.0.201 or later, PostgreSQL 18 and Flyway, and get the
   code with `git clone` as above. Run the commands below from the repository's
   folder.

2. Create the database user, with a password, and the database, as a PostgreSQL
   superuser:

   ```sh
   createuser -h 127.0.0.1 --pwprompt opentaan
   createdb -h 127.0.0.1 --owner=opentaan --encoding=UTF8 \
     --locale-provider=libc --locale=C --template=template0 opentaan
   ```

3. Apply the migrations:

   ```sh
   flyway -url=jdbc:postgresql://127.0.0.1:5432/opentaan -user=opentaan \
     -password='<the database password>' \
     -locations=filesystem:database/migrations migrate
   ```

4. Build the server into a folder of its own, next to the repository:

   ```sh
   dotnet publish game-server/src/OpenTaan.GameServer -c Release -o ../opentaan-game
   ```

5. In that folder, create `appsettings.Production.json`:

   ```json
   {
     "ConnectionStrings": {
       "Game": "Host=127.0.0.1;Port=5432;Database=opentaan;Username=opentaan"
     },
     "db_password": "<the database password>"
   }
   ```

   Keep this file private: it holds the database password. On a VPN or a local
   network, that is all. For a public address, add the address as well:

   ```json
     "Channels": { "Server": { "PublicAddress": "203.0.113.10" } }
   ```

6. Start the server from that folder, and stop it with Ctrl+C:

   ```sh
   cd ../opentaan-game
   dotnet OpenTaan.GameServer.dll
   ```

   The log should say `Hosting environment: Production`. Publishing again in
   step 4 replaces the server and keeps your settings file.

## The shop, items and the client's data

The shop, the items players use, and the items the server's own boxes give come from
tables in the client's own data files, which the repository never holds: `data06.0m`
is the item drop table, `data01.0m` the shop table and `data00.0m` the item table, in
your client's `DataSub` folder. Without them the shop sells nothing and no item can be
used; everything else works. To give them to the server, copy the three files into a
`client-data` folder, check them with the server, and name each in its setting.

With Docker, the repository's `client-data/` is the folder:

```sh
docker compose run --rm --no-deps game-server identify client-data
```

From source, make the folder beside the server you published, as
`opentaan-game/client-data`, and run the command there:

```sh
dotnet OpenTaan.GameServer.dll identify client-data
```

It prints one line for each file, naming the table it holds, and does not start the
server. Then give `Matches:ItemDropsFile: client-data/data06.0m`,
`Shop:CatalogFile: client-data/data01.0m` and
`Items:DefinitionsFile: client-data/data00.0m`, as any other setting. The server
reads no file a setting does not name. In Docker, also set `TZ` to
your time zone, so that the times players see, such as when an item expires, are
yours: a container keeps UTC. The
[client data README](https://github.com/ILPAL/opentaan-server/blob/main/client-data/README.md)
has each step, the forms the server reads, and how to convert one to another.

## Let players in

- **Firewall.** The host's firewall must let TCP 2180 in on the network players
  come from. Windows may count a VPN's network as public and block it there.
- **The address.** Players connect their client to the host's address on the
  VPN, or to the public address, on port 2180.

## Hosting on the internet

**From home, with a port forward.** Forward TCP 2180 on the router to the host,
and set `PublicAddress` to the router's public address. Many home connections
get a new public address now and then; when it changes, change the setting and
restart. Some providers share one public address among many homes, and then no
port forward can work: use a VPN or a cloud server instead.

**On a cloud server, with AWS as the example:**

1. Launch a Linux EC2 instance, and install Docker and git on it.
2. In its security group, allow inbound TCP 2180: from your players' addresses
   if you know them, otherwise from anywhere. Allow SSH from your own address
   only. Do not open 5432, 8080 or 8081.
3. Allocate an Elastic IP and associate it with the instance, so its address
   stays the same when it is stopped and started.
4. Follow [Run with Docker](#run-with-docker), with the Elastic IP as
   `PublicAddress`. EC2 does not put the public address on the instance's
   network interface, so the server cannot find it by itself.

Other cloud providers work the same way: one open port, a fixed public address,
and that address as `PublicAddress`.

On the internet, anyone can reach the port. Keep registration on, as it is by
default, keep backups, and update when fixes come out.

## Check it works

When the server starts, the log says, among other lines:

```text
Clients are told the channels are at 10.6.0.2:2180 (Configured)
Accounts and characters are kept in database opentaan on postgres:5432, at migration V11
Hosting environment: Production
Clients are told the messenger is at 10.6.0.2:2180
Listening for game clients on 0.0.0.0:2180
```

With no `PublicAddress`, the first line ends in `(Detected)`, and the messenger
line is `Each client is told the messenger is at the address its game connection
arrived at`. The migration number grows with updates.

Then have two players, on two computers, add each other as friends. For each
player, the log should say `Connection N's messenger attached from <their
address>`. When it does not, `Refused a messenger login from …` gives the reason.

## Accounts

Registration is on: a player creates an account from the client before logging
in for the first time. An account can be logged in from one place at a time. A
player whose game closed without logging out, after a power cut say, can log in
again after three minutes.

## Updating

With Docker:

```sh
git pull
docker compose up -d --build game-server
```

Flyway applies any new migrations before the game server starts.

From source: `git pull`, apply the migrations as in step 3, publish as in step 4,
and restart the server.

## Backups

Accounts, characters and everything else that lasts are in the database. Back it
up, and keep the copies on another machine.

With Docker:

```sh
docker compose exec postgres pg_dump -U opentaan -Fc -f /tmp/opentaan.dump opentaan
docker compose cp postgres:/tmp/opentaan.dump ./opentaan.dump
```

From source:

```sh
pg_dump -h 127.0.0.1 -U opentaan -Fc -f opentaan.dump opentaan
```

To restore a backup, stop the game server and load the file over the database.
With Docker:

```sh
docker compose stop game-server
docker compose cp ./opentaan.dump postgres:/tmp/opentaan.dump
docker compose exec postgres pg_restore -U opentaan -d opentaan --clean --if-exists /tmp/opentaan.dump
docker compose start game-server
```

From source, with the server stopped:

```sh
pg_restore -h 127.0.0.1 -U opentaan -d opentaan --clean --if-exists opentaan.dump
```

## When something is wrong

| What you see | What to check |
|---|---|
| The client cannot connect | The log says `Listening for game clients`; the firewall lets TCP 2180 in; the player uses the host's address on the network they are on. |
| `Refused a connection from …: AddressFull` | Raise `GameServer:MaxConnectionsPerAddress`; see [Docker Desktop and the connection limit](#run-with-docker). |
| `Refused a connection from …: ServerFull` | The server holds `GameServer:MaxConnections` connections, 1000 by default. |
| Friend requests do nothing | `PublicAddress`; see [the table](#the-one-setting-that-matters-the-address). Once it is right, each player restarts the client. |
| A login is refused as already in the game | The account is logged in somewhere else, or its game closed without logging out: wait three minutes. |
| The server stops at start, about the database or its schema | From source: create the database (step 2) and apply the migrations (step 3). With Docker, Flyway does it: read `docker compose logs flyway`. |

## Settings

Every setting, with its default, is in the game server's
[settings table](https://github.com/ILPAL/opentaan-server/blob/main/game-server/README.md#run).
With Docker, give a setting in `docker-compose.override.yml`, with `__` in place
of each `:`, as above. From source, put it in `appsettings.Production.json`.
Restart the server after a change.
