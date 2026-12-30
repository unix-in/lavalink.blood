# Architecture Guide

`lavalink.blood` separates pure protocol logic from network I/O using Blood's `service` / `layer` effect system.

## Modules

| File | Responsibility |
|---|---|
| `src/error.blood` | `LavalinkError`, `LavalinkRestError`, `is_retryable()`, `describe()` |
| `src/types.blood` | Lavalink v4 JSON models, `Filters` validation & presets, `GatewayEvent` |
| `src/transport.blood` | `NodeConfig`, `HttpRequest`/`HttpResponse`, `service LavalinkTransport` |
| `src/rest.blood` | `RestClient` for all `/v4/*` endpoints & RFC 3986 `url_encode` |
| `src/gateway.blood` | `GatewaySession`, `BackoffPolicy`, zero-copy `std.json.Cursor` event parser |
| `src/queue.blood` | `TrackQueue`, `LoopMode`, deterministic `shuffle`, `dedupe`, `history` |
| `src/client.blood` | `LavalinkClient` orchestrating voice sync, playback, and auto-advance |
| `src/cluster.blood` | `NodePool` weighted penalty load balancing & automatic guild failover |
