# lavalink.blood

An industry-grade **Lavalink v4** client library for the [Blood](https://blood-lang.org) programming language (`v0.0.26`), designed for Discord music and audio bots.

Author: **Ronkit Roy**

## Features

- **Full Lavalink v4 REST API** (`/version`, `/v4/info`, `/v4/stats`, `/v4/loadtracks`, `/v4/decodetrack`, `/v4/decodetracks`, `/v4/sessions/{id}/players`, `/v4/sessions/{id}/players/{guildId}`, `/v4/sessions/{id}`)
- **Gateway WebSocket & Session Resuming** (`Ready`, `PlayerUpdate`, `Stats`, `WebSocketClosed`, `TrackStart`, `TrackEnd`, `TrackException`, `TrackStuck`) with exponential backoff
- **Audio Filter Presets & Validation** (Volume, 15-band Equalizer, Karaoke, Timescale, Tremolo, Vibrato, Rotation, Distortion, ChannelMix, LowPass) with range validation
- **Per-Guild Queue & Loop Engine** (`LoopMode.None`, `LoopMode.Track`, `LoopMode.Queue`, track history, `enqueue_front`, `remove_at`, `move_track`, auto-advance on `TrackEnd`)
- **Service-Based Transport Abstraction** (`lavalink.LavalinkTransport` service) for socket-free in-memory testing via `provide { ... }`

## Installation

Add `lavalink` from GitHub to your Blood project:

```bash
blood pkg add github:<your-username>/lavalink.blood@v0.1.0
blood pkg lock
```

## Quick Start

```blood
pub fn enqueue_song(bot_user_id: str) needs { lavalink.LavalinkTransport } fails { lavalink.LavalinkError } {
    let cfg = lavalink.NodeConfig.new("127.0.0.1", 2333, "youshallnotpass", bot_user_id, false)?
    let client = lavalink.LavalinkClient.new(cfg)

    let result = client.rest().search_yt("never gonna give you up")?
    match result {
        .SearchResult(tracks) => {
            if tracks.get_cloned(0) is .Some(first) {
                client.enqueue("123456789012345678", first, "987654321098765432")
            }
        },
        _ => {},
    }
}
```

## Verification

```bash
blood check
blood test --engine vm
```
