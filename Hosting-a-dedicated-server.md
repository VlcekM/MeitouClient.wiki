A dedicated server runs the world and saves it even when the host leaves. Players can come and go.

* **Co-op** gives everyone control of one faction. Anyone can pause.
* **Clans** gives each new player a faction of their own, named after them. Friends can join the same clan. Players vote on game speed (the slowest vote wins, no vote counts as 1x); only a logged-in admin can pause.

## Start with Docker

You need Docker and a Kenshi install. Replace `/srv/kenshi` with the folder containing `data`. This example runs an eight-player clan server.

```bash
docker run -d --name meitou --restart unless-stopped \
  -p 27015:27015/udp \
  -v /srv/kenshi:/kenshi:ro -v meitou-data:/data \
  ghcr.io/vlcekm/meitou-server:nightly \
  --player-mode clans --max-players 8 --pause-when-empty \
  --freeze-offline --no-offline-raids
```

Check startup with `docker logs -f meitou`. Docker starts a new world on first run and loads the newest save on later starts. Keep the `meitou-data` volume: it holds saves, settings, caches and logs (`logs/log.txt`, `logs/log_actions.txt`, `logs/log_dialogue.txt`). The container runs as `ubuntu` (uid `1000`), so any host folder bind-mounted on `/data` must be writable by uid `1000`. Each log is trimmed to its last 160 MiB once past 200 MiB (`MEITOU_LOG_CAP_MB` overrides this).

The Docker image sets `DOTNET_TieredCompilation=1`, `DOTNET_TieredPGO=1`, `DOTNET_GCHeapCount=8` and `DOTNET_GCNoAffinitize=1` so the server runs directly as PID 1 with dynamic PGO and 8 unpinned Server GC heaps.

## Or start on Windows

Open PowerShell in your MeitouClient folder. Set the path to your Kenshi install.

```powershell
$env:KENSHI_PATH = 'D:\Games\Kenshi'
.\MeitouClient.exe --server --no-gpu --listen 27015 --new-game --player-mode clans --max-players 8 --pause-when-empty --freeze-offline --no-offline-raids
```

**Next time, replace `--new-game` with `--continue`** to resume the newest save, or use `--load "D:\Saves\MyWorld"` to pick one.

On direct Windows or Linux launches, `--server` enables tiered compilation and dynamic PGO by default (including menu-hosted servers). Because .NET reads those settings before `Main`, a direct launch without them restarts once automatically (on Windows the parent waits for the child). Set `DOTNET_TieredCompilation=1` and `DOTNET_TieredPGO=1` before launch to skip that restart, or set both to `0` to opt out.

## Join the game

1. Allow **UDP 27015** through the server firewall. If hosting from home, forward that UDP port to the server PC for internet play.
2. Use the same MeitouClient build, mods and load order as the server. Docker reads `data/mods.cfg` from the mounted install.
3. Open **Multiplayer > Join** and enter `your-server-address:27015` (on the server PC, use `127.0.0.1:27015`), or enable `--public` (`"public": true`) with `--server-name` to appear in the in-game and launcher server browser.

## Server settings

Add these options after the Docker image name or at the end of the Windows command, or put their config keys in `meitou.server.json`. To change Docker command-line flags, save first, run `docker stop meitou` and `docker rm meitou`, then repeat the edited command with the same volume.

### Session and rules

