# Charlie's Trip

A third-person 3D browser game. Charlie needs $10,000 for a ticket to Wonderwick, the best theme park in the world. She sells things from her room and the street, haggles at a yard sale and cleans messy houses. At the park she plays claw machines and other games, rides the coaster and spends tokens at the prize shop.

## Run it

The game loads its music with `fetch`, so open it through a web server rather than double-clicking the file:

    python3 -m http.server 8000

Then go to http://localhost:8000. There is no build step. three.js r128 and the fonts load from the web, so you need to be online.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | Page, menus and styling |
| `kit.js` | Renderer, materials, shape builder, particles, sound |
| `models.js` | People, items, toys, prizes, furniture, houses |
| `areas.js` | Street, bedroom, messy houses, Wonderwick Park |
| `play.js` | Claw machine, ball roll, hoops, Bop-a-Gopher |
| `main.js` | Movement, camera, jobs, selling, shops, saving |
| `home.mp3`, `clean.mp3`, `park.mp3` | Music |

## Controls

- Touch: left thumb walks, drag on the right to look around, yellow button to do things
- Keyboard: WASD or arrows, Space or E for the button, P or Escape to pause

Progress saves in the browser on each device.
