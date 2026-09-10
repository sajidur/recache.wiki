# Cluster Mode

recache can shard keys across multiple statically-configured instances using the same 16384-slot model as real Redis Cluster. `CLUSTER KEYSLOT` returns the exact same slot number real Redis would for any given key (CRC16/XMODEM, with `{hashtag}` support for co-locating related keys), and `redis-cli -c` / cluster-aware client libraries get real `MOVED`/`ASK` redirection.

It's off by default (`Recache:ClusterEnabled: false` / `Recache__ClusterEnabled=false`). A standalone node's behavior is completely unaffected — the slot gate described below only exists in the dispatch path when cluster mode is on, and adds no overhead otherwise.

## Architecture

Each recache process is still just one ordinary node — cluster mode doesn't change how a node stores data, only what happens *before* a command reaches storage. The pieces, all under `Clustering/`:

1. **`ClusterKeyMap`** — a static table of which argument positions are keys for every command, using the same `first/last/step` convention Redis's own `COMMAND INFO` uses (e.g. `GET`/`SET`/most commands: key at position 1; `DEL`/`EXISTS`/`WATCH`: keys from position 1 to the end; commands like `PING`/`INFO`/`CLUSTER` itself: no keys, never slot-checked).
2. **`HashSlot.Compute(key)`** — extracts a `{...}` hashtag if present (first `{`, first `}` after it, non-empty content between), then runs CRC16/XMODEM over the resulting bytes and masks to 0–16383. `Crc16.Compute` is a direct bitwise implementation of the poly-`0x1021`/init-`0` algorithm — verified against the standard check vector (`CRC16("123456789") == 0x31C3`) and cross-checked against real Redis's well-known `KEYSLOT foo == 12182`.
3. **`ClusterState`** — this node's view of the topology: a 16384-entry slot→node-id table, the set of known nodes (by 40-hex-char id), and this node's own id/current epoch. Guarded by its own lock, deliberately independent of the `ReaderWriterLockSlim` that protects key-space reads/writes in `CommandDispatcher` — a `CLUSTER ADDSLOTS` doesn't contend with concurrent `GET`/`SET` traffic, and vice versa.
4. `CommandDispatcher.ExecuteAsync` runs the slot gate right after the auth check, before a command can queue into `MULTI` or reach its handler:
   - Look up the command's key argument positions via `ClusterKeyMap`. No keys (or cluster mode off) → skip straight through.
   - Compute the slot for each key. More than one distinct slot among them → `-CROSSSLOT Keys in request don't hash to the same slot`.
   - No owner recorded for that slot → `-CLUSTERDOWN Hash slot not served`.
   - A different node owns it → `-MOVED <slot> <host>:<port>`, *unless* the owner has marked the slot `MIGRATING` and the requested key doesn't exist locally, in which case `-ASK <slot> <target-host>:<target-port>` (see the state machine below).
   - This node owns it → proceeds exactly as it would in standalone mode.
   - `ASKING`'s one-shot flag on the session is checked/consumed here too, letting a client through to a slot this node is `IMPORTING` but doesn't yet own.

There is no coordinator process and no consensus protocol between nodes. Each node's `ClusterState` is independently persisted (see the `nodes.conf` section) and only ever changes because of a local `CLUSTER` command or a one-shot `CLUSTER MEET` import — see [Roadmap](#roadmap) for what a real gossip protocol would add on top of this.

## Slot migration state machine

A slot is always in one of three states, tracked per-node (only meaningful on the current or prospective owner):

| State | Set by | Effect |
|---|---|---|
| **STABLE** | default, or `CLUSTER SETSLOT <slot> STABLE` | Normal — only the owner serves it. |
| **MIGRATING** | `CLUSTER SETSLOT <slot> MIGRATING <target-id>` — only accepted if the caller currently owns the slot | Owner keeps serving keys that already exist locally. A request for a key that *doesn't* exist locally gets `-ASK <slot> <target-host>:<target-port>` instead of silently creating it there, so a well-behaved client retries against the node the slot is moving to. |
| **IMPORTING** | `CLUSTER SETSLOT <slot> IMPORTING <source-id>` — only accepted if the caller does *not* already own the slot | The target node will accept commands for this slot, but only immediately after the client sends `ASKING` (consumed after one command). A bare request without `ASKING` still gets `-MOVED` back to the real owner. |