| Option | Config key | What it does |
| --- | --- | --- |
| `--player-mode coop` or `clans` | `playerMode` | New worlds default to co-op. Omit this on an existing world to keep its mode. A world already in clans stays in clans. |
| `--world-setting <key>=<value>` | `worldSetting` | With `--new-game`: set a per-world advanced difficulty option by key (`ht`, `cod`, `gdm`, `ps`, `rs`, `bs`, `nnm`, `bl`, `ep`); repeatable on the command line. In `meitou.server.json`, pass an object of `key: number\|bool` pairs (`worldSettings` is also accepted). New clans inherit the starting faction's bandit looting setting. |
| `--max-players 8` | `maxPlayers` | Limit simultaneous players. Choose 1 to 200, or 0 for unlimited (default). |
| `--characters-per-player 10` | `charactersPerPlayer` | In Clans mode, characters each human player adds to their faction's character cap (`1` to `2048`, default `10`). |
| `--coop-faction-size 30` | `coopFactionSize` | In Co-op mode, total character limit of the shared faction (`1` to `2048`, default `30`). |
| `--coop-squad-size 20` | `coopSquadSize` | In Co-op mode, maximum members in one squad (`1` to `2048`, default `20`). |
| `--coop-max-squads 10` | `coopMaxSquads` | In Co-op mode, maximum squads the shared faction may create (`1` to `2048`, default `10`). |
| `--pause-when-empty` | `pauseWhenEmpty` | Stop time when everyone leaves. |
| `--admin-pause-key on\|off` | `adminPauseKey` | Allow admins to toggle pause with the pause key binding (Space by default). `off` by default on dedicated servers (HUD buttons still work). Accepts a boolean or `"on"`/`"off"` in `meitou.server.json`. |
| `--release-normal-speed on\|off` | `releaseNormalSpeed` | `on` withdraws a player's non-forced 1x speed vote after 30 unpaused seconds while their faction is not in combat. `off` by default. |
| `--freeze-offline` | `freezeOffline` | Pause a faction's characters and base activity when its last player leaves. Knockout timers keep counting down while offline. |
| `--no-offline-raids` | `noOfflineRaids` | Prevent NPC raids on offline factions and recall active raids. |
| `--offline-cages-open` | `offlineCagesOpen` | An offline clan's locked cages, poles and peelers do not hold other clans' player characters. |
| `--no-camera-leash` | `noCameraLeash` | Let players' cameras leave their faction's characters. By default each player's camera stays near them, whatever their own settings, and only admins' cameras roam freely. |
| `--force-camera-leash` | `forceCameraLeash` | Keep non-admin cameras near their own faction regardless of local settings (on by default; overrides an earlier `--no-camera-leash`). |
| `--free-building-moves` | `freeBuildingMoves` | Let each player's building move tool follow their own *Limit building move distance* setting. By default the server limits every move to half the building's size. |
| `--local-hidden-slots` | `localHiddenSlots` | Only the wearer's faction sees gear as hidden. With both hidden-slot switches off, other factions see the full outfit when hostile or in a PvP zone. |
| `--shared-hidden-slots` | `sharedHiddenSlots` | Honour hidden equipment slots for everyone, even in PvP. The last visibility switch wins. |
| `--dye-all-gear per-item` | `dyeAllGear` | Override clients' *Dye all colourable player gear* setting: `off` honours `dont colorise`, `per-item` (default) allows dyeing per item, `on` dyes it by default. |
| `--allow-non-latin-names` | `allowNonLatinNames` | Allow any script in new faction and building names. By default servers accept Latin letters, digits, spaces and punctuation. |
| `--chat-local-radius 2250` | `chatLocalRadius` | How far a Local chat message carries from the speaker, in world units (`1` to `100000`, default `2250`, the camera leash's radius). |
| `--no-meitou-chat-highlight` | `noMeitouChatHighlight` | Disable highlighting the chat names of players carrying a Meitou-grade weapon in yellow (on by default). |
| `--no-voice` | `noVoice` | Disable proximity voice chat on this server (on by default). |
| `--voice-radius 2250` | `voiceRadius` | How far proximity voice chat carries from the speaker, in world units (`1` to `100000`, default: same as `--chat-local-radius`, `2250`). |
| `--mutual-war` | `mutualWar` | A war needs both factions to declare it. Until then they cannot attack, rob or cage each other. The host menu can switch it off. |
| `--war-open-reinforcements` | `warOpenReinforcements` | Allow factions to join an active N-to-N war mid-war with only the joined side's war leader approving instead of both war leaders. |
| `--max-coalition-factions 0` | `maxCoalitionFactions` | Maximum human factions allowed in one coalition (`0` to `64`; `0` default, unlimited). |
| `--no-sparring` | `noSparring` | In Clans, disable consensual one-on-one sparring until knockout. |
| `--pvp-zone "Bast"` | `pvpZone` | Biome groups (comma-separated) where factions can fight and rob each other without a war and start none. `Bast` by default; `off` for none. |
| `--boss-loot-claim-seconds 120` | `bossLootClaimSeconds` | Exclusive loot and carry claim window on a downed unique boss for the solo faction or coalition that dealt over 50% of its damage (`0` to `600`, default `120`; `0` disables). |
| `--player-quicksaves` | `playerQuicksaves` | Allow seated players to quicksave and quickload the server with `/quicksave` and `/quickload` in chat (in Clans: admins only), in the players' own save slot, each at most once a minute. |
| `--interaction-time 0.5` | `interactionTime` | Scale how long lock picking and cutting locks or shackles take (`0.5` is half as long; `0.01` to `100`, default `1`). |
| `--bed-heal-rate 2` | `bedHealRate` | Multiply a raised bed's (Bed, Old Bed) healing bonus (`0.25` to `10`, default `2`; `1` is the original game's rate). |
| `--bedroll-heal-rate 2` | `bedrollHealRate` | Multiply a bedroll's (Camp Bed, Fish Bed) healing bonus (`0.25` to `10`, default `2`; `1` is the original game's rate). |
| `--motd "Welcome!"` | `motd` | Greet every joining player in a message box. |

