# M182 Enshrouded 1.0 mods - development notes

Repo: CarlosMonroy182/EML-Temporary-Fix-Enshrouded-1.0, branch `m182-native-layer`. Only this repo is used; never the upstream Brabb3l repo.

## Layout
- `eml-fork/` - fork of EML (dbghelp.dll proxy mod loader) patched for 1.0. `crates/mod-loader-runtime/src/native/` is the M182 native layer (Rust, built into `dbghelp.dll`). `native-layer/src/` is an identical copy kept for reading and tests; keep both in sync.
- `spawner-panel/` - egui admin panel, built as `M182_Panel.dll` (cdylib, opened with Insert in game). Source language is Spanish. `tools/localize.py` + `tools/i18n_en.py` rewrite string literals to English at build time.
- `spawner-mods/` - Lua mods: `m182_spawn_variants` (creature/item lists export) and `zz_m182_item_stats` (applies stats, levels, balance from `m182_data.lua`).
- `release-package/{Cliente,Servidor}` - json files shipped in the zips. `release-package/text/{es,en}` - LEEME/README texts.
- `dev-tools/native-tests` - Linux test harness for the native layer.
- `.github/workflows/build-admin-panel.yml` - builds panel (ES and EN), native `dbghelp.dll`, packages and publishes release `admin-pannel-latest` with `M182_Cliente_ES.zip`, `M182_Servidor_ES.zip`, `M182_Client_EN.zip`, `M182_Server_EN.zip`, `M182_PvP_Nexus.zip`. Also `M182_Nexus_Client.zip`, `M182_Nexus_Server.zip` (public, no key).

## Panel <-> game protocol
- Panel and DLL talk through files in the game folder (`m182_powers.json`, `m182_zones.json`, `m182_teams.json`, `m182_spawners.json`, `m182_player.json`, `m182_online.json`) and logs `m182_panel.log`, `m182_spawner.log`.
- Against a dedicated server the panel types `!m182 <key> ...` into the game chat; the server hides these messages. Key: `remote_key` (client `m182_native.json`) = `chat_key` (server).
- Zones, teams, spawns, PvP live on the server and apply in seconds. Item stats, levels, balance and free skills are written to `mods/zz_m182_item_stats/src/m182_data.lua` and applied only when the server starts.
- Spawner states are Spanish protocol strings (`vivo`, `creando`, `esperando para reaparecer`, `esperando el mundo`): never translate them.
- Chat client id -> entity `(client & 0x3f)+1`.
- Visitor restriction (protected bases): the server permission getter is hooked (signature `PLAYER_PERMISSIONS`); visitors lose bits 2|4|8|0x10. Log lines: `permissions hooked`, `is a visitor now`.

## Removed on purpose
Unique weapon copies (custom item pools) and panel teleport / map travel were removed. A distinct weapon is made by changing item level. Old files `m182_custom.txt`, `m182_custom_items.csv`, `m182_custom.skipped`, `m182_custom.running` are no longer used.

## Tests
- Native: `cd dev-tools/native-tests && python3 sync.py && cd linuxtest && cargo test --offline -- --test-threads=1` (sync.py generates `linuxtest/src/native` from `native-layer/src`; run it after every native change).
- Panel: `cd spawner-panel && cargo test --offline --features linux-preview --lib -- --test-threads=1`.
- English check: `python3 spawner-panel/tools/localize.py spawner-panel/src <out>/src`, copy Cargo.toml, Cargo.lock and assets next to it, run the same panel tests there. The script fails if a Spanish literal is left untranslated or a table entry is unused. New UI text needs an entry in `tools/i18n_en.py`.
- `shipped_baseline_mod_matches_the_generator` checks `spawner-mods/zz_m182_item_stats/src/mod.lua` equals the generator output; regenerate with `M182_WRITE_BASELINE=<dir>`.

## Release
1. Run the tests above. 2. Commit and `git push origin HEAD:m182-native-layer`. 3. Wait for the workflow, then download the zips from `https://github.com/CarlosMonroy182/EML-Temporary-Fix-Enshrouded-1.0/releases/download/admin-pannel-latest/<name>.zip`. 4. Deliver the four zips. The zips do not contain the user's item data (`m182_data.lua`, `m182_item_stats.json`).

## Not confirmed in the real game
Chest/building block for visitors, safe zone entry cue, solo-player roster by Steam name. Ask for `m182_spawner.log` (server) and the EML log when something fails.

## Mode detection (hosting vs connected)
- `m182_mode.json` {"hosting":bool} decides whether the panel applies commands locally or types them into the chat. A game that first loaded its own world and then joined a server kept the old server manager (the client manager address is reused, so the "client manager changed" check never fired) and stayed on hosting=true: commands were applied locally, nothing reached the chat. `check_hosted_world()` (1 Hz) now forgets the hosted world once its player cannot be read for 10 checks while a client manager exists. Symptom in logs: "spawn requested from the panel" with no "chat:" lines on the server and no "mode: connected to a remote server" on the client.
- Spawner changes travel as `m182_spawner_op.json` ({"add":row}/{"rm":id}/{"set":[rows]}, short keys i,t,p,l,c,h,d,r,w) merged by the server into m182_spawners.json.

## Chat typing leaks (keys reaching the game as hotkeys)
- The panel types lines with real scan codes (the game ignores Unicode key events). If the Enter that opens the chat is not registered (game running slowly: sampled per frame), the hex text is read as hotkeys: `enshrouded.log` shows bursts of `[GameUi] Map Menu opened / Entered Journal / opened Backpack` at the time of each send. Healthy sends leave one `[input] closeVirtualKeyboard` + `toggleHudScreen to InGame` per line, ~0.5 s apart; the first one comes ~1.0 s after `Window became active`, ~1.3 s when the game lags.
- Mitigation: the opening key is held (`typing_hold_ms`, default 120 ms) and the chat gets 300 ms to open; each line is confirmed by a new `closeVirtualKeyboard` in `enshrouded.log` (`LogAcks`). Once one confirmation was seen in the session, a missing one stops the job (no retry, `[stop]` marker) instead of typing on. If no confirmation ever shows, the check switches itself off.
- Not solved at the root: there is no way to see that the chat is open before typing. A real fix would be calling the game's chat enqueue from the client's native layer (needs the context pointer of a genuine call).


## Own character on a remote server (client side)

A game connected to a dedicated server sees every player's character. The creation hook used to take the first player entity it saw (usually the server's oldest player) as "me", so `m182_player.json`, "Create where I am" for zones/spawners/places and the distance notes used another player's position. Evidence: the client's logged position equalled the server's position of the first player to two decimals at the same moment.

