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

Check startup with `docker logs -f meitou`. Docker starts a new world on first run and loads the newest save on later starts. Keep the `meitou-data` volume. It holds saves, settings and logs.

## Or start on Windows

Open PowerShell in your MeitouClient folder. Set the path to your Kenshi install.

```powershell
$env:KENSHI_PATH = 'D:\Games\Kenshi'
.\MeitouClient.exe --server --no-gpu --listen 27015 --new-game --player-mode clans --max-players 8 --pause-when-empty --freeze-offline --no-offline-raids
```

**Next time, replace `--new-game` with `--continue`** to resume the newest save, or use `--load "D:\Saves\MyWorld"` to pick one.

## Join the game

1. Allow **UDP 27015** through the server firewall. If hosting from home, forward that UDP port to the server PC for internet play.
2. Use the same MeitouClient build, mods and load order as the server. Docker reads `data/mods.cfg` from the mounted install.
3. Open **Multiplayer > Join** and enter `your-server-address:27015`. On the server PC, use `127.0.0.1:27015`.

## Server settings

Add these options after the Docker image name or at the end of the Windows command, or put their config keys in `meitou.server.json`. To change Docker command-line flags, save first, run `docker stop meitou` and `docker rm meitou`, then repeat the edited command with the same volume.

### Session and rules

| Option | Config key | What it does |
| --- | --- | --- |
| `--player-mode coop` or `clans` | `playerMode` | New worlds default to co-op. Omit this on an existing world to keep its mode. |
| `--max-players 8` | `maxPlayers` | Limit simultaneous players. Choose 1 to 200, or 0 for unlimited (default). |
| `--pause-when-empty` | `pauseWhenEmpty` | Stop time when everyone leaves. |
| `--release-normal-speed on\|off` | `releaseNormalSpeed` | `on` (default) withdraws a player's non-forced 1x speed vote after 30 unpaused seconds while their faction is not in combat. |
| `--freeze-offline` | `freezeOffline` | Pause a faction's characters and base activity when its last player leaves. |
| `--no-offline-raids` | `noOfflineRaids` | Prevent NPC raids on offline factions and recall active raids. |
| `--offline-cages-open` | `offlineCagesOpen` | An offline clan's locked cages, poles and peelers do not hold other clans' player characters. |
| `--force-camera-leash` | `forceCameraLeash` | Keep each player's camera near their faction's characters. |
| `--mutual-war` | `mutualWar` | A war needs both factions to declare it. Until then they cannot attack, rob or cage each other. The host menu can switch it off. |
| `--pvp-zone "Bast"` | `pvpZone` | Biome groups (comma-separated) where factions can fight and rob each other without a war and start none. `Bast` by default; `off` for none. |
| `--interaction-time 0.5` | `interactionTime` | Scale how long lock picking and cutting locks or shackles take (`0.5` is half as long; `0.01` to `100`, default `1`). |
| `--motd "Welcome!"` | `motd` | Greet every joining player in a message box. |

### World, loot and property

| Option | Config key | What it does |
| --- | --- | --- |
| `--learn-in-place` | `learnInPlace` | Blueprints are read where they lie, for the reader's faction, and never move. |
| `--blueprint-recovery 7` | `blueprintRecovery` | An ordinary blueprint from a one-time loot site returns once in its container that many game days after its last copy anywhere was destroyed (`1` to `60`; `0` default, never). |
| `--daily-restock` | `dailyRestock` | Traders restock 24 game hours after the first trade a player opens since their last restock. |
| `--vendor-respawn` | `vendorRespawn` | A town shop whose vendor has been dead, caged or carried off for a game day gets a new one. |
| `--boss-respawn 72` | `bossRespawn` | A unique character dead or imprisoned for that many game hours comes back in its town (`0` to `2400`; `0` default, never). |
| `--nest-respawn 72` | `nestRespawn` | A wiped-out nest stands again as a new nest after that many game hours (`0` to `2400`; `0` default, never). |
| `--loot-respawn 72` | `lootRespawn` | Missing laid items in nests and camps return after that many game hours, and opened town containers refill after that many game hours (`0` to `2400`; `0` default, never). |
| `--unique-respawn 72` | `uniqueRespawn` | Missing town artifacts and special home items return to their containers after that many game hours (`0` to `2400`; `0` default, never). |
| `--no-takeovers` | `noTakeovers` | Towns never change to their taken-over versions, whatever happens to their factions. |
| `--reclaim-notice 24` | `reclaimNotice` | Notice in game hours for eminent domain house reclaims and landlord lease notices (`0` to `2400`, default `24`; `0` is immediate). |
| `--no-landlords` | `noLandlords` | Disable outpost house sales and transfers, eminent domain reclaims and house renting. Town-house sales stay. |
| `--no-player-shops` | `noPlayerShops` | Turn off buying from and ordering at other players' shop counters. Faction barter stays. |

### Administration, network and performance

