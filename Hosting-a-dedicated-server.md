A dedicated server runs and saves a world continuously, even when the host leaves.

- **Co-op**: everyone shares one faction; anyone can pause.
- **Clans**: each new player gets their own faction (friends can join the same clan). Players vote on game speed (slowest vote wins; no vote counts as 1x); only logged-in admins can pause.

## Start with Docker

Replace `/srv/kenshi` with your Kenshi folder (containing `data`).

```bash
docker run -d --name meitou --restart unless-stopped \
  -p 27015:27015/udp \
  -v /srv/kenshi:/kenshi:ro -v meitou-data:/data \
  ghcr.io/vlcekm/meitou-server:nightly \
  --player-mode clans --max-players 8 --pause-when-empty \
  --freeze-offline --no-offline-raids
```

- First start creates a new world; later starts continue the newest save in `/data/save`.
- Watch logs with `docker logs -f meitou`. Keep the `/data` volume (saves, settings, caches, `plugins/`, and `logs/`).
- The container runs as `ubuntu` (uid `1000`), so a bind-mounted `/data` folder must be writable by uid `1000`.
- Each log trims to 160 MiB past 200 MiB (`MEITOU_LOG_CAP_MB` overrides this).
- The image sets `DOTNET_TieredCompilation=1`, `DOTNET_TieredPGO=1`, `DOTNET_GCgen0MaxBudget=0x2000000`, `DOTNET_GCHeapCount=8`, `DOTNET_GCNoAffinitize=1`, and `DOTNET_GCHighMemPercent=0x61` so the server runs directly as PID 1.

## Start on Windows

In PowerShell, inside your MeitouClient folder:

```powershell
$env:KENSHI_PATH = 'D:\Games\Kenshi'
.\MeitouClient.exe --server --no-gpu --listen 27015 --new-game --player-mode clans --max-players 8 --pause-when-empty --freeze-offline --no-offline-raids
```

Next time, replace `--new-game` with `--continue` (newest save) or `--load "D:\Saves\MyWorld"`.

Direct `--server` launches enable tiered compilation, dynamic PGO, and a 32 MB Gen0 budget per heap (restarting once automatically if those env vars are unset; set `DOTNET_TieredCompilation=1`, `DOTNET_TieredPGO=1`, `DOTNET_GCgen0MaxBudget=0x2000000` to skip the restart, or `0` to opt out).

## Join the game

1. Open **UDP 27015** in your firewall (and forward it on your router for internet play).
2. Clients must match the server's MeitouClient build and `data/mods.cfg` load order (server-only plugins are exempt).
3. Open **Multiplayer > Join** and enter `your-server-address:27015` (`127.0.0.1:27015` locally), or pass `--public` and `--server-name` to list in the server browser.

## Server options

Pass flags after the Docker image name or on the Windows command line, or set their camelCase **Config key** in `meitou.server.json`. Switches are off by default unless noted. See [Environment variables and flags](Environment-variables-and-flags) for non-server flags.

### Session, modes and limits

| Flag | Config key | Default | What it does |
| --- | --- | --- | --- |
| `--player-mode coop\|clans` | `playerMode` | world's mode | Set mode before the first client joins (`coop` for new worlds; a `clans` world stays `clans`). |
| `--world-setting <k>=<v>` | `worldSetting` | defaults | With `--new-game`: set per-world difficulty (`ht`, `cod`, `gdm`, `ps`, `rs`, `bs`, `nnm`, `bl`, `ep`), repeatable. In JSON, pass an object (`worldSettings` also accepted). |
| `--max-players <0-200>` | `maxPlayers` | `0` (unlimited) | Max simultaneous players (reconnects are never refused). |
| `--spawn-towns "<list>"` | `spawnTowns` | none | Comma-separated extra starting towns (names or `TOWN` IDs) selectable at character creation. |
| `--characters-per-player <1-2048>` | `charactersPerPlayer` | `10` | Clans: character cap added per human player in a faction. |
| `--coop-faction-size <1-2048>` | `coopFactionSize` | `30` | Co-op: shared faction character limit. |
| `--coop-squad-size <1-2048>` | `coopSquadSize` | `20` | Co-op: max members per squad. |
| `--coop-max-squads <1-2048>` | `coopMaxSquads` | `10` | Co-op: max squads in the shared faction. |
| `--pause-when-empty` | `pauseWhenEmpty` | off | Pause the world clock when no players are connected. |
| `--admin-pause-key on\|off` | `adminPauseKey` | `off` | Allow admins to toggle pause with the pause key (Space); HUD pause buttons always work. |
| `--release-normal-speed on\|off` | `releaseNormalSpeed` | `off` | Withdraw a seat's non-forced 1x speed vote after 30 unpaused seconds out of combat. |
| `--player-quicksaves` | `playerQuicksaves` | off | Let seated players run `/quicksave` and `/quickload` (Clans: admins only), once per minute. |
| `--motd "<text>"` | `motd` | empty | Message box shown to players on join. |

