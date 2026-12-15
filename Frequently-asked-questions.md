Quick answers to the questions players ask most about MeitouClient.

## Contents

- [Saves](#saves)
  - [Where are my saves?](#where-are-my-saves)
  - [Where are my saves on my computer?](#where-are-my-saves-on-my-computer)
  - [I chose my own install folder. Where are my saves?](#i-chose-my-own-install-folder-where-are-my-saves)
  - [Can I play my saves from the original Kenshi?](#can-i-play-my-saves-from-the-original-kenshi)
- [Logs](#logs)
  - [Where is the log?](#where-is-the-log)
  - [Where is the log on my computer?](#where-is-the-log-on-my-computer)
  - [I have more than one version installed. Which log do I want?](#i-have-more-than-one-version-installed-which-log-do-i-want)
  - [The game crashed. Where is the log?](#the-game-crashed-where-is-the-log)
  - [What's in the log?](#whats-in-the-log)
  - [How far back does the log go?](#how-far-back-does-the-log-go)
  - [Is it safe to share my log?](#is-it-safe-to-share-my-log)
  - [Which log do I send with a bug report?](#which-log-do-i-send-with-a-bug-report)
  - [What is the easiest way to report a bug?](#what-is-the-easiest-way-to-report-a-bug)
  - [I don't see the FEEDBACK button.](#i-dont-see-the-feedback-button)
  - [What are log_actions.txt and log_dialogue.txt?](#what-are-log_actionstxt-and-log_dialoguetxt)
  - [I can't find log_actions.txt.](#i-cant-find-log_actionstxt)
  - [I can't find log_dialogue.txt.](#i-cant-find-log_dialoguetxt)
- [Settings](#settings)
  - [Where are my game settings?](#where-are-my-game-settings)
  - [Where are the launcher's settings?](#where-are-the-launchers-settings)
- [Pictures](#pictures)
  - [Where do my screenshots go?](#where-do-my-screenshots-go)
  - [Where do my photo mode pictures go?](#where-do-my-photo-mode-pictures-go)
- [Mods](#mods)
  - [Is MeitouClient compatible with RE_Kenshi?](#is-meitouclient-compatible-with-re_kenshi)
  - [Can I still use mods that need RE_Kenshi?](#can-i-still-use-mods-that-need-re_kenshi)
  - [Do I need to uninstall RE_Kenshi?](#do-i-need-to-uninstall-re_kenshi)

---

## Saves

### Where are my saves?

Open the MeitouClient launcher, go to **Settings**, and press **Open** next to **Data folder**. Your saves are in the `save` folder there.

---

### Where are my saves on my computer?

| System | Folder |
| --- | --- |
| Windows | `%LocalAppData%\Meitou\save` |
| Linux | `~/.local/share/Meitou/save` |
| macOS | `~/Library/Application Support/Meitou/save` |

On Windows, paste the path into the address bar of File Explorer and press Enter.

---

### I chose my own install folder. Where are my saves?

In the `save` folder inside the folder you chose. For example, if you chose `D:\Games\Meitou`, your saves are in `D:\Games\Meitou\save`.

---

### Can I play my saves from the original Kenshi?

Yes. They show up in MeitouClient's load list. When you save again, the new save goes into MeitouClient's own save folder.

---

## Logs

### Where is the log?

Open the launcher, go to **Versions**, select the version you play, and press **Open folder**. The log is the file `log.txt` in that folder.

---

### Where is the log on my computer?

| System | Folder |
| --- | --- |
| Windows | `%LocalAppData%\Meitou\versions\<version>` |
| Linux | `~/.local/share/Meitou/versions/<version>` |
| macOS | `~/Library/Application Support/Meitou/versions/<version>` |

`<version>` is the name of the version you play, for example `0.27.1-nightly.20261209.2`. If you chose your own install folder, look in the `versions` folder inside it.

On macOS, the log is inside the app: right-click `MeitouClient.app`, choose **Show Package Contents**, then open `Contents`, then `MacOS`.

---

### I have more than one version installed. Which log do I want?

Each version keeps its own log. Open the folder of the version you were playing.

---

### The game crashed. Where is the log?

After a crash, the launcher shows the path to the log in the bar at the bottom of its window, near the Play button.

---

### What's in the log?

Messages the game writes while it runs: what it loaded, warnings, and errors. Every time you start the game, it adds a line beginning with `====` and the date and time, and writes that session below it.

---

### How far back does the log go?

It keeps your earlier sessions, with the newest at the bottom. Once it reaches about 10 MB, the oldest lines are removed.

---

### Is it safe to share my log?

Yes. Your user name is hidden in it and shows as `<username>`.

---

### Which log do I send with a bug report?

Send `log.txt` from the version you were playing when the problem happened.

---

### What is the easiest way to report a bug?

Press the **FEEDBACK** button at the top right of the game screen. It can send a screenshot, your save and your logs for you. Tick `log.txt` in the form, since it is not ticked by default.

---

### I don't see the FEEDBACK button.

It may be turned off in the settings. It still shows while the Esc menu is open.

---

### What are log_actions.txt and log_dialogue.txt?

Two extra logs next to `log.txt`. `log_actions.txt` lists what characters set out to do. `log_dialogue.txt` lists what characters said. The FEEDBACK form sends both with your report unless you untick them.

---

### I can't find log_actions.txt.

The action log is probably switched off. Load your game, press F10 (on a Mac, if F10 opens the settings instead, press Ctrl+F10), and in Tools, select **Action log** until it says `everyone`. The file appears next to `log.txt`.

From version 0.27.0, the action log is on each time you start the game. Some older versions start with it off, so you need to switch it on every time.

If it is still missing, open the launcher's **Settings** and remove `--action-log off` from **Launch arguments** if it is there.

---

### I can't find log_dialogue.txt.

It appears the first time a character says something in your game.

---

## Settings

### Where are my game settings?

In the file `meitou.user.json`, in the Meitou folder itself. The launcher's **Open** button next to **Data folder** opens it.

---

### Where are the launcher's settings?

In the file `launcher.json`, in `%LocalAppData%\Meitou` on Windows (`~/.local/share/Meitou` on Linux, `~/Library/Application Support/Meitou` on macOS). It stays there even if you chose your own install folder.

---

## Pictures

### Where do my screenshots go?

Screenshots taken with F8 or Print Screen go to the `_screens` folder inside your Kenshi folder, the same place the original game puts them.

---

### Where do my photo mode pictures go?

To the `Meitou` folder inside your Pictures folder. The **Gallery** button in photo mode opens it.

---

## Mods

### Is MeitouClient compatible with RE_Kenshi?

No. RE_Kenshi works by changing the original Kenshi program while it runs. MeitouClient is a separate program written from scratch, so RE_Kenshi and its plugins have nothing in it to change.

---

### Can I still use mods that need RE_Kenshi?

Often, yes. The mod's items, characters, textures and other content still load; only its plugin, the part that needs RE_Kenshi, does not run. Some plugins' features are already built into MeitouClient, and some plugins have a MeitouClient version on the Steam Workshop. The launcher's **Mods** page shows a **Get the port** button for those, and a **Request it** button for plugins that have neither.

---

### Do I need to uninstall RE_Kenshi?

No. MeitouClient ignores it. Keep it if you still play the original Kenshi.

---

These answers were checked against MeitouClient 0.27.1 (nightly of 9 December 2026).