Fix: entity numbers are shared between server and client. The panel reads the server's player list (`m182_online.json`), finds this account by Steam id (or by unique name) and writes `m182_self.json` (`{"entity":N}`). The native layer (`apply_own_character`) switches `CLIENT_PLAYER_ID` to that entity once the client world has its record, ignores the file if it is older than the process, and `after()` stops overwriting it until the client manager changes. Log line: `client: this game's character is entity N`.

### Position comes from the server

The server's player-list answer now ends with ` ^<entity>@x,y,z`: the entity of whoever asked (chat client `(n & 0x3f) + 1`) and its position as the server sees it. The client writes it to `m182_online.json` as `"me"`. "Create where I am" (zones) and "Save my position" (places) ask for a fresh list and use that position (`App::ask_here`), falling back to the game's own position only when the server did not send one. The same `me.n` is what the panel writes to `m182_self.json`. The panel log has a `position check:` line comparing both positions.

## Every dbghelp.dll build must keep
- the EML 0.2.0 loader fixes (commit e36ae2f: no crash/errors on close; markers "KFCWriter is no longer available", "Failed to apply resource")
- the M182 VFX module.
The CI step "Guard - dbghelp.dll must keep EML 0.2.0 loader fixes and the M182 VFX" fails the build if a marker is missing.

## Caps Lock on the panel user's PC (GPortal client report, Nov 3, confirmed fixed in the game)
- Symptom: after some minutes every panel line is rejected with `chat: client N used a wrong key`, then `ignored (too many wrong keys)`; nothing works (items, teams, chests), though zones already applied keep working. Keys in both m182_native.json files were identical and the server config was not reloaded in between.
- Cause: the panel types real scan codes with Shift taken from `VkKeyScanW`; with Caps Lock on, every letter arrives with its case flipped. The prefix (`!M182`) and command names are compared ignoring case, the key is not, so only the key fails.
- Fix: the panel inverts Shift for letters when Caps Lock is on (`caps_lock_on()` in os_windows.rs); the server also accepts a line whose key matches with all letters flipped and flips the whole line back (log suffix `[typed with Caps Lock on: letters flipped back]`). The wrong-key log line now gives the received length and matching prefix length without revealing the key.

## Panel thinks the server has a file it rejected (Nov 3, confirmed)
- `m182_sent.json` records a file as delivered once the game confirms the chat lines left, even if the server rejected them (wrong key, lockout). The panel then skips that file ("skipped ...: the server already has this exact content") and the server keeps the old copy.
- Symptom seen: zone saved before its team existed (`0 owned bases`, `visitors=[]` for everyone) although the panel shows the zone with an owner team and "Base protegida".
- Fix for the user: "Reenviar todo" / "Resend all" (forgets the record and sends powers, zones, teams, spawners, item data). Check `zones: N active (.., 1 owned bases)` and `is a visitor now` in the server log.
- Not changed in code: zones/teams are not resent automatically on join (the server is the source of truth for teams changed by chat while the admin is away, and the same key is used on more than one server).

## M182 Building (mods/m182_diag_build): doors and stations (Nov 3, confirmed)
- Doors and crafting stations get an `InteractionLock` copied from `WaterDrain_ground_base_PLAYER`. That donor requires `CanEditBase`, so server groups with `canEditBase: false` (GPortal client group "Miembro") lost doors and stations everywhere, not only in protected bases.
- Now every inserted lock is retargeted to `requiredPermission = {"CanAccessInventories"}` (config key `door_lock_permission`), the same permission chests use. Visitors of a protected base lose it through the permission hook (bits 2|4|8|0x10), team members and other groups keep it.
- PlayerPermissions bits (from the game's types.json): CanKickBan 1, CanAccessInventories 2, CanEditBase 4, CanEditWorld 8, CanExtendBase 0x10, CanReceiveEXP 0x20.
- Doors covered: the 23 `*Door*Crafted*` templates plus every template placed from the building menu whose name has door/gate/portcullis (not frames). World doors are not touched.
- EML log lines: `door and station lock needs CanAccessInventories (lock source had {CanEditBase}, now {CanEditBase}; N locks changed ...)`, `doors added from the building menu: ...`, `door pieces without an open/close interaction (unchanged): ...`. If the source ever reads "now {CanAccessInventories}", the lock is shared and the water drain changed too.
- Delivery for customers that already have the mod: only `mods/m182_diag_build/src/mod.lua` (never the config file), then restart the server.

## GPortal hosting
- GPortal runs the server natively on Windows (`D:\home\sid_...\enshrouded`), unlike Dathost (Wine). Same files and install steps; server groups and passwords live in `enshrouded_server.json` (`userGroups` with canKickBan/canAccessInventories/canEditWorld/canEditBase/canExtendBase).

## Character guard (server, Midnight Rain lock) - findings Nov 5
- Stage 1 (`guard.rs`, `m182_guard.json` {"mode":"observe"}) works on the current server build: `SAVE_DESERIALIZE` is unique in enshrouded_server.exe (absent from the client exe); upload object still `+0x110` blob ptr, `+0x118` length.
- The uploaded blob is `0x01` + a zstd frame. Decompressed it starts `00 <u32> "S2BH" 02 00 00 00 ...`. The `character` id printed by stage 1 (bytes 0xC..0x1C of the compressed blob) is not a real id.
- After five 1.0f floats (around offset 0x4D of the decompressed data): u32 level, u32 XP, u32 unknown (stays equal between sessions). Seen: level 22 with XP 3946 -> 4496 -> 4741 over three joins of the same character.
- Inventory items appear as plain u32 item ids (same ids as `vfx_items.csv`); spells are 11 bytes apart, weapons 24, so records are variable length.

## Sending chat from code (chat_inject, build 1267041)

The panel no longer has to type into the game. Findings (enshrouded.exe RVAs):

- `0xeb1220` is the game's "queue a chat line to send": `(out, queue, kind, &{ptr,len<=0x400}, tag1, tag2)`. It is what the
  typed chat box ends up calling (through the command dispatcher at `0x85c81a`). It appends to the list at `queue+0x208`.
  `CHAT_ENQUEUE` (`0xe6e1c0`) is the *receive* side (list at `queue+0x1c0`) of the same queue object.
- `0x871ef0` is the per-frame sender: it pops `queue+0x208` through `0xe86ce0`, encodes a `ChatMessageClientMessage`
  (`0x11f6420`) and releases the entry with `0xea79a0`. Its object holds the queue at `+0xf8`. Everything above runs on the
  game thread, as does the `filter_permissions` hook, so the call is made from that hook (`outbox::pump`).
- `outbox.rs`: `flush_seen` (lean hook on the per-frame sender, two stores) keeps the queue pointer and the time of the last
  frame; lines are only queued when that is < 1.5 s old. `m182_chat_out.ready` holds `1` while that is true. The panel's
  `InjectTypist` writes `m182_chat_out.txt` when ready and falls back to the keyboard typist otherwise.
- Signatures: `CHAT_SEND` (48 bytes, unique) and `WATCH_FLUSH`. Direct call, no hook on the send function itself.

## Shield / god mode cost

A failed record lookup walks all 640 component slots. On a game client the server owns the health record, so the
shield did that every 4 ms. `spawner.rs` now remembers misses per (manager, entity, record) with a wait that doubles up to 8 s
(`MISSING`), scans through the cached archetype shapes (`component_quick`), and when nothing can be protected the power loop
polls every 50 ms instead of every 4 ms (`SHIELD_IDLE`).

## Panel answers (player list, teams) without chat noise

- The server answers `[M182#n] ...` / `[M182T#n] ...` by rewriting the asker's message. `patch.rs::send_to_asker_only` now queues it
  itself and then marks the queue entry as delivered for every peer but the asker (`entry+0x20` bit mask, per-peer byte counters at
  `queue+0x14+12*peer`, peer = `client & 0x3f`), so other players never receive it.
- A game connected to a server (`chat_key` empty, `chat_inject` on) swallows those lines in `hook_chat` (`take_server_reply`) and writes
  `m182_online.json` / `m182_teams_live.json` directly. The old memory scan (`scan_request`) is skipped then; it stays as the fallback.
- `roster_line` lists the player table only (connected players); tracked entities are used only while the table is empty.
- `power_tick` logs `slow power tick: N ms (part ...)` when a tick takes >= 250 ms.

## Shared server state (several admins, one truth)

The server is the source of truth for zones, places, spawners, teams and raid templates. A panel on a clean install learns all of it
by asking, and stays current without polling.

- Topics (`native/shared.rs::Topic`): `zones places spawners teams templates` (shared) and `status` (on demand only). Each has a
  content-hash revision (FNV folded to 8 hex). The teams revision covers the panel definition and the in-game join/leave file
  (`m182_members.json`), so a leader inviting or kicking in the game changes it.
- Commands after the key check: `rev <seq>` returns `[M182R#seq] z= p= s= t= r=`; `pull <seq> <topic>` returns the topic as
  `[M182S#seq topic i/n hash] chunk` lines (envelope `{"topic","hash","data"}` -> deflate -> base64url, 600 chars per line).
  Both reach only the asker (`send_lines_to_asker`, queue-entry mask narrowing). The client hook swallows them and writes
  `m182_remote_rev.json` / `m182_remote_<topic>.json`.
- Writes are per-item ops through `m182_state_op.json`: `{"t":topic,"add":[],"up":[],"rm":[names]}`. `add` never replaces an existing
  different item (it is reported as taken), `up` upserts, `rm` is by name. Limits: 500 zones/places, 100 teams, 60 templates.
  Full-file writes of the shared files are still accepted (older panels) and count as a change.
- Teams are `panel definition + in-game overlay`; moved people get a `touched` counter assigned by the server so the later change wins;
  a person belongs to one team.
- Push: `note_change()` sets a flag when a state op, legacy write, spawner op or invite change happens; after the command is handled
  `tell_other_panels` sends the rev line to registered panels only (clients that proved the key in the last 12 min, identity still
  matching the table slot, never the author). No timer, no scan.
- Panel (`spawner-panel/src/shared.rs`): keeps the last server snapshot per topic, diffs local edits against it and sends only the
  differences. Nothing is sent before the first snapshot (this removed the path where a stale or wrong-profile team file was pushed:
  the "Admin MD" team of another profile). A 240 s safety rev check covers lost lines; `status` is pulled only while the spawner
  list is visible. In remote view the lists come from the server and local profile files are not written; leaving the server
  reloads the local files. "Subir mi perfil al servidor" uploads the active profile once (create-only).
- Tests: `dev-tools/native-tests/linuxtest/tests/shared_state.rs` (clean install learns everything, wrong key, split ops),
  `reply.rs` (multi-panel narrowing), `panel_protocol.rs`; panel: `cargo test --offline --lib -- --test-threads=1`.
- Not verifiable without the real game: delivery of pushes to several panels through the narrowed mask and long multi-line replies
  against the chat queue limits. The panel retries after 25 s (3 tries). Ask for `m182_spawner.log` (server) and the panel log.
- `power_tick` has 13 stage marks to find the cause of the multi-second "requests" stalls in the next logs.
- A game that hosts the world and also runs the panel (`inject_on` and the asker is peer 0) never receives its own answers through the chat
  (`is_remote_client()` is false there), so `patch.rs::accept_reply` reads those lines directly, for the asker's `rev`/`pull` answers and for
  pushes to the local panel. Other admins connected to that host still get theirs through the narrowed chat entry.
- Panel server strip: three fixed-height rows (status + "Reenviar todo", "Sincronizar" + sync message, upload hint) with truncated
  labels, so the layout does not move with the message length.
- `m182_mode.json` is rewritten until it succeeds (a failed rename used to leave the previous session's `false` for a hosting game, which made
  the panel treat its own hosted world as a remote server). The local panel also gets player-list and team answers directly (`accept_reply`).
- The panel logs every shared-state event (`shared: ... arrived / asked again / no answer`) in `m182_panel.log`; the header line is red when
  the server has not answered for 15 s or a topic ran out of tries.
- Compatibility: a panel whose server never answers `pull` (older `dbghelp.dll`) falls back to the classic behaviour after 3 tries
  (`shared::legacy()`: local lists, whole-file sends, live teams through the old scan) and probes with `rev` every 5 minutes; the header says in red
  that the server needs the new `dbghelp.dll`.
- `outbox::poll` (reads `m182_chat_out.txt`, writes `m182_chat_out.ready`) runs on its own `m182-outbox` thread. The client log showed
  `slow power tick ... (chat file 3-7 s)` there (a slow disk operation), which delayed spawn orders; the power loop no longer waits for it.

## Clients read the server's answers from memory until the chat hook proves itself

- `patch::replies_read_by_hook()` is true only after `take_server_reply` has really read an answer (`HOOK_TAKEN`). Before that, a client
  that is connected to a server keeps the old memory search for the player list and teams (`scan_request`), exactly as before the hook existed.
- Shared state (`rev` / `pull`): `outbox::pump` tells `spawner::expect_shared_reply(seq)` which request it just sent; `scan_shared_replies`
  (thread `m182-replies`) looks for `[M182R#seq` / `[M182S#seq` lines in memory every 400 ms for at most 14 s per request, feeds them to the
  same receivers as the hook, and stops as soon as the answer is complete. Idle clients run nothing. The log says how many answers were
  read, or that none appeared (server without this version).

## A dedicated server has no local panel

`patch::is_local_panel` (answers read in-process instead of queued to the chat) requires an empty chat key. A dedicated server always has
a chat key, and its first connected player (client 64, peer 0) is a remote panel; treating that player as local made the server consume its
own answers and nothing reached the client.

## Private answers fall back to the open chat

The per-peer narrowing of an answer (`narrow_last_entry_to`) was never confirmed to reach the asker on a real dedicated server: the server
logged "sent" and the client received nothing. `outbox` now remembers the requests (`rev`, `pull`, `players`, `teams`) it sends; if no
answer arrives within 8 s (`ANSWERED` is set by `accept_reply`, `store_roster`, `store_teams` and the memory search) it sends them again with
a trailing `open`, and every later request carries it. The server (`chat::take_open`) then answers the way it did before the narrowing:
to the whole chat for the player list and teams, unnarrowed lines for shared state. The server logs the first three narrowing attempts
(`chat: private answer for peer(s) ...`) with the active peers and the entry header, to find out why the private path fails.

## Gather call site on the dedicated server (Nov 6)
`hook_pay_costs` lets administrators build for free but the mining/gather call must reach the game untouched. The old check compared the caller with a client-only offset, so on `enshrouded_server.exe` mining paid nothing out. `is_gather_site` now recognises the call by the bytes around it (`GATHER_BEFORE` / `GATHER_AFTER`, unique in both executables) and caches the verdict per caller address.

## Cleanup of diagnostics (Nov 6)
Removed: `perf.rs` and the per-minute performance line, the slow-tick marks, the loot container reports and `m182-loot-report` thread, the pickup watch thread, the "chat seen", "player table", "entity definition looks like a player / shares x%" and narrowing diagnostics. Failure logs stay.

## Divine aura (Nov 6)
`aura` in the powers file (panel: Admin del jugador, checkbox "Aura divina"). `divine.rs` creates one `Prop_Ancient_Teleporter_Effect_On` (the glow of the tower teleport platforms, also used for the market statues; no model, no damage) under the administrator once he has stood still for 10 s (moved less than 1 m, checked every 500 ms only while the aura is on) and removes it as soon as he moves, switches the aura off or leaves. It does not follow the player: the prop cannot be glued to him and moving it every tick did not look right. Removal: writing Health=0 does NOT destroy this prop (no LifeTime, not destructible by health). The Lua mod `spawner-mods/m182_divine` adds a `keen::ecs::LifeTime` part (copied from template eee801de...) to the glow template with a huge lifetime and `enforceDestroy`, so the market statue lights are unchanged; the native layer creates the glow with `create_expiring` (600 s, enforceDestroy) and `spawner::expire_entity` writes lifeTime=1, endOfLife=1, enforceDestroy=1 into the entity's stride-24 LifeTime slot (found by the known lifetime values, index cached), so the game destroys it and replicates the removal. A glow is renewed after 540 s while the admin stays still. `divine::check_leaving` logs `ERROR` when a glow is still there 3 s after being expired or has no LifeTime (mod missing on the server/host). Creation happens in `spawner::before` (`divine::run_orders`). Spots of live glows are kept in `m182_divine_lights.json`; `divine::sweep` expires glows that load from the save near those spots and never touches other glows such as market statues. Nothing runs while no aura is on. `VFX_Teleport_Entity` and `VFX_Preview_Enemy_Mage_Teleport` were tried first: they gave only a dust column. The mod must be present on the dedicated server and on the PC that hosts.
- Nov 7 test on Midnight Rain (observe build): the server keeps serialized S2BH copies of each connected character in its own memory and rewrites them while the player plays (level 45/XP 11345 changed to 46/150 at the in-game level up). The next upload of that character matched the server copy, so the "state at exit" can be taken from the server's own serialization: next step is to hook the code that writes those copies (event driven, no polling) instead of the 10 s observe watch.
- Stable character id: the 16 bytes after `S2BH 02000000 0900 0500 000000 <flag>` (decompressed upload offset ~0x13). Same value for the same character across sessions and across servers (Aincrad Nov 5 and Midnight Rain Nov 7); different per slot. In memory the copies are preceded by a header whose u64 at -0x10 is the payload size (0x384a seen).

## Character guard, stage 2: server copies (Nov 7)
- `enshrouded_server.exe` save2 protocol (RVAs of the Nov 5 server build): `0x7144a0` receives a client message and finds the player object (`mgr + 0x56cf0 + (client & 0x3f) * 8`); `0x713f60` handles the character upload (checks the total size, an FNV-1a of the reassembled blob, then calls `0x714540` = `SAVE_DESERIALIZE`, logs "Failed to read client savegame" on error and stores the error in the player object at `+0x144`). Player object: `+8` number, `+0xc` save state (2 reading, 4 final save sent, 5 final save acknowledged), `+0x110` blob ptr / `+0x118` length.
- `0x733bf0` = `setPlayerSave(slot, &{data, size}, state, player)`: the server's own update of the copy it keeps while the player plays (it ignores new saves once state is 5). `0x73b2ac` logs "Server sent final client save" and sets state 4. Signature `SAVE_SET`, 16 bytes displaced.
- `guard.rs` (mode "observe" in `m182_guard.json`, nothing blocked, no timers): `probe` runs on every upload and compares the uploaded character (from its `S2BH` tag on) with the last copy the server kept; `on_set_save` keeps that copy per character id (`m182_guard/copy_<id>.bin`, written at most every 20 s and always at the final save, so it survives a restart). `m182_guard/guard.log` gets `join: ... identical to the server copy` or `differs ... first at byte N, K bytes differ ... around it upload X vs copy Y`, and `server copy: ...` when level/xp change or at the final save. The character id is read at `S2BH + 16`; the header hex is logged to confirm it.
- Next: read those logs from a real session to see how much a returning character differs from the server copy by itself, then decide the rule (identical copy, or progress not above the copy) and how to reject: make the upload read fail so the game takes its own "Failed to read client savegame" path.

### Guard, server copy hook diagnostics (Nov 7)
`0x733bf0` has no direct callers in the exe (it is reached indirectly), and the first observe build logged nothing from it. The hook now logs its first 12 calls ("save call N: slot player, state, span, blob size, first bytes") and accepts a span as {ptr,size}, {size,ptr} or {begin,end}. Per-player tick is `0x73ad80` (called from `0x73b426`): while playing it re-sends the server copy to the client every 5 s when the version counter at player+0x10 differs from the last sent one at +0xfc.

Result of the second observe test (Nov 7): `0x733bf0` never ran while playing (no "save call" lines). The server's authoritative copy is the final save it sends to the client when a player leaves: inside `0x73ad80`, chunks of 0x2bc bytes of the buffer at player+0x110 (length +0x118, hash +0x104, offset +0x108). The guard now hooks the first chunk (signature `FINAL_CHUNK`, mid-function stub that passes rbx and r13) and stores that blob as the server copy. Dumps show that a character that was not touched differs by about 5 bytes (counters) between two joins, so the comparison must be semantic or tolerate a few bytes.

Third observe test (Nov 7): the server's autosave to the client ("final save", every 30 s while playing) is the first ~1.5 KB of the character (header, level, XP, progress; unpacked 1530 bytes, the last 5 are a trailer) and it is a byte-exact prefix of what the client uploads at its next join. The remaining ~37 KB (items etc.) are not tracked by the server there. Bytes 512..548 are a clock block that changes with every save. Observe rules now logged on every join: progress (upload must equal the copy outside the clock block; "WOULD REJECT ... at byte N") and one character per account (`m182_guard/accounts.txt`, platform id from the player object via `roster::guess_id`). Nothing is blocked yet; enforcement needs more characters tested and the rejection path (make the game's own "Failed to read client savegame" fire).