### Player rules, PvP, chat and voice

| Flag | Config key | Default | What it does |
| --- | --- | --- | --- |
| `--freeze-offline` | `freezeOffline` | off | Pause offline factions' characters and bases (KO timers still tick). |
| `--no-offline-raids` | `noOfflineRaids` | off | Block hostile NPC campaigns against offline factions and recall active raids. |
| `--no-offline-war` | `noOfflineWar` | off | Block war declarations and unprovoked attacks against offline human factions. |
| `--offline-cages-open` | `offlineCagesOpen` | off | Offline clans' locked cages, poles and peelers do not hold other clans' player characters. |
| `--no-camera-leash` | `noCameraLeash` | off | Let non-admin cameras leave their faction. |
| `--force-camera-leash` | `forceCameraLeash` | on | Keep non-admin cameras near their faction regardless of client settings (overrides `--no-camera-leash`). |
| `--free-building-moves` | `freeBuildingMoves` | off | Follow each client's own build-gizmo move limit instead of clamping to half the building's size. |
| `--local-hidden-slots` | `localHiddenSlots` | off | Only the wearer's faction sees hidden gear slots (with both switches off, hostiles and PvP zones see full gear). |
| `--shared-hidden-slots` | `sharedHiddenSlots` | off | Honour hidden gear slots for everyone, even in PvP (last visibility switch wins). |
| `--dye-all-gear off\|per-item\|on` | `dyeAllGear` | `per-item` | Override clients' *Dye all colourable player gear* setting (`off` honours `dont colorise`, `on` dyes by default). |
| `--allow-non-latin-names` | `allowNonLatinNames` | off | Allow non-Latin scripts in new faction and building names. |
| `--interaction-time <0.01-100>` | `interactionTime` | `1` | Multiplier for lockpicking and lock/shackle cutting time (`0.5` = twice as fast). |
| `--mutual-war` | `mutualWar` | off | Require both factions to declare war before attacking, robbing or caging each other. |
| `--war-open-reinforcements` | `warOpenReinforcements` | off | Allow joining an active N-to-N war mid-war with only the joined side's war leader approving. |
| `--max-coalition-factions <0-64>` | `maxCoalitionFactions` | `0` (unlimited) | Max human factions allowed in one coalition. |
| `--no-sparring` | `noSparring` | off | Disable consensual 1v1 sparring until KO in Clans mode. |
| `--pvp-zone "<names>"` | `pvpZone` | `Bast` | Comma-separated biome groups (or `off`) where factions can fight and rob without war. |
| `--boss-loot-claim-seconds <0-600>` | `bossLootClaimSeconds` | `120` | Exclusive loot/carry window on a downed unique boss for the faction or coalition dealing >50% damage (`0` disables). |
| `--chat-local-radius <1-100000>` | `chatLocalRadius` | `2250` | Local chat range in X/Z world units. |
| `--player-chat-channels` | `playerChatChannels` | off | Allow non-admins to create and manage custom chat channels. |
| `--global-chat-opt-out` | `globalChatOptOut` | off | Allow players to opt out of Global chat (announcements still arrive). |
| `--no-meitou-chat-highlight` | `noMeitouChatHighlight` | off | Disable yellow chat-name highlight for players carrying a Meitou weapon. |
| `--no-voice` | `noVoice` | off | Disable proximity voice chat. |
| `--voice-radius <1-100000>` | `voiceRadius` | `chatLocalRadius` | Proximity voice chat range in world units. |

