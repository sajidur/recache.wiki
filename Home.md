# recache wiki

recache is a lightweight, Redis-compatible in-memory data store built for Windows developers who want the Redis development experience without WSL, Docker, or other workarounds. It speaks RESP2 over TCP, so `redis-cli`, StackExchange.Redis, RedisInsight, and any other Redis client can talk to it directly.

For installation, Docker usage, and day-to-day developer setup, see the [README](https://github.com/sajidur/recache#readme) — this wiki is for deeper technical reference that doesn't belong in a project README.

## Pages

- **[Cluster Mode](Cluster-Mode)** — hash-slot sharding architecture, the full `CLUSTER` command reference, the slot migration state machine (`MOVED`/`ASK`/`ASKING`), the `nodes.conf` file format, and the gossip/replication/failover roadmap.

## Project layout

```
recache/
  Commands/        RESP command dispatch (CommandDispatcher.cs)
  Storage/         Data types: CacheStore, RedisHash/List/Set/SortedSet/Json, JSONPath engine
  Protocol/        RESP2 wire format (reader/writer/value)
  Server/          TCP accept loop (RecacheServer, a BackgroundService) and per-connection handling
  Security/        AUTH / password validation, per-connection session state
  Configuration/   RecacheOptions bound from appsettings.yaml
  Clustering/      Hash-slot cluster mode — see the Cluster Mode page
scripts/           install-service.ps1 / uninstall-service.ps1 — for local dev/test service installs
installer/         Inno Setup script (recache.iss) that builds the distributable installer
.github/workflows/ CI: builds and pushes the Docker image on version tags
```

## Contributing

Issues and pull requests are welcome on the [main repo](https://github.com/sajidur/recache). There's no separate contribution guide yet — the README's "For developers" section covers building, running, and testing locally.
