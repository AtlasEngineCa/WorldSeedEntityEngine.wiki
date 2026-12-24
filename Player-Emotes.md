An emote is an animation played on a player skin. WSEE shows the skin as a model of its own, called `EmotePlayer`.

## 1. Make the animation

1. Open [`emote/template.bbmodel`](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/emote/template.bbmodel) in Blockbench.
2. Animate the bones `Head`, `Body`, `RightArm`, `LeftArm`, `RightLeg` and `LeftLeg`. Don't rename them.
3. Export the animations as a `.animation.json` file.

## 2. Play it

```java
PlayerSkin skin = PlayerSkin.fromUsername("Notch");
EmotePlayer actor = new EmotePlayer(world, position, skin);

String json = Files.readString(Path.of("emotes/wave.animation.json"));
actor.loadEmotes(ModelLoader.parseAnimations(json));
actor.animations().playOnce("wave");
```

`"wave"` is the name of the animation in Blockbench. Emotes are loaded while the server runs, so they are not in the generated `Models` class.

## Walking and looking around

```java
actor.setVanillaAnimationsEnabled(false);
```

An `EmotePlayer` walks, looks around, swings its arms and holds items like a normal player. This turns it off, for an animation that controls the whole body.

An `EmotePlayer` cannot be hurt, and it is always drawn on the CPU. More in the [API guide](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#player-emotes).