### Economy, shops and property

| Flag | Config key | Default | What it does |
| --- | --- | --- | --- |
| `--daily-restock` | `dailyRestock` | off | NPC traders restock at midnight each game day. |
| `--per-player-vendor-cats` | `perPlayerVendorCats` | off | Give each player faction its own share of each NPC trader's purse. |
| `--vendor-respawn` | `vendorRespawn` | off | Replace town shop vendors dead, caged or carried off for a game day. |
| `--daily-npc-wages` | `dailyNpcWages` | off | Top up ordinary NPC squads to starting wages on their first shopping attempt each game day. |
| `--npc-shopping-allowance <cats>` | `npcShoppingAllowance` | `2000` | Fallback daily cash top-up for unwaged NPC shopping squads (`0` disables). |
| `--npc-consume-purchases` | `npcConsumePurchases` | off | NPC shoppers consume purchased items immediately, including from player shops. |
| `--npc-price-ceiling <0-10000>` | `npcPriceCeiling` | `0` (off) | Max % of normal item price NPCs will pay at player shop counters (e.g. `150`). |
| `--no-player-shops` | `noPlayerShops` | off | Disable player shop counter purchases and orders (faction barter stays). |
| `--market-order-expiry <0-3650>` | `marketOrderExpiry` | `0` (off) | Expire inactive player shop buy orders after this many real days (goods and funds preserved). |
| `--hide-unfunded-buy-orders` | `hideUnfundedBuyOrders` | off | Hide unfunded player shop buy orders and cap advertised counts to affordable units. |
| `--suspend-abandoned-shops` | `suspendAbandonedShops` | off | Suspend shops of inactive or dissolved factions (uses `abandonedHouseReclaim` days; resumes on return). |
| `--town-property-upkeep <0-100>` | `townPropertyUpkeep` | `2` | Daily % upkeep (per game day, charged while online) on player-owned NPC-town real estate (`0` disables). |
| `--outpost-upkeep <t0,t1,t2,t3>` | `outpostUpkeep` | `250,500,1000,2000` (Clans), else `0` | Daily Cats per active player outpost by tier 0-3, charged while online (`0` disables; itemized in Plots). |
| `--offline-upkeep` | `offlineUpkeep` | off | Charge NPC-town property and outpost upkeep at midnight even when the faction is offline. |
| `--no-offline-rent` | `noOfflineRent` | off | Skip recurring house lease and inn rental charges while the tenant is offline. |
| `--rent-grace-hours <0-2400>` | `rentGraceHours` | `24` | Game hours an overdue house lease or inn rental rent is retried before ending (`0` ends immediately). |
| `--real-day-billing` | `realDayBilling` | off | Bill NPC-town property upkeep, outpost upkeep, house leases and inn rentals per real UTC day instead of per game day. |
| `--town-house-buyback <0-100>` | `townHouseBuyback` | `75` | % of current city price refunded when returning a town house (`0` disables). |
| `--max-houses-per-town <0-1000>` | `maxHousesPerTown` | `1` (0 unlimited) | Max houses one human faction may own or rent per town. |
| `--abandoned-house-reclaim <0-3650>` | `abandonedHouseReclaim` | `14` | Reclaim player-owned city houses after this many real days of clan inactivity (`0` disables). |
| `--abandoned-building-dismantle <0-3650>` | `abandonedBuildingDismantle` | `0` (off) | Dismantle solo, unallied inactive factions' player-built buildings after this many real days into a claimable stash. |
| `--remove-empty-outposts on\|off` | `removeEmptyOutposts` | `on` | Remove player outposts once no meaningful structures remain. |
| `--reclaim-notice <0-2400>` | `reclaimNotice` | `24` | Game hours of notice for eminent domain reclaims and landlord lease notices (`0` = immediate). |
| `--no-landlords` | `noLandlords` | off | Disable outpost house sales/transfers, eminent domain reclaims, and renting (town-house sales stay). |
| `--no-road-building` | `noRoadBuilding` | off | Block placing or moving exterior buildings within 25 m (250 world units) beyond any road's half-width. |

