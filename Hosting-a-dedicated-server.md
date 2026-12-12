A dedicated server runs the world and saves it even when the host leaves. Players can come and go.

* **Co-op** gives everyone control of one faction. Anyone can pause.
* **Clans** gives each new player a faction. Friends can join the same clan. Time runs at 1x.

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
| `--motd "Welcome to the server!"` | Send a private chat greeting on every join. |
| `--transport tcp` | Switch from UDP to TCP. Open TCP instead, publish `-p 27015:27015/tcp` in Docker and join with `tcp://your-server-address:27015`. |

The pause, offline protection and camera rules are off by default. [All launch options and performance settings](https://github.com/VlcekM/MeitouClient/blob/master/docs/launch-options.md).

## Manage access and saves

* **Admins** can kick, mute, ban and use cheats. Set `MEITOU_ADMIN_PASSWORD` on the server before launch. In Docker, pass `-e MEITOU_ADMIN_PASSWORD` before the image name to inherit it from your shell. Log in with **F10**, then open **Players**.
* **Host** privileges include manual saves and loads. Set the same secret `MEITOU_HOST_TOKEN` on the server and your own client. In Docker, pass `-e MEITOU_HOST_TOKEN` before the image name. Connect with `MeitouClient.exe --connect your-server-address:27015`.
* **Invite only** is enabled by creating `multiplayer/allowlist.txt` in the server data folder (`/data` in Docker). Add one player ID per line. Anyone refused sees their ID and can send it to you.

> **Save before stopping.** By default the server rotates three autosaves every 10 minutes of unpaused play. `docker stop` does not save. Use **Host > Save** first.
>
> **Clans are experimental.** Buildings survive a reload, but [items and machine stock inside them can be lost](https://github.com/VlcekM/MeitouClient/blob/master/docs/formats/save.md#clans).
