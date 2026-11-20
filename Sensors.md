# Sensors

Sensors scan the world at a fixed interval and write what they find into the brain's memories. Behaviors then read those memories. The sensor classes are in `justs_js.cel.client.api.sensor`.

## Built-in sensors

| Sensor type | Id | Writes |
|---|---|---|
| `ClientSensorType.NEAREST_PLAYERS` | `cel:nearest_players` | `NEAREST_PLAYERS` (all non-spectator players within follow range, closest first), `NEAREST_VISIBLE_PLAYER`, `NEAREST_VISIBLE_ATTACKABLE_PLAYER`, `NEAREST_VISIBLE_ATTACKABLE_PLAYERS` |
| `ClientSensorType.NEAREST_LIVING_ENTITIES` | `cel:nearest_living_entities` | `NEAREST_LIVING_ENTITIES` (living entities within follow range, closest first), `NEAREST_VISIBLE_LIVING_ENTITIES` |

Both scan every 20 ticks. Their range is the entity's `FOLLOW_RANGE` attribute (16 for mobs unless you change it):

```java
public static AttributeSupplier.Builder createAttributes() {
    return ClientEntity.createAttributes().add(Attributes.FOLLOW_RANGE, 24.0);
}
```

"Visible" means in range and in line of sight; invisible entities are seen only at a shorter distance, as in vanilla.

## Choosing sensors

Override `getSensors()` in your entity:

```java
@Override
protected List<ClientSensorType<? extends ClientSensor<? super ClientEntity>>> getSensors() {
    return List.of(
            ClientSensorType.NEAREST_PLAYERS,
            ClientSensorType.NEAREST_LIVING_ENTITIES,
            ExampleMod.NEAREST_ITEM
    );
}
```

Only include the sensors your behaviors need: each sensor costs a world query every scan.

## Writing your own sensor

Extend `ClientSensor<E>`, list the memories it writes in `requires()`, and write them in `doTick`:

```java
/** Remembers the nearest item on the ground within 8 blocks that the entity can see. */
public class NearestItemSensor extends ClientSensor<ClientEntity> {
    public NearestItemSensor() {
        super(10); // scan every 10 ticks
    }

    @Override
    public Set<MemoryModuleType<?>> requires() {
        return Set.of(MemoryModuleType.NEAREST_VISIBLE_WANTED_ITEM);
    }

    @Override
    protected void doTick(ClientLevel level, ClientEntity entity) {
        entity.getBrain().setMemory(
                MemoryModuleType.NEAREST_VISIBLE_WANTED_ITEM,
                level.getEntitiesOfClass(ItemEntity.class, entity.getBoundingBox().inflate(8.0), entity::hasLineOfSight)
                        .stream()
                        .min(Comparator.comparingDouble(entity::distanceToSqr))
        );
    }
}
```

- The constructor argument is the scan interval in ticks; `super()` uses 20. The first scan of each entity is delayed by a random part of the interval so that many entities do not all scan in the same tick.
- Memories in `requires()` are registered in the brain. A memory that no sensor or behavior registers cannot be set (see [[Brain and Activities]]).
- Setting a memory to an empty `Optional`, `null` or an empty collection clears it.

### Register the sensor type

Sensor types live in the vanilla `SENSOR_TYPE` registry. Register yours from your client mod, in your own namespace:

```java
public static final ClientSensorType<NearestItemSensor> NEAREST_ITEM = Registry.register(
        BuiltInRegistries.SENSOR_TYPE,
        Identifier.fromNamespaceAndPath("examplemod", "nearest_item"),
        new ClientSensorType<>(NearestItemSensor::new)
);
```

Registries freeze after mod initialization, so the field must be initialized during it, as a static field of your initializer class or from `onInitializeClient`.

### Helpers in `ClientSensor`

| Method | What it checks |
|---|---|
| `ClientSensor.isEntityTargetable(level, entity, other)` | `other` is within follow range, visible to `entity` and not invisible (with the vanilla invisibility rules). |
| `ClientSensor.isEntityAttackable(level, entity, other)` | The same, plus `entity` could attack `other` and they are not allied. |