### World, bosses, loot and town recovery

| Flag | Config key | Default | What it does |
| --- | --- | --- | --- |
| `--learn-in-place` | `learnInPlace` | off | Blueprints and map items are read in place for the reader's faction and never move. |
| `--blueprint-recovery <0,1-60>` | `blueprintRecovery` | `0` (never) | Game days after a one-time loot blueprint's last copy is destroyed before it returns once in its container. |
| `--loot-respawn <0-2400>` | `lootRespawn` | `0` (never) | Game hours before missing nest/camp laid items return and opened town containers refill. |
| `--unique-respawn <0-2400>` | `uniqueRespawn` | `0` (never) | Game hours before missing town artifacts and special home items return to their containers. |
| `--nest-respawn <0-2400>` | `nestRespawn` | `0` (never) | Game hours after a nest is wiped out before it respawns. |
| `--relocate-nests` | `relocateNests` | off | With `--nest-respawn`: move freely placed nests to a new spot in their zone on respawn. |
| `--boss-attack-slots <1-5>` | `bossAttackSlots` | `1` | Max simultaneous melee attackers per NPC boss (replaces normal/race count; 1 while swinging/staggered). |
| `--boss-respawn <0-2400>` | `bossRespawn` | `0` (never) | Game hours before a dead, imprisoned or unconscious unique character respawns in its town. |
| `--boss-leash <0-500>` | `bossLeash` | `500` | Max pursuit distance in metres from home for bosses and guards (`0` disables). |
| `--boss-guards <1-10>` | `bossGuards` | `1` | Multiplier for a living unique character's home guard squads. |
| `--boss-guard-respawn <0-2400>` | `bossGuardRespawn` | `0` (never) | With `--boss-guards > 1`: game hours before depleted boss guards replenish. |
| `--boss-regear <0-2400>` | `bossRegear` | `72` | Game hours before a looted unique boss re-gears emptied slots unless kidnapped (`0` disables). |
| `--no-boss-assassination` | `noBossAssassination` | off | Prevent stealth KO and sleep-kidnapping on NPC unique characters. |
| `--bar-recruit-respawn <0-2400>` | `barRecruitRespawn` | `24` | Game hours before depleted non-unique bar recruit squads replenish (`0` disables). |
| `--npc-redress <0-2400>` | `npcRedress` | `24` | Game hours before an NPC stripped by a player re-gears emptied slots (`0` disables). |
| `--town-guard-respawn <0-2400>` | `townGuardRespawn` | `72` | Game hours before missing town guards are replaced (`0` disables). |
| `--police-respawn <0-2400>` | `policeRespawn` | `48` | Game hours before missing police chiefs and bounty collectors are replaced (`0` disables). |
| `--civilian-respawn <0-2400>` | `civilianRespawn` | `12` | Game hours per interval to restore one missing civilian per eligible town (`0` disables). |
| `--npc-prosthetics <0-2400>` | `npcProsthetics` | `72` | Game hours before NPCs with missing limbs get prosthetics (`0` disables). |
| `--npc-return-home <0-2400>` | `npcReturnHome` | `24` | Game hours of inactivity before stranded town residents return home (`0` disables). |
| `--prisoner-decay <0-2400>` | `prisonerDecay` | `12` | Game hours before dead NPC prisoners are removed from cages (`0` disables). |
| `--free-orphaned-slaves on\|off` | `freeOrphanedSlaves` | `on` | Free NPC slaves when their entire captor squad dies. |
| `--npc-gate-repair <0-2400>` | `npcGateRepair` | `24` | Game hours before damaged or broken NPC town gates auto-repair (`0` disables). |
| `--npc-door-repair on\|off` | `npcDoorRepair` | `on` | Repair damaged or destroyed non-gate NPC doors overnight at 03:00 game time. |
| `--npc-building-repair <0-2400>` | `npcBuildingRepair` | `24` | Game hours (empty to full) to gradually repair damaged NPC buildings out of combat (`0` disables). |
| `--npc-turret-repair <0-2400>` | `npcTurretRepair` | `48` | Game hours before broken NPC turret sites auto-repair (`0` disables). |
| `--no-takeovers` | `noTakeovers` | off | Prevent towns from switching to world-state override versions. |
| `--npc-relations-change` | `npcRelationsChange` | off | Allow deeds, crimes and dialogue to change NPC-to-NPC faction relations (fixed by default). |

