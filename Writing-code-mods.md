Meitou runs standard Kenshi mods (`.mod` data, textures, meshes) out of the box. A **code mod** lets you add C# logic on top: data-phase record edits, simulation systems, dialogue conditions and effects, combat callbacks, custom equipment slots, mod save data, UI extensions, settings, translations, debug and console commands, visual effects, terrain and map patches, and [Harmony](https://harmony.pardeike.net/) patches.

This page walks through creating, packaging, and testing a code mod. For a full list of engine hooks, see [Code mod hooks](Code-mod-hooks). For making characters act via custom AI goals, jobs, and orders, see [AI goals and orders](AI-goals-and-orders). The engine-level contract is documented in [docs/modding.md](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md).

- **Current code-mod API version:** **10** (API 10 adds mod-fired shots and turret rules for a mod's own guns, `DrawTurret`, and container section rules asked about a container's main grid; API 9 adds networked commands and snapshot extras for multiplayer; API 8 adds container sections, item slots in mod windows, item picker categories and production holds; API 7 adds the native Meitou HUD (`c.MeitouUi`); API 6 adds map patches; API 5 adds terrain patches; API 4 adds carriers, moving meshes, generated sounds, world objects, mod windows, and console commands; API 3 adds [AI goals and orders](AI-goals-and-orders); and API 2 adds mod dependencies and version ranges). API 1 through 9 mods still load; see [Moving from API 1 or 2](AI-goals-and-orders#moving-from-api-1-or-2) if you used removed hooks.
- BepInEx is not supported. For RE_Kenshi plugins, see [RE_Kenshi compatibility](RE_Kenshi-compatibility).

## A code mod in five minutes

1. Create a C# class library targeting `net11.0` (standard on all platforms since v0.17.4; use `net10.0` only for the legacy macOS build or v0.17.3 and older).
2. Reference the game DLLs from your Meitou install folder with `Private="false"` so they are not copied into your mod folder (the game provides them at runtime). You can also use the `Meitou.References` NuGet package instead of pointing to a local install (see [Code mod hooks](Code-mod-hooks)); adding `<MeitouPublicized>true</MeitouPublicized>` to your project file exposes non-public game members when compiling Harmony patches.

   ```xml
   <Project Sdk="Microsoft.NET.Sdk">
     <PropertyGroup>
       <TargetFramework>net11.0</TargetFramework>
       <Nullable>enable</Nullable>
       <ImplicitUsings>enable</ImplicitUsings>
     </PropertyGroup>
     <ItemGroup>
       <!-- Game assemblies: Meitou.Modding (IMod, ModContext, ...) and Meitou.Game.Ui -->
       <Reference Include="C:\Games\Meitou\MeitouClient.dll" Private="false" />
       <Reference Include="C:\Games\Meitou\Meitou.Simulation.dll" Private="false" />
       <Reference Include="C:\Games\Meitou\Meitou.Data.dll" Private="false" />
       <Reference Include="C:\Games\Meitou\Meitou.Core.dll" Private="false" />
       <Reference Include="C:\Games\Meitou\0Harmony.dll" Private="false" />
     </ItemGroup>
   </Project>
   ```

   Note: Releases after v0.17.1 no longer ship separate `Meitou.Modding.dll` or `Meitou.Ui.dll` files. The `Meitou.Modding` namespace now spans two assemblies: UI-free contract types (`ModApi`, `IModDataPhase`, `ModDataContext`, `IModSaveData`, `IModDependents`, settings, terrain, maps, navigation, and placement rules) live in `Meitou.Simulation.dll`, while `IMod`, `ModContext`, and UI/renderer-adjacent types live in `MeitouClient.dll` (with type forwarders for moved types). Mods built against v0.17.1 or earlier need to be rebuilt.

3. Implement `IMod` as your entry point:

   ```csharp
   using Meitou.Modding;
   using Meitou.Simulation;

   namespace MyMod;

   public sealed class MyMod : IMod
   {
       public void Initialize(ModContext c)
       {
           c.Log("hello from MyMod");
           c.AddSystem("counter", ctx => new CounterSystem(), SystemAnchor.AfterPart(StandardParts.Combat));
       }
   }
   ```

4. Place your mod inside the Kenshi `mods` folder alongside a matching `.mod` file (it can be empty if you do not need FCS data):

   ```
   Kenshi/mods/MyMod/
     MyMod.mod
     meitou.json
     MyMod.dll
   ```

5. Add a `meitou.json` manifest:

   ```json
   {
     "id": "mymod",
     "version": "1.0.0",
     "apiVersion": 6,
     "assemblies": ["MyMod.dll"],
     "entry": "MyMod.MyMod"
   }
   ```

6. Enable the mod in the Meitou launcher and click Play. Your log message will show up in `log.txt` next to the game executable.

## The manifest

| Key | Description |
| --- | --- |
| `id` | Unique mod identifier: ASCII letters, digits, `.`, `_`, or `-`, starting with a letter or digit, up to 64 characters. Used for save data, your Harmony instance, and logs. Never change it after release, or players will lose their saved mod data. |
| `version` | Optional (API 2+). [SemVer](https://semver.org/) version string (e.g. `1.2.0`), checked by other mods' version ranges. |
| `apiVersion` | Target code-mod API version: `1` through `10`. Set this to the lowest version that includes the hooks your mod uses (`3` for [AI goals and orders](AI-goals-and-orders), `4` for carriers/meshes/sounds/world objects/windows/console commands, `5` for terrain patches, `6` for map patches, `7` for the Meitou HUD, `8` for container sections/item slots/item picker categories/production holds, `9` for networked commands and snapshot extras, `10` for mod-fired shots, turret rules for mod guns and `DrawTurret`). If the game does not support it, the mod is refused with a clear message. |
| `assemblies` | Your mod's DLL filenames in load order. Never include the game's own DLLs or dependency DLLs. |
| `entry` | Full type name of your `IMod` class. Must have a public parameterless constructor. |
| `dependencies` | Optional (API 2+). Other code mods your mod depends on, referenced by `id`. See [Depending on another mod](#depending-on-another-mod). |
| `loadAfter` | Optional (API 2+). Mod IDs that must load before yours if they happen to be enabled. Affects load order only; they are not required. |
| `incompatible` | Optional (API 2+). Mods that cannot run alongside yours. Each entry is an ID string or `{ "id": "...", "version": "<3.0.0" }`. |
| `gameVersion` | Optional (API 2+). Supported Meitou versions, e.g. `">=0.23.0 <0.25.0"`. Nightlies match their base release (`0.24.1-nightly.x` counts as `0.24.1`). |
| `replacesScripts` | Optional (API 2+). Mod names (as in `mods.cfg`, without `.mod`) whose built-in KenshiLua scripts (`scripts/init/*.lua`) should not run while this mod is loaded, for code-mod ports that replace a Lua script while keeping the original mod's data. |
| `lighting` | Optional. Shader hook configuration for custom world lighting (see [Code mod hooks](Code-mod-hooks#visual-effects-and-shaders)). |
| `characterSurface` | Optional. Shader hook configuration for custom character surface shading (see [Code mod hooks](Code-mod-hooks#visual-effects-and-shaders)). |

Version ranges are space-separated comparators that must all be satisfied: `>=`, `>`, `<=`, `<`, or `=` (a bare version means `=`). JSON comments and trailing commas are allowed.

## What happens at start

- Meitou loads **enabled** mods in load order. Disabled mod DLLs are never touched. The game never silently reorders your list; the launcher's **Arrange** button calculates a valid order and previews the moves before applying them.
- If a required dependency is missing, disabled, placed lower in the load order, out of version range, or failed to load, your mod is refused with a clear explanation.
- A code mod whose feature Meitou has built in natively is skipped automatically so it does not conflict with the built-in setting.
- Every enabled code mod runs automatically when you start the game: enabling a code mod counts as consent (the old `trustedCodeMods` setting is no longer read). In the launcher (v1.28.0+), **Join** and **Continue** ask for confirmation before enabling any currently disabled C# code mod, and v1.30.0 adds **Leave new mods disabled** so you can review newly subscribed or local mods before enabling them.
- Each mod gets its own isolated assembly load context (no unload or hot reload at runtime). Game DLLs and Harmony always resolve from the game itself (even if copies sit in your mod folder), so a mod compiled against a slightly different build still loads; use `gameVersion` to restrict releases. Missing members only fail when actually executed. Third-party libraries you bundle load from your own folder, so two mods can safely ship different versions of the same library.
- If your entry class implements `IModDataPhase` (directly or through a base class in the same assembly), `EditData` (and optionally `EditLateData`, after every mod's `EditData` has merged) runs on a single thread while game data is being loaded, before scenes, navmeshes, or population tables are built. A base class defined in another assembly (such as a framework) is not detected by the metadata scan. See [Data phase](Code-mod-hooks#data-phase).
- `Initialize` runs **once** on a background thread after game data finishes loading and before any world is created. Registration calls only record pending entries, so UI and GPU registrations succeed under `--no-gpu` as well.
- If `Initialize` throws an exception, your mod is unloaded cleanly: all of its registrations are discarded, its Harmony patches are rolled back, and the game continues normally.

## What you can register

All registrations (other than `IModDataPhase` data edits) must happen inside `Initialize`.

### Simulation systems

```csharp
c.AddSystem("counter", ctx => new CounterSystem(), SystemAnchor.AfterPart(StandardParts.Combat));
```

- Your factory runs **once per world**: every new game and every loaded save creates fresh instances of your systems.
- `SystemAnchor.Before(part)`, `SystemAnchor.AfterPart(part)`, and `SystemAnchor.End` control where your system runs in the simulation tick. If the target part does not exist in a scene (for example, test scenes without aggro), your system is placed at the end.
- Call `ctx.Find<T>()` to access built-in systems, such as `ctx.Find<Meitou.Simulation.Combat.CombatSystem>()`.
- Implement only the `ITickSystem` phases you need (`Inputs`, `Schedule`, `Think`, `Move`, `BeforeAct`, `Act`, `Apply`, `SlowWorld`). Read [the determinism rules](#rules-that-keep-the-game-deterministic) before implementing any parallel phase.
- Implement `IStateHashed` so your system's state is included in the world hash checked by the determinism tool.

### Save data

Implement `IModSaveData` on your system:

```csharp
public sealed class CounterSystem : ITickSystem, IStateHashed, IModSaveData
{
    int count;
    public void SlowWorld(World world) => count++;
    public void Hash(ref StateHasher h) => h.Add(count);
    public void Write(Stream s) => new BinaryWriter(s).Write(count);
    public void Read(Stream s) => count = new BinaryReader(s).ReadInt32();
}
```

Your data is stored in `meitou-mods/<your-id>.dat` inside the save folder, leaving Kenshi's native save files untouched. `Read` is only called if the save contains data for that system; otherwise it keeps its initial state. If a player loads and re-saves without your mod enabled, your `.dat` file is preserved untouched. Importing a save resets mod data.

### Dialogue conditions and effects

Mod condition and effect codes start at **1000** (lower numbers are reserved for the base game). Because Meitou builds in support for `BFrizz_Extra_Extensions`, dialogue condition codes **1000 through 1006** are also reserved by the engine; start custom dialogue condition codes at **1007** or higher. Reference your codes in FCS dialogue records as the `condition name` or `action name` of a `DIALOG_ACTION`.

```csharp
c.AddDialogueCondition(1100, check => check.Matches(IsRaining(check.World)));
c.AddDialogueCondition(1101, check => check.Compare(CountDogs(check.World, check.Subject)));
c.AddDialogueEffect(1100, act => act.World.Post("Something happened"));
```

- `Matches(bool)` and `Compare(double)` evaluate the condition's value and comparison operator just like vanilla conditions.
- Conditions must be **read-only** because the game also evaluates them for UI previews.
- Effects run serially when the dialogue line is spoken.
- To inject custom player replies into conversations, see `AddDialogueReplies` in [Code mod hooks](Code-mod-hooks#interface-and-input).
- Only one mod can claim a given code; if two mods claim the same number, the second mod is refused.

### Your own record types

```csharp
c.AddRecordType(5000, "MY_THING");
foreach (var record in c.Records(5000)) { /* ... */ }
```

This reserves the record type number so other mods cannot collide with it. Record type **1000** (`VARIABLE`) is reserved by the built-in `BFrizz_Extra_Extensions` support. Note that whether custom record types survive full data merges and saves has not been tested yet.

### Equipment slots

```csharp
c.AddEquipmentSlot(new ModSlot("mymod_hands", 10, 2, 2, 300, 120)); // section, FCS slot, width, height, x, y
```

`ModSlot` lives in `Meitou.Simulation.Items` (available after `v0.17.5-nightly.20261112.2`).

- Creates a new inventory section using the first argument as its name. Any `ARMOUR` or `ITEM` record with a matching FCS `slot` value can be equipped there, so your items remain standard `.mod` records (`10` is `ATTACH_GLOVES`, `11` is `ATTACH_NECK`).
- Allowed `slot` numbers are `4`, `10`, `11`, or `15` and above (other numbers belong to the base game). With `Secondary = true`, a slot can share any non-negative FCS slot except `0` (weapons), `7` (none), and `12` (bags). Colliding with a built-in section name or another mod's name or primary slot number refuses your mod.
- By default, each slot holds one item (1 to 20 grid cells wide and tall) and behaves like standard worn gear for armour stats, appearance, equipping, trading, looting, and locks. Optional init properties on `ModSlot` include `MaxItems` (up to `Width * Height` items), `Secondary` (drag or loot only, never auto-equipped), `RollFromClothing` (generated characters roll an extra item from their `CHARACTER` record's `clothing` list), and `Label` (caption drawn above the slot in the inventory window).
- Appears in the character and loot windows styled like the belt slot, positioned at `(x, y)` in UI-scale-1 pixels from the window's top-left corner. Choose an empty area since the window will not resize to fit it. Animals do not get custom slots.
- Saves store the section name. If the save is loaded without your mod, the equipped item safely returns to the character's main inventory grid.

### Combat hits

- Implement `ICombatHitObserver` on a registered system to receive `HitResolved(World, in CombatHit)` for every landed melee hit, projectile hit, and execution blow (including damage dealt, armour absorbed, body part, attacker, and victim). You can read the world and update your own system state, but any changes to the game world should be queued as commands. Throwing an exception disables the observer for that world.
- Use `c.AddCombatHitFeed(hits => ...)` for visual effects only (blood, hit markers). It runs once per frame on the render thread with all hits since the previous frame. Never touch the simulation world here, and copy any data you need to keep because the list is reused.

### Interface and translations

`c.AddUi(extension)` registers an `IUiExtension` (from `Meitou.Game.Ui` in `MeitouClient.dll`), letting you define custom styles, controls, actions, overrides for vanilla UI, and HUD slot widgets (`UiSlots`). Inside `Register`, you can also attach controls to built-in screens, tweak existing widgets, and add right-click menu rows, panel lines, tooltips, dialogue replies, and fallback fonts (see [Code mod hooks](Code-mod-hooks#interface-and-input)). On API 4 and newer, register custom MyGUI `.layout` windows directly on `ModContext` with `c.AddWindow(...)`; on API 7 and newer, extend the Meitou-style HUD via `c.MeitouUi`. Use `c.Interface` to open built-in screens or mod windows, or control game speed and pause.

To localize your mod's UI, settings, menu rows, and key action labels into the active game language (`c.Language`), load gettext catalogues (`locale/<language>/LC_MESSAGES/<domain>.mo` or `.po`) or in-memory key-value pairs with `c.AddTranslations(...)` and format strings through `c.Tr(...)`, `c.TrIn(...)`, and `c.Plural(...)`.

### Settings

```csharp
public sealed class MySettings
{
    [Setting("Dog count", Min = 0, Max = 20)] public int Dogs { get; set; } = 5;
    [Setting("Loud dogs")] public bool Loud { get; set; }
}

var group = c.AddSettings(new MySettings());
group.Changed += setting => { /* copy into your system's inputs */ };
```

You can register one settings object per mod. Properties with `[Setting]` appear under your mod on the Settings screen's Mods tab:

- `bool`: toggle switch
- numeric types: slider (`Min` and `Max` required, optional `Step`)
- `enum` or `string` with `Options`: dropdown list
- `string` without `Options`: single-line text box (`MaxLength`, default 256, up to 4096; `Secret = true` masks input)
- `Action`: clickable button (`Button` sets the button text)

`[Setting]` also accepts optional `Hint`, `SubGroup`, `VisibleWhen`, `Header`, `Tab`, and `Look` attributes. Your property initializers act as defaults, and saved player values are loaded before `AddSettings` returns. Because settings change outside the simulation tick, copy updated values into your simulation during a serial phase.

### Debug menu rows and console commands

```csharp
c.AddDebugCommand("Spawn dogs", d =>
{
    d.Enqueue(new MySpawnDogs(d.Target) { Tick = d.Tick });
    return "dogs coming";
}, hasField: false);
```

Adds a button (and optional text input if `hasField: true`) to the F10 debug menu below the built-in entries. Because the handler may run while a tick is in progress, never modify the world directly; read the context, queue a command, and return status text. On API 4 and newer, you can also register text commands for the console and control channel with `c.AddConsoleCommand` (see [Code mod hooks](Code-mod-hooks#interface-and-input)).

### Commands

Create your own `SimCommand` record types, queue them via `c.Enqueue` (or a callback context's `Enqueue`), and process them in your system's `Inputs` phase.

In multiplayer, a command queued on a joined player's game only reaches the server if you register it with `c.RegisterCommand<T>(name, codec, allow)` (API 9); see [Code mod hooks](Code-mod-hooks#commands-and-order-takers). A server and its players must run the same mods: each side fingerprints its load order, including every code mod's `meitou.json` and DLLs, and a player whose mods differ is refused with a list of what differs.

## Depending on another mod

One code mod can build on another code mod (such as a shared library or framework) and call its types directly:

```json
"dependencies": [
  "rivalry.core",
  { "id": "settlement.visitors", "version": ">=1.2.0 <2.0.0", "optional": true }
]
```

- A plain string defines a required dependency on any version. An object lets you specify `id`, a `version` range, and `optional`.
- Dependencies must sit **above** your mod in the load order (the launcher's **Arrange** button handles this) and always initialize before yours.
- Reference the dependency DLL in your `.csproj` with `Private="false"`, and do **not** list it in your `meitou.json` `assemblies`.
- If a required dependency fails to load, your mod is refused. If an optional dependency is missing, your mod loads without it.

```csharp
public void Initialize(ModContext c)
{
    var rivalry = c.Dependency<IRivalryApi>("rivalry.core")!;   // required: never null
    if (c.HasDependency("settlement.visitors")) UseVisitors(c); // optional: check first
}

// Keep optional dependency types in a separate non-inlined method.
// .NET resolves every type referenced inside a method as soon as it JIT-compiles that method.
[MethodImpl(MethodImplOptions.NoInlining)]
static void UseVisitors(ModContext c) => c.Dependency<VisitorsMod>("settlement.visitors")!.AddBuyer(/* ... */);
```

Never reference an optional dependency's types directly inside `Initialize`, in class fields, or in lambdas created inside `Initialize`. If the optional mod is not installed, the JIT compiler will throw a `FileNotFoundException` when compiling `Initialize`, causing your mod to be refused.

**Building a framework mod:** put your public API in a single DLL listed in `assemblies`, expose an interface that your entry class implements, and bump the major version on breaking changes (so dependents can safely pin `>=1.2.0 <2.0.0`). If dependents register callbacks or data with you, key them by the caller's `c.Id` and implement `IModDependents` to clean them up if a dependent fails to initialize. Also add your `.mod` to dependents' FCS header dependencies so data files sort properly. See [docs/modding-dependencies.md](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding-dependencies.md) for full details.

Saves record which code mods were active in `meitou-mods/environment.json`. If you later load the save with a mod removed, updated, or reordered, the game shows a notice and loads the save anyway.

## Harmony

For anything not covered by built-in hooks, use [Harmony](https://harmony.pardeike.net/) via `c.Harmony` (pre-created with your mod's `id`).

- All mods share the single Harmony instance bundled with the game. Do not ship your own copy; it will be ignored.
- **Small methods can be inlined** by the JIT, causing patches on them to silently do nothing. Target larger methods or patch their callers instead.
- When code mods are active, the game delays background precompilation until after `Initialize` finishes, so patches applied in `Initialize` always hit fresh methods.
- Avoid bundling shared helper DLLs with Harmony patches inside them; if two mods ship the same helper DLL, Harmony can mix up their patches. Keep your patch classes in your own mod assembly.
- If a Harmony patch targets an internal method, parameter, or field that a newer Meitou release renamed or removed, Meitou catches the binding error, rolls back the mod, and shows the standard "needs an update" notice instead of crashing.
- Harmony patching on Linux and macOS has not been tested yet.

## Rules that keep the game deterministic

Meitou's simulation is deterministic: given the same inputs, it produces identical results across machines and thread counts. Keep your systems and patches deterministic:

- During parallel phases (`Think`, `Move`, `BeforeAct`, `Act`), only write to `Next` slots in your own partition, only read `Previous` and spatial grids, and send changes targeting other characters through `EffectBuffer`.
- Never use `System.Random` or system wall-clock time. Use `Rng.Hash(world.Seed, key, c.RngPurpose, counter)` instead.
- Never iterate over a `Dictionary` or `HashSet` in ways that affect simulation outcomes without sorting first.
- Never modify world state outside a tick. Push external input through `Enqueue`.

### Checking your mod

Meitou ships with `meitou-tools` next to the game executable. Run it from a terminal in your Meitou folder:

```
meitou-tools mod-check "<save folder>" --mod "<your mod folder>"
```

(On Linux and macOS, use `./meitou-tools`. It locates Kenshi automatically, or you can set `KENSHI_PATH`.)

`mod-check` loads the save with your mod, runs it three times (including single-threaded vs. multi-threaded runs), and compares the world state hash right after loading and after every tick. It prints either `PASS` or the exact tick, state, and system where runs diverged:

```
DIFFERS   1 against 4 threads: from tick 152
          mod mymod system 'race'
baseline  the game alone agrees: the difference comes with the mods
```

If runs diverge after a tick, `mod-check` replays up to that tick and pinpoints the first diverging phase, the affected characters, and the differing fields with both values. If runs already differ right after loading, check for leftover state that was not reset between worlds (such as static fields or mutated game data).

Test on a busy save with at least 64 characters so threading bugs actually surface. Useful flags: `--ticks n` (default `600`) and `--threads n` (default `4`).

## Troubleshooting

Common reasons a mod is refused (shown in-game and in `log.txt`):

| Message | How to fix |
| --- | --- |
| `bad meitou.json` | Fix the syntax or value error in `meitou.json`; the message names the offending key. |
| `built for code-mod API n` | Rebuild your mod against the current Meitou API version. |
| `uses dependencies, ..., which need apiVersion 2` | Set `apiVersion` to `2` or higher. |
| `built for Meitou range; this is x` | Your `gameVersion` range excludes this Meitou build. Update the mod or the game. |
| `needs X, which is not installed / not enabled` | Install and enable mod `X`. |
| `needs X, which loads after it` | Move `X` above your mod (or click **Arrange** in the launcher). |
| `needs X, which is refused: ...` | Fix the error preventing `X` from loading first. |
| `needs X range; v is installed` | Install a version of `X` that matches the required range. |
| `must load after X` | Move `X` above your mod (or click **Arrange**). |
| `is incompatible with X` | Disable one of the two mods. |
| `id is taken by mod X` | Another mod loading earlier uses the same `id`. |
| `X.dll is missing` | Only list DLLs that actually exist in your mod folder. |
| `X.dll is one of the game's own assemblies` | Remove the game DLL from `assemblies` in `meitou.json`. |
| `X.dll comes from one of its dependencies` | Remove the framework's DLL from `assemblies` in `meitou.json`. |
| `entry type ...` | Verify `entry` is the full type name, implements `IMod`, and has a public parameterless constructor. |
| `failed to start` | `Initialize` threw an exception; check `log.txt` for the stack trace. |

If a mod loads but tries to call a member that was removed in a newer Meitou release (such as an API 1/2 hook replaced in API 3), or applies a Harmony patch to a missing internal target, Meitou does not crash or refuse the whole game. Instead, it stops just the broken part, continues running the game, and displays a single notice for the session:

```
Mod <mod> was built for another version of the game and needs an update; it is stopped and the rest of the game goes on.
```

Rebuild the mod against the current Meitou release (see [Moving from API 1 or 2](AI-goals-and-orders#moving-from-api-1-or-2)).

## Trust and safety

Code mods execute native .NET code with your user account's permissions, just like any program you install. Meitou cannot sandbox them. Only install and enable code mods from authors you trust.