# Developers: architecture and contribution

[Wiki home](https://github.com/Atlasroar/Immersive-Weathering/wiki/Home) | [Players](https://github.com/Atlasroar/Immersive-Weathering/wiki/Players) | **Developers**

| Guide | Contents |
| --- | --- |
| [Architecture map](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Architecture) | Startup, source ownership, dispatch paths, and client/server boundaries |
| [Moonlight dependency](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Moonlight) | Required APIs, feature consumers, and Fabric-only migration boundaries |
| [Development](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Development) | Build, runtime setup, and validation |
| [In-game feature test sheet](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Feature-testing) | Version-neutral fixtures, replication steps and expected behavior by feature |
| [Test results](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Test-results) | Per-case outcomes, summary counts, tested versions and evidence limits |
| [Data and generated resources](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Data-and-resources) | Growth/fluid definitions, predicates, packs, and reloads |
| [Adding features and fixing bugs](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Contributing) | Relevant surfaces, state safety, and reproduction discipline |
| [Generated reference](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Reference) | Actual versions, entrypoints, mixins, settings, API imports, and data inventory |
| [Wiki maintenance](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Maintenance) | Documentation ownership, regeneration, checks, and limits |
| [Licensing and attribution](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Licensing) | Upstream LGPLv3, incorporated GPLv3, and third-party notices |

The source and build are Fabric-only, under one root `src/main` tree. Moonlight's
functional APIs remain dependencies; IW no longer owns platform bridges.
This wiki is a navigation map, not a replacement for reading the implementation
and reproducing behavior.