Fourth observe test (Nov 8, several accounts and characters): the player object does not hold the platform id; the server's player table does (`table::entries()`, `client` == player number), so the account rule resolves it there (and again on the next save when the slot is not filled yet). The byte-exact prefix rule was too strict: every save stamps time counters at scattered offsets (52..54, 180..184, 211..225, ...), and the part of the character that changes when the inventory changes (records inserted/deleted around 168, 1427, 3871) is mostly outside the 0.2-1.5 KB the server copy covers. The progress rule is now semantic (level, XP, next); the inventory cannot be judged from this blob.

Inventory snapshot (Nov 8): the server's world holds each player's inventory (player entity `InventorySetup` 0x54 bytes -> page entities with `Inventory` 0x60 bytes of eight {item, count, instance} stacks; same layout the market uses). `spawner::inventory_items(entity)` reads it. The guard stores it per character (`m182_guard/inv_<id>.txt`, summed per item) with every save the server sends, and on the first save of a session compares it with the one stored when the character last left: "inventory: WOULD REJECT ... +item xN, -item xM". Observe only.

Account id (Nov 8): the Dathost server's player table has no Steam id; each slot keeps a 32-byte value at offset 72 that is identical in every session of the same account (`uid:<hex>`), used as the account key when no Steam id is found. Verify with a second account. Final version TODO (requested): drop every observation log line (join, final save, server copy, inventory snapshot, raw dumps, slot dump); keep only rejections, shown red.

