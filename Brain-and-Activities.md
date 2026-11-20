# Brain and Activities

Client entities use the same brain model as vanilla mobs such as villagers, piglins or axolotls, but it runs on the client. If you know the vanilla `Brain`, you already know most of this page.

## Parts of the brain

| Part | What it is |
|---|---|
| **Memories** | Named values (`MemoryModuleType`) such as `WALK_TARGET`, `LOOK_TARGET`, `NEAREST_PLAYERS`. Memories can expire. |
| **Sensors** | Scan the world every few ticks and write memories. See [[Sensors]]. |
| **Behaviors** | Read memories, act, and write memories. See [[Behaviors]]. |
| **Activities** | Groups of behaviors (`Activity.CORE`, `Activity.IDLE`, ...). Only behaviors of active activities can start. |

Every brain tick (each AI step of the entity):

1. expired memories are forgotten;
2. sensors whose scan interval has passed run;
3. every **stopped** behavior of an active activity tries to start;
4. every **running** behavior ticks, or stops if it may not continue.

## Activities

`getActivities` returns one `ActivityData` per activity:

```java
@Override
protected List<ActivityData<ClientEntity>> getActivities(ClientEntity entity) {
    return List.of(
            // CORE: priorities 0, 1, 2 ... in list order
            ActivityData.create(Activity.CORE, 0, ImmutableList.of(
                    new ClientSwim<>(0.8F),
                    new ClientLookAtTargetSink(45, 90),
                    new ClientMoveToTargetSink()
            )),
            // IDLE: explicit priorities
            ActivityData.create(Activity.IDLE, ImmutableList.of(
                    Pair.of(0, new ClientAvoidTarget(1.0F, 1.4F, 8)),
                    Pair.of(1, ClientRandomStroll.stroll(0.8F))
            ))
    );
}
```

- **`CORE`** is always active.
- **`IDLE`** is the default activity and is active from the start.
- Any other activity becomes active only when you switch to it, for example `brain.setActiveActivityIfPossible(Activity.PANIC)`. `ActivityData` can also carry memory conditions that must hold for the activity to be entered; see the overloads of `ActivityData.create`.
- `getActivities` and `getSensors` are called once per entity, the first time its brain is needed. Create **new** behavior instances there, because behaviors keep per-entity state. Never store behaviors in static fields.

### Priorities

Lower numbers come first. Within one tick, behaviors are tried in priority order, so a behavior with priority 0 that sets `WALK_TARGET` blocks a behavior with priority 1 that needs `WALK_TARGET` to be absent. In the example above, fleeing (0) wins over strolling (1).

## Memories

### Memories must be registered

A brain only stores memories that are **registered** in it. Setting an unregistered memory does nothing, and checking it returns `false` for every status, even `VALUE_ABSENT`.

A memory is registered when:

- a sensor of the brain lists it in `requires()`, or
- a behavior of the brain lists it in `getRequiredMemories()`. For `ClientBehavior` these are the keys of its entry condition map; for `ClientOneShot` you list them yourself.

If you want to set a memory from outside the brain (from a command, an event, another entity), make sure some behavior or sensor registers it. A behavior entry condition with `MemoryStatus.REGISTERED` does exactly that without adding any requirement:

```java
new ClientRunOne<>(
        ImmutableMap.of(MemoryModuleType.INTERACTION_TARGET, MemoryStatus.REGISTERED),
        ImmutableList.of(/* ... */)
)
```

### Setting memories from your code

```java
Brain<?> brain = entity.getBrain();
brain.setMemory(MemoryModuleType.AVOID_TARGET, player);                     // until erased
brain.setMemoryWithExpiry(MemoryModuleType.LOOK_TARGET, tracker, 100L);     // forgotten after 100 ticks
brain.eraseMemory(MemoryModuleType.AVOID_TARGET);
brain.hasMemoryValue(MemoryModuleType.WALK_TARGET);
brain.getMemory(MemoryModuleType.NEAREST_VISIBLE_PLAYER);                   // Optional
```

### Memories used by the built-in behaviors

| Memory | Written by | Read by |
|---|---|---|
| `WALK_TARGET` | stroll, avoid target, follow target sink, your code | move to target sink |
| `LOOK_TARGET` | set entity look target, random look around, follow target sink | look at target sink |
| `AVOID_TARGET` | your code | avoid target |
| `INTERACTION_TARGET` | your code | follow target sink |
| `GAZE_COOLDOWN_TICKS` | random look around | random look around |
| `NEAREST_PLAYERS`, `NEAREST_VISIBLE_PLAYER`, ... | nearest players sensor | your code |
| `NEAREST_LIVING_ENTITIES`, `NEAREST_VISIBLE_LIVING_ENTITIES` | nearest living entities sensor | set entity look target |

## The default brain

If you do not override `getSensors()` and `getActivities()`, a `ClientEntity` gets:

**Sensors:** `ClientSensorType.NEAREST_PLAYERS`, `ClientSensorType.NEAREST_LIVING_ENTITIES`.

**CORE** (priorities 0, 1, 2):

```java
new ClientSwim<>(0.8F),
new ClientLookAtTargetSink(30, 60),
new ClientMoveToTargetSink()
```

**IDLE:**

```java
Pair.of(0, ClientSetEntityLookTarget.create(4.0F)),
Pair.of(0, new ClientAvoidTarget(0.8F, 1.33F, 8)),
Pair.of(1, new ClientRunOne<>(
        ImmutableMap.of(
                MemoryModuleType.LOOK_TARGET, MemoryStatus.REGISTERED,
                MemoryModuleType.NEAREST_VISIBLE_LIVING_ENTITIES, MemoryStatus.REGISTERED,
                MemoryModuleType.GAZE_COOLDOWN_TICKS, MemoryStatus.REGISTERED
        ),
        ImmutableList.of(
                Pair.of(new ClientDoNothing(30, 60), 1),
                Pair.of(new ClientRandomLookAround(BiasedToBottomInt.of(100, 200), 60, 30, 90), 1),
                Pair.of(ClientRandomStroll.stroll(0.8f), 1),
                Pair.of(new ClientJumpOnSpot(), 1)
        )
))
```

So a plain `ClientEntity` swims, looks at entities within 4 blocks, flees from its `AVOID_TARGET`, and otherwise idles, looks around, strolls or jumps in place.

## Rules for client brains

- **Only client behaviors.** Every behavior in a `ClientBrain` must implement `ClientBehaviorControl` (all classes in `justs_js.cel.client.api.behaviour` do). Vanilla behaviors such as `RandomStroll` or `LookAtTargetSink` run against a `ServerLevel` and cannot be used. The brain throws `IllegalArgumentException` when it is built with a vanilla behavior, naming the activity and class.
- **Only client sensors.** Sensors must be `ClientSensorType`s of `ClientSensor`s. See [[Sensors]].
- **Client thread.** The brain ticks on the client thread. Do not touch it from other threads.
