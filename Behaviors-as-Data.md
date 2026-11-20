# Behaviors as Data

Behaviors can be described in JSON (or any format with a `DynamicOps`, such as NBT) and decoded with Mojang's codecs. This lets you, or the people who use your mod, change what an entity does without changing Java code.

The classes are in `justs_js.cel.client.api.behaviour.type`:

| Class | Role |
|---|---|
| `ClientBehaviorTypes` | Registry of behavior types and `CODEC`, the codec for any behavior |
| `ClientBehaviorSpecs` | The built-in types and their codecs |
| `ClientBehaviorSpec` | A decoded description of a behavior |
| `ClientBehaviorType` | A registered kind of behavior with its codec |

## Decoding

```json
{"type": "cel:run_one", "behaviors": [
  {"weight": 2, "behavior": {"type": "cel:random_stroll", "speed": 0.8}},
  {"behavior": {"type": "cel:do_nothing", "min_duration": 30, "max_duration": 60}}
]}
```

```java
JsonElement json = JsonParser.parseString(text);
ClientBehaviorSpec spec = ClientBehaviorTypes.CODEC.parse(JsonOps.INSTANCE, json).getOrThrow();
```

A `ClientBehaviorSpec` is **not** a behavior. It is an immutable description that creates behaviors:

```java
ClientBehaviorControl<? super ClientEntity> behavior = spec.create();
```

Behaviors keep per-entity state, so call `create()` for every entity, in `getActivities`:

```java
@Override
protected List<ActivityData<ClientEntity>> getActivities(ClientEntity entity) {
    return List.of(
            ActivityData.create(Activity.CORE, 0, ImmutableList.of(
                    new ClientLookAtTargetSink(45, 90),
                    new ClientMoveToTargetSink()
            )),
            ActivityData.create(Activity.IDLE, ImmutableList.of(
                    Pair.of(0, idleSpec.create())   // idleSpec decoded once, e.g. when your mod loads
            ))
    );
}
```

Specs can also be encoded back: `ClientBehaviorTypes.CODEC.encodeStart(JsonOps.INSTANCE, spec)`. Fields that have their default value are left out.

The library only provides the codecs. Where the JSON comes from (a config file, a resource pack, a network packet) is up to your mod.

### Errors

Invalid data gives an error result with a message instead of a crash:

```java
DataResult<ClientBehaviorSpec> result = ClientBehaviorTypes.CODEC.parse(JsonOps.INSTANCE, json);
result.ifError(error -> LOGGER.warn("Bad behavior: {}", error.message()));
```

Examples of messages: `Unknown client behavior type: cel:nope`, `min_duration 50 > max_duration 10`, `No key speed in MapLike[...]`.

## Built-in types

Every object has a `"type"` field with the id below. Fields in *italics* are optional; the default is given.

### `cel:swim`

| Field | Type | Default |
|---|---|---|
| *`chance`* | number, 0 to 1 | `0.8` |

### `cel:look_at_target_sink`

| Field | Type | Default |
|---|---|---|
| *`min_duration`* | ticks | `45` |
| *`max_duration`* | ticks | `90` |

### `cel:move_to_target_sink`

| Field | Type | Default |
|---|---|---|
| *`min_duration`* | ticks | `150` |
| *`max_duration`* | ticks | `250` |

### `cel:do_nothing`

| Field | Type | Default |
|---|---|---|
| *`min_duration`* | ticks | `30` |
| *`max_duration`* | ticks | `60` |

### `cel:random_look_around`

| Field | Type | Default |
|---|---|---|
| `interval` | int provider, ticks | — |
| `max_yaw` | degrees, 0 to 180 | — |
| `min_pitch` | degrees, -90 to 90 | — |
| `max_pitch` | degrees, -90 to 90, not less than `min_pitch` | — |

`interval` is a vanilla int provider: a number (`40`) or an object such as `{"type": "minecraft:uniform", "min_inclusive": 100, "max_inclusive": 200}` or `{"type": "minecraft:biased_to_bottom", "min_inclusive": 100, "max_inclusive": 200}`.

### `cel:random_stroll`

| Field | Type | Default |
|---|---|---|
| `speed` | number > 0 | — |
| *`can_stroll_in_water`* | boolean | `true` |
| *`horizontal_distance`* | blocks | `10` |
| *`vertical_distance`* | blocks | `7` |

### `cel:random_fly`, `cel:random_swim`

| Field | Type | Default |
|---|---|---|
| `speed` | number > 0 | — |

### `cel:avoid_target`

| Field | Type | Default |
|---|---|---|
| `walk_speed` | number > 0 | — |
| `sprint_speed` | number > 0 | — |
| `max_distance` | blocks | — |
| *`sprint_distance`* | blocks | `min(7, max_distance)` |

