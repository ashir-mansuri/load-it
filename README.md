# Load It

A free 3D load planner. Enter your boxes and see how they fit into a shipping container, an Indian truck or a 53 ft trailer, with the space used, the weight, the balance and a step-by-step loading plan.

**Try it:** https://ashir-mansuri.github.io/load-it/

![Load It packing furniture cartons into a 40ft High Cube container](screenshot.png)

## Story mode: Last Box Out

You're a new trainee at Harbourline Freight, a small yard in the Port of Rotterdam. The owner wants to replace the loading crew with GANTRY, a planning computer. Old Hal Brennan makes her a deal: if the trainee can load as well as GANTRY by the end of the season, the crew stays.

Six chapters follow your cargo from Rotterdam to Antwerp, Hamburg, Singapore, back to Rotterdam, then Halifax and Toronto. Each one teaches one real loading rule:

| Chapter | Port | Vehicle | Lesson |
|---|---|---|---|
| Holiday rush | Rotterdam | Panel van | Big boxes first, small ones fill the gaps |
| Opening night | Antwerp | 20ft container | Fragile goes last, on top |
| Heavy metal | Hamburg | 20ft container | Heavy in the middle; weight can run out before space |
| The Singapore order | Singapore | 40ft container, pallets | Loading pallets |
| The sofa that wouldn't go in | Rotterdam | 40ft High Cube | Check the doors, not just the inside |
| Last box out | Halifax | 53 ft trailer | Beat GANTRY |

Each chapter gives up to three stars: load every box, hit the chapter goal, and beat GANTRY with the balance inside 5%. Finish a chapter and press **Ship it** to watch a crane lift your container onto the Harbourline Pioneer. The ship then sails your route on the world map.

- **Animated port:** gantry cranes work the ships, ships arrive and leave, and trucks run along the quay. Each story port has its own skyline landmark. Select a ship to see where it's going.
- **Interactive world map:** real shipping lanes (Asia–Europe via Suez, transatlantic, Panama, the Cape and more), ports and moving ships. Drag, zoom, and select a port or ship for details.

![Story mode with the animated port](screenshot-story.png)

## What it does

- **Vehicles:** 20ft, 40ft and 40ft High Cube containers; a panel van and a 13.6 m trailer for Europe; Tata Ace and 14 to 32 ft trucks in India; a 53 ft dry van for Canada and the US; or your own size. Container door openings are checked too.
- **Boxes:** size, weight and quantity, with "this side up", "fragile, nothing on top" and "floor only" rules. Paste rows straight from Excel.
- **Pallet mode:** boxes are stacked on EUR, industrial, North American or Asia pallets first, then the pallets are loaded.
- **Auto-pack in 3D:** turn and zoom the load, switch to top, side or door views, and press *Play loading* to watch it go in box by box.
- **Figures:** space used, weight against payload, boxes loaded, and a balance check based on the CTU Code guide (centre of weight within 5% of the middle).
- **Load plan:** numbered steps for the loading team, from the front wall to the doors. Loads that don't fill the vehicle are centred on the floor.
- **Best vehicle:** packs the same boxes into every vehicle and ranks them.
- **Challenge mode:** play the story, or free play with your own boxes against the computer. Useful in a classroom.
- **More:** cm/kg or in/lb, share a plan as a link, print or save the plan as a PDF, and your plan is saved in the browser.

## How the packing works

Load It uses an *extreme-point* heuristic, a common method in container loading research:

1. Boxes are sorted (big first, floor-only first, fragile last).
2. Each box goes into the free corner nearest the front wall, lowest first, in the first direction that fits. New corners are added around it and slid down, back and sideways to find gaps.
3. A box must have at least 80% of its base supported, can't sit on a fragile box, and must fit through the doors.
4. Six different orderings are tried, including one that keeps headroom free for fragile boxes. The one that needs the fewest loads and fills the first load best wins.
5. Anything that doesn't fit goes into the next load.

It gets close to the best fit quickly (3,000 boxes in under a second), but like every fast method it can't promise the perfect one.

## Vehicle sizes

Sizes and payloads are typical figures, not guarantees. The panel van uses Sprinter-class L3H2 figures, and the 13.6 m trailer uses DSV curtainsider figures with a 24 t payload. Container figures follow published ONE (Ocean Network Express) dry container specs, with the 40ft High Cube payload set to a conservative 26,500 kg. The 53 ft van uses common high-cube figures (52 ft 4 in × 98.5 in × 110 in inside, 44,000 lb payload). Indian truck sizes are approximate closed-body figures from Indian freight portals. Always check the container's door plate or ask your transporter before booking.

## Run it yourself

It is one HTML file with no build step and no libraries. The 3D view uses the browser's own WebGL, and the port and world map are hand-drawn SVG, so it works offline. Open `index.html` in any modern browser.

To run the built-in checks, open `index.html#selftest` and look at the browser console. Every line should start with `ok`.

## Licence

MIT. See [LICENSE](LICENSE).

Built by [Ashir Mansuri](https://www.linkedin.com/in/ashir-mansuri-125522168/).
