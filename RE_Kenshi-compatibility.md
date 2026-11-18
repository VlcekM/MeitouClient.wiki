# RE_Kenshi compatibility

MeitouClient never loads RE_Kenshi plugin DLLs: they are built for the original game's binary and cannot run on a different engine.
A mod's ordinary content (its `.mod` data, textures, meshes, sounds) always loads as usual, and so do the data entries of its
`RE_Kenshi.json` (`FileRebinds`, `SoundBanks`).

What a plugin's code does is covered one mod at a time, in one of three ways:

| Layer | What happens | What you do |
| --- | --- | --- |
| **Superseded** | Another mod already does the same in Meitou. The launcher names it and links to its workshop page. | Subscribe to the suggested mod. |
| **Built in** | Meitou has the feature itself. Enabling the RE_Kenshi mod switches the matching Meitou setting on and copies its settings over once. | Nothing. |
| **Ported** | The MeitouClient team ships its own port of the plugin with the game. When you enable the RE_Kenshi mod, the port runs in the plugin's place. | Nothing: keep the original mod enabled for its content. |

Ported so far: [Proving Grounds](https://steamcommunity.com/sharedfiles/filedetails/?id=3774745195) (port by roscatoday).

A plugin with none of these shows a **Request it** button in the launcher. It opens the public wishlist, which decides what gets covered next.

## For RE_Kenshi mod authors

You can ship a Meitou version in the same mod: write a [code mod](Writing-code-mods) and put its `meitou.json` and DLL in your mod's
folder, next to `RE_Kenshi.json`. RE_Kenshi keeps loading your plugin in the original game, and Meitou loads your code mod instead
(a mod with its own `meitou.json` always runs that, never a port). The launcher marks the mod as a code mod.