| Option | Config key | What it does |
| --- | --- | --- |
| `--listen 27015` | `listen` | Port to listen on for clients. In Docker, `--listen 27015` is always passed, so `listen` in `meitou.server.json` is ignored. |
| `--transport tcp` | `transport` | Switch from `udp` (default) to `tcp` (or `steam`). For TCP, open TCP instead, publish `-p 27015:27015/tcp` in Docker and join with `tcp://your-server-address:27015`. |
| `--admin-port 8080` | `adminPort` | Enable the web administration dashboard on this port (`1` to `65535`; requires `MEITOU_ADMIN_PASSWORD`). |
| `--admin-bind 127.0.0.1` | `adminBind` | HTTP bind address for `--admin-port` (default `127.0.0.1`). |
| `--rcon-port 27016` | `rconPort` | Enable Source RCON on this TCP port (`1` to `65535`; requires `MEITOU_RCON_PASSWORD`). |
| `--rcon-bind 127.0.0.1` | `rconBind` | TCP bind address for `--rcon-port` (default `127.0.0.1`). |
| `--send-ticks 2` | `sendTicks` | Simulation ticks between state updates sent to clients (default `2`, which is 15 Hz at the 30 Hz tick). |
| `--nav-prebake towns` | `navPrebake` | Zones whose navmesh is loaded or built in the background from boot: `towns` (default), `all` (~20 GB RAM), or `none` (on demand). |
| `--nav-prebake-radius 0` | `navPrebakeRadius` | With `--nav-prebake towns`, also prebake land zones within this many zones of each town (default `0`). |
| `--ragdoll-proxy on\|off` | `ragdollProxy` | `on` (default) uses a lightweight proxy body for ragdolls on the server while clients simulate full ragdolls; `off` simulates full ragdolls on the server. |

Switches are off by default unless noted above. See [Environment variables and flags](Environment-variables-and-flags) or [docs/launch-options.md](https://github.com/VlcekM/MeitouClient/blob/master/docs/launch-options.md) for all launch options.

### Keep the settings in a file

Instead of a long command, put the options in `meitou.server.json`: in the server data folder (`/data` in Docker), or next to `MeitouClient.exe`. Each key is the option's name in camelCase (as listed in the **Config key** column above). Switches take `true` or `false`, other options a number or text. JSON comments and trailing commas are allowed. An option given on the command line wins over the file, though a switch set to `true` in the file cannot be turned off from the command line.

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

A typo, unknown key or wrong value type stops the server at start with exit code 2 and the reason in the log.

## How clans play

* **Logging off.** When a player leaves, their characters leave the world once safe: right away in a town or their own base, otherwise after 60 game seconds out of a fight. They come back when the player joins again.
* **Restart.** When all of a player's characters are dead or out cold, a **Restart** button appears at the top of the HUD (also in the Esc menu). It starts a new clan from the server's game start. A clan its player was alone in is dissolved.
* **Dissolved clans.** A clan nobody is left in dissolves and frees its name. Its buildings fall to ruin and any nearby faction can claim them.
* **Leaders.** The faction owner picks who controls each squad and promotes leaders. Only leaders declare war.

## Manage access and saves

* **Admins** can kick, mute, ban, pause a clan server, announce in chat (`/announce <text>` or `/say <text>`) and use cheats. Set `MEITOU_ADMIN_PASSWORD` on the server before launch. In Docker, pass `-e MEITOU_ADMIN_PASSWORD` before the image name to inherit it from your shell. Log in with **F10**, then open **Players** (or press **O**).
* **Host** privileges include manual saves and loads. Set the same secret `MEITOU_HOST_TOKEN` on the server and your own client. In Docker, pass `-e MEITOU_HOST_TOKEN` before the image name. Connect with `MeitouClient.exe --connect your-server-address:27015`.
* **Invite only** is enabled by creating `multiplayer/allowlist.txt` in the server data folder (`/data` in Docker). Add one player ID per line. Anyone refused sees their ID and can send it to you.
* **Web administration** is enabled by setting `MEITOU_ADMIN_PASSWORD` and `--admin-port 8080` (or `adminPort` in `meitou.server.json`). Open `http://127.0.0.1:8080/` and sign in as `admin` with that password. It provides a live player map, chat, server console, save/load controls and searchable character history (`characters.sqlite3`). HTTP Basic sends credentials in clear text: keep the default `127.0.0.1` bind and use an SSH tunnel for remote access, or in Docker use `--admin-bind 0.0.0.0` with `-p 127.0.0.1:8080:8080`. Dedicated servers ignore the file control channel (`MEITOU_CONTROL_DIR`).
* **Source RCON** is enabled by setting `MEITOU_RCON_PASSWORD` and `--rcon-port <port>` (or `rconPort`). It binds to `127.0.0.1` by default (`--rcon-bind` changes it; Source RCON sends passwords in plaintext, so expose it only over loopback, SSH tunnel or VPN). Works with standard clients (`mcrcon`, `rcon-cli`, game-server panels) and supports `help`, `status`, `players`, `bans`, `saves`, `say`, `kick`, `ban`, `unban`, `mute`, `unmute`, `unstuck`, `save`, `load` and `stop`.

> **Save before stopping.** By default the server rotates three autosaves every 10 minutes of unpaused play. `docker stop` does not save. Use **Host > Save**, the web console, or RCON `stop` (which saves as `shutdown` and exits cleanly) first.
>
> **Clans are experimental.** Expect rough edges; keep backups of the `save` folder.