## Guard final test phase (build 9)
- Observation removed. `m182_guard.json`: `mode` off|observe|enforce, `admins_exempt` (kick/ban permission in the slot), `one_character_per_account`, `new_character_max_level`, `verbose`. Allow list: `m182_guard_allow.txt` (account value or character id per line, read at every join).
- Rejection: `probe` (upload hook) zeroes the zstd magic of the uploaded blob in place, so the game's own deserialization fails and takes the "Failed to read client savegame" path. Not yet verified on a live server.
- Rules at upload: allow list, admin, one character per account (account = slot bytes 72..80 + 96..104; fail-open when missing or when two online players share it), then level/xp/next + plain item stacks (chain parsing of the first len(copy)-5 bytes) must equal one of the last 3 server copies; a new character may be capped by level.
- Server copies come from the FINAL_CHUNK hook (every ~30 s); stored in `m182_guard/held_<id>.bin`. Known risk: progress made after the last autosave before leaving may be refused (add to allow list or use observe).
- SAVE_SET hook, ECS inventory read and raw dumps were dropped.

## Protected objects per zone (Nov 13, not yet confirmed in the real game)
- Zone flag `shield` (panel: Zones, checkbox "Objetos protegidos"). `native/shield.rs`. Nobody breaks what is built with the hammer inside the zone; the dismantle hammer is not affected (`player_building_dismantle` reads `BuildingPickUpEvent`, not `Destructible`/`Health`).
- Why the x40/x120 multiplier never showed: (1) at world load the zones were not known yet (they were read at the first player, 151 s into the log), so objects were only looked at by a later sweep; (2) in the sweep the objects of the base had `Destructible` with 0 bytes per object (log: "break-threshold component is 0 bytes, expected 2": the value is shared by the template, nothing per object to multiply) or no `Destructible`/`Health` at all ("nothing to break"); (3) the failure and "nothing to break" log budgets were used up in that sweep, so the placements that followed failed silently; no "reinforced" line followed them.
- Mechanism: an object created or loaded inside the zone gets two components added to the creation request: `DisableDestructible` (`0xd1696237`, 1 byte, tooltip "Toggle Destructible Behavior off", dynamic, not saved) and `CombatFlags` with `immune` (`0x8cf98906`, 12 bytes; `CombatFlags` is in the component list of `impact_hit_conclusion`). Both only if the request table (`*(manager)+0x88`) lists them, else one ERROR line. `m182_shield.json` `{"disable": false}` / `{"immune": false}` switch either off.
- Static findings: `DisableDestructible` is named by two systems only (`debug_god_mode_health`, `add_destructible_on_loot`, which removes it after a loot node is emptied); `impact_hit_conclusion` does not name it, so that it stops the destroy step is inferred from the tooltip and the loot system, not proven. Nothing in the exe reads the hash by immediate except the two systems that add/remove it.
- Zones are read once at the first entity the game creates (`early`), so what loads with the world is already protected. Objects that already stand when the flag is switched on cannot get a component: they are logged `not protected: ...` and counted in the sweep summary; a server restart creates them again with the components.
- Reversal: `CombatFlags.immune` written by this module is set back to 0 for the entities it added (kept in memory) when the zone stops protecting; `DisableDestructible` cannot be removed from a live entity and disappears on restart (not saved). Numbers an earlier version multiplied (`n*40+39`, `n*120+117`, fixed codes) are divided back by the same marker rule.
- Built = the entity carries `UsedItem` whose item is a `BuildTool` item of `export/m182_items.csv`, and the template is in `export/m182_objects.csv` with `Destructible`. Animals, NPCs, tools and the like (`Skip` class) are never given the components.
- Log lines start with `object shield:`; budgets per reason. Summary of a sweep: protected, not protected yet (how many share their break threshold), back to normal, nothing to break.