`CLUSTER SETSLOT <slot> NODE <id>` finalizes a migration by reassigning ownership outright and clearing any in-progress state.

**Important**: recache doesn't move the key data itself yet — there's no `MIGRATE` command. Moving a slot's keys during a real migration is a manual exercise today (copy them over via ordinary `GET`/`SET`/`DUMP`-style scripting, or just let them land on the new owner naturally as new writes arrive) before calling `SETSLOT NODE` to finalize. `MIGRATING`/`IMPORTING` state is in-memory only and does not survive a restart, matching real Redis (a restart always resumes `STABLE`).

## `CLUSTER` command reference

| Command | What it does |
|---|---|
| `CLUSTER INFO` | Bulk-string status block: `cluster_enabled`, `cluster_state` (`ok` once all 16384 slots are assigned, `fail` otherwise), slot/epoch counters. |
| `CLUSTER MYID` | This node's 40-hex-char id. |
| `CLUSTER NODES` | Full topology as newline-separated lines — see the file format below. |
| `CLUSTER SLOTS` | Slot ranges as `[start, end, [ip, port, id, []]]` arrays, the shape cluster-aware clients expect. |
| `CLUSTER SHARDS` | Redis 7+ shards format: `[["slots", [start, end], "nodes", [{id, port, ip, role}]]]`. |
| `CLUSTER KEYSLOT <key>` | The slot a key hashes to. |
| `CLUSTER COUNTKEYSINSLOT <slot>` | Counts local keys in a slot — O(keys), scans the whole local keyspace. Fine for dev-scale data, not for millions of keys. |
| `CLUSTER GETKEYSINSLOT <slot> <count>` | Same scan, returns up to `count` key names. |
| `CLUSTER ADDSLOTS <slot> [slot ...]` | Assigns individual slots to this node; errors (naming the first conflict) if any requested slot already has an owner. |
| `CLUSTER ADDSLOTSRANGE <start> <end> [<start> <end> ...]` | Same, but as inclusive ranges. |
| `CLUSTER DELSLOTS` / `DELSLOTSRANGE` | Unassigns slots; also clears any in-flight migration state recorded on them. |
| `CLUSTER SETSLOT <slot> MIGRATING\|IMPORTING\|STABLE\|NODE ...` | Drives the migration state machine above. |
| `CLUSTER MEET <ip> <port>` | Bootstraps topology from a peer — see below. |
| `CLUSTER FORGET <id>` | Removes a node from this node's table and frees any slots it owned locally. |
| `CLUSTER REPLICATE <id>` | Marks this node as a replica of `<id>` — bookkeeping only today, no data actually streams. See Roadmap. |
| `CLUSTER RESET [HARD]` | Clears slot ownership and known peers. `HARD` also discards this node's own id and resets its epoch to 0. |
| `CLUSTER SET-CONFIG-EPOCH <n>` | Manually sets this node's config epoch (and bumps the cluster's current epoch if higher). |
| `CLUSTER BUMPEPOCH` | Increments and returns the current epoch. |
| `CLUSTER SAVECONFIG` | No-op reply — `nodes.conf` is written on every topology mutation already, there's nothing to flush. |
| `ASKING` | One-shot per-connection opt-in, consumed by the very next command — see the `IMPORTING` row above. |

## `CLUSTER MEET` and topology bootstrap

Real Redis Cluster nodes discover each other and keep their topology in sync via a binary gossip protocol running on a second "cluster bus" port (conventionally `port + 10000`). recache doesn't have that yet, so `CLUSTER MEET <ip> <port>` does the next best thing: it opens an ordinary RESP connection to the peer — the same protocol any client uses, with a few seconds' connect/read timeout — runs `CLUSTER NODES` against it, and merges the result into this node's own `ClusterState`. That merge includes every node *the peer* already knew about (not just the peer itself), so a full mesh across N nodes only needs one `MEET` per pair, not N² individual introductions.

This is a real, working one-shot import — not a stub — but it genuinely is one-shot. If topology changes on one node afterward (a new `ADDSLOTS`, a newly met peer, a `FORGET`), other nodes won't find out until someone runs `CLUSTER MEET` again. There's no background sync.

