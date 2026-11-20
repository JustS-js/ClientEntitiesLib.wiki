# Installation

## For players and modpack makers

1. Install [Fabric Loader](https://fabricmc.net/use/) for Minecraft 26.2.
2. Put [Fabric API](https://modrinth.com/mod/fabric-api) into the `mods` folder.
3. Download Client Entities Lib from [Modrinth](https://modrinth.com/mod/client-entities) and put it into the `mods` folder.

Install the library on the **client only**. Servers do not need it.

## For mod developers

The library is published on Modrinth, so you can depend on it through the [Modrinth Maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven).

`build.gradle`:

```groovy
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
        content {
            includeGroup "maven.modrinth"
        }
    }
}

dependencies {
    implementation "maven.modrinth:client-entities:${project.cel_version}"
}
```

`gradle.properties`:

```properties
cel_version=2.0-mc26.2
```

Check the [versions page](https://modrinth.com/mod/client-entities/versions) for the latest version number.

### Declare the dependency

Add the library to `depends` in your `fabric.mod.json` so that Fabric Loader tells the player when it is missing:

```json
"depends": {
    "fabricloader": ">=0.18.2",
    "minecraft": "~26.2",
    "fabric-api": "*",
    "cel": "*"
}
```

Client entities only exist on the client, so the code that uses the library must be in a client entrypoint (`"client"` in `fabric.mod.json`) or in your client source set when you use `splitEnvironmentSourceSets()`.

### Bundling (optional)

To ship the library inside your mod's jar instead of asking players to install it, use Loom's `include`:

```groovy
dependencies {
    include(implementation("maven.modrinth:client-entities:${project.cel_version}"))
}
```

## Next step

Continue with [[Getting Started]].
