Quick answers to the questions players ask most about MeitouClient.

## Contents

- [Most asked](#most-asked)
  - [How to play MP?](#how-to-play-mp)
  - [Where is the log file?](#where-is-the-log-file)
- [Getting started](#getting-started)
  - [How do I install MeitouClient?](#how-do-i-install-meitouclient)
  - [Which version should I play?](#which-version-should-i-play)
- [Multiplayer](#multiplayer)
  - [Does MeitouClient have multiplayer? How does it work?](#does-meitouclient-have-multiplayer-how-does-it-work)
  - [How is this different from Anarchy's Kenshi Multiplayer mod?](#how-is-this-different-from-anarchys-kenshi-multiplayer-mod)
- [Saves](#saves)
  - [Where are my saves?](#where-are-my-saves)
  - [Can I play my saves from the original Kenshi?](#can-i-play-my-saves-from-the-original-kenshi)
- [Logs](#logs)
  - [What's in the log? Is it safe to share?](#whats-in-the-log-is-it-safe-to-share)
  - [How do I report a bug?](#how-do-i-report-a-bug)
  - [What are log_actions.txt and log_dialogue.txt? Why can't I find them?](#what-are-log_actionstxt-and-log_dialoguetxt-why-cant-i-find-them)
- [Settings, screenshots and pictures](#settings-screenshots-and-pictures)
  - [Where are my settings?](#where-are-my-settings)
  - [Where do my screenshots and photo mode pictures go?](#where-do-my-screenshots-and-photo-mode-pictures-go)
- [Mods](#mods)
  - [Is MeitouClient compatible with RE_Kenshi?](#is-meitouclient-compatible-with-re_kenshi)
  - [Can I still use mods that need RE_Kenshi?](#can-i-still-use-mods-that-need-re_kenshi)

---

## Most asked

### How to play MP?

You can join public servers directly from the launcher's **Servers** tab, or start multiplayer from the game's title screen.

On the title screen, choose **Multiplayer (experimental)**. The first time, it warns that multiplayer is still in development and asks you to choose a name, which the other players see (the game no longer uses your system username automatically).

**From the launcher:** open the **Servers** tab to browse public servers, mark favorites (which stay at the top), and click the mod count or info icon to inspect a server's load order. Pressing **Join** starts the game with that server's mod order for that session without overwriting your usual mod list (it asks first before enabling disabled C# code mods). The **Continue** button also returns to your last multiplayer server when that join is newer than your latest local save.

**Join the Meitou Community Server:** open **Join game**, enter `88.99.198.154:27015`, and press **Join** (or pick it from the launcher's **Servers** list). It runs the latest stable version of MeitouClient in **Clans** mode with vanilla Kenshi (no mods).

**Host a game:** open **Host game**:

1. Pick a save under **Game to host**, or **New game**. Saves from the original Kenshi work too.
2. Choose **Co-op** or **Clans**, and under **Connection** choose how your friends reach you:
   - **Steam** is the easiest if everyone plays the Steam copy of Kenshi. Nothing needs setting up on your router: your friends join you from their Steam friends list or an invite.
   - **UDP** (or **TCP**) works with any copy of Kenshi. Friends join with your address and port (27015 by default). Over the internet, you need to forward that port on your router to your computer.
3. Press **Host**. The game starts the server in the background and puts you in it.

To save during the game, open the Esc menu and choose **Host menu** (non-host players see **Players**): it has the save and load buttons, the list of players, and the choice between co-op and clans. When you leave, the game saves the world and stops the server.

**Join a friend or another server:**

- **Steam:** start MeitouClient first, then right-click your friend in the Steam friends list and choose **Join Game**, or accept their invite.
- **Address:** open **Join game**, type the host's address and port (for example `88.99.198.154:27015`) or paste a `meitou://join/` invite link they sent you, and press **Join**. Servers you joined before are listed under **Recent servers**.

---

### Where is the log file?

Open the launcher, go to **Versions**, select the version you play, and press **Open folder**. The log is the file `log.txt` in that folder. Each version keeps its own log, so pick the one you were playing. After a crash, the launcher also shows the log's path in the bar at the bottom of its window, near the Play button.

To find it yourself:

| System | Folder |
| --- | --- |
| Windows | `%LocalAppData%\Meitou\versions\<version>` |
| Linux | `~/.local/share/Meitou/versions/<version>` |
| macOS | `~/Library/Application Support/Meitou/versions/<version>` |

`<version>` is the name of the version you play, for example `0.44.2` (legacy macOS 13 builds live in `versions-legacy/` instead of `versions/`). If you chose your own install folder, look in the `versions` folder inside it. On macOS, the log is inside the app: right-click `MeitouClient.app`, choose **Show Package Contents**, then open `Contents`, then `MacOS`.

---

## Getting started

### How do I install MeitouClient?

You need your own copy of Kenshi installed first, from Steam, GOG or elsewhere. MeitouClient does not include the game's data.

1. Go to [meitou.kenshi.wiki](https://meitou.kenshi.wiki/) and download the launcher for your system:
   - **Windows:** the Setup `.exe` (`MeitouLauncher-win-x64-Setup.exe`)
   - **Linux:** the AppImage (`MeitouLauncher-linux-x64.AppImage`)
   - **macOS 14 or later (standard, .NET 11):** the Apple silicon or Intel `.pkg`
   - **macOS 13 Ventura (legacy, .NET 10):** the legacy Apple silicon or Intel `.pkg` (`MeitouLauncherLegacy`), which installs matching legacy game builds into `versions-legacy/`
2. Run it. On first start it asks for two folders: where to install MeitouClient, and where Kenshi is. It usually finds Kenshi by itself; if not, press **Find**, or **Browse** to the folder that holds Kenshi's `data` folder. Press **Continue**.
3. Press **Install latest** at the bottom of the launcher, wait for the download, then press **Play**.

Your mods, saves and Kenshi install stay where they are. The launcher picks up the mods in Kenshi's `mods` folder and your Steam Workshop mods, and your original saves show up in the game's load list.

On macOS the packages are not notarized yet, so Gatekeeper warns about them. Right-click the file and choose **Open**, then allow it in **System Settings**, **Privacy & Security** if macOS still asks.

On Windows 11, Smart App Control may block an unsigned DLL; if the game reports that a file was blocked, turn Smart App Control off to run it.

---

### Which version should I play?

The newest stable version, which is what the launcher installs unless you change it. When a newer one comes out, the launcher offers to install it next to the Play button. The launcher keeps itself up to date too.

Nightly builds come out almost every day with the newest fixes, but nobody has tested them yet: they can crash or damage your saves. To try them, tick **Nightly builds** next to the Play button. Keep a copy of your saves first.

---

## Multiplayer

### Does MeitouClient have multiplayer? How does it work?

Yes. It is built into the game, so you don't need a mod. It is still experimental, so expect bugs, and keep a copy of any save you care about.

One computer runs the world and everyone else connects to it. Every player needs their own copy of Kenshi, the same version of MeitouClient (clients and servers must use the same multiplayer protocol), and the same mods in the same load order. When you join through the launcher's **Servers** tab, Meitou uses the server's mod order for that session while keeping your normal mod list untouched (asking before enabling any disabled C# code mods). If your mods don't match when joining in-game, the game shows what differs; if the missing mods are on the Steam Workshop, one button downloads them and joins without changing your own mod list. Mods that are not on the Workshop need copying by hand.

There are two ways to play:

- **Co-op:** everyone controls the same faction together, and anyone can pause.
- **Clans:** each player gets a faction of their own, and friends can join the same one. Players vote on the game speed (the slowest vote wins), and only an admin can pause.

For a world that keeps running when you are not playing, see [Hosting a dedicated server](Hosting-a-dedicated-server).

---

### How is this different from Anarchy's Kenshi Multiplayer mod?

They are separate projects, and they can't connect to each other.

- **Anarchy's mod** is a mod for the original Kenshi. You join its author's public servers, which hold up to 200 players in one shared world, with an account you create in the game.
- **MeitouClient's multiplayer** is part of MeitouClient. You can join public servers from the launcher's **Servers** tab (such as the community server at `88.99.198.154:27015`), host your own games for friends, or run your own dedicated server. You can play any save, choose co-op or clans, and use any mods, as long as everyone uses the same ones.

---

## Saves

### Where are my saves?

Open the MeitouClient launcher, go to **Settings**, and press **Open** next to **Data folder**. Your saves are in the `save` folder there.

To find them yourself:

| System | Folder |
| --- | --- |
| Windows | `%LocalAppData%\Meitou\save` |
| Linux | `~/.local/share/Meitou/save` |
| macOS | `~/Library/Application Support/Meitou/save` |

On Windows, paste the path into the address bar of File Explorer and press Enter. If you chose your own install folder, they are in the `save` folder inside it instead (for example `D:\Games\Meitou\save`).

---

### Can I play my saves from the original Kenshi?

Yes. They show up in MeitouClient's load list. When you save again, the new save goes into MeitouClient's own save folder.

---

## Logs

### What's in the log? Is it safe to share?

Messages the game writes while it runs: what it loaded, warnings, and errors. Every time you start the game, it adds a line beginning with `====` and the date and time, and writes that session below it. Earlier sessions stay, with the newest at the bottom; once a player log reaches 10 MiB, it is trimmed to the newest 8 MiB (dedicated servers cap at 200 MiB, trimmed to 160 MiB; override with `MEITOU_LOG_CAP_MB`).

On Windows, if a previous run crashed natively (cutting `log.txt` off abruptly), the next start reads Windows Error Reporting and .NET Runtime crash records into `crash` lines at the top of the new session.

It is safe to share: your user name is hidden in it and shows as `<username>` (and legacy automatic player names as `player-<username>`).

---

### How do I report a bug?

Press the **FEEDBACK** button at the top right of the game screen. Choose whether it is a bug, a feature request or something else, and describe it. The form always sends `log.txt`, `log_actions.txt` and `log_dialogue.txt`, and can add a screenshot, a navmesh screenshot, and your save. Save names you chose are automatically redacted in uploaded logs, `meitou.user.json`, and the report text (shown as `<save-...>` hashes).

In multiplayer, the server creates and uploads an anonymized save (player IDs become `player-1`, `player-2`, and so on) unless the server was started with `--no-feedback-saves`.

Opening the form checks whether a newer version is available and warns if you are out of date. When reporting a bug with active mods, the form reminds you to check whether the issue happens without mods (with an extra warning when 100 or more mods are active).

Fill in your Discord name or GitHub account so the developers can ask you about it: a report they cannot follow up on may be closed. If you report a bug another way, send `log.txt` from the version you were playing when it happened.

If you don't see the button, it may be turned off in the settings. It still shows on the title screen and while the Esc menu is open.

---

### What are log_actions.txt and log_dialogue.txt? Why can't I find them?

Two extra logs next to `log.txt`. `log_actions.txt` lists what characters set out to do, and `log_dialogue.txt` lists what characters said. The FEEDBACK form always sends both with your report.

`log_dialogue.txt` appears the first time a character says something in your game.

If `log_actions.txt` is missing, the action log is probably switched off. Load your game, press F10 (on a Mac using Metal, F10 opens the settings instead, so press Ctrl+F10), and in Tools, select **Action log** until it says `everyone`. From version 0.27.0 it is on each time you start the game; some older versions start with it off, so you need to switch it on every time. If it is still missing, open the launcher's **Settings** and remove `--action-log off` from **Launch arguments** if it is there.

---

## Settings, screenshots and pictures

### Where are my settings?

The game's settings are in the file `meitou.user.json`, in the Meitou data folder. The launcher's **Open** button next to **Data folder** opens it.

The launcher's own settings are in the file `launcher.json`, in `%LocalAppData%\Meitou` on Windows (`~/.local/share/Meitou` on Linux, `~/Library/Application Support/Meitou` on macOS). It stays there even if you chose your own install folder.

---

### Where do my screenshots and photo mode pictures go?

Screenshots taken with F8 or Print Screen are saved as timestamped PNGs (`Meitou yyyy-MM-dd HH-mm-ss.png`) in the `Meitou` folder inside your OS Pictures folder (`Pictures/Meitou`, or `XDG_PICTURES_DIR/Meitou` on Linux). They only fall back to `_screens/screenshot_<n>.png` inside the install folder if your OS provides neither a Pictures folder nor a user profile.

Photo mode pictures go to the same `Meitou` folder inside your Pictures folder. The **Gallery** button in photo mode opens it.

---

## Mods

### Is MeitouClient compatible with RE_Kenshi?

No. RE_Kenshi works by changing the original Kenshi program while it runs. MeitouClient is a separate program written from scratch, so RE_Kenshi and its plugins have nothing in it to change. You don't need to uninstall RE_Kenshi: MeitouClient ignores it, so keep it if you still play the original Kenshi.

---

### Can I still use mods that need RE_Kenshi?

Often, yes. The mod's items, characters, textures and other content still load; only its plugin, the part that needs RE_Kenshi, does not run. Some plugins' features are already built into MeitouClient, and some plugins have a MeitouClient version on the Steam Workshop. The launcher's **Mods** page shows a **Get the port** button for those, **Get missing ports** to ask once for every listed RE_Kenshi mod that lacks its port, and a **Request it** button for plugins that have neither. In launcher v1.30.0 and newer, you can also enable **Leave new mods disabled** so new subscriptions and local mods wait for your review (ports subscribed through the launcher still start enabled). See [RE_Kenshi compatibility](RE_Kenshi-compatibility) for details.

---

These answers were checked against the source of MeitouClient 0.44.2 and Meitou Launcher 1.30.0 on 22 December 2026.