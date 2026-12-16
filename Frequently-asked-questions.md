Quick answers to the questions players ask most about MeitouClient.

## Contents

- [Getting started](#getting-started)
  - [How do I install MeitouClient?](#how-do-i-install-meitouclient)
  - [Which version should I play?](#which-version-should-i-play)
- [Saves](#saves)
  - [Where are my saves?](#where-are-my-saves)
  - [Can I play my saves from the original Kenshi?](#can-i-play-my-saves-from-the-original-kenshi)
- [Logs](#logs)
  - [Where is the log?](#where-is-the-log)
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

## Getting started

### How do I install MeitouClient?

You need your own copy of Kenshi installed first, from Steam, GOG or elsewhere. MeitouClient does not include the game's data.

1. Go to [meitou.kenshi.wiki](https://meitou.kenshi.wiki/) and download the launcher for your system: the Setup `.exe` for Windows, the AppImage for Linux, or the `.pkg` for macOS.
2. Run it. On first start it asks for two folders: where to install MeitouClient, and where Kenshi is. It usually finds Kenshi by itself; if not, press **Find**, or **Browse** to the folder that holds Kenshi's `data` folder. Press **Continue**.
3. Press **Install latest** at the bottom of the launcher, wait for the download, then press **Play**.

Your mods, saves and Kenshi install stay where they are. The launcher picks up the mods in Kenshi's `mods` folder and your Steam Workshop mods, and your original saves show up in the game's load list.

On macOS the packages are not signed yet, so macOS warns about them. Right-click the file and choose **Open**, then allow it in **System Settings**, **Privacy & Security** if macOS still asks.

---

### Which version should I play?

The newest stable version, which is what the launcher installs unless you change it. When a newer one comes out, the launcher offers to install it next to the Play button. The launcher keeps itself up to date too.

Nightly builds come out almost every day with the newest fixes, but nobody has tested them yet: they can crash or damage your saves. To try them, tick **Nightly builds** next to the Play button. Keep a copy of your saves first.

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

### Where is the log?

Open the launcher, go to **Versions**, select the version you play, and press **Open folder**. The log is the file `log.txt` in that folder. Each version keeps its own log, so pick the one you were playing. After a crash, the launcher also shows the log's path in the bar at the bottom of its window, near the Play button.

To find it yourself:

| System | Folder |
| --- | --- |
| Windows | `%LocalAppData%\Meitou\versions\<version>` |
| Linux | `~/.local/share/Meitou/versions/<version>` |
| macOS | `~/Library/Application Support/Meitou/versions/<version>` |

`<version>` is the name of the version you play, for example `0.27.1-nightly.20261209.2`. If you chose your own install folder, look in the `versions` folder inside it. On macOS, the log is inside the app: right-click `MeitouClient.app`, choose **Show Package Contents**, then open `Contents`, then `MacOS`.

---

### What's in the log? Is it safe to share?

Messages the game writes while it runs: what it loaded, warnings, and errors. Every time you start the game, it adds a line beginning with `====` and the date and time, and writes that session below it. Earlier sessions stay, with the newest at the bottom; once the log reaches about 10 MB, the oldest lines are removed.

It is safe to share: your user name is hidden in it and shows as `<username>`.

---

### How do I report a bug?

Press the **FEEDBACK** button at the top right of the game screen. Choose whether it is a bug, a feature request or something else, and describe it. The form always sends `log.txt` and the other logs, and can add a screenshot and your save. Fill in your Discord name or GitHub account so the developers can ask you about it: a report they cannot follow up on may be closed. If you report a bug another way, send `log.txt` from the version you were playing when it happened.

If you don't see the button, it may be turned off in the settings. It still shows on the title screen and while the Esc menu is open.

---

### What are log_actions.txt and log_dialogue.txt? Why can't I find them?

Two extra logs next to `log.txt`. `log_actions.txt` lists what characters set out to do, and `log_dialogue.txt` lists what characters said. The FEEDBACK form always sends both with your report.

`log_dialogue.txt` appears the first time a character says something in your game.

If `log_actions.txt` is missing, the action log is probably switched off. Load your game, press F10 (on a Mac, if F10 opens the settings instead, press Ctrl+F10), and in Tools, select **Action log** until it says `everyone`. From version 0.27.0 it is on each time you start the game; some older versions start with it off, so you need to switch it on every time. If it is still missing, open the launcher's **Settings** and remove `--action-log off` from **Launch arguments** if it is there.

---

## Settings, screenshots and pictures

### Where are my settings?

The game's settings are in the file `meitou.user.json`, in the Meitou folder itself. The launcher's **Open** button next to **Data folder** opens it.

The launcher's own settings are in the file `launcher.json`, in `%LocalAppData%\Meitou` on Windows (`~/.local/share/Meitou` on Linux, `~/Library/Application Support/Meitou` on macOS). It stays there even if you chose your own install folder.

---

### Where do my screenshots and photo mode pictures go?

Screenshots taken with F8 or Print Screen go to the `_screens` folder inside your Kenshi folder, the same place the original game puts them.

Photo mode pictures go to the `Meitou` folder inside your Pictures folder. The **Gallery** button in photo mode opens it.

---

## Mods

### Is MeitouClient compatible with RE_Kenshi?

No. RE_Kenshi works by changing the original Kenshi program while it runs. MeitouClient is a separate program written from scratch, so RE_Kenshi and its plugins have nothing in it to change. You don't need to uninstall RE_Kenshi: MeitouClient ignores it, so keep it if you still play the original Kenshi.

---

### Can I still use mods that need RE_Kenshi?

Often, yes. The mod's items, characters, textures and other content still load; only its plugin, the part that needs RE_Kenshi, does not run. Some plugins' features are already built into MeitouClient, and some plugins have a MeitouClient version on the Steam Workshop. The launcher's **Mods** page shows a **Get the port** button for those, and a **Request it** button for plugins that have neither.

---

These answers were checked against MeitouClient 0.27.1 (nightly of 9 December 2026), and against the source of MeitouClient 0.33.0 and Meitou Launcher 1.26.2 on 16 December 2026.
