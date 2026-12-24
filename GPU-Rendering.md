WSEE draws a model on the player's graphics card, as one entity, when the server has loaded a **GPU pack** that contains the model. Otherwise it draws the model on the CPU, with one entity for each moving part. The console tells you when that happens, and links here.

The full guide is [GPU animation](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/blob/master/docs/gpu-animation.md).

## Build the pack

Add the Gradle plugin, put your `.bbmodel` files in `src/main/assets/bbmodels` and run `./gradlew wseeGpuPack`. You need Python 3.9 or newer.

These settings are optional:

```kotlin
wsee {
    models {
        zombie { shader(); maxInstances = 200 }   // 3 or 4 enemies that come in crowds
        chair { cpu() }                           // props you spawn with RenderMode.CPU
        oldBoss { exclude() }                     // not in the pack
    }
    maxInstances = 64                             // GPU slots of every other model
    scale = 1.0                                   // the size you normally spawn models at
}
```

```java
ModelEngine.loadPack(Path.of("build/wsee/gpu-pack"));
```

Load it once, after `MinecraftServer.init()` and before you spawn models.

You don't need a GPU pack for CPU rendering. Call `ModelEngine.setDefaultRenderMode(RenderMode.CPU)` to remove the message.

## Instance limits

`No free GPU channel` means that all GPU slots of a model are used. Each copy of the model on the GPU needs one slot. `maxInstances` is the number of slots a model has in one world, 64 by default.

- Raise `maxInstances` for that model, build the pack again and restart the server.
- Don't raise it for every model. The pack contains files for all slots of each model, and every player's game loads all of them, used or not.
- With `RenderMode.AUTO`, extra copies are drawn on the CPU. With `RenderMode.GPU_ONLY`, the default, `animations()` throws an exception for them.

A copy that starts on the CPU stays there. Removing a copy frees its slot for one you spawn later.

## A model is drawn on the CPU

| The console says | What to do |
| --- | --- |
| `No GPU pack is loaded` | [Build the pack](#build-the-pack) and load it. |
| `Model is not present in the loaded GPU render pack` | Remove `cpu()` or `exclude()` from the model and build the pack again, or spawn it with `RenderMode.CPU`. |
| `No free GPU channel` | See [Instance limits](#instance-limits). |
| `Model scale ... is outside supported GPU pack range` | Set `scale` closer to the size you spawn the model at, and build the pack again. |
| `Runtime geometry mismatch` or `Runtime visual bone set does not match` | Build the pack again. If your model class changes bones or the pivot, use `RenderMode.CPU`. |
| `GPU rendering requires globalRotationInTransform(true)` | Remove your call to `setGlobalRotationInTransform(false)`, or use `RenderMode.CPU`. |

Each message is logged once for each model and reason. Setup problems are red: these, a pack that can't be loaded, a pack URL that players can't download from, particle effects without ParticleEmitter, and `-Dwsee...` settings that don't exist or have an invalid value. The environment variable `NO_COLOR=1` turns the color off.