### World, loot and property

| Option | Config key | What it does |
| --- | --- | --- |
| `--learn-in-place` | `learnInPlace` | Blueprints and map items are read where they lie, for the reader's faction, and never move. |
| `--blueprint-recovery 7` | `blueprintRecovery` | An ordinary blueprint from a one-time loot site returns once in its container that many game days after its last copy anywhere was destroyed (`1` to `60`; `0` default, never). |
| `--daily-restock` | `dailyRestock` | NPC traders restock at midnight each game day, and the trader window shows the time left. |
| `--per-player-vendor-cats` | `perPlayerVendorCats` | Each player faction trades with its own share of a trader's money. By default all players share one purse, as in the original game. |
| `--vendor-respawn` | `vendorRespawn` | A town shop whose vendor has been dead, caged or carried off for a game day gets a new one. |
| `--bar-recruit-respawn 24` | `barRecruitRespawn` | Depleted non-unique bar recruit squads in living non-player towns are replenished that many game hours after first found short (`0` to `2400`, default `24`; `0` disables). |
| `--npc-redress 24` | `npcRedress` | An NPC whose worn clothes, armour or weapons a player took gets new ones in the emptied slots that many game hours after a player last took from it or gave to it (`0` to `2400`, default `24`; `0` disables). |
| `--boss-attack-slots 1` | `bossAttackSlots` | Maximum simultaneous melee attackers per NPC boss (`1` to `5`, default `1`). Replaces the normal count including race bonuses; a swinging or staggered boss still has one slot. |
| `--boss-respawn 72` | `bossRespawn` | A unique character dead or imprisoned for that many game hours comes back in its town (`0` to `2400`; `0` default, never). |
| `--boss-leash 500` | `bossLeash` | Pursuit radius in metres for bosses and guards from home (`0` to `500`, default `500`; `0` disables the limit). |
| `--boss-guards 1` | `bossGuards` | Multiply the guard squads of a living unique character at home by this factor (`1` to `10`, default `1`). |
| `--boss-guard-respawn 72` | `bossGuardRespawn` | With `--boss-guards` above `1`, boss guards under that size for that many game hours are made again up to it (`0` to `2400`; `0` default, never). |
| `--no-boss-assassination` | `noBossAssassination` | Unique NPC characters cannot be knocked out from behind or kidnapped in their sleep. |
| `--nest-respawn 72` | `nestRespawn` | A wiped-out nest stands again as a new nest after that many game hours (`0` to `2400`; `0` default, never). |
| `--loot-respawn 72` | `lootRespawn` | Missing laid items in nests and camps return after that many game hours, and opened town containers refill after that many game hours (`0` to `2400`; `0` default, never). |
| `--unique-respawn 72` | `uniqueRespawn` | Missing town artifacts and special home items return to their containers after that many game hours (`0` to `2400`; `0` default, never). |
| `--no-takeovers` | `noTakeovers` | Towns never change to their taken-over versions, whatever happens to their factions. |
| `--npc-relations-change` | `npcRelationsChange` | Let deeds, witnessed crimes and dialogue change relations between NPC factions as in the original game. By default servers keep NPC-to-NPC relations fixed. |
| `--reclaim-notice 24` | `reclaimNotice` | Notice in game hours for eminent domain house reclaims and landlord lease notices (`0` to `2400`, default `24`; `0` is immediate). |
| `--no-landlords` | `noLandlords` | Disable outpost house sales and transfers, eminent domain reclaims and house renting. Town-house sales stay. |
| `--no-road-building` | `noRoadBuilding` | Block placing or moving exterior buildings within 250 m (2500 world units) beyond any road's half-width. Interior furniture and non-obstacle camp items stay allowed. |
| `--no-player-shops` | `noPlayerShops` | Turn off buying from and ordering at other players' shop counters. Faction barter stays. |
| `--max-houses-per-town 3` | `maxHousesPerTown` | The most houses one player faction may own or rent in one town (`0` to `1000`; `0` default, no limit). |

