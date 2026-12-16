This page catalogs every engine hook available to code mods besides Harmony, organized by feature area. If you haven't set up a mod project yet, start with [Writing code mods](Writing-code-mods). For every technical edge case, see the ["Registration surface"](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#registration-surface) section of `docs/modding.md`.

Meitou provides dedicated hooks anywhere a Harmony patch would silently break determinism or save files. For everything else, use Harmony.

You don't need a local Kenshi or Meitou install to compile a mod: reference the `Meitou.References` NuGet package matching your target game release:
`<PackageReference Include="Meitou.References" Version="<game version>" />`.
Adding `<MeitouPublicized>true</MeitouPublicized>` to your `.csproj` also unlocks access to non-public engine types and members. Because internal APIs can change without notice between releases, always specify `gameVersion` in `meitou.json` when using publicized members. See [Reference package](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#reference-package) for details.

## Three kinds of hook

| Hook style | How you use it | When and where it runs |
| --- | --- | --- |
| `ModContext` methods (`c.AddX(...)`) | Call inside `Initialize`, once per session. | Varies by hook (noted in each entry below). |
| System interfaces (`ICrimeObserver`, `ITradePriceFilter`, ...) | Implement the interface on a system registered via `c.AddSystem`. No extra registration needed. | Serially during the simulation tick in system order (mods in load order), unless noted otherwise. |
| World and character APIs (`world.PostSound`, `world.Modifiers`, `PopulationSystem.SpawnPlatoon`, ...) | Call directly from your system. | From serial tick phases, unless noted otherwise. |

### Rules that apply to all hooks

- Keep observers and filters read-only. They can inspect the world and update your system's private state, but never modify world state directly. Queue gameplay changes with `Enqueue` and apply them in your system's `Inputs` phase.
- Exceptions are isolated. If a hook throws, Meitou disables that hook for the current world, logs the error with your mod ID, records the fault in the state hash, and keeps running.
- UI callbacks run on the host thread while a tick may be running. Never touch the live simulation world there. Read the snapshot provided, queue commands for changes, and copy any lists you want to keep (Meitou reuses them).
- Visual-only state is not saved or hashed. Task bars, custom meters, bone meshes, sounds, particles, glows, trails, and moving meshes disappear on reload. Store the underlying data in `IModSaveData` and reapply visuals in `IWorldReady`.
- Custom IDs start at 1000. Dialogue codes, record types, and task, job, or goal types below 1000 belong to the base game. Meitou also reserves BFrizz's Extra Extensions built-in codes: dialogue conditions `1000` through `1006` and record type `1000` (`VARIABLE`). Claiming a number already used by another mod refuses the second mod. Weather kinds also start at 1000, though they aren't exclusively claimed, so watch for collisions.
- Zero overhead when unused. If no mod registers for a hook, the engine skips it completely.
- Declare your `apiVersion` in `meitou.json` when you rely on newer hook groups: API 2 adds mod dependencies and `gameVersion`; API 3 adds the unified AI chooser and `World.GiveOrder`; API 4 adds carriers, moving meshes, generated sounds, world objects, mod windows, and console commands; API 5 adds runtime terrain patches; API 6 adds runtime map patches; API 7 adds the native Meitou HUD; API 8 adds container sections, item slots in mod windows, item picker categories, and production holds; API 9 adds networked commands and snapshot extras for multiplayer; API 10 adds mod-fired shots and turret rules, `DrawTurret`, and container section rules asked about a container's main grid.

## Simulation

### Data phase

Implement `IModDataPhase.EditData(ModDataContext data)` on your `IMod` entry class to modify merged FCS records programmatically. It runs once per session in `mods.cfg` order, after all `.mod` files and translations have merged, before anything builds runtime objects from those records, and before any mod's `Initialize`.

You can also override the optional `EditLateData(ModDataContext data)` default method. It runs after every mod's `EditData` has merged, in the same order, so your mod can edit records that mods lower in `mods.cfg` added during their own data phase.

Read from `data.Data` and apply edits like a `.mod` file using `data.Edit(id)`, `Add(id, type, name)`, `Remove(id)`, and `Apply(record)`. If your code throws or fails validation, none of that pass's changes are applied and your mod is skipped for the session (already-merged mods stay intact). Records added or renamed here are not translated. `Harmony`, saved settings, and `Dependency<T>` are not available yet. Specify the compatible releases in `gameVersion`. See [Data phase](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#data-phase) for details.

### Tick systems

```csharp
c.AddSystem("rivalry", ctx => new RivalrySystem(ctx.Find<CombatSystem>()), SystemAnchor.AfterPart(StandardParts.Combat));
```

The factory runs once for every world (new game or loaded save). Position your system in the tick with `SystemAnchor.Before(part)`, `AfterPart(part)`, or `End`, and implement only the `ITickSystem` phases you need. `SystemBuildContext.Options.GroundTypes` (`IGroundTypes`) gives the ground type at a world point (biome, overlay, slope layer, or building floor material), and `Options` also exposes ragdoll geometry and the synchronous-paths switch. If any phase throws, that system is stopped at the next serial step and the player sees a notice. Most simulation hooks below are interfaces you add directly to a tick system.

### World ready

Implement `IWorldReady.Ready(World world, bool fromSave)` on a system. It runs once before the first tick, right after save data has loaded (`IModSaveData.Read` is finished) or a new game has spawned the player's squad. At this point the world is active, so `Enqueue`, `Tick`, and `PostSound` all target it, and you can modify world state like in a serial phase. This is the ideal place to restore unsaved visual or runtime state.

Check `world.Start` to see how the world started (`WorldStartKind.NewGame`, `Load`, or `Import`) and `world.Start.SaveFolder` for the save directory path (`null` on a new game) if you keep sidecar files next to the save.

### Save data

Implement `IModSaveData` (`Write(Stream)`, `Read(Stream)`) on a system to save data under your system's name inside `meitou-mods/<id>.dat` in the save folder.

Always key per-character save data using `world.LastingIds.GetOrGive(character)`, never `CharacterId` (which changes on every reload). Assign lasting IDs during ticks and read `CharacterCold.LastingId` inside `Write`.

If you also write your own files next to a save, register `c.AddSaveWritten(folder => ...)`. It runs on the host thread after manual saves, quicksaves, and autosaves finish (don't touch the world from this callback).

### State hash and snapshot extras

Implement `IStateHashed.Hash(ref StateHasher h)` to include your system's state in the world hash so [`meitou-tools mod-check`](Writing-code-mods#checking-your-mod) can detect determinism issues in your mod.

Implement `ISnapshotSource` on a system to publish an immutable view of your own with each snapshot (`WorldSnapshot.Extras`, `Extra<T>()`), so host-thread UI and rendering read from the exact same tick as the characters.

On a multiplayer server, extras stay on the server unless you register a codec: `c.RegisterSnapshotExtra<T>(name, codec)` (API 9) with an `ISnapshotExtraCodec<T>` that writes and reads the extra, so replicas get it in their `WorldSnapshot.Extras` too. The extra is the same for every player. See [networked snapshot extras](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#networked-snapshot-extras).

### Commands and order takers

Define custom `SimCommand` record types, submit them with `c.Enqueue` (or any callback context's `Enqueue`), and handle them by type in your system's `Inputs` phase. Every system sees every command. Note that identical command types compiled into two separate mod DLLs are treated as different .NET types; share command types via a [mod dependency](Writing-code-mods#depending-on-another-mod).

While the game is paused, commands normally wait for the next tick. To handle a command immediately while paused, mark the command with `IPausedCommand` and implement `IPausedCommandHandler` on your system. Its `Inputs` phase runs between ticks in order alongside built-in UI commands, without advancing simulation time.

Implement `IOrderTaker` on a system to intercept each tick's due commands (and paused commands) before any system's `Inputs` runs, returning the commands left for the rest of the engine (for example, turning a move order to a vehicle driver into a drive command). Custom orders can implement `ICharacterOrder` to follow the game's player order rules.

For a command that must travel from a client to the server, register it with `c.RegisterCommand<T>(name, codec, allow)` (API 9): an `ICommandCodec<T>` writes and reads its fields, and the optional `allow(world, command)` decides whether the server accepts one from another machine. The command arrives stamped with the sender's seat (`SimCommand.Seat`), never taken from the payload. See [networked commands](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#networked-commands).

### Every frame, interior view, and camera

`c.AddFrame(frame => ...)` runs once per frame on the host thread right before rendering. The `ModFrame` parameter gives live, read-only access to the latest world snapshot (`Snapshot`, `PreviousSnapshot`, `Alpha`), tick, selection, active and hovered characters, cursor position, held mouse buttons (`Held`), Ctrl/Shift/Alt modifiers, Highlight key, pause and speed state, screen size, UI scale, camera, `Project(point)` (world-to-screen projection), `MovePoint(pixel)` (the floor or terrain point a right click targets), open screens, player key bindings, and `Notify(text, error)` for HUD notifications.

`ModFrame` also exposes view and camera controls for underground or enclosed scenes:
- `ViewedFloor` (get and set PageUp/PageDown floor), `ShownFloors`, and `InteriorAt(point)` (`ModInterior` with floor bounds, `Cavernous`, and footprint).
- `HideSurfaceOutside` (a building placement ID, or `null`): hides terrain, foliage, sky, water, weather, and outside objects while that building is open in the interior view, and lets ground picks pass through terrain. Per-mod hold (setting `null` releases only your mod's hold).
- `CameraBounds` (`ModCameraBounds`: center, radius, minimum pitch, maximum boom, or `null`): per-mod hold that keeps the strategy camera inside the bounds. Pair with `context.Graphics.Override("Exposure", ...)` for underground dimming.

To know when to yield the player's input, `ModFrame` reports `TitleOpen`, `BuildModeActive`, `ContextMenuOpen`, `DialogueOpen` (with `ActiveDialogue`), `Steering`, `PhotoModeActive`, `ModalOpen` and `TextInputFocused`. For the world around a point it offers `Weather`, `SurfaceWetness`, `RegionNameAt(point)` and `IsInteriorAt(point)`.

`ModFrame.Outline(objectId, colour)` outlines a building, furniture piece or container for that frame, the way the selected building is outlined; call it every frame you want the outline.

Keep frame callbacks fast, queue commands for gameplay state changes, and never store the `ModFrame` reference beyond the callback. Key actions receive the same view via `ModKeyContext.Frame`.

## Combat

| Hook | Signature | What it does |
| --- | --- | --- |
| Hit filter | `ICombatHitFilter.HitLanding(World, ref PendingHit hit)` | Modify the `DamagePacket` (cut, blunt, pierce, stun, bleed, armour penetration) before armour is applied, or set `Cancelled = true` (turns a melee hit into a miss or lets a bolt pass through). Runs before hit observers. Does not fire for doors or walls. |
| Hit observer | `ICombatHitObserver.HitResolved(World, in CombatHit hit)` | Fires for every landed melee hit, bolt hit, and execution blow, reporting damage dealt, armour absorbed, body part, attacker, and victim. |
| Hit feed | `c.AddCombatHitFeed(hits => ...)` | Visual-only feed (blood, hit markers). Runs once per frame on the render thread with all hits since the previous frame. |
| Hit reactions | `IBlowReactionFilter.Reaction(World, in BlowReactionAsk)` returns `BlowReactionKind` | Override the stagger caused by a hit or bolt: `None`, `Light`, or `Heavy` (knockback). Runs serially on hit. |
| Armour | `IArmourFilter.Piece(World, in ArmourAsk)` returns `ArmourPiece` | Override a worn armour piece's stats when a hit checks it (useful for degraded, enchanted, or dynamic gear). Coverage still comes from the FCS record. Runs serially. |
| Combat speed | `ICombatSpeedFilter.Rate(World, in CombatSpeedAsk)` returns a rate | Scale attack speed, block speed (can exceed vanilla caps), crossbow reload rate, or bolt flight speed. **Runs concurrently on any thread.** |
| Defences | `ICombatDefenceObserver.Defended(World, in CombatDefence)`; `ICombatDefenceFilter.Defence(World, in DefenceChoiceAsk)` returns a technique | Observe every blocked, parried, or dodged melee attack, or pick which block/dodge technique a fighter attempts (`-1` for none). The filter **runs concurrently on any thread**. |
| Target choice | `ITargetScoreFilter.Score(World, in TargetScoreAsk)` returns a score | Adjust how fighters, combat joiners, aggro checks, assaults, and manned turrets (`TargetChoiceKind.Turret`) score potential targets (highest score wins). Includes `CombatMode` and `LawEnforcer`. **Runs concurrently on any thread.** |
| Engagements | `ICombatEngageFilter.Allows(World, in EngageAsk)` | Block a fight from starting (`EngageKind.Start`, serial) or veto a candidate during target selection (`Choice`, any thread, including manned turrets and `Shoot At` orders). First veto wins. |
| Combat moves | `c.AddCombatMove((world, id, tick) => CombatMove?)`; `CombatSystem.ModMoveBlockOf(world, id)` | Play a `CombatTechnique` animation, or any `ANIMATION` clip via `CombatMove.Clip(animation, progress)` (such as kneeling or crouching), whenever the game isn't playing its own animation. Visual only; deals no damage. **Runs in parallel:** must be fast, read-only, and deterministic. Poll `ModMoveBlockOf` to see if the game interrupted or blocked the move. |
| Combat reads | `CombatSystem.AttackSkill`, `MeleeDefence`, `EffectiveDodge`; `CharacterFacts.UnderMeleeAttack` | Pure, thread-safe reads of effective melee attack/defence/dodge skills and whether a character is under immediate melee threat. |
| Mod-fired shots (API 10) | `CombatSystem.ModShot(world, new ModBolt(shooter, target, from, direction, speed, range, damage) { Mesh, Turret, TracerLength, ShootSound })`; `ModShotOver(world, shooter, target)` | Fire a bolt in a character's name from a gun your mod aims and times itself. The game flies it, and its hits, friendly fire, XP, crime and relations follow a crossbow bolt's rules through the hit filters and observers. `Turret` makes it count as a turret's shot; `TracerLength` sets the tracer's length (display only). Returns the bolt's number, or -1 when nothing was fired. Serial phases; bolts are not saved. |
| Turret rules for mod guns (API 10) | `GunTarget`, `GunAim`, `GunLineClear`, `GunXp`; `CharacterCold.ModGun` | The game's turret rules for a mod's own gun: choosing a target (senses, Shoot At orders, engagement and target score filters), the led aim point, the line-of-fire check and the gunner's XP. Set `ModGun` to your own key to make a character count as a gunner while it mans no turret of the game. |

Concurrent filters (any thread) must be fast, thread-safe, and strictly read-only against settled tick state. If a filter throws or returns an out-of-range value, the engine keeps its default value, stops calling that filter starting on the next tick, and logs the fault into the state hash.

Custom weapons, weapon classes, and firearms are mostly data-driven; see "Weapon types" and "Ammunition" in [`docs/modding.md`](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#registration-surface). To make a weapon train a custom skill, register the skill with `c.AddSkill` and reference it in the `WEAPON` record's `meitou skill` field.

## Characters

| Hook | API | Notes |
| --- | --- | --- |
| Deaths | `ICharacterDeathObserver.Died(World, in CharacterDeath d)` | Fires for every death, both on-screen and in off-screen platoon fights, with cause, `DeathSite`, killer, and killer's faction (none for bleeding, starvation, etc.). If your mod kills a character directly, call `Deaths.Report(world, victim, killer, site)` so observers get notified. |
| Lifecycle and state observers | `IKnockoutObserver`, `ILimbObserver`, `ICarryObserver`, `IHeldStateObserver`, `IFactionChangeObserver`, `IRecruitObserver`, `IEquipObserver`, `ICharacterRemovedObserver` | Serial observers fired in slot order after `SlowWorld` (and before removal while the character is still readable). `LimbChange` includes `LimbCause` (`Blow`, `Wound`, `Eaten`, `Rack`, `Surgery`, `Other`) and `By`; `HeldStateChange` includes `HeldCause` (`Released`, `Bought`, `Lifted`, `GotOut`, `Bailed`, `LaidIn`, `Other`) and `By`. Zero overhead when unregistered. |
| Experience | `IExperienceFilter.Gain(World, in ExperienceGain g)` returns amount | Scale or zero out XP gains by character, stat, or `ExperienceSource`. The input carries `Level` and `Cap`; override `Adjust` to raise or lower the level cap (even above 101). Mod skills pass through the filters too (`ModSkill.Gain`, and combat XP from a weapon's `meitou skill`), and a mod can name the source of its own gains with `CharacterStats.Gain(stat, amount, cap, source)` (for example `ExperienceSource.Work` for a cook at a stove). **Runs concurrently on any thread:** keep it fast, thread-safe, and read-only. |
| Limb surgery | `LimbSurgery.Amputate(world, context.Population, patient, limbSlot, how)`; `Detach(world, patient, limbSlot, out limb, by)`; `Fit(world, population, patient, limb)` | Take limbs off or fit and remove prosthetics on purpose, with everything the game's own cut or fitting does (look, blood loss, the lost-limb line). `LimbAmputation` sets who cuts, blood loss, bleeding, a treated stump, a dropped limb and toughness XP. Limb observers hear `LimbCause.Surgery`. Returns false and changes nothing when refused. Serial phases only. |
| Speed caps | `cold.SpeedCaps.Set(key, speed)` / `Remove(key)` | Cap a character's walking speed under your own key; the lowest cap counts. Holds every walk out of combat (fight steps are not held). Not saved: keep it in `IModSaveData` and set it again in `IWorldReady`. Serial phases only. |
| Need rates | `INeedRateFilter.Rate(World, in NeedRateAsk)` returns rate | Change how fast a character's needs drain (`NeedKind.Hunger`); the HUD updates to match. **Runs in parallel:** keep it fast, thread-safe, and read-only. |
| Health changes | `IHealthChangeObserver.HealthChanged(World, in HealthChange)` | Reports every change to flesh, stun, bandages, splints, or blood, with before/after values and `HealthChangeKind` (hit, body, first aid, environment, eaten, rack, other). Fires once per tick after `SlowWorld`. |
| Part maximum | `IPartMaxFilter.Max(World, in PartMaxAsk)` returns max HP | Getter-only override of a body part's maximum HP (`HealthPart.MaxHp`) without changing saved stats. **Runs in parallel** during the body step. |
| Medical reads | `MedicalState.ProbablyDying`, `CanGetUpWakeUp`, `ReallyHungry`, `CanKick`, `Crawling`, `BloodKo` | Pure, thread-safe reads of medical status as of the last medical tick. |
| Removals | `IRemovalVeto.Keep(World, in RemovalAsk)` | Prevent a corpse from decaying or unloading, or stop a platoon from despawning (`RemovalKind`). Checked again on the next cleanup pass. `PlatoonOrphaned` can run on any thread. |
| Refresh | `CharacterRefresh.Refresh(c.Population, cold, kind)` | Rebuild a character's combat stats, drawn weapon, gear colours, or appearance after modifying worn gear (`Equipment`) or visuals (`Look`). Serial phases only. |
| Placing | `CharacterPlacement.Place(world, characters, at)` | Teleport living characters to a location immediately (for custom starts, scene transitions, or fast travel). Spreads them out like a move order and clears their order queues. Use `WalkableNear` to just find valid positions. Serial phases and `IWorldReady`. |
| Modifier table | `world.Modifiers.ForRaceGroup(groupId)`, `ForRace(raceId)`, `ForCharacter(id)` | Keyed modifiers (`Set`, `Scale`, `Multiply`, `Add`, `Floor`, `Cap`, and `SetTrait`) covering any stat (including mod skills), body number (`BodyNumber`: carry, heal/bleed/hunger rates, blood capacity, run/walk/swim speed, vision range, combat speed, extra attack slots, damage taken, slave price), or race trait (`RaceSwitch`, `ImmuneTo`, `Eats`). Order-independent across mods. Set in serial phases; not saved (reapply in `IWorldReady`). |
| Stat and carry modifiers | `cold.Stats.Modifiers.Set(key, stat, amount)`; `cold.Stats.CarryModifiers.Set(key, CarryTerm, amount)` | Direct per-character stat and carry-weight bonuses. Folded into `world.Modifiers` (the modifier table covers the same and more, plus race and race-group scopes). Not saved. |
| Status effects | `c.AddStatusEffect(new StatusEffect(id, name) { ..., Modifiers, Terms })`, then `effect.Apply(world, character, hours, stacks)` | Named, timed, stackable buffs/debuffs with stat `Modifiers` and modifier-table `Terms` (run speed, damage taken, weather immunities, race switches, etc.). Shown on the HUD's State line and saved with the character. Use the shared tags and priorities in [status effects across mods](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding-status-effects.md) so effects from many mods combine cleanly. `StatusEffects.Forget(stats, id)` drops any effect id, registered or not (for example one from a mod that is gone). |
| Skills | `c.AddSkill(new ModSkill(id, label, column) { ..., Group })`, then `skill.Level`, `Set`, `Gain` | Adds a custom skill to a stats-window column, optionally under a custom `-Group-` heading. Columns past 18 lines scroll with the mouse wheel. Saved with the character. Keep the ID stable (numeric stat indices depend on load order). |
| Character editor and look extras | `c.AddEditorRows(ctx => rows)`; `c.AddLookExtras(ctx => extras)` | Add custom sliders, choices, picks kept by id (`LookRow.Pick`, with descriptions and unavailable reasons), switches (`LookRow.Toggle`), headings and text lines to the character editor tabs (`LookRowScope.Character` keeps a value through Reset, a race or gender change and Import), and apply shape-key `PoseWeights`, skin/eye `LookTint` disks, or a replacement `LookBody` (mesh and textures) when a person's look is built. |
| Medical meters | `c.AddMedicalMeter(label)`, then `meter.Set(cold, reading)` | Adds a progress bar to the medical panel below Hunger. Maximum of four across all mods. Visual only. |
| Task bars | `cold.ModTaskBar = new TaskBar(caption, progress)` | Floating progress bar above a character (like lockpicking). Only clear bars you set. Visual only. |
| Bone anchors and meshes | `cold.DrawAnchor = new DrawAnchor(...)`; `cold.SetBoneMesh(new BoneMesh(...))` / `RemoveBoneMesh(key)` | Attach a character's rendered model to another character's bone (e.g. a rider on a mount) or attach a rigid mesh to a bone (e.g. a saddle). Visual only. |
| Lasting IDs and tags | `world.LastingIds.GetOrGive(character)`, `Find(id)`, `KeptIds()`; `world.CharacterTags.Set/Get/Find(...)` | Persistent 64-bit character IDs and per-mod saved string tags (`CharacterTags`) that survive across saves without overwriting other mods' tags. |
| Character loaded | `ICharacterLoadedObserver.Loaded(World, in CharacterLoaded)` | Fires when a character comes into the live world: initial residents once after world ready, characters of a deferred platoon when it activates, and stored characters returning from streaming (with a new live id but the same lasting id). Read the name and `LastingId` from `Cold(slot)` in the callback. |
| Slave owners | `FixtureRegistry.SetSlaveOwner(world, slave, owner)`; `SlaveOwnerOf(world, slave)` | Make a character the owner of a slave or escaped slave, as the original's owner handle does: the escape distance is measured to them, the Obedient Slave job names them, and saves write them as `slaver`. Serial phases or between ticks. |
| Character save fields | `world.SaveFields.SetInt/SetFloat/SetBool/SetString(character, CharacterSaveRecord, key, value)` | Store custom keys directly inside a character's vanilla `Orders` or `Stats` save record (for example, to stay compatible with an original-game plugin's saved fields). |
| Sleep clock and beds | `cold.BedUsedHours`; `world.Fixtures.Find(bedId)` (`Occupants`, `Capacity`, `Holds`, `HeldCount`, `IsFree`) | Read game hours of the character's last bed update and inspect who currently shares a bed fixture. |
| Hunger level | `cold.FedTo` | Override the minimum hunger level for a character (e.g. a captive carried by your squad). Not saved. |
| Body shapes and worn unarmed weapons | Data only | Races can have any number of body parts, missing or extra limbs, and new part types (like tails) defined via FCS records; see [bodies of other shapes](https://github.com/VlcekM/MeitouClient/blob/master/docs/game/character-stats.md#bodies-of-other-shapes-meitou). A `WEAPON` with the unarmed `skill category` fights as martial arts and wears on the skeleton. |

## Items and trade

| Hook | API | Notes |
| --- | --- | --- |
| Item use and tags | `c.AddItemUse(recordId, use => bool)`; `item.SetTag(c.Id, value)` / `item.TagOf(c.Id)` | Handles right-clicking an item in the player's inventory. Multiple mods can register for the same record (asked in load order until one returns `true`; call `Inventory.RemoveOne` to consume it). Use `item.SetTag(c.Id, value)` for a saved per-mod tag without colliding with other mods, alongside the shared `ItemInstance.ModTag`. |
| Items used up | `IItemUseObserver.ItemUsedUp(World, in ItemUsed u)` | Fires whenever an item is consumed: food bites, medkit charges, fired bolts, building materials, broken tools, machine inputs, research materials, and read maps/blueprints. |
| Items created | `IItemCreatedObserver.Created(World, in ItemCreated)` | Fires for every newly spawned item (loot, crafted goods, shop stock, starting gear), with `Place` (`Ground` or `Container`), `Site`, and `Town` for loot. You can set `ModTag` here and adjust a `Loot` item's `Level` (grade). |
| Trade prices | `ITradePriceFilter.Price(World, in TradeDeal deal, long price)` returns price | Override prices shown in the trade window and paid by NPC shoppers. `deal.Item` gives full access to the item (`ModTag`, quality, maker). Must be read-only because prices are queried multiple times. |
| Sales | `ITradeObserver.Traded(World, in TradeSale)` | Fires after every completed trade (NPC shoppers and player trades), after money and items change hands, with buyer, seller, site, price, and buy-back flag. |
| Storage use and priority | `IStorageFilter.Allows(World, who, storage, StorageUse, record)`; `IStoragePriority.Priority(...)` | Block autonomous AI searches from using specific containers, or rank allowed storages from `Forbidden` to `Critical` (asked separately for put and take; query combined rank with `world.StorageRank`). Never blocks player drags or direct orders. **Runs on any thread.** |
| Ditch items | `IDitchItemFilter.Keeps(World, in DitchItemAsk)` | Return `true` to keep a specific carried item out of automatic ditch-resources, excess-loot, or town errand trips. **Runs on worker threads:** keep it fast and read-only. |
| Inventory access | `IInventoryAccessFilter.Access(World, in InventoryAccessAsk)` returns `InventoryAccess` | Control whether the player can open another character's inventory (`Open`) and whether it counts as the player's own without theft/steal rolls (`Own`). **Runs concurrently on any thread.** |
| Inventory arrange | `IInventoryArrangeFilter.Arrange(World, in InventoryArrangeAsk)` returns `InventoryArrangement?` | Customize inventory grid sorting whenever the game arranges items (ARRANGE button, making room, shop stock). Call `InventoryCommands.Arrange(world, root, owner, reason)` to trigger it from a custom button. |
| Mod containers | `IContainerSource.Container(World, key)` and `Reaches(World, slot, key)` | Expose custom or virtual containers (for example inside a vehicle) so standard orders and inventory windows can open and use them. |
| Ground items | `World.GroundItems.Move(id, position, rotation)` (or a batch of `GroundItemMove`); `IGroundItemMoveObserver.GroundItemMoved` | Move an item lying in the world without picking it up (keeping its id, stack and ownership), for moving platforms, conveyor belts, carts or tidying mods. Saved and hashed; the item is redrawn at its new pose. Serial phases only. |
| Container sections (API 8) | `IContainerSource.Sections(world, key)`; `Refuses(world, in ContainerSectionAsk)` | Give a mod container named one-item sections beside its main grid (`ContainerSection(name, width, height)`), shown as [item slots](#interface-and-input) in mod windows, with your own rule for what each section takes. From API 10 the same rule is also asked about the container's main grid (section name `main`), so a rule that only knows its own sections should return `ask.Refusal` for any other name. |
| Production holds (API 8) | `IProductionHold.Holds(World, in ProductionHoldAsk)` | Pause producing an item at a machine, bench or farm: operators move on, haulers skip it, a bench crafts the next free item in its queue. **Runs on any thread:** quick and read-only. |
| Equipment slots | `c.AddEquipmentSlot(new ModSlot(section, fcsSlot, w, h, x, y) { MaxItems, Secondary, RollFromClothing, Label })` | Adds a custom worn-gear slot, optionally multi-item (`MaxItems`), explicit-move-only (`Secondary`), rolled for generated NPCs (`RollFromClothing`), and captioned (`Label`). See [Writing code mods](Writing-code-mods#equipment-slots). |
| Wear rules | `c.AddWearRule((item, race, animal) => bool)`; `c.AddWearRule(WearAsk => WearAnswer)` | Refuse items by race, or use the full `WearAsk` form (with wearer, section, character record, lasting ID, and faction) to return `Allow`, `Refuse`, or `NoOpinion`. Returning `Allow` can override race lists and `no hats`/`no shirts`/`no shoes`. **Runs on any thread:** must be fast and deterministic. |

## Crime and factions

| Hook | API | Notes |
| --- | --- | --- |
| Crimes | `ICrimeObserver.CrimeNoted(World, in CrimeEvent e)` | Fires on every pending crime or bounty transition (`CrimeEventKind`: `Pending`, `Witnessed`, `Booked`, `Lapsed`, `Expired`, `Cleared`), including `EndReason` and `EndTown` when a crime or bounty ends. Inspect `CharacterCold.Bounties` / `Pending` for characters you haven't tracked from the start. |
| Bounty payments | `IBountyPaymentObserver.BountyPaid(World, in BountyPayment)` | Fires once for every positive native bounty payout (desk claim or cage handover), with claimant, target, paying faction, and cats paid. |
| Raid endings | `IRaidObserver.RaidEnded(World, in RaidEnd)` | Fires once when a hostile campaign against a player town enters its final phase (defeat, retreat, victory with open defences, assault time limit, return home, or ended without assault), with `Reached` and `FoughtPlayer`. |
| Goods taken | `IGoodsTakenObserver.GoodsTaken(World, in GoodsTaken t)` | Fires whenever a player character takes items owned by someone else, or pulls from the player's own containers or machines, even when vanilla wouldn't treat it as a crime. |
| Relation changes | `IRelationChangeObserver.RelationChanged(World, in RelationChange r)` | Fires on every faction relation change along with its `RelationCause` (deed, crime, captive sold, dialogue, war, debug). You may modify relations from inside this callback. |
| Bounties | `CrimeSystem.AssignBounty(world, character, faction, amount)` / `ClearBounty(world, character, faction)` | Add or clear a bounty directly (like dialogue actions do), without triggering a crime event or message. Serial phases and `IWorldReady`. Still notifies crime observers as `Booked` / `Cleared`. |
| Steal roll | `CrimeSystem.StealRoll(world, thief, watcher, chance, faction, victim)` | Run vanilla's theft detection roll for custom stealing mechanics. If caught, triggers watcher reaction, Theft crime, and Thievery XP; returns `true` when caught. Serial phases only. |
| World states | `var state = c.AddWorldState(recordId)`, then `state.Set(world, bool)` / `Clear(world)` / `Answer(world)` | Override a `WORLD_EVENT_STATE` from code; dialogue, spawns, town overrides, and campaigns follow your value. Multiple mods can claim the same state (latest mod in load order with a value set wins). World decisions made under it persist in the save. |
| Faction list | `c.ArrangeFactionList(rows => rows)` | Reorder, rename, hide, or group entries on the Overview screen's Factions tab. Runs on the host thread. |

## Dialogue

```csharp
c.AddDialogueCondition(1100, check => check.Matches(IsRaining(check.World)));
c.AddDialogueEffect(1100, act => act.World.Post("Something happened"));
```

Use your registered code as a `DIALOG_ACTION`'s `condition name` or `action name` (codes `1000` through `1006` are reserved by built-in `BFrizz_Extra_Extensions`). Conditions receive the action's `tag` and must be read-only (they run for UI previews too), while effects run serially when the line plays. See [Writing code mods](Writing-code-mods#dialogue-conditions-and-effects).

| Hook | API | Notes |
| --- | --- | --- |
| Dialogue choices | `IDialogueChoiceFilter`; `IDialogueChoiceObserver.ChoicePicked` | Intercept a player's reply before vanilla effects run (return `true` to claim it and end the conversation), or observe every non-bail choice. Runs serially. |
| Speech bubbles and chains | `DialogueSystem.Say(world, who, text, SpeechOptions)`; `StartChain(world, turns, options)`; `IsSpeaking`, `IsInConversation`, `LineOnShow`, `StopSaying`, `ChainStatus`, `StopChain` | Show ambient or large/interrupting speech bubbles over characters (optionally facing a listener, logged, or non-holding) and run timed multi-character speech chains. Serial phases only; not saved or hashed. |
| Dialogue tokens | `registration.AddDialogueToken(ctx => text)` | Resolve custom `/TOKEN/` placeholders in dialogue lines (bubbles and conversation window) with speaker, listener, event, and root context. Display only. |
| Speaker-aware line text | `registration.AddText(source, dialogue: true)` | Override dialogue line text per speaker, listener, conversation event, and root (see Shown text under Interface and input). Display only. |

## AI and behaviour

All characters (player and NPC) pick what to do through one unified chooser: direct orders first, then jobs and goals by priority tier and score, then a fallback task. See [AI goals and orders](AI-goals-and-orders) for a complete tutorial and worked example. Requires API 3; for hooks replaced in API 3, see [Moving from API 1 or 2](AI-goals-and-orders#moving-from-api-1-or-2).

### Goals, jobs and orders

- Goals (chosen dynamically by the AI): claim a task ID (1000+) with `c.AddGoalType(type, name)`, add an `AI_TASK` record with that `enum` to an `AI_PACKAGE` or `AI Goals` list, implement `IChooserOwner` on your system, and register an `IModGoal` via `chooser.Goal(type, goal)`. `Desire` runs concurrently on multiple threads (pure, deterministic read); `Start` runs serially to launch the character's task with `TaskSource.Goal`; `End` fires if the goal loses control. Finish your goal early with `ModGoals.Done` and check ownership with `ModGoals.Holds`. Active goals are not saved.
- Mod jobs: claim an ID (1000+) with `c.AddJobType(type, name)`, register an `IJobSource` via `chooser.Jobs(type, source)`, and add jobs to `CharacterCold.Jobs`. Works for any character with a job list, shows `name` in the jobs panel and on the HUD Goal line, and is saved in the character's job list (cleanly dropped on load if the mod is uninstalled).
- Orders: call `world.GiveOrder(actor, row, target, site, point, queued)` or `world.GiveOrder(actor, row, OrderOptions)` from a serial phase to issue a direct order through the player's order queue (including `OrderOptions.Reach` for custom work reach, `TaskType.MoveCusOrdered`, `TaskType.FindWeapon`, and `TaskType.EatTargetAlive`).
- Formation moves and squad slots: set `MoveOrder.Points` (per-character destinations in one speed group) and `MoveOrder.Facings` (arrival yaw in radians, not saved). Queue `SquadFormationSlots(squad, slots)` to assign custom follower offsets in the formation frame (not saved; followers settle within 2 units of their slot).
- Checking goal membership: query `AiSystem.WeighsGoal(world, slot, type)` or `PopulationSystem.GoalDuty(world, squad, role, type)` from a serial phase (`AiSystem.RoleOf(world, squad, id, cold)` accounts for stand-in leaders).
- Desire filters: register an `IGoalDesireFilter` via `chooser.DesireFilter(...)` to adjust desire scores for built-in or mod goals, plan steps, queued orders, jobs, and held current-goal scores (`GoalDesireKind.HeldScore`). **Runs on any thread:** keep it fast and read-only.
- Job choice and workplace slots: call `AiSystem.WorkSlots(building)` to check held vs. free slots, `AiSystem.HoldWorkSlot` / `ReleaseWorkSlot` to reserve a slot for a mod worker (not saved), `SetSquadWork(squadId, building)` to assign a squad's work building, `SetSquadConduct(squadId, SquadConduct)` (`GateInside`, `CloseDoors`), or implement `IJobScoreFilter` (any thread) to score candidate workplaces for jobs 189 and 190.
- Bed search: implement `IBedFilter.Allows(World, in BedAsk)` (any thread) to admit or refuse beds for both player characters and NPCs (including home beds and visitor beds). This replaces the old `BedSystem.PlayerBedRent` property, letting mods implement bed rental and custom bed rules directly.
- Starting character actions: inside a goal or job, drive characters using `TaskStart.Walk`, `CharacterOrders.Sneak`, `LockSystem.Picking.Step` (with `LockSystem.WorkSpot`), `CrimeSystem.Pickpocket`, `CarrySystem.BeginPickUp` / `BeginPutDown`, `ArrestSystem.TakeOver`, `AggroSystem.Spotted` / `Unseen`, and `ProductionSystem.SitOn`.
- Job checks: `world.Decisions.JobCheck(world, slot, k)` answers whether job `k` of a character's job list would run now, asked the way the job pass asks it (repertoire, list tests, contributors and desire filters), returning `Can` or the reason it would not (`Why`). It starts and records nothing. Serial phases only.

### Shared plumbing

- Task handlers: implement `ITaskOwner` and call `t.Register(row, handler)` inside `RegisterTasks(TaskHandlers t)` for any task row (1000+) you claimed. Your `ITaskHandler` receives `Start`, `End(task, TaskEnd)`, and `Done` callbacks in serial phases. Call `tasks.Of(task)` if you want to chain onto the built-in movement handler.
- Goal claims: implement `IGoalSource.Publish(World, SquadGoals goals)` to publish `(worker, target)` pairs so squadmates' AI finders (looting, first aid, errands) don't pick targets your characters are already handling. Claims expire 3 seconds after their last publish. Read-only, fixed order.

## Squads, towns and the world

All calls and commands below run in serial phases unless noted. Whenever a command accepts `Owner: context.Id`, pass it: if a player later loads the save without your mod, Meitou automatically returns control of the squad to the player with a notice instead of stranding the save.

| Hook | What it does |
| --- | --- |
| `SetSquadAutonomy(squad, on, Independent, Owner)` | Hands a player squad over to AI control. Pair with `ChangeAi`, `StartContract`, `EndContract`, `SetSquadHome`, `SetSquadWork`, and `SetSquadConduct`. Set `Independent: true` for player-faction squads the player shouldn't command directly (staff, caravans). `StartContract { AnyRange = true }` removes range limits on contract assaults. |
| `SetSquadPackages(squad, packages)` | Assigns multiple AI packages by slot at once (`ChangeAi` is the single-package shortcut). Saved, and works on NPC squads too. |
| `SetSquadOptions(squad, options, Owner)` | Gives a player-faction squad its own `SquadAi` flags (sit, sleep, share food, heal, etc.) instead of using the global player settings. Pass `null` to revert. |
| `SetSquadUncounted(squad, on, Owner)` | Excludes a squad from the faction's `max faction size` limit. |
| `SetSquadPurse(squad, own, Owner)` | Gives a squad its own separate cats balance for trading and expenses. |
| `SetSquadShop(squad, on, Template, Owner)` | Turns a player-faction squad into a shopkeeper that the player can trade with. |
| `SetSquadDormant(squad, on, Owner)` | Puts a squad to sleep so its zone can unload normally. |
| `PopulationSystem.SpawnPlatoon` | Spawns an NPC platoon from a `SQUAD_TEMPLATE` near a point with a starting purse. Setting `maxMembers > 0` caps its size (taking the first members from the template, leader first), preserved if the squad respawns. |
| `Platoon.ModTags[c.Id]`, `world.Platoons.FindByTag(c.Id, tag)` | Attach a saved string tag to a platoon so you can locate it after reloading (numeric platoon IDs change on load). The older `Platoon.ModTag` is a single string shared across all mods. |
| `PopulationSystem.SpawnIntoPlayerSquad` / `JoinPlayerSquad` | Spawns a new character directly into a player squad (pass `SpawnOptions(Age, IgnoreCaps)` to set animal age or bypass squad/faction size caps), or moves an existing NPC into it. |
| `PopulationSystem.Defect` / `DefectSquad` | Moves a living free NPC or a whole loaded NPC squad and platoon to another NPC faction. `DefectSquad` keeps IDs, members, home, town, purse, shops, and AI packages. |
| `population.DespawnPlatoon(world, platoon)` | Permanently removes a platoon (cannot be used on town garrisons or player squads). |
| `PopulationSystem.RequestCampaign` | Queues a `FACTION_CAMPAIGN` against a town, just like dialogue actions do. |
| `PopulationSystem.HoldPlatoon` / `SendPlatoon` | Off-screen only: freezes a roaming platoon's stand-in and routes it toward a point or character. Once it loads on-screen, steer it with orders, goals, or package changes (see [Platoons off screen](AI-goals-and-orders#platoons-off-screen)). Passing your `c.Id` creates a named hold that saves with the platoon. Read `Platoon.Regenerate` / `AwaitsLeave` to detect a platoon held unloaded until the player leaves so it can regenerate. |
| `IPlatoonObserver.PlatoonChanged(World, in PlatoonNotice)` | Fires once per tick when platoons are `Added`, `Removed` (with reason: despawned, lost a fight, empty, mod-removed), `Loaded`, `Unloaded`, or `Arrived` at a destination your mod set. |
| `ITownLifecycleObserver` (`TownLoaded`, `TownUnloading`) | Hear when a placed town's site is committed (even with no residents) and before it is torn down. Already loaded sites are reported once after world ready. |
| `ITownSwitchObserver` | Hear every town version change as a `TownSwitch` (old and new `TOWN`, and the old version's unloaded platoons left homeless). During the call, `RehomePlatoon(world, platoon, site)` moves such a platoon into another unloaded town as a guest; those still homeless afterwards are despawned. |
| `IOffscreenFightRule.Judge(World, first, second)` | Override off-screen combat between hostile platoons: return `Fight`, `Skip`, `FirstWins`, or `SecondWins`. Every rule is consulted; any `Skip` cancels the fight. |
| `PopulationSystem.Data.Roads` | Read-only road graph used by off-screen travel (`NearestRoad`, `RoadsNear`, `Route`, junctions, roads, points). Safe from any thread. |
| `ConstructionSystem.PlaceSites(world, plans, complete)` | Places player-faction buildings just like build mode's Confirm (`complete: true` finishes them immediately). Place interior furniture in a second call with the building as `Parent`. Returns the created sites and outpost for `SetSquadHome`. |
| `world.Fixtures.TakeOverBuilding(world, building)` | Transfers a town building and its interior contents to the player at no cost without emptying it (moves resident squads out and saves ownership). |
| `PopulationSystem.CheckOverrides` / `ApplyTownVersion` / `AllowGuestResidents` | Run or force a town override (`keepResidents: true` switches town version without emptying existing residents), or allow non-player resident squads to live in a player-faction town. |
| `world.Fixtures.DamageBuilding(world, building, amount, attacker)` / `SetRuined(world, building, destroyed)` / `CanRuin` / `Condition` | Damage a town building (not the player's) down to a ruin, ruin it at once, or stand a ruin up whole again. Residents of a ruined building move to another house of their town, and a shop moves its stock. Condition and ruin state are saved. Implement `ITownBuildingObserver` (`BuildingDamaged`, `BuildingRuinChanged`) to hear each change, including ruins made by a town override. Serial phases only. |
| `VisitTown` command | Sends a wandering trader to visit a player outpost (or player-faction placed town) for `N` hours. |
| `WorldSnapshot.WorkSites` | Lists every site named by a living player character's job (`Building`, `ResourceNode`, `TownMachine`, `TrainingDummy`, `Seat`). |
| `Squad.ModTags[c.Id]`, `PlayerTown.ModTags[c.Id]` | Persistent string tags on player squads and outposts (their numeric IDs change on every load). |
| `ProductionSystem.SitOn(world, slot, seat, row, source)` / `CanSit` | Seats a player character or NPC on a chair or throne after validating the seat, character, and doors (`CanSit` runs the same check without side effects). Built-in AI sitters always take priority. Not saved; re-seat after loading. |
| Terrain patches (API 5): `context.Terrain` | Reshape terrain heightmap samples at runtime (`Set(TerrainPatch)`, `Remove`, `Ids`, `Find`, `ReadSamples`, `HeightAt`, `ReadBaseSamples`, `BaseHeightAt`). Saved with the world. |
| Map patches (API 6): `context.Maps` | Paint ground layers, biomes, and areas at runtime (`Set(MapPatch)`, `Remove`, `Ids`, `Find` by `MapKind`). Saved with the world. |
| Navmesh shapes: `context.Navigation` | Insert or remove runtime walkable or obstacle boxes in the navmesh (`Set(NavRuntimeShape)`, `Remove(key)`), rebuilding affected zones. |
| Carriers (API 4): `Meitou.Simulation.Carriers` | Suite of hooks for moving vehicles, ships, and lifts: `CharacterCold.ModHold`, `ModClip`, `CarriedTurret`, `Mod<T>` / `SetMod<T>`, `Aboard`, `BuildSite.Carried` / `Stowed`, `World.CarrierSpaces` (`SetFloors`, `SetLanes`), `PursuitPaused`, `Strike`, `CombatSystem.ModBlow`, `RagdollSystem.Obstacles`, and `StaticTiles`. |

## Interface and input

All UI and input callbacks run on the host thread. Never modify world state directly; queue commands instead.

| Hook | API | Notes |
| --- | --- | --- |
| UI extension | `c.AddUi(IUiExtension)` | Register custom styles, controls, actions, overrides for vanilla UI, and HUD slot widgets (`UiSlots`). Supports mod images (`UiNodeKind.Image`), live portraits (`PortraitOf`), single-line text inputs (`UiNodeKind.TextBox` with `Focus` and `Submit` on Enter), scrolling lists (`UiNodeKind.ScrollView` with `ScrollTo` / `ScrollOffset`), overlay `Layer` (`Hud`, `Back`, `Popup`), and `UiFrameContext.Measure`. |
| Node styling and pointer events | `TextScale`, `TextColour`, `Tint`, `Opacity`, `Tooltip`, `ImageCrop`, inline `#RRGGBB` colour tags; `Pointer` (`Release`, `Drag`, `Wheel`, `Hover`) and `Buttons` | Style individual nodes without creating a style preset. Receive drag deltas (e.g. draggable windows), drop targets (`Over`), mouse wheel, hover, and extra mouse buttons via `UiActionContext.Kind`. Set `ShowWithHudHidden` to keep an overlay visible when F7 hides the HUD. |
| Mod windows (API 4) and layouts | `c.AddWindow(id, layout, bind, action)`; `c.AddLayoutReplacement(layout, file)` | Register a custom MyGUI `.layout` window (`context.Interface.OpenWindow`, `CloseWindow`, `IsWindowOpen`), or replace a built-in `.layout` file from your mod folder. `TabControl` pages work as in the game's windows (`bind.Tab`, `bind.SelectTab`). |
| Item slots in mod windows (API 8) | `bind.ItemSlot(new UiItemSlot(key, section, x, y) { Anchor, Cell, Tint, Frame })` | Show a [container section](#items-and-trade) as a drag-and-drop item slot with the game's slot skin, tooltip and placement highlight. |
| Native Meitou HUD (API 7) | `c.MeitouUi` (`AddHudDock`, `AddInspectorSection`, `AddUtilityPill`, `AddOverviewTabButton`, `AddPanel`, themes via `ui-theme.json`); `meitou.ui` in KenshiLua | Add docks, inspector drawers, command dock buttons, clickable utility pills, toolbar buttons on any Overview tab, portrait overlays and floating windows to the Meitou-style HUD, enrolled in HUD Edit Mode. See [Meitou UI modding](https://github.com/VlcekM/MeitouClient/blob/master/docs/meitou-ui-modding.md). |
| Fallback fonts | `registration.AddFallbackFont(path)` | Register a TTF/OTF font used whenever the active UI font lacks a glyph (such as CJK characters or symbols). In Meitou mode, Kenshi's own language fonts follow added fallbacks automatically. |
| Shown text and translations | `registration.AddText(ctx => text, dialogue)` / `RefreshText()`; `c.AddTranslations(...)`, `c.Tr`, `TrIn`, `Plural`, `c.Language` | Override displayed messages, record names/descriptions, character/squad/outpost/faction names (with `Character` lasting ID and `ShownPlace`), and dialogue lines (display-only; runs on any thread). Load gettext `.mo`/`.po` catalogues or in-memory translations for your mod's own UI and strings. |
| Screen controls | `registration.AddScreenControls(screen, anchorWidget, placement, ctx => node)` | Inject custom UI nodes inside or beside widgets on built-in screens and the HUD. Supports `UiScreens.ItemCells` (per item slot), `UiScreens.Portraits` (badges on squad portraits), `UiScreens.SquadCells` (per squad box on Overview), and `MapImage` on the Overview map. |
| Screen overrides | `registration.AddScreenOverrides(screen, widgetPattern, ctx => override)` | Change a built-in widget's `Caption`, `TextColour`, `PortraitOf`, `Bounds`, or `Visible` state. |
| Screens and game speed | `c.Interface` (`ModInterface`) | Open the character editor, Overview tabs, build mode, or mod windows; inspect screen bounds; select a building in build mode; call `MoveSelection` / `OpenContainer`; read/set game speed and pause; call `HoldPause()` to keep the game paused while your window is open. |
| World objects and ground press (API 4) | `c.AddWorldObjects(pick)`, `c.AddObjectPanels`, `c.AddWorldPress(press)` | Let custom mod objects participate in 3D world picking, right-click menus (`UiMenuTargetKind.ModObject`), and left-click panels (`UiObjectPanel`), or intercept right-click and drag on terrain before the game's move order. |
| Right-click menu | `registration.AddCharacterMenuVerbs(ctx => rows)`; `registration.AddMenuVerbs(ctx => rows)`; `registration.AddMenuRowOverrides(row => override)` | Append custom actions to a character's context menu or any target's menu (`Container`, `Door`, `Building`, `Furniture`, `GroundItem`, `WorldPoint`, `ModObject`), with `Unavailable` and `Colour`, or rename, recolour, and hide existing menu rows. Called every frame while hovering a target, so keep it fast. |
| World map input | `registration.AddMapInput(input => taken)` | Intercept mouse clicks and key presses on the world map in either UI style, with helpers to convert between map, world, and screen coordinates. Return `true` to consume the input. Drawing on the map with screen controls works in the Faithful UI style only. |
| Interface keys | `registration.AddKeyInput(input => taken)` | Intercept raw key presses before the interface uses them (Esc, window hotkeys, map input, bindings, or capturing a key for `Rebind`). Return `true` to consume the key. |
| Job offers | `c.AddJobOffer(new ModJobOffer(type, buildings, caption, takers) { Owners })` | Adds a right-click menu option on matching buildings (player-owned by default, or `ModJobOwners.Any`) that assigns your custom job to the selected characters. |
| Placement rules | `c.AddPlacementRule(rule)` | Override build mode's placement checks: allow something normally blocked (`Waive`) or add a new restriction (`Refuse`), including on carrier open floors (`PlacementAsk.Carrier`). Evaluated on every preview ghost; keep it fast and read-only. |
| Character panel | `registration.AddCharacterPanelLines(ctx => lines)`, `AddJobPanelButtons(ctx => buttons, layout)`, `AddCharacterStatus` / `AddCharacterStatusValue` | Add scrollable stat lines (label, value, bar, button, `Divider`, `TextScale`; capped at 4 lines total across all extensions) to the HUD character panel, add custom buttons beside the jobs list (`Skin`, `Silent`, `Style`), and show a custom status in the bounty/status box or a value beside a vanilla status like "Slave". |
| Item tooltips | `registration.AddItemTooltipLines(ctx => lines)` | Add custom lines to item tooltips (optionally placed `After` a specific vanilla row). Check `ctx.First` to detect when a newly created item is first inspected and `ctx.TagOf(modId)` for per-mod tags. |
| Line styling | `Style = new UiLineStyle(Label, Value, Icon)` | Customize text colours and icons on tooltip, character panel, job button, and town panel lines. |
| Dialogue replies | `registration.AddDialogueReplies(ctx => replies)` | Append custom player response options to the conversation window (`ConversationView.PlayerStarted` tells whether the player initiated the talk). |
| Map markers and filter | `registration.AddMapMarkers(ctx => markers)`; `registration.AddMapMarkerFilter(ask => tint?)` | Place custom markers on the world map using built-in icons or your own PNG/DDS files (up to 64 files), or recolour and hide the game's built-in map markers (towns, camps, outposts, squads, characters, camera). |
| Squad AI tab | `registration.AddSquadAiOptions(ctx => options)` | Add custom checkboxes to the Squad Overview's AI tab. Your system is responsible for saving their state. |
| Building panel | `registration.AddBuildingActions(ctx => buttons)`; `registration.AddBuildingRows(ctx => bars)` | Add scrollable action buttons and up to 6 progress bars under Condition on the selected building panel. Always verify the building still exists when your queued command executes. |
| Town panel | `registration.AddTownPanelLines(ctx => lines)` | Add label/value rows or command buttons to the HUD town panel (`Town.Number` is positive for player outposts and negative for NPC towns where the player owns a house). Only four mod lines show total across all mods, so keep to one. |
| Key actions | `c.AddKeyAction(name, label, ctx => ..., defaults)` | Register a rebindable hotkey on the Controls page (saved in `meitou.user.json`). Supports `After` placement, reading `Keys`, runtime `Rebind(keys)`, held modifiers, and chords via `Binding.Of(Key.P).With(KeyModifiers.Ctrl)`. Players can also bind chords to the game's own key rows on the Controls page. |
| Stats panel content | `AddStatsContent((character, controls) => ...)` | Add to or change the controls of the Faithful interface's stats screen for the selected character, after the game's own columns. Not called by the Meitou HUD's stats window. Display only. |
| Settings and presets | `c.AddSettings(object)`; `presets/*.json` | Expose `[Setting]` properties on Settings > Mods (including `Action` buttons, `Header = true` fold rows, `Tab = GraphicsTab.*` / `[SettingsTab]` placement on Graphics tabs, `Look = true` look-preset integration, and named presets via `SavePreset` / `ApplyPreset` / `DeletePreset`). Any mod can also ship look presets in `presets/*.json`. KenshiLua mods have `settings.get`/`set`/`register`, `camera.worldToScreen`, and `input.isKeyDown`. |
| Debug and console commands | `c.AddDebugCommand(label, ctx => status, hasField)`; `c.AddConsoleCommand(name, usage, help, run)` | Add entries to the F10 debug menu or register custom developer console commands (API 4). |
| Item picker categories (API 8) | `c.AddItemPickerCategory(record, category, subCategory)` | Group your item records under your own categories in the F10 debug menu's item picker. Nothing else reads it. |
| Sounds and audio | `world.PostSound`, `world.PostInterfaceSound` (also on `ModContext`, with `out SoundHandle`); `context.Streams.Play`; `c.SetAudioModulation` / `ClearAudioModulation` | Play one-shot or looping bank events and loose 16-bit PCM `.wav` files (with `SoundHandle.Stop(fadeSeconds)` to stop/fade), attach sounds to an `EffectAnchor`, stream procedural mono audio (`ISampleStream`, API 4), or apply lock-free pitch/low-pass/volume modulation across world, ambience, music, and UI audio. |

## Visual effects and shaders

Visual-effect methods live on `ModContext` and must be called on the host thread (for example from a hit feed, UI action, key action, or frame callback), never from a simulation tick system. They are display-only, are not saved or hashed, and clear automatically when a new world loads. Invalid requests return `false` and log a warning once.

| Hook | API | Notes |
| --- | --- | --- |
| Anchors | `EffectAnchor.At(point)`, `Tracked(name, at)`, `Bone(character, bone)`, `Weapon(character, offset, turn)`, `Building(id)`, `Projectile(id)` (plus `.OnBlade(n)`, `.Scaled`, `.Sized`, `.Pulsing`, `.Lit()`); `c.DrawnAt(anchor)` | Defines where an effect, trail, or sound attaches. `.OnBlade(n)` targets a second held blade; `.Tracked` follows a moving point by name; `.Lit()` lights dust/spray particles by the scene; `DrawnAt` reports where an anchor is drawn now. |
| Particle bursts and ground dust | `PlayEffect(effect, anchor, seconds, tint)`; `KeepEffect(...)` / `StopEffect(effect, anchor)`; `HasEffect(effect)`; `GroundEffect(point)` | Plays an FCS `EFFECT` record, a Particle Universe system, or the ground's own dust/spray effect at a point (`GroundEffect`). `KeepEffect` maintains one persistent effect per mod and anchor. Works on both Vulkan and Metal. |
| Trails | `KeepTrail(anchor, TrailStyle, seconds)` / `StopTrail(anchor)` | Draws a ribbon trail behind an anchor, or a flat blade slash ribbon when `Span` is set (pair with `CharacterSnapshot.Attacking` for swing-only trails). Works on both Vulkan and Metal. |
| Glow and tint | `Glow(GlowTarget, colour, seconds, strength)`; `Tint(GlowTarget, colour, seconds, amount, throughWalls)`; `StopGlow(target)` | Highlights or tints a character, drawn weapon, or worn gear slot in the world (never in squad portraits). Setting `throughWalls: true` on `Tint` reveals the character through obstacles. |
| Moving meshes (API 4) | `context.Meshes.Draw(key, meshes, tint)`; `DrawBuilding(key, record, transform, turret)`; `DrawTurret(key, record, transform, angles)` (API 10) | Renders moving 3D meshes or whole `BUILDING` records (including aimed turrets) each frame from `AddFrame`, with motion vectors. `DrawTurret` draws a turret record your mod aims itself, with each part's turn in radians. |
| Terrain decals | `AddTerrainDecal(type, position, direction, size, abgrColour, lifeSeconds)` | Lays a decal on the ground the way blood marks are laid, using one of the blood textures of that `TerrainDecalType`, fading over game time. Saved with the blood marks; dropped when the Blood setting is off. Any thread; at most 64 queued between frames. |
| Tracers | `AddTracer(head, tail, width, colour)` | Draws one streak for the next frame, the way bolt tracers are drawn. Call it every frame you want the streak. Any thread; at most 256 queued between frames. |
| Full-resolution effects | `.AtFullResolution()` on any `EffectAnchor` | Keeps an effect's particles out of the low-resolution particle pass, so a large burst stays sharp at the cost of fill rate. |
| Pose modifiers | `AddPoseModifier(IPoseModifier)` | Change how characters are drawn posed (cloth, hair, an active ragdoll), never the simulation. `ResolveBonePose` can swap the pose before skinning, `ModifyPalette` can adjust bone matrices after it, and `NeedsRepose` keeps a character posing every frame. Modifiers run by `Priority`. **Runs on the pose workers in parallel:** must be thread-safe. |
| Camera modifiers | `AddCameraModifier(ICameraModifier)` | Move the drawn camera once a frame after the game has placed it (not on the title screen or in photo mode). Set target, yaw, pitch, distance, roll, field of view, focus and aperture; `context.Exclusive` takes the camera for that frame (a kill-cam), while higher priorities stack on top (a shake). `OnPhotoModeChanged` reports photo mode opening and closing. |
| Building event feed | `AddBuildingEventFeed(view)` | Once a frame, reports buildings in the snapshot's building list (`WorldSnapshot.Buildings`) `Placed`, `Destroyed`, `Repaired`, `Completed` or `Removed` since the last frame, read from the published snapshot. Nests and the level's town buildings are not included. Copy what you keep; the list is reused. |
| Projectile feed | `AddProjectileFeed(events => ...)` | Fires once per frame with bolts `Fired`, `Landed`, and `Gone` between rendered snapshots. |
| Post-processing passes | `c.AddPostPass(new PostPass(name, fragment) { Stage, Order, Prepare })` | Injects a full-screen GLSL shader at `PostStage.Scene` (linear HDR, before bloom/tonemap) or `PostStage.Picture` (post-tonemap, before UI), with `uImage`, `uDepth`, `uNormal` (Vulkan), and per-frame uniforms set in `Prepare`. |
| Graphics overrides | `context.Graphics.Override(setting, value)`, `Release`, `ReleaseAll`, `Get` | Temporarily overrides look and post-chain settings (exposure, vignette, grain, bloom, letterbox, adaptive exposure, etc.) while the world is drawn, without changing `meitou.user.json` or the player's menu values. |
| Lighting hooks | `"lighting": { "file", "params", "textures" }` in `meitou.json`; `context.Lighting` | Injects GLSL (`hookAlbedo`, `hookLight`, `hookLit`) directly into `kenshiLight` across all lit surfaces, with live `PARAM_` values (`Enabled`, `Set`, `Get` from any thread) and up to 4 shared `TEXTURE_` samplers across mods. |
| Character surface hooks | `"characterSurface": { "file" }` in `meitou.json`; `context.CharacterSurface.Mark(ask => bool, overlay)` | Injects GLSL (`hookSurface`) on marked character parts before lighting, with optional `overlay: true` for blended see-through meshes (bruises, scars, blood runs) drawn in the see-through pass. A hook can also read `meitouCharacterValue`, four numbers per character set with `CharacterSurface.SetValue(character, slot, value)` (for example, dirt up to a water line); not saved. |

## Data you define

| Hook | API |
| --- | --- |
| Record types | Reserve with `c.AddRecordType(5000, "MY_THING")`, then read with `c.Records(5000)`. (Code `1000` is reserved by built-in `BFrizz_Extra_Extensions`.) |
| Weather kinds | Set `affect type` (1000+) on a `WEATHER` or `EFFECT` record, pair with `ARMOUR` `weather protection<N>` and `RACE` `weather immunity<N>`, and handle its gameplay effect in your system. |
| Weapon skills and classes | Set `WEAPON` `meitou skill`, and `WEAPON` / `COMBAT_TECHNIQUE` `meitou class`. |
| Ammunition | Set `CROSSBOW` `meitou ammo`, and `ITEM` `meitou damage mult`, `meitou bleed mult`, `meitou range mult`, `meitou speed mult`, and `meitou live ammo`. |
| Look presets and script replacements | Any mod can ship look presets under `presets/*.json`. A code mod port can declare `"replacesScripts"` in `meitou.json` to replace an original mod's KenshiLua scripts. |

All `meitou ...` fields are specific to MeitouClient and safely ignored by the original game. See [`docs/modding.md`](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#registration-surface) for instructions on adding them in FCS.

If you are building a total conversion mod, edit engine-referenced records in place rather than deleting or renaming them. [Fixed record ids](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#fixed-record-ids) lists every record Meitou looks up by ID or name and explains what happens if it is missing.
