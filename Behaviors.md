# Behaviors

All behavior classes are in the package `justs_js.cel.client.api.behavior`. They mirror the vanilla behaviors of the same name but run against a `ClientLevel`.

## Built-in behaviors

### Movement and looking (usually in `CORE`)

| Behavior | Starts when | What it does |
|---|---|---|
| `new ClientSwim<>(chance)` | the entity is in water deeper than its jump threshold, or in lava | Jumps with probability `chance` each tick, keeping the entity afloat. Stops when it is out of the fluid. |
| `new ClientLookAtTargetSink(min, max)` | `LOOK_TARGET` is set | Turns the head toward `LOOK_TARGET` while the target is visible, for at most `min`..`max` ticks, then erases `LOOK_TARGET`. |
| `new ClientMoveToTargetSink()` or `(min, max)` | `WALK_TARGET` is set | Finds a path to `WALK_TARGET` and walks it at the target's speed until the target is reached. One attempt lasts at most `min`..`max` ticks (default 150..250). |

`ClientMoveToTargetSink` is what actually moves the entity. Every behavior that "goes somewhere" only sets `WALK_TARGET`, so keep a move-to-target sink in `CORE`.

### Deciding where to go and what to look at

| Behavior | Starts when | What it does |
|---|---|---|
| `ClientRandomStroll.stroll(speed)` | `WALK_TARGET` is absent | Sets `WALK_TARGET` to a random land position up to 10 blocks away (7 vertically). One-shot. |
| `ClientRandomStroll.stroll(speed, canStrollInWater)` | same; with `false`, not while in water | Same as above. |
| `ClientRandomStroll.stroll(speed, xz, y)` and `stroll(speed, xz, y, canStrollInWater)` | same | Same with a custom range. |
| `ClientRandomStroll.fly(speed)` | `WALK_TARGET` is absent | Random position in the air, for flying entities. |
| `ClientRandomStroll.swim(speed)` | `WALK_TARGET` is absent and the entity is in water | Random position in water. |
| `ClientSetEntityLookTarget.create(maxDistance)` | `LOOK_TARGET` is absent | Sets `LOOK_TARGET` to the closest visible living entity within `maxDistance`. Needs the `NEAREST_LIVING_ENTITIES` sensor. One-shot. |
| `ClientSetEntityLookTarget.create(entityType, maxDistance)` | same | Only entities of that type, e.g. `EntityTypes.PLAYER`. |
| `ClientSetEntityLookTarget.create(mobCategory, maxDistance)` | same | Only entities of that `MobCategory`. |
| `ClientSetEntityLookTarget.create(predicate, maxDistance)` | same | Only entities matching the predicate. |
| `new ClientRandomLookAround(interval, maxYaw, minPitch, maxPitch)` | `LOOK_TARGET` and `GAZE_COOLDOWN_TICKS` are absent | Looks in a random direction, then waits `interval` ticks (an `IntProvider`) before it can run again. |

### Reacting to other entities

| Behavior | Starts when | What it does |
|---|---|---|
| `new ClientAvoidTarget(walkSpeed, sprintSpeed, maxDistance)` | `AVOID_TARGET` is set and closer than `maxDistance`, and `WALK_TARGET` is absent | Runs to a position away from the target. Uses `sprintSpeed` while the target is closer than `min(7, maxDistance)`, otherwise `walkSpeed`. Runs until the path is finished. |
| `new ClientAvoidTarget(walkSpeed, sprintSpeed, maxDistance, sprintDistance)` | same | Same with your own sprint distance. |
| `new ClientFollowTargetSink(speed, maxDistance)` | `INTERACTION_TARGET` is set and farther than `maxDistance` | Walks to `INTERACTION_TARGET` (stopping 2 blocks away) and looks at it. |

The library never sets or clears `AVOID_TARGET` and `INTERACTION_TARGET`. Your code does:

```java
entity.getBrain().setMemory(MemoryModuleType.AVOID_TARGET, player);
// later
entity.getBrain().eraseMemory(MemoryModuleType.AVOID_TARGET);
```

### Idle behaviors

| Behavior | What it does |
|---|---|
| `new ClientDoNothing(min, max)` | Does nothing for `min`..`max` ticks. Useful as a weighted "pause" in `ClientRunOne`. |
| `new ClientJumpOnSpot()` | Jumps 1 to 8 times in place, 5 ticks apart, while `WALK_TARGET` is absent. Does not start under a block. |

### Combining behaviors

| Behavior | What it does |
|---|---|
| `new ClientRunOne<>(list)` | Each time it starts, shuffles its children by weight and runs the first one that can start. |
| `new ClientRunOne<>(entryCondition, list)` | Same, but only when the memory conditions hold. |
| `new ClientGateBehavior<>(entryCondition, exitErasedMemories, orderPolicy, runningPolicy, list)` | The general form. `OrderPolicy.ORDERED` or `SHUFFLED`; `RunningPolicy.RUN_ONE` (first child that starts) or `TRY_ALL` (every child that can start). Erases `exitErasedMemories` when it stops. |

