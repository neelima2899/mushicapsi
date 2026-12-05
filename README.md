# MushiCapsi: Umami & Flame 🍄🌶️

**A two-player co-op puzzle platformer about a hot little bell pepper and a calm little mushroom who can't get anywhere without each other.**

▶️ **Play it:** https://neelima2899.github.io/mushicapsi/

![MushiCapsi gameplay](screenshot.png)

## The story

Caps (a capsicum) and Mush (a mushroom) are opposites: one is all flame, the other all umami. Neither can cross the night garden alone. They have to stay together, balance each other out, and climb three chapters to the glowing heart flower. At the end, they land in the same kadai: **MushiCapsi, serves two, forever.**

## The mechanic: hot vs. cool

- **Caps** breathes fire to burn through vines, but every blast raises the heat. At 100% heat, Caps pops.
- **Mush** plants bouncy mushroom caps so you both can reach high ledges, but only has 3 spores.
- **Stay close:** Mush cools Caps down, and Caps' warmth regrows Mush's spores.
- **The catch:** a pepper that's too hot burns the bounce caps it lands on.

## Controls (one keyboard, two players)

| | Caps 🌶️ | Mush 🍄 |
|---|---|---|
| Move | `A` / `D` | `←` / `→` |
| Jump | `W` | `↑` |
| Ability | `S` breathe fire | `↓` plant bounce cap |

`R` restarts the current chapter. Players can type their own names and an ending message before playing.

## Tech

- One self-contained `index.html`: plain JavaScript and HTML5 Canvas, with no engine, framework or image assets
- Fixed-timestep physics (60 Hz) with tile-based AABB collision
- Every visual is drawn in code: layered parallax night sky, procedurally textured soil and grass, vines that burn with spreading fire, a dynamic lighting pass (light masks + additive glow), fireflies, particles and an animated cooking ending
- Static scenery is pre-rendered to offscreen canvases and rebuilt only when the terrain changes

## Run locally

Open `index.html` in any modern browser.

## Credits

Made by his Capsicum, for her Mush. 💛

Neelima Donkada · [GitHub](https://github.com/neelima2899)