## Base guardian (trial, Nov 13, not yet tried in the real game)
- Panel: Zones tab, for a zone with an owning team: creature, level, "Colocar guardián aquí" (the admin stands inside the zone). Request `m182_spawn.request` with `"guardian": "<zone>"`. `native/guardian.rs`; nothing runs unless a guardian was placed (hooks return at once through one atomic).
- Hostility: `isEnemy(pointers)` and `isFriend(options)` receive the address of each entity's `Faction` byte. The guardian gets faction 11 (`PlayerAlly`), which the game's rules already make hostile to every creature faction; for a pair with a player-group faction `guardian::relation` decides by the guardian's faction address: friend when `groups::team_of(other address)` is the owning team (`friends()` is the one place for allied teams), enemy otherwise (other teams, players without a team, administrators without a team). The values variants carry no address and are only counted.
- Leash: `EnemySettings` (68 bytes, hash `0x67fe5508`; `maxTargetDistanceToHomeZone` at +60, `leashLength` at +64, f32) is written once to 0.9 of the zone radius; the home position is the place of creation. Runtime copies are `DynamicPathFinder`/`DynamicPathWalker.leashCenter/leashLength`. Unproven: whether the game reads these from the entity and what their unit is; the log shows the values before and after.
- Not saved: the create request carries `DoNotSave` (`0x41e678ea`), so the entity should not survive a restart. A guardian that cannot be adopted is retired (health to zero).
- Entities move in memory; the group tick (existing, 200 ms) calls `guardian::refresh`, which finds the faction address again, puts the faction back if it changed and forgets guardians that are gone.
- Log lines start with `guardian:`; at most 24 relation lines (who asked, faction, team, hostile or friend, distance of the guardian from the zone center).

