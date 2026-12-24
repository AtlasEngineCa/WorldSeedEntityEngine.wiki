The name of a bone in Blockbench decides what it does. Upper and lower case matter.

| Name | Type |
| --- | --- |
| Contains `hitbox` | [Hitbox](#hitbox) |
| Contains `seat` | [Seat](#seat) |
| Contains `vfx` | [VFX](#vfx) |
| Exactly `nametag` or `tag_name` | [Nametag](#nametag) |
| Exactly `head` | [Head](#head) |
| Anything else | [Part](#part) |

The code below uses this model:

```java
GenericModel model = golem.getModel();
```

### Part
This is an ordinary bone that players can see.

### Hitbox
Players can hit and click this bone. It is not drawn. Add one or more cubes to it, and place them around the part of the model that can be hit.

Hits and clicks arrive as Minestom events for the `ModelEntity`. See [Hits and clicks](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#hits-and-clicks).

### Seat
```java
model.mountEntity(Models.GemGolem.Bone.SEAT, player);
```

A player can sit on this bone and moves along with it. A model can have more than one seat.

Pressing shift does nothing until you handle it. See [Riders](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#riders).

### VFX
```java
Point hand = model.getVisualLocator(Models.GemGolem.Bone.HIT_VFX);
```

This bone marks a point on the model, such as the tip of a sword. It is not drawn. You can ask where it is and spawn an effect there.

A Blockbench locator works the same way and can have any name.

### Nametag
```java
model.setNametag(Models.GemGolem.Bone.NAMETAG, Component.text("Gem Golem"));
```

This bone holds a name or a health bar above the model.

### Head
```java
// 30 degrees
tuffGolem.getModel().setHeadRotation(Models.TuffGolem.Bone.HEAD, 30);
```

Your code can turn this bone separately from the body, such as to look at a player. The turn is added to the animation.
