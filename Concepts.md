# Blockbench
[Blockbench](https://www.blockbench.net) is a free 3D modelling program. You make the model and its animations there, and WSEE plays them in Minecraft.

To set up a model for WSEE:

1. Create a project of the type `Bedrock Model` or `Generic Model`, and build the model from cubes. WSEE skips meshes.
2. Sort the cubes into bones. Everything that should move on its own needs its own bone.
3. Put the pivot point of each bone where it should turn, such as the shoulder for an arm.
4. Animate the bones. Set the loop mode to loop for animations that repeat, such as walking.
5. Save the `.bbmodel` file in `src/main/assets/bbmodels`.

In CPU mode, the cubes of one bone can span 192 units (12 blocks) in each direction, and their middle can be at most 80 units (5 blocks) from the pivot point. Split anything larger into several bones. The GPU has neither limit.

# Bones
A model is made of bones. Each bone is a group of cubes that moves together. Bones can be inside other bones, like folders on a computer: when the arm moves, the hand moves with it.

Some bone names have a special job. See [Bone Types](Bone-Types).

# Keyframes
A keyframe sets the position, rotation or size of a bone at one moment of an animation. WSEE works out the movement between two keyframes.

Keyframes can also play sounds and particles. See [Sounds and particles](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/api.md#sounds-and-particles).

# Yaw, pitch and roll
These are the three directions something can turn in:

| | Axis | Example |
| --- | --- | --- |
| Yaw | Y | Look left and right |
| Pitch | X | Look up and down |
| Roll | Z | Tilt your head to the side |

# Resource pack
A resource pack changes how Minecraft looks and sounds. The server can send one to players when they join. WSEE needs one to show your models.

# Textures
A texture is the image on the surface of a model. Textures are saved in the `.bbmodel` file.