## Round 4 changes (Nov 13, not yet confirmed in the real game)

- Protected objects: see the section "Protected objects per zone"; the x40/x120 multipliers of this round were replaced by it.
- Guardian: one per zone (`register` replaces only that zone's guardian), cleaned up when its zone changes owner, is switched off or deleted (`zones_changed`, run on the zones reload). No periodic work: bookkeeping runs on the relation questions the game asks and on every 16th entity creation (`on_create`). The guardian is a friend of the owner team only through `friends()`; attack entities that copy faction 11 are registered as kin when the game asks about them next to the guardian. Outside its zone it names no targets, so the game's own AI sends it home. Guardian requests ignore `spawn_health`/`spawn_damage`.
- Altars: `Home_Base_FlameAltar` receives the donor `InteractionLock` like crafting stations (`altars_need_permission`, default true). It only bites inside a zone with "Base protegida" and an owning team.

## Lag and panel opening (Nov 13)
- Panel: the lists (creatures, items, wiki names, spawner log) load in the thread `m182-panel-load` started by `App::new`; the window shows "Cargando la lista…" until `receive_catalogs` (in `tick`) applies them. Icons are read from disk at most 6 per frame (`ICONS_PER_FRAME`). While the window is hidden and a server is configured, `Embedded::update` runs only `App::background` (the pumps in `tick`), no layout and no painting.
- Native: `powers_loop` no longer treats "zones are defined" as urgent (it kept the loop at 4-8 ms for ever); with only zones the pause is 16 ms. A god-mode client with the health hook not yet proven slept 1 ms, now 4 ms. The log says "resource lock: the hook has stopped health losses..." once the hook is proven.
- `spawner::log` writes each line with one `write_all` (it was five small writes plus a flush).
- `hook_create` logs `slow create: N ms (our part before / the game / our part after)` for creations of 15 ms or more (24 lines at most): it tells whether the stall is in shield/guardian code (before/after) or in the game.

## Round 2 after the first protected-objects test (Nov 13)
- Evidence (`e7a460a4`): objects created at world load with `UsedItem` and a position in the creation request (ids 1097-1158: showcases, boxes, feeders) are logged `protected`; entities created without them (ids 2000+: doors, secret shelf) reach `settle` 300 ms later as `not protected: shared threshold`. Smelters and furnaces have no `Destructible` at all. Stations are already unbreakable. New log line `created without a hammer item: template ... given [...]` (8 per run) shows what those creation requests carry; until that is known they cannot get a component (no way found to add one to an entity that exists). Objects with a `CombatFlags` of their own (72 templates) are made immune in place and the immunity is taken off again when the zone stops protecting.
- Guardians persist: `m182_guardians.json` (zone, template, level, position) is written when an administrator places one. After a restart, when a player stands inside the zone and the zone has an owning team, the group tick (which already walks the players) asks for the guardian once (`guardian::due`, 45 s apart); it is spawned at the saved position through the same pending-spawn path as the panel button and adopted like it. A guardian that dies is not placed again until the next restart. `guardian_remove` request (panel button "Quitar guardián") removes the live creature and the saved entry; a zone that loses its owner or is deleted drops its entry.
- Hostility: every creature faction that is an enemy of the players is an enemy of a guardian inside its zone (`creature_relation`), outside the zone it names no target. The game's own matrix already made such pairs hostile, so the cause of a Vukah guardian ignoring Vukah raiders is not proven; the log of the next test shows each asked creature pair (`guardian: isEnemy was asked ... faction N ...`).
- Altars: the log of the test shows the Lua mod without the altar counter (`crafting stations: 35` and no `altars:`), i.e. the build of the mod that ran was older than the change. The lock no longer requires the altar to be in the hammer-item list; it needs a template named `FlameAltar` with an interaction component, and prints `altars locked: <names>`.

## Round 3 (test of 9f2f987, log 779f582e)
- Guardian damage: `enemy_ptrs` returned "not hostile" for every pair that touched a player standing in a safe zone before the guardian rule ran, so a visitor inside another team's safe zone could neither hurt that zone's guardian nor be hurt by it. The guardian rule now runs first; the safe-zone protection still covers every pair that involves no guardian. The values variants of isFriend/isEnemy (callers: the game's AI sensing and query systems, found by their call sites in the server exe) carry no address and keep the game's answer.
- Altars: the EML log of that test (`[m182-build-test] ... gathering tools left alone`, no `altars:`) shows the Lua mod on the server predates the altar rule, so no altar ever got the lock. The native layer now logs `lock: mods/m182_diag_build is missing / an older build without the altar rule / has the altar rule` once, when the first owned zone is read.
- Loaded objects: entities created without a hammer item (ids 2000+: doors, shelves) are listed in the catalog of breakable templates, so they get `CombatFlags.immune` at creation. Their position is unknown then; 300 ms later `settle` keeps the immunity inside a protected zone and takes it off everywhere else (`IMMUNE_SET`). `DisableDestructible` cannot be taken off, so it is only added when the creation request already carries a position inside a zone. Creations whose template is not in the catalog return before any memory read.
- Logging: placements after the first 45 s have their own budgets (`SAY_PLACED_LIVE`, `SAY_PROTECTED_LIVE`), so a door placed later is always logged; the "created without a hammer item" line is once per template with its position and whether immunity was added. Guardian relation lines: 12 in total, one per (faction, team, answer).
- Performance: `perf.rs` counts calls and times creation, relation questions (1 in 16), the groups tick, the shield work and permission lookups; one `perf:` line per 30 s, only when some call took 5 ms or more. The relation hook returns before taking any lock unless one side has the guardian faction; the shield no longer clones its areas per creation; the sweep does 48 entities per creation and is never restarted while it runs.
- Zones file: the only writers are the panel's operations (`apply_zone_op`) and the chat file transfer. A zone operation keeps the file's key order, every key the panel does not write, and does not write at all when nothing changes. A panel that saves zones locally keeps the unknown keys of the zones it replaces.

## Fast travel to altars and admins versus protected objects (investigation, nothing implemented)
- Fast travel is not an interaction, so `InteractionLock` does not stop it. In `enshrouded_server.exe` the client sends player actions (`teleportAction`, `adminTeleport`, `flameAltarAction`, `waypointAction`, with `TeleporterType::Normal/FallenCrypt`) and an ECS system consumes them (`consumedTeleportAction`) and logs "Player EntityId %k teleported From %k to %k". That system (the function holding the log string, RVA 0x8dc5e in the Nov 13 server build, 0x7e1 bytes) is one inlined per-entity loop with no caller and no argument that names the player or the altar, so it has no point where a refusal can be returned safely. Nothing was hooked.
- Possible later options, none verified: (a) a position jump into an owned zone seen by `groups_tick`, answered by moving the visitor back (a reaction after the fact, indistinguishable from other teleports); (b) removing the fast-travel component from altar templates in Lua (global, not per zone).
- Admins: nothing in the damage or permission hooks looks at admin rights. `roster::is_admin` is used only for chat gating, free building and the visitor exemption (`lock_admins`, admins that stand in a zone of another team). Protection is components on the object (`DisableDestructible`, `CombatFlags.immune`), so it does not depend on who hits. The difference seen in the test fits two other causes: visitors of an owned zone lose `PERM_EDIT_WORLD`/`PERM_EDIT_BASE` (so the friend could not hurt anything), and the objects the admin broke were loaded ones that had no protection before `c60a7dd`. A per-zone switch that makes the protection hold against admin hits needs the hit itself to be intercepted, and no verified point for that exists, so none was added.

## Round 4 (guardians, placements, lag)

- Damage with guardians. Exe finding: the impact graph's `IsEnemy` / `IsFriend` nodes (lambdas at RVA 0x183670 and
  0x183740) look up the faction VALUE of both entities (`0x181730(ctx, id)`) and call the values functions (0x940160,
  0x9406f0), so the pointer hooks never see player-to-guardian or guardian-to-player hits. Value 11 against a player
  value is "friend" in the matrix, hence no damage. The values hooks now receive `rbx` (the target's entity id at that
  call site) and their return address (stub `stub_with_caller`); `guardian::values_hostile` only believes them when the
  12 bytes at the return address are the lambda epilogue, and only ever turns "friend" into "enemy": a visitor (not of
  the owning team, admins included) inside a guardian's zone and within 80 m of it is an enemy; when the target is the
  guardian itself the attacker is unknown, so it counts as a fight if any visitor stands in the zone. Unproven in game;
  the log line `(values) ... a guardian fight, answered enemy` (6 per run) shows when it fires.
- Roster: a registered guardian is never tracked as a player (`track_player`, table scan, whole-table scan), never gets
  a team faction (`lend_faction`, `faction_addresses`), and `resembles_host` remembers the host's definition so that a
  host leaving no longer makes every stamina-bearing creature look like a player. The faction rewrite loop is logged 3 times.
- Death: a guardian at zero health is dropped at once (no rewriting its faction) and its zone is not refilled until
  restart; a one-time dump of its 16 to 32 byte components (`entity N died; components ...`) is logged to find its
  LifeTime. Deleting the corpse is NOT done: no verified primitive (`expire_entity` needs a known LifeTime value).
- Placements: `shield::placing()` is called by the payment hook for 3 s; while it is on, a creation that carries a used
  item is protected as a normal object even when its template is not in the breakable catalog or its item is unknown,
  and a line `hammer placement of template ... protected as a normal object` is logged.
- Lag: the relation question costs about 5 ns per call (1 ms timed per 190k samples), so 6.6M calls per 30 s is about
  0.15 percent of a core; the hook is not the lag. Cheaper anyway: the protected-zone lists are looked at only when the
  answer is hostile (and not at all when nobody is protected), the team report takes no lock once every combination
  was seen, `m182_players.json` is written only when it changes.

## Round 5 (guardian faction, corpse, relation traffic)

- Test as a normal player: the values answer (7 vs 11 on the guardian, `IsEnemy` node) fired but normal melee did not hurt
  the guardian, while charged and magic hits did. Reading `0x940160` in the exe: every pair inside {7, 8, 11} is "friend",
  and the game's other damage code (for example `0x138230`, `0xf2380`) uses the pointer variant and faction tests of its
  own, so a guardian that carries 11 is a friend for every normal hit; attacks stamped with the attacker faction
  HitAll (1) or HitOthers (9) pass, which fits charged and magic hits. We cannot reach every such test, so the guardian
  now carries a faction the matrix holds hostile to the players both ways (14, the Cyclops': `7 vs 14` and `14 vs 7`
  are enemies, only `14 vs 6` is friend) and the game treats it like any hostile creature in all of its damage paths.
  The owning team is kept safe at the places we do reach: the pointer questions (AI targeting, by faction address) and the
  impact graph's value nodes (`values_verdict`, both directions: friend for the owning team, enemy for visitors in the
  zone). Consequence: a hit of an owner on the guardian, or an attack of the guardian that lands on an owner by area, is
  decided by the game's matrix (enemy). Unproven in game.