### Administration, network and performance

| Option | Config key | What it does |
| --- | --- | --- |
| `--listen 27015` | `listen` | Port to listen on for clients. In Docker, `--listen 27015` is always passed, so `listen` in `meitou.server.json` is ignored. |
| `--listen-bind 0.0.0.0` | `listenBind` | IP address the UDP (IPv4) or TCP listener binds to (default: every address; not used with `--transport steam`). Use `127.0.0.1` for local-only tests. |
| `--transport tcp` | `transport` | Switch from `udp` (default) to `tcp` (or `steam`). For TCP, open TCP instead, publish `-p 27015:27015/tcp` in Docker and join with `tcp://your-server-address:27015`. |
| `--public` | `public` | With UDP, list the server in the public server browser. The server's IP address becomes public and its UDP port must be reachable from the internet. |
| `--server-name "My server"` | `serverName` | Name shown in the server browser (up to 48 characters, default `Meitou server`). |
| `--public-port 28000` | `publicPort` | With `--public`, the UDP port players reach the server on from the internet when it differs from `--listen` (such as a mapped Docker or forwarded router port; `1` to `65535`). |
| `--admin-port 8080` | `adminPort` | Enable the web administration dashboard on this port (`1` to `65535`; requires `MEITOU_ADMIN_PASSWORD` or `adminPassword` in `meitou.server.json`). |
| `--admin-bind 127.0.0.1` | `adminBind` | HTTP bind address for `--admin-port` (default `127.0.0.1`). |
| *(config file only)* | `adminPassword` | Admin password string for F10 admin login and web administration (never a command-line flag; `MEITOU_ADMIN_PASSWORD` overrides it). |
| `--rcon-port 27016` | `rconPort` | Enable Source RCON on this TCP port (`1` to `65535`; requires `MEITOU_RCON_PASSWORD` or `rconPassword` in `meitou.server.json`). |
| `--rcon-bind 127.0.0.1` | `rconBind` | TCP bind address for `--rcon-port` (default `127.0.0.1`). |
| *(config file only)* | `rconPassword` | Source RCON password string (never a command-line flag; `MEITOU_RCON_PASSWORD` overrides it). |
| *(config file only)* | `hostToken` | Shared host token string that grants in-game Host menu and admin privileges to a client running with the same `MEITOU_HOST_TOKEN` (never a command-line flag; `MEITOU_HOST_TOKEN` on the server overrides it). |
| `--slowshift on\|off` | `slowshift` | `on` (default) automatically switches between 30 and 15 simulation ticks per game second under heavy load. Accepts a boolean or `"on"`/`"off"` in `meitou.server.json`. |
| `--send-rate 15` | `sendRate` | Target state updates sent to clients per real second, at every game speed (default `15`). |
| `--adaptive-send-rate on\|off` | `adaptiveSendRate` | `on` (default) sends twice every three ticks when actual simulation rate drops below 15 ticks per second. Accepts a boolean or `"on"`/`"off"` in `meitou.server.json`. |
| `--nav-prebake towns` | `navPrebake` | Zones whose navmesh is loaded or built in the background from boot: `towns` (default), `all` (~7.5 GB), or `none` (on demand). It stops at a third of the memory the server may use, dropping the zones unused the longest. |
| `--nav-prebake-radius 0` | `navPrebakeRadius` | With `--nav-prebake towns`, also prebake land zones within this many zones of each town (default `0`). |
| `--no-feedback-saves` | `noFeedbackSaves` | Refuse players' feedback saves, so a feedback report sent from this server never includes its save. |
| `--ragdoll-proxy on\|off` | `ragdollProxy` | `on` (default) uses a lightweight proxy body for ragdolls on the server while clients simulate full ragdolls; `off` simulates full ragdolls on the server. |
| `--animation-proxy on\|off` | `animationProxy` | `on` (default) runs only gameplay-coupled animation steps on the server and publishes compact animation intents for clients to blend locally; `off` runs full animation blending on the server. |
| `--sim-threads 8` | `simThreads` | Fixed simulation worker thread count (`>= 1`; default is automatic: physical P-core count when `--pin-cores` is active, else `cores - 2` up to 16). |
| `--pin-cores on\|off` | `pinCores` | `on` (default on Linux hybrid CPUs) pins the tick thread to a dedicated P-core, simulation workers and send threads to remaining P-cores, and background threads to E-cores. |
| `--huge-pages on\|off` | `hugePages` | `on` (default on Linux dedicated servers) runs a paced background `MADV_COLLAPSE` thread promoting anonymous heap mappings to 2 MiB pages. |