### Network, administration, plugins and performance

| Flag | Config key | Default | What it does |
| --- | --- | --- | --- |
| `--listen <port>` | `listen` | off | Port to listen on (`27015` is always passed in Docker, overriding `listen` in JSON). |
| `--listen-bind <ip>` | `listenBind` | all | Bind IP for UDP (IPv4) or TCP (`127.0.0.1` for local-only; unused with `steam`). |
| `--transport udp\|tcp\|steam` | `transport` | `udp` | Network transport. For `tcp`, publish `27015/tcp` and join via `tcp://host:port`. |
| `--public` | `public` | off | With UDP: list in the public server browser (exposes server IP; UDP port must be reachable). |
| `--server-name "<text>"` | `serverName` | `Meitou server` | Name shown in the server browser (up to 48 characters). |
| `--public-port <1-65535>` | `publicPort` | `--listen` | External UDP port for `--public` when mapped or port-forwarded to a different port. |
| `--admin-port <1-65535>` | `adminPort` | off | Enable web administration on this port (requires `MEITOU_ADMIN_PASSWORD` or `adminPassword`). |
| `--admin-bind <ip>` | `adminBind` | `127.0.0.1` | Bind address for `--admin-port`. |
| *(file / env only)* | `adminPassword` | unset | Admin password for F10 login and web admin (`MEITOU_ADMIN_PASSWORD` overrides). |
| `--rcon-port <1-65535>` | `rconPort` | off | Enable Source RCON TCP listener (requires `MEITOU_RCON_PASSWORD` or `rconPassword`). |
| `--rcon-bind <ip>` | `rconBind` | `127.0.0.1` | Bind address for `--rcon-port`. |
| *(file / env only)* | `rconPassword` | unset | Source RCON password (`MEITOU_RCON_PASSWORD` overrides). |
| *(file / env only)* | `hostToken` | unset | Shared token granting in-game Host menu access (`MEITOU_HOST_TOKEN` overrides). |
| `--plugins-dir <dir\|off>` | `pluginsDir` | `<data>/plugins` | Folder for standalone server-only code plugins (`off` disables scanning). |
| `--no-feedback-saves` | `noFeedbackSaves` | off | Refuse attaching the server save to player feedback reports. |
| `--slowshift on\|off` | `slowshift` | `on` | Automatically drop from 30 to 15 simulation ticks per game second under sustained load. |
| `--send-rate <n>` | `sendRate` | `15` | Target state updates sent to clients per real second. |
| `--adaptive-send-rate on\|off` | `adaptiveSendRate` | `on` | Send 2 updates every 3 ticks when actual simulation rate drops below 15 TPS. |
| `--nav-prebake none\|towns\|all` | `navPrebake` | `towns` | Background navmesh prebake set from boot (`all` uses ~7.5 GB, capped at 1/3 process memory). |
| `--nav-prebake-radius <n>` | `navPrebakeRadius` | `0` | With `--nav-prebake towns`: extra land-zone ring radius around towns. |
| `--ragdoll-proxy on\|off` | `ragdollProxy` | `on` | Simulate whole-body ragdolls as a lightweight root body on the server (clients run full ragdolls). |
| `--animation-proxy on\|off` | `animationProxy` | `on` | Run only gameplay-coupled animation steps on the server (clients blend locally). |
| `--sim-threads <n>` | `simThreads` | auto | Fixed simulation worker thread count (`>= 1`; auto: P-cores when pinned, else `cores - 2` up to 16). |
| `--pin-cores on\|off` | `pinCores` | `on` | Linux hybrid CPUs: pin tick, sim workers and send threads to P-cores, background threads to E-cores. |
| `--huge-pages on\|off` | `hugePages` | `on` | Linux: promote anonymous heap mappings to 2 MiB pages via background `MADV_COLLAPSE`. |

