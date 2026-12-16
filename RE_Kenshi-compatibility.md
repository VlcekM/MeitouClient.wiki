MeitouClient cannot run RE_Kenshi plugin DLLs because they are compiled for the original Kenshi executable and patch its native code directly.

Everything else in an RE_Kenshi mod still works normally: its `.mod` data, textures, meshes, and sounds all load as usual, along with the data entries in `RE_Kenshi.json` (`FileRebinds` and `SoundBanks`; see [`docs/formats/rekenshi-data.md`](https://github.com/VlcekM/MeitouClient/blob/master/docs/formats/rekenshi-data.md)).

For the plugin's custom code, Meitou handles mods one by one in two ways:

| Support type | How it works | What you need to do |
| --- | --- | --- |
| **Built in** | Meitou implements the feature natively as an engine setting or fix. Enabling the original RE_Kenshi mod automatically applies the matching Meitou setting once and shows a notice. | Nothing. |
| **Ported** | A modder has rewritten the plugin as a Meitou [code mod](Writing-code-mods) on the Steam Workshop. For endorsed ports, the launcher displays the port and its maintainer on the mod's row and offers to subscribe for you. | Subscribe to the port (click **Get the port** in the launcher). Keep both the original and its port enabled, with the port placed below the original; the launcher warns if one is disabled. |

If a plugin is neither built in nor ported, the launcher shows a **Request it** button that opens the public wishlist, which helps prioritize what gets supported next.

## Ports live on the workshop, not in Meitou

Starting with v0.22.1, Meitou no longer bundles RE_Kenshi ports or hosts them in the main repository. Every port is published as its own Steam Workshop mod by whoever maintains it, including ports written by Meitou contributors. Meitou keeps a curated table of built-in mods and endorsed ports in [`src/Meitou.Core/Content/CoveredMods.cs`](https://github.com/VlcekM/MeitouClient/blob/master/src/Meitou.Core/Content/CoveredMods.cs) (`CoveredMods.Endorsed`), and the launcher surfaces them automatically on the Mods page. The compatibility policy is documented in [`docs/formats/rekenshi.md`](https://github.com/VlcekM/MeitouClient/blob/master/docs/formats/rekenshi.md).

In launcher v1.15.0 and newer, clicking **Subscribe** subscribes and downloads the port through Steam in one click on Windows (Steam version of Kenshi) and macOS. On other setups, or if Steam cannot handle it automatically, the launcher opens the Workshop page in your browser. The **Get missing ports** button on the Mods page does the same for every RE_Kenshi mod in your list whose port you do not have yet.

**Upgrading Proving Grounds from v0.22.0:** v0.22.0 shipped a built-in port. On v0.22.1 and later, subscribe to [[Meitou] Proving Grounds](https://steamcommunity.com/sharedfiles/filedetails/?id=3841575072) and place it below the original mod in your load order.

## For port authors

If you have ported an RE_Kenshi plugin to Meitou, upload it to the Steam Workshop under your own account. To have it endorsed and surfaced in the launcher, open an issue or submit a pull request adding an entry to `CoveredMods.Endorsed` in [`src/Meitou.Core/Content/CoveredMods.cs`](https://github.com/VlcekM/MeitouClient/blob/master/src/Meitou.Core/Content/CoveredMods.cs), recording the original Workshop version timestamp that you checked compatibility against. Multiple ports of the same mod are fine; endorsement means a port has been tested and the launcher recommends it to players.

## For RE_Kenshi mod authors

You have two ways to support both original Kenshi and MeitouClient inside the same mod package:

- **Ship a code mod alongside the plugin:** build a Meitou [code mod](Writing-code-mods) and place its `meitou.json` and DLL in your mod folder alongside `RE_Kenshi.json`. Original Kenshi keeps loading your RE_Kenshi plugin, while Meitou automatically loads your code mod instead. The launcher recognizes it as a code mod, and players do not need a separate port.
- **Declare native compatibility (`MeitouCompatibleMod`):** if your mod works fully in Meitou without a code mod (for example, when its RE_Kenshi plugin only brings to original Kenshi something Meitou already does), add `"MeitouCompatibleMod": true` to your `RE_Kenshi.json`. Original RE_Kenshi ignores unknown fields and loads your plugin as usual, while Meitou ignores the DLL, marks the mod "Compatible with RE_Kenshi and MeitouClient" in the launcher, leaves it visible even when **Hide incompatible RE_Kenshi plugins** is enabled, and hides the wishlist button. Leave this field out if your plugin adds features Meitou does not have.