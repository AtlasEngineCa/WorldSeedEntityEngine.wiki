# Build the resource pack
`./gradlew wseeGpuPack` reads your `.bbmodel` files and writes two things:

- The resource pack, with the shape and textures of your models. You send it to players.
- The bones, hitboxes and animations. The server loads them with `ModelEngine.loadPack`.

# Draw the model
There are three ways to draw a model, called render tiers. You choose one for each model when you build the pack.

![Render tiers](https://raw.githubusercontent.com/AtlasEngineCa/WorldSeedEntityEngine/master/docs/render-tiers.svg?sanitize=true)

## On the GPU
Tiers 1 and 2 use one entity for the whole model. The entity is an item display, and the texture of its item is a Minecraft map.

1. The server works out how the bones move over the next few ticks.
2. It writes this movement into the pixels of the map, as curves.
3. A shader in the resource pack reads the pixels and moves every bone on the player's graphics card.

A curve covers up to 8 ticks, so the server doesn't have to send every movement. Players see the model three ticks (150 ms) late, which leaves time for late packets.

## On the CPU
Tier 3 uses one display entity for each bone. The server works out where each bone is and sends every movement to every player. This is how WSEE drew all models before version 14.

# Hitboxes
Hitboxes are invisible interaction entities that follow the animation on the server. WSEE passes hits and clicks on them to the entity your model belongs to.

# More
- [How it works inside](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/gpu-animation.md#how-it-works-inside)
- [Choose a tier for each model](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/gpu-animation.md#choose-a-tier-for-each-model)
- [Performance](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/performance.md)