### `cel:follow_target_sink`

| Field | Type | Default |
|---|---|---|
| `speed` | number > 0 | — |
| `max_distance` | blocks | — |

### `cel:set_entity_look_target`

| Field | Type | Default |
|---|---|---|
| `max_distance` | blocks | — |
| *`entity_type`* | entity type id, e.g. `"minecraft:player"` | any |
| *`category`* | mob category, e.g. `"monster"` | any |

Use `entity_type` or `category`, not both.

### `cel:jump_on_spot`

No fields.

### `cel:run_one`

| Field | Type | Default |
|---|---|---|
| *`entry_condition`* | object: memory id → status | `{}` |
| `behaviors` | list of weighted behaviors, at least one | — |

### `cel:gate`

| Field | Type | Default |
|---|---|---|
| *`entry_condition`* | object: memory id → status | `{}` |
| *`exit_erased_memories`* | list of memory ids | `[]` |
| `order` | `"ordered"` or `"shuffled"` | — |
| `running` | `"run_one"` or `"try_all"` | — |
| `behaviors` | list of weighted behaviors, at least one | — |

A **weighted behavior** is `{"behavior": {...}, "weight": 2}`; `weight` is optional and defaults to `1`.

A **memory status** is `"value_present"`, `"value_absent"` or `"registered"`. Memory ids are vanilla ids such as `"minecraft:walk_target"` or `"minecraft:look_target"`.

### A complete example

```json
{
  "type": "cel:run_one",
  "entry_condition": {
    "minecraft:look_target": "registered",
    "minecraft:walk_target": "value_absent"
  },
  "behaviors": [
    {"behavior": {"type": "cel:do_nothing"}},
    {"weight": 3, "behavior": {
      "type": "cel:gate",
      "order": "ordered",
      "running": "try_all",
      "exit_erased_memories": ["minecraft:look_target"],
      "behaviors": [
        {"behavior": {"type": "cel:jump_on_spot"}},
        {"weight": 2, "behavior": {"type": "cel:random_look_around", "interval": 40, "max_yaw": 60, "min_pitch": -10, "max_pitch": 10}}
      ]
    }}
  ]
}
```

## Adding your own types

Register types from your client initializer. Registration closes once the client has started; registering later throws `IllegalStateException`, and so does registering an id twice.

### Behaviors without parameters

```java
ClientBehaviorTypes.registerSimple(Identifier.fromNamespaceAndPath("examplemod", "spin"), SpinBehavior::new);
```

```json
{"type": "examplemod:spin"}
```

### Behaviors with parameters

Write a record that implements `ClientBehaviorSpec`, give it a `MapCodec`, and register it:

```java
public record DanceSpec(int moves, float speed) implements ClientBehaviorSpec {
    public static final MapCodec<DanceSpec> MAP_CODEC = RecordCodecBuilder.mapCodec(i -> i.group(
            ExtraCodecs.POSITIVE_INT.fieldOf("moves").forGetter(DanceSpec::moves),
            ExtraCodecs.POSITIVE_FLOAT.optionalFieldOf("speed", 1.0F).forGetter(DanceSpec::speed)
    ).apply(i, DanceSpec::new));

    public static final ClientBehaviorType<DanceSpec> TYPE =
            ClientBehaviorTypes.register(Identifier.fromNamespaceAndPath("examplemod", "dance"), MAP_CODEC);

    @Override
    public ClientBehaviorType<?> type() {
        return TYPE;
    }

    @Override
    public ClientBehaviorControl<? super ClientEntity> create() {
        return new DanceBehavior(this.moves, this.speed);
    }
}
```

Make sure the class is loaded during initialization, for example by touching `DanceSpec.TYPE` in `onInitializeClient`.

```json
{"type": "examplemod:dance", "moves": 4}
```

Your types can be used anywhere a behavior is expected, including inside `cel:run_one` and `cel:gate`, and your codecs can nest other behaviors through `ClientBehaviorTypes.CODEC`.

### Helpers

| Field or method | What it is |
|---|---|
| `ClientBehaviorTypes.CODEC` | Codec for any registered behavior |
| `ClientBehaviorTypes.TYPE_CODEC` | Codec for a type id |
| `ClientBehaviorTypes.REGISTRY` | `get(id)`, `getKey(type)`, `keySet()` |
| `ClientBehaviorTypes.enumCodec(Class)` | Lower-case codec for an enum, e.g. `"value_absent"` |
| `ClientBehaviorSpecs.MEMORY_CONDITIONS_CODEC` | Codec for an entry condition map |
| `ClientBehaviorSpecs.MEMORY_LIST_CODEC` | Codec for a list of memory ids |
| `ClientBehaviorSpecs.Weighted.CODEC` | Codec for `{"behavior": ..., "weight": n}` |
