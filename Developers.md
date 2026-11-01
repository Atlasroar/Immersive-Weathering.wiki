# Developers: architecture and contribution

[Wiki home](https://github.com/Atlasroar/Immersive-Weathering/wiki/Home) | [Players](https://github.com/Atlasroar/Immersive-Weathering/wiki/Players) | **Developers**

| Guide | Contents |
| --- | --- |
| [Architecture map](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Architecture) | Startup, source ownership, dispatch paths, and client/server boundaries |
| [Moonlight dependency](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Moonlight) | Required APIs, feature consumers, and Fabric-only migration boundaries |
| [Development](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Development) | Build, runtime setup, and validation |
| [Data and generated resources](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Data-and-resources) | Growth/fluid definitions, predicates, packs, and reloads |
| [Adding features and fixing bugs](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Contributing) | Relevant surfaces, state safety, and reproduction discipline |
| [Generated reference](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Reference) | Actual versions, entrypoints, mixins, settings, API imports, and data inventory |
| [Wiki maintenance](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Maintenance) | Documentation ownership, regeneration, checks, and limits |
| [Licensing and attribution](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Licensing) | Upstream LGPLv3, incorporated GPLv3, and third-party notices |

The inherited architecture is multiloader; maintenance is Fabric-only. Document
the code that exists rather than describing the planned migration as finished.
This wiki is a navigation map, not a replacement for reading the implementation
and reproducing behavior.