Children are `Pair.of(behavior, weight)`:

```java
new ClientRunOne<>(ImmutableList.of(
        Pair.of(ClientRandomStroll.stroll(0.8F), 2),
        Pair.of(new SpinBehavior(), 1),
        Pair.of(new ClientDoNothing(30, 60), 1)
))
```

## Writing your own behavior

There are two base classes:

| Base class | Use it for |
|---|---|
| `ClientBehavior<E>` | Behaviors that run for a while: they start, tick, and stop. |
| `ClientOneShot<E>` | Behaviors that do one thing in a single tick, usually setting a memory. |

`E` is the entity type the behavior works with. Use `ClientEntity`, or a wider type such as `Mob` or `LivingEntity` if the behavior does not need anything specific.

### `ClientBehavior`: a behavior with a duration

```java
/** Spins in place for 1-2 seconds. */
public class SpinBehavior extends ClientBehavior<ClientEntity> {
    public SpinBehavior() {
        // start only while not walking anywhere; run for 20..40 ticks
        super(ImmutableMap.of(MemoryModuleType.WALK_TARGET, MemoryStatus.VALUE_ABSENT), 20, 40);
    }

    @Override
    protected boolean canStillUse(ClientLevel level, ClientEntity entity, long gameTime) {
        // the default returns false, which would stop the behavior after its first tick
        return !entity.getBrain().hasMemoryValue(MemoryModuleType.WALK_TARGET);
    }

    @Override
    protected void tick(ClientLevel level, ClientEntity entity, long gameTime) {
        float yaw = entity.getYRot() + 18.0F;
        entity.setYRot(yaw);
        entity.setYBodyRot(yaw);
        entity.setYHeadRot(yaw);
    }
}
```

The constructor takes:

- **entry condition**: a map of memories and the `MemoryStatus` each must have (`VALUE_PRESENT`, `VALUE_ABSENT` or `REGISTERED`). The behavior starts only when all of them hold, and these memories are registered in the brain;
- **duration**: `(map)` runs 60 ticks, `(map, duration)` a fixed time, `(map, min, max)` a random time in that range.

Lifecycle hooks, all optional:

| Method | Called | Default |
|---|---|---|
| `checkExtraStartConditions(level, entity)` | before starting, after the entry condition passed | `true` |
| `start(level, entity, gameTime)` | once, when it starts | nothing |
| `canStillUse(level, entity, gameTime)` | every tick while running | **`false`** |
| `tick(level, entity, gameTime)` | every tick while running and allowed to continue | nothing |
| `stop(level, entity, gameTime)` | once, when it stops | nothing |
| `timedOut(gameTime)` | every tick while running | `true` once the duration has passed |

> **Override `canStillUse`.** It returns `false` by default, so a behavior without it stops right after starting. That is fine for "do it once in `start`" behaviors, but not for anything that should run over time.

### `ClientOneShot`: a single action

```java
public final class GoToNearestItem {
    private GoToNearestItem() {
    }

    public static ClientOneShot<ClientEntity> create(float speed) {
        return new ClientOneShot<>() {
            @Override
            public Set<MemoryModuleType<?>> getRequiredMemories() {
                // memories listed here are registered in the brain
                return Set.of(MemoryModuleType.NEAREST_VISIBLE_WANTED_ITEM, MemoryModuleType.WALK_TARGET);
            }

            @Override
            public boolean trigger(ClientLevel level, ClientEntity entity, long gameTime) {
                Brain<?> brain = entity.getBrain();
                Optional<ItemEntity> item = brain.getMemory(MemoryModuleType.NEAREST_VISIBLE_WANTED_ITEM);
                if (item.isEmpty() || brain.hasMemoryValue(MemoryModuleType.WALK_TARGET)) {
                    return false;
                }
                brain.setMemory(MemoryModuleType.WALK_TARGET, new WalkTarget(new EntityTracker(item.get(), false), speed, 0));
                return true;
            }
        };
    }
}
```

- `getRequiredMemories()` only **registers** memories. A one-shot does not check them for you: test them in `trigger`.
- `trigger` returns `true` if it did something. The one-shot then counts as running for that tick and stops on the next.
- Return `false` when nothing should happen, so that `ClientRunOne` can pick another child.

The memory `NEAREST_VISIBLE_WANTED_ITEM` here is filled by a custom sensor; see [[Sensors]].

### Making a behavior available in JSON

Register a type for it, and it can be used in data files. See [[Behaviors as Data]]:

```java
ClientBehaviorTypes.registerSimple(ExampleMod.id("spin"), SpinBehavior::new);
```
