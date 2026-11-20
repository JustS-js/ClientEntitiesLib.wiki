# Getting Started

This page builds a small mod with one client entity, the *wanderer*. It walks around, looks at players, runs to items on the ground and runs away when scared. All code on this page compiles against Minecraft 26.2 and has been run in game.

The full example has five classes:

| Class | Role |
|---|---|
| `ExampleMod` | Client entrypoint: registers the entity type, sensor, renderer and commands |
| `WandererEntity` | The entity and its brain |
| `SpinBehavior` | A custom behavior (see [[Behaviors]]) |
| `GoToNearestItem` | A custom one-shot behavior (see [[Behaviors]]) |
| `NearestItemSensor` | A custom sensor (see [[Sensors]]) |

## 1. The entity class

Extend `ClientEntity`. It is a `PathfinderMob`, so you get navigation, move control, look control and jump control.

```java
public class WandererEntity extends ClientEntity {
    public WandererEntity(EntityType<? extends ClientEntity> type, Level level) {
        super(type, level);
    }

    public static AttributeSupplier.Builder createAttributes() {
        return ClientEntity.createAttributes()
                .add(Attributes.MOVEMENT_SPEED, 0.3)
                .add(Attributes.FOLLOW_RANGE, 24.0);
    }

    @Override
    protected List<ClientSensorType<? extends ClientSensor<? super ClientEntity>>> getSensors() {
        return List.of(
                ClientSensorType.NEAREST_PLAYERS,
                ClientSensorType.NEAREST_LIVING_ENTITIES,
                ExampleMod.NEAREST_ITEM
        );
    }

    @Override
    protected List<ActivityData<ClientEntity>> getActivities(ClientEntity entity) {
        return List.of(
                ActivityData.create(Activity.CORE, 0, ImmutableList.of(
                        new ClientSwim<>(0.8F),
                        new ClientLookAtTargetSink(45, 90),
                        new ClientMoveToTargetSink()
                )),
                ActivityData.create(Activity.IDLE, ImmutableList.of(
                        Pair.of(0, new ClientAvoidTarget(1.0F, 1.4F, 8)),
                        Pair.of(1, GoToNearestItem.create(1.0F)),
                        Pair.of(2, ClientSetEntityLookTarget.create(EntityTypes.PLAYER, 6.0F)),
                        Pair.of(3, new ClientRunOne<>(ImmutableList.of(
                                Pair.of(ClientRandomStroll.stroll(0.8F), 2),
                                Pair.of(new SpinBehavior(), 1),
                                Pair.of(new ClientDoNothing(30, 60), 1)
                        )))
                ))
        );
    }

    @Override
    public void tick() {
        super.tick();
        // NoopRenderer draws nothing; particles make the entity visible in game
        this.level().addParticle(ParticleTypes.END_ROD, this.getX(), this.getEyeY(), this.getZ(), 0, 0, 0);
    }
}
```

- `getSensors()` lists the sensors that fill the brain's memories. See [[Sensors]].
- `getActivities()` lists the behaviors, grouped by activity. `CORE` always runs; `IDLE` is the default activity. See [[Brain and Activities]].
- Both methods are called once per entity, when its brain is first needed, after your constructor has finished. You can use fields of your entity in them.
- If you do not override them, you get the library's default sensors and behaviors (described in [[Brain and Activities]]).

## 2. Register the entity type

Register the entity type, its attributes and its renderer from your client initializer. Use your own namespace.

```java
public class ExampleMod implements ClientModInitializer {
    public static final String MOD_ID = "examplemod";

    public static final ResourceKey<EntityType<?>> WANDERER_KEY =
            ResourceKey.create(Registries.ENTITY_TYPE, id("wanderer"));
    public static final EntityType<WandererEntity> WANDERER = Registry.register(
            BuiltInRegistries.ENTITY_TYPE,
            WANDERER_KEY,
            EntityType.Builder.of(WandererEntity::new, MobCategory.MISC)
                    .sized(0.6F, 1.95F)
                    .eyeHeight(1.62F)
                    .build(WANDERER_KEY)
    );

    public static final ClientSensorType<NearestItemSensor> NEAREST_ITEM = Registry.register(
            BuiltInRegistries.SENSOR_TYPE,
            id("nearest_item"),
            new ClientSensorType<>(NearestItemSensor::new)
    );

    public static Identifier id(String path) {
        return Identifier.fromNamespaceAndPath(MOD_ID, path);
    }

    @Override
    public void onInitializeClient() {
        FabricDefaultAttributeRegistry.register(WANDERER, WandererEntity.createAttributes());
        EntityRendererRegistry.register(WANDERER, NoopRenderer::new);
        // ... commands, see below
    }
}
```

- **Attributes are required.** Every living entity needs default attributes. Register them before the first entity of the type is created.
- **Renderer:** any `EntityRenderer` works. `NoopRenderer` draws nothing, which is handy for a first test. Use a real model renderer for a visible creature.
- `CELModLib.controller.register("name", builder)` also exists, but it registers the type in the `cel` namespace. Prefer your own namespace as shown above.

## 3. Spawn the entity

Create the entity with the **current client level**, place it and hand it to the controller:

```java
WandererEntity wanderer = new WandererEntity(WANDERER, Minecraft.getInstance().level);
wanderer.snapTo(position);
CELModLib.controller.addEntity(wanderer);
```

`addEntity` gives the entity a unique id and adds it to the level. From then on the level ticks it. See [[Client Entities]] for the details.

## 4. Commands for testing

Client commands are a quick way to try the entity in game:

```java
ClientCommandRegistrationCallback.EVENT.register((dispatcher, registryAccess) -> dispatcher.register(
        literal(MOD_ID)
                .then(literal("spawn").executes(context -> {
                    WandererEntity wanderer = new WandererEntity(WANDERER, context.getSource().getLevel());
                    wanderer.snapTo(context.getSource().getPosition());
                    CELModLib.controller.addEntity(wanderer);
                    return 1;
                }))
                .then(literal("scare").executes(context -> {
                    CELModLib.controller.forEach(entity -> {
                        if (entity instanceof WandererEntity wanderer) {
                            wanderer.getBrain().setMemory(MemoryModuleType.AVOID_TARGET, context.getSource().getPlayer());
                        }
                    });
                    return 1;
                }))
                .then(literal("clear").executes(context -> {
                    CELModLib.controller.forEach(Entity::discard);
                    return 1;
                }))
));
```

(`literal` is `net.fabricmc.fabric.api.client.command.v2.ClientCommands.literal`.)

In game:

- `/examplemod spawn` spawns a wanderer at your position.
- Drop an item near it: it walks to the item. If it is already walking somewhere, it finishes that walk first, because `GoToNearestItem` only starts while `WALK_TARGET` is empty.
- `/examplemod scare` makes every wanderer within 8 blocks run away from you. The library never clears `AVOID_TARGET` by itself, so the wanderer keeps fleeing whenever you come within 8 blocks again.
- `/examplemod clear` removes all client entities.

## Next steps

- [[Brain and Activities]]: how the brain decides what to do.
- [[Behaviors]]: the built-in behaviors and how `SpinBehavior` and `GoToNearestItem` are written.
- [[Sensors]]: how `NearestItemSensor` is written.
