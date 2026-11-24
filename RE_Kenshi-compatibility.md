MeitouClient cannot run RE_Kenshi plugin DLLs because they are compiled for the original Kenshi executable and patch its native code directly.

Everything else in an RE_Kenshi mod still works normally: its `.mod` data, textures, meshes, and sounds all load as usual, along with the data entries in `RE_Kenshi.json` (`FileRebinds` and `SoundBanks`).

For the plugin's custom code, Meitou handles mods one by one in two ways:

| Support type | How it works | What you need to do |
| --- | --- | --- |
| **Built in** | Meitou implements the feature natively. Enabling the original RE_Kenshi mod automatically turns on the matching Meitou feature and imports its settings once. | Nothing. |
| **Ported** | A modder has rewritten the plugin as a Meitou [code mod](Writing-code-mods) on the Steam Workshop. For endorsed ports, the launcher displays the port and its maintainer on the mod's row and offers to subscribe for you. | Subscribe to the port (click **Get the port** in the launcher). If the port relies on the original mod's assets or data, keep the original enabled above it. |

If a plugin is neither built in nor ported, the launcher shows a **Request it** button that opens the public wishlist, which helps prioritize what gets supported next.

## Ports live on the workshop, not in Meitou

Starting with v0.22.1, Meitou no longer bundles RE_Kenshi ports or hosts them in the main repository. Every port is published as its own Steam Workshop mod by whoever maintains it, including ports written by Meitou contributors. Meitou simply keeps a curated list of endorsed ports (verified to work) and links to them from the launcher.

| RE_Kenshi mod | Endorsed port | Maintainer |
| --- | --- | --- |
| [Loot-Scoot-Execute](https://steamcommunity.com/sharedfiles/filedetails/?id=3675700748) (Emkej) | [[MeitouClient] Execution](https://steamcommunity.com/sharedfiles/filedetails/?id=3838346946) | Jame |
| [Proving Grounds](https://steamcommunity.com/sharedfiles/filedetails/?id=3774745195) (Shutori) | [[Meitou] Proving Grounds](https://steamcommunity.com/sharedfiles/filedetails/?id=3841575072) | roscatoday |

The canonical list lives in [docs/formats/rekenshi.md](https://github.com/VlcekM/MeitouClient/blob/master/docs/formats/rekenshi.md#endorsed-ports).

In launcher v1.15.0 and newer, clicking **Subscribe** subscribes and downloads the port through Steam in one click on Windows (Steam version of Kenshi) and macOS. On other setups, or if Steam cannot handle it automatically, the launcher opens the Workshop page in your browser.

**Upgrading Proving Grounds from v0.22.0:** v0.22.0 shipped a built-in port. On v0.22.1 and later, subscribe to [[Meitou] Proving Grounds](https://steamcommunity.com/sharedfiles/filedetails/?id=3841575072) and place it below the original mod in your load order.

## For port authors

If you have ported an RE_Kenshi plugin to Meitou, upload it to the Steam Workshop under your own account. To have it endorsed and surfaced in the launcher, open an issue or submit a pull request adding it to the list in `docs/formats/rekenshi.md`. Multiple ports of the same mod are fine; endorsement just means a port has been tested and the launcher recommends it to players.

## For RE_Kenshi mod authors

You can support both the original game and Meitou inside the same mod package. Build a Meitou [code mod](Writing-code-mods) and place its `meitou.json` and DLL in your mod folder alongside `RE_Kenshi.json`. The original game will keep loading your RE_Kenshi plugin, while Meitou will automatically load your code mod instead. The launcher recognizes it as a code mod, and players won't need a separate port.
