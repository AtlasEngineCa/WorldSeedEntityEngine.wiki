The demo is a city of brass gears with 12 animated models, a three-minute story and 16 small scenes.

![The Gravewarden climbs out of a pit in the arena and raises his army](https://raw.githubusercontent.com/AtlasEngineCa/WorldSeedEntityEngine/master/.github/gear-city-hero.webp)

## Run it

```shell
git clone https://github.com/AtlasEngineCa/WorldSeedEntityEngine.git
cd WorldSeedEntityEngine
./gradlew demoServer
```

Join `localhost` with Minecraft 26.4.1 when the console prints `The demo is running`.

You need:

- Java 25
- Python 3.9 or newer. Without it, everything is drawn on the CPU and there are no particle effects.

The first start downloads Python packages and Minecraft's shaders.

## The story

It is morning in Lantern Street. The dead break out of the ground, you run to the arena, and the two armies fight. You watch some of it and play the rest. It ends in the city with everyone else.

Two stories can run at once. Other players wait in the city.

## Anecdotes

There are 16 small scenes in the city. A panel shows how many you have found.

When you can see a new one, a chime sounds and the scene plays as a short film. Afterwards you are back where you stood, with an achievement and a new gear on the panel. Your progress is saved.

## Models

| Clockwork | | The dead | |
| --- | --- | --- | --- |
| Boilermaw | boss | Gravewarden | boss |
| Tinguard | tin soldier | Boneguard | shield bearer |
| Ticktick | wind-up beetle | Marrowhound | hound |
| Brassclaw | crab | Tollkeeper | bell ringer |
| Bombard | gun | Palebow | archer |
| Hootvalve | owl | Shroud | wraith |

The music is "Broken Clocks" from Minecraft, at the volume of the player's music slider.

## Commands

| Command | |
| --- | --- |
| `/pack` | Graphics menu. CPU mode has no particle effects. |
| `/story` | Play the story again |
| `/skip` | Leave the story, from the second time on |
| `/spawn` | Go to the bridge at the edge of the city |

Hold Tab to see the packets per second and the server's tick time.

## Run it for others

```shell
./gradlew demoServer -Ddemo.port=25570
```

You can change these settings when you start the server.

| Property | Default | |
| --- | --- | --- |
| `demo.port` | `25565` | Port of the server |
| `demo.packPort` | `25567` | Port of the pack download |
| `demo.packUrl` | the address the player joined | Base address of the pack download |
| `demo.stories` | `2` | Stories that run at once |

## Source

- Models: [`src/test/resources/bbmodel`](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/tree/master/src/test/resources/bbmodel)
- Code: [`src/test/java/showcase`](https://github.com/AtlasEngineCa/WorldSeedEntityEngine/tree/master/src/test/java/showcase)
