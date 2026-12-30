# lavalink.blood

An industry-grade **Lavalink v4** client, multi-node load balancer, and deterministic audio queue engine for the [Blood](https://blood-lang.org) programming language (`v0.0.26`).

**Live Interactive Docs:** https://unix-in.github.io/lavalink.blood/  
**Author:** Ronkit Roy

---

## Why `lavalink.blood`?

Most Lavalink libraries in other ecosystems force you to trade off between features—some have good REST wrappers but no queue engine, others have queues but no multi-node failover, and most are painful to unit-test without spinning up a real Lavalink server.

`lavalink.blood` is built to cover every layer cleanly out of the box:

- **Full Lavalink v4 Protocol:** Complete REST v4 coverage (`/version`, `/v4/info`, `/v4/stats`, `/v4/loadtracks`, `/v4/decodetrack`, `/v4/decodetracks`, `/v4/sessions/{id}/players`, `/v4/sessions/{id}`) plus zero-copy `std.json.Cursor` Gateway event parsing (`Ready`, `PlayerUpdate`, `Stats`, `TrackStart`, `TrackEnd`, `TrackException`, `TrackStuck`, `WebSocketClosed`) with automatic `Session-Id` resume headers.
- **Built-In Multi-Node Load Balancing & Failover (`NodePool`):** Scores nodes using weighted CPU, player count, nulled frames, and frame deficit penalties so new guilds always route to the healthiest node and failed nodes fail over in one call.
- **Complete Guild Queue Engine (`TrackQueue`):** Supports `LoopMode.None`, `LoopMode.Track`, and `LoopMode.Queue`, playback history (`previous`), `enqueue_front`, bounds-checked `move_track` / `remove_at`, deterministic Fisher-Yates `shuffle(seed)`, `dedupe()`, and `total_duration_ms()`.
- **Validated Audio Filters & Presets (`Filters`):** Range-checked Volume (`0.0..=5.0`), 15-band Equalizer (`0..=14`, `-0.25..=1.0`), Timescale, Karaoke, Tremolo, Vibrato, 8D Rotation, Distortion, ChannelMix, and LowPass—plus ready-to-use `nightcore()`, `bass_boost()`, and `eight_d()` presets.
- **Zero-Socket Testing via Blood Effects:** All network I/O goes through the `lavalink.LavalinkTransport` service, so your bot's music logic can be tested deterministically in-memory using `provide { MockTransport }`.

---

## Installation

Add `lavalink.blood` from GitHub:

```bash
blood pkg add github:unix-in/lavalink.blood@v0.1.1
blood pkg lock
```

---

## Quick Start (One-Line Bot Manager)

```blood
pub fn music_bot_example(bot_id: str, guild_id: str, user_id: str)
    needs { lavalink.LavalinkTransport }
    fails { lavalink.LavalinkError }
{
    let mgr = lavalink.LavalinkManager.new()
    mgr.add_node("primary", lavalink.NodeConfig.new("127.0.0.1", 2333, "youshallnotpass", bot_id, false)?)?

    // Resolves track/playlist/search, routes guild to best node, and starts playback if idle
    match mgr.play(guild_id, "ytsearch:daft punk", user_id)? {
        .Started(track) => { /* Now playing: track.display_title() (track.formatted_duration()) */ },
        .Queued(track) => { /* Added to queue */ },
        .PlaylistQueued { name, count, .. } => { /* Queued count tracks from name */ },
        .NoMatches => {},
    }

    // Fluent audio filters
    let _ = mgr.apply_filters(guild_id, lavalink.Filters.empty().with_volume(1.25).with_rotation(0.2))?
}
```

### Multi-Node Load Balancing & Failover

```blood
let pool = lavalink.NodePool.new()
pool.add_node("us-east", cfg_us)?
pool.add_node("eu-west", cfg_eu)?

let node_name = pool.route_guild("123456789012345678")?
let backup = pool.failover_guild("123456789012345678", node_name)?
```

---

## Documentation

- **Interactive Web Docs:** https://unix-in.github.io/lavalink.blood/
- **Architecture Guide:** [docs/architecture.md](docs/architecture.md)
- **API Reference:** [docs/api-reference.md](docs/api-reference.md)

## Verification

```bash
blood check
blood test --engine vm
```