## `nodes.conf` file format

Each node persists its view of the cluster to `Recache:ClusterConfigFile` (default `nodes.conf`, resolved relative to the content root — the executable's own folder for a service/container, the project folder for `dotnet run`) on every topology mutation, and reloads it on startup so node identity and slot ownership survive restarts. One line per known node:

```
<node-id> <ip>:<port>@<cluster-bus-port> <flags> <master-id-or-"-"> <ping-sent> <pong-recv> <config-epoch> <link-state> [<slot-or-range> ...]
```

Example — two nodes, slots split evenly:

```
a76782250e645b8d3162187a0339cd661a97d56e 127.0.0.1:6380@16380 myself,master - 0 0 0 connected 0-8191
2902dec4d2a5b4b0a8136cfcd3d8910bb3c5712f 127.0.0.1:6381@16381 master - 0 0 0 connected 8192-16383
```

This mirrors real Redis's `nodes.conf` shape closely enough to be readable by anyone who's seen the real thing, but it's recache's own format — no cluster-bus handshake data, no vector clocks — and isn't interchangeable with an actual Redis node's `nodes.conf`. `ping-sent`/`pong-recv`/`link-state` are placeholder values today since there's no bus to actually ping over yet; they'll become meaningful once the gossip bus (Roadmap, below) exists.

## Roadmap

What's here now is real, working **static** multi-node sharding: manual slot assignment, correct `MOVED`/`ASK`/`CROSSSLOT`/`CLUSTERDOWN` enforcement, and a one-shot topology bootstrap via `CLUSTER MEET`. Deliberately not built yet, in rough priority order:

1. **Gossip / cluster bus** — a second listener per node exchanging periodic PING/PONG topology and health gossip, so slot assignment, new peers, and node departures propagate automatically instead of requiring another manual `CLUSTER MEET`. Doesn't need byte-for-byte parity with real Redis's binary cluster-bus wire format, since the bus is only ever spoken between recache nodes, never with a real Redis node.
2. **Replication** — `CLUSTER REPLICATE` currently only flips a local role flag (`master`/`replica`) and records the master's id; there's no actual write-command stream from master to replica, and no initial full resync.
3. **Automatic failover** — no failure detection (`PFAIL`/`FAIL` states), no quorum voting among masters, no automatic replica promotion or epoch-based conflict resolution. `CLUSTER FAILOVER` isn't implemented at all yet.

These were deliberately sequenced this way rather than attempted all at once: a correct gossip failure-detector and split-brain-safe failover are each their own significant distributed-systems undertaking, and building them on top of solid, well-tested static sharding is safer than trying to land everything in one pass.

## Trying it yourself

Two nodes on localhost, PowerShell:

```powershell
# Terminal 1
$env:Recache__ClusterEnabled = "true"
$env:Recache__Port = "6380"
$env:Recache__ClusterConfigFile = "node1-nodes.conf"
dotnet run

# Terminal 2
$env:Recache__ClusterEnabled = "true"
$env:Recache__Port = "6381"
$env:Recache__ClusterConfigFile = "node2-nodes.conf"
dotnet run
```

Then, against each node (e.g. with `redis-cli -p 6380` / `-p 6381`):

```
127.0.0.1:6380> CLUSTER ADDSLOTSRANGE 0 8191
127.0.0.1:6381> CLUSTER ADDSLOTSRANGE 8192 16383
127.0.0.1:6380> CLUSTER MEET 127.0.0.1 6381
127.0.0.1:6381> CLUSTER MEET 127.0.0.1 6380
```

From here, `redis-cli -c -p 6380 SET somekey value` transparently follows any `MOVED` reply to the node that actually owns the key's slot, and `CLUSTER NODES` on either node shows the full two-node topology.

If a node isn't reachable at the address it was started with (containers, NAT, multiple network interfaces), set `Recache__ClusterAnnounceIp`/`Recache__ClusterAnnouncePort` so `MOVED` replies and `CLUSTER NODES` advertise an address peers can actually reach.

See also: [Home](Home), the [README](https://github.com/sajidur/recache#readme).
