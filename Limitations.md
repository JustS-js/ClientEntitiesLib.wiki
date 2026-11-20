# Limitations

## Only the client knows about client entities

The server has no idea that client entities exist. This is the point of the library, but it has consequences:

- **Other players do not see them.** Each client has its own entities. If several players need to see the same creature, spawn it on each client, and expect each copy to move differently: the brains use random numbers.
- **No server-side interaction.** Attacking, right-clicking or riding a client entity sends packets about an entity id the server does not know. Handle interaction on the client yourself (for example with a raycast on a key press) instead of relying on vanilla interaction.
- **Not saved.** Client entities disappear when the player leaves the level or disconnects. Spawn them again when needed.
- **Collisions with the player.** A client entity is pushed by the local player and pushes the player back like any mob. The server does not see that push, so on servers with movement checks the player may be corrected back. If this is a problem, turn pushing off in your entity:

  ```java
  @Override
  public boolean isPushable() {
      return false;
  }

  @Override
  protected void doPush(Entity entity) {
  }
  ```

## Client thread only

Client entities, their brains and the controller are not thread-safe. Create, change and remove them on the client thread only (client tick events, client commands, key handlers, network handlers after `client.execute(...)`).

## Client behaviors and sensors only

A client brain cannot run vanilla behaviors or sensors; they expect a `ServerLevel`. Use the classes from `justs_js.cel.client.api.behaviour` and `justs_js.cel.client.api.sensor`, or write your own based on `ClientBehavior`, `ClientOneShot` and `ClientSensor`. See [[Behaviors]] and [[Sensors]].

## Lithium

[Lithium](https://modrinth.com/mod/lithium) replaces parts of the vanilla brain code with faster versions that do not work with client brains. The library therefore turns off two Lithium options through its `fabric.mod.json`:

- `mixin.ai.task.memory_changes`
- `mixin.ai.task.launch`

Lithium applies these options to the whole game, so with this library installed the two optimizations are also off for vanilla mobs. Everything else in Lithium keeps working.

## Rendering

The library does not provide renderers or models. Register a renderer for each of your entity types, as with any entity (see [[Getting Started]]).
