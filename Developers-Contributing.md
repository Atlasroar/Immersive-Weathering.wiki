# Adding features and fixing bugs

[Wiki home](https://github.com/Atlasroar/Immersive-Weathering/wiki/Home) | [Players](https://github.com/Atlasroar/Immersive-Weathering/wiki/Players) | [Developers](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers)

## Establish evidence

Use the [live Fabric tracker](https://github.com/Atlasroar/Immersive-Weathering/issues?q=is%3Aissue+is%3Aopen+label%3Afabric+label%3Aminecraft-1.20.1)
and [player troubleshooting](https://github.com/Atlasroar/Immersive-Weathering/wiki/Players-Troubleshooting) to find existing
reports. Record exact versions and minimize the Fabric reproduction. Distinguish
observed behavior, intended design, hypotheses, and measured results.

Base new work on the GitHub default branch, currently
`atlasroar-fabric-1-20-1-bugs`. The old version/support branches are archived tags,
not active contribution targets; see the [branch policy](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Architecture).

Do not import Forge-only reports as confirmed Fabric bugs. Shared code may
justify investigation, but it does not replace a Fabric reproduction.

## Wire all relevant surfaces

| Work | Check alongside the implementation |
| --- | --- |
| New block/item | Registry ID, item form, models/blockstates/textures, loot/recipes/tags, creative visibility, interaction durability/drops, translations |
| Weathering transition | Source/destination properties, stair/slab/wall shape, waterlogging, door halves, wax/rust mappings, neighbor/scheduled/random ticks |
| Plant/soil support | Placement and survival, fertile tags, crop/stem/special plant mixins actually registered on Fabric, growth speed |
| Generated leaf/bark type | Family discovery, dynamic registration timing, stable IDs/children, client and server packs, colors, particles, unusual mod models |
| Growth/generator | Codec fields, source dispatch, owners/priority, predicates, loaded-area checks, reload/blacklist, logs and invalid inputs |
| Config/packet | Existing keys/defaults, synchronization, thread/side safety, persistence and protocol, docs and migration |

Preserve intended user behavior and world compatibility. Gate intentional changes,
document them for players, and do not replace failures with silent success-shaped
fallbacks.

## Finish together

Update player instructions and developer contracts in the same pull request.
Regenerate [Reference.md](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Reference), run
[validation](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Development), and state what was not verified.

Maintain upstream attribution and license notices. See
[licensing](https://github.com/Atlasroar/Immersive-Weathering/wiki/Developers-Licensing) and the root [contribution policy](https://github.com/Atlasroar/Immersive-Weathering/blob/ac4c93bd206bec983ad6f20c256f8c9237aff549/CONTRIBUTING.md).
