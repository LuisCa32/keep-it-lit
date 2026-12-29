# Keep it lit

[![Play Keep it lit: a lighthouse beside a huge explosion, with monsters in nightcaps flying through the night, all drawn in text characters](preview.jpg)](https://luisca32.github.io/keep-it-lit/)

## [▶ Tap to play](https://luisca32.github.io/keep-it-lit/)

You keep a lighthouse. Your neighbours want to sleep. Fly rockets at them until sunrise.

It is a turn-based artillery game where you fly every rocket yourself, from launch to impact. Everything in the world is drawn live with ASCII characters: the fire, the smoke, the aurora and the grumpy monsters in pyjamas.

It is free, runs in the browser on a computer or phone, and needs no install or sign-up.

## How to play

| | Keyboard | Phone |
|---|---|---|
| Launch and thrust | Up or Space | LAUNCH / THRUST |
| Tilt | Left and Right | < and > |
| Drop an egg, or explode early | Down or X | DROP / BOOM |
| Choose a rocket | 1 to 4 | Tap its name |
| Pause, change character size | P | pause |
| Mute | M | mute |

Point the nose down and thrust for a power dive.

- **Four rockets:** Pip, an egg-dropping goose, a hummingbird that never stops, and a drill that goes through hills.
- **Six nights:** each with its own weather and new neighbours, ending with a king who refuses to get out of bed.
- **Chaos mode:** huge crowds, a street of exploding kegs and unlimited rockets.

## How it is made

One HTML file. No libraries, no images, no sound files, no build step.

- The scene is drawn small, lit, then every cell is matched by shape to one of 95 characters on the GPU (WebGL 2).
- Fire and smoke are a real fluid simulation that flows around the terrain.
- The game's music and sound effects are synthesised in the browser.

Needs a browser with WebGL 2. It has many bright flashes; turning on "reduce motion" on your device tones them down.

Made with [Claude Code](https://claude.com/claude-code).
