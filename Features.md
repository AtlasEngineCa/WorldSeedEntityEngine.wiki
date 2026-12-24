Each feature links to its section in the [API guide](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md).

| Feature | What it does |
| --- | --- |
| [GPU rendering](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/gpu-animation.md) | Draws a model as one entity. The player's graphics card moves the bones. |
| [Animations](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#play-animations) | Loops, single animations, and blending from one to the next |
| [Variables](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#control-animations-with-variables) | Your code sets a Molang variable, and the animation reads it |
| [Generated names](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#use-names-from-your-models-safely) | A Java class with the names of your models, animations, bones and states |
| [Hitboxes](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#hits-and-clicks) | Follow the animation and send Minestom events |
| [Seats](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#seats) | Players ride on a bone |
| [Nametags](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#nametags) | Text that follows a bone |
| [Sounds and particles](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#sounds-and-particles) | Play from Blockbench keyframes |
| [States](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#change-how-a-model-looks) | Change the textures of a model while it is in the world |
| [Player emotes](Player-Emotes) | Your own animations on a player skin |

# States instead of leather armor
```java
model.setState(Models.GemGolem.State.HIT);
```

Every model has the states `normal` and `hit`. For a hit, WSEE mixes red into the texture, so dark bones turn red too.

Some model engines make bones out of leather armor and dye it red instead. Dye can only make a texture darker, so dark bones barely change color.

You can [add states with your own textures](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#add-your-own-textures). These only work with `RenderMode.CPU`.

# Cached animations
WSEE works out the pose of each bone for every tick of an animation once, and all copies of the model share the result. Animations that use variables are worked out while they play.
