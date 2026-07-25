# Moonlight Library

A library mod with the shared code and utilities I use across my mods. Formerly Selene.

Some of it is the usual multiloader plumbing so you can write one codebase for **NeoForge, Forge and
Fabric**. The rest is stuff you won't find elsewhere: generating textures and models at runtime,
detecting every wood type in the game and registering blocks for them, a whole config system with
its own screen, virtual fluids, fake levels.

<!-- IMAGE: banner. Something that shows off dynamic assets or the config screen -->

## Adding it to your mod

```kotlin
repositories {
    maven { url = uri("https://registry.somethingcatchy.net/repository/maven-public/") }
}
```

```kotlin
// common
modCompileOnly("net.mehvahdjukaar:moonlight-common:$moonlight_version")

// fabric
modImplementation("net.mehvahdjukaar:moonlight-fabric:$moonlight_version")
modRuntimeOnly("net.mehvahdjukaar:codecui-fabric:$codecui_version")

// neoforge
modImplementation("net.mehvahdjukaar:moonlight-neoforge:$moonlight_version")
modRuntimeOnly("net.mehvahdjukaar:codecui-neoforge:$codecui_version")
```

> [!IMPORTANT]
> **codecui is required now.** It's bundled with JiJ so players never install it themselves, but it
> isn't on the dev runtime classpath, so without those `modRuntimeOnly` lines your dev game crashes
> with a `NoClassDefFoundError`.

Versions are the full `<mc version>-<mod version>` strings, like `1.21.1-3.1.4d`. Full setup,
including the access transformer and what your mod init should look like, is on
**[Getting Started](Getting-Started)**.

> [!TIP]
> Every page links a matching example class from
> [the repo](https://github.com/MehVahdJukaar/Moonlight/tree/1.21/common/src/example/java), which is
> the fastest way to see a feature in use.

## If you're only here for one thing

These are the ones that replace a whole other dependency, or that nothing else does:

| | |
|---|---|
| [Platform Helpers](Platform-Helpers) | Write once for both loaders. The Architectury slot |
| [Configs](Configs) + [Config Screen](Config-Screen) | Config system and a full in game screen. No Cloth Config, no Configured |
| [Runtime Resource Packs](Runtime-Resource-Packs) | Generate textures, models, recipes and lang while the game loads |
| [Texture Manipulation](Texture-Manipulation) | Palettes and respriting, in code |
| [Block Set API](Block-Set-API) | Find every wood or leaves type installed and register a block per type |
| [Global Datapack Folder](Global-Datapack-Folder) | One folder of datapacks that applies to every world |
| [Fake Levels](Fake-Levels) | A `Level` with no world behind it, for previews and simulation |

## For modders

**Basics**
[Getting Started](Getting-Started) ·
[Platform Helpers](Platform-Helpers) ·
[Registration](Registration) ·
[Networking](Networking) ·
[Events](Events) ·
[Configs](Configs) ·
[Config Screen](Config-Screen)

**Resources**
[Runtime Resource Packs](Runtime-Resource-Packs) ·
[Texture Manipulation](Texture-Manipulation) ·
[Resource Helpers](Resource-Helpers) ·
[Block Set API](Block-Set-API)

**Client**
[Custom Models](Custom-Models) ·
[Item Rendering](Item-Rendering) ·
[Rendered Textures](Rendered-Textures) ·
[Post Shaders](Post-Shaders) ·
[GUI Toolkit](GUI-Toolkit) ·
[Colors](Colors)

**World and gameplay**
[Block and Item Interfaces](Block-and-Item-Interfaces) ·
[Additional Item Placements](Additional-Item-Placements) ·
[Improved Entities](Improved-Entities) ·
[Fake Levels](Fake-Levels) ·
[World Data](World-Data) ·
[Dispenser Behaviors](Dispenser-Behaviors) ·
[Spawn Boxes](Spawn-Boxes)

**Utilities**
[Codec Utilities](Codec-Utilities) ·
[Misc Helpers](Misc-Helpers) ·
[Commands](Commands)

## For pack makers

These need no code, just a datapack:

- [Villager Trades](Villagers) - add and remove trades from any villager, vanilla or modded
- [Soft Fluids](Soft-Fluids) - the bottle based virtual fluid system
- [Map Markers](Map-Markers) - custom icons on maps
- [Spawn Boxes](Spawn-Boxes) - dedicated spawning areas inside a structure
- [Global Datapack Folder](Global-Datapack-Folder) - datapacks that apply to every world

## Links

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/selene) ·
[Modrinth](https://modrinth.com/mod/moonlight) ·
[GitHub](https://github.com/MehVahdJukaar/Moonlight)
