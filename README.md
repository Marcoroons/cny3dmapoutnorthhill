# North Hill 3D map

A 3D map of the North Hill halls at NTU (Binjai, Tanjong, Banyan and the function hall), made for briefing people on where things go for the Chinese New Year event.

Everything is in one file, `index.html`. It loads three.js r128 and OrbitControls from public CDNs, so there is no build step.

## Using it

- Site: the whole area from the air.
- Above: top-down plan with the upper floors hidden. North is at the top.
- Plaza: the open stretch between the two rows of blocks.
- Hall: the function hall with its roof lifted off.
- Walk: eye level. On a phone, use the left circle to walk and drag to look around. On a laptop, use the arrow keys or WASD. The drop-down list moves you to another starting point.
- Upper floors and Names can be switched on and off in any view.

The map is view only. Changes are made in `index.html` by whoever owns the repo, and everyone sees the same version.

## Editing the map

The data blocks are at the top of the main `<script>`. Points are `[x, y]` in plan units: 1 unit is 0.1826 m, x runs east and y runs south. Heights are in metres, with the main plaza at 0.

- `BLOCKS`: outline of each hall block, its ground-floor rooms, lobby and water trough
- `PAVING`, `LOWER`, `RAMP`: the plaza, the drop-off level and the slope between them
- `STAIR1`, `STAIR2`, `BRIDGE`, `B66`, `HALL`: the two sets of stairs and the function hall
- `ROOFS`: covered walkways and links
- `TREES`, `PALMS`, `PLANTERS`, `BENCHES`, `GRASS`: plaza details
- `LABELS`, `STARTS`: names on the map and walking start points

## Accuracy

- Block outlines are traced from OpenStreetMap, © OpenStreetMap contributors, under the [ODbL](https://www.openstreetmap.org/copyright).
- Everything else is placed by eye from site photos taken in December 2026.
- Heights are estimates: drop-off -3 m, plaza 0, function hall +3.6 m. The plaza slope towards the road and the function hall size are estimates too.
- Measure on site before relying on any distance for a booth, a table or the lion dance.
