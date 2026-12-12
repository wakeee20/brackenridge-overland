# Brackenridge Overland

A 3D off-road driving game that runs in your browser. Pick a 4x4 from a fictional British maker's lineup, from a 1949 canvas-top utility truck to a 2026 electric off-roader. Then explore a valley with rivers, mud bogs, rock gardens and forests, or race the checkpoint trail.

**Play it:** https://wakeee20.github.io/brackenridge-overland/

## Controls

| Key | Action |
| --- | --- |
| W / S or arrow keys | Accelerate / brake and reverse |
| A / D | Steer |
| Space | Handbrake |
| L | Toggle low range (below 30 km/h) |
| C | Change camera |
| R | Recover the vehicle |
| Esc | Pause menu (time of day, units, graphics) |

You can drag with the mouse to look around. Gamepads work too: use the triggers to drive, the left stick to steer, Y to recover and X for low range. On phones, on-screen buttons appear.

## Features

- 13 vehicles spanning 1949 to 2026, each with its own power, weight, clearance, suspension travel, wading depth and mud grip
- Raycast suspension physics with tyre grip that changes by surface: grass, dirt, deep mud, rock, sand, snow and river gravel
- River fords where the engine floods if you go deeper than the vehicle's wading depth
- Low-range gearing for crawling through rock gardens and mud
- A 12-checkpoint trail run, with a best time saved for each vehicle
- Four times of day with a physically based sky, shadows, reflections and headlights

## Tech

The whole game is one `index.html` file. It uses [three.js](https://threejs.org) loaded from a CDN, and there's no build step.

Brackenridge and all of its vehicles are fictional.
