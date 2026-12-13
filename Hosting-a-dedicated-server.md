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

## Change the rules

Add these options after the Docker image name or at the end of the Windows command. To change Docker settings, save first, run `docker stop meitou` and `docker rm meitou`, then repeat the edited command with the same volume.

| Option | What it does |
| --- | --- |
| `--player-mode coop` or `--player-mode clans` | New worlds default to co-op. Omit this on an existing world to keep its mode. |
| `--max-players 8` | Limit simultaneous players. Choose 1 to 200, or 0 for unlimited (default). |
| `--pause-when-empty` | Stop time when everyone leaves. |
| `--freeze-offline` | Pause a faction's characters and base activity when its last player leaves. |
| `--no-offline-raids` | Prevent NPC raids on offline factions and recall active raids. |
| `--force-camera-leash` | Keep each player's camera near their faction's characters. |
| `--mutual-war` | A war needs both factions to declare it. Until then they cannot attack, rob or cage each other. The host menu can switch it off. |
| `--pvp-zone "Bast"` | Biome groups (comma-separated) where factions can fight and rob each other without a war and start none. Bast by default; `off` for none. |
| `--interaction-time 0.5` | Scale how long lock picking and cutting locks or shackles take (0.5 is half as long; 0.01 to 100). |
| `--learn-in-place` | Blueprints are read where they lie, for the reader's faction, and never move. |
| `--vendor-respawn` | A town shop whose vendor has been gone for a game day gets a new one. |
| `--boss-respawn 72` | A unique character dead or imprisoned for that many game hours comes back in its town. 0 (default) never. |
| `--no-takeovers` | Towns never change to their taken-over versions, whatever happens to their factions. |
| `--no-player-shops` | Turn off buying from and ordering at other players' shop counters. Faction barter stays. |
| `--motd "Welcome to the server!"` | Greet every joining player in a message box. |
| `--transport tcp` | Switch from UDP to TCP. Open TCP instead, publish `-p 27015:27015/tcp` in Docker and join with `tcp://your-server-address:27015`. |

Everything except the PvP zone is off by default. [All launch options and performance settings](https://github.com/VlcekM/MeitouClient/blob/master/docs/launch-options.md).

### Keep the rules in a file

Instead of a long command, put the options in `meitou.server.json`: in the server data folder (`/data` in Docker), or next to `MeitouClient.exe`. Each key is the option's name in camelCase. Switches take `true`, other options a number or text. An option given on the command line wins over the file.

```json
{
  "playerMode": "clans",
  "maxPlayers": 8,
  "pauseWhenEmpty": true,
  "freezeOffline": true,
  "mutualWar": true,
  "interactionTime": 0.5,
  "motd": "Welcome!"
}
```

A typo or an unknown key stops the server at start with the reason in the log.

## How clans play

* **Logging off.** When a player leaves, their characters leave the world once safe: right away in a town or their own base, otherwise after 60 game seconds out of a fight. They come back when the player joins again.
* **Restart.** When all of a player's characters are dead or out cold, a **Restart** button appears at the top of the HUD (also in the Esc menu). It starts a new clan from the server's game start. A clan its player was alone in is dissolved.
* **Dissolved clans.** A clan nobody is left in dissolves and frees its name. Its buildings fall to ruin and any nearby faction can claim them.
* **Leaders.** The faction owner picks who controls each squad and promotes leaders. Only leaders declare war.

## Manage access and saves

* **Admins** can kick, mute, ban, pause a clan server and use cheats. Set `MEITOU_ADMIN_PASSWORD` on the server before launch. In Docker, pass `-e MEITOU_ADMIN_PASSWORD` before the image name to inherit it from your shell. Log in with **F10**, then open **Players** (or press **O**).
* **Host** privileges include manual saves and loads. Set the same secret `MEITOU_HOST_TOKEN` on the server and your own client. In Docker, pass `-e MEITOU_HOST_TOKEN` before the image name. Connect with `MeitouClient.exe --connect your-server-address:27015`.
* **Invite only** is enabled by creating `multiplayer/allowlist.txt` in the server data folder (`/data` in Docker). Add one player ID per line. Anyone refused sees their ID and can send it to you.
* **Status page.** With `-e MEITOU_CONTROL_DIR=/data/control`, the `server-status` command on the [control channel](https://github.com/VlcekM/MeitouClient/blob/master/docs/dedicated-server.md#contract) replies with the version, connected players, day, clock and whether the game is paused.

> **Save before stopping.** By default the server rotates three autosaves every 10 minutes of unpaused play. `docker stop` does not save. Use **Host > Save** first.
>
> **Clans are experimental.** Expect rough edges; keep backups of the `save` folder.
