# Last Stand: Greybridge

A first-person 2.5D open-city zombie survival story that runs in a modern browser. Move the mouse to turn your view, and use WASD to move relative to where you are looking. As you travel, the game generates more enterable town districts and infected with no world edge; zombies can follow you through the generated areas. Close infected attack at hand contact range; infected outside your view can be tracked with edge indicators, and buildings block their visibility. It uses a hand-drawn 2.5D night town, upright animated survivor, walkers, fast runners, armored brutes, spitters that launch visible acid projectiles, and charging zombie hounds that can mutate if left alive; infected start at a reduced pace and gradually accelerate over time, 33 enterable buildings across a much larger open city with distinct interiors and wall-blocked shots, keyboard movement, mouse aiming, an emergency radio objective, and a short family rescue story. The full-screen starting page plays an animated evacuation cutscene showing zombies attack Mara’s bus and separate her from her family, followed by a readable outbreak timeline. Choose Story, Standard, or Outbreak difficulty and Spring, Summer, Autumn, or Winter before starting. Seasons change the town palette and add matching outdoor weather effects. A minimap marks the radio, comms relay, clinic kit, armory, and North Quay extraction. Enterable buildings keep the first-person view and switch to room-specific 2.5D interiors with perspective floors, walls, doors, windows, and solid interior partition walls with a central passage, plus fixed tables, counters, beds, shelves, cabinets, and crates. Walls and furniture block movement and gunfire. Optional comms, first-aid, grid-repair, and shelter-rescue jobs award coins; every infected kill also pays coins, which you can spend on an SMG, shotgun, scout rifle, frag grenades, or a flamethrower at the gun shop. New side jobs ask you to restore the river substation and escort people from the north shelter. No game engine install or build step is needed.

## Play locally

Open `index.html` in Chrome, Edge, or Firefox. If your browser restricts local files, open a terminal in this folder and run:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Controls

- **WASD** or arrow keys: move
- **Mouse**: left click to fire and capture the mouse; then move left/right to turn freely through 360° and up/down to tilt. Adjust **Look Sensitivity** on the start screen; press **Esc** to pause and release the mouse.
- **R**: reload
- **Space**: jump
- **Shift**: sprint
- **1–8**: switch between hands, owned guns, grenades, flamethrower, and medkit
- Walk over coin drops or the clinic medkit to pick them up
- **E**: enter/exit a nearby building, use radios, collect the clinic kit, reach extraction, or shop inside the armory
- **Esc**: pause
- Choose **Story**, **Standard**, or **Outbreak** before starting

## Publish with GitHub Pages

Put `index.html` and this README at the root of a GitHub repository. In **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`. GitHub Pages will serve the game at `https://YOUR-NAME.github.io/REPOSITORY/`.

This is a compact browser prototype, not a full AAA production. The visuals use original canvas-drawn shapes and do not need external downloads.
