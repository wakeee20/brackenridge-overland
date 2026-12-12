# Brackenridge Overland

A 3D off-road driving game that runs in your browser on a computer or an iPad. Drive a Land Rover Series III, Range Rover Classic or Land Rover Defender 90 across seven maps, explore freely, race the trails, or play online with friends.

**Play it:** https://wakeee20.github.io/brackenridge-overland/

## Play with friends

1. Press **Play with friends** in the garage, type your name and choose **Create a lobby**.
2. Send your friends the 5-letter code, or press **Copy invite link** and send them the link.
3. Friends open the link (or press **Play with friends** and type the code) and join.
4. The host picks the map and trail and presses **Start race for everyone** or **Start free roam for everyone**. Each player picks their own vehicle and paint.

Players connect directly between browsers, so there's no server to run. Multiplayer works on the public game link above.

## Maps

| Map | What's there |
| --- | --- |
| Highland Valley | Green hills, a river with fords, stone cottages and barns |
| Green Farmland | Patchwork fields with stone walls, a brick village with a church, farms |
| Rainforest Trail | Rain, deep mud, two rivers and stilt huts |
| Red Rock Canyon | Mesas, dunes, an adobe town and a water tower |
| Coastal Cliffs | A beach, dunes, white fishing houses and a lighthouse |
| Frozen Pass | Snowfall, high peaks, log cabins and a frozen lake to drive across |
| Adventure Park | A jump circuit with table-tops, a gap jump, kickers and whoops, a water course with a jump over the channel, a mud and rock section, a grandstand and a Ferris wheel |

Every map has three trails: a loop and two point-to-point routes. Pick one in the garage.

## Controls

| Keyboard | iPad | Action |
| --- | --- | --- |
| W / S or arrow keys | Gas / Brake | Accelerate / brake and reverse |
| A / D | Slide the steering pad | Steer |
| Space | HB | Handbrake |
| L | LO | Toggle low range (below 30 km/h) |
| C | Cam | Change camera |
| R | Reset | Recover the vehicle |
| Esc | ☰ | Menu: time of day, weather, engine sound, units, graphics |

Drag on the screen to look around. Gamepads work too.

## Features

- Three vehicles with suspension physics, treaded tires, axles that flex, a 5-speed gearbox, low range and five paint colors
- Surfaces with different grip: grass, dirt, deep mud, rock, sand, snow, ice and river gravel
- River fords where the engine floods if the water gets too deep
- Checkpoint races with a best time saved for each trail and vehicle
- A "Big air!" message showing your airtime when you land a jump
- Tire tracks, grass, rain and snowfall, and four times of day with lit windows at dusk

## Tech

The game is one `index.html` file plus the three vehicle model files. It uses [three.js](https://threejs.org) and [PeerJS](https://peerjs.com) from a CDN, and there's no build step.

The Series III, Range Rover Classic and Defender 90 bodies are 3D models from Sketchfab, used under their commercial licenses.
