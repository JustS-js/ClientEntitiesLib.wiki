# Client Entities Lib

**Client Entities Lib** (mod id `cel`) is a Fabric library for Minecraft that lets you create entities that exist **only on the client**. A client entity:

- lives in the client level and is ticked by it like any other entity;
- moves with the vanilla navigation, move, look and jump controls;
- thinks with a vanilla-style brain (activities, behaviors, sensors, memories) that runs on the client thread.

The server never learns about these entities. Use them for ambient creatures, companions, NPCs in cutscenes, visual effects with AI, or anything else that only one player needs to see.

## Pages

| Page | What it covers |
|---|---|
| [[Installation]] | Adding the library to a modpack or to your mod's build |
| [[Getting Started]] | Your first client entity, step by step |
| [[Client Entities]] | Spawning, ticking, removal and the controller API |
| [[Brain and Activities]] | How the brain works, activities, priorities, memories |
| [[Behaviors]] | Built-in behaviors and writing your own |
| [[Sensors]] | Built-in sensors and writing your own |
| [[Behaviors as Data]] | Describing behaviors in JSON with codecs |
| [[Limitations]] | Multiplayer, compatibility and things to keep in mind |

## Requirements

| | Version |
|---|---|
| Minecraft | 26.2 |
| Fabric Loader | 0.18.2 or newer |
| Fabric API | any version for 26.2 |
| Java | 25 |

The library is client-only. It does nothing on a dedicated server and does not need to be installed there.

## A quick look

```java
public class WandererEntity extends ClientEntity {
    public WandererEntity(EntityType<? extends ClientEntity> type, Level level) {
        super(type, level);
    }

    @Override
    protected List<ActivityData<ClientEntity>> getActivities(ClientEntity entity) {
        return List.of(
                ActivityData.create(Activity.CORE, 0, ImmutableList.of(
                        new ClientLookAtTargetSink(45, 90),
                        new ClientMoveToTargetSink()
                )),
                ActivityData.create(Activity.IDLE, ImmutableList.of(
                        Pair.of(0, ClientSetEntityLookTarget.create(EntityTypes.PLAYER, 6.0F)),
                        Pair.of(1, ClientRandomStroll.stroll(0.8F))
                ))
        );
    }
}
```

```java
WandererEntity wanderer = new WandererEntity(ExampleMod.WANDERER, Minecraft.getInstance().level);
wanderer.snapTo(position);
CELModLib.controller.addEntity(wanderer);
```

## License

MIT. Source code: [github.com/JustS-js/ClientEntitiesLib](https://github.com/JustS-js/ClientEntitiesLib).