Switches are off by default unless noted above. See [Environment variables and flags](Environment-variables-and-flags) or [`docs/launch-options.md`](https://github.com/VlcekM/MeitouClient/blob/master/docs/launch-options.md) for all launch options.

### Keep the settings in a file

Instead of a long command, put the options in `meitou.server.json`: in the server data folder (`/data` in Docker), or next to `MeitouClient.exe`. Each key is the option's name in camelCase (as listed in the **Config key** column above). Plain switches take `true` or `false`, `slowshift`, `adaptiveSendRate` and `adminPauseKey` accept either booleans or `"on"`/`"off"` strings, and other `on|off` options (`releaseNormalSpeed`, `ragdollProxy`, `animationProxy`, `pinCores`, `hugePages`) take `"on"` or `"off"` strings. JSON comments and trailing commas are allowed. An option given on the command line wins over the file, though a switch set to `true` in the file cannot be turned off from the command line.

```json
{
  "playerMode": "clans",
  "maxPlayers": 8,
  "pauseWhenEmpty": true,
  "freezeOffline": true,
  "noOfflineRaids": true,
  "mutualWar": true,
  "interactionTime": 0.5,
  "dailyRestock": true,
  "motd": "Welcome!"
}
```

A typo, unknown key or wrong value type stops the server at start with exit code `2` and the reason in the log (a port that cannot be opened stops with exit code `8`). `adminPassword`, `rconPassword` and `hostToken` are supported in `meitou.server.json` (never command-line flags; `MEITOU_ADMIN_PASSWORD`, `MEITOU_RCON_PASSWORD` and `MEITOU_HOST_TOKEN` override them when set).

## How clans play

* **Logging off.** When a player leaves, their characters (along with any NPCs they are carrying) leave the world once safe: right away in a town or their own base, otherwise after 60 game seconds out of a fight. They come back when someone who can control them connects again, pausing briefly while the player finishes loading unless already in combat.
* **Squad control.** The faction owner picks who controls each squad and promotes leaders (only leaders declare war). Owners see how many offline members are on a squad's control list and can clear them with one tick. A squad whose control list names only former members still stays active while the faction owner is connected, and changing a squad's control list, owner or membership brings departed characters back immediately when someone online can control them. Leaving a clan selects the characters that player brought in so they can take them along.
* **Allies and coalitions.** Permanent allies and coalition members can repair each other's buildings, doors and gates.
* **Restart.** When all of a player's characters are dead or out cold, a **Restart** button appears at the top of the HUD (also in the Esc menu). It starts a new clan from the server's game start. A clan its player was alone in is dissolved.
* **Dissolved clans.** A clan nobody is left in dissolves and frees its name. Its buildings fall to ruin and any nearby faction can claim them.

## Manage access and saves

* **Admins** can kick, mute, ban, pause a clan server, announce in chat (`/announce <text>` or `/say <text>`) and use cheats. Set `MEITOU_ADMIN_PASSWORD` on the server before launch, or set `"adminPassword"` in `meitou.server.json` (`MEITOU_ADMIN_PASSWORD` overrides it). In Docker, pass `-e MEITOU_ADMIN_PASSWORD` before the image name to inherit it from your shell. Log in with **F10**, then open **Players** (or press **O**).
* **Host** privileges include manual saves and loads. Set the same secret in `MEITOU_HOST_TOKEN` (or `"hostToken"` in `meitou.server.json`) on the server and in `MEITOU_HOST_TOKEN` on your own client. In Docker, pass `-e MEITOU_HOST_TOKEN` before the image name. Connect with `MeitouClient.exe --connect your-server-address:27015`.
* **Invite only** is enabled by creating `multiplayer/allowlist.txt` in the server data folder (`/data` in Docker). Add one player ID per line. Anyone refused sees their ID and can send it to you.
* **Web administration** is enabled by setting `MEITOU_ADMIN_PASSWORD` (or `"adminPassword"` in `meitou.server.json`) and `--admin-port 8080` (or `adminPort` in `meitou.server.json`). Open [http://127.0.0.1:8080/](http://127.0.0.1:8080/) and sign in as `admin` with that password. It provides a live player map, chat, moderation (mute, kick, warn, ban), server console, save/load/import controls and searchable character history (`characters.sqlite3`; dedicated servers also record anonymous player positions every 5 seconds in `positions.sqlite3`). The map can also show the players' property: each player town, and each town where players own houses, listed with owners and buildings below the map. **Server load** charts the average tick time and the updates sent per second over the last 24 hours (the same figures the server writes to its log every 10 seconds, with a tick profile line by phase and system), with a collapsible **Live server stats** panel below it. HTTP Basic sends credentials in clear text: keep the default `127.0.0.1` bind and use an SSH tunnel for remote access, or in Docker use `--admin-bind 0.0.0.0` with `-p 127.0.0.1:8080:8080`. Dedicated servers ignore the file control channel (`MEITOU_CONTROL_DIR`).
* **Source RCON** is enabled by setting `MEITOU_RCON_PASSWORD` (or `"rconPassword"` in `meitou.server.json`) and `--rcon-port <port>` (or `rconPort`). It binds to `127.0.0.1` by default (`--rcon-bind` changes it; Source RCON sends passwords in plaintext, so expose it only over loopback, SSH tunnel or VPN). Works with standard clients (`mcrcon`, `rcon-cli`, game-server panels). Every command is listed under [Console and RCON commands](#console-and-rcon-commands).

> **Save before stopping.** By default the server rotates three autosaves every 10 minutes of unpaused play. `docker stop` does not save. Use **Host > Save**, the web console, or RCON `stop` (which saves as `shutdown` and exits cleanly) first.
>
> **Clans are experimental.** Expect rough edges; keep backups of the `save` folder.

## Console and RCON commands

The web administration page's **Console** and Source RCON run the same commands. Type `help` for the list, or `help <command>` for one command's usage.

* Up to 8 RCON connections at a time; an idle one is closed after 5 minutes.
* Five wrong passwords lock that IP address out for 5 minutes.
* Cheats and world edits apply at once, also while the server is paused, and each mutating command is recorded in the web administration's character history as an `Admin` entry with the command line (read-only queries `characters`, `npcs` and `towns` do not create history entries).

### Naming players, characters and places

| Placeholder | What to type |
| --- | --- |
| `<player>` | An identity (`key_...` or `steam_...`, shown by `players`) or an unambiguous player name. Put names with spaces in quotes. |
| `<who>` | `<player>` for the characters that player has selected, `<player> --char <name>` for one of their characters, `<player> --all` for all of them, or `--id <c:slot.gen>` for any character (ids come from `characters` or `npcs`). |
| `<place>` | `<x> <z>` coordinates, a town's number or name (from `towns`), or `@<player>` for that player's lead character. |
| `"<item>"`, `"<record>"`, `"<building>"` | The record's id, its name in any case, or part of its name (the shortest matching name wins). Put names with spaces in quotes. |

After a load, a player can be named only once they have joined again. A clan still creating its first character cannot be targeted until it is done.

### Server and saves

| Command | What it does |
| --- | --- |
| `help [command]` | List the commands, or show one command's usage. |
| `status [--json]` | Server version, connected players, game day and clock, pause state. |
| `players [--json]` | Every seat with its identity, faction, ping and mute state. |
| `saves [--json]` | The saves on the server. |
| `save [name]` | Save the world (default `quicksave`) and wait until it is written. |
| `load [name]` | Load a save (default `quicksave`). |
| `import [name] [--reset-positions] [--no-buildings] [--no-research] [--no-dead-npcs] [--no-relations]` | Import a save into a fresh world (default `quicksave`, keeping buildings, research, dead NPCs and relations, with all player factions preserved). |
| `stop` | Save the world as `shutdown` and exit cleanly. |

### Moderation

| Command | What it does |
| --- | --- |
| `say <text...>` | Announce the text to every player in chat and on screen. |
| `kick <player>` | Disconnect a player and refuse their joins for 10 minutes. |
| `ban <player> <minutes\|0> [reason...]` | Ban a player for that many minutes (`0`: permanently). |
| `unban <player>` | Lift a ban. |
| `bans [search] [--json]` | List the active bans, optionally only those matching the text. |
| `warn <player> <reason...>` | Warn a player: shown immediately or at their next join until they type "I understand". |
| `warnings [player] [--json]` | List every warning (newest first), or one player's warnings. |
| `mute <player>`, `unmute <player>` | Mute or unmute a player in chat. |
| `unstuck <player> [character\|--all]` | Move the player's selected, named or all living characters to the nearest safe walkable spot outside other players' towns. |
| `restartclan <player>` | Clans only: restart the player in a new clan, as their own Restart does. A clan they were alone in is dissolved. |

### Characters

| Command | What it does |
| --- | --- |
| `characters <player>` | List a player's characters: id, name, state and position. |
| `npcs <name...>` | Find up to 20 NPCs by part of their name (including dormant NPCs, prisoners and bodies): id (for `--id`), state, position, faction, town and task. |
| `heal <who> [--limbs]` | Heal characters. `--limbs` gives lost limbs back. |
| `resuscitate <who>` | Bring dead characters back to life. |
| `kill <who>` | Kill characters. |
| `kill --radius <m> <place> [--animals]` | Kill everyone within the radius (at most 2000 m) except player characters. Animals only with `--animals`. |
| `ko <who> [seconds]` | Knock characters out (default 30 seconds). |
| `wake <who>` | Wake knocked-out characters. |
| `remove <who>` | Take characters out of the world at once, living or dead, with what they carry. |
| `clearcorpses [radius <x> <z>]` | Remove dead non-player corpses (not carried or held) and severed limbs on the ground. |
| `maxstats <who>` | Set every stat to 100. |
| `setstat <who> <stat> <value>` | Set one stat, for example `strength`, `toughness` or `dexterity`. |
| `hunger <who> <1-300>` | Set hunger. |
| `damage <who> <cut>` | Deal that much cut damage to a random body part. |
| `removelimb <who> [part id]` | Sever a limb, or every limb without a part id. Prosthetics are dropped. |
| `strip <who> [--backpack]` | Take the characters' items away. `--backpack` takes only the backpack's contents. |
| `clear-bounties <who>` | Clear the characters' bounties. |
| `tp <who> <place>` | Teleport characters. |
| `give <who> "<item>" [qty] [quality] [--equip]` | Give each character the items (quantity 1 to 1000, quality 0 to 100). `--equip` wears one, and fits a robotic limb onto the stump of its slot (use `removelimb` first). |
| `recruit <player> --id <c:slot.gen>` | The character joins the player's faction and squad. Refused with the game's own reason when it cannot. |
| `spawn "<record>" <place> [--count <n>] [--faction <id\|name\|hostile> \| --player <player>]` | Spawn a character, animal or squad template, in the record's own faction by default. `hostile` ones attack; with `--player` they join that player's squads. |

### Factions

| Command | What it does |
| --- | --- |
| `money <player> [delta]` | Add cats to the player's faction, or take them with a negative number. Without a number it shows the purse. |
| `research <player> all\|reset\|"<tech>" [--forget]` | Finish all research, reset it, or finish one technology (`--forget` forgets it instead). |
| `cheat <player> <switch> <on\|off> [--radius <m>] [--animals]` | Switch a cheat on or off for the player's faction or seat: `stats1000`, `autoheal`, `gigachad`, `onepunch`, `nostumble`, `guard` (accepts `--radius` and `--animals`), `hidename`, or `controlnpcs`. |
| `relation <faction> <other\|all> [value]` | Show the relation between two factions, or set it both ways (-100 to 100). |

### World

| Command | What it does |
| --- | --- |
| `time <hh:mm>\|+<hours>` | Move the clock forward to the next `hh:mm`, or by a number of hours. It never moves back. |
| `speed <pause\|0.25-10\|auto>` | Hold the game speed over every vote and over `--pause-when-empty`. `auto` gives it back to the votes at 1x. Not saved. |
| `weather-sim <none\|dust\|acid\|off>` | What the simulation treats as the weather everywhere. `off` returns to the normal schedule. |
| `damagemult <0-100>` | The global damage multiplier. |
| `explode <place> [--level <1-5\|name>]` | A debug blast that hits everyone around the point, player squads too. |
| `drop "<item>" <place> [--qty <n>] [--quality <n>]` | Lay items on the ground (quantity 1 to 1000, quality 0 to 100). |
| `containers <place> [--radius <m>]` | List up to 50 containers within the radius (default 50 m): id, name, owner and distance. |
| `put <container id> "<item>" [--qty <n>]` | Put items into a container (ids from `containers`). |

### Towns and property

| Command | What it does |
| --- | --- |
| `towns [text]` | List towns and outposts with number, name, owner and position, optionally only those whose name contains the text. |
| `property <building id\|town number\|outpost name> <player>` | Give a house, an outpost building or a whole outpost to the player's faction. Refused while an offer, sale or reclaim holds it. |
| `reclaim <house id>` | Reclaim one town house for its town by eminent domain. The town pays the holder the compensation after the server's `reclaimNotice`. |
| `reclaim --player <player\|clan> [town] [--list]` | The same for every town house that player's faction holds, in one town when named. `--list` only lists them with ids and compensations. |
| `ruin <house id>` | Make a town house that no player holds a ruin again (reclaim it first). |
| `respawnvendor <town>\|--all [--squads]` | With `vendorRespawn` on: the town's shops (or every town's with `--all`) that lost their vendor get a new one now instead of after a game day. `--squads` also rebuilds missing NPC shop squads. |
| `build "<building>" <x> <z> --player <player> [--yaw <deg>]` | Place a finished building owned by the player's faction. |
| `unbuild <building id>` | Remove a player-built building and what is mounted in it, without a refund. |
