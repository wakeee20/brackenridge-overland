# Brackenridge Overland

A 3D off-road driving game that runs in your browser on a computer or an iPad. Drive a Land Rover Series III, Range Rover Classic, Land Rover Defender 90 or 2022 Range Rover across seven maps, explore freely, race the trails, or play online with friends.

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
| The Long Trail | A 4.7 km point-to-point trail through pine forest, past a river and a lake, with six numbered campsites. Time passes here: the sun sets, night falls with stars and a moon, and morning comes back |
| Frozen Pass | Snowfall, high peaks, log cabins and a frozen lake to drive across |
| Pine Forest Park | A car terrain park in a deep pine forest: table-tops, a gap jump, kickers, whoops, an off-camber side slope, a teeter-totter, an A-frame ramp, timber steps, log crossings, a water course with wooden bridges over it, mud, rocks and a hill climb |

Every map has three trails: a loop and two point-to-point routes. Pick one in the garage.

## Controls

| Keyboard | iPad | Action |
| --- | --- | --- |
| W / S or arrow keys | Gas / Brake | Accelerate / brake and reverse |
| A / D | Slide the steering pad | Steer |
| Space | HB | Handbrake |
| L | LO | Toggle low range (below 30 km/h) |
| V | Winch | Aim the winch: click or tap a tree, rock or spot within 40 m. Press again for the nearest tree, or to release |
| H | Lights | Headlights: Auto, On or Off |
| P | P | Park: locks all four wheels so the car can't roll. It goes into Park by itself when you get out. Press gas or brake to drive off |
| E | Out / Car | Get out of the car (when stopped), or get back in. On foot: WASD walk, Shift run, Space jump |
| G | Camp | On foot by your car: unpack the camping gear from the roof rack and set up a tent and chairs. Press again at camp to pack it all back into bags on the roof |
| F | Fire / Cook | On foot: light a campfire, or cook raw meat when you're standing by a lit fire |
| Q / right-click | Aim | On foot: raise the rifle (press again to lower it). Look around with the mouse, a two-finger swipe on a trackpad, or the arrow keys. Click or Space to shoot |
| Z | Sleep | Sleep by your fire at night (after 19:00) and wake at 07:00 |
| C | Cam | Change camera |
| R | Reset | Recover the vehicle |
| Esc | ☰ | Menu: time of day, weather, engine sound, units, graphics |

Drag on the screen to look around. Gamepads work too.

## Features

- Four vehicles with suspension physics, treaded tires, axles that flex, a 5-speed gearbox, low range and five paint colors
- Surfaces with different grip: grass, dirt, deep mud, rock, sand, snow, ice and river gravel
- Realistic wading: in deep water, drive at a steady walking pace to push a bow wave that keeps water away from the air intake. Too slow or too fast and water gets in and floods the engine. The screen shows the water level at the intake.
- A winch for getting out of deep mud, and headlights with brake lights
- Computer-controlled drivers on the trails, who also race you in solo trail runs
- Checkpoint races with a best time saved for each trail and vehicle
- A "Big air!" message showing your airtime when you land a jump
- Tire tracks, grass, rain and snowfall, and four times of day with lit windows at dusk

## Tech

The game is one `index.html` file plus the vehicle model files. It uses [three.js](https://threejs.org) and [PeerJS](https://peerjs.com) from a CDN, and there's no build step.

The Series III, Range Rover Classic, Defender 90 and 2022 Range Rover bodies are 3D models from Sketchfab, used under their licenses.


## Hunting and food

Your **food bar** (top of the screen) slowly goes down. It drops faster when you run and slower when you drive. Hares, ducks, red deer and wild boar wander the maps. Get out of the car, sneak up (they run from engines and from people who get too close), aim with right-click or Q, and shoot. Walk up to the animal to collect its raw meat, then cook it at a lit campfire with F. Each piece fills 30% of your food bar. If the bar hits zero you can't run until you eat. Don't want it? Open the menu (Esc) and set **Food & hunting** to Off: the food bar and rifle go away, but the animals keep roaming.

## Scenery and character models

These models come from Sketchfab under the Creative Commons Attribution license (CC BY 4.0). They were simplified and compressed for the web:

| Used for | Model | Creator |
| --- | --- | --- |
| The person you walk as | Nathan Animated 003 - Walking 3D Man | Renderpeople |
| Pine trees | Pine Tree | evolveduk |
| Tree stumps | Tree Stump | evolveduk |
| Boulders | Rock boulder (game ready asset), Rock Boulder 2 (game ready asset) | Aparicio Silva 3D |
| Ferns | fern grass 02 | POLYSCAN |
| Campfire | Campfire | Mandrake |
| Tent | Tent | VENIKAMEN |
| Camp chairs | Camping Chair | lpfeffer |
| Picnic tables | Picnic Table | 3x1S7 |
| Log cabins | Wooden Log Cabin | donnichols |
| Hares | Hare (animated) | bluekiwi.dog |
| Ducks | Mallard Duck (Male) | ucdavisterc |
| Red deer | Deer-red | Suiteofart |
| Rifle | Hunting Rifle | Charlie Tinley |
| Wild boar | Boar | anru97580 |
| Roof bag | Military Duffel bag | Sousinho |
| Roof bag | Camping sleeping bag | Fochdog |
| Jerry cans | Game Ready Jerry Cans | Liam3D |

License: https://creativecommons.org/licenses/by/4.0/