- Corpse: the dump of the dead guardian listed four 24 byte components (#103, #110, #135, #272). The guardian now looks
  for the `LifeTime` component by its hash (0xf22c253c) and, if it carries it, sets it to its end as the glows do; if it has
  none the log says so (`entity N died: ...`) and nothing is deleted. No other deletion primitive is verified.
- Traffic: the relation question volume (13 to 17 million per 30 s, against 1.2 to 6.7 million in the previous run, with no
  creations in the windows) cannot be told apart from the creatures alive. A line `N relation questions about
  guardians in the last 30 s (X answered enemy, Y friend)` (every 30 s, 20 times a run) now says how much of it involves a guardian.

## Confirmed in game (Nov 13-14, 2026)
- Protected objects work: since protect3/protect4 no built structure inside a protected zone breaks, tested by the owner as
  a normal player and by a visitor outside the team (fences, work stations, doors placed with the hammer, and everything
  created at world load that gets immunity at creation). Hammer removal still works.
- The one exception seen earlier was a door placed while the item was unknown to the catalog; the 3 second placing window
  (`shield::placing()`) now protects any hammer placement.
- Altar interaction is locked for players outside the owning team; fast travel to altars is left open on purpose (the owner
  closes the door or walls the altar in).
- Flame pillar, ice pillar and fire or electric totems cannot be used in an enemy base: the world permissions of a visitor
  in an owned zone. Left as is.

## Guardian removed (Nov 14, 2026)

- Why: Carlos perceived lag in battle with guardians present. The log showed about 50k guardian questions per 30 s against
  about 12M relation questions in total, so the guardian's own share was small, but he prefers it gone.
- Removed: `guardian.rs` and everything that used it: the guardian branches of `enemy_ptrs` / `friend_opts`, the values
  variants with entity id and return address (`stub_with_caller`, `note_values`), the placement / removal requests
  (`guardian`, `guardian_remove` of the spawn request, `queue_saved_guardian`), `m182_guardians.json` (no longer read or
  written; the file is not deleted), the roster exclusions, the `on_create` hook, the DoNotSave component added to guardians,
  the corpse / LifeTime code and the guardian question counters. Panel: the guardian selector, level, "Place guardian
  here" and "Remove guardian" with their English texts.
- Kept: shield (placements always protected, `placing()`), altar lock, zones / teams / alliances, free building, powers,
  spawners / raids, perf counters, panel. The `isEnemy` / `isFriend` hooks stay: safe zones, PvP zones and team factions
  need them (`faction.rs`). Also kept from round 4: `resembles_host` remembers the host's definition, the protected lists
  are looked at only for hostile answers, and `m182_players.json` is written only when it changes.
- Files: `guardian` and `guardian_level` in `m182_zones.json` are neither read nor touched; the native zone merge and the
  panel's `keep_unknown_zone_keys` treat them as unknown keys and keep them as they are (test
  `saving_zones_keeps_the_guardian_keys_of_an_older_file`).
