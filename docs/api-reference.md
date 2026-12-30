# API Reference

## `NodeConfig`
- `NodeConfig.new(host, port, password, user_id, secure) -> NodeConfig fails { LavalinkError }`
- `cfg.rest_base_url() -> str`
- `cfg.ws_url() -> str`

## `RestClient`
- `rest.get_version() -> str`
- `rest.get_info() -> Info`
- `rest.get_stats() -> Stats`
- `rest.load_tracks(identifier) -> LoadResult`
- `rest.search_yt(query)` / `search_ytm(query)` / `search_sc(query)`
- `rest.decode_track(encoded)` / `rest.decode_tracks(encoded_list)`
- `rest.get_players(session_id)` / `rest.get_player(session_id, guild_id)`
- `rest.update_player(session_id, guild_id, no_replace, request) -> Player`
- `rest.destroy_player(session_id, guild_id)`
- `rest.update_session(session_id, request) -> Session`

## `LavalinkClient`
- `client.connect()` / `client.disconnect()`
- `client.resolve_and_enqueue(guild_id, identifier, requester_id) -> u64`
- `client.enqueue(guild_id, track, requester_id)`
- `client.play_next(guild_id)` / `client.skip(guild_id)` / `client.stop(guild_id)`
- `client.set_paused(guild_id, paused)` / `client.set_volume(guild_id, volume)` / `client.seek(guild_id, position_ms)`
- `client.set_filters(guild_id, filters)`
- `client.on_voice_state_update(...)` / `client.on_voice_server_update(...)`
- `client.handle_event(event)`
- `client.guild_state(guild_id) -> GuildState`

## `NodePool`
- `NodePool.new() -> NodePool`
- `pool.add_node(name, config)`
- `pool.update_stats(name, stats)`
- `pool.set_status(name, status)`
- `pool.best_node() -> str`
- `pool.route_guild(guild_id) -> str`
- `pool.failover_guild(guild_id, failed_node) -> str`
