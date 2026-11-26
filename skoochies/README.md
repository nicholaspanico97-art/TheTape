# Skoochies

A first-person 3D horror game set in an abandoned Lagos motor park at 2am. Everything is in one HTML file. It uses Three.js r128 from cdnjs and has no other assets.

The ghost of **King Ferdinand**, a notorious area boss, haunts the park. Find the 8 skoochies ingredients and bring them back to Mama Skoochies' bucket. **Don't look him in the face.** The longer you stare, the more static fills your screen and your fear rises.

## Controls

| | Desktop | Phone |
|---|---|---|
| Move | WASD / arrow keys | Left joystick |
| Look | Mouse (click to lock the pointer) | Drag on the right half of the screen |
| Run | Shift | RUN button |
| Torch | F | TORCH button |
| Pick up / mix / continue | E, Space or click | E button |

## How it plays

- Each run hides the 8 ingredients at a random 8 of the 15 landmarks: the danfo graveyard, container yard, mechanic shed, crusade tent, water tank, gen house, almond tree, football pitch, bus stop, tyre mountain, burnt car, public toilet, billboard, suya spot and beer parlour.
- Ferdinand teleports closer and moves faster with every ingredient you pick up. Once you have all 8, he hunts you all the way back to the joint.
- You lose if he touches you or if your fear bar fills from staring at him.

## Editing

The `CFG` block at the top of the script holds the ingredient names and descriptions, plus Ferdinand's lines (one per pickup, and random taunts). Change them there.
