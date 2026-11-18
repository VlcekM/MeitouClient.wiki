MeitouClient never loads RE_Kenshi plugin DLLs: they are built for the original game's binary and cannot run on a different engine.
A mod's ordinary content (its `.mod` data, textures, meshes, sounds) always loads as usual, and so do the data entries of its
`RE_Kenshi.json` (`FileRebinds`, `SoundBanks`).

What a plugin's code does is covered one mod at a time, in one of two ways:

| Layer | What happens | What you do |
| --- | --- | --- |
| **Built in** | Meitou has the feature itself. Enabling the RE_Kenshi mod switches the matching Meitou setting on and copies its settings over once. | Nothing. |
| **Ported** | Someone has rewritten the plugin as a Meitou [code mod](Writing-code-mods) and published it on the Steam workshop, where they keep it up. For the ports Meitou endorses, the launcher names the port and its maintainer on the RE_Kenshi mod's row and asks whether to subscribe. | Subscribe to the port (**Get the port** in the launcher) and keep the original mod enabled above it when the port needs its content. |

A plugin with neither shows a **Request it** button in the launcher. It opens the public wishlist, which decides what gets covered next.

## Ports live on the workshop, not in Meitou

Since v0.22.1, Meitou ships no ports and keeps none in its repository. A port is its maintainer's own workshop mod, whoever wrote it:
ports made by Meitou's contributors are uploaded to the workshop like anyone else's. Meitou only keeps a list of the ports it endorses
(ported and checked), as links to the workshop.

| RE_Kenshi mod | Endorsed port | Maintainer |
| --- | --- | --- |
| [Loot-Scoot-Execute](https://steamcommunity.com/sharedfiles/filedetails/?id=3675700748) (Emkej) | [[MeitouClient] Execution](https://steamcommunity.com/sharedfiles/filedetails/?id=3838346946) | Jame |
| [Proving Grounds](https://steamcommunity.com/sharedfiles/filedetails/?id=3774745195) (Shutori) | [[Meitou] Proving Grounds](https://steamcommunity.com/sharedfiles/filedetails/?id=3841575072) | roscatoday |

The list of record is [docs/formats/rekenshi.md](https://github.com/VlcekM/MeitouClient/blob/master/docs/formats/rekenshi.md#endorsed-ports).

In the launcher (v1.15.0 and later), **Subscribe** has Steam subscribe to and download the port in one click on Windows with the Steam
version of Kenshi and on macOS; elsewhere, or when Steam cannot do it, the launcher opens the port's workshop page instead.

**Proving Grounds players coming from v0.22.0:** that version ran a port shipped with the game. From v0.22.1 on, subscribe to
[[Meitou] Proving Grounds](https://steamcommunity.com/sharedfiles/filedetails/?id=3841575072) and enable it below the original.

## For port authors

Ported an RE_Kenshi mod to Meitou? Publish it on the Steam workshop as your own mod and ask for it to be endorsed: open an issue, or a pull
request adding it to the list above. Other ports of the same mod may exist;
endorsement only means this one was checked and the launcher points players to it.

## For RE_Kenshi mod authors

You can ship a Meitou version in the same mod: write a [code mod](Writing-code-mods) and put its `meitou.json` and DLL in your mod's
folder, next to `RE_Kenshi.json`. RE_Kenshi keeps loading your plugin in the original game, and Meitou loads your code mod instead.
The launcher marks the mod as a code mod, and no separate port is needed.
