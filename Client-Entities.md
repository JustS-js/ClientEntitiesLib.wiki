# Client Entities

## `ClientEntity`

`justs_js.cel.client.api.ClientEntity` is the base class for all client entities. It extends `PathfinderMob` and changes a few things so that the entity can think and move on the client:

- `isEffectiveAi()` and `canSimulateMovement()` return `true`, so the entity runs its own AI and physics on the client instead of waiting for server updates.
- `aiStep()` runs the client brain (`customClientAiStep`) together with navigation and the move, look and jump controls.
- `getBrain()` returns a `ClientBrain`, built from `getSensors()` and `getActivities()`.
- `checkDespawn()` removes the entity when the client switches to another level.

Methods you will usually override:

| Method | Purpose |
|---|---|
| `getSensors()` | Sensors of the brain. See [[Sensors]]. |
| `getActivities(ClientEntity)` | Behaviors of the brain, grouped by activity. See [[Brain and Activities]]. |
| `customClientAiStep(ClientLevel)` | Runs the brain each AI step. Override it to add logic around the brain tick; call `super`. |
| `tick()` | Per-tick logic, as with any entity; call `super`. |

`ClientEntity.createAttributes()` returns the mob attributes with movement speed `0.5`. Use it as the starting point for your own attributes.

## The controller

`CELModLib.controller` (a `ClientEntitiesController`) keeps track of the client entities.

| Method | What it does |
|---|---|
| `addEntity(ClientEntity)` | Gives the entity an id and adds it to its level. |
| `forEach(Consumer<Entity>)` | Calls the consumer for each tracked entity. |
| `clear()` | Forgets all tracked entities. The library calls it on disconnect. |
| `register(String, EntityType.Builder)` | Registers an entity type in the `cel` namespace. Prefer registering in your own namespace. |

### Adding an entity

```java
WandererEntity wanderer = new WandererEntity(ExampleMod.WANDERER, Minecraft.getInstance().level);
wanderer.snapTo(position);
CELModLib.controller.addEntity(wanderer);
```

- The entity must be created with the **current** client level (`Minecraft.getInstance().level`). Otherwise `addEntity` throws `IllegalStateException`.
- Call `addEntity` on the client thread, for example from a client tick event, a client command or a key handler.
- Ids count down from `Integer.MAX_VALUE`, far away from the ids the server gives out.

### Ticking

The client level ticks client entities itself, like any other entity in it. The controller does not tick them; once per level tick it only:

- calls `checkDespawn()` on each entity, which removes entities that belong to a level the player has left;
- forgets entities that have been removed.

### Removing an entity

Call `discard()` (or `remove(...)`) on the entity. It disappears from the level at once, and the controller forgets it on the next tick.

```java
CELModLib.controller.forEach(Entity::discard);
```

Client entities are removed automatically when:

- the player changes dimension or the client loads another level (`checkDespawn`);
- the player disconnects (`controller.clear()` runs on `ClientPlayConnectionEvents.DISCONNECT`).

Client entities are not saved. Spawn them again when the player joins a world if you need them to persist.

## Finding your entities

Client entities are normal entities of the client level, so the usual queries work:

```java
List<WandererEntity> nearby = level.getEntitiesOfClass(WandererEntity.class, player.getBoundingBox().inflate(16));
```

Or iterate over the controller:

```java
CELModLib.controller.forEach(entity -> {
    if (entity instanceof WandererEntity wanderer) {
        // ...
    }
});
```
