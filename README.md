# Brackenridge Overland

A 3D off-road driving game that runs in your browser. Drive a Land Rover Series III, Range Rover Classic or Land Rover Defender 90 across one of four maps, explore freely, or race each map's checkpoint trail.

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

- Three vehicles: a 1971 Land Rover Series III, a 1970 Range Rover Classic and a 1997 Land Rover Defender 90, each with suspension physics, treaded tires, axles that flex, low range and five paint colors
- Tire tracks in mud, sand and snow, grass, rain and snowfall
- Raycast suspension physics with tyre grip that changes by surface: grass, dirt, deep mud, rock, sand, snow and river gravel
- River fords where the engine floods if the water gets too deep
- Low-range gearing for crawling through rock gardens and mud
- A 12-checkpoint trail run on every map, with a best time saved for each map
- Four times of day with a physically based sky, shadows, reflections and headlights

## Tech

The whole game is one `index.html` file. It uses [three.js](https://threejs.org) loaded from a CDN, and there's no build step.

The Series III, Range Rover Classic and Defender 90 bodies are 3D models from Sketchfab, used under their commercial licenses.