### `meitou.server.json`

Put options in `meitou.server.json` inside `MEITOU_DATA_DIR` (`/data` in Docker), the working directory, or next to `MeitouClient.exe`. Comments and trailing commas are allowed. Command-line flags override matching JSON keys (except a switch set `true` in JSON cannot be turned off via CLI).

- Plain switches take `true` or `false`.
- `adminPauseKey`, `slowshift`, `adaptiveSendRate`, `freeOrphanedSlaves`, `npcDoorRepair`, and `removeEmptyOutposts` accept booleans or `"on"`/`"off"`.
- Other `on|off` options (`releaseNormalSpeed`, `ragdollProxy`, `animationProxy`, `pinCores`, `hugePages`) take `"on"` or `"off"` strings.
- Invalid JSON, unknown keys, or wrong value types exit with code `2`; ports that fail to bind exit with code `8`.

```json
{
  "playerMode": "clans",
  "maxPlayers": 8,
  "pauseWhenEmpty": true,
  "freezeOffline": true,
  "noOfflineRaids": true,
  "mutualWar": true,
  "dailyRestock": true,
  "motd": "Welcome!"
}
```

### Server-only plugins

Drop server-only code plugins into `<MEITOU_DATA_DIR>/plugins/<PluginName>/` (`/data/plugins/` in Docker; override with `--plugins-dir`). Each needs a `meitou.json` with `"apiVersion": 11`, `"serverOnly": true`, and its DLLs. No `.mod` file, `mods.cfg` edit, or client download is required.

## How clans play

- **Logging off**: characters (and carried NPCs) leave the world once safe (immediately in a town or own base, else after 60 game seconds out of combat) and return when a controlling player reconnects.
- **Squad control**: faction owners assign squad controllers and promote leaders (only leaders declare war). Leaving a clan selects the characters you brought in.
- **Allies and coalitions**: permanent allies and coalition members can repair each other's buildings, doors and gates.
- **Restart and dissolution**: when all your characters are dead or unconscious, **Restart** (HUD / Esc menu) starts a fresh clan. A clan with no members dissolves, freeing its name and ruining its buildings.

## Access, web admin, RCON and saves

- **Admins**: set `MEITOU_ADMIN_PASSWORD` or `"adminPassword"` in `meitou.server.json`. Log in via **F10**, then open **Players** (`O`). Admins can moderate, pause, announce (`/announce` or `/say`), and use cheats.
- **Host**: set the same secret in `MEITOU_HOST_TOKEN` (or `"hostToken"` in JSON) on server and client for in-game Host menu save/load controls.
- **Allowlist**: create `multiplayer/allowlist.txt` in the data folder (one player ID per line) or manage it with RCON `allow`/`disallow`.
- **Web administration**: set `adminPassword` + `--admin-port 8080`, then open `http://127.0.0.1:8080/` (username `admin`). Includes 7 tabs: **Overview** (24h load charts, live stats), **Economy** (flows, wealth, alerts, Player GDP via `economy.sqlite3`, 30-day retention), **Map** (live players, towns, property filters), **Chat** (channel filters, announcements), **Players** (moderation, bans, warnings), **History** (character & admin log via `characters.sqlite3`), and **Server** (saves, import, console). Anonymous player positions are also logged every 5s to `positions.sqlite3`. HTTP Basic is plaintext: keep loopback binding and use an SSH tunnel (in Docker: `--admin-bind 0.0.0.0` with `-p 127.0.0.1:8080:8080`).
- **Source RCON**: set `rconPassword` + `--rcon-port <port>` (default bind `127.0.0.1`; plaintext, use loopback/SSH/VPN). Compatible with `mcrcon`, `rcon-cli`, and game-server panels. Up to 8 connections, 5 min idle timeout, 5 wrong passwords lock the IP for 5 min.

