# Brackenridge Overland

A 3D off-road driving game that runs in your browser. Pick a 4x4 from a fictional British maker's lineup, from a 1949 canvas-top utility truck to a 2026 electric off-roader. Then choose one of four maps and explore, or race its checkpoint trail.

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

## Maps

- **Highland Valley:** green hills, a river with two fords, mud bogs and rock gardens
- **Rainforest Trail:** rain, deep mud and two rivers
- **Red Rock Canyon:** mesas, dunes and dry washes
- **Frozen Pass:** falling snow, high peaks and a frozen lake to drive across

## Features

- 14 vehicles, including a Land Rover Series III, spanning 1949 to 2026, with modeled bodies, glass, lights, treaded tires and axles that flex, and each with its own power, weight, clearance, suspension travel, wading depth and mud grip
- Tire tracks in mud, sand and snow, grass, rain and snowfall
- Raycast suspension physics with tyre grip that changes by surface: grass, dirt, deep mud, rock, sand, snow and river gravel
- River fords where the engine floods if you go deeper than the vehicle's wading depth
- Low-range gearing for crawling through rock gardens and mud
- A 12-checkpoint trail run on every map, with a best time saved for each vehicle and map
- Four times of day with a physically based sky, shadows, reflections and headlights

## Tech

The whole game is one `index.html` file. It uses [three.js](https://threejs.org) loaded from a CDN, and there's no build step.

Brackenridge and its own lineup are fictional. The Land Rover Series III body is a 3D model from Sketchfab, used under its commercial license.
