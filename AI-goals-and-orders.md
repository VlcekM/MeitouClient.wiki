How a code mod makes characters do things: a goal the AI weighs, a job in a job list, an order given to a character. Start with
[Writing code mods](Writing-code-mods) for the project and manifest; the other hooks are in [Code mod hooks](Code-mod-hooks). The full contract
is in [`docs/modding.md` "Registration surface"](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#registration-surface),
under "Chooser goals and jobs", "Mod jobs" and "Ordering characters".

This surface is code-mod API 3: a mod using it sets `"apiVersion": 3` in `meitou.json`. Mods built on the hooks it replaced: see
[Moving from API 1 or 2](#moving-from-api-1-or-2).

## How characters choose

Every character, the player's and NPCs alike, chooses what to do the way Kenshi does: its orders first, then its jobs and goals by priority tier
and score, then a default task. A mod plugs in at three points:

| You want | Use | Who decides when it runs |
| --- | --- | --- |
| Characters to want something, weighed against what else they want | **A goal** of your own type, listed in their AI data | The chooser, by your goal's desire |
| A job your code puts in a character's job list | **A job** of your own type | The chooser's job passes, in list order |
| A character to do something now | **An order**, as the player gives one | You |

The types used below come from `Meitou.Simulation.Ai` (`IChooserOwner`, `ChooserRegistry`, `IModGoal`, `ModGoalAsk`, `ModGoalStart`,
`ModGoalEnd`, `ModGoals`, `IJobSource`, `DecisionCheck`, `TaskStart`, `TaskRequest`, `TaskSource`), `Meitou.Data.Gameplay.Ai` (`TaskType`),
`Meitou.Simulation.Movement` (`SpeedMode`, `CharacterTask`) and `Meitou.Simulation.Player` (`OrderCheck`, `OrderVerdict`).

## A goal

### 1. Claim the type

```csharp
public const TaskType Gather = (TaskType)1000;

public void Initialize(ModContext c) => c.AddGoalType(Gather, "Gathering");
```

`AddGoalType(TaskType type, string name)` claims a task type number from 1000 up. One mod owns a number, whether it claims it as a goal type or a
job type; a mod may claim one number as both. `name` names the goal in log lines and notices.

### 2. Put it where characters weigh it

This part is data, in your `.mod` (or edited in from code in the [data phase](Code-mod-hooks#data-phase)): an AI_TASK record whose `enum` is
your number, with a `classification` (its tier: TP_URGENT, TP_NON_URGENT or TP_FLUFF) and a `targeting`, listed where characters read goals:

- an NPC: the role lists of the AI_PACKAGE its squad runs (`Leader AI Goals`, `Squad AI Goals`, `Squad2 AI Goals`), the `Slave AI Goals` of the
  squad it obeys, its race's `AI Goals`, and its faction's `AI Goals` while its squad runs no AI contract;
- a player character: its faction's `AI Goals` (an animal also its race's), and the package roles of its squad when the squad is autonomous
  (`SetSquadAutonomy`, see [Code mod hooks](Code-mod-hooks#squads-towns-and-the-world)).

The entry's hours and weight count as for any goal in that list. The HUD's Goal line shows the AI_TASK record's name while your goal holds a
character. Without your code mod the goal still loads and is never chosen.

### 3. Register it

A system of yours implements `IChooserOwner`:

```csharp
public sealed class GatherSystem : ITickSystem, IChooserOwner
{
    public void Register(ChooserRegistry chooser) => chooser.Goal(GatherMod.Gather, new GatherGoal());
}
```

`Register(ChooserRegistry chooser)` is called once for every world, as it is made. `chooser.Goal(TaskType type, IModGoal goal)` registers the goal
for a type your mod claimed. A type you did not claim, another mod's, one registered twice, or a call outside `Register` throws; a throw drops
everything that system registered and stops the system, with a notice.

### 4. Implement `IModGoal`

```csharp
public interface IModGoal
{
    float Desire(in ModGoalAsk ask);
    bool Start(World world, in ModGoalStart ask);
    void End(World world, int slot, CharacterId id, TaskType type, ModGoalEnd why);
}
```

#### `Desire`

How much the character wants the goal now. 0 or below: not wanted. It is the whole desire: the chooser weighs it by the list entry's tier, hours and
weight, with a bonus (x1.25) while the goal already holds the character.

`Desire` is **called on several threads at once**, for many characters. It must be a pure read, quick and deterministic. Answer from the ask and
from your own state that only your serial steps change; never change anything here. Work a costly answer out in your serial step and keep it in your
hashed state (`IStateHashed`).

`ModGoalAsk` is a read-only `ref struct`: it lives for the one call and cannot be kept or captured. It offers:

| Member | What it is |
| --- | --- |
| `Slot`, `Id`, `Type`, `Targeting` | The asker's slot and id, the goal type, the AI_TASK record's `targeting`. |
| `Self` | The asker's own state in the tick being computed (`ref readonly CharacterHot`: position, task, alive). |
| `Faction`, `Role`, `PlayerSide`, `IsAnimal` | Its faction, the role list it takes in its squad, whether it is of the player's faction, whether it is an animal. |
| `Carrying`, `InCombat`, `Orders`, `RunningRow` | What it carries (`CharacterId.None`: nothing), whether it fights, its standing orders, the row of its task. |
| `Running` | Whether this goal holds the asker now. |
| `TryPrevious(who, out state)`, `FactionOf(who)` | Another character's state as of the last finished tick (false when it was not in the world); its faction (-1: not in the world). |
| `SquadId`, `Leader`, `MemberCount`, `Member(k)`, `Town`, `Package` | Its squad: id, leader, members, the placed town its package runs in (-1: none), the AI_PACKAGE string id it runs (null: none). |
| `Relation(a, b)`, `IsHostile(a, b)` | Faction relations (-100 to 100) and hostility. |
| `Tick`, `Hour`, `GameHours`, `Seed` | The tick, the game hour (0 to 23), game hours since the world began, the world seed for `Rng.Hash`. |
| `Record(stringId)` | A merged game data record (null: none). Read it only. |

#### `Start`

The goal won. `Start` is **called one character at a time, in a fixed order**, in the tick the goal wins or the next, while the chooser still holds
the character for it. Until then the character stands idle. `ModGoalStart` gives `Slot`, `Id`, `Squad`, `Type` and `Targeting`.

`Start` finds its own target and starts the act-out with a task row of your own (from 1000 up, a number your mod claimed; the goal's own number
will do) and `TaskSource.Goal`: `TaskStart.Walk(world, slot, point, SpeedMode.Walk, row, TaskSource.Goal)`, or `ProductionSystem.SitOn` to seat it.
Then it returns true: the goal holds the character, the chooser keeps weighing it with the bonus, and the AI runs the character while its task is
the act-out. A [task handler](Code-mod-hooks#shared-plumbing) for your row, if you register one, gets the act-out's `Start` and `End`.

Return false when there is nothing to do: nothing starts, and the type weighs 0 for that character for four think periods.

#### `End`

The goal stopped holding the character. Called one character at a time, in a fixed order, in the tick the end is seen or the next. Drop what the
act-out holds and leave the task alone. `End` comes once for each `Start` that returned true, with one of these reasons:

| `ModGoalEnd` | When you see it |
| --- | --- |
| `Displaced` | Another goal won the chooser, or a job for a player character. The game stops a task that is still the act-out's (a walk stands still). A fight the chooser picks (Self preservation, a combat goal) ends your goal this way. |
| `Order` | An order's task starts on the character, or it changes faction (a recruit). |
| `Replanned` | A knock-out, death or pick-up, an order on its body, a new mind, or the goal's hours are over. |
| `Taken` | It flees, fights or is caged, or a task another system started replaced the act-out. A fight another system starts first ends your goal this way. |
| `Gone` | It left the world. |

`End` is not called after `ModGoals.Done`, nor for a goal that was dropped after a fault, nor at a load.

#### `ModGoals.Holds` and `ModGoals.Done`

From your serial steps (`Inputs`, `SlowWorld`, `IWorldReady`, a task handler), never from `Desire` or a parallel phase, where both throw:

- `ModGoals.Holds(World world, int slot, TaskType type)`: whether your goal holds the character and its act-out may go on. Check it before you
  move an act-out on; it turns false once the goal ends or is dropped.
- `ModGoals.Done(World world, int slot, TaskType type)`: the act-out is over by your rule. The goal lets the character go, a task still the
  act-out's stops, and the character chooses again at its next think. No `End` comes. Nothing happens when the goal does not hold the character.

#### Filtering any goal's desire

`chooser.DesireFilter(IGoalDesireFilter filter)`, also in `Register`, filters the desires the chooser weighs for every character and every
task type, the game's own and other mods': keep a faction out of beds, or pass over a job. `Desire(World world, in
GoalDesireAsk ask)` gets the tick, the character, the type, the `GoalDesireKind` and the desire, and returns the desire to use:

| `GoalDesireKind` | What is asked |
| --- | --- |
| `Goal` | A list goal as the goal scorer weighs it, before the list's weight, crowding and continuity. A bed goal that found no bed is not asked. |
| `PlanStep` | A row on the way of a plan (getting out of bed once healed); 0 or below is a dead end. |
| `Order` | The order queue's front (0 or below drops it) and the second list. |
| `Job` | A job of the list that could run, asked as 1 (`ask.Job` is its place in the list); 0 or below passes over it. |

Filters run in registration order, each seeing the desire the earlier ones left, **on any thread**: quick, thread-safe, a pure read. A throw or
an answer that is not finite keeps the desire; the filter is still asked for the rest of that tick, not from the next, and the fault enters the
state hash. Raising a desire from 0 can pick a goal that then finds nothing to act on.

#### Saves

Nothing a goal holds is saved. After a load no goal holds anyone and no `End` comes for the goals held at the save; the chooser starts your goal
again when it wins. If you saved your act-outs in `IModSaveData`, find them by `ModGoals.Holds` being false and clear them.

## A job

```csharp
c.AddJobType(Sweep, "Sweeping");                 // in Initialize
chooser.Jobs(GatherMod.Sweep, new SweepJobs());  // in IChooserOwner.Register
```

`AddJobType(TaskType type, string name)` claims a number from 1000 up, under the same one-owner rule as goal types. The jobs panel names the job
`name`. `chooser.Jobs(TaskType type, IJobSource jobs)` registers the contributor of that job type.

Put such jobs in a character's job list from a serial step: `cold.Jobs.Add(new PermaJob(type, siteId))` (`Meitou.Simulation.Production`; the
list is first-is-highest). Jobs run for any character with a job list, the player's or an NPC, and only while its jobs switch is on. A save keeps a
mod job in its place in the list; a load puts it back while a mod registers the type, and drops it otherwise. Taking a job off the list does not
stop a task you already started from it, so check that the job is still listed.

The chooser's job passes walk the list in order and ask your contributor about each job of your type (`k` is its place in the list):

| `IJobSource` member | Called | What to do |
| --- | --- | --- |
| `DecisionCheck CanRun(World world, int slot, int k)` | One character at a time, in a fixed order; at most once per character per tick before the choice, and again right before `Start`. | A read of the world: `DecisionCheck.Run` (it can run), `DecisionCheck.Runs` (the character's task is this job's already), or `DecisionCheck.No(why)` (`why` null: nothing to show). |
| `void Start(World world, int slot, int k)` | After `CanRun` said it can, in the tick the job wins or the next. | Start the task with a row of yours, through `TaskStart` (the example below). |
| `bool Urgent(World world, int slot, int k)` | As `CanRun`. Default: false. | True: weighed before the urgent tier's goals. |
| `void Stop(World world, int slot, int k)` | The task is this job's, it can no longer run, and no other job of the list can. Default: nothing. | End the task, if it does not end by itself. |

A contributor that throws is dropped for that world: logged with your mod id, a notice to the player, and the fault enters the state hash.

### Letting the player give the job

`c.AddJobOffer(new ModJobOffer(type, buildings, caption, takers))` in `Initialize` (after `AddJobType`, one offer per type) adds `caption` at
the end of the right-click menu of a finished building of the player's faction whose BUILDING record is in `buildings`. It shows while the
selection holds a character `takers` allows (`ModJobTakers.People`, `Animals` or both). Choosing it gives each such selected character the job
at that building; a character that already has a job of the type has it moved to the new building, in its place in the list.

### Workplace slots

Your own workers hold no operator slot at a town or outpost workplace. Before a mod job hires, check `AiSystem.WorkSlots(building)` (`building`
a town building's `TownBuilding.Key` or an outpost machine's site id): it answers `WorkplaceSlots(Held, Max)` with `Free`, as of the last
package pass, or null for a building that is no workplace the AI looked at. Read only, from serial steps.

## An order

```csharp
OrderCheck check = world.GiveOrder(npc, TaskType.MoveCusOrdered, point: new Vector3(100, 0, 100));
```

```csharp
public OrderCheck GiveOrder(CharacterId actor, TaskType row, CharacterId? target = null, string? site = null, Vector3 point = default,
    bool queued = false)
```

`GiveOrder` gives a player character or an NPC an order through the same queue the player's orders use, with the parts the right-click menu's
verbs give. It is the same path as a player's command.

| Parameter | Meaning |
| --- | --- |
| `actor` | The character, the player's or an NPC. |
| `row` | The order's row, one the game owns as an order (move, attack, pick up and the other verbs). A mod's own row is not one. `TaskType.MoveCusOrdered` to `point` is the player's move command for that one character. |
| `target` | The character or body the verb names (null: none). |
| `site` | The building or fixture id the verb names (null: none). |
| `point` | The point the verb names. |
| `queued` | Add after the queued orders, as Shift does. False replaces the queue. |

It returns an `OrderCheck` (`Verdict`, `Why`, `CanRun`). When the order is the only one queued and the character takes orders now, that is the
check of its start: `OrderVerdict.Run`, `Blocked` with the text the player's order would show in `Why`, or `Gone` (it left the queue). Otherwise
`Run`: it waits queued. `Gone` too, with nothing queued, for an actor not in the world or a row the game does not own as an order.

An NPC starts its order only while its AI runs it (it has a squad and is not carried, out cold or dead); until then the order waits queued. The
order's start ends a goal holding the character (`ModGoalEnd.Order`), and the AI takes the character back once its queue is empty.

Call `GiveOrder` from your serial steps only (`Inputs`, `SlowWorld`, `IWorldReady`); it throws in a parallel phase.

## A worked example

A goal that walks characters to a spot and lets them go there, a job type with a contributor, and an order. The data mod has an AI_TASK
`Gathering` with `enum` 1000, listed in an AI_PACKAGE role list.

```csharp
using System.Numerics;
using Meitou.Data.Gameplay.Ai;
using Meitou.Modding;
using Meitou.Simulation;
using Meitou.Simulation.Ai;
using Meitou.Simulation.Movement;
using Meitou.Simulation.Player;

namespace Gathering;

public sealed class GatherMod : IMod
{
    public const TaskType Gather = (TaskType)1000;
    public const TaskType Sweep = (TaskType)1001;

    public void Initialize(ModContext c)
    {
        c.AddGoalType(Gather, "Gathering");
        c.AddJobType(Sweep, "Sweeping");
        c.AddSystem("gather", _ => new GatherSystem(), SystemAnchor.End);
    }
}

public sealed class GatherSystem : ITickSystem, IChooserOwner
{
    public void Register(ChooserRegistry chooser)
    {
        chooser.Goal(GatherMod.Gather, new GatherGoal());
        chooser.Jobs(GatherMod.Sweep, new SweepJobs());
    }

    // Serial: the act-out is over once the character stands at the spot.
    public void SlowWorld(World world)
    {
        var table = world.Characters;
        for (int s = 0; s < table.HighWater; s++)
        {
            if (!table.Next[s].Alive || !ModGoals.Holds(world, s, GatherMod.Gather)) continue;
            if (GatherGoal.AtSpot(table.Next[s].Position)) ModGoals.Done(world, s, GatherMod.Gather);
        }
    }

    // From a serial step: the same move order the player gives.
    public static OrderCheck SendTo(World world, CharacterId who, Vector3 point) =>
        world.GiveOrder(who, TaskType.MoveCusOrdered, point: point);
}

public sealed class GatherGoal : IModGoal
{
    public static readonly Vector2 Spot = new(100, 100);

    public static bool AtSpot(Vector3 p) => Vector2.Distance(new Vector2(p.X, p.Z), Spot) < 50;

    // Many threads at once: read the ask only.
    public float Desire(in ModGoalAsk ask)
    {
        if (ask.InCombat || ask.Carrying != CharacterId.None) return 0;
        if (ask.Running) return 1;

        return AtSpot(ask.Self.Position) ? 0 : 0.6f;
    }

    public bool Start(World world, in ModGoalStart ask) =>
        TaskStart.Walk(world, ask.Slot, Spot, SpeedMode.Walk, GatherMod.Gather, TaskSource.Goal) == StartResult.Started;

    public void End(World world, int slot, CharacterId id, TaskType type, ModGoalEnd why) { }
}

public sealed class SweepJobs : IJobSource
{
    public DecisionCheck CanRun(World world, int slot, int k)
    {
        ref var self = ref world.Characters.Next[slot];
        if (GatherGoal.AtSpot(self.Position)) return DecisionCheck.No(null);

        // Its task is still this job's walk.
        var run = world.Characters.Cold(slot)?.Running;
        if (run is { Source: TaskSource.Job, Row: GatherMod.Sweep } && run.Job == k && run.Runs((CharacterTask)self.Task)) return DecisionCheck.Runs;

        return DecisionCheck.Run;
    }

    // A walk started as job k of the list.
    public void Start(World world, int slot, int k)
    {
        var walk = new TaskRequest(CharacterTask.GoTo, GatherMod.Sweep, TaskSource.Job)
        {
            Goal = GatherGoal.Spot,
            Mode = SpeedMode.Walk,
            Job = k,
        };
        TaskStart.Start(world, slot, walk);
    }
}
```

`meitou.json` names `"apiVersion": 3`.

## Faults

- A `Desire` that throws or answers a number that is not finite (NaN, infinity) at one tick is still asked by that tick's other threads, then not
  again, and no start of it is asked from that tick on. A `Start` or `End` that throws stops the goal at once.
- The first fault is logged with your mod id and the goal type, the player gets a notice, and the fault enters the state hash.
- A faulted goal, and every goal of a system the world stopped, is dropped: your mod is called no more, the characters it holds are let go with no
  `End` and no task handler (a walk on the act-out stands still), and they choose again.
- A job contributor that throws is dropped the same way (see [A job](#a-job)).

Check determinism with [`meitou-tools mod-check`](Writing-code-mods#checking-your-mod) on a busy save (64 characters or more): it runs the save with
your mod on one thread and on several and compares the state hash every tick. It sees only hashed state, so hash what your `Desire` reads
(`IStateHashed`). Details: [Determinism check](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#determinism-check).

## Platoons off screen

`PopulationSystem.HoldPlatoon(World world, int platoon, bool held)` and `PopulationSystem.SendPlatoon(World world, int platoon, Vector2? point)` /
`SendPlatoon(World world, int platoon, CharacterId follow)` act only on a platoon's off-screen stand-in:

- held, the platoon gets no trips and its stand-in stays where it is until `SendPlatoon` sends it toward a point or a living character (by the
  roads, stopping near the point; null stops it);
- `HoldPlatoon` returns false for an unknown platoon, a town's own, a campaign's or one a mod holds in its name; `SendPlatoon` false for a
  platoon not held, one a mod holds in its name, a point that is not finite or a character not alive;
- this unnamed hold is not saved: find your platoon again by its tag (`Platoon.ModTags[c.Id]`, `world.Platoons.FindByTag(c.Id, tag)`) and hold
  it again after a load (for example in `IWorldReady`).

**A hold in your mod's name** is saved: `HoldPlatoon(world, platoon, c.Id, held)` and `SendPlatoon(world, platoon, c.Id, point or character)`.
Only your mod sends or releases it, and another mod can't take it. The hold and its goal are saved whenever the platoon is (a mod's spawn, a
campaign's, a squad once made; a town's roaming stand-in that was never made is not saved, and the town makes a new one). A character you sent
it after is followed again after a load if it had a lasting id (`world.LastingIds`). A load without your mod running releases the hold.

**Hearing what happens:** a system implementing `IPlatoonObserver` gets `PlatoonChanged(World, in PlatoonNotice)` once a tick for platoons
`Added`, `Removed` (with why: despawned, lost a fight, no members, by a mod), `Loaded`, `Unloaded`, and `Arrived` when a held stand-in reaches
where your mod sent it. It may call the population's serial API from there (spawn, hold, send, despawn).

**Other platoon hooks:** `population.DespawnPlatoon(world, platoon)` removes a platoon for good (not a town's own or the player's).
`SpawnPlatoon(..., maxMembers)` caps a spawn's size. `IRemovalVeto` keeps a platoon the engine would despawn. `IOffscreenFightRule` decides
fights between stand-ins. `PopulationSystem.Data.Roads` is the road graph stand-ins travel by. See
[Code mod hooks](Code-mod-hooks#squads-towns-and-the-world).

Once the platoon loads, its members run their package as any platoon's. In the world you steer a squad with orders (`World.GiveOrder`; a member
whose package follows its leader follows an ordered leader), with a goal of yours in its package, or by changing its package (`ChangeAi`,
`StartContract`, or `SetSquadPackages` for several packages by slot). A squad of the player's faction can also follow squad AI options of its
own (`SetSquadOptions`: sit when idle, sleep when injured, share food and the rest) in place of the player's.

## Moving from API 1 or 2

The code-mod API is now 3. Mods built for API 1 or 2 still load unchanged. One that uses a hook API 3 removed does not crash the game: where the
runtime first binds the removed member (at load, in a system factory, or at the first call), that part of the mod is refused or stopped, the rest
of the game goes on, and the player sees one notice for the session:

```
Mod <mod> was built for another version of the game and needs an update; it is stopped and the rest of the game goes on.
```

What replaces each removed hook:

| Old hook | Now |
| --- | --- |
| `IDecisionOwner` with `DecisionSystem.Register(source)`, an `IDecisionSource` | A goal (`ChooserRegistry.Goal`) or an order (`World.GiveOrder`). `IDecisionSource`, `DecisionStep`, `DecisionSystem.Sources` and `JobSourceOf` are internal. |
| `DecisionSystem.RegisterJob(type, source)` | `ChooserRegistry.Jobs(type, source)` with your own `IJobSource`. |
| `INpcGoalOwner.RegisterGoals(NpcGoals)` with `Register(type, goal)` | `IChooserOwner.Register` with `ChooserRegistry.Goal(type, goal)`. |
| `INpcGoal.Desire(world, in NpcGoalAsk)` | `IModGoal.Desire(in ModGoalAsk)`, still on several threads at once, reading through the ask. |
| `INpcGoal.Start` setting `Engaged`, walking and returning true | `IModGoal.Start` walking and returning true; the goal holds the character. |
| Ending by stopping the task, clearing `Engaged` and setting `Replan` | `ModGoals.Done(world, slot, type)`. |
| Releasing characters for a fight | Nothing to do: `End(Displaced)` or `End(Taken)` is called. |
| `CharacterCold.Engaged` to keep the AI off a character while you walk it | An order (`world.GiveOrder(id, TaskType.MoveCusOrdered, point: p)`) or a goal whose `Start` walks it; the order or the goal holds the character. |
| Taking a package's members for a goal of your type from a serial step (duties) | Your goal in the package's role list; the chooser decides when it wins. |
| `HoldPlatoon` to put a loaded platoon on your routine and walk its members | The hold keeps only its off-screen half (see [Platoons off screen](#platoons-off-screen)). |
| `AiMind.ModGoalAsk`, `ModGoalStarted`, `ModGoalRow`, `ModGoalTick`, `ModGoalBackoff`, `AiBehaviour.Mod` | `ModGoals.Holds(world, slot, type)`. |
| `AiMind.Engine`, `EngineGoals` (engine minds) | Gone with the engine minds; see `HoldPlatoon` above. |
| `PopulationSystem.PendingTalk`, `AnnouncementPatience`, `FirstAidSettings.AutoReach`, `Platoon.OrderCooldown`, `AiMind.CaptiveOffers`, `LockSystem.ReleaseTimeout` | Gone, with nothing in their place. |
| The host's `ModHost.TryTakeFactoryNotice` | `CodeModFaults.TryTakeNotice`. |

Player characters now weigh a mod's goal type too, in their own lists and their autonomous squad's package. A mod that uses the new surface sets
`"apiVersion": 3`; a game that runs only API 1 and 2 refuses it at load with a message.