> **Save before stopping.** Autosaves rotate every 10 minutes of unpaused play (`autosave0`-`2`). `docker stop` exits immediately without saving. Use **Host > Save**, the web console, or RCON `stop` first.

## Console and RCON commands

Web Console and Source RCON share the same commands (`help [command]` for usage). Mutating commands apply immediately (even paused) and log an `Admin` entry in character history.

**Placeholders:**
- `<player>`: identity (`key_...`, `steam_...`) or unambiguous name (quote names with spaces).
- `<who>`: `<player>` (selected), `<player> --char <name>`, `<player> --all`, or `--id <c:slot.gen>` (from `characters`/`npcs`).
- `<place>`: `<x> <z>`, town number/name (`towns`), or `@<player>` (lead character).

### Server, economy and saves

| Command | What it does |
| --- | --- |
| `help [command]` | List commands or show usage. |
| `status [--json]` | Version, players, game time, pause state, stop countdown. |
| `players [--json]` | Connected seats, identities, factions, ping, mute state. |
| `economy [--days <1-30>] [--json]` | Economy flows, wealth distribution, trade volumes, item cashflows, alerts. |
| `economy gdp [--days <1-30>] [--faction <name\|id>] [--json]` | Player production (GDP) and trade balance. |
| `saves [--json]` | List saves on the server. |
| `save [name]` / `load [name]` | Save (waits for disk write) or load (default `quicksave`). |
| `import [name] [--reset-positions] [--no-buildings] [--no-research] [--no-dead-npcs] [--no-relations]` | Import save into a fresh world (default `quicksave`, preserving all player factions). |
| `stop [--in <minutes> [reason...]] \| stop cancel` | Save as `shutdown` and exit (optionally with a timed countdown and announcements). |

### Moderation, allowlist and chat

| Command | What it does |
| --- | --- |
| `say <text...>` | Broadcast announcement in chat and on screen. |
| `channels [--json] \| add\|set\|delete\|allow-players\|global-opt-out\|reload ...` | Manage persistent custom chat channels and Global chat opt-out. |
| `kick <player>` | Disconnect player (10 min rejoin block). |
| `ban <player> <minutes\|0> [reason...] [--no-ip \| --ip <addr>]` | Ban by identity and IP (`0` = permanent). |
| `unban <player\|ip>` / `bans [search] [--json]` | Lift or list active bans. |
| `warn <player> <reason...>` / `warnings [player] [--json]` | Show warning until player types "I understand", or list warnings. |
| `mute <player>` / `unmute <player>` | Mute or unmute in chat. |
| `unstuck <player> [character\|--all] [--release]` | Relocate to nearest safe spot outside foreign towns (`--release` frees imprisoned characters). |
| `allowlist [--json]` / `allow <player> [name...] [--start]` / `disallow <player>` | View or edit allowlist (`--start` creates a new one). |

### Clans and coalitions

| Command | What it does |
| --- | --- |
| `clans [text] [--json]` | List player factions, cats, living characters, and member roles. |
| `givefaction <player> <clan>` | Assign an unplayed faction to a player or waiting guest. |
| `recoverowner <player>` | Make a connected player owner of their faction. |
| `clan rename <clan> <new name...>` / `clan kick <player>` | Rename a clan or remove a member. |
| `restartclan <player>` | Clans: restart player in a new clan (dissolves solo clan). |
| `coalitions [--json]` / `coalition kick\|leader\|disband <clan>` | List or manage coalitions. |

### Characters and cheats