- Guardians alive in the world: they were created with `DoNotSave`, so they are not stored in the savegame and are gone
  after a restart (the log shows them placed again after one). No cleanup is implemented. A guardian that is alive when
  the new version starts (only if the server is not restarted) keeps faction 14 until the server restarts.
- Bring it back: commit `cc3b994` has the whole feature.
- Private chat answers (confirmed in game Nov 18): the server's chat queue is kept per connection, not per player slot. `ServerPlayers+0x16a0` holds one 8-byte entry per connection (`handle = index | generation << 7`, flag bit 0 = active) and each player slot keeps its connection handle at `slot+0x4`. `table::peer_of` maps slot -> connection (checked against the active entry); `send_to_peers` narrows with it. Before, the slot was used as the connection, so on a dedicated server answers reached nobody and the panel fell back to the open chat (vanilla players saw the panel lines). If a player cannot read someone at all, check `Setting communication allowed mask` in that player's `enshrouded.log`: the game's own block list hides those lines.

## Game update 1313305 (Dec 1, 2026)
- Dedicated server build 1313305 (Steam build 27054986). Every signature in `signatures.rs` is still unique in the new server exe; only the gather call site moved (registers and stack changed). `is_gather_site` now accepts both layouts (`GATHER_PATTERNS`).
- The new game has fixed capacities for templates per component: at most 999 templates with `keen::ecs::Actor` (the game ships 927) and 800 with `keen::ecs::ClientNoBuildZone` (it ships 729). One template over either limit stops the server while loading with the fatal `No allocator set in BaseDynamicArray`. Found by bisection on a local copy of the server (71 enemy copies run, 72 stop; without ClientNoBuildZone 72 run, 73 stop; 72 copies plus one copy of a non-enemy actor stop).
- `m182_spawn_variants` now counts those templates at load, creates the x3 copies of every base first, then x10, and skips what does not fit (EML log `ERROR: N variants not created`). The x40 preset is gone: 33 x3 + 33 x10 = 66 copies fit both limits. Variant guids are unchanged.
- Guard: the allow list also takes a Steam id (bare digits or `steamid:<digits>`). The Steam id comes from the table slot when it has one, else from the server's own log (`logs/enshrouded_server.log`, last 2 MB, line `[online] Added peer A(B) (steamid:...)` with B = player & 0x3f). The refusal line now shows the player name and the Steam id. The dedicated server log format was taken from the hosting game's log; not yet confirmed on a dedicated server with players.
- CombatFlags grew from 12 to 13 bytes in 1313305 (`ignorePassiveEffects` at 11, `canBeBackstabbed` moved to 12). The object shield added a 12-byte CombatFlags to creation requests, and the server stopped loading a savegame with built objects in protected zones (`[ecss] Component CombatFlags size of 13 does not match to spawn size of 12`, `Failed to Load Server Save Game 'invalid state'`): Steam saw the server, players could not find it. The shield now reads the size and the offsets of `immune`, `canBlock`, `canBeBackstabbed` from `.cache/types.json` (written by EML from the running exe) and logs `object shield: CombatFlags is N bytes`; without it, no CombatFlags is added.
- `vfx.rs` reads `PlayerInput` with the old size 1472 (now 1480): the emote gestures of the aura do not react until that is updated. Read only.