| Command | What it does |
| --- | --- |
| `characters <player>` / `npcs <name...>` | List a player's characters or find up to 20 NPCs by substring. |
| `heal <who> [--limbs]` / `resuscitate <who>` | Heal (optionally restore limbs) or revive dead characters. |
| `kill <who>` / `kill --radius <m> <place> [--animals]` | Kill targets or non-player characters within radius (<= 2000 m). |
| `ko <who> [seconds]` / `wake <who>` | Knock out (default 30s) or wake characters. |
| `remove <who>` / `clearcorpses [radius <x> <z>]` | Delete characters immediately, or clear non-player corpses and severed limbs. |
| `maxstats <who>` / `setstat <who> <stat> <value>` | Set all stats to 100 or set one stat. |
| `hunger <who> <1-300>` / `damage <who> <cut>` | Set hunger or deal cut damage to a random body part. |
| `removelimb <who> [part id]` / `strip <who> [--backpack]` | Sever limbs or remove items. |
| `clear-bounties <who>` / `tp <who> <place>` | Clear bounties or teleport. |
| `rename <who> <new name...>` / `age <who> [0-1.5]` | Rename a character/animal or show/set animal age (`1` = adult). |
| `looks <who> [filter]` / `appearance <who> set\|copy\|race\|sex ...` | Inspect or edit humanoid appearance, race, or sex. |
| `give <who> "<item>" [qty] [quality] [--equip] [--maker <id\|name>] [--model <id\|name>] [--level <n>]` | Give items (qty 1-1000, quality 0-100) and optionally equip or fit robotic limbs. |
| `recruit <player> --id <c:slot.gen>` | Move character into player's faction and squad. |
| `spawn "<record>" <place> [--count <n>] [--faction <id\|name\|hostile> \| --player <p>]` | Spawn character, animal, or squad template. |
| `money <player> [delta]` | Show or adjust faction cats. |
| `research <player> all\|reset\|"<tech>" [--forget]` | Complete, reset, or forget research. |
| `cheat <player> <switch> <on\|off> [--radius <m>] [--animals]` | Toggle `stats1000`, `autoheal`, `gigachad`, `onepunch`, `nostumble`, `guard`, `hidename`, `controlnpcs`. |
| `relation <faction> <other\|all> [value]` | Show or set faction relation (-100 to 100). |

### World, towns and property

| Command | What it does |
| --- | --- |
| `time <hh:mm>\|+<hours>` | Advance clock forward (never backward). |
| `speed <pause\|0.25-10\|auto>` | Override speed votes and `--pause-when-empty` (`auto` restores votes). |
| `weather-sim <none\|dust\|acid\|off>` / `damagemult <0-100>` | Override simulated weather or global damage multiplier. |
| `explode <place> [--level <1-5\|name>]` | Trigger a blast hitting everyone nearby. |
| `drop "<item>" <place> [--qty <n>] [--quality <n>]` | Drop items on the ground. |
| `containers <place> [--radius <m>]` / `put <container id> "<item>" [--qty <n>]` | List nearby containers (default 50 m) or insert items. |
| `towns [text]` | List towns and outposts with number, name, owner and position. |
| `buildings <place> [--radius <m>] [--children] [--filter <text>]` | List up to 50 buildings (also accepts `--player <player\|clan>`). |
| `property <building id\|town number\|outpost name> <player>` | Transfer a house, outpost building, or outpost to a player's faction. |
| `reclaim <house id>` / `reclaim --player <player\|clan> [town] [--list]` | Reclaim town houses by eminent domain (or list them with `--list`). |
| `ruin <house id>` | Turn an unowned town house back into a ruin. |
| `respawnvendor <town>\|--all [--squads]` | Immediately respawn missing vendors (`vendorRespawn` on; `--squads` restores missing shop squads). |
| `build "<building>" <x> <z> --player <p> [--yaw <deg>]` | Place a finished building owned by a player's faction. |
| `dismantle <building id>` / `dismantle --all\|<place> --radius <m> [--player <p\|clan>]` | Dismantle one building (with refund) or bulk-dismantle into each faction's claimable HUD stash. |
| `unbuild <building id>` | Remove a player-built building without refund. |
